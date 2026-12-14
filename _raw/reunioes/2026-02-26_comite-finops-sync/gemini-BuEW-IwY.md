# ð Observações  

 26 de fev. de 2026

## Comitê FinOps - Sync

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marina Vital](mailto:marina.vital@creditas.com.br) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Rodrigo Fidelles](mailto:rodrigo.fidelles@creditas.com) [Carlos Henrique Esquinelato](mailto:carlos.esquinelato@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Paulo Henrique Amorim](mailto:paulo.amorim@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Daniela Borges](mailto:daniela.borges@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Douglas Oliveira Apolinario](mailto:douglas.apolinario@creditas.com) [Rafael Poltronieri Xavier Borges](mailto:rafael.borges1@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Renato Rodrigo Chinaglia](mailto:renato.chinaglia@creditas.com) [Julia Franco Grimaldi](mailto:julia.grimaldi@creditas.com) [Leandro Mendes Ferreira](mailto:leandro.ferreira@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Foundation Tribe](mailto:foundation-tribe@creditas.com) [~~Augusto Ikuta~~](mailto:augusto.ikuta@creditas.com) [~~Mirella Rodrigues~~](mailto:mirella.rodrigues@creditas.com) [~~Leandro Zacarias~~](mailto:leandro.zacarias@creditas.com) [~~Renato Filippelli~~](mailto:renato.filippelli@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Fernanda Romano Teixo~~](mailto:fernanda.teixo@creditas.com) [~~Ivan Domingos Francisco~~](mailto:ivan.francisco@creditas.com) [~~Victor Valar~~](mailto:victor.valar@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Adriano Goncalves Da Silva~~](mailto:adriano.silva1@creditas.com)

Anexos [Comitê FinOps - Sync](https://www.google.com/calendar/event?eid=NmIxdDBsbW5jNmtlcDl0ZmcwZTlkaXN0bjlfMjAyNjAyMjZUMTcwMDAwWiBtYXJpbmEudml0YWxAY3JlZGl0YXMuY29tLmJy) 

Registros da reunião [Transcrição](?tab=t.1bt1huhee4b6) [Gravação](https://drive.google.com/file/d/1e38niIAgRBMhDa5xk24jXZ4FKz1c-VkE/view?usp=drive_web) 

  

### Resumo

Julia Franco Grimaldi iniciou o comitê FinOps para discutir ações finalizadas, em andamento e oportunidades de otimização de custos, incluindo o uso de canais específicos no Slack e JIRA e a atualização da planilha "ações de FINOPS 2026" para rastreamento de progresso. Diversas oportunidades de economia foram mapeadas, como a otimização de custos em *staging* e a identificação de R$ 14.000 em recursos ociosos em *clusters* de contêineres, enquanto a Prova de Conceito (POC) com Level 4 identificou um potencial de economia de R$ 12.000 por mês somente na conta de *staging*. O impacto total das ações em andamento e finalizadas resulta em uma economia mensal de R$ 3.600 e anual de R$ 39.000, com Jefferson Schwantes esclarecendo a Carlos Henrique Esquinelato que o escopo do comitê é focado estritamente no consumo de serviços Cloud AWS, e não em contratos de *marketplace*. Carlos Henrique Esquinelato demonstrou interesse no *status* da POC Level 4, com Rafael Leonardo informando que a equipe tem mais uma semana para testes antes de uma decisão de contratação.

### Detalhes

  - **Apresentação e Orientações Gerais do Comitê FinOps**: Julia Franco Grimaldi iniciou o comitê FinOps, que se concentra na segunda quinzena do mês, abordando ações finalizadas, em andamento e oportunidades de otimização de custos. As orientações gerais incluem o uso do canal Slack (Techcloud Finops Releases), a utilização da *label* "finops action item" no JIRA para rastreamento de cartões de redução, e a atualização da planilha de sumarização "ações de FINOPS 2026" para coletar o progresso das reduções ([00:00:00](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.uizm8g2e845o)). Todos os dados discutidos são rastreáveis no CCM via DataDog, incentivando a participação e colaboração da equipe ([00:01:24](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.8d4glpijb0jx)).
  - **Oportunidades de Otimização Mapeadas**: Foram identificadas várias oportunidades de economia de custos. Estas incluem a otimização de custos com o Security Hub e o Inspector no ambiente de *stage*, recursos ociosos no *namespace* do CUB System, e a exclusão de volumes e instâncias RDS sem utilização ([00:01:24](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.8d4glpijb0jx)). Em relação ao *team* de *data*, a exclusão de instâncias RDS sem utilização foi uma recomendação do CCM, embora nem todos os casos com zero conexões sejam passíveis de exclusão ([00:02:58](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.qii63fhpunuk)).
  - **Resultados da Prova de Conceito (POC) com Level 4**: A POC com Level 4, que utiliza *machine learning* para recomendações de redução de custos, está em andamento e identificou um potencial de economia de 12.000 (mil) por mês apenas na conta de *staging* ([00:02:58](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.qii63fhpunuk)). Algumas recomendações incluem otimizar chamadas da API \`getric data\` do Cloud Watch, que tem alto custo devido à periodicidade e abrangência das regiões, e otimizar tipos de instância em *staging*. A otimização de tipos de instância já foi implementada e deve gerar uma economia mensal de 636 ([00:04:27](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.v6097qa47gjv)).
  - **Análise de Custos e Recursos Ociosos em Contêineres**: Uma análise detalhada dos custos de contêineres utilizando o *Perfect Scale* revelou um total de 14.000 de recursos ociosos em todos os *clusters*, sendo 10.000 em produção ([00:05:45](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.nzjhdh2gry38)). Nos últimos três meses, o gasto com Kubernetes foi de 48.000, dos quais 23.000 são recursos ociosos, com baixa utilização de CPU (12%) e memória (49%) no *cluster* de produção. Os principais namespaces com alto gasto incluem Cub System (Foundation), pré PQ e consignado, e CUB monitoring (Foundation) ([00:07:18](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.msuzezao5b0r)).
  - **Visualização de Custos Versus Utilização e Ferramentas de Otimização**: A análise de custo versus utilização mostra que aplicações como \`préq consignado\` e \`core\` têm um custo elevado, mas baixa utilização, indicando potencial para otimização ([00:08:37](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.sl3tfxpa9166)). O *workload* \`node STD over provisioning\` de Foundation foi explicado como um *workload* projetado para permanecer ocioso e garantir um *node* de *standby* para picos de demanda, justificando seu custo. Foi mencionada a ferramenta *auto resource tuning* como uma oportunidade para os times gerenciarem CPU e memória automaticamente com base no uso ([00:10:12](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.vznl4d83f)).
  - **Sumarização de Ações em Andamento e Concluídas**: As ações em andamento incluem a desativação de uma *app* descontinuada (\`pension backend credit\`), gerando uma economia mensal de 27, e a migração da versão de um RDS (Dexter), com uma economia mensal de 1.000. Outras ações incluem a migração de volumes de GP2 para GP3, com economia mensal projetada de 226, e a exclusão da instância de replicação DMS, com potencial economia mensal de quase 2.000 ([00:12:04](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.u2veh2y7arbe)). A otimização dos tipos de instância do *node pool* em *staging* foi concluída por Foundation, resultando em uma economia mensal de 636 ([00:13:32](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.pz2dpfn7lxrf)).
  - **Impacto Total e Esclarecimento de Escopo**: O impacto total das ações em andamento e finalizadas resulta em uma economia mensal de 3.600 e uma economia anual de 39.000. Carlos Henrique Esquinelato questionou o escopo do comitê em relação às renovações de contratos de plataformas do *marketplace* AWS ([00:13:32](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.pz2dpfn7lxrf)). Jefferson Schwantes esclareceu que o foco do comitê está estritamente no consumo de serviços Cloud AWS, e não em contratos de *marketplace*, embora estejam abertos a que informações sobre redução de contratos sejam compartilhadas durante o *open space* ([00:14:56](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.q7mvhwsikpt5)).
  - **Discussão sobre a POC Level 4 e Próximos Passos**: Carlos Henrique Esquinelato demonstrou interesse no *status* da POC Level 4, para rastrear uma potencial contratação ([00:16:43](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.niudvwleb0zb)). Rafael Leonardo informou que a equipe tem mais uma semana de acesso à plataforma para testes, após o que precisarão tomar uma decisão de contratação com base na economia observada. Rafael Leonardo destacou que a ferramenta é paga sobre o valor economizado, e que já conseguiram 3,5 de economia na fatura AWS em uma semana de POC ([00:17:35](https://docs.google.com/document/d/1Rc0RxVubnpBOZZ8TlTqOv6vcLwdgRYT-uqSBuEW-IwY/edit?ouid=108913238464406425154#heading=h.q6hsrsimvc78)).

### Próximas etapas sugeridas

*Não foram encontradas próximas etapas sugeridas para esta reunião.*

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Stk5NYoijr0HutSqBRxfDxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 26 de fev. de 2026

## Comitê FinOps - Sync - Transcrição

### 00:00:00

   
**Julia Franco Grimaldi:** Boa. Eh, então, começando aqui mais um comitê. Hoje, eh, a gente vai passar na segunda quinzena do mês. Então, a gente vai falar um pouco mais sobre ações que a gente fez, ações finalizadas, eh, e algumas oportunidades que a gente tem. Eh, então, como eu disse, a gente vai passar por oportunidades mapeadas, ações que a gente teve em andamento, reduções que a gente teve em fevereiro e um open space ali, se vocês quiserem trazer algum caso ou discutir alguma coisa. orientações gerais que a gente passa aqui todo comitê, a gente tem o canal do Slack, que é o Techcloud Finops Releases. Então, se vocês não tiverem lá, eh, ou quiserem adicionar alguém, pode adicionar. A gente tem uma label no gira que é finops action item, eh, que a gente tá pedindo, se vocês abrirem algum card de FINOP de redução, eh, adicionem esse essa label, porque a gente tem um dashboard também, que é esse de eficiência de custos, onde a gente consegue acompanhar todos os cards que estão abertos com essa label. Eh, então é bem importante pra gente manter o track. Eh, a gente tem uma planilha de sumarização que é essa de ações de FINOPS 2026. Eh, é lá que a gente tá coletando todo o progresso que a gente tá fazendo com as reduções.  
   
 

### 00:01:24

   
**Julia Franco Grimaldi:** Então, todas as ações que vocês fizerem, por favor, adicionem lá pra gente conseguir eh no final do mês a gente conseguir ver tudo que foi reduzido. Eh, todos os dados que a gente trouxer aqui, a gente consegue ver no CCM lá no DataDadog. Então, se vocês quiserem eh replicar ou quiserem investigar algo mais, só usar lá. E a gente espera que tenha bastante participação e colaboração de vocês aqui também. Eh, passando por oportunidades mapeadas, eh, eu trouxe algumas aqui para não ficar algo muito extenso e a gente acabar não olhando para nada eh em detalhe. Eh, a gente tem uma oportunidade aqui de otimização de custos com security hubsor em stage. São duas ferramentas que tão com o time de SEC. Eh, eu cheguei a conversar com o Paulo lá de SEC e ele falou que ia dar uma olhada, mas são duas ferramentas que a gente tem algumas coisas ativadas ali dentro que talvez não são necessárias em stagaria uma redução bem boa de custos pra gente. Eh, as duas próximas é otimização de recursos no namespace do CUB System e deleção de volume sem utilização. Essas duas são oportunidades aqui para foundation. As duas a gente já tem tarefas criadas aqui, eh, e a gente vai priorizar nas próximas sprints.  
   
 

### 00:02:58

   
**Julia Franco Grimaldi:** Eh, uma delas é recurso ocioso ali dentro do Cubstem por, enfim, falta de otimização ali no recursos que a gente tem no nossos workloads. E a deleção de volumes, a gente vai seguir e conversar com os responsáveis de cada de cada volume, de cada conta, pra gente seguir com a deleção, porque esses volumes ali estão sem utilização. E o último que é pro time de data, que é a deleção das instâncias RDS sem utilização. Eh, essa foi uma recomendação do CCM e não necessariamente ela é verdade para todos os casos, mas ele pega ali todas as instâncias que tão com deixa eu ver minha colinha aqui. Eh, zero conexões. Então, de novo, não necessariamente são instâncias que precisam ser apagadas porque estão sem utilização, mas é bom dar uma olhada porque tem um custo bem alto ali. Seguindo também com oportunidades mapeadas, a gente falou no último comitê que a gente tava fazendo uma poque com a Level 4, eh, que usa machine learning para fazer algumas recomendações, eh, de redução ali de custo. e a gente fez algumas, a gente tá em andamento ali com alguns finds que a gente encontrou. É, a gente tem um potencial de saving só na conta de staging de 12.000 1000 por mês ali com todos os finds que ele trouxe pra gente.  
   
 

### 00:04:27

   
**Julia Franco Grimaldi:** Eh, a gente seguiu só com alguns. Eh, o de otimização de custos com Security Hub Inspector, como eu disse antes, eh, já tô conversando com o Paulo e a gente tá vendo, mas ele traria ali uma redução de 1000 eh 115 por mês. Eh, não necessariamente esses custos também tão certos, tá? Mas é o que eu peguei ali da plataforma, mas geralmente a gente pode seguir, talvez não com todas as recomendações que ele dá pra gente, então talvez o custo fique menor que isso, mas eh é o que ele traz. A gente também tem otimização de chamadas de getric data API do Cloud Watch, que é o que o Rafa tava olhando agora no começo. Eh, a nossa integração do datadog com a WS faz chamadas para essa PI, eh, para pregar as métricas dos serviços e a gente faz numa periodicidade e para muitos recursos para todas as regiões, então ela custa bastante. Então, otimizar essas chamadas traria ali uma redução de 1000 por mês. Eh, otimização nos tipos de instância do núcleo staging. Eh, a gente tinha um node pool que tava com um tipo de máquina ali que talvez não era muito otimizada. Eh, a gente tinha CPU ali que não tava sendo utilizado.  
   
 

### 00:05:45

   
**Julia Franco Grimaldi:** Eh, então ele trouxe ali uma recomendação pra gente eh melhorar o tipo de máquina que a gente tinha. a gente já fez esse esse essa recomendação, vou trazer no final, mas ele traz ali um custo de 636 por mês. Eh, e o último é deleção de uma uma instância de replicação sem utilização lá em staging, que é de data, uma instância do DMS. Então, era uma instância ali que não precisava mais eh estar de pé e a gente acabou diminuindo o tipo de eh mudando o tipo de instância para uma instância menor e ele traria um custo eh uma redução de 1912 por mês. Só que acabou que a gente provavelmente vai excluir essa instância porque ela não tem utilização, então vai trazer até um uma redução maior do que isso. É, passando em custo agora de contêiners, essa é uma visão que a gente tem no perfect scale. É, ele traz ali pra gente tudo que a gente tem de ocioso, de recursos ociosos dentro do dos nossos clusters. Aqui a gente tem uma visão de todos os clusters que a gente tem, então todos os ambientes e a gente tem todos eles 14.000 de de desperdício ali com os nossos recursos. Eh, obviamente o mais uma o maior assim é em produção que a gente tem 10.000 de desperdício.  
   
 

### 00:07:18

   
**Julia Franco Grimaldi:** Eh, e eu vou entrar em mais detalhes na conta de produção. Essa é uma visão que a gente tem no CCM. Pegando os últimos 3 meses, a gente teve um gasto com cubernes de 48.000. Eh, e desses 48.000, 23.000 são recursos ociosos. Eh, e ali embaixo a gente tem uma visão do cluster de produção. Eh, e dá pra gente ver ali o CPU usage request, memory user e request. E dá para ver que a gente tá bem abaixo do que a gente pede. Então, a gente tem 12% só de utilização em CPU e em memória a gente tem 49%. Então, o resto desses recursos tá ali eh só gastando. E passando uma visão agora por namada no porquê desses gastos, né? A gente tem ali os três maiores, é, eh, Cub System, que é daqui de Foundation. E eu vou entrar em mais detalhes do porque que a gente tem esse gasto tão grande. Eh, a gente tem esse pré PQ e consignado, que também tá ali um pouco alto, tem só 0,58% do do que ele tá pedindo.  
   
 

### 00:08:37

   
**Julia Franco Grimaldi:** Ele tá utilizando só 0,58% de CPU. outro de CUB monitoring que também é aqui de foundation e o resto também tá bem alto de core precificação e consignado, feature platform, airfow people a gente tem um custo alto, mas também é algo até perigoso porque se vocês forem ver ali em memória, nesse que tá vermelho aqui, ele tá consumindo mais do que ele tá pedindo. Então é bem bem perigoso de até ter um out of memory ali e dar algum problema no workload. E trazendo agora uma visão eh que fala pra gente a tribe de quem é dono desses namespaces e dessas apps. Então como eu disse, foundation ali, a gente tá com o Cubstem, que tá gastando bastante com esses recursos ociosos. Depois a gente tem data auto equity, eh então é bastante coisa. E trazendo uma visão agora também dos cinco maiores, das cinco maiores apps que que estão com esses recursos ociosos, eu quis trazer aqui um gráfico com uma visualização de custo versus utilização para pra gente ver realmente que que talvez não precise de tudo isso. Eh, então a gente tem aqui o préq consignado, que o custo dele é quase $1.500, 00, só que se a gente for ver o uso dele tá bem baixo, então daria para otimizar isso e a gente diminuir o custo.  
   
 

### 00:10:12

   
**Julia Franco Grimaldi:** Eh, seguido pelo core, que também tá um pouco alto e a utilização também nem na metade. é o precificação e consignado também e com um com usedo. O node STD over provisioning, que é aqui de de foundation que eu falei que eu ia explicar, a gente tem um workload que o trabalho dele é realmente ficar ocioso e não ter nenhuma utilização. O trabalho dele é guardar um node, então ele precisa de bastante recursos para ele consumir um node inteiro. Eh, e se caso algum workload do cluster precise de um node novo, ele sai e dá espaço para esse workload. Então, o trabalho dele é realmente ficar ali em standby até alguém precisar, por isso o custo dele. Eh, e a gente também tem o Airflow People, que tá consumindo bastante também e o uso tá bem baixo. É, a gente sempre traz esses esses custos de contêiner e otimização, porque é bastante coisa e é algo que dá para pros times fazerem, pra gente poder diminuir bastante o custo. A gente hoje a gente tem o auto resource tuning, que faz o gerenciamento de recursos para vocês automaticamente. Então ele gerencia CPU e memória, eh, baseado ali no no uso ao longo do tempo. Então, é uma oportunidade legal para poder rever esses recursos e como eles estão sendo utilizados, mas também dá para vocês olharem ali no CCM até no no Datadog para ver como esses circuitos estão sendo utilizados, se e se vocês podem diminuir o o que tá sendo pedido ali.  
   
 

### 00:12:04

   
**Julia Franco Grimaldi:** E passando por ações em andamento, eh, a gente tem a desativação de uma app descontinuada, que é esse do pension backend credit, que foi feita aqui por Foundation. Eh, era uma app que não tava sendo mais utilizada e e precisava e ainda tava lá no cluster, eh, enfim, gastando. A gente teve um saving mensal de 27 e um saving anual de 279. Eh, a gente teve a migração do de uma de um RDS, a versão de um RDS do Dexter lá de Benefits. Eh, a gente teve um saving mensal de 1.000 e um saving anual de 10.000. A gente tá fazendo a migração agora aqui em foundation dos volumes de GP2 para GP3, porque eles trazem eh um pouco de redução de custo ali. Então, a gente espera ter um saving mensal de 226 e um saving anual de 2700. Eh, e como eu disse lá no começo, a gente vai deletar uma instância de de replicação lá do DMS, eh, que tá com o time de data e a gente vai trazer um saving mensal ali de quase $.000 e um saving anual de quase 20.000. E falando de ações finalizadas, a gente eh fez a otimização ali nos tipos de instância do núcleon em staging.  
   
 

### 00:13:32

   
**Julia Franco Grimaldi:** Foi aquela que a gente falou no começo, um node pool ali que tava com o tipo de máquina que não era tão otimizada. Eh, e a gente ajustou isso e teve um saving mensal de 636 e um saving anual ali de 6360, que foi feito aqui em Foundation. E é basicamente isso. Ah, e passando agora uma visão geral assim do que a gente vai ter baseado nessas ações que a gente falou aqui anteriormente, a gente vai ter um saving de 3.600 por mês e um saving anual de 39.000. Então, falando no geral ali das ações que tão em andamento e que já foram finalizadas. Eh, e por último, se vocês estiverem realizando algumas ações aí no time de vocês, por favor, falem com a gente, adicionem a ação na playdia de ações, eh, que é bem importante pra gente manter o track, e coloquem a label de finopction item nos cards lá do Gira pra gente poder acompanhar também. E é basicamente isso. Se alguém tiver alguma dúvida, quiser trazer algum comentário,  
**Carlos Henrique Esquinelato:** Eu vou, eu tenho uma dúvida, é que eh eu me esbarro, acho que nesse processo com as renovações de contratos ali de plataformas que estão no marketplace.  
   
 

### 00:14:56

   
**Julia Franco Grimaldi:** Угуm.  
**Carlos Henrique Esquinelato:** É, esses todas, eh, eu tenho uma que renova daqui 35 dias. Esse processo eu posso sinalizar para vocês ali, até para vocês terem ciência de do das mudanças de valores, se se eu vou ter reajuste, se vou ter eh eh oportunidade de redução. Então, esses processos eh que passam aqui na minha mão, é, eu tenho que sinalizar para vocês,  
**Jefferson Schwantes:** É, ah,  
**Carlos Henrique Esquinelato:** certo?  
**Jefferson Schwantes:** o foco do comitê aqui, eh, Henrique, tá muito naquilo que é a parte de consumo cloud, né?  
**Carlos Henrique Esquinelato:** Uhum.  
**Jefferson Schwantes:** Aquilo que a gente tá falando de de serviços mesmo,  
**Carlos Henrique Esquinelato:** Sim.  
**Jefferson Schwantes:** tá? Então, eh, a parte de de contratação, AWS, a gente pode estar ciente, mas não é algo que nesse comitê aqui, nesse momento,  
**Carlos Henrique Esquinelato:** Vai,  
**Jefferson Schwantes:** a gente tem alguma ação, digamos assim,  
**Carlos Henrique Esquinelato:** sim,  
**Jefferson Schwantes:** tá?  
**Carlos Henrique Esquinelato:** que me levantou essa dúvida, entendeu?  
**Jefferson Schwantes:** Aham.  
**Carlos Henrique Esquinelato:** Porque eu então tem entenderam onde que eu encaixava aqui, né?  
   
 

### 00:15:51

   
**Carlos Henrique Esquinelato:** Então, eh,  
**Jefferson Schwantes:** Aham.  
**Carlos Henrique Esquinelato:** na minha mão são esses, eh, contratos aí no marketplace. Mas beleza,  
**Jefferson Schwantes:** Boa.  
**Carlos Henrique Esquinelato:** Não.  
**Julia Franco Grimaldi:** Boa.  
**Jefferson Schwantes:** É porque aqui assim, a parte de a parte de que a gente tem colocado aqui como eh meta de  
**Julia Franco Grimaldi:** M.  
**Jefferson Schwantes:** redução e para aquilo que a gente tá olhando aqui em termos de escopo para esse comitê é muito consumo de serviços da WS mesmo, né? Então acaba que o os contratos que a gente paga através do marketplace,  
**Carlos Henrique Esquinelato:** อ  
**Jefferson Schwantes:** eu entendo que existe a negociação em paralelo acontecendo, depende de n áreas, né? Então assim, não é não é objeto hoje desse desse comitê falar sobre isso, tá? Só só para contextualizar,  
**Carlos Henrique Esquinelato:** Não.  
**Jefferson Schwantes:** mas se a gente,  
**Carlos Henrique Esquinelato:** M.  
**Jefferson Schwantes:** pô, se tu quiser em algum momento trazer aqui no no momento de open space aqui, compartilhar, ó, teve uma redução eh de um contrato, por favor, fica à vontade. Mas é só para alinhar a expectativa mesmo, tá?  
**Carlos Henrique Esquinelato:** Não, não, não é perfeito.  
   
 

### 00:16:43

   
**Carlos Henrique Esquinelato:** Acho que vai de eh em linha do com meu entendimento, né? Então acho que eu acompanhei aqui algumas,  
**Jefferson Schwantes:** Uhum.  
**Carlos Henrique Esquinelato:** eu f que tava focado aqui no no fazer um pente fino mesmo no no nosso uso, entender o que faz sentido, o que e o que não faz, né? e e fechando as torneirinhas ali. Eh, não,  
**Jefferson Schwantes:** Correto.  
**Carlos Henrique Esquinelato:** bacana para mim também capturar também informações eh de uso também me ajuda bastante aqui nas negociações. Então,  
**Jefferson Schwantes:** Uhum.  
**Carlos Henrique Esquinelato:** acho que é é super válido estar aqui para trocar com  
**Jefferson Schwantes:** Beleza.  
**Julia Franco Grimaldi:** Muito bom.  
**Carlos Henrique Esquinelato:** vocês.  
**Julia Franco Grimaldi:** E se caso vocês quiserem também adicionar alguém na reunião, podem podem adicionar se tiver faltando alguém ou se alguém não puder participar e quiser colocar outra pessoa no lugar também, fiquem à vontade.  
**Carlos Henrique Esquinelato:** Nando,  
**Jefferson Schwantes:** Boa.  
**Carlos Henrique Esquinelato:** eu tenho mais tem mais uma curiosidade.  
**Jefferson Schwantes:** A gente vai pode falar.  
**Carlos Henrique Esquinelato:** Eh, o Rafael comentou da da POC da Lev, lembro que eu acompanhei e ajudei viabilizar a assinatura do contrato.  
   
 

### 00:17:35

   
**Carlos Henrique Esquinelato:** Eh, por curiosidade, eh, até quando que vocês estão testando essa ferramenta? eh para ter eh aqui no meu radar se tá preparado para contratação ou não.  
**Julia Franco Grimaldi:** Eles liberaram a plataforma? Não lembro. Rafa. Pode ir.  
**Rafael Leonardo:** a gente tem mais uma semana de acesso à plataforma e aí, enfim, a gente vai na sequência precisar tomar uma decisão em relação a isso. Então, Puts, eu,  
**Carlos Henrique Esquinelato:** Sì.  
**Rafael Leonardo:** a Júlia, Mali, o Jefferson, enfim, a gente vai sumarizar as informações e aí tentar convencer você e a Fabrícia de que, pô, faz sentido a gente seguir. Cara, de largada em uma APOC em uma semana a gente tirou 3,5 da fatura da WS e a ferramenta custa só e o modelo de precificação é paga sobre o que você economizar. Então, se a gente não economizar,  
**Carlos Henrique Esquinelato:** Uhum.  
**Rafael Leonardo:** a gente não paga. Eh, pô, meio não tem por não,  
**Carlos Henrique Esquinelato:** Justo não. Beleza. Tô ficando no meu radar. Obrigado pela pelo contexto.  
**Julia Franco Grimaldi:** Show. Mais algum ponto, alguma dúvida?  
   
 

### A transcrição foi encerrada após 00:18:47

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
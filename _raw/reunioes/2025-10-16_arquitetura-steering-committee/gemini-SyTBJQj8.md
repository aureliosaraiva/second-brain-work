# ð Anotações  

 16 de out. de 2025

## Arquitetura: Steering Committee

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com)

Anexos [Arquitetura: Steering Committee](https://www.google.com/calendar/event?eid=NTI2NnFhc3RlaGJhM2RldjM0bmY2NWJudTRfMjAyNTEwMTZUMTMwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.hektwedpkm4r) 

  

### Resumo

Renato Zannon, Eduardo Costa e Aurelio Saraiva discutiram os desafios atuais na orquestração, incluindo a dificuldade em separar regras de negócio e a falta de um framework padronizado. Houve um debate sobre a orquestração genérica vs. específica, o papel da Loan Application como orquestrador e fonte da verdade, a granularidade dos passos e o controle, a necessidade de tracking e qualidade dos dados, e os modelos de dados atuais e replicação. Por fim, foram levantadas preocupações sobre múltiplas fontes de dados, a arquitetura assíncrona baseada em eventos e a controvérsia sobre a replicação de dados. Os participantes concordaram em criar um documento colaborativo para organizar as ideias e definir princípios, com os próximos passos focando na interdependência entre eventos, responsabilidades de produto/plataforma e orquestração.

### Detalhes

  - **Desafios Atuais na Orquestração** Renato Zannon destacou a dificuldade em separar regras de negócio cruciais de fases da interface e etapas de operação, o que levava à complexidade e soluções "hardcoded" ([00:00:00](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.6emyujo2n8dn)). Eduardo Costa complementou, mencionando que as soluções de orquestração existentes em produtos como Autoequity são "caseiras" e carecem de um framework padronizado, levantando a questão se a solução deveria ser um framework para facilitar o desenvolvimento ou um sistema de orquestração de alto nível para múltiplos produtos ([00:01:42](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.g64y7hy69up5)). Aurelio Saraiva enfatizou a necessidade de mapear os tipos de orquestração antes de definir soluções para evitar misturar regras de negócio e cair nos erros do passado.
  - **Visão sobre a Orquestração Genérica vs. Específica** Renato Zannon sugeriu que a solução de orquestração pode incluir ambos os caminhos: uma abordagem mais estruturada na Loan Application, independente do produto, e a simplificação da orquestração dentro dos produtos para fluxos de operação e interface ([00:04:25](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.bjdm5i1pnsci)). Eduardo Maçan definiu orquestração como ter uma identificação única para cada transação, um estado mínimo e um mapa de estados, com regras de negócio sendo chamadas externamente para decisões ([00:05:53](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.1z79aoa4r8iy)).
  - **Papel da Loan Application na Orquestração** Sergio Orugian Scudelari Telles expressou sua dúvida sobre o quanto a Loan Application deveria orquestrar, já que atualmente ela contém os passos do processo. Ele mencionou que, em benefícios, a Loan Application funciona como banco de dados e repositório, necessitando de consultas para entender o estado do contrato e reagir no front-end ([00:08:14](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.mdy7ufuyu7ya)). Aurelio Saraiva, por sua vez, sugeriu que o orquestrador deveria estar acoplado à Loan Application, reaproveitando seus fluxos, mas considerando outros cenários fora da Loan Application, como seguros e "fins e collection" ([00:09:22](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.fqwdi4xqton9)).
  - **Loan Application como Fonte da Verdade** Renato Zannon e Sergio Orugian Scudelari Telles concordaram que a Loan Application deve ser a "fonte da verdade" e um "reator de mudanças", mostrando um estado global e sumarizado da transação, mas não necessariamente indicando o próximo passo, que poderia ser definido por outra camada com critérios mais objetivos ([00:11:49](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.mrlnxi3q9v8c)). Sergio Orugian Scudelari Telles também apontou a mistura de orquestração e coreografia, onde em alguns momentos a decisão é passada para políticas, perdendo detalhes no orquestrador.
  - **Granularidade dos Passos e Controle** Sergio Orugian Scudelari Telles sugeriu que os passos da política deveriam ser mais atômicos para permitir maior poder de manobra e reprocessamento ([00:12:56](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.vm0m2h321upw)). Eduardo Maçan concordou, enfatizando que a solução de orquestração deve permitir visibilidade mais granular, independentemente do tamanho dos passos ([00:15:03](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.6xh3dttyktyv)). Renato Zannon alertou sobre os extremos de controle, mencionando que a plataforma de "autofin" é frágil por ser excessivamente controlada pelo produto, enquanto em outros cenários o produto abre mão do controle para a plataforma e depois precisa retomar ([00:14:03](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.3s4j53wfsda8)).
  - **Necessidade de Tracking e Qualidade dos Dados** Ana Lucia destacou a dificuldade de fazer o tracking completo dos "leads" em benefícios, o que gera perda de "leads" e grandes impactos na originação ([00:16:08](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.c3r7khy6wzqk)). Ela enfatizou que as plataformas devem orquestrar suas responsabilidades e devolver resultados, mesmo que o produto não precise dos detalhes, mas é crucial ter um status fácil de acessar para decisões rápidas ([00:17:31](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.1o6iupyr7wly)). Sergio Orugian Scudelari Telles corroborou, defendendo que o produto não precisa ser o dono do dado, mas deve ter o mínimo necessário, como o status, para saber o que aconteceu em cada passo e permitir análises diárias ([00:18:45](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.nk18hd90qmcg)).
  - **Modelos de Dados Atuais e Replicação** Renato Zannon apontou que os dois modelos de dados atuais na Creditas — produto com 100% dos dados ou produto sem dados, consultando a plataforma — são problemáticos. Ele defendeu que o produto pode ter réplicas das informações para performance ou análise, desde que a fonte autoritativa seja clara ([00:21:00](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.9tdureqm2t5s)). Eduardo Costa alertou que a replicação de dados exige maturidade para evitar uso incorreto, pois uma vez replicados, é mais fácil usá-los de forma errada ([00:22:08](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.flbs174s9eiu)).
  - **Desafios com Múltiplas Fontes de Dados** Thiago Goncalves expressou preocupação com a replicação de dados, mencionando que hoje a Creditas sofre com a mesma informação vindo de múltiplas fontes diferentes, o que dificulta a identificação da fonte autoritativa e a criação de produtos no ambiente analítico. Ele sugeriu a necessidade de mapear os domínios de dados para definir qual é a fonte autoritária para cada informação ([00:23:15](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.mlbpu01ta4ft)). Ana Lucia esclareceu que a replicação de dados pela BU deve ser apenas para o status resumido, não para os detalhes da decisão ([00:25:33](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.x6y62d5dp1qy)).
  - **Eventos e Arquitetura Assíncrona** Sergio Orugian Scudelari Telles e Eduardo Costa concordaram que o uso de eventos assíncronos é disseminado, mas há uma mistura de fluxos síncronos e assíncronos ([00:27:58](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.7wmci2qm2dzs)) ([00:31:31](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.gh6t9epy34sn)). Sergio Orugian Scudelari Telles também apontou a mistura de fluxos transacionais e analíticos no backend, sugerindo que eventos analíticos deveriam ser tratados por outras camadas como o BFF ([00:30:30](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.19mlyskf68yb)). Renato Zannon comentou que a confusão entre eventos transacionais e analíticos pode ser resolvida com uma melhor estruturação, usando o CDP para eventos de usuário e o Kafka para eventos transacionais.
  - **Controvérsia sobre Replicação de Dados** Aurelio Saraiva divergiu sobre manter cópias locais de dados da plataforma, defendendo que cada serviço deveria ter apenas seus próprios dados, com replicação limitada a casos de performance ou contextos específicos e bem controlados, como o Person e o Alf ([00:32:47](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.xilrj6e2n7h3)). Ele argumentou que a replicação generalizada pode levar a problemas de maturidade, onde dados locais são usados como fonte da verdade e as informações não são aplicadas corretamente na fonte original ([00:34:03](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.6ngkwzt22kby)).
  - **Argumentos Contra e a Favor da Replicação** Thiago Goncalves concordou com Aurelio Saraiva, criticando a criação de eventos Kafka para o front-end em benefícios e reforçando a necessidade de definir claramente qual evento é comportamental e qual é transacional ([00:36:12](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.filwrh3mp6w5)). Renato Zannon, por outro lado, defendeu a replicação de dados para resiliência e performance, usando o exemplo do produto autofin, que é frágil por depender muito de consultas a serviços externos ([00:37:28](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.48duc250seqf)). Ele argumentou que uma arquitetura "event driven" naturalmente implica em replicação de dados ([00:38:54](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.4t59kg1gc9pc)).
  - **Desafio do Equilíbrio na Replicação de Dados** Aurelio Saraiva defendeu a necessidade de estabelecer regras claras sobre a replicação de dados, permitindo-a apenas quando realmente necessário e com exceções bem definidas, para evitar a proliferação de fontes de dados e a perda de controle ([00:40:09](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.2z2wux2zgyhh)). Eduardo Maçan reforçou a importância de ter uma metrificação do ponto de vista do cliente e algum nível de "cache" e análise local para dados em trânsito, enquanto a plataforma permanece como a fonte da verdade para dados em repouso ([00:42:11](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.kpiv5sble69a)). Ana Lucia concluiu que o ideal é encontrar um equilíbrio entre ter todos os dados armazenados localmente e não ter nada, sugerindo que uma discussão é necessária para definir o que é "saudável".
  - **Próximos Passos e Definição de Princípios** Ana Lucia sugeriu a criação de um documento colaborativo para organizar as ideias discutidas e buscar convergência em pontos chave na próxima reunião ([00:44:58](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.5u4gp5tvmccx)). Eduardo Maçan concordou, propondo que o resumo dos tópicos da reunião seja o ponto de partida para o documento ([00:46:25](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.h3dc0gr50cht)). Aurelio Saraiva destacou que os temas discutidos – replicação de dados, eventos e orquestração – são problemas diferentes, mas Renato Zannon argumentou que eles são interdependentes e precisam ser trabalhados juntos, começando pela questão dos eventos e responsabilidades entre produto e plataforma antes de abordar a orquestração ([00:46:25](https://docs.google.com/document/d/1WM01l6eU1pW9Niien8jVDC6RuxWA9hbPcKCSyTBJQj8/edit?ouid=108913238464406425154#heading=h.h3dc0gr50cht)).

### Próximas etapas sugeridas

  - Ana Lucia e Eduardo Maçan criarão um documento com o resumo dos principais tópicos discutidos para organizar as ideias.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=91OJzIex-nMPuzyXujLyDxISOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 16 de out. de 2025

## Arquitetura: Steering Committee - Transcrição

### 00:00:00

   
**Sergio Orugian Scudelari Telles:** Ah.  
**Renato Zannon:** Eh, então eu acho que só uma reflexão rápida de onde na minha vez falhou meu passado tentar fazer isso. A gente tinha dificuldade eh de separar o que que é regra de negócio crucial do produto. Então, eh, quais são os requisitos para uma determinada fase, de fato, para que a gente considere, por exemplo, que a pessoa pode ter o crédito analisado ou que o crédito foi aprovado, pode ter formalização, etc. separar isso de uma noção de fases na interface e etapas da operação. Então, as duas coisas acabavam se misturando e aí a complexidade subia muito, porque a gente tentava instrumentar a interface do cliente eh de um jeito eh complexo e acabava desistindo, fazia uma uma estera hardcod.  
**Sergio Orugian Scudelari Telles:** M.  
**Renato Zannon:** Eh, e as demandas da operação acabavam colocando mais pressão sobre essa essa orquestração para que a gente criasse filas paralelas, porque a gente quer fazer determinados eh experimentos aqui, a gente quer começar a prender moto, mas tá só três pessoas que aprender moto, enfim, essas duas essas duas coisas ficavam se misturando. Então, minha minha visão aqui que a gente talvez tenha que pensar em eh classificar isso, tipo, cara, que que é essencial e crucial como requisito do produto de fato eh paraa evolução da Lication e que é só a fase da operação ou só como a gente escolheu mostrar essas fases pro cliente lá na ponta.  
   
 

### 00:01:42

   
**Eduardo Costa:** Eh, boa. Falando um pouco mais do que o Massa comentou sobre o trabalho que tá sendo feito lá em Autoequity e melhorar a estrutura de orquestração, hoje o que tem lá em Autoequity, assim como outros produtos, é uma solução de orquestração muito caseira, né? Então, não existe uma ferramenta de mercado. Eh, de fato são sistemas ali que usam eh processos do CAFC, do SQS, tem uma certa organização. E no primeiro momento, o trabalho que tá sendo feito ali é muito mais de organização e padronização de como deve ser o sistema de orquestração. É como se fosse, entre aspas, o pessoal tá tentando construir tipo um framework, sabe? onde você consiga definir as entradas, você consiga eh converter eventos externos em eventos de domínio e aí você tente separar os uses, uma estrutura onde ele já consegue consiga coletar métricas e talvez até gerar algumas lições posteriormente. Mas tudo isso tá sendo feito muito ainda no que é eh necessário e o que precisa ser feito para o meu produto, né? Eh, aí eu queria até entender com vocês se quando a gente fala de orquestração, eh, a gente tá discutindo qual dos dois caminhos, né? Um seria um, talvez um framework, acreditas, onde qualquer um pudesse, eh, implementar ele e assim facilitar o desenvolvimento de uma orquestração, só que a gente ainda teria processo de orquestração bem separado entre os produtos.  
   
 

### 00:03:12

   
**Eduardo Costa:** ou talvez um sistema de orquestração que olhasse mais alto nível, que talvez pudesse reagir até mais de um produto, sabe? Então, eh, pensando lá que uma Low Application é uma entidade que suporta múltiplos produtos, se a uma das ideias seria ter uma orquestração, talvez num alto nível, que ela pudesse, ser mais genérica, né, e não a gente sempre replicar os mesmos fluxos de crédito, formalização, contrato para cada um dos produtos. Então, acho que vocês podem comentar mais o que já tinha sido discutido ou a gente vai comentando aí também sobre essas duas opções.  
**Aurelio Saraiva:** É, eu só vou chovendo uma olhada do do Zanon ali, né?  
**Sergio Orugian Scudelari Telles:** M.  
**Aurelio Saraiva:** Mas eh acho que a gente precisa mapear os tipos de orquestração antes, tá? Porque se a gente não define claro isso, sabe? A gente vai misturar o que que é o regra de negócio de estrutura de decisão, tá? Como por exemplo, lá em falência risque, eu tenho uma estrutura de decisão, às vezes eu tenho uma estrutura de decisão dentro de um aplicativo, né, dentro de uma de uma solução e não é eh e não é workflow de de negócio às vezes, né? Claro.  
   
 

### 00:04:25

   
**Aurelio Saraiva:** E aí a gente tem claro ali, beleza, eu quero orquestrar tela, eu quero orquestrar fluxos, né? Eh, no meio do meu da minha orquestação, eu deveria influenciar, por exemplo, numa numa regra de decisão, não? Então assim, se a gente não tiver claro essa esses mapeamentos aí, né, do que é, eh, a gente vai olhar de forma muito genérica, né, e aí a gente vai cair no mesmo erro do passado e não conseguir encontrar uma solução, sabe? Ou a gente vai achar uma solução extremamente eh flexível demais e no lugar, tá? Então, preciso de fazer esse mapeamento antes, né? Eh, antes de falar qualquer solução,  
**Renato Zannon:** É, indo eh talvez reagindo ao ponto do Edu, eh eu acho que a gente ainda não tem a resposta do, Mas pessoalmente, eu acho que a gente pode acabar num cenário em que a resposta de A ou B vai ser sim, que é os dois, do tipo de talvez ter eh, por exemplo, a loa application reagindo de forma mais eh, não vou dizer hardc, mas um pouco mais estruturada, independente do produto. E aí a gente definir ali uma máquina de estado que deve evoluir eh meio com algumas invariantes, independente de qual cenário ou talvez uma condicional ou outra que a gente possa configurar na própria low application, dependendo do produto, sei lá, jurídico só tem um comic, sei lá, coisa do tipo.  
   
 

### 00:05:53

   
**Renato Zannon:** Eh, mas eu também enxergo e espaço pra gente simplificar a implementação e de orquestração dentro dos produtos para cenários que sejam ou de workflow da operação ou de workflow de interface, que a gente ainda vai querer fazer essa reação de eventos e esperar coisas acontecerem e tal. Eh, eu só eu concordo bastante com a aqui que acho que a gente não deve se prender a pensar numa ferramenta só e um método só para dois tipos de coisas, porque senão acho que a gente cai no na armadilha do Camunda lá de tentar resolver tudo num lugar só.  
**Eduardo Maçan:** Eh, eu levantei mão por duas coisas. Uma para dizer que o que na minha cabeça vem quando eu penso em orquestração, que é a gente ter ali uma para eh para cada transação, enfim, que a gente tá acompanhando, que a gente tá orquestrando, a gente tem uma identificação única, né, pra gente poder saber todas as as coisas que estão em andamento, ter um um estado mínimo e, sei lá, o mapa de quais são os estados que vão ser eh eh pelo pelos quais aquela transação vai passar. E as regras de negócio, decisões e etc. Eh, na minha cabeça, elas são chamadas para alguma coisa externa que dá um true or false, se vai paraa frente ou não, sabe?  
   
 

### 00:07:18

   
**Eduardo Maçan:** Não, dentro da dessa estrutura mínima de de orquestração. Isso é é o que vem na minha cabeça. Não tô dizendo que é o que o modelo que a gente tá aqui, mas é a minha definição de orquestração quando eu penso. E eu ia, eu tinha levantado a mão, achei graça, porque eu ia falar pro Sérgio, né, que a gente tava falando com a com a Naal Lu, né, que eles passaram por lá e o Sérgio tinha uma série de insightes sobre as dificuldades que eles tiveram implementando a orquestração lá. Então, meu segundo ponto era falar, pedir pro Sérgio falar e ele ergueu a mão na sequência. Então, tô, encerro aqui a minha participação.  
**Sergio Orugian Scudelari Telles:** Oi, pessoal.  
**Ana Lucia:** O Sérgio vai falar o Sérgio vai falar que nem o Sérgio.  
**Sergio Orugian Scudelari Telles:** Bug Sérgio falaria que os fluxos são iguais.  
**Eduardo Maçan:** Ah, é, inclusive a partir de agora você é o Teles, tá? Porque eu tentei convidar você para essa reunião, quase que chamei o Sérgio. O, o, Sérgio.  
**Sergio Orugian Scudelari Telles:** Por que que nós estamos tendo dificuldades?  
   
 

### 00:08:14

   
**Sergio Orugian Scudelari Telles:** O, eh, o que eu o que eu ia falar, beleza, ser Omni Channel, eu acho que é um requisito ali de arquiteturas, deveria ser multitante ou não o que nós estamos fazendo para atender os produtos, né, múltiplos produtos aqui dentro. Mas a minha dúvida, eu levantei a mão porque o Zanon falou da LAN Application. Então, a minha maior dúvida dúvida eh minha maior dificuldade aqui em entendimento é o quanto a L application deveria orquestrar, né? Porque hoje a gente tá fazendo com que a LAN Application tenha os steps lá dentro e a gente trabalha em cima dos steps da Lication. Até brinco que lá em benefícios o meu banco de dados é L application. Eu falo: "Meu repositório é aluno, eu tenho que bater lá para saber o que de o que aconte, né? Qual é o estado daquele contrato? Quais são as steps que eles estão para eu reagir no front end? Lógico, o front end deveria pedir para o backend qual status e ele deveria montar ali o fluxo baseado no nesses steps configuráveis ou não.  
   
 

### 00:09:22

   
**Sergio Orugian Scudelari Telles:** Mas quando a gente fala dessa plataforma, o quanto que a no application tá tá acoplada nela? Essa pergunta vai para pro pro Edu, pro Aurélio, pro Zanon, para vocês estão aqui mais tempo, vocês tem todo o contexto dela, porque eu acho que quando a gente discute essas opções, a Licate tá acoplada nela, sabe? Então, tipo, deveria estar, ela vai estar, se ela vai estar, como que ela deveria reagir ao que a gente tá pensando aqui?  
**Ana Lucia:** Eu não vou responder não. Pode ficar à vontade. Eu ia fazer outra coisa.  
**Eduardo Costa:** M.  
**Aurelio Saraiva:** Tá, vou vou reagir ao rapidinho. Então, eh assim, eh minha minha visão, S, eu acho que o orquestrador deveria de certa forma tá acoplado a application e reaproveitar esses fluxos lá dentro, tá claro, cada um com sua particularidade e a gente orquestrar isso talvez  
**Sergio Orugian Scudelari Telles:** Так.  
**Aurelio Saraiva:** num orquestrador de fluxo, né? E a application ser eh alguma coisa rodando tipo um side card da de um aplication, tá? Não necessariamente dela, tá? eh que ela pudesse se apoiar, né?  
   
 

### 00:10:37

   
**Aurelio Saraiva:** Eh, só que eu acho que beleza, a Long Application é apenas um cenário, a gente pode ter outro cenário que a gente vai precisar ainda de soluções que não seramente aplication. Se eu for olhar, por exemplo, para seguros, eu tenho outras eh outras estruturas que não necessariamente tá na vol. Se eu for olhar para eh fins e collection, né, eu tenho outras estruturas também que não tá acessada a application. Então, eh, quando a gente tá falando de originação, talvez funcione muito bem ali, mas eu acho que a gente tem que pensar um pouquinho mais amplo ali e depois talvez sim ver as oportunidades se a gente puder conectar um pouco de plataformas, né, se a gente conseguir avançar e paralisar algumas coisas, né? Eh, eu acho que poderia fazer sentido, tá?  
**Ana Lucia:** O que eu ia trazer, desculpa, ficou chinosa.  
**Renato Zannon:** Eh, pera lá.  
**Ana Lucia:** Não, não ia mudar.  
**Renato Zannon:** Não, eu só só comentando por alto, acho que eu concordo eh em boa parte com o Aurélio. Eh, só comentando que eu enxergo hoje que talvez não esteja correto, mas que um orquestrador deve ter o objetivo de fazer a Low Application avançar, mas não necessariamente esse orquestrador é a low application.  
   
 

### 00:11:49

   
**Renato Zannon:** Eu enxergo a low application muito mais como eh um reator de mudanças e mostrando um estado global, né? um cenário que a gente tem muitas aplicações dispersas. A L application é onde me dá um cenário sumarizado de qual que é o estado daquela daquela transação, mas é exato.  
**Sergio Orugian Scudelari Telles:** Fonte da verdade.  
**Renato Zannon:** Ela é a fonte da verdade. Ela é, sei lá, por exemplo, vai me dizer se já foi um crédito, já teve um crédito aprovado ou não. Não necessariamente eu preciso bater em crédito para saber que isso aconteceu. Eh, mas não necessariamente vai ser ela que vai me dizer que que eu preciso fazer a partir de agora. Eh, talvez tenha cinco coisas possíveis que eu poderia fazer depois disso que tão no papel do produto, utilização de fluxo que a gente que a gente pode ou não fazer. A application não vai me dizer qual que é a próxima. Ela vai talvez me dizer o que que tá pendente e aí eu tenho uma outra camada que tem uma decisão um pouco mais objetiva de qual deveria ser meu próximo passo por outros critérios.  
**Sergio Orugian Scudelari Telles:** OK. É, beleza. Eu acho que benefícios foi nesse caminho, tá?  
   
 

### 00:12:56

   
**Sergio Orugian Scudelari Telles:** foi bem nesse caminho. Eh, o único ponto, só antes de, né, continuar, eh, é que hoje a gente orquestra o fluxo em alguns steps e a gente faz coreografia em outros steps. Tem uma mistura, sabe? Então a gente passa a decisão em alguns momentos, por exemplo, para as políticas, que aí tem fluxos complexos ali dentro pra gente receber resposta e quando a gente recebe a gente perdeu a orquestração. Tipo, não é que perdeu, mas a gente perdeu detalhes das informações, sabe? ali dentro do nosso orquestrador. Talvez essa discussão já tive várias vezes até com o Edu, a gente falou um pouco no imperso, era ter steps menores dentro da política e o orquestrador chamar eles de forma mais atômica, sabe? Pra gente ter um um mapeamento melhor do do que tá sendo orquestrado ali. Porque hoje o nosso orquestrador, né, que a gente chama lá do BPL, ele faz alguns passos, aí ele joga pra política. a política faz um caminho longo também lá dentro para depois retornar, sabe?  
   
 

### 00:14:03

   
**Sergio Orugian Scudelari Telles:** Talvez deveria ser mais atômicos essas chamadas para ficar mais pra gente poder ter mais poder de manobra, sabe? E reprocessamento ou eh eh essas coisas. Era só isso.  
**Renato Zannon:** Só, só para tirar, só para ver se eu entendi. É, que você tá dizendo é que tem uma certa parte do processo que meio que o produto abre mão do controle que passa pra plataforma e depois tem que voltar pro produto de novo, tá?  
**Sergio Orugian Scudelari Telles:** Isso. Por exemplo, da, por exemplo, da parte de biometria, é um dos casos, tipo, o própria política vai bater na plataforma também, sabe, para validar, fazer validações.  
**Eduardo Maçan:** Ne.  
**Sergio Orugian Scudelari Telles:** Mas a e a gente não tá fazendo isso. A gente deveria também fazer isso para saber o que tá acontecendo.  
**Eduardo Maçan:** Mas assim, isso é uma coisa que a gente pode eh fazer orquestração. Ainda tem um passo muito grande, né? No final das contas é o que você tá dizendo.  
**Sergio Orugian Scudelari Telles:** Isso é isso.  
**Eduardo Maçan:** E de repente debater eh como é que a gente depois quebra o esse grande passo em passos menores.  
   
 

### 00:15:03

   
**Eduardo Maçan:** Mas eu acho que assim o o a solução de orquestração que a gente tá discutindo é a mesma, independente do tamanho do dos passos na Mas eu concordo com você.  
**Sergio Orugian Scudelari Telles:** Perfeito. Perfeito.  
**Eduardo Maçan:** Acho que o ideal seria ter visibilidade mais granular, né?  
**Sergio Orugian Scudelari Telles:** Uhum. Perfeito.  
**Aurelio Saraiva:** É só reaj Não, pode lá.  
**Sergio Orugian Scudelari Telles:** Таменo.  
**Renato Zannon:** É, e até no passado, eu acho que, perdão, não, só o comentário em cima disso, eh, a gente já fez o extremo oposto também, que é, por exemplo, no no cenário de altofim, que a gente tem o produto  
**Ana Lucia:** M.  
**Renato Zannon:** que é quase um babysitter da plataforma e fala: "Não, vou pegar isso, mandar para cá". Depois eu pego isso, mando para cá. e faz uma cola gigantesca porque a plataforma em si não autônoma nem nada. Eh, então acho que tem os dois extremos a gente tem que achar o ponto ótimo aí desse nível de controle versus quanto que a plataforma e é autônoma.  
**Aurelio Saraiva:** Eh, só que per rapidinho que assim eh a medida que a gente avançar aqui no estudo, talvez a gente, eh, identifique que a gente tem que modificar como por exemplo algumas plataformas orquestram e devolvem resultados, tá?  
   
 

### 00:16:08

   
**Aurelio Saraiva:** Por exemplo, talvez a gente tenha que repensar como falich está estruturado pra gente não perder o controle tão rápido, pra gente ter mais informações. Eu não preciso saber exatamente o que que aconteceu lá dentro, né? Mas eu preciso ter um um fluxo, talvez um pouco mais claro do meu produto sobre o que tá eh sobre estátu, execuções e tudo mais, né? Então, talvez a gente reflita e acabe gerando alterações no como a gente funciona hoje em alguns pontos, né?  
**Sergio Orugian Scudelari Telles:** Perfetto. M.  
**Aurelio Saraiva:** Acho que na luta  
**Ana Lucia:** O meu ponto era um pouco sobre isso, que eu acho que é uma segunda dor ali em benefícios, que é o tracking do que tá acontecendo com aquele lead. É muito difícil da forma como tá hoje, a gente ter o tracking completo do lead. E o nosso produto ali, ele é muito sensível. A gente sabe, já foi feito estudo, que o lead time do desembolso ele importa, porque pessoa que quer empréstimo, ela vai na CTPS, ela falou: "Quero empréstimo, ela começa a jornada com várias IFs e a primeira que coloca o dinheiro na conta dela, ela fecha. Então, se a gente demora para pegar um problema e etc, tem uma boa parcela de leads que a gente perde, né, pro mercado, que é a pessoa fecha antes, compromete a margem, na hora que a gente vai fazer a verbação aqui, a gente toma toco.  
   
 

### 00:17:31

   
**Ana Lucia:** E a, o fato da gente hoje não ter uma visão clara de tudo que tá acontecendo em todos os steps pra gente pegar os problemas rápido e corrigir, gera impactos assim muito grandes de originação. E aí eu vejo muito essa questão de, ah, mas é a plataforma que tá fazendo o negócio X, tá? A plataforma ela, eu acho que ela, eu concordo muito com uma visão do Zenão, o produto não pode ser babysitter e ficar orquestrando a plataforma, ela tem que ser, se ela é responsável por biometria, tudo relacionado à biometria, ela tem que orquestrar e ela tem que devolver o resultado. Só que a galera não quer salvar esse resultado, não. Esse resultado tá lá na plataforma, tá bom, gente? O resultado, a gente não quer enquanto produto saber o detalhe de como é que a gente chegou numa aprovação, numa reprovação. Tá tudo bem, mas a gente tem que ter em algum lugar fácil para saber se foi aprovado ou foi reprovado na biometria. Não dá para eu esperar dois dias para chegar numa análise do que aconteceu, sabe? Então, eh, é um pouco disso.  
**Eduardo Maçan:** Sì.  
**Ana Lucia:** E o outro ponto que eu compartilhei com vocês, que é a obrigatoriedade dos passos. A galera não tá obrigando os passos.  
   
 

### 00:18:45

   
**Ana Lucia:** Ah, isso aí vai paraa plataforma. e segue e pá. Aí você orquestrou o fluxo inteiro e espera que uma política de risco valide obrigatoriedade de campo. Não, a política de risco não tem que validar a obrigatoriedade de campo. A política de risco tem que avaliar o risco, né? Então tem essas confusões que eu acho que no momento que a gente estruturar um documento para pros times, a gente precisa ser explícito, sabe, nesses pontos também. M.  
**Sergio Orugian Scudelari Telles:** Concordo. Essa é uma das dores também que eu que eu sinto. Tipo, quando é, vou só puxar rapidinho, Thago.  
**Eduardo Costa:** Yeah.  
**Sergio Orugian Scudelari Telles:** Só só esse ponto. Uma das dores que eu sinto em benefícios eh nós não devemos ter os detalhes dos dados. Eu tenho também bastante discutido isso com ALU. A gente não precisa ser os donos dos d o dono do dado, mas a gente poderia ter o mínimo necessário, só o status para saber o que aconteceu naquele passo. Porque, por exemplo, eh, passou por nós agora Tia de forma unificada.  
   
 

### 00:19:59

   
**Sergio Orugian Scudelari Telles:** A gente, essa informação não é nossa, tá naquisition, eles têm todos os leads, os detalhes. Se eu quiser saber os detalhes, eu dou um get pelo ID. E eu tenho o ID do meu lado, mas para eu fazer uma análise para saber se a origem daquele BPL veio do de for unificado de forma estática, fazendo uma query no meu banco para mostrar, eu não consigo. Eu sempre dependo de uma análise ali em runtime, de um BFF batendo em acquisition, né? Batendo pegando no BPL, pegando o ID, batendo aquision, usando uma tela. Mas se eu quiser fazer uma análise quantitativa ou qualitativa ali, eu preciso ir pro red shift. Só que, cara, o Red Shift um dia ele vai ser um problema de custo aqui dentro. Eh, e assim, as análises em D -30, análises, né, maiores, é a ferramenta para isso, mas eu não consigo fazer essa análise de D zero, por exemplo, porque tem um lead time. Então, se eu tenho essa informação da melhor forma possível, mas que me dê qualidade de dados, me ajuda muito no dia a dia, sabe?  
   
 

### 00:21:00

   
**Sergio Orugian Scudelari Telles:** Eh, e eu sinto falta disso em alguns momentos que eu preciso analisar um problema em produção. Eh, é, eu acho que é um dos tipos do que Ana Luva falando, sabe? que eu sinto falta assim, lógico, não é trazer todos os dados para cá, não é trazer tudo, trazer todo o payload para dentro de casa, mas ter o mínimo necessário para eu ter uma riqueza no meu contexto ali.  
**Renato Zannon:** É, eu acho que isso passa por, a gente tem dois dois modelos hoje na acreditas que nenhum tá certo, que assim, a gente tem um modelo, o produto tem 100% dos dados e sincroniza com a plataforma quando quer, vi no back no background e ter o modelo, o produto não tem nada de dado e consulta 100% a plataforma e delega. E eu acho que os dois tão tão ruins assim, tipo, eu não acho que é um problema o produto tem internamente réplicas das informações.  
**Sergio Orugian Scudelari Telles:** M.  
**Renato Zannon:** A questão é, a gente tem que ter claro qual que é a fonte autoritativa daquela informação.  
**Sergio Orugian Scudelari Telles:** Perfeito.  
**Renato Zannon:** Eh, mas o produto pode muito bem ter se dado replicado por motivo de performance para simplificar análise, por por ele motivos.  
   
 

### 00:22:08

   
**Sergio Orugian Scudelari Telles:** Uhum.  
**Renato Zannon:** Eh, o, eu acho que o problema é quando a gente, por exemplo, tem um dado localmente, o produto assume que ele só precisa contar com ele mesmo, ele vai lá, altera esse dado e depois a gente tem que se virar para tentar unificar isso no eh, na plataforma depois.  
**Sergio Orugian Scudelari Telles:** อ  
**Renato Zannon:** Acho que é essa nuance que a gente não conseguiu passar bem ainda.  
**Eduardo Maçan:** uma coisa que a gente é isso, a gente pode eh eh deixar explícito que esse tipo de coisa é recomendável pra gente poder ter rastreio, pra gente poder ter tudo que a Lúcia tava falando mais mais cedo, mas que é meio que no espírito de cashing de informação, não é a fonte da informação.  
**Eduardo Costa:** É, tem que ter uma boa maturidade para você ter réplica dos dados, porque uma vez que eles existem, para eles serem usados de uma forma incorreta, fica muito mais fácil, né?  
**Sergio Orugian Scudelari Telles:** M. Perfeito.  
**Eduardo Maçan:** Pois é, se você no próximo passo receber uma versão nova do dessa informação, a a do próximo passo é a fonte autoritativa mais fresca ali recente.  
**Eduardo Costa:** M.  
**Eduardo Maçan:** Aí você invalida o seu cash e salva nova informação.  
**Thiago Goncalves:** É não, mas é que finalmente vai chegar talvez.  
   
 

### 00:23:15

   
**Eduardo Costa:** É, então trazidades a mais. Por isso que tem que ser usado com responsabilidade. Sabordagem.  
**Thiago Goncalves:** É que quando eu falo assim, pois eu preciso ter uma fonte aqui na Eu preciso ter do lado do produto, isso que me deu calafrios, porque hoje a gente sofre bastante quando isso acontece, né? E a gente tá fazendo um trabalho aqui em dados que é mapear os domínios de dados dentro da Creditas, que o pessoal vai inclusive começar a puxar Aurélios Anon. com a gente aqui como engenharia também para começar a fazer esses desenhos que o grande problema, um grande desafio que a gente tem hoje é que a mesma informação vem de n fontes diferentes e a mesma informação não bate nessas n fontes diferentes. Eh, e aí às vezes dentro do ambiente analítico, a gente tem que ingestionar tudo, toda a informação para criar alguma lógica para tentar descobrir qual que é a informação real. E aí o que a gente, o que eu tô provocando bastante o time de fazer é, tá tudo bem, essa informação vai vir de n fontes diferentes, mas qual é a Eu gostei do termo do Zanon, é a segunda vez que a gente usa em uns 15 dias esse termo, né, Zanon, que a gente tava falando isso lá com EP também.  
   
 

### 00:24:28

   
**Thiago Goncalves:** Qual é a fonte autoritária sobre essa informação, que é onde a gente deveria de fato consultar? Eh, hoje a gente não tem isso aqui do analítico, tá? Talvez na engenharia a gente tenha isso, isso mapeado, mas hoje dentro do analítico a gente não tem essas informações, tá? Essa informação que de crédito ela tem que vir de fin risk, né? Eh, e lá é a base autoritária. Ah, mas crédito, formação de leads, talvez tenha que vir de fato de de acquisition, né? Começar a ter isso uma piada. Só um ponto aqui que me deu um pouco de calafrios foi a hora que falou de tipo: "Putz, eu vou ter isso replicado do lado da BIO também. Acho que isso existe riscos aqui eh relacionados a isso aí. Não sei se eu capturei direito.  
**Ana Lucia:** É replicado, ti.  
**Eduardo Maçan:** Yeah.  
**Ana Lucia:** É, é, é assim, ó. Uma coisa é, vou dar um exemplo, eu disparo uma análise de risco lá de fin risk enquanto Bill, né? F ris Risk tem lá dentro a política, vai constar seras, Basséi, vai armazenar no RDA e tal e devolve um aprovado, reprovado GRON.  
   
 

### 00:25:33

   
**Thiago Goncalves:** É, tá.  
**Ana Lucia:** Minimamente eu enquanto Bi preciso salvar do meu lado que para aquele lead que tá passando na minha esteira eu tomei um aprovado reprovado Grazone, não o que tá dentro da política, entendeu?  
**Sergio Orugian Scudelari Telles:** É isso.  
**Ana Lucia:** Então assim, a BU precisa saber o status do que aconteceu com o lead, não um detalhe para aquela decisão ser tomada.  
**Sergio Orugian Scudelari Telles:** Exatamente.  
**Ana Lucia:** Então, na minha visão, é assim, eh, em dados, se a gente quer saber uma análise do perfil de risco dos nossos das dos nossos clientes, etc, a gente vai pegar isso lá em F ris Risk, tá? Os dados. Agora, se a gente quer fazer uma análise restrita de saber dentro de um período de X os leades que de fato fecharam, porque Fenrisk não sabe quem virou cliente, ele sabe que as eh requisições que ele recebeu, ele  
**Thiago Goncalves:** M.  
**Ana Lucia:** não sabe no final se aquilo virou um cliente ou não, né? Quem sabe o que virou cliente vai ser a BU. Então, se você quiser fazer uma análise na BU, quantidade de aprovações, rejeições, etc., Você tem que começar uma análise vindo pela BU. E aí, se você quiser pegar o detalhe das rejeições e das aprovações de quem virou cliente, aí você vai precisar entender melhor o detalhe risque, sabe?  
   
 

### 00:26:50

   
**Ana Lucia:** M.  
**Thiago Goncalves:** Bom, só aproveitando que eu já abro aí Aurélia, mas só para complementar aqui. Legal. Acho que isso é ótimo. Acho que isso aqui, gente, vai ajudar para caramba do lado da engenharia de dados, tá? Porque hoje é uma das coisas que a gente sofre aqui para construção de qualquer produto é saber qual que da onde que aquele dado precisa vir. Eh, e isso os times analíticos hoje eles consultam muita informação errada porque a gente também não tem tantos produtos e aí eles vão direto nas bases halls ali, né, direto das ingestões dos bancos. Por exemplo, informação de leades é uma desgraça saber essa informação correta hoje dentro da Caroditas, porque vem de 300 lugares diferentes e cada um tem um número diferente. Eh, então para mim isso tem um impacto muito grande também na qualidade da informação final pro paraa tomada de decisão. Só o último ponto, o Sérgio tinha comentado ali a sendo benesto e a Orélio também, acho que é um pouco do meu viés de tá um pouco mais do lado de eventos aqui, eh, de ter vários passos do  
**Sergio Orugian Scudelari Telles:** M. benefícios.  
   
 

### 00:27:58

   
**Thiago Goncalves:** processo que tá rodando lá em Acquisition, ó, em Acquisition, não, por exemplo, em a plataforma de de risk, afins, né? Hoje a gente já tem diversos eventos que são gerados, por exemplo, que muitas vezes eles não são gerados para uso transacional, eles são gerados para criação de funis e informações que o time analítico gostaria de ver, por exemplo, sabe? Eh, eu fiquei me perguntando aqui se essas coisas poderiam estar mais casadas, né, hoje, assim, eh, porque hoje eu acho que a gente tem uma oportunidade, na minha visão, ainda de utilizar mais eh a plataforma de eventos ou uma comunicação assíncrona ali, eh, na nossa arquitetura, sabe? para algo mais eventizado, mas sendo me honesto, vocês vão saber muito melhor do que eu.  
**Sergio Orugian Scudelari Telles:** อ Você quer responder, horário?  
**Thiago Goncalves:** Assim, eu vejo um pouco de oportunidade ali de casar um pouco mais esse universo.  
**Aurelio Saraiva:** Não pode. Eu vou se quiser responder o Thago nessa aí que ele perguntou.  
**Sergio Orugian Scudelari Telles:** Não, eu eu ia falar assim, Thago, acho que hoje a gente tem a gente usa o o conceito, né, de assíncrono aqui de de forma bastante repetitiva.  
   
 

### 00:29:20

   
**Sergio Orugian Scudelari Telles:** Eh, então, tipo, é utilizado o conceito, mas alguns passos são assíncronos, outros são síncronos também no fluxo, sabe? Tem isso também. é o é o brinco do nosso, qual é a nossa identidade. Eh, mas eu não vejo problemas, cara, de ser assíncrono não. Os steps, eu acho que tá tudo pronto para ser usado, sabe? É questão de entender qual é o objetivo e o por que a gente não tá atendendo essa sua a sua expectativa, sabe? Eh, eh, não, eu acho que é bem natural assim, as aplicações já têm todos os os conectores ali, é só questão de transformar ou não.  
**Thiago Goncalves:** Não é bessa, só para saber Se  
**Sergio Orugian Scudelari Telles:** Tem, eu acho que a gente traz, a gente tem que tomar alguns cuidados também que hoje para criar resiliência a gente acaba querendo alguns funis dentro da plataforma. Vou falar esse é um exemplo de benefícios. A gente tem ali os pods webs que ficam rodando e eles têm o seu HPA para aguentar teoricamente um autotroput, né, e escalar.  
   
 

### 00:30:30

   
**Sergio Orugian Scudelari Telles:** E de repente eles vieram os eventos, os SCS eram internos e aí ele vai para um fluxo do dos workers dele.  
**Thiago Goncalves:** M.  
**Sergio Orugian Scudelari Telles:** E esse fluxo do worker funciona como funil, porque os workers não estão escalando igual a web, sabe? E aí a web fica parece que é sua porta de entrada. Depois que você entra, você tem que abaixar. e aí vai passando no funil. Mas é uma compreensão que nem todos têm, que a gente tem que tomar cuidado para mostrar isso para pra galera, sabe? Eh, um outro ponto também é que hoje a gente mistura em benefícios o transacional do fluxo analítico com o fluxo analítico. Então, o back end tá dando, tá completando eventos de analíticos ali que começam no front end. E para mim isso não deveria ter nessa camada do backend, ele nem deveria saber que existe esses eventos. Esses eventos deviam serçados, por exemplo, pelo BFF, sabe? Pelo eh aí a gente fica trazendo algumas complexidades pro back end de de analytics.  
   
 

### 00:31:31

   
**Sergio Orugian Scudelari Telles:** Eu não sei se deveriam estar lá, saber. Se fosse eu montando a aplicação, não estariam, estariam fora. O meu backend só sabe do do fluxo transacional.  
**Eduardo Costa:** É, esse ponto é importante. Eh, hoje nas beim, eh, concordo que o uso de assíncron eventos é bem disseminado, pelo menos ali nas estruturas de auto. Eh, tem muitos eventos que são emitidos para funcionamento transacional e são usados consequentemente na por analítics, mas também tem sistemas que emitem eventos só com contexto analítico, né? nenhum outro sistema vai reagir ou vai fazer algo em cima daquilo, mas é criado e mapeado já sabendo que aquilo vai afetar alguma métrica externamente. Então, talvez seja esse o ponto que o Sérgio comentou, né? Às vezes o sistema eh ele tem que se preocupar além do transacional, porque ele precisa garantir ali que o analítico vai ser bem servido. O ideal é que as coisas fossem juntas, né? Mas às vezes tem essas separações.  
**Renato Zannon:** Só só um comentário rápido nesse ponto. Não era nem porque eu levantei a mão, mas eh eu acho kit que isso vem muito da gente no passado ter usado o red shift e a o event collector com o mesmo papel que hoje a gente tá tentando colocar para CDP.  
   
 

### 00:32:47

   
**Renato Zannon:** Então, dá para tentar deixar isso um pouco melhor estruturado assim, cara. Eventos de usuário, CDP, eventos transacionais voltados pro funcionamento das aplicações e para eventos importantes. gráfica. Eu acho que a gente consegue separar isso melhor. Ja.  
**Aurelio Saraiva:** Eh, acho que até pulou o tema já dar uma mudada aí, mas ia voltar lá pro começo, tá? Eh, eu ia eu ia divergir um pouco ali do ponto de manter cópias locais, tá? Eh, das coisas de plataforma, tá? Eh, para mim a gente não deveria manter cópias locais, eh, exceto em alguns casos muito específicos. Eu tô falando de eh de estruturas de eh contexto de performance, né? Beleza, precisa de replicar, né? ou algum contexto muito específico. Por exemplo, a gente tem sincronização aí entre o Alf e o Person e aí eu tenho uma informação Ron, mas eu tenho um processo muito bem controlado, né? Eh, que a informação não é editada em person, é editada somente no alfa, ou seja, não tenho manipulação dos dados, tá? Eh, para mim, cada serviço, cada plataforma deveria ter só os seus dados, tá?  
   
 

### 00:34:03

   
**Aurelio Saraiva:** O ponto é esse ponto de, ah, eu quero saber o estado, quero saber o que aconteceu lá dentro do FC Risk ou dentro de BSP. Eh, cara, deveria retornar o ID e esse ID deveria ser consultado para conseguir saber o que tá rolando lá dentro, sabe? Eu acho que esses componentes deveriam ser capaz de fornecer o mínimo de informação, né, para eu agregar todo e conseguir ter visibilidade sem que eu precise replicar a informação de molado, tá? Eh, faz sentido a minha minha visão, tá? Por quê? Tá. Eh, pedir pro time replicar isso. Eh, é uma questão de maturidade, como o Edu falou ali. Eu acho que nem todo mundo vai conseguir ter esse nível de maturidade. É o ponto que a gente tava até comentando anteriormente aqui, né? É cultura, eh, é processo. E é difícil controlar isso no dia a dia para alguém começar a replicar local e usar aquele dado local como fonte da verdade, né? E comecei a editar só ele no dia a dia e a gente só descobrir depois o side effect lá meses depois que a informação não foi aplicada no local certo, é bem alta.  
   
 

### 00:35:01

   
**Aurelio Saraiva:** né? E a eh eu sou mais gente a favor da gente não replicar, tá? E aí, só pegando esse outro ponto aí dos eventos, tá? Eh, esse dos eventos aí, eh, até acho que eu me envolvi em alguns temas aí, o Thaago, porque seguinte, eh, a, a gente não tinha uma estrutura, por exemplo, eh, para coletar os eventos do front end e mandar isso pro headshift, sabe? Eh, mandar isso pro headshift. Aí, aí o que que o time colocou? Beleza, o time não consegue fazer isso ou não consegue priorizar. Vamos criar um evento cáfica no back end que o front end baixa no end point manda o evento cáfica do front end, sabe? Eh, porque a gente não tinha a estrutura ou não conseguiu pro. Claro, eu depois eu conversei ali com o pessoal ali, né? A gente conseguiu avançar em alguns testes, não sei o quanto que isso andou, né? Sim, tem solução, mas assim a ausência, né, de alguns recursos esse tipo aí faz com que os times, eh, com criar alternativas, né, para poder entregar valor aí pro a necessidades que a galera da li tá cobrando, né?  
   
 

### 00:36:12

   
**Aurelio Saraiva:** Ja.  
**Thiago Goncalves:** Só cortar aqui reagir rapidinho, mas eu concordo 100%. Ô, Aurélio, eu acho que tem um ponto aqui que o Zon falou que é muito bom, que até um tempo atrás não tava tipo sendo bem honesto, essa discussão maluca de criar eventos KFCA pro front end veio com benefícios ali e na minha visão isso não faz o mínimo sentido. Eh, e e nunca fez, né? Ah, mas agora a gente tá a gente tá implementando aqui para trazer esses eventos da Segment para dentro do ambiente. Tem vários problemas ali de custo relacionado a isso, mas a gente vai endereçar. Eu acho que eu o que eu gostei aqui foi da provocação sua e do Zão, principalmente da gente também como a lá na nos princípios a gente definir isso, né? Evento comportamental é segment para CDP. Evento eh que não é evento comportamental vai ser um evento CAP ou vai ser um dado vai vir direto do banco, a gente só vai fazer uma réplica do banco. Eh isso de fato nunca teve uma definição muito clara, né? E teve um momento também lá atrás que a tendência era nem tem gestão de banco pro analítico, por exemplo, ser 100% eventizado e tal.  
   
 

### 00:37:28

   
**Thiago Goncalves:** Isso acabou não indo muito para frente, né? Mas eh é um bom ponto. Eu coloquei aqui anotado pra gente também deixar isso bem definido como engenharia de dados.  
**Eduardo Maçan:** E aí sobre, oi, desculpa. Ah, foi mal.  
**Renato Zannon:** de boa. Eh, eu ia só tenscionar um pouquinho dos eleitos, porque eu acho que isso é e sobre a replicação de dados. Eh, eu acho que o tema termo é replicação mesmo, tá? Eh, a gente pode até usar o termo específico, creditas, mas o termo é replicação. Eh, no sentido de, no mesmo sentido que a gente fala que a gente replica o dado pro headshift e ninguém espera que vai alterar o dado no headshift e isso vai tá certo. eh replicação comum. Eh, e eu entendo as dores que a gente tem eh, de passar essa mensagem pro time, mas falar que a gente não vai fazer nenhuma réplica de informação, exceto em casos muito específicos, mim tem impactos na arquitetura de performance e residência muito importantes. É, cara, eu acho que o produto de autofim é um dos produtos mais frágeis que a gente já teve falando de resiliência em parte por causa disso, porque bate milhares de vezes em persons, tem dificuldade de eh de se manter no ar com qualquer variação de performance ali.  
   
 

### 00:38:54

   
**Renato Zannon:** Isso porque é um produto de baixo volume. Eh, eu acho que ter isso como regra é um pouco preocupante, sabe? Eh, e até falando aí de de DBD, a gente espera que cada bounded context tenha um nível de autonomia, né? Não vou esperar que tudo que eu vou ter numa base de dados é uma série de IDs e para qualquer coisa eu tenho que bater em outro lugar para consultar, sabe? Eh, me parece um domínio muito anêmico se a gente se a gente faz isso, sabe? Eh, e mesmo no cenário que a gente fala de share care, né, de de componente score, é esperado sim que eu possa replicar essa informação. Eu posso inclusive usar nomes diferentes e transformar essa informação ali na minha na minha ACL, desde que eu tenha claro qual que é o mapa de contexto. Cara, a fonte da verdade é aqui, se aqui mudou, eu tenho que replicar igualmente e é lá que altera, não aqui. Então, eh, eu entendo tipo que a gente tem problemas de maturidade, mas ao mesmo tempo a gente tá tendo uma uma arquitetura event driven. Se a gente tem uma arquitetura event driven, a gente não pode meio a meio, sabe? Isso é meio que uma consequência de tomar uma arquitetura Driving. A gente tem que pensar esse modelo de replicação, senão a gente cria um modelo muito frágil.  
   
 

### 00:40:09

   
**Renato Zannon:** Falando de resiliência.  
**Aurelio Saraiva:** Bom, assim, eu eu assim eu eu concordo.  
**Eduardo Maçan:** Yeah.  
**Aurelio Saraiva:** Zão, assim, eh, o ponto é que a gente precisa estabelecer regra, sabe? Esse que é o ponto, né? Eu não posso dizer assim, ó, eu posso replicar todo, né? E eu deveria abrir, eh, eu deveria ter, olha, as exceções são essas daqui, sabe? Bem claras, né? Assim, o padrão você não deveria replicar, você deveria se replicar porque você realmente precisa, porque você tem uma necessidade, sabe? Eh, e se a gente não deixar claro esse essas estruturas aí, né, a galera vai replicando dados e dados e dados. Por exemplo, a gente tá agora numa situação aí que a gente tem 1 milhão de fontes de dados aí dentro da Creditos, né? Aí a gente tem uma outro problema aí que é lá em dados, né? Não consegue nem saber qual é a fonte da verdade, né? Por quê? Porque a gente manipula eh os dados estão altamente distribuídos, né? Eh, eu entendo que restringir drasticamente é complicado, abrir demais é complicado, mas a gente tem que ter um meio caminho aqui onde eu tenho que eh olha só, gente, não é para replicar dados.  
   
 

### 00:41:11

   
**Aurelio Saraiva:** Beleza, replicar dados via evento para fazer comunicação, para tomar decisões, beleza? Replicando dados ali, porque ele é ridom, sabe? Agora, replicar pro meu banco de dados, né? Eh, com possibilidade de eu editar o primeiro dado do meu banco de dados para depois editar o dado no no serviço que eu preciso, é onde a gente tem o maior problema. E é nesse ponto que eu que eu digo, sabe? Esse para mim é o maior risco. Éonde eu tenho, por exemplo, o nome, o CPF da pessoa salvo no na aplicação. Eh, e o time priorizou digitar localmente e não e não editou eh na aplicação que precisa, tá? Então, assim, eh, eu acho que a gente tem que balancear aí porque senão a gente a gente a gente perde o controle da dos dados aqui e vira uma bagunça, né?  
**Eduardo Maçan:** E aí a gente e aí a gente precisa mudar o nome social de alguém e tem que mudar em 500 lugares.  
**Aurelio Saraiva:** Sim, sim, com certeza. Sabe, né?  
**Eduardo Maçan:** Mas eu o eu vou tô atravessando porque a minha mão baixou na hora que eu que o que o o Zanão entrou ali que eu tava atravessando, senão eu perco a vez aqui.  
   
 

### 00:42:11

   
**Eduardo Maçan:** O o Zanão basicamente falou o que eu ia dizer é de uma maneira mais e assim melhor do que eu poderia. O meu ponto ali é justamente esse, né? A gente tem coisas que talvez complementando os anom e não tentando não repetir muito o que ele já disse, a gente tem conceito do dado em trânsito e dado em repouso. Eu acho que assim e o a minha preocupação e acho que dar na lua também porque eu já a gente já tava conversando antes sobre isso, é, poxa, eu eu enquanto BU aqui fiz um pedido de de alguma coisa pra plataforma ou preciso mandar alguma coisa pra plataforma e ela tá indisponível por alguma razão. nem tem um registro do que aconteceu muitas vezes. Então assim, eh, isso é o processamento do dado em trânsito. Então, assim, eu vou ter que segurar, enfilerar aquele dado, se for o caso, eu vou ter que ter algum registro da última resposta que eu tive. E e aí também toda aquela todas as métricas que eu acho que que são muito saudáveis a gente ter, que é uma metrificação do ponto de vista do cliente, né? tem um serviço da plataforma sendo oferecido e ela tem as suas próprias métricas, mas é importante que o cliente também tenha as métricas de como aquele serviço tá operando para ele.  
   
 

### 00:43:25

   
**Eduardo Maçan:** E e isso você consegue eh com algum nível de cash e análise do lado do cliente. Então assim, me preocupa mais a gente ter uma um nível de flexibilidade ser sano que a gente do lado do do da BU e etc. Vou generalizar como cliente, a gente tem alguma flexibilidade e boas práticas de tratamento desse dado em trânsito e a gente considera o local de repouso desses dados a plataforma e aí a fonte da verdade, etc., a plataforma. E como é que a gente trata esses dados eh enquanto eles estão sendo trabalhados e até eles se eles repousarem no local de direito deles, né? Eu acho que é é muito mais isso do que falar assim, replica ou não replica. Eh, OK, vamos dizer, eu acho que agora ele também falou isso, né? Vamos dizer assim, em que situações é inaceitável replicar e em que situações é até desejável que tenha algum nível de, eh, assim de cash, né? Vou usar o termo aqui técnico, né? Mas nesse contexto específico de estamos tratando o dado até que ele vá pro lugar definitivo dele, o movimento do dado  
**Ana Lucia:** M. É, eu acho que a gente tem uma tendência, não é só a gente, assim, a gente e ser humano, eh, de tudo para um lado, imagina assim um pêndulo, né?  
   
 

### 00:44:58

   
**Ana Lucia:** Vai tudo para um lado, aí só que deu errado, aí vai pro outro lado. E e quando na verdade a gente tinha que tá buscando equilíbrio, sabe? A gente falar ter tudo armazenado na BU, tá errado, tá bom?  
**Sergio Orugian Scudelari Telles:** Ah.  
**Ana Lucia:** Mas também não ter nada, acho complicado. Eh, qual que é o nosso pêndulo? O que que é saudável? a gente tem que encontrar, acho que o meio do caminho e acho que vamos ter que discutir sobre isso. O tempo deu uma estourada e eu ia dar uma sugestão aqui. Não sei, Marcela, se você quer trazer um ponto aí também,  
**Eduardo Maçan:** Não, eu eu também tinha uma sugestão a a fazer, mas faz a sua primeiro, daí se for a mesma melhor. Se forem duas diferentes, eu complemento.  
**Ana Lucia:** Eu ia falar pra gente abrir um docink e a gente começar a colocar tudo isso que a gente tá falando no papel. E nesse momento pode ser meio bagunçado mesmo. Estamos abrindo o diamante do Double Diamond aqui de ideias paá para depois a gente convergir. A gente pode ir de repente ir estruturando em tópicos minimamente para organizar as ideias, mas acho que a gente fazer uma grande discussão dentro de um documento para nessa agenda da semana que vem a gente começar a procurar convergir em alguns pontos.  
   
 

### 00:46:25

   
**Ana Lucia:** Com certeza na semana que vem a gente não vai fechar tudo, né? É o notes do mids. É isso. A gente não vai conseguir convergir tudo e tal, mas a gente começar a tentar convergir e começar a rabiscar também um pouquinho de arquitetura, de solução mesmo, sabe? que eu acho que a gente não deveria levar mais do que um mês para ter isso definido e etc e compartilhado com os times. Yes.  
**Eduardo Maçan:** Antes deixa eu só comentar aqui porque eu tinha falado se fosse uma a mesma ou não e era exatamente a mesma, tá? Então eu concordo e a minha com meu complemento foi o do Thago. Vamos pegar o resumo do do METs aqui da dos principais tópicos e a gente já coloca lá como primeiro, porque acho que a gente teve muitos pontos de vista aqui interessantes que vale a pena a gente colocar ali  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Maçan:** no rascunho e começar a elaborar a partir disso. Parabén na Lua. Sua ideia foi fantástica. Yeah.  
**Ana Lucia:** alinhado.  
**Aurelio Saraiva:** Eh, eu só ia comentar porque assim, a gente falou de várias coisas aqui e eu acho que tem vários assuntos, né?  
**Renato Zannon:** Ou  
**Aurelio Saraiva:** Eu acho que esses assuntos são problema diferente e não seramente é um é dependente do outro, tá? Replicação de dados é uma coisa, eh, evento de frontend back é outra, eh orquestração é outra, né? Só pra gente eleger algum eh algum algum tema aí, né? Pra gente priorizar, porque senão a chega na semana que vem. Eh, aí a gente diverge demais totalmente assunto, mas não con não consegue convergir na solução de um tema.  
**Renato Zannon:** Eu concordo com Aureli, que são assuntos diferentes, mas eu discordo que são independentes. Eu acho que a gente precisa trabalhar melhor nessa questão dos eventos e qual que a responsabilidade do produto versus a plataforma e como essa interação acontece.  
**Aurelio Saraiva:** Ela faz sentido para você.  
**Renato Zannon:** Eh, para aí a gente falar de orquestação.  
**Aurelio Saraiva:** Uhum.  
**Sergio Orugian Scudelari Telles:** E eu eu acho que isso conecta até um pouco com os princípios de engenharia, né? Já. Beleza.  
**Eduardo Costa:** É, se não conecta, acho que tem que conectar, né?  
**Sergio Orugian Scudelari Telles:** Legal.  
**Ana Lucia:** Fechou.  
**Sergio Orugian Scudelari Telles:** Que bom.  
   
 

### A transcrição foi encerrada após 00:49:08

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
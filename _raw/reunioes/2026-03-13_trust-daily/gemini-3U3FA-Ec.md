# ð Observações  

 13 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMTNUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.7rot8yoqw0p5) 

  

### Resumo

O encontro cobriu a carga de trabalho saudável da equipe K Trust com previsão de entrega do Orquestrador, e um consenso sobre a necessidade de Feature Flags em novas implementações.  
  
**Carga de Trabalho e Entrega**  
A equipe K Trust está com uma carga de trabalho tranquila, contrastando com outras áreas, e a entrega do projeto Orquestrador está prevista para a semana atual, fluindo bem. Incidentes de produção graves não ocorrem há muitos meses, com o último sendo em novembro.  
  
**Feature Flags e Infraestrutura**  
Decidiu-se que todas as futuras entregas devem incluir um Feature Flag para permitir o rápido ligar e desligar de recursos em produção, evitando problemas de infraestrutura. O uso de Feature Flags é preferível a variáveis de ambiente, pois não exige um redeploy para efetivar mudanças.  
  
**Atualização de Ferramentas e Conceitos**  
O Microservice Toolkit e o Postman Collection estão desatualizados e requerem atenção para futuras integrações e padronização. Uma discussão conceitual sobre a distinção entre documento e arquivo foi levantada, sendo relevante para futuros documentos não estruturados da CAF.

### Detalhes

  - **Discussão sobre Carga de Trabalho da Equipe K Trust**: Thiago Lobo Da Silva e Gustavo Akira Uekita concordam que a carga de trabalho na K Trust está "bem tranquila" em comparação com outras equipes, como a de Cartões, que está em uma situação "sinistra" ([00:00:00](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.f6bamwugpql7)). A equipe K Trust valoriza um "desenvolvimento saudável", e a necessidade de trabalho em um sábado só ocorreria sob circunstâncias extremas, com muitas "bombas explodindo" ([00:01:26](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.tblvddz1fxuq)).
  - **Status da Entrega do Orquestrador e Atividades Atuais**: A equipe está entrando no orquestrador e prevê a entrega para a semana atual, com o projeto fluindo bem e sem urgências de última hora. As atividades de Gustavo Akira Uekita atualmente se concentram em responder a perguntas das equipes de Cartões e Componentes, além de administrar a situação, mantendo o ambiente de trabalho tranquilo ([00:01:26](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.tblvddz1fxuq)).
  - **Discussão sobre Incidentes de Produção (Bombas)**: Luiz Morais, Gustavo Akira Uekita e Henrique Luiz Sousa discutiram a frequência de incidentes graves ("bombas") em Trust, afirmando que faz muitos meses que não ocorre um evento significativo, com o último sendo em novembro, relacionado ao Senado ([00:02:26](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.6plzpggcub4r)). Rudolfo Borges Oliveira comentou, em tom de brincadeira, que ao se ausentar por pouco tempo da Trust, pode-se perder o rastreamento dos projetos devido à velocidade de execução ([00:03:18](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.ndswrbalix4j)).
  - **Atualizações de Luiz Morais (Stage e Card Bloqueado)**: Luiz Morais relatou que fez todas as métricas para um card, mas ele está bloqueado porque aguarda Thiago Lobo Da Silva subir o card deles para poder testar o \*fallback\*. O \*deploy\* na \*stage\* está enfrentando problemas de infraestrutura, incluindo um \*timeout\* e um \*shutdown\* ([00:04:11](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.igdjeewlairg)) ([00:08:00](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.myf0chibugs7)).
  - **Atualizações de Gustavo Akira Uekita (Documentação, CAF e Inconsistência de Dados)**: Gustavo Akira Uekita revisou a documentação, notando poucas atualizações necessárias sobre escolha de provedor. Eles estão adiantando tarefas da CAF (mapeamento de \*templates\* estruturados e não estruturados) para evitar a inatividade, e também planejam verificar um "erro antigo de trust" relacionado à inconsistência de dados em testes ([00:05:32](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.83qoih7hc5mt)).
  - **Transição de Tarefas e Análise de Conversão**: A tarefa de conversão de \*e-mails\* que Gabriel está conduzindo, relacionada à queda de conversão de documentos, pode ser movida de Trust para Components. Gustavo Akira Uekita se comprometeu a mover o card após a confirmação de Henrique Luiz Sousa ([00:06:56](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.e2nbw83vz6fd)).
  - **Suporte à Equipe e Comunicação com Cartões (KYC e Reaproveitamento)**: Gustavo Akira Uekita está ajudando Luiz Morais e Samuel com questões da \*stage\*, notando que o problema de Luiz Morais é de infraestrutura, relacionado à comunicação com o Mongo. Em resposta a Cartões, eles esclareceram que o reuso de fontes (KYC) não ocorre via Trust, mas sim via Crivo, que utiliza um \*cache\* interno; é recomendado que a equipe de Cartões consulte a equipe de Fraude para obter detalhes sobre o tempo de \*cache\* ([00:08:00](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.myf0chibugs7)).
  - **Atualizações de Thiago Lobo Da Silva e Finalização da Orquestração**: Thiago Lobo Da Silva relatou a abertura de uma tarefa (2605) para a resolução do \`local date time\`, que foi concluída com o apoio de Luiz Morais no \*post\* do \*Fallback\* ([00:09:16](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.8z686rod9p5g)). Eles estão finalizando a nomenclatura de \*provider\* para \*vendor\* na tarefa de resolução de \*providers\* e esperam que este seja um dos últimos pontos pendentes da orquestração ([00:10:39](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.255p3kxle5o3)).
  - **\*\*Necessidade de Uso de \*Feature Flags\* em Entregas Futuras\*\***: Luiz Morais e Gustavo Akira Uekita sugeriram a criação de um \*feature flag\* para habilitar testes em produção para a orquestração, permitindo ativação e desativação rápidas ([00:10:39](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.255p3kxle5o3)). Henrique Luiz Sousa enfatizou que é fundamental sempre incluir um \*feature flag\* em novas entregas para permitir ligar e desligar recursos em produção com agilidade, o que evita problemas futuros ([00:11:53](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.ldeoyonrxt82)).
  - **\*\*Preferência por \*Feature Flags\* em Detrimento de Variáveis de Ambiente\*\***: Luiz Morais perguntou sobre o padrão para habilitação de funcionalidades, e a equipe confirmou a preferência por \*feature flags\* em vez de variáveis de ambiente. Gustavo Akira Uekita explicou que o uso de \*feature flags\* evita a necessidade de um \*redeploy\* para que as alterações se tornem efetivas, pois a modificação é instantânea em produção ([00:11:53](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.ldeoyonrxt82)).
  - **\*\*Discussão sobre \*Microservice Toolkit\* e \*Postman Collections\*\*\***: Gustavo Akira Uekita levantou a preocupação de que o \*Microservice Toolkit\* e o \*Postman Collection\* da equipe estão desatualizados e sendo negligenciados. A atualização do \*Microservice Toolkit\* será crucial para futuras integrações e padronização, e Rudolfo Borges Oliveira confirmou que o \*toolkit\* é o mesmo usado por \*Persons\* ([00:13:55](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.p0sey3d615yz)).
  - **\*\*Definição de Localização para \*Postman Collections\*\*\***: Gustavo Akira Uekita questionou se a equipe deve manter o repositório antigo de \*Postman Collection\* da \*Tribe\* de \*Finance Risk\*, criar um novo para \*Core Components\*, ou usar um repositório unificado da Creditas ([00:15:00](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.wg2wt0e0wptd)). Embora Henrique Luiz Sousa e Rudolfo Borges Oliveira achem que deveria haver um da Creditas ou trazê-lo para Trust, eles não conseguiram responder imediatamente, e Gustavo Akira Uekita decidiu criar a tarefa sem uma especificação de local por enquanto ([00:16:25](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.h6y4lrv7hoqf)).
  - **\*\*Manutenção do \*Feature Flag\* Flexmi para Configurações\*\***: Rudolfo Borges Oliveira sugeriu manter o uso do Flexmi para configurações, em vez de implementar outros mecanismos, pois ele é uma aplicação homologada com mecanismos de segurança robustos. Henrique Luiz Sousa reconheceu que o Flexmi cria uma dependência de atualização entre eles, mas concordou que o benefício de usar \*Feature Toggle\* supera o gargalo atual ([00:17:31](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.mcuv4j153y9p)).
  - **Discussão Conceitual sobre Documento vs. Arquivo**: Gustavo Akira Uekita iniciou uma discussão sobre a definição e distinção entre um "documento" e um "arquivo" no contexto da Trust, que pode gerar problemas de escalabilidade, como a necessidade de 50 relações (\*related with\*) para um documento com 50 arquivos ([00:18:36](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.wul61khbyey7)). Luiz Morais sugeriu que o arquivo poderia levar o ID do documento, o que simplificaria a relação ([00:19:54](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.w1co6xrie0f0)).
  - **Relevância Futura da Discussão Documento/Arquivo**: A equipe concordou que, embora a discussão não seja uma prioridade atual, ela se tornará importante com a entrada de documentos não estruturados da CAF, que podem incluir múltiplos arquivos (como um comprovante de renda de 100 páginas), necessitando de uma definição clara de como lidar com essas entidades ([00:20:57](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.gczmsf1cj9ix)).
  - **Ajuste da Gestão e Próximos Passos de Desenvolvimento**: Henrique Luiz Sousa informou que finalizou o ajuste da gestão da equipe após a reorganização e planeja analisar os mapas de desenvolvimento para fechar os planos individuais entre o dia atual e a próxima segunda-feira ([00:22:14](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.lm23tvfb4h6v)). Rudolfo Borges Oliveira indicou que voltará a se dedicar ao \*spike\* de \*endividamento\* e ao \*discover\* de Pix na próxima semana ([00:22:14](https://docs.google.com/document/d/1dWKFmaQsrsRmxCErze3634XQQ1nHyIi6YSw3U3FA-Ec/edit?ouid=108913238464406425154#heading=h.lm23tvfb4h6v)).

### Próximas etapas sugeridas

  - Luiz Morais irá terminar de resolver as consultas e criar um card para habilitar a “orquestração” em produção usando feature flag para testes.
  - Gustavo Akira Uekita irá passar o card da tradução de e-mails para components.
  - Gustavo Akira Uekita irá escrever uma tarefa para atualizar o Microsoft Service Tool Kit e a PTM collection, sem especificação de local por enquanto.
  - Henrique Luiz Sousa irá olhar os mapas de desenvolvimento do time entre hoje e segunda-feira e conversar com o grupo para fechá-los.
  - Rudolfo Borges Oliveira irá perguntar ao Aurélio sobre a questão das Postman collections que Gustavo Akira Uekita levantou.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=K5wUN_gfty9Ho_Lyf4FNDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 13 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Fala, Thaago. Tranquilo.  
**Thiago Lobo Da Silva:** Beleza,  
**Gustavo Akira Uekita:** Boa, cara.  
**Thiago Lobo Da Silva:** belezita.  
**Gustavo Akira Uekita:** K Trust tá bem tranquilo, né, velho?  
**Thiago Lobo Da Silva:** Oi,  
**Gustavo Akira Uekita:** A K Trush é bem tranquilo, né, cara?  
**Thiago Lobo Da Silva:** pô. É bem tranquilo, cara. Tô gostando disso,  
**Gustavo Akira Uekita:** Eu tava conversando  
**Thiago Lobo Da Silva:** viu?  
**Gustavo Akira Uekita:** com o pessoal de outras equipes, meu amigo,  
**Thiago Lobo Da Silva:** Não tem um pessoal que tá hardcore,  
**Gustavo Akira Uekita:** que nossa senhora.  
**Thiago Lobo Da Silva:** mano.  
**Gustavo Akira Uekita:** Pessoal de cartões tá maluco,  
**Thiago Lobo Da Silva:** Eu tenho um eu tenho um colega lá,  
**Gustavo Akira Uekita:** tá?  
**Thiago Lobo Da Silva:** um cara de autofim, Mateus,  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** foi para cartões disse que o negócio tá sinistro, sinistro.  
**Gustavo Akira Uekita:** É, é, tem uns caras da tri da antiga tribo de Fin Ris que também foi para lá. Fal, tá sinistro também, cara. Nossa senhora. Eu ente.  
   
 

### 00:01:26

   
**Gustavo Akira Uekita:** Ah, gente, a gente tá entrando no orquestrador. A gente entrega essa semana,  
**Thiago Lobo Da Silva:** É de boa.  
**Gustavo Akira Uekita:** se passa,  
**Thiago Lobo Da Silva:** Tudo tá rolando bem,  
**Gustavo Akira Uekita:** bomba, ninguém chegou em nós falando assim, tem uma entrega para semana que vem.  
**Thiago Lobo Da Silva:** né?  
**Gustavo Akira Uekita:** Nada, nada acontecendo. O máximo que eu tô fazendo é respondendo pergunta de cartões, respondendo pergunta de componentes, administrando.  
**Thiago Lobo Da Silva:** Não,  
**Gustavo Akira Uekita:** Tá tranquilo,  
**Thiago Lobo Da Silva:** ó,  
**Gustavo Akira Uekita:** tá tá dando tempo de  
**Thiago Lobo Da Silva:** vou vou te falar, é, vou te falar que nessa reestruturação aí é que você já tava,  
**Gustavo Akira Uekita:** fazer.  
**Thiago Lobo Da Silva:** né? Mas ganhei na loteria porque produto é legal, dá para se desenvolver, tal, dá para entender muita coisa, mas não tá aquela correria.  
**Gustavo Akira Uekita:** Ah, sim. Aqui em trust a gente preza muito pelo desenvolvimento saudável.  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** Então, tipo, você vai ver que só vão pedir para você trabalhar num sábado se tiver 40 bombas. explodindo.  
   
 

### 00:02:26

   
**Gustavo Akira Uekita:** 60 trilhões de coisas acontecendo ao mesmo tempo e normalmente não  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** acontece. Fala aí, Luiz.  
**Thiago Lobo Da Silva:** Deixa eu ver.  
**Gustavo Akira Uekita:** Qual? Opa, Luiz.  
**Thiago Lobo Da Silva:** Belezinha.  
**Gustavo Akira Uekita:** Yeah.  
**Thiago Lobo Da Silva:** Como é que tá  
**Gustavo Akira Uekita:** Quando foi a última vez que aconteceu uma bomba de trust Luis,  
**Thiago Lobo Da Silva:** aí?  
**Gustavo Akira Uekita:** você lembra?  
**Luiz Morais:** É stage,  
**Gustavo Akira Uekita:** Não faz tanto tempo que não acontece uma bomba em trxa que eu tô feliz,  
**Luiz Morais:** é por isso que eu tava procurando mesmo,  
**Gustavo Akira Uekita:** cara.  
**Luiz Morais:** graças a Deus.  
**Henrique Luiz Sousa:** Caraca, eu cheguei aqui ouvindo bomba em trust, já sei,  
**Gustavo Akira Uekita:** Não, cara,  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** relaxa. Faz muitos meses que não  
**Henrique Luiz Sousa:** hein?  
**Luiz Morais:** mas é é stage é tá tudo se truste é  
**Gustavo Akira Uekita:** acontece. Não, faz tempo que não acontece nenhuma bomba.  
**Luiz Morais:** trust.  
**Gustavo Akira Uekita:** Sei lá, a última vez que aconteceu foi por causa do Senado em novembro.  
   
 

### 00:03:18

   
**Gustavo Akira Uekita:** Graças a Deus.  
**Rudolfo Borges Oliveira:** Bom dia,  
**Gustavo Akira Uekita:** Bom dia,  
**Rudolfo Borges Oliveira:** pessoal.  
**Luiz Morais:** B  
**Rudolfo Borges Oliveira:** Tava comentando que não dá para faltar dele aqui no trust não,  
**Gustavo Akira Uekita:** Rolfo.  
**Rudolfo Borges Oliveira:** porque aí quando você volta já acabou o projeto, perde todo o track das coisas. Eu entrei acho que na no meio da semana e o Luiz, pô, só falta uma antiguidade do roteamento assim, caramba. É tipo aquele cara que entra em coma,  
**Luiz Morais:** Rodolfo saiu e vai  
**Rudolfo Borges Oliveira:** entra em coma e volta sem saber o que tá acontecendo,  
**Luiz Morais:** começar.  
**Thiago Lobo Da Silva:** Eu  
**Rudolfo Borges Oliveira:** onde eu estou.  
**Gustavo Akira Uekita:** Todo perdido já.  
**Rudolfo Borges Oliveira:** Tô perdido.  
**Henrique Luiz Sousa:** Trust não tem brincadeira não,  
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Rodolfo.  
**Rudolfo Borges Oliveira:** Pois é, cara.  
**Luiz Morais:** a última dele de Rodolfo, ele saiu, a gente disse, vamos começar, vamos começar. Aí quando ele chegou, ó, o último card, aí ele ficou Ah.  
**Thiago Lobo Da Silva:** compartilho aqui hoje para aliviar o Aquir aí.  
**Gustavo Akira Uekita:** Boa safe. Valeu,  
**Thiago Lobo Da Silva:** Bom, vamos lá então, né?  
   
 

### 00:04:11

   
**Thiago Lobo Da Silva:** Começar aqui pelo Luiz.  
**Luiz Morais:** Pronto.  
**Thiago Lobo Da Silva:** Qu comentei algum que foi para Don aqui.  
**Luiz Morais:** Bora. Ah, o que para don foi na dele anterior. Eh, nessa daí, a última para cá, esse que tá blocket, eu até já fiz as métricas todas. Eu só coloquei em blocket porque a parte do fback. Tô aguardando o Thiago subir subir esse card dele para poder testar. Eh, e não ter reteste. Depois, é melhor segurar essa parte. Aí já estou preparando as consultas do data doog e tudo, mas precisei fazer um deploy stage. E a stage tá com, não sei se é essa que o Akira falando que eu cheguei já no meio da conversa também. Eh, este tá uma situação, tava até olhando, perguntei até se aquele já tinha visto também. a gente coloca lá até dando um eh um timeout do migration. Ã, deu um shutd também aquele achou lá. E eu tô retestando aqui para ver se era alguma consistência temporária antes de abrir um chamado, mas tá demorando bastante. O último já tava mais de meia hora caminhando para dar esse mesmo problema.  
   
 

### 00:05:32

   
**Luiz Morais:** Aí tô lidando com essa situação esteja. Enquanto isso, eu vi até que falhou de novo aqui, 49 minutos. Vou abrir uma chamada. Eh, enquanto eu lido com essas situações, esse impedimento esteja, eh, estou fazendo a uma questão de de revisão e finalização dessa segunda parte, preparando as consultas em em código mesmo para quando liberar testar. Eh, então da minha parte é isso. Vou fazer até a próxima dele,  
**Thiago Lobo Da Silva:** Show.  
**Luiz Morais:** terminar de resolver essas consultas, resolver.  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Boa. Eh, desde a última dele eu coloquei para revisar a atualização de das documentações. Não tinha muita coisa para atualizar, tá gente? A gente não fala muito sobre escolha de provedor dentro das nossas das nossas documentações. A gente só tem na parte do confluence. Eh, na parte de mapeamento de templates estruturados e não estruturados da CAF, eu estou adiantando as tarefas da CAFS por questões de para não ficar sem o que fazer também, para não ficar parado. Então, eu já tô adiantando elas, já coloquei para PR também. Eh, ontem tava dando problema de inconsistência de data para alguns testes.  
   
 

### 00:06:56

   
**Gustavo Akira Uekita:** Eu também vou verificar isso porque é um erro antigo de trash. Eh, daquas conversões tá rolando a trad de e-mails que o Gabriel tá tocando agora. Não sei nem se o card tem que ficar mais aqui ou se vai para components. Então, eh, é uma pergunta até pro Henrique da parte. Pode falar,  
**Henrique Luiz Sousa:** Não.  
**Gustavo Akira Uekita:** Henrique.  
**Henrique Luiz Sousa:** Eh, eu perdi aqui. Qual que é a pergunta,  
**Gustavo Akira Uekita:** Ah,  
**Henrique Luiz Sousa:** cara?  
**Gustavo Akira Uekita:** da parte de do análise de conversão, análise de queda de conversão dos números de document,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** aquela trad que tá rolando com o Seras, o Gabriel que tá tocando agora, eh,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** passa para components esse card ou finaliza esse card,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** components, abre outro card.  
**Henrique Luiz Sousa:** Eh, acho que pode passar, pode passar para lá.  
**Gustavo Akira Uekita:** Beleza, depois eu passo para lá. Então,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** eh, como o Luiz já falou, eu tava ajudando ele, tanto ele quanto Samuel, com algumas questões de stage.  
   
 

### 00:08:00

   
**Gustavo Akira Uekita:** O Samuel, em relação a um crash que tá rolando por causa da atualização do STK de iOS, tô tentando ajudar ele com o máximo de informações possíveis, sem realmente fazer a coisa também, né? É, para eles também terem conhecimento para realizar as alterações. E da parte do Luiz, realmente é mais uma questão de infra, tá, Luiz? Não é da questão de nosso. Ã, o deploy tá sendo barrado por uma questão que não tá conseguindo fazer comunicação com uma das partes lá do mongo, então provavelmente vai ter que acionar o time de infra mesmo. Eh, da minha parte é isso também. Conversei com o time de cartões que tava perguntando algumas coisas sobre Kyc. Eh, eu respondi para eles que são 30 dias, algumas fontes, eles perguntaram sobre reaproveitamento. Eh, não tem um reaproveitamento via Trust, existe um reaproveitamento via crio. Eles têm um cachê interno do crio para fontes, né? Cada fonte tem os, cada driver de fonte tem seu cachê específico, tá, pessoal? Então, dentro de uma mesma mesma política, você vai ter várias fontes e cada fonte vai ter um tipo de um tempo específico de cachê.  
   
 

### 00:09:16

   
**Gustavo Akira Uekita:** Então, pode ser que uma fonte tenha três fontes, uma um para política tenha três fontes com, sei lá, 30 dias ou outras quatro frontes com s dias de cachê e assim por diante. Então, quando perguntarem para você, provavelmente sobre um reaproveitamento de alguma política, fala que a gente sempre aciona a política de novo, só que a política em si tem o cachê interno dela. Eu recomendo sempre passar pro time de fraude, que eles sabem mais do que a gente sobre tempo de cachê, etc. Porque eles que configuram isso, tá bom? Da minha parte é isso, pessoal.  
**Thiago Lobo Da Silva:** Show de bola. Boa. Ah, acho que de don a gente comentou tudo, né? Eu tive que abrir uma tarefa ali que foi a última 2605, que foi resolução do local date time, né? que inclusive na na quarta-feira aí o Luiz apoiou bastante ali no final para gerar inclusive o o post ali, né, do Fallback, mas deu certo. E aí eu tô eh ficou ficou um pouquinho grande. Eu tô só finalizando terminar o nome do de provider para vendor que a gente tinha combinado nessa tarefa do métodos de resolução de providers.  
   
 

### 00:10:39

   
**Thiago Lobo Da Silva:** Já vou subir paraa stage e aí vou analisando lá também, gerar umas biometrias, esperar um pouquinho e daí eu abro o PR gente revisar. Mas acho que esse é um dos últimos, né, que falta dessa orquestração. E daí a gente vai conseguir ver se o comportamento continua o mesmo. Mais algum ponto, pessoal?  
**Rudolfo Borges Oliveira:** Eu tenho um ponto foi falar  
**Luiz Morais:** Acho que não. Eh, Henrique, acho que é interessante criar algum card. O que que você acha? A galera também vem tudo em produção e a gente habilitar um pouco stage, nem que seja um fluxo aí pra gente fazer um teste em produção dessa orquestração, né?  
**Gustavo Akira Uekita:** Ah, seria bom a gente colocar um flexif para isso,  
**Henrique Luiz Sousa:** Sim.  
**Gustavo Akira Uekita:** para na hora que a gente tiver fazendo a parte de testes, a gente poder colocar ativar e desativar rápido também, porque a beleza,  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** a gente testa sem station, tudo certinho, mas a gente nunca sabe se vai ter algum problema em produção, alguma coisa que a gente não viu.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** pode até testando  
**Henrique Luiz Sousa:** É fundamental a gente, é,  
**Luiz Morais:** fluxos.  
   
 

### 00:11:53

   
**Henrique Luiz Sousa:** desculpa rapidinho, fundamental a gente sempre pensar no numa feature feature flag aí para entregar recursos novos, tá? Pra gente poder ligar e desligar em produção com com agilidade, né? Eh,  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** acho que isso nos poupa muita dor de cabeça depois.  
**Luiz Morais:** О.  
**Henrique Luiz Sousa:** Então, vamos sempre pensar nisso para todo projeto, toda entrega, colocar uma feature, uma feature flag lá e enquanto tá em validação, ela continua. Depois a gente remove.  
**Luiz Morais:** Vou fazer essa pergunta. Pode ser uma pergunta desinformada, talvez já deve saber saber disso. Eh, para futuramente sempre a o padrão é fature flag, não é variável de ambiente, não, né? Onde eu trabalhava na última vez, o pessoal às vezes habilitava com variável de ambiente.  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** Aqui prefere mais fat flags, né?  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** Isso.  
**Gustavo Akira Uekita:** A gente tem preferências por feature flag por questões de deploy.  
**Luiz Morais:** Boa.  
**Gustavo Akira Uekita:** Ah, se a gente tem variáveis de cliente, a gente é obrigado a fazer um redeploy para elas virem a ser efetivas. Feature Tangle não, a gente modificou na hora já tá em produção.  
   
 

### 00:12:52

   
**Luiz Morais:** Ja.  
**Rudolfo Borges Oliveira:** E outro ponto,  
**Gustavo Akira Uekita:** Ah.  
**Rudolfo Borges Oliveira:** achei aquele comportamento que você viu lá do do set da variável de ambiente em produção, eu acho que por mais que não dê um erro,  
**Luiz Morais:** É muito ruim, né?  
**Rudolfo Borges Oliveira:** acho que a gente não tem mais permissão para alterar, cara. Que eu tentei alterar também agora aqui recente e antigamente funcionava, né? Eu tentei alterar recente e não funcionou. Pedi o Edu para alterar também. Estranho que não dá um erro,  
**Gustavo Akira Uekita:** Nossa,  
**Rudolfo Borges Oliveira:** ele dá OK,  
**Gustavo Akira Uekita:** mas não  
**Rudolfo Borges Oliveira:** mas aí não não acho que aogo é bem melhor.  
**Luiz Morais:** É,  
**Gustavo Akira Uekita:** ató.  
**Luiz Morais:** depois se vocês quiserem discutir, depois se vocês quiserem discutir lá no projeto do governo a gente usava um uma coisa do Spring mesmo, que é o Spring Cloud Sever Config, que a gente algumas coisas que tem regra, que não é legal colocar no smi colocava nesse carinha e ele não precisa de redeploy, ele é tipo o application emion que tem lá, né, no coisa normal.  
**Gustavo Akira Uekita:** Sim,  
**Luiz Morais:** Ele é como fosse uma um localzinho que você pode colocar applications y lá e a aplicação recebe automaticamente se você mudar.  
   
 

### 00:13:55

   
**Gustavo Akira Uekita:** é, é assim, é só eh até alguns pontos, né? A gente pode discutir isso depois, sim,  
**Luiz Morais:** É, tem  
**Gustavo Akira Uekita:** é sempre bom a gente discutir sobre melhorias. Eh, mas tem um ponto muito importante, tá, pessoal?  
**Luiz Morais:** muitos  
**Gustavo Akira Uekita:** A gente tá deixando muito para trás as questões de mobile e dos microservice to kit e a questão do nosso PTM collection, tá pessoal? A gente tá deixando isso para, a gente tá empurrando com a barriga já conhece isso já faz um tempo bem bom.  
**Luiz Morais:** que estão desatualizados na na collection.  
**Gustavo Akira Uekita:** Na verdade, a collection nossa, a gente não tem uma boa parte das nossas requisições. Eh, isso falando só pra gente tá ter uma noção, tá, pessoal? Porque eu não sei se é nossa tarefa mais, se é tarefa de components. Eu acho que é nossa, mas eh é bom a gente ter isso anotado. Eu vou até escrever uma tarefa lá pra gente atualizar, porque Microsoft tokit vai ser muito importante daqui paraa frente por causa das integrações que a gente vai ter, novas integrações, a questão de componentização da da creditos como um todo e também para padronização, né?  
   
 

### 00:15:00

   
**Gustavo Akira Uekita:** É muito mais fácil eu falar pro pessoal usar o Microsoft to Kit do que eu falar assim,  
**Henrique Luiz Sousa:** Vocês  
**Gustavo Akira Uekita:** ó, usa esse cur. É, é,  
**Rudolfo Borges Oliveira:** É o mesmo, é o mesmo kit que tem person,  
**Gustavo Akira Uekita:** é eu é só não sei isso é o mesmo to kit.  
**Rudolfo Borges Oliveira:** né? Tem as tá  
**Gustavo Akira Uekita:** Eh, a a única questão é que a gente tem a nossa parte, Persons tem a parte deles. É tudo é tudo separadinho,  
**Rudolfo Borges Oliveira:** tá mesmo na libro.  
**Gustavo Akira Uekita:** ó. Isso.  
**Henrique Luiz Sousa:** acham que vale a gente já sempre que for fazer um spike fazer ou for for refinar algo, a gente considerar também card para isso, né? Atualizar o Microsoft Service Tool Kit e atualizar também as nossas as  
**Gustavo Akira Uekita:** as  
**Henrique Luiz Sousa:** APIs, né? né?  
**Gustavo Akira Uekita:** nossas  
**Henrique Luiz Sousa:** Open API, atualizar documentação lá no Créditas Dev  
**Gustavo Akira Uekita:** postman collections.  
**Henrique Luiz Sousa:** Pman Collections.  
**Gustavo Akira Uekita:** Ah, a minha única pergunta que vai é para Rodolfo e para Henrique. É, a gente vai manter o o antigo repositório de Postman Collection da Trible de Finance Risk ou a gente vai criar um novo de core components ou a gente tem uma da empresa por causa que eu tô meio confuso também nisso, que antes a gente tinha o Credit Exper de Crit Experience, né, que ficava com todas as Postman Collections junto com junto com o repositório de Postman Collection também que tem outras requisições de trust.  
   
 

### 00:16:25

   
**Gustavo Akira Uekita:** H, eu queria saber, a gente vai unificar isso tudo em um em um, sei lá, core components experience ou a gente vai ter um da acreditas ou a gente faz um nosso da squat.  
**Rudolfo Borges Oliveira:** Boa pergunta,  
**Henrique Luiz Sousa:** Muito boa, né?  
**Rudolfo Borges Oliveira:** ó. Eu vou dar minha opinião aí, mas eu acho que ter um coret. Se conhece você  
**Henrique Luiz Sousa:** Pô, eu acho que deveria ter um da Creditas. É para tudo, né? Imagina,  
**Rudolfo Borges Oliveira:** acha  
**Henrique Luiz Sousa:** tipo, é, apesar que o argumento é que a gente tem o Creditas dev, então teoricamente não precisaria, né? Mas a collection do do Postman, ela facilita muito a vida.  
**Rudolfo Borges Oliveira:** ajuda muito.  
**Henrique Luiz Sousa:** É, eh, talvez a gente traga aqui para trust,  
**Rudolfo Borges Oliveira:** Eu  
**Henrique Luiz Sousa:** mas ainda não sei responder isso, viu aquira,  
**Gustavo Akira Uekita:** Sem problemas. É só para eu escrever a tarefa também.  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** Então eu vou deixar a tarefa só escrita, mas não vou deixar nenhuma especificação de aonde colocar, se tem que colocar onde.  
**Henrique Luiz Sousa:** Beleza.  
   
 

### 00:17:31

   
**Henrique Luiz Sousa:** Boa, boa. Tá bom,  
**Rudolfo Borges Oliveira:** queria fazer só um comentário,  
**Henrique Luiz Sousa:** eu vou Hum.  
**Rudolfo Borges Oliveira:** perdão,  
**Henrique Luiz Sousa:** Para aí.  
**Rudolfo Borges Oliveira:** per um comentário rápido sobre o ponto lá do confit ser civ. Eu acho que é uma boa gente até ter no radar, mas eh Flexmi é uma aplicação eh homologada, né, pela empresa, né, eh, e ela tem todas as questões de segurança, né, envolvido ali, quem pode, quem não pode, o que faz, sentido, que não faz. Então, eu acho que faz sentido a gente manter lá e não liberar outros mecanismos de configuração de app, sabe? manter o que é padrão aqui. Se a gente conseguir ter uma uma plataforma melhor que traga todos os mecanismos de segurança que existe hoje no FLMIF, aí acho que a gente pode abrir um uma thread ali no GitHub para discussão, sabe? Mas não é uma decisão nossa aqui de trust, é usar uma ferramenta diferente nesse sentido.  
**Henrique Luiz Sousa:** Acho que o único ponto que incomoda no Flexmith é a dependência de eh entre o Rodolfo e eu para atualização, né?  
**Rudolfo Borges Oliveira:** Sim.  
**Henrique Luiz Sousa:** Isso é bastante desconfortável e eu não não acho  
**Gustavo Akira Uekita:** Eh  
   
 

### 00:18:36

   
**Henrique Luiz Sousa:** que que seja produtivo pro time, mas é é assim que nós é o que nós temos hoje.  
**Gustavo Akira Uekita:** Eh  
**Henrique Luiz Sousa:** E ainda assim o benefício de de usar a Fiture Tugle vale a pena o gargalo aí que pode trazer. Boa.  
**Rudolfo Borges Oliveira:** S  
**Henrique Luiz Sousa:** No.  
**Gustavo Akira Uekita:** só eu é só mais um ponto, pessoal. Eu tava conversando com o Eduardo Costa e com o Henrique, eu acho que era ontem, não lembro se era ontem, ontem, sobre document. Eu vou até abrir uma trad sobre essa discussão. Era uma antiga de document sobre a gente considerar o que é o conceito de um documento, o que é um conceito de um arquivo. Mas isso daí eu deixo para só para eu jogar no ar mesmo. Isso daí não é uma conversa que vai paraa frente no momento, mas é só pra gente deixar registrado que é um problema possível e que, por exemplo, se a gente tiver um arquivo com 50, se a gente tiver um documento com 50 arquivos, a gente vai ter que fazer 50 relations em um arquivo, em cada arquivo dele. Então, tipo, eh, vai ter um related wifi 50 related wif em um arquivo só, por exemplo, tem um contrato de 50 páginas, a gente vai colocar isso em document, ou vai ser um arquivozão gigante com uma página só, só que sei lá, um a zero,  
   
 

### 00:19:54

   
**Rudolfo Borges Oliveira:** M.  
**Gustavo Akira Uekita:** ou a gente vai ter que, ou vai ser vários A4, né, padrãozinho, só que cada folha  
**Luiz Morais:** que seria um documento tipo eh, por exemplo,  
**Gustavo Akira Uekita:** Eu  
**Luiz Morais:** eh, CNH,  
**Rudolfo Borges Oliveira:** Ah.  
**Luiz Morais:** um documento e aí o CNH front, o file do CNH front, eh,  
**Gustavo Akira Uekita:** f é isso.  
**Luiz Morais:** os files seria, por exemplo, front versus,  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Front verse, como a gente faz com documentos? O documento seria ele como um todo, né? O arquivo seria a frente verso, página um, página dois, página três, página 4, né? Então isso seria os a diferença dos conceitos, né? Porque fica muito ruim isso escalando, né? Porque se a gente tiver que fazer essa gambiarra, entre aspas de related wif, sempre vai ter 60 related wif. E document tá cheio de gambiarra, na verdade, em relação a core, etc., né? Por exemplo, a gente tem o corde alto, que a gente, o documente conhece o corde alto e faz aplicação pro corde alto.  
   
 

### 00:20:57

   
**Luiz Morais:** По  
**Gustavo Akira Uekita:** Eh, é um fluxo que não gosta, ninguém gosta, mas faz parte.  
**Luiz Morais:** No caso hoje, o próprio arquivo é quem tem que levar o related, a relação dele. Aí poderia ser mais simples,  
**Gustavo Akira Uekita:** Isso  
**Luiz Morais:** né? por exemplo, criar o o documento e aí cada arquivo levava o ID do documento, assim, eles todos já estavam relacionados automaticamente.  
**Gustavo Akira Uekita:** sim, só teria um uma relação também, né, que é com o documento, investir com cada arquivo que cada arquivo irmão dele, né? Mas por enquanto é isso, pessoal. Eu acho que não vai ser priorizado no momento, né? A gente não tem uma justificativa muito forte no momento. A gente não tem muitos um arquivo, muitos multiarquivos, né? A gente no máximo tem frente verso, mas é uma discussão pro futuro se a gente quiser fazer evoluções.  
**Henrique Luiz Sousa:** É, acho que é um tema importante porque a gente vai ter agora o a entrada lá pro pros documentos não estruturados da CAF e lá nós vamos ter podemos poderemos ter sim multiquivos ali, né? Pode ter um comprovante de renda com 100 páginas, por exemplo, né? Então, dependendo de como ele entrar, a gente vai ter sim 100 sem documentos ali entrando, né?  
   
 

### 00:22:14

   
**Henrique Luiz Sousa:** sem arquivos que deveriam ser tratados como um documento. Então, talvez seja válido a gente pensar em conversar um pouquinho mais sobre isso,  
**Gustavo Akira Uekita:** Eu  
**Henrique Luiz Sousa:** pelo menos levantar essa esse ponto aí, essas discussões.  
**Gustavo Akira Uekita:** tô quase reabrindo a trad de 2021 do do Eduardo C.  
**Henrique Luiz Sousa:** É, mas aí a gente tem que trazer a trad, tá? Num o GitHub,  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** eu não sei quantas pessoas olham bastante lá aqueles aquelas issos.  
**Gustavo Akira Uekita:** Eh, é tanto que a gente tem uma IS em Trust, mas aí é antiga também.  
**Henrique Luiz Sousa:** É sim.  
**Gustavo Akira Uekita:** A gente tem que fazer atualizações em trusth, mas faz parte.  
**Henrique Luiz Sousa:** Não. Beleza. Beleza, gente. Eh, eu finalmente consegui ajustar a gestão de todo mundo aqui. Então, eh, quando fiz a movimentação das outras pessoas que estavam chegando a primeira gestão, eh, quem já tava sumiu e teve uma toda uma reorganização a fazer, mas hoje o Cut Rocks atualizou também. Então vou vou dar uma olhada agora na nos mapas de desenvolvimento de vocês e aí entre hoje e segunda-feira a gente vai conversando para fechar já certinho o de todo mundo. Beleza?  
**Rudolfo Borges Oliveira:** Henrique,  
**Luiz Morais:** Não.  
**Rudolfo Borges Oliveira:** só para te atualizar, cara, o Kid votou ontem, aí na próxima semana eu devo puxar aquela aquele spike lá do endimento ali do  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** do re é necessário.  
**Henrique Luiz Sousa:** Uhum. Ah, beleza.  
**Rudolfo Borges Oliveira:** Puxa o card e com que eu fico mais tranquilo.  
**Henrique Luiz Sousa:** Boa. E  
**Rudolfo Borges Oliveira:** até puxar o discover de pics lá e eu vou ficar um pouco mais solto aqui para poder tá dado  
**Henrique Luiz Sousa:** ah, maravilha, cara. E, pô,  
**Rudolfo Borges Oliveira:** aqui.  
**Henrique Luiz Sousa:** se você tiver algum papo com o Aurélio aí, alguma coisa prevista para próxima semana, dá uma perguntada para ele também sobre a a questão da das collections do Postum ali que a gente que o Akira levantou.  
**Rudolfo Borges Oliveira:** Tá beleza, fechado. Eu tenho um papo de segunda-feira sobre uns pontos ali de Pix.  
**Henrique Luiz Sousa:** Boa. Ah, maravilha.  
   
 

### A transcrição foi encerrada após 00:24:43

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 abr. 17, 2026

## Evandro / Aurelio

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Evandro / Aurelio](https://calendar.google.com/calendar/event?eid=N3I4dGI4M29vZmdxdDAzdGx0azdjMWJkM2wgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?usp=drive_web&tab=t.yog3zhd2ruhe) 

  
  

### Resumo

Reunião definiu padronização de arquitetura via ADR e centralização de fluxos de IA no Backstage corporativo.  
  
**Padronização de código e IA**  
A padronização de estruturas de software é essencial para aumentar a eficácia da inteligência artificial. Definir um padrão arquitetural evita desperdícios recorrentes na criação de contexto para novos repositórios.  
  
**Scorecard e governança técnica**  
A implementação de um scorecard baseado em ADR garantirá a conformidade técnica das aplicações. A centralização de workflows no Nucleons facilitará a análise de refatoração em larga escala.  
  
**Infraestrutura central e idiomas**  
O Backstage será a plataforma central para documentação e contexto, utilizando PRs para atualizações. Documentações geradas pela IA deverão ser obrigatoriamente em português para garantir acessibilidade.

  
  

### Próximas etapas

  - \[Aurelio Saraiva\] Centralizar Workflow: Mover fluxo de trabalho de revisão de arquitetura para repositório central Nucleons. Permitir uso desse workflow em múltiplos projetos.
  - \[Evandro Chimatti de Camargo\] Criar Comando: Desenvolver comando para replicar a lógica do fluxo de trabalho. Incluir esta funcionalidade dentro do Cloud.
  - \[Evandro Chimatti de Camargo\] Desenvolver Plugin: Criar plugin para Backstage para integrar contexto específico da aplicação. Usar repositório squad-context como fonte.
  - \[Evandro Chimatti de Camargo\] Obter Lista: Contatar Rafa para conseguir lista atualizada das squads de engenharia.
  - \[Evandro Chimatti de Camargo\] Ajustar Idioma: Falar com Alif para verificar idioma de geração de documentação. Ajustar comando para utilizar português.
  - \[Evandro Chimatti de Camargo\] Liberar Licença: Conceder licença Pro Max do Cloud para Aurelio.

  
  

### Detalhes

  - **Discussão sobre Padrões de Desenvolvimento de Software e IA**: O Aurelio Saraiva iniciou a conversa sobre a necessidade de definir padrões de desenvolvimento de software e organização de código para aumentar a tração com a IA. A falta de padronização em vários projetos – em nomenclatura e organização de pastas – gera um desperdício, pois exige a criação de um novo contexto de informação sobre o projeto para cada repositório ([00:01:14](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.whu34n7gkttp)). O objetivo é padronizar estruturas para que a IA possa produzir tarefas para normalizar projetos existentes e garantir que novos projetos sigam a nova estrutura ([00:02:09](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.6afiphwykmqk)).
  - **Proposta Inicial de Contextos Específicos por Squad**: O Evandro Chimatti de Camargo compartilhou um esboço de comandos prontos e um pré-fluxo para otimizar o desenvolvimento, que incluía a ideia de ter comandos com escopo por \*squad\* ([00:03:06](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.z5q2ch6hj89l)). Para evitar a repetição de código, eles estavam considerando gerar um repositório com um contexto de conhecimento específico por \*squad\* e usar isso para gerar um \*plugin\* personalizado ([00:04:12](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.x8vzz0jzdoao)).
  - **Desafio da Padronização por Squad**: O Aurelio Saraiva levantou o problema de que não existe um padrão de \*software\* definido por \*squad\*, mas sim um padrão de processo de time, visto que as \*squads\* herdaram aplicações de diferentes contextos, resultando em desorganização ([00:05:16](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.1vpk0hmsvmg)). O Aurelio Saraiva afirmou que a padronização por \*squad\* é difícil de ser alcançada em termos de desenvolvimento, sendo mais realista definir processos e o escopo de trabalho em termos de negócio ([00:06:10](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.pyixyg3jl8l)).
  - **Análise de Aplicações Existentes e o Modelo Ideal**: Foi discutido que as únicas aplicações que atualmente seguem o novo modelo padrão são as novas aplicações de \*autoec\*. O Aurelio Saraiva sugeriu que seria útil rodar o \*Opus\* em vários repositórios para analisar o quão distantes os projetos estão do padrão ideal e gerar uma lista de distâncias ([00:07:04](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.a4sfu5olfncw)). O Evandro Chimatti de Camargo notou que existem basicamente dois grupos de aplicações: as que estão no padrão novo e as que não estão ([00:08:08](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.7m0ur33m8czx)).
  - **Utilização da Documentação ADR para Referência de Padrões**: O Aurelio Saraiva informou que não seria necessário analisar as três novas aplicações como padrão, pois a própria ADR já contém as informações necessárias, incluindo exemplos de código e estruturas ([00:08:08](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.7m0ur33m8czx)). A documentação ADR traz a estrutura de camadas, exemplos de código, e o guia completo de como o projeto deveria se estruturar, como nomenclatura de API, organização de DTOs, e exceções, sendo uma referência completa para o trabalho ([00:12:37](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.d2jmz4wt1cd6)).
  - **Necessidade de um Scorecard para Análise de Conformidade**: O Evandro Chimatti de Camargo sugeriu a criação de um \*scorecard\* baseado na ADR para tornar a análise do modelo mais assertiva, evitando \*outputs\* ligeiramente diferentes a cada análise. O Aurelio Saraiva concordou com a necessidade de rodar a análise em várias aplicações para gerar tarefas customizadas de \*refactoring\* ([00:13:36](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.jniwksvbq9cr)). Eles concordaram que a refatoração para o novo modelo de arquitetura é um acelerador e facilitador para escalar a padronização na empresa ([00:14:51](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.okd4lbcfozuq)).
  - **Relevância do Contexto de Negócio da Squad e Backstage**: Eles determinaram que, apesar das diferenças na arquitetura, o contexto de negócio de cada \*squad\* e sua missão permanecem relevantes para a IA ao construir soluções ([00:15:48](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.exo20aenhz5)). O mapa de dependência das aplicações pode ser obtido através do \*Backstage\*, que contém o \*catalogue info\* com o mapa de dependência da aplicação, sendo a fonte de informação preferencial ([00:16:55](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.rxboi5ocm9w2)). A sugestão é criar um \*plugin\* no \*Backstage\* para consumir informações de contexto específico da \*squad\* ([00:25:22](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.by4q60r3k1bo)).
  - **Melhoria e Centralização de Workflows no Nucleons**: O Evandro Chimatti de Camargo mencionou a possibilidade de ter um comando no \*plugin\* inicial para gerar o \*scorecard\* de \*compliance\* com o guia de arquitetura ([00:22:13](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.twu8m226kmpf)). O Aurelio Saraiva observou que há um \*GitHub Action\* em uso nas novas aplicações que fornece uma análise de arquitetura, e a ideia é centralizar esse \*workflow\* no repositório do \*Nucleons\* para ser injetado no \*pipeline\* de todos os projetos, o que pode ser replicado ([00:23:14](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.fyfe54f0c2zr)).
  - **Uso e Manutenção do Backstage**: Eles discutiram o papel do \*Backstage\* como uma ferramenta central para agregação de informações, como documentação ADR e \*Swagger\* ([00:27:47](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.agg7z7cm05oc)). Eles concordaram em dar mais atenção ao \*Backstage\* para transformá-lo na plataforma central da engenharia, mas que a edição de informações de contexto deve ser feita nos repositórios via PRs, pois o time já está acostumado com essa forma de trabalho ([00:29:41](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.u6hjg2ahac2w)). Para obter uma lista de \*squads\* de engenharia, foi sugerido consultar o Rafa ([00:30:38](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.9we3klr3mqmp)).
  - **Diretrizes de Idioma para Documentação e Código**: O Aurelio Saraiva levantou a questão do idioma, afirmando que toda a documentação gerada pela IA deve ser em português, pois a dificuldade com o inglês na área de tecnologia é significativa, e as pessoas tendem a não ler textos longos em inglês ([00:31:30](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.skeil3nzbnik)). Por outro lado, o código deve ser escrito em inglês, enquanto comentários no código podem ser em português ou inglês ([00:33:29](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.t2lfa1pdel4t)).
  - **Liberação da Licença Premium do Cloud**: O Aurelio Saraiva perguntou sobre a liberação da licença \*Pro Max\* do Cloud, ao que o Evandro Chimatti de Camargo respondeu que ainda não liberou. O Evandro Chimatti de Camargo observou que o Aurelio Saraiva é o funcionário mais esforçado, de acordo com as métricas, e que ele se sentiria obrigado a liberar a licença \*premium\* ([00:35:37](https://docs.google.com/document/d/1OBCOLmejTwxRNsIDoxQpTkBsHEOHIrZwQUHTmweikRQ/edit?ouid=108913238464406425154#heading=h.u8ll48lwsvqp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=4BJX3x3Jf3FXJdDPZoFrDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 17 de abr. de 2026

## Evandro / Aurelio - Transcrição

### 00:00:00

   
**Evandro Chimatti de Camargo:** Oba\!  
**Aurelio Saraiva:** E aí, Evandro? Beleza?  
**Evandro Chimatti de Camargo:** E aí, meu jovem? Trabalhando até tarde hoje.  
**Aurelio Saraiva:** Ah, o horário padrão, né? Sempre.  
**Evandro Chimatti de Camargo:** Ah, se que daí acho que aí já é noite,  
**Aurelio Saraiva:** Eh,  
**Evandro Chimatti de Camargo:** né?  
**Aurelio Saraiva:** eu vou até às 9 agora com horário de verão.  
**Evandro Chimatti de Camargo:** Pode crer. E aí?  
**Aurelio Saraiva:** É que tá achando a com Sérgio lá.  
**Evandro Chimatti de Camargo:** Ah, Reners, tranquilo, cara.  
**Aurelio Saraiva:** Muda, muda todo. V sempre com uma coisa diferente nova. Parece que ele tá Parece que ele tá mais atualizado do que a  
**Evandro Chimatti de Camargo:** É, então assim, a reunião com ele é sempre dinâmica,  
**Aurelio Saraiva:** gente  
**Evandro Chimatti de Camargo:** né? Você não pode esperar um roteiro. Do nada assim parece uma dúvida que não tinha muita coisa a ver, mas vamos embora.  
   
 

### 00:01:14

   
**Aurelio Saraiva:** tomou conta da reunião  
**Evandro Chimatti de Camargo:** É.  
**Aurelio Saraiva:** inteira.  
**Evandro Chimatti de Camargo:** Ai, ai. Boa. Eh, eu não cheguei a ver ainda, mas eu vi tua mensagem sobre aquelas duas ADR que tu mandou.  
**Aurelio Saraiva:** Ah, não, tranquilo. Não precisa olhar agora,  
**Evandro Chimatti de Camargo:** Deixa eu  
**Aurelio Saraiva:** não, tá? Mas eh sobre elas ali, tá? Eh, cara,  
**Evandro Chimatti de Camargo:** Hum.  
**Aurelio Saraiva:** eu tô tentando trabalhar em algumas coisas pra gente definir eh alguns padrões, tá, de desenvolvimento de software, né,  
**Evandro Chimatti de Camargo:** Mhm.  
**Aurelio Saraiva:** de organização de código pra gente começar a ganhar mais tração com com a IA, tá? Porque é o seguinte, para que a gente tenha meio que um padrão meio que seguindo em todos os projetos,  
**Evandro Chimatti de Camargo:** Так.  
**Aurelio Saraiva:** tá? Vários projetos tão tão tão despadronizad. Por exemplo, tem, cara, tem projeto que chama de um jeito a nomenclatura, tem projeto que organiza pasta de outro, pacote de outro jeito, né?  
   
 

### 00:02:09

   
**Aurelio Saraiva:** E aí isso gera uma eh um desperdício aí, porque a gente tem que criar um processo de contexto, tá? que tem que criar contexto de informação sobre aquele projeto para cada repositório,  
**Evandro Chimatti de Camargo:** É porque cada um faz de um jeito, né?  
**Aurelio Saraiva:** porque cada um faz de um jeito,  
**Evandro Chimatti de Camargo:** Enquanto tivesse um padrão,  
**Aurelio Saraiva:** tá? Eh, e aí é é cara,  
**Evandro Chimatti de Camargo:** um só.  
**Aurelio Saraiva:** é muito f\*\*\* de de escalar esse tipo de coisa, né?  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** E aí é a gente já tinha esse problema antes, né? Só que agora com a IA a gente consegue padronizar um monte de coisa, eh, mais, né? Por quê?  
**Evandro Chimatti de Camargo:** Угу.  
**Aurelio Saraiva:** Porque eu consigo pegar esse o design doc de como é que uma aplicação de vídeo tá sendo escrita e organizada, né? e eu consigo fazer com que eh o agente produza tarefas para normalizar a a estrutura, né? Isso é uma boa intera. Então, os projetos antigos, né, dá para dá para criar processos aí para criar tarefas para normalizar a estrutura e e simplificar, né, os projetos novos, né, nascem nessa nova estrutura já.  
   
 

### 00:03:06

   
**Aurelio Saraiva:** Então é isso que a gente tentando ganhar aí com criar algumas skill, né, com esses padrões aí, tá? tanto de PT guide, de uso de biblioteca, cara, organização de código, né, como dividir, desenvolver, eh, ter isso estruturado, tá? Aí eu precisar depois só uma uma ajuda sua, tá, cara?  
**Evandro Chimatti de Camargo:** M.  
**Aurelio Saraiva:** Eh, como é que a gente transforma esse negócio para ser para ser uma skill utilizada por por todo mundo, otimizada, né?  
**Evandro Chimatti de Camargo:** Então, cara, você sabe que justamente por essa variação de contexto, pra gente não ter esse padrão ainda definido, eu tava até fazendo isso aqui agora. Hoje mais cedo eu falei com o com o Alef, deixa eu puxar o repositório para te mostrar. E assim, ó, isso aqui é um esboço do começo da ideia. Todos esses processos básicos aí, as etapas do do desenvolvimento desde gerar uma história.  
**Aurelio Saraiva:** Você tá compartilhando uma tela comigo?  
**Evandro Chimatti de Camargo:** Não, mandei um link para você no ADM para você ver o  
**Aurelio Saraiva:** Ah, tá. Pera  
**Evandro Chimatti de Camargo:** rap.  
   
 

### 00:04:12

   
**Aurelio Saraiva:** aí. Ah, tá aqui. Achei. Ah, tem um negócio de comandos prontos  
**Evandro Chimatti de Camargo:** Boa. Isso. Então,  
**Aurelio Saraiva:** já.  
**Evandro Chimatti de Camargo:** a gente tinha feito um refinamento de de prompt e de, né, contexto ali no comando para ele conseguir fazer a tarefa sem ter que ficar, não, agora vai lá e faz isso, agora vai lá e faz isso. Isso aqui era um meio que um pré-fluxo definido.  
**Aurelio Saraiva:** Угу.  
**Evandro Chimatti de Camargo:** Ah, aí a gente tava discutindo sobre ter esses comandos scopados por squad, por exemplo, sei lá, Epic CC ou Epic Auto refim, se houver alguma diferença entre eles, você adicionar essas nuances ali dentro do contexto do comando. Ah, só que para fazer isso não ficar um copia, cola e repete, né, 200 milhões de vezes. Eu tava fazendo agora,  
**Aurelio Saraiva:** Угуm.  
**Evandro Chimatti de Camargo:** peguei aqui um de uma apresentação a nome das squades que a gente tem e eu ia gerar um repositório com um contexto de conhecimento específico de squad, tipo, pô, nesse contexto aqui, que que tem de diferente do padrão, por exemplo?  
   
 

### 00:05:16

   
**Evandro Chimatti de Camargo:** E aí cada pastinha ia colocando esses contextos, tal, essas peças de conhecimento, e a gente usasse isso daí para gerar um plugin personalizado ali para squad. Então eu jogar isso numa pipezinha, fazer a injeção desse contexto lá e gerar o plugin pro cara usar dentro da squad dele.  
**Aurelio Saraiva:** Tá?  
**Evandro Chimatti de Camargo:** Quando a gente  
**Aurelio Saraiva:** É isso, esse esse é um ponto que talvez eh você vai enfrentar bastante problema,  
**Evandro Chimatti de Camargo:** tira  
**Aurelio Saraiva:** tá? Eh, porque o que acontece, tá? Não existe um padrão por squad, tá?  
**Evandro Chimatti de Camargo:** hum  
**Aurelio Saraiva:** Eh, quando a gente tá falando de squad,  
**Evandro Chimatti de Camargo:** M.  
**Aurelio Saraiva:** a gente tem acaba acaba tendo um padrão de eh de processo do time, mas não necessariamente de software, tá? Eh, e cada aplicação eh pode estar num padrão diferente, tá? Por quê? Porque eh o time ele foi herdando aplicações que vieram de outro time, de outros contextos e meio que virou uma bagunça, tá? O que que você vai conseguir em termos de de square, tá?  
   
 

### 00:06:10

   
**Aurelio Saraiva:** processos, tá? E talvez definir o qual que é o os copos de trabalho do time em termos de negócio. Por exemplo, dentro da Acreditas, né? Qual que é o corpo desse time? Que que ele é responsável, né? Quais são as aplicações e tudo mais, né? Mas você não, dificilmente você vai conseguir, olha, eh, esse é o padrão de desenvolvimento desse time, tá? Então, só para, eh,  
**Evandro Chimatti de Camargo:** Não faz sentido dele.  
**Aurelio Saraiva:** para você não se para você não se iludir aí com desses estruturas.  
**Evandro Chimatti de Camargo:** Justo. E assim, por mais que a gente tenha fragmentado esses padrões que estão sendo usados hoje, a gente tem pelo menos um número definido de padrões diferentes. Tipo assim, a gente consegue identificar, olha, sei lá, essas quatro, cinco aplicações estão usando esse padrão que não é o que a gente quer. Essas outras 10 estão usando mais ou menos isso aqui. A gente consegue definir isso,  
**Aurelio Saraiva:** Eh, não tá, não consegue, tá?  
   
 

### 00:07:04

   
**Aurelio Saraiva:** Eh,  
**Evandro Chimatti de Camargo:** cara?  
**Aurelio Saraiva:** hoje o que eu tô, o que eu tava tentando fazer, é, beleza, tava tentando definir essas essas esquivas aqui, né, principal eh, com base no como as aplicações deveriam estar organizadas, né, pegar as principais aplicações da Acreditas, principalmente as que são em plataforma, não as satélites, né, mas e e tentar rodar o Opus em vários repositórios aí,  
**Evandro Chimatti de Camargo:** Mhm.  
**Aurelio Saraiva:** né, para fazer uma análise de o quão distante esses projetos estão  
**Evandro Chimatti de Camargo:** Uh.  
**Aurelio Saraiva:** da do do que a gente imagina de ideal, né? Talvez aí com isso a gente consegue gerar uma uma lista de para saber o quão distante aí como é que tá essas aplicações, né?  
**Evandro Chimatti de Camargo:** Tá. A gente tem alguma aplicação que tá no modelo dela?  
**Aurelio Saraiva:** As aplicações novas de autoec novo, tá? Que estão sendo desenvolvidas.  
**Evandro Chimatti de Camargo:** Só isso. Tá.  
**Aurelio Saraiva:** A gente tem uma,  
**Evandro Chimatti de Camargo:** Tô,  
**Aurelio Saraiva:** duas, cara, foram três aplicações criadas dentro do novo  
   
 

### 00:08:08

   
**Evandro Chimatti de Camargo:** tá bom?  
**Aurelio Saraiva:** formato.  
**Evandro Chimatti de Camargo:** Então, a gente basicamente tem dois grupos, o grupo de aplicações que estão no padrão novo e os que não tão. Isso tá bem definido, tá?  
**Aurelio Saraiva:** Sim.  
**Evandro Chimatti de Camargo:** a gente conseguiria usar essas três como um padrão para fazer uma uma metaanálise aí e conseguir falar: "Olha, esse repositório aqui tá dentro daquele padrão das três ou dentro do padrão ali tem uma referência de implementação e aí fazer o que você falou de ir analisando rep,  
**Aurelio Saraiva:** Aham. É, então é que tá,  
**Evandro Chimatti de Camargo:** né?  
**Aurelio Saraiva:** a gente não precisaria nem analisar o projeto, tá? Eh, a própria a própria DR já teria essas informações aí,  
**Evandro Chimatti de Camargo:** Hum.  
**Aurelio Saraiva:** tá? Ela tem ela tem vários exemplos de código lá de estruturas. Quer ver?  
**Evandro Chimatti de Camargo:** Tá, entendi. Então não vou precisar preocupar com os as três app lá e nem analisar  
**Aurelio Saraiva:** Ah, não.  
**Evandro Chimatti de Camargo:** isso,  
**Aurelio Saraiva:** Quer ver?  
   
 

### 00:08:54

   
**Aurelio Saraiva:** Ó, cara, deixa eu, eu vou compartilhar rapidinho com a minha tela para você ver.  
**Evandro Chimatti de Camargo:** tá?  
**Aurelio Saraiva:** Hum. Eu tô apanhando aqui do meu teclado. Eu tô mudando de teclado. Eu tô com orto linear e  
**Evandro Chimatti de Camargo:** Ah, é, vai um tempo, viu?  
**Aurelio Saraiva:** explicado.  
**Evandro Chimatti de Camargo:** Eu eu nem quis tentar porque eu falei, mano, vou vou demorar muito tempo para me acostumar com isso aí. Você tá usando stagger também ou não?  
**Aurelio Saraiva:** Isso padrão eu uso stagger, né?  
**Evandro Chimatti de Camargo:** Ah, não, desculpa.  
**Aurelio Saraiva:** Não,  
**Evandro Chimatti de Camargo:** Split.  
**Aurelio Saraiva:** isso. Tô usando,  
**Evandro Chimatti de Camargo:** Falei errado.  
**Aurelio Saraiva:** tô usando split ortolinear.  
**Evandro Chimatti de Camargo:** p\*\*\*, você fez. Mas você mudou isso dois uma vez só.  
**Aurelio Saraiva:** Sim, essa aqui, ó.  
**Evandro Chimatti de Camargo:** Ah, o HK ou não?  
**Aurelio Saraiva:** Ah, esse é o MK, né?  
**Evandro Chimatti de Camargo:** MK é o o Ah,  
   
 

### 00:09:49

   
**Aurelio Saraiva:** MK é o Molander.  
**Evandro Chimatti de Camargo:** é outro.  
**Aurelio Saraiva:** Sim. É.  
**Evandro Chimatti de Camargo:** É porque eu tinha visto muito parecido com esse modelo aí de uma iniciativa no Quickstart. que  
**Aurelio Saraiva:** Ah, eu te eu te mando o link aí. Ele é cara o ele ele é considerado um dos  
**Evandro Chimatti de Camargo:** está  
**Aurelio Saraiva:** melhores do mundo, segundo o pessoal aí.  
**Evandro Chimatti de Camargo:** deixa eu ver aqui. Bom, o que eu conhecia que tem inclusive um negocinho vermelho aí, que eu vi o vermelho, achei que fosse, é esse cara aqui. Lá em 2014, 2015, eles tinham lançado e começaram no Kickstarter. Esand eu não  
**Aurelio Saraiva:** Ah, tá. Não, não é. Deixa eu ver aqui.  
**Evandro Chimatti de Camargo:** conheço  
**Aurelio Saraiva:** Pera aí um momento. Deixa mandar já.  
**Evandro Chimatti de Camargo:** já achei já. Esse é o MK1.  
**Aurelio Saraiva:** É o MK1.  
   
 

### 00:10:57

   
**Evandro Chimatti de Camargo:** Pô, legal. Mas esquece pro Brasil isso  
**Aurelio Saraiva:** Ã,  
**Evandro Chimatti de Camargo:** aqui.  
**Aurelio Saraiva:** ó, mandei o link aí, não sei se é o mesmo que você tem, mas não é, não é esse aí, tá? em si, tá? Mas aí ali dentro você acha o link do dos outros teclados, fornecedor  
**Evandro Chimatti de Camargo:** Ah,  
**Aurelio Saraiva:** mesmo.  
**Evandro Chimatti de Camargo:** ah, eu vi o DK1, tá na página inicial deles bem na cara.  
**Aurelio Saraiva:** É, você chegou, vem vem de Taiwan, né?  
**Evandro Chimatti de Camargo:** Sim, é esse aqui que eu eu peguei esse fomão lender,  
**Aurelio Saraiva:** É,  
**Evandro Chimatti de Camargo:** eu caí nesse aqui.  
**Aurelio Saraiva:** é esse mesmo, cara. Aí eu tô me adaptando a ele, cara.  
**Evandro Chimatti de Camargo:** Boa.  
**Aurelio Saraiva:** Tô dois dias já aqui sofrendo um pouco, né? Mas consigo, consigo andar assim. Perdi um pouco de velocidade para caramba aqui  
**Evandro Chimatti de Camargo:** Justo, cara.  
   
 

### 00:11:40

   
**Aurelio Saraiva:** deetação.  
**Evandro Chimatti de Camargo:** Meu único problema de ir para um para um negócio desse é que depois eu não vou conseguir não levar isso aqui para onde eu  
**Aurelio Saraiva:** Nossa, mas aí eh eu também pensei nisso aí, cara. Mas eu fiquei,  
**Evandro Chimatti de Camargo:** for.  
**Aurelio Saraiva:** cara, eh já foi a época que eu usava o notebook, ficava indo de lugar para outra com o notebook, sabe? Basicamente a gente tá em casa quase que 90% das vezes, então o tempo de deslocamento é muito curto,  
**Evandro Chimatti de Camargo:** É.  
**Aurelio Saraiva:** pelo menos para mim,  
**Evandro Chimatti de Camargo:** Mhm. Ah,  
**Aurelio Saraiva:** tá?  
**Evandro Chimatti de Camargo:** eu ainda uso bastante on the goal e no person, cara, eu ia ficar catando mil que nem um velho que voltar pro  
**Aurelio Saraiva:** É, quando eu tô impresso, não consigo nem codar.  
**Evandro Chimatti de Camargo:** proger.  
**Aurelio Saraiva:** Se eu conseguir catar o M, tá bom. Mas beleza, vou vou vou lá aqui, ó. Eh,  
**Evandro Chimatti de Camargo:** Vamos lá.  
**Aurelio Saraiva:** o que acontece, tá?  
   
 

### 00:12:37

   
**Aurelio Saraiva:** Tem a DR aqui, tá?  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** Ela traz aqui a estrutura de camadas, né? Estrutura de pasta que deveria estar organizando o projeto, né? Traz alguns exemplos de códigos aqui, né? Mas eh a gente tem o guia completo aqui, tá? Então aqui eu tenho o guia completo, né?  
**Evandro Chimatti de Camargo:** Sì.  
**Aurelio Saraiva:** De como é que tudo se estrutura. Então, nomenclatura de IPI, como é que deveria organizar eh controle DTO, exception, CFCA, SQS, cara. Aí eu tenho detalhe aqui de um monte de coisa, tá?  
**Evandro Chimatti de Camargo:** Tak.  
**Aurelio Saraiva:** Aí tenho exemplo aqui de como não deveria, como deveria,  
**Evandro Chimatti de Camargo:** Ok.  
**Aurelio Saraiva:** cara. Eh, então tem tem tá tá b tá bastante completo, tá?  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** Então, eh, então assim, você não precisaria olhar essas outras aplicações em si, tá? Você poderia trabalhar só com esse daqui como referência,  
**Evandro Chimatti de Camargo:** Entendi.  
   
 

### 00:13:36

   
**Evandro Chimatti de Camargo:** É,  
**Aurelio Saraiva:** né?  
**Evandro Chimatti de Camargo:** o único detalhe é que daí eu acho que a gente precisa criar um scorecard baseado nessa DR para análise do modelo ser mais assertiva. senão cada vez que você vai ter uma análise, você vai ter um output ligeiramente diferente.  
**Aurelio Saraiva:** Sim, sim. Não, ten que criar um é assim, eu tenho que rodar em várias aplicações em si, né, gerar uma uma análise, né?  
**Evandro Chimatti de Camargo:** M.  
**Aurelio Saraiva:** E eh até porque a gente vai precisar gerar isso para poder gerar tarefas customizadas, né, de refector nessas aplicações,  
**Evandro Chimatti de Camargo:** Sim. Uhum.  
**Aurelio Saraiva:** né?  
**Evandro Chimatti de Camargo:** Entendi. Pô, então assim, meio que vai ser. Você acha que é fora da casinha a gente falar em primeiro, primeiro, entre aspas, refaturar tudo pro modelo novo para depois a gente pensar em otimizar o o tempo de, ou melhor, otimizar os contextos e e a escrita para feature nova.  
**Aurelio Saraiva:** Eh, cara, eu acho que faria sentido a gente já colocar no pipeline, né, do dos times da para começar a adotar os modelos, né?  
   
 

### 00:14:51

   
**Aurelio Saraiva:** Eh, os propriar, a gente cria um processo para propriar, ajudar a refaturar talvez o código, né, e estabilizar a aplicação dentro do formato também, né?  
**Evandro Chimatti de Camargo:** Ja.  
**Aurelio Saraiva:** Aí o que dá para fazer é a gente pode ver de como é que a gente acelera a padronização de sítio C, tá? Já para para usar, porque aí a gente começa a validar e testa esse processo aqui com mais detalhes, né? Eh,  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** e a gente já também tem autoact ali novo, né, também utilizando esse processo, tá? Então, daria pra gente começar a expandir ali para tentar acelerar algumas coisas  
**Evandro Chimatti de Camargo:** Tá, entendi. Então,  
**Aurelio Saraiva:** também.  
**Evandro Chimatti de Camargo:** como parte do piloto, a gente já pensar na refaturação pro modelo novo do guer arquitetura.  
**Aurelio Saraiva:** É, eu acho que é assim, eh, é um pré-requisito, cara. Não é um pré-requisito, mas eu acho que vai facilitar bastante pra gente conseguir escalar pra empresa,  
**Evandro Chimatti de Camargo:** É um acelerador  
**Aurelio Saraiva:** porque se cada aplicação tá num formato diferente, aí cada um vai ter que construir o seu o seu contexto.  
   
 

### 00:15:48

   
**Evandro Chimatti de Camargo:** de  
**Aurelio Saraiva:** E aí é cada um vai construir do seu jeito,  
**Evandro Chimatti de Camargo:** justo. Tá.  
**Aurelio Saraiva:** né? Eu acho que eu acho que é difícil escalar, sabe?  
**Evandro Chimatti de Camargo:** Tir  
**Aurelio Saraiva:** É, e se a gente não tem padrão  
**Evandro Chimatti de Camargo:** justo. E assim, tirando eh essas diferenças que a gente tem hoje de arquitetura da aplicação, ainda faria algum sentido ou tem algum algum tipo de relevância eh os contextos das squadras em si, do tipo, sei lá, dependências de serviços ou porque assim, claro que o a gente pode descobrir isso olhando a a base de código, mas se a gente tem isso mapeado antes, ele não tem que descobrir o que é para depois puxar essas informações. Aí minha pergunta fica, por exemplo, sei lá, em CTOC, em Insurance, em em Trust, ContX, Ris Platform, faria sentido ter alguma peça de conhecimento que é relevante para squad como um todo, seja de contexto de negócio, seja de dependência de aplicação, essas  
**Aurelio Saraiva:** Eh,  
**Evandro Chimatti de Camargo:** coisas,  
   
 

### 00:16:55

   
**Aurelio Saraiva:** sim. Eh, cara, eh, cada squad tem uma missão, tá?  
**Evandro Chimatti de Camargo:** tá?  
**Aurelio Saraiva:** E talvez a gente deveria trazer essa missão de contexto de negócio para paraa IA quando ela tá construindo as soluções, tá? Eh, então faz sentido a gente ter esse essa estrutura aqui,  
**Evandro Chimatti de Camargo:** Tá.  
**Aurelio Saraiva:** tá? Eh, sobre o mapa de dependência das aplicações, a gente pode usar o próprio backstage para isso, tá? Eh,  
**Evandro Chimatti de Camargo:** Tá.  
**Aurelio Saraiva:** deixa eu abrir aqui,  
**Evandro Chimatti de Camargo:** Tem MCP backstage?  
**Aurelio Saraiva:** cara. Ainda não tem, cara. A gente tem que criar lá.  
**Evandro Chimatti de Camargo:** Угуm.  
**Aurelio Saraiva:** Mas o que eu queria comentar é que assim, beleza, dá para comentar, dá para consultar isso no backstage, tá? Mas as aplicações tem o catálogo info aqui, né, que você conhece e ela tem aqui,  
**Evandro Chimatti de Camargo:** Угуm.  
**Aurelio Saraiva:** cara, o mapa de dependência dela, tá? Então essa aplicação depende desse processo aqui.  
   
 

### 00:17:59

   
**Evandro Chimatti de Camargo:** M.  
**Aurelio Saraiva:** Então isso aqui é validado também no por request analyzer, tá? Que a medida que as pessoas vão criando novas integrações com serviço, isso é confrontado com o Data Dog, que faz uma análise de referência das aplicações, né? e avisa o desenvolvedor que aquela aplicação ela tá faltando mapa de dependência dela, tá? Então você então se você quiser, por exemplo, ah, pessoa tá escrevendo código em perso,  
**Evandro Chimatti de Camargo:** Ah,  
**Aurelio Saraiva:** tá? Quais são as eh as dependências de pers? Cara, alfa e document. Então, se o agente ele conseguiria olhar essa essa informação e acessar os repositórios dessas duas aplicações,  
**Evandro Chimatti de Camargo:** Entendi.  
**Aurelio Saraiva:** inclusive para ganhar mais contexto, né? ou fazer modificações em que for necessári expandir também.  
**Evandro Chimatti de Camargo:** Tá, entendi. Legal.  
**Aurelio Saraiva:** E aí que tá, ele pode ler isso no próprio repositório, tá? Eh, ou ele pode ler isso direto do backstage,  
**Evandro Chimatti de Camargo:** Tá,  
**Aurelio Saraiva:** tá?  
   
 

### 00:19:02

   
**Aurelio Saraiva:** Aí tem que criar um MCP.  
**Evandro Chimatti de Camargo:** tá beleza. Bom, eu, pelo que eu vi que tem um plugin pro backstage já que que transforma, que disponibiliza o MCP para isso. É.  
**Aurelio Saraiva:** É, inclusive a gente ia precisar disso ali, cara, porque assim, o backstage ele também eh fornece todo o openi,  
**Evandro Chimatti de Camargo:** Угуm.  
**Aurelio Saraiva:** tá? Então, quando eu quero saber o o openi, né, o swager, né, de uma aplicação, isso tá no backstage, tá? Eu não deveria ter que fazer download manualmente de algum local e informar o agente de qual que é o contrato daquele serviço. Cara, está no backstage já. Então, se eu sei que o eh que o serviço aqui é document, né, cara, só através dessa informação aqui eu conseguiria pegar toda a documentação de API dessa aplicação no backstage já e eu a gente eh saber exatamente, cara, quais são os parâmetros, quais são os argumentos, quais são o retorno, tá tudo lá,  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** sabe?  
**Evandro Chimatti de Camargo:** Ele conseguiria pegar o contrato de person document de autentication.  
   
 

### 00:20:08

   
**Aurelio Saraiva:** De sei eu  
**Evandro Chimatti de Camargo:** Sem problema.  
**Aurelio Saraiva:** conseguiria pegar, sabe? Em vez de você ter que navegar em vários repositórios para pegar isso, né, você consegue bater direto no Creditas dev, né, e consultar essa informação lá em formato de, né, que é o do Swager,  
**Evandro Chimatti de Camargo:** Sim,  
**Aurelio Saraiva:** né?  
**Evandro Chimatti de Camargo:** tá legal. Bom saber. Hum. Tá. Então, além da missão das squads lá, não teria muito mais o que fazer, né, a nível de squad.  
**Aurelio Saraiva:** Não, cara, eu acho que não, porque aí é eh eu acho que cada spad vai ter que criar seu próprio contexto  
**Evandro Chimatti de Camargo:** Tá?  
**Aurelio Saraiva:** inicial.  
**Evandro Chimatti de Camargo:** Ah, e assim, ó, um um exemplo, se eu sei que tem uma integração com o Bitrix, aquele serviço russo lá de de ERP, isso, por exemplo, seria algo que faz sentido a gente colocar no contexto específico da SQED?  
**Aurelio Saraiva:** Sim, porque só eles usam, por exemplo,  
**Evandro Chimatti de Camargo:** Entendi.  
**Aurelio Saraiva:** só eles usam e e não só isso, né?  
   
 

### 00:21:13

   
**Aurelio Saraiva:** Bitrix deveria morrer, né? Eh, o time tá trabalhando no si para para matar o eh tá refazendo a estrutura para matar o o  
**Evandro Chimatti de Camargo:** Mas cara,  
**Aurelio Saraiva:** Bitrix.  
**Evandro Chimatti de Camargo:** justo, mas eu olhei lá as os triggers, os orfog os cara tem lá com WhatsApp e mano, um caso que eu olhei, eu falei: "Bê louco, sei que isso aqui não tem condição. Nunca que eu vou conseguir mapear isso aqui tudo sozinho." Tipo, né? Se eu fosse pensar na em fazer, falei: "Cara, é muita coisa, é muito detalhe, muito if else dentro de ifels."  
**Aurelio Saraiva:** É muito cara, os cara faz negócio macro lá.  
**Evandro Chimatti de Camargo:** É, então os consultores estão de parabéns, cara. Os caras tão literalmente queraram um programa ainda no programa.  
**Aurelio Saraiva:** Eh, o é o Excel, né? Transformaram eh quase como Excel, né? Você vai ali,  
**Evandro Chimatti de Camargo:** É.  
**Aurelio Saraiva:** começa a programar um monte de máquina.  
**Evandro Chimatti de Camargo:** Tipo isso, habilitaram o VBA na planilha e estão lá.  
   
 

### 00:22:13

   
**Evandro Chimatti de Camargo:** Ah, tá beleza. Então, eu vou seguir com a ideia do contexto aqui de de squad ainda, embora não seja que eu tinha pensado inicialmente, ainda vai ter alguma relevância.  
**Aurelio Saraiva:** Mhm.  
**Evandro Chimatti de Camargo:** Eh, então eu acho que vai ter um comando que seria útil para incluir ali no no plugin no kit inicial, é esse de fazer a comparação com o guia de arquitetura pra gente gerar o scorecard de compliance, né?  
**Aurelio Saraiva:** Eh, sim. Inclusive, eh, a gente já tem o GitHub Action nas aplicações, cara, de autoacte act novo, né, que tá usando esse padrão.  
**Evandro Chimatti de Camargo:** Угуm.  
**Aurelio Saraiva:** Eh, e durante o PR que a pessoa tá abrindo, roda um copilot lá que lê, é, não necessariamente esse aqui, tá? Existe uma cópia dessa desse documento nos três repositórios, né? Eu tô eu eu apenas tô considerando isso uma algo externo, né? E ele dá um score lá,  
**Evandro Chimatti de Camargo:** Угу.  
**Aurelio Saraiva:** uma análise do PR da pessoa, né? E assim, olha, isso tá fora do padrão, isso tá dentro do padrão, né? Então,  
   
 

### 00:23:14

   
**Evandro Chimatti de Camargo:** Qual que é uma,  
**Aurelio Saraiva:** a própria hã deixa eu pegar aqui para  
**Evandro Chimatti de Camargo:** qual que é uma aplicação que tá com isso?  
**Aurelio Saraiva:** você. Hum. Tá aí essa aplicação aí, tá? E aí, cara, tem um workflow ali que eles fazem essa análise de arquitetura, copility architecture review,  
**Evandro Chimatti de Camargo:** Oi,  
**Aurelio Saraiva:** tá? Eu tô até para pegar esse esse workflow aqui, né, e levar para um workflow central e para poder ser usado em vários projetos, né?  
**Evandro Chimatti de Camargo:** Uhum. A gente tem um um rapp já de  
**Aurelio Saraiva:** Eu eh  
**Evandro Chimatti de Camargo:** workflow.  
**Aurelio Saraiva:** cara, não tem, mas eu conversei com eh com o Rafa Léo, cara. Eh, e eu a ideia é a gente tentar centralizar isso lá no Nucleons, tá? Existe um repositório, tá?  
**Evandro Chimatti de Camargo:** А угу  
**Aurelio Saraiva:** Que é são as actions do defow do núcleo, né? E aí a gente cria pastinha lá com outros workflow de outros outras estruturas, né? pra gente poder centralizar, tá?  
   
 

### 00:24:32

   
**Aurelio Saraiva:** Hoje meio que tá meio distribuído.  
**Evandro Chimatti de Camargo:** Ne.  
**Aurelio Saraiva:** A gente tem vários repositórios diferentes de times com workflow muito similar, né? Eh, que poderia ser padronizada, né? Okflow de pipeline inteiro dizer assim, sabe? Então, se a gente começa a centralizar isso aí, né? Eu consigo injetar esse tipo de coisa no pipeline de todos os projetos, né? Eh, sem que a pessoa nem perceba, né?  
**Evandro Chimatti de Camargo:** Justo. Tá. Tô tava dando uma olhadinha no no que falou aqui. Eu acho que dá pra gente fazer um comandinho para replicar isso aqui no dentro do Cloud  
**Aurelio Saraiva:** É, eu acho que eu acho que funciona, cara. E o time tem curtido o resultado,  
**Evandro Chimatti de Camargo:** C.  
**Aurelio Saraiva:** tá? O resultado do time, cara, eles acharam fantástico, tá?  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** tá um pouco,  
**Evandro Chimatti de Camargo:** Show de bola.  
**Aurelio Saraiva:** tá um pouco confuso de entender aí que provavelmente que foi feito pelo Iá também, mas o time o time  
   
 

### 00:25:22

   
**Evandro Chimatti de Camargo:** É que tem muita coisa,  
**Aurelio Saraiva:** curtiu.  
**Evandro Chimatti de Camargo:** né? A questão não é nem que, pô, tá difícil de ler aqui. Tem muita informação  
**Aurelio Saraiva:** É que tem muita mistura de código,  
**Evandro Chimatti de Camargo:** mesmo.  
**Aurelio Saraiva:** né, com best, com várias coisas ao mesmo tempo rolando, né?  
**Evandro Chimatti de Camargo:** Uhum. É, pelo menos você dividiu bem ali nos nos vários markdowns.  
**Aurelio Saraiva:** Угуm.  
**Evandro Chimatti de Camargo:** Legal. Tá, eu acho que então é, não vai ter muito aquela questão de gerar um plugin específico do Discord que eu tava pensando. O negócio vai ser gerar só um plugin só com um contexto, eh, contexto padrão, olhando pro pro modelo novo. E aí a gente ter essa peça de conhecimento específico de do squads que a gente vai usar pontualmente de acordo com a necessidade.  
**Aurelio Saraiva:** Legal. Eh, eu tentaria ver uma forma pros times conseguirem colocar informação de contexto no backstage, cara,  
**Evandro Chimatti de Camargo:** Eu  
**Aurelio Saraiva:** tá?  
   
 

### 00:26:29

   
**Aurelio Saraiva:** Criar uma entidade lá que a gente pudesse, algum repositório que pudesse o time agregar essas informações, a gente consegue correlacionar as coisas, né? Fácil, né? Aí dá para criar MCP para consumir isso em vez de ter um local muito  
**Evandro Chimatti de Camargo:** tinha acabado de isso aqui, ó. que era aquele squad contas que eu tava falando.  
**Aurelio Saraiva:** específico.  
**Evandro Chimatti de Camargo:** A gente pode alincar as duas coisas. Dá para fazer um plugin no backstage para puxar o contexto baseado na squad, que é dona da aplicação, a partir desse repositório.  
**Aurelio Saraiva:** Uhum.  
**Evandro Chimatti de Camargo:** E aíage serve a informação de contexto para via MCP ou via qualquer outra  
**Aurelio Saraiva:** Pode  
**Evandro Chimatti de Camargo:** coisa.  
**Aurelio Saraiva:** ser.  
**Evandro Chimatti de Camargo:** Beleza? Acho que é um começo. Eh, uma outra pergunta, até tava falando com o Rafa e Caing h um tempo atrás sobre isso. E a nossa manutenção do backstage hoje,  
**Aurelio Saraiva:** Test backstage em que sentido?  
**Evandro Chimatti de Camargo:** sentido de manter o backstage atualizado e ativamente desenvolver para ele e usar ele com uma ferramenta de primeiro mundo, porque hoje ele meio que tá sendo utilizado como só mais uma ferramenta, né?  
   
 

### 00:27:47

   
**Aurelio Saraiva:** Eh, é, ele é só mais uma ferramenta no dia a dia, mas eh a gente tem feito evoluções aí,  
**Evandro Chimatti de Camargo:** Угуm.  
**Aurelio Saraiva:** o próprio time de FDA tem criado as evoluções lá dentro, tá? Eh, todas a, por exemplo, documentação ADR vai tudo pro backstage, o time consulta lá as documentações das aplicações. Eh, o backstage também agrega todos os swager. Então,  
**Evandro Chimatti de Camargo:** Угуm.  
**Aurelio Saraiva:** assim, eh, não existe um um end point da aplicação de person para acessar o swager, sabe? Existe a aplicação,  
**Evandro Chimatti de Camargo:** Sì.  
**Aurelio Saraiva:** o serviço de person envia o swager pro backstage,  
**Evandro Chimatti de Camargo:** M.  
**Aurelio Saraiva:** isso fica disponível no catálogo lá, né? Então ele faz todo o processo de agregação ali e fora o catálogo de serviço da acredita, né? Então assim, ele não é não é um serviço que precisa de muita manutenção,  
**Evandro Chimatti de Camargo:** Sim.  
**Aurelio Saraiva:** ele é é muito mais de agregar informação lá dentro dele, sabe? Porque ele é uma aplicação pronta, né?  
   
 

### 00:28:40

   
**Aurelio Saraiva:** A gente só precisa atualizar ela de vez em quando.  
**Evandro Chimatti de Camargo:** Sim, justo. aqui um tempo atrás, antes de de falar de I Factory, a gente tava discutindo sobre eh a gente usar melhor o backstage, porque assim, em 2025, foi em setembro, a gente foi numa tal lá da WS em que o Greco mostrou lá uma integração com backstage e eles estavam usando na na WS e ele tinha lá uns três, quatro plugins que eles desenvolveram para fazer desde SAST até eh gerar inteligência em de aplicar dentro de tudo dentro do backstage. O backstage virou tipo a plataforma para tudo,  
**Aurelio Saraiva:** Sim, não criar repositório,  
**Evandro Chimatti de Camargo:** sabe?  
**Aurelio Saraiva:** dá para criar borle plate, um monte de coisa, cara.  
**Evandro Chimatti de Camargo:** Isso então.  
**Aurelio Saraiva:** Dá para subir aplicação via núcleo lá  
**Evandro Chimatti de Camargo:** E aí o a gente é então e aí a gente ficou atentado com a ideia  
**Aurelio Saraiva:** também.  
**Evandro Chimatti de Camargo:** falou pro pô cara, a gente queria ter isso, mas no estado que tá as coisas, o nosso backstage não tá pronto para trazer todas essas informações para integrar com isso, o plugin, enfim, tal.  
   
 

### 00:29:41

   
**Evandro Chimatti de Camargo:** E aí vem vindo um papo da gente dar um pouco mais de amor e carinho pro backstage para ele se tornar essa ferramenta com tudo, entendeu? Você não ter que procurar essa informação em lugar nenhum no seu  
**Aurelio Saraiva:** É, eu só 100% a favor,  
**Evandro Chimatti de Camargo:** backstage.  
**Aurelio Saraiva:** cara. E agora com Iá o time consegue dar manutenção, que antes um gargalo era o time entend de Typescript, tá?  
**Evandro Chimatti de Camargo:** Entendi.  
**Aurelio Saraiva:** E aí a agora com I o time de FD consegue dar manutenção no backstage com mais velocidade,  
**Evandro Chimatti de Camargo:** Uhum.  
**Aurelio Saraiva:** né?  
**Evandro Chimatti de Camargo:** Boa. Então tá, cara, eu acho que eu vou vou olhar para isso de fazer aquele plugin pro backstage de integrar o contexto na da  
**Aurelio Saraiva:** Uhum.  
**Evandro Chimatti de Camargo:** da aplicação direto no backstage. E você acha que faz sentido a gente imputar esses contextos de pelo backstage ou a gente continua trabalhando assim de cada um vai lá, abre uma PR repositório, atualiza, dá merge e aí o backstage consome isso e entrega no fronte  
**Aurelio Saraiva:** Eh,  
   
 

### 00:30:38

   
**Evandro Chimatti de Camargo:** dele,  
**Aurelio Saraiva:** não, as pessoas é no repositório é melhor, tá? Porque é uma estrutura de emo,  
**Evandro Chimatti de Camargo:** tá?  
**Aurelio Saraiva:** o pessoal vai lá e abre, perde e eles mesmo conseguem digitar, criar. Eu acho que é melhor assim,  
**Evandro Chimatti de Camargo:** Não,  
**Aurelio Saraiva:** senão a gente vai ter que criar uma área de edição dentro do backstage. Aí a gente começar a desenvolver telas lá dentro, dá mais trabalho.  
**Evandro Chimatti de Camargo:** justo.  
**Aurelio Saraiva:** O time já sabe digitar isso no  
**Evandro Chimatti de Camargo:** Perfeito. Eh,  
**Aurelio Saraiva:** hub.  
**Evandro Chimatti de Camargo:** outra pergunta. Aonde que eu consigo uma lista de squads de engenharia para eu não ficar tentando resolver um problema que eu não tenho?  
**Aurelio Saraiva:** Eh, não sei. Tá, tá com people, tá? Talvez é, cara, talvez o Rafa consiga te ajudar,  
**Evandro Chimatti de Camargo:** Tá  
**Aurelio Saraiva:** porque tem uma planilha de de pipo que eles rodam lá para pegar os quads e e tribes, né, para poder gerar os times no backstage.  
   
 

### 00:31:30

   
**Evandro Chimatti de Camargo:** tá. Até onde eu sei, essa integração tava quebrada faz um tempo. Não sei se é arrumar.  
**Aurelio Saraiva:** Ah, eu não, eu acho que a galera, não sei se a galera foi então criada manualmente. Então, tá criando manualmente no repositório.  
**Evandro Chimatti de Camargo:** Entendi. Tá bom. Beleza. Mais alguma coisa que eu queria  
**Aurelio Saraiva:** Beleza, cara. Outra coisa eh toda,  
**Evandro Chimatti de Camargo:** tratar?  
**Aurelio Saraiva:** uma dúvida, toda toda a documentação que a gente tá lendo ali assim, que tá sendo produzido pela IA, isso tá em português ou tá em inglês?  
**Evandro Chimatti de Camargo:** Se você não sei, mas eu tava em inglês. Tem que dar uma olhada.  
**Aurelio Saraiva:** Tá? Eu acho que esse é um ponto importante pra gente conseguir eh escalar, tá? Eh, cara,  
**Evandro Chimatti de Camargo:** M.  
**Aurelio Saraiva:** é muito ruim o inglês da da área de tecnologia inteira, tá?  
   
 

### 00:32:21

   
**Aurelio Saraiva:** Então, seiá produzir uma documentação de 500 linhas de de descrição ali, eh, as pessoas não vão ler, deve não ter eh ou ele vai pegar isso ali, ele vai pontuar no treleito, tá? Muitas vezes, ou ele vai fazer uma leitura multidinâmica em cima de de coisas pontuais. Então, esse é um ponto importante aí. eh na hora de a gente começar a produzir as documentações, histórias outras coisas assim, o mais próximo do facilidade do pessoal conseguir te virar, sabe? Senão o pessoal não vai não vai não vai ler, sabe? Vai a gente vai ter vai ter um problema nesse e mesmo que isso consuma um pouco mais de token  
**Evandro Chimatti de Camargo:** Tá.  
**Aurelio Saraiva:** eh no nos processos, tá? Aí também tem um outro ponto, tá? que eu tenho observado bastante, que é a capacidade do pessoal se expressar para pedir alguma história em português eh é melhor do que em inglês. Em inglês ela não consegue se expressar corretamente e o código que ela produz é pior do que se ela tivesse escrito em português consumindo às vezes 20% a mais de token. Tá?  
**Evandro Chimatti de Camargo:** Tá dúvida justo,  
   
 

### 00:33:29

   
**Aurelio Saraiva:** Só, só, só para, só para levar isso, as coisas  
**Evandro Chimatti de Camargo:** né? Então, documentação portuguesa,  
**Aurelio Saraiva:** corração.  
**Evandro Chimatti de Camargo:** mas a minha dúvida, dentro do código, falando de arquivo de código, a gente mantém inglês ou a gente vai querer brasileirar o  
**Aurelio Saraiva:** Não, não,  
**Evandro Chimatti de Camargo:** negócio?  
**Aurelio Saraiva:** não, não. Código, código é escrito em inglês,  
**Evandro Chimatti de Camargo:** Tá ok?  
**Aurelio Saraiva:** tá? Código é escrito em inglês. Isso, isso,  
**Evandro Chimatti de Camargo:** Comentarem lá.  
**Aurelio Saraiva:** isso, isso. Por padrão, a própria, a própria IAS só escreve inglês também. Mesmo que a gente esteja definindo que é português, ela só escreve em inglês, né?  
**Evandro Chimatti de Camargo:** É, dá para dar um, dá para ajustar, mas assim,  
**Aurelio Saraiva:** É,  
**Evandro Chimatti de Camargo:** eu acho que é uma dor que a gente não precisa ter.  
**Aurelio Saraiva:** mas se pedir não, não, não,  
**Evandro Chimatti de Camargo:** É,  
   
 

### 00:34:07

   
**Aurelio Saraiva:** mas código é inglês, tá? O código é 100%.  
**Evandro Chimatti de Camargo:** tá justo. Comentário online no  
**Aurelio Saraiva:** Cara, comentário poderia ser poderia ser português,  
**Evandro Chimatti de Camargo:** código.  
**Aurelio Saraiva:** não é um problema, mas poderia ser inglês também, porque geralmente são linhas, né? Porque o o maior problema são quando é muito é muito texto, sabe?  
**Evandro Chimatti de Camargo:** Tá documentação mesmo.  
**Aurelio Saraiva:** é  
**Evandro Chimatti de Camargo:** Tá aqui assim, em foundation eu vi que praticamente toda a documentação tá em inglês.  
**Aurelio Saraiva:** documentação.  
**Evandro Chimatti de Camargo:** tinha alguma outra coisa escrita em português e eu até sugeri de tirar porque assim, se o padrão era inglês, manter as duas era só mais trabalho à  
**Aurelio Saraiva:** É,  
**Evandro Chimatti de Camargo:** toa.  
**Aurelio Saraiva:** o ponto é que não é uma realidade em toda empresa, tá? Na empresa inteira, tá? Então, a gente vai ter eh existe bastante dificuldade,  
**Evandro Chimatti de Camargo:** Сто.  
**Aurelio Saraiva:** principalmente pessoas às vezes de eh que não tiveram oportunidade, cara, não simplesmente não não tem essa a gente não consegue nem cobrar porque acredita, não deixa cobrar.  
   
 

### 00:35:01

   
**Evandro Chimatti de Camargo:** Justo. Não, tudo bem, não tem problema. Eu não não vejo isso como um problema. É só a gente ter isso bem definido. Eu vou trocar uma ideia com o Alif, ver se a gente tava gerando em português, inglês, como é que ficou isso? E a gente vai ajustar isso no comando  
**Aurelio Saraiva:** Tá. É, eu acho que isso é só importante,  
**Evandro Chimatti de Camargo:** também.  
**Aurelio Saraiva:** só pra gente ver se eh tentar seguir um padrão, né? Se a gente pode seguir em inglês, tudo bem, né? Aí a gente só tem que criar mecanismo pro pessoal se virar ou a gente vai seguir em português, né? Eh, só para lembrar desses pontos.  
**Evandro Chimatti de Camargo:** Beleza,  
**Aurelio Saraiva:** Fechou.  
**Evandro Chimatti de Camargo:** fechou.  
**Aurelio Saraiva:** Fechou.  
**Evandro Chimatti de Camargo:** Valeu, então, meu querido. Boa noite, bom  
**Aurelio Saraiva:** Ah, ó, valeu. Ó, uma outra coisa,  
   
 

### 00:35:37

   
**Evandro Chimatti de Camargo:** descanso.  
**Aurelio Saraiva:** ô, vocês já liberaram já o Pro Max lá do do  
**Evandro Chimatti de Camargo:** Que que é o Pro Max?  
**Aurelio Saraiva:** Cloud?  
**Evandro Chimatti de Camargo:** A licença premium. Você fala? Não liderei,  
**Aurelio Saraiva:** É.  
**Evandro Chimatti de Camargo:** mas acho que eu tava olhando as métricas e você literalmente é o funcionário mais esforçado da Creditas de acordo com as métricas. Então eu vou ser obrigado a, independentemente se alguém me perguntar, falar: "Olha, não dá, cara, o cara quer trabalhar, deixa ele  
**Aurelio Saraiva:** deixa eu trabalhar aí.  
**Evandro Chimatti de Camargo:** trabalhar."  
**Aurelio Saraiva:** E eu tô usando o meu e o o meu pessoal e o da Creditas. E eu tô estourando os dois às vezes, né? O meu daquele dias agora tá semana passada tava de de férias,  
**Evandro Chimatti de Camargo:** Amém.  
**Aurelio Saraiva:** então tá mais de boa.  
**Evandro Chimatti de Camargo:** Entendi. E o seu pessoal tá no Pro ou tá no Max?  
**Aurelio Saraiva:** O meu tá no  
**Evandro Chimatti de Camargo:** Ah, tá.  
**Aurelio Saraiva:** pro  
**Evandro Chimatti de Camargo:** Então, então vai sobrar para você se eu colocar o prêmio, mas vamos lá.  
**Aurelio Saraiva:** cara, vou vou lá para vocês ver dar banho na criança aqui.  
**Evandro Chimatti de Camargo:** Valeu, abraço.  
**Aurelio Saraiva:** Falou. Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:36:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
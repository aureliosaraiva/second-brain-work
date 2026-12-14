# ð Observações  

 jun. 16, 2026

## Comitê Engineering Leadership

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA2MTZUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?usp=drive_web&tab=t.elpwl1k7jn1v) 

  
  

### Resumo

Reunião definiu arquitetura do portal operacional com foco no transbordo humano via framework de componentes reutilizáveis.  
  
**Arquitetura e Transbordo Humano**  
Decidiu-se que o portal será um agregador de transbordos humanos reutilizáveis. O foco deve ser criar um framework funcional em vez de definir personas.  
  
**Foco Trimestral e Escalonamento**  
O trimestre priorizará métricas, monitoramento e a expansão do desenvolvimento assistido por inteligência artificial para todos os squads. A meta foca na escala imediata de projetos como Seguros.  
  
**Iniciativas e Alocação Estratégica**  
O projeto de financiamento BNDS aguarda validação estratégica antes da alocação de recursos. Times possuem autonomia para criar novos módulos no portal respeitando a documentação estabelecida.

  
  

### Próximas etapas

  - \[Daniel\] Criar Inventário Funcional: Desenvolver um catálogo completo de todos os requisitos funcionais necessários para a operação dos sistemas integrados.
  - \[Thiago Goncalves\] Agendar Reunião Semanal: Estabelecer um encontro recorrente para realizar o acompanhamento do escalonamento do modelo de inteligência artificial nos times.
  - \[Thiago Goncalves\] Discutir Métricas Escalabilidade: Debater os indicadores de expansão da adoção de ferramentas com Daniel para alinhar os próximos passos do projeto.
  - \[Eduardo Maçan\] Atualizar Job Description: Incorporar a responsabilidade de garantir a coerência evolutiva dos sistemas no job description. Definir esse papel especificamente para especialistas de domínio e lideranças sêniores.
  - \[Thiago Goncalves\] Discutir Iniciativa IA: Agendar reunião com Mazuk para debater a prioridade da frente de inteligência artificial. Avaliar se a iniciativa deve ser alocada para o time de Produto ou para a área de Marketing.
  - \[Eduardo Maçan\] Compartilhar Thread Migração: Marcar Thiago Goncalves na conversa sobre a migração de seguros. Enviar o link da discussão diretamente no privado caso ele não esteja no canal.
  - \[Thiago Goncalves\] Verificar Prazo Migração: Analisar a data limite da migração de seguros informada na thread. Confirmar se a migração estava prevista no planejamento do PI.

  
  

### Detalhes

  - **Níveis de Integração no Portal de Operações**: Eduardo Maçan detalhou os níveis de integração existentes no portal, que variam desde proxies para antigos MDOs, visando resolver questões de permissão e logs, até o uso de links e Single Sign-On (SSO) para ferramentas de integração parcial. Foi discutida a utilização de componentes de interface, como o Twilio Flex, e a integração com ferramentas externas como o Zorro, com o objetivo de manter uma camada de interface leve sem embutir inteligência diretamente no portal.
  - **Decisões Assistidas**: Foi reportada a entrega da funcionalidade de decisões assistidas, voltada para tarefas que exigem avaliação humana quando o autoserviço ou as políticas internas não são suficientes, como em casos onde o OCR apresenta baixa confiança. O objetivo é integrar esse processo de transbordo operacional na arquitetura do portal ([00:04:05](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.v2x8lklgjmhn)).
  - **Framework de Funcionalidades do Portal**: Ricardo Forcano Garcia argumentou que o foco atual deve ser a criação de um framework de componentes funcionais em vez da definição de personas. Os componentes identificados como necessários incluem observabilidade, qualidade e performance dos agentes, auditoria, gestão de agentes para parametrização e transbordo para humanos ([00:05:47](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.76ymfc8bmgm)).
  - **Expectativas de Automação e Transbordo**: O grupo discutiu uma meta de futuro onde 95% a 99% das situações seriam resolvidas por agentes, com 5% ou menos exigindo supervisão humana e menos de 2% de interação humana direta. Ricardo Forcano Garcia expressou cautela, observando que benchmarks de mercado sugerem taxas de transbordo entre 10% e 12%, e alertou para possíveis exigências regulatórias futuras sobre a identificação da IA ([00:11:48](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.gcj0rhnhibcv)).
  - **Vocação do Portal de Operações**: Thiago Goncalves e Ricardo Forcano Garcia debateram se o portal de operações deve centralizar todas as ferramentas ou atuar como um agregador. Ficou decidido que o portal deve focar em gerenciar o transbordo humano de maneira reutilizável, independentemente da origem (backoffice ou via Twilio Flex), mantendo o portal como uma interface fina e não um repositório de inteligência ([00:14:20](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.727fyxnnpzt9)).
  - **Importância do Transbordo Humano**: Aurelio Saraiva ressaltou que, a longo prazo, o transbordo para humanos permanecerá necessário não apenas para o atendimento, mas para fornecer inputs de qualidade que alimentem o aprendizado da IA, sendo crucial para desenvolver novos recursos automatizados ([00:17:44](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.ft5lbvolqnf5)).
  - **Inventário de Funcionalidades**: Ricardo Forcano Garcia reforçou a necessidade de um catálogo completo de funcionalidades operacionais para sistemas agênticos, incluindo observabilidade, métricas de performance, auditoria, rastreabilidade, evolução de prompts e transbordos. Thiago Goncalves indicou que Daniel está responsável por consolidar essa lista de funcionalidades ([00:18:47](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.34oct2ln7gub)) ([00:24:18](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.yfmnwlzgkrx)).
  - **Foco do Quarter em Plataforma**: Thiago Goncalves destacou que o foco do quarter será em métricas, ferramentas de monitoramento e a funcionalidade de acompanhamento de conversa com o agente, que já provou ser útil na IA Factory e é uma candidata para integração ao portal de operações ([00:22:08](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.eqaj8gf1e7qv)).
  - **Autonomia na Criação de Módulos**: Aurelio Saraiva esclareceu que qualquer time pode criar novas páginas ou módulos dentro do portal de operações, desde que respeitem a modularização e documentação. O papel do time de plataforma é garantir a estabilidade do conjunto sem precisar executar todas as tarefas individualmente ([00:23:18](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.mn3f9nt5pukm)).
  - **Escalabilidade do Modelo de IA**: Thiago Goncalves propôs focar na expansão do modelo de desenvolvimento de software com IA para todos os squads. Ricardo Forcano Garcia e Aurelio Saraiva concordaram que, para junho e julho, o foco deve ser 100% no escalado, especialmente em áreas atrasadas como Seguros, priorizando essa expansão sobre melhorias marginais no starter kit ([00:28:01](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.5gz8dvaak0s6)).
  - **Gestão de Dependências e Modelo de Inércia**: A equipe discutiu o modelo de "inércia", onde os times têm autonomia para modificar sistemas de terceiros para remover dependências. Renato Zannon alertou que isso não exime o time mantenedor da responsabilidade pela coerência e qualidade do código. Decidiu-se manter o foco no escalado imediato e avaliar a oficialização desse modelo em agosto ou setembro ([00:34:56](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.5w38r0mktngo)).
  - **Programa de Financiamento BNDS**: Eduardo Maçan apresentou a oportunidade do BNDS para financiamento de motoristas de aplicativo, com orçamento de 30 bilhões. O processo envolve integração com o CPRO e BNDS para a formalização do crédito. Existe potencial para estender o modelo para o "MotoFin", e Eduardo Maçan está verificando a capacidade da equipe para atender essa demanda ([00:48:14](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.dxg42rwyi6w3)).
  - **Alocação de Capacidade e Prioridade**: Eduardo Maçan estimou a necessidade de dois desenvolvedores dedicados para o projeto BNDS. Thiago Goncalves sugeriu validar com Mazuk se esta iniciativa é uma prioridade estratégica de Marketing ou ProdTech antes de proceder com a alocação de recursos ([00:54:33](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.4ctaawbf9v27)).
  - **Migração de Comunicação em Seguros**: Eduardo Maçan mencionou uma preocupação da equipe de Seguros sobre uma migração da comunicação para o Iris. Como não havia clareza sobre o planejamento dessa migração, Eduardo Maçan comprometeu-se a compartilhar os comunicados relevantes com Thiago Goncalves em um canal privado ([00:57:12](https://docs.google.com/document/d/10Z5jjwLyTmqsepIY2rOGRVYDCgEGsFclrAETwDBYH3k/edit?ouid=108913238464406425154#heading=h.f5rinayj638f)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=m9UomRXuFcrVHuuKhLpNDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 16, 2026

## Comitê Engineering Leadership - Transcrição

### 00:00:00

  

**Eduardo Maçan:** Mov Brasil. Então, deixa eu compartilhar aqui.

**Thiago Goncalves:** Ah, esse é um bom ponto. Ainda tomei

**Eduardo Maçan:** É, eu eu também eu fiz meu onboard nesse projeto ontem à tarde, então eu eu também tô com eh bastante coisa

**Thiago Goncalves:** um

**Eduardo Maçan:** para consolidar aqui na minha, mas vamos começar aqui por esse aqui que eu vou eu vou rápido, né, porque o até o próprio eh Thiago e o Zon participaram dessas discussões aqui. Então então já viram, vou resumindo só para você. Eh, os primeiros slides foram produzidos para pra gente começar a discussão.

**Ricardo Forcano Garcia:** й

**Eduardo Maçan:** Eh, cadê aqui a pera aí, a Já tá apresentando, mas não tá indo no Ah, pronto. Então, assim, a a ideia foi mostrar aqui mais em detalhes os diferentes níveis de integração que a gente tem no portal de operações. Mas eh resumindo isso daqui, a gente hoje a gente tem o os antigos MDOs. Pera aí, é que não tá aparecendo aqui o meu o ponteiro para para anotar porque Bom, enfim, no número é o número três aqui,

**Ricardo Forcano Garcia:** Vemos vemos podemos

**Thiago Goncalves:** ver.

**Eduardo Maçan:** né?

  
  

### 00:01:22

  

**Eduardo Maçan:** o antigo MDO, a gente tem uma um proxy dentro do portal de operações que faz

**Ricardo Forcano Garcia:** Sì.

**Eduardo Maçan:** o os MDOs ganharem alguns benefícios, como a o permissionamento, como logs, que eles não foram construídos para ter.

**Ricardo Forcano Garcia:** Угуm.

**Eduardo Maçan:** Então é um tipo de integração muito específico para resolver esse problema dos MDOs e que tinham problemas de segurança que já foram explorados no passado. A gente tem eh aqui no uma no topo à direita, né, para ferramentas que não são integráveis de maneira nenhuma. a gente consegue incluí-los como link ou SSO na nossa navegação, então ela fica parcialmente integrada, pelo menos através da da navegação ali. Então a pessoa tem um ponto único de entrada e vê todas as aplicações que ela tem acesso. Esse é um nível mais básico de integração. A gente tem esses eh dentro do portal, a gente tem os nossos componentes de interface. E aí a gente tem uma possibilidade também de usar componentes de interface que são fornecidos por outros provedores. O Tilho Flex, por exemplo, a gente não fez isso ainda, mas é uma possibilidade que existe. O Tilho Flex permite que você destaque componentes dele e possa embutir em outros sites.

  
  

### 00:02:42

  

**Eduardo Maçan:** Então a gente pode também criar um canvas dentro do portal de operações usando todo o nosso controle de acesso, etc. e integrar de uma maneira mais eh nativa dentro do portal, usando os componentes, por exemplo, da Twil. E a gente tem, né, a usando esses componentes de interface, eh, a possibilidade de construir nossos próprios, eh, painéis de controle aqui. E, e a gente tem alguns que, eh, uma outra eh especialização que é quando a gente não usa integralmente o desenvolvimento interno, mas a gente usa ferramentas externas e desenvolve a interface. Foi o caso que a gente fez com a caracterização em alto fim.

**Ricardo Forcano Garcia:** Угу.

**Eduardo Maçan:** A gente usa as APIs da Zorro. Toda a configuração de filas, gestão de filas acontece na Zorro. A gente só fez a interface para as pessoas pegarem suas tarefas e resolverem. Então, basicamente, a gente tem assim, a ideia é ter uma camada muito fina de interface, sem ser sem ter inteligência dentro do mesmo projeto.

**Ricardo Forcano Garcia:** Угуm.

**Eduardo Maçan:** A inteligência estaria nas APIs ou nos ferramentas externas que se integram ao portal.

**Thiago Goncalves:** Ja.

**Eduardo Maçan:** É isso que a gente tem hoje já com alguns níveis de integração acontecendo.

  
  

### 00:04:05

  

**Eduardo Maçan:** E a gente acabou de entregar, né, a gente tá refinando aqui os últimos detalhes das decisões assistidas. A as decisões assistidas são as tarefas que precisam ser realizadas por humanos porque o nosso autoserviço não foi suficiente ou nossas políticas, né, não foram suficientes para decidir. Eventualmente um documento que tá eh que o OCR não conseguiu realizar e a gente não tem um nível de confiança muito grande, a gente ainda precisa transbordar para um para um humano,

**Ricardo Forcano Garcia:** Угуm.

**Eduardo Maçan:** avaliar. E isso é parte do nosso roadmap para trazer a formalização, eh, a parte da formalização que ainda não dá para resolver com alto serviço para dentro da nova arquitetura. Então isso aqui é onde a gente tá trabalhando e a gente vê aqui uma oportunidade de de de repente já ter uma interface quase pronta ou pelo menos na direção necessária pra gente ter transbordos de agentes para seres humanos também coisas que uma um humano precise avaliar antes de seguir adiante enfim. Então a gente já tem ali alguma alguma possibilidade de conversa a respeito das decisões insistidas. Então, resumo o que a gente tem hoje, essa agregação de ferramentas, componentes de

**Ricardo Forcano Garcia:** Sì, porqueoo que o traballo que o team

**Eduardo Maçan:** interface.

**Ricardo Forcano Garcia:** de factory de backofice está facendo para autofimas semanas vamos a ter esos agentes especialistas e orquestradores vamos a comenzar a tera necesidade no como os transbordo parte operacional tambén

  
  

### 00:05:47

  

**Eduardo Maçan:** Sim. E aqui a gente não tá eh a gente não tá propondo que a gente fale de construir inteligência dentro do portal. A inteligência tem que ficar com os agentes, tem que ficar com um sistema intermediário, que depois a gente pode, a gente vai falar um pouquinho aqui, mas a interface a gente vê que a gente teria um ganho ali de centralizar interfaces eh evoluindo o que a gente o que a gente já tem. Aqui mais um resumo para para que a gente usou ali para semear a discussão dos diferentes agentes, protocolos e e canais que a gente tem ou tá experimentando, né? Eh, e aí uma gente começou a se aprofundar um pouquinho na discussão de personas. A gente percebeu que pra gente poder ter, né, essa uma definição de do que é o portal, a gente precisa ter que tipo de uso, que tipo de ação vai acontecer, que papéis ele deveria servir e que funcionalidades esses papéis utilizariam, né? Então aqui foi uma um brainstorming com o Claudes,

**Ricardo Forcano Garcia:** Так.

**Eduardo Maçan:** né, que disse que a gente teria muito provavelmente um tipo de supervisor do de operações que olharia paraesses pro pros agentes ali ao vivo e alertas desses agentes. um um gestor de agentes que seria alguém olhando mais paraa parametrização desses agentes em tempo real, alguma algum ajuste de parâmetros que são expostos pelos agentes que essa interface poderia eh operacionalizar.

  
  

### 00:07:22

  

**Eduardo Maçan:** a gente tem uma frente eh de auditoria e de compliance que deve ser necessária pra gente fazer eventualmente não só um acompanhamento proativo, mas também pra gente olhar para trás do que aconteceu em algum caso que eh enfim que que envolve o jurídico, alguma coisa assim. E a própria liderança executiva, né? Eh, tá olhando muito mais para eh pros grandes números, pros indicadores. Eh, então assim, esses aqui seriam os primeiros pontos,

**Ricardo Forcano Garcia:** Sì,

**Eduardo Maçan:** né?

**Ricardo Forcano Garcia:** unico Se torna a esa. Ehm, porque hai eh ontem eu t una conversa con María Moreira, Tiago esteve participando eh un pouco na mesma liña, non? porque eles están avanzando na parte de backofice,

**Eduardo Maçan:** Ага.

**Ricardo Forcano Garcia:** então están facendo como certo MBP de portal de operações para o que eles precisan que está bom porque logo pode mudar ou podemos converger con o portal de operações máis integral que vos están desenvolvendo, non?

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** Mas o o meu punto foi com ela

**Eduardo Maçan:** Aí o detalhe Maria também participou dessa desse dessa

**Ricardo Forcano Garcia:** que Sì,

**Eduardo Maçan:** discussão,

**Ricardo Forcano Garcia:** sim, perfeito.

**Eduardo Maçan:** tá?

  
  

### 00:08:39

  

**Ricardo Forcano Garcia:** Ela comentou também. Sim, o meu punto com ela foi que o que son os papéis das pessoas eh aí no sabemos e a gente no va saber durante un tempo, non? Porque é algo que vamos a ir descubrindo ao longo dos meses, conforme a opera com verdadeiramente a mudar aos sistemas etcétera, non? Eh, mas o que que sabemos son os componentes funcionais que precisamos ter eh dentro do portal que poden eh conformar diferentes perfils, diferentes personas, etcera. os componentes de observabilidade,

**Eduardo Maçan:** M.

**Ricardo Forcano Garcia:** não ter observabilidade o que está acontecendo conosentes de calidade, não de supervisar o performance dos agentes e auditoría, non? E ter traabilidade quando algo aconteceu para poder ver toda a cadena de eventos eh durante o tempo de evolução ou o que se lama aquí eh gestor de aentes, não? De como os son estáticos, van a evoluir na sua configuração ou parametrização pronto, etcétera. E os trasbordos, não dosentes aos humanos. Então, eh, eu ainda não conectaria isso com personas ou con papeis de personas, mas precisamos ter esse framework de quais são os componentes funcionais que vamos a precisar ter, não? e e desde esos componentes funcionais eh onde temos que conectar os sistemas de backend, as IPI, as ferramentas externas que van a prover esa funcionalidade e luego interface podemos agregar de diferentes formas para atender diferentes personas frente, no má importanteora ter a visibilid completa de componentes,

  
  

### 00:10:37

  

**Eduardo Maçan:** Não, perfeito. o nosso modelo de de permissionamento já permitiria depois a gente atribuir a determinados papéis o acesso de leitura ou escrita a determinadas funcionalidades. Então a gente já estaria preparado, tendo as funcionalidades, ao definir as personas, evoluir as personas, ajustar isso. E aí

**Ricardo Forcano Garcia:** Sì, mas de novo,

**Eduardo Maçan:** assim

**Ricardo Forcano Garcia:** anterior o que eu falava o o a funcionalidade de observabilidade e cualidade poder ser o supervisor operacional, non está un poco nese mundo.

**Eduardo Maçan:** sim,

**Ricardo Forcano Garcia:** Logo temos estos deentes,

**Eduardo Maçan:** sim.

**Ricardo Forcano Garcia:** auditoría e por exemplo os trasbordos aos humanos eh son parte deo debería ser bloco aquí esta slide,

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** no?

**Eduardo Maçan:** Eh, esses aqui foram basicamente resumos da das discussões gerados pelo pelo Claudes, né? Então, assim, a gente eh evoluindo isso, a gente inclui aqui também na aí também outra outro ponto que foi trazido inclusive pela Maria e pelo pelo Thiago aqui nesse slide. A, você quer falar alguma coisa, Thiago?

**Thiago Goncalves:** quer concluir esse daí. Eu falo ou falou

**Eduardo Maçan:** Vou tentar passar rápido aqui que tá acabando já.

  
  

### 00:11:48

  

**Thiago Goncalves:** já?

**Eduardo Maçan:** E aí assim, a nossa expectativa,

**Ricardo Forcano Garcia:** Sì.

**Eduardo Maçan:** né, no futuro agêntico é que 95 ou 99% sejam das situações sejam resolvidas pelos agentes. Essa faixa de 5% tem alguma supervisão humana sem contato direto, apenas supervisão ou aprovação. E aí algo abaixo de 2% teria alguma interação humana direta com o cliente no futuro, que aí seria os transgbordos, né? E

**Ricardo Forcano Garcia:** esos esos dados que entendo que un poco que Sandoná está comentando, no Tiago para o gesto de collections,

**Eduardo Maçan:** isso visão.

**Ricardo Forcano Garcia:** etcétera. Eh, eu estou seguro, eh, o benchmark que teño no de un 5% menos 5%. O ben queo na miña cabeça que os sistemas conversacionais aínda transbordo que está má de 10%, 12% por aí, não? tal está está bom ter essa aspiração, mas eu teria cuidado con expectativa ou a capacidade de verdade ter un

**Eduardo Maçan:** Так.

**Ricardo Forcano Garcia:** trasboro entre un 1 e un 5% ao longo deste ano eu estou seguro de si vamos aar

**Eduardo Maçan:** E eu acho que aqui a gente tava muito mais naquela visão de no futuro 12 anos plus a gente chegaria a alguma coisa nessa.

  
  

### 00:13:12

  

**Thiago Goncalves:** Ah, não, eu eu concordo com eu concordo com isso,

**Eduardo Maçan:** Cor

**Thiago Goncalves:** tá? Eu acho que aqui também é mais uma visão de um futuro de onde a gente imagina que pode chegar, né? Assumindo aqui que com certeza a gente vai ter uma parte dos atendimentos que vão ter uma necessidade de uma intervenção humana pela própria natureza, né? Então é como a gente reduz o máximo essa intervenção, mas é como ela chega. É só só um ponto assim aqui é

**Ricardo Forcano Garcia:** inclusive inclusive desculpen porque hay un punto que probamente estamos considerando que es que a medio prazo posible que a regulação nos obligue a marcar que está falando com IA. Então de facto vamos a ter um porcentagem de clientes que no primeiro segundo van a pedir quero falar con humano. porcent 1% un 5% un 10% ou un 20% mas fator também vamos a

**Thiago Goncalves:** Perfetto. Eu eu concordo 100% aqui,

**Eduardo Maçan:** M.

**Thiago Goncalves:** mas acho que eu só ia posso posso complementar que

**Aurelio Saraiva:** Eh, termin

**Thiago Goncalves:** tava eh acho que é só um ponto de atenção aqui assim que a acho que não só daqui,

  
  

### 00:14:20

  

**Aurelio Saraiva:** V

**Thiago Goncalves:** mas em várias reuniões eu tô vendo uma certa, não exatamente uma pressão, mas um um uma certa discussão, acho que às vezes até do negócio ali de tipo qual que vai ser esse futuro do portal da operação. eh e afins, olhando pro universo agêntico. E eu acho que tem um ponto para mim assim que me preocupa um pouco, é que na verdade eu não sei se o portal de operação vai ser o portal de operação. É, que que eu tô querendo dizer com isso é que eu acho que mais importante de olhar em como tentar adequar o portal de operação para esse futuro, a gente é a gente descobrir o que que a gente precisa para esse futuro, que aí eu acho que é um pouco, acho que a Maria trouxe isso bem ontem ali com um pouco mais de detalhe, eh, pra gente tomar uma decisão certa se isso é portal de operação ou qual é a parte que compete ao portal de operação e quais são as partes que talvez vão ser ferramentas novas porque vão ter uma funcionalidade diferente. Aí o o portal de operação com um agregador,

**Ricardo Forcano Garcia:** Sim,

**Thiago Goncalves:** talvez, acho que

**Ricardo Forcano Garcia:** só un comentario sobre iso porque desculpe e Aurelio, por fechar iso, eu concordo.

  
  

### 00:15:28

  

**Thiago Goncalves:** Eh

**Ricardo Forcano Garcia:** O único é temos uma parte que é comum que é o trasbordo humano, não? O portal de operações actual básicamente 100% transbordo humano. O portal de operações o o que quea que ser no futuro una parte vai ser transbordo humano, non? Então eu acho que o punto aí é eh vamos a facer iso unha vez, não dúas veces, non? Eh, o que o que queira que teñemos que facer para o portal de operações actual que

**Eduardo Maçan:** M.

**Thiago Goncalves:** Con

**Ricardo Forcano Garcia:** sirva para gerenciar esse transbordo humano que podamos reutilizar nesse futuro portal de operações ou ou como queramos lamar ou inclusive interfaz diferente como você falou, eu concordo, mas que podamos reutilizar iso, non? que no teamos que desenvolver en paralelo

**Thiago Goncalves:** aí,

**Eduardo Maçan:** M.

**Thiago Goncalves:** dito isso aqui, rapidinho, Or,

**Ricardo Forcano Garcia:** Ja.

**Thiago Goncalves:** perdão, já abro para você. Eu acho que tem dois pontos que tem um ponto que para mim é muito claro. Um é os transbordos do backoffice da Maria, da factory da Maria.

**Eduardo Maçan:** Ja.

  
  

### 00:16:36

  

**Thiago Goncalves:** Esse é o entend que a gente resolve ele 100% em portal de operações. A gente deveria resolver ele 100% em portal de operações. Eh, e aí tem o outro que para mim passa a ter uma decisão aqui, que é quando a gente tá falando de tuilho, que quando a gente tá falando de tuilho, o transbordo do atendimento ele é via tuilho flex. Eh, eu acho que isso não muda, vai ser via tu flex, mas aqui do portal de operação, talvez o que a gente possa entender é faz sentido agregar o a tuilho, a interface da tuilha ao portal de operação para ter uma interface única pro atendente Creditas e afins, né, pro consultor Creditas. Eu não sei se é o momento ou não de se fazer isso nessa por hora,

**Ricardo Forcano Garcia:** Ja, ja, ja.

**Thiago Goncalves:** mas eh olhando para uma visão única do consultor,

**Eduardo Maçan:** É,

**Thiago Goncalves:** uma experiência mais única do consultor, talvez possa ser uma possibilidade.

**Eduardo Maçan:** é. E aí é mais uma vez atravessando Aurélio, a vocação do portal de operações é ser uma casca fina de interface. Então, a gente não tem a pretensão de implementar inteligência de agentes aqui dentro.

  
  

### 00:17:44

  

**Eduardo Maçan:** A gente seria só interface para ler e escrever parâmetros, digamos assim. Agora eu prometo que eu deixe você

**Thiago Goncalves:** Sim.

**Eduardo Maçan:** falar.

**Aurelio Saraiva:** Eh, já nem lembro mais do que eu ia falar, tá gente? Mas não,

**Ricardo Forcano Garcia:** passar tarde Aurella tarde.

**Aurelio Saraiva:** tranquilo, desculpa, mas eh trazer um ponto sobre a parte do transbordo ali para humano, né, que a gente falou de 10%, 15%, né? Eh, o transbordo humano, né? Eh, em quase todos os casos, durante muito tempo, a gente ainda vai ter, sabe? a gente precisa do a corácia humana para gerar input, para alimentar a IA e como que ela trabalha também, tá? Então, em algum momento, a gente vai inventar um novo processo, né, que precisa ser refinado, né, e a melhor forma de refinar muitas vezes talvez seja dependendo do tipo de tarefa, seja com humanos, a gente tem que tirar uma base de aprendizado para depois ir pro processo agênico, né? Então assim, a gente sempre até vai ter que ter o processo de transbordo humano em alguns graus em alguns locais com um grau maior, outro menor, né?

  
  

### 00:18:47

  

**Aurelio Saraiva:** Mas e a gente precisa gerar esse aprendizado para vários processos que a gente tem interno. Então, construir uma base sólida aqui, né, é extremamente importante pra gente eh desenvolver novos recursos automatizados, né?

**Ricardo Forcano Garcia:** Sì, esatto. Esatto. Por iso eu ao resumo eu acho que o máis importante agora es ter um catálogo completo de todas as funcionalidades que precisamos ter para traballar con sistemas idénticos que de recapitulando. Primera observabilidad precisamos ter una funcionalid de observabilidade de todo que está aconteendo con los en cada momento en torno métricas que a gente quera o segundo calid de performance no respecto a as métricas críticas de performance de taxas de conversal de pagamento de collections etcétera. Terén a capacidade dear essas métricas de de performance de calidade. Eh tero auditoría. ter capacidade, ter traabilidade de todo o que aconteceu quando temos um evento. Eh, quarto, eh, o próprio sistema de evolução doente, não? quando una gente eh de repente o performance e precisamos evoluir e a parametriza eh mudar un poco pronte arquitectura dentro de universo si outra cosa mudar completamente arquitectura sería outra cosa no más capacidade dear un pouco os parámetros doente na sua evolución e quinto o trasbordo de tarefas aos humanos noando aente llega límite capacidade de fechar una tarefa e que transportar un ser humano.

  
  

### 00:20:32

  

**Ricardo Forcano Garcia:** Eh, sexto, non sei se temos temas de segurança para garantir o cumprimento dos guardarraís, etc. Entón o meu punto é,

**Thiago Goncalves:** M.

**Ricardo Forcano Garcia:** creo que o máis importante agora é facer ese catálogo completo de todas as funcionalidades que aente va precisar ter para operar os sistemas idénticos a escala e para todas as funcionalidades, como falou podemos ir creando componentes de interfaz, no componentes para visualizar eso aos humanos que luego esos componentes podemos integrar de diferentes formas que un extremo pue ser una interfaz única para todo mundo. No extremo podemos tener diferentes interfaces para o consultor de backofice, o consultor de trasbordo de la parte conversacional como falou e outro tipo de pessoas facendo papeis de monitoramento, non? Má se cobremos ben toda a funcionalidade e facemos componentes de interfaz que logo podemos integrar de diferentes formas, eu acho que estaremos en camino, non?

**Thiago Goncalves:** É, eu eu concordo aqui.

**Eduardo Maçan:** Sim.

**Thiago Goncalves:** Aí até para trazer visibilidade do plano aqui de Platform. Qual que vai ser o foco desse desse quarter? a gente teve muito aprendizado em relação às métricas nesse nesse começo aqui com as Iaffects, o que que funciona na prática, o que que é muito teoria e a gente não tá conseguindo aplicar quando a gente tá monitorando eh e afim quais ferramentas estão funcionando, quais ferramentas não estão funcionando, o que que a gente precisa trazer de melhoria.

  
  

### 00:22:08

  

**Thiago Goncalves:** a gente vai ter um foco bem, a gente vai ter um quarter bem focado nisso. É, tem duas coisas que a gente sabe que aí a factory ou quem tá operando vai precisar muito. Uma é desses indicadores e essas essas ferramentas. a gente consolidando isso, dá para, na minha visão, a gente começar a agregar isso dentro do portal de operações. E tem uma outra feature que é muito essencial, que nem a SIR eh é tão boa. E a funcionalidade que a gente desenvolveu aqui dentro da IA Factory, a gente gosta mais do que a da SIRA, por exemplo, que é o acompanhamento da conversa com a gente. É, esse acompanhamento da conversa com com a gente que vai acontecendo, a gente vai conseguindo acompanhar ela, não é algo que eu vejo sendo, talvez não tem uma necessidade do time de A e Platforma tocar nesse tema. Se a gente conseguisse, talvez aí, Marcelo, pode ser uma oportunidade interessante, essa funcionalidade que a gente já testou, que a gente criou um MVP, que tá funcionando e que a gente gosta e tá sendo muito útil no dia a dia dos times, talvez essa é uma funcionalidade pronta já pra gente trazer, integrar para dentro do portal de operações.

  
  

### 00:23:18

  

**Thiago Goncalves:** Eh, esse é um um caso assim para mim a gente já testou, a gente já sabe que é relevante, os times gostam da forma que tá sendo feita, pode ser uma funcionalidade boa. E aí a gente tá usando, por exemplo, eh, Google Script para pra parte de interface, sabe? Então,

**Eduardo Maçan:** É,

**Thiago Goncalves:** dá para fazer algo bem melhor aí no com vocês.

**Eduardo Maçan:** é, eu acho que é o caminho.

**Thiago Goncalves:** Fala aí, Or.

**Eduardo Maçan:** M.

**Aurelio Saraiva:** Ô, não, eu só eu só ia comentar que assim, eh, uma algo que a gente tem que difundir internamente é que assim, eh, qualquer time pode ir ali criar uma nova página, um módulo dentro do portal de opressão, tá? Então eu acho que esse que que a gente desse direito oramento, cara, se tá sendo útil lá e tá legal, o time tem que ir lá e criar um módulo dentro do portal de operação, sabe? Eh,

**Thiago Goncalves:** Legal.

**Aurelio Saraiva:** e assim, tá modularizado, tá tendo documentação. Eu acho que esse é um ponto interessante, porque senão a gente não escala, né? Então, se todo mundo tem que fazer eh um pedacinho e criar um módulo lá dentro, né?

  
  

### 00:24:18

  

**Aurelio Saraiva:** Então, a gente tem um time para para dar para garantir que o todo funciona, né? Mas não para pra gente executar,

**Ricardo Forcano Garcia:** Si,

**Aurelio Saraiva:** né? Só queria só alinhar esse ponto aqui, tá?

**Thiago Goncalves:** Não,

**Eduardo Maçan:** Eh

**Aurelio Saraiva:** Depois a

**Thiago Goncalves:** mas

**Ricardo Forcano Garcia:** si no concordo como criterio de deseño concordo.

**Thiago Goncalves:** legal.

**Ricardo Forcano Garcia:** Má de novo eu perdón por insistir eh que que ese punto de tratar de abarcar agora agora toda funcionar por exemplo por un exemplo una funcionalidade que vamos a es alertamento, noentes dependendo tipo deente, de tipo de métricas performance, etcétera, vamos a precisar criar alertas para que esa persoa que está facendo ese papel de torre de controle poda ter poda visualizar una alerta concreta quando unente o performente por debo de certo no una funcionalidade básica que vamos a precisar desenvolver que agora no entoo un po de vista máriente iso como facemos ese catálogo inventario de toda a funcionalidade que vamos a precisar ter como facemos por componentes e logo como visualizamos componentes de interfaz

**Thiago Goncalves:** É, ô, ô, Ricardo, só trazendo um ponto aqui. Eu coloquei isso como uma missão do Daniel, tá?

  
  

### 00:25:35

  

**Thiago Goncalves:** Eh, como ele tá em todas as factories make cross, ele inclusive tá terminando de, ele escreveu um monográfico e vai me passar com o foco dessas funcionalidades para criar essas operações aí.

**Ricardo Forcano Garcia:** compando una primera versí un

**Thiago Goncalves:** É, aí eu acho que dá para compartilhar aqui, mas eu também vou envolver uma ali na nas discussões, porque acho que avançou legal com a parte que a Maria fez

**Eduardo Maçan:** É, por favor.

**Thiago Goncalves:** agora.

**Eduardo Maçan:** Eh, inclusive achei bem interessante o que vocês estavam comentando. Não, não sabia desse dessa apresentação. Porém, a o Mazuk pediu pra Maria fazer uma conversa comigo, ela já marcou, então acho que eu vou ficar na mesma página logo logo.

**Thiago Goncalves:** Boa.

**Eduardo Maçan:** E aqui, né, outro resumo dessas discussões, a gente tem trabalho acontecendo no portal de operações, nessa casca fina de interface.

**Thiago Goncalves:** No.

**Eduardo Maçan:** A gente tem muito trabalho acontecendo nos agentes e basicamente o que isso aqui sintetiza é a gente sabe que tem uma parte de observabilidade que fica entre o portal e os agentes que a gente precisa desenvolver e padronizar para poder construir as interfaces. E a gente tem essa parte de integração e parametrização dos agentes que também precisa ser construída.

  
  

### 00:26:52

  

**Eduardo Maçan:** na discussão, o grupo eh eh avaliou que a gente tá muito mais eh apto a a ter uma discussão concreta em cima da observabilidade nesse momento do que na gestão dos agentes, na parametrização. Minha sugestão era que a gente começasse a puxar o fio por aqui.

**Thiago Goncalves:** Ah, o meu assunto eu vou mudar, tava até digitando falando. O meu é diferente aqui, tá?

**Ricardo Forcano Garcia:** Sì, no podemos pensar con iso.

**Thiago Goncalves:** Pode.

**Eduardo Maçan:** Acho que é aqui. Já

**Ricardo Forcano Garcia:** avan e iremos comentando nas próximas semanas.

**Eduardo Maçan:** acabamos.

**Ricardo Forcano Garcia:** Perfecto.

**Thiago Goncalves:** Combinado? Aí, só para eh bom, acho que tem uma alinhada aí nesse ponto. O o assunto que eu ia trazer aqui é bem diferente.

**Ricardo Forcano Garcia:** Obrigado,

**Thiago Goncalves:** Eu queria só trazer uma discussão de um assunto que semana passada o time da Sierra teve na Creditas, né? Eh, eu tive uma discussão querendo explorar um pouco mais sobre boas práticas de desenvolvimento de software, né, numa empresa que nasceu como AI First. Eh, e a fins de pegar alguns insightes do que a gente tá fazendo legal e do que talvez a gente não tá fazendo ainda eh tão bem.

  
  

### 00:28:01

  

**Thiago Goncalves:** Acho que foi bem bem rico ali. Deu para para pegar bastante informação. Muita coisa que a gente tá fazendo agora, eles passaram por problemas muito parecidos, o starter kit, afins. E tem duas coisas que eu tô refletindo bastante desde então. Uma, eu tenho uma discussão hoje com o Daniel pra gente trazer uma proposta para vocês aí na próxima semana pra gente entender. É, eles quando eles começaram, eles começaram com um problema um pouco parecido, assim, eles pegaram um time mais específico e tentaram usar IA ao máximo, muito parecido com a nossa estratégia aqui com CC. E aí um ponto que eles trouxeram foi que eles pivotaram isso muito rápido. Eh, e aí esse time, na verdade, virou um time de aceleração de IA, então com um foco exclusivo nisso. É, e acho que eu pedi umas métricas pro pro Dani, que eu vou discutir com ele mais tarde, porque uma das coisas que eu tava pensando é se seria já o momento, talvez da gente pivotar um pouco da estratégia do da IA Factor de Soft Soft software Development, eh, para ter um foco de evolução rápida e e abrangência de uso em cima do starter kit, por exemplo, que a gente desenvolveu, eh, e afins, que é o que eles fizeram lá na na Sierra.

  
  

### 00:29:16

  

**Thiago Goncalves:** Então, na eles criaram um time que é focado nisso. São três, quatro pessoas muito boas nesse tópico e eles ficam completamente focados em eh acelerar o uso de software de A dentro do time de engenharia. tem um

**Ricardo Forcano Garcia:** De facto,

**Thiago Goncalves:** evoluindo,

**Ricardo Forcano Garcia:** eu eu entendía que era o que de facto estábamos facendo, non? Eh, o deberíamos facer, vamos, eh, al menos no nos meses de junio e julio,

**Thiago Goncalves:** né?

**Ricardo Forcano Garcia:** eh, para m o foco é ese, non?

**Eduardo Maçan:** Так.

**Ricardo Forcano Garcia:** Eh, eu eu acho que o o modelo já temos o starter kit ya temos e podemos evoluir un pouco ou facer diferentes versões para diferentes tipos de teams eh de backend, de data engineering, etcétera, mas tudo iso para m un pouco secundário. Agora mesmo o foco debería ser eh acompañar o escalado a todos os squads

**Eduardo Maçan:** Так.

**Ricardo Forcano Garcia:** para dar ese salto de que no m de todos os squads estén traballando dessa forma facendo todas as perras e con intervención humana etcera etcera no e totalmente agora mesmo iso. Logo depois de xuar que facemos con ese squad, non? Cual pode ser o propósito pela frente e bu temos que pensar.

  
  

### 00:30:34

  

**Thiago Goncalves:** É, o foco ainda tá bem dividido, tá, Ricardo? Tipo assim,

**Ricardo Forcano Garcia:** Sì.

**Thiago Goncalves:** eles tão com aqui, tem tá mais a liderança acompanhando isso. Acho que o Dani tá acompanhando de perto essa expansão ali, o Evandro também um pouco, mas tá bem dividido. Tipo, o Alf ainda fica bastante focado nas frentes de de sítio se, então o o Sony também. Então eles ainda tão com a missão de conseguir alavancar eh muito sítio C.

**Ricardo Forcano Garcia:** Bueno, a ver, de facto eles son tambén. Então e o meu punto é o sea, eles está en tres frentes.

**Thiago Goncalves:** Eh,

**Ricardo Forcano Garcia:** Uno, o proyecto é mesmo dois estar na punta de lança, essa palabra correcta portugues na punta de lança do modelo con i para facer desenvolvimento de software e tres acompañar a escalado, o escalado a todos os teames, non? O meu punto es o primeiro eles ten que continuar porque de facto eles são o o time de Situs. entre o segundo e o terceiro. O meu punto é que o foco debería ser o terceiro agora mesmo este mês, no mês de xullo, foco es escalado e eu não dedicaria tempo a a a melloría marginal do starter kit do iterasa enésima do starter,

  
  

### 00:31:46

  

**Thiago Goncalves:** M.

**Ricardo Forcano Garcia:** não sei, ese tipo de cousas que seguro que aínda temos oportunidades de mellorar, evoluir máis. Mismo e secundario

**Thiago Goncalves:** Alinhad

**Eduardo Maçan:** Ah,

**Aurelio Saraiva:** Eh

**Ricardo Forcano Garcia:** M.

**Eduardo Maçan:** eu eu concordo que o sítio si é o lugar onde a gente tá fazendo uma primeira implementação, mas essas as pessoas, tanto o Evandro quanto o ALF, eles não são oficialmente de sítio si eles estão olhando para esse lugar com um pouco de atenção para aplicar as melhores práticas e aí espalhar nos demais.

**Aurelio Saraiva:** Ora

**Eduardo Maçan:** Então, me parece que a gente, como o Ricardo disse, a gente já tá fazendo alguma coisa bem na linha da Cra de ter umas pessoas dedicadas para isso.

**Aurelio Saraiva:** tá? Eh, queria comentar que assim, eh, a gente tem o time ali, né? Eh, mas eu eu me preocupo com esse ponto que o Ricardo colocou que é o último aí, tá? É assim, é garantir expansão, tá? Eh, e eu acho que a gente precisa que o o e que eles ali, né, nessa frente atuem muito forte em algumas tribes que estão muito atrasadas em relação a IA, tá?

  
  

### 00:32:49

  

**Aurelio Saraiva:** Por exemplo, seguros, cara, seguros tá muito atrasado em relação a IA. Tipo, eu tive uma conversa com algumas pessoas e as pessoas ainda estão imaginando como que eu integro o start kitalos dentro do VS coach,

**Thiago Goncalves:** É,

**Aurelio Saraiva:** sabe?

**Thiago Goncalves:** é esse,

**Aurelio Saraiva:** Então,

**Thiago Goncalves:** é

**Aurelio Saraiva:** só para para você ter uma ideia de nível, sabe? Então,

**Ricardo Forcano Garcia:** Zo.

**Aurelio Saraiva:** a gente precisa eh eh entrar um pouco mais a fundo em alguns locais que tá muito atrasado.

**Thiago Goncalves:** isso.

**Aurelio Saraiva:** A gente tem muita gente usando lá 50, 60% do time, né, gente? Lá tá tá super ótimo, mas a gente precisa desata atacar esse acho que estão em 5% ou nada, né?

**Thiago Goncalves:** É,

**Eduardo Maçan:** É, eu tive uma conversa

**Thiago Goncalves:** eu vou começar com hoje já pra gente realhar isso, para ter esse foco. Talvez eles estão ali um pouco mais passivos, esperando, por exemplo, os specseles dessas áreas movimentarem,

**Ricardo Forcano Garcia:** Sì.

**Thiago Goncalves:** mas eu acho que eles vão precisar intervir um pouco mais

  
  

### 00:33:36

  

**Eduardo Maçan:** Em seguros a gente não tem

**Thiago Goncalves:** assim.

**Ricardo Forcano Garcia:** falen con eles ari clara nas próximas

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** menos a agosto no junio julio tradeof entre evolu modelo versus escalado do modelo e 100% foco no escalado e próximas no tempo ninguém a evolu usado a melhoria do modelo. O modelo que temos já é suficientemente bom. Talvez não é um modelo de 10, é um modelo de 8, 8.5. Tá bom? Eh, já melloraremos em setembro, enubro, mas agora mesmo foco 100% no escalado do modelo en acompañar a todos os times, especialmente esos times, como Aurelio falou, que van máis atrasados. Também temos a figura dos embasadores, non? osadores supostamente deberían estar eh facendo traballo. Então, o o time de Evandro Alev junto conos envasadores foco 100% en eh acelerar o escalado,

**Thiago Goncalves:** Beleza, combinado.

**Ricardo Forcano Garcia:** não?

**Thiago Goncalves:** Isso com Dani e cria talvez uma semanal aqui até pra gente ir acompanhando isso. Eh, mas acho era esse meu ponto. Eu acho que ainda eles estão com a cabeça ali, alguns muito em sítio si, menos nisso, mas estamos alinhados.

  
  

### 00:34:56

  

**Thiago Goncalves:** Aí tem um outro ponto aqui que eu queria trazer de discussão pra gente entender. Eu acho que é mais uma iniciar aqui pra gente pensar em próximos passos como fazer isso, que eu tava tentando entender muito sobre o fluxo de desenvolvimento com eles sendo muito rápidos no no processo de desenvolvimento, né? muito parecido com a conversa que eu fiz com o Antropic. E aí eu perguntei, a gente entrou num numa discussão muito sobre dependências, como nesse universo agêntico eles lidam com a dependência, sendo que a dependência começa a virar talvez um um gargalo. Eles dizem que eles lidam lá em duas de duas formas. Uma é que algumas dependências começaram a ficar muito rápidas de serem resolvidas. Então você conversa com alguém, no mesmo dia a pessoa já resolve o problema, porque o processo ficou muito rápido de fazer pequenas evoluções ou pequenas implementações. Mas eles disseram que uma das coisas que eles trabalharam muito forte do ponto de vista de cultura e transformação foi em você tem owners de sistemas, mas todo mundo pode codar e e deve ser responsável por evolução no em todos os sistemas da Sierra. Eh, então, por exemplo, sei lá, plataforma de pegar o portal de operações.

  
  

### 00:36:17

  

**Thiago Goncalves:** A gente tem um time do portal de operações que dado o exemplo que o Aurélio até trouxe aqui, que é o owner daquilo lá que vai garantir conformidade e afins. Se você tem toda uma todo toda a aplicação muito bem documentada, para qualquer pessoa que conseguir operar aquela aquela ferramenta, ele de maneira inerce vai lá e resolve a dependência dele. Então, praticamente eles eh extinguiram um pouco a ideia de dependência, a não ser em casos mais críticos, porque as pessoas vão lá, resolvem o problema, eh alinham ali entre eles e, eh, matam aquela dependência. Então, quem tá resolvendo, eles pararam de gerar dependência, porque quem resolve o problema é quem é o dono daquela daquela atividade, né? Então, se eu tô construindo algo que eu preciso do portal de operações, eu vou lá, construo num portal de operações e resolvo o problema. Eh, e assim sucessivamente, né?

**Ricardo Forcano Garcia:** Estoy escutando as respostas de Aurelio non

**Thiago Goncalves:** Esse esse é um ponto que eu acho interessante pra gente trazer para discutir mesmo,

**Aurelio Saraiva:** Eh,

**Thiago Goncalves:** porque isso pode ser bom, mas também pode ser muito

**Ricardo Forcano Garcia:** os meus e 10 segundos son e eu acho que esse mundo debe ser fantástico,

  
  

### 00:37:27

  

**Thiago Goncalves:** problemático.

**Ricardo Forcano Garcia:** a gente está aínda un pouco longa diso porque para poder facer iso primeiro de todo temos que facer verdadeamente un escalado do modo quero dizer se dentro de 6 meses temos

**Thiago Goncalves:** Sim.

**Ricardo Forcano Garcia:** todos os squats facendo desenvolvimento de software veramente con automatizado en qual o papel do desenvolvedor eh se abstrae do linguagem do sistema da arquitectura e todo eh iso deberia acontecer agora mesmo ainda não estamos Aí, eh, porque primeiro temos que fazer o escalado, não temos teams que están a nivel del 0% 5% e segundo evoluir o modelo. Então, como avisado me parece ben interessante porque as dependencias sempre foron no gargalo, não agora no sempre. Então, se iso pode ser así ideal, non? Mas talvez poa ser noso objetivo dentro de 6 meses. Agora mesmo eu veio

**Aurelio Saraiva:** Tá?

**Thiago Goncalves:** Sim, sim,

**Ricardo Forcano Garcia:** iso.

**Aurelio Saraiva:** Eh, eu ia comentar,

**Thiago Goncalves:** sim.

**Aurelio Saraiva:** eu discordo um pouco de de você, tá, Ricardo? Eh, a gente não precisa de de todo mundo utilizando a gente para fazer o que a gente quer fazer aqui,

**Ricardo Forcano Garcia:** Ok.

  
  

### 00:38:40

  

**Aurelio Saraiva:** tá? Na verdade, esse processo já funciona dentro da Creditas há algum tempo. É o que o modelo que a gente chama de inersce,

**Ricardo Forcano Garcia:** Ok.

**Aurelio Saraiva:** né? O time eh tipo o time que é dono daquela iniciativa, se tiver que mexer, alterar 10 aplicações que não é do seu contexto, é responsabilidade desse time fazer as 10 alterações. Claro, conversando com os times responsáveis, deveria abrir, tá? Eh, então assim, esse modelo já existe. O que ponto é que eh a gente nunca eh determinou que ele deveria ser um modelo talvez oficial. Ou seja, gente, olha, porque a eh no dia a dia ocorre muita ainda eh discussão. Ah, vocês podem fazer? Não, eu não posso fazer. Então eu eu vou abrir um PR aqui para você para resolver para já que vocês não conseguem priorizar do lado de você. Então fica muito nesse jogo de vai e volta aqui, tá? Então assim, mas no geral, tá? Eh,

**Ricardo Forcano Garcia:** Да.

**Aurelio Saraiva:** esse modelo já funciona acreditas e assim já é comum dentro de acreditas fazer o iners.

  
  

### 00:39:37

  

**Aurelio Saraiva:** Claro, existe alguns projetos críticos complexos, tá? por exemplo, o Alf, eh,

**Ricardo Forcano Garcia:** M.

**Aurelio Saraiva:** tiver ter que mexer, por exemplo, numa stack um pouco mais de muito diferente, que é seguros, que é DNET, mas no geral eu diria que 80% acreditas é facilmente

**Ricardo Forcano Garcia:** Ok.

**Aurelio Saraiva:** eh tranquilo para qualquer desenvolvedor fazer um iners, tá?

**Ricardo Forcano Garcia:** Non, non, perfecto. Na medida que os teams están preparados para poder facer iso, perfecto. Eu tiña a dúbida de se temos teams que podan facer iso agora mesmo,

**Aurelio Saraiva:** Угуm.

**Ricardo Forcano Garcia:** non? de eh desenvolver en cualquier tipo de lenguaje, en qualquer tipo sistema arquitectura dentro de créditas independentemente do squad en que fican, no má queo ser definitiva cono comenzar a oficializaro e a expandir va un tempo que te facer iners como eu concordo

**Aurelio Saraiva:** Não. Sim. É porque assim, no geral a nossa Steck,

**Ricardo Forcano Garcia:** M.

**Aurelio Saraiva:** acredito, é bem padronizada, né? Então, eh, a gente tem Node, né, como camada principal para paraa interface com cliente e Cotlin é meio que padrão.

  
  

### 00:40:54

  

**Aurelio Saraiva:** Existe algumas exceções que algumas algumas eh fora do do padrão, mas no geral qualquer um conseguiria dar manutenção, né? E aí o ponto do Thiago sobre documentação, né? Esse é um ponto que assim todo mundo tem acesso a IA hoje ali dentro da Creditas.

**Eduardo Maçan:** Yeah.

**Aurelio Saraiva:** Com IA não deveria ser um problema. Claro, existe documentação de negócio, né? Mas nada que a gente abrir uma uma um chat com um time, cara, a gente não resolve. Não deveria ser um gargalo, sabe? Ah, não tem documentação. Isso não deveria ser um gargalo, talvez pra gente eh pro time assumir, tá? Então, só para trazer esse ponto

**Ricardo Forcano Garcia:** M.

**Aurelio Saraiva:** lá.

**Renato Zannon:** Pô, não, eu concordo, principalmente, eu basicamente com o que Aurélio disse, eh, mas um ponto que é importante ter como ter clareza que isso não mesmo o se ele não remove completamente o trabalho do time que é mantenedor do projeto, tá? Porque o time que chega e faz o o o drive by PR, né, eu tô passando, faço uma PR logo logo pela janela e vou embora, eh ele não vai fazer manutenção continuada daquele projeto.

  
  

### 00:41:59

  

**Renato Zannon:** Eh, então se aquela PR introduz, se aquilo quebra o conceito do projeto, se tem um problema lá na frente, enfim, aquilo continua sendo responsabilidade do time no tenedor. Então, eh, sempre uma dor assim, porque, por exemplo, já teve casos lá no autistication que eu tive que rejeitar pro request, porque, tipo, cara, você não sentou comigo para discutir o approach antes, isso aqui não faz sentido projeto. Eh, não, que fazer do zero e era préia, né, que dói mais ainda. Então, eh, esse tipo de coisa pode acontecer ainda, eh, acho que com ainda mais potencializado, porque você chega e manda um prompt de duas frases e o Claud vai fazer algo e você não tem a

**Thiago Goncalves:** Ja.

**Renato Zannon:** capacidade, por não conhecer o projeto, de avaliar se aquilo faz sentido ou não. Então, toda a complexidade de fazer essa avaliação vai pro time mor. Então, é importante ter essa essa

**Ricardo Forcano Garcia:** centralizada cada aplicativo que

**Renato Zannon:** Sim. É, exato.

**Ricardo Forcano Garcia:** No.

**Renato Zannon:** E ter clareza que esse modelo se incentivado ele também gera eh a complexidade não é zero

**Ricardo Forcano Garcia:** Sì,

**Renato Zannon:** para quem para quem tá recebendo por request.

**Ricardo Forcano Garcia:** sì.

  
  

### 00:43:11

  

**Renato Zannon:** M.

**Eduardo Maçan:** Eh,

**Ricardo Forcano Garcia:** Masan

**Eduardo Maçan:** e esse foi um ponto que que eu já trouxe num BPM uma vez numa fala do Sérgio, que eu acho que a a questão é como é que a gente garante a coerência, né, evolutiva dos nossos sistemas com times cada vez menores. E a gente tem muitos projetos que até pouco tempo não tinha um time responsável e a gente tinha que evoluir. E aí assim o o papel do especialista de domínio que tem conhecimento de cada um daqueles projetos, que consegue orientar dar esse direcionamento que você mencionou, ele continua sendo fundamental. Então eu acho que a gente, mesmo que a nossa estrutura de time seja menor, menos times, mais contextos, a gente vai precisar ter um papel que evolua para ser o responsável pela coerência desse desenvolvimento que eu vejo muito no colo ali de vocês distinguedes e dos steps, das pessoas mais sênias de desenvolvimento, tendo esse papel explícito de zelar pela coerência do todo. Eh, para evitar essas questionamentos. Acho que a gente vai ter que incorporar isso no job description,

**Ricardo Forcano Garcia:** Eh,

**Eduardo Maçan:** sabe?

**Ricardo Forcano Garcia:** paraar a mi sugerencia, eu concordo en que podemos comenzar a oficializar ese modo eseito de traballo, mas a minha sugerência seria vamos a focar de novo junio julio no escalado do modelo con que é um desafío ainda revante como Aurelio

  
  

### 00:44:37

  

**Thiago Goncalves:** M.

**Ricardo Forcano Garcia:** remarcou. E tal vez si eso evoluí temos una boa evolu este mes no que llegamos a ni en que todos squads están porcentos etcera tal vez en agosto podemos un pouco un pouco de foco oficializar iso no fixar o modelo de inersor empezar a reducir dependencias e se iso for así tal vez temos que repensar un pouco

**Eduardo Maçan:** Ja.

**Ricardo Forcano Garcia:** a dinámica do PI Planning de Q4 non porque basicamente o PI Plan é um modelo de estado de Então si vamos a comenzar a evoluir de que as dependencias son resolvidas o propio te que identifica e no seo algú tipo de impacto en dinámica do PL

**Thiago Goncalves:** É, eu concordo.

**Ricardo Forcano Garcia:** si conos agosto setembro para garantir que todos estamos focados no escalado que é o má important

**Thiago Goncalves:** Combinado. Acho que vai ser uma boa discussão. Assim, tô empolgado com esse negócio aí.

**Ricardo Forcano Garcia:** no interesante no coño e eu eu veño de arquitecturas moito máis con menos padrado, non muito complexas diferente o que o espagueti dos bancos incumbentes, non? Então moito máis complexo poder facer iso allí que aquí, non? Mas eu eu gosto moito da idea eh de eliminar dependencias e principalos en persona dependas, non?

  
  

### 00:46:10

  

**Thiago Goncalves:** É, e sabe o que é o ponto mais importante para mim,

**Ricardo Forcano Garcia:** Eh,

**Thiago Goncalves:** Ricardo? Na verdade, é a mentalidade das pessoas. Eh, para elas pararem,

**Ricardo Forcano Garcia:** sì,

**Thiago Goncalves:** falar assim: "Ah, eu tenho uma dependência com a área tal aqui,

**Ricardo Forcano Garcia:** sì, sì.

**Thiago Goncalves:** não consigo executar." Você tem que entregar,

**Ricardo Forcano Garcia:** Serveamente dono de todo que você tem.

**Thiago Goncalves:** vai fazer o que você precisar fazer para entregar.

**Ricardo Forcano Garcia:** Si, perfecto. Eu eu teño que fechar então ía a proper que a propor non eh

**Thiago Goncalves:** SK

**Ricardo Forcano Garcia:** que os dous outros puntos no proyecto a Brasil e masan e e Aurelio eu trase tambén ese punto das simulas de conversas con clientes que se dio compartente podemos deixar para ok incluir laenda prima e vemos con tempo ambos temas

**Eduardo Maçan:** Tá, tá. Tem dois slides aqui. Se a gente 5 minutos.

**Ricardo Forcano Garcia:** Non, mas eu prefiro comentar con más calma, porque é un proecto novo, importante que todos fiquemos na mesma pina.

**Eduardo Maçan:** Perfeito.

  
  

### 00:47:12

  

**Ricardo Forcano Garcia:** 15 20 minutos prima comparti un progo.

**Thiago Goncalves:** Ô, só uma dúvida importante aqui ontem, Ricardo, se precisar aí, fica à vontade, tá bom?

**Eduardo Maçan:** Combinado.

**Thiago Goncalves:** Sei que você tinha saío.

**Ricardo Forcano Garcia:** Co?

**Thiago Goncalves:** O o Rômulo tinha falado que o pessoal tava envolvendo algumas pessoas. Eu tô com medo de ter perdido um canal aqui que eu posso ter inserido, mas eu não achei nada aqui que eu teria que responder e afins para pra gente participar lá do do plate lá com BNDS, né?

**Eduardo Maçan:** Eu

**Thiago Goncalves:** Você que tá responsável aí do lado da engenharia, tem alguma coisa que a gente precisa fazer ou não? É o maçuk,

**Eduardo Maçan:** eu assumo que eu tô responsável porque é

**Thiago Goncalves:** sei lá, que tá vendo do lado de produto,

**Eduardo Maçan:** basicamente autoequit e o meu onboarding foi ontem, tá?

**Thiago Goncalves:** tá?

**Eduardo Maçan:** Então eu também eu posso mostrar para vocês rapidinho aqui os dois slides que eu ia comentar. Eh, deixa eu ver. Eh, cadê, cadê, cadê?

**Aurelio Saraiva:** Eu vou deixar,

**Eduardo Maçan:** Tá aqui esse.

  
  

### 00:48:14

  

**Aurelio Saraiva:** tá? Depois eu vejo, tá, gente?

**Thiago Goncalves:** Beleza.

**Eduardo Maçan:** Beleza.

**Thiago Goncalves:** Vou pegar um pouco de contexto aqui que eu tô meio perdidão nesse negócio,

**Eduardo Maçan:** Tá. Você tá vendo aqui,

**Thiago Goncalves:** mas mais tô vendo.

**Eduardo Maçan:** né? Então, bom, o programa, esse aqui o material foi compartilhado pelo pelo Mazuk. Eh, a gente tem aqui a oportunidade, são 30 B de orçamento da da União para oferecer financiamento para paraas Valeu, não oferecer financiamento pros motoristas de aplicativo. Tem uma série de de requisitos, tipo ele já ter 100 corridas pelo aplicativo, não ter ficado trocando de aplicativo, etc. O limite de financiamento é de até 150.000. E eles esperam já começar depois de amanhã, praticamente, né, daqui três dias, a a sessão desses financiamentos. Essa é a oportunidade. Vou pular condições financeiras. A jornada de contratação, basicamente, eh, a gente faz coisas lá no a gente e os próprios, eh, solicitantes, né? Eles lá no BNDS eles validam as condições.

  
  

### 00:49:21

  

**Eduardo Maçan:** Aliás, minto aqui é a gente, a gente passa para eles uma série de condições para para homologação daquele pedido de empréstimo. Aação é feita até e com a gente aqui que emite a SCB e tudo mais.

**Thiago Goncalves:** Aha.

**Eduardo Maçan:** E e e através do BNDS eles vão emitir até um número de contrato que precisa ser mencionado na CCB e a liberação da grana vai do BNDS direto para pr concessionária ou pro fabricante se for um carro novo, né? Esse é o fluxo. E aí, cadê aqui o que interessa? essa essas interações, né? Então, tipo, no GOVBR, o motorista inicia isso lá dentro do CPRO, a a habilitação, né, eh, feita por lá, a elegibilidade é feita lá. Então, a gente se integra com eles. Eh, o motorista traz aqui pra gente, a gente se integra com C por o BNDS, aliás, valida essa esses parâmetros, informa que é o nosso plano de desembolso, quanto tempo, qual prazo, é aprovado, a gente emite a CCB e quem faz a sessão em até 270 dias úteis após a assinatura do contrato é direto o BNDS.

  
  

### 00:50:43

  

**Eduardo Maçan:** Então assim, é basicamente autofim. A gente tem que eu eu vejo alguma similaridade, pelo menos conceitual, apesar da das entidades serem outras aqui, com modelo de consignado, né? Porque tem uma entidade do governo lá, eles integram com a data prévia, a gente aqui tem que integrar com CPRO.

**Thiago Goncalves:** Ah,

**Eduardo Maçan:** Então temou

**Thiago Goncalves:** é meio. Entendi. Já peguei, peguei o,

**Eduardo Maçan:** a a ideia

**Thiago Goncalves:** peguei o,

**Eduardo Maçan:** geral e

**Thiago Goncalves:** peguei a ideia aqui. Isso vai ser um programa tipo fixo deles ou é vai ser algo mais

**Eduardo Maçan:** aí

**Thiago Goncalves:** eh de oportunidade?

**Eduardo Maçan:** de oportunidade,

**Thiago Goncalves:** O que que eu quero dizer é do BNDS? Tipo assim, isso vai ser um programa perene ou vai ser um programa pontual? Tem noção?

**Eduardo Maçan:** não sei dizer, mas eu acho Porque a impressão que eu tenho aqui é que ele tem uma data de uma data limite para para submissão ali do dos interessados também,

**Thiago Goncalves:** Sim.

**Eduardo Maçan:** que é até setembro.

  
  

### 00:51:44

  

**Thiago Goncalves:** Ah, não.

**Eduardo Maçan:** Então, então, quer dizer, é uma coisa para também, né, eleição,

**Thiago Goncalves:** Beleza.

**Eduardo Maçan:** né, tipo, acho que tem ali um provavelmente isso eh deveria abrir novas eh novas licitações, noss licitação não é a palavra, mas novos fundos, talvez no ano que vem,

**Thiago Goncalves:** É só para motorista de Uber,

**Eduardo Maçan:** acho que deve ter uma coisa meio simples.

**Thiago Goncalves:** né? Parece entregadoras coisas,

**Eduardo Maçan:** Certo.

**Thiago Goncalves:** né? falar eu trocar meu

**Eduardo Maçan:** Então essa essa não, a menos que você faça é um é uma das frentes de produto,

**Thiago Goncalves:** carro

**Eduardo Maçan:** adequar auto fim para funcionar nesse modelo. E a outra frente é abraçar também esse programa para motos. E aí a gente teria que criar um motofim.

**Thiago Goncalves:** que já rolou, a gente já teve,

**Eduardo Maçan:** Sim,

**Thiago Goncalves:** né?

**Eduardo Maçan:** eu fiquei sabendo disso também hoje. Eu não não acho que foi na era pré-maçânica, mas me contaram.

**Thiago Goncalves:** foi na era

**Eduardo Maçan:** Então,

  
  

### 00:52:43

  

**Thiago Goncalves:** maçânica,

**Eduardo Maçan:** então eu não sei se existe alguma coisa reaproveitável disso ou se a gente teria que de repente, eu imagino

**Thiago Goncalves:** cara. Eu acho que não tem nada, porque eu acho que era de creditas alto. Eh, esse negócio do moto dá uma dor de cabeça em dadas até hoje,

**Eduardo Maçan:** Eh,

**Thiago Goncalves:** porque no final a gente tem que fazer um tipo low account, por exemplo, tem uma low count que é de moto fim, porque tem produto lá ainda que a gente precisa considerar dentro da L count. O negócio já não existe faz

**Eduardo Maçan:** Bom, pode ser que,

**Thiago Goncalves:** tempo.

**Eduardo Maçan:** pelo menos do ponto de vista do asset, eh, surjam motos aqui em algum em algum momento também.

**Thiago Goncalves:** Sim, com certeza. É, não sei se, tipo assim, tô parando para pensar que assim se a gente deveria tratar o moto como um asset diferente de carro. Dúvida genuína, porque no final você tem Renavan e você tem placa. Eh, o que vai mudar é valor, fip, essas coisas, tá? No final

**Eduardo Maçan:** valor que eu tava falando com eles, acho que é um problema mais de catálogo, porque a gente vai ter que ter um, sei lá,

  
  

### 00:53:42

  

**Thiago Goncalves:** de

**Eduardo Maçan:** um catálogo de motos para a gente vai ter que ter uma uma avaliação de motos e tudo mais. Então assim, eu não eu não me lembro, mas acho que a FIP não tem moto, são só carros e caminhões, né, e utilitários. Eu não lembro se tem motos na FIPs. Deixa eu ver.

**Thiago Goncalves:** uma boa pergunta, viu? Mas se eu fosse chutar,

**Eduardo Maçan:** Moto não tem sim,

**Thiago Goncalves:** eu diria que tem algum lugar que tem

**Eduardo Maçan:** não.

**Thiago Goncalves:** moto,

**Eduardo Maçan:** Tem tabela FIP, tem moto. Tem tabela FIP também.

**Thiago Goncalves:** tem tem, né? Eu imaginei que sim também.

**Eduardo Maçan:** É,

**Thiago Goncalves:** Boa.

**Eduardo Maçan:** é.

**Thiago Goncalves:** Não, mas beleza. Deu para pegar o comp geral

**Eduardo Maçan:** Isso. E aí acho que a gente vai ter algumas conversas de de capacity para entregar isso daqui,

**Thiago Goncalves:** aqui.

**Eduardo Maçan:** porque assim, é o time de alto fim, não sei se vai dar conta de fazer isso ao mesmo tempo.

  
  

### 00:54:33

  

**Eduardo Maçan:** Então agora tô tentando definir com eles qual é o próximo passo, que capacity, que tipo de skill a gente precisa ter, alocar para isso daqui, qualquer a complexidade. Tô vendo se eu consigo alguma coisa de hoje para amanhã, pelo menos um primeiro

**Thiago Goncalves:** É, cara, talvez devesse discutir com o o Massuk mesmo,

**Eduardo Maçan:** cheiro.

**Thiago Goncalves:** uma frente que ele tá começando a a liderar de IA, que eu ainda tenho bastante dúvida de fato da prioridade dessa iniciativa, sabe? Eh, eu acho que eu enxergá muito mais prioritária como marketing, menos eh, é uma frente de a voltado para cara, sabe aquela discussão que a gente teve com o Sérgio e Afins na aquela discussão muito boa, inclusive com o Fábio, Fábio tava e tudo mais,

**Eduardo Maçan:** A de originação lá, de consideração.

**Thiago Goncalves:** aquele comecinho do aquele comecinho de marketing era onde a gente tava querendo atacar, só numa visão de trazer isso pra responsabilidade meio de Prodtech. E aí, cara, eu tô com uma série de dúvidas assim, eu vou ver até se eu consigo marcar um papo com Ricardo, com o Ricardo não, com o Mazuk sobre isso, assim, sabe? Para mim, eu não sei se tá no time ou se isso daqui ainda deveria ser muito marketing, sabe?

  
  

### 00:55:53

  

**Thiago Goncalves:** E aí a gente próximo de marketing tocando talvez não trazer isso pra gente, sabe? Mas aí se tivesse talvez eu sobraria um dev que eu tenho uma piada poderia atacar essa frente

**Eduardo Maçan:** O que eu tô achando aqui, né, que a gente precisa de alguém sólido dentro de alto fim com contexto. E aí a gente poderia ter, sei lá, de repente eu eu eu assim, o meu primeiro cheiro sem nenhum tipo de de embasamento, tá? é que eu acho que a gente precisaria de dois devs nisso daqui. Eh, olhando dedicados, um deles poderia ser eh de alto fim, deveria ser de alto fim, o outro poderia ser de de outro lugar qualquer. E aí eu pegaria dois devs de algum outro lugar para compensar um para alto fim, para essa essa retirada pelo menos temporária de capacity e outro externo que entraria junto desse cara que tem conhecimento de domínio. É o que eu tô imaginando para Mas assim sem nenhuma noção do tamanho da modificação que a gente precisa fazer em alto fim para implementar isso. É o que eu tô tentando puxar com o pessoal

**Thiago Goncalves:** Boa.

**Eduardo Maçan:** agora.

**Thiago Goncalves:** É, vamos ver o que que dá pra gente fazer, né? Eh, mas se precisar de alguma ajuda, você me dá um toque aí que eu ver se se o consegue fazer.

  
  

### 00:57:12

  

**Eduardo Maçan:** Beleza. O que eu preciso ver agora, aproveitando os ia dizer o último minuto,

**Thiago Goncalves:** Falou.

**Eduardo Maçan:** mas já estamos atrasado em dois. O pessoal tava de seguros tava meio preocupado lá com uma datauro para migrar eh a communication que apareceu

**Thiago Goncalves:** Eu

**Eduardo Maçan:** ali. Eu não sei se isso já tava prevista no migração da Armes para Iris. Eu não sei se já tava previsto lá no no PI Planning ou se foi uma coisa que pegou a gente de surpresa. Não sei, não me lembro.

**Thiago Goncalves:** acho que é um bom ponto. Eu vou tirar essa dúvida aqui. Eu não sei se tem uma data mura, se tem o objetivo do pessoal aqui de de migrar, tá? Mas se eu não engano, eu tenho dúvida.

**Eduardo Maçan:** Então,

**Thiago Goncalves:** Deixa eu ver aqui. Eu vejo aqui. Eu confesso que eu não sei. Também não sei quando é que

**Eduardo Maçan:** eu vou eu eles me marcaram na trad.

**Thiago Goncalves:** passou.

**Eduardo Maçan:** Eu vou marcar você também, porque aí você você pode ver lá o comunicado e ver

  
  

### 00:58:08

  

**Thiago Goncalves:** Ah, me marca, me marca. Só vou pedir,

**Eduardo Maçan:** aso de

**Thiago Goncalves:** só vou pedir se for num canal você só me mandar o o É,

**Eduardo Maçan:** marcar. Beleza.

**Thiago Goncalves:** me manda aqui se aí você me marca.

**Eduardo Maçan:** Não,

**Thiago Goncalves:** Se não tiver no canal,

**Eduardo Maçan:** tranquilo.

**Thiago Goncalves:** você me adiciona, mas aí você me manda, senão eu vou perder ela aqui.

**Eduardo Maçan:** Não, pera aí, não entendi. Eh, eu achei que você

**Thiago Goncalves:** Se eu não tiver no canal,

**Eduardo Maçan:** não.

**Thiago Goncalves:** se eu não tiver no canal, você me adiciona no canal e me manda o conttrol C,

**Eduardo Maçan:** Ah,

**Thiago Goncalves:** entendeu? Porque senão senão ela vai aparecer aqui no meio de milhares de de de canais

**Eduardo Maçan:** perfeito.

**Thiago Goncalves:** aqui. Eu vou demorar para ver.

**Eduardo Maçan:** Beleza. Faço isso e te mando no privado. Então, assim que a gente cair aqui, eu já vejo isso.

**Thiago Goncalves:** Fechou. Valeu,

**Eduardo Maçan:** Valeu.

**Thiago Goncalves:** obrigado.

**Eduardo Maçan:** Tchau.

  
  

### A transcrição foi encerrada após 00:58:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 out. 6, 2026

## **MCPs das Aplicações - Para não Técnico**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Fonseca](mailto:mateus.fonseca@creditas.com) [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Rodrigo Blaudt Lima Da Silva](mailto:rodrigo.lima@creditas.com) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com)

Anexos [MCPs das Aplicações - Para não Técnico](https://calendar.google.com/calendar/event?eid=NGw1YTRuNzM4NWdqdjRjMjI5bnFqdmd1ZmkgdGhpYWdvLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?usp=drive_web&tab=t.qbhr4zike9v6) 

  
  

### **Resumo**

Reunião abordou demandas de acesso e integração de inteligência artificial via Model Context Protocols.  
  
**Demanda de Acesso e Model Context Protocols**  
Aumento de solicitações não técnicas motivou adoção planejada de Protocolos de Contexto de Modelo nas aplicações.  
  
**Desafios de Exposição e Autorização**  
Necessidade de camada de autorização hipergranular e centralização de conexões externas para mitigar riscos.  
  
**Reavaliação de Ferramentas e Gateway**  
LiteLLM foi reavaliado e concluiu-se que gateways controlam disponibilidade enquanto autorização exige lógica específica.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Camada de abstração de autenticação e autorização** A proposta de adotar uma camada de abstração de autenticação e autorização com enforcement na aplicação foi debatida e adiada para definição fechada na próxima semana.
  - **Abordagem arquitetural para diferentes casos de uso de MCP** A estratégia de separar a arquitetura de MCP em três casos de uso distintos foi debatida, exigindo um refinamento prévio de requisitos e soluções para cada frente.

  
  

### **Próximas etapas**

  - \[Fonseca, Will\] Proposta Técnica de Segurança: Finalizar uma proposta técnica sobre estratégia de autenticação e autorização para MCPs e agentes. Este desenho deve abordar como as aplicações devem atuar como ponto de aplicação de políticas de segurança.
  - \[Thiago Goncalves\] Agendar Reunião de Acompanhamento: Agendar e coordenar um acompanhamento para a próxima semana visando validar a proposta técnica desenvolvida por Fonseca e Will.
  - \[Thiago Goncalves\] Mapear Casos de Uso: Montar um resumo consolidado dos 3 casos de uso de MCPs identificados, mapeando os requisitos, o estado atual e os responsáveis por cada frente.
  - \[Thiago Goncalves\] Alinhar Estratégia de MCPs: Organizar uma breve reunião (30 a 40 minutos) antes do encontro da próxima semana para alinhar os 3 casos de uso de MCPs, definindo requisitos e responsáveis para cada um.

  
  

### **Detalhes**

  - **Aumento de Requisições de Acesso Não Técnico a Aplicações Internas**: Felipe Dias e Thiago Goncalves discutiram o aumento de solicitações de pessoas não técnicas para acessar, ler, deletar dados e realizar automatizações nas aplicações da empresa. Como resposta inicial trazida por Aurélio, a engenharia planeja massificar a criação de Protocolos de Contexto de Modelo (MCPs) em todas as aplicações, utilizando-os como uma interface padronizada de comunicação com os agentes de inteligência artificial ([00:05:30](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.d39ek48ghqik)).
  - **Desafios de Exposição Interna e Externa de Protocolos de Contexto de Modelo**: Thiago Goncalves apontou dois desafios centrais a serem endereçados: a exposição interna de dados e a exposição externa ([00:06:53](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.qoyl3nx25jxi)). Em colaboração com Carlos e o time de marketing no Init Lab, Thiago Goncalves busca integrar plataformas de inteligência artificial como Anthropic, Gemini e OpenAI para tornar a empresa o primeiro caso de uso brasileiro da nova ferramenta de agentes da Meta (chamada de Mus/Moûs). Para atender a essa demanda externa, Thiago Goncalves e Carlos iniciaram discussões sobre a necessidade de centralizar as conexões externas por meio de um único Protocolo de Contexto de Modelo para mitigar a superfície de ataque ([00:08:22](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.gh9xqthoa00p)).
  - **Necessidade de Autorização Hipergranular e Dinâmica**: Fonseca relatou que discussões com Will e Felipe Dias resultaram na premissa de que o sistema exige uma camada de autorização hipergranular e dinâmica, variando conforme o contexto de atuação do agente e o objeto específico acessado (por exemplo, permissões restritas aos dados do usuário correspondente à interação) ([00:10:49](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.5o4hxyfvn5cw)). Fonseca detalhou que a arquitetura deve abstrair a autenticação e autorização para as aplicações, mas a aplicação final atua como o ponto de imposição (\*enforcement\*) das políticas ([00:11:53](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.beogsqiki181)).
  - **Gargalos Operacionais e Limitações de Recursos na Segurança da Informação**: Fonseca destacou que a ausência de uma solução unificada de controle de acesso gerou um bloqueador recorrente, exemplificado pelo acúmulo de tickets no canal Tech Devotos para liberação de acesso a usuários externos ([00:14:17](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.gm7o8pi7wle3)). Fonseca explicou que o time de Segurança da Informação possui capacidade de entrega reduzida e recursos limitados para solucionar o problema de imediato, enquanto Thiago Goncalves se colocou à disposição para apoiar na realocação de esforços e no suporte estratégico ([00:16:53](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.lsbzd6dxqbra)).
  - **Atualizações de Plataforma e Reavaliação do LiteLLM**: Felipe Dias apresentou atualizações recentes na plataforma que permitem o cadastro de Protocolos de Contexto de Modelo e o rastreamento de custos categorizados por metadados de agentes e nível de repositório. Felipe Dias, Rodrigo Blaudt Lima Da Silva e Thiago Goncalves reavaliaram a adoção do LiteLLM, concluindo que funcionalidades como rotação de credenciais e auditoria não justificavam os custos devido à falta de clareza nas vantagens apresentadas pelos fornecedores ([00:19:27](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.qwpp76xtl8hh)).
  - **Distinção entre Gateway de Inteligência Artificial e Autorização em Nível de Aplicação**: Fonseca e Felipe Dias debateram o uso de ferramentas de gateway como o da Cloudflare e o LiteLLM ([00:22:44](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.3hb2lgj6w530)). Fonseca esclareceu que um gateway de inteligência artificial controla apenas a disponibilidade de ferramentas (como a permissão de um agente buscar dados pessoais), enquanto a autorização de acesso a dados exige lógica específica de negócios implementada diretamente na aplicação ([00:23:56](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.mt9uv4pdicr2)). Mateus corroborou que soluções voltadas para usuários corporativos, aplicações internas e sistemas externos possuem escopos distintos que exigirão arquiteturas separadas ([00:25:02](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.n1jajowvm6bw)).
  - **Definição de Próximos Passos e Estruturação de Casos de Uso**: Fonseca ressaltou que nenhuma tecnologia de gateway resolverá os riscos de segurança sem uma definição estruturada da camada de autenticação e autorização ([00:29:48](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.dx7oo8khw0at)). Thiago Goncalves propôs elaborar um documento para consolidar três casos de uso distintos (usuários internos, aplicações e sistemas externos como OpenAI) e agendar uma nova reunião na semana seguinte com Fonseca e Will para definir a estratégia e os responsáveis por cada frente ([00:31:43](https://docs.google.com/document/d/1NzrP4nO9inGTw-kRc5-cfHPiKAunrIxMoSmuPBdnxzI/edit?ouid=108913238464406425154#heading=h.9oh8zm7upiha)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=2VQWb8506Y0JdrvGAhUiDxIXOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 6, 2026

## **MCPs das Aplicações - Para não Técnico - Transcrição**

### **00:00:10**

  

**Felipe Dias:** Ya,

**Thiago Goncalves:** Tudo bem?

**Felipe Dias:** beleza. Tudo certo. Leão tá te mostrando o carro de polícia dele. Tá falando do cot. Ó o c

**Thiago Goncalves:** Ah, olha que da hora esse carrão.

**Felipe Dias:** tá falando espanhol com você falando que é o de polícia.

**Thiago Goncalves:** Quer da polícia?

**Felipe Dias:** É o carro de polícia.

**Thiago Goncalves:** Já tá, já tá bilíngue já.

**Felipe Dias:** Ela ainda cai inglês, né? Já tá vem claser já.

**Thiago Goncalves:** Trilíngue. Oiglota.

**Felipe Dias:** Esse que ainda tem um o valenciano, né? Também aí.

**Thiago Goncalves:** Fala Rodrigão. Beleza?

**Felipe Dias:** E aí?

**Rodrigo Blaudt Lima Da Silva:** Bit

**Felipe Dias:** Tá falando?

**Rodrigo Blaudt Lima Da Silva:** como que ele chama legal?

**Thiago Goncalves:** Você não conhecia, Rodrigo? Famoso L.

**Rodrigo Blaudt Lima Da Silva:** Não, não conheci

**Thiago Goncalves:** Lean Lawson,

**Felipe Dias:** É um pequeno anarista.

**Thiago Goncalves:** piloto de Fórmula 1 ou é que é o nome

**Rodrigo Blaudt Lima Da Silva:** aí sim.

**Thiago Goncalves:** daquele ator também?

**Felipe Dias:** Olha eu sem ele

  
  

### **00:01:33**

  

**Thiago Goncalves:** É Lian, como é que é o nome? L. Leon Nelson.

**Felipe Dias:** é sim.

**Thiago Goncalves:** É isso mesmo. Você pode escolher quantos lanhe.

**Felipe Dias:** Uhum.

**Rodrigo Blaudt Lima Da Silva:** Espírito Deus.

**Thiago Goncalves:** Então, pensa bem, quantos são bem-sucedidos, cara. Até o momento do que eu conheço é dois, tá em 100%,

**Rodrigo Blaudt Lima Da Silva:** do

**Thiago Goncalves:** então é um bom nome. É igual Ronaldo. Quantos Ronaldos você conhece na sua vida? Quantos Ronaldo são um jogador de futebol multimilionário? E se colocar eh se colocar o nome de Ronaldo na crença e a chance dele já ganhar pelo menos uma bola de ouro já é grande.

**Felipe Dias:** Não, eu atualizei o documento que você aprendo. Tem muita coisa.

**Thiago Goncalves:** Ah, é você, eu tava até, pô, deixa eu ver se ele fez aqui. Eu até pedi para ele transformar numa apresentaçãozinha aqui, mas eu não sei se ele porque lá tem muito contexto misturado, sabe? Aí eu tava na É, não ficou bom, cara.

**Felipe Dias:** Mas eu vou ler uma visão nível mesmo, vai ficar mais simples.

  
  

### **00:02:59**

  

**Fonseca:** Acesso aí, pessoal. Acesso acho que não tem.

**Felipe Dias:** E aí, beleza?

**Thiago Goncalves:** E aí, Fonseca, tudo bem?

**Fonseca:** Hum. Talvez virar aqui só para

**Thiago Goncalves:** Vocês estão tão tão vendo aí?

**Fonseca:** mim.

**Thiago Goncalves:** Uá, tá pesada essa sala aí, caraca.

**Fonseca:** Estamos estamos ouvindo vocês. Tem os anon o Tudo bom?

**Thiago Goncalves:** Nossa senhora. Agora, agora sim.

**Fonseca:** Quanto tempo não te vejo? Deixa no anar.

**Thiago Goncalves:** É, então eu vou ter que eu vou ter que colocar aqui na TV

**Fonseca:** Como assim? Ver tirar o negócio lá.

**Thiago Goncalves:** 60 na TV.

**Fonseca:** Ó, eu tô aqui, tá? Mas eu vou ficar retirar o a porta fecha ali. Não sei. Aqui. Aqui. Não, não. Fecha. Como é que aqui para clicar aqui, ó? Onde? Aqui aí. Ô, cadê? Eita, eita. Chama alguém de a deu bom,

**Thiago Goncalves:** Deu bom, deu bom.

**Fonseca:** deu bom, deu bom, deu bom. Precisou de duas pessoas, mas precisou de um pertinho um agente

**Thiago Goncalves:** Boa. Eu não sei se o Carlos chegou aí.

  
  

### **00:04:17**

  

**Thiago Goncalves:** O Carlos é, mas tá tudo bem. Se não chegou. Depois eu passo passo um pouco do contexto aqui. F,

**Fonseca:** Ah.

**Thiago Goncalves:** eu não cheguei a ver a versão que você fez um pouco mais resumida, mas talvez ela esteja. Quer me mandar o link aí só para projetar e ver se a gente usa aqui ou não?

**Felipe Dias:** Tá, tá belezão.

**Fonseca:** Ah.

**Felipe Dias:** Deixa eu pegar aqui um minuto daquele

**Thiago Goncalves:** Boa. Mas acho que independente disso,

**Felipe Dias:** Olha aí.

**Thiago Goncalves:** enquanto Ah, beleza. Deixa eu ver se eu consigo ver aqui. Deixa eu só ver se vai ficar tem pouco tempo porque eu tive que alterar aí o o horário. Eh, cara, vou usar ele. Vou fazer o seguinte, ó. Vamos aproveitar esses 30 minutos para eu contextualizar o problema, pegar contexto com vocês do que a gente avançou, né? O Fe fez aí um um artefactando resumir um pouco disso. Ficou bastante informação, mas eu uso ela complementar aqui para depois montar uma página resumo e mandar pra gente, tá bom?

  
  

### **00:05:30**

  

**Thiago Goncalves:** Eh, mas deixa eu contextualizar dois problemas com vocês que a gente tá que a gente precisa endereçar e aí que partiu dessa discussão que já tava agendada, tá? Então, só para contar de todo mundo, na semana passada o o Zanon levou no comitê que a gente tem terça-feira de engenharia, que vai ser daqui 30 minutos. Eh, inclusive falando, pô, gente, tá aumentando aí o número de pessoas que são não técnicas pedindo autorização para acessar as nossas aplicações, deletar, ler dados, fazer alguma automatização e afins, né? Eh, o que que a gente faz com isso, né? Qual que é o caminho? F dentro dessa dentro dessa discussão, o Aurélio trouxe um ponto muito bom que a gente, sendo bem honesto, tinha saído um pouco do meu radar que era aquele plano que a gente tava de massificar bem entre aspas aqui a criação dos MCPs dentro da acreditas como um todo, aquela estratégia de pô, toda aplicação de modo geral vai ter um um MCP que vai ser a responsabilidade da engenharia ali da manutenção e sustentação desse MCP que a gente de alguma maneira maneira vai conseguir utilizar ele como uma interface de comunicação com os agentes que estão sendo eh criados.

  
  

### **00:06:53**

  

**Thiago Goncalves:** Então esse é o plano de fundo de onde a gente estava com essas discussões. Aí no meio do caminho teve aquelas discussões em relação ao white LLM, a como propagar a questão do dos tokens de autorização, autenticação, blá blá blá e afins, que o Rodrigo até testou. A gente até tava com aquela ideia, pô, será que a gente vai precisar ir pro Light LLM pago para resolver isso? Aí depois a gente entendeu que não necessariamente era esse o o caminho de solução, que haviam outras soluções. Aí eu não sei exatamente qual é a conclusão que a gente chegou ali. Vocês podem trazer esse contexto daqui a pouco, mas o assunto ficou meio meio parado nisso. No final acho que a gente não avançou ali e conseguiu criar um plano para de fato entender, pô, quais vão ser as aplicações que a gente vai expor, qual que é o roadmap, vamos tocar isso junto com os teams. Então esse é um ponto que a gente precisa endereçar. No outro, no outro, no outro desafio que surgiu no meio do caminho dessa discussão é um ponto que o Carlos tá começando a entrar eh ali junto comigo, que é uma frente que tá sendo tocada ali um pouco mais eu, mas su que o time de marketing nesse momento dentro do INIT Labo, que tem como objetivo também eh transformar o as plataformas de AI mais comóvel hoje dentro do do ecossistema nacional,

  
  

### **00:08:22**

  

**Thiago Goncalves:** como Antropic, GMNI, eh, Open AI. E a gente quer ser o primeiro US case BR com o Mus, né? Mus Mus, não sei como é que pronuncia, que vai ser esse novo agente lá e a ferramenta da meta, que nos Estados Unidos tá até fazendo bastante sucesso, parece que é bem interessante. Então, a gente quer ser um dos primeiros cases BR deles. Então, começa a surgir a necessidade da gente, além de fazer essa exposição interna, a gente fazer também a exposição eh externa eh de alguns MCPs. Aí a gente vai precisar pensar na arquitetura, cenário ideal para para isso olhando pro externo, mas a gente tem dois desafios relativamente diferentes, um interno e o outro externo também. E eu e o Carlos, a gente tava até começando a discutir, né? Pô, para externo, será que faz sentido eu expor cada aplicação ou na verdade eu deveria ter um MCP que é responsável por centralizar isso do ponto de vista de conexão externa pra gente reduzir superfície de ataque e coisas do tipo? A gente começou assim num papo muito inicial que a gente ainda não avançou.

  
  

### **00:09:37**

  

**Thiago Goncalves:** Então são dois problemas que a gente precisa eh resolver que tão relativamente eh eh tem algum tipo de sinergia aqui, mas que também tem sinergia com outras frentes de Infosc que a gente tá conversando junto com os Anon, eu e o Felipe, que é, por exemplo, memória memória transversal que tem relação com as questões de autenticação e autorização e beleza? Dado esse contexto dos MCPs, que que eu queria aproveitar esses 30 minutos aqui com vocês? Eu queria aproveitar paraa gente entender o que que a gente avançou quando a gente tá falando principalmente de de MCPs eh internas. O que que falta ali? A gente avançar e tomar uma decisão para para MCPs interno. Talvez a gente começar a discutir um pouco de uma estratégia para isso e mas acho que essa parte de estratégia fica aqui como desejado. Eh, mas meu objetivo é conseguir centralizar e colocar aqui todo mundo à par como a gente tá nesse tópico dos MCPs, fazer um resumo depois e aí criar um plano aqui entre a gente pra gente conseguir tocar esse tema de maneira mais estratégica.

  
  

### **00:10:49**

  

**Fonseca:** Boa. Eu posso puxar aqui porque a gente teve um papo sobre isso ontem no fim do dia, eu Fonseca,Will ali em Fec. Eh,

**Thiago Goncalves:** Так.

**Fonseca:** a gente tava indo muito tomando como exemplo a discussão da eh da memória, tá? Mas eu acho que a a discussão acabou generalizando, eh, porque não me parece que a solução que a gente vai querer vai ser muito específica paraa memória. O ponto é, a gente precisa ter uma um nível de autorização hipergranular, certo? E que seja dinâmico, dependendo do contexto em que o agente tá atuando. Que que eu quero dizer com isso? Se o agente tá falando com o Thiago, ele tem que ter permissão para ler dados do Thiago. Se ele tá falando com o Felipe, tem que ter permissão para ter dados, ler dados do Felipe e não viceversa, certo?

**Thiago Goncalves:** M.

**Fonseca:** Então é uma autoridade que não é baseada só na ação que o que o agente tá tomando, mas sim o objeto específico que ele tá acessando a cada momento. E é essa a conclusão que a gente chegou no contexto de memória, certo?

  
  

### **00:11:53**

  

**Fonseca:** Eh, eu acho que quando a gente fala sobre MCPs para agentes de forma mais arbitrária, eu entendo que a gente, cara, a gente tem que convergir em termos de mecanismos, tá? Porque mesmo que a gente fala, a gente vai aplicar algo mais sofisticado no caso de memória, porque é mais sensível, eh o mesmo mecanismo, o mesmo cara, o mesmo ferramental tem que ser aplicado por outros casos, senão a gente vai ficar maluco,

**Thiago Goncalves:** Угуm.

**Fonseca:** tendo três diferentes para cases diferentes. Então eu entendo que é da mesma forma que honestamente a gente não tem a solução fechada ainda, tá? Mas a gente tá trabalhando nisso que é a premissa para mim é a gente vai ter algo a nível de camada de autenticação e autorização que abstrai isso para a aplicação e a aplicação é o ponto de enforcement da política. Que que eu quero dizer com isso?

**Thiago Goncalves:** Угу.

**Fonseca:** Eh, vai chegar uma requisição paraa aplicação dizendo essa é uma aplica é uma requisição que veio eh do agente tal em nome do usuário Thiago.É responsabilidade dessa aplicação agir em torno disso e escopar as as queres que ele for fazer, as ações que ele for fazer nesses temas, tá?

  
  

### **00:13:13**

  

**Fonseca:** Eh, outra coisa que vem junto é quais são as os encopos que aquela request tem acesso, né? Porque a gente pode ir para um nível maior de sofisticação e falar que o agente ele tem acesso a determinadas operações em contextos diferentes também. Então, um agente pode ter, sei lá, escrita em Persum em um contexto, mas em outro não, porque, sei lá, não tava no estágio da pipeline em que ele precisa escrever em pérs então ele não vai ter essa permissão naquele momento, tá? Eu tô desenhando aqui uma camada de abstração que a gente tá falando, cara, do lado de Infossec, a gente vai cuidar do mecanismo que permite a gente conceder essas permissões dinamicamente ou

**Thiago Goncalves:** Угуm.

**Fonseca:** não. Só que dado que isso foi concedido, fica do lado da aplicação, ter que respeitar isso, certo? Então eu vou ter que olhar que se essa requisição não tem a permissão de escrita em persons, então essa request tem que ser rejeitada. Essa pergunta veio no contexto do usuário Thiago.Então eu só posso ler e escrever dados do usuário Thiago e daí por diante,

**Thiago Goncalves:** Угуm.

  
  

### **00:14:17**

  

**Fonseca:** tá? Matou. Aí a gente tá falando eh a nível genérico, independente se é MCP ou IPI, né? Sim. Ou seja, é uma solução única para amplas. Sim. É a mesma coisa. Ah, tá. Tá.

**Thiago Goncalves:** Ah.

**Fonseca:** Qual que é o status? status é desenho quadro por enquanto. Mas eh é, mas assim, vamos lá, a gente tem algumas possibilidades de solução. O que a gente tá tentando encaixar ainda o quebra-cabeça é porque tem alguns eh emergentes ainda não finalizados que tocam em temas de delegação de acesso, tá? E aí o ponto é qual exatamente a gente vai adotar, eh, e qual solução a gente vai adotar pra gente não precisar repensar amanhã caso a solução do mercado mude para c\*\*\*\*\*\*, entendeu? É, é meio que uma escolha de risco aqui que que a gente vai querer adotar por agora, porque tem padrões meio competindo entre si. Ah,

**Thiago Goncalves:** Oh.

**Fonseca:** o de certa forma a gente tá esse tema a gente iniciou, né, vou usar as há muito tempo já, né? Sim. e meio que ele tá sendo um blocker pra gente eh de certa forma liberar massivamente acesso a as a seja MCP ou seja via e isso tá cada vez mais se tornando recorrente, né?

  
  

### **00:15:39**

  

**Fonseca:** Por exemplo, agora mesmo no canal ali do Tech Devotos, né? Tem lá eh acho que tem uns seis tickets ali só do do do ARI ali, eh, de liberando acesso a externo user, tá? Ou seja, isso tá se intensificando cada vez mais, né? E a a os nossos sistemas não tão preparados para ter esse nível de de controle de acesso, né? Mesmo que ele com acesso ao usuário lá, né? Eh, não tá tendo controle, por exemplo, você tá liberando todos os peças, tá liberando PF específico, tá liberando permissão de escrita, permissão de leitura, né? Então a gente tá expandindo esse problema aí pela ausência de de uma solução, né? Concord

**Thiago Goncalves:** É. E aí o meu ponto aqui também, eh, Zanel Mateus, eh, bom, isso obviamente a gente tá olhando para esse caminho, esse caminho ideal. Eu acho que depois podemos ter uma discussão aqui se a gente tem um meio do caminho ali para uma frente, principalmente no no externo, mas eu puxo uma discussão à parte sobre isso, que a gente tem que fazer uma submissão pra gente ser um dos primeiros a a conseguir ter uma parceria com a MUS.

  
  

### **00:16:53**

  

**Thiago Goncalves:** Só que aí a gente tem que entregar algo mesmo que mocado, com informação mocado, que seja um um v do de um MCP com um caso de uso implementado lá, né? Com um caso de uso funcional que a gente submete para eles, eles vão testar, eles falam: "Pô, legal, gostei do do caso de uso, vocês podem ser uma das empresas parceiras". Mas daqui eu vou puxar uma discussão à parte pra gente pensar nessas nesses caminhos de contorno. Mas voltando para esse cenário aqui, que é o cenário de solução ideal que vocês estão desenhando, eh, o que que vocês imaginam que eu poderia tentar apoiar aqui também, né? eh, falar, pô, sei que vocês estão discutindo solução, mas não sei se tem uma discussão aqui de pessoa, se faz sentido a gente a gente pensar se tem como a gente unificar forças aqui para para conseguir atacar esse tema em conjunto, repriorizar algo que fosse necessário e afin

**Fonseca:** É, para ser honesto, tá faltando gente, sim, mas acho que a gente tem que não não de imediato não consigo enxergar um arranjo diferente assim, acho que a gente pode tentar com mais calma para falar sobre isso,

  
  

### **00:18:04**

  

**Thiago Goncalves:** Да.

**Fonseca:** mas eu acho assim, a execução, esse é um problema bem Fossec, é um problema que honestamente a Carita tá devendo faz alguns anos já, eh, mas que a mais recentemente a gente localizou dentro do time que que tava dentro de Foundation só com Ari, agora a gente trouxe para Infosc tem o Fonseca também apoiando. Eh, mas é algo meio incipiente, meio recente. A gente tem o poder de entrega relativamente baixo.

**Thiago Goncalves:** Beleza. Então acho que aqui minha minhas minha minhas sugerentes falar igualicard minha sugestão seria assim vocês conseguirem fechar esse desenho proposta da solução e aí a gente pensar cara qual que seria o prazo aí que vocês dariam imaginando quando quando de fato com o time e o formato que tá e como que a gente consegue acelerar e movimentar pecinhas aqui para conseguir apoiar se for se for se ajudar no final das contas, né? Porque também trazer pessoas ali que vocês vão gastar um tempo para rampar, às vezes não vai fazer tanto sentido. Mas se tiver como a gente apoiar nesse sentido, conta comigo, que acho que essa é uma frente importante aí que tá cada vez mais fala aí.

  
  

### **00:19:27**

  

**Felipe Dias:** comentar eh acho que o principal avanço ali no conta de plataforma é para permitir o cadastro pro CPR. OM ele foi atualizado também o o consompar o custo por eh utilizando os metadados da do agente, como por exemplo ali no level, né? Eh, executado em m repositórias, tipo, conseguir ver quanto que a gente tá gastando em cada repositória, tem uma segção ali de de gasto e do Enterprise que você tinha comentado no XLLM, eh, ainda tem algumas features que a gente só teria nele. Se eu não me engano, acho que a principal é a rotação aí de credenciais, tá? Não sei se tem mais algumas. Você lembra, Rodrigo? Mas acho que era essa transp.

**Thiago Goncalves:** Ja.

**Rodrigo Blaudt Lima Da Silva:** Auditoria.

**Thiago Goncalves:** Mas eu é, mas eu entendo lá que na época não valia muito a pena o custo, nem eles sabiam explicar muito bem qual era,

**Felipe Dias:** É, eu costo. Aham.

**Thiago Goncalves:** qual era a vantagem de fato, né? E aí,

**Felipe Dias:** Tá.

**Thiago Goncalves:** só uma dúvida aqui,

  
  

### **00:20:41**

  

**Felipe Dias:** E aí, eu só ia comentar uma outra coisa, tá? Eh,

**Thiago Goncalves:** tá?

**Felipe Dias:** a gente nesse contexto da LCK tem o Nateway lá que a gente ainda não explorou, tá? Eh, só deixar ele sem aberto, tá? Por enquanto o que a gente definiu é o Light LLM, mas talvez a solução da data brak seja mais interessante. Talvez a gente tenha umas opções ali, tá?

**Thiago Goncalves:** Ah,

**Fonseca:** É falta aí,

**Thiago Goncalves:** Eu

**Fonseca:** ô, é que assim, a a solução que a gente tá falando de MCP aqui, tá? Não necessariamente é Light LM, tá? Light LLM é um consumidor apenas, tá? A gente tá falando que eu preciso de um MCP a nível de cloud C, sabe? Eh,

**Thiago Goncalves:** sei

**Felipe Dias:** Uhum.

**Fonseca:** e cois coisas mais amplo, seria mais amplo do que apenas, né? Eh, o Leline, sabe? Então,

**Felipe Dias:** Sim, sim.

**Fonseca:** só foi aqui,

**Felipe Dias:** É que é que eu não tudo bem.

**Fonseca:** Ja.

**Felipe Dias:** É porque o gator ele define ali o o PEF, né? Para quando a gente tá falando de gator, entendam aqui que a gente tá falando do acesso aos provedores de LLM, acesso aos MCPs e acesso aos agentes.

  
  

### **00:21:44**

  

**Felipe Dias:** É isso que o Light LLM hoje faz, por isso que eu comentei aqui, tá? Isso pode alterar depois.

**Thiago Goncalves:** É, acho que só trazendo um exemplo,

**Felipe Dias:** M.

**Thiago Goncalves:** a gente tem os MCPs que foram criados lá na Factory, por exemplo. Esses MCPS eles são conectados via Light Llm, então até gestão, restrição de acessos e apes. O pessoal controla isso via light ll.

**Fonseca:** Olhando aqui pro

**Thiago Goncalves:** Eh, não sei se

**Fonseca:** pro Claud FLIR, né? O Cloud Flir é lá que tem a parte de MCP também, né? Então que ele tá conectando, por exemplo, ao nível de cork, né? Eh, o meu ponto é, a gente tá olhando pro LLM, mas eh como é que eu resolvo um livro cor que eh acessar o vai acessar o LM,

**Thiago Goncalves:** Ah,

**Felipe Dias:** Ah.

**Fonseca:** sabe? Eu acho que a gente tá uma coisa são os agentes autônomos, né? Ali que tem as aplicações, né? que precisa consumir MCP.

**Thiago Goncalves:** sim.

**Fonseca:** Outra coisa são eh colaboradores acreditam que quer acessar o MCPs eh a nível de

  
  

### **00:22:44**

  

**Thiago Goncalves:** Ja.

**Fonseca:** cork, tá? E aí eu tenho o terceiro escopo aqui que é é MCP a níveis externos, ou seja, no caso da Open E ou da ou da Antrop que quer se comunicar com a gente. Eu acho que a gente tem essas três importantes.

**Felipe Dias:** Aham.

**Fonseca:** Talvez a solução não seja a mesma, tá?

**Felipe Dias:** Tá.

**Thiago Goncalves:** É perfeito.

**Felipe Dias:** Eh,

**Thiago Goncalves:** Fine.

**Fonseca:** É,

**Felipe Dias:** o S.

**Fonseca:** eu eu

**Felipe Dias:** Então, acho que é o que o Zão vai falar basicamente, mas você pode falar que além do que a gente definiu de transacional e organizacional, não sei se é isso também. M.

**Fonseca:** é sim, tem essa diferença, mas eu eu na verdade eu acho que tem duas coisas independentes que é bom acho que separar bem, tá? Um AI gateway, ele vai controlar acesso a nível de disponibilidade da Tu, certo? Eu eu posso dizer, esse agente tem acesso a essa ferramenta aqui de buscar person, sim ou não. Certo? O que a gente tá falando aqui a nível de autorização é um nível mais a nível de negócio, que é eu posso ter acesso a chamar aquela API, só que eu tenho uma regra de negócio daquela aplicação que vai me dizer as operações que eu posso fazer dentro dela e vai me dizer se eu tenho acesso a determinados dados de determinados clientes ou não.

  
  

### **00:23:56**

  

**Fonseca:** Tá, de certa forma tem um nível aqui que é overlap, tá? tá? Entre as duas coisas, porque você tem um RBC a nível de aplicação que pode ser equivalente ali ao acesso à tua ou não, mas você tem um acesso a nível de objeto e sempre vai precisar de de lógica no nível da aplicação para você conseguir definir. Então o que eu queria tentar separar é esse ponto de acesso ao não da to. Eu acho que a gente vai variar dependendo do provado, dependendo do contexto, tá? que nem o Auréra comentou no cowork a gente vai fazer de um jeito no para as aplicações nossas vão fazer de outro, mas a autorização do nível da aplicação precisa ser a mesma. E aí que eu quis dizer sobre normalizar, tá? Então o que a gente tá tentando fazer, cara, a essa requisição chega de um jeito na aplicação, que esse jeito determina quais são as permissões que aquele usuário requisitante, independente de quem seja, independente de onde ele tá usando, determina o que que ele deveria ter acesso e a aplicação de um jeito determina se que a resposta é autorizada ou não, tá?

  
  

### **00:25:02**

  

**Fonseca:** E aí você pode ter outras camadas em cima disso, dependendo do meio de entrega.

**Thiago Goncalves:** Tá sentido. Fala aí, Mateus.

**Fonseca:** Boa. Não, acho que só eh corroborando o que o Zanão falou eh e também que Aurélio trouxe, eu acho que são camadas distintas, vão ser soluções invariavelmente diferentes. Não acho que o mesmo MCP que a gente vai ter pro usuário final, eh, ou o MCP Gate, né, que a gente vai ter pro usuário final, vai ser o mesmo MCP das aplicações, até por questão do que a gente já viu de limitação técnica do Cloud FLIR, eh ele inicialmente não foi desenvolvido para isso, não foi pensando em ser MCP de aplicações, muito mais eh o que a gente tá chamando de corporativo, onde o usuário conecta com determinadas aplicações. Não vejo também o Cloud FLIR e não sei alguns anunos sobre isso, mas não vejo o Cloud Flare conectando nas nossas aplicações internas, nos nossos sistemas transacionais. Acho, eu, eu consigo ver alguns cenários para uso corporativo, que é um pouco eh, por exemplo, a gente pode ter algumas aplicações com MCPs mais voltados para suporte, vou dar um exemplo, ou para consulta do ponto de vista analítica que a gente quer expor pra consulta via cloud, tá?

  
  

### **00:26:26**

  

**Fonseca:** E aí eu poderia muito bem expor eles no MCP Gate,

**Felipe Dias:** Aham. Só uma dúvida.

**Fonseca:** tá?

**Felipe Dias:** Eu tava conversando ali com eu e de eu não sei quanto isso prev a a proposta que ele tinha dado era de utilizar a Cloud Clar com um gator de segurança e aí depois numa segunda comandada a gente teria um life lm e outros gat. Eh, faz sentido isso

**Fonseca:** Isso só esse ponto. Isso aí. Acho que eh a gente ia fazer uma experimentação do MCP Gate com a brace,

**Felipe Dias:** A Mhm.

**Fonseca:** né? A gente queria testar o quanto funcionava para descobrir coisas, por exemplo, vai ter que customizar um header, vai ter que fazer alguma alteração do lado da aplicação. Eh, não é uma coisa definitiva, mas ia ser o nosso primeiro experimento de MCP Game para uma camada application on time. Aham. A gente decidiu testar na Grace, mas também não era coisa, né, tipo veredito, sim ou não. Eh, basicamente seria experimentar e testar, ver o que funciona e quais problemas tem.

**Felipe Dias:** Mhm.

**Fonseca:** Ah, até questão de volumetria e disponibilidade, né?

  
  

### **00:27:27**

  

**Fonseca:** É sim. Bom, mas enfim, eu eu ainda acho que a gente tá soluções diferentes. A gente falou hoje também muito no contexto de memória. A gente falou sobre memória como um exemplo, mas o o a gente o que a gente conversou generaliza para os outros também. É, mas mas eu qu eu queria voltar para o problema inicial que seria ele nosso advogado. É. é que talvez um um erro que a gente possa ter cometido é de tentar generalizar demais o tema quando a gente fala de EAI, quando a gente fala de agentes, né? Eh, tentar encontrar uma solução mágica que faça tudo. Eu acho que não vai ter essa solução, não pelo menos. Eh, e e de novo, acho que a estratégia talvez seja o meu elefante colher, como eu gosto de falar, a gente começar com o a gente já tem o MCPG da Cloud Flare. Ele para mim já está 100% funcional quando a gente falar de aplicações corporativas. Temos que expandir ele sim, temos que expandir o MCP da CFLIR, mas de novo, acho que a gente já tem uma definição clara do que MCP de usuário.

  
  

### **00:28:39**

  

**Fonseca:** Eu não divagaria em outras soluções falando de MCP Gateway para essas cenários corporativos. Quando a gente fala de aplicação, isso tá em vias de definir, né? Mas eu vejo que quando a gente fala de light ll, a gente tá super avançado nisso. Ele tem as capacidades e as funcionalidades que a gente precisa. E acho que de novo ainda como guard rail de security, talvez ouso dizer que a gente tem uma a uma responsabilidade compartilhada em cima do LLM e eh poderíamos trazer mais para para viés de security, falando de identidades, a gestão disso que hoje não está, né? Definitivamente não está, certo?

**Felipe Dias:** Hoje dá, tá com AM,

**Fonseca:** Tá sim,

**Felipe Dias:** no caso. Tá com AM.

**Fonseca:** mas aqui é agora está

**Thiago Goncalves:** Ah, não, mas aí é mais a gestão ali de liberar CES e,

**Felipe Dias:** Sim,

**Thiago Goncalves:** né?

**Felipe Dias:** sim.

**Thiago Goncalves:** Mas nada,

**Felipe Dias:** Uhum.

**Thiago Goncalves:** nenhum olhar muito técnico aí do time de não sei exatamente,

**Felipe Dias:** Mas

**Fonseca:** isso.

**Thiago Goncalves:** mas desculpas

**Fonseca:** Isso. Perfeito. Eh, acho que esse é o ponto, Thiago.

  
  

### **00:29:48**

  

**Fonseca:** e aí,

**Thiago Goncalves:** Ah.

**Fonseca:** enfim, a gente começar a investir mais energia nisso, eh, que eu acho que vai conseguir entregar alguma coisa, é mais palpável, como a Aurélio trouxe. Так. Eh, e a gente sair do chão com esse com esse outro tema aqui. Acho que o control tá muito num nível também de de autorização e talvez tem desenvolvimento interno aqui, né? Não só uma solução para resolver tudo por

**Thiago Goncalves:** อ

**Felipe Dias:** Eh, E outra pergunte também tem um road map da Tem um road map da CL Fire também, né?

**Fonseca:** só o hor tem sim. Loren um ponto aqui.

**Felipe Dias:** A, eu não, eu não ouvi ele falando.

**Fonseca:** Não, não é assim, mas eu só queria voltar no ponto. É que assim eh entrou na parte do MCP, só que se a gente não chegar na solução do da da camada de autenticação, autorização, não tem MCP Gate ou na CLIR, não tem Lightm que vai resolver, sabe? E e aí é só queria sair daqui com um plano de quais são os próximos passos relacionados à autorização e autenticação, né?

  
  

### **00:30:49**

  

**Fonseca:** Eu acho que assim, talvez a gente possa dividir em duas fases, que é quando que a gente tem uma definição fechada, olha, essa é a solução, batemos o martelo na solução completa, né? E aí e depois é eh quando que a gente tem uma estratégia de execução, né? Uhum. E e aí pra gente trabalha isso aí independente da da adoção depois, né? Quando que a gente implementa isso e tem pelo menos uma aplicação rodando, né? o novo modelo ancha de porque assim, se a gente não fizer isso aí, qualquer coisa que a gente colocar lá no MCP da CL FL L, gente, sempre vai dar acesso a tudo. Uhum. Ou seja, eu vou sempre estar com risco ele assim de escrita e leitura em qualquer camada. Sim, eu concordo com você e eu eu ia dar uma sugestão nessa linha. Eh, acho que a gente pode marcar um followup dessa reunião para semana que vem e aí eu coordeno junto com Fonsec e o Will pra gente fechar uma proposta pra gente trazer eh, que a gente já tava iniciando anyway. Uhum. sem falar de execução ainda,

  
  

### **00:31:43**

  

**Thiago Goncalves:** Так.

**Fonseca:** só de de Sim, acho que só de estratégia, qual que é a solução e aí depois a gente vê aí tem que ver como é que foi executada. Outro problema.

**Thiago Goncalves:** É, deixa só, deixa só complementar esse ponto aí. Eu eu eu concordo. Vamos voltar aqui porque aí acho que vocês já têm informação suficiente para conseguir trabalhar e pensar nessas nesses caminhos de solução. Mas eu gostei do ponto que o Aurélio trouxe que a gente tem três use cas diferentes e aí talvez nem sempre vão ser as mesmas soluções, tirando essa de autorização e autenticação que talvez seja, mas essa discussão do gato e afins. Então o que que eu vou fazer? Eu vou pegar essa reunião e o contexto que a gente discutiu. Vou montar um resumo aqui desses três e cases pra gente mapear o que que a gente precisa fechar de cada um deles também. E essa eu vou puxar mais 30, 40 minutos antes da da próxima da semana que vem. Aí o foco não vai ser autenticação e autorização, mas mais a gente ter consciência dos pontos que a gente tem abertos aqui pra gente também conseguir construir um plano em cima da das três frentes, olhando, cara, pelo menos mapear, cara, falta isso, isso isso pra gente conseguir o us que é o use case de usuários internos, o case do que Yeah.

  
  

### **00:32:59**

  

**Thiago Goncalves:** É o o de aplicações e case 3 que é openi e e sistemas externos. Pode ser. E aí a gente custa mais 30, 40 minutos essa semana ainda para para deixar isso bem redondo do ponto de vista de quais são esses três cases que a gente tem bem mapeados, claros, requisitos para eles e solução com um honor para cada uma das frentes. Beleza? O bom que a gente tá atrasado, mas o Ricardo tá ali atrás,

**Fonseca:** viagem hoje.

**Thiago Goncalves:** né? com ele já.

**Felipe Dias:** Eu a única coisa que eu ia comentar e Mateus que tem um roadmap da CL também, né? O que que eles vão evoluir ali que eu acho o tá comentado que ele falou para evoluir alguma coisa, não sei o quanto que isso é verdade ou não, tá? Eh, porque de repente a galera traz uma capacidade interessante pra gente.

**Fonseca:** Cara, eu acho que sim, Felipe, mas ainda tenho dúvidas sobre o timeline, assim, eu acho que tem coisas que tão muito pouco maduras ali dentro da cloud flirare, eh, e vai levar um tempo, talvez que a gente não consegue esperar. Então, talvez para futuro, sim, OK, a gente pode revisitar a estratégia, mas de imediato acho que não dá para contar com isso.

**Thiago Goncalves:** Concordo.

**Felipe Dias:** Beleza,

**Fonseca:** Valeu,

**Felipe Dias:** valeu.

**Thiago Goncalves:** Beleza,

**Fonseca:** gente.

**Thiago Goncalves:** pessoal.

**Fonseca:** Pessoal,

**Thiago Goncalves:** Eu fico para estruturar esse documento e compartilhar entre a gente aqui e puxar a discussão.

**Fonseca:** tchau. Boa. Valeu. Tchau. Tchau. Tchau, pessoal. Valeu. Mais. compartilhar

  
  

### **A transcrição foi encerrada após 00:36:01**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
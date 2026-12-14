# ð Anotações  

 15 de jan. de 2026

## Arquitetura: Steering Committee

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com)

Anexos [Arquitetura: Steering Committee](https://www.google.com/calendar/event?eid=dWdhMWpxOGlqdnI3NWhmYXQ2ZTM5Z2tnNXJfMjAyNjAxMTVUMTEwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.2egbnxraj8r8) [Anotações do Gemini (Inglês)](https://docs.google.com/document/d/15I2SUINUciAGGl7T10Sig2YH1hQLwZFQsoZNVbZF81s/edit?usp=meet_tnfm_email) 

  

### Resumo

Ana Lucia e Aurelio Saraiva discutiram a orquestração da jornada e a componentização, com Aurelio Saraiva esclarecendo que o orquestrador foca no fluxo de negócio macro, enquanto Eduardo Maçan levantou questões sobre a granularidade dos componentes, como o endereço. Aurelio Saraiva, Renato Zannon e Eduardo Maçan debateram a distinção entre a orquestração do fluxo de negócio e o fluxo de telas, concordando com a necessidade de um modelo de dependências não-linear para maior flexibilidade e multicanalidade, conforme reforçado por Ana Lucia. Ana Lucia e Eduardo Maçan destacaram a falta de uma visão analítica padrão para a jornada de benefícios, com Aurelio Saraiva informando que a padronização para análise de fluxo de negócio será feita dentro da LAP, e Ana Lucia também levantou a questão do armazenamento de dados para *troubleshooting*, onde Renato Zannon e Aurelio Saraiva concordaram em buscar um meio-termo para visibilidade. Eduardo Costa e Aurelio Saraiva discutiram a evolução da plataforma para prover informações mais resumidas e a importância de padronizar os IDs de referência, usando o ID da LAP como único, o que Eduardo Maçan sugeriu que implica em renomear o serviço para "Application". Por fim, Eduardo Maçan, Aurelio Saraiva, Ana Lucia, Eduardo Costa e Renato Zannon discutiram a métrica para medir o progresso da modernização arquitetural, propondo medir o percentual de transações processadas pela plataforma nova e a criação de métricas auxiliares baseadas em marcos para acompanhar o senso de progresso.

### Detalhes

  - **Orquestração da Jornada e Componentização** Ana Lucia enfatizou a importância da orquestração da jornada e da componentização, onde cada componente, como o de endereço, deve ter suas regras abstraídas da unidade de negócio. Aurelio Saraiva concordou, mas esclareceu que o orquestrador lida com o fluxo de negócio macro e não com fluxos internos de componentes, como biometria ou documentoscopia, que por enquanto devem seguir os processos existentes. Eduardo Maçan levantou a questão da granularidade, usando o endereço como exemplo de algo com regras específicas ([00:01:15](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.58w5x86dvioy)).
  - **Fluxo de Orquestração e Multicanalidade** Eduardo Maçan entendeu que o orquestrador inicia a jornada, e os times especialistas são responsáveis pela jornada específica dentro de um componente, como a documentoscopia, o que permite a multicanalidade. Renato Zannon reforçou que o orquestrador reconhece a conclusão da tarefa, mas o componente é responsável por retomar de onde o usuário parou caso a tarefa não esteja completa ([00:02:07](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.ujy6g71lddqi)). Eduardo Costa sugeriu que a ideia de componentes menores (como endereço e OTP) deveria ser uma parte complementar, pois a orquestração foca nas etapas macro, mas é bom ter esse levantamento para padronizar o que hoje é feito de forma diferente pelas BUs ([00:03:16](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.7j1zmxs64vtc)).
  - **Orquestração de Telas vs. Fluxo de Negócio** Aurelio Saraiva levantou a preocupação de não usar o orquestrador para orquestrar o fluxo de telas no frontend, pois depender dele para saber a próxima tela pode ser custoso e gerar uma experiência ruim devido a possíveis atrasos ([00:04:39](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.dtgq1vk6vr6k)). Ele sugeriu que provavelmente haverá dois tipos de orquestradores: um para o fluxo de negócio (etapas necessárias) e outro, provavelmente no frontend, para o fluxo de tela ([00:05:58](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.hk5h0pgu2qi3)). Renato Zannon apresentou dois *trade-offs* extremos: um orquestrador linear, que simplifica o frontend, mas pode causar problemas de experiência e complexidade entre canais; e um orquestrador que mapeia apenas dependências, dando mais flexibilidade ao frontend para decidir a ordem de exibição, o que facilita a multicanalidade ([00:08:06](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.r7lbyyg13pyx)).
  - **Flexibilidade e Multicanalidade** Aurelio Saraiva apoiou a segunda opção não-linear, pois ela proporciona mais flexibilidade para a multicanalidade, permitindo fluxos diferentes dependendo do canal (Web, WhatsApp, Mobile) e evitando complexidades ao conciliar o fluxo de trabalho de diferentes canais ([00:10:45](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.ev8wr0pvwiy4)). Renato Zannon adicionou que este modelo de dependências é mais estável e que a tomada de decisão no frontend não precisaria ser chamada de "orquestração" para evitar confusão ([00:11:44](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.6qo9dql653t6)). Ana Lucia ressaltou que a jornada precisa ser não linear e se comportar de forma diferente com base no canal e no perfil do cliente ([00:14:17](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.mkf5zp2u0072)).
  - **Visão Analítica da Jornada** Ana Lucia destacou a falta de uma visão analítica padrão e um ponto de dor na jornada de benefícios. Ela defendeu a necessidade de uma solução analítica para acompanhar o que está acontecendo com o cliente na jornada, que deve ser parte da plataforma do orquestrador ([00:14:17](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.mkf5zp2u0072)). Eduardo Maçan concordou, vendo a necessidade de flexibilidade para análises de negócio e customização de pesos para a decisão do próximo passo ([00:15:32](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.m5ebp8xaqafz)). Aurelio Saraiva informou que a padronização para análise de fluxo de negócio (etapas) será feita dentro da LAP, permitindo a criação de uma *timeline* padronizada para qualquer produto ([00:16:48](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.wgiyk24y58wc)).
  - **Armazenamento de Dados e Troubleshooting** Ana Lucia trouxe o problema de armazenamento de dados, destacando o extremo de replicar todos os dados dos componentes (ruim) e o extremo de guardar apenas o ID (que dificulta a análise de bugs e o *troubleshooting*). Ela sugeriu encontrar um meio-termo, guardando o ID e o retorno principal, como "aprovado, rejeitado", mas não os detalhes internos da plataforma ([00:17:50](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.odal428h969u)). Renato Zannon e Aurelio Saraiva concordaram que a falta de visibilidade é um problema de plataformas, citando o exemplo do BSP Contracts ([00:18:59](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.744o7sl4yz3s)). Renato Zannon diferenciou o problema de *troubleshooting* (transparência de plataformas, APIs, cockpits) do problema de performance (replicação de dados) ([00:20:56](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.50ugi6rcxm2t)).
  - **Evolução da Plataforma e Padronização de IDs** Eduardo Costa concordou que a plataforma precisa prover informações mais resumidas e de fácil acesso, e que o time de dados está construindo produtos de dados para abstrair a complexidade das BUs acessarem os dados da plataforma ([00:22:12](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.e7ixuqoh0yk8)). Aurelio Saraiva mencionou que o problema do BSP Contracts será resolvido, dando visibilidade à BU sem que ela precise armazenar dados. Ele também destacou a importância de padronizar os IDs de referência, usando o ID da Long Application (LAP) como o ID único para amarrar tudo o que aconteceu em uma jornada e facilitar o *troubleshooting* ([00:24:58](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.p06qyijgmalr)). Eduardo Maçan notou que isso é um argumento para usar a LAP para todos os produtos, incluindo *insurance*, o que implicaria em renomear o serviço para "Application" ([00:27:03](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.asnjmve1lt3d)).
  - **Métrica de Progresso da Modernização Arquitetural** Eduardo Maçan levantou a sugestão de Ricardo para acompanhar o avanço da modernização de arquitetura pelo percentual de ações servidas pelas novas arquiteturas ([00:28:14](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.h6gyf8ms2sl8)). Aurelio Saraiva propôs medir o percentual de transações a nível de negócio, como solicitações de empréstimo, que estão sendo processadas pela plataforma nova versus a antiga, com o objetivo de migrar o mais rápido possível e descontinuar as plataformas antigas ([00:29:36](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.budill3c3j7r)). Ana Lucia e Eduardo Costa concordaram que essa abordagem de migrar a jornada por completo (*slice cake*) é mais simples, embora o progresso possa parecer mais lento, subindo em blocos ([00:32:44](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.u1upu2jp3ljc)). Renato Zannon alertou que essa métrica não dá uma sensação de progresso até a virada de chave. Eduardo Maçan e Ana Lucia concluíram que será necessário criar métricas auxiliares baseadas em marcos para acompanhar o senso de progresso durante a fase de construção dos componentes ([00:36:03](https://docs.google.com/document/d/1z3yCmjqjh3dX7lh5Qy6Dv0XHKmnJZbjN5Tr6vd_IwhU/edit?ouid=108913238464406425154#heading=h.lexrzusilrgc)).

### Próximas etapas sugeridas

  - Eduardo Costa irá colocar os componentes menores (como endereço e login de OTP) em uma sessão complementar para que o grupo possa referenciar o assunto, mantendo o foco da orquestração no alto nível.
  - Ana Lucia irá definir o que armazenar e o que não armazenar no retorno das plataformas, buscando um meio-termo entre replicar tudo e guardar apenas o ID.
  - Renato Zannon irá explorar a ideia de ter agentes de trouble shooting na frente de redução de catelor.
  - Ana Lucia e Aurelio Saraiva irão listar e revisar os complementos de arquitetura no canal para dar uma visão para o Ricardo, incluindo o que foi discutido na terça-feira.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=mPFIY8Cgeu6Fhb7DXvd5DxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 15 de jan. de 2026

## Arquitetura: Steering Committee - Transcrição

### 00:00:00

   
**Ana Lucia:** importante da orquestração da jornada, que são os componentes que a gente tá falando ali que vai ter agora os  
**Eduardo Maçan:** Ja.  
**Ana Lucia:** microfrontins, etc. e tudo mais. Então, que cada componente dentro do seu domínio eh tem em si as suas regras ali eh abstraídas da unidade de negócio, né? Então, por exemplo, a gente vai ter um componente de endereço. Você não vai mais cada bu ter sua tela de endereço, vai ser um componente e toda a validação, salva a versão e etc, vai tá controlado dentro desse componente, né? Não sei.  
**Aurelio Saraiva:** Eh, isso, eh, só que isso é um ponto importante, inclusive, pra gente deixar claro na orquestação, tá? A orquestação ela resolve fluxo de negócio, mas ela não vai resolver fluxo dentro do componente de de de endereço, dentro do componente de biometria. Por exemplo, ali dentro eu tenho um workflow também, tá? Eu tenho workflow de regra de negócio, se de decisões, né, eh, de caminhos. O orquestrador não foi pensado para esses cenários aí, tá? Esses cenários aí é por enquanto, eh, segue o que os times têm hoje aí, tá? A gente não tem solução para padronizar isso aí ainda, tá?  
   
 

### 00:01:15

   
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** A gente tá olhando muito fluxo de negócio aqui,  
**Eduardo Maçan:** eu acho que é,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** eu acho que eh é a questão da granularidade, né? Eu não sei aqui como é que a gente trata isso, né? Endereço como um se ele é um componente à parte com regra assim, se a gente tem tantas regras ou alguma coisa ou se ele é a parte de alguma coisa maior ali e essa coisa maior é o componente, né? Não sei em que  
**Aurelio Saraiva:** Eh, é que o endereço aqui o endereço o endereço é um caso bem ruim,  
**Eduardo Maçan:** situações  
**Aurelio Saraiva:** né, assim, de orquestação, mas assim, se eu pegar biometria ou documentoscopia onde eu tenho fluxo,  
**Eduardo Maçan:** aí. Não, pois é.  
**Aurelio Saraiva:** eu tenho validação def, validação de documento, verificação de dados, verificar CPF, bato com o nome da pessoa. Eu tenho uma série de outras regras aí.  
**Ana Lucia:** Não sub o negócio do endereço, porque até hoje cada um catucepe de um jeito diferente, não acredita.  
**Aurelio Saraiva:** Ah, não é é que é que hoje a gente não tem política, não tem um monte de coisa, nada relacionado a isso, né?  
   
 

### 00:02:07

   
**Aurelio Saraiva:** Então não tenho não tem exemplos claros na minha cabeça de orquestação, mas documento documento tá mais claro. O CR, validação, nome, verificar, data de validade, tudo isso aí, né? Então tá mais claro concreto,  
**Eduardo Maçan:** Então agora o meu entendimento é,  
**Aurelio Saraiva:** né? A a workflow disso, né?  
**Eduardo Maçan:** e vamos ver se se é o mesmo de vocês, que a gente tá falando de o orquestrador iniciar essa jornada. Agora, a jornada da documentoscopia é o time responsável ali que é especialista nisso, que pensa como fazer isso na na web, na app, sei lá, no WhatsApp. E aí a gente tem essa questão da multicanalidade através dessa, porque eventualmente se o o usuário começou um passo numa num canal e ele mandou documentos pelo WhatsApp, de alguma maneira, idealmente a gente deveria ser capaz de completar aquela fase e o orquestrador passaria pra próxima.  
**Renato Zannon:** Sim. Eh, se ele completou a tarefa, o orquestrador ele reconhece. Agora, se ele não completou a tarefa completa, imagina, sei lá, você tinha que subir quatro documentos, só subiu dois. Eh, você retomar de onde você parou, né?  
   
 

### 00:03:16

   
**Renato Zannon:** Você só ser requisitado por mais dois e não os quatro de novo. Isso é responsabilidade do componente de documentos.  
**Eduardo Costa:** É,  
**Eduardo Maçan:** G  
**Aurelio Saraiva:** Sì.  
**Eduardo Costa:** talvez a gente possa deixar a ideia desses componentes menores em uma, eh, uma parte complementar, sabe? Dado que no conceito de orquestração a ideia é olhar mais alto nível, as etapas macros e tudo mais, mas talvez se surgir alguma pergunta sobre a gente pode referenciar. Eh, e mesmo que não surja, acho que é bom a gente ter esse levantamento sobre que tipos de componentes menores a gente quer prover, né? Então, eh, acho que na mesma ideia ali de a hora de captar endereço, cada um faz de um jeito. Hoje, na hora de constar dados de veículo por placa, também são implementações totalmente diferentes que a gente tem. Então, tem a parte do login de OTP que a gente fez em benefícios e dá para extrair para de plataforma. Então, acho que a gente pode colocar numa sessão assim, sabe, de de componentes menores.  
**Ana Lucia:** Sim. E agora além dando spoiler aqui já pro tudo relacionado ao a gente também vai componentizar, né? Então,  
**Aurelio Saraiva:** Sì,  
**Eduardo Maçan:** E lá na Globo a gente  
**Aurelio Saraiva:** sì.  
**Ana Lucia:** Chama uma mele, avisa para ele que agora sai.  
   
 

### 00:04:39

   
**Eduardo Maçan:** tinha  
**Renato Zannon:** Tava falando disso com Aurélio ontem. A é a vingança do italiano. M.  
**Aurelio Saraiva:** Italiana,  
**Eduardo Maçan:** pode chamar de vendeta.  
**Aurelio Saraiva:** tá. Acho que uma outra coisa que talvez tenha que deixar claro também assim, é um ponto que eu tava discutindo muito com os alô lá no ano passado, incluindo no orquestrador, tá? Eh, onde o orquestrador eh a gente não deveria talvez colocar orquestração de telas, sabe? Eh, fluxo de tela.  
**Eduardo Maçan:** Sim.  
**Aurelio Saraiva:** Então, assim, ah, eh, toda vez que o front end, ah, passou pelo login, qual que é a próxima etapa? Eu pergunto pro orquestrador, ah, a próxima etapa é, sei lá, componente de biometria, agora o componente de documentoscopia, agora, documente de endereço, né? Eh, frontend depender desse do orquestrador para saber qual que é a próxima etapa em termos de tarefas do usuário, eh, pode ser custoso e e criar uma experiência ruim pro cliente, né? Por quê? Porque eu vou ter que sempre dar um delay para poder avançar pra próxima tala.  
   
 

### 00:05:58

   
**Aurelio Saraiva:** a tela, né? Então, eh, a gente tava pensando que assim vai acabar tendo dois tipos de orquestrador, tá? Acho que esse é um ponto importante. A gente vai ter o orquestrador que vai orquestrar o fluxo do negócio, vai dizer quais são as etapas que precisa, precisa de documentoscopia, precisa de biometria, blá blá blá, né? Eh, mas o fluxo de tela muito provavelmente ficaria no frontend onde a orquestação estava ficando. Agora a gente teria que pensar por perfil, né? se a gente quer inverter, né, como é que a gente faria? Ah, eu quero chamar biometria primeiro, documentoscopia primeiro, fazer um teste AB, como é que funcionar isso aí? Mas eh esse é um ponto que não tá 100% claro ainda, tá? Eh, esse fluxo de de tellers, tá? Como que a gente vai resolver, porque vai acabar tendo uma parte em cada canto,  
**Eduardo Maçan:** Pera aí, deixa eu ver, deixa eu ver se eu entendi aqui,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** porque uma coisa sim é são esses passos, sei lá, chamar do mentoscopia, chamar o que que for necessário.  
   
 

### 00:06:58

   
**Eduardo Maçan:** Ah, tá. tá dizendo, por exemplo, se o usuário chega legado, deslogado, ele precisa fazer Eh  
**Aurelio Saraiva:** Não, qualquer coisa assim,  
**Eduardo Maçan:** Ah.  
**Aurelio Saraiva:** eu finalizei, finalizei a etapa de documentoscopia, né? Aí eu vou perguntar pro orquestrador, orquestrador, qual que é a próxima tela que eu deveria mostrar? Sabe, se eu tiver que perguntar pro orquestrador qual que é a próxima tela de frontend que eu tenho que mostrar, né? Eu vou causar um delay ali na na interface do usuário, né? Eh, porque às vezes talvez eu precise de algum processamento, alguma informação adicional, né? Ou às vezes tô com uma sobrecarga na rede e eu vou gerar uma uma péssima experiência pro cliente, né? Eu vou deixar a interface não fluída, né? Então, eh, não sei, eh, talvez seja mais fácil, eh, a gente perguntar para orquestrador quais são as etapas de usuários que, eh, que o que a gente precisa pedir em vez de perguntar qual que é a ordem que as etapas deveriam ocorrer, né? Não sei. É um ponto que não tá muito tá 100% fechado ainda, tá?  
   
 

### 00:08:06

   
**Eduardo Maçan:** Entendi.  
**Renato Zannon:** Pô, eh, eu acho que tem uma escolha aqui que a gente pode fazer que são entre dois tradeoffs, tá? Um, esse ponto que o Auréli tava comentando de vamos pro extremo, vamos pensar que o que eu tenho a gente tem um orquestrador totalmente linear no sentido de que eu sempre só tenho uma coisa que tá acontecendo ao mesmo tempo por usuário. Eh, e aí eu mapeio isso quase um para um com componentes do meu front. tá? Eh, do meu front, do meu WhatsApp, etc. Com isso, eu caio talvez esse problema que o comentou, só que eu consigo deixar meu front change um pouco mais burro, certo? Meu front change não faz ideia do que vai acontecer daqui paraa frente. Ele só sempre faz um fet no orquestrador para saber que que ele tem que fazer agora. Eh, e aí eu não tenho total flexibilidade de mudar a ordem das coisas no meu orquestrador e o frontend reage sem problema nenhum. tericionais, etc. Eu acho que o principal problema aí é essa questão da experiência potencialmente estranha que o Aurélio comentou e talvez mais complexidade entre canais diferentes. Não sei ainda tô tô especulando. Eh, um outro extremo seria eu falar que meu orquestrador ele não é linear e ele mapeia dependências entre as coisas só.  
   
 

### 00:09:30

   
**Renato Zannon:** Então, por exemplo, se eu tenho uma tarefa que é, sei lá, tarefa de subir documentos, depois dele subir documento, ele pode ou ir para laudo ou fazer assinatura, ou isso ou aquilo ou aquilo ou outro.  
**Aurelio Saraiva:** Ah.  
**Renato Zannon:** para mim, do ponto de vista de negócio, meio tanto faz, eu poderia abrir, sei lá, quatro ou cinco tarefas ao mesmo tempo pro usuário. O meu front end vai pegar essas quatro, cinco tarefas e ele, do ponto de vista de experiência, decide que ele mostra pro usuário primeiro. E aí eu posso ter um front web que decide uma coisa, um front que decide outra, só que essas coisas são independentes entre si e eu posso completar essas tarefas em qualquer ordem. oestrador continua tendo estado completo. Então são são dois extremos. Esse segundo alternativa é mais complexo do frontend, dá talvez menos centralidade na tomada de decisão, porque eu tenho que talvez olhar o código do frontend para saber como de fato as coisas vão ser executadas. Mas por outro lado, eu tenho uma tomada de decisão mais local e tenho talvez mais oportunidade de dar uma experiência mais fluida pro usuário. Eh, eu acho que a gente tem que meio que decidir em que ponto do do espectro que a gente tá  
**Aurelio Saraiva:** É, é até para rapidinho,  
**Renato Zannon:** assim.  
   
 

### 00:10:45

   
**Aurelio Saraiva:** né? L amor. Eh, até porque, eh, a segunda a segunda opção,  
**Eduardo Maçan:** Oh.  
**Aurelio Saraiva:** né, eh, ela ela traz mais flexibilidade pra gente ter multicanalidade, sabe por quê? Porque eu tenho um fluxo de negócio, né? Eh, como eu tô orquestrando isso na na frente com usuário, depende do do canal, né? Se for na web, eu posso ser de um jeito, for no WhatsApp, é de outro, se for no mobile, vai ser de outro. Agora, quando eu tô olhando lá pro para um fluxo linear, né, com tudo amarrado no orquestrador, qual que é a próxima tela, né? Eh, quando eu for pro paraa web, é uma coisa, mas quando eu for para WhatsApp é diferente. Já já não é mais a mesma coisa. Eu posso querer trabalhar um fluxo diferente no WhatsApp. Olha, eu vou chamar agora biometria primeiro em vez de documentoscopia, né, em relação ao web. Ou na em em Mobo, eu não vou chamar nem documentoscopia, nem biometria. Vou simplesmente pular a etapa direto ali, porque eu tenho outros conceitos.  
   
 

### 00:11:44

   
**Aurelio Saraiva:** Eh, e aí acaba que no primeiro caso acaba dificultando um pouco, né? Olha só, eu comecei o fluxo na web, depois eu fui pro WhatsApp e depois eu fui pro para o Mobo. Só que aí agora como é que eu junto todo o workflow, né? sendo que às vezes eu fui pro web, né, completei uma etapa que é a terceira etapa do do fluxo de de mobo. Aí como é que eu volto paraa etapa anterior para completar as as duas etapas que não existiam no fluxo web? Então assim, aumenta um pouco mais a complexidade em termos de canais aqui, né?  
**Renato Zannon:** E só para completar de passar para Lu, finalmente, eh, eu acho que esse modelo mandano de tendências, ele é mais estável, que nem o Auréli comentou, porque a gente faz essa multicanalidade sem ter que se preocupar com uma complexidade gigantesca no orquestrador, mas a consequência disso é que a gente tem uma tomada de decisão, que aí eu acho que a gente pode escolher não chamar de orquestração para evitar a confusão, mas a gente tem uma tomada de decisão nos frontiers diretamente. né, entre o que mostrar primeiro pro usuário M.  
**Eduardo Maçan:** Pois é. Vai, Anela, depois eu comento.  
   
 

### 00:12:50

   
**Aurelio Saraiva:** Ok.  
**Eduardo Maçan:** Não, eu ia falar assim, o que vocês estavam falando, eu tava pensando aqui, né, que a gente provavelmente vai ter que ter uma coisa eh que eh recebe o input do usuário, renderiza a próxima ação para para ele e consulta internamente, seja lá o nosso orquestrador ou o quê, para poder para poder fazer isso, né? Porque no final das contas, não é, o que faz andar o o a orquestração é o input do usuário, não é um um push do orquestrador. E na maioria das da dos casos aqui, talvez seja um push do orquestrador se for assim eh eh operador, telefone pro usuário. Aí poderia ser, mas em geral é o é o usuário que tá colocando isso, né? Então, se o usuário começou pela web e depois ele vai pela pela app, essa camada intermediária deveria ser capaz de pegar o estado e de alguma maneira se resolver ali para qual que é o próximo passo que faz sentido naquele canal. Então, parece que a gente tem ali algumas coisas por canal, alguma inteligência também nessa no exibir e receber e repassar para dentro os os inputs do operador. Interessante. Depois começar a rabiscar algumas coisas. Quer dizer, eu preciso ver o rabisco lá, o desenho Miro do Aurélio, que eu não olhei até hoje com atenção ainda.  
   
 

### 00:14:17

   
**Aurelio Saraiva:** Alô. Fala. Acho que a gente te corta de novo.  
**Ana Lucia:** Não, eu escrevi ali sobre isso.  
**Aurelio Saraiva:** Desculpa.  
**Ana Lucia:** Acho que se a gente levar a opção é só esperar para apanhar mesmo. A gente tem que ter uma jornada não linear e que se comporta diferente, dependendo do canal e do perfil do cliente. Esse que é o ponto. O o outro ponto que eu ia falar que na jornada ali de benefícios é um ponto de dor, é um pouco até hoje, na verdade, é a visão analítica disso tudo que tá acontecendo. Eh, e aí visão analítica, eu vou colocar um parênteses. Quando digo visão analítica, não tô falando só da área de negócio. A gente e a área de negócio ter completa ciência do que tá  
**Aurelio Saraiva:** Так.  
**Ana Lucia:** acontecendo com o cliente na jornada. Quanto mais hoje com o fluxo do jeito que é, já não é bom, é muito ruim o que a gente tem. Então, e eu acho que não adianta a gente eh plataformizar o orquestrador e junto disso já não vira uma solução dessa solução analítica de como a gente vai acompanhar isso. Acho que não, a gente não pode abrir a licença poética de cada um, tirar a visualização em dados disso, da forma como achar, sabe?  
   
 

### 00:15:32

   
**Ana Lucia:** A gente tem que junto disso ter uma um produto padrão dentro dessa plataforma que é como a gente vai extrair a  
**Eduardo Maçan:** É,  
**Ana Lucia:** visão analítica dessa jornada.  
**Eduardo Maçan:** e eu tava pensando uma coisa não eh alinhada com o que você tava falando, mas assim, talvez em outro aspecto, que é que, sei lá, a gente vai querer vai ter gente querendo analisar essas jornadas e saber, pô, se eu pedir o endereço antes e a foto do usuário depois, tenho mais drop no no fluxo. Eh, ah, vamos forçar para que seja sempre tal coisa. Depois e essa flexibilidade tanto de análise quanto de de repente algum uma customização de pesos eh na hora da decisão de qual vai ser o próximo passo, provavelmente vai ser requerida por por pessoas de de negócio e de marketing, né?  
**Aurelio Saraiva:** Tá? É, essa questão de do do fluxo de negócio, o que que tá acontecendo na web, tanto na web quanto internamente rodando ali, tá? Eh, eu tive uma conversa com os times de dados ali assim que lá o a frente de Data Domin ali que tá com a com a Dani, né? Tá. Eh, e a gente meio que alinhou que a gente vai padronizar isso aí tudo dentro da LAP, tá?  
   
 

### 00:16:48

   
**Aurelio Saraiva:** Então, isso tudo vai est dentro da step da Láp. Então, é eh tudo que acontecer no fluxo web, tá? Eh, qual que é a etapa de a etapa de documentoscopia, quando que ela foi finalizada, qual que é a etapa de geometria, quando que ela foi finalizada, né? Eh, tudo isso aí a gente vai centralizar isso dentro da LAP, né? E a partir da Lap eles vão conseguir criar uma timeline padronizada para qualquer produto, tá? Eh, sobre a jornada é de um detalhe, não, não é um detalhe. Por exemplo, se eu quiser saber quantas pessoas clicaram no botão XPTO, né, eu preciso de outro tipo de estrutura. Não é isso que vai resolver. Aqui eu tô olhando mais fluxo de negócio. Se eu quiser analisar o funil ou as etapas, né, a gente vai conseguir isso de forma padronizada, né, nos produtos aí. E aí é eh que é o mesma que o orquestrador vai se conectar. Eh, basicamente a parte de step da da Long Application é o que vai fazer a cola de todo, né, para gerar os relatórios, né, e ser a fonte da verdade do que aconteceu e do que precisa se acontecer.  
   
 

### 00:17:50

   
**Ana Lucia:** Tem uma segunda camada que aí eu que hoje também eu vejo que a gente ainda não tem um padrão determinado, que é como lhe dar o como lidar e o que armazenar e o que não armazenar no retorno das plataformas. Aqui nesse sentido, falando ainda de orquestração, fluxo da jornada, etc. Eu vejo que a gente tem um pêndulo,  
**Eduardo Maçan:** M.  
**Ana Lucia:** a gente já teve um extremo onde a gente replicava tudo que os componentes das plataformas traziam e isso é ruim. E a gente foi para um outro pêndulo que é eu só guardo o ID. Só que aí na hora que eu preciso saber o que aconteceu com aquele cliente naquela etapa na plataforma  
**Eduardo Maçan:** M.  
**Ana Lucia:** X, hoje é um parto na montanha para chegar no que aconteceu, sabe? Não sei ainda qual que é a solução.  
**Aurelio Saraiva:** Угуm.  
**Ana Lucia:** Não sei se a gente foi para um lado, pro outro, a gente tem que encontrar o meio desse pêndulo. Seria, por exemplo, cara, eu vou guardar o ID e eu vou guardar o retorno principal. No caso de política, por exemplo, aprovado, rejeitado, Greyzone. Agora eu não tenho que saber aqui porque foi reprovada. Isso é um detalhe da plataforma, porque foi reprovado, né?  
   
 

### 00:18:59

   
**Ana Lucia:** Mas e eu sinto que isso é uma definição também que a gente vai precisar fazer. M.  
**Renato Zannon:** Lu, mas você diz que essa dor que você tá trazendo é do ponto de vista de desenvolvimento ou você fala para análise?  
**Ana Lucia:** para analisar o que tá. Dá um bug em produção, tem um problema.  
**Eduardo Maçan:** Вот.  
**Renato Zannon:** Uhum.  
**Ana Lucia:** A gente tem agenda de métricas na em benefícios todo dia. Todo dia a gente olha o que tá acontecendo no funil, na jornada. Aí chega aqui, que que tá acontecendo aqui? p\*\*\*, pera aí, vou levar 3 horas para analisar o que tá acontecendo, porque minimamente,  
**Renato Zannon:** Então,  
**Ana Lucia:** sabe?  
**Renato Zannon:** mas é é que eu é pode falar  
**Ana Lucia:** M.  
**Aurelio Saraiva:** É, vou vou dar um exemplo. Ah, assim, não, vou dar vou dar um exemplo só para deixar concreto assim do do problema que An Lucitou, tá? Lá em benefício, né? A gente eh vou pegar o fluxo de geração de contrato, tá? estrud gera a partir do contrato. Eh, eu gero contrato, mando paraa BSP, gero. Só que dentro da estrutura de BSP, né, ocorre um monte de processos, um monte de etapas, né, que a gente não sabe o que aconteceu.  
   
 

### 00:19:56

   
**Aurelio Saraiva:** Não sei quando o contrato foi assinado, eu não sei quando o cliente foi pago, se foi feito a alienação do, no caso, da, da garantia, né, se já foi feito onbarding, tudo isso tá lá dentro lá. Ou seja, só que é um fluxo, né, de etapas que ele ainda faz parte da jornada do cliente ainda,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** sabe? Só que do lado de benefício eu tenho só o adir contrato, só que dentro da da estrutura de benefício, se eu quiser olhar aqui o status do que aconteceu ali, né, se tá parado em pegamento ou se tá parado em investoria, eu não sei, sabe? Eu tenho que olhar e analisar, pegar e sedir lá em BSP para descobrir isso aí, sabe? Então esse é um um exemplo aí que tem rolado, tem participado de algumas discussões sobre isso aí, né? Deve ter outros aí que eu não não tomam por dentro, tá? Eh, só para trazer esse exemplo  
**Renato Zannon:** Não,  
**Aurelio Saraiva:** aí.  
**Renato Zannon:** só só comentando assim de tipo impressões sobre esse problema, porque eh eu quis distinguir porque quando a gente fala disso, acho que a gente mistura dois problemas diferentes.  
   
 

### 00:20:56

   
**Renato Zannon:** Eh, um deles é esse problema de análise eh e trabut em entender o que tá acontecendo. Outro problema de performance, performance e autonomia do time desenvolvimento. para falar de de análise, assim, para mim, isso é uma coisa de transparência das plataformas, tanto do ponto de vista de API, de cockpits, de de enfim, ter formas fáceis de cara, me dar o ID, o plug em algum lugar muito fácil que diz tudo que aconteceu, se é do ponto de vista de trouble shooting barra análise, assim, ou então em em banco de dados, ter cara réplicas, produtos de dados prontos, que cara com um ID eu descubro toda a capivara do que aconteceu de um jeito muito fácil, Não pode ser grande trabal trabalho fazer isso se a gente quer colocar uso de plataforma como base da empresa. Então acho que tenho que trabalhar nesse sentido assim de transparência de de facilidade de trouble shooting. Aí tem outra discussão que é sobre replicação do ponto de vista de performance. Cara, eu sempre preciso do nome do cliente, não quero ficar batendo em persono muito frequente, tá piorando minha performance. Tá bom, posso fazer uma réplica read aqui que eu atualizo via eventos, etc. Mas é, eu eu me proparia a gente fazer isso só pensando numa análise posterior, sabe?  
   
 

### 00:22:12

   
**Renato Zannon:** Porque aí eu acho que pode complicar os produtos das dos o o software dos produtos de um jeito que a gente não precisaria se a gente investisse que as plataformas desse essa informação de um jeito mais fácil.  
**Eduardo Costa:** É, eu concordo que no geral acho que o que precisa melhorar até olhando para esses casos é do lado de plataforma, né? Então, por exemplo, nesse caso aí do BSP Contracts, deveria ter alguma PI que dasse, tivesse esse detalhamento ou até mesmo, sei lá, em políticas ter alguma estrutura que seja fácil de saber tudo o que aconteceu. Então, acho que dado as dores que chegam a partir das BUUS, acho que mapear como que a plataforma pode prover a informação mais bem resumida, mais fácil de acesso. Eu gosto dessa ideia das Bus não terem os dados armazenados, referenciar por ID, a não ser casos muito específicos que afetem performance. Eh, e do ponto de vista analítico, um trabalho que o time de dados tá fazendo, né, na construção de produtos de dados, é também construir essa abstração para que as BUUS não tenham o que se preocupar, putz, qual é a base, qual que é a tabela de plataforma que obtém esse dado e aí se amanhã mudar algo em plataforma quebra a visão das BUUS, né? Então, do lado analítico, eles vão ter esses produtos de dados que eles vão ser meio que intermediadores, né?  
   
 

### 00:23:34

   
**Eduardo Costa:** Então, eles estão fazendo esse trabalho em relação a produtos de crédito, por exemplo. E e aí, beleza, é como se fosse uma view, né? A BU acessa essa Vi que não vai ser alterada e a partir disso passa a ser um trabalho do time de dados com plataforma para manter isso atualizado, etc e tudo mais. Então, eh, acho que acho que esse pode ser um caminho e inclusive nas, nas discussões que estavam rolando de autoe equity e adoção de BSP Contracts, eles estavam falando exatamente sobre isso, de que BSP Contracts precisava dar visibilidade maior em relação aos passos que estavam sendo feitos, porque do lado da BO a gente precisava dar essa visão ali até pro usuário, né? Então, eh, acho que é isso, é é mapear esses pontos e evoluir plataforma. E e no passado as BU sempre passaram a armazenar dados internos por não ter uma estrutura madura em plataforma. Tipo, até na parte de crédito assim era muito muito confuso você conseguir extrair dados. Hoje em dia tá muito mais maduro e de fato hoje em dia não precisa replicar esses dados do lado da das beus. Então acho que hoje a gente tá bem mais maduro assim em relação a vários pontos da plataforma. Então só que ao mesmo tempo tem muita implementação da BU que é mais antiga, né? Então agora que a gente vai refazer muita coisa, acho que tem que ter essa prioridade mesmo de não só replicar se for por um fator de performance, senão acho que não seria necessário.  
   
 

### 00:24:58

   
**Eduardo Costa:** No.  
**Aurelio Saraiva:** É o na BSP ali a gente vai resolver esse ponto aí já, né? Então a gente do dos estados que acontece ali, né? A gente vai conseguir dar visibilidade paraa BU, né? Sem que ela precise armazenar isso do lado dela já, né? Eh, já tem uma piada até tive uma conversa com o Manuel ontem que eu tinha eh que a gente tinha desenhado algumas soluções durante o Iperson de dezembro, né? Eh, mas já tá em marcha essa essa solução já, tá? Eh, e aí o o que o aluno comentou ali, né, sobre padronizar o trble show para mapear as coisas ali, né, eu acho que isso vai muito na linha ali, inclusive aí do que a gente vinha conversando, que é padronizar os IDs de referência, né? Então assim, a ali consignado a gente até vai o Renato, outro Renato, né, tá ali para padronizar, né, para usar o ID da Lapência em tudo que existe, por exemplo, né, relacionado à documentoscopia, a biometria, a execução de política, a execução de price, a execução de qualquer coisa, né? Por quê, né?  
   
 

### 00:26:03

   
**Aurelio Saraiva:** Porque a partir do ID da Lap, né, eu consigo eh consultar tudo que aconteceu sobre aquela jornada, sabe? É o meu adi único, né? Não importa se eu tenho que bater em 10 IP diferentes para conseguir as coisas. O ponto é, eu tenho um ID único, né, que me permite eh consultar, né, e hoje, né, eh acaba que é meio que aberto, né, a os produtos botam o que eles quiserem, né? Quando eu vou fazer documentoscopia, eu posso botar o ID da Lap. Quando eu vou fazer e trust, eu posso usar o ID do, sei lá, lead ID. Se eu vou fazer outra coisa, eu mando person ID. Aí eu viro uma bagunça de ID de referência que eu não consigo cruzar para saber que tudo faz parte da mesma transação, né? Eh, então assim, a gente tem que ser um pouco mais restritivo, né? Talvez qual que é o ID de referência que a gente vai usar para amarrar toda a ponta, amarrar tudo, né? Tudo que aconteceu sobre aquela proposta, né? Para que a gente consiga realmente ter essa facilidade de fazer tropo shot, né?  
   
 

### 00:27:03

   
**Aurelio Saraiva:** Se precisar, né?  
**Eduardo Maçan:** E isso é um argumento também a favor de usar a LAP para tudo, inclusive insurance, né? Porque se a gente tá querendo padronizar tudo usando um ID de transação da LAP, então a gente deveria ter esse ID em tudo ou a gente vai ter lugares em que a gente vai estar usando outras referências.  
**Aurelio Saraiva:** É o o da o da o da o da Lap Pranchon.  
**Eduardo Maçan:** Eu Угу.  
**Aurelio Saraiva:** Eu tive uma conversa com com o Jonathan e eh provavelmente sim. E aí teria que rolar um rename do do serviço de da Long Application assim, sabe? Pra gente estruturar e suportar seguros também ali,  
**Eduardo Maçan:** Hum.  
**Aurelio Saraiva:** né? Mas eu acho que seria um caminho aí.  
**Eduardo Maçan:** Vir vira application.  
**Aurelio Saraiva:** Vira aplication só.  
**Eduardo Maçan:** Eh, e eu levantei a mão para perguntar para perguntar uma coisa que muda de assunto,  
**Aurelio Saraiva:** Oh.  
**Eduardo Maçan:** então fala aí não, depois eu volto.  
**Renato Zannon:** Não, eu só ia fazer um comentário super rápido que também sobre outro assunto, mas só para fazer um gancho, que é nesse tema de trouble shooting. Eh, uma ideia que eu tenho de puxar dentro da frente ali de redução de catelor é explorar como que a gente pode ter agentes de trouble shooting.  
   
 

### 00:28:14

   
**Renato Zannon:** Então, por exemplo, me diz tudo que aconteceu com essa lap, tá beleza? Tem que bater em 10 AP descobrir isso, tá bom? Pelo menos eu tenho um cara que faz isso para mim e me resume, sabe? Então, ter essa frente aí, acho que pode ajudar bastante nisso também, né? E diminui pressão de desenvolvimento de ficar criando eh interfaceinhas de backofice e tal.  
**Eduardo Maçan:** A pergunta que eu ia fazer era o seguinte. O Ricardo sugeriu como KI pra gente acompanhar o avanço da do nosso esforço de modernização de arquitetura, o percentual de ações que estão sendo servidas pelas novas arquiteturas. Então assim, quanto mais coisas eh o usuário fizer e que interagem com a nova arquitetura, mais a gente avançou nesse processo,  
**Aurelio Saraiva:** F.  
**Eduardo Maçan:** isso seria uma métrica ao longo do ano, né, que a gente deveria maximizar, né, com mais renovação de arquitetura e fazendo o transbordo dessas coisas para essa nova arquitetura. A minha dúvida é como é que a gente mede isso? A gente tem aqui definições de eventos, de ações que vem mapeados no legado que a gente consegue fazer uma um espelho e sei lá, na nova arquitetura que a gente consegue medir. Como é que a gente estruturaria isso?  
   
 

### 00:29:36

   
**Eduardo Maçan:** Yeah.  
**Aurelio Saraiva:** Eh, eu falei com ontem mesmo com ele sobre isso aí. Eu tive uma com ele ontem, final do dia, né? A gente tava falando da da arquitetura e como é que a gente algumas ideias de de para medir isso aí, né? Eh, o que parece fazer mais sentido é a gente analisar o percentual de eh transações, tá? É assim, não transações a nível micro, mas transações a nível de de negócio, tá? Ou seja, quantas solicitações de empréstimo na plataforma antiga, quantas solicitações de empréstimo na plataforma nova, sabe? Eh, por quê, né? Porque é o que a gente tem ali, a gente tem que descontinuar a a a o ecossistema de de autoecity antigo. Ou seja, eu tenho uma volumetria ali de leads que estão chegando, de aplicados, que tem cliente que estão sendo pago via plataforma antiga. E eu tenho e eu vou ter um percentual de clientes que vão ser pago via a plataforma nova. O nosso objetivo aqui é é migrar o mais rápido possível tudo que tá de transações, tá na antiga para nova. E isso a gente consegue fazer hoje, sabe?  
   
 

### 00:30:39

   
**Aurelio Saraiva:** Agora, eh, no micro, né, quantas pessoas estão usando biometria? Qual a transação de de um componente de biometria? Não vai, não vai fazer muito sentido nesse ponto. Por quê? Porque ela é usada tanto pela antiga quanto pela nova. Então, não é um não é um uma métrica de KPI tão tão eficiente assim, né? Ela pode até ter uma métrica de KPI por time de trust, por exemplo, né, de biometria. Ah, quantos estão usando? Talvez a Serasa versus talvez uma outra, né? Eh, mas não é a nível de de arquitetura, né? Então assim, a proposta é a gente usar um KPI baseado em três ações, tanto para seguros, né, autocket, eh, e consignado, ainda tem lá, né, algumas coisas que tem que mudar ainda, né, em os contratos antigos que a gente tem que rever. Por quê? Porque é isso que vai permitir a gente, inclusive desligar as plataformas antigas. Uma vez que eu não tenho marcanização, eu desligo tudo que tá na no antigo.  
**Eduardo Maçan:** Tá.  
   
 

### 00:31:37

   
**Eduardo Maçan:** Então, eu não sei se eu entendi muito bem a definição de transação que você que você usou. Se fossem API calls, tipo, ah, a gente tá chamando  
**Aurelio Saraiva:** Solicitação solicitação de empréstimo.  
**Eduardo Maçan:** API.  
**Aurelio Saraiva:** Solicitação de empréstimo em cada em cada eh essa seria o resumo. O que eu digo é são solicitações de empréstimo,  
**Ana Lucia:** né?  
**Aurelio Saraiva:** operação  
**Eduardo Maçan:** É,  
**Ana Lucia:** representa uma operação de empréstimo.  
**Eduardo Maçan:** mas aí a gente tá falando de eh coisas que estão gerenciadas pelo orquestrador e a Lápis, essa estrutura nova. A gente tá falando então de ir tombando jornada inteira por vez, tipo implementar um empréstimo pro de home de auto equity e falar: "Olha, essa porcentagem de usuários agora cai nessa jornada nova. A gente vai tá seguindo essa abordagem, não de repente já fazer uma conversão de uma parte da jornada paraa plataforma nova".  
**Aurelio Saraiva:** Não, não. Eh, por exemplo, Auto, vou pegar o exemplo de Auto que tá tá mais fresco o que que a gente tem de estratégia, tá? A gente vai criar uma jornada totalmente nova, assim como a gente fez com consignado, tá?  
   
 

### 00:32:44

   
**Aurelio Saraiva:** Totalmente novo, o cenário mais simples possível, né? Pra gente avançar com o lead, conseguir analisar o crédito dele e pagar ele e fazer o onboard, ou seja, né? Eh, e aí lá no leador, lá naquisition, né, a gente vai começar a fazer um percentual ali. Olha, 1% do tráfego, né, vai pro pra plataforma nova, sabe? Ou seja, eu tenho 1% da plataforma nova, 1% eh 99% na na antiga. A medida que eu vou melhorando a minha plataforma nova aqui, né, eu vou aumentando esse percentual. Vai chegar um momento que eu não vou ter mais um percentual na plataforma antiga e eu vou desligar e eu vou dar como concluído essa esse processo de imigração, né? Então assim, eu tô olhando eh eu tô olhando a métrica de uma maneira muito mais alto nível a nível de negócio, né, e menos a nível técnico, né, apesar de ela tá eh divergindo entre plataforma antiga versus plataforma nova, né?  
**Ana Lucia:** Eu coloquei muito complexo. Eu acho que é muito complexo só a convivência da de diferentes jornadas. É mais fácil pensando em quebra que nem a o slice cake, né, de quebra de fatiamento de demanda.  
   
 

### 00:33:50

   
**Eduardo Maçan:** Всё.  
**Ana Lucia:** Acho que o caminho que o Aurélio falou é o mais simples, por mais que talvez não pareça, fazer uma jornada ponta a ponta e tombando.  
**Aurelio Saraiva:** É, é que a gente vai incrementando case,  
**Eduardo Costa:** é uma é mais  
**Aurelio Saraiva:** né? É, é que a gente vai incrementando case,  
**Ana Lucia:** Não temência,  
**Eduardo Costa:** simples.  
**Ana Lucia:** né?  
**Aurelio Saraiva:** né?  
**Ana Lucia:** Pelo menos para aqueles leades não tem convivência entre novo e antigo. Eles já tão direto no novo, né?  
**Eduardo Costa:** É, mas simples de medir, a desvantagem é que a gente vai ter uma progressão mais devagar, digamos assim, né? Então, por exemplo,  
**Aurelio Saraiva:** Всё.  
**Eduardo Costa:** eh, seria muito mais complexo eu pegar, sei lá, quais são as 10 etapas principais ali do produto, quais delas estão na jornada nova ou antiga. E vai ter cenários que a gente vai migrar uma etapa para ser novo, só que nesse contexto mais alto nível ainda vai tá na antiga. Por exemplo, a gente vai incluir o uso do DSP contribucks em alto na jornada antiga, né? Eh, do ponto de vista de geração de contrato, fluxo de pagamento e um board vai tá na na estrutura nova, pelo menos para first low ali, mas de uma forma geral, ele ainda vai tá sendo orquestrado por um fluxo antigo.  
   
 

### 00:35:02

   
**Eduardo Costa:** Aí, eh, se a gente descesse no nível, que aí é bem mais complexo, é bem subjetivo de definir quais são as etapas, daria para ir acompanhando essas progressões assim de forma separada, eh, mais de de forma geral e mais simples. E aí é, acho que vai, vai ser mais devagar, mas pode até incentivar a gente a dar um gás assim para conseguir subir esse número.  
**Renato Zannon:** É, é uma métrica que sobe em blocos, né? Não é uma métrica que sobe aos  
**Eduardo Costa:** É. M.  
**Aurelio Saraiva:** É,  
**Renato Zannon:** poucos.  
**Aurelio Saraiva:** é que o objetivo é quando a gente olhou por esse cenário, tá? É não cair no cenário que eh vamos desperiorizar na metade porque beleza, vou eu vou migrar BSP e OK, fiquei fiquei com priorizado para Q1. Q2 vai fazer o quê? Ah, vou fazer outra coisa lá. Vou vou parar a migração. Então agora quando eu olho a a a métrica,  
**Eduardo Maçan:** Ah.  
**Aurelio Saraiva:** né, como tombamento de jornada A para jornada B,  
**Renato Zannon:** Eu  
**Aurelio Saraiva:** né, eh é um negócio que eu preciso dar continuidade, eu preciso finalizar esse processo, né?  
   
 

### 00:36:03

   
**Aurelio Saraiva:** Eh a gente consegue movimentar muito mais e as as estratégias de negócio em cima de uma de uma única visão, né, do que de forma fragmentada por pedaço da esteira, né?  
**Renato Zannon:** acho que a pior desvantagem é que não dá senso de progresso, né? até você ir lá e virar a chave de fato, você não vai saber que você tá mais perto.  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** Sì.  
**Eduardo Maçan:** a gente vai ter que criar uma uma métrica baseada em maestro esse senso de progresso. Assim, a gente vai ter que ver, tentar quebrar, já que se a gente não fizer isso usando alguma ferramenta de medida, né, real, a gente vai ter que falar, ó, nossa, a gente tem esse, esse, esse, esse, esse. eram quatro, a gente atingiu três, a gente tá em 75%, né? A gente vai ter que fazer algum, não é legal não, mas pelo menos preenche um pouco esse gap.  
**Ana Lucia:** é que vai ser vai ter um momento onde vai est muito focado nas na em fazer esses componentes, né, o orquestradora e aí talvez o progresso seja essas coisas estarem prontas para  
**Eduardo Maçan:** É,  
**Ana Lucia:** daí a gente começar a conseguir orquestrar.  
   
 

### 00:37:15

   
**Eduardo Maçan:** exato.  
**Ana Lucia:** Ups.  
**Eduardo Maçan:** Porque eu tava pensando aqui, né, a quantidade de coisas que a gente vai ter que construir simultaneamente para poder começar a fazer a primeira jornada, né,  
**Ana Lucia:** Mas vai dar bom,  
**Aurelio Saraiva:** Mas tá bom,  
**Ana Lucia:** vai dar certo.  
**Aurelio Saraiva:** gente, que a gente fez consignado aí, a gente deu certo.  
**Ana Lucia:** Vai dar certo. Tem fé, fé, café,  
**Aurelio Saraiva:** Ah,  
**Ana Lucia:** força, um pouquinho de ódio às vezes que ajuda a fazer às vezes no forar.  
**Aurelio Saraiva:** é quando chegar  
**Ana Lucia:** Yeah.  
**Aurelio Saraiva:** não é só coloca um hardline ali assim, ó. Coloca uma data, olha só, tal dia termina que lançar, chega ali dois duas semanas antes, qualquer coisa a gente pega a empresa inteira e e acelera.  
**Eduardo Maçan:** É, cara. Vamos, vamos  
**Ana Lucia:** Não esquece de cartão de crédito. A gente já tá fazendo isso com cartão de crédito.  
**Eduardo Maçan:** botar.  
**Ana Lucia:** Já tem um hard deadline e tem que acontecer. Não tem negociação aqui, tem contrato, né, envolvido.  
**Eduardo Maçan:** Tá bom, gente. Vamos que vamos, né? Se  
**Ana Lucia:** Mass para eu não bagunçar o seu material,  
**Eduardo Maçan:** você  
**Ana Lucia:** mas ao mesmo tempo a gente de repente não esquecer ali. Lá no finalzinho eu coloquei só uma listinha de coisas que a gente  
**Eduardo Maçan:** boa.  
**Ana Lucia:** falou.  
**Eduardo Maçan:** Obrigado. A gente a gente vai lá e incorpora.  
**Ana Lucia:** Nossa.  
**Eduardo Maçan:** Beleza? Então vamos que vamos. terça-feira, então, a gente faz um apanhado do momento de orquestração,  
**Ana Lucia:** Vocês  
**Eduardo Maçan:** dessas definições que que a gente concordou aqui e e vamos  
**Ana Lucia:** me ajudam também lá no canal a listar coisas de arquitetura pra gente depois dar uma visão  
**Eduardo Maçan:** embora.  
**Ana Lucia:** pro pro Ricardo, tipo, olha, tem tudo isso aqui que em algum momento a gente tem que falar com você. Primeiro que a gente falou ali na terceira foi isso. E aí que como é que a gente vai fazendo o combinado do dos próximos?  
   
 

### A transcrição foi encerrada após 00:39:24

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
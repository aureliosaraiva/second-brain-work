# ð Observações  

 jun. 12, 2026

## \[Contracts\] Retrospectiva

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Retrospectiva](https://calendar.google.com/calendar/event?eid=MDRsb29tdjVnM2VrZDNwdTVpOGxxaGRncGdfMjAyNjA1MjhUMTgwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?usp=drive_web&tab=t.sdtuvcn52g0b) 

  
  

### Resumo

Definição de formato para retrospectiva, priorização de resiliência, observabilidade e automação para a qualidade das entregas.  
  
**Definição de formato retrospectiva**  
O time adotou um novo formato de retrospectiva para priorizar melhorias. A discussão destacou a resiliência e observabilidade como pilares críticos para a equipe.  
  
**Requisitos obrigatórios de entrega**  
Decidiu-se que nenhuma demanda será entregue sem a inclusão de resiliência, observabilidade e documentação. Esta medida visa facilitar a sustentação e garantir a padronização técnica.  
  
**Revisão de código e automação**  
O foco em revisões de código será crítico e humano, indo além das ferramentas automatizadas. Priorizou-se o uso de automação para tarefas repetitivas e a melhoria na comunicação.

  
  

### Próximas etapas

  - \[O grupo\] Analisar Observabilidade: Realizar uma análise da observabilidade atual para identificar o que pode ser melhorado e, em seguida, conversar para definir o que será mapeado como débito técnico ou escalado para o time de componentes.
  - \[O grupo\] Adotar Premissas: Incorporar resiliência, observabilidade (logs e dashboards) e documentação como requisitos obrigatórios em todas as novas entregas e spikes.
  - \[O grupo\] Aplicar Checklist: Utilizar o checklist de revisões para garantir uma análise mais crítica durante as avaliações de código.
  - \[O grupo\] Divulgar Entregas: Divulgar as entregas de valor no canal de releases da tribo e no canal Prodtec para promover o trabalho do time e colher feedback.

  
  

### Detalhes

  - **Início da Retrospectiva e Definição do Formato**: Henrique Luiz Sousa iniciou a reunião propondo um novo formato para a retrospectiva de maio, composto por três colunas: "o que deveríamos começar a fazer", "o que deveríamos parar de fazer" e "o que deveríamos continuar fazendo" ([00:04:41](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.hu6sc53m9og4)). O time realizou a votação dos cards apresentados, priorizando os temas mais relevantes para discussão ([00:07:06](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.osqotp84zd4g)).
  - **Resiliência e Observabilidade das Aplicações**: Henrique Luiz Sousa e o time destacaram a importância da resiliência nas aplicações, garantindo a capacidade de recuperação automática após falhas, inclusive através do reprocessamento de mensagens em filas de falhas, conhecidas como Dead Letter Queues ([00:25:09](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.jf8zzy6k7i37)). A discussão enfatizou que a observabilidade deve ser uma preocupação desde a concepção de novas iniciativas, permitindo que o time tenha uma visão completa do estado da aplicação e identifique problemas através de painéis de controle ([00:30:01](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.tpp66phnls75)).
  - **Monitoramento e Estratégias de Alerta**: Natan Rodrigues De Oliveira pontuou que o time deve evitar a dependência de chamados de suporte para identificar falhas, pois isso deixa a equipe vulnerável. A estratégia sugerida envolve a criação de painéis de controle centralizados e o uso de métricas enviadas para ferramentas de monitoramento como o Datadog, visando a antecipação de problemas antes que impactem a base de clientes ([00:31:26](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.2v2bnpqiv9qu)). Natan Rodrigues De Oliveira também sugeriu a implementação de automações, como loops de verificação em painéis, para aumentar a proatividade da equipe ([00:32:31](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.dzflg6piii90)).
  - **Novos Requisitos para Iniciativas e Entregas**: Henrique Luiz Sousa estabeleceu que, daqui em diante, nenhuma demanda será entregue sem a inclusão de três elementos fundamentais: resiliência, observabilidade (logs e painéis de controle) e documentação ([00:34:52](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.r77maxqfaiag)). Esses itens devem ser tratados como requisitos obrigatórios desde a fase de análise e desenvolvimento (spikes), facilitando tanto a sustentação quanto o trabalho de times como o de componentes ([00:33:44](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.53roezipgpx8)).
  - **Cautela e Qualidade em Revisões de Código (Code Review)**: Natan Rodrigues De Oliveira observou que ferramentas de inteligência artificial, como o GitHub Copilot, já auxiliam na identificação de problemas básicos de código, mas ressaltou a necessidade de manter um olhar humano crítico sobre as mudanças. O foco deve ser entender o impacto da implementação nos fluxos de exceção, regras de negócio e outros produtos, não apenas no fluxo padrão ([00:38:08](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.wxe3ion6yuwy)). Henrique Luiz Sousa sugeriu a adoção de um checklist para padronizar e qualificar o processo de revisão de código, garantindo que o conhecimento de domínio seja preservado ([00:39:23](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.nzzphhgnviop)).
  - **Divulgação e Visibilidade de Entregas**: O time concordou com a importância de utilizar o canal de divulgação de lançamentos, Core Components Release, para comunicar novas funcionalidades e mudanças significativas ([00:40:57](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.ibziys7d0acd)). A intenção é que os responsáveis pela entrega realizem as postagens, promovendo maior visibilidade perante os interessados (stakeholders) e consolidando a autoridade técnica da equipe. Natan Rodrigues De Oliveira também sugeriu que tais divulgações sejam compartilhadas previamente no canal Prodtec para obter contribuições adicionais da equipe ([00:42:59](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.kiheyc5tat6c)).
  - **Fluxos de Suporte e Automação**: Henrique Luiz Sousa reforçou que solicitações externas, especialmente aquelas destinadas ao time de componentes, devem obrigatoriamente possuir um chamado aberto. Para o próprio time de contratos, a diretriz é priorizar a automação, utilizando ferramentas como Harness para evitar a execução manual de tarefas repetitivas, seguindo a abordagem de priorizar automação (AI first) ([00:45:59](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.9dm7lx3dthxl)).
  - **Compartilhamento de Conhecimento e Dinâmicas de Equipe**: O time discutiu a importância de compartilhar conhecimentos sobre o uso de kits de início (starter kits), estratégias de uso de inteligência artificial e boas práticas de programação ([00:47:46](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.iylfmbg2wc5g)). Houve um consenso positivo sobre o revezamento do papel de suporte (sniper), que tem auxiliado na confiança e no aprendizado prático da equipe ao resolver problemas reais ([00:49:23](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.45h3qro3ys1e)).
  - **Feedback e Reconhecimento de Equipe**: Natan Rodrigues De Oliveira agradeceu a colaboração de Erika Miwa Takahama, reconhecendo a qualidade do trabalho em design e a disposição em atender às demandas do time, mesmo com a sobrecarga de atuar em múltiplos projetos ([00:50:40](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.y4o6a0p36dq8)). Erika Miwa Takahama explicou que a priorização é feita para atender às demandas mais críticas de cada momento, mas reafirmou o compromisso em apoiar o time sempre que solicitado ([00:51:58](https://docs.google.com/document/d/1JPyPjV_0WHLOXidacKSbjaE6JvgCnN4gkW9k3v7lox8/edit?ouid=108913238464406425154#heading=h.bh6gp8wvjg2y)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=CzdwdbkzRR-bvncy2L6wDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 12, 2026

## \[Contracts\] Retrospectiva - Transcrição

### 00:00:18

  

**Natan Rodrigues De Oliveira:** E aí,

**Maicon Barbosa Fiuza:** E aí, ao mesmo tempo,

**Natan Rodrigues De Oliveira:** Mar?

**Maicon Barbosa Fiuza:** e aí? Tô de boa. E

**Natan Rodrigues De Oliveira:** De boa,

**Maicon Barbosa Fiuza:** você?

**Natan Rodrigues De Oliveira:** de boa. Eu tava acompanhando uma uma resenha aqui da Copa do Mundo antes de de fato desligar, né, as coisas para ficar no trabalho.

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Tá, tá massa, mano. Tá num clima legalzinho, tá ligado?

**Maicon Barbosa Fiuza:** Sim. É, tá, já, já tivemos a o grande brasileiro Wilton Pedra Sampaio, gerando grandes memes ontem já.

**Natan Rodrigues De Oliveira:** fazendo mais fazendo um hat trick, né? Importante falar disso.

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Ratick de cartão vermelho ali.

**Maicon Barbosa Fiuza:** Bom demais, né, bicho? Não tem como. Aí daqui a pouco, acho que hoje tem mais jogo ainda. Acho que 4 horas tem um tem jogo aí.

**Natan Rodrigues De Oliveira:** É,

**Maicon Barbosa Fiuza:** Sei que 10 horas tem também,

  
  

### 00:01:09

  

**Natan Rodrigues De Oliveira:** vão ser,

**Maicon Barbosa Fiuza:** então v jogo

**Natan Rodrigues De Oliveira:** vão ser os próximos hosts aí.

**Maicon Barbosa Fiuza:** ainda.

**Natan Rodrigues De Oliveira:** Vai ser Canadá agora, né? Aí Estados Unidos depois. Canadá e não sei quem.

**Maicon Barbosa Fiuza:** Isso.

**Natan Rodrigues De Oliveira:** Estados Unidos. Não sei em quem, mas eu tô contra Estados Unidos, né?

**Maicon Barbosa Fiuza:** Paraguai, né? Sou Paraguai desde criança.

**Natan Rodrigues De Oliveira:** E Paraguai desde que E é Paraguai,

**Maicon Barbosa Fiuza:** Agora sim. Aí,

**Natan Rodrigues De Oliveira:** Latinoamérica.

**Maicon Barbosa Fiuza:** putz. Aí não tem jeito, né?

**Natan Rodrigues De Oliveira:** Que isso?

**Maicon Barbosa Fiuza:** Aí não deixou até mais. Já tava fácil, né? Torcer contra aí os caras facilitou demais nossa vida,

**Natan Rodrigues De Oliveira:** Tá doida? Canadá. Eu só não sei quem é. Tu sabe pesquisar

**Maicon Barbosa Fiuza:** cara. Não sei nada do Canadá.

  
  

### 00:01:49

  

**Natan Rodrigues De Oliveira:** aqui?

**Maicon Barbosa Fiuza:** Nem eu acho que eles nem eles sabem muito sobre o esporte lá do futebol que eu tava vendo que o pessoal tava bem desanimado lá no Canadá da Copa do Mundo. Não tava muito nem aí para nada.

**Natan Rodrigues De Oliveira:** E é ixe. Ó, aqui, ó, é Binha e Herzegovina

**Maicon Barbosa Fiuza:** Grande boss nessavina. Não conheço nenhum jogador da grande boss,

**Natan Rodrigues De Oliveira:** também.

**Maicon Barbosa Fiuza:** mas e aí

**Natan Rodrigues De Oliveira:** Hum. Não.

**Renata Dias Batista:** Oi,

**Natan Rodrigues De Oliveira:** Não,

**Renata Dias Batista:** gente.

**Natan Rodrigues De Oliveira:** mas assim, bom dia, boa tarde,

**Maicon Barbosa Fiuza:** aí eu eu sou da adepto que o dia ele

**Natan Rodrigues De Oliveira:** né?

**Maicon Barbosa Fiuza:** funciona pro dia

**Natan Rodrigues De Oliveira:** Pode ser.

**Maicon Barbosa Fiuza:** todo.

**Natan Rodrigues De Oliveira:** E faz sentido, né? Ainda é dia. Aqui, ó. Eu tava vendo que Canadá é Canadá e Bósnia, né?

**Maicon Barbosa Fiuza:** Uhum.

**Natan Rodrigues De Oliveira:** Só que entre esses dois aí, tanto faz,

**Maicon Barbosa Fiuza:** É.

  
  

### 00:02:42

  

**Natan Rodrigues De Oliveira:** tanto fez.

**Maicon Barbosa Fiuza:** Uhum. É que ela assim, ah, vamos pegar resenha, né? Nós vamos torcer ali para ser um bom jogo. Mas não tem,

**Natan Rodrigues De Oliveira:** Pode

**Maicon Barbosa Fiuza:** mas a noite é latino-americano.

**Natan Rodrigues De Oliveira:** crer.

**Maicon Barbosa Fiuza:** Massa. Que você abra espanhol.

**Natan Rodrigues De Oliveira:** Nesse jogo aí eu tô eu tô eu tô torcendo pelo juiz, na verdade. Canadá e Bosnia.

**Henrique Luiz Sousa:** E aí, gente? Boa

**Maicon Barbosa Fiuza:** E aí,

**Natan Rodrigues De Oliveira:** E aí,

**Henrique Luiz Sousa:** tarde.

**Maicon Barbosa Fiuza:** Henrique?

**Natan Rodrigues De Oliveira:** Henrique?

**Henrique Luiz Sousa:** Esse frio, hein? Pelo amor de Deus.

**Natan Rodrigues De Oliveira:** E hoje tá frio, hein?

**Maicon Barbosa Fiuza:** Veio legal

**Natan Rodrigues De Oliveira:** Putz. Nossa, eu hoje eu acordei e tava tendo uma vintania muito braba aqui aqui em casa,

**Maicon Barbosa Fiuza:** hoje.

**Natan Rodrigues De Oliveira:** né? Muito muito braba. E aí eu falei: "Pô, esse friozinho, esse vento vontade de ficar na cama, né?

  
  

### 00:03:46

  

**Henrique Luiz Sousa:** É a coberta chama,

**Natan Rodrigues De Oliveira:** Nó tá doido.

**Henrique Luiz Sousa:** né?

**Maicon Barbosa Fiuza:** Sì.

**Natan Rodrigues De Oliveira:** E aí hoje eu já fui, eu já fui meu meus três dias na academia essa semana, né?

**Maicon Barbosa Fiuza:** Tá

**Natan Rodrigues De Oliveira:** Aí tá pago. E aí ontem eu não fui porque,

**Maicon Barbosa Fiuza:** pago.

**Natan Rodrigues De Oliveira:** pô, vamos descansar, né? O guerreiro merece. Hoje eu falei: "Ah, beleza, eu vou, faço quatro dias só para dar um up". Não deu. Nesse frio aqui eu falei:

**Maicon Barbosa Fiuza:** O homem não é de

**Natan Rodrigues De Oliveira:** "Ah, como já tá pago,

**Maicon Barbosa Fiuza:** ferro.

**Natan Rodrigues De Oliveira:** eu não tô em dívida, eu não tô devendo nada, tá ligado?

**Henrique Luiz Sousa:** Eh, é complicado. Tá, tá difícil sair da cama de manhã, tá muito gelado. E cara, você você levanta já, o corpo tá pedindo a coberta. Fala: "Não, volta para lá".

**Natan Rodrigues De Oliveira:** Sim.

**Henrique Luiz Sousa:** Ai, ai.

  
  

### 00:04:41

  

**Henrique Luiz Sousa:** E o pior é que tá só começando, né, galera? Pior de tudo é isso.

**Maicon Barbosa Fiuza:** Vem aí,

**Natan Rodrigues De Oliveira:** Eh, tem mais uns dois meses aí pela

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** frente.

**Maicon Barbosa Fiuza:** Rapaz, acho que é só para setembro que tu começa a dar

**Natan Rodrigues De Oliveira:** É, então,

**Henrique Luiz Sousa:** é.

**Natan Rodrigues De Oliveira:** exatamente.

**Henrique Luiz Sousa:** E ainda tá bem estranho que por aqui não chove no nessa época do ano, né?

**Natan Rodrigues De Oliveira:** É,

**Henrique Luiz Sousa:** Pelo menos eu não me lembro direito,

**Natan Rodrigues De Oliveira:** e tem ché não chove mesmo.

**Henrique Luiz Sousa:** né? É,

**Natan Rodrigues De Oliveira:** Não é para ser seco em

**Henrique Luiz Sousa:** mas é.

**Natan Rodrigues De Oliveira:** teoria,

**Henrique Luiz Sousa:** Pois é. Bom, vai entender.

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** Eh, gente, vou comprarela aqui. Vamos para nossa retrospectiva de maio. Eh, hoje nós vamos fazer um formato um pouquinho diferente, tá? Então, antes a gente tava com aquele modelo com quatro colunas, dessa vez a gente vai com esse esse aqui de três.

  
  

### 00:05:41

  

**Henrique Luiz Sousa:** Então, que eh o que nós deveríamos começar a fazer, o que nós deveríamos parar de fazer e o que nós deveríamos continuar fazendo, né? Aí vamos já acho que a gente já pode ir preenchendo todas as colunas. Eu vou mandar o link para vocês aqui no chat. Pera aí. Opa, boa. E aí, quem for terminando vai levantando a mão, deixando a mão levantada aí na cal e a gente sabe que hora que todo mundo terminou.

**Maicon Barbosa Fiuza:** Beleza.

**Natan Rodrigues De Oliveira:** Fechou.

**Henrique Luiz Sousa:** Beleza.

**Natan Rodrigues De Oliveira:** Aquele primeiro card que eu coloquei teste, vocês não conseguem ver não, né?

**Maicon Barbosa Fiuza:** Não.

**Natan Rodrigues De Oliveira:** Fechou.

**Henrique Luiz Sousa:** Não.

**Maicon Barbosa Fiuza:** Ja.

**Erika Miwa Takahama:** Boa tarde, pessoal. Perdão.

**Henrique Luiz Sousa:** Boa tarde.

**Natan Rodrigues De Oliveira:** Boa tarde,

**Henrique Luiz Sousa:** Colar o link do board aqui.

**Erika Miwa Takahama:** Atraso.

**Henrique Luiz Sousa:** Aliás, eu vou deixar ele pinado já aqui. Tá no tá no chat. Ô, Érica, hoje a gente vai seguir um formato diferente da última vez.

  
  

### 00:07:06

  

**Henrique Luiz Sousa:** Eh, a gente é o o o que nós deveríamos começar a fazer, o que nós deveríamos deixar de fazer e o que eh nós deveríamos continuar fazendo. Modelo de três colunas aí. Aliás, precisava de quatro colunas pra gente mapear os pontos de ação. Depois eu vou colocar aqui mais uma coluna. Aí a última coluna vocês podem ignorar, no final a gente fala dela. Boa, todo mundo pronto? Hum,

**Maicon Barbosa Fiuza:** Acho que o Nat deu um be right back aqui.

**Henrique Luiz Sousa:** vamos lá. Ah, beleza. Então, vou liberando, liberando aqui já a visão. Eh, vamos fazer o seguinte, dessa vez eh vamos aproveitar todo mundo dar uma lida nos cards e aí eu liberei três votos para cada um em cada um deles. E vale a gente ir votando os que a gente eh que a gente concorda, o que a gente acha mais importante e aí depois a gente passa pelos mais votados e aí se não der tempo de passar por todos a gente consegue pelo menos cobrir o que a maioria concorda.

**Renata Dias Batista:** três por coluna, né?

**Henrique Luiz Sousa:** Isso é a coluna do stop não vai fazer muito sentido, mas pelo menos as duas as duas outras vão.

  
  

### 00:25:09

  

**Renata Dias Batista:** Sì.

**Henrique Luiz Sousa:** Eu vou juntando algum que tiver que for igual, tá? Também. Ah.

**Erika Miwa Takahama:** Você tinha falado três votos é para tudo ou é coluna?

**Henrique Luiz Sousa:** Por coluna. Por coluna. О. Todo mundo votou.

**Maicon Barbosa Fiuza:** Ah,

**Natan Rodrigues De Oliveira:** Aqui foi.

**Maicon Barbosa Fiuza:** que foi

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** Ja.

**Henrique Luiz Sousa:** Já revelei aqui as as contagens aqui. Ah, só pôr em ordens. Boa. Acho que é que na primeira coluna. Deixa eu compartilhar minha tela e a gente vê a mesma que o primeiro ponto foco em resiliência foi unanimidade, né? Eh, realmente é é é muito importante a gente garantir que a nossa aplicação tenha tem essa resiliência, que ela consiga se recuperar eh de uma falha, de um caso não mapeado, né, que a gente possa fazer um reprocessamento, que caia em uma fila para ser reprocessado automaticamente, né, para para uma DLQ. Eh, acho que esse esse essa forma de pensar, né? E e aí até eu uma uma um dos cards relacionados a isso, eu coloquei que eh a gente precisa ter essa visão já no momento em que a gente tá olhando para uma iniciativa, né?

  
  

### 00:30:01

  

**Henrique Luiz Sousa:** Então, pô, vamos fazer um spike aqui dessa atividade. Eh, sempre pensar, pô, eh, bom, vou entregar aqui uma integração com o fornecedor, uma API, né? vou entregar uma etapa, uma parte do de do contrato que mexe lá nos steppers. Então, eh, é, é ter o olhar crítico ali para como eu lido com erros, né, dentro disso que eu tô fazendo. E e vale a gente trazer isso para discussão, de repente para uma uma agenda de refinamento, em alguns momentos onde a gente possa conversar e pensar nas melhores maneiras, né, de de tratar. E junto com resiliência, eu eu coloquei aqui também um pouco de eh eu coloquei também o pensamento em observabilidade. Então, eh é importante que a nossa aplicação se recupere, mas também é importante que a gente tenha visão como um todo da nossa aplicação e e se tem algo errado, né, ou não acontecendo só de olhar para um dashboard. Então, esses dois pontos, acho que eles entram junto aqui e são bastante importantes. Se alguém quiser comentar alguma coisa também sobre a resiliência,

**Natan Rodrigues De Oliveira:** Ah, só para dar uma uma palinha. Eh, não, eu eu eh concordo com tudo que você comentou, Henrique.

  
  

### 00:31:26

  

**Natan Rodrigues De Oliveira:** Eu só reforcei ali a questão da gente eh não ficar sabendo dos problemas por meio de chamados, né? Eu acho que isso é realmente bem ruim, tá, pessoal? Eh, eu acho que isso deixa a gente um pouco um pouco vulnerável assim, sabe? A gente a gente não se antecipar, a gente não saber o que que tá acontecendo com contratos sem produção. É realmente um ponto bem bem ruim. Aí para os próximos refinamentos, a gente pode treinar isso, né? ficar com esse olhar assim se questionando eh quais que são os fluxos de exceção e como que a gente sabe de antemão ali antes de causar um problema maior, antes de afetar uma base de clientes um pouco mais abrangente, como é que a gente consegue antecipar?

**Henrique Luiz Sousa:** Угу.

**Natan Rodrigues De Oliveira:** Como é que a gente consegue saber, né? Eu antes eu era bastante fã de receber alertas ali pelo Slack, mas se não for bem ajustado ali, a gente consegue, a gente começa a receber muitos alertas e perde um pouco da sensibilidade, né? que é o que eu acho que tá acontecendo agora. Então, talvez ir para essa estratégia que o Henrique colocou da gente ter um dashboard.

  
  

### 00:32:31

  

**Natan Rodrigues De Oliveira:** Então isso tem que alinhar tanto as métricas que a gente envia pro data doog, os logs que a gente coloca e como que a gente consegue organizar isso em dashboards ali para pelo menos a gente ter ali, né, a a pessoa que tá no sniper durante a semana ter um link fácil ali para ficar olhando assim de vez em quando. E até se a gente tem um dashboard, talvez dê até para pensar numa automação com o cloud, né? colocar aquele loop lá que inclusive que o Luiz apresentou aí pra gente hoje de manhã,

**Henrique Luiz Sousa:** О.

**Natan Rodrigues De Oliveira:** loop de 10 em 10 minutos para pro pro próprio cloud ver ali o dashboard, né? Mas enfim, acho que é uma coisa que a gente poderia evoluir.

**Henrique Luiz Sousa:** Legal. Lembrando que a sustentação do do de contracts, né, eh ela é realizada ali pelo time de components, mas é importante que a gente como como owners, né, do projeto, eh, tenha assim a visão do que tá acontecendo, possa eh antecipar problemas e e avaliar, né, pô, esse aqui, esse problema tem que ir lá para para components, não, esse aqui é do que a gente tá fazendo, a gente vai tratar tratar agora. Então, eh, faz total sentido.

  
  

### 00:33:44

  

**Henrique Luiz Sousa:** E aí vocês, para esse, para esse item, vocês vem algum ponto de ação que a gente pode já deixar mapeado? É mais atenção. O que que vocês

**Maicon Barbosa Fiuza:** Eu acho que é mais atenção ainda,

**Henrique Luiz Sousa:** acham?

**Maicon Barbosa Fiuza:** a gente já quando for fazer as tarefas agora já táente mesmo aí de talvez já deixar um pré-requisito ali de vai entregar algo novo, tem que vir com obserabilidade, né, perto? Então eu acho que seria mais para esse ponto. Diga, Natã.

**Natan Rodrigues De Oliveira:** Bom, eu eu concordo com o Michael. Acho que dá pra gente começar a construir, né, essa essa cultura a partir de agora. Mas eu ainda acho que a gente tem um gap que tem que ser eh tem que ser solucionado. Aí eu queria ver com vocês, entender aqui com o time se faz sentido a gente, por exemplo, se preocupar em mapear um débito técnico pra gente eh criar esse dashboard ou até mesmo levar essa provocação pro time de Catel para eles nos ajudarem a construir, né? Porque assim, hoje é uma coisa que acontece, se um cliente assina o contrato e o contrato não vai para pagamento, a gente só a gente só fica sabendo depois de um chamado.

  
  

### 00:34:52

  

**Natan Rodrigues De Oliveira:** E aí, como que a gente poderia atuar em cima disso? A gente cria um débito técnico aqui ou escala ali com o pessoal de Catelor? Que que vocês acham? M.

**Renata Dias Batista:** Acho que pro primeiro momento vale uma análise nossa, né, de do que que a gente tem e tudo mais e depois a gente vê se tem necessidade de escalar ou não. Então sei lá, depois a gente eh vê aqui sozinho junto, faz uma agenda pra gente poder conversar e trocar ideia sobre isso e e ver que que, né, cada um descobriu ali e tudo mais.

**Henrique Luiz Sousa:** Legal. Eh, gostei da ideia. A gente já começa a análise e a gente conduz depois em conjunto, né, com o time de componentes também. Então, a gente faz esse mapeamento e aí vai vamos entendendo o que que a gente direciona para lá, o que que a gente olha aqui. Ã, mas acho que vale a gente colocar umas premissas, né? Eh, nós não vamos entregar mais nada sem observabilidade e sem resiliência, né? Então, eh, ser um pré-requisito já do do dos spikes que a gente tá iniciando e das nossas entregas, né?

  
  

### 00:36:12

  

**Henrique Luiz Sousa:** A gente ter um card já mapeado dentro do épico para esses esses dois itens. Eu diria que documentação também, né, do do que a gente tá subindo, porque aí a documentação depois vai facilitar a vida de componentes ali para tratar alguma coisa que possa surgir. Eu vou colocar um ponto aqui de ação, né, que então eh novas demandas devem possuir sempre três elementos e a gente coloca aqui então resiliência eh observabilidade. Aí nós temos aqui logs e dashboards e documentos documentação. Concordam? Boa. Legal.

**Natan Rodrigues De Oliveira:** Concordo.

**Henrique Luiz Sousa:** H, o próximo aqui mais votado foi com relação a code review com mais cautela. Eh, aí alguém quer comentar um pouquinho, dar um pouco de contexto?

**Natan Rodrigues De Oliveira:** Boa. Posso comentar? Eh, esse card fui eu que abri, né? Eu assim, hoje a gente com aá a gente tá tendo uma facilidade bem interessante, que é quando quando a gente abre PRs ali pelo próprio repositório, eh, o Copilot automaticamente ele já dá uma revisada, né? Ele já dá um um por cima assim. E aí eu tenho notado das duas últimas semanas que ele ele tem visto coisas interessantes assim, né?

  
  

### 00:38:08

  

**Natan Rodrigues De Oliveira:** Então, por exemplo, alguma eh algum caso ali que pode jogar no pointero, ele consegue identificar e falar para você alguma secretou em um determinado arquivo, ele consegue identificar e falar isso para você. Então, eh, essa essa visibilidade de codes mail, essas coisas um pouco mais básicas, a IA já tá conseguindo cumprir bastante. E aí eu coloquei esse card mais no sentido da gente ter um pouco mais de cautela nos code reviews,

**Henrique Luiz Sousa:** อือ

**Natan Rodrigues De Oliveira:** eh, para tentar olhar com um olhar um pouco mais crítico, assim, o que que, eh, dado essa mudança, o que que vai acontecer, né, tanto no fluxo feliz quanto no fluxo de exceção,

**Henrique Luiz Sousa:** อ

**Natan Rodrigues De Oliveira:** quais que são os pontos eh importantes para se levantar eh como que essas alterações afetam produção, afetam os outros tipos de contrato, né? porque pode ser que eu fiz uma implementação muito focada para a seria essa implementação para outros produtos ou até mesmo outros outros perfis, né? Então, eh eu até compartilhei com vocês, aproveitei para compartilhar com vocês um make um checklist que eu uso ali para eh para fazer um code review mais ou menos como que eu sigo hoje, né? Aí se fizer sentido para vocês, vocês podem usar também.

  
  

### 00:39:23

  

**Natan Rodrigues De Oliveira:** É isso.

**Henrique Luiz Sousa:** Legal. Eu achei bem interessante o o checklist. Eh, tem muitas coisas agora que a IA já vê vê por nós, né, como você como Nata comentou, né, o Codesmel, entre outras coisas ali. E mas é importante a gente eh avaliar a PR, olhar, entender o que tá sendo entregue e a gente tem o conhecimento de regras de negócio. Então, a gente também tem que entender um pouquinho se o que a gente tá entregando, né, tá aderente ao que era esperado para aquela demanda. Então, eh, a IA vai abstrair para nós vários detalhes ali em, eh, coisas mais técnicas, mas com relação ao que era esperado do que a gente tá eh fazendo ali naquela PR, ainda é importante a gente olhar, a gente entender e e absorvendo esse conhecimento também, né? Porque sendo o nosso domínio, a gente precisa saber onde estão as coisas e como que foi como foi feito. Eu eu diria que esse checklist poderia ser até já um ponto de ação aqui para nós mantermos em mente todas as em todas as peés que a gente for avaliar. Que que vocês acham?

**Maicon Barbosa Fiuza:** Concordo.

**Renata Dias Batista:** B

**Henrique Luiz Sousa:** Boa.

  
  

### 00:40:57

  

**Henrique Luiz Sousa:** Ã, eu percebi que eu não consigo editar ele, né, para copiar. Ah, dá. Opa, deixa eu copiar aqui então. Só ah, só para eu colocar o checklist lá. Aham. Legal. E mais um aqui, eh, começar a utilizar com mais frequência o canal Core Components Release. Acredito que vá dar mais visibilidade das nossas entregas, além de poder ser mais um meio de avisar quando subir alguma alguma entrega que seja breaking change de algo do ou algo do tipo. Eh, concordo plenamente com esse com esse card. Eh, faz total sentido sempre que nós fizermos uma entrega de um de um novo recurso, uma entrega de algo que que evolua contracts, né, ou SGM, eh a gente fazer um post lá no canal de release. Eh, como nós somos um time de plataforma, nós temos eh produtos cliente, né, áreas cliente e é importante a gente dar visibilidade para eles do que nós estamos subindo e o que estamos entregando. Então, tô totalmente de acordo. Acho que vale a gente combinar eh como que a gente vai fazendo esse post, né? Eh, é um é um é uma post da gente fazer essa divulgação da nossa entrega.

  
  

### 00:42:59

  

**Henrique Luiz Sousa:** Então, a gente pode eh nós mesmos, né, quem quem quem tá entregando fazer o post ou centralizar eh em produto ou em mim mesmo, né? Então, eh, vale vale a opinião de vocês também se vocês gostariam de de também postar e e aparecer ali e com a entrega, né? Se vocês preferirem, eu posso fazer também, mas é importante a gente não deixar passar.

**Natan Rodrigues De Oliveira:** Posso só adicionar aqui? Eh, cara, eu eu acho muito importante que a gente também faça, né, esses posts, até para dar uma visibilidade legal ali pra gente. Eh, mas antes disso, seria bom a gente postar ali no nosso próprio Prodtec para que todo mundo veja também, né? Eh, eh, porque Érica Gui vai ter eh vai ter um olhar um pouco mais diferente do que a gente tem. eles podem contribuir também pro eh para pra própria construção de narrativa ali, né, que eu eu acho importante.

**Henrique Luiz Sousa:** Boa.

**Natan Rodrigues De Oliveira:** E também é um jeito da gente se promover enquanto time também,

**Henrique Luiz Sousa:** Угу.

**Natan Rodrigues De Oliveira:** né? Não só tipo avisar os clientes que são interessados, os shareholders ali, né? Takeholders, perdão.

  
  

### 00:44:09

  

**Natan Rodrigues De Oliveira:** Eh, mas também a gente falar: "Poxa, tá me entregando uma coisa legal, é nós, é contracts". Então, acho que é importante também.

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** Alel.

**Henrique Luiz Sousa:** e eu acho legal vocês vocês fazerem alguns posts também para que vocês comecem a se vão eh comecem a se consolidar como referência dentro do tema, porque você fez o post, alguém viu, ficou interessado, essa pessoa vai vir, vai conversar com você e aí você vai construindo ali, né, o seu ownership dentro do dentro do tema. Então, eh, podemos ir decidindo ali quem posta com com a medida com que a gente for entregando, né? Mas vale vocês manterem isso em mente. Boa. Vou adicionar aqui eh postar nossas entregas no canal de relíes da tribo.

**Natan Rodrigues De Oliveira:** Inclusive essas últimas, perdão, inclusive essas últimas entregas que a gente tem para esse quarter,

**Henrique Luiz Sousa:** Ha.

**Natan Rodrigues De Oliveira:** acho que todas são válidas de postar ali, tá? outro outros perfis de autoe equity, é assinatura em tela, assinatura automática, todas são de grande valor ali pro pessoal.

**Henrique Luiz Sousa:** Legal. Ã, vamos, a gente já tá quase, tá estourando o tempo, mas vamos passar três aqui do de continuar e esses dois de top.

  
  

### 00:45:59

  

**Henrique Luiz Sousa:** Ã, atendimento em trades sem chamado. Sempre solicitar a abertura de chamado no link de contracts. Caso não queira, caso não queira ser muito direto, explique a importância das métricas e priorização do atendimento. Eh, esse tema é importante, eh, principalmente se for um um item de cató, né, que é para ir lá pro time de components. Hoje nós nem temos um board de de atendimento, né? Ah, que direcione coisas para contracts. Então, talvez a gente possa pensar em um fluxo ali para pedir para eles abrirem pra gente analisar também. Mas principalmente assim, se for de components, tem que ter o card eh cateló não atua em nada sem chamado. Já para nós, acho que a gente pode pensar em uma forma de trazer. Talvez se a gente receber na trad. é importante a gente representar que tá atuando em alguma coisa, mas não deveríamos atuar muito eh em chamados externos. Na minha minha opinião, alguém tem algum algum ponto aqui sobre esse caso? Card não. Ã, acredito que já estávamos bem direcionados por esse caminho, mas agora mais do que nunca, IA first, AI first, eh, seguir o harness e evitar abrir cards manualmente.

  
  

### 00:47:46

  

**Henrique Luiz Sousa:** É, esse esse esse ponto aqui é bem importante. Não, não sei quem trouxe ele, mas eh eh a a as coisas mudaram, né? A gente não deveria fazer mais nada manualmente, assim, é são coisas bem pontuais que a gente vai precisar parar para mexer em alguma coisa. A ideia é nós usarmos sim o o Harness ali ou Cloud Code ou qualquer outra para automatizar para nós todo o trabalho repetitivo. Alguém tem um comentário? Quer falar alguma coisa? Beleza? Ã, aí temos um na de continuar, né? Eh, compartilhar conhecimento entre time sobre utilização de starter kit e a em geral e boas práticas de programação, compartilhar conhecimento e usar e explorar IA no dia a dia e compartilhar estratégias e ferramentas. Boa. Acho que tá tá autoexlicativo, né? Mas se alguém quiser comentar, fica fica à vontade, gente. Eh, realmente é importantíssimo, tá? No entanto, ele recebeu seis votos aqui. Boa. A participação do time em agendas está ficando bom. A participação de todos sempre agrega, promove soluções mais robustas. Concordo. Tô.

  
  

### 00:49:23

  

**Henrique Luiz Sousa:** Tenho achado bem legal, realmente eh, Maicon e Renata se sentindo mais confiante para participar mais, para, para colaborar. Eh, a ideia é essa mesmo, é que eh cada dia que passe a gente vá ficando um pouco, se sentindo melhor ali, mais sossegado, mais confiante para trazer soluções, para discutir temas que vão agregar pro que a gente tá fazendo. E por fim, gostei do revzamento do sniper da semana que surgiu no último refinamento. Desde então temos feito. Legal. Alguém quer comentar esse esse cara esse

**Maicon Barbosa Fiuza:** Ah, eu botei esse cara aí,

**Henrique Luiz Sousa:** card?

**Maicon Barbosa Fiuza:** mas eu acho que foi uma coisa que a gente mapeou o ponto, né? No último live a gente tem feito e eu tenho curtido assim, inclusive posso pegar o da semana que vem que eu saí de férias, aí ficou meio só. Aí já eu assumo segunda-feira novamente.

**Renata Dias Batista:** Mas eu sei que é pé quente, pega bop e tal. Eu peguei nada.

**Henrique Luiz Sousa:** Não, legal. Beleza. Eu acho acho que ele é bem útil para compartilhar conhecimento com todo mundo do time, né?

  
  

### 00:50:40

  

**Henrique Luiz Sousa:** Às vezes a gente faz uma agenda, uma pessoa explicando o conteúdo pra gente e a gente aprende, mas não tanto quanto a gente atuando, né? Então, às vezes, pô, tô atuando nesse nesse problema que surgiu aqui, você vai ter que ir no código, ler, buscar conhecimento com outras pessoas e conduzir a solução, né? Então, estar como o esse sniper realmente te força a na a resolver, aprender um pouco mais ali na prática, né? Então, bem legal mesmo. Bom, beleza. Eh, dos que não foram lidos, alguém quer falar, passar por algum, alguém quer fazer mais algum comentário? Não, dou-lhe uma, dou-lhe duas,

**Natan Rodrigues De Oliveira:** Ah,

**Henrique Luiz Sousa:** doulhe três.

**Natan Rodrigues De Oliveira:** só eh só aquele último card que tá em start lá da Érica. Eh, só dar um um coraçãozinho aqui para ela,

**Henrique Luiz Sousa:** Uhum.

**Natan Rodrigues De Oliveira:** tá? Eu sei que, Érica, você trabalha em vários times aí ao mesmo tempo. É, é um pouco difícil eh focar aqui com eh eh conosco, né, em algumas agendas, mas a gente sabe que o seu trampo é muito bom, a gente sempre conta muito com você, com as telas do Figma e tudo mais.

  
  

### 00:51:58

  

**Natan Rodrigues De Oliveira:** E quando a gente precisa perguntar uma coisa para você, você sempre eh atende ali a gente pelas trades, então tá sempre muito bem eh solísta ali, né, quando a gente precisa. Então, um coraçãozinho aqui para você. M.

**Erika Miwa Takahama:** Obrigada. Eh, mas qualquer coisa, qualquer dúvida, gente, se vocês também sentirem falta de tipo, ai, nossa, é importante participar de uma dele ou uma reunião específica, dá um toque mesmo, que aí eu priorizo, tá? Eh, agora no momento eu tô olhando mais outras entregas de outro time que tá pegando mais fogo, @trush, né, Henrique sabe? Eh, e aí, mas também quando voltar aqui para pegar fogo, quando começar a pegar fogo mais aqui em conje. Então, tô tentando fazer isso assim, focando um de cada vez.

**Henrique Luiz Sousa:** Legal. Faço minhas as palavras do Natã, viu? Eh, é isso aí. A gente sabe o quão sobrecarregada você tá com com vários times, várias demandas, desenhando a esteira nova inteira, né? Então, eh, nós a gente entende aqui e a sua disponibilidade para ajudar sempre que a gente procura, eh, ela supre aí a ausência. Pode ficar tranquilo. Boa. Então, beleza, gente. Valeu. Boa boa tarde para todos aí. Se não nos falarmos mais, ah, nós nós vamos nos falar mais uma vez ainda, né? Tem a agenda do Gu assim que vem. Mas bom final de semana já adiantando.

**Natan Rodrigues De Oliveira:** Valeu, gente.

**Erika Miwa Takahama:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** Boa tarde para vocês.

**Renata Dias Batista:** Cadê, gente?

**Erika Miwa Takahama:** gente.

**Henrique Luiz Sousa:** gente. Tchau.

**Erika Miwa Takahama:** Vamos na semana.

**Henrique Luiz Sousa:** Tchau.

**Erika Miwa Takahama:** Yeah.

**Natan Rodrigues De Oliveira:** Co?

**Maicon Barbosa Fiuza:** Valeu,

  
  

### A transcrição foi encerrada após 00:53:38

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
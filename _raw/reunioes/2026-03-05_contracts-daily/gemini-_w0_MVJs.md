# ð Observações  

 5 de mar. de 2026

## \[Contracts\] Daily

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=Y29lb2Jic29yN2xmYmdwMGdtdm40YXQ4N2dfMjAyNjAzMDVUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.el4qx2fa51he) 

  

### Resumo

Henrique Luiz Sousa mencionou a reorganização de sua agenda, enquanto Renata Dias Batista informou sobre a ausência de entregas e um *code review* com Maicon Barbosa Fiuza, que está investigando o uso da anotação 'trace' na instrumentalização. Natan Rodrigues De Oliveira compartilhou que realizou um estudo inicial do card de validação de contratos e aguarda o *feedback* de Guilherme Malinski. Natan Rodrigues De Oliveira também levantou o desafio de integrar o projeto Cartão de Crédito na nova arquitetura via LAP, e a equipe, incluindo Guilherme Malinski e Henrique Luiz Sousa, discutiu soluções, como mapear os campos da LAP e negociar o uso de uma API V2 para novas integrações, mantendo o legado de Autoecot em uma API dedicada (V1). A equipe decidiu que Natan Rodrigues De Oliveira mapeará os campos necessários para a LAP, e Guilherme Malinski agendará uma reunião com Aurélio e a equipe de Autoecot para discutir as propostas de solução.

### Detalhes

  - **Reorganização de Agenda e Sinergia da Equipe**: A reunião começou com comentários sobre o alinhamento da equipe e a sinergia já existente, facilitando a fase de aceleração da concepção do time, conforme o processo discutido ([00:00:00](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.k7izdq6k9ud0)). Henrique Luiz Sousa mencionou que sua agenda tem estado caótica devido ao processo de reorganização, mas espera melhorias na próxima semana, quando terá mais tempo para organizar suas tarefas ([00:02:48](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.5hxxx6p9qjjt)).
  - **Atualizações de Entregas e Code Review**: Renata Dias Batista compartilhou que não houve entregas de ontem para hoje, mas mencionou um code review com Maicon Barbosa Fiuza para a instrumentalização de consumidores e uma tarefa pendente com Natan Rodrigues De Oliveira para validar o componente de contratos para Bus. Maicon Barbosa Fiuza confirmou que a tarefa de instrumentação está em andamento, investigando o funcionamento dos \*controllers\* para decidir sobre o uso da anotação 'trace' ([00:05:31](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.3dbs7e6u849)).
  - **Progresso na Validação de Componentes e Feedback**: Natan Rodrigues De Oliveira informou que realizou um estudo inicial sobre o card de validação de contratos para Bus, identificando pendências e documentação relevante, e agora aguarda o feedback de Guilherme Malinski sobre se são necessárias investigações adicionais ([00:05:31](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.3dbs7e6u849)). Guilherme Malinski disse que daria uma olhada no card ainda hoje e deixaria um comentário, pois seu dia anterior foi consumido por reuniões ([00:06:42](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.fhcnpd8t1sax)).
  - **Desafio de Integração com Nova Arquitetura para Cartão de Crédito**: Natan Rodrigues De Oliveira levantou um ponto crucial sobre a subida do projeto de Cartão de Crédito, que está pronto, mas Aurélio sugere que seja integrado usando a nova arquitetura, o que implica buscar todas as informações via LAP (Language Agnostic Protocol) ([00:07:42](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.m5lw0rz95hww)). O problema é que o sistema Autoecot atualmente não passa pela nova esteira e, se tiver que usar a LAP, as informações necessárias não estão disponíveis lá, o que criaria impactos no tempo de entrega ([00:08:54](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.5zrb7agm6c05)).
  - **Estratégias de Solução para a Integração da LAP**: A equipe discutiu as implicações de forçar Autoecot a aderir à nova arquitetura, que busca dados apenas na LAP, e a dificuldade de ajustar a esteira antiga ([00:09:39](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.784pq650izqf)). Guilherme Malinski sugeriu levantar todas as informações que precisam estar na LAP e conversar com a equipe responsável para estimar o esforço de adicioná-las, enquanto Henrique Luiz Sousa enfatizou que o ideal seria negociar com a esteira antiga para que ela forneça essas informações ([00:10:59](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.g7nom6jawkov)).
  - **Proposta de API V2 para Gerenciamento de Esteiras**: Natan Rodrigues De Oliveira propôs que, para evitar perder o trabalho de meses, a equipe suba o projeto como está e crie um \*endpoint\* V2 para futuras integrações já na nova arquitetura, mantendo o legado de Autoecot em uma API dedicada ([00:13:13](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.84z3wtpn4183)) ([00:15:34](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.om147t3tmea5)). Guilherme Malinski apoiou a ideia, argumentando que a arquitetura antiga de Autoecot tem data para ser descontinuada, e a nova abordagem garantiria que os novos produtos já nasçam com a integração correta ([00:14:35](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.6vauq2o59wv5)).
  - **Próximos Passos para Negociação com Stakeholders**: A equipe decidiu adotar a estratégia de levantar os campos necessários e levar o problema para uma reunião conjunta. Natan Rodrigues De Oliveira ficou responsável por mapear todos os campos necessários que deveriam estar na LAP, e Guilherme Malinski deve agendar uma call com Aurélio e o pessoal de Autoecot para discutir as propostas de solução, incluindo a manutenção de uma API legada (V1) e a criação da API V2 ([00:16:44](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.9r31713mblak)).
  - **Agenda Futura para Refinamento e Adaptação Multi-Produto**: Natan Rodrigues De Oliveira informou que está preparando um levantamento para o novo Contracts e agendou uma reunião para amanhã para refinar o projeto em conjunto, abordando dois pontos importantes. Os tópicos incluem a nova dinâmica de CCBs (Change Control Boards), especificamente o "CCB mãe" (domínio interno), e a evolução da esteira para conseguir adaptar e suportar múltiplos produtos, dado que a primeira entrega foi muito específica para Autoecot ([00:17:47](https://docs.google.com/document/d/1MnxS1qjf5FfSE5xa5b5jbiwUsLx7a9qf838_w0_MVJs/edit?ouid=108913238464406425154#heading=h.fby4a3vvewxl)).

### Próximas etapas sugeridas

  - Guilherme Malinski dará uma olhada na resposta que Natan Rodrigues De Oliveira colocou no card e deixará um comentário.
  - Renata Dias Batista fará o acompanhamento do PR que colocou em code review, verificando o que não passou na pipeline.
  - Natan Rodrigues De Oliveira levantará todos os campos que precisam estar na LAP e compartilhará com o grupo para discutir com a equipe de Auto Equity.
  - Guilherme Malinski agendará uma call com Aurélio e o pessoal de Auto Equity para discutir a necessidade de incluir informações na LAP ou a viabilidade de criar uma API V2.
  - Natan Rodrigues De Oliveira fará o refinamento do novo contracts junto com a equipe em uma agenda marcada para amanhã.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=HSadkw-WWwEwaSYGUDPZDxIPOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 5 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** A gente se despedido para se encontrar de  
**Natan Rodrigues De Oliveira:** Verdade.  
**Maicon Barbosa Fiuza:** novo.  
**Natan Rodrigues De Oliveira:** Verdade. Esqueci da dele. Inclusive eu tinha e eu eu ia propor da gente ficar lá, mas tem a Érica também,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** É verdade.  
**Natan Rodrigues De Oliveira:** Pode ser que ela entre aqui.  
**Henrique Luiz Sousa:** E o Aurélio tá na agenda também, né?  
**Natan Rodrigues De Oliveira:** E o Auréli,  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** verdade.  
**Henrique Luiz Sousa:** E aí, gente, quanto tempo, hein?  
**Natan Rodrigues De Oliveira:** O Marcon comentando, a gente se despedindo lá, sendo que a gente só ia trocar de sala.  
**Henrique Luiz Sousa:** Pô, pior que eu esqueci da daily também, cara. Eu achei que era de trust agora. Ai ai.  
**Natan Rodrigues De Oliveira:** Ô, legal. Estamos todo eh estamos todo mundo bem alinhado, né?  
**Henrique Luiz Sousa:** Sim. É,  
**Natan Rodrigues De Oliveira:** Pouquíssima  
**Henrique Luiz Sousa:** é, foi, né?  
**Natan Rodrigues De Oliveira:** divergência.  
**Henrique Luiz Sousa:** Foi bem interessante ver que todo mundo tá com a visão bem bem semelhante assim,  
   
 

### 00:00:56

   
**Natan Rodrigues De Oliveira:** É.  
**Henrique Luiz Sousa:** desde desde o de propósito do time ali, a visão, né, até o os processos, o que precisa, definition of, definition of, né? Tem bem legal. Essa essa cerimônia que a gente fez, ela é uma cerimônia que ela serve para acelerar a concepção de times, né? Então, quando a gente faz toda aquela conversa de acordos, a gente consegue ter ter combinados bem definidos e e evita conflitos que podem que normalmente acontecem quando um time tá sendo formado, né? Então, no caso de vocês, vocês três já estavam em um em um time, então vocês já tin já têm uma uma sinergia, né? Que eh eu e o Gui, nós estamos chegando. Então essa esse essa agenda ela nos coloca, né, em no mesmo ponto ali,  
**Maicon Barbosa Fiuza:** Ка.  
**Henrique Luiz Sousa:** nos ajuda a a já a andar alguns degraus ali de novos times, né? Mas é bem interessante, mas acho que essa a nossa, foi uma das mais fáceis que eu já que eu já participei graças a à sinergia que vocês já têm aí trabalhando juntos.  
**Natan Rodrigues De Oliveira:** É isso é massa mesmo.  
**Henrique Luiz Sousa:** Yeah.  
**Renata Dias Batista:** Aguard o Guinhos ou não?  
   
 

### 00:02:48

   
**Henrique Luiz Sousa:** Vou dar um ping nele aqui no slack. Pera aí. Kom. Gente, essa todo esse processo de reorganização tornou a minha minha agenda uma loucura nessas últimas duas semanas. Vocês não têm noção. Hoje, hoje, para vocês terem uma ideia, eu tive livre das 9 às 9:30. Cadê? Aqui, aqui, né? Das 9 às 9:30. Agora a minha última agenda termina meio-dia. Depois eu tenho da de 1 a 1:30 sem agenda. Depois as a partir das duas eu vou até às 6 com reuniões,  
**Natan Rodrigues De Oliveira:** Nossa.  
**Maicon Barbosa Fiuza:** Eita.  
**Henrique Luiz Sousa:** tá?  
**Renata Dias Batista:** Nossa,  
**Henrique Luiz Sousa:** Uma loucura.  
**Renata Dias Batista:** aja café muito.  
**Natan Rodrigues De Oliveira:** Nossa.  
**Henrique Luiz Sousa:** Aja café.  
**Renata Dias Batista:** Mas depois vai melhorar, né?  
**Henrique Luiz Sousa:** Eh,  
**Renata Dias Batista:** É só até estruturar tudo.  
**Henrique Luiz Sousa:** é, tem sido.  
**Renata Dias Batista:** Fica  
**Henrique Luiz Sousa:** Eh, eu, eu,  
**Renata Dias Batista:** assim.  
**Henrique Luiz Sousa:** eu tenho a esperança que sim.  
   
 

### 00:04:25

   
**Henrique Luiz Sousa:** As duas últimas semanas foram bem caóticas. A semana que vem já tem o imperson, aí a minha agenda já tá já está um pouco melhor, aí eu vou conseguir ter ter um pouco mais de tempo para organizar tudo que eu que eu preciso. Mas essa essa semana e a semana  
**Renata Dias Batista:** Mm.  
**Henrique Luiz Sousa:** passada,  
**Natan Rodrigues De Oliveira:** A sua entrega de hoje é reunião. Então,  
**Henrique Luiz Sousa:** Exato. É, é, é reunião, cara.  
**Natan Rodrigues De Oliveira:** o entregável de hoje é  
**Henrique Luiz Sousa:** Não, não,  
**Natan Rodrigues De Oliveira:** reunião.  
**Henrique Luiz Sousa:** pera aí, não é assim. Eu tenho um monte de entregáveis e tem coisa que eu tenho que fazer hoje ainda. Então,  
**Natan Rodrigues De Oliveira:** Nossa.  
**Henrique Luiz Sousa:** ou eu vou ter que fazer na hora do almoço ou depois das se vou mexer.  
**Natan Rodrigues De Oliveira:** Nossa.  
**Henrique Luiz Sousa:** Eu eu até coloquei no horário lá que às vezes eu fico até até umas 7 e pouco, né? Porque acaba que eh após às 6 que eu consigo dar vazão ali em em responder slack. Eh, slack eu ainda respondo durante o dia, né? Mas eh atividades que eu tenho que executar aí é nesses horários que eu vou puxando, e-mail e e reporte e tudo mais.  
   
 

### 00:05:31

   
**Henrique Luiz Sousa:** doideira.  
**Natan Rodrigues De Oliveira:** M.  
**Renata Dias Batista:** É,  
**Henrique Luiz Sousa:** Mas vai melhorar semana que vem eu vou ter ter agenda de novo.  
**Renata Dias Batista:** tomara. Ã, de entrega aqui, acho que a gente não teve nenhuma, né, de ontem para hoje. Ã, code review, a gente tem uma aqui com Michael instrumental carca com os consumers, tá? Code review.  
**Maicon Barbosa Fiuza:** Boa. Esse cara já tá com os approves ali. Eu vou subir ele agora com a banda dele. Aí vou dar uma acompanhada ali para ver se já começa a pipocar ali o no trace.  
**Renata Dias Batista:** Uhum. Aqui enduem com Nathan tem validar o componente de contracts para Bus.  
**Natan Rodrigues De Oliveira:** Ô, ô, rei, você pode scrollar, por favor, aí para baixo? Beleza. Ô, ô, Gui, eu eu coloquei essa resposta no card, tá? Eu dei um primeiro estudo ali, levantei eh quais são as pendências que a gente tem, algumas coisinhas que eu encontrei também, documentação sobre como as Bus podem adicionar eh o o nosso microfrontend também já tem produzido lá no próprio repositório, então a gente tá safe com relação a isso.  
   
 

### 00:06:42

   
**Natan Rodrigues De Oliveira:** Aí eu queria saber se tem mais alguma algum ponto que você precisa que eu que eu investigue ou a gente pode fechar o card.  
**Guilherme Malinski:** Não, boa. Eu vou dar uma olhadinha ali, Natã. Aí eu deixo no comentário, então. Fechou? Eu não não consegui olhar,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** fiquei fiquei igual o Henrique ontem, só na agenda lá, não dava tempo de fazer nada, mano. Aí eu vou dar uma olhadinha hoje, agora na parte da Te agradeço.  
**Natan Rodrigues De Oliveira:** Perfeito, mano. Valeu. Estamos junto.  
**Renata Dias Batista:** Ah, com Michaém instrumentar os principais end points e os  
**Maicon Barbosa Fiuza:** Boa.  
**Renata Dias Batista:** gaters.  
**Maicon Barbosa Fiuza:** Esse cara tod uma investigada de como funciona as controllers ali que aparecem no data do Dog, porque a gente tava na utilizando a hashtag a anotação trace, né, para aparecer nos outros campos, só que nessas controllas aparecem. Eu fiquei meio toda uma investigada para entender ali como funciona esse cara mais a fundo para ver se eu utilizo a trace ou não, né, nesse nesse caso. Mas sigo, sigo neles.  
   
 

### 00:07:42

   
**Renata Dias Batista:** Uhum.  
**Natan Rodrigues De Oliveira:** Eu  
**Renata Dias Batista:** O meu, na verdade, antes, um pouquinho antes aqui da reunião, eu coloquei lá o o BR, então ele tá conto de review. Eh, e aí assim que olharem, acho que os testes na minha máquina passou, na pipe não tinha passado, então eu tô olhando ali qual que não passou e por enquanto eh vai fazendo ali o PR do desse código. E acho que é isso. Alguém, algum recado, alguma coisa?  
**Natan Rodrigues De Oliveira:** tenho, gente, eh, enquanto eu tô esperando aí o o Gui dar um feedback sobre o card, eu tô olhando outras coisas em paralelo, né, principalmente ali com relação a a cartão de crédito. E aí o Aurélio também conversou com a gente ontem, né? Ô Henrique, até para você ficar sabendo aí, né? Eh, a gente precisa, acho que subir de acordo com a nova arquitetura. Não sei como é que ficaria a negociação desse ponto, né? Porque tá tudo pronto já, só falta subir mesmo. Só que o Aurélio comentou que a gente precisa subir já com a nova arquitetura. Isso tem vários impactos, né?  
   
 

### 00:08:54

   
**Natan Rodrigues De Oliveira:** Aqui pra gente, não sei se Mael e Renata concordam, aqui pra gente não sei se vai ter um impacto tão grande, porém autoecot atualmente não passa pela noiteira, então como é que eles iriam se integrar com a gente, né? Acho que é um ponto de avaliação com relação ao tempo de entrega  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** mesmo.  
**Henrique Luiz Sousa:** Eh, eu não entendi bem o que significa subir com a nova arquitetura.  
**Natan Rodrigues De Oliveira:** Eh, usar LAP para tudo,  
**Maicon Barbosa Fiuza:** Humum.  
**Natan Rodrigues De Oliveira:** a gente buscar por meio da LAP.  
**Henrique Luiz Sousa:** Hum.  
**Maicon Barbosa Fiuza:** Tem alguns campos no contrato que a gente tinha definido lá atrás com AutoCT,  
**Henrique Luiz Sousa:** Tá. Ah,  
**Maicon Barbosa Fiuza:** que o Aurélio falou que eles têm que ser buscados a partir da LAP.  
**Henrique Luiz Sousa:** tá.  
**Maicon Barbosa Fiuza:** Aí eu acho que hoje em dia não se tem na Lap esses  
**Henrique Luiz Sousa:** Ah, que aí é é aquele caso do acquisition que acquisition ID que vocês tinham comentado,  
**Maicon Barbosa Fiuza:** campos.  
**Natan Rodrigues De Oliveira:** Não só,  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** mas tudo assim,  
**Maicon Barbosa Fiuza:** Mais coisas.  
   
 

### 00:09:39

   
**Natan Rodrigues De Oliveira:** tudo, tudo, tudo. Basicamente a gente só iria receber a LAP aqui do nosso lado e outras coisas que a gente precisasse que não tivessem na  
**Henrique Luiz Sousa:** Tá.  
**Natan Rodrigues De Oliveira:** Láp.  
**Henrique Luiz Sousa:** Uhum. E aí a esteira antiga de auto equity não suportaria  
**Natan Rodrigues De Oliveira:** Eu eu entendo que não,  
**Henrique Luiz Sousa:** isso.  
**Natan Rodrigues De Oliveira:** porque muit muitas coisas eles precisam passar paraa gente porque não tem na LAP. E outras coisas, como a própria busca de a própria busca de score, eles fazem pelo acquisition ID. É uma é um outro ID. Esse ID tem na LAP, mas é uma informação que o que o Aurélio falou que a gente não poderia usar porque ela vai sair.  
**Henrique Luiz Sousa:** Tá bom. Eh, mas aí o o ponto é, então, a LAP precisa receber as informa essas informações para que a gente pegue só na Láp, certo?  
**Natan Rodrigues De Oliveira:** Então, pelo que eu entendi, sim.  
**Henrique Luiz Sousa:** Uhum. Tá. E aí, então nesse caso aí aí a a nova esteira já vai alimentar a LAP com essas informações, mas a esteira velha não. Aí ou a gente negocia, o ideal é a gente puxar um papo então com a esteira antiga para eles fornecerem essa informação também, já que a gente não pode ter conhecer contextos externos.  
   
 

### 00:10:59

   
**Henrique Luiz Sousa:** Fala aí, Gui.  
**Guilherme Malinski:** É isso que eu ia comentar. Eh, talvez dá paraa gente levantar todas as informações que a gente precisaria que tivesse na LAP e aí eu já posso até tentar falar com o pessoal daqui a pouquinho que eu vou ter a daily lá com eles para ver o esforço que dá que a gente teria que ter para poder mandar essas informações lá paraa Lap, né? E parar de consultar de outros IDs aqui que nem o Natã trouxe, né? Ou é que eu acho que é o que o Aurélio não quer, né? que fique duas esteiras rodando aí em produção, né? Uma pra nova arquitetura, que daí consulta da Lap antiga mantém o que é, né? Que aquí ID, enfim, as outras coisas que a gente já usa lá, né? Mas eu acho que é isso que ele não quer, né, Natã? Que fique duas esteiras consultando de lugares diferentes,  
**Natan Rodrigues De Oliveira:** Isso,  
**Guilherme Malinski:** né? Porque pra nova arquitetura tudo bem,  
**Natan Rodrigues De Oliveira:** isso.  
**Guilherme Malinski:** já nascer na Lap, eu entendi. Eu só não, eu é que daí ia ter que ter o esforço lá de alta, eu acho, né, para ajustar,  
   
 

### 00:11:57

   
**Natan Rodrigues De Oliveira:** Esse é o ponto.  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** É, mas se é se é um ponto que o Aurélio já tá trazendo aqui, quase uma diretiva aí, né, vamos dizer assim, a gente precisa negociar,  
**Natan Rodrigues De Oliveira:** Mhm.  
**Henrique Luiz Sousa:** vamos tentar ver o que que dá, eh, vamos chamar auto e aí acho que vale a gente mapear, eu não sei se já tem mapeado todos os essas informações, ô, ô, Natã, Mas eh levanta isso, compartilha com a gente e vamos puxar aí. O Gui pode, o Gui já começa a falar com o pessoal lá sobre esse tema e na pior das hipóteses a gente puxa uma agenda junto com o Aurélio, agente Alto e Aurélio, pra gente achar uma uma solução, né? Do nosso lado, a gente pode até fazer um mantenha a esteira antiga de auto ainda consultando do jeito que tá e para todos os novos os novos produtos, a gente já recupera essa informação da Lap, né? Mas eh o entendo também que o ideal seria que auto já fornecesse nesse formato esperado.  
**Natan Rodrigues De Oliveira:** Então, a gente até teve uma conversa com isso lá no no passado e eu tinha entendido que para ele seria muito complicado, principalmente para tentar manejar clientes antigos com os clientes novos dentro de uma mesma esteira, entendeu?  
   
 

### 00:13:13

   
**Natan Rodrigues De Oliveira:** Então assim, o que eu o que eu tinha entendido que seria melhor pra gente e para alto, enfim, para para acreditas como todo, pra gente não perder esse trabalho de dois três meses aí que a gente veio fazendo, talvez a gente possa subir do jeito que tá e a parte a gente cria um end point V2 para fazer todas essas integrações já na nova esteira. Então, quem viera a partir da nova esteira, a gente garante pelo end point só, porque o que o Aurélio comentou é, a gente não pode ficar com vários fluxos aqui dentro do contracts de acordo com cada produto, de acordo com cada esteira, beleza? a gente só teria três esteiras. Então, a esteira de benefícios atual, que é específica de benefícios, essa nova esteira que a gente tá subindo, que em teoria seria multiprodutos, mas a gente ainda estaria buscando por outros IDs e uma terceira esteira que todo mundo entraria por ela no futuro. A gente pode tentar negociar mais por esse sentido também, porque a gente não perde o trabalho, entendeu? Foi esse o ponto.  
**Guilherme Malinski:** É, e até pensando, eh, eu não sei se isso é uma evolução também para alto, porque, eh, lá, como tá tendo essa nova arquitetura, né, deles priorizarem aos serviços, esse todo o desenho do zero que eles já estão fazendo por lá, essa essa estrutura antiga, que é o que tá ficando hoje até o fim do ano lá, né, deve permanecer o backoffice e do jeito que é hoje lá o auto serviço, a galera não vai mexer em mais nada naquele formato para evoluir,  
   
 

### 00:14:35

   
**Guilherme Malinski:** vai ser só esforço.  
**Natan Rodrigues De Oliveira:** Bom,  
**Guilherme Malinski:** curso para nova arquitetura, sabe? Tudo no para nova arquitetura. E aí, tipo, já meio que já tem uma data de validade também, sabe, para essa arquitetura que hoje tá usando um acquisition ID lá para trafegar as informações. Então, gostei também, ô Natã, porque daí seria o melhor, talvez, sabe? A gente a partir da nova arquitetura a gente já integra do jeito que tem que ser, né? já nasce do jeito certo. E aí talvez o antigo a gente tenta negociar para permanecer assim, dado que já vai acabar em algum momento, sabe? Enfim,  
**Natan Rodrigues De Oliveira:** É, boa, boa. Não, ô, ô, ô, Gui, tava mais por esse lado mesmo. Para mim, para, para mim tem duas soluções. Ou a gente sobe esse end point, eh, passando o auto legado só ele e a gente constrói um novo, ou a gente mantém lá no banquinho. Mas aí seria jogar fora, né, três meses aí de trabalho. Mas eu prefiro jogar três meses de trabalho fora do que ter que insistir numa coisa que no final do ano vai morrer.  
   
 

### 00:15:34

   
**Natan Rodrigues De Oliveira:** Eh, ficar mais um mês codificando, adaptando, tal. Então eu iria por esses dois caminhos. Eu prefiro só subir mesmo que a gente tem. Isso.  
**Henrique Luiz Sousa:** É, essa, só um detalhe, essas alterações elas não vão morrer do nosso lado, porque todo mundo que for utilizar vai passar a a a utilizar nesse formato que a gente vai virar, né? Então, eh, eu digo, eh, todo mundo vai precisar alimentar a LAP, porque a LAP vai ser a fonte de informação para nós. Então, do nosso lado, não morreria se a gente tivesse que fazer esse essa alteração.  
**Natan Rodrigues De Oliveira:** É, é concordo.  
**Henrique Luiz Sousa:** O que morreria seria lá em alto, que é a parte de o catlo deles lá que que vai sustentar, né? Mas boa, eu gosto da eu gosto da abordagem também da gente subir uma API V2 ali e mantém essa API legada para alto.  
**Natan Rodrigues De Oliveira:** Eu  
**Henrique Luiz Sousa:** Só que nós acho que vamos precisar bater mais um papo com o Aurélio aí para validar esse caminho com ele. Aí eu não sei se você já já tinha abordado esse tema com ele também,  
**Natan Rodrigues De Oliveira:** não. Se for para Não, eu não.  
   
 

### 00:16:44

   
**Henrique Luiz Sousa:** não?  
**Natan Rodrigues De Oliveira:** Mus  
**Guilherme Malinski:** Aí acho que aquela primeira sugestão daí que faz sentido, talvez a gente levante então que que teria que ajustar. Aí a gente já marca uma cal com todo mundo, o Aurélio,  
**Henrique Luiz Sousa:** Угуm.  
**Guilherme Malinski:** aí eu chamo a Bel lá que é a nossa CL lá de Catelhol, o Malvar também que já tem visão da estrutura ali também da arquitetura do time. E aí a gente discute todo mundo junto, sabe? melhor forma para ficar todo mundo bem alinhadinho lá, para não fugir muito da do direcional do Aurélio tal, pra gente ter todo mundo,  
**Natan Rodrigues De Oliveira:** Eu  
**Guilherme Malinski:** todo mundo indo pro mesmo lugar, né, para não ficar  
**Henrique Luiz Sousa:** É, acho que é uma boa. Eh, vamos fazer essa estratégia.  
**Natan Rodrigues De Oliveira:** faço isso.  
**Henrique Luiz Sousa:** Eh, Natã, levanta, por favor, esses esses todos esses campos, né? E aí a gente tenta pegar o todos eles, né? Tenta ver se consegue já levantar tudo. Ah, o Gui puxa essa cal com o Aurélio e com o pessoal de alto também. E a gente leva para eles o problema que o Aurélio trouxe aqui para nós, né?  
   
 

### 00:17:47

   
**Henrique Luiz Sousa:** Falou, a gente na na nossa em contracts não vamos olhar mais para eh para outras aplicações, né? A Praquisition e entre outros contextos, nós precisamos dessas informações na LAP. Eh, com isso eh a gente precisa ou de uma alteração aí ou a gente viabiliza o caminho. E aí a gente pode levar as nossas propostas de solução, né? Então, a proposta, segundo o Aurélio, é que Auto passe adicionar essas informações. A nossa proposta é manter criar um o end point V2 e manter esse end pointado para alto para ter menor impacto. E vamos ver com com qual conclusão saímos de lá.  
**Natan Rodrigues De Oliveira:** Beleza? E só para terminar também um outro ponto que eu queria trazer, gente, eu tô eu tô fazendo uma espécie de levantamento aqui para essa para esse novo contrix, né, que a gente tá construindo e tem que adaptar, mas eu não vou refinar sozinho, tá? Amanhã eu mandei uma agenda para todo mundo aqui, a gente vai refinar junto, eu acho importante. Eu só tô mesmo levantando as coisas para levar amanhã tudo certinho, pra gente não perder tempo coletando coisas, né? A gente evitar esse overhead, mas aí a gente refina amanhã. Aí amanhã a gente vai falar de dois pontos. Eu acho que uma agenda só talvez não dê, mas a gente vai falar da dinâmica de de a nova dinâmica de CCBs, né, com CCB mãe, que vai ser um domínio nosso. E a gente vai falar também da da evolução dessa nova esteira que a gente tá construindo para conseguir adaptar multiprodutos, porque a gente fez essa primeira entrega só para Auto equity, é muito específico de Autoecot, aí a gente desenha amanhã também para multiprodutos. Eu chamei a essa agenda para amanhã para isso, tá?  
   
 

### A transcrição foi encerrada após 00:20:05

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
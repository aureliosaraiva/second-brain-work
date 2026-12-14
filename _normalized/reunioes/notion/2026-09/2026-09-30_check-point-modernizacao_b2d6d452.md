---
title: Check point Modernização
date: 2026-09-30
datetime_madrid: "2026-09-30 14:30"
datetime_brt: "2026-09-30 09:30"
source: notion-meeting-notes
notion_page_id: 3ebed3be185b8104b09ff7a3b2d6d452
notion_url: "https://app.notion.com/p/3ebed3be185b8104b09ff7a3b2d6d452"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5952
raw: _raw/reunioes/2026-09-30_check-point-modernizacao/notion-b2d6d452.md
raw_id: reu-2026-09-30-check-point-modernizacao-3
---

# Check point Modernização

## Resumo

### Tarefas
- [ ] Antecipar tarefa do comercial para antes da assinatura (tela de resumo) para casos com IQ
- [ ] Validar mudança de fluxo com formalização
- [ ] Adicionar texto enfático sobre IQ na tela de oferta como quick win
- [ ] Implementar solução ideal: pegar valor de acquisition e apresentar na tela de oferta
- [ ] Adicionar linha de "pagos" no acompanhamento de métricas
- [ ] Dar deep dive no OTP e investigar entregabilidade de e-mails
- [ ] Consolidar dados do Sendgrid e criar dashboard de entregabilidade
- [ ] Resolver separação de pool de IP para OTP (transacional vs relacional)
- [ ] Implementar botão de copiar todos os dados
- [ ] Implementar permissão para editar dados do cliente (endereço, telefone, e-mail, atividade profissional)
- [ ] Separar edição de chave PIX como item independente
- [ ] Implementar edição de nome do cliente
- [ ] Implementar funcionalidade de reabrir tarefa
- [ ] Adicionar calculadora em todas as etapas
- [ ] Remover acesso do comercial a documentos de crivo
- [ ] Compartilhar apresentação de Home Equity no canal e incluir pontos-chave
- [ ] Alocar Eduardo Leonardo part-time entre Rome e Core Components
- [ ] Alocar Felipe L com dedicação fixa, saindo de orchestration
- [ ] Alocar mais dois desenvolvedores (um de orchestration, um de trust)
### Progresso
- **Clientes com IQ externo elegíveis desde sexta-feira**
	- 11 contratos assinados, 3 sem IQ seguiram direto e foram pagos
	- 3 clientes toparam seguir após contato do comercial
	- Alguns clientes foram perdidos no processo pós-assinatura
- **Conversão melhorando na semana**
	- Dia anterior teve 10 assinaturas
	- Credit range melhorando
	- Na produção: 7.8% em relação a quem escolheu proposta (superaria baseline)
- **Processo com formalização ajustado na segunda-feira**
	- Começaram a aprovar mais vídeos que estavam sendo rejeitados indevidamente
- **Carteira do comercial em desenvolvimento**
	- Consultor já consegue puxar direto na Twilio
- **Levantamento de features do MDO concluído**
	- 17 itens mapeados, algumas já concluídas, 12 itens restantes priorizados
### Bloqueios
- **Quebra de expectativa do cliente com IQ**
	- Cliente descobre valor diferente após assinatura
	- Não é possível editar valor desejado em conta após assinatura
	- Casos onde IQ é maior que valor solicitado são inviáveis
- **OTP oscilando com performance inconsistente**
	- Ontem: 38 usuários chegaram, apenas 26 seguirem
	- Média última quinzena: 73%
	- OTPs compartilham pool de IP com comunicações relacionais, afetando reputação
- **Impossibilidade de editar dados do cliente**
	- Nome divergente é motivo de recusa pela formalização
	- Casos acabam sendo descartados por falta de edição
- **Person V1 vs V2**
	- Modernização ainda usa V1
	- V2 só é usada após assinatura do contrato
	- Restrição existe porque dados vêm da Acquisition não validados
- **Desafios de alocação para Q4**
	- Times desfrutos e período de férias (novembro/dezembro)
- **Migração do Redash para Databricks**
	- Preocupação com tempo de atualização de base

## Transcrição

Bom dia. Bom dia. Bom dia, gente. Bom dia. Bom dia.
Tudo isso vai dar uma anotação.
O Ro, você quer aproveitar para a gente passar na esteira de como um todo? E aí eu também queria falar sobre as features de comercial que no impôr São Aurélio tinha falado. Vamos fazer tudo que tem no MDO para o comercial, vamos fazer no portal de operações.
Aí eu fiz o mapeamento aqui e acho que vale a pena a gente refletir ali se vamos fazer tudo. Eu já fiz esse exercício com o Renan, mas queria compartilhar com vocês e aí... priorizar, né? Mas quer passar primeiro na esteira? Cê já atualizou hoje ou não? Não, só falando do funil. É, vou atualizar então rapidinho.
Anis falando que vai acabar o Redead, eu falei, como é que eu vou atualizar minha base? Ela vai estar no Databricks. Ela vai demorar, né? até lá a gente já migrou todo mundo, se Deus quiser né Ronaldo? Ah sim, eu não sei como é a conexão com o Databricks, mas espero que seja mais simples de fazer do que com...
O Ridesh. Boa. Deixa eu atualizar aqui rapidinho pra gente dar uma olhada. Mas eu vi que tá melhorando essa semana, né? Assim, tem aquela questão do I.Q. que poderia estar melhor. É isso, né? É, acho que ontem a gente teve um dia muito bom, a gente fechou acho que umas 10 assinaturas, mas foi o que eu falei, uma parte importante delas caiu.
pós assinatura. Agora a gente tem que mudar até o olhar, não dá para olhar para assinados, tem que olhar para pagos, porque pago e assinado era a mesma coisa, agora não necessariamente. Então, na sexta-feira a gente implantou para líderes com I.Q. externo estarem elegíveis, né? E aí a experiência da nova arquitetura tá um pouquinho diferente da antiga. Então, depois que o cliente assina o contrato...
que a gente vai pedir o boleto desse IKÊ e aí vai descontar, vai quitar o boleto, né, quitar o IKÊ e desconta esse valor do valor que ele vai receber em conta. E aí isso tá sendo um problema, porque daí o cliente, depois que assina, ele descobre que ao invés dele receber 10 mil, ele vai receber 5 mil, sei lá, entendeu? E aí o cliente não quer seguir
Por isso que o Ronaldo falou, eu não tenho que olhar mais assinatura, eu tenho que olhar pagos, né? E aí assim, a gente estava até discutindo de como melhorar essa experiência, então hoje na tela de resumo... Nem tá aparecendo hoje ainda, né, na tela de resumo. Eu acho que tá, acho que o professor colocou, eu acho. Tá, então na tela de resumo aparece lá que o veículo tá financiado, que a gente, que o comercial vai entrar em contato com ele pra solicitar esse boleto de quitação.
E aí, no momento que o comercial entra pedindo esse boleto, ele fala não, mas pera lá, eu quero receber tanto na minha conta. E aí não tem como editar esse valor que ele quer receber em conta e morre, o cliente morre. O comercial deve estar descartando e deve estar dando fallback. É, a gente pegou casos que o IKEA era maior que o Bolsa do Estado, ele também não comporta.
Então, a comunicação não está enfática o suficiente para o cliente antes da assinatura, que é onde ele pode mudar as coisas. É, daí o que a gente combinou ontem com o Renan, é como um quick win, na tela de oferta já colocar uma mensagem falando dessa questão do IQ.
Porque na experiência hoje a gente obtém o valor que ele informou no livre de fórmula de I.Q. e já apresenta uma oferta considerando esse valor. Então tá um pouquinho melhor a experiência na arquitetura atual. Aí, o primeiro passo de QQ, que é texta, tipo, eu jogo lá na tela de oferta pro cliente falando que vai ser descontado esse valor, então o cliente já poderia, tipo, opa, então eu tenho 10 mil aqui, deixa eu já colocar um valor.
diferentes, mas ainda isso pode ser que não resolva, porque cliente não lê texto, né, e segundo que o cliente às vezes não vai saber fazer essa conta, até pelo perfil dos clientes de autoexit. E aí, a melhoria seria a gente, de fato, pegar de acquisition esse valor e já apresentar em tela para o cliente, a gente fazer a conta pelo cliente e mostrar isso na tela de oferta.
Só que esses demoram um pouquinho mais, né, Rô, pelo que a gente viu com o Fernando. E aí a dúvida é, desliga aí o quê, deixa ligado, né? É... A gente tá um pouquinho nesse... A minha sugestão é, vamos colocar os textos com mais ênfase e ver como vai se comportar Até sexta, né? É, até sexta, e a gente avalia a decisão melhor aqui
Trazendo números, onde a gente assinou 11 contratos, desses 11, 3 não tinham EQ, então eles seguiram direto, a gente já pagou.
Caiu para o comercial entrar em contato, o comercial entrou em contato com todos, aparentemente, e três toparam seguir Aí a gente tem três em formalização e liberação, que é a etapa de validar o boleto O processo acaba ficando um pouco mais lento realmente, porque a gente tem que solicitar o boleto para a financeira, passar para a gente, isso não é...
Tão rápido quanto o cliente que não tem o I.Q., mas três clientes toparam seguir O problema é que a gente perdeu alguns aqui no caminho Então esse é meu ponto de preocupação, eu não sei o quanto isso é... Será que um quick win não seria tipo, o cliente que tiver Q, a gente vai mostrar na tela de resumo que tem esse Q. Todos os casos que tiverem Q, no momento da tela de resumo eu crio uma tarefa para comercial.
Tipo, eu estou criando a tarefa comercial, depois ele assina, certo, para pedir o boleto. Isso. Eu peço, eu ponho essa tarefa antes, na tela de resumo. para esses casos de quê? Porque daí o comercial vai entrar em contato e falar olha, é esse valor e tal. Daí ele vai falar, ah não, eu quero tanto na minha conta. Daí ele fala, então edita aí, entendeu? Isso é fácil de fazer, porque a gente pode pedir para a formalização pendenciar para o comercial.
Isso a gente já tem estrutura, é só saber se a gente quer fazer É, porque esses ditos caem para formalização Ah, estão caindo? Por que? Só se tiver. Eu acho que não, só se tiver alguma outra coisa. Só se ele não declarou equilíbrio. Tem caso que passa direto. A gente só está pedindo o boleto...
né, pro cliente e depois que ele já se tão cortando. Depois que assina, é, o que eu tô falando é, vamos antecipar essa tarefa do comercial pra pedir o boleto na tela de resumo, porque daí se o cliente quiser mudar o valor, ele consegue mudar lá na experiência agora, entendeu?
Também subiu na sexta isso. É, eu não sei se eu... Não necessariamente só tela de resumo, né, mas se a gente pudesse paralelizar esse processo, né, enquanto tá assinando o contrato, também, ou enquanto mais a gente puder... É, isso é antes de assinar, é. Antes aí pode interromper o cliente, o processo, né, que ele tá fazendo.
E ele ainda pode estar fazendo isso via agente, né. Eu acho que o tempo aí, por exemplo, até chegar a assinatura estava durando um bocadinho. Qual o digitário completo? Puts, não lembro. Eu ia chutar aqui 16 minutos, mas acho que não é isso, isso era de top-up, né? Esse é só de top-up, eu não sei... Depende muito do perfil ouro, perfil não-ouro? Não, mas a gente não tá saindo de dia, né? Porque, assim, é... Não, não. Então, assim, tipo, se a pessoa pegar o boleto ontem, né, e eu assinar hoje, o boleto tá válido ainda, correto?
Depende, depende da instituição. Às vezes vem no mesmo dia. Não, mas aí a gente poderia assumir talvez esse risco aí e ter que pegar um boleto novo depois. Isso, é o máximo que vai acontecer. Quando a gente desenhou esse processo, formalização defendeu muito com esse receio de...
o boleto vencer e tudo mais, eu não sei o quanto é comum o boleto vencer no mesmo dia tenho contato com isso, mas pensando na experiência do cliente, a gente tá num formato que a gente priorizou a nossa de evitar esse boleto vencido, mas eu acho que a gente prejudicou bastante o do cliente Fica claro, até ele pegar o boleto quanto... Às vezes o cliente não sabe nem o saldo devedor dele direito
É, mas Ronaldo, acho que um quick win pode ser isso Vamos alterar essa tarefa para antes de assinatura Porque daí se o cliente assinar, tipo, o consultor vai estar em linha com o cliente Ele vai fazer a confirmação de valores com o cliente, que é a tela de resumo. Aí ele vai explicar do IK, entendeu? E aí o cliente vai falar, não, eu quero outro. Aí ele vai editar, já vai voltar e aparecer um novo valor pra ele.
E aí ele vai seguir pra assinatura. O consultor vem em mim e fala Beleza, assina aí, agora me manda o boleto, entendeu? É, se o boleto vencer, a gente tem tratamento? É Não, mas não vai vencer, entendeu? Porque, tipo, vai estar no fluxo que é hoje, assim, ele assinou, a gente pede o boleto. É que não dá pra garantir que ele vai...
assinar imediatamente. Você não tem certeza, se pode assinar imediatamente, pode não assinar. Ah, mas acho que provavelmente vai assinar, vai estar em linha lá com ele, né? E aí a gente teria que adaptar o agente também nesse sentido né por enquanto Eu acho melhor esse formato que a gente pediu antes, tá? Ah não, assim, o melhor é na tela de oferta, assim, eu tô falando como se fosse pra agora.
Antes revisão mesmo, eu concordo com você, pra mim é melhor Ah tá Você tem que ver o ruído com formalização
Eu acho que não vai ter. Por mim é a melhor experiência. A gente vai manter o fluxo. A questão é que o comercial vai falar com o cliente antes dele assinar, ao invés de depois de assinar.
Eu posso validar com cor ali. Não tem problema. Dá um check. Eu acho que só mudar essa parte, eu acho que é simples do ponto de vista da orquestração só, né? Isso, é o momento da tarefa do comercial, que daí muda de assinatura para resumo. E aí, tem como a gente priorizar isso na Zorro, lá, pra aparecer no... Opa! É que tá na planilha ainda, né? Tá na planilha, não tá na Zorro ainda, né?
É, eu vejo quando é na hora de sinalizar alguma coisa que esse caso tá em resumo pra eles priorizarem o atendimento. Mas eu iria desse jeito, tá? Acho que tanto que rolou, até conversei com o Renan, a gente especulou um pouco, desenhou alguma coisa de antecipar e tudo mais, mas acabou que a gente seguiu por esse caminho de...
é colocado para depois mesmo e ele já deve estar endereçando o texto mas fechou acho que acho que não rodou a base aqui mas eu acho que a base atualizada com ontem até as 18 tá bom mostra aí vai que tá rodando aqui a query ainda
Mas eu acho que o resumo é bem isso, a gente está vendo uma credit range melhor, mas tem esses, que é provavelmente agora a gente e o IK, só que poderia estar melhor porque o IK tem um monte de cliente caindo. essa quebra de expectativa, ou até que é inviável, porque o valor do IKEA é maior do que o que ele tinha solicitado. Aí a gente discutiu aqui uma solução ali a curto prazo, e aí a gente depois vai fazer uma...
solução para na tela de oferta ele já vê esse valor, né? Por exemplo, fechamos mais um ontem, desde a foto que tá aqui, né? Então, a gente fechou 10 na visão... safra de ontem e 11 na visão produção, um cliente do dia anterior, olhando pelo Datadog. Só nessa visão que tá aqui, né, a gente já estaria com...
4.3 no dia de ontem, se a gente tivesse fechado todo mundo, né? Uma parte desses leaders aqui não foram 9, foram 6, vai, que avançaram. Se fossem realmente os 9 a gente tinha fechado em 4.3 dos 210 que chegaram lá no topo, lá no bascêm, aqui ele já tá vendo a visão produção.
A produção, em relação a quem escolheu a proposta, a gente ficou em 7.8, a gente teria superado o baseline Mas aí, quando a gente olha pra pagos, aí o cenário muda, né?
Então, foi um dia bom por essa ótica, mas acho que a gente tem ressalvas aqui, preciso adicionar uma linha de pagos. O que eu ia comentar também... Mas eu acho que depois eu me atualizei com o Henrique e com o Gui A gente tá com o OTP oscilando ainda Tem dia que ele tem uma performance muito boa Tem dia que ele tem uma performance meio ruim
Eu ia sugerir fazer um teste, pra gente talvez, sei lá, desligar ele pra ver se só é engajamento dos usuários, se tem alguma coisa temporariamente Ou se temos algum problema mesmo de atriz de experiência ali Porque o time deu um deep dive e encontrou algumas coisas muito mais relacionadas à alteração de contato E é pouco essa incidência Não justificaria a queda que a gente teve, por exemplo, ontem
de 38 usuários chegarem e 26 seguirem. Isso é para OTP em todos os canais ou só para SMS, por exemplo? Aqui a gente tá fazendo só... pra quem tem os dois clients, que é quase ninguém, e-mail e... Telefone, SMS, mas a maior parte dos usuários valida só e-mail Só que eu ia fazer essa sugestão, mas acho que rolou até umas discussões no Inperson sobre assinatura, assinatura manuscrita Tá rolando uma série de coisas e acho que a gente usou como argumento o OTP como também um guardrail pra proteger a gente
Eu não sei se é um caminho bom, mas eu acho que a gente vai precisar dar um deep dive no OTP. OTP, login, porque isso sempre foi um entrave aqui, não acredita, sabe? Tem alguma dificuldade nisso aqui que não tá muito clara. Não parece estourar no reception, mas parece que o usuário não...
tem dificuldade de avançar. A gente não tem relatório de entregabilidade e abertura desses caras? Isso que eu queria ir atrás pra ver, pra ver se o usuário tá recebendo esse e-mail, por exemplo. Porque, sei lá, eu nas minhas brincadeiras lá, eu uso o recente.
que é uma plataforma super simples e muito legal de mandar e-mail, confirmação, esse tipo de coisa. E, cara, ele lá, ele diz lá, tipo, a pessoa abriu, recebeu, tal, tal, tal, ele já embute todas as métricas dentro do e-mail que ele manda. É... se a gente tá usando... a gente usa communication pra fazer isso? É, não, a gente poderia ser de grid, tá? Tem de grid? É, claro que a gente tem isso aí, tá?
Tá espalhado em alguns vocais, tem que consolidar isso e criar talvez um dashboard, mas tecnicamente a gente tem É, no Sendgrid deve ter um tipo de e-mail lá, porque é um template, né? E aí, a partir daquele template, as taxas de abertura, etc, daqueles e-mails que foram enviados A gente tem um Redshift, esse, tá no Redshift
Tem base que sai pelo Sandgrid, mas passa pela plataforma do Hermes, provavelmente isso aqui, o Hermes e... Sim, a gente captura tudo que é via webhook que acontece na plataforma, tá? Teoricamente a gente tem, então só tem que possibilitar no relatório e...
Entendi. E o silêncio que é estranho, tem dia que vai muito bem, tem dia que é 80, 90% Eu não sei se tem chave, é com shared, lead, público, não sei Mas é um negócio pra gente dar um... A gente manda essa... Tem um problema, tá? A gente manda os OTP pelo mesmo pool de IP que a gente manda as comunicações relacionais e inter-relacionais.
Aí acontece, se o nosso IP tá com uma reputação baixa naquele período, isso vai direto para o SPAM, se não chega, sabe? Tem um problema que a gente precisa resolver ali no communication, porque a gente tá adiando já faz alguns anos já, né? de separar um pool de IP para o transacional não só para o transacional, né? tem que ter três pools, né? um internacional e um só para o OTP acho que o OTP login é mais crítico, né? ele deveria estar num...
É que na minha cabeça eu coloquei o ATP como transnacional também, mas você tem razão. É transnacional, mas por uma coisa que a gente adora tanta coisa transnacional também, que a gente também ferra com o nosso ATP, né? Então, acho que só um ponto. Peguei alguns dias aqui de amostra, por exemplo, teve um dia que bateu 80%, mas na média a gente tá, na última quinzena, em 73%, alguma coisa assim.
Mas pode ser engajamento aqui também, tá? Não posso dizer que talvez seja o problema, pode ser só o usuário que se não tivesse OTP ele ia cair na biometria logo na sequência porque ele não ia fazer para o engajamento. Não consigo ter essa certeza, sabe? Então acho que é um ponto pra gente dar um deep dive aqui É, e eu acho que essa coisa tem que evoluir, né?
com G Suite, sei lá, com Facebook, com Apple ID, cara, qualquer coisa, qualquer coisa serve pra validar, cara, não precisa ser outra coisa. O login social é muito mais fácil do usuário lembrar. Se ele trocar na rede social, pra gente não... é transparente, acho que facilita bastante. Não, não só transparente, mas na hora que eu faço o login social ali, eu tô validando o e-mail, recebo o e-mail da pessoa. Eu sei que o Gmail já validou. Existe.
No final do dia, o ATB é só pra dizer que você existe. Exato. Mas, boa gente, 10 teiras foi isso, tá? A gente tá... No final de semana um volume mais baixo, bem ruim. Segunda-feira pra cá, um volume bom. A gente acertou um pouco de processo com formalização na segunda, isso mexeu bastante a conversão aqui na tarefa de formalização mesmo.
Eles começaram a aprovar mais, eles estavam rejeitando alguns vídeos que não deveriam
E agora o desafio é essa galera pós-assinatura com IKEA que converter também. Sim, eu já puxei o cuolho, tá? Vou falar agora as 10 com ele? Ah, eu já venho e aí a gente faz esse curto de antecipar a tarefa do comercial. eu acho que deve ajudar e aí depois a gente pensa na solução ideal ali né com calma porque me parece eu já sei que você falou do comercial porque me parece rouca essa questão de chegar a casos com o que é maior do que o
do valor, daria para resolver com alguma coisa de política, não sei. Dá para tentar antecipar um pouco no Bacelha. Acho que dá para melhorar. Não é 100% assertivo, mas tenta mitigar um pouco esse efeito. Boa. Aí, Aurélia, aqui foi a listinha que eu peguei com o time comercial de, tipo, o que você tem na MDO hoje que você ainda não tem no portal de operações para conseguir atender o cliente.
E aí eles fizeram essa listinha de 17 linhas, tem coisas já concluídas, tá? Então eu vou até filtrar pra tirar o que já tá concluído, pra que o tempo tá curto e aí a gente vai mais rápido aqui. e o que sobrou e aí já tá em ordem de prioridade segundo a opinião deles tá é o que sobrou aqui foram deixa eu ver quantas linhas
12 tá eles pediram aqui a parte de procedimento para acompanhamento de Tolkien de assinatura e tratativa de retorno bancário aí essa que eu ia entender com eles aqui o que que eles querem de pics, que eu não entendi, mas de contrato a gente tá com aquela solução que nem sei se entrou já lá pelo time de contract, de assinar em tela ali, né, do cliente rabiscar de fato e não precisar do token.
Então, esse aqui eu vou validar com eles. O outro, eles falaram de ter um botão de copiar todos os frases. Daí eu descobri que tem um plugin, então eu vou falar para eles atualizarem esse plugin deles, que daí eles conseguem fazer... fazer isso. É, e eu acho que esse dela tá... pra mim ele ia ser um plug-in que tá rodando há muito tempo, né, Miguel? Tá vindo um modelo antigo que ninguém sabe nem da onde que surgiu esse plug-in.
Tá, então tá melhor a gente fazer. É melhor a gente fazer. Eu acho que o ideal é ser fit. Tá bom. É, Bruno, e nós que não é algo difícil de fazer. O backup você bloqueia, qualquer tipo de plugin adicional, tá? Só um detalhe, a gente colocou isso em vocês aí por causa que tinha vários plugins que a galera instalava, né? Ah, tá bom. Então não vai dar certo. Tinha o risco de roubar a informação, né?
Tá bom, fechado. Então, esse aqui eu vou colocar para a gente fazer, não parece ser difícil também, né? Aí, esse aqui eu coloquei como priorizar porque eu achei importante. Então, a parte de permissão para alterar os detalhes e dados da renda do cliente, incluindo o endereço, chave PIX.
Telefone e-mail a gente colocou para não editar, mas eu preciso entender se pode ou não pode. E a atividade profissional, então entra naquele bloco de edição da ficha, né? O comercial poder fazer isso. é por processo de reabertura e alteração então definição do fluxo para reabertura eu só separaria a chave pixarinha em duas e entregue separada tá
Uma coisa é chave pix, né? Alterar endereço, ok, telefone, e-mail, talvez pra contato, mas chave pix é... Tem que pensar um pouquinho, tá? Tá bom, na verdade deixa eu já fazer aqui, eu duplico. Nome... você tá colocando nesse mesmo pacote aqui, Tati? Eles não tinham pedido, mas é uma boa, né, Hulk? Nome é um dos pontos que formaliza... Nome divergente é um dos pontos que formalização tá recusando. Eu não sei se deveria ficar com formalização ou comercial, mas...
né mas a gente tem que ver a causa raiz né porque tá chegando errado né mas o nome é só pode ter bagunçado a versão dela no passado lá no lixo de fogo é não tem como eu pedir para ele preencher o nome correto não é necessariamente. Coloquei separado aí aqui é tipo poder reabrir a tarefa se o cliente entrar em contato com ele fala que é trocar garantia. Quero analisar crédito então são.
Quero mudar o valor, quero colocar um garantidor, então são coisas que a gente ainda não consegue. Eles tinham pedido para ter o link direto da biometria de vistoria. Eu coloquei backlog, mas hoje a gente já tem o link para eles que direciona para a HUB e lá o cliente consegue...
acessar o link de biometria e vistoria, aqui teriam um esforço de ajuste no orquestrador, então não sei se eu priorizaria tá, eles pediram a calculadora em todas as etapas para se o cliente quiser tirar alguma dúvida, ele conseguir mexer ali, acho que é simples esse também. Regra de desconto, definição de como será emitido o contrato, caso haja concessão de desconto.
Ah isso eu coloquei que tem dependência do portal de operações de crédito, status descontinuado, entendimento, isso aqui eu não sei o que que é, eu coloquei entender melhor, entendimento sobre a manutenção de acesso a dados, documentos em caso onde todas as tarefas
são como concluídas, mas o status geral segura como descontinuado. Então, esse eu não sei, vou ver com eles o que querem. Validação sobre o acesso. É, pode ter uma relação com o retorno ali, né, tipo o Lidy que foi descartado, na verdade, ou seja, já expirou de prazo e ele voltou, né? Só que eu acho que é um processo que não funciona para o Lobesteiro, né?
Pode ser isso? Eu não sei se tem a ver também com eles conseguirem rever os dados das sessões assistidas Eu acho que é isso, Rô. Eu acho que é conseguir rever o que aconteceu com aquele cliente mas eu vou perguntar de novo que eu esqueci. A validação sobre acesso e permanência de documentos como crivo no sistema, isso aqui pelo que eu vi com a Bruna nem pode.
Então, hoje eles têm acesso a alguns documentos de crime que não deveriam. Então, essa aqui eu vou ter que alinhar entre eles ali para não ter. Acesso para incluir e visualizar dados do garantidor tá priorizado, quer falar? Como assim? Documentos como o CRIVO no sistema?
comercial que até acessa o documento de crível mas é dado sensível comercial não pode ter né a política no final ela já era um documento ela já era um monte de análise de informação né relatório daquele cliente específico. É, um relatório sobre aquela política, tá, não sobre o seu cliente. E aí as pessoas usam o acesso para fazer download dessas informações e visualizar os detalhes, né? Ah, beleza, eu não sabia desse... pra mim o querido é só uma coisa que a gente chamava e tinha resposta.
Obrigado. Eles fizeram um relatório. Eles fizeram um relatório. Um relatório. Um semáforo. Ah, tá. Tá legal. E assim, essa informação da loja já tá disponível no pacote, tá, inclusive, no maçã. Mas não pra comercial. Só formalização tem acesso, né? Então, beleza.
E crédito, né? E crédito. Bom, aí o último é o garantidor que está priorizado, mas a gente está despriorizando para tratar o portal de operações para crédito, e a carteira do comercial que está em desenvolvimento. Já tem a carteira, o consultor já consegue puxar direto na Twilio, então já está bem melhor.
mas a gente ainda tá finalizando a carteira como um todo, né? Então, assim, pra mim, um geralzão aqui é o que eu coloquei uns itens ali prioritários como priorizar é deixa eu colocar e para mim serão esses aqui né da gente permitir a edição é essa parte de poder reabrir a tarefa
a calculadora em todos os momentos e o garantidor, mas tem algumas outras coisinhas, mas fala aí, Aurélio. Eu ia comentar, na verdade, isso também, sabe, que era... o que que era a prioridade, né, pra mim é só isso, só os que você marcou aí, né, são essenciais pra venda, né, se for pensar assim, né, ah, o link do acesso à biometria é essencial pra venda? Não, ele tem acesso, né, copiar dados do prazo, cara, tá lá, se ele quiser copiar, ele consegue avançar, né, então, assim, o que que é essencial pra completar a venda?
Que trava, né? Pra mim é só esse daí, né? É.
É, eu concordo, pra mim são esses. Acho que tá mais principalmente editar coisas, acho que esse é o ponto. A alguns momentos a gente precisa editar alguns dados. Isso, de fato, vira um entrave Eu quero um exemplo que eu gostei do nome ali O anjo de formalização tem o documento da pessoa com o nome certinho Só que não tem como editar
Aí a gente acaba de estar descartando a operação.
Pra mim, cara, a gente deveria deixar editar tudo e ir fechando. Primeiro a gente resolve os problemas de deixar editar da maneira força bruta. Se precisar rodar um monte de política, depois roda. E aí a gente vai fechando e ajustando depois, senão a gente vai ficar sempre adiando... Sei lá, parece que tudo o que a gente fala acaba...
teoricamente sendo resolvido por uma edição genérica, sabe? E, dependendo, tirando a questão de proposta, todo o dado da pessoa, na minha opinião, poderia ser editado por formalização, porque formalização tem um peso... de análise, que é equivalente, é o da última política para a gente. Beleza. E assim, se não puder, a minha opinião é a gente vamos deixar e vamos falar para eles não façam.
e depois a gente trava no sistema, sabe? Se isso acelerar para o nosso desenvolvimento, porque o que a gente precisa priorizar agora é... No começo vão ser poucas pessoas, a gente vai ter quase que o cara crachá de cada um, sabe? Acho que dá pra gente confiar um pouco nas pessoas da formalização e etc.
Enquanto a gente não bota as regras de acesso no sistema corretas, a gente vai ter contato direto com cada um delas, se fossem 100 pessoas, aí eu entendo que o risco seria muito grande. E Aurélia, tenho uma dúvida, o BackOffice de Person, ele tem edição de dados lá, né? Só que a gente hoje não pode usar, não funciona sistemicamente, porque ele não dá o bump na LAP, né? Da versão de Person atualizada
É, e usa V2 também, tá?
É, falaram assim, será que a gente não poderia usar... mas o que é preenchido na V2 propaga pra V1? Propaga, mas não funciona da forma como você imagina, não faz sentido. emergir dados. Ah, tá. Entendi. Então, se a V2 estiver desatualizada, por exemplo, ele vai apagar o endereço, vai apagar alguma coisa que foi usada na análise.
É, então eu ia tentar aproveitar, surfar a onda do back-office que já existe e pensar só no jeito de dar um bump de versão, vincular a app naquela versão de person. Mas então não daria certo. Mais fácil a gente ir fazendo... visualizador de proposta mesmo. Mas a gente não tá usando a V2? Eu acho que a gente já teve essa conversa e eu já esqueci da né?
Ah, acho que a gente está na V1 e em alguns pontos.
Eu juntei a minha cabeça aqui agora. Não, não, tá na V1, 100%, tá? 100%? Não tem nenhum ponto que foi pra V2? É... Vá pra V2 só depois da citação do contrato. Então...
Eu tinha essa dúvida, eu te lembrava de que em algum momento a gente usava, agora não lembrava em qual.
Esse foi alguma restrição de projeto? Porque eu imagino que a gente já, dentro da nossa modernização, a gente estaria usando o que havia de mais recente de cada um dos componentes.
É, porque tem até um conceito da V2, que a gente tem que ter atualização de dados lá, tem que ter uma confiança grande de poderem servir também Se a senhora tem o contexto exato, porque a gente não lembra o detalhe. A restrição foi porque os dados vêm da Acquisition não validados. E a gente começa uma operação direto com dados da Acquisition. O problema é a Acquisition, nesse caso, e não a nossa esteira.
Tem que ir. Porque assim, imagine o seguinte. Eu tenho uma peça com o nome maçã. Com o CPF de seu CPF. É uma peça V2. Aí vem o Ronaldo, pega o seu CPF, ele começa de forma e escreve o nome dele com o seu CPF. O que é que ele vai acontecer? Eu ouço você me descrever os teus dados mais recentes da peça V2, com os dados com o nome do Ronaldo, porque ele usou o nome de CPF, não sei. Entendi.
E como não tem autenticação na Camargo de Acquisition, eu não sei se o Ronaldo é o maçã ou se é o Ronaldo no fato. Então a gente optou pela V1 que é, tipo, aqui a gente tem os dados não validados, depois uma vez que a gente tem o nível de confiança, que a assinatura de contrato...
E tudo mais, a gente dá um upgrade nela, a gente copia ela pra V2 e passa pra V2, essa é a ideia Mas lá, hoje só tá sendo feito lá no final E esse processo parece que é raro, mas ele acontece bastante, tá? É bem comum, com já, vou ver se o meu CPF dá uma condição melhor, cadastra um outro livro O nome de um com o CPF do outro Tem bastante desse processo
Gente, só fugir ali pra dentro que eu queria me atualizar com o time, principalmente essas mudanças aí de I.Q. que eles já estavam subindo algumas coisas e depois você conseguiu passar assim que algum update do que rolou da conversa lá, você conseguiu passar sobre o tema de Home Equity?
Não, não consegui, o Ricardo só teve meia hora antes. O que eu vou fazer, eu vou mandar uma mensagem para o nosso canal, lá falando. Eu compartilhei com todo mundo a apresentaçãozinha que a gente fez lá. Eu vou colocar os pontos-chave de cada slide ali, porque assim, a gente já tem que começar com esse time na segunda-feira. E aí a gente tá começando fazendo trade-offs de auto-act.
E basicamente a gente está fazendo by default, a gente não discutiu sobre os trade-offs. Então... Então pelo menos da ciência ali pra que ele veja e tal, eu vou tentar fazer, mas não deu pra fazer a apresentação. Acha ruim, eu queria já tentar marcar alguma sessão de passagem de conhecimento, alguma coisa do tipo já hoje pra galera.
Não, ó, vamos começar, já seleciono as pessoas, eu acho que o fato do Eduardo Leonardo lá ter vindo para Rome... Eu acho que é uma coisa que a gente pode usar estrategicamente também, até porque ele era originalmente de Core Components, né? A gente fala assim, a gente fala, olha, você vai estar um pé cá e um pé lá, porque a gente não precisa de tanta gente em...
com dedicação exclusiva em Catélió. Eu acho que ele com um pé nas costas, ele consegue ajudar a cortar o mato que o Granzon não ajudou. Boa! E aí a gente usa ele part-time e deixa ele, mantém ele envolvido no projeto. A gente dedica o... O... ai meu Deus, o Felipe L pra... O Felipe L eu já coloquei com ponta fixa aqui, eu já destacaria ele de orchestration e coloco ele com ponta fixa E a gente pega mais dois, eu...
A gente vê se a gente pega um de orchestration e um de, sei lá, documents, documents, desculpa. Eu pensei em trust. Trust, é. Documents tá dentro de trust, né? documentoscopia e biometria. Então a gente pega um de trust, um de orchestration, a gente dá uma equilibrada ali na na alocação.
Boa. Acho que vamos ter um desafio em novembro com férias, mas a gente lida com isso. Vamos e, assim, isso é uma das coisas que estão me preocupando agora para o quarto trimestre. os times mais desfrutos e é um trimestre que o pessoal tem a tendência de pegar férias, né? mês de dezembro, mês de férias, geralmente, né? Pois é, dezembro, julho, agosto, ali, essa época... É bem recorrente.
Beleza! Gente, show! Fugir! Valeu! Vocês querem ser incluídos? Eu falei de puxar tarde até pelo time box das coisas aqui Pode, se quiser ser, pode me incluir eu recebo só o transcrito ali ou qualquer coisa eu gravo a sessão também se você quiser ver E aí, Ronaldo, dá uma acertada lá na sua configuração.

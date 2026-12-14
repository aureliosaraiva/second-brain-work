Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3f1ed3be185b81a4a905e8b12a414f97 as of 2026-10-06T21:32:18.183Z:
<page url="https://app.notion.com/p/3f1ed3be185b81a4a905e8b12a414f97">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3f1ed3be185b81c2aa13e32910e704f0" title="Nova gestão do Portfólio - Arquitetura ‣"/>
</ancestor-path>
<properties>
{"title":"Nova gestão do Portfólio - Arquitetura"}
</properties>
<content>
<empty-block/>
	### Action Items
	- [ ] Compartilhar artigo ou referência sobre o conceito de timeline de dados por cliente ("1 milhão de dados de uma pessoa") para análise do grupo [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80cbb250f2591a134dd1]
	- [ ] Definir e documentar o catálogo de alternativas disponíveis por perfil de cliente no Decision Hub [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b806190e1e7e5d5b1f9a6] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80ebbb22e1544f0c816f]
	- [ ] Mapear os eventos relevantes que devem ser emitidos para a CDP, com padronização e organização claras [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80869f4dd666ff7fad49]
	- [ ] Viabilizar as 6 soluções/alternativas disponíveis no portal de negociação (app, web e consultores) [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8057a922f59f034e3299] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8073b79dc2eb17c38f87]
	---
	### CDP e Segment
	- A CDP (via Segment) registra todos os eventos do cliente vinculados ao seu perfil: acessos, alterações de proposta, endereços, telas visitadas, contratos, inadimplência, pré-aprovações etc. [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b809aa6f0c2aa7e9c3783] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80b498b8dac5edf74d7f] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8026b0bbf00d63f2e0c6]
	- O Segment **não é um banco de dados completo** — funciona como um índice/pilha de eventos estruturados em formato de timeline [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80ca9007c8ae3196f9b9] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b801e950eca59b083716a]
	- O mais importante não é a ferramenta em si, mas a **organização e padronização dos eventos** que se quer mapear [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80869f4dd666ff7fad49]
	- Segment pode ser substituído por outra ferramenta; o conceito central é emitir eventos e registrá-los em timeline de forma padronizada [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80d39080c080373a9667] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b806488bccafca92671ba]
	- Visão ideal: ter registrado tudo que o cliente comunica e tudo que acontece com ele, acessível para decisões hiperpersonalizadas [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8033a1b5c6ad6a54712c] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80e6ac3ec33b12c87e29] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b803294b9d3778ec98adb]
	### Decision Hub
	- O Decision Hub deve cumprir **duas funções**: (1) priorização/ranking das ações e (2) **fornecimento do catálogo de alternativas** disponíveis para aquele cliente [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b806190e1e7e5d5b1f9a6] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80ebbb22e1544f0c816f]
	- Exemplo concreto: cliente com 60 dias de inadimplência pode ter 6 alternativas (top-up, reestruturação, desconto, encaminhamento judicial, etc.) — o Decision Hub deve indicar quais estão disponíveis e em quais condições [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8057a922f59f034e3299]
	- Hoje essas alternativas **não estão disponíveis** em nenhum sistema (nem Microsoft, nem consultores) [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8073b79dc2eb17c38f87]
	- Sugestão de renomear: o nome "Decision Hub" pode não refletir bem a função de catálogo; "Catálogo" foi sugerido como alternativa [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b806e982dd5b6a4f20539]
	- O Channel Hub recebe o ranking gerado [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80bab1ccf7421128225a]
	### Arquitetura de Agentes
	- Proposta de um **agente orquestrador** com contexto transversal do cliente, que mantém uma conversa única e conecta agentes especialistas (top-up, CX, cobrança, etc.) [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80e2a37dd585af0d026a]
	- Agentes **não precisam ser apenas conversacionais** — podem atuar no meio do processo, coletando dados, tomando decisões e estruturando ações de forma determinística [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80a18031ca2fac3a68a2] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b804fa6f7cbb6003b8595]
	- Exemplo discutido: agente que decide qual estratégia de dashboard mostrar ao cliente com base no seu perfil e comportamento (telas dinâmicas) [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b802d85b3dbbff01cd072] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80f5a808e40c3fdfbbf6]
	- A "segunda fase" — quando o cliente responde — exige inteligência dentro do agente para reagir a novas variáveis [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80ffbc7bf8c3c33ac7bd] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80539b7dc885b30404f7]
	- Para a AutoEquity, operação de agentes está prevista para o próximo ano; vendas já serão agnósticas em dezembro [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b809586a0f22ac5233d89]
	### Estratégia de Cobrança e Visibilidade Transversal
	- Problema central identificado: **falta de processo e tecnologia** para orquestrar as ações — não é um problema de modelos ou inteligência [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b806f8a7ed158a6846e3c]
	- Hoje a comunicação com clientes é **descoordenada e fragmentada**: diferentes áreas (cobrança, marketing, top-up) atuam de forma desconectada [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80288177e83dfe998288] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b803c8b36c968b83b23e4]
	- Consultores não sabem o que podem oferecer nem qual é a ordem de prioridade das ações [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b801d83b6e34c5ef27222]
	- A estratégia de cobrança hoje depende fortemente da gestão de contact center/control desk [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8046813ac37b18941fa4]
	- Com recursos limitados, o foco é escolher o cliente certo; com recursos ilimitados, o foco muda para encontrar **a abordagem certa para cada cliente** [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b8008b4cef8e0170d86aa]
	- Visibilidade transversal (ex.: coordenar Camila de cobrança com equipe de top-up) é uma questão de **estrutura da ferramenta**, não de modelos [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b801c9579f5f074d844b5]
	### MVP e Simplicidade
	- Forte defesa de **começar simples e determinístico** antes de construir complexidade: testar hipóteses diretas em vez de modelos com múltiplas variáveis [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80258e01e1e36ba86563]
	- O primeiro objetivo deve ser criar a **visão transversal do cliente o mais rápido possível**, mesmo que o mecanismo seja básico [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80dc9944e481d39b9a8a]
	- MVP deve ser simples por definição; complexidade só entra após validação com dados reais [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b803caaf7c00060732dfa] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b803594f4d9eef2ff1ee7]
	- A falta de processo e tecnologia é o problema atual — resolver isso vem antes de otimizar modelos [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b806f8a7ed158a6846e3c] [^https://app.notion.com/p/3f1ed3be185b805b860bcfecd43e4ecf#3f1ed3be185b80bab625e0c3b8e980b7]
<empty-block/>
	<empty-block/>
<empty-block/>
	deixou faltar e etc. Mas é de fato a gente entender...
	O nome desse canal não parece ser adequado.
	O Channel Hub recebe o ranking.
	para apresentar essa oferta. O cliente aceita essa oferta. O cliente fecha esse contrato, sabe, tipo, e vende.
	eventos contratuais, contratos que se geram, que se pincham, obviamente quando há contratos, e às vezes são ofertas, ofertas de diferentes tipos. Por isso eu queria que se a gente mergulhasse em ensaios de caráter.
	É, sim, é que isso me parece que a CDP deveria estar registrando todas essas informações, né? Sei, não, mas aí que tá, mas a CDP ela deveria estar, talvez, abarcando todas as interações que o cliente fez na Creditas em todo momento. E aí conseguir construir uma timeline completa do...
	que eu investigaria, que é isso que nós temos fundacionado, nos serve como ponto de partida para criar isso que você está falando aqui, que também concordo com isso.
	Vocês não estão me ouvindo ainda, né? Fala aí, Tiago. Tiago, você me está escutando? Pode falar Deve escutê-lo, deve escutê-lo, sai Não, não escuto Sente-te Bora hoje a... você ia absorver o paracetamol isso é que não pode todo dia reduzir
	Tá fazendo puxadinha
	Eu estou até tentando abrir aqui, daqui a pouco eu vou abrir e mostro para vocês até uma questão mais visual, tá? Mas hoje na segment a gente mapeia uma série de eventos sobre aquele cliente que é na nossa CDP. Então, toda vez que o cliente ou acessa o nosso ambiente, ou gera algum tipo de evento, seja uma alteração de proposta ou alguma coisa do tipo,
	Isso é registrado na segment e fica vinculado ao perfil daquele cliente. Então, lógico que tudo que eu quero ter lá dentro da nossa CDP a gente precisa mapear. Então, eu preciso emitir esses eventos para a CDP e ela fica registrada naquela visão única daquele cliente. Então, eu posso ter N informações da vida daquele cliente dentro da Creditas, lá dentro da...
	Todas as propostas que ele já teve, se ele tem inadimplência, todos os contratos, todo tipo de informação. Aí depende do mapeamento dos eventos e tudo que a gente quer trazer lá dentro de informação. Então, hoje, por exemplo, a gente tem todas as informações de endereço, todas as informações de acesso daquele cliente nas nossas plataformas, tela que ele parou, tela que ele continuou.
	pré-aprovado...
	Eu acho que aqui, definitivamente, sim, porque é um registro de eventos, basicamente, temos um registro de eventos...
	Não, não, é assim, pode ser uma lista de eventos, pode ser tipo olhinhas num arquivo, tem um dado estruturado e eu tenho o nome do evento, uma data, informação do cliente e alguns complementos de dados adicionais, tá? Mas o ponto é que a gente tem que ter de visão é, o segment não é um banco de dados, eu não vou salvar um evento com todos os detalhes da proposta do cliente, eu vou falar
	Ele serve como se fosse um índice, tá, o agitador é assim.
	Mas esse tipo de informação pode ser mapeada lá. No final, sendo bem honesto, a Segment ou qualquer outra ferramenta de CDP... Ela é só uma casca com uma certa inteligência lá dentro, do que a gente quer mapear de informações relevantes sobre aquele cliente.
	O mais importante é a gente mapear quais são os eventos que eu quero ter informações sobre aquele cliente nessa base ou recuperar esse dado. e emitir esse evento. O mais importante está na organização e na padronização de como os eventos são gerados e quais são os eventos relevantes do que necessariamente dá.
	na ferramenta em si. Hoje o mecanismo que a gente tem para fazer isso é através da CEQA, que eu tenho uma série de informações lá dentro dessa base. Eu esqueci, mas a pergunta continua sendo, se a gente pesa...
	O que pode ser questionável aqui, em termos de ferramenta, eu posso fazer isso via segment, via cáfrica, existem soluções, mas assim, no final do dia, as soluções do mercado são pilhas de eventos, ou seja, eu tenho vários eventos estruturados. em sequência, em forma de timeline. O segment é apenas uma ferramenta, então eu poderia substituir por outra.
	Então ele diz que o conceito dele é cada coisa que o cliente me fala.
	E cada coisa que eu penso sobre o que acontece com aquele cliente, eu quero ter registrado.
	para muitas pessoas, mas quando você está em um N igual a 1, você não quer ter 4 dados colocados de 10.000 pessoas. Você quer ter 1 milhão de dados de uma pessoa e quer acessar esse 1 milhão de dados quando você quer tomar uma decisão hiper personalizada. Isso me dá a sensação de que tenha algum...
	A gente leva como dever caso, vamos analisar esse termo. Se você tem um artigo, alguma coisa aí, manda isso aí pra mim então, pra eu ver o que é esse tema novo aí. Porque é que toda hora surge um tema novo.
	E também pode ser outra ferramenta, desde o ponto de vista de que eu tenho dado o bruto bastante centralizado em diferentes componentes. que estamos criando um registro centralizado de todos os elementos do cliente, mais que parcial, porque senão estaríamos criando um banco único de dados para toda a equação.
	Isso, nos termos antigos, não fazia nenhum sentido. Para quê?
	É que conceitualmente, emitir evento, registrar ele em formato de timeline de forma lógica, isso é um conceito claro, independente da tecnologia, se é de IA ou novo. O ponto é que a gente pode questionar aqui qual é a ferramenta que a gente está usando para trabalhar.
	Se é segment, se é, sei lá, outra ferramenta do gênero, no final do dado eu tenho o dado que eu posso levar para qualquer lugar.
	Então, esse é o tipo de provocação que eu estou meio que tentando fazer. Se eu sempre estava pensado para quê? De onde eu venho sempre? De marketing.
	tem uns princípios que a gente segue que está no livro, que o Eric falou comigo hoje.
	que a gente procura ela pra poder ter essa propriedade aí na técnica, tá? Perfeito. Sim, sim. Sim, sim.
	Eu só ia comentar aqui que eu abri a segmento se vocês quisessem ver como é que é o perfil, informação que a gente tem lá, eu poderia mostrar, mas acho que não agrega nada.
	a gente tenha que voltar para tomar outra decisão.
	Eu sou comercial e eu tenho 10 balas para um dia, 10 ligações. Quais são as 10 ligações e quais são os pitches daquelas 10 ligações? Mas isso é algo que é muito útil, meu, você me entrega a sombra da manhã e eu já tenho, já tá, já tenho um papel, tipo, fixo, e aí eu, como comercial, pego a primeira ligação.
	Mais obrigação, tá bom?
	Aí, comercial ou uma agente, ele passa entre a gente e começa a entrar novos variáveis.
	Essa segunda fase, eu enxergo ela muito mais como a fase que está dentro do cerebro do agente. O cerebro do agente é um cerebro rápido, como o filho que sofre e o filho que faz.
	que agora, se ela lhe responder qualquer coisa, automaticamente eu agente...
	vai ter que pensar para ver como reage. Esse pensamento sobre o que reage, obviamente, tem as quatro propostas que estavam por aí, mas já mudou alguma coisa. Então, ele volta ou ele fica aqui embaixo? E então, portanto, o Decision Hub é só um cara que tem uma missão marqueteira de estartar...
	O jogo. Eu acho que a primeira derivada é o modelo que você falou.
	que te aproveitam, que te estaleçam e já executam com inteligência esse cusado.
	Mas, eu veria que essa parte de abaixo, que é uma delegação com atribuição, como você, de que seja autopático e que o marco atuação é a...
	Então, não sei, a mim não me está chegando bem.
	Se o cliente me ligasse, não teria esse estímulo, o cliente me está ligando com um objetivo. E eu teria que ter, igualmente, uma capacidade de decisão. como faço as coisas, como reestruturo, como tal.
	Eu vou ter que mencionar uma coisa, mas eu acho que ele vai ter o ranking de várias coisas, ele vai ter os ranges de onde as coisas estão, e isso vai tudo na inteligência da gente.
	Como funciona isso? Ele vai chamar rapidinho o que já estava rodado para aquele cliente que evoluiu todo dia. Mas se o cliente não estava vendo o que você pensava que era bom para ele, você ia falar no seu mundo legal?
	questão de tempo. Por isso que eu, quando eu vejo essa função, eu não me preocupo tanto.
	Outra coisa, ele está falando, eu quero propor um top-up, eu quero propor um top-up. Tu me calcula o top-up, que top-up eu posso oferecer.
	Isso foi um modelo de progressão que está pensado em informação que tenho do cliente para atacar ele.
	E te falo que é um seguro. Você não vai botar essa cara no modelo de compensação. Não, não. Você fala que é um seguro. Botar um seguro.
	que estavam pensados originalmente em base a um monte de coisas que a gente tinha pego de dados brutos do cliente.
	Um pouco, uma sujeira, porque temos um plano que está avisado em TI, um pouco consento alto, decisão rápida...
	Esquins e conectores. O pronteiro esquins é a intervenção da gente. O pronteiro que solhe a, as esquins são as músicas específicas para atender.
	Se vamos a Odecision Pad, não sei se conecta ou não com o orquestrador, porque se tomoda um pouco mais.
	O que vemos aqui é conceitualmente perfeito.
	Como vamos traduzir isso em um MTV, que em um ranking é um pouco loucura.
	Então assim, se você atender hoje, argumento lá com o C6, o C6 fala, o cara tá devendo.
	É, por isso que isso me preocupa muito mais. Quando a gente está discutindo isso, o primeiro modelo, a primeira coisa que a gente queria oferecer já era complexo para a gente.
	O MPP são simples, são simples, não são complexos, são simples e se fazem simples. Quando se liga para uma pessoa que cria coisas que são complexas, obviamente as coisas são complexas e por isso essas pessoas não se ligam para fazer MPP.
	Porque se não, a passagem se entra quando está tudo feito, e aí fala, vamos otimizar as coisas. Aí é quando entra, não antes, gente, porque se não é uma puta loucura. Aí tem coisas que temos milhões de data points e que não são otimizadas porque atrás aí não tem tempo. E aí tem algo que não tem nada, que está a zero, que estamos em um mundo constituado...
	Então, essa pessoa se cansa de ver que o dinheiro se está perdendo por fazer estupidezes. Que ao invés de testar algo determinístico, vou fazer isto, e se não faço isto, e se não faço isto, e testa. É assim de simples. Para que vai montar algo... com oito milhões de variáveis, quando você pode fazer algo muito simples. Por que você vai fazer isso? Por que você quer criar algo complexo, se você pode executar algo fácil? Qual é o motivo?
	Hoje não temos capacidade de gerenciar um processo, esse é o problema de hoje. Não é se somos inteligentes ou não, é que não temos um processo, não temos tecnologia. As caixinhas, onde se faz isto, se passa para aqui, se volta, isso não existe hoje. Então não é um problema de modelos.
	Sim, e de outra forma temos duas variáveis. Uma, deve ser avisado transversalmente, que hoje em dia não temos porque está fragmentado.
	E logo isso podemos fazer. Moto básico, mais sofisticado, ou com 6 modelos jogando em paralelo. O primeiro objetivo é criar esse avesso transversal o mais rápido possível.
	E o que fala com o cliente que não sabe o que está acontecendo não é justamente. E mais coisas não se falam. E a gente sabe que a solução é uma solução que passa pelos dois lugares. A gente não está ordenando os problemas para resolver o primeiro, o segundo e o terceiro.
	Então, eu entendi, eu concordo que esse problema é mais urgente do que o problema da obesidade. Não, não, não é problema urgente, não é problema urgente. É mais crítico, mais... Eu mexo mais fatura. Isso. Não, não estamos tendo a atacar este problema.
	A gente está tendo a atacar...
	a informação para a gente. Essas coisas, para mim, elas são muito mais claras. Que a Camila tem que ter visibilidade sobre se o consultor está falando e as coisas... Isso é óbvio. Isso, para mim, é uma questão de estrutura. da ferramenta que a gente vai montar. Isso também é uma questão de... Não a Camila. Não, eu estou pegando o exemplo que você falou. Não, não, não a Camila. Estou pegando só o exemplo que você falou. A gente tem um problema de visibilidade de informação transversal...
	O que não é algo pra mim, é dos modelos, por isso que eu tava falando dos modelos, né? Pode ser que a gente seja um dos funcionários desses.
	O ponto, para mim, não é criar um algoritmo para ver se proponho mais o A ou o B.
	dos dois. E como são dois temas que são diferentes, eu não estou vendo, claro, como a gente resolve isso.
	Claro, quando eu vejo um terceiro, que é ajuizar, retomar, etc., ainda vejo mais complexo, mas não por modelo de propensão, não por toma de decisões.
	A conversa que está acontecendo com o cliente sobre me pagar um boleto com uma conversa de reestruturar. Não estou enxergando como funciona isso.
	Então, é muito menos um tema de decisão sobre o que que é melhor, que vá...
	E como estamos falando muito sobre isso, sobre queremos ter um monte de dados para poder tomar a melhor decisão possível.
	Estávamos falando um pouco sobre isso ou outro, que é a arquitetura que me permite que a parada funcione. E eu estava me obrigando a falar o contrário.
	a tecnologia que me permite que isso funcione, como humanos ou como agentes, ou como EPI, ou como diferentes canais. E, em pequeno, uma inteligência que me permite que tudo isso funcione de uma forma. de uma forma mais eficiente, com melhores tomadas de decisões para os países.
	de 50% e, ao mesmo tempo, estar fazendo hoje mesmo o manchamento. Não faz sentido. Todas as coisas têm que estar conectadas. Hoje, não está.
	Isto já seria um puxado todo importante, porque começamos a ter essa paralisação e mensagens descoordenadas, esse puxado descoordenado da área. É, mesmo sem saber se ele tá no posto. E logo ele já começou a cair. Ele começou a pular e puxar. E...
	O objetivo do SMBP é começar, é simplificar essa complexidade, é simplificar essa complexidade.
	Por isso, antes de entrar no saco oficial, os modelos de pronto pensado...
	É, eu não sei se esse é o nosso problema, tá? Então, desculpa, você pode dar a opinião dele também. Eu não acho que o nosso problema hoje é que eu estou falando duas coisas muito incompreensíveis.
	Qual é o problema? Qual é o problema? O problema é que eu não sei o que fazer com cada cliente, cada um em um tempo. Por isso que a gente falou um tempo atrás... Ah, mas você não sabe o que está acontecendo? Não, não. Não porque eu não sei o que está acontecendo.
	Porque a gente não sabe qual que é a melhor. Por isso que a gente... Não, não. Calma, dois meses atrás a gente começou a ter essas associações e a gente falou assim, a gente gostaria de ter.
	uma decisão, todos os dias, qual que é a melhor decisão para o cliente. A gente falou disso, não tem problema. Concordamos com o que a gente falou. E não temos certeza de que esse seja o caminho certo.
	melhor solução para o cliente, você se importa é que pegue alguma das soluções que você tem, tanto pode ser reestruturação, desconto, entrecaminhamento...
	ou ir pela via judicial. Então, saber o que é para fazer um bom exercício intelectual super legal, mas não tenho claro que seja esse o caminho. Eu vou ser o cara que melhor sabe o que vai otimizar a minha decisão como cliente. Já pô, mas o cliente não quer fazer isso.
	Não, é óbvio que é um ranking, mas é óbvio que...
	da Fossil, versus tecnologia que faça a ação. Entrar para viabilizar que a Camila, a Ocara de Cobrança e a Ocara de Topapi estejam coordenados para fazer as coisas ao mesmo tempo.
	de marketing para a turma que você está fazendo a reestruturação, ou para a turma que você pode estar fazendo entrega militar.
	E isso sim que não se pode resolver, se não entra tecnologia.
	E o clássico, tecnologia em modelo de propensão.
	das ações que estão fazendo, serve para as duas coisas, por isso o Comitê Fundacional eu acho que é muito óbvio que isso tem que ser desenvolvido.
	da execução mesmo da coisa, então aqui a gente pode ter uma decisão que chega nessa camada trágica e urgente e pode ter alguns que a gente falou.
	Este é o que estava no desenho que eu mostrei ontem e só acoplou aqui, só acoplou aqui. Não sei, já não tem de outro jeito. Como assim? Já mostrou, sim, já está claro.
	Posso esperar alguém rapidinho? Porque eu acho que tem uma premissa aqui da operação, pelo menos como ela funciona hoje, de uma dependência muito grande de qualquer estratégia de control desk. na operação de cobrança, do que a gente... de como a gente vai contactar o cliente. Boa parte dessa estratégia de cobrança hoje, como ela é reformada, passa por como fazer essa gestão de control dessa. Me corrija se eu estiver errado.
	E acho que isso foi base, um pouco, para esse desenho. Melhorar essa capacidade de gerir essa comunicação. mais nisso, a taxa de sucessão de contato com os clientes. E chegar no cliente certo. Isso, os clientes não entram tanto em contato com a gente assim, a gente entra mais em contato com eles. E chegar no cliente certo e outra coisa...
	Isso é uma visão muito limitada, muito focada. é uma visão que parte de uma premissa de que os recursos são limitados.
	Você tem recursos limitados e você quer escolher com que clientes pagar. No momento que você tem recursos ilimitados, não se trata de encontrar um cliente certo. Você tem todos os clientes e se trata de encontrar a custa certa. Se a gente é reativo ou proativo na comunicação, aqui a gente é proativo e eu acho que a natureza de cobrança é proativa.
	Está claríssimo, tá? Mas isso é o equivalente a uma campanha de marketing.
	no começo da ação. É o ponto de partida. E está claro que tem que ser feito e que tem que ser melhorado, otimizado, etc.
	Não vou discutir que isso não é relevante, só que quando eu vejo o tamanho da parada, quando eu vejo, de Sichongha, algoritmos de propensão, um marco...
	Não sei. Volta para arriba, porque acima está em 3 e depois não. O negócio da cima foi criado para outro objetivo diferente, que era o objetivo do next best action. O conceito do next best action tem mais algoritmos... Uma série de dados de insumos, uma decisão mais recua de quando me comunico com o cliente, com que palavras me comunico.
	No momento em que essa campanha tem sucesso, senta a velhice na comunicação. Aí é outro mundo. É outro mundo.
	Então, esse outro mundo é o mundo clássico dos agentes, e esses agentes têm que ter uma inteligência que provavelmente a gente não sabe mostrar.
	Primeira pergunta, segunda pergunta, como esses agentes acessam ao contexto transversal? Terceira pergunta, como esses agentes interagem com o que é possível fazer? O que conseguimos fazer? Não é nada a ver com o Nespestadxon, o Nespestadxon é mágico.
	Então, será que resolvendo esse problema de como criarmos esse agente orquestral, que tenha inteligência de orquestrar, que tenha uma conversa única com o cliente sempre, que tenha um contexto transversal do cliente, etc. E logo, que conecta. com os agentes especialistas de top-up, de CX, de corexa, etc. Será que é resolvendo isso? Estamos resolvendo o problema que estamos falando, basicamente.
	E aí, por certo, no caso da AutoEquity, isso vai ser a operação do ano que vem, porque a AutoEquity vendas já vai ser alética em dezembro. que existem no canal web.
	eu posso fazer um monte de coisa. As alternativas que o consultor tem, a gente gostaria que elas estivessem disponíveis lá. Até porque o agente também vai ter. Isso, é o que o agente vai ter de ação, vai estar lá no ar.
	para fazer um top-up, migrar para o processo de Homem-Bebê, 6 alternativas, um cliente e nada em plexo de 60 dias, essas 6 estão disponíveis.
	Hoje não está disponível, então não posso oferecer nada. Não está disponível em Microsoft, não está disponível em Nucosutor, não está disponível em nenhum lugar. Então, o que que se faz para viabilizar essas 6 soluções diferentes?
	que é o propósito para fazer. Mas o propósito é muito simples, gente, porque a arte não sabe. E a gente aprende como? Podendo propor, a gente aprenderá o que é melhor propor.
	As seis alternativas, não ordenadas, não priorizadas, saíram do decisional. Quem diz o que dá para oferecer para o cliente, independente se ela está priorizada ou não, por exemplo... E, na minha visão, era o Decision Hub. Por quê? O Decision Hub foi lá e consultou a política, não sei o quê, consultou o preço não sei o que lá, consultou o próximo... Então, pra mim, o Decision Hub, a gente...
	A gente focou muito na priorização da MPV, mas pra mim ele também é o fornecedor das alternativas, que é o que o agente vai consultar o que ele pode oferecer e quais são os... os ranges e os guardrails que ele pode oferecer, o que a gente cuspiria no portal de negociação dentro do app ou na web.
	web, ou que o consultor acessaria se o cliente está disputado. É isso que eu enxergava nesse momento. É que a gente foi mais propusto, porque a gente sim quer... Hoje a nossa frustração é para um cliente perfeito. Ele entrou em contato com a gente ou atendeu a primeira ligação do construtor. O construtor não sabe o que ele pode fazer com o cliente e qual é a ordem dele. Essa é a nossa situação. Mas independente da ordem...
	O nome não pode ser decisão rápida, isso não se trata de decisão, isso se trataria de catálogo.
	e ver se dá para fazer e em que condições. Em quais condições? Isso. Perfeito? Tá feito. Quem faz o carro desenhado? O outro bicho? O papo. Qual é o papo?
	A gente de cobrança, aqui está fazendo um negócio assado com o cliente, está fazendo os lamados...
	Então o que fazemos? Tem um CPF de uma application, você pega essa application e você pega 50 cotações. Você pega as 50 cotações, tem outro cara que o que faz é um ranking de cotações.
	E depois mostra o resto, mas escondidas. E tem um carinha, porque o que faz? Mostra isso. Tem um agente que o que faz? Ele estabelece uma conversa com o cliente oferecendo primeiro o que?
	falar com o cliente, ou ligar com o telefone, de um agente, então o ponto, não sinto que isso seja esse shelf preenchido, que seja a resposta do agente.
	que cada um deles tenha atribuição para poder fazer o que queder para o segundo cliente ou o que que não.
	Mas eu acho que a gente está se limitando, por exemplo, a agente como se fosse só conversacional. Eu posso ter um agente no meio do caminho ali, coletando dados, tomando decisão e estruturando isso de forma determinística. Não necessariamente ele está em um canal de conversa nacional, mas eu posso ter uma inteligência ali.
	A gente vai conferir, a gente tem decisão ali, sabe?
	Sim, sim, é isso que eu estou dizendo. Então, não somente a gente se limita a chat.
	O Aurélio falou parte do que eu ia trazer aqui, que é uma discussão que a gente já estava tendo em Apple, né? Apple, por exemplo, a gente está discutindo a construção de telas dinâmicas baseado no comportamento, na audiência que aquele cliente se enquadra. Se ele é um cliente que está devendo e já fez, ele monta a dashboard e o que o cliente tem acesso baseado nisso.
	E na frente dessa montagem a gente estava discutindo justamente a criação de um agente que decidia ali qual seria a melhor estratégia de... de dashboard para aquele cliente, muito na linha do que a Aurélia falou, é um agente que está tomando uma decisão sobre o que é bom para aquele cliente ou não, para ser mostrado e afim.
	Então, não necessariamente é um agente conversacional, é um agente que está organizando tudo isso por trás.
	Conexões para 6, ou CX para 6, ou CRO-SET, isso é o que nós estamos fazendo hoje.
	Muita gente sabe que tudo que podemos fazer é o primeiro passo para depois construir acima. Não é suficiente. Primeiro, vamos fazer tudo isto.
</content>
</page>
---
title: Visão das operações agenticas (AgentOps)
date: 2026-10-01
datetime_madrid: "2026-10-01 18:29"
datetime_brt: "2026-10-01 13:29"
source: notion-meeting-notes
notion_page_id: 3eced3be185b8179821ef688f0c19666
notion_url: "https://app.notion.com/p/3eced3be185b8179821ef688f0c19666"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4417
raw: _raw/reunioes/2026-10-01_visao-das-operacoes-agenticas-agentops/notion-f0c19666.md
raw_id: reu-2026-10-01-visao-das-operacoes-agenticas-agentops
---

# Visão das operações agenticas (AgentOps)

## Resumo

### Tarefas
- [ ] Maria para liderar e coordinar a definição dos requisitos funcionais do negócio para cada uma das quatro atividades (observabilidade, gestão de transbordo, curadoria e melhoria contínua)
- [ ] Definir requisitos técnicos de ferramenta e plataforma a partir dos requisitos funcionais do negócio
- [ ] Decidir se será uma única ferramenta ou duas separadas (observabilidade + transbordo vs separadas) após análise dos requisitos
- [ ] Avaliar se Daniel consegue acessar o sistema
### Progresso
**Modelo de operação definido**
- Três operações agênticas rodando em paralelo na jornada do cliente:
	- **Aquisição**: novos clientes (First Loan) e returning (usuários registrados)
	- **Gestão de portfólio**: clientes existentes, incluindo top-up, cross-sell, estruturação, cobrança, retomada e CIEX
	- **Back-office**: suporte a ambas operações com automações e tarefas específicas
- Camada técnica transversal dando suporte (EI Platform, ITOps, SecOps)
**Quatro atividades identificadas para cada operação**
- Observabilidade do negócio: monitoramento quase em tempo real com supervisor N1
- Gestão de transbordo: consultores atendendo casos que agentes não resolvem
- Curadoria e avaliação contínua: análise diária de performance e casos que falharam
- Melhoria contínua: cadência semanal de mudanças na arquitetura agêntica
**Evolução do conceito de transbordo**
- Manter o agente responsável pelo processo end-to-end
- Minimizar envolvimento humano: preferir aprovação ou input adicional ao agente ("API humana")
- Contato direto humano-cliente deve ser mínimo (menos de 1% dos casos)
**Padronização como fundação**
- Plataforma plug and play com requisitos padronizados para criação de agentes
- Padronização de informações e eventos permitirá monitoramento mais simples no AgentOps
### Bloqueios
**Decisão de arquitetura de ferramentas**
- Indefinido se haverá ferramenta única ou separada para observabilidade/curadoria vs gestão de transbordo
- Dúvida se consultor de transbordo precisa de acesso à observabilidade e vice-versa
- Possibilidade de integração entre duas ferramentas com mudança de visão
**Escopo da plataforma de transbordo**
- Indefinido se plataforma AgentOps deve abarcar interface de atendimento ou integrar com ferramentas existentes (como Twilio Flex)
- Necessidade de evitar reconstruir ferramentas que já funcionam bem no mercado
**Visibilidade técnica vs negócio**
- Exemplo recente: queda de conversão de 1 a 30 no agente por falha técnica após atualização
- Time de negócio precisa de visibilidade de métricas técnicas para diagnóstico rápido, mas responsabilidade de resolução permanece com engenharia
- Necessidade de alertas e diagnósticos centralizados
**Autonomia da plataforma**
- Definir alçada técnica: até onde pessoas não-técnicas podem fazer mudanças (prompts, testes A/B)
- Mudanças maiores de arquitetura continuarão exigindo time de engenharia
**Integração de novas áreas**
- Dúvida sobre como incorporar áreas futuras como marketing (top of funnel)
- Necessidade de manter plataforma moldável para crescimento
**Convergência com observabilidade de foundation**
- Overlap de tooling entre AgentOps e frente de observabilidade técnica
- Necessidade de convergir métricas técnicas e de negócio sem reconstruir do zero

## Transcrição

Aurelio. Tudo bem? Tudo ótimo. Beleza. E aí, Tchau.
Será que seria legal dar para o Daniel um teste, ver se ele consegue entrar aqui?
das contas da AWS, sabe? Acho que a gente tem que organizar e dizer que isso aí, cara, só vai sair desse jeito, senão...
Vamos ficar mais 10 anos tentando mudar, mas vamos conseguir, entendeu? Fica por aqui, vamos lá. Boa tarde. Boa tarde, Ricardo. Tudo bem? Tudo bem, tudo bem por aqui.
Ai...
Oi, pessoal. Boa tarde. Boa tarde, Maria.
Tínhamos algumas pessoas mais por aí, não? A ver... Sandomá... Sandom... Assim que a gente diz, não é?
O que é isso?
Esperamos um minutinho, começamos.
vou a compartilhar a tela com a nota o pedido eu coloquei agora no convite então acho que não precisa esperar eu não sei se ele vai conseguir entrar Ok, ok.
Estou gravando ele aqui também e faço contas para ele.
É isso aí, tamo junto.
Então, vamos lá, o Sandrana está aí. com a câmera pesada, mas vamos lá, a ideia era mais comentar a Sinc, porque o Sérgio me comentou que ele não poderia estar viajando hoje, amanhã. Mas, como já tínhamos marcado esta reunião, pensei em aproveitar um pouco. Então, entendo que vocês tiveram a oportunidade de...
ver um pouco o documento. O tema principal, eu acho que, vou ampliar um pouco aqui, desculpa.
O tema principal eu acho que é este, antes de falar de plataformas, tecnologias, etc, qual é o modelo de operação? Então, o que estamos falando é que desde o ponto de vista do que tem a ver com a jornada do cliente, temos três operações que estão... relacionadas, inevitavelmente, mas que também são um pouco como blocos diferentes. Por um lado temos o mundo de aquisição, o mundo de gestão do portfólio, uma conversa inclusive mais grande que já tivemos nas últimas semanas.
que uma melhor forma de separar as coisas do que tínhamos antes, que temos um objetivo que é adquirir clientes, e isso pode ser novos clientes, First Loan, novos clientes ou pode ser retarning, que inclui usuários na base de register users, etc. Vai ser um objetivo que é incorporar novos clientes à base de clientes de acréditos. Vai ser um bloco.
Outro bloco é, sobre essa base de clientes da Creditas, trabalhar, incluir muitas coisas, incluir top-up, cross-sell, estruturação. cobrança, retomada, CIEX, etc. Todo ciclo de engalhamento com o cliente, ou a pessoa que já é cliente de acréditos. Estou trazendo esses dois blocos que estamos trabalhando com o Renato, com o Sandoná, com a Camila, estou trazendo isso aqui.
temos estes dois blocos de sistemas agênticos que vão estar trabalhando em paralelo e logo temos o bloco de back-office que na verdade dá suporte a ambos os outros blocos de aquisição e estado de portfólio mas que é de uma natureza diferente, porque já não está focado em conversar com os clientes, mas em se acusar de tarefas concretas que têm a ver mais com automatização, às vezes com código determinístico, etc.
Então temos essas três operações rodando em paralelo, que na verdade são como uma extensão natural dos squads que temos agora de sales, collections e back-office. O conceito é mais grande, mais amplo. Então, essas operações hallênticas estariam rodando em paralelo. Logo temos uma operação técnica.
que tem a ver com a plataforma tecnológica que dá suporte a tudo isso, que é transversal, que está na base das operações em paralelo. que tem que ver com tudo que estamos construindo dentro de EI Platform, mas também com a peraçada de ITOps, SecOps, etc. Que é a casinha azul aqui.
Então, por um lado temos este bloco, incluindo esta parte, que é a operação de aquisição, este bloco, incluindo esta parte, a operação de gestão por fóreo, este bloco, a operação de back office. e logo temos o bloco de engenharia. Esta parte de aqui o que quer dizer é que está em uma mesma plataforma
para as três operações, mas cada operação tem o seu uso dessa plataforma em paralelo. Mas, desde o ponto de vista de capacidades, é a mesma. A plataforma base vai ser a mesma, mas o uso vai ser diferente provavelmente aqui em Adkississau que aqui em Back Office.
porque a natureza da operação no dia-a-dia vai ser diferente, não é? E acho que até aqui estamos todos alinhados, não é? Não sei se alguém tem algum comentário, avisado diferente. Ricardo, rapidinho, eu tenho um comentário tático que a gente pode falar depois, tá? Pra não roubar muito tempo. Mas eu imagino que grande parte dessas funções que hoje aparecem ali como Agent, Owner ou N1, por exemplo, eles já são feitos meio que dentro da Factory, de alguma forma, né?
Sim, eu não entrei nesse detalhe ainda, mas sim, sim, exato. Sim, até por isso que eu vou falar, a gente vai discutir agora, mas é só por um ponto que eu fiquei pensando aqui. Sim, sim, eu ia comentar a continuação sobre os papéis das pessoas, sim. Mas tem que ver com tarefas que já estão acontecendo na EI Factory, em parte ao menos.
evoluções e agentes que não estão hoje dentro dessas três factores, vou viajar um pouco aqui, por exemplo, marketing. Entendo que marketing se acoplaria ali em aquisição, né? em algum momento, acho que a gente só precisa ter esse cuidado de deixar a ferramenta moldável o suficiente para depois que a gente conseguir crescer em termos de...
áreas como, por exemplo, marketing, a gente conseguir dentro dessa plataforma absorver isso também, penso assim, ou não, a gente vai limitar aqui. Sim, a ver, marketing hoje é uma área separada, é uma operação separada. Hoje, organizacionalmente, isso pode mudar ou não, no futuro. Dependendo disso, desde o ponto de vista do sistema hiético, seria um quarto sistema hiético que a gente poderia ter aqui, que está trabalhando na parte de top of funnel.
Ou poderia estar integrado, se a gente em algum momento decide integrar marketing e adquísito de autos em um único bloco. Agora mesmo está separado como área e como operação. Sim, só penso nessa questão de como isso deve acontecer no futuro, de a gente não se limitar a essas três frentes aqui, né? Deixar amarrado a ponta de não conseguir...
agregar novas áreas depois, né? Só isso. Ok. Me avisamos aqui em relação a esse ponto. Eu acho que a gente desenvolveu na plataforma que vai resolver esses três casos, ela pode resolver qualquer outro caso depois. Porque o que vai ser mais importante para isso acontecer vai ser na padronização da criação dos agentes. Seja ela por uma plataforma interna, seja ela por uma plataforma externa.
Quando a gente conseguir finalizar essa etapa de padronização das informações que as pessoas que fizeram enviar, dos eventos e afins, qualquer agente, de certa maneira... a gente vai conseguir monitorar de uma maneira mais simples dentro do Agent Jobs. Então, na minha visão, essa base fundacional...
de padronização, o que vai fazer com que a gente consiga ser mais plug and play ali nas informações que a gente está vendo para o Agent Ops. Eu ia fazer o mesmo comentário do Thi, acho que a plataforma nasce plug and play, mas você cria requisitos pra que quem vai construir agentes obedeçam e sigam o padrão pra ele se plugar, sabe? Assim como tem que ter critérios do lado de cá, tem que ter critérios de quem vai querer se plugar também.
É isso aí, então.
Ricardo, eu cheguei um pouquinho atrasado, não sei se você tratou isso no assunto, no começo, mas essa visão, você enxerga sendo especializada para agentes que trabalham de modo conversacional com o cliente ou é algo um pouco mais abrangente que isso? Não aqui estamos abarcando o que tem a ver com a jornada do cliente
Logo temos outros âmbitos dentro de acreditas que são diferentes, software development, finance, outro tipo de coisas. Aqui é o que tem a ver com a chamada do cliente, dividimos o mundo. Por um lado, entre adquisição e adquisição de clientes, porque não há cliente convertido em cliente, isso pode ser clientes completamente novos, ou pode ser o returning de usuários registrados.
Logo temos Estado de Portfólio, que são estados que já são clientes, e isso inclui todo ciclo de vida do cliente. cobrança, retomada, reestruturação, etc. E logo o back-office que está dando suporte a ambas as operações. Tratamos essas três operações.
que podemos separar bastante bem e que são também como evolução natural dos squads atuais, de Sales mudando algo mais amplo que adquisição, de Collections e Ex mudando algo mais amplo que o que a gente já vê chamando... e estado por fôleo, estamos trabalhando um pouco nesse modelo, não só a nível agêntico, mas em geral, eva-cofis. E depois, o que é transversal, horizontal a tudo.
e a camada técnica, que se basa nela e a plataforma se conecta com ATOPS, ECOPS, um pouco aperaçado, de engenharia que dá suporte aos operadores do negócio.
Ok, mas nem todos têm contato direto com cliente, perdão, nem todos têm contato direto com cliente necessariamente, certo? Ou todos aqui, a princípio, sim. Pensando aqui no cenário de agentes especialistas ou casos de automações internas que sirvam clientes que são baseados em agentes, só pra enxergar o escopo aqui.
Sim, por exemplo, na parte de back-office podemos ter agentes que realmente não conectam diretamente com o cliente, trabalham on the back Nos outros âmbitos, tipicamente a adquisição e a vista do portfólio se vão ser agentes conversacionais falando com clientes. Pode haver alguma seção também a isso.
Acho que só para dar um pouco de conceito, a gente geralmente trabalha áreas que agregam valor na jornada e áreas que são administrativas, a parte mais executiva, por exemplo finance, people, legal, essas coisas assim do tipo. Teoricamente não deveria ser o fórum objetivo inicial, mas o que agrega valor na jornada do cliente, tanto para a concessão do crédito quanto para a manutenção dele no portfólio, deveriam ser as prioridades, o que não impede no futuro, mas eu acho que só para quebrar focos assim.
Sim, no futuro vamos poder ter outras operações alienticas, inclusive do negócio, por exemplo, a parte de funding. A parte do funding, pode ser que agora é um pouco difícil de ver por toda a complexidade que temos de relacionamento com os fundos, que cada um é diferente, mas imaginemos no longo prazo, podemos ter a capacidade de automatizar isso com a gente, etc.
Poderia ser outra operação agêntica. que forma parte do negócio mesmo, não é People, não é Legal ou outras coisas. Agora mesmo estamos focando no que é propriamente a jornada do cliente. que são estes três blocos. Então, um agente conversacional, ele vai ter que poder falar no WhatsApp, por exemplo, então a plataforma tem que levar isso em conta de alguma forma também, de juntar uma plataforma de comunicação, etc.
Claro, exato. Isso dentro da camada técnica temos que incluir isso, com exau, com tuílio, com meta... com os canais de interessar com o cliente. Então, aqui, até aqui está claro, não é? Então, logo temos, bom, a camada técnica não vai entrar agora em um tema mais de engenharia, não? Como levamos o modelo SRE.
para este tipo de operação que dá suporte às operações agênticas do negócio. As três operações, já falamos delas, acho que estão bastante claras. O que é interessante, talvez esta parte aqui, porque temos, por um lado, dentro do que a operação de cada um destes três blocos
Temos como quatro tipos de atividades, uma primeira que é a observabilidade do negócio, que é essa labor de monitoramento, as métricas, sabe do negócio, volume, conversado, transbordo, fio do cliente, desvios, etc. quase em tempo real, intradiário, cada certos minutos e aí temos um rol, uma pessoa que é um supervisor N1, que está olhando, operação todo o tempo.
vendo essas métricas, vendo alertas, etc. E resolvendo alertas ou incidentes de capacidade, senão temos um N2 detrás. Essa é uma atividade. Depois temos outra, diferente do estado transbordo, que atende aqueles casos em que alguém não tenha capacidade de defesar.
o caso com o cliente, agora falamos um pouco disso, isso acontece em tempo real e é outro perfil diferente, é o consultor de transbordo, é o perfil mais parecido ao que é o consultor de vendas ou de coleções hoje. mas também muda o perfil, o papel, etc. Depois temos aqui um caso concreto. Aqui já começo a ter alguma dúvida se estes dois papéis...
São duas atividades, dois papéis ou uma, mas aparentemente poderiam ser duas. Porque tem a ver mais com uma atividade diária de bala engenheiro que está continuamente fazendo essa balação da operação, não desde o ponto de vista de observabilidade, de que opera.
Mas desde o ponto de vista de Eval, de fazer uma balaçada contínua, da performance, de que casos estão falhando, como aprendemos desses casos, como melhoramos esses casos. Logo, já tínhamos o que é propriamente a maioria contínua do sistema, que tem uma cadência mais semanal, que já é ir criando esse backlog de mudanças na arquitetura iêntica, os prongs, os skills, os conectores, os modelos que usamos. Todo esse trabalho que, na verdade, é o trabalho principal que vocês vêm fazendo.
ao longo de dois meses, de testar, aprender, iterar arquiteturas, uso de modelos, etc. São essas quatro atividades que poderíamos... Não sei se agrupar ou não as duas últimas dentro de um mesmo bloco.
Ricardo, duas dúvidas que, para mim, eu acho que impactam bastante no backlog do Agents Office, ou no papel do Agents Office, na minha visão aqui. Maria, se você discordar, pode ficar sobre a vontade, tá bom? A primeira é justamente nessa parte de melhoria contínua, seja ela junto com a curadoria ou não.
Minha visão aqui é, a gente quer que o agente enganilhe essa pessoa, que não necessariamente vai ser uma pessoa técnica. Ela faça isso através da plataforma. Então ela tem essa capacidade, a plataforma tem essa capacidade de fazer alterações de pronte, conseguir promover um teste A-B ou algo do tipo.
E a plataforma, que hoje não temos esse mecanismo, hoje quem faz isso acaba saindo o time um pouco mais técnico, tirando a mudança de pronto, que são coisas mais... mais simples, dá pra se fazer, então aí a gente precisa pensar qual vai ser a alçada, né, a técnica, essas pessoas vão ter autonomia ali de fazer pequenas mudanças e afins.
E a plataforma, esse pra mim é um ponto relevante, e o outro é sobre a gestão do transbordo. A gestão do transbordo pra mim, a minha dúvida é, a plataforma vai ter que abarcar também. a interface, seja só uma interface que está replicando o atuílio ali dentro, mas ela vai ter que abarcar também os processos de atendimento, igual a ferramenta do Atuílio Flex tem, e afins.
Ou essa parte de de fato tá respondendo o cliente e isso vai ficar como responsabilidade mesmo das plataformas que a gente já tem. Sim, não sei se entendi bem o comentário da pergunta. O primeiro eu concordo, o time de um negócio A operação do negócio deveria ter a capacidade de fazer mudanças até certo ponto nos prontes, nas esquias, conectores, etc.
Se a mudança já envolve uma mudança mais grande de arquitetura, etc, vai ter que trabalhar com um ótimo técnico de engenharia. Logo, em estado de transbordo... Esse é um pouco o tema de Abaixo, que o Trás-Bordo, avisado que estivemos conversando com Sandoná, com Renato, com Deque de faz um...
nas semanas, sobre o conceito de transbordo, é que o conceito é tratar de, na medida do possível, manter o... ou agente responsável de todo o processo em tuem Isso quer dizer que o envolvimento humano tem que ser o mínimo possível Isso quer dizer que se o humano pode só aprovar, aprovar e já está Que se o humano pode dar apoio, dar mais contexto, mais informação, acesso a ferramentas ou agente
sem ter contato direto com o cliente, é maior. Mas, de algum ponto, pode ser que o humano tenha que intervenir diretamente na conversa, mas isso seria os casos a minimizar. Então, desse ponto de vista, o que precisamos é uma ferramenta que permita, primeiro de tudo, essa comunicação entre o consultor e o agente.
O valente é um pouco esse conceito de API humana, que você chama de API, que é um humano que está dando input adicional ao valente para refletir esse caso. Essa é a primeira comunicação. Mas depois vamos precisar também de uma casuística de que o humano, inclusive por motivação regulatória,
pode precisar entrar diretamente na conversa com o cliente, então essas casuísticas, sim, idealmente, deveriam estar na plataforma. Aqui, de novo, é uma dúvida. Vamos ter uma única ferramenta para observabilidade e estado de transbordo, curadoria e aprendizado?
ou pode ser duas ferramentas, uma para observabilidade e, inclusive, curadoria de aprendizado, outra para o que é propriamente o transbordo. Eu acho que como hipótese... Poderia estar tudo aí, as três coisas, mas é um tema também a decidir.
Maria e Renato, vocês vão falar sobre esse tema? Tá, então pode passar na frente. Só um ponto, eu concordo sobre o primeiro ponto. forcando. Tenho dúvida também do segundo ponto, se tem que ser na mesma ferramenta ou em duas separadas. Eu acho que o consultor, ter acesso aqui, enfim, fico um pouco na dúvida.
Hoje é separado e funciona bem. Hoje é separado, sim, exato. É que a funcionalidade é diferente. Outra coisa... que provavelmente para o consultor de transbordo possa ser útil ter visibilidade da parte de observabilidade e vice-versa, que para o supervisor N1
pode ser útil também ter visibilidade de como está evoluindo o transbordo esse dia, não é? Então, não sei se é como duas ferramentas que se integram em uma tela que você pode mudar de uma visao a outra visao, algum conceito desse tipo, não é?
O que eu entendo é que a gente só tem que ter cuidado para não sair construindo ferramentas que já existem e que no mercado já funcionam muito bem, então, por exemplo, não é replicar um mantuílio flex, mas às vezes integrar e como que você abre caminho mais fácil para eu conseguir com nível de produtividade ir rápido para outra plataforma.
Acho que o principal ponto é como a gente evolui para que no futuro tenha menos transbordo em que hoje o principal ponto de transbordo é eu recebo e continuo até o fim. Mas a gente deveria evoluir para eu escalo para o humano, pego a opinião dele e continuo como a gente. A partir do momento que eu faço isso, o foco da plataforma deveria ser muito mais nessa experiência e o que eu levo de...
resultado, contexto para o humano, para que depois ele consiga conversar com a gente, interagir. Então, porque agora o nosso nível de transbordo, ele ainda é alto, mas com o tempo, à medida que a gente vai incrementando e avançando nas factories, nas frentes, ele vai ser reduzido.
Então, deveria ser pequeno, né? Então, para a gente não colocar fôlego e energia onde não precisa.
O meu comentário é um pouco nessa linha, só tratando ali principalmente da primeira linha, que eu vejo que tem bastante convergência com a frente de observabilidade de foundation. em que a gente está justamente tentando subir o nível de abstração das métricas que a gente está acompanhando para saírem só de métricas técnicas, e dar uma visibilidade a nível de sucesso.
do ponto de vista de negócio da operação também. Aí tem uma discussão para a gente ter que, a princípio, isso estava direcionado para a engenharia, certo? E com um propósito mais de operações, mas eu enxergo que o tooling tem muito de overlap aqui. E aí eu até acho que é importante a gente não tentar reconstruir porque é algo complexo de construir do zero. Sim, exato. Eu acho que o tooling tem que ser único.
É certo que as pessoas de engenharia, se podem ter certas visibilidades métricas do negócio melhor, e as pessoas do negócio, se podem ter certas visibilidades métricas técnicas melhor. mas, ao mesmo tempo, a responsabilidade de estar bem separada. Se há uma falha técnica, é responsabilidade do time de engenharia. Se há uma falha de negócio...
e a responsabilidade para a saúde do negócio. É um pouco o que temos que combinar.
É, como responsabilidade eu concordo, total, o que eu ia trazer só foi o ponto que eu trouxe ali no Slack, se são essas quatro atividades ou se a parte de observabilidade técnica. Ela também não deveria entrar aqui. E por que eu trago isso, tá? Esse mês mesmo a gente teve uma queda de conversão no agente de 1 a 30.
por uma falha de uma ferramenta que foi sobreposta de uma atualização que a gente fez. Ficou ali um tempo sem, a gente já retomou, enfim, tudo certo. Mas acabou acontecendo uma queda de conversão por uma falha no processo técnico que acabou acontecendo.
E é isso que eu trouxe ali no Slack, como a pessoa que está tocando isso, ter toda essa visão, conseguir enxergar tudo isso para poder tomar as melhores decisões, senão parece que ela fica meio míope, né? e não consegue enxergar. Sim, mas eu acho que o ponto de novo é na medida que a ferramenta da operação do negócio possa incluir certa visibilidade dessas métricas técnicas, melhor.
Porque assim é automático que vocês entendem o que está acontecendo. Mas isso é um tema de ter informação, já. Sim, sim, não é ilaterar. O importante vai ser que o time de engenharia de ITOs, de SecOps, estão ouvindo essas métricas também, podem atuar sobre a causa e resolver rápido. De fato, hoje é assim. Se temos um problema...
de uma incidência na AWS, na infra, ou que seja, ou em comunicação, networking, etc., o negócio não tem visibilidade do que está acontecendo, nenhuma. Mas o time de engenharia entra em tempo real a resolver e poder ter essa conversa com o negócio para explicar, etc. Mas de novo, há efeitos de informação, visibilidade, perfeito, mas...
Logo, a responsabilidade está separada em dois planos. não tem IA nesse mundo, né? Aí eu vou ver o absenteísmo do meu time. Putz, será que o time tá faltando, né? Hoje é meio que o hora da conversão... E a primeira coisa que eu vejo é a minha saúde sistêmica, se está tudo certo, se tem alguma coisa falhando e tal, e estando tudo ok eu vou para as outras análises, né? Inclusive porque essa camada técnica é transversal, é horizontal a tudo.
Então, se temos uma falha técnica, é possível que esteja afetando todas as operações em paralelo em um momento dado. Então, o importante é que o time de engenharia detecte rápido e resolva rápido. Então, se vocês, desde a força do negócio, também detectam e entendem o que está acontecendo, fantástico. Mas é só um tema informativo, porque vocês não podem fazer nada para resolver isso.
Tem que esperar que o time de engenharia resolva, não é? Tiago? Acho que só colando aqui à frente do Tiago, Zandonar, a minha dor também é muito parecida com a sua hoje em dia, na gestão aqui, porque a gente precisa ter diagnósticos rápidos, né? e muitas vezes não é a performance do agente, foi uma fonte externa que começou a ficar indisponível alguma coisa do tipo. Então acho que a provocação é conseguir ter esses alertas e esses diagnósticos.
centralizado aqui, mas não necessariamente a solução, o acompanhamento de forma aprofundada tem que ser aqui. Acho que tem que ir na outra camada de sustentabilidade técnica, né? Mas sim, o negócio tem que conversar a métrica técnica com métrica de negócio.
É, mais uma dúvida. Não, o meu é bem raro. É uma opinião para a visão aqui, que esse gestão do transbordo, na minha opinião, ele não deveria falar com o cliente não, ele deveria sempre falar com os agentes, tentar resolver. Se ele não consegue resolver, ele transborda para um bando, mas que está dentro da operação tradicional. Não, não vai ter operação tradicional.
Dentro da ferramenta, não vai ser a mesma pessoa que pode estar aqui dentro da operação, mas esse gestor do transbordo para mim e a visão que fala com o cliente são diferentes na minha visão. Não, mas é que não vamos... É que a casuística... O consultor de transbordo falando com o cliente deveria ser mínima, deveria ser tão pequena que você não vai ter pessoas que só se dedicam a isso, porque estariam...
todo tempo sem trabalho, então o consultor de transbordo, eu entendo, que estaria às vezes aprovando coisas aos alientes, às vezes dando input adicional aos alientes, ou acesso a ferramentas adicionais aos alientes, e às vezes, no pior dos casos, falando diretamente com o cliente, mas isso deveria ser muito pequeno, menos de um 1% dos casos. Então não dá para ter, provavelmente, uma pessoa fazendo só isso.
Primeiro, combinado que a parte da observabilidade do negócio pode incluir certas observabilidades técnicas a nível informativo. mas não há responsabilidade disso que vem dia a dia. Minha sugerência para seguir seria tomar estas quatro atividades, para cada uma delas fazer
fazer a definição dos requisitos da operação, que precisa o time do negócio na parte de observabilidade, na parte de transbordo, quais são os requerimentos funcionais do negócio. E, partindo dos requerimentos funcionais, quais são os requerimentos técnicos a nível de ferramenta e plataforma. Vendo isso em detalhe, podemos terminar tomando a decisão de se é uma única ferramenta, são duas ferramentas, uma para o transbordo, outra para o resto.
ou se a parte da maioria contínua está separada, porque isso é uma cadência semanal diferente ou está integrada com o dia, entendem um pouco, não? algumas dúvidas ainda, eu acho que a melhor forma de ir fazendo critério, fechando essas dúvidas, é desse jeito, tomar as quatro atividades, concretar requerimentos funcionais do negócio,
concretar requerimentos técnicos e ver desde o ponto de vista de engenharia de sistemas de plataforma, qual é a melhor forma de criar isso, tudo integrado, em duas ferramentas diferentes, etc. Claro, se vocês acharem, continuamos trabalhando um pouco nessa direção. Aí, Maria, você lidera, coordena um pouco este trabalho, ok?
Perfecto, Obrigado. Seguimos falando.

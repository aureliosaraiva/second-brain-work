Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14 as of 2026-11-05T13:30:22.925Z:
<page url="https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Estrategia nova arqutietura HE <b><date start=\"2026-11-05\" start-time=\"09:30\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-05T13:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-05T12:30:00.000Z","url":"https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14">
Estrategia nova arqutietura HE <b><date start="2026-11-05" start-time="09:30" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Fazer exercício de estimativa de escopo com o time antes da reunião de terça-feira e compartilhar com o grupo [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80d7be54e68f1414fc0e]
- [ ] Preparar 2 slides com o racional da estratégia de releases (incluindo PQ na Release 1.1 ou 2.1) para guiar a discussão de terça [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80baba89da3266a2c398]
- [ ] Discutir e detalhar implementação do retorno à esteira antiga via Correlated Message do Camunda após o Proposal Choice [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80cfb9aed151abffca5e]
- [ ] Marcar call com o contato português que implementou o [Temporal.io](http://Temporal.io) no Miro para trocar experiências sobre versionamento de workflows [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80a3b124d502927bb63b]
- [ ] Adaptar o minutador para depender de dados de LAP/Person/Asset (entidades de plataforma) em vez do Home Core [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80bd8406d6fba2dbe13a]
- [ ] Reforçar com Ricardo a premissa de foco em back-office e independência do time de IA/eAffect [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80de9987d985ebbd920e]

### Progresso

<b>Divisão em duas Releases</b>

- A modernização do Home Equity foi dividida em duas releases: [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80fb8bb0d6d2b2571de2]
  - <b>Release 1 (R1):</b> Vai até a etapa de análise de crédito e escolha de proposta na nova arquitetura, devolvendo o cliente à esteira antiga no ponto correto
  - <b>Release 2 (R2):</b> Big Bang — restante completo da esteira na nova arquitetura, sem sincronismo com a esteira antiga

<b>R1 — Implementação em andamento</b>

- Bifurcação de tráfego no Home Core já em desenvolvimento; estimativa de conclusão até o dia seguinte à reunião [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80fda1f2e71f232316f3]
- Públicos excluídos da R1: <b>B2B</b> e <b>Top-up</b>, por complexidade específica (B2B impacta portal do parceiro; Top-up tem escopo de NR) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80789295d162bb8d23ac][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80d39a74e35bbf27fdd9]
- Roll-out será por <b>canal de entrada</b>, não por perfil de cliente (diferente do que foi feito em AutoEquity) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80d39a74e35bbf27fdd9]
- Modelos de propensão e originação de probability serão executados na nova arquitetura (entre PQ e análise de crédito) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b806f95e4e1822c6ce64e]
- Léo testou viabilidade do <b>Correlated Message</b> do Camunda para iniciar instância em ponto específico após Proposal Choice — funcionou, mas implementação ainda precisa ser detalhada [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80e588c2efa685c94e2f][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80cfb9aed151abffca5e]
- PQ ficará na arquitetura atual na R1; pode ser incluída em uma release intermediária (1.1) com esforço pequeno [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80bbb795ebbacba2d549][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80baba89da3266a2c398]

<b>Time e recursos</b>

- Time atual: Léo, Leonardo Willers e Marson, com Renato — 3 pessoas ao total (Léo tem histórico em home) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80d5b703f78beca4a7d0]
- Previsão de realocar pessoas de AutoEquity para Home à medida que home ganhar proporção [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80febb78c051161387ee]
- Motores dedicados: Fernando, Henrique e Sílvio (Sílvio dedicado full para home) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80789705deed48b9f036]
- Tiago (staff de home) trabalhando em paralelo para levar o minutador de Electron JS desktop para web/back-office [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80c7a3f7cfc692db1c95]

<b>Estratégia de produto</b>

- Premissa clara: <b>replicar o que existe</b>, sem grandes mudanças de produto ou autosserviço — foco em back-office e operações assistidas [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b807c83a8fddc321dda03][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b804698a8ff889f07c3a5]
- Lição aprendida de AutoEquity: não depender do time de IA/eAffect para avançar; engenharia lidera e define prioridades [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b807baf70fac2d702c75d][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b803891e9d82bf582dfbe]
- Viabilizar IA Factory na nova arquitetura <b>não será prioridade</b> nos primeiros 3–6 meses [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b801ebd15d10a61cbd25c]
- Algumas melhorias pontuais de processo serão feitas onde faz sentido (ex.: unir tarefas redundantes de recebimento e análise de laudo) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80e79a76dc4838ce133e]

<b>Business Process (BP)</b>

- Há bastante automações de BP hoje na esteira de home (controladas via PipeFy, Make, planilhas) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80e69d25f1b61bb0b05f]
- Grande parte deve ser eliminada naturalmente pela nova arquitetura
- Carterização (distribuição de leads entre times) é o ponto mais complexo — solução será a mesma usada em AutoEquity (Zorro/plataforma já existente) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80d7a5ccc7b0b75ab3dc]
- Processos de BP estão bem catalogados, o que facilita a migração [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80e18876ea1ba04cd018]

<b>Orquestrador (</b>[<b>Temporal.io</b>](http://Temporal.io)<b>)</b>

- Visão de usar o Temporal de forma <b>minimalista</b> por enquanto; evitar acoplamento excessivo [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8030b601f30631784245]
- Oportunidade identificada: usar <b>sub-workflows</b> no [Temporal.io](http://Temporal.io) (similar ao que Camunda fez) para reduzir impacto de atualizações de versão de fluxo — problema mais crítico em home que em auto [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80728cd7e92e3084786b][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80eb8011ea411f7ee5a4]
- Marcelinho tem canal próximo com time da Temporal e marcará call nos próximos dias [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8002b61bf1bd3f6544fc]
- Discussão sobre dedicar ao menos uma pessoa à evolução técnica do orquestrador em 2027, como time de plataforma fixo [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80b3b28eed76d3d37792][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8022bfb9f861c5ba52f2]

<b>Meta para Q4</b>

- Objetivo pessoal declarado: entregar a R1 completa (análise de crédito + escolha de proposta na nova arquitetura) ainda em Q4, baseando-se no baseline de AutoEquity (perfil ouro em \~2 meses) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b806e9f3ee15c4d5637a0]
- Casos com múltiplos participantes podem exigir fallback e serão avaliados como corte de escopo [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80bd9914c17bb35d6b9d]

### Bloqueios

- <b>Estimativa de velocidade do time incerta:</b> time é novo, ainda sem noção clara de vazão e capacidade real [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80b38ea8fddbda7f271f]
- <b>Dependência de Motores/Risco:</b> ponto mais crítico para a análise de crédito; Drivers do Crivo ainda precisam de ajustes para cenários de home (ex.: múltiplos participantes) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80288f5fcdd5376483d1][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8084a868fabb134ffcd4]
- <b>Complexidade da R2:</b> sem sincronismo com a esteira antiga, não será possível passar tráfego real até a esteira nova estar completa ponta a ponta [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b801aa2fbfd7e650eab4b][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b803498e5f5fa789d8ed7]
- <b>Alinhamento de expectativas com a BU:</b> fim de esteira (formalização, liberação) ainda é controlado em PipeFy/planilhas — haverá pressão por soluções que não serão priorizadas inicialmente [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8021885dc2261779df71][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8095abd0fe468152edaf]
- <b>Pressão da IA Factory (eAffect):</b> já montando time de home e pedindo headcount; risco de conflito de direcionamento como ocorreu em AutoEquity [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80c2862cdb7ad7c0ba53][^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8079b0e3c6a1ab0a33e6]
- <b>Versionamento de workflows no </b>[<b>Temporal.io</b>](http://Temporal.io)<b>:</b> retrocompatibilidade ou migração de versão de fluxo é desafio mais latente em home (jornadas muito mais longas) [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b80c38da6c04909edcfdc]
- <b>Discovery ainda em andamento</b> para partes da jornada, impedindo estimativas mais precisas [^https://app.notion.com/p/40fed3be185b81139fefd1edb235fc14#40fed3be185b8098b945deadb983afdf]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
A cola é mais chatinha, assim. O exame em si não é nada, porque você não vê nada. Você apagou e já era. para o que está a ser preparado para o que está a ser feito.

Mais boa, turma, acho que estamos todos aqui. Eu puxei esse papo, que é um pedido do Maçã, para garantir que estejamos todos alinhados aí. de como a gente tá seguindo em Roberto, principalmente pelo papo, acho que vale pra gente como tudo tá alinhado também, mas principalmente pelo papo que a gente tem na terça.

É, não percebo um furcão.

Então a ideia é só ventilar um pouco, repassar um pouco do que a gente conversou no último ali e o caminho que a gente está seguindo e garantir que estamos todos na mesma página Você conseguiu colocar algum esquemático, algum slide, alguma coisa das ideias principais, ou não?

Eu tenho um, não tá tão legal, tá? Mas dá pra servir como guia visual aqui. Depois a gente destila isso pra um slide e apresenta. E depois eu reuso até na... no monthly de arquitetura peraí, só um minutinho que eu já puxo ele aqui

Eu estava trabalhando nele, eu peguei um desenho alto nível ali que a gente tinha, pedi para o Claudio gerar um slide, eu ia dar uma refinada nele porque ele é material da mão e eu acabei que eu não... Não botei mais energia nele aqui, mas acho que ele reflete um pouco da ideia, tá? É... O que que a gente tá...

organizando e fazendo já até no time de nova modernização de Home Ecology então a gente meio que dividiu em duas releases... opa, boa! Você que colocou ali pra transcrever É, eu vou botar pra português também, que tava em inglês Boa, valeu! A gente meio que convencionou de termos, meio que de certa forma, duas releases, né? Uma release inicial, em que a gente antecipa o valor, indo até a etapa de...

uma proposta na arquitetura nova e depois seguindo pela antiga e uma segunda release que aí seria o restante inteiro da esteira. Então, trazendo aqui num desenho, pra tangibilizar um pouco melhor, a gente tem aqui, na primeira entrega, a entrada do LEED, o signo LEED Form e a estrutura atual da B.U.

A PQ, ainda executando na arquitetura atual, acho que numa linha muito próxima do que a gente fez aqui com o Auto E pós-PQ, a gente tem o Split do público.

Para esse público inicial, a gente vai poder atacar, como a gente está olhando para um pedaço mais específico, a gente vai conseguir atacar ele de forma mais ampla. Só que eu tô excluindo desse público aqui, Topap, porque entra ali no escopo já de NR e Topap tem suas peculiaridades ali que eu acho que vale...

ser visto de forma apartada, é uma jornada diferente, e no primeiro momento, os leads de B2B. Porque B2B, pra gente poder trazer pra uma estrutura nova... que refletir também no portal do parceiro. Então, a gente tá excluindo esses dois públicos eh desse dessa primeira entrega. Os os demais a gente poderia atender

já essa primeira etapa aqui para mostrar a proposta. Então, resumindo, Donald, a gente tem... quais são os públicos que a gente incluiu e excluiu? A gente excluiu o B2B? B2B? E Topap. E Topap. Isso. E aí a gente tá olhando pra todos os públicos, né, tirando esses, porque essa é uma das coisas que pegaram um pouco na...

Em AutoEco foi justamente esse questionamento da gente adicionando perfil a perfil e numa jornada end-to-end.

É isso aí, tá maçã. A diferença aqui é que em alto... O roll-out foi pro perfil de cliente, que a gente fez, e aqui a gente tá falando que o roll-out aqui não é pro perfil de cliente, é por canal de entrada. Ou seja, canais de top-up em si... Top-up acaba sendo um perfil cliente, mas B2B, por exemplo, a gente não estaria colocando inicialmente, por exemplo, um canal. Ou seja, seria só as pessoas que entram pelo lead de forma normal dentro do teu processo.

Aqui a gente tá falando de desdiretos de First Law, aí entra o return, entra todas as características, a ideia é que a gente consiga fazer análise de crédito deles. na arquitetura nova e mostrar uma oferta na arquitetura nova, você pode falar, Edu Qual que foi a motivação para a PQ não estar na arquitetura nova mesmo na Release 2? Qual que foi o racional aí?

Aqui, putz, poderia estar, acho que é só uma falha do desenho, tá? Poderia estar. Não tem um impeditivo da gente seguir para uma Release 2 dessa forma e criar uma 3 em que a gente migra PQ. Pensando no menor recorte possível de valor para a Release 2, eu tiraria PQ, mas o esforço é pequeno aqui, é uma chamada para o...

Vai, uma forma resumida ali pro, pro Crivo, pra executar uma política, tem uns dados pra coletar tudo mais, mas poderia estar, tá? Eu só, só ficou desse jeito por, por não ter pensado nela, tá? Hoje existe alguma coisa que acontece entre a PQ e análise de crédito ou saindo de um já vai para o outro? Tem processos que é justamente o que entra aqui.

E aqueles modelos de propensão todos que a gente tem, entre quais caixinhas eles rodam? Eles rodam entre PQ e análise de crédito e é justamente a gente, aqui eu estou simplificando a análise de crédito, mas a gente vai tirar da PQ. e vai levar para a estrutura nova, e aí todos esses processos vão rodar a estrutura nova já Inclusive, calcular a origem de provability, que é a originação, rodar a base em alphis todos esses processos que são necessários para a gente avançar com o Nidia, eles vão ser executados à nova E vai ter necessidade de reescrita, coisa que a gente...

você manter os mesmos serviços e só apontar pra outro lugar? A gente não vai aproveitar nada do que for legado, só que, por exemplo, serviços que nem o que é de dez é o mesmo. Não foi nada implementado pela gente aqui dentro. Agora o que é da BU a gente não reaproveita.

Pode falar, Renato. É, só trazendo um contexto, a gente tá mexendo numa parte do... A ideia é a gente mexer numa parte do fluxo que a gente não vai aproveitar depois, né? Então a gente tá falando de não mexer na PQ agora, mas na release 2 mexer na PQ. O que que quer dizer? Não mexer na release... Não mexer na PQ agora, na release 1?

A gente tá mexendo no Home Core e colocando regras que quando a gente mexer na PQ vai ser descartado toda essa alteração que a gente tá fazendo. Aí minha provocação, pra mim mesmo também, mas trazendo pra vocês é, não vale a gente já antecipar isso. Eu sei que é difícil a gente voltar, né, em decisões que a gente tem, mas...

mexer na PQ depois, eu não sei o quão depois seria, mas a gente não aproveitaria o que a gente tá fazendo agora, pelo menos nesse corte da nova arquitetura, né? Mas aqui Renato já tem dois pontos, tá? Migrar a PQ agora significa que a gente vai suprimir muita coisa lá do do Home Core.

E isso vai dificultar a gente a devolver o cliente pra esteira nova E o retrabalho, que a galera já tá implementando Já tá sendo feita essa parte Acho que avançou até legal aí no dia de ontem, tá? Então, essa parte do flagship, de bifurcar as coisas aqui, o pessoal já tá implementando lá no...

no home-core, então eu, se a gente ficar indo e voltando, eu acho que a gente não avança eu tentaria bater um martelo nesse, vamos com esse, se a gente ficar voltando, acho que a gente vai... Se perder, retrabalho aqui.

Tchau.

Então, só adiantando mais aqui, né? A ideia da primeira release O que a gente tá fazendo? A gente foi pro Homecore, porque essa parte aqui tá no Homecore a gente tá... vem no público elegível e bifurcando ele com controle de tráfego. Então, se a gente quiser depois liberar x% e y%, a gente tem essa possibilidade.

Esse controle de quanto vai pra esteira nova e quanto não vai E é o ponto que o Filipelli falou É algo que a gente está implementando agora, o Homecore não vai existir no futuro Então é um trabalho agora que a gente descarta depois, tá? É, mas pelo que eu entendi tá fácil, né? Já estamos quase terminando em 1 ou 2 dias, então... É, eu acho que até amanhã a galera deve terminar essa parte aqui, tá?

é pelo que eu peguei desestimativa com eles ontem então tamo já avançado e aí passando esse ponto a gente passa a bola para arquitetura nova e aí a gente tem né a criação da gente tá dos componentes de plataforma e da estruturação dos steps necessários para a gente executar crédito. Então aí entra todo aquele pacote que eu estava citando ali, de rodar...

origem de probability, rodar bloco sem alfis, rodar a própria política de análise de crédito, rodar um step para gerar proposta que eu propuso ao Plain. e ter um Proposal Choice, e aí na sequência a gente tem aí a volta para a esteira antiga. Então...

desenho. Deixa eu tirar aqui rapidinho.

Bom, o que seria isso? O Léo me passou aqui.

Você falou que o pessoal já tá trabalhando nisso hoje é é um time de quantas pessoas 3 contando com o Renato. Então é o Léo, o Leolardo Willers e o Marson, esse time junto com o Renato. Esse Léo ele... Ele já trabalhou em home antes? Ele era de home Bom, pelo menos uma pessoa, né? Exato

A gente tem foco de mais pessoas depois no time também, né? É isso, né? Sim, e a gente também tinha uma outra pessoa que tava... eventualmente disponível lá em alto depois de resolver algumas questões de regulatório, acho que até já estavam prontas, que a gente pode...

avaliar se vem pra cá ou se a gente...

Então, assim, temos de onde tirar mais gente à medida que a gente for avançando. Eu imagino que esse é o caminho, tá? A gente vai tirando o foco de AutoEco, a gente vai passando para Home à medida que Home vai ganhando proporção. Boa. E aqui, por hora é seu time, mas eles já estão trabalhando, tá? Como que a gente tá estruturando essa parte inicial?

A gente não tá focando ainda, o time tá focando mais na divisão de tráfego e a gente ir pra esteira nova Depois a gente teria a possibilidade, se a gente quiser e ver que faz sentido de implementar o fallback no começo, porque como ainda tá bem no começo do jogo do Funil, se a gente quiser, por alguma razão, devolver para o início, é uma possibilidade, tá?

É... que aí seria... tá tudo viável pra dar o start aqui no começo do Kamunda A gente tá parando imediatamente antes de dar o start no Kamunda Então o lead que vai pra arquitetura nova ele não inicia a camunda, mas ele tá com o restante todo pronto Então o fallback seria dar o start aqui e ele seguir naturalmente

Nessa estratégia que a gente quer de pós-escolha de proposta devolver o cliente para a arquitetura nova, o Léo fez um teste de como seria a gente criar numa instância do Camundã... num ponto diferente, né, ter um início num ponto diferente. E aí o Camundo tem uma estrutura que se chama Correlated Message, que é esse envelopinho aqui em cima, só que não existe hoje em produção.

que permite que a gente inicie uma instância a partir dele de qualquer ponto Então, a ideia seria a gente... Quando o cliente finalizar o processo de escolha de proposta, iniciar a instância que o Homecore ouviu, o evento ali, provavelmente vai ser o evento, a gente não...

Não discutiu tanto essa parte aqui ainda, mas durante o Home Core houve o evento da LAP de Proposal Choice Completed E ele dá esse start aqui, então a gente não poluiria nem o... o domínio da aplicação nova com coisas do journey, pra mundo, esse tipo de coisa. Mas a gente tem que discutir um pouco mais a implementação aqui, a gente só fez o teste pra validar a viabilidade.

E aí basicamente ele sairia um bolinha daqui, iniciaria a instância aqui, e ela viria para crédito com a marcação de que o cliente já escolheu a proposta Então ali já cairia no ponto exato que ele teria se ele tivesse seguido pela esteira antiga

Então essa seria a primeira release, a gente inicia no Home Core antes de ir para o Kamunda A gente bifurca o tráfego para todos os públicos, exceto aqueles que eu comentei, para a estrutura nova. Roda tudo o que tem que rodar, que é o que roda nessa etapa aqui, o que faz sentido rodar.

faz análise de crédito, dá uma experiência para o cliente onde ele consegue escolher a proposta, algo mais ou menos equivalente ao que existe hoje de experiência em home. Feito isso, ele aceitando seguir, a gente devolve ele para o fluxo antigo. no ponto onde ele deveria estar.

Essa seria R1, deixa eu voltar aqui para mostrar, seria uma R2, digamos assim, né? Na R2, a gente não faz isso de forma incremental, esse sync não vai acontecer mais etapa a etapa. Então a gente tem uma entrega que ela é mais Big Ben, então as demais etapas passam a ser construídas na nova esteira sem sincronismo com a antiga.

E aí, provavelmente a gente não vai poder passar muito tráfego dessa Release 2 aqui Até a gente ter ela completa Aí aqui a gente vai naquelas técnicas que a gente estava discutindo de... fazer um backtest, de rodar no modo sombra, alguma coisa pra gente ir validando a estrutura com dados mais reais, pra não ser um Big Bang totalmente a cegas quando a gente liga em produção.

Mas a entrega com cliente real, podendo seguir ponta a ponta, ela só vai acontecer quando a gente conseguir chegar no final da esteira.

É... e aqui vem um ponto também que é... muda um pouquinho, que é com relação ao minutador. O minutador, o Tiago já tá fazendo... o Tiago não tá diretamente, o Tiago é o staff de home. Ele não está diretamente com parte do time aqui, mas ele está participando bem próximo E ele já está com a frente de levar o minutador para a web O minutador hoje é um Electron JS

que roda em desktop. Ele já está com o trabalho de levar isso pra web rodando dentro do back-office. Acho que depois desse trabalho dele a gente tem uma evolução do nosso lado que é... Adaptar para o minutador não depender de dados do Home Core, depender de dados de LAP, Personal Asset das entidades de plataforma.

que aí seria possível usar o minutador para atender a esteira nova sem a gente precisar reconstruir toda essa complexidade em uma primeira entrega. que já vai ser bem grande. Pode falar, Moça. Essa funcionalidade toda que a gente vai implementar, ela é muito mais portal de operações e...

e funcionalidade do tipo aprovar esse documento, aprovar um laudo, analisar do que necessariamente orquestração de fluxo ou o que está envolvido ali nessa... Por que me pergunta? Pra entender um pouquinho como é que a gente vai... Eu sugeri a gente fazer Shadow, aproveitar dados de produção de alguma maneira

Mas eu mesmo ainda não visualizei muito como a gente pode fazer isso nessa implementação do BigBang aqui. Boa. As minúcias, o detalhe aqui, a gente tem que pensar como testar, como implementar esse teste. Mas de experiência do cliente, se a gente for refletir o que existe hoje em home, ela é bem pequena, tá? Pós a escolha da proposta, o cliente pode enviar alguns documentos...

São basicamente três documentos, dependendo do perfil dele E se ele tiver um cônjuge, ele pode imputar o dado do cônjuge Se esse cônjuge for por renda, acho que nem todos os casos que a gente pega o dado do cônjuge em produção E aí tem a Ruby. Feito isso, acabou. Não existe mais experiência hoje. Qualquer coisa que a gente colocasse a mais seria um extra.

em relação ao que existe hoje de experiência para o cliente, autosserviço. Então, majoritariamente, essa linha de baixo aqui, ela acaba sendo atividades de back-office e orquestração de fluxo. E tem atividades com aluno em paralelo, atividades que você tem um controle de precedência.

Garantir que a gente feche todo o pacotinho pra liberar o cliente pra uma assinatura Ou pra uma oferta final que, ele aceitando, ele vá pra uma assinatura

No caso de AutoEquity a impressão que eu tive é que junto com a arquitetura nova a gente quis mudar também a forma como o produto funciona, né? Então a ideia era meio que fazer as duas coisas, evoluir a arquitetura e ao mesmo tempo investir em auto-serviço e tal.

E a gente, pelo que eu percebi, né, que a gente teve problemas, né, então o autosserviços a gente não funcionaram tão bem, aí depois a gente teve que investir muito lá no portal de operações. No caso de home, a estratégia vai ser muito mais existe do ponto de vista de produto em vista de arquitetura ou já aproveitar e fazer mudanças no processo também.

Aqui tem discussões que a gente vai ter que ter, tá? Tem pontos que são muito grosseiros e a gente vai ter que mudar Porque não faz sentido levar um exatamente mais liso de como tá hoje, porque tá estranho. Um exemplo que tem, até por uma questão de esforço, faz sentido. Eu tenho uma tarefa hoje que é...

receber laudo na etapa de vistoria, eu recebo laudo do fornecedor e logo depois dela tem uma outra tarefa que é analisar laudo que é a mesma pessoa que faz Provavelmente imediatamente depois de receber, então não faz sentido levar exatamente esse modelo com decisões assistidas Só mudar de sistema, você vai tirar do tarefo fitas e levar para um...

prodeções assistidas, então algumas coisas a gente vai mudar. Tem um outro lado que a gente talvez tenha liberdade, a BU no começo do ano paralisou antecipando a etapa de jurídico. junto com etapas de risco imobiliário, e há uma opinião divergente aqui se isso foi positivo ou não.

E aqui é uma discussão, tá mais pra frente aqui no nosso roadmap, mas tá uma discussão de fluxo, se a gente vai querer manter desse jeito Ou se a gente vai deixar sequencial como era anteriormente Então acho que vão ter algumas discussões desse tipo Agora, minha leitura, a gente não deve ir 100% auto-serviço, que nem foi o foco inicial, em home, em auto.

Porque em home não existe esse autosserviço, ele é bem mais complexo E a gente aprendeu com o auto de que é mais fácil, talvez, nascer mais próximo com... um back-office resolvendo problemas, depois evoluir para outro serviço do que o contrário.

É, eu acho que a estratégia que a gente está seguindo aqui é de fato trazer para a nova arquitetura, mas não evoluindo muito, lógico, como o Ronaldo trouxe, processos que fazem sentido, né, que a gente entender que é um ganho fácil. A gente muda, mas deixar, por exemplo, operações assistidas fazer a maior parte do processo na nova arquitetura e depois a gente ir evoluindo esses cenários.

É, não deve ter muita mudança brusca de como o homem opera.

focar aqui, olha, precisamos estar com agentes de I.A. atendendo o cliente, precisamos aqui estar com autosserviço atendendo o cliente. não vai ser pré-requisito, para a gente avançar, ou seja, a gente precisa pegar a estrutura e trabalhar aqui. Se o time de Affect quiser trabalhar em paralelo com alguma coisa, são bem-vindos, podem fazer, mas assim, não deveria ser o limitador para a gente avançar como organização aqui, tá?

E isso está um black hole em alto, ou seja, a gente ficou esperando um monte de coisa de Affect ali, e isso fez com que a gente não avançasse com... tarefa de back-office por causa de uma promessa que a Yafactory resolveu. É, a gente vai ter que lidar com isso, viu Aurélio, porque assim, inclusive eles já estão montando um time de home para a Yafactory lá, eles até vieram pedir headcount pra gente, assim.

Acho que não vai dar para me escapar dessa discussão, mas o nosso foco vai ser sim replicar o que existe, sem mudar demais o produto, que eu concordo com o Edu, isso foi uma das coisas que a gente percebeu lá atrás, que a gente... se comprometeu em mudar coisas demais, né? Tipo, a gente resolveu os refluxos, aí a gente... Pra resolver os refluxos, a gente teve que implementar os componentes de experiência e orquestração.

Aqui a gente vai reaproveitar o máximo do que a gente conseguiu, mas sem tanta reescrita de jornada e de produto, essa é a premissa que a gente vai levar. Mas assim, pra mim, o que a gente falhou em alto foi que o time ficou parado, congelado uma boa parte do tempo, não vamos fazer tal tarefa no back-office porque o time de e-affect ia resolver. Não vamos resolver o ponto da experiência do cliente porque o e-affect ia resolver.

Ou seja, o time de moralização ele ficou sempre numa ilha de fólteres de dependência fazer alguma coisa, sabe? Eu acho que aqui a premissa é, a premissa é vamos fazer o mínimo de jornada de auto-serviço, foco no back-office. Se o time de Affect quiser fazer alguma coisa em paralelo, vai fazer em paralelo. A gente aqui, na parte de mobilização, não deveria esperar...

Cara, nenhuma linha de código de Affect, esse que é o ponto. Não, não, boa. Você tem que estar bem alinhado, porque é isso que traz o alto, tá? Eu acho assim, a conversão só começou a crescer depois que a gente teve foco no back-office, no final de operações.

Mas isso eu, só pra deixar claro, quando eu falo assim que a gente ficou esperando, o time, não sei o que, isso foi uma questão de estratégia da Creditas, que a gente meio que como time acabou... não foi uma escolha do time. A gente sabia que isso ia eventualmente ser um atraso.

Foi a gente que defendeu veementemente que precisava de back-offs, que precisava de ficha O time chegou... chegou o momento que eu cheguei pro Ricardo lá atrás e perguntei Ricardo, eu preciso manter então o time de... CJTools Porque eles já construíram os componentes básicos que a gente precisava

Ele até falou não, pelo contrário, acho que a gente vai precisar de muito mais J2, mas demorou para o grupo inteiro, para a empresa como um todo, falar não, a nossa estratégia, independente da gente ter que jogar fora, porque se lá, eventualmente os agentes vão fazer tudo.

e a gente vai ficar com um monte de código que a gente fez ali sem uso, a gente precisa desse código para ir para a produção. A gente poderia ter chegado a essa conclusão pelo menos um trimestre antes e está muito melhor agora. Então, a gente já parte em home com essa conclusão tomada e essa é uma premissa que a gente tem que reforçar com o Ricardo nessa reunião também. Sim, eu acho que isso tem que ser bem reforçado, tá? Porque, assim, por mais que a gente... como o grupo demorou pra tomar a decisão, uma vez que a gente tomou a decisão, o time também demorou pra agir, tá?

Ou seja, o time também ficou parado ali, sabe, onde a gente dava um direcionamento, aí chegava o Fábio e o Lucas, né, lá e falava alguma coisa, ah, precisamos de autosserviço, de ir aqui, né, e aí, por exemplo, o time começava, não, então precisamos que a gente ia aqui, sabe, ou seja, entrou num conflito entre o que o VP tava falando, que era só uma ideia, ele não mandou fazer, sabe, o Fábio não mandou fazer para tudo e vou fazer autosserviço.

E o que o time tinha recebido de orientação nossa, do que deveria trabalhar, sabe? A mesma coisa vai acontecer aqui, sabe? Se esse é o nosso adicionamento, acho que a gente tem que defender esse nosso adicionamento. Não adianta vir a Rebeca, vamos suportar, e falar, não, eu quero que esse negócio seja o agente de aqui atuando.

A gente tem que defender. Fala com o time de afeto. A gente vai seguir com o back office. Porque senão fica nessa dualidade, assim, quem que tá liderando o projeto? Quem tá liderando o projeto não é o negócio, é a engenharia. Então quem dá a palavra, afinal, das coisas aqui do que deveria ser prioritizado, no caso, é a engenharia. Com input de negócio, claro, mas no final do dia é a engenharia.

E isso gera bastante conflito, tá em autoalina, quando a gente decidiu avançar e a gente não conseguiu avançar. Conflitos de lideranças. Só pra gente deixar bem claro aqui, tá? Perfeito. De onde eu acho que vai vir alguma... Que os agentes vão atuar em paralelo, mas a dificuldade na esteira antiga de saber exatamente em que ponto uma jornada tá de um cliente específico.

Eu acho que isso melhorou bastante, né, Ronaldo, depois pelo que eu ouvi falar, mas ainda é uma coisa que as informações ainda estão distribuídas, seja no Camundas, seja no Core, seja não sei o quê. É um pouco parecido com o que tinha de AutoEquity também, e a pressão vai vir assim, ah, legal, a gente tá centralizando, a gente tá com uma...

API mais decente com as informações mais completinhas no mesmo lugar obviamente faria muito mais sentido plugar na arquitetura nova mas é eu concordo com você a gente tem que deixar claro que isso não vai ser a viabilizar a Ea Factory na arquitetura nova não vai ser prioridade desse grupo pelo menos não nos primeiros, sei lá, três meses ou seis meses

Boa. O que eu acho também que é válido, acho que aqui são leituras, tá? Minha opinião, pelo menos. Eu não colocaria a Eiffel um cascata com a gente. Porque eu acho que um outro ponto é eles chegarem, a gente estava nessa promessa da IAVA resolver em alto e a IAVECNA chegou tarde.

A minha leitura começou a olhar para a nova esteira já mais tarde Quando já estava já, muita coisa avançada no fim do dia virou um processo cascata eu acho que a gente pode focar no foco do nosso time é garantir que a esteira como ela é hoje o mais funcione mas

Nada impede da IA Infectors começar antes e já ir desenvolvendo, mas aí cada um com a sua frente. O nosso foco vai ser garantir que a esteira funcione, que o back-office atenda todos os cenários, até porque a gente sabe que a IA não vai resolver tudo.

Mas acho que seria ruim postergar o início da E.A. Acho que a E.A. tem quanto antes ela começa, ela é melhor Qualquer um, todo mundo é um aliado, eu acho que é assim, cada time com seu foco, sabe? Exato

Boa e uma dúvida rápida você acha que vai ter vocês acham que vai ter muito esforço para. Primeiro hoje ainda tem muita muito processo de Business Process que funciona na esteira de home. E se sim, vocês acham que vai ser um esforço grande de converter isso para a arquitetura?

um pouco, tá? Tem bastante coisa.

O principal ponto aqui, geralmente essas automações de business process, elas cobriam ineficiências da esteira, imagina exemplo prático aqui, tá? A pendesteira de home é todo controlado no PipeFy, então a pessoa marcava no PipeFy que o cliente assinou o contrato Só que a gente precisava dessa informação sendo refletida no MDO

Aí tinha um script lá no Make que via o PipeFile que marcou que o cliente aplicante foi assinado Ele atualizava o HomeCore com essa informação E isso foi necessário porque a gente tinha a informação sendo necessária em dois lugares A orquestração do fluxo estava sendo feita nessa etapa no PipeFy e era natural eles preencherem lá

Só que para a integração com servicing, para outros controles, a gente precisava desse dado no Home Core mais sistemicamente Então o BP foi lá e criou uma automação para a operação ter que fazer isso duas vezes Então tem muito desse tipo de coisa que surge por...

ineficiências do sistema, eu acredito que naturalmente a gente deve matar uma parte importante delas, uma outra parte que é complexa, mas que a gente vai ter que resolver uma parte da arquitetura é carterização, carterização é super complexo, a gente tem vários times em home.

E hoje toda essa distribuição de leads é feita por automações de BP Só que aí a gente vai agora na solução, que é a mesma solução de caracterização que a gente está usando para a auto usando a Zorro, usando a estrutura que a gente já tem plataformizada Então, é que essa a gente elimina já tendo alguma base Só que pode ter algumas outras coisas que a gente vai ter que garimpar ali

faz alguma magia, alguma coisa que a gente talvez tenha dificuldade O lado importante é que, aparentemente, já temos bem mapeado todos esses processos Se tem algum escondido aí, é... Vai ser um desafio, mas em teoria do que tá na conta de BP, ele tá bem catalogado, o que existe hoje É bastante coisa, mas tá catalogado, isso simplifica

Boa!

Boa, aí acho que aqui, ponto importante tá, o foco dessa primeira entrega que a gente vai ter aqui na nova arquitetura é reduzir o tempo entre o lead ser criado e a gente entregar uma oferta para o cliente. Hoje isso aqui leva vários minutos em home. E a ideia é que a gente, por eficiência, leia coisas do legado que rodam, um pouco paralelizam alguns processos, a ideia é que a gente consiga reduzir isso aqui por um tempo.

que o cliente seja capaz de esperar em tela, acho que essa seria a entrega de valor que a gente conseguiria antecipar para a BU, para justificar esse esforço adicional da gente ter uma... Um overhead aqui de integração da esteira nova com a esteira antiga Além do que seria o fallback que a gente fez para auto equity ali Nesse caso a gente está devolvendo para cá com sincronismo

E por que só essa etapa e não as demais, só para reforçar para todo mundo também. Nessa etapa aqui, a gente utiliza só dados que foram de leadforming. Que é o mesmo dado que chegou aqui para a PQ, não tem nenhum preenchimento pós-deforme de dados Então o nível de sincronismo de dados que eu tenho é pequeno, é basicamente eu falar que o cliente, eu aprovei ele em crédito

E essa foi a condição e foi aprovada pra ele, então não tem muito... Isso fica na linha do tempo, não tem muito... mais dado aqui em relação a isso.

Daqui pra frente, aqui a gente já começa a ter captura de documento, preenchimento de dados, e aí começa a ficar muito mais complexo sincronizar a informação da esteira nova que tá lá em cima. Person, Asset, Application, Documents, com Home Core, com os outros sistemas que são do legado Então, a escolha de vir até aqui foi justamente por isso Aqui eu tenho menos informação que eu preciso devolver pra cá

para o lead poder seguir. Botou mais um avanço, maior número de informações e aí a gente entra em uma seara complicada que muito provavelmente a gente não sairia do outro lado. Por isso que esse foi o trade-off de ir só até essa etapa e não seguir. E aí é um ponto, tá? Pros e contras, tá?

Ótima visão aí sobre a esteira de AutoEquity, dá pra afirmar que a esteira de home ela é muito mais complexa ou não necessariamente? É bem mais, bem mais. mas tem muito mais etapas, áreas envolvidas, muito mais atividades para você chegar no contrato. Muita análise manual.

Não vai ter como automatizar essas coisas, né? É, eu tenho um conjunto muito grande de documentos que precisam ser levantados Alguns documentos que o cliente fornece são poucos A grande maioria a gente pega de birô ou manualmente até tem Tem áreas que a pessoa vai lá no site da prefeitura e pega um documento, pega uma certidão Então, é bem mais complexo E eu tenho receio grande que, assim, em alto, a gente começou a testar a esteira nova Ah!

não deu certo, vamos descartar esse lead em roaming o volume de leads é menor porque o ticket é maior perder um lead é um impacto grande em roaming Entram 2.000, 2.500 leads dia, então perder 1 lead é dolorido, tudo bem? E a conversão naturalmente é baixa, ela é menos de 1%. Acho que hoje ela já foi mais de 1%, um pouquinho mais de 1%.

Hoje ela tem 60, 70% ou alguma coisa assim

A OLI trouxe a informação atualizada de uma reunião anterior ali, eu não lembro de cabeça. E aqui é o ponto de dor, tá? Nesse início aqui, como eu comentei, é relativamente tranquilo eu voltar o cliente para o início e ele seguir. Quanto mais a gente avança, mais doloroso fica esse processo Descartar o Malu Application e iniciar o processo aqui no começo Abel, quais? Às vezes tem casos que...

Deu algum problema, o pessoal vai lá no MDO, cadastra ali de novo e vai desde o início Mas é bem esporádico e é trabalhoso Você tem que refazer algumas atividades, ainda que de forma só sistêmica, para a coisa seguir Eles completam mais por formalidade algumas atividades para a gente poder seguir Mas é mais doloroso do que em auto

Provavelmente se a gente der um fallback em formalização de home, que é a última etapa antes da emissão do contrato, e devolver o cliente para o começo, eu acho pouquíssimo provável que esse cliente feche. em autoact a gente tem um volume de quintos fechando ainda no fallback

Ela descartou porque a gente deu o e-mail divergente e a gente ainda não consegue digitar o e-mail Ele cai pra esteira antiga e ele consegue fechar ainda assim

Outra dúvida, mais uma perspectiva, você que atuou mais nas duas BUs, você acha que a BU de Romy, ela é mais conservadora do que a de Alto, isso pode ajudar nessa estratégia de... não vamos mudar muita coisa, tantas ideias novas ou não. Home também tem muitas ideias e talvez até o que reforçou o BP ter avançado muito ao longo do tempo.

Eu acho que tem bastante ideias também, e eu acho que a gente pode sentir uma dor, principalmente no fim da esteira. Porque isso gera hémero recorrente. Como o volume de home ele se concentra muito mais no início, o início da esteira sempre foi quem teve atenção e foi quem avançou sistemicamente. O fim da esteira é controlado no Pipe Fire, planilha, do jeito que dá.

E sempre que surgia um frio de esperança de que o asfalto fosse chegar de alguma forma ali, a galera começava a pedir mundos e fundos. pela oportunidade única de ter sistema, de ser priorizado, de ter atividades sendo feitas para eles Então acho que esse fim de esteira aqui, a gente vai ter que ter um trabalho grande de alinhamento de expectativa

Não vai dar pra exatamente exis, porque muita coisa aqui é pipe-fi sheets, então aqui a gente vai ter mudanças maiores quando a gente chegar É, aqui é etapa de formalização e... liberação e tudo mais, mas também não vai dar para a gente também querer resolver todos os problemas do mundo com uma entrega inicial.

É um pouco de discussão que a gente teve também com o crédito em alto. Eles criam mil e uma ideias, mil e uma coisas que até fazem sentido, só que eles não têm hoje. E aí a gente teve que ir alinhando a expectativa do, ó, isso aí por hora não vai dar pra priorizar Eles choraram um pouco, se você pega em algumas reuniões ali de...

de creches, que você não participa desse fórum, eles dão umas alfinetadinhas do tipo ah, a gente vai demorar um pouco mais porque não tem tal coisa, mas aí se você questiona se eles demoram hoje porque hoje não tem aquela feature... Eles vão falar que, ah, hoje demora também porque não tem essa fit, então... Eles sempre tentam dar uma empurradinha em dores que eles têm, que são válidas

mas que talvez a gente não vá resolver todos os problemas do mundo numa tacada só

Então, vai acontecer também, a gente vai ter que ter um trabalho importante aqui, camada de liderança, principalmente produto, design, para alinhar a expectativa. Lindar um pouco para controlar o que é realmente necessário do que é desejável.

Boa, Turma. Eu acho que o gestor não está embora. Eu remarquei o papo que eu tinha aqui na sequência, acho que esse aqui estava mais importante. Eu ainda tenho mais 15 minutos aqui. Então, fechou. Uma dúvida, qual que seria a expectativa até o fim do quarteiro aí? Que seria os dois próximos meses? Cês têm alguma ideia já?

Bom, é... vamos fazer e vamos ver... É importante termos um alvo, tá? Eu ainda não tenho delimitado na minha cabeça até onde a gente consegue ir. O time tá novo ainda, tentamos entender, tipo, o quanto é a performance deles, o quanto que é a vazão Mas é importante a gente ter uma estimativa inicial, no mínimo A gente já avançou, já olhou e tal, a gente não consegue ter esse primeiro chute

Posso me comprometer a sair com esse exercício com o time antes do papo de terça e mando pra vocês depois ali Mesmo que por hora... Essa daqui é o primeiro ballpark A gente teve muito pouco tempo, a gente tem muita coisa pra olhar, pra estimar E a gente só vai ter uma noção de velocidade a hora que a gente botar a mão na massa

para valer, porém, dados esses parâmetros, isso daqui é o que a gente está enxergando como o primeiro estimativo, coloca dessa maneira.

Um que eu colocaria como uma garantia beta pessoal é essa primeira release a gente conseguir fazer, tá? Mas ela é uma parte pequena da esteira, então eu gostaria da gente tentar avançar mais. Agora o quanto eu preciso rebruçar com o time ali, entender melhor. Tchau

Bom, acho que a gente já tem uma... e essa é aquela parte que já entrega algum valor para a BU, né? Exato. Então, acho que... e se essa é uma parte pequena e a gente sabe que isso é uma coisa que a gente vai entregar dentro do quê? já é uma boa mensagem inicial para a gente passar, e aí a gente vai ver se a gente ainda está estimando até onde, se é que a gente consegue ir muito além dentro da jornada.

do jornal. Isso já é uma boa mensagem que seria suficiente para essa primeira conversa da terça-feira, mas se a gente tiver algo melhor, mais preciso do que isso, mais completo... Boa! Sei lá, um PNG de cada uma dessas jornadas ali... Tem Discovery ainda rolando dessas partes aqui, né? Aí a gente não tá totalmente definido do que...

Mas a análise de crédito, você acha que a gente consegue fechar em Q4?

Não, eu tô tentando mirar aqui a 4, eu acho que a gente colocou, fazendo baseline de alto, a gente fez o perfil ouro inteiro, que inclui a análise de crédito. dois meses. Então, eu vou apertar a galera ali pra ver se a gente consegue. Eu sentei no canal de cá, estou no meu mais complexo, mas eu gostaria de sair com esse output.

O mais dependente é motores nesse caso, tem bastante conflito com risco motores, acho que não é só no time de fato. Quem que vai ficar dedicado de motores pra frente de home, a gente já sabeu. Já, é o... Não lembro o nome dele. O Ritinho? Cabeludo. Três pessoas.

Tem o Fernando, tem o Henrique e o Sílvio. Sílvio, o Sílvio. Porque tinha um quarto que saiu, acho que há duas semanas. É, o Sílvio tá dedicado pra gente. E aí, aproveitando esse gancho, a ideia é aproveitar e fazer melhorias nas políticas no Crivo, ou não muitas, porque...

Isso aumenta bastante a complexidade, né? Aqui a ideia não seria mudar tanta coisa, tá? Seria mais ou menos como ela é hoje, a diferença é a forma como os áudios chegam lá a gente iria naquela linha de trabalhar com os Drivers E aí eu acho que vai surgir vários ajustes porque tem muito desses Drivers novos de Luapplication, de PersonKey

Talvez eles não consideraram os cenários que existem em home, como os casos de múltiplos participantes, por exemplo.

Exato, então aqui o lado bom é que a gente tem, pra boa parte do público, um participante só Porque os próximos participantes, no geral, são adicionados depois E aí a gente pode delimitar no escopo, pode ser que, sei lá, se é uma proposta com participante só, talvez a gente já consiga passar por aqui.

Com múltiplos participantes, talvez a gente tenha que dar fallback e a gente pode avaliar um corte de entrega de valor.

Mas eu gostaria de tentar alcançar isso aqui, tá? Minha meta pessoal, se...

baseado no baseline de alto, que a gente conseguiu.

Pode ser que eu esteja dando um tiro no pé aqui, mas em alta a gente conseguiu fazer bem mais.

Se a gente não consegue entregar isso aí em Q4, significa que as outras 3, 4 etapas que estão faltando ali, a gente vai levar o quê? Um ano e meio? Tudo bem que aqui tem uma complexidade inicial de se estruturar a asset, garantir, sei lá, mesmo assim... Home, cara, quando começou uma aula foi um monte de coisa, não tava nem estruturado, não tinha nem orquestrador funcionando Então a gente provisionou tudo e saiu

Foi um pouco loucura, um pouco desespero, mas saiu muita coisa em pouco tempo, uma estreia funcional completa. A gente tá falando aqui de... vamos lá, 4 steps e alguns, vai, por exemplo, o bassen a gente já tem implementado, não tem porque o bassen de home ser diferente do de auto.

Aproveitando o que o Aurélio falou, orquestrador, a minha visão é que hoje a gente está usando uma ferramenta que eu tenho, porque ela é muito poderosa. E que talvez o que a gente desenvolveu até agora me parece que é tipo uma pequena parcela da capacidade do que a gente poderia ter no orquestrador Vocês acham que vai ser necessário evoluir o orquestrador para esteira de home dado que é uma esteira maior?

Não sei se pode mudar muito, mas eu sei que hoje tem algumas limitações que a gente contorna de algumas formas, mas não sei se isso faz parte do plano de... identificar, identificar que precisa melhorar também o orquestrador novo Não sei se o Aurélio quer trazer a visão dele ali Acho que de Douro que eu vejo mais, que talvez seja importante a gente ter um olhar aqui

tem relação com as versões do fluxo, então hoje a gente tem uma solução ali de, quando a gente atualiza uma versão do fluxo em alto que para a home, pelo cliente ficar muito mais tempo na jornada, a gente tem que passar a se preocupar com retrocompatibilidade ou com migração de versão de um fluxo.

para o outro, é um problema que a gente vai ter que ver como resolve que ele é mais latente em home do que em auto, agora outros aspectos, não sei se fora ele tem uma visão mais ampla. Mas eu acho que o ponto do Edu foi sobre, pô, você tem muita coisa no orquestrador e a gente tá usando só uma parcela do que ele oferece, né? Não sei.

Eu acho que a gente tem que pesar o quanto a gente se casa definitivamente com o Temporal e tipo, a gente desenhar todo o nosso funcionamento ao redor do Temporal, como estava acontecendo com o Camundo. Por outro lado, a gente também fez aquela estratégia no Camundo de tentar isolar ele e ficou até mais complicado lá com o... Como é que chama mesmo? O Journey.

Enfim, eu acho que tem uma coisa que a gente tem que equilibrar ali Eu seguiria minimalista, a menos que a gente ache alguma feature que, nossa Vai muito facilitar o nosso caminho aqui nesse momento Mas eu tentaria não enraizar demais o orquestrador na nossa implementação, pelo menos por enquanto É, eu ia lançar linha também, tá?

Basicamente, eu estou substituindo o SQS que a gente tem pelo Temporal Oil, né? Então, algumas coisas a gente tem que ponderar para saber o nível de acoplamento que a gente vai querer ter, tá? Mas, tem coisas mais avançadas no Temporal Oil que a gente não está usando e que poderia estar sendo usada, tá?

Por exemplo, que talvez faça sentido aqui em Homing, a gente tem que explorar ali com o Marcelinho, que é alta, a gente fez um único Workflow. para a aula inteira, sabe? Só que o Temporal.io suporta vários pequenos workflows, igual o Camuto. Então, se eu tenho um workflow de documento em laudo, ele poderia ser um workflow separado. Se eu tenho um documento de pré-laudo jurídico, poderia ser outro workflow, e eles se conversam entre si.

Então assim, isso dá para explorar outras formas de como organizar o uso do workflow interno para resolver o problema que você citou aí, Ronaldo, de ter que atualizar alterações, sabe? Eu vou reduzir o impacto, tá? E para esse ponto aí do reduzir o impacto, eu tive contato com um português aqui na Espanha, tá?

Ele implementou o Temporal I.O.U. dentro do Miro. de flow, de fluxo e tudo mais, ele tem uma séria de uma boa experiência, eu acho que dá pra marcar um call aí pra gente. Bacana. Trazer um pouco da experiência dele aí com essas alterações de workflow e como é que ele lidou. Ele falou que essa é a pior parte do Temporal IO, lidar com isso, mas tem algumas estratégias pra reduzir o impacto, segundo ele.

Então dá pra gente também criar um canal de conversa aí. para passar uma experiência, né? Boa, e talvez o caminho do Subworkflows foi pelo menos o Kamunda essa foi a solução que a gente teve pra mitigar esse perfeito porque quando você... Tem subfluxos, você altera um subfluxo, o fluxo principal ele sempre vai para o latest. Então, você não precisa ficar se preocupando em...

Ficar atualizando sempre, só precisa fazer migrações mais robustas Se você tem uma quebra muito grande Ou se você mudou o fluxo principal, que é quem orquestra os demais Mas acho que é bacana, o Marcelinho tem um canal próximo com o pessoal da Temporal Eles estão até marcando um papo pros próximos dias ali

Mas acho que uma experiência também de quem já tá aplicando e já sofreu um pouco, que não é o vendor, né, pode ser bacana também É, e são projetos grandes, são complexos, né, Miro é um projeto complexo inteiro ali, e o Slack, cara, são dois projetos simples O nosso é pequenininho, perde esse

Hoje a gente separou os times um pouco mais na visão compartilhada das responsabilidades, então o pessoal de orchestration tá vendo alto várias coisas, né? Vocês não entendem que a gente deve voltar na estrutura de focar ali no Temporal, pelo menos uma pessoa dedicada nessas evoluções? Porque a gente acaba indo muito no como é hoje e acaba não investindo muito no como uma solução ideal.

Eu sinto essa falta, tipo, de a gente ter tempo pra olhar como é uma solução ideal do Temporal versus o que já tem implementado hoje ou como a gente iria implementar.

O que eu quero dizer? Hoje tem um time só fazendo várias coisas ali de orchestration, né? Tudo bem que ali tem responsabilidade do orchestrator e do temporal, mas eu entendo que a gente não tá dando um foco como deveria na evolução médio-longo prazo. O foco agora tá no alto equity, talvez nessas evoluções do orquestrador É que eu digo assim, vai surgir alguma coisa, vai priorizar quem grita mais E sempre vai ser menos a nossa dor de evolução técnica de orquestrador de fato

É, aqui talvez seja um desafio de estrutura, pra esse ano acho que o foco vai ter auto-écote, mas talvez seja um desafio de estrutura, de como a gente se organiza. para o ano que vem, não sei, a leitura do Maçã aí. Eu imagino que, assim, a gente tem alguns times... Eu acho que a gente vai ter bem mais dinamismo, então a gente vai formar times alinhados a...

desafios específicos de negócios, no ano que vem, imagino, tá, a gente não tem isso, essa é a minha leitura. E a gente vai ter alguns times que, alguns domínios que vão precisar de um time fixo, né? Eu acho que o orquestrador e o elápico... É um core duro ali que a gente vai precisar ter sempre alguém olhando e evoluindo, e priorizando a evolução, eu acho que é.

Esse time que a gente tem hoje de orchestration, pra mim, é um dos times que continua do jeito que é em 2027, mas ele vai efetivamente ser um time de plataforma mesmo, né?

Talvez tenha até mais contextos do que só o Orquestra do Eléptico, tem um time core ali Abraçam mais coisas, né? Mas eu não sei ainda, isso é uma discussão que a gente, na verdade, daqui a pouco a gente começa... a trocar figurinhas sobre isso, então a gente não tem uma definição ainda. É, me parece que ele poderia ficar responsável pelos componentes core, né? Que são os componentes básicos, que é Person, Asset, Law Application, Document, inclusive, e Workspace, né?

que são os componentes fundamentais que a gente tem hoje e eles não recebem tanta demanda para dizer que precisamos de um time dedicado para eles pra cada um deles, né? o que mais recebe demanda hoje é o application do Orquestra 3 pela demanda de imigração mas os outros componentes não têm criado tantos features no...

Como a gente imagina, né? Talvez um time dedicado ali, olhando pra evolução desse core, seja o suficiente. E nem tão grande assim, né? Nem precisa ser tanta gente.

Bom, mas é isso gente, agora eu vou ter que ir mesmo.

Valeu, fechamos. Vamos tentar então pegar esse Release 2.1 ali que inclui a, ou 1.1 não lembro, que inclui a PQ e colocar ali e depois montar o racional dessa, dois slideszinhos só pra guiar a discussão. Provavelmente, talvez, teria que ter um próximo release, na verdade, que também, na minha opinião, deveria abraçar essa parte aqui também, né? Ah, também! Porque...

A gente optou por um recorte inicial, não mexer aqui, mas isso aqui tá no arame também, né? Então em algum momento a gente deveria ter um olhar, né? Ah, beleza, mas a gente coloca isso como o futuro, né? Tipo, o que a gente tá fazendo, que a gente já tem mais clareza, e o que a gente tem uma vaga noção...

A gente coloca ali com asterisco.

Beleza, então. Valeu, Ronaldo. Valeu, gente. Valeu, gente. Falou, gente.
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>
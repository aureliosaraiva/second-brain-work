Here is the result of "fetch" for the Page with URL https://app.notion.com/p/408ed3be185b81298adaca40939c6a86 as of 2026-10-29T13:46:25.621Z:
<page url="https://app.notion.com/p/408ed3be185b81298adaca40939c6a86" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Julia / Aurelio <b><date start=\"2026-10-29\" start-time=\"14:00\" time-zone=\"Europe/Madrid\" /></b>","date:Date:end":"2026-10-29T13:30:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-10-29T13:00:00.000Z","url":"https://app.notion.com/p/408ed3be185b81298adaca40939c6a86"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/408ed3be185b81298adaca40939c6a86">
Julia / Aurelio <b><date start="2026-10-29" start-time="14:00" time-zone="Europe/Madrid" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Rodar primeira bateria de autorizações na segunda-feira: alterar o specowner de todos os repositórios [^https://app.notion.com/p/408ed3be185b808a806fed97ffacf38f#408ed3be185b80e280f2dfa11390eca9]
- [ ] Na semana do dia 9: alterar o codeowner (code aligner) dos repositórios [^https://app.notion.com/p/408ed3be185b808a806fed97ffacf38f#408ed3be185b8047a09ffb120f216c4c]
- [ ] Ajustar a DR do Gmod com relação à nomenclatura de grupos após entrada da DR-19 [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80789f8ef0861f0fdf5d]
- [ ] Revisitar e validar novamente o fluxo do Gmod após a DR-19 entrar no ar [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b802aa1c9c7c73945ee24]
- [ ] Definir quais repositórios da Fintech receberão o Gmod [^https://app.notion.com/p/408ed3be185b808a806fed97ffacf38f#408ed3be185b80ffa70deb4d63893fe9]
- [ ] Avaliar uso do Catálogo Resource para delegação temporária de acessos (via PR ou bypass direto na master via GitHub App) [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b803b916eee7b3f614699][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b803fa644cb32ebbad2d0]

### Progresso

<b>DR-19 e nova estrutura de squads/tribes</b>

- Com a DR-19, repositórios passarão a pertencer a um <b>squad</b>, não mais a uma tribe/drive [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80789f8ef0861f0fdf5d]
- O <b>Catálogo Info</b> terá um squad vinculado diretamente a cada repositório [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80c1b68ec0bed4295253]
- O <b>specAligner do Catálogo Info</b> deverá bater com o codeowner do repositório, eliminando divergências atuais [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80c7a491deeeba6027ca]
- Inserção de pessoas nos grupos será feita via projeto <b>Catálogo Resource</b> (GitHub); um usuário não pode estar em mais de um squad, exceto SPECs, que podem estar em mais de um squad dentro da mesma tribe [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b805087a6e2a9e841378f][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b804a8427ca77d647233d]
- O squad no codeowner será composto por devs, ELs e SPECs — todos serão "pares" para aprovação [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80e39142fda3b4d6ca65]
- Um grupo de liderança da tribe (SPECs + ELs + Manager) será criado automaticamente [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b804d8ee5d2e9bf73af77]

<b>Backstage como fonte de verdade para alçadas</b>

- Com a nova estrutura, o <b>Backstage</b> passa a ser a fonte para identificar nível hierárquico (SPEC, EL, diretor) sem depender do GitHub Teams [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b806faacdeba4129b70b7][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80dbb0a5d1ae7b5f91f7][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80d1bc86c5954bd06e4f]
- O Request Analyzer conseguirá inferir o nível de alçada consultando o Backstage no momento da avaliação [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b806faacdeba4129b70b7][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80f3af54c05b5e3c337a]

<b>Sincronização e grupos</b>

- A sincronização dos grupos ocorre quando alguém altera algo no repositório do Catálogo Resource — não é automática diária [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80ad9f80e6776834b5ba]
- Mudanças acontecem toda semana, mas não todos os dias [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b8092a012ea9f27977b4a]

<b>Estratégia SCD x Fintech</b>

- Estratégia definida: <b>esvaziar a SCD</b>, mantendo apenas o que é regulatório (Banquinho, transferência de pagamento, gravame, Rede RTM) [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80eba280fffbb4c8b016][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b803299c4cc8846d464f3]
- Na Fintech, o objetivo é aprovação por IA com merge automático, sem interação humana, exceto repositórios críticos (ex: Kong, aplicações E0) [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80aca8f8c273910685cd][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b803a8a2afd5c4406b400][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80e4b3e3d6c61f845393]
- Volume de PRs está crescendo exponencialmente com o uso de IA; manter aprovação humana em tudo criaria gargalo insustentável [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80f69196e0aab7b49038][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80ba9099fd2e786609db]

### Bloqueios

- <b>Período de férias/ausências</b>: o fluxo de delegação temporária ainda não tem solução clara — inserir pessoa no grupo via Catálogo Resource funciona, mas remoção depende de alguém editar o repositório [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80749cd1e74d90782d1f][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80d7a244f26096e3357e]
- <b>Semana de caos esperada</b>: quando o spec aligner for alterado, haverá múltiplos erros porque muitos times não definiram o squad do repositório nem atualizaram responsáveis [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b8047a09ffb120f216c4c][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b807cbb97f8b02df76d08]
- <b>Conflito entre Gmod e aprovação por IA</b>: aplicar Gmod com aprovação humana em todos os repositórios cria gargalo; precisa de alinhamento sobre escopo (apenas repositórios críticos) [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80c28893de4b0418fc9b][^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b80dc94adf389ade248b6]
- <b>SpecAuger x GitHub</b>: se a equipe estiver usando o SpecAuger para bater com o GitHub, pode quebrar já na segunda-feira com a entrada das mudanças [^https://app.notion.com/p/408ed3be185b81298adaca40939c6a86#408ed3be185b808c81e3e04badd5e6cb]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
Não, tranquilo. Eu vi o invite dele ali, só que ele marcou como ia tentar vir.

Não, não, pode me mostrar o processo aí, o que você tem aí, porque eu tenho a visão dele, mas não compreendo.

Se ela for planejada ou não planejada, precisa de aprovação de algum par do time, ou seja, qualquer pessoa do metropolitano, mas aprovação de uma liderança, que a liderança aqui é EL e Manager, não é SPEC. Um beijo e um abraço!

Ah, o Stef entra com um par também da pessoa, né? E aí, como que você lida com isso aí? Tipo, no final é uma aprovação de um par, né?

Não, é grupo separado, né? Mas pro GitHub não faz diferença, né?

Só que aí não dá pra provar duas vezes, não funciona dessa forma.

Até a próxima!

Obrigado.

Uhum.

E aí

Eu acho que a hora que a gente colocar a DR-19 no ar ali, ela vai quebrar uma parte desse fluxo aqui de vocês. Talvez a gente precise ajustar a DR da Gmod com relação a nomenclatura de grupos e considerar alguns outros cenários aqui, porque os componentes, os repositórios, a primeira mudança que vai ter é que eles pertencem a um square, não pertencem a uma drive.

Hoje, os repositórios pertencem à Thrive e eu não consigo distinguir qual é o squad que é o owner daquele time. Claro, os squads, todos eles têm uma hierarquia, você já está numa Thrive, então eu consigo inferir, navegando na estrutura, que aquela estrutura pertence àquela Thrive.

mas diretamente, você colocar no catálogo info, eu tenho um square de vinculado, tá? O outro ponto aqui é, diferente do processo que tem hoje, os kit hamstings, que estão configurados com um code-out do repositório, é meio que adeusará, cada um escreve o que quer.

E isso aí a gente vai começar a bloquear também, ou seja, o specAligner do catálogo info, que é o aluno do disco Edge, ele tem que bater com o codeAligner que está no repositório. Certo? Ou seja, o code-out do repositório é exatamente igual ali do processo, tá? Para não ter essa divergência, assim, ah, o awn é atributo de finops e o code-out é atributo de collection.

sei lá, coisas assim, muito aleatórias, porque o pessoal vai mudando de time as aplicações, muda o pôr de ordem, mas esquece de mudar o responsável pela aplicação, só que o pôr de ordem é uma bagunça, a galera é uma aí que coloca e tira pessoas à vontade de grupo aí sem muita governança.

Isso é uma parte do que vai acontecer.

Outra é que...

Beleza, como que as pessoas vão ser inseridas dentro desses grupos aí, tá? Isso vai ser via um projeto chamado Catálogo Ressource, que lá eu tenho os usuários em si de cada pessoa, e eu vou dizer, olha só, esse usuário está nesse SQED aqui, e o próprio repositório inclusive valida, faz algumas regras ali do tipo, eu não posso ter o mesmo usuário em mais de um SQED.

Vou dizer pra vocês, eu não posso ter usuários cruzados em mais de uma Squared, a exceção aqui é pro SPEC, no caso o STEFAN, ele pode estar em mais de uma Squared desde que esteja na mesma drive. Ele não pode ser STEP em duas traves diferentes, ele não pode ser LINE LAS, STEP em duas traves LAS e outro LINE CORE COMPONENT, não faz nenhum sentido. Então tem uma questão de validação de hierarquias aqui dentro do processo.

Beleza, o que que talvez importa aqui para vocês aqui, tá? O SQUAD, ele vai ser formado pelos desenvolvedores, pelos ELs. que tiverem no GitHub também, e pelos specs também que estão no GitHub, ou seja, o time inteiro tá ali dentro daquele code owner ali, ou seja, todo mundo vai ser um par, tá? Então se eu tenho uma aprovação, o EL pode ser um par, o spec é um par, e o outro dev do lado é um par também na hora da aprovação de um par, tá?

Aí, a gente tem um grupo que é criado automaticamente, que é a liderança da TROI. Então a Thrive, ela vai ter uma camada de lideranças ali, que ela é... eu tenho todos os specs da Thrive, todos os ELs e um manager e tudo em um único grupo. Eu acho que talvez aqui é que entra um pouco do conflito, porque na sua visão você tinha um Git, Ramp, Teams de ligadereza port-to-credit.

Então, quando a gente está falando de co-de-aulner ali, uma proporção de co-de-aulner seria suficiente, por exemplo, qualquer pessoa dentro do par dos quads ali, seja o staff ou seja o manager. Qualquer um poderia aprovar como...

permissão ali naquele esquerda. Como que eu verifico se a pessoa tem um level maior, qual que é a senioridade da pessoa? Isso é uma coisa que não dá para saber hoje, na estrutura que está. Mas na estrutura que a gente está colocando na LDR-19, se você consultar quem que aprovou o PER,

No backstage, você vai saber qual é o nível dela. Você vai saber se ela é um SPEC, se ela é um EL, ou se ela é um INES, inclusive um diretor, tá? Dá pra distinguir. Então, assim, o próprio Request Analyzer consegue inferir o nível de alçadas, né, consultando o backstage no momento da avaliação, tá?

se foi uma pessoa com uma alçada maior que liberou aquele PR. Ou seja, se aquele PR precisar de uma alçada maior, eu consigo distribuir isso via Backstage, na nova estrutura. Então, talvez isso ganhe alguns recursos adicionais para vocês aí, que é saber como eu delego alçadas.

que talvez, às vezes, eu não preciso de delegação temporária. Se eu sei exatamente quem que é a pessoa, às vezes, eu consigo verificar quem que é a alçada da drive que libera aquela pé. Estou trazendo alguns exemplos aqui, tá?

Não sei, eu vou dar um espaço pra você falar que é bastante coisa.

Tá, mas aí... mas é uma dúvida, o Ricardo... Ricardo... Rodrigo e o Ricardo estão falando de mim. É... mas aí, tá. As lideranças que estão da CRIB não deveriam ajudar a resolver esses cenários em caso de emergência?

Uhum.

Sim, sim, não. É oitenta e meia.

Eu acho que funciona ainda o que acontece, né? Eu entendo que teria que colocar ele numa pessoa temporária, entraria a nível de Squad, é isso? Não vai entrar a nível de Dread ou entraria a nível de Dread.

A nível de spread, né? Tá. É, daria para inserir a pessoa no grupo do spread, porque é inserido automaticamente, né? Você foi criado automaticamente, né? É... Quando que essa pessoa é removida do grupo? Quando alguém editar alguma coisa no catálogo resource lá, no GitHub, e aí ele pega tudo que tá ali e sincroniza, tá? O que eu não sei é com que frequência a gente cria...

a gente vai manipular esse repositório de frequência, eu vou ficar movimentando pessoas. Então, nesse momento é que rolaria o sync. Não é automático, tipo, todo dia ele vai rodar. Ele vai rodar quando alguém mudar alguma coisa no repositório.

Não, isso acontece bastante, mas acontece que ainda é, tipo, não é a cada uma hora que eu vou lá e, sabe, não é uma mudança do tempo inteiro ali, né, assim, acontece bastante. Toda semana muda gente, mas não é todo dia, né.

Tá, entendi. É, se for um período de férias, vai rolar o problema novamente, tá? É... Eu não sei como resolver. A gente tem rolado muitos desses cenários aí de fluxo de delegação.

Porque eu fico pensando, tipo, por que a gente não delega isso via o próprio sistema de catálogo? Tipo, eu posso abrir o PR, coloco lá a pessoa, no caso, Rodrigo, você ao menos, quando você vai, coloca a pessoa temporariamente ali, né, põe uma nota lá de justificativa, né, e...

Isso entra num processo longo também, eu não preciso, porque se for um negócio temporário de um dia, eu acho que não faria sentido esse processo, mas se é para cobrir às vezes férias, licenças, coisas assim, a pessoa não vai ficar às vezes um dia fora.

Se a pessoa vai ficar um dia fora, eu não preciso de uma delegação de pessoas, você poderia resolver a provação do PEJ e o príncipe da BEU conseguiria resolver. Agora a pessoa vai ficar uma semana fora, você vai virar um gargalo. O príncipe vai virar um gargalo também.

Só que aí nesse caso, daria para imputar... essa pessoa nos quer de via por request, tem o registro de tudo, quando a pessoa entrou, tem a estabilidade e a justificativa do porquê.

Sim, poderia.

Ah, mas é o mesmo processo que vocês têm que fazer hoje desde a lição, né? Em algum lugar vocês têm que tirar o acesso da pessoa.

Então, mas ele remove, mas não sei, eu estou usando o GitHub App para ir lá no GitHub e remover a pessoa, certo? Do mesmo jeito que você executou a ação de remover o GitHub Action, você abriu o pack também. O processo é o mesmo, toda vez que você vai fazer alguma ação, hoje, seja para inserir uma pessoa ou remover uma pessoa, o gatilho é o mesmo. A diferença é que é...

Então isso é de uma pessoa versus um pé, né?

Não é a mesma, para mim, não é a minha visão.

Continua sendo o giro, o giro vai abrir, vai triggar o processo e em algum momento o N8n vai chamar os APIs do N8n. do GitHub, para inserir a pessoa, só que aí o que o 8n vai fazer? Ele vai abrir o pé, ele vai abrir o pé. Só que, na verdade, ele não precisa abrir um PR, o GitHub pode fazer um bypass no repositório e escrever direto na master do repositório, eu acho que não precisa do PR porque o PR vai burocratizar um pouquinho mais, ele poderia só inserir diretamente.

Eu já tenho o título do Giro e o Comite, o Comite pode editar o título do Giro e tudo mais. E aí eu coloco esse GitHub App como permissão para não precisar de PRs. Porque aí no comitê vai estar lá escrito que essa pessoa foi liberada acesso decorrente desse ticket XPTO aqui.

e a protesta.

Aí, tá bom. Isso, é...

Não, você consegue já testar nesse processo, porque ele vai escrevê-lo no repositório, se você quiser, né, e o importante é garantir que ele está escrevendo, né, se estiver escrevendo... que eu ia comentar, mas assim, segunda-feira eu vou rodar a primeira bateria de autorizações, eu vou pegar, eu vou alterar o specowner de todos os repositórios e na próxima semana

Lá para a semana do dia 9 eu vou alterar o code Alnir das pessoas. Então assim, tem duas semanas aí, mais ou menos, de processo. E aí na semana que eu alterar o spec Alnir vai ser uma semana de caos. Porque vai ser uma semana de caos, porque um monte de gente vai esquecer de marcar o repositório, já esqueceu, um monte de gente esqueceu de definir qual que é o square de que pertence, né? Então vai ser uma semana de caos aí, até o pessoal se normalizar, e aí vai ter múltiple erros, né?

Lá no catálogo, porque aí não vai ser mais via planilha, né? Aí essas correções vão ter que ser feitas tudo via PEC, então vai ter bastante PEC até uma semana para estabilizar.

Isso, não é pelo foldout, é pelo backstage também, o que acontece, vai chegar um PR no Analyzer, esse PR vai chegar lá com o nome de Squash, só que você não sabe qual é a tribe daquele Squash. Você vai ter que consultar o Backstage e ele vai dizer qual que é a Tribe que pertence àquele Squared ali, tá? Com base na Tribe, você consegue retornar todas as lideranças daquela Tribe.

e você não precisa do GitHub nesse caso, você não precisa consultar isso está tudo no Backstage

Tchau!

sim

Não, é que eu não preciso mais desse tribe leadership aí pra saber quem que é a liderança da tribe. Eu não preciso mais do GitHub Teams pra isso. Sabe, que hoje a gente tem esse tings, né, porque eu não sei quem que é a pessoa. Quando chega lá no Analyze, chega lá o Aurelius Sarajevo. Quem que é Aurelius Sarajevo dentro do GitHub, não sei.

Não sei quem que é o Aurélio Saraiva. Agora, eu vou pegar o usuário do Aurélio Saraiva, vou consultar o Backstage, o Backstage é o meu. O Aurélio é de Engenharia e é do Steam. Ou ele vai consultar o Rodrigo, ou o Rodrigo, cara, o Rodrigo é o manager, né? Eu não preciso mais do GitHub Team para agrupar quem que são as lideranças.

para ele decifrar a história.

Tchau.

A mesma premissa que antes, tá?

Não, isso, isso.

Não, ela continua valendo porque ela descreve a gemúde e o processo. O que ela promete vai sofrer é alterações, evoluções. Olha só, dada a entrada da RD-09... a gente vai precisar fazer alguns ajustes de fluxo. O fluxo, na verdade, é o mesmo. Na verdade, as regras são as mesmas. Só que a forma como ele vai consultar vai mudar um pouco.

Vai ser agora vou ver nada de forma paralisada, né?

Isso, então é que eu queria a permissão das pessoas de gerenciar isso no GitHub, tá? Lá não vai ter mais como editar esses grupos se não for via integração.

Sim, eu recomendaria esperar pra gente virar isso aí, acho que passou por bastante alteração. A gente avalida esse aí novamente, né, e depois... Agora, uma outra curiosidade, que repositórios vocês têm em mente para colocar Gmod na Fintech?

A nossa meta é remover o controle da aprovação, fazer com que a IA faça a aprovação e o merge automático, sem interação humana. Por isso que eu perguntei, porque tem que estar chocando a estratégia de engenharia com a estratégia de governança de mundo.

Na verdade, a gente quer acabar com as aprovações humanas. Deixar elas somente se a gente acha que realmente são críticas.

É, mas aí eu acho que a gente tem conflito, porque assim, eu entendo que repositórios como, por exemplo, o Banquinho, outros repositórios que são regulados, faz sentido. e algumas de E1. O resto a gente quer tirar do processo humano. Se eu tiver que abrir um Gira para fazer a aprovação, a gente vai barrar. A gente vai abrir. A gente tem que abrir o processo porque isso vai virar um gargalo. Se tiver aprovação que alguém tem que dar um aprovo no PR lá manualmente via humano...

Isso vai cair também. A gente quer que a IA aprove e, inclusive, faça um mérito sozinho, sem que o humano acompanhe. Então, eu acho que, assim, a gente está dentro de algum conflito porque... Quanto mais processos a gente coloca nessa etapa aqui, mais gargalo a gente vai ficando. Porque hoje a gente já está com um gargalo altíssimo, com de review. Porque a quantidade de NPRs que a gente produz, agora com o IA, cara, é astronomicamente maior e está subindo cada vez mais.

Então, a gente precisa aceitar como que a gente quer controlar e o que a gente quer controlar. E assim, repositórios que são críticos, talvez, ou coisas que realmente fazem dinheiro. Agora, dizer que a gente vai aplicar em todos, eu diria que se a gente levar isso aí num fórum, por exemplo, já com o Forcano lá, a gente vai levar porrada, porque a gente já está fazendo lá para a gente abrir.

Só para trazer um pouco o conceito de como é a dinâmica dessas coisas.

É isso aí, gente.

É, não só por tia. Eu trouxe tias aqui como exemplo, mas, por exemplo, o Congue, o Congue é tia Zé, né? Agora, se eu precisar de manjebudo, por causa do... pra fazer uma autoriação no Congue, assim, eu paro a empresa também. Porque, assim, o fluxo de PR ali é altíssimo, só que ele é altíssimo e é zero, né? Então por isso que não dá pra gente classificar somente pelo TIA a importância.

É SCD também, só que o que a gente vai fazer na SCD que eu tô trabalhando nesse momento aqui? Eu tô esvaziando a SCD. Eu estou esvaziando, a gente tem um monte de coisa lá na SCD que não deveria estar na SCD. E são processos que são simples. O que a gente vai deixar na SCD? Banquinho, coisa regulatória, serviço de transferência de pagamento, serviço de fazer gravame e assim, todo o resto a gente vai tirar de lá.

Aí sim, lá a gente coloca um controle mais restrito, que eu tenho que ir trabalhando, mas eu não preciso ir aprovando pernas de forma automática, porque lá é um pouco mais crítico. Agora, na Fintech, é a gente que abre.

A gente tá com essa thread aberta e validando, a gente tá a nível de infraestrutura, tá? A gente tá discutindo nesse momento aí o quanto que as duas infra deveria ser uma infra só, né? Só que a gente já chegou à conclusão de que não vai ser uma infra só.

Juridicamente. Algumas coisas vão ficar na ECD, como por exemplo o banquinho. Rede RTM precisa só do banquinho, não posso trazer ela para a Fintech. Se eu trazer ela para a Fintech eu estou expondo a rede privada dos bancos, do sistema financeiro a todas as aplicações.

Então, a gente deve manter ainda a SCD, só que a nossa estratégia é esvaziar a SCD. Eu quero deixar lá somente o que é regulado, somente o que eu preciso de... o que o Banco Central vai cobrar, por exemplo, cara, olha só, cadê o processo de auditoria aí em tudo que vocês alteram no layout do Cadoc?

Tudo que você exaltar com relação à comunicação de pagamento de transferência bancária. Coisas que são mais a nível financeiro. Tudo que está na FITEC. a gente deveria ser muito mais flexível com o IA, tá? SCD? Não. Hoje eu diria que tá mais aberto, tá, Julio? Mas é, tirando algum repositório mais crítico, né, tirando esse, o resto...

Não, não. Com o Q é regulatório, a gente vai e trava um ano. Assim como, por exemplo, até na própria fintech. Mesmo a gente tem algumas aplicações que tem que travar um ano. Por exemplo, o Kong é de E0. Sempre vai ter aprovação humana ali, mas eu não posso aplicar um sistema de GMOD nele. Só que eu tenho um grupo, um pool de pessoas que conseguem fazer revisão. Por exemplo, eu tenho várias aplicações nesse sentido, acreditem, que ainda vão precisar de aprovação humana.

Aplicações que tiver zero, a gente não vai tirar aprovação humana.

Por exemplo, só pra você ter uma referência, só eu produzi 600 PR em uma etapa.

Não, perfeito, conta comigo aí, qualquer dúvida manda aí, tá, é assim, quando a DR entrar no ar, tá, provavelmente vai quebrar o fluxo de amuleto, tá, como pra mim, eu acho que de certeza em algum ponto vai quebrar, alguma coisa que a gente não tá, aí a gente precisa só revisitar e entender, e além, tá.

De qualquer forma, tá, ninguém vai ficar sem aprovar seu PR, tá, eu vou ter permissão pra aprovar qualquer PR, então eu, os alunos e os príncipos, alguns príncipos também, tá.

Daqui a mais duas semanas, tá? Entra uma parte agora segunda, que não vai bloquear ninguém com relação à aprovação. Não, já pode entrar, se vocês estão usando o SpecAuger pra bater com o GitHub já vai quebrar aí na segunda-feira, tá?

Acho que mais que vocês vão saber qual que é o atalho.

Hã?

Não sei, vamos esperar, eu acho que vai ter alguma surpresinha até aqui.

Não, tranquilo, em último caso pode mandar os TR pra mim, que eu aprovo, quer dizer, pra não bloquear enquanto a gente ajusta aí, tá?

É isso aí, gente. Valeu, gente.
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
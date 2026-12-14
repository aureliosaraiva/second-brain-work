Here is the result of "fetch" for the Page with URL https://app.notion.com/p/413ed3be185b80f8871ce3741e1250d5 as of 2026-11-09T22:26:12.158Z:
<page url="https://app.notion.com/p/413ed3be185b80f8871ce3741e1250d5" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c","user://3cfd872b-594c-8187-bb6a-0002f362642d","user://14d916cd-2cf2-4f76-afc1-535aae1013d8","user://10ed872b-594c-8193-9081-000280ab5a16"],"Nome da reunião":"Rollback automático pós-deploy: caminho para expandir o review automático","date:Date:end":"2026-11-09T20:50:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-09T20:00:00.000Z","url":"https://app.notion.com/p/413ed3be185b80f8871ce3741e1250d5"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c,user://3cfd872b-594c-8187-bb6a-0002f362642d,user://14d916cd-2cf2-4f76-afc1-535aae1013d8,user://10ed872b-594c-8193-9081-000280ab5a16" view-url="https://app.notion.com/p/413ed3be185b80f8871ce3741e1250d5">
Rollback automático pós-deploy: caminho para expandir o review automático

<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
Aquela garrafa tá aberta. Então, putz, essencialmente eu tenho uma PR, uma alteração. Ela entrou na minha default branch. Comecei a rolloutar isso. Como é que é o rollout dessas paradas hoje? Então, putz, a gente tem...

Se ela está na V1 e eu quero eventualmente passar para a V2, se na V1 eu tenho três réplicas... passando de forma super, enfim, superficial e tal, o que a gente faz hoje é eu subo uma réplica na V2 e mato uma na V1, eu subo outra réplica e etc, e subo outra réplica, mas isso acontece em um intervalo de 5 minutos, esse é o tempo que dura o processo de rollout.

Muitas vezes, não é o suficiente para a gente perceber que um erro começou a acontecer, ou, em alguns casos, até é, mas a gente só não está olhando o Datadog enquanto... Porque a gente, na verdade, só olha o verificador para ver se está healthy. Exatamente, exatamente.

E aí, putz, às vezes a taxa de erro até sobe, mas como você não está acompanhando, não tem monitor, não olha login, etc., você não tem um problema. Não decide nada ali. Exatamente. E aí, se a gente precisa voltar, a gente está falando de mais cinco minutos, fazendo um deploy para frente,

E isso daqui vira a v3, que na verdade é um rollback da v2, que tem um problema, inclusive, que é se eu mudar os parâmetros da app, tipo, mudei o secret, por exemplo, a v3 vai carregar o secret mudado da v2, então não foi nem um rollback de fato, foi um rollforward com possibilidade de mudança.

Então, essencialmente é assim que a gente opera hoje. O que a gente tinha comentado no passado, que é eventualmente o que a gente começou a fazer agora e pretende dar continuidade em Q1, pretendi, porque daí, putz, algumas coisas atropelaram a prioridade, a gente possivelmente tente fazer em Q1, mas tá previsto pra fazer em Q2, é...

Essencialmente, a gente está acostumado com a entrada DNS, sei lá, app.env. creditas.io, representando a URL da aplicação e aí quando a gente tem um preview environment, o que acontece é que a gente tem um branch, que na verdade não é branch, é channel.app.creditas.io e blá, blá, blá, onde cada versão da app

Pessoal.

O que a gente está fazendo, no contexto de foundation,

Essencialmente, isso daqui é o Kubernetes, não vou abstrair muita coisa porque vocês não tem nenhum under the hood. Aqui a gente tem um componente que é... essencialmente o nosso inverse controller, que é o cong, que é quem gerencia essa parte de roteamento. E aí dentro do namespace da app

A gente tem inputs, o deploy, o service, e o objeto do tipo...

É isso. Ingress que representa o link entre a app e a roda que ela está usando. Então, se eu crio uma app test1, eu vou criar uma branch test1.app.info.criticals.io que vai ter um ingress próprio e aí o Cogni Ingress Controller vai controlar a sua parte de roteamento.

Isso é, putz, essencialmente como a comunidade Kubernetes fazia até dois anos atrás e a gente tá outdated por, enfim, escolha barra complexidade de mexer nisso. Mas o que a gente tá fazendo agora é, essencialmente, permitindo que a gente tire isso aqui...

E aí, mantém o Kong Ingress Controller, mas segmentando ele em Gateway, e...

e criando uma abstração que é o lance de... o Kubernetes agora migrou do padrão de Ingress para o padrão de Gateway API, onde no Gateway API eu tenho dois objetos, eu tenho um objeto do tipo Gateway, que é uma representação da rota, a gente até para de depender disso aqui, e a HTTP Route é essencialmente onde eu consigo dizer qual percentual daquelas requests, ou a totalidade, deveria estar indo para cada versão da app.

padrão Preview Environment, quanto passar a parte do tráfego da rota principal da app para dentro de, o que a gente chama de channels, que são efêmeros. Para isso daqui acontecer... Essencialmente, a gente está colocando agora, a gente terminou de colocar, na verdade, no cluster suporte ao Gateway API. E o que a gente precisa fazer para que isso seja possível é, essencialmente, substituir no Creditas o objeto do tipo Ingress pelos objetos HTTP Route e Gateway.

Puta, tá simples então. Não, porque isso é uma baita mudança de interface no Creditas. Ao invés de simplesmente fazer essa mudança de interface e dependendo, optindo os times numa nova versão do Creditas, o que a gente tá fazendo é um refactor maior no Creditas pra que tudo isso daqui, que hoje faz parte do manifesto de app, vá pro server-side.

de forma compulsória, e aí a gente consiga fazer esse tipo de mudança, tipo, porra, matrim, ingress e criem http-route, etc., como versionamento do... operator que implementa o manifesto de app no server-side, que é o lance do crow que a gente está mexendo agora. Então primeiro a gente termina de mexer no crow, que é mover do client-side para o server-side o manifesto de app do creditas.

Terminou de mexer no CRU, a gente migra para HTTP ROUTE e GATEWAY, terminou de fazer isso, daí a gente possivelmente, potencialmente, começa a usar o FLAGGER. intracube para poder fazer shift de rota de forma dinâmica. Daí, essencialmente, o que a gente desbloqueia com isso é intracubernetes, eu consigo...

Eu consigo ter, putz, 3 pods rodando na versão 4, rodando na v1, 4 na v2 e shiftar que, putz, 10% das inquestas tão vindo pra cá, depois 20, depois 100%, não mudou o error rate porque eu tô observando alguma coisa, eu só mato a v1 e considero o deploy finalizado e fim.

Daí eu consigo, de fato, pensar em uma estratégia gradual. Mas a gente tem alguns pré-requisitos intra-cube para conseguir chegar nesse nível de capacidade de shift gradual. São eles, a migração para o Gateway API, que pra gente, por conta de adoção, porque são 400 apps e a cauda é sempre muito longa...

também a adoção do Chrome, porque daí a gente adota o Chrome, assume a capacidade de poder gerenciar qualquer propriedade do manifesto de app no server-side, a gente, sem depender de cauda-longa, a cauda-longa se torna qualquer... Qual que é o nosso apetite de... Quero fazer isso rápido e...

E, uma vez feito isso, a migração para o Gateway API, uma vez feito isso, entender como a gente abarca o Flagger dentro do ambiente. E estou muito longe daquilo ali, essencialmente, porque a gente está falando de bloquear experimentação ou rollback de forma automatizada enquanto isso tudo não acontecer.

O que a gente tem de alternativa, que é funcional, mas... menos elegante, mas funcional, é essencialmente fazer o seguinte...

E aí, pô, é bom que o Aurélio não fala, ai, o Rafa e o Jaffe vão estar em torno preciso, porque opiniões são sempre bem-vindas. No final das contas, tipo, uma alteração, no nosso processo de desenvolvimento, em algum momento a gente vai ter uma PR. E se a gente quer fazer rollback automaticamente dela em ambiente produtivo, a gente tá assumindo de que em algum momento ela vai entrar na branch default.

e de que uma vez entrando na branch default, ela vai precisar fazer um...

deploy para a Prod, se tiver muito criptografado, desta vez eu me dedico um pouco mais, tá? Tá, mas tá, o problema tá dele. Beleza. Uma vez precisando fazer um deploy para a Prod, ela vai usar o...

workflow do Nucleon Actions, e aí aqui dentro, do Crystals Deploy e tal, e aí aqui dentro a gente essencialmente tem uma possibilidade de desbloquear aquilo ali, de forma até relativamente elegante, que é esse workflow... Ele faz um... Cristus Login?

e depois ele faz um SET e DEPLOY

E se isso daqui dá bom, ele exit zero e esse é o nosso processo de deploy, se isso daqui dá ruim, aí putz, deixa eu deixar a colinha aqui.

Daí a gente fala de, putz, vai pra frente ou vai pra trás com relação às versões da app. O que a gente pensou como possibilidade... Nesse workflow aqui, a gente já tem que gerenciar a relação entre contas AWS e instalações do núcleo. Então, quem está usando ele, fala, putz, eu estou nesse CD e eu quero usar o ambiente de staging. Eu estou nesse CD e eu quero usar o ambiente de project.

Então, aqui, essencialmente, a gente já tem um mapeamento, uma... algum nível de entendimento sobre conta e ambiente onde eu estou fazendo o deploy. A gente precisaria...

É esse conte zero, é isso mesmo. É de conta, de um mapeamento entre conta e instalação do Datadone. Por quê? Porque aquilo ali não é um problema de processo de deploy. Só, pelo menos. O lance do processo de deploy representa um problema de quanto tempo a gente leva para se recuperar.

no ultimarim, e o quão rápido a gente queima o nosso error budget, porque se eu tô falando que eu levo 100% da v1 pra v2... O meu tempo de recuperação é quanto tempo eu lavo pra voltar da V2 pra V3, e o quanto eu vou queimar do meu overbudget é essencialmente 100% do meu overbudget enquanto essa transição de volta pra V1 acontece. Mas assim, hoje...

Então, se eventualmente a gente faz uma entrega que está quebrada, eu também tenho o mesmo problema, independente de a gente estar usando o IA ou não. tempo de, com tempo de deploy, com tempo de degradação ainda maior do que só a janela de ida e janela de volta, porque eu tenho que detectar que um problema está acontecendo. Boa parte das vezes isso acontece porque o usuário avisa a gente, não porque a gente tem observabilidade que próticamente está dizendo isso.

Dito isso, e voltando ao meu ponto inicial, um pré-requisito para conseguir falar de rollback automatizado não é a gente ter um refactor grande no núcleo e núcleos ditas. Um pré-requisito para a gente conseguir falar disso é conseguir observar se alguma coisa quebra e quando alguma coisa quebra para a gente entender que a gente precisa voltar para uma versão anterior.

Vai lá. Vai lá primeiro. Aí eu acho que entra nessa parte da maturidade da aplicação e, tipo, daquele fluxo daquele time também de... é, instrumental pra ser uma habilidade coerente pra de fato ter, tipo, ah, o que eu vou observar pra ver se o rollback se eu vou ativar um rollback automático ou não, né, seria mais ou menos isso.

É, essencialmente a gente poderia discutir de um baseline mínimo de observabilidade, já que eu não tô falando de nada, nossa, meu Deus do céu, eu tenho que entender Forgolden-Signos, por exemplo. desejável, mas, enfim, não necessário. Essencialmente, a gente poderia estar olhando para, cara, volume de erros em número absoluto no Datadog, porque pelo menos com logs você está instrumentado.

ou com a PM, a gente teve uma degradação no volume de erros no intervalo dos últimos N minutos que a gente está observando. Isso daqui já pode ser um indicador com...

Esse daqui já pode ser um indicador bom o suficiente de talvez essa implantação tá cagado, vamos reverter automaticamente, mas pra além disso... O que são pré-requisitos, na verdade, é a gente precisa ter um ou mais monitores bons ou suficientes para nos dizerem quando a aplicação começa a falhar mais, para a gente pensar em entregar um rollback automatizado e a gente precisa saber quem a gente avisa num cenário em estou entregando um rollback automatizado.

Porque não necessariamente depois que a gente dá o hit lá do squash merge ou do merge, a gente olha para ver o que acontece depois. Tipo, a pipeline ficou verdinha, foda-se. Então, se eventualmente ela quebrar depois e eu trigar um rollback automático, um rollback automatizado, quem que eu aviso? Na onde eu aviso? A DR0019 resolve esse problema.

Na minha visão, eu tava falando com o Aurélio hoje, os meninos...

Fazer é realmente palidação mesmo, então se eu tô pensando aqui, se a gente conseguisse fazer com que ele entendesse que ia através de uma action.

a gente avisando que esse deploy aconteceu e imediatamente ele começa a analisar o datadog para entender a data, o serviço que essa action foi deployada e ele poderia, a gente poderia criar uma outra action de revert, onde ele faria isso que o Gui tá falando, que até o zelador já tem uma parada de escalar pros...

os specowners, só não tem ainda o GitHub e tal, mas ele poderia avisar tanto para o Slack, para o specowner da aplicação, quanto acionar essa ActionGearVersion, essa ActionGearVersion só estou aqui falando. Boa, boa, boa. Eu tinha uma parada diferente em mente, que eu acho que as duas até se complementam no curto e no longo prazo, mas antes de comentar sobre ela, vai lá, Dani.

É que eu ia comentar que existe uma iniciativa, né, que o Rodrigo e a Ju estão puxando lá de Gemúdi. Tá. E nela a gente instrumentou dentro do Harness um plano de...

um arquivo md. Acho que são coisas diferentes. É, mas esse artefato ele não poderia. Se eu tiver que criar um plano de rollback para cada PR, você acabou com a empresa. É que assim, o plano de rollback do Rodrigo é essencialmente, marca o default para a maioria dos casos e só quando, por exemplo, a migration não é retrocompatível, você precisa descrever o que eu faço nesse caso.

Ou quando... Não, mas imagina, por exemplo, eu vou rolar uma frente, por exemplo, é que aí tem uma outra etapa ali que é o que a gente... vai liberar o MEG automático, sabe? Eu não vou liberar um PR com a migration como um PR automático. Cara, não pode, eu preciso ter alguém acompanhando, porque não existe rollback. Eu queria uma coluna com default no, não existe rollback, ela tem que parar para resolver, sabe?

Então, existe uma outra etapa ainda que é o que eu estou indo trabalhar ali, que é uma classificação de RISC e PR, para determinar isso aí, tá? Mas uma vez que eu libere aqui, né? Cara, só vai, né? Aí eu tenho que ter um plano de roubar aqui pra... Pra essa... Essa situação, tá? Mas eu queria perguntar...

era, ok, funciona muito bem para a parte web, mas eu tenho um work de Chrome. Então, a gente ainda não falou sobre como é que é o revert. Aqui a gente só falou de como é que é o deploy hoje. Mas é que tá. É... Sim, como é que é o deploy hoje, tá? Mas assim, é... Pra uma primeira versão, tá? E eu não vejo um problema de a gente ter um revert automático. Então, mas ainda não tem revert aqui.

Não tem reverte aqui, calma. Ah, tá bom, tá bom. Então vai, vai, vai. Então vai, vai, vai. A gente ainda tá falando de observar. Vai lá, vai lá, vai lá. Beleza. Porque assim, o grande ponto é a gente tá no Nucleon Actions ainda, um workflow que já tem, porra, alcance pra caralho lá no workflow governado, todo mundo usa.

Quem não deveria daqui a pouco vai quebrar, temos uma treta, mas enfim, essencialmente todo mundo vai ser obrigado a fazer críticas depois via o Nucleon Actions Google. Essencialmente, a gente poderia ter uma flag opt-in nesse workflow, onde uma vez que você deu opt-in, eu vou ter um conjunto de, ou uma tag que me diz quais são de...

de monitores no Datadog, e aí por isso que eu estava falando sobre o problema de observabilidade, que me dizem se a aplicação está se comportando como deveria durante uma janela de tempo específica. E aí eu tinha falado do mapa entre contas e ambientes do Datadog, essencialmente porque é nesse momento que ele seria relevante.

Você fez um deploy para a Prod na Fintech? Mano, beleza, então eu estou presumindo que eu vou ter que dar um watch. num monitor que existia na conta de prod da Fintech, se você fez o opt-in nesse fluxo e aí eu fui consultar na conta e não tem monitor, mano, eu quebro a pipeline, fudeu e mensagem no canal do time de ó, não sei se eu preciso fazer rollback aqui, olha lá que seus monitores tão cagados, mas digamos que tenha.

Cara, sei lá, X minutos, sei lá quanto tempo, mas a gente tá falando de tempo de workers do GitHub em pé, então isso é uma etapa sensível, que dá pra resolver delegando isso pra um outro workflow, como você comentou, e pau no gato, mas durante X minutos eu essencialmente vou olhar esse monitor...

E aí se ele der ruim, é... Pô, não é...

Não é que o Clijitas reverte, mas o Clijitas tem um comando pra fazer rollback pra puxar anterior do commit, então não é um rollforward, é um rollback de fato, que daí, porra, não muda a secret, não muda a imagem, não muda... se tiver uma migration que não é retrocompatível, porque essencialmente ela deve não ser. Aí nesse caso tem que ter acompanhamento, mano. Aí se quebrou, se quebrou ele vai ter que resolver. É, porque assim, daí eu faço um credit as revert e independente do resultado eu preciso avisar pro time.

Então, porra, o revert deu certo? Mano, ó, seu deploy cagou, mas eu consegui fazer um revert e parece que deu bom. Eventualmente até, enfim, X minutos de novo no monitor pra te avisar se o rollback deu certo ou não. Mas eu preciso te avisar em algum lugar que isso deu bom ou deu ruim.

E é isso, isso cria duas premissas. A primeira premissa é eu preciso ter um set de assets de observabilidade que me dizem se a sua aplicação está saudável ou não. Cara, um monitor baseado em... de erros. Por exemplo, você me diz que Pricing tem 500 erros por minuto de forma aceitável, se a nova versão... um percentual de 10% de erros por minuto, se a nova versão colocar esse percentual em 50, eu vou ter que ligar o rollback. Ah, putz, só naquele momento entrou uma par de requisição que faria a Pricing dar erro mesmo na versão antiga.

Mas o... aquele Datadog Watch não conseguiria detectar anomalias? Então, você precisa ter um monitor do tipo de anomaly, porque aí eu delego a sensibilidade, ou em que momento eu vou estar trigando o Ruleback em momentos que eu não deveria, quando... aquele monitor que o time falou que é o monitor que eu deveria usar pra fazer o meu back automaticamente alarmar. Então, eu essencialmente tô devolvendo pro time a...

de calibrar o próprio monitor ou monitores, porque eu posso ter mais de um, de rollback automático de acordo com que, eventualmente, é sensível para aplicação ou não. E quando o erro que subiu for realmente aceitável, eu deveria seguir mesmo com o erro arlamado na data?

Se você me disser que tem um threshold aceitável de erros dentro do total de requests? Sim, mas a questão é assim, eu estou com o Datadog configurado já. Tá com as métricas ali e está plugado no pipeline. só que subiu um acelerante e eu dalei assim, mas no final eu deveria, pra aquela situação, cara, segue e vai pro produção, não faixa o pack. É, ele faria rollback porque ele vai ver lá o trechoude do... Ele vai olhar o que tem ali, ou seja, mas assim, não deu tempo do time calibrar e dizer não, agora eu preciso ajustar um pouquinho mais aqui pra poder...

É uma exceção. É uma exceção. Esse canal vai acabar forçando o time a não, caralho. Vamos ter que parar e resolver esse trechou de agora, porque o monitor, que tá mal calibrado, ao contrário do que é hoje, e que não tem, passa a ter um efeito colateral na vida cotidiana do time, que é, mano, ele vai tacar nos deploys de volta se eu não corrigir.

E se for uma aplicação nova, pode dar um opt-out, né? Então, aí o grande lance é... me parece fazer sentido, num primeiro momento, fazer opt-in pra que times que tão fazendo parte do experimento e tal, eventualmente consigam se calibrar em algum momento, cara, assim... É opt-out. De repente não deveria nem ter opt-out.

a depender do tier. Ah, cara, se é tier 1, tier 0, tier 2, mano, foda-se, você é obrigado a me dizer o que eu tenho que monitorar do seu contexto, você teve seis meses pra se adaptar, e a partir de agora você tem um efeito colateral no seu dia-a-dia que é real.

sentido. Problemas, porque nem tudo são flores. Aqui, o primeiro efeito colateral que a gente vai ver de largada é o nosso número de uso de minutos no GitHub Actions vai subir? até a gente delegar... Não custa nada. Oi? Não custa nada. É, é barato. Enfim, essencialmente. Mas custa, custa 2 ou 3 mil dólares por mês.

É, eu gastei isso de Ramon, mas essencialmente isso vai aumentar o nosso custo em minutos o que não é big deal e dá pra resolver tendo, cara, no momento em que eu termino um deploy eu faço um hook pra um outro processo que vai olhar pra esse background.

E aí nem precisa ser um agente, mas pode ser um agente também. Por request analyzer, tudo bem que ele faz uns pacotes hoje em dia, mas... Não por request analyzer, porque é uma responsa que não tem nada a ver com ele, mas um worker com um webhook semelhante pode ser uma resposta interessante.

Não gente, eu preciso ficar segurando pra levar, tá fazendo deploy né, e eu preciso consultar o Datadog, mas o Datadog não tem informação ainda, a cada 2 minutos eu tenho que ir lá e verificar se tá ok, ou seja, eu tenho que segurar... E eu preciso segurar a pipeline pra quebrar ela no final se eu for fazer rebirth, porque tipo...

Se você acha que não dá pra terminar, não serve de apoio.

Mas o custo vai ser o mesmo? É, não necessariamente. Não, porque não vai ter a quantidade de minutos. É, então, não necessariamente o custo vai ser o mesmo, mas é que daí tem... Putz, a gente pode olhar para uma curva de curto prazo pra entender o impacto daquilo, e aí eu tô falando de, porra, 10 minutos subseguintes ao merge, onde 5 foi o tempo de rollout, os outros 5...

É o tempo de acompanhamento, deu bom eu termino a pipeline em 10 minutos, 15 minutos com sucesso falando que deu bom, ou eu termino ela com 15, 20 minutos falando brother, fiz revert. E o meu revert deu ou não deu certo, e aí eu subo o tempo de execução total de 15 para, porra, 20 minutos, 25 minutos, considerando o watch do revert que eu fiz. Então eu vou passar de uma pipe de 5 para uma pipe de 25, que fez revert automaticamente.

os pés de stack, porque se eu estou subindo um PR pra esse daí, tá perfeito, mas aqui eu não estou subindo só um PR, eu estou subindo cinco. É, mas aí a gente tem o magic rogue, que foi ativado. O in-kill stack. Não, o in-kill estava mais boa, o magic kill, sabe?

Então assim, por mais de eu ter 10 PRs ali, eu posso enfileirar todos eles, eles vão se emergiar dentro do tempo que eu estabeleço ali, ou seja, dentro de uma janela de 1 hora. e pelo menos 15. Sim, mas mesmo assim. O Magic Kill garante que os pés não vão ser enfilhados um em cima do outro. Eu faço um e ele vai ficar parado na fila por exemplo...

30 minutos até eu reverter, ele emergir novamente. Ou uma hora, a gente tem que configurar, tem que calibrar isso aí, de acordo com o caderno. Dá até pra gente deixar em automático. Mas é assim, o Magic U pra ajudar... ajuda a gente a não encavalar um pé atrás do outro, sabe? Eu sei, mas eu tô falando que a gente hoje, essa capela aí aqui, até aqui, ela já tem tanto que leva 30 minutos. Sim, tem que rodar testes, tem que rodar testes, testes fritados, as coisas, sabe?

colétricos, que vivem entulhados de problema. Eu preciso que eles vão ter que falar pra eles, ao invés de ser 30, que vocês já estão acostumados, agora vai ser 45. Não, mas disso a gente consegue. Como está todo mundo usando workflow compartilhado, isso é parametrizável, por exemplo, se roda o teste, o teste-componente, né?

A gente consegue parametrizar isso aí. em massa, de como é que a gente padroniza o focus. Por quê? Na maioria dos projetos não faz sentido, cara, é quase innecessário a gente rodar os testes novamente e ir na mim. Então, assim, só estou rodando, já rodei o linche no PR, já rodei o teste, cara, manda pra frente, só roda o build da aplicação e faz a plug.

É, e assim, no cenário... Ideal, uma pipeline que leva a 30 vai passar a levar a 35, porque é 30 do rollout mais 5 ou 10 de acompanhamento pós, e aí vai dar bom e eu não vou precisar trigar o... Jota do Rebirth e o Watch do Rebirth. Então, ó, levava 30, eu vou levar 35,40. Vai finhão. Mas primeiro problema, a quantidade de minutos, e aí o que eu tava comentando é, isso daqui é curva de curto prazo, de efeito pós-apply, mas tem uma curva de longo prazo, de efeito pós-apply, que não tá acompanhada aqui, que é tipo, porra, fiz uma alteração em servicing.

Servicing tem uns batch pesado que roda na madrugada. Se o batch quebrou por conta de uma atualização que eu fiz no dia, eu não vou acompanhar durante o dia. Tem atualização que você fez 4 da tarde e que só vai ver feito 6 horas da manhã. Exato. E aí nesse caso, talvez, tem um agente olhando pra curva longa.

Esse serviço começou a degradar. A gente está falando de acompanhar a curva de curto prazo, a curva de longo prazo ainda

problema que dá pra resolver de forma incremental. Segundo problema, eu tenho uma dependência sobre assets de observabilidade aqui, então eu necessariamente preciso que o time tenha tido algum cuidado, alguma dedicação, etc, pra melhorar os sinais que ele tá emitindo, dá pro Harness apoiar, e aí, pô, MCP do Datadog tá aí pra isso, tal, a gente até tem uns testes super positivos em Foundation.

Mas não deixa de ser um pré-requisito. Então, cara, talvez a gente queira pegar alguns projetos para fazer o piloto, de preferência de um mesmo time. Inclusive, fica o Jabá. A galera de Risk Banking acabou de passar pela sessão de engajamento com a Guilda de Observabilidade.

Então, putz, os projetos deles até já tem monitores que podem indicar isso automaticamente. Mas observabilidade é um tema, e aí o último que, putz, o Aurélio tem uma hipótese sólida de caminho das pedras, mas é como a gente comunica que a parada quebrou pro time, como eu detecto quem é o owner daquilo a partir do PR que quebrou. Que é, putz, eu essencialmente vou querer avisar quando eu deploy...

Bom, eu não vou querer avisar quando o deploy dá certo, mas eu com certeza vou querer avisar quando dá errado e mais ainda quando eu fiz reverse. Entra governança mesmo. Exatamente. Só que aí um detalhe, tá? Eu acho que tem que ficar claro aqui, né? Eu acho que assim, a gente tá falando do revert dos pods no ambiente de produção.

A gente não tá falando nesse momento de revert no GitHub. Ou seja, na verdade é, deu revert, ele bloqueou a pipeline e teoricamente eu bloqueei a... Eu bloqueei a esteira daquele repositório até que o Dev resolva manualmente aquele código. Ah, acho que tem um outro problema aqui. Porque alguém tem que ir lá e reverter no GitHub, gerar um pre-deploy ou corrigir o código. Isso aí. Eu acho que não faz sentido a Pipeline aqui simplesmente abrir um PR de reverte em si.

Total. Eu acho que a gente queria, assim, o cara ele para, ele bloqueia, avisa o time, ou alguém precisa de uma ação humana aqui pra resolver. Antes de avançar pros próximos pés e tudo mais. Só que isso aí pode, vai bloquear a pipeline toda. Não, tudo bem. Alguém quebrou uma compra... Não, aí é intencional, o problema é conseguir fazer isso. Tipo, que mecanismo a gente usaria para impedir novos deploys, novos merges para o default nessa app?

Tem como fazer isso via Merge Keyword, tá? O que acontece? Toda a estrutura do MySQL, e assim, eu tenho os evarims lá que a gente tem, sabe, de configuração, a gente pode plugar uma consulta que eles ficam dando ping em algum ponto específico, a gente pode, se ele pode liberar merge ou não pode liberar.

Tem uns mecanismos ali macabros, assim, você consegue plugar uma aplicação em um environment para perguntar se ele pode ou não pode fazer deploy. Eu não estudei muito a fondo isso aí, mas é uma possibilidade para se organizar, tá? Você delega para um terceiro o semáforo, né?

Mas, assim, essencialmente a gente continua com pré-requisitos como canal de comunicação, Merge Queue para bloqueio de entregas subsequentes no caso de um reverte acionado. e, putz, um stack de observabilidade mínimo pra conseguir pensar em revert automatizado. E aí, assim, nisso a gente tá falando de reduzir o tempo que a gente leva pra fazer isso aqui. De, putz, matar a v1, a v2 e voltar pra v3, que na verdade é a v1.

É que nesse caso a gente volta pra v1 mesmo. Não tem v3 aqui, tem v1 direto. Isso, a v3 é a hora que o Dev resolver o problema. Ah, é, a v3 é a hora que o Dev for LiDAR hit no revert. Aí a gente entra na V3.

Nesse caso, é bom não, é um B3, não. Mas aí tudo bem, né? Aí ele vai passar pelo B3 e ele vai destravar o... Vai destravar o pipeline pros outros times que não estão lá trabalhando. É isso aí. Tá bom.

Me parece ok, acho que ele pode testar e validar com algum time e fazer alguns testes aí do processo. Você falou de Risk Bank, mas me parece que é muito mais fácil ele fazer isso num time de Core Component. que o volume de pegas é muito maior do que risk fake e o time está bem encaixado com com observabilidade e fazer bastante coisa

Mas Risk Banking tem ainda a parada de fazer subir aqueles script tasks nojentos. É, aquilo ali se quebrar... Mas, cara, mas script task é... Script task ali é... É um pastel, um pastel feito via código. Não, é, eu sei que é. Cara, podia ser pior. A gente podia estar abrindo tiquetes para o outro time conectar no banco e rodar pra mim.

Não, mas é isso que eu tô falando. Que risque bem que tem aquilo, que aquilo ali é bem mais impactante que uma fígula normal Porque ali que subiu alguma coisa, que quebrou alguma coisa É sim, mas esse tipo de coisa alguém deveria estar acompanhando, não deveria ser automático Sabe, aí que tá, deveria cair num negócio de classificador lá, cara Isso aqui você não vai liberar de forma automática, isso aqui você vai precisar rodar acompanhamento Mas aí a gente tem que ser automático, não pode ser automático não

É, então, aí a gente tá falando de, beleza, eu não vou querer que o zelador, por exemplo, ralde um script task, mas eu também não quero que esse tipo de PR seja elegível pra fazer um revert automaticamente. Beleza, aí a gente tem que ver alguma forma de propagar as coisas. Porra, daí é um campo novo lá no template default do pull request analyzer. Cara, não elegível para rollback automatizado, você marca aquilo ali, e porra, no momento da pipeline a gente...

Analisa. Exato. parceia o body do pé, ou olha para as labels do pé conforme o jogo. É, não, a gente evoluiu, gente. Eu acho que, enfim, primeiro tem que fazer esse negócio funcionar. Mesmo que seja manual e tudo mais. Justo. Eu acho que a gente vai refinando a parte de observabilidade, magiqui...

tendo um canal, um fundo que você segue funcionando com reverte, já está ótimo, que a gente vai evoluir. Estou entendendo que para funcionar a gente é muito mais organizar processo do que algo de... Tem algo de foundation que precisa ser feito? Cara, é... sim, que poderia ser no servicing também. A gente essencialmente precisa concordar numa interface, na action que existe hoje de deploy, tipo, porra, você vai fazer o opt-in no... quero fazer o back-key automatizado.

A gente vai querer que em algum caso não seja elegível para o backup automatizado? Como é que eu defino a interface disso? Falei de label, falei de description do body, falei... Tem esse truco de interface? tem o lance de... como é que você vai me dizer quais assets de observabilidade vão ser relevantes para dizer se eu trigo ou não o Universe para aquela app? E aí nisso eu tô falando puramente de interface

O TML da Action lá, que dá pra aceitar in-ear searching, tem um setup de app e deploy key do Datadog, que aí é, pô, é como um foundation não, acho que é muito legal. O que que é isso aí? Eu não entendi ainda, até agora, esse ponto ali. É, tá criptografado ali.

A gente tá enganografando, ele disse. Mas, é, essencialmente, o workflow... deploy, ele tem um mapa para os inputs que ele recebe que é convertido em conta no AWS para ele poder fazer deploy. Então, tipo, como é que eu sei que PROD... Qual conta que eu sei que eu vou fazer depois se eu falar que é PROD? Ah, se você falou qual que é a organization, então eu vou respeitar a organization que você falou se ela existe. Se você não falou, é a da Fintech.

Na hora de fazer o revert, como é que eu vou saber em qual ambiente do Datadog eu vou procurar o seu monitor? Ah tá, na verdade você quer fazer um mapper do Datadog. Ah tá, é só fazer um mapper de qual ambiente. Porque na verdade a gente não tem muito, tem 4 pontos do Datadog.

Ah é, tem SCD, Staging Prod, Fintech Staging Prod. E um depalho de 1 para 1, é tipo uma lista simples. Então, é besteira, mas a gente tem que gerar app, deploy key. app e API key do Datadog e salvar lá no GitHub, e aí falar pro... não, não é nem no GitHub, é salvar no SM, falar pro Workflow em que momento que ele vai usar qual. Mas, é, porra, isso o Foundation vai ter que fazer, porque a gente que administra o rolê lá no Datadog...

Essa parte de interface a gente pode discutir junto, inclusive eu acho que até a opinião de foundation é meio enviesada do ponto de vista de o que um dev acha mais amigável, a gente até pode propor uma interface, talvez, acho que inputs são super relevantes.

é testar o binding do monitor com a etapa de revert e o binding do monitor de novo e o binding do aviso com o canal do com o canal do time. Mas assim, acho que o lance do ajuste na action é até mais simples. O teste completo em conjunto com o time e aí porra, propositalmente fazer uma migration, uma...

uma alteração que vai dar hit no fluxo de revert e uma que não vai dar hit no fluxo de revert. E ver as coisas acontecendo é o que da AE exige mais coordenação.

Mas, enfim... E, assim, isso daqui não necessariamente se perde com aquele modelo lá do Nucleon, Gateway API e Flagger, porque daí dá pra construir isso outro também. Os monitores podem só ser portados pra dentro do Flagger e... Porra, vai ferião. Eu acho que isso aí já resolve uma boa parte dos problemas, porque assim, eu não acho que esse modelo aqui a gente coloque ele para escalar para todas as aplicações nesse momento. A gente está falando de algumas aplicações que estão engargalando aí, a gente liga o Optin nessas aplicações para a gente ajudar a dar vazão nos pés.

Tem outras aplicações, cara, não vale nem o esforço de eu fazer o mapeamento aqui, porque tem um PR por semana. Acredita nos Operators, tem um PR por mês. Não vale a pena o esforço para eu configurar tudo isso aí e tudo mais. Então a gente faz meio que opt-in e isso meio que dá um tempo aí de respiro pra vocês trabalharem na solução com percentual de tráfego, né?

Justo. Porque essa sim é ir mais calado, né? Aí quando chega nessa aí, aí sim a gente coloca como parão, né? Justo. Porque eu acho que aqui a gente não vale a pena a gente calar para todo mundo, né? E essa implementação dessa interface cabe em um foundation quando a gente faz o InnerSource 5?

É que eu acho que a gente aqui vai ter outro trabalho, cara, que é facilitar a criação desses monitores aí. É, dentro, tipo, no fluxo de desenvolvimento em si ali, né? que a gente vai ter que falar de observabilidade para o design, que a gente tá perguntando... É, isso é importante pra caralho. Porra, principalmente porque poderia ser até um input pra, mano, é isso daqui que você tem que observar, essencialmente, pra me dizer se você vai fazer rollback ou não.

Porque... Ah, essa parte do Orkuloi eu consigo ajudar, tá? Hããã...

Mesmo baixando os orques logo aí, eu consigo montar isso aí, lá não vai ser...

para pegar a minha cadastra. Se aquele PR for pra frente, a gente consegue aproveitar mais. Então, o foda é que eu queria destravar aquilo, mas eu posso deixar aquilo mais uma semaninha e meia, ou um hold, pra poder olhar pra isso daqui. e ter algo testável, a gente aproveita que os dois estão aqui no impulso e vai trocando a interface. Pode ser também. Aí eu destravo o Cloudflare lá e os outros também. Porque no final, aí eu monto esse fluxo aqui e deixo ele opt-in em alguns workflows mesmo.

um plano, cara. A gente tentar correr pra até quinta-feira conseguir fazer um teste com qual aplicação? Vocês falaram de Core Components, mas a Many desanima. Eu coloco o catálogo do Evil, rápido. Tá, beleza. Ah não, o catálogo do Evil não roda. Ele roda via Chrome, não vai.

Não tem na cabeça. Na verdade a gente só precisa avaliar o foco, né? A gente pode ficar com qualquer aplicação aí e simular um cenário, sabe? Não, assim, o Operator é gol, mas tá madurinho de monitor, cara. Dentro de casa de ferreiro, espeta de ferreiro. É, tipo, se a gente tiver aplicações modelos, que são modelos de observabilidade... É, não diria que a gente é um modelo, tá? Mas, enfim, se a gente... A gente tem monitor e se a gente ficar fora não vai ser tão ruim.

É, é que... Então significa que eu poderia ir lá no Datalog, então eu entrei nesse projeto e

baixar o... mas ele tem erro? Tem, tem. Ah, tá. Então, beleza. Coloca ele lá, baixa o zebra pra fazer ele quebrar. Ou a gente duplica e usa o... Não, a gente quebra ele, tá de boa. O máximo que vai acontecer é a zap ficar sem... com inicialização parcial e ele com uma...

topando de erro no... um sinal de reverte, não necessariamente a meia-dependência é o que precisa quebrar é o meu PR que vai ser revertido, é um PR que quebra o monitor e eu vou reverter o PR que traz o monitor pro estágio... não quebrado, é o famoso acerte TRUE igual a TRUE para passar o teste

A Factory entende que ajuda a gente com observability by design, fora isso, nesse contexto aqui, cara, só... servir de beta tester mesmo, principalmente para a parte de merge queue e canal de comunicação que é onde a gente tem menos a mostrar. Ah, canal de comunicação eu vou fazer, o bot não deve...

Ah, eu acho que tem a autenticidade de ter que criar uma flag adicional lá na org do GitHub. pra gente remover a trava do cordial nele.

O que a gente quer é...

É, que não precisa fazer agora, né, mas o objetivo aqui é a gente tirar a validação de coldial, né, também. Ah, porque aí eu posso ter o agent fazendo merge de forma autônoma. É, mas isso é depois, é depois. Eu preciso do classificador antes e eu preciso estar um pouco mais maduro nesse processo.

Isso aí. E aí, porra... O Hermes, aconteceu um bagulho com o Hermes, você viu? Eu quebrei? Não, não, não. Abre o Datadog aí, já que você tá com ele, já que você tá com um PC mais próximo. Não, na verdade, Manu, abre o Datadog aí.

Que óculos esses meninos, gente.

Ah, foi o que reduziu o log pra caramba. É. Ah, foi o que reduziu o log pra caramba. Ah, foi o que reduziu o log pra caramba. Corburos, esses meninos. Eu falei o Hermes, o Daniel já começou a dar palpitação ali. Pelo amor de Deus, mas esse bagulho de novo não, velho.

A gente fala quando dá bom também. Olha o bagulho que tava aqui, coitado do Manoel. Foi mal. Foi... Reduziu 90% logo. Mais 98%. Boa. Abre, procura, dá um como indicar, procura por blogs.

E aí o time range ali aumenta para uma hora, desculpa, aumenta para um mês, é 1M, bom, 1M de tempo. E aí, em Service, coloca Hermes.

E aí agora, ali em Indexed Logs, na direita, expande. Olha esse gráfico de logs por dia e olha o que aconteceu depois. Caralho, o que fizeram? Mataram a aplicação? Não, eles rodaram uma skill que essencialmente pegou todos os logs, passei por aqui, passei por aqui, passei por aqui, passei por aqui e aí seguiu o que a DR falava em relação a logger.

e transformou eles em eventos canônicos, então a gente tem um pouco mais de um log para cada request, dezenas de logs por processos que a app executava, e aí o volume caiu. Cara, isso daqui no zelador ia gerar uns fines da hora, tipo, ia ajudar a gente a escalar esse impacto pra firma toda. Eu acho que quem fez tá aqui, que é o Gui.

E aí, cara, se eu vou olhar a Ingesta também fez a mesma coisa, assim, porque...

Só que isso aí já é uma outra utilização de observabilidade. Tipo, observability by design não tem nada a ver com isso. É beneficiado por logs melhores, mas enfim, não tem a ver com...

Bom, achei que tava, mas... A gente pode progredir publicado também. Cara, eu acho que não, hein?

Não, a gente pede para o Gui publicar porque, porra, o impacto foi muito forte, na verdade o Hudson estava até de publicar já, mano. Porque ele ia testar nas outras 10 apps, ir refinando no que precisasse e ia procurar o Manu depois para poder... Escuta, eu vou...

Ah, o Jeff Fernando não me pediu apresentação nenhuma pra esse encorcemento, então... Pô, inclusive o zelador consegue ler e consegue usar todos esses caras daí, véi.

Eu troquei o modelo isolador lá, de vários, não de gritos a parede, porque tá com o locking lá no, na hora do sync. A gente muda. É. É... O Chery GPT Sol, o Lona e o Sol, estão muito bons e 20 vezes mais baratos em termos de custos em relação ao Chery.

Fiz vários benchmarks de teste com o zelador, e eu botei pra caramba. Então dá pra aumentar muito a vazão de peixes. Meu problema agora é gargalo de revisão também. E volta o cão arrependido com os sonhos. De novo, o Gargalá reviu.

Eu aprovei

Eu vou deixar linchado o molde para a gente gerar as informações e a gente depois faz uma curadoria manual, sabe? esse eu aprovaria, esse eu não aprovaria, esse eu aprovaria pra ver como é que ele tá as regras ali se eu chegar nos 90%, cara manda pra frente e eu removo o codeowner do GitHub

Não, eu tiro o Code Algorithm de todos, exceto do tier 0, praticamente, e deixo o Code Algorithm, a necessidade de review, ser gerenciada pelo PowerQuest Online.

Porque aí ele vai ter um check bloquear. Com 10% de taxa de erro, você tem coragem de deixar uma parada entrar na authentication? Não, mas aí a Auto-Education coloca lá o opt-in repositórios que são... Ah, ok. Porque, porque, é... A gente coloca um repositório. Beleza. Qualquer coisa assim. Eu achei que você... Ok. Não, não, não. A gente pensa, pensa. Calma, calma. Não é assim tão objetado.

Mas aí vai ser dependendo do tipo do PEC, né? É, não, mas é que eu ainda tenho 10% de... Eu tô assumindo que a gente tá tendo aceitável 10% de taxa de erro na classificação.

É, tipo, talvez a gente pode ter um critério de qualidade para aumentar o perímetro, né? Sim, é, que aí tem algumas barreiras. Eu tenho, no caso do teste da aplicação, aí eu tenho... Em seguida eu tenho o X, validando o PR. em seguida eu coloco uma classificação determinística, né, sobre quais PF, quais estruturas do arquivo que eu deveria obrigatoriamente pedir, ou de review, por exemplo, credito, isso é obrigatório.

Github, qualquer coisa do overflow obrigatório, CodeAlg obrigatório, DocFile obrigatório. Doc não, mas... Sabe, então? Doc libera. E...

Aí, vou passar pra uma outra validação, eu não tenho ele ainda, tô esperando o time de...

que eu resolvi ali, no Light LLM, que é liberar o Jex, o Jex, o Jex, o modelo de classificador também, e aí eu devo pegar o PR inteiro e mandar pro classificador de rítmico também. Aí eu tenho várias camadas aí, até a gente chegar no ponto de... Eu tava travado em LLM, mas cara, aí do nada me vem os blues, aí é foda, velho.

Porque ele é barato, eu consigo botar ele em todo pé, e aí meio que aumentando a curadoria pra gente conseguir liberar.

Mas a ideia é assim, dificilmente a gente vai ficar um bom tempo ainda com Shadowmode aí. Só a marca das labels, pra gente analisar depois as métricas no TASCAM.

Eu vou voltar com toda a base de dados, o Edu vai ajudar, o Filipe também, eu dividi um lote ali do começo do ano. E meio que fazer uma curadoria. Vou pegar o script e vou rodar ele na base de dados de operativa. Ele vai classificar, né? E aí a gente divide em grupo ali e a gente faz uma curadoria manual e depois junta isso aí e vê como é que a gente calibra.

Você vai fazer que nem... Você vai fazer isso daqui, deixa eu te mostrar. Cadê, mano?

E aí pode usar outro que é pedir para o Feibol fazer uma terceira curadoria. Apelou, apelou, apelou, beleza. Pô, cê vai fazer isso aqui, véi, o que é que é isso aqui? Sabe o André Scarpatti? Ele... ele é o maluco bom pra caralho de LLM, que tá no...

fundador da Alpenha. O que é que é isso aqui? Ele pegou todos os vídeos do youtube desde quando o youtube foi lançado, fez um processamento de classificação com com todas as recomendações dos comentários de todos os vídeos do YouTube que criou isso aqui. Isso aqui são vídeos do YouTube, de todo o histórico do YouTube, de técnico, pra você aprender alguma coisa.

Justo. Mas, cara, isso não vai ter plano. E do lado aqui?

Então a gente vê como é que a gente instrumenta esse observability by design. É, vai ter que mudar ali o plan, o build...

Se a gente for dizer pra pessoa, perguntar pra pessoa o que ela quer observar, ela vai dizer que nada. E eu pelo menos diria que nada. Independente da senhoridade. Adorando a senhoridade. Eu quero terminar minha feature, velho. Eu não quero observar porra nenhuma, cara.

Não posso negar. Você tem um ponto forte. Talvez, como é que eu sei que isso daqui quebrou, né? Enfim...

Mas assim, se ela, por exemplo... É, que não vai ser uma PR de emergencial, né, então... Exato. É, então, depende do time... Depende da aplicação também. Depende do contexto do time. Depende da maturidade do time de burlar os regras ali. Se ele quer ir muito rápido, ele vai ter que abrir um bop.

Se ele prefere passar stealth, aí ele não vai abrir um bop. Porque é isso que acontece, a gente tem um canal que é alimentar enquanto o rollback realmente acontece. Se eles trigam o revert, poderia, o jeito mais fácil é ajudar a visibilidade. É que assim, aí a gente tá entrando numa parada mais conceitual, porque um rolê que gerou uma violação.

A gente deveria tratar como um incidente se ele já foi remediado?

Mas eu acho que também não precisa, porque a gente tem restabilidade para recostar mais. Toda vez que alguém faz o reverso lá, a gente tem essa informação. O problema é que aí a gente continua convivendo com... gestão de incidentes descolada do fluxo de desenvolvimento. Porque se a gente abre um balpé automaticamente, eu dou visibilidade para o time de gestão de incidentes de que houve uma instabilidade ali e blá, blá, blá, e a gente reverteu e tal. E ainda não consigo falar de error budget aqui, porque, pô, eu estou sendo binário e tal, mas a gente aproxima a gestão de incidentes do fluxo de desenvolvimento.

Não, isso aí. By princípio, eu... abriria um BOP automaticamente. É que eu acho que a gente só teria que pensar no processo, né? Porque se isso começa a acontecer, né? E realmente o time reverteu, né? Não, eu posso registrar só lixo, né? Por exemplo, um...

Bom, apertei E5 lá talvez, alguma coisa assim, mas o problema é se eu precisar parar o time pra explicar o que aconteceu, às vezes. Não, justo. Talvez nesse momento eu só dou visibilidade. Justo, né? Mas se eu não escalou no que você tá vendo... Tem que precisar abrir uma trash de lá com sala e tudo lá.

É, então aí começou a onenar a pessoa. Sim, uma coisa séria lá vai passar despercebida. Sim.

Tv, que foi a noite?

Aí o time de incidentes não vai conseguir ver. Aí é a merda. Uma coisa é a gestão de incidentes, outra coisa é a gestão de mudanças.

né? Sobre GMood lá, né? Porque eu fiz uma mudança lá do zero da da DR-019, né? Começou a quebrar um monte de coisa no GMood lá, né? Aí eu conversando com ele, né? Mas é que a gente tá pensando agora em mandar esse negócio pra Fintech também, né, a Gmod, então por isso que a gente queria validar algumas coisas, aí eu perguntei, tá, mas que repositório vocês tão querendo fazer, aplicar a Gmod na Fintech? Ah, em todos!

Aí eu falei pra ela assim, olha só, a gente tá no caminho do imposto, eu tô no caminho pelo... Assim, eu quero tirar a aprovação humana do processo aqui, e eu quero mandar o negócio mais rápido. Então a gente precisa rever aí, pra alguns repositórios, alguma aplicação...

Porque ela tem escopo regulado. Regulado, alguma coisa assim, mas esse negócio de, ah, vamos expandir pra todo mundo, a gente tá no caminho inverso. não rolei até, porra, total design de time, assim, mas isso são responsas diferentes que estão em times diferentes, mano, então se a gente fechar uma G-Mood como cancelada porque rolou um revert, o time de gestão de incidentes continua cagando pra isso porque ele simplesmente não tem visibilidade, porque eles não viram o bop.

Tipo, a gente pode rever isso, rever o escopo dos dois times, talvez, valha a pena uma ideia com o Matheus, mas aí eu acho que não tem relação com isso daqui, pensando em como a gente já se organiza hoje. Eu abriria um bop, cara, categoria lá embaixo, texto padrãozão de ó, se bop está sendo aberto porque uma implantação falhou, já triguei o revert dela, no máximo só confirma com o time que deu bom.

não abre nem Thread no canal, e aí porra, você tem qual é o user que implantou o bagulho lá pelo meio do GitHub, que vai lá no PR, no comitter e-mail e tal, você já tem pergunta pro fulano se a aplicação tá de boa. Não, e eu vou até mais. vai abrir o pop lá, tira 5, e a partir disso eles vão fazer uma porrada de automação que eles já fazem pra laçar o cara primeiramente. Eu queria só puxar outro assunto que a gente esqueceu do assunto aqui. A gente despreviou, gente.

Cara, que bom que você puxou isso, porque a gente ia puxar também. É... Então, é o que você comentou no começo da reunião, por isso que eu lembrei de puxar agora. É, eu comentei que se desse tempo a gente ia falar sobre isso também. Puta que pariu! Ah tá, já perdi o meu treino de hoje. Beleza. Eu ia treinar. Eu ia. E tudo que fez. Funcional. Eu ia. Ainda dá tempo em fazer. Faz um raros, velho. Hã? Raros.

conversando é que você sinalizou que para seguir com o ambiente de preview a gente tem algum blocker no momento Apresenta os plugins, os JWT Eu preciso que eles estejam instalados em todo o ambiente É que você tinha comentado, putz, a gente tem uma dependência em foundation e tal e isso é, tecnicamente, agora com o InfoSec Ah, mas...

Ah, mas é que aí... Não, ok, ok, ok Não, eu falei, eu falei rápido Ok, é que... Posso saber onde é que tem a separação da linha aqui Não, não, mas justo justo. Mas assim, acho que o grande ponto é, para conseguir... o nosso problema em prevenir o environment nesse momento é que a gente, para chamadas de internal client, que são apenas internas, a gente precisa bater no Kong e aí o Kong essencialmente olha para...

ah, não está mais ali o desenho. Olha para aquele app.ambiente.creditas.io para o Ingress e o crédito da JWT não está no Ingress. Então, nas duas rumas, ou a gente precisa de um jeito de sobrescrever quem está com o ownership do Ingress, que é o staging takeover, que é essencialmente para isso, mas tem suas limitações, ou a gente deveria conseguir fazer a autenticação dentro do Ingress.

O Creditas já está WT no Ingress para que o teste.app.creditas.project.creditas.io também aceite a autenticação e aí eu não tenha que depender do Kong para isso. Então a gente... E aí, assim, essencialmente a gente não consegue colocar o crédito da JWT dentro do Ingress por design de acoplamento que ele tem hoje com o Kong Gateway, o IPI Gateway lá, o custódio do Kong e tal. E, puta, a Platform Security tava pra priorizar isso, talvez isso ainda não priorizou.

O grande ponto é... Hoje a gente tem um papo com o Alvarelo, com o Zanon.

e tal, com o Matheus Fonseca, cara, eles estão essencialmente falando de descontinuar a estratégia do cristo da JWT completamente e começar um novo modelo de autenticação e autorização. já funcional em março de 2027, consequentemente me parece fazer zero sentido investir no crédito da JWT agora no Ingress.

Não, não nesse sentido, desculpa. O que a gente... Basicamente o que a gente fez aqui foi achar uma solução temporária. É, justo, justo. Entendeu como a gente fala? É, eu consigo resolver isso aí se o núcleo... injetar o que dita, injetar uma variável de preview tudo no parâmetro estólico automaticamente, parâmetro estólico não, no container da app em geral

Aí a maioria das aplicações usam o...

plug-in do Kotlin de autenticação e eu consigo instrumentar lá que se eu tiver em ambiente de desenvolvimento e eu tiver com uma variável perpil, eu desligo a autenticação das aplicações. Logicamente resolve os 90%, deve ter uns 10% de aplicações que daria problema ainda, mas aí...

Ah, isso a gente consegue fazer, cara.

porque é porque isso é isso tem uma outra letra porque a gente tem insistido na questão do preview né porque o nosso ambiente de stage é instável para a gente fazer teste completo de coisas complexas porque a aplicação nunca funciona sozinha funciona com um monte de aplicação aí eu preciso fazer uma

um teste de uma jornada, eu não consigo fazer o teste de uma jornada porque o Risco está em outro momento fazendo o teste, o Long está em outro momento, o Person está em outro momento e cada um está com um PR diferente em stage, que não é o mesmo de produção.

Eu não consigo fazer o teste em... de produto, de ponta a ponta teria como... pode ser alucinação aqui, pode me bater se precisar teria como eu subir um preview Eu tô subindo o preview da API. A API tem dependência de person, dependência de... Ah, eu esqueci o celular. Dependência de Parse ou dependência de Document? Teria como eu subir 3 Preview? O Preview da API, o Preview de Document e o Preview de Parse? Sim, cada um funcionando sozinho.

Não, eu já tirei. Cada um funcionando sozinho, não em conjunto. Mas aí o que tá? Em conjunto a infraestrutura do nosso porto. Isso aí teria uma outra ideia, que o Rafa já deu uma ideia uma vez aí. E aí me xingaram com as pedras? Eu não xinguei, eu não xinguei, tá?

Que era aquela parte do header lá que a gente mandaria, sabe? Pra fazer a... para fazer o roteamento para o Ambient Preview, tinha um negócio assim. Exatamente. Tipo, faz, ah, você tem, sei lá, Persons, faz uma chamada para, para... Na verdade, sei lá, o HomeBFF, o AutofimBFF, que faz uma chamada para o AutofimPI, que faz uma chamada para a Persons, e aí eu estou querendo validar uma nova implementação em Persons destinada para o AutofimPI, então eu vou lá no BFF começar a propagar um hazard de...

channel name e vou passando isso pra frente. E aí quem tiver um channel com aquele nome essencialmente roteia a request pro preview de nome. Que dá mais como feira. Caraca, entendi.

É complexo. Mas funcionaria. Mas seria mais rápido acelerar a parte da autenticação dos avós? Não teria sido porque já estaria pronto, mas enfim. Mas no papel realmente, pesando agora, seria mais rápido ou não?

aquela feature falando, ó, você primeiro vai ter que fazer tal coisa, segundo tal coisa, as dependências são essas, e aí você salva também, salva também o feature previo do PR. Toma lá, faz lá tudo direitinho e se o pé tiver algumas dessas dependências, ele sobe também essas dependências. Justo. Num preju também.

O problema dessa estratégia é essencialmente que, se você depende de autenticação, você vai ter que bater no Kong, que vai te redirecionar para o Tiananmen estável e aí... você só subiu o preço de bolo, ou se você tentar resolver isso via Ingress, você não vai ter o plugin do JWT, e aí você vai tomar um toco de autenticação. Não, tem que ser depois do esquema que ele vai fazer.

Exatamente. Mas aí tem que ter a rota entre as aplicações, né, que não vai ter. Exatamente. Mas de qualquer forma, beleza. Entendi que esse negócio está meio complexo, aí pode ter que liberar variável, mas é... acho que não é uma crítica que a gente tem hoje também.

E assim, o lance de liberar variável ainda depende da adoção do Nitro API. do qual eu tinha mostrado lá, não, que é o rolê do, a gente tá movendo para o server-side, o Pidgits, para aí depois dropar o objeto do tipo ingress e começar a usar o Gateway UI.

O Gator e o Router, né? Isso aí. Mas por que que eu preciso disso pra colocar uma variável de ambiente? Porque é o Gator IPA que tem a capacidade de rotear baseado em header. Ah, não, não, não tô fazendo a parte de header. Ah, não, não. Só de injetar a variável lá pra eu burlar o plugin, por exemplo.

Isso já era outra release pra você essa semana, brother. Porque eu lembro que você era... Eu tô fazendo uma release do Kligitas que injeta isso e faz backport. E a outra é a gente ter uma V0 testável validada com o Kreditas Operator do lance do reverse automatizado.

até quinta-feira desejado, e aí uma vez validado a gente começaria a ir puxar outras aplicações a partir de semana que vem. Cara, mas quinta-feira você vai conseguir mesmo? Quinta eu vou estar fora já. Então assim, eu tenho o Souza de manhã e depois já tenho que ir embora.

Não vale a pena deixar isso aí pra semana que vem? Eu agradeço, só, enfim... É, eu acho que a gente pode deixar pra semana que vem, porque... A provocação é a gente montar... o que seria os próximos passos e ter uma estimativa de esforço quando a gente quiser começar. É urgente, mas não é um incidente. Vai enforcando, né? É, não é um incidente. Vamos falar que até o final da semana, a próxima semana, a gente tem uma versão para poder testar já.

Isso é ótimo, isso. Até porque a gente também tem que conversar... Eu vou ler isso amanhã, cara. Foi mal aí, mas... Ah, isso aqui é uma permissão de download no Datadog. Sabe a API key que tem no zelador? Que eu uso para consultar logs e trace, né? Ele precisa liberar a permissão para fazer runwrap e readj também.

Aritméticos de leitores? Sim. O nosso criado ali no PR no zelador lá, para fazer fit. Tá, não, eu sei, mas é só para você saber. É só liberar.

Você conseguiu entrar na reunião no portfólio? Não. Não? Não fui nenhum dos dois. Ela me mandou uma mensagem aqui, eu fui ver só agora, mas também não consegui entrar, deu conflito com outras reuniões.

Se você entrar lá, vai acontecer o mesmo com a mídia. Não é aquele que estava com o PR da Duda faltando a aprovação?

Não precisa atualizar o seu app? Bom, precisava por causa do Lucius Precisava de... Deixa eu ver se tem atualização Precisava de update, né? Porque a gente fez pelo Lucius Bom, tem que ter uma promoção, né?

inclusive eu acho que o meu cartão não tá funcionando de novo, vou ter que desbloquear o novo, desbloquear ou ativar o novo, né? Ah, eu vou vir aqui... Recebe o novo cartão, certo? Aí só aparece chat e suporte. Ah, é verdade. Eu acho que eu desbloqueei.

Então, aí a Miriam, ela entrou no chat, começou a falar com a pessoa, aí ela disse que no app tem que ter a opção de ativar o seu cartão.

procedimento. Ela diz que é para subir no app e colocar a opção de tirar a carta.

Eu acho que é coincidência eu e ela ter recebido, mas vocês vão dar, ou todo mundo tem que receber agora? Não, é só de renovação automática. É, foi. Ia vencer. É, o Edu comentou esse ano passado que quem tinha, quem tem vencimento em dezembro ia receber mesmo.

Mas era pra ter... Não, mas o fluxo mesmo é pra fazer pelo chat ou deveria ter opção de...? Não sei, eu acho que não.

Depois, apareceria, é tipo, e o teu cartão tá aí, tu vai ser, aparecer antes que o cartão tá ali, né?

Não, assim, eu não costumo ver o app, né?

Depois dá uma olhada amanhã, mas nada o jeito.

E o teu atual, tá funcionando ainda? Testei hoje e não funcionou não. Deu produto inválido, um negócio assim.

Eu passei errado no cartão novo e deu erro, aí eu passei no cartão antigo e deu o mesmo erro.

Mas eu testo amanhã certinho, né? Esquisito. É, porque ele... O pessoal ia bloquear depois que você bloqueasse o outro. Isso, exato. Não deveria ter problema. Tipo, não vai ter uma restrição da bandeira, porque ele não está reconhecido, e aqui a gente não mudou nada.

É. Amanhã eu testo de novo.

Esse negócio do cartão novo era a maior urgência, na época era pra demitir tudo em julho, a gente tá em novembro. Então, a Master já falou que de 15 de novembro não passa. Ah, vai passar, já falaram isso várias vezes. Dessa vez eles não deixaram a gente empurrar mais um pouco pra frente. É exatamente, domingo. Então o cartão que eu recebi vai ter que mandar outro depois? Não, vai ter que mandar outro. Eu achei que era um novo já. Não, dele já vai funcionar. Não, porque o meu é crédito.

É verdade, porque ele não tem trilha. Quando eu abri, eu falei, nossa, já é um novo. Aí eu olhei atrás, tem os dois números nesse? Aí não tinha os dois números. Vai ter que receber outro

e eu acho que é que tem que tem que funcionar né se funcionar é isso, o seu você desbloqueou como? você desbloqueou... tudo certo eu não consegui comprar um biscoito ali meu

É um caso bom, é um caso bom para o PT-Brasil.

É que isso que tá acontecendo comigo pode estar acontecendo com alguém fora que acredita.

É que tem que ser alguém bastante antigo, né, pra vencer em dezembro, agora. O meu cartão é porque ele ia fazer seis anos.

O seu vai vencer quando? Enquanto, normalmente... Ou seja, isso está acontecendo que tem bastante tempo de carga. É porque pode ser alguém que só perdeu né, não necessariamente venceu.

É que esse pessoal daqui, eles conseguem abrir um sistema e ativar, é isso?

Aqui na Acreditas ele abre um sistema e ativa o cartão. Como você abre um sistema? Quando eu falo no chat aqui, eu estou falando com quem? Com uma pessoa. Da Acreditas. Então, ela abre algum sistema nosso e vai lá e ativa o cartão.

Ah é, não é com você, ué.

Não era para cair aqui. Não era nem para eu ter vindo aqui, então. Não, mas como a gente está vendo o negócio da emissão do novo... É que eu achei que tinha relação com o novo, isso. não deveria pelo menos eu testei a gente está conseguindo pelo menos se eu não ver o cartão do zaca, você viu dele? Todo branco. O do zaca é cartão especial, não vale

E até essa época, depois não saiu nem mais nada. A parte que tá perdendo é a parte da ação, né?

Isso deveria ter começado com outras pessoas, né? Se você emitir o meu e der problema, que coisa agora, né?

Quem que é esse grupo aí? Então, é ruim, né?

Se der algum problema pra eles, né? É que bom que eles perceberam que o problema é fora, né? O problema não tá aqui. Ah, tá.

Mas a mastra disse dia 15 e depois dia 15 não vai funcionar o cartão antigo? Não, não vai funcionar. Você não vai poder emitir o novo? Não, eles deram como data all pra possivelmente a gente começar a receber o novo. Por estar rodando cartões ainda na trilha de crédito. Nossa, não estou te pagando muito ainda. Ainda não.

Desde julho já estava ameaçando muito a gente.

O que é isso? Isso aqui é... Tá com o cartão para vencer e recebe o novo, mas não consegue desbloquear. Nossa, tá explodindo. É.

Não sei o que ele faz aqui, ele não deu iluminação, ele tá irritado, mas...

Talvez, não tem chance de o Damir ali ser o cartão novo, então talvez a pessoa se confunda, não sei o que ela disse pra tirar, mas eu coloco lá. É que a pessoa do chat estava instruindo ela falando assim, não, você tem que achar a opção ativar no app.

Eu acho que o Edu consegue ativar por aqui.

Falou Ronaldo, valeu né? Falou e...

perfeito

Caramba, tão te jogando pra lá e pra cá. Tu só quer dormir? Tu só quer dormir? Tu só quer dormir?

É só para manter o contato.

E você viu que o Armando, ele respondeu daquele cancelamento agora no WhatsApp? Só de aqui, né? Sim.

Ele colocou aqui no final, os arquivos, o pessoal tá atuando, só não confirmou a conclusão. Ele misturou os assuntos? Ah, tá.

Ah, ele respondeu. Tá, entendi.

Eu peguei a primeira frase da API de cancelamento e li o final...

E o e-mail, o e-mail não, o e-mail não quer falar nada, né? O que ele mandou.

Não tem resposta, não tem resposta.

Você vai pra lá? Que hotel você tá? É? Lá. Vai pra meia, tá tudo do lado. É, vou... Boto aí. Hoje. Hoje eu tô no Dirico. Em dezembro eu tô no de pobre

Tá bom, pode ser, eu vou, eu só preciso de 5 minutos e vou tentar derrotar o agente aqui se eu, se eu bloquear a máquina e ele para de usar o meu discrevenciário. Deixem o tema lá pra bairro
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
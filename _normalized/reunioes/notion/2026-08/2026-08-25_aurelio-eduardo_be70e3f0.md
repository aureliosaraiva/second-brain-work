---
title: Aurelio / Eduardo
date: 2026-08-25
datetime_madrid: "2026-08-25 13:59"
datetime_brt: "2026-08-25 08:59"
source: notion-meeting-notes
notion_page_id: 3c7ed3be185b819a85a0d6d9be70e3f0
notion_url: "https://app.notion.com/p/3c7ed3be185b819a85a0d6d9be70e3f0"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4499
raw: _raw/reunioes/2026-08-25_aurelio-eduardo/notion-be70e3f0.md
raw_id: reu-2026-08-25-aurelio-eduardo
---

# Aurelio / Eduardo

## Resumo

### Tarefas
- [ ] Comentar com André sobre criar módulo de Rentals dentro do BackOffice em vez de subir aplicação standalone
- [ ] Habilitar suporte a PHP no agente zelador para avaliar o projeto Rentals
- [ ] Falar com Thiago sobre requisitos para adicionar suporte PHP no agente
- [ ] Checar com o time qual versão do componente de assinatura está em uso (v2 ou v3)
- [ ] Preparar screenshots da experiência atual de assinatura para próxima interação ou Monthly Review com Sérgio
### Progresso
- **Criação de repositórios:** Processo foi transferido para Backstage, criando repositórios com todos os metadados necessários
- **Migração .NET:** Equipe está fazendo atualização de .NET Core para .NET Framework módulo a módulo das integrações do Multicálculo usando ferramentas AI-assisted da Microsoft
- **Projeto Rentals:** Iniciado "Rogue Squad" para reescrever aplicação Rentals de PHP para Kotlin usando agentes de IA
	- Tiago foi promovido para Staff Engineer e lidera iniciativa junto com Eron
	- Estratégia: manter MySQL, começar pelo front-end, depois camada intermediária
	- Desafio identificado: back-end é PHP puro, não Laravel, tornando migração mais complexa
	- Objetivo: eliminar dependência crítica de mais de 10 anos e liberar Eron para outras iniciativas
	- Abordagem: prova de conceito em paralelo (uma tarde por semana) antes de tornar público
- **Time de modernização:** Equipe (Marcelinho, Renato) está avançando com autonomia, pouca dependência de liderança
- **Assinatura digital:** Creditas já possui capacidade de assinatura em tela sem sair da experiência (usado em antecipação no app com ClickSign)
	- Recurso existe mas não foi exposto para todos os produtos ainda
	- Componente evoluiu: v1 (por fora) → v2 (iframe) → v3 (botão de assinatura sem token por email)
### Bloqueios
- **Decisão de stack para seguros:** Time ainda não tem prazo definido para migração de .NET para Kotlin, mas precisa começar preparação e treinamento
- **Visão de produto para Home Equity:** Sérgio solicitou visão clara do produto que a equipe quer construir antes de avaliar fornecedores
- **Experiência de assinatura:** Desalinhamento sobre qual versão do componente está sendo usada - necessário validar se já está na v3
- **Cobertura de testes em Rentals:** Projeto PHP não possui cobertura adequada de testes, dificultando validação da migração

## Transcrição

Onde é?
E aí, nossa, tudo bom? Muito bem. Tá certinho, como é que vão as coisas aí? Tudo bem. E aí, não foi correr hoje? Hoje não. Hoje eu só dei uma caminhada. Minha corrida foi desastrosa no domingo, mas eu consegui passar. Acho que foi o pior tempo de 10K que eu fiz na vida.
Mas é um bom sinal para reforçar ali no treino. Ainda tenho 20 para correr esse ano, em outubro, final de outubro. Tem que treinar muito, muito, muito.
Caramba. Você vai correr quantos para o outubro? 20.
Então, eu tinha querido 12 em junho, mas achei que fosse ter conseguido ganhar mais. A ideia é se fosse ser tranquilo agora, né, mas ainda... enfim, vamos ver o que vai rolar. Mas e aí?
semana que vem, então, não esquece disso. Não, mas na semana que vem eu dou conta, vai ser 2km só aqui no trotinho ali pra todo mundo acompanhar. É isso aí, né? E o Orcégio lá na frente, lá chutando as pessoas. Mas esse ano eu vou estar melhor do que no ano passado, ano passado eu tava começando a voltar ainda das coisas respiratórias lá e tava bem...
Mal treinado. Agora, pelo menos...
Pelo menos os cinco eu consigo fazer sem grandes problemas Eu não tô ruim também, mas assim, eu trouxe o cara, eu trouxe o...
o treino de corrida para o Brasil, só por causa do off-site, porque eu não corri nenhum dia aqui.
Muito bom. É, e eu tenho até que ver os detalhes, quando é que a gente sai, porque o website é na segunda-feira, né? Mas a gente vai ter o check-in antes? Eu não lembro se a gente vai fazer o check-in no final do mês. É, check-in nove horas. Na segunda-feira? É, tem no... Tem uma mensagem lá do G, lá no canal do Sousa. Ah, vou dar uma olhada lá, porque esses vídeos... Fala os horários lá de check-in, entrada...
os detalhes lá, tá tudo lá. Boa, porque esses dias eu descobri que eu tava com a maioria dos meus canais importantes silenciados no Slack. E eu não sei o que foi, não sei se foi eu, não sei se foi alguma configuração lá que eu mudei de default e ele aplicou, se foi o Cloud, porque eu...
Eu fiz altas integrações e fiz vários pedidos pro Claudio me ajudar a organizar meus canais lá Então numa dessas o Soso tava... imagina! Cara, tem uma opção do Sleck, o Sleck tá agora tá, mas ele silencia um monte de cara que você não interage Então pode ter sido isso, que a gente só acompanha né, quase não importa a coisa pra lá
Então, o canal é informativo, às vezes, muitas vezes, e raramente a gente manda uma mensagem. Mas agora que eu comecei a recuperar de novo esses canais. Eu queria ver duas coisas contigo, Aurélio. Uma, eu tava conversando com o Zanon também, ele se mostrou favorável, e ele falou pra gente, a gente em princípio ia discutir hoje na...
na nossa reunião lá de tech do comitê lá do Furcano, mas o pessoal tava pedindo pra cancelar porque tá todo mundo na... na Febrabantech, aí eu não sei porque na próxima não vai ter porque a gente vai estar no imperso, né? Então, mas aí eu queria ver contigo.
De novo, a gente estava tendo alguns inconvenientes por conta da nossa restrição de só Distinguisheds que aprovarem a criação de novos repositórios. em insurance especialmente né porque eu só tenho jonathan de princípio e ele saiu de férias e aí a gente precisava criar um novo repositório ali ele ele tava fazendo todo mundo
tem permissão para criar novos repositórios com certeza o ponto é que assim
mensagem, tá? Mas é que a gente removiu a permissão de todo mundo de criar repositório via GitHub, diretamente, e transferiu isso via via Backstage. Porque a gente cria o repositório com todos os metadados necessários, Jardim.
Deixa eu achar a mensagem aqui, deixa eu mandar já. Ah, boa. Ele comentou aqui ó, tranquilo, esse repositório falaram que tem que fazer via backstage e cadastrar para poder criar. E aí Ah tá então ele já tá eu tenho um caminho ali para fazer isso é não coloco isso
a gente vai subir uma nova uma nova versão traduzida de dotnet core para framework e aí acho que cai naquelas barreiras de que a gente tem de subir novas aplicações com stack diferente da Creditas e tal Não, não tá com... A gente tá livre.
Se o projeto não está desatualizado, usando bibliotecas desatualizadas, está dentro dos padrões, está com comando de autenticação, tem uma série de requisitos que são transversais da tecnologia. É bom, vamos ver, porque qual que é a estratégia ali, né? A estratégia ali é a gente fazer a atualização do .NET Core para o .NET Framework.
E aí tem ferramentas de AI Assisted e até não AI Assisted, um mix ali da própria Microsoft para fazer essa tradução, né? E a gente está fazendo módulo a módulo das integrações lá do Multicálculo. E agora acho que vai subir a última. Então, primeiro a gente vai fazer essa atualização do .NET Framework e depois a gente vai começar a travar e as novas aplicações que foram criadas dentro dos seguros vão nascer só em...
em cópia, mas essas que a gente está aproveitando da arquitetura antiga para a nova arquitetura a gente decidiu ainda seguir o caminho um pouco mais... mais curto e rápido aqui por conta da do desafio de prazo não assim mas assim eu já tinha comentado isso com o Jonathan tá assim cara a gente não tem prazo ainda do docnet
É isso que eu falei pra ele, cara. Já vai se antecipando porque, assim, eu preciso que a galera comece a estudar Kotlin pra que a galera comece a se ambientar, né? porque em algum momento a gente vai fazer o corte, né? Vai começar a dar um prazo para o pessoal... o pessoal se adaptar, né? É, eu sou o primeiro da fila. O prazo, eu falei pra ele, cara, já é...
já vai conversando com o pessoal pra galera se mexer, né? Não, eu sou o primeiro da fila pra puxar esse negócio aí, cara, porque assim, acho que não faz o menor sentido. E tanto é, que aí a segunda coisa que eu queria falar contigo, eu comecei ali um Rogue Squad ali, uma aliança rebelde em Rome.
pra gente reescrever a aplicação, eu já comentei com você, né? Mas eu dei o kickoff com o pessoal, a gente vai começar a reescrever, usando agentes, a aplicação lá do Direntals. Tiago com THY Isso, é esse ai Então, é pois é A gente puxou ele pra Staff Engineer de novo
Mudamos ali a gestão e eu coloquei isso como uma missão dele junto do Eron ali pra... Bom, os ganhos são óbvios, né? Primeiro, a gente para de depender do Eron. O Eron para de depender desse projeto, é o único projeto que ele pode atuar hoje na empresa e a empresa para de ter essa dependência de mais de 10 anos que não foi resolvida.
Se ano que vem eles falarem, não, não, vamos abandonar Rentals, eu acho que eu não quero que a experiência seja perdida, então eu quero tirar algum aprendizado dessa iniciativa de reescrita. do harness que a gente colocar lá, né, dos gateways, enfim, das constraints que a gente colocar ali no...
na aplicação, tentar fazer com que isso seja o mais reutilizável possível, até para uma situação de seguros, de repente. A gente consegue avaliar ali desse, de uma...
de uma missão que era, dado um sistema, replicar esse sistema em uma outra stack com uma modernização mínima ali. é mínima não né mas uma modificação de requisitos mínima né tentar fazer qual foi minha ideia lá vamos tentar deixar um eixo fixo e mexer nos demais e mexer em tudo de uma vez
Então, a gente vai continuar com o MySQL, que é o back-end deles. A gente vai começar do front. Pelo que eu entendi, o front e o back já estão bem separados ali por APIs. como a gente reescrever o front aproveitando o mesmo back-end e tentar replicar regras de negócio que já estejam no back-end e a gente já se beneficia delas e tudo mais.
depois a gente vai para essa camada intermediária e depois no fim a gente pensa em trocar de mais ciclopropósticos o que eu esperava que não aconteceu, quando eu perguntei sobre o projeto lá para eles, é que a gente estivesse usando o Laravel para tudo. Mas não, o Laravel, segundo eles, é só no front, nos fronts, eles têm várias aplicações de front, algumas...
outras não, e o back é php puro, então não tem um ordem. Pior ainda! Caramba! Ah não é? Achei que você fosse contar alguma coisa que eu não sabia, você tá dizendo que é pior ainda do que você também esperava Não, não, é pior ainda, porque se fosse lá eu pelo menos tava dentro de um framework, numa estrutura
Exatamente, porque assim, aí se fosse Laravel, a gente podia aproveitar o MVP, o MVP, o MVC do framework. E a gente tinha as definições dos modelos, isso tudo podia ser usado, até o ORM muito provavelmente ia ser bem fácil de traduzir para o ORM do... Sim, era mais fácil de traduzir do Laravel do que para HPPur.
Então, assim, aí entrou um desafio extra no caminho, né, porque a gente... a modelagem do banco de dados provavelmente vai estar uma coisa bem menos normalizada do que seria se tivesse sido feito com o ORM. Mas eu acho que se a gente ganhar esse front, a gente já fez um baita avanço. Daí o back vai ter que ser um pouquinho mais estruturado.
O front que eles vão fazer é a interface externa para parceiros ou é a interface interna do backup? Todas, mas eu também falei sobre isso com eles, falei assim, na interface interna vamos fazer tudo com o mais padrão possível, aí eu sugeri a gente fazer material igual a gente tava fazendo no... Não, é que se for interna a gente tem que usar o...
eles tem que usar o backoffice, eles tem que criar um módulo rental lá e só codar a tela, já tem autenticação, já tem tudo, eles não tem que criar nada, porque assim, existe uma aplicação de backoffice, de rental que que eles estão usando que tá aberta para a internet né e ela tava no radar já para a gente mover ela para dentro do
para dentro, debaixo do Prox ou do BackOffice, mas como eles vão reescrever, se eles vão reescrever essa aplicação, o ideal é que eles reescrevam ela dentro do BackOffice. reaproveitando de um módulo tudo o que já tem ali dentro basicamente é criar um módulozinho e eles só vão codar no módulozinho não tem que subir a aplicação não tem que se preocupar com deploy, não tem que se preocupar com autodidicação, permissionamento, nada né
Você acha que isso vai ser um caminho mais curto do que, de repente, tentar traduzir o front-end que eles têm ali? Lara veio para um front-end independente em React. Enfim, é uma redução drástica de aplicação. Porque o problema é que aí nesse cenário, é que vai cair no ponto de que é...
Vamos subir mais uma aplicação de back-office que a gente, na verdade, está com o objetivo de matar, né? De centralizar dentro do ponto, né? Aí vai cair ali pra mim aprovar. com um monte de coisa fora do padrão também. Aí, porra, mais uma aplicação pra gente subir do zero, né? Com um monte de coisa desestruturada, né?
Então, esse é um ponto que vale a pena talvez criar um módulozinho dentro do processo ali, tá? Isso deveria ser muito mais simples do que subir uma aplicação nova do zero. O bom disso é que a pessoa que está acompanhando ali do ponto de vista gerencial do projeto ali é o...
o André, que estava em Jornal e Tuz, então ele vai ter os caminhos para isso também. Vou comentar com ele, acho que é uma boa ideia. É, e aí o que é externo, beleza, e o que é de usar externo a gente não tem solução completa ainda, né, resolver. É, e aí...
tá vou vou levar isso lá para gente discutir mas é só para compartilhar com você a ideia é isso e a gente vai fazer isso a revelia de produto porque apesar de negócio Daniel Risse saber que a gente vai fazer isso eu falei olha eu tô querendo fazer ele concorda e tal
A pessoa que está liderando o produto ali está bastante cética, a Lia, da gente fazer isso. Então eu falei, vamos pegar, vamos roubar e que seja... é uma tarde por semana e a gente se junta e vamos fazendo isso junto porque eu acho que assim não dá para gente não fazer e é uma vez que a gente tiver o conceito
comprovado e a gente tiver conseguido avançar com pelo menos parte da reescrita aí a gente torna isso público e... tá, mas vamos fazer uma prova de conceito nossa aqui para... comprovar a hipótese que não vai ser difícil de fazer. E se for mais difícil, aí a gente...
escala e tenta ganhar um pouco de apoio para, porque não dá cara, o pessoal tá querendo levar o Eron para outras iniciativas, eu também acho que ele deveria ir para o crescimento dele. Só que a gente tem uma dependência muito forte ali e assim, a gente vai só perpetuar o problema de ter essa aplicação em PHP para outras pessoas.
que vão ter que aprender PHP só para manter essa aplicação, não vai ser o nosso.
Mas as vezes, cara, tirar ele do contexto ali e deixar o time se virar...
porque às vezes existem muitos problemas que são resolvidos silenciosamente por causa que tem uma pessoa que domina muito bem o processo lá. E aí a hora que você tira ela, você começa a ver um monte de problemas que existem no ecossistema, que o time vai ter que se virar pra repriorizar as iniciativas.
Pois é, mas eu acho que se acontecer isso, dado a natureza de Rentals que é, apesar de ser uma aposta, ele é menor dentro do...
proporcionalmente ali com o home equity e tal, eu acho que a gente vai acabar tendo que competir por esses... pela atenção do time, pelos recursos ali. Então eu já queria ter alguma coisa assim... encaminhada para a resolução definitiva e depois, se a gente conseguir chegar a 80, 90% do objetivo, aí é colocar isso na mão da equipe e eu acho que vai ficar muito mais fácil, mas...
Concordo contigo, às vezes puxar o Band-Aid é a melhor solução mesmo, já fiz várias vezes e ninguém nunca morreu por causa disso.
é um bom simulação se a pessoa sair só que a pessoa acredita você acha que o que o nosso agente ali que está fazendo de um janitor o zelador, já renomeei para zelador já. Zelador oficial, beleza. Já virou zelador já. Você acha que o zelador poderia contribuir nesse projeto de alguma maneira para tentar identificar e fazer algumas coisas ali de débito técnico? Certamente esse projeto tem que pegar tempo.
tem um monte sim mas não para não para substituir
de uma stack para outra, e se ele consegue encontrar, por exemplo, ausência de testes ou algum refactor, alguma falha de segurança. biblioteca desatualizada, né? Então, assim, ele vai nesse nível, né? E aí ele vai melhorando o projeto, né? Mas ele não consegue, por exemplo, reescrever módulos inteiros, né?
Mas eu não sei, eu estava pensando aqui, ponderando, se ele eventualmente não poderia, de repente, ser uma ajuda para a gente... portar o negócio do jeito certo, ou se, eventualmente, ele ficar descobrindo tanta coisa errada que tem lá, que talvez isso pudesse impactar no nosso andamento da reescrita.
Eu estou na dúvida qual das duas situações ele proporcionaria, entendeu?
eu falava com o pessoal tenta dar uma rodada nele no projeto e ver qual é o que ele sai de lá se pode ser é só ter que habilitar suporte a php no urgente né e como eu tenho uma eu uso o perrengues ali né aí que eu rodo contêiner com todo todo o código lá para rodar com autonomia né
E aí eu tenho a imagem docker do open-end, com uma especialização em linguagem diferente. Então, por exemplo, eu tenho uma específica para Kotlin, uma para Go, uma para Python. Porque aí eu instalo as dependências necessárias dentro da imagem pra ele rodar, né? Porque se eu rodar seco, né, do lado ali do Warp End, né? A cada PR ele vai tentar instalar todas as dependências do projeto. Tipo PHP e outras coisas assim.
Tem que ter uma imagem pra cada... É, e assim, ele consome coisa pra caramba, faz várias tentativas e erros, né? E não funciona muito bem, né? Então eu acabo querendo uma imagem docker, né? em runtime mesmo ali, tem uma receita pronta com as dependências do PHP, aí eu instalo o PHP na máquina, composo e outras coisas assim, teria que fazer isso.
Então é esse detalhezinho, tá? Você conseguiria fazer isso? Eu falo com o pessoal lá e a gente bota pra rodar nesse repositório e a gente avalia. Porque assim... Cara, se a gente tivesse uma cobertura decente de testes, fazer essa tradução de stack seria muito mais confortável, porque a gente teria os testes para rodar e validar tudo o que foi feito.
encontrar algum corner case que ficou descoberto, alguma coisa assim, mas óbvio que não temos, né? Então, por outro lado... construir, assim, consumir esse débito técnico também requer algum esforço. Então, mas eu acho que vale avaliar na prática qual o cenário que sairia dessa...
dessa frente se puder dar um carinho para pra gente poder habilitar o PHP nele também eu vou falar com o pessoal ali não beleza tiver certinho ali, eu falo com o Thiago ali pra ver o que que precisa boa e a gente dá o suporte do PHP dentro da gente também e no mais, tem alguma coisa que você...
Queria que eu desse uma olhada? Precisa da minha ajuda? Cara, na verdade não. Não tenho nada a... Eu tô olhando pra algumas coisas cruéis de observabilidade né, observabilidade junto ali, o rollback, processo de automação, o gato já tá aí. parceiro né né eles são assim impressionantes a ousadia da e
E eu tenho... eu não tenho estado tão próximo do time ali de modernização ali, né? É, né? Porque o pessoal tá... o pessoal tá avançando bem ali, sabe? O... O Marcelinho, o Renato, cara, eles estão bem alinhados com o que eu venho ali assim de... Que eu já tinha definido, né? Sim. E a galera tá se virando bem, né? Então, quando tem alguma coisa específica, o pessoal me aciona pontualmente, né?
O pessoal tá conseguindo correr com o projeto com autonomia, cara, com relativamente pouca dependência de mim ali, tá? Sim, eu tenho... Talvez eu vareria tempo pra começar a ver alguma coisa de home, né? Eu não sei como é que a gente vai fazer alguma coisa de home aí.
e a gente precisava avançar ou a gente vai olhar para benefício né por enquanto homem tá tá com produto né e a e o Sérgio Deu uma cutucada bem forte na gente, pra gente ter uma visão de produto que a gente quer construir em home. E aí, seguida aí pra trás. O mesmo que ele fez com...
com assinaturas, com documentos. Eu não encontrei dessa vez barreira para a gente propor outro fornecedor. A barreira que foi, foi a seguinte... Tá, mas independente do fornecedor, a gente tá olhando o que que a gente quer, como é que a gente quer essa experiência pra ver se os fornecedores entregam essa experiência ou a gente vai ter que construir o nome.
assinador, o que eu achei meio exagerado, porque o trabalho não é só a assinatura digital em si, é tudo ao redor dela. a retenção dos documentos a retenção de evidências etc etc né não não é isso né eu acho que tá falando só da interface tá da
assinar o processo de assinatura, tá? A gente não pode assinar por... a gente não pode ter solução de assinatura. Eu imaginei que não, eu imaginei que não, é... por conta até da... É, precisa estar auditado na... cara, você já está auditado com o Banco Central, tem legislação, tem uma série de mais, então, é, não dá para recriar a nossa própria. É, mas ele falou, mas ele foi bem claro nisso, falou que a gente deveria avaliar, então, o que, inclusive, o que seria necessário para a gente ter a nossa própria experiência e...
assinatura, tecnologias de assinatura, se fosse o necessário para a gente ter a experiência que a gente quer. Eu até dei uma olhada lá, que assim, tem que ter registro lá no ICP Brasil, tem essa legislação, tudo aqui. tem diferentes níveis de assinatura, então, assim, para a gente fazer uma assinatura com com o valor, né, financeiro e tal, a gente tem que estar no, acho que no...
no segundo nível máximo de segurança de assinatura. E aí tem todo um processo para isso que eu acho que não vale a pena. A questão é que todos os outros fornecedores, pelo menos os que eu estava vendo até agora, eles meio que exigem o token de autenticação...
por fora da experiência e aí é onde eu acho que a coisa fica um pouquinho mais complicada porque embora o documento seja exibido na nossa tela inventido por algum componente do fornecedor, ele precisa sair por fora por esse negócio do token e depois voltar e finalizar a assinatura e essa é a parte que incomoda bastante o Sérgio na experiência Ah, mas a gente já sabe controlar isso já
Já? Já, a gente consegue fazer a assinatura em tela, 100%.
mas eu eu tinha eu tinha essa impressão mas assim eu fui inclusive contestado da nossa experiência atual do dia porque a gente não conseguia ver em tela o que estava acontecendo nos nossos... no processo de assinatura, etc. Então, eu falei... Essa é uma das outras coisas que eu vou pegar ali com o time, falar assim, me dá aqui, vamos ver Vamos gravar uma experiência atual, porque o Sérgio também não tem noção de como é que tá Mas o novo componente não suporta isso, tá?
de assinatura em tela, tá? Mas a questão é que assim, a gente já usa esse modelo de assinatura, tá? O antecipo, por exemplo, é dentro do aplicativo e ele só tem um botão assinar, ele não sai da experiência e usa click sign. A gente usa faz tempo esse tipo de situação, só que isso nunca foi expondido para os outros produtos.
Isso estava só inconsignado lá dentro do aplicativo e a gente está tentando agora pegar isso e levar isso para a AutoEdit e para o modelo fora do aplicativo. Então, tem um desenvolvimento a ser feito ainda. mas o recurso já existe a gente então aí tá eu achava que a gente já tivesse indo por esse caminho integralmente no novo componente de assinaturas então aí que eu comecei eu comecei eu pelo assinatura em
A assinatura com fora, primeiro começou com dois modelos, uma assinatura por fora, a pessoa saía, aí a v2 do componente era a assinatura que a gente renderizava um iframe daquele modelo. click sign, se não me engano acho que é essa a solução atual, e aí a v3 seria a gente apenas disponibilizar um botão de download do contrato e ter um botão de assinatura por conta própria sem que o usuário precise acessar o e-mail dele para pegar token.
A gente já tem, a gente validou juridicamente aí, a gente tem um...
boa com as áreas todas ali assim então então é bom acho que é o menos mal que a gente já tá ali mas eu acho que eu tava achando que a gente tava numa no no na v3 já é eu vou checar com o pessoal e a próxima interação ali do... talvez, não sei se no próximo Monthly Review ou se a gente vai ter uma agenda apartada pra isso a gente vai ter que mostrar onde tá e onde a gente quer chegar
Então... Foi assim. Desculpa. Uns screenshots ali do... de onde a gente tá agora, pra deixar bem tangível ali, bem concreto pro Sérgio. Mas beleza, já deu nosso tempo aqui, eu vou falar com o pessoal lá, fazer então a... A orientação da gente fazer por dentro do backups, transcrição, e pra gente usar o seu agente lá para avaliar.
se vai ajudar a gente a ter mais recursos para a migração ou se a gente vai acabar meio que se distraindo nesse processo. Eu espero que ajude. É, assim, eu particularmente acho difícil ele conseguir ajudar na migração, né? Porque ele trabalha exclusivamente naquele rep, ele consegue aumentar os testes, né? Cobertura, outras coisas, né?
Isso, mas isso eu acho que ajudaria a gente na migração, se a gente tiver, assim, tudo bem que os testes provavelmente não vão ser no nível de regras de negócio, etc. Mas eu acho que assim, ter uma cobertura de testes, ter esse tipo de coisa, ter atualizações de biblioteca, eu acho que são coisas que não vão atrapalhar na migração e talvez ajudem a gente a ter alguns insights que a gente não tem, por estar distante.
uma coisa uma coisa que talvez a aplicação tem um caso das aplicações da quinta e daria para construir uma estrutura dentro do próprio repositório que fizesse teste de contrato das IPAs, e aí pedir por a gente analisar o código da aplicação e aí uma aplicação, uma sub-aplicação dentro do mesmo repositório ele tá constantemente criando teste de contrato, ou seja, apartado.
Porque aí sim, né, se eu construir outra coisa, eu deveria mudar o comportamento e deveria ser o comportamento mesmo. Exato. Nesse nível eu acho que ajudaria, tá? Aumentar o vetor de teste da própria aplicação, não acho que resolveria. É, mas ter esse levantamento das entradas e saídas e as regras de negócio de uma maneira automatizada...
Putz, isso ajudaria bastante na hora da gente refazer o back-end Então assim, se a gente tiver um caminho pra fazer isso automático, deixar ele atuando lá toda noite e ele gerando isso... cara, muito ganho, muito ganho nisso sim, com certeza beleza, então, vou tentar seguir nesse caminho valeu, Kérthar deixou então, valeu, maçã

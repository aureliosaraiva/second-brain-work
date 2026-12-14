---
title: core-component- tech alignment
date: 2026-09-11
datetime_madrid: "2026-09-11 14:17"
datetime_brt: "2026-09-11 09:17"
source: notion-meeting-notes
notion_page_id: 3d8ed3be185b8111a090e0df5b976d8d
notion_url: "https://app.notion.com/p/3d8ed3be185b8111a090e0df5b976d8d"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4074
raw: _raw/reunioes/2026-09-11_core-component-tech-alignment/notion-5b976d8d.md
raw_id: reu-2026-09-11-core-component-tech-alignment
---

# core-component- tech alignment

## Resumo

### Tarefas
- [ ] Subir planilha de organização de times (Maçã e Nalu trabalhando) para espelhar no Backstage e GitHub
- [ ] Implementar espelhamento automático de times do Backstage para GitHub com remoção de permissão manual de criação
- [ ] Nalu: Integrar workflow de consignado com orquestrador (objetivo Q4)
- [ ] Usar Claudinho para consolidar backoffice consignado e remover módulo duplicado
### Progresso
- **Organização de domínios**: Estrutura definida com 3 categorias - core (diferencial Creditas), suporte (necessário mas não diferencial) e genérico/commodity
- **Inventário de aplicações**: 535 aplicações em produção, 55 experimentais, 236 repositórios marcados para descontinuação
- **Mapeamento de aplicações**: Cada aplicação pertence a um único domínio e sistema; mapeamento 80% completo usando análise automatizada
- **Exceções arquiteturais**: BackOffice, Customer Journey e Customer Journey Web identificados como monorepos que atendem múltiplos domínios
- **Separação domínios vs times**: Decidido que estrutura de domínios não seguirá estrutura organizacional de times para evitar refatorações frequentes
- **Plano de redução**: \~100 aplicações podem ser descontinuadas com migração AutoACT e Seguros; AutoExt eliminará aplicações menores
- **Consignado**: Plataforma está 60-70% alinhada com nova arquitetura, usando PESA e Loan Application
- **Backstage**: Acesso via SSO configurado; permite login via G Suite
### Bloqueios
- **Governança diária**: Não há controle automatizado para garantir que aplicações respeitem limites de domínio no dia a dia; depende de maturidade dos times
- **Escalação de conflitos**: Decisões arquiteturais contestadas devem escalar para liderança sênior (Aurelio, Zanon, Edu)
- **Alinhamento com negócio**: Difícil propagar entendimento de domínios para todas as camadas; áreas de negócio tendem a pensar em estrutura organizacional atual, não em domínios técnicos globais
- **Foco curto vs longo prazo**: Definir quais "batalhas" vale a pena travar - detalhes de implementação podem ser tolerados se respeitarem limites de contexto estabelecidos
- **CodeOwner em exceções**: BackOffice e outras estruturas especiais precisam tratamento diferenciado (1% dos problemas)

## Transcrição

Bom, dá um minutinho que eu vou pegar o arco aí.
E é isso aí pessoal.
Beleza, vocês já chegaram a ver essa página, mandei lá no canal, se vocês chegaram a ver o documento da DR de organização, mas isso aqui nada mais era que uma estrutura de organização de domínios, tá, acredita-se. Então, basicamente, aqui a gente tem o domínio core, aquilo que é diferencial da Creditas, suporte, ou seja, é necessário, mas não é o diferencial nosso.
E tem genérico commodity que poderia ser substituído por um sábio, qualquer coisa que dá no mesmo. Então, aqui é mais a decisão interna nossa. Aí eu tenho os domínios, e cada domínio tem organização de sistemas. Então, vou pegar aqui o domínio de Blink.
bem que eu tenho três sistemas em si, account, cards e core, e aí dentro dela eu tenho as aplicações que estão dentro de cada contexto. O mapeamento pode não estar 100% fiel aqui ainda, eu tive que usar o cloud para analisar 800 aplicações e tentar inferir em várias questões qual seria o melhor domínio para encaixar ela.
Então, tem algumas divergências aí, tá? Mas, um ponto aqui interessante é ver essa analisação de quais aplicações, né, elas são consideradas depreciadas, tá? Ou seja... Tecnicamente, essas aplicações estão em produção, ou seja, tudo o que está aqui está em produção. Quando a aplicação sai, ela é apagada no infraestrutura, o diretório é arquivado, ela simplesmente não entra na contagem.
Então, quando é depreciado aqui, significa que ela tem produção, mas que essa aplicação ela deveria ser descontinuada o mais breve possível, né? A estratégia deveria ser evoluir o mínimo possível, né, e... E só faça manutenção se realmente precisar delas, ou deveria ter alguma estratégia para deixar continuar essa aplicação aqui.
Tá bom?
Então aqui a gente tem a organização, então hoje, se eu remover os ruídos de coisas que não são aplicações, eu tenho 535 aplicações que estão em produção, 55 experimental, 236... Aqui, no caso, repositórios que deveriam ser descontinuados, tá? Então, esse é o número de repositórios que a gente tem na credite. Aí, então, vou ligar aqui. Isso aqui, ele é só para remover os ruídos de aplicações que realmente estão no núcleo e aplicações front-end desenvolvidas, né?
Porque, senão, eu começo a menstruar com um monte de coisa do tipo, ah, a DevExperience é o repositório de documentação, o repositório de SQL, isso não é aplicação, sabe? Isso é apenas um repositório de informação. para compartilhar, centralizar alguma coisa.
Essa é a organização dos domínios, ou seja, uma aplicação pertence a um único domínio e pertence a um único sistema. Então, assim, uma aplicação que ela está aqui, por exemplo, Benefits de Phenopsis Adapter, ela está dentro desse domínio. Ela não pode estar dentro de nenhum outro domínio. Ou seja, ela deveria fazer. Então, se ela está fazendo alguma coisa que é escopo de outra aplicação, a gente já deveria pensar nisso em como que a gente separa essa aplicação ou está num contexto errado.
Então, esse é um ponto importante para analisar aqui quando a gente estiver avançando com algumas aplicações e tal. A gente tem algumas exceções aqui, que são ferramentas como, por exemplo, eu tenho o BackOffice. É um monohapple com múltiplas aplicações front-end, então não dá pra encaixar um módulozinho em cada um, tanto é que ele entra, se eu não me engano, ele entra aqui em fall-dash como uma estrutura de backoffice.
Aí a gente também tem o outro monorepo, que é o Customer Journey, e o de Customer Journey Web. Ou seja, que isso é um monorepo, que teoricamente tem um módulo de interface que atende vários domínios diferentes. Então, tem algumas exceções aqui. do projeto. Mas quando a gente está falando de aplicações de back-end, no geral, elas deveriam respeitar os limites dos domínios. Falou!
O Bink na verdade entra aqui, seria o Carlos aqui, ele entra dentro de Bink, só que aí está, o ponto aqui é assim, a gente tem algumas coisas que são relacionadas a Bink, ou seja, toda a integração Capomelo, do Catcard e tudo mais, isso é um domínio à parte.
Agora, o que diz respeito à originação de cartão de crédito ali, isso deveria estar na camada de Product Loan Modern. Porque isso aí sim é o corda acreditando, ou seja, estou pegando aquela solução, conectando com os produtos de alto. Agora, o que eu tenho por baixo pra integrar com o cartão funciona? Isso deveria ser o commodity no caso da camada de pink, né? Então, é esse o ponto que talvez a gente tenha que separar aqui, tá?
Sim. Sim, sim. A gente só não tem vida etária, a gente não tem nada, né?
Não, não é RT, é Polo. Os domínios vão seguir uma direção, a estrutura de time vai seguir outra. não vai seguir a estrutura do domínio. Por quê? Porque daqui a seis meses os times vão mudar de novo e aí eu teria que mudar a arquitetura de novo, sabe? E isso tem acontecido com bastante frequência, acredito, ao longo dos anos aí, né? A gente tenta amarrar a modelagem com a estrutura organizacional e isso sempre dá problema.
Aí a gente acaba gerando uma zona malínea, tipo BSP traça o contract. Por que que é BSP? Porque ele tinha o nome de uma drive chamada BSP, sabe? Aí tem Benefit. Aí eu tenho lá Benefit e um monte de coisa. Só que Benefit tem um monte de coisa. Tem Payroll, tem cartão, tem qualquer coisa ali que eu posso chamar de Benefit.
Aí fica umas anomalias, né? Então, esse é o maior problema aí, a gente acaba associando BU, né, ou as vezes o nome dos quests, como TRUST. Há o nome das aplicações, há o nome dos contextos, por causa da estrutura organizacional. Então, eu preferi seguir caminhos diferentes e não associar diretamente as chaves.
Então, a gente não tem aqui ainda, não tem a estrutura de cordial, a cordial eu vou subir uma outra logo logo aí, que a gente deve conseguir fazer, amarrar. amarrar uma planilha que o Maçã e a Nalu estão fazendo lá de organização de times, ou seja, qual que é a Strive, qual que é o Squad, quem que é a pessoa, quem que é o username do GitHub, qual que é o email acreditor, e aí com base nessa planilha a gente vai espelhar isso no backstage.
e não só espelhar no Backstage, a gente vai espelhar isso no GitHub. Então, a gente vai tirar a permissão das pessoas de criar times no GitHub, e sempre vai ser um espelho do time, vai ser criado automaticamente, e a aplicação vai estar associada ao time que foi criado no Backstage e vai ter também um time no CodeAwner também naquela aplicação.
Ou seja, se aquela aplicação ela tá com o code ALDI errado, com a referência errada de time, ninguém vai ter permissão para poder aprovar a PE. Então vai ter que resolver essa estrutura antes de alguém conseguir mexer naquela aplicação. Meio que a gente vai forçar com que as aplicações tenham um owner correto, né? Porque hoje é meio que fica aberto, né? Como a estrutura da organização está separada do GitHub, a galera cria de forma diferente e vira uma vacância.
Então, vai ser sempre associado, sempre, a um square de uma aplicação.
Uhum.
É, não, a gente vai ter que ver outras estruturas, por exemplo, o backoffice também, tem ali a estrutura de codeoutlet por pacote, tem algumas exceções aqui, mas essas exceções representam 1% dos problemas que a gente tem de codeoutlet.
É, eu tinha que ter algumas outras ideias depois aí que dava pra pegar essa minha planilha e automaticamente criar os times no Slack, né? Então dá pra associar os times com os usuários e sempre ter vinculado automaticamente, né? É uma ideia aí, né? Porque, por exemplo, dá pra abrir um PR, eu olho quem é o time e eu consigo marcar o time inteiro de uma vez.
Valeu!
Cara, pergunta difícil essa aí, porque não tem... teoricamente não tem muito o que fazer no dia-a-dia, tá? Cara, vai ter que ter uma demanda e vai ter que pensar... pensar exatamente quando fazer. O ponto aqui é o seguinte, novas aplicações ficam mais fáceis, ou seja, uma aplicação única ela vai se encaixar. Agora eu tenho uma aplicação XPTEL aqui e ela está dentro do domínio, então a pessoa que é a owner daquele domínio, como por exemplo o OneApplication,
O time que é um Domination, ele sabe que isso ali pertence ao domínio. E cabe a ele garantir que a aplicação não faça coisas do domínio dela para... quer dizer, em base, em preventações de outros domínios dentro de uma application, cabe ao alvo daquela aplicação, sabe, não tem muito que controlar no dia-a-dia, isso vai depender dos times mesmo, da maturidade de cada um.
no momento que está um pouco mais difícil. Depois quando a gente começa a fornelar as aplicações, né, tipo plataforma, ou seja, aqui é a plataforma de originação, aqui é a plataforma de parcel, aqui é asset, as pessoas meio que vão seguindo o ritmo das estruturas, dificilmente ela vai colocar alguma coisa de parcel dentro de asset, sabe?
Porque naturalmente o... Tá tudo modularizado já, né? Agora, como a gente tem uma série de bagunça, né? Naturalmente, as pessoas... Ah, bota mais um campo ali. E ela nem pensa.
Cara, ou confesso que eu não sei responder, eu acho que cabe a liderança mais sênior de cada time ter esse ownership aí do que cabe e o que não cabe dentro de cada lugar e questionar. E se não concordar e achar ainda que tá certo, aí eu acho que tem que escalar, sabe? Então nesse caso aqui, vai escalar pra quem? Vai escalar pra mim.
Porque, assim, no final do dia, o owner dessa arquitetura sou eu. Aqui, tá eu, o Zanon aí, né, e o Edu, né, também. Cara, a ideia é escalar pra... para entender se a gente precisa rediscutir ou repetir o que está sendo feito.
É assim cara, é difícil não ter como controlar né, quanto mais aplicações a gente tem mais difícil é. Por isso que eu estou tentando reduzir o número de aplicações e aí a gente tem aqui tipo, cara, 145 aplicações que deveriam ser descontinuadas né. Praticamente, eu diria que umas 100 delas dá pra ser descontrolada com a migração de AutoACT. E seguros. Seguros? Mato umas 80, talvez?
E AutoExt mata mais um monte de aplicações pequenas lá que estão em volta do Existim. Sabe? E aí vai sobrar uma outra parte aqui que é Home. Home tem um monte de aplicação também aqui. pequenos. Então, quando a gente começa a funilar e ter um ecossistema mais enxuto, com domínios mais claros, fica mais difícil de a gente ficar em plena discussão se faz sentido ou não faz sentido nessa...
Fazer o que eu digo de vida, sabe? Do dia a dia.
Sim, isso é legal. Aumenta bastante a velocidade. Tem outro problema? Claro, tem outro problema. Se eu derrubar uma aplicação, eu impacto vários produtos de uma vez só. Mas isso, cara, a gente tem que resolver o problema de resiliência, resolver o processo, coisas assim. Não é... Eu não vou criar três aplicações para resolver uma deficiência minha de ter que... Porque eu não sei escalar uma aplicação. Cara, resolve o problema, escala a aplicação.
A nossa volumetria é ridiculamente baixa, não é alta, a gente não tem alto volume.
Tem ontem, né?
Não, de dar V1 dá V2, quer dizer, dar V0 é V1.
Nesse caso é o salário ainda, a VTS não entra como uma garantia, ele entra como um adicional na parte de salário, mas no final do dia é só o salário.
Acendi com o lateral mesmo, deveria estar aqui, tá? tem aqui veículo, se não me engano aqui, é, tem algumas outras coisas de possession, registro, né, e tem que organizar um pouquinho melhor aqui, tá, mas... Isso faz parte do domínio do Collateral Maneuvering.
Uhum.
Não, sim, sim. O difícil é para outro negócio compreender a linha de arquiteturas aqui, de organização do domínio, porque eles vão sempre tentar ver. Ah, beleza, mas o nome da minha área se chama Collection, o nome da minha área se chama, sei lá, Finops.
Mas é assim, por que eu não tenho um domínio com o nome da minha área? Mas aí a gente fala, cara, a sua área já se chamou STX, sua área já se chamou Relax, sua área já se chamou Customer Experience, depois de um tempo, agora se chama FinOps, depois anteriormente tudo se chamava Service, né?
Então assim, o que eu entendo é que a camada de liderança a gente consegue manter um nível de conversa aqui. Quando a gente tentar propagar isso para todas as camadas é um pouco mais difícil, tá? e tentar capturar da camada de negócio, o que eles enxergam de domínio nesses sistemas para poder replicar aqui, eles vão sempre olhar, experiência própria, eles vão sempre olhar do momento que eles estão agora, eles não vão olhar, por exemplo, puta, o domínio que eu acho que deveria ter aqui, ele realmente faz parte da Creditors em um âmbito mais global?
Não, eles vão olhar naquele momento, né? Eu acho que tem que ter uma área X, porque aqui eu trabalho com isso. Então, abrir para discutir com o negócio... ser um pouco mais complexo. Então a gente tem que meio que conversar na área de produto e engenharia aqui no dia a dia, tá? Mas assim, cara, a liderança, tipo, Analu, Maçanga, os managers e ZL, todo mundo deveria estar bem alinhado em garantir que isso tá ok, tá?
Aqui a gente não tá falando coisas desconhecidas pra eles, todos eles deveriam ter noção disso, né?
Uhum.
É, o longo prazo vai cair, mas aí que tá, se a gente delimita alguns contextos de algumas formas, as coisas andam sem se preocupar muito com o longo prazo. Então, por exemplo, cara, a gente já sabe, vou pegar o orquestrador, tá, como exemplo. O orquestrador, a gente já tem uma base dele, a base dele é amarrada a um application, tá.
A base dele é baseada em três tipos de tarefas, tipo back-office, custom e automatic. Temos qual que é a forma dele de comunicação, a forma dele de chegada nas etapas de log application. Ou seja, cara, está estruturado. Agora, se o time vai fazer um workflow macarrônico ali dentro do coisa, isso não dá para controlar.
Isso aí é um macarrônico de negócio, então esse é o ponto do longo prazo que a gente tem que garantir. Como é que os pilares da orquestração funcionem no médio e longo prazo. Agora, como eles funcionam no micro, tipo o Zoflow, isso é uma visão de agora, mas não é uma visão do QSMA, o QSMA vai mudar.
No mês seguinte pode mudar, então a gente pode fazer um workflow bonitinho, bacana ali assim, que é fácil de dar manutenção, ou a gente pode fazer um workflow que é complexo e de dar manutenção, mas eu ainda sigo as premissas das bases que eu estabeleci.
O que pra mim sairia fora da rota? Cara, o orquestrador precisa bater agora na EPI XPTO ali pra tomar uma decisão. e não que seja um aplicativo. Cara, isso é um desvio de rota. Isso a gente não deveria permitir, sabe? Então, é mais nesse sentido que a gente deveria organizar, estruturar e não se apegar tanto aos detalhes de implementação, porque isso vai mudar.
Tipo, ah, tem um vídeo ali de... pegar o exemplo agora do front-end, tá? Cara, o widget de tela de resumo é uma gambeta do caramba, assim, junto com o contract. tá? Preciso me apegar a ela? Cara, talvez não. É que tá, pode ser um monte de dífila dentro, porque daqui a pouco a gente vai criar outro componente mais pra frente e isso é só uma pecinha conectada à interface.
Então, eu não preciso tanto me apegar... Putz, não estamos fazendo da melhor forma sustentável. Ok. Agora, vou pegar a tela de resumo e vou colocar dentro de biometria. Cara, não, eu tô misturando já o contexto, aí sim eu já tô, isso eu não deveria ter investido no curto prazo, né. Agora se eu vou meter um monte de isso dentro do código do componente do widget, pra fazer funcionar, se vai ser três experiências diferentes pra cada produto, se vai ser experiência diferente pra cada perfil de cliente, né, tanto faz, eu tô dentro do contexto e deixo o macarrão ali pra ler dele, né.
Então, pegaram a ideia, mais ou menos, de quanto a gente deveria se preocupar no curto prazo, que as coisas estão andando de uma direção que a gente não concorda muito, versus o que eu deveria estar focando no médio ou longo prazo. Até mesmo política, cara, até mesmo política, cara, acho política. Cara, tem política que eu mando dar, tem política que eu consulto dados diretamente da IPA via DriveCollector, né? Cara, tanto faz de onde tá vindo isso.
Valeu.
Não, velho, eu acho que é assim, mas é... puta, é só pra gente... na verdade é assim, tem que escolher as batalhas, sabe, então, coisa muito pequena, cara, que tá desviando a rota, tá tudo bem, deixa seguir. E é isso, né? Acho que tem que cobrir a briga onde realmente vai distorcer o negócio, né? Tipo, orquestrador bater direto lá no Bacenalfe pra perguntar se poderia ou não seguir com a proposta. Cara, isso é inadmissível, não deveria ter, né?
E ai, no mais, o dia a dia como é que estão ai? Como é que vocês estão? Boa noite!
É, eu nem sabia que tinha esse console pra mim, só tinha o STB.
Fim.
O que que a gente tá botando mais lá?
Ah, tá. É que os outros produtos não usam. É que os outros... Não, não, não usa. Quem usa, talvez, é consignado só que usa, tá?
É, mas assim, é só consignar, quem usa esse endpoint aí, esse Depth aí, né, é só consignar e auto-hack de novo, o restante não usa. Ah, minto, minto, minto, minto, minto. Talvez o Auto-Wikit antigo esteja utilizado, por causa que eles têm que fazer a integração com o contract lá e precisa agora dar lá para atualizar.
Tá, olha, tá bom, tá bom, deixa assim.
Eu já falei algumas vezes, é melhor uma bagunça centralizada do que uma bagunça distribuída.
É que nem, por exemplo, o BackOffice, cara. O BackOffice é uma bagunça, sabe? Por mais que a gente tente ali cada módulozinho fazer reaproveitamento e ter os módulos, cara, no final todo mundo cria uma bagunça dentro do seu próprio módulo, né? Só que é melhor estar centralizado num monorepo ainda.
do que palhado em vários locais, porque agora com a IA eu posso pedir pra ele ver tudo que tem de similaridade em cada um e pedir pra componentizar o... o que está duplicado. Eu já fiz estes testes há um tempo atrás e funcionam muito bem.
O que eles estão fazendo é viar uma apliquista, né?
ou eles estão usando aquele de ponte gambeta que a gente fez em contract pra conseguir nada.
Cara, isso tá com a Nalu, tá? A Nalu já tinha levantado esse ponto aí e ela tinha colocado como objetivo pra Q4, tá? o Q4 é se integrar ao orquestrador, remover a parte do orquestrador. Não está a nível, então, de componente. O componente é de widget, o componente é de XPTO aqui dentro. Mas um ponto que estava ali no radar dela para Q4 planejado era fazer com que o workflow de consignado fosse gerenciado pelo orquestrador que dá o application.
De certa forma, a plataforma lá tá bem caminhada pra fazer isso, ela tá companhiaizada, tá usando o PESA, tá usando, cara, tudo certinho, tá usando o Loan Application, por mais que ela replica alguns dados, tipo, internamente, depois só repassa, às vezes, né, mas no final do dia tá um pouco mais fácil de...
de gerenciar, tá? Mas isso tá com a Nalu, tá? E esse tá no radar dela.
Não puxar, mas eu acho que na verdade assim, quem vai puxar vai ser consignado, tá, novo. E eles é que vão abrir uma demanda com vocês, e aí vocês devem estar sendo envolvidos aí pra repensar como vai funcionar o workflow, ajudar na manutenção. atenção, né, como é que eles vão lá fazer uma inerção, se criando um workload consignado, entender os use cases, aí sim, tá? Mas por enquanto não precisa fazer nada não, tá?
Renato, nesse ponto. Ou assim, se for pra gastar energia, eu gastaria energia pra vacinar aquele ponto e derrubo, né? E isso é mais crítico que consignado. Consignado, cara, por mais que ele não tá na nova arquitetura completamente, ele tá de certa forma, eu diria que ele tá uns 60, 70% aí, muito bem encaminhado, né?
É, tem esse, tem esse jeito mais complexo, né, que é o orquestrador, não é tão simples, né?
O que você acha?
Eu queria instalá-lo no meu radar em algum momento aqui, vou usar o Claudinho aí pra pegar o backoffice consignado e destruir ele, né? Tá lá dentro do MyCrossPlatform, tem um módulozinho, só que ele tem só a própria ficha e a própria tela de busca, só que a gente já fez, a ficha de AutoX está completa com todas as informações, já tem busca também com todas as informações.
Então, assim, eu não preciso mais daquele módulo, né? Talvez eu precise só de um pedacinho extra ali, que é informações da empresa, o que vem da data prévia e coisas assim, sabe? Assim, de resto, eu tenho informação de contrato, eu tenho... é tudo, já tenho tudo ali, já.
É isso aí!
Entendeu? Então assim, dá pra trazer eles pra cá e porque assim... Cara, trazer eles pra cá o quanto antes é bom, tá? Por quê? Porque eles usam muito. Então, assim, se tiver qualquer problema ali, ah, o problema é o carregamento de dados de peças. Pra algum edge case bizarro lá. Cara, eles vão ser os primeiros a pegar isso rápido, por quê? Porque eles estão usando peças de dois e bop na hora.
E vários outros dados também de formação também, né? É um bom uso hoje também, né?
Tecnicamente, todo mundo tem acesso. Não existe restrição de quem tem acesso. Tem o login SSO na frente e depois dentro do Backstage tem a opção de logar e a opção de não logar. Só que logar dá pra ter algumas informações, não tudo, mas a pessoa consegue logar via G Suite, não via GitHub.
E dentro do backstage, tá?
Cara, por mim poderia ser só o developer, poderia ser mais simples, poderia ser o próprio patch do teste alimentando uma página dele, o próprio repositório, comitando, com resultado em barra de dólar.
Isso, o próprio aposentado fez isso.
Então, é que você consegue organizar isso aí com o ProPlaner, ou seja, se você tiver um workflow, você pode criar um workflow para rodar um pressure test no GitHub, tá? E aí você cria ele e fala pra ele escrever isso na pasta docs, tipo um report and special test, né? E aí você pode organizar ali, olha, uma pastinha da data x e uma pastinha da data y, tá?
E aí, você vai criar um markdown ali, você também pode criar um índice no arquivo minkadocs, e fazer com que o próprio workflow faça a commit na master já. E isso aí, cara, já vai automaticamente já pro developer, independente se esse negócio tem acesso ou não, mas todo mundo tem acesso pra visualizar.
Então, pelo menos, já está lá. Aí depois é um outro esquema que é publicação para... se eu quiser liberar isso para outras áreas, né? Poderia isso aí, tá? O workflow do...
o OpenAI, OpenPI, ele tem um processo ali que ele consegue fazer o commission na master.
Quando ele roda lá a geração do JS ou MPI, ele consegue já comentar isso automaticamente.
Quer iniciar o mistério de vovó lá?
Não sei, talvez se desbarrem em vários caminhos, talvez seja melhor eu morar aqui.
Beleza?
Valeu, gente!

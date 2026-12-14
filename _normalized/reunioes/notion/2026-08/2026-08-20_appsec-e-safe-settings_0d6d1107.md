---
title: Appsec e safe-settings
date: 2026-08-20
datetime_madrid: "2026-08-20 22:29"
datetime_brt: "2026-08-20 17:29"
source: notion-meeting-notes
notion_page_id: 3c2ed3be185b81fb8c8bea030d6d1107
notion_url: "https://app.notion.com/p/3c2ed3be185b81fb8c8bea030d6d1107"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 6203
raw: _raw/reunioes/2026-08-20_appsec-e-safe-settings/notion-0d6d1107.md
raw_id: reu-2026-08-20-appsec-e-safe-settings
---

# Appsec e safe-settings

## Resumo

### Tarefas
- [ ] Investigar histórico do Semgrep no audit log para entender quando e como o bloqueio estava configurado anteriormente
- [ ] Testar Safe Settings em repositório de staging antes de aplicar para toda organização usando custom properties
- [ ] Validar comportamento do Semgrep com Merge Queue nos repositórios que utilizam essa funcionalidade
- [ ] Questionar equipe do Semgrep sobre configurações de bloqueio via plataforma
- [ ] Analisar interação de pull requests antigos para verificar se bloqueio impedia merge ou se desenvolvedores abandonaram por causa do alerta
- [ ] Rafa: Trabalhar no split do arquivo e pensar em regras de code style
### Progresso
- **Safe Settings implementado**: Está rodando há cerca de duas semanas em modo evaluate, sincronizando configurações em menos de 2 minutos
- **Rule sets configurados**: PR com enforcement em modo evaluate já tem duas aprovações, pronto para merge
- **Bypass configurado para automações**: Lista de bypass inclui GitHub Apps (Developer Hub, RoboBank) e grupo User Automation para bots que precisam fazer commits diretos
- **Developer Hub**: Agora é obrigatório para criação de repositórios e templates, com review do time de Foundation e Technical Leadership
- **Múltiplas GitHub Apps para rate limit**: Developer Hub usa várias apps para contornar limite de API ao escanear 3k repositórios
- **Aurélio teve 903 bypasses**: Resultado de scripts de atualização de catálogo rodados recentemente
### Bloqueios
- **Dúvida sobre funcionamento anterior do Semgrep**: Equipe não tem certeza se o bloqueio de vulnerabilidades críticas estava realmente funcionando antes do Safe Settings
	- Testes antigos mostravam bloqueio, mas pode ter sido apenas alerta visual que desenvolvedores optaram por resolver
	- Não foi encontrado histórico de rule sets do Semgrep nos últimos 180 dias do audit log
	- Possibilidade de que Semgrep criasse proteção via outro mecanismo que não rule sets
- **GitHub não diferencia check não executado vs check falhado**: Ambos bloqueiam merge, causando problemas com automações e commits com skip CI
- **Risco de downtime**: Se Semgrep ou GitHub Actions ficarem offline, desenvolvedores não conseguem fazer merge
- **Lista de bypass precisa ser consistente**: Mesmos usuários/apps precisam estar em todos os rule sets, senão verificações falham
- **Merge Queue**: Incerteza sobre como Semgrep se comporta com Merge Queue - se roda novamente ou reaproveita check do PR

## Transcrição

Olá, bom tarde. Oi, Roberta. Tudo bom?
Tudo bem, e você? Tudo bem. Estamos aqui mais um dia para falar de segurança. Mais um dia, é isso. Chegamos com tudo aí, causando. Tem razão.
A Eurélia aproveitando o você tá aí a perguntar para ti a respeito aí você chegou a perguntar do robô não ainda não eu tava lendo ali Boa tarde pessoal. Primeiro obrigada pela avaliação na Aurélio aí eu vi que vocês já aprovaram já já mandaram até um outro comente antes.
Só que daí teve um que você colocou um grupo que é a Automation, ai esqueci o nome. Usei Automation. Usei Automation, isso. Aí eu vi que dentro desse grupo tá o RoboBank App. é será que não daria para remover a linha que a gente já tinha de integração com o robô bem que fácil.
um grupo né então que também fique duplicado não não é duplicado não tá existe um aplicativo tá existe um aplicativo chamado robô mac fácil e existe um usuário chamado banco fácil o aplicativo eles não conseguem entrar a gente não consegue adicionar aplicativo dentro de grupos do github né eles são
ou, sei lá, onipresente, digamos assim, né? É isso que é, assim, só a diferença ali. Entendi. E aí, Rafa? E aí, Rafa? Então são os dois edis mesmo né? São, são. Aqui é um aplicativo do Banco Fácil e outro é um usuário do Banco Fácil, né? É que aí também existe, porque que existe o grupo ali, né? User Automation, né?
É porque a gente não consegue liberar permissão para um usuário específico fazer bypass, não existe esse recurso ali, né? Então a gente só consegue liberar times, né? E aí a gente tem que criar um time, User Automation, botar o Rebooban fácil dentro, que é um usuário, digamos assim, humano, fake, né?
para poder liberar a liderança. Boa. Boa. Boa. Valeu, diferente.
E aqueles outros lá do Backstage, Developer Hub, eles são pra outras atravessas? Mais ou menos, é... Tipo, o GitHub tem um problema, que é você tem um rate limit na API REST e cara, a gente bate porque a gente tem 3k repo e aí o developer hub... escaneia todos os raps da organização de tempos em tempos e quando ele faz isso ele bate o hit limit. A gente tem mais de uma GitHub app para poder ficar fazendo...
switch do rate limit, e aí a gente dobra o rate limit, aumenta o rate limit, porque o rate limit é por app então se você tem duas apps em uma instalação, em uma... A aplicação só você, se você consegue usar as duas, você soma o rate limit das duas. É por isso que a gente tem algumas apps para o Developer Hub.
é maravilha agora em sentido e aí ah porque que eu tinha comentado que valeria ter sessão para ele pelo menos inicialmente assim cara A GitHub app do Developer Hub só é usada pelo Developer Hub, então não tem outras pessoas, não tem CI, não tem outras pessoas que têm acesso e tal. E hoje...
o único fluxo de iteração dele de escrita, em GitHub, é quando ele vai criar um repositório porque agora as pessoas não podem mais criar repositório manualmente Elas não podem mais criar template manualmente, elas não podem mais fazer nada no videojogo manualmente Elas tem que ir lá no Developer Hub e publicar o template nelas, se elas quiserem que elas sejam... Que aí, tipo, hoje, essencialmente, o time de Foundation e Technical Leadership...
Só que olha pra lá, é o Aurélio e o Edu, mas enfim... Tecnical Leadership no geral são reviewers de novos templates, e aí com isso a gente consegue ter alguma porta de entrada, tipo, não é mais várzea de, ah, eu vou criar um template aqui com o menor sentido.
E amanhã você olha lá na hora de criar um repositório e tem 20 templates diferentes, 10 são duplicados. Então, isso não existe mais na criação de template e nem na criação de repositório, porque agora para criar um repo... Você tem que ir lá no Developer Hub e aí ele vai pegar o template, vai clonar e vai comitar arquivo na default O que ele comita de arquivo é catalog info, codeowner, tipo esse tipo de coisa
Mas se ele quebrar, eventualmente, com algum problema de permissão Porque, sei lá, o Sengrepe não deixou ele fazer o commit de um arquivo Cara, o upper disso por parte do backstage é uma bosta, assim O processo de distribution tinha que ficar péssimo dado que ele não é usado para comitar arquivos arbitrariamente eu acho que é o tipo de situação que que eventualmente talvez valha mais a pena a gente
identificar no sem-grepe se está tendo algum tipo de, sei lá, vulnerabilidade crítica ou sendo introduzida por ele e resolver no template, do que... Puts, de repente tem uma experiência péssima de troubleshooting em uma app que só cria repositório. Esse foi o racional de eu sugerir ele como uma dessas exceções listadas.
boa tarde gente o cara que marca reunião o cara que falou que eu e o Aurelio não tinham espaço na agenda né confirmar confirmar que os caras estavam cheios mas resolve a imobilião. Beleza. Uma pergunta só, nessa última versão, Rafa, o enforcement, ele está como evaluate, né? Isso. Aí você vai conseguir ver o que seria, o que passaria e o que seria bloqueado.
E aí, cara, tipo, quanto antes a gente merger, a melhor, já tem os dois aprovos É... Sei lá, tem um delay de talvez 20 minutos entre você dar o merge e ele ser aplicado lá na organization mas... aí ele tá mostrando um GIF do que vai mudar nos repositórios é... bem louco isso aí, cara. Uma pena que pra label ele, tipo... cara, o GIF é sem fim, porque ele vai listar todos os raps que ele vai publicar lá
É, na prática é até não usual isso aí, tipo. Daí essa é a lista do Bypass, né?
Essa lista de bypass, é mais fácil ver no review, mano, do que nesse comentário aí. Esse comentário pode até ser desativado, ó, porque... É, eu vou desativar, porque... Completo. É, aproveitou muito, mas... É, eu fui já no... Tá. E a gente vai manter os admins dos projetos? Não, não, não, não. Calma. Não vamos manter os admins do projeto, não.
A organization admin são admins da organization da credita do GitHub, não do projeto, tipo, aí deve ter só, sei lá, o Aurélio, o Zanon, o time de AM. Acho que eu e o Evandro ainda estamos, enfim, agora que a gente tem o Safe Settings, dá até para repensar quem é a Organization Admin.
Beleza. Não, fechou? Então a gente segue e analisa, né, os resultados, né? Assim, isso é só... isso é só subir no modo evaluante é essencialmente para dado que isso já estava rodando essencialmente para evitar problema de síntese tá é o seu não esperaria ver eu não esperaria ver
bloqueios acontecendo aqui dado que quando tava rodando, vocês viram um ou outro caso de gente dando bypass Então, essencialmente, isso é mais... conservadorismo de uma empresa adotando uma nova tecnologia, no caso safe settings, do que imaturidade da política que está lá no singreto.
É, e tem o queixão também do... é que assim, quando a gente também está fazendo via interface GitHub, né, é mais fácil... a interface, ela está gerenciando uma série de configurações, nomenclatura e tudo mais, né. Enquanto está fazendo VM, eu posso botar algum erro ali que, assim, ele não vai validar tudo. E eu posso simplesmente colocar algo que bloqueia todo mundo de uma vez só, né? E como tem um tempo ali de sincronização, né? Abrir um PR para resolver.
Deixaria pelo menos uma meia hora com tudo bloqueado, então é bom ligar no ValoEixo. Principalmente se a gente vai colocar cheques no alto, porque a gente tem validação. Vê o comportamento e aí abre o Wordpress só habilitando. Outro ponto seria, acho que o bypass é que não tem nada relacionado aos bops, né?
Não seria aqui, né? Por exemplo, a gente deixar o sem grepe passar se for um bop, não seria nesse Emo. Ah, isso já tá aqui na verdade. é no robô bank ah tá já vai dentro do robô bank tá é esse esse bypass actor aqui beleza ele dá automerge no PR? tem uma label que você pode adicionar no PR depois que ele é aprovado lá nos critérios de...
é classificação com incidente e aí se você adiciona label ele faz um merge Olha, eu não sabia que ele fazia isso não, não tinha que prestar atenção nesse detalhe É, eu fiz o broadcast dessa informação muito mal, mas foi proposital também
Não, só porque evitar on-call aí no final de semana, ficar ligação por causa de bop, né?
Apesar de que é o que a gente estava conversando lá na DM, a gente tá falando de uma PR emergencial que está introduzindo uma vulnerabilidade e não pode esperar segurança. Cara, isso deveria ser o edge case do edge case, né? Então, assim, legal que a gente já tá levando isso em conta, mas se não tivesse também, não...
O que eu ia comentar só, na verdade, eu tô na dúvida se isso estava funcionando antes
Porque se tivesse, a gente já teria descoberto esse tipo de problema aqui dos botes de automação. Cara, eu não fui atrás de olhar o Ditlog pra ver quando mudou e quando desmudou porque eu fiquei com preguiça, confesso, mas eu vou olhar agora e entender se eu desfiz quando eu coloquei os 100 séries ou se alguém desfez antes e, inclusive, até compartilhando o motivo pelo qual a gente...
A gente tá usando o Saint Settings essencialmente pra desfazer coisas que eventualmente, enfim, pessoas têm permissão pra editar manualmente lá no Organization. Agora a gente tem uma fonte da verdade revisável e etc. para a cultura 157 Porque, cara, você dormia, acordava, tinha um 171 lá, olha aí, tá bom?
E por sinal tá, eu testei isso lá no computador, eu fui fazer um teste com o User Automation lá que eu falei que eu ia desligar, e aí eu desliguei isso aí, salvei a ruptest, fui abrir o PR lá pra tentar dar um bypass ali assim junto com o robobank fácil, né?
Cara, ele desligou a configuração em menos de dois minutos.
Foi muito rápido, assim, eu não consegui testar, pra você ter uma ideia. Não deu tempo. Coisa boa, coisa boa. Só faltou o tapa na mão, mas desfazer a cagada já faz. Mas então, cara, eu tô cético de que isso tava funcionando antes, pra ser honesto. Eu estou suspeitando, e aí me corrija se eu tô interpretando a ordem dos fatos errada aqui.
Mas eu tô suspeitando que a gente só descobriu isso porque a gente levantou os números lá pra fazer a bloqueia do RAI, a gente viu que teve um bypass de critical A gente foi ver que não foi bloqueado, a gente correlacionou com o Safe Settings e assumiu que foi o Safe Settings que sobrescreveu Estou lendo certo? Ou a gente teve alguma ligação direta entre isso e o Safe Settings?
Não, não foi exatamente isso que você falou Foi Então é isso cara, eu acho que não tava funcionando antes e na real a gente tá resolvendo um bug aqui Eu posso afirmar que não estava funcionando Posso afirmar isso, que não estava funcionando Porque assim, eu tenho...
Há três semanas fazendo milhões de scripts aí, fazendo atualizações de repositórios, né, o catálogo que você viu também tá fazendo escrita. Assim, alguma coisa teria quebrado já nesse tempo aí, eu teria visto já, fora que alguém do time de engenharia já teria reclamado que não tava conseguindo fazer alguma coisa.
assim, a galera sempre reclama de alguma coisa, então já teria aberto alguma trédia sobre isso Aqui acho que vale comentar um quirk do GitHub Reactions que esse ponto do Required Check, não é que o Aurélio está subindo um monte de vulnerabilidade crítica de forma automatizada, eu não espero que não. O ponto é que, assim, quando você liga um Required Check lá no URL 7
e ele bloqueia pushes que não tenham passado por aquele required check mesmo que, cara, aquilo tenha vindo fora de meu push patch por exemplo, ou eu... tá vazando o mic aí um pouquinho Beleza, e eu olhando a porta fechada, gente. Não, tranquilo. É só que eu não consigo. É... Mas vamos lá. Então...
Se eu vou lá e, por exemplo, vou pegar o exemplo do backstage, eu crio um repositório vazio, sem nada, não tenho vulnerabilidade nenhuma. Só que eu tenho um error set no nível de organização, por exemplo, checando isso com o required check, não é que o check falhou.
É que o check nunca rodou, só que o GitHub não separa essas duas coisas Do check ter falhado e do check não ter resultado Se é um record ele vai bloquear Então, se você não começa a criar exceções, você não consegue nem criar um repositório. Porque o GitHub é zoado desse jeito. Então...
Por conta disso que a gente tem que criar exceções para essas automações que fazem push, tá? Então, não é que a gente quer que essas automações possam subir vulnerabilidades, é que a gente quer que essas automações possam subir commits sem passar por pull requests.
É isso.
tá? Isso justifica assim, do porquê que para todas as rule sets que a gente for criando com checks, tá? A gente precisa que a lista de bypass seja consistente em todas as rule sets. Porque assim, não adianta uma delas ter o Bypass e as outras não terem o Bypass daquele mesmo usuário. Por quê? Porque a hora que ele vai verificar, ele verifica tudo.
Eu não consigo dizer assim, olha, para esse usuário aqui, ele pode dar bypass para esse conjunto de cheques. poderia fazer isso aí. Mas quando eu tô falando de escrita na máster, né, por processos autônomos, né, isso não funciona. Tem que ser consistente, né, de ponta a ponta em todos os julgamentos.
E até um ponto aí, talvez a gente tenha que, com aquela organização de emus ali, se a gente for separar ali né, a gente pode criar tipo alguma estrutura padronizada dos base-packs pra que não tenha que repetir sempre, porque assim, vai ocorrer erro de a gente inserir alguma coisa e esquecer de alguma roll set em algum momento.
Só pra tirar uma dúvida, diz ou não, quando tu fala que tava desconfiando que não tava funcionando, tu fala que não tava desconfiando que não tava funcionando, você engreve o bloquinho da... o médio do PR quando ele acha um crítico, ou é algo relacionado ao CFS? É, na verdade, é bem sutil, tá? O Sendreki estava falhando...
Só que minha suspeita é que talvez essa falha do sem grepe não impedir o usuário de emergir da área por request. Ah, então, alguns meses... Esses meses atrás eu e a Roberta, a gente foi fazendo bastante teste com relação à vulnerabilidade de crítica do sem grepe.
E a gente teve muitos casos em que ele falhava e ele impediu o Merge. Ele bloqueava o botão de Merge. Bloqueava. E até eu queria perguntar, quando que começou a entrar em vigor esses Safe Settings? cara não mais de duas semanas e o único caso que a gente teve foi tipo de semana passada né durante todo esse mês eu peguei os dados da galera que
que o Will comentou e não teve mais nenhum outro caso de bypass ou de chamado. A gente em você chegou a criar o número certo? O meu caso não teve bloqueio. Eu acionei o Will ali sobre aquele caso do Githubect com aquela death secret, foi porque a gente estava listando esses erros aí inúmeras vezes.
em vários repositórios, e o próprio workflow compartilhado ia replicar esse mesmo problema em todos os repositórios praticamente, né? É porque o caso de Secrets in Heritage era uma severidade de nível high. e aí a gente tá bloqueando só crítico, é, ele realmente não tava bloqueando a pipeline, só crítico e aula de finanças.
É, eu confesso que agora eu buguei como esse bloqueio estava funcionando Então, porque, a gente chegou a criar um groupset no nível de organização Por causa do Sangrep? Não Então, como que ele bloqueava o playtest? Cara, será que ele não... Então, mas o ponto é, será que o próprio semgrep não adicionou um listside?
usando as permissões de quem fez o deploy dessa integração na organization? Pode ser, e aí o SafeSessions desenvolveu. Exatamente, porque aí ele não foi detalhado. Gente, eu posso... tá, eu posso afirmar pra vocês, isso não está funcionando. Não tinha rolê 7, tá? Ou se ela tinha rolê 7, ela tava no modo Valuation ou alguma coisa assim, sabe?
É, eu fiz imposto, cara, tipo... Tem um mini processo de GitHub Active aqui, cara, de GitHub Active, não, desculpa, de Apps, tá? Que faz a escrita e... Eu usei bastante esse tipo de estrutura nas últimas semanas, e em nenhum momento isso foi um problema.
Que coisa, cara. Ou isso, então, tipo... Tem algum outro mecanismo, que não é Ruby 7, para fazer bloqueio de pull request quando um check fail.
Mas eu confesso que eu tô bugado aqui sobre como tava funcionando. Os parâmetros que a gente mexeu foi dentro do Sengrepe, no GitHub app do Sengrepe, e tinha um action block de pipe, agora se tipo lá no... Sei lá, de maneira oculta, ele escreveu um rule set, a gente não sabe, mas que a gente viu que o parâmetro de bloco dentro do sengrepe bloqueava...
é merge no github agora não sei dizer se era nível rule 7 ou era uma outra parâmetro é a gente tem
e isso ajudaria a gente entender o que estava acontecendo sabe se às vezes era uma role set de fita no próprio repositório sabe porque assim a russa definir o próprio repositório pode pode incrementar a regra da organização Pode ser um request change, não sei, mas me parece que o Sengrapto faz request change. E assim, ele pode até bloquear o check ele assim, dando com vermelho, mas normalmente isso não gera um bloqueio para fazer o merge. Talvez gera o alerta para o usuário, para o dev que está ali.
Olha, existe um problema, ele ainda pode dar merge, só que talvez ele não quis dar merge, quis resolver, porque os outro medo da mensagem vermelha que aparece. É um bagulho de segurança com um x vermelho, né, vou lá corrigir. É.
o que coisa cara mistério é oi gente vocês tem algum pé que a gente fez os testes lá eu não tenho nenhum dos esses antigos fechei e deletei tudo que enfim Ah, mas é histórico. Mas não tem problema.
Mas aí ele não vai aparecer, eu acho, lá no botãozinho, né? Tipo, de... Ah, a gente pode tentar um re-open. Mas aí re-open ele vai pegar a regra atual, não? A gente pode investigar no REPO, se o REPO tem alguma confundição emocional, o que aconteceu no check, a gente pode dar uma olhada pra ver o que aconteceu, sabe? Antes, eu posso fazer então uma ordem daquele PR que a gente tinha aberto?
eu vou fazer uma dica para ele já ir rodando acho que a gente pode questionar o sem greve também disse que se usava algum tipo de configuração relacionada ao que tira vida deles para poder fazer esse bloqueio Sim. Porque, por exemplo, a gente teve um papo com o pessoal da SNIC com relação a vulnerabilidades e eles dizem que não fazem esse bloqueio, tipo, é uma configuração nossa.
E o Sengrepe já confirma pra gente que eles fazem o bloqueio dependendo da nossa configuração lá na plataforma do Sengrepe. Já replicou, tá? Que o Sengrepe foi rápido, tá?
O segredo é rápido Porque ele tava no meio Ele tinha demorado 20 minutos naquele outro lá, Aurélio Porque Ele tava no meio de um full sync E aí ele termina o full sync para depois processar os eventos que foram entrando no período.
Mas agora, como ele só tá fazendo Sync de cem horas da manhã, foi um Sync, na verdade, eu acho que entra na hora, bicho.
Inclusive, se você quiser testar agora, Wilson, a gente deveria ver o request sendo bloqueado. E se você tentar dar um bypass, a gente deveria ver a violação lá no... No... No...
no Audit do Ulisat que é essencialmente o que vai dizer pra gente se é safe mudar ele pro modo Enforce, tipo, depois de algum O tempo já mostrou, hein?
Diz a gente sobreu algum PR com vulnerabilidade a ponto do Sangreves querer bloquear. Tu tem aquele aberto ainda, Roberta?
Aham, tava aqui até pegando, tava no silêncio. Eu tenho o que a gente tava trabalhando, que foi onde a gente tava validando essa semana, né? tá aqui e eu tava vendo aqui tem um que daí é mais antigo que daí vocês tinham perguntado que esse que é do dia 24 de junho que já tá fechado lá no acredita-se que a gente fez
uma série de avaliações, né, mandamos um questionário para as pessoas darem uma olhada e darem feedback sobre o comentário do sem grepe, né. Acho que foi só o respondente que participou, né, na real. é ideia aqui para vocês verem não que já tinha passado naquela época vamos ver aqui então aí a ideia é ele ficar aqui como
Required, tem que fazer um novo push, será? É, não precisaria dar um reward, tá? Porque...
Porque senão eu pegaria um estado anterior e permitiria dar um bypass na rollset. Mas então, ele deveria aparecer required aqui ou alguma outra coisa? Então, ainda não vai aparecer como recorde, porque ele tá no modo de audite. Ok, beleza. E daí, tá, então deixa eu só ver aqui...
Deixa eu ver a classificação. O que está faltando, Madalena? Aqui.
Então ele deveria aparecer alguma mensagem agora no evaluante como que é o comportamento que a gente tá esperando?
Na real, acho que o Evaluate não tem reflexo aí, né? Ah, não aparece? Nada. Tá. Não aparece. Eu juro que apareceu alguma coisa. aqui. Não sei, eu tenho impressão. É que para outras coisas eu fiz e aí o GitHub mostrou uma mensagem gigante, amarela. Hum tá vamos esperar então ele terminar.
Tá, vou ter que fazer o apelidinho da morange, que eu ia pedindo.
Só pra ver se ele vai aparecer alguma coisa aqui no botãozinho.
Bypass by Hector, na última uma semana. O usuário que mais teve o bypass foi o Aurelio Saraiva com 903 bypasses de... de Runesight Ah, eu vou dar um script aí Isso!
Rodou o script, atualizando o catálogo, inserindo uma falha de segurança lá no yemo Quando eu rolar, vai roubar a senha de todo mundo 834 Caralho, velho. Vai com calma aí, velho.
Enquanto roda aí, eu tô achando que a integração nativa via app do Sengrepe... Ela quebrava a Pipe, mas eu acho que ela deixava a opção do Squash ou Merge disponível. Nem que fosse ao menos o admin do projeto, mas... Eu acho que ficava pra qualquer um só, era pipe só mesmo. Daí, será que não tinha alguma branch protection, sei lá, do tipo, se não passou... É que branch protection, que é equivalente à versão antiga do v7...
Normalmente ela fala de um check específico Então, por exemplo, eu consigo falar Cara, é obrigatório você passar os testes Para você poder fazer merge na master Mas aí, o segredo entra como um outro cheque
Então, a não ser que alguém tenha criado um Branch Protection apontando para o sem-gréfico, não deveria, normalmente, pelo menos, bloquear.
Fiquei encurcado com isso. Pois é, cara, tá muito louco isso. E a proposta da Sengrape, diferente da Sneak, é o via app. Você habilitar o bloco da pipe ali, sem runner, sem action, sem nada, direto na console do Sengrape.
Eu vou começar a achar alguma Doki sem gregos. Ah, eu também me desalvo, porque olha essa Doki aqui.
Eles falam sobre criar um role set aí, brother. É exatamente o que a gente tá fazendo aqui.
Será que a gente deixou de fazer a metade da etapa de Blockade para Join?
Você lembra se tinha algum algum deparar antes de fazer essa atualização tipo de como estava o estado dos russet antes? Bom, então, eu ia comentar isso, só que aí eu olhei e falei Pô, isso aqui vai gerar mó sujeira, só faz sentido na migração E eu fiz um caracrachá
Então, eu comentei num PR, mas eu não comentei. Deixa eu ver se tá aqui no PR do Confirme. Uns PRs nojados.
Eu estava lendo a doc aqui, na parte de limitações, e aí...
Eu fiquei na dúvida. O SingRap ele também vai rodar em quais eventos do Github ele roda? Push? Por request? Porque a gente tem repositórios com Merge Killer Que dispara, que não seriamente é um pull request Só que, vai rodar porque não é um workflow né, aí eu não sei se a gente tem o mesmo... deve ser na plataforma que a gente configura tá, porque ele tem que rodar também no Merge Queue né, porque senão os Merge Queue ficam bloqueados né
Ele não consegue avançar. Tanto que eu, no Pull Request Analyzer, eu tive que... Eu tive que, toda vez que eu recebo um evento de Magic Kill, eu tive que passar automaticamente todos os cheques do Pull Request Analyzer. Porque já tinha passado pelo PR, né, então eu tive que...
Eu fiz um Bypass ali no... Pra Magic Killer, né? Mas no caso de Sen'Grep Eu não sei o que ele faz aqui nesse cenário, né? Se ele reaproveita o check do comitê anterior, né? Mas qual que é o projeto que a gente tá usando no Merge Kill? Ah, diversos. A maioria não. Diversos projetos que a gente tá usando. Principalmente a Tier 3.
com o que a gente está experimentando agora, é merge automático com review de bot. Claro, o Kong tá com o Merge Kill, tá? Oi? O Kong tá com o Merge Kill, não tá? O Kong tá com o Merge Kill? Não, o Kong não tem. E aí virava que tinha a gente tomando na cabeça esses dias com que tem alto merge é diferente
Mancha a diferença, eu jurava que a gente tava com merge kill por motivos de, tinha muito PR entrando de forma concorrente. É, seria um bom caso, inclusive, porque tem que serializar o deploy, né, no Cong. Exato, exato. Mas, justamente por isso minha dúvida, né, tipo...
Eu não conheço muitos outros casos em que a gente tem esse mesmo requisito do Kong, sabe? E quem trouxe, tá. É? Boa. É, porque assim, a vantagem de a gente ter o Magic Kill em vários projetos... ou não, é que elimina a necessidade de a gente ficar fazendo atualização de branch para fazer merge. Sim, sim. Então quando a gente tem merge automático, ele dá um merge automático, ele cria uma branch temporária, atualiza com a master e ele mesmo faz o processo novamente, né?
E em vários projetos isso tem agilizado bastante, BackOffice também está usando, Persol, OneApplication, os projetos aí estão usando o MergeQueue.
Eu tava com essa impressão, que talvez seja onde você tá tocando, Will, no chat, que é... Eu tô com a impressão que Blocking Finding é um conceito doce no grep.
que não necessariamente implica num bloco da pipeline.
Pois é, cara, mas tipo, como a gente justificou os testes do bloqueio daí?
E a proposta da Sengrep diferente da SNIC é de fato o Blocking Mode sem interação com o CICD E tudo bem, você pode fazer isso sem depender de Workflow Exato, isso é atingível com o Ruby 7, mano. É, o ponto é que tem a dependência do Ruby 7.
A gente não tem um Workflow do sem gretos, a gente não precisa disso, porque é tudo gerenciado. Só que esse Workflow, né, enfim, esse check ele roda... de forma independente do nosso GitHub Actions e por conta disso mesmo ele não bloqueia se a gente não configura ele para bloquear.
O parâmetro na console tem que estar como um action block e tem que habilitar a capacidade do block no CICG dentro do GitHub.
É, é o que tá sendo dito. É o que tá me parecendo. Só que aí a gente teria que chegar à conclusão que o nosso teste deixou algum gap. É, e isso que tá conflituoso, os testes que fizemos e vimos bloqueios do que aconteceu, porque lembra que vários não foram merdiados.
E é muito difícil acreditar que as pessoas não mergearam porque viram só o red flag. Eu não acho difícil não. Elas dropparam a atividade porque viram o red flag. Eu acho plausível, cara. Acho plausível.
Então a gente tem que analisar mesmo se a interação do pull request daqueles que não foram mergeados foi tipo o drop da atividade ou de fato. a inaptidão de seguir em frente. Acho que isso responde. Daí a gente cai no ponto de como que era a interação do sem grepe se de fato a pessoa que tentava ativar não conseguia.
Ou eu, talvez uma sugestão aqui né, antes de a gente ativar para todo mundo, então fazer um double check de todas essas regras aí, tá? O que a gente pode fazer é deixar o Holoset ali, tá? A gente pode criar uma custom property na organization e dizer que a HolySet vai ser aplicada somente nos repositórios que tem essa custom property aí. Aí vocês conseguem validar num ambiente mais controlado e habilitado o bloqueio de fato para vocês realmente verem o processo em execução.
Depois a gente vai ali, tira essa custom property e bloqueia todo mundo, tá? Não sei, é uma sugestão aqui, tá? Pra gente entender o que que tá acontecendo aí e de fato nas configurações. E quais projetos a gente colocaria com essas Custom Properties?
Qualquer um de teste, cara, é que assim... Pegaremos só um exemplo, só um sim, só para testar. Eu acho que... A gente já estava testando. A vulnerabilidade? Bom, eu ia dizer um repositório que vocês têm a liberdade de fazer push sem problema, porque a gente está falando de algo que é de baixo volume, né?
tipo vulnerabilidade crítica, o HAI e tal, tipo, não até esperar o rumo a subir para testar se o negócio vai funcionar. Tá, entendi. Vamos pegar um de amostra então, né? É, pega, usa um repositório como staging mesmo pra testar e destrinchar isso Bom que até...
Dá para testar com a rule set do próprio repositório, se quiser. Primeiro, antes de a gente graduar ele para um novo nível de organização. Aí dá para ir na estratégia do Aurélio, que ele comentou, que a gente usa uma property. A gente faz no nível organização, só que filtra para uma property. Aí a gente valida no nível organização. Depois a gente tira a property e fala que vale para todo mundo.
Tá, é mais como uma condicional para onde a política aplicar. Entendi. É, a gente vai voltar para a prancheitinha e entender melhor o que aconteceu, cara. É, só porque realmente a gente teve um warning aqui de que talvez a gente não entendeu 100% o mecanismo.
Sim, sim, verdade, verdade. Deixa eu falar, meu braço tá caindo. Perdão, perdão. Foi mal. Pô, primeira coisa, eu li pros últimos 180 dias e eu não achei histórico do cheque do Sengrepe. sendo adicionado ou removido em Rule 7, então acho que se eu tivesse removido...
eu entenda se o safe settings, isso estaria na janela dos últimos 14 dias cara, como não apareceu, eu acho que simplesmente não estava dito isso, putz, eu não sei se a gente precisa, honestamente, ir pra essa abordagem de usar custom property pra subscrever repositório não, cara
Essa funcionalidade de Dart aqui, de Evaluate do GitHub, funciona muito bem pra isso. E tem alguns PRs aqui do Aurélio que teriam sido reprovados no SecurityGate. Comitês, na verdade, na DefaultBranch É... É... Vamos ver se esse Comitê aqui, ele não passou?
Ele não...
Ele não teve rodado, né? Ele tinha que rodar Exatamente Ah, porque o pirata na default não foi um UTR, então tá valendo. Foi um push. Aí tá, tem que pegar alguma que é de... porrequestion, não sei se tem como filtrar aí, né, que são... Não, exato. Aí sim porrequestion.
Essa daqui rodou.
A secure inside set on dry run as rule sets.
Esse o que? Esse Securing Sites onde você tá testando, é tipo um Dry Run pra ver se ia bloquear ou não? É o histórico, na verdade, tipo o Outcome esperado da Rule 7 e aí... Eu tô filtrando pelos que estão em status evaluate e pelo release set de security gate Mas a gente poderia tá olhando pra um que tá ativo, por exemplo, pra ver os cenários em que ele falhou ou aprovou É que por aqui...
com ele do jeito que tá, lotado por organização inteira, daqui a sei lá, um par de horas vocês já conseguem ter insights sobre o que falharia para poder avaliar se deveria falhar ou não.
Porque cenários onde ele vai falhar, onde o Rule 7 não rodar, ou onde o Rule 7... de fato falhar, tipo, e aí o, o, o, culpa, cenários onde o rule set vai falhar. onde o check do sem-grep não rodar ou onde o check do sem-grep falhar daí nesse caso vai falhar e a pessoa não vai poder seguir com o push
Pensei nisso, se o Sengrepe estiver fora, ele não vai executar o Secret Gate e ele vai matar o PR da pessoa. Exatamente. É, ele não vai matar, a pessoa não vai conseguir melhorar, se for... É, vídeo de cenários recentes, por exemplo, que estão se tornando cada vez mais frequentes, do GitHub Actions, em ficar offline.
A gente não consegue fazer merge. É a mesma coisa. Entendi. É, isso deu muito problema na empresa anterior, onde era o Fortify, se o NerdCube caía, matava tudo. Daí a gente teve que colocar condicional. Será que Security ou Safe Settings poderia ter uma condicional tipo de uptime?
É porque assim, ele não sabe, isso que eu acho ruim, eu acho que tinha que ter essa diferença entre o check não rodou e o check bloqueou. Ele não diferencia essas duas coisas no Route 7 Eu tinha um problema esses dias com isso, eu subi um check do Request Analyzer que rodava de forma condicional
Ele só rodava em algumas por request Só que como eu mexi ele como record de status Ninguém mais voltava pra RPCS, cara É, então Aí não dá Ou, em caso que eu já passei algumas vezes, por exemplo Se você dá um push Sobre um commit que vem escrito no CI, o GitHub Actions não roda, né? Se aquele for o último commit da sua branch, ele não roda o CI para a última branch, então ele não deixa você fazer o merge.
Honestamente, isso é um problema de design do Reset, assim, mas enfim... Tem rolado bastante problema em algumas pessoas, tá? É, até que eu tenho ali, ó... Todos os meus comércios tem skip CI, né? Pra não rodar o decorrer das aplicações. O que é bom é essa feature, né? Por exemplo, você vai fazer uma atualização de metadados e você não quer trigar um deploy na aplicação. Só que aí, por conta disso, esse commit, ele nunca vai passar no reset.
tem um required check.
Mas também não vai mergear, mas também o Merge está bloqueado. É, exato. Nesse caso aqui o Merge teria seguido porque o Aurélio está no grupo de organização do... organização Alner, enfim, um dos Bypass Actors, então ele poderia ter passado, mas se tiver outros rostinhos aqui, daí a gente deveria...
Enfim, ficar preocupado, tipo, entraram duas pessoas aqui, os dois teriam passado, tipo, é o esperado mesmo, porque o... O RULESET rodou e o resultado do SIMGRAP foi sucesso, então vai filhão!
É, e aí esse que é o problema do caso do commit sem TR, porque o sem grep ele reage a pull request, se não tem pull request ele não roda. Se ele não roda, o check nunca passa, então vai ser bloqueado.
A gente teve um caso um tempo atrás é onde projeto do zero a pessoa subia coisa já com vulnerabilidade e o singrep nem era ativado É um exemplo, montei ele por requesto.
Tipo, foi no GUI diretão e subiu como upload.
Gente, eu vou precisar sair aqui, mas amanhã eu sigo no split do arquivo que a gente tem que pensar em regras de codial.
Valeu. Valeu, Rafa. Valeu, Rafa. Valeu.

---
title: FUP - Ambiente de testes
date: 2026-08-17
datetime_madrid: "2026-08-17 22:32"
datetime_brt: "2026-08-17 17:32"
source: notion-meeting-notes
notion_page_id: 3bfed3be185b8140862fdaa54788e9ab
notion_url: "https://app.notion.com/p/3bfed3be185b8140862fdaa54788e9ab"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4811
raw: _raw/reunioes/2026-08-17_fup-ambiente-de-testes/notion-4788e9ab.md
raw_id: reu-2026-08-17-fup-ambiente-de-testes
---

# FUP - Ambiente de testes

## Resumo

### Tarefas
- [ ] Aurélio: Fazer upgrade da versão do Gateway para ficar igual à do Ingress antes de implementar autenticação no ambiente de preview
- [ ] Aurélio: Garantir que times migrem para o workflow centralizado de Kotlin até final de agosto
- [ ] Zanotto: Fechar ação pendente até final de agosto
- [ ] Rafa: Implementar limitação de deploys no Núcleo removendo permissões das pipelines atuais até final de setembro
- [ ] Organizar Foundation Open House focado em ambiente de preview e workflow, com pedido explícito para participação dos SPECs
- [ ] Dar "lição de casa" para times coletarem dores relacionadas a workflow antes do Open House
- [ ] Combinar mensagem de comunicação para os times sobre o Open House
- [ ] Adiar o Open House sobre workflow até que o plugin de autenticação esteja funcional no Ingress
### Progresso
**Workflow Centralizado e Ambiente de Preview:**
- Workflow compartilhado foi liberado e está sendo cobrado com os times, mas há problemas de adoção
- Progresso na implementação de autenticação para ambiente de preview: pré-requisitos importantes avançaram, incluindo questões de versão do plugin
- Deploy em ambiente de preview funciona perfeitamente e cria namespace, mas as aplicações não conseguem receber requisições autenticadas
- Já há rollout do workflow para times não-Kotlin (TypeScript, PHP, outras linguagens), com times aderindo
- Aproximadamente 90% das principais aplicações de empréstimos estarão cobertas sem atropelo até final de agosto
- Aplicações de data, .NET, Node (front-end e BFFs) ainda ficarão fora do processo inicialmente
**Safe Settings:**
- Safe Settings está funcionando para Rule 7 no merge
- Outras configurações não estão fazendo Full Sync devido a bug no upstream - PR ainda não foi aceito
- Sincronização funciona apenas por eventos (quando alguém tenta mudar config no repo)
### Bloqueios
**Autenticação no Ambiente de Preview:**
- Bloqueio principal: aplicações em preview precisam de autenticação JWT via plugin do Kong/Ingress para receber requisições, mas o plugin não está disponível
- Times estão desativando autenticação da aplicação no PR para testar em preview, correndo risco de subir para produção sem autenticação
- Não é possível estabilizar o ambiente de stage sem oferecer ambiente de preview funcional
- Foundation Open House sobre workflow deve ser adiado até que autenticação em preview esteja resolvida
**Discussões Técnicas:**
- Falta de discussões técnicas em nível empresa - culturalmente perdeu-se o hábito de debater temas técnicos de forma aberta
- Agenda de princípios/testes (Tech Leadership Forum) não está mais acontecendo regularmente por falta de engajamento e incentivo
- Fóruns anteriores falharam por falta de cobrança das lideranças para participação, ficando delegada apenas a alguns indivíduos
**Infraestrutura:**
- Software de Infosec (Nubank) está impactando banda e CPU devido à inspeção de rede agressiva
- Bug no upstream do Safe Settings impede Full Sync - aguardando merge do PR

## Transcrição

Bom, como vão vocês? Tudo certo? Certo sim, tranquilo jamais. Tudo certo, tranquilo jamais. Tranquilidade passa longe. E a qualidade tem uns anos aí que não sabemos o que é. Não fala que chama, né? Não, não, não, para, vamos mudar de assunto. Aurélio, como está essa vida de burguesa em Florianópolis? Como assim, vida de burguesa? Não tem vida de burguesa?
cara, um cara que tem férias 12 vezes por ano, é burguês? Simples assim Ah, eu não tenho férias 12 vezes por ano, o importante é contar os dias não contar quantas vezes esses dias são tirados ao longo do ano. A Aurélia faz um planejamento estratégico ao longo do ano para aproveitar melhor os dias.
Os benefícios ainda da Espanha, né? Ah, eu sempre fui muito ingênua pra isso. Minhas amigas diziam, ah, eu fiz isso, eu joguei aqui, e eu lá toda cachias, né? Ah, perdi de fazer uma emenda aqui do feriado e tal, mas a gente aprende, né? Um dia... Não, o ruim é que aí tem que planejar 40 dias antes, né?
Como é que tá a regra agora, quando você acredita no Brasil, né? Tem um tempão que é o tempo para justificar a folha, né?
É, então aí tem isso aí. Aí você tem que pensar no negócio lá na frente, né? Ah, mas olha, eu não vou reclamar disso, não. É, se toda a preocupação do mundo fosse com antecedência... Eu tenho que pensar nas minhas férias com antecedência? Oh, louco! E tudo que eu posso reclamar na vida, eu não vou reclamar disso, não. Aí eu vou fazer aquela pergunta, férias? O que se trata?
Eu tenho um dia para marcar ali, hein? Ó! Ó, começou! Começou, que agora brota, né? Brota a férias agora. Ai, lembrei! Ai, você escolhe, se você prefere que eu marque ou que o Pipo me obrigue. Mas uma coisa ou outra vai acontecer até dezembro. É o destaque emocional ao qual a gente está sujeito.
É, isso aí aconteceu comigo recentemente, não people brigando, mas eu indo no limite até people virem e bater na porta. Então, melhor não. Bom, gente, por que que eu marquei esse papo? Porque eu tava com saudade de você. Ah! É, mas não só por isso, é porque eu lembro que a última agenda dessa...
Eu lembro que eu fiquei doente, eu tive um problema, eu sei que eu não vim, aí a gente falou alguma coisa e eu queria só fazer um checkpoint mesmo. do tema. A Aurélio avançou com as questões ali do...
O Doro que flou compartilhado. O Doro que flou compartilhado, obrigado. Está cobrando a galera lá, estamos com alguns problemas de adoção, estamos convencendo a galera, mas eu lembro que tinha outras etapas que eu vou falar a verdade, eu sempre esqueço quais eram as outras.
Eu lembro que uma é a cara dos anãos, tinha alguma coisa de autorização que a gente tinha que fazer e tinha uma terceira, eu também nunca lembro exatamente o que era. do núcleo. Tá vendo? Deve ser. Eu lembro que eram três, cada um de vocês ficou com uma. E aí?
Tá, eu não votei então eu vou falar. A minha avançou, apesar de não ter terminado ainda. Tinha alguns pré-requisitos importantes ali. O ponto era a gente poder permitir que as aplicações... que estejam em ambiente de preview possam receber requestes autenticadas, sem precisar depender do combi. Isso avançou, apesar de não ter terminado ainda. Avançou alguns pré-requisitos.
Algumas questões de versão do plugin, coisas mais low level que precisava tirar da frente Isso já avançou bem A única coisa que eu queria ajustar antes de partir para isso é a gente fazer um upgrade da nossa versão do Gator pra ficar igual do Ingress pra gente, sinceramente, não ter problema de ter divergência entre versões tá, porque esse que é o meu principal receio aqui
Porque o que a gente fizer aqui, apesar da gente estar com o objetivo de colocar para o ambiente de preview, na prática a gente vai aplicar em todos os ambientes, inclusive produção. Então eu não queria abrir margem para a gente ter divergências de comportamento, nenhuma bizarrice. Então aproveitando aí para resolver alguns débitos técnicos para a gente conseguir fazer isso bem.
E aí sua previsão, Aurélio, você deu até que dia mesmo que o pessoal fazia o negócio do workflow? Até final desse mês. e agora gosto sim você sabe que vai escorregar você vai ter que dar mais uns 15 dias para eles ali né e você tem não não vou dar não tá porque é porque
assim, não é algo que vai impactar a produção, tá? Vai impactar, provavelmente, algum incidente, tá? Se rolar algum incidente, eles vão ter que resolver o papelar ainda antes de resolver o incidente, tá? Então, vai ser pontual em alguns casos. E no dia-a-dia, quem precisar fazer deploy em algumas aplicações vai estar bloqueado e eles vão ter que resolver o fixe antes do pipeline, tá? Então, assim, não é algo que deveria atrasar o time.
drasticamente aí se a gente bloquear, tá? Então não deve causar um impacto no dia-a-dia, tá? Fora que assim, a gente tem um monte de aplicação que o time não toca faz alguns meses, né? Então eles só vão perceber que essa aplicação foi bloqueada daqui a dois meses, que eles vão ter que resolver o pipeline.
Tipo dessa reunião que a gente tava com o Zaca. Tipo essa daí que tem um monte de aplicação rodando lá. Que tem 40 e tantas aplicações que ninguém mexe, amor. Sim. Entendi. Aí a sua parte Zanotto, a expectativa então seria para quando agora?
Quero fechar essa ação ainda dentro de agosto.
e aí tem um ponto que tá com você Rafa é o lance do núcleo eu ia comentar sobre isso é porra meu vídeo tá horrível por motivos de a minha internet tá horrível por motivos de O rolê do Mozilla está me sabotando hoje, mas o ponto que está com a gente é...
essencialmente limitar a possibilidade dos times de fazerem depois que se atropelam em staging. Uma parte disso é o Workflow 5. uma parte disso, Workflow Centralizado do Aurélio Resolve, mas a outra parte a gente vai remover a permissão da... das pipelines atualmente em fazer deploy no Nucleon para que uma pipeline que sabe lidar com atropelos em stage, digamos assim
que coloca uma camada de enforcemento a mais no processo que o Aurélio está trazendo, evite que isso aconteça. Enfim, em linhas abstratas. É isso que a gente está fazendo no Nucro. Então, essencialmente, a gente está mudando a forma de desenvolvimento dos times que não usam o Workflow de Kotlin.
Galera de TypeScript, enfim, outras PHP, outras linguagens, Minuto, enfim. Bom, isso já foi rolautado, a gente já tem times que estão aderindo a esse workflow, apesar de eu não... ter na ponta da língua como tradução nesse momento, acho que o grande ponto é isso só vai ser completamente efetivo quando a gente conseguir desativar o path de deploy que existe atualmente.
que é quando você não puder mais fazer deploys que se atropelam no staging significa que o único modo de fazer deploy é via o Workflow que a Foundation disponibiliza que não se atropela explicitamente em staging, pelo menos. E aí a data de... a data final para que os times possam aderir a esse workflow e...
e a gente desativar o modelo de deploymente atual é no final do mês que vem. Então o Aurélio deu até o final de agosto para que a galera se adeque em relação ao workflow do... do Kotlin, e aí a gente tem até o final de setembro para que os times se adequem até o Workflow Global Day. Com isso, o processo de takeover via...
aprovação de liderança de líderes ESPEC, ESPEC+, para que um time atropelhe staging, digamos assim, vai ser a única forma de atropelar staging.
Agora, já final de agosto, tá?
A gente já tem praticamente todas as aplicações principais de Acreditas, o que estaria fora desse... desse controle, a gente está falando de aplicações de data, que acabam que normalmente não fazem parte do ecossistema do transacional, salvo algumas aplicações exceções aí.
A gente vai ter algumas aplicações de .NET, ainda não está dentro do processo, mas não afeta praticamente quase nada do Acreditas, vai afetar muito mais o time de seguros. Então não afeta, e dentro do nosso transacional da Creditas, deve ficar alguma coisa em Node fora também, ou seja, front-end.
e BFFs que estão fora até o final de agosto, até o final do prazo do Rafa também, tá? Então, eu sei, eu diria que pelo menos os 90% aí, tá? do que afeta as principais aplicações de empréstimos, estariam cobertos já dentro, sem atropelo já, tá?
Boa. E vocês acham que a gente precisa seguir naquela questão de fazer alguma capacitação, dar algum treinamento para o time sobre o uso do ambiente de preview?
Ou então aquela ideia de pegar um time pra fazer uma foca de como é que eles lidam e a gente fazer mais acompanhado e aí vai disseminando. Ou vocês acham que não? Só um comunicado e a galera vai se encontrar sozinha?
Eu acho que o comunicado sozinho não se fecha, mas eu acho que para os times, talvez
Talvez seria difícil de juntar as pontas do quebra-cabeça Do tipo, esse problema que eu tô tendo é resolvido por essa solução aqui E aí o que eu tô em mente aqui é talvez fazer um... dar uma lição de casa para os times que estão tendo esse tipo de dor e descrever os use cases que eles têm o que me veio à cabeça foi o Foundation Open House mas pode ser qualquer coisa
ter algum ponto em que a gente possa fazer uma discussão e as pessoas perceberem que aquele problema acontece primariamente por questões de workflow. E aí a gente poderia falar, olha, se a gente estivesse usando o Workflow centralizado esse problema não estaria acontecendo. Ou até às vezes surgiria um outro problema que a gente não mapeou, mas enfim. Eu acho que talvez essa discussão aberta de estou tendo essa dor.
essa aqui é a solução proposta, seja mais fácil do que a gente unidirecionalmente falar, façam isso.
Eu ia quase nessa linha, mano. Eu tava pensando que talvez a dinâmica de Office Hours fosse interessante para apoiar times que estão tendo dificuldade, apesar de que uma coisa não necessariamente elimina a outra, mas é... porra, seria... acho que a sua ideia de usar o...
open house como ponto de partida me parece talvez mais eficiente para ajudar a galera que simplesmente não sabe por onde começar e aí começar a discutir os cases de forma mais aberta e aí A gente pode reforçar as mensagens, Aurélio, sobre o fato de que talvez o PSD seja uma boa forma de...
ter visibilidade de quem está tendo dificuldade na adução, pedidos de suporte para a foundation por mais que nesse momento o time talvez tenha mais dificuldade em apoiar. na Doção, porque está mais distante, mas até bom para quebrar essa primeira barreira, mas se eventualmente a gente perceber que o voo...
E eu acho que foi o travamento tecnológico dessa vez, foi ele travando no meio da sala. Sim, mas vou só aproveitar também o metanol.
Eu acho que o open house poderia ser usado, mas eu faria um especificamente e a gente convocaria os spec, pediria ajuda na lua e aí do maçã. Gente, olha só, a gente vai fazer um open house, vamos falar sobre o ambiente preview, aí a gente quer que pelo menos os specs priorizem o open house naquele dia especificamente, aí beleza, depois a gente pode...
Cada um vai entrando conforme a necessidade, mas se a gente fizesse uma comunicação de... Pra ativar pelo menos o despeque pra ajudar.
É, eu também acho. Acho que tem que ser explicitamente pedido, inclusive, uma liçãozinha de casa, do tipo, olha, coletem as dores que os seus times têm. é ao invés de às vezes a galera entra meio aleatório ela não sabe o tema tem que pensar na hora não considera todos os aspectos é mas eu ia levantar comentar assim
Enfim, o Workshop Centralizado é a solução proposta.
E aí e só tem um ponto falando dos meus filhos eu tô com uma dor por exemplo cartão de crédito o cartão de benefícios e benefícios Está sem staff, está sem principal neste momento.
E são times que eu acho que sentiriam bastante dessas dores, porque usam muitas plataformas.
Mas eu posso conversar com o Zaca da gente pegar um representante de cada time e colocar na agenda. Eu acho que a gente pode fazer, Ana Lua, a gente pode fazer um comunicado ali aberto pra todo mundo, tá?
Quem quiser entrar, poderia entrar, talvez, mas eu reforçaria, junto com a liderança, a presença dos SPEC, pelo menos. Claro, tem o time que não vai ter, mas eu abriria para todo mundo aí, tá? Não sei... É, eu até peguei... Na organização, né? Eu até peguei esse gancho, porque hoje esse já é um evento que a gente convida tudo para o destaque.
Acho que o grande ponto é só a gente combinar, estamos combinando a temática, a pauta, mas acho que do lado das lideranças dos times, a gente só precisa reforçar a importância do engajamento nessa edição em específico.
Aqui é a agenda de princípios, testes, ela tem rolado?
As quintas? Não. Quartos?
A distércia já tem tempo que não tem mais, acontece uma vez a cada lua cheia.
E por que vocês acreditam que caiu essa recorrência?
Você não tinha interação. Qual foi? Era... A distância. Ah, tá.
Era, assim, era um tempo de diferença, mas era, sei lá, 30 pessoas na call e eram duas conversando e não tinha, não tinha debate nenhum, assim.
Mas eu não sei, eu ainda acho.
que o fórum é necessário, o fórum de pessoas que eu digo, talvez a gente precisasse repensar o formato.
Acho que reunir as lideranças técnicas tem o seu valor ali para a gente debater pontos como esse aqui, a gente poderia estar em um fórum desse aí, debatendo e tal. Talvez é uma questão de achar o formato pode ser é no passado a gente ia junto todo mundo não sabe
algumas algumas pautas enfim mas era acaba sempre as mesmas pessoas levando normalmente é exato exato e acabava o modelo meu direcional não virava um debate é uma reunião de comunicado dois centavos de quem participava dessa reunião como staff cara, essencialmente era um fórum que a gente tinha
pedidos de priorização ou descobria que precisava entrar em alguma sidequest e aí, porra, consequentemente, se eu não participar eu continuo com o volume de... coisas que eu já tenho pra fazer muito auto-estáveis então, acho que isso só corrobora com o ponto do formato
Não, eu perguntei porque experiências anteriores também tinham alguns fóruns que não estavam evoluindo e aí o que foi mudado foi o formato mesmo, né? Então... colocar algumas pessoas como ponto de referência para organizar, regras mínimas do tipo, ah, chegar lá e sempre ser os mesmos que puxam os temas, entendeu? Os grupos iam variando, né?
A próxima reunião tem esses temas, quem conduz é essas pessoas, não, que o próximo muda, não são as mesmas. Então, algumas pequenas coisas ajudaram a isso se manter. Porque aconteceu também a mesma coisa, tinha o fórum e chegou num momento que era sempre o mesmo, e a maioria ficava sem falar. Mas eu acredito que foi um fórum bem importante, por isso que eu perguntei.
É, o ponto é que não tinha, acho que o Rafa levantou muito bem, não tinha incentivo, né, ou pelo menos não era enxergada essa vantagem de você levantar um assunto lá. e você se posicionar numa discussão Se você ficasse quieto, estava tudo bem, não tinha nenhuma consequência Se você falasse, você tinha mais trabalho Então, você ficava quieto
As pessoas até iam na primeira reunião, na segunda, e depois começava a cair o fórum.
E assim, uma das minhas maiores críticas na época, quando a gente tinha esses pontos aí, tá? É que assim, sendo bem sincero, tá? lideranças técnicas do tipo rede, diretor, cobravam para ter essas reuniões de alinhamento, mas não existia cobrança nas pessoas para participar da reunião.
Queriam que as coisas fluíssem, por exemplo, delegavam, por exemplo, pra mim, pro Bruno, o Bruno Rocha na época, pro Zanon, tentar forçar as pessoas a entrar. Só que aí ficavam os redes diretores sem cobrar os times, sem cobrar as lideranças pra poder participar e trazer o tema.
Ou seja, delegava a responsabilidade, tem que ter reunião e ela nunca aconteceu, né? Então, assim, uma reunião dessa aí funcionar, tem que ter uma via de mão dupla aqui, assim, também. Porque senão parece que é uma reunião orgânica que deveria fluir sozinha, né?
Só que não funciona assim, né? É, é deixa a vida me levar, né?
E assim uma coisa que incomoda no geral é que a gente tem um pouco pouca discussão sobre o Workflow de desenvolvimento assim exceto em lugares muito localizados. Faz muito tempo que a gente não tem uma discussão aberta em que as pessoas realmente se interessam sobre o assunto e desculpem. Então, é um pouco o que eu estava tentando tocar quando sugeri ali o Foundation Open House e dar lição de casa especificamente para o time, sabe?
É que culturalmente, infelizmente, a gente perdeu essa coisa de discutir temas técnicos, nível empresa, da cultura. acontece localizado em alguns sites.
bom então isso me incomoda um pouco hoje a gente não tem esses debates técnicos em óculos por exemplo vai ter um debate que vai precisar avançar em torno de ácidos invariavelmente os temas de a gente trazer mais inteligência para o portfólio e não não não tem como passar sem a gente falar de aço colateral como é que a gente vai resolver esse imbróglio como é que a gente vai dar
dá um pouco mais de clareza comparado ali na questão de personas que a gente teve e tudo mais esse é um ponto né mas acho que tem várias outras decisões
e que é parte do principalmente da das discussões das lideranças hoje vou abrir um parênteses só para Teve uma área me cobrando a atuação de uma pessoa do meu time, que é um papel de liderança técnica Quando a pessoa estava lá em casa perdendo tempo com o negócio x do futuro e o problema que estava acontecendo agora eu falei ainda mais o papo dessa pessoa é tá no futuro
alguém precisa estar no futuro e alguém precisa estar no presente. Quando você tiver um problema você registra um BOP que o time certo que precisa entrar para resolver vai entrar para resolver. É isso, assim, a gente conseguir equilibrar nas lideranças, pelo menos esse tempo. A gente sabe que não é só pensar no futuro, nosso trabalho não é só isso, né?
mas tem um equilíbrio né de se a gente não tiver um pouquinho com a cabeça lá na frente acaba tendo consequências É que não é só apagar incêndio, né? É, eu tô aqui falando, mas não tô desabafando. Eu tenho que dar ideias também, né? Propor. Eu vou pensar, tá bom? Vou pensar. Também não sei como resolver arredecer.
Faz um dia de cada vez, né? Vamos resolver o ambiente de teste, aí depois a gente vê o que a gente faz. Depois a gente resolve as pessoas, que é a parte difícil. A parte técnica é fácil. É, ultimamente eu tô preferindo criar guarda-reios e sistemas automatizados do que resolver parte de pessoas.
Eu achei que você ia dizer do que interagir com qualquer ser humano. Também, pode ser, tá? Às vezes é mais fácil coordenar um evário de bote. É a nova regra do PR Analyzer. Para você emergir essa PR, você tem que ter falado pelo menos 5 minutos na última sinti.
Beleza, gente. Obrigada. Eu vou pegar essa transcrição e vou salvar aqui pra gente ter o resuminho. E aí a gente, acho que vai se falando assim, para ver se pelo menos na questão da virada do mês, né, que aí já não vai ter finalizado a parte dele, os times vão ter migrado a maior parte aí, pelo menos do que é mais crítico.
E aí a gente vê se tá tendo os avanços. E aí a questão da agenda que vocês falaram com a galera, eu só me perdi um pouquinho nessa parte. Vocês vão mandar uma mensagem para eles? no canal como é que a gente vai fazer essa parte a gente pode combinar assim que qual exatamente o post a gente quer levar para os times mas você já sinalizei para a pessoa de fonte que estava cuidando da organização do próximo
do próximo Open House, que a gente vai precisar monopolizar a pauta, então só pra gente não abrir muitas threads, vai precisar dropar lá na frente. Mas aí acho que o push que a gente vai precisar fazer para os times, a gente pode combinar a mensagem exatamente uma sim.
Porque, assim, eu acho que não vale a pena a gente fazer reunião se a gente tiver o made preview funcionando já, sabe?
Assumindo que a gente vai seguir a cadência das anteriores, não, não teremos. porque... é... beleza, a galera vai estar resolvendo o ambiente prev... o... falando de Ork Flow, dos problemas atuais, né, mas a gente não vai dar op... a gente vai dar opção que é o ambiente que previu.
mas o Embedded Preview não funciona, sabe? A gente tem vários problemas de autenticação ali que a galera não dano. Aí, tipo, a gente já fez isso com o Workflow Compartilhado liberando, né? Tá lá como Embedded Preview. E me pingo o tape inteiro aqui, assim, tá, mas eu não consigo usar o Ambient Preview. Tá, mas tá lá no... At least.
Ah, eu acho que eu perdi algum pacote, então, nessas caídas de internet, porque... Eu tinha entendido que com o fluxo de takeover o ambiente de preview já se torna estável conforme a adoção de repositórios cujo o channel de flow é estável ou aumenta. Não, ele está habilitando em todos os repositórios, tanto o Stage quanto o Preview, e as pessoas conseguem fazer takeover de Stage e também conseguem fazer o deployment de Preview.
O problema é que o deploy funciona, funciona perfeitamente, cria um armpit. O problema é que as aplicações, elas têm uma requisição de autenticação. E elas, pra acessar, via ingress do próprio Convernet ali, né? E aí ela não tem autenticação, não tem plugin JWT.
Logo, a aplicação, ela não deixa fazer uma requisição, o time não consegue fazer uma request, tá? Aí, o que que alguns times estão tendo que fazer? aí a galera tá indo lá desativando a autenticação da aplicação no PR pra poder testar no ambiente que previu e aí torcendo pra poder desfazer a configuração e eu chamando a Evaprod
Tem Workaround melhores, mas tem gente fazendo esse tipo de coisa, então por isso que eu acho que se a gente for falar de Workflow... Em si, a gente precisa resolver o Ability Preview antes, que é a parte de autodidicação. O que bloqueia hoje o Ability Preview é a autodidicação.
Para mim, ambiente de preview ainda é diferente de processo de takeover, que é essencialmente o que estabiliza o Meeting Stage. É, é que eu não consigo liberar o takeover porque assim, não consigo estabilizar o ambiente de stage, tá, se eu não consigo oferecer o ambiente previo.
Ou seja, se eu colocar o takeover que está atualmente ali assim, todo mundo vai matar qualquer peixe limpo no ambiente que ele esteja. E vai continuar aquele negócio, vai e volta, vai e volta, vai e volta, de várias aplicações, né? E o ambiente de stage ele nunca vai estar estável, ele está sempre oscilando bastante aí. Quando que a gente vai ter um minimo de oscilação? Quando eu tiver um ambiente de preview que o time consiga testar as implementações.
E eu só usar o ambiente de stage, com takeover, somente em casos que realmente eu preciso de teste integrado. Hoje é parte da fusão, gostei.
E putz, nesse caso valeria segurar... segurar a... o toque. no Open House para quando a gente já tivesse o plugin de autenticação funcional no Ingress.
Que é o ponto do arélio, que aí a gente já tem uma resposta pronta para os dois casos. Isso aí.
Beleza, então deve ficar ainda para o outro.
para o dia de setembro. Isso aí.
Bom que dá tempo de avisar os times com calma também. Tá bom.
beleza gente a gente vai falando assim obrigada viu o rapaz você tem dois minutinhos eu tenho a gente valeu valeu gente
Ah, cara, rapidinho, falar do negócio de sincronização lá do... das configurações... Safe settings. É. Cara, tá funcionando, tá ligado? Fiquei na dúvida ali, eu fiz o Merck lá e não sei se ele uma vez por dia só que ele faz... se eu tô sem os itens, se ele deveria ser automático então, então, ele, o Rule 7 ele roda no merge
Outras configurações, ele não tá fazendo o Full Sync, por conta de um bug no Upstream, que eu tava esperando a galera aceitar o meu PR, mas ainda não mergearam, não geraram o release. Então ele, tipo, quando é alteração em REPO, ele só tá fazendo em eventos Então se alguém tentar mudar o config no REPO, ele vai forçar, ele vai ver como deveria estar aquele REPO
e aí ele vai forçar de evento. Deixa eu ver como é que tá o PR no upstream pra ver se eu já consigo fazer backport disso. Não tá fazendo força muito ainda, né?
Ele já tá fazendo o sync de Rule 7. Rule 7? Não, eu fiz um deploy de manhã e até agora...
Até agora nada. Confirmo porque ele não passou, deveria ter ido.
Deixa eu ver a alteração que você fez É, porque eu criei novas role sets lá e alterando por requestão lá e defini.
Se fez no config ou no... bom, foi no config porque é onde estão os resets.
Caralho, a galera de Infosec fudeu com a Nubank, né velho? Certo, tá ruim, né? Porra, tá muito ruim, é um M3, mano! Mas o que é que fizeram aí? Botaram que software? Não, o que tá acontecendo é que, pô, ele deve tá fazendo... O lance de inspeção de rede dele tá muito agressivo.
E aí, por conta da inspeção de rede, ele tá limitando a minha banda e tá fudendo meus ciclos de CPU Por conta do throughput de rede
Ah, eu ia me secar, né? Ah, eu ia me secar, né?
Você fez o margem do rolê dos dia 3, né? É isso aí. Tá.
Cara, me dá 20, eu vou investigar aqui e já volto contigo, vou olhar pra isso agora.
Beleza, tranquilo. O... As label ele se croniza automaticamente também? Quando faz o merge? Ele vai lá e replica por tudo ou não?
o mesmo esquema, base-evento, pelo menos enquanto eu não saia assim, cara, eu tô quase forcando o olho e alternando entre uma versão buildada localmente e uma versão... uma versão community depois que esse PR entrar, porque não fica de 20 linhas, porque a gente não consegue usar a instalação da app nas duas Organizations ou mais ao mesmo tempo.
Porque apesar de suportar acionativamente, eles me pinaram índice zero lá de instalações que no nosso caso é o da SCD, e aí ele não tá fazendo o sync para da Fintech. e depois ele só faz cinco em evento o que dá para fazer também você pode fazer um forte projeto né
É, então, eu vou ter que fazer um fork e buildar, e daí localmente a gente vai usando o fork até ele subir no upstream, porque a ideia era justamente evitar forcar... forcar o projeto para poder, enfim, evitar... conseguir manter a tocando assim mais fácil. Conflitos, né? Conflitos modificados.
E também desatualizar. É, mas... Mas se o upstream não tá ajudando, cara...
É, então. Mas beleza, era só pra saber se eu tinha que fazer alguma coisa aí ou se eu tava perdendo mesmo aí. Boa. Eu tô lendo por que o Lulicite não atualizou, ele deveria ter ido.
Pô, deixa o pequeno dormir hoje, ou coloca esse forte no mar.
Não, de boa, cara. Não te preocupa não.
depois a gente dá uma olhada. Boa. Olha com calma, hein? Valeu.

---
title: <AF-SD> Planning
date: 2026-09-21
datetime_madrid: "2026-09-21 15:06"
datetime_brt: "2026-09-21 10:06"
source: notion-meeting-notes
notion_page_id: 3e2ed3be185b815099c0dbc40c4a4e03
notion_url: "https://app.notion.com/p/3e2ed3be185b815099c0dbc40c4a4e03"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5881
raw: _raw/reunioes/2026-09-21_af-sd-planning/notion-0c4a4e03.md
raw_id: reu-2026-09-21-af-sd-planning
---

# <AF-SD> Planning

## Resumo

### Tarefas
- [ ] Manter plugin de segurança fora do Harness para maior autonomia nas atualizações
- [ ] Coordenar com InfoSec a distribuição do Harness via Casey/Mozilla após comunicado do Orange Project Tech de quarta-feira
- [ ] Elaborar estratégia de distribuição do Harness controlando lista de plugins/MCPs permitidos
- [ ] Evandro: Focar no autofix do XI como prioridade para destravar validação em preview
- [ ] Trocar padrão do XI de minucioso para rápido para reduzir comentários em PRs
- [ ] Aleph: Finalizar ondas de otimização do Harness até metade da semana que vem (prazo: dia 30)
- [ ] Criar projeto demo para benchmarks do Harness vs Superpowers/SpecKit com TypeSafe para validação
- [ ] Mapear atividades de evolução do XI em épico no board
- [ ] Evandro: Participar das dailies para acompanhar progresso mesmo com demandas de InfoSec
### Progresso
**Harness e AI Loops**
- Foco nas últimas semanas em AI Reviews e AutoFix
- Identificadas oportunidades de otimização no fluxo de implementação (comandos plan e task) após refinamento com Aleph e Manu
- Definidos épicos e entregáveis organizados em ondas (0 a 7), com trabalho atual nas ondas 0 e 1
- Aleph iniciando onda 2, com expectativa de conclusão de todas as ondas até metade da próxima semana
**XI (Code Review Agent)**
- XI completo e em staging, aguardando feedback para fine-tuning
- Evandro trabalhando em observabilidade via Datadog e integração AWS para infraestrutura como código
- XI atualmente no modo minucioso, gerando 2-6x mais comentários que CodeRabbit
- Autofix do XI existe mas não é o foco principal
- Decisão de priorizar autofix do XI sobre lapidações para destravar validação em preview
**Zelador (Agent Loop)**
- Restrito apenas ao usuário do próprio agente, não executa em PRs de usuários humanos
- Funcionando em projetos específicos, mas requer Docker Compose bem organizado
- Rollout precisa ser gradual devido a dependências de estrutura dos repositórios
- Pode ser testado e habilitado para autofix, mas requer ajustes de configuração
**Distribuição e Segurança**
- Consenso de manter plugin de segurança fora do Harness para maior autonomia
- InfoSec pode distribuir Harness via Casey/Mozilla de forma obrigatória após Orange Project Tech
- Time Defensive Security gerenciaria instalação com validação e deploy em ondas
### Bloqueios
**Validação em Preview**
- Falta estrutura de ambiente de preview (depende de Foundation) para completar fluxo de AI loops
- Bloqueio atual impede automação completa do fluxo: desenvolvimento → review → preview → hypercare
**Configuração de Plugins**
- Manage settings do Cloud Code pode bloquear todos os plugins ao instalar Harness, causando atrito
- Necessidade de definir estratégia de allowlist/denylist antes de distribuição em massa
- Possível atualização permitindo definir listas inclusivas e exclusivas separadamente
**Autofix e Code Review**
- XI com autofix perde capacidade de aprovar PR (vira contribuidor)
- Zelador não preparado para autofix em PRs de usuários humanos sem ajustes
- Decisão necessária entre usar Zelador ou XI para autofix para evitar concorrência e custo duplicado
**Handoff e Disponibilidade**
- Evandro em processo de handoff para governança (2-4 semanas), reduzindo disponibilidade para Factory
- Manu de férias, deixando apenas Aleph na Factory
**Benchmarking e Over-orchestration**
- Discussões na comunidade indicam que excesso de orquestração pode gerar mais problemas que benefícios
- Necessidade de validar se otimizações do Harness não estão atrapalhando mais do que ajudando

## Transcrição

ou ele é algo pra conviver, tipo, irmão dele ser invocado, dependendo da situação ali pra implementação de... segurança, sabe? Realmente eu não sei. Estou com vocês aí para a gente decidir sobre isso. Esse foi um ponto que o pessoal levantou ali, tipo, será que precisa estar dentro do harness mesmo? Será que talvez, tipo, desvencilhando não fique mais fácil de ir, mas também a gente consiga trazer outros benefícios, né?
Por exemplo, se em algum momento a gente quiser colocar a Pax de Fyro, tipo, a gente não tem solução, não acredita, para prevenir a instalação de uma dependência maliciosa. Mas a gente já tem desenvolvido outros plugins que fazem isso. Então, se a cada módulo que a gente quisesse colocar de segurança fosse embedando no harness, a gente podia acabar sendo uma trava, daí tipo esse foi um ponto de discussão com o pessoal.
E eu queria trazer para vocês se vale a pena a gente colocar dentro, se a gente coloca fora ou se a gente começa dentro, começa fora e vai decidir depois. Então, esse seria um caso 1 de segurança ali, né? Mas, de novo, segue a pauta de vocês e... De um momento a gente fala.
depois do processo, só que aí a gente tem que alinhar algumas coisas, talvez de contrato ou algumas coisas assim para poder ter esse nível de dependência, né? E essa dependência fazer sentido. e não ser algo que seja invocado na sorte.
Tá. É, assim, então me parece um comum acordo colocar fora, tipo, todo mundo falou fora. E eu não vejo problema, porque eu acho que também parece o Harness tá mais numa coisa de adesão das pessoas, né? E ali, de segurança, a gente já queria abstrair as pessoas e colocar, tipo, oculto mesmo ali a instalação, tipo, forçada via mozila ali, ou case.
E também a gente poderia, sei lá, como eu estava comentando ali com o pessoal, Aurélio, a gente também está em outro projeto paralelo ali de prevenir instalações de dependências maliciosas. Hoje ali já tá pra Kotlin, pra TypeScript, pra Python e tá funcionando legal. Então, tipo, a gente mantendo fora, a gente ia ter mais liberdade nessas execuções ali, que é bem diária ali as atualizações, essas partes de segurança, né?
E acho que isso é um ponto aí, não tem questão de me ensinar, então...
Aí dá pra depois, aí vocês tem a autonomia ali pra colocar o code Alvin na parte de vocês, tá? Isso não é problema. E aí o outro ponto é que... Se o Casey consegue instalar o plugin de vocês em todo o mundo, por que a gente não consegue instalar o Harness em todo o mundo também? Eu ia comentar isso. Casey, Mozilla, a gente consegue abstrair totalmente as pessoas.
é mais um acordo, né, e até é legal que essa distribuição fica dentro do time de InfoSec, então a gente conseguiria fazer isso por vocês, uma vez que a gente defina que sim, então não vejo problema nenhum, mas uma questão de acordo mesmo. E a distribuição seria dentro do time Defensive Security, ali a gente testaria, validaria se está tudo certo. E governando a instalação a, sei lá, 80%, fazia em ondas, etc.
mas é totalmente viável. A Aurélia até no começo ali que eu tava falando pessoal eu tava fazendo um acordo ali com o Matheus e com o Zanon para eu não ficar onerando as exceções ali também. Eu vou entrar nas weeklies, tá? Não nas dailies, eu vou entrar só nas segundas-feiras, mas qualquer coisa assim que precise de mim ou eu acho que eu devo colaborar, eu ergo a mão e comento com vocês, tá?
Boa. É, sobre esse ponto, eu não sei se a gente precisa fazer algum acordo com o Infosec ou o quão trabalhoso seria, né, fazer essa discussão. Desculpa, Dani, mas não com o Infosec, assim, acho que talvez com o Quoro de vocês, ou uma coisa mais gerencial, né, porque já dá para ver que o pessoal...
Eu não sei a palavra, mas eu vou usar o board, né? Parece que o board quer que todo mundo use. Mas eu acho que o acordo não é dentro de InfoSec. Dentro de InfoSec eu consigo... direcionar isso? Sim, é tipo assim, já tá certo que é obrigatório o uso do Harness, então...
Ainda vai ter o Orange Project Tech dessa quarta-feira, que vai ter um discurso das lideranças dos diretores ali sobre esse tema e tal. Eu acho que até lá não vale forçar uma instalação nem coisa do tipo, mas se a gente já puder acordar, tipo, assim que tiver...
esse comunicado, a gente poder fazer essa distribuição via InfoSec, acho que seria legal, sabe, da gente já mapear isso aí. Show de bola, cara. Fechou. Do meu lado ali, interagir com o time, validar e ir acompanhando essa instalação, esse deploy, sucesso ou não. Até métricas customizáveis que vocês precisam porque a gente tem capacidade de colocar scripts.
Que a gente queira e qualquer gente põe, tá?
Aproveitando essa deixa, a parada de instalar o plugin, que a gente não institucionalizou até agora, por dois motivos, um, não tinha chegado o momento do impositivo ainda, beleza? Mas outra coisa é que a maneira, entre aspas, certa de fazer isso é via manage settings do Cloud Code no nível de enterprise ali, do organization.
Porque de qualquer outra maneira o usuário consegue remover e dane-se, mas por ali, independente dele querer ou não, o bagulho vai ser instalado, reinstalado, reconfigurado. para estar sempre disponível. Aí uma coisa só que pega é que até então, que eu me lembro, pode ter mudado, tá gente, a lista de plugins, MCPs que o usuário
que você define para o tripulante usar, ela era exclusiva, ou seja, o que você definir ali ele pode usar, ele vai usar, e o que não tiver ali todo o resto do universo está bloqueado. Então daí também entra uma parte da gente decidir se a gente vai criar uma blacklist ali ou uma laulist, blacklist, perdão, uma denialist, uma laulist de...
plugins MCPs, ou se a intenção é só instalar o Harness, garantir que o Harness não seja desinstalado e permitir ainda que a pessoa use qualquer outra coisa.
Tá. Se for de segurança esse comentário, Evandro, a gente ainda não consegue aferir se a gente vai fazer denaliste ou aloliste de skills ou MCPs. porque outro outro exercício que a gente tá fazendo era o inventário e a gente tava com o desafio de como que eu consigo pontuaço mas que o
maliciosa ou não ou se ela pode trazer algum problema. Graças ao typesafe ali, eu consegui mapear uma maneira e eu vou testar de como eu posso... basicamente fazer uma modelagem ameaça nas skills em tempo, a hora que eu quiser, ali, a hora que ele faz a chamada do script de validação. Então, eu vou conseguir dizer, por exemplo, se uma skill ali, ela tá gerenciando uma variável, se ela tá...
mexer no condado sensível se ela tá invocando outras coisas então eu acho que não é o tempo da gente dizer de denar lixo ao lado destes de mcps ou de MCPs não, de skills, porque eu preciso testar ainda o que a gente fez de inventário e agora com a parte ali do Jeff ali e o type safe, uma maneira mais simplista de dizer se aquela skill é potencialmente maliciosa ou não, tá?
Mas em algum momento sim. É, só pra constar gente, skill a gente não consegue bloquear, tá? Porque skill nem é um recurso instalável no Harness, ele é só... um arquivo, literalmente. Agora o plugin e os MCPs a gente consegue.
Então essa distribuição do Harness via InfoSec a gente precisa elaborar melhor, não é só liberar mas pra gente ter controle sobre isso a gente precisa ver certinho como que a gente quer fazer e o que a gente quer fazer
É então, porque assim, o horário que tinha, eu não sei hoje porque eu não me atualizei na documentação, mas até três meses atrás... Você só conseguia definir uma lista inclusiva ou exclusiva, ou seja, você conseguia falar esses daqui são os MCPs, desculpa, inclusiva ou exclusiva não, exclusiva apenas. Você conseguia falar esses aqui são os MCPs, esses aqui são os plugins.
que o pessoal vai ter instalado e que eles podem usar, aí eu deploy isso para a organização, beleza? A hora que o Cloud Code carregar isso, se tiver algum MCP, algum plugin instalado fora daquilo, ele remove. Então, você consegue habilitar, instalar, por exemplo, o Harness em todo mundo, mas automaticamente, de brinde, você bloqueia todo mundo.
Isso, de brinde eu vou limpar tudo o resto de todas as máquinas que tiver o cloud pode instalar daquela organização Ah tá, isso vai dar problema É, eu acho que teve uma atualização nisso, que agora dá pra você definir o sim e o não, separado, e daí você não causa esse caos todo, mas é uma configuração nova, eu não estou atualizado sobre ela e ainda teria que ler. Seria bom se ele conseguisse se instalar.
né, sem afetar ninguém, né, que tá usando qualquer outro plugin, e que se tivesse, eu acho que no máximo uma física é que a gente pudesse bloquear o que a gente não quer, mas não significa que a gente bloqueie aquilo que a gente não sabe que a gente quer bloquear ainda, não sei se entendeu, sabe, porque senão a gente, existe um universo tão grande de coisas que senão a gente vai acabar bloqueando coisas que estão inovando às vezes e...
Por excesso de bloqueio a gente barra, sabe? A gente não consegue sair de lugar. Não, justo. Faz sentido. É, tipo, eu acho que no momento seria permissível, porque se a gente... Cria a obrigatoriedade do Harmony e bloqueia outras utilizações de outras coisas, tipo...
Mesmo que o Harris possa ser bom, ele cria um atrito ali que vai ser ruim.
é sobrar a planinha aqui né tipo olhando para o nosso fluxo é isso aqui é uma visão que eu resgatei aqui Oi, Ivano. Então, o XI não tá aqui, mas é porque eu tava usando isso aqui pra mostrar pra Code Rabbit. Tranquilo. Mas, na verdade, o XI tá mais importante do que o Code Rabbit aqui neste momento.
Aí, se a gente olha para os AI loops, né, tipo, a gente... Até semana passada, a gente estava bem focado ali nessa questão dos AI Reviews e o AutoFix aqui, né, que a gente está querendo incorporar também com... o zelador e tal, o Vicorel até compartilhou ali um dash de métricas dele pra gente chegar nessa validação funcional em um ambiente de preview.
Só que aí com mais pessoas, mais times utilizando o Harness a partir de semana passada, a gente viu umas oportunidades no fluxo de implementação, no development loop aqui. Acho que vocês não participaram, foi o Aleph, o Manu e eu, a gente participou de um refinamento lá no Emporso mesmo, em cima do fluxo do Harness. Principalmente dos comandos plan e task, a gente viu diversas oportunidades ali para otimizar o fluxo de implementação, seja em velocidade de implementação mesmo.
E também de consumo de tokens. Talvez o Alph consegue até trazer uma visão ali do que a gente discutiu e tal. Mas aí semana passada a gente definiu alguns épicos, alguns entregáveis. em cima dessas melhorias, que aí o Aliff chamou de ondas, semana passada e essa a gente tem trabalhado na onda 0 e 1.
São oito anos, né? Tipo, se contabilizar zero. E a gente tem essas atividades aqui olhando pro... para otimizações do Harness em si, só que aí foi até uma... tive um papo com o Aurélio semana passada... corredor ali, não seria interessante a gente focar somente em evoluções do Harness, concordo também, e a gente focar...
em otimizar mesmo, automatizar esse fluxo que a gente quer, né? Tipo, depois do Harness aqui, o desenvolvimento, tem a etapa de review, a gente entrega. o entregável ali numa validação em preview, aqui eu acho que a gente depende um pouco de foundation para ter esse ambiente ali.
para depois também ter esse momento aqui de hypercare, né? Tipo, depois do deploy, ter essa questão do rollback automático. Semanticamente a gente fala, né? Tipo, ah, não é rollback automático, é... Tipo, é um call forward, mas a essência é essa, né? Tipo, deu um problema em prod assim que subiu, como é que a gente reverte pro estágio anterior da aplicação?
Então, assim, a gente...
Falou alguma coisa? Não, não, eu tô sim só, desculpa. Ah, de boa. Então assim, eu acho que na Factory a gente... Com o Manu de férias só tá o Aleph e eu aqui, né? O Aurélio e o Evandro, eu acho que vocês conseguirem ajudar em alguma coisa, mas eu sei que vocês também têm outras demandas.
Mas seria muito interessante e importante se a gente destravasse esse cara, sabe? Tipo do... Beleza, entregamos um código... entregamos ele para revisão, o Maia revisou, fez o aprovo técnico ali, e a gente chega com essa implementação no ambiente de preview.
Aqui com certeza tem oportunidade de automações com agentes validando preview e tal. Só que nesse momento se a gente chegasse só para o humano validar um ambiente de preview seria... maravilhoso, sabe, pra pensar nesse fluxo agêntico, aí eu queria entender mais ou menos o que que...
O que que falta pra gente destravar esses caras, sabe? Tipo, eu sei que a gente fez diversos avanços com o Chi. É... O zelador também eu acho que ele... pega muito essa função do agente autofix ali, né? Tipo, se uma solução de Code Review, ela faz apontamentos de melhorias, eu...
Eu tenho a impressão de que o zelador seria esse cara, pra fazer as correções autofix ali. É... não sei o quanto ele já estaria preparado, né, pra... para receber esse tipo de coisa, ou ele já faz isso ali também, com chi e afins, para a gente chegar nesse cara aqui, sabe? Não sei o quanto que a gente conseguiria avançar essa semana.
alguma coisa dessa. É, sobrou outro fixe ali, o Zelda 1 não tá preparado não, tá, assim...
Ele faz, assim, a primeira parada é questão de configuração, ele está restrito somente ao usuário do próprio agente. Então, se for um PR de um usuário humano, ele não executa o autofix, ele não executa o agente looping, sabe? foi feito para possular somente dentro do próprio usuário e habilitar ele, teria que mudar algumas coisas de configurações e teria que pensar em uma estratégia de...
de roll-out para ir testando, né, porque nos projetos que ele tá rodando ele tá funcionando já, mas se for habilitar em todo mundo, nem todos os projetos funcionam de imediato. Por quê? Porque o agente que compõe a pesquisa do Docker Compose é muito bem organizado dentro do próprio repositório.
para ele conseguir subir as dependências e rodar os testes automatizados dentro do próprio container. Então, se ele não estiver ali, ou seja, ele vai quebrar e não vai conseguir passar do loop. Por isso que o rollout não dá pra ser massa de uma vez só, talvez tenha que ir por pedaços. Mas assim, daria, tá? A gente pode ajustar pra fazer esse lumpen aí, tá? E aí tem o dashboard de custos que a gente consegue acompanhar.
E o X também tem um autofix, não é, Evandro? Uma função ali? Tem, tem, foi baseado justamente no zelador, só que assim, eu nunca usei porque a gente sempre focou na review. Então seria caso de tentar usar e ver se tiver quebrado, daí eu dou um pouco de atenção para arrumar isso daí. O ponto de atenção do auto-fix do XI, é que se a gente colocar o XI para fazer a aprovação de PR, o XI perde a capacidade de aprovar o PR.
Ele vira mais de um contribuidor. Porque ele vira um contribuidor e aí o review dele só serve para dizer que está ok, né? Então, se a gente quiser o fluxo automático no futuro, até por enquanto não precisa, porque a gente sempre tem uma energia de humano lá, né?
Mas eu acho que pode ter que só saber dessa limitação aí no futuro. É, mas eu acho que isso acaba não sendo um problema, né, Aurélio, porque, em teoria, se o X vai lá e arruma, certo, se ele vira contribuidor, a prova dele não vale a maior nada. Só que ele vai, teoricamente, continuar funcionando como se isso não fosse verdade, né, ele vai fazer os reviews ali, vai postar os comentários como se ele ainda fosse só o reviewer.
Logo, se ele der um aprove, em teoria ele não achou nada, então em teoria a carga cognitiva que o pessoal fazia review no PR deveria ser menor, não quer dizer que é necessariamente menor dependendo do PR. Se ele quiser o fluxo automático no futuro, ou ele, esse autoflux que ele já bloqueia, tá? Sim, sim. Mas é no futuro, é só pra ficar no radar.
É, até lá também a gente pode repensar ali o zelador, fazer o rollout do autofix que a gente falou e aí não sai mais um problema. E pensando no roadmap do zelador, Aurélio, que eu não sei como é que você tinha pensado, né? Se, tipo, sei lá, um roadmap de features dele, tipo, qual que seria o...
o escopo definido dele, você acha que para a evolução desse produto, porque o zelador acaba que ele é um produto, hoje em dia, né? sairia um pouco do que você pensou originalmente o livro pra ele eu não tinha pensado para Nesse ponto de realização permanente era mais dentro do seu próprio flow, tanto é que ele é bloqueado só para ligar com o próprio usuário.
mas é algo que a gente pode fazer uns testes e evoluir, tá? E ver se faz sentido, ver se funciona ou não. Tem que testar em algum repositório, tá? e até, por exemplo, e aí tem que ser um ou outro, ou vai ser o zelador fazendo o autofix ou vai ser o chip porque senão os dois vão entrar em concorrência e aumentar o custo mas assim, por mim eu não vejo problema não, eu imagino que até o zelador deveria evoluir para mais coisas
Aí eu devolvo pra você, Wander, que é pensando no XI agora, tipo... Faz mais sentido ele virar uma ferramenta especializada em Code Review, fazer os apontamentos, ou a gente... evoluiria ela pra fazer esse autofix, que eu imagino que até pra questão de, tipo, a minha auditoria seria legal um agente diferente fazer o fix do agente que fez os apontamentos, né?
Olha, eu pessoalmente acho que vale a pena investir nela sendo um review antes de qualquer coisa, tá? O motivo dela ter um autofix ali é porque em make em paralelo eu acabo fazendo algo parecido. E a ideia era ser um substituto do CodeRabbit, e o motivo pelo qual eu foquei em ter no começo ali um autofix mínimo era porque o CodeRabbit tinha essa função, embora...
Eu, pessoalmente, nunca tenho usado o autofit do Codraft Ou seja, eu não gostei muito da maneira como ele faz ali Eu entendo porque ele faz daquele jeito hoje, mas não gostava muito de algo mais fluido, mais simples de usar Que a gente tivesse que criar uma péssima de pele
Vou fazer o merge da PRB em cima da PRA, pra depois fazer o PR pra Master, enfim. Então assim, acho que hoje o Autofix tá muito... do XI, tá muito assim... Tá lá, mas não é o foco.
Desculpa. É...
Eu lembro que eu ia comentar, mas ele estava falando do Sheeran, deixa eu fazer outra coisa aqui, mas assim, em tese eu começaria com o Sheeran, com o autofix, independente das limitações dele que ele possa ter no futuro, porque ele já está funcionando ali, e eu não dependo de docker com bose, é mais rápido de liberar.
E aí o agente Lopers testaria em um... e algum outro projeto um pouco mais isolado, verificando como vai funcionar, se deveria ou não fazer o autofix. Lembrando que o CHI já é um produto com um pouco mais de estrutura, o Agente Loop é algo feito em casa também. Então, aí vale comparar também o custo, quanto que custa cada autofix, por exemplo. Independente se seja projeto diferente, mas dá para ter uma ideia de como é que vai lidar com o custo entre cada um.
Tá, então pode ser mais rápido a gente seguir com o XI pensando em entrega de valor mais rápido, essas coisas, né? Não pensando em custo... que é a coisa que a gente precisa pensar ali.
Aí dúvida, Evandro, como que você tá de demandas aí de infosec e afins, né? Porque eu imagino que demandaria algumas evoluções do CHI pra gente conseguir... avançar esse carinho aqui, né? Me perguntaram quanto tempo demoraria pra fazer o handoff do do XI e do que quer que você tivesse comigo aqui na Factory
E assim, hand-off não quer dizer que eu não vou trabalhar mais naquilo, só que tem alguém totalmente inteirado do que eu tava fazendo Do ponto que se eu tiver que tirar uma semana de férias, a Factory não para naquele quesito, tá? É isso que eu tinha combinado com a Faro
Eu tinha falado duas semanas, mas assim, isso não foi colocado em pedra, não foi escrito na pedra, e se tiver que mudar, a gente muda. Então, o foco tá sendo fazer uma transição limpa do que eu tava trabalhando na Factory sem prejudicar ninguém, nem os planos da Factory, pra começar o tema de governança ali que é um negócio que o Sérgio tá...
Meio desesperado e preocupado com... tá, então, eu acho que a gente pode falar de duas semanas a quatro semanas Dependendo do que for necessário pra gente chegar no... no mínimo integrável aqui da Factory. Pra dar um status de como tá o XI. O XI tá completo e em staging, que o que nós precisamos agora...
É um pouco de feedback no sentido das reviews dele, pra gente conseguir fine-tunar ali, ajustar a instrução de organização geral Ou corrigir algum problema de fluxo que ainda possa estar acontecendo Ele tá ignorando as reinstruções de comentário, etc e tal. Em paralelo eu tô fazendo duas coisas. Uma que eu tô complementando a observabilidade. Já tinha ali todas as métricas que foram lançadas na última versão.
Mas em vista do que o Aurélio publicou ali com integração do Datadog, eu acho que é mais fácil dar acesso para o pessoal de custo pelo Datadog do que pela própria dashboard do XI. Pra nós, aqui na Factor, a gente acessa direto pelo dashboard, tem muito mais detalhe, mas, sei lá, pro time de FinOps, pra quem quer que seja mais que a gente tem que mandar um link pro pessoal acessar
Pelo Datadog faz bastante sentido e fica fácil de ver, então eu estou colocando isso agora no Steam Staging Em paralelo eu estava trabalhando numa iniciativa para ajudar... ajudar não, né? Pra tornar a ferramenta mais útil pra casos de infraestrutura como o código porque hoje uma das coisas que eles
se debatem um pouco ali, é conseguir extrair o site da AWS, e a integração que tem de MCP funciona para quase tudo, exceto a AWS, que a AWS usa o seu próprio método de autenticação e assinatura. Porque não dava pra eles usarem o comumzinho, o mil-better-topping, que todo mundo usa Então essas duas coisas que eu tô trabalhando no momento
Mas assim, aí eu quero ouvir de vocês também o que vocês acham, se vale a pena improvisar alguma coisa ou se em vista dessas duas vale a pena pausar uma e começar o autofix, refinar ele, o que vocês acham
Então, esses pontos que você trouxe, eu acho que eles são mais lapidações, refinamentos, tipo de um fluxo já está funcional e tem melhorias, enquanto o autofix na minha visão ele ainda é... da Embrionário e...
Tipo, um must-have pra gente conseguir sair do outro lado com essa validação de preview, sabe? Uhum. Então... Não sei vocês, mas o que eu penso é que talvez se a gente evoluir isso, o autofix... Talvez a gente já teria uma V0, uma V1 ali para esse asset técnico para o ambiente de preview e depois a gente poderia olhar de volta para trás ali.
para pavimentar o que já foi construído do X, sabe? Em questões de melhorias e afins.
Olha aqui a Aurélia.
Ah, eu penso da mesma forma de, tipo...
O fluxo hoje ainda, a gente tem essa trava ainda de revisor e de autofix, é um ponto também do CodeRabbit, quando eu testei o autofix dele... ele gera bem menos comentários, sabe, tipo, então parece que o fluxo fica mais fluido, a gente vai, a gente perde o auto-aprovo ali nos replos tier 3.
mas não fica aquela... aquela ida e volta de treds ali, sabe? Então pode ser que o XI, revisando o fluxo, seja mais fluido.
Tá. Beleza. Agora deixa eu até perguntar uma coisinha mais detalhada pra eu orientar a feature. A gente sabe que por padrão a Luxi tá gerando muito mais comentário, né, tipo, de duas a seis vezes mais comentário que a CodeRapt. Por padrão, o XI está rodando no terceiro modo de avaliação dele, que é o minucioso. Tem três níveis, o minucioso, o...
Vamos dizer assim, o médio, mediano, e o cara assim que tá olhando por cima, o quick. Qual que deveria ser o padrão de fato? Porque, só para dar um contraste, o minucioso ele vai levantar, não necessariamente vai travar, mas ele vai levantar pontos de nitpick, por exemplo, de estilo de código, de...
Pô, você escreveu que era 10 módulos e tem 8, sabe? Comentário de código, ele vai implicar com essas coisas também. Qual que deveria ser o padrão?
Isso não tem a ver com aquele doc que a gente estava discutindo lá de quais tipos de apontamentos do Xi ele deveria passar ou não passar? Tangencialmente relacionado, sim, porque aquilo lá é a parada de o que bloqueia e o que não bloqueia, o aprove do Chico, beleza? Mas essa configuração que eu tô falando de três níveis, é o quão...
o quão prolixo, o quão verboso o x vai ser, por exemplo, se ele encontrar uma incongruência em um comentário de código Ele vai levantar isso num request changes, não necessariamente ele vai bloquear e não dar o approve, por causa daquela parada dos níveis. Se for, por exemplo, dois comentários...
nível informacional, de estilo de código, ele vai dar o aprovo, mas ele vai lançar um comentário na thread da PR, no modo minucioso. Agora se, por exemplo, estiver rodando no modo rápido... Ele nem vai postar esse comentário sobre estilo de código Ele só vai postar, por exemplo, coisa de médio pra cima Entendeu? Isso é pra dar um exemplo
Eu acho que na minha visão, pra início de teste, eu acho que ser menos minucioso é melhor, tipo... Que aí, por exemplo, eu acho que pros primeiros testes o dev vai ter que olhar o PR ainda, então, pô... O XI tá deixando passar muita coisa e é um feedback que a gente poderia travar mais ele, sabe? Então, eu penso assim. Ou no repositório que você acha que isso tem que ser um pouco mais pesado, você muda no xi.em, não é?
Também isso. Tá, beleza.
Não, eu ia dizer que eu só constaria o que é extremamente irrelevante.
Tipo, ser menos chatão nesse momento não vale a pena. Pode crer. Então acho que faz sentido eu trocar o padrão dele pro rápido mesmo. Porque daí resolve um pouco isso de muita thread, muito comentário na PR, que muitas vezes é necessário, e também vai ajudar na parada do autofix, que é menos interação pra ele ter que lupar e arrumar.
Beleza! Boa! É... aí sobre essa... Esses pontos...
Com o Manu de Férias, você topa ainda participadas deles, Hernando?
pra gente ver se a gente consegue avançar com esses... Só pra pegar um update mesmo das coisas. É porque, só pra dar um contexto da parada de governança, eu sou o primeiro do time, então assim, não tem time pra fazer date. É o normal, por mim eu posso sentar aqui tranquilo Boa, é porque eu não sei onde que você mapearia, né, tipo, essas evoluções e seria o bom?
aqui ou em algum borde separado, mas talvez a gente poderia criar um episódio aqui. Oi? você fala? É, do XI. Ah, não, eu continuo fazendo aqui no TSDA mesmo. Ah, tá. Que aí a gente poderia mapear essas atividades. dentro do época do chique aí eu acho que pegar as notas da reunião aqui pedir para o Claudinho gerar uns uns épicos para nós hum hum
E pensando nas evoluções do Harness em si, Aleph, você acha que todas essas ondas cabem essa semana ou é muita coisa?
Olha, pelo ritmo que eu tô indo aqui, eu tô começando a onda 2, e eu acho que essas ondas são mais chatas de... E questão nem de testar, mexe mais com o script, mais a arquitetura ali por trás. E eu também tô rodando uns backtests pra ver como tá agora e depois que a gente rodar a onda 6.
para ter comparativo, mas...
Eu acho que até metade da semana que vem a gente consegue fechar isso tudo.
Um pouquinho é dia 30, né? Acho que é um prazo bom, final do mês.
Fala aí, Aurélio. Eu ia comentar...
o que tá rolando na comunidade, tá? Fora da credite, tá? Diz todos que estão mostrando que... O Harness, Harness Loop, sei lá, qualquer coisa do gênero, Graffiti, G&G, coisa assim. Tudo isso está virando ruído para o LLM e está entregando menos valor do que deveria entregar.
Não estou dizendo que o nosso Harness aqui talvez seja assim, mas eu acho que vale um aprofundamento disso no mercado, que o excesso de orquestração, de orquestração e fluxo e pontos aí assim estão gerando mais problemas do que benefício. Isso considerando que a gente está usando modelos de fronteiras, esses modelos de fronteiras
quase, ele tá atrapalhando mais do que benefício, tá? Isso o rádio, no geral, no mercado, tá? Então, não sei, vale um ponto pra gente ficar alerta aí, tá? Ver se isso é verdade, se a gente, às vezes, não tá super otimizando o nosso harness, porque a gente tá pegando vários feedback de vários pontos, né?
E ver se isso não tá comprometendo ou atrapalhando mais a gente do que benefício, tá? Então... Queria só deixar isso aí pra pesquisar aí, que tem bastante assunto desse aí na comunidade de Rolando, tá? Boa. A internet se topa, né? Deixa eu ver o nome da mão que eu tô saindo pulando.
Acho que a gente tem alguma coisa econômica que o Aleph fez, mas talvez a gente precisasse criar um padrão de benchmark da mesma tarefa, por exemplo, do mesmo fluxo sendo testado no nosso Harness. em um super powers cru, por exemplo, naquele spec.md, naquele spec kit cru também, sem alteração nossa e ver tanto a quantidade de consumo de token quanto o resultado, né?
E aí a gente pode até usar esse Jev novo da TypeSafe justamente para dar o veredito de se o bagulho atingiu a rubrica ou não. sem ter o viés ali da galera
Eu recomendaria criar um projeto...
um GitHub demo só para testar, tá? Sai do ambiente normal nosso internacional, tá? Pega um projeto, crie uma aplicação Kotlin ali, básica, né? E estrutura alguma coisa para criar coisas automáticas para testar esses benchmarks, né? Eu acho que é mais interessante do que pegar aí um projeto que está sofrendo alteração o tempo inteiro, sabe?
Ou alguma coisa que está sempre em mutação, e aí o benchmark que eu faço hoje não é o mesmo que eu fiz ano passado. Sim. É algo tipo clictas demo que você fala, não é? Isso, algo que liga a demo só para testar o processo. Que assim, que a hora que vocês finalizem o benchmark, você não precisa mergear isso, ou você sabe que o estado da master, do estado inicial, é o mesmo de hoje, é o mesmo da semana passada, é o mesmo, sei lá, de seis meses atrás em termos de projetos, sabe?
O que fica mais fácil para testar. se teve muita alteração ou não, né? Agora, em vez de testar isso no projeto de carteiro, todo mudando. Ou seja, o código de hoje não é o mesmo da semana passada. É, porque se você mudar o baseline, você não consegue comparar dois benchmarks, né? Você está comparando duas coisas diferentes Tá, então acho que também vale criar um projeto aí para fazer o benchmark, né? Vale a pena
no próprio Harness a gente já tem meio que essa iniciativa, a gente tem... hoje tem 10 testes lá e aí tem dois projetos dentro dele, tanto um de front-end quanto um de back-end em Kotlin então já tem meio que uma esteira que roda esses testes, sabe? Só que eu acho que ainda falta uma estrutura melhor de entender como são feitos os benchmarks de mercado.
Eu acho que tá muito raso ainda, mas a gente já tem, sabe? Tem uma CIA, inclusive o PR que eu pedi pra você aprovar, Ivan, é basicamente uma rodada de três repetições ali de... tarefas específicas, para a gente ter a baseline, e após essas tarefas que a gente vai fazer, a gente rodar de novo e entender quanto que foi de ganho.
Entendi. E isso daí tá dentro do repositório do Harness, né? Tá dentro do repositório do Harness. Tá. Eu acho que vale pegar o que a Aurélio falou ali e extrair eles pra um repositório de demo dentro da organização. E aí a gente chegar num estado ali minimamente estruturado, do que parece ser uma aplicação nossa e aí fazer, estabelecer o benchmark. Aí a gente pode dar uma olhadinha no mercado, ver como o pessoal tá fazendo isso com aqueles benchmark de A.
E pegar esses três mais famosos aí, o Super Powers, o Spec Kit, padrãozinho, limpo, né? E algum outro pra comparar com o nosso. Boa, entendi. é sentido sim é ou se não quiser começar a aplicação no zero tá pega uma aplicação que já existe e a gente copia a estrutura de dados de uma aplicação própria tá
Tá, tá. É, mas se o Paulo já criou um minimamente parecido ali, acho que dá só pra estar aí e usar o que ele já fez já.
Boa. Beleza. Então tem um pouco de trabalho para essa semana e para a próxima. Ok. Gente, eu vou precisar sair aqui, tá? Falou, Aurélio. Valeu. Na verdade, eu não consegui sair porque eu tinha uma reunião com a Fá 15 minutos

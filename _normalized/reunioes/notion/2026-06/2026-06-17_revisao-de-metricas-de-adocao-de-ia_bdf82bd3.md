---
title: Revisão de Métricas de Adoção de IA ‣
date: 2026-06-17
datetime_madrid: "2026-06-17 17:58"
datetime_brt: "2026-06-17 12:58"
source: notion-meeting-notes
notion_page_id: 382ed3be185b80eda222f6c0bdf82bd3
notion_url: "https://app.notion.com/p/382ed3be185b80eda222f6c0bdf82bd3"
series: Avulsa
type: Alinhamento
language: PT
topics: [IA & Agentes, People & Times, GitHub & AppSec]
people: []
has_summary: true
has_transcript: true
transcript_words: 5292
raw: _raw/reunioes/2026-06-17_revisao-de-metricas-de-adocao-de-ia/notion-bdf82bd3.md
raw_id: reu-2026-06-17-revisao-de-metricas-de-adocao-de-ia
---

# Revisão de Métricas de Adoção de IA ‣

## Resumo

### Tarefas
- [ ] Divulgar o dashboard de métricas de adoção de IA para todos os engineering leads
- [ ] Realizar conversas com embaixadores dos seis squads com menor adoção (Platform, Dataproc, Cartão de Crédito, Factory6, Information Security, Insurance Ecosystem) nas próximas duas semanas
- [ ] Coordenar atualização mensal da planilha PPMA com usuários do GitHub, tribes e squads
- [ ] Criar agrupamento "desconhecido" para usuários não mapeados na planilha
- [ ] Investigar discrepância entre 173 devs ativos no dashboard vs 260 na planilha da Lívia
- [ ] Coordenar com Rafa sobre enriquecimento do evento no Request Analyzer com informações de tribe do autor
- [ ] Centralizar o conceito de Inner Source para discussão com PPMA
- [ ] Avaliar impacto do Inner Source no processo de PI Planning
- [ ] Organizar local para gestão de arquivos HTML (coordenar com Carol e envolver Leandro Rácia)
- [ ] Integrar métricas do AndBank no Request Analyzer (conversa com Tarcísio e Thiago)
- [ ] Ajustar cores do dashboard (remover vermelho, manter verde com percentuais)
- [ ] Considerar reconhecimento de times com melhor adoção no próximo All Hands
### Progresso
- **Dashboard de métricas pronto para divulgação**
	- Adoção de IA nos últimos 30 dias: \~65% de PRs com AI Assistant
	- \~1,3 milhão de linhas de código escritas por IA (74% do total)
	- 173 desenvolvedores ativos nos últimos 30 dias
	- Métricas incluem velocidade, qualidade e AI adoption, comparadas com média da Creditas
	- Baseado em padrões DORA Metrics
- **Evolução da adoção**
	- Tendência positiva desde rollout, chegando a \~70%
	- Exemplo: Cartão de Crédito subiu de 30% (média 30 dias) para 73% (última semana)
	- Métricas começam em 7 de maio (rollout do mecanismo no Request Analyzer)
- **Expansão para produto e design**
	- Produto começou a montar especificações no Jira usando IA
	- Novo Design System apresentado no All Hands, preparado para uso de IA
- **Fonte de dados**
	- Usando planilha do time PPMA (coordenado com People) como fonte mais atualizada
	- Planilha versionada mensalmente pelo PPMA
### Bloqueios
- **Limitação das métricas de AI Adoption**
	- Métrica atual identifica commits via Claude Code, mas não garante que todo código foi escrito por IA
	- É um bom proxy, mas requer validação complementar com feedback dos embaixadores
- **Gestão histórica de mudanças de pessoas entre times**
	- Sistema atual usa visão do squad presente, não rastreia histórico de movimentações
	- Necessário enriquecer evento no Request Analyzer para capturar tribe do autor no momento do commit
- **Fonte de verdade para mapeamento dev/GitHub/tribe/squad**
	- Falta centralização e padronização da informação
	- Gap entre usuários mapeados (173) e total na planilha alternativa (260)
- **Coordenação do conceito Inner Source**
	- Desenvolvedores já resolvem dependências de outros times diretamente
	- Necessário oficializar e entender impacto no PI Planning
- **Gestão de arquivos HTML dispersos**
	- Times criando HTMLs para dashboards sem repositório centralizado
	- Dificuldade de descoberta após um mês

## Transcrição

Tchau, tchau.
Opa!
E aí, Rafa?
Bom demais? Tudo bom, tudo bom demais, né?
Foi, eu pra variar, segunda reunião quatro falôs e segunda reunião que eu tô de primeira fechada e que eu tô comendo. Ó, eu também tô almoçando, tá? Eu já tomei café da tarde. É, é outra vida, né? Não, não necessariamente é bom. Não. Pô, você tira a sexta, Aurélio? Oi?
Você tira sexta? Sexta, não. Não dá tempo. Teoricamente, são três horas da tarde aqui na Espanha. Rafa, pro cara ganhar cem mil mesmo... cem mil euros mês não vai não vai deixar de trabalhar na sexta né e não se alguém se você tiver essa pessoa tá ganhando cem mil euro por mês a pessoa tá vendendo a alma já aqui e tem que trabalhar 24 horas por dia sempre ser disponível
Cara, a diferença da pessoa que ganha 100 mil euros por mês para a que ganha 200 É que a que ganha 200 tira a cesta, cara É Ah, então, aí tá, a de 200 tu tira a cesta, certeza que... o nossos amigos para ela tem um tempinho Oi Dani tudo bem Beleza ouviu falar de 100 mil por mês eu quero é o
não é que a gente almeja né o Aurélio aqui né então a gente tá almejando ali o bom dia pessoal no topo ali tudo bem boa tarde na verdade
Então o KPI é o Aurélio, né? A meta é o partanar do Aurélio. Essa é a meta.
Não tem nada a ver com essa não, gente.
Mais que trabalhando, não trabalhando na cesta, né?
Não, eu trabalho nas sextas, gente. Você não. Na verdade, eu trabalho 24 horas quase, tá? Você trabalha sexta, domingo... Sexta, domingo... Qualquer dia eu tô revisando o IPR, mandando mensagem de slack... É, é isso aí.
a minha irmã conseguiu ela mora em Amsterdã ela conseguiu negociar lá trabalhar quatro dias Tipo, ela ganha um reduzido de quem ganha, de quem trabalha cinco dias, mas ela tá com pequenas as coisas, então ela... O ponto é que algumas empresas na Europa funcionam, mas depende do tipo de modelo de trabalho e como a empresa trabalha.
Por exemplo, pra quem não acredita, cara, não dá pra tirar... pra trabalhar quatro dias. Porque... teoricamente, tem muita coisa rolando ali e o pessoal não espera. Tipo, sempre marca alguma coisa, critica num dia que você deveria estar com fome. Boa tarde. Boa tarde, cara. Pessoal, vocês estão me escutando?
Agora sim. Ah, não, beleza. Eh, atrasou meu almoço aqui, um minuto, eu tô chegando, eu tô chegando em casa. Podemos começar? Sim, vamos lá, temos meia hora, não? Beleza, aí só para a gente setar aqui a expectativa alinhar com vocês. Bom, nem vou falar que foi eu, mas foi o Dani basicamente, fez todo o trabalho aí. A gente estava preparando as métricas para fazer o acompanhamento da adoção de AI.
na Acreditas como um todo então o Dani trabalhou nisso e eu acho que também aqui tem muitas já métricas interessantes para o trabalho que o time de Foundation está fazendo e o Rafa que é para conseguir matar o Cold Quarant, então por isso que eu adicionei você. Para vocês pegarem um pouco de contexto, ver o que já tem pronto. E a ideia é a gente validar com vocês aqui a visão.
E também a gente, a partir dessa validação, já compartilhar com as lideranças de engenharia para que eles tenham mais a Orne também ali na frente, a FISA, a gente começar a mostrar para eles que eles também vão ser... começar a ser cobrados ali com as métricas de adoção e afins, e a ideia é a gente criar o awarding dos times também a partir dessa semana eu e o Dani a gente tá conversando, a gente vai começar a se aproximar das áreas que estão com...
com menor adoção. Acho que a ideia é validar com vocês a visão inteira, pegar alguns feedbacks, a gente melhorar o que precisar melhorar e a gente já divulgar. as métricas de acompanhamento. Aí, Dani, passo para você, se ninguém tiver perguntas, para você mostrar o que a gente tem.
Beleza!
Eu vou mandar, vou compartilhar a tela, mas eu vou mandar o link também, que o Aurélio apoiou nessa. O link já está disponível para acesso.
Qual que é a visão aqui? Vale falar que esse aqui tá virando meio que um produto de análise de métricas de engenharia. Ao longo da semana passada, retrasada, fui pegando inputs tanto do Thiago, do Aurelio, outras pessoas para... Talvez seria legal ter essa métrica aqui, seria legal ter uma ou outra, então isso aqui é uma visão viva de análise aqui de métricas. Tem um panorama geral aqui, que é mais uma visão executiva.
que é o histórico dos últimos 30 dias, em relação à adoção de I.A. dentro da Creditas. E aqui é a noção de IA, né? São pull requests que tem a label AI Assistant, vinda do Cloud Code. E se a gente olha aqui, né, passando um pouco... Um beijão.
Não sei se está muito pequeno, mas nos últimos 30 dias, a gente tem cerca de 65% de AI adoptados por requests. realizar os decretos. Nós temos cerca de 1.700 linhas, deixa eu só atualizar aqui. Na verdade, é, tipo, cerca de 1 milhão e 300 linhas de código escritas por IA, isso aqui, se a gente pega o share...
É cerca de 74% do total de linhas de código adicionadas ou removidas dentro desse contexto. Tem algumas métricas da hora aqui, de Read Time, Dependent Frequency, CFR e número de PRs mediados no mês.
O que que é CFM? Change Fill Rate Ah, tá. Tá levando ele de botão. É, vai misturando.
É, tem alguns pontos aqui que eu acho que a gente ainda precisa evoluir, mas uma visão geral seria essa. Daniel, uma pergunta. Quando falamos de que o percentagem do AI Adoption, AI Assisted, O que quer dizer isso? Entendo que pode significar muitas coisas. Uma coisa é fazer um pull request entoando 100% com IAA sem entrevista humana.
Outra coisa é usar agentes em determinados momentos do processo, como é a métrica, como é a definição de o que é optar. de A.I. Assistent. Essas são métricas.
O comitê, né, que é a solicitação de mudança do código, ele vai contrair o AI Assistant by Cloud Code. Tem um ponto aqui que eu acho que talvez o Aurélio consiga apoiar mais, que é, tipo, eu sei que o comit foi feito pela trilha do Claude Cold. Agora, se aquele código inteiro foi escrito por IA ou se teve edição linha por fora ou coisa do tipo, a gente não tem essa visão tão clara.
A gente tem a visão de que a saída do código do repositório da Creditas veio por a gente. Ok, entendido. Mas é um bom próximo, o desenvolvedor que está fazendo uso do Cloud Code. é que o commit é feito pelo Cloud Code, não? Vou implementar aqui, Ricardo. Acho que esse é o ponto mesmo. Aqui é mais um próximo, porque a gente não consegue ter certeza se a pessoa está seguindo aquele fluxo de desenvolvimento que a gente gostaria.
mas esse é um bom indício que eles estão. Aí o que que a gente precisa fazer, por isso que é importante a gente conseguir compartilhar isso daqui com todo mundo, para que as pessoas garantam que eles estão trabalhando no novo formato e afim, e tal. É um pouco o que a gente vai fazer, mas a gente vai ter que ter conversas com o time a time, né?
Complementar isso com o feedback dos embasadores. Os embasadores que estão dentro dos times têm visibilidade de como está verdadeiramente mudando a forma de trabalhar. se realmente está sendo usado, adaptando, evoluindo a realidades, podemos ter um input complementário mais qualitativo.
As métricas são bem interessantes, a tendência é boa, a curva desde que fizemos o roll-out foi adereçada, estamos a 70% e mais, etc. E na parte de esquerda temos ainda alguns esquadrões que precisam de acompanhamento. Curiosamente temos uns quadrados. No espanhol falamos que en casa del herrero, cuchara de palo. Não sei se vocês entendem isso. É normal. A mesma expressão, Sérgio.
Pessoal, deixa eu fazer um comentário rápido, eu tinha falado pro Thiago também, o rollout harness não foi esse 4 de maio ali, o rollout harness é mais pra frente, a gente já falado sobre isso, né? Eu esqueci de passar o feedback para o Daniel para a gente marcar quando a gente fez o rollout com todo mundo, mas essa daí é a data do rollout, se eu não me engano, né, Daniel?
É certo, mas não é tão importante essa curva, a tendência, como estamos progressando. Ainda temos recorrido para passar de 70% e algo, tentar estar perto de 90%. Mas é claro que o trabalho para alcançar isso é acompanhar esses esquadrões da parte de Abaixo.
Se tem relação com o Harness, não tem relação com o Harness.
E desculpe, pessoal, se eu tô atravessando, que eu tô pelo telefone aqui, e eu acho que isso é uma parte só do trabalho, né, porque a gente, pra poder medir a adoção, à medida que a gente levar pra outras coisas, pro... para o gira e etc, a gente vai conseguir medir a adoção do processo como um todo, acho que é um bom primeiro passo, mas depois a gente tem bastante ainda para poder...
avaliar o quanto a gente está realmente usando o novo jeito de trabalhar da Acreditas, né? A medida que a gente expande isso para produto, design também.
E na verdade a gente só, desculpa Rafael que você tá com a mão levantada, mas só pra fazer um comentário muito rápido, a gente já tá expandindo o produto, já começou com o processo de montar as especificações direto no Gira, a gente começou isso na semana passada, retrasado, usando o IA.
E design, eu acho que foi apresentado hoje de manhã, inclusive, no All Hands, o novo Design System, que foi um trabalho junto com engenharia, o Design System está cada vez mais preparado aqui pra gente poder usar IA no processo de design também em front, tá?
Então teve uma apresentação no All Hands hoje sobre isso.
Perfeito, eu acho que isso é o caminho pra gente poder medir a adoção do novo jeito de trabalhar com o mundo todo. É que aqui eu entendi que eu falo da engenharia dessa conversa, né, essa métrica aqui. Não, não, tudo bem. Sim, sim, sim.
Rafa. Boa, eu só ia dizer que as métricas começam no dia 7, não porque a gente não media antes, mas porque no dia 7 foi o dia em que... A Foundation fez o rollout desse mecanismo de metrificação no Request Analyzer, que é a ponte de dados aqui.
Ok, perfeito. Então, a nível prático, eu recomendaria nas próximas duas semanas que temos ainda de junho Esses seis esquadrões que temos na parte de baixo, aí há o Platform, o Dataproc, o Cartel de Crédito, o Factory6, a Information Security e o Insurance Ecosystem. Talvez ter uma conversa com os embaixadores desses esquadrões.
Desde um ponto de vista positivo, não se trata de criticar o que está na parte de baixo. Simplesmente queremos acompanhar se precisa de algum tipo de apoio. e algum tipo de assalto para facilitar os times evoluírem mais rápido, não? Sim, sim, eu concordo, eu tenho um papo aí com o Dani já essa semana que a gente já combinou para a gente pegar e organizar isso a partir da próxima semana a gente ter recorrência com alguns desses times.
É só um ponto que aí, né, Denis, você me complementa aqui, tem essa métrica específica das drives, ela é acumulativa. Embaixo, o Denis acho que ainda não mostrou, né, Denis? Embaixo a gente consegue filtrar e ter uma visão por tribo, por squad, bem no detalhe e tem um acompanhamento que é um acompanhamento semanal.
O acompanhamento semanal, o número semanal, é o que a gente tem que acompanhar um pouco mais próximo, porque essa métrica ali ainda, ela pega um período antes do stack equilíbrio, ela pega 30 dias para trás, antes de a gente fazer o alinhamento. Tem um time ali que, sei lá, demorou uma semana pra adotar e ele tá um pouco abaixo, mas aí a gente conversar com eles também pra eles irem acompanhando esse tipo de...
Essa métrica semanal acho que é a mais interessante que a gente tem agora. Porque poderíamos ver essa métrica por squads para a última semana? Não para os últimos 30 dias, mas para a última semana? Acho que dá para fazer uma adaptação não muito trabalhosa aí na... Ó, Denny. Sim, é, nessa visão executiva não, mas por squares, quando a gente filtra, a gente consegue ver.
Inclusive era até isso que eu ia falar que se a gente olha o cartão de crédito a média dos últimos 30 está a 30% e se a gente olha a tendência semanal desse time. Essas semanas já estão em 73%, então é o calórico que eles aumentam. É interessante ver isso, para ver a evolução da última semana, as duas últimas semanas.
Um ponto que eu gostaria e é mais contribuição de vocês é porque se a gente olha aqui, né? É a quantidade de PRs mediados. tem 173 devs ativos, então foram 173 devs que fizeram algum PR nos últimos 30 dias. Eu peguei como base a fonte... Essa panela aqui que o Ti compartilhou comigo, que tem a relação dos devs e seus respectivos usuários do GitHub, as tribes, quais spreads eles pertencem.
Então, eu tô tirando muito daqui pra plotar aquela visão ali, né? Então, se isso aqui não tiver certo, verdadeiro, aquilo ali também não vai estar E aí seria mais uma contribuição de vocês para manter aquele planilha atualizada ou a gente define alguma outra porque a gente não tem um lugar que é fonte da verdade a gente tem.
usuário do Github, o Spread, a Thrive e a Finsa, então a gente precisa começar a organizar e deixar isso em algum lugar para ser a fonte consultada. Mas ó Daniel, eu acho que vale a gente fazer uma grupamento, tá? Qualquer usuário que tá... que não esteja na planilha, a gente deveria jogar para um grupo, tipo uma drive fictícia só no preço relatório, chamado, sei lá, desconhecido.
para a gente ter essa visibilidade que a gente tem pessoas fora do processo aqui, tá? E talvez, ponto de evolução, que a gente tem 173 usuários antigos. A JAPA da Lívia tem 260, né? A Lívia tem muito... tem... tem as lideranças, enfim, daí só... Só eu falo de onde que saiu essa planilha, tá? Pra mim, essa é a planilha mais atualizada da nossa visão que a gente tem de quem tá em cada Prime Que é a planilha lá do time de PPMA O time de PPMA tá coordenando junto com o time de People
E, de vez em quando, eles pedem pra mim, em maçã, pra atualizar Então, ela seria, pra mim, a visão mais atualizada que a gente tem nesse momento E aí, eu simplifiquei aqui e pedi só pra gente adicionar naquela planilha a visão de usuário de GitHub Porque aí a gente deixa só nesse processo mais centralizado, só pra simplificar um pouco Mas a gente tem que investigar o que não tá vindo pra cá, muito provavelmente
Tá, legal. É aí uma curiosidade.
Aí uma curiosidade, a gente tá fazendo essas consultas de forma dinâmica ou a gente tá salvando snapshots? Eu pergunto isso porque assim, a gente tá tendo bastante mudança, né? de pessoas entre times, a gente tava fazendo, criando, desfazendo times, como é que a gente acompanha o histórico dessas mudanças? Em tese, essa...
Em tese, essa planilha, ela é versionada todo mês lá pelo time de PPMA, salvo engano. E aí a gente pode combinar um processo que a gente faça atualização mensal ali junto com o time de PPMA. Eu vou, eu coordeno isso ali com o Daniel, que estava me ajudando nisso, ou o Morimoto, quer dizer, e aí a gente combina. Agora, no acompanhamento da métrica, a gente não faz um acompanhamento da Squad do passado, quando a pessoa moveu.
Essa é uma visão atual, se o usuário dele hoje tá em, sei lá, em A Factory, e o mês passado ela tava em Alto, eu acho que os pads delas vão contar como em A Factory, que é o histórico dela, né, Danilo? Tenho certeza. É, vai ser a partir do momento que essa drive começou a valer, né? É, por exemplo, aqui assim, se eu criar uma drive hoje, mover 5 devs, automaticamente ela, digamos assim, ela tem 50% de uso.
você nunca tem aberto um pé. Eu acho que esse é o ponto, tá? Mas aí eu acho que... não sei, Rafa, talvez a gente possa coordenar aí e ver como é que a gente pega esse planilho do PPMA, né? Porque eu acho que talvez essa informação tinha que estar sendo no Porrequest Analyzer, sabe? No momento que eu faço um converge, a gente tira uma foto daquele pé e olha onde que essa pessoa tá.
sabe? Aí sim talvez a gente consiga ter essa métrica com precisão, né? Tem aquela label de inner source já também, né? Mas não tem algo específico para qualquer drive da pessoa. Não, ela é patenta do CodeAwner, então qualquer pedra fora do CodeAwner ele considera que é um inimigo sócio. Essencialmente no evento hoje a gente já coloca qualquer tribe do projeto, acho que o gap aqui é entre qualquer tribe do comitter, do autor, enfim, isso é algo que a gente
precisa, bom, já tem um papo do IP a respeito, então, enfim, algo que a gente não tá começando do zero, mas a gente precisa enriquecer o evento com a gestão de tribes, de pessoas e não só de projetos.
Dois comentários. Aproveitando que temos aqui a Masuki Marcos, comentamos ontem no Comitê de Engineering sobre este tema de Inner Source, que é um pouco esse conceito que vem já rodando desde janeiro. Eu não era consciente disso, que os desenvolvedores, em certa medida, já estão tendo a capacidade de resolver as dependências de outros times diretamente dentro do time, sem a necessidade de...
colaboração de outros quatro. Então isso é algo que queremos oficializar mais e promover mais nos próximos meses. Então, o meu comentário até foi que temos que ver como isso impacta no processo de PI Planning. Afinal do dia, PI Planning, o objetivo principal é o estado de dependências.
Então, à medida que vamos ter essa capacidade de resolução de defesas dentro dos próprios times, provavelmente temos que evoluir de alguma maneira, agora mesmo não sei como. Seria bom se vocês pudessem falar um pouco sobre isso de cara a... Não sei se para este API Planning que temos já em cima ou talvez para o próximo dentro de três meses.
Não, eu só ia falar se tem alguém centralizando esse assunto para eu e o IPPMA poder conversar. Comentou Aurelio ontem, mas não sei. Pode concentrar ele nesse assunto que eu te passo todo o conceito por trás desse processo para a gente tentar fomentar mais.
Aí você me envolve também, mas é que eu que levei junto com a Aurélia também, quer dizer, joguei a bomba lá pra gente pensar, mas é que eu acho que é um caminho bom aí, o Aurélia também. várias visões. Eu vou tentar ajudar a dar uma destravada nisso. Até porque eu acho que os meus times talvez sejam os times mais com tecnologias um pouco diferente e eu já estou fazendo uma visão para o futuro.
Entendo que em alguns casos essa possibilidade de inerções é mais complexa e tem algumas limitações dependendo do tipo de âmbito, etc. E outro tema era simplesmente uma subgerência. Como estamos nesse processo de obrigar os times a fazer essa mudança, olhando quais estão piores, por trazer também algum ponto mais positivo, incluso divertido.
Não sei se no próximo All Hands poderíamos ter algum tipo de reconhecimento, por exemplo, o time ou squad que deve ou maior porcentagem em adoção nos últimos 30 dias, ou talvez também o time que fez o maior crescimento de adoção em porcentagem nos últimos 30 dias.
Simplesmente uma ideia prática para ver este processo de mudança também desde um ângulo positivo, de dar visibilidade aos times que estão fazendo maior esforço. vocês é legal acho que é uma uma boa a gente pode pensar em juntos é o que fazer o Rafa que coordenou junto com o Jeff e junto com a Fá, a gente pode... Gosto da ideia, acho que é legal trazer esse reforço positivo para o time. E aí, só antes da gente... Fala aí, Aurélio.
Não, se quiser terminar aí, eu ia falar sobre os próximos passos aqui. É, eu ia pra lá, mas eu só ia perguntar pro Dani antes se tem algum ponto importante que você gostaria de passar nessa parte, mas... Abaixa o painel ali para dar visibilidade do que tem de médicos e do que não tem. Acho que também não precisa entrar no detalhe de cada uma delas, mas para as pessoas saberem o que a gente está trazendo junto.
Agora, quando a gente filtra, né, por tribe e por squares, a gente tem três grandezas aqui de métricas, uma de velocidade, outra de qualidade e outra de AI adoption. Todas elas, quando eu filtro pelo time, eu comparo com a média geral da Creditas, então é para o time entender, ah, eu estou longe ou perto do que a média da Creditas está nessa métrica.
É, mas pra ter um baseline mesmo, claro que a ideia é perseguir, talvez reduzir abaixo da média ali da, eu acredito, se é melhor pra baixo e afins. Mas, são todas seguindo os padrões ali de Dona Métricos, de Adoptio também, algumas dessas métricas ainda são proxy.
Eu acho que talvez o Aurélio levantou a mão pra falar disso, porque eu acho que tem algumas coisas que a gente precisa adaptar melhor, mas já é uma ideia do... de como estão, e quando a gente filtra pelos times, a gente também tem a visibilidade de quais são as pessoas que estão contempladas naquele time, então é importante os leaders e tal verem se de fato
essa pessoa pertence a esse time mesmo e tal, porque tá de acordo com aquela planilha pode ser um bom lugar pra revisar isso, em algum momento
O que eu ia perguntar é quanto que a gente tá pronto pra gente oficializar esse dashboard pro restante dos times, tá? Porque eu vejo várias iniciativas de liderança que estão tentando construir das bordas de médica com doura médica e a gente fica duplicando o esforço em várias frentes.
E aí, a gente calcula uma métrica de um jeito, outro time calcula de outro, outro calcula de outro. E a nomenclatura da métrica é a mesma, mas a forma de medir é diferente. Eu queria ver o quanto que a gente tá pronto pra divulgar isso como padrão, pra gente acompanhar os times, né? Claro, os times ainda podem continuar criando suas próprias médicas, mas a gente usa uma base oficial aqui pra gente...
analisar para fazer osso né. Meu ponto de vista, pelo menos nos meus times eu tenho incentivado o acompanhamento do DoraMetrix. há bastante tempo, eu acho que assim, é o caso da gente expor para os engineering leads desses times e falar, olha, esse daqui é o padrão Creditas que a gente vai usar para tudo e acho que é uma questão só da gente fazer a...
Um rollout mesmo. Primeiro a gente comunica os engineering leads, faz um onboarding deles e pra mim é isso, a gente vai fazendo o phase out das outras. A partir do momento em que a gente tiver confiável, confiante confortável com esse novo metric, esse novo dashboard, essas novas métricas, pra mim é rollout. Eu acho que não precisa ser perfeito, tá gente? Porque talvez, é uma vez que a gente divulga pra todo mundo, tá? Talvez é...
falhas que a gente não vê na América, outros dos lideranças conseguem confeitar. Então talvez seja um ponto positivo, não esperar estar perfeito. O que eu ia falar pra vocês aqui só, que era um dos planos da gente sair daqui com essa decisão, eu queria que a gente mostrasse pra vocês, porque eu confesso que, pegando aqui de vocês, eu queria que a gente já divulgasse amanhã, no março...
ali para as pessoas, para a galera pelo menos começar a ter a visibilidade e conseguir passar feedbacks para a gente ir evoluindo. Aí depois acho que tem um papo que ligamos com o Rafa... e com a FAR, de que dado que já temos aqui também bem encaminhados àquela frente do Code Climate, se na verdade eles adotam esse produto aqui, vão continuar nas evoluções junto com o Dany, mas esse daqui é um... como que a gente vai evoluir isso depois?
Por mim, eu divulgaria isso amanhã. Precisamos ter uma forma de olhar isso comum para todas as créditas. Vamos formalizar em algum sítio que seja acessível para todo mundo. E se dentro de um maíz modamos uma métrica, modamos nesse mesmo sítio e sempre podemos ter um ponto de referência comum para todos os tripulantes.
Não, eu só ia fazer dois comentários menos importantes aqui, o primeiro deles é que até por um pedido do Ricardo, eu estou conversando com a Carol, como que a gente organiza um local para que os HTMLs morem, porque a gente, não só para sistema de métricas, mas a gente cada vez...
Acho que o Mazzucco caiu, né? Caiu, né? Voltei. Então, uma organização desses HTMLs e tinha um tema que é menos relevante para essa conversa aqui, mas acho que o Thiago e o Aurélio estavam... não sei se o Aurélio estava puxando também. Como é que a gente coloca métricas do underbank também para a gente começar a acompanhar aqui, tá? Mas enfim. Sim. Acho que o underbank lá faz uma pergunta. Talvez falar que ele está com a mão levantada já talvez aconteça.
Posso comentar sobre a AndBank, tá? A gente tá em conversa com o Tarcísio e com o Thiago pra já plugar o AndBank dentro do Quick Question Analyzer e essencialmente... métricas do Anjo Bem que vão estar disponíveis dentro desse mesmo formato. Enfim, só entender se eventualmente a gente vai querer custodializar ou não de alguma forma, abrir tudo para um lado, enfim, detalhe, mas isso já está em WIP nesse momento.
O que eu ia comentar, na verdade, era sobre esse tópico de gestão de arquivos HTML Mas, Zuc, se você puder envolver, por favor, o Leandro Rácia nesse papo também e eu Porque... Essencialmente o time de operações em conjunto com a AI Factory de hoje, a gente já está olhando para isso também, só para a gente evitar duplicação do esforço, porque a gente está sendo muito acionado por tripulante, querendo salvar
uma aplicaçãozinha que é essencialmente o HTML estático e está direcionando a galera para usar o Google Sites, o Apps Script, a gente já tem o walkthrough de como fazer isso tem comunicação que está para sair
de cultura e desenvolvimento, então só para garantir que a gente não tem overlap de iniciativa. E cada vez mais, nas conversas com os times e nas reuniões, muitas pessoas, ao invés de usar um PPT, usam um HTML para mostrar evolução, linhas de trabalho, as métricas das vozes, etc., que é fantástico, está perfeito.
Mas o problema que acontece é que, no meu caso, seguramente vocês o mesmo, eu vou recebendo htmls, diferentes canais de slack, etc, depois de um mês. Ainda não lembro onde está, posso tratar de olhar, inclusive com o Claude, para buscar. Seria bom ter algum tipo de repositório, algum sítio onde poder fazer búsqueda de...
HTMLs que possam ter sentido a compartilhar. Se são coisas muito particulares de um time concreto, talvez não as coisas que queremos compartilhar de uma forma mais ampla. ter alguns critérios mínimos de metadata para identificar cada HTML, que é o dono, qual é o squad, qual é o objetivo desse HTML, etc.
que um repositório centralizado poderia ser útil, algo nesse sentido, não é? Então, o que a gente está pedindo aqui é para as áreas procurarem, para a gente conseguir ter um modelo único, sabe? Para conseguir ter esse controle e oferecer para a tripulação também aqui os caminhos. Então, essa questão do HTML já tinha sido levantada.
E a vantagem do modelo que a gente está adotando é essencialmente que a gente trata esses novos sites, essas novas páginas como a gente já trata qualquer arquivo no Drive. Então, gestão de acesso, descoberta, compartilhamento e todas essas funcionalidades já.
Perfeito. Um último ponto e já fechamos, porque passou a boa, que não te quedes com isto, mas está pensando e que todo isto que estamos falando é como estamos mudando o nível de Harness Engineering. Seria a palavra, não? Palavra que eu aprendi no mês de fevereiro, não é? Era como, não, que vocês sabem que a cada três meses o mundo de aí tem uma nova palavra, não é? Então, fevereiro, por aí, eu aprendi Harness Engineering.
que é a forma de mudança que estamos fazendo, que tem todo sentido, etc. Até agora, a nova palavra, desde há umas poucas semanas, vocês sabem que é AI LOOPS. essa ideia de self-recursive engineering, os alunos que têm a capacidade de ser self-recursive. Então, na hora de inventar, estava pensando...
da mesma forma que criamos o time de sí to sí para ser a punta de lança de estar sempre na fronteira, testando coisas novas, etc. Isso foi a origem do Starter Kit que estamos agora escalando todos os times, etc. Seria bom que o mesmo time de C2C, ou inclusive outro time, pudesse ter esse foco nessa ideia prática de AILUX, de começar a testar.
de alguma maneira, se temos a capacidade de, em algum caso, poder começar a testar e aprender sobre isso. Podemos falar no próximo Comitê de Engineering. Eu queria abraçar a ideia simplesmente com vocês. Então, bom, vamos divulgar esse dashboard amanhã, pedindo feedbacks ali para eles e managers sobre as métricas, para a gente ter melhorias.
Além disso, só pra ter todo mundo alinhado, ali não tem nenhuma exposição do nome específico da pessoa sobre a métrica dela, tá? A gente não colocou isso. Mas se em algum momento a gente achar que isso é interessante pra um nível de managers ou algo do tipo, a gente pode trazer um...
um a mais com esse tipo de informação, tá? E aí depois a gente só faz uma... O único, se compartilhamos o dashboard que acabamos de ver... Eu, talvez, mudaria os colores, porque esses esquadrões, o color vermelho, como estamos senhalizando, que estão mal, estão ruins, estão fazendo porque estão vermelhos.
Não é necessário porque já está em ruínas, o porcentagem mesmo, não é... Podemos manter o color verde, simplesmente o porcentagem já fala por si mesmo. Ah, pode ser, pode ser. A gente talvez coloque só uma linha classejada menor que 50% dele. Pode ser.
Daniel, aproveitando o conteúdo de hoje do Projeto Tech Hellhands, cara, usa o LemonPyke nesse Factory, enfim, já usa o StyleGuide oficial. Legal. Legal, pessoal. Obrigado, viu? Valeu, Gani. Obrigado, Altos. Tchau.

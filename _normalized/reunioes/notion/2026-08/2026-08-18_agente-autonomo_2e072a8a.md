---
title: Agente autonomo
date: 2026-08-18
datetime_madrid: "2026-08-18 18:30"
datetime_brt: "2026-08-18 13:30"
source: notion-meeting-notes
notion_page_id: 3c0ed3be185b81a1af6eeee92e072a8a
notion_url: "https://app.notion.com/p/3c0ed3be185b81a1af6eeee92e072a8a"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 3857
raw: _raw/reunioes/2026-08-18_agente-autonomo/notion-2e072a8a.md
raw_id: reu-2026-08-18-agente-autonomo
---

# Agente autonomo

## Resumo

### Tarefas
- [ ] Igor apresentar o tema do agente autônomo na reunião de MR de Catálogo na sexta-feira
- [ ] Apresentar o tema do agente autônomo na develop
- [ ] Mostrar resultado do piloto de orchestration e tomar decisão sobre rollout para todos os times
- [ ] Igor focar em identificar novos problemas e abrir issues (não construir agente autônomo próprio)
- [ ] Testar agente em tela de migração de Design System (do antigo para o novo)
### Progresso
**Agente Autônomo em Operação**
- Agente autônomo funcionando e gerando resultados promissores
- Infraestrutura completa rodando em GitHub Actions (não requer máquina local)
- Uso do modelo GLM via AWS Bedrock (10x mais barato que Opus, qualidade comparável)
- Desenvolvido como projeto de final de semana
**Arquitetura Multi-Agente**
- Sistema com orquestrador que gerencia múltiplos agentes especializados
- Execução a cada 2 horas via cron
- Agente de discovery analisa código e identifica problemas de segurança, testes e melhorias
- Agente de refinamento cria planos de execução
- Agente desenvolvedor implementa soluções e abre PRs
- Agente revisor faz code review automático em loop até aprovação
**Métricas e Operação**
- 90% dos PRs são de testes (priorização intencional para reduzir riscos)
- Gerando 50 PRs por dia
- Limite de 3 PRs abertos simultaneamente
- Testado com até 10 PRs simultâneos (100 PRs/dia em 10 repositórios)
- Trabalho concentrado em horário comercial devido à dependência de aprovação humana
- Aplicações Tier 1 e Tier 3 sendo modificadas
**Piloto de Design Handoff**
- Gerando quase 100% do documento de design handoff com IA
- Figma auxiliando com ajustes de labels no canvas
- Teste planejado fim a fim com DevModular e CodeConnect
- Foco em migração de Design System (legado para novo)
### Bloqueios
**Limitações do GitHub**
- GitHub não permite merge automático por questões de segurança
- Requer aprovação humana final dos PRs
- Se resolvido, permitiria operação 24/7 totalmente autônoma
**Gestão de Volume**
- PRs de segurança mais arriscados requerem acompanhamento de produção via Datadog
- Priorização de PRs de baixo risco para não consumir tempo excessivo de devs
- Necessidade de devs revisores limita throughput
**Limitações Técnicas Atuais**
- Agente não está preparado para features complexas
- Qualidade ruim quando envolve múltiplos repositórios ou aplicações
- Funciona bem apenas com escopo delimitado em aplicação única
- Testes de integração complexos ainda não são resolvidos
### Evoluções Planejadas
**Novas Fontes de Backlog**
- Integração com SendGrep (ferramenta de segurança do InfoSec) para gerar backlog automaticamente
- Conexão com Datadog para detectar erros em produção e criar PRs de correção em real time
- Integração com tickets de suporte do Catálogo (Igor)
**Casos de Uso Adicionais**
- Aplicação em casos de produto para capturar problemas de cliente
- Possível uso com Hotjar e métricas para gerar backlog de features
- Correção automática de problemas de design em produção
**Visão de Impacto**
- Não substitui devs no curto/médio prazo
- Reduz drasticamente tempo gasto com catálogo e suporte
- Identifica e corrige problemas antes que clientes sejam impactados
- Permite devs focarem em entrega de valor, features e modernização

## Transcrição

E aí, Matouki. Tudo bom? Ah, beleza? E aí, tudo bom? Beleza. Cara, obrigado aí pelo teu tempo aí. Foi bem legal, hein, cara, aquele agente que você montou, hein? É, cara. Estava olhando os resultados lá, muito bacana, cara. Parabéns aí. Tô tentando ajustar ele ainda pra ser mais assertivo ainda, né? Ainda tô fazendo um monte de ajuste aí no fluxo ali ainda, né, porque...
Tem vários probleminhas ainda, né? Ainda não tá azeitado. Mas já mostra sempre bastante promissor, já. Nossa, muito legal, cara. Tava consumindo ali as informações que você mandou. Cara, eu queria te ouvir, como que você montou, porque eu queria, eu tô refletindo sobre a aplicação em outros casos de uso, casos de produto, pra capturar problema de cliente, esse tipo de coisa.
Se você puder só passar um pouco o que que você usou, cara, de ferramenta, passar um pouco da experiência aí. Tá, legal. Cara, basicamente eu montei... uma infraestrutura inteira para funcionar. Então assim, não é uma solução que funciona no cloud de desktop.
Tipo, eu uso, tanto é que os modelos que eu estou usando, nem é do Colt, eu estou usando o GLM, da própria ZEI. via bedrock, né, grátis da tablets. Então lá eu tenho uma game massa, até mais barato, né, porque usar as APIs, usar os modelos do Clojure É muito caro, né, para esse tipo de coisa, né? Então eu montei toda uma infraestrutura, basicamente ele roda em cima do workflow do GitHub Active, tá? Então o próprio GitHub tem uma infraestrutura de máquinas e estruturas ali assim, né?
que permite com que eu rode diversos processos em máquinas isoladas e em repositórios diferentes. Mas você usa o GitHub Action? Isso, eu uso o GitHub Action como máquina para rodar o agente. Então ele sobe uma máquina instantaneamente e depois ele mata assim que termina o processo. É o que já funciona hoje. É assim que a gente roda nossos testes, né?
hoje nas aplicações. Roda teste, validação, deploy, é a mesma infraestrutura que a gente usa. E eu criei uma que é para rodar a gente. Basicamente é assim que a maioria das pessoas estão usando hoje no mercado. usando a gente diretamente no Git Rebect, né? E ele roda, tipo, na tua máquina ou ele é na nuvem? Não, ele roda na minha máquina. Na tua máquina, local. Eu posso desligar minha máquina, ele roda na nuvem, local.
Você desliga, o que ele faz? Ele vai pra cloud? Não, assim, ele não tem nada rodando na minha máquina, tá? Tá tudo rodando diretamente no GitHub, na infraestrutura do GitHub. Na infra do GitHub, entendi. E aí lá eu tenho um processo que é uma crom, um agendamento que roda a cada, se eu não me engano, a cada duas horas.
E aí esse, digamos assim, esse orquestrador que roda ali, ele faz várias ações, ele verifica qual é o tamanho do backlog, quantos pairs estão em andamento ao mesmo tempo. qual que é o limite máximo de PR que eu vou abrir por dia, né, então tem uma série de limitações ali, né, ele funciona como se fosse um
uma liderança técnica, né? De vários outros agentes, né? Então eu tenho um agente, que é um orquestrador, né? Uhum, legal. E ele verifica assim... Olha, o backlog tá vazio, tá? que ele faz? Então ele delega, olha, agente de discovery, vai lá, entra no repositório, analisa o código e verifique...
problema de segurança, que você identifica, verifica melhorias de testes, melhorias no código, e ele vai abrindo issues para cada achado, cada item ele vai abrindo uma issue e vai cadastrando no próprio GitHub. É como isso mesmo. Aí, um outro agente, um agente especializado em refinamento, pega essas iscas que ele encontrou.
analisa ela, analisa, controla o código e traça uma estratégia de execução até o final para poder criar um plano de execução, tá? E aí ele pega esse plano, também escreve no GitHub e fica ao salvo lá no GitHub, né? E aí um outro agente, eu tenho vários agentes aqui, são vários pedacinhos, um outro agente que é o desenvolvedor mesmo de fato, aí sim, ele pega uma lixo que já foi refinada
E começa a alterar o código, validar teste, garantir que tudo está ok e no final ele abre um PR pronto para ser revisado. Uma vez que abre o PR para ser revisado, outra gente revisa o PR, faz apontamento e eu tenho um fluxo, uma IA loop ali que fica indo e voltando, tipo, a gente revisou, aponta algum problema.
o outro a gente aplica a solução, até resolver ali o problema, e finaliza o PR, tá? Não é mergeado automaticamente, tá? Mas o PR já é revisado automaticamente, certo? O PR já é revisado automaticamente, tá? Só que ainda passa por humano. É, só que ainda precisa de um review humano, porque a gente tem limitações de configuração da nossa Kit Hub X.
na nossa conta do GitHub, que impede que a MyEA consiga fazer merge automaticamente de um PR. por questão de segurança, então a gente tem bloqueios aí com relação a isso. Então ainda precisa no final, né, eu ali como revisor ou outra pessoa, né, vai ali, verifica o PR, aprova e mergeia o PR automaticamente, né? Legal, cara. E eu fiquei curioso, por que ele 90% é teste?
A maior parte é teste. Teste, como assim? Porque você colocou lá, eu vi nas métricas, que a maior parte do que esse agente tá fazendo é teste. Não é bug, você tem lá, né? É bug, teste... Isso, é aquele... isso depende de uma questão de priorização que eu tô fazendo aqui, tá? Então, é...
Eu estou priorizando algumas coisas que são mais fáceis de o agente aprender, conseguir trabalhar para testar o workflow. de uma forma que eu consiga fazer o deploy dessas aplicações mais rápido, sem grandes riscos, né? Então, eu estou evoluindo o risco dessa aplicação. Então, quando eu tenho bastante teste ali,
eu olho alguma parte da minha aplicação que não tem teste automatizado, e o agente ele aumenta a cobertura de teste da aplicação, ele aumenta a... De uma aplicação que já está rodando, né? Você vai no repositório de uma aplicação que já está rodando, aí você fala, eu quero medir a cobertura de teste dessa aplicação, então de repente você tem ali, sei lá, uma parte do código que você não tem como...
testar, e você tá construindo teste automático pra isso. Isso, ele tá criando o teste automático ali, tá? Então, assim, esse tipo de, esse tipo de IPR, eles são muito mais fáceis de a gente revisar e aprovar e mandar pra profissional rápido. Alguns fixe de segurança são fáceis, a gente revisa e manda uma produção. Só que outros acabam que...
Precisa de um pouco mais de cuidado, por exemplo, eu não posso deixar revisar e fazer outra coisa, eu tenho que fazer o merge e acompanhar a produção. Então, aumenta o risco e acaba que esses PRs, alguns PRs de segurança, né? eles são um pouco mais arriscado então por isso que acaba sendo despriorizado para fazer o merging deles, né? Tipo, a gente tá priorizando... Oi? No mundo humano.
Então a gente tá priorizando os reviews aqui de PRs que estão de baixo risco nesse momento. que é o Tier 3, né? Não só o Tier 3, tá? A gente tá fazendo mesh de coisas em Person em Law Application que são o Tier 1, tá? Que são um Tier altíssimo, tá? A gente tá fazendo bastante PR com esse tipo de aplicação, tá?
Só que para eu fazer um merge, por exemplo, de person, eu tenho que parar e acompanhar o datadog para garantir que não quebrou nada em produção. Então acaba consumindo o tempo do Dev nesse momento, por isso que a gente acaba priorizando um pouquinho mais os PRs de baixo risco.
que eu consigo mergear e fazer outra coisa, né? Sim. Então, por isso que tem bastante taxas ali no processo, né? Então, a gente está azeitando ainda o fluxo, né? Pra aumentar a taxa de segurança que a gente tem, de confiabilidade, né? E a medida que a gente vai assumindo, pegando PRs mais complexos pra mergulhar, né? E cara, eu li ali, mas faço que eu não li com calma, a tua troca com o Massani, por que que ele concentra em hora...
horário comercial? Porque é o seguinte, como a gente não tem merge automático do agente, tá? O agente ele só consegue, a gente só consegue fazer um merge do... Quando tem uma pessoa olhando. Precisa de uma pessoa, e aí essa pessoa depende do horário comercial. Então chega o oito, nove da manhã, né? Chega o DEV, olha ali. Ah, tem uns PR e um agente aqui para eu dar uma revisada. Ele revisa, tá?
Aí o que acontece? O limite é sempre três PRs abertos. Aí ele para, entendi. Ele abriu três PRs, ele para. Aí quando o Dev aprovou as três, ele zerou o backlog dele e ele volta a trabalhar. Só que como o Dev só vai revisar no de manhã... que vai fazer o Merge de manhã, significa que eu vou liberar o slot que eu tenho de desenvolvimento só pela manhã, então ele vai deixar uma tarefa nova para executar durante o horário comercial.
Sim, aí ele... Exato, cara. Aí, por isso, ele tá meio... um pouco parecido, né? É, ele tá esperando o humano aprovar, e quando ele aprova... A não ser que você coloque... você não vai fazer isso, mas se fosse limite infinito, que você colocasse de PR infinitos, ele ia ficar trabalhando sem parar.
Ele ia ficar trabalhando sem parar, sim. Só que aí você ia criar um back-to-work. não nesse cenário assim tá mas por exemplo eu já tinha já tinha feito um teste com ip de 10 prs aberto simultaneamente o problema é que Como a gente não tem um processo de merge automático ainda, é meio arriscado, porque assim, eu tenho 10 repositórios que eu estou testando o projeto, tá?
Cada repositório abre 10 PRs no final do dia, mas cada dia eu tenho 100 PRs para poder revisar, todo dia. Todo dia eu teria 100 PR para revisar, ou seja, o volume é muito alto e o time ficaria só revisando PR. Então por isso que a gente tem um slot menor, que a gente está validando o fluxo.
Aumentando a confiança para poder garantir que a gente consiga automatizar o máximo possível, né? Nesse momento, assim, agora eu tô... Eu estou garantindo que o CodeReview está funcionando muito bem, de uma forma que... Se a IA que faz a revisão aprovou, eu só dou um ok lá e eu não preciso nem revisar o pé, basicamente eu só aperto o botão, né?
e eu confio que a IA revisou tudo, então eu tô nesse nível aqui de tentar reduzir o máximo do trabalho do Dev, de só apertar o botão, confiar que a IA já fez o trabalho dela. Puta, muito legal, cara. E a infra que você tá usando aqui, de Hub Action, e você tá usando o ZI da AWS? É a conexão que você faz com o LLM? É, não, eu faço... Eu uso o BadRock.
O Bedrock mesmo, e aí você posta... O que é Gelli? E aí eu uso o modelo, que é o Bedrock, né? Eu tenho acesso a diversos modelos do mercado, né? Sim. E aí lá eu... Gelli é meu modelo. Eu estou usando o GLM, que é o das AI, posso usar a cloud, outros também, mas cada um tem preço diferente e os preços são muito variados, então nesse momento é.
Eu tenho o modelo da GLM, que são modelos que equiparam o Opus, são muito próximos do Opus, com 10x mais barato que o Opus. O que que é a chinesa essa, Janeme? Sim, chinesa, barro ou pessoa, isso aí é chinesa. É, é ZAI. é boa então eu tô legal cara e aí é aí assim ainda tem mais alguma
Algumas evoluções que eu vou fazer do tipo, assim, no momento eu estou analisando só o código fonte, né, da aplicação para gerar backlog, né, para a gente resolver, mas a ideia é evoluir para dois itens ainda, né, de geração de backlog. Um deles é o analisar o SendGrep, que é a ferramenta de segurança do time do InfoSec, que ele tem rastreando todos os planos de segurança das aplicações.
e aí usar essa ferramenta para criar backlog. Ou seja, para cada item apontado por segurança, eu gero um item de backlog para resolver automaticamente. O outro ponto que eu quero é me conectar ao Datadog, toda vez que ocorrer um erro em produção, Já pega isso. É... Ocorreu um erro em produção, eu pego isso, abro uma issue, e o agente já começa a investigar como é que eu resolvo esse problema já, quase que em real time, ou seja, rolou um problema, né?
Tipo, algumas horas depois já tem um PR com uma solução para aquele problema. Legal, cara. Aí tem várias formas de gerar backlog aí, tá? Eu tive uma conversa com o Igor sobre a questão do cartelió e eu falei pra ele cara, dá pra gente usar tudo o que vocês quiserem aqui pra fazer o cartelió, tá?
Se você gerar um ticket de suporte e você sabe qual que é a aplicação, qual que é o repositório... você só precisa abrir uma issue no repositório, marcar uma label X e o agente vai trabalhar sozinho. Daria para resolver já. Então dá para ter vários backlogs aqui, externo, de como é que chega...
chega para o agente. O que o agente não faz, e ele não está preparado ainda, vai demorar um pouco para a gente preparar, ele não é bom para a gente fazer features ainda. Eu ainda não consigo, não é que eu não consiga, a qualidade do trabalho dele ainda é ruim, tá? Pra pegar alguma coisa no backlog do time, tipo...
Ah, crie um botão na tela XPTO para gerar o relatório Y, sabe? Isso seria bem ruim ainda de aplicar aqui, porque muitas vezes envolve múltiplos repositórios ou múltiplas aplicações. tem muita coisa envolvida, quando eu sei que o escopo é muito delimitado em uma única aplicação eu consigo executar. Agora se envolvo várias aplicações, um teste de integração complexo
Isso o agente autônomo ainda não tá resolvendo, né? Isso aí a gente precisa do Dev resolver, né? Sim. Cara, até te dar uma atualização daquele piloto que a gente tá fazendo a orchestration... Tá andando bem, nós estamos conseguindo já gerar quase que 100% do documento de design do handoff com o IA.
Tem algumas questões ali que a gente está tentando resolver, inclusive o Figma está ajudando a gente a acertar, a falar, não, vocês precisam colocar aqui o label nesse campo do canvas, porque aí o... o agente consegue ler ali e você puxa o run-off e aí a gente fez acho que uma iniciativa que o desenvolvedor ali conseguiu puxar com o IA mas ainda não 100% eles tiveram que fazer ajuste no prompt
E eles iam fazer um teste essa semana com uma tela X lá, que eu esqueci qual que é. É tentar fazer fim a fim. Então, tentar fazer jogo doff 100% com o IA e puxar também via o DevModular e o CodeConnect com o IA também. Então, cara, e aí a gente estava testando com telas novas, então já era uma construção no Design System novo e a gente ia fazer um teste também com uma tela que é uma migração. Então como é que ele faz a migração de um Design System...
para o antigo para o novo e esse é o mais importante porque criar tela nova é fácil migrar o legado cara isso é isso aqui dá trabalho não e a gente vai ter um puta ganho cara porque aí o que eu quero fazer cara feito isso Eu quero fechar uma fase ali no time, vou te chamar, a gente chama pra te mostrar o resultado e a gente toma uma decisão se vale a pena rolautar pra todos os times ou não. Aí a gente constrói lá um starter kit, enfim, a melhor forma.
E o rolauto é esse pra todos os times. Mas é só porque eu lembrei aqui que você comentou. Mas, pô, cara, muito legal, hein, meu? Empolgante esse tema, hein, cara? E dá uma sensação de que tem muita coisa pra fazer, né cara? Dá pra fazer muita coisa. Dá pra fazer muita coisa, né? E assim, tipo, eu não acho que o...
O agente autônomo aqui, pelo menos não no curto ou médio prazo, a gente vai conseguir fazer, substituir muito o trabalho dos DEVs, eu acho difícil. mas eu acho que ele consegue reduzir drasticamente o tempo que o dev gasta com o catelio, com o suporte e não só isso, identificar coisas em real time
aplicações em produção e sair com uma correção antes mesmo que o dev saiba que existe um problema. Antes que um cliente veio, porque uma coisa é 200 clientes enfrentam esse problema e abrem ticket, a outra coisa é um cliente vai ter um problema que de repente ele nem vai abrir o ticket e a gente soltou aquele problema e estancou na causa-raiz.
Já sei, o datalog está registrado. isso já automaticamente ele já resolve sabe então deve foco em entrega de valor sabe entrega de valor tipo fitos novas é estruturação modernização coisas mais de auto-impacto, e aí, enquanto isso, a gente está resolvendo o problema de segurança e manutenção de forma automatizada Legal, é total, cara. Muito bom.
Você falou sobre o Igor, vocês coordenaram para mostrar esse tema na MR de Cataleó, nessa sexta-feira? Sim, ele vai, tem um slide lá que ele vai falar sobre isso, eu pedi para ele... puxar esse lá, né? E na parte de... e a develop também, a gente vai puxar esse tema também, tá? Nos dois, tá?
Acho que é isso, cara. Cara, no geral, assim, eu consegui baixar de coisa aqui, cara, isso foi basicamente um projeto de final de semana, tá? Sozinho, tá? é isso que a gente não tem ainda é várias pessoas ajudando-os aí tá e assim e eu assim mas aí é mentalidade Aurélio, mas aí todo mundo devia fazer o que você faz, entendeu?
É, todo mundo... Mentalidade, cara. Sim. As pessoas não fazem. Mas é, cara, aí tem outras coisas, né, meu? Grau de senhoridade. Tem um monte de coisa envolvida, cara. É que tem... É, tem senhoridade, tem uma série de coisas também. Curiosidade. Tem acesso...
Acesso às coisas. Então, por exemplo, eu não preciso pedir permissão, um monte de acesso. Exatamente. Então, isso faz muita diferença. Agora, se uma pessoa, um dev, mesmo que seja C no spec, ele tem acesso ainda limitado, ele não tem acesso a toda a AWS, ele não tem acesso a...
ele não conhece acredita de todo ele vai ter mais pedra para quebrar do que você teve então ele conseguisse sair com o primeiro projeto ele tem que pedir permissão de um abrir título para o lugar Ele tem que ser incansável, mas cara, um baita exemplo que você tá dando, cara, muito legal. Cara, eu fiquei empolgadíssimo quando eu vi, a primeira coisa que eu pensei é, cara, eu preciso montar algum agente autônomo que faz alguma coisa em produto.
aturar coisa de design e corrigir o design insístico automaticamente com erros de produção dá para evoluir as coisas assim, né? Eu não acho que eu vou pedir para a gente, olha... refatório essa tela aqui é para o novo design system, eu acho que isso não vai acontecer mas... Não, não vai acontecer agora, né? Vai acontecer agora! Eu acho que o design... é, por enquanto, né?
Eu acho que a gente consegue evoluir para que o agente autônomo resolva bugs ou problemas de evolução no Desar de cesta automaticamente. Sim, com certeza. Então isso dá pra evoluir bastante aí, tá? E assim, não tem mais PR ainda mergeado, né? Porque eu preciso dos devs ajudando no dia-a-dia deles, né? Porque a gente tá gerando 50 PR por dia.
Eu não consegui revisar tudo. Cara, muito legal. Cara, mas uma dúvida. Uma coisa que a gente está vendo... Talvez esse framework possa ser transposto para isso. gerar backlog de evolução de feature. E aí, avaliando também, cara, Datadog, Hotjar, métricas, é algo que a gente poderia implantar, certo?
Eu poderia ter um agente, só que aí eu não sei... só que aí é diferente, né, cara? Porque eu não sei se eu preciso ter esse nível de agente autônomo fazendo isso. Porque, no fundo, ele vai gerar três issues, que nós vamos colocar como limite. E aí, a partir desses issues, como tem relação com o Feature, é o que você falou, ele não consegue ainda construir o Feature Eu teria que passar pro Harness lá de um Dev rodando o nosso Starter Kit
É, é que assim, não é que ele não consiga resolver feature, né? O problema é que criar feature nunca tá isolado num único serviço, né? Sempre tá isolado em múltiplos serviços. Ali, nesse caso que você tá fazendo, tá. Ele tá isolado num... É, eu tô sempre isolado.
Por exemplo, eu tenho uma tarefa que é in-person e é só in-person. Não vai tocar em outra aplicação, né? Claro, mas aí você poderia... Em algum momento isso vai ser resolvido, você vai poder ter múltiplos agentes que orquestram múltiplos serviços. Ah sim, isso dá pra ter, dá pra ter, mas é que a gente tem que fazer uma etapa cada vez, né? Se eu não azeitar esse fluxo aqui bem, se eu colocar múltiplo repositório, eu vou aumentar a minha carga cognitiva de...
E o risco também. Aí acontece, aí eu fico seis meses pra fazer o mais fantástico funcionar e não entrego nada. Não, total, caralho. Porra. Parabéns, meu! E aí, empolgado aí, cara? Empolgadíssimo e... Pô, inspirador aí o que você fez É, vamos ver se a gente consegue voltar mais aí
Boa, bora. É, cara, o caso de uso mais tático aqui que eu vejo é o que você falou, cara, Cataleão. Cataleão é a insegurança. Eu falei com o Igor, olha só, cara, eu já falei pra ele, cara, não construa, nem tenta construir agente autônomo do teu lado aí, tá?
Pra resolver problemas de código. Já tem aqui, a gente evoluiu a partir de um. O que eu preciso é, do seu lado, você trabalha em identificar novos problemas e abrir eixos para a gente resolver, né? Não, total, cara. A gente... Não, sem dúvida. A gente vai ter um resultado grande ali, dá para...
o que você falou cara, dá pra canalizar bem deve pra Value Creation e a gente tira, vai tirando cada vez mais capital. Boa Aurélio Parabéns aí meu Obrigadão cara.

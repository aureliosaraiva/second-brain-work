---
title: "[Discovery] Operação de chargeback (Orchestration <> Credit Card) ‣"
date: 2026-11-04
datetime_madrid: "2026-11-04 14:31"
datetime_brt: "2026-11-04 10:31"
source: notion-meeting-notes
notion_page_id: 40eed3be185b81d39e3cd6f2fa5b88c5
notion_url: "https://app.notion.com/p/40eed3be185b81d39e3cd6f2fa5b88c5"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 3011
raw: _raw/reunioes/2026-11-04_discovery-operacao-de-chargeback-orchestration-credit-card/notion-fa5b88c5.md
raw_id: reu-2026-11-04-discovery-operacao-de-chargeback-orchest
---

# [Discovery] Operação de chargeback (Orchestration <> Credit Card) ‣

## Resumo

### Tarefas

- [ ] Confirmar se o time de fraude usa o Zoho Desk (mencionado como "Zorro/Zovo" no transcript)
- [ ] Alinhar com Zaldonar sobre uso e forma de utilização do Zoho Desk
- [ ] Entender como funcionam tickets no Zoho Desk: reabertura, SLA, gestão de prazo
- [ ] Alinhar com o time de fraude sobre o fluxo de triagem e onde ele vai acontecer (Zoho ou outra ferramenta)
- [ ] Verificar na documentação da Pomelo o prazo de resposta para disputas
- [ ] Falar com João sobre o novo fluxo de contestação no app (nova aba necessária)
- [ ] Desenhar o fluxo de coleta de evidências e como exibir atualizações para o cliente no app

### Progresso

- <b>Contexto geral:</b> A operação de chargeback é um pré-requisito para retomar o rollout do cartão de crédito e dar volume ao produto
- <b>Situação atual:</b> Já existe uma jornada de contestação no app, mas ela não passa por análise manual do time de fraude — isso precisa mudar
- <b>Decisão tomada:</b> Descartar a criação de módulo no back-office para esta primeira versão; concentrar o fluxo operacional no <b>Zoho Desk</b> (mencionado como "Zorro")
  - Cada contestação de compra será um ticket no Zoho Desk
  - A parte operacional (bloqueio de cartão, estorno, acesso a sistemas internos) permanece interna
- <b>Decisões Assistidas (LAP) descartada:</b> Não pode ser reaproveitada — está amarrada à originação e o fluxo da LAP já encerrou
- <b>Orquestração:</b> O Orchestrator atual exige loan application e não se aplica aqui; o <b>Temporal</b> está disponível, mas a recomendação é começar simples (lógica if-else no back-end) antes de adotar um orquestrador mais complexo
- <b>Integração com Pomelo:</b> Já existe uma ponte conectada (recebimento de chargebacks e status de disputa mapeados); o que falta é a parte de envio de evidências
- <b>Fluxo definido (alto nível):</b>
  1. Cliente contesta no app → bloqueio do cartão (se aplicável) + abertura de ticket no Zoho
  2. Time de fraude faz triagem no Zoho
  3. Se válido, envia evidências para a Pomelo
  4. Pomelo responde (válido / inválido / precisa de mais informações)
  5. Retorno ao cliente via app
- <b>Gestão de prazos:</b> Regras ficam do lado interno; prazo estimado de 90 dias para o cliente abrir contestação e \~30 dias para reunir evidências e responder

### Bloqueios

- Não se sabe ainda se o time de fraude usa o Zoho Desk — isso impacta diretamente a arquitetura da solução
- Não há clareza sobre como o Zoho lida com tickets de longa duração (reabertura, SLA contínuo) necessários para acompanhar todo o ciclo de uma disputa
- Fluxo de coleta de evidências e retorno ao cliente no app ainda não foi desenhado; pode exigir envolvimento de consultores e de João (UX/produto)
- Prazo de resposta da Pomelo precisa ser verificado na documentação

## Transcrição

Tudo bem, e vocês? Tudo bem.

E aí, Aurélia, beleza? Bom dia. Bom dia.

Vai sair semana que vem, Aurélio? Vou sim. Chega segunda-feira aí. Boa.

Vou esperar alguém de orquestração entrar e a gente já começa.

Ué, do Marcelinho.

Bom dia!

E aí bom dia para desculpar quase. Acabei de mandar uma mensagem para você. Bom dia, bom dia. Boa, deixa eu ligar a anotação aqui, acho que, na verdade, eu acho que eu vou até colocar para gravar, porque, cara, às vezes a anotação, ela inventa coisa, né?

Gente, seguinte, se mais pessoas conseguirem participar, eles vão entrando na sequência, mas o que que... qual que é o cenário aqui que a gente tá querendo conversar? Para a gente retomar o rollout do cartão de crédito, voltar, aumentar, dar volume realmente para o produto, um dos pré-requisitos que a gente definiu internamente junto com o time de fraude.

e... é, Team Refiled, basicamente, é a implementação, é, estrutura de operação de chargeback. Hoje a gente já tem uma jornadinha ali dentro do aplicativo. permite a contestação da compra, mas ela não passa por uma análise manual do time de fraude. O nosso time de fraude ainda não participa dessa operação e a gente precisa que eles participem.

Para isso, a nossa ideia inicial foi, cara, se precisa executar uma tarefa, vamos colocar no tarefador desses sonhos testidos que já existem. que parece ser o caminho natural, aí eu abri aquela thread que a gente conversou ontem e pela explicação que Marcelinho trouxe, é dentro do back-office, beleza, faz sentido estar ali dentro desse contexto.

mas a gente precisa criar um módulo separado, não dá pra usar o Decisões Assistidas, até porque o fluxo da LAP já encerrou, não tem que nascer nada vinculado à LAP. o que vai realmente ser a nossa variável fixa, a identificação fixa de quem tá... criando essa tarefa é o identificador da transação, então a pessoa vai entrar em contato ali pelo aplicativo e falar, eu quero que essa transação seja contestada e esse vai ser o nosso ponto de referência para gerar uma nova tarefa.

E aí eu queria usar essa agenda aqui pra gente entender, assim, em linhas gerais, o... Qual o caminho que a gente deve seguir de implementação, o que a gente tem que fazer, exatamente, para dar realmente um banho de loja para a galera aqui da squad de cartão de crédito?

pra gente saber por onde que a gente começa, aprendizado que a gente teve com Desses Ruins Assistidas, pra gente não escorregar na mesma casca de banana ali. É... e... E aí, a gente estruturar realmente uma solução para implementar esse cara. Aí, a partir disso, a gente conversa. Manda aí, Aurélio.

A decisão de assistir a ela foi feita exclusivamente para a camada de originação, ela não é reaproveitável para outra coisa que não seja a originação em si. Então, esse basicamente é o conceito ali, tá? Então, ele tá totalmente amarrado a uma lata em uma operação em si. Contextualizar a contestação de uma compra, pra mim, nada mais é do que um ticket de suporte via Zorro Desk. Ou seja, né, cada contestação...

de uma compra, deveria ser um ticket da Zorro Desk, claro, eu posso ter uma tarefa de back-office para realizar realmente a operação, de contestação, de fazer o restorno, sei lá, o que for que tem que fazer, no back-office, mas para mim, no final do dia, é uma fila de juntão de Zorro Desk, no dia a dia.

Então, nesse ponto, eu não preciso nem pensar em tarefadores de coisas urgentes, sabe? Porque o próprio Zorro Desk já tem todo esse controle aí de estorno, tá? Aí sim, o que eu preciso fazer agora é para poder fazer o estorno, né? Ou seja, alguém tem que ir lá apertar o botão e estornar esse valor.

Isso é uma operação de back-office, já. Isso, sim, poderia ser um módulo dentro do back-office, onde, sabe, não sei, quem for fazer a operação de extorno, ela vai acessar lá, digita o CPF, digita o número da transação e, sei lá, extornar ali, aí tem todo o log, auditoria e tudo mais.

Mas assim, me parece que dá pra simplificar bastante aqui esse processo, né? Uhum. Você sabe dizer se o time de Trauge usa o Zovo?

não sei tá aí eu fico de investigar esse cara eu descubro mas aqui não eu também acho que não mas comercial só comercial com o É. Mas aí eu... Tá vendo, tio? Começa e eu já vou. É, assim, eu recomendaria pra ter uma ideia com o Zaldonar, tá? Ele está bem ligado com a parte dos ovos, explica a situação ali assim e vai ter uma ideia com ele, eu acho que ele tem bastante detalhes para te orientar ali, até quem está usando e quem não está usando, de forma de utilização. Mas assim, para mim é uma contestação, mas para mim é um tíquete de suporte que alguém abriu externamente para a gente.

É que aí a gente tem, não é exclusivamente o nosso time que vai atuar, né? Porque só para explicar rapidinho o fluxo, não sei se vocês chegaram a dar uma olhada no que eu tinha mandado. A pessoa contesta no aplicativo e aí, dependendo do motivo da contestação, a gente já tem que bloquear o cartão dele, então já tem que acontecer esse fluxo de bloqueio.

Mas aí é coisa, antes de abrir o ticket, na verdade, simultânea abertura de um ticket que vai chegar, aí tem essa triagem interna do time de fraude, que a gente tá entendendo aonde que vai acontecer, se vai ser nos ovos, se vai ser no decosse. independente de onde aconteça, tem que acontecer uma triagem exclusiva do time de fraude ainda não existe time de operações para fazer essa triagem depois disso, se o time de fraude considera como válido aí tem que abrir um...

tem que enviar essa informação para a Pomelo, que é o terceiro responsável pelos cartões de crédito, para eles fazerem uma análise deles do lado de lá, então passa por uma pré-triagem nossa para aí cair para uma triagem da Pomelo. para verificar se a solicitação ela vale. E aí a Batomelo, isso volta para a gente, para a gente retornar para o cliente ou vai direto para o... aí aqui não importa se vai para lá, mas vai voltar uma resposta para a gente.

de tipo, ah, o Pomelo decidiu que é válido, não é válido, ou precisa de novas informações. Então isso aqui vai continuar acontecendo. Me parece que a ideia do ticket faz sentido se a gente conseguir manter ele aberto com essas... Esses acionáveis que a gente vai ter de comunicação com a Pomelo. Porque se uma vez que a pessoa tomou uma decisão dentro do ticket, o ticket fecha e aí a gente não consegue mais interagir com ele...

Eu acho que aí é ruim, a gente perde esse tracking do que tá acontecendo, então preciso que o que tá acontecendo no atendimento ali... Isso seja vivo, então vai continuar rolando. Até a gente conseguir fechar realmente essa requisição, não dá para a gente fechar o ticket. Ou, se fechar, isso tem que ser reaberto.

aí eu não sei como funciona no Zorro, se ele, uma vez que encerrou já era, se isso vai ficar em stand-by, vai ficar contando SLA pra galera não, eu não conheço nada de lá Ali fica tudo registrado, talvez ligação telefônica, uma mensagem de chat que alguém estava chamando, qualquer coisa do gênero aí, seria tudo por ali, tá? Mas toda a parte operacional de exportar, acessar Palmeiras, coisas assim, bloquear cartão, tornar tudo isso aí é interno nosso, isso é nosso overflow, tá?

Beleza. Tá. Eu vou ter que entender um pouquinho de Zorro agora, então. Eu vou ter que chamar o Zandara pra entender de Zorro.

Isso, aí são dois pontos que vão ter aqui, né, essa parte do zoo, acho que já atende essa parte do, a gente ia querer dizer que atende já essa parte aí da triagem e tal, e do contato. E a gente tem um segundo problema, que é a orquestração. Aí é o ponto que a gente estava falando, né, que não cabe, o orchestrator hoje ele precisa da lua application, então não faz sentido, ele atende outra necessidade.

Mas, existe a ferramenta que é o Temporal, que a gente tem contratado aqui, que pode ser usado em um outro projeto. Aí eu não sei, Aurélio, você tem alguma... coisa mais de plataforma ou se fica de forma independente para tratar no pós-originação esse aqui é um caso, por exemplo, que acho que alguma API de back-end conseguiria usar o Temporal para orquestrar esse long-run aí, né?

Quem quiser usar o Temporal pode usar ele diretamente, né? Não precisa passar pelo orchestration. Isso, exato. Mas não tem nenhum back-end cross, né? Que faça, por exemplo, esse serviço, né? Então teria que ser um back-end de vocês mesmos, assim, no...

se eu tivesse que construir a linha em si, mas assim, mas eu também avaliaria aí o quanto que eu preciso do temporal aqui, tá? assim, às vezes vale a pena começar simples e não complicar com uma arquitetura mais complexa de orquestrador, quando na verdade o fluxo aqui não vai mudar nos próximos seis, um ano, sabe, a gente fala de colocar orquestrador, tá?

Quando a gente tem fluxo que está constantemente mudando, sendo evoluído, trocar ordem, trocar parâmetros, né? Aqui me parece que é um fluxo normal de if-else no código, às vezes, que é regra determinística muito básica, né? Isso, é que ele ajuda também em algumas outras coisas, por exemplo, retentativas, espera mais tempo, são fluxos mais complexos realmente, se realmente não tiver isso, eu também não vejo sentido.

mas eu tenho para ajudar além não eu não diria que é só o que a única premissa você tem um fluxo que muda constantemente a gente pode ter um fluxo mais fixo mas só que ele mais complexo né você determinar, espere um ano pra entrar em contato de novo, tipo isso, sabe? Aí como é que você vai fazer pra manter essa mensagem durante um ano? Então o tempo resolveria pra você.

É, aqui a ideia é realmente começar simples, então, quanto mais desculpa a gente conseguir enxugar agora pra entregar, eu preciso que o time de Fallout consiga fazer uma triagem. Pra começar, é isso, eu preciso olhar praquilo e falar, isso segue ou não segue. Pra começar, eu preciso que isso aconteça.

E aí o restante das regras a gente joga aqui pro nosso lado mesmo, quando comunica pomelo, quando envia, recebe coisa, aí a gente traz pro lado de cá. E se precisar a gente evolui depois Aí eu vou ter que entender só essa parte do Zorro então Aí eu não sei se Camis e Igor tiveram algum contato com o Zorro

Não, não.

Que aí o que chegar aqui naquele fluxo de contestação vai ter que virar o ticket dentro do Zorro. Aí lá no Zorro já deve ter uma estrutura de fila lá para a turma atender.

E a partir do que eles responderem lá, definirem nos ovos, a gente vai escutar isso e decidir se manda ou não para pomelo.

Só vendo se eu entendi, então, a gente mantém a experiência no app, acho que foi isso que você acabou de falar, Luca, mas só recartulando. A gente vai manter a experiência no app, aí essa experiência no app, quando o usuário clicar, que vai abrir esse ticket no Zorro, aqui internamente.

Xau. Xau.

A ideia é manter a experiência as is, e aí a gente ir evoluindo aquele filtro de pré-triagem que a gente tem, que hoje está simples, mas a gente pode expandir um pouco mais. Mas a ideia é partir dessa triagem que a gente faz dentro do app, coleta as informações das respostas e cria o ticket no Zorro.

Tá, aí a comunicação com a Pomelo acho que a gente já tem né Igor, já existe alguma coisa de integração de conversa com a Pomelo? Sim, é, o que que existe, né? A gente recebe a questão dos abrups, a gente também já tem a questão dos status ali já mapeados sobre disputa, é isso, a gente tem essa ponte já conectada com a Pomelo.

que estaria em tese ali é essa parte, né, dessa integração ali para reunir as evidências e entrar em contato ali, se vai ou não, para Pomelo, né. é por exemplo a não sei é uma dúvida também é se vai ter uma tela operacional né

faz sentido ter uma tela agora, pra poder ter essa visibilidade desses chargebacks? Eu acho que seria dentro do próprio Zorro, dentro do próprio Zorro deve ter... Vamos ter que criar o ticket do tipo chargeback e aí a galera conseguir filtrar essa fila de chargeback específica lá no Zoho. Então a gente concentra tudo no Zoho.

Ah, tem uma outra coisa sobre gestão de prazo, tipo, como que a gente adia essa questão, né, dos prazos de bandeira, de poder rastrear, né? E é essa a questão, né?

Mas para qual parte você está comentando? É porque você tem a disputa, né? E aí você tem um risco do prazo ali. Você tem que fazer uma alocação para... para debitar ali, aí você pode ter esse risco de perda, você pode ter uma inspiração automática. Que toda disputa tem, né? Uhum. Não sei se foi levantado esse ponto também.

Eu acho que essas regras ficam todas do nosso lado, aí vai ter primeiro, regra de prazo de abertura fica aqui na... decisão nossa antes de abrir o ticket na Zoho. Aí, ah, explorou o prazo de, acho que 90 dias que ele tem para poder contestar aquela compra, já nem abriu o ticket. Fala, ó, essa compra passou do prazo, você não pode contestar mais.

Aí ele abriu isso, aí vai ter um prazo, vou chutar um número aqui de 30 dias, pra gente dar um retorno, aí isso aqui vai ser controlado dentro do Zoo. Dentro do Zoo não, na verdade a gente tem que ter a regra do nosso lado pra acompanhar. desde a abertura do ticket, ó, o ticket foi aberto em 4 do 11 de 2026, 30 dias, a gente tem que, é... Reunir as evidências e mandar pro... Reunir as evidências e responder esse cara, e aí a gente precisa de um...

Alguma forma de sinalizar para o time de Cláudio, esse ticket está em aberto, eu não sei se o Zorro faz isso, mas a gente avisa, esse ticket precisa de resposta até tal dia. Então, só para eu entender, então, se a pessoa ou o operador abrir uma disputa, a gente primeiro tem que fazer essa triagem, daí sim a gente entrar em contato com o Pomelo para enviar essas evidências, aí sim, ah, beleza.

E por isso que entra a parte da gestão, que você tem que fazer o tracking, você tem que ter um deadline. Então se é 90 dias não, tá tranquilo. Eu acho que são 90 dias mesmo. Não lembro de cabeça, mas acho que é isso aí.

Aí, uma vez que a gente confirmou, o pessoal respondeu ali dentro do prazo, aí a gente tem que mandar pra Pomelo e acompanhar o prazo de resposta da Pomelo. Tem um tempo de prazo de resposta da Pomelo também na documentação, tem que olhar lá depois. mas tem esse prazo para a gente acompanhar e ir cobrando a pobreza. Eles devem responder rápido, mas se eles não responderem para a gente ir cobrando também.

aí uma vez que eles retornam, aí vai ter esse fluxo de coleta de evidência, provavelmente para essa resposta de tipo, preciso de mais print, preciso de comprovante de compra, preciso de não sei o que. é a gente tem que desenhar isso aqui pensar em como que vai ser se o jogo permite a gente manter o mesmo ticket aberto ou reabrir o mesmo ticket para que

Exiba a informação dentro do aplicativo da pessoa, ou se a gente tem que pensar em um fluxo alternativo aqui? Eu não sei, não conheço o disordem para... fala. Tá, dúvida, é hoje a gente não tem isso na tela, né? Tipo, o cliente vai lá. Não. Não, né? Hoje não, hoje só tem aquela triagem e um abraço.

Ah, e aí teria que ter um fluxo lá de contestação na parte do app, né? É, vai ter que ter essa aba nova, inclusive é bom falar com o João sobre isso. Tem, porque aí eu tô pensando no fluxo que ele dá

e cartão, mas depois a gente pode discutir isso, se não é longo demais. Não, tranquilo. Aí, acho que pra essa parte aqui, a não ser esse time de fraude, a gente tem contato direto com o cliente, a gente vai ter que... talvez envolver uma pessoa consultora, assim, um fluxo com consultores para solicitar evidência. Tá. Mas aí a gente, quando desenhar certinho, a gente...

a gente envolve quem tem que envolver mas beleza acho que fez sentido aqui aí só preciso confirmar então se o time de fraude usa os ovo se eles usarem os ovo melhor dos mundos é só a gente criar o um tipo de ticket diferente e aí, só, bem extra, vai ter que ter essa integração com as ovo pra poder criar o ticket, mas acho que fez sentido.

Beleza. Bom gente, maravilha, vamos desconsiderar então nessa primeira versão a criação dentro do back-off. Tá. Vamos manter lá dentro do zorro, acho que vale um alinhamento com o time de fraude. para combinar esse jogo, e eles considerarem que precisa ter alguma coisa no Becosta, a gente volta a conversar, mas a princípio acho que não precisa não.

fez sentido para a minha explicação beleza é agora vamos prancheta e trabalhar a Aurelio Marcelinho obrigado viu pelas explicações valeu

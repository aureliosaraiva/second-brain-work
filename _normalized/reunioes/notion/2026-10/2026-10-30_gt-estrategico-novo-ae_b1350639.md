---
title: GT Estratégico Novo AE ‣
date: 2026-10-30
datetime_madrid: "2026-10-30 13:59"
datetime_brt: "2026-10-30 09:59"
source: notion-meeting-notes
notion_page_id: 409ed3be185b81089d19e4d0b1350639
notion_url: "https://app.notion.com/p/409ed3be185b81089d19e4d0b1350639"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 10648
raw: _raw/reunioes/2026-10-30_gt-estrategico-novo-ae/notion-b1350639.md
raw_id: reu-2026-10-30-gt-estrategico-novo-ae-2
---

# GT Estratégico Novo AE ‣

## Resumo

### Tarefas

- [ ] Zé e Tati: reunir hoje para revisar o gráfico de conversão (números do meio) com produto e analytics em conjunto
- [ ] Preparar tabelinha de baseline por perfil (dono sem IK, dono com IK, top-up) com conversão e comparáveis, para enviar no canal antes da próxima sexta
- [ ] Tati: investigar causa raiz da baixa conversão no top-up (escolha da oferta \<20%) e passar nova previsão de rollout ao final do dia
- [ ] Investigar por que leads com CCB-Mãe não estão elegíveis na campanha de top-up — pegar casos e mapear onde está o furo (motor, campanhas, esteira)
- [ ] Avaliar esforço de habilitar canais B2B/iForm para top-up na nova arquitetura (ou desenvolver fallback para CCB-Mãe)
- [ ] Tati: enviar V1 da análise de conversão quebrada por perfil nos grupos/canal para alinhar antes de sexta
- [ ] Revisar caso de uso compartilhado (cliente com dificuldade no comprovante de renda) para avaliar se o comportamento do agente foi ideal ou se deveria ter transbordado para consultor
- [ ] Finalizar desenvolvimento da carteira unificada para o time de crédito — previsto para início de novembro

### Progresso

<b>Agente (Auto Equity)</b>

- Primeiro caso pago ponta a ponta via agente fechado na quarta-feira; equipe em período de acompanhamento próximo
- Agente já consegue editar o valor da proposta no meio do fluxo, mesmo após biometria realizada — use case demonstrado na reunião
- Identificado gap: clientes que passam pelo canal do agente <b>não veem oferta de cartão de crédito</b> (a confirmação só ocorre na tela de oferta; consultor via back-office não substitui)
- Prioridade de novembro: tratar refluxos — evitar que cliente seja acionado repetidamente, criar comunicação específica para estimular uso do agente e transbordo priorizado para consultor

<b>Agente de Back-Office (expansão Auto-Fim → Auto Equity)</b>

- Maria liderando; priorizado para Q4 com perfis não isentos (renda, vistoria, residência)
- Agendas semanais às segundas com Sales, back-office e nova arquitetura
- Primeiro módulo colocado em Shadowmode ontem; foco de novembro: maximizar itens em Shadowmode e corrigir acurácias; entrada em produção prevista para dezembro
- Vistoria terá maior mudança de processo: integração com Car Big Data (imagens) para reduzir pendências e possibilitar isenções na PQ

<b>Dados / KPIs — Nova Arquitetura</b>

- Share atual na nova arquitetura: <b>4,5% de pagos sobre aprovados</b> (subiu de 2,5% na semana 1)
- Baseline correto para comparação: <b>9%</b> (considerando os três perfis: dono sem IK, dono com IK, top-up) — <i>não</i> 6% como apresentado na semana anterior para o Manoel Ferreiro
- Queda recente na conversão explicada pela entrada de leads com IK e top-up, que têm baselines diferentes
- Números intermediários do gráfico questionados; alinhado que produto e analytics devem revisar conjuntamente

<b>Top-Up</b>

- Três frentes de problema identificadas:
  1. <b>Campanha</b>: leads com CCB-Mãe não estão recebendo campanha (investigação em curso)
  2. <b>Canais não abertos</b>: B2B e iForm ainda não habilitados para top-up na nova arquitetura
  3. <b>Conversão</b>: escolha da oferta \<20%, possível bug técnico — War Room aberto ontem
- <b>Rollout de top-up na nova arquitetura não acontecerá na semana que vem</b> como planejado; capacidade alocada na arquitetura atual precisa ser mantida

### Bloqueios

- <b>Baseline de conversão sem consenso</b>: números apresentados (9,23% fixo) foram questionados; produto e analytics ainda não estão alinhados no conceito; ciclo analítico não está funcionando adequadamente segundo participante
- <b>Top-up com baixa conversão inexplicada</b>: clientes veem oferta mas não evoluem (\<20%); gravações de tela não mostram nada óbvio; possível bug técnico sem causa identificada
- <b>CCB-Mãe sem elegibilidade na campanha</b>: block list antiga pode não ter sido removida corretamente; furo a ser investigado em motor, campanhas e esteira
- <b>Carteira comercial fragmentada</b>: time navega entre planilha, Decisar Assistido e carteira — pode estar prejudicando cadência de cobrança do boleto IK
- <b>Boleto de quitação IK</b>: 76% dos leads formalizados precisam validar o boleto externo, mas poucos reenviam; problema de fricção jogado para o final do funil
- <b>Escala por perfil bloqueada</b>: não é possível migrar perfis que já batem conversão enquanto outros estão pendentes; decisão sobre quebrar elegibilidade por perfil ainda em aberto para a semana que vem

## Transcrição

Bom dia.

Bom dia. Bom dia.

Bom dia!

Obrigado. Obrigado. Obrigado.

Já só mais uns minutinhos, tá pessoal?

Bom dia, pessoal.

Bom dia. Deixa eu chamar o Zé aqui, peraí.

Ah, tá bom. O Zé falou que tem outra com os Weber e com o Lucas e que ele... Eles devem atrasar um pouquinho, deixa eu perguntar quanto tempo.

Tá bom, ele falou mais uns cinco minutinhos. O Dekker, eu não cheguei a falar com você, você ia querer trazer algum update do Agente? Se você quiser trazer algum update, a gente poderia começar. falando por isso é só acho que o único update da gente é que a gente fechou acho que quarta-feira o primeiro caso pago ponta a ponta com ea

Então, já tá rolando, mas prefiro nem falar que tá entregue ainda, porque a gente tá naquele período de ficar bem perto e vendo se tá funcionando bem e tal. É o que a gente tá fazendo aí nos últimos dois dias. E esse é o grande update aqui da gente, eu acho. Mas nem tem o material. Quer dúvida?

Desculpa. Dúvida rápida, que eu já sei a resposta, mas só para confirmar. O cliente que segue... a oferta e agora toda a esteira e o fechamento via agente, ele não vê uma oferta de cartão de crédito, certo? Certo, precisamos mudar isso. Tá, tá bom. Então aqui, aí só para, acho que mais para o Mazzucchi aqui, para a Tati, para socializar com todo mundo. Então, dentro daquele número, eu...

Posso ter clientes que são elegíveis ao cartão, que é aquele cara que o carro não tem mais de 15 anos, ele não é garantidor, mas ele não vai ver a oferta do cartão porque ele passou pelo canal do agente. Então também é uma quebra. dentro do número de pagos aqui de AutoEC.

Na semana passada, se o consultor faz oferta, ou se a tela faz oferta, você sempre tinha oferta. Então, tipo, se você tem um problema nos dados históricos, isso não pode explicar, sabe? Mas, daqui pra frente, sim. Isso é uma coisa que a gente precisa ver. Eu só queria complementar que... Com o consultor também aconteceria, tá?

O usuário hoje, se ele não vê a tela de oferta e ele não seleciona na tela de oferta, é só ali que tem a confirmação. Então, se passar por um consultor e passar a falar, mesmo que ele volte para a experiência depois... e siga pela experiência, ele não tem confirmação. A confirmação é obrigatoriamente na tela de oferta hoje. Ele tem que confirmar e depois ir para o consultor, né? Se ele não confirma e vai para o consultor, aí a oferta também de cartão, ela se perde, ela não é feita.

Perfeito. Se ele tiver na tela e o consultor selecionar pelo back-office a oferta, ele não confirma. A confirmação tem que ser na tela. Olha o que eu tenho a sinal. Interessante.

Boa, fechado. E aí a prioridade de novembro é refluxo, certo? Acho que vale dividir aqui. teve a entrega da tela de resumo né então quer meio que a confirmação de valores então a gente também consegue fazer essa confirmação de valores se precisar mudar o valor da proposta ali consegue mudar o valor da proposta mesmo depois do cliente já ter selecionado a oferta

E aí o próximo passo então é a gente, ou a gente conseguir tratar esses refluxos que foi o gap que a gente pegou na última conversa. E aí fica pra dezembro. atender top-up e garantido. Acho que é isso que eu falei, certo? Deixa eu só tirar umas dúvidas aqui. Esse ponto que você está falando, Tati, é o que a gente comentou de ar de refluxo, certo?

é isso mas aí a gente eu tinha uma data aqui que era novembro para isso é não esse ponto específico nem puxei para o década a gente tem uma agenda semanal é eu vou vou puxar com ele ainda Acho que esse dá para priorizar, que daí acho que é um ajuste só no prompt aqui, o que o Masuki está falando, é que a gente pegou os casos de clientes que ficam fazendo vários refluxos, né, e aí a ideia é a gente tirar...

a chamada de refluxo para o cliente quando for a segunda tentativa para ele não ficar tentando várias vezes subindo para a formalização analisar várias vezes né e aí o que a gente quer fazer é dar uma atenção para esse perfil, para esse cliente que teve essas retentativas e aí o que a gente pensou

Eu posso estimular que ele fale com a gente, então talvez uma comunicação específica falando, olha, vi que você está tentando aqui mandar o seu documento de renda algumas vezes, posso te ajudar? E aí isso já puxaria o agente. Então eu não sei se tem algum agente do seu lado, eu acho que não, acho que é só eu criar a mensagem mesmo.

e a gente utilizar esse evento, e aí transbordaria para o consultor, transbordando a gente prioriza no atendimento. Então, o que entrou, Masuki, eu já alinhei com o time comercial para eles priorizarem os casos que estão entrando de refluxo. Mas isso fica ainda num looping ali entre cliente e back-office, né? O que a gente vai melhorar é esse ponto que eu falei, então evitar que suba para o cliente, fazer essa comunicação ali específica para esse ponto ali de refluxo.

estimulando o uso do agente e, se precisar, o transbordo para o consultor, priorizando. E só um ponto que eu acho que a gente comentou na última, não sei se foi aqui ou se foi na Manfla que a gente fez de modernização. que tem a questão do próprio, a expansão do agente de back-office de auto-fim para auto-equity. E aí a gente entendeu o que é trabalho do Decker, o que é trabalho da Maria.

Tá bom, do agente de back-office a Maria tá já puxando aqui né, já tem a tá priorizado para a Q4 entrar com esses, com os não isentos ali, renda, vistoria. residência e aí a gente já tá tendo essa conversa junto com o time de AI Factory de Sales para eles se conectarem tá. Então, não sei Maria, você quer trazer mais alguma informação?

Ah, esse é redundante, mas é isso mesmo. A gente está tendo agendas às segundas-feiras com sales, back-office e nova arquitetura para programar isso. O roadmap tá seguindo, a gente já colocou o primeiro em Shadowmode ontem. Agora, o foco é colocar o máximo possível em Shadowmode durante o mês de novembro pra ir corrigindo as acurácias.

e virá em produção durante o período de dezembro. mudança do jeito de fazer versus quanto que automatizar o trabalho aí do time da Raquel, do Gui, que vocês estão colocando. O que eu acredito que vai ter mais mudança no jeito de fazer é o de vistoria.

Porque a gente tá vindo com um modelo de se conectar com o Car Big Data e utilizar as imagens que tem lá disponível pra reduzir índices de pendência e etc. Esse é o que mais deveria ser mudança. Quando a gente chegar na etapa de formalização, que também seria um pouco mais de mudança do jeito de fazer. Mas esses outros três é mais automatizar o trabalho mesmo do que o time faz hoje.

que é residência, aí renda e vistoria, né? Mas vistoria tem esse diferencial que eu queria usar a base de imagem do Carnaval Indeito. Mas a gente faz isso hoje, assim, quando... É porque quando a gente tem algum... A gente, antes de pendenciar, a gente tenta consultar na candidata pra ver se tem alguma falta que a gente consegue dispensar ali, ver a questão de avaria, de posição. A gente já faz esse processo hoje manual.

Acho que o principal ponto é a aderência, né? Por mais que o time faça manual, a gente pegou em algumas entrevistas que nem todo mundo faz. Eu acho que tem uma questão de você padronizar um pouco a tecnologia a favor disso, e quem sabe... E tirar a subjetividade também, né, que essa foto seria válida ou não.

É, dá pra até pensar aqui que isso acontece muito no final do processo, né? Mas a gente vai ter acesso a informações de cada Big Data, principalmente na base full, que a gente poderia fazer coisas na PQ. Então se pegar o caso extremo lá, o carro tá em cima de um guincho, ou ele acabou de entrar num pátio de... A gente fez isso né, até pegou um caso aqui com o legal que...

A gente fez um processo que o carro era do C6, o C6 retomou e a gente fez ele e o cliente conseguiu, eles baixaram o gravata. Mas se a gente tem imagem da Car Big Data, o carro em cima de um guincho entrando num pátio... mata na PQ, né? Por que eu vou fazer isso depois na vistoria? E até antecipar, né? Se já tivesse imagens já de uma qualidade suficiente, eu poderia aumentar a taxa de isenção, por exemplo, de vistoria com os dados que se tem. No outro extremo positivo, né?

Isso.

Eu acho que vai ter esse número que talvez a gente pega por questão de analista, enfim, mas eu não acho que vai dar algo tão grande ali, mas essa parte da gente bater pátio e tudo que eu acho que não eram, talvez sejam informações que a gente consiga puxar mesmo mais para PQ.

Acho que isso daí vale, agora que tá quebrado, né? Porque antes a gente acabava consultando isso só lá na polícia de contrato. Porque era por consulta. É, exatamente. Tem que mudar a mentalidade de uma coisa que é por consulta pra um negócio que é uma base full com consultas diferentes disponíveis.

Boa, vamos falar sobre isso.

Boa. Osar, você pode me pôr o slide aí, por favor? Que daí acho que fica mais fácil pra você navegar. Hoje a gente vai dar um zoom aqui nos dados na parte de quê? E aí a gente queria falar também um pouquinho de topar, então Zé fez uma análise aqui para a gente discutir.

Foco no sinal A.

Bom, gente, bom dia. Então, aqui eu trouxe dados gerais de início, tá? Então, aqui mostrando um pouco pra vocês em relação ao share que a gente tá hoje em Novo Autoect, em relação a todos os aprovados. A gente tá aqui em 4,9%, tá? com um percentual baixo. Em relação a pagos sobre aprovados, como que a gente tá em relação ao baseline. O baseline que vocês estão vendo aqui em cima, de 9.23, ele considera três perfis que hoje estão dentro da jornada.

Então o perfil é dono, sem IK, o perfil dono com IK e o perfil top-up. E aí isso geraria, e aí todos esses três diretos, tá? E aí, aqui, 9,23% seria o baseline do antigo Hoje a gente tá, e aí considerando aqui as últimas 4 semanas, a gente teve essa queda

E aí principalmente por causa da entrada de Leads com IK e também Leads top-up E aí é o que a gente vai passar um pouco mais hoje Lucas, deixa eu só fazer um comentário Eu posso ter perdido algum ponto aqui, mas a primeira vez que eu vejo esse número de 9 A gente sempre fala que é 4 contra 6

Por que ele está diferente agora? Porque depende do perfil que a gente está observando. Então, ao longo da entrada de novos perfis, esse baseline vai variando. Mas ali ele continua constante, o 6, por exemplo, ele continua constante para o LIDL, que ele é dono e ele não tem aqui, por exemplo, então ele fica nesse 6%.

É pra topar que já vai em outro baseline. Mas pra mim fica bem confuso isso, eu acho que a gente deveria ter uma tabela que mostra, assim como a gente faz em seguros, que tem uma coluna que faz assim, esse é o total, aí tem o sem OGM, aí tem a arquitetura.

Aqui eu não tô conseguindo comparar as coisas direito aqui. Eu entendi que tá correto, tá? Parece que o que você tá trazendo aqui é o 100% correto. Mas pra mim tá confuso a gente conseguir acompanhar isso. Eu não sei agora se a gente tá longe ou perto da meta.

Mas o Lucas, Lucas não, Zé, esse 9, a gente está falando de qual perfil de público? São os três perfis que estão hoje na esteira. Então, o top-up, o dono sem I.Q. e o dono com I.Q. São esses três. é agora a minha cabeça deu um nó eu também achei que agora que eu tô vendo também achei que ficou um pouco confuso porque quando a gente olha tipo o exterior atual de auto é que o

Abre até com a planilha dos KPIs. O número que tem é esse, 67, sabe? Não é esse 9. Então, não sei se a gente deveria olhar pra ele. É que, acho que, só falando um pouquinho de perfis, o perfil não-dono, que é o cliente que não é o dono do veículo, a gente precisa usar um garantidor e tal.

Ele é 30% do volume dos nossos aprovados, mas ele deve ser 10% da nossa originação. É um perfil que converte muito mal. Então, como na nova arquitetura a gente não está atendendo esse cliente, ele estava... É um cliente que acaba manchando o nosso baseline, basicamente. Então, é por isso que eu acho que dá essa grande diferença. Antes a gente não estava fazendo essa separação.

Pois é, mas deixa, desculpa aí, deixa eu te cortar só por um momento, é que eu acho que não tem, eu não tô nem discutindo o mérito da coisa, eu tô discutindo a forma que a gente mostra. Porque se fica na fala, porque aí o Lucas tá explicando, não, porque aqui tá o IK garantidor e tal e tal.

Aí você fala, mas aqui é 30%, não sei o que, difícil de entender. É uma tabelinha com qual é o público, qual é a conversão, o que é comparável, uma tabelinha com todos esses dados que vocês falaram aqui, mas pra gente ver na tela. Porque a nossa capacidade cognitiva não é a de um LLM, é difícil orquestrar isso tudo. Então, eu não sei agora se a gente está perto ou longe.

Fale por você, capacidade cognitiva, acho que estão no mesmo nível dos LLBs, não é brincadeira. Vamos humanos. Vamos humanos. É que o cross-check bate aqui, tá? a gente tá fazendo, tá pegando 4 ponto alguma coisa dos aprovados e a gente tá fazendo 2.2% dos pagos, então a ordem de grandeza...

da eficiência tem que ser mais ou menos essa, metade, tá? Então o cross-check conversa, melhor aqui de 4 para 9 do que de 4 para 6. Mas eu concordo com você, Masuki, acho que uma tabelinha ajudaria aqui a ter os diferentes públicos. Mas assim, o 4.5, vamos esquecer o último ali que caiu, porque colocamos o IKEA, o garantidor ali, o outro público.

Mas o 4,5 contra o 9 é o comparável? São públicos comparáveis os dois? É o mesmo público? É o que o Zé falou. O Zé falou que é comparável. Exatamente. Porque ele escolheu os públicos. Aí, como eu não consigo criticar ele por isso, porque eu não fui lá na base e escolhi os públicos, eu consigo fazer o cross-check, e o cross-check parece fazer sentido.

Como eu tenho o dobro de aprovados passando aqui na esteira do que eu tenho de pagos, a eficiência tem que ser a metade. Perfeito é que semana passada a gente a gente nos fizemos a gente preparou o material para o Manoel Ferreiro e nos fizemos essa pergunta várias vezes se o número é comparável e a resposta sempre foi sim é comparável 4 contra 6 é comparável. E o que nós estamos conversando aqui agora é que não era comparável.

Então, só pra gente aqui ficar todo mundo na mesma página. Então, o número estava errado na semana passada, levamos o número pra mão, perdoou, errado. O número correto é 4,5 contra 9. Só que aí pra gente... organizar o nosso pensamento, seria ótimo uma tabelinha com todos esses nomes aí. Então, é isso mesmo Zé? O quatro e meio não é com seis e sete, é com nove.

Aqui é considerando todos os terapeutas que já estão aqui.

Boa, mas eu acho que eu posso preparar a tabelinha, então, com os três perfis que estão e aí a comparação ali, até para não ficar muito... difícil de entender, até porque aqui agora, ao longo da apresentação, vai mudar também esses 9%, tá? Porque a gente só vai ver top-up agora, por exemplo, então aqui é o que vai passar. O Luca, desculpe, a notícia eu acho que é boa também, porque antes era 2,5, né?

volta lá. Então ele vem crescendo, com as iniciativas que a gente tem colocado. Aquele 1 ali é semana 1, certo? Isso. Era dois e meio, foi pra quatro e meio.

Então ele vinha melhorando. O ponto é que agora caiu em função dos novos públicos que a gente colocou.

E aí esse ponto assim, e desculpa só pegar nesse ponto aqui ainda né, por que que é importante a gente ter noção de onde o alvo tá, porque a gente vinha fazendo uma série de projeções com aquele waterfall sempre comparando 4 contra o 6. e tentando entender o quanto cada coisa que entra acrescentaria de conversão. E agora o nosso alvo está mais longe, então acho que aqui a gente precisa refazer aquela...

aquela análise, para entender de fato se a gente não tem aqui que corrigir alguma rota, algum ponto adicional.

Sim, eu pego essa tabelinha com o Zé e faço essa análise e passo para você, tá bom? Mas eu acho que a da monthly review era de elegibilidade, não era? que aí muda. Aqui o que a gente tá apresentando era pago. Ah, conversão. Era crédito. Era conversão. É... Só algumas perguntas aqui que subiram no chat, tá?

Aqui a gente tá pegando as últimas quatro semanas com sete dias, tá? Então, do dia 28 do 9 até o dia 25 do 10, então tem esse ponto de maturação, tá, Mari? E aí aqui, só para explicar esse 1.4 ali, seria o share de pagos há 4 semanas atrás e hoje o share de pagos está em 2.2.

em relação total B.U. que a gente está fazendo hoje. Então, tanto Nova Alto Equity quanto a antiga, juntando os dois, Nova Alto Equity é 2,2% dos parques.

É, eu não estou convencido desses números, não. Acabei de mandar essa mensagem para a Gabi. A gente precisa revisar. Eu acho que os patamares fazem sentido, mas acho que principalmente a pergunta do Felipe é boa. O 9.23 é impossível dele ficar constante se você está mudando o público.

Vamos revisar, mas acho que não é só o Zé revisar, eu acho que a gente tem que sentar produto e analytics e fazer em conjunto essa análise.

Mas você tá falando, Lucas, você tá questionando todos os números aqui? Não, os do meio. Os do meio, é, também.

É, eu acho que a gente precisa, acho que, mergulhar bem aqui, porque a gente tá falando sobre isso já algumas semanas, né? Acordo. E aí a gente fica aqui meio perdido. Nós todos, tá? Quando fala gente, nós todos. Obrigado.

Pelo menos o real tá correto, o da arquitetura nova. Os 4,5 é isso mesmo. A gente levou certo, os 4,5 tá certo. Só não sei agora se o baseline é 9. A nova arquitetura é 4,5. Considerando todas as superfícies. O que nós temos aqui que mergulhar é de fato qual é o baseline.

Quão distante a gente tá aqui do... Legal. É isso. Porque a gente tava falando, né, nessa semana na monthly, que a nossa visão é que nós chegaríamos em novembro ou em dezembro já muito perto do 6 e que a gente ia começar a escalar. Sim. Essa foi a mensagem que a gente passou, então se a gente tá muito longe, na verdade a mensagem não é essa, a mensagem é, nós não sabemos e nós estamos com um problema grande aqui. É, assim, se o que estiver jogando pra baixo for top-up, a gente consegue isolar, então vou até trazer esse ponto depois, a gente consegue, sei lá, rolar alta quem é First Loan.

com todos os perfis e top up a gente poderia assegurar se é o que tá jogando para baixo tá então para mim acho que é importante a gente ver como que tá conversão desse grupo que já é tá elegível e assim por exemplo se a gente vê putz eu e que tá ruim o garantidor quando entrar tá ruim

Dá para a gente desenvolver para só rolautar perfil ouro e não isentos, por exemplo. É um desenvolvimento a mais que eu estava evitando, mas se a gente chegar num nível de tipo, putz, não vou conseguir rolautar em novembro, dezembro, pode ser um caminho para a gente seguir também.

Então rolauta alguns perfis e outros eu vou trabalhando para... melhorar a conversão. Tati, mas essa queda aqui da semana 4 é I.Q., é entrada do I.Q., é isso? É Topap também. Topap, os dois? Os dois, I.Q. e Topap. Mas vale revisar... Pra mim é mais o Topap do que o I.Q., tá?

Mas vale revisar, porque a gente já estava olhando esse número com essas premissas aqui de topar, pedir, que a gente falou disso semana passada, então eu concordo que a gente tem que dar uma mergulhada aqui. Isso, a gente vai revisar isso do meio, Zé, vamos se juntar hoje para a gente revisar esse gráfico.

Desculpa, vocês têm isso aqui? Se a gente congela os públicos, fica mais fácil de a gente avaliar Eu posso ter um público congelado que é o triplo isenção Qual que é a nossa... como é que tá a nossa conversão e como é que é o baseline Aí você congela o outro público, entrou o Ike, como é que tá a nossa conversão, como é que é o Baseline. E aí no final só a gente soma tudo. Perfeito. Aí vamos colocar isso numa tabela que eu acho que fica bem visual.

Essa tabela de triplização a gente já tentou trazer algumas vezes, ficou mais difícil, porque são 8 perfis gigantescos, assim fica um pouco mais complicado de acompanhar. é por isso que a gente tentou trazer nessa de três perfis, mas a gente pode ver um estilo aqui de tabela que deixa mais simples aqui para acompanhar os baselines, tá?

E só passando então aqui como a gente estava conversando então a queda que a gente estava vendo. Vamos primeiro no Ikeda, depois a gente volta no Tapapia. Então, aqui em EQ, tá? Qual que é o ponto? Aqui a gente vê a mesma questão que a gente estava vendo em relação aos leads que...

não tinham IK e que eram donos aqui também. Então a gente consegue fazer a entrega completa de documentos, mas no final do funil a gente não consegue pegar esses livros. Então, o que a gente fez aqui? Então, a gente acaba perdendo ali eles, tanto na parte da mesa de renda, residência e vistoria, quanto também na mesa de formalização.

O que eu queria trazer para cá, o que a gente pegou, a gente vai dar mais um deep dive nesses casos de EQ, mas o que a gente pegou, o comercial ele chega, até falei com a Ana, tá Bergamim? O comercial chega a entrar em contato com o cliente pedindo o boleto, mas o cliente não manda na hora. Então tem que fazer aquela cadência com o cliente. A gente pegou alguns casos que não apareceram ali para o comercial, três casos, acho, que não subiram para o comercial.

fazer esse contato com o cliente. Então, não sei se pode ter algum problema, por isso que eu falei que a gente vai dar um deep dive, mas eu entendo que aqui a conversão... Ah, desculpa, antecipei, né? Eu entendo que aqui o problema tem essa questão do cliente não mandar na hora essa documentação e aí ter que entrar na cadência e isso poder se perder.

Não sei se acontece na esteira atual, imagino que sim.

Bom, eu acho que é o que a Tati já falou sobre, mas então um dos problemas, o problema que a gente está tendo aqui é em relação a esse boleto. com o lead que tem aqui, confirmando aí a quitação do I.Q. Então, a gente ainda vê aqui a mesa de renda residencial da Historia de Informalização, assim como a gente tinha visto no perfil na semana passada.

mas tem essa questão que aí no final ali do funil a gente não consegue pegar esse boleto com lid e aí acaba que a gente perde ele E é que eu acho que é muito trazer para a discussão como que a gente está fazendo essa confirmação, se tem algum tipo de possibilidade de mudança ou algo parecido. O Lucas, e esse pago no final da arquitetura alegada é quantos por cento ali?

Seria 1.56% Não, mas ali... Não, esse é o baseline, né, Zé? Eu acho que eles... Mas aí, Masuco, você quer saber da nova, né? Não, eu quero saber daquele waterfall ali. Ele é da nova arquitetura, certo? Que você mostrou agora. Isso, exatamente. Se você desenhar sua waterfall pra arquitetura antiga, na ultimo bloco que é verde, que é escrito pátio e tem 5%, ele é quanto?

Ele é a conversão, é o nove? São números diferentes, né? Ah, porque eu tô perguntando isso, eu queria só saber a distância que tá na nova arquitetura da legada. em cada um daqueles bloquinhos, em cada um daquelas perdas.

Aonde está o problema? Seria o 3 dividido por 55 ali no caso, né? Porque são 55 no topo ali, não são 0, 1, não sei o que é isso. Isso, mas é que ele tá perguntando na antiga, quanto que seria, deixa eu só pegar aqui rapidinho Eu tô comentando isso só pra saber qual é a distância, aonde e aonde tá o principal problema do quê?

da da nova em relação a legada, porque obviamente você tem quedas grandes ali, né? Tem dois blocões de cinquenta de sei lá, mais de vinte por cento de queda.

Mas, cara, se não tiver agora, tranquilo, vamos seguir. O que eu tinha de hipótese aqui era a questão do atendimento aqui, de tá ruim ali pro comercial conseguir fazer a cadência. Mas aonde você vê isso naquele waterfall? Desculpa, Tati, vai no waterfall ou não? Volta lá, não sei se dá pra ver lá, deixa eu ver.

Esse é o que vai para o comercial? Isso, esse é exatamente aquele problema do boleto. Ah, tá bom, porque daí assim, o comercial tá... Hoje a carteira do comercial tá espalhada, então tem coisa que ele vê numa planilha, tem coisa que ele vê no Decisar Assistido, outra coisa vê na carteira, e aí a gente tá com o backlog aqui pra unificar tudo na carteira.

Eu tive alinhamento pra eles priorizarem refluxo, transbordear, mas eles têm que ficar navegando, né, tudo isso. Então, eu acho que pode estar se perdendo, mas falando com a Ana Brum, ela falou que está funcionando ali, que eles estão conseguindo atender, fazer a cadência, mas eu acho que pode estar prejudicando, isso é uma hipótese.

Isso também é visão safra, Zé? É visão safra, sim, para conseguir ficar comparado ali com a antiga.

Mas esse ponto que você falou, Tati, primeiro, como que a gente confirma essa hipótese? Segundo, nós temos já previsto alguma evolução, algum desenvolvimento para endereçar isso? Sim, a gente tá só terminando ali o desenvolvimento da carteira para o time de crédito, daí essa é a próxima prioridade. Boa. Então, novembro, comecinho de novembro já entra isso.

Tem mais mensagem aqui desses lados, né? Aqui não, então aqui a expectativa é que com base nessa mudança a gente consiga mudar o... a confirmação do IK, pegar o boleto ali do Lidia, é isso? Sim, só que daí as outras caixinhas ali de mesa, a primeira caixinha, né, mesa, renda, residência, vistoria, que além do IK, é aquele problema que a gente já tem, né, além do IK ele tem que comprovar renda, residência ou fazer vistoria.

e aí tem o refluxo. E a última caixinha ali vermelha também é em relação à política de contrato, mesma coisa, né? Então, além dele ter EQ, ele pode dar grey zone na política de contrato por algum outro motivo. é isso né mas falando do IPA especificamente o ofensor é na primeira caixinha você tá falando aqui aquelas duas caixas vermelhas grandes ali isso é para todos os públicos

Isso. Isso acontece, tá? Que é outro problema que a gente já tinha diagnosticado. Isso. Perfeito. O do IQ é só a primeira. Isso. É isso, né, Zé? Entendi certo. Isso mesmo. Mas de formalização a gente mudou né, ali para não ter o descarte e tentar... Mudamos, mudamos e aí na sequência a gente vai evitar que suba para o cliente o refluxo para não ficar onerando também a esteira né.

e vai direcionar o tratamento desse refluxo. E outra dúvida aqui embaixo que está escrito por perfil no ouro, a mesa de comunização nega 36% das entregas, a gente está falando das entregas dos boletos?

O texto. É sim, sim, eu estou a ouvir.

do boleto é porque no ouro não tem não tem a ver em si com com o boleto tá aqui tem a ver com outras coisas que lá no final a formalização acaba negando por favor Obrigada.

Oi boa aqui tá de mais algum ponto em relação a isso de que não acho que só vale a gente dá um deep dive no equê né para ver se essa hipótese que eu tô falando faz sentido você tem mais alguma coisa porque a gente tinha é analisado antes que o e que ele melhoraria ali a conversão né aí eu não é eu não consegui ver aqui se realmente tá trazendo

é uma melhora ali no acredite o Andy acho que vale trazer o comparativo da esteira antiga para gente ver se são os mesmos gargalos né chamar o bergamim aqui para entender o que pode estar sendo nossa função na nova arquitetura

Sobre isso do boleto, eu preparei alguns números aqui, mas a volumetria ainda é muito pequena Então aqui eu tentei quebrar onde esse ponto do IKEA acaba travando ali depois de formalização Então eu separei aqui só Novo Alto Aéreo, tá? Peguei como referência o LID SENC. O que que acontece, tá? Então dos 21 ali que são formalizados...

em até sete dias, 43% deles revisam a proposta, eles chegam ali a dar uma olhada na proposta, revisar ela e entender. Os outros ali já nem revisam, eles nem olham a nova proposta E a parte de validação do I.Q. externo, então ter certeza desse boleto ali Seriam 76% que precisariam fazer

essa validação. Então pegar ali o boleto e tudo mais. E poucos deles chegam ali a reenviar. Então acaba que tem realmente esse problema da gente conseguir pegar o boleto de quitação confirmando a quitação.

O Bergaming, na esteira atual, esse problema, eu entendi, eu vi que você balançou a cabeça na hora, tem o mesmo problema do cliente não mandar o boleto, mas vocês têm algum... algum outro, sei lá, algum outro formato que consiga fazer aquele mandio? Eu acho que a gente filtra melhor, Tati, no momento de virar a pasta. Aqui eu acho que a gente tá jogando a fricção mais pra frente, por isso que a gente tá vendo mais esse problema, sabe?

Eu posso até confirmar aqui em que momento que a gente pega o boleto, se é antes de mandar a pasta, por boa prática assim, sabe? Mas, talvez, é por isso que a gente acaba não mandando pasta do cliente que ainda não gerou o boleto ou não conseguiu gerar esse boleto. Então, acho que é diferença de fricção aqui, não necessariamente...

um problema da jornada, tá? Acho que no fim tem que ver o o net, né? O pago por aprovado mesmo, se o fato da gente jogar esse cliente lá pra frente pra começar a tratar isso tá valendo a pena ou não.

Boa, beleza. Vamos olhar, então.

É, ir para o top-up, então? Bom, deixa eu passar aqui para o top-up, então.

Então Topap aqui o problema está sendo diferente, o ponto é que a gente não está nem conseguindo pegar qualquer tipo de documentação que a gente precise Não é nem documentação, tá Zé? Porque Topap não tem documentação, né? Ele só faz, alguns não são isentos de renda, né?

Mas a minoria é... O que ele faz é fixe, durto, len, o que tem é mais biometria e fixe pra pasta. Isso. Mas aí o ponto é que a gente não tá conseguindo nem movimentar eles ali, pelo menos nesse topo do funil. E aí, Tati, se você quiser falar um pouco ali dos use case que ontem a gente estava vendo sobre Acho que vale a pena aqui Aqui, pessoal, o que eu queria trazer de top up é A gente ontem abriu um War Room com o time para a gente entender o que está acontecendo com a conversão de...

de top-up, aqueles problemas que a gente tinha, a gente resolveu, mas o que a gente está vendo é que o cliente não está evoluindo da escolha da oferta, então a escolha da oferta não está aparecendo aqui, mas... A escolha da oferta tá baixíssima, tá nem 20%. Então, tem dia que não entra nenhum cliente, então tá muito esquisito, pra mim tem algum problema a gente tá analisando ali pra entender o que tá acontecendo.

E aí, o que eu queria trazer de mensagem aqui é, a gente estava falando de rolar o Tapa Papi no final do mês, mas sem acertar isso, essa conversão, não tem como. Então, é, exatamente, é um risco, né, a originação. Então, espero hoje ter uma resposta ali com o time do que que tá acontecendo. Se for algum bug a gente vai corrigir e semana que vem a gente ver se vai evoluir ou não pra gente caminhar pra um rollout. Porque o que tava pendente até então era a parte do Grey's Annual de Crédito que a gente tá testando.

Então, daria pra entrar semana que vem. Mas sem essa conversão, sem a gente identificar por que o cliente não está evoluindo da escolha da oferta e do restante do funil, a gente vai ter que segurar ali o rolão. E acho que é aquele ponto, Tati, que a gente falou agora antes da reunião, que é esse cliente ele vê uma oferta.

E ele não segue, a conversão está baixíssima. Mas ele está procurando a gente em outros canais ou a gente está impactando ele de alguma forma com mensagem, tudo para entender se... Acho muito pouco provável que todos os clientes estejam desistindo, eles não estão avançando na esteira, ou a gente tem algum problema ali, algum bug de experiência ou dentro da própria jornada, mas seria bom ver se esse cliente está procurando a gente de outra forma, se ele está ligando aqui, se ele está mandando mensagem, porque ele quer contratar.

a operação e não está conseguindo.

Eu ia perguntar se tem gravação de tela, pra gente ver se tem alguma coisa muito bizarra aí. E esse negócio das mensagens é um clássico, a gente tenta implementar o autosserviço e desencana de... de incentivar o cliente a voltar para a jornada, relembrar ele, não sei, não estou dizendo o que está acontecendo aqui, tá, mas já aconteceu muitas vezes no passado.

é eu acabei acompanhando aqui no Slack também o time falou que os aí André não acho que é com você Os líderes com CCB-Mãe não estão elegíveis na campanha. A gente tinha falado há um tempo atrás e estavam. Comigo? É, André e eu, Tati. É, é com você? Desculpa. Não, não... Consegue me ajudar? Não, é porque não sei se você se recorda, André, a gente tinha feito um block list.

para quem tinha CCB mãe que eles não poderiam tomar Topap, por quê? Porque o Topap não estava pronto. Agora que a gente implementou o Topap, que eu me recordo, a gente já teve esse papo com o Tega e isso já deveria ter caído, mas acho que valeu a pena.

Isso, já subiu, acho que nas últimas duas listas, para ser sincero, subiu mais. Então, eu tive essa resposta. mas o time acabou de falar que não está elegível. Acho que vale olhar. Que time falou que não está elegível? O de estruturação e reestruturação. A minha squad aqui.

A Escola de Destruturação e Reestruturação, que desenvolveu o fluxo de Itapaca na nova arquitetura. Mas aonde que não tá elegível? Até pra gente poder corrigir, porque se não tem uma regra... de motor que impede, a listas já está sendo gerada com todo mundo, sem filtro. Onde que, em algum lugar tem uma regra que...

que torna eles ineligíveis. É, vamos... Na TED, a gente pega alguns casos, porque tem vários pontos, né? Tem a inteligência da pré-aprovação, que até, junto com o Tega, a gente pode ver se tem algum critério que está aprovando ou não. Essa foi a única que eu consigo validar, essa e motor, pelo menos essa, pelo que eu entendi, está gerando na lista Pode ter um erro no processo, claro, vamos investigar mais

Aí depois isso passa por um sistema de engenharia, que é o de campanhas, a gente pode validar Depois a gente pode validar quando ele entra na esteira, que tem análise Acho que é um ponto de atenção que o time identificou, mas vamos pegar alguns casos e ver onde deve estar esse furo Tá bom, chama a gente pra gente tentar ajudar Sim, já tá mandando aqui, tá?

Mas, ainda assim, não é só esse o problema, tá? Isso aí é para CCB-Mãe, quem não tem CCB-Mãe, a gente tem que entender ali o que está acontecendo para a baixa conversão, tá? Então, hoje o foco do dia é isso, espero ter a resposta. até o final do dia para a gente já alinhar aqui como é que a gente segue com essas listas. É estranho o que coincidiu com todas aquelas melhorias de automação de geração da lista, né?

que antes era feita o manual pelo time lá do Tébia pode ser que a gente encontre alguma falha ali no processo vamos tentar ver juntos tá, é, eu vou... Eu já mandei aqui a mensagem no canal que tinha, só vou adicionar vocês, tá? Tati, só lembrando que quando a gente habilitou para 100% da CCD-Mãe...

na nova arquitetura, a gente ficou umas três semanas habilitado, não entrou lead nenhum Isso, aí a gente fez a correção Então, aí começou a entrar de novo e aí entrou alguns clientes e pelo que eu tô entendendo agora é reduzir de novo o volume, é isso?

Não, com o CCD mãe nem entrou na nova esteira Ontem eu peguei um caso que entrou ainda pela antiga e aí esse ponto é importante falar também Por que que entrou pela antiga? Ele veio de B2B, então a gente só desenvolveu o top-up nos canais de... no canal vindo do app, então quem vem de fórmula B2B ainda não tá elegido.

O que eu estava entendendo aqui era ter um papo com o Rodrigo. Provavelmente a gente vai ter que priorizar, isso aí que eu não falei com você ainda, Gabi, mas a gente vai ter que ver como priorizar a abertura pelo menos do lead de forma ali para esses leads e para o B2B não deve ser diferente ali, o esforço deve ser parecido.

porque senão a gente vai continuar tendo cliente com CCB mãe nascendo na arquitetura atual e aí o problema é que ele deixa de ter a CCB mãe então a gente vai ter que priorizar isso Gabi, pensando no roll out? só vai impactar ali a iniciativa de modernização de negociação.

Mas eu entendo que não tem outro caminho.

Assim, tem um lado positivo que a gente passa a ter um fallback, digamos assim, né? Se lídios com CCB mãe puderem fazer na esteira antiga e a gente tiver algum problema, a gente consegue jogar ele pra antiga e processar. Pode ser isso, ou uma ou outra.

É, hoje se CCB mãe, Topap e Floresta Antiga, ele vai seguir, só que na hora que for gerar os contratos, ele gera uma bagunça ali, porque ele ainda não tem esse conceito Então, pelos casos que a gente viu, que o cliente conseguiu chegar até o final, talvez o esforço que a gente tenha que ter é só no final do processo É só na hora, de fato, de gerar o contrato, de ver que tá ligado na CCB-Mãe

e criar no lugar certo, então tem dia não ser um esforço tão grande, não é uma questão de nossa, a gente vai rever toda a história antiga para adaptar-se a ser bem mais top-up, então deve ser algo mais para o final ali na parte de contrato e o onboarding para a serviço.

É, acho que tem que avaliar isso, o que a gente desenvolve mais rápido, um fallback para top-up que eu acho que não é o ideal, né, até porque a ideia é que a gente rolava de top-up quanto antes, ou habilitar os canais Bitforme e B2B para a sua pátria.

Acho que a gente tem que avaliar isso.

Mas beleza. Mas o Tati, mas aí nesse caso, clientes que têm CCB mãe, por enquanto eles não estão conseguindo pegar Toclap.

é que agora a gente pegou esse problema do da campanha né dele não tá recebendo a campanha para ir para o app mas se isso tiver certo ele consegue é só se ele vier do lidiforme ou de um problema é o aplicativo O problema é o aplicativo? Não, o aplicativo tá certinho, se chegar um cliente, se o cliente receber a campanha de Top Up, ele vai ser direcionado para o app e ele consegue fazer o Top Up.

tranquilo que você receber mãe né tudo certinho é o problema é que ele não tá recebendo a campanha pelo que a gente viu agora o problema é que quando ele entra num canal que não é o epic aí pode ser aí também não dá. A gente não desenvolveu uma experiência onde a gente identifica ele na esteira antiga e move para a nova

E é o que acontece, ele continua na esteira antiga, segue o fluxo normal, só que quando chega lá no final, na hora de gerar os contratos... Você não vai saber aquela bagunça de baixar o gravame, papapá. O bom, entre aspas, é que parceria não tem cartão, então não tem problema baixar o gravame.

Não é o ideal, mas ele vai ter o custo e tudo mais, não é a experiência que a gente quer. É, mas a boa forma ele pode ter, né? Se ele vier de onde a gente fala. A gente trabalha o esforço e me parece que é algo que faz sentido a gente não deixar essa bagunça gerar porque por mais que a gente coloque várias travas no começo, no meio...

É sempre um risco um LIDL acabar chegando ali no final E hoje é um trabalho operacional grande, quando a gente precisa corrigir esse caso Porque os contratos ficam desinculados e tudo mais, então... Vamos avaliar o esforço e aí depois a gente traz aqui né, pra tomar uma decisão se a gente vai seguir com isso ou não

Então, em resumo, o que a gente tá falando do Topap é que a gente tá com um problema na entrada do público, certo? Tem público que não recebe o Topap hoje. Tem isso da entrada, tem isso da entrada e tem da conversão também, dos que estão entrando eles não estão convertendo bem, então na escolha da oferta já ele não está evoluindo.

muito menos para pagos né então a gente tá tem essas duas frentes a frente da gente acho que são três frentes na verdade tem uma frente que é de corrigir que vem do app que tá desenvolvido tá pronto então deveria tá entrando e aí tem o problema na campanha tem a questão dos canais que a gente ainda não abriu então de deforme principalmente e b2b então a gente priorizar essa frente e tem a conversão que daí é pra todo mundo ali

é a conversão na esteira que tá com algum drop é não sei qual a etapa que é eu sei que é escolha da oferta mas para mim tem algum bug técnico ali que tá travando quando quando a gente olha a gravação de tela não aparece nada tá mas a gente vai focar o dia de hoje para investigar isso.

E aí o problema é que não dá para rolar o tata papi né sem a gente ter esses pontos corrigidos né

Então a mensagem aqui de top-up não é positiva, acho, não sei como é que está aqui o planejamento da BU que tinha uma questão de... Revisar o escopo do time ali, realocação, não sei como ficou esse ponto, não sei se a Paula tá aqui, então isso é... é importante a gente tá bem alinhado tá por enquanto precisamos do capacite de topar ainda é o que isso significa que em termos de migração

roadmap é que eu tava trazendo para vocês que a gente faria o roll out de top up na nova arquitetura agora né começo da semana que vem mas não vai acontecer Então os LEEDs vão continuar subindo na arquitetura atual. Então o capacete que está alocado hoje vai continuar sendo necessário.

até a gente conseguir migrar né mas e aí qual que é a nova previsão eu vou passar hoje no final do dia tá espero conseguir descobrir o que tá impactando a conversão se a gente descobri e aí começa a semana que vem a conversão tiver boa aí daria para a gente já pensar no rolagem de novo e acho que o tempo para ajuste acho que é a principal variável aqui que desdobra em todas as decisões da B.U. tá então a gente precisa dessa

dessa informação, porque a gente ontem mesmo estimou meta com base nessa premissa, a gente estimou capacity, Então, se mudou esse tempo, mudou para 15 dias mais, 20 dias mais, 30 dias mais, é isso que a gente precisa aqui para reprojetar. Tá bom, eu já passo para vocês.

É, e assim Tati, bastante foco né, sei que a gente já tá nisso aqui porque tudo que a gente impacta a originação tem que tomar bastante cuidado.

bom aí eu separei um use case para a gente passar acho que é mais um pedacinho que eu queria compartilhar com vocês né para é sinalizar que o agente já consegue editar a proposta ali no meio do fluxo, né? Então, mesmo que o cliente já tenha escolhido uma oferta, se ele chega numa etapa depois, ele fala, não, eu quero um outro valor, o agente já consegue contornar. Então, foi o caso...

dessa cliente, ela já tinha feito algumas etapas ali, já tinha escolhido uma oferta, tinha feito a biometria e aí depois ela pediu para revisar esse valor para ser um valor maior. Daiaia já recalculou ali para o novo valor que ela queria e seguiu com a nova proposta, tá? Não sei se vocês querem que eu abra a conversa aqui.

para a gente passar por ela.

Então, é isso. É a hora de encerrar.

Boa!

Então aqui a cliente falou meu crédito foi aprovado ela fala você já adiantou a escolha da proposta antes de seguir só preciso confirmar uma coisa seu carro ainda tem financiamento é isso mesmo? Eu quero pegar um crédito e eu quero dar meu carro de garantia Meu carro tá tudo quitado, ó Preciso de R\$ 20 mil E aí ele... Nem sei o que você mandou aqui, deixa eu ver Vamos ver

Ah, mandou já uma conta, não sei porque que mandou isso, mas tá bom. Seu carro quitado ajuda a seguir mais direto, aí ele fala as condições, pergunta qual que ele quer, 48 meses. E aí a cliente confirma essa proposta, aí ela segue ali para a biometria, manda o link né, a cliente faz biometria e fala o valor do carro é 35, pode aumentar o valor de crédito?

E aí ela fala que consegue aumentar. Deixa eu ver o que a cliente mandou de novo também. Ah, mandou que deu certo a biometria, né? Mandou o print. E aí ela já manda aqui de novo as propostas, a cliente pede em 60 vezes, confirma a biometria e pergunta

aqui você quer trocar para o valor maior ou quer seguir com que tinha escolhido e ela fala que era aumentar o valor precisa fazer nova é novamente aí ela falou que não precisa que tá tudo certo, fala a nova proposta, a cliente confirma, e aí ela fala que não precisa refazer a biometria.

vai precisar do patrimônio ela aí é todo o fluxo de ponta a ponta né então pede o valor do patrimônio

Aí já vai para a parte de PIX, faz a confirmação de PIX.

Já pede também detalhes da atividade, né, o que você faz. Ela passa aqui, trabalha por conta. Comecei a trabalhar agora, amor, não finalizei o documento porque comecei a trabalhar para finalizar essa foto do documento. Confirma o PIX aqui porque é o celular, essa aqui gosta de mandar print, esse no caso.

a descrição do POTS do documento, RG recebido, então já faz a parte de documentoscopia, em paralelo já está rodando o PIX, validando. E aí e fala que chegou um centavo

E aí esse daqui é não isento né então pede o comprovante de renda é

E aí aqui a mesma coisa ele também teve dificuldade aqui para com envio do do comprovante de renda né mas ele manda recebeu o brinde mais precisa do pdf então acho que isso é um problema geral que a gente vê de dificuldade de comprovação de renda é não conseguir abrir esse arquivo pode comprovar renda né daí fica aqui

amanhã eu mando. Aí aqui a assistente retoma né pedindo aqui.

Fica na conversa aqui até mandar o documento.

Ah, tá bom. Esse era um caso de maquininha, né? Então pediu para mandar aqui da maquininha. Que é a CNPJ, né?

A assistente da orientação aqui, né, vai em extratos, relatórios, falou que deixa quieto, vou ver com outra pessoa porque estava com a dificuldade, a assistente tenta manter aqui. E aí se preferir parar mesmo a respeito, ela continua tentando aqui, deixa eu ver o que tem mais...

e é daí a gente depois de alguma tentativa só ela vou desistir vou começar a trabalhar agora vou ter que sair e aí aqui a cliente desistiu mas daí depois ela volta em outra conversa pelo que eu me lembro deixa só comprimir Pode falar. Eu tinha uma dúvida, acho que o Felipe, talvez, ali, do comercial, assim, o pessoal, quando a gente atende, eles entendem o que é PDF, assim, tipo, é comum hoje pra...

para qualquer pessoa, porque no nosso meio aqui, eu sei que é mais claro, a gente sabe o arquivo JPG, porque a gente reforçou bastante a questão do PDF ali, por um momento aí ela parou de falar em PDF, porque ela estava falando do... do print mesmo, só que a pessoa mandou o JPG todas as vezes. Ela falou, ah, não consigo PDF, vou tentar PDF, mas... Não vai conseguir seguir enquanto o arquivo não for do tipo PDF, pelo que eu entendi.

e ela só vai aceitar se for no pdf é... ele falou assim ah pdf eu não consigo a pessoa mas é comum o pessoal entender que pdf é um arquivo e tal Sim, sim. Nem todos conseguem gerar, porque precisa entrar lá no sistema, gerar é um caminho diferente do que só tirar foto, mas em linhas gerais eu acredito que sim.

Dura.

Aí o próprio agente descartou, falou que o cliente desistiu Então esse cliente... até um bom ponto, né? Porque o quanto esse não deveria ter sido transbordado para o consultor

Acho que esse ponto a gente pode ver, Deque. Não sei se Deque tá aqui ainda, porque o cliente ele teve dificuldades ali em comprovar a renda e meio que ele desistiu por isso, né? e aí a IA descartou o cliente, então talvez isso aqui poderia ter derivado ali para o consultor.

Eu concordo que poderia ter sido transbordado o que a gente estava afim. Tem que dar uma olhada naqueles comprovantes também, pra ver se a AI não deixou de aceitar algo que seria aceito. É, ele não mostrou nada disso, mas... E tem que ver que o cliente falou que tinha começado a trabalhar, de repente esse cliente não tinha um comprovante, sabe, e aí ele tava tendo que dar um MIGAP, então, tipo, se ele não tinha comprovante, nenhum que a gente aceita...

Às vezes não ia conseguir seguir mesmo, né? É, a gente teria transbordado, ele teria só tomado tempo. Bom, vou te passar esse caso daí, acho que a gente pode bater ali pra ver se o comportamento foi ideal ou não. Mas pelo menos validou. alteração do valor da proposta nessa parte foi bem interessante é isso que eu queria trazer então a gente já consegue mexer no valor da proposta então mesmo se ele estava mais no comecinho é mas mesmo se o cliente tiver já lá no final

Ele já está apto para fazer isso.

Beleza, é isso pessoal, então eu mando no canal ali novidades sobre o Topak, tá, e aí a gente... É, e sobre a discussão inicial... A linha dos próximos passos. A gente precisa ver como melhorar isso. Enquanto estava rolando a reunião aqui, eu fui puxando os dados aqui.

E de fato estou vendo números bem diferentes aqui, mas não acho que o problema é sobre dados, é sobre conceito, acho que a gente precisa, acho que o ciclo analítico de produto não está funcionando legal assim, minha forma de ver. Acho que ter muita surpresa aqui nessa sexta-feira que é para ser um report é no mínimo estranho, né.

Na realidade esses números têm que ser acompanhados diariamente, por produto e analítica, enfim, por todos aqui que estão atuando, né, e aí parece que a gente não tá nem ainda alinhado no conceito. Eu fiz aqui as análises, eu estou chegando em número bem diferente, num público comparável aqui, pensando só nos diretos, donos, antes dessas migrações que a gente fez para incluir novos donos, novos perfis.

Eu estou chegando naquele número que a gente estava discutindo mais próximo na semana passada, 6,5 como target, 5,5 como real. Isso é o D mais 7, ou seja, tá já tirando efeito de safra para um público conhecido. Mas esse público conhecido é um público restrito ainda, 15, 16, 17% da nossa população total. Então, isso não significa que a gente pode...

expandir, nem se estivesse batendo, significa que para esse público especificamente a gente está batendo, mas para novos públicos que a gente está incluindo no universo ainda não. Então a gente tem que fazer essa análise por público. público que a gente começou a fazer puta direto os donos sem que esse a gente tá batendo não tá batendo provavelmente não é e aí depois a gente precisa o problema

desse nosso jeito de trabalhar, que a gente só consegue escalar quando a gente estiver batendo em todos que a gente se propõe a migrar. Então, às vezes a gente está batendo uma conversão de um público específico, mas no outro não, então isso não permite que a gente escale.

Esse é o problema, a gente não consegue, de fato, escalar por perfil, né? A gente realmente não consegue. Consegue, é porque assim, pra mim, como a gente tem a meta de migrar todo mundo no final do ano, eu não queria ter o esforço nisso, mas agora... Chegando na situação que a gente está, talvez vai valer a pena. Então, por exemplo, se em novembro eu falar, caramba, não chegamos na credit to end, mas para alguns perfis chegamos, aí eu acho que vale o desenvolvimento para a gente migrar.

só os perfis que estiverem performando bem. Eu acho que sim. É, só tem que pensar que a gente começa a lidar cada vez mais com dois sistemas, né Lucas? a metade vai ficar em uma metade no outro e pode gerar confusão mas só para levar mas eu não entendi como é que isso

conversa com a alternativa, tipo, não tem alternativa, a alternativa é lidar com dois sistemas sempre, o que eu estou dizendo é, vamos reduzir o sistema que já... foi batido assim que a gente pode, mas para isso a gente vai ter que migrar de qualquer jeito.

é isso tá bom mas aí assim espero ter essa resposta o quanto antes tá então semana que vem para a gente já tomar decisão vamos separar perfil não vamos como é que tá cada perfil então porque esperar esperar acho que o ponto é esperar até que a gente consiga

fazer para todos os públicos bater a conversão, eu acho que é um problema. Por que eu acho que isso é um problema? Porque isso está virando um potencial gargalo para outras coisas, por exemplo, a Maria. A Maria só atua na nova arquitetura. Enquanto ela não tiver share lá, ela não consegue pegar nenhum benefício do que a Maria tá fazendo. Então eu prefiro praquilo que a gente já é bom e já migra. Aí a Maria já consegue atuar pra um público que...

está rodando lá na nova arquitetura a gente a gente esperar 100% bater 100% dos públicos ou a gente vai tomar uma decisão que vai impactar originação a gente vai perder conversão porque a gente vai ficar no rush de querer fazer a migração para todo mundo mesmo não batendo conversão

Ou a gente vai demorar muito, tentando chegar no meio do caminho aqui.

E respondendo aqui só rapidinho que já estourou o tempo eu olho os números diariamente tá Lucas eu tenho um repórter aqui que o Ronaldo criou E aí agora ele tá batendo com os dados do Zé, tá? Então, o que que a gente pega aqui dessa semana, por exemplo, da semana do dia 26 ao

Não fechou, né? Mas quando a gente pega essa semana, a gente vê aqui o impacto na escolha da proposta, que estava na casa dos 30%, e aí aqui, pelo que a gente estava avaliando, era o Ique. Então, o cliente vendo ali o valor de quê, quebra a expectativa do valor que vai cair na conta dele, ele vai embora. É que não é esse número, Tati, é outro número, é o número versus um baseline, tem que saber o conceito do baseline. É esse o meu ponto, tá?

É isso que a gente precisa alinhar. Acho que aqui tá, Lucas, o ponto é a questão de como a gente tá acompanhando o EasyLine, eu acho que isso tá sendo uma discussão muito ampla que todo mundo tá tendo aqui, não só na sexta-feira, tá? Então, acho que a gente já tentou aqui, já teve várias tentativas de como acompanhar esse número. Ah, vai ser por perfil ouro, vai ser por perfil, vai ser por direto, top up. Eu acho que aqui a gente tem que bater um...

um jeito aqui de entender a melhor forma de baseline em si, tá? Mas aí eu acho que aqui seria por esses três perfis que a gente tá conversando. e aí tem isso claro ali pelo menos no primeiro quadrinho é mas assim só rapidinho curando fila eu tenho na cabeça o percentual da nova arquitetura então lá na arquitetura atual desculpa é 27% se não me engano Zé na corrida você estiver falando besteira

O nosso estava mais, estava 30, então eu tenho esses números aqui na cabeça para saber se tá bom ou se tá ruim.

E aí do mesmo perfil, né?

O Lucas, você comentou ali, por exemplo, da gente ter a mesma conversão em todos os perfis, mas a gente não pode compensar, por exemplo, a a baixa performance de um perfil com outro perfil performando, por exemplo, porque assim, pode ser desligado, ou seja, teoricamente eu não preciso estar performando igual todos os perfis, no final do dia eu preciso estar performando o completo, ou seja, qual que é a conversão final da B1, né?

Pode, pode. O problema é que a gente não tá nem batendo os mais básicos, entendeu? Isso. é mais fácil né do que tentar perseguir às vezes o perfil que é mais difícil né eu posso tentar perseguir né algum perfil que é mais fácil que a gente de a gente aumentar o exemplar, para compensar. Eu gosto dessa abordagem da gente tentar ver por perfil. A gente tinha até, na semana da Bantul Review, combinado da gente começar a trazer...

essa conversão aqui separada por perfil, porque o que a gente tá olhando é isso, é um mix, né? E os públicos, eles não convertem iguais e a nossa esteira, ela pode estar mais capacitada para uns do que para outros. Então a gente pode, eu gosto dessa, da gente tentar mudar um pouco aqui. A gente faz isso na Factory, né, vamos ver, vamos pensar como a gente faz isso na Factory de Seios, por exemplo. A gente foi lá, a gente começou a atacar um perfil específico, aí a gente conseguiu bater, a gente expandiu esse perfil específico.

aí a gente começou a tacar outro perfil, aí a gente conseguiu abater a conversão, a gente começou a expandir esse perfil específico. É exatamente como a gente faz, a gente vai dando capability, a partir do momento que a gente tem mais capability, a gente vai aumentando a conversão.

Mas acho que a gente pode continuar aqui assim, não está todo mundo atrasado aqui, mas precisamos avançar tanto no conceito do baseline que a gente falou quanto nessa decisão aqui se a gente investe ou não em quebrar. elegibilidade por perfil. Eu acho que eu sou a favor, mas sempre vale discutir. Eu sou a favor também. Eu acho que se a gente conseguir, a gente quebra por perfil. E aí, Tati, se vocês conseguirem, já manda pra gente pelo menos uma V1, alguma coisa assim, nos grupos, a SINC, e a gente pode puxar uma reunião semana que vem antes de sexta.

que a gente não precisa talvez esperar até sexta para poder olhar de novo os números. Acho que não com todo mundo aqui, mas pelo menos entre nós para a gente chegar num consenso. Hoje ao longo do dia eu vou focar nisso do Topap e também nessa quebra separada ali perfil a perfil junto com o Zé.

para já mandar para vocês no canal tá bom fechado valeu gente valeu galera bom dia

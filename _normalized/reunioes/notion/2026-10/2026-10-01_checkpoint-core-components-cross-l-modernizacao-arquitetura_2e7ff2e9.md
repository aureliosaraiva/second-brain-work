---
title: Checkpoint Core Components & Cross l Modernização Arquitetura
date: 2026-10-01
datetime_madrid: "2026-10-01 15:04"
datetime_brt: "2026-10-01 10:04"
source: notion-meeting-notes
notion_page_id: 3eced3be185b81ceb4a8c1162e7ff2e9
notion_url: "https://app.notion.com/p/3eced3be185b81ceb4a8c1162e7ff2e9"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2386
raw: _raw/reunioes/2026-10-01_checkpoint-core-components-cross-l-modernizacao-arquitetura/notion-2e7ff2e9.md
raw_id: reu-2026-10-01-checkpoint-core-components-cross-l-moder
---

# Checkpoint Core Components & Cross l Modernização Arquitetura

## Resumo

### Tarefas
- [ ] Fernando habilitar flag na APQ para casos sem CCB-Mãe
- [ ] Obter datas de entrega com Chimes (previsão: semana que vem ou próxima)
- [ ] Liberar acesso da planilha para Valéria para subir casos diretamente
- [ ] Fernando dar double check nas validações com LAP ID do loan anterior quando começarem a passar casos
- [ ] Equipe verificar como chega o output da política de isenção para saber se cliente é isento ou não
- [ ] Agendar reunião separada para discutir calculadora de simulação da mesa de crédito
- [ ] Testar se contrato será gerado automaticamente quando política retornar aprovado após alteração de proposta pelo comercial
### Progresso
**Top-up:**
- Ana priorizando política de isenção de renda para top-up
- Ajustes no fluxo de DUT em andamento para top-up (já funciona para first loan)
- Hoje subindo top-up para 1% dos casos sem CCB-Mãe com tratamento 100% manual
- Top-up com CCB-Mãe ligado para 100% dos casos (base ainda pequena)
- LAP ID do loan anterior disponibilizado pela equipe e pela TransUnion
- Todos os pontos focais (crédito, comercial, BSP, formalização) já têm acesso
- Política de isenção está pronta, apenas precisa ser consumida pela equipe
**Melhorias de experiência de "de quê":**
- Refinamento concluído com o time para melhorias na experiência
- Tarefa será direcionada para o comercial antes da assinatura do contrato (fluxo automático)
- Objetivo: evitar casos de valor diferente na conta ou IPVA superior ao simulado no pós-assinatura
- Comercial entrará em contato com cliente antes da assinatura para explicar valores e permitir edição
- IQ será o gatilho para identificar que está antes da assinatura e abrir tarefa no portal de operações
**Outras atualizações:**
- Mudança global no Segment ativada pelo time de data - não aceita mais dados mal formatados
- Possível impacto no Mixpanel com alguns eventos não entrando mais
- Problemas já resolvidos para One Application; times de Acquisition e Home foram acionados
### Bloqueios
**Escalabilidade de top-up:**
- Top-up não será escalado enquanto não houver entregas de validação de renda, tratamento de grey zone e tratamento de DUT
- Apenas após essas entregas o percentual de 1% (casos sem CCB-Mãe) será aumentado
**Calculadora da mesa de crédito:**
- Pricing não permite manipulação de limites - segue estritamente os limites definidos no motor
- Mesa de crédito precisa de calculadora para simulação com condições diferentes
- Sistema atual (esteira antiga) permite definir limites manualmente, mas nova arquitetura não permite porque a política é soberana
- Sem solução, casos continuarão derivando e mesa não conseguirá tratar
**Política de contrato de "de quê":**
- Dúvida sobre quando política será executada com nova etapa do comercial
- Se proposta for alterada após comercial, pode rodar análise de formalização novamente desnecessariamente
- Risco de casos que poderiam ser aprovados automaticamente caírem para análise manual
- Necessário testar para ajustar gatilho de emissão de contrato automático

## Transcrição

A Ana também está priorizando aqui, a gente rodar a política de isenção para a Topap também, isenção de renda. E aí, se ele não for isento, a gente vai, via autosserviço, pedir para o cliente comprovar essa renda. Acho que tem a questão da DUT também, para os casos que o cliente precisa atualizar, então a gente também está...
ajustando o fluxo para isso também acontecer para a top-up e hoje já acontece para a first loan. Enquanto esses ajustes estão em andamento, que daí eu ainda estou pegando as datas com o Chimes, espero que seja semana que vem, não mais tardar na próxima.
a gente está subindo hoje top-up quem não tiver CCB mãe para 1% dos casos porque a gente vai tratar 100% manual então todos os casos vão derivar para formalização e o... e vai orquestrar aqui com o time de crédito e comercial, né, para fazerem as análises. E com o CCB mãe a gente ligou para 100% porque a base é pequena ainda, então a gente já tinha deixado uma semana ligado e não veio nenhum cliente, na verdade.
Então, a gente está deixando ligado porque hoje se esse cliente quiser fazer um pop-up na arquitetura atual, ele não consegue. Então, a gente deixa ligado para 100% para viabilizar esse crédito para ele, tá? Fala, Fernando. Sobre os casos sem CCB-Mãe, eu precisaria habilitar a flag lá na APQ? Acho que sim.
E aí, eu tô pensando se eu colocaria um RDG ou vocês que filtrariam um RDG para esse público? Acho que é melhor eu colocar aqui, né? Não sei, porque a gente tem uma flag aqui para conseguir filtrar esse percentual, né? Especificamente do CCBM? CCBM, sim, sim. Dos dois.
Então se eu ligar aqui... Você tem uma flag aí também? Você tem que ligar para 100% porque daí é o filtro 1% aqui. É, eu teria uma pequena no caso. Bom, se a CB maior já tá ligada, não tem um tempo, aí tem as outras lá, os outros parâmetros que tem, um deles era o Iq e tudo mais.
É, o IK tá passando também, né? Tá, tinha uma dúvida. É... não é a flag do First Alone, né? Só pra garantir. Não. Tá bom. É de Topapa. Beleza. É uma exclusiva de Topapa. Então pode mexer, tá, Fê? Tá bom. E é isso. Eu e o Marcelo ia ligar agora. Ah, sobre o Topap de fato, Tati, eu não sei se ficou claro pra você ontem que eu mandei a Sing? Não. Mas...
Ah, tá bom, lembrei, porque se é funcional ou não, esse ponto é importante, porque daí assim, para a gente ter a aprovação automática de top-up, além dessa questão da validação da renda, tem outras validações que a Bruna já vem trazendo para a gente faz um tempo, né?
E aí a gente entendeu que para isso acontecer na política, em motor... a gente teria que disponibilizar o LAP ID do vídeo anterior. Aí disponibilizamos, TransUnion também disponibilizou, só que daí, Fernando, o que eu entendi com a Valéria, é que você não enxerga ainda nenhum caso, porque a gente está...
100% desligado, mas hoje você passaria a enxergar, aí cor esse ponto é importante. Então, passando um caso, Fernando, é legal a gente dar um toque no Fernando para ele dar uma olhada, se fez as validações ali com... com o Lídia anterior, porque se não tiver feito também vai ter que ser feito pelo time de formalização ali manualmente, mas é legal dar um double check, tá? Não sei se ficou claro, foi.
Ficou dúvida é documentos copia e mais algum documentos copia que é telefone e-mail e os dados de residência que é sete Molicar vai precisar? Não. Não? Tá bom. Beleza.
é assim que subir o primeiro caso a gente vai ver aqui fechado aí já tem todos os pontos focais acho que você me ajudou a puxar na cor e já tem crédito comercial bsp e formalização já tá todo mundo com acesso lá e assim. Eu só pedi para a Valéria para ver se dá para usar aquele modelinho da planilha que você criou porque ficou melhor que a nossa. É daí a gente vou ver se ela consegue subir os casos direto na sua planilha tá?
Talvez só precisa liberar acesso para ela tiver, se eu consigo aqui.
Acho que eu consigo.
E aí assim a gente não vai escalar top-up enquanto não tiver essas entregas ali de validação da renda, tratamento de grey zone. e o tratamento de DUT, tá? Então, tendo isso, aí sim a gente começa a aumentar esse 1% do 100 CCB-Mãe, beleza? Tati, eu tenho só mais um ponto.
Eu não sei se é mais aqui para falar ou se é em outra agenda, mas ontem rolou uma reunião referente a casos de simulação da mesa de crédito, só queria saber se... tem uma segunda data. Não sei do que é, se você puder trazer o contexto, só deixa eu já rapidinho do topato, Fê, queria te perguntar sobre a política de isenção, você já tá trabalhando nisso, tem previsão ou não?
Ela é a mesma coisa da política de contrato, ela tá pronta, é só vocês executarem ela passando o caso de topap por lá. Ah tá, então tá só do nosso lado então, pra consumir ela. Tá bom, aí acho que o pessoal só precisava saber lá como que chega o output disso pra saber se é isento ou não.
é basicamente a resposta da política tá bom tá bom beleza eu peço para eles olharem lá então e aí qualquer coisa eu te chamo Aí pode puxar essa próxima pauta então. Acho que esse ponto que o Fernando trouxe, Tati, acho que é o back-office para a mesa de crédito. Isso, mas a gente quer ir para casa de trabalho também. Eu acho que a gente...
Mas aí o que que é a parte de simulação? Você queria saber quando que entraria no ar isso? Não, não. Ontem teve mais um brainstorm para entender a melhor solução. Eu, o Renan, o Marcelo, a de pricing. Só que eu acho que ainda estava um fórum muito pequeno para, de fato, tomar uma decisão. São aqueles casos que o Renan trouxe, ou Tati, daquela reunião que ele mostrou a opção A, a opção B.
E aí a gente ficou de falar novamente porque ainda tinha alguns pontos a se... É, acho que o Renan até falou pra mim aqui que o pricing não permite... é e não vai permitir a simulação né isso e viabiliza análise manual de crédito é mas acho que não tem as pessoas aqui né acho que a gente teria que falar com a mídia com pega né isso mesmo
acho que vou ter que puxar uma separada tá bom mas só para entender melhor é a gente para o time de crédito a gente precisa dessa calculadora e aí por aí se não tem ela hoje disponível é isso E a calculadora não permite manipulação de limites. A calculadora segue estritamente os limites que estão definidos no motor lá. Tá bom.
Eu vou puxar uma separada então com o pessoal, porque senão a gente não consegue, senão vai ficar tudo derivando, quer dizer, a mesa nem vai conseguir tratar, né? Não consegue, porque ela não consegue simular coisa diferente, né? Não consegue... Essa mensagem não usa... não usa pricing pra tudo? Deveria, né? Desculpa, Ronaldo, com o privilégio. A Bell não usa pricing pra tudo?
ou não tá pegando os limites da política? É que pricing pega exclusivamente o limite da política. Então, se a política colocar um output com limite, aí ele só vai seguir aquele limite que tá lá. Por que que funciona hoje na esteira antiga? Porque não é colocado como output da política. O sistema vai lá e define os limites na mão, enviando para o endpoint de price. Aí ele aceita, porque aí ele não tem lá. Se eu tiver lá, ele faz uma sobrescrita.
a política é soberana. A política prioriza nesse caso. Vou ver se eu já consigo puxar para hoje. A ideia é difícil, né? A agenda do povo. Mas eu vou tentar caçar aqui, tá bom? Se não eu abro uma thread ali primeiro e a gente tenta alinhar. Mas isso é importante também. Obrigada, Fê.
é e para mim era isso tá acho que era legal trazer esse de topar acho que vale trazer de que né então de que a gente bateu um papo até com time comercial aqui para fazer algumas melhorias na experiência, a gente já refinou ontem com o time, então a gente vai priorizar, tá? E aí basicamente a gente vai fazer aquele movimento, Ana e Wallace, de trazer a tarefa para o comercial antes da assinatura.
Bom, não sei se com o ouro tá a par também, é legal citar a par disso, acho que eu falei com você, né, da experiência de quê, de que tá acontecendo os casos do cliente, de quando chega ali na parte já pós-assinatura. ou ele querer um valor, né, diferente na conta do que ele tinha simulado ou o valor do IQC superior do que ele pediu, né. Então a gente vai antecipar essa tarefa pro time comercial entrar em contato com o cliente pra já explicar isso antes dele assinar o contrato, que daí ele poderia...
e editar o valor da proposta só tava para decidir se seria fluxo automático ou manual tá que vai conseguir ser automático Vai, vai ser automático assim, no sentido que você disse que vai subir a tarefa para o comercial ou não? É, porque por exemplo, hoje a gente tinha um ganho porque caiu no comercial antes deles fecharem pasta.
aí agora tava caindo direto aqui por isso que tava dando esse problema aí vai ser direcionado comercial e quando eles concluírem uma tarefa e vim pra cá a gente vai me ajudar aqui tá mas o Marcelinho tá aqui também não é conseguir me ajudar o Renato que ele tá aqui também
mas a gente vai identificar que ele tem o IQ e aí esse é o gatilho para entender que ele está antes da assinatura e aí esse é o gatilho para a gente abrir uma tarefa para crédito lá no portal de operações para... já lá na aba de IKEA poder preencher os dados, pôr o boleto, mas antes disso ele falar com o cliente ali sobre o valor e orientar ele a editar no site.
crédito ou não comercial. Eu falei crédito desculpa comercial. Aí uma dúvida eu não sei se vocês se alinharam com o Fernando por exemplo a gente tem a política de contrata agora de que né E é uma política que a gente tinha mapeado para emitir pelo menos o contrato de forma automática e depois seguir para trâmite comercial e liberação.
Qual vai ser o gatilho para rodar a política ou ela já vai ter rodado? Que, por exemplo, passou, caiu no comercial. a política teoricamente iria rodar, iria emitir o contrato com as condições que estão lá no no back office. Se emitiu o contrato, mesmo que o comercial fale com o cliente, vai ter que cancelar o contrato e às vezes o cliente pode assinar.
Aí era mais pra entender se a gente alinhou em que momento vai ser executado a política, já que a gente tá colocando mais uma etapa. Acho que não muda, né, Rô? Não, roda antes também, nesse caso. E a ideia é tentar antecipar esse débito e mudanças de proposta antes da gente gerar contrato.
Eventualmente pode acontecer, mas no geral a ideia é que a gente siga já com a condição que o cliente quer, cobrindo os débitos. Aí beleza, o comercial atuou, vamos supor que alterou as condições. Quando chegar na nossa etapa, vamos supor que a política está 100% verde ali, apta para aprovar de forma automática. O contrato vai gerar ou ele vai cair para a mesa por causa dessa trava?
Eu acho que a gente teria que testar só para ver, porque emitir o contrato de forma automática gera ganho tanto em experiência para o cliente, mas tanto também em volume de headcount e análise da mesa. É um bom ponto, a gente precisa dar um check nesse caso, porque se alterar a proposta vai rodar análise de formalização de novo, pode ser automática, em alguns casos, decidir automático.
Mas tem casos que tem o risco de cair pra vocês de novo Até pela questão do valor, né? Se o valor passado rende automático, vai cair Mas tem o risco de vocês já terem analisado a gente resolver o aspecto do Ikeikai de novo, talvez sem necessidade.
e eu acho que vai acabar caindo realmente a necessidade ela é e aí pode ser um caso que poderia ser aprovado automático que vai lidar com no caiu a gente testa Com a coisa a gente aciona o Fê pra ver como que a gente muda isso e pega o gatilho de emitir o contrato automático Por mais que vá passar em liberação, pelo menos a gente consegue pular a etapa de emitir o Fê
Se a política retornar a provede na segunda, vai automático, né? Beleza.
Eu tenho só um aviso rápido pessoal, hoje teve uma mudança global aí no segment que o time de data ativou, tá? Aí a ideia é que ele não aceita mais dados mal formatados no segment Aí o que pode causar? Lá no Mixpanel pode ser que alguns eventos não entrem mais
Então, tem que ficar de olho só nisso daí, se tiver algum problema, acionar os times. Eu vi que não tem tantos, tá? A gente já resolveu pra... Pelo menos aqui de One Application, tal, esses a gente já resolveu. Mas eu já acionei o time lá de Acquisition, que nessa análise aqui também vi que tava Acquisition, e um de Home também que tava com...
Alina Listo.
Mas é isso. Beleza. Só para um detalhe, esse impacto é só autoact, tá? É aqui, é empresa interna. Isso tudo.
Se ninguém tiver mais nenhuma pauta pra mim, é isso hoje, acho que não tem mais nada.
Fechamos então pessoal. Obrigada. Tchau tchau. Valeu pessoal. Valeu.

---
title: "Alinhamentos WebPeak: Carteirização Decisões Assistidas"
date: 2026-07-10
datetime_madrid: "2026-07-10 15:02"
datetime_brt: "2026-07-10 10:02"
source: notion-meeting-notes
notion_page_id: 399ed3be185b818f92aaf0890cd96940
notion_url: "https://app.notion.com/p/399ed3be185b818f92aaf0890cd96940"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4102
raw: _raw/reunioes/2026-07-10_alinhamentos-webpeak-carteirizacao-decisoes-assistidas/notion-0cd96940.md
raw_id: reu-2026-07-10-alinhamentos-webpeak-carteirizacao-decis
---

# Alinhamentos WebPeak: Carteirização Decisões Assistidas

## Resumo

### Tarefas
- [ ] Definir e documentar os tipos específicos de top-up (aditivo, refinanciamento, com/sem desembolso) como strings
- [ ] Tratar dados de top-up e refluxo no CRM Bridge antes de enviar para Zoho (enviar como strings categorizadas, não como objetos brutos ou booleanos)
- [ ] Criar módulos customizados no Zoho: um módulo de filas (P0, P1, P2, P6) e um módulo de oportunidades/tarefas
- [ ] Definir campos finais para o módulo de tarefas: ID do Step, ID do Lead (Loan Application), tipo de top-up, categoria de refluxo, data de criação, e SLA
- [ ] Configurar SLA para cada fila no Zoho conforme documento de Dalton
- [ ] Implementar lógica de categorização no CRM Bridge usando eventos de Steps (não análises)
### Progresso
- **Simplificação de prioridades**: Redução de 7 prioridades originais para 4 prioridades finais (P1 manual, P2 top-up, P3 refluxo, P6 resto)
- **Definição de refluxo**: Refluxo será identificado quando houver duas ou mais análises de formalização no histórico de Steps do mesmo lead
- **Decisão sobre formato de dados**: Decidido enviar dados tratados (strings categorizadas) em vez de objetos brutos ou booleanos, permitindo análise combinatória e maior flexibilidade na distribuição
- **Modelo de filas**: Cada Step gera uma nova tarefa/deal no Zoho; tarefas não trocam de fila após criação - "nasce e morre" na mesma fila
- **Eventos a escutar**: Confirmado que devem escutar eventos de Steps, não de análises, por questões de confidencialidade
- **Arquitetura Zoho**: Caso será mais simples que Autofim - não necessita módulo de contatos ou garantias, apenas deal/tarefa vinculado a fila
### Bloqueios
- **Tipos de top-up não documentados**: Ainda não há lista completa dos tipos específicos de top-up que precisam ser mapeados
- **Nomenclatura do módulo**: Pendente definição se chamarão de "oportunidade", "tarefa" ou outro nome
- **Campo de categoria vs campos específicos**: Discussão sobre usar um único campo "categoria" ou campos separados para top-up e refluxo - tendência é usar campo de categoria único
- **Endpoint de criação**: Precisa decidir se usarão API nativa do Zoho ou endpoint customizado como feito para Autofim (payload único que cria múltiplos registros)

## Transcrição

para vocês, para definir as prioridades. Então, bom dia. Bom dia.
É aqui.
e no final acabaram a gente acabou simplificando bastante tá o número de prioridades antes tinham sete se eu não me engano agora estamos com um Quarto fato.
Então, descompartilha.
Deixa eu achar algumas coisas que estou gravando.
Eu não posso fechar essa parte.
Beleza. A gente ficou com quatro prioridades, tá? Se a gente for ver as prioridades originais, acho que são...
É o documento que eu tenho que vai até P6, tá? Ah, tá. Sim, então a gente foi cortando. Mas porque não fazia sentido para a nova esteira que a gente está desenvolvendo aqui. Então, o que ficou foi essa P1. aqui, que a gente não vai ter nenhuma informação enviando para vocês, porque ela é aquela priorização manual, tá?
clicar ali na Zorro e falar, ah, esse lead precisa ser priorizado, precisa subir como prioridade. Então é esse o caso. os outros casos que ficaram. Esse refluxo aqui, aqui a gente vai ter informações que a gente vai enviar para a Azul para vocês conseguirem definir o que é um refluxo.
para colocar aqui nessa prioridade, o outro é top-up, a gente vai informar para vocês também, vai passar dados. A parceria caiu, tá? Então solta o papi. Esse aqui também caiu.
É, esse aqui é o que virou P1, né, e subiu, e esse caiu, tá, eu esqueci de falar, e P6 que é o resto. Bom, ficou, né? Tem que ter esse aqui pra cair, todos os outros que não foram categorizados, todos os livros que não categorizarem, vai cair nesse último, a sigla aqui.
Beleza. Então, o que a gente tem que discutir hoje seria os dados que a gente vai enviar aqui e os dados que a gente vai enviar aqui em TorPaps, tá?
Beleza, beleza. Deixa eu ver onde eu mostro isso. Acho que eu vou escrever aqui e depois eu organizo.
E meu Firefox travou. Espera. Mas... É... Ficou. Não, mas eu vou ter que mostrar de qualquer forma. Fica mais fácil, só eu falando vai ficar meio complicado de entender.
Para essa E2 aqui, que é o topático, tá? Nós temos uns campos que vêm no nosso objeto, que a gente chama de Loan Application. Um dos campos é esse Operation, e ele tem outro objeto, que é dessa forma aqui, esse formatinho. mas enfim, type, ele tem o tipo de, se for reestruturação, vai ter tipo de reestruturação
E se for aditivo, tem esse RaspaceAdjustment, isso aqui significa que ele é um top-up. Então, a gente estava pensando em enviar assim, já nesse formato que a gente tem do nosso objeto. e vocês vão precisar fazer essa verificação, né, se o tipo é reestruturação, e se for reestruturação daí tem que ver se o tipo é aditivo ou refinance.
se for aditivo tem que... todos vão ser top-up, se for refinement ele vai ter mais uma propriedade aqui, que se for true é top-up, então são dois casos, né? esse caso, mais de um caso né, porque pode ser qualquer coisa, mas se for aditivo é todos né, são topap, e se for refinance com resupcel true, também é topap.
É, aqui a gente precisava definir se a gente envia dessa forma, assim um objeto dessa forma ou se a gente já envia ele tratado. Aqui eu escolhi um pouco a Nai, pode ajudar a gente, a opinião dela ali.
É, se a gente envia dessa forma ou se a gente envia um Topap True, por exemplo? Eu vou, eu como quem vai receber, vou te dar uma opinião aí que se vier tratado é melhor, tá? Se vier com Topap True ali é melhor.
Porque não seria bom a gente ir tratar a topácula.
Porque eu acho que a gente tem vários tipos de topap, sabe?
Topap com aditivo, topap com reemplaçamento, topap sem dinheiro desembolsado, topap com dinheiro desembolsado, tem várias estruturas. E aí, se a gente coloca como troll, eu entendo que a gente começa a gerar um gargalo de limitação de distribuição de filmes.
Ok, porque eu posso precisar, eu posso querer um público específico do COPAP para um atendimento específico de pessoas, sabe? Então, seria melhor que a gente... fizesse uma tipo uma string mesmo sabe como se fosse num e assim a gente pode fazer uma análise combinatória assim tipo top-up coadjuntivo, top-up feminicidamente, sabe?
Mas como Spring, que é melhor do que só um boolean, né? Certo, entendi. Mas isso assim, tratado do nosso lado, né? No CRM Bridge. Isso, tratado do nosso lado, isso. Tá. Ok. Boa. Tá. No. Serene Bridge.
Que tal?
Tipo do top-up. Aqui a gente vai atrás então dos tipos de top-up, que eu não tenho, não sei exatamente quais são, mas a gente define um número. A string. Beleza. Então, outro caso é... parecido. aqui, mas aqui a gente vai definir refluxos, refluxos seriam leads que chegam aqui em formalização, em formalização verifica que não tem dado suficiente para...
fazer essa análise e enviam o lead para trás, para eles preencherem, coletarem os dados que faltam e vai chegar novamente aqui. a informalização é para eles analisarem então essa segunda vez que chega a formalização é o refluxo é aqui a gente pensou em pegar
do histórico, de análises. Então, bom, seguindo como a gente colocou aqui em Topap, que faz o tratamento no CRM Bridge. Provavelmente a gente vai seguir essa mesma decisão, para centralizar as decisões, né, no Same-Hame Bridge. Então, Índio Histórico de Análises.
Aqui a gente pensou em pegar, se tiver duas análises de formalização.
significa que há um refluxo.
E como enviar para o...
A gente pensou um refluxo truvo, alguma coisa assim, mas não sei se é o melhor agora, pensando, né? Fica bem limitado.
se alguém tiver alguma ideia algum mais algum contexto a mais também é você vai querer tipar todo envio de você porque se não podia ter algum campo por exemplo categoria né e aí você especifica ali Porque daí se for tipo reflow true, top up true e qualquer outro true, tu vai ter vários campos pra especificar, né? Se tiver tipo uma categoria, tu já bota ali, eu vou ler de cara qual que é a categoria.
Bom, a gente tem então mais uma opção, né?
categoria você disse, por exemplo, eu já manda que é um P0, o nome do que a gente... Aí, cara, eu acho que talvez eu mostrar na tela aqui no CRM... pode ser produtivo para a gente pensar nessa construção, tá? Não sei se vocês aceitariam eu botar aqui na tela já o caso de uso que a gente tem no autofim lá, eu acho que daria para a gente... até fazer uma relação que a gente vai fazer agora com vocês aí também.
E aqui eu. Beleza sim mas talvez é todo mundo antes disso né. Todo mundo tá de acordo com isso aqui, se tiver duas análises, esse tipo de... A gente categorizar que isso aqui significa um refluxo, se tiver duas análises de formalização... No mesmo, no mesmo lead, no caso, no histórico, significa que é refluxo. Certo? Tranquilo? Tudo bem? Acho que é mais pra Nai, que tava vendo comigo, ou...
Ou a Aurélia também, se chegar a algum contexto diferente. Isso aqui foi o que a gente foi atrás e conseguiu ir pescando das conversas, tá?
mas aí seria a partir da segunda né a partir da segunda análise de formalização já vai para o já considera refluxo isso É, duas análises mais, né?
Existe marcação, tá gente?
Toda estepe, quando ocorre um refluxo, ela vai levar uma marcação de refloto.
A gente tava vendo isso mesmo, mas aí, aqui tem essa, a gente tem essa dúvida, porque a gente tá vendo análises, né? Hoje toda step acaba gerando uma análise, né? Tudo bem daí por step em vez de análise?
É... o ideal é você escutar só o step, né? A análise é...
A análise é só o resultado da análise, o que que a pessoa tomou como decisão, né?
Tá, então aqui os eventos que a gente escuta são eventos de Steps. Isso, só os eventos de Steps seria o suficiente, né? Até porque as informações de análise, elas são restritas, por exemplo, elas não vão para o CRM, por quê? Porque eu posso ficar falando ali, a pessoa...
A pessoa foi rejeitada porque ela estava com dívida no passeio. E isso a gente não pode... Isso é uma informação confidencial, né? Tá. Tem download aqui, histórico de Steppe e já existe...
Eu não aguardei nada, né? Eu não aguardei nada.
Daí daí a gente manda ele pra frente.
Beleza, acho que aqui a gente definiu os dois, mas se quiser mostrar pra gente como que é feito nas roupas Beleza, beleza A gente manda já categorizado os... categoria na P0, P1, ou a gente manda... Tá, eu vou botar a tela aqui, beleza? Beleza. Se tiverem vendo aí, me avisa, tá?
tá aparecendo tá beleza é eu vou mostrar um pouco da estrutura que teve no pessoal de alto fim ali o morcelinho tudo mais tá é basicamente tem um módulo chamado de filas tá onde no caso deles ali tem quatro filas com seus nomes aqui é prioridade e o SLA de cada fila né aí se você
se for ver aqui ó, deus na fila né, ele já relacionou um dio com essa fila aqui, então gerou relacionamento, se eu vier aqui no dio, deixa eu ver aqui ó... Se eu vier aqui no DIO, eu vou ter algumas informações, por exemplo, no caso deles, eles usam uma garantia lá, que vincula, e também a fila, né? Então tá vinculada a garantia, a fila...
E aqui alguns status decidiu, por exemplo, tem o STEP, tem o STATUS e o STAGE, né? Aí eu não sei, eu acho que o STAGE aqui é nativo das outras. Eles usaram para montar o pipeline visual, então vocês virem aqui ó, vocês podem ver que tem um pipeline visual aqui com os cards, né?
E aí o step status ele usa lá no sistema, então status pendente, underwrite, ele que escreve aqui, tá? Não é picklist nem nada, ele que escreve aqui. E aí aqui alguns dados relevantes com o negócio, né? Pre-digite, pre-digite, o lá-pedi, o horário que foi enfileirado e o STLA aqui também.
para salvar no dia. Aí se vocês forem ver no mata e milagre de um dia por exemplo aqui. Cara vocês vão ver que vai muito além do que a inserção. e consumo né por exemplo aqui e aqui foram criadas também regras de fluxo de trabalho né o workflow né para que em determinado step faça tal ação né então ó
ele atualiza de valor em branco para a formalização, o update, aí aqui tem alguns outros workflows aqui que ele vai engatilhando. Autofill, ele limpa a fila e move a etapa, então ele zera o campo de fila. e troca a etapa ali no estágio né então acontece algumas coisas aqui também tá é e daí seria basicamente estão a gente teria um módulo de oportunidade hoje eles já estão usando o dia os nativo né até outras equipes aqui estão usando um custom módulo aqui para
oportunidade com parceria benefício. Imagino que a gente vai criar um para vocês também de oportunidade customizada e uma fila. Então hoje é basicamente estão. O que a gente precisaria pensar aqui, inicialmente e agora? As informações que tem que ter no registro do DIU e como a gente vai montar a fila. Eu imagino que a fila vai ser algo parecido com isso aqui.
Então, ter o P0, P1, P2 seria de unidade, e aí cada filho ali com o seu SLA respectivo, né? Quatro horas, oito horas ali e tudo mais. E para definir essas filas, o pessoal que foi definido com o Rosseline, Rosseline? Ele envia já qual fila vocês tem que colocar, por exemplo, a fila formalização Ou ele envia propriedades que tem alguma regrinha aí na Zoho
Você começa a classificar eu não lembro de cabeça eu acho que ele manda regras que categoriza. Eu não lembro se está em os steppes e tem algumas. algumas propriedades que são específicas. Então, por exemplo, para mandar para fila de operação, a gente tem uma flag ali, isOperationFalse, então é com essa que a gente, que a Azurro reconhece que tem que mandar para a operação.
Quando é para formalização aí é com base nos steps que a gente manda e nos workflows que tem aí na Azul. A gente não manda daqui a fila que tem que ir. É, aí eu não sei qual que é o grau de complexidade para o caso de vocês, né? se faz mais sentido mandar a fila já, ou se faz mais sentido a gente avaliar o critério por aqui, mas entendo que os dois meios são possíveis, tá? Aí tem que entender o que fica melhor por causa de vocês agora.
Certo, tá. Então, se for fazer uma equivalência para o nosso, seria mandar o enum de top-up e se há um refluxo ou não. para fazer se fosse equivalente ao autofim, mas para o nosso caso aqui...
É, tem que pensar. É, você pode mandar vários parâmetros ali, que vai haver uma lógica ali no deluge do código da Azorro, né? A gente faz uma lógica ali. e categorizar, se for isso, isso e mais isso, é tal fila, se for isso, isso e outra fila. E aí, uma pergunta que fica aqui também é o seguinte, baseado em updates...
no registro, vocês vão querer trocar de fila? Então, acho que a Nayanara vai poder falar melhor, mas, por exemplo, se ele troca de um estágio, vai pra uma fila, se ele troca de outro estágio, vai pra outra fila, né? Ou se ele vai entrar na fila que ele nasceu, ele vai morrer. Os critérios ali, né, Tank? Aham. É, se liga.
Eu acho que vai ter menos trocas de filas que autofim, provavelmente... Não, eu acredito que a mesma análise não vai ter trocas de fila. Quando chegar uma nova, por exemplo, um refluxo, né, que ele entra na fila de novo, vai ser uma outra análise, um outro deal.
Ele vai chegar como se fosse um outro dia. Pronto. Sim, ele vai chegar como se fosse um outro dia, tá? Ah, entendi. Então, quando você mandar um registro... A fila que ele nascer, ele vai ser tratado e vai ser encerrado ali.
é isso que a gente não vai mandar está fica lá se a estética não vai ser mais a análise não mas a estética se cria de novo igual análise pelo que eu entendi tipo é uma outra é o mesmo step né de nome mas em ID eu acho que é um outro outro ID
um pouco mais de diferente tá então a cada ano a cada step vai gerar uma uma nova tarefa né entendi beleza tá então eu entendo que na fila que ele nasce ele morre né Tipo assim, eu tenho o mesmo caso lá, o caso ABC, vou dar um exemplo aqui. Vocês mandou ele iniciado, aí o operador foi lá, puxou aquilo e resolveu.
Agora ele vai para a próxima fase, aí vocês vão criar um novo registro em próxima fase. Então, tipo, o mesmo caso pode ter, tipo, cinco registros aqui dentro. Isso, entendi, o mesmo cliente pode ter 5 registros, pode ter 5... análise desses barris TEPs diferentes, e daí a única coisa que vai mudar dele é provavelmente alguma coisa que fosse status, iniciado, daí aprovado, reprovado, pendente, que vai ser o status
vai já final, depois disso concluiu ele ali na própria fila.
beleza como ficar melhor aí no nosso caso aqui esse caso tá servindo de exemplo aqui quando ele vai é que existe alguns meios de criar registro aqui tá Quando a gente fala de API, vocês podem fazer isso via API nativa, ou esse caso igual a gente tem na tela. Nesse caso que a gente tem na tela, a gente fez um endpoint customizado para o Monster Lean.
onde ele manda um payload único, a gente quebra isso aqui em diversas fatias e cria o registro que precisa. Então, vem um payload gigante lá, a gente pega os valores e faz um contato. Pega os valores e faz uma garantia, e pega os valores e faz um deal. Então, em uma única chamada, ele já faz três inserts, digamos, né? Aí, precisa ver se, para o caso de vocês, precisa de algo nesse sentido.
Ou se vocês chamam ali o endpoint de criação de Deal e já cria, né?
Opa, falhou o áudio, tá? Opa, o Gil é o que entra na fila, certo? É, o Gil entende que a oportunidade, a tarefa que vocês estão chamando, né? O que seria o contrato e a garantia que também cria? A garantia... Cara, a garantia é um outro registro que cria junto. E aí tem um módulo de garantia. Você vê aqui em garantia?
Vai ter algumas informações da garantia, aí dentro dos creditos eu não sei o que em si é a garantia, mas tipo o veículo, que eu entendo que é o veículo, tá? Ele é linkado a um deal. É, ele tá linkado ao deal. E aí, no deal, tem o contato e a garantia e a fila, né? Tá.
Tá bom, entendi. É como se fosse uma propriedade aí da deal, que é um objeto. É, tipo tabela de banco, por exemplo, aqui em deal, aí o que tá azul aqui são outras tabelas, né? Tabela de contato, tabela de garantia, tabela de fila, né? Então, eu entendi. Acho que no nosso caso não vai precisar criar... Vai ser praticamente só a DIO ali, a gente vai estar mais simplificado. E não vai criar contato, por exemplo?
Eu não vejo que é necessário, também não sei se o pessoal quer... Não é necessário por causa que ninguém vai...
a plataforma para pegar a informação do estatal do nosso sistema. Entendi. Basicamente, no caso de vocês ali, o que vai acessar a plataforma é o gestor lá e falar eu quero a prioridade aqui, pum. Aí ele vai botar a prioridade e quando você for lhe puxar, tá priorizado, né? Isso. Aham. Ah, não. Então tá... Eu entendo que o caso de vocês tá mais simples, tá?
É basicamente um módulo de... aí, nomenclatura, vocês podem mandar sugestão aí, tá? Mas eu entendo que, tipo, oportunidade, não sei se vocês querem botar tarefa... oportunidade do setor de vocês tá mas aí tem um módulo de para vocês específicos aí eu acho que a gente criaria um módulo de fila também assim falando de que é bom ou não
O bom era ficar tudo num único modo, mas eu tenho receio de que mexer nesse modo de fila possa impactar nesse sistema atual que eles estão trabalhando. Então, eu recomendaria a gente criar um novo módulo de fila, customizado, né, pra você e um módulo pra essas tarefas aí que vocês querem inserir e consumir, tá?
É, ele é completamente diferente do que já existe, tá? Ele fica lá fora, inclusive, do alto fim. Que é o que você tá mostrando. Sim, então a gente faz um novo módulo de filas aqui, um novo módulo ali de oportunidade, tarefa, enfim né, e aí vai vincular, vincular...
a tarefa na fila e aí para atribuir a fila a gente tem que decidir os critérios, igual os quadros, é top up, é reflow, ou se você já quer mandar a prioridade a gente categoriza aqui Cara, daí é a gosto de vocês, é que funciona melhor.
Tá, agora a gente precisa definir se a gente vai mandar direto... Isso, aí... Aí o que que eu precisaria pra gente poder avançar nos próximos dias e semanas aí no projeto? é saber quais campos eu vou criar para o módulo, por exemplo, se eu vier aqui ó, se der uma oportunidade, tem uns campinhos aqui, tem algumas categorias, esses pretos aqui são sessões, né?
A gente podia ter uma sessão de top-up, uma sessão de flow, fica os campos específicos de cada categoria e informações gerais fica o que é comum para todos os casos de vocês. E aí, construí esse layout aqui, entendeu?
Quando você diz todos os casos, seria incluindo o que já existe, autofim? Não, pensa que a gente vai criar do zero, tá? Essa tela de cadastro aqui é uma tela nova pra vocês. Eu só estou mostrando aqui para poder visualizar como que ficaria. Aí pensa que tem que ter os campos aqui. A gente pode ter as informações gerais que é comum de todos os casos. Aí vem uma nova questão e bota o topap e bota os campos que existiriam em topap.
É, e bota reflow, bota os campinhos que existiriam só no caso de reflow E conforme as carteiras dizem Na verdade, assim, da minha visão, pelo que eu tô entendendo e vai ser muito muito muito mais simplificado sabe vai ser um campo é sei lá o ai de um Talvez dois IDs a gente vai ter, um de Step e outro vai ser um ID do Lead mesmo, que seria a nossa Lua Application.
Vai ter um campo para o tipo de top-up e um campo para falácia reflow, se a gente definir que a gente vai enviar dessa forma, ou resumir os dois campos em um campo só que vai ser a fila. Então, por enquanto né, de 3 a 4 campos aí, um provavelmente vai ser o Braided Yeti
E um que vocês talvez calculem para a organização interna de vocês, o SLA. Isso, vai ter o QMediate, né, que a gente fez ali. Então. Ao meu ver aí está com um monte de campo várias sessões que você chamou provavelmente vão ser cinco campos agora como vai ser definido entre as sessões.
internamente nem precisa, sabe, porque é bem simplificado. Isso é só visual, tá? Eu só dei um exemplo de visualmente para o operador, mas ele pode ficar um embaixo do outro. Mas vai ser bem, bem menos campos, sabe? Não vai ter nem essas categorias de campos e tal, ao meu ver, vai ser um campo só.
Tipo do top-up, no campo só refluxo, é, dois IDs e um created yet ali.
Aí cara, isso aqui foi mais pra mostrar como é que a gente pode construir, aí eu vou te passar a bola aí se tu quiser mostrar as demais regras ali, a gente pode... Pode debater, hein?
Para mim o que a gente precisaria sair aqui é como que a gente vai mandar, se a gente define que a gente vai mandar dessa forma aqui, qual a prioridade já? Qual é a prioridade, qual é a fila que vai cair, ou se a gente manda...
em dois campos diferentes, um falando sobre o reflow e outro falando sobre o top up. A vantagem de a gente já mandar dessa forma das filas, é que tudo fica centralizado dentro do CRM Bridge. É isso aí. Obrigado.
Ficar todos centralizados se a gente perder, tanto esse mapeamento quanto a decisão da fila. Mas eu não sei se isso é algo que a gente... Quer pro CRM Bridge, desse tipo de...
de decisão de negócio, né, porque aqui vai ser uma decisão de negócio dentro do CRM-Bridge. Você tem mais contexto, Nays, se a gente... tudo bem ter essa decisão aqui eu acho que quando o tédio que falou de categorias pode dizer se a categoria era topápia ou reflou para não precisar mandar um campo específico para cada cenário então essa categoria que você colocou aí de p0 p1 p2 vão ser as filas
A gente joga essa decisão lá para a Zoho, então o que a gente manda aqui são os steps e no caso essa categoria que vai ser dizendo se é top-up, reflow e... É o que mais vi aí depois que o do Dalton voltar. Então, por exemplo, aqui terá um M1... e não o tipo eu coloquei refluxo topápia só pra gente ter um
E aí vamos ter também que enviar a data de criação, né, para poder marcar o SLA E aí lá na Zorro, com cada fila, a gente marca o SLA que o Dalton setou ali no documento É isso. Espera. Ah tá, entendi. Isso aqui vai ser identificado na Zorro, o SLA, né?

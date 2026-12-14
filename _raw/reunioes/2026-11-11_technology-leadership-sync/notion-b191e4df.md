Here is the result of "fetch" for the Page with URL https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df as of 2026-11-11T15:07:14.087Z:
<page url="https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Technology Leadership Sync <b><date start=\"2026-11-11\" start-time=\"11:00\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-11T15:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-11T14:00:00.000Z","url":"https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df">
Technology Leadership Sync <b><date start="2026-11-11" start-time="11:00" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Hudson buscar Aurélia para incluí-la no Zelador e evoluir a capacidade de redução de volume de emissão de logs [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80efa25ddb2db063e8bf][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80249e54fc2232c152bd]
- [ ] Rafa aprovar o PR pendente para subir a versão [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8021a491ef4b82c46d2f][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b807a97b5c6286c0c2e05]
- [ ] Ajustar internal clients no <b>staging</b> do Kong esta semana [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b800993c8ddda77db5a9f]
- [ ] Ajustar internal clients em <b>produção</b> do Kong na próxima semana ou na seguinte [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b800993c8ddda77db5a9f]
- [ ] Virar o default do plugin Kong para v3 (deny por padrão para internal clients não declarados) após ajustes em produção (\~2 semanas) [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b8067a12ce68caead2f1b][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80b09b5fc0960c9eb974]
- [ ] Pedir ao Fonseca e à Cruz para não puxarem o tema de autenticação/autorização antes da próxima Tech Leadership Sync [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80109d1ac76c66c580a9]
- [ ] Agendar uma sync dedicada sobre autenticação e autorização incluindo Fonseca e Zanon [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b808384d0cf784c42a190][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b8081895cf178fc1a557c]

### Progresso

<b>Consumo de logs / Observabilidade</b>

- Hermes (top 3 em volume) teve <b>redução de 98% no volume de emissão</b>: de \~7 milhões de eventos/dia para \~600 mil [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b804a8ddbead9daf2e704][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80d79580c987ee23f54f]
- Cota do índice High Usage está sendo transferida para o índice principal (\~20 milhões de eventos/dia transferidos na semana passada) [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8086a017eabec3f8712a]
- <mention url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c/aurelio.saraiva@creditas.com.br">Aurelio Saraiva</mention> resolveu um pré-requisito crítico: estrutura de Teams no Developer Hub está pronta, o que viabiliza o índice por tribe em Q1 [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80eda64fd0264facb61a][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b802e9297fbeeede12598]
- Estratégia atual: reduzir volume de emissão nas top 10 apps do índice primário ao longo do mês para ganhar fôlego, sem aumentar cota [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80fb82f5f1c7b964b957][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8064a647f91d7d1eacf5]
- Discussão sobre otimização de logs: agrupamento de logs por requisição (Lazy Log Generation) pode reduzir indexação sem aumentar muito a ingestão [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80d38e65cf7c35fc4c72][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80f98fffc52199e88026]
- ADR no Zelador já pode ser usada para verificar conformidade de emissão de logs [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8021a491ef4b82c46d2f]

<b>Linguagem dos agentes / Padrões tecnológicos</b>

- Estratégia decidida: abordagem <b>híbrida e poliglota</b> — sem abertura de novas linguagens além do stack atual (Kotlin, TypeScript, Go em Foundation, Python em dados) [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b804d8e97c38b0c37aa1e][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80738f01d9d264e4d949][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b806e9002eb9de08c674b]
- Único padrão obrigatório para todos os agentes: consumir o LiteLLM com as tags de rastreabilidade definidas [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b802399cbf4b53dd7e2e4]
- Plataforma de Catálogo (Cateleó) foi escrita em TypeScript e serve como referência; agentes focados em KTLO/Catálogo devem nascer dentro dessa plataforma (padrão interno: LangGraph) [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8019a416d377aa28169c][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80b7b7d3cfaf02f25ac2]
- Agentes em outros contextos (infraestrutura, dados) podem usar tecnologias nativas do contexto [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8063b7f5d0566fa8a4e0][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b803bae2de586de016e1d]
- Preocupação levantada: <b>débito de compreensão</b> — times usando LangGraph sem dominar o framework; comparado ao uso de Spring Boot sem domínio profundo [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8092a952c31b1c2c7366][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80518d2cdc0ccb21387d]
- Foundation tentou LangGraph/LangFlow no passado e não continuou — carga cognitiva de nova DSL foi o motivo [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80b7b7d3cfaf02f25ac2][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8063b7f5d0566fa8a4e0]
- Se LangGraph for mantido como DSL padrão, <b>capacitação e cultura são mandatórias</b> [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8054a1b6f7121d8d505b]

<b>Hardening do Kong (API Gateway)</b>

- Após incidente de segurança em agosto, plugin CredentialsJWT evoluiu para "deny per default" [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b8006aafcff5fb891b5ab]
- Novo exercício em andamento: mapear quais internal clients acessam quais serviços/rotas no Kong, para liberar apenas os que de fato acessam [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80c08198d7f6ba4458bb][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b800993c8ddda77db5a9f]
- Plano para 2025 (Foundation): roadmap orientado à rede, incluindo rollout de <b>Service Mesh</b> para tratar comunicação intra-cluster como assunto de infraestrutura, separando autenticação/autorização de movimentação lateral [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80888a59e1ff87170459][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80a7859afa154ab3d3ee]

### Bloqueios

- <b>Segregação de índice de logs por tribe</b> não avançou ainda por falta de capacidade (apenas 1 pessoa dedicada em observabilidade, outra de férias) [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b807ab289e46fb9a50f1e][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b8056bb0cd8d7b959ddfd]
- <b>Dendrito e Feature Platform</b> não têm autenticação na camada da aplicação; atualmente dependem do Kong para controle de acesso — débito de segurança relevante sem previsão de solução este ano [^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80caab7ddc04679871f9][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b8092bbc3daffdf2b496d][^https://app.notion.com/p/415ed3be185b8150860ddd92b191e4df#415ed3be185b80809d7dd77c9616dae6]
- <b>Comunicação sobre padrões de agentes</b> falhou: times começaram iniciativas paralelas (ex.: Catálogo em Acquisition, self-healing) sem saber que a plataforma de Catálogo seria a referência [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80b786dcc49b274bef30][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b805bbe68e775464a908a]
- <b>Débito de compreensão com IA generativa</b>: à medida que o volume de PRs cresce com geração assistida, a capacidade de revisão humana crítica diminui — processo automatizado de revisão é apontado como inevitável, mas ainda não definido [^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b800bbe7ff5fc2c18ac48][^https://app.notion.com/p/415ed3be185b80d7b63ac15c05b7023e#415ed3be185b80e1b3cac94c72602250]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
Opa! Porra, minha CPU morreu. Ah! A gente tá falando de consumo de logs, né? Foto de logs lá no Veipadó. Eu tô travado pra vocês? Não. Não. Tá falando mal. Arralho, tá muito lento aqui, brother. É, eu perguntei porque esses dias eu tava vendo de novo, até por exemplo ontem.

para o índice principal, que é o mais compartilhado os logs acabaram, era 10 da noite aí você falou que tem algumas ações aí, vamos ver Eu não consegui, pô, eu não vou conseguir mostrar, mas essencialmente o Hermes, que era top 3, aplicações em volume.

a gente conseguiu dropar em 98% o volume de emissão, então isso diminuiu a ingestão e isso diminuiu a indexação. O Hermes estava num índice separado, então a gente simplesmente pegou a... Proporcionalidade, tipo, a gente pegou o que a gente deixou de consumir no índice e tacou no MEM. A gente vai fazer isso com as outras apps que estão no índice, que estão no índice...

de raízes de apps e devolver elas para dentro do índice compartilhado e ao longo desse mês com as top 10 apps do índice primário. Então, porra, a ideia é que a gente diminua pra caramba o volume de ingestão. para ganhar um fôlego aqui, porque a gente essencialmente não conseguiu olhar para segmentação por tribo ainda. No final das contas, é até uma alternativa interessante do ponto de vista que...

A gente não aumenta a cota, não financeiramente é interessante, mas a gente também não delega para vocês a responsa de... ter que fazer exatamente esse refactor que a gente tá fazendo em volume de emissão. Porque no final das contas, se você tem uma cota pra tribo, a vantagem é que você tá com...

Só as suas apps vão gerar efeito colateral no seu contexto, então você consegue priorizar em Factory, parar de indexar suas aplicações A, B e C em detrimento de reter 100% da aplicação D. Mas esse tranco de enxugar ainda teria que ser feito. Em paralelo, enquanto a gente tá, isso é uma skill essencialmente, mas enquanto a gente tá aplicando essa skill em conjunto com os times, a gente, o Hudson vai procurar a Aurélia pra...

colocar ela também no zelador e aí eventualmente a gente transforma a capacidade de reduzir volume de emissão e, consequentemente, indexação. e um dos refractores que o zelador já suporta também. Já que a gente não conseguiu fazer isso, a gente conseguiu se dedicar um pouco para esse tema.

Mais uma dúvida, mas é, ok, é, depois eu falo com ele ali, mas é, é.

Como que é? Eu tenho dificuldade de como é que a gente vai determinar se aquele log é importante ou não é importante. Tipo, não é ele que usa o log. É a gente. É, justo, ao mesmo tempo o tenant do agente não é, porra, avalia se o log é importante ou não, mas sim avalia primeiro se a gente tem assets montados em cima daquele log.

Em alguns casos a gente tem dashboard, que faz counter de log, etc. Então, puta, acho que essencialmente a primeira vez a gente não vai impactar nada. Dashboard, monitor. log from metric, acho que esse é o primeiro ponto, então daí sim, isso a gente consegue fazer de forma, nesse momento está sendo feito de forma não determinística, essencialmente uma chamada de referência.

Enfim, se você achar que de repente vale o esforço, a gente faz tudo. Isso é facilmente transformável em algo determinístico. Daí, num segundo momento, depois que eu sei que quais logs não estão sendo usados, o corterente dele é você emite um log por operação.

e não diversos logs dentro de uma mesma operação. Putz, esse foi o caso do ARM, a gente tem alguns casos de passei por aqui, ou esse foi o resultado desse processamento, mas algo que acontece on-fly durante uma execução específica. Ele essencialmente está fazendo Lazy Log Generation, então depois que a gente termina a operação, ele registra todos os estados.

ou transações de estado que aconteceram durante aquela apresentação, durante aquela transação e aí, eventualmente, alguma transação intermitente, tipo, se eu preciso interromper a... a operação no meio, ele essencialmente emite até o momento onde ele chegou e aí eventualmente o erro já estava sendo tratado naquele momento então, putz, não é que ele avalia o que está sendo feito

É que ele essencialmente muda o paradigma de como a gente está logando em casos em que o log não está sendo usado Não, tranquilo, eu acho que dá pra gente otimizar bastante aí também, né? Também dá pra gente deixar a gente decidir algumas coisas também. Tem uns vlogs idiotas também que tem lá, que são...

claramente são um log de debug. Então a gente pode resolver isso aí também, mas beleza. Esse exemplo que você deu de agrupar logs para uma mesma requisição, acho que tem muito potencial mesmo. Hoje tem várias aplicações que elas já registram qual que é o ID da requisição.

dentro de um fluxo ali, e aí eu peguei alguns exemplos do que você estava falando, é muito comum para o mesmo requeste aí disso, você ter 15, 20, 30 logs. Então, daria para realmente reduzir isso, porque esse problema que faz os logs deixarem de serem indexados ali, né, é mais sobre quantidade de log, e não volume, né?

Bom, a gente pode passar a ter menos logs, só que logs maiores. Exatamente. Assim, a gente essencialmente vai continuar gastando a mesma coisa ou muito próximo de ingestão? Porque ingestão é sobre tamanho, mas a gente vai gastar menos sobre indexação, que é sobre quantidade. Cara, assim, só que a indexação é o que triga a cota.

No caso do ARMS, a gente viu um drop dos dois, a gente viu um drop tanto de ingestão quanto de indexação. Mas, se isso não for verdade para os outros contextos, está acontecendo. Tudo bem, cara. Só de diminuir a indexação, porra, pra gente já é muito melhor.

Você pode usar a ADR ali no zelador, para ver se está conforme ou não conforme E aí dá para evoluir a ADR também, é mais determinístico ali Eu ia até sugerir, Felipe, subir a versão quando tá hoje e talvez virar uma revisão depois, porque eu tenho receio de a gente não conseguir subir essa versão.

É, só falta o aprovo do Rafa ali, quando ele aprovar, sobe ali. Ah, boa. Eu só tinha pedido pro time dar um double-check na questão da tag de Envy que a gente tá usando. Sim. O Guilherme já deu ok ali, ele só tinha feito um comentário adicional. Aí eu só ajustei ali em cima do que ele falou, e aí é isso, tá? Boa. Cara, no caso do Hermes, essa é a mudança, a gente gerava...

tipo, 7 milhões de eventos dia e aí depois do ajuste a gente tá gerando 600 mil.

E se reduzir o volume de log defs das aplicações que estão lá no índice do high usage, aí a gente talvez não precise ter esse índice preparado e aí o índice principal possa ter mais disponibilidade. A gente já está transferindo cota do High Usage para o índice principal, inclusive. Então na semana passada, no final da semana passada, acho que a gente transferiu 20 milhões de eventos por dia.

raios de pôr.

Eu acho que até mais, eu lembro que era sempre 150 mil que quebrava e de ontem para hoje ele gerou até 190. Então, a gente aumenta um pouquinho mais, justamente por conta dessas folgas que a gente está conseguindo abrir dentro do Raioza. Em alguns casos foi o Aurélio que abriu.

deletando o app, e aí nos outros está sendo essencialmente atacando o volume de emissão mesmo mas, porra, é que agora está muito mais fácil atacar isso Mas, ô Rafa, é... mas eu acho que ainda faz sentido a gente, talvez, não sei, talvez uma...

de índice aí, né, pra pôr drive, né, ainda assim, eu acho que faz sentido a gente ter essa segregação ainda e, cara, responsabilizar as drives pelos problemas, pra não impactar uma na outra, né, mesmo com todo o processo de redução aí, né. Mano, eu concordo em grau, gênero e quantidade, tá? O grande ponto foi só capacitação. Pô, tem duas pessoas dedicadas na...

na frente de observabilidade com essa temática e aí, na verdade, a gente tá com uma temporariamente porque a outra tá em férias e aí, só por isso que a gente não conseguiu encaixar mas... Bom, dado que não é exatamente a gente que está fazendo, mas a gente que está coordenando, orquestrando.

refletor nas apps tem sido muito mais fácil. E aí, kudos para o Aurélio, que essencialmente resolveu um problema que para essa questão de índice por tribe era um pré-requisito. Cara, eu tô falando da estrutura de Teams no Developer Hub Tipo, agora que isso tá redondinho Porra, vai ser muito mais simples de puxar isso em Q1

E aí sair com o índice por tribe em Q1, mas acho que já em Q1, pelo menos a expectativa que eu tenho é que a gente não faça isso porque a cota de logs é um problema, ela tem potencial de deixar de ser um problema. uma dor ainda dentro desse mês, mas sim porque essencialmente por questões de acontabilidade ou...

possibilitar que times façam sempre dentro do seu contexto, tipo de ah, não quero armazenar log-info, só quero que eles sejam pesquisáveis na caixa de search, por exemplo. Conseguiu te dar de mim dentro do seu índice sem te dar de mim nos outros. Esse trabalho que o Aurélio puxou essencialmente habilita isso.

É porque, infelizmente, os times só vão se mexer quando doerem, então é por isso que eu acho que vai ser eficiente e ser as fotos segregadas. Orelha, eu te mandei o que a gente discutiu antes, ali no nosso Slack, mas tem um outro tema. Eu tava pensando em cima da discussão que a gente teve ontem sobre a linguagem dos agentes.

Quando a gente conversou ali com o Fercano, a gente tinha apresentado uma proposta polingota, né, e aí, lá na discussão de ontem, eu tô me questionando de novo se a gente vai manter essa estratégia, tá? E por que eu fico preocupado com isso? Por mais que a gente tenha desenvolvimento ali assistido e agêntico.

Eu ainda me preocupo bastante, particularmente, com o débito de compreensão dos times. A galera precisa entender o que a gente tá gerando, criticar, então se eu botar o agente pra... Sei lá, pra gerar alguma coisinha rush, que é uma linguagem que eu conheço pouco, eu não vou poder criticar da mesma forma que eu criticaria uma outra linguagem.

E eu tô trazendo esse ponto pra discussão aqui, tá? Eu acho que... Eu vou tentar começar a definir ali alguma coisa, tipo... E aí vocês contribuem pra tipo assim, nesse contexto aqui vai ser essa linguagem, nesse outro vai ser outra. E até considerando as novas versões ali de Python, né?

Elas trazem melhorias históricas para a linguagem, que deixava a linguagem atrás de outras, então... A versão 14, 15 do Python ainda não está estável, a galera ali ainda está desenvolvendo. Mas quando a gente cai num cenário estável... Alguns argumentos que, tipo assim, eram pro Cockney ou pro alguma outra linguagem, talvez não se mantenham, sabe? Então é mais esse ponto.

Eu não abriria ainda nenhum tipo de linguagem adicional, tá? A linguagem padrona, acredita, é Kotlin. A gente tem uma segunda opção aqui que é TypeScript, tá? A linha JavaScript é TypeScript, tá? Aham. E aí a gente tem algumas outras exceções e alguns contextos aí, tipo, a gente tem Go na parte de Foundation e algumas exceções aí de...

soluções open source, que são escritas em Go, dentro do processo, e a gente tem a estrutura de dados aí com Python, tá? Eu acho que, assim, isso eu não abriria nada além disso, tá? Essa é a cadeia de missão. Aí a gente tem algumas outras coisas dentro da Creditas, né, que é

de iniciativa, como por exemplo, peguei essa do Cateriol aí, que a gente estava discutindo, né? Ela em si é uma iniciativa por si só de centralizar e criar uma plataforma dedicada, né? Dedicada a gente de Cateriol, né? E ela foi escrita em TypeScript, ou seja, altamente compatível e atualização o tempo inteiro para atualizar, ou seja, ela meio que foi definida, tá? Então, assim, não faz sentido, né?

dados, por ser Python, não querer programar, por exemplo, TypeScript, queria criar uma solução porque a gente definiu que Python é a linguagem de dados. Porque se eu for nessa linha, a mesma coisa vai acontecer com o faldeixo, né? Faldeixo tá usando... Aí, não, eu vou criar o meu dadinho disso aqui em voo, então. E aí, o que acontece? A gente vai fragmentar as soluções dentro da Credita, né? Solução de cada...

Ou seja, meio que a gente define o padrão aqui, né? Sim, ah... As outras soluções de dados, né? Isso aí, eu comparto. Aham, não, eu não discordo de nada disso não, tá? A minha preocupação é com comunicação. Por exemplo, ali, sobre a frente de Catalhau...

Eu já tinha conversado com o time, que estava nessa frente algumas vezes, e em nenhum momento o time me falou que esse era o projeto que iria editar todos os outros. Então, por exemplo, eu tenho iniciativa de carteleó em Acquisition. em dados de self-healing em outros gêneros e que o desenvolvimento não está aderente com o que vai ser definido como padrão, entendeu?

Então, tipo, eu sei que todo mundo tem liberdade ali na criação dos agentes, mas isso começa a me preocupar, porque aí a galera começa a criar agente por uma coisa que outros times já estão fazendo. Então a minha preocupação é com comunicação, tipo assim, comunicar desde o início, tipo, olha, isso daqui vai ser uma referência e, tipo, qualquer coisa que for feita em outro contexto vai fazer um borde nesse daqui que a galera tá tocando.

Então, essa é a minha preocupação. E aí, outra coisa que eu tava falando ali de débito de compreensão, eu tava conversando com os factores... A galera não domina, ali, Lingraph e tá usando Lingraph, entendeu? Então, tipo assim, é algo que a gente começou a discutir ali no contexto de AI Platform, de capacitação, tipo ali a gente tem mais domínio ali do...

do framework, mas é esse o ponto de atenção, tipo, que guard rails a gente precisa quando a gente dá autonomia para os times desenvolverem em cima de um framework. que a galera não necessariamente tem conhecimento aí uma opção é, tipo assim, eu capacitar a galera, né? ou colocar alguns processos de validação ali no hardware, por exemplo

Mas só tô compartilhando essa preocupação aí. Tá. É... Vamos responder as primeiras ali.

comunicação, tá? A gente não comunicou isso em Produtec, nada disso aí, mas assim, reuniões de liderança de KTLU, né? de várias frentes da empresa, tem se reunido com frequência, e isso tem sido comunicado pelo Ivo, né? Então, se as lideranças que estão participando dessas frentes não desceram essa informação para o time, aí a gente tem um outro problema aí, tá? Ou seja, estou dependendo de uma mensagem do ProtoTec para poder descer a informação que a liderança estava no processo, tá?

Aí, ao mesmo tempo, a gente tem outro guardrail antes de colocar, ou seja, por mais que o time está querendo alguma coisa lá por fora da plataforma, em algum momento ele vai querer colocar isso em produção. Quando eu cheguei para a profissão, é um momento tardio ainda, mas assim, eu barrei várias soluções, né, de agente e de cateleu próprias, né, e direcionando para a profissão. Então, assim, é...

retrabalha do time, ou seja, não posso fazer nada e a liderança não comunicou e vai ter que se adequar então assim, tem alguns guarda-reios aí com relação a isso Agora, sobre Lamecraft e a galera não domina É complicado. Não sei o que fazer nesse caso. Se eu for perguntar hoje para a maioria dos desenvolvedores, a maioria também não domina Spring Boot. Só usa porque tá funcionando dentro da Creditas e tá lá funcionando. Então, é uma linha tênue aí de o que domina e o que não domina.

Sendo que eu tenho a guarda para resolver um monte de coisa. em cima do processo, eu não sei como resolver, mas é uma preocupação de mim, né? É um problema em aberto, inclusive o vídeo de degradação, tava até conversando com o Aurélio ali, mas fiquei...

Trazendo contas para vocês, eu tinha feito uma refatoração ali no Dendrito, para atualização da versão do Java. O componentinho é Singleton ali certinho. E no processo de troca de biblioteca, ele decidiu remover o síntoma Eu peguei isso depois, quando eu estava analisando Ali a... Ainda bem que a impactação não foi grande ali na conta de benefícios, ele deu um bom signar

mas a gente subiu ali 10, 20 milissegundos, por conta disso, entendeu? Então, é um programa ainda em aberto, mas... pelo menos ali dentro da AI Factor, da AI Platform, a gente tá capacitando mais o time pra conseguir julgar exatamente nesse contexto de produção, né? Tipo, se é uma coisa de experimentação, outra coisa é que quando tá indo pra produção a gente conseguir...

a avaliar adequadamente o seu componente.

Puts, nesse sentido é até compartilhar um pouco de experiência, a gente no contexto de foundation tentou... usar o LendGraph e o LendFlow logo um pouco depois do lançamento no Brain. E, cara, a gente, essencialmente, acabou não continuando por conta do aspecto de, porra, ser mais uma delícia, uma...

uma DSL para aprender, cara, vamos, enfim, continuar com aquilo que a gente sabe que é GitHub Actions e... e uns scriptão em Python ou Go servindo como silver tape. E aí, acho que a escolha de ter uma nova DSL essencialmente implica em, cara, a gente tá escolhendo...

aumentar a carga cognitiva intrínseca para o restante da engenharia inteira, se a gente está assumindo que a engenharia inteira é, enfim, cliente dessa nova DSL. E acho que o ponto que o Aurélio trouxe sobre manter o desenvolvimento de agentes com a linguagem nativa aprovada para aquele contexto.

essencialmente um fork dessa decisão de usarmos o Languagraph Cara, tipo, assim, falando do ponto de vista de... Pessoa e ser dentro do contexto de foundation, isso me abre o apetite para poder abrir umas PR e pedir um... um token no Lite LLM pra poder, enfim, começar a codar agentes usando ADSAs, DSLs que a gente tá acostumado aqui.

Mas, enfim, se eventualmente a gente pretende manter o LandGraph, o LandFlow como DSL para desenvolvimento de agente, daí eu acho que é mandatório a gente investir em cultura e capacitação, sabe? não usou, inclusive ao longo do ano em foundation, por conta de cultura e capacitação versus a gente tá devendo, a gente tá devendo lance, a gente tá falando de GTF.

cota de log por tribe faz algum tempo, sabe? Eu já não estou conseguindo colocar isso, imagina uma nova DSL no contexto do time. Mas vai lá, Aurélio. É, eu acho que a gente não tem nada definido com relação a Lengrafen, meio... Cara, a gente não tem, a gente só tá usando ali, tá?

Mas eu acho que, mesmo que a gente defina, eu não diria que, olha, LandGraph é a solução que a gente deveria usar para todos a gente. Pra mim, ainda não faz sentido essa decisão, sabe? Eu tenho um contexto diferente, né? Por exemplo, cara, quando eu tô falando do zelador ali, cara, eu não uso a linguagem.

É outra estrutura, sabe? Se eu tiver... Aí eu tenho o agente de Cateleó, ou seja, dentro daquele projeto, que é uma plataforma que está sendo construída dedicada para Cateleó, A padronização ali dentro é Lengwerf, ou seja, então tudo que surgir, acredita-se, de agente focato, ou a KTLO, deveria nascer lá dentro mesmo, e aí infelizmente todo mundo vai ter que se adequar a Lengwerf, tá?

Agora, você fala o Deixo está criando um outro tipo de agente, vamos suportar, que é alguma coisa de monitoramento de infraestrutura, sabe, de sei lá, qualquer coisa do gênero XPTO aqui. Cara... Não existe a restrição, ainda, pelo menos ainda, cara, que impeça você de pegar um top de light ali e construir um agente próprio lá pra resolver pontos de infraestrutura. Isso não tem a ver com o Caterio.

Sabe? Não tá fazendo triagem de ticket e coisa assim, ou seja, eu tô mexendo, é um agente específico para manipular infraestrutura. Assim como, por exemplo, lá em dados eu posso ter um agente específico lá para fazer otimização de queries, né? Cara, eu vou usar a tecnologia que eu tiver lá dentro do contexto, sabe?

Então, eu não vejo um problema de usar outras tecnologias nesse ponto para resolver, tá? Eu acho que é mais... dentro daquilo que a gente tem padronizado, existe um padrão. Ou seja, Catteliot, triage de ticket, self-healing, no caso ali, aí tá meio que delegado ali, mas a gente não tem nenhum padrão aí que estabelece que todos os agentes deveriam ser construídos dessa forma. A única definição que a gente tem é que todos os agentes deveriam consumir o Light Ln com as tags que a gente tem de rastreadibilidade, só.

Não sei se faz sentido, tal, o que aí se resolve, porque... Não, é... Mas, sim, é o ponto que o Rafa estava até comentando ali, quando a gente está rolando até as frameworks. Ali do Minecraft. E vamos trás outros conceitos mais... Mais... Mais denso ali. Mais são bibliotecas. Não, então a gente passa em... Se der repente em cheia.

A gente tem outras opções de framework, a gente opta por migrar por qualquer motivo. Esses conceitos fundacionais. eles são importantes para você conseguir fazer uma regressão mais tranquila, mas esse é o ponto que entra no que o Rafa comentou aí, que é a minha preocupação, minha preocupação de...

capacitação em cima do débito de compreensão que a gente tá criando a gente conseguir talvez ter visibilidade de de quanto que a gente tá devendo, digamos assim, entendeu? Tipo... Eu ainda não... Acho que dá pra tentar inferir isso ali em cima do Heiner's.

A gente consegue ver quais são os frameworks que estão sendo utilizados, linguagens e tudo mais. E tem um mapa de... Até no passado a galera começou a considerar um mapa de hard skills. das pessoas, e a gente conseguiria fazer cruzamento do que está sendo auto-gerado com as esquinas das pessoas, sabe? Se a gente está criando um desvio muito grande ou não.

Mas, eu tenho lido bastante sobre isso, assim, e é uma preocupação recente, assim, de... Tudo bem que a gente tá entregando muito mais, o volume de PRs... e etc, mas é o quanto que as pessoas estão julgando o que está sendo criado, sabe? Estão conseguindo criticar e avaliar.

E vai cada vez menos criticar, eu acho que seria uma utopia dizer que a gente vai criar algum processo para ter crítica. A gente vai ter que ter um processo automatizado para criticar. Eu acho que a gente não vai revisar mais tanto PR conforme vai surgindo, sabe? A gente vai ter um review baseado em PR que são críticos, ou seja, que tem alto impacto de quebrar alguma coisa, mas não seriamente criticar a qualidade do PR.

do código. Mas assim, eu não acho que a gente ainda tem uma grande variedade de frameworks sendo inserida. Hoje meio que... Nosso maior parque de tecnologia é Kotlin, é Spring Boot, existe uma série de bibliotecas ali instalada que a galera usa, mas não tem nada tão disruptivo, uma puta biblioteca XPTO aqui, vou usar um framework XPTO, no final acaba saindo tudo dentro dos padrões que a gente tem em si, até mesmo com o Node, como é o caso do TypeScript.

As novas aplicações não estão fugindo muito do padrão, ou seja, eu tenho uma versão Node específica, eu tenho o Yarn 4.1. gestão de pacote, eu tenho o NX lá como gerenciador de geospace, eu tenho um conjunto de bibliotecas de... Tanto de lint quanto de teste que já são pré-definidas, inclusive o software de camada HTTP. Então assim, eles estão meio que definidos.

Aí eu tenho algumas, o Node acaba soltando um pouco mais de, dando um pouco mais de liberdade porque é rápido instalar qualquer pacotezinho, né? E o agente faz isso com liberdade. Pode ser um problema também, né? Pode ser um problema, sabe? Mas as estruturas de monorepo acabam fazendo com que a gente consiga limitar essa capacidade do agente instalar muita coisa, né?

Por quê, né? porque a gente meio que estabelece qual que é a biblioteca que são padrões do monohackle então eu não consigo ter um time usando HTTP, FET, outro usando AXL, outro usando qualquer outra coisa aleatória cada um em um módulo diferente, ou seja, o padrão é AXL para todos os projetos.

Então, é tudo mais, né? É claro, e aí tem alguns outros projetos meio que perdidos por aí, que acabam fugindo, mas o PRR, no caso a revisão da aplicação de malprodução, ele consegue já detectar anomalias de pacotes, né, que não são aderentes com a... com o Acredita, né? Então, não é infalível, mas pega bastante coisa.

Aí eu acho que a gente tem que ter um treinamento, tá? Se a gente quiser usar a linguagem graphical, como eu falei, a gente tem que ter um treinamento. Mas sobre tudo isso que vocês estão comentando, isso... Tá sendo mais discutido em algum fórum, canal, já tem algum material, em que pé que tá a discussão?

Por exemplo, adotaram um embrete... Ah, tá. É... Assim, o que a gente combinou com o outro canal é o que a Aurélia falou. Tipo assim, a gente vai ter uma abordagem híbrida. e poliglota mesmo, tá? Eu acho que é a única, o único ponto aqui de atenção é quando, sei lá, for tomada uma decisão no fórum ali, eu garanto e indico essa conexão desse pra todo mundo aí.

pra que o time, tipo, consiga fazer um bolinho ali sem ter rede de trabalho, sabe? Mas do... Foi essa a decisão que a gente tomou, tá, Edu? Não tem nada além disso. Não tem nem um graph, é só... Eu só comentei porque a gente começou a fazer o mapeamento com as factories, assim, galera, vocês vejam.

É agora? Não, a gente já falou. É isso aí. É por isso que eu trouxe aqui, tá?

Acho que o crochê era mais isso, né, cê...

O Rafa, você comentou da alteração de Kong lá? Você quer falar? Porra, não comentei, mas eu acho que vale comentar. Explicar o que você acha, essencialmente o único com quem eu ainda não tinha falado sobre isso era o Fê. Mas é bom que fica registrado na ATA. Putz, a gente teve um incidente de câncer no passado, em agosto.

Aí a gente acabou evoluindo o plugin do CrystalJWT pra que ele passasse a ser Deny Per Default E, bom, dentre outras coisas, obrigar essas pessoas a citarem quais tipos de user account acessa uma determinada rota lá no Congo. E aí, enfim, por conta de uma necessidade muito específica de InfoSec, a gente está revisitando esse setup da B2.

É... e... Putz, a gente tá indo essencialmente mais fundo no hardening que a gente já fez em agosto Tem uma mensagem que eu mandei ontem com o ProdTech sobre o mesmo exercício que a gente tinha feito no passado para... mapear com base no tráfego. Quais tipos de user account acessam determinadas rotas? Agora a gente está indo no Pong para falar, no caso de internal client.

quais internal clients acessam um determinado serviço, uma determinada rota. Então, no caso dos internal clients, a gente está ajustando o staging essa semana. e pretende ajustar a produção na semana que vem ou na outra pra que só internal clients que acessam ou acessaram aquela aplicação sejam liberados.

E aí, depois de, enfim, ter todos os internal clients ajustados em produção daqui a duas semanas, finalmente A gente vai virar o default do plugin para uma v3, olha só para que o default do plugin seja permitir só internal clients que foram especificamente declarados na rota, tipo aquele default...

Falar que a Internet Client automaticamente confia em qualquer aplicação dentro da infra vai morrer. Não sem a gente, enfim, comunicando lá no Project Tech, fazendo esses ajustes primeiro. Esse vai impactar talvez o Dendrites ali, e a terceira plataforma, mas eu vi ali no endstation que se abriu não tinha nenhum PR para os dois.

Esse caso, se eu não me engano, as aplicações, elas não passam pelo Congue, porque como não tem lá o plugin de autenticação, elas acessam pelo modo interno. É, aí segue do jeito que tá, é só pra aplicações que usam o Authentication no combo, no API Gateway no caso

Mas talvez a dúvida é, se a gente tivesse que fazer algo parecido pro dendrito, hoje não teria como, né?

Mas é importante de ter, eu acho que do ponto de vista de segurança é um débito importante assim. Não sei se a gente consegue priorizar ainda esse ano, mas essa parte a gente tem que garantir que a gente tá acessando ali, principalmente na Feature Pack. É, não esse ano, não esse ano, mas...

Spoiler, o programa de trabalho de Foundation pro ano que vem vai estar essencialmente orientado à rede. E aí, dentre outras coisas, a gente vai voltar a falar do Charles Smith, olha só. E aí nesse contexto, claro, o hardening que a gente está fazendo no Home, depende do que acredita a JWT, mas connections entre aplicações, então qual app pode falar com qual, e aí essencialmente quem pode...

acessar a Future Platform é algo que seria endereçado, será endereçado no caso via Service Mesh e não via plugin de autorização, então a gente não consegue falar sobre esse ano. A gente vai ter que conviver com esse problema por mais um tempo, mas conseguiremos falar sobre isso no ano que vem com o rollout de Service Mesh. Tá. Não, vamos. Valeu.

A única coisa que eu penso, Felipe, que daria pra fazer talvez com um esforço mais seduzido é... Teria que ser feito algo na camada da aplicação mesmo, né? Sim, dá pra fazer. Já foi priorizando e despriorizando isso. É a autenticação tanto no dendrito quanto no chapéu. Só alguma coisa mais importante para se definir na frente.

E aí ficou isolado, mas eu concordo, dá pra fazer no nível da aplicação também, tá?

Olha, Rafa, mais um aí pra gente, em algum momento, ter que levar o plugin JWT pro... Por um inglês, né? Cara, não. Não, não mais. É... Porra! A maioria dos anãos não tá aqui. Mas... Mas, assim, é porque a gente essencialmente mistura dois temas, mano.

A gente mistura autorização e autenticação com movimentação lateral E isso são assuntos diferentes O novo plugin de autenticação e autorização visa resolver em qual aplicação o cliente pode interagir, com o store, e o que ele pode fazer dentro dessa aplicação.

Mas qual aplicação se comunica com qual é uma outra problemática que a gente hoje resolve com autenticação e autorização, mas que a gente não precisaria. Isso é essencialmente o tipo de paradigma, de problema que o Service Machine interessa. E nesse contexto, para resolver esse problema, a gente não precisa do plugin do Apigee de autenticação e autorização dentro do cluster. Porque daí, porra, eu defenderia, para resolver o problema da feature platform, por exemplo,

eu dependeria de a feature platform usar a autenticação da EcclesDitas tipo, pra resolver o problema do... Flowditas, por exemplo, e quem pode se conectar a ele, eu dependeria de usar a autenticação da Creditas no Flowditas porque a gente usa autenticação e autorização

para resolver um paradigma que, na verdade, é de comunicação de API. E nesse contexto, cara, Service Mesh sai de cara alongside do container da aplicação, sem alteração nenhuma na app. A ideia é que a gente essencialmente separe esses dois assuntos E até o que é internal client, cara, honestamente é questionável como ele vai envelhecer dentro desse modelo

mas a gente pretende tratar a comunicação intrap como, enfim, consequentemente a criptografia individual dessa comunicação como assunto de infraestrutura. Eu falei do Creditor JWT, não porque... porque assim, diversas aplicações, elas não têm camada de validação de autenticação.

assim como o dentrito, para não ter que armar a autenticação. O que a gente coloca na frente para garantir? A gente coloca ela debaixo do Cong, e ela ganha automaticamente um controle de acesso ali, independente se a aplicação está validando ou não. E quando eu comentei de colocar o JWT, é muito mais porque a gente não tem nada, sabe? Eu posso bater no endpoint do ringer diretamente, né?

E, independente se a aplicação está voltando ou não, eu poderia ter uma camada de acesso. Poderia ser resolvido com o Service Mesh também, tá? No final do dia, eu só não queria que aquele endpoint fosse liberado para todo mundo, né? Então, é que o Service Mesh não resolve isso.

Mas eles estão liberados. então é que serve semestre não resolve isso e não resolve quem acessa é mas eu tenho que dizer olha que aplicação a Ela pode acessar a aplicação B, que é o que o InternoClyde faz hoje, de certa forma, né? Cara, eu acho que a gente deveria falar só sobre o tema de autenticação e autorização de preferência, incluindo o Fonseca e o Zanon, na próxima SYNC. Na verdade, eu acho que vale uma SYNC aí de rock pra isso, porque...

Pô, eles tem um roadmap já de curto prazo pra parte dessas problemáticas. Eu acho que vale a gente continuar essa discussão com todo mundo na mesma página.

Eu vou pedir para o Fonseca e a Cruza não puxarem esse tema antes da próxima Cinco de Técnico de Exito.

Boa!

Valeu, pessoal. Tchau.
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>
---
title: GT Estratégico Novo AE
date: 2026-11-06
datetime_madrid: "2026-11-06 14:07"
datetime_brt: "2026-11-06 10:07"
source: notion-meeting-notes
notion_page_id: 410ed3be185b8035910bc681263235c2
notion_url: "https://app.notion.com/p/410ed3be185b8035910bc681263235c2"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 8958
raw: _raw/reunioes/2026-11-06_gt-estrategico-novo-ae/notion-263235c2.md
raw_id: reu-2026-11-06-gt-estrategico-novo-ae-2
---

# GT Estratégico Novo AE

## Resumo

### Tarefas

- [ ] Resgatar documentação da jornada embedada do PicPay (feita por Rafa e Léo) para confirmar se já segue a nova jornada antes de ligar o B2B
- [ ] Fazer o exercício de estimar quanto cada iniciativa de formalização vai trazer de conversão
- [ ] Confirmar com o time de formalização se a checagem de DUT está sendo feita indevidamente para clientes com CCB mãe (CCB filhote não deveria exigir atualização de DUT)
- [ ] Ajustar regra: se CCB mãe, não exigir DUT atualizado
- [ ] Corrigir manualmente \~250 leads de garantidor sem marcação correta e evitar que novos entrem sem marcação
- [ ] Fazer deep dive no IK Externo na semana seguinte
- [ ] Verificar com Raquel ([raquel.freitas@creditas.com](mailto:raquel.freitas@creditas.com)) a situação da isenção de vistoria — sinal de alerta de possível fraude
- [ ] Iniciar revisão das mensagens do agente para reduzir custo (consolidar quebras de mensagem, avaliar uso de modelo mais leve)
- [ ] Levantar o fluxo de passagem de bastão para CX no WhatsApp e discutir no fórum de AIA com Zé Donato
- [ ] Bia compartilhar calendário detalhado das fases de entrega de tratamento de refluxo por IA

### Progresso

<b>Top Up (AutoPAP)</b>

- Nova lista subiu no dia 30, corrigindo falha de identificação de lead anterior — clientes com e sem CCB mãe agora conseguem seguir na esteira
- Correção permitiu que leads com CCB mãe entrassem na nova esteira como isentos de renda (antes estavam sendo pedidos a comprovar renda indevidamente)
- Com o fluxo corrigido, apenas 2% dos leads de Top Up precisam comprovar renda
- Conversão pago→aprovado: 17,7% (nova esteira) vs. 28% (esteira atual) — diferença explicada pelos mesmos ofensores de First Loan: UF divergente (bug) e garantidor sem marcação (bug)
- Rollout de Top Up mantido em 1% (sem CCB mãe) e 100% (com CCB mãe); rollout geral aguarda equalização de conversão
- Tratamento de grey zone de crédito para Top Up previsto para quarta-feira da semana seguinte

<b>Formalização — Edições e Refluxo</b>

- Edições de nome, telefone, e-mail e endereço em desenvolvimento avançado — releases previstos para início da semana seguinte
- Edição de e-mail identificada como principal motivo de recusa de lead em formalização
- Edição de dados de garantia: orquestrador pronto, front-end em andamento
- Transbordo para humano já priorizado — em desenvolvimento contínuo
- Time comercial já prioriza atendimento de leads com refluxo, mas carteira ainda não está consolidada em um único lugar
- Mensagem de WhatsApp de refluxo atualizada com chamada para o cliente responder e ser atendido
- Nova lógica proposta: a partir do 2º refluxo, direcionar diretamente para consultor (sem subir nova mensagem ao cliente) — estimativa de entrega: semana seguinte

<b>AI Factory — Refluxo via IA (Bia)</b>

- Semana dedicada a spikes e desenho de produto para tratamento de refluxo via IA
- Plano faseado: 1ª entrega = refluxo de renda; 2ª = residência; depois identidade etc.
- Entregas atrasadas uma semana para priorizar melhoria de <b>follow-up</b> (retomada de conversa com cliente inativo) — oportunidade avaliada como de maior impacto imediato
- Open Finance para refluxo de renda ficará para depois

<b>B2B</b>

- B2B está tecnicamente pronto; ativação depende de conversão geral atingir \~1,0x (esteira nova vs. antiga)
- Metade dos leads não elegíveis hoje são B2B; metade desses é PicPay com jornada embedada — precisa checar se B2B funcionaria corretamente nessa jornada antes de ligar

<b>Use Case da Semana</b>

- Cliente seguiu de ponta a ponta com a Ana (agente de IA): escolha de oferta, PIX, documentoscopia, assinatura — apenas 1 transbordo para consultor por dúvida sobre DUT
- Ponto positivo: agente já pede próxima ação enquanto aguarda resultado do PIX (fluxo mais fluido, intencional)
- Ponto de melhoria identificado: resposta "vale o que está no contrato" aparece recorrentemente e foi considerada ruim — será revisada

### Bloqueios

- <b>Jornada embedada PicPay + B2B:</b> não está claro se ligar o B2B na jornada embedada do PicPay usaria a nova ou a antiga esteira — requer investigação antes do rollout
- <b>Passagem de bastão para CX no WhatsApp:</b> fluxo atual envia o cliente para ligar em outro canal após a venda, gerando atrito; não há hoje uma transição fluida de WhatsApp de vendas para CX
- <b>Capacidade do time comercial para escalar refluxo:</b> atualmente conseguem atender o volume existente, mas não há capacidade para escalar caso o volume aumente
- <b>Vistoria:</b> volume de isenção de vistoria com sinal suspeito — Raquel ([raquel.freitas@creditas.com](mailto:raquel.freitas@creditas.com)) acompanhando, mas sem confirmação final
- <b>Custo das mensagens do agente:</b> custos aumentaram; limite segurado até início do ano seguinte, mas revisão de volume e modelo é necessária

## Transcrição

dois dias, também a gente colocou um analista dedicado em formalização e isso já trouxe ali um aumento, pelo menos para a gente, nesse perfil aqui. Tá bom? Como a Tati estava falando, eu vou mostrar primeiro aqui top up no geral e aí depois a gente passa um pouco mais a fundo sobre ouro no isento e formalização.

Do IQ externo, eu esqueci de falar um ponto, aqui a gente está vendo antes do dia 30, do IQ externo tem uma outra hipótese que a gente tinha avaliado em relação ao... o descarte do lead nos sete dias, a gente ajustou no dia 30 para 15 dias, então a hipótese é que os clientes estavam sendo descartados antes de conseguirem trazer o boleto para a gente.

para fazer a quitação. Então, pode ser que depois do dia 30 esse número do IK Externo esteja melhor, Zé. Acho que vale a gente também fazer igual fez para a TAP, só para o IK Externo.

Boa duas perguntas aqui é uma talvez esteja na apresentação aí depois a primeira que que é trigger e talvez que que é desenvolvimento que precisa ser feito para colocar b2b e a segunda e a isso talvez possa pode deixar mais pra frente é sobre quando você fala tática

a gente tinha problemas de informalização, né? É em informalização ou é em como vendas consegue reagir a um refluxo? Tem os dois. Primeiro é do B2B. O B2B está pronto, a gente só não ligou por conta da conversão. Então a gente combinou de só ligar B2B quando a conversão geral estiver boa.

É só por isso, tá? Então, a gente, equalizando, daria para fazer o roll-out de B2B. Sobre a questão de formalização... Só uma dúvida sobre os sinais do B2B, então... Hoje se a gente ligasse a chavinha de B2B ele incluiria ou não incluiria garantidor. Não incluiria. Não incluiria só para os para os.

as duas primeiras linhas seria isso então o trigger é quando essa relação aqui que o Zé construiu né de esteira antiga versus nova der uma uma vez ou mais. nessas duas primeiras linhas a gente libera, tá bom, e aí a questão de formalização tem boa parte é isso do refluxo do cliente fazer errada e a gente não tá...

priorizando atendimento. Vou mostrar um slide aqui que a gente já fez algumas mudanças e a outra melhoria já está endereçada, mas tem questão também de falta de feature de edição. também está em desenvolvimento. E aí também tem um ponto de UF divergente que a gente identificou um problema ali que o cálculo estava sendo feito indevido então eles estavam descartando.

são esses os ofensores acho que no próximo slide aqui embaixo né não é no próximo slide acho que tem a gente citou

Rapidinho para ligar esse negócio de ligar o B2B, a esteira embedada de PicPay está na nova jornada ou na jornada antiga? Está na nova. A embedada. Isso. Mas como é que dá pra estar nova se a gente ligou lá e não... Ah não, você tá falando no começo? De forma ali? Não, aí não.

Não acho que é um ponto que a gente precisa ver porque o que a gente fez foi refletir no portal. Essa parte da jornada embedada isso surgiu depois dessa frente. Acho que esse é um ponto que a gente precisa revisitar realmente. Não entendi então. Agora vamos lá.

Isso é PicPay tá? Não é Creditas. Tá bom. A gente embedou a jornada da Creditas no fluxo do PicPay. Dentro lá ele começa, faz o processinho do lead e ele continua por lá. Se não tá ligado B2B não tem como ser a nova, é a antiga, mas a minha dúvida é do jeito que foi implantada a jornada embedada, quando você liga B2B lá ele vira ou é outra implantação?

Porque o ponto do Luca é importante, se eu tô olhando pra esse negócio aqui, metade dos meus leads não são elegíveis hoje porque eles são B2B, quando é que eu vou ligar esse negócio? Quando bater 1, ou sei lá, quando bater 0,95 a gente decide que tá ok.

Só que metade dessa metade é PicPay e que migrou para uma jornada nova, embedada. Então tem que ver isso antes de ligar. Eu diria que tem desenvolvimento para ser feito ali, a gente precisaria olhar isso com calma, com atenção. Deixa eu revisar aqui, porque a gente já tinha apresentado há um tempo atrás, tá aqui na apresentação, vou resgatar, porque eu lembro que tinha sido revisada a jornada.

foi a Rafa na época junto com o Léo, então eu vou resgatar esse aqui tá, porque eu entendi que ele já seguia a mesma jornada que a gente desenvolveu. Eu vou resgatar aqui e eu trago para vocês tá pessoal. É, só pra já ter isso na mão, porque acho que a gente vai ligar logo mais B2B, né, do caminho que tá, do jeito que tá avançando aqui.

Boa. Enquanto a Tati vai recuperando, eu vou continuando aqui, tá? Então, como são... Só que pra mim não ficou 100% claro a outra coisa. também é e aí não sei de novo se vocês vão falar me interrompo tá mas sobre fora sobre o ponto do refluxo ponto do refluxo eu não entendi se o problema eu quero entender onde que tá o

A necessidade de investimento, a necessidade de investimento está em formalização, dá mais feature para o time de formalização. A necessidade de investimento está em dar mais feature para o agente. de vendas para reagir a um refluxo ou se a necessidade de investimento está em criar o transbordo para o humano de vendas. Estou na dúvida na última etapa.

é a gente tá priorizando todos tá então tem coisa ali que é tipo lá precisa editar o nome do cliente precisa editar precisa editar um e-mail precisa editar algum dado pessoal que veio errado isso a gente já está priorizando, tem a questão de renda, então precisa editar a renda do cliente para conseguir aprovar o que ele quer, também estamos priorizando.

Tem questão que é o agente conseguir tratar o refluxo, então tá em desenvolvimento ali em AI Factor Quando o cliente responder a mensagem do WhatsApp, ele ao invés de transbordar para o consultor, que é o que ele tá fazendo hoje Ele tentar resolver ali e se não conseguir transborda para o consultor

E tem a questão também do próprio consultor priorizar isso, que a gente está priorizando hoje, mas hoje não está na carteira ainda do consultor, então a gente melhorar para ficar tudo na carteira do consultor. Está tudo endereçado, acho que no próximo slide vai ficar, no slide que a gente vai explicar melhor o fluxo, mas a gente está melhorando para ficar mais redondo.

Tati, rapidinho, eu entendo que a gente tem o mapeamento de cada um desses itens e a expectativa de grande conversão de cada um deles, certo? Pra gente também sequenciar, tentar sequenciar da forma mais... o mais eficiente possível. Embora eu entenda aqui que não é uma coisa que vai resolver, são várias, várias iniciativas que a gente precisa colocar para rodar para poder fazer com que a comissão cresça.

Isso, eu só não fiz o exercício de tipo, ah, quanto que colocar para o refluxo para a gente vai resolver? Quanto para a linha de edição? Isso eu não fiz. Mas acho que você fez, naquela Monthly Review a gente mostrou essas curvas. É que a do refluxo acho que a gente não colocou, a gente colocou de edição, né?

A gente colocou o refluxo, Tati, estava lá em novembro. A gente colocou. A gente colocou macro, não entrou nesse nível de detalhe de quanto que é a gente.

Então, a gente colocou só o que traria de conversão de Greyzone, atendimento do consultor tem, só não tem do garantidor e outros, então ficou no outros, a gente não tem um só de edição, por exemplo, entendeu? Eu tinha reenvio de documento, estava lá no Brasil. Sim, mas citado como entrega, né? Aí eu usar de oculto, que fala quanto cada um vai trazer, aí não tem um só de edição.

eu posso tentar fazer esse exercício de trazer quanto que cada uma cada iniciativa que vai trazer de conversão

Acho que só para complementar aqui de formalização, quando a gente fez algumas entrevistas com o time para entender as limitações, um dos tópicos que acontece muito era a falta de funcionalidade, então eles precisavam meio que excluir o lead, negar para que ele nasça na esteira antiga.

para não perder a oportunidade, porque uma vez que existia uma falta de entendimento entre o pessoal de formalização, o usuário que está pegando o crédito e às vezes até o próprio time de comercial, então faltava essa ponte de triangulação da informação.

Eu acho que isso responde a pergunta do Lucas, que é onde que tá o problema, mas na verdade estava nas três pontas, né, para o usuário de formalização, para a pessoa que tá tomando crédito e também para o time de comercial que não triangulava os dados sobre refluxo e pendências.

E aí, sobre esse trabalho que a gente tá fazendo nessas três pontas, me curte se eu tiver errado aí, Tati e Ronaldo, mas eu entendo que, tirando a interface... tudo que a gente tá fazendo para viabilizar as edições etc elas vão ter consequências internas que a gente tem que tratar e essa edição ela vai ser viabilizada tanto para a interface humana quanto para as APIs que os agentes

no trabalho ali da maria e do pessoal vão precisar consumir, né? Então, no final das contas, o que é exclusivo pro construtor humano é basicamente a interface nesse trabalho. Exato, exato. Então, na prática, a gente cria a estrutura para a orquestração responder a uma mudança e a interface, né? Então, eu...

por exemplo, troco ou informação do endereço da pessoa de residência. Todos, dependendo de onde eu estou, eu executo um conjunto X de processos. Então, isso está sendo feito no... no orquestrador e a interface no back-office, mas se esse input vier por qualquer outro canal, se a gente quiser colocar até na experiência do cliente a opção dele poder trocar isso, ou o agente poder interagir com o cliente fazer,

O orquestrador responde de forma automática a essa mudança e orquestra tudo o que precisa acontecer a partir disso. Trazendo updates aqui, a gente já está bem avançado. da parte de edição de nome, telefone, e-mail, endereço da pessoa, eu acho que... Provavelmente segunda-feira a gente já deve ligar, provavelmente por releases, a gente dividiu essa parte em bloquinhos, a gente deve ir soltando aos pouquinhos, já no início da semana que vem, essas primeiras edições.

E a de e-mail, principalmente, é um motivo importante para a gente estar recusando o lead em formalização. E na sequência, a gente já vai trabalhar na parte das informações da garantia. poder alterar a garantia, essa parte do orquestrador já está feita, é mais a questão do front-end que a gente ainda não... a gente já tinha implementado antes pelo pressure test, é mais o front que a gente está implementando agora.

E o transbordo para o humano também tá aí na roadmap? Também tá no roadmap e já tá priorizado essa semana, a gente já priorizou... a parte do refluxo, a gente já fez algumas mudanças, acho que a Tati vai trazer mais detalhes ali na frente, mas a gente já está desenvolvendo aquela questão que a gente comentou né, no caso de algumas tentativas sem sucesso.

Seja por IA ou seja via autosserviço, a gente força o processo via humano, tá? Isso já está em desenvolvimento contínuo.

Boa, vamos para o próximo aqui, acho que é a Tapak, né, para o Zoom nessa semana. Deixa para lá, deixa para lá. Não, pode falar, se quiser. Eu estava pensando se esse processo de forçar por humano, se a gente tem capacidade para atender isso. Eu acho que não. Não sei se tem alguém do time comercial aqui. Não tem.

Então, mas eles estão conseguindo atender, tá? Porque a gente já fez uma mudança meio manual, né? Então, eles estão priorizando, eles que derem refluxo. Ah, tá. Eu tô respondendo no sentido mais amplo, tá? No time que tá hoje, sim, conseguem. Se a gente pensar em escalar, hoje não tem. Não, mas isso já não tá acontecendo hoje?

E a processo de fallback. Porque a diferença que eu entendi que é, ao invés de você fazer fallback, que aí você tem a funcionalidade do transbordo na esteira antiga. que usa um capacete de pessoas, você vai passar a fazer um transbordo na nova esteira e aí você usa o mesmo capacete de pessoas, tipo, não tem um adicional de pessoas por causa desse transbordo É que é um fallback pequeno, né? Agora, se a gente for tentar com todos que não interagem ali no autosserviço, é um volume grande

Mas aqui não é o que não interage, tá bom? Isso, aqui vai ser o cliente que ele fez o envio uma vez, não foi aprovado, ele caiu no refluxo, fez de novo, não foi aprovado novamente. nesse caso a gente vai direcionar para o agente ele vai ter a funcionalidade de atuar em refluxo também a gente vai tentar e por algum motivo a gente não conseguiu aí sim vai transbordar então acho que é

Eu que causei a confusão aqui, eu achei que ia transbordar todo mundo que caísse do... Não, não, e até esse número de duas tentativas a gente pode convencionar que pode aumentar, pode ser duas, cinco, a gente entende o momento que ele força para o humano.

se faz sentido realmente, e pode ser que a gente perca essa necessidade conforme o próprio agente for evoluindo na capacidade de receber e avaliar o documento que ele está recebendo.

Então, uma tendência é a gente depender menos desse processo conforme a gente avança no agente. E é um problema do tipo 1, né? Porque se hoje é o fallback, fallback tem uma ineficiência. A expectativa é que esse transbordo seja mais eficiente do que o fallback. E aí se não tiver capacidade para entender isso, está tudo bem, porque ao invés de perder na...

na ineficiência do fallback eu perco na capacidade limitada de atendimento desse fallback melhorado ou transbordo melhorado aqui, então o problema...

Bora Zé. Vou então aqui passar rapidinho sobre Top Up e sobre essa semana algumas melhorias que a gente fez. E aí depois a gente volta para esse ponto de mudanças ali que a gente vai fazer na mesa de formalização. Então, o que que acontece em Topápi, tá?

A gente fez uma correção, e aí Tati e Ronaldo, se quiserem me complementar aqui, a gente fez algumas melhorias aqui que permitiram a entrada de lids ali com o CCB mãe. Então, essa é a principal diferença quando a gente vai vendo aqui, semana a semana, na esteira 9, tá? O que que isso fez? Com licença, CDMãe, tá?

Boa. O que isso gerou? A maior parte dos leads de top-up na esteira antiga, eles são isentos de renda. Na esteira nova, o que estava acontecendo é que a maioria deles não estavam sendo isentos. Então é isso. Permitindo essa entrada maior aqui do perfil, esses leads eles entraram com maior nível de distensão ali de renda e aí agora a gente tá conseguindo ter

Pelo menos essa parte de entrega completa de documentos dos livros, eles estão conseguindo chegar nas mesas para fazer a validação. Só complementando um ponto aqui. Tati, antes de você falar, eu coloquei a parte da esteira atual sem nenhuma trava aqui, mas para a gente comparar essa primeira linha de entrega completa, tá?

que é só pra gente ter esse baseline, é o que a gente consegue comparar. O resto da esteira acaba que tem a questão de maturação e afins, toda a diferença. Mas essa primeira parte é mais para mostrar que a gente está conseguindo, pelo menos nessa semana, fazer com que os leaks, se eles têm que entregar alguma documentação ou alguma coisa parecida, eles estão entregando ali para a gente, chegando nas mesas.

é mais uma questão realmente ali de mudança de perfil essa semana. Só dando um pouquinho mais de contexto do problema, na sexta-feira, dia 30, a gente subiu uma nova lista... corrigindo o problema que tinha de a gente não identificar o lídio anterior por isso que eles, tanto com o CCBMã e com o sem CCBMã, eles não estavam conseguindo seguir na esteira então subiu a nova lista no dia 30 e aí os lídios começaram a entrar e aí a conversão tá...

relativamente próximo aqui, e os clientes estão conseguindo agora seguir até o final. Por que a renda apareceu como um ofensor aqui para os líderes de topar, que não deveria? Foi um processo manual que a gente fez, tá pessoal? Então os clientes que ficaram represados...

A gente tentou entender com o time de motores quais deles precisariam comprovar a renda ou não, mas estava demorando a gente conseguir essa resposta e o líder esfriando. Então, o fim que a gente tomou a decisão, vamos pedir renda para todo mundo e ver se ele segue.

Então por isso que deu esse boom de vídeos Top Up e a gente pedindo renda. Agora com o fluxo corrigido, só 2% dos vídeos de Top Up estão precisando comprovar renda. Agora o fluxo de top-up está redondo e aí sobre a questão da conversão de pagos para aprovados que na atual está 28% e na nova está 17,7%.

17.8, são os mesmos ofensores que a gente vê ali para First Law na parte de formalização. Então, tiveram os casos ali de UF divergente, teve questão de edição. Então, a gente acredita que, entrando com essa parte de correção da UF divergente e parte de edição, a gente também consiga melhorar essa conversão.

Rapidinho é só para confirmar o que o que a gente tá hoje então a linha que a gente precisa olhar pago aprovado que é o 1777. Então é 1777 versus 28.

E aí, assim, até pensando em rollout de top-up, acho que a gente segue a mesma linha aqui, né? Só vou fazer rollout de top-up quando essa conversão estiver equalizada. Então, a gente segue ali com 1% quem não tem CCB Mãe e 100% para quem tem CCB Mãe porque é o único canal que ele consegue seguir.

O canal de entrada de fórmula está priorizado também, então o time já começou o refinamento. Semana que vem acho que eu consigo uma data de quando também vai estar disponível esse canal. E o tratamento de grey zone de crédito está pronto para First Loan, para a Topap vai ficar pronto na quarta-feira que vem, então com isso a gente conseguiria rolautar a Topap se a conversão aqui estiver equalizada, tá? Então assim, minha percepção é que semana que vem a gente ainda não rolautaria a Topap.

Topap, eu esperaria mais uma semana entrando a parte de edição e a correção de UF Divergente. É, só uma correção aqui, é o 17 vs o 28, mas o 17 ainda está em maturação, que é o que o Zé falou, né? Exatamente. Então, assim, o do 28 já teve e a gente sabe que Topap às vezes demora mais.

Por mais contraditutivo que isso pareça. Mas... Não é o curso de receber mãe, né? É, então... Aqui tem do... Ah, tá bom. Não tem que fazer nada, né? É, em tese é super rápido. Mas mas aqui eu acho que ainda vai melhorar um pouco esse número que está comparando duas coisas diferentes mas uma coisa que eu acho que vale entrar no detalhe aí.

Sim, a gente pode ter os mesmos problemas de refluxo que você comentou do First Long, mas em top-up eles são muito menores, o share de refluxo deveria ser... muito baixo. Não deveria ter edição de UF divergente, essas coisas não deveriam existir. O UF divergente é um erro, tá? Que daí a gente não deveria ter mesmo. Aí eu me relembro que a gente tinha olhado na lista ontem e era UF a grande maioria, né?

tinha o F tinha os garantidores também a verdade bem lembrado é então na edição é uma edição de dados desculpa a gente falou errado não é edição é garantidor então os ofensores que a gente vê de top-up o app divergente, que é um erro, e garantidor, que também é um erro. Então, assim, não deveriam entrar leads garantidores na nova arquitetura. A gente está travando ali no começo.

Mas qual que é o erro que a gente já está vendo lá com o pessoal de laço para corrigir? A gente não estava com a marcação de alguns leads de garantidor. Então, quando chegou pra gente, a gente não sabia que tinha o garantidor e ele passou. Então, são acho que 250 casos mais ou menos que a gente vai corrigir manualmente para não entrarem novos casos e também corrigir para não virem mais leads de postulons sem a marcação do garantidor, tá?

Então, os dois são bugs, aqui vai, são problemas. E aí, só trazendo o ponto do Svebel em relação à Duty, eu acho que pra Consta CbMãe pode ter também a questão de Duty. porque ele pode não ter atualizado no First Loan, não é o mesmo cenário, eu fiquei com essa dúvida, e eu? Não tem como, né? Não tem como?

Porque aqui é um aditivo, né? Independente da situação do gravame. É, ele pode não ter atualizado, ele pode estar só com a intenção, mas isso não muda nada, porque isso tá na CCB mãe, o que a gente tá criando é uma CCB filhote. Então, em tese, não tem que ir atualizar.

Vale a pena checar, tá? Pode ser que seja um problema de implantação, mas pelo desenho do produto com o CCB filhote, não deveria acontecer. Mas para o 100 CCB mãe, sim. CCB mãe, a primeira que ele tem que mudar para CCB mãe, né? Isso. Mas daí ele pode ter a questão de dute que precisa carregar. Aí sim. Aí sim, igual no passado.

ano passado mas ele não tá só o 1% que vocês estão direcionando para cá que vai ter esse problema certo deveria ser eu vou eu vou conferir tá na minha cabeça também tá. Se ele tem uma CCB mãe ativa e ele não atualizou o DUT, o que pode acontecer, ele ficou só com a intenção de gravar, mas não atualizou o DUT, na minha cabeça a gente poderia formar uma CCB filhote independente da não atualização do DUT.

Tá bom, eu acho que não tá sim. Eu vou confirmar. É porque essa verificação não deveria nem acontecer, né? Eu tenho uma CCB mãe e pedir dinheiro vou fazer na filhote. Quem tá checando o CCB? Se esse DUT está atualizado, essa checagem não deveria existir, porque ela é irrelevante para a originação do AutoPAP. Porque o ponto da necessidade de atualização é a necessidade da baixa do Gravamos. Baixa e sobe, isso.

Dado que você não precisa baixar, você não deveria verificar. Aí pode ser que a formalização fosse assim, não, nesse começo, eu queria checar por qualquer motivo. Vamos ver com eles e matar esse negócio. não muda nada. A gente já sabe que, quanto que é, 50% dos clientes não atualizam o Nudge. A gente criou o produto novo exatamente pra não ter esse problema. Aí a gente vai lá e fala assim, não, mas eu não vou fazer se o cliente não atualiza o produto, né?

Boa, eu acho que tem que ajustar a regra. Tipo, se receber mãe, não precisa ir do útil não atualizada, faça a regra. Eu acho que deve estar subindo para comercial, entrar em contato com o cliente. Eu vou confirmar, tá? É um bom ponto, hein? Fisfur acabou de ganhar 50% de crescimento de...

Sim, de conversão. Boa, boa, laça aí, boa.

Bom, eu acho que aqui eu só fui um pouquinho para frente para realmente ver esses problemas aqui na tela que a gente estava conversando. Então, como a gente está falando aqui ao longo da apresentação inteira... a gente acaba perdendo ali 50% dos vídeos, ou na mesa de renda de assistência de historia ou na mesa de formalização. E aí os motivos são exatamente esses que a gente está falando aqui ao longo do...

ao longo da reunião, tá? Então, edição na mesa, e aí essa questão de URF divergência, URF divergente que a Tati estava falando, vai ter disponível o e-mail nome de terceiro, alguma coisa parecida, e também tem a questão de reenvio de documentos, e aí alguma coisa foi reprovada ali, e aí precisa reenviar, dar o refluxo, e aí a gente não está conseguindo lidar.

Outro ponto aqui, tá? Tem aqui o sem motivo registrado, ele também acaba caindo ali em envio de documento, então aqui acaba caindo aqueles leads... que eles fizeram muito refluxo e aí a mesa de formalização estava descartando ali depois de três, quatro tentativas e por assim vai, tá?

E aí acaba caindo também essa questão do garantidor, que a Tati estava falando ali, em topado. Então aqui é muito mais para exemplificar exatamente ali a pergunta que o Esperanzinho estava fazendo no início da reunião, tá? Que são pontos ali que acabam criscando, não tem nenhum problema específico que está gerando ali a queda de conversão

Boa, ficou claro. Uma dúvida que a gente falou na última semana era sobre o número de isenção de vistoria que estava aparecendo mais alto do que do que a gente achava chegaram a olhar para isso tem tem algum ajuste para fazer eu acho que a Raquel não tá aqui eu posso repassar para ela que ela que tava olhando tá

Deixa eu ver aqui, olha que volume que eu peguei, tá baixo, mas acho que tá... deixa eu ver, dá um dado mais... segue baixo ainda. segue baixo ainda. Eu tinha visto dois casos essa semana, então segue e bate, né, Rui? É, segue e bate. Eu tinha questionado ela inicialmente, ela tinha uma suspeita de MIGs, mas eu não tive uma atualização depois mesmo, parece... Eu mando mensagem pra ela aqui.

checar mesmo. Já está mandando para ela aqui. Pois é, só uma curiosidade, você falou desses motivos de descarte aqui, que são, que são problemas nossos, né? A gente que não está conseguindo resolver. nas mesas. O que o cliente recebe? A gente, quando descarta lá pro excesso de refluxo, quando a gente não consegue fazer uma atualização, o cliente recebe...

Desculpa, você não foi aprovado, passar bem ou não recebe nada, o que que tá acontecendo aqui? Desculpa, não peguei o começo da mensagem, o Rô pegou né, fala aí. Nesse caso aqui, eu não lembro o teor da mensagem em específico, a gente não fala necessariamente uma negativa, porque quando ele é descartado aqui, ele automaticamente...

vai para a outra esteira. Você lembra o texto exato, Tati, da mensagem de Falbeck? Ah, ele vai para a outra esteira? É na tela. Em todos esses casos ele vai para a outra esteira? Ele vai para a outra esteira. Mesmo ele sendo negado. E aí a gente, eu tava até fazendo uma análise dos clientes que foram de fallback. E aí em alguns casos a gente pega justamente esses clientes que estavam nessa etapa aqui e eles fecham na sequência na esteira antiga.

Na verdade são muitos né, eu acho que assim, na verdade o que a gente estava até discutindo mais cedo era O desafio aqui é trocar o fallback, pegar o fallback que converte para a nova esteira, porque se você colocasse no número que o Zé estava mostrando lá o fallback dentro da conta dos pagos, quem converteu no fallback e coloca para a nova esteira

a gente estaria fazendo já mais conversão do que a esteira antiga. Então o ponto é, tem muitos ainda que a gente dá fallback na nova esteira e que a gente na verdade dá fallback porque não consegue atuar. não tem funcionalidade para atuar, e aí ele só consegue ter funcionalidade na esteira antiga e converte lá. Então o ponto é esse, tem muito disso aqui que ainda é...

é contornável, que era o que a gente estava falando mais cedo, do transbordo, das edições e tudo mais.

É só reforçando que não tem regra inteligente de fallback, por exemplo, se ele foi descartado por fraude, ele vai dar fallback, vai ser reanalisado. lá vai ser descartada definitivamente.

Boa, trouxe aqui na Thread o retorno da Raquel sobre Vistoria, tá? Então entendi que eles vão acompanhar, mas que a princípio tá tudo certo mesmo, tá?

eu vou passando aqui para você falar um pouco sobre a gente tá fazendo a linha bom é só voltar lá que eu acho que no textinho a gente colocou quais então quais são as frentes que a gente tá tocando nessa aí não lembro onde que ficou Que tem a questão da UF divergente, da edição de dados, o ajuste do problema com o garantidor e onde que tá?

O textinho, você tirou? Esqueci. Ah, tá bom. Bom, mas acho que são esses que eu falei. Boa, pode passar. Então, falando sobre essa questão dos clientes que têm um refluxo ali na parte de envio de documentos, como que tá hoje? A gente já fez algum ajuste ali para...

tentar tratar esse refluxo. Então, o time comercial já está priorizando atendimento de clientes com refluxo, é o primeiro perfil que ele olha, mas como eu disse, ele ainda não tem a carteira ali organizada, não fica tudo num lugar, então... Depois ele olha na planilha, outro ele olha no portal de operações, né, então ainda fica ruim para eles fazerem a gestão, mas eles estão priorizando os leads com refluxo.

E a gente adaptou a mensagem de refluxo que o cliente recebe via WhatsApp incentivando a ele responder na mensagem. Por enquanto o agente de A não atende, então ele pega e já transborda direto para o consultor. Mas até o final de... De dezembro ao longo de novembro já vão ter algumas entregas aqui de AI Factory para tratar refluxo Então ao invés dele, ou a gente pegar e já transbordar, ele vai tentar tratar esse refluxo Então só passando no fluxo aqui né, o cliente...

Ele é não isento, então ele vai precisar mandar via autosserviço ali a comprovação de renda ou residência, isso cai para os times de crédito ou formalização para fazer análise no portal de operações. Se ele aprovar, maravilha, acabou, ele segue o fluxo.

Se eles não aprovarem, aí o cliente recebe esse WhatsApp e acessa a Hub para identificar qual é essa pendência. O problema é que ele pode ficar num looping eterno aqui no formato que está hoje. Ele vai entrar na HUB, vai fazer de novo o envio do documento, vai subir de novo para formalização e crédito, eles vão analisar, vão negar de novo e aí o cliente vai ficar pintando várias vezes sem ter sucesso. Mas o que já acontece hoje?

uma paliativa aqui. Nesse processo que o cliente está em looping, tentando resolver, já sobe para o consultor poder atender ele ali e a primeira prioridade dele é o refluxo. Ou então se ele responde a mensagem, aí a transborda, como eu falei, e o consultor atende seguindo ali para a formalização. Então isso é como está hoje. O que que a gente está desenvolvendo? Pode passar o slide, Zé, por favor.

O cliente que tiver mais de um refluxo, então no segundo refluxo, ainda vai subir para formalização e crédito, eles vão reprovar ali, não vai aprovar. E aí, nesse momento, já cai direto para o consultor atender. E aí, na carteira, bonitinho, a gente deixa de subir esse refluxo para o cliente, ele vai ficar visualizando na HUB status em análise e a gente já direciona isso para o consultor.

priorizando de forma mais organizada, mas vamos chamar assim. E aí o consultor vai resolver o refluxo e aí já manda para a formalização, se não resolver ele vai ter todo o processo de cadência ali para tentar resolver. podendo descartar se não conseguir resolver. Então o que que a gente tá propondo aqui, e a ideia dele ser importante, a gente tá propondo que o agente ele só, a gente só estimule o tratamento de refluxo via agente até o segundo refluxo.

Claro que o cliente pode pegar a mensagem lá passada e responder e cair no agente, tá? Mas a partir do segundo refluxo a gente não vai subir uma nova mensagem, vai deixar como uma análise e priorizar o atendimento para o consultor. Por que que a gente pensou assim?

A gente pode mudar isso depois, vendo se o agente está sendo bem efetivo ali na... no tratamento de refluxo, que eu acho que é o que a gente quer mesmo, né, autosserviço, se não for autosserviço, agente e humano em exceção, mas pelo que a gente entendeu na arquitetura atual, tá tendo gargalos ali nesse tratamento de refluxo com o agente.

é por isso que a gente pensou em fazer nesse formato. Eu não sei se alguém tem algum ponto. Acho que precisa pensar só para... Isso, vamos supor que a gente vê que o agente está fluindo bem. a gente deixar ou a gente poder atuar em outros outros refúgios terceiro parta né a beleza e aí é isso que o time está desenvolvendo acho que o esforço não é muito grande né ruim tá acho que semana que vem isso aqui deve estar pronto né

Boa, aí, Odeca, não sei se você quer aproveitar e falar um pouquinho da parte do agente em relação a refluxo. A Bia estava compartilhando comigo que vocês vão fazer ao longo de novembro algumas fases, né?

Eu quero falar a Bia, posso falar a Bia. Ah, a Bia está aqui, desculpa não ver. Bom dia, pessoal. Boa, basicamente a gente teve essa semana fazendo toda a parte da... das spikes e desenho de produto, para que a gente consiga fazer o tratamento desses refluxos, né, então...

Qual que é a ideia aqui é que quando tiver um evento de refluxo, então formalização por algum motivo não aprovou a documentação, não aprovou x coisa a gente vai ouvir esse evento e a IA ela vai conseguir retornar para o cliente, orientar o cliente ali para os que estão com conversa aberta já, né?

explicar para ele que teve alguma pendência e que ele precisa resolver aquela pendência e a IA ela vai ter a capacidade de orientar ele a fazer isso, o cliente pode mandar a documentação ali para a própria IA e ela consegue também incluir essas informações no sistema.

Basicamente, para que a gente não entregue isso só no final de novembro, todos os refluxos, a gente vai fazer isso de maneira faseada. Então, hoje a maior demanda de refluxo é renda, então a gente vai priorizar o refluxo de renda e a gente quer fazer uma entrega a cada semana, enfim, depois eu compartilho o calendário certinho com vocês.

E aí a gente vai entregando. Então, a primeira semana renda, na segunda semana residência, identidade e assim vai, pra que a gente consiga já agregando valor e já atendendo esses refluxos.

Decker, quer comentar sobre o follow-up? Nosso plano era fazer refluxo o mês inteiro em novembro, então a gente estava pensando dessa forma. E é isso, só que a gente acha que tem uma coisa mais importante e que vai trazer mais conversão antes. que é melhorar o follow-up, que é quando o cliente para de conversar e a gente retoma a conversa com ele. A gente já achou uma oportunidade muito boa, que a gente quer fazer tanto na esteira legada quanto na esteira nova, ajuda a reduzir transbordo.

E a gente quer só fazer isso antes, então a gente acha que vai empurrar esse plano do refluxo toda uma semana pra frente, pra encaixar esse do follow-up, né? Então isso vai ajudar bastante a reduzir nosso transbordo pros consultores, a gente acredita...

que é um negócio rápido, que pode trazer mais conversão aqui para a nova cultura e para a velha também, né? Então, é só pra falar que a gente vai passar uma semana pra frente, mas sei lá, provavelmente em novembro vamos entregar várias dessas fases ainda que a Bia comentou.

Entregando o refluxo de renda já vai ajudar muito, que eu acho que é o mais complicado ali do cliente conseguir mandar o documento certo.

Boa. Aí pode passar, Zeno. Ô Bia, você já vai implementar com aquela ideia lá do Open Finance ou isso é pra depois?

Só pra depois, por enquanto, Zeymel. Mas eu vou comentar o follow-up, já, com aquela ideia que vocês deram, de, no momento em que tiver informalização... a gente ficar perto do cliente, então a gente vai ficar mandando mensagem, falando ó, tô acompanhando aqui ainda e tendo interação com ele, não deixar, tipo, um silêncio então o follow-up ele já vai trazer isso também

Boa, aqui é só para vocês terem conhecimento do WhatsApp que ele recebe do Refluxo, então a gente informa que tem uma pendência, a gente coloca o link de resolver pendência que joga para a HUB para ele identificar qual é a pendência e poder resolver por lá.

Mas a gente acrescentou essa frase essa semana embaixo falando, ficou alguma dúvida sobre o que enviar, é só responder essa mensagem que a gente te ajuda por aqui, então, por enquanto, como eu disse... Se ele responder, já transborda direto para o consultor, porque aí ainda não sabe resolver refluxo, mas aí, conseguindo resolver o refluxo, ele já vai tentar tratar ali com o cliente.

Boa? Pode passar.

E aí o use case da semana então, então eu trouxe um cliente que seguiu de ponta a ponta até a assinatura, então vou passar aqui com vocês, ela escolheu a oferta, junto com a Ana, fez todo o processo de documento, o PIX, validar patrimônio, e foi direcionada ali para assinar no site.

No final, só teve um transbordo para o consultor, porque ficou com uma dúvida sobre DUT e aí o consultor esclareceu, tá? Então eu posso pôr aqui na tela... a conversa, vocês puderem dar uma olhada. O nome dela também deu refluxo ou só para mim? Olha, não sei se teve edição aí, viu? Eu não falei porque eu não sei nem falar.

Será que a Iá sabe perguntar se é Vedla com um L ou dois L's? É, acho que sim. Talvez ela tenha corrigido, não sei. Vou compartilhar aqui a tela, tá, Lucas?

Quer que dê um zoom ou tá bom assim pessoal?

Tá bom. Boa. Então, respondeu a mensagem de crédito aprovado, falando que quer seguir o processo com a gente, e aí ela... Ah, aqui eu não tinha nem visto, você já adiantou bastante coisa por aqui, vamos seguir assim. Antes de continuar, vi que o seu carro está quitado. É esse mesmo? Isso. Carro confirmado como quitado, você pediu R\$ 5.000 e ainda tem uma mensagem liberada para você chegar até R\$ 6.000. Ó, fiz até o céu. Prefere seguir com R\$ 5.000 ou aproveitar esse valor?

Nesse simulacro de 5 mil fica por conta, então ele faz o processo aqui dando as ofertas e aí segue com a proposta aqui de 6 mil. E aí perguntou se o empréstimo pode antecipar, bastante clientes perguntam isso, né, e aí ela afirma que sim. E aí pergunta se pode seguir. Fecha a proposta de 6.000 e pede a parte já de patrimônio.

O cliente confirmou o patrimônio e... Cadê? Ah, tá bom, daí já segue para a chave PIX, então pede confirmação de PIX, a cliente informa, a chave é aleatória. faz a validação e aí já pede a parte de documentoscopia, o documento de identidade. O cliente manda, no paralelo já valida a chave fixa.

E aí fala do documento que precisa mandar um novo documento né pede para mandar o print. Cliente manda, CNH, e aí confirma que tá tudo certinho. E aí ela fala, a parte de documento ficou encaminhada por aqui, pode seguir pela tela de contratação para continuar as próximas etapas.

E aqui ela pergunta, ela perguntou essa, ela falou não consigo ver a tela daqui, se for a tela de contratação é por aí mesmo, pode seguir a orientação que aparece nela e se travar em alguma parte me manda o que aparecer que eu te ajudo. E aí sua proposta foi aprovada tem tem débitos no carro e ele saindo do próprio crédito então você não tira nada do bolso né então explica a parte de débitos

E aí a cliente tira algumas dúvidas, né, se tiver tudo certo eu vou pedir a emissão do contrato. A proposta no contrato agora na hora da assinatura está dizendo que... eu vou receber 4 mil pagamento da dívida está em 1907 eu vou receber esse valor que você descreveu e aí a tira dúvidas aqui ela ela explica que é o que está no contrato né sobre o

é que recebe a gente aqui tá esse valor é e aí rapidinho tá o deck a gente sempre vê essa mensagem eu acho uma mensagem ruim A cliente pergunta uma coisa e ela responde, vale o que está no contrato, isso é intencional?

Eu acho que é... É, a gente deve ter alguma instrução, tipo, pra ela não alucinar falando que vale o que tá no contrato, assim. A gente pode verificar, eu não tenho certeza se é alguma coisa. É a lógica vulcana né, porque se perguntam o que está claro no contrato. É que, não sei, não sei, a gente vai olhar aqui. A gente fala assim ó, eu li no contrato, blá blá blá, é verdade isso?

Aí a resposta é, sim, vale o que está no contrato, porra, obrigado, né? Xali! Ah, mas a mensagem de baixo foi boa, né, porque as pessoas não têm tido a mensagem de... Isso, não, depois tá ok, depois ela elabora e explica, mas a primeira mensagem é um negócio meio reativo, né?

assim, cala a boca, é o que está no contrato mesmo, pô. Quase não sabe ler, né? É, você lê o que está perguntando, idiota, quase isso, bom, eu interpretei assim essa mensagem tá, a parte de baixo tá beleza, que você explica, né, o que acontece. Eu concordo, mas a cliente gostou do atendimento, viu?

Não, tá tudo bem, tá, pode ser um preciosismo meu, mas é que ela... Toda semana aparece essa mensagem, me chamou a atenção. Eu concordo. Boa. Tati, Tati, deixa eu só pegar dois pontos assim, mas volta naquela parte ali do... Volta um pouquinho aí, eu te digo quando parar.

Volta mais, pode voltar, pode voltar. É, nesse essa, que ela perguntou e aí a gente deu uma resposta ruim, é que os clientes eles fazem um tipo um... Tô me referindo a essa mensagem, né? Quando você faz lá no WhatsApp, você manda uma mensagem e responde ela.

ou a gente não entende isso, ele só chegou essa, então talvez a gente podia... não sei se é possível linkar as duas mensagens, e queria pegar um outro ponto ali do PIX, no PIX dá o nome da cliente, né, tipo, formalização precisa verificar isso, ou será que a gente consegue reaproveitar?

Sempre o que vem na confirmação do PIX. Falta um pouquinho ali, Tati.

A gente checa em política o nome, não é do PIX que a gente usa pra confrontar, mas é... É um... consulta, a gente tem uma checagem de anti-fraude que bate se o nome tá correto. Mas formalização não checa isso na mão, né? Tipo, é cem por cento automático já, né? Se degreizou, né? Eu acho que eles dão um double check ou pelo menos devem olhar os faróis ali no PDF do Crivo, eu imagino.

Mas um ponto que eu achei interessante aqui, só comentar, como o PIX demora um pouquinho para processar, eu achei legal a Ana já pedir outra coisa. E não ficar travado esperando a volta do resultado do Pix pra tocar o barco Achei isso bem legal Chegamos lá! Isso aí é proposital, tá? Isso aí é a ideia do Vitor aí de...

mais fluido pra conversa. Ficou bem bacana, galera. Parabéns aí. Sim. Aí aqui ela confirma a assinatura e beleza, confirma que tá tudo certo se precisar de algo me avisa. fala que tá em análise de liberação, e aí é só acompanhar a liberação, se aparecer qualquer pendência pode me chamar. E aí aqui ela confirma que teve o pagamento, né?

Ah, isso foi no dia 5 às 13 horas. Aí depois abre uma outra conversa aqui. Não teve um transbordo. Não teve transbordo. Ah, teve sim. Aí no dia 5, eu não sei porque que muda a mensagem, tá Decker? Mas enfim, abre uma nova janela. fala, me tira uma dúvida sobre se o débito do Detra foi pago e aí ele fala em breve o consultor vai atender porque ela não sabe responder essa pergunta, né?

E aí eu pergunto o que é DUTE, daí o consultor entra aqui, né, então fala DUTE é o documento do veículo, fala sobre a parte do, você, ele pergunta, comprovar qual o pagamento, daí ele falou da questão do documento do carro. o valor do débito do documento do carro, aí o conselho pergunta se recebeu o valor, ela fala que sim, manda até aqui a comprovação e fala, daí ele orienta a entrar em contato em outro canal para, se não tiver recebido o comprovante de pagamento.

E é isso. Aí como posso fazer uma avaliação para atendimento, aí aquela parte que eu falei, desculpa Decker, aí falo agradeço pelo atendimento, muito eficaz, rápido e cortês. Essa é uma coisa que a gente tem que pensar, acho que até mais estrutural. O que que acontece? Isso acontece na legada, na nova, e é uma coisa que a gente tem que pensar. Porque a última mensagem dos consultores, esquece a. É tipo, ah, você tem que atualizar o DUT, tá?

Então a gente deixa isso pra quando o contrato ali é assinado. Os consultores já faziam assim e a gente replicou esse processo. Quando a gente fala disso, a venda foi feita e a gente fecha a conversa. E os consultores também fecham a conversa. Quando o cliente, tipo, ué, Dutty, o que é isso? Ele abre uma nova conversa.

Nesse caso, quem está atendendo é o consultor de transbordo, o consultor do time comercial. A gente poderia fazer a Ana lidar com essa explicação extra, ou isso devia ser o primeiro passo do time de gestão de clientes, do time de gestão de... portfólio pra fazer a transição pra esse pós-venda, assim. Eu não sei qual que é a melhor a melhor saída aqui, tá? Eu tento achar que a Ana deveria resolver porque tipo ainda faz parte daquela venda ali, né?

mas mas não sei bom acho que é um ponto para olhar como é que tá isso na régua de on-boarding também né se chegar para o cliente mas é o mesmo número Ela respondeu no número que ela estava falando com a Ana, que é o número de vendas, né? Sim. Para fazer o... Eu acho que são dúvidas de CX, para mim deveria ser atendido por CX.

Pode ser que a Ana pode resolver, porque ela consegue explicar ainda, tá no fechamento da venda, mas... Mas imagina assim, a Ana falou pra ela, ah, teu contrato tá pronto, você tem que atualizar o DUT, uma hora da tarde. A gente vai mandar do mesmo número, né?

DUT? O que que é isso? E aí, tipo, teria que ser CX entrando no mesmo número a partir daí. Talvez, né, quer dizer, só já melhorar essa mensagem final. Tipo, não fala Dutty, tentar explicar melhor Dutty, não sei. Vai gerar reação do cliente, tipo, acho que independente da mensagem a gente tem que ou transicionar para CX ou fazer... Então, porque assim ó, essa cliente reagiu porque ela falou quero saber do débito, se foi pago e de Dutty, tudo bem.

Essa aqui até a dúvida do débito, mas se fosse só de... de Dutty, e você tivesse colocado na mensagem, ó, fique tranquilo, tá tudo certo, mas sabe, talvez ele não deixasse a conversa. Eu acho que o termo Dutty não é um termo comum para o público geral. Não, não é.

Mas é que agora, o Zanotto estava falando que semana que vem entra WhatsApp em CX. A gente conseguiria aqui colocar um link para outro número de WhatsApp? Como é que é a transição entre números de WhatsApp? Realmente precisa ser outro número? Eu acho que o ideal seria um atendimento...

end to end no mesmo canal, né? Sim, mas é que não vai, vamos lá, nesse caso a Ia não conseguiu e eu ocupei um consultor. Não, eu não quero ocupar um consultor. Seja porque a IA não consegue ainda, seja porque já... Eu vou ter que continuar falando com esse cliente depois, vai ter outras dúvidas. Você pensou em uma dúvida, mas na verdade vai ter 10 dúvidas, eu não quero responder 10 dúvidas. Posso responder uma, mas...

CX que faz isso. A gente não tem uma feature de takeover em que o humano assume uma conversa a partir de um determinado ponto que poderia ser adaptada para isso?

Não entendi, aonde? CX ou aqui? Pra cá eu tenho certeza que a gente tem o transbordo Então se vier alguma coisa o ser humano consegue puxar Agora o fluxo de passagem de bastão pra CX eu não conheço Eu acho que esse é o ponto. Pode ser que não tenha, tá, Masai? Tem que ver como que é hoje. Talvez seja realmente um número diferente. Porque pode vir que eu acho que até na resposta do consultor, ele encaminha um contato...

É, aquela mensagem é, puta, vontade de se matar, né? Puts, eu tô com uma dúvida pontual. Toma aqui meus canais de atendimento. E, aliás, já bota ouvidoria, arroba acreditas pra resolver esse negócio de jeito certo, né? Que saco, acabou de vender um negócio para mim e você vai me obrigar a ligar num 3064... Não é que é? 4428? Pelo amor de Deus, morri com essa mensagem.

Eu tenho uma reunião agora em sequência com o Zé Donato, vou tocar nesse assunto lá no fórum de AIA e a gente trabalha aí pra como melhorar essa transição. É, mas é o que você falou lá no começo, não é um problema de I.A., é um problema geral de atendimento, é um problema de atendimento, a gente sempre teve esse problema. Ah, os mesmos números, outro número, não quero queimar o número, se eu queimo lá em portfólio porque eu fico ligando para cobrando e depois não consigo vender, é o mesmo problema sempre.

Mas agora, de WhatsApp para WhatsApp, será que eu não posso botar um link e falar assim, putz, que legal, essa dúvida quem vai te atender? Quem vai te responder não é a Ana, é a Rosana, como é que é o nome da pessoa de CX que atende. Clica aqui. Eu já abro outros WhatsApp, tá beleza.

É Ana, Bia e Karol, ABC. É isso mesmo? Não, tô usando. Ah, tá fugecendo, fugecendo. Eu sei que a criatividade é infinita, né, desse povo aí das Factories, né, cada um com a sua criatividade. Em criptografia o pessoal usa Anna e Bob, A e B.

Boa pessoal então acho que assim resumo é a gente tá é endereçando as correções aqui na próxima as melhorias e comissões na semana que vem vamos ver se Melhora ali as conversões daqueles grupos, mas o IK externo é um que vale um Deep Dive e a gente vai puxar na semana que vem, tá? E aí, Becker, só pondo uma cerejinha no bolo. Em relação às mensagens do agente, a gente acho que tem que se preocupar com a quantidade de mensagens em relação ao custo, né?

Não sei como é que tá isso. com a meta, né, que os custos aumentaram, então, pelo que eu entendi, o custo vai ser segurado até o começo do ano que vem, né, não sei se é isso mesmo, tem que confirmar. para não dar um boom de gasto. Antes era 1 a cada 24 horas de contato, agora é mitade, né? A gente pode tirar talvez as quebras de mensagem, fazer mensagens maiores. É, acho que já é bom começar uma revisão. Mas tem uma oportunidade de custo bem maior, que é baixar ou usar um modelo um pouco pior de assim.

é uma oportunidade de custo que vai trazer mais resultado. Mas, sim, é um bom ponto. A gente precisa olhar.

Oi Tati, eu tô preocupado com o negócio da vistoria, viu? Eu vi a mensagem aqui, mas eu darei um check ou check nesse negócio. Tá estranho. Tá bom. Vou colocar aqui ó. E é crítico, assim, se a gente tiver fazendo cagada em vistoria, é fraude, a gente vai tomar porrada depois lá no portfólio, então eu daria uma boa atenção pra isso. Tá bom, eu volto com ela.

Fechado, pessoal. Obrigada aí. Boa sexta. Valeu, tchau, tchau. Valeu, tchau, tchau.

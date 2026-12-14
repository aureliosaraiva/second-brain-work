---
title: Reunião de Alinhamento - Modernização Auto-Equity ‣
date: 2026-07-07
datetime_madrid: "2026-07-07 16:04"
datetime_brt: "2026-07-07 11:04"
source: notion-meeting-notes
notion_page_id: 396ed3be185b80cd83d9cb5b6747d55c
notion_url: "https://app.notion.com/p/396ed3be185b80cd83d9cb5b6747d55c"
series: Checkpoint Modernização
type: Alinhamento
language: PT
topics: [AutoEquity, Nova esteira, People & Times]
people: []
has_summary: true
has_transcript: true
transcript_words: 3393
raw: _raw/reunioes/2026-07-07_reuniao-de-alinhamento-modernizacao-auto-equity/notion-6747d55c.md
raw_id: reu-2026-07-07-reuniao-de-alinhamento-modernizacao-auto
---

# Reunião de Alinhamento - Modernização Auto-Equity ‣

## Resumo

### Tarefas
- [ ] Mudar horário da reunião recorrente para terça às 9h da manhã a partir da semana que vem
- [ ] Subir volumetria para 10% na semana que vem para testar formalização de fim a fim
- [ ] Resolver refluxos de contrato que ainda causam problemas na formalização
- [ ] Cobrar Renan e Ronaldo sobre questionar dependências do CRIVO e implementar alternativas quando possível
- [ ] Validar estratégia com Lucas e Svebio sobre o progresso da modernização
- [ ] Alinhar com André sobre implementações temporárias fora do CRIVO
- [ ] Definir responsável em dados para construir dashboards de monitoramento
- [ ] Puxar Thiago (dados) para ajudar com painéis de controle
- [ ] Compartilhar trabalho de reclassificação do ecossistema de aplicações
### Progresso
- **Elegibilidade e vistoria**: Implementação quase pronta, teve problema com Auto Vist que foi corrigido durante a noite, política em shadow mode aguardando aprovação
- **Core components**: Time discutindo mudanças na elegibilidade após deploy
- **Time de orquestração**: Reforçado com mais pessoas, incluindo Cautys
- **Horário da reunião**: Definido para terças às 9h para acomodar treinos para meia maratona em outubro
- **Reclassificação de aplicações**: Trabalho em andamento para depreciar aplicações sem tráfego (algumas há 4-6 anos sem atualização) e reduzir ecossistema pós-modernização
- **First Principles**: Exercício refinado para dimensionar times baseado na complexidade de domínios, usando quantidade de projetos GitHub como proxy
- **Monitoramento**: Marcelinho e Renato trabalhando em melhorias
- **Integração FUND**: Sérgio envolvendo FUND para Canastro
### Bloqueios
- **Gargalos externos ao time**: Políticas de CRIVO e implementação no portal de operações são os principais riscos
- **Recursos limitados**: Duas pessoas no portal de operações e duas júniores parecem insuficientes para o desafio
- **Prazo do CRIVO**: TransUnion leva 15 dias para implementar driver, causando atrasos
- **Dependência de dados**: Time de dados não está suficientemente envolvido no processo de modernização, falta clareza sobre responsável por dashboards
- **Urgência Q3**: Já 8% do Q3 consumido, precisa começar a aumentar volumetria na semana que vem
- **Criticidade do produto**: Auto-equity é o produto que paga as contas da Creditas, necessário ser muito seguro nas mudanças
- **Refluxos de contrato**: Ainda existem situações da política de contrato causando refluxo que não foram atacadas
### Estratégia Discutida
- **Reduzir dependência do CRIVO**: Para casos como débitos veiculares, implementar diretamente via API do Azapeio com regras fixas, criando stub para apontar ao CRIVO depois se necessário
- **Aumento gradual de volumetria**: Meta de 10% para validar, depois aumentar para 70-80% com segurança para evitar rollback
- **Alinhamento com liderança**: Garantir que Lucas e Svebio continuem apoiando o processo
### Contexto Adicional
- Incidente com WhatsApp coincidiu com derrubada de aplicações antigas sem tráfego, possível correlação sendo investigada
- Corrida de revezamento de maratona marcada para 20 de agosto com Zanon e Rafael

## Transcrição

Aproveita e eu também.
Sendo o robôzinho lá, sabe, que derruba as aplicações de...
o caos pega fogo? é estava te compondo algum? estou te compondo vários aqui
Nossa, tem umas aplicações aqui que não tem tráfego nenhum, há algum tempo... Ah, tá, tipo... É, não tô aplicando aplicação de tráfego...
Mas tem várias aplicações aqui com, cara, sem tráfego, com codebase, a última atualização foi há 4 anos atrás, tem aplicação que foi há 6 anos atrás que está rodando ainda.
Uma coisa sem tráfego, há seis anos rodando, eu acho muito pouco provável que ainda esteja funcional porque tanta coisa ao redor muda em seis anos... Não funciona. Ela pode estar funcionando no sentido, não que ela esteja fazendo o que se propôs a fazer, mas que as coisas ao redor não precisem mais daquilo ou precisem de uma ou de outra maneira. e se alguma coisa parada funcionando durante seis anos nunca não ter tido nenhum nada que quebrou ao redor dela é muito estranho
primeiro, né? Aí eu derrubei várias aqui, inclusive de comunicação, umas aplicações chat API, umas aplicações antigas lá que... e nem sei o que foi criado, assim, tinha uma pessoa só que comitou num projeto e aí... Aí, 10 minutos depois, começaram a reclamar de problema de comunicação.
A princípio parece que não tem nada, mas é assim, ocorreu um incidente lá na Tuílha relacionado a WhatsApp com problema de comunicação no mesmo momento que eu estou derrubando algumas aplicações. Aí começa as teorias aí da sincronizidade, né? É. Bom, tem duas hipóteses. Ou foi uma grande coincidência, ou essa explicação...
Tem que ver aí a correlação ou causa, né?
Então, bora lá. Faz tempo que a gente não fala aqui. Eu tava com o pessoal de... Você não quer mudar o horário do...
originalmente não era mais cedo
É... não sei, você prefere as nove da manhã?
eu tô sempre praticamente livre, né? Então, se conseguir alguma coisa nesse horário, mas também pode ser depois do meio-dia também, né? eu vou eu vou botar da semana que vem para as 9 eu tô vendo aqui
Então, esse e os próximos. Eu tô vendo aqui que eu tô com a terça às nove da manhã magicamente livres. Eu acho que já dá pra ficar mais tranquilo.
Então, já tá mudado a partir da semana que vem. Oito e meia pra mim, às vezes eu perco. Assim, oito, oito e meia, pra mim, é ok também. Como eu tenho essa rotina, aí quase tudo começa às nove. Às vezes eu acordo sem nem perceber que hoje é terça-feira e falo, não, vai começar às nove. Daí a hora que eu, ih, pode ser um negócio às oito e meia da manhã. Então eu prefiro evitar, mas...
Mas, pois é, é culpa minha, eu tenho que me adaptar às variações de rotina. Então, vou deixar as nove, que eu acho que fica... Também me, eu tô agora voltando a treinar pra, esses dias não, porque eu tô meio ruim aqui, eu tô me preservando um pouquinho, eu tenho uma meia maratona marcada pra outubro.
Então eu tenho que voltar a ter o volume de corridas que eu fazia dois anos atrás, assim, eu corria 35km por semana, né? E desde que eu vim para a Creditas eu não consegui mais retomar porque eu sempre acabo quebrando no imperson e eu também estou indo com mais frequência visitar meu pai.
E aí eu quebro a rotina, e eu vou tentar voltar, aproveitar agora que também a gente não vai ter imperson até setembro, né? Então, tentar pegar esses meses aí e aí, assim, às vezes eu acabo terminando a corrida mais longa lá pelas oito e meia, dá tempo de chegar em casa tomar um banho, e começava nas nove, né?
Mas se eu tiver alguma coisa marcada antes, eu já não consigo fazer a corrida Então eu também tô tentando reservar esse comecinho da... Não, tá tudo de boa
Mas enfim, então 9 horas é o nosso laboratório, a gente... É, vai correr em agosto também, tá?
Sim, em agosto dia 20, que é o revisamento de maratona.
é só correr com o sérgio aaaah é prepara, prepara, é só correr com o sérgio no offside
E, rapaz, será que o off-site, se bem que domingo não vai estar... Não, vai ser agora domingo, vai ser agora em segunda e terça. Mudou o dia. É, não, eu sei, mas, assim, a gente não vai ter final de semana, né, lá. Então não vai coincidir com a coisa, porque eu tenho uma...
Você falou, eu não liguei uma coisa com a outra, que eu, o Zanon, mas acho que o Raphael também, a gente tem uma corrida de revisamento, uma maratona de revisamento. É no dia 20 de agosto, cada um vai correr 10 quilômetros, e aí são 4 na equipe, né? E aí quando você falou final de agosto, eu me lembrei dessa daqui, mas por que o Aurélio está sabendo dessa? Eu não lembrava se você estava também, de repente.
Você já tá por aqui Não, não sei não, faz tempo que eu passo do corredor Você é a 4ª pessoa da equipe Você usa no Rafael para quem é então eu tava comentando agora eu tava com o pessoal ali na né
falando ali sobre core components, né? Sobre agora as mudanças na elegibilidade que a gente vai fazer a partir do que a gente colocou no ar ontem. hoje na verdade, ontem não foi porque a gente descobriu lá um problema lá com a auto vist que eles corrigiram a noite e tinha uma política lá que eles botaram em shadow mode pra olhar que agora eles devem dar ok e a gente já está pronto pra subir tudo que...
que faltava lá para a vistoria.
E aí a gente estava discutindo as mudanças que a gente precisa fazer.
E a minha preocupação agora tá em dois lugares, na verdade, até... Seguindo na linha lá da sua preocupação também, eu vi que o Lucas, você comentou com ele, ele puxou um papo, achei excelente porque aí a gente já coloca... uma série de outras coisas ali na discussão. O meu entendimento é que agora, assim, a gente... o nosso...
O nosso principal objetivo é atender o máximo ali da formalização que a gente conseguir sem descartar a LIDE. E para isso, me parece que a última coisa que está faltando é alguns refluxos causados pela política de contrato.
Eu esperava que a gente tivesse já atacado toda a formalização e parece que tem algumas coisinhas ali da política de contrato que causa refluxo que eles ainda não tinham olhado e eles estão olhando agora.
mas aí aí então assim qual que é a minha meu ponto de vista agora que a gente vai ter que os nossos principais gargalos fora do time dentro do time a gente a gente consegue se reorganizar e discutir, mas fora do time vão estar em políticas de crivo e na implementação que a gente precisar fazer...
em portal de operações.
Então, agora assim, o que eu tava provocando, pessoal, a gente juntou mais gente ali no time de orquestração e implantação, né, a gente veio aqui juntou todo mundo, trouxe a Cautys pra lá. Agora, eles estavam falando que agora com o time grande vai dar para paralisar algumas coisas, mas eu estava me provocando se essa é a melhor configuração para a gente atender esses gargalos que eu estava comentando. Primeiro a gente precisa validar se são esses mesmos os gargalos que a gente precisa atacar.
E se essa configuração que a gente tá é ideal, porque agora o que a gente do lado de dentro pode fazer? organizar, como a gente desdobra o trabalho para diferentes equipes, para diferentes focos e vai tendo foco nas coisas certas. Eu acho que com duas pessoas em um portal de operações e duas pessoas júniores é muito pouco para o desafio que a gente tem implementar.
mas é um ponto que eu queria validar com vocês. E aí, o que a gente poderia fazer para tentar para tentar garantir ali que coisas como os 15 dias da TransUnion para implementar um driver não entrem no nosso caminho. Esse é o tipo de coisa que me dá mais preocupação com possíveis atrasos. É mais em políticas e crivo, né? E transônio.
Ok, é desejável estar lá, mas poderia não estar. Por exemplo, ontem a gente estava tendo uma reunião sobre débitos, né, débitos veiculares. E aí a gente estava colocando uma política para retornar os débitos veiculares. Aí, caramba, só que aí tava tudo perdido lá, como que a política vai retornar, nos dados que vai retornar, até porque a gente ia misturar um pouco as coisas. Decisão com coleta de dados.
Esse é um cenário, por exemplo, que a gente não precisa de acrílico. A gente consegue bater diretamente na IPA de Azapeio e aplicar as regras que a gente tem. As regras são fixas, sabe? São boletos vencidos, boletos vencidos há mais de nove dias, que vão vencer daqui a nove dias.
Dá pra gente fazer, sabe? Então, tem vários caminhos aqui que a gente pode fazer pra encurtar, né? para tirar a nossa dependência do CRIVO. E depois, se for o caso de... se alguma coisa que está no nosso... eu concordo com você, se alguma coisa que está no nosso alcance fazer e a gente pode deixar o STUB lá pronto para apontar para o CRIVO quando o CRIVO fizer?
A gente ganhou velocidade na implementação, no teste, na entrega. Sim, se a gente achar que faz sentido botar no clipe de volta, beleza.
uma boa diretriz também pra eu passar e cobrar ali do Renan e do Ronaldo, que se a gente tá fazendo essas perguntas. E assim, não é porque sempre foi assim que precisa continuar sendo. Ele tem que questionar essas coisas, e aí eu tenho um bom trânsito ali com o André Eu também posso costurar essas coisas com ele também, se a gente for fazer alguma coisa por fora
Temporalmente...
se deveria estar lá, eles sempre vão querer colocar dentro do motor, sempre, eles nunca vão dizer isso não precisa não, eu nunca vi, eu nunca vi, eu até hoje acredito, eles falarem assim não, isso não precisa, pode fazer o código mesmo
Não, mas acho que se a gente tiver uma... se a gente conseguir demonstrar que a gente tem isso bem isolado e que a gente consegue com pouco esforço chavear para o, entre aspas. no lugar certo, independente de qual seja o lugar certo. Eu também concordo que não é tudo que deveria estar no crivo, né? Quando a minha primeira interação com... as minhas primeiras interações com o pessoal de motores ali, que lida com a Transúnia...
Eu tive a impressão que eles, tipo, bom, na verdade, acho que eu ouvi isso quase que ipsis literis, né, que quase tudo poderia rodar, daquele jeito, poderia rodar dentro do motor do escrivo. eu fiquei um pouco chocado com essa com essa afirmação é tipo inclusive a quando a gente estava começando eu estava começando a puxar esse
Esse assunto de orquestração, de jornada e tal, eles vieram e falaram Por que o Crio é um orquestrador? Por que a gente não faz a orquestração no Crio? Essa foi um argumento que eu tive que rebater lá atrás, antes da gente... Sim, essa aí sim, eu escutei muito essa aí.
Mas é, mas beleza, eu acho que eu consigo usar da diplomacia e alinhar essas coisas, né? E aí agora...
A gente tava fechando agora, eu dei uma cutucada neles também, porque é questão de datas, né? É que agora a gente já tá a 8% do Q3. Eu entendo que o time estava focado em acertar essas últimas coisas da última entrega que escorregaram, mas a gente tem que colocar essas datas, essas tarefas que a gente tem agora...
Não dá para dizer essa semana, porque essa semana vai até praticamente amanhã, né? Mas a gente deveria começar a semana que vem com... Bom, sexta-feira a gente trabalha. A gente deveria começar a semana que vem já com alguns alvos ali.
de volumetrias, né? Porque... Tipo...
Cara, a hora que a gente colocar 10, 20% a gente vai encontrar problemas, com toda certeza, sabe, e a gente precisa resolver, né, e a gente precisa estar muito seguro com relação a gente virar, por exemplo, 80%, 70%. A gente está falando que auto-equity é o que paga as contas das creditas, não é outros produtos, é auto-equity. O benefício não paga a conta.
Seguros não pagam a conta, home não paga a conta, cara, é a Autoect que paga. Então, a gente tá mexendo, por exemplo, cara, no principal pilar da criatividade. Então, a gente precisa garantir que a gente consiga antecipar essas robometrias e consiga resolver os problemas.
Porque senão a gente não consegue seguir seguro e fazer a mudança da chave. Agora, se a gente puder migrar de 70% e a convenção começou a cair, cara, é rollback, né? até resolver, então aí a gente corre de ficar um bom tempo aí até ajustar o processo inteiro então esse é o ponto crítico da onde a gente tá mexendo, né? é, eu...
Na minha concepção, o que falta para a gente começar a quebrar essa essa barreira do aumento da porcentagem e ter esse ciclo antecipado É justamente essa questão agora que me trouxeram dos refluxos de contrato, que eu não sei assim... de cabeça todas as situações que são, mas eu entendo que se pelo menos a formalização dentro do portal de operações, o ferramental para atuar de fim a fim
A gente já deveria ser capaz de, sei lá, de descartar muito menos do que a gente descarta e subir essa porcentagem para uns 10%. Pelo menos, para eu testar. Esse é o meu objetivo número um. É o que eu vou começar a cobrar eles e bater diariamente aqui com... É, já tenho feito, mas eu...
Então, eu queria validar com você a estratégia, para a gente, de repente, dar uma última, uma repassada com eles ali e a gente também comunicar. reforçar ali com o Lucas, com o Svebio, do que a gente tá fazendo e, tipo, garantir que eles continuam comprados nisso que a gente tá fazendo, né? Porque...
Sei lá, em algum momento eles vão ter que abrir mão de alguma coisa pra gente poder validar a hipótese, pra gente testar em produção, então... O que a gente não pode agora também é deixar que eles percam a confiança no processo que a gente tá... implementando a gente vai precisar na verdade do apoio deles pra e aí é dados e motores dados alguém estava acho que a tática falando que senti que não tinha uma
O responsável é o Claro, do lado de lá. Ela veio na pessoa da Dani ali, mas enfim, parece que o sentimento é que eles não estavam tão envolvidos no processo de modernização da arquitetura. que a gente tava meio que indo pra uma reunião com eles Palavras da Tati, eles falam um monte de coisa que a gente não entende
Aí tem que achar quem que é a pessoa a fazer responsável por analisar os dados que estão disponíveis no link e construir o dashboard. E aí fica nesse jogo de purro e purro aí de quem que é responsável. É um problema de dados como um todo. Porque é outra coisa que me trouxeram aqui a atenção e também, é verdade, a gente pode ter tudo, mas se não tiver o painel de controle pra alguém de negócio pilotar...
Não vai, não vai, vai migrar, botar, fazer o relógio, isso fica tranquilo.
Pois é, só preciso ver aqui uma demanda de uma maneira mais clara, tipo, a gente precisa disso e para eu poder jogar para ele. Eu não sei o quanto isso já tá pegando pra gente, mas foi uma coisa que a Tati levantou ali e ficou com a pulga atrás da orelha. Aí eu puxo o Thiago e falo, Thiago...
Dados, já foi a razão pela qual a gente não conseguiu fazer o Tiger Team no ano passado. Ajuda aí!
É como é, vamos ter que puxar...
tá bom qualquer coisa alguma coisa que você que eu possa fazer para facilitar a sua vida Alguma orientação, alguma...
Deixei o Marcelinho e o Renato resolvendo algumas coisas ali em si, envolvendo um pouco na monitorização ali.
E aí eu tô olhando pra algumas coisas na área da FUND, o Sérgio acabou envolvendo a FUND pra Canastro, pra ver algumas coisas de integração. E eu estou olhando também sobre reclassificação do ecossistema, de tudo o inventário, de tudo o que existe aqui, e organizando para o domínio.
para a gente ter visibilidade, né? Inclusive, estou tentando reclassificar, né? Todas as aplicações, tudo o que deveria ser considerado depreciado. E tudo o que a gente deveria manter para a gente ter visibilidade, olha, com as modernizações tanto de seguro quanto de autoact, a gente deveria ter uma redução de tantos por cento no nosso ecossistema também.
Sim, e olha só que coincidência boa, eu estava fazendo exatamente a mesma coisa, mas dentro do exercício de First Principles, de desenhar a estrutura que a gente precisa, E eu até nem ia fazer muita mudança na minha visão de 2026 Eu fiz ajustes, depois de conversar um pouco com o Jean, ele me deu um toque e eu falei que ele tem razão
Você deveria colocar a questão dos First Principles de maneira mais... E eu vim, nas semanas anteriores, refinando o meu exercício de First Principles e um dos pontos que eu fiz, que não colou tanto ali com o Ricardo e tal... é que a gente deveria fazer esse exercício tendo em vista a complexidade de cada um dos domínios. Então, assim, eu não posso colocar, sei lá, digamos que a gente tenha ali core components virem um time no final das contas. Eu não posso deixar duas pessoas com esse domínio de core components.
3 ou 4, para a gente garantir uma robustez e uma continuidade. Então, aí ele fala, não, mas a percepção com o I.A. a gente vai poder ver muitos mais... contextos, então essa complexidade não tem um efeito tão... Eu tenho que ir atrás quanto a isso, acho que assim, a gente ainda vai precisar organizar ao redor de contextos e os contextos têm mais complexos.
menos complexos, mais críticos e menos críticos.
e não tem documentação, e o código não é documentação completa. O que eu fiz, eu peguei uma listagem de todos os projetos do GitHub pedir para o Claudio fazer uma pré-classificação ali com base na nossa estrutura de tribos, etc, etc. E aí meio que sair com o primeiro rascunho de um proxy de complexidade, que era justamente a quantidade de projetos.
para poder começar a fazer esse exercício. Então, isso que você está fazendo, fala em dois sentidos com o que eu estou fazendo. Primeiro que... Depois da modernização a gente vai ter outra realidade, a gente vai precisar ter outro tamanho de times e aí eu estava tentando estimar isso também do ponto de vista de princípios.
E segundo que a gente, hoje, tem uma complexidade grande de Cateleó por conta do legado e etc. Então, cara, se você tiver alguma coisa que você estiver trabalhando e quiser compartilhar comigo, vai me ajudar bastante também.
Porque é o que acontece, tem tudo que a gente vai matar com a modernização, mas também tem tudo aquilo que é... que a gente também deveria matar, mas a gente não tá priorizando ainda e aí eu tô tentando também chegar nesse nível aí de tentar, cara, o que que é o...
é o que de todas as 500 aplicações aqui tudo que é realmente ligado independente se eu vou mexer na hora agora esse ano assim se ela deveria existir para mim eu tô marcando cara isso não deveria existir é coisa como diria o ilan musk né ó A pior otimização é a otimização feita em algo que não precisaria ter sido construído.
Fechou, precisou ir ali pra... Valeu, cara. Tchau, tchau. Valeu, Moacir.

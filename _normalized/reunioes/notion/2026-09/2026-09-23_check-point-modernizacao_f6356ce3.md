---
title: Check point Modernização
date: 2026-09-23
datetime_madrid: "2026-09-23 14:32"
datetime_brt: "2026-09-23 09:32"
source: notion-meeting-notes
notion_page_id: 3e4ed3be185b81b8ae71f039f6356ce3
notion_url: "https://app.notion.com/p/3e4ed3be185b81b8ae71f039f6356ce3"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4706
raw: _raw/reunioes/2026-09-23_check-point-modernizacao/notion-f6356ce3.md
raw_id: reu-2026-09-23-check-point-modernizacao-3
---

# Check point Modernização

## Resumo

### Tarefas
- [ ] Ronaldo adicionar invites para a Dima
- [ ] Conversar com Renato e Henrique para entender evolução do Discovery de Contracts sobre integração com Oxx
- [ ] Entender como ficou o combinado sobre registro em cartório (BU vs BSP)
- [ ] Levantar com Felipe L o mapeamento do lead form de home e ponto de transbordo para esteira nova
- [ ] Definir recorte e escopo para entrega em Q4
### Progresso
- **Mapeamento da esteira atual de Home Equity concluído**
	- Desenho mostra componentes existentes que podem ser reaproveitados de Auto Equity
	- Identificados componentes que precisam de customização vs criação do zero
	- Análise de ordem de grandeza do que precisa ser desenvolvido
- **Proposta de escopo para Q4 definida**
	- Foco na jornada de experiência do cliente (front-end)
	- Meta: ir até documentos de laudo, preparando cliente para vistoria
	- Resolução da dor de tempo de proposta (atualmente 5-10 minutos, cliente dropa da experiência)
- **Componentes já disponíveis identificados**
	- Coletor de documento, OTP, biometria, dados bancários já existem
	- Possível criar jornada completa em stage sem grandes alterações
	- Leadform, loading, execução de políticas, autorização Bacen já funcionam
### Bloqueios
- **Renda familiar precisa ser revista**
	- Auto Equity tem solução parcial ("puxadinho"), não é 100%
	- Necessário unificar cálculo de renda entre Auto e Home
	- Discussão sobre reutilizar validação de renda entre produtos
- **Complexidade de back-office**
	- Muitas tarefas para criar em pouco tempo
	- Risco de copiar exatamente como está (30+ tarefas)
	- Necessário evitar criar "nanotarefas" muito granulares
- **Integração com Oxx e Contracts**
	- Integração com Oxx retorna número CCI antes da assinatura
	- Assinatura de Home usa certificado digital
	- Decisão: não mexer em BSP/Contracts no início da modernização
	- Manter fluxo atual mesmo que manual no curto prazo
- **Minuta e cláusulas de contrato**
	- Cartórios pedem cláusulas específicas inseridas manualmente
	- Risco de contratos com cláusulas faltantes (precedente em consignado)
	- Ideal: automatizar via templates e Click Sign
	- Proposta: manter processo atual inicialmente
- **Pasta de documentos complexa**
	- Checklist de documentos varia por perfil
	- Pedidos de isenção e idas/vindas com jurídico
	- Comercial e Inteligência Operacional precisam pegar documentos e validar
- **Processos espalhados em múltiplos sistemas**
	- Dados espalhados em vários lugares dificulta automatização
	- Alguns processos no Pacify sem sistema estruturado
	- Geração de certidões está no Make, acoplado ao Home Core

## Transcrição

Opa, bom dia.
Tá aqui. E aí, Ronaldo, tudo bom? Não.
E aí, cadê o povo? Eu acho que o Maçã não vem hoje porque ele falou que ia estar fora de manhã. um evento externo, tanto que ele até recusou aqui. Agora a Tati e a Gabi, é uma boa pergunta. Vamos ver se ela tinha alguma outra anência do Tati, não. O Ronaldo, aproveitando, você que vai ficar a parte da frente de home também, né? Sim. Tá. Pedir ajuda aí pra colocar os invites aí pra Dima ir.
Tá, você agora voltou de... Isso, já tô aqui, né, e principalmente agora nesse começo, nessa primeira fase que é a definição do planejamento. Depois eu preciso mostrar para você, eu dei um spoiler ontem no fim do dia para o Maçã, no desenho eu tentei mapear a esteira atual de Home Equity.
E meio que desenhar o que seria uma esteira nova de Home Eco Mostrando, tipo, componentes que a gente já tem Que a gente precisaria, poderia só reaproveitar coisas que a gente já tem que poderiam rodar igual e o que a gente tem que precisar de algum nível de customização, então, sei lá, tela de oferta a gente tem uma pra auto, mas uma exatamente igual à de home, é parecida mas não é igual
o que a gente precisaria de customização e o que a gente precisaria criar do zero porque não existe uma equivalência. Aí a ideia é tentar dar uma ordem de grandeza do que a gente teria para desenvolver e tentar também pensar num recorte.
diferente. Eu diria que minha simplicidade na comparação é praticamente igual. Eu tenho documento, eu tenho política, eu tenho uma tarefa de beckoffice em algum cenário. Eu tenho biometria, tenho dados bancários, tenho contrato. Assim, no final do dia, cara, é tudo a mesma coisa, né? Então, é...
Simplificando bastante, daria pra gente criar uma jornada inteira de home de ponta a ponta com o que a gente tem hoje, sem fazer grandes alterações, tipo, cara, tem o próprio... eu tenho coletor de documento, eu tenho OTP, ou seja, dá pra criar um arquitetura inteira. Vai gerar um contrato? Dá pra colocar em produção? Não, não dá pra botar em produção. Mas eu consigo desenhar hoje uma esteira completa em stage, que segue passo a passo, né?
E vai até o contrato. O mágico ainda precisa de fazer um monte de coisa no caminho. Diferente do The Outback no começo, que a gente, tipo... Ah, vamos lá... É, não tinha documento, não tinha data bancária, não tinha isso, sabe? Foi mais ou menos o exercício que eu fiz, tá? Sei lá, eu comecei do início aqui, Leadform é a criação do lead, então já existe, não vamos mexer, né? Um loading, a gente já tem um loading atual que a gente espera ali, a execução das políticas. A PQ é uma execução de política.
Então, talvez seria adaptar aqui, mas eu até coloquei como fazer A autorização do Bacen é igual, não tem por que mudar Home tem o conceito do AP, que a gente não trouxe pra esteira de auto, mas também é uma chamada de API, não é o fim do mundo. A renda presumida de Home não é exatamente igual à de auto.
tem suas nuances ali, o motor também, a gente tem uma execução, mas é um pouco diferente e geração de propósito também é um pouco diferente, porque a simulação de home, você vai ter... Taxa pré, taxa pós, coisas que não existem em alto, mas não é uma adaptação, não é algo do zero Mas já é calculado em pérsico, né?
já tudo calculado em price, não é nada, é como o price é se acostumar com alguns parâmetros diferentes ali e aí a tela de oferta é a mesma coisa, então sei lá, é taxa pré, é ícone Algumas coisas que a gente colocou muito específicas para alta e tira Depois, OTP já temos, biometria já temos, documento de identidade já temos Aqui eu coloquei fazer, mas é...
Talvez poderia ser até um amarelinho, porque é um documento de matrícula, CND de condomínio e capa de PTU, mas é, na verdade, um envio de documentos. É um envio de documentos, nada mais é do que, talvez, parametrizar o que a gente já tem ali para suportar múltiplos tipos de documentos.
muito diferente, é. Então...
Dados adicionais eu coloquei amarelinho, mas talvez nem precise mudar, poderia ser um verde Eu não sei se a gente vai precisar de algo diferente aqui de dados pessoais Tem algo que a gente não tem hoje, mas dependendo do perfil que a gente começar não precisa nascer Que é participante adicional
Então, se fosse fazer teria que ter aqui algo do tipo. Mas a gente tem participante opcional na estreia de hobby? Tem, durante a experiência tem. Aí a gente pede todos os dados. E aí como é que fica o documento de biometria dessas pessoas? Ou é só os dados que a gente pede? A gente pede o dado e...
Os documentos, se eu não me engano, o documento de identidade, a operação pede via becofice, não tem experiência. Ah, tá. Então nesse caso a gente só tá basicamente, só coletando o dado básico, só pra sinalizar e depois segue via becofice. Exato. E autorização do passeio, então isso também tem a Nesteira...
via autosserviço. Se estão fazendo ou não, já nos diz aí. Ah, tá. Mas a autorização do Bacenha vem como? Vem com um click sign aí, geralmente? Não, é um fluxo. O fluxo como é hoje, tá? A gente coleta os dados, roda a checagem do Bacenha-Alphys pra ver se o dado dá hot.
A gente pega pelo solicitante principal, o dado do cônjuge dele, então pega esse dado, roda o abacem Se ele foi aprovado, é meio que uma pré-aprovação, a gente não aprova ele efetivamente A gente... Manda uma mensagem para o Conge, em que caso ele clique em um link de confirmação, ele está autorizando para a gente Aí sim, a gente chama o BacinAlphys e ele gera a autorização efetivamente
Então, tem esse fluxo que ele só clicou no link do WhatsApp e ele já é aprovado.
E aí teria uma revisão de proposta, que é alguma customização em cima do que já tem, mas tá, é claro, tira a taxa do TETRAN, alguma coisa específica ali, coloca o bloco da garantia como imóvel em vez do veículo, como é hoje. coisas pequenas e hub. Isso é experiência, né? Mas aí, na parte de back-office, aí tem coisas que a gente não tem.
Então, o home ainda deve ter, não sei se o número mudou, mas uns 20% de análise manual de crédito lá no topo do funil. É mais expressivo do que em auto. O papel do comercial é mais relevante, o autosserviço é pequeno em home. Então, tem uma questão de caracterização, considerando que a gente já tem alguma coisa, apesar de estar desenvolvendo. Mas ali, a análise manual de crédito, nada mais é do que uma decisão assistida, se for pensar. É.
É uma decisão assistida com calculadora, com... Isso, é uma decisão assistida, tem que fazer até a linha, né? E aí cai lá pro pessoal, teoricamente é uma tarefa, né? Exato. E aí, aqui embaixo, eu fui colocando amarelinho em tudo que é decisão assistida.
Então, pô, tem uma tarefa que é documentos de laudo, que é o time de I.O. vai lá, se o cliente não manda os documentos aqui em cima, que é bem comum, o time consegue alguns casos pegar por aqui, então eles fazem isso, ou eles validam o documento que o cliente enviou
Então, é uma decisão assistida também. Então, esse é um ponto bastante importante, tá, o Ronaldo e a Tati também, né? Acho que a Tati não vai estar nesse. Homem é a Olly. Estou chateada. Estou querendo me tirar, Aurélio. Não deixa não, meu. Quero fazer homem.
Eu prefiro ele do que estruturação, mas para mim a bagagem é a melhor estruturação. que eu já conheço modernização já conheço então a estruturação vou pegar novos conhecimentos vai ser melhor tá bom É... Cara, a gente tem que separar, não de uma forma tão granular, né, as leituras assistidas, mas... não tão micro, né, terafinha, terafinha.
mas ainda, por exemplo, estruturar essas tarefas macro que você está estruturando aí já, cada uma delas ter uma decisão assistida, mesmo que ela seja manual no back-office, a gente consegue voltar nesse ponto e automatizar aquela tarefa ali, sabe? Eu fico a ponto. O maior problema que eu via, tanto na esteira de autoéctese atual, quanto no home ali, é que tem tanto processo e esses processos se misturam.
você mistura um monte de coisa, né? ou seja, na verdade existem essas etapas mas elas estão misturadas em um monte de contextos que fica complexo de... beleza, agora é só automatizar ela mas não, para automatizar ela tem que mexer em 5 sistemas diferentes aqui porque eu tenho dados espalhados em todo canto metade da tela está em um lugar, metade da tela está no outro
Outra metade tá no Pacify É, esse é um cenário que é um desafio aqui, tem coisas aqui que eu coloquei Principalmente o final aqui, que hoje é Pacify Então assim, nem sistema tem pra nada aqui, né? Qualquer coisa que chegar aqui é asfalto Sim, mas a gente consegue estruturar ela Quando cada uma delas com uma decisão assistida, tudo bem Vai ter ali, sei lá, só as 30 decisões assistidas, né?
com fornecedor externo e eu já tenho o fallback para o consultor e todos os cenários Exato Então, aí aqui eu fui colocando o cenário a, sei lá, o perfil mais simples, o perfil que é isento de vistoria em home, que é o perfil de AVM Na verdade que não é isento, né? A gente faz uma avaliação com o fornecedor ao invés de fazer uma...
avaliação por vídeo ou presencial, né? É uma, só bate uma API e pega o valor da garantia. Então, e aí eu coloquei o cenário que não tem, né? Que tem que fazer a avaliação, que a pessoa solicita para um fornecedor o agendamento ali do... da vistoria e depois avaliam o relatório que a pessoa deu. Tem uns aqui que virou uma caixinha só porque é grande tá? Então esse pasta aqui, depois tinha que dar um deep dive para ver com que quebra isso aqui.
em tarefas e decisões assistidas, porque hoje no Tarefitas, lá que é o tarefador de home, é um monte de tarefa. Aí tem que ver o quanto faz sentido ser um monte de coisa aqui também. E tem alguns processos sistêmicos, então, essa geração de certidões tá no Make Talvez a gente possa querer continuar no Make no curto prazo Mas de qualquer forma ele tá acoplado, escrevendo no Core, por exemplo, no Home Core Teria que levar a parada de escrever no Home Core e escrever em documento só
ou fazer algum ajuste para isso funcionar é, tem que entender o que é que o make faz, né, e o que é que ele tá se funcionando, né e se faz sentido manter no make, se a gente traz pra código já, porque isso é que foi feito... BP e PH pra ser curto prazo, né? Um curto prazo que tá até hoje Tá, então, o PH... PH é... Enraizou, envolve Exato. Não, o PH vindo de tempo embordou aqui, você empordou um monte de coisa que não se der A única coisa que não se der é que tem uma aplicação em Electron rodando Nossa, é...
É esse amigo aqui, ó Então tem uma parte, essa parte pasta, eu acho que é mais complexa, tá? Que é a seguinte aqui, ela tem um checklist de documentos mais chatinho Então assim, é uma tarefa de deção assistida Você fechar a pasta com todos os documentos que precisa Só que é um fluxo mais complicadinho Porque você tem um conflito de documentos que varia de acordo com o perfil Tem pedidos de isenção
e idas e vindas pra recessão e coisas que eles vão se ajustando, então Comercial e Inteligência Operacional tentam pegar esses documentos e... pedir exceção, validação de jurídico, pra fechar essa pasta, tá? Que é ter os documentos completos aqui pra poder seguir pra uma análise jurídica Eu tava na tela tentando clicar aqui e digitar C
Não, o pior é que foi ontem, eu nessa reunião, brotou um negócio e eu só clico, eu tirei o acesso do Chrome às redes locais. Não precisa nem falar que meu Chrome morreu depois disso. Agora eu cancelei, eu nem li o que que era, mas acho que era do Slack. Depois eu acho que atualizo ele aí.
Então... Putz, a Tati chegou aqui e eu tô falando de home, mas... É... Eu fui...
Não, eu ia falar pra gente passar um geralzão da esteira, mas aí pode continuar. Eu tô cheia de coisa aqui pra fazer, daí eu vou fazendo. Então, beleza. E aí, assim, tarefas onde eu mais me preocupo é essa pasta aqui, né? Eu acho que é uma tarefa mais complexa, é jurídico, é uma etapa complexa também.
E, apesar de ser decisão assistida, esse Minuta, eu também entendo que é uma decisão assistida, mas é um negócio que a gente não tem muito hoje. Então, mas é que a Minuta tem um dobro, tá? Parece que foi uma etapa que a gente colocou só pra poder revisar dados de contrato.
Eu acho que de gerar o contrato de fato, né? Então... No final do dia tá fazendo isso, ó Sim, não, não é só isso Uma parte é isso, tá? Acho que isso eu não precisaria ter realmente Mas uma outra parte é... Os cartórios eles pedem cláusulas específicas, e aí tem uma parte que a gente consegue saber sistemicamente e já colocar, de acordo com o que eu falei.
Mas tem uma parte que o pessoal vai lá, meio que na mão, insere na mão aquelas cláusulas E aí entra aqui esse processo Ah tá, valeu. É, eu acho que aí a gente tem que pensar nos templates, né? Daquilo que saiu É Talvez vai ter que ter um conjunto de templates, talvez alguns blocos de variáveis, de clausulas que já são mais esperadas pra gente adicionar. Mas teria que ter algum lugar pro pessoal, ou a gente automatiza tudo.
acho complexo, porque se até hoje não se automatizou, que talvez não seja tão trivial, ou a gente vai ter que ter alguma interface para a pessoa poder manipular essas cláusulas de contrato. Pode ser até, provavelmente o pessoal se inscreveu também Sim, eu acho que isso nunca foi automatizado até porque tá funcionando, tá? Meio assim Mas é...
isso pra mim deveria ser tudo click site, com os blocos em si, e aí sim a gente tem um motor pra decidir qual que é o template que a gente vai usar, aí isso tá do nosso lado pra escolher, porque cara, esse negócio de editar contrato na mão, você já gerou uma série de problemas inclusive inconsignados.
do tipo, a gente... não era ditado a mão, né? mas assim, a gente interrogou um monte de contrato faltando uma cláusula não, sim, eu participei desse pop aí Então, a mesma coisa aqui, cara, se eu deixo isso na mão de alguém, alguém pode esquecer isso, pode gerar um problema, e o título daqui é alto, né? Exato. E as vezes, a gente só descobriu o problema porque ninguém acionou, ninguém quis executar alguma coisa.
mas na hora que tiver o BOC vai ser grande porque aí a gente vai começar a revisar todos os contratos e vai descobrir que vários contratos tem problema de cláusulas né? Exato, então... mas esse é o fluxo que tem hoje, tá? então a gente tem que... pelo menos como a gente automatiza...
Eu acho que vale... se der a gente conseguir começar com isso do jeito que tá hoje, melhor. Eu não mexeria nesse ponto já de cara, né, de termo. Mas, é... É um ponto de atenção para a gente automatizar. Exato. E aí o outro ponto que é novo, que não existe na esteira de alto, é a integração com a OX.
Então, depois que a gente gera uma minuta rascunho, tem uma validação que é feita pelo bancarizador, então tem uma integração sistêmica com eles, que é onde eles devolvem o número do CCI pra gente. antes da assinatura do contrato, então eu preciso entender certinho como ficou a evolução do Discovery Contra, eles avançaram bastante ali, imagino eu durante as minhas férias, eu preciso conversar com
com o Renato e com o Henrique, pra entender um pouco melhor mas eu tinha entendido de início que isso aqui eles entendiam que ficava fora de contracts essa integração com a Oxx. Eles estavam mais focados em conseguir lidar com fluxo de assinatura, porque a assinatura de home é com certificado digital.
Então tem outras coisas. Tem uma parte que eu não sei como é que ficou ali o combinado, porque o registro, ali na sua encartório, hoje é feito pela BU, até onde eu sei, mas eu não sei se seria com o BSP. Talvez a gente tenha que entender aqui, desembolso também, isso aqui é tudo num sistêmico hoje, né? Então, é... e na esteira de alto a gente surfou a linha do...
Contracts e BSP, né? É, mas eu conversei com ele sobre com o Renato, né? O Felipe L e o...
esquece o nome? o Henrique nossa, como não me lembro do nome estou me envelhecendo
E aí, por exemplo, cara, Oxygen não faz parte do PSP, né, tem que estar parado isso, né, inclusive de contracts e tudo mais. Só que eu tava discutindo uma outra possibilidade que era... Quanto a gente menos tiver que mexer em BSP Contract nesse momento, melhor, tá? Eu não tentaria, nesse momento de início de modernização, trazer toda a parte de Contract e esse fluxo inteiro. Na parte da minuta inteira ali em diante, tá? Sim, daqui pra cá, né?
Eu tentaria, cara... como que a gente consegue usar esse fluxo aí com o que a gente tem hoje, tá? Nem que seja, nem que dali em diante seja uma grande tarefa manual de, beleza, finalizar o contrato, finalizar o registro, coisas assim, tipo, uma decisão assistida, sabe? Sim.
O buraco ali é maior, tá? Pra gente ir com o controle. É, então... Provavelmente com o SCD. Eu tava muito tentado... aí numa proposta da gente ir até uma parte da esteira, só que eu tava pensando em até antes, tá?
talvez a gente focar em o que a gente consegue fazer via experiência, né? Então, por exemplo, até dados adicionais, por exemplo. No meu desenho aqui, então, incluir até esses documentos aqui. Que seria o equivalente a gente ir até documentos de laudo
Daria até para adicionar o que a gente tem, eu acabei não colocando aqui, porque de início eu desenhei como se a gente fosse renda presumida, mas daria para colocar o comprovante de renda também. O problema de renda, a gente vai ter que rever isso na nova história de home, tá? Auto, a gente fez um puxadinho ali ainda, ele não é uma decisão...
Não é uma solução 100% ainda, mas a gente precisa ver a questão de home, talvez a gente precise voltar com a questão da renda familiar e de ter um serviço dedicado a calcular toda a estrutura de home. Talvez seja uma articulação do que já foi feito em termos de renda.
mas a gente precisa organizar essa parte de renda agora com um formato mais complexo e a gente precisa criar outras formas de fazer isso, né? Acho que é mais pro back office até, pro front, pro cliente, acho que a gente já tem o que precisa. Isso, é, mas pro back office tá e motor de carro, sabe?
A gente tem que edificar essas coisas porque hoje tem muita distinção. Uma coisa que eu quero ver é, cara, como é que a gente calcula a renda da mesma forma em alto e rombo? Uma coisa é a composição de renda, né? Outra coisa é a forma de cálculo para o mesmo tipo de renda. Nossa, e pra mim faz todo sentido, tá? Mas é um vespeiro.
Não, é um vespeiro, com certeza, sabe? E eu vou aproveitar porque o Sérgio já tinha dado essa deixa há um bom tempo já de que, cara... Por que que a gente calcula diferente em dois produtos? É, e por que que a renda que foi validada em um deveria valer pro outro, né? Por que que eu tô validando renda de novo sem o que já foi validado em outro produto por, sei lá, uma semana?
E aí pode ser que nenhuma valida de X e nenhuma valida de Y Não faz muito sentido É... Então, tanto que eu coloquei aqui, ó Uma caixinha de validação de renda, é amarelinho Porque pra mim é uma decisão assistida Mas a gente tem a evolução dela, tá? Eu não tinha colocado o verdinho Então, na minha proposta aqui, acho que o que seria mais factível pra gente mirar em Q4
até com capacidade razoável de pessoas, vamos colocar uma escola de samba, era talvez focar nessa jornada de experiência, que é o que a gente vai hoje até mais ou menos uma metade ali da esteira de home. Seria mais ou menos até a etapa de preparar o cliente para chegar em laudo Aqui a gente já consegue resolver uma... espero eu, né? A gente tem tudo para fazer isso Resolver uma dor grande da esteira que é o tempo até o cliente poder ver a proposta
em home ele ele dropa da experiência porque demora muito ele cria o lead e aí até ele conseguir a proposta passa do tempo esperado esperável digamos assim levam 5 10 minutos e aí ele vê uma Ele recebe um WhatsApp para reengajar, e isso é uma dor para a B.O.B. Eu queria poder dar uma oferta enquanto o usuário está na jornada Esperar um minuto, alguma coisa, é algo até que razoável Cinco minutos é muito, ninguém espera
Então, acho que aqui a gente já poderia resolver uma dor grande E daqui pra frente a gente surfar com componentes que a gente já tem parcialmente desenvolvidos Com isso que a gente já tem feito é
Porque daqui pra frente entra um trabalho de back-office bem grande, assim, beleza, a gente pode usar a IA para automatizar a criação de tarefas e tudo, mas eu acho que é muita tarefa para a gente criar em pouco tempo. Somado com estruturar todo o workflow, fazer tudo bonitinho Eu tenho receio de a gente só sair, sair muito na loucura e copiar exatamente igual que tá lá Porque a gente tem, sei lá, 30 tarefas pra fazer
e a gente acelerar demais. É, então, o meu ponto das tarefas, cara, não é nem a gente ter 30 tarefas, tá? A gente poderia estar acelerando, fazendo até um... É quase um copy-paste do que existe hoje, tá? Mas, só que não ser micro demais a ponto de ser tipo, verificar cartório.
E aí eu não sei se eu tô com sim ou não, sabe? E se isso tiver algo contido, tá tudo bem, sabe? Na minha opinião. O problema é se a gente começar a criar muito, muito, nanotarefas aí, isso aí vai virar uma bagunça, tá? É uma tarefa pra, sei lá, preencher uma linha em algum lugar num...
É, não, é que assim, cartário tem um contexto claro, sabe? Se o contexto não seja um trabalho de input. Seja uma decisão, sabe, pra ficar vejado, né? É, por exemplo, a de laudo eu acho que é uma boa separação Se você for olhar lá no micro tem uma exposão maior de coisas, tá? Mas eu acho que assim, como a vistoria ela depende de um agendamento com o cliente
determinar qual que é o fornecedor, isso não é feito automático, hoje nem sei se daria para ser feito talvez daria para o autosserviço, mas acho que é pensando no... vamos fazer o back-office mais ou menos como é hoje Tem alguém que precisa agendar, combinar algumas coisas para fazer Então acho que essa tarefa tem sentido E a avaliação tem o cenário de que o laudo vem e não está...
De acordo com o que a gente espera, porque é uma empresa terceira fazenda Às vezes tipo, putz, feios que nem o nariz Aí a gente não aceita e pendencia
Você já pegou financiamento, já, de imobiliário? Eu já peguei imobiliário e eu peguei um romagem, não acredito. Cara, quando você vai lá com... banco, se passam uma série de dados lá, passam os negócios, não sei, não me parece que a gente tem esse um milhão de tápuas, talvez seja tão oculto lá dentro do processo deles.
Acho que provavelmente é isso Mas assim, pra visão do cliente, nossa cara, tá tudo suave Não tem problema Bora três meses, mas tá tudo suave Não, os dois que eu peguei enquanto eu tava no Brasil, cara, foi em um mês, cara, em um mês eu saí do Brasil inteiro Eu levei e eu fiz o financiamento pra comprar essa casa aqui, eu comprei pelo Bradesco Já começou ruim a experiência, assim, eu preenchi um...
o excel os meus dados para mandar a gente tem um detalhe tá tem um detalhe de pouquinho também foi sim eu contratei uma correspondência é bancada Então, eu fui numa em que o banco me indicou, e aí as notícias foram muito rápidas. A gente vai colocar nesse mercado, e ela tem contato com vários bancos já, ela, por exemplo, passa todos os dados para ela, ela faz a cotação em todos eles.
Eu passo toda a documentação e ela fica de ponto de contato com o banco pra tudo Ah, e ela sabe a média do Minha Aranha de como acelerar as coisas Sim, sim, e eu não pago nada pra ela, quem ganha, ela ganha a comissão do banco Então, o meu, eu conversei com a minha gerente do banco, a gerente me indicou um correspondente bancário e eu fui com ele, só que assim, a experiência foi bem ruim
dois, três meses pra financiar. Aí eu fui comprar um outro imóvel do lado de casa aqui, que é o escritório da minha esposa, aí eu fiz o Romeco Tinacreditas. Aí, como já era de dentro, eu sabia mais ou menos o caminho das pedras, foi um pouco mais rápido.
Mas o primeiro que eu fiz o financiamento bancário foi meio traumático E pra que tão antecipado o financiamento foi zoado também pro Bradesco Sério? É, eles queriam que eu poste lá, se não pagou Não, eu tive um painel, eu tive um site, né Você sabe que era só exclusivo do...
financiamento e lá eu tinha a opção de quitar, aí recepimento ele gerava um boleto gigante Caraca, é que eu fui usar o GTS também, não sei se isso muda poucas coisas, mas o Bradesco não tinha a opção de quitar Ah tá, WebGTS Eu tive que preencher um formulário que eles queriam que eu fosse lá presencialmente pra preencher, aí eu rodei as talmanca e aí Eu lembro cara, eu tive que fazer isso também mas eu não lembro o que que eu tive que fazer com...
Eu acho que eu tive que assinar, autenticar e mandar uma cópia pela plataforma digital, mas eu tive que assinar alguma coisa para o FGTS também, para usar ele para bater depois de novo, tinha usado no começo, depois somou mais e eu usei para quitar novamente.
Fiz o mesmo esquema. Mas bora, preciso fugir pra David lá. É, eu tenho o Aurelius também. Tá. É, eu nem sei se vai ter David, porque acho que vai ser o Aurelius, né? Não tinha ninguém tocando nesse. Vou entrar lá. Vou ver se tem. Falou! Falou!

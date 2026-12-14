---
title: "Novas esteiras - LAP - person: v1 <> v2 <> v2 full "
date: 2026-07-17
datetime_madrid: "2026-07-17 14:15"
datetime_brt: "2026-07-17 09:15"
source: notion-meeting-notes
notion_page_id: 3a0ed3be185b8111817df37823c0d441
notion_url: "https://app.notion.com/p/3a0ed3be185b8111817df37823c0d441"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 7800
raw: _raw/reunioes/2026-07-17_novas-esteiras-lap-person-v1-v2-v2-full/notion-23c0d441.md
raw_id: reu-2026-07-17-novas-esteiras-lap-person-v1-v2-v2-full
---

# Novas esteiras - LAP - person: v1 <> v2 <> v2 full 

## Resumo

### Tarefas
- [ ] Renato atualizar documentação técnica e compartilhar com a equipe
- [ ] Marcar nova reunião para aprofundar nos detalhes técnicos da implementação
- [ ] Implementar sincronização de Person V2 com LAP no momento do Step Pending
- [ ] Testar plugin Mermaid no Developer Hub
- [ ] Revisar arquitetura de criação de Person em Acquisition para garantir ordem correta dos eventos
### Progresso
- **Decisão sobre migração para Person V2**: Equipe decidiu migrar para Person V2 na nova esteira de AutoEquity, eliminando o uso intermediário de V1
- **Estratégia de sincronização**: Definida abordagem onde LAP atualiza dados de Person V2 a cada avanço de step, em vez de escutar eventos de Person
- **Momento da atualização**: Sincronização ocorrerá no momento do Step Pending, antes de criar a próxima tarefa, garantindo uso da versão mais atualizada
- **Escopo inicial**: Implementação começará restrita a AutoEquity, com possibilidade de habilitar por tipo de operação
- **Produtos futuros**: Consignado e AutoFim migrarão para V2 conforme aderirem à nova arquitetura
### Bloqueios
- **Lead Form não autenticado**: Lead Form não traz dados existentes de Person, sempre preenchendo do zero, causando potencial sobrescrita de dados
- **Validação de dados antes do OTP**: Criar Person V2 antes da autenticação via OTP pode gerar registros sem garantia de validade
- **Merge de dados conflitantes**: Cliente pode preencher dados diferentes no Lead Form vs dados já existentes em Person V2, sem estratégia clara de merge
- **AutoRefine não autenticado**: Canal de AutoRefine (lojista externo) não passa por autenticação, criando desafio para uso de V2
- **Arquitetura de Acquisition**: Criação de Person em Acquisition usa eventos assíncronos frágeis que podem causar condição de corrida
- **Complexidade de atualização em V2**: Atualizar V2 requer múltiplas requisições atômicas (uma por grupo de informação) vs V1 que permite payload completo
- **Rastreabilidade de edições**: Se AutoAct Loans criar Person V2, todas as edições aparecerão como feitas pelo sistema, perdendo rastreabilidade de quem editou
- **Edge cases de múltiplos produtos**: Cliente pode ter originação em andamento e alterar dados via app, gerando dessincronia

## Transcrição

com o ecossistema e não com o sistema, sabe? Essa impressão. Tipo, considerando o front-end também, entendeu? E experiência a gente não tem. E aí, bom dia, Orelê. Bom dia.
Espero ouvidosso.
Qual que é o problema?
compartilhado. Ele roda no repositório, por exemplo, diariamente e vai criando backlog automaticamente. Ele cria backlog de falhas de segurança, problemas... de dependência, aprendizagem de dependência, refactor na aplicação, melhoria na camada de teste. Aham, entendi. E ele vai criando o seu próprio backlog sozinho durante a semana.
e ele mesmo executa, ele mesmo aprova e vai querendo PR tudo ali né
Faz o fluxo inteiro sozinho.
Boa. Aí, no caso, com base nas ADRs, né, também. É... não, sem ADR aqui, né? Eu não tô fazendo efeito de...
envolvendo arquiteturas. Estou fazendo uma referência a coisas mais básicas, por enquanto.
Boa. Ficou bom, hein? A ideia é criar um processo autônomo ali melhorando o projeto sozinho. Deixa eu mandar uma mensagem para ele.
É isso. Nossa, isso é um peso, viu? Pra ficar validando cada detalhezinho, olhando. Depende da boteleira, bem fraco, né, cara? Ei, aí cê...
É porque o problema do Dpain da bot é que ele não avalia fundo né, ele faz lá e às vezes nem atualizou block, não atualizou... Tipo, não passou o teste, aí só faz e larga lá, aí você tem que ir com o Copilot.
Depois ele comenta outras duas que já estavam no código original e aí é um loop infinito, tá impressionante Ah, não é infinito, é 5, começa com 5, aí depois vira 4, aí depois vira 3, aí depois vira 4 Parece que ele sente uma obrigação de comentar Ah, ele vai procurar o... no final ele faz só os lows, tipo, um detalhezinho só. Ah, eu teria preferido usar o compadre pra mandar comando pra ele.
Ah, isso aí ele revisa antes de você abrir o pé, é isso?
não pode isso? na verdade eu mando um comando pra ele
analisar alguma coisa, né? Ah, não, ele corrige o problema às horas inteiras. Eu peço pra ele fazer o review quando eu quero, né? E não deixou não no automático, né? É que tem uns projetos que ficam automáticos, não tem? Tem, tá lá no... na Hulu Service. Pra ele revisar automaticamente a cada push.
Mas, enfim, é só um desabafo. Bom, pessoal, a ideia aqui, eu já estava conversando com o Aurélio há alguns dias, eu conversei um pouco com o Edu também. Acho que o Marcelinho, talvez isso seja mais novidade recentemente. A gente está com o desafio do seguinte, operações assistidas, alterar dados de usuário, dados da pessoa, na verdade.
E... Ah, lembrei, a gente já conversou disso, hein Marcelinho? E a LAP acompanhar essas atualizações, né? A Persol, na verdade, que tá na LAP, acompanha essas... essas atualizações. Conversando um pouco, troquei uma ideia com o Zanon também, em alguns sites, e o Zanon deu uns 3, 4 passos para trás e falou por que a gente não está na versão v2?
Aí começamos, de fato, a conversar sobre isso, porque não estamos na v2. E porque, na prática, a entrada do fluxo ali, pelo menos, no lead form, o usuário está logado. ter uma autenticação em Acquisition e da mesma forma do reestruturação vem através do app. Então, os nossos canais, a princípio, o usuário já está autenticado para chegar na nova arquitetura, né? Qual que é a proposta aqui?
A gente fazer o rollout para a v2 na nova arquitetura. Quais são os desafios que a gente tem? Hoje a gente ainda tem algumas atualizações de dados no back-end, o pessoal tá criando uma jornada de dados adicionais ali em First Law, por exemplo, para...
atualizar se a pessoa é PEP, se, eu não lembro todos os campos, mas a renda dela. Então isso já está sendo transferido ali para a jornada do cliente preencher, né? Mas, hoje, como a gente construiu, o back-end do Auto Action Loans, ele acaba criando person se não existe.
e ele cria na V1. Nesse momento a gente não conseguiria, é só mostrando o fluxo né, o lidiforme é o canal de entrada Passa pelo back-end de AutoRefine e a gente faz a validação se ele é elegível para ir na nova arquitetura em AutoAct Luance. Se ele for, a gente cria a Person V1 e acaba criando a Lua Application aqui.
Pode ser como é falador, se quiser comentar alguma coisa. Tem um comportamento que acquisition cria person também. Isso, e eu acho que autorefic cria, tá, Renato? antes porque ele não vai entrar 100% lá. Não, mas se eu não criar. Será que ele sempre vai criar primeiro?
Nunca vai acontecer de autorrefim ou algum outro, talvez isso está acontecendo. Eu acho que sempre cria primeiro em Inquisition realmente, mas se escapar, ele cria só com CPF dentro de autorrefim. Você nunca vai chegar em AutoEdit Looms pra criar né, mas enfim. É, hoje o que a gente faz? A gente nem vê se tem person, a gente pega os dados que tem em Acquisition.
E cria do zero uma V1 com os dados de aquisition. Então, mas não tem como você criar duplicado com o mesmo CPF? Não, mas é a versão que eu tô falando. Tipo, eu... Ah, a versão. Você só precisa dar um patch em cima, né? Exato, eu pego limpo, e aí na nova esteira a gente tá coletando todos os dados necessários ali e alguns dados que foram preenchidos em acquisition.
Então, na prática, sim. Se a pessoa já tem conta, a gente está ignorando o que tem de dados de person dela e a gente está coletando tudo de novo. Se ela não tem, a gente cria do zero, mas com base nos dados que já existem, que já ajudam a gente a percorrer a esteira.
Beleza?
Pensando em reestruturação, bom, tá no app, então a pessoa já tá autenticada ali, então... O que que isso quer dizer? Quer dizer que... Ela já tem, de fato, ela já tem uma person, né? Aí, Du, só me confirma, não tenho certeza, mas também é feito... A criação da V1, de uma versão da V1, ou ele pega uma person já existente, quando entra no fluxo de reestruturação?
na lua application.
Eu acho que ele vai usar a mesma versão que está atrelado ao contrato anterior.
que é o que foi feito on-board lá em Loa. Eu acho que ele clona, né? Ele não clona a LAP? Ele pega a LAP e cria igualzinho conforme a LAP pagar, né? Isso, ele vai criar uma LAP nova e ele vai usar o mesmo personagem de inversão, o mesmo aço de inversão do que foi feito on-board em Loa do primeiro contrato.
E é V1, né? É V1 e a gente usa a Asset V0 porque a gente tem que manter o mesmo no Asset ID, porque afinal tu tem vários controles lá.
Acho que depois a gente tem que, pra mudar a aça, a gente tem que rever essas regras de Phenops e sobre Person, na teoria o fluxo de Topap é até mais fácil de usar V2, né? Porque desde o começo já é autenticado, então...
É, inclusive Topap é mais fácil realmente porque tem havedores já porque pagou, né? Isso. Quando é pago é dado o confiável do V2 mesmo. Boa. E qual que é a estratégia aqui? A gente...
Começar a usar V2. Quais os desafios que a gente tem?
Mas qual que é o canal de entrada? Qual que é o canal de entrada de autofim?
O lojista lá na ponta preenchendo o endário pelo cliente. Ele não seria um usuário consultor? Não.
Externo. Externo. Não posso confiar nele para editar o nome de uma pessoa que tem um contrato dentro da Credit.
A gente não confia nem no consultor, né? O consultor também não considera, né, pra criar o Person V2? Nosso consultor interno? Precisa ser independente, né? externo a gente permite com que ele edite o status de uma v2
Ah, boa, entendi. Eu não sei quem que tem a pessoa na ponta, eu não sei se é alguém compartilhado, eu não sei se é um fraudador na frente com um cliente ali.
Boa, nesse cenário é falar que é menos crítico, mas até a gente se questionou sobre isso, né? Porque no fato... No final quem vai enviar as informações não é o cliente diretamente a empresa e tal. Me deixa ouvir a ideia que ele repasse mas... e tem um pouco de desconfiança menor do que um parceiro mas também né é que é uma empresa né por trás de uma pessoa né mas
É, eu acho que tem fluxos de B2B em AutoEquity que, no meio da esteira, ele pode enviar informações, como enviar documento, por exemplo. Não sei se tem fluxo de atualizar algum dado, mas eu lembro de documento, que tem um fluxo de API que chega a documentos.
para a história antiga.
É, conversando com o Shinon, né, Aurélio, ele comentou que tem essa funcionalidade, mas não tá ativo, pelo que ele comentou dos parceiros ali, eu não sei se de fato...
manualmente. É que criaram a ficha, mas nunca trabalharam para ser utilizada.
Boa. Aí, trazendo o contexto do AutoRefine, talvez o que a gente pode pensar aqui é numa camada intermediária para, sei lá, fazer um OTP do cliente, para de fato, a partir daí, confiar no dado que está vindo do... do consultor.
Mas não é o problema que a gente falou lá da questão do momento do OTP? A gente mostrar a oferta antes de fazer o OTP?
Eu já não tinha discutido isso lá, que a experiência é que tem muito drop se a gente fizer o TP antes de passar o Feca.
E eu acho que o problema aqui não é só técnico, é muito de negócio também, sabe?
É, assim, no cenário que a gente tem hoje de auto-equity, e deixa eu pensar, conseguir nada, e conseguir nada como o Aurélio comentou. Não teria problema a gente usar a Person D2, o ponto é...
A experiência de autorrefim talvez ela precisa ser avaliada.
Mas eu falo até auto-refi também, eu acho que a auto-hepatite também tem esse ponto, que o pessoal fala muito dessa questão, imagina a pessoa não tá nem autenticada. Ela chegou aqui pegou empréstimo foi estilo. Eu vou pedir logo de cara ou faz um OTP aí. Lembra que o pessoal tinha essa resistência de não não quero colocar o tempo no início da esteira.
Eu quero primeiro mostrar ali, e aí se a pessoa aceitar esse negócio, eu passo a OTT? Sim, mas a gente não tá pra mudar isso, Marcelinho. Por que você trouxe essa preocupação? Mas o V2, o critério pra ter o V2 não é ter o OTP? Não, ele já tá autenticado aqui no League of Forms, em Acquisition. Se ele tem um cadastro, ele já fez o...
ele já autenticou, na verdade é sim, se ele tem um account ele precisa colocar a senha ou colocar o tp para continuar
um lead, eu posso criar uma v1, não é um problema, eu posso criar uma Lua Application ali, com a v1, com aquela versão específica ali. posso mostrar uma proposta para o cliente tranquilamente, ok, o cliente gosta da proposta, aí ele vai para a próxima etapa que é de OTP.
Ou, eu poderia ter uma etapa ali, é, confirme seu nome, ah, seu nome é tal, aí esse nome que eu preciso do OTP para poder editar em parça. Aí eu vou ter que editar a impressão, aí eu vou substituir essa versão que tá lá no application, que era uma v1, agora passa a ser talvez uma v2 se o cliente tiver autenticado, senão ele continua sendo uma v1.
Entendi, mas a gente tem esse híbrido ainda de qualquer forma, nasce V1 e só vira V2 depois que eu faço ATP. É, o maior problema do...
Por exemplo, a gente tem que conversar em V2, por conta dos fluxos de back-office das etapas seguintes ali, por quê? Da outra vez que eu tenho back-office ali, eu tenho um... E não sei exatamente onde que eu estou editando os dados, eu tenho que fazer todo aquele fluxo lá, né? Descobrir qual que é a versão da Lua Application, pegar a versão da Lua Application de Python, né?
lá, editar o dado, sobrescrever, gerar uma nova versão e depois persistir a versão na nova application com o correto. E aí, para cada dado que eu edito, eu tenho que fazer todo esse fluxo novamente. Se eu estou com a V2, eu posso simplesmente escrever em person.
Tá? Pega a versão salva e persiste por lá.
Eu não tenho que fazer um workflow inteiro aí assim de update, né?
Então, mas eu não entendi então o que que é o gravar direto na V2, eu não entendi esse ponto, Renato. A gente precisa nascer na V2, na nova esteira. Então, se a pessoa está vindo... se é uma conta nova, a gente vai precisar criar dados na V2, porque a minha ideia aqui é, de fato, fazer a virada de chave.
100% V2, não usar a intermediária da V1 como a gente estava comentando aqui. Então vamos dizer assim, a gente tem a criação do lead na nova esteira lá pelo pré-filtro, né? Se a Liger já pegaria a Persson V2, se existisse, se não ele vai precisar criar, precisaria criar a Persson V2.
Então, Fortilú nunca vai ter Vai, que agora o áudio acount passa o Fortilú É, agora passa, né? Mas, assim, pensando nos dois casos, né?
É que assim, você fica esse negócio híbrido, sabe? Ah, depende, se o cliente já tem, pega, se não tem, não pega, aí fica hora é V1, hora é V2, aí vai ser pior ainda. É, minha sugestão é tudo V2. Mas assim, o que que a gente faz até o OTP hoje? Acho que talvez a gente precisa se aprofundar um pouco mais. A gente pega... A gente mostra a oferta, né? Tudo. A gente cria tudo e mostra a oferta.
Eu não sei se tem atualização de dados na Persson, não poderia ter. Na verdade o processo de OTP só, eu acho, né? Oi? O processo de OTP eu acho que é o único que altera a coisa, que permite alterar o e-mail, né? O próprio processo, né? E o TPI. É isso, valeu.
Então, se o CPF ou e-mail nunca chegou na Creditas, hoje o comportamento é, na primeira vez que for feito um cadastro para ele ir no Leadform, vai ser criado uma conta. automaticamente. E aí, nessa ideia, a gente já incluiria esses dados em um Person V2. Só que a gente não tem nenhuma garantia que esses dados são válidos.
Porque eu posso pegar um CPF, um e-mail qualquer e fazer uma combinação maluca Inclusive esse cliente pode ser reprovado já no APQ porque os dados são totalmente inconsistentes E aí no final a gente vai ter um registro em versão V2 que tipo não tem nenhuma garantia que o dado é correto Isso não pode ser um problema lá para o futuro quando a gente olhar V2 e putz, será que esse dado é válido ou não?
O que a gente faz com os dados que já existem, tá? O maior problema... Assim, o vilão do negócio aqui é o Leitform, tá? Porque, assim, o Leitform começa a preencher os dados e, assim, ele não traz os dados que estão em parça. sabe, a pessoa coloca outro nome ali, coloca outro endereço, coloca outras informações aí chega ali na etapa de AutoActLog, que a gente vai pegar os dados da Acquisition
E vamos supor que a gente dê permissão para o AutoActLong escrever em pressão v2, sozinho. Mesmo que o usuário tenha feito o OTP aqui, significa que o usuário não sabe os dados que estão na v2 e ele sabe só os dados que ele acabou de preencher. E aí simplesmente eu vou pegar os dados que ele acabou de preencher e vou substituir.
Sabe? Sendo que, às vezes, o nome dele na V2 estava mais completo do que o nome que ele colocou no litio-fó.
de forma que ele poderia ter se botado no homem qualquer, sabe? E aí, como é que a gente lida com o merge desses dados? Eu acho que não é um problema que a gente vai conseguir resolver, tá? Isso é um problema de source, de geral aqui, tá? mas tem esse problema tá e tem um outro que é eu posso começar com a v1 com os dados XPTOL, tá aqui todos os dados nome endereço renda
E aí, beleza, gerei ali o price, gerei a oferta do cliente, selecionei a oferta, e eu fiz o OTP agora. Nessa que eu fiz o OTP, eu poderia converter a person v1, que ele acabou de utilizar, numa v2. Só que aí eu entro no mesmo processo, eu vou substituir dados da v1 que veio de uma camada não autenticada.
antes, né, porque teoricamente ele fez uma camada autenticada, diretamente para v2, né, só a partir do momento que fez uma autenticação, tá? Pode ser um problema, pode não ser um problema, tá? Mas isso é um cenário que pode ocorrer, tá? Ou simplesmente a gente simplifica o fluxo, corre o disco.
qual é o risco da divergência de informação e permite com que sempre que autentificar a gente sobrescreva os dados da V2. Mesmo sabendo que poderia sobrescrever um dado que realmente foi validado. A gente poderia também assumir esse risco aqui como uma opção.
Não sei, tem vários caminhos, né? A gente já enfrenta esse problema hoje, né, no fundo, assim, de certa forma. Quando a gente faz o OTP lá, o V2, inclusive até sobreviveu. A gente tem que fazer aquela repescagem lá, com a versão anterior, para sobrescrever os dados, né? Isso, mas ele sobrescreve um para manter a árvore de log...
de edições sequenciais, tipo 1, 2, 3, 4, 5, né? E ele não fica pulando 1, 2, 3, 10, 30, 40, né?
Isso, mas o problema de sobrescrever já existe hoje, tipo que a gente faz uma correção na mão quando tem o OTP. Terminou o OTP eu vou lá, pego de volta lá os dados e complemento, né? Mas seria diferente, tá? Se a gente sobrescrevesse os dados da V2, tá?
Não é que eu vou estar sobrescrevendo dados da V2, a do P2 não permite fazer isso aí. e eu vou estar sobrescrevendo campo a campo. Ainda assim, seria micro-alteração versus alterações incompletas que nem acontecem na V1, tá? Hoje praticamente todos os produtos, ou faz um patch completo dos dados, ou faz um put. E aí é toda a informação que eu tinha de histórico e eu perco essas informações como ali. Até os dados que eu não estava utilizando.
A v2 não, a v2 eu não consigo fazer esse processo, então se eu tiver que converter uma v1 para v2, eu vou ter que fazer várias requisições para v2 para poder fazer o update. Eu vou ter que fazer um update só para corrigir o nome, data de nascimento, gênero da pessoa, por exemplo. Eu tenho que fazer uma request para inserir dados do contato. Eu tenho que fazer outra request para inserir endereço. Outra request para inserir informações de renda.
E, ou seja, para cada grupo de informação, eu tenho que fazer uma request para a persa. Então por isso ele acaba sendo alterações atômicas versus AV1, que é a alteração Big Bang, que é o mando payload completo.
Mas como é que funciona? Mas então a gente nunca atualiza a V2, desse seu ponto? Tipo, hoje na esteira nova. Ou a gente gera a V2 em cima da V1? Tem um merge no final, lá em encontros. Então é encontros, não é? Que puxa? Isso, até passar tudo, né, da v1, aí aquela versão vai ficar oficial na v2.
contra que já faz esse trabalho, então ela fica pontualmente atualizando grupo por grupo. Ali acho que é mais hard mesmo. Assume tudo que tá na V1, porque passou em tudo, né? Todas as políticas, todas as validações. Aquilo virou uma informação fidedigna.
faz o merge. Ah, tá. Tá interno, não tá por fora. Mas, por exemplo, se a gente for fazer por aqui, a gente precisa fazer esse update por aqui, né? Eu acho que não usa o endpoint de merge.
Mas eu não vejo necessidade de fazer atualização se a conta já existe, se a pessoa já existe aqui dentro. Porque o lideform hoje, ele não traz.
Então o uniforme nem pode trazer dados da pessoa. Esse é o ponto. É, então, aí que tá. Aí ele vai preencher do zero. Isso, ele sempre vai preencher do zero.
Esse comportamento que obriga a acquisition a criar uma conta depois que cria um lead, isso é um requisito legado, era por causa do core. Porque o core precisava ter uma conta do tipo Lustrimer senão nada ia funcionar e tudo mais. E aí por um lado é ruim que a gente tá replicando esse mesmo comportamento numa nova estrutura.
Eu tenho esse receio de, quanto mais a gente adiar mexer coisas em Acquisition, a gente replica alguns comportamentos. Na primeira vez que um cliente chega até a gente, sem ter validado nada, é que assim, acho que tem que ter a conta, mas deveria ser um outro status, né?
Não deveria acertar porque a pessoa nem validou o e-mail, nem validou o telefone, enquanto isso ela deveria acessar um vídeo, um prospecto, alguma coisa assim, mas... Eu sei que isso é uma discussão grande que a gente está adiando há muito tempo, mas só retornando a esse contexto, né, tipo, tinha essa obrigatoriedade para as coisas continuarem funcionando depois.
Porque existe muito bloqueio com relação à esquerda antiga.
Na verdade, a esteira atual, né? Simplesmente moldar isso aí, significa um grande refecto na estrutura da esteira atual. para ela funcionar, porque tem uma série de dependências, não só de a criação da nossa conta, mas tem o custuming ali, tem outros vínculos ali assim, cara, que geraria uma complexidade alta.
Eu acho que vale a gente rever isso aí depois que a gente trazer a migração para a nova...
nova estrutura, sabe? Porque vai ser mais fácil da gente refatorar que existe, usando só a esteira nova do que tentar fazer a esteira antiga funcionar, sabe? Mas aí você fala a bem longo prazo, né? A gente tá planejando ir até 90%, certo? E depois que a TLO vai continuar com 100%.
O que a gente refere, assim, 90% do volume da originação, dos outros 10%, são Iuzikenses que... que são manuais na esteira, que são uns corn cases tão específicos que talvez a gente tenha que verificar o quanto que vale a pena a gente automatizar ou o quanto vale a pena a gente descartar esses plants.
Então significa que Cateriol vai assumir esses 10% depois pra assumir. Significa que a gente chega num ponto de decisão, no final, que é, cara... esses 10% aqui de use case aqui, não vale a pena a gente fazer o esforço de atualizar porque é tão manual que não resolve.
Não vale a pena.
E aí assim, a gente quer começar a usar a Persun V2 com qual objetivo? Para a gente começar a ter dados que foram validados nessa nova estrutura de V2? Ou só por uma questão de reduzir complexidade técnica?
Por que atuar nisso agora e não quando chegarmos 90 ou mais pra frente, qual que é a ideia? A gente tá com um contexto de operações assistidas para os consultores, formalização, crédito, avaliar... casos onde a vistoria não foi aprovada automaticamente na política, documento de residência também. Então tem alteração de dados de usuário.
nesse escopo. O que acontece, se a gente começar, se a gente não normalizar essa parte de Persson Pode existir dados alterados na base de clientes, que é na versão G2, que não vai ser replicado na Lua Application, nesta esteira. E vai trazer a complexidade de como que a gente sempre fica escutando esse evento.
de person v2 para atualizar todos os aplicativos em andamento, sabe? Esse sincronismo de dados, basicamente.
E é até perigoso assumir que tipo assim, ah, eu sou aló Application A e a minha person atualizou, então já vou considerar a versão nova, né? Não tem como. A versão justamente é para evitar isso, né? com o que o outro produto escreveu pra isolar isso. É, mas assim... Mas a Persson V2, a gente tá entendendo... A Persson V2, em tese, deveria ser a base oficial...
acredita mesmo sabe então mas aí aí a gente vai ter vai vamos confiar cegamente tipo
E ela é uma... Inversão
Foi até uma discussão que a gente começou a ter, vale a pena ter versão ou a versão V2 de fato é oficial, sabe, é tipo, é ela por si só.
Então a gente salvou essa informação por causa disso, ou seja, eu sei exatamente qual que é os dados da pessoa no momento da assinatura do contrato, eu sei exatamente qual que é os dados da pessoa no momento da análise de crédito. e assim por diante no processo, se não daqui a dois anos essa pessoa continua digitando dados, aí eu olho para os dados na luam application, olho para os dados do contrato e todos eles começam a se atualizar sozinhos, não sei exatamente qualquer das informações que tinha na época.
Não, perfeito. O que eu quis dizer é assim, uma atualização na Persson V2, se tem alguma proposta em andamento, a gente não poderia assumir que essa informação poderia ser atualizada nas propostas em andamento, sabe? Porque ela foi alterada via consultor ou via cliente, é uma informação quente. Então, mas aí acho que tem essa questão, a validação é global, o produto A...
tá super alinhado com o produto B, ou eu tenho diferenças de confiabilidade? É que produto aqui, na verdade, a gente tá falando de Persol V2, né? É uma base única.
Mas assim, se se tira confortável e para tudo, inclusive para auto fim ou no começo a gente poderia ativar isso só para alguns produtos, sabe?
se a gente passa a usar esse novo mecanismo, ou seja, a nova modernização, vai usar V2 em todo o processo. E aí, esse ID só vai ocorrer pra AutoEdit. a hora que o consignado vir e usar 100% o log application, porque ele ainda não usa alguns processos, ele vai passar a utilizar também esse novo modelo, ou seja, vai ser criativo.
É, vai ser garantido conforme a migração para Nova Estrela.
Eu acho que se a gente conseguir restringir a auto-equipage eu me sentiria mais confortável em habilitar isso e aí os demais produtos só usariam esse modelo conforme eles forem fazendo essa adesão do. da nova arquitetura.
um aplicativo. Ou seja, a gente deveria fazer o update a partir do momento que a LAP avança a estágia.
Garantir que ela... Por exemplo assim, se a Lua que é aqui está, ela parou na análise de crédito e está lá na análise de crédito há 30 dias, a proposta está em andamento ainda? Eu não sei se múltiplas edições de dados de personal desse escritadio deveriam atualizar aquela long application.
Mas ela tá ativa ainda.
O que é que ele deveria atualizar?
Mas aí quem que qual que seria o trigo quem queria ter gerado essas mudanças, né? Poderia ter um cenário que. Pode ficar parado e ainda se o cliente acessa uma hub da vida e fica atualizando o dado. Aliás, pode acontecer de ter uma originação que está em andamento?
E digamos que o cliente tem que fazer a vistoria e ele não fez. Ele pode demorar duas semanas se ele quiser. No mesmo tempo, esse cliente pode abrir o app da Creditas e, sei lá, editar o endereço dele. com o V2. Esse é um caso que vai acontecer, então, ele atualizaria automaticamente os dados dessa Lua Application que está em aberto.
É um edge case muito específico, mas só para validar o fluxo.
Até porque, eu acho que a gente sobrecarregaria o application a cada edição de imparação. eu emitir um evento, pegar aquele person, bater na base da vilão aplication, descobrir quais são as propostas que existem para aquela person ativas numa estrutura que é de zumbi
E pra saber se eu atualizo ou não essa informação. E o volume de edições de dados do PESTO é altíssimo, não é baixo. Tipo, o processo de lompa-queixo, escutar e ver o que ele parece, me parece viável tecnicamente.
Você tem que ter, talvez, outra estratégia, né? Por isso que eu tinha pensado na des-step, tá? Toda vez que avançar a step, a gente mantém a atualização.
Então, na prática, o orquestrador emitindo o novo step e alguma coisa tem um trigger pra fazer um sync da peça 1v2 na LAMP.
e da a turo de pressa, editou o endereço do vizinho, ele tem que dar a tarefa como concluída quando ele dar a tarefa como concluída, ele vai atualizar a pressa e vai seguir o fluxo Ou seja, eu vou pegar a última versão da Linepress e vou seguir o fluxo. Aí vai ocorrer, aí criou uma nova step de, vamos supor, de análise de...
analise de, sei lá, alguma política. Eu cria uma STEP. Essa STEP ela sempre vai ser criada verificando a parte mais atualizada. E aí ele vai manter atualizado esse novo application.
É mais fácil, o custo de, a cada vez que eu atualizo uma step, ter que bater em person e consultar a última versão da v2, é mais barato. do que um application escutar e ir no banco de dados todas as vezes.
É, a ideia aqui é que Person é meio global, né? A gente só registra qualquer foto naquele momento, né? E a gente trabalha sempre com o latest na prática.
A gente só usava pra histórico. Seria essa a ideia, né?
Então aí o momento acho que deveria ser o Start do Step, né?
O momento correto de pegar e atualizar essa version, porque é o momento que o meu sistema vai começar a trabalhar nessa versão. Quando ele der o latest é essa versão. Se eu fizer no step concluído, aí a gente tem uma inversão, né? Ah, pode ser. Porque aí, vamos supor, o...
que obrigatoriamente vai estartar o fluxo, correto? Então antes de estartar o fluxo ele garante que ele está usando o C para a somada atualizada. É isso.
Exato. É, na verdade, antes de criar o pending da tarefa, da próxima tarefa. Isso. Tem que ter esse sync. No momento do pending. É, vou criar o pending, talvez, eu não sei se o orquestrador fazendo isso, né? Uhum. ele já fazer essa ação antes dele marcar como pending ele manda um sinal ali de olha atualize a lápia e de alguma forma
E aí e quando a quando eu receber tendo né E aí
Quando a lápis... Entendi, entendi. Caralho, e aí a gente coloca o filtro ali, que é só auto-access, mano.
Isso, quando ela receber um Step Pending, ela vai lá e atualiza a versão da porta. Isso, antes dela inclusive emitir o evento. Isso, pra garantir que o próximo... É, ficando na Lua Application é bem simples de implementar, sim.
Inclusive, dá para habilitar ou não, não só em alto, mas para um tipo de operação, sei lá, eu quero testar só em florestilônio primeiro. dá pra deixar a regra lá.
Eu acho que faz sentido sim, eu acho que aí a LAPI tá começando a entrar mesmo em plataforma Olha, sou uma plataforma de controle de dados e de coordenação, né?
Um conceito que a Pearson, na verdade, a gente só registra a versão da Pearson para histórico e não para tomar tipo, ah não, é confiabilidade, né? Mas isso é o requisito até a person ver 2.
pra gente fazer e se confiar sempre na versão mais atualizada, né? É, pô.
E aí como é que eu descubro qual que é a versão da 10 para 20 que eu deveria...
é que assim, multi-produtos ainda podem acontecer, né? Que é o exemplo que o Edu deu. Ele foi lá, atualizou alguma coisa lá por fora. Se bem que o que o Edu colocou é uma atualização solta, né?
é baixíssimo acredita talvez vale a pena a gente correr o risco de assumir o risco de que talvez a gente tenha algum ponto de divergência e usar a v2 como ponto central de tudo do que, às vezes, ficar tentando resolver todos os cases para garantir que não tenha perdido de dados. A gente vai ter perdido de dados, não vai ser nada, sabe? E histórico a gente tem, a gente sabe exatamente quem que editou, o momento que editou, né?
E a gente resolve a medida que a gente vai avançando, vai resolvendo, né? Aí, autofim, a hora que a gente for para o autofim, a gente tem que pensar no autofim. não faz sentido. A ideia continua sendo o próximo passo. Esse próximo é consignado homem mas alto fim seria depois de homem ainda.
Que a gente mexeria na nova esteira?
com o AutoEdit, tá? Ou seja, ele desligou a juteira antiga. Tá.
Deveria ser simples eu recriar o produto de Altofino, deveria ser simples, eu tenho tudo, eu tenho tudo ali, eu poderia assim, criar um novo produto de Altofino o novo orquestrador, eu deveria ser capaz de criar um produto de alto fim, assim, em um terço do tempo de autoact. Ele já é totalmente aderente à plataforma, né?
sabe? E não só isso, né? Isso evitaria a gente ter que migrar alto-fim para a plataforma. Não precisa migrar alto-fim para a plataforma, sabe? Lembra aquele cenário todo ali que a gente tinha conversado de V0, todo o processo ali assim de migrar os componentes?
Talvez não precise, sabe? Talvez eu só recrie o produto dentro da nova plataforma mesmo. E a Tofim não tem top-up, né?
não eu acho que isso tem algum produto de recorrência ou não sempre foi estilo um lado como se fosse Autofim não tem a maior diferença de autofim é a questão de contrato formalização que eles primeiro assinam o contrato depois formaliza. Essa é o que muda muito bastante.
mas estamos caminhando para isso justamente antecipar inclusive o pessoal que está dando e mexe o pessoal para testar isso em alto equity é que o pessoal não quis testar mais porque sempre foi difícil e aí quando foram fazer esses testes foi muito manual assim dependia dos consultores então.
Não duvido que, uma vez que a gente tá rodando na esteira nova, o pessoal vai começar a querer fazer alguns testes de mudar fluxo, assim.
Não há bem mesmo.
Boa, tamo caminhando pra V2. Acho que o ponto principal ainda é como a gente faz a criação do lead na nova esteira, se a gente já faz na V2. Desde o começo, acho que é mais isso que eu fiquei na dúvida. Então, acho que a criação mesmo não dá, né? A gente tem que fazer outra ideia antes, não é?
Eu, ou minha sugestão, caiu no Auto Act Loans, ele é um serviço que chegou autenticado de alguma forma, porque passou pelo lead form, ou é um usuário que está chegando, ou... já existe, a partir dali ele faria um merge das informações para V2 e já faria 100% na V2.
E a gente deveria tirar a toalha que tirou o André do...
Eu deveria fazer isso na camada de BFF a partir do momento que eu tenho o toque do Clint. Porque é a Acquisition que tá controlando, né? O Lead Form lá é desse escopo de Acquisition, né? Não é a Acquisition que devia já criar a v2 então? Porque realmente ele tem o token lá do usuário que tá no...
do uniforme, mesmo que é password, mas ele tem o token se ele tem o token do cliente, acho que ele tem que criar dois, tá? porque senão o que vai acontecer? Todo update em Purcell vai ser Auto Act Long. Eu nunca vou ter rachabilidade que a edição foi feita pelo cliente.
Por quê? Porque o processo roda em background, eu não consigo nem passar a security context de informação.
A gente tem a tração de dados no lead form e ali dados adicionais, mas na criação de fato aqui da LAP ficaria como alto reticultiloso mesmo. Tá, eu vou... Só um ponto de atenção que a criação de Person em Acquisition ela é assim que... ela emite o evento que lhe é completo. Aí ele ele ouve isso e cria a pessoa então no momento que ele está criando o person alguém já pode estar consumindo o evento do lixo completo e.
Sei lá, pode acontecer ainda de Persson não ter sido criado, então se a gente quer realmente ter uma premissa que só vai chegar ali de uma vez que tem a Persson, talvez a gente deveria garantir que... Siga uma ordem para fazer isso.
Esse é um bom ponto, né? Inclusive eles usam aqueles eventos de Spring, sabe? Que se perder, perdeu. É, esse que é o pior, né?
É o famoso frágil assim, então talvez vale só revisitar isso lá em aquisition.
Não, mas o produto principal é a gente não mexer em aquele jeito. Ah, eu só fico com receio de, pra alguns casos, a gente esperar que tenha Pearson e... Se ainda tiver o controle do nosso lado, do tipo, se não tiver, eu vou lá e crio tudo bem.
Essa é a treta, e até em Acquisition essa arquitetura já não atende, teria que gravar sincronamente no complete, se a gente fosse fazer isso. Depois que ele gera o token, né? Já tem o token na mão. Isso, porque vem da request do usuário, quando ele vai dar o complete lá, opa, peraí, deixa eu gravar a person primeiro, sincronamente, aí depois pega e aí roda em background.
É uma quebra de mudança mesmo, tipo de comportamento. Eu acho que o pessoal às vezes tem medo. Ah, eu não quero depender de person. Pô, se person cair já... É cara, se cair para tudo já. Eu acho que seria mais simples mesmo, sei lá, de entrar no... É que não pode... Também tem um ponto lá em Acquisition que, se acreditas em ter a CAI, a gente deveria conseguir pelo menos gerar o lead em Acquisition.
E depois você processar isso, né? Já teve vários momentos que foram problemas ali de consistência e tudo mais. Ficou fora e perdeu, não consegue processar. Então, poderia tentar síncrono, se o person cai em qualquer coisa, aí deveria jogar para uma fila, alguma coisa assim.
Só que aí ele vai nascer com um V1, por cima de um. Aí a hora eu vou ter por cima de um V2, a hora eu vou ter por cima de um V1.
Obrigado.
Bom, ficou satisfeito com a reunião, Renato? Conseguimos avançar? Sim, acho que o desafio tá mais agora... Nessa parte, mas acho que Perso V2, estamos caminhando. Eu acho promissor, acho que resolveria uma pancada de coisa, né? Com certeza. Tensa assim, eu vou alterar meus dados na base de clientes solto, mas aí eu tô rodando uma proposta. Depois de atualizar algum step, se eu tô, de fato, na esteira de algum produto?
Eu vou ter meu dado atualizado, acho que a gente tira a complexidade de ficar toda hora pensando em como se encaixa, sabe?
Beleza, eu vou marcar mais uma só para a gente, vou entrar mais no detalhe aqui, tá? Eu até geri uma documentação ali no... o Edu me ajudou com cloud, artefatos, tô gostando. Eu vou atualizar e vou compartilhando com vocês qualquer coisa, eu marco mais uma.
Com certeza, mas não tem problema a gente sair criando esses artefatos e compartilhando pra engenharia, hein? Não entendi, os artefatos que que é de...
É que ele gera uma página toda bonita, tipo um dsl. Ah, você pode exportar esse aí no html. Tá.
E aí, cara, se você quiser...
Não, é que isso daí já é um link compartilhado. É, que você fala a engenharia, compartilha a engenharia inteira. Aí todo mundo que está logado no Cloud com uma... dentro do grupo Creditas Engenharia consegue acessar. Ah, boa, eu fiquei com essa dúvida, se eu conseguia ver todos os artefatos que eu já girei. Eu não acho que é um problema, porque não é público isso, você só consegue acessar...
se você tiver logado no Cloud da Acreditas, com a SSO e no grupo certo. Isso é muito bom, porque normalmente eu analiso, faço toda uma análise lá na minha sessão. Eu também tenho outro time lá se eu for escrever uma mensagem no Slack com 30 linhas ninguém vai ler porque não é muito convidativo e aí gerando uma página dessa fica bonita, tem gráfico
Eu não tô achando legal.
você pode jogar o htmede lá, e ele vai mandar isso pro counterflare ta, o htmede, então você pode jogar com qualquer um que não é só... de... assim, na verdade é um link compartilhado mas aí fica público fica público com acesso ao Acreditas ah tá Eu acho que essa do Orengo, Edu, é mais oficial, né? Versão final. Talvez o que a gente tá construindo ali poderia ser esse. Se tá em andamento, sabe? A conversa, alguma coisa. Mas será que não vale jogar pro Confluence se quiser abrir mesmo o Trofório de Engenharia?
é mais caro e é que esse link aí é fora de engenharia também tá
Isso, mas eu fico na dúvida se não vai ser, não seria o mesmo que o Confluence, quando usar um ou outro.
confluência. Ele vai transformar isso em um mundo de visual, e você vai perder toda a capacidade visual que ele criou de organização de informação. Eu sei porque eu tentei várias vezes replicar os trabalhos que eu estava fazendo em confluência. E assim, ficou um grande mareado de texto. Sabe o que eu peço pra gerar coisa boa no Confluence? Eu peço pra ele gerar um diagrama localmente, complete o ML.
para ele exportar a imagem e ele anexar no Confluence, ele consegue fazer. Eu acho que o único problema de trabalhar com Confluence além de não ficar tão bonito é que se a pessoa não tiver o plano acima do Cloud vai gastar muito estoque e aí ela vai chorar e para criar a página o MCP ele graça demais aí quem não tem o plano Max aí é inviável.
É, assim, esse é um ótimo encontro, viu, Edu? Eu acho que o Confluence é uma ferramenta meio morta, assim, sinceramente. Não sei, cara, eu acho que ela tá obsoleta, ela não tá acompanhando a evolução das coisas que a gente tem. Tudo bem, tem a parte colaborativa que realmente ajuda, né? Isso aí lá não tem nessas ferramentas aí. Mas cara, eu tô muito pra trás, né?
Ixi, o pessoal adora o Gira, hein? É só o Gira que faz isso, né? É que sai métrica, né? É que tira a métrica lá na frente. Mas o Compliance, realmente, cara, eu não sei, assim, eu não gosto muito, não. Mais é o que a gente tem, né?
É, inclusive ela tá abrindo um PR lá pra fazer um ajuste lá no Developer Hub pra ativar o Mermaid, cara Porque o Mermaid não tá funcionando, ele tá mostrando como um código Eu tentei uma vez e não consegui, mas se você conseguir vai ser excelente. Não, mas tenta aí. Vou tentar então. O que que era? Eu não entendi. Sabe aqueles diagramas mermaid que você coloca, né? Code mermaid, né?
Ele renderiza no GitHub, mas não renderiza lá no Developer Hub Ah, precisa adicionar o plugin, tá?
então mas já tá o plug-in lá tá lá dentro pelo que eu vi ele falou que tem que colocar uma tag na raiz lá para ele de fato ativar o plug-in já tá aqui a referenciada tá no red
o mkdocs, o mkdocs você vai dizer quais plugins você quer usar
Ele não ativa por padrão Não, não ativa por padrão, você tem que especificar o que você quer utilizar Entendi
É, mas vai ser muito bom conseguir corrigir isso daí.
Se a gente conseguisse corrigir de uma forma que eu não precisasse atualizar os mkdocs de todos os repositórios. Então, essa solução aqui do PR que eu vou testar ainda né, por isso que eu não liberei ele Dá pra subir em stage pra testar, não dá? Ele tem uma mente de stage, né? Tem É que eu não fiz aqui, parece que tem até o Yarn Dev local, não tem? Mas eu não sei se rola local aqui, não consegui parar ainda pra ver
é porque eu justamente subi o teste de o teste do orquestrador cara, você conseguiu abrir a aba e aqui tá compartilhando, não tá a tela nossa, você abriu... Nossa! Cara, você fez uma coisa muito bizarra, eu vou te mandar exatamente o que você tá compartilhando. Eu tô vendo aqui já.
a alternativa do arco, que foi descontinuado.
Sério?
Ainda bem que eu não mudei o guarda já, tá puto. Ah, agora foi. Acho que agora tá o monitor todo. É, a gente tá vendo... Tá um pouco grande aí, mas onde que eu coloquei esse negócio? Acho que foi no DevExperience, tá?
Aqui ó, tá vendo ó, você tem que especificar o que você quer usar aqui, tá vendo? Ah, que bom! Qual que é as extensões que você vai usar... E aí você especifica, né? Porque assim, se você segue só o padrão, ele vai criar só o padrão lá do backstage. Mas, por exemplo, se você...
Essa estrutura aqui tá, inclusive, ela tá bem diferente do restante por causa que tá customizada. Não sei se você já entrado nessa tela alguma vez.
Não. Ah, mas esse... Tem HTML, tem tudo prontinho lá. Caramba, olha ele.
É bom saber disso, olha, não sabia desse... Ó, tá até aqui, ó... Ó, olha! Caramba!
Então, é por isso que tem que olhar ali tá, pra criar ou especificar o plug-in, tá, que você quer usar ali. Ah, boa. A extensão. Não, ela não vai tirar o sozinho, tá? Ah, ótimo. Valeu.
Vou fazer isso, vou fazer esse teste lá com o Mermaid. Boa. Fechou, valeu. Valeu pessoal, valeu.
inxazilii

---
title: core-component- tech alignment
date: 2026-07-13
datetime_madrid: "2026-07-13 14:19"
datetime_brt: "2026-07-13 09:19"
source: notion-meeting-notes
notion_page_id: 39ced3be185b811faec5f3d256e89403
notion_url: "https://app.notion.com/p/39ced3be185b811faec5f3d256e89403"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5677
raw: _raw/reunioes/2026-07-13_core-component-tech-alignment/notion-56e89403.md
raw_id: reu-2026-07-13-core-component-tech-alignment
---

# core-component- tech alignment

## Resumo

### Tarefas
- [ ] Renato testar atualização do Creditas Lab para v1.18.1 em staging no back-office
- [ ] Ajustar LibHttpClient para injetar informações de autenticação do usuário no Datadog automaticamente
- [ ] Trazer proposta de solução sobre persons
- [ ] Resolver questão de débitos com Edu e time de motores
- [ ] Matheus finalizar PR com correção do bug de duplo clique
- [ ] Habilitar edição manual de endereço e bairro na tab Resumo para casos de formalização
- [ ] Investigar e documentar feature de holdback/revisão antes de pagamento de contratos
- [ ] Renan escrever história com novos campos de dados adicionais
### Progresso
- **Correção de bug de duplo clique**: Matheus está corrigindo bug em widgets onde duplo clique gerava duas requests e retrocedia o usuário. Solução inclui debounce de 200ms e desabilitar botão até callback de oncomplete retornar
- **Abertura do fluxo new_account=false em produção**: Clientes que já têm conta na Creditas estão entrando na nova jornada. Renan e Vini identificaram comportamento inesperado com CEPs municipais sem endereço
- **Atualização do Creditas Lab**: Back-office teve problemas de crash (503) semana retrasada. Recursos foram estabilizados. Ajuste foi liberado no Creditas Lab mas não aplicado no back-office. Versão v1.18.1 agora disponível para testar
- **Melhorias no Datadog**: Implementada propriedade Allow Tracing URLs no front-end do Customer Journey para conectar RUM com APM
### Bloqueios
- **Uso de política como fonte de dados**: Discussão sobre princípio arquitetural importante - política não deve ser usada para consultar birô, coletar dados ou enriquecer dados internos. Política é apenas para tomada de decisão. Componentes devem buscar dados diretamente em APIs como Enfoque e Desempenho
- **Edição de endereços em operações assistidas**: Necessidade de permitir edição de rua e bairro em tarefas de análise de comprovante de residência. Desafio com versionamento de Person (V1 vs V2) - ao editar dados, precisa editar a versão referenciada pela aplicação, não a última versão, e depois atualizar a aplicação
- **Complexidade do workflow de atualização de Person**: Fluxo de atualização envolve múltiplos passos: pegar versão da aplicação, mostrar dados dessa versão, editar, gerar nova versão e atualizar aplicação. Microservice já tem solução, mas BFF e front precisam replicar. Discussão sobre criar mutation no Platform GraphQL para encapsular essa complexidade
- **Migração para Person V2**: Bloqueio para migrar para V2 devido a fluxos B2B e auto-fim que não passam por autenticação. V2 requer autenticação do cliente. Discussão sobre trazer dados para BFF e escrever com token do cliente como possível solução
- **Rastreabilidade no Datadog**: Falta injeção automática de informações do usuário autenticado no Datadog via LibHttpClient. Dificulta debug e auditoria, especialmente para identificar automações. Informações existem nos logs do back-office mas não no back-office platform
- **Trava de contratos antes de pagamento**: Time de risco solicitou revisão manual antes de pagar contratos de perfil ouro por desconfiança na política. Confusão sobre feature existente - mencionado delay de 3 dias vs trava real. Necessário documentar e esclarecer o que a feature faz de fato

## Transcrição

Galera, bom dia! Bom dia! Bom dia!
Beleza por aí? Beleza! Muito frio!
Boa!
Eu achei que o Marcelinho voltava hoje, mas ele volta amanhã. Bom, só contextualizando, a gente tinha alguns temas que eu fiquei de trazer uma proposta de solução, mas... por conta do feriado e na sexta que eu não trabalhei e não consegui avançar naquele assunto de persons, ta hora, minha ideia é fazer isso hoje, então não consigo trazer nada aqui sem aquela conversa que a gente já falou na quarta-feira, acho, quarta.
Aí eu queria ver com você, Matheus, você tem algum ponto para trazer, alguma descoberta dessa semana que vale a pena a gente trazer nesse fórum? Eu acho que tá tranquilo. Boa, eu acho que só uma descoberta rápida, é mais um bug mesmo que eu tô corrigindo, que é a questão do duplo click ali no...
botão né a gente não tava em alguns widgets a gente não tava deixando ele desabilitado e aí a gente tava gerando duas requests e Retrocessando o cara pra tela de eu, sabe? Mas eu já tô... já tô com uma... PR-drap
Oi? Acabou. Deixou o load... Oi? Deu uma travadinha, mas voltou. Alô? Voltou, voltou. Voltou. Ai, beleza. E aí...
Não, e aí, mas isso mesmo, eu acho que a minha ideia é, talvez, quando ele clicar, persistir o disabled e o loading até o... o idgage retornar um callback de oncomplete, sabe, pra não ter esse risco de ele não clicar duas vezes ali por uma questão de 3G um pouco ruim
Mas voltou aí, maestro, só deu uma travadinha hoje, um segundo agora É, meu Deus, tá travando muito? Que estranho Mas é isso Mas... E aí, caraca? Beleza Uuuuh Uma coisa que eu ia fazer aí é...
tipo, e colocar ali 200 milissegundos antes de enviar, fazer a request, tá? Sim. É uma forma também de não ter que gerenciar tanto o estado, de tipo, controlar o tempo inteiro, sabe? Putz, essa pessoa que não controla 10 vezes, sabe? Meio complicado, né? Mas se a pessoa clicar várias vezes, ficar clicando ali, né? Tipo, só vai contar a hora que ela para de clicar, né? Ou seja, já usou, tá? Claro, e aí tem o launch, desabilitar o botão, né? A partir do momento que eu reconheci, né?
Agora foi! Entendi. Não, deu pra entender, mas cê travou um pouquinho. É verdade. O carro tá estranho aí, cara. O Renato tá travando também. Caraca, velho. O Mid tá então, cara. Até logo. Né? Que doido ele É por isso que eu vou balançar de um lado pro outro Pra garantir que a gente tá em movimento Na conexão
Ah, você entendeu, né? Sim, sim, entendi. Perfeito. Bom exemplo.
É. Uma boa mesmo. Boa. É... Tem um ponto também que eu lembrei, desculpa, você vai falar. O mágico caiu. Cara, hoje tá estranho
Acho que ele fechou sem querer, na real.
Espera um pouquinho.
Caiu, né?
É isso aí.
Boa, para ir adiantando, você tem algum ponto, Aurélio, que aconteceu semana passada que você queira trazer, para a gente se preocupar ou dar uma olhada, começar a antecipar alguma coisa?
Tem uns pontos ali também sob débito, mas esse eu vou lutar com o Edu resolvendo ali.
A gente tá meio que tretando ali junto com o time de motores, porque a gente não vou usar política... Cara, esse é um ponto bastante importante que vai ficar no dia a dia, cara. Política não é fonte de dados para enriquecer dados, aqui, sabe? Tipo, a gente não deve usar política para consultar birô, coletar dados e enriquecer nossos dados internos, tá?
Então, sempre com esse tipo de coisa, sempre tem que questionar, a primeira resposta é não. E a segunda, sem insistir, aí a gente precisa marcar uma reunião e puxar uma reunião pra alinhar aí, pode me envolver, tá? Só pra você saber. Beleza. Mas é diferente de receber os corpos, ficar calculado via risco, sabe, coisas assim, tá? Mas não, tipo, vou apostar a política pra pegar os débitos de veiculagem.
Isso, a ideia é ser... a política não devolveu essas informações, é isso? A política é de tomar decisão, só. Mas a enfocar ali, pelo menos, não é uma política, mas é um driver que vai enriquecer essa informação, talvez. lá dentro da política para enriquecer, para enriquecer, para tomar a decisão. Não que eu vou utilizar o retorno, eu não vou consultar e focar, por exemplo, tem que fazer o autocompleto de dar a placa do carro, tá?
Eu não deveria consultar arquivo pela placa do carro para poder fazer autocompleto das informações do veículo, tá?
Então, por quê? Porque eu posso fazer com que o componente bada diretamente em Assets, bom, desculpa, diretamente vai enfocar para pegar os dados, assim como os Debits. Eu vou direto na Desampio pegar os dados, eu não vou usar o CRIB como intermediário.
Não, perfeito, são componentes específicos e o CRIVO é só validação, mas tem esses drivers que não estão no CRIVO que vão enriquecer essas informações, que é enfocar os APIs que você comentou. Isso, isso. São coisas diferentes.
Boa. Agora fica no radar aí, tá? Fechou.
E aí Mati, desculpa, a gente mudou um pouco de assunto enquanto você tava fora. Você tinha mais algum ponto pra trazer? Ah, cara, tô tentando lembrar aqui, mas eu acho que não. Eu tenho um que a gente teve um problema semana retrasada, aí eu não sei se o Aurélio teve alguma atualização, lembra do back-office que...
Começou a dar 15-3, crashar o back-office em produção e a gente ficou de analisar ou entender se era alguma coisa do IA-Factor fazendo alguma automação. A princípio normalizou, a gente estabilizou os recursos ali né, deu uma tonada nos recursos. Eu liberei um ajuste no Creditas Lab, só que eu não apliquei no back office para utilizar a versão do Creditas Lab.
que era aquela de tratar exatamente esses erros e não ficar no limbo, não se perder a conexão. Aí minha ideia é tentar trazer isso para o back-office. Eu só queria uma opinião de vocês, vale a pena a gente fazer o bump dessa versão de Creditas Lab num, não sei se é possível, num módulo específico do BackOffice ou pode aplicar em todos?
Deveria ser em todos, tá? É, deveria ser em todos, Renato. Tá bom, eu vou fazer uns testes em staging e a gente vai conversando assim que então. Boa.
Não, Aurélio, verdade, ainda não conseguiu para as últimas versões por conta que infelizmente a versão que eu tentei que é 1.15. ela realmente atrapalhava a nossa solução do security context, né, como header ali. Então, só que o Axels agora, ele tá na V18, eu acho.
Então acho que vale a pena a gente voltar nessa Thread e... Olha, já tá na 1.18.1 Acho que já dá pra gente atualizar mesmo Não, legal. Vou fazer esse teste. Eu vou ficar com a data, só pra gente não esquecer.
de vista, tá? Sim. Se não a gente vai ficar preso ali numa versão com falha de segurança, tá? Sim, demais. O outro do Predator Lab, eu acho que é aquela LibHttpClient, tá? ela tem que coletar, a gente já tem o circuito de context ali, eu acho que a gente precisa injetar
informações do Datadog automaticamente, do usuário, que está sendo autenticado. Assim como a gente faz, por exemplo, na lib do Spring Boot do Kotlin, a última versão, ela, por padrão, ela pega tudo que está no circuito de context, pega as informações do usuário que está acessando, né?
e enxerga automaticamente no expander do Datadog, tá? Assim como a gente estava fazendo lá em Persson, no Persson eu tinha implementação manual que permitia fazer isso, mas aí eu removi para uma implementação centralizada, né? Só que isso não funciona para...
para BFF, porque tem Node, tá? Então, o ideal é que talvez a gente ajustasse o HTTP Client ali, só pra ficar no radar, tá? Não precisa ficar fazer agora não, mas eu acho que é importante pra gente poder começar a analisar a rastreabilidade aí, tá? Quem que acessa, por que que acessa, sabe?
Tipo... Vai melhorar os debugs do Customer Journey, seja web ou widget, porque eu sei exatamente quem é o usuário que fez a request, consigo filtrar. E no caso do back-office a gente conseguiria também saber no Trace de uma forma mais fácil o que fez a request para esses endpoints aqui.
A gente já tem isso aí no log, tem essas informações, tá rastreado e tá no backoffice, mas não no backoffice platform. Hum, legal. E é um pouco difícil de cruzar as informações porque a gente tá usando o ID no backoffice, a gente usa o ID da sessão. da sessão do SSO para poder para a frente de auditoria e tudo mais, só que não funciona muito bem para auditoria do dia a dia de turbo chute.
Entendi. Olha o que a gente ficou ontem, Paulo, lá procurando. Puta, será que tem algum usuário com alguma automação? E a gente não conseguia distinguir.
Bora, é verdade. No run aqui, no Datadog, eu fiz uma alteração no lado do front-end no Customer Journey, que basicamente... É uma propriedade chamada Allow Tracing URLs, onde você especifica o domínio do back-end, onde o front vai requisitar. E aí o Datadog consegue fazer uma conexão na request, que é conectar o RAM com o APM, sabe?
Aí fica legal, pelo menos isso. Mas esse ponto é bem importante mesmo. Ele fazendo essa conexão, eu consigo saber, pelo menos o initial user dele. Lá na request da LAP, né? Lá para os nossos...
Nosso serviço.
Beleza. Bom, a gente abriu agora a new account false na jornada de produção. E o que isso quer dizer? Clientes que... pessoas que já tem conta na Acreditas, conta, no caso, em account, eu acho que em account de fato. Estou entrando na jornada. E...
E a gente tá acompanhando, acho que o Renan e o Vini pegaram um caso que, como é um CEP municipal, eu não lembro, tem uma questão de que um CEP não tem endereço de fato, né? Esse cenário deu algum comportamento inesperado ali, o pessoal ainda tá analisando o que tá acontecendo, mas, no geral, já estão passando tal hora ali pessoas com...
pode ter conta na Acreditas e eles estão entrando na nova esteira.
proposta nova, né? Isso. Sim, eles caem na validação, se existe alguma proposta e se não tem, né? Aí a Fortilô entrou no fluxo de Fortilô.
E aí é, perdemos os dados do formulário.
Isso, e criar uma nova versão na V1.
Não. Aí a estratégia da V2 seria reaproveitar a V2 nesse cenário, né? Isso, com a V2 a gente reaproveita a V2, tá?
Só que aí entra o ponto do...
precisa pensar que é... eu uso a V2, né, de jeito que está, se a pessoa não chegar autenticada. Mas se a pessoa não passou pela autenticação ainda. Ou seja, porque depois que a pessoa passa pela autenticação, né, é... Não, desculpa.
Antes da pessoa passar pela autenticação, eu não poderia pegar os dados do formulário e subscrever dados da V2. E aí entra naquilo que eu comentei contigo, que para conseguir escrever na V2, eu vou ter que trazer os dados para o BFF e enviar de volta para a Percy.
Ou a gente fazer aquela estratégia de um serviço confiável ali, né? De back-end. Ou um serviço confiável, tá? Mas assim, eu, nessa estratégia que eu tenho cliente na ponta, tá? Eu deveria não usar a estratégia de serviço confiável, eu deveria usar a estratégia de cliente sobre a recrutação de próprios dados, em que momento que eu uso a estratégia do serviço...
de confiança. Cara, quando eu tenho atualização de background, de coisas que deveriam ser de background, tá? Por exemplo, trust. Pra isso, eu poderia fazer uma exceção lá pra escrever que é uma person verificada. Eu poderia, o Alf poderia, supondo que o Alf escrevesse a imprensa, o Alf poderia escrever diretamente o person com os dados. O horror de uma política, né?
E essa política me devolveu um score muito específico ali, que eu precisava salvar esse imerso, talvez. Como no caso, talvez, do Pepe e outras coisas assim. Boa. Tá, então se eu tenho o cliente na ponta me interagindo, eu deveria simplesmente usar o cliente, tá? Boa.
Beleza. Bom dia. E aí Renan.
Cara, acho que a princípio eram esses pontos. Aí, aproveitando que a gente tem um tempo, Renan, você quer trazer alguma coisa pra gente? Discutir? Aqui é aberto mesmo, tá? Não sei se está rolando algo que a gente consiga definir da semana passada ali.
Muito em cima, né? Mas a gente pode ir conversando.
eu não sei se alguma coisa mais tecnologias que é mais negócio de campo tá pegando então tinha questão lá do pessoal fazendo Tentando fazer mais coisas do que uma tarefa pede, mas estava levantando alguns pontos A gente tem um problema de adição de endereço agora, a gente vai ter que permitir de formalização ali na tarefa de análise de comprovante de residência
altera o endereço. Aí tem um cenário em que eles precisam alterar só a rua, adicionar a rua e bairro, que é mais tranquilo, que vem o endereço já certo da pessoa, mas a rua e bairro vem correto. E tem um cenário que eles abriram pra gente ali, e o endereço é diferente, a pessoa escreveu um endereço, mandou um comprovante de outro endereço e a mulher falou que normalmente eles...
atualizam conforme o endereço do documento, mesmo que seja um endereço que não bate o CEP, por exemplo, eles colocam um CEP novo, aí eu não sei como que eles fariam se eles buscam no CEP direto, porque vai ser manual, não precisa ter nada automático ali.
Mas a gente não tem hoje um negócio que você bota o CEP, ele busca o endereço e preenche os campos, né? Aí ela teria que escrever na mão, poderia ter algum outro problema de cópia ali, teria que entender esse cenário como fazer. A gente tem o SAP API, uma plataforma interna que acaba caindo nos serviços externos que talvez poderia utilizar no back-office. Assim, eu digo que não tem pronto, né? Teria que fazer isso aí. Então a gente buscava o SAP API para um preencher automático.
É, a gente fez isso lá em Alto Fim, na formalização lá, na decisão, desculpa, na decisão assistida lá, né, como que chama? Eu esqueço sempre o nome lá, Aurélio. É o Portal de Isara. É, o Portal de Isara. Isso. É, se for algo que dá pra reaproveitar lá, porque as regras mudam, né, porque a princípio, a pessoa colocando 7...
Ele preenche praticamente todos os campos, porque ele é só um número e implemento pra preencher na mão. E aí a pessoa pega do endereço, né? Eu acho menos mal, se ela não tiver que fazer nada manual, digitar o endereço manualmente.
Isso quebra o processo de sessão.
Então, o ideal é que a gente não permitisse a pessoa editar os dados e endereços ali, tá? Claro. Mas nesse cenário que é só... rua e bairro, não tem o que fazer, cara, eles têm que colocar porque o próprio apelho de CEP não retorna Não, beleza, mas o ponto é, assim, primeira opção, a pessoa devia usar o CEP, tá?
para preencher o resto e depois ela corrige o que precisar.
Bom, mas a gente vai ter que deixar a CEP editável... é, é uma regra meio chata, ela arruma quando não estiver, né, quando estiver em branco, ou quando a pizza está pronta ou não. E todo caso que cair pra formalização vai ser desse, praticamente Porque a maioria dos casos que não passa na flex-residência lá É de cem no número, sete cem no número
Mas talvez, o ponto principal é, tipo, ele tá ali na decisão assistida, no compromisso de residência e tem a tab Resumo, né? Essa tab Resumo ela é usada, ela é importada de todos ali do pacote de application lá que foi criado, né? E aí é desabilitado pra edição, né? A gente não tem um recurso que ainda é possível, tipo, abrir pra edição e clicar em salvar, sabe?
Isso é fácil de fazer, né? É, foi uma decisão inicial de deixar assim mesmo, né?
Eu estava conversando com a Erika e a gente teve uns papos disso, né, edição de dados ali, nem operações assistidas, eu conversei com ela e aquela estratégia que a gente estava conversando, Aurélio. e ter uma aba específica, por exemplo, de endereço que puxa do componente principal de person e só demonstra nessas operações assistidas, então eles alterariam numa tabezinha específica de endereços.
E ela estava desenhando a experiência nesse cenário, mas não sei se ela conseguiu finalizar antes das férias dela.
Mas acho que num primeiro momento, cara, a gente pode só habilitar preencher na mão endereço e bairro, que é o que vai pegar mais casos. E deixa em aberto essa questão do CEP, pra gente fazer algo mais completo ali, tá? É, a gente só tem um problema hoje. Pearson v1, v2.
Se a gente editar hoje dados na Operações Assistidas, a gente tem que fazer aquele processo de atualizar a Person Download Application. Então, no BFF, Backend, a gente precisa tratar esses dados atualizados. É... duas, três vezes, entendeu?
na interface, deveria ser da Person, versionada da OneApplication, ou seja, tem que trazer ali. Aí, se eu edito os dados, eu tenho que editar a partir daquela versão que está sendo vinculada à OneApplication, que vai gerar uma nova versão, que depois eu tenho que atualizar à OneApplication.
É aquele esquema de eu não posso simplesmente bater na Person e fazer uma atualização. Eu tenho que fazer o esquema... Poder pode, né? Mas dentro do fluxo correto, né?
Então, mas o que você está me falando não é pela Persson, então, direto. A gente não tem o recurso na lápis para fazer essa coisa? Você edita diretamente em Persson, tá? Tá. Aí eu vou gerar uma versão nova. Sim, o ponto é que é a versão de referência que você vai editar, você não vai editar a última versão. Mas isso é um negócio que eu consigo fazer lá na hora de fazer o edit ali? Eu posso falar qual que é a versão que eu quero usar de base?
Poderia, tá? Dá pra fazer, é um ponto... Não é assim hoje. Isso, tem que pensar nessa estrutura no momento que for fazer, sabe? Não é um crude simples, tá? É só pra pensar no workflow, tá? Porque eu tenho que descobrir qual que é a versão da LAPI, mostrar os dados da versão da LAPI. É a versão de Paragon, na verdade. Isso, a versão de Paragon.
O Renato fez, o Renato fez algo pra isso lá, pra TP lá, não fez Renato? É isso, é mais ou menos essa pegada Mas o que você fez lá, ficou no alt-hash-loans ali no... Porque ele pega a versão de Person, ele recebe uma informação, ele pega todas as informações daquela versão de Person da LAPI, coloca o que mudou.
Criou uma nova versão de Persol e atualiza a LAP com essa versão de Persol. É, o que está a fazer, está ali no back-office, está...
Criar ali em algum app um faceio, tipo um guia da vida, que já receba todo esse workflow aí interno, tá? Ele chama, ele já sabe fazer o update, ele sabe pra onde que ele tem que mandar os datos, ele sabe também como ele atualiza a LAP depois que ele faz o processo, tá? Então poderia ter uma...
um gate ali, um client, que abstraísse essa complexidade também aí, tá?
Eu estou anotando aqui, bora. ali do back-office, e já saiba lidar com esse workflow aí, tá? Boa, você diz no back-office ou na LAP, de fato?
Porque é aquele negócio, na LAPA a gente não sabe como resolver ainda, né? Mas aí a gente deixa o processo do BFF, por exemplo, sabendo, olha, eu atualizei em março e eu sei exatamente onde que eu tenho que atualizar na LAPA. queijo também.
Boa. Cara, tem um fluxo certinho, é meio complicado da gente falar, tá, Mati e Renan. Mas, assim, bate lá, vem cá, sai daqui, vai pra lá, chega num cenário. Ele só é meio complexo mesmo, mas ele tem um... direcional. Mas por que que a gente não faz na LAP, Aurelio? Porque a gente não sabe como resolver ela ainda. Mas o que que falta ali? Porque a LAP poderia ter um recurso de atualizar a person da LAP. Ou é muita amarração entre plataformas? É, eu acho que é muita amarração.
e é isso que está me preocupando, sabe? eu não vejo assim, pode ser que a gente chegue um pouco lógico que a gente tem que chegar nesse cenário, tá? mas... esse cenário é o mais fácil que tem ele não me parece ser o cenário que... correto, né? É, eu tava pensando porque depois a gente vai ter, a gente já tem um cenário já para o cliente lá, né, que é o que o Renato já fez, que tem que fazer esse recurso, a gente vai fazer na minha pasta também. Daqui a pouco a gente vai ter edição de dados para o cliente lá na tela.
Eu vou ter o mesmo problema, eu vou ter que fazer uma atualização na Persol, eventualmente. Talvez vai rolar pra Asset também, não sei se a gente vai permitir trocar a placa depois e tal. Eu vou ter esse mesmo problema de eu ter que ir fazendo um e amarrar com a LAP depois que fizer.
E a gente vai ficar replicando, talvez, em lugares diferentes ali. Agora, pensando, é que a gente não faz todo o update, né, pelo Platform GraphQL lá, né? Mas se a gente fizesse tudo via Platform GraphQL, o Platform GraphQL poderia ter um recurso desse.
uma, uma, uma mutation dele lá tá, pra fazer, porque o back-office usa e o front-office usa hoje, eu só não sei se a gente faz todo o update, é isso que eu tô na dúvida, todo o update de dados também a gente tá fazendo pelo platform. Cara, sim, a maioria tem de ser pra lá sim cara, é...
A gente criou umas mutations lá dentro, sabe, então acho que... A gente tem dados adicionais em pixel, né? Que atualiza dados hoje, né? É, só que na época, infelizmente, esses widgets eu acho que foi feito via Rache mesmo. Ah, pelo fato de não ter tanto conhecimento ali. Não, mas não pode, né? Porque se a gente tá fazendo VResh, já poderia... Ah, não tem problema, porque teoricamente tá na sequência, né, hoje, ó. O fato de eu colocar os dados adicionais ali, ele vai pegar a última person hoje, se ele for atualizar direto em person, não tem problema, porque hoje é difícil de...
de acontecer de ter alguma interferência na person de outra fonte E no caso do Pix, se eu não me engano, o Aurélio faz um esquema diferente lá que ele explicou uma vez lá, pela lapa e tal Não é direto em person que a gente grava Pix Mas daqui a pouco, inclusive, a gente tem uma testemunha para colocar dois apartamentos. Isso, o PIX é saldo direto na LAPTA.
Boa. Então são dados adicionais e novos campos que a gente vai ter que incluir, que inclusive eu vou escrever na história agora aqui, que eu já escrevi. Boa. Comentando ali do back-end, Renan, a gente tem no microservice um serviço que faz isso que você está comentando para a gente colocar na lápis, sabe?
De encapsular a versão e fazer a atualização. O microservice já faz isso, acho que o ponto agora é a gente só replicar para o, como a Aurélia comentou, BFF front, para as duas camadas conseguirem fazer essa transição de dados. E a gente está discutindo de talvez utilizar a Person V2 no fluxo completo aqui, então essas soluções que a gente está comentando de ter esses recursos é...
curto prazo, mas a médium-longo a gente de fato usar a Person V2 e ter a edição de dados transparente ali quando o cliente está na jornada, sabe? não ter mais essa distinção de versão de Perso, quando o cliente já está autenticado, esse é o principal ponto. Se ele já está autenticado, ele poderia alterar os dados dele.
9.2. Mas a gente vai discutindo a... Eu entendi como que resolve o problema de sincronização da lápide, né? Mas o... enfim, acho que é coisa pra gente ver mesmo. Só fiquei na dúvida do microservice. Ele já faz, mas o BFF não passa, né? O BFF do front não passa pelo microservice, né?
Não, não. Ele vai pelo platform microfiel direto pro... para ter. Teria que ser um esquema, talvez, de uma plataforma, passar pelo microservice... É, né? É que a biblioteca é diferente. Acho que tem que ter a mesma funcionalidade no Creditas Lab, por exemplo.
Entendi. Uma... é bom. Vamos ter dois logos. Tipo Microsoft...
Ele replicaria o que a gente coloca no microservice e teria também no platform lá pra poder... Então, seria aquele som equivalente, quase que, né? Só que pra tecnologia é diferente.
Boa, beleza. Acho que é um é um problema pra logo, tá? A gente tem agora uma task que é só pra dados adicionais e vai ser o mesmo critério ali do patrimônio que a gente já sobe. Acho que não tem problema porque só vai ter edição do cliente, o cliente acabou de fazer e tal.
Não tem tanto problema. Talvez tenha problema com o return, mas enfim, não consigo enxergar nada agora aqui. Aí, quando tiver edição de dados, de fato, de vários dados do cliente, que eles querem trazer, essa edição para o cliente fazer... E aí eu tô falando de dados de persona especificamente, tá? Porque vai ter edição de oferta que não conta aqui. Mas quando tiver edição de person, tanto back-office quanto front, aí a preocupação muda, porque aí eu posso ter alguém atendendo no back-office, uma informação...
cliente pode alterar em tela também. Eu tenho que pensar bem em questões de versões, assim, né? Até pro front saber, né? Que isso já foi alterado, alterado é difícil. Se for preenchido no campo, por exemplo, eu sei, eu tenho que mostrar no front o campo que foi preenchido.
e mostrar essa sincronização entre os dois também, né? Não sei o quão livre vai ser para o cliente editar os dados, a gente não tem muito layout ainda para conhecer essa experiência, mas aí a gente talvez passe a ter esse problema de... ter que sempre sincronizar com a lápide.
A v2 simplifica um pouco, na v1 tem um pouquinho mais de trabalho pra gente fazer isso, que é chamar essas APIs do microservices ou do Creditas Lab, sabe? Hoje a gente tá na V1. V1? A gente usa V2... A V2 é usada a partir do...
Ah, eu jurava que a gente dava 100% V2 pra Perso. Não, hoje a nova arquitetura tá totalmente na V1. Só quando eu assino o contrato, acho que algum onboard... É, o que o Aurelio falou, o onboard de algum... O onboard vem lá pra Luanda. Aí tudo que foi feito ali ele replica na V2.
Isso, a gente não foi pra V2 ainda porque...
Tinha um ponto de indecisão que a gente ainda precisa estudar que é parcerias, sabe, pit-a-pit e tudo mais, né? Mas só pra você fazer o double check, tá? V2 era a data autenticada, você falou, né? Só estava rolando depois que eu autenticava... Autenticar não, é, autenticar usando.
Isso, aí a gente precisa resolver esse ponto lá, sei lá o número de formas de conseguir resolver esse ponto aí, né, que eu estava conversando antes com o Renato, né, de trazer os dados para o BFF, né. e fazer com que o processo lá escreva em parcel, com o token do cliente, a gente consegue resolver esse ponto aí. Por quê? Porque praticamente todo mundo passa por aqui existe.
Só que isso força, ou seja, é preciso garantir que no fluxo B2B todo mundo passe por autenticação. Aí tá, se a gente tiver algum fluxo de B2B que não passe por autenticação esse fluxo vai ficar parado na v2 porque o cliente não consegue avançar.
Por isso que a gente tinha segurado a questão do V2 por causa do B2B, tá?
E auto-fim, tá? Auto-fim também não, tá? Auto-fim também a gente escreve direto, dados impertos, com dados escrevidos logísticos, sem autodidicação. Não tem muito como abdicar aos dados do usuário, porque é sempre logística. É, então, só que aí a gente está acostumado com a plataforma que ela é toda amarrada na V2, sabe?
Esse que eu aponto. E aí, a hora que eu quiser mudar para auto-fim, eu não consigo. Porque assim, o ideal é que depois que a gente fizer a migração de auto-act aqui, tá? eu deveria requeirar um produto de autofim com uma certa facilidade dentro da nova estrutura.
Entendi, aí não dá pra gente amarrar na escritura com o V2, porque quando o diálogo for fino eu consigo usar o V2.
Mas é o problema que o Renato resolveu, ele disse que vai pensar numa solução.
Ih, tem dois horários agora. Nossa, foi isso. Fiz um culo, né?
Acho que o mundo tá sendo atacado. Sim, um ataque aí do DDoS aí. Não, beleza, aí a gente pegou a parte ali, Aurélio, que eu tô puxando esses casos de uso e pra ver se isso aplica e como a gente trata nos diferentes fluxos que a gente tá prevendo pro médio prazo aí.
aí é só queria aproveitando que você tá aqui aí um pouco mais de negócio tá mas ali a gente na semana passada né a gente tá passando nos novos O de account tá entrando, tem a parte de vistoria lá que o pessoal tá fazendo, os componentes que o cliente tá preenchendo as informações e passando para operações assistidas.
E a gente tá com trava em contracts por conta da variação que a gente quer fazer antes de fato liberar. Isso tá rolando?
Cara, a gente teve um contrato fechado essa semana, acho que foi antes lá que a gente falou com eles, né? Eu não vi se teve outro depois. Tem até um no canal, tá tendo o Datadog alertando ali. Ele alertou na sexta. E ele alertou no final de semana. O tio de verbalização tava com receio, Aurélio, de passar como perfil ouro.
Só a política, depois a gente preenche as tarefas ali e passar pela política e pagar direto. Eles estavam com receio de pagar alguma coisa incorreta. Um dos lindes que passa é a análise manual. Exato, ele estava com receio pela política de contrato, uma desconfiança lá, não sei porquê, cara. Acho que teve alguma discussão de débito aí que acho que deixou eles meio desconfiados lá de que a política talvez não estava...
não estavam pegando tudo que tinha que pegar aí expliquei, expliquei, expliquei mas a galera ficou com receio ainda, aí o Risco ficou com receio aí eu falei, beleza, vamos... eles deram a trapa de novo eu falei, beleza, então vamos ligar a trapa Aí quando chegar no contrato, eu mando pra eles, eles olham o contrato lá depois da assinada, né? Antes de pagar. Pra eles só darem o ok deles. Foi um combinado ali. A gente tem um canalzinho que a gente tá...
alinhando sobre esses problemas lá, mandaria nesse canal, ou direto pra alguém pro Corê mesmo ali e eles olhariam, tá? Então tem esse probleminha. É, né. Pega o nome dessa feature.
que a gente tem que dar uma double check antes de pagar, documentar esse negócio, mas pega a pessoa que falou esse negócio que existe e olha o que configura esse negócio e quer porque assim, cara, no começo do ano eu fiquei tretando eternamente com o BSP, com o time de risco e tudo mais, falando que existia uma feature pra fazer isso.
Porque a gente usou e se consignado, né? Cara, e todo mundo falava assim, não, não existe, não existe, não existe.
Aí de repente o nada surgiu e assim, agora existe... É, o Renato falou disso também, que Consignado era feito assim, aí a gente perguntou pra galera lá, não, Consignado não era feito assim. Como é que era? Explicaram pra gente lá, falaram que consignado, na verdade, era uma feature que dava um delay de três dias pra apagar, não era uma feature que travava Ficava três dias de delay. Então, hoje, na prática, eu não sei o que é a feature, de fato
Mas é o time do Renato lá, que faz pra nós, mas a gente tem o Curly agora ali Agora eu tô na dúvida se ele para mesmo e não paga, ou se ele segura os dias A gente tem que ver o que acontece nesses dias aí, porque alguém dizia que não tem essa possibilidade de novo.
É uma trava no estado, ele não paga o cliente, o contrato não foi nem onboardeado, nem roubado. É nossa trava ou é BSP que faz isso? É contra, foi um depara em contra, mas pra gente testar a nova arquitetura. Não para ser uma feature de fato.
É mais um paliativo ali.
Ó, se pegar aqui últimos dois dias, a gente vai pegar sábado e domingo, vamos ver se tem algum... Ah, mas vocês não estão vendo a mensagem do Rotodog ali no canal? Ah, a gente teve uma ombragem aí... É esse esse o único que tem. Não são dois, né? Um na sexto e outro no na quinto. Fechou agora.

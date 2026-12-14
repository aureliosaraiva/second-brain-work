---
title: Eduardo / Aurelio
date: 2026-06-16
datetime_madrid: "2026-06-16 11:00"
datetime_brt: "2026-06-16 06:00"
source: notion-meeting-notes
notion_page_id: 381ed3be185b8169b328f6350b77d4e6
notion_url: "https://app.notion.com/p/381ed3be185b8169b328f6350b77d4e6"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 9573
raw: _raw/reunioes/2026-06-16_eduardo-aurelio/notion-0b77d4e6.md
raw_id: reu-2026-06-16-eduardo-aurelio
---

# Eduardo / Aurelio

## Resumo

### Tarefas
- [ ] Alterar o PR de Asset para usar ID como referência para débitos (em vez de Renavan)
- [ ] Revisar PRs de Asset conforme forem sendo enviados
- [ ] Ler o documento sobre integração de FGTS e salário em Asset
- [ ] Responder ao Sérgio sobre a viabilidade da etapa de consideração
- [ ] Implementar estrutura de débitos em Asset para uso do time de AI Factory Backoffice e esteira de AutoEquity
- [ ] Configurar controle de permissão para endpoint de pagamento de débitos
### Progresso
**Integração FGTS e Salário em Asset**
- Reunião sobre integração de dados de consignado (FGTS e salário) em Asset com prazo de uma semana
- Consenso de que dados devem estar centralizados em Asset, mas preocupação com qualidade dos dados e débito técnico
- Decisão de usar estrutura V0 temporária (1 registro por solicitação) ao invés de modelo estruturado unificado
- FGTS e salário não são bens (assets) tradicionais - são dinâmicos e específicos por empréstimo
**Gestão de Débitos em Asset**
- Time de AI Factory Backoffice desenvolvendo pagamento automático de débitos para AutoFim via integração com Zapay
- Proposta de usar Asset ID como referência para débitos (não Renavan), funcionando como sub-recurso
- Asset terá endpoint para consultar débitos a partir de fornecedores externos (Zapay)
- Mesma tabela pode ser usada para V0 e V1, com clareza de que V0 não garante unicidade
**Etapa de Consideração**
- Sérgio propondo "etapa de consideração" - simulações de múltiplos produtos com mínimos dados antes de criar application
- Três momentos identificados: usuário anônimo (pré-application), tela de proposta, e refluxo durante formalização
- Arquitetura atual suporta o workflow, mas limitador é modelagem de crédito no Crivo
- Foco em experiências conversacionais (WhatsApp) e multiproduto
**Migração AutoFim**
- Discussão sobre possibilidade de migrar AutoFim para nova esteira (similar a AutoEquity)
- Principal diferença: AutoFim assina contrato antes de formalização, mas time de Contract separando esse fluxo
- Poderia ser priorizado no início de 2027 se AutoEquity completar migração em 2026
**MCP e Autenticação**
- MCPs para componentes principais (Loan Application, Person, Asset) estão prontos mas aguardando camada de autenticação
- Autenticação deve funcionar igual Kong (JWT, Secret Contacts)
- Quando definido, haverá força-tarefa para criar MCPs em massa
**Observabilidade e Traces**
- Proposta de injetar automaticamente informações de Security Context em todas aplicações via filtro no Authentication
- Objetivo: padronizar propagação de usuário inicial e atual nas requisições
- Front-ends em Node não propagam automaticamente (exceto novas apps usando tp-client)
### Bloqueios
**Time de Asset reduzido**
- Time de user assets tem apenas Kido e Gustavo para suportar as mudanças
- Dificuldade em ter suporte adequado para implementações
**Expectativas sobre Asset**
- Risco de expectativa errada: pessoas de fora de engenharia esperando visão centralizada quando dados de FGTS/salário estarão duplicados por solicitação
- Dados não serão reusados entre empréstimos (não haverá cross-sell)
**Modelagem de Crédito para Etapa de Consideração**
- Dificuldade e tempo necessário para criar/modificar políticas no Crivo
- Necessidade de políticas funcionarem com dados mínimos e opcionais
- Alternativas: tabelão com valores padrão ou modelo de preço dinâmico
**Complexidade do Consignado**
- Falta de pessoas com conhecimento do contexto
- Sagrinha (regra) complicada
- Mapeamento da esteira não está claro
- Levará no mínimo 3 meses para validar primeiro teste
**Aquisition como Gargalo**
- Código centralizado no monorepo despadronizado
- Times não têm autonomia para mexer no código
- Dependência constante do time de Aquisition

## Transcrição

E aí, tudo bem?
E aí, escutando? Estou escutando. Beleza. Olha, tem um negócio novo aqui. Pergunta ao Gemini. Tão onde? No mítico
Posso fazer pergunta por terminar aí, enquanto eu falo com você?
Achei.
Será que isso serve para entrevista, tipo, o cara perguntar assim sobre alguma coisa de arquitetura e eu vou lá e ele dá a resposta para mim?
Eu pensei um cenário, sei lá, a pessoa chega bem atrasada, aí você pede pra ele resumir até agora, né? Ele deu uma sugestão aqui.
Trabalhando no Fundo Horário Europeu, hein? O que você acha?
Ah, é meio confuso porque se for pra fazer horário do Brasil é ruim, né? Que cê fica até tarde aqui. Cê tá quatro horas na frente, não é só. É. Ah, igual vocês, não é? Não. A que horas é aí? Vamos ver. É que no PC ainda está o horário do Brasil, né? São 10 horas aqui. Ah, tá. Aqui é 11 horas.
Nossa, mais ainda. É, por isso que você tá quatro horas na frente, né? Eu tô cinco. Caramba. É, tipo, pra mim, tipo, é... 5 da tarde, meio-dia, né? Você vai até o que, umas 9 horas, então? Não, eu vou... Cara, 7 horas, eu vou até as 7 e no máximo até as 8.
Tenho que ir aos petos.
É, isso não é complicado, aí se eu for produzir até de novo...
É, mas o que eu fiz ontem, eu trabalhei de manhã aqui na Europa e, tipo, manhã e de tarde, aí o fim da tarde aqui eu saí Só que o fim da tarde aqui era as duas horas do Brasil, aí eu saí e depois eu voltei que já era fim do dia do Brasil, eu trabalhei mais um pouco.
aí é meio confuso, porque por exemplo no computador aqui da empresa tá o horário do Brasil ainda Aí cê, sei lá, pega o celular e é esse horário daqui, né? Aí é uma loucura. Mas cê já deve tá acostumado com isso. É, o meu... é que eu quase sempre tô com o Temuco está aberto, né?
Então tem um horário do Brasil e da Espanha, aí eu consigo me orientar. Aí todo o restante dos horários aqui é horário da Espanha. só que aí eu meio que já sei os horários com relação ao Brasil, mas é estranho, sabe?
É, mas pra necessitar pontualmente aí, né, acaba não vai fazer muita diferença, assim, porque não vai criar rotina, né? É só as semanas, então. Pior é quando você tá na rotina aí, e esse negócio de trabalhar até mais tarde aí complica, né?
Que vira e mexe, o pessoal deve ficar de chamada pra reunião do que seria umas cinco horas no Brasil, aí pra você já é muito tarde, né? Cara, o pessoal nem me manda mais reunião pra cinco da tarde, tá? Tá. Aprendei. Cara, no máximo o pessoal coloca reunião aqui. Espera, eu vou dizer minha agenda aqui, né? Cara... Entre 3 e 4 horas é o último horário que o pessoal coloca reunião pra mim.
Então, dificilmente tem alguma coisa além disso. Hoje vai ter algum treinamento com a Zupi? 4 da tarde do Brasil. É, então, eu tinha até aceitado, mas aí depois eu vi o horário... Não vai não. Não vai rolar.
Mas o que é que vai ser isso? Você sabe? Não faço ideia, cara. Acho que é tipo uma live talk das roupas e vendendo algum produto. É. E aí a galera vai vender alguma coisa pra gente, ou vai afeitar, né? Mas eu acho que esse caso foi o Rodrigo, que é o manager aqui, que foi atrás, assim.
Tchau.
Ele disse que a gente tem a Azupi com, acho que tem time ainda que tem pessoas da Azupi e a Azupi tem um monte de ferramenta e tal. E ele gosta de ter a proximidade com o fornecedor, aproveitar a solução do fornecedor, etc. Eu acho que ele que pediu para ele se fazer em uma apresentação.
A gente tinha uma equipe de IKEA, da ZOOP, um benefício também.
Agora é só o saminho.
E ajudou, né, com os casts? Cara, ajudou, ajudou, cara, assim, bastante Apesar de que, tipo, eles ajudaram com o testing to end e tudo mais, né O testing to end não funciona mais hoje em dia, né, o pessoal meio que abandonou, né Mas o bom é que, mesmo fazendo o trabalho manual, a gente testar fluxo e tudo mais, eles pegaram um monte de erro na interface.
E a gente faça, a gente fluxa, então eles começaram a testar um monte de coisa, né? Pro lançamento é importante, né? Um produto novo.
Eles testavam na mão e eles criaram um negócio automático, fizeram os dois. É, eles criaram um negócio automático e aí eles começaram a rodar... parcialmente na mão, uma parte manual, uma parte automatizada, né?
Tá passando, é misto, né?
E aí, como foi a reunião?
Ah, então o ruim é que já começa assim, né? Ah, tá falando lá o negócio de aça de conseguir nada, né?
É isso, né? É, isso. Já começa assim, ah, a gente tem uma determinação da data prévia e tal e semana que vem já tem que estar no ar e funcionando. Aí isso daí já restringe muita coisa, né, de como vai ser feito Mas eu acho que, no geral, as pessoas concordaram que isso tem que estar em acid Porque...
O positivo estratégico é o que a gente quer, né, ter tudo isso centralizado, na visão de um mesmo cliente. Só que aí eu levantei os pontos, né, que... Pra gente, mais ou menos assim, pra gente colocar em asset, a gente tem que colocar do jeito certo. Pra gente não ter o mesmo problema que a gente tem nas versões antigas, que os dados são inconsistentes, não confiáveis e tudo mais.
E aí que eu tinha bastante receio de a gente fazer isso correndo, sem se preparar muito bem, e isso gerar um débito técnico. Aí foi o número 9 no beito pro pessoal de Etiácio, você lembra? pode adivinhar que esse tema é e é difícil porque ao mesmo tempo não tem assim um time que vai conseguir suportar e ajudar isso né
E o time de user assets ali, pelo que eu entendi, sobrou o Kido só, e agora tem uma pessoa de alto lá que é o Gustavo, que foi ajudar, então é um time que tá bem reduzido também.
Mas aí a gente combinou de, parece que uma pessoa, uma coisa que eu achei ruim é que isso vai impactar a Luan também né, porque quando faz o onboarding hoje Luan... para Altenholm ele já espera o Acid e aí ele carrega os dados de lá. Uma vez que não vai estar em Acid, provavelmente em Loa, ele vai ter que consultar um lugar diferente também.
Mato, aí a gente fala, ah, acho que ainda é melhor fazer fora, talvez do jeito que eu tô fazendo a gente já vai supervisionando pra não nascer algo muito diferente pra depois a gente trazer pra Asset. Apesar que eles disseram que parece que é algo bem simples, assim, sabe? Você fala que um hábito é, sei lá, o FGTS e aí tem um valor só, tipo...
Eu me entendi, não vai detalhado, tipo, as empresas, data, enfim, aí tem uma pessoa de Loan que fez um desenho de como que poderia ser essa integração. Eles mandaram lá um documento, eu não li ainda, mas eu acho que se eles escreveram algo baseado em atleta, é mais ou menos como funcionava V0, do tipo, ah, isso é aqui o endpoint que a gente cadastra e pronto.
É, que é basicamente isso, e eu sempre tenho uma relação de 1 para 1, ou seja, é sempre um asset. Pra um empréstimo. E aí que tá, não é um asset pro personal. Esse que é o ponto, né? Ééééééé... Porque... A cada solução de empréstimo em que a pessoa peça múltiplos empréstimos, eu sempre vou gerar um novo FGTS.
uma nova informação com um novo valor, então é uma informação complexa, porque ela é dinâmica, eu não consigo simplesmente criar uma, como por exemplo um veículo. E dizer que o veículo agora é um bem, né? O asset não é um asset, eu tô subindo o valor todo mês.
Eu posso fazer um financiamento, baixar o valor, posso fazer um monte de coisa, então é meio que, eu tô criando um asset muito mais pra fazer um vínculo ali, sabe? É a mesma coisa, a gente tem que falar de salário também lá. No final o salário sempre vai ser de 1 para 1, a cada solicitação de préstimo eu tenho um asseto diferente.
Quase.
Então, mas, principalmente as pessoas que são fora de engenharia, quando a gente fala que vai levar essa formação para a ACET, eles têm a visão diferente, assim, eles querem que, por exemplo... Para esse CPF quais são os assuntos dele, aí apareceram lá, ele tem um veículo, ele tem uma casa, e esse é o salário dele, e aí na visão do salário isso poderia ter até um histórico do tipo, ele já teve um salário de 10, agora é 15, agora é 20, ou seja, seria de fato o registro da pessoa.
e que com o tempo isso vai evoluindo, e eu acho que até daria pra fazer, só que tem que pensar bem, tipo, da onde vem a informação, como que a gente atualiza pra manter o histórico Porque nesse caso que você falou aí, seria igual, faz uso da V0 hoje, vai lá, cria, é algo meio que temporário e tudo bem Mas se for pra ter algo consistente, do tipo, eu tenho um único lugar que eu tenho a representação do FtTest na pessoa X Esse dado pode alterar, mas é só nesse lugar
Aí teria que criar algo na v1 e teria que ser bem pensado em como o dado é atualizado e tudo mais É, então, minha visual é que é a mesma coisa, seria o equivalente da v0, tá? pra salário e pra FGTS, né? Tipo, eu não consegui encontrar uma correlação dizendo que eu vou ter um asset
por único, né, pra pessoa, sabe, e eu vou estar atualizando essa informação, né. Porque a cada associação de prédios, cara, o salário pode mudar, a margem de uma pessoa pode mudar, é tudo tão dinâmico, tipo, e acaba que entra num fluxo que...
Asset não é um bem, salário e FGTS não é um bem. Ele é uma fonte querendo.
Só. Se a pessoa perder o emprego, esse negócio já é. O EGTS é um pouquinho mais estruturado. Mas no final do dia eu, assim, perdi. Não tem como retomar.
Então, a gente estaria usando o ACID, muito para manter o workflow do que a gente tem nas nossas esteiras ok, meio que compatível, mas no final do dia, o salário não... Sabe é que não é um Asset, é um GTS também não.
É, talvez o salário deveria entrar na conversa que a gente está adiando, que é sobre renda, né? Sim, inclusive renda familiar, né? Mas eles até comentaram que o salário tem um processo de retomada e a gente não gerencia. Existe algo assim pra conseguir nada?
Assim, tem a retomada, mas é de um perceptual. Eles nunca podem liquidar o empréstimo inteiro com o salário da pessoa. Ou seja, tem uma margem de 30%. E esse 30% é compartilhável com todos os outros descontos que a pessoa tem, mesmo numa rescisão. Supondo que a pessoa recibiu o contrato, tem que pagar a multa e tem que ir lá para receber de rescisório.
Ainda assim, eu só posso descontar dele de 30% como partilhado. Sim.
Então, não existe forma de cobrar, né? Assim, tem um ponto ali que eles comentam, que é de se a pessoa... A pessoa sai de uma empresa, foi pra outra, ela pediu demissão ou foi demitida, e ela é recontratada. Pelo que eu entendi, dá pra recriar o vínculo do empréstimo que a pessoa tinha com o salário com um novo vínculo precatístico.
Aí, ou seja, eu passo a descontar da margem da pessoa, as parcelas no momento que a pessoa fez o empréstimo. Agora, tirando isso... Não tem como, o próprio processo legislativo não permite, né?
Mas assim, no fim da reunião, dado que é um prazo bem curto, a gente falou que talvez faça mais sentido o consignado fazer algo dentro do próprio sistema, ao invés de asset. e depois ser evoluído, mas assim, e for usada essa estrutura de um registro por solicitação sem ter nenhuma pretensão de ser algo estruturado, tá só na vez zero
Talvez até daria para o pessoal mapear algo simples assim, eu só tenho receio dessa expectativa, sabe? A partir do momento que você falar que esse dado está em Asset, as pessoas acharem que é uma visão centralizada e não por solicitação. É, assim, cara, tá em ácete, é que nem um veículo de alto refim, e alto fim, tá em ácete também. Mas não é uma visão centralizada, eu já tenho duplicidade em toda solicitação, né?
Mas pelo menos tá no ponto único o problema, sabe? O que dá pra fazer é tipo, associar lá em Asset e lá o Persson. Não lembra se tem o Persson em rede de relacionamento? Tem uma estrutura de dono lá, acho que daria pra usar sim. Então, aí vincula o person ID a solicitação pra depois, né?
Pelo menos associar que eu tenho 20 assets cadastrados de FTS e eu consigo recuperar todos eles, né? É. Poderia, sabe? É relativamente simples fazer isso na V1, né? Basicamente é criar um tipo novo e um esquema novo. é que na v1 eu acho que na v1 a gente deveria ir pra um caminho que era... ah, desculpa, não, desculpa, a v0 é, isso é, aí dá pra reaproveitar os endpoints que tem lá e pronto
Porque tem um objeto lá que é o AssetDetail que você pode criar uma especialização com o que você quiser, então... E, na verdade, se foi só realmente você falar assim FGTSValor... o valor ele já tá na base do objeto, você não precisaria nem especializar ele então não daria pra usar é então, porque assim, e aí a gente fala de ter GTS-8 né
Mas a equipe é uma agente assim, como é que eu gerencio isso? É uma questão... É um ponto de discussão que a gente não teve, sabe? como que eu crio um asset do tipo FGTS que seria compartilhado em vários empréstimos. Então esse é um ponto que a gente não sabe como gerenciar, a gente não sabe o que fazer com isso.
É, a Gabi disse que todos esses dados de salário, FGTS, eles nunca seriam reusados com outros empréstimos, não vai ter um Crosstel, não vai ter nada disso. Talvez a ideia, pelo menos para agora, de ter centralizado é só para facilitar alguma exibição, algum controle de todas as informações que a gente tem desse cliente.
Mas assim, eu talvez irei por esse caminho, mesmo que se é só pra guardar o valor ali, cara, só criaria o asset lá mesmo com o valor do tipo FTS, né? e centralizaria lá dentro mesmo da...
por ter acesso a essas informações.
E aí o pessoal vai envolvendo esquema ali, conforme vai cadastrando. Melhor que criar uma base de dados paralela. Não, a coisa que me pegou é fazer a Lohan se integrar com outro serviço, sabe? Então, se ele continuar só com o asset, já reduz isso também. Eu vou ler lá o documento que eles tinham escrito. Talvez eles tinham pensado em algo parecido, assim.
É porque, cara, usar o Claudinho ali pra criar esse esquema de FGTS é... deveria fazer isso aí em algumas olhinhas. Sim.
E ainda falando de asset e o negócio lá dos débitos, você entendeu o problema que a gente tem hoje, dificuldade de relacionar os IDs com débitos? É, eu entendi lá, cara, eu até provei lá, mas é que a gente só tem o débito, né? Quando tem o Renatão? Não, isso é uma proposta, porque assim, é... Se a gente... Primeiro, existe uma dificuldade de estrelar um ID, porque os IDs de V0 não tem nenhuma garantia, né?
Você pode ter o mesmo veículo em ID diferentes, o mesmo ID pode representar veículos diferentes, ele começa e vai mudando, isso acontece em auto, inclusive, aí você fala assim, putz, não posso confiar no ID. Ou você cresce um para um e nunca reaproveita, né? Mas se você quiser ter uma visão, fala assim, ah, eu quero realmente ter uma visão centralizada de débito de um mesmo V.I.
Aí vai ter que abrir mão do ID e aí para representar o veículo, aí você tem lá, você pode representar por placa renovou o chassi. O problema da placa é que ela pode mudar, né? Tem os veículos ainda que podem mudar pra formato Mercosul e aí você vai ter que tratar essa questão aí. Aí... o Renavana é algo que muda.
O chassi tem casos raros que podem mudar, então seria uma proposta de, tipo, usar o Rennavant como é a chave de débito, mas traz essa restrição, que, tipo, tem alguns casos, por exemplo, na esteira de alto, assim que você cria o asset, você não tem o Rennavant.
Porque é uma consulta mais cara, você normalmente tem depois que você anda na linha da crédito Então ficaria com essa restrição, você só conseguiria armazenar débitos uma vez que você tem um renavante Mais uma dúvida. Hoje a esteira é de alto fim e ela já consulta adeptos hoje, ou seja, se N vezes para o mesmo veículo.
Então, mas aí, será que a gente não pode manter dessa forma a parte de débito dentro de asset? e usar o adidiacite como referência e não o renavan, porque eu entendo que esse problema vai estar só em autofins durante esse processo, que eles ainda estão usando o P0.
mas a AutoAcket estaria já com a visão centralizada usando o ID, mesmo que o mesmo veículo consulte várias vezes. em alto fim, e que é algo que já acontece, o ponto é que eu só estou centralizando, de certa forma, dentro do mesmo serviço. Você vê algum problema da gente duplicar essa informação?
Porque já tá sendo duplicado o veículo, né? É, então assim, na vez zero, poderia até virar um sub-recurso, ou seja, atrelado ao AcidID de fato. É, nos dois casos, né? Deixaria só como um subrecurso, a diferença é que V0 não garante que é o mesmo veículo e V1 vai garantir. Isso.
Porque, tecnicamente, é a mesma coisa que a gente já tem hoje, né? Então, eu só tô centralizando o audioarmazém dessa informação, né? A galera já tá duplicando isso, né? Aí a gente criaria uma tabela pro versão, né? Uma pra V0 e uma pra V1. Mas não, aí poderia ser a mesma tabela.
Porque a probabilidade do ID se chocar, eu acho que é baixíssimo, né? Sim. Aí você, a partir do ID, chega no débito. a partir do dia de hoje eu chego no débito. Igual fez os recursos de notas lá no application, né? É, nota, análise, né? Essa estrutura tá toda baseada em...
Não é GDLaw, né? Acho que pode ser. A gente só fala que enquanto está usando a V0, você não vai conseguir ter uma visão única e pode ser até um incentivo para migrar depois. É, analiticamente, o pessoal consegue computar essa informação depois, né? Sim. Tipo, unificar vários assets ali pela placa, ali na van, né, e unificar.
Sério?
É o único problema por enquanto. Porque eu acho que, cara, se a gente fizer a esteira de alto-ecage ali e tá com um novo modelo... Pô, cara... Para mim deveria ser simples a gente migrar o autofim, inclusive, sabe? Acho que a gente não precisaria nem se preocupar em... Ou vamos migrar o ecossistema de autofim para usar os componentes. E sim...
Vamos configurar o autofim dentro da nova estética. Porque os componentes, teoricamente, são os mesmos.
Então, o que tem de diferente de AutoFim para AutoX, além do parceiro mandando o VIP e a informação? Acho que a maior diferença é que eles assinam o contrato antes de fazer formalização. Tá, mas e se a gente resolver esse ponto ali, porque o time de Contract já tava tirando essas barreiras ali, né, pra permitir orquestrar?
A assinatura, desembolso, política, gravame, né, pra não ser um fluxo contínuo, a assinatura ele faz o processo inteiro, né? É, tem que ser separado. Se eles separarem isso, né, se eu entendi bem, eles já separaram, tá? E o time tá agora pra colocar isso no orquestrador.
Eu conseguiria jogar a biometria e a documentoscopia para depois da assinatura do contrato.
É, acho que é isso e só aquela questão, né? De alguns dados que alto fim hoje precisou salvar, teria que conseguir representar na Lua Application V1, mas Eu acho que são alguns detalhes só. É, mas daí eu acho que também a gente tem que ver quais dados realmente a gente precisa representar, porque talvez às vezes a gente não precise mais, né?
analisar, caso a caso, mas acho que talvez não deve sobrar muita coisa de dados adicionais. Talvez referência, é referência ao logista e isso deve estar no sistema de autofio.
Sim.
É, cara, talvez a gente nem precise fazer migração de V0 pra ver um câmbio. É só recriar o produto e reconectar. Claro, não é uma tarefa de uma semana, né, mas... é mais simples e unifica a esteira de alto équiote e alto fino.
É, mas não tem nenhum plano pra mexer em Alto Fim, né, acho, sobre a nova esteira. Ainda não. Mas poderia, cara, se a gente chega ali que... É que assim, esse ano eu acho que é difícil, tá? Mas se a gente quiser completar realmente a migração de autoéquio até o final do ano, cara, no início do ano que vem, poderia priorizar o autofio tranquilamente.
É, ou é consignado, né? Um dos dois.
É, é coisa que eu aconselho a galera a fazer esse ano ainda, tá? Ah, é? Pelo menos é uma parte.
difícil vai ser homem porque não tem pessoas com conhecimento o contexto e tem uma sagrinha meio chata não aparece e não tem ninguém mapeado Não tem mapeamento claro da esteira. É, então. Que... Fora que vai levar três meses, no mínimo, pra poder ter o contrato assinado pra validar o primeiro teste.
Esse áudio tá demorando, imagina a home, né? É, a gente já teve uns dez, eu acho, não, um pouquinho menos de dez. Assinou um contrato ontem, parece, de novo.
Tá, então eu vou mudar lá o PR de Asset, que eu acho que esse é o que dá mais discussão, que é a estrutura base, porque aí depois os outros vão ser só os Endpoints, só, algo mais simples. Mas só recapitulando, o que o time lá de AI Factory Backoffice está fazendo, né? Na esteira atual de autofim, eles vão consultar os déficits...
E aí eles vão fazer o pagamento automático. Eles estão desenvolvendo integração com as ATV e ATI. Aí vai ter algum momento lá que eles vão pedir pra pagar. Aí o que eu tô adiantando é pra que essa solicitação de pagamento seja feita por asset e não que Autofim vai no sistema das APIs e fala, vou pagar, sabe?
Quem que vai alimentar Assis com os Dead? Então, vai ser consultado também das APs. Mas é a partir de ACID ou vai vir externo e a gente vai chamar o IPA? A partir de ACID. Porque aí a gente teria um endpoint lá, tipo, consultar a debit. isso porque a ideia era ter dois fluxos ou você consulta direto de um fornecedor externo que esse fluxo a gente escolhe o fornecedor que no caso da API consulta
Ou que talvez a gente usaria num primeiro momento para nas esteiras novas é pegar esse resultado a partir de uma política que já vai ter o resultado. Mas a partir de dentro do diácito também, né? Isso. Sempre a partir. Ah, legal. Porque eu acho que esse é o ponto importante. Eu acho que a gente não deveria coletar fora, né, e ficar fazendo debaixo de valor para cadastrar, né?
É muito perigoso alguém mandar lá um post falando, ah, o dev testivo, né? É, então... Não só isso, né, mas eu acho que a gente acaba duplicando, né, porque autopin vai ter que fazer isso e depois autoactive vai ter que fazer a mesma coisa. Ou seja, eu vou duplicar a operação E assim, na esteira de alto fim, eles poderiam pegar o resultado da política Mas eles falaram, não, a gente não quer porque...
O que vem a partir lá do CRIVO é um dado atualizado, porque a ZAPEI informou a gente, então a gente quer consultar direto na ZAPEI. A gente falou lá, mas isso pode gerar um custo adicional, e eles falaram, ah, tudo bem, a gente vai fazer assim. Ah, pra mim, eu acho melhor também Melhor, porque se tivesse pra mim, pode até usar isso pra outros fluxos depois, melhor do que tá no Crio, inclusive É, e no fluxo do orquestrador ali, né? Tipo, de alto-echoed
a gente pode trigar a consulta de débito num determinado momento da esteira, que a gente gostaria de afastar com esse custo. Isso.
E aí eu tô ajudando eles, porque senão eles vão fazer tudo tipo, auto-fim, zapay, tipo, sem se preocupar em deixar mais plataforma. E aí se deixar certinho esse negócio de pagar os débitos automático, aí dá para usar na esteira nova depois, já vai estar bem adiantado.
Porque hoje esse processo de pagar os débitos é manual, lá chega no BSP, aí tem o analista que puxa, aí ele consulta nas APIs lá no site direto, ele faz o pagamento, então... Mas ele não consegue fazer o pagamento automático também? consegue é como se a gente tem um contrato com a zap que a gente tem meio que tem créditos e aí quando eu peço pra pagar ele
Ele só vai gerar uma fatura e cobrar da gente depois. Ah, tá. Entendi. Tem alguns casos que, dependendo do estado, você tem que informar placa e renavan, placa e renavan e chassi. Mas uma vez que você tem esses dados, você consegue, sim. Mas isso aí tá tudo abstrato dentro de asset, né?
é, tem um componente da ZAPEI, que chama ZAPEI Connector, que foi criado na época que construiu lá é o componente que o Rafa queria derrubar, esses dias É, que quando construíram um fluxo NET que você consulta e paga débito, aí esse sistema só recebe o webhook...
das API para dizer que foi pago. Aí como hoje ele já tem integração com as API, o pessoal da iFactor está desenvolvendo lá essa integração via API. Para consultar débito, para pagar, tudo por lá. É tipo um adapter mesmo, né? Tá, legal. É, vale a gente depois ele colocar um modelo de percussionamento, né? Nesse ponto de pagação.
Algum o que? Algum controle de permissão na mente, né? É, acho que deveria... O único... Só o Asset conseguir acessar, né? Não, não. Isso. Isso, não. O token sim. Mas o que eu digo é... A gente vai ter um endpoint em Asset que vai entregar o pagamento.
Quem pode acessar esse edgepoint deveria ser controlado, né? Sim, também. Queria sugerir, se a gente conseguir colocar... Colocar qual que é o internal client que tem permissão de fazer isso. Coloca via property mesmo fixo, sabe? Na própria aplicação. Na própria aplicação. Igual a gente fez com Imperson. Com Imperson a gente fez isso, tá? Ah, mas não é só pôr no Kong ali?
Porque, como a gente, como a aplicação Kotlin usa o plugin lá JWT, a gente é meio que obrigado a usar o Kong, né, para conseguir acessar autenticado. Aí dá pra pôr lá, Internal Client, você põe username específico, aí ele já faz já Ah, tá, dá pra fazer É, aqui em perto a gente fez diferente, né? Colocou lá dentro porque...
eu precisava de um tipo de usuário específico, e essa informação não está no Kong, eu não consigo gerenciar current user e inicial user. Ah, sim. Sim. Aí eu tinha um time de controle diferente. Mas aqui a gente vai ver, porque a sua corrente funciona bem. É. Aí assim, eu vou correr pra fazer essas coisas de Aftershock, porque semana que vem eu entro de férias.
Aí, tanto essa parte dos assets para débitos, porque vai usar em reestruturação aqui na esteira nova. Quanto pra o time de I-Factor pagar os débitos lá? Já fica meio que endereçado já.
E ainda tem essa questão aí do de conseguir nada, que também quer mexer em ácide agora, muita coisa ao mesmo tempo em ácide.
É, ninguém mexe em ACID durante anos, né? De repente... Anos, é... Mas assim, ó, eu vou mudar o PR de ACID pra usar aquela ideia do ID mesmo E aí eu vou te passando, e aí... Sei lá, espero conseguir terminar todos hoje, assim Tá, não, cara, vai me passando hoje pra ele, que eu vou revisando e a gente já vai liberando pra mandar isso aí, tá?
Eu ia fazer alguns outros EOSPR lá em Aspen, mas eu vou esperar você terminar esse processo aí. Porque a estrutura que você está mexendo na compartilhada ali, né? Ainda está usando estrutura de pacote antigo ainda, o outro tinha mexido só na vermelha.
Então, eu ia te perguntar, com o que mudou, o que eu tenho que usar para garantir que o que está sendo construído já está usando o padrão certo de arquitetura? Cara, tem umas skills dentro do agente que daria pra utilizar, sabe? Mas a gente não... cara, eu não entendi muito bem como é que a gente vai conectar isso aí ainda.
Mas dá para fazer manualmente lá, pegar o agente e pedir para ele analisar Sim, você pode pedir o agente, ele roda lá, por exemplo, o ARK Review o IPR Review, e ele vai gerar o relatório pra você no arquivo Markdown, né, que é como é que tá, conformidade que tá. No caso de ACID ali, tá?
Alguns projetos que estão um pouco mais... com várias versões, eu falo pra eles seguintes, cara Faz análise somente em cima da V1 Tá Tá, por quê? Porque eu não quero poluição, às vezes, da V0, que tá numa outra estrutura, que eu não queria mexer Então, você pode especificar, então você pode fazer isso, e aí eu já ajustei lá pra ele salvar uma issue no GitHub do projeto, tá?
Ah, boa. Qual que é o repositório mesmo? É... A gente que... A gente que... Harness ou é o... Ah, o Harness.
Porque isso não tá lá no Harness padrão, acredita, né? Eu acho que o pessoal botou lá, cara, mas não tá pra instalação automática, tá? A gente não colocou pré-instalação automática por causa que consome muito toque, né?
É porque isso foi o padrão, né? Sempre. É, não, ele não foi feito... Quando eu fiz ele, cara, eu fiz ele pensando em... em detalhe do processo e menos em economia em toque, né? Sim. A economia acaba indo para coisas do tipo RTK, né?
Oi, eu tava querendo testar, cara, o modelo de MCP pro Gradle, não sei se você chegou a dar uma olhada que você consegue executar testes e o lint, né? via MCP e não via comando, tá? E ele faz uma série de otimizações de saída para o agente. É, demora pra caramba. Não, acho que o tempo não dá pra reduzir, né, mas a questão é muito mais a quantidade de token que ele consome ali pra poder analisar.
Dependendo do projeto, por exemplo, um aplicativo. Cara, eu estou com 1.500 testes. Pensa no tamanho do log que esse objeto joga na saída do console. do Cloud. É muita coisa.
É, e quando você roda lá com a tag de info, né, "-i", "--info", aí é uma poluição geral mesmo Ah, quando eu vou dar via trace, stack trace e vários outros, aí ele começa a poluir cada vez mais É, porque tem um monte de erro que acontece e tem vários que dá para reduzir, por exemplo, integração com o Datadog Se você não configura lá um escopo específico para teste, ele vai dar erro sempre, subir o contexto do Spring
Fica lá poluindo o log e aí fica lá, e várias coisinhas assim. Ô, o Datadog também, que era outro caso, eu queria fazer uns testes, tá? É, não servem com o Datadog, tá? Mas com o Open... o OpenMPI... OpenMPI não, o OpenTelemetry. Tem um modelo que você manda rodar os testes, né, e você configura a saída do OpenTelemetry para um arquivo.
Então, tudo que ele gerou de trace da aplicação, rodando os testes, ele vai jogar num arquivo, é o mesmo trace que vai para o Datadog. E aí dá para criar um agente especializado que analise esse trace. Confronta com a aplicação e verifica o quanto a sua aplicação está instrumentada corretamente.
Tipo, você consegue analisar e melhorar a qualidade dos traces da sua aplicação. E aí você consegue conectar com o MCP Datadog e verifica, né? Cara, como que tá a saída dos traces de Datadog comparando com o que tá local, né, e sugerindo o que a gente precisaria de dashboards e métricas no Datadog para melhorar a observabilidade?
É, o que eu uso muito é pedir sugestão pra criar dashboard, assim, a partir das métricas, né? Mas algo que a gente usa muito pouco é enriquecer o trace, né? Tipo, com informações, assim. É mais comum, ah, vamos pôr algo no log. Ah, pega no log. O meu é o pior, cara. Então, não é só o log, né? Tem as métricas e principalmente os traces, né? Os traces são muito maus, assim, pra fazer análise.
Eu estava falando com o Zerão para a gente colocar no Authentication, carregar um bin automaticamente ali, um filtro, para inserir aquela informação do Security Context em todas as aplicações. Automaticamente, para não ter que fazer, por exemplo, uma implementação manual que a gente fez em Personal, Application, Asset, né? A gente está duplicando um monte de código em várias estruturas, né? E a gente poderia ter isso padronizado?
E injetado automaticamente todas as aplicações. Aí eu tenho um trace, cara, com todas as traces do Datadoc com essa informação.
E aí são os usuários que foram usados nas requisições, né? O usuário que foi usado na requisição e o usuário inicial também. Sim. Esse é o mais importante, qual que é o usuário inicial que chamou esse negócio? Tem muito pouco uso correto disso, né? Porque muitas vezes o pessoal não usa os dois níveis, só propaga e...
Não, o pessoal nem propaga, só tá sendo propagado porque tá automático no Kotlin. Só que as aplicações de front-end, que são em Node, cara, elas não estão propagando, automaticamente. As novas, sim, né? Tipo, do... O Kashmir Journey, o IGET, o consignado, o de web ali, o de autoact, eles estão propagando porque eles estão usando uma biblioteca padrão.
que é o tp-client, o JavaScript, e aí ela faz toda a propagação automaticamente Mas quando eu digo propagar, não é que ele deixa o inicial e usa o novo Ele reaproveita, tipo, sei lá, um token de account custom e sai batendo em todas as APIs depois Então, mas esse quem faz é o PFF, esse que é o ponto. Então, por isso que eu tô dizendo, quem não propaga é o PFF, tá? Então, se o PFF tá compartilhando, né...
Se todo mundo utilizasse a mesma biblioteca HTTP que a gente criou ali, essa propagação era automática.
E falando nisso, no back-end é um problemão, né, porque cada um faz sua implementação de HTTP. É um grande risco, a maioria dos projetos está usando aquela libfuel lá. Porque é um projeto de uma pessoa só, que o cara nem é totalizando mais.
Mas os clientes que a gente tem no microservices toolkit a gente usa o do Spring mesmo, né? E o microservices toolkit também expõe lá um base HTTP client e tal. Não, o do... O do Toolkit a gente não usa do... a gente usa aquele OK Http Não, é do Spring, pô Não, cara, o OK Http Não, não, não
Não tô quente? Acho que não. Estranho. Olha ele aqui, mas é sem internet que a gente usa. Porque tem lá um... Ele é agnóstico, o framework.
Client Builder
É, abriu só Client, o Client Builder ele chama o...
E aí, ó, o cliente, ele usa o Web Client do Spring Reactive.
Nossa, é verdade. Cara, eu jurava que ele usava o QHTTP, cara. É, aí tem gente que usa esse do Spring, tem gente que usa o QHTTP e tem muita gente que usa aquele fio. Para mim o pior dos três é o Phil, porque é o que eu disse, é um projeto que não tem mais muita garantia Quando a gente foi atualizar para o String 3 quase não deu por causa do Phil, porque ele tem umas dependências antigas
Mas assim, o bom é que a gente tá usando bem mais agora o Microservice, então a gente de alguma forma já tá reduzindo o uso de... outras implementações de HTTP. Então, isso é bom, já.
Cara, quem que tá usando o QHTP? Eu acho que tem luapplication que usa. É, não, localmente algumas aplicações usam aqui, né? Mas eu acho que é uma biblioteca. Eu acho que é a biblioteca que os alunos tinham criado lá pra acessar o certificado da TAPREV, acho que é isso aí.
Pode ser. Tô me confundindo aqui.
E tem alguma outra coisa aí que você tá mexendo, puxando, o que você tá olhando aí? Cara, eu tô... tem um tema, cara, que o Sérgio tá trazendo. É... enchei no saco o que ele tá chamando de etapa de consideração, você já ouviu eu falar nisso? Não. Nada mais é que uma simulação, tá? É só um novo nome que a gente criou pra simulação.
para fazer teste de múltiplos produtos. Com o mínimo de dados possíveis. Com o mínimo de dados possíveis. Então, obviamente, vai ser sem criso, então. Vai, não vai usar o Crivo pra isso. Não, eu vou usar o Crivo também. Ixi, aí não vem pra não. Vai demorar um mês pra criar política.
Quer ver a chuva estourar?
Eu tenho esperança que com o avanço de ar e tudo mais a gente vai finalmente deixar de usar o CRIU, viu? Porque vai ser insustentável. Tomara, né? Porque a gente gasta muito tempo lá, cara, né? O tempo Cara, ninguém gosta, produto não gosta, área de negócios não gosta, área de engenharia não gosta, pô, é impressionante, né?
É, só o... não, peraí, o time de gente que eu adoro, né? Só eles, Zé. Só eles. Tipo, ó, imagina que eu tenho a seguinte situação aqui, tá? A pessoa tá conversando via chat, né? Tipo, o propósito inicial, né? Aí ela tem o valor, o prazo e tudo mais. Aí ela vai... Aí a pessoa fala, a parcela tá pesada, por exemplo, né? E aí a gente muda as propostas, né? Ah, não, mas eu tenho uma pessoa aqui, a minha esposa, a gente vai como...
para... como garantidor aqui, né, também. Então aí aumenta... peraí. Então, mas aí a pessoa já tem o contrato ativo, é isso? Não, pera. Deixa eu pegar outro exemplo também, que esse aqui não ficou ruim. É... onde que você remontou isso? Modernização...
Você tá compartilhando já essa visão mais alto nível que você tá criando, o visual, hein? Tô, eu compartilhei com o time já, né, e eu tô usando ele pra...
para registrar as coisas, documentar, né? E meio que deixar o pessoal alinhado, né? Tá, é... aqui tá mais estranho, mas só pra você entender, tá? Tá, olha só, uma conversa de crédito, tá? Aí a pessoa, a gente, olá Baco, tudo bem? É... sou Sofia, consultora virtual da Credite. Bá, bá, bá. Credite, ah, ok.
Eu tenho roda cívica, então eu preciso de R\$ 80 mil. Aí a gente fala, ok, roda cívica, o limite é de 80% dentro do nosso valor, por causa do LTV. E, geralmente, afalhamos o veículo entre esse e esse valor aqui. E aí, com base nisso aí, o cliente, o agente, ele vai lá e dá uma proposta.
Só que essa proposta aqui, ela não rodou todos os parâmetros, tá vendo que eu não consultei CPR da pessoa, não consultei outros dados, simplesmente consegui dar uma proposta dela. Aí a pessoa continua conversando no chat, né, ok, ah, 2050 tá pesado pra mim, né, a minha renda é de 7 mil e blá blá blá, uma conversa desestruturada.
Ele pega essas informações, ok, analisa agora os percentuais e consegue dar uma opção, olha só, consegui outra proposta para você. E aí ele vai fazendo esse processo o caminho inteiro, onde a pessoa vai falando que ela tem uma dívida com remolto, que ela pode quitar, inclusive, essa dívida para manter um único empréstimo.
E tudo isso aqui batendo em price para fazer os cálculos. Sim. Então, assim, a cada nova informação eu teria que executar a política de análise de crédito. Porque às vezes eu preciso alterar os limitadores, roda a prática novamente com as opções e dá outras opções para o cliente.
Então, cara, isso aqui é o que o Sérgio está chamando de etapa de consideração. Existem três momentos para fazer isso aqui. Existe um momento que é um usuário anônimo, que é tipo, a pessoa entrou no site e resolveu falar com a gente e começou essa conversa aleatória aqui, sem CPF, sem nada, e ela resolveu...
fazer uma simulação, uma vez que ela seleciona a proposta, então aí a gente cria uma application e aí sim a gente faz as análises finais com todas as informações complementares. Ok, essa é uma etapa, tá? A segunda etapa é, depois que eu criar uma application, eu mando o cliente para a tela de proposta. Então, com a tela de proposta, eu tenho informações mais fiéis, já, validadas.
Então a pessoa conseguiria novamente brincar com o valor já aceitado.
Uma vez que ela selecionou a proposta, então agora ela vai em formalização. Então a gente vai coletar a biometria, vai coletar documento, fazer conta bancária e pedir comprovação de renda. Aí, num determinado momento da comprovação de renda, a gente descobriu que a pessoa ou ela tem uma renda inferior ou superior. Se ela tem uma renda inferior, eu preciso avisar ela.
E dá o pessoal para olhar só, se a sua renda está menor, o valor que eu consigo é esse aqui. Ou a pessoa tem uma renda maior e eu falo para o pessoal, olha, você consegue pegar 20 mil reais a mais. E ela volta para essa etapa de selecionar os valores novamente, que é o que a gente chama de influxo. Então tem três momentos para isso acontecer.
E aí o Sérgio tá batendo... batendo na gente por causa desse... É, ele não quer que a arquitetura funcione pra isso. Tem que enviar um... um monte de dados para ter uma primeira simulação É isso aí, reduzir a quantidade de... de informação para o cliente precisa, né?
Bom, a minha opinião sobre o que é o gargalo pra desenvolver isso é muito clara, né? É, eu já falei pro Sérgio, cara, o problema aqui não é técnico, o problema aqui é modelagem. É modelagem de crédito, não é modelagem de... Não é arquitetura. Ah, eu falei, a arquitetura suporta. Falei, a gente não testou, a gente não validou, não expressou todos esses cenários, né?
Mas eu também não vejo nada aqui de desenho de arquitetura que poderia invalidar esse tipo de workflow. Para mim, hoje, o limitador é a modelagem de crédito, é o que entra na política de crédito para poder fazer os cálculos. E, assim, existe... o Pricing pode trabalhar de duas formas. Você pode passar uma... você pode executar uma política e o Pricing pega lá os limitadores.
Mas você pode mandar quase tudo aberto para o Price Então se a gente quiser testar alguma coisa que os limitadores são definidos por fora de uma política, não sei Pode ser um caminho, também.
Porque eu acho que isso... qualquer coisa assim, a primeira coisa que eu penso é a dificuldade e o tempo que vai ser gasto ali pra mexer em uma política, criar uma política, então... Porque aí, ou eles vão ter que criar uma política nova, ou eles vão ter que pegar a política hoje e considerar que nem sempre vai ter todos os dados do cliente Aí eles vão ter que mudar um monte de regras que tem lá dentro, então...
Eles vão precisar mudar isso. É, ou a gente faz um tabelão, né? Faz um tabelão aí, né? Com uma faixa de score, né? A taxa de juros. Baseado em algumas informações e... E calcula o épico, calcula os dinâmicos. É, porque aí é o tabelão essa, se ele não der match, se ele não tiver os campos, ele vai ter um default lá. Aí ele entra no default, beleza? Aí conforme você for acrescentando dados do tipo...
Agora tem o comprovavelmente de renda. Ah, beleza. Agora tem uma faixa nova de juros. E assim vai.
Mas era o que o pessoal não queria, né? Usar estrutura de tabelão, mas...
E tem o modelo lá de data, né? Que é o modelo de preço dinâmico que você pode pedir pra ele calcular também. Só que eu não sei também se ele tá preparado pra ser tão variável, assim, em relação aos dados, né? Os dados mínimos. É, então, mas aí tá, mas a dificuldade aqui não é técnica.
É, por exemplo, se você estruturar algo que nem se use valores fixos e mostrar do tipo aqui ó, a arquitetura suporta, o teste funcionou, aí muda o jogo, do tipo agora é uma questão de crédito provisionar uma modelagem pra gente escalar. Mas eu acho que talvez o Cristian ainda está um pouco duvidando que de fato seria rápido provisionar isso com uma nova arquitetura.
Ah, não é um negócio, tipo, não é pro gameplay, né? Não é dois dias que eu vou ali e faço funcionar, né? Mas... Mas também não é algo que a gente tem que refazer na nossa arquitetura. Eu poderia, assim, se eu tenho um agente conversando aqui, a maior dificuldade aqui, em técnico, seria mais o agente com o ExoFlow.
do que os componentes.
Precisa ter uma agência conversante, sabe? Eu não... Imagina só, a gente vai ter que interagir com aqueles fluxos ali, fazer a coleta dos parâmetros e ficar informando os serviços. Isso é mais complexo do que executar uma operação. Executar uma operação, eu passo uma lista de parâmetros e funciona.
E aí tem o time de AI lá que tá vendo essa parte de Vengas, né, que é o pessoal do Deathly Nights, então eu acho que deveria reaproveitar o que tem ali, né, em relação a... Apresentar as ofertas e tudo mais, só que seria um contexto antes de, de fato, iniciar a proposta, né? Então, na verdade, pode ser em dois, tá? Pode ser, na verdade...
Tem três, tá? Eu posso, antes de iniciar a proposta da LAPI, a pessoa pegou uma pessoa anônima, né? Eu posso, no momento que eu criar a LAPI, né, que eu tô na tela de proposta, aquela tela de proposta também pode ser uma etapa dentro de um chat via WhatsApp, né?
Sim. E tem o terceiro que é o refluxo, que é, eu me identifiquei que a renda da pessoa mudou ao longo do caminho, ou o veículo tem débito. E eu preciso voltar para a proposta para sinalizar com o cliente uma mudança. E o que o pessoal, o Sérgio está batendo muito, é investir nas experiências de chat, assim, o WhatsApp, é isso.
Sim, mas ele nem está batendo tanto na tecla assim, ah, precisamos que isso funcione para a panchete. Nessa parte ele entendeu que... A arquitetura, ela é multicanal e ela deveria funcionar de forma diferente e o que eu tenho na frente é uma interface apenas, tipo, interface web, de certa forma, ela é mais limitada e uma interface...
conversacional, eu conseguiria ser mais dinâmico, né? Só que aumenta mais o complexado. Quanto mais dinâmico, mais complexo, né? E também que não é um gargalo mais tão grande escrever telas, mas eu ia falar isso com um asterisco. Eu acho que ainda se desenvolver no app da Credita não é trivial e tem um planejamento É, assim, eu não vejo que crer ver a tela seja difícil, tá? Pra mim é...
Cara, como é que eu dou a opção para o cliente manipular um monte de dados, de forma dinâmica, em uma interface web? Sem deixar a interface web complexa para ele mexer. Eu consigo fazer isso numa interface do consultor, coloco um monte de parâmetros lá e o consultor vai brincando com esses valores. Agora o cliente, e como é que eu faço isso com o cliente, numa interface que seja fria e fácil para ele entender?
A dificuldade da interface é mais essa, conversacional é um pouco mais fácil, né, porque o cliente tá conversando, né, e eu não tô colocando pra ele 20 opções na tela pra ele selecionar,
Entendeu? Sim.
Não, mas eu digo assim, por mais que você tenha uma experiência desenhada, você fala ah, isso vai funcionar para o cliente. Eu acho que a gente ainda tem um problema de uma coisa, eu desenvolvi uma tela para web. Uma coisa é desenvolver a mesma tela no app da Credit Não vai ser o mesmo tempo, vai ser... Vai ser mais complicado fazer no app É, o app que eu ganhei
Coloca o appview aí pra resolver tudo. Não, mas acho que até o appview, acho que só, acho que no geral tem muito ainda falta de conhecimento de estrutura de app, estrutura de release, como testar e tudo mais, então... Tem um... tem um pimpa mais.
Beleza, aí, cara, o que tá rolando é esse daí, é a preconsideração, é o tema que tá em alta agora.
Entendi. Agora, o Sérgio mandou ali, a gente passou quase duas semanas para entender o que significa a etapa de consideração, o que o Sérgio está querendo entender. Aí ele fez uma interação de chefe, eu te mandei um chefe, se você quiser dar uma olhada com calma, tá? Aí ele fez? Foi ele que fez, né? Aí agora eu tenho que responder. Perguntar, cara, é isso que você considera que tá por consideração?
Se for isso aí, tá tranquilo, tá tranquilo, só delega agora pro time de modelagem e a gente resolve E isso, no primeiro momento, seria só pra alto ou já numa visão de...? Não, ele quer para os outros produtos. Se você olhar o chat ali, você vai ver que a pessoa pode falar várias coisas, né, do tipo, ah, eu tenho uma casa,
Ah, eu sou CLT. Então, se você é CLT, eu poderia te oferecer um empréstimo consignado, né? Então, tem uma dinâmica ali, né? Que eu poderia estar multiproduto, né? No mesmo canal, né? Eu estou vendo aquele pergunta, se você é CLT meio autônomo, se você tem imóvel próprio e se você tem carro no seu nome.
Ah, ele pode até oferecer os três, né? Tipo, se é elegível aos três, cada um tem uma taxa, tem essas canções.
E aí eu acho que também é o futuro é o futuro que querem fazer para o uniforme unificado né que eu acho que fizeram a primeira coisa lá que Você tenta num produto, se não tiver você joga pro outro, mas não evoluiu muito a Inquisition, parece isso.
E aquisition, hein? Qual que é o futuro de aquisition? Não sei, pra mim é matar. Cara, tá todo mundo correndo, desesperado, e quando eu converso com o pessoal de aquisition, o pessoal tá tranquilo. procurando o que fazer e tá em outro ritmo mesmo o pessoal tá lá fazendo o Kikuyin, né? é então, cara, pra mim o Iggy Zaytion deveria quase que morrer nesse tipo, né? pelo menos de engenharia, né?
A gente não sabe o que vai ser de Acquisition, Acquisition é o que, é só um time de fórmula ali? Eu acho que o que tem de fato é a questão com os parceiros ali de B2B É, mas a gente poderia só chamar de uma área chamada de B2B, pega só a parte de B2B, mas o formulário que existe ali de forma, pra mim, essa é a parte nebulosa.
É um time que só faz clique para marketing e otimizar a campanha. Sim. E aí hoje eles já tem que absorver um pouco de contexto de B.U., saber um pouco de aula. Esse poderia já tá dividido já entre os times. É, mas eu acho que a forma como aquisition tá construída ali é meio que fez com que...
O time vira-se um gargalo, o time daqui existe, né, eu acho. Porque tá tudo centralizado ali no Monohap, o lábio, despadronizado. do Acquisition, um monte de código lá por produto, e aí nós não conseguimos autonomia para receber o código. no dia-a-dia, né? Acaba sempre tendo uma dependência ali com o aquisitivo.
Não sei, tem que dar uma olhada, mas eu... É, porque o que eu acho que distanciou mais ainda é que eles foram para a estrutura do Thiago lá, então eles nem... Fica naturalmente mais longe assim. Que o app tá junto também. É, aquele show de canais, né? Isso.
Bom, beleza, vou fazer o negócio de vocês aqui, aí eu vou te mandar, né? Beleza. Aí, deixa eu ver outra coisa que eu vou te mandar aqui. Tem algum PR aí que cê tá subindo aí, que cê precisa de review? Cara, não. Eu não consegui fazer nenhum PR de óculos pra hoje.
Eu te mandei ali a conversa do Sérgio ali, tá? O negócio que ele mandou, se você quiser dar uma olhada, né? Uhum. Eu te mandei o link ali daquele negócio da arquitetura. Eu tinha feito, tá? E aí tem uma página do Confluence aqui, tá? O que acontece? Porque eu tenho um projeto aqui no Cork, tá? Que eu mantenho esse negócio todo atualizado. Então ele tem toda a memória de várias coisas de arquitetura, tá?
que constrói aquele documento. De vez em quando, eu falo pra ele sincronizar com o Confluence, então ele sincroniza a informação com o Confluence ali. Então ele pega tudo que foi discutido ali, tá na memória, e vai mantendo atualizado no Confluence também.
Então, vou deixar o link aí se você quiser dar uma olhada também, dar umas opiniões aí. Tá bom. Tá?
A gente tem algum caso de uso que a gente tá usando algum desses MCPs já, né? Não, a gente não tem nenhum MCP desses componentes ainda. Isso aqui que está... é só... É, é tudo 2B É tudo 2B ainda Eu ainda estou dependendo do... assim, eu já fiz o agente, ele entra dentro do projeto
E ele configura e cria todo o MCP já, tá? Testei isso aí massivamente e funciona bem, né? Só que eu preciso saber onde que eu vou me conectar com esse MCP, porque eu preciso da autenticação, minha camada de autenticação dos MCPs não está definida ainda.
E aí eu falei pro pessoal, cara, enquanto a gente não tiver uma camada de autenticação clara, eu não vou configurar nenhum MCP.
É, eu ia perguntar isso, como é que funciona o controle de acesso nisso aqui. É, o controle de acesso é pra funcionar igual o do Kong, tá? Com o JLVT, com o CPGriftContact, é tudo igual, tá? O ponto é que ninguém sabe como é que eles vão resolver isso na ponta para propagar o Token corretamente e o Secret Contacts. Os alunos estavam à frente disso aí para tentar resolver.
Então, falta esse ponto aí, uma vez que resolve isso aí, muito provavelmente a galera deve te acionar também aí, tá? Isso deve fazer uma força tarefa aí, deve pegar algumas pessoas mais cenas, principalmente gente que tem o Pro Max do Cloud. Cara, eles saem criando MCP em massa
Tipo, um dos principais componentes, cara, o One Application, Perso, Varsity, Topnotch, né? A gente deve criar um ICP pra todos eles, né?
Eu acho que isso vai rolar em breve, em próximos meses. Isso vai rolar em breve. Na verdade, a gente já tá atrasado. A gente só não iniciou porque não tem camada de autenticação, claro. É, é muito arriscado começar qualquer coisa sem ter isso definido.
Beleza. Cara, eu vou lá que eu vou almoçar. Tá bom. Até mais, velho. Falou.

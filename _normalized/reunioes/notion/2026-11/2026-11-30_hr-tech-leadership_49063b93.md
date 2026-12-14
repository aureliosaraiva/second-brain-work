---
title: HR Tech - Leadership ‣
date: 2026-11-30
datetime_madrid: "2026-11-30 15:01"
datetime_brt: "2026-11-30 11:01"
source: notion-meeting-notes
notion_page_id: 428ed3be185b8129b637f49749063b93
notion_url: "https://app.notion.com/p/428ed3be185b8129b637f49749063b93"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 11430
raw: _raw/reunioes/2026-11-30_hr-tech-leadership/notion-49063b93.md
raw_id: reu-2026-11-30-hr-tech-leadership-2
---

# HR Tech - Leadership ‣

## Resumo

### Tarefas

- [ ] Responder à Erika ainda hoje (final do dia) com uma data realista para a migração do cartão — confirmado que 15/12 não é viável
- [ ] Zaca ajudar Luísa a estruturar a resposta para a Erika com prazo e bloqueios atuais
- [ ] Estruturar internamente o produto do cartão único (o que inclui, modelo plástico vs. digital, economics) antes de retomar conversa com a Pomelo
- [ ] Levantar o que Gabi está gastando a mais em cartão de crédito fora do contrato para incluir no business case da Pomelo
- [ ] Dar um ping no Sérgio (Payflow) para identificar se existe back-office citado na documentação deles
- [ ] Buscar agenda de alinhamento de negócio/comercial com a Payflow sobre modelo de pricing e viabilidade financeira no Brasil
- [ ] Esclarecer com o CEO e Ricardo que integração ADP Espanha ≠ integração ADP Brasil — ainda precisa ser construída
- [ ] Aguardar entrega do time de ITO de um ambiente de homologação com dados fake (Senior) para viabilizar os testes da POC
- [ ] Testar novo lote de cartões (segunda via) assim que chegar (prev. quarta/quinta-feira) e validar aceitação junto à Cielo (via Mazurki)
- [ ] Acelerar iniciativa de self-healing no time de HR Tech para desafogar capacidade antes de demandas de projeto chegarem

### Progresso

<b>Estratégia HR Tech com aquisição da Payflow</b>

- Fórum reduzido para nível de liderança (Lucas e Amanda removidos) para discutir temas ainda confidenciais
- Prazo limite do M&A com a Payflow: <b>18 de dezembro</b>
- Estratégia consolidada na reunião:
  - <b>Portal do RH e antecipação salarial</b> → aproveitar da Payflow (time da Payflow toca, Creditas alinha)
  - <b>Cartão de benefícios</b> → esforço interno Creditas (Payflow não resolve)
  - <b>Back-office</b> → indefinido; verificar documentação da Payflow

<b>Situação da Orbital (cartão de benefícios atual)</b>

- Creditas está num produto Orbital <b>legado e defasado</b>; a Orbital evoluiu para produto único e não tem retrocompatibilidade
- Migrar para o produto atual da Orbital = reescrever o cartão de benefícios do zero
- Jonathan sinalizou que o Gustavo (Orbital) deve propor essa migração em breve
- Decisão: resolver apenas o mínimo necessário na Orbital enquanto constrói cartão novo via Pomelo

<b>Cartão de benefícios – Pomelo</b>

- Payflow <b>não tem produto de cartão de benefícios</b> plug-and-play para o Brasil — precisa ser construído do zero
- Alinhado que o fornecedor será a Pomelo (decisão tomada anteriormente); falta estruturar o que se quer antes de retomar negociação
- Visão do cartão único ainda não está clara (crédito + premiação no mesmo cartão; premiação em débito demanda desenvolvimento do lado da Pomelo)
- Migração estimada: <b>mínimo 3 a 4 meses</b> (processo lento no lado de wallets Google/Apple)
- Lógica de transição: usar app da Payflow internamente (funcionários Creditas) para validar fluxo ponta a ponta antes da expansão

<b>Antecipação salarial</b>

- Dúvida sobre necessidade de <b>bancarização</b>: se necessário, preferência por usar a SCD da própria Creditas (não há custo alocado no P&L hoje)
- Modelo de pricing da Payflow no Brasil pode não ser viável financeiramente — levantamento necessário

<b>POC de integração com sistemas de RH (Senior)</b>

- Foco: validar que a ferramenta da Creditas consegue acessar a API da Senior autonomamente
- Bloqueio atual: aguardando o time de ITO criar ambiente de homologação com dados fake
- Customizações por cliente na Senior são comuns → integração em um cliente não garante que funciona para outro

<b>Time de HR Tech</b>

- Time de "cartão de benefícios" (antecipo + cartão + consignado) <b>será desmontado</b>; pessoas realocadas
- Proposta: absorver sustentação no time de HR Tech com <b>controle firme de priorização</b> — só resolver o que está realmente crítico, não apagar incêndio operacional
- Risco identificado: time pode ficar preso em sustentação e as coisas novas não avançam

<b>Migração para voucher (cartão físico – prazo urgente)</b>

- Erika precisa que a migração ocorra até <b>15/12</b> para liberar caixa preso (garantia no modelo crédito)
- Dois fluxos do cartão (pedido + segunda via) tiveram problemas; segunda via em teste agora
- Aceitação do cartão em estabelecimentos ainda <b>não foi validada</b> — risco identificado
- Data realista para comunicação e ativação do cartão pelos clientes: <b>15 de janeiro</b>

### Bloqueios

- <b>Documentação da Pomelo</b> sobre cartão de benefícios ainda não foi recebida — impossível estimar esforço
- <b>Ambiente de homologação com dados fake</b> na Senior não está disponível — time de ITO é o gargalo
- <b>Modelo do cartão único</b> (Pomelo) ainda não definido internamente — bloqueia negociação e estimativa técnica
- <b>Aceitação do cartão</b> em máquinas (Cielo/outros) ainda não testada no novo lote — risco para a migração
- <b>Viabilidade financeira do antecipo</b> no modelo Payflow para o Brasil não está clara — conta pode não fechar
- <b>Jornada PcD</b> no cartão: indefinido se autodeclaratório ou consulta ao governo; decisão provisória = autodeclaratório
- <b>Fornecedor de biometria</b> para integração Payflow no Brasil ainda indefinido (Payflow usa Face ID; compatibilidade com mercado BR incerta)

## Transcrição

<line speaker="A">
Oi, Juliana.
</line>

<line speaker="B">
Bom dia, Gabi.
</line>

<line speaker="A">
Tudo bem?
</line>

<line speaker="B">
Muito bom.
</line>

<line speaker="A">
Alô.
</line>

<line speaker="B">
Até, Nalo.
</line>

<line speaker="C">
Bom?
</line>

<line speaker="D">
Ué... Vai ser o Gui mesmo ou a Gabi ali na CCB?
</line>

<line speaker="E">
O quê?
</line>

<line speaker="D">
O negócio de receber mãe vai ser o Gui que vai acompanhar os meninos?
</line>

<line speaker="E">
Ah, eu acho que sim. Porque como ele já estava com o tema desde o início, ele fez todo o discovery, ele que entrou no detalhe dos casos de uso, eu deixaria com ele.
</line>

<line speaker="D">
Posso adicionar ele nas discussões aqui?
</line>

<line speaker="E">
Pode, pode, que ele é o que tem mais contexto.
</line>

<line speaker="E">
sobre o tema.
</line>

<line speaker="B">
E aí E aí E aí E aí...
</line>

<line speaker="B">
ambiente todo...
</line>

<line speaker="B">
O que está rolando aí, não sei se você vê, mas é bastante coisa ali.
</line>

<line speaker="B">
Tem poucos problemas mapeados, né?
</line>

<line speaker="C">
Bom dia, pessoal.
</line>

<line speaker="B">
Aí eu fui ver os casos lá de gravônia lá, tem uns...
</line>

<line speaker="B">
São quatro tipos de problema diferentes relacionados ao gravando.
</line>

<line speaker="B">
Não é algo só.
</line>

<line speaker="F">
Muita coisa, é.
</line>

<line speaker="F">
E aí E aí E aí E aí Eu só vou entrar no cliente e não vai dizer o som.
</line>

<line speaker="E">
Falta a Luísa, né?
</line>

<line speaker="D">
A Luísa.
</line>

<line speaker="D">
Eu vou dando a introdução só enquanto ela vai entrando.
</line>

<line speaker="D">
E...
</line>

<line speaker="D">
Primeiro, a gente reduziu esse fórum para a gente dar um step back, falar um pouco mais de estratégia, então a gente liberou Aí o Lucas e a Amanda desse momento.
</line>

<line speaker="D">
Até porque tem parte aqui do que a gente vai falar que ainda é confidencial, não pode vazar e tudo mais, por exemplo, a questão da Payflow, né?
</line>

<line speaker="D">
A questão da Payflow ainda está em processo.
</line>

<line speaker="D">
Então...
</line>

<line speaker="D">
A expectativa é dia 18 de dezembro, né, Aurélio, pelo que você trouxe pra mim? Até dia 18 a gente deveria fechar, né?
</line>

<line speaker="B">
Data...
</line>

<line speaker="B">
Data... Data Limit.
</line>

<line speaker="D">
Adapta alimente.
</line>

<line speaker="B">
Está até limite ali, mas é para a gente fechar.
</line>

<line speaker="D">
Tchau.
</line>

<line speaker="D">
É, mas a gente não fez ainda o M&A, está em processo, né?
</line>

<line speaker="D">
a questão do pay flow. E aí a minha sugestão para essa agenda aqui era a gente se realinhar um pouco sobre a estratégia até para a gente conseguir direcionar um pouco melhor o time.
</line>

<line speaker="D">
Eu estou nesse momento com um certo receio de se o trabalho que o time está fazendo nesse momento é o mais relevante, pensando na estratégia da gente fazer a aquisição da Payflow.
</line>

<line speaker="D">
Ou se tem parte do que eles estão fazendo ali que a gente, enfim, jogaria fora e tudo mais.
</line>

<line speaker="D">
Então a ideia era um pouco essa, a gente aterrissar de novo a estratégia de HR Tech já pensando que é quase certa a aquisição da Payflow.
</line>

<line speaker="D">
E o que a gente deveria trazer de visão estratégica e direcionamento para o time nesse momento, né?
</line>

<line speaker="D">
Aí eu mandei uma mensagem para vocês.
</line>

<line speaker="D">
Hoje...
</line>

<line speaker="D">
que a Luiza tinha até me pedido para ajudar a estruturar, tipo, a gente vai fazer a agenda e a gente precisa responder o quê, né? De perguntas nessa agenda, quando a gente fala de estratégia.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
Acho que tem algumas coisas que estão claras, outras...
</line>

<line speaker="G">
Gente, desculpa. Estava fechando com o time que é dele de cartões. Estou bem preparada 100% agora.
</line>

<line speaker="G">
Realmente não tinha condição nem mostrar mais sexta-feira, tá?
</line>

<line speaker="D">
E as crianças?
</line>

<line speaker="G">
Também que eu nem fiz também, não, eles estavam bem antes de mim, porque eu fui a última a pegar, né? Pelo menos isso, eu estava bem, cuidei, aí peguei, fiquei ruim.
</line>

<line speaker="G">
Mas pelo amor de Deus, parece influenza, que é tipo, só quer ficar deitado.
</line>

<line speaker="G">
Mas vamos lá, que eu já trazi uns minutos.
</line>

<line speaker="D">
Ela estava falando que eu mandei as perguntas que você tinha pedido para fazer uma estruturação, Luísa, mandei, não...
</line>

<line speaker="D">
Gente, eu acho que assim, com a questão da aquisição da Payflow, a gente precisa entender onde a gente concentra esforços, né?
</line>

<line speaker="D">
E...
</line>

<line speaker="D">
Primeiro ponto, só para socializar entre todo mundo, não sei se estamos todos na mesma página, mas acho que quando a gente fala de portal RH, entre aspas, e antecipo, entre aspas, né, Payflow é o forte deles, é a solução mais avançada. Quando a gente fala de cartão de benefícios...
</line>

<line speaker="D">
Eles ainda são bem pequenos e o modelo é bem diferente do nosso, que é o lance do FlexFlow, que a gente pediu para eles proporem uma agenda para a gente pensar um pouco mais, mas eu ainda preciso voltar com eles sobre isso aí, não voltei.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
E aí, a impressão que eu tenho é que...
</line>

<line speaker="D">
Questão de cartão de benefícios.
</line>

<line speaker="D">
A gente teria que fazer um esforço interno aqui, anyway, independente, porque o produto é diferente e tudo mais.
</line>

<line speaker="D">
E a gente deveria ir andando para destravar esse assunto.
</line>

<line speaker="D">
Só trazer um ponto que eu compartilhei até com a Gabi, De forma assíncrona.
</line>

<line speaker="D">
sobre cartão de benefícios para corroborar um pouco aqui. Na sexta-feira eu tive uma reunião com a Orbital.
</line>

<line speaker="D">
Porque eu fico muito perdida quando a gente tem as conversas com eles, que eles falam, ah, que isso aqui é específico para acreditas. Tem muita coisa que, ah, é que para acreditas é assim, para acreditas é assado, para acreditas não funciona.
</line>

<line speaker="D">
E aí eu falei, eu queria entender o porquê que a gente é diferente. A gente pediu alguma coisa diferente no passado pra orbitar ou não e etc.?
</line>

<line speaker="D">
E a conversa foi, tá?
</line>

<line speaker="D">
Não, o produto da orbital, até um determinado X ano, eles trabalhavam com...
</line>

<line speaker="D">
rotas específicas por clientes.
</line>

<line speaker="D">
até o ano X, que a Acreditas trabalhava com eles ali.
</line>

<line speaker="D">
Depois eles fizeram uma evolução no produto deles, onde eles pararam de trabalhar com essas rotas específicas e eles passaram a trabalhar com um produto único para todos os clientes deles.
</line>

<line speaker="D">
Eles nunca trouxeram para a gente uma proposta de tombar do formato rota específica para um produto genérico.
</line>

<line speaker="D">
Até porque essa migração...
</line>

<line speaker="D">
A forma como eles fizeram as coisas ali não tem retrocompatibilidade.
</line>

<line speaker="D">
migrar de onde a gente está com eles agora para o produto mais atual da Orbital é reescrever o produto de cartão de benefícios com eles, do nosso lado.
</line>

<line speaker="D">
Tá?
</line>

<line speaker="D">
Basicamente.
</line>

<line speaker="D">
Então, o que acontece hoje? A gente está num produto coorbital legado, desetualizado, que do lado deles...
</line>

<line speaker="D">
Não tem pessoas que conhecem o suficiente para manter e evoluir isso lá. Não foi requisito nosso, porque em alguns momentos nas conversas com eles parecia que eram alguns requisitos nossos. Não é requisito nosso.
</line>

<line speaker="D">
É uma questão de como eles evoluíram o produto deles do lado de lá.
</line>

<line speaker="D">
E na conversa com o Jonathan, ele trouxe que o Gustavo deve chamar a gente em breve para propor essa migração, inclusive.
</line>

<line speaker="D">
porque do lado deles também fica difícil, eles não conseguem atender bem a gente nesse produto legal.
</line>

<line speaker="D">
Então, só trazer isso pra vocês aqui. E até falando com o Zach e com a Amanda que estavam me acompanhando na call depois, eu falei, gente, realmente acelerar a tombar pra outro fornecedor, porque a situação...
</line>

<line speaker="D">
Dada essa agenda, foi para mim um pouco pior do que eu esperava.
</line>

<line speaker="D">
Tchau.
</line>

<line speaker="H">
Desculpa, Aurélio, passar na sua frente.
</line>

<line speaker="B">
Pode ir.
</line>

<line speaker="H">
Nalu, a gente está com um problema lá na Pomelo de recomposição de garantia, está dando uma confusão, eu vou ter que sair para entrar lá para falar com o pessoal da tesouraria. Daqui a pouco eu volto.
</line>

<line speaker="I">
Tá bom.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
Eu queria comentar Um tópico que eu tenho conversado com o Sérgio em outra prédio aí, tá?
</line>

<line speaker="B">
sobre o cartão de benefícios.
</line>

<line speaker="B">
O que eu passei para o Sérgio sobre a Payflow, assim, a Payflow não tem produto de cartão, tá? De benefício, que é plug and play, é só ajustar alguma coisinha, assim, eu passei para ele, cara...
</line>

<line speaker="B">
Simplesmente não existe nada, a solução no Brasil tem que ser reconstruída praticamente do zero, fornecedor, tudo. Tem a interface lá que permite controlar parâmetros, mas no final do dia esse é o menor dos problemas. E aí é, na visão dele faz muito mais sentido a gente continuar com dois grupos separados, ou seja, Payflow para Decipo.
</line>

<line speaker="B">
E tem o nosso cartão de benefícios e a gente resolveu esse problema de dois sistemas a nível de experiência.
</line>

<line speaker="B">
Ou seja, a experiência é um produto só.
</line>

<line speaker="B">
a nível de por baixo dos panos são produtos diferentes.
</line>

<line speaker="B">
E aí, se a gente for colocar qualquer tipo de esforço para Para reconstruir cartão de benefício, que seja em cima de um modelo novo, que é de plástico único, É...
</line>

<line speaker="B">
Se é via Pomelo ou sem o outro, não sabemos exatamente.
</line>

<line speaker="D">
Não, não vamos mais voltar, na última conversa com ele...
</line>

<line speaker="B">
Lembrei de...
</line>

<line speaker="D">
Não, isso a gente já decidiu.
</line>

<line speaker="B">
Olha, tá.
</line>

<line speaker="D">
Come-lo e fechou.
</line>

<line speaker="B">
Beleza, então.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Então assim, só para a gente não se apegar, vamos segurar alguma coisa de cartão nesse momento enquanto a gente não sabe o que vai rolar de Payflow. Então a questão é, não tem nada na Payflow que a gente pudesse acelerar a gente.
</line>

<line speaker="I">
Exato.
</line>

<line speaker="B">
Então só para a gente ficar claro que não tem nada aqui para acelerar.
</line>

<line speaker="B">
A gente pode usar a interface lá para configurar os parâmetros. A interface depois vai ser modificada a nível de experiência, mas assim...
</line>

<line speaker="B">
De ecossistema não existe nada, tá? Não sei.
</line>

<line speaker="I">
A gente está falando de portal NH, né?
</line>

<line speaker="B">
Isso, a gente tem a porta da H, que no caso é a experiência que a gente deveria estar resolvendo, sabe?
</line>

<line speaker="B">
A gente pode plugar ali tanto...
</line>

<line speaker="B">
É que a gente vai ter que unificar o portátil H, inclusive, dos outros países também.
</line>

<line speaker="B">
Mas a gente vai ter que gerenciar isso por baixo do pano. Ou seja, se é Colômbia, é Pomelo da Colômbia. Se é Brasil, Pomelo do Brasil. Se é Espanha, é outro fornecedor.
</line>

<line speaker="G">
Gente, mas assim, para definir a parte até do back-end ali, da engenharia e tudo, vocês, Vocês vão ter muito claro a parte primeira da experiência prontinha, tudo que vai ser necessário ou não.
</line>

<line speaker="B">
Não, não precisa.
</line>

<line speaker="G">
Não, tudo anda separado.
</line>

<line speaker="B">
Eu acho que a maior dificuldade a parte do cartão, acho que para mim é resolver a questão do plástico aí e o que quer dizer não, depois da experiência a gente produz, mas para mim é o fornecedor.
</line>

<line speaker="G">
Obrigada.
</line>

<line speaker="D">
É, mas eu acho que assim, a gente ainda tem que fechar o modelo do cartão.
</line>

<line speaker="B">
Me avisa.
</line>

<line speaker="D">
para a gente entender a complexidade técnica um pouco da coisa. O que eu quero dizer com isso?
</line>

<line speaker="D">
A gente está falando de crédito.
</line>

<line speaker="D">
Vão ser...
</line>

<line speaker="D">
e premiação no mesmo cartão.
</line>

<line speaker="D">
Veio uma proposta da Pomelo de passar a premiação no débito para que a gente mantivesse a função crédito e etc. e tudo mais lá, né?
</line>

<line speaker="D">
com Só que, pelo que a gente tinha tido conversa com a Pomela, eles não tinham essa questão da premiação na função débito, ainda demandava desenvolvimento do lado deles.
</line>

<line speaker="D">
Esse é um ponto, mas tem uma questão sobre o produto do cartão, que é essa questão da visão cartão único, Eu acho que até antes da gente chamar a Pomela, a gente tem que sentar, fechar um pouco o que a gente quer e etc. Fazer um pouco das contas desse negócio também, porque a gente sabe ali que vão ser três cartões.
</line>

<line speaker="D">
Toda vez que a gente adiciona um cartão na wallet é um custo separado na wallet. Então a gente tem que fazer econômicos também desse produto, etc.
</line>

<line speaker="D">
A gente consegue levantando, obviamente, uma parte do esforço técnico, mas...
</line>

<line speaker="D">
E pra mim a visão ainda do produto cartão único, como é que vai funcionar e etc. E a conversa com a Pomelo ainda não tá muito clara como é que vai ser, sabe?
</line>

<line speaker="D">
E aí isso é meio ruim porque... O que eu tenho sentido que está acontecendo nas conversas com a Pomela?
</line>

<line speaker="D">
A gente leva as coisas um pouco abertas na conversa com a Pomelo. Tipo, a gente quer um cartão de benefícios. Aí a Pomelo sai correndo desenvolvendo. Aí depois a gente sai e fala, ah não, mas a gente queria um cartão único. Então, ele já tem o negócio desenvolvido no crédito, que pra gente não vai funcionar. Então, pra conversar realmente com eles e rolar, eu acho que a gente tem que estruturar o que a gente quer internamente aqui.
</line>

<line speaker="D">
bem fundamentado com o nosso case e tudo, aí a gente chama eles de comércio.
</line>

<line speaker="G">
É, eu acho que... Eu concordo com o que você está falando. Mas acho que quando a gente conversou lá atrás, a gente estava muito ainda na linha até de a gente entender no mercado e ver outros players e até negociar. No meu entendimento, isso já caiu por terra. Vai ser eles.
</line>

<line speaker="G">
E a gente só tem que ver uma forma e negociar direitinho para fechar um contrato, assinar e conter tudo ali na negociação já com o preço certo. Então, acho que tem um dever de casa aqui de estruturar isso que a gente quer de fato do cartão ali, que é o cartão de crédito, até mais repensar. Já que a gente quer tanto ali o...
</line>

<line speaker="G">
o cartão no wallet, vai fazer sentido a gente ter o cartão, sei lá, plástico?
</line>

<line speaker="G">
Ou a gente só entrega, sei lá, o cartão plástico vai ter sob demanda quem pedir. E às vezes, sei lá, será que precisa ser único?
</line>

<line speaker="G">
Então, dá uma...
</line>

<line speaker="G">
trabalhar nesses pontos e estruturar como a gente almeja que tem que ser. E aí trago para vocês, a gente vai lidar aqui juntos. E aí a gente faz essa conversa com a Pomelo. E aí tem essa questão do BP, que eu tenho que ver tanto...
</line>

<line speaker="G">
está comigo, a Gabi me passou o contrato, eu pedi para ele, está na minha proposta identificada e...
</line>

<line speaker="G">
Entender.
</line>

<line speaker="G">
quais são as vantagens quando a gente tem hoje o cenário é o orbital mais a pomelo com cartão de crédito passando a ser só a pomelo nos dois como que fica, qual é o ganho financeiro ali tendo todas as vantagens as funcionalidades que a gente precisa ali do produto Porque, pelo que eu vi nessa proposta devido até agora, eu sinto que não está fazendo o que a gente precisa. Então, fica mais barato, mas um barato fake.
</line>

<line speaker="G">
Então, a gente precisa listar isso. E aí, são aqueles pontos que eu até pedi para a Gabi. Gabi, o que você está gastando a mais agora em cartão de crédito que não estava no combinado do contrato para eu considerar isso como default aqui e fazer o BPC? Então, isso também é um ponto aqui do meu lado.
</line>

<line speaker="G">
Mas o que eu fico também em dúvida aqui é na questão...
</line>

<line speaker="G">
do time.
</line>

<line speaker="G">
Porque, beleza, vamos por... A gente tem isso já fechado, estruturado na próxima semana.
</line>

<line speaker="G">
O que a gente vai ter do nosso lado de esforço?
</line>

<line speaker="G">
que vai demandar quanto tempo mais ou menos para eu estimar quanto a gente migraria mais ou menos para eles. Porque eu tenho certeza que, quando eu voltar para eles e for negociar, eu vou ter que ter um pouco fechado esse prazo do nosso lado para até pressionar e pedir o prazo para eles.
</line>

<line speaker="D">
A gente precisa da documentação. Até hoje a gente não recebeu documentação da Pomelo sobre cartão de benefícios.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
Então, a gente precisa, pelo menos, da documentação, sabendo que, dependendo da modalidade de trabalho do nosso business case, pode ser que essa documentação também mude.
</line>

<line speaker="D">
e o esforço também mude. Acho que esse que é um pouco o ponto. Acho que A gente fica muito em cima de qual vai ser o esforço, etc. E a gente não fechou o entendimento exatamente ainda do que a gente vai fazer.
</line>

<line speaker="D">
Obrigado.
</line>

<line speaker="D">
A gente pode estimar, até hoje a gente não tem essa estimativa porque a gente não conseguiu nem documentação do lado deles para a gente entender o esforço do nosso lado. Aí o que a gente precisa aqui também entender, aí a Aurélia, vou precisar desse apoio, é...
</line>

<line speaker="D">
sabendo que a gente não vai ser estratégico para a gente criar um portal do RH, porque a gente vai usar o da Payflow, entender um pouco dessa estratégia. Então, a gente faria o cartão de benefícios aqui, beleza, mas a gente usaria o portal do RH da própria Payflow, não faz sentido a gente criar um outro e tudo mais.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
E aí a gente ainda tem que entender a ferramenta interna, o back-office, porque pra mim não ficou claro.
</line>

<line speaker="D">
na conversa com...
</line>

<line speaker="D">
com o pessoal ali da Payflow, essa questão de um back-office, né?
</line>

<line speaker="B">
Você é rico.
</line>

<line speaker="B">
Verdade.
</line>

<line speaker="I">
Feliz dia.
</line>

<line speaker="I">
Não tem.
</line>

<line speaker="B">
Não, não tem. Inclusive, não tem nada citando os documentos que eu tenho.
</line>

<line speaker="D">
É.
</line>

<line speaker="D">
Então, para mim, assim...
</line>

<line speaker="D">
Me parece que é estratégia. Vejam se faz sentido na cabeça de vocês. Se não fizer, vocês me corrijam.
</line>

<line speaker="D">
A gente aproveitaria da Payflow o portal do RH e o produto de antecipação salarial.
</line>

<line speaker="D">
O que falta?
</line>

<line speaker="D">
O cartão de benefícios, que a gente vai ter que colocar esforço aqui para a gente mesmo criar nessa visão. E também um back-off, para a gente administrar esse...
</line>

<line speaker="D">
esse conjunto de coisas.
</line>

<line speaker="B">
Deve ter algum back-office aí, mas eu vou dar um ping no Serri para ver se consegue me sinalizar na documentação onde tem isso citado.
</line>

<line speaker="J">
Só uma dúvida, ainda que a gente reaproveite o...
</line>

<line speaker="J">
o antecipado deles, que substitui o nosso, teria que vir para o nosso app, a gente aproveita só as APIs, porque eles tem o app próprio, ou a gente coloca a nossa marca no app deles.
</line>

<line speaker="B">
Não, provavelmente eles vêm para o nosso aplicativo, tá?
</line>

<line speaker="J">
Tá.
</line>

<line speaker="B">
Como aplicativo único, tá? Pelo menos a nível do Brasil, tá? A nível de...
</line>

<line speaker="B">
Nos outros países eu não sei se a gente unificaria inicialmente. Talvez a gente muda só a identidade visual, crie um credito...
</line>

<line speaker="J">
E teria o esforço de...
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="J">
integrar com a API deles e colocar os componentes no nosso app.
</line>

<line speaker="B">
É, teria uma espécie aí ainda.
</line>

<line speaker="J">
Com Lúcius, provavelmente.
</line>

<line speaker="B">
Não sei.
</line>

<line speaker="J">
de criar essa...
</line>

<line speaker="J">
Obrigado.
</line>

<line speaker="J">
Entendi, para integrar, né?
</line>

<line speaker="B">
Depende do uso que for feito para o trampolim que acredita. Então, eu não sei como funcionaria com ele.
</line>

<line speaker="J">
Tá bom.
</line>

<line speaker="B">
Tem que fazer até o tempo que mapear os postos, não temos isso, cara.
</line>

<line speaker="I">
Ah...
</line>

<line speaker="I">
Uhum.
</line>

<line speaker="I">
Tá bom.
</line>

<line speaker="B">
E inclusive fornecedor de biometria, isso também não está claro.
</line>

<line speaker="K">
Valeu.
</line>

<line speaker="B">
Eu comentei isso com ele em uma outra call aí, tá?
</line>

<line speaker="B">
Se a gente vai ter que contratar, usar o nosso fone de biometria, adaptar, ou se a gente vai usar o mesmo deles também, não sei. Eu acredito que a gente vai ter que usar o brasileiro, tá?
</line>

<line speaker="G">
Qual que é o deles?
</line>

<line speaker="B">
É o Face ID.
</line>

<line speaker="B">
Mas eu não sei como é que está o contrato, às vezes ele por si só funcionaria, mas eu não sei o quanto esse Face ID consegue se acessar ao mercado brasileiro da mesma forma que as outras ferramentas que a gente tem.
</line>

<line speaker="J">
É por trás da Sirasa, por exemplo, eles usam, né, como...
</line>

<line speaker="B">
Tchau.
</line>

<line speaker="J">
Obrigado.
</line>

<line speaker="J">
O componente lá é do Face ID, né?
</line>

<line speaker="J">
Está customizado, né?
</line>

<line speaker="K">
Uhum.
</line>

<line speaker="I">
Eu pensei assim, né? Que eu mostrei.
</line>

<line speaker="K">
Sim.
</line>

<line speaker="D">
E aí...
</line>

<line speaker="D">
Essa é uma dúvida que eu tenho, assim, como é que a gente faria a transição também desses produtos para os RHs? Por exemplo...
</line>

<line speaker="D">
A gente vai começar com Acreditas, que é sempre a nossa cobaia.
</line>

<line speaker="D">
A Acreditas vai usar o portal do RH da Payflow.
</line>

<line speaker="D">
fazer o antecípico payflow e enquanto a gente faz cartão de benefícios, ela também usa o nosso portal RH e o cartão benefícios do jeito que é, né? Ela ficaria com dois portais RH Por um tempo.
</line>

<line speaker="I">
Isso seria muito bom, irmã.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
não sei...
</line>

<line speaker="G">
Na minha visão de diferença, duplicar vai ser, tipo, péssimo.
</line>

<line speaker="B">
Eu acho que a gente viria a tal...
</line>

<line speaker="G">
A gente deveria fazer a transição juntos.
</line>

<line speaker="B">
Como acreditas?
</line>

<line speaker="B">
Tudo bem usar dois, para validarmos, até porque precisamos adaptar o sistema inteiro da Bayflow para o cenário brasileiro, para testar todos os fluxos.
</line>

<line speaker="B">
Mas...
</line>

<line speaker="B">
Para expandir para empresas que já usam o Atecipo, para mim eu acho que é inevitável ter um portal único com cartão benefícios e Atecipo.
</line>

<line speaker="B">
Para mim não faz sentido ter dois, tá?
</line>

<line speaker="B">
Isso aí é Tcherny pra gente.
</line>

<line speaker="D">
Não, eu concordo, mas eu estou colocando a possibilidade aqui, eu não acho boa, mas...
</line>

<line speaker="B">
É.
</line>

<line speaker="B">
É.
</line>

<line speaker="D">
Aqui meu ponto de dúvida...
</line>

<line speaker="D">
São um pouco os timings das coisas, porque...
</line>

<line speaker="D">
uma migração do cartão de benefícios A gente ainda vai levantar e etc. Mas eu não vejo acontecendo em menos de 3, 4 meses. Principalmente coisa de wallet, etc. Porque...
</line>

<line speaker="D">
Até do lado de Google, Apple, é um processo demorado. Tendo isso em mente, esse time, a gente consegue colocar, por exemplo, se for o caso, o portal do RH da Payflow conectado no nosso atual cartão de benefícios, Sim.
</line>

<line speaker="B">
Eu acredito que sim, tá?
</line>

<line speaker="B">
Porque a gente tá falando de experiência a nível de experiência, sabe? Teoricamente a gente vai construir uma interface, um módulozinho dentro do...
</line>

<line speaker="B">
No portal deles vocês vão acessar nossas APIs aqui, tá?
</line>

<line speaker="B">
O que a gente não tem, pelo menos não sei se você já tem, é... O.
</line>

<line speaker="B">
Quais são os recursos que os RH têm hoje relacionados a cartão dentro do portal de RH da Creditas?
</line>

<line speaker="B">
Tipo, é só uma listagem? É um botão para fazer o upload de valores? Não sei, eu tenho pouca visibilidade, né? De tudo que ele consegue fazer nesse nível aí, tá?
</line>

<line speaker="D">
O que a gente está chegando a uma conclusão é que a gente deve ir para um cenário, estou escrevendo aqui, portal do RH, a gente deve usar payflow, antecipo, Pronte de contratação É para acreditar, né?
</line>

<line speaker="I">
E...
</line>

<line speaker="J">
Pensando aqui, posso estar falando besteira.
</line>

<line speaker="J">
Faz sentido, por exemplo...
</line>

<line speaker="J">
usar o app deles com a nossa marca só para testar a penetração, testar o Aderência no produto sem o esforço de migrar antes.
</line>

<line speaker="J">
Ou não, a decisão de migrar é...
</line>

<line speaker="J">
Não é, vai ser interessante.
</line>

<line speaker="B">
Acho que vai ser migrar de qualquer jeito.
</line>

<line speaker="I">
Acredito.
</line>

<line speaker="I">
Sim.
</line>

<line speaker="B">
A gente pode usar o aplicativo deles como creditas, para a gente validar o fluxo inteiro, de ponto a ponto, e garantir que o cenário é para doer, está ok. Mas eu acho que para a expansão, acho que É bastante inevitável, sabe?
</line>

<line speaker="I">
É inevitável migrar para o...
</line>

<line speaker="D">
É, eu também acho.
</line>

<line speaker="D">
Eu acho que creditos dá pra testar, mas...
</line>

<line speaker="I">
Depois expandir com um app apartado pra gente é muito ruim. Internamente a gente poderia, né? Os funcionários queridos poderiam usar o app do Payflow só pra testar o fluxo. Sim.
</line>

<line speaker="K">
É...
</line>

<line speaker="K">
Tá bom? Tá, tá, tá, tá...
</line>

<line speaker="G">
Tem um ponto só que eu fiquei... A gente vai falar depois da migração do cartão e tal.
</line>

<line speaker="G">
Que a Erika já ajuda aqui também.
</line>

<line speaker="D">
Tá bom. Tem um ponto ainda sobre antecipo?
</line>

<line speaker="D">
que na conversa com a Payflow eu fiquei em dúvida, eu tava trocando mensagem com o Sérgio e com o Ricardo sobre isso.
</line>

<line speaker="D">
que é o lance da bancarização.
</line>

<line speaker="D">
porque eles já até foram atrás de PSPs aqui que atendem o Brasil e etc. Eu mandei uma mensagem para o Ricardo, mas para entender se tem alguma definição de estratégia macro do lado deles sobre esse tema.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
E aí, pelo que eu entendi, a ideia... Primeiro, o Sérgio trouxe um questionamento aí, Luísa, que é assim, que é no manjo também, que é assim, esse é um produto que precisa de bancarização? Ponto de interrogação.
</line>

<line speaker="D">
Tchau.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
Se não haveria outras formas de trabalhar pensando no retorno financeiro desse produto, que é baixo.
</line>

<line speaker="D">
E o outro ponto é, se tiver que fazer uma bancarização, não faz sentido não ser pela SCD, porque nenhum bancarizador faz um serviço de bancarização de graça.
</line>

<line speaker="D">
Eles cobram. E qualquer bancarizador vai cobrar mais do que a nossa própria SCD vai cobrar. Por mais que a gente tenha um custo, que não é aquele lá, que eles me bateram de volta. Eles falaram isso aí é o custo de funding, não é o custo de bancarização.
</line>

<line speaker="G">
O que eu te falei é que hoje, no nosso PNL, não tem um custo alocado para o custo de SCD.
</line>

<line speaker="D">
De bancarização.
</line>

<line speaker="G">
Não tem. Então hoje é assim, é na SCD e você não tem custo no seu PNL. Falei, beleza.
</line>

<line speaker="D">
É de graça.
</line>

<line speaker="G">
Falei, tá bom, mas gente, eu preciso fazer uma conta aqui.
</line>

<line speaker="G">
Aí eu tenho que falar com pulando, ciclando, que nem pessoas que eu costumo falar normalmente, mas hoje eu não tenho esse custo, entendeu? É sem custo, parece que você deu, mas eu quero continuar assim, entendeu?
</line>

<line speaker="B">
E assim, eu não posso te retirar.
</line>

<line speaker="I">
É, boa.
</line>

<line speaker="B">
O nosso banco aí, que dá pra fazer esse processo, né?
</line>

<line speaker="G">
Mas, rapidinho, não pode continuar sendo na SCD?
</line>

<line speaker="B">
No outro ponto que a gente vai levar, Não, não.
</line>

<line speaker="D">
Pode, pode, não, é mais que eles tinham trazido outras propostas ali, né, o pessoal da Payflow, e aí eu questionei mais para entender do lado do Sérgio e do Ricardo se tinha alguma estratégia de bancarizar com outro bancarizador, porque no passado, não tão distante, o Sérgio chegou a falar de bancarizar um outro bancarizador, não usar SCD.
</line>

<line speaker="B">
Até.
</line>

<line speaker="D">
Tchau.
</line>

<line speaker="D">
Até acho que mudaram de ideia.
</line>

<line speaker="B">
Mas pode ser handbank, gente.
</line>

<line speaker="B">
Pode ser várias coisas aí, sabe?
</line>

<line speaker="B">
E eu só com uma coisa que eu acho que não faz muito sentido no que eles comentaram ali, que é, ah, não, vou pegar outros aí, gera concorrência e a galera baixa o preço, né?
</line>

<line speaker="I">
Não é nada, né?
</line>

<line speaker="B">
É difícil a gente concorrer, o Santa ideia é entrar como concorrente para baixar o preço, pô, seria inocente.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="D">
Sim.
</line>

<line speaker="D">
Sim.
</line>

<line speaker="D">
Aí a gente vai ter que amarrar bem esse contrato aí, né? Principalmente do antecipo.
</line>

<line speaker="D">
O que vai ser Payflow, o que acredita as fintechs, o que acredita as SCDs.
</line>

<line speaker="D">
Mas, enfim.
</line>

<line speaker="B">
Uma coisa que eu acho que a gente precisa ver com relação ao antecipo, Pelo menos com a entrada da Big Flow.
</line>

<line speaker="B">
Eles não têm um modelo de contrato.
</line>

<line speaker="B">
de assinatura do ixtyne, nada do tipo aí, o pessoal entra no aplicativo e simplesmente valida a biometria e o dinheiro está na conta.
</line>

<line speaker="B">
Isso faz com que o produto dele seja muito barato em termos de operação, vocês sabem.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
A gente tem que ver se realmente a gente precisa do contrato Tá dessa natura?
</line>

<line speaker="B">
ver se a gente consegue simplificar, porque a gente vai ter custo de assinatura de contrato aqui e outras coisas também, ou seja, o antecipo vai começar a gerar prejuízo dentro do nosso modelo se não puder cobrar os 30 reais de antecipação, não sei se a gente vai mudar esse modelo ou não É...
</line>

<line speaker="G">
Não, então, mas aí o modelo deles eles cobram por RH, entendeu?
</line>

<line speaker="G">
Vai reagar a paga.
</line>

<line speaker="B">
Sim, mas o RH paga, mas ele paga em risório, é muito pouco.
</line>

<line speaker="B">
Sabe, esta é o hoje.
</line>

<line speaker="G">
Depende, né?
</line>

<line speaker="G">
Ele paga um valor fixo por pessoa. Se você fecha uma empresa, aí depende do uso.
</line>

<line speaker="G">
Que aí a galera usa.
</line>

<line speaker="K">
Acho que alô, travou.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Travou? Sei. Mas eu acho que precisa ser feito esse levantamento, tá? Não sei se a gente precisa entender a questão de custos aí, tá? Porque o modelo da Payflow ali, no modelo do Brasil, não se paga. Minha visão, tá?
</line>

<line speaker="B">
A conta não vai fechar.
</line>

<line speaker="D">
Não, era por isso que eu fui fazendo essas perguntas, entendeu?
</line>

<line speaker="D">
Porque na minha cabeça eu já comecei. Aí a gente contrata um PSP, a gente não sei o quê, o produto é um produto muito barato, não vai...
</line>

<line speaker="D">
vai pagar esse negócio aqui.
</line>

<line speaker="D">
Eles têm aquele self-funding também, como modelo lá, mas entendi que é muito pequeno e é uma barreira de entrar em alguns RHs, provavelmente, essa questão do self-funding.
</line>

<line speaker="B">
Não sei, porque teoricamente a empresa deveria dar permissão para acreditares movimentar uma conta bancária que ela...
</line>

<line speaker="B">
Deu pra gente, né?
</line>

<line speaker="B">
Esse é o meu.
</line>

<line speaker="G">
É, eu caí, tá, gente?
</line>

<line speaker="G">
Mas, assim, eu já entrei nesse papo, até com o time lá de...
</line>

<line speaker="G">
pra Chile, o Otávio, que quando a gente fez as contas aqui de pricing do BP também, a gente estava levando em consideração seguir o modelo pay flow comercial.
</line>

<line speaker="G">
aqui no Brasil. Então, preciso voltar com eles até ver isso e bater um papo com a Petro também para falar sobre a visão deles, explicar o que a gente...
</line>

<line speaker="G">
faz aqui e se faz sentido ou não, se a conta vai fechar, né?
</line>

<line speaker="G">
Tem várias pontinhas em abertas de como a gente vai replicar o modelo da Paypal aqui no Brasil.
</line>

<line speaker="G">
É... E aí acho que tem essa conversa mais de negócio.
</line>

<line speaker="G">
Barra comercial.
</line>

<line speaker="G">
Obrigada.
</line>

<line speaker="G">
Acho que eu vou até pedir já essa agenda.
</line>

<line speaker="D">
E outra coisa é aquele tempo deles ali para integrar um novo...
</line>

<line speaker="D">
Uma nova ferramenta, né? Eu achei muito alto, 120 dias.
</line>

<line speaker="D">
Para integrar.
</line>

<line speaker="D">
uma ferramenta de RH diferente, Isso é coisa nova, né?
</line>

<line speaker="D">
Sim, mas ainda assim tem aquele ponto.
</line>

<line speaker="D">
Quando é novo, entre aspas, porque...
</line>

<line speaker="G">
Já tem 10, né?
</line>

<line speaker="D">
Entre os diferentes países é customizado, então, assim...
</line>

<line speaker="D">
pelas conversas com o Sérgio eu tenho a impressão que na cabeça dele pelo fato deles terem integração com a ADP a gente já teria aqui integração no Brasil e não, é assim a integração com a ADP na Espanha é uma coisa integração com a ADP no Brasil é outra coisa ainda teria que se construir, acho que isso a gente tem que deixar visível para o CED e para o Ricardo, não sei se eles estão nessa página, eu particularmente ainda não falei sobre isso.
</line>

<line speaker="D">
E até entre empresas, porque é muito comum nessas ferramentas de RH ter customização.
</line>

<line speaker="D">
Então, não quer dizer que houve uma integração...
</line>

<line speaker="D">
A empresa do Paulo Fusos.
</line>

<line speaker="D">
Tem uma empresinha chamada Paulo Fusos em São Paulo que vende parafusos. Eu acho muito engraçado. Mas não quer dizer que o Paulo Fusos usando o ADP Estando pronto, que a mercearia da Márcia...
</line>

<line speaker="D">
usando ADP vai funcionar, sem nenhuma mexida, entendeu? Eu tenho a sensação de que eles têm essa expectativa e que a gente precisa aterrissar com eles, que não é bem assim.
</line>

<line speaker="D">
Nesse sentido, eu acho que ali a POC que o time do Zaca tá fazendo, com a Amanda, com o Lucas...
</line>

<line speaker="D">
É importante para ver se a gente consegue encurtar esse tempo de fazer uma nova integração.
</line>

<line speaker="D">
Porque eles ainda estão fazendo muito manual esse processo e é muito demorado.
</line>

<line speaker="G">
Eu concordo 100% com a Lu, e até o ponto que eu vi da pauta que você falou, se vale a pena, questão de esforços do time, né?
</line>

<line speaker="G">
Eu acho que são blocos distintos. O produto integrado é uma coisa, a gente tem uma solução ali também.
</line>

<line speaker="G">
rápida, ágil, melhor do que a manual, seria a outra. E a gente deveria existir os dois formatos.
</line>

<line speaker="G">
É...
</line>

<line speaker="G">
Até porque se eu não tivesse a solução pronta, azar, porque eu não vou ter do da Payflow, sei lá, em janeiro. Não vou ter pronto. Não faz sentido eu continuar esse meu processo de venda que eu estou contigo aqui.
</line>

<line speaker="G">
Eu estou começando a parar com os clientes, porque a pessoa não quer avançar nem ler meu contrato, porque eu não tenho a solução automatizada para...
</line>

<line speaker="G">
oferecer para ela, que eu comentei que eu teria, entendeu?
</line>

<line speaker="G">
Então, assim, como é que a gente equilibra também esses tempos e movimentos aqui das soluções para...
</line>

<line speaker="G">
para coordenar e todos os times trabalharem em na mesma direção e com os tempos certos.
</line>

<line speaker="D">
Mas é isso, o que me parece é que não é esforço desperdiçado do time, vejam se vocês concordam.
</line>

<line speaker="D">
estudar levantar a migração para o cartão de benefícios para a Pumelo qualquer coisa nesse sentido a gente vai ter que fazer New Age e entender como o cartão de benefícios, tanto o atual quanto o novo, o atual hoje com orbital quanto o novo, integrariam com o portal do RH da Payflow.
</line>

<line speaker="D">
Eu acho que isso são coisas que a gente poderia ir trabalhando anyway.
</line>

<line speaker="D">
Agora, portal do RH nosso e antecipo, eu não faria nenhum esforço do nosso lado agora.
</line>

<line speaker="D">
porque entendo que a ideia é usar ao máximo tanto...
</line>

<line speaker="D">
headcount.
</line>

<line speaker="D">
quanto estrutura técnica do lado da Payflow, sabe?
</line>

<line speaker="D">
Eu não sei, Isaac, a gente tá fazendo alguma coisa nesse sentido agora?
</line>

<line speaker="L">
Ainda não. Tem backlog, mas nada em andamento.
</line>

<line speaker="L">
o foco agora está todo no cartão de benefícios O Janerson parou um período para poder fazer esse levantamento.
</line>

<line speaker="D">
Eu deixaria isso e as POCs tentando fazer...
</line>

<line speaker="D">
nossas piratinhas para conectar no sistema do RH. Acho que essas são coisas que valem o investimento do tempo do time.
</line>

<line speaker="D">
e que a gente continuaria atacando.
</line>

<line speaker="G">
Qual é a sua aposta do Piratinha? A gente consegue ver quando um resultado...
</line>

<line speaker="L">
Tinha uma pendência de segurança por conta do banco de dados, eu não sei se teve resposta já, porque tem dados reais na base de staging.
</line>

<line speaker="D">
Mas aí pinga a Amanda, Zaca, para entender.
</line>

<line speaker="D">
Teve uma conversa com o Itiops.
</line>

<line speaker="L">
Na semana sexta.
</line>

<line speaker="D">
Pra eles levantarem um ambiente de homologação com dados fake pra gente poder fazer nosso teste. A gente tá pendente, não é nem do time de InfoSec, nem nada. A gente, nesse momento, tá dependendo do time de ITO. Tá bom. Eu vou... Eu tô me assantando.
</line>

<line speaker="B">
Mas por que a gente precisa ter acesso a esse dado com um benchmark?
</line>

<line speaker="B">
Sabe, a gente tá falando de...
</line>

<line speaker="D">
Não, é que hoje não tem...
</line>

<line speaker="D">
A gente não tem hoje um ambiente sem dados reais.
</line>

<line speaker="D">
na Senior. Tanto o ambiente de homologação hoje da Senior quanto a produção está com dados reais. A gente queria poder acessar a homologação com dados feitos para a gente poder fazer nossos testes.
</line>

<line speaker="B">
E os outros clientes, todos eles têm dados no bitfake da SEMI?
</line>

<line speaker="B">
Porque assim, gente, se a gente não consegue resolver por conta própria esse problema aqui, quando for partir para a próxima empresa que está com a C e precisar validar o processo, a gente vai falar para eles, olha, a gente precisa de um ambiente homologado porque os dados são reais aqui.
</line>

<line speaker="B">
No meu ponto de vista, a gente deveria tentar resolver esse problema aqui como se fosse uma caixa preta. Acredito que seja uma empresa que não quer abrir os dados para a gente.
</line>

<line speaker="L">
E aí E aí E aí E aí Outro ponto que me preocupa é esse comentário da Ana Lúcia, que acontece também para qualquer produto de RH.
</line>

<line speaker="L">
Tem customizações e...
</line>

<line speaker="L">
meio que forks do principal com mudanças que a gente sempre vai ter que ajustar.
</line>

<line speaker="L">
a própria a própria senhora na conversa que a gente teve junto com a Luísa.
</line>

<line speaker="L">
Quase tudo que você pede, eles têm uma versão para esse cliente, ele tem que cobrar a parte. Então, imagino que cada cliente tenha um produto sênior diferente.
</line>

<line speaker="B">
Aí o pessoal me pergunta o quanto de aprendizado a gente está fazendo aqui se a gente está buscando o processo interno.
</line>

<line speaker="B">
Nossa, mas é...
</line>

<line speaker="L">
Sim.
</line>

<line speaker="B">
Fica aí pra vocês perguntarem.
</line>

<line speaker="L">
Sim, se aqui já tem dificuldade, imagine fora.
</line>

<line speaker="D">
Mas eu acho que nesse caso aqui, Aurelio, eu acho, tá? Que a gente está falando de uma coisa um pouco diferente.
</line>

<line speaker="D">
É...
</line>

<line speaker="D">
Acho que o que a gente... O que o pessoal estava tentando fazer era pior. O pessoal de CorpTools estava querendo desenvolver uma camada intermediária no ambiente de homologação pra trafegar dados fakes no meio do caminho. E ele falou não.
</line>

<line speaker="D">
porque senão a gente não está validando nada. Acho que o principal ponto é a gente validar que a gente viajante consegue bater na Senior sozinha e capturar o que a gente precisa.
</line>

<line speaker="D">
É que a gente está falando de um time de desenvolvimento dentro da Creditas acessando dados.
</line>

<line speaker="D">
Dos tripulantes da Creditas. Eu acho que por isso talvez seja mais sensível, sabe? Uhum.
</line>

<line speaker="G">
Tchau.
</line>

<line speaker="D">
E aí, eu acho que quando a gente... E a gente está testando, né? E aí, quando a gente vai falando disso para outros clientes, aí o cenário, eu acho que muda um pouco.
</line>

<line speaker="B">
É, muda também porque teoricamente o nosso time também não pode ter acesso aos dados das empresas.
</line>

<line speaker="L">
Obrigado.
</line>

<line speaker="M">
Sim.
</line>

<line speaker="B">
É isso aí.
</line>

<line speaker="M">
Mas é menos crítico, né? Aqui é... Não, na verdade é o mesmo problema, tá? Na verdade, assim, gente, quando tá no comercial, é... Mas aí, gente, também tem uma questão do comercial aqui...
</line>

<line speaker="G">
que eu vou ter que pensar na objeção. Porque a objeção é constante. O cara sempre vai me falar, eu não quero fazer porque tem esse problema de informação. Hoje a gente recebe uma lista de vidas. A pessoa também acha ruim a gente estar compartilhando. Aí a gente explica que a gente não tem acesso, sobe num portal, etc. E aí tem todo o trabalho de venda do time comercial. Então acho que aqui é pra gente dividir metade do lado de vocês e metade do nosso lado também.
</line>

<line speaker="G">
Pra gente pensar como a gente vai Por isso que é importante esse teste aqui em casa, porque a gente está vivendo com eles. Eu também vou ter que pensar no pitch e no nosso formato de fala para fechar e conseguir.
</line>

<line speaker="D">
Sim.
</line>

<line speaker="G">
Último ponto, ainda falando... Só não peguei qual que era, quando que a gente veria esse resultado da POC, que eu caí...
</line>

<line speaker="D">
A gente precisa pegar essa dada com a Etiops, Luísa, teve a conversa na sexta-feira com eles, aí a gente manda, o Osaka manda para a gente aqui no Async.
</line>

<line speaker="D">
Tá bom. Eu só tenho um ponto lá do cartão do Vals, que eu quero falar.
</line>

<line speaker="D">
Sim.
</line>

<line speaker="D">
Então, só para ver, aproveitando a transcrição, que a Gabi entrou aqui também.
</line>

<line speaker="D">
Esforços que...
</line>

<line speaker="D">
entendemos que vale a pena manter do nosso lado.
</line>

<line speaker="D">
A POC.
</line>

<line speaker="D">
de a gente tentar acessar a Cine, etc.
</line>

<line speaker="D">
pelas questões de como é travado e moroso do lado da Payflow essa questão de conectar numa ferramenta nova.
</line>

<line speaker="D">
A gente falou esforço de estudar, levantar toda a questão de cartão de benefícios, porque isso a Payflow também não vai resolver para a gente.
</line>

<line speaker="D">
E aí, cartão de benefícios, a gente tem que fazer um estudo onde o cartão de benefícios pode estar conectado no portal do RH da Payflow ou no nosso portal do RH, porque depende um pouco do tempo das coisas, né?
</line>

<line speaker="D">
Portal do RH, a estratégia seria aproveitar da Payflow, então a gente não deveria demandar esforço nisso agora.
</line>

<line speaker="D">
E o antecipo, também a gente não deveria demandar esforço nisso, a gente só precisa entender um pouco melhor o desenho do produto, como é que ele vai se pagar, a parte da bancarização.
</line>

<line speaker="D">
porque a parte da bancarização ficando na SCD, acho que também tem uma questão de um estudo nosso aqui, mesmo que pequeno, de entender como é que a gente integra esse produto.
</line>

<line speaker="D">
sistema Payflow no front da Creditas usando a nossa SCD como bancarizador, né?
</line>

<line speaker="D">
É isso.
</line>

<line speaker="D">
E o último tema... Tem um último tema, Isaac, a ver se você concorda ou discorda, traz sua visão. A gente hoje tem um time de catéleo de benefícios, que cuida de antecipo, cartão de benefícios e consignado, basicamente. Esse time vai ser desfeito, porque o maior esforço que a gente tem ali é consignado o legado e com a migração que a gente está terminando ali do admin para servicing, boa parte do esforço desse time, ele se encerra. Manter um time de pé.
</line>

<line speaker="D">
Para fazer sustentação de antecipos e cartão de benefícios, me parece que é uma coisa que não se paga, sabe? O custo-benefício, o retorno. Gastar com pessoas para isso e tudo mais. E hoje já está meio que um mix, porque o nosso time hoje de HR Tech está fazendo coisas que são, se a gente olhar, sustentação. E não é projeto.
</line>

<line speaker="D">
Tchau.
</line>

<line speaker="D">
Então a gente também tem que dar uma pensada um pouco nessa estratégia aqui.
</line>

<line speaker="D">
Se a gente oficializa...
</line>

<line speaker="D">
que de fato esse time faz essas coisas.
</line>

<line speaker="D">
O meu único ponto de preocupação aqui é...
</line>

<line speaker="D">
o que a gente vai priorizando nessa sustentação, porque senão a gente cove o risco, e eu tenho a sensação de que isso já está acontecendo um pouco, desse time ficar muito tempo fazendo sustentação e as coisas novas não andarem. Então acho que tem esse ponto também para a gente dar uma pensada aqui e refletir.
</line>

<line speaker="L">
A gente vai conversar sobre isso também no final da tarde, né?
</line>

<line speaker="D">
Sim. Comigo. Não, mas eu acho que é bom esse grupo também, a gente pensar um pouco junto.
</line>

<line speaker="D">
Porque assim, por exemplo, manter dois headcounts mais PM para tratar a catéria O desse produto e a gente ainda ter três pessoas para fazer as coisas novas, a gente está falando de um custo de cinco a sete pessoas.
</line>

<line speaker="D">
para produtos que ainda nem se pagam.
</line>

<line speaker="D">
E eu acho que não faz nem sentido a gente ter tudo isso de gente nessas frentes, sabe?
</line>

<line speaker="D">
a gente vai ter essa conversa com o Igor e tudo mais, mas se a gente for colocar tudo isso dentro do time com os três devs que a gente tem ali, A gente só tem que tomar bastante cuidado pra gente não começar a ficar...
</line>

<line speaker="D">
mexendo em sustentação, sustentação, sustentação, e a gente não avançar com as coisas novas.
</line>

<line speaker="L">
Ainda mais com a migração para o voucher de todos os clientes, imagino que vai ter um volume grande de tickets.
</line>

<line speaker="G">
Mas você não entende o que seria a proposta então, Nalu?
</line>

<line speaker="D">
Minha proposta é não manter esse time apartado, a gente realmente deixar aqui.
</line>

<line speaker="D">
só que com um controle muito firme sobre o que a gente vai priorizar nessa sustentação ou não. Eu acho que hoje a gente está deixando o próprio time... Esse outro time que fazia isso vai fazer o quê?
</line>

<line speaker="D">
A gente está desmanchando o time.
</line>

<line speaker="D">
Obrigada. A gente está desmanchando, a gente está realocando as pessoas.
</line>

<line speaker="G">
Aí não daria para trazer mais uma pessoa para cá? Fica muito?
</line>

<line speaker="D">
Eu acho que quatro pessoas nesses produtos, eu acho que é muito radical. É porque chegou a questão. Sabe? A questão do custo.
</line>

<line speaker="D">
O meu ponto é, eu só acho que a gente tem que ser mais firme.
</line>

<line speaker="D">
na priorização do roadmap. Eu acho que tem muita coisa que o time está fazendo ali que não necessariamente vai se pagar, ou que está fazendo sentido, quando a gente olha para o médio e longo prazo. Então, a sustentação tem que ser priorizada olhando o que realmente precisa ser feito, o que está doendo muito agora e o que está gerando muito impacto.
</line>

<line speaker="D">
Sabendo onde a gente quer chegar no mais longo prazo, tem coisas que eu acho que a gente não deveria fazer.
</line>

<line speaker="G">
É porque, assim, minha dor é só o seguinte, eu concordo com você que a gente acaba se perdendo muito quando a gente faz o dia a dia, que é o operacional, ao invés da estratégia, que é do longo prazo.
</line>

<line speaker="G">
É...
</line>

<line speaker="G">
E aí quando a gente tem um time consolidado, isso tende a cair mais. É muito difícil, a gente tem mais tendência a apagar incêndio do que ficar fazendo as coisas estratégicas. É natural do ser humano, a gente aqui vive isso.
</line>

<line speaker="G">
Mas, volta e meia, vejo aqui do Tim, acionando lá no grupo, que tem empresa falando assim, mas isso agora eu vou solicitar o Tiani. Então, é muito difícil esse controle. Porque o cara fala que vai ser um Tiani, então vai ser um Tiani a prioridade e vou. Então, como é que a gente vai se organizar para, de fato, a gente garantir isso? Então, eu tenho um pouco de receio, tá? Só esse...
</line>

<line speaker="D">
Não, eu concordo, mas eu acho que é isso. Essas coisas que são muito urgentes, que o RH vai dar um churn e etc, a gente tem que resolver.
</line>

<line speaker="D">
Tem muita coisa técnica que a gente, de repente, está fazendo ali com os times que a gente não deveria estar fazendo, entendeu?
</line>

<line speaker="D">
E a gente deveria estar alocando esse tempo já pensando no mais de longo prazo. Eu acho que a sustentação tem que ser, de fato, um problema que está rodando agora, alguém que está gritando, isso a gente tem que sair e resolver.
</line>

<line speaker="D">
Não sendo isso, a gente não deveria estar colocando esse esforço agora, minha visão.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="B">
O caso é que rolou, por exemplo, sexta-feira, tá?
</line>

<line speaker="G">
Tela sem antecipar.
</line>

<line speaker="G">
Mas não é idade, né?
</line>

<line speaker="B">
O cliente reclamou do churn, não conseguiu cartão de benefício e tudo mais. Mas assim, eu não sei se só chegou na gente sexta-feira, mas o cliente está com um problema faz um mês e a gente resolveu alardar que o negócio vai dar churn no último dia do mês. Ou seja, a gente tem algum erro de processo aqui. Ou o cliente não avisou a gente com antecedência que estava com problema, né?
</line>

<line speaker="B">
que ele estava desde o começo do mês, ou a gente que ficou postegando aqui até chegar o último dia.
</line>

<line speaker="B">
Para que o cliente reclamasse que não tinha renda. Só para trazer isso.
</line>

<line speaker="H">
E aí E aí E aí E aí E aí E aí Tchau.
</line>

<line speaker="G">
Eu vou até checar aqui com o time, tá? Mas é...
</line>

<line speaker="G">
Para mim, só acendeu a lanterna na sexta-feira.
</line>

<line speaker="H">
Eu fiquei com uma dúvida aqui em relação a...
</line>

<line speaker="H">
Bom, eu posso ter me perdido. Em relação ao que a gente vai fazer...
</line>

<line speaker="H">
Quando a gente fala de pomelo, né? Tipo orbital versus pomelo.
</line>

<line speaker="H">
Eu entendo que tem uma agenda que ela é urgente, urgentíssima, que a gente precisa dar vazão com a Orbital, que é quem está hoje dentro de casa, que eles precisam transacionar os nossos cartões de benefícios, mas aí como é que a gente vai fazer em relação ao futuro, não tão longo prazo desse produto, né? A gente tem um... Na hora que eu saía, a Nalu estava falando disso, né? Aquele monte de customização, coisas específicas, que a Orbital diz que tem, ah, Acreditas é assim, o outro é assado, parece que a gente tem um monte de problema ali com a Orbital, a gente vai tocar isso em paralelo?
</line>

<line speaker="H">
Vamos.
</line>

<line speaker="D">
Minha sugestão é não, tá? Minha sugestão é a gente agora resolve coorbitar só o que tem para resolver, para emitir as coisas e resolver problemas enquanto a gente cria um novo cartão papomelo que já é a estratégia do cartão unificado.
</line>

<line speaker="G">
Não, a gente viveu até agora do jeito que é o produto. A gente vai continuar vivendo até a gente ficar com medo. E aí a gente precisa correr para a gente conseguir fazer isso mais rápido. Na Lufa, menos de quatro meses é difícil. Então, assim, como é que a gente se organiza aqui para daqui a quatro, cinco meses a gente fazer essa migração para Pomego?
</line>

<line speaker="G">
E acho que tem um pouco de diverticado como a Ivalo falou nisso, a gente definiu...
</line>

<line speaker="G">
Ficar um pouco, ficar mais claro e até no papel, tipo no documento ou no slide, o que vai ser a estratégia do cartão? O cartão vai ter o quê? Como é que vai ser? Exatamente tudo bonitinho. E...
</line>

<line speaker="G">
Beleza, feito isso, quanto que a gente vai negociar lá com a...
</line>

<line speaker="G">
com a Povelo, a parte comercial, vai ser isso, fechou, vamos assinar contrato, beleza, os tags são esses, e a gente manda a bola lá em casa.
</line>

<line speaker="G">
Então, está do meu lado essa parte estrutural do documento e do produto.
</line>

<line speaker="L">
Bom, eu levantei a mão só para comentar sobre o capacito do time pensando em trazer o catelial para esse time. Mesmo que o foco seja self-healing, até porque é um time que já tem que ter esse mindset, né? Desaiar para resolver. Até tanto pensando em melhorias, mas pensando também em correções, em atendimento de tíquete, sempre pensando em self-healing. Eu acho que vai ter um período que o time vai estar mais...
</line>

<line speaker="L">
indisponível, vai ter uma pessoa mais focada em tocar esses temas, mas com o tempo, se isso der certo, a gente começa a ter de novo três pessoas livres.
</line>

<line speaker="L">
Mas eu entendo que o caminho é esse.
</line>

<line speaker="D">
Eu acho que a gente tem que acelerar isso agora, Zaca, porque não tem muita coisa em aberto. A estratégia é ir para cartão de benefícios, mas a gente ainda vai ter que levantar uma certa coisa para o time realmente ter um roadmap para trabalhar em cartão de benefícios.
</line>

<line speaker="D">
e essas outras coisas.
</line>

<line speaker="D">
Eu acho que vale a pena a gente...
</line>

<line speaker="D">
acelerar essa questão do self-healing, deixar as coisas organizadas. Porque aí quando começar a cair demanda mais de projeto pra gente trabalhar mesmo, o time já tá mais desafogado, sabe?
</line>

<line speaker="D">
com esse cartelioio.
</line>

<line speaker="L">
E a Luísa queria os minutos dela, mas ainda me preocupa os temas, né, ter dois temas tão grandes com duas pessoas livres, assim, imagino, por um bom tempo.
</line>

<line speaker="L">
Quem está falando de...
</line>

<line speaker="L">
de uma mudança muito grande no cartão de benefícios e ao mesmo tempo uma mudança também muito grande no antecípio.
</line>

<line speaker="D">
Não, mas é que pra mim, antecipo, a gente não vai usar esse headcount pra fazer.
</line>

<line speaker="L">
Nem pra migrar pro app? As coisas?
</line>

<line speaker="D">
Pra mim isso aí é a galera lá da Payflow que a gente vai...
</line>

<line speaker="L">
Tá bom, tá bom. Vai entender como é que usa também o headcount deles. Lembra que o M&A é uma aquisição, a gente está adquirindo solução em pessoas. Tá bom, perfeito.
</line>

<line speaker="D">
E pra mim, assim, a estratégia seria... Pra mim, a estratégia é antecipe portal do RH, o que tiver que fazer, a galera que vem com a Payflow toca, a gente alinha, desenha junto, mas deixa eles tocando, e a gente fica aqui focado na questão do cartão de benefícios.
</line>

<line speaker="L">
Tá bom. É, tem um choque cultural, imagina, vai ter adaptação deles.
</line>

<line speaker="G">
Não, isso vai ser super fácil.
</line>

<line speaker="G">
Pessoal, você vai falar um pouquinho alto, um pouquinho rápido.
</line>

<line speaker="D">
Mas nada que a gente resolva. Tá bom. Vamos lá, último ponto que eu preciso falar pra gente fechar.
</line>

<line speaker="G">
O cartão, a Erika mandou uma mensagem hoje falando, preciso que...
</line>

<line speaker="G">
eu tenho... Qual que é o ponto? Ela precisa do fluxo de caixa, que o dinheiro fica travado nesse modelo voucher. Então, ela precisa que a migração ocorra até o dia 15 agora de dezembro. Ela botou a data. Sim.
</line>

<line speaker="G">
Só que assim, enviava essa data 15 de dezembro, porque as pessoas precisam receber o cartão, as pessoas precisam desbloquear o cartão, o RH precisa ser comunicado. E até agora, a gente não tem os dois funcionando no cartão, tanto o pedido quanto a segunda via. Primeiro fluxo.
</line>

<line speaker="G">
tivemos problemas, funcionamos, segundo fluxo tivemos problemas, agora precisamos testar se vai funcionar. Então, vamos receber o pedido da segunda-feira provavelmente a partir dessa quarta-feira, tá?
</line>

<line speaker="G">
E aí a gente vai ter que testar. Em paralelo, pedir ajuda do Mazurki com a pessoa mais sênior da Cielo, pra gente conseguir escalar o tema e entender essa questão de aceitação. Mas eu acho, que eu já vou botar na mesa, que a aceitação vai ser um risco.
</line>

<line speaker="G">
E que a gente talvez tenha esse problema. E aí o pessoal toma a decisão junto. Porque eu também não vou ficar em barreira na data da migração por causa da aceitação de algumas máquinas que não estão acontecendo.
</line>

<line speaker="G">
Então, eu vou colocar, o risco é esse, queremos tomar essa decisão, vamos tomar e beleza.
</line>

<line speaker="G">
e aí tem esse prazo Então, o que é esse prazo do Comunicar.org para as pessoas receberem o cartão, ativarem o cartão e funcionar o cartão?
</line>

<line speaker="G">
imagino que seria a data mais próxima, mais fácil, 15 de janeiro, se a segunda via estiver funcionando certa.
</line>

<line speaker="G">
Certo? Vocês concordam?
</line>

<line speaker="G">
Falei rápido?
</line>

<line speaker="D">
Zaca, tecnicamente, do nosso lado e da orbital, tem alguma coisa pendente ainda?
</line>

<line speaker="L">
Acho que é só esses testes, né?
</line>

<line speaker="L">
A gente vai garantir agora chegando a segunda via de todo mundo.
</line>

<line speaker="D">
Então, assim, não temos mais desenvolvimento do nosso lado nem da orbital.
</line>

<line speaker="D">
Agora é testar o novo lote aí que a gente vai remitir para entender a aceitação e se tem algum bug que não pegamos, é isso?
</line>

<line speaker="L">
É isso.
</line>

<line speaker="L">
Teve aquele último ajuste da notificação no app, né?
</line>

<line speaker="L">
de mapeamento da situação.
</line>

<line speaker="G">
A única dúvida é a parte do fluxo da jornada do Pathy, que hoje ele entra lá...
</line>

<line speaker="G">
E ele fala, eu sou Pathy, eu não sou Pathy. Aí se ele é Pathy, tem que carregar no bucket do... No ebito não, Pathy. Refeição, alimentação, é. E aí, isso é uma coisa que pra mim não está tão claro como que deveria ser. E eu queria um papo até com duas pessoas do mercado de RH, até pra ver como é que funciona. Se deveria ser autodeclarado, ou se deveria bater lá no governo e falar, cara, esse cara é Pathy, então beleza, tem que travar aqui, ele só pode subir nesse modelo.
</line>

<line speaker="G">
Ou não, eu posso deixar o cara autodeclarado. Obrigado. Esse ponto é simples? Não? Porque assim, imagina que se a gente tem que tomar uma decisão de não ser autodeclarável, tem que fazer algum desenvolvimento, demora, isso vai ser medulho. Hoje é uma flag, né? Eu não sei onde consultar isso. Talvez a gente não tenha onde consultar.
</line>

<line speaker="L">
Então acho que o único caminho é autodeclarado.
</line>

<line speaker="G">
Boa noite.
</line>

<line speaker="G">
Na dúvida, vamos no autodeclarado e depois migramos e acertamos e fazemos dar para o negócio funcionar, certo? Sim. Então é isso. Mas se não for autodeclarado, a gente vai ter que entender onde que eu vou consultar isso, né? Que serviço. Onde fica publicado isso, né?
</line>

<line speaker="G">
Então, vocês acham que eu posso trabalhar com a data 15 de janeiro?
</line>

<line speaker="G">
Depois do teste, né? Depois do teste.
</line>

<line speaker="H">
A gente está falando daquele ponto da Érica, né?
</line>

<line speaker="H">
A gente precisa falar com ela.
</line>

<line speaker="H">
Eu não assumiria...
</line>

<line speaker="D">
O que tem o rolê da Érica? É que assim, tá todo mundo falando a Érica, a Érica, qual que é o problema?
</line>

<line speaker="G">
A grana, porque hoje, como a gente tem a questão da garantia, a gente tem que deixar travado um valor alto de garantia com o hospital.
</line>

<line speaker="G">
E aí, quando a gente muda o modelo do modelo Voucher, não precisa dessa garantia. No modelo crédito, precisa. Então, a mudança de funcionalidade impacta diretamente no caixa preso. E ela precisa desse dinheiro. Então, ela está louca.
</line>

<line speaker="D">
Ela precisa desse dinheiro esse ano ainda. E por que ela está falando desse dinheiro? Porque nós recebemos um pedido de aumento de aposta de capital da Pomelo para a operação de cartão de crédito.
</line>

<line speaker="H">
Legenda Adriana Zanotto Foi por isso que eu saí aquela hora aqui. Eu vou falar com a Erika agora, meio dia de novo, porque assim, a Pomelo tá fazendo um cálculo de TPV, que não tá batendo com o nosso. Eu tô tentando equalizar as coisas ali com o Lucas e com o Thiago pra entender esse pedido deles. Então assim, quanto antes a gente tiver dinheiro liberado, aí tô fazendo uma inferência minha, não falei isso com a Erika.
</line>

<line speaker="H">
A gente pode usar parte desse dinheiro... para jogar para o aporte lá que a Pomelo está pedindo. Então, acho que é essa mudança de bucket que ela está pensando em fazer. Então, assim, eu acho que é super urgente o tema aqui, Aí quanto antes a gente conseguir liberar o dinheiro...
</line>

<line speaker="D">
Mas tem um outro problema, me colocando no lugar do RH e do cliente, etc.
</line>

<line speaker="D">
E eu acho que a gente ainda não tem uma boa aceitação para liberar o cartão.
</line>

<line speaker="D">
A gente até agora não conseguiu fazer testes que o cartão passa na maior parte dos estabelecimentos. Aí por conta dessa questão do dinheiro, a gente vai penalizar a experiência do cliente que já está super atritado porque o nosso produto hoje não é bom já.
</line>

<line speaker="D">
Mas acho que vai antes até, não é? Vai antes até. Ainda nem está funcionando a segunda via do cartão, a gente nem sabe.
</line>

<line speaker="G">
Tipo, até agora eu não tenho meu cartão pra testar. A gente precisa fazer alguns testes ainda. E a gente tem essa conversa com o cara da Cênio que vai dar a Cielo pra acontecer. Então tem duas coisas pra acontecer que eu não consigo ainda falar isso pra ela. Mas assim, eu queria dar uma resposta que esses são os pontos. Se a gente resolver tá tudo ok, eu tenho um cronograma de disparo pra regar, de chegar nele, de desbloquear, quanto tempo?
</line>

<line speaker="G">
30 dias, entendeu? Só pra dar uma... resposta para ela um pouco mais estruturada e com prazo diante de dois pontos que estão bloqueados hoje para a gente. Mas o negócio da segunda via, eu me perdi.
</line>

<line speaker="D">
Está travado aonde? É com a gente?
</line>

<line speaker="G">
Não, agora já foi. Agora a gente vai receber. Esperar o prazo. Quarta, quinta-feira deve chegar pra gente.
</line>

<line speaker="G">
A partir de agora.
</line>

<line speaker="D">
Eu entendo, Gabi, o ponto da Érica.
</line>

<line speaker="D">
Mas eu acho que o risco aqui da gente não atender o prazo da Erika é bem alto.
</line>

<line speaker="H">
Sim, não, a gente vai precisar falar sobre. Eu acho que assim, vale aqui, Zaca, talvez ter uma visão mais bola no chão desse prazo de 15 de dezembro, pra gente voltar com ela e ver o que dá pra fazer. Mas assim, eu tentaria voltar com ela muito rápido. Tipo, entre hoje e amanhã, porque o tema tá...
</line>

<line speaker="G">
Não, tem que voltar hoje. Eu falei até o final do dia, eu vou dar uma resposta pra ela. Ela já mandou mensagem aqui.
</line>

<line speaker="H">
Então, pronto. Então, até hoje, final do dia, a gente precisa voltar a falar sobre esse prazo do dia 15 e quais as consequências caso a gente não consiga atingir ele. Aí, esses pontos que a Ana...
</line>

<line speaker="G">
Então, assim, Gabi, pra mim, não tem como a gente fazer até o dia 15, que não tá falando. 15 do 12.
</line>

<line speaker="G">
Não tem como chegar o cartão e ativar.
</line>

<line speaker="G">
Nem se eu tivesse tudo certo. Vamos lá, gol! Não, não dá.
</line>

<line speaker="G">
Então assim, mas qual seria...
</line>

<line speaker="unknown">
Olha aqui.
</line>

<line speaker="G">
Só que o problema é que eu tô sentindo... Antes de acontecer isso do cartão, ela já estava impressionando. Então o ponto é, eu preciso de uma data pra ela também disso. Então qual que vai ser a data? É um pouco disso que a gente precisa responder até o final do dia.
</line>

<line speaker="H">
Tá bom. Eu vou ter que sair, vou falar com ela agora. Posso dar um...
</line>

<line speaker="G">
Dá uma adiantada nisso e que a gente tá estruturando pra falar uma data, mas que 15 de 12 não vai dar. Tá bom. Aí, Zaca, ajuda a Luísa a estruturar. Tá bom. Fechou.
</line>

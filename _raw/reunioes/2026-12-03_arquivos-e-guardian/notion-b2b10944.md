Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944 as of 2026-12-03T13:03:08.061Z:
<page url="https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Arquivos e-guardian <b><date start=\"2026-12-03\" start-time=\"09:30\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-12-03T13:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-12-03T12:30:00.000Z","url":"https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944">
Arquivos e-guardian <b><date start="2026-12-03" start-time="09:30" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Enviar mensagem no canal do e-Guardian explicando que não vale a pena refazer o PMT Person no formato legado — se for refazer, já partir para o novo layout [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80c8ba2fe2af1a13c605][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b807abb25fffe08fb2259]
- [ ] Dar um resumo da estratégia recomendada para Alexandre Lopes (alinhamento sobre o caminho a seguir) [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b806186e5fbcd95148c27][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b806186e5fbcd95148c27]
- [ ] Mapear quais eventos Kafka já existem e quais precisam ser criados para suportar os novos relatórios [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80e49d7ce2a176f88da7][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80e49d7ce2a176f88da7]
- [ ] Acionar time de Networking/Foundation para criar novo bucket S3 conectado à rede RTM (se necessário) [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80959e69f3fc43719469][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8094a6b0e24c5e5b31ac]

### Progresso

<b>Contexto: o que é o e-Guardian</b>

- O e-Guardian é um software contratado pela empresa como instituição SCD (Sociedade de Crédito Direto) para monitoramento de lavagem de dinheiro, fraude e movimentações suspeitas [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80ada3d1d020099cc547][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80ada3d1d020099cc547]
- A empresa envia relatórios sobre emissões de cartão, créditos carregados e transações realizadas [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80e68e23ebbd293796bb][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b807e954ac7f4203a0062]
- Obrigação se aplica ao cartão de benefícios e ao produto Auto (empréstimo); Home não é obrigatório pela SCD [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b806c8841c6b225814db7]

<b>Estado atual dos serviços</b>

- Existem 3 pontos de envio: 1 na estrutura de dados (ativo), 2 no serviço STD [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80aa92d8f050b4375bfb][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80b69408f26fb8dbc934]
- <b>PMT Person</b> (Payment Person): descontinuado — reportava cartões emitidos e saldos carregados [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8049a4d6ed9e411eb04f][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80de8dc4c2f22b84360d]
- <b>PMT Transaction</b> (Payment Transaction): ainda existe, mas <b>não está funcionando</b> — último envio provavelmente há mais de 2 anos (desde 2022) [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80c5b4c3d7404c4e1b20][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b809788cff88b7e2e0760][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80e3a165cf56d8ceb981]
- Cartão de crédito <b>não reporta nada</b> atualmente para o e-Guardian [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b800fa2c9c6a20d1371eb]

<b>Decisão tomada: ir direto para a solução definitiva</b>

- O grupo concluiu que não vale a pena restaurar os serviços legados no formato atual [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b8014819bf3a010724f30][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8088a5a1dec49410c3eb]
- Razão: o layout dos arquivos vai mudar, e reconstruir o legado só para refazer depois gera esforço duplo [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b8088a5a1dec49410c3eb][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8033bc28cd0f9642004a]
- A agência confirmou em outra reunião que <b>não é necessário envio retroativo</b> [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b8028be6dd2c0221fcbc0]
- Estratégia recomendada: criar um <b>novo serviço dedicado</b> que consuma eventos Kafka e gere todos os relatórios do e-Guardian de forma centralizada — cobrindo cartão de benefícios, cartão de crédito e outros produtos [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b8017a963c7d5efec480e][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b8017a19ac9b065563a4c][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80a088f2d688023bcfcb]

<b>Infraestrutura: rede RTM e bucket S3</b>

- Os arquivos são enviados via uma máquina Windows com software do iGuardian instalado, numa rede privada chamada <b>rede RTM</b> (rede do mercado financeiro do Banco Central) [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80bab1c4c95f429832a2][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80f59820f908efd18aa1][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b800f94f6e0483eb0c125]
- Os arquivos são depositados em um bucket S3 específico, que precisa estar conectado a essa rede [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b8072980dd579d208fae1][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b808ea698dfa4934620cc][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8094a6b0e24c5e5b31ac]
- Buckets S3 <b>não podem ser deletados</b> — apenas o acesso pode ser removido [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80cb9e91e756ad725539]
- O bucket existente (do PMT Person) pode ser reaproveitado inicialmente; troca de bucket é detalhe de infra para depois [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b808180bbc9036ac4155e]

### Bloqueios

- <b>Novo layout do e-Guardian ainda não está definido</b> — o formato atualizado está sendo tratado por Alexandre Lopes e ainda não foi compartilhado com a equipe [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80c6b3ceedcc28cea5fe][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80c6b3ceedcc28cea5fe]
- <b>Auditoria em janeiro</b>: há pressão de prazo — Zaca mencionou auditoria prevista para janeiro, e a solução definitiva precisa estar pronta até lá [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80edae2bf42640104e7f][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8019be06fc9b6a15018f]
- <b>Mapeamento de eventos Kafka incompleto</b>: não está claro quais eventos já existem e quais precisam ser criados para gerar os relatórios necessários [^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80e49d7ce2a176f88da7][^https://app.notion.com/p/42bed3be185b81c9b2b7e471b2b10944#42bed3be185b80a1a053d6e199775b12]
- <b>Bucket S3 e rede RTM</b>: criação de bucket novo requer envolvimento do time de Networking/Foundation, o que pode levar tempo [^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b80959e69f3fc43719469][^https://app.notion.com/p/42bed3be185b80fab79cf608a01d9409#42bed3be185b8094a6b0e24c5e5b31ac]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Oi?
</line>

<line speaker="B">
Se as criações de grupos de leis que foram adicionados automaticamente.
</line>

<line speaker="C">
Sim.
</line>

<line speaker="A">
do last dessa semana Ah, agora?
</line>

<line speaker="B">
Não, agora.
</line>

<line speaker="B">
Se vocês puderem dar uma olhadinha, se vocês forem inserir em algum grupo.
</line>

<line speaker="A">
É por qual?
</line>

<line speaker="B">
Ah, deve estar em estado alertas.
</line>

<line speaker="A">
Tem...
</line>

<line speaker="B">
Tchicué de alerta, alguma coisa assim.
</line>

<line speaker="C">
A gente vai criar um canal.
</line>

<line speaker="B">
Você tem quanto, Maria?
</line>

<line speaker="A">
Eu tenho um canal de alertas.
</line>

<line speaker="C">
A SquareGHR Tech alerta isso.
</line>

<line speaker="B">
Ah tá, bom.
</line>

<line speaker="B">
É isso aí, ah beleza, então funcionou. Vamos, script mail aqui. Criamos aqui 52 canais automaticamente e inserimos as pessoas.
</line>

<line speaker="A">
Mas aí os alertas já estão ali, ou a gente vai ter que mudar?
</line>

<line speaker="B">
Não, eu só queria eles ali e agora eu vou conectar eles com o Datadog.
</line>

<line speaker="B">
E aí vai ser tudo gerenciado automaticamente.
</line>

<line speaker="A">
Bom, vamos lá.
</line>

<line speaker="A">
Mas aí qual seria a diferença dos que a gente já tem?
</line>

<line speaker="B">
Eles vão ser descontinuados?
</line>

<line speaker="A">
Tá, eles quiseram virar os oficiais.
</line>

<line speaker="B">
Esse é o Pokémon que vocês têm se tiverem que configurar manualmente.
</line>

<line speaker="C">
Eu acho que do cartão de crédito, não.
</line>

<line speaker="B">
Isso, é piloto, mas alguém foi lá e criou manualmente no piloto.
</line>

<line speaker="C">
Eu acho que o cartão de crédito entrou no piloto, será que não? Ah, eu não sei, mas eles entraram no piloto.
</line>

<line speaker="A">
Tá.
</line>

<line speaker="B">
Agora, por exemplo, quando o Spread é criado e eu associo as pessoas, automaticamente, já aqui no canal de alerta, automaticamente eu já modifico o Datadog e já modifico o GitHub.
</line>

<line speaker="B">
Então tá tudo meio que amarrado, né?
</line>

<line speaker="A">
Obrigada.
</line>

<line speaker="B">
Inclusive os@, os@ do Slack, né?
</line>

<line speaker="A">
Obrigada.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="B">
Que vocês usarem.
</line>

<line speaker="B">
Arroba, Spread, Artic, por exemplo, é tudo padronizado e automático agora, né?
</line>

<line speaker="B">
Não precisa mais criar roupa de time.
</line>

<line speaker="A">
E aí E aí E aí E aí E aí É, eu acho que deu pra explicar.
</line>

<line speaker="B">
A tua sobrancelha frangindo é um sinal que...
</line>

<line speaker="A">
Não.
</line>

<line speaker="B">
Doverdez.
</line>

<line speaker="C">
Eu estava processando, porque eu acho que o do credit card na verdade não criou Porque é exatamente o padrão que já existia.
</line>

<line speaker="B">
Ah, passa.
</line>

<line speaker="C">
Que é "Credits Card, Credits Colors" Não, é porque a minha sobrancelha foi porque eu vi "puta, já tem histórico aqui" daí eu ouvi "tá, esse aqui não é novo" Agora, "Dwitch Card Tech" era "E-Card Tech Radar" então era um número diferente Mas...
</line>

<line speaker="B">
Ah, beleza.
</line>

<line speaker="C">
Tá.
</line>

<line speaker="A">
Boa noite.
</line>

<line speaker="A">
Não, não.
</line>

<line speaker="B">
Vamos lá, foco no... Desculpa, eu foquei aí, guardinha.
</line>

<line speaker="C">
Obrigada.
</line>

<line speaker="C">
Então, vamos colocar mais sobre a guarda, né, Aurélia?
</line>

<line speaker="C">
Duda, acho que tem mais dúvidas direcionadas, na verdade.
</line>

<line speaker="C">
É, eu...
</line>

<line speaker="B">
Beleza.
</line>

<line speaker="B">
É... É guardia.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
O Eguardia, não sei se vocês já viram ali, mas ele é um software, uma empresa que a gente contratou, que a gente contrata como instituição financeira, não como fintech, mas como SCD.
</line>

<line speaker="B">
E a gente precisa... é uma empresa que...
</line>

<line speaker="B">
recebe informações sobre as pessoas que a gente tem, Clientes?
</line>

<line speaker="B">
e sobre as transações que a gente opera.
</line>

<line speaker="B">
E essa empresa tem um controle dentro dela para fazer análise de lavagem de dinheiro, fraude, uma série de coisas aí, movimentações estranhas, né?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
relacionada, principalmente, à questão, porque É o seguinte, você tem o cartão de benefício, tá?
</line>

<line speaker="B">
O cartão, de certa forma, pode ser usado em qualquer estabelecimento.
</line>

<line speaker="B">
Eu poderia tranquilamente colocar 50 mil ali, né?
</line>

<line speaker="B">
a pessoa usa isso em basicamente qualquer estabelecimento, converte isso em dinheiro, ou seja, eu acabei de fazer lavagem de dinheiro no processo.
</line>

<line speaker="B">
de um valor que não é um salário da pessoa, E sim, vale refeição e alimentação, mas eu consigo converter isso em...
</line>

<line speaker="B">
e um certo benefício para fazer lavar dinheiro, para fazer enriquecimento ilícito de processos.
</line>

<line speaker="B">
Então, Ah...
</line>

<line speaker="B">
O processo é igual, a gente tem alguns processos internos aqui dentro, que toda vez que a gente emite um cartão, A gente comunica e guarda.
</line>

<line speaker="B">
Toda vez que a gente coloca crédito no cartão de alguém, por exemplo, colocamos lá 800 reais no cartão de alguém. Essa comunicação vai para o guarda, E o Ángel vai montar isso.
</line>

<line speaker="B">
A gente também monitora tudo o que aconteceu de transações, ou seja, onde que essa pessoa usou, ela usou no supermercado, usou no restaurante, usou alguma coisa assim, porque eles conseguem cruzar lá, por exemplo, se movimentações estranhas ou possível lavagem de dinheiro também.
</line>

<line speaker="B">
Tá.
</line>

<line speaker="B">
Então a gente manda alguns relatórios aí pro AirGuard, tá?
</line>

<line speaker="B">
sobre essas movimentações de transações.
</line>

<line speaker="B">
não só para cartão de benefícios, Mas a gente também manda para a Auto também, tá? Toda vez que a gente faz um empréstimo de Auto ou de Home, a gente também manda essas informações. Home não, porque a gente não é obrigado, porque eu passo pela SED, mas a Auto passa pela SED, então a gente é obrigado a mandar. Essas informações também.
</line>

<line speaker="B">
Conseguido, provavelmente a gente também manda.
</line>

<line speaker="B">
Porque também pode ter lavagem de dinheiro nesse processo.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Isso é o treino do funcionamento do iPad, tá? Do apresento aqui.
</line>

<line speaker="B">
Tá?
</line>

<line speaker="B">
O funcionamento, tá? Existem três pontos dentro do iGuardia que roda hoje o envio de relatório, tá? Dois rodam na STD.
</line>

<line speaker="B">
E um roda na estrutura de data.
</line>

<line speaker="B">
Então, vou começar por dentro, tá?
</line>

<line speaker="B">
Data faz o relatório de queries que a gente pega de cliente, principalmente para voltar para alto.
</line>

<line speaker="B">
gera esse relatório, um arquivo txt no formato específico que a guarda aceita e faz o upload dessa informação para o S3. Existe um S3 especificamente para isso.
</line>

<line speaker="B">
O relatório não é mais é do que fazer esse aí e mandar por OS3. O E-guarde é que se encarrega depois de ler essas informações e processar. Então...
</line>

<line speaker="B">
Tem esse processo e tem duas de processo nesse CD. Um foi descontinuado, que é o permit person.
</line>

<line speaker="B">
E o outro continua de pé, mas não está funcionando.
</line>

<line speaker="B">
que é o permit transaction.
</line>

<line speaker="B">
Então o PMT-Pexo tinha a responsabilidade de mandar todos os cartões emitidos E o saldo que foi colocado naquele cartão.
</line>

<line speaker="B">
É isso que ele fazia. Então ele mandava o saldo, toda vez que colocava crédito no cartão, o Payment Person era responsável de reportar esses valores também.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
E aí a gente tem o "Payment Transaction" que recebia todas as transações e essas transações eram reportadas também para o e-guard.
</line>

<line speaker="B">
Tá?
</line>

<line speaker="B">
Doutor Zé Tati.
</line>

<line speaker="D">
Eu olhei os arquivos e aí aqui não parece que tem isso.
</line>

<line speaker="D">
Tipo, tem renda patrimônio E aí tem dados do cliente mesmo.
</line>

<line speaker="E">
Vou compartilhar também.
</line>

<line speaker="B">
Não?
</line>

<line speaker="B">
Não permite ele passar.
</line>

<line speaker="E">
Isso, não tem muita diferença.
</line>

<line speaker="B">
É, é isso que o pessoal de auditoria me falou que deveria estar mandando, tá?
</line>

<line speaker="B">
Agora se está mandando, não sei. Mas deveria estar mandando o valor ali, tá?
</line>

<line speaker="D">
Porque aí estão, tipo, cinco arquivos, ó, tem esse...
</line>

<line speaker="D">
Só manda o patrimônio e o CPF.
</line>

<line speaker="D">
Esse aqui, só renda esse PF.
</line>

<line speaker="D">
Esse aqui tem vários dados.
</line>

<line speaker="D">
para o endereço.
</line>

<line speaker="D">
Eu acho que dá até gerencimento, então...
</line>

<line speaker="D">
E... Esse aqui eu acho que é o mesmo.
</line>

<line speaker="D">
E aí tem um arquivo que é só de SPF e...
</line>

<line speaker="D">
E segue.
</line>

<line speaker="D">
Eu tenho isso na arquiva.
</line>

<line speaker="D">
Então, não necessariamente a gente faria do jeito que já existia.
</line>

<line speaker="B">
Isso aí.
</line>

<line speaker="D">
Hoje a gente não tem esse mesmo padrão.
</line>

<line speaker="B">
Eu provavelmente teria que rever o funcionamento, até porque o layout desses arquivos vai mudar.
</line>

<line speaker="B">
Né?
</line>

<line speaker="E">
Tá, vamos dar tudo.
</line>

<line speaker="B">
Então, o Léo fez isso aqui e vai mudar.
</line>

<line speaker="B">
A princípio era pra gente mandar um saldo, toda vez que colocou o dinheiro ali, tá? Então, assim, é...
</line>

<line speaker="B">
Provavelmente tem falha no nosso processo de não estar mandando essas informações ali, mas deveria estar mandando saldo do dinheiro também, tá?
</line>

<line speaker="B">
Quando foi a última vez que a gente mandou esse relatório? Provavelmente há mais de dois anos atrás.
</line>

<line speaker="B">
A última informação que eu tenho é 15 meses, porque é o limite do Datadog.
</line>

<line speaker="B">
de análise de serviços Mas...
</line>

<line speaker="B">
Pelo tipo de problema que estava rolando no serviço, e a trabalhadora ainda está, né?
</line>

<line speaker="B">
Muito provavelmente ele está mais de dois anos sem mandar esse relatório.
</line>

<line speaker="B">
Tá.
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
Então, o que eu acho que vale fazer nesse ponto aqui? É fazer só o PMT para o anseio de profissionais.
</line>

<line speaker="B">
Mais nada.
</line>

<line speaker="B">
A gente não vai restaurar o PMT Peça, tá?
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
E o que eu tinha conversado com o Zato ali é Ok.
</line>

<line speaker="B">
Fizemos o PMT Transarca Profissional E acabou a atividade.
</line>

<line speaker="B">
Tá?
</line>

<line speaker="B">
Aí depois teve uma nova atividade Que aí é adequar a atualização do E-Wadget para o novo tipo de arquivo.
</line>

<line speaker="B">
Aí fazendo o e-guarde para o novo tipo de arquivo, Aí sim a gente começa a olhar, vai olhar layout, vai olhar como é que eu mando todos os dados novamente, tá?
</line>

<line speaker="B">
Só que aí a gente deixaria de mandar o permitido de transaction, e muito provavelmente o que eu recomendaria é que a gente criasse um serviço dedicado Somente para fazer o relatório até igual.
</line>

<line speaker="B">
né Que pegasse algum serviço, que recebesse os eventos Kafka e ficasse constantemente gerando esse relatório diário. Em vez de colocar um pedacinho em transaction, um pedacinho em payment-to-price, um pedacinho em qualquer outro local. Porque daqui a seis meses vocês vão estar focados em outra coisa e vai ter outras pessoas aqui. E vai quebrar e ninguém vai saber como esse negócio funciona.
</line>

<line speaker="B">
Então se a gente pudesse ter um único serviço, gerenciar isso, vai ser muito melhor do que ter um...
</line>

<line speaker="B">
Um local único aí, tá? Hoje tem uma biblioteca que é um e-guard, um SDK ali, que é compartilhado em vários serviços, por isso que ele tá, inclusive.
</line>

<line speaker="B">
Inclusive daria até para simplificar isso.
</line>

<line speaker="B">
Tá, mas eu acho que a primeira fase é fazer o profissional que tem é hoje.
</line>

<line speaker="B">
O que tem ali, básico.
</line>

<line speaker="B">
E a segunda, que é a mais importante, é atualizar o layout e aí sim fazer uma solução nova.
</line>

<line speaker="C">
Está mandando sim.
</line>

<line speaker="C">
E...
</line>

<line speaker="C">
Vamos fazer funcional o que é hoje.
</line>

<line speaker="C">
A Duda mostrou que tinha cinco arquivos em formatos diferentes. A ideia é que a gente continue fazendo no formato que existe hoje.
</line>

<line speaker="B">
E aí E aí E aí E aí E aí E aí é boa pergunta eu não sei como é que tá o estágio porque assim se for para fazer o Se for para fazer o relatório que estava em PMT Person funcionar novamente, tá?
</line>

<line speaker="C">
Oh, não.
</line>

<line speaker="C">
Tchau.
</line>

<line speaker="C">
E...
</line>

<line speaker="C">
A Duda fez que não, tu fez que sim. Agora fiquei confusa.
</line>

<line speaker="D">
Não, é que o transactions não são cinco arquivos, são dois.
</line>

<line speaker="C">
Tá.
</line>

<line speaker="C">
São dois arquivos de projeto, só que tu mostrou que um era com CPF e o outro era com...
</line>

<line speaker="C">
O endereço?
</line>

<line speaker="C">
Porque aí, o outro ponto aqui, o Zaca tinha comentado que vai ter uma auditoria em janeiro.
</line>

<line speaker="C">
E aí...
</line>

<line speaker="C">
Tendo essa auditoria, isso é suficiente ou não? Ou a gente está falando que o todo teria que estar pronto junto com o layout de janeiro?
</line>

<line speaker="B">
E...
</line>

<line speaker="B">
É melhor que a gente já faça isso no novo formato do E-guarda, porque vai ter que refazer tudo.
</line>

<line speaker="B">
Entende?
</line>

<line speaker="C">
E aí Aquele documento?
</line>

<line speaker="B">
Não, não formato, eu não sei qual é o formato, ainda isso tá com o Alexandre só, né?
</line>

<line speaker="B">
aquele relatório é só um dossiê do que existe hoje.
</line>

<line speaker="E">
O que é hoje?
</line>

<line speaker="E">
Tá.
</line>

<line speaker="B">
Isso.
</line>

<line speaker="B">
Mas assim, o novo formato é o mesmo tipo de documento aí, provavelmente muda as colunas.
</line>

<line speaker="B">
Deve ter informações adicionais, muda layout do arquivo.
</line>

<line speaker="B">
Mas assim, no geral é similar, tá?
</line>

<line speaker="B">
Continua sendo o Pelot, para esse trecho, nada desse mundo.
</line>

<line speaker="E">
Uhum.
</line>

<line speaker="E">
Uhum.
</line>

<line speaker="B">
para a Redição Campus Adicionais.
</line>

<line speaker="B">
Tá, então assim...
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
Se for para a gente ter todos os relatórios funcionando até janeiro, é melhor que a gente já trabalhe na solução definitiva.
</line>

<line speaker="E">
Fecha.
</line>

<line speaker="E">
Obrigada.
</line>

<line speaker="E">
Alexandra quem? Esse eu não sei.
</line>

<line speaker="B">
Alexandre Lopes.
</line>

<line speaker="E">
Ah, o Alexandre Filipe conversou com o Nincartão sobre contabilidade.
</line>

<line speaker="E">
Tá.
</line>

<line speaker="E">
A gente tem uma pendência lá também com cartão.
</line>

<line speaker="C">
Tá...
</line>

<line speaker="C">
Porque...
</line>

<line speaker="C">
A gente ia... Me corrija se eu tiver falando besteira toda.
</line>

<line speaker="C">
Mas como não existe mais o...
</line>

<line speaker="C">
payment person, a gente teria essa informação hoje no Cards e a linha que a gente iria era do Cards enviar, criar esses arquivos.
</line>

<line speaker="C">
Então, se a gente criar no formato atual e descobrir em janeiro que isso não serve, daí realmente não faz sentido a gente ir por esse caminho, né?
</line>

<line speaker="B">
Eu acho que não é nem questão de não serve, tá, Amanda?
</line>

<line speaker="B">
Eu acho que se vocês tiverem que fazer o esforço de fazer funcionar os relatórios que estavam no PMT Person hoje, né, É...
</line>

<line speaker="B">
É melhor que vocês gastem o esforço em na nova solução e não e fazer o legaço, recuperar o serviço que eu já Que já...
</line>

<line speaker="B">
que só vai servir para fazer isso, sabe?
</line>

<line speaker="B">
É melhor gastar esforço em criar um Service Snow. E eu acho que criar um Service Snow é mais simples do que Do que só piassei desse momento.
</line>

<line speaker="D">
É, olhando aqui...
</line>

<line speaker="D">
Tá bem confuso esses arquivos. E aqui também a gente digita o account. A maioria...
</line>

<line speaker="D">
Eu criei aqui.
</line>

<line speaker="D">
Isso era algo antigo, né? Nem existe mais esse produto.
</line>

<line speaker="B">
É, a gente não tem.
</line>

<line speaker="D">
Não funciona, deixa eu...
</line>

<line speaker="D">
Então...
</line>

<line speaker="B">
Eu falei para a Joyce lá, ela falou, ah, a gente tem que reportar todas as aberturas de contas, mas a gente não tem conta bancária.
</line>

<line speaker="D">
Não funciona há muito tempo, mais de três anos.
</line>

<line speaker="B">
Eu falei dois anos, mas foi mais aí.
</line>

<line speaker="E">
É.
</line>

<line speaker="D">
Até mais.
</line>

<line speaker="D">
Desde 2022 é o último registro. Em 2023 não tem nada.
</line>

<line speaker="D">
E, assim, eu acho mais fácil fazer do zero mesmo, entender o que eles precisam e tal.
</line>

<line speaker="D">
do que ficar tentando arrumar algo que a gente nem sabe como funciona.
</line>

<line speaker="C">
Obrigada.
</line>

<line speaker="C">
E aí, por exemplo, nessa linha dos enfasqueiros serviços que estivessem lendo os eventos do Kafka, a gente tem todos esses eventos já no Kafka? Tipo, isso já é uma empresa que a gente pode confiar ou não?
</line>

<line speaker="D">
Evento do quê?
</line>

<line speaker="C">
De criança. De criança, de transação, de criação de cartão.
</line>

<line speaker="C">
Colocação do...
</line>

<line speaker="C">
de transações, isso tudo a gente já teria?
</line>

<line speaker="D">
Passa por aqui, né? Então a gente tem como acessar.
</line>

<line speaker="B">
É, mas assim, a gente não precisa fazer recreativo, tá mano?
</line>

<line speaker="D">
Hehe Está...
</line>

<line speaker="B">
Então assim, se a gente precisar de alguma coisa, precisar criar um evento novo de algum local pra fazer isso, né?
</line>

<line speaker="B">
A gente emite o evento com o que a gente precisa e vai gerar a partida clasada. A própria agência deixou bem claro isso em uma outra reunião, que a gente não precisa mandar retroativo.
</line>

<line speaker="B">
Então a gente pode pensar de novo.
</line>

<line speaker="B">
Então eu não preciso me preocupar em ver o setor de dados do legado.
</line>

<line speaker="C">
Entendi.
</line>

<line speaker="B">
Pode ser que a gente precise criar os eventos, pode ser que a gente tenha que criar campos novos, né?
</line>

<line speaker="C">
Mas igual pode ser que a gente tenha que criar esses eventos.
</line>

<line speaker="C">
Então a gente teria que mapear isso de qualquer maneira. Oi, gente.
</line>

<line speaker="B">
Não sei.
</line>

<line speaker="C">
Tá, e aí quem daria essa resposta pra gente, Alexandre?
</line>

<line speaker="C">
Quem que é a melhor pessoa pra gente entender qual é exatamente o leal que a gente precisa seguir pra estar de acordo com a instituição em janeiro?
</line>

<line speaker="D">
Aí seria um repositório novo, então...
</line>

<line speaker="D">
Desse engordinho.
</line>

<line speaker="D">
Mas seria específico para o cartão?
</line>

<line speaker="B">
O Alexandre.
</line>

<line speaker="D">
Que benefícios?
</line>

<line speaker="B">
Não, específico para guarda...
</line>

<line speaker="D">
Me vira.
</line>

<line speaker="B">
Não só cantando, tá gelando, tá?
</line>

<line speaker="B">
Por enquanto nesse caso teria só o cartão, tá?
</line>

<line speaker="B">
É porque a gente vai ter que colocar tanto o cartão de benefício quanto o cartão de crédito. O cartão de crédito hoje a gente não reporta nada, não passa por nenhuma estrutura.
</line>

<line speaker="B">
E a gente vai precisar reportar o cartão de crédito também.
</line>

<line speaker="B">
Então o serviço abrigaria todos os tipos de relatório que a gente tem que mandar.
</line>

<line speaker="F">
Um minuto.
</line>

<line speaker="D">
E esse mandar para eles é...
</line>

<line speaker="D">
É tipo via PI.
</line>

<line speaker="B">
Essa é a Trish.
</line>

<line speaker="E">
Estresse.
</line>

<line speaker="B">
É isso.
</line>

<line speaker="B">
Sim, existe uma máquina nossa dentro de um servidor que tem um software instalado no iGuardian É uma máquina Windows e meio que ela está compartilhando.
</line>

<line speaker="E">
Mas eles assassinam o nosso estresse.
</line>

<line speaker="E">
Uhum.
</line>

<line speaker="B">
A gente manda o PC para uma pasta do S3 e o software pega isso e manda novamente.
</line>

<line speaker="B">
Só que essa máquina está em uma rede chamada rede RTM.
</line>

<line speaker="B">
Você já ouviu ele falar, né?
</line>

<line speaker="B">
A rede RTM é uma rede É...
</line>

<line speaker="B">
É uma rede privada de internet.
</line>

<line speaker="B">
para o mercado financeiro do Banco Central.
</line>

<line speaker="B">
Então, toda vez que ele precisa mandar os arquivos de CADOC, de reportar para o Banco Central, a gente não pode usar a rede de internet pública. Isso não passa pela Vivo, pela Oi, não. Isso passa por uma rede privada com o link de fibra ótica da nossa AWS.
</line>

<line speaker="B">
que vai diretamente para o Banco Central.
</line>

<line speaker="B">
Então tem uma conectividade aqui, por isso que essas contas estão na São Paulo.
</line>

<line speaker="B">
É...
</line>

<line speaker="B">
E aí...
</line>

<line speaker="B">
Isso a gente manda para uma dessas relatórias aí, tá? Mas não só os relatórios aí, mas a gente também manda as informações da e-guarde, a gente também passa tudo por ali. Por quê? Porque tem informações para as ações.
</line>

<line speaker="B">
Tem dossiê, tem informações ultra-sensuosas.
</line>

<line speaker="E">
Sim.
</line>

<line speaker="B">
Né?
</line>

<line speaker="B">
Então isso também passa por essa regia aí, né?
</line>

<line speaker="D">
Tá.
</line>

<line speaker="D">
Então tem que mudar nessa rede o nome da pastinha depois.
</line>

<line speaker="D">
Como é que faz essa configuração? Porque ali ele está apontando para o S3 específico.
</line>

<line speaker="D">
E aí, no caso, a gente vai mudar o Bunked.
</line>

<line speaker="D">
E o nome do negócio, né?
</line>

<line speaker="B">
Não, eu acho que o bug ficou o mesmo, tá?
</line>

<line speaker="D">
É que o bucket do Payments Person, por exemplo, vai ser excluído, né?
</line>

<line speaker="B">
Ah tá, é porque eu mesmo...
</line>

<line speaker="B">
porque eu mesmo brinquei de rir hoje, né?
</line>

<line speaker="B">
A gente teria que criar um bairro novo lá no SES de Tartarabana.
</line>

<line speaker="B">
É, Bruna, ou Duda, teria que talvez criar um bucket novo, não sei, tá?
</line>

<line speaker="D">
Obrigada.
</line>

<line speaker="B">
Mas a gente não tem muito controle sobre isso aí, tá? No máximo a gente vai ter que acionar o time de networking, né?
</line>

<line speaker="B">
e foundation para ajudar a criar esse bucket, tá? Porque esse bucket vai precisar estar conectado na rede RTM e tudo mais, né?
</line>

<line speaker="E">
E aí E aí E aí É a configuração com ele, então.
</line>

<line speaker="E">
Beleza.
</line>

<line speaker="B">
É assim.
</line>

<line speaker="B">
Para simplificar, eu começaria com o mesmo bucket aqui e depois a gente troca, né? Um detalhe de infra mesmo depois.
</line>

<line speaker="B">
Mas seria uma conta em São Paulo, né?
</line>

<line speaker="B">
Aplicação em São Paulo.
</line>

<line speaker="C">
Tá, mas então esse bucket que a gente tá pedindo faz tempo pra deletar, ele tá nessa rede do RTM, é isso?
</line>

<line speaker="C">
Tchau.
</line>

<line speaker="B">
Não, ele está na AWS, nossa senha, mas ele está numa...
</line>

<line speaker="B">
o acesso dele está autorizado dentro da rede de RTM.
</line>

<line speaker="E">
Ou não?
</line>

<line speaker="B">
Tem umas policies ali que permite ele consumir informação.
</line>

<line speaker="E">
Tá, o que já existe, então...
</line>

<line speaker="E">
É, é.
</line>

<line speaker="E">
Tchau.
</line>

<line speaker="E">
A gente vai ter que montar as pecinhas para entender só, para não dar a pena em janeiro.
</line>

<line speaker="D">
Tchau. Sempre em dezembro, né? Chega essas coisas.
</line>

<line speaker="B">
Confuso.
</line>

<line speaker="G">
Todo mundo lembra dos relatórios só em dezembro, né?
</line>

<line speaker="B">
Não posso negar.
</line>

<line speaker="B">
Aí o judiciário entra em recesso, aí o Banco Central entra em recesso, todo mundo entra em recesso.
</line>

<line speaker="B">
Aí eles colocam tudo que eles pedem para os mortais fazerem durante o recesso para quando eles voltarem estar tudo aqui.
</line>

<line speaker="E">
Pior que é, né?
</line>

<line speaker="E">
Porque vai dar meio de dezembrinho e vai estar mais sozinho nada, ó.
</line>

<line speaker="F">
Tá. Tá, então eu cancelo.
</line>

<line speaker="D">
E aí a gente entende o Alexandre.
</line>

<line speaker="D">
Pode fazer isso.
</line>

<line speaker="B">
Se quiser eu mando uma mensagem lá no WeGuardia, já no canal, né?
</line>

<line speaker="B">
Explicando a situação do PMT PESCA, que não vale a pena refazer, se tiver que refazer é melhor que a gente já mande para o Leal de novo.
</line>

<line speaker="D">
Sim.
</line>

<line speaker="B">
Posso mandar o Rui para o Marinho?
</line>

<line speaker="E">
Tá.
</line>

<line speaker="C">
Eu tô pensando, vê se eu tô viajando aqui, é que a gente, esse bucket que a gente tá pedindo pra deletar faz um tempo, é o que a gente tá pedindo pra deletar, agora nem sei se ela já deletou ou não.
</line>

<line speaker="C">
Porque isso veio um update ontem, né?
</line>

<line speaker="B">
É, mas em bucket a gente não deleta.
</line>

<line speaker="B">
Este não é o Galeta Bucket, este é o ESP.
</line>

<line speaker="B">
Nem.
</line>

<line speaker="E">
E aí E aí E aí E aí Obrigada.
</line>

<line speaker="B">
Não.
</line>

<line speaker="E">
Volto.
</line>

<line speaker="B">
Banco de GSC 13 é a mesma coisa que o banco de dados. Eu não posso deletar. Eu deleto o banco de dados, mas sou obrigado a fazer backup.
</line>

<line speaker="B">
Só que onde eu faço o backup do...
</line>

<line speaker="B">
Do bug de dados? No S3. No S3 eu posso ver que a ponte. Não tem.
</line>

<line speaker="B">
O máximo que eu posso fazer é tirar o acesso das pessoas.
</line>

<line speaker="B">
Então não tem deleção de bucket, tá?
</line>

<line speaker="E">
Tchau.
</line>

<line speaker="B">
Mais um bucket de regulatório.
</line>

<line speaker="B">
Por mais que só tenha dados antigos ali...
</line>

<line speaker="B">
A ideia é relator.
</line>

<line speaker="E">
Entendi.
</line>

<line speaker="E">
Porque em teorias a gente poderia usar essa mesma.
</line>

<line speaker="C">
Não precisaria criar um novo, então? Porque já que demorou tanto pra gente deletar e agora descobriu que não deleta, eu fiquei pensando o tempo que daria pra gente conseguir criar isso, né?
</line>

<line speaker="C">
Mas então, seja bem-vindo.
</line>

<line speaker="B">
É, não, é...
</line>

<line speaker="B">
É, não, não, não...
</line>

<line speaker="C">
Corte.
</line>

<line speaker="B">
Se o pessoal lá está pensando em deletar, eles estão errados.
</line>

<line speaker="B">
Eles deveriam já ter comunicado que esse texto não deveria ser deletado.
</line>

<line speaker="B">
Se vocês estão bem...
</line>

<line speaker="B">
O tempo já tentando deletar e indo e voltando com o Fall of the Age, ele já deveria ter avisado que não é possível.
</line>

<line speaker="G">
É, eles só falaram que não deu para priorizar ainda.
</line>

<line speaker="G">
A mensagem foi tipo, ah, está na fila aqui para a gente atender o pedido de vocês.
</line>

<line speaker="C">
Isso ontem? Porque eu não vi a mensagem de ontem.
</line>

<line speaker="H">
Ontem eu não vi o update que eles deram. Mas desde outubro a gente tá nessa.
</line>

<line speaker="D">
Mas não foi o bot não, a gente pediu a aplicação e todos os recursos que... Tá, eu te confundi então.
</line>

<line speaker="C">
Tá, beleza.
</line>

<line speaker="B">
Tá.
</line>

<line speaker="B">
Eu estava pendente lá, eu estava com mais de 10 aqui pendentes também, porque o pessoal estava fazendo script para remover, né?
</line>

<line speaker="C">
Eu vou fazer isso.
</line>

<line speaker="B">
Então hoje não estava conseguindo remover.
</line>

<line speaker="E">
Tá bom.
</line>

<line speaker="B">
Aí eu recebi esses dias aí que eles começaram a remover a minha...
</line>

<line speaker="B">
As aplicações.
</line>

<line speaker="E">
E aí E aí Perfeito.
</line>

<line speaker="C">
Vou encalorar esse problema até o ponto para a gente conversar com a Alexandre.
</line>

<line speaker="B">
Tá bom, mando lá, eu dou um resumo do que precisa ser feito e qual que deveria ser a nossa estratégia.
</line>

<line speaker="C">
Pai, nos ajuda.
</line>

<line speaker="E">
Tá.
</line>

<line speaker="C">
E aí Sim.
</line>

<line speaker="B">
Eu não acho que vale a pena a gente focar no arquivo antigo, sendo que eu já desliguei uma aplicação que só vai fazer isso.
</line>

<line speaker="B">
Não sei, o caminho deles ali, não sei, né?
</line>

<line speaker="C">
A gente nem cogitou sobre a aplicação de novo. Nem era um caminho, tá, Aurélio? A gente tem que usar o serviço que existe.
</line>

<line speaker="C">
Tchau.
</line>

<line speaker="B">
Não sei qual que é a visão deles, né?
</line>

<line speaker="C">
Sim.
</line>

<line speaker="C">
Então, só me parece que olhando os arquivos de 2022, que a chance da gente construir os arquivos iguais e isso não servir é altíssima. Tchau.
</line>

<line speaker="C">
Beleza, combinado.
</line>

<line speaker="B">
Fechou então.
</line>

<line speaker="B">
Valeu gente, tchau tchau.
</line>

<line speaker="F">
Obrigada. Valeu. Tchau, tchau. Beijo.
</line>
</meeting-notes-section-transcript>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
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
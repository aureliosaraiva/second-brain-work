Here is the result of "fetch" for the Page with URL https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44 as of 2026-11-30T16:55:29.735Z:
<page url="https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"eGuardian: envio do cadastro VA/VR (PF e PJ) <b><date start=\"2026-11-30\" start-time=\"13:30\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-11-30T17:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-11-30T16:30:00.000Z","url":"https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44">
eGuardian: envio do cadastro VA/VR (PF e PJ) <b><date start="2026-11-30" start-time="13:30" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Verificar se o relatório da <b>Payment Transaction</b> foi enviado corretamente ao eGuardian (processo roda de madrugada; resultado esperado no dia seguinte à reunião) [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b8092bf2dd04a601c90a7][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b808db8e7c9e2031f4ef3]
- [ ] Definir onde o relatório da <b>Payment Person</b> (desligada) será recriado — provavelmente na aplicação Benefits [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80d59772ff9783d005de][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b8019ba96def2431c4bae]
- [ ] Zacarias conversar com Jonas e Duda sobre a solução técnica e avisar Lucas e Amanda [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b802db597d825467e6b4a][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b80eba30dfdcfdfa6d5aa]
- [ ] Configurar <b>monitoramento/alerta</b> para garantir que o envio diário dos arquivos ao eGuardian seja detectado em caso de falha — responsabilidade do time de tech [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b807f8c75ebc3ca5ff834][^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80c28fafe8fcfeda1a0d]
- [ ] Após restabelecer o fluxo, solicitar atualização do layout dos arquivos com os <b>novos campos</b> exigidos [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b809f9a4ece03490c144b][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b801fa287f2a20dcecb1b]
- [ ] Avaliar criação de uma <b>aplicação dedicada</b> para centralizar o envio de todos os relatórios ao eGuardian, em vez de mantê-los espalhados em várias aplicações [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b808ba76fe8a64033592f][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b804a8715d187f205b0e8]

### Progresso

- O time de PLD (Vitor e Joyce) identificou que os cartões de benefícios (PF e PJ) <b>não estão sendo monitorados</b> pelo eGuardian — gap com obrigações regulatórias do Banco Central (SCD) [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80ba9c8ecc815045ff9b][^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80c59039d24c627adf68]
- <mention url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c/aurelio.saraiva@creditas.com.br">Aurelio Saraiva</mention> realizou engenharia reversa e identificou as duas aplicações responsáveis pelo envio histórico dos relatórios [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b800e8220f836e6d4acbe][^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b800e8220f836e6d4acbe]
  - <b>Payment Person</b>: enviava dados de emissão de cartão e depósito de saldo — aplicação <b>desligada</b> [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b802fb299f82cb193451f][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b802fb299f82cb193451f]
  - <b>Payment Transaction</b>: enviava transações diárias — com erro silencioso há <b>mais de 15 meses</b> (conflito de biblioteca) [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b802195dfc9f98b67ed58][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b8030bc59d5a754b9d536]
- O fluxo automático era: aplicação → S3 → SFTP do eGuardian. O caminho S3→SFTP aparenta estar funcionando (outros arquivos chegam) [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80cdb28ed69cc07c548a][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b8042a364f08a2831f556]
- <mention url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c/aurelio.saraiva@creditas.com.br">Aurelio Saraiva</mention> corrigiu o problema da Payment Transaction durante a reunião [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b8092bf2dd04a601c90a7]
- Decidido que <b>não haverá envio retroativo</b> — os relatórios começam a partir de hoje [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80dea2bcd116b7eaf5e3]
- Alinhado que o monitoramento do envio é responsabilidade do <b>time de tech</b>, não de operações (operações não tem acesso ao sistema para verificar) [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b807f8c75ebc3ca5ff834][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b80ff9ef0cf215aef3b8b]

### Bloqueios

- <b>Payment Person</b> foi desligada — não será reativada; é necessário definir onde esse relatório será recriado [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b8019ba96def2431c4bae][^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80d59772ff9783d005de]
- Operações <b>não tem acesso</b> à plataforma do eGuardian (uso restrito ao time de PLD) e Alexandre Lopes não possui painel de monitoramento — precisa ser acionado pelo Victor quando há problema [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b802fa7bdd7c3442a8efc][^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b80508ad6e915cb71ded0]
- Layout dos arquivos precisará ser atualizado com novos campos, mas isso só será tratado <b>após</b> o fluxo básico ser restabelecido [^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b801fa287f2a20dcecb1b][^https://app.notion.com/p/428ed3be185b80acb2befe4155fbc533#428ed3be185b80f38950e0e03ac1cf36]
- Urgência regulatória: a Creditas está buscando um <b>selo do Banco Central</b> e o restabelecimento desse envio é pré-requisito [^https://app.notion.com/p/428ed3be185b8199a438ebe88fa57f44#428ed3be185b8096845ed0ba949f931c]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
<line speaker="A">
Foi pessoal.
</line>

<line speaker="B">
Obrigado.
</line>

<line speaker="C">
Tchau, Laura.
</line>

<line speaker="B">
Boa tarde.
</line>

<line speaker="A">
A gente incluiu alguém de cartões aqui nesse...
</line>

<line speaker="B">
Cartão de crédito ou cartão de benefício?
</line>

<line speaker="A">
Carta de benefício, no dia de hoje, a Catec.
</line>

<line speaker="D">
Perto benefício.
</line>

<line speaker="B">
Temos eu e a Amanda de cartão de benefícios aqui.
</line>

<line speaker="A">
Ah, tá.
</line>

<line speaker="A">
Feliz.
</line>

<line speaker="B">
O que é que era o Zacarias, né?
</line>

<line speaker="B">
Que tá aqui no convite, mas eu não sei se eu vi isso.
</line>

<line speaker="A">
Ah tá, porque na verdade ele...
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
As pessoas de tech, de cartão, que são importantes aqui, né? Porque senão a gente não consegue...
</line>

<line speaker="A">
A gente não vai sair com a ação aqui dessa reunião, né?
</line>

<line speaker="B">
Sim, deixa eu chamar o pessoal de tech então, para ver se o Zacarias quiser aparecer.
</line>

<line speaker="B">
Aurelio, até para a gente ter um pouquinho mais de ciência do assunto, o que seria essa mudança? O que a gente mais ou menos vai precisar fazer? Porque eu não estava envolvido nessa discussão e eu não sei o que estava acontecendo.
</line>

<line speaker="A">
Eu também não sei, tá?
</line>

<line speaker="A">
Eu mapeei ali, mas eu não sei o que precisa ser modificado.
</line>

<line speaker="B">
Gente, vou esperar, mas assim, ninguém aqui é do time da Suzana não, né?
</line>

<line speaker="B">
Nós dois, eu e a Amanda.
</line>

<line speaker="B">
Ah, seis, dois, um, dois, três. Ah, boa.
</line>

<line speaker="C">
Mas gente, basicamente, vou trazer um contexto, que atualmente a gente tem uma plataforma hoje dentro da Acreditas, desculpa, meu nome é Vitor e a Joy aqui comigo é do time de PLD, a gente fica na parte de PLD Compliance. E atualmente dentro da Creditas a gente tem...
</line>

<line speaker="C">
O eGuardian. O eGuardian hoje é uma empresa que monitora toda a nossa base de clientes.
</line>

<line speaker="C">
O que a gente identificamos recentemente? É que a questão de cartões, todos os clientes cartões, seja tripulantes que têm cartões benefícios e seja empresas parceiras que disponibilizam cartões para seus colaboradores, a gente não tem um monitoramento desses cartões.
</line>

<line speaker="C">
E hoje, trazendo para uma questão de Banco Central, eu preciso acompanhar tanto a inserção de crédito nesses cartões, para a gente entender se esses créditos são créditos atípicos.
</line>

<line speaker="C">
tanto a questão de se esse cliente que tem o cartão está com o CPF falecido, porque caso ele esteja com o CPF falecido, eu preciso entender se tem saldo naquele cartão e preciso comunicar ao Banco Central. A gente tem algumas questões regulatórias que a gente precisa cumprir por aqui.
</line>

<line speaker="C">
O Aurélio fez para a gente um favor de analisar uma engenharia reversa, porque a gente não sabia quem que enviava as bases para essa plataforma, a gente só sabia que essa base deveria ser enviada.
</line>

<line speaker="A">
E aí E aí E aí E aí E aí E aí E aí E aí Até então esse negócio não funciona direito, tá Amanda?
</line>

<line speaker="C">
E o Aurélio entendeu que essa base já está parada há mais de 15 meses, a gente não envia uma base para esse parceiro, tanto de novos cartões que são enviados, quanto de transações desses cartões que são inseridas, um relatório ou algo do tipo.
</line>

<line speaker="C">
E a gente precisa fazer isso, porque enquanto SCD, eu preciso monitorar esses cartões, tanto a base de clientes que tem o cartão, quanto as movimentações que acontecem no cartão. Quando eu falo de movimentações, eu sei que a gente não tem um documento claro que dá para ver todas as movimentações daquele cliente no cartão. Mas eu preciso entender, por exemplo, se hoje a Amanda recebe 900 reais de tix, e a semana que vem a Amanda recebe, por exemplo, 100 mil, é uma variação muito grande.
</line>

<line speaker="C">
...relatórios que ele vai entender qual que é o padrão da Amanda, qual que é o padrão da empresa da Amanda e eles vão trazer relatórios para a gente analisar por que teve essa mudança no recebimento da Amanda, porque é um cartão de benefícios e hoje a gente sabe que é uma grande porta de entrada para a utilização de lavagem de dinheiro. Então, a gente precisa ter essas informações.
</line>

<line speaker="C">
Bom, vamos fazer isso.
</line>

<line speaker="E">
Ah, desculpa.
</line>

<line speaker="C">
Não, eu ia falar, com os pontos que a gente chegou à conclusão, que a gente olhou e falou, ah, beleza, entendemos que essa importação tinha parado, a gente não sabe porquê, a gente precisa que essa importação aconteça, e a gente precisa de uma área que fique responsável por ter essas informações, e hoje a gente entendeu que a área que teria mais sentido seria o time da Suzana. Hoje que entende o que que entra, quais as bases de cartões que tem, que fazem validação, enfim, etc. Quer complementar, Joy?
</line>

<line speaker="D">
Não, por enquanto é isso também, que está ótimo.
</line>

<line speaker="E">
É, vamos lá. Hoje em dia a gente utiliza as informações, elas são todas registradas no MetaBase, tá? Tanto quando a empresa solicita o cartão para o colaborador, a gente fica com todos os dados dele armazenados no MetaBase, e também quando a empresa pede o saldo e o saldo acontece, tá? Às vezes a empresa pede o saldo, pediu errado, não paga e cancela e não é depositado nenhum valor. Então a gente tem no MetaBase também tudo que é depositado com sucesso para cada cartão.
</line>

<line speaker="E">
cada colaborador, tá? Então, são informações fáceis de trazer, agora eu só não sei se seriam informações recorrentes, qual a recorrência desses relatórios, dessas informações, e como isso era, como subiam isso no passado para esse parceiro, como funcionavam?
</line>

<line speaker="C">
Esse é o ponto, a gente não tem muitas informações, tudo que a gente conseguiu identificar foi o qual o Aurélio fez em diária reversa, porque não tinha algo muito documentado.
</line>

<line speaker="A">
A gente tinha um processo automático que mandava informação de cartão.
</line>

<line speaker="A">
Mas faz alguns meses já que ele não funciona.
</line>

<line speaker="E">
Tá, mas dá pra gente saber quais eram as informações?
</line>

<line speaker="A">
onde tinha duas aplicações.
</line>

<line speaker="A">
Dá para saber quais são os campos que tinha em cada sistema e e tudo mais, né?
</line>

<line speaker="E">
Sertinho?
</line>

<line speaker="A">
Tem lá o layout, que é mandado o documento TXT pro Eduardo, né? Então dá pra saber exatamente o que era preenchido, tá?
</line>

<line speaker="A">
Não sei te falar agora, tá? Terei que olhar no documento que eu tenho ali o que era enviado. Posso compartilhar depois contigo.
</line>

<line speaker="A">
É...
</line>

<line speaker="A">
E assim, a gente basicamente tinha dois sistemas que envolviam no envio de informação, tá? Tem um que manda É...
</line>

<line speaker="A">
informações sobre emissão de cartão, e depósito de saldo, ou seja, é um relatório especificamente só para isso.
</line>

<line speaker="E">
Tá.
</line>

<line speaker="A">
Tá?
</line>

<line speaker="A">
Aí...
</line>

<line speaker="E">
É, as informações provavelmente que populavam isso são do Metabase, tá?
</line>

<line speaker="A">
Isso é, na verdade é o Metabase, o Metabase não tem informação nenhuma, os dados são nossas aplicações.
</line>

<line speaker="E">
Agora eu não sei como elas funcionavam de forma automática.
</line>

<line speaker="D">
Isso, isso.
</line>

<line speaker="A">
MetaPlace ele só acessa, né?
</line>

<line speaker="D">
Puxava, é isso, exatamente.
</line>

<line speaker="A">
Mas é... Ou seja, a gente tinha uma aplicação e essa aplicação que mandava essa informação de saldo ou novos cartões, ela nem existe mais, a gente desligou ela.
</line>

<line speaker="A">
Inclusive.
</line>

<line speaker="E">
Entendi.
</line>

<line speaker="A">
Porque ela não funcionava mais para mais nada.
</line>

<line speaker="E">
Tem os nomes dessas aplicações certinho?
</line>

<line speaker="A">
Aí a gente tinha essa...
</line>

<line speaker="A">
Tem, uma chama Payment Person, que é o que mandava essas informações, e ela foi desligada.
</line>

<line speaker="A">
E a outra aplicação é "Payment Transaction", tá? Aí esse é outro relatório que era mandado também, aí esse sim é o de transação, ou seja, a cada estabelecimento, a cada compra que é feito com o cartão, ou aquela vez que eu vou usando, né? Geraram relatório também, tá? Não sei exatamente, eu acho que era mandado diariamente essa informação, automático.
</line>

<line speaker="D">
E aí Transações?
</line>

<line speaker="A">
de transações, todas as transações de cliente eram mandadas também para o relatório.
</line>

<line speaker="A">
Esse é o que está há 15 meses sem mandar.
</line>

<line speaker="B">
Passou, tirou uma dúvida.
</line>

<line speaker="A">
E aí Isso deveria ser automático.
</line>

<line speaker="B">
A ideia da nossa conversa aqui é ter alguém do time de operações que vai mandar isso manualmente para os clientes ou a gente quer reconstruir a estrutura que fazia esses envios automáticos, só para eu entender para onde direcionar o assunto.
</line>

<line speaker="C">
As duas vertentes.
</line>

<line speaker="C">
As duas vertentes. Isso precisa ser automático, porque a gente precisa ter um acompanhamento diário, porque, por exemplo, eu não posso esperar um mês para ver que está acontecendo uma lavagem de dinheiro dentro da Creditas. Então, esses relatórios precisam acontecer pelo menos num D-1, D-1 dependente. Essas transações, igual já acontecia diariamente, e a gente precisa de um setor responsável para acompanhar essas movimentações, porque acaba que isso impacta diretamente em operações. Como assim?
</line>

<line speaker="E">
Acompanhar.
</line>

<line speaker="B">
É, o que você quer dizer com acompanhar? Acompanhar seria tipo assim, eu vou estruturar um relatório que ele vai dar um alerta e eu vou pegar esse alerta e comunicar a alguém?
</line>

<line speaker="C">
Na verdade, o relatório vai ser enviado para a plataforma que hoje faz os nossos alertas. O que a gente precisa é de uma área que fique responsável, literalmente, porque, por exemplo, se o relatório der qualquer erro, a área que é responsável por esse relatório.
</line>

<line speaker="C">
E hoje a gente vê que a área responsável seria operações. Seria abaixo do time da Suzana, que fica com a parte de cartões. Porque eu entendo que o relatório precisa funcionar. O Aurélio falou, ele vai acontecer de forma automática. Mas igual, por exemplo, várias vezes alguns relatórios nossos dão erro e não é importado direito por alguma informação, ou dá algum erro. A gente precisa de um setor responsável para acompanhar esses relatórios.
</line>

<line speaker="C">
Não falo acompanhar diariamente, mas assim, se der qualquer bug, alguém precisa ser acionado.
</line>

<line speaker="E">
É que, por exemplo, se gerar de forma automática e subir de erro, a gente não vai conseguir acompanhar isso, tá? Só pensando assim como ficaria uma estrutura nesse caso.
</line>

<line speaker="F">
Amanda, no caso aí, vocês mandam o arquivo e se der erro...
</line>

<line speaker="F">
O Victor e a Joyce não vão vir na plataforma. Aí eles me acham, às vezes eu vou olhar se o serviço está parado, se o arquivo não subiu no SFTP. Então é assim, você vai mandar as informações, mas quem monitora é o Victor e a Joyce. A gente olha inteiramente.
</line>

<line speaker="E">
Tá, mas então qual seria o nosso monitoramento? Só se gerou o arquivo, é isso?
</line>

<line speaker="A">
Puxa.
</line>

<line speaker="C">
Basicamente é porque a gente precisa de uma área responsável.
</line>

<line speaker="A">
Não, é o que eu queria.
</line>

<line speaker="A">
Isso, vamos lá.
</line>

<line speaker="C">
Passou.
</line>

<line speaker="A">
Uma coisa é erro na geração do arquivo, outra coisa é o monitoramento das transações e alerta. Monitoramento das transações e alerta é a responsabilidade do e-guard junto com a choice e aí o pessoal que monitora isso que está rolando lá.
</line>

<line speaker="A">
Só que... E aí a gente tem um processo de envio dessas informações automaticamente. Eu não estou nem entrando no mérito dessas informações, se estão com alerta ou não estão com alerta. Eu preciso gerar isso aí de forma recorrente manualmente. Automaticamente, tá? Então, assim, a gente vai precisar de algum time que controle essas informações e monitore isso. Ou seja, se parou de funcionar ontem de noite, que deveria ter mandado o relatório e não mandou, Cara, a responsabilidade é do time que está monitorando essas informações, no caso do time de tech aqui.
</line>

<line speaker="E">
É, eu acho que não seria aqui em operações, tá?
</line>

<line speaker="A">
Isso, seria o time de técnica aqui, porque não seria o time de operações.
</line>

<line speaker="E">
Isso que eu tô tentando entender.
</line>

<line speaker="E">
porque a gente mesmo Exato, a gente mesmo não teria nenhum acesso a essa geração, tá?
</line>

<line speaker="E">
Se ela vai ocorrer de forma automática, vai ser por trás, via sistema, e aí a gente mesmo não teria ação em cima disso, tá? Eu acho que ele seria o pessoal de tech. Alguém respondeu você, Edu, para entrar aqui nessa conversa?
</line>

<line speaker="B">
O Zacarias falou que não consegue, Leandro, tá? Não dá para responder.
</line>

<line speaker="E">
É, porque eu acho que de qualquer forma a gente vai precisar deles, tá? Tanto para eles entenderem quais eram os arquivos gerados, como funcionava isso de forma automática, para restabelecer isso e voltar a gerar e enviar de forma automática ao Zaca com o Cibernaut.
</line>

<line speaker="G">
Boa tarde.
</line>

<line speaker="E">
Boa tarde, Zaca. E aí eles... Agora o Zaca entrou e vai conseguir ajudar a gente, tá? Acho que a gente precisa dar um contexto aí pra ele, gente.
</line>

<line speaker="B">
Deixa eu dar o contexto geral pra ver se eu também entendi o problema, tá? Tá bom. Ô Zaca, o Vitor e a Joyce, eles são dos times de PLD, né? Controlam a lavagem de dinheiro. E eles têm um fornecedor que recebia diversos relatórios aqui do cartão de benefícios, tá? Relatório de criação de cartão e relatório de transação. O que acontece é, como o time de tech mexeu em algumas... As automações que a gente tinha que enviar essas informações para esse fornecedor não estavam rolando mais.
</line>

<line speaker="B">
Então, o que a gente precisa discutir? A gente precisa primeiro reestabelecer o envio desses relatórios para o fornecedor, assim o time do Vitor e da Joyce conseguem monitorar a lavagem de dinheiro para evitar qualquer problema e etc. E, em paralelo, eles estão pedindo para a gente aqui do time de operações ficar responsável por monitorar o upload desse arquivo, ou seja, ou a gente ou o time de vocês.
</line>

<line speaker="B">
...de TEC ficaria responsável por todo dia confirmar se o arquivo foi enviado corretamente, se deu algum erro, se não deu erro, entendeu? É isso que a gente está discutindo aqui em termos geral. É isso, gente? Falei certinho?
</line>

<line speaker="A">
É isso que você estava falando, só que o comentário é do Mozaka.
</line>

<line speaker="H">
A...
</line>

<line speaker="A">
A gente tem duas aplicações com dados de arquivos, tá?
</line>

<line speaker="H">
Tá.
</line>

<line speaker="A">
Uma delas é a PMT Persons, que a gente ligou ela e não sabe o sentido.
</line>

<line speaker="H">
É insoativo.
</line>

<line speaker="H">
Aham.
</line>

<line speaker="H">
Tá bom?
</line>

<line speaker="A">
A gente não vai reativar ela por causa desse problema, porque... Não faz sentido mandar uma aplicação só para mandar esse relatório.
</line>

<line speaker="H">
Uhum.
</line>

<line speaker="A">
Precisa ver onde que a gente deveria mandar esse relatório novamente.
</line>

<line speaker="A">
E tem uma outra chamada "Payment Transaction", que também mandava sem informação, ou seja, a Payment Pass mandava informação de toda vez que eu emitia um cartão e toda vez que eu inseria um saldo no cartão, eu mandava um relatório, tá? Quanto que eu estava depositando e quanto que o cartão era criado e tudo mais.
</line>

<line speaker="H">
Tá.
</line>

<line speaker="H">
Uhum. Tá. Uhum.
</line>

<line speaker="A">
E a Payment Transaction mandava o relatório de tudo que era transação sobre o cartão, ou seja, tudo que eu gasto no cartão, gerava o relatório e mandava.
</line>

<line speaker="A">
Essa Payment Transaction, ela está há 15 meses, pelo menos, que ela não manda relatório. Estava algum erro lá.
</line>

<line speaker="A">
Há muito tempo, silencioso no processo, tá?
</line>

<line speaker="A">
E aí, o que a gente vai precisar é que esse relatório seja gerado novamente, né?
</line>

<line speaker="A">
seja enviado para o AirGuard, um caso feito pelo Oploger, nosso S3 ali, né?
</line>

<line speaker="A">
E aí a gente tem que colocar monitoramento para o time garantir que isso é enviado de todas as vezes.
</line>

<line speaker="H">
Tá bom.
</line>

<line speaker="H">
Obrigado.
</line>

<line speaker="A">
É isso que está rolando aí.
</line>

<line speaker="H">
Boa, tranquilo.
</line>

<line speaker="A">
O erro do envio não é erro no e-guard, foi um erro de troca de biblioteca na aplicação, entrou em conflito e ficou meio que silencioso lá, ninguém monitorando.
</line>

<line speaker="H">
Tá bom.
</line>

<line speaker="H">
Não, ficou caro. Então...
</line>

<line speaker="G">
É...
</line>

<line speaker="G">
Acho que investigaram o código ali, onde ele fazia, gerava esse relatório, pelo que entendi é automático, ele jogava no S3, aí tinha uma pessoa que pegava no S3 e enviava para o eGuardian ou também era automático esse processo?
</line>

<line speaker="C">
O Ale vai fazer a primeira questão.
</line>

<line speaker="F">
É automático. É automático. Ele jogava dentro do SFTP lá no e-guard.
</line>

<line speaker="G">
Ah, tá. Mas já tinha uma aplicação monitorando esses três, então. A gente só não está gerando... O nosso papel aqui em HR Tech é só gerar o arquivo e colocar no S3.
</line>

<line speaker="F">
Já a aplicação do S3 para o FTP, eu não sei também se está funcionando. Ah não, deve estar, porque tem arquivo chegando agora de cliente. Deve estar.
</line>

<line speaker="A">
Isso.
</line>

<line speaker="F">
Beleza.
</line>

<line speaker="H">
Ah...
</line>

<line speaker="H">
Isso comprova que está funcionando o fluxo.
</line>

<line speaker="A">
Tchau.
</line>

<line speaker="A">
Comprova que o caminho de dentro funciona, não comprova que o caminho de perigo funciona.
</line>

<line speaker="H">
Tá bom.
</line>

<line speaker="G">
Uhum.
</line>

<line speaker="H">
A gente vai ter que jogar o arquivo lá e monitorar para ver se vai funcionar.
</line>

<line speaker="H">
Isso. Tá bom.
</line>

<line speaker="B">
Eu tenho até uma dúvida sobre esse último ponto rapidinho do monitoramento do arquivo. Pelo que eu entendi, quem hoje, se tiver algum problema de arquivo não recebido, quem verifica hoje é o Alexandre, né? Alexandre Lopes, que está aqui com a gente.
</line>

<line speaker="B">
a gente consegue identificar antes do Ale mas a gente comodeia ele Tá, mas por exemplo, como eu aqui de operações, vou confirmar que o arquivo subiu bonitinho como deveria. Vocês me passam um acesso na plataforma para eu conseguir olhar isso ou o Alexandre tem algum painel em algum lugar que exibe a recorrência da aplicação, se deu certo, se não deu, se deu erro, se não deu?
</line>

<line speaker="B">
Você existe de alguma forma?
</line>

<line speaker="F">
Eu não tenho painel, eu sou acionado pelo Victor. Quando dá problema de me acionar, eu entro na máquina e vou fazer uma investigação, mas eu não tenho painel.
</line>

<line speaker="C">
Eu acho que, aí vou trazer um contexto, a gente não pode liberar acesso da plataforma, porque acaba que a plataforma é liberada exclusivamente para o time de PLD, então o que vai acontecer vai ser esse fluxo reverso, às vezes a gente vai comunicar ao Alexandre, o Alexandre vai entender se o erro veio do arquivo que subiu ou se o arquivo não subiu.
</line>

<line speaker="C">
Aí eu acho que ficaria mais que a questão do time de tech, então, no fim das contas.
</line>

<line speaker="B">
Porque se a gente tem operações e não consegue monitorar...
</line>

<line speaker="G">
A gente tem que monitorar.
</line>

<line speaker="B">
Tá bom. A gente tem que colocar algum alerta. Uma outra dúvida. Esse arquivo é diário? Todos os dias que gera um arquivo?
</line>

<line speaker="C">
Eu preciso que aconteça diário.
</line>

<line speaker="G">
Tá. E esse tempo que a gente ficou sem enviar, a gente tem que enviar retroativo?
</line>

<line speaker="C">
Não. Não, vamos começar do zero. A partir do dia 1 hoje...
</line>

<line speaker="G">
Menos mal, a pessoa já sabia que seria complicado, né?
</line>

<line speaker="C">
É porque a gente identificou recente isso. Aí até trago dois pontos pra vocês. A gente precisa que isso tenha uma prioridade por ser questão regulatória e até porque a gente está atrás de um selo pro Banco Central. Então a gente precisa de urgência pra que isso seja restabelecido.
</line>

<line speaker="C">
Então, tipo assim, conversamos hoje, o dia que vocês conseguirem vai ser o dia inicial desses relatórios, e o que foi para trás a gente está estruturando aqui para a nossa diretora, como vai fazer.
</line>

<line speaker="G">
Tá, saindo daqui eu já vou...
</line>

<line speaker="G">
escrever isso para a gente precisar.
</line>

<line speaker="A">
Até para saber, Zaca, Eu reativei, eu corrigi o problema do PM de Transaction de enviar o relatório hoje, tá?
</line>

<line speaker="H">
É isso.
</line>

<line speaker="G">
Obrigado.
</line>

<line speaker="H">
E aí Ah, legal.
</line>

<line speaker="A">
Então, assim, amanhã talvez a gente deva ver algum resultado, porque ele roda de madrugada, tá?
</line>

<line speaker="H">
Tá bom.
</line>

<line speaker="A">
O processo de sincronização.
</line>

<line speaker="H">
Tá bom.
</line>

<line speaker="A">
Então, a gente vê se está funcionando.
</line>

<line speaker="G">
Então é só o dia.
</line>

<line speaker="G">
Boa, boa.
</line>

<line speaker="A">
Se estiver tudo funcionando, é o meio caminho, né? Aí a gente vai ver lá chegando.
</line>

<line speaker="A">
É isso aí.
</line>

<line speaker="G">
Só precisa resolver o de Payment Person que a gente vai ter que pensar onde vai ficar. Provavelmente Benefits, imagino.
</line>

<line speaker="C">
Aí é só complementando, Ale, eu não sei como que tá a questão de migrar os arquivos, se você e o Aurélio estão falando junto ou se você tá fazendo sozinho. Ale, só confirma pra mim se esses arquivos vão entrar na nova versão que a gente precisa.
</line>

<line speaker="F">
Então, por enquanto, agora nós estamos só resolvendo o problema de não vir informação. A atualização e os novos campos, primeiro a gente tinha que saber de onde vinham as informações. Agora a gente já sabe onde é as origens. Aí agora a gente tem que voltar para a origem e falar, ó, agora nós precisamos desses campos adicionais.
</line>

<line speaker="G">
Tá bom. Primeiro é só reativar o fluxo e depois a gente pensa no layout novo.
</line>

<line speaker="F">
É porque vai precisar passar para uma atualização que pede novos campos. Tá bom. Então primeiro vamos arrumar, né? Vamos.
</line>

<line speaker="F">
Só para, porque se misturar tudo, talvez se der erro aí no final, melhor a gente põe para funcionar, atualiza. Só restabelece, não existe.
</line>

<line speaker="A">
E aí, depois de uma coisa na hora de funcionar, Zaca, Normalmente é melhor a gente criar uma aplicação dedicada só pra mandar tudo de uma vez só, sabe?
</line>

<line speaker="G">
Uhum.
</line>

<line speaker="A">
Porque do que ficar espalhado hoje em várias aplicações, a gente perde visibilidade, para de funcionar e ninguém lembra.
</line>

<line speaker="G">
Tá bom, podia ser, só essas aplicações emitem eventos e a gente, a Transaction pode emitir algum evento, né, Benefits também, e tem uma aplicação concentrada em direto esses arquivos, né.
</line>

<line speaker="A">
Foi bem difícil, é.
</line>

<line speaker="A">
Foi bem difícil descobrir.
</line>

<line speaker="G">
Tá.
</line>

<line speaker="G">
Eu converso com o time lá, com o Jonas e com a Duda.
</line>

<line speaker="G">
E já aviso o Lucas e a Amanda para a gente precisar disso.
</line>

<line speaker="F">
Então, só para ficar de sobreaviso, nós vamos restabelecer, em seguida nós vamos pedir uns updates de novos campos.
</line>

<line speaker="G">
Tá bom, tá bom. Tá. É que prioridades também nesse assunto.
</line>

<line speaker="G">
Por ser regratório.
</line>

<line speaker="C">
Gente, então era isso que eu acho que a gente precisava chegar no final, descobrir de onde ia sair essa informação, mas obrigado pela disponibilidade de vocês. E assim que a gente tiver um retorno, Zacarias, você manda pra gente, eu não sei se você está no canal, foi criado no canal, Joy?
</line>

<line speaker="G">
O Aurélio me incluiu no canal, imagino que seja esse, né? Sim, esse mesmo. Eu marquei o Lucas e a Amanda também ali, porque eles ficaram inscientes.
</line>

<line speaker="C">
Combinado então, obrigado viu gente Valeu gente Obrigada
</line>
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
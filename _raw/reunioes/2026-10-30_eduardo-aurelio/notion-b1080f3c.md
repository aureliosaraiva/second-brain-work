Here is the result of "fetch" for the Page with URL https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c as of 2026-10-30T12:04:36.592Z:
<page url="https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"Eduardo / Aurelio <b><date start=\"2026-10-30\" start-time=\"08:30\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-10-30T12:00:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-10-30T11:30:00.000Z","url":"https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c">
Eduardo / Aurelio <b><date start="2026-10-30" start-time="08:30" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-summary>
### Tarefas

- [ ] Falar com o Renato para mapear onde são feitas atualizações de Person e montar um plano para adoção da V2 como fonte da verdade [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b805a9e4ef7ad4e24467a]
- [ ] Confirmar/testar se a regra de bloqueio de edição na V2 via token de Internal Client está realmente desativada [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80c994f6e7872621d9b0][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8056894feb9437dfd210]
- [ ] Definir explicitamente a lista de Internal Clients autorizados a fazer update na V2 [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8081bdcfc8b87c5e4d86][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80799d92d7c664dd0012]

### Progresso

<b>Person V1 x V2 — proposta de simplificação</b>

- A discussão central foi a proposta de abrir a edição da Person V2 para mais sistemas internos, reduzindo as restrições atuais [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b807ea9dff4aaf835797f][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b801aa738e33d2fc02f08]
- A confusão entre "versão da API" (V1/V2) e "versão do registro" (ex: Person na versão 10) gera dificuldade técnica frequente nos times [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80ffa7c0da0a6ed54ba4][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80dbaa0ce1e3fed69f38]
- Cenário problemático concreto: fluxo de pré-aprovação usa a última V2; depois disso, uma edição na V1 altera a renda; quando ocorre um patch, ele é baseado na V1 desatualizada, gerando inconsistência [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80bb84c8e98e9304a7e5][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80a0a3c7f81f494d6c23]
- Backoffice já usa V2, mas ainda precisa editar em V1 para alinhar com a esteira de AutoACT, gerando fluxo extremamente complexo [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80ba884ac7189ff9a78b][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b801a8af5ecf6d7e3d496]
- Leadform também dá "várias voltas" para conseguir atualizar Person sem perder dados [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80989fa3df1c8e253f30]
- Sistemas da nova arquitetura (Auto Act Loans, Proposal, FinOps) já não salvam dados de Person localmente — Person é a fonte da verdade, e edições são atômicas (sem PUT, só PATCH via sub-recurso) [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80c1b3b8d8bd59aee5a6][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80f09845c30d48b9c1ae]

<b>Decisões / direção acordada</b>

- V1 permanece para acquisition e B2B; não será alterado [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8069a689c84bd161dcc3]
- A partir da APQ (entrada na esteira de AutoACT), a ideia é fazer merge com V2 via Migration e passar a usar V2 como fonte da verdade [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8065be1cc638f815e942][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b806eb349e28d4d5b914f]
- Sistemas inicialmente liberados para editar V2: Long Products e Proposal [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8071a30adfe4c0368d51][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80389939c4a20d1ceb9b]
- Controle granular futuro: além de quais sistemas podem atualizar, avaliar quais campos ou operações cada sistema pode realizar [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8078bc8ecb77f30ddd85][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80eeb1cce0be3c1bf8cc]
- Risco de dado errado exibido no app é considerado baixo: edições costumam ser correções pontuais (nome, endereço, data de nascimento) e o uso do app pelos clientes é baixo [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8030b13cf632b5852c09]

<b>Microservice Toolkit (Spring/Kotlin)</b>

- Preocupação com versões desatualizadas de bibliotecas diante de vulnerabilidades de segurança (PHP, Node) [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b806da266ff946b0313ae]
- Spring 3 encerrado após \~2,5 anos; versão 4 já disponível; projetos ainda usando versão 2 geram necessidade de manter múltiplas branches [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b805d9a9edc30af997720][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b807297badc692dc4c2e2]

<b>Esteira HomeACT — plano de migração</b>

- Migração progressiva (não full Big Bang): primeira etapa cobre análise de crédito e servirá para ambas as esteiras (atual e nova) [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80c1a466d3257ca718a5]
- Big Bang a partir daí até assinatura de contrato; pós-assinatura (minutador em diante) permanece manual por ora [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80eeae19db2c8eca1501]
- Minutador gerencia dezenas de variações contratuais por imóvel (estado, herança, etc.); contrato assinado via Oxxo + certificado digital ICP-Brasil [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b803386d4c4ab135002a1][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b800d9293ec63f167bbce]
- Ideia futura: migrar para ClickSign, mas negociação com Ops ainda não começou [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b805eb181d9be5859074f]
- Projeto de redundância com DocSign previsto para o próximo ano; já validado com área de funding e com Sérgio [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b805ebd10d5775ac481c1]

### Bloqueios

- Regra de bloqueio de edição na V2 via Internal Client parece estar <b>desativada</b> — precisa ser confirmada e corrigida antes de avançar [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80c994f6e7872621d9b0][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b8056894feb9437dfd210]
- Backoffice ainda depende de fluxo complexo com V1 enquanto a esteira de AutoACT não migrar para V2 [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80c58689c07270271004][^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b801a8af5ecf6d7e3d496]
- Time de Contracts não tem capacidade atual para automatizar o fluxo pós-assinatura (minutador) [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b80919a23d0e3a24c47f2]
- Migração para ClickSign bloqueada por negociação comercial com Ops (nem iniciada) [^https://app.notion.com/p/409ed3be185b81ccb0a9cec2b1080f3c#409ed3be185b805eb181d9be5859074f]
</meeting-notes-section-summary>
<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
<meeting-notes-section-transcript>
E aí, tudo bem?

Também o vinho?

Lendo. Lendo. Lendo.

Não.

Valeu. Ao vindo agora.

Não. Uai, que escutada boa.

Agora sim? Sim Beleza Você me escuta bem? Então, parece que você está com o microfone do computador, alguma coisa assim É, eu tô com... testando um microfone diferente aqui, ambiente.

Mas ele... ele tá pior que... tá ruim? Ah, ele tá meio...

sei lá, não sei, como se eu estivesse num quarto vazio e você tá falando, sabe? ah, isso é, porque...

é tipo um microfone de ficar na mesa assim isso é tipo de conferência sabe ele tem um negócio Fica aqui, ó. Oh, caralho.

Ata.

vou fazer um teste porque...

Só que eu mereço... Ah, voltou. Voltou na outra. Caralho, que eu vou ficar cagado agora aqui.

resolver. Com esse negócio aí dessas falhas de segurança, igual teve aí com PHP e depois com Node, é sempre uma preocupação ter muitos sistemas que... não estou usando a versão mais atualizada, né, das bibliotecas e tudo mais no caso do Kotlin, a versão que a gente usa do Spring

Não tem atualização mais da versão... Já acabou, João. Só tem a partir da 4.

Aí, eu acho que o problema não é nem atualizar quatro, pra mim, por exemplo, uma coisa chata é que, por exemplo, o Microservice Toolkit era biblioteca, né? Se você lançou a versão 4, aí vai ficar duas versões ativas, e aí a gente vai ficar fazendo a gestão disso.

Porque tem a versão 2, tem a versão 3 e tem a... aí, vamos criar a 4, né? É, tem projeto que até hoje tá usando a versão 2, e aí quando eu preciso usar outro kit, tem que replicar. numa outra branch lá, que ele gera outra versão.

Fica a gargalhada do espelho.

É, achei... não sei se a gente demorou pra migrar do 2 pro 3, mas eu achei curto já o 3 morrer já.

Pois é, né? Geralmente é o leito que a gente usa cada dia, os dois rapazes, eu e o Nuno.

E aí depois que o 3 surgiu, sabe? Ó, o 3 ele começou no começo de 2024 Ele morreu em dois anos e meio, em junho de 2016.

Bom, Maser, depois eu vou dar uma olhada pra ver. Cara, o que eu queria ver contigo era o seguinte...

Eu estou pensando em abrir a parte de person para receber mais atualizações, tirar tantas restrições da person v2. Pra gente começar a simplificar algumas outras coisas aqui internas, sabe? Vai ser difícil a gente conseguir emplacar, por exemplo, todos os requisitos ali de...

O dado está sendo editado somente pelo próprio cliente.

Então assim, eu tava pensando em começar a liberar edições na V2, por exemplo, partindo de Partindo do Auto Act Longs, partindo do Proposal. E outros componentes em si, para a gente simplificar algumas coisas da arquitetura, porque tem uma parte lá rodando, por exemplo, Topap rodando na V1.

que gera uma proposta dali, de... em cima ela vem uma versão específica, aí depois tem que fazer a atualização, mas eu tenho que pegar... a versão específica lá, fazer o update e isso vai gerar bastante problema também no back-office e na nova esteira de auto-accounting. Ou seja, a gente está dando várias voltas para resolver o problema de update de preço.

E aí eu estava pensando em abrir a edição da V2 para alguns sistemas, claro, vamos abrir para o Litform diretamente. né, tipo o Lean Forms of Acquisition e Need Me To Be, né, mas começar é aumentar o leque de aplicações que podem fazer o update usando o internal client.

É, é bem confuso, né, a questão das versões 1 e 2, que é o versionamento da API, aí você tem a versão do registro em si. sempre que eu vou explicar isso pra alguém o pessoal fica doido assim e aí tá tendo problemas de atualização, né que é aquela thread lá que o pessoal tá falando, tipo, em dispute e patch

Porque tem uma pré-aprovação que ela usa uma versão 2, aí depois tem uma edição na 1, aí alguém quer alterar baseado na 2, mas ele pega da 1 e aí fica inconsistente. Mas aí como que a gente lidaria lá com a premissa de ter o dado que é confiável ou não, né? A partir do momento que os sistemas passam a...

alterar de forma indireta é cara eu acho que a gente não tem tá mas ela

Sei lá, eu tô pensando em deixar o problema surgir.

É. Sabe, acho que a gente tá querendo proteger demais os dados de Person e a gente tá complicando a nossa vida nesse momento, né? para a gente conseguir avançar com a forma que a gente quer de validação de dados, update de informação, né. Eu acho que isso vai começar a travar a gente, né, e gerar alguns problemas, né.

Mas assim, eu ainda deixaria v1 para acquisition, sabe, o que vem de acquisition, o que vem de B2B lá, né, não mudaria isso. Mas na nova arquitetura, a partir do momento que eu estou... Entrando na nova arquitetura, eu uso os dados direto do navegador.

É, assim, tem algumas coisas, por exemplo, lá no app Creditas, a pessoa pode editar os dados e aí o que é exibido ali é a última versão da V2, né? Então, se a gente tiver algum fluxo aí na esteira, que algum sistema altera um dado na V2, hoje a gente já tem alguns cenários que esse dado já vai direto pro cliente, né?

É o risco que pode acontecer, né? Se tiver algum sistema inserindo algum dado de forma errada, alguma coisa assim, né? É, eu... Sei lá, eu tô tendencioso a deixar isso acontecer, sabe? É... tipo, a gente não viu esse problema tão... assim, esse... É uma imposta que geraria um problema, é uma suposição que a gente tem gerado a algum tempo. Claro, eu não estou falando de chegar ali e colocar um milhão de dados a mais, sabe, mas assim...

Na maioria das vezes, a gente tá corrigindo o nome das pessoas, a gente tá marcando a alteração de dado de contato, a gente tá marcando que a pessoa é pepe, a gente tá corrigindo alguma coisa do endereço dela. Colocando uma data no nascimento, então assim, não é tão crítico assim, me parece, surgir essa informação corrigida no dado da pessoa, se ela acessa o aplicativo. Fora que, na maioria das vezes, as pessoas nem atualizam dados no aplicativo, o uso é bem baixo.

Se a gente for olhar a volumetria de dados que vem via esteira de AutoEquity ali na contratação,

E aí a ideia seria que quais sistemas que teriam essa permissão para fazer a alteração? Não sei, a gente vai no dia a dia aí vendo o que precisa aí, né? Por ora, eu liberaria o que toca à modernização de AutoACT e HomeACT e FinOps. tá? pela parte de servicing ali, sabe? então eu tocaria nesse sistema, ou seja, do momento está a APQ, né? a APQ é de AutoAct, a gente pega o Vulid do Jackisition, tá? e de certa forma a gente gera uma nova versão de Pearson ali. Nesse momento a ideia seria pegar essa versão, fazer um merge com a V2

usando o Migration lá, e a partir da PQ, que eu estou entrando na esteira de AutoACT, eu passaria a usar V2 como fonte da verdade. E aí isso esbarra no backoffice, que teoricamente o backoffice já usa V2, só que eu tenho um fluxo menor lá, usando V1, por causa do fluxo ali que a gente meio que...

tá complicando, né? Proposal, tá? o long aplication proposal ali, né? para deixar com aquele edit que está meio ajudado Quais outros? Tem aquele outro que gera a proposta de top-up, se não me engano? Eu não sei qual sistema é esse que gera, você me falou, ou o Vinatred ali, que ele gerou uma proposta numa peça específica lá, pré-aprovada.

É, é um fluxo offline assim né, tipo, roda umas queries lá, só que aí quando ele vai rodar a query pra tomar a decisão ele usa a última versão. V2 de person, né? Aí ele registra se a pessoa é pré-aprovada ou não e fica salvo em um lugar, só que esse fluxo de pré-aprovação ele roda a cada cinco, às vezes a cada dez dias.

E aí nesse intervalo, até alguém usar esse dado, às vezes gerou a versão 1, né, depois da 2 E aí a v2 deixa de ser a última E aí se você fizer um patch, você não vai fazer mais em cima da v2, mas em cima da v1 E aí você passa a carregar dados que não foram os que foram usados na...

atualização em cima do dado que já foi aprovado, eu não estou perdendo informação algum.

E... Correto.

É que assim, digamos que a última versão da V2 ainda era a 5.000, isso que fez o cliente ser pré-aprovado. Aí, até alguém usar esse dado de pré-aprovado, teve uma atualização na V1, que o valor da renda foi para R\$ 3.000. Aí quando começou o fluxo de contratação ali, primeiro ele começou baseado numa versão 2, que ainda era 5.000 E aí por algum motivo ele precisa atualizar a person e acho que era exatamente o dado de pep E ele só quer atualizar o pep Então você faz um patch

você tá na v1 você vai fazer o patch baseado na v1 né então ele gerou uma nova versão com o dado do patch atualizado mas ele pegou o valor da renda errado que era o valor da v1 que é 3.000 e não era de 5.000 por isso que o pessoal queria fazer um patch baseado em uma versão específica sim, mas para mudar a v2 a gente resolve esse problema

Ah, sim, se tiver algum sistema ali que tenha permissão de atualizar a Gerato 9.2, não vai ser um problema. Ah, e a gente pode até pensar do tipo, além de quais sistemas podem salvar... Não sei se até quais dados ou quais operações um determinado sistema poderia fazer E aí seria até uma forma de ir controlando

detalhes nesse momento, sabe? Porque, teoricamente, dentro do nosso controle ainda é o que permite e o que não permite, né? Então... Eu estou pensando que a gente teria uma lista de internal clients liberados a fazer o update. Como a gente já tem lá, tipo a v2, eu já tenho uma controla de permissão lá nas configurações, onde eu tenho a lista de internal client autorizados a fazer o update.

Ou seja, se surgir alguma necessidade, teoricamente, a gente vai avaliar o porquê que precisa fazer a atualização na V2.

E aí se a gente ver se a gente aumenta demais o processo, aí beleza, aí a gente começa a colocar uma inscrição adicional, né, que é por... beleza, você pode atualizar o nome da pessoa, mas você não pode atualizar a renda.

Mas você tem visto muitos problemas dessa parte de gestão, atualização dos dados entre o VM e o V2? Cara, é... não é que...

Eu acho que tem gerado bastante problema, cara, não conflito de diversão, mas discussão técnica, discussões técnicas têm ficado complexas. As pessoas não entendem o 1 e o 2, a diferença de diversão, e isso dificulta muito a conversa e as soluções técnicas, sabe?

Por exemplo, o próprio backoffice ali, na hora que ele vai editar algum dado de pessoa, né? É... cara, é uma maracutaia ali, assim, porque, assim, o backoffice funciona na V2. Só que eles têm que editar um dado na V1, pra depois pegar a versão e atualizar na LAP e qual que é a versão de referência, sabe?

Cara, é um negócio complexo ali de... É várias voltas pra conseguir fazer a atualização de dados de pessoa. Não só aqui, mas se a gente for olhar, por exemplo, o próprio leadform, na hora que ele precisa digitar dados de endereço, outras coisas assim, ele dá várias voltas também, ele precisa saber a versão para conseguir saber a atualização de person, para poder garantir que eu não vou perder dado, sabe?

É meio nebuloso para as pessoas entenderem essa confusão.

Olha só, olha aquela crede, aquela crede ali assim do que vai estar rolando no topado. Cara, é... é confuso. Sim. É confuso entender.

É, e ruim também que o pessoal, ah, eu parei de usar o puto que tava com problema, aí eu vou usar outro. Pra mim deveria sim, o puto tava com problema, eu poderia ter aberto uma discussão e puxado uma correção, né, mas... O pessoal só fala que tá com problema e vai tentando achar outro caminho. É.

É, teve umas últimas vezes que eu fui explicar para as pessoas a questão do avião EV-2 e aí explicando eu falei, putz, a gente devia ter feito de uma outra forma, tá muito difícil de explicar isso. Porque você tem a versão da API e aí você tem a versão do registro, né? Tipo, uma person tem dezenas de registros E aí com uma versão... A person tá na V10, o CPF tá na V10, na verdade, né?

é e aí a versão 10 de person é v1 ou v2 é tipo essa é a conversa né e aí é v1 e v2 mas isso tá relacionado a API, a versionamento e tal Se tudo tivesse continuado talvez com uma única versão de API, só que internamente só a gente marca ou não, o que é bom.

confiável, talvez fosse mais simples, mas...

Não, mas beleza, acho que ações pra gente simplificar isso eu concordo, né, porque só a gente liberando aos poucos mesmo pra, talvez só naquela aplicação de loans, né, que agora long products, né? Talvez no começo seja a única que precise fazer essas edições de forma direta Eu vou ver com o Renato

e com onde que a gente está fazendo atualizações in-person, mas eu acho que tem back-office também envolvido.

Não, mas aí o beckoffice ele vai usar o token de constructor, já não é um problema hoje, né? Não, ele vai usar o domínio constructor, mas é que ele tá fazendo, cara, essa salada de regras, sabe, ou seja... O backoffice ele está editando na v1 com base em uma versão para poder garantir que não gera um dado desatualizado na v1, sabe? Ele não está editando direto na v12, o problema não é o toque de consultor, sabe?

O ponto é, se a esteira de AutoEdit usa a V1, o backoffice tem que gerar uma complexidade a margem para saber como que eu edito o dado da V1. Olha só, eu tenho que consultar como que é a versão apontada na LAP para carregar os dados, para a hora que eu editar os dados, eu pegar aquela versão, fazer o patch e gerar uma nova versão e atualizar a LAP novamente.

Isso tudo no avião, sem fedor.

É, pior é o caso de Acid, né, que a gente precisa lá resolver em pop-up a primeira questão do Acid, mas... Beleza, eu concordo aí sobre simplificar o verso, só talvez a gente ir acompanhando para não voltar ao cenário anterior que... não tinha nenhum controle sobre os dados que eram inseridos e às vezes não é nem a questão do tipo Ah, eu inseri o e-mail do WatchLooker ao invés do Gmail

Mas é tipo, alguém inserir um dado totalmente errado, né? Só que aí também acho que é o caso de Person ser mais inteligente pra ele rejeitar dados inválidos. Não sei o quanto que... Mas aí, Edu, eu acho que entra no ponto...

Na V1, na peça V1, e a forma como a gente estava utilizando antes, a gente sempre pegava pelo urso inteiro e mandava, incluindo dados de contato e endereços. Na V2, eu não consigo fazer um patch de contato, da lista de contato, não consigo fazer um patch da lista de endereço. Se eu precisar editar um endereço ou precisar editar um contato, eu preciso editar isso via sub-recurso. Se eu precisar deletar, eu preciso deletar via sub-recurso.

Sabe? documento, a mesma coisa, ou seja, eu tenho que deletar via subrecurso, não existe mais aquela opção de grande payload de patch, eu simplesmente suprimia a lista de contatos, a lista lá em si, e eu perco essa informação. E o outro é que, como o outro problema que acontecia antes, na solução, é que os sistemas ainda tinham uma cópia dos dados locais. Aí eu, como eu não confiava, o que eles faziam? Eles pegavam sempre os dados locais e mandavam tudo de uma vez só para a persa.

Só que o Auto Act Loans não salva dados de peça, Proposal não salva dados de peça, agora a parte de FinOps, que toda a parte de Service em Loans ali não salva mais dados de peça. Teoricamente, Preston está sendo a fonte da verdade desse sistema, inclusive para benefícios, não é consignado. Então, quando a gente vai de edições, a gente só consegue fazer edições atômicas, a gente não consegue mais fazer sobrescrita completa, porque não existe nem mais put.

Na V2. Então eu acho que pode acontecer, eu acho que não é impossível, mas eu acho que o cenário está muito mais controlado em relação ao cenário anterior da V1, sabe?

Finge. Fora que a gente vai controlar também os ID's, os usuários que vão fazer isso aí, né?

Então, a princípio, eu imagino o Long Product e o Proposal lá. São os sistemas da arquitetura nova que eu acho que fazem alterações em person. Acho que não tem outros além desses. Não, eu acho que é isso. Eles editam diretamente pra isso mesmo.

Inclusive, falando sobre esse assunto, quando me trouxeram esse problema aí dos endpoints do put e do patch Eu tava olhando lá a regra... que Person bloqueia uma edição, e se eu não me engano, hoje ele não está bloqueando se alguém tentar alterar um dado na V2 com um token de Internal Client.

A gente pode confirmar, mas do jeito que eu olhei ali, parece que tá desativada essa improdução, como se tivesse liberada, que ninguém tentou fazer. Mas aí vale confirmar. Posso testar aqui também. É?

É, porque tem lá uma config e tal pra habilitar ou não E quando eu tava analisando, parecia que tava aberto

Mas aí como a gente já vai mexer nisso agora, né, por exemplo, eu vou explicitamente falar quais são os sistemas que podem ou não alterar, aí acho que já dá pra entender. Dá pra repassar, pra ver como é que tá essa regrinha.

Tá, beleza. Beleza, pode ser. Não sei se a gente chegou até o final com um bloqueio. Talvez alguma coisa inconsignada deve ter impedido a gente de avançar completamente. Mas como esteja, ele sempre está bloqueando?

E bloqueia? Esteja bloqueia, certeza. E aí se desencoraja as pessoas a fazer esse encorote.

Muito bem. Muito bem.

Tá, mas vamos revisitar, tá? Eu vou falar com o Renato pra ver na percepção dele onde que precisa... onde que precisa ir ajeitar, né, pra gente começar a usar a V2 ali, fazer um plano. Eu acho que vai simplificar bastante a forma como a gente está lidando com o PSP, inclusive em home-match.

Já tem um plano fechado sobre home? Aquela questão do... vai ser progressivo, né? vai ser Big Bank. Ah, vai ser tudo jovens. É, só que não, mais ou menos, tá? É tudo, mas não é tudo, tá? Primeira etapa, o pessoal vai fazer a parte de análise de crédito, o primeiro começo profunido, tá? E aí, isso vai servir tanto pra esteira atual, quanto pra esteira, pra esteira...

nova. E aí a gente vai substituir essa parte da esteira. A gente vai chegar no Kamunda. Então essa parte vai funcionar para as duas esteiras. A partir do momento que eu avanço nessa etapa, eu entro na parte que tem o Kamunda, que aí é várias tarefas que vai colocar, coletor de documentos e tudo mais.

Isso aí a gente vai em Big Bang. até o momento que a gente entrar na assinatura do contrato. Quando a gente entrar na assinatura do contrato, a gente continua usando a esteira antiga ainda. Então tudo que toca o minutador em diante, continua manual e do jeito que tá. Esse minutador ele só é usado a partir do contrato?

a partir do contrato.

Mas tem alguma coisa diferente de imóvel a partir do contrato ou é padrão, é só contrato, pagamento e é isso? Não, cara, é bem mais complexo porque existe dezenas de variações que o minutador faz, né? Porque assim, se o imóvel é do estado XPTO, precisa obrigatoriamente ter uma cláusula X, se tem tais condições ali assim, se o imóvel, por exemplo...

Tem uma disputa de herança, tem que ter uma cláusula específica no contrato, então tem um monte de cláusulas adicionais que o notador vai gerenciando e vai ser gerenciado manualmente ali, sabe? Tem isso. O contrato é assinado via Oxxo. não é via click sign, e o contrato também é assinado com certificado digital, o ICPF, então o proprietário do imóvel precisa tirar o ICPF para poder assinar o contrato.

Aí tem toda a parte de desembolso, aí a Oxo revisa o contrato, a Oxo é obrigada a revisar o contrato antes, aí a Oxo é que faz a liberação, agora pode coletar a assinatura do cliente. Então tem um fluxo ali, cara, que é bem nebuloso, manual, né, que...

Pós-assentamento do contrato que... Se a gente fosse fazer agora, o time de contra não tem capacidade para fazer isso.

Mas a ideia no futuro é que Contracts vai trabalhar com esse provedor de assinatura, vai gerar o contrato, vai fazer toda essa gestão Sim, a ideia é mover para a ClickSign, o problema é que tem que negociar com a Ops Ah, tá Ah, entendi. Mas no... Nem começaram a conversa sobre isso ainda. Essa OXXO, a gente poderia usar ela para os contratos de auto?

Não, ela é exclusivamente para home acting.

a parceria que eu já poderia mas é uma questão de negociação comercial ali hoje e não fiquei pensando se para home Às vezes ao invés de vamos migrar para ClipSign, se a gente migrasse para outro provedor justamente para ter uma redundância, tipo a DocSign que no passado eu acho que o pessoal...

Começou a ter uma implementação híbrida, né? Era pra ter os dois A gente vai começar isso no próximo ano, tá? Tá bom Vai começar a ter uma redundância... é um projeto de redundância com a DocSign. Boa. Já o Maçã já deu uma validada já com a área de funding, né, parte do contrato com o Sérgio também e tá todo mundo a favor de ter uma...

uma redundância para a DockSign, para essa natura de contrato.

Então vai sair em algum momento. Está previsto.

Beleza. Cara, eu vou precisar sair, vou ter que almoçar. Ah, beleza. Fechou. Valeu. Até mais.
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
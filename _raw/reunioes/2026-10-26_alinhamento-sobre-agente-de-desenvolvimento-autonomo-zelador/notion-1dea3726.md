Here is the result of "fetch" for the Page with URL https://app.notion.com/p/405ed3be185b8059b28bd5441dea3726 as of 2026-10-26T17:53:47.732Z:
<page url="https://app.notion.com/p/405ed3be185b8059b28bd5441dea3726">
<ancestor-path></ancestor-path>
<properties>
{"title":"<b>Alinhamento sobre Agente de Desenvolvimento Autônomo (Zelador)</b>"}
</properties>
<content>
<p>
### Tarefas

- [ ] Mandar o link do GitHub do fluxo para revisão [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80379ee5e782cff5b902]
- [ ] Passar links de informação ao final da reunião [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80fb8ec1d8b0d795de00]
- [ ] Solicitar acesso ao Redshift para o time de network/data (via VPN/B2Seguro) [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8072917fd3070708c5b0][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8056a09bec5787cae5c3]
- [ ] Conversar com a Foundation para apagar backups de estruturas sensíveis que ficaram em stage [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80a29f51de53171d32fd]
- [ ] Dar acesso ao Figma para o zelador [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8076ba9bdd0029410579]
- [ ] Pensar em como renomear o projeto ("harness" → nome mais adequado) e escrever artigo sobre o uso da ferramenta na Creditas [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b803bb725e3733fa6767b][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80e2a860cd4380729e79]

### Progresso

- <b>Fluxo do agente (Zelador):</b> Foi apresentado um fluxo de desenvolvimento autônomo funcionando — considerado "inimaginável seis meses atrás" [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8063bd17f17e0a6d68fb]
  - O zelador já faz o loop de flag, loop de PR e loop de experimento [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b801f80faffb6bae3626a]
  - Já possui guard rails para evitar comportamentos indesejados do agente (ex.: apagar código de produção) [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80e5aac1fd0ebe296c85][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80c38c43e13e001060d6]
  - Já envia métricas ao Datadog para monitoramento de custo do agente [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b803a946ecfe205f8c2dc]
- <b>Arquitetura:</b> Recomendação de partir do mesmo repositório do zelador, aproveitando GitHub App, autenticação e mecânica já existentes — evitando duplicação de infraestrutura [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b809ba0dbf2676fea94b0][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80d5bcedd962aba55bcf]
- <b>Discovery e hipóteses:</b> Identificado como a única etapa que ainda falta no zelador para completar o fluxo proposto [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8089911de1492a0df156]
- <b>Nomenclatura:</b> Discussão sobre abandonar o nome "harness" para o plugin, pois o termo já tem significado consolidado no mercado (ex.: OpenEnd, Cloud Code) [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80e2a860cd4380729e79][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80369dd6e21bd3134dd7]
- <b>Limitações de acesso atuais:</b> Zelador ainda não acessa Redshift, Figma nem Jira [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8072917fd3070708c5b0][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80899273ead27b1c6a3b][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8076ba9bdd0029410579]

### Bloqueios

- <b>Dados sensíveis em stage:</b> Informações sensíveis foram colocadas em ambiente de stage, acessível a qualquer dev; não há processo simples de apagar (sistema não apaga dados, apenas dificulta acesso) [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8015a55cc70c08385c36][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b800683c1e0f58a321f52][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80a29f51de53171d32fd]
- <b>Acesso ao Redshift:</b> Requer solicitação especial pois está dentro da VPN/B2Seguro — acessar de fora da rede da Creditas (ex.: GitHub Actions) exige autorização de múltiplas áreas [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b8056a09bec5787cae5c3][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80d8949ce58b14fc204b]
- <b>Merge de PR:</b> O agente não pode fazer merge autonomamente — precisa de revisão humana antes [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80b3ab73fffc79d07e70]
- <b>Complexidade de integração inicial:</b> Recomendação de começar sem Redshift e sem Jira para reduzir dependências e validar o fluxo principal primeiro [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80c7adc3d8c846d39777][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b806bb463c7e54b8bd482][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80b2a709f228ab36ec9f]
- <b>Gargalo humano com IA:</b> Discussão sobre estudo da Anthropic — humanos não conseguem absorver o volume de conhecimento gerado pela IA, especialmente profissionais menos experientes [^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b80c0a66bd26d04a95661][^https://app.notion.com/p/405ed3be185b807c99eedbce4c5d139d#405ed3be185b805abebaf6b92a78f699]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

E é isso, valeu.

Agora é 4, sim. Ele estava a 5. É uma alterada aí. Estava o horário nível 1.

Beleza, se chegou a ver ali onde parou aquela hora, ah tá, você vai dar... continuar novamente, né?

E aquela eu não vejo continuar, tá? Não sei se você tem outra tela, né?

Não, eu só estou vendo uma tela parada.

Olha, qual é o nome da opção? Esse mesmo é o nome da opção.

ele vai aprovar a hipótese e aí vai fazer o que? não entendi direito aí ele vai começar a codificar agora

Ai, tá pinjeiro.

Não, não estou vendo. Mas tudo bem. Você pode sair com a entrada de púlpita.

Eu vi que você colocou em estejo, mas uma vez que estes negócios estão em estejo, você não consegue mais remover ele de lá.

Não, é que assim, tem que assim, migrar, você migra, apagar é outra história, é isso que eu falo.

Já estava me esquecendo... Já tinha me ocupeado todo o dia.

É, sim, a questão é que você tá em stage e qualquer dev tem acesso, tá? Qualquer dev consegue lá acessar os dados, acessar as informações.

Isso já deveria ter sido feito desde os olhos diretos.

Isso, isso, porque de certa forma tem a informação sensível, que vai ficar ali, né, varredoura, né, acha, né?

Nosso sistema não tem um modelo de apagar completamente, a gente nunca apaga nada. Nosso mecanismo de segurança.

A gente dificulta o acesso. Não apaga.

Não, sim. Mas você manda pagar ali mesmo. Mas os backups já rolaram, já deu. Sabe, os processos de backup já rolaram, são automáticos. É isso que eu digo, sabe.

Isso, isso. Não, eu acho que vale só de ser atento depois, sabe? É, assim, vale só de ser atento depois aí, tá? Pra pagar, pra... Falar com a Foundation pra pagar backup dessas estruturas, sabe? Tem como apagar, tá? Mas é trabalhoso, ou seja, vai ter que garantir só que a gente tá amarrando todas as pontas, né? Não é um processo que a gente faz normalmente, é apagar dados, tá?

É, eu tô vendo eu não terminava o título, então...

E é isso, gente. Obrigado e até o próximo vídeo.

É, tá... Funciona! É, funciona!

Não, não, tá funcionando, assim, cara, o que você fez aí é um negócio inimaginável até seis meses atrás, sabe?

Dá pra limpar a produção? Não, não dá pra limpar a produção, precisa de barulho e enfinamento, mas assim, é baixa de coisa, né?

Uhum.

Então, vamos dar um muito bom maxi acidente.

Tem um artigo que eu mandei, lá no canal de Inteligência Artificial, acho que eu mandei um artigo no final de semana, é um artigo, é uma matéria, sobre um estudo que estão fazendo que a Antropic está chegando à conclusão de que o gargalo humano está...

É o maior desafio agora, porque a gente tem, o ser humano tem limitação cognitiva. qualquer um. Ele não consegue absorver tanto conhecimento em tão pouco tempo. Então, isso está sobrecarregando, de certa forma, os humanos com uma porrada de informação de que, antes de a gente escrever um documento, pegar um exemplo de um discóprito ou monográfico, a gente levava várias semanas para escrever um documento.

Quando você chegava no final de várias interações de documento, o documento no final era o menos relevante. O mais importante era tudo o que você escreveu e foi absorvendo e aprendendo no caminho. Hoje em dia, aquele documento se escreve em uma hora, e você lê aquele documento mesmo que seja em duas horas.

Você não absorve aquele conhecimento. Você vai para uma reunião com um conhecimento muito vago sobre o problema. Você não consegue se aprofundar no problema. E isso está acontecendo com bastante frequência em várias áreas da acredita. A gente consegue gerar muito texto, muita informação, mas a gente não tem capacidade de absorver isso, a gente como ser humano.

Sim, sim, de fato. O ponto é que se você tem uma certa sinuridade e você consegue conduzir e estruturar isso aí, é uma coisa. Quando você pega uma pessoa mais júnior, mais intermediária, sem contexto, sem vivência, sabe, de um monte de coisa... Cara, não é uma frase alheia, não é um parágrafo de 10 linhas que vai fazer com que a pessoa entenda o que significa, né?

Daqui a duas semanas, ela não sabe nem o que ela leu ou liu naquele ponto. Ela já esqueceu, porque ela não gerou a ficção de aprendizado. Então, é complexo de...

Até!

É, a gente tem bastante guarda-rails aí, tá? Você pode tentar, tem bastante besteira aí que... É assim, se você quebrar, cara, se você quebrar alguma coisa em produção, cara, o culpado não foi você, tá? O culpado foi a gente que errou alguma coisa no guarda-rails.

O mais importante é pegar o buraco e saber resolver depois, pegar o buraco e não saber que ele quebrou. Só descobrir depois. Pum bop. Esse que é o maior clipe.

Aham, já vou fazer isso, tá? Beleza.

querendo ter polêmica oficial, né? inclusive, cara, eu tô querendo eu tô querendo matar esse nome de harness, tá?

Não, eu quero matar esse nome de Harkness porque eu quero escrever um artigo sobre como a gente está usando Yada que está creditive, né? E se eu falar que a gente tá criando o Harness ali, a gente vai virar piada na internet, porque o que a gente tá fazendo não é o Harness, né? Cara, isso ali é um plug-in, né? Isso não é o Harness. O open-end é o Harness.

O Cloud Code é um harness, ou seja, é compatível, poxa, assim, a gente tá vendo aí. A gente tá olhando para o time de hardware um monte de coisa aleatória, que é um plugin, e é um plugin muito bem estruturado, com um monte de bot de array, um monte de informação, mas é um plugin.

Então... Tô pensando como é que eu vou fazer isso aí

É. Aí ele me mandou um tempo atrás um artigo, né, falando assim, não, que tinha uma pessoa lá que falou que um plug-in também pode ser considerado hardware, né. Aí eu falei para o Daniel, olha, na teoria você pode até chamar de Harnes, até pode ser considerado Harnes, só que...

se eu divulgar para o mercado e eu tiver que mandar o link do artigo da pessoa explicando porque eu também chamo de harness, pra mim a comunicação é errada porque eu falei pra ele, o que conta na comunicação é essência comum O que contra a comunicação é muito comum, não adianta você inventar um nome ali que ninguém entende. Pode estar certo em alguns cenários, mas se a grande massa das pessoas não entende, você vai ficar brigando contra a onda. Então, aí fica ruim.

Dá o meu apago, você me manda ali o link, o flag do link também, e aí, isso, me manda o link do GitHub, e aí eu dou uma olhada ali, tá? O que que eu posso adiantar aqui? Ah, mas... Assim, ele tem muita etapa ainda manual, para a gente colocar isso de forma autônoma no GitHub, tá, em si. O que é que eu... a gente vai precisar ajustar várias coisas no fluxo aqui, né, para ele funcionar de forma um pouco mais autônoma, né. Que a gente consiga usar, pelo menos, as flags do GitHub, né, alguns parâmetros do GitHub, para poder iniciar e avançar, tá.

E aí, eu vou precisar...

Esse negócio vai ficar meio complexo, precisa montar uma arquitetura mesmo ali no GitHub inicial para isso funcionar. Eu acho que dificilmente você vai conseguir fazer com o Cloud aqui por causa das limitações de acesso que você vai ter e até de outros conhecimentos de como é que as coisas funcionam,

O cloud não vai ter acesso pra você conseguir resolver, sabe? E o outro ponto é... Eu acho que não vale a pena eu criar um fluxo separado do agente, do zelador, para fazê-lo a partir do desenvolvimento. porque a parte que tem aqui o desenvolvimento, ou seja, que ele começou a fazer o PR aqui pra você, no caso, esse ponto que você chamou de loop de flag, loop de PR e loop de experimento aí, tudo isso aí é o que o zoologista já faz, tá?

ele faz o handoff para o zelador. Por que não vale a pena eu criar um duplicado? Porque o zelador já tem uma série de guard rails para evitar o agente tentar... tentar ganhar acesso para burlar algumas coisas, como por exemplo, o agente pode estar implementando uma feature aqui, e o agente pode entrar no loop maluco lá, que ele fala o seguinte, olha, a melhor forma de resolver o problema é apagar o código que me dá o problema

sabe? e assim, isso acontece com baixa frequência, tá? então por isso que a gente tem algum par de reios ali, tá? e aí já os PR faz todo o processo ali, tá? o que falta ali pro zenador fazer o que o seu fluxo aqui tá fazendo, tá? pra mim falta só a parte do discovery

e das hipóteses ali, todo o resto ali, gerenciamente de abertura, abertura... A FLAG é uma etapa dentro do próprio fluxo de desenvolvimento, né? Eu não precisaria... é uma etapa pequenininha, vocês sabem, mas sim, tá?

Isso, eu também não tenho acesso ao Redshift, o Redshift também não tem acesso lá, precisa dar um jeito de liberar acesso.

Isso, ele analisa a Datadog e até o próprio fluxo inteiro do zelador, inclusive ele já manda um monte de crimérico para o Datadog de monitoramento de custo do agente. Então a gente já tem rastreadibilidade de tudo.

O ponto é que a gente vai usar o mesmo repositório.

Isso, mesmo na falta de corpos, porque assim, já tem toda a mecânica ali funcionando nele, sabe? E a questão, por exemplo, do bedrock de acessar, ele está exclusivamente para aquele repositório. Então, tem o GitHub app, tem a autenticação, tem tudo pronto ali dentro, sabe? O ponto é que, assim, o esforço que você vai ter que criar é muito menor se você for partir dali. Por quê? Porque você só vai ter que criar o agente, né? E aí é o que acontece.

O seu próprio Cloud Code aí, que você estiver trabalhando aí, dentro das instruções, ele vai ler a arquitetura, ele vai ler já a arquitetura do projeto E você fala para ele o seguinte, tipo, cara, eu quero um agente que faça análise de hipótese do Datadog para gerar essa hipótese aqui, você vai construir, e do Redshift, e aí ele já vai construir essa etapa do fluxo dentro de todos os padrões que a gente já tem ali já.

Ele já vai seguir, tá? Vai reduzir bastante do processo que você vai seguir, tá?

Isso, o ponto é que aí você vai reinventar e duplicar um monte de infraestrutura, sabe? E aí é o que complica bastante no dia a dia.

Não, você tem acesso direto, a única coisa que você não vai conseguir fazer é fazer merge do PR, ou seja, vou revisar o PR antes de mandar para a máquina, só isso. Só pra garantir, olha, putz, esse parry que você fez aqui vai quebrar o fluxo zelador, por exemplo, sabe? Ah, esse parry aqui não quebra, manda pra mim.

Isso, o ponto é... vamos voltar o nome do zelador, tá? O zelador foi um nome que o Zé ajudou naquele momento e eu falei várias vezes. Para o nome do projeto, não é zerador, ele é um agente de desenvolvimento autônomo.

Ele está sendo promovido?

Ou ele está fazendo estágio em produto.

Uhum.

E é isso aí.

É isso aí.

Já, já tem. Já tem, já.

Não, o velador não acessa hoje ainda, tá?

Eu não incluiria, assim, se você quiser reduzir algumas questões de desculpa, tá? Por exemplo assim, o que eu faria, tá? Eu começaria, por exemplo, sem o HeadShift inicialmente, se você conseguir, e sem o Giga. Você pega assim, pega uma import... Tchau.

É, porque é uma integração a mais e você vai ter que pedir acesso para o time de network, o time de data, você vai ter que envolver várias áreas, porque, hã? É, não, não. É que hoje, por exemplo, o acesso ao Redshift é dentro da VPN, dentro do B2Seguro, né? Aí agora você está tendo que fazer o seguinte, olha, eu quero acesso ao Redshift de fora da rede de acreditas. Eu vou acessar lá do GitHub, lá em outra infraestrutura.

Então você vai ter que pedir autorização, né?

Isso, então, é a atualização, mas eu acho que vale a conversa, o Datadog já tem acesso. Então, o Datadog, todos os gemetics ali, tá? Então você faz um fluxo ali, porque assim, todo o resto, independente se você tem acesso ao Jira ou não, o importante é o fluxo inteiro.

Você não está checando se ele tem um Jira ou não, é uma etapa muito pequenininha do fluxo ali, que é verificar se já existe alguma coisa ou não. A médica do headshift é só um complemento para ele gerar, mas assim, o fluxo é ele gerar hipóteses, gerar os PRs, gerar aprovação, fazer todo o fluxo de flex, esse é o fluxo mais importante, o resto depois é refinamento no fluxo.

Aí a gente dá acesso, aí a gente dá o fio.

É, não, essa é a limitação ainda, que a gente tem que dar acesso ao Figma pro zelador, né? Ele não tem acesso, né?

É, é o que limita aqui nas estruturas, é acessar as diferentes MCPs que a gente tem.

Eu também acho, cara, eu começaria, cara, tarefa, quanto mais simples, melhor, sabe? Porque o que você precisa avaliar no começo, cara, é fluxo, não é feat de grande. Agora, você vai aumentando a complexidade à medida que você vai ganhando confiança no workflow inteiro, né?

Fecham as palmas.

Isso, depois me passa o link.

Fechou então, eu vou te passar alguns links de informação ali, tá? Valeu!
</p>
</content>
</page>
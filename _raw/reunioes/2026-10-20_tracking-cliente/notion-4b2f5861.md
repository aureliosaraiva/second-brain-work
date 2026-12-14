Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3ffed3be185b81768b75cc174b2f5861 as of 2026-10-20T13:06:03.106Z:
<page url="https://app.notion.com/p/3ffed3be185b81768b75cc174b2f5861">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55" title="Tracking cliente ‣"/>
</ancestor-path>
<properties>
{"title":"Tracking cliente"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Compartilhar material de mapeamento sobre desvaziamento da SCD [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80f39a26fbe0f5c1e744]
	- [ ] Enviar desenho de arquitetura com ajustes propostos (Kafka como camada central) [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80b39e74e3d0085bf674][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80fb9be1ef70dd2197a5]
	- [ ] Revisar questão de autenticação por telefone no WhatsApp [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80659bc5f368da09813a][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80a6be35d0fb6020f193]
	- [ ] Envolver equipe na parte de autenticação [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80a6be35d0fb6020f193]
	### Progresso
	- **Migração de serviços**: Discussão sobre migração que permitirá desligar parte do sistema [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80d4a58fd4c3c80adfae][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809a9aace2ffb6cdd6f5]
	- **Mapeamento da SCD**: Iniciado mapeamento do que existe na SCD para identificar oportunidades de simplificação [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80eba4e7e8afb03a0576][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80f39a26fbe0f5c1e744]
	- **Proposta de arquitetura**: Ajustes no desenho de arquitetura foram compartilhados, substituindo Segment por Kafka como agregador central de eventos [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80b39e74e3d0085bf674][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b806192f4e9142b9f9902][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b805ca294c840c5bffd78]
	- **ConsenSys**: Time de Acquisition está tocando o projeto, cobrindo canal de comunicação e opt-in [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80c89b6fdafef4c5ad2d]
	### Bloqueios
	- **Dependência de vendors**: Preocupação com vendor lock-in, especialmente Databricks e Twilio, onde dados ficam presos em sistemas fechados [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809693b3d10545061817][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8051b39bf8b9e2440c06][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b803da9a1e6502ace9052]
	- **Complexidade da SCD**: Conta SCD não pode ser totalmente integrada à FinTech devido à rede RTI (VPN direta com Banco Central) usada pelo iGuard e Banquinho [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8045b49cdce664f6c0fa][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80178a03c0a5c6be97eb][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809f8611eac5b2f0c84c]
	- **Problemas analíticos**: Muitas aplicações misturadas na SCD que não deveriam estar lá, dificultando cruzamento de dados [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80eba4e7e8afb03a0576][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809e9449cceabebafc94]
	- **Falta de conhecimento dos times**: Kafka é estável, mas times têm dificuldade com monitoramento e consumo de tópicos [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80e49583ee2a9717cd16][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809ebc5af27c07f3638f][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80349b81f14b458ec243]
	- **Equipe de autenticação sobrecarregada**: Time está atolado e não consegue avançar em questões prioritárias [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80a6be35d0fb6020f193][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8013af1ed40ffe53a36f]
	- **Limitações de canal**: WhatsApp continuará necessário para originação e pós-originação, aplicativo mobile sozinho não atende todo o volume [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8019a496d3927015c972][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8021b9e7d34993571a34][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b807cb065ef24d1c6c121]
	- **Identificação por telefone**: Sistema atual de identificação de conversa por telefone tem muitas falhas [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80659bc5f368da09813a]
	### Decisões de Arquitetura
	- **Kafka como protagonista**: Adotar Kafka como tecnologia central para timeline de cliente e log de eventos, substituindo Segment como agregador [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b806192f4e9142b9f9902][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80049916fa52bd30742a][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b805ca294c840c5bffd78]
	- **Segment mantido para frontend**: Segment continua para captura de eventos comportamentais de frontend e mobile [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80049916fa52bd30742a]
	- **Priorizar AWS sobre vendors**: Preferência por soluções AWS em vez de fornecedores especializados para evitar lock-in [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b803da9a1e6502ace9052]
	- **Esvaziar SCD**: Estratégia de manter apenas processos críticos na SCD e migrar demais serviços para outros ambientes [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809f8611eac5b2f0c84c][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b809e9449cceabebafc94][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80969ab1dd80becf38f4]
	- **Melhorar UX do chat**: Focar em elementos visuais dinâmicos (calendários, campos) tanto no WhatsApp quanto no mobile, não apenas texto [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b807cb065ef24d1c6c121][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b802caa2cf232aca67b1a][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b805b8a13df71746e631a][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80abbdb5d88b4a5c1553]
	### Contexto Técnico
	- **Tecnologias de hype**: Discussão sobre empresas usando tecnologias não comprovadas que geram ruído nas discussões [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8074a338fc3aa97ccb7a][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b807a86bad6d2be07c959]
	- **Kafka vs alternativas**: Netflix e outros grandes players usam Kafka extensivamente; tecnologia extremamente confiável com quase zero problemas operacionais [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b8094baa7f5b5420c7f81][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80afb1e8d1cb17cddffe][^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80e49583ee2a9717cd16]
	- **Interaction service**: Questionamento se deve ser um serviço separado ou composição de múltiplos lugares para evitar duplicação de contexto [^https://app.notion.com/p/3ffed3be185b8137a6adfb23271f4a55#3ffed3be185b80d9b9b5f08875d54842]
<empty-block/>
	<empty-block/>
<empty-block/>
	Ok, tchau! Beleza?
	Vou começar a mandar frases motivacionais lá na anotação do comitê. Já coloquei uma frase hoje lá, pra gente ler no comitê do Ricardo. que é falta de planejamento, não é inovação.
	É, aí vai virar secretário pessoal.
	É... É... Me dá chorada aí já...
	Mas, migrou pelo menos?
	Ah, soltei o barulho.
	Mas deixa eu pegar a linha de serviço aqui, então. Essa migração aí vai permitir a gente ir levar o Dexter ou é só uma migração aleatória?
	Assim já dá para desligar uma boa parte do sistema.
	Cada vez que você adiciona uma pessoa, você aumenta a complexidade.
	basicamente, mas assim, o problema é que são empresas que estão usando muita tecnologia que são de hype, que não se provou no tempo, ou se ela é eficiente. Sabe? E isso aí é que tá atrapalhando, tá gerando ruído nas discussões. Sabe? Então, assim...
	Eu acho que o que a gente tem de tecnologia aqui atende perfeitamente o que a gente precisa fazer, sabe? Pra conseguir... Pode ser que daqui a dois anos o negócio mude completamente. Mas assim, hoje a gente não tem muitas soluções alternativas no mercado que se provaram que realmente faz sentido.
	Nem aquele torre, supondo que esse torre fique pronto mês que vem. Cara, qual é o use case de melhor de registro que vai ter? Cara, não vai... não tem. Né?
	É, o ConsenSys ali, que é o time de Acquisition, tá tocando, mas é desculpa de Communication, né? A única coisa que ele não tem é preferência de horário, né? mas toda a parte de canal, de comunicação, opt-in, tudo lá.
	Isso, eu coloquei só um comentário sobre esse Interaction, que eu acho que ele não é um serviço, porque no final é uma composição de múltiplo lugar, porque se eu for criar um serviço para armazenar isso, eu estou duplicando todo o contexto, essa base de dados para chegar até a era de bytes com facilidade.
	É, eu mandei também um desenho lá, também, de manchas para polchas aí, em cima desse desenho, tá? Movendo, inclusive, o cécnico como fonte, na verdade, e não como injeção, né? É.
	O meu desenho é igual o seu, mas eu fiz só uma alteração ali, basicamente só substituindo... deixa eu ver se eu consigo abrir aqui...
	Galera, o pessoal não pensa mais na hora, seria a não falar, tá gente? Mas assim, ó, rapidinho aqui, eu só fiz um pequeno ajuste aqui no teu desenho, tá? Porque eu acho que, é claro, tem a parte de gestão aqui, que acabou ficando fora aqui, tá? Mas...
	Eu queria só tirar o SEG como camada central, de agregador de eventos, e trazer o Kafka como um ponto central aí para a gente que tem a timeline, em termos de tecnologia para prover o log de tudo que aconteceu do cliente, o Kafka hoje é a tecnologia de mercado para isso.
	Ele não é a tecnologia para a gente capturar eventos de frontend, de mobile, isso aí eu ainda tenho um segment, que é a questão comportamental, mas quando a gente está falando de construir uma timeline do cliente, capturar isso, a gente está falando de usar o Kafka como meio de transporte dos tópicos organizados para isso.
	Então, eu acho que é mais para a gente trazer o Kafka como protagonista aqui no processo, e começar a tirar o segment aí do processo, que eu acho que vai funcionar melhor.
	Sim. Sim, sim. Não, cara. A Kafka, cara, a gente tá falando que todo o ecossistema do Netflix, por exemplo, rola em cima do Kafka, cara. Olha a quantidade de extreme que esse negócio funciona. Praticamente ninguém é otário, tá? E segment é uma ferramenta que a gente usa hoje.
	Mas me parece que é uma ferramenta que tem de a gente substituir, a gente já tem feito isso algumas vezes. Ou seja, daqui a dois anos vai aparecer outra solução melhor de a gente substituir o Segment. Então, a chance de a gente sair do Segment e trocar por uma ferramenta é alta em relação ao Kafka, que a probabilidade de a gente sair do Kafka e ir para uma solução é quase zero, sabe?
	E aí, trazendo esse ponto também de vendor, a gente tem a Databricks, eu também descartaria a Databricks pra gente fazer qualquer tipo de coisa. Porque me parece que a Databricks funciona, mas eu não sei se eu apostaria a memória e todo o processo disso aí em uma Databricks, eu tentaria construir alguma coisa de casa de armazenamento próprio, ou se a Databricks consegue exportar 100% de toda a memória.
	de uma forma que a gente não fique dependente deles, né? Porque é o que acontece com a Tuíli. Na Tuíli tem uma gente core ali, de memory, né? Só que, cara, fechado é o sistema deles. Eu construí lá, já era. Então acho que a gente só tem que pensar nessa questão de um vento loquinho aqui, né?
	Eu prefiro me amarrar a AWS do que me amarrar a uma empresa de fornecedores.
	Eu diria que a gente tem que trabalhar os times, tá, na lua, assim, olha, de todo o tempo que a gente usou o Kafka aqui, a quantidade de vezes que o Kafka saiu do ar ou teve algum problema relacionado ao Kafka, eu diria que foi quase zero, sabe, é muito difícil o Kafka dar problema no ecossistema, quando é um problema assim, ah, a fila parou, ou deu algum erro aí, todas as vezes é a aplicação que não tem monitoramento, ou não está
	o uso do tópico não está consumindo, ou seja, trava o processo que lê o tópico e ele meio que enfileira tudo lá, sabe? Então, eu acho que talvez a gente tenha que trabalhar os times, né? Ou criar alguma camada em termos de... mais padronizada para as nossas aplicações para consumir e lidar com o Kafka no dia-a-dia, né?
	Mas a tecnologia não é o problema, acho que aqui é os times com falta de conhecimento.
	Eu entendo que a gente precisa trabalhar esses pontos aí, mas pra mim, por mais que a gente estimule o processo dentro do aplicativo, vou tentar. Isso é um percentual muito baixo ainda do volume, mesmo que a gente estimule... Cara, torre dinheiro pra estimular a pessoa a entrar. Ainda assim, o volume que vai entrar aí é baixo, porque a gente tá falando que...
	A gente tem um grande público que é pessoas que estão contratando, que é tudo via jornada, né? Ou eu corto toda a parte de contratação fora e eu desviando. Agora, toda a contratação de qualquer tipo de empréstimo vai ser via aplicativo. E isso não me parece um cenário que vai acontecer, sabe?
	Então, ou seja... É, eu não vou conseguir fugir do WhatsApp, sabe, eu posso melhorar o app pra questão de botinho de pós-originação, mas eu não consigo melhorar ele com a parte de originação. E nem mesmo a parte de pós-originação força o cliente a entrar no aplicativo só pra pedir um boleto.
	É meio foda também, né? Mas eu acho que é o seguinte, o ponto é que a questão de elementos visuais na interface, tanto no mobile quanto no WhatsApp, ambos suportam elementos visuais para a gente conseguir deixar a integração um pouco mais dinâmica, que não seja só texto chato de digitar.
	E o ponto aqui é, como é que a gente faz para ter um motor de construção de I.A. dentro do chat, tanto para mobile, quanto para WhatsApp, para criar os elementos dinâmicos durante a conversa, sabe? E não só devolver texto. Eu acho que é aí que a gente deveria focar em evoluir, sabe?
	Obrigado.
	É, e assim, cara, a minha coisa, a Iná vai perguntar pra ela, cara, qual é a data do vestimento que eu coloco pro seu boleto? Eu não preciso interagir só com o texto, eu posso mostrar um campinho lá, assim, pra ela digitar a data com um calendáriozinho pra facilitar pra ela, sabe?
	E eu acho que a gente não tá explorando esses elementos aí, sabe? E esses elementos dá pra ser usado tanto no Whatsapp quanto na web, claro, cada um com as suas limitações, né?
	Eu coloquei esse trechinho sobrensaí ali na mensagem, que é a gente que está identificando a conversa pelo telefone. e a conversa para o telefone tem vários furos, é muito furo
	Eu tentaria ver isso aí, assim, que a gente tem que envolver os alunos. Eu acho que essa parte da autenticação, os alunos têm que estar muito dentro. O problema é que eu acho que os alunos estão atolados com algumas outras coisas lá. E não estão avançando.
	E, assim, tem um monte de coisa pendurada, né? Eu não sei o que a gente pode fazer para ajudar ele a despriorizar, para poder focar nas outras coisas.
	Que horas é?
	Eu não vou conseguir, mas eu pego outra descrição, tá?
	É, se deixar muito aberto, parece que a gente não sabe que a gente não vale doido.
	Ah, sim. Achei que você ia chorar de novo.
	Conhece? Conhece? Conhece?
	E eu comecei a fazer um mapeamento aqui do que que tem na SCD lá, tá? E assim, o problema que a gente tem analítico aí, é porque a gente tem um monte de aplicação misturada que não deveria estar na SCD, sabe? E aí a galera precisa cruzar a informação e as coisas não se...
	Cara, não consigo juntar isso, tá? A gente já chegou à conclusão que assim, a conta da SCD a gente vai costumar ter. Eu vou continuar precisando da segregação da SCD, tá? Eu não vou conseguir trazer isso pra Fintech. Não dá pra gente juntar 100%, tá? Por quê? Porque a gente, na SCD, a gente tem uma... tem um contrato lá com a rede RTI, tá?
	A rede RTM é uma VPN de conexão direta da AWS com o Banco Central. Ou seja, é um canal de comunicação extremamente crítico. Quem se comunica com essa aplicação? O iGuard e o Banquinho, para fazer a comunicação no Kadock e tudo mais.
	Também.
	E aí o que acontece, eu acho difícil a gente dizer que a gente vai trazer a SCD direto pra dentro, eu acho que a gente tem que esvaziar a WS10-CD. é deixar lá só o que é processo realmente crítico e assim, e a maioria de processos eu não preciso estar lá até mesmo, por exemplo, a gente falou a questão da polmelo cara, polmelo eu trafego via internet, eu não preciso estar nesse CD, sabe? porque é um fornecedor e a gente está atuando, obrigado
	Não, não, eu estou dando um exemplo. Por exemplo, que a gente conjuntou muito levar lá pra dentro também da construtora lá dentro, sabe? E aí a gente leva um serviço e começa a construir vários serviços lá dentro da SCD, e isso gera um problema analítico.
	Então, assim, eu acho que a gente tem que esvaziar a SCD, deixar o mínimo que a gente tem lá, e deixar lá. E tá tudo bem, ou seja, ninguém vai pegar o banco de dados do banquinho, né, e vai jogar no Databricks pra consumir os dados. Talvez eu não precise fazer isso.
	Talvez eu consiga deixar isso no ambiente mais apartado e isolado, porque no final do dia eu preciso de outros dados que estão nas outras aplicações.
	Mas os dados que estão no SCD estão no FinTech, tudo que eu tenho lá no SCD já está no FinTech, o ponto é saber e consultar os dados corretos.
	Tá, me coloca nesse...
	Porque antes dessa questão do contrato sair, eu já estava fazendo o mapeamento do desvaziamento da SCD, tá? Tenho, tenho sim. Eu vou pegar o material aqui e eu compartilho com você, tá? Do que que a gente consegue esvaziar de lá e simplificar, né?
	Obrigado.
</content>
</page>
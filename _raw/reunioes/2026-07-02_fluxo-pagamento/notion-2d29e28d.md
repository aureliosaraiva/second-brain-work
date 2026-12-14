Here is the result of "fetch" for the Page with URL https://app.notion.com/p/391ed3be185b812492b2d37f2d29e28d as of 2026-07-02T16:46:20.773Z:
<page url="https://app.notion.com/p/391ed3be185b812492b2d37f2d29e28d">
<ancestor-path>
<parent-page url="https://app.notion.com/p/391ed3be185b814a9524e176153e5664" title="Fluxo pagamento ‣"/>
</ancestor-path>
<properties>
{"title":"Fluxo pagamento"}
</properties>
<content>
<empty-block/>
	### Tarefas
	Não foram definidas tarefas específicas com prazos nesta reunião.
	### Progresso
	- **Automatização em andamento**: Está sendo desenvolvida uma automação para checagem e validações do processo de pagamento. Apenas o pagamento em si permanecerá manual por enquanto. [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b809fb260dd6d39d0d5a8]
	- **Impacto da automação**: A automação não mudará o processo diário atual, podendo apenas apresentar uma tela diferente para consulta de débitos. [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b800d98ccd310694b53c5]
	### Bloqueios
	- **Intermitência da Zapay**: A plataforma Zapay é extremamente intermitente. Estados como Minas Gerais às vezes não trazem informações de multas, exigindo que o time de liberação anexe os boletos manualmente. [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b808288bac795992ebe47]
	- **UFs restritivas**: Alguns estados bloqueiam a inclusão de gravame quando há débitos vencidos:
		- Minas Gerais bloqueia quando há dívida ativa [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b8064abfedac963bdd53c]
		- Rio Grande do Norte e Mato Grosso do Sul são restritivos [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b8000b9a2de2534fa47bc] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b8054af51f48500960a99]
		- Sergipe não tem vínculo com Zapay, então débitos não aparecem. O pagamento precisa ser feito via Banense (banco específico de Sergipe). [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b8064abfedac963bdd53c] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80c69d88ec63b53279a8]
	- **Validação de débitos repetidos**: Quando o cliente tem muitos débitos parecidos (mesmo tipo de multa, mesmo valor), é necessário confirmar no MDO pelo número da infração para não quitar débitos errados ou que estejam em recurso. [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b800ba1eed43307fe3821] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80c8b657e66f41a915f3]
	- **Débitos altos com erro de dados bancários**: Em casos com débitos muito altos (ex: R\$ 12 mil) e retorno de erro de dados bancários, é necessário aguardar o desembolso ocorrer e o cliente informar conta correta antes de pagar os débitos, para evitar prejuízo. [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b8028a9e8f629d7ee7025] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80ad90ddf1d000167574]
	### Processo atual documentado
	**Fluxo de trabalho**: [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b8030b8cafe9c011d96ee] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80229981fc3eaff16b34]
	1. Proposta cai na fila do "banquinho"
	2. Casos sem débitos ou sem Q pagam automaticamente
	3. Casos com débitos ou Q vão para processo manual
	4. Consultar débitos na Zapay usando a placa do veículo
	5. Se débitos não aparecem, verificar no Slack se é caso de boleto ou comunicar time de liberação/comercial
	6. Confirmar débitos no MDO quando necessário
	7. Fazer pagamento e informar valor na aba SCD (desconta do valor líquido) [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80949d66d05585ef7c71] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80d7a591f7defa92a3fb]
	8. Após pagamento, proposta vai para gravame pendente, depois desembolso, e finalmente operações pagas [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80bc891fffdc143a79fe] [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b800ea436e4e6bb777c20]
	**Sistemas e times envolvidos**:
	- Zapay: consulta de débitos veiculares
	- MDO: confirmação de multas específicas
	- Time de liberação: anexa boletos quando necessário [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b808288bac795992ebe47]
	- Time de comercial e formalização: validação de boletos e solicitação ao cliente [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b80d59ac9e9ba63a838c9]
	- Fundos: exigem que o veículo não tenha débitos anteriores [^https://www.notion.so/391ed3be185b814a9524e176153e5664#391ed3be185b800d98ccd310694b53c5]
<empty-block/>
	<empty-block/>
<empty-block/>
	tudo bom? Tudo bem, e você? Ah, vamos lá, aproveitar um tempo aqui pra te liberar aí, né? Eu precisava, é, a gente tá fazendo... para fazer checagem e outras desvalidações. A única coisa que vai ficar manual é o processo de realmente pagamento, por enquanto.
	tipo porque é pacota né, a gente tá falando com o dinheiro né, e eu precisava verificar exatamente qual que é o... Qual que é o processo hoje que você faz, assim, chegou um contrato, né? O que que você faz, assim, com o contrato, só pra gente entender, né?
	do contrato e onde que você verifica cada coisa, né? Como é que você sabe que chegou um contrato pra você fazer um débito, um pagamento, né? Boa, eu tô aqui no banquinho e milagrosamente eu tenho nenhuma proposta bem da minha proposta provavelmente em alguns segundos ela vai ficar mais totalizando aqui para a gente poder ver
	Perfomance fácil. Uhum. Só um minuto.
	Boa, esse aqui é o banquinho onde vem as propostas, aqui a maioria dessas propostas que estão aqui no início, por enquanto é tudo de benefícios, então a gente pode ignorar elas. Aqui eu sempre vou filtrar por... autoepto com a hélio e não tem um contrato, só quando a gente tá precisando parece que não não aparece. Vou ver se tem algum aqui de grau MP20 que tá parado por dentro.
	Só quero uma dúvida, essa automatização do processo dos têbitos, ela vai validar por onde? Por dentro do Tetral ou pelas APN?
	E eu sei da melhor fortaleza.
	Está com bastante classe em gravar pendente por conta da teimosinha, que a teimosinha fica retentando, né, se ele gravar, a cada 20 minutos. Tem bastante casa que ia demorar uma vida pra carregar.
	situação aí né aí aparece o contato por exemplo para você é que tá de vídeo né isso eu vou pegar um confronto aqui Peraí, ele já foi pago, mas eu ainda consigo abrir ele aqui nessa fila, se eu decidir estar aqui na URN. Só não vai dar pra gente mostrar os dados, provavelmente, porque já vai ter sido feitado, né?
	Ali na fila vai cair o propósito para gente e aqui esse banner vermelho que indica para gente se tem débitos, quando não tem débitos... e não possui Q, ele nem para aqui na nossa fila, ele já paga automaticamente, exceto se tiver algum erro, né, mas para os casos que tem desafio ou que tem Q, a gente faz o processo aqui manual.
	Então, esse caso aqui já veio sinalizado, basicamente o que a gente vai fazer, sempre vai ser pegar a placa, jogar aqui na Zapay e os CTFs. Talvez esse aqui ainda esteja em aberto, deve ser.
	Deixa eu ver. Não, tipo, não. Ah, não, tá sim, né? Ih. É. Normalmente os débitos, quando eles vão aparecer aqui no zapete, sempre vão aparecer com essa carinha. Só que o pessoal de emissão costuma incluir só o que tá vencido.
	de vencer, né? Isso, na teoria, né? Porque a ZP é extremamente intermitente. Então, vamos supor, às vezes, por exemplo, o estado de Minas não está trazendo multa. Então, as multas, quem tem que anexar para a gente o boleto é o time de liberação, eles anexam para a gente o boleto do pagamento do débito e aí eu subo aqui nessa opção de adicionar boleto, já que não está aparecendo.
	tem essa questão dessa intermitência que as APs têm com essa comunicação com os DETRANs. Então, que eu saiba os times costumam validar no DETRAN e nas APs os apps estão aparecendo, principalmente para os apps restritivos, hoje a gente basicamente só tem duas, que é o Mato Grosso do Sul e Rio Grande do Norte.
	Mas é para aparecer aqui, e aí quando não aparece a gente faz o pagamento e vê a boleta.
	do boleto, né? É, exatamente. Aí eu seleciono o débito, confirmo o pagamento, né? Aí o valor daqui eu tenho que informar aqui na aba da SCD, porque é essa confirmação que vai fazer o desconto do valor líquido. Então, é o que já tá, né? Se você pagou três boletos ali, você soma manualmente esse processo.
	É, não, na verdade aqui ó, o próprio Zapay vai dando pra mim o valor atualizado, tá vendo? Ela toma, aí eu só copio, isso, aí eu coloco aqui e... opa! Tipo, é aqui que tu vai descer, porque esse contato que tu já prepara, não é isso? Eu colocaria aqui, coloca a data e confirma, aí esse valor vai substrair do valor líquido. Então, a gente vai resolver menos esse valor que vai estar aqui sempre, todas as vezes.
	É, mas basicamente é isso, tá? Vai vir a proposta pra gente, a gente vai fazer a, vai verificar se tem zapeio ou não, pesquisa os débitos aqui na ZAPEI. E aí, os casos que não aparecem os débitos aqui, a gente comunica o time de liberação Primeiro a gente vê no Slack se é algum caso que é via boleto, que não está aparecendo os débitos na ZAPEI
	E se é um caso que é realmente só via ZAPEI a gente costuma retornar para o comercial para perguntar se o cliente fez a quitação daquele débito que é por isso que está aparecendo ou se realmente é só uma intermitência da ZAPEI e a gente fica aguardando.
	ela vai retornar. Mas é assim, é assim mesmo. Tá, entendi. E aí quando tem um boleto ali pra pagar, o cliente manda...
	E quem que pega esse boleto, é o time de comercial? É, eu saiba que o time de comercial é quem faz a validação do boleto, o time de liberação. E o time de formalização também, ou não? Também, é que assim, eu não sei exatamente como que é o processo antes da esteira aqui de pagamento, mas eu sei que normalmente eles solicitam o boleto ao cliente ou o próprio time de...
	Acho que de emissão que vai atrás para conseguir emitir, tipo, o boleto de Minas é simples, então a gente consegue emitir aqui, mas eu sei que tem algumas UFs que é só o cliente que consegue. E aí, por exemplo, pra você saber o ribuleiro que tem que pagar...
	tem alguns casos por exemplo eu não sei se eu vou ter algum aqui para te mostrar mas tem casos que o cliente ele tem deitos muito parecidos tipo assim O cliente de São Paulo, ele foi e tomou o mesmo tipo de multa várias vezes E aí, aquele mesmo tipo de multa vai gerar o mesmo valor Nesses casos, a gente costuma confirmar no MDO Quais são as multas que é para ser pagas pelo número da infração
	o número do alto. Então, pra gente não acabar quitando um débito que, sei lá, às vezes o cliente tá recorrendo, a gente confirma lá no MDO, mas só em casos que são diversos os débitos, sabe? Tipo, muitos débitos parecidos, a gente tem que fazer essa confirmação pra não quitar nenhum débito errado.
	A gente confirma lá no MDO. Normalmente o pessoal tá colocando agora na linha do tempo, mas tem uma galera que anexa, né? Tipo o print das OPs. A gente também consegue ver pelo click, os dois usam o jeito.
	E aí depois quando você finaliza o pagamento, o que você faz?
	Então, deixa eu voltar aqui para ver a minha proposta, deixa eu só colocar a tela aqui.
	Vai ter um tempo que eu não saiba de nada aqui, tá estranho Depois... Acabei de voltar do almoço e já tenho que ver com o pessoal se aconteceu alguma coisa, mas, enfim É... Depois que a gente faz o pagamento aqui embaixo vai ter um botão de aprovar saiu dessa fila, vai vindo para a fila, na verdade, primeiro ele passa aqui em gravame pendente para fazer a tentativa de imputação do gravame, gravame incluído, vai para a fila de desembolso se não for um caso com importação, né?
	Vem pra fala do desembolso, aqui ele costuma ficar alguns minutos, tipo uns 5, 6, de 5 a 10 minutos ele fica aqui com esse status de pagamento executado, e aí depois é pra ele ir pra operações pagas. Tem alguns casos também, por exemplo...
	É um débito muito grande, o cliente está devendo, sei lá, R\$ 12 mil de débito de desapego Nesses casos que o cliente está com débito muito alto e que dá retorno de dados bancários, deixa eu ver se tem... Nesses casos a gente não costuma fazer o pagamento das APs Então, tipo assim, a gente espera o desembolso realmente de fato ocorrer, ele informar a conta
	nova para o pagamento com os dados corretos, a gente faz uma nova tentativa de pagamento para aí sim a gente pagar, porque o fluxo hoje é tipo assim, analise o caso, vê as APs e se entrar o gravame você paga o ASAPI dele. Entrou, gravou, você tem a garantia que aquele veículo é seu. Mas, nos casos onde dá a guardão, a guarda no coletor de dados, né, que é o coletor de dados bancários e o valor é muito alto, a gente costuma...
	segurar, porque pode acontecer que o consultor não consiga falar com o cliente, enfim. Elas são possibilidades que a gente não conseguiu desenvolver. E aí, se a gente já fez o pagamento dos débitos, acaba sendo prejuízo para créditos desse valor. Mas, basicamente, o fluxo ideal é analisa, vê que tem zapeio, busca os débitos aqui se são débitos muito repetidos, confirma no MDO, que tá tudo ok, faz ele o pagamento
	vai ter o gramado inserido e depois ele vai ser desembolsado. Só tem algumas exceções, mas que são mínimas, né? Graças a Deus, a maioria dos clientes tem pouquinhos débitos, não são tantos assim. Mas a gente toma esse cuidado também.
	Bom, obrigado.
	Então a importância do débito é mais no dia a dia, tá? Não vou mudar nada para você, né? Talvez tenha uma tela diferente para você consultar os débitos, caso você tenha dúvidas. a dúvida que não vai ser mais um milhão não tem problema é que eu os casos o azapé para gente é mais uma exigência dos fundos do que da bsp em si então os fundos solicitam que os débitos
	O veículo não pode ter né, a garantia não pode ter nenhum débito anterior, não pode ter nenhum tipo de vício e etc. E aí aqui pra gente é só, os casos que a gente mais toma cuidado são de UF restritiva, por exemplo, Minas. que bloqueia quando tem dívida ativa, Rio Grande do Norte, Mato Grosso do Sul. E Sergipe. E Sergipe, a Azapei não tem vínculo.
	com essa UF, então não aparece os débitos para a gente, de modo algum, e também é feito o pagamento de um banco específico, que é o Banense, que é o banco de Sergipe. são esses únicos casos que para a gente realmente causa uma preocupação, então de recente é tranquilo, tipo, São Paulo que é o nosso maior originador que a gente tem é super tranquilo, agora para esses outros webs a gente tem que tomar um pouco mais de cuidado porque bloqueia mesmo a inclusão do gravando, então...
	O cliente tem um débito no Rio Grande do Norte vencido, tá? Não é todos os débitos Então, o cliente tem um débito vencido no Rio Grande do Norte A gente certamente não vai conseguir incluir o gravame até baixar aquele débito Porque eles colocam um bloqueio
	O próprio Dutra. Mas de resto, tá tranquilo. Tá, fechou então.
	Fechou combinado. Tchau.
</content>
</page>
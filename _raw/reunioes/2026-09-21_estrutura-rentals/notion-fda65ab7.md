Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3e2ed3be185b81efb041d13ffda65ab7 as of 2026-09-21T12:06:17.098Z:
<page url="https://app.notion.com/p/3e2ed3be185b81efb041d13ffda65ab7">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3e2ed3be185b81659fadfdf60162c322" title="Estrutura Rentals ‣"/>
</ancestor-path>
<properties>
{"title":"Estrutura Rentals"}
</properties>
<content>
<empty-block/>
	### Itens de Ação
	- [ ] Compartilhar link do diagrama/documentação do fluxo com Aurelio Saraiva [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80d2859bf089c9fdc246]
	- [ ] Elaborar um desenho do fluxo ideal no BPM, com as etapas de alto nível (validar documento, coletar documento, biometria, análise de fraude, etc.), sem entrar em detalhes de sistemas [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b807f857bf4a37f096a8c]
	- [ ] Iniciar investigação de como implementar o processo atual dentro de um orquestrador [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b804789b0e814eb28c96b]
	- [ ] PM acionar o time de negócio conforme necessidade para a discussão do fluxo ideal [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8073ae9bff7d63110382]
	---
	### Contexto Geral
	- Reunião de alinhamento de alto nível para entender a jornada completa do produto de garantia de aluguel, da entrada do lead até o fechamento do contrato [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80c387aae1e6d0e079e1] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b806ea0aee91c37755aa1]
	- O produto tem integração com o Quiet Experience em andamento, mas ainda bem incipiente por dificuldades com times de motores [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8090b2dfef60022ccdb0] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80149469fd5e5812a0d5]
	- Volume atual: entre 200 e 300 contratos/mês; expectativa de crescer para 500–700 com a nova parceria com a Lado Bom [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8090928bc9251e31f583] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8079929ff31c395fbceb]
	---
	### Fluxo de Originação
	- **Entrada do lead:** gerado pela imobiliária, com dados dos proponentes [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b803fbfc4f6386edf506d] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80f6b5f5d4d54b8dafd1]
		- Pode chegar via **portal do parceiro** (criado internamente) ou via **API direta do parceiro** [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80e9946af069820d38ef]
	- **Análise de perfil** (todos os proponentes): [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8090bed5ff1ade376803] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b805ba42ac77029bed178]
		- Consultas: CRIVO, Serasa, BVS, presunção de renda
		- Resultado por proponente: aprovado, rejeitado ou greyzone
		- O lead só é totalmente rejeitado se **todos** os proponentes forem rejeitados; basta um aprovado para seguir [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8084a121e6f19c4016ff] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b800a873ddac5e8d466c7]
		- Greyzone aqui não é greyzone de crédito — é calculado o potencial de alocação somando as rendas [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b809cbb5de0fa569562c1]
		- Se o cliente quiser aumentar o valor, pode enviar documentos para análise de renda comprovada [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8005acf0e49b91d2178f]
	- **Análise de renda (comprovante de documentos):** [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b802aacc0fae06dc8db07]
		- Documentos enviados pela imobiliária via portal do parceiro (não pelo cliente diretamente)
		- Analisados por time interno via portal legado (descrito como problemático, sem controle de autorização adequado) [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80c7a539ef9dcc91bb26] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80f99530f33c00eb27b5]
		- Resultado: pré-aprovado ou rejeitado [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80a0ab6ef12098996e2a] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80bca366f352f0bb367f]
	- **Seleção de plano:** etapa obrigatória, sem decisão de rejeição [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80ccbad2fce6a9e15e9c]
		- Planos variam por imobiliária; pode haver planos especializados por parceiro [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8071ae36d2a8cd4b8cd5] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80e7b0edc035efafbf08]
	- **Antifraude (biometria + consulta de TJ):** duas etapas em paralelo [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8070ace9f277b5ac1bd1]
		- **Biometria:** via Serasa — link enviado ao WhatsApp do cliente, código via SMS; processo realizado pelo cliente diretamente [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80bc8bd5e42c43a3617e] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8080b596dfa6982a5112]
			- Resultado: aprovado, rejeitado (= fraude) ou pendência (retentativa) [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8027af17ea709616e37c] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8095b7fcfd0092cd1934]
		- **Consulta de TJ (Tribunal de Justiça):** feita via CRIVO em paralelo à biometria [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80ebab82ff497a7fb668]
			- Se não houver TJ relevante após biometria aprovada: aprovado direto [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8044abb2d183ec308741]
			- Se houver TJ relevante: vai para **mesa de formalização** para análise manual [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80469011cf55d55d7934] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b807287eaef56fadba29f]
			- Pode resultar em aprovação ou rejeição direta (ex.: histórico de despejo) [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80be93a9d90c93a775d5] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80f0b5bdee1875659168]
	- **Assinatura de contrato:** via plataforma de clique/MEC, com template; webhook confirma assinatura [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80abadecdf391743c44f] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80a580c2f644c94de74a]
	- **Contato direto com o cliente** ocorre basicamente apenas nas etapas de biometria e assinatura do contrato [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80e6a49be98b98d604b6]
	---
	### Cobrança e Desembolso
	- Após o contrato assinado, o fluxo passa para a etapa de **cobrança** [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b801ab2dcec5bc1405a30]
	- Boleto gerado internamente; cobrança executada via sistema **Recupera** (sistema externo) [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b801ab2dcec5bc1405a30] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80cc80c4f74340ef6e27]
	- Quando a imobiliária avisa inadimplência do inquilino, a equipe analisa o contrato e solicita **desembolso** para a imobiliária [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80bb91affe258dbaba7b]
	- O valor desembolsado é cobrado do cliente via Recupera, com juros e multa [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8078a2bbdc3bf8e25fe8]
	- A empresa atua como intermediária de seguro; o time de Collections cuida apenas de cliente e implante — Recupera é usado para cobranças do produto [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8014a758fec9dc810d7f]
	---
	### Discussão sobre Arquitetura e Futuro
	- Ponto de partida para evolução: novas parcerias como **Lado Bom** (hub de imobiliárias) e **Vila Rica** (imobiliária direta, via API) [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80fda171c8e8e58118b5] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b803e86ebed4f8e0f7e33]
	- Visão desejada: fluxo **maleável e orquestrado**, permitindo que cada parceiro/imobiliária escolha como se integrar e qual fluxo executar [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b803dbe3cd073b25eaaf5] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b802e9bd1e641420f82c8]
	- Abordagem recomendada: não substituir peça por peça no fluxo atual, mas **desenhar a esteira ideal do zero** com um orquestrador [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b80eda385c1716ca15031] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8054a81af3de0bee4050]
		- Envolve: orquestrador, análise de perfil, biometria, antifraude, seleção de plano, etc. [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b807e8d1fe26ac6022282]
	- Nível da discussão: primeiro negócio (BPM), depois detalhar componentes técnicos [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b804a9691d0da702a1980] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b807f857bf4a37f096a8c]
	- Não há documentação formal de orientação para a nova esteira — a construção parte de uma visão de negócio [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b8054a81af3de0bee4050] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b804a9691d0da702a1980]
	- Mudanças esperadas não são radicais: melhorias no CRIVO e no processo de análise de potencial já em andamento [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b807f857bf4a37f096a8c] [^https://app.notion.com/p/3e2ed3be185b808dbe0af97eb2635949#3e2ed3be185b804789b0e814eb28c96b]
<empty-block/>
	<empty-block/>
<empty-block/>
	Que horas é agora? É quarta-feira. É quarta-feira. Tá certo.
	Bora lá, aproveitar esses 30 minutinhos. Bom, basicamente o que eu puxei aqui foi o que eu sei que a... O que o Ventos utiliza, o que o Ventos faz, mas eu sei que tem um produto interno aqui, uma API de plataforma interna que a gente não usa. devido a algumas circunstâncias, né? A primeira seria, é a questão do Quiet Experience. Então, a gente tem ligação com o Quiet Experience.
	Quer dizer, a gente precisa ter uma integração touch-experience, mas hoje não tem. Isso não é uma dependência de cria-lap, nem nada, mas a gente tá... tentando migrar para lá, só que está bem devagarzinho por causa de umas demandas de motores lá, que está bem difícil com eles. Mas esse seria o primeiro aí que a gente já até começou.
	né, mas tá bem devagarzinho. Essa primeira coisa que a gente faz, né, análise de crédito, é todos esses pontos, eu souber também que tem um produto cross de análise de crédito, não sei se você sabe de algo do tipo, mas a gente também faz essa parte de...
	a pessoa mandar documento para a gente poder analisar a renda e aí meio que a gente fecha essa parte aí de análise de perfil, análise do lead aí. Análise de crédito. Tá, eu queria um pouquinho mais alto nível, sabe? Tá. Queria ver como é que funcionava antes dele, assim, primeiro, como é que, como que, da onde que vem o play de Hampton? Tá bom. O que que acontece quando alguém...
	um lead e coisas assim, e aí por onde que isso passa até fechar, sabe? Mas não em termos de sistema, eu quero saber do tipo... Cara, cliente tem que mandar documento, como tem que mandar documento? Cliente tem que assinar contrato? Como que ele assine? Cliente tem que fazer biometria? Como que ele faz, né? Temo a jornada?
	Tira um pouco mais desse alto nível, assim, pra entender a jornada completa, né? Até o mesmo dia entrar em sistema, né? Eu acho que depois a gente encaixa as coisas, né? Nossa, perfeito. Eu vou falar então o seguinte. Primeiramente... A gente recebe... Você consegue desenhar? Tá, também. Vou criar um... Vou falar um... Um giro, um escalebral...
	Então é só segundo, meu mouse desceu para acabar a bateria.
	Faz melhor aqui, tá?
	Consegue ver? Sim O fluxo começa por onde? Começa pela imobiliária Então A imobiliária é o que vai gerar o nosso limite, tá? A gente vai descrescer, então...
	Dados dos proponentes. Não chamou proponentes, tá?
	Depois disso, quais são os processos que acontecem? Não, a gente não tem. Nós mesmos fazemos a originação do Selic, então não tem uma equipe especializada para isso. Tá bom? Tá, isso não chega a vim criar e não chega ao formulário, você recebe isso como? É, a gente recebe de uma forma que a gente mesmo criou, lá no portal do parceiro.
	Ah, tá. Então é via o portal interno nosso, que é o imobiliário para gente de dados, né? Isso. Hoje é assim. Antigamente era via parceiro e também vai começar a vir em parceiro. Tem dois jeitos de chegar, tem via diretamente do parceiro, via API, e tem como criar o nosso vídeo pelo portal do parceiro.
	Só esses dois efeitos. Tá bom? Chegou aqui, ele vai fazer o que? Análise de perfil.
	Todos os... é todos os... todos os... todos os proponentes. Só que, o que que tem aqui dentro? É importante eu colocar aqui... O que fica entendendo é que não é só a parte da ronda. O que a gente consulta aqui? A gente consulta Cercro, a gente consulta Serasa.
	A gente consulta BVS, não sei se é BVS hoje, mas a gente consulta a renda pra fazer a presunção da renda. Então é isso que a gente faz aqui dentro, aqui pra apostar. Dito isso, a gente tem o resultado ali da pessoa, se ela é aprovada, rejeitada ou Greyzone. Um ponto importante aqui...
	é que a gente não rejeita, a graisona dessa parte aqui não é uma graisona que a gente considera como graisona de crédito, por quê? Como é mais de um proponente, a gente tem que somar as cenas depois pra ver qual que é o... que a gente chama de potencial de alocação, que é o percentual baseado nas somas do assímbio. Com isso a gente fala, ó, essa pessoa vai poder alugar até tanto, essa pessoa vai alugar até x ou y.
	Mas, como a gente sabe que biros não são tão confiáveis, às vezes a gente ganha 10 mil e o biro fala que a gente ganha 6. A gente pode habilitar a gente, a pessoa, falar ó, eu quero pegar mais, eu quero pegar um novo com valor maior. Aí a gente manda ele lá pra análise da agregando de renda mesmo.
	de análise de um homem. Então, aqui são todos os instrumentos.
	E aqui tem um, mas tem três, tem três possibilidades, né? Então o primeiro é, acabou a vida, ele foi ele foi rejeitado, só que um ponto importante, tá? Não é porque a gente rejeitou uma pessoa que o litro inteiro vai ser rejeitado Então aqui, ele só vai ser rejeitado mesmo se todos forem rejeitados
	Mas se ao menos uma pessoa for aprovada, ela tem um potencial mínimo ali de entrar no Guarulhos Mótel. Então agora são duas fases aqui pra frente.
	Vou chamar de pré-provado, tá? Vai ficar mais fácil.
	Então, é das duas ou uma, né? Ou ele vai ser das três ou uma, né? O provado, o greyzone ou todos são rejeitados.
	Até por lá que a gente vê daqui pra lá.
	Beleza, então a gente chegou aqui nessa parte. Eu vou focar na guardião agora, porque aqui o que acontece? A gente vai pedir o quê? A assíntia das pessoas via a própria tela do portável do parceiro.
	Docs de compromissos e isso a gente manda pro pessoal fazer análise, né? Então a gente apresenta isso num portal que eu quero matar um dia, tá, Aurélio? Isso é um apoio, e é uma tristeza lá, eu tenho até medo dele lá de como funciona porque a gente nem tem controle de...
	A gente tem a autenticação via ODC, desculpa, eu nunca lembro o nome. Isso tem autenticação, por isso que a gente não tem autorização, ou seja, qualquer um que tenha o login da Acreditas ativo consegue acessar aquela página.
	E como a gente nunca conseguiu dar prioridade pra isso... É... e aqui... Doc, esse doc comprovante, ele é... Ele é solicitado como? A gente liga pro cliente? Não, não, na tela mesmo. Ah tá, na tela, tá. Na tela lá do portão do parceiro. A gente tem o Ablai. É o parceiro, é o parceiro que manda os documentos, não é o cliente. Isso, isso, isso.
	E aí um ponto interessante, nesse caso a gente realmente solicita pela imobiliária, mas quando chegar na biometria não, na biometria é direto com o cliente. E aqui, mesma coisa, a gente vai ter uma decisão.
	que vai decidir se ele vai ser evitado ou se ele vai ser aprovado. Isso baseado simplesmente em renda ou em renda, né? Tem umas situações onde o pessoal de análise de renda pode pegar alguma coisa de fraude que eles mesmos poderem reivindicar, mas aí é uma ação manual, não é algo...
	é algo automático. Ok, ele foi pré-aprovado, qual que é o próximo passo aqui? Existe uma etapa ali, uma etapa que é obrigatória, mas não é nenhuma decisão de rejeição ou algo do tipo que a gente chama de seleção de plano. Mas é bom informar aqui, né, que ele seleciona qual tipo de plano ele vai querer pro, como fala, pro contrato dele, né
	Mas é só uma seleçãozinha, não tem nada de... Ah, ele pode ser aprovado e evitado. Por que que isso é importante? Porque, dependendo da imobiliária, ele tem certos planos que a imobiliária consegue fornecer ao cliente. Então, meio que a gente tem um conjunto de planos padrões.
	Mas temos planos mais especializados por causa da imobiliária e aí esse plano mais interessante, de certa forma, pode aparecer para o cliente, quer dizer, para a imobiliária por causa daquele cliente. É uma segreda mais aí, mas não tem nada de mais. E aí chegamos na parte de antifraude.
	com o caminho da morte e aí do próximo dia.
	Eu vou chamar a gente de fraude porque ele faz várias coisas em seguida.
	o que ele faz primeiramente ele faz duas coisas em paralelo tá e nem isso nem afeta a decisão em si aqui é só duas coisas paralelas, para adiantar uma outra parte em seguida, que é a parte mais sexual, que é a T.J. E a gente faz análise, é de Tribunal de Injustiça. Então, a primeira coisa que a gente faz aqui...
	É a famosa biometria.
	Mas o que essa doméstia tem de diferente do que a gente tem aqui na Querida? A gente estava conversando com o pessoal lá de Trust, né? E eles explicaram que hoje a gente tem... um fluxo, que eu acho que é o OTP, se eu não me engano, que realiza a biometria e a documentaristia.
	E é isso que a gente precisa hoje. Hoje o nosso processo faz duas coisas ao mesmo tempo. dentro do sistema do recupera que o cliente acessa Então, o que vai acontecer na vida real ali? A gente chama o clima Eu chamo o Serasa, o Serasa retorna com um link e um código, isso. A gente manda o link pro WhatsApp da pessoa.
	e o código ela recebe via SMS, se eu não me enganar nada. E aí ela faz o processo de biometria no próprio estimador e recupera.
	E enquanto isso, o que está acontecendo ao mesmo tempo, só que não vai ser decidido nada agora. e a gente tá consultando os TJs. Como são muitas conflitos de vírus, e o processo do TJ demora... A gente fez um esquema onde o CRIVO consulta os TJs e procura processos.
	de tipos X lá, tem vários tipos lá que são importantes, tem outros que não são e a gente desconsidera se a pessoa não tiver nenhum TJ, cara, na hora que ele chegar e tentar validar que são do TJ depois de fazer a biometria Cara, ele vai ser provado direto. Mas, se ele tiver, a gente aguarda a biometria finalizar. Ou seja, eu vou fazer o desenho aqui ainda. Ou seja, a biometria termina, deu certo a biometria.
	A gente chega no TJ e valida se tem TJ ativo ali pra fazer análise e algo do tipo. Tá bom, já vai, vai lá. E aí, se não tiver nenhum aprovado, se tiver algum TJ com problema assim, porque a gente não registra direto aqui no TJ, tá? a gente passa pela mesa. Então, se tiver algum TJ relevante, a gente avisa o pessoal de formalização via PEPFAR. Então, o que acontece aqui é...
	Eu tenho uma decisão aqui, né, da biometria.
	E aí tem uma situação que vai ser rejeitado. Aqui é, o rejeitado rejeita tudo, tá? Por causa de fraude. Porque o único jeito de dar pessoas rejeitadas em biometria é por causa de fraude. Então, tem a possibilidade de ele ser rejeitado.
	Tem pendência, só que pendência ela volta ao padrão, então eu vou colocar aqui pendência só que é algo mais como ele volta... para o fluxo, novamente, de vazia a biometria e nada mais a dizer do que uma retentativa. O processo não conseguiu identificar se é uma fraude ou se é autêntico.
	E claro, ele foi aprovado, se ele não for aprovado, a gente pega aqui... Verifica se dos CJs que foram consultados anteriormente...
	Se tem, né? Então, D, C, F, G, J.
	Ok?
	Depois disso a gente tem que verificar se tem PJ relevante ou não e a Informalização vai analisar Então a primeira decisão é se ele vai ser aprovado ou se ele vai para a mesa de Informalização Então, vou jogar um papel.
	E aqui é o vídeo aprovado. Então é vídeo aprovado pronto para contrato. E aqui é Análise do Manual de TJ.
	Aqui, ele pode muito bem voltar pra cá, né, ele pode vir direto aqui pra...
	Ele pode muito bem ser avaliado que tem um problema de despejo, ele já foi despejado, por exemplo, e se diretamente rejeitado.
	E aí, sim, a gente tem que ter o contrato, então, assinatura do contrato.
	e esse é o fluxo de originação tá aí é via clique sai a gente tem um mas é confiável, né, coisa do tipo. Então a gente tá acedendo via MEC, via template, e aí eles mandam, assinam e a gente recebe o webhook do tipo que foi assinado.
	Depois disso, aí acabou a ordinação. Uma outra parte aqui é a parte de clêniopes, que é a cobrança. A gente faz cobrança aqui também. Não, eu recupero, mas quem faz o boleto é nosso.
	O recupera é o mesmo que a gente não acredita, ou é outro? Não, o meu recupera é o da TV. Ah, tá. Então o meu agora já. Isso. É o pessoal que o pessoal de collections... Tanto é que toda hora eu tô no arrendão com o recupera com o pessoal de collections.
	Tá? Aí só pra dar um overview que é o quê? A única coisa lá na segunda parte, que é que nem eu fiz, é...
	que é o que acontece aqui. Aqui eu vou deixar só um quadradinho que é o quê? Existe um processo onde a gente avalia se a gente vai dar desenlouque para a embriária. imobiliária recebe de rebusco para pagar o empilírio, né? É, análise, eu vou chamar assim, tá? Se sim...
	Aí, sim, a gente manda pro repertório.
	Vou recuperar a faca branca.
	Daqui em diante, a gente só fica cuidando depois do pooling para consultar se a conversa foi feita, se o acordo foi criado e o pagamento foi realizado. Dali pra frente, é quem cuida, é o rio que perde. E aí meio que acaba aqui, tá?
	E aí, o que é isso? Que aí, óbvio, só um pouquinho, né?
	A gente não vê bolsa nada depois que assinou o contrato? Não, só se for lá, a gente for assinado pra ir, ó, é tipo assim... A imobiliária avisa a gente, ó, o inquilino é do contrato X e não pagou o imóvel, faz o desembolso. Aí a gente analisa, vê se o contrato tá certo, vê se...
	Tem que validar se tá tudo certinho. Deu certo, a gente manda, recupera e já solicitou o desembolso pro pessoal de quem não. Ah tá, aí a gente paga a imobiliária. Isso. E aí, como é que a gente cobra do cliente depois? Via o próprio recupero. Ah, e lá vai somando esses valores adicionais e vai ser cobrado também? Isso, juros, multa e tudo mais.
	Tchau.
	A gente só é o intermediário de seguro, como se fôssemos seguros de... Tipo isso. Qual que é o volume dele que saiu hoje, hein? De contrato ou de análise? De contrato finalizado, né? Por enquanto, no último mês que a gente tava vendo, tava por volta de entre 200 e 300. Aí caiu bastante depois que o Lucio Renato da parceria foi o que ele fez.
	Mas a ideia é que com a nova parceria com a Lado Bom ele somente vá para 500 ou 700.
	será que eu compartilho isso com você? sim, sim, por favor vou mandar aquele link aqui mas eu vou logar com ele e deixar passar para outro lugar
	Amém.
	Mas é isso, essa é a visão máxima do fluxo de rente como um todo.
	Então, na verdade, o único contato com o cliente, basicamente, é só com o assinator do contrato e o diogo aqui? É, basicamente. Depois da etapa de cobrança é 100% um cliente, ou seja, ninguém é intermediário que acredita com a galera. Pessoal.
	É certo que a gente não tem a matrícula, então tem que ver outra chave de deduplicação, né? Sim. biometria é a mesma parte que a gente tem hoje, o documento acaba, vai pela imobiliária né, então não é um álbum que passa pelo... A gente faz análise de fraude desses documentos também? Então, hoje a gente mesmo não, a gente faz essa análise via Cerado.
	Ah, tá. Mas é feito, né? Então, né? É feito, é feito. Ah, tá. Beleza. Lá também, documentos de copia também é feito. E a Serasa também. Tá. Isso aqui vai automático, né? Isso. É... Aí as políticas tem que ser movidas, né? É, tem que ser adaptadas, né? Sim, e aí depois a parte de suportar em lomos é a cobrança desses...
	desses clientes aí. Via Collections, né? É, não via Collections, né? Via... via a parte de serviço, em final, porque a collection cuida somente de cliente e de implante. Ah, entendi. É que tá ali por causa que... Recupere, recupera, tá praticamente só pra gente fazer plant, né? Ah, tá. Desculpa. E aí tá o puxadinho ali pra gente, né?
	Então, por isso que tá em colégio, teoricamente não deveria ter colégio, colégio só deveria estar ali se o clencher atrasar o pagamento. Aí a partir de que nem eu posso sair daqui dessa parte. E aí esse contrato a gente também não cede, porque a gente conduzir bolsa, né, não tem que fazer nada, né? É só um contrato que toca a gente também.
	É, isso. Tá, entendi. É, eu acho que a parte que mais vai sofrer alterações aí é... É... é contente pra mim suportar... Claro, surfe sim, surfe eu suportaria também, mas eu acho que como primeira etapa, contra que é o que mais vai pegar. Tá, então eu posso, assim, se eu fosse para a OTIAG, você pode começar a pensar aí numa integração com a AP e tal, qual seria? Contact?
	Você ia contar, Cristiano, mas assim, eu acho que é um pouco mais alto nível, tem que entrar um pouco mais no detalhe, tá? Porque assim, idealmente a gente tem um orquestrador aqui, tá? Terei que configurar o foco no orquestrador e os componentes em si. Então, não é fazer uma chamada de API, eu diria que é reconstruir uma editeira do zero. Tá bom.
	Então, olhando pra hoje, o que você precisa fazer se você tiver essa oportunidade de construir uma arqueira do zero? E aí, tá, o que a gente precisa fazer pra isso? Aí a gente tem o encastrador, a gente tem a lobe de peixe, a gente tem a asa, o pérsico, né? Tem que colocar todo mundo aí no jogo, né? Aí depois a gente fatia, né? Mas eu acho que tem que ter essa visão primeiro mesmo.
	Se não, a gente vai pegar assim, ah, não, deixa eu pegar aqui, pegar de compra, deixa eu substituir aqui no fluxo atual, deixa eu substituir, no final a gente... Só fez um monte de rimento, né? Entendi. E você sabe se tem alguma documentação de orientação a como a gente cria esse susto?
	essa esteira nova ou não, a gente tem que variar ela é mais a nível de... eu diria que é mais um pouco mais a nível de negócio depois a gente desce com a componente, tá? não só técnico, tá? mas eu acho que dá oportunidade pro negócio cara, se... Se tivesse que otimizar esse negócio aqui pra escalar, qual que é o fluxo ideal que a gente deveria ter dentro da esteira? Aí depois a gente vai quebrando pros companheiros de plataforma, né?
	Tá, então eu preciso englobar outras pessoas aqui de eventos sobre essa discussão do pessoal de negócio ou não? É só interagir com ele? É, eu acho que o PM, aí o PM aciona o negócio se precisar, sabe? Tá. É, hoje mesmo a gente tá... Não trabalho muito, muito, muito extenso, sabe? Mas eu acho que vale uma pequena reflexão aqui, tá?
	Não significa que a gente vai reescrever do zero tudo, tá? Ah não, com certeza. Significa que a gente... Beleza, qual que seria o nosso norte aqui, né? E aí a gente fatia depois a... É, porque um dos pontos que a gente já comentou é, cara, hoje a gente vai começar a atender a Lado Bom, que é um hub de imobiliárias.
	e vai começar a atender também a Vila Rica, que é uma imobiliária direta, então a própria imobiliária vai consultar diretamente as nossas APIs. E aí a gente ficou bom para começar o quê? Cara, tem imobiliário que basicamente faz um processo X em vez do Y, que é diferente do nosso fluxo, e aí a gente pensou, cara, será que na facilidade a gente tem um fluxo...
	é maleável, o que que eu quero dizer com maleável? Pô, eu sei que pra eu ter um contrato eu preciso fazer análise de perfil, eu preciso ter análise de antifraude, eu preciso que a pessoa selecione o plano e... e tudo mais, certo? Por que que eu não confio? Existe a possibilidade de eu tentar colocar um negócio... Deixar para a imobiliária escolher, a imobiliária, o parceiro, escolher como que ela quer se integrar e qual fluxo que ela quer fazer?
	Cara, ela tomar essa decisão, eu acho que acordos no começo dá pra explicar isso aí, tá? Aí a gente tem o orquestrador, o orquestrador que vai digitar o fluxo. Ah não, agora eu faço biometria, agora eu faço tomocontragopia, agora eu faço análise de fraude Dá pra conter o fluxo e assim Legal, legal, isso é importante, tá? Então, assim, por exemplo, um desenho que você pode fazer, vale pensar no...
	no workflow do BPM, BPM desenha as caixinhas, qual seria o fluxo ideal, não precisa entrar tanto no detalhe, chama, IPA, IPTO, não precisa, tem que validar o documento, tem que coletar o documento, coisas assim. Não, beleza. É, então eu vou... É porque assim, eu acho bem sério que a gente não vai ter tanta mudança, tá? Que a gente já reviu recentemente o filme.
	O que a gente fez é melhorar talvez o crivo, estamos melhorando também o nosso processo de análise de potencial. E tudo mais Então eu acho que já posso começar a entender como que a gente implementa esse processo dentro do orquestrador Entendeu? Acho que eu já posso ir atrás disso, tá? Tá, perfeito
	Pessoal, aí eu vou te passando o link, você tem que conversar com o sobrancelhador. Fechou, valeu, obrigado Aurélio. Fechou. Valeu, tchau.
</content>
</page>

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3f8ed3be185b81e881a6cc8f370ad625 as of 2026-10-13T16:58:06.480Z:
<page url="https://app.notion.com/p/3f8ed3be185b81e881a6cc8f370ad625">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3f8ed3be185b8120a774da3377a45b26" title="Aurelio / Renato ‣"/>
</ancestor-path>
<properties>
{"title":"Aurelio / Renato"}
</properties>
<content>
<empty-block/>
	### Ações e Próximos Passos
	- [ ] Compartilhar análise de gargalo de latência da esteira de Consignado com Renato [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8094963edb1cdbf3fa62]
	- [ ] Fazer discovery da migração do Minutador, com suporte técnico de Renato, para eventual início em Q1 ou Q2 do próximo ano [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8058a7d9e003218964fa]
	- [ ] Analisar complexidade dos endpoints do AutoApp e permissões no Kafka antes de subir nova aplicação [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8007892fe9ca3c4d6f39]
	- [ ] Subir o Minutador como aplicação web hospedada dentro do backoffice [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b805b9b21ea33f368f206] [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b805d8cabeab2a9d5a7e7]
	- [ ] Alinhar expectativas e prazos com todas as partes (incluindo Ricardo, Ronaldo e Olívia) sobre a estratégia da esteira de Home [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8051a9cdde870d2c8902]
	- [ ] Usar IA para mapear dependências e contextos da esteira de Home, e reduzir o volume de tarefas mapeadas pelo Ronaldo (\~80 itens) [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b808b8572c49f01aca77e] [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b807fa7b1d73af416734b]
	### Estratégia da Esteira de Home (Crédito Imobiliário)
	- A abordagem de **transbordar leads parcialmente para a esteira legada foi descartada** por dois motivos principais [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8056b804c0131a82143b]:
		- Histórico de 4–5 anos de tentativas semelhantes que nunca funcionaram [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8056b804c0131a82143b]
		- A operação não aceita retornar leads ao início da esteira após um processo tão longo e complexo [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b804a8c85f4e0782e346f]
	- Fazer transbordo no meio do fluxo exigiria controlar máquinas de status complexas e reaproveitar dados e validações da esteira nova, o que é inviável [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80ab8bbcf7bfe5757da6]
	- **Estratégia adotada:** construir aproximadamente **80% da esteira de ponta a ponta** antes de ligar o primeiro lead, sem transbordo para a estrutura antiga [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80f09a77d7f0e01936d5]
	- **Ponto de corte definido no Minutador:** a esteira nova vai até o minutador; após esse ponto, delega para a esteira legada (Kitata/Claudinho) [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80ea8d3ce0bdc59b0191]
	- O time de Contracts **não tem capacidade** para atacar a esteira de Home agora, pois está sobrecarregado com Consignado, AutoEdit, cartão e CCB [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80009210f2c1e55652c2]
	### Minutador — Migração para Web
	- O Minutador é atualmente uma **aplicação desktop (****`.exe`**** Electron)** instalada localmente nas máquinas dos operadores [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80fbb279c49c196c205c]
	- Ninguém toca na aplicação há mais de um ano; está estável mas dependente de reinstalação manual a cada atualização de API [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b808ba18cec23b68f8824] [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80259031c926ea66704a]
	- **Plano:** hospedar a aplicação em página web dentro do backoffice, usando o Kong para redirecionar chamadas sem alterar paths — transparente para consumidores [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b807d845de9a2a99c5738]
	- Manter o mesmo contrato de dados do Core para geração de contratos no Minutador [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b805b9b21ea33f368f206]
	### AutoACT e Seguros — Urgência de Finalização
	- Ambas as esteiras estão recebendo **pressão para serem finalizadas**, pois não faz sentido iniciar 2027 com esteiras legadas ainda rodando [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80e5b65cc70259285ff0]
	- Prazo alvo: aproximadamente **2,5 meses** para desligar o legado [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80adacd5dd4253b8d648]
	- Possibilidade de trazer pessoal da frente de Catedral para ajudar a acelerar a entrega do AutoACT [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b804d8962fe8351bf958e]
	### Consignado — Latência e Estabilidade
	- Identificado problema de latência no final de semana: propostas chegando a **20 segundos**, quando o target é abaixo de **5 segundos** [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b809e86e9c05701f110e9]
	- Análise de gargalo foi realizada cobrindo desde a captura até o envio da proposta para a CETPES [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80508ff4df38d5b94843]
	- O universo de Consignado está **bem contido** — não espalhado em múltiplas aplicações como era anteriormente [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8059a70de1fa44dc904b]
	- Discussão sobre possível migração do Consignado para o Customer Journey Web, reaproveitando componentes do novo consignado do Alto [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b805b8bd0ff4c2b884b43]
	### Governança de IA
	- Situação atual: muitas coisas feitas com IA que **não escalam** — interações com cliente e backoffice são "puxadinhos" sem rastreamento de custo [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8081b2e0c7b17b5fa57c]
	- Iniciativas em andamento: tags de rastreabilidade no LightGBM, métricas de telemetria no ZelaDot para identificar custos por workflow/repositório [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8063aae3f705821c008a] [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b803fbfc2d41bd2eaf24f]
	- Skills de IA estão espalhadas em muitos locais — governança e organização são prioridade [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b803fbfc2d41bd2eaf24f]
	- Proposta de usar IA para mapear dependências da esteira de Home e reduzir o volume de tarefas [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b808b8572c49f01aca77e]
	### Estrutura Organizacional dos Times (Proposta Preliminar)
	- Proposta de **três linhas de organização** — ainda sem validação completa pois metade das pessoas não participou do fórum [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8093a28fed64bc840505]:
		- **Catedral** — legado e sustentação
		- **Plataforma** — itens estruturantes usados por todos (ex: modernização de Home)
		- **Projetos** — roadmap de conversão e novas funcionalidades (ex: recuperação de login na web) [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8072b5fdd055444cb47f] [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b8082b140efb94c4658f6]
	- Orquestração junto com Marcelino estava priorizada para K4, mas parece ter caído por terra no momento [^https://app.notion.com/p/3f8ed3be185b8003b631ea31b1617c96#3f8ed3be185b80d3a1f4ca98d5d61ac3]
<empty-block/>
	<empty-block/>
<empty-block/>
	E aí, Renato. Beleza, tudo bom?
	Me dá só um segundo...
	E aí, como é que você está? Aproveitou as férias?
	Eu sei como é que é. É bem caótico.
	Como é que é, Jô?
	Eu mostrei para o pessoal, mas foi um dia de árvore que eu mantive.
	contar um pouquinho o que a gente tá fazendo
	Inclusive, eu liguei em 60 repositórios, e aí eu habilitei só os testes, até para validar se o fluxo está aqui em todos os repositórios. antes de começar a ligar para a outra antiga
	Isso é gargalo, gargalo de revirão, tem que matar esse negócio.
	Cara, pra mim, cara, continua em home, tá? Foco total aí nesse ponto, tá? Tipo, até falo um pouquinho talvez da estratégia, não sei como é que tava ali, tá? Mas tinha, o Ronaldo tava comentando ali assim, de ir até alguma coisa relacionada a prelaudo.
	qualquer coisa em crédito, né? E, tipo, meio que fazer uns transportes pra Brasileira no momento que ela parou. Mas, cara, o que eu comentei com o Quentes, cara, é... Cara, esse tipo de estratégia não vai funcionar, e ela tem duas variáveis aqui de porque não vai funcionar.
	A primeira, é, primeiro que eu acho, é, eu não acredito, tá, aí a primeira variável é, sou eu, porque essa é a estratégia de, que a gente vem tentando há 4, 5 anos e, cara, isso nunca deu certo.
	Ou seja, fazer um pedacinho e transbordar para a fresteira, e depois ficar fazendo vá e volta. A segunda variável é que o ex-sistema de homem é bastante complexo com kamuta. E aí o que acontece, se eu vou até um certo ponto da esteira e depois eu tenho que replicar tudo isso para a esteira lá, a operação não vai querer voltar esse leite para o começo da esteira que nem acontece com o alto.
	Cara, é um lead muito longo, é um processo complexo, é um processo de... é estressante pra pessoa que tá tomando empréstimo, né, quanto pra acreditas também, tá? Então, voltar a metade do foco, de falar assim, agora tem que voltar no começo, que nem a gente fez com o Outbacked, a galera não vai querer.
	E aí o que vai acontecer, a gente vai voltar para o meio do fluxo e vai ter que ficar controlando a máquina de status do Corvi, do Camundo ali assim, para chegar na esteira correta e reaproveitar todos os dados que a gente coletou da esteira nova. Não só os dados, mas validações e tudo mais.
	Falar que a gente tem que reprocessar alguma coisa de volta, a gente vai tomar um... uma bolacha na cara. Então eu acho que é inviável esse ponto e aí o que eu comentei tanto com a Olívia e com o Ronaldo, que assim, a primeira coisa é que assim, cara, a gente tem que... a estrela é longa, né?
	E a gente decidiu fazer ela de ponta a ponta, talvez não seja tão simples a gente fazer que nem a gente fez com o AutoAct, do tipo, cara, vou pegar um perfil ouro e vou fazer. Não, talvez eu vou ter que construir tipo 80% da esteira completa, digamos assim, em termos de features de ponta a ponta, para a gente ligar o primeiro lead.
	sabe, porque eu não posso fazer o transbordo pra estrutura antiga, tá, e eu falei com eles assim, cara, que a gente precisa alinhar com clareza pra todo mundo, cara, expectativa e de prazo, cara, porque quatro não tem como entregar nada pra questão. E a gente tinha combinado que a gente ia alinhar esse tipo, esse prazo aí, cara, que, cara, quase que não tem como, sabe? E a gente já tinha, inclusive, conversado com esse ponto sobre o Ricardo de outro fórum, né? Que...
	acelerar para entregar o negócio para a metade não vale a pena, tá? E a gente concordou com todo mundo que fazia sentido essa estratégia aí, tá? Só que, ponta a ponta até o final, é complexo também, tem muita coisa envolvendo. E aí eu fiquei com o sugerimento de ir para o Ronaldo e para a Olivia.
	Cara, a gente vai até o minutador, acho que eu já tinha passado essa estratégia pra você, né? Cara, a gente vai até o minutador. Até o minutador a gente vai, depois do minutador, a gente pode transbordar, a gente delega pra esteira antiga fazer. Por quê?
	Porque, cara, envolve o contract, né? É, sem dizer que o contract, a gente não sabe qual que é o fornecedor, a assinatura ainda. Conectar um outro fornecedor, mesmo que seja um outro fornecedor aqui, cara, é complexo ainda envolvê-lo. Contracts não está preparado, a gente tem um monte de regras cabeludas de template de ClickSign, que é gerenciada pelo imitador. E o outro agravante é que, cara, Contracts tem tanta coisa pra fazer relacionado à esteira de Consignado e à esteira de AutoEdit ainda, fora cartão, fora CCB mãe envolvida, cara, que o time não tem capacidade pra atacar uma esteira tão complexa como a de Homem.
	fazer um discovery, né, com apoio seu aí pra dúvidas técnicas, mas assim, cara, a gente tem que fazer um discovery paralelo. Se for o caso, a gente começar alguma coisa em Contra, a gente vai começar lá pra Q1 ou Q2 do ano que vem. Então, o que eu ponto é, a gente vai até essa parte e aí dessa parte do minutador, né, a gente segue com o Kitata. Aí a gente usa o Claudinho, né, pra trocar as chamadas de IPIs do minutador do Core, né, pra novos estadunidenses.
	Respeitando o contrato que já existe hoje lá, a gente faz tipo alguma coisa que devolva o mesmo contrato, né, de dados do Corp, pra ele gerar o contrato no minutador, né. E aí, no máximo, a gente pega o minutador, hoje é uma aplicação de desktop, rodando na Electron, e a gente sobe ela para rodar embaixo do backoffice, pega ela, a gente sobe uma nova aplicação, hospeda ela numa página web, e coloca ela funcionando dentro do...
	dentro do back-office, para deixar pelo menos um ambiente um pouco mais fluido para a operação.
	Sim. Você não sabia? Sim. É uma aplicação desktop. É um .exe instalado na máquina da pessoa.
	Só que ainda assim, cara, tem várias particularidades ali, assim, que ele usa coisas do sistema operacional, né? O ponto é ter que pegar essa aplicação e transportar ela para o economy, né? para a gente não precisar ficar dependendo de fazer o update nessa aplicação e falar gente, restala aí o minuçador, restala o minuçador aí, porque eu acabei de atualizar a API do Core, acabei de fazer uma correção no fixe aqui.
	E a aplicação, ninguém toca nela já há mais de um ano, tá? Então ela tá estável. Então por isso que eu não gosto dela.
	Não sei, falei demais, né?
	Mas a gente tá pensando já em unificar o AutoAct, subir a aplicação nova e depois mudar os apontamentos. Ah, pode ser, melhor.
	A gente não subiu uma app do... a gente não subiu uma UPR do AutoApp de Londres, né?
	Acho que não tinha, não tava habilitado ainda, né? Ou que eu tava?
	Eu já olho ali, mas é aquele negócio, se a gente fosse manter ela separada por um tempo ainda, a gente não ia criar produção agora, só veio depois, tá? Mas assim, se você tá pensando já em recriar ou recriar todas as permissões dela e já substituir a atual, desligar, né?
	Vale a pena já subir ela, tá?
	É isso, analisar qual a complexidade desse endpoint e tem permissão no Kafka também, né? Não sei se a gente emite algum evento que alguém escuta.
	Então, inglês contra tópicos cáticos, a gente emite o máximo.
	A gente só consome. Ah, melhor ainda. Então não precisa alinhar com consumidores. Então, teoricamente... E só o piantão.
	Só dá permissão e deixa os poders desligados, os poders de Word para não ficar bagunçado. A API é só ir lá no Kong e colocar o endereço do English, sem alterar nada de path, que teoricamente deveria ser transparente. deveria ser transparente para quem está consumindo. Eu manteria o mesmo com o PF, não deixaria para mudar depois. Entendeu? Porque aí, em substituir a aplicação, não tem que sair procurando em todo local onde está chamando o serviço.
	Ah, não parecem tão complexas que eu amo. Ah, beleza.
	A gente tem algumas coisas de ar, mas elas estão, por exemplo, em outro...
	Tipo, a gente tá muito mais, né, agora o problema de governança, tá? Que a gente tá colocando algumas limitações no LightLBM pra mandar algumas tags de rachas de criabilidade, né? É... Cara, o ZelaDot tá com um monte de métricas também a nível de telemetria, né?
	De custom métrica ali pra poder... Saber exatamente qual que é o workflow, qual que é o repositório gerando custos. Então, uma governança de skills também, que estão espalhadas em muito local. Então, os assuntos estão nesse ponto aí, cara. Como é que a gente organiza pra poder escalar, né?
	Porque até então a gente fez um monte de coisa com o IAV. Mas, cara, nada do que a gente fez escala, né? O máximo que alguém consegue escalar aqui é desenvolvimento. Agora, quando a gente tá falando de... Interação com o cliente, interação no back office, coisas assim, cara, é isso no nosso carro, o jeito que é hoje, né? É um monte de puxadinho que a gente não consegue rastrear o custo, tá?
	Então tá muito nesse âmbito agora, cara, a questão de ar, né?
	E aí eu acho que a gente deveria usar mais a I.A. para entender os contextos de home, tá? Isso é importante a gente conseguir, tá? A gente usar a I.A., por exemplo, para ver, cara, qual que é a dependência do meu lutador com o ecossistema, cara, sabe?
	Precisa ter uma visão clara.
	O Ronaldo tinha mapeado lá 80 tarefas de back-office e de home, né? Sim, bastante. Ah, precisa de tudo? Não, não precisa, porque tem tarefas que são três tarefas, que são a mesma tarefa, só que são micro-stepzinhos. E aí, cara, vou tentar usar a IA pra tentar acelerar essa questão de volume aí.
	Vai, vai, vai, vai entrar, se eu não conseguir nada, cara, não tá... Estão com pouca gente lá e estão resolvendo outros problemas lá. para poder atacar. E mesmo que eles viessem a utilizar, seria uma demanda que eles teriam capacidade para isso. O único capacidade que a gente sobrecarregaria lá de cá seria
	orchestration junto com Marcelino. Mas assim, por enquanto não tá priorizado um dos novos não. Quer dizer, tava priorizado pra K4, mas parece que esse aí meio que... Caiu por terra, né, por enquanto. E aí, o que eu tô tentando ver depois ali pra gente normalizar um pouquinho mais o consignado é cara, tem o pressionado pra gente abandonar os vídeos dos antigos, né?
	e passa a usar o mesmo do novo consignado do Alto, né, e talvez, assim, uma vez que a gente usa todos os componentes lá na jornada, né, a gente possa trazer o consignado pra dentro do Customer Journey Web, né. usamos os componentes dele, e aí a gente meio que vai por pedaços, mas assim, eu não me preocuparia tanto ali não, porque no final ali, cara, conseguir nada tá bem feito, por mais que tenha uns probleminhas de, cara, não tá usando o arrestador, tem algumas coisinhas, mas no final ali tá...
	No final ele tá bem fixado. O Benefit Pair Long, dá pra enxugar um pouco mais ele, porque eu acho que tem coisa duplicada com a lápis e outras coisas assim. Mas, cara, eu acho que é detalhe. O importante é não estar expandindo o número de aplicações aí, sabe? Ele tá bem contido, cara. O universo de consignado tá bem contido. Não tá espalhado em 20 aplicações que nem o consignado tinha, né?
	Inclusive, a gente tava fazendo até, cara, rolou um problema no final de semana aí, que a gente tava vivendo um problema de latência. para entregar a proposta. Compartilhei depois pra você. Fiz uma análise aí do... questão de gargalo de algumas coisas, né?
	Desde o momento que a gente pega a proposta até o momento que a gente envia a proposta para a CETPES, né?
	É, só que a gente precisa reduzir, né? O piso ali, a gente deveria estar abaixo de 5 segundos. para mandar uma proposta, e tem proposta em 20 segundos.
	Fechou. E...
	Cara, deixa eu ver... Outras coisas aí...
	O que mais está pegando?
	Não é limite manual uma coisa assim que ele definiu, não é?
	Tá, entendi.
	É, melhor tá ali do que espalhado a algum lugar.
	Não, faz sentido, porque se chega uma pessoa que está falando que ela tem duas dívidas que comprometem a renda dela e ela quer colocar essas duas dívidas por uma, ela não consegue pegar uma terceira dívida e... porque tá com a margem comprometida, né? Ou seja, tem que ter um fallback aí pra... Ok, eu vou aprovar.
	Porque, na verdade, a partir da assinatura do contrato, eu vou quitar a dívida maior que compromete a renda. Coisas assim. Não sei. Ou, por exemplo, se tomar um financiamento, é que em nossa casa aqui, na Crita, é mais difícil. Mas se eu tiver um financiamento imobiliário, tem o comprometimento de renda do aluguel versus o valor do financiamento.
	Só que no final do dia eu tô trocando uma dívida pra outra, e aí se o banco olhar como uma dívida é comprometida, fodeu.
	Olha, não tem nada não. A gente começou uma conversa nesse impacto, mas cara, não foi muito pra frente não, tá? Mas a princípio, cara, a gente deve manter três linhas de... A gente tá com uma proposta de três linhas de organização, tá? A gente deve ter uma linha ainda que é Cataleó, uma outra linha que é mais plataforma, coisas mais estruturantes, coisas que são utilizadas por todo mundo e ter times de projetos atacando coisas de roadmap para aumentar a conversão ou implementar coisas.
	usando coisa de plataforma, então deve dividir em três linhas aí, tipo, modernização de home estaria dentro de plataforma, sabe, uma frente não necessariamente a projétil. por exemplo, mas pegar uma iniciativa, atacar a recuperação de login no... Na web, provavelmente vai ser um projeto, não um item de plataforma.
	Mas não tem nada a bater no martelo, isso aqui a gente conversou, só que não recebeu feedback de ninguém ainda, porque a metade das pessoas não conseguiu participar do fórum.
	Não, não, não tenho negócio com você, eu acho que o... cara, o que fica mais perigoso agora é finalizar a AutoACT, cara. AutoACT e seguros, né? Seguros é assim, cara, os dois estão recebendo pressão pra gente finalizar isso aí por causa que... Cara, não faz sentido a gente começar 2027 com uma esteira antiga ainda rodando.
	Então, a gente teve algumas conversas bastante aí pra tentar acelerar a AutoACT, tá? Talvez trazer o pessoal de Catedral de AutoACT pra ajudar aqui, né? Pra conseguir dar vazão, porque... Então faz sentido a galera também atacar a coisa de catedral lá, se tem negócio de legasteiro. Daqui a três meses, que a gente tá querendo.
	2 meses e meio, deveria morrer.
	Ah, tá precisando de uma leitura, se ele tá bem ruim.
	Tá bem, mãe. Tem bastante problema lá pra resolver.
	É, por isso que a gente não conseguiu avançar a orquestração, nada disso aí, tá? Porque não tem liderança.
	Fechou?
	Vale a pena.
</content>
</page>
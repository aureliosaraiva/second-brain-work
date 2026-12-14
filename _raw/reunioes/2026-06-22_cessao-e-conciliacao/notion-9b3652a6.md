Here is the result of "fetch" for the Page with URL https://app.notion.com/p/387ed3be185b8105b08dd0f09b3652a6 as of 2026-06-22T12:05:24.878Z:
<page url="https://app.notion.com/p/387ed3be185b8105b08dd0f09b3652a6">
<ancestor-path>
<parent-page url="https://app.notion.com/p/387ed3be185b81aebce2cb2bd7ebb684" title="Cessão e Conciliação  ‣"/>
</ancestor-path>
<properties>
{"title":"Cessão e Conciliação"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Desenhar fluxos de cessão e conciliação em maior detalhe [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b808abf02d1ac43939ee4][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80c6ac76f3f1976f4a5d]
	- [ ] Realizar reunião com Sérgio na sexta-feira para discutir priorização [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b807fa72df58bd5e5eebe][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b8092bf0ddeba8ad20e56]
	- [ ] Conversar com Natália Simões ou Renata Freitas sobre processo de conciliação manual atual [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80598bebc943ee0d553a]
	- [ ] Negociar com fundos para mudança de método de pagamento de TED para PIX [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80bdb15cd037e0dc97c9]
	- [ ] Resolver problemas da calculadora que não calcula componentes específicos dos fundos [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80adb8f1c428149106ba][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b803cb283f0c93f7186da]
	- [ ] Implementar obrigatoriedade de justificativa para alteração de baixa de parcela [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b803cb283f0c93f7186da]
	- [ ] Começar a receber LAP para obter informação de renda utilizada na originação [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80858f06f9a84fc2e495]
	### Progresso
	- **Reuniões com Canastra**: Discussões em andamento sobre automatização de cessão e conciliação via API [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b808abf02d1ac43939ee4]
	- **Viabilidade técnica**: API da Canastra permite sessão automática a cada meia hora e conciliação automática [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b808abf02d1ac43939ee4][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b809cb118e434350c2f39]
	- **Arquitetura mapeada**: File Engine é o serviço orquestrador dos fundos, responsável pela comunicação de cessão [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b807ba91fd20b267b478e][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80988ba7fb1d8248877b]
	- **Integração existente**: Integração atual com Canastra acontece via AWS/S3 [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80508c57f16320db9096]
	- **Estimativa de implementação**: 1 a 1,5 meses para implementar envio de arquivo via API, receber webhook e fazer setup necessário [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80b1bce6ef3b0f63efb8][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b804ab071f64f22fecd70]
	- **Parceria Galáxia-CERC**: Possível integração com CERC para sincronizar informações de sessão e endosso [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80aaa782ebb62b54a845]
	### Bloqueios
	- **Processo não totalmente automatizado**: IDT e outros fatores dependentes impedem automação completa [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80f08227f419e80e151a][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b807da0c5f51208eb44db]
	- **Falta de sincronização com CERC**: Não há confirmação automática quando sessão ou endosso foi realizado [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80aaa782ebb62b54a845][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80a9acedc7fbc1a1751e]
	- **Método de pagamento limitado**: Fundos usam apenas TED, não aceitam PIX, o que limita horário e janela de operação [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80bdb15cd037e0dc97c9][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80638f42dda2ade70f67]
	- **Assinatura de certificado de endosso**: Não há rastreamento quando fundo faz ou esquece de fazer assinatura [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80a9acedc7fbc1a1751e]
	- **Gap de renda entre originação e pós-originação**: Não há certeza sobre qual renda foi utilizada (confirmada, informada ou presumida), varia por BU, causa rejeições de fundos [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80b8bc32e9d3665e9a35][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80338562cb2304691c66][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b802e8343e595b034559f][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b804ca9c1eabc02809548]
	- **Problemas na calculadora**: Não calcula corretamente alguns componentes específicos dos fundos, causa divergências [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80adb8f1c428149106ba][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b803cb283f0c93f7186da]
	- **Baixas de parcelas com divergência**: Baixa total com valor diferente causa rejeição de sessão inteira [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80c79044d7153fa040b3][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80d9a263e72c7b4f61b9]
	- **Falta de rastreamento de cancelamentos**: Contratos cancelados impactam esteira mas não há tracking adequado [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b8063bdf6e744dddfda32]
	- **Conciliação manual**: Processo atual é totalmente manual via e-mail e planilhas, sem retorno automatizado de fundos para sistemas internos [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b8045b892e7c66890cf44][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b8011a09afc85bb81d563]
	- **Separação de processos**: Prestação de contas (baixa de parcelas via CNAB) e gestão de estoque são processos distintos gerenciados por times diferentes [^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b80d58a5beab8885c8c4d][^https://www.notion.so/387ed3be185b81aebce2cb2bd7ebb684#387ed3be185b8087a699c3267e6170e9]
<empty-block/>
	<empty-block/>
<empty-block/>
	.
	E aí, Ivan. Bom dia.
	Você quer esperar um pouquinho?
	Bom dia.
	Nada, mexi aqui no cabo.
	Faltou a OLS ainda né? Pode começar, velho. Eu trouxe você. Eu vou ser confuso com a linha.
	Eu estou fazendo algumas reuniões com a Canastra, que é um administrador de vários fundos aí. E a gente tem conversado muito sobre o processo de automatizar a sessão e a conciliação. Pelo que eu olhei na API dele, poderia estar fazendo sessão automática a cada meia hora.
	E conciliação também automática. com a canastra também. O que eu tenho dúvida é se...
	Por onde que isso aí realmente funcionaria? Tem a informação de sessão, qual o credor. talvez o Faliengino não entra nesse caso aqui. Realmente fique long, tem que passar para o Fandeligibility. Como é que poderia funcionar um processo desse aí? Os lotes para gerar, nem que seja clicar um botão inicialmente e sincronizar via API.
	Mas queria entender mais essa parte assim, né?
	É que porque eu trouxe o Moreira então, porque ele vai saber muito mais que eu. Morena, você me corrija se eu estiver enganado, tá? toda comunicação de sessão está dentro do file engine. Tanto que os dois acabam tendo uma responsabilidade meio que compartilhada ali.
	Na minha visão, acho que nem precisava, porque o Filing D fica o registro de todas as sessões, e o fund eligibility fica o registro de todas as regras dos fundos. Tanto que o painel de legibilidade tinha várias regras ali codificadas. Os dois serviços escutam basicamente os mesmos eventos que são emitidos.
	Low é a porta de entrada pra FinOps, tudo bem? Só que Low ainda tem aquele problema de não gerar parcelas, de não gerenciar as parcelas do contrato. Então a gente precisa que Loa exista para justamente fazer a verificação. Mas a gente também precisa identificar que um contrato foi gerado. E a gente também precisa do Lua Restructuring.
	Porque a gente precisa identificar quais são as reestruturações que a gente tem. Tudo que aconteceu de sessão fica registrado lá. Eu esqueci aqui... Moreira, por favor, me complementa? Se é no File Engine ou se é no Fund Eligibility? O que eu já cliquei em securities, agora vai ser a IDT.
	Isso, tudo no Fire Engine.
	Isso causa uma confusão também. Hoje a gente tem um outro serviço que é o Kinab Engine, e ele é explicitamente para gerar Kinab. Todo mundo pode chamar ele. O file engine, não sei porque ele tem esse nome hoje, mas hoje é o serviço orquestrador dos fundos mesmo, de fato. Ele chama o kenabi engine para gerar kenabi.
	O que a gente tem de integração?
	Com a canastra específico só via AWS. Se não me engano, a sincronização acontece via S3.
	A API é da Ecoval, né? Na sessão acho que não. Só Renegade.
	Então, se a gente quiser fazer o processo de sessão automático, seria um Faleed, e ele chamaria as APIs da Canastra para fazer a sessão de todos os contratos, né? Mas isso aí tem alguns poréns, tá? A sessão em si, ela pode até acontecer de forma automática, mas ela... Peraí.
	Mas ela depende de alguns fatores que não são da gente.
	Desculpa, deixa eu terminar... Mas tem alguns fatores que vão depender da gente. Por exemplo, a IDT.
	Puta merda, velho. Por causa que o processo não está todo automatizado mesmo.
	Hoje, por exemplo, acho que a BSP que coloca. A Galaxia deve estar fazendo uma parceria lá, uma integração com a SERC. Então a gente teria talvez um serviço novo em algum ponto? Confirma que uma sessão foi feita, que um endosso foi feito, para ter tudo isso sincronizado internamente.
	Então, aí nesse ponto aí, eu acho que isso resolveria essa parte do processo. A gente tem alguma forma de sincronizar essas informações. Eu só vou gerar o loss de sessão daquilo que está sincronizado. Divergência da parcela porque eu acabei da baixa e ela não reconhece ainda.
	Tem algum contrato ali mal estruturado. Então a gente teria uma segunda camada de filtro, que seria essa sincronização com a SEC. A parceria dele está ali para garantir que, se a SEF estiver atualizada... processo de conciliação é a mesma coisa, né? De forma dinâmica, à medida que a gente recebe e abate as parcelas, a gente poderia em períodos curtos de tempo garantir a sincronização.
	Isso resolve muita coisa, e poxa, isso resolve coisa pra caramba mesmo. Só que a gente vai ter um segundo problema que envolve muita conciliação.
	O horário de funcionamento e o método de pagamento das sessões. Hoje a gente tem um forte problema que a gente usa basicamente TED. Os fundos não aceitam PIX. Não pagam por PIX. Já tá mapeado, a gente precisa conversar com os fundos pra que troque esse método de pagamento.
	Porque primeiro é TED, então a gente é muito limitado, e outra coisa é a janela de pagamento do TED. Então a gente aqui às vezes não consegue fazer a sessão porque passou dessa cotas. Isso daqui é um segundo ponto e eu acho que isso que você falou da Sesc.
	Resolveria um terceiro ponto que é hoje a gente não consegue identificar que um fundo fez a assinatura do certificado de endosso. Hoje a gente também tem esse tipo de problema. Mas o fundo esqueceu de fazer a assinatura. então acredito que isso resolveria esse terceiro ponto.
	Mas é uma conversa que eu acho que a gente precisa ter com eles, de fato. E um quarto ponto que a gente tem, que é mais aqui dentro de casa, Alguns problemas que a gente tem tanto de cálculo, de cálculo para as políticas dos fundos. E aí uma coisa que tu pode ajudar muito a gente, é saber qual renda foi utilizada.
	Explica um pouco mais, Moreira, que você está muito mais à frente desse assunto.
	A gente tem hoje um grande gap entre esteira de originação e pós-originação. Saber qual renda foi usada na formalização do contrato, né? Hoje chega em pós-originação, aí a gente olha lá no serviço de person... Ele tem aquelas três categorias de renda, renda confirmada, informada ou presumida.
	Qual tem mais chances de ser a renda da pessoa? O problema é que o processo de originação não é esse. Tem situações em que eles usam mesma renda informada, têm situações que eles vão usar a renda presumida e tem situações que eles precisam da etapa de confirmação de renda.
	Isso varia por BU, então a gente não tem como montar uma regra.
	Para a gente conseguir definir o comprometimento de renda dele. Dando o exemplo do Digio Bank, o que a gente envia para ele é o valor da prestação do cliente E qual a renda?
	E aí com essas duas informações o próprio interbank calcula qual que é o CR daquele cliente e aceita ou rejeita o contrato. Ter o valor exato de qual foi a renda, qual foi a regra definida para obter aquela renda ali, a gente não consegue ter 100% de certeza se o fundo vai rejeitar.
	Só para fechar esse assunto, Aurélio, uma das coisas que a gente precisa aqui é começar a receber a LAP. A gente já está modificando a esteira para a gente começar a receber, só que a LAPE ainda não tem essa informação explicitamente para todas as BUs.
	Isso é uma coisa que a gente pode falar depois.
	A gente está recebendo, eu estou pensando em receber a Lapa aqui, que tem um conjunto de informações lá que a gente pode utilizar que hoje a gente não utiliza. Assim como o contract lá, o geral contrato a partir do ID da LAPI. Ou seja, mandando para lá e vocês pegam exatamente a informação que foi aprovada.
	Mas isso aí eu acho que é outro papo mesmo, velho. Depois a gente pode puxar um assunto para te mostrar os problemas que a gente tem de sessão. Eu ia perguntar sobre essa ideia de usar canastra. Isso vai suportar todos os fundos?
	Aí depois a gente tem que ver lá com os outros.
	A ideia é a gente tirar o processo manual de arquivo, confere, vai e volta do processo. A gente ainda está falando de trabalhar dentro da janela comum. seria conciliado numa vez só. A gente ajustaria, não vejo um problema nesse ponto. E aí tem o ponto da calculadora, esse é um ponto que a gente precisa resolver.
	A nossa calculadora não calcula alguns componentes específicos que os fundos precisam e causa divergências. Não entendi muito bem exatamente, mas é um ponto que a gente precisa ver como é que a gente garante que a nossa calculadora tá ok, né? E um outro ponto ali, cara, que a gente vem falando bastante, que é definir como obrigatório uma justificativa de alteração de baixa de uma parcela.
	Porque, segundo eles, dá muito problema porque a gente dá baixa parcial de uma parcela? parcial não, está baixa total com valor diferente do valor total.
	Isso acaba voltando a seção inteira por divergência.
	A gente tem um problema também de cancelamento de contratos. Tem alguns contratos que às vezes são cancelados e acabam impactando no início da esteira, que é ali na BSB. E a gente também não tem esse tracking.
	Às vezes a gente já achou problemas aqui de que teve contratos que não foram... Ele fez um contrato, depois ele renegociou esse contrato duas vezes. Um desses contratos não foi quitado e o outro foi cancelado. Não, não, desculpa. Isso é bem. Ok, acho que parece ser factível fazer a integração com a Kanastra.
	Na visão de vocês, qual seria o esforço para a gente implementar? O que é que você acha, Moreira?
	Pensando só nesses três cenários, fazer o envio do arquivo? Receber um webhook de resposta? Um monte de setup pra se fazer aí pra isso funcionar, mas em escopo não parece ser gigantesco não.
	Já tem que ser mais criativo.
	Mas acho que talvez daria para fazer isso em menos de dois meses? Acho que um mês e meio.
	ele seleciona a sessão, mas poderia ter uma opção ali de enviar via API. A gente valida e manda isso. Aí tem a conciliação das parcelas.
	Hoje o processo de conciliação é manual também, né? Eu ia perguntar o que a gente está chamando de conciliação. À medida que a gente for recebendo os valores aqui, ou fazendo a sincronização de conciliação aqui. Hoje é um processo só de ida. A gente gera um CNAB no ecossistema Creditas em Service, ainda para ser mais específico,
	O analista baixa esse arquivo e faz o upload em algum sistema do fundo. Mas tem zero retorno de fundo para service e o fundo para file engine. O que a gente tem é bem manual mesmo, eles recebem um e-mail. Eles recebem um e-mail com o histórico do fundo, e aí eles criam uma planilha.
	Eles até fizeram um make pra isso, uma automação, que eles postam no canal, cara, eu só não me esqueci qual é o canal. Mas isso é bem manual mesmo, não existe nada não.
	E se aquele contrato foi dado baixa também. Isso é importante porque se eu tenho processinho da minuta e não recebi retorno ainda, aquele contrato não deveria entrar em nenhum lote novo de sessão. Porque é o que a Erica comentou, que às vezes eles fazem uma sessão, né?
	A gente faz a sessão informando que a parcela já foi paga? A gente já mudou o arquivo de conciliação, só que isso não. de fazer endosso, eles não conseguem porque está divergente os valores.
	Eu te pus no canal onde eles fazem isso. Aí uma pessoa boa pra gente conversar como é que é esse processo é a Natália Simões. Ou a Renata Freitas, que também é interessante. É até uma dor que eu sinto em finding. Eles usam muitas coisas por fora. Até para receber já é e-mail.
	Isso, exato. Mas até pra gente matar alguma coisa rápida hoje. A gente poderia muito bem escanear e-mail, receber esse CSV e assim por diante. Hoje é feita uma automação para isso, porque ele não tem funcionalidade no sistema. No dia em que a gente puder realmente ter um estoque de funções mais prioritário, acho que vai ser muito bom, cara.
	Essa baixa de conciliação é feita diretamente, ele não passa pelo fallenge?
	Eu vou fazer uns desenhos de algumas ideias aqui. Eu vou ter uma reunião com o Sérgio na sexta-feira. Precisa de 15.
	Só um parênteses rápido aí que eu acho que está rolando uma interseção entre dois processos aí. Uma coisa é a prestação de contas ali. que manda um kinab que serve como uma espécie de relatório do que chegou de dinheiro no fundo. Que aí ele usa isso para baixar as parcelas.
	E outra coisa é o estoque, que é colher o retrato do fundo de como estão os contratos. Então, prestação de contas baixa parcelas e com isso elas somem do retrato do fundo, mas são dois processos distintos. Quem faz a prestação de contas é o time da Carla Moreira? De qualquer forma, o Rafael Macedo vai saber mais específico quem cuida disso hoje.
	Mas não acho que é o mesmo pessoal que cuida dessa parte de gestão de estoque não.
	Seria uma boa a gente começar a desenhar esses fluxos, não desenhar só alto nível. Eu posso te chamar pra gente conversar? Legal, você conseguiu me enviar?
	E lá eu vou bem mais alto nível, não vou entrar muito no detalhe. Mas é para ver esse ponto para gente tentar conseguir priorização ali. É algo que ele já quer priorizar, só que ele não tá sabendo exatamente o que precisa. Essa parte da CERC ainda não tem.
	Official.
	Valeu, gente. Obrigado pelas explicações aí. Valeu Bom dia Até mais Bom dia gente.
</content>
</page>
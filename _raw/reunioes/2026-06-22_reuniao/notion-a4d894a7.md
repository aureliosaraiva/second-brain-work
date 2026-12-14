Here is the result of "fetch" for the Page with URL https://app.notion.com/p/387ed3be185b80b0bd64dc83a4d894a7 as of 2026-06-22T13:00:43.601Z:
<page url="https://app.notion.com/p/387ed3be185b80b0bd64dc83a4d894a7">
<ancestor-path>
<parent-page url="https://app.notion.com/p/387ed3be185b80e6bc6cd7ea6043f92e" title="Cancelamento de contrato e orquestração de steps — 22/06/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"Reunião <mention-date start=\"2026-06-22\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Confirmar qual é o ID de análise e qual campo está vindo via evento (alguns campos não estão no created do Avro) [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b803f9741cf20fe655407]
	- [ ] Linkar ideias sobre cancelamento de contrato e avisar o time [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8051a531fbff9d7bb344]
	- [ ] Avaliar necessidade de ajustes em AutoFin relacionados à nova arquitetura [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8051a531fbff9d7bb344]
	- [ ] Discutir na próxima segunda-feira a implementação de SocketIO para notificações frontend [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80568abad82342887423]
	- [ ] Avaliar uso de step intermediário (processing) para widgets que criam intenção [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80c3a025c2e3a8143b8b]
	### Progresso
	**Cancelamento de Contrato** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80ceaa37d96d7df9777b][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80de844be8ddba95d96d][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8016923ccf50ddbd0be2]
	- Discussão sobre necessidade de cancelamento de contrato em AutoAct vs AutoFin
	- Em AutoAct, cancelamento não parece urgente pois desembolso acontece logo após assinatura do contrato [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8029b64af69128db3748]
	- Em AutoFin, cancelamento é mais crítico pois contrato é assinado antes de biometria e comprovação de renda, podendo necessitar múltiplos cancelamentos e re-emissões [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8049954bd4cda4de9f08]
	- Definido que cancelamento seria mais responsabilidade da BSP, com notificação via evento para o orquestrador [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8016923ccf50ddbd0be2]
	- A LAPI escutaria eventos de BSP Contracts e enviaria sinal para orquestrador [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80d18784d2c0fb1b9bac]
	- Validação principal: verificar se dívida já foi paga (se sim, não pode cancelar) [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b802f8c66df240857b4e3]
	**Estrutura de Análise (Analysis Items)** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8015a929ea2ab15da30b][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80e684d1c28f157199e2]
	- Time está alinhando como expor informações de análise no evento de step created para sensibilizar o orquestrador
	- Decisão de manter estrutura compatível com modelo usado atualmente, sem grupo guarda-chuva [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8077b1cfec7358245bdc]
	- Ao invés de passar todas as informações no evento, passar apenas o ID da análise [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80e2bc8dd78a32aa6bee]
	- Orquestrador fará GET da análise quando necessário para tomar ações [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80e684d1c28f157199e2]
	- Step de backoffice concluída é gerada automaticamente após conclusão de uma análise [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80ceb0bfd2ecf7794b68]
	**Validação de LAPI de Usuário** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b801984fdcc8c2b696cd7][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80819175cf2207779f36]
	- Implementado pre-render no Fastify no Customer Journey Web que valida se LAPI enviada pelo front pertence ao usuário [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b801984fdcc8c2b696cd7]
	- Solução será mantida no CreditasLab para validação [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80fdb957c9c38b07c374]
	- Discussão sobre colocar validação dentro do plataforma GraphQL como factory que pode ser invocada nos métodos desejados [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8063a10cf7f8f5cb9b87]
	- Decisão de automatizar validação via define route (similar ao backoffice) para evitar esquecimento em novas rotas [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8020aa33d2b127f790ca]
	**Widgets e Estados de Step** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80cd9280fb9712e8baa5][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b809791e5fc3ddb2fd862]
	- Cada vez mais widgets precisarão criar intenção, gerando mais loads na experiência
	- Em benefícios, foi usado step intermediário "processing" além de "pending" para facilitar carregamento no front [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b809791e5fc3ddb2fd862]
	- Processing indica que backend já gerou intenção com ID disponível, facilitando carregamento de componentes como Trust [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80c3a025c2e3a8143b8b]
	- Time considerará implementar SocketIO para notificações frontend ao invés de usar Ably (serviço robusto demais para necessidade simples) [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80568abad82342887423]
	**Refluxo e Alteração de Dados** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b803f9741cf20fe655407][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b801c8029c5729665610f]
	- Discussão sobre necessidade de reabrir steps quando renda do cliente muda [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b801c8029c5729665610f]
	- Precisa identificar propriedades que devem emitir sinal para orquestrador [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b800d88ead6e3ce810ef7]
	- Alterações podem vir de múltiplas camadas: person, asset, application, etc. [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8003b7baf21f1507e4ac]
	- Sistema deve ser flexível para produto definir quais mudanças triggam refluxo [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80ff95d4c0c38e98b89c]
	### Bloqueios
	**Cancelamento de Contrato - Casos de Uso Indefinidos** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80de844be8ddba95d96d][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8016afd3c7ed2e9b19dd]
	- Use case de cancelamento de contrato ainda está nebuloso
	- Necessidade real não está clara: cliente geralmente quer alterar condição da proposta, não cancelar o contrato [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8016afd3c7ed2e9b19dd]
	- Cenários são raros e vale entender melhor com time de formalização [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80328900db255e8edc1c]
	**Complexidade do Orquestrador** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80e684d1c28f157199e2][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b808987aeed374fb8432f]
	- Debate sobre adicionar mais complexidade ao orquestrador fazendo GET de análises vs manter independência
	- Trade-off entre flexibilidade de médio-longo prazo e carga inicial de criar estrutura [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b800e8912cb5e1a45040a]
	**Propagação de Token e Autenticação** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80a0b026fc0d2f541d6b][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b80f9a0d5d24aeaaaad15]
	- Implementar autenticação via token em todos os serviços (Asset, Trust, etc.) seria refactor grande em várias aplicações
	- Muitas particularidades do sistema dificultam solução genérica [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b809a9fb0cb21652e59af]
	**AutoFin - Estrutura Legada** [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b8049954bd4cda4de9f08][^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b807ba9cbdf89de8309c3]
	- AutoFin precisa assinar contrato antes de coletar biometria e comprovação de renda
	- Pode necessitar múltiplos cancelamentos e re-assinaturas conforme descobre informações do cliente
	- Problema ainda não tem solução definida [^https://www.notion.so/387ed3be185b80e6bc6cd7ea6043f92e#387ed3be185b807ba9cbdf89de8309c3]
<empty-block/>
	<empty-block/>
<empty-block/>
	Yeah.
	Bom, vamos começar né gente? Cara, eu queria trazer um ponto. Os produtos estão indo mais em contra o pessoal, está em necessidade de cancelar estepe. Cancela o contrato.
	Eu queria trocar uma ideia sobre, Aurélio. Não sei se você tem alguma visão, mas isso afeta diretamente o fluxo. ele cancelando o contrato, eu entendo que a gente vai ter que notificar o orquestrador de alguma forma, e hoje ele só escuta as ações via step.
	Nesse cenário onde seria cancelado um contrato gerado, a gente poderia rodar um refluxo? do cliente selecionar a proposta novamente, mas não tá claro pra mim como que seria essa jornada. Tanto via back office ou quanto via autoatendimento do cliente.
	Seria algo que talvez a gente precisaria ter. Por isso que a gente nem tinha falado desse cara, vamos desenvolver o cancelamento de contrato. A partir do momento da assinatura do contrato, o orquestrador já vai fazer o gravame, já vai fazer o desembolso. Ou seja, eu não posso cancelar o contrato, eu já fiz o desembolso.
	Qual é a janela de oportunidade que alguém de formalização teria para cancelar um contrato? Claro, eu posso cair numa conversione depois da assinatura do contrato. Então, eu me questiono em que momento a gente tem esse cancelamento do contrato. Quando a gente olha para autofim, a gente tem cancelamento de contrato, por quê?
	Uma das primeiras coisas que o cliente faz é assinar o contrato. Depois que assina, eu faço o processo de comprovação de renda, coleta de documento, outras coisas assim, que eu posso, dependendo dos valores que eu estou inserindo ou dependendo das análises, eu posso ter que refazer um contrato. Eu posso ter que recancelar um contrato e recriar ele novamente por causa que mudou a renda do cliente ou o cliente mudou a proposta.
	porque ele descobriu assim, ele colocou a renda de cinco mil e de repente, na hora de comprovar, ele colocou dez. E aí a gente ofereceu para ele: 'Olha, com uma renda de dez mil você consegue pegar 30% a mais. Você quer?' Ele pode pegar. Aí sim, aí eu tenho o processo de cancelar aquele contrato, né?
	E remite um novo contrato licita, só que aí isso está dentro de um processo automatizado e não processo de backoffice. Pode ser qualquer, dá na mesma. Mas qual que é a questão de negócio? Por que a gente antecipa a assinatura do contrato em autofim? comprometimento do cliente.
	O contrato é meramente figurativo. Enquanto o cliente assinou não significa que ele está devendo para a Creditas e que ele tem que fazer a alienação. Mas o fato dele assinar contrato faz com que ele pare de procurar oportunidade em outros bancos, no caso estou falando de financiamento de veículo, e passe a focar em fechar o contrato com a Creditas, e não em ficar procurando Santander e Itaú e tudo mais, porque ele já assinou o contrato.
	Então, gera um efeito psicológico aí de comprometimento. Mas esse contrato só é realmente efetivado quando é feito gravando eles de bolso.
	Então por isso que tem esse fluxo aí, tá? Boa. É, vai ficar mais fácil, né? Autoactive, no caso, na nova esteira.
	Bom dia, pessoal. Eu estava explicando que a gente está falando de cancelamento de contrato. E eu estava explicando que eu não vejo que a gente precisa de cancelamento de contrato. Hoje na esteira atual de auto equity, eu tenho cancelamento de contrato porque eu tenho um processo automatizado e dá tempo de cancelar.
	Agora só tem um processo automatizado, em que momento que eu vou cancelar o contrato? Isso em AutoAct, mas aí eu estava explicando que em AutoAct a gente não precisa se preocupar agora, não parece um problema, mas quando a gente olha para AutoFin. Isso é um problema para outro fim. Por quê? Porque eu preciso assinar o contrato antes de coletar biometria, rodar comprovante de renda, rodar um monte de coisa. Porque eu posso precisar inteirar, fazer vários cancelamentos de contratos e assinatura novamente à medida que eu vou descobrindo mais informações do cliente.
	Então, algo que a gente não sabe resolver ainda.
	Em auto equity, algumas consultas que eles só fazem lá mais pra frente, eu acho. E aí dá problema.
	Para cancelar mesmo acho que hoje nem tem. O pessoal de Contratos estão desenhando o backoffice de Contratos, então a gente tem a Lapp geral e tem a aba Contratos. Eles focam muito em cancelar contrato. Esse use case pra mim ainda tá bem nebuloso, sabe?
	qual que é a necessidade de cancelar um contrato? Então, é por isso que eu estou trazendo esse ponto aqui para a gente. Mas eu acho que a ação de cancelar um contrato quando for possível não é a ação principal, né? Na verdade o cliente... Ele não quer cancelar o contrato, ele quer alterar alguma condição da proposta, e isso é uma ação de cancelar um contrato já assinado.
	Ou as vezes no pagamento da dívida. Eu não lembro exatamente o case, acho que vale a gente entender com formalização ali. Mas são cenários bem raros assim, não é o comum não. Mas hoje, por exemplo, os fluxos que entram para a BSP não tem cancelamento.
	Era o de contra, aquele fluxo de BSP contra. A nova API deles eles vão disponibilizar para as BU fazerem o gerenciamento disso e tem um recurso para cancelar. Mas antes de desembolso. Beleza, só tô pagando dívida.
	mas se eu já paguei alguma dívida eu já não cancelo mais esse contrato. Mas o fato de cancelar um contrato a gente deveria de alguma forma prever dentro do workflow. Não precisa para agora, talvez a gente possa deixar para depois. Sim, é que eu acho que o cancelamento de contrato me parece uma coisa mais de BSP. Aí não sei o que vocês acham disso. Imagino que o disparo teria que ser primeiro um pedido para eles, e se eles confirmarem entrar como um sinal no workflow.
	Ou a gente pode ter alguma regra no workflow para falar aqui eu também não quero cancelar. O que você disse ali, pelo menos no backoffice de contracts, seria meio que chamar API direto de contracts, cancelando. Se deu tudo certo, é notificado o back-end ali e é emitido o evento de step.
	Isso porque me parece mais uma regra. Claro, a única regra que a gente tem que validar é... Porque já paguei ou não a dívida.
	Dentro do workflow, a gente criaria mais steps lá?
	A lápide foi descartada, eu descarto. Mas será que a LAPI escutaria os eventos de conta que ela faz o envio sinal para o orquestrador?
	Eu acho que seria o autoact Lawrence.
	Escutou o evento de BSP Contracts?
	Teoricamente, a LAPI conhece o contrato gerado.
	É verdade. Só que eu acho que a gente tem que fazer uma marcaçãozinha porque HOMM não passa por BSP. Ele vai ter que forçar de forma diferente. É, manter por dentro da LAPI mesmo já que a gente já tem o conhecimento do contrato.
	A minha dúvida é se é mais produto que a gente vai fixar. Nem customizar, hoje a gente tem o Auto-Act Loans. os produtos, né? Poderia estar junto nesse escopo de contrato também, no meu entendimento, sabe?
	Mas, bom, era mais essa dúvida que eu tinha, mas acho que tá fazendo sentido a nível macro. ヤマデスだ。
	A gente pode botar no Autoact Log, mas é um bom ponto. A gente está caminhando para ter algo genérico. Algumas configurações localizadas de produto. Mas o orquestrador funciona? Essa abordagem me parece que são os prós e contras para tudo. Na hora que a pessoa for fazer, ela tem que conhecer um pouquinho de cada, como é que mexe lá no front-end, mas aí a gente com o time aqui está para ajudar nisso, nesse setup inicial.
	Depois também que tem o formato pronto, já deslancha, né?
	Não, beleza, deu uma clarificada. Mas não é do mandor de agora, mas é bom a gente ir pensando ali principalmente contra as necessidades que o pessoal tá trazendo. Vou linkar essas ideias e qualquer coisa aviso vocês de novo. A gente tinha que ajustar alto-fina em algum momento.
	Se a gente fizer nosso trabalho bem feito aqui em Auto Actions, Sabe, porque teoricamente o fluxo é o mesmo. O que impede hoje, a parte de contas? O restante ele teria que fazer a sincronização de eventos. Existe o foco de restructuring em autofin? Ali não tem nem o problema do vínculo ali de base antiga, base nova, né?
	Direto para a produção. Talvez eles até criem alguma coisa em acquisition. Caraca, entendi. Tudo com parceiros mesmo. E aí o lojista oferece, ó, tem dez bancos aqui. E aí um deles é a Creditas.
	Cara, na prática a BSP Control já tá meio que preparado pra gente antecipar assinatura de contrato, né? Aqui pra ajudar na nova esteira de AutoAct se adequar ao widget e as novas APIs de contracts, então tá meio que caminhando pra isso, Aurélio. Então, teoricamente a gente consegue fazer.
	Deve ter mais algumas particularidades pequenas, mas não deveria ser muito difícil de identificar. E em análises também eles usam.
	A gente mata todo o ecossistema de AutoFim praticamente. Então, mas é que tá, eles precisam? Porque na verdade é a mesma coisa. Agora, se eu tenho um processo decisório automatizado aqui, eles vão usar o mesmo. A gente conversando sobre isso, né? E a gente perguntou sobre isso.
	Isso, aí fica igualzinho, análise de item. Coloca um grupo sempre fixo, e o analyze de item a gente coloca lá. aí vai ficar totalmente compatível com como funciona a tela deles.
	Só a questão do grupo ali não sei como é que fica, porque eles têm validação na tela. Então eles poderiam customizar esse jeito de criar os grupos.
	fazer análise de itens?
	Assim, eu manteria aquele group e analisaria. Mas aquela estrutura tá bem flexível pra gente aceitar qualquer coisa. Aí eu tenho dados pessoais, tá? E dentro dele cada campo é um analisar item. Eu tenho cada campo para analisar. Sobre o nome tá ok, e-mail tá ok, contato tá ok.
	A gente precisa utilizar ela? Cara, não precisa, ela está flexível, né? Eu só colocaria para a gente ter os motivos claros ali. A ideia não era nem tirar, era manter do jeito que está. Mas ao invés da gente preencher o grupo, a gente colocaria no grupo o step mesmo.
	E a gente usa análise de item. Hoje a gente está pensando mais para ter um formato para, na sequência, se a gente precisar. Porque hoje realmente é um para um. Aquela análise que a gente tem hoje é um para um. Mas imagina que eu tenho lá análise guarda-chuva de contrato.
	A estrutura é assim, eles usam o analysis. E aí, o item desse grupo é inelegível? O que a gente está propondo é que a nossa análise não é um guarda-chuvão, pelo menos agora. Aí fica no mesmo modelo que eles usam hoje. Se a gente precisar, como o Marcelinho comentou, ter o guarda-chuva...
	Do mesmo modelo que eles usam hoje. O grupo seria a renda, aí vai ter documento e o item é referente a esse grupo.
	bloco renda e o item renda. Boa, aí por que a gente tá discutindo isso? Porque o orquestrador precisa ser sensibilizado. Então a gente precisa expor essa informação no step, no evento de steps created. Então a gente vai trazer esse análise item para dentro do...
	Aí no evento de step, será que vai ser útil de alguma forma? A princípio a gente está pensando sem o group, direto análise de items na raiz. Guevenko ali.
	Mas será que a gente não tem um campo flexível em step?
	Hoje não. Deixa eu ver. Não reference source? Normalmente a gente passa muito ID ali, tá, Aurélio? AutoRefine manda bastante isso aí como objeto. Eu tô sugerindo espontâneo. ou a gente cria um campo só para ter isso. Eu não repetiria todas as informações.
	e a razão que o orquestrado deveria lidar. O orquestrador fazer o GET da análise e aí sim tomar as ações. Só pelo ID que hoje já vai ser trafegado? Na verdade, o Marcelinho trouxe esse ponto que vai trazer mais complexidade para o orquestrador. O que eu falei daquilo, pensando se a gente passar, por exemplo, o ID, eu acho que não teria problema. Acho que pelo menos o ID a gente precisa passar no evento.
	Eu imaginava.
	Isso, mas no...
	Porque imagina que o evento é volátil. Não, mas porque assim, quando a step de backoffice é criada... Ela não leva ID de análise. Quanto a análise for concluída, aí sim vai ser criada uma step com ID. Isso, mas o resultado já está definido. O ponto era esse, se não fluir para estepe.
	Isso, então, mas a step do backoffice concluída, ela é gerada somente automaticamente a partir da conclusão de uma análise. Sim, então é automático. Quando eu dou um approve ou reject, ele cria automaticamente.
	Assim, daria para buscar, qual que é o problema que a gente ia ter? A gente ia perder aquela flexibilidade que a gente tem do orquestrador ser totalmente independente, né? Eu não vejo isso como um problema. O que eu vejo como problema é se o orquestrador tivesse que consultar outras APIs fora do ecossistema de uma aplicação. Vamos consultar uma decisão de uma política para tomar decisão.
	A gente já não tá usando a lápide naquele teste. É, a gente já tem piada lá, inclusive.
	Cara, eu vejo essa forma mais médio-longo prazo evolutiva, mais fácil de se convergir. Acho que tem uma carga no início, para a gente criar a estrutura, as filas para consultar. Aí a gente não se amarra contrato e fica flexível.
	porque vai ser dentro do loop, ele vai precisar dessa informação.
	Caramba! Tá bom, gente, obrigado. Acho que funciona colocar só o ID. Ele busca o identificador ali.
	Vou só ver essa questão como a gente armazena esse identificador. Passou noção.
	Eu vou confirmar qual que é o ID de análise e qual campo você tá vindo de fato via evento porque tem alguns campos que não estão no created do Avro ali. Aí eu te aviso. Tem um outro ponto que a gente precisa ver ainda. Quando a renda da pessoa foi alterada.
	O que a Lapa conhece da pessoa? Ela vai saber que mudou a versão da pessoa.
	A gente precisa ver em algum momento. Para reabrir algumas steps, né, caso a renda do cliente mude, porque alguma step é sensível, por exemplo, análise de crédito ou uma proposta do cliente. Na minha task eu coloquei separado em dois tópicos mesmo. Eu coloquei como troca de informação já validada, mas na verdade acho que aqui é um pouco além.
	identificar aquela propriedade. Talvez acaba sendo uma reação ao sistema externo. Emitir um sinal para o orquestrador. Eu acho que vai ser um pouquinho maior de cadastro, porque tem que ser flexível para o produto.
	Acho que renda, beleza, mas pode ter mais algumas coisas em person que podem impactar um trigger dessa mesma forma. Eu não acho que seja flexível tanto assim. Claro, teoricamente as steps de documento é a mesma para todo mundo. Mas é que na política X depende da informação Y também.
	Mas eu entendo que pode ser até um misto disso. Um básico pra todo mundo que vai ser um sinal. Não quer dizer que vai fazer alguma coisa. É um sinal que vai entrar lá no orquestrador. Aí o orquestrador, dependendo da modelagem, a pessoa reagir ou não.
	E qual é a origem dessa alteração? Pode ser consultor? A informação vai ser alterada em N camadas. Pode ser o asset, ah troquei a placa.
	Pode ser uma outra parte de uma aplicação.
	Bo.
	A application está emitindo os eventos. Pode ser, por exemplo, se eu alterei a condição. Poderia mudar a condição, mas a condição muda o price.
	Esse é um bom ponto. Hoje a gente não possibilita o cliente alterar a proposta puramente falta de fluxo. A gente não precisaria rodar políticas se o cliente alterou o prazo ou o valor solicitado? Autoactional, já passou em crédito, já está aprovado.
	Eu queria mais ainda, opa, então manda um holerite aí. Mas aí é a comprovação de renda, né?
	Isso, mas como é que a gente vai fazer? Realmente, do ponto de vista de extração é simples. Ele emitiu esse evento aí de "olha, eu quero pegar mais", mas seria um evento especial aí, né?
	Vou fazer um upsell, tipo isso.
	Aí ele teria que reprocessar tudo.
	Tá bom.
	Agora para a gente Marcelinho. Liberou o estresse. Sim, eu queria trazer dois pontos bem rápidos. Coitado que você tinha ficado em dúvida, né?
	Eu queria falar sobre... A questão da lápide, né, se aquela lápide que está sendo enviada pelo front é realmente do usuário. E aí, Aurélio. Eu criei um Fastify aqui, ele tem esse pre-render aqui. Antes de chegar no render do endpoint, ele vai lá na Krita Lab e retornar o array de lápis do cliente.
	Só que aí, cara, eu fiz isso aqui no Customer Journey Web. Aí eu tenho que replicar isso pros widgets também, pros endpoints internos dos widgets também. Eu pensei comigo ontem mesmo, tipo, tava refletindo sobre isso aí, e talvez, cara, seria uma boa a gente colocar lá no CreditasLab, o que você acha?
	Direto em cada método aqui uma validação antes. Só que aí, beleza, tem esse ponto de trazer pra cá. Mas também tem um ponto de você estar tudo bem, porque isso aqui é um pooling. Tá tudo bem a gente ficar requisitando toda hora?
	E se virar um problema a gente coloca um cache nesse Adpot. Beleza, é mais porque eu falei poxa. Aí o BFF retorna um 404, aí o código de erro eu só... Para a gente ter um app disso no Datadog. Esse ponto eu vejo sem uma coisa muito mais que isso, na minha visão.
	secreto, real.
	Dado um token de usuário, não teria como a gente fazer uma forma mais geral de ele não ter acesso à autorização? Em plataforma EAD que não se refere a ele?
	eu poderia colocar uma restrição na própria LopRequest de que o acesso a ela é somente via token, ou seja, eu tenho que propagar o security context assim como faço com o parser. E aí eu conseguiria determinar se eu poderia ou não ter essa informação aí.
	Mas isso não seria no authentication library na spring, por exemplo? Eu já anotei. O JavaScript não usa a biblioteca do Kotlin. Que é onde ficam as nossas carries aqui. Opa! Não daria para ter um componente mais macro ainda, saindo via POM, um plugin?
	ele teoricamente faz esse processo. Mas aí eu tenho que colocar essa restrição na application. Garantindo a propagação de todo o processo ali. Mas a gente faz algumas chamadas nos Widgets, eu chamo Asset, eu chamo Trust. E aí acontece, a gente teria que fazer com que todos esses serviços tenham a mesma camada de autenticação via token.
	Então é um refactor bem grande em várias aplicações. Eu acho que para o modelo ideal a gente deveria caminhar talvez para esse cenário. Mas eu acho que tem que pensar em como coordenar essa execução. Mas a gente tem camada para isso. A gente poderia ter esse controle. O mesmo tipo de controle.
	E eu acho que tem muita particularidade do sistema. Eu não posso simplesmente... Eu vejo se essa person está presente dentro de algum participante. Mas como é que eu pego o do garantidor?
	Por isso que eu falo que é mais do sistema. Entendi, então eu mantenho no Krita's Lab. Mas é uma boa provocação. Isso aí não faz mais sentido estar na LAP, Mati? outros produtos que nem o Aurélio falou. Outra plataforma, tipo assets da vida, tem widgets que talvez fazem requisição direto pra lá, né?
	Quem estava fazendo o controle de autenticação era a Trust. Vou ter que em todos os serviços. Mas eu entendi que você ia fazendo um get by current. Dentro do plataforma GraphQL, que eu consiga invocar é uma função, uma factory talvez, que eu consiga invocar nos métodos que eu quero colocar validação.
	Aí tem um create step, tem um get step. Vou chamar o método antes aqui. Você quer colocar a restrição dentro dos itens? Isso, tipo isso, exato.
	Ah tá, eu esqueci de um ponto muito importante: eu passaria um parâmetro get. Se eu quiser validar e aí ele entra a regra. Tá, beleza. Fechou, então. E aí, só um outro detalhe, certo? Sim, realmente perdeu um pouco aqui. O problema é que esse pré-render de validation tá muito manual.
	cria tudo automaticamente. Eu passo, por exemplo, o path, outras informações, mas tudo que eu quero como default está inserido automaticamente. porque alguém vai colocar uma nova rota aí amanhã e a pessoa vai esquecer de fazer o preheader. No backoffice que você fez, tem o define route.
	Se eu quiser colocar qualquer coisa a mais ali, eu coloco. Legal, beleza.
	Fechado. E aí, o segundo ponto que eu ia trazer, até falei com o Marcelinho, mas acho que não é possível, mas... Cada vez mais a gente vai integrar widgets que precisam criar intenção, né? Pelo fato de precisar criar intenção, a gente vai cada vez mais ter loads do nosso lado ali na experiência.
	Renato, você lembra que no contador de fluxo de benefício você conseguiu trazer os IDs? Antes, né? No workflow já com o ID do contrato bem antes, né? Na verdade a gente usava o campo da step, o reference key. A gente tá fazendo um pouco diferente aqui, tá, Mati?
	Mas só avisando desse ponto também, talvez na experiência a gente tenha que estar sempre alinhando algum load. Por exemplo, às vezes a gente quer colocar um skeleton em tela. Conseguiu fazer lá em benefícios?
	Aqui seria um step intermediário, tá pessoal? Por exemplo, hoje a gente tem o step pending e a ação dele completa ou rejeitada, né? Em benefícios, a gente tem o pending? E a gente tem o processing. O que é o processing? É justamente o backend já gerou a intenção ali na interest, enfim, nas plataformas. Esse processing quer dizer que ele...
	Ele tem o ID daquela plataforma pro front ficar mais fácil, porque ele só precisa carregar o componente de trust, por exemplo. não precisa ter um loading do lado dele. Eu tinha conversado com o Marcelinho sobre isso. A princípio, não afetaria o orquestrador. Era um ponto que a gente poderia voltar a conversar.
	Mas médio e longo prazo, eu não sei se a gente controlar isso por step faça sentido. A Blai, não sei como que é o nome.
	Não sei se vale a pena a gente...
	Beleza. Vamos puxar isso na próxima segunda então? A princípio deveria ser simples, a ideia é subir uma aplicação nova chamada SocketIO. Se vocês quiserem dar uma olhada aí. A gente não paga e pelo que a gente precisa só notificar coisa front-end é o suficiente.
	A gente contratou o Ablee para fazer processo de comunicação. Toda a mensagem de WhatsApp, e-mail, SMS e as mensagens de WhatsApp. Só que é um serviço robusto demais para um negócio tão simples que a gente quer. É, e o fato é que ele criptografa perante o servidor.
	Nem o servidor sabe. Valeu. Boa semana aí.
</content>
</page>
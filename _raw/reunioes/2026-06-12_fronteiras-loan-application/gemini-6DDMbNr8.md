# ð Observações  

 jun. 12, 2026

## Fronteiras Loan Application 

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com) [Caroline Rezende Imbimbo](mailto:caroline.imbimbo@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com)

Anexos [Fronteiras Loan Application ](https://calendar.google.com/calendar/event?eid=N2hoNjE0b2lobDVlMW12M285ZWplMmo4cDMgbWFyY2Vsby5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?usp=drive_web&tab=t.qcada9uqwh2) 

  
  

### Resumo

O projeto de campanhas de precificação foi apresentado com definições técnicas de arquitetura para escalabilidade e integração.  
  
**Arquitetura e Processo Campanhas**  
O projeto utiliza campanhas diárias para oferecer valores assertivos via consulta de dados internos. O sistema foca em pré-análise estruturada para evitar políticas rígidas prematuras.  
  
**Fluxo Técnico e Integrações**  
A jornada orquestrada utiliza Lead Application para gerenciar contratos e refinanciamentos. A equipe definiu a utilização de uma lista de related\_contracts na estrutura de dados para garantir expansão futura.  
  
**Mitigação Riscos e Escalabilidade**  
A estratégia atual prioriza a simplicidade cancelando propostas obsoletas em vez de realizar fluxos complexos de atualização. A plataforma evolui para uma arquitetura escalável com foco na reutilização de componentes.

  
  

### Próximas etapas

  - \[O grupo\] Ajustar Aquisition: Realizar ajuste no modulo de aquisicao para evitar o disparo automatico de fluxos ao criar uma aplicacao. Impedir o inicio do processo sem a devida validacao.
  - \[O grupo\] Definir estrutura LAP: Finalizar a estrutura da lista de contratos relacionados na aplicacao de emprestimo. Garantir que a implementacao seja generica para suportar diversos produtos.
  - \[O grupo\] Planejar refluxo: Estruturar o fluxo de reprocessamento para reagir a mudancas no estado dos contratos durante a jornada. Analisar como integrar gatilhos externos ao orquestrador.
  - \[O grupo\] Integrar plataforma Home: Realizar a integração da plataforma Home durante o quarto trimestre. Iniciar o desenvolvimento estrutural necessário para o uso da tecnologia.

  
  

### Detalhes

  - **Contexto e Objetivos do Projeto de Campanhas**: Marcelo Lucio Onofre Nogueira explica que projetos anteriores falharam devido à ausência de um processo de execução em lote no setor de Pricing. O projeto foi reativado utilizando o conceito de "campanhas", que permite a execução diária e utiliza uma base de dados de 200 milhões de CPFs, cruzando informações internas para oferecer valores mais assertivos aos clientes. O processo de pré-análise utiliza diversas bases internas para definir regras de elegibilidade, reduzindo o funil de clientes sem aplicar, nesta etapa, as políticas rígidas do Crio ([00:01:20](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.4pnx0ui4d1nh)).
  - **Processo de Pré-Análise e Precificação**: O sistema fornece valores pré-analisados em vez de pré-aprovados, pois os clientes ainda passarão por políticas de crédito mais criteriosas em etapas posteriores. A abordagem assume um modelo um para um inicialmente, onde clientes aptos a reestruturar contratos (como home ou auto) passam por uma análise que considera limitadores, IOF compensatório e dados de contratos ativos ([00:02:35](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.kwbm07g79cnt)).
  - **Visão Futura de Refinanciamento**: Ivan Domingos Francisco ressalta a importância de projetar a solução considerando a intenção futura de permitir que clientes refinanciem pacotes completos de contratos. É crucial que o desenho técnico comporte a possibilidade de reestruturação de múltiplos contratos simultaneamente, como First Low e cartões de crédito convertidos em CCB, sob uma única jornada ([00:06:14](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.66bpo1w04u21)).
  - **Fluxo da Jornada e Disparo no Mobile**: Marcelo Lucio Onofre Nogueira detalha que o disparo da campanha ocorre quando um card aparece no dashboard mobile após a validação no RDA. Ao clicar em simular, o cliente entra em uma jornada que redireciona para um orquestrador. Paralelamente, o sistema consulta a aplicação de empréstimo (Loan Application) para enriquecer a Lead Application (LAP) com dados de ativos e pessoas, identificando o contrato ativo a ser trabalhado ([00:07:14](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.tdn8mvt9zpqm)).
  - **Criação da Lead Application (LAP) e Workflow**: A LAP é criada contendo a operação de reestruturação, embora o subtipo (refinanciamento, aditivo ou renegociação) seja definido pela política de decisão. O fluxo, que inclui o componente de Crio, verifica a validade da campanha e recalcula limitadores se necessário. Atualmente, assume-se um fluxo de refinanciamento, dado que as jornadas específicas ainda estão em desenvolvimento ([00:10:02](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.pbn2xx4xrlpq)).
  - **Consultas de Dados para o Proposal Plan**: A etapa de Proposal Plan consulta o ID do contrato ativo para obter o saldo devedor e parâmetros necessários para o Pricing, como taxa de juros original, carência e data de início. Essas informações são fundamentais para o cálculo do IOF compensatório, aplicado exclusivamente a refinanciamentos e quitações de contratos ativos, não sendo utilizado em aditivos ([00:12:46](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.lx7lhtxn7ft7)).
  - **Rastreabilidade e Integração Futura com BSP Conts**: A equipe enfatiza a necessidade de manter o identificador do contrato vinculado à proposta e à LAP. Essa rastreabilidade é essencial para que, no futuro, o módulo BSP Conts possa realizar verificações adicionais, como débitos externos ou multas veiculares, permitindo exibir ao cliente o valor líquido real a receber ([00:15:08](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.r8lc7c41nmrr)).
  - **Ajustes Técnicos na Aquisição**: Marcelo Rodrigues (Marcelinho) aponta a necessidade de ajustes na etapa de Acquisition para evitar que o fluxo seja iniciado prematuramente. Marcelo Lucio Onofre Nogueira confirma que Edu, da equipe de desenvolvimento, está ciente e realizará os ajustes necessários para garantir o correto controle do fluxo ([00:17:31](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.tvsirx39qy1f)).
  - **Desafios com a Natureza Dinâmica dos Contratos**: Marcelo Rodrigues (Marcelinho) destaca que contratos em Loan Application são "vivos" e podem mudar durante a jornada do cliente (ex: pagamento de parcelas). Os participantes discutem o risco de dados desatualizados e a necessidade de mecanismos de "refluxo" ou reprocessamento, embora a equipe ainda não possua uma solução pronta para esse cenário ([00:18:26](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.5a5aees5caya)) ([00:21:13](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.5kwmmqpjnzhg)).
  - **Mitigação de Riscos na Jornada Atual**: Marcelo Lucio Onofre Nogueira esclarece que, neste momento, a estratégia é evitar o refluxo complexo. Caso os dados contratuais mudem significativamente ou o cliente desista, a proposta será cancelada e reiniciada, em vez de tentar modificar uma proposta em andamento, mantendo o fluxo mais simples e direto ([00:21:57](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.gphdyml83wn9)).
  - **Exibição de Valores Reais na Tela Final**: Ivan Domingos Francisco levanta a preocupação de que a tela de resumo final deve refletir o estado real do contrato no momento da assinatura. Os participantes concordam que é vital garantir que o sistema busque e apresente os valores atualizados de débitos e saldo devedor para evitar divergências contratuais ([00:23:13](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.bnd9np75z4lj)).
  - **Consenso sobre a Estrutura de Dados na LAP**: A equipe define que a LAP conterá uma lista de "contratos relacionados" (related\_contracts) em vez de um único identificador. Esta lista será composta por objetos complexos para permitir expansão futura, garantindo suporte para cenários de clientes com múltiplos contratos ativos, como no caso de crédito consignado ([00:32:05](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.lghhrmh2evo)).
  - **Nomenclatura e Padronização Técnica**: O grupo decide utilizar o termo "related\_contracts" para a estrutura na LAP, mantendo-a genérica e enxuta, conforme orientações discutidas com Aurélio. A decisão visa evitar chamadas redundantes e não poluir a LAP com dados excessivos, buscando as informações detalhadas diretamente na fonte (Loan Application) apenas quando necessário ([00:34:18](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.6xzsoib9p9ui)) ([00:36:52](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.9la3w9z8dxt3)).
  - **Integração com Produtos de Home**: Marcelo Rodrigues (Marcelinho) informa que a integração com produtos de Home está prevista para o Q4. A equipe celebra o fato de que este projeto marca a primeira reutilização da plataforma, afastando-se do modelo de desenvolvimento baseado apenas em CRUD e evoluindo para uma arquitetura mais escalável ([00:36:52](https://docs.google.com/document/d/1jzNor-YN8YzqRsnmYFY_gNordNFQkBfgRq76DDMbNr8/edit?ouid=108913238464406425154#heading=h.9la3w9z8dxt3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=5aZmkEI--Qh-C9jvcbZzDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 12, 2026

## Fronteiras Loan Application  - Transcrição

### 00:00:00

  

**Marcelo Lucio Onofre Nogueira:** valor pré-aprovado para aquele cliente, né, que que fosse de fato real. E e o que acontece, a experiência do cliente, toda vez a gente mandava alguma notificação para ele, quando ele entrava na jornada, era o valor totalmente divergente, né? Totalmente eh diferente do que ele tinha recebido como notificação. Isso gerava um um uma coisa ruim, né? um uma frustração no cliente.

**Ivan Domingos Francisco:** Да.

**Marcelo Lucio Onofre Nogueira:** E aí esse projeto agora é um projeto que voltou a ativa e o grande problema dessas desses outros projetos não terem dado certo foi que Pricing não tinha um processo de execução em lote, né? E agora Pricing tá com esse processo de execução em lote, então a gente tem como dar um valor mais assertivo pro cliente. Então a gente tá chamando de campanhas. E essas campanhas elas podem rodar inclusive diariamente ou durante o dia, enfim, não tem não tem um horário específico para rodar. E eles usam uma base milionária aí de BVS, 200 milhões de CPFs, bate com a nossa base interna. Então consegue fazer uma estruturação melhor até para nossa a nossa linha de top.

  
  

### 00:01:20

  

**Marcelo Lucio Onofre Nogueira:** Beleza? Então, mas o processo aqui é um processo bet na pré-análise, a gente tá chamando de campanha que a gente usa várias bases internas. Muita gente que eu falo é o time de risco de de análise de crédito, de preço. Eles usam várias bases internas nossas para ver os contratos ativos que aquele cliente tem, quais são os limitadores que podem dar. Sendo que nesse cenário aqui, todo esse cenário aqui, ele não usa crio, tá? Ele não usa política. A gente chama de política, mas são são regras duras ali que eles fazem, né? Ah, se o cliente um saldo devedor muito ruim, se já tiver comprometido 30% com a com a renda dele, com o contrato ativo dele, então ele não tá elegível, é mais umas regras pra gente diminuir o funil, né? Então, de 200 milhões pra gente ir afunilando, afunilando, até ter alguns clientes elegíveis e aptos a receberem essa notificação de campanha e receberem eh poderem poder entrar na esteira, nessa inclusive nessa nova esteira. Nessa pré-análise aqui, a gente também já vai ter a identificação que o cliente tá no arranjo de CCB mãe, beleza?

  
  

### 00:02:35

  

**Marcelo Lucio Onofre Nogueira:** Então o o cliente vai passar inclusive por pricção que o que pode ter aqui é que a gente pode ter campanhas que não não precise passar por precificação. A gente só quer saber se se aquele cliente é pré é pré-aprovado ou não é. E aí tem campanhas que podem ter esse esse contexto, tá? Mas não é o nosso caso aqui. O nosso caso vai passar por price, vai ter um valor, vai ter alguns limitadores, eh, mas é de fato um valor que é um pré é um um valor pré-analisado, não é um valor pré-aprovado, porque quando ele entra na jornada, ele passa por outras políticas mais duras, né, mais mais criteriosas que vai em vão em outros birôos. Como aqui na pré-análise a gente não tem birôs utilizando birôis, utilizando crio, então a gente usa muito o nosso nosso modelo, os modelos aqui internos, preditivos, nossos scores para tentar dar uma um um valor pré pré-analisado para aquele cliente. No final de tudo isso aqui, gente, a gente vai ter um funil aqui grande que vai diminuindo depois que passa por price.

  
  

### 00:03:43

  

**Marcelo Lucio Onofre Nogueira:** cliente ainda verifica se o cliente tem às vezes às vezes tem depois que passa por pra cliente só tem R$ 100 disponível. Então esse cliente com certeza não paga nenhum o valor da operação. Então também esse cliente depois que passa por tudo isso, passa por uma outra política que é para ver se de fato ele ele tá analisado ou não. No fim de tudo isso, eh todos esses dados aqui eles são salvos aqui no RDA, tá? Então, uma das premissas, né, o cliente ele pode estar apto em várias campanhas, porque ele teve pode ter vários contratos, pode ter contrato de home, pode ter contrato de auto fim, então ele pode estar apto em três campanhas. Então, se a gente fizer consulta só pelo o ID da do Pson ou CPF da pessoa, ele pode estar apto em três campanhas para ser elegíveis em em reestruturação de contrato. Eh, em uma campanha também ele pode estar com várias linhas, porque cada linha pode ser de um contrato ativo que ele tem com a gente, né? Então, ele tem, sei lá, cinco contratos com a gente, né? E e aí quando fizeram a rodou a campanha, esses cinco contratos estavam elegíveis para ele fazer uma restauração, né?

  
  

### 00:05:00

  

**Marcelo Lucio Onofre Nogueira:** Ou para resturação, quando a gente fala de quitação, quita tudo, né? Então ele precisa estar nessas linhas todas pra gente saber do devedores, enfim, de cada um desses contratos IOF compensatório e tudo isso que envolve precificação. Então ele pode ter n linhas ali na na campanha. Então, uma campanha também pode ter emin para uma pessoa. Então, a gente precisa saber qual o contrato ativo que a gente tá atuando para para de fato a gente a gente conseguir fazer a operação ponto a ponto da resturação, tá? E aí quando a gente fala um, é porque a gente sabe que precisa ser mais um, principalmente no que tá ativo, vai ter lá na frente essa essa essa linha de, né, de de querer quitar vários contratos, sendo que a gente tá assumindo a premissa agora nesse momento de um para um. Então, o cliente que que quer quitar um contrato, a gente tá nessa linha de obter esse valor, digamos, o saldo, o o maior saldo disponível pro cliente, é o que a gente vai exibir para ele, para que ele consiga entrar na na campanha e e, enfim, conseguir quitar o contrato. Beleza?

  
  

### 00:06:14

  

**Marcelo Lucio Onofre Nogueira:** E isso aí, eh, sim, no futuro, sim. É, po, pode ir falando, pessoal, porque eu não tô vendo o chat aqui, tá bem, tá bem escondidinho,

**Ivan Domingos Francisco:** Ah,

**Marcelo Lucio Onofre Nogueira:** mas é

**Ivan Domingos Francisco:** já tranquilo. Eu não queria interromper, tá, Marcelo? Fala, pessoal. Mas é é que no futuro tem a intenção que ele possa refinanciar todo o

**Marcelo Lucio Onofre Nogueira:** isso.

**Ivan Domingos Francisco:** pacote todo. E isso aí acho que é uma informação até importante para na hora que vocês desenharem a solução pensar qual que é o caminho já meio que pensando que no futuro vai ter essa opção, tá?

**Marcelo Lucio Onofre Nogueira:** Sim. É, pode ter vários contratos ali. Por exemplo, vamos, vamos supor, né? O cliente entrou em first low, fez quatro aditivos, eh o cartão de crédito dele, né, virou um virou uma CCB, então também vai ser um um uma contrato ali embaixo da CCB mãe. E aí ele entra e quer fazer um, achou uma campanha legal e ele quer fazer a equitação de todos, né? Então são todos os contratos.

  
  

### 00:07:14

  

**Marcelo Lucio Onofre Nogueira:** Então a gente precisa ter esse rastro de quais foram os contratos que foram que foram quitados ali naquela reestruturação quitativa, né? Eh, beleza. Jogou no RDA, então a partir do momento quando jogou no RDA é que dá o nosso gatilho aqui da nossa da nossa campanha, tá? Esse cardzinho aqui que aparece no no dashboard do mobile, ele só vai aparecer quando o cliente tiver uma pré-aprovação pro produto de auto com operação de resturação. Quando ele tiver uma campanha aqui com a auto risturação e tiver o o ID da Pon dele tiver nesse no RDA, ele vai aparecer aqui de novo a gente vai filtrar aqui pelo que tiver maior maior valor liberado para ele, tá? Então vai aparecer esse cardzinho para ele aqui. Até agora a gente não fez nada, não criou lápis, não criou nada, só tá aparecendo o card para ele, tá? Eh, e aí quando ele entrar aqui, quando ele clicar em simular, aí que entra a nossa jornada, é o que que a gente tá desenvolvendo agora, tá? Eh, nessa jornada aqui, ele vai fazer o seguinte, ele vai redirecionar para para essa nova arquitetura usando o orquestrador, mas antes disso ele chama em antes não, em paralelo ele chama aqui a a low application que vai fazer o qu, né?

  
  

### 00:08:38

  

**Marcelo Lucio Onofre Nogueira:** Primeiro passo dela é consultar o RDA. para pegar esses dados que vieram aqui dessa desse CAD aqui tem um ID da campanha da PON, ele vai obter esse dadozinho aqui do RDA e o RDA ele já tem esses dados, né? Já tem um contrato, já tem um asset, já pode ter peçon, asset, enfim, outros dados. E aí a gente vem com esses dados aqui do que consulta o RDA. A gente se não vier os dados de AST, por exemplo, e de PSON, a gente vai precisar consultar Low, né? Porque no com base no contrato ativo, isso vai ter que vir obrigatório. A gente sabe que low a gente consegue recuperar o e o e a Psum. Beleza? Isso tudo aqui é para enriquecer a LAP, tá? É, a gente vai criar o lead em acquisition só para daí então o último passo é criar a LAP enriquecida com o ID do da acquisition, com os dados de asset e de e de person. E aí é funcionário que a gente tá agora aqui de de contrato ativo, né, de ter essa marcação do contrato ativo. E aí de novo, como a gente tava falando ali na no na trad, a gente não sabe ainda.

  
  

### 00:10:02

  

**Marcelo Lucio Onofre Nogueira:** Então aqui, ó, a LAP é criada com asset, peça, operação, produto, tem um lead também, o lead edis botar aqui lead. Eh, a operação é reestruturação, tá? E a política que vai decidir qual é o tipo de reestruturação. Ou seja, a gente ainda não executou política, né? A gente só ainda tá criando a LAP. E a LAP a gente só vai criar com operação produto, né? Vai ser o Auto a operação reestruturação, mas a gente não sabe qual é o tipo, se é refinanciamento, aditivo ou mesmo a renegociação, tá? Eh, e aí, beleza? A partir do momento que a gente criou a LAP aqui, ele vai disparar todos os eventos e vai começar o workflow, que o primeiro ponto é ir para concret análise. Lógico, tem outras coisas antes, mas eu eh tentei sintetizar aqui, gente, que ele vai em Decision e vai no crio com a ID da campanha e lá ele consegue a da campanha e também aqui entre os dois. E aí que ele consegue dentro do crio entender se a campanha tá ativa, tá válida, se se precisa recalcular limitadores, se precisar ele vai recalcular limitadores, se se o contrato ativo tem o tem outras, né, outras nuances ali que precisa ser validada ou não, se tá elegível integração com fundo, se tá OK.

  
  

### 00:11:32

  

**Marcelo Lucio Onofre Nogueira:** Então essa essa essa política aqui vai ter um bocário de responsabilidade, né? E depois disso aqui, mas entenda que aqui também ele vai olhar o contrato ativo, tá? Eh, e é que ele também, de novo, ele não sabe se é equitativo ou o se é refinanciamento é aditivo. Aqui que ele vai decidir com base no que o cliente tem de saldo devedor, no no que o cliente tem de de dívidas no mercado, enfim, que que ele vai decidir o que que o que que para onde qual é o fluxo que a gente vai seguir, tá? A gente tá assumindo agora que todos que chegarem é agora, tá? Mas isso é só porque a gente não tem as duas jornadas prontas. Mas a gente vai assumir agora que todos que entrarem nessa jornada vai ser equitativo, vai ser refinanciamento, mas não necessariamente isso é verdade, tá? É só porque a gente não tem outra jornada pronta. E aí beleza, passou pro CR análise, vem para proposal plan. Aí eu propuso o plan, que é de fato a chamada para pr gente precisa ter o saldo do devedor.

  
  

### 00:12:46

  

**Marcelo Lucio Onofre Nogueira:** Eh, e aí precisa ter o ID do contrato ativo para obter o saldo devedor. Lógico, ele poderia também eh aqui a gente já poderia também ter salvo os débitos, já que a gente vai consultar LOAN aqui, poderia ser LAN em Billy, né? Que Billy tenha temha um sal devedor, mas aí a gente tá falando só de saldo devedor interno, né? do contrato ativo, tá? Ele poderia estar em débitos, como como o Marcelinho falou, sem problema nenhum. E esse daqui vai servir para Pricing, por exemplo, para Pricing fazer a consulta do IoF compensatório, que Pricing precisa de ter todos os dados do contrato ativo. Então não é só o saldo devedor, eu preciso saber qual foi o valor financiado, qual foi a taxa de juros anterior, qual foi a eh carência, qual foi a data de início do contrato. Todos esses dados que estão em lowan precisa estar em price, precisa para pr calcular o compensatório, tá? Então precisa de novo ter o ID do contrato e de novo a gente esse esse cenário também pr só calcula o F compensatório para reestruturação refinanciamento que tá ativo, tá?

  
  

### 00:13:53

  

**Marcelo Lucio Onofre Nogueira:** Não aditivo, a gente não calcula isso, beleza? Eh, mas de novo a gente precisa do identificador do contrato. Só depois que passa por tudo isso que a gente tem uma oferta pronta que a gente cai na primeira telinha que é essa telinha do da reestruturação. O cliente fez todas aquelas brincadeiras de novo, eu tô aqui, tá gente? Mas tem outras telas aqui, mas o cliente aceitou uma proposta, ele vem para essa telinha aqui, que é uma telinha que vai fazer a o comparativo, né? ele vai ele vai informar quanto era do o que é do contrato anterior, qual é o saldo devedor. De novo, aqui a gente precisa ter, né, identificação do do contrato, custos detalhados, enfim. Então, até aqui a gente usou o identificador para olhar a sal devedor, para olhar a eh informações do contrato ativo, tá? hoje, de novo, na esteira de refinanciamento de equitativo, mas pode ser que no futuro como um rastro, se for um aditivo, por exemplo, a gente precisa entender que esse aditivo ele veio de um contrato ativo XPTO e não necessariamente ele vai ter débito e não necessariamente ele vai ter saldo devedor, tá?

  
  

### 00:15:08

  

**Marcelo Lucio Onofre Nogueira:** Eh, ó, lógico, sal devedor vai ter, né? mas não vai ter débito, porque é um contrato de aditivo eh em cima de algum de alguma algum pot que ele queira que ele queira aditivar, tá? Mas para arrastro, a proposta poderia ter e deveria ter, na minha visão, o identificador do contrato. Ah, esse contrato aditivo foi originado por conta desse contrato. Ah, beleza. Então, a gente consegue ter um rastro ali na proposta e no e na eu acho que é a proposta de de da V application de ter essa rastreabilidade e fazer essa cola, né? desde o acquisition, qual foi o pricing, qual foi a análise, qual foi a o o contrato ativo usado, enfim. Eh, e aí é nesse ponto que a gente tá, porque a gente precisa dessa informação e não necessariamente para isso. E aí lá na frente a gente também vai usar o contrato ativo ali quando chegar em BSP Conts para que Contrats consiga eh fazer outras análises, porque vai ter uma política mais dura lá também, que essa política que vai em Birô de Zap e tal, que que vai verificar os débitos externos, né, que são os débitos veiculares.

  
  

### 00:16:24

  

**Marcelo Lucio Onofre Nogueira:** Pode ser que o cliente tenha uma multa, um alguma algum problema no Detran e aí a gente precisa mostrar dizendo: "Olha, poxa, é 5.000, mas o que vai cair na sua conta agora é R$ 4.500, porque tu tem R$ 500 em multa. Então além desse saldo devedor aqui, tu vai ainda ter que quitar esse esse esse valorzinho aqui, tá? Mas para isso precisa também ter o ter o o identificador ali do contrato para que BSP Conts consiga fazer a o onboard lá depois, tá? E é isso, cara. É esse eu acho que esse contexto eh se alguém quiser complementar aí do time para que o Marcelinho consiga entender mais coisas, mas é é esse é o contexto, Marcelinho. A gente tá nesse ponto bem aqui inicial, tá? Que é de estruturar a Láp, enriquecer a LAP, tá? E aí, por isso que a gente tá nesse, a gente abriu a trad ali paraa gente discutir isso aqui, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, show. Obrigado pelo contexto. É, realmente, eh, entendi melhor ali o ponto.

  
  

### 00:17:31

  

**Marcelo Rodrigues (Marcelinho):** Só um só um detalhe ali, só pra gente tomar cuidado também na hora que for construir. Eh, quando você cria em acquisition, vocês vão colocar algum tipo de marcação, porque hoje quando você cria em acquisition, eh, ele pode acabar acabar fluindo e criar a lap, né?

**Marcelo Lucio Onofre Nogueira:** Isso. Esse esse esse é o ponto. Boa. Bom, bom ponto. Isso. O Edu já já marcou com a gente isso aí. Já a gente vai precisar fazer um ajustezinho lá em Aquisition para que ele não inicie o fluxo por lá, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, p\*\*\*\*. Ah, não. Show. Tranquilo. Eh, aí voltando pro assunto, né? Eu concordo. Realmente nesse ponto é um pouco maior porque interfere no que que a gente vai mostrar na proposta, nos detalhes ali, né? Eh, por que que eu levantei aquela preocupação? Porque o contrato é vivo, né? E quem quando a gente termina o fluxo, a gente paga o cliente, a LAN application morre e aí quem continua é Lowance.

  
  

### 00:18:26

  

**Marcelo Rodrigues (Marcelinho):** E aí o problema é que em Londres isso é vivo e esse contrato pode mudar a qualquer momento, inclusive quando a gente tá em Topap, a gente tem esse problema hoje na esteira antiga. Então,

**Marcelo Lucio Onofre Nogueira:** na renegociação,

**Marcelo Rodrigues (Marcelinho):** por exemplo,

**Marcelo Lucio Onofre Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** eh, não só na negociação, mas, por exemplo, a gente tá fazendo um top, já aconteceu esse tipo de caso, a pessoa tá fazendo topup, mas ela vai lá e quita alguma coisa, ela ela paga a parcela dela enquanto eu tô fazendo top,

**Marcelo Lucio Onofre Nogueira:** Ah, tá. Pera

**Marcelo Rodrigues (Marcelinho):** precisaria recomputar, entendeu? depois que eu falo que é vivo e a gente não tem essa informação,

**Marcelo Lucio Onofre Nogueira:** aí.

**Marcelo Rodrigues (Marcelinho):** tá em Lansas essa informação. Então, de alguma forma a gente precisa reprocessar. Eu acho que isso comunica muito bem com regras de refluxo que eu que eu tô estudando agora, inclusive como que a gente faz a os refluxos dentro da esteira,

**Marcelo Lucio Onofre Nogueira:** Eu

**Marcelo Rodrigues (Marcelinho):** né, com orquestrador e tudo.

  
  

### 00:19:11

  

**Marcelo Rodrigues (Marcelinho):** Eu entendo que isso daí pode é uma das triggers de refluxo, por exemplo, a gente vai ter que escutar alguma coisa lá em Londres para ver se mudou algum estado desse contrato atribuído, atrelado aqui para poder reprocessar. Eh,

**Marcelo Lucio Onofre Nogueira:** eu entendi o ponto aí, Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Marcelo Lucio Onofre Nogueira:** mas entenda que aqui agora a gente só quer essa marca aplicação para ter um uma Concordo 100% inclusive que você falou e a gente só quer que a low application ela tenha um rastro o que aconteceu na proposta, né? Tem um tracking do que aconteceu na proposta. A proposta foi originada por esses contratos e pode ser mais de um, né, como eu falei. Eh, e beleza, a partir do momento que originou e e teve a restauração, é é 100% que deve deve gerir, que é o é o nosso pós ali, né? Mas Loua também pode ter uma uma uma identificação, digamos, do da Lap, né?

**Marcelo Rodrigues (Marcelinho):** É, não,

**Marcelo Lucio Onofre Nogueira:** Por que eu falo isso?

**Marcelo Rodrigues (Marcelinho):** isso eles têm, eh, eles têm,

  
  

### 00:20:15

  

**Marcelo Lucio Onofre Nogueira:** Então,

**Marcelo Rodrigues (Marcelinho):** né?

**Marcelo Lucio Onofre Nogueira:** aí então aí é show de bola, porque aí lá na LAN é outro processo que eu entendo, né? porque lá vai ter renegociação,

**Marcelo Rodrigues (Marcelinho):** hoje.

**Marcelo Lucio Onofre Nogueira:** vai ter eh quitação também de parcela, antecipação, né? Vai ter, sei lá, quitação de de de dív de débitos, enfim, lá tem todo um processo bem à parte ali de renegociação, mas ali eu entendo que é um fluxo totalmente apartado assim,

**Marcelo Rodrigues (Marcelinho):** Mm.

**Marcelo Lucio Onofre Nogueira:** tá? Tipo, o que a gente quer hoje é só que a LAP tem um rastro e que auxilia o processo de originação até chegar em BSP,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Marcelo Lucio Onofre Nogueira:** entendeu?

**Marcelo Rodrigues (Marcelinho):** Não, eu concordo. Acho que faz sentido sim ter lá ali na lap e a gente pode só discutir depois detalhe ali de como colocar. Acho que faz sentido. É, é que eu acho que assim, algumas coisas eh Luan deveria ajudar a gente ali, né, a ter esse contexto, por exemplo, ah, recomputar o, ó, dado esse CPF aqui, que que eu tenho aí?

  
  

### 00:21:13

  

**Marcelo Rodrigues (Marcelinho):** Eh, quais, na verdade, ele já tem essa consulta, né? Então, acho que não, né, não tem problema. Eh, é que o fato é assim,

**Filipe Zonatto Gusson:** M.

**Marcelo Rodrigues (Marcelinho):** a gente só precisa olhar essa questão, como é que a gente vai cadenciar, porque a gente não tem ainda esse ponto do refluxo, sabe? O que que acontece se o cliente pagar uma parcela do empréstimo dele quando tiver lá na frente? A gente vai rejeitar esse lead? Provavelmente a gente rejeita esse lead agora, sabe? Como a gente não tem essa etapa de refluxo, que é o que a gente tá fazendo agora. Eh, eu acho que desse assunto que a gente tava na trad, eu acho que OK, acho que tá resolvido. A gente só precisa olhar essa questão de como é que a gente vai fazer na esteira para esse guard raio aí,

**Marcelo Lucio Onofre Nogueira:** Ah, boa. Entendi.

**Marcelo Rodrigues (Marcelinho):** sabe?

**Marcelo Lucio Onofre Nogueira:** Entendi teu ponto e a ideia que a gente não tem esse refluxo agora, tá?

  
  

### 00:21:57

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Marcelo Lucio Onofre Nogueira:** É tanto que na nossa experiência aqui no finalzinho é porque tá não tá tão legal, mas eu vou colocar aqui, mas não tenho refluxo agora porque até eh essa questão de alteração de de dados contratuais, dados contratuais não, desculpa, dados pessoais, tudo isso a gente tá tentando eliminar agora para para que a gente entregue e não tenha esse refluxo. Se o cliente de fato desistir ali, a gente vai cancelar, vai perder essa essa essa proposta e vai iniciar outra,

**Marcelo Rodrigues (Marcelinho):** Entendi. Aí a gente só precisava ver depois a questão de embargo ali e tal,

**Marcelo Lucio Onofre Nogueira:** entendeu?

**Marcelo Rodrigues (Marcelinho):** né? Eh, porque, tipo, se você rejeita ali, ele fica pelo menos um dia sem poder criar outro, enfim. Mas é outro assumo.

**Filipe Zonatto Gusson:** Pelo que eu entendi, a preocupação é se o cliente quitar alguma parcela desses contratos antes deles.

**Ivan Domingos Francisco:** durante a jornada, né? M.

**Marcelo Rodrigues (Marcelinho):** Na verdade, qualquer mudança, isso durante a jornada eu tenho um topup ativo, mas eu tenho qualquer mudança do contrato que possa impactar minha oferta que eu dei pro cliente, porque a gente vai mostrar uma oferta pro cliente, aí quando chegar lá na frente, a gente vai recomputar isso daí para mostrar pro cliente como que a gente faz com a geração de contrato, essas questões, porque o lead ele pode ficar um mês ativo.

  
  

### 00:23:13

  

**Marcelo Rodrigues (Marcelinho):** Hoje a regra é um mês, mas eu não sei se vai expandir para três, por exemplo, né? Mas vai considerar um mês.

**Marcelo Lucio Onofre Nogueira:** É para home são três,

**Filipe Zonatto Gusson:** M.

**Marcelo Rodrigues (Marcelinho):** Isso maior.

**Marcelo Lucio Onofre Nogueira:** né?

**Ivan Domingos Francisco:** o dúvida aqui,

**Marcelo Rodrigues (Marcelinho):** Verdade.

**Ivan Domingos Francisco:** tá, pro time aqui interno. Na hora que a gente vai mostrar aquela última tela de resumo que é que é de contrato, eh ali a gente já vai trazer os dados atualizados, não vai?

**Marcelo Lucio Onofre Nogueira:** É isso que a gente tá discutindo hoje de manhã, Ivan. A ideia é ter uma tela ali que fale para ele os débitos veiculares, tá? os débitos veiculares,

**Marcelo Rodrigues (Marcelinho):** lá no final

**Marcelo Lucio Onofre Nogueira:** eu acho que são eh antes daí, é porque lá que vai que vai ter uma, desculpa, pessoal,

**Marcelo Rodrigues (Marcelinho):** contrato.

**Marcelo Lucio Onofre Nogueira:** vai ter uma política que vai ter integração,

**Ivan Domingos Francisco:** E

**Marcelo Lucio Onofre Nogueira:** que inclusive o Edu falou que isso já roda hoje, essa tela já existe hoje e e mostra para o cliente os dados de

  
  

### 00:24:07

  

**Ivan Domingos Francisco:** não,

**Marcelo Lucio Onofre Nogueira:** débitos veiculares, né?

**Ivan Domingos Francisco:** isso além dos dados de débitos veiculares, por exemplo, assim, no início da jornada, Eh, a gente vai ter lá o contrato que vai ser quitado e e vai mostrar ali o contrato no valor presente no na tela final que ele tá ali, que vai ter que ele já tá assinando. Esses valores eles vão ser atualizados se ele demorar aí um mês paraa jornada até do valor que ele vai queitar aquele contrato que tá entrando do que no pacote, ele a gente tem que trazer ele naquele resumo no valor real eh, da data real, né? Eu não sei se eu fui claro,

**Marcelo Rodrigues (Marcelinho):** Então a gente precisaria recomputar,

**Ivan Domingos Francisco:** tá?

**Marcelo Rodrigues (Marcelinho):** né?

**Ivan Domingos Francisco:** Eu não sei se eu fui claro aí pro pro

**Marcelo Rodrigues (Marcelinho):** Porque aquele ali ele mostra de acordo com a L application,

**Ivan Domingos Francisco:** pessoal.

**Marcelo Rodrigues (Marcelinho):** né? Aquela tela é que aquela tela de BSP, na verdade hoje, né? Ela já é de BSP aquela tela, não é? Aquele componente que a gente

**Marcelo Lucio Onofre Nogueira:** É, é o isso é o componente de contrato lá que que tá entrando na jornada,

  
  

### 00:25:04

  

**Marcelo Rodrigues (Marcelinho):** mostra.

**Marcelo Lucio Onofre Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** É, eu tô em dúvida se ele consulta a LAP. São os dados da Lap que eu acho que mostram ali, né? tudo que foi

**Marcelo Lucio Onofre Nogueira:** Então, é esse esse é o ponto que que é que a gente vai precisar evoluir lá na frente.

**Marcelo Rodrigues (Marcelinho):** usado.

**Ivan Domingos Francisco:** Eh,

**Marcelo Lucio Onofre Nogueira:** Por isso que a gente também precisaria ter o identificador também, sabe? Porque com a lap consegue pegar o ID do contrato ativo e consegue obter esses outras informações,

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Marcelo Lucio Onofre Nogueira:** entendeu?

**Ivan Domingos Francisco:** aí não teria esse problema de refluxo aí.

**Marcelo Rodrigues (Marcelinho):** Então é que pode é pode mudar pro cliente, né? que hoje ele não tem botão voltado. Ou você aceita ou você deixa o o lead no

**Marcelo Lucio Onofre Nogueira:** É o É isso mesmo.

**Marcelo Rodrigues (Marcelinho):** limbo.

**Marcelo Lucio Onofre Nogueira:** Ele não tem, ele não tem a opção de voltar de retorno. Ali ele realmente foi, ele fica lá parado até ele, ele querer continuar ou não, mas é, não tem

  
  

### 00:25:53

  

**Marcelo Rodrigues (Marcelinho):** É, mas a ideia é logo conforme a gente vai colocando e de repente comercial para ajudar,

**Marcelo Lucio Onofre Nogueira:** não.

**Marcelo Rodrigues (Marcelinho):** enfim, a gente vai mudando essa jornada, né? Ou proposta ou o botão para falar: "Não, quero alterar aqui". E aí ele volta pra tela de proposta, por exemplo, então ele faz o refluxo talvez pelo formato dele, né? Mas eu acho que tranquilo. Acho que isso a gente pode discutir depois, né? Eh, a questão é só a gente validar isso para não deixar passar, né? De repente eu eu esqueci de atualizar esses dados, mudaram e eu simplesmente paguei com o valor anterior. Eu acho que se isso tá tranquilo também,

**Marcelo Lucio Onofre Nogueira:** É, faz faz sentido.

**Marcelo Rodrigues (Marcelinho):** né?

**Marcelo Lucio Onofre Nogueira:** E e e eu acho que inclusive eu lembro de alguma traduações que o cliente abre abre ele entra na jornada de restruturação e no meio tempo lá ele antecipa duas, três parcelas e mudou totalmente então o valor, né, do saldo devedor dele e ele termina pagando uma coisa mais do que não era,

  
  

### 00:26:43

  

**Marcelo Rodrigues (Marcelinho):** Exato.

**Marcelo Lucio Onofre Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** Exato. esse tipo de coisa

**Filipe Zonatto Gusson:** Ah, mas esse é esse

**Marcelo Lucio Onofre Nogueira:** O o que a gente o que a gente tava pensando ali,

**Filipe Zonatto Gusson:** problema.

**Marcelo Lucio Onofre Nogueira:** foi mal, só vou pegar o gancho aqui rapidinho para eu terminar.

**Marcelo Rodrigues (Marcelinho):** aqui.

**Marcelo Lucio Onofre Nogueira:** Eh, a gente tava até pensando porque isso aí é um fluxo mais de renegociação, né, quando ele antecipa, mas quando ele antecipar a gente tem no fluxo de antecipação, de renegociação que lá em LOA de verificar se tem alguma algum proposta em aberto, né,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Marcelo Lucio Onofre Nogueira:** e cancelar ela automaticamente, sabe?

**Marcelo Rodrigues (Marcelinho):** Aí cancela e depois se você quiser você reabre. Depois você termina a renegociação,

**Marcelo Lucio Onofre Nogueira:** Isso é isso.

**Marcelo Rodrigues (Marcelinho):** né?

**Marcelo Lucio Onofre Nogueira:** Ele voltaria pro pro é um refluxo automático ali, né? Seria,

**Marcelo Rodrigues (Marcelinho):** Sim, sim.

**Marcelo Lucio Onofre Nogueira:** né?

  
  

### 00:27:30

  

**Marcelo Rodrigues (Marcelinho):** Entendi. Eu entendi o ponto. É, é porque assim, a gente hoje a porta de entrada ainda tá sendo, a renegociação, ela ainda tá acontecendo direto em Luan, certo? Certo?

**Marcelo Lucio Onofre Nogueira:** Isso, isso.

**Marcelo Rodrigues (Marcelinho):** Até para pra esteira nova, né? Aí no segundo momento a gente vai colocar aqui nessa entrada também,

**Marcelo Lucio Onofre Nogueira:** É,

**Marcelo Rodrigues (Marcelinho):** né? E aí consegue controlar melhor, né?

**Marcelo Lucio Onofre Nogueira:** é perfeito isso mesmo.

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Filipe Zonatto Gusson:** É, eu só ia dizer que para esse problema do cara que tá antecipar parcelas de de um salo devedor aí que já tá em aberto, isso é isso seria um problema no contrato em si, né, no documento que apareceria errado, né, mas no momento do pagamento, se essa antecipação não alterar o valor de pricing lá, as simulações, né, do do top,

**Marcelo Rodrigues (Marcelinho):** Thank you.

**Filipe Zonatto Gusson:** tecnicamente no momento do desembolso em si, ele faria o pagamento correto, né, considerando já essa essas parcelas quitadas, né,

  
  

### 00:28:31

  

**Marcelo Lucio Onofre Nogueira:** Mas, mas,

**Filipe Zonatto Gusson:** antecipadas.

**Marcelo Lucio Onofre Nogueira:** mas o problema é isso, Zonato, é porque se o cliente entrou na jornada, por exemplo, e ele ele, digamos ali, ele entrou na na nossa jornada aqui deitação, a gente viu que ele tinha 20.000 em aberta sal devedor. Aí ele chegou lá na assinatura do contrato, aí sei lá, fechou o app e dis: "Cara, recebi aqui uma, vou tentar renegociar, recebi uma grana aqui, vou tentar quitar três parcelas e beleza, aí ele vai, quita três parcelas". Esse saldo devedor dele não é mais 20.000, é menos.

**Filipe Zonatto Gusson:** Sim, é menor.

**Marcelo Lucio Onofre Nogueira:** Então aí se ele chegar lá e for quitar e for usar justamente esse esse sal devedor, ele vai receber menos porque a gente tá usando um saldo devedor que era para ser outro,

**Filipe Zonatto Gusson:** Aí que tá, ele não vai receber menos porque pelo menos hoje o processo é manual e eles têm que e o e a

**Marcelo Lucio Onofre Nogueira:** entendeu?

**Filipe Zonatto Gusson:** formalização tem que gerar o boleto, tem que entrar no MDO lá em servico, para fazer a equitação, né?

  
  

### 00:29:30

  

**Marcelo Lucio Onofre Nogueira:** Ah, entendi. É manual,

**Filipe Zonatto Gusson:** Aí,

**Marcelo Lucio Onofre Nogueira:** né?

**Filipe Zonatto Gusson:** aí ele vai pegar o valor atualizado, né?

**Marcelo Lucio Onofre Nogueira:** Ah,

**Filipe Zonatto Gusson:** Então vai ficar vai ficar errado no contrato em si,

**Marcelo Lucio Onofre Nogueira:** tá,

**Filipe Zonatto Gusson:** no no documento, mas na hora de fazer o desembolso, ele vai pegar o valor certo,

**Marcelo Lucio Onofre Nogueira:** entendi.

**Filipe Zonatto Gusson:** porque ele vai pegar o valor eh do boleto lá que a o time de formalização

**Marcelo Lucio Onofre Nogueira:** Foi gerado. Não

**Filipe Zonatto Gusson:** gerou manualmente, né, ou que foi gerado depois, né?

**Marcelo Lucio Onofre Nogueira:** entendi.

**Filipe Zonatto Gusson:** Seria um problema se a gente gerasse o boleto agora, né, e usasse esse boleto gerado com o saldo devedor errado, né? Acho que ficaria errado no contrato,

**Marcelo Lucio Onofre Nogueira:** Ah,

**Ivan Domingos Francisco:** Então,

**Marcelo Lucio Onofre Nogueira:** entendi.

**Ivan Domingos Francisco:** esse esse cenário aí eh acontece bastante,

**Filipe Zonatto Gusson:** né?

**Ivan Domingos Francisco:** tá? É comum no fluxo de RENEG avançada.

  
  

### 00:30:12

  

**Ivan Domingos Francisco:** O que que é aquela RENEG avançada? Já é para casos de clientes inadiplentes, onde ele vai dar um um uma adiantamento para depois estar valendo a renegociação dele. Então, a gente faz uma reneg a termo que é assim, ó. Então, eh, eu vou gerar um boleto que você vai pagar 10% da sua dívida agora para esse boleto daqui 3s dias que vence e dali é aplicado a renegociação. É uma é uma renegociação com data futura. E muitas vezes acontece do quê? O cliente tem esse boleto da renegociação, que já está considerando o saldo devedor dele, inclusive o o os que estão em débito, né, vencido. E aí ele vai, nesse tempo ele paga um boleto de uma parcela, por exemplo, aí zooa toda a renegociação. Então tem assim, acontece esses casos lá e e para isso eu acho que vale a gente marcar um fórum, algo apartado só para só para discutir esse esse fluxo, essa essa se até que esqueci o termo que o Marcelinho usou lá, o refluxo, de repente quando a gente for evoluir,

**Marcelo Rodrigues (Marcelinho):** F.

**Ivan Domingos Francisco:** acho que para as próximas, acho que é um assunto interessante aí pra gente conversar,

  
  

### 00:31:24

  

**Filipe Zonatto Gusson:** É que é um bo à parte, né? Problema de concorrência,

**Ivan Domingos Francisco:** mas entra é entra no mesmo conceito aqui, cara. É. Sim,

**Marcelo Rodrigues (Marcelinho):** Mas é legal até prever isso que eu já a estrutura, como a gente tá estudando como que vai fazer refluxo e através de eventos externos, a ideia é que o orquestrador também receba, não só hoje é só step e operation,

**Filipe Zonatto Gusson:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? A ideia é que a gente vai colocar alguns outros sinais ali dentro pro workflow de auto home,

**Filipe Zonatto Gusson:** Sim.

**Marcelo Rodrigues (Marcelinho):** por exemplo, eh, reagir e entender. Não, preciso abrir um refluxo aqui e mostrar de novo a oferta, por

**Filipe Zonatto Gusson:** Sì.

**Marcelo Lucio Onofre Nogueira:** É legal.

**Filipe Zonatto Gusson:** Sì.

**Ivan Domingos Francisco:** Vai

**Marcelo Rodrigues (Marcelinho):** exemplo.

**Marcelo Lucio Onofre Nogueira:** É legal. Bom,

**Filipe Zonatto Gusson:** É,

**Marcelo Lucio Onofre Nogueira:** mas então estamos uma alinhada aqui, né, pessoal? Aí é só mais tecnicamente onde é que a gente vai pensar nessa nessa abordagem aí,

  
  

### 00:32:05

  

**Marcelo Rodrigues (Marcelinho):** Isso.

**Marcelo Lucio Onofre Nogueira:** beleza? Pode

**Marcelo Rodrigues (Marcelinho):** Ah,

**Ivan Domingos Francisco:** Eu eu perdi o começo,

**Marcelo Lucio Onofre Nogueira:** ser.

**Ivan Domingos Francisco:** tá? Eh,

**Marcelo Rodrigues (Marcelinho):** beleza.

**Ivan Domingos Francisco:** fica eh não tá decidido ainda se vai ter a informação dos contratos que compõem ali aquele cliente na Lap ou não, né? É isso que que falta alinhar, que é o tecnicamente que você tá falando.

**Marcelo Lucio Onofre Nogueira:** Eu

**Marcelo Rodrigues (Marcelinho):** Não, não. A gente já entendeu que faz sentido tá na lap.

**Ivan Domingos Francisco:** Ah,

**Marcelo Rodrigues (Marcelinho):** É só o detalhe mesmo,

**Ivan Domingos Francisco:** beleza.

**Marcelo Rodrigues (Marcelinho):** qual o formato que a gente vai colocar e qual o

**Ivan Domingos Francisco:** Tá.

**Marcelo Rodrigues (Marcelinho):** nomenclatura.

**Ivan Domingos Francisco:** E e se vai ser uma lista agora já pensando em futuro ou se vai ser só um só ou não?

**Marcelo Rodrigues (Marcelinho):** Eu imagino que já seja uma lista, né? Aí,

**Ivan Domingos Francisco:** Perfeito.

**Marcelo Rodrigues (Marcelinho):** o que que vocês acham?

**Filipe Zonatto Gusson:** Melhor é melhor começar com uma lista,

  
  

### 00:32:45

  

**Marcelo Rodrigues (Marcelinho):** Uma

**Marcelo Lucio Onofre Nogueira:** acho que é uma lista.

**Marcelo Rodrigues (Marcelinho):** lista.

**Marcelo Lucio Onofre Nogueira:** Eu acho que a minha ideia seria uma lixa mesmo,

**Filipe Zonatto Gusson:** né?

**Marcelo Lucio Onofre Nogueira:** até porque agora com você mãe vai ter uma pancada aí,

**Ivan Domingos Francisco:** Sì.

**Filipe Zonatto Gusson:** É,

**Marcelo Lucio Onofre Nogueira:** né?

**Filipe Zonatto Gusson:** é melhor ser uma lista e uma lista de objetos complexos, né? Mesmo que no início a gente só tenha o o identificador de plataforma,

**Marcelo Lucio Onofre Nogueira:** Um identificador, né?

**Filipe Zonatto Gusson:** pode ser que, sei lá, a gente imagine que no futuro entre alguma outra coisa,

**Marcelo Lucio Onofre Nogueira:** É,

**Filipe Zonatto Gusson:** né? Duvido.

**Marcelo Lucio Onofre Nogueira:** inclusive tem cenário já de de

**Filipe Zonatto Gusson:** Mas

**Marcelo Lucio Onofre Nogueira:** consignado que cliente já tem nove contratos ali para quitata. Então, já é um cenário real

**Marcelo Rodrigues (Marcelinho):** No.

**Caroline Rezende Imbimbo:** Nossa,

**Filipe Zonatto Gusson:** galera gosta do empréstimo.

**Caroline Rezende Imbimbo:** consignado tem cada aberração.

**Marcelo Lucio Onofre Nogueira:** já.

**Ivan Domingos Francisco:** Ó, e eu falo que todo dia aparece uma, tá?

  
  

### 00:33:34

  

**Ivan Domingos Francisco:** Eh, tá. E aí essa lista seria de contrato. E aí já pensando que para cada para cada um ali pode ter mais de mais de uma

**Filipe Zonatto Gusson:** Isso. E aí se for aplicativo no

**Ivan Domingos Francisco:** informação daquele contrato, né?

**Filipe Zonatto Gusson:** momento não, né? Mas pode ser que no futuro tenha,

**Ivan Domingos Francisco:** Não,

**Filipe Zonatto Gusson:** né?

**Ivan Domingos Francisco:** por exemplo, assim, tá? Eu eu não sei se eu tô viajando, tá? Aí vocês me corrigem. Se a, como a gente vai quitar um só, talvez a, vamos supor se a política mandasse pra gente, ó, eu quero que você, e essa, e essa inteligência fosse da política, ó, eu quero que vocês quitam esse aqui.

**Marcelo Lucio Onofre Nogueira:** Já tem isso, tá?

**Ivan Domingos Francisco:** A gente pôr na lápis já não vai,

**Marcelo Lucio Onofre Nogueira:** Já não, não, mas não é a Láp que vai ter isso não, cara. Isso é Não,

**Ivan Domingos Francisco:** né?

**Marcelo Lucio Onofre Nogueira:** a Lap é só a identificação do contrato, ó. E aí se,

  
  

### 00:34:18

  

**Ivan Domingos Francisco:** Tá.

**Marcelo Lucio Onofre Nogueira:** como Zanato falou, se tiver mais alguma informação que a gente acha necessária, aí a gente discute de novo.

**Ivan Domingos Francisco:** Tá perfeito.

**Marcelo Lucio Onofre Nogueira:** Mas acho que a não tem que ter essa inteligência

**Marcelo Rodrigues (Marcelinho):** É, a gente tem que lembrar também a o genérico,

**Ivan Domingos Francisco:** Sim,

**Marcelo Lucio Onofre Nogueira:** não.

**Marcelo Rodrigues (Marcelinho):** né, assim, deixar um genérico pro eh por produtos, né, para todos os produtos, né, diferentes produtos.

**Ivan Domingos Francisco:** enxuto ali, né? Tendo as informações que realmente precisam.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ivan Domingos Francisco:** Boa.

**Marcelo Rodrigues (Marcelinho):** Show. Vamos, vamos falar então ali na trad que vocês acham ali, né, que vale. Tem um tem um já moi pouquinho aqui a solução aqui

**Marcelo Lucio Onofre Nogueira:** Boa.

**Marcelo Rodrigues (Marcelinho):** com com os eh, como é que é o o Cloud com aquele power, esqueci o nome,

**Marcelo Lucio Onofre Nogueira:** Super power,

**Marcelo Rodrigues (Marcelinho):** super power.

**Marcelo Lucio Onofre Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** Eh, um ponto aí que foi sugerido, que achei interessante, eu não sei se é essa nomenclatura, related ou algo mais forte, o rated contract para deixar mais genérico assim, que são os contratos relacionados, que a gente não tem certeza ainda se vai quitar, o que que é, mas ele é relacionado a essa operação,

  
  

### 00:35:22

  

**Marcelo Lucio Onofre Nogueira:** Isso. Boa. Legal. Achei.

**Marcelo Rodrigues (Marcelinho):** né?

**Filipe Zonatto Gusson:** Isso é,

**Marcelo Lucio Onofre Nogueira:** Pode ser uma coisa legal aí.

**Filipe Zonatto Gusson:** eu só não sei sobre esse esse type se precisa,

**Marcelo Lucio Onofre Nogueira:** Sei.

**Marcelo Rodrigues (Marcelinho):** É, eu acho que é para futuro.

**Filipe Zonatto Gusson:** né?

**Marcelo Rodrigues (Marcelinho):** Acho que agora não valeria a pena a gente colocar isso. Eu sou mais para discussão futura. É que ele já me esmiçou muitos detalhes, mas eu

**Marcelo Lucio Onofre Nogueira:** Ah.

**Filipe Zonatto Gusson:** É, mas era mais ou menos essa estrutura que eu tava pensando.

**Marcelo Rodrigues (Marcelinho):** concordo.

**Filipe Zonatto Gusson:** Só tinha pensado em só esse contracts, né? Mas acho

**Marcelo Lucio Onofre Nogueira:** Só só o plataforma de,

**Filipe Zonatto Gusson:** que

**Marcelo Lucio Onofre Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** Ah, o platform.

**Marcelo Lucio Onofre Nogueira:** Pode ter uma lista de eh pode ter uma lista de related contact que aí

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Filipe Zonatto Gusson:** Uhum.

  
  

### 00:35:55

  

**Marcelo Lucio Onofre Nogueira:** tem que tem um ID aí do da plataforma por enquanto, né? Depois a pode apendando algumas coisas

**Filipe Zonatto Gusson:** Isso é é para permitir expansão,

**Marcelo Lucio Onofre Nogueira:** aí.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Filipe Zonatto Gusson:** né,

**Marcelo Rodrigues (Marcelinho):** isso. Uma lista de objetos,

**Filipe Zonatto Gusson:** desse iso.

**Marcelo Rodrigues (Marcelinho):** né? E não a lista de string, né? direta, né? É, concordo. Acho que fechamos. Então, eu fico meio ainda na dúvida de algumas coisas assim,

**Marcelo Lucio Onofre Nogueira:** Nossa,

**Marcelo Rodrigues (Marcelinho):** por isso que eu acho legal até o Aurélio participar dessas discussões por causa da da visão mais ampla, né, de do futuro, como vai ser, né?

**Marcelo Lucio Onofre Nogueira:** eu Marcelinho, eu comecei eu conversei com ele por alto na no impéo. sobre esse assunto, ele ele disse: "Cara, tem precisa ter." E eu tava eu tava na ideia de,

**Filipe Zonatto Gusson:** M.

**Marcelo Lucio Onofre Nogueira:** por exemplo, lá em Price, a gente precisa para montar a requisição para Price passar uma pancada de dados pro do contrato ativo.

  
  

### 00:36:52

  

**Marcelo Lucio Onofre Nogueira:** Eu até falei: "Pô, será que é o daria certo assim colocar aqui? Porque eu também entendo que ajuda a Láp ajuda no processo de visualização, né, em tela, né, sendo que a gente entrou no con, cara, não, vamos deixar a lápis só com identificadores, faz sentido. E aí se quiser coleta e e manda paraa Price, porque eu tava querendo evitar uma chamada, ele fez não, não vamos evitar essa chamada não e não poluir a a lap e vamos pegar o dado real de direto de Lond, pelo menos assim, ele ele também foi de acordo, tá?

**Marcelo Rodrigues (Marcelinho):** Ah, entendi. Ah, show. Acho que é isso. Eh, é só mais essa dúvida ali do que que a gente tá pensando, né? É que tem tanta coisa que vem pela frente, né? com agentes de a também para responder

**Marcelo Lucio Onofre Nogueira:** Tem cara,

**Marcelo Rodrigues (Marcelinho):** e

**Marcelo Lucio Onofre Nogueira:** quando vier home vai vai ser um um um vendaval e home quando vem vem vem quebrando tudo que é padrão.

**Marcelo Rodrigues (Marcelinho):** a gente tem que fazer algo já em Q4, né?

  
  

### 00:37:43

  

**Marcelo Rodrigues (Marcelinho):** Não sei se você tá sabendo aí.

**Filipe Zonatto Gusson:** esse spoiler.

**Marcelo Rodrigues (Marcelinho):** A gente vai ter que fazer então esse spoiler aqui Q4 a gente já vai começar a pegar home,

**Marcelo Lucio Onofre Nogueira:** Não

**Marcelo Rodrigues (Marcelinho):** mas pelo menos para integrar algumas

**Ivan Domingos Francisco:** Cara, tem muita coisa de home ainda aqui. Tá tá mato ainda,

**Marcelo Rodrigues (Marcelinho):** alterações.

**Ivan Domingos Francisco:** cara.

**Filipe Zonatto Gusson:** Ah, a gente faz um produto novo do zero,

**Ivan Domingos Francisco:** Restrutura. É bom reestruturação ali tem muita coisa,

**Filipe Zonatto Gusson:** né?

**Ivan Domingos Francisco:** muito processo manual.

**Marcelo Rodrigues (Marcelinho):** É verdade, né? É, unificando. Acho que talvez ajude aí bastante,

**Ivan Domingos Francisco:** É,

**Marcelo Rodrigues (Marcelinho):** né? que a gente reaproveita a plataforma agora pela primeira vez, né? Al home

**Marcelo Lucio Onofre Nogueira:** É,

**Ivan Domingos Francisco:** sim, com certeza.

**Marcelo Lucio Onofre Nogueira:** finalmente,

**Marcelo Rodrigues (Marcelinho):** usando,

**Ivan Domingos Francisco:** M.

**Marcelo Lucio Onofre Nogueira:** finalmente a Láp tá sendo, tá sendo aí conduzida aí para ser reusada. Isso legal.

**Marcelo Rodrigues (Marcelinho):** na verdade, deixar de ser crude também, só crude.

**Marcelo Lucio Onofre Nogueira:** É,

**Marcelo Rodrigues (Marcelinho):** Fechou.

**Marcelo Lucio Onofre Nogueira:** pô.

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Marcelo Lucio Onofre Nogueira:** Mas valeu, pessoal.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Marcelo Lucio Onofre Nogueira:** Obrigadão

**Marcelo Rodrigues (Marcelinho):** Obrigado,

**Marcelo Lucio Onofre Nogueira:** aí.

**Marcelo Rodrigues (Marcelinho):** viu?

**Filipe Zonatto Gusson:** Valeu, Marcelinho.

**Caroline Rezende Imbimbo:** Só No.

**Filipe Zonatto Gusson:** Ча.

**Ivan Domingos Francisco:** Fô,

**Marcelo Rodrigues (Marcelinho):** Valeu,

**Ivan Domingos Francisco:** falou, pessoal.

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Ivan Domingos Francisco:** M.

**Marcelo Lucio Onofre Nogueira:** Alô. M.

  
  

### A transcrição foi encerrada após 00:38:47

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
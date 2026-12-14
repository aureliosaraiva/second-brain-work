Here is the result of "fetch" for the Page with URL https://app.notion.com/p/383ed3be185b8026ad30ee5adfe652e7 as of 2026-06-18T17:47:48.998Z:
<page url="https://app.notion.com/p/383ed3be185b8026ad30ee5adfe652e7">
<ancestor-path>
<parent-page url="https://app.notion.com/p/383ed3be185b80c286ebe1f96d346f49" title="Alinhamento de Roadmap e Iniciativas Técnicas — 18/06/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Alinhamento de Roadmap e Iniciativas Técnicas** <mention-date start=\"2026-06-18\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Iniciar desenvolvimento do backoffice de contracts no começo de Q3 [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8097b082ca6c381727fb]
	- [ ] Completar testes de assinatura automática de CCB filhote para faturas vencidas (alinhado com <mention-user url="user://4c27eed4-d5b8-40a9-9433-110a056b816a"/>, Gabi e Julia de Legal) [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b803e9d7cffa97670eaa7]
	- [ ] Finalizar Figma do backoffice com visualização de histórico de contratos (feito com Erica) [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80608496eaa3a0c1ef9f][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8030b9d8d424820258c3]
	- [ ] Solicitar replicação de eventos para base analítica de CCBs mães e filhas [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80fea6cdd208dadbd0ff]
	- [ ] Negociar com time de mobile sobre disponibilização de contratos assinados no app da Creditas [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80fea7ffe8f08eada059]
	- [ ] Iniciar discovery e spike técnico para migração para Fintech em Q3 [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80068df7ca5664d09ca0]
	- [ ] Planejar migração de MongoDB para PostgreSQL com time de data (necessário antes da execução) [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80a1a20ef53c0ea3c942]
	### Progresso
	**Backoffice de Contracts** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8097b082ca6c381727fb][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8030b9d8d424820258c3]
	- Adaptações concluídas para suportar outros perfis além de ouro (IQ, débito, renda, residência, garantidor) no formato CCB mãe
	- Iniciativa antecipada de Q3 para Q2 para permitir que antiga e nova arquitetura expandam para mais perfis
	- Backoffice adiado para Q3 porque não há ação que analista possa tomar em Q2 (será tudo via autosserviço)
	- Implementação de visualização de histórico completo de contratos para mesma LAP, com motivos de rejeição mapeados
	**Testes de Perfis** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80e38daad6c96dd8868c][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80a29fe8e9e43d18766d]
	- Garantidor já passou nos testes
	- Time de cartões migrando outros perfis gradualmente
	- Liberados recentemente: renda, residência e vistoria
	- Próximos: débitos e IQ
	**Automação de Assinatura** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b803e9d7cffa97670eaa7]
	- Processo de assinatura automática de CCB filhote (faturas vencidas) sendo automatizado no nome de Julia de Legal
	- Alinhado com <mention-user url="user://4c27eed4-d5b8-40a9-9433-110a056b816a"/>, Gabi e Julia
	**Experiência de Assinatura** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b804fbc98e545af102c55][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b809ab824c742912fc83f]
	- Componente permitirá solicitante assinar contrato
	- Após assinatura, será exibido detalhamento sobre próximas etapas
	- Ainda não existe experiência pensada para garantidor
	**Iniciativa de WhatsApp** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b809ab824c742912fc83f][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80eeb2e1e16e9a1cb2f7]
	- Habilitar WhatsApp como canal para enviar link de assinatura de contrato
	- Link não necessariamente joga cliente para autosserviço
	- Discussão sobre integração: deve oferecer recurso para obter link manualmente, não envio automático
	- Definido que integração não é de Cortex, é da BU
	**App da Creditas** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8024a595f1b9998685a6][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80fea7ffe8f08eada059]
	- Contratos assinados não ficam disponíveis no app atualmente
	- Proposta de disponibilizar contratos assinados no app
	- Pode ser desenvolvido internamente ou negociado com time de mobile se couber no roadmap deles
	### Bloqueios
	**Iniciativas Técnicas vs Roadmap** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8005ae28ffda8ac09f36][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b800e9c4fd120d21d86a5]
	- Discussão sobre priorização: há três iniciativas técnicas importantes que competem com entregas de negócio:
		1. Atualizar projetos de Spring 2 para Spring 3
		2. Adaptar aos ADRs da empresa (usar MS Toolkit, reestruturar pacotes)
		3. Melhorar observabilidade e resiliência
	- **Problema crítico**: contratos ficam no limbo quando cliente assina e pagamento não é processado (dinheiro na mesa não é recolhido) por falta de resiliência [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80fbac1fd36f38b6ae60][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b800e9c4fd120d21d86a5]
	- Sugestão: atacar esses três pontos primeiro para deixar casa organizada antes de migrações grandes
	- Contraposição: atualização de libs entra em KTLO para Q4 segundo Igor, observabilidade pode ser trabalho compartilhado [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80d594ace1225a7d681b]
	- Discussão sobre escopo de observabilidade: técnica vs negócio/analytics [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80ab9429eb865e38ac9d]
	**Ordem de Execução: Base Analítica vs Migração Fintech** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b805cab6afbf634632959][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8084879cd3b7b2465339][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80578b4effe200046c95]
	- Yoren argumenta que migração para Fintech deve vir **antes** de base analítica
	- Razão: conectar tudo em SCD dá muito trabalho, depois migrar para Fintech pode mudar toda estrutura de eventos e conexão com banco de dados
	- Uma vez na Fintech, banco de dados pode ser automaticamente replicado para Redshift
	- Evita retrabalho de criar base analítica duas vezes
	**Migração Fintech - Complexidade** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80e2a29fd946c6dbbc85][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b8041b402e6a1743d8282]
	- Problema do MongoDB: tudo no mesmo cluster, falta capacidade analítica, falta especialistas para incidentes
	- Governança: ninguém tem acesso adequado para ver bases comparado ao que está na AWS
	- Migração precisa ser planejada com time de data antes (descobrir processo em Q3) [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80a1a20ef53c0ea3c942]
	- Processo trabalhoso, pode precisar desligar serviço de contract
	- Após migração para Fintech, ainda precisa migrar para PostgreSQL
	**Alteração de Condições de Contrato** [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b802db6aef0355e3098ca][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80fbabfcea2cce74619d]
	- Cliente quer trocar data de primeira parcela: tem que passar tudo por contract novamente
	- Definição: do lado de contract só deve existir opção de **cancelar contrato**, nunca editar
	- Qualquer alteração de condições deve voltar para esteira, refazer condições com novas datas via Pricing e componente de proposal, e reemitir contrato [^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b80c09f35d2a69c991cf3][^https://www.notion.so/383ed3be185b80c286ebe1f96d346f49#383ed3be185b806a82c6c5132d463ecb]
<empty-block/>
	<empty-block/>
<empty-block/>
	Hva gjør dere?
	Tá dando muda aqui.
	Bom, vou puxando aqui, galera, só para compartilhar. que tem aqui para modernização de arquitetura de alto também. E aí sobra um espaço considerável aqui. Provavelmente vai sobrar bastante espaço aqui. Acredito que mais de quatro semanas deva sobrar aqui com a velocidade das entregas que a gente tá fazendo, e aí sobra oportunidade para a gente pensar em alguma outra coisa, principalmente de iniciativa técnica, para acabar encaixando aqui.
	E se ele não está na estrutura da fintech ali, ele é tudo com SSD, então tem bastante coisa que a gente pode migrar. tem coisa com banco de dados, tem algumas coisas assim. Deixa eu apagar esse laranja aqui. Boa. O primeiro que a gente vai fazer aqui no começo de Q3 vai ser o backoffice de contracts.
	Já fez todas as alterações ali para suportar outros perfis, isso tinha sido mapeado para Q3, a gente antecipou dado que antiga arquitetura e nova arquitetura vão expandir para mais perfis no formato de CCBM. E aí o que que isso impacta pra gente ter antecipado essa iniciativa porque a antiga arquitetura ela ia passar não só perfil ouro, mas IQ, débito, renda, residência, enfim, todos os outros perfis aqui por contracts pra que eles já se encaixassem no formato do CCB mãe.
	A gente conseguiu adaptar para passar todo mundo aqui por contrato. Sim. Quer comentar algum ponto adicional ali?
	Sobre esse CB mãe, a gente tá fazendo alguns testes, incluindo outros perfis aqui. A gente já conseguiu passar garantidor. Teve um outro perfil que subiu agora pra produção também, esqueci o nome. Mas eu acho que sim, a gente conseguiria virar.
	Isso. Tem o time de cartões que eles estão fazendo a migração lá dos outros perfis para passar por contracts e por isso que esses testes estão sendo graduais. Eu acho que o que liberou agora foi renda, residência e vistoria, se eu não me engano é o garantidor. E aí o próximo, se eu não me engano, é o débitos e o DQ.
	E aí já teve aquela discussion da LAP para deixar essas informações lá. Mas do nosso lado encontra que já tá tudo bem mapeado, né? Então, essa é uma das dos ajustes que a gente fez aqui para compras. Além desse, teve um para o cartão que a gente está fazendo agora,
	E é para o cenário onde uma fatura vence, essa fatura vencida tem que ser uma CCB filhote daquela CCB mãe, para poder vincular no fundo. Isso ia ser uma assinatura manual pela Julia de Legal, e aí a gente está automatizando esse processo com assinatura automática também no nome da Julia. Isso já está alinhado com a Camila, diretora, com a Gabi também.
	para a Julia que está assinando, pensando no cenário ali que a gente expande para bastante gente, Já fica um fluxo automatizado. Aí já tá tudo nos conformes aqui, é mais nos testes ali, pequenos ajustes se surgir alguma coisa, tá? Aí o backoffice caiu para Q3 porque não tem ação que o analista possa tomar em Q2.
	Dado que vai ser tudo via autosserviço, o contrato só vai poder ser gerado e assinado. Ou ele vai ter um fallback para a esteira antiga. Eu tenho Figma já que a gente fez com a Erica. Deixa eu só pegar aqui.
	Vai ser mais ou menos a função que hoje existe no MDO lá. Vou pegar ele aqui.
	Está carregando.
	Boa, você tá compartilhando o seu monitor? O Ronaldo tinha essa experiência, depois troca uma ideia. Ele acabou sofrendo uma troca compulsória. Eu pedi meu Mac, o mano falou não pode. É que você é de engenharia, né? Não tem nenhum sobrando aí, um veinho? Não tem.
	Mas, vou dizer que tá melhor que o meu. Aqui no backoffice de contrato, a gente vai ter a visualização de todo o histórico de contratos gerados aqui, para aquela mesma LAP. A gente fez essa alteração em Contracts também. Isso não era possível antes. A gente vai conseguir visualizar todos os contratos, o seu motivo de rejeição aqui, então...
	Hoje a gente já tem alguns status que são devolvidos por default do rejected. Já foi mapeado esses motivos também. Kikyo kirabano?
	Pensando no cenário onde tem um consultor que está atendendo o cliente no WhatsApp. Nesse processo, dá para automatizar, né? A primeira geração pode ser automática? Só que no momento que o cliente solicitar um cancelamento para trocar alguma condição,
	Isso, o botão de cancelamento sim, e um botão gerar contrato sim, mas nunca deveria existir um formulário onde a pessoa permite manipular dados para gerar o contrato. Isso, porque isso acontece hoje no MDL. Corrigir alguma coisa e manda gerar o contrato, né?
	Eu pensei mais nesse cenário. Hoje gera o contrato, o cliente lê o contrato e fala, pô cara, eu quero pedir um pouco mais. Aí nesse cenário que eu cancelo, eu preciso gerar um novo? A gente que busca em pricing id? A gente pega a partir da LAP. Então a gente vai ter esse botão aqui só para replicar a condição da operação trocada.
	Pode ficar só no radar isso aí, tá?
	Justamente para voltar para a etapa para o usuário conseguir, ou consultor, selecionar a proposta e alterar os valores.
	A gente já tinha até desenhado em experiência. Aqui seria algo equivalente pro backoffice. E aqui é o que eu pensei. Galera, tem extensão lá que gera uns botões na tela. Essa é a visão mais simples que a gente pensou. Na experiência de assinatura do solicitante,
	A gente não informa pra ele que tem mais uma assinatura envolvendo pra poder aprovar esse crédito pra ele. Então lá no nosso componente de assinatura de contrato, a gente vai possibilitar que o solicitante assine esse contrato. Logo após ele finalizar a assinatura dele, a gente vai exibir um detalhamento.
	Até onde eu posso falar alguma coisa sobre o garantidor? para aprovar o crédito. Então não existe experiência pensada para o garantidor hoje. para deixar bem claro tanto para o cliente do autosserviço ali Aí a gente tem uma outra iniciativa que é habilitar o WhatsApp como um dos nossos canais aqui para poder enviar um contrato para assinar.
	pensando no qual o cliente tratou a jornada ponta a ponta com o consultor via WhatsApp, a gente vai enviar um link para ele poder assinar esse contrato. E aí esse link de contrato ele não necessariamente precisa jogar o cliente lá para o autosserviço, para ele se logar, sei lá, fazer o que ele tem que fazer lá
	Mas ele pode ser apenas o link para ele assinar, como a gente já tem hoje em AutoArq de lá. Só considera que não deveria mandar o link. Ele deveria oferecer algum recurso que eu possa obter o link. Ah tá, então a integração não é de Cortex? Se eu quiser copiar o link manualmente e mandar pro WhatsApp.
	Isso é da BU. Então morreu um aqui.
	Aí tem um outro aqui que a gente precisa ter, ele é muito importante, que é a base analítica de CCBs mães e filhas aqui, todo o relacionamento que vai ter de CCBs aqui.
	É mais trabalho de data nesse caso do que nosso em si, certo? Acho que a gente tem que solicitar a replicação do evento para a base analítica. Acho que é um chamado que a gente abre para os dados passarem a ser replicados. Aí a construção da visão seria do lado direito, talvez.
	porque daí aqui dado que a gente vai. Era legal a gente ter bem certinho o acompanhamento de tudo isso. Ela falou que é um dos maiores volumes que existe lá em consignado, que é para mandar o contrato assinado para o cliente. Isso não tem no app hoje, os contratos que são assinados não ficam lá no app da Acreditas.
	Pelo que eu vi é isso, e aqui seria uma forma de disponibilizar os contratos assinados das operações pro cliente já no app. algum espaço que a gente consiga deixar o contrato e a operação daquele cliente. para poder abrir o MDO e pegar lá o contato e enviar no WhatsApp.
	Já estou levantando os dados aqui, mas é para isso. Baixar o app da Creditas baixado. A gente pode desenvolver por inner service, mas também a gente pode negociar com eles se cabe no roadmap deles. Se couber, e eles puderem fazer lá, ajuda a gente. uma curva de aprendizado aí, setup de ambiente pra fazer entrega no app, né?
	Agora é L. Se eu não me engano ele tá com EPP também. É, o pessoal não costuma atualizar como deveria o mapa de tribos e squads, mas no mapa de tribos e squads ainda existe um time de mobile. Vou chamar o irmão aqui.
	Aí outra que eu anotei aqui das discussões que a gente foi tendo ao longo do tempo... De fato, eu tinha insistido nesse ponto algumas semanas atrás. Mas eu acho que a gente tem outras coisas para se fazer antes, que teriam um ganho mais imediato pra gente. E Yogi, essas tarefas aí não são pequenas tá, cara?
	Eu queria trazer aqui, se der. São três pontos. O primeiro ponto é atualizar os projetos, todos os nossos projetos aqui estão com Spring 2, a gente tem que ir para o Spring 3. O segundo ponto, pensando só em... Depois que atualizar os projetos, a gente se adaptar com as ADRs que a gente tem aqui da empresa. Então, usar o MS Toolkit, reestruturar os nossos pacotes, tem algumas coisinhas para se fazer.
	E em paralelo tem uma terceira também que é a questão de observabilidade e resiliência. A gente está pecando muito com esses pontos, né? Eu tenho insistido também nas últimas semanas. Tem contratos que ficam no limbo aqui em Contracts e são contratos...
	em um estado muito crítico, que é quando o cliente assina, a gente não processa o pagamento desses clientes. Então, o dinheiro está literalmente na mesa, a gente não vai lá e recolhe esse dinheiro. por falta de resiliência, na verdade. Então eu atacaria primeiro esses três pontos para deixar a casa minimamente organizada, pra depois a gente falar de mudanças tão grandes quanto essas migrações.
	мне опиньон.
	Isso me acartelhou, perdão, passei por cima de todo mundo, mas me veio na mente.
	Minha opinião aqui, médio, tá? Mas eu acho que essas evoluções, essa melhoria de observabilidade eu acho que pode ser um trabalho em conjunto, acho que a gente deveria ter essa responsabilidade aqui também, tá? Acho que em uma das agendas o Igor comentou que a questão de atualização de libs entraria em KTLO.
	Só caberia lá para Q4, então se a gente conseguir puxar antes, fazer de forma compartilhada...
	Pode trazer Valorant, né?
	Fala, Yoren.
	E tem aquela iniciativa de base analítica, e aí a gente tem a migração para a fintech. Para mim, a gente deveria primeiro migrar para a fintech antes de fazer a base analítica. Porque assim, vocês vão conectar tudo na SCD. É um puta trabalho por causa que as coisas não estão conectadas.
	E depois você vai migrar para fintech. Toda a estrutura de evento pode mudar, toda a estrutura de conexão com banco de dados pode mudar. E tudo que vocês criaram pode mudar. Fora dashboards e tudo mais. Léo, eu entendo que seria mais interessante você tentar migrar o quanto antes o serviço para a Fintech?
	Uma vez que vocês migram para a FITEC, automaticamente eu consigo pegar esse banco de dados e responder no Redshift. E aí, à medida que vocês vão resolvendo as evoluções, tudo isso já está dentro da FITEC. Parece mais interessante olhar por essa perspectiva do que tentar resolver tudo para depois migrar para fintech para refazer novamente.
	Isso, duas etapas. Uma coisa é migrar a aplicação e deixar ela 100%. Migrar para Postgre dá um pouco de trabalho. Tudo isso já estava no FITec.
	Você tem acesso ao Atlas? Eu perguntei para a Núbia pra ver se ela tem uma visão de custo, custa barato. O nosso problema do Mongo é que está tudo no mesmo cluster. E o outro é capacidade analítica. E o terceiro item é que a gente não tem pessoas especialistas em caso de problema no Mongo.
	Então tá muito relacionado à manutenção, capacidade de reagir a incidente, do que custo. Para te dar uma ideia, só do ponto de vista de governança, eu imagino que a gente já tenha um ganho grande. Porque ninguém deve ter acesso nem para ver como essas bases estão direito aqui, do mesmo nível que a gente tem, por exemplo, no que está na AWS.
	Cara, é bem ruim, tá? E a gente tem pouquíssimas aplicações aí que geram trabalho para a gente, né? Person, document... Boa. Gente, eu preciso fugir pra outro. Valeu aí. Como a gente iria puxar essa migração para a Fintech? Seria literalmente copiar e colar e tomar cuidado com questão de banco.
	Isso, primeiro faz a migração, tipo ter que recriar o repositório. Reconfigurar Kong e as aplicações para apontar para o local correto. Na linha do tempo, depois que a gente faz a migração de creditas pra fintech, a gente mexe em banco?
	O que é melhor?
	Eu acho que a atualização dos projetos, pensando na provocação do Renato, na minha opinião entraria mais em Cateliot. A forma como nós organizamos os times foi pro Cateliot. Fazer a sustentação do que já existe e permitir que a gente entregue coisas novas.
	Essa atualização de bibliotecas acaba sendo uma manutenção do que já existe.
	observabilidade é um pouco mais crítico, né? É que eu tô muito interessado na observabilidade também, sabe? Eu acho que a gente pode quebrar essa de observabilidade em, de repente, os que são os pontos fundamentais pra gente. Esteja tudo bem e o restante a gente repassa para o time de Cateliol.
	para ficar lá no banho de camaleão.
	Toda vez que a gente fala de observabilidade, pelo menos na minha mente vem o lado técnico e o lado de negócio, analytics. Geralmente quando o Gui traz isso, ou o pessoal ali com visão mais de produto, eles imaginam que vão ter tudo numa visão só. Hoje a gente não tem ferramental para isso, então é bom deixar claro qual é o escopo que a gente quer. A gente quer ter uma visão técnica de problemas ou uma visão de negócio? Acho que dá para conectar os dois, mas não é tão simples.
	O que a gente não tem, pelo que eu estou entendendo, é nem a parte técnica. Mas, por exemplo, o novo consignado tem um funil que o pessoal de analytics gerencia e eles conseguem ver por lá sem ser observabilidade técnica. Mas que também seria legal a gente concatenar isso em algum momento.
	Lá pro Redshift e aí em cima disso a gente consegue construir.
	Tô pensando aqui na...
	Depois que a gente migra de SCD para CrediTas Fintech, a gente já consegue fazer essa solicitação de base analítica? Depois da migração já conseguiria, né? E essa migração aqui?
	Essa migração proposta precisa ser planejada com um quarto antes, com o time de data. Então, por exemplo, para que trecho vocês vão conseguir? Eu tenho que desligar o serviço de contract. Então assim, é um pouco mais trabalhoso e precisa de um desconfi de como isso vai executar, talvez no P3, para dizer qual é a complexidade de como é que a gente deveria organizar esse P4.
	talvez uma iniciativa para descobrir como fazer esse processo? E aí em paralelo eu acho que eu consegui falando com a moça. Aí a dependência é com eles também? Legal, eu vou deixar ela aqui no cantinho. Essa daqui eu começo esse Discovery em Q3, principalmente do spike técnico aqui.
	Outra coisa que a gente tem aqui é a troca de condições de contrato em compras. O cara quer trocar só a data de primeira parcela do contrato. Tem que passar tudo por contract? Não entra como escopo de vocês resolver isso aí. Lá em Pricing ele tem a data de vencimento, a data de primeira parcela.
	Volta para a esteira, refaz as condições com as novas datas e reemite o contrato.
	Então assim, do lado de contract só deveria existir uma opção, que é cancelar contrato e nunca editar o contrato. Entendeu?
	É, Nathã, você comentou isso aí, cara, também.
	A recuperação está incluída, tá? Qualquer alteração de condições tem que passar pela nova mídia, para o componente de propósito, que vai atualizar lá corretamente os valores, então vai emitir a nova mídia de contrato. Passando por compras, né? Não, nenhuma. É sempre pelo mesmo processo.
	Mas é o que o Natan comentou, o time, em teoria, vão desenhar. A jornada é para isso, mas a gente precisa disponibilizar essa funcionalidade para quando chegar esse contrato. Na verdade, a funcionalidade é só de cancelar, né? Cancelar um contrato já pago.
	Tem algum cenário onde depois que o cliente já recebe o dinheiro ele quer trocar a data que ele vai pagar aquela fatura do contrato dele? Isso acontece lá? Isso é renegociação. Isso acontece lá em Finópolis. Quando isso acontece, ele gera uma nova condição.
	E eles emitem um novo contrato, tá? Mas isso não afeta vocês, porque eu gero o contrato do jeito que eu quiser. Certo, mas hoje eles não geram em contratos, certo?
	Não passa por contratos para fazer essa emissão. Sim, mas eles vão passar pela nova exterior de Alto Alegrete.
	Qualquer alteração desse tipo aí, ela vai passar pela nova estruturação. Tudo vai passar pela esteira de Altec, ou seja... Voltou para LAP, vai voltar, né. E vai gerar um novo contrato. Aí tem as inteligências ali, que é, em alguns casos eu tenho um aditivo, em alguns casos eu tenho que pensar no contrato.
	E tem só o cancelamento e criação do novo sem desembolso. Legal, aqui deve ter pouco ajuste. Claro, talvez existam algumas exceções de erros operacionais grotescos e precise resolver, mas no geral não deveria ter feature para cancelar um contrato pago.
	Eu acho que vale entender talvez, Ogui. Só para ver se a gente está todo mundo no mesmo entendimento o que significa troca de condições. Beleza, eu vou chamar o Edu Costa que acho que ele está bem próximo de estruturação e eu vou falar com a Elisa de FinOps, que eu tinha falado com ela no in person.
	Ela comentou que sim, e que hoje é assim. Beleza Vou precisar sair, tá? Beleza Valeu, Obrigado aí. Valeu, Tchau, tchau.
</content>
</page>
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3c0ed3be185b819ea2dfc83f1a6ddded as of 2026-08-18T21:25:45.009Z:
<page url="https://app.notion.com/p/3c0ed3be185b819ea2dfc83f1a6ddded">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e" title="Checkpoint final - visão modernização de Benefícios ‣"/>
</ancestor-path>
<properties>
{"title":"Checkpoint final - visão modernização de Benefícios"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Zaka atualizar os números finais do levantamento até o final do dia para Masuki revisar à noite [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80aeba63f6fc570e39db]
	- [ ] Desligar 6 aplicações até final de agosto (4 aplicações sem função ativa + 2 já desligadas pelo time de Exartec) [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b8098af36dd50b05b8e51][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80589016cd46e2f8e75f]
	- [ ] Zaka revisar repositórios em profundidade para confirmar aplicações que podem ser desligadas [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b805ba689f60dc418b9ec][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80aeba63f6fc570e39db]
	- [ ] Agendar reunião de overview sobre as aplicações com Zaka, trazendo Fabi e Janderson do time [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80bea0f2d8a4f939840b][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b801bba10e45308e7d74f]
	- [ ] Enviar apresentação final para Sérgio após Masuki revisar [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80aeba63f6fc570e39db]
	### Progresso
	- **Levantamento de infraestrutura concluído** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80cabba2eb9ff61322e7][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b803b8b61f31b83fd3529]
		- 44 aplicações no total, sendo 6 compartilhadas entre os 3 produtos
		- 15 aplicações exclusivas para Cartão de Benefícios com custo de \$4 mil/mês (o maior custo)
		- Infraestrutura anual em produção: $`104 mil dólares (aproximadamente R`$ 600 mil)
		- 10 aplicações exclusivas para Consignado Privado legado
		- 2 aplicações exclusivas para Antecipo
		- 3 aplicações temporárias criadas para apoiar migração para Servicing
		- 5 aplicações órfãs de função não determinada
	- **Aplicações identificadas para desligamento** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b8098af36dd50b05b8e51][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b802cbf57efdda301c48d]
		- Benefits Contacts Migration, Payment Persons e outras já têm tickets abertos
		- 2 aplicações já foram desligadas pelo time de Exartec no meio do processo
		- Time de HRTEC está desligando PMT-Person
	- **Revisão de textos da apresentação realizada** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b807c9b57df3da1b9590e][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b802aa723e9b69801d764]
		- Ajustes nos pontos sobre superfície de ataque, carga cognitiva operacional e segurança
		- Prazo de entrega: amanhã (depois de amanhã é a apresentação)
	### Bloqueios
	- **Dependência crítica do Dexter** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b8006858eff6847e79efe][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b802da6ccf76169241660]
		- Biblioteca principal desatualizada há mais de 6 anos
		- Dependência dos 3 produtos no Dexter é alta o suficiente para tornar atualização inviável sem desligar ou substituir
		- Versão em uso foi deletada pela comunidade, mantida apenas como cópia de imagem Docker
		- Situação similar ao Hanami
	- **Integrações com alta taxa de erro** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b8006858eff6847e79efe][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b802da6ccf76169241660]
		- 7 integrações operando com erro acima de 12%
	- **Aplicações de sincronização podem precisar permanecer ativas** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80c9beb6da5b9c1ae56d][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b806d8752fb2bcfcfc762]
		- Aplicações que sincronizam Dexter com Servicing (Payroll Contacts, Benefits Contacts Migration, Benefits Payroll Migration)
		- Mesmo após migração do Consignado, podem precisar continuar ativas por causa do Antecipo
		- Necessário revisar quais realmente podem ser desligadas
	- **Complexidade e volume de aplicações** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80f895a8e9d62d9c3078][^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80aa9d7bcd490d9cec70]
		- Alto volume de aplicações para serem acompanhadas por headcount disponível
		- Aplicações com nomes ambíguos que não indicam função
		- Dependências entre aplicações às vezes são apenas fluxos sem função real
	- **Risco de saída de Adriano do time** [^https://app.notion.com/p/3c0ed3be185b81aa81abe7c1ac5e276e#3c0ed3be185b80c5984ce14d52044125]
		- Comentários indicam possível saída, o que representa risco para continuidade
<empty-block/>
	<empty-block/>
<empty-block/>
	Ah, não aguento mais de você hoje, Aurélio. Nossa, já tá participando de muita reunião, né? Ah, pelo amor, hein? Não se preocupe, né? Tem dois dias de off-site. Três, né? É, dois dias e meio, né?
	Primeiro a gente sai pra correr, depois começa. Agora eu não tô correndo nada. Lá eu ainda tava correndo um pouco, agora eu não tô correndo nada. Vai só caminhar. Eu vou só ficar fofocando enquanto vocês correm, tá?
	Mas aqui vamos bater rapidinho, eu tô falando em exercícios, se tudo dá certo. Vou para o crossfit agora, Aurélia, eu tô fazendo o teste, ver se eu me adapto ao crossfit.
	é mais divertido, dinâmico, cada dia é diferente, tem alguém dizendo pra você o que você tem que fazer
	É. Fazer um... fazer um personal trailer. Então, era... é... por isso que eu fui. Eu tava fazendo o funcional.
	era um funcional bem dinâmico, tá? Não é um crossfit comparado com as aulas que eu fiz, mas em termos de dinamismo, de quantidade de coisa e carga e tudo mais, não ficava muito para trás não. mas eu tava fazendo um funcional que era eu e mais duas pessoas no máximo e o personal e eu já estava ficando entediada de ficar trancada naquela salinha
	com as mesmas pessoas, fazer os mesmos exercícios, mudar um pouco mais, né, enfim. Eu vou tentar para ver se uma coisa mais dinâmica assim me anima.
	Tem alguém que põe uma lista do que eu preciso fazer.
	mas eu morri tá eu fiz três aulas eu acho morri nas três e descobri que eu não tenho força nenhuma para nada tudo bem você vai morrer nas próximas duas semanas, tá?
	O importante é não desistir, depois da segunda semana piora um pouquinho mais, mas aí lá na quarta vai melhorar, tá? Como é que é aquele exercício que a gente... Sobe a barra, aí põe ela aqui e levanta. É... Puxa o Jack.
	mas que pega do chão pega a barra do chão joga aqui e levanta e desce e vai Eu fiz sem peso, só com a barra né, para tentar acertar o movimento. Levei muitos minutos para acertar o movimento. e não jogar com a minha bunda pra frente, né? E aí, passaram uns dois dias eu me arrumando um negócio roxo aqui assim, ó.
	nessa altura da clavícula. Ah, normal, causa os hematomas aqui, enquanto você tá aprendendo aí, mesmo depois de você aprender, também causa os hematomas. Sim, sim. Mas melhora. você aprende a técnica e depois passa e é com uma barra de 15kg né? não, depende, lá tem 3...
	Barras de peso diferente, eu acho que eu fiz com 10. Ah, tá.
	Ah, deixa eu dar um toque no Zaka, ver se ele vem. Eu queria que fosse muito rápido mesmo, que eu já tô cansada. Não é igual?
	Deixa eu já ir abrindo. Tá todo mundo prometendo coisa do meu agente aí.
	Eu não prometi nada.
	Ele tá prometendo que você criou um negócio mágico que mesmo que você não assine um input pra ele, ele encontra todos os problemas da aplicação em razão. Ele encontra poema, falha de segurança, biblioteca desatualizada, código duplicado, coisas sem teste, mas ele não vai encontrar falha no contrato.
	Exatamente. Difícil de explicar, né? Nossa senhora. Bom, vamos começando aqui, só pra ver se a gente tem alguma dúvida pra tirar com o Zaka. Mas eu acho que eu entendi aqui, beleza. 44 aplicações, 6 são compartilhadas pelos 3 produtos ali. A maior fatura é do Banco do Dexter, na hora que o Sérgio vir, o nome do Dexter, ele ainda tá ligado, ele deve ter um infarto. Infra por ano em produção, no total, 104 mil dólares.
	Dá quinhentos e poucos mil reais, seiscentos mil reais só.
	Tem 15 aplicações exclusivas para rodar cartão de benefícios com um custo de 4 mil dólares por mês, é o maior custo que a gente tem. Que loucura! Nossa, eu não imaginava isso não! Fiquei surpreso! Achei que...
	Achei que não tinha tanto custo assim o cartão da benefícia em termos de infra. Nem se... nem... nem paga infra o produto. A chamada que está compartilhada pelos três produtos são seis aplicações, já que eu imagino que sejam coisas ao redor do portal do RH, admin e afins, né?
	é consignado privado legado tem 10 aplicações exclusivas para o produto órfão e de função não determinada 5
	Ah, Jesus. Antecipo, exclusivo para Antecipo são duas aplicações e sistemas que foram criados para apoiar a migração do admin. para a Servicing tem três aplicações só para pré-processos, são sistemas temporários.
	é aquele ponto que não é custo, né? A gente tá vendo custo aqui, não é sobre isso e tal, explicar, se precisa de atraso, tarefa cognitiva.
	Eu tinha alterado esse texto, acho que o Zaca alterou de novo, vou alterar.
	a superfície de ataque da super grau não entra muito em detalhe aqui de umas coisas que pro sérgio não é o do lado do pgp É, eu vou alterar, eu acho que vale, se pretende de ataque, cargamento de motivo, segurança, beleza. Aí eu vou só alterar esse... Isso, sem patch de segurança...
	Mais seis anos, eu volto a se cursitar. Uhum.
	E a carga com o initio eu vou colocar mais que o volume de aplicações por pessoas por hc e aplicações que não são fáceis da gente compreender o que elas fazem certo tá A dependência dos 3 produtos no Dexter é alta o suficiente para tornar a atualização inviável. Testa desligar ou substituir. Enquanto isso, 7 integrações operam com erro acima de 12%.
	É, eu só ajustaria talvez ali o de aplicações ter nome que não indiquem.
	comunica função tá para as aplicações talvez estão não sei existe várias misturas de responsabilidade como que uma aplicação se comunica com outra né Porque, ok, nome é um problema, mas é o que eu vou falar, assim, então, então renove e pro nome que faça sentido. É. Alto volume de aplicações para serem acompanhadas.
	demora na resolução de problemas, problemas de estado e tamanho do parque.
	Tá. Às vezes, esses temas...
	Pausa, baixa o acompanhamento.
	com pouco ou nenhum uso, em despostas.
	Estamos desatualizados. Baby principal do Dexter, desatualizada há mais de seis anos.
	Oi gente, eu vou dar um, desculpinha que eu tava num papo ali com o Luiz, Inácio e cada enxadada uma minhoca, não consegui nada no privado. Um assunto por outro e as reuniões de 30 minutos serviram uma hora.
	Para a gente acontecer justamente.
	Zaka, a gente passou por esse slide aqui, acho que ok, o Aurélio só quase caiu para trás quando ele viu a quantidade de coisa para benefícios e do custo. do cartão-benefício, eu fiquei surpresa. Eu até fiz aquela checagem que você falou se o valor não estava sobreposto, né, e não tá, realmente.
	ele representa a metade do local é onde tá órfase de funcional determinadas e eu acho que eu vou trocar só o texto por alguma coisa sei lá
	Tipo... não sei, mas vou dar um outro nome assim mais... tipo ambíguo. É tão claro que a gente tá deixando isso ativo por... E a gente não sabe o que que é, sabe? Beleza!
	Aqui a gente mudou um pouco os textos, tá, Zaka? Então, superfície de ataque. APIs e sistemas com baixo acompanhamento, com pouco ou nenhum uso, sendo expostos à possibilidade de ataque. Acho que a superfície de ataque... O que? A API. Ah, tá. Eu já altero. Carga cognitivo operacional, alto volume de aplicações para serem acompanhadas, demora na resolução de problemas produtivos, dado o tamanho...
	é que eu tô escrevendo correndo e numa letra minúscula lá do tamanho é depois de amanhã né é mas a gente tem que mandar amanhã Tá bom, eu acho que ele desistiu. Eu acho que ele já rompeu o PDF. Vamos lá. Vai ser bem.
	Segurança, sistemas desatualizados, livre principal do Dexter desatualizado há mais seis anos. Tem um espaço que tem pouco aqui. A dependência dos três produtos no Dexter é alto o suficiente para tornar a atualização inviável. essa desligar ou substituir. Enquanto isso, sete integrações operam com acima de 12%. Pra dar uma dimensão. Esse aí o Aurélio sentiu na pele e comentou.
	é difícil a gente a gente para você ter uma ideia a gente tá usando a gente usa uma versão tá que foi deletada pela comunidade em si e assim porque a gente usou não tem um porque a gente tem uma cópia de uma imagem docker salvo no nosso que é a versão que compila a aplicação. Se pegar qualquer versão, uma abaixo e uma acima, já não compila. É a mesma situação do Hanami lá, no caso do...
	do Home Corp e do Corp, né, tá bom. Sim, é que o que que a gente já tem planejado, né? é essa essa primeira frente quando a gente fala assim não depende de nada quando agora agora quando Qual que é a data? Eu acho que é melhor a gente colocar uma data. Tá bom, tá bom. É, não tem nenhum impeditivo, né, de desligar. São aqueles casos que a gente viu que são aplicações que estão rodando.
	Mas não tem nenhuma função, não tem request.
	Dá para a gente colocar final de agosto, começo de setembro? Me fala uma data aqui, se é factível. Dá, dá. Eu acho que final de agosto é viável, sim. consegue. Você sabe quais são essas aplicações aí? Eu coloquei nas anotações aí, nos notes, mas acho que tem uma que é Benefits, Contacts, Migration...
	Ah, essas já estão para ser deletadas já. Inclusive você colocou como uma deprecated lifecycle dela. Não, não, já tem ticket inclusive, tá. Tá, boa. Mas quem que vai desligar, você mesmo? Eu não, é Faldeixo, eu abri o ticket pra eles desligarem Ah, tá bom Tá na... Mas a gente veio ali pra vocês me abrirem o ticket duplicado Tá bom
	Porque tem algumas coisas que é terraforma que a gente não consegue ligar só com creditas. Inclusive depois houve uma situação, uma aplicação aquela de... Era um hotsite de produto, daquele de store, né, a gente excluiu ela, pediu para... A gente abriu o ticket para a foundation desligar e excluir E foi excluída e depois ela voltou, ela apareceu de novo A gente não entendeu o que aconteceu
	Deixa só entender um ponto, quatro aplicações, essas quatro, essas que a gente tem para derrubar agora e além dessas, duas já foram desligadas pelo time de Exartec. Ou são duas que a gente tem para desligar, mas as duas jeito perfecto. É, acho que quatro que tem para desligar e duas que já foram desligadas. Dessas quatro, uma delas inclusive é o Payment Persons que...
	que essas duas apareceram quando a gente estava fazendo o processo de desligar a PMT-Person, a gente descobriu mais duas que poderiam ser desligadas, que era mais fácil, a gente desligou no meio do caminho. E o próximo passo é desligar a PMT-Person e isso está sendo feito pelo time de HRTEC.
	Tá bom, o que eu ia pedir, Zaca, eu vou alterar aqui para 6 aplicações, que é essa frente, vamos colocar 6. Mas aí o valor vai mudar, né? É, 6 aplicações, aí você atualiza aqui o valor. Tá bom. Vou só colocar xxx. Tá bom. Pode deixar. É... Tá bom. Vou só colocar xxx. Tá bom.
	Quatro aplicações de...
	Tá bom.
	E aí outra frente a gente pretende desligar 3 são 10 aplicações para atender só o produto legado E três que são aquela linha lá de coisas que a gente desenvolveu agora para ajudar na migração. E que aí são aplicações temporárias que já... a gente já mataria mesmo mas quando a gente olha para o que a gente tem mesmo de um parque de aplicações a gente estaria falando de 10 que
	que a gente venha carregando. É, eu só tenho uma dúvida desse ponto aí do ao concluir a migração e para ser vincentar
	que tem aplicação exclusivamente para fazer questão do legado, mas o...
	Eu antecipo, eu antecipo e também passo para o lançamento da mesma aplicação de sincronização com o serviço, então se eu não desligar eu antecipo ou eu não desligo isso também.
	Como é que é?
	É que assim, existe algumas aplicações que elas são responsáveis em garantir que a gente está sincronizando o que está no Dexter, né, com o server C-lon ali, né. Então tudo o que acontece ali a gente replica para lá, só que passa por ali consignado e passa antecipo, não é só consignado. Então mesmo que eu faça a tombamento e todos os consignados que ainda restam não tem problema.
	Pode ser que tenha aplicação que vai ter que ficar ativa por causa do Antecipro. Por causa do Antecipro, tá. Porque o Antecipro ainda precisa ser sincronizado. Ele faz o sync, né? Sim.
	Claro, a gente tá falando de poucas aplicações, mas só pra ficar um alerta aqui, tá? Vamos tomar foto de Facebook pra apresentação aqui, tá? Mas você tá falando que são essas três, essas três aplicações de apoio à migração, elas não somem? Elas não somem.
	se eu tô fazendo... se eu ainda tiver um antecipo, nós não somos, porque antecipo a gente sincroniza com o long e serviço também, né? Uhum.
	Essas três aqui, no caso teve o nome delas.
	Payroll Contacts, Benefits Contacts Migration, Benefits Payroll Migration, então essas três. Benefit Payroll Migration é do Consignato Novo. Que é o BPM, essa a gente pode desligar, né? Essa já tá no chip, tu pode desligar, tá? Aí tem o Benefício, o Payroll...
	Qual que é o nome aí? PayrollContact. He benefits contract migration. PayrollContact... Eu nem lembro o que que é isso aí. Pode ser? É. Eu...
	A gente olha depois, mas acho que não vai afetar a apresentação aqui, tá? Tá bom. Esse é o detalhe. É, como eu disse pra vocês, eu... Eu não me aprofundei em todos os repositórios aqui, então pode ser que a informação não é 100% fidedigna, né? Mas eu posso revisar de novo agora à tarde, só para confirmar se não tem nada que ficou de fora aí ou que a gente tenha que remover dessas três.
	é importante zaca eu também mexia aqui porque seis aplicações com 13 da 19 tava dando 17 estava quatro né tá bom aí eu alterei aqui para gente colocar o valor ano e o tanto de escopo tá aí já mudou eu acho que é isso acho que entrou para o sérgio é a gente mostrar que a gente tem um plano levar aqui
	Aquilo que é compartilhado, eu, dedicado, antecipo e cartão de benefícios depende da evolução da frente de AT&T que a gente desliga aqui, não tem muito para onde correr.
	Tem mais algum ponto, Aurélia, que você tenha...
	Não, mas tem algumas etapas que a gente pode fazer, mesmo que a gente precise avançar na frente. Dá pra desligar isso? A gente pode analisar essas aplicações aí pra ver o que que tá sendo feito nessas aplicações. Às vezes tem uma função tão simples rolando em uma aplicação e eu tô mantendo ela por um negócio tão besta.
	A gente já teve várias situações aí que eu fui desligando alguma chamada de requests que estavam sendo feitas por uma das aplicações. Essa request não estava fazendo nada, só fazia parte do fluxo, mas não tomava nenhuma decisão. Mas quando a gente olha, por exemplo, a nível de Datadog, a nível de integração, olha, não, a aplicação X depende da aplicação Y.
	Só que quando a gente olha no código, não, né, é só um fluxo perdido lá de uma ficha de flag que alguém ligou no passado e tá lá.
	Tá bom, eu acho que aí a gente fala no speech ali, Aurélia, e você me ajuda a falar ali com o Sérgio e tal. Aí, Izaka, a gente só precisava que atualizasse esses últimos números finaizinhos ali hoje ainda. Tá bom. Que aí o Maçuki vai ver mais à noite e a gente vai fechar para mandar, tá? Tá bom, eu vou me aprofundar um pouco mais nesses repositórios que eu não conheço a fundo, tem uns repos aqui.
	que talvez me faça mais sentido, não sei se você conhece, Aurélio, Open Benefits Conciliation, por exemplo. É do... integração de parcerias. mas como conseguir nada privado e faz mais sentido né também pro cartão Não, não para o cartão, mas talvez para o antecipo, né? Para ele poder movimentar os funcionários, tá bom. É porque eu tinha visto aqui, envio de contatos e parcelas para todos.
	É, tem que dar uma olhada, tem que dar uma olhada com calma aí, mas a gente pode passar uma lista, a gente pode, cara, é... O nome Open aqui é uma analogia, tipo a Open Finance? Tipo o Open Benefits, então tudo isso aí é de IPA externa Para os sistemas dos parceiros usarem lá toda a pista Sim, houve uma tentativa no passado de que...
	Vamos inaugurar, acredito que vai inaugurar um tipo um Open Benefits aí, uma API aberta na plataforma, mas isso nunca foi para frente. E quando eu bati o olho, pensei em algo desse tipo mesmo. Se quiser, Zaka, depois... Não precisa ser pra agora, pra reunião de vacina, mas é... A gente pode pegar uma horinha aí, uma agenda, uma meia hora, e a gente pode passar a recorrer pra gente...
	Eu te dou um overview também, a gente passa a ver isso. Seria legal.
	E ver se não vale trazer alguém com você, Zaka, nas conversas, tipo o Ryu, ou o Adriano. Tem que ver quem do time você entende que vai estar mais próximo dessa frente. Os mais feelers que vão estar mais próximos dessas frentes, que vão desligar o Meirai Sistemas.
	E aí talvez trazer com você nesse papo coreano. Acho que a Fabi e a... Eu levaria a Fabi e o Janderson. Do lado de Tchartek e o Janderson e do lado anterior a Fabi. O Adriano não tá pra sair mesmo? Alguém falou ali a... Eu também fico isso na cabeça A Marcela comentou algo do tipo Talvez ele deixou algum Fez algum comentário que deu a entender isso
	mas assim é um risco que vem seguindo a gente aí perseguindo a gente faz um tempo tá bom beleza gente obrigada a isaca eu vou acompanhando aqui depois quando você terminar se puder só mandar uma eu habito lá que ele naquela tarde que tá ansiosa. Valeu, beijo, obrigada, tchau, tchau.
</content>
</page>
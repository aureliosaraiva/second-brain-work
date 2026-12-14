Here is the result of "fetch" for the Page with URL https://app.notion.com/p/396ed3be185b813a9c81d0f9c5f04013 as of 2026-07-07T12:00:48.694Z:
<page url="https://app.notion.com/p/396ed3be185b813a9c81d0f9c5f04013">
<ancestor-path>
<parent-page url="https://app.notion.com/p/396ed3be185b81749b71f1c5d8abe493" title="Aurelio / Renato ‣"/>
</ancestor-path>
<properties>
{"title":"Aurelio / Renato"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Agendar reunião para feedback de avaliação [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b808a8eb4eac621ef0d00]
	- [ ] Consolidar informações sobre Person V2 e trazer planos para discussão na segunda-feira com a equipe, incluindo Marcelinho [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80b085f7dcc849606664]
	- [ ] Verificar cenários no back-end de benefícios relacionados a atualizações de Person [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80fead66fa8021b86822]
	- [ ] Considerar todos os cenários mencionados: B2B, Home, AutoEdit [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b806db311f4bd035d10b8][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b806482c5f7d0691dcfba]
	### Progresso
	- **Configuração de infraestrutura**: Discussão sobre uso de manifestos para configuração de monitores no Datadog via CRD (Custom Resource Definition), facilitando migração e versionamento no repositório [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b800a8ef3cb1f137ebc9b][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80daa2f5fee149e25035][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80c7a17ed4cbbaa40fcf]
	- **Person V2 vs V1**: Análise sobre migração para Person V2 no fluxo de AutoEdit e sincronização com Loan Application, identificando que V2 não resolve completamente o problema de versionamento na LAP [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b8001901afefc126904bf][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80aa865aeeb4100090ee]
	- **Levantamento AutoEdit**: Mapeamento dos pontos de atualização de dados no fluxo - criação de Person, Creator Update no LeadForm, e na política (pessoa exposta e cidade de nascimento) [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b809fba34e1db70e37a98][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80dab6d0d53c1fe483bf]
	- **Abordagem proposta**: Em vez de escutar eventos de Person, atualizar dados a cada avanço de step, garantindo que a proposta sempre avança com Person atualizado [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b800f9e40cdafa343c0fe][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b803b98a7c97d2f578e8a]
	### Bloqueios
	- **Dependência e sobrecarga**: Falta de uma camada de princípio/sênior que reduziria sobrecarga e dependência nas definições, embora tenha melhorado com maior participação do Maçã [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b8002a5a4f0786044cc3c][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80b7a0a1dd2cc27e81c6]
	- **Complexidade de versionamento**: LAP precisa conhecer a versão de Person usada na validação do contrato, pois atualização automática pode causar inconsistências se dados mudarem após assinatura [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80949804dd49b1f137f3]
	- **Volumetria de eventos**: Person recebe volumetria altíssima de updates, muito maior que solicitações na LAP, tornando inviável escutar eventos e atualizar banco de dados constantemente [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80a0956fc8ea3011f900][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b800f9e40cdafa343c0fe]
	- **Token de autenticação**: Escritas em Person V2 exigem token do cliente, dificultando processos em background que não têm autenticação [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b807fb79fe127fae160ee][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b806495f3d64d4680144a]
	- **B2B sem autenticação**: Em cenários B2B (especialmente alto fim), lojista envia dados mas cliente não está autenticado, descobrindo identidade apenas na assinatura do contrato [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b803790accf40976293ba][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80be939ee40f8c3ae63a]
	- **Propagação V1 para V2**: Edições feitas em V1 (operações assistidas, LAP) não serão propagadas para visão de Person no back-office, que usa 100% V2 [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80238394e009713b1f2e]
	- **Data de expiração**: Data de expiração atual é do Price (taxa de juros), não da proposta, gerando discussões sobre movê-la para componente de pricing [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80619b97c1a05e0de63d][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80289f95fa1a8f8c3f92]
	- **Sincronização Assets e Pricing**: Mesma necessidade de atualização na Loan Application existe para Assets e potencialmente Pricing [^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b80209d4dd15c6b1b03a6][^https://www.notion.so/396ed3be185b81749b71f1c5d8abe493#396ed3be185b806cb28bdd19123f2504]
<empty-block/>
	<empty-block/>
<empty-block/>
	E aí, tudo bem?
	Nucleiditas, a gente fazia uma configuração via manifesta, sabe? Pra ficar tudo no repositório. Então, os monitores a gente consegue deixar tudo no rep. Até facilita pra migração, caso a gente mude do Datadog pra outro lugar, né? Não fica tudo no console.
	perdi essa mensagem. Boa.
	Falei, ah, nem sei como é que essa operação aqui funciona, não faço nem ideia. No Datadog, você consegue exportar para um manifesto, né? Todos os alertas, tudo isso. Aí, da mesma forma, a gente consegue criar e acredita, sabe?
	Sim, tem umas configurações a mais, mas a gente não coloca comando de Kubernetes não, o Credits abstrai ainda. É, mas quando você muda lá pra "-k", ele muda o processo de...
	construção do deploy. Ah, entendi. Que aí você coloca obrigatoriamente para ceder aquele arquivo kubernetes.yaml. Entendi. Quando você usa ele, você está indo para a configuração freestyle. Entendi. Abre portas para configurações de Kubernetes. Isso, e aí cada um implementa do seu jeito, porque aí é um...
	O Edu já colocou isso no Dev Experience também, para partir de Kotlin, então a unificação do CICD já está prevendo meio que o uso desse CRD também. CDR, CRD, não sei a sigla certa. Não, é o arquivo de configuração do Datadog. Deixa eu ver qual que é o termo.
	CRD, Custom Resource Definition.
	Essa é a sigla para essa configuração.
	Beleza. Cara, eu queria trocar uma ideia com você. Bom, tá chegando a avaliação, né? Eu queria um feedback seu. Um pouco do que a gente passou nesse ano, até de pontos a melhorar, o que está indo bem, o que você enxerga. Possiveis mais foco em alguma coisa, queria ouvir um pouco de você. Desculpa Ti, não tinha preparado.
	Foi mal, mas se quiser a gente marca outra só pra ir.
	Mas se quiser eu marco outra pra isso na semana que vem, não tem problema, desculpa.
	Eu marco amanhã, pode deixar.
	Beleza.
	Espanta ele. Te mandei um beijo. Ah, boa.
	Eu vou dar uma apressada aqui. Beleza. E... Desculpa, eu falando alto eu falei sacanagem, nem avisei a hora.
	Também. Muito bom. Obrigado. Obrigado. Obrigado.
	Ah, eu tenho algumas, mas eu já te falei já, mas você falou, é assim né, a gente, eu vejo uma camada, uma camada de princípio que ajudaria a gente. tiraria um pouco da sobrecarga que tem em você e a nossa dependência das definições que a gente acaba entendendo que deveria ser sua, mas isso acho que melhorou.
	um tempo pra cá, o Maçã está participando mais também, mas a gente está definindo e o que você traz pra gente é, pessoal, decidem aí. Antes de ter um bloco, avaliem as opções e já tentam ir para uma abordagem que a gente valida no final só, sem uma dependência muito forte.
	Mas é difícil, porque no geral, cara...
	Cara, no geral, assim, não dá tempo de desenhar e estuprar tudo, tem que desenvolver e planejar as coisas enquanto tá sendo curtido. Sim. Boa. Queria aproveitar esses minutinhos pra gente trocar uma ideia sobre a atualização de Pearson no fluxo de AutoEdit, né?
	Isso também é um pouco linkado ali que a gente vai liberar em operações assistidas ou até na edição da LAP e alguns dados da pessoa e a gente fazer o sync na Lua Application.
	Aí uma pergunta que eu troquei uma ideia com o Zanon na semana passada e ele falou Por que que a gente não tá usando o Person V2? Assim, a gente sabe que tem... Tem resistência de a gente antecipar validações ali na jornada, mas talvez não valha a pena a gente...
	tentar voltar o foco em cima disso em vez de fazer alguma coisa mais sistêmica para resolver esse problema aí trazendo essa provocação aqui para nós Na prática, o usuário que está sendo criado em Acquisition, ele faz o login ali também quando ele continua a proposta dentro do Leadform.
	Nesse momento a gente não poderia assumir uma Person V2 no nosso fluxo?
	Sim e não.
	Ou seja, a Acquisition está armazenando uma série de informações, aí chega no ponto do fluxo. e a pessoa faz roguinho, né, e eu tenho um toque. Só que os dados que a pessoa já preencheu o formulário já foram persistidos no livro de forma. Aí o que acontece para eu conseguir persistir isso aí? Eu tenho que trazer esses dados de volta para a camada, talvez, do BFF.
	E devolver para o person usando o token do cliente. Eu tenho que fazer um caminho de um dia a sempre. Porque eu estou armazenando tudo num local que é inválido, ou seja, sem token. E aí de repente, no final do ponto, eu vou ter que resgatar todos os dados e salvar eles novamente.
	Eu ainda preciso do toque do cliente para fazer esse processo, esse é um ponto. O outro ponto é que... Mesmo que eu use a V2, isso não resolve o problema de versionamento de persa na LAP. Porque assim, são dois problemas diferentes. Um é eu usar a PSV2 como fonte da verdade, e aí eu tenho, de certa forma, uma pessoa canônica ali, tá?
	E o outro é que a LAP precisa conhecer qual é a versão da peça, porque ela foi ajustada. E se eu atualizar a LAPI automaticamente, toda vez que acontecer uma mudança nos dados da person, na nova version, eu posso ter problemas de inconsistência. Por quê? Porque os dados que eu usei para validar o contrato...
	O momento pode não ser o mesmo depois da assinatura do contrato. Pode perder a informação ali no meio, dependendo da jornada. Isso, eu acho que perder a informação da V2 é mais difícil, tá?
	De certa forma, é até difícil, sabe? Não é tão comum, mas...
	O risco, quer dizer, talvez não, na verdade assim, talvez valha a pena o risco pelo fato de que a probabilidade de obter dois clientes...
	A pessoa tá fazendo edição em dois pontos do ecossistema ao mesmo tempo e oiverso é baixíssimo. A gente não tem uma volumetria alta. Tipo, qual que é os dois fluxos que a gente tem? Não, três fluxos que a gente tem hoje. de uma pessoa que não é cliente, tá? A pessoa pode ir no aplicativo, editar os dados dela na área de edição de dados. A pessoa pode ir em consignado, criar um...
	É, é mais alteração de dados, né, acho difícil a gente ter, por exemplo, um desses fluxos apagar, por exemplo, a renda. Porque é incremento, né? É que a V1 tem esse perigo. A V2 não tem.
	Por quê? Porque eu não consigo ir lá e apagar a renda apenas enviando o objeto vazio, como acontece no Brasil.
	de recurso a recurso, porque é um sobre-recurso, eu não consigo ir ali e sobre-escrever todos os argumentos de uma vez só, assim como eu tenho um sobre-recurso para endereço, um sobre-recurso para telefone. Então, tudo que é feito ali é atômico. Sim.
	Você acha que vale a gente estressar esse ponto?
	E de fato, nesse fluxo eu tô entendendo que a LAPI poderia simplesmente... o QEV2 é a versão que ela tem que usar, né? Pelo menos pra... Eu acho que ainda não.
	atualiza o estado de persa ou eu poderia é escutar o evento acho que pior tá escutar o evento porque é pior porque eu acho que a volumetria alta eu vou ter que ficar batendo com cuidado o tempo inteiro para procurar chave de peça ou para atualizar.
	Mas como seria no Step? Eu não entendi essa parte, desculpa. É que toda vez que eu avançar o cliente financeiro, eu sempre avanço o cliente financeiro...
	pegando a última versão de Pyrex com o V2.
	Tchau.
	Poderia ser um fluxo dentro da própria One Application, ou poderia ser alguma coisa no AutoActLong. Tipo, o AutoActLong poderia escutar os eventos de StepCreator lá, e sempre garantir que a cada fluxo está atualizado. Por que isso? Porque se o cliente parar, pensa o seguinte...
	Daqui a três minutos, tá? O cliente parou na esteira de originação. Se eu fizer atualização de parço, automaticamente... Todas as vezes que eu rolar uma atualização de Pearson, significa que daqui a dois meses, quando eu rolar uma atualização de Pearson, eu vou estar editando propostas antigas.
	Ah, mas eu acho que o filtro tem que ser de propostas em Hong Kong, hein? É, mas ela ainda aposentou a Hong Kong ainda.
	E na nova esteira, não, porque a gente tem a data de expiração, não. Isso, mas é...
	Tem a data de expiração, essa data de expiração é temporária.
	A gente quer matar essa data de inspiração, porque essa data de inspiração é data de inspiração de Price, não é data de inspiração da proposta.
	Entende? Ou seja, quando eu faço o preço do cliente, o preço do cliente tem um prazo. A taxa de juro, a validação, né? Só que a proposta, ela poderia ainda... O cliente poderia voltar daqui a dois meses e eu poderia reabrir ou continuar uma proposta parada ali, tá? Tem sido discutido bastante esse ponto aí, tá? É, de fato é a precisão.
	Por enquanto, assim, está certo do que está hoje, mas muito provavelmente a gente deve levar essa data de expiração para dentro do componente de price. Por quê? Porque é o prazo do preço dos juros que foi acordado. Assim como você vai no banco, pegar um empréstimo ali, olha, o gerente do banco vai falar para você, olha, eu consigo garantir essa taxa de juros.
	até semana que vem, depois da semana que vem eu vou recalcular novamente e pode ter subido ou aumentado, por quê? Porque o preço do dinheiro muda. Não, faz sentido, faz sentido porque o pricing tem as avaliações de crédito também, risco e tá tudo atralado no pricing, né?
	E aí tá, mesmo que a gente tenha o processo de undoing aí, por exemplo, só vou atualizar o que está em undoing, o que está em dano eu não atualizo. A cada evento de person, edição, eu vou ter que escutar isso em luam application. Para cada id, eu vou ter que bater no banco de dados da luam application.
	Procurar uma lua application diferente daquela peça ou para fazer o update e verificar se a proposta ainda está ativa ou inativa. Só que PESO recebe uma volumetria altíssima de dupidez, muito mais do que a quantidade de solicitações na LAB.
	Então, vocês vão ter que escutar, em um aplicativo, uma volumetria muito alta e bater um banco de dados praticamente todas as vezes. para descobrir se vocês têm que fazer o update. Então, assim, esse que é o ponto complexo aqui de fazer o update automático. Por isso que eu estava imaginando, olha, toda vez que a gente avançar no step, eu garanto que a proposta avançou com a...
	com o aparelho atualizado.
	É mais fácil, eu avancei no processo, eu bato um parcel, vejo qual que é a versão e simplesmente faço a atualização, é sempre pontual.
	É, eu tinha desenhado aqui o fluxo de fazer o consumo do evento Person Persisted, mas é o que você falou, aqui vai ter porrada e vai ter bastante consulta. E não só isso, né? O evento tanto veio quanto veio doido.
	Bom, é assim, eu tô vendo que a gente vai precisar fazer isso assim, é, vai ter a edição de proposta e a operações assistidas que em algum momento a gente vai precisar editar dados da pessoa. Para essa entrega que está logo nesse quarter, você acha que a gente estressa um pouco mais de usar v2 nesse cenário de...
	e atualizando nos steps ou a gente continua na v1 e pensa num merge de dados no avanço dos steps?
	e ter os dados de pérsico sendo editados.
	está em outro lugar do sistema e pode ter algum side effect, mas eu acho que talvez valha a pena a gente esperar existir o side effect. do problema e depois pensar em uma solução. Ponto de Atenção. B2B.
	B2B, o cliente que vendia ali do fórum, tá tudo bem, tá? Só que... Eu vou ter cenários que é onde os datos... Talvez o B2B de auto-acting não, tá? Tem que dar uma... fazer um double check, mas no caso de alto fim, o lojista que manda o endereço, o nome, todas as informações do cliente.
	E aí em alto fim a gente vai ter que trabalhar com o VIM, porque em todo fluxo eu não tenho um cliente... autenticado. Eu não sei quem é o cliente na ponta. Eu só vou descobrir quem é o cliente na estrutura do quadrado.
	Quer dizer, eu sei o CPF da pessoa, mas eu não sei se a pessoa que ela aponta realmente é o Renato.
	Obrigado. Obrigado.
	Sim, a outra é que parece funcionar, tá? Mas é...
	Só pra pensar nesses pontos. Boa. Na auto-fita. É, fiz um levantamento hoje da jornada de auto-act, o que que a gente atualiza de dados, né, no imperson? Mas basicamente é na criação de Person, no Creator Update, quando a gente passa ali do LitForm, né?
	E na política a gente, não, não tem score, a gente atualiza se a pessoa é exposta e a cidade de nascimento, isso sim. que são outros putos da política hoje.
	Porque assim, eu não consigo fazer a escrita na V2 em background. Eu sempre preciso de amação do cliente e, cara, ele vai ter que clicar no botão, ele vai ter que avançar numa tela. para fazer qualquer edição de dados, ou o consultor manualmente fazendo a edição de dados. Agora, um processo de background, um work, é...
	Ele vai estar restrito.
	Boa, eu vou consolidar essas informações e trazer alguns planos pra gente, a gente tenta discutir na segunda com todo mundo, acho que o Marcelinho tá de volta também.
	É, mas eu tô vendo que, cara, pode ser que tenha um que vá na V1, outro na V2 e a gente sempre tenha...
	Ambos os fluxos, né? Assim...
	os dois dados ali via assíncrono, se for v1 eu vou persistir, se for v2 eu vou fazer o que?
	Assim, nada impede também de a gente chegar, também existe uma possibilidade que é de a gente colocar qual que é o serviço, a chave de autodificação impresso que tem autorização para fazer um bypass. Não vou descansar, tá?
	Bom, é que nem benefícios, por exemplo.
	É só o back-end que atualiza na V2. É isso? sessão lá para fazer a atualização em background. No caso de consignado, ele ainda chega com um toque eloquente, porque a gente faz propagação do contexto.
	Mas acho que tem cenários ainda que ele faz no back-end, algum resultado de política se não me engano.
	Acho que ainda tá ligado isso, tá?
	Eu lembro que acho que quando a gente bate na data prévia, como é back-end, eventos, a gente recebe o incômedo do cliente ali, dados adicionais.
	O que não faz nenhum sentido a gente ter isso aqui. Por que foi colaterado esse long service e service?
	Surpresa!
	Eu vou dar uma olhada no back-end de benefícios também, pra ver se tem alguma coisa, mas pelo que eu me recordo, quando eu tava lá, não existia.
	Tá, entendi, tem essa... É, considera todas as cenárias aí que eu comentei, tá?
	Rolando? B2B? Home também?
	É, homem... eu não pensarei em homem agora, tá? Pensei nessa em alto, né? Homem a gente vai ter que estudar com calma.
	Tá, mas é um problema complexo aí de resolver. Sim.
	Beleza.
	Ah, e a gente tem a mesma coisa pra ácia aqui, tá? Não esquece disso.
	A mesma coisa para Assets, tem que atualizar o One Application com a alteração de Assets, é isso?
	E o Pricing está caminhando para isso também. O Pricing? Não, por conta da data de expiração.
	Ele tem um ID diferente para cada pressa, né? Tá bom. Pressa não. Fechou.
	Valeu!
	Não, acho que é esse cara, mas assim, vamos estudar, dá pra ver a gente estudar a V2, tá? Talvez seja mais fácil pra gente resolver, porque eu acho que a V1, cara, vai dar bastante problema no back-office, eu acho.
	Porque eu vou ter edição em um monte de local diferente. E não vai ficar transparente, né? Assim, depende de... Então é automático. depende de onde fizeram por fazer dentro da operações assistidas na como está hoje não vai ser propagado pra para a visão de person do back office, porque lá é V2. É isso, a visão de person do back office é 100% V2. Se eu clicar lá no link...
	Boa. Eu leso, desculpa, os dados que estão na peça, né? Sim, sim. Sim. Fechou.
	O próximo é o processo de background, talvez a gente precise abrir mais exceções de escrita. A gente coloca algumas fontes que são confiáveis.
	Talvez a gente pense até em aumentar a granularidade das permissões do tipo, cara, esse processo de background aqui, com essa aqui, ele pode atualizar, é...
	Porque aí a gente consegue abrir essas exceções com um pouco mais de segurança.
	Bom, fecham.
	Valeu. Falou.
</content>
</page>
# ð Anotações  

 27 de mai. de 2025

## Fornecedores de Segurança (App, Sec, Trust)

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor Sales Teixeira](mailto:igor.teixeira@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Diogo Nunes](mailto:diogo.nunes@creditas.com) [Henrique Luiz De Carvalho Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Zangali](mailto:guilherme.zangali@creditas.com.br) [Bruna Iosimura](mailto:bruna.iosimura@creditas.com.br) [~~Vitor Ribeiro~~](mailto:vitor.ribeiro@creditas.com.br) [~~Bruno Rocha~~](mailto:bruno.rocha@creditas.com.br)

Anexos [Fornecedores de Segurança (App, Sec, Trust)](https://www.google.com/calendar/event?eid=M291a2d1cGI5Z21naHJ1MGNnZTlzZm85b2UgcGVkcm8uY29ycmVpYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.dc0fkgo0n67) 

  

### Resumo

Pedro Correia iniciou a discussão sobre a visão geral dos fornecedores para evitar a duplicação de dados, exemplificando com a ineficiência da geolocalização de diferentes fontes. Igor Sales Teixeira apresentou o plano de avaliação de três fornecedores (Lexus, Transunion e Shield) para device ID, com foco em resiliência, precisão, parâmetros de risco, geolocalização e score, além da funcionalidade de blocklist, com a colaboração de Renato Zannon na documentação. Os participantes discutiram os casos de uso da ferramenta, a importância da implementação global e as dependências com o app, incluindo a priorização no SDK e a gestão do projeto, com Pedro Correia levantando a questão da responsabilidade pela gestão dos scores e dados.

### Detalhes

  - **Discussão sobre Fornecedores** Pedro Correia iniciou a reunião para alinhar a equipe sobre a visão geral dos fornecedores, com o objetivo principal de evitar a duplicação de dados consumidos de diferentes fontes ([00:00:00](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.yicc7i4qkvv2)). Ele usou o exemplo de geolocalização para ilustrar a ineficiência de custos e dados causada por fornecedores distintos ([00:01:28](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.ka5kw0jer351)).
  - **Avaliação de Fornecedores de Trust** Igor Sales Teixeira compartilhou o plano de avaliar três empresas (Lexus, Transunion e Shield) para a solução de device ID, mencionando que um documento com os principais pontos de avaliação seria compartilhado em breve ([00:01:28](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.ka5kw0jer351)). Os principais fatores a serem avaliados na prova de conceito (POC) incluem a resiliência e a precisão no agrupamento de devices, além da correção na identificação de usuários com múltiplos devices ([00:02:43](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.icqiadzdt0hf)). Também serão avaliados parâmetros de risco (VPN, emuladores, etc.), geolocalização e o score de device ID fornecido por cada empresa ([00:03:52](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.4qaz1blfdbsz)). A funcionalidade de blocklist também será considerada ([00:06:19](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.y05mutawzn0c)).
  - **Casos de Uso e Implementação da Ferramenta** Pedro Correia questionou sobre os possíveis usos das ferramentas de device ID. Igor Sales Teixeira mencionou geolocalização para recuperação de veículos, blocklist para prevenção de fraude e redução geral de fraudes ([00:06:19](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.y05mutawzn0c)). Renato Zannon perguntou sobre a inserção da ferramenta no fluxo dos produtos, enfatizando a importância de uma implementação global em vez de pontual como ocorrido no passado. Igor Sales Teixeira concordou, defendendo a implementação no início do fluxo do usuário (criação de conta ou login) e a coleta contínua de dados ([00:07:39](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.j89ogf2sqvzs)). Bruna Iosimura complementou a ideia de uso generalista para todas as BU's, visando volume e custo-benefício ([00:08:55](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.98xbitfwsti)). Pedro Correia ressaltou que as políticas internas também utilizarão as características dos fornecedores ([00:10:00](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.jxykegxccu1k)).
  - **Integração e Dependências com o App** Guilherme Zangali alertou para a necessidade de priorizar a implementação nos aplicativos (SDK) para os planos de Q3/C4, para evitar problemas futuros ([00:11:04](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.fy5w8a45b6j5)). Ele também mencionou a importância de considerar outros temas de app, como documentoscopia, em conjunto. Renato Zannon adicionou a importância de testar a compatibilidade do SDK do fornecedor com a tecnologia utilizada ([00:12:13](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.s93a0vgzt2vb)). Guilherme Zangali levantou a preocupação com o overlap e possíveis conflitos com as ferramentas de proteção de aplicativos (Mobect), especialmente em relação à coleta de informações de device nas políticas da Apple e Google ([00:13:21](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.uxu0v7v4xlvy)). Igor Sales Teixeira informou que as POCs geralmente são integradas, permitindo identificar esses problemas antecipadamente ([00:14:28](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.aii5hco1zium)).
  - **Gestão do Projeto e Propagação de Informações** Guilherme Zangali sugeriu tratar a implementação do device ID como um projeto com um time responsável e times interessados, citando exemplos de uso em marketing e prevenção de fraude na instalação ([00:16:58](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.24qd6uc6c6u9)). Aurelio Saraiva questionou como o projeto de device ID se integraria com a coleta e propagação do score de sessão de forma automática e global para todas as aplicações, evitando manipulações ([00:18:12](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.y4r6c6akifxx)). Renato Zannon concordou com a importância da propagação segura, mas considerou isso uma questão de arquitetura interna ([00:19:34](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.rf3fongh7wi9)). Pedro Correia levantou a questão da responsabilidade de qual estrutura (Trust, SEC, PSEC, EP) para a gestão dos scores e dados dos fornecedores, buscando evitar problemas de governança ([00:21:50](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.n0uoy660oz2a)).
  - **Próximos Passos e Documentação** Pedro Correia propôs como próximos passos a criação de um documento detalhando os pontos discutidos, com Igor Sales Teixeira liderando a elaboração e a colaboração de Renato Zannon (SEC). O objetivo é dar visibilidade aos casos de uso, responsabilidades e dependências entre os times (Trust, App, SEC) ([00:24:18](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.dvlx6no1x4hh)). Guilherme Zangali reforçou a necessidade de identificar as dependências de curtíssimo prazo para Q3/Q4 ([00:25:34](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.6gaxxq42izpi)). Bruna Iosimura informou que o time de Trust Risco já possui uma página com os pontos de teste e especificações dos fornecedores ([00:26:44](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.xbnh5kb842y)). Ficou decidido que o documento será compartilhado para análise e, se necessário, uma nova conversa será agendada ([00:27:43](https://docs.google.com/document/d/1zcxuF6CPJgBJOpvKSUyj8mm-1aJ8WQjyPW6cDjsAokc/edit?ouid=108913238464406425154#heading=h.pn9rques34qi)). Pedro Correia encerrou a reunião, mencionando que um resumo seria compartilhado no canal de alinhamentos .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=nuLSl9I3CF2FNi_VkmTVDxIQOAIIigIgABgFCA)

# ð Transcrição  

 27 de mai. de 2025

## Fornecedores de Segurança (App, Sec, Trust) - Transcrição

### 00:00:00

   
**Bruna Iosimura:** Так.  
**Pedro Correia:** Eh, bom, eu acho que somos nós. Tem, ah, o Aurélio também talvez venha, tava comigo numa outra conversa. Eh, pessoal, acho que tá claro para todo mundo aqui quais são os pontos, mas eu queria reforçar a necessidade e bom que tem pessoas de todas as estruturas aqui que que em teoria deveriam participar. Zanon, que Zanon, vou te colocar de SEC aqui, tá? Eh, nesse teu papel, belê. Se bem que tem um monte de papéis aqui dentro. Eh, o Guid e Bruno, Igor e o Henrique de de Trust, tá? Então assim, o o objetivo aqui é pra gente falar sobre, até coloquei de segurança, mas é uma visão mais geral sobre fornecedores que a gente tem tá discutindo.  
**Bruna Iosimura:** Да.  
**Pedro Correia:** E mais uma vez, o meu objetivo é a gente nos alinhar, nós nos alinharmos para que a gente possa evitar esse essa disputa ou até futuramente, no o meu receio aqui é evitar que a gente esteja consumindo dado os mesmos dados em fornecedores diferentes. Então, putz, o fornecedor de app, sei lá, a gente utiliza e ID de, sei lá, é um IP, alguma coisa assim. E daí o fornecedor disse que a gente utiliza um outro tipo de IP.  
   
 

### 00:01:28

   
**Pedro Correia:** Falei IP, mas falar de geolocalização que eu acho que é melhor, é um exemplo um pouco mais palpável aqui. E o fornecedor de trust utiliza outra um outro tipo de alocalização e faz com que a gente tenha uma ineficiência tanto de custo e também com relação a dados, tá? Então, meu objetivo aqui é só a gente tentar sair alinhados de beleza, tudo bem cada um seguir com o seu objetivo, eh, para que a gente possa também utilizar isso em outros momentos, principalmente aqueles cortes de de sessão que a gente tava falando ontem. Belê?  
**Bruna Iosimura:** Boa.  
**Pedro Correia:** Eh, eu tava conversando com o Igor um pouco antes da gente entrar e o Igor já Igor, você consegue compartilhar o que que a gente tá pensando em trust?  
**Igor Sales Teixeira:** Boa. A gente ainda não chegou a definir de fato com a Bruna, mas eu vou falar aqui por vou falar aqui mais ou menos por padrão o que que geralmente é analisado quando a gente vai contratar de fato a empresa device, né? Porque tem 1 milhão de de oportunidades aí em relação a device, né? Mas a gente tá separando algumas e a gente deve compartilhar em breve um documento com as principais  
**Bruna Iosimura:** M.  
**Igor Sales Teixeira:** pontos que a gente vai avaliar, né? Mas por padrão, geralmente a gente tá vai entrar com três empresas, que é a Lexus, a Transunion e a Shield.  
   
 

### 00:02:43

   
**Igor Sales Teixeira:** Aí Bruna, você me comprimenta se eu esqueci alguma coisa. Foram a três que a gente selecionou ali num papo prévio ali em relação à solução, em relação a preço também, um pouco de de mercado, de nome de mercado também. a gente entendeu que eram os três que faziam mais sentido ali aqui pra gente, né? E dentro dessa dessa dessa poc, né, a gente quer avaliar dois fatores principais além dos parâmetros, tá? O primeiro fator é quanto esse device ele é ele é resiliente, o quanto ele ele tem a precisão no agrupamento, tá? Porque isso, né? A gente tem device hoje no mercado que você tem 100 contas já tr lado meio de device, mas quando a gente olha não necessariamente essas 100 contas são do mesmo usuário. Então é muito importante que esse agrupamento ele esteja correto até pra gente utilizar ali em, sei lá, possivelmente regras de blocklist para não tá penalizando em nenhum idô. E um segundo fator que geralmente a gente analisa também é em relação à revocação, eh, o quanto dos usuários nesse device ID a empresa tá agrupando corretamente no sentido de, por exemplo, o Pedro ele tem 30 contas, tá? Mas 10 contas estão num device, 10 contas estão em outro device, 10 contas estão em outro device, mas teoricamente é o mesmo device.  
   
 

### 00:03:52

   
**Igor Sales Teixeira:** Então essa empresa deveria ter agrupado no mesmo device ID, dado que a gente viu ali que é o mesmo usuário, o mesmo aparelho, tem tudo igual, mas por algum motivo a falha técnica eles agruparam um device divergente. Então, esses dois parâmetros principais que a gente vai avaliar na po para poder entender como é que tá ali a questão da da robustez da solução e se ela tá entregando o que ela promete que que é o de fato o agrupamento por divide. Essa é a avaliação primária que a gente faz, tá? Eh, uma vez que a gente validea, entende que isso faz sentido, entende que que tá correta a solução, a gente vai para outros parâmetros mais específicos, tá? É basicamente são aqueles parantes mais aberto de redor, é VPN, eh se o usuário ali ele tá usando Gulador, Jil Breaker, T, todos aquele diversos falando de bote. Então eles têm geralmente ação de empresas tem todas essas fichas para poder indicar se estão usando de algum até questão de aplicativo falso também, se eles estão usando alguma desses desses dessas fichas, né, se eles estão tentando burlar algumas algum tipo de regra nossa com com esse comportamento, né? Aí, teoricamente na segunda fase seriam esses parâmetros que são um pouco mais específicos, né? Eh, e tem um terceiro momento também, na verdade são quatro, tem um terceiro momento também que a gente vai avaliar também em relação à à geolocalização.  
   
 

### 00:05:10

   
**Igor Sales Teixeira:** Eh, pelo que a gente viu lá com a maioria das empresas entregam a grandeidade de apartamento, então você consegue saber eh exatamente onde a pessoa tá, rua, tudo direitinho. Eh, tem algumas empresas que não fornecem, mas essas que a gente conversou afirmam que fornece. Então, a gente vai testar também para saber se tá correto. E um quarto momento que a gente testa, que geralmente é um é um teste um pouco mais demorado, que é o score em si. Todas essas três oferecem o score de dividid, onde eh esse score é composto por diversos parâmetros internos. Por exemplo, Alexis tem mais de 2000 parâmetros ali que eles compõem um score de risco do device ID, que também pega informações de globais, né, de mercado, né? Então, se eu tenho um device ID hoje que tá tá flodando, para dar um exemplo, tá? Não sei se tá Mercado Livre, por exemplo, se esse vai tá mapeado lá como risco, ele tá validado como device de risco, essa informação também vai vir pra gente eh através de ali, ela também compor o score, né? E esse score ele é treinado, né? Ele tem ele não chega já funcionando 100%, obviamente. Ele tem um um período ali que provavelmente a gente vai precisar enviar um callback com uma resposta ali para eles para poder dar uma calibrada.  
   
 

### 00:06:19

   
**Igor Sales Teixeira:** Mas pela experiência que eu tenho, geralmente esses score funcionam bem ali pra camada de entrada, né? Eh, e uma outra funcionalidade também que que a gente com certeza vai usar, principalmente em frudadores que a gente já conhece aqui dentro, que é a de blocklist, né, da gente tá bloqueando ali alguns de que a gente já entende com grau de risco alto. Então, basicamente esses são os ciclos que a gente deve passar pela POC até chegar num consenso entre as três empresas e os três vai se diir pra gente poder entender qual que a gente vai seguir. Eh, esse processo deve  
**Pedro Correia:** Ô, Igor,  
**Igor Sales Teixeira:** ao longo de Q3.  
**Pedro Correia:** ô, Igor, só, só um pedido. Qual qual que quais são os usos que que a gente pretende ter com esse, essas ferramentas?  
**Igor Sales Teixeira:** Então, a gente tem algum alguns assim, não tem nada batido em martelo, mas a gente tem algumas oportunidades com geolocalização, principalmente autoe ali na parte de recuperação de veículo. Tem Block Elite também, que é basicamente uma solução ali que é um custo muito muito baixo e atende bem para progressão a fraude. Os próprios parâmetros também, basicamente de forma bem global assim, redução de fraude é onde a gente quer atacar que é o principal objetivo ali da fit, muito em conjunto ali com o time do Vitinho, né, que provavelmente vai ser o time que vai criar e manipular essas regras, né?  
   
 

### 00:07:39

   
**Igor Sales Teixeira:** Fala aí.  
**Renato Zannon:** Pô, eu eu ia perguntar sobre até para entender o escopo, como é que vocês imaginam a inserção dessa ferramenta escolhida no fluxo dos produtos? se algo que vai ser priorizado em determinados produtos ou se algo já eh, enfim, se se algo já pensado para ser global, enfim,  
**Igor Sales Teixeira:** Então,  
**Renato Zannon:** só para contextualizar, a gente teve alguns casos do passado de ferramentas, por exemplo, a própria Alexis Next a gente já teve, eh, em que a gente aplicou, mas aplicou muito pontualmente. Então, por exemplo, ah, aplica na PQ de auto e aí somente ali. E aí a gente acaba perdendo boa  
**Igor Sales Teixeira:** Sim,  
**Renato Zannon:** parte da usabilidade da ferramenta por causa disso.  
**Igor Sales Teixeira:** é, eu concordo 100%. Eu fiquei sabendo desse teste também, pelo que eu peguei com o pessoal, existiam alguns erros ali nesse teste, principalmente o local onde ele foi injetado. Eh, como device dia é uma solução muito barata, eh, faz muito sentido a gente colocar no momento eh momento mais inicial possível ali do usuário, seja na criação de conta ou no login. Geralmente assim, a gente consegue pegar basicamente todo mundo e consegue ter todas as variáveis ali possíveis já no momento de entrada até para poder cortar esse usuário futuramente ali no no primeiro momento ali, caso a gente entenda que ele é um usuário de muito muito risco assim, né?  
   
 

### 00:08:55

   
**Igor Sales Teixeira:** Mas a ideia ela ser uma solução global que atenda ali no fluxo de login e pegue dali pra frente todas as informações, entendeu? É uma JavaScript no fluxo web é muito simples de implementar. Eh, ele basicamente ele vai se arrastando ali conforme o usuário vai navegando, né? Então se ele vai, ele clica no login, a gente vai ter parâmetros. Supondo que ele faça uma simulação ali, o JavaScript ele acompanha o usuário, ele consegue tirar os dados ali. Então cada strong action que o usuário fazer dentro da plataforma, a gente vai ter esses dados ali capturados no momento que ele fizer esse strong action, né? É basicamente os pontos de clique ali, ponto chave ali de ação, né? Fala aí, Bruno.  
**Bruna Iosimura:** para complementar. Eh, tem esse ponto, né, que eu também fiquei sabendo de algumas coisas que foram implementadas, por exemplo, há um fornecedor caro que usou só para uma coisa, né, outro que a gente não entendeu tão bem antes de implementar. Até para vocês saberem, né, a ideia é que algumas coisas aconteçam na de forma eh mais generalista, por isso tava falando do anon, né, porque eu gostei muito da ideia, porque a ideia é essa da gente é usar para todas as bius e aí esse movimento do da solução device tem que entrar para todas, até por conta de volume, custo também não faz sentido a gente colocar só na autoe ou momentos separados.  
   
 

### 00:10:00

   
**Bruna Iosimura:** Então agora autoex aí três meses autofim. Então o ideal é que seja de uma forma conjunta que vale a pena também e que faça sentido para todas as biusas. Por isso tem que ter uma coisa, por exemplo, ah, em eh em questão de da gente descendo, né? Então igual o S falou, de uma forma geral vai bater isso aqui no começo. Para autofim, faz sentido bater isso mais três coisas para auto tem que entrar para todas, né? Esse é o o sentido assim do que Risco tá fazendo também de usar tudo a mesma coisa, sabe?  
**Igor Sales Teixeira:** Fala aí, Zagar.  
**Pedro Correia:** Aí também aí só um ponto aí eh não sei se ficou claro também dentro da das políticas também vão ser utilizados  
**Renato Zannon:** Ora  
**Pedro Correia:** alguns dessas características desses desses forneenciadores, tá? Não sei se tinha  
**Bruna Iosimura:** Bom,  
**Pedro Correia:** ficado claro para você ou não.  
**Igor Sales Teixeira:** Eh, desculpa, Zangar, só vou te atravessar um minutinho, eu vou complementar o Pedro. Eh, e basicamente assim, o essas fatar num num momento mais ali próximo do login ali para até para ter todas as informações para começar a rastrear o usuário desde que ele tem o primeiro contato com a gente, né?  
   
 

### 00:11:04

   
**Igor Sales Teixeira:** E até para poder, por exemplo, já vi gente usando informações de vai di até para poder fazer campanha de marketing, por exemplo, para poder não enviar coisas para um frodador. Então tem um milhão de funcionalidades ali que a gente consegue usar com onde vai sair de, né, que que atenderia não só pra parte de fraude, mas também com para outras áreas da empresa também, né? enfim, eh, um usuário que ele tem um device ed todo checado, todo validado, a gente pode futuramente eh não pedir uma biometria para ele. Se a gente vê que o o usuário que tá logando ali, ele tem o mesmo device ID de login que tá lá na na na etapa de desembolso, a gente tem certeza que meio de usuário, por que colocar mais frição para esse cara se a gente já validou ele, entendeu? Então tem um mundo de coisa aí que a gente vai estruturar para poder entender como que a gente vai usando, né? Fala  
**Guilherme Zangali:** alguns pontos aqui. Eh, acho que a para fins de backlog planejamento, se vocês forem para essa visão de implementação desses fornecedores em Q3, C4, a gente provavelmente tenha que priorizar também aqui em app, eh, para fins de SDK, tá? Aí isso é bem importante, que senão se a gente não considerar agora, vai lá depois.  
   
 

### 00:12:13

   
**Guilherme Zangali:** Eh, acho que esse é um aí é um pedido tanto pro Igor quanto pro pro Pedro pra gente se alinhar depois. Acho que não só de trust, mas se tiver algum outro tema de app, como por exemplo documentoscopia, etc. A gente for fazer isso como camada, a gente precisa prever no applementação do SDK, etc. Tá?  
**Igor Sales Teixeira:** É ótimo ponto, Zangal. Inclusive, eh, complementando, geralmente a implementação de SDK no app, ela é um pouco mais complexa, principalmente quando é de localização. Então, não é tão simples quanto na web. Então, quanto a gente conseguir,  
**Guilherme Zangali:** Isso, por isso mesmo. M.  
**Igor Sales Teixeira:** Sim, enquanto a gente conseguir antecipar, já se programar, poder separar ro, eh, vai ser ótimo mesmo.  
**Renato Zannon:** Eh, eu adicionaria não só considerar esforço da implementação em si do SDK, mas como teste do STK do oferecedor. para que a gente não caia numa situação de contratamos serviço, tal, agora é só implementar e a gente tenta implementar e ter alguma incompatibilidade ou algum problema. Então  
**Igor Sales Teixeira:** Sim.  
**Renato Zannon:** acho que como parte da POC a gente precisa considerar um esforço aí do time do também para para que é compatível com a tecnologia  
   
 

### 00:13:21

   
**Guilherme Zangali:** A gente fez com  
**Renato Zannon:** que  
**Guilherme Zangali:** a  
**Renato Zannon:** a gente  
**Guilherme Zangali:** Braz,  
**Renato Zannon:** usa.  
**Guilherme Zangali:** por exemplo, com Serasa na Q1 e tal.  
**Renato Zannon:** Exato. Exato. E e particularmente me preocupa aqui o overlap com com as ferramentas de Mobect, tá? Porque eh a tendência não só de a gente ter um overlap a nível de estamos pagando duas vezes pela mesma coisa, eh mas o que a gente tá considerando em mobsc são ferramentas de proteção do app muitas vezes podem conflitar diretamente com um SDK tá tentando extrair mais informação, como esses esses SDKs de prevenção fraud muitas vezes fazem, tá? Então,  
**Guilherme Zangali:** Eh  
**Renato Zannon:** eh, por exemplo, essa esse cômputo do de um device, você tá levando, tentando extrair às vezes implicitamente, às vezes até a revelia do que a Apple ou a Google querem, informações do device para conseguir fazer um fingerprint, que é algo que eles ativamente não querem que a gente possa fazer. Eh, e a gente pode ter o a nossa proteção do app lutando contra isso. Então, é importante a gente tentar testar o o pacote como um todo, sabe, para não ter surpresas.  
**Guilherme Zangali:** até  
**Igor Sales Teixeira:** Sì.  
**Guilherme Zangali:** tá até expandir nesse ponto.  
   
 

### 00:14:28

   
**Guilherme Zangali:** Esse é um ponto que vai comentar também. A gente precisa fazer disso um projeto próximo, porque a gente tem enfrentado eh complexidades na gestão com a Apple. Ah, a gente reprovado reviews que a gente depois tem que trabalhar em melhorias aqui do nosso lado, eh, até pra gente não incorrer no risco de cair em alguma política, como a gente já caiu de reprovações de Apple e Google. Ah, mas a gente desenhar certinho num prisma, tanto para não conflitar com as camadas que a gente tem feito aqui no app, que acho que aí o Diogo vai estar mais à frente junto com os anão de dar com texto para não conflitar, mas também com as últimas atualizações das políticas das stories. por exemplo, coletar esse tipo de device na Apple tá sendo super chato e a gente vai ter que pensar como fazer isso sem correr risco pra gente tomar reprovação e tal, eh, que seria o pior cenário pra gente.  
**Igor Sales Teixeira:** Eh, são alguns pontos pra gente se atentar que é baseado no que vocês falaram. O, inclusive a POC, geralmente essas poques que a gente faz com essas empresas, elas são poques integradas, tá? Então, já no momento de POC, a gente já vai precisar da integração no EP.  
   
 

### 00:15:41

   
**Igor Sales Teixeira:** Então, a gente já vai conseguir inclusive ver esses tipos de problemas se podem acontecer, não, já em momento de poque antes da contratação. Eh, então a gente pode usar poc inclusive para poder investigar, enfim, compatibilidade ou algum problema que a gente possa ter, né? E cara, sendo bem sincero, eh, eu já fiz a implementação de mais de 10 dias ao longo da da minha carreira aqui de de prevenção de fraude e eu nunca peguei um bloqueio da Apple, tá? Então, geralmente é é bem tranquilo em relação a isso. Existe alguma dificuldade ali na implementação, principalmente na geolocalização, mas em relação a Applea, eu nunca tive problema, foi sempre muito tranquilo. Mas concordo 100% em relação a transformar isso num projeto, porque eh não só paraa fraude, como eu falei, isso é importante para diversas áreas. Então, é interessante estar todo mundo envolvido para poder entender o que que cada um vai poder absorver ali e vai poder usar do que vai sair de, né? Porque são muitas fichas e eu duvido muito que a área de prevenção, a fraude vai conseguir lidar com todas ali, principalmente numa de análise. É muita oportunidade. Então, quanto mais a gente conseguir extrair o máximo da solução, melhor.  
**Guilherme Zangali:** Até porque a gente começou a discutir esse tema de Vai dia, já saíram várias ideias de tanto em questão de acompanhar, por exemplo, clientes em autoatraso poderia ser um caminho.  
   
 

### 00:16:58

   
**Guilherme Zangali:** Tem diversos interesses aqui que acho que trazendo como um projeto eh acho que fica mais fácil de gerenciar. Aí a gente precisa definir quem que seria que o time dono disso e os times interessados nesse uso. Por exemplo, um dos fornecedores que a gente tá avaliando e também fora do conceito de epdome pacífico, etc. É um que a gente tem na ISF Flyer. Basicamente tem um pedaço desse jogo todo de device ed que é fraude na instalação. Eh, quando a gente compra muita mídia, a gente acaba pegando muito draft aí de players de mercado que vão fraudando instalações para ganhar cliqus ou esse tipo de coisa. A gente tem recebido vários alertas da ferramenta. Dá para pegar isso mais pra frente, tipo barrar isso num outro SDK? Dá, mas eu já paguei por aquela instalação. Então, necessariamente não é uma questão de se a gente barra a conta ou não, ou se a gente bar que elevar isso ou não, mas se a gente paga pro parceiro que tá trazendo aquela instalação fraudulenta aquele custo de marketing. Que aí nesse caso talvez essa conta feche porque eu deixo de gastar X.000 no mês de instalações fraudulentas que eu pagaria a comissão para aquele parceiro e bloqueio elas no curso de marketing.  
   
 

### 00:18:12

   
**Guilherme Zangali:** Então ele é um pedaço dessa equação aqui que a gente tá considerando, até porque a gente vai mais que dobrar os próximos seis meses investimentos nessa frente que tem trazido essas também essas instalações eh ali no long tail de de aquisição. Acho que juntar todos esses prismas em perspectiva de segurança, perspectiva de trust, em perspectiva de marketing, baseado no device. Eh, por isso que para mim faz sentido definir algum time disso, eh, que vai cuidar de dessa gestão cross aqui com todo mundo e também das definições técnicas, etc., com os times, porque tem vários interesses envolvidos aqui nas áreas.  
**Aurelio Saraiva:** Eh, eu ia  
**Igor Sales Teixeira:** Ja.  
**Aurelio Saraiva:** perguntar sobre eh tipo eh como é que a gente casaria eh por exemplo esse projeto aí, né, de deviceedir, né, com o a coleta de de informações ali como com o score de sessão, né, que a gente vem falando ali, né, por, né, eh, eu acho que essa essa informação ela é importante a gente propagar de forma automática, né, de forma global para todas as aplicações, né, eh, Porque assim, a gente tem muitas aplicações, tá, que fariam o uso dessas informações de qual que é o status do device da pessoa, mas não necessariamente ela aponta para receber essa informação, sabe?  
   
 

### 00:19:34

   
**Aurelio Saraiva:** Por exemplo, a gente tem o caso de de perso, que é um caso que a gente tem ali, sabe? Eh, eu não posso depender, né, que alguém lá em mob gerou o device e mande para outra aplicação, que a outra aplicação mande para outra aplicação, que aí então chega lá em Personal, que aí agora pode consultar, ou seja, eu tenho um ponto de falha no caminho aí onde eu posso manipular essa informação e eh passar informação eh de um usuário, mas na verdade era de outro, por exemplo, né? Eu tenho pontos de manipulações aí muito fácil, muito frágeis, né? Então, eh, pensar que a gente tem que viver uma forma de coletar isso, né, e propagar isso de forma automática, né, pelo menos a identificação com score, né, para que então os serviços consigam consumir isso, né, de forma segura. Ou seja, eu sei que aquela informação é autêntica e foi feita naquela autenticação ali, né, e não foi manipulada no caminho, né?  
**Igor Sales Teixeira:** Pode falar.  
**Renato Zannon:** Posso só reagir, Aurélio, rapidinho. Eh, eu concordo, Aurélio, mas eu vejo que isso é mais uma questão de arquitetura interna nossa do que uma limitação em qual que é a fonte da informação.  
   
 

### 00:20:42

   
**Renato Zannon:** Então, eh, a gente vai ter necessariamente pontos, aplicações que vão estar acopladas a um determinado fornecedor. Então, por exemplo, no caso de um fornecedor desses, eu não vejo eh como viável a gente não acoplar o e a esse fornecedor,  
**Aurelio Saraiva:** Угу.  
**Renato Zannon:** por exemplo, colocaria o STK do fornecedor lá dentro, colocaria talvez algum serviço backend que vai ficar responsável por centralizar a comunicação, trust, talvez. Eh, mas o resto da infraestrutura, a gente consegue construir uma arquitetura que eh tanto desacopa do fornecedor quanto transmite essa informação de forma segura. E eu acho que eu eu concordo com você que isso é essencial pra gente pensar nesse projeto como um todo, para não ficar algo muito solto, porque senão vira só mais um númerinho que fica passando de payload em payload e aí limita inclusive a efetividade disso, né? Então tem que pensar não só  
**Igor Sales Teixeira:** Oh.  
**Renato Zannon:** eh como que a gente coloca o fornecedor no ar, mas como que a gente vai fazer o enforcement nos lugares que a gente quer fazer esse enforcement.  
**Aurelio Saraiva:** Não. Sim, eu concordo que  
**Pedro Correia:** Eu  
**Aurelio Saraiva:** aí é entre o ponto, né? A gente tem que propagar isso de forma segura, né?  
   
 

### 00:21:50

   
**Aurelio Saraiva:** E assim, se eu tiver que passar isso pelo upload, né? Eh, é aquele ponto, né? É, é manipulável. Tudo que eu passo via pelo eu posso manipular internamente do jeito que eu quiser, né?  
**Pedro Correia:** eu concordo com vocês, mas eu também colocaria, adicionaria um ponto assim, mais uma camada. Seria a responsabilidade de qual estrutura? O que eu quero dizer com isso? Pô, será que essa responsabilidade deveria ficar com o time de trust de fazer gestão de scores, fazer gestão ou a disponibilização desses dados ou de verificar com um time de SEC ou com time de PSEC? Eu acho que a gente poderia colocar também um talvez uma pimenta nessa resposta aqui ou na pergunta, porque eu acho que vale. Ou será que o fornecedor X tem que ser responsável por por pelo time, tem que ser da responsabilidade do time de trust? outro lá que o Gu comentou, será que tem quear a responsabilidade do time de de EP? E também acaba gerando um uma problema de governança, né? Cada um dos eh cada um dos fornecedores está sendo responsável por uma das estruturas e no final do dia, quando a gente vai consolidar esses dados, está tudo espalhado. Então, acho que também deveria pensar nisso daqui.  
   
 

### 00:23:01

   
**Pedro Correia:** Eh, ô, Igor, quer comentar aí? Eu queria só definir um um próximos passos aqui, cara.  
**Igor Sales Teixeira:** Cara, só quero para comentar uma coisa baseada no que você falou, é bem importante essa definição porque eu vejo muito mais o o tanto os cordão quanto são, não, tanto o scord de quanto a própria ficha de e além das outras fichas que ele que ele tem compondo esses cortes são, entendeu? Servindo como fat ali mesmo para poder incrementar e melhorar o score, até porque a fit vai ser é uma fit bem robusta, ela é bem barata e ela é bem eficiente, né? Então acho que é bem interessante a gente compor. Só que falando de responsabilidade os esses scord de vai se di até por experiência própria, geralmente ele precisa de um acompanhamento ali um pouco mais perto de perto ali, um pouco talvez mensal, porque eles vão descalibrando com o tempo e quem geralmente quem dá o feedback é a gente. Eh, então precisa de um ownership aí mesmo de fato poder acompanhar esse score e dando esse feedback para poder tentar manter ele na mesma qualidade, entendeu? Então, seriam dois, basicamente, uma umpar conta disso e o outro dos quat sessão para poder certificar, para poder tá recebendo a informação correta ali, né? Não é simplesmente implementar, gerar o score e usar ali que tudo segue bem, não.  
   
 

### 00:24:18

   
**Igor Sales Teixeira:** Tem um acompanhamento de perto ali. Vai lá.  
**Pedro Correia:** Boa. Legal. Eh, ó, eu queria propor de próximos passos, dado que a gente tá já viu que tem algum overlap, não sei se overlap ali com o time deck ali, tem algumas coisas que o time de app também vai puxar e aqui em tre a gente vai puxar algumas coisas. Minha sugestão, gostei da ideia do da gente ter um projeto. Eh, o que a gente podia fazer é puxar um documento para deixar claro todos esses pontos. Aí, Igor, minha sugestão é para você começar puxando esse documento, eh, e a gente começar a compartilhar com com esse grupo. A gente pode falar daqui a duas semanas ou ou algo assim para dar visibilidade para esse grupo. Putz, olha, a gente tem daqui, a gente tá pensando nesses nesses fornecedores. Esses são os casos de usos que a gente vai puxar. Ah, e esses são as responsabilidades que a gente entende que Trust vai ter. E da mesma forma, Zanão, acho que seria legal eh você de de SEC complementar esse documento pra gente deixar um pouco mais visível também. Olha, putz, vamos ter responsabilidades cruzadas, vamos ter times que vão ser putz, sei lá, a gente tá vendo aqui o que nem o comentou o abdôen, será que a gente não deveria testar junto com eles?  
   
 

### 00:25:34

   
**Pedro Correia:** Será que a gente não deveria colocar também na priorização deles alguns testes de sec ou alguns testes de trust e ao mesmo tempo definir contexto também? Eu eu sinto falta de contexto, eh, domínios, perdão, falei eh contexto, domínios. Então, qual que é o domínio? É a responsabilidade de qual de cada uma das estruturas. Minha sugestão para que a gente dê essa visibilidade, porê, tô tentando antecipar um problema que a gente pode ter futuramente de cada um dos times tá puxando um o seu discover aqui, tá? Pode ser.  
**Guilherme Zangali:** Eu eu só adicionaria um tema de curtíssimo prazo, que é a gente já tentar ver as dependências para Q3, Q4 entre os times.  
**Pedro Correia:** É, é isso. Eu acho que tem que estar junto também aqui.  
**Guilherme Zangali:** Eh, que a gente já meio que tentar prever algumas coisas já em backlog para não correr o risco da gente avançar na discussão em paralelo, falar: "Putz, vamos precisar de tal time, por exemplo, do app e a gente não conseguir no mesmo time que vocês estão puxando aqui." Então, talvez separar em dois, a gente estruturar bem a frente como um todo e definir papéis, responsabilidades, escop, mas já tentar antecipar o que, por exemplo, em Trust vão precisar de app.  
   
 

### 00:26:44

   
**Pedro Correia:** Sim. M.  
**Guilherme Zangali:** Acho que nesse tema, em outros temas que talvez estão correlatos e se tem algum outro time que precisaria também de de como implementação do além do que a gente tá conversando aqui, que a gente já se já vai discutindo em paralelo a toda essa definição. No.  
**Pedro Correia:** Eu penso num material tipo estilo monográfico, mas não precisa tentar o monográfico, pode ser um micrográfico lá, algo mais simplificado, mas pelo menos para dar visibilidade. Aí guia, a gente também precisa puxar essa frente count sessão e tudo mais. Então é importante a gente se envolver nisso daqui também.  
**Bruna Iosimura:** Gente, só ia trazer um ponto rapidinho que do lado de Trust Risco a gente já tem uma página montada com esses cinco pontos que o Igor falou, né? Pensando de que que a gente quer testar. E dentro desses desses do que a gente quer testar também tem as especificações. Então o que que cada fornecedor traz e se a gente já tiver aqui, por que não usar o nosso ao invés de testar isso? Então acho que a gente já pode depois, Igor, compartilhar com a galera. Não sei se todo mundo tem acesso, mas para vocês já saberem o que que a gente tem hoje, quais fornecedores, quando vai rolar, número da Poca, tudo bonitinho.  
   
 

### 00:27:43

   
**Bruna Iosimura:** E a partir daí a gente já consegue dar os próximos passos, né? Porque daí se for coisa muito parecida nem faz sentido da gente seguir dessa forma, sabe? Pa.  
**Pedro Correia:** Bom, legal. Vamos ver esse documento e a gente traz alguns pontos, principalmente sobre essa questão de dependências que o Gu comentou e também outras responsabilidades cross. E  
**Bruna Iosimura:** Boa.  
**Pedro Correia:** daí se a gente tiver necessidade, eu puxo mais uma conversa dessa daqui pra gente se alinhar, sei lá, na na semana seguinte ao imperso. Pode ser.  
**Bruna Iosimura:** Show  
**Pedro Correia:** Ixe, Zan. Put, se tu não tem acesso, cara, tá tô  
**Bruna Iosimura:** bloqueado.  
**Pedro Correia:** me ferrado. É.  
**Bruna Iosimura:** Quem não tiver acesso, depois o Igor vai tentar liberar, mas eu também posso mandar o PDFzinho. Vocês já deram uma olhada nas especificações do teste, no que que a gente quer fazer.  
**Igor Sales Teixeira:** Sì. Ah, não, pô.  
**Bruna Iosimura:** Tá  
**Igor Sales Teixeira:** Ви  
**Bruna Iosimura:** aqui. Ixe, agora  
**Renato Zannon:** Não,  
**Bruna Iosimura:** travou. Ele não, ele foi terminar e  
   
 

### 00:28:34

   
**Renato Zannon:** agora foi.  
**Bruna Iosimura:** voltou.  
**Renato Zannon:** Ja.  
**Bruna Iosimura:** Voltou. Voltou, Pedro. Ih, não é, gente, fiquei não rolou.  
**Pedro Correia:** Pô,  
**Bruna Iosimura:** Já  
**Pedro Correia:** legal,  
**Bruna Iosimura:** salvar o PDFzinho  
**Pedro Correia:** pô. Acho  
**Bruna Iosimura:** para  
**Pedro Correia:** que foi, foi.  
**Bruna Iosimura:** para mandar para vocês.  
**Pedro Correia:** Ixe,  
**Guilherme Zangali:** Deixamos  
**Pedro Correia:** rapaz, será que aí?  
**Guilherme Zangali:** tirar um print aqui do Pedro.  
**Pedro Correia:** Não,  
**Bruna Iosimura:** Ele preocupado com solução  
**Pedro Correia:** bo.  
**Bruna Iosimura:** de va,  
**Renato Zannon:** Um face palm perfeito, né?  
**Bruna Iosimura:** né?  
**Igor Sales Teixeira:** Ne.  
**Bruna Iosimura:** Tá todo mundo assim, eu acho, né? Aí  
**Guilherme Zangali:** Ah,  
**Bruna Iosimura:** voltou.  
**Guilherme Zangali:** ele saiu. Não consegui tirar  
**Bruna Iosimura:** Foi bem na hora.  
**Renato Zannon:** É, eu tirei, pô.  
**Pedro Correia:** C.  
**Guilherme Zangali:** aí. Não, faz isso.  
**Pedro Correia:** Pessoal, acho que foi extremamente produtiva a conversa para a gente conseguir consolidar esses pontos, depois eu vou colocar o resumo dessa conversa ali no nosso canal de alinhamentos e a gente vê. Quais são os próximos passos após essa esse material, tá bom? Valeu pessoal, obrigado pela participação.  
**Igor Sales Teixeira:** Valeu  
**Bruna Iosimura:** Bom  
**Igor Sales Teixeira:** gente  
**Bruna Iosimura:** dia  
**Henrique Luiz De Carvalho Sousa:** da gente  
   
 

### A transcrição foi encerrada após 00:29:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
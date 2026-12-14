Here is the result of "fetch" for the Page with URL https://app.notion.com/p/373ed3be185b805a81edc54266e55ba9 as of 2026-06-02T17:07:01.515Z:
<page url="https://app.notion.com/p/373ed3be185b805a81edc54266e55ba9">
<ancestor-path>
<parent-page url="https://app.notion.com/p/373ed3be185b807e8595e3b2b22b86d0" title="Alinhamento BSP Contract V2 e Reestruturação — 02/06/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Alinhamento BSP Contract V2 e Reestruturação** <mention-date start=\"2026-06-02\"/>"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Felipe alinhar com Natan sobre a duplicidade de desenvolvimento entre V1 e V2 [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b8024b750ea12f2a0d243]
	- [ ] Felipe pedir a Natan para criar documentação detalhando mudanças da V2 [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b806db6bcc04bf7a0d82a]
	- [ ] Henrique compartilhar mapeamento de variáveis faltantes no resolver de templates no canal ProdTech [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80c8926cfd5351489f6b][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80d1bbf1f909f21c1aec]
	- [ ] <mention-user url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c"/> alinhar com Renan e depois com Tati sobre priorização [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b809b9ef1dee0f947eaac]
	- [ ] Confirmar se First Loan precisa migrar para V2 junto com perfil ouro [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80b2a46df89acef5ec9b][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80a1a872fb10ab4b9523]
	### Progresso
	**Decisão sobre BSP Contract V2:**
	- Time de reestruturação vai continuar usando BSP Contract V1 para entrega até final de junho [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80bebd1fe43d3daf0d29][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80c0827cc3fd5bdd2c0b]
	- Migração para V2 será feita posteriormente, após conclusão da entrega de reestruturação [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80aeb72bc5abf81d1016][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80c0827cc3fd5bdd2c0b]
	- Foco principal é entregar a reestruturação dentro do prazo [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b805f9655dd5c70ae063f]
	**Contexto BSP Contract V2:**
	- V2 remove regras do componente e transfere controle para o orquestrador e BU [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80ebb041e0e7adcaa58e]
	- BU precisará executar onboarding de contrato, solicitar assinatura, buscar template e orquestrar desembolso [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80188297c450467f316b][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80638b67ea9aac9f279a]
	- V2 terá eventos assíncronos via Kafka para respostas de APIs [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80f9868ee344cfd41b19][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80bca475f09bc7ada872]
	- Backend de cada projeto vai chamar endpoints autônomos (onboard, assinatura, desembolso) [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b809c920ae9067c4ac497][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80cb9f0cffd1425775e1]
	**Templates e documentos:**
	- Henrique já ajustou templates de cartão de crédito para funcionarem com aditivo [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b8025b83fef7cffaba77d][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80b7839afecfdae70a12]
	- Templates do aditivo e quitativo já estão disponíveis na V1 [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b8025b83fef7cffaba77d]
	### Bloqueios
	**Limitações da V1:**
	- V1 não suporta assinatura em tela (recurso disponível apenas na V2) [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80c2abd6d9a0eaf06cea][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80c2b187e9efa451a938]
	- Templates são hardcoded no lado de Contract na V1, enquanto V2 permite indicar templates dinamicamente [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b809488d1f8bf6dd91564]
	- Componente de assinatura (CJ Widget) fica pronto apenas na segunda quinzena de junho [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80fc86ecd8302ebc6da0]
	**Problemas técnicos V2:**
	- Resolver de variáveis de templates está incompleto na V2 - faltam variáveis que os document builders usam [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b8071b6cbe87536c5abcf][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80e3892ee1fe0b5d2e99][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80149f7ac8ee267d74b5]
	- Documentos podem ficar com campos em branco ou dar erro se usar V2 sem corrigir o resolver [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80149f7ac8ee267d74b5]
	- Variáveis precisam estar no enum para que o sistema saiba de onde pegar os valores [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80149f7ac8ee267d74b5][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80ac9d08ccc4f794dd05]
	**Esforço e prazo:**
	- Esforço para implementar V2 afeta tanto NER quanto First Loan [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80398aa1c8a4d7414eb5]
	- Prazo apertado para entrega até final de junho dificulta adoção completa da V2 [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80fc86ecd8302ebc6da0][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80659d30fee5be013202]
	- Migração de First Loan para V2 pode exigir muitos "ifs" espalhados no código para manter compatibilidade [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b802c81f5cca91b26f6d1][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80ae815fc80b15a97ef0]
	**Questões de rastreabilidade:**
	- IK externo deveria virar tarefa do orquestrador para rastrear operações de back-office [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b802180d1dd5d0117fac3][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b8071bb31e66915003e4e]
	- Gravame e averbação também deveriam ser itens do orquestrador [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80d79a44c70a131a4983][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80fc8ef0cae6682db9d4][^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b80789806fd2df1c89a59]
	- Processos manuais precisam ser marcados no orquestrador para não perder rastreabilidade [^https://www.notion.so/373ed3be185b807e8595e3b2b22b86d0#373ed3be185b803791a9d0423775f3e9]
<empty-block/>
	<empty-block/>
<empty-block/>
	Nossa cara, ela jogou dentro da lápide. Tem mais de mil testes.
	Como assim? Teste de código.
	Se você roda o switch lá, tem mais de mil textos por ali.
	Ah, entendi. Anunciar.
	Tá demorando muito? Não, é... É isso aí, minha máquina roda em dois minutos.
	Boa. Bye. Tchau.
	Tô tendo problema aqui com...
	Os testes estão mal formatados, estão ocupando muita memória RAM, vai ter um limite de processamento, tem que subir a memória para poder rodar tudo. Tem muita annotation, muita cadeada na hora.
	Entendi.
	Eu acho que de integração eu não costumo rodar local não.
	Só o unitário, só o unitário, só o unitário, ah, é o de perto que eu não rodo então.
	É, na verdade assim, até tem né, teste de integração lá, mas tá misturado com o unitário né, então quando você roda a bateria de switch, roda tudo.
	Tem muito teste inútil ali, do tipo, ao invés de eu testar o método com a regra de negócio, eu chamei o endpoint para fazer toda a chamada de serviço, use case, etc, até chegar no que eu estou testando no domínio. É a mesma coisa que acontece quando a gente faz o teste de front-end aqui, sabe?
	Eu queria um campo no serviço, né? Aí, ao invés de eu testar o campo no serviço, o que eu faço? Eu vou lá no front-end, rodo a jornada inteira, para ver se passa pelo BFF, passa pelo Auto X-LOM, passa pelo LOMP queixo, para ver se o campo funciona. Aí eu te repeto que eu tenho um problema no quadro.
	Espera mais uns minutinhos GuiNi, ela deve estar chegando. Ela não vem ainda.
	Um abraço.
	Ô Felipe, tu não tá por dentro do front desse componente de assinatura?
	Não entendi, mano. Desculpa. Tu não tá por dentro do front? Desse... Desse componente assinaturado. O widget? É. Mais ou menos. Você precisa de alguma mão aí? É que eu não até tinha comentado uma coisa a respeito, mas eu posso explicar depois.
	Bom, pessoal, aqui é mais para a gente alinhar as convivências das versões de BSP Contract e as iniciativas que a gente está tocando. Deixa eu começar a transcrição aqui.
	Carregando...
	Alô? Vai? Não vai? Tá pensando?
	Tá igual, eu acho que é espelado. Bom, então qual que é a ideia aqui? É... Eu vou passar pelo fluxo que a gente tem hoje em First Law. Vou comentar um pouco sobre o que o BSP Contracts reestruturou do lado deles e aí a gente vem e adiciona a parte ali do...
	dos outros, das outras operações do novo AutoEct, tá? Bom, no novo Stereo AutoEct a gente tá usando de fato a operação FirstLow, né, ali na LAP. E a gente está integrado com o BSP Contract no estilo do e-consignado, onde o CJ Web chama o micro front-end, que é o mesmo de consignado.
	A gente bate em BSP Contra nas APIs e o próprio componente de BSP Contra que gerencia todos os steps pertinentes à assinatura. integração com o banquinho e desembolso.
	para criar um contrato, né? Isso, tem esse tripode de onboarding, é a única interação. É antes de chamar o microfone.
	Exato. Ah, tá. Beleza. Só por lá.
	Aí, o que a gente tem? No BSP Contrast V2, a ideia é retirar regras que estão no componente e possibilitar no orquestrador e BU. de acordo com cada esteira, a possibilidade de solicitar assinatura em qualquer momento e um desembolso ser de fato gerenciado pela BU e não por BSP Contra.
	Com isso, a reestruturação ali envolve tanto o CjWidget, que é o componente da assinatura que foi evoluído para essa nova arquitetura. o CjWeb, que é o orquestrador front-end, BSP e SGM. Aqui a diferença é, as etapas que BSP contra CD1 executava, na verdade a B1 vai precisar executar, que é o onboard do contrato.
	mesmo, é o mesmo que esse né, só mudar o, ao invés de retornar o number, a gente está retornando o plataforma ID, nessa V2. Solicitar assinatura, a BU também vai precisar fazer isso, buscar o template né, identificar qual que é o template e os signers.
	aquele processo, e também vai ficar para a BU orquestrar a solicitação de desembolso. E também o BSP Contro V2 vai ter um evento de respostas dessas APIs a SINC. para a B.U. conseguir, numa nova arquitetura, completar o step ou, caso seja um produto que ainda não esteja na nova arquitetura do orquestrador.
	gerenciar esses estados do lado da aplicação atual.
	sim já está contemplado na v2 Enquanto que isso tinha avançado, na minha percepção, a V2 estava só introduzindo uma nova... um novo contrato de API para simplificar algumas outras coisas, mas não que a gente tinha todo esse aparato por trás aí no fluxo. Realmente, essa separação aí é bastante importante para a gente conseguir flexibilizar.
	Perfeito. E aí é uma outra dúvida aqui, né?
	No BSP Contract TV1, quem escrevia os eventos de STEP era o próprio BSP Contract TV1, ou seja, ele ia lá e falava, o onboard criado, o desembolso criado, na... Na v2, não, eu entendo. Ou isso acontece ainda? Boa, ainda vai acontecer, só que esses steps a gente vai cadastrar no orquestrador numa enclatura diferente.
	Qual que é a ideia aqui? Existem esteiras ainda que vão precisar desses steps da V1 na V2. Que é o... o perfil ouro na esteira atual, né? E a gente optou por manter, por enquanto, na V2, mas no orquestrador a gente daria um nome de step diferente. Então a BU respeitaria os steps que tá no orquestrador pra interagir aqui, mas o BSP Contrax ainda continua marcando os steps como oriente dele, a responsabilidade dele a nível de histórico na LAP.
	Então não deveria mesmo que fosse o mesmo nomenclatório não entraria em conflito.
	Uma dúvida, rapidinho, só para reagir sobre essa parte dos steps, esses steps de contracts, será que eles não deveriam estar fora da LAP? eles serem gerenciados num modelo ali de contracts mesmo? É... assim, só contract deveria ter seu próprio...
	Agora, não é responsabilidade de contrato por gerenciar steps de solicitação de desembolso e solicitação de assinatura. Ou seja, caso não tenha esses componentes, solicitar assinatura, não, assinatura não faz parte do contrato ainda, mas, tipo, on-board de desembolso, né, são coisas à parte, deveria ter o seu próprio ciclo de vida, né.
	Quando a gente usa os steps da LAP, né, a gente tá falando de workflow macro da... macro da jornada. O que isso quer dizer? Sabe que dentro do fluxo de contract, eu não deveria estar olhando para os eventos da application para conhecer o próprio estado.
	Faz sentido? Tipo, eu tô notificando pra fora só. Mas assim, eu não deveria ir lá no aplicativo e perguntar o contrato tá criado já? O contrato que foi feito? Não, eu deveria ter essa informação internamente. E a gente ainda manteve a atualização dos steps na LAP, na nova versão, por compatibilidade com a esteira antiga. Esse é o principal ponto.
	mas a V2 de Contra ele vai ter um evento próprio das ações de API de respostas a SINC. No caso esse aqui não, mas o solicitar a assinatura e o desembolso. A resposta viria via evento Kafka. Outra dúvida.
	O orquestrador vai falar lá, para mim, para o PagSplint.
	Back-end vai chamar. Back-end vai chamar. Então, cada projeto. Solicitação natura é um endpoint autônomo. Solicitar desembolso também. Onboard também. Isso. E tudo isso ficou dentro do BST Contract?
	Sim.
	Então só trazendo o ponto da Aurélia, na verdade o back-end que vai receber a informação do orquestrador e ele que vai executar essas ações aqui no caso.
	de cada um depois desse jeito. Perfeito. E aqui... Pra mim tá ficando mais claro agora a mudança entre o V1 e o V2 que pra mim não...
	Boa!
	Beleza? Aí eu vou... Aí, Felipe, me corrija aqui se eu estiver falando alguma besteira, tá? Mas agora a gente está implementando outras operações dentro da LAP e... Qual que foi a ideia? De a gente já utilizar essa nova estrutura. de BSP Contracts, porque as datas estão muito próximas e o ganho em utilizar essa nova versão é a assinatura em tela do cliente e as informações já estarem na nova arquitetura também.
	É, na verdade, agora até... Algumas coisas ali que tu comentou da V2 eu sabia, mas tem coisas aí, por exemplo, essa parte de... de eventos e essa solicitação de desembolso, ela não estava por dentro. É, eu até pedi para o Nathaniel criar uma documentação para deixar claro exatamente o que que muda nessa V2, tá?
	É, assim, o que a gente estava seguindo, o que a gente ia seguir, na verdade, era mais ou menos assim, a gente ia usar a V1 MVP. E tentar usar a V2, porque o esforço parece ser...
	Tenho esforço tanto no desenvolvimento, para a gente conseguir implementar tudo isso, e testar, até porque... o componente lá no Widget, ele fica pronto só na segunda quinzena de junho, né? A gente tem que entregar isso daí. no final de junho, né? Então, assim, eu acho que em relação ao desenvolvimento e...
	teste, a gente não consegue entregar...
	tudo isso completo, até porque um ponto que a gente estava vendo é que se bobear tem que emigrar first to long. também, né? Não teria como manter as duas em versões distintas, né? Porque... como eles reaproveitam muita coisa do CJWeb e o Idget, acaba que a gente tem que espalhar um monte de if, né, pelo...
	pelos sistemas para ver se a first-born pega isso, se é, e aí, já sabe, ficar metendo o if do contelado, algum ponto vai ser vai ser esquecido em algum momento.
	Isso, para mostrar a tela para saber qual componente ele vai usar, se ele vai embedar com o parcel o MFE atual, que é consignado em Fortilon. já usam ou se vão botar ali o cj widget, né, lá no app. Ah tá, não, mas aí eu acho que tendo a nova jornada a gente deveria usar um só, né?
	Mas é que tá, como a gente tem um período muito, a gente tem que entregar a experiência pelo menos até o final de junho. A gente estava pensando em seguir com a V1, que já é funcional, mas já implementando pelo menos as... as modificações necessárias, até os pontos que não vão quebrar, pelo menos, que não quebrem a experiência atual da V2.
	por exemplo, carregar todas as APIs do microservices do kit, fazer as implementações de endpoints necessários no AutoBlockageLongs, para fazer a solicitação de assinatura lá em conta, se a Luiz favorar. essa questão ali da solicitação do desembolso, e assim por diante.
	Boa, eu tinha entendido que você já estava direcionado para a V2, mas pelo que você está comentando, não, né? Não, não, a gente estava vendo o esforço, né? Aí, tecnicamente, a gente imaginava que o esforço ia ser só para NER, mas aí depois a gente viu que não, o esforço tem que ser para NER e First Loan também.
	E aí agora, como eu disse, eu sabia a respeito da beleza, o onboarding e a solicitação de assinatura, mas agora tem essa solicitação de desembolso que... Eu até sabia da existência dele, mas não até tinha comentado que ele não era obrigatório, mas eu preciso entender como esses casos vão responder a eventos ali do...
	de contratos para disparar, que a princípio eles iam ser disparados via API mesmo, né? Então, quer dizer, quando o orquestrador solicitou um bode, né? Abel Farimão Bode e em seguida o front lá faria a solicitação da assinatura. Isso na V1, na V2 mudou um pouquinho.
	É, tchau!
	Eu acho que a gente precisa entrar...
	Ok.
	Assim, se estiver usando na esteira V1, não vai assinar com V1, se estiver integrado com V2, vai usar V2. Então não deveria afetar nada do planejamento de reestruturação. Aí a gente tem uma outra dúvida que é... Será que o time de restauração, a frente ali, deveria fazer uma inerção assim para mudar para a V2? Nesse caso, olhando o prazo, para mim talvez não faça sentido. Porque eles têm que focar em entregar a restauração. Talvez a gente tenha que migrar para a V2 pós-migração de restauração.
	Ou a gente prioriza para fazer antes esse processo aqui. Não sei se eu entendi aqui ou se eu misturei os assuntos. Eu acho que o ponto é exatamente esse, Aurélio. Quando o pessoal começou a conversar com o Gui sobre fazer na V1, o Gui falou... sugeriu de fazer já na V2 porque já tá pra ser entregue e as datas estão muito condizentes ali. Aí eu peço uma ajuda por Henrique, eu não sei se a V1 comporta tudo o que o pessoal tá fazendo de...
	se chamando um nome diferente que ainda não peguei, como que você chamou a sigla? Estruturação. Tá, de reestruturação. Sabe dizer, Henrique, se na V1 a gente contemplaria?
	Cara, não sei, precisaria entender um pouco melhor, né? Mas tem as diferenças que a gente já comentou lá, né? Acho que o primeiro ponto é que a V2 já tá... Já é viável a utilização dela, o que a gente tem como pendência é o componente de assinatura, que não tem compatibilidade com a V1, então teria que usar a versão antiga, mas aí você perde aquele recurso de assinar em tela também, que auto-usa.
	Então, é possível usar B1, mas vai ter limitações de recurso.
	É na... na utilização da V1, né? Isso, mas a nova esteira, a gente não tá falando da esteira antiga.
	Na nova esteira? Na nova esteira, aham. É que a gente tem coisa que... Porque eu acho que a esteira antiga usa... Está usando o microfone cheio também, não é?
	A esteira antiga não usa, né? A esteira antiga é só o perfil ouro que passa hoje por contra disso.
	me parece ok, sabe? Tipo, vamos focar, entregar a restauração, mesmo que tenha a limitação de não ter assinatura em tela, né? E em seguida... faz a mudança, né?
	Mas aí quem faria a mudança depois, que tipo, vai ser necessário incluir também na experiência a assinatura, né? Pelo que eu entendi. Não, não.
	É, provavelmente o time de implantação, tal, Henrique, é a gente mesmo. Entendi, entendi. É, mas vai ter que ficar, não necessariamente pode ser o time de implantação, sabe. O ponto é que, depois da entrega de toda a parte de registração, A gente pode ver quem que vai fazer esse processo, sabe? Porque é isso que eu tenho, sabe? O foco é. Eu tenho que entregar isso até essa data.
	Depois dali, se for pensar, o tipo de registração também está um pouco mais tranquilo também. Poderíamos pegar essa migração assim como o tipo de plantação. Então, dá para delegar ainda, dá para pensar em como que a gente vai delegar esse ponto aqui. Só que eu acho que, para a entrega ali, eu não vejo que o BSP Conti V2 nesse momento deveria ser um bloco para a gente avançar.
	Tipo, seria o Nash River, né?
	É... Mas... Não é essencial, né? É... Por mais que eu gostaria de... Putz, se a gente tivesse tempo, cara... A gente vai pra V2 agora.
	Eu só tenho mais uma limitação que eu lembrei, que é aquela questão do template, né? Na V1 o template é hardcoded do lado de contra, que na V2 tem a possibilidade de indicar quais são os templates. Entende seu ponto, Aurélio, por mim não é um bloco não.
	Só deixa eu complementar esse ponto um pedacinho Felipe, eu não sei se tem mais algum outro ponto que a gente tá deixando de trazer. para ver um aqui. Talvez vamos dar uma linhada com Natan se ele enxerga a duplicidade de desenvolvimento provavelmente vai ter. Então acho que isso é só um ponto.
	Só duas observações. Primeiro sobre a V2. Ficou uma parte, eu acho que, para trás do desenvolvimento. porque em Contracts tem lá o resolver de variáveis, das templates, e hoje, na V1... Essas variáveis são setadas pelos document builders, que é o que o Henrique falou, os templates chumbados lá no código.
	eles são parametrizados e tudo mais, eles têm essa regra de negócio, mas hoje as variáveis estão setadas por esses builders, né? Tem um resolver lá, que é um enum de contract variable, que busca os valores, que era usado para consignado antigamente. que está faltando uma série de variáveis que esses builders, que esses Docs, que essas templates hoje usam, né? Então, se a gente for migrar, por exemplo,
	e não resolver esse resolver de variável de template, os documentos vão ficar com um monte de campo em branco lá faltando, porque não tem... não tem um resolver para eles, ou nem vai ficar em branco, vai dar erro mesmo porque esses caras não estão no ENUM, na arquitetura, lá no código.
	Essas variáveis tinham que estar no enum, para que o enum diga, ah, beleza, eu tenho que pegar esse valor daqui, né, desse lugar. Você está dizendo isso na v2? Isso, na V2. Na V2 e na V1, os dois passam pelo mesmo ponto, só que na V1 não dá problema porque o próprio builder já define, né, então...
	O Builder define como variáveis adicionais, né, aí ele não dá não dá pau. Se a gente for usar a v2 só pela API... Passando a template sem nenhuma variável adicional, sem nenhuma indicação de qual valor é usado. Eu tenho isso mapeado, posso te mostrar depois. Mas...
	Se a gente for usar direto ela, assim, com essa correção, vai dar problema. Acho que é bom compartilhar. para a gente incluir na V2, isso aí. Acho que se puder compartilhar ali no canal do ProdTech acho que é justo assim. Boa, ia pedir isso também. E sobre a V1, os contratos chumbados, tecnicamente o primeiro que a gente vai entregar é o top-up aditivo, né, o aditivo e acho que
	se bobear o quitativo, que daí é a mesma coisa que o adjetivo, só que quitando o contrato. Tecnicamente já tem lá na V1 os documentos do cartão de crédito, para emenda do cartão de crédito. E são os mesmos documentos do aditivo, então eu já fiz um ajuste lá.
	Porque na questão de crédito é chumbado o assinante como o representante legal da Creditas. Eu precisei fazer um ajuste para não chumbar esse representante legal. E quando não for aditivo de cartão, pegar o proponente e o garantidor, se tiver. Mas foram os ajustes que eu fiz. Então, tecnicamente, as templates já estão ali. Óbvio, se a gente fizer um outro...
	Nesse meio tempo. De qualquer jeito, eu tenho que cadastrar o template da S&P Contacts, mas aí teria que mudar o builder do document para... para apontar para o template cadastrado na reta de negócio.
	Como assim? A atual? A atual Fort Lawn? A atual lá do Corvo, né? Lá no... Lá no... Lá no...
	Exato. Mas eles tem que migrar lá pra... Eu vou ter que ir pro... No final do mês também, né?
	Eu vou confirmar mas eu acho que a ideia é eles entrarem pela V2 também junto com o perfil ouro que está passando lá agora.
	Eles precisam entrar pela V2 por conta do IK. Pau Novo é 2 porque é o que a gente criou na LAP ali, né? Não sei como é que vocês estão olhando... só mudando de assunto assim, né? Mas o IK deveria virar uma tarefa do orquestrador, né?
	A pendência de pagamento do IK, e finalizar esse processo, porque é um processo manual, não é automático. deveria ser uma tarefa do provocador, porque isso é uma tarefa de back-office. Então pensa nesses cenários aí, tá? Não pode existir tarefa de back-office não rastreável.
	A gente teve uma conversa, eu não sei como que o Gui e a Erika estão finalizando lá os desenhos dessa jornada. Em uma das conversas a gente falou de quando tiver o IK externo, por exemplo, após a assinatura a gente tem uma tela ali para solicitar. o boleto que ele precisa mandar que pelo que o Gui comentou alto precisa desse boleto o mais próximo possível ali do desembolso para evitar que demore muito tempo e tenha.
	é variação no boleto que vai ser quitado.
	Eu peguei algumas conversas falando dessa inclusão aí no componente e aí poderia ser separado para solicitar para o cliente.
	pagar o boleto, entrar no banco, né? E pagar ele e confirmar, né?
	Entendi, aí isso entraria no portal de operações? É, mas aqui a gente tá falando de esteira atual, antiga, né? Não tá no orquestrador. Ah, boa.
	que a gente está conversando agora é por fora do orquestrador. Mas a antiga quando a equipe externa a gente vai manter como está. Nós não vamos. Ela não vai ser implementada agora, não vai ser tombada na esteira atual. Não sei se mudou alguma definição, mas eu tinha entendido que era isso. É, vai continuar na série antiga. Então, o MDO, tudo que o pessoal faz hoje, vai continuar fazendo. A gente só vai alimentar lá com essas informações.
	região é preciso ter uma tarefa de precoce mesmo que mesmo que a tarefa não esteja às vezes no portal de operações tá gente porque o time de bsp tem o próprio ferramenta lá às vezes de dele sabe é lá que o admin né não é o admin Esqueceu. Delta Farm VSQ. É, Delta Farm VSQ, né. Então, mesmo que eles tenham que fazer uma operação manual lá, a gente precisa marcar no rastador. Só para a gente não perder a rastabilidade das ações, tá?
	E aí o assalto que eu vi é que não tem gravame na lista aí da V2, tá? Aí eu não sei como é que ficou isso, tá?
	Ah, aqui você disse de ações?
	Não sei se é preciso pra gente fazer agora, mas não é um bloco, mas o gravame deveria ser um item do orquestrador também, tá? Porque não só o gravame, mas aí a gente entra o... Como é que é o negócio consignado lá, onde...
	fazer a verbação, tá? A verbação deveria também ser um item de orquestra total.
	Mas como é que isso vai funcionar, porque tudo isso, gravame, aprovação e pagamento de boleto, seja ele multa, PVA? Isso tudo é feito depois da bancarização, da originação do bancarizador, é tudo feito depois que o contrato entrou, que a... a proposta entrou no banquinho. Então, por exemplo, até estava comentando sobre pagamento de I.Q., o time de formalização de alto, por exemplo,
	na BSP, só faz o pagamento de quê? De multas e pendências externas pelas AP? Depois que o gravame foi confirmado, porque às vezes tem pessoas lá que tem, sei lá, sete mil, dez mil reais de pendência. E eles não podem fazer esse pagamento antes e o gravame não acontecer.
	Acho que o fluxo continua igual, só muda onde que a gente valida esse ponto, não significa que vai dar uma etapa extrema.
	É que isso já é tudo meio automático na BSP, né? Não tem nenhuma trava lá no banquinho pra isso, né?
	de esperar o orquestrador ter que ter travas, né, pra fazer essas solicitações via API, né? Cada operação aí tem que ter o seu próprio guarda-reis, né, por exemplo. Por exemplo, para eu solicitar um desembolso, eu preciso garantir que eu tenha um contrato assinado. Ou talvez eu tenha que garantir que eu tenha o gravando. A responsabilidade do componente de solicitar o desembolso, é garantir que as validações internas dele também estão respeitadas.
	Tem os guarda-rios de segurança. Assim como, por exemplo, o processo de IK, tem que ter o guarda-rios e garantir que algumas coisas aconteçam. mas é até para não correr o ritmo, gente eu preciso ir lá para a outra tá, estou agarrado Bom, mas resumindo, a gente vai continuar na V1
	e vai emigrar depois, na verdade, o tema aqui de refinançamento a gente vai manter na versão atual de Contrax, né. Isso, foco em finalizar isso aí.
	Aí eu acho que ele puxa ali com o Renan e depois com a Tati.
	Boa, fechou. Tive a priorização disso. Beleza. Fala gente. Vou compartilhar esse miro com vocês aqui.
</content>
</page>
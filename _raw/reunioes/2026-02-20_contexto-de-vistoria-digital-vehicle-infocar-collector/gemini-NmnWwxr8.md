# ð Observações  

 20 de fev. de 2026

## Contexto de Vistoria Digital / Vehicle / infocar-collector

Convidados [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [User Account Squad](mailto:user-account-squad@creditas.com)

Anexos [Contexto de Vistoria Digital / Vehicle / infocar-collector](https://www.google.com/calendar/event?eid=MnQwM3Zuc2Vub25tdGR1YzNmaGZpaGs0dWEgaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t) [Anotações do Gemini](https://docs.google.com/document/d/1Q9s2pm_HjaJhkVNyH-zKd3ypud5OEooIs_apdig-mRA/edit?usp=meet_tnfm_calendar) 

Registros da reunião [Transcrição](?tab=t.b0c6dog7zmks) [Gravação](https://drive.google.com/file/d/1xywdQfFp7ma6EyVBgS7p1sv59Y_p456D/view?usp=drive_web) 

  

### Resumo

Eduardo Costa e outros participantes discutiram o contexto de ativos e veículos, historicamente sem propriedade definida, e os desafios na identificação de veículos entre sistemas usando placas, Renavam ou chassi. O principal ponto de fricção no produto Auto Equity é o processo manual e problemático de vistoria de veículos, que é gerenciado pelo componente *Inspection* e envolve parceiros externos como Autovist e Planetum, mas a decisão final de aprovação é tomada manualmente por consultores da Creditas no *backoffice*, um processo confirmado por Erika Miwa Takahama como semelhante no Auto Fin. Rudolfo Borges Oliveira questionou sobre automação e Eduardo Costa mencionou que o foco tem sido em aumentar isenções da vistoria, enquanto outros componentes legados, como o *Search Vehicle by Plate* (que usa o Enfocar) e o Veículo API, tentam padronizar o acesso aos dados veiculares espalhados.

### Detalhes

  - **Introdução e Contexto de Ativos (Assets) e Veículos**: Eduardo Costa iniciou a discussão sobre o contexto de ativos (assets), especificamente no subdomínio de veículos, que historicamente permaneceu sem uma propriedade definida. Eles mencionaram a documentação existente no Confluence sobre ativos, incluindo as versões A0 (em uso) e A1 (em rascunho, necessitando de evolução). A identificação de veículos entre sistemas geralmente é feita usando placas, Renavam ou código de chassi, cada um com regras distintas de formatação e alterabilidade ([00:00:00](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.pjohrsjec388)).
  - **Visão Geral da Vistoria de Veículos**: O processo de vistoria de veículos é um dos principais contextos, sendo usado em dois produtos: Auto Fin e Auto Equity, predominantemente neste último. Em Auto Equity, o veículo é usado como garantia para um empréstimo, permitindo a oferta de taxas de juros reduzidas, e a vistoria é uma etapa crucial após a aprovação de crédito para coletar dados e validações da garantia ([00:01:38](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.x9xjv7vsgwgs)).
  - **Processo de Vistoria Digital e Pontos de Fricção**: A vistoria digital envolve o cliente receber um link, abrir a experiência no celular e tirar três fotos do veículo, que são posteriormente analisadas. Esse processo é o maior ponto de fricção na esteira do produto Auto Equity, pois exige que o cliente se planeje e esteja próximo ao veículo, com desafios como garagens escuras ou dificuldade em obter as fotos corretas ([00:03:28](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.n33hphngk5om)). Embora nem todos os clientes precisem passar por essa etapa, a vistoria ainda é necessária em mais de 50% dos casos ([00:05:03](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.3arpa878ebmi)).
  - **Componente de Inspeção (Inspection) e Parceiros Externos**: O componente de *Inspection*, um *backend* criado e mantido pelo time de Auto Equity, é usado para gerenciar as vistorias ([00:05:03](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.3arpa878ebmi)). Ele se integra com dois parceiros externos, Autovist e Planetum, que fornecem a experiência para o cliente tirar as fotos e geram o laudo. No entanto, esses parceiros não tomam a decisão final de aprovação; eles apenas notificam o Creditas com *web hooks* quando o cliente envia as fotos ([00:06:19](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.gbskdljkuwqv)).
  - **Análise Manual e Decisão de Aprovação**: Em Auto Equity, a análise e a decisão final sobre a aprovação da vistoria são realizadas manualmente por consultores da Creditas em um *backoffice*, mesmo com a participação dos parceiros externos ([00:07:41](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.cejicblx51kw)). Os consultores precisam acessar a plataforma do parceiro, verificar as imagens, e tomar a decisão, um processo que Erika Miwa Takahama confirmou que é semelhante no Auto Fin ([00:11:58](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.kacttomcjk1m)) ([00:28:35](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.3rjby6fqo1vn)).
  - **Dificuldade na Captura de Fotos do Chassi**: O processo de vistoria exige a captura de três fotos, uma em cada lateral do veículo, com uma das fotos mais difíceis sendo a do chassi. A foto do chassi é importante porque problemas estruturais ou rasuras no código podem desvalorizar o carro ou inviabilizar sua comercialização em um processo de retomada do veículo ([00:09:06](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.7ud346j4i6vq)).
  - **Oportunidades de Melhoria e Histórico do Componente de Inspeção**: O processo atual é caracterizado por ser bem ruim e manual, com o componente de *Inspection* não tendo recebido prioridade de evolução desde 2020, o que cria a impressão de estar incompleto ([00:12:53](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.hm12tul5aktc)). Rudolfo Borges Oliveira questionou sobre a automação, e Eduardo Costa indicou que, em vez de melhorar a vistoria, houve um investimento maior em aumentar as isenções dessa etapa ([00:14:20](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.jgz8uqvf8kwl)).
  - **Identificação de Componentes Históricos de Veículo**: Existem outros componentes no contexto de veículos que foram historicamente abandonados, mas que o novo time responsável por ativos e veículos pode vir a assumir ([00:29:58](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.lxk4ezjqcp2j)). Uma dor histórica na Creditas é que os dados de veículos ficam muito espalhados, e são necessários mesmo antes de criar uma proposta de empréstimo ([00:31:29](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.mldm03fb2gwe)).
  - **API Veículo e Padronização de Dados**: O componente Veículo API tenta padronizar o acesso aos dados de veículo, um domínio forte que envolve a atualização mensal de bases como FIPE (por meio de *crawler* no site) e Molicar ([00:33:07](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.od8g1c5ofnu8)). A API de Veículo atua como uma abstração para outros sistemas que, de outra forma, teriam que consultar sistemas antigos como o *External Data*, que é um componente legado ([00:37:31](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.9h44r398pju)).
  - **Outros Componentes Legados de Consulta de Placa**: O componente *Search Vehicle by Plate* (anteriormente conhecido como *Olho no Carro*) é um sistema antigo (feito em JavaScript em 2019) que se integra com o fornecedor Enfocar para buscar dados de veículos a partir da placa, uma operação comum em topo de funil. Essa consulta é barata e de alto volume, sendo usada diretamente por sistemas como Auto Equity em vez do Crivo para evitar custos adicionais em consultas não validadas ([00:43:52](https://docs.google.com/document/d/1CHCQaVr8Oe_cF1-cqE07zkY-mO294TyK6m3NmnWwxr8/edit?ouid=108913238464406425154#heading=h.s9a97alhmdk)).

### Próximas etapas sugeridas

  - Eduardo precisará confirmar todos os dados disponíveis no documento anexado no backoffice, o qual é disponibilizado pelo parceiro.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=LN6PqB9ie3252Iu2AKfpDxIVOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de fev. de 2026

## Contexto de Vistoria Digital / Vehicle / infocar-collector - Transcrição

### 00:00:00

   
**Eduardo Costa:** O outro a gente gravou também. Eu vou deixar para gravar. Compartilhar aqui minha tela. Não sei se todo mundo tava no outro papo, mas eh basicamente como esse time ele vai começar a olhar paraets. Eh dentro de tem contexto de veículos. Esse é um contexto que por muito tempo ele ficou muito solto, sem um dono assim de fato. Então acho que tem bastante coisa para passar em termos de conhecimento, sistemas, né, e tudo mais. Eh, no encontro anterior eu mostrei aqui que tem várias documentações que foram criadas no conflicts, né, dentro da estrutura de user account. Então, eh, principalmente falando do contexto de asset como um todo e também das versões, né, a Z0 e a um, que a zero é a que tá sendo usada e a um é que tem uma tá em rascunho, né, precisa ser evoluída. E aí depois disso eu comentei que tem vários assuntos dentro de um subdomínio, né, dentro de cets, que é a parte de veículos, que eu acho que valeria ter uma conversa adicional à parte pra gente falar sobre. Eh, eu passei rapidinho lá que eu criei uma uma versão inicial aqui de um fac sobre esse domínio de veículo, porque quando a gente fala veículo, identificação entre sistemas, a gente costuma identificar ele de três formas.  
   
 

### 00:01:38

   
**Eduardo Costa:** Então você pode usar placas, pode usar o Renavan, pode usar o código de chassi. E eles têm regras diferentes em termos de formatação, qual o dado pode ou não ser alterado, etc. Então, pelo menos em relação a esses pontos, eu deixei aqui um uma pergunta e resposta. Acho que é válido ir evoluindo isso, porque dentro desse domínio de veículo tem vários termos e várias questões assim que podem gerar dúvida com tempo do tipo gravame, coisas nesse sentido assim, mas acho que isso pode ser evoluído com o tempo. Eh, aí um dos contextos maiores que eh é a parte de vistoria de veículo, inclusive é um assunto que até falaram que, ah, talvez futuramente a gente deveria também ter um componente pra parte de vistoria, tal, para padronizar, etc. Eh, diferente das outras páginas, eu não cheguei a escrever nada novo. Eu tinha uma documentação mais recente aqui sobre vistoria. acho que dá para aproveitar dela, tá? Eh, bom, processo de vistoria, ele é usado hoje vistoria de veículos e dois produtos, né, em auto equity e auto fim, muito mais em auto fim. Então, eh, esse componente ele é usado nesses dois produtos, mas acho que uns 95% de todo o uso ali é de auto equity. Eh, basicamente no, pelo menos na operação de autoequity, né, você tá solicitando um valor, né, um um dinheiro ali para como um empréstimo e o veículo é usado como uma garantia, né, para que a gente consiga ofertar uma taxa de juros reduzida.  
   
 

### 00:03:28

   
**Eduardo Costa:** E aí depois que a gente faz aprovação em crédito para esse produto, a gente precisa coletar eh validações e dados sobre a pessoas e e principalmente também sobre a garantia e sobre o veículo, né? Então tem várias coisas que são verificadas, tem integrações que é que são feitas na BU para verificar se não tem pendências no veículo, bloqueio judicial, débitos, multas, etc. E tem um processo que ele é mais, ele não é tão automatizado no sentido de que não é só um sistema que consulta e retorna, que é a vistoria digital, que basicamente a a pessoa quando ela precisa passar pela vistoria em autequit, ela vai receber um link, ela vai abrir esse link com seu celular dela e ela vai precisar tirar três fotos do veículo dela. E a partir dessas fotos é feita uma análise, né, em cima do do veículo. Eh, e aí tem um processo que que eu vou passar aqui, né, sobre como que funciona essa análise, etc. Eh, esse é um ponto de fricção bem grande que existe hoje em Auto equity, porque você imagina que tirando a vistoria, todas as outras etapas você consegue fazer sentado ali no seu sofá. Basta você preencher dados, visualizar a oferta, escolher opção. Aí você pode fazer biometria, você pode mandar documentos, você assina contrato, tudo digital ali fácil.  
   
 

### 00:05:03

   
**Eduardo Costa:** Já a vistoria é complicado porque você precisa tirar fotos do veículo e aí às vezes a pessoa não tá próxima do veículo, às vezes ela tem que se planejar para isso. A garagem dela é escura, ela não consegue tirar foto, ela tem que colocar o carro na rua, enfim, ela vai tentar tirar foto, não consegue. Então, eh, é a maior fricção que tem eh hoje dentro da esteira desse produto.  
**Andre Da Silva Cardoso:** Most  
**Eduardo Costa:** Eh, e mas assim, não é 100% dos clientes que precisam fazer a vistoria. Então, eh, existem várias segmentações de clientes nesse produto e aí tem uma parte aí dos clientes que precisam fazer a vistoria, mas eu acho que é mais de 50% dos casos, então ainda é um valor bem relevante. Eh, de forma macro, como é que funciona, né? Eh, hoje tem um componente que se chama inspection, né? É um componente de back end. Ele foi criado dentro do time de auto equity e ele é mantido por esse time até hoje. Eh, depois de um tempo alto fim também começou a usar esse componente. Aí ele fez algumas pequenas modificações, mas hoje Autoecit acaba sendo o o responsável. Hoje esse componente ele tem integração com dois parceiros externos,  
**Andre Da Silva Cardoso:** Ah.  
**Eduardo Costa:** tá?  
   
 

### 00:06:19

   
**Eduardo Costa:** Que é a autovist e a Planetum. Eh, e são esses parceiros que disponibilizam a parte da experiência pro cliente tirar foto. Eh, eles geram laudo também, então, eh, só que eles não fazem análise de decisão. É um pouco confuso isso, mas vamos lá. Então, basicamente, a gente cria um link de vistoria. Quando a gente fala criar um link de vistoria, é o meu sistema aqui de acredita inspection, ele faz uma requisição para um desses dois parceiros, enviando os dados do veículo do cliente. Eh, e aí o esses parceiros eles vão gerar um link da vistoria, tá? Esse link é o link tirado pelo parceiro, é o link da experiência do parceiro. Eh, o que a gente faz é basicamente enviar esse link pro cliente, né, a partir de algum processo de comunicação. O cliente ele realiza o processo de vistoria, onde ele tira as fotos do veículo nessa experiência do parceiro. Aí o parceiro notifica creditas, tá? E aí quando eu falo notifica, notifica é que eles enviam hooks pra gente, ou seja, a PI do parceiro faz uma requisição na PI aqui acreditas falando:  
**Andre Da Silva Cardoso:** Ah.  
**Eduardo Costa:** "Olha, para essa vistoria o cliente enviou as fotos ou para essa vistoria já foi finalizado o processo."  
   
 

### 00:07:41

   
**Eduardo Costa:** Então é dessa forma que a gente recebe essa informação. Só que apesar de ter esse fluxo meio que é automático, né, de eu gerar um link, o cliente recebe o link, tira as fotos, eu sei quando o link foi feito. Hoje esses parceiros de vistoria, né, Auto Vista Planetum, eles disponibilizam mais a plataforma da experiência, mas não é eles que tomam a ação de falar esse veículo está de fato aprovado ou não. Hoje, pelo menos em Auto equity, tá? Tem um time de eh um time de consultores ali de um time específico que o pessoal chama de autobistoria, que eles acessam a um backoffice nosso que vai ter os dados da vistoria que são feitas e aí nesse PDF tem as fotos que são tiradas, tem algumas informações, tem alguns pareceres ali do do parceiro, mas quem de fato analisa os dados e toma decisão e fala: "Essa vistoria está aprovada, é um consultor de acreditas". se esse é um processo manual. Então é até meio confuso, né, de de ter um parceiro envolvido na operação, mas ele faz isso meio que parcialmente. Aí tem um vídeo aqui, ó, que ele mostra, eu acho que a experiência que tem. Nossa, tá lá embaixo. Eu não sei se isso aqui é real ou era só algo montado para dar uma uma ideia.  
   
 

### 00:09:06

   
**Eduardo Costa:** a gente já teve cenários que tinha oito fotos que precisavam fazer e ao longo do tempo isso foi diminuindo. Basicamente são três fotos, uma em cada lateral do veículo. Eh, como dá para ver, né, ele pega meio que a parte de trás e da frente. Então, o parceiro, ele ele não só não só é uma experiência onde você tira uma foto, mas ele dá algumas instruções, tal, ele ele já faz uma análise ali no mesmo momento e fala se eh a foto ficou embaçada ou não, etc. Traz essa parte de dicas, enfim. E uma das três fotos, que é onde gera mais eh dificuldade, é justamente a foto do chassi, que basicamente é um código que fica salvo na na lataria do carro, em algum lugar assim. E é um problema porque não é uma padronização. Então o código do chassi, ele não tá no mesmo lugar de todos os carros. E é muito comum, né, se a gente perguntar para quem tem o carro aonde está o código de seu chassia, a pessoa não receber. Mas eh a também faz parte dessa experiência do parceiro ele ajudar nesse processo. Eh tem alguns motivos de por que que a gente precisa do do chassi, que é existe um problema quando o carro ele tem o chassi eh que não tá visível, ele tá rasurado ou coisas nesse sentido.  
   
 

### 00:10:29

   
**Eduardo Costa:** Eh, é um carro que perde valor ou até mesmo ele fica inviável de ser comercializado. E a gente tem que lembrar que nesse produto, quando a gente empresta um dinheiro pra pessoa e tem o carro como garantia, se a pessoa não pagar o empréstimo ou uma das opções da Acreditas é o processo de retomada. Ou seja, eu acredito ela tem direito judicialmente de pegar esse veículo para ela e aí comercializar ele no mercado. E aí, se a gente aceita um veículo nessa operação que ela tem um problema de estrutural ou até mesmo o carro pode estar perfeito, mas se no chassi ele tiver eh sei lá, rasurado, não é nem por intenção, mas é às vezes é pelo tempo e tudo mais, e já é um carro que, enfim, você não consegue transferir documentação e tudo mais. Então, eu acho que esse é um dos motivos do porque a gente ainda pede a foto do chassi. mesmo sabendo que em termos de experiência é péssimo assim, porque é onde o cliente tem mais dificuldade em tirar foto. quer falar aí,  
**Andre Da Silva Cardoso:** Fala, Rodolfo.  
**Eduardo Costa:** Rodolfo?  
**Rudolfo Borges Oliveira:** rapidão. Eh, você comentou que o parceiro não dá nenhum tipo de retorno, né, sobre a análise do do da coleta, mas a ele ele pelo menos dá um indicativo assim de possibilidade de fraude, um percentual, alguma coisa ou nem isso?  
   
 

### 00:11:58

   
**Eduardo Costa:** Então eu preciso confirmar quais são todos os dados que ficam disponíveis. Nessa documentação não tem, mas o o que que é feito, né? Quando finaliza o processo, eh, tem um documento que ele fica anexado no backofice,  
**Rudolfo Borges Oliveira:** Tá.  
**Eduardo Costa:** que esse documento é o que o parceiro disponibiliza. Talvez até saiba mais, porque acho que isso acontece também em Altofim, tá? Eu sei que Autofim trabalha com um parceiro só,  
**Erika Miwa Takahama:** ส  
**Eduardo Costa:** não com os dois. Mas você sabe dizer mais sobre o que tem de fato no retorno?  
**Erika Miwa Takahama:** Eh, eles não utilizam nada. Eh, mesmo que tem mesmo esse documento de de meio que laudo,  
**Andre Da Silva Cardoso:** Inclusive  
**Erika Miwa Takahama:** mas ele só fala se, tipo, a imagem foi anexada ou não com sucesso. Assim, não tem nenhuma eh tratativa sobre isso. E aí os analistas,  
**Andre Da Silva Cardoso:** uma da Perdão,  
**Erika Miwa Takahama:** perdão,  
**Andre Da Silva Cardoso:** perdão, perdão. Continua, continua,  
**Erika Miwa Takahama:** é só falar que os analistas entram cada um na plataforma de Autovist e tem que ficar verificando um por um todas as  
**Andre Da Silva Cardoso:** continua.  
   
 

### 00:12:53

   
**Erika Miwa Takahama:** imagens.  
**Andre Da Silva Cardoso:** era tava no plano de release desse ano, justamente melhorar a autovistoria para que para tirar justamente do que como você falou, Eduardo, de uma das maiores pontos de fricções do do da esteira, né? Era uma ideia da gente automatizar o máximo possível, obviamente agora vai mudar, mas isso aí agora com alto fim.  
**Eduardo Costa:** É, é, é isso que a Errica falou, assim, por mais que a gente recebe um aviso do parceiro dizendo: "Olha, a vistoria foi feita, esse as imagens, o laudo, PDF, não existe uma automatização para isso ser inserido no backoffice e outro sistema. Hoje os consultores eles manualmente eles têm que abrir o site do parceiro, pesquisar, ter acesso às fotos.  
**Andre Da Silva Cardoso:** M.  
**Eduardo Costa:** Eu acho que eu acho que eles que fazem manualmente, eles baixam o PDF, eles inserem manualmente aqui no, pelo menos em AutoC, no portal de operação. Então a experiência é bem ruim assim, né? Tipo, ela é e assim esse componente e essa experiência, isso que foi feito assim, 80% do que tem aqui foi feito em 2020 e desde então muito pouca coisa foi evoluída, né? Então não teve mais uma priorização. Então por isso que dá essa impressão mesmo que tá pela metade, sabe?  
   
 

### 00:14:20

   
**Eduardo Costa:** Beleza, ter um processo de que de notificação, tal, de criação, mas ainda tem muita coisa manual que é feita. E aí no passado já teve conversas de se o parceiro ele só trata da experiência em si, não é ele que de fato faz análise automática e tudo mais. Será que a gente de fato precisa ter um parceiro para isso? já se cogitou da própria Acreditas fazer isso, mas eu acho que nos dias atuais eu acho que isso nem seria cogitado assim.  
**Andre Da Silva Cardoso:** M.  
**Eduardo Costa:** Acho que qualquer coisa que foge muito do core da empresa, que é a experiência do do empréstimo em si e principalmente inteligência de crédito, de fraude, não vai ser priorizado porque não é o coro da da empresa.  
**Rudolfo Borges Oliveira:** Entendi. Mas eu perguntei,  
**Andre Da Silva Cardoso:** Sì.  
**Eduardo Costa:** เอ  
**Rudolfo Borges Oliveira:** eu perguntei mais para tentar conectar com projeto de trust, né, de de tentar se tivesse algum tipo de informação eh eh informação válida nesse documento, né, que ajudasse ali a a alimentar a decisão, poderia passar pelo OCR e extrair essas informações e alimentar diretamente o sistema, né? Mas já que não tem nada, não faz sentido também.  
**Eduardo Costa:** É, acho que tem muita oportunidade de melhorar esse processo, mas pelo menos eh na verdade ao longo dos anos a eu vi que a gente tem investido mais em deixar de fazer a vistoria do que melhorar a vistoria, né?  
   
 

### 00:15:41

   
**Rudolfo Borges Oliveira:** Ab.  
**Eduardo Costa:** Então, aumentar a isenção. Então, por exemplo, esse parceiro aqui, Car Big Data, que é usado em Autoequity, ele é um parceiro que eu não lembro muito bem, acho que ele tem parcerias com com empresas de pedágio, tipo sem parar, e ele conseguiria eh identificar se tem veículos sendo usados e disponibilizar fotos, enfim, tem várias ideias aí que de outras formas,  
**Andre Da Silva Cardoso:** M.  
**Eduardo Costa:** mas até hoje a gente não pode pegar todas as operações e simples simplesmente não fazer a vistoria. Então, para uma parte delas vai vai passar por esse fluxo. Eh, bom, aqui tem tem um fluxograma de todas mini etapas que são feitas em vistoria. Lembrando que isso aqui é uma visão de aut, tá? Então, em alto fim vai mudar, é mais simplificado. Eh, que mais? Aqui tem todo um processo manual que o pessoal faz, né? Então, que eles falam, quais são os dados que eles fazem análise, que eles olham as fotos. Então, até, por exemplo, hoje faz parte desse time consultar débitos manualmente na ZAP, então é algo que também não tá automatizado. Isso aqui não faz parte de vistoria, já é um processo de análise do veículo, né? historia só um pedaço, mas aqui a gente só deixou o passo a passo porque na pelo menos para operação de autoecity, quando fala vistoria, isso inclui essa parte de fotos com parceiro, mas tem outras coisas também.  
   
 

### 00:17:19

   
**Eduardo Costa:** Eh, tem essa gravação que é de agosto de 24, que na época foram feito algumas gravações que o pessoal chamou de lado a lado, que o pessoal marcava com uma pessoa de um time de operação e aí uma hora ele mostrava tipo tudo que ele fazia, passo a passo, tal. Pode ser que ainda tenha bastante coisa muito parecida. tem alguns materiais adicionais que ele fala específico de um parceiro, de outro, fala do chassi, de foto e tudo mais. Eh, hoje, ah, não, acho que acho que isso aqui tá mais para frente sobre o uso dos 10 parceiros aqui. Ele fala da experiência de autoec quando é criado. Blá blá blá. Bom, aí sobre o componente, né, como eu disse, ele já tem aí seus mais de 5 anos, mas acho que tem umas partes positivas dele. Eu acho que desde que ele foi criado, ele já foi criado pensando em eventos. Esse aqui é um exemplo de contrato. Eu acho que um dos problemas que tem nesse componente é a parte de IDs, que ele tem um monte de ID. Ele tem o ID próprio, né, que ele é gerado como se fosse de plataforma, mas ele foi criado inicialmente baseado em um ID antigo de auto que se chamava application ID. Aí depois foi expandido para aceitar o application ID, que é o padronizado entre os produtos.  
   
 

### 00:18:43

   
**Eduardo Costa:** Então meio que você pode usar os dois ou você tem que formar os dois. Então, eh, mas assim, eu não, esse não, esse componente ele não é algo você fala, putz, ele foi feito só para um produto, ele tá eh atrelado ao monolito, etc. Não, ele ele não tem uma dependência forte com outros sistemas do produto. Só tem aí um detalhe outro sobre um ID que ele recebe que pode ser generalizado. E até um um exemplo de que hoje ele pode ser expandido é que ele já tá sendo usado por dois produtos que t ecossistemas bem diferentes. Tem um problema que ele salva os dados todos internamente, né? Então, por mais que ele tenha aqui uma referência ao Personed, ele salva dados internamente de o nome da pessoa ou o CPF, não seria necessário. O mesmo vale para veículo. Então, eh, ele ele ele recebe os dados abertos de veículo, ele salva os dados. Então, talvez uma melhoria seria ele ter a só uma referência para um asset ID, né? Ele não precisa guardar esses dados. E aí hoje tem alguns status que eles representam meio que o ciclo de vida de uma vistoria.  
**Andre Da Silva Cardoso:** Ah.  
**Eduardo Costa:** Então, desde que ela é criada até quando ela é realizada, que tem as fotos, aí tem o processo que quando ele é validado, né, que hoje é feito aqui pelo time da Acreditas, quando é aprovado, recusado, então tem meio que um fluxo interno.  
   
 

### 00:20:15

   
**Eduardo Costa:** E também, como eu falei, ele desde o começo ele já nasceu com vários eventos que representam eh como se fosse essa máquina de estado, né, essas transições. Então aqui tem um desenho mais ou menos da ordem que as coisas acontecem, desde criar até finalizar. E para cada uma delas tem um evento atrelado. Aqui fala dos end points da PI. Como eu falei, as atualizações da vistoria, como elas acontecem no ambiente do parceiro, a gente recebe eh notificações via web hooks, né? são de points que estão públicos aqui. E hoje também tem uma feature flag lá no flagsmit que ele ele determina a porcentagem de uso entre os parceiros, né? Inclusive tem uma regra diferente que por padrão autoect usam 8020 priorizando ao autovist. Já auto fim ele foi feito para usar só autovist. Então o time lá de operação ele não conhece ele a a planetum, então não cai usado. Tem uma questão contratual que a gente precisa manter o mínimo de requisições com a planetum, por isso que tem esse percentual de 20. E também o pessoal não se sente muito confortável e não ter o backup, né? Há um tempo atrás a gente já teve problemas com um sistema ou outro e a gente fazia o chaveamento. Eu não sei se ainda acontece, né?  
   
 

### 00:21:34

   
**Eduardo Costa:** Mas de toda forma, hoje o sistema ele ele consegue trabalhar com os dois, ele já faz essa abstração já. Aqui é o vídeo que eu tinha mostrado. Aqui tem um dashboard no Data Dog que ele foi criado h alguns anos, mas eu acho que ele tá funcionando aí. Então, até o que eu tinha comentado, né, a gente tem 94% de vistorias de auto equity e só 6% de autofim, a grande maioria de alto fim e tal. E ele tem alguns dados aqui e tal dos dos web hooks que ele recebe que dos eventos, os web hooks que os parceiros recebem, que eles enviam. A gente recebe muito mais detalhamento do andamento da vistoria da autovista. É só ver eh a variedade de web hooks que chegam, né? enquanto que na Planetum hoje a gente tem algo bem reduzido, só que issos são os que estão mapeados. A gente chega a receber outros que como a gente não mapeou, a gente descarta. Então também é uma coisa histórica e antiga que teria que ser revista, né, para conseguir ter uma visão melhor quando é feito com esse parceiro. Ah, mas eu acho que no geral é isso. Eu, por mais que essa é uma documentação que tem mais de um ano, mas eu acho que ela tem bastante informação aí sobre não só sobre o componente de vistoria, mas o que é a vistoria do ponto de vista de produto e até uma aplicação sobre dentro de Autoe como ela funciona, tal.  
   
 

### 00:23:07

   
**Eduardo Costa:** Então aqui na na página de user account, eu deixei o link para essa listoria e tem uma segunda aqui que fala de uns a parte do dos status de um dos parceiros específicos. Talvez tenha outras documentos no Conference que tá para reaproveitar, mas eu acho que esse já ajuda bastante inicialmente. Alguma dúvida sobre essa parte de vistoria? M. Inclusive, quando o pessoal fala de, ah, vai ter que ter um componente, eu nem sei o que que seria esse componente, sabe? Talvez é ele mostra os o status atual da vistoria, ele talvez ele já deveria automaticamente ler as fotos, criar os dados, talvez é algo assim, sabe?  
**Andre Da Silva Cardoso:** Eu tava pensando mais nisso aqui. Como é que a gente vai transformar isso ou montar isso como um componente, né? Essa aqui é a minha ideia. né? Mas é é uma discussão pra gente  
**Eduardo Costa:** É porque todos esses dados de foto, resultado, status, isso é algo que tem mais valor internamente num backofice do que pro usuário que tá tomando empréstimo. Pro usuário que tá tomando empréstimo, ele tem que em algum momento na na experiência da BU ter acesso ao link, né? E hoje obrigatoriamente isso acontece no fora da Creditas, né? No sistema do parceiro.  
**Andre Da Silva Cardoso:** Угу.  
   
 

### 00:24:37

   
**Eduardo Costa:** Uma vez que ele tem esse link, faz a vistoria, ele só precisa saber, tipo, tá feito ou não tá feito, né? Esses detalhes aí da foto, do laudo é ino, né? pro cliente.  
**Rudolfo Borges Oliveira:** E o status da perdão.  
**Erika Miwa Takahama:** Não pode falar.  
**Rudolfo Borges Oliveira:** Só rapidão.  
**Andre Da Silva Cardoso:** Да.  
**Rudolfo Borges Oliveira:** E o status da vistoria ali tem algum lugar que ele consiga visualizar?  
**Eduardo Costa:** Então, hoje em autoequity é bem alto nível, assim, só aparece que ele tem opção lá de o link para ele  
**Andre Da Silva Cardoso:** Так.  
**Eduardo Costa:** fazer uma depois que ele já faz o fica marcado assim, ah, você já fez a vistoria, acabou.  
**Rudolfo Borges Oliveira:** Так.  
**Eduardo Costa:** Aí se tem um refluxo, ou seja, se tem algum problema na nas fotos que ele tirou, o consultor ele consegue regerar. É o processo manual também. e ele manda novamente.  
**Erika Miwa Takahama:** É, como que o cliente recebe esse link? É por mensagem e HSM,  
**Andre Da Silva Cardoso:** WhatsApp. Eu tô perguntando, eu não sei.  
**Erika Miwa Takahama:** WhatsApp.  
**Andre Da Silva Cardoso:** Ja.  
**Eduardo Costa:** Então, hoje em autoe equity, como muita coisa acontece depois que é aprovado em crédito, o pessoal ele não costuma mandar uma comunicação só sobre vistoria, porque senão a pessoa ser aprovada em crédito, aí ela recebeu uma comunicação de crédito, aí recebeu falando: "Você precisa enviar documento, você precisa vistoria".  
   
 

### 00:26:08

   
**Eduardo Costa:** Então tem uma regra lá no no customer IO, na regra de comunicação, que ele espera a chegada de alguns eventos e ele manda uma comunicação só meio que centralizando. Ah, você foi aprovado em crédito, essas são suas condições, acesse aqui para mais detalhes. E esses são os próximos passos. Um deles é você precisa fazer abistoria, etc, etc. Aqui tem o link. Então, se eu não me engano, ele recebe por e-mail e por WhatsApp.  
**Erika Miwa Takahama:** Entendi. É, é que eu não fico, eu fico pensando se não, a componização da vistoria não deve ser tipo levar a vistoria para um webvo, né? Mas tem aquele problema que você comentou que, tipo, a experiência de fazer o vistoria é mais complicado, né? Você tem que sair ali da hora. Então, não sei como funcionaria mesmo isso. Mas quando eles comentaram, eu pensei isso na na primeiro pensamento assim.  
**Eduardo Costa:** Eu  
**Andre Da Silva Cardoso:** Nesse ponto, talvez eh vale ver essa jornada. A gente no México tá fazendo o que a gente tá chamando de microcítios, que é um link específico pro pessoal do geralmente de operações, mas a gente manda pelo WhatsApp um link pro cara fazer uma coisa específica, subir um um documento específico, subir uma informação específica.  
   
 

### 00:27:18

   
**Andre Da Silva Cardoso:** A vistoria talvez fosse isso. A gente manda um link específico para ele, ele manda as fotos e acabou, né? Algo mais pontual em vez de ficar de ser ser na sequência. Eu não sei realmente não. M.  
**Eduardo Costa:** eu nunca me aprofundei muito assim de fato o que acontece dentro do parceiro, porque até hoje eu acho muito estranho assim, eh, é literalmente tirar as três fotos dando algumas dicas de experiência e acabou, sabe? É, é muito, parece que é muito pouco assim o que a gente tem com esses parceiros, mas eu não sei, talvez tenha várias outras coisas, porque lembrando que isso aqui eu só copiei e colei, faz muito tempo que eu não paro para olhar. Existe esse fluxograma inteiro aqui só dessa etapa de vistoria que tem algumas consultas manuais, mas tem um monte de coisa, então não sei se tem algumas coisas a mais ali.  
**Erika Miwa Takahama:** Eh,  
**Eduardo Costa:** Bom,  
**Erika Miwa Takahama:** aproveitando para uma outra dúvida,  
**Eduardo Costa:** é isso.  
**Erika Miwa Takahama:** eh, perdão, perdão, eh, aquele parceiro Planetum que você falou, ele tem algum tipo de automação com backofice ou não? M.  
**Eduardo Costa:** Não é a mesma coisa igualzinho.  
**Erika Miwa Takahama:** Tá beleza.  
   
 

### 00:28:35

   
**Eduardo Costa:** Inclusive o consultor ele tem que saber, ele olha ali na no becof, ah, essa vistoria foi feita com a autovist, então eu vou abrir o site da autovist. Isso foi feito com outro parceiro, eu vou abrir o site do planetum. Então é tudo manual. Ah, uma ótima coisa, eu lembro que já teve conversas para, no caso da Autovist, ela dá um retorno do tipo realmente aprovar ou não, que eles iriam rodar algumas inteligências eh de analisar inclusive a foto e outras coisas, mas na época o pessoal falando que era muito caro, aí não quis fazer, então não sei se era só por isso, mas preferiram manter aqui. Vocês sabem se Autofim é muito parecido? Tem lá um time que olha as fotos, tal, reúne informações, aprova manualmente. Acho que é isso, né?  
**Erika Miwa Takahama:** É isso. É o que eu falei ali do do analista, toda vez que tem formalização entrar e ver as fotos, é de autofim mesmo, que eu que eu a gente acompanhou eles e eles fazem exatamente esse mesmo trabalho. Ne.  
**Eduardo Costa:** Mas assim, comparando a outros contextos desse time, como o asset em si, algumas questões ali de, não lembro o que que eles falaram que vem para cá, acho que é documento de residência, acho que tem o a parte do OTP, acho que tudo isso daí é mais prioritário do que vistoria para agora.  
   
 

### 00:29:58

   
**Eduardo Costa:** Então, não acho que vai vai aparecer algo no curto prazo sobre isso.  
**Rudolfo Borges Oliveira:** É porque agora só acho que agora só cliente gold, né? Que não tem vistoria, né?  
**Eduardo Costa:** Então, além do Gold, antes do Gold lá em Auto equity, tem um perfil que eles chamam de turbo, que ele também é isento de pistoria e tem perfil top, né, que é a pessoa já tem um contrato ativo, ela quer um valor adicional, ela tá voltando, né, é uma repetição também, não precisa de vistoria. Então tem alguns cenários, mas como eu falei, acho que se somar todas as isenções não deve chegar a 50%, então tem bastante vistoria que é feita ainda. Beleza? Eh, aí eu tinha separado aqui também alguns outros documentos que falam mais sobre componentes que são do contexto de veículo e que aí historicamente eles sempre foram meio abandonados e soltos. Mas aí agora tem uma oportunidade. Se tem um time que vai ser responsável por asset e veículo tá dentro de asset, será que esse time não deveria assumir esses componentes também? Eh, tem um componente chama veículo, literalmente veículo API. Eh, qual que é o problema, né? Vou, eu não vou ler tudo, eu só vou resumir, mas hoje a gente tem alguns produtos na Acredit que eles dependem de dados de veículo.  
   
 

### 00:31:29

   
**Eduardo Costa:** A gente tem Autoequity, a gente tem AutoFim, a gente tem CC ali, que é um um produto separado dentro de Alto Fim ou do lado ali. E a gente tem a própria parte de seguros, né, que hoje a Credit atua como um corretor, né, de seguros. Ela não é a seguradura, né? Mas para todos esses casos, obrigatoriamente eu vou ter dados de veículo. Eu vou precisar verificar se esse veículo existe e minimamente se ele é válido, qual que é o valor dele de mercado, coisas assim. Então tem um problema na Creditance Milk histórico que dados de veículo eles ficam muito espalhados. E quando eu tô falando dado de veículo, eu não tô falando de asset, ou seja, existem operações que eu ainda nem criei uma solicitação de empréstimo, eu não criei uma proposta, mas eu eu já preciso trabalhar com dados de de veículo. Eh, então, por exemplo, hoje acho que a grande maioria das pessoas vai conhecer o que é a FIP. Então, FIP é basicamente aí uma empresa onde ela mensalmente faz uma avaliação sobre o valor de mercado dos carros. Então é uma forma de ter algum parâmetro, né, quanto que vale esse carro no mercado, né, porque eh isso isso impacta na hora de a gente avaliar o crédito do cliente, né? Se o cliente tem a renda X, a renda tá comprometida em Y, o veículo que tá na operação vale Z. Então é importante ter os dados ali de valor da FIP, só que acreditas, ela também usa um um outra empresa para ter acesso a dados de veículos,  
   
 

### 00:33:07

   
**Eduardo Costa:** ano, modelo, marca atualizado e o valor de referência que é a Molicar. Eu nunca tinha ouvido falar da Molicar antes da Creditas, então acho que todo mundo que tem carro já talvez já deve ter ouvido falar da FIP, né? quanto que quanto que o carro vale tabela FIP, valor de mercado, mas a Molicar é ela é parecida, então ela é meio que um concorrente e hoje os dois são usados. Eh, e tem produtos que usam os dois, tem produto que usa um ou outro. Então, eh, existe meio que essa essa esses dados meio que espalhados, né? Eu não coloquei aqui, mas existe, quando eu falo não coloquei aqui, não tem uma página sobre, mas tem um componente bem antigo da Creditas que chama external data, que lá no passado ele era o componente que era usado para ter acesso a dados externos de fornecedores e parceiros. Ele já foi substituído por umas três versões de sistemas. Eu vou resumir que hoje o a principal ferramenta que substituiu o que Sternal Data fazia no passado é as políticas no crivo, né? que quando a gente vai constar um dado externo vai lá no cri. Então esse external data ele, isso aqui é muito antigo, tanto é que ele é em ruby, né, como linguagem de programação, então ele é dos primórdios da Creditas mesmo.  
   
 

### 00:34:32

   
**Andre Da Silva Cardoso:** Nossa\!  
**Eduardo Costa:** As coisas foram sendo retiradas, retiradas, retiradas e sobrou uma única responsabilidade desse componente que tá de pé, que é ele faz uma atualização mensal das bases da FIP Molicar. Imagine que todo mês o um carro ele muda de preço, né? Se ele se ele valia 50.000, pode ser que no mês que vê ele vale 49 ou ele vale 51. E a gente precisa ter essa base atualizada. Então esse componente ele ele tem uma rotina mensal que no dia e na hora específica ele vai lá e atualiza tudo isso e deixa esses dados disponíveis. Eh, isso é, esse processo é bem bizarro, tá? Tem na Molicar, a gente tem, a gente paga e a gente tem acesso a um API, mas na FIP a forma como a gente atualiza os dados é via Crawler no site da FIP. Então, se a FIP alterar o site, vai quebrar a integração e a gente não vai atualizar a base de veículos da FIP. Isso vai afetar produtos aí como Autofim, por exemplo. Se bem que Autofim acho que já usa bastante coisa no crio, então, enfim, mas a gente tem independências dessas bases aqui.  
**Andre Da Silva Cardoso:** M.  
**Eduardo Costa:** Então, assim, quando fala de veículo, eh, é de fato um domínio forte, por mais que ele tá dentro de tem muita coisa aqui envolvida no meio, né?  
   
 

### 00:36:06

   
**Eduardo Costa:** E bom, aí tem essa questão dessas bases de veículo que tem atualização mensal. tem um problema que eh falta uma padronização na hora de constar dados de veículo. Tem uma operação que é muito comum entre vários produtos diferentes, que é eu quero obter todos os dados desse veículo a partir de uma placa. Eu acho que hoje existem umas cinco formas de fazer isso dentro da Creditas, usando componente A, B ou C ou D ou E.  
**Andre Da Silva Cardoso:** Nossa\!  
**Eduardo Costa:** E é sempre aquela coisa, tem o mais antigo, aí tem um um novo que alguém fez com uma ideia de evolução, mas que ficou pelo caminho. Aí depois uma pessoa fez outro que ficou pelo caminho. Então, eh, e aí quando essa PEI foi criada era meio que vamos tentar padronizar e todo mundo usar ela, né? eh, ou seja, mais um desses sistemas que foi criado. E aí hoje essa PI ela tem alguns end points que você consegue obter os dados de veículo, você consegue obter os modelos de veículo, as marcas. tem uma funcionalidade aqui de similaridade que eu vou falar depois, porque hoje é muito comum nas experiências dos produtos ter a busca de dados de veículo pela placa, mas ainda ter algumas experiências ou em sistemas internos de backoffice ou em outros produtos que você não coloca a placa e a pessoa manualmente ela escolhe a marca, depois ela escolhe o ano, o modelo,  
   
 

### 00:37:31

   
**Andre Da Silva Cardoso:** Ah.  
**Eduardo Costa:** a versão e aí precisa ter uma API que tem acesso a essa base e fique listando isso, né? Hoje esses dados estão lá naquele external data que é bem antigo, né? E aí uma das ideias era que para que o external ele possa de fato ser descontinuado, tal, acho que o primeiro passo é tirar a dependência de vários sistemas com ele. Então, uma das ideias dessa PI de veículos era eh meio que padronizar o acesso a dados, o eh os pontos de integração e ele inclusive ser uma abstração para eu não ter mais acesso direto ao external data, que é um sistema muito antigo, e passar por ele. Por mais que ele no começo vai ser um proxy, mas o dia que de fato matasse esse external data, não iria impactar as beus ou se quisesse ter alguma outra regra de veículo, né?  
**Andre Da Silva Cardoso:** M.  
**Eduardo Costa:** Então, hoje já essa P ela tá sendo usada por alguns produtos. Então, tem esse desenho aqui que CC usa, o app usa, próprio asset na versão usa B2B de auto usa, tem uma P de AutoCT usa, mas apesar de ter alguns consumidores, ainda existe aqueles cenários de eh sistemas consultando dados de veículo por fluxos alternativos. Então esse é mais um sistema que ele começou, acho que tem todo um racional e boas intenções, mas ele não foi até o fim, não foi feita toda a migração.  
   
 

### 00:39:07

   
**Eduardo Costa:** Aqui fala sobre as funcionalidades que tem nessa API, então obter dados de veículo. E aí tem Jason aqui que mostra o que que retorna, né? Eh, porque tem integração que o sistema ele ele bate direto num fornecedor da Enfocar e o contrato do fornecedor que chega na BU e às vezes ela retorna, sabe, tudo pra frente, não tem nenhuma padronização. Então, pelo menos aqui meio que tem uma padronização sobre os dados, tá? Isso aqui é um exemplo de um carro e tem os dados de identificação dele, as versões, os valores e ele inclusive consegue numa única chamada retornar os dados da FIP, da Molicar. Era algo que as B tinham que fazer duas ou três chamadas para isso. Então ele meio que encapsula. Aí ele tem, como eu falei, a parte de listar marcas, aí tem um diagrama de sequência aqui. Então tudo que vem depois desse veículo API é tudo coisa muito antiga da Acredit. Todos são sistemas que eles têm que morrer. Então, a ideia da dessa pera é justamente ela ter acesso a esse monte de coisa antiga e velha e as basar de se integrar com esses esses componentes antigos. Aí tem estágio de marcas, estágio de bom, tem algumas operações aqui que tem os diagramas, tá? Explicando os modelos, tal.  
   
 

### 00:40:28

   
**Eduardo Costa:** Tem uma feature recente, pelo que eu vi, foi feita um pouco mais de um mês aí por Autoec busca de veículos de similaridade. Eu confesso que eu não eu não parei para entender o que é isso. Isso aqui eu copiei de um, acho que era de uma tarefa falando gira de um épico, eh, busca de veículos por similaridade. Bom, eu não vou tentar entender aqui, mas enfim, é algo que o então assim, é uma PI que o pessoal tá usando, tá tá migrando fluxos para ela e tá ainda colocando algumas coisas ali, né? Eh, como eu disse aqui no começo, uma coisa que é uma dor muito grande, é a falta de, deixa eu ver iso daqui, padronização de atributos de veículo. Então, às vezes, para os sistemas saberem se o veículo é um carro ou uma moto, como cada sistema tá fazendo de um jeito diferente, iso essa regra tá muito espalhada, tal. Então, tem vários objetivos aqui que essa PI poderia resolver. Bom, beleza. Bom, acho que é isso. Tem, não sei se ficou um pouco claro, mas eh já teve algumas dúvidas do tipo, pô, mas será que todas essas coisas de veículo não deveria estar dentro de asset? Mas eu pessoalmente acho que são coisas meio que separadas, sabe? Eu acho que AS tá muito mais ali para eh armazenar dados de garantias e ele vai ter guardado esses dados, mas esse nível de detalhe de tabela FIP, molecar, processo de atualização, padronização de nome, atributos, etc.  
   
 

### 00:42:25

   
**Eduardo Costa:** Não sei. Mas isso acho que é uma é um ponto ainda a ser discutido, sabe? quanto faz sentido manter uma uma PI só de veículo isso que tá em cidd, porque se isso for para a gente tem que lembrar que se a gente quiser centralizar dados de móvel e inteligência vai paraa também ou deveria ter um sistema que ter inteligência do da parte de móvel, né? Não sei. Mas é isso, dado que contexto aqui vai ser asset e veículo é um asset e acho que tem esse serviço aí. É um serviço que não dá problema, tá? ele é usado dentro dos sistemas, ele tem pouca mudança, mas eu acho que é pelo menos válido dar esse essa primeira introdução, vocês saberem que existe e mas aí com o tempo vai evoluindo nas discussões e para entender qual que é o futuro dela também. Alguma dúvida?  
**Rudolfo Borges Oliveira:** Beleza.  
**Eduardo Costa:** M.  
**Rudolfo Borges Oliveira:** Так.  
**Eduardo Costa:** Tá, eu vou falar mais três minutinhos, a gente já termina que é tem mais dois componentes aqui que é a mesma coisa, são componentes que são usados do contexto de veículo, são componentes que estão abandonados há anos e talvez faça sentido ficar aqui dentro, mesmo que nada seja feito, já é um componente que ninguém tá fazendo nada, mas eh acho que tem a são componentes que tem que ser descontinuados, etc.  
   
 

### 00:43:52

   
**Eduardo Costa:** Como eu falei, uma das operações que são mais feitas, principalmente em topo de funil, ou seja, logo no começo ali do cadastro de uma solicitação, é você buscar dados de veículo para uma placa. Hoje tem esse componente que é muito antigo. Ele, pelo que eu tirei lá no GitHub, ele foi feito em 2021. E ele também ele é usado ali indiretamente porque muitas vezes a a Bu nem sabe que vai bater nele. Eh, ele é usado por vários produtos. Ele é um componente que basicamente ele se integra com fornecedor externo, que é enfocar com o único objetivo de realizar essa operação aqui, mandar a placa e obter alguns dados, né? Esse aqui é um Jason de exemplo de como os dados são retornados do parceiro. Eh, ele retorna os dados ali da da Micar, eh, ele retorna dados da FIP, mas ele não retorna o valor da FIP. Isso é muito ruim. É uma consulta barata, então ela é usada em topo de funil, que é quando a gente não fez nenhuma regra para descartar ou não um cliente. Então, tem uma volumetria alta até. e pelo fato de ter uma volumetria alta, que hoje tem alguns produtos como Autoquity, que não usam alguma solução no crivo, que normalmente é o processo mais comum de você ter acesso a um dado de um fornecedor, porque usando o crio, a gente teria um custo maior, porque toda vez que usa o crio, a gente paga.  
   
 

### 00:45:25

   
**Eduardo Costa:** E como é o momento que tá público, a gente não fez nenhuma validação, alguém pode até fazer um, sei lá, construir um sistema baseado nessa nossa integração, né? Porque não tá autenticado, não tem nada, não faz muito sentido de bater direto do crio. Então, por isso que ainda tem sistemas que batem direto num parceiro através desse componente. Ele é bem antigo, ele foi feito em JavaScript, ele está em JavaScript, ele não está em Typescript, ele está em JavaScript. Não sei porquê, acho que tá atualizado lá na versão do Node, etc. E só uma curiosidade que não sei por, mas quando esse componente ele nasceu, ele se chamava olho no carro. Eu sei que até hoje existe um site que se chama Olho no Carro, que ele justamente faz consultas veiculares pela placa. Então eu não sei se no começo o pessoal ele era tipo um adapter para esse fornecedor ou esse site e aí depois o pessoal mudou para enfocar e não criou outro projeto, só renomeou o projeto no GitHub, mas não mudou o banco de dados, né? Que isso sempre acontece. Então se um dia vocês precisarem ver o banco de dados, o banco de dados chama olho no carro. E aqui acho que até entrega componente mais antigo que eu pus ali em cima, 2019. É isso.  
   
 

### 00:46:46

   
**Eduardo Costa:** É mais uma das velhaas da Creditas aí que a integração que ele faz é via e tal, mas bom. Aí depois quando precisar acho que tem links de outras coisas aqui para vocês consultarem. Acho que é isso. Tem um negócio de zapei aqui, mas acho que nem vale passar. Se se alguém tiver curiosidade depois só ver esse link aqui. Abre. é um é um componente que talvez possa fazer sentido, tá aqui também. Mas é isso. Acho que quando a gente fala de asset, eu trouxe aqueles pontos e aí quando fala de veículo, esses são APIs que eu lembro que tão espalhadas na crítico. Então, acho que a principal aqui é a vistoria. E eu daria bastante importância para esse API de veículo para entender como ele é hoje e talvez definir o objetivo de como ele vai evoluir esse  
**Rudolfo Borges Oliveira:** Beleza.  
**Eduardo Costa:** componente. Bom, é isso. Se tiverem dúvidas depois aí sobre alguma coisa desses temas, etc., podem me procurar. Mas por mais que eu mostrei um monte de coisa, um monte de componente, eu não acho que são coisas que vocês vão parar e mexer nisso e tal. Acho que as prioridades vão ser outras coisas. É só para pelo menos ter uma ideia de que ele existe ali. Talvez algum dia alguém vai falar: "Olha, esse componente aqui é de vocês, não é?"  
**Samuel Cezar Da Silva Chagas:** Boa.  
   
 

### A transcrição foi encerrada após 00:48:18

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 jun. 10, 2026

## Brainstorm Modernização Arquitetura HE

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Rebecca Alvarez](mailto:rebecca.alvarez@creditas.com.br) [Miguel Costa](mailto:miguel.costa@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com.br) [Karoline Benatti](mailto:karoline.benatti@creditas.com) [~~Gabriela Marques~~](mailto:gabriela.marques1@creditas.com) [~~Renan Santos~~](mailto:renan.santos2@creditas.com)

Anexos [Brainstorm Modernização Arquitetura HE](https://calendar.google.com/calendar/event?eid=MXU1c2NnZ2psNzhtZ3Y1am40aDNjZ2o3b20gdGF0aWFuYS5ub2d1ZWlyYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?usp=drive_web&tab=t.tmo6josq7agz) 

  
  

### Resumo

Reunião definiu arquitetura modular para Home Equity e consolidou centralização de cálculos visando eficiência operacional.  
  
**Arquitetura modular e dados**  
A nova arquitetura adotará componentes modulares compartilhados e centralizará dados para eliminar inconsistências. O Camunda deixará de ser utilizado como orquestrador na nova solução tecnológica.  
  
**Otimização da experiência usuário**  
O foco será na redução de fricção via senhas de uso único e melhorias na calculadora de ofertas. O sistema passará por otimizações para evitar recarregamentos constantes.  
  
**Estrutura do Hub operacional**  
O Hub funcionará em 2 fases para organizar o processo e aumentar a transparência visual. Implementará isenções automáticas para perfis de baixo risco, otimizando o fluxo de aprovação.

  
  

### Próximas etapas

  - \[O grupo\] Mapear Dores: Mapear os pontos de dor operacionais e da jornada do cliente em Home Equity. Identificar quais dessas dores já estão contempladas no projeto de Auto Equity.
  - \[O grupo\] Realizar Pesquisa Usuários: Executar uma pesquisa com usuários para validar as decisões de experiência sobre a apresentação de taxas. Analisar o comportamento do cliente durante as etapas de simulação e envio de documentos.
  - \[O grupo\] Realizar Benchmark Mercado: Conduzir um estudo comparativo com o mercado para identificar práticas de experiência em produtos de crédito. Utilizar as descobertas para embasar o desenvolvimento da nova arquitetura.
  - \[O grupo\] Corrigir Problema CTA: Investigar e corrigir a falha no botão que redireciona o usuário para consultores em vez de realizar a tarefa de envio de documentos. Garantir o correto funcionamento dos componentes de interface.
  - \[O grupo\] Investigar Integração Cartórios: Conversar com o time de operações e com a Maria para verificar as possibilidades de integração automatizada com cartórios. Avaliar o status da disponibilidade técnica dessas APIs.
  - \[Tatiana Nogueira, Carol\] Desenhar jornada feliz: Criar o fluxo ideal e o caminho feliz para o usuario dentro da plataforma. Realizar o desenho para servir de base para as discussoes futuras do grupo.
  - \[Tatiana Nogueira\] Mapear cenarios complexos: Estruturar os cenarios mais complexos e listar as dores associadas a eles. Preparar este material para posterior validacao e discussao com o grupo.
  - \[Tatiana Nogueira\] Definir perfil gold: Estabelecer os criterios para o perfil gold do auto equity. Preparar a defesa desta definicao junto a equipe de politicas.

  
  

### Detalhes

  - **Introdução ao projeto de Home Equity**: Tatiana Nogueira introduziu o novo projeto de modernização de arquitetura para Home Equity, com foco em iniciar o discovery e mapeamento para desenvolvimento no Q4 ([00:00:00](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.gk9p3hs2b6oo)). A estratégia visa aproveitar cerca de 80% da arquitetura do Auto Equity, compartilhando componentes como biometria, documentoscopia e o Hub, mantendo um design desacoplado, modular e omnicanal ([00:01:16](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.gj51fbhfp1p1)).
  - **Conceito e funcionalidade do Hub**: O Hub foi apresentado como a solução central para dar transparência ao cliente, exibindo todas as etapas do processo em uma timeline visual. A ferramenta visa resolver a dor do refluxo, permitindo que o cliente seja direcionado para resolver pendências através do "next best action", embora existam desafios em aterrizar esse status visualmente em todos os canais ([00:02:33](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.qwmy3kdqsoje)). A equipe planeja integrar agentes de inteligência artificial para fornecer status de pedido e oferta até o Q4 ([00:03:42](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.1bbsu3ow80ny)).
  - **Centralização e desafios de dados**: A equipe identificou que a dor atual de não conseguir consultar status de pedidos ocorre porque as informações estão distribuídas entre o Camunda e o core. Tatiana Nogueira ressaltou a necessidade de centralizar esses dados para que as melhorias feitas no Auto Equity possam ser aplicadas ao Home Equity, abordando dores operacionais antigas, como dados cadastrais desatualizados (e-mail e celular) e a dificuldade de converter leads recusados em aprovados ([00:06:09](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.8fn4b8vow79v)).
  - **Jornada do usuário e foco no Lead Form**: A estratégia atual foca em atuar de "crédito para frente", mantendo o Lead Form como está por enquanto ([00:09:52](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.w04eicay2rtn)). Tatiana Nogueira e Carolina Gancev discutiram a bifurcação da jornada entre a análise de crédito e o envio de documentos, enfatizando a importância de definir o "momento aha" do usuário para mantê-lo engajado após o preenchimento dos dados iniciais ([00:10:49](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.82krk5oe7te6)) ([00:13:16](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.4kro2m6xc70n)).
  - **Otimização de performance e experiência**: O sistema atual enfrenta gargalos de performance, com chamadas de API que levam até 5 minutos e múltiplos recarregamentos, o que prejudica a retenção dos usuários. Houve um consenso sobre a necessidade de otimizar a análise de políticas para reduzir o tempo de resposta e permitir que o cliente visualize a oferta de crédito mais rapidamente, evitando a necessidade de constantes login/logout ([00:18:48](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.glv040b16y9u)).
  - **Inteligência na calculadora e taxas**: Foi discutida a necessidade de maior inteligência na calculadora de ofertas, pois as versões atuais são consideradas "frias" e inconsistentes, mudando resultados conforme o input de prazos e valores ([00:21:05](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.i1ae2tpqg7kf)). A equipe concordou em centralizar os cálculos no "pré" para garantir que os limitadores da política de crédito sejam respeitados e que a proposta apresentada seja mais assertiva para o cliente ([00:22:13](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.b4e4y5sb7svd)).
  - **Pesquisa de usuário e benchmarks**: Olívia Gabardo sugeriu organizar uma pesquisa com usuários e realizar benchmarks de mercado para validar as decisões de experiência, incluindo a exibição de taxas e a eficácia dos CTAs atuais, que demonstraram problemas de configuração em testes recentes ([00:23:18](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.myoy4pne37g)). A equipe destacou que o design atual dos CTAs pode estar levando a fluxos incorretos, como direcionar para consultores em vez do envio de documentos ([00:24:43](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.fr8mxr2habj)).
  - **Autenticação e uso de OTP**: Para reduzir a fricção do login, Tatiana Nogueira propôs a implementação de senhas de uso único (OTP) e o uso de refresh tokens, visando evitar que o cliente precise recriar a conta ou realizar login repetidas vezes. Essa medida também visa validar e atualizar os dados de contato do cliente, resolvendo problemas de cadastros incorretos que impedem o contato futuro ([00:25:59](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.esd1azsv7g1g)).
  - **Automação e política de isenções**: Tatiana Nogueira propôs criar uma política de isenção automática para perfis de baixo risco, como imóveis de até R$ 1 milhão com LTV de 20%, permitindo que avancem no fluxo sem enviar todos os documentos manualmente ([00:31:48](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.4sdetrp73ej7)). O objetivo é otimizar esse "caminho feliz" para o desenvolvimento no Q4, utilizando o orquestrador para direcionar automaticamente o que é necessário para cada perfil de cliente ([00:33:03](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.aj93rnvs0cil)) ([00:35:34](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.xi8jzotmvtna)).
  - **Integração com cartórios e automação de documentos**: Foi discutida a possibilidade de integrar sistemas com cartórios para evitar a solicitação de documentos (como matrículas) que já podem ser obtidos via busca automática. A equipe ressaltou a necessidade de alinhar com o time de operações para viabilizar essas integrações, reduzindo a burocracia que hoje obriga o cliente a realizar ações desnecessárias ([00:34:20](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.v13tpesxed7i)).
  - **Usabilidade do Hub e organização das etapas**: A equipe debateu como organizar a timeline do Hub para não sobrecarregar o usuário com uma lista excessiva de 18 tarefas ([00:42:50](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.g9pzsh3v2mco)). A decisão foi focar em um design modular, onde as etapas aparecem conforme a necessidade, garantindo que o cliente sempre saiba onde está e quais os próximos passos, sem perder a visibilidade do processo total ([00:46:10](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.okhlkucsen3b)) ([00:48:19](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.6l82bfvzzmhk)).
  - **Fases do processo no Hub**: Ficou estabelecido que o Hub terá duas fases principais: a primeira, focada em dados e documentos para a obtenção da oferta final; e a segunda, focada no fechamento e contratação ([00:54:46](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.vdvbf6pv5ma9)). Tatiana Nogueira e Carolina Gancev definirão os desenhos para o "cenário feliz" e o "cenário complexo", focando em criar uma jornada contínua onde o cliente pode ir e voltar sem perder o engajamento ([00:55:51](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.12tms8ua2mib)).
  - **Estratégia de perfil para Auto Equity**: Tatiana Nogueira propõe focar no "perfil ouro" para o produto de \*auto equity\* como forma de reduzir o atrito na jornada do cliente. Esse perfil, que não exige vistoria nem comprovação de renda ou residência, precisará ser defendido junto à área de política da organização ([00:59:07](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.17447jhm95ul)).
  - **Ferramentas operacionais e Portal de Operações**: Tatiana Nogueira esclarece que o Portal de Operações (MDO) já existe e será reutilizado no fluxo de trabalho. Adicionalmente, será implementada uma ferramenta de "decisões assistidas", inspirada no modelo de \*home equity\*, que servirá como um gerenciador de tarefas para analistas e consultores. O sistema integrará processos automatizados e manuais, funcionando também como uma ferramenta de CRM para a gestão da carteira ([00:59:07](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.17447jhm95ul)).
  - **Integração de sistemas e arquitetura**: Tatiana Nogueira confirma que a nova solução se conectará ao sistema Zorra. Foi decidido que a utilização do Camunda como orquestrador será encerrada na nova arquitetura ([00:59:07](https://docs.google.com/document/d/1F8uioRc1E3keolB1x0KjUTD4dKbia6etaAAQdwGyVJg/edit?ouid=108913238464406425154#heading=h.17447jhm95ul)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=b4SPIJQ5Q_e8bcm2LR8ODxIOOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 10, 2026

## Brainstorm Modernização Arquitetura HE - Transcrição

### 00:00:00

  

**Tatiana Nogueira:** Eh, eu não consegui fazer ele ele Bom dia. Ele funcionar, ele pegar um lead para eu poder Ah, sim. E aí, e aí eu travei nessa parte e não mexi de novo, né? Oi, bom dia. Mas eu tô plenamente confiante que assim, se eu conseguir resolver, aprender como faz essa parte, que eu acho que eu consigo sozinho migrar esse analisador e colocar ele dentro do portal de pedaços, tá? Acho que falta a Rebeca. Fala, falta a Rebeca. Oi, tudo bem? Por favor. Oi, Ali.

**Olívia Gabardo:** Oi, pessoal.

**Tatiana Nogueira:** A sua cama tá a cama.

**Olívia Gabardo:** Bom

**Tatiana Nogueira:** Falei, ó, tô conseguindo aqui ter.

**Olívia Gabardo:** dia,

**Tatiana Nogueira:** Você viu? Gostei. Gostei. Mostra a importância da da área. É, vamos lá. é assunto novíssimo aqui. Então a gente puxou esse papo eh de modernização da arquitetura para eh home equity. Então, a gente tá bem fado em auto equity e a ideia a gente já começar um discovery, um mapeamento aqui para home equity para no final de do ano ali em Q4 a gente já começar a desenvolver coisas para home também.

  
  

### 00:01:16

  

**Tatiana Nogueira:** Só que quatro, só que quatro. Eh, mas assim, a ideia é que seja mais rápido o desenvolvimento, porque o que a gente tá fazendo para Auto vai servir para home, eh, vai, não sei se 80% das coisas, eh, a gente não tem visibilidade ainda, mas, por exemplo, biometria, documentoscopia, tudo hub. Eh, então a gente pode compartilhar com vocês, mas aqui é mais um bate-papo mesmo pra gente entender assim eh o que que tem de oportunidade pra gente eh trazer nessa nova arquitetura para para homecut, né? Então, acho que da parte de eh de arquitetura em si, é o mesmo que a gente faz, né? Então, desacoplado core, eh, a jornada não precisar ser sequencial, ela poder ser modular, ser omn. Então, o cliente quer começar eh quer começar no site, depois quer terminar com a gente de a pode ser, né? Então, eh, acho que é legal a gente já compartilhar esses grandes pilares que a gente tá trazendo, eh, que daí foi o que eu falei um pouquinho, se você quiser falar melhor da parte de arquitetura, mas falando de negócio que a gente tá olhando para Romecut, é muito focado em estimular autoserviço, eh, evitar refluxo, eh, e o que não der para evitar, a gente possibilitar o cliente resolver via autoserviço.

  
  

### 00:02:33

  

**Tatiana Nogueira:** E aí, aí que entra hub, que é aonde o cliente vai ter visibilidade de todas as etapas e poder lá ser direcionado para resolver esse refluxo sem defender. A gente vai dar visibilidade pro cliente e todos. É tipo, por exemplo, é, a gente tá resolvendo essa dor, é uma dor em todos os produtos hoje. A gente tá resolvendo em Autoex, trazendo uma nova r de documentos, que é aquela parte onde a pessoa sobe, né, os documentos, porque eu eh hoje a pessoa fica muito perdida ali, tanto em home quanto em alto. Então lá vai ter uma timeline onde a pessoa consegue ver que etapa que ela tá, qual é o próximo passo, a gente consegue trabalhar no head da página o next best action, que é se tem um refurso, a pessoa precisa reenviar um documento ou enviar um novo documento. Então esse é um primeiro ponto. Ainda não estamos descobrindo como isso aterriza em outros canais. Por exemplo, a pessoa abriu um lead num parceiro, entrou na experiência web de home, saiu, voltou no ainda não tá aterrizando esse status do pedido no de maneira visual, como uma timeline. Essa é a timeline lá do da carinha da hub, tá? Essa vai ser a carinha da nova hub. Então, tem todas as etapas.

  
  

### 00:03:42

  

**Tatiana Nogueira:** a gente fez um trabalho super extenso paraa validação dos status também. Então esse validá de análise, aguardando a gente fez eh muitos testes de usabilidade para entender qual era a melhor forma de falar as coisas, né, ali pras pessoas. No topo da página a gente trabalha o next com CTA grande para que a gente consiga fazer a pessoa resolver refluxos, né? E aí se você passar, tá, por favor. Opa tá. Eh, no próximo slide a gente tem aqui um pouco do trabalho que a gente fez para entender os refluxos, né? A gente entendeu que existem três ações, que é refazer uma tarefa, resolver uma divergência ou realizar uma nova tarefa e a partir isso é alto, às vezes é alta, mas se aplica para home, entendeu? É só a gente eh pegar os refluxar e vai customizar. Então a hub é uma das soluções para dar visibilidade do processo. Quais são outras soluções? da multicanalidade. Então, lógico, a o desenvolvimento de agentes de a que com certeza no primeiro momento não vai ter, mas depois a gente com certeza vai ter o para aterrizar essas dúvidas, esses pedidos. E lá no appisa numa timeline, mas a gente com certeza até F4 já vai ter agentes de Aend e eh com propriedade para dar status de pedido, status de oferta.

  
  

### 00:04:58

  

**Tatiana Nogueira:** A gente até apresentou naquela reunião sobre o app do ano passado, que muitas das pessoas que entram no chat do app e pedem eh que são leades são eh vai para CX e eles querem saber, o principal pedido é eu quero saber o estatus pro meu pedido, justamente porque a gente não aterriza eles em nenhum lugar. Então no app a gente tá resolendo essa dor trazendo Iá no chat do appar X, mas ainda não serve para engajar um lead, né? Porque é só um atendimento seco ali de dar um status. A ideia é conectar esse agente, vai ter um orquestrador com um agente de sals. Então a gente também começa a a engajar esse lead via multicinal. Se a pessoa de repente voltar para interface, você tá lá na rub com com acompanhamento. A ideia é a gente tentar fazer esse fechar esse círculo com 360. Boa. Quer complementar alguma coisa? Assim como eh acho que tem um pouco para acrescentar sobre a arquitetura em si. Eh, a gente tá fazendo arquitetura de forma a apoiar essas visões de de negócio e de produto. Acho que o principal ponto é que já é uma dor hoje. Eu até vi a a fugir o nome, tô com o rostinho dela aqui, a PM lá de Factory.

  
  

### 00:06:09

  

**Tatiana Nogueira:** A Maria, a Maria a eh não, não, a Maria, a Maria, Decker e a Mariane. A Mariane. Exato. Eh, perguntando no canal, ah, a gente tá vendo aqui backoffice, etc. como é que tem um lugar onde a gente consiga consultar o status do pedido de home? E a resposta foi: "Hoje a gente não tem, porque esse status ele tá distribuído em pedaço lá no camunda, outro pedaço no core." Então assim, acho que do ponto de vista de arquitetura, o maior trabalho tá sendo eh a gente levar para um lugar centralizado essas informações, que aí eh a gente tem esses ganhos de o que a gente tá fazendo em autos com algumas customizações vale para home também. E a gente depois trabalharia na nas especificidades de home complementando, né? Acho que a o grande trabalho assim que a gente tá fazendo é mapear tecnicamente onde estão essas coisas e e encaixá-los dentro desse fluxo onde o backend eh o repositório das informações é centralizado para todo acreditas. E aí quando você fala dessa parte centralizada das informações, eu tenho umas dores hoje na operação que a gente até tá mapeando mais esses dias fazendo uns lado a lado com toda operação, mas tipo, tem uns de returning que acho que não todos eh que eu sei que eu já tenho essas dores clássicas desde 9 anos atrás existiam do e-mail e do celular e faz já sacho que todo mundo aprendeu a sobreviver com isso, mas eu tenho dores também, tipo, porque o cliente que volta contra essa de renda,

  
  

### 00:07:42

  

**Tatiana Nogueira:** alteração de outros dados que poxa, é fundamental para poder mudar de um recusado para aprovado, a gente tá considerando dados antigos. Então, tipo, como isso daí a nova arquitetura resolve nem chega aí, tá? Então, assim, o papo exatamente pra gente pegar com vocês quais são os pontos de dores hoje em home equity e já vê se já está mapeado do que a gente tá fazendo para autoecity ou se tem algo adicional que a gente tem que ter um olhar. Quando a gente fala em autoecity, a experiência já é muito rápida. Em home tem acho que uma dor de burocracia, demora mais. Dá pra gente fazer alguma coisa diferente aqui na experiência para melhorar isso? Eu comecei a viajar na ideia. Poderia nascer como autoe equity, que daí eu já libero, depois eu mro para um home equity. Será que é uma opção? Faz sentido a gente ter isso para alguns clientes que tiverem alto também? Isso não sei, sabe? Então, acho que a gente pode me mapear as dores aqui, é, não só de exp, tem, é, putz, ó, para para eu fazer uma análise de dados de sei lá o que, é, eu tenho que cruzar 500 bases, a gente já direciona pro time de dados para criar um produto de dados para ter a informação melhor.

  
  

### 00:08:46

  

**Tatiana Nogueira:** Então, eh, os eventos na experiência, os eventos na experiência, a régua de comunicação, sabe? Transcional, a gente tá aqui revisando isso. Então, acho que é mais pra gente, eu posso até colocando na lousa aqui. Eh, não sei se vocês querem que eu desenhe aqui mais ou menos a jornada, mas a nível macro e a gente vai vendo as dores ali ao longo da jornada. Vocês acham que faz sentido? E aí acho que no meio do caminho devem ir surgindo outras dores ali de internas ali que não só da experiência. Bom, gente, já esqueci tudo. a imersão que a gente assim operacional. quer, você quer mostrar três simulações de livárias. Aí aquele que tem os quadradinhos, não se a tela, pode ser só os quadradinhos. É porque assim, a experiência que a gente tá fazendo para alto, eu acho que vai dar para reaproveitar, é tudo componente. Então assim, ah, tem a tela de oferta, dá para ser a mesma que a gente vai usar para home, só que com não com dados da do imóvel e não do veíc uma tela de oferta. Então, a gente tá indo aí longe mud do acho queou. É, agora não tem mais tela de oferta.

  
  

### 00:09:52

  

**Tatiana Nogueira:** A pessoa vendeu o valor aprovado no WhatsApp. Pois é. É, é porque tá levando direto pros do, né? Ele não tá passando. Mas agora a gente tava fazendo aquele teste AB, né? Que aí que vai pra tela da Então, mas eu acho que no AB mesmo AB ele vai pros docs. Isso que tem que Não, mas vamos vamos desenhar, vamos desenhar aqui. Qual que é a primeira? Ah, e é um ponto importante, por enquanto, na nova arquitetura, a gente tá trabalhando de crédito paraa frente. Então, lead forma continua do jeito que é. Em algum momento pode ser que a gente evolua o lead forma ali para uma nova arquitetura, mas o que a gente vai conversar aqui é cliente teve crédito aprovado. Como é que eu bem começa a ficar pequena, né? Ou seja, a primeira pequena cliente eh uma vez aprovado, ele entra na na nova jornada, né? Pera aí, vou projetar aqui. A gente a internet tá perguntando. Eu também fiz um levantamento eh deprint assim, né, pra gente entender também algumas dores e oportunidades de cada

**Carolina Gancev:** opidade de cada momento da jornada, eu posso tentar dar uma resumida aí e vocês também fech

  
  

### 00:10:49

  

**Tatiana Nogueira:** momento? Ah, a Carol achei que era a outra Carol. Então a gente coloca Então a gente coloca aprovação de crédito como primeira etapa. Não, pera aí. É depois o motor mesmo para mim roda tudo junto lá. É porque naquedback lá que a primeira interação, né? Ó, hoje tá assim a jornada, Tati. Então a gente tem form volta para PQ, se não aprovar NPQ. Aí a gente tem essa bifurcação. Explica você para isso. Eh, a gente tem uma bifurcação de que não é aparente pro usuário, né? Então aí vai rodar análise de crédito para eh ficando rodando um load pro usuário junto com a PQ ou ele vai pro load de return, né, onde a gente faz a segmentação desse lead e aí se for um novo lead ele cai na se der zone, né, ou der time out ali no motor, ele cai na timeline e recebe a comunicação ou ele vai direto pra tela da proposta e da comunicação ele vai Ah, é, então a proposta é a tela de oferta que a gente tá chamando, né? Tá bom, mas só p leader. Ah, não, pros dois leaders pros dois. dos dois ca e essa timeline é a nossa hubão, a hubia e ali, ó, que tá hubeline ali, mas é uma timeline.

  
  

### 00:12:13

  

**Tatiana Nogueira:** Que que tem nela? Ela tem, ah, estamos analisando seu crédito, aguarde. Ah, tá. Tá bom. É um feedback. Vai, isso. Tá bom. E tem e mostra a timeline onde a pessoa tá, né? Então, tá na análise de crédito. O próximo passo é melhor documento. São iguais. São iguais, né? É porque daí já mudaria do do que a gente tem de desenho de experiência, porque quando aprova o crédito, ele olha, já recebe a tela de oferta ali com as condições para ele escolher eh o prazo. Não, seente não chega aí, também acho que nem Mas deveria, cara, eu acho que sim, porque é ali que ele vai ver a proposta que ele tem e ele tem a calculadora também para para poder mexer com Eu acho que é aí que a gente talvez descasa com a estratégia que a gente tem no manual. É porque no manual o objetivo dessa etapa não é dar foco na proposta. O consultor quando ele atende o cliente aí ele não quer falar de prazo de taxa. Ele quer pegar a matrícula, ele avaliar o imóvel para ele dar a proposta certa na frente. Mas eu fico pensativo assim, qual que seria o ará moment desse usuário?

  
  

### 00:13:16

  

**Tatiana Nogueira:** Então, porque ele já passou por um eh por uma tripa enorme assim, né, para enchendo todas as etapas do lador. Se ele cai numa agroizona, ele ainda tem que aguardar essa comunicação para entender o que que ele tem que fazer depois. E aí, antes de ver o que que ele vai receber, ele ainda tem que enviar documentos e tal. Então, eu acho que essa tela da proposta é ela funciona como errar moment do produto assim, ao ao meu ver assim, né? Porque é ali que o que o L vai entender se ele quer continuar ou se ele não quer continuar. às vezes ele viu ali a proposta que não faz sentido para ele, consegue entender também se eh eh como fala dessa mensagem que ele pode ter

**Olívia Gabardo:** He.

**Tatiana Nogueira:** mais crédito a partir dos devia dos documentos, sabe? trazer essa visibilidade para ele nesse momento assim. Mas o ponto aqui é que eh flexibilizar esse ponto, tá? A gente não precisa selecionar a proposta do cliente nessa etapa, tá? Eu posso fazer o crédito apador depois, eu posso o cliente pode selecionar propósito, mas só apocado se eu quiser. É, então assim, eu consigo coletar os documentos, eu consigo enriquecer com um monte de coisa até talvez ter uma proposta, apresentar a proposta do cliente com para ele brincar com as opções, tá?

  
  

### 00:14:27

  

**Tatiana Nogueira:** Então, dá dá experimentar do ponto de vista. Eu já faço para você, olha, do ponto de vista de arquitetura faz sentido isso. O ponto que a Carol tá fazendo é do ponto de vista de experiência, porque a gente precisa quando toda vez que a gente tem muita fricção pro usuário, a gente precisa dar um benefício para ele, para encerrar o moment. Então eu pedi um monte de informação do Lform, se eu continuar pedindo um monte de documento, matrículo, essa essa pessoa vai ter muita fricção para ela ter esse moment de falar: "É, tu acreditas que eu quero seguir ou ah que legal, eu acreditas?" Então a gente precisa pedir e dar pedir e dar. A gente precisa ter essa dinâmica experiência. Eu tô dando aqui é a você foi aprovado na é o que eu tô dando é você foi aprovado, tá aqui um valor aprovado. Você quer seguir, se você seguir paraa laudo, você vai ter pode ter mais chance. Aí a gente pede mais fricção e vem uma segunda aprovação, entendeu? Então eu acho que do ponto de vista arquitetural faz sentido, mas a gente tem que pensar na experiência. E quando a gente pensa numa experiência multicanal, isso fica mais caótico, que é aquele exercício que a gente fez.

  
  

### 00:15:22

  

**Tatiana Nogueira:** Então a pessoaou, preenchou ele de forma, dropou, foi para o pro paraa IA. Aí ali na Iá o a moment ele é diferente, né? Porque é aquela e é é vai e volta, a pessoa dá um dado, volta um arrabô, a pessoa então é diferente. Então a gente precisa pensar em toda essa nessa experiência multicanal, né? Como um todo. Fala aí, olha, desculpa.

**Olívia Gabardo:** É, é,

**Tatiana Nogueira:** Olha.

**Olívia Gabardo:** eu ia complementar um pouco isso que a Carol acabou de falar, que na minha visão faz sentido manter o fluxo, né, lead form, aí faz o processamento, executa o motor e daí tem a tela de proposta com informação da aprovação, só que daí uma aprovação única que da que daí mudaria o cenário que a gente tem atualmente, né? Porque hoje tem a calculadora, como a Carol K falou, né, que daí dá pro cliente brincar ali, mudar o a o plano de parcelamento, enfim, só que isso acaba trazendo tanto mais complexidade aqui do nosso lado para fazer a gestão dessa experiência que a gente tá vendo que para alguns funciona, para outros não funciona e pode até tirar o foco do cliente da próxima ação que deveria ser o envio dos documentos.

  
  

### 00:16:35

  

**Olívia Gabardo:** Então, eh, acho que sempre pensar na jornada contínua, né? Como fazer para que ele depois do formulário continue engajando ali e fazendo as ações que ele precisa fazer para concluir o processo, né?

**Tatiana Nogueira:** Tá? Então, entende assim que como ele já vai ter tido todo o preenchimento do LF, a primeira experiência, a próxima experiência dele tem que ser o Aham, que eu poderia ser a tela de proposta ou poderia ser alguma outra coisa. Será que aqui não deveria ser eh a gente perguntar pro cliente no caso de home? Então, tipo, ó, eu consigo te mostrar uma proposta aqui, mas se você quiser uma proposta mais assertiva, me manda o documento do imóvel, porque daí que o que eu enti que para alguns clientes serve já, tipo, mandar os documentos para ter já essa resposta final, mas para outros clientes não. Ele já quer ver alguma resposta. Quando a gente, quando tava funcionando assim a tela da experiência, ele tava caindo, ele tava voltando pelo WhatsApp, o seguir para pra próxima etapa, o seguir paraa laudo, ele tinha um engajamento grande até. Uhum. né? Só que acho que a partir daí começava a gerar aquelas ficções, a nossa a nossa arquitetura vai permitir isso, entendeu?

  
  

### 00:17:42

  

**Tatiana Nogueira:** Então eu deixo o cliente escolher e aí se ele quiser ver a oferta eu mostro a oferta. Se ele não quiser ver a oferta eu mostro a parte de alar documento. Is hoje já é assim essa tela aqui. Eh, é isso, entendeu? Se a pessoa ela vem do loading, tá? Se ela tem o preço aprovado, ela chega aqui, ó. Então já não é a nossa tela de oferta igual de alta, onde a pessoa escolhe a proposta, tá vendo? a gente fala do valor do crédito que ela tem aprovado e a gente já incentiva a pessoa a seguir paraa avaliação do imóvel. Então isso já está acontecendo. Mas mas não tem um cliente que quer brincar aqui, tipo, com prazo que é calculadora. É que ela ela é pequenininha, né? Ela tem uma calculadora. Ah, daí ele consegue que daí jogaria pra nossa nosso componente de oferta. também, só para deixar para todo mundo na mesma página, essa experiência acontece depois de uma quebra de experiência de analisando seu crédito, a galera dropa, todo mundo sai porque dá um timeout, aí volta pro WhatsApp e-mail, ele faz um login, mínimo 5 minutos depois e aí se ele fizer o login, ele chega lá.

  
  

### 00:18:48

  

**Tatiana Nogueira:** Então quem chega lá é muito poucos. Ah, mas aí na nova arquitetura não vai precisar de tudo isso. Me corrije, Aurélio, você porque isso aqui eu tô entendendo que tem toda essa demora e tal e essa, quer dizer, tem essa experiência porque tem a demora, mas a ideia é que na nova arquitetura não tem essa demora e a gente já consiga tempo de política, né? Eh, a gente tá investigando, tem uma coisa aqui que a óleo hoje tem uma tá por dentro que não é necessariamente o motor, mas tem as chamadas que a gente faz que demora 5 se minutos. Tem tem coisas que, tipo, a gente faz 20 chamadas para poder pegar os limites da das propostas assim que ele bate e volta. Bate e volta, bate e volta. Resolve. A gente tem que resolver. Tem que resolver. E tem eh tem que fazer o login e depois para poder chegar lá você vai ter que fazer login. No meu caso eu fiz, eu não cheguei a ver a tela de proposta, tá? Para não se aparecer documento. Então não precisa, não precisa do login, né? Ele não é tipo propó documento. Uhum. As duas mensagens levam para os documentos.

  
  

### 00:19:53

  

**Tatiana Nogueira:** A diferença é que é uma mensagem pequena e uma mensagem grande. É isso que tá em AB hoje. Mas quem sai daí da experiência, a não ser que ele volte pelo site digitando que ele de novo, aí ele cai aqui. Agora se ele voltar pela mensagem, ele ele tá passando direto pros documentos. Então ele tá pulando isso aqui. Eu não vi isso daí. E e eu acho que o outro ponto daqui assim é a gente pensar o que que a gente quer. Eu eu concordo que é legal o simulador. Você você brincou no simulador, acho que isso é bom assim dele, do cliente já começar a interagir com as possibilidades. Agora é é uma decisão nossa se a gente dá um simulador mais assertivo já com a taxa que a gente tem nesse momento, dado que ela também pode mudar ou se a gente balcão sem precisar que o motor rode tanta coisa antes. pensamento já falar que o meu crédito foi aprovado, ele me diz qual que é a taxa ali, mas ele falou eh essa taxa aqui a gente vai ajustar ela a medida que você for trazer a matrícula, o laudo do outras coisas ajudar. A gente sempre teve essa dúvida aqui se eu queria ser mais assertiva, né? in a gente fazendo, ah, a gente quer a taxa assertiva, a gente quer dar a mínima para todo mundo.

  
  

### 00:21:05

  

**Tatiana Nogueira:** Assim, o Banco Inter, por exemplo, eles eles jogam a mínima até o jurídico. Ele vence pelo cansaço, no final ele dá uma certa lá, mas o cliente já fez tanta coisa. E aqui a gente nem dá a visibilidade de taxa que a calculadora ela também é meio maluca porque ela muda o valor. Então a a Ol tava até mostrando ali a experiência que ela tinha passado quando ela entrou na calculadora, tava dando um valor ali na em 24 vezes.

**Olívia Gabardo:** F

**Tatiana Nogueira:** Aí quando ela muda o tanto de parcela e volta pro 24, tava dando outro valor. Isso aconteceu umas três, quatro vezes.

**Olívia Gabardo:** Eu

**Tatiana Nogueira:** E essa calculadora dessa calculadora está alinhada com preços reais ou essa aqui tem duas, né?

**Olívia Gabardo:** acredito que não.

**Tatiana Nogueira:** Eu acho que

**Olívia Gabardo:** Ai, desculpa, mas eh ela é mais fria, assim, pelo que eu entendo,

**Tatiana Nogueira:** então.

**Olívia Gabardo:** porque ela não leva em consideração várias informações ali a respeito da proposta, né? Ela um pouco mais bruto assim a tabela com que ela trabalha.

**Tatiana Nogueira:** Uma seja dame versus a proposta real desse cliente, que a gente não vai ter a proposta real. Outra coisa é que ela não leva em consideração algumas cálculos básicos que o nosso time de pring tomaria, que é valor maior, é mais vezes, tal.

  
  

### 00:22:13

  

**Tatiana Nogueira:** Então, só garantir que a inteligência por trás, independentemente da taxa que a gente escolhe para esse perfil que funciona para ter uma inteligência. Acho que hoje ela não tem essa inteligência, ela tá fria, que nem falou, talvez precisa ter essa inteligência. Tem duas calculadoras. Eu não sei que inteligente. Eu não sei se elas são iguais ou se cada uma é é uma coisa. Tem uma aqui. É que essa tela, se você lembra, aquela tela do testad que a gente viu que tava rolando a que era a mesma. modalzinho. Então, em uma das telas tem um simulador. Esse simulador é antes de passar por crédito. Então, eu acho que esse é frio, esse aqui já é um pouco mais quente. Entendi. Eu acho algum desses simuladores é a calculadora de Não, não. Diferente. Aqui ainda tá usando pr é, tem que ser pr eu acho que não. Eu acho que essa ú você sabe ah tá a daqui não. É essa aqui é a dúvida, assim tem que Aí é aí eu acho que a gente pode pensar depois pra gente ver que a gente centralizar tudo em pré Uhum. Centralizar lá a GR faz o cálculo de O ponto é que eh talvez a gente

  
  

### 00:23:18

  

**Olívia Gabardo:** B.

**Tatiana Nogueira:** tem que rodar, a gente roda uma política antes, né, que é análise de crédito e ela dá os limitadores. Sim. Esses limitadores são usados para de para determinar eh os cálculos, né? Exato. A tabela de tá.

**Olívia Gabardo:** Bou,

**Tatiana Nogueira:** Eh, eu tô tô Pode

**Olívia Gabardo:** o eh desculpa, eu só ia comentar que eu acho que é interessante a gente se organizada daí com as carois

**Tatiana Nogueira:** falar.

**Olívia Gabardo:** assim, eh, de aproveitar que prende para fazer uma pesquisa com os usuários. porque eu percebo que a gente tá eh falando muitas coisas da experiência que a gente tem feito eh individualmente com o o formulário, essa experiência logada de home. Mas tem muitas questões, como, por exemplo, apresentamos ou não apresentamos a taxa, apresentamos a taxa mais atrativa ou mais assertiva? que eu vejo que só o usuário para realmente dar um direcional mais certo do que a gente deve fazer e também fazer benchmark no mercado, assim, porque a forma como a gente tá fazendo hoje eh já tá assim no último ano, né? Não não mudou muito. E considerando essa nova arquitetura, acredito que faz sentido a gente levar eh mais assertividade para essas decisões de experiência.

  
  

### 00:24:43

  

**Olívia Gabardo:** E a mesma questão ali paraa avaliação desses CTAs, porque ontem no no teste lá coletivo da experiência que a gente tava fazendo, eh, a minha experiência tinha tudo para ser o caminho feliz, assim, porque eu era returning, eh, veio a minha aprovação muito rápida, eu cliquei no botão de enviar documento, ele levava para uma página que não era para enviar documento, era para falar com consultores. E eu tentei, tipo, muitas vezes. Então, pode ser que esse CTA funcione, mas ele não tá configurado certo atualmente. Aí pode ser que por conta disso a gente tome decisões assim que atualmente tudo incito.

**Tatiana Nogueira:** Fala, tá? Eh, o que eu tô desenhando aqui é, ele pode tem ter tanto essa proposta simplificada, mas se ele clicar naquele linkzinho da calculadora, ele pode ter uma oferta ali mais completa com a calculadora para ele escolher. E qualquer um dos dois cenários, ele seguiria para um, substituiria o login por OTP, que é uma experiência que a gente tem. Eu tenho uma dúvida, será que a gente não consegue esquipar essa etapa assim papo já automaticamente identificar quem que é esse esse lead e passar pelos documentos sem ele ter que fazer? A gente tem o refresh token, né, que Ah, sim.

  
  

### 00:25:59

  

**Tatiana Nogueira:** Do ATP você tá falando tão grande, o ATP vai ter refresh token, mas tem que fazer a Rebeca trouxe aqui, sabe? Mas vai tirar a dor do login, não? Depois, depois que esse token inspirar, depois de duas semanas, esse cliente vai precisar voltar e não vai conseguir voltar. Como você fez assim, esse vai ter fez assim, vai ter que mandar um livro para fazer biometria de documento computador hoje, hoje a gente não foi celular, desculpa, claro, depois do celular análise e a pessoa não sabe que tá criando a conta para ela, então quando ela volta ela tem que fazer login, só que ela não sabe que ela tem e aí ela fica criando o chamado, ou ela vai recuperar conta ou ela vai criar chamado. A questão da gente fazer o ATP aqui, ela ela sai de dois propostas. O primeiro é tirar essa flexão do log, o segundo são três, na verdade, né? Tirar do login, comunicar usuário que agora ele tem conta e ele pode voltar quer garantir que a gente tá com dado mais atual e funcional do telefone ou e-mail dessa pessoa que isso a gente não tem hoje, entendeu? Mas se ele já tiver com refresh token válido, ele nem vai precisar passar por casa não vai precisar. o maior problema é que o nosso fora e telefone e a gente não valida se telefone fala assim.

  
  

### 00:27:14

  

**Tatiana Nogueira:** Aí a pessoa digitou errado o e-mail, né? Colocou o telefone válido porque ele não quer ser contactado porque ele só tá simulando, né? Aí quando ela quer fechar de verdade tá com o telefone errado. Bem, esse é o problema do ATP. Parece uma, parece umação, mas na verdade a gente tá resolvendo falando com certeza mais atrito isso. Então aqui assim, eu tô colocando em vermelho as dores, então tem o tempo da política, né, que fica lá load, que a gente já simplificaria nessa nova arquitetura a política para rodar mais rápido e não precisar de 500. Aí ele vai cair na numa proposta só que simplificada. Se ele quiser uma eh uma uma brincar na calculadora, vai ter lá também, que daí é um componente que a gente já criou, só precisaria adaptar. Tá, aí eu acresentaria duas coisas. Tem uma dor na oferta ali na calculadora que é ela fria. A gente precisa de muita inteligência nessa calculadora para ela ser mais quente possível. Ah, a gente tá com frio, a gente não traz a inteligência dois, mas é, eu acho que é simplesmente, eu tô aqui com a minha, né, como eu fiz, tipo, não sei, aparecer às vezes, só tem que ver se isso daqui tá fazendo sentido, tipo, tipo, não tem os dados reais, é isso que você tá falando, atualizado.

  
  

### 00:28:32

  

**Tatiana Nogueira:** É, acho que tem que checar, não só com os dados do cliente, assim, essa step inteira a gente tem quear time de de crédito, time de n e e entender realmente o que tá acontecendo tecnicamente aqui, tá? Eh, e eu traria uma setinha que volta paraa proposta, porque a pessoa foi lá, brincou na oferta, se ela chegou num num cenário que ela gosta, isso volta e aí a proposta muda. O problema é, a gente tem que rodar uma nova análise de crédito por um do valor. Entendeu? Então tem a gente tem que pensar nessa inteligência porque talvez aqui não é o melhor lugar para essa calculadora. Uhum. O melhor lugar é antes, porque toda vez que a pessoa muda o valor, a gente tem que rodar uma análise de crédito. Eu acho que já tem já tem algumas propostas pré-aprovadas. Tem um ali pré-aprovado, entendeu? Parcel tá dentro daquele valor. É a taxa de juros e a eu permitei, ou seja, eu permitei. Na verdade, essa calculadora, eu tô numa tela que ele fala análise do seu crédito, precisamos de mais tempo. E aí enquanto isso você brinca numa calculadora. Isso é porque tem mudar essa que fica aqui.

  
  

### 00:29:38

  

**Tatiana Nogueira:** É, mas a gente eu acho que ela é diferente. Calculadora. Eu vou brincar com isso, mas a gente faz isso por conta da dor, do tempo de demorar do valor de crédito, não tem nada a ver. Eu tinha 300.000 no caso, tipo, ele me deixava e até 15 de então uma calculadora que deve ser igual para qualquer pessoa que entra, só então não tem essa volta, não tem essa volta. Tipo, se a pessoa brincar na calculador não volta pra pessoa. Exato. É mais que uma um aqui na verdade assim signification pra pessoa ficar lá na tela, mas só que significa não vai existir isso, entendeu? porque não vai demorar. Então a ideia é que assim a crítica seja rápida, o cliente já veja a oferta. Só que eu tô entendendo que para Roma é importante ele ter uma proposta simplificada e uma proposta mais eh real ali para ele. Então, talvez não seria nem isso que eu desenhei. Tipo, seria o cliente, ele pode optar por primeiro fazer a parte de documentos, eh ele fica com uma proposta simplificada e aí ele manda os documentos para ir mostrar uma oferta. Tem coisas que eu sei que acontecem hoje em home. Imagina que em alta também.

  
  

### 00:30:42

  

**Tatiana Nogueira:** Se a pessoa me pede 300.000 e eu consigo aprovar os 300.000, eu quero mostrar os 300.000. Mas se a pessoa me pediu 300.000 e eu não consigo aprovar os 300.000, não necessariamente eu quero mostrar para ela que ela foi aprovada 150. Eu também pensar nessa experiência, tipo, poxa, eu preciso engajar essa criar de cara que eu tô provando metade, mas ainda faz sentido ter essa tela eh melhor, você foi aprovado com valor ou sem valor, tipo, a gente tem uma proposta para você, aí você precisa enviar essas coisas pra gente conseguir ter uma que tá, eu acho que tudo depende, cara. Eu acho que a gente tem que entender o que é que a roda análise para levar tanto tempo, tá? Porque se a a se a gente conseguir resolver o modo tempo ali, eu não preciso falar para ele o crédito tá aprovado. Eu já falo para ele já, olha, o que ele aprovado, tá aqui a a proposta para você selecionar o valor que que você quer, sabe? Então, eh, se a gente conseguir otimizar isso, a gente consigo já mostrar direto a proposta já para ele final. Jaquinho não é final, porque a diferença de um carro que sempre vai ter um valor fixo na tabela CP.

  
  

### 00:31:48

  

**Tatiana Nogueira:** Aqui você não precisa sabe, sabe? Isso, mas é que eu só vou descobrir mais pra frente, né? Mas mas eu não fico com uma calculadora ficí ali para de brincar. eu consigo trabalhar com uma com cálculo mais próximo. E tem a gente depende de um monte de API externa também ali, né, para poder trazer uma um valor para ele. Isso tem demora, ele fica sem visibilidade do que tá acontecendo do status. Acho que e aqui outras perguntas, né? Por exemplo, eu gostaria da gente começar com teste. Eh, um cliente quer um apartamento de São Paulo com o CPF e o endereço não precisaria pedir nenhum documento mais, eu deveria conseguir passar esse cara pra frente. Com a nova arquitetura eu vou conseguir customizar esse tipo de teste. Sim, sim. colocar nas políticas as isenções. Então, de acordo com com o tipo de risco que vocês definirem além de a esse cliente não precisa a inclusive seria legalmente definir qual que é o perfil perfeito de vocês assim, tipo, olha, 200 cliente com renda, renda presumida, score X, imóvel até X de 1 milhão que quer ter de 20% e eu consigo jogar ele pra frente automático. Isso o máximo assim, porque eu acho que é por esse que a gente vai começar, sabe?

  
  

### 00:33:03

  

**Tatiana Nogueira:** Não pelo complexo. Então a gente vai começar por esse cliente que é o mais simples possível, né? Sabe que eu acho, a gente conseguir pagar ele de ponta a ponta no menor tipo de flexão possível, né? A gente tem uma oportunidade de dar visibilidade eh de progresso. Eu quero isso, eu quero testar isso. Ah, isso vai ter novo header da experiência. Quando quando ele chega nessa tela da oferta, você vai ter um headerzinho com os step. Ah, cliente São Paulo, masicamente por trás é possível esse cara ir até muito longe sem a gente pedir nada para porque ele vai cair com time de operações que vai tentar buscar na igual os meninos. Não tá vendo isso. Exato. Então é, eu tenho momentos mortos, né? Se eu passa o cliente para tipo uma AVM, tipo automática, mas mínimo vou demorar um dia. Eu não posso deixar esse cliente em silêncio durante um dia, porque eu tô fazendo aqui as coisas funcionarem muito de casa. Então como essa arquitetura comunicações para mim é um agente, não é na arquitetura fal tipo de status, olha estamos vendo, estamos aqui já estamos fazendo todo o trabalho por você. Então como a se comunica com essa pessoa enquanto eu faço uma estreira rápida?

  
  

### 00:34:20

  

**Tatiana Nogueira:** Então vai ser estragem uns minutos. Possível. Eu tenho uma dúvida. Eh, é possível nessa nova arquitetura a gente, por exemplo, reduzir a fricção da matrícula fazendo alguma integração com cartório, alguma coisa nesse sentido a gente tem um time que conversar com os cartórios, mas seria através da do eh não será é regulador dos cartórios, tem um time de operações que busca pelo cliente. Então tem dados que a gente não precisa nem pedir isso. recomendou departamento, não precisa. E acho que hoje a a nosso nossa dificuldade com ele hoje é como a gente comunica ele que não precisa, que a gente não comunica. Então a gente fica às vezes recebendo a tela de documentos, acha precisa mandar, sendo que a gente já tá por trás aqui olhando isso por ele. Eh, mas a gente consegue em breve, mas hoje é um time de operações que vai lá no site do do do cartório lá e e busca a matrícula. a gente tem um custo lá, mas o o que eles falaram que vão disponibilizar, Maria tinha comentado que esse ano ainda, né? É, é que isso provavelmente vai ser provavelmente seria interessante. Eu não sei se vai ser um agente de backof, vocês precisam puxar com a Maria. Uhum.

  
  

### 00:35:34

  

**Tatiana Nogueira:** Mas eu acho uma p direta aí eu não sei como tá querendo saber direta que aparentemente existe uma visite o nome da r digital. A gente a gente tem o mesmo problema. Assim, a gente tem um interpretizar, se eles disponibilizarem, dá pra gente pôr. É isso. Esse o tem o negócio do Você tem que falar que caixinha daquilo robot. É robot. É, normalmente é essa mesma chamada, mas assim uma coisa dessa é clas aqui na como experiência a gente tem que revisitar exatamente isso, porque hoje o que me incomoda muito, a gente tem um time de concierge que faz muito com o cliente Gente, ainda assim, ele passa lá na nossa nem vê oferta, ele chega lá, ah, você nem nem não falamos nada, a gente manda e-mail WhatsApp, fala um monte de documentos que não é necessário. Eu sou o cliente real, ó. Aí foi o que eu coloquei aqui, a gente tem uma figura de um orquestrador que vai direcionar a experiência do cliente. Então aqui eu posso ter já política de exensão, porque eu sei que aquele cliente não precisa eh me mandar a matrícula, por exemplo. Então eu não vou pedir para ele a matrícula. Isso a gente eh acho que é um pilar bastante importante.

  
  

### 00:37:09

  

**Tatiana Nogueira:** Aqui hoje a gente tem umas coisas até de writing que é tipo, preciso que você pegue aquela matrícula que pegou o pó na casa da sua mãe, você nunca nem levou pra sua e me mandar cópia de 20 páginas. Não. E na e na no e-mail a gente ainda fala para ele pegar atualizado no cartão. Não precisa atualizar não. A gente precisa de cenários aqui nessa tela porque a gente fala sempre a mesma coisa para todos os clientes. Não, isso dá para personalizar. E aí o que que eu a gente se vende quem é? mais documentos, eu acho. É, é porque assim, aqui a gente tá chamando de garantidor, eh, e a gente tá pensando colocar o garantidor mais pro final da granada, mas deixa eu só passar aqui. Vai precisar do documento mesmo para automáticos, né? Precisa pra oferta final. Mudar a oferta final porque vai analisar o que faz composição de renda. Então, só se fizer composição de renda. Não são todos os côes que fazem composição de renda. Aí quem não comporta ainda não precisa passar por crédito. Eu poderia pegar os dados dele depois, depois, tá? E aí aqui a gente pode pôr essa regra aqui, tipo, vai competor.

  
  

### 00:38:18

  

**Tatiana Nogueira:** Renda não, ele ele pega no leit for se vai compor renda, mas a gente pega todos os dados sempre antes do Eu sei, mas daí aqui a gente pega a gente pegaria aqui, vai compor renda. Eh, então assim, o que que eu desenho aqui? Eu tô tentando fazer o paro com o que a gente tá fazendo de Autoept e validando vocês se faz sentido essa experiência, tá? Então aqui já muda um pouco porque de cara em autoecity a gente mostra uma tela de oferta com a calculadora ele brinca e vai. Aqui eu tô colocando a opção de ter aquela mais ou menos aquela telinha que vocês colocaram simplificado, mas se ele quiser ele também pode cair para essa para esse componente ali e brincar. Independente do que ele decide seguir, a gente tem que eh fazer um login aqui, que daí no caso seria o OTP, que é mais na validação do e-mail. Eh, telefone, não sei se vai entrar agora, a gente tá avaliando, mas daí eu já coloquei a parte de documentos aqui, eh, que daí aqui, eh, vai depender, né, da do perfil do cliente, mas alguns vão ter que mandar matrícula IPTU e o documento ali, RG CNH, certo? Tem mais algum documento? Beleza.

  
  

### 00:39:25

  

**Tatiana Nogueira:** Tem mais algum documento ou são esses? O documento, tá? Assim, o compor renda você tá lá em cima, né? Tipo aí vai entrar. Ah, se ele precisar, se ele aqui aqui é um é talvez aqui eu precise do compro. Se for compor renda eu já peço aqui também. E comprovação de renda a gente não pede de cara, né? A gente vai p Então vou encaixando aqui essa jornada. Aí vamos entender em qual momento seria melhor, porque não é todo mundo que vai precisar comprovar renda tá de acordo com a política também, certo? É, mas eu vejo para matrícula porque de acordo com de acordo com o estado civil, todo mundo que tem cônjug precisa inserir o cônjuge, mas não necessariamente o cônjuge precisa entrar comp, mas ele precisa inserir. Mas aí o reino vai ser igual que hoje isso ó, tem algumas coisas que não estão aqui. Todo mundo copia que é obrigatório para todo mundo, todo mundo vai ter que me falar que é ele. O resto vai ser acho que tudo opcional. Isso, mas quando for tap a gente tá avaliando de não precisar de documentoscopia se tiver no prazo de se meses. Então a gente tá vendo essa flexibilização com time de risco para alto e aí para Rom biometria.

  
  

### 00:40:33

  

**Tatiana Nogueira:** Ah, biometria. Biometri obrigatóri. Por que ela fica mais pro final ali. Então vamos definir. Eu tô pensando, eu tô fazendo ela para depois porque é uma etapa chata que pode dar erro na na tela e tal. Então eu acho que seria mostrar melhor mostrar a oferta final para ele antes dele ter um algum algum alguma vez que ele aceite. E a gente não precisa disso para poder fazer a oferta final. Dá para ser só só para pagar, né? Para pagar sim. Eu preciso garantir, mas é eu acho que tudo bem. tá pegando o RX e já vai finalizar. Não, não, mas não colocar entrou no já no em alta. A gente tá colocando biometria aqui logo depois deentoscopia. Mas por quê? As outras etapas ali são só para alguns clientes que é comprovação de renda residência e a vistoria que é o laudo. No caso de home eu acho que não tem muito eh a maioria vai ter que fazer ainda, não tem muita isenção, né, dessa situação. A gente não precisa de comprovante de renda, né? É o que a gente tá falando, vai ser alguns casos, por isso eu falo só do momentoscopia que deveria ser padrão.

  
  

### 00:41:37

  

**Tatiana Nogueira:** O resto cônjugue vai ter essa pessoa casada e PTU vai depender onde tá localizado nosso time seria também, entendeu? Tipo aqui eh seria laudo primeiro, depois renda. É isso que eu quero discutir também com vocês, tá? Residência precisa comprovar também. E é hã residência. Então é porque depende se ele fala que mora no imóvel da garantia ou não. Talvez vai precisar mandar um comprovante de residência também. Isso. Mas isso é lá na frente também. É lá em J. Eu não tô entendendo porque que tá pra frente sendo que a Rub de Goss concentra tudo. Não deveria estar pra frente o upload desses documentos que a gente tem. Ah, de residência. Então eu quero definir com vocês. Eu tô jogando aqui as caixinhas, daí a gente monta, quebra cabeça. A função da hub é centralizar o envio de todos esses documentos, mas eu quanto mais eu conseguir posterar algumas coisas, melhor, né? Não, não sei. Eu não sei. Então eu não sei porque a função da Rub, ela foi desenhada exatamente para ser esse lugar onde é burocrático realmente assim, não no sentido de morosidade, mas no sentido de que é lá que a pessoa vai mandar todos os documentos que Mas eu tô entendendo que na hub eu consigo mudar o status daquele documento com Mas mudar o status no sentido dele.

  
  

### 00:42:50

  

**Tatiana Nogueira:** Agora você não, exatamente agora você não vai, você não precisa, mas daqui a pouco quando passar ser obrigatório, eu vou mudar o estatus para Então só que o problema é o problema é a usabilidade porque a Rub ela é aquela timeline que a gente mostrou. É, mas ele não vai ficar vendo ela, né? Acho que vai. A ideia é que ela seja uma huba, não, mas volta, é a mesma tela. É a mesma tela inicial. Aí a pessoa clica, coisa faça o documento. Não é sequencial, tá? Tem tem a tem a timeline. Envie seu documento. Enviei. Voltei pra hubiado. Próxima etapa. Não tem que fazer, ó. Envia seu documento. Mandei. Agora faça sua biometria. Agora por que que eu preciso voltar para porque hoje a gente não consegue ruim direto. Hoje é assim. Hoje é assim. E também a linha a linha do tempo ali que a gente vai colocar para todas as coisas que ele tem que fazer vai ter 18 etapas. E isso é muito ruim pro usuário. Ele precisa ter assim no máximo cinco etapas que ele vai precisar fazer.

  
  

### 00:43:52

  

**Tatiana Nogueira:** Documento é uma. E se você tiver aqui na tela aqui vai ter o step, tipo, ó, tem essas etapas aqui. Sim, mas esse justamente esse step ele não pode ter 18 etapas. Pode ter 185. Não, não. A a rub é do jeito que ela tá, ela ela é para isso mesmo. É para ir voltar. Mas em alta não tá assim, você sabe, né? Não, ele vai fazer tudo seguido. Ele vem ao perto, ele faz, ele manda documento, ele vai para o laudo, no final ele vem hub. Não é assim. Como é que ele manda o documento? Esse documento tá dentro da Não, é um componente. Um componente para enviar documentos é documentoscopia. Tem um componente de documentoscopia. Aí aqui seria um componente que a gente criaria de do imóvel. Aí lá ele mandaria tudo dentro da Uma dúvida. Eh, ele precisa enviar todos os documentos para poder fazer o laudo ou ele poderia ir fazendo o laudo enquanto envia? Colocaria tudo numa hubo dentro da hub porque tipo, se ele não precisa enviar os documentos para conseguir fazer a vistoria, poderia já ir, ah, enquanto vai agendando a vistoria, ele já vai pegando a matrícula, né?

  
  

### 00:45:02

  

**Tatiana Nogueira:** Mas, ó, vamos lá, a gente quer fazer um mundo melhor. A vistoria ele vai poder fazer no site junto com fornecedor integrado aqui. Sim, mas eu acho que isso já deveria tá, ele já deveria ter a visibilidade de tudo que ele vai precisar fazer aqui para ele resolver a oferta final. este lugar, eu vou mostrar aqui a este lugar tudo que o que que eu preciso eh de documento, o que que eu preciso de validação, uma coisa ele faz na ordem que ele quiser para ele poder receber a oferta final. Tipo, essa é a a mensagem dessa tela. Tip, cara, para você receber essa oferta de você precisa me enviar isso, fazer a validação disso e tudo mais e aí ter tudo, toda essa visibilidade para ele, porque senão ele envia os documentos, aí depois ele vai ter que fazer vistoria, aí ele vai ter que enviar mais documentos caso ele tenha, aí ele vai ter que fazendo e a pessoa perde a visibilidade, perde a visibilidade e perde o interesse. Mas vou dar um exemplo. Quando ele chega em doc, muitas vezes a gente não precisa da renda, não precisa mesmo. Quando ele chega nessa etapa, só vai precisar depois. Por quê? Porque ali nem existe o cônjuge ainda, por exemplo. Aí a gente validou a renda dele no renda presumida.

  
  

### 00:46:10

  

**Tatiana Nogueira:** Se ele colocar um conjuge, pode ser que eu vou precisar do documento. Aí ele teria, então ele não precisa disso agora. A gente exentou agora pode ser que lá pra frente apareça. Ia falar porque eu não quero cara, não quero ter uma lista gigante. A lista ela é modular. R, deixa eu mostrar para vocês. Ela é modular. Essa lista ela vai crescendo conforme a necessidade cresce. Mas eu assim, eu focaria em pedir primeiro os documentos necessários para eu ter uma proposta de crédito final. Eu preciso de matrícula PT para ter uma proposta final. Não, eu preciso do laudo, isso eu preciso. Eu preciso do Aí vem, ah, eu preciso da matrícula para fazer laudo, então preciso pedir antes. Então eu limitaria ah, dados do conde se não vai compor ainda, não precisa nenhum documento dependendo da de anti imóvel, tipo, não vou precisar nem da documentoscopia, nada. Então assim, talvez vale a pena gente desenhar primeiro o caminho feliz, que é tipo, ó, não precisa mandar uma trilha tudo, porque a gente vai ver que essa jornada vai ficar inxuta. A minha opinião é que ir colocando ele pra hubela mais e vai ser tr, mas a gente acho que dá visibilidade das etapas.

  
  

### 00:47:17

  

**Tatiana Nogueira:** Não dá essas coisas. Mostra aí, Carol. Mas ele vai tá lá, ele quando ele clicar de tipo, ah, vou mandar, vou, ele vai cair em outra tela, ele não vai fazer na mesma tela da ele tá, ele tá na mesma tela. Ele abriu um link que abriu uma gavetinha. Nessa gavetinha ele coloca documento, tudo certo, ele vai cair nessa tela que ele tava de novo com o documento. É, OK, ó. Ó, é isso aqui, tá vendo? a gente eh a hub é isso aqui, continue o seu processo, tá bom? Aí tem isso aqui é o worst case scenario, a pessoa tem que enviar também que tem aqui, ó, contrato, crédito na sua conta. Isso aqui a a gente chama de hub de docs, mas ela é uma hub que ela é uma central de timeline, de visibilidade do status da proposta do do Então assim, aqui tem todas as etapas que a pessoa vai passar. Uhum. Mas eu não quero que ela veja uma lista assim infinita quando ela acabou de Tudo bem. a gente pode programar para ir aparecendo conforme ela avança, entendeu? Então, cada quadradinho desse pode aper. Então, o contrato vai aparecer se a pessoa usar o achar pix.

  
  

### 00:48:19

  

**Tatiana Nogueira:** Só que qual que é o problema disso, rei, que você tá falando? Eu não dou visibilidade, visibilidade de status. É uma heurística de de você precisa da visibilidade para as pessoas sobre onde ela está e quais são os próximos passos. Isso não assusta, isso situa a pessoa onde ela tá. Eu acho que eu não vou saber o que eu vou precisar dessa pessoa ainda. Tudo bem aí vai a gente vai saber como de renda eu deixo aqui desde o início para ele ver. Mas eu posso estar com status, se eu não preciso ainda, posso estar com status de disponível em breve ou a gente já vem com o o com problem se o de renda tiver OK, já vem aqui validado, entendeu? Essa é a funcionalidade da essa é a fun, mas aí é validado e depois ele quer isso vai assim, ó. Tá vendo? Pode voltar para para conforme ele vai preenchendo, a gente vai vendo a setinha ficando check e a gente vai liberando próximas etapas conforme a pessoa vai andando. Isso aqui se situa pessoa onde ela tá dá a visibilidade de tudo que ela vai ter que fazer, de quais são as etapas, quais documentos ela vai ter que pedir. Ela não vai ter que ficar ligando pedindo espaço porque ela sabe onde ela tá.

  
  

### 00:49:25

  

**Tatiana Nogueira:** A gente tem o next action aqui em cima, que se tiver refluxo, ela pode entrar aqui, tratar o refluxo. Então essa é a função da hub, não é? Não é função várias, mas aí quando ele clicar aqui, cadê o que abre aí? É o componente. É, mas eu vou falar, tá? Porque assim, não está assim autoep. a hub vai aparecer porque assim, o que a gente tá pensando é o cliente vai ter a jornada ponto a ponto que vai ter lá tem cinco steps, ele vai ter visibilidade de gostos vou precisar fazer cinco etapas e elas vão vindo sequencialmente. Ele fez tudo sozinho, ele vai ter a hubo no final falando parabéns, você fez tudo bem, ele abandonou, ele volta cai na hubí, ó, você tem que fazer isso, clica clica, tudo bem, o ser sequencial tá OK. O que não, o que não eh tá certo é a pessoa ver a hub, vê a oferta final e nunca mais vê a hub. Isso não é isso não é a função da hub. A função da Rub é a pessoa voltar. Então ela vai enviar matrícula, volta PTU, volta documentar. É isso. Ah, Laudo, sua laudo, sua oferta final tá pronta.

  
  

### 00:50:25

  

**Tatiana Nogueira:** Faça agora biometria, Pix, contrato. Pronto. Então a hub é sempre esse lugar onde a pessoa assist. Isso vai testar. Com certeza. Tipo, o cliente segue mais se ele vai e volta, vai e volta. Só ao invés de e e é porque não é um vai e volta, é um dashboard. E é isso que a gente que a gente não tem hoje. Não, mas ele pode, ele pode, ele pode fazer a doitoscopia depois da ele pode, ele pode ir, ele pode se a pessoa vai na sequência, tá tudo certo. Esse não é o problema. O problema é, a pessoa começou a documentoscopia e saiu, aprendeu uma ligação. Isso, mas é isso que eu tô falando aí entra hub. Tudo bem. É isso. O que o que eu tô falando que não dá para ir voltar é a gente sai da hubo no final eu presto a renda de novo. Fora da hub. Não é isso? Dentro da tudo é dentro da hub. Sim. Mas assim, o que eu tava entendendo é que você tava falando aqui. Ah, aparece a proposta hub documentos. A hubo que isso aqui, ó, tudo que a pessoa é tudo o atrito que vai ver, é tudo o atrito que o que o usuário vai ter antes dele ter a oferta final dele.

  
  

### 00:51:26

  

**Tatiana Nogueira:** Porque que aconteceu? ele teve o atrito de preenchforming. Aí ele chegou numa ramet, olha, eu tenho uma proposta aprovada, que que eu preciso fazer para para melhorar a minha proposta para ter eh esse crédito na na minha carteira? Eu preciso enviar uma série de documentos e fazer uma série de validações. É esse lugar que ele tá vendo, esse status que ele tá, quais são as validações que ele já fez, os documentos que ele já enviou para receber uma outra oferta, entendeu? A hub ela não é uma etapa no negócio. A hub tá atrás de tudo isso aqui. É isso aqui, ó. A partir do ATP a gente tem a hub, entendeu? Isso é a hub. Aham. E tudo tá dentro da hub. A pessoa pode fazer sequencial, a pessoa pode voltar, entendeu? Tá bom. Mas isso aqui é hub. Tá bom. Mas o cliente vendo, ele não tá vendo eu. Como não? Ele só vai ver se eu fizer essas caixinhas que eu te falei. Tudo bem. Se ele, se a pessoa vier sequencial, ela, ela não vai ver a hub, ela vai fazer sequencial.

  
  

### 00:52:23

  

**Tatiana Nogueira:** Tudo bem? Bom, se a pessoa não for sequencial, isso aqui é isso. Perfeito. Entendeu? Perfeito. Isso. Tá bom. Então a gente tá falando a mesma coisa porque fiquei preocupada, fiquei nervosa. Desculpa. Não, tudo bem. Mas é porque eh a Rub é justamente esse lugar que concentra, porque a porcentagem de clientes que faz sequencial ela é mínima. Aí de vai sendo pior ainda. Então mas aí que tá a nossa estratégia aqui de tipo aí acho que a gente vai ter que marcar outro outra rodada que daí assim o que que eu preciso pedir pro cliente para dar uma oferta final? Aí acho que isso teria que tá antes, né? Sim. E aí assim, então o que eu coloquei aqui baseado no que vocês falaram é eu preciso dos documentos dele, preciso do algo para chegar numa proposta final. O resto eu posso fazer depois. Ouge também é outro que pode aparecer, sei lá, aqui que a gente pode definir, que é se ele eh se ele não for compor, se não é sem compor, cara, eu fico meio preocupada com isso. Eu acho que é meio diferente porque a oferta, tipo, eu preciso desses dessas coisas que eu tô pedindo na para eu trazer a oferta para ele final.

  
  

### 00:53:32

  

**Tatiana Nogueira:** Então tudo que eu tô pedindo aqui, eu acho que é só necessário para ele receber uma final. Beleza? Mas tipo, a gente apresenta todas essas coisas e as outras ficam eh travadinhas, porque isso vai vir depois da parte da final e não é sequencial. Então, tipo, a gente tem que pensar numa forma, é a porcentagem que faz sequencial é mínima, é mínima. Mas é isso que eu quero mudar, porque a pessoa pode pode ser porque eu eu entendo o nosso intuito de fazer esse ficção e a gente tem que perseguir isso. Eu concordo. Só que a gente tem fricção na pró no própria eh cerne do documento. Às vezes a pessoa não tem matricular na casa dela, então ela vai precisar de dois resolver. Às vezes a pessoa tá no trabalho tá sem as a o documento do carro, não consegue mandar o chassi, entendeu? Então tem que esperar chegar em casa. Então assim, na no cenário ideal, a gente quer que a pessoa faça isso aqui em um dia. Mas eu quebraria em em dois momentos, Carol, porque isso aqui é importante, tipo, não adianta nada. Ela colocou todo esse monte de documento, a gente fala para ela, é que eu tenho antes de chegar lá, ter ter essa fricção para fazer que ofer hoje isso aqui é uma huberta.

  
  

### 00:54:46

  

**Tatiana Nogueira:** Teve a oferta, ele vai ver aqui, ele resolve. Ah, vamos seguir então pro seu contato outra hub. mesma hub na verdade uma etapa, uma etapa da hub épo sabe quebrado em duas etapas que o menu suspenso e onde ele tá isso pode ser também pode ser também é que como a ideia ser um componente a gente não vai mudar interface mas o que que pode ser a oferta final ela é uma parte da hubão a primeira hub vai só até a oferta final Uhum recebeu a oferta nossa recebeu confete na tela, a pessoa continua eu acho que é aí quero continuar assinando ao contrário. Pronto. Aí ele só, eu só tomaria cuidado com os temas, porque não são duas hubs, é uma hubes. Isso, duas etapas. Não são duas hubs, são uma hub duas etapas. Aí eu concordo. Beleza, porque aí a gente tem porque a gente tem um divisor de águas ali que é oferta final, mas é uma hubí a gente tem a fase um, que é antes da oferta final e a fase dois que é oferta. Exatamente. E aí a timeline lá que que pode ser sequencial é exatamente isso. É seus dados, eh, seus documentos, sua oferta, eh, contratação. Contrato.

  
  

### 00:55:51

  

**Tatiana Nogueira:** Acabou. Tem quatro etapas. Que que eu vou fazer? Vou, a gente vai ter que ter obviamente mais uma ou duas conversas, mas o que que eu vou fazer? Eu vou fazer os desenhos ali e pr pra gente poder discutir em cima deles. E aí, Carol, vou contar. Não sei se é você, se é o Raul, daí Rafa, não sei, me direciona quem quem pode apoiar. Eh, do cenário feliz, do cenário parou. É. Ah, tá bom. Eh, então, do cenário feliz, do cenário mais complexo. E aí a gente entra também mais nos detalhes das dores, porque a gente falou um pouco de dor, apareceram algumas e eu tenho certeza que tem muitas mais dores. Eh, mas acho que é importante primeiro a gente fechar isso e eu também trazer uma visão para vocês de longo prazo, que é vai ter a gente aqui, vai ter vai ter automação, vai ter que a gente depoce. Então, eh, eu não queria ter o olhar para você, com vocês só do agora. E a gente, pelo amor de Deus, não tem que fazer igual é hoje. A gente tem que fazer melhor. Exato. Para mim é mais uma provocação de qual é o mundo feliz e depois voltar pro mundo complexo com essas cois feliz.

  
  

### 00:56:56

  

**Tatiana Nogueira:** Isso. Tá. Então, vou ficar com esse tio Dude de junto com a Carol aqui, Carol com Car, fazer o desenho eh feliz. E aí a gente vai também eh pensando primeiro nesse nesse eh fluxo super felice, quais são as dores, o que que a gente quer fazer melhor e aí depois a gente vai estressando os cenários mais complexos, senão é muita coisa, né? E para e até desculpa, não, desculpa para mim nesse mundo feliz que a gente deveria focar aquele for Miguel mais conquista que ele uma nesse perfil lindo, maravilhoso, perfeito que a gente deveria ver com a tipo super rápido, ainda que depois cartório seja cartório e o gitap, né? Acho que são esses dois mundos super felizes que a gente deveria ter pulando tudo e aí a gente vai trazendo pouco a popa compar desenhando a a experiência de top também já tá noite. Top vai precisar de biometria. É plugar a roupa. E e a gente tem uma facilidade com essa com esse desenho, porque as etapas não mudam. O que vai mudar é a complexidade e o cenário do que que a pessoa vai ter que fazer em cada uma dessas etapas. Mas as etapas são as mesmas. Tem quase que aquele políticas is invenções ali.

  
  

### 00:58:02

  

**Tatiana Nogueira:** Ele é um orquestreador disso aí. É, é isso. Aham. Ele vai falar: "Você passa ou você não passa por aqui." Tá, deixa ajudar para esse fluxo. Sim, eu vou pedir ajuda pro Clou, mas aí eu te chamo e aí a gente eh antes de puxar todo mundo, vamos se alinhar para ser ser bem produtivo. Mas assim, eh, por exemplo, a parte de laudo, a gente consegue se integrar com fornecedor para fazer o laudo já online ali, não? Ah, tem algum fornecedor que passa isso? Vamos puxar a conversa, sabe? Então assim, a gente quer estimular serviço pro cliente seguir eh na experiência, seja seja no WhatsApp, seja na web, eh mas que ele tenha essa essa possibilidade de seguir via al serviço. E aí e em home é mais difícil porque a burocracia é maior. Então o que que eu posso fazer para assim tirar essa burocracia? É flexibilização de política. falar que deixa fazer aqui um perfil pr um primo pr 1% pra gente testar isso. E aí provavelmente vai ser esses perfil, esse cabo feliz que a gente vai implantar em Q4 e aí depois em você aí tem uns 5%, mas o que é 5%?

  
  

### 00:59:07

  

**Tatiana Nogueira:** É uma fase daira, a gente não definiu, tá? Mas assim, pra autoet a gente começou com perfil ouro, que é um cliente que tem e menos fricção, então ele não precisa fazer visitoria, não precisa comprovar renda, residência. Acho que a gente poderia um sentido desse. Qual que é o nosso cliente gold ali de auto equity? Vamos eh criar mais e esse perfil que a gente vai ter que defender aqui junto com política. E tá outra pergunta mais, o fronte de tudo isso. OK. Eh, o MDO continua ou não? É o portal de operações em alto já existe. Aham. Já já existe. E aí eu posso apresentar depois, tá? Eh, e aí seria reutilizável. Então vai ter uma ferramenta ali do portal de operações para visualizar a ficha do cliente e vai ter uma outra que é o decisões assistidas que a gente tá chamando, que é tipo tarefador que a gente tá se inspirando muito em home, tá? Eh, então lá vão ter as tarefas para eh para o analista, o consultor a executar. Eh, mas tudo tem coisa ali que vai ser automatizada, tem e ainda vai continuar manual, né? Ali ele já ele já funciona como uma ferramenta de CRM também. Ele faz a gestão da carteira dele lá. Aí a gente vai se conectar a Zorra, tá? E e isso vai se conectar com Camunda ainda ou não? Camunda. Tchau, Camunda. Adeus, Camunda. É um orquestrador. Poder filtrar. Mas beleza, tem bastante coisa pra gente falar. Fechou. Ai, fiquei animada agora que vai melhorar essa jornada porque pelo amor de Deus

  
  

### A transcrição foi encerrada após 01:00:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
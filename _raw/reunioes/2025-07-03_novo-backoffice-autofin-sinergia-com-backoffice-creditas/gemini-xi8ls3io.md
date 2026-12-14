# ð Anotações  

 3 de jul. de 2025

## Novo Backoffice AutoFin (Sinergia com Backoffice creditas)

Convidados [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Daniela Borges](mailto:daniela.borges@creditas.com) [Leandro Oliveira Gomes Corral](mailto:leandro.corral@creditas.com) [Sone (Fabio Sonehara)](mailto:fabio.sonehara@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com)

Anexos [Novo Backoffice AutoFin (Sinergia com Backoffice creditas)](https://www.google.com/calendar/event?eid=MXVvYTNoYTYxZ2M1aHBsNDUxOW9ncGRuOGogZGFuaWVsYS5ib3JnZXNAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.13qua1mdwfqw) 

  

### Resumo

Aurelio Saraiva apresentou o backoffice da Creditas como um "API Gateway" ou um grande proxy, funcionando como uma camada Node para agregar outras aplicações e padronizar URLs e permissões. Gabriel Mocelin e Aurelio Saraiva esclareceram que o gateway do backoffice chama outros gateways ou serviços, padronizando chamadas de API do frontend e gerenciando autenticação via cookies. Leandro Oliveira Gomes Corral e Daniela Borges iniciaram a discussão sobre a criação de um novo backoffice para o Auto-fim, com o objetivo de reduzir a dependência do Sales Cloud e de outras plataformas externas, focando na gestão das tarefas e na edição de oportunidades.

### Detalhes

  - **Visão Geral do Backoffice Creditas** Aurelio Saraiva apresentou o backoffice Creditas como um "API Gateway" ou um grande proxy, funcionando como uma camada Node que agrega outras aplicações da Creditas, independentemente de suas tecnologias de frontend ([00:00:00](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.7b71qnvc6dpb)). Este backoffice padroniza URLs e gerencia permissões para diferentes grupos, sendo acessado após o login dos usuários ([00:01:01](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.o3qzr0lxkm9r)).
  - **Estrutura e Funcionamento do Backoffice** Aurelio Saraiva detalhou que o backoffice redireciona o tráfego para aplicações frontend separadas, mantendo pipelines de deploy independentes para cada uma ([00:02:07](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.yx0rt338fkqo)). Ele também explicou a necessidade de mapear BFFs (Backend for Frontend) ou aplicações de backend para consumo de informações, destacando que múltiplos BFFs para um único frontend geralmente indicam legados ou anomalias. Para evitar tais problemas, foi criado um monorepo que une BFFs e frontends ([00:03:16](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.e7vkfixm2hro)).
  - **Backoffice para Aplicações Legadas** Aurelio Saraiva utilizou a aplicação "benefícios" como exemplo de sistema legado, onde um único frontend precisa de várias chamadas internas de API devido à dispersão das funcionalidades ([00:04:23](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.up6mxxws8crm)). Gabriel Mocelin e Aurelio Saraiva esclareceram que o gateway do backoffice chama outros gateways ou serviços, padronizando chamadas de API do frontend e gerenciando autenticação via cookies, o que elimina a necessidade de JWT nas aplicações internas ([00:05:22](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.8rde3cdlm94k)).
  - **Rastreabilidade e Centralização de Logs** Aurelio Saraiva demonstrou que o backoffice padroniza headers e oferece rastreabilidade completa das ações do usuário, registrando todo o histórico de navegação em uma única sessão ([00:06:29](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.33xdw99qsf3n)). Ele enfatizou que essa centralização de logs e autenticação melhora a segurança e a visibilidade das interações do usuário em todas as plataformas configuradas, além de propagar tokens de usuário automaticamente para as requisições ([00:08:50](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.emj905p18syv)) ([00:16:27](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.tdj8jdtqkdmk)).
  - **Independência das Aplicações no Backoffice** Aurelio Saraiva explicou que, dentro do guarda-chuva do backoffice, cada aplicação é independente, prevenindo que um bug em uma afete as outras ([00:14:25](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.zoq3qyanync)). Embora uma alteração na configuração principal possa impactar todas, a evolução de arquitetura ou features de uma aplicação não deve afetar outras ([00:15:16](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.ty9owm2gzil0)).
  - **Benefícios da Centralização do Backoffice** Leandro Oliveira Gomes Corral e Aurelio Saraiva concordaram que o backoffice atua como um "guarda-chuva" para diversas plataformas internas da Creditas, que antes careciam de padronização em autenticação e estrutura de log ([00:15:16](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.ty9owm2gzil0)). Essa centralização permite aplicar regras de segurança e autenticação uniformemente, além de proporcionar uma rastreabilidade aprimorada e padronização de cabeçalhos HTP, sem tirar a autonomia das equipes de produto ([00:16:27](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.tdj8jdtqkdmk)).
  - **Template para Novos Backoffices** Aurelio Saraiva apresentou um template para a criação de novos backoffices, que já inclui a estrutura básica da aplicação e do BFF, além de pré-configurações essenciais ([00:17:32](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.ft5y1hwlsufw)). Esse template unifica a aplicação, o BFF e as configurações de Terraform em um único repositório, simplificando os deploys e evitando a duplicação de códigos ([00:18:41](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.8o37wpuy5sm7)). Aurelio Saraiva destacou que isso evita o problema de BFFs que servem a múltiplos frontends, o que pode levar à perda de rastreabilidade ([00:19:54](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.jnvg67f5l4ct)).
  - **Iniciativas para um Novo Backoffice** Leandro Oliveira Gomes Corral e Daniela Borges iniciaram a discussão sobre a criação de um novo backoffice para o Auto-fim, com o objetivo de reduzir a dependência do Sales Cloud e de outras plataformas externas ([00:21:07](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.mcvrxhlkunpp)) ([00:32:29](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.hlss5onfmhoc)). A ideia é focar na gestão das tarefas e na edição de oportunidades, separando essa responsabilidade do gerenciamento de tarefas em si ([00:22:24](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.9lrqct46d1oj)).
  - **Desafios e Abordagem para o Novo Backoffice** Leandro Oliveira Gomes Corral expressou preocupação em não replicar excessivamente a experiência do Sales Cloud no novo backoffice, buscando uma solução mais genérica e alinhada às plataformas de "low application" ([00:33:46](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.jzjso53qt6hn)). Aurelio Saraiva reforçou a preocupação de não transformar a migração em um projeto de "lista de desejos" infinita, sugerindo uma abordagem mais direcionada para migrar o que existe, com pequenas melhorias e reorganizações para o futuro ([00:34:24](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.mwfleqyawftn)).
  - **Utilização de IA no Desenvolvimento de Telas** Aurelio Saraiva recomendou o uso de inteligência artificial para auxiliar na construção das telas, citando sua própria experiência de economia de tempo ([00:39:38](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.4lu3rs26wm68)). Leandro Oliveira Gomes Corral demonstrou como usou IA para gerar um wireframe baseado em um kit de telas existente, mostrando a capacidade da IA de criar código funcional a partir de especificações e de se adaptar à arquitetura existente do código ([00:41:54](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.esu2e1o90o81)).
  - **Estratégia de Migração para o Novo Backoffice** Aurelio Saraiva e Leandro Oliveira Gomes Corral discutiram a complexidade da migração para a V1 de "loan application", decidindo que focar na migração para o backoffice existente e fazer melhorias incrementais é o caminho mais pragmático, mesmo que isso signifique não usar a V1 em sua totalidade inicialmente ([00:43:46](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.esuksjd0zg00)). Eles ressaltaram a importância de separar os projetos para não aumentar a complexidade ao tentar refatorar regras de negócio durante a migração ([00:44:55](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.en2vn029j3i1)).
  - **Componentes Reutilizáveis e Prioridades** Aurelio Saraiva mencionou a possibilidade de desenvolver componentes reutilizáveis, como a funcionalidade de carteira (que será genérica para diversos produtos) e a timeline, que poderiam ser extraídos para serem usados em diferentes backoffices. Daniela Borges questionou a priorização desses itens, e Aurelio Saraiva confirmou que a prova de conceito da carteira está em andamento, enquanto a timeline é uma possibilidade mais recente e não deve ser um bloqueador ([00:47:45](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.cw9i0y18ngh2)) ([00:49:42](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.hmhs6nx33duz)).
  - **Ganhos e Próximos Passos** Daniela Borges e Leandro Oliveira Gomes Corral enfatizaram os benefícios de engenharia e a redução de custos ao sair de plataformas como Sales Cloud e Mulesoft ([00:51:11](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.emd3u0omimpk)). Leandro Oliveira Gomes Corral resumiu os próximos passos, que incluem aprofundar os aspectos técnicos com a equipe e planejar uma comunicação clara e inclusiva com as equipes de operação, para minimizar a ansiedade e garantir que todos estejam cientes e se sintam parte do processo ([00:52:02](https://docs.google.com/document/d/1qBufwmRTY6-egtdDsGbvbYlwaEzT7L2gfskxi8ls3io/edit?ouid=108913238464406425154#heading=h.4wk8c6kct78o)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZhVYt1M_5MHBy9Zg_K_IDxIXOAIIigIgABgFCA)

# ð Transcrição  

 3 de jul. de 2025

## Novo Backoffice AutoFin (Sinergia com Backoffice creditas) - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** faz aí, então, que que eu pego com o office do Aurélio aí, tá? Eh,  
**Leandro Oliveira Gomes Corral:** Aurélio  
**Aurelio Saraiva:** Aurélio Office, né? Eh, cara, não era mais assim, o backofice aí que que foi criado, eh, dizer que nada mais é do que um grande eh Hong Kong de backoffice, tá? É um API Gator quase de de backofice, tá? Então, ele funciona como ele funciona basicamente como IPI Gate, tá? Tá? É isso que ele que ele faz. Eu vou compartilhar minha tela aqui rapidinho. Eu vou eu vou pôr um pouco mais técnico, já que você já conhece as telas, né? Ali aí, só para explicar, tá? A base, tá, do backoffice é esse projeto aqui, tá? Ele é um projeto Node, tá? Que ele funciona aí de como camada próx. Então, ele tem módulos ali que realmente ele é ele é um proxy de aplicação, tá? Eh,  
**Gabriel Mocelin:** Ah.  
**Aurelio Saraiva:** ele responde numa URL em si, tá?  
   
 

### 00:01:01

   
**Aurelio Saraiva:** E e basicamente aqui, gente, eu tenho aqui são configurações geralmente de pro, tá? Então, eu tenho um ambiente de PR aqui, onde eu vou agregando outras aplicações da Acreditas que são ferramentas de backups. Então, cada uma delas tá na sua própria tecnologia, tá? Algumas delas podem estar em setide render, outras podem estar em ula, outras podem estar em react, outras podem estar em não importa, tá? eu consigo eh a gente consegue embarcar aqui, né, porque é tecnologia. Por quê? Porque ela funciona como próxima, tá? Eh, e aí eh vou pegar um exemplo aqui de do backofice de person, tá? Eh, eu tenho o backofice de person aqui, que ele vai responder, por exemplo, nessa URL, tá? Então, basicamente eh todos os backofice, né? Acaba que a gente padroniza tudo nessa URL que eu tô mandando para vocês aí no chat, tá? Então tudo que tá na credit acaba entrando aí. Quando a pessoa faz login, ela tem acesso ali uma uma série de backoffice que ela tem permissão, tá?  
   
 

### 00:02:07

   
**Aurelio Saraiva:** E aí esse backoffice ali que eu comentei, né? Eh, o PEF, tá? Ele acaba sendo tipo um barra person, né? eh nesse backofice, né? Então, se digitar barra personal, né? Ele vai redirecionar todos os tráfegos aqui para essa eh, cadê? Para essa aqui, para essa URL aqui, tá? Que é um front de é uma aplicação frontend, tá? Então, meio meio que eu redireciono, tá? Pro usuário que tá consumindo, parece que tudo tá saindo via precofice, né? Eh, mas por baixo eu tenho aplicações separadas, né, cada um com seu próprio pipeline  
**Apresentação de Aurelio Saraiva:** Er  
**Aurelio Saraiva:** do deploy, tá? Uma vez configurado aqui, né, isso não muda, tá? Eu tenho aqui, no caso, os grupos de permissões, né? Quem são os grupos de acreditas que t acesso a esse backoffice, tá? Então aí esses grupos são gerenciadas aí pelo time de AM, então o próprio time possa serado pelo time de AM, eles conseguem liberar as permissões adequadas e a pessoal passa a ter acesso ao backofice, né?  
   
 

### 00:03:16

   
**Aurelio Saraiva:** Eh, esse backoffice, né, ele também precisa de acessar BFFs, né, ou aplicações de backend para consumir informação, tá? E basicamente o que a gente faz aqui é eu preciso mapear quais são o as ferramentas, as aplicações de BFP que esse essa esse front precisa, tá? No caso aqui do backoffice de person, eu só preciso de um, tá? Eh, que é só o BFF da própria aplicação, tá? Isso geralmente é para ser assim. Se eu tenho mais de uma de uma requisição aqui, significa que eu tenho alguma anomalia e eu tô lidando com algum legado, tá? Ou seja, eu tenho um front end, um BFF, tá? E um BFF tem sempre tá para um para um frontend depende, né? Não, eu não tenho um BFF compartil frontend diferentes, tá? Eh, até por isso que a gente criou o monoreco de de frontend ali, onde a gente colocou BFF e o tudo junto, né? justamente para evitar essa esses problemas, tá? Mas eu vou pegar uma aplicação que é um pouco mais legada aqui, benefícios, tá? Benefícios, né?  
   
 

### 00:04:23

   
**Aurelio Saraiva:** Eu tenho a aplicação lá em Angular, que é uma aplicação antiga, né? Eh, eu direireciono todo lá, tudo que tá na barra benefício, redireciono para essa aplicação, só que eh benefício, o admin, né? Ele precisa de vários, várias aplicações internas aqui, várias chamadas de API. Então eu tenho que mapear todas as chamadas de IP que o serviço precisa, tá? Até aqui tá de boa, tá? Então assim,  
**Leandro Oliveira Gomes Corral:** Só,  
**Aurelio Saraiva:** eh,  
**Leandro Oliveira Gomes Corral:** só uma coisa, nessa aplicação de benefício aí, no caso, ele só tá fazendo várias chamadas, não é que essa aplicação ele tem outras subps dentro dele, né?  
**Aurelio Saraiva:** não é, é uma única aplicação, só que ela tem eh de acordo com o modo que eu tô acessando internamente, ele faz uma chamada IPI, eu fazer uma chamada em outro local, tá?  
**Leandro Oliveira Gomes Corral:** Tá.  
**Aurelio Saraiva:** Porque assim, tá meio que tá meio que espalhado, né?  
**Gabriel Mocelin:** É um gateway que chama outro gateway. Mais ou menos isso.  
**Aurelio Saraiva:** É, é, é isso aí. que chama get,  
   
 

### 00:05:22

   
**Gabriel Mocelin:** OK.  
**Aurelio Saraiva:** tá? Então aí ele meio que eh o  
**Gabriel Mocelin:** Ah.  
**Aurelio Saraiva:** então todas as chamadas de API, tá, do frontend vão passar pela pela camada do pcoffice também, tá? Por que que isso vai passar por lá, tá? Eh, porque todas as autenticações aqui, tá? Uma coisa que não precisa no backoffice eh dos modos internos é que a aplicação conheça o JWT. Então, a gente não precisa mais abrazen e de autenticação na aplicação, tá? Por quê? Porque toda a parte da autenticação no é baseada em cooks, né? Ou seja, como todos os eh as requisições sabe saem pelo mesmo domínio, tanto de front end quanto de back end, né? Eu tenho todas as rotas autoenticadas, 100% delas. Por quê? Porque eu tenho cooking na na caminha. E aí quem gerencia a sessão, tá? é o ferramenta de precoce. E aí quando eu passo essas estruturas aqui para dentro do eh paraa frente, né, a gente meio que padroniza uma série de coisas, padroniza os header, tá?  
   
 

### 00:06:29

   
**Aurelio Saraiva:** Então eu padronizo todos os head que eu chego do frontend e replico pro serviço corretamente, né? E eu passo a ter rastreabilidade completa, né? Tudo que acontece com aquele usuário também, tá? Deixa eu abrir aqui. Abrir data do aqui. Vai ficar mais fácil. Ah, cadê? Vou abrir log, tá? Eh, todos os lo de todos o as aplicações passam por aqui, tá? Eh, então aqui dentro, tá? Deixa eu pegar aqui se aqui é uma sessão. Vou filtrar por essa sessão aqui, porque aqui eu tenho sessão, tá? Como é tudo basado em P, tá? Então eu consigo ver exatamente quem que é a sessão do usuário, tá? Eh, deixa eu fazer o seguinte, até me aparecer aqui mais fácil. Eh, bom, aqui, eu, por exemplo, eu tenho histórico de navegação de uma sessão de hoje, tá? Eu não sei exatamente quem é esse usuário aqui, tá? Eu teria que olhar no log porque a sessão aqui eh isso tá no via SSO, tá?  
   
 

### 00:07:46

   
**Aurelio Saraiva:** Então viasso o ALF sabe se a gente precisar de rastabilidade quem que é essa pessoa, tá? A gente consegue saber. Então eu eu consigo saber que olha essa pessoa que fez todas essas navegações aqui, tá? Eh, dentro do back eu tenho a regabilidade completa, que líder que ela acessou, que momento que ela acessou, quando ela acessou. E se ela tivesse acesso aqui a a três, quatro diferentes, por exemplo, auto home e consignado, tá? Eu consigo saber que ela entrou na plataforma, entrou consignado, acessou um lead, depois acessou benefícios, eh, acessou home, foi lá e clicou em aprovação de crédito, né? ou ela foi lá em home e fez uma uma vistoria de imóvel, né? Eu consigo saber é dentro de uma única sessão por onde que essa pessoa navegou na crítes inteira em todos os backs, tá? A gente não tem todos os backs configurado aqui, né? Tudo que tá configurado aqui dá para mais uma vez que a gente tiver eles aqui, né? Dado um usuário e em si uma sessão, né? Eu sei tudo que ele fez no dia no precoce, tá?  
   
 

### 00:08:50

   
**Aurelio Saraiva:** E não importa, eu eu aqui eu acabo sabendo todas as aplicações de back end quanto de front, tá? Ou seja, todas as chamadas de API que ele fizer, assim como todas as chamadas que tá fazendo de SPA também, tá? Então a gente passa a ter essa rabilidade aqui total, tá? dúvidas até aqui, não. Ó, aí eu tenho aqui, por exemplo,  
**Leandro Oliveira Gomes Corral:** Yeah.  
**Aurelio Saraiva:** é, eu tenho aqui, por exemplo, um caso só de eh usuário chamando alguma IPI de backend em si, né, alguma chamada KTP para algum algumas aplicações em si. Beleza? Eh,  
**Leandro Oliveira Gomes Corral:** Deus.  
**Aurelio Saraiva:** ah, e aí, né, quem gerencia a sessão, tá? Eh, é o próprio, aqui aí quem gerencia a sessão é o próprio backoffice, que ele já tem a toda a camada de SSO já configurada, tá? Eh, pra aplicação, tá? Então, a aplicação, tá, que ela tá sendo criada de backoffice, ela não precisa conhecer camadas de autenticação, tá? Ela ela só precisa conhecer eh os end point que ela precisa consultar e os e os token de propagação do usuário, eles são injetados automaticamente, né, em todas as requis.  
   
 

### 00:10:28

   
**Aurelio Saraiva:** Tá, beleza. Deixa eu abrir aqui.  
**Leandro Oliveira Gomes Corral:** Beleza.  
**Aurelio Saraiva:** E aí, beleza? Esse aqui é o backofice, tá? Então, quando a pessoa ela tem autoicação, deixa eu abrir aqui. E aqui eu tenho várias plataformas de backoffice que foram configurar, tá? Eu tenho backofice de pressa, que é a barra centralizada, né? O admin, o consignado, uma plataforma de que o pessoal tá criando e home acto configurado, tá? Então, se vocês entrarem com uma nova aplicação de autofim aqui, né? Eh, provavelmente a gente vamos ter aqui um alto fim da vida, né, que vai ter as configurações, tá? E e aí quando entra, tá, é que aqui o backof não tem quase nada, tá? Deixa eu pegar um outro admin aí. A de mim eu tenho um monte de coisa, tá? Então, eh, ele acaba funcionando como proxy para todos os serviços aí, tá?  
**Daniela Borges:** Ô, Aurélio, uma dúvida. Eh, nesses backoffices aí dentro, eh, eles ainda tão cada um com a sua inteligência de carterização e distribuição de leads, né?  
   
 

### 00:11:53

   
**Daniela Borges:** É um passo que a gente quer trazer depois para o Becofice Creditas, eh, conseguir ter uma funcionalidade única ali de carterização, né?  
**Sone:** M.  
**Aurelio Saraiva:** Isso, isso. Cada um ainda tá com com o seu o seu modelo ali, tá? O  
**Daniela Borges:** Aham.  
**Aurelio Saraiva:** que provavelmente nessa outra frente que a gente tava até falando sobre carterização, né? Eh, é que talvez tenha eh um backofice aqui chamado carteira que a cri inteira acessaria e tá usuário logado, né? Vai aparecer o que que ela precisa fazer, tá? Aí isso é independente de autofim, né? Eh, seria para qualquer produto, tá? E aí o que que seria o backoffice de o backoffice de de autofim, né? dado uma proposta, eu preciso visualizar os dados dela. Como o usuário chegou naquela proposta, é indiferente. Isso vai tá na na outra regra, talvez de caracterização, tá?  
**Gabriel Mocelin:** está sendo será construído em conjunto, Aurélio, até pensando na saída de seus forces mesmo de alto fim,  
**Aurelio Saraiva:** O OK.  
**Gabriel Mocelin:** essa caracterização.  
   
 

### 00:13:00

   
**Aurelio Saraiva:** A gente tá fazendo poque ainda só, né? A gente não tá confrindo nada muito ainda, mas  
**Gabriel Mocelin:** Tá  
**Aurelio Saraiva:** sim,  
**Gabriel Mocelin:** beleza.  
**Aurelio Saraiva:** mas a hora que  
**Leandro Oliveira Gomes Corral:** A ideia é, né?  
**Gabriel Mocelin:** É, é, esse é o ponto. É  
**Leandro Oliveira Gomes Corral:** É,  
**Gabriel Mocelin:** que são duas iniciativas  
**Leandro Oliveira Gomes Corral:** é a ideia é a  
**Gabriel Mocelin:** efetivamente.  
**Leandro Oliveira Gomes Corral:** gente ir  
**Gabriel Mocelin:** É,  
**Leandro Oliveira Gomes Corral:** pegando  
**Gabriel Mocelin:** eu penso que  
**Leandro Oliveira Gomes Corral:** esse ano ainda fazer, né?  
**Gabriel Mocelin:** se eu entendi correto, correto, Aurélio, e a ideia é que essa caracterização seja algo, não genérico, mas configurável por estrutura. Efetivamente,  
**Aurelio Saraiva:** sim.  
**Gabriel Mocelin:** cada ABU trabalha com a caracterização de uma maneira, tipo benefícios e autofim dentro do seus forces. É muito claro a diferença, por exemplo.  
**Aurelio Saraiva:** Sim, sim. Eh, é isso que a  
**Gabriel Mocelin:** Ah,  
**Aurelio Saraiva:** gente tá  
**Gabriel Mocelin:** perfeito.  
**Aurelio Saraiva:** explorando dentro das soluções que a gente tem aí, né? Como é que a gente parametriza pro produto, né?  
   
 

### 00:13:40

   
**Gabriel Mocelin:** Perfeito.  
**Aurelio Saraiva:** Mas beleza.  
**Leandro Oliveira Gomes Corral:** É isso. E e nessa ah, desculpa, eu falo  
**Apresentação de Aurelio Saraiva:** O  
**Leandro Oliveira Gomes Corral:** assim muito nessa pegada assim também da gente pensar o quanto que a gente não vai ficar dependente de engenharia, sabe,  
**Apresentação de Aurelio Saraiva:** que é  
**Leandro Oliveira Gomes Corral:** para fazer essas mudanças de periodização de de fila e tal, né, para deixar mais a critérios e quem tá tocando operacional, né? Yeah.  
**Aurelio Saraiva:** É  
**Gabriel Mocelin:** É,  
**Aurelio Saraiva:** tirar  
**Gabriel Mocelin:** acho que  
**Aurelio Saraiva:** tirar  
**Gabriel Mocelin:** isso  
**Aurelio Saraiva:** a responsabilidade  
**Gabriel Mocelin:** isso  
**Aurelio Saraiva:** de engenharia, né? Esse que é o ponto, né? E assim, ó. Tá aí, a gente te vira na ferramenta  
**Gabriel Mocelin:** eh  
**Aurelio Saraiva:** vocês aí.  
**Gabriel Mocelin:** é isso. Hoje até  
**Aurelio Saraiva:** Угу.  
**Gabriel Mocelin:** no contexto que a gente tá falando, seus forces é tá basicamente na mão deles. Assim, eles conseguem alterar o peso, a gente categoria por peso, coloca eh por peso na as filas e ele vai distribuindo com essa prioridade de peso das propostas que estão relacionadas a essas filas, né?  
   
 

### 00:14:25

   
**Gabriel Mocelin:** Aí vira e mexe precisa fazer uma pequena alteração na lógica por trás disso, mas a grande maioria tá a autonomia tá na mão deles assim funciona de uma maneira coesa, pelo menos é uma das melhores coisas que funciona para ser bem sincero dentro do seu esforço hoje.  
**Aurelio Saraiva:** Legal. Eh, bom, do backofice, eh, o backofice dourio é isso aí. E dúvidas até nesse ponto esse  
**Leandro Oliveira Gomes Corral:** Boa.  
**Aurelio Saraiva:** backfel, tá? Eh, é um grande é um grande proxy, tá? É um grande proxy que organiza e organiza algumas coisas, tá?  
**Leandro Oliveira Gomes Corral:** Tá.  
**Aurelio Saraiva:** E  
**Leandro Oliveira Gomes Corral:** Não.  
**Aurelio Saraiva:** aí eu  
**Leandro Oliveira Gomes Corral:** Beleza.  
**Aurelio Saraiva:** acho que um ponto aqui  
**Leandro Oliveira Gomes Corral:** Deixa  
**Aurelio Saraiva:** também  
**Leandro Oliveira Gomes Corral:** eu  
**Aurelio Saraiva:** é importante  
**Leandro Oliveira Gomes Corral:** Ah.  
**Aurelio Saraiva:** é cada aplicação aqui, tá? Ela é independente, tá? Então, eh, supondo que Benefício colocou um bug lá e quebrou o precofice dele, tá? Isso não vai afetar os outras ferramentas, tá?  
   
 

### 00:15:16

   
**Aurelio Saraiva:** Então assim, é totalmente safe aqui. Eh, claro, se benefício acessar o backoffice principal lá e mudar alguma configuração na aplicação, às vezes dependente da configuração, poderia afetar todos os backofice, mas isso é na configuração que é feito uma vez só, geralmente e não eh e não afeta, não é para modificar ninguém, tá? Mas assim, ter feature, evolução de arquitetura, qualquer coisa da aplicação, cara, isso não deveria, não deveria, não vai afetar nenhuma aplicação de produto, tá?  
**Leandro Oliveira Gomes Corral:** Beleza, beleza. Então, deu para deu para entender que no final é o backoffice do Aurélio é um guarda-chuva de becoffice, né?  
**Aurelio Saraiva:** Agora chama de precoce, né?  
**Leandro Oliveira Gomes Corral:** É.  
**Aurelio Saraiva:** Porque hoje a gente tem vários, né? Ah, MDO. É MDO de alta. Aí tem uma URL aí, Home tem outra aí. Green, aí tem Greenc, aí tem service, aí tem, sei lá, um monte de plataforma espalhada de soluções internas, né? A gente não tem eh padronização na autenticação, a gente não tem padronização na estrutura de log, né?  
   
 

### 00:16:27

   
**Aurelio Saraiva:** E a gente nem sabe que às vezes ela existe até que alguém precise dela, né? Então é,  
**Leandro Oliveira Gomes Corral:** Aha.  
**Aurelio Saraiva:** se eu colocar tudo debaixo do v-chuva, eu sei tudo que eu tenho, né? E se eu precisar mudar a camada autenticação, eu mudo em todo mundo. Se eu precisar aumentar eh regras de segurança, eu coloco para todo mundo, né, de forma padronizada. E eu tenho rachabilidade, né, eh, de log, né, porque eu padronizo o log que vai para log, eu padronizo cabeçários HTP, que eu vou mandar para as aplicações, né, para propagação. Então, a gente acaba tendo bastante benefícios aí, né, de ter centralizado isso, né, e sem tirar autonomia do time, né, de seguir eh com o seu projeto à parte, né?  
**Leandro Oliveira Gomes Corral:** Entendi. Bacana.  
**Aurelio Saraiva:** Boa. Eh, só deixa rapidzinho aqui mais uma coisa.  
**Leandro Oliveira Gomes Corral:** Ah, não, não. Vá lá.  
**Aurelio Saraiva:** Eh, cadê? Tá, esse ali, tá? É o projeto, tá?  
   
 

### 00:17:32

   
**Aurelio Saraiva:** Que centraliza, tá? Então, assim, eh, e se vocês forem criar um novo back, tá? A gente tem aqui um, a gente tem um template, tá, que já cria essa essa estrutura. Eh, e esse template ele já carrega aqui dentro já a aplicação e o BFF já, tá? Então, já tem uma estrutura que já pode ser começada e uma vez eh fazendo as configurações, mapeando lá na mape lá na aplicação, tá? Ela já tá disponível ali, tá, com Word dentro do precoce, tá? Então, já tem um esqueleto aqui para por onde começar, inclusive com eh com uma tira de W já tá meio pré-configurado algumas coisas, tá? Eh, mas aí que tá aqui vocês t autonomia, tá? Vocês podem fazer o que vocês quiserem, vocês podem criar outros modos, separar isso como que quiserem organizar internamente, tá? Mas já tem um template para começar o o projeto, tá?  
**Leandro Oliveira Gomes Corral:** Tá ótimo. Boa,  
**Aurelio Saraiva:** Deja.  
**Leandro Oliveira Gomes Corral:** boa. E até até bacana, né? Porque aí cada um desses front vai ficar uma coisa mais até mais padronizada, né?  
   
 

### 00:18:41

   
**Leandro Oliveira Gomes Corral:** Pra gente poder ah, um projeto backofice tá todo mundo nessa estruturinha aí, então mais fácil depois pra gente manter, né? Так.  
**Aurelio Saraiva:** É, e assim aí a gente meio que unificou a aplicação e o BFF no mesmo local, né, e a e algumas outras configurações, né, como terraform, eh, porque isso tava muito espalhado, né, eu tinha o repositório da aplicação, o repositório do BFF e o repositório do eh do Terraform, né? Aí, e assim, aí eu tinha duplicado is para cada frontend Creditas, né? Eh, só que é é sempre quase sempre que eu mexo no frontendo, eu preciso mexer no PFF, fazer algumas coisas. E aí é aí eu tenho que coordenar deploy, eu tenho que fazer todo o processo. Não, cara, coloca tudo dentro do mesmo projeto, é um e perro e já e vai todo, né? Eh, e aí o próprio pipeline já sabe se houve modificação no frontend ou no BFF ou em ambos para fazer o deploy automaticamente, né? e também eh eliminar aqui, né, aquele viés que se eu tenho BFF isolado, então eu posso chamar ele eh em três, quatro aplicações frontí diferente, sabe?  
   
 

### 00:19:54

   
**Aurelio Saraiva:** Quando na verdade eh eu tenho um BFF para uma para um serviço frontend só, né? Porque se eu espalhei ele, virou um gator da vida, né? E aí depois eu perco até a rastabilidade de modificar põe, né? A gente tem várias aplicações de BFF espalhada  
**Leandro Oliveira Gomes Corral:** Aqui.  
**Aurelio Saraiva:** aí em vários locais diferentes.  
**Leandro Oliveira Gomes Corral:** Quem nunca passou  
**Aurelio Saraiva:** É,  
**Leandro Oliveira Gomes Corral:** por isso?  
**Aurelio Saraiva:** a gente tem a aplicação BFF na camada do teu cliente e na camada do consultor ao mesmo tempo.  
**Leandro Oliveira Gomes Corral:** Meu Deus. Ah, se for um anedota com isso, a gente passou um tempo lá no bem que tentando matar um monstro. FF que surgiu para uma um pedacinho lá, só que chegou uma época e cara, ele serviu uma quantidade inacreditável de telas e pedaços assim, tipo, era o cara que se ele tinha um pouquinho de lentidão, derrubava a conta inteira, tipo, porque tudo tudo batia nele, era o tipo super bfffzão de tudo. Número Storm Shield, a gente chamava ele de Storm Sheet acontecer. A gente tava esse movimento de pegar, cara, vamos quebrar para ser um BFF para um domínio, para um contexto ali, para um fronte.  
   
 

### 00:21:07

   
**Leandro Oliveira Gomes Corral:** Mas beleza. Ah,  
**Aurelio Saraiva:** Eh,  
**Leandro Oliveira Gomes Corral:** mais  
**Aurelio Saraiva:** acho  
**Leandro Oliveira Gomes Corral:** algum  
**Aurelio Saraiva:** que não,  
**Leandro Oliveira Gomes Corral:** ponto  
**Aurelio Saraiva:** se não tiver dúvida,  
**Leandro Oliveira Gomes Corral:** sobre o  
**Aurelio Saraiva:** eh, no geral, office é isso, gente.  
**Leandro Oliveira Gomes Corral:** Show, show. Ah, aí para para isso. Deixa eu partilhar rapidinho. É, eu eu posso seri um um tempo, né, falando muito com com Edu, a gente começou com cooperação também, bate-papo  
**Aurelio Saraiva:** Ok.  
**Leandro Oliveira Gomes Corral:** eh mais uma vez com o Mcelin também pra gente passar paraos seus forces e ver as integrações também, a parte ali da das filas, algumas coisas também. Eu comecei a detalhar em dois documentos separados. um que tem mais a ver com os seus forces, assim como ele funciona operação ali dentro e outro e da gente pensar, beleza, o que que a gente faz com isso para um novo backoffice, né? Ah, então primeiro ponto, Aurélio, que eu acho que a gente já tá até alinhado, né, que assim, pensando aqui no no sales force, eh, pensaram aqui realmente dividir esse problema em dois mesmo, né?  
   
 

### 00:22:24

   
**Leandro Oliveira Gomes Corral:** Eu quebrei aqui que a gente tem um widget mais do produto e o outro que é o o administramento ali das tarefas em si, né, onde a ideia é a gente se focar no í de baixo, né, que é bem que você tava falando assim, cara, tem um BFF que dado uma oportunidade eu vou conseguir editar ela e tal, meio que tanto faz como eu cheguei até ali, que é um é um trabalho à parte aí que a gente vai ver como é que resolve. Então a ideia seria não a gente não se focar nisso, né, a parte de iniciamento de tarefa em si. Eh, eu fui quebrando aqui a isso aqui é um é um um wire frame assim, um um HTMLzinho assim que eu peguei com base no kit de tela do dos seus forces. pedir pro copilot gerar para mim assim, só para gente ver a os bloquinhos de de dados que tinham por lá, eh, e posicionamento que ele tem, né, para cada campo eu posso penciar dentro ali do Não, cada campo, muito dos campos você pode eh dizer que tá penciado, aprovado. É, e eu fui quebrando, dizendo que lá tem muito essa ideia, ah, você ter ali os blocos de informação e as ações naquele campo em si.  
   
 

### 00:23:39

   
**Leandro Oliveira Gomes Corral:** Aqueles campos são revisáveis, vamos botar assim, né? E e aí eu fui quebrando num nível mais abstrato aqui, reduzir eh do que é essa telinha lá no seus force, né? né? E até pra gente entender se se atende a gente, eu diria que sim, né? Você tem uma parte aí do do título assim que é mais informativo do da oportunidade de tá fazendo. Ah, uma parte mostra as etapas que você tá andando ali naquela proposta, as tags que tão naquela proposta, né? Que hoje ali são calculadas também dentro dos seus fós para dizer algumas alguns metadados, né? e as sessões de informações onde cada item é revisável, né? Então, ser revisável pode ser que ele demande revisão ou não, né? Eh, eu ten que boti do lado, né? algo revisável que eu posso aprovar, pereniciar, rejeitar, que é o que já acontece hoje. Você vai lá e adiciona uma pendência, eh, tem uma parte dos seus fos que ele ou esse negócio aí dispara pro autofim e pia, se não me engano, ah, para ele poder adicionar isso na ali na proposta, né?  
   
 

### 00:24:58

   
**Leandro Oliveira Gomes Corral:** tem uma relação um pouco diferente que até conversando com RDC um tempo atrás, né? Falou que aqui embora tenha por item no em autofim em si, a gente não tem de fato pendência por item, mas por pelo grupo de informação, né? O importante que a gente precisa revisar e colocar o motivo se tá pereniciado ou não. Aí em cima disso aqui eu fui pegando já Auréli, eu já tinha parado para olhar, eu só servizar para ver se eu não tava perdendo alguma coisa. Eh, eu tinha pegado os projetos do backoffice e o projeto de person assim como meu exemplo. Ah, então a a ideia já era isso, era nascer já algo que vai ser mais uma caixinha ali dentro desse próprio de backoffice, eh, usando como referência o template que o person usa já pra gente fazer assim. Ah, eu só descrevi aqui como é a interação que já acontece. Eu tava olhando muito person. Ah, onde a gente tem ali o app, o BFF, esse esse server e tal. E então a ideia era surgir ali. Depois v depois eu passo o link da do doc, não vou ler de fato não. Ah, mas eu acho que assim, o principal dor de cabeça que eu acho que vai ter aqui é que para montar esse cara, dado que a gente já vai reescrever, a a minha ideia era a gente pensar como  
   
 

### 00:26:31

   
**Leandro Oliveira Gomes Corral:** é que a gente faz esse backoffice de modo que a gente possa com o tempo ir migrando, pensando em em alto fim, né, migrando um pouco das responsabilidades que ainda tem para fazer com que esse backofice seja um backoffice de low application e coisas de plataforma. Então, por exemplo, hoje a parte de de contrato que tem tem ali, ah, hoje não tem um serviço de plataforma que lida com isso. Até conversando com o Edu, ele falou que tem lá, ah, tem um serviço de BSP. Eu não sei o quanto isso tá aderente ao nosso domínio hoje. Ah, mas hoje a parte contrato na autofim fica ali na parte autofim back end e tal. Ah, e pensando depois para outros eh, né, expandindo isso aqui, talvez para auto equity, outros assim, ah, tem curas muito diferentes. Paraec acho que é pior ainda, tipo, a a low application não é a fonte da verdade, assim, embora tá seria cincado para ela, tem muita coisa do corte, parado em outros lugares. Ah, então uma coisa que a gente estava pensando era como que a gente pensa nesse nesse back tentar construir esse backof com esse pensamento assim, cara, eu vou tentar fazer um backofice de low application e a gente tentar separar internamente em fosse separação desses domínios, né, domínio aqui de de contrato de de lo tô pensando aqui muito no autofim ainda, mas ver como é que a gente evoluir isso para pra gente pensar assim, cara, o meu  
   
 

### 00:28:13

   
**Leandro Oliveira Gomes Corral:** backoffice ele tá sendo feito pensado no contrato que a gente tem na longo, né, pensando no pattern lá de string Houter, assim, a gente pensar assim, cara, ah, esse cara aqui ele me legado, talvez eu vou ter que usar um ACL ali que vai falar o domínio de contrato que a implantação é pegando em autofim backend e quando isso migrar para algo um pouco mais plataforma, a gente poderia ir lá e desligar esse cara e a gente ir migrando assim aos pouquinhos. Eu acho que o Tofia é um pouco mais fácil porque basicamente tudo dele já tá embora seja na V0 lá na em no application, mas já tá falando muito low application, mas pelo menos a parte contrato não tá. podia ir pensando assim, tem vai falar com uma parte que seria um pouco mais moderna, mas tem que ver ainda como é que como é que isso já se adapta ali. Ou se faz sentido usar, por exemplo, e essa parte de contrato lá de de BSP. Ah, e a gente pensar que o backs vai falar, na verdade, com a estruturas de plataforma e por enquanto ele tá falando com cores que não são plataforma. E a gente ir uniformizando isso, começando ali pro Autofim, ver como é que a gente migra depois.  
   
 

### 00:29:30

   
**Leandro Oliveira Gomes Corral:** Eh, que aí eu acho dor de cabeça, que depois talvez ali autoe equity e vendo como é que a gente faz para esse cara ser um BFF de low application. Pensando muito nisso assim. Ah, então você teria quebrado aqui. Aqui nãoamente são serviços, tá? Eu tô só quebrei em responsabilidade assim. da gente pensar, cara, tem algo que eu vou rotear assim e ter separado as ACLs assim de cada domínio. E aqui separado boti que por exemplo, né, os serviços legais, outra fbin e o que eu sei que é de plataforma que a ideia era ser mais focado neles. É, e eu fiz uma descrição de cada um e coloquei aqui uma, o que seria uma, ah, mas não tá nada isso aqui, uma uma interação disso, né, da gente ah ter uma decisão, né? Aí a gente pode pensar de migrar a parte do domínio, não, para ver se ele bate numa parte mais plataforma agora, uma parte mais legada. como que a gente poderia poderia fazer isso? Ah, isso é o ponto que a gente tá agora. Ah, eu agora o RD que voltou de fer me der a gente parar e fazer mais whiteboarding em cima disso, assim, pra gente estressar mais isso e ver como que a gente operacionaliza essa ideia para autofim.  
   
 

### 00:31:03

   
**Leandro Oliveira Gomes Corral:** Mas assim, acho que a mensagem que eu queria trazer é, ah, queria pensar o máximo possível como que eu faço um backoffice com menos interferência do produto ao fim, pensando o máximo possível ali em low ou application. E se tiver oportunidade talvez de incrementar application para dar suporte, a gente poderia fazer ou talvez fasear, né, com assim, olha, por enquanto aqui eu vou pegar em autofim, mas eu já penso que eu tenho que dar suporte na no application. V1, né? Ainda tem outra parada, né? A gente tem que migrar ainda da V0 para V1. Mas eu tinha pensado a gente pensar na V1 ali, eh, e teria esse espaço também de fazer ainda essa migração da V0 para V1 pra gente conseguir usar o máximo possível da V1 para esse backoffice. Eh, quiser me interromper, fique  
**Daniela Borges:** Yeah.  
**Leandro Oliveira Gomes Corral:** à vontade, tá? Eu falo demais, mas assim, eu tô focando menos do no negócio em si e tal, porque a gente já tem, tipo, a a lógica de negócio já tá tá feita ali, né, dentro de altofim, a esteira e tal. A ideia não é mudar isso, mas mas como é que a gente faz para ter algo que eu posso gradualmente ir matando essas responsabilidades que não deveriam estar sistemas internos e migrando mais pra plataforma, porque aí a gente poderia mais facilmente eh colocar eh outros produtos, né?  
   
 

### 00:32:29

   
**Leandro Oliveira Gomes Corral:** E sei lá, de cara que eu penso em autoequity, que é o que eu tô com mais contexto por enquanto. Eh, é isso. Alguém quer comentar alguma  
**Daniela Borges:** esses  
**Leandro Oliveira Gomes Corral:** coisa?  
**Daniela Borges:** dias, né, quando eu eu e o Mocelin colocamos lá no canal que a gente vai desabilitando os pipefes, né, aí alguém aí eu coloquei como algum próximo passo futuro lá a  
**Leandro Oliveira Gomes Corral:** Hum.  
**Daniela Borges:** gente fazer a migração  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Daniela Borges:** para um um novo backoffice, né? Aí o pessoal já ficou meio voroçado assim, tipo, não tô sabendo que iniciativa é essa, tal. Eh, aí tô pensando, acho que agora a gente tem que combinar aqui com o Sony também para organizar isso, um kickof assim da da iniciativa mesmo com negócios, né, e combinar porque a gente vai precisar  
**Leandro Oliveira Gomes Corral:** Eh,  
**Daniela Borges:** eh deles pra gente mapear também. Eh, eu sei que já tiveram algumas conversas, né, com os times de formalização, mas oficialmente envolvê-las aí pra gente desenhar exatamente como deve ser, né, esse novo backofice.  
**Leandro Oliveira Gomes Corral:** é, eu fico só pensando assim, talvez pra gente  
**Daniela Borges:** Eh,  
**Leandro Oliveira Gomes Corral:** e também tomar cuidado para misturar os problemas,  
   
 

### 00:33:46

   
**Daniela Borges:** vai vir  
**Leandro Oliveira Gomes Corral:** sabe?  
**Daniela Borges:** um monte  
**Leandro Oliveira Gomes Corral:** Porque  
**Daniela Borges:** de sugestão  
**Leandro Oliveira Gomes Corral:** no ctinho novo  
**Daniela Borges:** do que deveria  
**Leandro Oliveira Gomes Corral:** eh  
**Daniela Borges:** ser, né?  
**Leandro Oliveira Gomes Corral:** aquela oportunidade de fazer  
**Daniela Borges:** É,  
**Leandro Oliveira Gomes Corral:** a cartinha de  
**Daniela Borges:** é  
**Leandro Oliveira Gomes Corral:** Papai  
**Daniela Borges:** verdade,  
**Leandro Oliveira Gomes Corral:** Noel  
**Daniela Borges:** é  
**Leandro Oliveira Gomes Corral:** infinita,  
**Daniela Borges:** verdade,  
**Leandro Oliveira Gomes Corral:** sabe? Ai meu Deus, eu queria tudo nesse negócio. Então é partido que o senor Força me que dá suporte pra gente ter, a gente já  
**Daniela Borges:** é  
**Leandro Oliveira Gomes Corral:** tem  
**Daniela Borges:** verdade.  
**Leandro Oliveira Gomes Corral:** um um domínio conhecido, já sabe as coisas ali. E assim é é o que eu tenho na cabeça, sim. Mas por outro lado também tem que pensar o o quanto também eu não vou estar enzando o que tá nos seus force, pensando que eu queria estar uma direção de fazer um backoffice mais geralzão, né? Sen não vou est meio que replicando a experiência seus forces para virar o backoffice  
**Aurelio Saraiva:** Eh, eu  
**Leandro Oliveira Gomes Corral:** lowan crédit, sabe?  
   
 

### 00:34:24

   
**Aurelio Saraiva:** Eu tenho  
**Leandro Oliveira Gomes Corral:** Do futuro.  
**Aurelio Saraiva:** essa essa essa preocupação aí, né, principalmente já vamos pensar novo backoffice, né, e aí  
**Leandro Oliveira Gomes Corral:** Uhum.  
**Aurelio Saraiva:** a gente vai desenhar uma experiência nova e a operação  
**Leandro Oliveira Gomes Corral:** Угу.  
**Aurelio Saraiva:** vai vir com uma lista gigante de coisa que tem que ser paralisada aí. Aí vai para design, pro design pensar em todos os os use casers. Quando vai ver, passou seis meses, a gente não criou uma linha de códigos ali porque a gente tá fazendo descover, descover do que que é mais prioritário no backofice para executar. Eh, então tenho eu tenho essa preocupação, tá? Versos, né, uma estratégia, beleza? Olha, se a gente quer sair do seu esforço,  
**Leandro Oliveira Gomes Corral:** M.  
**Aurelio Saraiva:** a gente precisa sair do seu esforço, então vamos migrar is, né? Claro, não exis eh eh exis exatamente. A gente pode fazer pequenas melhorias e e preparações assim de como é que a gente sai ou reorganiza no futuro, né? Mas eh eu posso fazer uma migração mais mais direcionada com objetivo eh claro que talvez ah eu sair do seu esforço e eu levar para solução beleza.  
   
 

### 00:35:30

   
**Aurelio Saraiva:** Matei isso aí já  
**Daniela Borges:** Sì.  
**Aurelio Saraiva:** queria inclusive talvez alguma separação interna ali de eh que me possibilita pensar em novas fichas no futuro, né? Mas eu foquei única e exclusivamente  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Aurelio Saraiva:** no que existe,  
**Daniela Borges:** Eh, não  
**Aurelio Saraiva:** né?  
**Daniela Borges:** acho que acho que a gente deveria por essa abordagem. a gente mais comunicar as áreas  
**Leandro Oliveira Gomes Corral:** Ja.  
**Daniela Borges:** impactadas, mas menos trazê-los como protagonista, assim para não virar uma demanda de simplificação de backoffice, de sei lá, de mil melhorias que estão no backlog deles ali, nunca conseguiram ser ouvidos.  
**Aurelio Saraiva:** É que senão a gente vai escutar a famosa frase, né? Já que  
**Daniela Borges:** É, sim,  
**Aurelio Saraiva:** já que eu tô faz isso, vamos fazer isso também.  
**Daniela Borges:** sim.  
**Leandro Oliveira Gomes Corral:** Exato, né? Aproveita  
**Henrique Hideki:** Tem  
**Leandro Oliveira Gomes Corral:** aí,  
**Henrique Hideki:** outro,  
**Leandro Oliveira Gomes Corral:** né?  
**Henrique Hideki:** né?  
**Leandro Oliveira Gomes Corral:** Aí esquivar já até trazer uma já traz uma proposta para ó, galera, é isso aqui e e ver que que vocês acham, mas  
   
 

### 00:36:25

   
**Henrique Hideki:** É porque  
**Leandro Oliveira Gomes Corral:** não  
**Henrique Hideki:** também  
**Leandro Oliveira Gomes Corral:** tá tanto  
**Henrique Hideki:** se a gente  
**Leandro Oliveira Gomes Corral:** aberta  
**Henrique Hideki:** trouxeris  
**Leandro Oliveira Gomes Corral:** a discussão assim.  
**Henrique Hideki:** tem a curva de aprendizado a menos aí na como fazer deixar exatamente como eles  
**Leandro Oliveira Gomes Corral:** É,  
**Henrique Hideki:** usam  
**Leandro Oliveira Gomes Corral:** também  
**Henrique Hideki:** atualmente  
**Leandro Oliveira Gomes Corral:** esse ponto é importante, né?  
**Henrique Hideki:** e tira esse tempo  
**Leandro Oliveira Gomes Corral:** O operação.  
**Henrique Hideki:** de treinamento também.  
**Daniela Borges:** Perfeito.  
**Leandro Oliveira Gomes Corral:** Uhum. Eh, é, é, é, el preocupação minha amigo, sabe? Não virar uma coisa infinita. Por isso que para mim tava pensando muito assim, cara, partindo o pressuposto que eu vou implementar o que tá ali, porque o foco agora é, cara, a gente quer parar de depender de um parceiro,  
**Aurelio Saraiva:** อ  
**Leandro Oliveira Gomes Corral:** quer ter uma coisa que é mais fácil pra gente estender aqui, sei lá, pode ser que depois a gente fala assim: "Cara, isso aqui não tá legal pra gente usar em auto equity, em home equity, talvez. Então, é mais fácil eu mudar aqui o meu front, que tá aqui interno do nosso módulo aqui, do que mudar a tela lá no seus forces.  
   
 

### 00:37:18

   
**Leandro Oliveira Gomes Corral:** a gente faz. Eh, mas eu acho que o principal aí, tirando o fronte, a gente pensar que que no final o que a gente tem já tá dando suporte às plataformas, eh, ah, eu acho que vai ser mais fácil depois  
**Aurelio Saraiva:** Так.  
**Leandro Oliveira Gomes Corral:** a gente criar uma experiência mais uniforme, sabe? Que a gente pode fazer uma coisa nos produtos também, cara. Vamos fazer os produtos começarem a usar mais as plataformas. Pode ser até mais um push pros produtos usarem mais, sabe? Porque F, cara, se você tiver usando mais plataformas, o backoffice tá meio que de graça assim,  
**Daniela Borges:** E Leandro, daí  
**Leandro Oliveira Gomes Corral:** né?  
**Daniela Borges:** você acha que com o que já foi mapeado até agora  
**Leandro Oliveira Gomes Corral:** Pode ser uma coisa boa.  
**Daniela Borges:** do time de negócios, a gente já tem o suficiente para para desenhar o novo?  
**Leandro Oliveira Gomes Corral:** Cara, eu eu acho do ponto de vista de arquitetura, acho que sim, já dá daria pra gente montar a base e tentar pensar mais em low, assim. Ah, aí, mas aí eu eu não sei, talvez podia ter uma coisa pra gente pensar como é o como é esse front. Ah, eu eu fiz um desenho ali realmente muito pensado na distribuição assim, seus force e eu ia fazer uma coisa bem bem usando os componentes que já tá lá, assim, muita coisa assim e teria uma carinha muito parecida com isso aqui, sabe?  
   
 

### 00:38:48

   
**Leandro Oliveira Gomes Corral:** que é uma cara meio seus force mesmo, usando componente material UI, isso aqui nem tanto, mas que tá lá seria uma coisa meio assim, eh, e vida que segue assim, seria meio parecido com seus forces, que é tem aqui umas ações lá embaixo.  
**Gabriel Mocelin:** Eu achei que a  
**Leandro Oliveira Gomes Corral:** Eh,  
**Gabriel Mocelin:** gente ia se livrar dessa tripa gigante de campos,  
**Leandro Oliveira Gomes Corral:** não sei.  
**Gabriel Mocelin:** mas tudo bem, não  
**Aurelio Saraiva:** É,  
**Gabriel Mocelin:** tem muito o  
**Aurelio Saraiva:** é,  
**Gabriel Mocelin:** que fazer.  
**Aurelio Saraiva:** é, mas talvez no primeiro momento que é, que a gente tá falando de migração, né? Eh, quanto menosção que a gente tiver de inclusive de produtividade, como a galera também trabalha, eh, facilita também, né? Eh, não, talvez não seja o ideal,  
**Leandro Oliveira Gomes Corral:** Ага.  
**Aurelio Saraiva:** né? O ideal talvez  
**Gabriel Mocelin:** Ah.  
**Aurelio Saraiva:** a gente iria chamar design para ajudar a gente, repensar, der fluxo, experiência, mas dentro daquela história para ficar lá um ciclo internamente, né? Eh, pessoalmente se a gente quiser, porque a gente não precisa sair  
**Leandro Oliveira Gomes Corral:** Угу.  
   
 

### 00:39:38

   
**Aurelio Saraiva:** de algum lugar, né? Então é mais fácil, é mais fácil  
**Leandro Oliveira Gomes Corral:** Угу.  
**Aurelio Saraiva:** depois que eu tiver tudo migrado, ó, vou migrar essa tela aqui, aí eu preciso envolver o pessoal para fazer otimização, né? Então, no primeiro momento eu seguiria no no que eles  
**Gabriel Mocelin:** Não,  
**Aurelio Saraiva:** já  
**Gabriel Mocelin:** perfeito.  
**Aurelio Saraiva:** usam eh em si, tá? Inclusive isso entregaria um pouco mais autonomia para vocês, sem depender tanto do time de designar e construir telas, tá? Eh, e já tá  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Aurelio Saraiva:** ali já com todos os componentes prontos, tá?  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Aurelio Saraiva:** E uma dica aí que, p\*\*\*, eu acabei usando muito no backofice, tanto do consignado trabalhador quanto no backoffice de person, tá gente? Eh, IA, tá? A IA ela eh qualquer compil da vida aí GBT, ela entende muito, mas muito, muito bem como funciona. Você passa as especificações que ela quer e ela constrói a tela  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Aurelio Saraiva:** inteira, a tela inteira para você, sabe?  
   
 

### 00:40:38

   
**Aurelio Saraiva:** Claro, não é um copy paste ali você vai jogar, mas você é um copypas  
**Leandro Oliveira Gomes Corral:** Ага.  
**Aurelio Saraiva:** paste você muda alguns parâmetros, mas eh 90% do código que é que iria te dar um ler na nos dedos aí, tá? Ele escreveu para você, tá? Então  
**Gabriel Mocelin:** M.  
**Aurelio Saraiva:** assim, eu economizei muito tempo aí, cara, mas muito tempo mesmo com com  
**Leandro Oliveira Gomes Corral:** Вот.  
**Aurelio Saraiva:** Iá, tá? Porque aí acontece o código que eu tô escrevendo.  
**Daniela Borges:** Muito bom.  
**Leandro Oliveira Gomes Corral:** É, eu até mostrar uma parada aqui. Ã, pera aí. Esse negócio que eu tava falando da da IA, isso aqui foi uma parada que eu fui fazendo assim, eu peguei, vamos lá, só mostrando rapidinho. Eu peguei, e cara, perdi minha. Eu peguei isso aqui para ele, ó. Tem essa parada aqui. Peguei, tirei um print desse miro aqui com esse pedaço. Isso aqui, peguei os textos que eu tava, que eu escrevi aqui nesse FC e falei para ele, brilha.  
   
 

### 00:41:54

   
**Leandro Oliveira Gomes Corral:** Peixe para ele fazer. Ah, é claro, aqui entra uma outra parada também que foi o um uma outra série de prontos que eu criei para para ajudar a me planejar dele pegar, quebrar tarefinhas e ir andando nas tarefas e tal, né, que aí já é outra iniciativa do lab a code e tal que eu tô tocando também. Aí, cara, aqui tem zero intervenção minha, assim, não fui deixando ele fazer e fui revisando assim, basicamente, né? Minha intervenção foi mais de revisar e corrigir algum algumas paradas. E fez umas cagadinhas que eu corrigi, mas em geral acabou fazendo. Ah, então lá aqui  
**Aurelio Saraiva:** Ah, eu achei que era uma imagem  
**Leandro Oliveira Gomes Corral:** aprovar  
**Aurelio Saraiva:** só.  
**Gabriel Mocelin:** Caraca,  
**Aurelio Saraiva:** Eu  
**Gabriel Mocelin:** eu  
**Leandro Oliveira Gomes Corral:** botar  
**Gabriel Mocelin:** também  
**Leandro Oliveira Gomes Corral:** assim, ó. Aprovado,  
**Aurelio Saraiva:** achei,  
**Leandro Oliveira Gomes Corral:** rejeitado.  
**Aurelio Saraiva:** eu achei, eu achei que  
**Gabriel Mocelin:** já  
**Aurelio Saraiva:** imagem.  
**Leandro Oliveira Gomes Corral:** Nada.  
**Gabriel Mocelin:** para semana  
   
 

### 00:42:41

   
**Leandro Oliveira Gomes Corral:** Isso aqui,  
**Gabriel Mocelin:** que vem tá pronto  
**Leandro Oliveira Gomes Corral:** cara, tu  
**Gabriel Mocelin:** nesse  
**Leandro Oliveira Gomes Corral:** não tem noção.  
**Gabriel Mocelin:** ritmo.  
**Leandro Oliveira Gomes Corral:** Pera aí, cara. Pô, pera aí, cara. Ó, você não tem noção. E isso aqui é uma aplicação que ele tá rodando. Pera aí, ó. Deixa eu aqui. Ele já tá rodando com Eu rodei o, ó, PN- RVE. Eu peguei o templates lá e falei para ele, cara, usando essa base aqui, se vire nessa base. Ele já ele fez na seguindo a base do código nosso aqui. Eu dei o nome backoffice loan loa tal, ele tá subindo aqui, então ele não fez algo do zero, ele tá seguindo arquitetura nossa e ele montou tudo assim para mim. Eh, e pelo menos o visual assim já deu uma ajuda maneira assim. Eu tava fazendo para para experimentar e tal. Então, o que você tá falando? Acho que vai ajudar para caramba pra gente pegar e dar esse bootstrapzão assim da da tela, dado que é muita coisa boa, sabe?  
   
 

### 00:43:46

   
**Leandro Oliveira Gomes Corral:** Muito muito campo, muita parada assim, dá pra gente ver. E isso aí acho que vai ajudar bem. Ah, ainda botei aqui campo de comentário também. Eh, só fazer esse negócio aqui. Acho que vai vai ajudar bastante também pra gente ter nem que seja uma uma VER assim para mostrar.  
**Daniela Borges:** Excelente. Então, próximos passos aqui  
**Leandro Oliveira Gomes Corral:** Bem,  
**Daniela Borges:** é a gente  
**Gabriel Mocelin:** Ah.  
**Leandro Oliveira Gomes Corral:** é isso.  
**Daniela Borges:** pensar na quebra aqui, então, né, da antes a gente deveria, é uma premissa a gente tá em na V1 de loan,  
**Leandro Oliveira Gomes Corral:** É.  
**Daniela Borges:** né,  
**Gabriel Mocelin:** Ah.  
**Leandro Oliveira Gomes Corral:** Eu  
**Daniela Borges:** ou não?  
**Leandro Oliveira Gomes Corral:** gostaria, mas é uma coisa que sinceramente eu não consegui debruçar muito, cara. Quer ver assim, qual o tamanho do buraco? O Edu fez um documento quilométrico diferenciado versus de V1, mas seria legal a gente tá na V1. Ah, porque aí assim, eu queria fazer o backofice muito focado na AV1, né? Isso seria uma uma coisa bacana. Mas se o buraco for muito grande, a gente faz na V0 nesse mesmo esquema.  
   
 

### 00:44:55

   
**Leandro Oliveira Gomes Corral:** A V0 acaba sendo um pedaço que a gente vai ter que eh manter compatibilidade  
**Aurelio Saraiva:** É,  
**Leandro Oliveira Gomes Corral:** por um  
**Aurelio Saraiva:** eu  
**Leandro Oliveira Gomes Corral:** tempo,  
**Aurelio Saraiva:** minha  
**Leandro Oliveira Gomes Corral:** mas se  
**Aurelio Saraiva:** minha  
**Leandro Oliveira Gomes Corral:** a gente pudesse migrar era melhor,  
**Aurelio Saraiva:** minha  
**Leandro Oliveira Gomes Corral:** né?  
**Aurelio Saraiva:** opinião, apesar Eu gostaria muito que me a gente matasse a V zero, tá? Mas minha opinião é que eu acho que tem que separar o  
**Leandro Oliveira Gomes Corral:** Uhum.  
**Aurelio Saraiva:** os projetos, tá? Eh, porque eu acho que eh a gente entra na mesmo na frase que eu comentei ali,  
**Leandro Oliveira Gomes Corral:** Uhum.  
**Aurelio Saraiva:** já que, né,  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Aurelio Saraiva:** já que eu tô fazendo backoffice, eu vou fazer isso também. Eh, e aí a gente vai acabar entrando talvez em cenários onde ou vocês vão ter que revisar regras de negócio que tá lá no autofim API que da independência de auto de V0. Então assim, não é só consumir o backoffice de não é só consumir as IP que já existem hoje, mas também é trocar eh regras de negócio que estão por trás da dos negócios, né?  
   
 

### 00:45:47

   
**Aurelio Saraiva:** Eh, eu acho que pode aumentar muito mais a complexidade aí, tá? Eh, eu tentaria separar aí  
**Leandro Oliveira Gomes Corral:** Uhum.  
**Aurelio Saraiva:** o esse  
**Leandro Oliveira Gomes Corral:** Tá.  
**Aurelio Saraiva:** cenário até inclusive eh eh mesmo que tá mesmo que você faça alguma coisa específica para outro fim nesse momento, tá? Eh, tipo,  
**Leandro Oliveira Gomes Corral:** Угу.  
**Aurelio Saraiva:** sem se preocupar em pensar, p\*\*\*, vou pensar um negócio genérico  
**Leandro Oliveira Gomes Corral:** Tá.  
**Aurelio Saraiva:** para auto  
**Leandro Oliveira Gomes Corral:** Угу.  
**Aurelio Saraiva:** bom.  
**Gabriel Mocelin:** M.  
**Aurelio Saraiva:** Acho que, eh, a gente pode fazer o front ind e depois a gente vê como levar o o o auto eh auto fim para dentro da da da V1, né? Porque auto também tem que usar a V1, né? Por mais que eles usam, eles usam pela metade também, não é 100%. Então eu talvez pra gente pensar numa tela que seja compatível com os dois, todo mundo tem que usar ali plenamente. Aí a gente olha a similaridade e começa a pensar o que que eu consigo fazer em  
**Leandro Oliveira Gomes Corral:** Uhum.  
   
 

### 00:46:46

   
**Aurelio Saraiva:** comum, né? Porque hoje cada um tá numa direção diferente, né? Ainda aí é minha minha minha opinião, assim, né?  
**Leandro Oliveira Gomes Corral:** É,  
**Aurelio Saraiva:** Mas aí você segue,  
**Leandro Oliveira Gomes Corral:** é por isso que assim para  
**Aurelio Saraiva:** aí  
**Leandro Oliveira Gomes Corral:** conseguir  
**Aurelio Saraiva:** eu  
**Leandro Oliveira Gomes Corral:** ter  
**Aurelio Saraiva:** ajudo  
**Leandro Oliveira Gomes Corral:** um  
**Aurelio Saraiva:** o conselho que você decidir.  
**Leandro Oliveira Gomes Corral:** Aham. Não, tranquilo. Eh, porque o que eu tava pensando, a gente tem uma tela mais baseado em realmente o V1, que eu tô acusando V1 com a nossa plataforma em si, e teria ali uma camada de tradução, né? Mas eu também não sei assim o o quão facilmente traduzível é, se é que é, né? Ah, entre um em outro e tal, para manter uma compatibilidade entre os dois pra gente conseguir fazer gradual, né? Talvez vha mais a pena o que você tá falando agora assim, pensando até em timing, a gente pensar talvez mais focado em alto fim. Pode até tentar estruturar aqui interno como é que como é que isso fica aqui, mas talvez não  
   
 

### 00:47:45

   
**Aurelio Saraiva:** É  
**Leandro Oliveira Gomes Corral:** focar  
**Aurelio Saraiva:** porque eu  
**Leandro Oliveira Gomes Corral:** tanto  
**Aurelio Saraiva:** acho que tem,  
**Leandro Oliveira Gomes Corral:** em  
**Aurelio Saraiva:** ó, é que eu acho que  
**Leandro Oliveira Gomes Corral:** V1,  
**Aurelio Saraiva:** nessa migração  
**Leandro Oliveira Gomes Corral:** talvez,  
**Aurelio Saraiva:** aí,  
**Leandro Oliveira Gomes Corral:** né?  
**Aurelio Saraiva:** tá? Eh, acho que o primeiro ponto, né? Eh, migrar já pro backofice da estrutura,  
**Leandro Oliveira Gomes Corral:** Угу.  
**Aurelio Saraiva:** ele já tem um ganho em termos de engenharia também aí de compartilhamento, tá? de parização.  
**Daniela Borges:** Угу.  
**Aurelio Saraiva:** A gente tem dois possíveis componentes que a gente consegue também já desenvolver de forma compartilhada com alto para ser utilizado em alto, não que alto vai est utilizando de imediato. Um deles é a parte de carteira que a gente vamos tentar extrair isso aí para um negócio genérico, né? OK? Então  
**Leandro Oliveira Gomes Corral:** Угу.  
**Aurelio Saraiva:** a gente não precisa fazer específico para autofim. Já  
**Leandro Oliveira Gomes Corral:** Угуm.  
**Aurelio Saraiva:** eh a outra opção foi o que a gente comentou ontem ali, talvez existe uma possibilidade que é a timeline, né?  
   
 

### 00:48:27

   
**Aurelio Saraiva:** questão de comentário, como é que a galera escreve timeline ali, porque eu posso já também criar uma estrutura de timeline que que é que seja utilizado aqui em alto  
**Daniela Borges:** Trav,  
**Aurelio Saraiva:** fim, tá bom? Só eu.  
**Leandro Oliveira Gomes Corral:** E trovou.  
**Aurelio Saraiva:** Oi. Eu que travei.  
**Daniela Borges:** voltou, voltou.  
**Aurelio Saraiva:** Tá.  
**Leandro Oliveira Gomes Corral:** É trovar. Só só. Só fazer um parênteses, Aurélio, só para trazer até pro mocelinho, uma coisa que eu tava falando com a Auréliia ontem, Celinho, é é que você tinha mostrado, você acho que você comentou isso e também na operação deu para ver que tem uma parte lá de comentários  
**Gabriel Mocelin:** Sim,  
**Leandro Oliveira Gomes Corral:** lá que o pessoal coloca no seus force e vendo lá que a galera meio que seguia  
**Gabriel Mocelin:** e  
**Leandro Oliveira Gomes Corral:** com isso também, tipo, ah,  
**Gabriel Mocelin:** cria  
**Leandro Oliveira Gomes Corral:** vai  
**Gabriel Mocelin:** uma  
**Leandro Oliveira Gomes Corral:** pra  
**Gabriel Mocelin:** tesque,  
**Leandro Oliveira Gomes Corral:** OPS,  
**Gabriel Mocelin:** cria  
**Leandro Oliveira Gomes Corral:** aí  
**Gabriel Mocelin:** uma  
**Leandro Oliveira Gomes Corral:** opice  
**Gabriel Mocelin:** tarefa  
**Leandro Oliveira Gomes Corral:** olha  
   
 

### 00:49:09

   
**Gabriel Mocelin:** pro  
**Leandro Oliveira Gomes Corral:** também  
**Gabriel Mocelin:** para  
**Leandro Oliveira Gomes Corral:** comentário,  
**Gabriel Mocelin:** time  
**Leandro Oliveira Gomes Corral:** olha  
**Gabriel Mocelin:** de  
**Leandro Oliveira Gomes Corral:** um  
**Gabriel Mocelin:** ops,  
**Leandro Oliveira Gomes Corral:** monte de coisa assim,  
**Gabriel Mocelin:** para  
**Leandro Oliveira Gomes Corral:** né?  
**Gabriel Mocelin:** saber como proceder, se tem alguma coisa um pouco mais específica em cada caso e tal, apesar de levar também,  
**Leandro Oliveira Gomes Corral:** É.  
**Gabriel Mocelin:** por exemplo, numa pendência, o motivo da pendência  
**Leandro Oliveira Gomes Corral:** Então,  
**Gabriel Mocelin:** já se cria automaticamente, né? O comentário é o adicional mesmo.  
**Leandro Oliveira Gomes Corral:** aham, porque hoje no MDO, por exemplo, de autoe equity, o pessoal seguia é a mesma coisa, só que tem a estrutura lá de timeline. Aí  
**Gabriel Mocelin:** Ah.  
**Leandro Oliveira Gomes Corral:** o pessoal vai, olha a timeline para ver o que que tem lá e porque o cara quer se guiar, ele quer ter  
**Aurelio Saraiva:** É,  
**Leandro Oliveira Gomes Corral:** ali  
**Aurelio Saraiva:** então,  
**Leandro Oliveira Gomes Corral:** contexto,  
**Aurelio Saraiva:** e aí tem  
**Leandro Oliveira Gomes Corral:** né?  
**Aurelio Saraiva:** essa  
**Leandro Oliveira Gomes Corral:** É  
**Aurelio Saraiva:** outra  
**Leandro Oliveira Gomes Corral:** uma  
**Aurelio Saraiva:** possibilidade  
   
 

### 00:49:42

   
**Leandro Oliveira Gomes Corral:** coisa pra gente  
**Aurelio Saraiva:** aí  
**Leandro Oliveira Gomes Corral:** reusar.  
**Aurelio Saraiva:** também, né, que a gente pode também tentar extrair  
**Leandro Oliveira Gomes Corral:** M.  
**Aurelio Saraiva:** esse esse conceito de tim para fora, né, de forma genérica que possa ser auxiliado em alto fim, né, mas a gente já pode também matar essa timeline do de auto equity, né, que ou seja, eh, não é só na timeline, mas é um mato um pedaço do cor, né,  
**Daniela Borges:** Uhum.  
**Aurelio Saraiva:** um pedaço não,  
**Gabriel Mocelin:** E a gente  
**Aurelio Saraiva:** um bom um bom  
**Gabriel Mocelin:** a gente volta  
**Aurelio Saraiva:** é um bom pedaço do cor, na verdade.  
**Gabriel Mocelin:** e a gente volta para o E já que a gente vai mexer ali, então se a gente fazer  
**Daniela Borges:** Eh, mas aí pensando nos times, assim, essa eh o a timeline e a parte de carterização ali,  
**Gabriel Mocelin:** M.  
**Daniela Borges:** será que isso tudo tá priorizado para esse segundo semestre agora, Aurélio? aí contigo,  
**Aurelio Saraiva:** Eh, estamos estamos tentando fazer a poque para validar tudo aí. Já  
**Daniela Borges:** tá?  
**Aurelio Saraiva:** aí o Leandro o Leandro tá comigo aí já.  
   
 

### 00:50:37

   
**Daniela Borges:** Eline é novo, né?  
**Leandro Oliveira Gomes Corral:** Então,  
**Aurelio Saraiva:** É  
**Leandro Oliveira Gomes Corral:** mas a  
**Aurelio Saraiva:** terminar  
**Leandro Oliveira Gomes Corral:** carteira  
**Aurelio Saraiva:** a gente terminar  
**Leandro Oliveira Gomes Corral:** timeline  
**Aurelio Saraiva:** a gente descobriu ontem, tá?  
**Daniela Borges:** Tá.  
**Aurelio Saraiva:** Você  
**Leandro Oliveira Gomes Corral:** é timeline  
**Daniela Borges:** Aham.  
**Leandro Oliveira Gomes Corral:** é outra  
**Aurelio Saraiva:** se assim  
**Leandro Oliveira Gomes Corral:** coisa,  
**Aurelio Saraiva:** se a gente não conseguir organizar segue a vida  
**Leandro Oliveira Gomes Corral:** né?  
**Aurelio Saraiva:** do jeito que vocês  
**Daniela Borges:** Como é  
**Aurelio Saraiva:** querem  
**Daniela Borges:** hoje, né? Aham.  
**Aurelio Saraiva:** do jeito que vocês têm, tá? Aí se a gente puder, a gente a gente  
**Leandro Oliveira Gomes Corral:** Uhum.  
**Aurelio Saraiva:** encaixa. Mas não é para ser um bloqueante aí, tá?  
**Daniela Borges:** Beleza.  
**Aurelio Saraiva:** Eh, a carteira, a carteira sim, eu tô eu tô me esforçando aqui  
**Leandro Oliveira Gomes Corral:** M.  
**Aurelio Saraiva:** pra gente sair já com uma solução cross, tá?  
**Gabriel Mocelin:** M.  
**Aurelio Saraiva:** Isso, isso sim. Tá aí o Leandro tá muito junto aí também nessa frente aí para fazer as po aí, entender com os fornecedores, né?  
   
 

### 00:51:11

   
**Aurelio Saraiva:** Entender como é que funcionaria isso aí.  
**Leandro Oliveira Gomes Corral:** É, tá que a gente faça  
**Daniela Borges:** Não.  
**Leandro Oliveira Gomes Corral:** o primeiro  
**Daniela Borges:** E eu  
**Leandro Oliveira Gomes Corral:** case  
**Daniela Borges:** tava  
**Leandro Oliveira Gomes Corral:** aqui,  
**Daniela Borges:** anando  
**Leandro Oliveira Gomes Corral:** né?  
**Daniela Borges:** aqui os benefícios,  
**Leandro Oliveira Gomes Corral:** Sem fim.  
**Daniela Borges:** assim, os ganhos de de engenharia  
**Leandro Oliveira Gomes Corral:** Eh,  
**Daniela Borges:** habilitadora aí para uma futura unificação das esteiras autoequity, enfim, e a redução de custos ali da gente ir saindo,  
**Gabriel Mocelin:** M.  
**Daniela Borges:** sai uma grande parte ali de uso de seus force Mulissoft e depois benefícios vai precisar fazer a mesma coisa.  
**Gabriel Mocelin:** Usei  
**Leandro Oliveira Gomes Corral:** é em torno de, acho que eu tava vendo, é, dá da dá quase 30%. % da dos assentos são de alto fim  
**Aurelio Saraiva:** É, eu acho que  
**Leandro Oliveira Gomes Corral:** no  
**Aurelio Saraiva:** maior,  
**Leandro Oliveira Gomes Corral:** seus fós  
**Aurelio Saraiva:** maior é  
**Leandro Oliveira Gomes Corral:** então  
**Aurelio Saraiva:** benefício  
**Leandro Oliveira Gomes Corral:** já  
**Aurelio Saraiva:** ainda.  
**Leandro Oliveira Gomes Corral:** daria  
**Aurelio Saraiva:** Ainda  
**Leandro Oliveira Gomes Corral:** para uma redução.  
**Aurelio Saraiva:** não sei como, não sei como, mas maior parece que é benefício,  
   
 

### 00:52:02

   
**Leandro Oliveira Gomes Corral:** É,  
**Aurelio Saraiva:** mas é benefício não usa na parte de B2C,  
**Leandro Oliveira Gomes Corral:** não é  
**Aurelio Saraiva:** né?  
**Leandro Oliveira Gomes Corral:** benefício.  
**Aurelio Saraiva:** Ele usa na parte eh, né, B se e ah, é uma  
**Gabriel Mocelin:** tudo.  
**Aurelio Saraiva:** estrutura à parte lá que eles têm que assim eh não é algo conectado com backoffice nosso para eles aprovar, para eles acompanhar, eh, meio para uma estrutura de contato e estrutura de BQB para empresa, sabe? Então, assim, eh, nem tá conectado com o nosso ecossistema direito, esse essas esses negócios aí.  
**Daniela Borges:** Entendi.  
**Gabriel Mocelin:** É, sempre foi um desejo do pessoal, mas eles usam e e chama-se de BC e BB, mas é bem isso que você falou. nunca foi integrado efetivamente. Tá, a única integração efetivamente que a gente tem é com Hermes e só e passa pela via pela Mulisoft, mas é na carterização, daí volta aquele ponto da coisa boa que seus fores faz onde que é a caracterização.  
**Leandro Oliveira Gomes Corral:** Mamãe.  
**Daniela Borges:** Beleza, gente. Muito obrigada, viu? esclareceu bastante. Acho que agora é planejar o trabalho aqui.  
**Leandro Oliveira Gomes Corral:** É, é, acho que agora tem tem duas coisas, eh, tentar estressar um pouco mais tecnicamente. Aí eu vou até puxar vocês de pra gente escrever e a gente vai ampliando esse doc aqui também. Eu mando o link para vocês também, quiserem comentar e tal também, acho que é legal. E e aí, Sony, você também entrar nisso também  
**Gabriel Mocelin:** Ja.  
**Leandro Oliveira Gomes Corral:** pra gente pensar como que a gente faz uma comunicação que gere  
**Aurelio Saraiva:** О.  
**Sone:** Perfecto.  
**Leandro Oliveira Gomes Corral:** o menos ansiedade possível também, operação e tal. Eh, como é que a gente faz para incluir eles nisso, né?  
**Sone:** Perfeito. Pode deixar. Obrigado.  
   
 

### A transcrição foi encerrada após 00:54:15

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
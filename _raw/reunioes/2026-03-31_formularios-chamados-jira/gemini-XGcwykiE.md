# ð Observações  

 31 de mar. de 2026

## Formulários chamados Jira

Convidados [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Sone \[Fabio Sonehara\]](mailto:fabio.sonehara@creditas.com) [~~Bel Reis~~](mailto:isabel.reis@creditas.com)

Anexos [Formulários chamados Jira](https://www.google.com/calendar/event?eid=MGZjOWlucDFvNGRodjNib3RnMjVxNGEzamIgZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.3llbrt3ra3yk) 

  

### Resumo

Reunião focou na automação e padronização de formulários de tickets para reduzir a carga do N3, visando melhorar a clareza das solicitações e a classificação de urgência.  
  
**Automatizar e Padronizar Formulários**  
O objetivo principal é entender as dores dos desenvolvedores para padronizar formulários de tickets, garantindo coesão e informações completas para evitar o acionamento desnecessário do N3. O time concordou em focar em automações simples para atividades recorrentes, como a alteração da autenticação de token do Clicksign.  
  
**Campo de Criticidade do Ticket**  
Foi identificada a necessidade de adicionar um campo específico para o valor do ticket, sugerindo que chamados acima de R$500 sejam classificados automaticamente como de extrema urgência. Essa inclusão visa melhorar a priorização, já que a tendência é que os solicitantes classifiquem todos os pedidos como urgentes.  
  
**Visão para Triagem e Resolução**  
Discutiu-se a padronização da 'etapa da esteira' para 'categoria' em todas as BUs, permitindo que cada categoria tenha campos específicos e facilite a metrificação. A visão de longo prazo inclui o uso de um agente de IA para realizar uma spike inicial e classificar automaticamente 80% dos problemas sem a intervenção de um desenvolvedor.

### Detalhes

  - **Automatização e Padronização de Formulários**: O propósito da reunião é automatizar processos e padronizar formulários para evitar que os tickets cheguem ao N3. O time planeja entender as dores dos desenvolvedores para padronizar os formulários e garantir que sejam coesos e contenham todas as informações necessárias, evitando a necessidade de chamar várias pessoas para resolver um ticket ([00:00:00](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.q52j6wa25tnt)). Embora seja difícil criar um formulário generalista para toda a Creditas, a meta é chegar o mais próximo possível, talvez incorporando formulários adicionais com especificidades para cada Unidade de Negócio (BU) ([00:02:38](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.wux1borsi534)).
  - **Coleta de Insights e Estratégia de Melhoria**: O Gabriel Mocelin está coletando insights de todos que preencheram o formulário para entender as dores e padronizar os processos, o que será levado à liderança ([00:01:31](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.veiy7aa4dr97)). Eles buscam identificar atividades recorrentes que poderiam ser resolvidas com automações simples, citando como exemplo a automatização para a alteração de autenticação de token do Clicksign de SMS para e-mail no Auto Equity ([00:03:57](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.yc7226hwgua8)). O time se compromete a auxiliar no desenvolvimento dessas automações, o que pode incluir a criação de novas APIs ou campos em sincronia com as equipes ([00:05:16](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.zef0w2uvbtkv)).
  - **Necessidade de Campo Específico para Criticidade de Tickets**: O Sone \[Fabio Sonehara\] destacou que o que foi escrito no formulário já atende às necessidades, mas faltou um campo adicional específico para o produto que lida com o valor do ticket. A equipe sugere que tickets acima de R$500 sejam automaticamente classificados como de extrema urgência, pois isso não é claro no sistema atual, o que afetaria a priorização do time ([00:06:15](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.k466brxexk16)).
  - **Solicitação de Colaboração em Automação e "Dever de Casa"**: O Sone \[Fabio Sonehara\] questionou se a equipe ajudaria no desenvolvimento de automações, como criar uma API para o time N2 fazer reprocessamento, ao que o Gabriel Mocelin respondeu afirmativamente ([00:07:15](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.ak6b384m6xzi)). O Gabriel Mocelin solicitou que as equipes de produto conversem com seus desenvolvedores para coletar mais insights, pois são eles quem sentem as dores no dia a dia, e podem agendar um segundo encontro ou enviar informações de forma assíncrona ([00:08:10](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.qwjspq13tktw)).
  - **Discussão sobre Padronização e Estrutura do Formulário**: O Sone \[Fabio Sonehara\] confirmou que o conteúdo enviado no formulário já foi discutido com o time de desenvolvimento e está alinhado ([00:09:23](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.alzft1e83shg)). Foi sugerido que a "etapa da esteira" atual seja padronizada para todas as BUs como "categoria", o que facilitaria a classificação dos chamados, além de tornar a metrificação mais fácil e permitir que cada categoria tenha seus próprios campos ([00:10:07](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.qwyqudd5l0wh)). O Thyago Ranzula Nemeth enfatizou que os desenvolvedores sofrem porque as descrições dos tickets não são claras e que o ideal é que o formulário seja o mais específico possível para que eles saibam onde procurar o problema ([00:11:02](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.gyp5z04a0khr)).
  - **Visão de Automação para Triagem e Resolução**: O Sone \[Fabio Sonehara\] apresentou uma visão em etapas, sugerindo que o próximo passo seja o ticket aberto acionar automaticamente um agente para realizar uma \*spike\* e identificar o problema sem a intervenção do desenvolvedor ([00:13:08](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.wqyvdxff07fc)). Eles expressaram que 80% do trabalho do N1 poderia ser feito por um agente de IA, e que é necessário documentar e alimentar uma base de conhecimento para que a categorização de problemas como "motores" ou "critica" seja automática, sem depender do usuário ([00:14:08](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.ebh96ndoyrav)).
  - **Medidas Imediatas para Melhoria e Processo de Alteração**: O Sone \[Fabio Sonehara\] apontou que a forma como o formulário está atualmente para \*Home\* está muito ruim e o trabalho está difícil. O Gabriel Mocelin informou que o time de Corporate cuida do Jira e que o Ariel, responsável, pode ser contatado para priorizar as mudanças, mas que provavelmente será necessário abrir um chamado para as alterações ([00:18:23](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.kwiphrs9qzj3)). Foi solicitado ao Gabriel Mocelin que enviasse o conteúdo das mudanças que o Sone \[Fabio Sonehara\] havia preenchido no formulário para que o Thyago Ranzula Nemeth pudesse abrir um chamado e incluir a questão do campo de ticket acima de R$500 para prioridade ([00:19:16](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.jvt713rdv09n)).
  - **Debate sobre Prioridade e Próximos Passos**: Foi debatida a eficácia de incluir um campo de "criticidade", pois o Gabriel Mocelin e o Thyago Ranzula Nemeth consideraram que os solicitantes tendem a classificar todos os seus pedidos como urgentes. A sugestão final foi que o campo apenas perguntasse se o ticket é alto ou não, o que seria uma métrica mais palpável para a triagem, e o Thyago Ranzula Nemeth verificaria outras prioridades antes de abrir o ticket de alteração ([00:20:36](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.xje1jgd334xf)). O Gabriel Mocelin também mencionou o uso do Cork para analisar transcrições de reuniões e gerar insights, uma iniciativa da qual a Head de Design de Produto está participando ([00:21:55](https://docs.google.com/document/d/1iE-fgZUpGF-8sxV9oblH6d_uISa1qRn5JO0XGcwykiE/edit?ouid=108913238464406425154#heading=h.7o2im3riiur6)).

### Próximas etapas sugeridas

  - \[Sone \[Fabio Sonehara\], O grupo\] Estruturar Automações: Estruturar atividades recorrentes para automação. Enviar lista de necessidades ao Gabriel Mocelin.
  - \[Sone \[Fabio Sonehara\], Thyago Ranzula Nemeth\] Conversar Desenvolvedores: Reúna-se com desenvolvedores para entender pontos de dor. Identificar ideias para melhorar processos.
  - \[Gabriel Mocelin\] Agendar Reunião: Agendar um segundo encontro de acompanhamento. Coordenar a conversa com Sone e Thyago.
  - \[Gabriel Mocelin\] Enviar Respostas: Enviar as respostas preenchidas do formulário para Sone.
  - \[Thyago Ranzula Nemeth\] Abrir Chamado: Abrir chamado para o time Corporate (Ariel). Incluir alterações no formulário Home Equity. Adicionar campo para criticidade de tickets acima de 500 mil.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=zhuoGLrmsHakxXJCedx0DxIXOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 31 de mar. de 2026

## Formulários chamados Jira - Transcrição

### 00:00:00

   
**Sone \[Fabio Sonehara\]:** M.  
**Gabriel Mocelin:** e também em relação a N1, N2 e não deixar chegar em N3, né? Basicamente a gente automatiza tudo que puder do que do que entra ali pelo meio ajuda tec e também eh tenta entender com os times, vai tentar entender com os times, né, que é é muito do que eu o que eu tô fazendo aqui agora com vocês, que é para tentar padronizar os formulários para que a gente tenha um padrão dentro da Creditas eh da melhor forma e que ele seja coeso e principalmente ouvir as dores que vocês têm no dia a dia e dos desenvolvedores aí do time, tá gente? Porque quem está sofrendo na pele é esse pessoal. Esse pessoal vai pegar o ticket, esse ticket tá com metade das informações, tem que chamar cinco pessoas para tentar entender o que que tá acontecendo para daí botar na massa e resolver, né? Então acho que essa essa é a ideia do time do do desse time e esse é o propósito dessa reunião, tá? Então o que que que aconteceu? O Igor rodou um um formulário alguns dias atrás, né? o Igor Oliveira, nosso R de produto, e lá tem uma série de de questionamentos, eh, onde o Sony, acho que foi o Sonic que acabou preenchendo, né?  
   
 

### 00:01:31

   
**Gabriel Mocelin:** Eh, pontuou algumas coisas em relação a o que tá em juiz corpo dele. E aí eu vou compartilhar aqui com vocês as respostas do Sony. E o primeiro um espaço para ouvir vocês, tá? Eh, eu quero ouvir um pouco mais o que que vocês têm de de pontuações em relação ao que já existe hoje, o que vocês entendem que pode melhorar e tudo mais. Então, o meu o meu trabalho aqui agora, se vocês estão vendo, tem uma lista, eu tô em tenho marcado com todos que preencheram aqui esse formulário para entender todas as dores do pessoal para dar jogar numa Iá, tentar entender, levar paraa Fadória, pro Zanon, tudo mais, que as pessoas que estão comigo diretamente para que a gente consiga padronizar tudo, tá? Eh, esse é o propósito. Ficou claro? Boa.  
**Sone \[Fabio Sonehara\]:** Sim.  
**Gabriel Mocelin:** Beleza. Então, eu vou pular essa essa parte aqui, tá? Eh, isso aqui é a única coisa que talvez vai me ajudar em algum em algum cenário, né? Eh, então beleza, home, tudo mais. E daí aqui que você colocou, tá, as realidades de cataló, tá? Tá OK.  
   
 

### 00:02:38

   
**Gabriel Mocelin:** E aqui você colocou que precisa adicionar novos campos, né? Eh, e algumas coisas que o pessoal tem, não só você, tá, Sonic, acabou preenchendo, mas todos que preencheram, eh, eu acho que ainda é um pouco muito vago e por isso o propósito dessa reunião também, tá? Eh, ah, alterar o título, puxar alguma coisa ali, uma coisa lá e tudo mais, beleza? Mas tem algum algum alguns pontos dos formulários, por exemplo, que exigem certas lógicas, né? Imagina que eu vou ter um formulário genérico para home, por exemplo, eh, ou um formulário genérico para auto, para benefits, etc., né? Mas obviamente cada BU vai ter suas respectivas particularidades, né? Não não vou dentro de de benefits pedir qual que é a metragem da casa, porque não vai fazer sentido nenhum, né? Então cada um vai ter suas particularidades, não é? É é meio utópico, na minha humilde opinião, a gente achar que a gente vai conseguir criar um formulário generalista para todo acreditas. Isso eu acho que é meio que impossível, mas a gente vai tentar chegar lá o mais próximo possível, né? né? Então, tem alguma série de de informações que hoje eh eh os formulários pedem que podem ser replicados paraos demais e a gente pode ir embedando eh formulários eh adicionais, é como se fosse um formulário dentro do outro com as especificações de cada BU, tá?  
   
 

### 00:03:57

   
**Gabriel Mocelin:** Então isso é uma coisa que totalmente palpável dentro do do giro ali do Service Desk pra gente fazer e provavelmente é o caminho que a gente vai seguir. Mas antes eu de novo, tô pegando o insight de todo mundo também e vai ajudar eh eh vai ajudar nisso para entender as dores do pessoal com os formulários de hoje e o que que tá faltando e também entender com vocês se existe, por exemplo,  
**Sone \[Fabio Sonehara\]:** Mhm.  
**Gabriel Mocelin:** algum tipo de chamado. Isso é extremamente valioso, tá? Eh, e eu e eu e eu entro entro no detalhe daqui a pouco. Eh, algum tipo de atividade que existe uma recorrência e que, sei lá, uma automaçãozinha resolveria esse problema. Eh, vou dar um exemplo de foi a primeira atividade que eu fiz aqui foi em relação a click de auto equity. Auto equity tinha um problema muito grande que o token não chegava pra pessoa porque a autenticação do token do Clicksn era via SMS. às vezes a pessoa não tem não tá com sinal alguma coisa. E existia um grande mas mesmo número de solicitações pro time de CCESK ir lá abrir o click, deletar o signatário, recriar o signatário e mudar a autenticação do token para e-mail. Isso é uma foi uma automatização que eu fiz ali para ajudar a galera com Nate, batendo uma pea creditas também para pegar.  
   
 

### 00:05:16

   
**Gabriel Mocelin:** tá funcionando eh diretamente do giro. A pessoa abre o chamado, o chamado faz o web hook pro NHN que ele se resolve, faz toda a treta. Então, esse tipo de de cenário, eh, podem contar conosco com Steam, porque ele vai auxiliar, tá? Eu vou precisar de uma ajuda de vocês lá, preciso que vocês abram uma PI aqui, uma PI ali, preciso com um campo novo. Isso a gente vai ter que trabalhar em sincronia, mas esse tipo de atividade que pode ser automatizada,  
**Sone \[Fabio Sonehara\]:** อ  
**Gabriel Mocelin:** vocês também podem trazer aqui, tá? Eh, essa essa é a ideia. Ah, tem um chamado recorrente que poxa, tem que ficar alterando X coisa, tem que fazer um SNC. Por exemplo, onde ontem o pessoal de collections falou: "Ó, tem uma API que a gente tem que ficar batendo todo dia para fazer um SNC, sei lá, ajusta esse negócio com uma automatização simplesinha que vai resolver, sabe? É para qualidade de vida de todo mundo aqui. Acho que consegui explicar eh um pouco do propósito aqui e daí eu queria ouvir um pouquinho vocês. Vocês têm alguma pontuação em relação do que já existe hoje? alguma coisa que vocês queiram.  
   
 

### 00:06:15

   
**Gabriel Mocelin:** Acho que dá para melhorar alguma ideia. é super mega bem-vindo,  
**Sone \[Fabio Sonehara\]:** Boa.  
**Gabriel Mocelin:** M.  
**Sone \[Fabio Sonehara\]:** Eu vou falar primeiro. Eh, eu acredito que o que a gente escreveu aqui já contempla basicamente do que a gente precisa. A única coisa que não está aqui, que a gente identificou que seria uma coisa adicional específica pro nosso produto, é ticket, porque existe, a, dependendo do nível do valor do ticket, a gente tem uma maior criticidade e a gente tende a priorizar aí. E aí isso não é claro para nós, não gira nenhuma marcação, não vem nada. E aí a gente não sabe que ficar olhando um por um e no final não acontece. Então,  
**Gabriel Mocelin:** Ja.  
**Sone \[Fabio Sonehara\]:** para nós, um dos principais eh perguntar: "Ah, ticket acima de X, aí parametriz hoje é 500". Aí é 500. É vira como extrema urgência, porque hoje até a gente pediu severidade, né? Alta, média, baixa. Aí para esse ticket é extremamente alto,  
   
 

### 00:07:15

   
**Gabriel Mocelin:** Sim.  
**Sone \[Fabio Sonehara\]:** por exemplo, para estar na frente desses três aí, tá?  
**Gabriel Mocelin:** Uhum.  
**Sone \[Fabio Sonehara\]:** Então acho que essa é a única coisa que específica para desse formulidad que você comentou aí. Pode falar você se acha que tem outro. E agora sobre essa questão de automação, cara, existe aqui, eu não tenho aqui de cara para para falar, mas aí a gente estrutura e te manda. Mas só para ver se entendi, vocês nos ajudariam a fazer o desenvolvimento disso, tipo de uma fazer uma API para time de N2 conseguirem fazer um reprocessamento, uma coisa do tipo. É isso.  
**Gabriel Mocelin:** Totalmente, totalmente. E, é, é, é isso. É tipo assim,  
**Sone \[Fabio Sonehara\]:** Tá.  
**Gabriel Mocelin:** imagina um, um cenário em que a gente tem o próprio ritu, por exemplo,  
**Sone \[Fabio Sonehara\]:** Uhum.  
**Gabriel Mocelin:** aí o time vai lá e consegue executar isso. Eh, a gente tem um ritu próprio.  
**Sone \[Fabio Sonehara\]:** Tá,  
**Gabriel Mocelin:** Então essa Pode  
**Sone \[Fabio Sonehara\]:** a gente vem não é porque tem a gente fez uma  
   
 

### 00:08:10

   
**Gabriel Mocelin:** falar  
**Sone \[Fabio Sonehara\]:** análise de de tickets aqui para gerar backlog e tinha alguns pontos só já faz o tempo que a gente olhou aí, vamos juntar o pessoal para olhar isso aqui e a gente estruturar melhor para falar com você aí, tá?  
**Gabriel Mocelin:** boa. É o que um ponto que eu que eu que eu queria trazer até antes de passar pro pro Thiago que é um um um dever assim tentar tentar levar para vocês um dever de casa assim que é parar e conversar com o time, tá? Eh, porque quem tá sofrendo na pele ali é é eles, sabe? Então, uma coisa a gente pode combinar um segundo papo semana que vem, alguma coisa nesse sentido ou alguma coisa mais assíncrono, eh, podem tomar tomar a semana, não tem problema nenhum. Isso aqui não, obviamente o quanto antes sair melhor, mas eh não tem um prazo estabelecido pra gente efetivamente eh rodar rodar esse novo nova espécie de formulário, vamos chamar assim. Não tem um nome muito bem definido para isso, tá? Então, tomem tomem o tempo de vocês, troca uma ideia com os times que acho que isso é bem bem valioso mesmo.  
**Sone \[Fabio Sonehara\]:** Mas esse aí, esse o que tá escrito aí foi feito com o time,  
   
 

### 00:09:23

   
**Gabriel Mocelin:** Perfeito.  
**Sone \[Fabio Sonehara\]:** tá?  
**Gabriel Mocelin:** Já é já é algo mega positivo.  
**Sone \[Fabio Sonehara\]:** É, já tá bem alinhado,  
**Gabriel Mocelin:** Maneiro.  
**Sone \[Fabio Sonehara\]:** tá? eles precisam.  
**Thyago Ranzula Nemeth:** Aí  
**Sone \[Fabio Sonehara\]:** Aí é só um outro ponto que eu não sei se é específico do nosso, a gente colocou o campo, o penultim impactado, né? Eu não sei se é cross bills ou não, mas o nosso como temos vários sistemas eh talvez aí a gente colocou para ser um campo meio que aberto, sabe? Mas aí não sei como é que funcionaas bu,  
**Gabriel Mocelin:** Uhum.  
**Sone \[Fabio Sonehara\]:** mas acho que seria o mesmo princípio assim,  
**Gabriel Mocelin:** É,  
**Sone \[Fabio Sonehara\]:** tanto  
**Gabriel Mocelin:** cada bu é um uma caixinha de surpresas, tá? Eh,  
**Sone \[Fabio Sonehara\]:** fal.  
**Gabriel Mocelin:** cada um tem seus campos. É uma é uma doideira ali de a maneira como como funciona. Então, por exemplo, essa que é a solicitação de de vocês, né? Eh,  
   
 

### 00:10:07

   
**Sone \[Fabio Sonehara\]:** E aí aproveitando aí aproveitando outro item,  
**Gabriel Mocelin:** e é bem aberta.  
**Sone \[Fabio Sonehara\]:** é que assim, hoje quando você clica no me ajuda tec em home aparece já esse formulário, né? Volta lá, por favor. E aí a gente tem a etapa da esteira, que aí eu é o que eu até sugeri, mudar isso para alguma coisa relacionado à categoria, na verdade de categorizar e aí isso ser um padrão para todas as BU. E aí quando se você for para invés de home em auto equity, aí eu acho que a melhor o melhor é desse jeito,  
**Gabriel Mocelin:** Uhum.  
**Sone \[Fabio Sonehara\]:** entendeu? primeiro abrir quais são as categorias,  
**Gabriel Mocelin:** Sim,  
**Sone \[Fabio Sonehara\]:** porque aí o solicitante se baseia nisso e aí outra  
**Gabriel Mocelin:** esse são request types aqui. Inclusive é um dos que eu tava esse que eu tava trabalhando assim.  
**Sone \[Fabio Sonehara\]:** isso.  
**Gabriel Mocelin:** Eh, sim, acho que isso facilita, tá? Eh, facilita bastante e é muito mais fácil de metrificar depois também. E cada categoria pode ter seus respectivos respectivos  
   
 

### 00:11:02

   
**Sone \[Fabio Sonehara\]:** Exato.  
**Gabriel Mocelin:** campos.  
**Sone \[Fabio Sonehara\]:** Já tem uma breve descrição de quais são os tipos de problema embaixo nesse subtítulo. É legal. E aí outro ponto que é para que a gente a ideia é colocar pros três produtos aqui que eu tô, mas talvez pros outros que você para conversar, são novas demandas ou sugestões de melhoria que a gente colocou ali. A a Bel já colocou para Autoe tá aí.  
**Gabriel Mocelin:** Uhum.  
**Sone \[Fabio Sonehara\]:** Ela colocou vários vários vários campos, mas ia  
**Gabriel Mocelin:** Massa, massa. Beleza,  
**Sone \[Fabio Sonehara\]:** ajudar.  
**Gabriel Mocelin:** beleza. Просто  
**Thyago Ranzula Nemeth:** Um, uma coisa que é uma dor realmente do pessoal de dev é que eles, o pessoal demora, o pessoal não demora, não, o pessoal não descreve de maneira clara o que que eles querem. E aí o pessoal tem que dar uma de gênio e descobrir o que tá acontecendo. E aí o fazer essa primeira parte de selecionar qual que é a esteira ou qual que é o tipo, o o sistema, não sei qual a gente pode pensar certinho, já ajuda.  
   
 

### 00:12:05

   
**Thyago Ranzula Nemeth:** Mas eu também gostaria de tentar deixar isso o o quanto mais específico possível melhor, porque é muito mais fácil eu chegar pro o dev abrir o dira, ah, tô mexendo no analisador, tô mexendo no PQ, tô mexendo problema no X, depois no Y. Eu já achei, eu já ele já sabe onde vai ter que procurar o problema e a partir daí ele já sabe como como  
**Gabriel Mocelin:** Угу.  
**Thyago Ranzula Nemeth:** descobrir qual que é o problema. Bug, é claro, né? Eh, então além dessas dessa questão de de dividir ali no início, né, também ter ter novas opções aí, mas não para agora, tá? Então eu acho que é interessante ter um estudo de quê? dos nossos deps para entender, a gente precisa também fazer um mapeamento dos nossos sistemas, entender os fluxos, entender eh cada etapa do do que acontece aqui em homect, mapear isso, eh também juntar pessoas que utilizam eh cada parte desse fluxo, né, para entender como que a gente divide essas não eh é categorias, mas etapas e subetapas e assim por diante.  
**Sone \[Fabio Sonehara\]:** Na verdade,  
**Thyago Ranzula Nemeth:** Ч.  
   
 

### 00:13:08

   
**Sone \[Fabio Sonehara\]:** aí eu tô falando uma coisa além tava falar uma só  
**Gabriel Mocelin:** Super aberto, super aberto,  
**Sone \[Fabio Sonehara\]:** complementar.  
**Gabriel Mocelin:** tá gente? Isso aqui vai virar insite pra p\*\*\*\* toda.  
**Sone \[Fabio Sonehara\]:** Sim. É, acho que acho,  
**Gabriel Mocelin:** Да.  
**Sone \[Fabio Sonehara\]:** esse é o primeiro passo da gente especificar melhor. Para mim, o segundo passo é quando o ticket estiver aberto, eh, automaticamente o agente rodar para fazer uma spike sem deve precisar olhar. Eu, quando deve, quando a spike abrir, já vai est com a análise do agente como se fosse um spike, identificando qual que é o problema. Eu vou aí, esse é o acho que é o segundo passo que eu vejo e o terceiro passo é até antes com a descrição formulário ser ser o mais eh aberto possível ali. Aí a gente já ao invés de ter uma categoriação com base na descrição,  
**Gabriel Mocelin:** Total.  
**Sone \[Fabio Sonehara\]:** a gente categoriza pro usuário, porque às vezes o usuário nem sabe especificamente onde tá esse negócio.  
**Gabriel Mocelin:** É, é uma coisa que eu debati já com com o Zanon, eh, que eu pelo menos vi um grande problema e assim t 6 anos, não acreditas?  
   
 

### 00:14:08

   
**Gabriel Mocelin:** Que a gente tem uma triagem muito ruim e daí o ticket chega e às vezes o pessoal se perde e não é nem culpa deles, porque às vezes a coisa tá mal descrita mesmo, sabe? E e um agente de com toda certeza eh pode fazer esse trabalho. Eu acho que pode começar com uma triagem e depois pode começar com uma possível resolução, sabe? eh, de como é que a pessoa pode pode se autoresolver esse problema. De repente ela ela tem essa condição e em seguida ele pode tá conectado com as nossas APIs e resolver o problema, sabe? Se for necessário, ela tem que dar uma amarretada em algum API, alguma coisa nesse sentido, ela pode, assim, supressuma o total do que a gente gostaria de fazer. Eh, vai demorar, com toda certeza vai demorar, mas a gente vai deve chegar lá em em algum momento desse ano, com toda certeza. Mas é é legal vocês trazerem trazerem essa essa visão assim, isso já é é bem é bem maneiro assim, tá todo mundo pensando muito muito similar e entendendo que é todo mundo meio com a mesma dor, sabe? Isso isso é isso é é ruim, mas é bom também saber que tá eh não é 300 tipos de problema e sim um problema muito muito  
**Thyago Ranzula Nemeth:** Eu vejo um dia,  
   
 

### 00:15:14

   
**Gabriel Mocelin:** específico assim sempre.  
**Thyago Ranzula Nemeth:** ô Sônia,  
**Sone \[Fabio Sonehara\]:** Não, pode falar, pode falar.  
**Thyago Ranzula Nemeth:** eu vejo um dia que 80% do nosso IN1 vai ser vai ser realizado por a gente de Aar,  
**Gabriel Mocelin:** potencialmente  
**Sone \[Fabio Sonehara\]:** É, é isso,  
**Thyago Ranzula Nemeth:** tá?  
**Sone \[Fabio Sonehara\]:** é isso que eu ia falar, tipo, além do formulário, que acho que não tem mais ponto aqui, eh, essa percepção dos devos, assim, tipo, 80% do que você não, eu acho que não também somente não tão em home equity, mas em autoim, auto e auto equity, cara, eles fal assim, cara, 80% do dos tipits dava para ser resolvido em nenhum. É basicamente isso. Então, assim, dito isso, como a gente eh consegue documentar e alimentar algum agente, algum apositivo para segmentar melhor ou não somente ele seria atendido por nenhum, mas que não, a outra dor é não é responsabilidade pro técnica, porque nós somos a nós somos protec, então p\*\*\*, nós somos a primeira linha de defesa para todo mundo, mas cara tem muito problema no crio.  
   
 

### 00:16:24

   
**Sone \[Fabio Sonehara\]:** motor, cara, é uma bosta. Aí, aí a gente tem que ficar fazendo ponte CJ, você dev já teve tipo programa CJ to ali com a carterização, a gente fica fazendo cotovelo, cara. Então assim, eh, como é que a gente alimenta? Eh, aí vai aprendendo, né? Tipo, p\*\*\*, esse problema, eh, entendemos que é de nenhum, mas esse problema eu sei que é de motores, onde vai estar essa base de conhecimento pra gente ir alimentando e não ter mais tipo de problemas e fazer a categorização automática sem depender do próprio usuário achar que é motores ou éco,  
**Gabriel Mocelin:** Perfeito,  
**Sone \[Fabio Sonehara\]:** tá? Então essa é uma das principais dores aqui.  
**Gabriel Mocelin:** perfeito,  
**Sone \[Fabio Sonehara\]:** É isso.  
**Gabriel Mocelin:** perfeito, perfeito. Eh, eu espero também, eu acho que um pouco contribuir era a estrutura que a gente estava antes, talvez com essas mudanças estruturais de posições que jogaram, foram realocando os times, talvez isso ajude um pouco a evitar a quantidade de cotovelas, assim.  
   
 

### 00:17:19

   
**Gabriel Mocelin:** Eh, mas é, na minha visão, é um assunto muito mais profundo eh do que simplesmente só a questão do do dos chamados, assim, é como a gente se organizava anteriormente. Mas, eh, legal, Sony, bem bom. Eh, Thiago, tem mais mais algum ponto? Gente, a conversa não ia durar meia hora, tá, gente? É, é muito longe disso, eh, porque é muito mais entender e ouvir vocês e combinar com vocês um próximo momento, se vocês conseguirem bater com os devs de novo ali, entender, acho que explicar um pouquinho mais sobre o que que esse time faz eh, em uma daily, ver se alguém tem algumas ideias e pode trazer assim para mim, não tem problema nenhum.  
**Thyago Ranzula Nemeth:** É, não, eu acho que é isso mesmo. a gente precisa facilitar paraos nossos devs atuarem o mais rápido possível, né? E eu vejo isso eh focando ali no que precisa ser, o que o que é necessário para eles adiantarem muito a parte do entendimento do do problema. Basicamente é  
**Sone \[Fabio Sonehara\]:** Mas a só um ponto, mostrinho, você falou que, tipo, você ainda vai fazer vários estudos,  
**Thyago Ranzula Nemeth:** isso.  
   
 

### 00:18:23

   
**Sone \[Fabio Sonehara\]:** entender como é que como é que vai padronizar, mas na minha visão, tá, a a forma como está o formulário hoje, pelo menos para home, tá muito ruim. Tá muito ruim mesmo.  
**Thyago Ranzula Nemeth:** Так.  
**Sone \[Fabio Sonehara\]:** Tá difícil trabalhar do jeito que está. Não tem como a gente, não sei se é você tá qual abre chamada e tipo,  
**Gabriel Mocelin:** Não,  
**Sone \[Fabio Sonehara\]:** eu preciso que seja refeito base no que a gente escreveu aí no formulário, entendeu?  
**Gabriel Mocelin:** tá quem faz que quem quem mete a mão no gira,  
**Sone \[Fabio Sonehara\]:** E aí pode ter duas eternas.  
**Gabriel Mocelin:** eu mexi uma que outra coisinha ali para fazer o web hook funcionar e tudo mais. E mas é o o time de corporate, tá? Eh, eles estão bem próximo. Então, o Ariel lá, que é o menino que que cuida do do Gira de maneira geral, pai do Gira aqui na Acreditas, ele tá bem próximo de mim, então eu consigo dar um toque, ver se ele consegue priorizar, mas provavelmente ele vai pedir para fazer estas alterações específicas que você abra um chamado, tá? que daí isso.  
   
 

### 00:19:16

   
**Sone \[Fabio Sonehara\]:** É que eu acho que são duas etapas aqui, tipo,  
**Gabriel Mocelin:** É exato,  
**Sone \[Fabio Sonehara\]:** sei que formul construir um negóciourado,  
**Gabriel Mocelin:** exato.  
**Sone \[Fabio Sonehara\]:** mas é que eu preciso fazer isso quanto antes, tá? Então vou lá pro chamado  
**Gabriel Mocelin:** Isso, isso. Dá qualquer coisa troca uma ideia ali com o Ariel.  
**Sone \[Fabio Sonehara\]:** então.  
**Gabriel Mocelin:** Pede pede para ele eh dar uma dar uma dar uma força, dar uma priorizada ali. Ele é bem solícito.  
**Sone \[Fabio Sonehara\]:** Boa.  
**Gabriel Mocelin:** Então,  
**Sone \[Fabio Sonehara\]:** Só só eu acho que não tem mais acessí o que eu respondi no for. Você pode mandar o que eu coloquei ali de mudanças,  
**Gabriel Mocelin:** com toda certeza.  
**Sone \[Fabio Sonehara\]:** por favor?  
**Gabriel Mocelin:** Eu  
**Sone \[Fabio Sonehara\]:** Aí você consegue abrir chamado que eu abra.  
**Thyago Ranzula Nemeth:** me manda esse esse essa o formato como você escreveu, eu mando para ele certinho.  
**Gabriel Mocelin:** vou mandar na nossa conversa aí  
**Sone \[Fabio Sonehara\]:** Aí, aí,  
**Gabriel Mocelin:** com  
   
 

### 00:19:56

   
**Sone \[Fabio Sonehara\]:** TSE só incrementa aquela questão do campo,  
**Thyago Ranzula Nemeth:** Boa  
**Sone \[Fabio Sonehara\]:** né, para a mais de 500.000 para ver se dá para eles conseguirem  
**Gabriel Mocelin:** isso. Eu tinha  
**Sone \[Fabio Sonehara\]:** automatizaridade.  
**Thyago Ranzula Nemeth:** para prioridade,  
**Sone \[Fabio Sonehara\]:** Isso.  
**Thyago Ranzula Nemeth:** tá? é que  
**Sone \[Fabio Sonehara\]:** E também das novas demandas lá.  
**Thyago Ranzula Nemeth:** ou e não,  
**Sone \[Fabio Sonehara\]:** Não sei se você chegou a abrir o chamado para adicionar.  
**Thyago Ranzula Nemeth:** ele falou que não fazia sentido adicionar no formato que tava atualmente. A gente teria que criar outro campo mesmo,  
**Sone \[Fabio Sonehara\]:** Ah, tá  
**Thyago Ranzula Nemeth:** tá? Eh,  
**Sone \[Fabio Sonehara\]:** bom.  
**Thyago Ranzula Nemeth:** só um ponto sobre a questão da prioridade. Eu lembro que a gente tinha conversado paraa para ver se a gente ia realmente só criar um campo de, por exemplo, selecionar que é ticket alto ou se a gente iria criar realmente prioridades.  
   
 

### 00:20:36

   
**Thyago Ranzula Nemeth:** Eu não lembro qual que foi a confusão disso. tipo é prioridade alta, baixa, média ou  
**Sone \[Fabio Sonehara\]:** A ide, a ideia é colocar um campo de criticidade  
**Gabriel Mocelin:** E assim, sinceramente,  
**Sone \[Fabio Sonehara\]:** ali.  
**Gabriel Mocelin:** gente, eu acho isso pouco funcional, tá? Colocar criatividade,  
**Thyago Ranzula Nemeth:** É isso que eu vou falar.  
**Gabriel Mocelin:** a galera não tá nem aí, mano.  
**Thyago Ranzula Nemeth:** É tudo  
**Gabriel Mocelin:** O meu é mais prioritário do que o seu.  
**Thyago Ranzula Nemeth:** urgente.  
**Gabriel Mocelin:** Isso desde que a vida é o mundo é mundo.  
**Sone \[Fabio Sonehara\]:** Entendido.  
**Gabriel Mocelin:** É sempre isso,  
**Sone \[Fabio Sonehara\]:** Então, então tira isso da solicita de do de campo e só deixa só pergunta se  
**Gabriel Mocelin:** cara.  
**Thyago Ranzula Nemeth:** É ticket alta,  
**Sone \[Fabio Sonehara\]:** o é alto ou não.  
**Thyago Ranzula Nemeth:** né?  
**Gabriel Mocelin:** É, é uma métrica mais palpável para conseguir fazer uma triagem.  
**Sone \[Fabio Sonehara\]:** Já mais para cima ou não.  
**Thyago Ranzula Nemeth:** Eu eu  
**Sone \[Fabio Sonehara\]:** É, a gente faz.  
   
 

### 00:21:17

   
**Thyago Ranzula Nemeth:** eu também iria eh ver com o pessoal se tem alguma outra tipo de prioridade, tá?  
**Sone \[Fabio Sonehara\]:** Tá bom.  
**Thyago Ranzula Nemeth:** Aí eu abro o ticket já com essa parte,  
**Sone \[Fabio Sonehara\]:** Perfeito.  
**Thyago Ranzula Nemeth:** tá bom?  
**Sone \[Fabio Sonehara\]:** Perfeito. Beleza, fechou.  
**Gabriel Mocelin:** Beleza,  
**Thyago Ranzula Nemeth:** Boa,  
**Gabriel Mocelin:** gente. Obrigado. Aí eu vou ver se eu marco com só com Abel daí.  
**Thyago Ranzula Nemeth:** gente.  
**Sone \[Fabio Sonehara\]:** Eu  
**Gabriel Mocelin:** Hai, não sei, Sony, acho que você tá com home  
**Thyago Ranzula Nemeth:** É, então isesso que eu falar.  
**Gabriel Mocelin:** isso.  
**Thyago Ranzula Nemeth:** Acho que o S também não tem para onde ele fugir.  
**Sone \[Fabio Sonehara\]:** posso participar também?  
**Gabriel Mocelin:** Tá,  
**Sone \[Fabio Sonehara\]:** Ô, ô, moin,  
**Gabriel Mocelin:** eu  
**Sone \[Fabio Sonehara\]:** só uma dúvida agora aleatório, tá? Que eu tô aprendendo ainda a estudar e mexer com cork.  
**Gabriel Mocelin:** claro.  
   
 

### 00:21:55

   
**Sone \[Fabio Sonehara\]:** Que que você especificamente tá fazendo com cork?  
**Gabriel Mocelin:** Eu acabei de pegar o  
**Sone \[Fabio Sonehara\]:** É,  
**Gabriel Mocelin:** acesso,  
**Sone \[Fabio Sonehara\]:** então também eu bati ontem no desktop. Eu falei: "Pô, deixa eu ver o que ele tá fazendo para ver se eu consigo fazer alguma coisa  
**Gabriel Mocelin:** cara. Eu peguei ele.  
**Sone \[Fabio Sonehara\]:** parecida".  
**Gabriel Mocelin:** Eh, agora agora mais cedo consegui o acesso porque eles estão bem restritos ali para liberar, né? Até rodar um formulário para quem quiser pedir, mas eu entrei por outros métodos ali para conseguir o acesso eh contatos. E tem algumas coisas que eu quero fazer, que eu troquei uma ideia com com a Carol Gansv, ela que me trouxe, ela também tá participando, a nossa red de design ali, também tá de produto design, também tá participando dessa iniciativa que eu tô puxando aqui. E ela falou: "Pô, vamos pegar todas as transcrições e vamos jogar para dentro do do cloud e vamos tirar uma porrada de insite ali dentro". Às vezes ele resolve para nós, tipo,  
**Sone \[Fabio Sonehara\]:** Sì.  
**Gabriel Mocelin:** às vezes ele faz eh ele edita ou gira se tiver permissão.  
**Sone \[Fabio Sonehara\]:** Isso que eu tô tendo dificuldade. Eu peço para  
   
 

### A transcrição foi encerrada após 00:22:55

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
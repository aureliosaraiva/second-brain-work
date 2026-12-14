# ð Anotações  

 1 de out. de 2025

## Sobre Ferramenta de CRM para C2C (Autofin)

Convidados [Henrique Hideki](mailto:henrique.hideki@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@bcredi.com.br) [Vanderson Wilson Da Rosa Nunes](mailto:vanderson.nunes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Daniela Borges](mailto:daniela.borges@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Sone](mailto:fabio.sonehara@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Luiza Ronzani](mailto:luiza.ronzani@creditas.com.br) [~~Igor Oliveira~~](mailto:igor.oliveira@creditas.com)

Anexos [Sobre Ferramenta de CRM para C2C (Autofin)](https://www.google.com/calendar/event?eid=N3B2NHBuM2VsaWM4Z3NqZWprMjVrZWVzb3YgZGFuaWVsYS5ib3JnZXNAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.unf47ibpoeqp) 

  

### Resumo

Sone explicou que o Bitrix, o CRM atual, será gradualmente "desidratado" devido às suas limitações de escalabilidade e desempenho, transferindo suas funcionalidades para uma nova plataforma ou solução personalizada no backoffice. A visão de arquitetura para 2026 inclui a integração das propostas geradas com o restante da plataforma, com foco inicial no Autofim, mas construindo uma solução flexível para outras BUs. A equipe planeja desenvolver um painel de configurações para que a área de negócio possa parametrizar a classificação de leads e a priorização de bancos, e o modelo de distribuição de leads será baseado em filas gerenciadas pelo time de BP.

### Detalhes

  - **Desidratação do Bitrix e Direcional para CRM** Sone explicou que o Bitrix, o CRM atual, é uma ferramenta abrangente, mas que não se destaca em nenhuma funcionalidade específica. A equipe deseja gradualmente "desidratar" o Bitrix, removendo áreas de negócio e formalização comercial para transferi-las para uma plataforma mais dedicada. A discussão visa determinar se a empresa utilizará um CRM de mercado ou construirá uma solução personalizada no backoffice, aproveitando o ferramental de componentes do portal de operações.
  - **Visão de Arquitetura e Integrações Atuais** Sone apresentou a visão de arquitetura para 2026, destacando que a captação de leads via acquisition e B2B já está implementada. A Creditas atua como intermediadora de financiamentos, cotando em vários bancos e também utilizando plataformas de Finance & Insurance (F\&I), integradas inclusive com a Autofim ([00:03:04](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.whmnvgiw68un)). Atualmente, o foco está na captação de leads, e a intenção é integrar as propostas geradas com o restante da plataforma conforme a jornada do cliente avança ([00:04:27](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.42snqokhqm3k)).
  - **Problemas e Limitações do Bitrix** Sone detalhou as funcionalidades do Bitrix, que atua em distribuição, gestão de carteira, banco de dados e contact center ([00:08:06](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.d3onefldtb6e)). Foi evidenciado que o Bitrix possui sérias limitações, como um limite de cinco requisições por segundo, o que já causou a desativação de endpoints de integração e impactou a performance de campanhas de marketing ([00:16:07](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.teflvqaxa80n)). Além disso, o Bitrix apresenta problemas de escalabilidade, como a duplicação de leads e dificuldades na extração e cruzamento de informações ([00:18:40](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.i33bgpaitnby)).
  - **Alternativas e Futuras Integrações** A discussão explorou a possibilidade de migrar funcionalidades do Bitrix para o backoffice, utilizando os componentes da plataforma, como o Person para gestão de dados do cliente ([00:19:49](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.i6lqk2f9pxnb)) ([00:24:30](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.15exj9isjtbm)). A equipe de Autofim desenvolverá componentes genéricos que poderão ser reutilizados pelo C2C, otimizando o processo ([00:25:47](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.oc6bg2vd4xy1)). A integração com a plataforma de comunicação da Creditas, utilizando o Brain e outras soluções, também é um objetivo, embora exija um esforço para replicar as automações existentes no Bitrix ([00:13:40](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.8u57g1fw7v3p)).
  - **Modelo de Carterização e Distribuição de Leads** O modelo de carterização para Autofim será integrado ao CRM e terá uma interface no backoffice para que os consultores visualizem suas tarefas e leads ([00:24:30](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.15exj9isjtbm)). O modelo de distribuição de leads será baseado em filas, com regras gerenciadas pelo time de BP, permitindo que eles configurem workflows de acordo com condições específicas ([00:28:22](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.qwg16n4wy2i6)). Isso visa tirar a carga do time de desenvolvimento e dar autonomia ao time de negócio para gerenciar as regras de distribuição ([00:29:33](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.c2cb70xkm8kf)).
  - **Foco Inicial no Autofim e Maleabilidade da Solução** A equipe priorizará o desenvolvimento para Autofim, mas com uma mentalidade de flexibilidade e maleabilidade para que a solução possa ser adaptada posteriormente para o C2C ([00:31:53](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.aa8xphqagu2g)). O objetivo é construir algo que não seja excessivamente personalizado para Autofim, garantindo que sirva a outras BUs com mínimas customizações ([00:33:06](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.fa9pdjer52ng)). A liderança também terá acesso a relatórios consolidados em tempo real na ZOHO, que será usada para relatórios e parametrização, enquanto os consultores usarão o portal de operações.
  - **Painel de Configurações e Desafios com Gênesis** Será desenvolvido um painel no backoffice para que a área de negócio possa parametrizar a classificação de leads e a priorização de bancos, facilitando o gerenciamento de metas ([00:30:40](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.6lumbetjvevw)) ([00:34:21](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.h4gfji4rhi5n)). Além disso, foi brevemente mencionado um teste com a Gênesis como alternativa para contact center, que mostrou melhorias na automação de contato, mas não na conversão final ([00:40:06](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.hfjeen47yqbk)). O objetivo do Renato é ter uma base de comparação com ferramentas internas, e a equipe está discutindo como se envolver o mínimo possível nesse teste para não desviar do roadmap principal ([00:41:46](https://docs.google.com/document/d/1XvRbkyXhDk6hGWBwQMl0bA3cgMSZEHvW11lah-tyOsY/edit?ouid=108913238464406425154#heading=h.mzkbqwhbwe4r)).

### Próximas etapas sugeridas

  - Sone e sua equipe devem pensar numa próxima etapa do backoffice para atender também o C2C, construindo algo com flexibilidade para servir ao C2C com customizações.
  - Sone e sua equipe devem considerar no discovery da caracterização o contexto do C2C, especialmente a parte de distribuição, que ficará a cargo deles, enquanto a Creditas desenvolverá a ficha e a tela inicial do consultor.
  - Sone e sua equipe devem construir no backoffice um painel para a área de negócio parametrizar a classificação de leads e a priorização de bancos.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=rK9tMu_FSmoXCo1lcVkNDxIROAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 1 de out. de 2025

## Sobre Ferramenta de CRM para C2C (Autofin) - Transcrição

### 00:00:00

   
**Sone:** Então a gente veio o sistema, integrando de transmir captação de lives para tá na plataforma, vem pro requisit. A gente tá trazendo tudo isso, toda a parte ali de, como eu falei, de topo de funil e agora a gente tá olhando um pouco mais pra parte de ferramentas. Então, principalmente a gente tem um CRM que é o Bitrix, que ele é um CRM, mas ele acaba um CRM que faz muita coisa e não faz nada muito bem. Então é CRM, é protecter, tem toda a parte do gestão de carteira. ação de jornada, tá tudo ali dentro. E a gente quer aos poucos ali quer começar a desidratar esse esse CRM, tirar a todas as áreas de negócio de lá, da formalização comercial, tá todo mundo ali atuando ali CC e trazer para algo mais de plataforma, né? Só que hoje aí, então o que a gente queria saber é se a gente já tem algum direcional para CRM, se a gente vai usar algum de mercado ou se a gente vai construir em cima do backoffice e começar a entender esse tipo de esse tipo de coisa. A gente inclusive tá com com desejo de começar a utilizar a questão da plataforma de comunicação da da Creditas ali, utilizar todo toda a switch ali de communications, utilizar o brain e a gente tem dificuldade porque a gente não consegue desidratar ali o vidro essa parte de contex centim parecido com que o time comercial tá tá usando hoje, né?  
   
 

### 00:01:20

   
**Sone:** Então a gente tá tá olhando o que que a gente tem de de ferramenta para conseguir ir tirando aos poucos ali o as funcionalidades do CN. Uma uma o CCI hoje ele tá restrito a alto fim, né? Então assim é alto fim CC, né? Tá falando de CC no fim não. Beleza. Só pra gente fechar fechar de pouco aí o peso a gente Sim. Sim. Não, só só faltando que a gente tá construindo no portal de operações, vai dar o ferramental, né, de componentes. Isso que eu falei até ontem com com o Gabriel, analogia de que assim, eh, nossa squad é como se fosse um condomínio, certo? E a gente tem as, tem que pavimentar as ruas, a gente tem que colocar as placas, a gente tem que colocar o sistema de iluminação, a gente tem que energia, água, esgoto, etc. Eh, e a gente também vai propiciar eh as ferramentas, o ferramental para construção das casas de vocês. Então, quem constrói as casas são os buus, né? E então assim, a gente vai dar esses componentes, vai dar toda essa infraestrutura e pode ser que um caminho, né, respondendo essa pergunta seja talvez vocês construir algo ali dentro do nosso portal com o nosso suporte. Eh, mas acho bom, acho que vocês vão mostrar um pouco aí da questão da da da arquitetura, do que que vocês usam hoje para ver o que que a gente pode fazer.  
   
 

### 00:03:04

   
**Sone:** Gênes Ah, então toda a questão de Gênesis aí então tá tá pra gente. Me deu até um frio na espinha agora. Mas assim, táquele jeito meio perigante. Eh, quer dar um também? É, esse aí é o nosso visão aí, o o TB, né, do do do de como a gente gostaria de estar eh em algum momento aí de 2026. Bem que acho que boa parte das coisas a gente já tá já tá construindo, né? Então te prever ali começando lá de cima, né, toda a parte de captação de leads ali por acquisition um pouco por B2B também, que acaba vindo pro Requisition. Isso a gente já tá fazendo hoje essa parte aí de cima a gente já tá construído dessa forma. Ã, se a gente for mais pro centro ali, onde a gente fala em sítio CPI ali, né, a gente tem uma uma questão importante de sítio C que a gente tem um comportamento mais parecido nesse ponto com a minuto, onde acreditas ela é o intermediador, então a gente vai cotar ali a questão do do financiamento com cliente em vários bancos, né? Então a gente acaba usando plataformas de FENAI para fazer isso, que seriam as plataformas de finance insurance, né, que acabou plugando em vários bancos com adicional de acreditas também é um desses bancos.  
   
 

### 00:04:27

   
**Sone:** Então tem esse tem esse esse plus aí, né? A gente cota em vários bancos e também na Creditas. Então a gente acaba tando integrado também com com Autofim por causa disso, né? Até por isso ali mais central ali a gente pensou em criar aquela plataforma de FNAI ali onde a gente pluga tanto ao fim, sistemas de FNAI terceiros poderem ser tré ou diretamente nos bancos ali, né? O que a gente fez hoje foi até pelo tamanho do time foi agrupar essas três caixinhas azuis aí. Então a parte de web hooks e a FNA acabou virando um componente ali dentro do sítio si e conforme a gente vai evoluindo a esteira hoje tá muito na parte de captação de lead, então a gente capta leads, a gente tá terminando agora nosso nosso novo leador. Então a gente capta leads através do le através de campanhas de Google Ads ou com parceiros quando é um parceiro maior via API, que daí vem de GB API, faz a simulação nos eis e gera um que a gente chama de pré-aprovação, né, para entender se aquele se aquele cliente que tá vindo ele se tá pré-aprovado. no banco, se asas condições estão estão OK, a Bent decidindo trabalhar com esse cliente e a gente acaba alimentando ali o CRM que hoje é o bitrix, e a partir dali o time comercial começa a trabalhar, porque a gente tá indo pra próxima parte agora junto com leite for geração de proposta mesmo.  
   
 

### 00:05:35

   
**Sone:** E aí no momento que a gente começar a gerar proposta a gente vai passar a integrar ali com o resto da plataforma, né? Aí o application, asset, toda, conforme a gente for evoluindo na jornada, a gente vai integrando, a gente começou de funil, conforme a gente vai evoluindo na jornada, botando a parte de negociação. Por isso essa questão do CRM, né? Qual ferramenta a gente vai usar? Porque daí a ideia é que o time comercial comece a alimentar esse CRM também. Então documento vai para documento a ideia a gente vai, conforme a gente vai integrando a esteira, a gente vai botando, plugando em mais plataformas da da Creditas, né? Essa é a nossa ideia. Isso aqui, isso aqui ainda não tá não tá integrado. A gente não avançou ainda nesse ponto ainda. É o to be ainda. Tubi é hoje. Só Person. Só Person que tá que tá entregado. Uhum. E aí se é tanto uma solução multicanal, né, que a gente consegue receber lead eh do nosso lead que tá ficando pronto ou de parceiros e multibanco, que a gente distribuir esses leads pra própria Creditas, para outros parceiros que distribuem para outros bancos ou diretamente com outros bancos. É, esse é um modelo, me lembra muito o modelo como Autofim nasceu, auto refim, né, modelo de autoec, a gente captava, né, o lead, né, eh não era um sítio assim, né, mas internamente a gente não tinha CD  
   
 

### 00:06:48

   
**Sone:** na época, né, então a gente tinha vários bancarizadores, né, a gente tinha Sorocred, a gente tinha Santana, aí eh teve mais alguns lá que eu não lembro o nome agora, né? Eh, aí depois veio a CD, né? Aí com a gente mandava isso disponível para todas as opções, né? Para ver o que que tava fit, o que que tava parametrização, né? Aí no momento testeira, ah, beleza. Ah, então esse cliente agora ele é um Santandé, esse cliente agora é um é creditas. Daí ele começava a as validações de regra daquele fornecedor ali. Curiosidade, a aplicação ali no Lform Application ali é é ela é toda própria ou a gente tipo tá fazendo dentro das estruturas de tudo dentro das estruturas. Tudo então não não é que a gente tenha uma nossa aplicação de forma, isso é dentro do Isso é o nosso componente lá dentro lá dentro de existe lá. Beleza. Aí o time aqui acabou desenvolvendo lá. É tudo se cing, né? a gente tá usando ao máximo o que a gente tem de de plataforma hoje. Eh, bom, aí essa caixinha aqui não existe ainda, né, assim pecofice, né, que acho que até depende desse alinhamento nosso para ver como que a gente segue, né, tá?  
   
 

### 00:08:06

   
**Sone:** O não sei se se vocês tem aí eh o que que as pessoas hoje fazem, né? Então, que que tipo de ações a gente tá olhando dentro do PEX, né? Nessa assim, é bastante coisa, é distribuição, gestão de carteira, ã, hoje o BX ainda tá servindo como banco de dados também. Então, todas as informações críticas estão lá, isso é uma coisa que a gente quer trazer paraa plataforma o quanto antes. E ele também serve como contacter, então toda a parte de mensageria também, aliás, de mensagens ali acontece com o Brix, exceto voz que tá no Miguel de comunicação e agora a gente vai migrar pro Fleximinação que eu continuo. Isso. E aí, como é manual, não tem nada ali de voz que seja automático, o time só vai deixar de fazer as ligações pelo MDO e passar a fazer pelo pelo flex. Isso é mais tranquilo. Mas o Bitrin ele acaba atuando ali como como diversos diversas coisas juntos, né? Você tem acesso ao teste à produção do precisamente a gente volta pro ponto de carterização. É. É. Então, carização é o ponto que é essencial para qualquer coisa. É, é. Mas volta pro esc que a gente tava acabou de tenho eu tenho é que era uma ferramenta de CRM, né?  
   
 

### 00:09:27

   
**Sone:** Então tô falando do Bit de seus force tipo daqui a pouco lado do maçã. Bem, o fim não precisava nem de bom dia. Tudo bom? Tudo bem? Eh, ausência de reunião. Você tem bem em cima botão aí. Não, ele não não identificou aqui o quer me mandar pode espelha por faz o screen direto sem hã sim tá falando lá nossa Hã, difícil achar. É, é 28 TVs aqui. Vou ficar tentando. Deixa eu ver se vai. Acho que a gente tem um Miro com um print da jornada do bit. Se quiser mostrar só esse print, acho que dá uma boa visibilidade. O que o pessoal de operação vai veramente esse esse board aqui. Então o pessoal tá segando vai ter toda essa questão de CRM aqui realmente de essa visão de de camban. Mas vocês podem ver que ele já tá aqui fazendo a distribuição, né? Tudo que acreditas alto aqui é automação, mas ele já a gente já consegue ver aqui algumas distribuições. Mas aí a a gente tem alta, a gente tem o mesmo usu um usuário compartilhado aí, não é? Que quando eu tá acreditas alto é porque é um usuário que provavelmente tá fazendo alguma integração. São automações que estão rodando aqui.  
   
 

### 00:12:39

   
**Sone:** Então a gente deixa esse usuário específico porque automaticamente você tem que distribuir esse L para alguém. ser uma coisa do Brix aqui. Então existe um usuário de integração ali que tá rodando automações com o cliente. Então aqui a gente consegue ver a aqui mais para direita aqui que tá tá distribuído já aqui pros pro time comercial, né? E aí mostra todo mundo aí, né? Todos os consultores. Exatamente. Tudo tudo liberado. Assim. Tem até uma questão que, se eu não me engano, um consultor pode, por exemplo, aqui pegar o o lead do outro aqui e começar a conversar com o cliente. Tem a este formalização, ela tá toda aqui, tá tudo numa estelha só, então todo mundo consegue ver tudo. Tem várias questões assim de acesso aqui que são bem bem complicadas que a gente não consegue resolver de forma simples. E a gente tá falando de comissão no final do dia doutor. Aí é f\*\*\* ficar mudando ali. que não tiver uma rastreabilidade também, isso pode dar um problema n assim, o a vantagem é hoje é que não tem ociosidade, mas é uma questão, tipo, começa a ter ociosidade total pode ter pode ter esse ponto. A gente também tem aqui a parte de contact center dele, já é aqui dentro.  
   
 

### 00:13:40

   
**Sone:** Eu vou pegar um um padrão aqui, mas basicamente essa linha aqui no momento tá volante ainda, ó. É, é, tá na ponta da volante ainda. Exatamente. Tem essa questão também. Então aqui tá geral, né, o contacto centro quanto com os clientes, essa mesma essa mesma visão, mas quando o link é distribuído, o cliente entra em contato, sobe um pezzinho aqui e o comercial já começa a falar aqui mesmo com com L. Teoricamente isso aí dá para ser substituído pelo Fort. É, é um, é um cliente de WhatsApp iso. Sim, tá integrado na inclusive com a Tuílio, só não tá na conta da Creditas Padrão L Communications, tá numa conta que era da volante, mas daria pra gente integrar. A grande diferença que aí é o que a gente não consegue plugar tão simples é porque a gente tem uma série de automações que a gente tem que entender o que que vai para BS e o que que vai para que a gente consegue fazer no flex. Deixa eu ver se eu tem alguma coisa aqui. Deixa eu ver aqui. Então, por aqui mesmo. Nossa, que eu botei em automações, ele replica as raias, só que sem nada eu escolho uma raia e tem uma série de automações de todas elas aqui que a própria área de negócio que faz, né?  
   
 

### 00:14:55

   
**Sone:** Então, com base nas informações que veio pro card, a gente consegue parametrizar algumas coisas. E aí aqui embaixo, ó, vocês podem ver aqui na esquerda, tem uma questão de envio de de WhatsApp. Então a gente programa aqui para enviar mensagens pro cliente também, mensagens automáticas aqui pelo pelo pelo Brix mesmo. Então uma das dificuldades que a gente tem de migrar pra plataforma de de comunicação, por exemplo, é fazer toda essa estrutura, né? Então o PTE vai pro flex na parte de automação, aliás, para trilha mesmo, na parte de automação, parte provavelmente teria que ficar aqui. A gente teria ter construir uma coisa no meio para ficar conciliando o essas coisas também, né? Eh, mas chegaram a analisar o o Coru porque ele tem os para gerenciar isso aí, né? Eh, mas assim, não é um negócio que você vai usar play dessa forma aí, né? Você vai ter que vai ter que plataformizar, né, o produto e aí começar a usar o componente. Uhum. E aí aqui a integração acaba, isso aqui tudo é tudo gerenciado pela área de de Bisdev lá, né? também tem essa caracterí característica de ter um um bisdag que é o siroma. Então ele que faz essas automações todas, todas as partes de configurações também.  
   
 

### 00:16:07

   
**Sone:** E aí aqui tem uma série de automações que a gente consegue fazer de mudar o card para um lado pro outro, esperar uma resposta do cliente, capturar a resposta, todas essas coisas meio básicas aí que a gente tem de de automação de mesmo. Acho que no geral, no geral é isso. Aí tem toda uma parte de de integrações aqui que a gente tem de webs também que a gente consegue criar aqui. A gente tem algumas questões também hoje na parte técnica, ã, o que tá mais pegando pra gente no bitrix é uma questão de limitação de requisições que ele tem, porque ele tem um um limite bem bem restrito ali, se não me engano, são é cinco requisições por segundo que ele tem. Se a gente começa a estourar isso, ele começa a dar uns timeouts. Se a gente segue fazendo requisições sem esperar ali passar esse esse tempo, eh, ele pega e desativa a integração, desativa o end point de integração. A gente teve um problema bem sério no meio do ano com as campanhas de marketing que a gente tem, que o a gente tem uma aplicçãozinha que o time de Martec desenvolveu que fica ouvindo aqui as movimentações de cards do Links. Aí ela vê as etapas que que passou e envia essa informação pro pro eventa, para otimizar as campanhas.  
   
 

### 00:17:27

   
**Sone:** Em determinado momento, essa aplicação fez muitas requisições, ficou fazendo requisições por muito tempo ali recebendo o 429. O Bitx pegou e baniu end point, não tinha monitoramento e performance das campanhas de marketing foi lá em cima, a gente perdeu quase 50% de de originação. Foi uma coisa bem bem complicada assim. Mas assim, esse é o principal ponto, né, de que que vocês estão, tipo, se foi a maior dor que passar, o principal assim de de todos assim, que realmente não a gente tem como contornar criando o midwer no meio e tudo mais, mas a gente já gostaria de realmente se livrar disso porque ahã a gente tem acho que a gente tá no penúltimo nível ali de contrato com o Brix em termos de infraestrutura, tudo e não mesmo que a gente suba o nosso contrato com eles é bem baixo, eles são uns 500 por mês, são um pouco menos. É bem bem loucante mesmo o CRM, até por isso que ele tem esse monte de limitação. Mas essa questão dos requestes a gente não consegue resolver, não tem mais o que a gente faça em termos de de contrato ali para melhorar isso, né? Então esse acho que é o principal ponto hoje. Duplicado ali da Paula Valquíria tava triplicado na coluna anterior.  
   
 

### 00:18:40

   
**Sone:** Oi? Não tinha três Paulas Valquírias. Aí agora tinha duas ali no Ah, não tem PI nu também. Hei, tem PI nu. É um cliente ali. Alios duplicados ali. Ah, sim, sim. É, tem essas questões também. Essa essa duplicação é uma coisa bem bem famosa. Daí a gente tá certo. É, não é escalável. Não é escalável. Tem vários outros problemas assim. por exemplo, a reativação do lead, redistribuição, se o lead entra de novo, ã, a gente não conseguiu uma forma legal de acaba se lê esses duplicados aqui, prente ter o registro tá entrando de novo, mas aí o time comercial acaba atuando sempre no primeiro. O que a gente faz aqui é a gente consegue redistribuir sempre esse vídeo pro mesmo comercial, mas o ideal seria que a gente conseguisse agrupar todas essas visões e mostra só que o cara tá simulando de novo. tem uma única visão do cliente, ó, ele simulou ele, veículos aqui, vê com ele qual que ele quer. É, até porque essa visão de do total ali em cima é completamente errado, né? Tipo, esses Paula Valquíria ali tem 80.000 ao invés de 40 dentro daquela soma.  
   
 

### 00:19:49

   
**Sone:** Exatamente. E essa visão aqui é a outro problema também bem grande do Bit que ser a extração de informações. Eh, temos aquelas tabelas genéricas, então pro time extrair, tem que extrair um monte de entidade que você não consegue cruzar e bota numa planilha, daí cruza tudo na planilha. Hum. Então tem tem uma série de coisas aqui que são bem bem complicadas. Um ponto relevante também, Túlio, para quando a gente migrar as plataformas ali, se a gente migrar a CRM e tudo mais, para CRM, a caracterização, a gente vai precisar lidar com esses dados também, a extração de dados, bem importante. Eh, tá, acho que tem algum claro aí alguma coisa. Eh, não, o que assim, eu acho que o que a gente tem ali daria para para vocês ir migrando, tá? O ponto é assim, pera vocês vão ter uma base, né? Mas eh vocês vão ter que construir basicamente beleza, lá dentro do do do backs, né? Eu acho que assim, o backs não acho que o backs vai ser o maior que trabalhou para vocês aí, tá? Eh, vai ser em cima aquele desenho de arquitetura lá de conectar os componentes de plataforma mesmo e é que é construir a construir o o fundacional, né? Sim. Eh, assim, talvez a parte de comunicação um pouquinho mais complexa, né?  
   
 

### 00:21:10

   
**Sone:** Tem que dar aí uma desenhar um pouquinho, tá? Eh, mas o CMIO deveria resolver o problema para vocês de workflow, né? Uhum. Ele só não é tão estranho. Aponta, por exemplo, ali que, ah, manda uma mensagem do WhatsApp, escreve na timeline um comentário, sabe? Ah, manda o negócio lá, então marca uma tag. Isso é vai ser a automatização dentro daquele miolo que vocês têm lá, que conforme vocês vão vão desenvolvendo, conforme a necessidade. Às vezes não precisa, tá? às vezes tá lá o dia mas não, isso acho que isso essa é a definição do do Bings, assim, tem muita coisa que agora até o o time tá tem um time mais dedicado a olhar justamente pra ferramenta e entender automações, campos, regra, inclusive o o Bruno Sean fazer um trabalho bem legal nisso. Então tem muita coisa mesmo. Inclusive essa visão de de pipe aqui talvez seja algo que tem seja interessante pro time comercial. Às vezes o cara tem que tá porque realmente trabalha muito com a captação de lead 100% realmente reativo, né? Então lead tem um contato seja no lead for ou seja WhatsApp e o time comercial atua. Então tem igual em autofim que o cara tem uma carteira fixa ali mensal que ele tem que ver como é que tá performando e atrás.  
   
 

### 00:22:23

   
**Sone:** É, então é o porque assim ferramenta ainda tem muita estrutura de camba, né? E aí foi o que eu comentei até com controle, né? É assim, ah, o desenvolveu um componente de campan, né? Eh, só que assim, a gente não precisa companhar Camban, né? Ponto que a gente usa a estrutura de Camban, porque as ferramentas Wi-Fi utiliza, a se resposta acaba utilizando, né? Eh, porque eu tenho uma visão completa de várias várias estruturas, mas quando eu coloco isso para ferramentas internas, né? Não necessariamente o campanha é a melhor opção, poderia ser uma lista. Eh, às vezes ele só precisa de uma lista, olha só, qual que é o meu próximo contato, qual que é a minha lista? Por quê? Eu tô olhando aquele pedacinho. Eu não preciso saber o antes e não preciso saber os depois, o que tá depois, eu preciso saber o que é o que é meu naquele momento, né? Porque depois que eu finalizei minha tarefa, eh, o próximo time talvez vai ser responsável, ou seja, eu movo pro próximo time e aí o próximo time só vai ver o que ele precisa, né? A gente tava, inclusive ontem a gente estava vendo a jornada e a gente tava discutindo muito que o time comercial tem que tomar muita muita decisão com leads que não vão seguir na na jornada agora.  
   
 

### 00:23:27

   
**Sone:** Então tudo ocorre através de movimentações aqui. Esse aqui é um quadrinho que a gente tem de de teste. Então sei lá, por exemplo, vamos dizer que tá nessa opção, ele desengajou e eu tenho que mandar uma mensagem para ele. Então eu deveria de enviar para essa coluna aqui que é sem resposta e isso vai te ligar uma automação. Isso aqui poderia dentro da tela do car ser um código de fechamento. Ó, o cliente desengajou e o sistema é que vai decidir o que vai fazer. Exatamente. E o sistema que vai decidir se vai entrar em contato. Então o time comercial acaba tomando muita ação até por esse modelo que a gente criou. O cara vê tudo, ele decide para R tem que atuar cara o L desengajou código de fechamento ali, seou por tal motivo, o sistema que dentro vai fazer e esse cara recebe o próximo, né? Então tem uma série de coisas aí que realmente eu acredito que pro comercial, talvez pra gestão ter uma visão mais analítica assim, ver tudo que tá acontecendo as etapas, tal uma visão disponível até o que site da vida seja mais interessante, mas pro comercial talvez o cara deveria de ter ali realmente a lista de leads que ele tá atuando naquele momento e pronto. Sim, deveria ser do radar dele, né? É assim, menos informação, ele consegue ser um pouco mais produtivo.  
   
 

### 00:24:30

   
**Sone:** Examente que ele tá tendendo no momento. Então o direcionamento é que o ox que a gente tá começando por alto fim, a gente consiga pensar numa próxima etapa dele e evoluir para atender também. É o que acontece, tá? Vamos lá. office eh, não é um negócio ali, ah, eu vou fazer o backofice de auto fim, né? E ele vai tá pronto já para para CC, né? Não é reaproveitável nesse nesse nível, tá? Eh, o que que o que que vai ser reaproveitável, por exemplo, dentro do backofice que eu tenho lá dentro do do universo, tá? Eh, base de cliente, né? Que é a gestão, por exemplo, visualização e edição de dados do cliente, tá? dentro de person, tá? Ou seja, se você usou person, né, você tem todo o formulário de edição de dados de contato, dado de endereço, visualização, tá tudo lá dentro já componente pronto. Mas o no caso do de carterização, carterização a gente vai fazer a carterização para autof, tá? E ele vai ser uma integração lá com CRM, né, de certa forma. Eh, e vai ter uma interface dentro do backofice para visualizar qual que é a minha tarefa, qual que é o meu link e as minhas ações que eu tenho que fazer ali.  
   
 

### 00:25:47

   
**Sone:** Isso é reaproveitado, tá? Eh, agora preciso construir a ficha do cliente. Uhum. Sabe consolidar ah, informação de auto, informações de dados da pessoa, né? Proposta, condições, né? Isso é vocês. Você vai ter um módulozinho ladinho chamado sítio si, né? auto e aí vocês vão desenvolver chamando as IP de componentes, né, eh, de plataformas, né, talvez personation e assim por diante, né, para construir uma visão que seja resumida pro pro cliente. E aí ali dentro vocês vão gerenciar como que vocês vão organizar, se eu vou ter aba, se eu vou se o usuário ele vai ter acesso, por exemplo, ver as condições, se ele pode editar as condições, né? Vocês vão gerenciar esse ponto aí, tá? Aí os os complementares a gente vai tá vai est disponível para vocês, né? Assim, eh futuramente a ideia é ter uma ter uma ficha também centralizada, né? Só que eu acho que a gente tá um pouquinho longe da gente ter isso aí, né? Nesse momento. Resumiu bem. E e aí acontece, tá? Voltando pá, o outro fim, ele vai começar a construir uma série de de coisas, então ele vai construir componentes também.  
   
 

### 00:27:06

   
**Sone:** oponentes que são genéricos, vamos supor, eh, ah, eu tenho uma listagem, né, com as propostas da pessoa, né, que é tipo uma listagem com os botões. AF vai construir isso aí, vai construir um componente que ele é genérico, independente, né, dos dados e se vai aproveitar, né? Ah, eh, Autofim criou um componente ali para editar as condições da proposta com para bater em price direto a interface, né? Coloca os valores, clica o botãozinho, simula e aprova, né? E aquele componente a gente pode simplesmente pegar ele e utilizar em sítio si aquele componente pequenininho, não o todo, né? Eu coloco ele dentro da minha interface. Então tem coisas que Autofim vai desenvolver que vocês conseguem otimizar também aqui do lado de vocês, tá? Aí no discovery de vocês da parte de caracterização que aí vai ser construído por vocês, aí vocês têm que considerar o nosso contexto aqui de sítio, sim, né? para eh porque a parte de distribuição vai ficar com vocês. A gente vai construir a partir do momento que entrar na ficha lá, né? Isso. A ficha e a tela inicial, né? Que vai ter onde o consultor vai acessar o que que ele tem que fazer, né? Qual que é a proposta que ele tem que atuar, isso a gente vai desenvolver, tá?  
   
 

### 00:28:22

   
**Sone:** Isso a gente vai desenvolver. Que que é quatro agora? Isso. E aí o ponto é eh o modelo tá sendo consto de filas, tá? Então assim, é um modelo de fila. Olha só, dá os livros da minha fila, né? Que tão alocado para mim, no caso atribuído, né? Como tava ali atribuído, né? Atribuído geral que acredita, né? Alto, né? Vai ter um defult também lá no na Zá possivelmente e aí eu vou atribuir um lit a uma pessoa e eu vou bater na viagem da da ZO e eu vou listar para mim só o que é o que é meu, tá? Eh, agora a regra de distribuição, né? Eh, ah, só tenho duas equipes de comerciais diferentes, né? E eu, uma tá lidando com ticket acima de 20.000, outro com ticket acima e abaixo de 20.000, tá? Eu tenho regra de distribuição. Então, essa regra ela vai est dentro da Zor CRM, né, que vai ser gerenciada pelo time de BP para dizer, olha só, ela ele vai configurar um workflow igual isso aí, tá? Uhum. Eh, dado essas condições, a pessoa, por exemplo, é, o carro é de São Paulo, tá dentro desse título, então ele vai para essa fila, dada essas condições, vai para outra fila, né?  
   
 

### 00:29:33

   
**Sone:** Então, quem vai gerenciar isso é o time do BP, né? Essas regras de distribuição. É, hoje esse esforço ali a partir do fim, tá? De formalização, tá com os TS, né? Então eles podem ir lá e parametrizar. Ah, quando retorno a dependência ela tem que ser distribu TL, sabe? Eu botei o PP que o time tá sempre fazendo otimização das coisas. Sim. Exato, né? Mas a ideia é que seja extremamente parametrizável porque cada BU, né, a gente vai construir uma coisa maleável e flexível, como comerciamos antes. Eventualmente, eventualmente vai ter algum tipo de detalhezinho que a gente não vai conseguir fazer. Aí a gente acontece me ajuda com esse ponto. Exato. Ou seja, mas eu tiro a carga do time, tá? Eu eu delegoo isso e dou autonomia pro time BP, né, pro time de de de negócio gerenciar isso com AP. É, acho que vai ter algum bem específico para cada, talvez para cada B, alguma distribuição que seja eh bem bem pontual e aí Daane, tipo, tem um canal aberto ali com eles e até qual prazou. Eh, eu fui até esses tempos lá no escritório deles em em Florianópolis e dá para conversar diretamente com eles também para alguns desenvolvimentos.  
   
 

### 00:30:40

   
**Sone:** Eles mandam pro time da Índia e não tocam para nós. Eles entendem, eles entendem acreditas como algo bem estratégico assim para eles. Isso é muito bom. E é legal esse modelo porque a gente tá fazendo, usando melhor cada, a gente tá olhando paraa experiência creditas pro nosso cliente interno e a gente tá usando o melhor da ferramenta, né, o que ela se propõe. Então assim, a gente não tá tentando integrar um monte de experiências diferentes do nosso lado e adaptando a nossa experiência à ferramenta que a gente escolheu. A gente tá criando a experiência e usando o motor dessas ferramentas, né, melhor. Eu acho que dá para comentar que tem mais um ponto, né, que é eh a a liderança, eles vão conseguir eles conseguem gerar o viatório dentro da dentro da propusão. Então, como eles têm acesso, eles podem gerar um funil lá dentro e acompanhar como aquela distribuição, sabe? Eh, não é assim, não é que eu vou sincronizar todos os dados, eu não vou mandar lá para Zorro, por exemplo, né, na hora da inventação, eh, o nome da pessoa, talvez não faça sentido. Por quê? Porque o consultor ele não vai usar as horras no dia a dia, ele vai usar nosso preco mandar o nome aleatório, tá ligado, né?  
   
 

### 00:31:53

   
**Sone:** Mas o valor da proposta, né? Eh, qual a cidade da pessoa, qual que é o da pessoa, né? Eu coloco isso lá e aí a de liderança só consegue criar relatórios, né? Eh, consolidados, né, no sobre inclusive real time, né, porque tá ali acompanhando. Então, eu tiro um pouquinho também a dependência aí talvez do do time de dados, né? ou um pouco da autonomia ali dentro daquele universo eles têm autonomia. É, se eles quiser pô um pouco mais alí beleza aí o time alguma coisa como escutar eventos de long atualizando em real time ali e só enviar o necessário, né? Sim, só pra classificação, né? E conseguir fazer, né? Eh, do bro de promoção. Show. Eu acho que aí as Ah, desculpa. Não, não. É só porque voltando à sua pergunta, né? Eh, a gente vai focar primeiramente em autofim, mas a gente não, a nossa mentalidade, Gabriel até falou aquição, que a gente for construir para alto fim, a gente vai estar uma mentalidade de flexibilidade e maleabilidade. Eh, você perguntou de fazer o discover, né? Se a gente fosse fazer o discover em todas as BU agora não ia cumprir o prazo, né?  
   
 

### 00:33:06

   
**Sone:** Nunca ia começar. Então a gente vai começar para outro fim, mas é bom que tenhamos, né, que você tenha essa informação de que a gente vai construir algo que não seja tão personalizado para autofim. Eh, vai ser assim, a gente não queria usar agnóstico, flexível para que eh sirva de alguma forma para sítio se quando for customizações quando entrar. Exato. Sabendo que a gente tá indo nessa direção o que foi muito específico, você já pode te falar, olha, a gente tem essa especificidade aqui, é sempre bom dar contexto, mas é que a gente parar e fazer o discover em cada lugar. Se a gente puder receber essas coisas específicas, você ex que atenda a todo mundo. É porque assim, que a gente vai desenvolver par CRM vai ser tudo igual, mas o o ponto de contato com CRM ele vai ser a longe, tá? Então assim, é obrigatório estar usando a long, só que no caso de Afin tá usando a a V0. Então assim, eh a gente vai conectar a V0 ali no caso de pin, né? Mas vai ser o ponto view único ali dentro do da da solução, tá? Então aqui ele vai tá usando a a V1 já, né? É. Então eh, mas assim, mas é um ponto detalhe naquele naquele naquela aplicação, né?  
   
 

### 00:34:21

   
**Sone:** Ou seja, eu não vou conectar o Por aqui porque para não, eu não quero ficar criando várias variações de integrações, né? De complexidade com produto diferente. Não. Ponto contato é a application, certo? E aí a gente pretende também se plugar communication, né? para usar filhos, das soluções que tão que communication tá prevendo de uso de a para comunicaçãoente final, tal. E aí tô entendendo que fica a cargo então do nosso desenvolvimento aqui. O backf se importa com a gente, né? Então a gente não precisa se preocupar, será que a ferramenta o Zorro consegue se plugar a comunication? Porque não é o Zorro, o Zorro é só carterização, não é o Zoro, tá? Porque o o consultor ele não vai est usando a Z, tá? Ele não sabe que existe teoricamente ele não precisa saber que existe ocupado. Só quem vai saber é a liderança, tá? Que tá acompanhando relatório, tá mudando parâmetro, mas ele tá usando permit, ele entra no ele entra no portal de operações, ele vai entrar no portal de operações, tá? Beleza. Ah, e outro ponto que a gente tá por agora, a gente vai precisar com FRIT, sim, um painelzinho ali para fazer algumas configurações pra área de negócio parametrizar algumas coisas ali com relação à classificação do lío.  
   
 

### 00:35:38

   
**Sone:** Isso a gente consegue já construir no backofice ou a gente faz parecido com o que foi feito no na rota fiscal ali de autopina, né, que é construir fora e lá no parâmetro vai editar aonde é a gente tem como a gente acaba fazendo essa questão do multibanco, a gente tem tipo, sei lá, eu tenho um meta para fechar com banco mensal, então a gente vai ter tipo um algoritmo ali para priorizar alguns bancos e isso vai mudando ao longo do mês. Então a área de negócio ali vai ter que vantagem. Cara, esse mês eu tô, sei lá, não fechei minha plata com Itaú, então eu tenho que priorizar Itaú. Cliente quer aprovar em mais banco, tem que ser, tem que Mas você escreve, você muda os parâmetros e escreve onde vai ser na nossa na nossa na nossa PI. Ah, tá. Ah, então usa o já usa o backofice já. Você vai ali criar um modulozinho ali, editar os dados, ele já tem a estrutura de BFF e vai bater na aptação de você e editar os dados. Beleza, já pode usar, tá? A gente chegou a falar, será que é o crigo, né? É, a gente tava pensando, já pode, já tem um, já tem um mínimo de estrutura ali com permissionamento para você gerenciarem quem pode, não pode editar isso, rollers, né?  
   
 

### 00:36:42

   
**Sone:** Eh, já para sair usando, tá? Isso já tá pronto. Our já fez tudo antes mesmo da minha chegada aqui, né? Que é o backof de e o de que começou ali, né? A gente unificou, né? E aí tá tudo dentro do mesmo grande projeto. Muito bom. Acho que era isso, né? Nada de ret, tá gente? Nada de ret. Nada de ret, tá? Alternativa no reto. Coloca, coloca lá módulozinho dentro do ferramenta muito rebragado para parametrizar aquelas coisas. Não, ele é mas é fala que o Maga faz lá faziam planilhas. Tem que ver o martelo, né? A marrita o step. É um loucante muito bom, mas é caro. Procurar acesso. Fechamos. Fechamos. Fechamos. Obrigada, né? Obrigada. Pois são chamar poderia aquelas planilhas todas. Sim, sim, com certeza. Adoro esses abre aquele só Gajal. Nossa, é aqui. Um detalhe aqui, ó. Eh, isso aqui não foi confir, né? Se fosse web ou web, né? Eh, isso aí a gente tem um já tem um estrutura de monor já, tá?  
   
 

### 00:38:39

   
**Sone:** Então, para vocês construir isso aí unificado, tá? Tanto a web quanto o BF, tá? Então, é duas aplicações, vai ser uma aplicação e aí ela cada um dela vai ter. E outra outra curiosidade, o LX tá representada ali, mas a gente hoje não tem uma Ah, era um 15 na época não não atualizou esse desenho. Na época a gente colocou porque se pensava dessa parceria, então e não rolou. Eu lembro disso que foi logo que eu tava vindo da da Ol para cá. E aí essa parte aqui, né, esse web web pensando em outviço aíor separado lá, tá? Dá para olhar muito como benefício fez, tá? Tá tudo eh integrado aqui. Eu evitaria o máximo começo, tá? Eh, fragmentar as aplicações, tá? Eu acho que inicialmente centraliza tudo, né? E aí, conforme a gente v cidade a gente vai expandindo, né? E aí, outra coisa, onde que a gente tá ouvindo gente? Ah, você tem mais duas horinas. Ele ele começou a reunião falando, nossa, você tem mais duas horinhas? Ó, você, eu e a En. Temos a mesma perplexidade em relação a à chegada da Gênesis. Eu eu fiz curso da Gênes eu fiz para e eu posso dizer que esse negócio aqui é é o você tá cortando seu próprio pescoço.  
   
 

### 00:40:06

   
**Sone:** Nossa. Nossa. Renato. Essa essa aqui tá mais atualizada aí. Tá. A gente acabou agrupando aqui para você. A galera acha que o função é ruim não conhece o gente. Meu Deus. Sabe sabe quando eu fui, fiquei uma semana no hospital, né? Você sabe sabe o que foi a última coisa que eu comi antes de ir pro hospital com aquela infecção brava? Uma uma um canapezinho no evento da Gênesis que o Renato me levou. Meu Deus, cara, que isso? Nem para fazer evento me serve. Mas eu tava com outros outras outras questões ali de imunidade baixa, mas vale como piada. Fui no evento da Gênesis pro hospital na sequência. O pessoal tá testando como alternativa contact, mas divergência. Então, a questão toda é que o teste foi feito com para validar a IABSA das contas, né? E aí a a gente viu melhoria pelo fato da gente ter automatizado o contato, né, que eu acho que foi essa melhoria de conversão de etapas, mas não de conversão final, né? E aí é esse era o pezinho que eles estavam colocando na porta. A gente tava tentando também direcionar para Mas é só tá aqui dentro. Mas só só para fazer chamada de telefone, não qualificar.  
   
 

### 00:41:46

   
**Sone:** É, é que aí entra entra todo o multicanal ali, né? Então, eh, até voz a gente toda dúvidas que voz o pessoal não tá usando ali, segue usando o mas basicamente WhatsApp com chatbot e algum eu fiquei pensando, a gente já tem o Zorsk integrado com com time de communication. Se a gente tem, por exemplo, no Zor que são coisas separadas, tá gente? eh tivesse, sei lá, o ID da proposta, talvez a gente já possa utilizar essa integração que eles já têm com e não tem a necessidade de autofim integrar diretamente com com Maso azul. Esse é a parte não é não, a isso vai porque a gente não quer que o consultor use o Zor não vai usar a a Azorro vai conhecer a proposta e um IDE vai entregar eu preciso entregar alguma coisa pro consultor, né? ontem a maior. Eh, consultou. Isso. Então, o ponto é que aí tá vendo postou que usa interface, ou seja, não é só o o ponto ali, é todo marcabolso de interface certamente disponível. Então, esse daí tem um um título de um filme da década de 50 que chama The Brain That Wooden Die, tipo daí o The Brain that Wooden Die. Nasceu como uma poque de, ah, mas tem um pezinho ali querendo entrar nessa. É, aí começou agora uma segunda fase dessa poque a gente até tá discutindo como que a gente que se envolve o mínimo possível, porque isso tá completando o nosso CMAP. E a que o objetivo do Renato ali, pelo que a gente entendeu com Silvão a palavra do Carlos é ter uma base de comparação com as ferramentas internas, né? Isso, eh, comío, tal. E a gente, ele gostaria que a gente insistisse mais um pouco em Gênesis para eles estão dispostos a melhorarem lá os o a árvore deles, né, de de atendimento. Então, estamos vivendo isso aí. Sim, é uma poque com uma atriz R consultoria, gerente de projetos até um lá da da consultoria tá participando. Então assim, tá tá meio gente com uma po que a gente tem comentado assim, né? Tem gente grande aí fazendo aí o negócio tá bom. Feliz, obrigado pelo  
   
 

### A transcrição foi encerrada após 00:44:30

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
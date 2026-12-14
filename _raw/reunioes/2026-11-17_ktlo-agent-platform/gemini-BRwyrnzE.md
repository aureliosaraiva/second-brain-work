# **ð Observações**  

 nov. 17, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjExMTdUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?usp=drive_web&tab=t.bukanerqr0oo) 

  
  

### **Resumo**

Reunião de status abordou progresso de tradução e incidentes de créditos via ajustes de fallback e padronização do Slack.  
  
**Status e Incidentes Técnicos**  
Fase 1 está quase concluída com tradução em andamento. Incidente de créditos exigiu configuração de fallback.  
  
**Arquitetura e Canais Slack**  
Definido padrão de nomenclatura para canais do Slack por contexto. Alinhado suporte a múltiplos contextos.  
  
**Integrações e Onboarding**  
Discutida integração de novos times e sobrecarga de trabalho. Foco direcionado para a estabilização.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Alinhamento de onboarding da plataforma de dados** A adesão da plataforma de dados e da equipe de Risk Bank foi mantida obrigatoriamente na plataforma atual, restando pendente a definição final de próximos passos diante da resistência técnica apresentada.

  

## **Alinhada**

  - **Separação de canais do Slack por contexto** A equipe alinhou a separação do uso do bot do Slack em canais específicos por squad, permitindo mapear um canal para múltiplos contextos com configuração flexível de alteração.
  - **Diretriz de execução para falhas de agentes** A equipe definiu que os testes e execuções devem ser rodados prioritariamente na plataforma, recorrendo à execução local e ajustes de prompt em caso de falhas até atingir total confiabilidade.
  - **Priorização de onboarding de novos times** A equipe alinhou a priorização da entrada dos times Lowan e Risk Bank na plataforma assim que a funcionalidade dos canais do Slack for liberada.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin\] Separar Canais Slack: Implementar a funcionalidade de separar o uso do bot do Slack em canais distintos por contexto. Essa medida visa organizar os aprovadores e evitar confusão entre os contextos de diferentes times.
  - \[Gabriel Mocelin\] Traduzir Plataforma: Concluir o processo de tradução da plataforma para o idioma inglês. Esta tarefa é um pré-requisito para prosseguir com as demais demandas do roadmap.
  - \[Lucas Souza\] Monitorar Onboarding: Criar um controle de acompanhamento para monitorar o status de entrada dos times na plataforma. Incluir um checklist para facilitar a comunicação com os responsáveis pelas transições.
  - \[Igor Oliveira\] Articular Onboarding: Entrar em contato com a Elisa e os responsáveis pelas áreas de Loan e Risk Bank para articular e priorizar a entrada desses times na plataforma.
  - \[Gabriel Mocelin, Lucas Souza\] Apresentar Backlog: Preparar e apresentar o backlog de metas para a próxima semana. O objetivo é discutir e definir as próximas prioridades após a conclusão da liberação dos canais no Slack.

  
  

### **Detalhes**

**Status da Fase 1 e Tradução da Plataforma**: Gabriel Mocelin apresenta o andamento do roadmap, indicando que a fase um está 99% finalizada ([00:03:20](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.rtdce6w05ymj)). Em paralelo, Gabriel Mocelin está realizando a tradução de toda a plataforma para o inglês, atendendo a um pedido de Aurélio ([00:04:22](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.n66f5q4di6st)).

-----

**Separação de Canais do Slack por Contexto**: Gabriel Mocelin relata a necessidade de separar o uso do bot do Slack em canais específicos por contexto e time, garantindo que apenas pessoas presentes no canal possam aprovar execuções e reduzindo a confusão com múltiplos contextos no mesmo canal ([00:05:26](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.tho7ujcqpim3)).

-----

**Incidente de Créditos e Configuração de Modelo de Fallback**: Gabriel Mocelin reporta uma falha ocorrida na sexta-feira devido ao esgotamento dos créditos da chave do ChatGPT no Light Large Language Model, o que causou falhas generalizadas por falta de configuração prévia do mecanismo de fallback para o modelo Gemini. O time de Machine Learning atuou na correção e configurou o fallback no Light Large Language Model para garantir a continuidade do serviço ([00:06:37](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.glfhy1symyuq)).

-----

**Arquitetura de Canais e Flexibilidade de Contextos**: Igor Oliveira e Gabriel Mocelin discutem uma nova estrutura arquitetural para o Slack, permitindo que um único canal suporte múltiplos contextos e que a alteração de parâmetros entre contextos e canais seja flexível para acompanhar futuras reorganizações de times e a eventual migração para uma plataforma web ([00:08:55](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.86vtg4qpc668)).

-----

**Alinhamento de Onboarding com o Time de Dados**: Gabriel Mocelin relata resistência e questionamentos excessivos por parte de Felipe e do time de dados em relação à escolha do TypeScript e à arquitetura da plataforma durante as conversas de integração ([00:13:05](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.dohqbuj62e8z)). Igor Oliveira reforça que as decisões arquiteturais foram tomadas por Aurélio e que a plataforma é a definida, comprometendo-se a participar das próximas discussões para alinhar a entrada do time ([00:14:02](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.fe0aqnn1g1d5)) ([00:17:14](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.4a1r3eaca1fy)).

-----

**Desempenho dos Agentes e Estratégia de Fallback**: Lucas Souza apresenta o acompanhamento visual das fases e relata queda de desempenho nos agentes de components e collections na plataforma em comparação com a execução local ([00:21:27](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.89has1279w6k)). Igor Oliveira e Lucas Souza alinham a diretriz de tentar a execução na plataforma utilizando o modelo GPT-5 Mini e recorrer ao agente local apenas se houver falhas, ajustando os prompts iterativamente ([00:24:14](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.4ocnkjp63v5b)).

-----

**Progresso de Integração do Time de Luan e Billing**: Lucas Souza e Gabriel Mocelin discutem o processo de entrada do time de Luan (Collections e Billing), apontando sobrecarga de trabalho do desenvolvedor Renato e atrasos na atualização de pull requests ([00:27:21](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.evlqv8f988sw)). Lucas Souza propõe criar um mecanismo de controle e checklist de status para acompanhar a transição junto a Elisa, integrante de produto ([00:29:09](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.mlefzkyq2ow7)).

-----

**Preparação para Entrada do Time de Risk Bank**: Gabriel Mocelin e Lucas Souza avaliam a maturidade dos agentes do Risk Bank, liderado por Gabriel Zagueto e Ingrid, e concordam em aguardar a liberação dos novos canais segregados no Slack para iniciar o onboarding do time e evitar retrabalho ([00:30:02](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.7h73s3nj1dsb)) ([00:31:40](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.xfn9z4lnblnb)).

-----

**Definição do Padrão de Nomenclatura para Canais do Slack**: Igor Oliveira, Gabriel Mocelin e Lucas Souza definem o padrão de nomenclatura para os novos canais segregados do Slack, adotando o prefixo catel-plataforma seguido pelo nome do time correspondente ([00:34:25](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.yvy1cmq9fh87)).

-----

**Planejamento das Próximas Migrações e Metas Futuras**: Igor Oliveira, Gabriel Mocelin e Lucas Souza discutem a entrada planejada do time Auto, liderado por Danilo Lima, para o final do mês e estabelecem que o foco imediato deve ser a estabilização de Luan e Risk Bank, deixando a discussão sobre metas e métricas futuras para a próxima reunião ([00:36:32](https://docs.google.com/document/d/1BxSSMZYwcluCzI1hf_urtSzc73QqzFGX7hbBRwyrnzE/edit?ouid=108913238464406425154#heading=h.hsn6wvxyy1b3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=HoC397C18fkE8AjHHM3XDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 17, 2026

## **KTLO Agent Platform - Transcrição**

### **00:00:37**

  

**Igor Oliveira:** О. Что? Minh Muda, tá? Se tiver falando, vou buscar café.

**Gabriel Mocelin:** Hallo.

**Igor Oliveira:** E aí,

**Gabriel Mocelin:** E aí, tudo bom?

**Igor Oliveira:** tudo bem? Você que a turma entra?

**Gabriel Mocelin:** Tudo na paz,

**Igor Oliveira:** Não vi quem aceitou.

**Gabriel Mocelin:** cara. Eu tava agora na dele ali com core components, com o Lucas, eh,

**Igor Oliveira:** Você

**Gabriel Mocelin:** e os meninos ali, mas acho que agora a presença dos meninos não vai fazer tanto sentido. Eh, dat Eles já estão puxando os agentes deles ali. Eh, mas eu acho que o Lucas é válido. Os demais eu não sei. O Henrique nem entrou na na dele, então e hora ele tá de férias.

**Igor Oliveira:** acha? Eu não entendi o que que você falou do o Lucas. O quê?

**Gabriel Mocelin:** É.

**Igor Oliveira:** Eu não entendi o que você falou do Lucas.

**Gabriel Mocelin:** Ah, eu eu o Lucas tava ainda na daily lá com com os meninos de cor components, então ele deve entrar daqui a pouco.

  
  

### **00:03:20**

  

**Gabriel Mocelin:** Acho que a presença dele faz sentido, mas o do Gabriel, do Samuel lá, acho que não passa. Não sei. O Henrique não tava aí. Não sei. E o Aurélio aqui, tô olhando a lista de convidados. Tá de FEPS.

**Igor Oliveira:** O Henrique não, não. Tô branco. Eh, vamos tocar o que dá para tocar eu e você e aí se o Lucas entrar eu toco com ele também.

**Gabriel Mocelin:** OK.

**Igor Oliveira:** Eh, eu não sei quanto você tá controlando o roadmap das fases aí, ô Gabriel. você tiver, queria ver. Eh,

**Gabriel Mocelin:** Não, tá com Lucas. Eh, eu tenho os cards.

**Igor Oliveira:** então vamos olhar isso que era uma das coisas que eu queria ver,

**Gabriel Mocelin:** Podemos

**Igor Oliveira:** mas não sei muito detalhe não, eu queria só uma lista de pictures que estão no seu backlog e a ordem delas.

**Gabriel Mocelin:** OK. Deixa eu trazer aqui. Aqui tem os os caras, o 477, né, que é o o a fase um, os meninos estão finalizando aqui.

  
  

### **00:04:22**

  

**Gabriel Mocelin:** Tem algumas coisas que estão em validação, que, por exemplo, o lote parcial aqui, que é quando tem que processar em lote, ele só não aconteceu, a gente ajustou, só não teve nenhum caso, aí ficou em validação, mas tá tudo meio meio finalizado aqui. fazer um, não quero nem entrar muito no mérito porque tá 99% finalizada, tá? Eu acho que essa aqui é a mais crítica, 478, que eu acho que tem mais coisas pra gente puxar. Eh, e tem eh, o que eu olho pro backlog, né? A primeira coisa tem que eu tô puxando e tá numa trilha paralela que tange tudo,

**Igor Oliveira:** M.

**Gabriel Mocelin:** que é eu tô passando a a plataforma tudo para para inglês pra gente seguir padrão e tudo mais. Foi um pedido do Aurélio e ele pareceu um pouco incomodado com isso. Eh, então isso eu tô tô tô tô indo aos pouquinhos porque eu não quero quebrar o que tá funcionando. Então tem que fazer primeiro conviver de duas formas, daí depois matar. Então é é meio meio chato isso, mas tá tá andando.

  
  

### **00:05:26**

  

**Gabriel Mocelin:** Uma coisa que eu acho que a gente deve ajustar, eh, e que é um pedido que inclusive veio, um pedido não, né, mas uma mensagem pedindo que é pra questão de convivência dos times,

**Igor Oliveira:** Что?

**Gabriel Mocelin:** que é essa, esse carinha aqui, eh, a aprovação passar ter aprovação ou melhor, separar o uso do bote do slack para canais diferentes. E daí isso a gente mata uma questão de approves também de uma variável que a gente Então vai aprovar quem tá no canal, se não tá no canal não consegue aprovar. E se tá no canal assume-se que pode eh aprovar uma execução do bote. Acho que aí cada time tem a sua, fica confortável como como quiser ali dentro. Coloca quem quiser, quem tiver contexto. São canais privados mesmo. Então isso já também faz a separação e que torna as coisas um pouco menos confusas. Se você abrir o canal hoje lá, eu particularmente já acho muito confuso com dois tips. Eh, já acho uma loucura ali dentro, eh, com com dois contextos rolando, quem dirá, três, quatro ou cinco, né?

  
  

### **00:06:37**

  

**Gabriel Mocelin:** Então, eu acho que esse é uma das coisas que a gente precisa evoluir assim de uma maneira muito muito rápida.

**Igor Oliveira:** Kord

**Gabriel Mocelin:** Eh, outras coisas que eu tenho puxado aqui em relação à plataforma mesmo foi sexta-feira a gente teve um problema, eh, e que daí eu tive que meio que parar. O que eu tava fazendo para ajustar isso foi que a nossa chave do chat GPT com o Light LLM, que é onde a gente tá consumindo, teve os créditos, a gente ficou sem créditos. E daí eu chamei desesperadamente o time de machine learning, porque a nosso modelo eh primário pro para esse projeto é o GPT5 Mini. E daí ele começou a dar a começou a dar um erro ali. A gente tem modelo, tem mecanismo de fallback configurado que troca, né? Se tiver alguma indisponibilidade aqui, eu quero eh repetir indisponibilidade e não eh ficamos sem créditos. eh, assume o modelo do Gemini e como a gente não previa que a gente iria ficar sem créditos, começou a quebrar tudo. Aí nada funcionava. E daí o pessoal me alertou, eu chamei o pessoal de machine learning, eles conseguiram ajustar ali do lado do lado deles, voltou a funcionar, mas também a gente acabou configurando o falleto no light llunto com o time de Machine Leal.

  
  

### **00:08:01**

  

**Gabriel Mocelin:** Então a gente tem dois mecanismos para que essa roda não pare de girar. Então isso entrou de uma fase de uma maneira paralela ali, porque era uma coisa muito mais crítica, mas que assim trouxe um pouco mais de complexidade, né? Mas deu tudo certo.

**Igor Oliveira:** Não,

**Gabriel Mocelin:** Eh,

**Igor Oliveira:** eu não fala

**Gabriel Mocelin:** de maneira geral, assim, eu acho, eu acho que se eu passar por todas aqui, eu acho que vai ser uma coisa muito, muito onerosa pra gente.

**Igor Oliveira:** não, não, não. Quero mais os grandes blocos mesmo.

**Gabriel Mocelin:** Mas eu acho que o que o que é extremamente necessário é esse cara aqui mesmo que tá, eu vou puxar ele, inclusive já tá aqui com o meu nome porque isso vai destravar de uma maneira melhor os outros times entrando enquanto a gente evolui a plataforma de maneira geral,

**Igor Oliveira:** Não, eu concordo. Deixa eu dar um pitaco aqui,

**Gabriel Mocelin:** com toda a certeza.

**Igor Oliveira:** a gente discute rapidinho com os eh fiquei pensando nisso também depois dos nossos quadros. E vamos lá.

  
  

### **00:08:55**

  

**Igor Oliveira:** Eh, tô pensando no futuro já, tá? Ah,

**Gabriel Mocelin:** M.

**Igor Oliveira:** mas eu tô olhando pro presente, mas pro futuro. O, lembra que a gente falou de dividir os agentes por contexto, certo? Não por time? Então, vamos sair dessa premissa. Vamos dizer que a gente tem agentes por contexto. Aí o primeiro pensamento foi legal, então vamos ter canal por contexto. Só que o uso não vai ficar bacana também, porque o time vai ter que ficar olhando três canais, não sei, você me dá tua opinião aí, tá?

**Gabriel Mocelin:** Sì.

**Igor Oliveira:** Sei lá. Então, o que que eu pensei numa uma estrutura, uma arquiteturinha aqui na minha cabeça? Vê se faz sentido. Sim, a tua configuração vai na graunalidade, é agente, canal, tipo um agente e um canal, um contexto, um canal, desculpa, um contexto, um canal, só que eu posso ter o mesmo canal para n contextos. Tá entendendo o que eu tô falando?

**Gabriel Mocelin:** um canal por squad e contextos separados na aplicação.

**Igor Oliveira:** É, eu é como se eu configurasse eh canal um, contexto A,

  
  

### **00:09:58**

  

**Gabriel Mocelin:** Sim,

**Igor Oliveira:** canal 2, canal 1, contexto B, canal 1, contexto eh C.

**Gabriel Mocelin:** sim. Eu concordo que deveria ser dessa forma, senão a gente vai primeiro eh criar muito lixo no slack, muito canal para pouco ganho ali. Eu entendo que se é o mesmo squad eh que vai atuar, por exemplo, Collections e Lore, pode ser o mesmo canal. Eu acho que é criar com uma complexidade a mais fazer um canal para cada um. Acho que é bonito, é legal, mas não tem um ganho efetivo disso.

**Igor Oliveira:** Eh,

**Gabriel Mocelin:** Acho que mais atrapalha o que ajudas.

**Igor Oliveira:** agora o mais importante, que é o que eu tô a tentando imaginar, é que seja possível e fácil eu mudar um contexto de eh um contexto de canal. Então vou dar um exemplo que que aconteceu agora. Antes era collections, um time, Lowan e Billy, outro time. A gente juntou low bid com collection. Então deveria ser simplesmente mudar um parâmetro. Ah, collections ficava no canal um, agora collections fica no canal dois.

  
  

### **00:11:05**

  

**Igor Oliveira:** E o canal dois é o canal de entendeu? Quer dizer,

**Gabriel Mocelin:** M.

**Igor Oliveira:** porque no futuro aí futuro, sei lá, a gente vai discutir bastante isso ainda, a gente para mim sai até do Slack e vai para uma plataforma web, eh, onde eu tenho tipo como se fosse o giro ali. Eu posso configurar três contextos para um para um dashboard X, que é o painel de controle do carinha lá, que ele vai atuar com os agentes e tudo mais.

**Gabriel Mocelin:** Uhum.

**Igor Oliveira:** Eu eu faria essa feature com certeza com essa flexibilidade de poder ter um canal para n contextos e a gente alterar fácil,

**Gabriel Mocelin:** Sim, eu acho que é bem bem bem plausível, tá?

**Igor Oliveira:** tá?

**Gabriel Mocelin:** Eh, criando vários canais, eu vou precisar de vários gatilhos, um para gatilho para cada canal eh no Slack. Eh, e daí o gatilho do Slack altera no próprio Slack. Ah, tá mandando para esse canal. Yeah. Nada para esse é tipo simples. Eh, não ou muda ou o próprio web hook. eh, qual web hook que tá usando, que é mais fácil ainda.

  
  

### **00:12:06**

  

**Gabriel Mocelin:** Então, bem tranquilo para fazer isso.

**Igor Oliveira:** Ah, faz ficar bem fácil configurável, porque as coisas vão mudar e vão mudar em breve. Começo do ano tá aí, todo começo do É verdade. Todo começo do ano tem reformulação de time. Então não inessa, tá? Faz, mas faz. Pronto para mudar, porque a gente vai mudar com certeza.

**Gabriel Mocelin:** Não. Beleza, beleza, beleza, beleza.

**Igor Oliveira:** Tá, então super alinhados. Aí me dá uma previsão depois de expectativa desse carinha porque ele realmente é bem importante.

**Gabriel Mocelin:** março. Tô brincando. Eh, eu devo puxar logo isso, tá? Eh,

**Igor Oliveira:** Tá.

**Gabriel Mocelin:** essa semana, eh, se eu finalizar essa questão ali de transformar a plataforma em inglês é chata para c\*\*\*\*\*\*, porque parece que não anda, porque você tem que ficar abrindo um PR para habilitar para que funcione de duas formas, para não quebrar, para depois remover o que tá tipo, ah, é chato para caramba. Isso aí é um processo oneroso e chato para fazer.

**Igor Oliveira:** Tá, ó. Então, combinado, decklog para mim é esse aí.

  
  

### **00:13:05**

  

**Igor Oliveira:** Depois a parte técnica, vocês se viram aí que eu não tô aqui.

**Gabriel Mocelin:** OK,

**Igor Oliveira:** É, beleza. Então, boa. Depois a gente vê o que faz paraa frente,

**Gabriel Mocelin:** isso aí.

**Igor Oliveira:** tá?

**Gabriel Mocelin:** Eu acho que um ponto sobre isso, Igor, eu me sinto, eu não entrei em contato ainda com o pessoal de Risky Bank. Eu me sinto confortável em falar para eles só depois que eu tiver isso, senão eu vou criar retrabalho, entendeu?

**Igor Oliveira:** Tá.

**Gabriel Mocelin:** Aí é,

**Igor Oliveira:** Queria entrar nesse método. Como é que tá o roadmap de onboard?

**Gabriel Mocelin:** então a gente conversou, eu falei só com o pessoal de de LAN porque eles já estavam olhando, mas Risk B eu queria segurar um pouco mais por conta disso. Eh, então ficou aquilo que a gente que a gente colocou lá naquela planilha.

**Igor Oliveira:** Então,

**Gabriel Mocelin:** Falei com o time de datita.

**Igor Oliveira:** mas eu não lembro das hã

**Gabriel Mocelin:** Falei com o time de datita. Eh, 500.000 questionamentos do por Typecript. Parece que a gente tava andando em círculo daquela conversa do Felipe do Aurélio.

  
  

### **00:14:02**

  

**Lucas Souza:** Ja.

**Gabriel Mocelin:** Eh, de qualquer forma, eles vão dar uma olhada na plataforma um pouco mais a fundo. Eh,

**Igor Oliveira:** Mas deixa eu só dar um norte aqui. Eu acho que o A tá comigo. Não é opcional. Eh, tipo, eles não têm muito eh não não é não tem muito o que dizer, tá? é o que é a plataforma é o que é. Podemos melhorar, podemos, mas decisões arquiteturais foram tomadas pelo Aurélio eh com vocês. Então é o que é, eles vão entrar. A questão é como só isso, tá? Só para enquadrar bem a discussão. Eh, se precisar ser mais firme,

**Gabriel Mocelin:** Eu concordo.

**Igor Oliveira:** seja mais firme. O Auréli tá do teu lado. É, ele tá de férias, mas ele tá do teu lado. Eh, traz ele aí para discussão assim que ele voltar, porque não tem. Ah, pode ser melhor sempre, pode ser menor, mas a plataforma é essa. Eles vão entrar nessa plataforma. Ponto. E aí, você acha que eu preciso entrar com a Tamir já, eu entro para tentar dar uma calmada nos ânimos lá.

  
  

### **00:15:06**

  

**Gabriel Mocelin:** Tá, tá. Eu vou vou vou tentar trocar uma ideia com o Felipe, tentar uma via mais tranquila. Aí qualquer coisa eu troco essa ideia aí contigo.

**Igor Oliveira:** Ah, construtivo, claro. Mas, cara, posturasforme é essa. Sejam bem-vindos para ajudar a gente a melhorá-la. de pau aqui. Nós vamos seguir evoluindo incremental, tá?

**Gabriel Mocelin:** Sim, sim, sim.

**Igor Oliveira:** A não seja um negócio

**Gabriel Mocelin:** É porque tipo a conversa, para ser muito sincero, Igor, a conversa, tipo, diversas perguntas que eu achei que não ia agregar em absolutamente nada. Tipo, o Felipe queria saber, por exemplo, porque a gente escolheu o Typecript. Cara, primeiro que não fui nem eu. Eh, a gente herdou uma aplicação antiga e segundo, cara, fazia sentido para para aquilo, tipo, não tem muito ficar. E daí ele trouxe muitas umas preocupações, tipo, ah, beleza, aí, por exemplo, você sai, sai de férias, o time que vai fazer ali vai saber fazer, assim, eu acho que ele tá sendo um pouco, sinceramente, muito ingênuo e achar que o time não vai usar IA para resolver os problemas.

  
  

### **00:16:10**

  

**Gabriel Mocelin:** Eh, porque e e principalmente eles de machine, o Felipe de Machine Learning, assim, que é uma das cabeças da empresa em relação a isso, sabe? Eh, isso eu achei muito curioso ele ficar batendo muito nessa tecla, sabe? Eu achei até estranho a a tamanha resistência perante isso, sabe? Mas eu não queria discutir com oito pessoas na minha frente assim, porque não não me ia levar a lugar nenhum no final do dia, sabe? Eh, então tirei uma série de dúvidas de como ela funciona, etc. Ela até questionou o que que o que que a gente entende por Cateló. Falei: "Cara, não era nem esse ponto da do do da conversa,

**Igor Oliveira:** Так.

**Gabriel Mocelin:** sabe? Eu achei estranho, realmente muito estranho, eh a quantidade de questionamentos de perante a plataforma em si, em como ela funciona, sabe? Enfim, eh se o o ponto é eu levantei, tipo, cara, ok, eu entendo o que você tá falando, mas eu não me sinto confortável. Gostaria de que o Aurélio entrasse nessa discussão também, porque você não vai ficar eu falando uma coisa, ele falando outra, aí no final quem vai decidir vai ser o Aurélio, sabe?

  
  

### **00:17:14**

  

**Igor Oliveira:** Ó,

**Gabriel Mocelin:** Então pode

**Igor Oliveira:** eu acho que eu vou ter que participar das inscrições, tá?

**Gabriel Mocelin:** ser.

**Igor Oliveira:** É porque se se a questionamento vai na conceituação do trabalho, aí é melhor eu tá perto para evitar que que a gente fuja muito de do que o programa tá tocando.

**Gabriel Mocelin:** Uhum.

**Igor Oliveira:** Me coloca, por favor, eu ajudo. Eu vou Quem que era produto que tava ali com ele? Era Tamires.

**Gabriel Mocelin:** Cara,

**Igor Oliveira:** Quem que é?

**Gabriel Mocelin:** não, não sei se tinha alguém de produto, cara, lá ninguém se apresentou, não conheço absolutamente ninguém de lá,

**Igor Oliveira:** Porque às vezes tem a gente entra lá de ser humano normal e ajuda vocês a

**Gabriel Mocelin:** tá? Tinha a Stef deles lá, que era Paula, tinha o Felipe e eu acho Paula.

**Igor Oliveira:** Paula Paula Kom.

**Gabriel Mocelin:** Paula. Mas ela está. Eh, deixa eu ver quem são essas outras pessoas aqui.

**Igor Oliveira:** Mas é a Tamires,

**Gabriel Mocelin:** Ed,

**Igor Oliveira:** né, que tá

**Gabriel Mocelin:** tinha lead lá, Data Platform Lead, que é a Ed, você de ajuda.

  
  

### **00:18:14**

  

**Gabriel Mocelin:** Deixa eu ver quem é aí. Eu acho que os demais eram engenheiros que tava lá.

**Igor Oliveira:** vou fazer o seguinte,

**Gabriel Mocelin:** É, os demais eram engenheiros. Uhum.

**Igor Oliveira:** eu vou Vou puxar um papo com data, tá?

**Gabriel Mocelin:** OK. OK.

**Igor Oliveira:** Mas coloca também nas próximas rodadas.

**Gabriel Mocelin:** Eh, assim, eu falei, é o que eu falei, o que eu assim bem bem sincero, o que ficou decidido é tipo, ele quis provocar e tipo a gente ter uma interface para usar uma outra linguagem ali dentro. Cara, eu falei beleza, eu posso até fazer um estudo de viabilidade para isso, mas eu não sei quando eu posso fazer isso, porque eu tenho outras coisas mais importantes para puxar agora.

**Igor Oliveira:** Ah, eles, tipo, o o ponto foi trocar a linguagem mesmo. M.

**Gabriel Mocelin:** É, ele queria tipo, ah, a gente abrir a a um estudo de viabilidade para ser uma plataforma agnóstica à linguagem. Eh, eu acho que esse esse foi foi o ponto. E daí ele levantou uma série de pontos ali de questões de segurança, mas assim, não não teve uma decisão final do que qual é os próximos passos perante deita, sabe?

  
  

### **00:19:27**

  

**Gabriel Mocelin:** Esse esse é o ponto.

**Igor Oliveira:** Так,

**Gabriel Mocelin:** Ó,

**Igor Oliveira:** так.

**Gabriel Mocelin:** eu eu vou te mandar um resumo do que o meu cloud trouxe, eh, só para te dar um pouquinho do norte, que daí talvez tem alguma coisa que eu posso estar tá esquecendo e tal, mas assim, deita vai ser meio pá E

**Igor Oliveira:** Oli também primeiro eu vou chamar

**Gabriel Mocelin:** é meio que isso.

**Igor Oliveira:** Pronto, já fiz aqui para ali. Vamos ver se ele consegue.

**Gabriel Mocelin:** Uhum.

**Igor Oliveira:** Deixa eu mandar mensagem um pouco. Beleza. Tá bom. Então deita, a gente desenrola isso aí, fica tranquilo. Aurélio volta também. A gente,

**Gabriel Mocelin:** É,

**Igor Oliveira:** eu imagino.

**Gabriel Mocelin:** ele vai ficar uma semana só, né?

**Igor Oliveira:** É, mas eu vou eu vou tratar com a lei até para dar uma pelo lado ali,

**Gabriel Mocelin:** Uhum.

**Igor Oliveira:** tá tudo certo aí. Aproveitar o Lucas aqui. Tudo bom, Lucas?

**Lucas Souza:** E aí? Beleza. Beleza.

**Igor Oliveira:** Ai, ai.

  
  

### **00:21:27**

  

**Igor Oliveira:** Nossa, estou choque. Ô, ô, Lucas, e eu queria eh daí ver você tem aquele acompanhamento visual da das fases aí pra gente acompanhar como como estamos.

**Lucas Souza:** Tem um. Eu não atualizo ele desde a semana passada, então vai ter que rodar uma atualização aqui.

**Igor Oliveira:** Se vocês quiserem mostrar e só falar também, não tem problema. que d senão a gente espera autorizar Gabriel, enquanto o Lucas abre, então, só para combinar, me coloca todas as funções com data, por mais técnica que seja,

**Gabriel Mocelin:** Tem nada marcado,

**Igor Oliveira:** E é,

**Gabriel Mocelin:** tá? Se tiver, eu aviso,

**Igor Oliveira:** é, é isso. E eu vou falar com a Alê, tá bom? E aí a gente fala com Aurélio na semana que vem.

**Gabriel Mocelin:** tá? Assim, eu colocaria eu, você, o Alê, o Felipe, o Aurélio numa sala, uma luva de box cada um e daí a gente vê o que faz. Eh, cara, tipo, sinceramente, é uma discussão que não faz o melhor sentido. E o ponto de não retorno do uso de a já foi há muito tempo, então o time de dentro tá só usando a, pode ter certeza.

  
  

### **00:22:58**

  

**Igor Oliveira:** Eh,

**Lucas Souza:** He.

**Gabriel Mocelin:** Uma dúvida no Alen, será apresentado alguma coisa disso? Eu nem tô nem tava sabendo.

**Igor Oliveira:** Soube que será. Achei. Não, achei que era até você, não é?

**Lucas Souza:** Soube o que será também.

**Gabriel Mocelin:** Eu não.

**Lucas Souza:** O Gabriel, você saiu do dele, o Gabriel falou que à tarde ele parece que quem vai apresentar ele é o Mateus.

**Gabriel Mocelin:** Então, ó, eu não tava sabendo,

**Lucas Souza:** Aí eu não também

**Gabriel Mocelin:** mas tudo bem. Tô feliz.

**Igor Oliveira:** Vai lá,

**Lucas Souza:** não é tem que tem que tem que aparecer depois

**Igor Oliveira:** vai lá ganhar teus lados também, Gabriel.

**Lucas Souza:** melhor,

**Gabriel Mocelin:** É isso.

**Igor Oliveira:** com os caras.

**Lucas Souza:** ó. Ele tá meio bugado porque ele tava com data máxima só até passado, mas dá para ver. Fazer pronta.

**Igor Oliveira:** Что?

**Lucas Souza:** Pera aí, deixa eu bugou minha visualização aqui. Aí, faz zer pronta, fase um basicamente pronta também. Ainda tem uns agent, a gente ainda tem que refinar melhor a performance do dos agentes de components.

  
  

### **00:24:14**

  

**Lucas Souza:** Eles ainda não tão zero bala igual tava fora da plataforma.

**Igor Oliveira:** era um dos pontos que eu ia trazer paraa conversa aqui. Você já então eh traz traz aí, eu tenho percebido tanto components quanto collections com um volume bem mais baixo. Eh,

**Lucas Souza:** Uhum.

**Igor Oliveira:** isso aqui é novo patamar ou tropeço de entrada na plataforma?

**Lucas Souza:** Tem tem um pouco das duas coisas. a gente recebeu, ainda tá recebendo novos contextos de problema que a gente não tinha cobertura nos agentes de components. E o o que já tava com a performance legal, os meninos comentaram agora no Dave que não tá não tá eh exatamente com a performance que a gente tinha antes. casos que seriam resolvidos, que são resolvidos pela skill, pelo agente local, ainda estão tropeçando na resolução dentro do da plataforma. E aí o que que eu orientei os meninos, inclusive foi logo depois que você saiu do do daily agora, ô ô, Gabriel, o Falei Gente, tenta rodar na plataforma, mantenha rodando na plataforma, se não resolver, roda para resolver com o agente local, até a gente ter a confiança de desligar o o agente local.

  
  

### **00:25:27**

  

**Gabriel Mocelin:** Isso. E acho que collections acho que deve ser um novo patamar,

**Lucas Souza:** Isso.

**Gabriel Mocelin:** porque daí e exato,

**Lucas Souza:** Collections não tem mais nada rodando no local, né? Já tão, já tava na plataforma.

**Gabriel Mocelin:** já era o que rodava ali. Então,

**Igor Oliveira:** Então aí tem uma provocação aqui, tá meio no sentido da factore. Eh, isso aqui parece ser o modelo, vai que a gente sai do cloud e tá indo pro mini, correto?

**Lucas Souza:** Pode fazer sentido.

**Igor Oliveira:** Por que que a gente não usa o cloud?

**Gabriel Mocelin:** com o modelo de de resolução.

**Igor Oliveira:** É.

**Lucas Souza:** Não sei dizer.

**Gabriel Mocelin:** Isso foi só herdado. É, tava como GPT5. É, e a gente só manteve.

**Lucas Souza:** Угу.

**Gabriel Mocelin:** Na verdade, o modelo não é nem o Gemini, né? O Gemini é o Fallback. O modelo é o principal é o GPT5 MI. Dá, dá para, dá para fazer um teste. Só tem que ver se a nossa K que foi gerada do Light Ll tem disponível

  
  

### **00:26:25**

  

**Igor Oliveira:** É o GPT,

**Gabriel Mocelin:** esse o é

**Igor Oliveira:** o modelo central codex lá ou Sol, quer dizer,

**Gabriel Mocelin:** GPT5 mini. Eu acho que é é só isso.

**Lucas Souza:** Угуm.

**Igor Oliveira:** não. Aqui, aqui ponto da minha provocação é agora a gente tá brincando sério, então vamos ter que ter avaliação de modelo, vamos ter que ter avaliação de prompt.

**Gabriel Mocelin:** Sì.

**Igor Oliveira:** Acho que o trabalho é não se conformar com com a menor assertividade. Eh, e concordo, Lucas, com o seu estratégia. Vodar o fall. Não resolveu, pô. Roda no local, ajusta o prompt. Roda no local ou sen não ajusta o prompt roda de novo. Não deu. Roda de novo. Não deu. O local não faz na mão. Isso é direcional aqui.

**Lucas Souza:** Sim, foi exatamente isso. El falou: "Ah, se a gente tiver confortável de que a sucede, não, a gente não tá confortável de resolver nada, não.

**Igor Oliveira:** Não.

**Lucas Souza:** A gente a gente usa fallback aqui e vida que segue." só resolve na

  
  

### **00:27:21**

  

**Lucas Souza:** mão o caso novo se a gente entender que não faz sentido criar skill agora a página

**Igor Oliveira:** alinhado, tá? Tá bom. Então, fase um. Eh, p\*\*\*, mas eu quero saber quem tá entrando, quem tá entrando hoje. Vai, vamos lá.

**Lucas Souza:** quem tá em processo de entrada é Luan começou a fazer a entrada na plataforma tá parado. Ele ele já subiu acho que um dois PRs ali,

**Gabriel Mocelin:** Exato.

**Lucas Souza:** o e o PR já cabucou. Ele já vai ter que ter um retrabalho,

**Gabriel Mocelin:** escrever tudo.

**Lucas Souza:** reescrever que ele já evoluiu a plataforma e aí ele ficou para trás.

**Igor Oliveira:** Mas e aí, quem tá coordenando isso com eles?

**Lucas Souza:** É o Renato.

**Gabriel Mocelin:** Eh, o Renato, mas ele é o desenvolvedor lá, não sei como é que quem que é de produto que tá direcionando lá do lado de collections e barra Loan barrabilin

**Lucas Souza:** É,

**Gabriel Mocelin:** barra sei lá mais quem.

**Igor Oliveira:** É, a Elisa tá em produto. Mas o Renato, por que que ele parou assim?

  
  

### **00:28:16**

  

**Igor Oliveira:** Tem um motivo.

**Lucas Souza:** é,

**Gabriel Mocelin:** A única coisa que ele me falou,

**Lucas Souza:** ele falou que é sobrecarga.

**Gabriel Mocelin:** ó, a única coisa que ele me falou que ele tava, isso foi semana passada, inclusive, porque ele tava cheio de coisas. Semana passada não foi dia, é semana passada, dia desculpa, demora,

**Igor Oliveira:** Chinela tá Ч.

**Gabriel Mocelin:** semana tá cheia de coisas. Eu falei: "Não, beleza, só a gente tá evoluindo a plataforma porque eu fui avisando ele, ó, isso aqui tá mudando, vai ter que mudar no PR e tudo mais, conforme a gente". E daí ele só fez um questionamento, falou: "Ah, o Murillo disse que vamos ter passas por domínio, por exemplo, collections e outro para long". Eu falei: "Sim, é exatamente isso e tal". Eh, mas dentro do C own Honers vai ser exatamente a mesma coisa, porque é o mesmo squad que tá é o time ali dentro do do Git Hubble. E ficou por isso, n? Ele nunca mais me respondeu, não atualizou o PR. E daí eu meio que beleza, isso não é um problema nosso aqui, e sim na priorização do lado deles.

  
  

### **00:29:09**

  

**Lucas Souza:** É,

**Igor Oliveira:** Zero.

**Lucas Souza:** eles tiveram uma bomba,

**Gabriel Mocelin:** Eh,

**Lucas Souza:** né, agora no fim de semana, agora que você você começou a falar e eu lembrei. Na hora que você começou a falar, eu lembrei que a turma ficou até 11 da noite de sexta, sábado, domingo trabalhando.

**Igor Oliveira:** É, não foi com preguiça não,

**Lucas Souza:** Eh,

**Igor Oliveira:** viu? A turma tava f\*\*\*\*\*.

**Gabriel Mocelin:** não, não, não tô, não tô de forma alguma apontando. Acho que deve ter um motivo muito plausível, mas assim,

**Lucas Souza:** sim.

**Gabriel Mocelin:** eu não consigo fazer esse controle e cobrar o pessoal, ah, vamos usar, vamos usar, não, não dá, tô puxando outras coisas, sabe?

**Igor Oliveira:** Não, mas é bom vocês falarem para mim a porque aí eu puxo, entendeu?

**Gabriel Mocelin:** Tá bom.

**Lucas Souza:** É, eu posso criar um criar um controlinho aqui para ir acompanhando a turma também, que aí eu faço essa comunicação com a Elisa, faço com com essas pessoas que estão se encabeçando cada uma das transições pra Yeah. acompanhando meio que es status, né? A gente cria um checklist de status.

  
  

### **00:30:02**

  

**Lucas Souza:** Daí eu consigo automatizar uma paradinha dessa.

**Igor Oliveira:** Mas vamos lá. Lowan tá entrando essa semana. Quem mais tava na fila?

**Gabriel Mocelin:** E daí risk bank eu ia mandar mensagem eh que eu te quero que eu falei agora que sem essa questão do slack eu fico um pouco recioso de muita gente começar a entrar ao mesmo tempo, sabe? Porque é rápido para trazer uma um agente, não é um uma um bicho de sete cabeças. O time de core component já trouxe seis, cinco, seis. Então esse esse é o meu meu ponto, porque isso vai criar retrabalho para todo mundo, entendeu?

**Igor Oliveira:** Quando você consegue liberar esse store do canal, que acho que esse é o principal bloger,

**Gabriel Mocelin:** Eu para mim é para mim é,

**Igor Oliveira:** certo?

**Gabriel Mocelin:** eu vou vou questionar o Cláudio se ele entende, se tem alguma coisa maior do que isso, mas para mim é essa questão do canal. vai separar pro canal porque senão isso vai virar uma bagunça generalizada ali dentro.

**Igor Oliveira:** Me coloquem todos, tá? Tá sendo muito legal ver as pessoas usando a plataforma

  
  

### **00:30:57**

  

**Gabriel Mocelin:** É bacana. Eu coloquei notificação sempre que me mandou uma mensagem, não importa quem, só para dar uma olhada, para ver como é que tá. Então, bem bem bem feliz com com o resultado por hora,

**Igor Oliveira:** e a gente

**Gabriel Mocelin:** mas eu vou tentar liberar essa semana ainda, isso, tipo, vou tentar acelerar isso da maior forma ali, matar essa questão de mudar a plataforma para inglês, eh, e já começar a puxar isso na sequência.

**Igor Oliveira:** para mão na cabeça.

**Lucas Souza:** O time de risk.

**Igor Oliveira:** Vai cair tudo teus cabelos, velho.

**Gabriel Mocelin:** Não, cara, que eu tô coçando aqui atrás e aqui já tá caindo, né? Tô voltando a ficar calvo porque vai cair mesmo.

**Lucas Souza:** Ô, ô, Igor,

**Igor Oliveira:** Desespero é R$.

**Lucas Souza:** o time de Red,

**Igor Oliveira:** Cada vez que ele faz assim, velho.

**Lucas Souza:** né? Imagina,

**Gabriel Mocelin:** Não,

**Lucas Souza:** é tipo aqueles cara que tá assim, ó. Tá, faz aqui.

**Gabriel Mocelin:** não, não. É só coçando aqui. Aqui é que a área doadora coa.

  
  

### **00:31:40**

  

**Lucas Souza:** Cada cada coceirinha é $.

**Gabriel Mocelin:** A área doadora coa para c\*\*\*\*\*\*. M.

**Lucas Souza:** Mas, ô Igor, você como que tá a maturidade dos agentes de risk banking? Porque eu troquei uma ideia com o Zaka, você tinha falado: "Caramba, o Zaka tá super interessado já de trazer a turma de benefício". Aí eu falei, pô, vocês já querem, já vão colar a semana que vem, vocês já vão colocar o nome na lista? Falou: "Pô, não, porque não tem exatamente um agente construído de BNP, pô. Aí é brincadeira, né, meu?

**Igor Oliveira:** É, então é isso que eu tô, eu vou ter que trabalhar nisso agora. Eu falei com eles ontem até eu mesmo concordei em eles fazerem local primeiro, tá? Eh, então, tipo, eles estão no zero,

**Lucas Souza:** Aí loucura\!

**Igor Oliveira:** aí é loucura passar ir direto. É, deixa eu ver uma coisa. Risky, né?

**Lucas Souza:** É porque se, tipo, se o risk não tiver exatamente agentes prontos,

**Igor Oliveira:** Não, o risk tá legal.

**Lucas Souza:** ah, beleza.

**Igor Oliveira:** O Risk tem Risk bateu 22 agora.

  
  

### **00:32:40**

  

**Gabriel Mocelin:** É o,

**Igor Oliveira:** Esse mês tá batendo 10%. Não é pouco.

**Gabriel Mocelin:** mas o Gabriel Zagueto me chamou aqui,

**Lucas Souza:** Uhum.

**Gabriel Mocelin:** me parecia bem sólido. Inclusive, tem até um bote no slack lá, que é o tal do tesoureiro.

**Lucas Souza:** Угуm.

**Gabriel Mocelin:** Me parece que tava tava legal o projeto dele. Inclusive ele falou: "Cara,

**Igor Oliveira:** Eu

**Gabriel Mocelin:** ele até pediu para ver como é que tava, porque tava dependendo sempre de rodar na máquina dele e tudo mais. Então, Brisking Big me parecia bem sólido a a movimentação deles

**Igor Oliveira:** acho que é eu acho que o

**Gabriel Mocelin:** ali.

**Igor Oliveira:** Risk tem chance de alavancar talvez para plataforma porque realmente bate no teto dele ali sem ele. Então acho que risk é meio que puxar eles, tá?

**Lucas Souza:** Tá? Então a gente fica tendo a a separação dos canais, a gente já puxa eles.

**Igor Oliveira:** Não,

**Gabriel Mocelin:** Quem é a pessoa de produto lá,

**Igor Oliveira:** eu sou consequente.

**Gabriel Mocelin:** Igor?

**Igor Oliveira:** É,

**Lucas Souza:** Você quer colocar os cara agora?

  
  

### **00:33:33**

  

**Igor Oliveira:** não, não, já chama eles agora porque, ó, hoje é terça-feira, essa semana vai até quinta. Até lá vocês estão decidindo ainda quando vai. Fala, cara, semana que vem o Gabriel acabou, pode vir. E a e tudo bem, entendeu? Vai até ele instalar o primeiro agente. O Gabriel acabou o o canal, eu acho.

**Gabriel Mocelin:** Amém.

**Lucas Souza:** É isso.

**Gabriel Mocelin:** Espero que sim. Espero que sim.

**Igor Oliveira:** É, não vamos perder outração não,

**Gabriel Mocelin:** E assim,

**Igor Oliveira:** cara.

**Gabriel Mocelin:** a gente tá sendo assim,

**Lucas Souza:** Леза.

**Gabriel Mocelin:** eu quero ser pé no chão porque tem que entender se não tem alguma coisa maior do que isso, mas por é a única que eu consigo visualizar assim com a experiência que eu tô da plataforma. Se tiver alguma outra coisa, eu sinalizo, mas eu acho que isso já libera a galera para assim acelerar esse processo. Só tem que ver daí quem é pessoa de produto deles priorizarem lá. Eu não faço a menor ideia. E a liderança eles lá, eu acho que é a Ingrid, né?

  
  

### **00:34:25**

  

**Gabriel Mocelin:** Eu, ela também tá tava no loop das conversa.

**Lucas Souza:** Bem aqui café lisa também não tá.

**Igor Oliveira:** Tudo bem, Elisel? Você consegui imaginar isso?

**Lucas Souza:** É isso.

**Igor Oliveira:** El vai acertar o Aí vamos falar nome dos canais já.

**Gabriel Mocelin:** Tá bom. Tá bom.

**Igor Oliveira:** Vamos decidir já. Então, eh, para mim é o mesmo prefixo do anterior, Catalform. Agora eu colocaria um squad, traço o nome da squad ou time traço o nome do time para ter um para saber

**Gabriel Mocelin:** M.

**Igor Oliveira:** que todos daquela daquela árvore são

**Gabriel Mocelin:** Tá.

**Lucas Souza:** É, colocaria o mesmo nome que a gente tem lá no no material do dash. Não,

**Igor Oliveira:** qual que é a materialidade

**Gabriel Mocelin:** Talvez eu, para não ficar uma tripa gigante no número do canal,

**Lucas Souza:** é, vai ficar uns negócios gigante, né? Verdade.

**Gabriel Mocelin:** eu colocaria tipo Kap, Catel platform abreviado, eh, e o o nome do do canal ali, eh, eu acho que fica um pouco um pouco melhor. Aí vai ser a sigla da sigla, né, que atelior já é uma sigla, mas acho que funciona, sabe?

  
  

### **00:35:33**

  

**Igor Oliveira:** Catele plático.

**Gabriel Mocelin:** Ah, catel AP, sei lá.

**Igor Oliveira:** É catelor platendo.

**Gabriel Mocelin:** Pode ser.

**Lucas Souza:** Pode ser. Tá sentido.

**Gabriel Mocelin:** Ah,

**Igor Oliveira:** Então vamos eh mais ou menos,

**Gabriel Mocelin:** mas isso é perfilmaria, né, gente? Assim, sinceramente, não.

**Igor Oliveira:** viu? Porque para quem tem 65 milhões de canais, isso é bem importante.

**Gabriel Mocelin:** Ah, mano, isso é um problema do Igor, não do Gabriel, né? tá louco. Pior que eu me perco muito nos canais.

**Lucas Souza:** Угуm.

**Gabriel Mocelin:** Eu não sou a pessoa mais organizada com Slack. Para mim é tudo jogado assim, eu às vezes me perco. Não, não tinha que parar um dia e e começar a separar certinho por contextos ali. Mas eu sou um pouco preguiçoso para isso, eu confesso.

**Igor Oliveira:** Então vamos de catelhal plat traço o nome do time. Aí cada um escolhe o teu nome, tá? Eh, beleza. Então, Lowan é o próximo, Risk é o próximo. Eu tô entendendo que não temos mais ninguém na fila, né?

  
  

### **00:36:32**

  

**Gabriel Mocelin:** Ah, deixa eu pegar a plataforma lá.

**Igor Oliveira:** seria alto.

**Gabriel Mocelin:** É.

**Lucas Souza:** Auto vai querer fazer, vai conseguir fazer essa migração sem o Vand.

**Gabriel Mocelin:** Deixa eu ver

**Lucas Souza:** A gente tá de espera semana que vem.

**Igor Oliveira:** Eh, teoricamente sim. tá com o

**Gabriel Mocelin:** alto. Quem que me chamou foi o Danilo Lima,

**Igor Oliveira:** Danilo. Isso, Danilo. Dan iniciativa é do Danilo. Alto.

**Gabriel Mocelin:** que eu acho que é o outro que também tava com o mesmo problema, tá na máquina dele, estoura token e não sei o quê. E e e assim a gente vai seguindo.

**Igor Oliveira:** Só que que eu combinei com eles, cara. Põe a cabeça na terra aí, duas semanas de agentes voando. Aí depois vocês falam de plataforma. Então eles devem chegar mais pro final do mês. Então tenta tracionar a turma aí de low. Eu vou fazer minha parte também, tá? Vou falar com a Elisa. Lowan e risk. Foco total para eles entrarem.

  
  

### **00:37:26**

  

**Igor Oliveira:** Já é um B. Só se tiver collections, Lowan, Risk, components, as grandes plataformas estão aqui. Então aí depois é trazer as BUs. Aí deixa comigo que eu vou tocando a turma.

**Gabriel Mocelin:** Угуm.

**Igor Oliveira:** A gente aqui aí que eu queria discutir com vocês. Eh, a semana que vem a gente volta mais. Nossa, me 10 já acabo aqui. Eh, a gente volta. Mas o depois do slack para mim é pensar nos próximos passos, tá, Gabriel? Aí preciso de vocês.

**Lucas Souza:** Aš É médicas, é médicas, é trabalhar na visibilidade das éticas aqui.

**Igor Oliveira:** É isso. É aí.

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** Semana que vem vocês me falam que tá no backlog das metas coisas pra gente combinar e bater o martelo, tá? Mas por enquanto foco em liberar o canal e a gente bota o resto da turma aqui dentro.

**Gabriel Mocelin:** Fechou.

**Lucas Souza:** Beleza,

**Igor Oliveira:** Valeu,

**Gabriel Mocelin:** Beleza.

**Lucas Souza:** estamos junto.

**Gabriel Mocelin:** Valeu,

**Igor Oliveira:** até mais.

**Gabriel Mocelin:** galera.

**Lucas Souza:** Saludo igualmente.

**Gabriel Mocelin:** Bom almoço aí.

  
  

### **A transcrição foi encerrada após 00:38:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 set. 29, 2026

## **Arquitetura ktlo-agents**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com)

Anexos [Arquitetura ktlo-agents](https://calendar.google.com/calendar/event?eid=MGpiNGpvbzhnMm43NGc2dm1xdDIzMHJjbGcgZ2FicmllbC5tb2NlbGluQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?usp=drive_web&tab=t.xkntkqh574sz) 

  
  

### **Resumo**

Migração executada com arquitetura centralizada e força-tarefa estabelecida via operações alinhadas  
  
**Migração de Microfrontend**  
Projeto de migração no Z Cloud executado com sucesso e baixo custo estimado.  
  
**Arquitetura Monorepo para Agentes**  
Proposta de centralização de agentes Catel em monorepo unificado para evitar duplicações.  
  
**Força-Tarefa em Operações**  
Experimento de 15 dias estabelecido para alinhar frentes paralelas e garantir governança.

  
  

### **Decisões**

## **Alinhada**

  - **Centralização de Catel Agents em monorrepo** Ficou acordado que o projeto Catel Agents será estruturado como um monorrepo centralizado para evitar a duplicação de aplicações entre os times.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Preparar Relatório: Baixar o projeto Catel Agents, criar um relatório de próximos passos e compartilhar com Gabriel Mocelin para equalizar a visão técnica e de arquitetura.
  - \[Gabriel Mocelin\] Agendar Reunião: Agendar uma reunião presencial (in person) para discutir a arquitetura do projeto com os envolvidos, incluindo a equipe técnica e os convidados adicionais.
  - \[Gabriel Mocelin\] Convidar Stakeholders: Convidar Will (Infosec) e Mateus para participar das discussões de arquitetura, garantindo que compreendam o contexto e os pontos de conexão da plataforma.
  - \[Gabriel Mocelin\] Finalizar Components: Auxiliar Mateus a finalizar as tarefas pendentes de components antes do prazo de saída de Mateus (dia 15).

  
  

### **Detalhes**

  - **Migração de Microfrontend no Z Cloud**: Aurélio Saraiva relata a execução de um projeto de migração utilizando Z Cloud, envolvendo um sistema de microfrontend unificado com sessões ativas por quase um mês e dezenas de componentes. A estimativa de tempo dedicada ao processo é de cerca de três dias de trabalho contínuo, com um custo estimado em 8.000 caso fosse executado com IPI. Evandro Chimatti de Camargo comenta que o custo é considerado baixo ([00:01:52](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.o8cb4p1j3rn4)).
  - **Estratégia de Centralização e Arquitetura Monorepo para os Agentes Catel**: Gabriel Mocelin e Aurélio Saraiva discutem o problema do desenvolvimento fragmentado de agentes, no qual múltiplas microaplicações possuem configurações duplicadas e parametrizações isoladas de Slackbot para executar as mesmas funções ([00:03:08](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.o5tu4ipvbdqt)) ([00:12:17](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.d3lbgqgdskon)). Como solução, Aurélio Saraiva propõe centralizar todos os agentes Catel em uma estrutura de monorepo unificada, permitindo que novas equipes, como a de B2B, criem agentes com facilidade e aproveitem as integrações existentes com Jira e Slack sem precisar configurar toda a infraestrutura do zero ([00:04:10](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.ri52awusee9b)) ([00:13:18](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.sxostyhq65nw)). Gabriel Mocelin concorda que uma abordagem monolítica é mais coesa do que duplicar configurações, apontando que os componentes também se conectarão a essa plataforma ([00:05:21](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.tiqyvjqitsym)). Aurélio Saraiva define como etapa inicial a reorganização do projeto original — construído pela equipe de Igor — para separar pacotes por equipe e por ações dos agentes, seguindo um modelo semelhante ao aplicado anteriormente no backoffice ([00:06:24](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.dhlnajxrhqru)) ([00:13:18](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.sxostyhq65nw)).
  - **Alinhamento de Frentes Paralelas e Força-Tarefa em Operações**: Fabricia Doria expressa preocupação com a desconexão entre frentes de trabalho paralelas e a falta de comunicação entre as áreas de produto e suporte, citando um retrabalho recente identificado com a equipe de Maria ([00:08:11](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.kpjh54pvrvu7)). Para sanar essa questão, Fabricia Doria estabelece um experimento de 15 dias e uma força-tarefa onde Gabriel Mocelin e integrantes de suporte atuarão em conjunto com Mateus antes da transição deste para a factory ([00:10:20](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.hcmd7ro7kpjc)). Fabricia Doria solicita a colaboração e os direcionamentos de Aurélio Saraiva para assegurar a governança por meio do Support Tooling, uma engenharia interna de operações voltada à gestão agêntica e criação de plataformas cruzadas. Aurélio Saraiva confirma total disponibilidade para se envolver e apoiar a iniciativa ([00:08:11](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.kpjh54pvrvu7)) ([00:11:27](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.qg7elmjru1op)). Adicionalmente, Fabricia Doria aponta a proliferação de iniciativas paralelas não oficiais ("Grêmios"), tornando essencial o foco intensivo de duas semanas antes da realocação de Mateus ([00:14:22](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.tei347rq4le4)).
  - **Próximos Passos Técnicos, Cronograma e Alinhamento do Projeto Catel**: Aurélio Saraiva compromete-se a baixar o projeto Catel, gerar um relatório com os próximos passos e compartilhá-lo com Gabriel Mocelin para alinhar o entendimento técnico da equipe ([00:16:21](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.j82om5v94ny6)). Gabriel Mocelin planeja agendar uma reunião presencial e trabalhar próximo a Mateus — detentor do principal conhecimento sobre collections — para mapear o cronograma, concluir pendências de componentes antes do prazo de saída fixado para o dia 15, e posteriormente expandir a arquitetura ([00:17:10](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.90vabjufc89g)). Além disso, Fabricia Doria solicita a participação de Will, da área de Infosc, e de Mateus nas discussões de arquitetura para garantir o alinhamento de contexto ([00:15:17](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.6xs23hr11knr)). Fabricia Doria inclui Aurélio Saraiva em um canal de Slack dedicado ao handover para manter a visibilidade, ao passo que Aurélio Saraiva menciona utilizar agentes automatizados próprios para sintetizar as informações desse canal ([00:16:21](https://docs.google.com/document/d/12kBDPtjz-qQp4b_VDXZQ7_O57Ex1Z7EIf7D9PMPYiVM/edit?ouid=108913238464406425154#heading=h.j82om5v94ny6)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=zBRvbYa_oQqYIGkGPFR3DxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 29, 2026

## **Arquitetura ktlo-agents - Transcrição**

### **00:01:52**

  

**Aurelio Saraiva:** E aí, V?

**Evandro Chimatti de Camargo:** Fala aí, meu caro, tudo bom?

**Aurelio Saraiva:** Beleza,

**Evandro Chimatti de Camargo:** zelando pela paz e pelos bons costumes.

**Aurelio Saraiva:** zelando pela paz, cara. Não sei se eu te falei, mas tava fazendo uma migração aqui com o Z Cloud, né? Eh, do projeto de G, né? Que é um monte de microfrontend, né? Unificado, tá?

**Evandro Chimatti de Camargo:** Eh.

**Aurelio Saraiva:** praticamente uma sessão ativa a há quase um mês, né? Eh, quase, cara, tem alguma algumas dezenas de compact aí, né? E acho que dá o quê? Três dias. Eh, é tirando tempo que eu fico parado ali assim fazendo os testes, né? uns três dias de trabalho direto contínuo. Três dias assim, estimativa de custo se fosse executado com IPI, eh, 8.000.

**Evandro Chimatti de Camargo:** Ah, tá barato, pô.

**Aurelio Saraiva:** Tá barato. Você fosse VIP.

**Evandro Chimatti de Camargo:** É para escrever tudo. É,

**Aurelio Saraiva:** Não tô nem escrevendo, tô só unificando.

**Gabriel Mocelin:** Bom dia, boa tarde, Auro.

  
  

### **00:03:08**

  

**Evandro Chimatti de Camargo:** boa.

**Aurelio Saraiva:** E aí, Mocelin?Boa tarde, bom dia, né?

**Gabriel Mocelin:** É meioia e um. Boa tarde. É isso. Ah, boa. Vamos ver se se o se a a Fabrícia pediu para participar também, mas foi até um uma ideia dela, Aurélio. Então, a gente tem tem tido alguma algumas conversas ali para que o time do Supor Tolin e assuma a questão do Catal Agents. Tem algumas ideias já definidas ali. que primeiramente matar o que tem de collections antes de pensar em em expandir e preparar a plataforma para outros outro outros contextos, vamos colocar assim. Eh,

**Aurelio Saraiva:** Uhum.

**Gabriel Mocelin:** mas o Murilo mencionou que você já tinha algum alguma ideia ali, alguns insightes de de como é que a gente pode evoluir ali ou questões de arquitetura e tudo

**Aurelio Saraiva:** Não,

**Gabriel Mocelin:** mais.

**Aurelio Saraiva:** não, não faço ideia, tá?

**Gabriel Mocelin:** Ele tinha mencionado que você você sabia de alguma coisa,

**Aurelio Saraiva:** Porque não não é assim,

**Gabriel Mocelin:** mas talvez então cabe cabe a gente colocar um direcionamento.

  
  

### **00:04:10**

  

**Aurelio Saraiva:** não é, na verdade assim, existe uma ideia, sabe? A ideia a ideia é a seguinte, né? Eh, a gente tem que criar um único uma única aplicação de catelão que não tem uma aplicação de de colégio que chama uma aplicação de sei lá XPTO, aplicação XPTO aí.

**Gabriel Mocelin:** Bonito.

**Aurelio Saraiva:** Ou seja,

**Gabriel Mocelin:** M.

**Aurelio Saraiva:** na verdade eu tenho um monte de micro aplicaçãozinha, cada uma delas com seu slackbot configurado de aplicação, cada uma delas com o seu 1 milhão de configuração duplicadas só para poder fazer a mesma coisa. Tá? Então eu tinha comentado que OK, o mais maduro é o projeto cateló ali, né, agent,

**Gabriel Mocelin:** M.

**Aurelio Saraiva:** né? E aí a ideia é a gente transformar esse projeto num monorrepo, né, de de catele, né, ou seja, eu tenho uma única aplicação, uma única estrutura ali dentro, né, de uma forma que, ah, eu tenho o time novo aqui de B2B, cara, como é que eu como é que eu defino o novo agente lá dentro, né, para fazer todo o processo, já aproveitando toda a comunicação com Gira, Slack e tudo mais, né?

  
  

### **00:05:21**

  

**Aurelio Saraiva:** Eu só me preocupo com o meu agente, ele não me preocupo com a aplicação inteira, né, em fazer todo o setup, tudo. Então era isso assim. Mas assim, não tem nada desenhado com isso aí. Eu tinha falado que eh a única coisa que eu tinha falado é não vamos criar um monte de aplicação pequena,

**Gabriel Mocelin:** Perfeito.

**Aurelio Saraiva:** vamos todo mundo centralizar em um ponto único.

**Gabriel Mocelin:** Também também imagino que um monolito para para sustentar essa frente é mais coeso do que ficar duplicando,

**Aurelio Saraiva:** Sim,

**Gabriel Mocelin:** triplicando,

**Aurelio Saraiva:** sim.

**Gabriel Mocelin:** quadriplicando configurações ali. Eh, então,

**Aurelio Saraiva:** Угуm.

**Gabriel Mocelin:** eh, beleza. Enquanto a isso, eu acho que acho que tá tranquilo. O pessoal mencionou agora até tava um outro papo, mencionou que components também eh deve devem plugar ali nessa mesma plataforma. Eu não tinha nem nem nem muito conhecimento só nos fórunos que o pessoal compartilhou em relação a esse tipo a esse a esse orquestrador de de agência efetivamente. Então eu ainda tô compreendendo aqui como é que ele funciona, mas eu vou qualquer coisa eu vou vou vou te chamando ali, pedindo alguma orientação em relação à arquitetura mesmo.

  
  

### **00:06:24**

  

**Aurelio Saraiva:** Угу.

**Gabriel Mocelin:** Ah,

**Aurelio Saraiva:** É,

**Gabriel Mocelin:** eu acho que era isso.

**Aurelio Saraiva:** e aí eu eh aí eu vou cair de paraqued aqui,

**Gabriel Mocelin:** Como você Eu achei que você tinha mais coisa quando ele falou,

**Aurelio Saraiva:** né,

**Gabriel Mocelin:** sabe?

**Aurelio Saraiva:** não, não, cara, não tem nada não, tá? Eh, eu acho que o ponto é o seguinte, tá? Próximos passos aí, tá? Eu acho que a gente tem que pegar aquele projeto do Telol, né? E ter que separar ele em eh ter que ver a arquitetura dentro dele ali, né? e estruturar ele de uma forma que a gente separe os pacotes por time, né, no caso, os agentes ali, né? Eh, e realmente transforme ele num monorrepo para ser o nosso centralizador de cateliose aí, né? Que assim, seja fácil de alguém ali e criar alguma coisa. Então, acho que a primeira fase aqui é é pegar aquele projeto reestrutura aí, né? Mas aí eu acho que se quiser a gente pode puxar um outro papo aí,

**Fabricia Doria:** O

  
  

### **00:07:16**

  

**Aurelio Saraiva:** né? Eh, só pra gente discutir isso aí, né? Acho que a gente vai seguir a mesma ideia do que do do que a gente já tem internamente aí, né? Mas não é a ideia não é fugir muito,

**Fabricia Doria:** quê?

**Aurelio Saraiva:** tá? Eu acho que uma vez estrutura de sair a gente começa a expandir pros demais.

**Gabriel Mocelin:** Similar com o que a gente fez com backofice.

**Aurelio Saraiva:** Hã,

**Gabriel Mocelin:** Similar com o que a gente fez lá com o backoffice. Separar o manor que separar os pacotes de cada time.

**Aurelio Saraiva:** sim, sim. Que nesse caso seria os agentes, né?

**Gabriel Mocelin:** Uhum.

**Aurelio Saraiva:** As ações é as regras,

**Gabriel Mocelin:** Exato.

**Aurelio Saraiva:** né? Que cada um vai ter que constar é coisa diferente,

**Gabriel Mocelin:** Uhum.

**Aurelio Saraiva:** né?

**Gabriel Mocelin:** Perfeito.

**Aurelio Saraiva:** F.

**Gabriel Mocelin:** Ok.

**Fabricia Doria:** Oi, gente. Desculpa atraso, tá? Tava resolvendo aqui um negócio com a minha mãe. Eh, Aurélio, eu sugeri aqui esse papo contigo, né? E e um dos incentivos que eu tô fazendo também é porque nas últimas conversas que eu tive desde já tinha já tinha tido, mas a semana passada para cá se assentou, eu tô percebendo que a gente tá tendo muita frente de trabalho paralelo e não tá conectando as coisas.

  
  

### **00:08:11**

  

**Fabricia Doria:** Isso, eu tô bem desconfortável, bem preocupada. Eh, e aí pensando no propósito aqui de operações,

**Aurelio Saraiva:** Угуm.

**Fabricia Doria:** operações até início do ano era aquilo que você sabia, era uma área que não tava estruturada, não tinha nenhum nível um, nível dois de atendimento. Acho que a gente demorou um pouquinho no início até organizar esse trabalho de handover, mas a gente fez, esse trabalho foi feito e aí ao mesmo tempo se estruturou essa squad de suport tooling. E Supor Tool é uma engenharia dentro de operações que tem o papel de prover toda essa parte de gestão agêntica, né, criação de plataforma, conectar essas plataformas que são crosscditas e cada vez mais vai ser uma área que vai buscar desenvolver soluções daquilo que é corporativo e conectar isso. Yeah. Isso, né? Porque assim, olhando para uma governança de a pensando no todo, de trabalho para isso, né?

**Aurelio Saraiva:** Угу.

**Fabricia Doria:** Que é como eu trago segurança pra gente, toda enfim aqui com operações, né? E com aqui de support tooling, que é cross, não entro aqui na missão da Ictory aqui do que ela precisa fazer para produto, mas essas coisas precisam se falar.

  
  

### **00:09:24**

  

**Fabricia Doria:** O que eu tenho percebido é que elas não estão se falando. E ontem eu tive um papo, eu e o Rafa, com a Maria e a gente viu que eles estão tendo retrabalho de coisas lá porque a gente não se falou, na realidade a gente nem sabia. Então agora a gente tá buscando chamar as áreas para conectar. Eu acho que o ponto aqui é, a gente fez uma conversa, um papo, eu, Ana Lu, o Ti, o Igor, eh, e o Zanon, e já era um propósito de IOPS ser uma área que criou a squad de suport Tooling para começar cada vez mais trabal trabalhar de uma forma gênica. Então, é isso o que eles falam de AOPS, né? é mais um nome bonito,

**Aurelio Saraiva:** Угуm.

**Fabricia Doria:** mas na prática é ITOs, construir a gente, ter uma operação muito a gente e suport Tuling prover essas plataformas. E aí para nós fazia muito sentido o Supor Tuling assumir isso, né? E já fazer uma antecipação, um aprendizado aqui do que que eu precisaria qualificar o time, né?

  
  

### **00:10:20**

  

**Fabricia Doria:** De de o que que teria de conhecimento que o time não tem. Aí a gente ficou naquela vai ser, não vai? Eu disse: "Gente, deixa a gente fazer um experimento. Deixa eu colocar o Mocelinho, o time ali colado com o Mateus, pra gente aproveitar esses 15 dias até ele ir pra factory e a gente focar aqui para conseguir fazer o handover e finalizar o que tem." Então,

**Aurelio Saraiva:** Угу.

**Fabricia Doria:** a gente vai ter o mocelinha Carla,

**Evandro Chimatti de Camargo:** Aqui.

**Fabricia Doria:** que é de suportul também. Eu pedi pro Evandro participar junto com Rafa para entender nessa construção aqui, dar um apoio caso necessário, mas vai ter duas pessoas do time do Maçã que terminaram uma frente de cató lá que vão ficar temporariamente dentro do suporte tuling.

**Aurelio Saraiva:** Угу.

**Fabricia Doria:** Na prática vai ser uma força tarefa para conseguir olhar para isso nos próximos 15 dias e a gente conseguir já aprender com isso e sair com a plataforma sendo sustentada, evoluída por nós. O que eu pedi aqui pros meninos é, cara, chama um papo com Aurélio, mostra pro Aurélio aqui, vamos contextualizar ele, porque com certeza ele tem inputs e links importantes e a gente precisa fazer mais isso, sabe?

  
  

### **00:11:27**

  

**Fabricia Doria:** Não é que você vai atuar em tudo, mas é que você consegue dar os inputs pra gente poder lincar as coisas e tá indo pro mesmo caminho. Eu acho que essa é a minha maior preocupação, tá? Então,

**Aurelio Saraiva:** Uhum.

**Fabricia Doria:** te dando aqui um pouco de contexto também do que a gente fez, do que a gente combinou e por isso que a gente quer contar com a tua ajuda aqui, né, pontualmente.

**Aurelio Saraiva:** Eh, pontualmente não, né? pode me envolver até o pé a cabeça aí quando eu puder.

**Fabricia Doria:** É, vamos lá. Vamos lá. É, vamos lá.

**Aurelio Saraiva:** Eu vou eu eu eu vou deixar de responder você nos leg porque eu tô tô com um monte de coisa, mas tá tudo bem. Importante a gente entregar as iniciativas.

**Fabricia Doria:** Aurélio, olha só, com todo o respeito, tá? Você tem 52 agentes que fazem todo o trabalho para você. Eu sei muito bem que você pega cerveja ao longo do dia, que você bebe, que você toma sorvete enquanto os agentes trabalham.

  
  

### **00:12:17**

  

**Fabricia Doria:** Cara, uma horinha de trabalho interagindo aqui na reunião não mata ninguém,

**Aurelio Saraiva:** É, não, não é nada. Não é nada, não é nada.

**Fabricia Doria:** tá? E assim, responder as minhas mensagens deveria ser prioridade na tua vida. Brincadeira parte, tá? Mas tomar um aperol, o Aurélio não é de aperol. Ele é mais rústico.

**Aurelio Saraiva:** mais rosto para você.

**Fabricia Doria:** Ele é mais

**Aurelio Saraiva:** Eh, vamos lá. O que eu tava falando aqui com Mocelin,tá? É assim, tem o serviço ali do que aí gente, que eu acho que é o primeiro que talvez o suporte Tooling deve assumir aí, né? Eh, e aí é, eu comentei assim, eu não eu não tenho nada estruturado para esse serviço aí, tá? A única coisa que eu tinha como como definição, né, e eu já tinha comunicado isso para muita gente, era que, cara, não dá para cada um fazer o seu agente de carteló espalhado pela Credit, acho que cada um, ou seja, eu tenho um monte de integrações adicionais o SLEC, né?

  
  

### **00:13:18**

  

**Aurelio Saraiva:** Eu tenho um monte de configurações de tudo configurado e assim pra gente perder o controle desse negócio é é é fácil, né? Então eu tinha falado, ó, precisamos pelo menos ter uma estrutura centralizada que é algum monorrepo, né? Que centralize todos os agentes de Catelhó, uma plataforma que seja fácil, que alguém time vai ali, ele se preocupe em criar um agente dentro da da do serviço e não em criar uma infraestrutura inteira, né? Então, é isso que eu tinha comentado aqui com o Mocelin.Então, eh, não tinha, não tenho nada com relação a isso. E aí a primeira primeiro passo aqui, pelo menos pra gente ir olhando para essa parte de Cateló, né, é a gente organizar esse projeto para suportar entrada de vários novos agentes, né? Hoje ele foi feito lá pelo time do Igor, né? Eh, e agora a gente precisa organizar ele paraa escala pro restante da empresa, né? ao mesmo tempo que a gente tá segurando o lançamento de novos projetos de catelor, né? Ou seja, de certa forma a gente tem que andar um pouquinho rápido aí, né?

  
  

### **00:14:22**

  

**Aurelio Saraiva:** Senão, eh, vai surgir alguns grêmios aí, né?

**Fabricia Doria:** É, e Grêmio está insuportável já, tá? Porque você olha para todo lado, eles estão se multiplicando aí. Eh, mas a gente vai conseguir. Eu tô eu tô de formiguinha ali falando com as pessoas e pedindo apoio para isso. Eh, agora eu acho que é por isso que a gente focou duas semanas a gente tem que baixar a cabeça e buscar fazer esse negócio acontecer, sabe?

**Aurelio Saraiva:** Uhum.

**Fabricia Doria:** Aproveitar antes do Mateus ir para para factory ali. M.

**Aurelio Saraiva:** Não, com certeza. É, então aí eu acho que a gente pode trocar mais ideias. Mocelin,não sei se tem mais alguma pessoa do time técnico também que queira, a gente troca uma ideia ali pra gente discutir tecnicamente arquitetura de de como vai funcionar esse projeto, né? Eh, eu acho que também a gente pode aproveitar que na semana que vem tem o IPER também, a gente pode discutir mais algumas coisas também no IPERS, tá?

**Fabricia Doria:** Acho ótimo.

**Aurelio Saraiva:** Eh, para falar para falar disso aí, né?

  
  

### **00:15:17**

  

**Aurelio Saraiva:** E aí eu acho que a gente tenta definir algumas coisas e já colocar os agentes para trabalhar no na plataforma de agente falta para trabalhar com eles mesmo.

**Gabriel Mocelin:** Boa. Perfeito.

**Fabricia Doria:** É,

**Gabriel Mocelin:** Ar

**Fabricia Doria:** Mocelinho, duas coisas aqui, tá? Que eu acho essenciais. Primeiro coloca a Carla, o Evandro, óbvio, Rafa Léo e os dois meninos ali junto com o Mateus e vocês. Mas quando vocês estiverem falando de arquitetura aqui, eu pediria para talvez o Will ali de Infosc e o Mateus estarem juntos para eles entenderem esse contexto e ver o que que tem de link ali, tá? É só pra gente já não começar, pelo menos assim eles entenderem da onde tá, como é que a plataforma e tal e aí depois, né, e nós vamos seguir, mas é só para eles entenderem, ver se tem algum ponto ali, tá bom?

**Gabriel Mocelin:** Combinado.

**Fabricia Doria:** Beleza,

**Gabriel Mocelin:** Pode deixar.

**Fabricia Doria:** beleza. Tá bom. E Aurélio, na prática agora é combinar aqui os próximos aqui momentos, né? E aí, claro, vamos ter que agendar coisas mais rapidamente aqui, né?

  
  

### **00:16:21**

  

**Fabricia Doria:** Mas aí a gente conta contigo mesmo, porque esse investimento de tempo agora vai ajudar para caramba para organizar já nascer certo,

**Aurelio Saraiva:** Não, com certeza.

**Fabricia Doria:** entendeu?

**Aurelio Saraiva:** Eu vou eu vou fazer o seguinte, tá? Então, Mocelin,eu vou eu vou baixar o pro o projeto aqui do Catelor, tá? E eu vou eu vou gerar vou gerar um relatório ali assim de próximo espaço a partir dele. Eu compartilho contigo, né? Eh, pelo menos pra gente começar a equalizar a conversa, né? E e tá todo mundo uma página aí dá para compartilhar com o restante do time, né?

**Gabriel Mocelin:** Uhum.

**Aurelio Saraiva:** A gente faz um próximo papo já com as pessoas já com um pouco mais contextualizada, né? O que que vai precisar ser feito? E aí dali a gente discute em cima do documento,

**Gabriel Mocelin:** Boa,

**Aurelio Saraiva:** né, que ele vai gerar.

**Gabriel Mocelin:** boa. Eu vou marcar no no no in person. Acho que boa parte do pessoal vai dar eh nesses próximos momentos agora, eh, provavelmente o pessoal ali, o Mateus,

  
  

### **00:17:10**

  

**Aurelio Saraiva:** Угу.

**Gabriel Mocelin:** que é quem tem mais conhecimento ali do lado de de collections, vai me passar o contexto um pouco mais no detalhe, né? Eu também já tô com com o projeto, tô rodando ele localmente aqui, mas eh entender um pouquinho mais qual que é o roadmap que eles têm, que que que eles já tinham planejado, né? Eh, para expandir e também auxiliar ele ali para matar o que tem de components, que é o combinado que eles fizeram lá com a analu e tudo mais. Eh, então isso precisa matar até a saída dele, que é dia 15. Eh, mas não vou trabalhar com o diaquis, vamos matar isso aí antes. Eh, então tentar auxiliar e daí sim eu acho que a gente parte para essa questão de e a de expandir a arquitetura para outras frentes. Acho que matar o que tem, deixar rodando e depois a gente expande. Acho que é um um uma ideia, né, em relação a isso.

**Aurelio Saraiva:** Pode ser combinado então. Угу.

**Gabriel Mocelin:** Fechou?

**Fabricia Doria:** Eh,

**Gabriel Mocelin:** Aí,

**Fabricia Doria:** Aurélio,

**Gabriel Mocelin:** e daí você também tem tempo.

**Fabricia Doria:** eu te adicionei, Aurélio, eu te adicionei ali num canal que a a gente criou, eu sei que tem 18.000 canais, eu também odeio, tá? Mas eu te adicionei no canal ali do Randover, porque pelo menos você consegue, né, acompanhar, se quer puxa um resumo, consegue entender ali o que que o pessoal tá falando para não ficar descolado também, tá? Acho que pecar pelo excesso de comunicação do que menos, né? Aí garante que alguma coisa a gente consegue linkar, tá bom?

**Aurelio Saraiva:** Não, tranquilo. Eu tenho uns agentes aí trabalhando para mim nessa parte também aí. Sintetiza informações do que tá rolando para mim também.

**Fabricia Doria:** Tá tranquilo nesse aspecto, né? Tá bom, tá bom. Aurélio, você fica 5co minutinhos. Eu quero falar outra coisa com você.

**Aurelio Saraiva:** Sim.

**Evandro Chimatti de Camargo:** Ча.

**Aurelio Saraiva:** Uhum. M.

**Gabriel Mocelin:** C.

  
  

### **A transcrição foi encerrada após 00:18:49**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
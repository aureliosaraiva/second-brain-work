# **ð Observações**  

 ago. 18, 2026

## **Agente autonomo**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Agente autonomo](https://calendar.google.com/calendar/event?eid=N3Npc2dobTl0aGEwNzlndTMydjYwbmEzaGogbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?usp=drive_web&tab=t.2n3a5u6yn4ee) 

  
  

### **Resumo**

Reunião abordou arquitetura do agente autônomo, limites operacionais atuais e expansão futura para segurança e design.  
  
**Arquitetura do agente autônomo**  
O sistema utiliza infraestrutura do GitHub Actions e Amazon Web Services Bedrock para orquestrar agentes especializados. A revisão humana permanece obrigatória para aprovação final de correções por restrições de segurança.  
  
**Estratégia e limites operacionais**  
O foco prioriza a criação de testes automatizados para reduzir riscos operacionais. O sistema impõe limite de 3 Pull Requests abertos por repositório para manter o controle do fluxo.  
  
**Expansão e visão estratégica**  
Decidiu-se manter o foco no refinamento do fluxo atual em vez da criação de novas funcionalidades complexas. Integrações futuras incluirão ferramentas de segurança e análise de erros em tempo real.

  
  

### **Próximas etapas**

  - \[Igor\] Abrir issues: Identificar problemas de segurança e criar issues com a etiqueta correta nos repositorios para que o agente autonomo possa processar as correcoes.
  - \[Igor\] Apresentar projeto: Exibir o funcionamento e o tema do agente nas apresentacoes da reuniao de mercado do Catelol e na sessao de desenvolvimento com IA nesta sexta feira.
  - \[O grupo\] Finalizar piloto: Concluir o teste de ponta a ponta da orquestracao com telas novas e migracao de design system para avaliar a expansao para todos os times.

  
  

### **Detalhes**

  - **Introdução e Contexto do Agente Autônomo**: Aurelio Saraiva e Marcos Masuchi iniciam a reunião discutindo o agente autônomo desenvolvido por Aurelio, que tem demonstrado resultados promissores na resolução de problemas técnicos. Marcos demonstra interesse em aplicar essa mesma tecnologia em outros casos de uso para a captura de problemas enfrentados por clientes ([00:02:12](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.hamy96yyxjx)).
  - **Infraestrutura Técnica do Agente**: Aurelio explica que o agente opera inteiramente na infraestrutura do GitHub Actions, não rodando localmente na máquina do desenvolvedor. A solução utiliza o AWS Bedrock com modelos como o GLM, da Zhipu, visando custo-benefício em comparação aos modelos da Claude ([00:03:03](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.s8h9ycaz0ao9)) ([00:14:36](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.qnic188gio84)). O sistema utiliza processos agendados que disparam a cada duas horas, onde um agente orquestrador coordena outros agentes menores em máquinas isoladas ([00:03:03](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.s8h9ycaz0ao9)) ([00:05:04](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.8umqdwy564q8)).
  - **Fluxo de Trabalho e Orquestração**: O fluxo consiste em vários agentes especializados: um agente de Discovery, que analisa o código e identifica falhas; um agente de Refinamento, que cria o plano de execução; e um agente de Desenvolvimento, que efetua as correções e abre Pull Requests (PRs) ([00:05:58](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.zb6hfcvzgsjj)). Embora exista um revisor automático, o merge final dos PRs exige obrigatoriamente a intervenção humana devido a restrições de segurança na configuração da conta do GitHub ([00:06:59](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.hgjdz2cdyg4g)).
  - **Estratégia de Priorização e Foco em Testes**: O agente foca majoritariamente na criação de testes automatizados e no aumento da cobertura de código, pois esses PRs possuem menor risco e facilitam a revisão e aprovação ([00:07:55](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.bbhen6p16c7f)). Aurelio esclarece que problemas mais complexos de segurança ou correções em aplicações de nível crítico (tier 1) exigem maior cautela, demandando acompanhamento humano constante no Datadog após a implementação ([00:10:04](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.g3v2xspjycka)).
  - **Limitações Operacionais e Volume de Trabalho**: Para evitar sobrecarga, o sistema impõe um limite máximo de três PRs abertos por repositório. Como não há merge automático, o trabalho do agente depende da disponibilidade da equipe humana durante o horário comercial para realizar os merges, garantindo que o slot de desenvolvimento seja ocupado de forma controlada ([00:12:05](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.retpwnbddlf9)) ([00:13:32](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.yongzfp4fs89)).
  - **Integrações Futuras e Expansão do Backlog**: Aurelio planeja expandir a funcionalidade integrando a ferramenta de segurança Semgrep para gerar backlog automaticamente a partir de falhas de segurança detectadas. Além disso, há o plano de conectar o sistema ao Datadog para que, ao ocorrer um erro em produção, o agente crie uma issue e inicie a investigação e resolução do problema em tempo quase real ([00:15:23](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.hvnhffq2198p)).
  - **Limitações na Implementação de Funcionalidades**: O agente ainda não é eficaz na criação de novas funcionalidades (features), pois essas tarefas costumam envolver múltiplos repositórios e alta complexidade, superando a capacidade atual de resolução isolada. O foco atual permanece no refinamento do fluxo existente antes de expandir para tarefas que exijam coordenação complexa entre diferentes aplicações ([00:17:38](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.s74bblrzgl52)) ([00:25:31](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.yfejyiob5eba)).
  - **Atualização do Projeto de Orquestração de Design**: Marcos compartilha o progresso de um piloto de orquestração que utiliza IA para gerar documentos de design e realizar migrações de sistemas de design antigos para novos ([00:18:45](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.3el3en3x1wyh)). O objetivo é validar o processo e, se bem-sucedido, expandir a solução para todos os times, possivelmente utilizando um starter kit ([00:19:42](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.x5152ck7k8uc)).
  - **Visão sobre Agentes Autônomos e Papel dos Desenvolvedores**: Aurelio e Marcos concordam que os agentes não visam substituir os desenvolvedores, mas sim reduzir drasticamente a carga operacional (toil) e o tempo gasto com suporte ([00:20:28](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.vv5qvdsupl0s)). Com os agentes tratando de manutenções e segurança, os desenvolvedores ganham espaço para focar em entregas de maior valor e inovações ([00:21:25](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.daxajzs0ao6m)).
  - **Divulgação dos Resultados**: Aurelio confirma que os resultados e a estratégia do projeto serão apresentados por Igor na reunião de resultados (MR) de Cataló e na frente de IA Development ([00:21:25](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.daxajzs0ao6m)).
  - **Fatores de Sucesso e Autonomia**: Aurelio reflete que o sucesso do projeto foi impulsionado pela sua autonomia e amplo acesso aos sistemas da empresa, observando que outros desenvolvedores podem enfrentar mais obstáculos devido a restrições de permissões e burocracia organizacional ([00:22:26](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.ehkx1mglvetc)).
  - **Próximos Passos e Colaboração**: Marcos e Aurelio discutem a importância de integrar esses aprendizados com o time de Cataló, evitando redundância de esforços. A conversa termina com o consenso de que o framework de agentes autônomos tem grande potencial para evoluir e resolver problemas de design e segurança de forma contínua ([00:23:49](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.4r61jaqrtbm)) ([00:26:13](https://docs.google.com/document/d/1t8Kx-ew1zdaKHfDQ7I84Y7sOicJCg5l4hI5vdZaNhj0/edit?ouid=108913238464406425154#heading=h.gj67m7ksmw0o)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=uR8EN8kSHjGsvs5PysHMDxIPOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 18, 2026

## **Agente autonomo - Transcrição**

### **00:02:12**

  

**Aurelio Saraiva:** E aí, Masuchi,

**Marcos Masuchi:** Como tá?

**Aurelio Saraiva:** tudo bom?

**Marcos Masuchi:** Beleza.

**Aurelio Saraiva:** E aí, tudo bom?

**Marcos Masuchi:** Beleza, cara. Obrigado aí pelo teu tempo aí, pô. Bem legal, hein, cara? Aquele agente que você montou, hein?

**Aurelio Saraiva:** É, cara,

**Marcos Masuchi:** Tava olhando os resultados lá.

**Aurelio Saraiva:** tô tô tentando ajustar ele ainda

**Marcos Masuchi:** Muito bacana, cara. Parabéns aí.

**Aurelio Saraiva:** para ser mais assertivo ainda, né? Ainda tô fazendo um monte de ajuste ainda no no fluxo ali ainda, né? Porque tem vários probleminhas ainda, né? Ainda não tá azeitado, mas já mostra,

**Marcos Masuchi:** Não tá 100%.

**Aurelio Saraiva:** já mostra sempre bastante promissor já.

**Marcos Masuchi:** Nossa, muito legal, cara. Tava tava consumindo ali as informações que você mandou. Cara, eu queria te ouvir como que você montou, porque eu queria eu queria eu tô eu tô refletindo sobre a aplicação em outros casos de uso. caso de produto para capturar problema de cliente,

**Aurelio Saraiva:** Uhum.

  
  

### **00:03:03**

  

**Marcos Masuchi:** esse tipo de coisa. Você, se você puder só passar um pouco o que que você usou, cara, de ferramenta, passar um pouco tua experiência

**Aurelio Saraiva:** Tá legal. Eh,

**Marcos Masuchi:** aí.

**Aurelio Saraiva:** cara, basicamente eu montei eu montei uma infraestrutura inteira, tá, para para funcionar, tá? Então, assim, não é uma solução que funciona no Cloud Desktop, tá? Eh, tipo, eu uso tanto é que os modelos que eu tô usando, né, nem é do Clouch, né? Eu tô usando o GLM, né, da própria Zi, né, eh, via bedrock, né, direto da da WS, né? Então lá eu tenho uma uma gama em massa porque até mais barato, né? Porque o usar aspage da usar os modelos do cloud é muito caro, né, para esse tipo de coisa, né? Então eu montei toda uma infraestrutura. Basicamente ele roda em cima do workflow do GitHub Action, tá? Então própria o próprio GitHub tem uma infraestrutura de máquinas e estruturas ali assim, né? que permite com que eu rode rode diversa diversos processos, né? Eh, em máquinas isoladas e em repositórios diferentes,

  
  

### **00:04:16**

  

**Marcos Masuchi:** Mas você usa,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** se você usa o GitHub action É isso.

**Aurelio Saraiva:** Isso. Eu uso o Git Hactor para como máquina para rodar o eh rodar o agente, tá? Então ele sobe uma máquina instantaneamente e depois ele mata assim que termina o processo, tá? é o que já funciona hoje. Eh, é assim que a gente roda nossos testes, né, hoje nas aplicações. Eh, roda teste, validação, deploy, né? A mesma infraestrutura que a gente usa, né? E eu criei uma que é para rodar a gente, né? Basicamente é assim que a maioria das pessoas estão usando hoje no mercado, né? Eh, usando a gente diretamente no git, né?

**Marcos Masuchi:** E ele ele roda tipo na tua máquina ou ele é na nuvem ou ele roda em cloud na tua máquina

**Aurelio Saraiva:** Não, ele roda na minha máquina. Eu posso desligar minha máquina,

**Marcos Masuchi:** local.

**Aurelio Saraiva:** ele tem roda 100%.

**Marcos Masuchi:** Você desliga ele você desliga.

**Aurelio Saraiva:** Claro,

**Marcos Masuchi:** Que que ele faz?

  
  

### **00:05:04**

  

**Marcos Masuchi:** Ele vai ele vai para

**Aurelio Saraiva:** não é assim,

**Marcos Masuchi:** cloud

**Aurelio Saraiva:** ele não tem nada rodando na minha máquina, tá? Tá tudo rodando diretamente no GitHub, na infraestrutura do GitHub.

**Marcos Masuchi:** na infra do GitHub.

**Aurelio Saraiva:** Sim. E aí lá eu tenho um processo lá que é tem uma Macron, né, um agendamento que roda a cada,

**Marcos Masuchi:** Entendi.

**Aurelio Saraiva:** se eu não me engano, a cada 2 horas, tá? E aí esse, digamos assim, esse orquestrador, né, que roda ali, né, ele faz várias várias ações, né? Ele verifica qual que é o tamanho do backlog, qual que é quanto quantos perr estão em andamento ao mesmo tempo, né? Qual que é o limite máximo de de PR que eu vou abrir por dia,

**Marcos Masuchi:** Угу.

**Aurelio Saraiva:** né? Então tem uma série de limitações ali, né? Ele funciona como se fosse um uma liderança técnica, né, do de vários outros agentes, né? Então eu tenho um agente que é um orquestrador, né?

**Marcos Masuchi:** Legal.

**Aurelio Saraiva:** E ele verifica,

**Marcos Masuchi:** M.

  
  

### **00:05:58**

  

**Aurelio Saraiva:** olha, ele verifica assim, olha, o backlog tá vazio, tá? O que que ele faz? Então, ele delega, olha, eh,

**Marcos Masuchi:** Hum.

**Aurelio Saraiva:** agente de discovery, né?

**Marcos Masuchi:** Legal.

**Aurelio Saraiva:** Vai lá, entra no repositório, né? Analise o código e verifique problemas de segurança que você identifica, verifica melhoria de testes, melhorias no código, né? Eh, e ele vai abrindo issos, né? Para cada achado, né? que ele, cada item ele vai abrindo uma ISO e vai cadastrando no próprio GitHub, né? Eh, como isso mesmo. Aí um outro agente, né? É um agente especializado em refinamento, pega essas risco que ele encontrou, analisa, ela, analisa, contra o código e traça uma estratégia de execução até o final para poder criar um plano de execução, tá? E aí ele pega esse plano também, escreve no GitHub e fica a salva lá no GitHub,

**Marcos Masuchi:** Га.

**Aurelio Saraiva:** né? Eh, e aí um outro agente, né? Eu tenho eu tenho vários agentes aqui, tá?

  
  

### **00:06:59**

  

**Aurelio Saraiva:** São vários pedacinhos. Um outro agente que é o o desenvolvedor mesmo, de fato. Aí sim, ele pega uma iso que já foi refinada, né? E começa a alterar o código, validar teste, garantir que tudo tá OK e no final ele abre um PR, né? Ele abre um PR pronto, pronto para ser revisado, tá? Eh, uma vez que abre o PR revisado, né? Outra gente eh revisa o PR, né, faz apontamentos, né, e eu tenho um fluxo, uma I loop ali que fica indo e voltando, né, tipo um agente de revisor aponta algum algum problema, um outro agente aplica a solução, né, até resolver ali o problema, né, e finaliza o PR,

**Marcos Masuchi:** Uhum.

**Aurelio Saraiva:** tá? Eh, não é emergeado automaticamente, tá?

**Marcos Masuchi:** Mas o PR já é revisado automaticamente,

**Aurelio Saraiva:** Ainda o PR já é revisado automaticamente,

**Marcos Masuchi:** certo?

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Mas o ainda passa por por humano.

**Aurelio Saraiva:** Só que aí é é só que ainda precisa de um review humano por porque a gente tem limitações de configurações na nossa nosso GitHub Action,

  
  

### **00:07:55**

  

**Marcos Masuchi:** No.

**Aurelio Saraiva:** na nossa conta do GitHub, né, que impede, né, que a MIA consiga fazer merge automaticamente de um PR, tá? Eh, por questão de segurança, tá? Então a gente tem bloqueios aí com relação a isso. Então ainda precisa no final, né, eu ali como revisor ou outra pessoa, né, vai ali, verifica o PR, a a prova e e em merger o PR automaticamente,

**Marcos Masuchi:** Legal, cara.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** E eu fiquei curioso por que que ele 90% é teste, a maior parte é teste,

**Aurelio Saraiva:** Teste. Como assim?

**Marcos Masuchi:** porque você colocou lá que eu vi,

**Aurelio Saraiva:** do

**Marcos Masuchi:** eu vi nas métricas que a maior parte do que esse agente tá fazendo é teste, não é bug. Você tem lá, né,

**Aurelio Saraiva:** é é isso é aquele eh isso

**Marcos Masuchi:** bug teste. C.

**Aurelio Saraiva:** depende de uma questão de priorização que eu tô fazendo aqui, tá? Então, eh eh eu acabo, eu tô priorizando algumas coisas que são mais fáceis, né, de de o agente aprender, conseguir trabalhar, né, para testar o workflow, de uma forma que eu consiga fazer o deploy dessas aplicações mais rápido, sem grandes riscos, né?

  
  

### **00:09:13**

  

**Aurelio Saraiva:** Então, eu tô evoluindo o risco dessa aplicação. Então, quando eu tem bastante teste ali, é, eu olho alguma parte da minha aplicação que não tem teste automatizado, né?

**Marcos Masuchi:** Mm.

**Aurelio Saraiva:** E o agente ele aumenta a cobertura de teste da aplicação, né? ele aumenta a de uma de uma aplicação que tá

**Marcos Masuchi:** de uma de uma aplicação que já tá rodando, né? Você foi no repositório de alguma coisa tá rodando, aí você fala: "Ah, eu quero eu quero medir a cobertura de teste dessa aplicação".

**Aurelio Saraiva:** rodando.

**Marcos Masuchi:** Então, de repente você tem ali, sei lá, uma parte do código que você não tem como testar e você tá construindo teste automático para

**Aurelio Saraiva:** Isso,

**Marcos Masuchi:** isso.

**Aurelio Saraiva:** ele tá criando o teste automático ali, tá? Então assim, esse tipo de esse tipo de PR,

**Marcos Masuchi:** Legal.

**Aurelio Saraiva:** eles são muito mais fáceis de da gente revisar e aprovar e mandar pra produção no rápido. Ah, alguns fixos de segurança, né,

**Marcos Masuchi:** Угу.

**Aurelio Saraiva:** eh são fáceis, né, a gente revisa e manda, manda manda uma produção, só que outros acabam que eh precisa de um pouco mais de cuidado.

  
  

### **00:10:04**

  

**Aurelio Saraiva:** Por exemplo, eu não posso deixar revisar e fazer outra coisa, eu tenho que fazer o merge e acompanhar a produção. Então aumenta o risco e acaba que esses perr alguns perr de segurança, né, eles são um pouco mais arriscado, então por isso que acabo sendo desperiorizado para fazer o mergem deles, né? Tipo,

**Marcos Masuchi:** No mundo humano.

**Aurelio Saraiva:** a gente a gente tá priorizando a Oi.

**Marcos Masuchi:** Mundo humano. É isso no mundo humano.

**Aurelio Saraiva:** Não mando, mando, né? Eh, então a gente tá priorizando eh os review aqui,

**Marcos Masuchi:** Entendi.

**Aurelio Saraiva:** né, de PRs que estão de baixo baixo risco nesse momento,

**Marcos Masuchi:** Que é o tier 3,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** né? O Daniel tava

**Aurelio Saraiva:** É, não, não só não só tier 3, tá? A gente tá fazendo médio de coisas em person,

**Marcos Masuchi:** Так.

**Aurelio Saraiva:** em low application, que são tier um, tá? E que são altíssimo, tá? Então, a gente tá fazendo bastante per com esse tipo de de aplicação, tá? Eh, só que para eu fazer um mer, por exemplo, de person, né, eu tenho que parar e acompanhar o datadog para garantir que não eh que não quebrou nada em produção, né?

  
  

### **00:11:07**

  

**Aurelio Saraiva:** Então acaba consumindo o tempo do dev nesse momento.

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Por isso que a gente acaba priorizando um pouquinho mais o os os peres de baixo risco, né, que eu consigo mergear e fazer outra coisa, né?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Então por isso que tem bastante testes ali no processo, né? Então a gente tá ajeitando ainda o fluxo, né? Eh, para aumentar a taxa de segurança, né, que a gente tem de confiabilidade, né? E à medida que a gente vai assumindo, pegando perr mais complexos para para mergear, né?

**Marcos Masuchi:** E cara, eu eu li ali, mas eu faz que eu não li com calma a tua troca com maçan e por que que ele não ele concentra em em hora horário comercial?

**Aurelio Saraiva:** Eh, porque é o seguinte, eh, como a gente não tem merge automático do do agente, tá? O agente ele só consegue eh a gente só consegue fazer o merge do fazer o

**Marcos Masuchi:** Quando tem uma pessoa Yeah. pessoa

**Aurelio Saraiva:** deploy assim de uma pessoa e aí essa pessoa depende do horário comercial. Então chega 8,

**Marcos Masuchi:** olhando.

**Aurelio Saraiva:** 9 da manhã, né?

  
  

### **00:12:05**

  

**Aurelio Saraiva:** Chega o dev, olha ali, olha, tem uns PR do agente aqui para eu dar uma revisada. Ele vai dar, ele revisa, tá? Aí o que acontece? Eh, o limite é sempre três PRs aberto,

**Marcos Masuchi:** Aí ele para.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Entendi. Ele abriu três ferr,

**Aurelio Saraiva:** Ele ele abriu três PR.

**Marcos Masuchi:** ele para.

**Aurelio Saraiva:** Por quê?

**Marcos Masuchi:** Aí quando aí quando o dev aprovou as três,

**Aurelio Saraiva:** Porque senão ele vai sim,

**Marcos Masuchi:** ele ele zerou o backlog dele, ele volta a trabalhar. Aí ele vai mais

**Aurelio Saraiva:** só que aí só que ele começa eh só que como deve ele ele só vai revisar no de manhã,

**Marcos Masuchi:** três.

**Aurelio Saraiva:** né, e vai fazer o méro de manhã, significa que eu vou liberar o slot que eu tenho de desenvolvimento só pela manhã.

**Marcos Masuchi:** Isso sim,

**Aurelio Saraiva:** Então ele vai puxar uma tarefa nova para executar durante o horário comercial.

**Marcos Masuchi:** sim. Aí ele. Exato, cara. p\*\*\*, que legal.

**Aurelio Saraiva:** Aí por isso que tá meio um pouco parecido, né?

  
  

### **00:12:44**

  

**Marcos Masuchi:** É, ele tá esperando o humano aprovar e quando ele aprova,

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** a não ser que você coloca, você não vai fazer isso, mas se fosse limite infinito, que você colocasse de PR infinitos, ele ia ficar trabalhando sem parar, né?

**Aurelio Saraiva:** ele ia ficar trabalhando sem parar. Sim.

**Marcos Masuchi:** Só que aí você ia criar um

**Aurelio Saraiva:** A, eu já eu já tive eu já tive cenários eh não não nesses cenários assim, tá? Mas, por exemplo, eu já tinha já tinha feito um teste com IP de 10 pergs,

**Marcos Masuchi:** backog.

**Aurelio Saraiva:** né, abertos simultaneamente. O problema é que eh como a gente não tem um processo de merge automático ainda, é meio eh arriscado, porque assim, eu tenho 10 repositórios que eu tô testando o projeto, tá? Eh, cada repositório abre 10 per no final do dia,

**Marcos Masuchi:** Você tem 100.

**Aurelio Saraiva:** a cada dia eu tenho 100 per,

**Marcos Masuchi:** BR é

**Aurelio Saraiva:** né? Todo dia, todo dia eu teria 100 PR para revisar,

**Marcos Masuchi:** sim.

  
  

### **00:13:32**

  

**Aurelio Saraiva:** ou seja, o volume é muito alto, né? E eh o time ficaria só revisando per, tá? Então o preço que a gente tem um slot menor, né, que a gente tá validando o fluxo, aumentando a confiança para poder garantir que a gente consiga eh automatizar o máximo possível, né, nesse momento, assim, agora eu tô eh eu tô garantindo que o code review tá sendo eh funcionando muito bem. né? De uma forma que se o se a IA que faz a revisão aprovou, eu só dou um OK lá e eu não preciso nem revisar o PR. Eu só basicamente eu só aperto o botão, né? Eu confio que a IA revisou todo, né? Então eu tô nesse nível aqui, né? De tentar reduzir o máximo do trabalho do dev, né? De só apertar o botão, eh, confiar que a IA já fez o trabalho dela, né?

**Marcos Masuchi:** Al, pô, tá muito legal, cara. E a infra que você tá usando é Git Hubby Action e você tá usando Z da WS. É a conexão que você faz com LLM,

**Aurelio Saraiva:** Eh, não, eu faço o, eu uso badrock,

  
  

### **00:14:36**

  

**Marcos Masuchi:** bad rock mesmo.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** E aí você p que que é G?

**Aurelio Saraiva:** E aí eu aí eu uso o modelo aqui é badrock, né? Eu tenho certo acesso a diversos modelos do mercado, né?

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** E aí lá eu tô fazendo teste,

**Marcos Masuchi:** já é meu modelo.

**Aurelio Saraiva:** eu tô usando GLM,

**Marcos Masuchi:** Ja.

**Aurelio Saraiva:** né? Que é o das da das Ai, né? Posso usar cloud, outros também é assim, né? Mas é, cada um tem preço diferente, né? E os preços são muito variados, né? Então, nesse momento, é, eh, eu tenho o modelo da da GLM, né, que é são modelos que equiparam ao Ops, né, são muito próximo do Opus, né, com 10 vezes mais barato que o que o ópulos, né,

**Marcos Masuchi:** Caramba, que que é chinesa essa

**Aurelio Saraiva:** então eh sim,

**Marcos Masuchi:** GLM?

**Aurelio Saraiva:** chinesa, op, tem mais barra openar barra chinesa,

**Marcos Masuchi:** Ver aqui. Zai. Z,

  
  

### **00:15:23**

  

**Aurelio Saraiva:** é,

**Marcos Masuchi:** boa.

**Aurelio Saraiva:** entendeu? Então eu tô tô fazendo os testes com ele.

**Marcos Masuchi:** Legal, cara.

**Aurelio Saraiva:** E aí é eh aí assim ainda tem mais alguma algumas evoluções que eu vou fazer do tipo assim, no momento eu tô analisando só o código fonte, né, da aplicação para gerar backlog, né, pro agente resolver, mas a ideia é evoluir para dois itens ainda, né, de geração de backlog. Um deles é o analisar a o sem grap, tá? que é a ferramenta de segurança do time do Infosc, que ele tem rastreando todos os problemas de segurança das aplicações. E aí usar essa ferramenta como eh para criar backlog, ou seja, para cada item apontado por segurança, né,

**Marcos Masuchi:** Eu

**Aurelio Saraiva:** eu gero item de backlog para resolver automaticamente, tá? Eh, o outro ponto que eu quero é me conectar ao data doog, né? Então, toda vez que ocorreu um erro em produção,

**Marcos Masuchi:** já pega isso.

**Aurelio Saraiva:** né? Eh, ocorreu um erro em produção, eu pego isso, abro uma uma ISO, né? E o agente já começa a investigar como é que ele resolva esse problema já quase que em real time, ou seja, rolou um problema, né?

  
  

### **00:16:39**

  

**Aurelio Saraiva:** Tipo, eh, algumas horas depois já tem um PR com uma solução para aquele problema,

**Marcos Masuchi:** Que legal,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** Aí tem várias várias formas de de gerar backlog aí, tá? Eh, eu tive uma conversa com com o Igor, né, lá para questão do cateló, eu falei para ele, cara, a gente dá para dá pra gente usar tudo que vocês quiserem aqui para fazer o cató, tá? Eh, se vocês gerarem um ticket aí, né, eh, tipo de suporte e você sabe qual qual que é a aplicação, qual que é o repositório, eh, você só precisa só abrir uma ISO no repositório, marcar uma label X e o agente vai trabalhar sozinho, né? Então, daria para daria para resolver já,

**Marcos Masuchi:** Caraca,

**Aurelio Saraiva:** tá? Então, dá para ter vários backlogs aqui, né, externo de como é que que chega chega pro pro agente,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** tá? Eh, o que que o agente não faz, tá? E ele não tá preparado ainda, tá? E vai demorar um pouco pra gente preparar.

  
  

### **00:17:38**

  

**Aurelio Saraiva:** Ele não é bom pra gente fazer features ainda, tá? Eu ainda não consigo, né? Não, não é que eu não consigo, a qualidade a qualidade do trabalho dele ainda é ruim, tá? para pegar alguma coisa no backlog do time, tipo, ah, crie um botão na tela XPTO para gerar o relatório Y, sabe? Eh, isso ainda eh isso tá isso seria bem ruim ainda de aplicar aqui, né? Por quê? Porque muitas vezes envolve múltiplos repositórios, são múltiplas aplicações, né? Tem muita coisa envolvida, né? Quando eu sei que o scopo é muito delimitado numa única aplicação, né? Eh, eu consigo executar. Agora, se envolvo várias aplicações, né? Ou um teste de integração complexo, eh, isso o agente autônomo ainda não tá não tá resolvendo, né? Isso aí a gente precisa do do dev resolvendo,

**Marcos Masuchi:** Sim, cara, até te dar uma atualização daquele piloto que a gente tá fazendo orquestration.

**Aurelio Saraiva:** né?

**Marcos Masuchi:** Tá andando bem. Eh, nós nós estamos conseguindo já gerar quase que 100% da do documento de design do Handoff com IA.

  
  

### **00:18:45**

  

**Marcos Masuchi:** Tem algumas questões ali que a gente tá tentando resolver. Inclusive o Figma tá tá ajudando a gente eh a a acertar,

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** falar: "Não, vocês precisam colocar aqui o label nesse campo do canvas, porque aí o o agente consegue ler ali e você puxa o handoff." E

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** aí a a gente fez acho que uma iniciativa que o que o desenvolvedor ali conseguiu puxar com o IA, mas ainda não 100%, eles tiveram que fazer ajuste no prompt e eles iam fazer um teste essa semana com uma tela X lá que eu esqueci qual que é. Eh, tentar fazer fim a fim,

**Aurelio Saraiva:** Ага.

**Marcos Masuchi:** então tentar fazer já um off 100% com com o IA e e puxar também via o dev mode lá e o code connect. Então, cara, eu imagí a gente tava testando com telas novas, então já era uma construção no design system novo e a gente ia fazer um teste também para com uma tela que é

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** uma migração. Então,

**Aurelio Saraiva:** Aham.

**Marcos Masuchi:** como é que ele faz a migração de um design system antigo pro

**Aurelio Saraiva:** Legal. Esse esse é o mais importante,

  
  

### **00:19:42**

  

**Marcos Masuchi:** novo?

**Aurelio Saraiva:** porque criar tela nova é fácil. Migrar o legado, cara. Isso aqui vai dar,

**Marcos Masuchi:** É,

**Aurelio Saraiva:** isso aqui dá

**Marcos Masuchi:** não. E a gente vai ter um p\*\*\* ganho, cara,

**Aurelio Saraiva:** trabalho.

**Marcos Masuchi:** porque aí o que que eu quero fazer, cara? Feito isso, eu quero fechar um um uma fase ali no time, vou te chamar para a gente chama para te mostrar o resultado e a gente tá numa decisão se vale a pena rola para todos os times

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** ou não. Aí aí a gente constrói lá um starter kit,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** enfim, vê a melhor forma e roloutar isso para todos os times. Mas é só porque eu lembrei aqui que você comentou, mas pô cara, pô, muito legal, meu empolgante esse esse tema, hein, cara. E dá uma dá uma sensação de de que tem muita coisa para fazer, né, cara? Dá para fazer muita

**Aurelio Saraiva:** Não é, cara, dá para fazer, dá para fazer muita coisa, né? E assim,

**Marcos Masuchi:** coisa.

  
  

### **00:20:28**

  

**Aurelio Saraiva:** tipo, eh, eu não acho que o o agente autônomo aqui, eh, pelo menos não no curto médio prazo, a gente vai conseguir, cara, eh, fazer, eh, substituir muito o trabalho dos devs, sabe? Eh, eu acho difícil, mas eu acho que ele consegue eh reduzir drasticamente

**Marcos Masuchi:** O cató,

**Aurelio Saraiva:** a o tempo que o dev o tempo que o dev gasta com cató,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** sabe, com o suporte,

**Marcos Masuchi:** total

**Aurelio Saraiva:** né? E não só isso, né? e identificar coisas em real time na nas aplicações, né, em produção, e sair com uma correção antes mesmo que o dev saiba que existe um

**Marcos Masuchi:** antes que um cliente veio,

**Aurelio Saraiva:** problema.

**Marcos Masuchi:** porque porque uma coisa é 200 clientes enfrentam esse problema e abrem ticket, a outra coisa é um cliente vai ter o problema que de repente ele nem vai abrir o ticket e a genteou aquele problema e estancou na causa

**Aurelio Saraiva:** Uhum. Não, eu já sei,

**Marcos Masuchi:** raiz.

**Aurelio Saraiva:** o dataladog tá registrado, eu capturo isso,

**Marcos Masuchi:** Tá bom?

**Aurelio Saraiva:** eu já abro um tick e automaticamente ele já resolve, sabe?

  
  

### **00:21:25**

  

**Marcos Masuchi:** Então,

**Aurelio Saraiva:** E aí os dev focam em entrega de valor, sabe? Em entrega de valor,

**Marcos Masuchi:** a

**Aurelio Saraiva:** tipo features novas, eh reestruturação, modernização, coisas mais eh de de de alto impacto, né? E aí, enquanto isso, a gente tá resolvendo um problema de segurança e manutenção de forma automatizada com com os

**Marcos Masuchi:** cara legal total, cara. Muito bom.

**Aurelio Saraiva:** agentes.

**Marcos Masuchi:** Você você falou sobre o Igor, vocês coordenaram para mostrar esse tema na MR de Cataló dessa sexta-feira?

**Aurelio Saraiva:** Sim, ele vai ter um slide lá que ele vai falar sobre isso, tá? Isso eu eu pedi para ele puxar esse lá, né? E e na parte de e a develop também a gente vai puxar esse tema também, tá? No nos dois,

**Marcos Masuchi:** Show.

**Aurelio Saraiva:** tá? Eh, acho que é isso, cara. Cara, no geral, assim, eu consegui bastante coisa aqui, cara.

**Marcos Masuchi:** Boa.

**Aurelio Saraiva:** Isso foi o eh basicamente um projeto de final de semana, tá? Sozinho, tá? Eh, isso aqui a gente não tem ainda eh várias pessoas ajudandoos aí, tá?

  
  

### **00:22:26**

  

**Aurelio Saraiva:** E assim, eu, eu assim

**Marcos Masuchi:** Mas aí é mentalidade, Aurélio.

**Aurelio Saraiva:** o É,

**Marcos Masuchi:** Mas aí todo mundo devia fazer o que você o que você faz, entendeu?

**Aurelio Saraiva:** todo mundo devia fazer,

**Marcos Masuchi:** Mentalidade, cara,

**Aurelio Saraiva:** mas sim,

**Marcos Masuchi:** não fazem. Mas é, cara, aí tem outras coisas, né, meu? grau de senoridade,

**Aurelio Saraiva:** é, tem várias,

**Marcos Masuchi:** tem um monte de coisa envolvida,

**Aurelio Saraiva:** é que tem,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** é, tem, é, temidade, tem uma série de coisas também, tem, eh,

**Marcos Masuchi:** Curiosidade

**Aurelio Saraiva:** tem acesso a, a, acesso às coisas. Então, por exemplo, eu não preciso pedir permissão,

**Marcos Masuchi:** também.

**Aurelio Saraiva:** um monte de acesso, eu tenho acesso a a quase tudo. Então isso faz muita diferença. Agora, se uma pessoa,

**Marcos Masuchi:** Exatamente.

**Aurelio Saraiva:** um um dev, mesmo que seja se num spec, cara, ele tem acesso ainda eh eh limitado, né? Ele não tem acesso a toda a WS, ele não tem acesso a, ele não conhece, acredita toda.

  
  

### **00:23:07**

  

**Marcos Masuchi:** É,

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** ele vai ter mais pedra para quebrar do que você teve.

**Aurelio Saraiva:** ele Sim.

**Marcos Masuchi:** Mas,

**Aurelio Saraiva:** Então ele para para ele conseguir sair com o primeiro projeto,

**Marcos Masuchi:** mas tá, é isso.

**Aurelio Saraiva:** ele ter que pedir permissão de um, abrir ticket para um lugar, abrir ticket para outro,

**Marcos Masuchi:** Ele tem que ser incansável.

**Aurelio Saraiva:** abrir ticket para

**Marcos Masuchi:** Ele tem que ser incansável.

**Aurelio Saraiva:** outro.

**Marcos Masuchi:** Mas pô, mas cara, baita exemplo que você que você tá dando, cara. Muito legal. Não, eu tô, cara, eu fiquei empolgadíssimo quando eu vi, eu falei, a primeira coisa que eu pensei, eu falei: "Cara, eu preciso montar algum agente autônomo que faz alguma coisa em produto". Eu eu achei muito bom, cara. Muita

**Aurelio Saraiva:** É, então a gente pode usar, a gente pode usar depois isso aí,

**Marcos Masuchi:** inspiradora.

**Aurelio Saraiva:** tá? Eh, eh, junto com as coisas de design, sabe? A gente pode capturar coisa de design e corrigir o design cist automaticamente com erros de produção.

  
  

### **00:23:49**

  

**Aurelio Saraiva:** Dá para dá para dá para evoluir as coisas assim, né? Eh, eu não acho que eu eu não eu não acho que eu eu vou pedir para gente, olha, eh, refatóri essa tela aqui é para um novo design, eu acho. Acho que isso não vai acontecer, mas eh eu acho que a gente consegue,

**Marcos Masuchi:** Não, não vai acontecer agora, né?

**Aurelio Saraiva:** eu acho que a gente consegue fazer com que o design,

**Marcos Masuchi:** Não tá acontec agora por

**Aurelio Saraiva:** é por enquanto, né? Mas eu acho que eh a gente consegue evoluir para que o agente autônomo resolva bug

**Marcos Masuchi:** enquanto.

**Aurelio Saraiva:** bugs ou problemas de evolução no design insisto automaticamente,

**Marcos Masuchi:** Sim, com

**Aurelio Saraiva:** sabe? Então isso dá para dá para evoluir bastante aí,

**Marcos Masuchi:** certeza.

**Aurelio Saraiva:** tá? E assim e eu só não tem mais per ainda mergeado, né? Porque eu preciso do dos devs ajudando no dia a dia,

**Marcos Masuchi:** Humana total,

**Aurelio Saraiva:** revisando,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** porque hoje hoje tá gerando 50 PR por dia.

  
  

### **00:24:29**

  

**Marcos Masuchi:** Gargala humana.

**Aurelio Saraiva:** Não consigo ver revisar

**Marcos Masuchi:** Cara, muito legal, cara. Mais uma dúvida, uma coisa que a gente tá que a gente tá vendo,

**Aurelio Saraiva:** tudo.

**Marcos Masuchi:** vê como que essa, talvez esse framework possa ser transposto para isso, eh, gerar backlog de evolução de feature. E aí avaliando também, cara, datg, hotjar, eh, métricas, é algo que a gente poderia implantar, certo? Eu poderia ter um só que aí eu não sei,

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** só que aí é diferente, né, cara? Porque eu não sei se eu preciso ter esse nível de agente autônomo fazendo isso, porque no fundo ele vai ele vai gerar lá três issues que nós vamos colocar como como limite. E aí a partir desses issos, como tem relação com feature, é o que você falou, ele não consegue ainda construir a feature.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Eu teria que passar pro harness lá de de um de um dev rodando o nosso starter

**Aurelio Saraiva:** É que assim, não é que ele não consiga resolver feit,

**Marcos Masuchi:** kit

**Aurelio Saraiva:** né? O problema é que eh criar feiture nunca nunca tá isolado no único serviço, né?

  
  

### **00:25:31**

  

**Aurelio Saraiva:** Sempre tá isolada em em múltiplos serviços,

**Marcos Masuchi:** ali nesse caso que você tá que você tá fazendo,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** tá? Ele tá isolado

**Aurelio Saraiva:** É, eu tô sempre isolado, por exemplo,

**Marcos Masuchi:** num

**Aurelio Saraiva:** e eu tenho uma tarefa que é em person, né? Não vai tocar em em outra aplicação,

**Marcos Masuchi:** cara. Mas mas aí você poder,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** em algum momento isso vai ser resolvido, né? Você vai poder ter múltiplos agentes que orquestram no múltiplo

**Aurelio Saraiva:** Ah, sim. Não, não, isso dá dá para ter,

**Marcos Masuchi:** serviço.

**Aurelio Saraiva:** dá para ter, sabe? Mas é é que a gente tem que fazer uma etapa de cada vez, né? Se eu não ajeitar esse fluxo aqui bem,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** né? Se eu colocar múltiplo repositório,

**Marcos Masuchi:** com certeza.

**Aurelio Saraiva:** eu vou aumentar a minha carga cognitiva de de entender todo esse processo e garantir que funciona.

**Marcos Masuchi:** Total. E o risco também.

**Aurelio Saraiva:** Aí acontece, aí eu fico seis meses para fazer o o mais fantástico funcionar e não

  
  

### **00:26:13**

  

**Marcos Masuchi:** Não, total,

**Aurelio Saraiva:** entrego nada.

**Marcos Masuchi:** cara. p\*\*\*\*, parabéns, meu. E empolgado aí, cara. Empolgadíssimo. E, pô, inspirador aí o que você fez.

**Aurelio Saraiva:** É, vamos ver se a gente consegue rolotar mais

**Marcos Masuchi:** Vamos trocando aí. Boa. Bora. É,

**Aurelio Saraiva:** aí.

**Marcos Masuchi:** cara, caso de uso mais tático aqui que eu vejo, é o que você falou, cara. Catelol, catelol e

**Aurelio Saraiva:** É, então por isso que eu falei com com Igor Guigo.

**Marcos Masuchi:** segurança.

**Aurelio Saraiva:** Olha só, cara. Eh, eu já falei para ele, cara, não construa não nãoem nem nem tenta construir agente autônomo do teu lado aí, tá? Para resolver problemas em código,

**Marcos Masuchi:** É esse aqui o

**Aurelio Saraiva:** né? Já tem aqui, a gente evolui a partir de um,

**Marcos Masuchi:** teu

**Aurelio Saraiva:** né? O que eu preciso é a no seu lado, você trabalha em identificar no problemas e abrir isos pro agente resolver, né?

**Marcos Masuchi:** não. Total, cara. A gente não, sem dúvida, a gente vai ter um resultado grande. Estado grande ali. Dá para, é o que você falou, cara, dá para canalizar bem dev para valation e a gente tira, vai tirando cada vez mais.

**Aurelio Saraiva:** Sim,

**Marcos Masuchi:** Boa, Aurélio, parabéns aí, meu. Obrigadão, cara.

**Aurelio Saraiva:** fechou. Então, até mais aí.

**Marcos Masuchi:** Ciao.

**Aurelio Saraiva:** Aquela.

  
  

### **A transcrição foi encerrada após 00:27:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
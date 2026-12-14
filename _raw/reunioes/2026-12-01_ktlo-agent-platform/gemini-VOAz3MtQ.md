# **ð Observações**  

 dez. 1, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjEyMDFUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?usp=drive_web&tab=t.lajusvpxl73h) 

  
  

### **Resumo**

Reunião de alinhamento com status da convivência e classificação de criticidade e instrumentação de métricas.  
  
**Status de convivência e criticidade**  
Convivência entre os times atingiu 85 por cento de conclusão. Aplicação classificada como Tier 3.  
  
**Instrumentação e métricas básicas**  
Atividades mapeadas incluem envio de eventos via Kafka para Redshift e Datadog.  
  
**Alinhamento com Data e Components**  
Alinhamento sobre integração com Data e retorno do time Components aos ritos normais.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição e detalhamento da instrumentação de métricas** A definição e priorização das métricas de instrumentação no Datadog e coleta de eventos por execução via Kafka foram delegadas para refinamento assíncrono com o auxílio de IA e discussão na próxima semana.
  - **Criação de backlog e plano de integração de Data** Ficou alinhado que Gabriel elaborará o backlog para a integração de Data, com posterior reunião presencial para priorização, aceitando centralizar a solução inicialmente com tratamento posterior de débito técnico.

  

## **Alinhada**

  - **Aprovação e execução de PRs pelo time do Loan** Ficou estabelecido que o time do Loan executará a validação das PRs e a subida dos códigos em ambiente de testes e produção utilizando o mecanismo automatizado.
  - **Definição do nível de criticidade Tier 3** Ficou acordado que a aplicação será classificada e tratada como nível Tier 3, por não ser considerada uma aplicação de criticidade que interrompa operações essenciais da empresa.
  - **Alinhamento de frentes do time de Components** Ficou definido que o time de Components atuará em estudos para viabilizar novos gatilhos para a plataforma, enquanto a instrumentação básica de observabilidade continua sob a responsabilidade do Gabriel.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin\] Finalizar convivência: Remover o time de components como coowner da aplicação para finalizar a convivência entre os times.
  - \[Gabriel Mocelin\] Implementar reingestão: Criar um mecanismo de reingestão das knowledge bases por cron job para eliminar a necessidade de realizar um novo deploy sempre que um ajuste for necessário.
  - \[Aurelio Saraiva\] Definir instrumentação: Enviar as métricas discutidas para o Claude do projeto solicitando a elaboração de um plano de estruturação e a inclusão de sugestões complementares para a coleta de dados.
  - \[Gabriel Mocelin\] Listar backlog Data: Levantar os temas centrais necessários para a operação do time de Data na plataforma para viabilizar a priorização conjunta do backlog.
  - \[Gabriel Mocelin\] Criar Backlog: Desenvolver o backlog de tarefas para a reunião da próxima semana.
  - \[Igor Oliveira\] Agendar Reunião: Organizar o encontro presencial com os envolvidos para alinhamento de prioridades técnicas.
  - \[Lucas Souza, Henrique Luiz Sousa\] Estudar Observabilidade: Analisar a implementação da observabilidade como gatilho na plataforma.
  - \[Gabriel Mocelin\] Instrumentar Plataforma: Realizar a instrumentação básica da observabilidade na solução.

  
  

### **Detalhes**

**Status da convivência entre os times**: Gabriel Mocelin relatou que a convivência entre os times atingiu cerca de 85% de conclusão, restando apenas validações pontuais e a remoção de components como coowner da aplicação ([00:09:00](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.frv0u6q489ki)). O time Luan abriu 16 PRs para ajustar o helper de acesso aos bancos de dados, ficando a execução e os deploys sob a responsabilidade dos próprios integrantes por meio do harness ([00:11:27](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.zdvozao6unyt)). Igor Oliveira abriu canais específicos com cada contexto para destravar os fluxos, alinhando que as revisões e aprovações devem ser conduzidas diretamente pelos respectivos times ([00:12:34](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.rtkmszcibmfp)). Gabriel Mocelin comprometeu-se a finalizar os cards previstos para essa frente na semana corrente, direcionando melhorias secundárias para o backlog ([00:15:45](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.mw5tx3okna5t)).

-----

**Classificação de criticidade da aplicação**: Aurelio Saraiva avaliou que a aplicação deve ser classificada como Tier 3, concordando que uma eventual interrupção não paralisa operações essenciais da empresa como originação, retomada ou renegociação, gerando apenas acúmulo de tickets ([00:13:34](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.ypbq4sdwnsxs)). Igor Oliveira ponderou que paralisações muito extensas poderiam impactar filas de originação, mas ratificou que a aplicação não possui alta sensibilidade operacional imediata ([00:14:40](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.tbvha5b2fu5j)).

-----

**Planejamento da instrumentação e métricas básicas**: Gabriel Mocelin apresentou as atividades mapeadas para instrumentação, incluindo o envio de eventos por execução via Kafka para Redshift e Datadog, além de métricas por agente e auditorias de desfechos ([00:19:06](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.klnsanp9dqsc)). Igor Oliveira e os participantes expandiram os requisitos para contemplar contexto por agente, custo de execução, latência, identificação de intervenções manuais ou aprovações humanas, e controle de versão do agente ([00:24:34](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.1b50z1ii8sxq)). Aurelio Saraiva sugeriu utilizar a ferramenta Claude para elaborar um plano e estruturar a estratégia de métricas no canal de liderança até a próxima semana ([00:32:51](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.fkjlno4u07qq)). Igor Oliveira enfatizou o objetivo de mensurar o funil completo do ticket na plataforma — desde a entrada e triagem até resolução, transbordo ou cancelamento —, além do custo associado ([00:34:54](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.nc2lbz7pgtg9)).

-----

**Granularidade e rastreamento de execuções e transbordo**: Lucas Souza questionou a necessidade de registrar interações detalhadas entre o agente e o solicitante após um transbordo para seres humanos ([00:37:35](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.od3fgogg7sj6)). Igor Oliveira e Lucas Souza ponderaram que monitorar o desfecho pós-transbordo — como resoluções ou cancelamentos — é útil para gerar melhorias operacionais e métricas de eficácia para os agentes, embora o foco principal permaneça na visibilidade macro do funil ([00:38:41](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.1z6z11hdo9km)).

-----

**Alinhamento e backlog com a equipe de Data**: Gabriel Mocelin informou que Felipe propôs ADRs para a integração com Data, havendo alinhamento na maioria dos pontos, com exceção de um ajuste pendente na chave única da aplicação ([00:41:13](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.ncxlr6q7c4fi)). Gabriel Mocelin priorizou a leitura do Datadog, necessária para collections, components e Risk Banking ([00:42:22](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.6roje8gnzk8a)). Igor Oliveira propôs a criação de um backlog estruturado com os principais temas necessários para a operação de Data, visando incorporar a equipe em um formato de task force durante os meses de dezembro e janeiro ([00:43:29](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.hz08iagecbt1)). Aurelio Saraiva e Gabriel Mocelin debateram a necessidade de adaptar os fluxos atuais da plataforma sem adotar soluções excessivamente complexas ou retrocessos técnicos como polling, priorizando a centralização e o tratamento posterior de débitos técnicos ([00:45:26](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.s71pziwg1xzh)).

-----

**Cronograma e escopo futuro do time Components**: Lucas Souza esclareceu que o time Components retornará aos ritos normais e demandas de trust e fraude risk, sem visibilidade de alocação de squad em frentes futuras de instrumentação. No entanto, a equipe planeja realizar estudos e avaliar a integração de novos gatilhos para a plataforma e mecanismos de self-healing desenvolvidos internamente. Igor Oliveira alinhou que o time Components atuará nos gatilhos de observabilidade, enquanto Gabriel Mocelin focará na instrumentação básica da plataforma ([00:50:07](https://docs.google.com/document/d/1BJZYcgK13VBjrMw88gKMl9bhrbW4cv3OOHnVOAz3MtQ/edit?ouid=108913238464406425154#heading=h.hhx2ovxd25hc)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=buusCQmaZu7awRWwD_isDxIYOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 1, 2026

## **KTLO Agent Platform - Transcrição**

### **00:02:10**

  

**Gabriel Mocelin:** Bom dia, Maçan.

**Henrique Luiz Sousa:** Bom dia, Ja. Amen.

**Igor Oliveira:** Bom dia.

**Henrique Luiz Sousa:** Bom dia, Ja.

**Eduardo Maçan:** Igor, acho que surgiu ali um probleminha pra gente.

**Igor Oliveira:** Já já me posicionei lá na trad. Depois se você quiser ficar uns minutinhos aqui,

**Henrique Luiz Sousa:** M.

**Igor Oliveira:** a gente já bate um um bipapo rápido do André,

**Eduardo Maçan:** Beleza.

**Igor Oliveira:** né?

**Eduardo Maçan:** Aham.

**Igor Oliveira:** Tá bom. Tá no meu radar já. Eh, quem mais? Mais alguém ver aqui? Ah, vamos dar 2 minutos.

**Aurelio Saraiva:** dele.

**Igor Oliveira:** 1 minuto, a gente começa. Ver se o Lucas entra. Enquanto isso, eu vou abrindo aqui meus as notas.

**Eduardo Maçan:** Pô, tava fazendo um esquema de backup mais organizado aqui no usando um servidorzinho doméstico vogo laptop velho que tava por aqui. Entrei numa num inferno de versões de protocolo USB ali de hardware USB, cara, para para tentar fazer vou botar um HD,

**Igor Oliveira:** Да.

**Eduardo Maçan:** mas o HD precisa de uma porta USB rápida.

**Igor Oliveira:** Entrou

  
  

### **00:05:58**

  

**Eduardo Maçan:** Ja. E também é o meu computador, laptop antigo, não tinha uma placa de uma porta de rede, então então eu precisava de um USB pra rede gigabit, mas aí só tinha uma porta USB3 que dá o gigabit, aí precisava de um rubí o negócio veio com a porta USBC, USB. Eu entrei num inferno aqui, cara, que assim,

**Igor Oliveira:** no loop.

**Eduardo Maçan:** que eu fiquei p\*\*\* e mandei e comprei e pedi pro pro Claude achar para mim um hardware que um hub USB que funcionasse, que tivesse especificação e resolvesse todos os meus problemas. Deixei ele lá procurando, ele sugeriu um na Amazon, aí eu comprei, aí o negócio era envio internacional, tô aqui.

**Igor Oliveira:** Cinho não.

**Eduardo Maçan:** Tava aqui olhando a onde no mundo tá o meu hub USB para poder fazer meus backups direito aqui. E por que eu me meto com essas coisas? Eu devia chegar e falar assim: "Ah, quanto custa um NAS?" Tipo um uma caixinha que você põe os HDdzinhos e ela resolve tudo para você. Mas não diversática.

  
  

### **00:07:00**

  

**Igor Oliveira:** A diversão, onde fica

**Aurelio Saraiva:** É, eu tenho, eu tenho Nis aqui.

**Eduardo Maçan:** Eu vou lá construir meu próprio NAS com um hardware que deve estar jogando no lixo.

**Aurelio Saraiva:** Eu eu fiz, eu fiz muita pesquisa entre construir e fazer, e eu resolvi que é melhor eu comprar um negócio pronto do que chegar depois de algum momento, eu configurei alguma coisa errada e simplesmente eu perder dezenas de teras de

**Eduardo Maçan:** Sim.

**Aurelio Saraiva:** dados, software,

**Eduardo Maçan:** É bom,

**Claude (Creditas Engineering):** Yeah.

**Aurelio Saraiva:** atualização, um monte de coisa.

**Eduardo Maçan:** eu não tô nos dezenas de teras, então pelo menos isso.

**Aurelio Saraiva:** Ah, eu também, eu também não, né? Mas assim, a questão é que depois você aumenta, né? E assim, só vai se tornando complicado,

**Eduardo Maçan:** É, você fica confiante.

**Aurelio Saraiva:** né? É. Ah, por exemplo, eu tava é uma pessoa que eu sigo na comunidade, né? Por exemplo, ele deu problema no nazi dele, né, cara, de um dia de um, isso foi num sábado, deu um problema no que ele deu um problema de conflito de arrei, ou seja, da nos HD, tá?

  
  

### **00:08:03**

  

**Aurelio Saraiva:** E ele tinha eh mais de 100 teras,

**Eduardo Maçan:** Caramba.

**Aurelio Saraiva:** assim, em dois dias ele teve que gastar 160.000 para comprar um naso para poder transferir os arquivos,

**Eduardo Maçan:** Mas eu me eu sou mais modesto.

**Aurelio Saraiva:** sabe?

**Eduardo Maçan:** O que eu tô

**Aurelio Saraiva:** Eh, só pelo fato de, por exemplo, pô, o quão complexo é o negócio, né? 160.000

**Igor Oliveira:** Да,

**Eduardo Maçan:** eu sou mais modesto.

**Igor Oliveira:** да.

**Eduardo Maçan:** O que que eu fiz? Eu tenho um serviço chamado no iDrive que eu achei super barato lá um tempo. Tenho 2 tera lá e tem o Google One que aí minhas fotos estão todas no Google em resolução full, né? Aí eu fiz um esqueminha que é para gravar as coisas automaticamente nesse HD daqui e aí toda noite ele espelha no no no na cloud. Então, na verdade o meu backup ele tá assim, a segurança do meu backup tá na cloud, não nesse hardware aqui.

**Aurelio Saraiva:** Sim,

**Eduardo Maçan:** Essa é lá.

**Aurelio Saraiva:** é, eu fiz, eu fiz isso também. Eu mando para um S3 automático.

  
  

### **00:09:00**

  

**Eduardo Maçan:** Aí, deu tempo até do Lucas chegar.

**Igor Oliveira:** Deu o tempo do Lucas. Bom, vamos vamos começando. Eh, eu tenho algum uns teminhas aqui rápidos, mas também eu quero ouvir bastante vocês. O primeira coisa, status. Eh, queria ouvir de vocês aí onde estamos e o que tem pela frente pra gente fazer a batida aqui. E a pergunta que vem na sequência é sobre components. Até quando ficamos com vocês? Até quando não, mas primeiro vamos no status geral.

**Gabriel Mocelin:** Beleza, posso falar? Eh, depois da nossa última conversa, eu montei um um backlog, acho que primeiro focado na convivência entre times, eh, e também eh na entrada deles. São duas coisas que poderiam acontecer de maneira paralela, tá? Eh, quanto esse a parte de convivência dos times, eu diria que tá uns 80%. Eh, eu dependo também de hoje de duas validações. Acho que achei um probleminha ali no no Creditas e também tem uma questão ali de de um helper único para para bater nos bancos da da Creditas, né?

  
  

### **00:10:14**

  

**Gabriel Mocelin:** Então isso já foi já foi ajustado também, mas precisa de uma validação. Eu tô puxando agora algumas pequenas melhorias ali de da na skill de criar de criar a gente, já colocar ali dentro da pasta direto de contexto e tudo mais e mais uma série de de melhorias ali que eu fiz até amanhã falando. Eh, tem as questões ali da de ADRs com com data. Eh, eu não sei se o Aurélio

**Igor Oliveira:** Pera aí, pera aí, só para o pessoal. Então, convivência entre os times, você já andou até uns 80%, falta,

**Gabriel Mocelin:** eh, é 85, talvez.

**Igor Oliveira:** tá?

**Gabriel Mocelin:** Eh,

**Igor Oliveira:** que eu entendi.

**Gabriel Mocelin:** deve tá subindo agora e falta duas duas duas coisas que são um pouco mais supérfluas, assim, vamos colocar. Primeiro é é remover o time de components como coowner ali da aplicação. Não, coisa rápida para fazer, mas também a gente depende da da nossa decisão. Então tá meio que em standby. E a segunda é a gente tem um mecanismo de eh reingerir o as knowledge bases eh por um chrome job, assim, para uma agenda, sem depender de deploy, porque o gesto toda vez que faz um deploy, aí ele vai lá e reingere.

  
  

### **00:11:27**

  

**Gabriel Mocelin:** Aí assim, a gente não depende de ter que refazer um deploy para que que um agente seja ajustado ou alguma coisa assim. Eh, tem algumas outras coisas menores ali, mas são rápidas de matar. E no paralelo,

**Eduardo Maçan:** Aleluia.

**Gabriel Mocelin:** o time de Luan abriu 16 per. Eu acho que alguém botou botou o Claude para trabalhar ali, fez todas as specs e pediu para ele trabalhar. Então eles devem, eles já estão, já assumiram ali. É o helper que eu que eu o que eu que eu acabei levando pro paraa aplicação ali para acessar os bancos e tudo mais. Então eles já ajustaram e deve e deve começar a entrar hoje eh na Master esse esse esses PRs ali. Eh eu dei uma orientação ali de como fazer, quais entrar primeiro, mas eh depende muito mais deles do que que de nós,

**Igor Oliveira:** Tá, então tá aprovado. É isso, Gabriel.

**Gabriel Mocelin:** tá? Tá. É é que assim,

**Igor Oliveira:** Tá.

**Gabriel Mocelin:** quem vai aprovar como a aplicação, tá? 13, tem um bote ali no harness que faz o review e tudo mais, não depende de mim.

  
  

### **00:12:34**

  

**Gabriel Mocelin:** Eh, é muito mais uma sequência de coisas que eles devem executarem e ah, tem que subir algumas variáveis no CLD, tal, tem que verificar se os deployes estão que eles estão subindo, tá tá tudo certo e tudo mais, porque o deploy ele demora mais ou menos uns 15 minutos eh para subir até a produção. Então, ele vai subir tudo até stage, vai subir até a produção na sequência,

**Igor Oliveira:** Так.

**Gabriel Mocelin:** então ele ele demora um pouquinho. Eh, mas a estratégia é que eles entrem com dry run, o pessoal teste, né, eh, sem inscrever no nos bancos. E na sequência, se tudo tiver certo, se o bot es tiver dando eh o bote não, né? Os agentes esverem dando atribuições coesas eh para resoluções dos tickets, aí liga liga a escrita para para esses casos.

**Igor Oliveira:** Tá, o ontem eu tô eu tô só eu ia trazer esse ponto aqui, mas para vocês saberem, eu tô abri um canal com cada contexto. Eh, priorizando primeiro os que estavam mais atrasados ali, né? Então, abri um canal para movimentar ali a turma.

  
  

### **00:13:34**

  

**Igor Oliveira:** E ontem conversando com Lan, que nem tá tão atrasado assim, mas enfim, conversando com eles, eles me disseram que tava com as PRs aqui pendentes pra gente. É, então não está mais, está já do lado deles.

**Gabriel Mocelin:** Não, eu dei a instrução para que ele use o Mapit ali do Harness que ele vai fazer a revisão, tá? Eh, não, não depende da gente. Eh, e daí e esse até um ponto daí se o Aurélio talvez deve ter alguma algum entendimento de se de fato essa aplicação é um T 3 mesmo, eh,

**Aurelio Saraiva:** Tá. Como que é?

**Gabriel Mocelin:** que a gente libere.

**Igor Oliveira:** Mas você falou

**Aurelio Saraiva:** Tier 3.

**Gabriel Mocelin:** Oi.

**Aurelio Saraiva:** Tier 3.

**Gabriel Mocelin:** É,

**Aurelio Saraiva:** É, cara, não vejo o problema dela tá com o tier3, tá? Se ela se ela assim,

**Gabriel Mocelin:** OK.

**Aurelio Saraiva:** se ela parar de funcionar, tá? Tipo, eu não eu eu não paro a empresa, tá? Eh, eu paro ticket, atrás alguma coisa, mas assim, cara, eu não vou, eu não vou parar originação, eu não vou parar retomada, eu não vou parar renegociação, cara, não vai acontecer nada, a gente só vai acumular tickets aí de certa forma, tá?

  
  

### **00:14:40**

  

**Aurelio Saraiva:** Meu entendimento,

**Gabriel Mocelin:** Belez

**Aurelio Saraiva:** tá? Não sei se o Igor e o M tem uma visão diferente, mas para mim não é uma aplicação de crítica,

**Gabriel Mocelin:** M.

**Aurelio Saraiva:** tá?

**Igor Oliveira:** É, não para instantaneamente. Talvez no limite, se um parada muito grande,

**Aurelio Saraiva:** Угуm.

**Igor Oliveira:** pode ser que prejudique uma fila de originação, mas concordo que não é sensível para Caramba. Não,

**Gabriel Mocelin:** É, daí eu acho que abre um bop, porque ela é ela bate nas outras nas outras aplicações, né? Ela é só um proxy de agentes ali colocar.

**Igor Oliveira:** ô, mas assim, só para eu entender, ô Mocelin, você falou: "Ah, entendo que eu não preciso aprovar, mas eles sabem disso, estão alinhados".

**Gabriel Mocelin:** A princípio eles devem estar sabendo como usar o harness. Eh, eu tô assumindo isso, mas eu deixei uma instrução, tá?

**Igor Oliveira:** Tá bom.

**Gabriel Mocelin:** Eu comentei ali diretamente pro menino de longo, ó, você pode usar o Kai para fazer os reviews, o babysit do Harners, e ele vai aprovando e você vai acompanhando. Eh, não preciso ficar ficar pegando pela mãozinha ali nesse caso ou olhando o o os préis um por um, sabe?

  
  

### **00:15:45**

  

**Igor Oliveira:** Tá bom.

**Gabriel Mocelin:** Senão quem vai perder os token vai ser eu para revisar.

**Igor Oliveira:** Eu vou vou eu dar essa eu vou dar essa devolutiva para eles e qualquer coisa eles puxam vocês,

**Gabriel Mocelin:** Bem tranquilo.

**Igor Oliveira:** tá bom? Então tem a convivência entre os times que tem uma data para terminar.

**Gabriel Mocelin:** Boa. Eh, essa semana eu devo finalizar todas todos os cards que eu previ. Devem existir cards no backlog que eu fui adicionando conforme eu ia encontrando algum algum percalço e e que eu joguei que não fosse tão tão importante nesse momento e que eu não coloquei aqui, tá, no que eu me comprometi e mandei lá no no canal. Eh, mas são coisas menores daí, tá? Eh, eu acho que as coisas mais de fato mais importantes elas já estão aqui e que provavelmente eu deva puxar isso em outro momento, até porque tem outras coisas que que a gente na última conversa julgou mais importante, por exemplo, a instrumentação da da aplicação como todo, né? E que foi o que eu o que eu mencionei, que o primeiro é conseguir trazer os times, eh, e na sequência a gente já começar a olhar para métricas e instrumentação mesmo.

  
  

### **00:16:52**

  

**Igor Oliveira:** É isso, cara. Eh, então o que eu pedi é termina, fecha e acabou. Vou mandar pra frente. Termina na tua mesa, esquece, fica backlog. Daqui a pouco a gente prevá para viver.

**Gabriel Mocelin:** Bo

**Igor Oliveira:** E aí vamos comprometer então essa semana,

**Eduardo Maçan:** s\*\*\*.

**Igor Oliveira:** não olhando mais para esse tema de convivência entre os times, a não ser que aconteça algum problema. Eh, as PRs do Renato, entendi que tá encaminhada. Aí a questão dois, que aí se conecta com components, que eu tinha batido no públicas aí eh anteriormente. E aqui eu queria entender o plano de vocês. Então vai, Gabriel, termina tudo que precisa fazer para os times conviverem pacificamente, pelo menos na medida do possível. Eh, o que está programado para instrumentação? Quando começa e quando termina.

**Eduardo Maçan:** Eu dei

**Igor Oliveira:** Alguém?

**Eduardo Maçan:** uma viajada aqui. Eh, voltei no meio do silêncio e O que tá planejado para experimentação? Desculpa, qual foi a pergunta?

**Igor Oliveira:** Vamos lá. O Gabriel tá acabando.

  
  

### **00:18:04**

  

**Igor Oliveira:** Vou chamar de entrega a que é a convivência entre os times, que é acho que é o que a gente chamava de fase um ou fase dois. E aí ele separou os canais, fez algumas coisas, algumas melhorias para os times conseguirem conviver entre si ali na plataforma. O outro tema pautado, já faz tempo que a gente tinha combinado, que acho que era a fase três, era instrumentação da plataforma, ou seja, preparar as métricas básicas dela ali. A gente falou disso semana passada, inclusive, pô, tem um no brainer ali que a gente já podia fazer. Eh, aí a pergunta minha é o que já está programado para ser feito e aí eu

**Eduardo Maçan:** M.

**Igor Oliveira:** emendo com o meu, a partir daí a gente emenda com minha proposição para hoje. Quer a gente fazer um micro brainstorm aqui para pensar no que o que mais a gente poderia colocar eh nessa primeira entrega de instrumentação, mas eu parto do básico. Então, que tem de básico programado, se tem, né? Se não tem, a gente vai lá e define juntos.

  
  

### **00:19:06**

  

**Lucas Souza:** É o que eu ia comentar, que eu tinha ficado com a percepção do nosso último papo, que hoje era o dia o dia da gente definir essa frente de instrumentação, não? Eu lembro que a gente comentou, pô, tem coisas básicas ali de velocidade, funcionamento, eh, tickets resolvidos, que era tipo básico ali que a gente ia fazer, mas que hoje a gente ia fazer realmente esse exercício de definir quais eram as a as métricas que a gente queria trabalhar. Então, não sei se se o Melin chegou a puxar alguma coisa por conta, mas em conjunto a gente não incluiu nada desse tipo no backlog ainda.

**Gabriel Mocelin:** Não, eu tenho cinco ativid,

**Eduardo Maçan:** Eh,

**Gabriel Mocelin:** aliás, quatro atividades e aqui no no backlog relacionado a métricas, nesse backlog que eu fiz assim apartado. É, a primeira foi uma ideia do, se não me falha, foi o Aurélio que falou que a gente tem um evento por execução com dono, aplicação, tipo de chamado, lead, o time, o desfecho do card, isso ser enviado Kafka e e isso vai parar lá no Red Shift. Eu não sei se a gente vai usar a Eu sempre confundo R shift Gh e se deveria ir pro Data bricks na na no final do dia.

  
  

### **00:20:20**

  

**Eduardo Maçan:** no final no No final das contas, acho que vai tudo pro data bricks em algum momento.

**Gabriel Mocelin:** Exato.

**Eduardo Maçan:** Você pode ficar tranquilo que que essa confusão vai

**Aurelio Saraiva:** É, e na verdade ele vai para qualquer coisa, tá? O KFCA vai pro redesh, vai pro head shift e vai pro data brakes. Assim, é o CF,

**Gabriel Mocelin:** Tá boa,

**Aurelio Saraiva:** é só o meio para divulgar a informação, tá?

**Gabriel Mocelin:** boa. Aí a ideia é ter métricas e e um painel por a gente no um painel por a gente no datog. Então tem tem isso também, eh, label com desfecho conferido entre gira e os auditos para todos os agentes e uma possibilidade de chamados resolvidos ser humano. Eh, uma publicação todo mês ali, eh, para auxiliar o o Igor. O que eu tenho é isso. Uh. é de mais de mais prioritário e potencialmente tenha mais alguma coisa no backlog como todo que eu devo estar esquecendo, mas a priori é é isso que eu tô que eu tô imaginando ali para para atacar na semana que vem.

  
  

### **00:21:12**

  

**Igor Oliveira:** Me ajuda a listar aqui, Gabriel, que eu me perdi. Quais são os dois itens?

**Gabriel Mocelin:** É, primeiro um evento por execução. O evento aí eu tô tô falando aqui de CAFCA, eh,

**Igor Oliveira:** O evento por quê? Não entendi o que você falou.

**Gabriel Mocelin:** por execução com um evento por execução de cada vez que

**Igor Oliveira:** Evento pelo quê?

**Gabriel Mocelin:** o o agente é acionado, tá? Eh, com um contendo em dono a aplicação que você foi chamada, né? o tipo de chamada solid e desfecho.

**Igor Oliveira:** Ja.

**Gabriel Mocelin:** Eh, aí tem métricas e aí é um segundo card, né? Tem métricas eh por agente dentro do do data do Dog. Então, tem que a gente tem que entender o que que a gente quer coletar ali também. Eh, o card até tá criado, mas ele não tem uma, confesso que ele não tem uma uma profundidade muito grande de que quais são essas métricas do que exatamente a gente tá tá tá falando, né?

**Igor Oliveira:** Vamos fazer um exercício básico aqui. E que o que seriam essas métricas?

  
  

### **00:22:28**

  

**Gabriel Mocelin:** H, o que ele tem aqui, tá? É só pra gente acabar não repetindo, eh, que um, imagine que um roteador escolheu um agente A, eh, e a escrita foi aprovada ou confirmada e o run termina. Eh, então acho que isso é uma métrica que dá para trazer. Eh, dá para trazer quantas estão fora de de escopo, né? Os cards foram criados e tá sendo caindo fora. Desculpa, acho que isso

**Igor Oliveira:** Isso não tá aqui em cima. Isso não tá aqui em cima.

**Gabriel Mocelin:** é só que daí vai tá lá no Red Shift que a gente vai poder trazer mais coisas. Eu tô falando de coisas pro datad mesmo, coisas que a gente consegue olhar dentro do datadog. Então tem o ponto ali de fora do scopo que é um caso que acontece bastante. Então o pessoal cria card, cai ali o agente os agente, a aplicação efetivamente é acionada e ele retorna como fora desculpa. Então, o pessoal tá abrindo card para o time XPTO. Aqui vamos colocar collections.

  
  

### **00:23:31**

  

**Gabriel Mocelin:** Eh, e ele tá dando como fora de esculpa, tem alguma coisa que ele não entendeu, que ele não consegue atender. Eh, tem que Aí eu acho que aqui às vezes vai caber uma investigação, ou de fato a gente não tá atendendo ou o a gente não tá conseguindo entender o que que ele tem que fazer, eh, se aquele cenário ele é atendido. Hum. tem tem esse e esse cenário. Eh, e por último aqui, acho que Ele colocou o dato que o que o que o envio de métrica falha, o Ron termina e daí esse esse desfecho mesmo. Eh, e o audit

**Igor Oliveira:** É, é, é um pouco a mesma coisa só com DAT Dog. É isso.

**Gabriel Mocelin:** é são similares, são similares.

**Igor Oliveira:** Mas essa é a melhor abordagem.

**Gabriel Mocelin:** Não sei. Eh, boa pergunta. A gente não, a gente falou sobre instrumentalizar a aplicação na conversa passada, mas não exatamente o quê? Sabe? E daí o céu aqui é o limite, entendeu?

**Igor Oliveira:** Vamos explorar isso.

**Gabriel Mocelin:** Que médica que a gente quer conectar.

  
  

### **00:24:34**

  

**Igor Oliveira:** Vamos explorar isso. Eu vou tentar falar de cabeça aqui o que que eu acho que eu que a gente deveria saber. Eh, eu vou tentar listar aqui eh o contexto por agente, né? por execução, o texto, eh, agente, eh, desfecho, eu não sei se dá mais custo de redução, latência, eh, É, caramba, tinha uma coisa que fugiu.

**Aurelio Saraiva:** Acho que quem resolveu, né? Quem resolveu manualmente, talvez.

**Igor Oliveira:** Se teve pessoa, né?

**Aurelio Saraiva:** É, se teve a pessoa e quem foi a pessoa? Tá, eh,

**Henrique Luiz Sousa:** Quem aprovou também faz sentido?

**Aurelio Saraiva:** precisa ter.

**Henrique Luiz Sousa:** Não.

**Aurelio Saraiva:** Oi.

**Henrique Luiz Sousa:** Quem aprovou também essa execução ou não?

**Igor Oliveira:** Acho essa pessoa aqui,

**Henrique Luiz Sousa:** M.

**Igor Oliveira:** né?

**Aurelio Saraiva:** Isso é essa pessoa aí. Uhum. Quem aprovou? Eh, precisa ter o leit time por momento. Aí assim, você já quanto tempo essa tarefa ficou parada dependendo de uma pessoa, né? Eh, e quanto tempo a o ticket inteiro levou para para ser executado, né?

  
  

### **00:26:27**

  

**Igor Oliveira:** E aqui, ó, deixa eu só dar uma uma abertura aqui. Esse seria aprovado, aprovado, transbordo eh cancelagem. Tem alguma outra variação aqui? Posso aprovar, transbordar ou cancelar. outro caminho. Eh, time latas teveçou

**Aurelio Saraiva:** Eh, uma outra informação aí é, eu não sei como é que a gente gerenciaria, tá? Mas é qual que é a versão do agente, tá, que executou? Se a gente não tiver isso aí, a hora que a gente quiser ver comparar métricas de evolução, a gente não vai ter essa distinção, tá? A gente só tem data para pressupor que uma alguma coisa foi alterada, né?

**Igor Oliveira:** dúvida básica aqui é qual o agente ou quais os agentes. Quer dizer, pode passar por mais de um,

**Aurelio Saraiva:** É, mas se for passar por mais de um, eh, cada um, cada gente vai ter uma cópia de todos esses eventos aqui. Deveria ter, tá?

**Igor Oliveira:** tá bom?

**Aurelio Saraiva:** Eh, e aí eu que deveria ter, talvez, eh, eh, um outro campo, né? Qual foi o agente que derivou para esse agente?

  
  

### **00:28:05**

  

**Aurelio Saraiva:** Talvez, né? Por padrão, acho que sempre seria nulo, né? eh esse campo, mas se o agente que tá pegando já é parte de um transbordo, né, ele deveria ter, por exemplo, qual que é o agente anterior que mandou essa informação, né?

**Gabriel Mocelin:** A gente quer coletar o custo e daquela execução?

**Igor Oliveira:** Beleza, aqui tá Já.

**Aurelio Saraiva:** A gente consegue pegar o costo ali, vi lm na na na request.

**Gabriel Mocelin:** Eu acho que sim, tá? Eu acho que sim. Eh, eu vou dar uma,

**Aurelio Saraiva:** Ja.

**Gabriel Mocelin:** eu vou dar eu vou entender. Eh, eu vou depois compartilhar comigo. Ah, já tá ali na na outra tabela, né? Eh, como que a gente ataca cada uma dessa dessas métricas? Eh,

**Aurelio Saraiva:** Mhm.

**Gabriel Mocelin:** aí eu levanto na semana, na semana que vem eu já devo ter uma resposta ali em relação a cada uma delas. Se qual o grau da dificuldade pra gente trazer ela?

**Henrique Luiz Sousa:** A gente precisa ter um ID da execução também, né, para facilitar o relacionamento entre toda a cadeia de agentes que foi chamado.

  
  

### **00:29:14**

  

**Igor Oliveira:** Começa por aí, inclusive, né?

**Henrique Luiz Sousa:** Quase um distributo de tracing aí.

**Igor Oliveira:** Aqui eu tô falando por a gente, mas eu acabei de me ligar que eu deveria ter uma métrica, mas não sei também que que eu tô pensando.

**Gabriel Mocelin:** conseguir agrupar,

**Henrique Luiz Sousa:** Ah.

**Gabriel Mocelin:** né?

**Igor Oliveira:** Tô pensando em funil. eu preciso eu conseguir ver que o ticket entrou na plataforma e o que aconteceu com ele. Eh, nesse tracing aqui, nesse nesse mapeamento aqui, eu consigo fazer isso. Ou seja, que eu tô imaginando ti que te chega tem o nosso agente de triagem que vai pegar ele anyway. Depois ele vai passar para um outro agente. Com essas marcações eu consigo rastrear o funil de um ticket dentro da plataforma.

**Lucas Souza:** M.

**Henrique Luiz Sousa:** pelo ID você vai conseguir dar execução, né? Talvez adicionar o ID do ticket também para inclusive pegar se teve mais de uma execução, né?

**Igor Oliveira:** Data e hora da execução. Preciso

**Aurelio Saraiva:** Importa propagar o ticket sempre, senão

**Henrique Luiz Sousa:** É, é.

  
  

### **00:30:34**

  

**Henrique Luiz Sousa:** Além do ID, né, você tem o o você tem o ticket A, que pode ter sido executado n vezes. E aí é,

**Gabriel Mocelin:** Exato.

**Henrique Luiz Sousa:** né,

**Gabriel Mocelin:** É,

**Henrique Luiz Sousa:** é importante a gente ter essa visibilidade também.

**Gabriel Mocelin:** até isso, porque eu até coloquei o último deploy, que é o último card que eu entreguei, é um lembrete e inspiração, né? Então, depois de tanto tempo, ele vai disparar um lembrete na tradhar.

**Henrique Luiz Sousa:** Š.

**Igor Oliveira:** M.

**Gabriel Mocelin:** E nesse momento, por exemplo, ele já trouxe um plano, ele já executou e só tá pedindo para provar ou reprovar. Se passar de um dia, ele vai inspirar aquele aquela trade. Talvez ela não faça mais sentido e tudo mais. Se ela inspirou, ele precisa chamar o agente de novo. você vai ter que fazer uma menção manual e daí isso vai gerar mais custo. M.

**Igor Oliveira:** E aí, se eu tenho o agente, se eu tenho desfecho, eu tenho que pôr o transbordo para onde foi. Aí tem aqui transbordo para camp, certo?

  
  

### **00:31:45**

  

**Igor Oliveira:** Se for agente, o agente e a versão do agente. É isso.

**Lucas Souza:** que aí quando rodar o agente de novo, esse novo agente, vai ter todas essas outras métricas, né?

**Igor Oliveira:** Isso.

**Henrique Luiz Sousa:** Mas aí você já tem o é já seria o agente anterior, não seria? Ô Igor,

**Igor Oliveira:** Então fi que pensando nisso,

**Henrique Luiz Sousa:** vocêou se for transbordo,

**Igor Oliveira:** se hoje

**Henrique Luiz Sousa:** eh, a gente tem o agente anterior. Ah, não, mas o transbordo é pro próximo,

**Igor Oliveira:** no Exato.

**Henrique Luiz Sousa:** né? É, você pegaria no próximo log para quem que ele transbordou.

**Igor Oliveira:** É,

**Henrique Luiz Sousa:** Acho que é bom pôr aí.

**Igor Oliveira:** aqui aqui seria uma redundância, mas talvez seja uma segurança pra gente.

**Henrique Luiz Sousa:** É,

**Igor Oliveira:** Eu conseguiria pegar no próximo, mas a gente sabe como é que é a vida, né?

**Henrique Luiz Sousa:** e um agente não vai saber a versão do outro, né? Então só conseguiria saber qual é o agente, talvez.

**Igor Oliveira:** destino eh ou

  
  

### **00:32:51**

  

**Henrique Luiz Sousa:** О.

**Igor Oliveira:** pessoa destino Угу.

**Eduardo Maçan:** M. Угу.

**Igor Oliveira:** Vamos. Dá para entender? Tá meio eh meio tosco, tá? Mas tô tentando brainstorm aqui com vocês.

**Henrique Luiz Sousa:** Eu

**Igor Oliveira:** Que mais? Bastante coisa, né? Tem um Claudinho aqui na sala.

**Lucas Souza:** M.

**Igor Oliveira:** Será que ele sabe opinar sobre essas coisas todas?

**Aurelio Saraiva:** M.

**Igor Oliveira:** Que que tem

**Eduardo Maçan:** Será que é o meu? Deixa eu ver aqui.

**Henrique Luiz Sousa:** acho que ele é do Mateus, ele que foi que entrou.

**Eduardo Maçan:** É, foi o Mateus.

**Henrique Luiz Sousa:** Mas a gente pode chamar ele, né, para para perguntar.

**Eduardo Maçan:** É como eu o de engenharia, eu acho que dá para clicar nesse link e ver.

**Aurelio Saraiva:** Sim,

**Henrique Luiz Sousa:** É.

**Aurelio Saraiva:** quem tem acesso consegue ver já.

**Eduardo Maçan:** M.

**Aurelio Saraiva:** Eh, o que dá para fazer aí,

**Claude (Creditas Data & Platform):** Yeah.

**Aurelio Saraiva:** ô depois, ô Mocelinho, depois a gente pega essa métrica, tá? pega essas métricas aqui, manda pro cloud do projeto, abre um cloud code ali, né?

  
  

### **00:34:01**

  

**Henrique Luiz Sousa:** M.

**Aurelio Saraiva:** Fala que a gente tá querendo colocar essas métric aí, vê se o que que ele sugere mais para coletar a partir do projeto, tá? Eh, ou pede para ele só elaborar um plano ali, né, e complementar com novas métricas, né? Eu acho que ali ele já vai gerar um, dá para pedir para ele gerar um artefato, tá? E e aí ele vai estruturar tudo isso aqui, uma estratégia pra gente. A gente pode discutir nela numa eh assíncrona, né, ou numa numa próxima aí, né, sobre o trabalho que já vai delegar, tá?

**Igor Oliveira:** Não,

**Gabriel Mocelin:** Perfeito,

**Igor Oliveira:** tá perfeito.

**Gabriel Mocelin:** perfeito. Eu vou finalizar o que eu tenho de convivência dos times e vou dar um 100% de atenção nesse aqui.

**Igor Oliveira:** Não é perfeito. Aurélio, o E aí leva lá no canal, por favor. Eh, o canal é aquele do leadership lá, pá.

**Gabriel Mocelin:** Pode deixar.

**Igor Oliveira:** Leadership. A gente vai no A5 até semana que vem a gente vai discutindo. Se não fechou, a gente bate martelo no terceiro vento.

  
  

### **00:34:54**

  

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** Mas acho que isso aqui a gente consegue fechar no que com engajamento de todo mundo aqui, sem muito problema.

**Gabriel Mocelin:** Uhum.

**Igor Oliveira:** Eh, o assim, falando de negócio, tá? Olhando por para mim que eu vou querer reportar eh

**Gabriel Mocelin:** He.

**Igor Oliveira:** o funil do ticket na plataforma. Então, o que aconteceu com aquele ticket? Você conseguir contar? O ticket entrou e ele foi triado. Da triagem ele foi para tantos saíram, tantos ficaram. Depois que eles ficaram, tantos foram resolvidos, tantos foram transbordados e tantos foram para cancelados. Então eu tenho que conseguir contar essa historinha e eu tenho que conseguir contar custo, quanto custou fazer isso. O resto aí eu acho que a gente pode se aparelhar de outras coisas aqui para ter alternativas, mas o central eu quero conseguir contar essa história todo mês. Plataforma, quanto chegou, quanto saiu e aonde saiu, saiu na triagem ou saiu no agente especialista. Para mim é um pouco disso, tá? Deixa eu voltar aqui.

**Gabriel Mocelin:** Olha,

**Eduardo Maçan:** Bom,

  
  

### **00:36:16**

  

**Igor Oliveira:** E onde?

**Eduardo Maçan:** Claude já fez todo o trabalho aqui, gente. Valeu. Bom Natal para vocês.

**Gabriel Mocelin:** eu tô querendo um épico aqui de presente de Natal eh para executar.

**Igor Oliveira:** Ah, isso aqui é bem antes do Natal. Não vem com essa não. Virou dezembro é tudo pro Natal. Semana que vem for

**Gabriel Mocelin:** fazer o Harnis fazer uma a stack de todos e deixar rodando de de madrugada. De manhe você tá pronto

**Eduardo Maçan:** Ne.

**Igor Oliveira:** um dia vai ser isso, vocês sabem, né? Ó,

**Gabriel Mocelin:** que tá tá rolando bastante.

**Igor Oliveira:** anotei o

**Gabriel Mocelin:** Fui num evento lá, inclusive Aurélio, eh, no Florip Front lá, e o pessoal tinha uma galera falando sobre isso, de tem cinco, seis máquinas rodando 24 horas por dia.

**Aurelio Saraiva:** Uhum.

**Gabriel Mocelin:** Dade token.

**Aurelio Saraiva:** É bem isso, queimando toquinho. Eu sei, eu converso com o pessoal aqui, a gente tem um grupo no WhatsApp aqui.

**Gabriel Mocelin:** É isso.

**Igor Oliveira:** ó, temos temos um caminho aqui para para trabalhar. Vocês querem explorar um pouquinho mais?

  
  

### **00:37:35**

  

**Gabriel Mocelin:** Ah, eu vou colocar aí, explorar um pouquinho mais.

**Igor Oliveira:** Tá. Deixa o Cláudio Cláudio agora aqui. Cola aí, Lucas. o microfone.

**Lucas Souza:** vai precisar eh para esse funil ter também visibilidade das interações que o que o agente faz com com a pessoa que ele atendeu ou isso entra ali no na decisão se foi cancelado ou não ou transbordado.

**Igor Oliveira:** Me exp me dá um pouco mais de cor aí na sua na sua fala que

**Lucas Souza:** Tá,

**Igor Oliveira:** fica.

**Lucas Souza:** tô pensando aqui num num cenário que eu abri um ticket para date aqui. Eu tô, acabei de receber a resposta do agente deles. O agente me respondeu, a gente interagiu e eu caí num platô lá de decisão deles para para ser priorizado. E isso agora foi transbordado para uma pessoa. Essa interação que rolou do agente, ela precisa ser descrita aqui na visibilidade do funil ou ela só precisa da decisão final se transbordou, cancelou ou alguma coisa nesse sentido? Não precisa ser tão granular,

**Igor Oliveira:** É que eu ainda eu não entendi ainda e qual que é o

  
  

### **00:38:41**

  

**Lucas Souza:** né?

**Igor Oliveira:** ponto

**Lucas Souza:** Não é o acho que era mais uma saber o se precisa de mais granularidade da execução do funcionamento desse agente.

**Igor Oliveira:** esse, ó, esse case seu você enquadraria no transbordo.

**Lucas Souza:** Eu enquadro ele no transbordo.

**Igor Oliveira:** Transbordo para ser humano.

**Lucas Souza:** Uhum.

**Igor Oliveira:** Aí você tá perguntando depois do transbordo, eu preciso registrar coisas que aconteceram. Essa é a pergunta.

**Lucas Souza:** Isso.

**Igor Oliveira:** Transbordou e resolveu. Transbordou e cancelou. Transbordou.

**Lucas Souza:** É, transbordou. E o que que aconteceu depois disso? É importante ou sai da da relevância da plataforma?

**Igor Oliveira:** Ah, eu acho que de alguma maneira pode ser uma visão interessante. Desfecho, pelo menos o desfecho depois do transbordo resolveu ou não?

**Lucas Souza:** Uhum.

**Igor Oliveira:** Porque às vezes

**Lucas Souza:** Até eu tô pensando aqui na na evolução desses agentes, né? O transbordo hoje a gente metrifica no dentro do time pelo pelo nosso dashboard. A gente acompanha vê o que que tá AI assisted ou caiu direto para N3 resolver. Isso vira backlog de melhoria pro agente.

  
  

### **00:40:04**

  

**Lucas Souza:** A ideia é continuar funcionando desse jeito, vai ter essa visão de funil diferente. É, é nesse ponto que eu não não sei se a gente tem essa métrica.

**Igor Oliveira:** Так.

**Lucas Souza:** Acho que é uma métrica mais operacional paraa equipe do que realmente uma métrica para você reportar lá para cima.

**Igor Oliveira:** É, não, mas eu acho interessante porque eu poderia monitorar dos que transbordam quantos são cancelados, por exemplo. E aí eu posso fazer cortar na raiz se for o caso. Eh, nem transbordar. Acho que vale. Eh, bom, beleza. Vamos fechar esse assunto. Gabriel tá com você. Eh, joga no triturador aí do Claudinho, manda no canal. Vamos discutir por lá. Eh,

**Gabriel Mocelin:** Pode deixar.

**Igor Oliveira:** semana que vem, terça-feira, mais ou menos, tudo pronto, implementado. O para liberar o almoço da turma aí,

**Gabriel Mocelin:** Calma lá.

**Igor Oliveira:** que todo mundo tá com fome. O último ponto é Data. Eh, bom, me conta. A gente fez aquele papo semana passada com a Paola e com a Tamires, né, que tava lá.

  
  

### **00:41:13**

  

**Igor Oliveira:** Eh, elas saíram de férias até onde eu entendi. Então, a gente entrou num limbo. Eh, eu não sei quanto que fica com Felipe ou não, mas eu entendi que elas que estão puxando. Eh, alguma coisa andou?

**Gabriel Mocelin:** Так.

**Igor Oliveira:** A minha pergunta é essa.

**Gabriel Mocelin:** Eh, o Felipe propôs três adérios lá. Eh, teve uma uma discussão ali, você, o Aurélio também tavam tavam ali na trad. Duas eh duas delas eu julguei que tá 100%. Eh, e o Cláudio também julou. E uma delas tem um ponto que precisa de um ajuste lá do do Felipe, eh, que que é algum ponto que a gente já tinha conversado em na questão de uma K. e única do light paraa aplicação. E daí a separação, acho que ainda era um pequeno ajuste que precisava ser feito. Eh, eu fiz o levantamento na comparação das plataformas eh e também priorizei e já ataquei uma um ponto, é, que era a questão de leitura do datadog. O pessoal usa bastante coisa ali de data para acessar o datad.

  
  

### **00:42:22**

  

**Gabriel Mocelin:** E daí eu priorizei também porque collections, eh, vai precisar usar, componentes também vai precisar usar. e Loan, que a gente não mencionou, quero fazer um pequeno asterisco. Eles já abriram o primeiro PR ali. Eh, Lan, não, eh, Risk Banking, perdão. Eh, já abriram o primeiro PR ali também vai precisar eh nesse sentido de leitura do datadog. E daí eu tô vendo com o time de observabilidade ali para conseguir as kis e tudo mais. Eh, que é bastante de encontro com o que a Elan precisava. Então essa tarefa ali acabou até passando na frente. Eh, eu fiz a comparação das plataformas, é muito similar o que o que a gente trocou ideia naquele dia, Igor, na sexta passada. Foi sexta passada, não lembro. Acho que foi, né?

**Eduardo Maçan:** Ja.

**Gabriel Mocelin:** E só que a plataforma deles funciona de uma maneira diferente, né? E e aqui eu acho que a gente vai precisar de um se assim, a gente tem que equilibrar a velocidade que a gente quer as coisas e e a urgência ali, porque talvez faça sentido o pessoal fazer um winner se cce ali, eh, para evoluir a plataforma aqui como todo para que a gente consiga atender eles.

  
  

### **00:43:29**

  

**Igor Oliveira:** É, então meu, eu queria muito te ouvir, Orélio também aqui na tua percepção, tá? Mas uma também obviamente todo mundo. Eh, mas que que eu tô na cabeça, tá? E que foi o que eu combinei com eles lá? Eh, primeiro eu senti uma coisa histórica ali do de data versus o mundo, assim, tipo, deita é um mundo, a gente é outro mundo. Fi aquela coisa de, ah, é a plataforma de vocês, a minha plataforma, não sei quê. O Gabriel tava lá, eu falei: "Gente, vocês estão no pronome errado. O pronome é nós, não é nem você, nem eu, tu,

**Eduardo Maçan:** Так.

**Igor Oliveira:** nem, é nós." Plataforma é nossa. Nós vamos fazer essa bagaça funcionar para todo mundo. Eh, cada um com as suas dificuldades, a gente vai se alinhando. Para mim é criar o backlog, ou seja, o que precisa para data operar. Isso eu preciso me contar, eu não sei dizer. Com esse backlog, eu entro para ajudar vocês a priorizar. Aí vamos ver o backlog.

  
  

### **00:44:24**

  

**Igor Oliveira:** A gente conversa junto, o que faz sentido, o que não faz sentido. Fechamos o pacote,

**Aurelio Saraiva:** Eu

**Igor Oliveira:** monta o plano de execução. Plano de execução. Para mim, eu acho que é bem viável e bem factível que data entre com braço, assim como componentes fez. Então aí deita vem, incorpora o time aqui, vira um Tiger team meio meio rápido e a gente cria um plano para executar isso durante dezembro, janeiro, sei lá quando, até quando que vai isso. Mas para mim, esses são os passos. Vocês vêm outro tipo de conduta aqui ou a gente pode seguir com esse

**Eduardo Maçan:** Ah.

**Igor Oliveira:** plano?

**Aurelio Saraiva:** Por mim faz sentido, tá? É assim, cara, a galera ajude, ajuda a adaptar o que precisa aí.

**Igor Oliveira:** É. Pronto. Então, Gabriel, aqui vou te jogar no teu colo de novo. Eh, precisamos do backlog. Que que tá, que que precisa ser feito? E assim, não precisa ir no detalhe, ah, 1000 cards, não. Pega lá 10 temas, grandes temas, temos que resolver, lista e a gente vai sentar aqui e vai falar assim: "Isso faz sentido, isso não faz, faz sentido, não faz." Deita.

  
  

### **00:45:26**

  

**Igor Oliveira:** É isso aqui. Beleza. Beleza.

**Gabriel Mocelin:** О.

**Igor Oliveira:** Ка.

**Gabriel Mocelin:** Boa, porque mesmo que eu peça pro cloud, ele vai trazer uma série de coisas que é como como a plataforma deles funciona. Por exemplo, a deles não é não tem interface com giro, é um pulling que fica batendo a cada 2 minutos ali para ver se tem car de novo e e vai andando. Eh, isso é 1000% necessário paraa entrada dele? Talvez não seja. Então, tem algumas coisas que a gente vai ter que julgar o que é prioritário ou não. E eles também, qual é a dependência de como eles querem funcionar? Eu não me oponho é que a plataforma evolui, por exemplo, para outros gatilhos, seja monitores do datadog vira um gatilho, seja um um um pulling, seja outro gatilho e tudo mais, não acho que isso seja um problema, mas com certeza vai ter coisas que eles vão ter que eles eh eles

**Aurelio Saraiva:** Угуm.

**Gabriel Mocelin:** nós data, vai ter que ser adaptado, vai ter que se adaptar a como a plataforma tá funcionando hoje.

  
  

### **00:46:22**

  

**Gabriel Mocelin:** E daí é aquilo que eu falei, a velocidade e e a urgência deles. Eles querem parar, vão parar de evoluir a plataforma deles e vão ter que entender como que eles se encaixam na nossa

**Igor Oliveira:** Não, a a urgência é nossa também, porque o programa é que reporta e assim, Se, sendo bem sincero, bem transparente, eles não têm nenhum ticket resolvido por selfing hoje de ponta a ponta, então impacto é,

**Aurelio Saraiva:** nem tá em produção.

**Igor Oliveira:** então Amen.

**Aurelio Saraiva:** É, e assim a a questão do do data Dog ali, cara, tem o conector data do é importante, todo mundo vai usar isso aí, não é só eles.

**Gabriel Mocelin:** sim, sim.

**Aurelio Saraiva:** Então assim, a gente vai precisar consultar via e questionável,

**Gabriel Mocelin:** ต

**Aurelio Saraiva:** porque assim, a gente não recebia o web hook. Então a gente já recebe, tá real time, não tem por eu desvolver o negócio aqui, fazer um pole que é um um retrocesso, né, em cima do que a gente tem,

**Gabriel Mocelin:** exato.

**Aurelio Saraiva:** né?

**Gabriel Mocelin:** Eh,

**Aurelio Saraiva:** Então tem que tem que tem que avaliar bem,

  
  

### **00:47:16**

  

**Gabriel Mocelin:** tem uma vantagem só ali deles.

**Aurelio Saraiva:** tá?

**Gabriel Mocelin:** Uma vantagem deles nesse sentido é se tiver algum comentário voltar. Hoje a plataforma aqui ela não fica esperando ali se tem alguma resposta do solicitante e tudo mais. E daí esse pulling deles parece que olha e traz isso. Mas daí a gente pode reduzir um escopo para um pulling que pegue somente isso, sabe?

**Aurelio Saraiva:** É,

**Gabriel Mocelin:** Sei lá.

**Aurelio Saraiva:** mas a gente também não pode pegar via viaook.

**Gabriel Mocelin:** Dá para tentar dá para tentar adaptar ali. Eh, mas é meio é meio assim sem me palavra.

**Aurelio Saraiva:** Uhum.

**Gabriel Mocelin:** meio m\*\*\*\* essa essa questão do gira ali, automação do gira, porque é uma automação do gira, literalmente ser card criado e atende condição XPTO,

**Aurelio Saraiva:** Hum.

**Gabriel Mocelin:** time e tal, faça isso, sabe?

**Eduardo Maçan:** Eu

**Gabriel Mocelin:** É meio m\*\*\*\*

**Aurelio Saraiva:** É,

**Gabriel Mocelin:** trabalhar dessa forma.

**Aurelio Saraiva:** mas vai pelo caminho mais fácil nesse caso aí.

**Gabriel Mocelin:** Beleza.

**Eduardo Maçan:** vou precisar sair correndo aqui.

**Igor Oliveira:** Aqui fechamos. Tem dois pontinhos só.

  
  

### **00:48:10**

  

**Igor Oliveira:** Rápido, Gabriel. Fica contigo.

**Eduardo Maçan:** Так.

**Igor Oliveira:** Valeu, Marcel.

**Gabriel Mocelin:** Tudo, né?

**Igor Oliveira:** Tudo contigo.

**Aurelio Saraiva:** É.

**Igor Oliveira:** Mas assim, divide-se, tá? Escala, pega a o você precisar.

**Gabriel Mocelin:** Não, de boa.

**Igor Oliveira:** Como a Paola tá de volta na semana que vem, p\*\*\*, seria bastante interessante a gente ter o backlog na semana que vem e a gente já discute com ela e aí juntos criamos o a prioridade. Aí, Aurélio, vou te pedir para participar também para ajudar a gente nas técnicas que vai est juntinho lá pessoalmente.

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** A gente pode fechar uma sala lá e ninguém sai até se resolver.

**Aurelio Saraiva:** Uhum.

**Igor Oliveira:** Eh, e beleza, tá bom?

**Aurelio Saraiva:** Tá aí.

**Igor Oliveira:** E fala aí,

**Aurelio Saraiva:** Eu não pode falar. O que eu ponto aí é assim, vamos trabalhar num plano aí, tá? Mas assim, eh, não vou não vamos apegar em fazer o negócio eh tão p\*\*\*, precisamos ser perfeito, precisamos ser assim assado, tá? É melhor, é melhor que data de data este dentro de um negócio não tão bem feito às vezes, só que centralizado, né,

  
  

### **00:49:15**

  

**Igor Oliveira:** Sì.

**Aurelio Saraiva:** do que o esforço de querer trazer perfeito para cá, tá? Eh, é melhor centralizar nesse momento e depois, claro, não vou criar duas soluções apartadas, né? Mas eh eh se a gente precisar fazer algumas coisas customizadas para ele, só para centralizar, é melhor centralizar esse momento e depois resolver, né? como débito técnico.

**Igor Oliveira:** Maravilha. Com Gabriel,

**Gabriel Mocelin:** Combinado.

**Igor Oliveira:** criação de backlog, com Igor, criação da reunião pra gente discutir lá em presencialmente, tá? Eu boto quem quiser. Component.

**Gabriel Mocelin:** Tá falando que o teu trabalho é só criar uma agenda no MIT. É isso mesmo. E eu que vou pegar o a parte já.

**Aurelio Saraiva:** Pera aí, Claude, queria agend do Igor. Igor, não tem mais nada para você fazer agora.

**Igor Oliveira:** O meu trabalho é pedir pro Claude criar agenda. O seu trabalho é pedir pro Claude criar o backlock.

**Lucas Souza:** Yeah.

**Gabriel Mocelin:** Beleza, fechado.

**Igor Oliveira:** O Mas aí para fechar a component. Vocês estão com a gente até quando?

  
  

### **00:50:07**

  

**Igor Oliveira:** Eh, que que vocês combinaram aí com Maçan? Vocês têm alguma visibilidade? Ó, CL já esquivou comigo não.

**Gabriel Mocelin:** Te vira.

**Lucas Souza:** Ó, tá bonetou, mas a gente a princípio não tem nenhum. Eu é, vou, mas eu não, por enquanto, não tinha essa visibilidade de do que acontece daqui paraa frente em questão de squad, tá? Voltamos aos aos ritos normais de components,

**Gabriel Mocelin:** Так.

**Lucas Souza:** melhorias dos agentes, eh demandas que vem de trust, vem de de fraude risk ali paraa gente trabalhar.

**Gabriel Mocelin:** Так.

**Lucas Souza:** E a nossa ideia é puxar na sequência a alguns estudos para pensar nesses outros gatilhos da plataforma ou começar a olhar um pouquinho pro data doog para ver se a gente consegue encontrar um caminho para facilitar ali a vida do Gabriel no na hora que for considerar esses outros gatilhos pra plataforma.

**Igor Oliveira:** Bom, então a gente usa vocês como braço aqui eventual de de da instrumentação. É isso que você tá falando?

**Lucas Souza:** É, eh, não, não é exatamente da instrumentação. Ah,

**Igor Oliveira:** É depois da instrumentação

**Henrique Luiz Sousa:** Не.

**Lucas Souza:** isso é é uma a instrumentação, o Gabriel vai tá tocando aqui. A gente tá já pensando em a na outra melhoria, que é a outra fase da plataforma, né, que a gente tinha comentado de ter outros gatilhos além do gira.

**Igor Oliveira:** é de verdade, tá bom?

**Lucas Souza:** Isso.

**Henrique Luiz Sousa:** Uhum. É, a a gente tem já um self healing que que os meninos fizeram ali, que tá parcialmente no cloud, parcialmente na na plataforma. E aí eu a ideia é fazer um estudo em cima disso de como a gente leva pra plataforma.

**Igor Oliveira:** Combinado? Então vocês trabalham na na observabilidade como gatilho, certo? E a gente trabalha na instrumentação da absorbilidade básica da plataforma. Tá bom? Vamos embora. Eh, é isso. Vamos saber.

**Lucas Souza:** Bora

**Henrique Luiz Sousa:** Partiu.

**Igor Oliveira:** Valeu, turma.

**Aurelio Saraiva:** Alô, gente.

**Igor Oliveira:** Até a próxima.

**Gabriel Mocelin:** Isso.

**Aurelio Saraiva:** M.

**Gabriel Mocelin:** Valeu, gente.

**Henrique Luiz Sousa:** Valeu,

**Gabriel Mocelin:** É nós.

  
  

### **A transcrição foi encerrada após 01:04:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
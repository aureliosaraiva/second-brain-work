# **ð Observações**  

 dez. 1, 2026

## **Guilherme / Aurelio**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Guilherme Moreira](mailto:guilherme.moreira@creditas.com.br)

Anexos [Guilherme / Aurelio](https://calendar.google.com/calendar/event?eid=NGY3NXI2MzhjaDU4OHRyOTgxdHRqdG1qbXUgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?usp=drive_web&tab=t.7pgfkskknouc) 

  
  

### **Resumo**

Revisão arquitetural alinhou a extinção do serviço Colaterals e a redução de microsserviços para simplificar a operação  
  
**Análise de falhas arquiteturais**  
Problemas críticos na jornada de CCB mãe foram mapeados e discutidos. O serviço Long recuperará a regra de validação para a baixa do gravame.  
  
**Extinção e unificação de serviços**  
O serviço Colaterals será extinto e unificado com Asset. A reestruturação visa diminuir a complexidade do ecossistema e a carga cognitiva.  
  
**Redução de microsserviços estratégicos**  
Cerca de 260 aplicações serão desativadas com a migração para otimizar o desenvolvimento. Prioridades foram definidas para resolver problemas de Gravame e BSP Contract.

  
  

### **Decisões**

## **Alinhada**

  - **Centralização das regras de baixa de gravame** A regra de liberação de baixa no gravame será retornada para o serviço Long, mantendo o BSP Colateral como um serviço orquestrador simples.
  - **Unificação do serviço de colateral com asset** O serviço de colateral será descontinuado e unificado em um único serviço de asset.
  - **Reestruturação dos serviços Long Restruct e Servicing** O serviço Long Restruct será extinto e a gestão de contratos do Servicing passará para o Long, mantendo uma aplicação separada apenas para parcelas.
  - **Redução do ecossistema de microsserviços** O ecossistema será reduzido para aproximadamente 250 aplicações para diminuir a complexidade e a carga cognitiva do desenvolvimento.
  - **Descontinuação e migração do BSP Contract** O serviço BSP Contract será descontinuado e sua infraestrutura migrada para a Fintech.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Analisar Servicing: Investigar o contexto e os requisitos atuais relacionados ao serviço Servicing para definir os próximos passos.
  - \[O grupo\] Organizar tarefas: Mapear e dividir as atividades do projeto no canal de comunicação para estruturar o trabalho de descontinuação de serviços.

  
  

### **Detalhes**

**Análise de Falhas na Arquitetura da CCB Mãe, BSP Contract e Gravame**: Guilherme Moreira e Aurelio Saraiva discutiram o mapeamento inicial de problemas críticos na jornada de CCB mãe ([00:03:59](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.uy3lij6bpf4)). Aurelio Saraiva apontou falhas arquiteturais, incluindo o BSP Contract operando de maneira inadequada no fluxo de assinatura e gerando desembolsos sem a anuência do garantidor ([00:04:54](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.4t5780nzndee)). Adicionalmente, foi identificado um problema no Gravame, onde ocorrem baixas no gravame antes da quitação total do contrato e da CCB mãe. Aurelio Saraiva propôs que o serviço Long recupere a regra de validação para a baixa do gravame, enquanto o serviço subordinado atue apenas de forma orientada a eventos e tentativas ([00:06:08](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.7l2dnwhk0wz8)). Guilherme Moreira relembrou que a correção inicial havia sido iniciada em colaterais antes de migrar para Long ([00:07:06](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.1xhslnltddt8)).

-----

**Extinção do Serviço Colaterals e Unificação com Asset**: Guilherme Moreira relatou problemas operacionais e de transferência de conhecimento no serviço Colaterals, decorrentes da saída de equipe e restando apenas Reginaldo no grupo de suporte ([00:08:13](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.gmqxfcix78wn)). A esteira de Auto Loans apresentava falhas por atrelar o colateral apenas à CCB mãe ou grupo, omitindo as CCBs filhas e gerando refluxo nas cessões. Aurelio Saraiva esclareceu que o serviço Colaterals será extinto e unificado com Asset, formando um único serviço unificado ([00:09:27](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.3sx4xgj1dj0e)). Ficou estabelecido que o time responsável não precisa dominar o processo detalhado de gravame, pois a regra principal residirá em Long, mantendo o BSP Colateral e serviços adjacentes como executores simplificados ([00:10:32](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.jjb218fgzq1s)).

-----

**Reestruturação do Pós-Originação, Long Restruct e Servicing**: Guilherme Moreira levantou dúvidas sobre o futuro das conversas de pós-originação e o destino de Long Restruct. Aurelio Saraiva explicou que Long Restruct deixará de existir, sendo substituído por uma estrutura centralizada alinhada com as diretrizes mapeadas por Edu ([00:13:30](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.6th5ck7105wt)). Em relação a Servicing, Aurelio Saraiva indicou que a aplicação será enxugada, separando a gestão de parcelas da gestão de contratos, sem a criação excessiva de microsserviços ([00:14:41](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.rvwrfb20l0jc)). Guilherme Moreira ressaltou a necessidade de preservar o histórico de renegociações para fins de auditoria, conforme apontado por Rafa Macedo, exigindo um destino para esses dados, assim como a remoção de dependências diretas de fundos em Long e Servicing ([00:15:44](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.pjaem4xriv13)).

-----

**Estratégia de Redução de Microsserviços e Carga Cognitiva**: Aurelio Saraiva detalhou que a redução de microsserviços visa diminuir a complexidade do ecossistema e a carga cognitiva de desenvolvimento para equipes reduzidas com o uso de inteligência artificial ([00:20:58](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.rovgccn3ov1w)). Estima-se a desativação de aproximadamente 150 serviços com a migração de Auto Loans e seguros, cerca de 30 serviços legados de consignado, e 80 serviços de benefícios vinculados à reestruturação de antecipação de salário, totalizando uma redução para cerca de 250 aplicações ativas ([00:22:22](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.49rwqcdkqm05)). Guilherme Moreira comentou sobre a ineficiência de manter dezenas de serviços para operações simples de adiantamento ([00:23:34](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.t2pkzvm64z33)).

-----

**Próximas Prioridades e Migração do BSP Contract para Fintec**: Aurelio Saraiva determinou que as execuções de melhoria ocorrerão de forma ponta a ponta, priorizando inicialmente a resolução dos problemas de Gravame e, em seguida, a reorganização do BSP Contract para assegurar a consistência na geração de contratos de CCB mãe. Foi pontuado que o BSP Contract está sendo migrado de infraestrutura para a Fintec, mantendo o código inalterado. Guilherme Moreira e Aurelio Saraiva encerraram o alinhamento com a definição de acompanhar o desdobramento das tarefas por canais de comunicação ([00:24:40](https://docs.google.com/document/d/1HJWx9OE1RZs4zLx3eZk-xQoEp9bC9Tr6MgRTVLEOAAs/edit?ouid=108913238464406425154#heading=h.s3ttg4uo6noq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=saxUkWxrLo8rrtpaTQBkDxITOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 1, 2026

## **Guilherme / Aurelio - Transcrição**

### **00:03:59**

  

**Guilherme Moreira:** Opa.

**Aurelio Saraiva:** E aí,

**Guilherme Moreira:** E aí, Orel? Tudo bom,

**Aurelio Saraiva:** beleza?

**Guilherme Moreira:** cara?

**Aurelio Saraiva:** Tudo bom, cara? Desculpa atras, eu orei para pegar minha filha no colégio.

**Guilherme Moreira:** Imagina. Tranquilo.

**Aurelio Saraiva:** E aí eu troquei, chamei pra gente trocar uma ideia já para a gente ver esse negócio da receber, né?

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** Eu não sei até onde se você se você já tinha avançado alguma coisa nesses problemas todos aí na investigação ou quanto que que você tá

**Guilherme Moreira:** Não, não tive tempo, cara. Eu tô acompanhando a iniciativa. Eu sei que vai rolar uma espécie de força tarefa ali de um pente fino n toda a jornada de CCB, né? CCB mãe. E aí eu tô encarando como parte desse trabalho até agora. Mas mergulhar nesse tema a fundo, eu comecei de fato hoje ali,

**Aurelio Saraiva:** Uhum.

**Guilherme Moreira:** porque também tô bem bem absorvido ali no contexto de reestruturações e de vocês então eu tô equilibrando os pratos aí.

**Aurelio Saraiva:** Ah, entendi. É, eu acho que a ideia é a gente dar uma olhada no pente fino completo aí no todo,

  
  

### **00:04:54**

  

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** né? Eu comecei um mapeamento ali, né? Então, depois se você quiser olhar aquele olhar o documento lá, não aquele último que eu mandei da do Long ali, mas existe um outro que eu mandei que é um compilado de tudo que existe desde o começo da iniciativa, né? Vale dar uma olhada ali. Mas eh eu acho que, cara, acho que os principais aqui é a gente tentar entender eh corrigir

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** alguns erros de algumas falhas de arquitetura no meio do caminho aí, né, que foram vai e voltas aí, né, tão gerando problemas aí, né? Eh, eu acho que assim são dois pontos para mim cruciais ali, né, que eu tenho identificado, tá?

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** Um é BSP Contract, né? Eh, o fluxo ali tá meio mais ou menos, né? Eh, deveria conseguir gerenciar melhor CCB mãe, né, pro fluxo da assinatura e parece que não tá funcionando tão bem, né? Inclusive,

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** tá gerando até gerou até desembolso sem a assinatura do garantidor, né?

  
  

### **00:06:08**

  

**Guilherme Moreira:** É, eu soube sobe

**Aurelio Saraiva:** Muito bom isso. Eh, e aí a gente tem um outro ponto ali que é o Gravame, que tem vários pontos sendo sendo feito também, né? Esse talvez seja mais grave, que é a gente tá desbolçando, tem gravando e tá e tem um momento que a gente tá dando

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** baixa no gravando sem o contrato daquitada.

**Guilherme Moreira:** É sem o cartão, né? Sem a CCB mãe inteira. A jornada dela ter terminada.

**Aurelio Saraiva:** Isso é aí que tá sem receber muito, sabe? E aí por isso que por isso que é o meu ponto l daquele daquele item,

**Guilherme Moreira:** M.

**Aurelio Saraiva:** né? Eu acho que a gente tem que devolver para long a regra de pode não pode ir de abaixo no gravame, né? Eh, coláeral até a até entendito ao ponto ali, né? Assim, por mim eh, daria para deixar colátero, sabe? Eh, batendo lá no banquinho para fazer o a baixa, né? A baixa do gravame,

**Guilherme Moreira:** Sim,

**Aurelio Saraiva:** né?

  
  

### **00:07:06**

  

**Aurelio Saraiva:** Mas só que assim, ele é um serviço burro que ele no máximo ele tá orquestrando retra, sabe? tentativas escutando eventos,

**Guilherme Moreira:** sim.

**Aurelio Saraiva:** né? Tipo, quem decide se pode ou não pode ainda deveria ser long, né? Long deveria ter a regra desse processo, né?

**Guilherme Moreira:** Uhum. É, mas lembra que antes não existia isso nem em Lan, tá? Era o próprio BSP quem quem se autogerenciava ali, até escutando eventos de LAN.

**Aurelio Saraiva:** O quê? O o BSP colatero.

**Guilherme Moreira:** Isso aí. A primeira interação da correção desse problema foi isso nascer em coláteros.

**Aurelio Saraiva:** Uhum.

**Guilherme Moreira:** Aí agora a gente tá indo paraa lua ali.

**Aurelio Saraiva:** Entendi.

**Guilherme Moreira:** O que beleza.

**Aurelio Saraiva:** Eh, é, eu acho que acho que ficaria melhor centralizar as regras ali, sabe? As regra sobre o contrato, né? O que que deveria que deveria dar baixa,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** não dar baixa, liberar, né? É mais fácil da gente, porque esse CCB mãe, cara, ele tem um monte de componente envolvido e cada vez que a gente coloca uma regrinha espalhada em algum local, eh a gente perde visibilidade do que que realmente tá fazendo o negócio, né?

  
  

### **00:08:13**

  

**Guilherme Moreira:** Sim. Uhum.

**Aurelio Saraiva:** E aí eu queria me queria concentrar em dois componentes só, né? Basicamente concentrar no BSP contra que tem o fluxo de assinatura, né? E concentrar no no Longs, né? que é o a representação do da do empréstimo, né? A ilha eh BRP Colateral, cara, é um serviço burro que apenas deveria fazer a a baixa e registrar o processo, seja da baixa ou registrar o gravame, né? E o banquinho lá com a parte burocrática B3, né? Que tem envolvido, né? De resto, cara, deveria ser tudo gerenciado por aí, né?

**Guilherme Moreira:** Entendi. M.

**Aurelio Saraiva:** Você vê alguma algum ponto aí na sua experiência aí?

**Guilherme Moreira:** Hã, eu acho que o que me preocupa ou que eu tenho de para considerar assim é até fora de código e meio fora de arquitetura também, tá? Eh, mas é o seguinte, primeiro é o KTLO disso é um problema que hoje eu vi que acabou acontecendo em Coláteras. Os coláteras é um serviço que tava sem aler assim o time inteiro de, acho que o nome do time era Collaterals também ou era Repossession, algo assim.

  
  

### **00:09:27**

  

**Guilherme Moreira:** Foi, teve um desband, a gente não tem,

**Aurelio Saraiva:** Угуm.

**Guilherme Moreira:** acho que nenhum remanescente mais aqui das pessoas, só o Reginaldo. E aí essa esteira nova de Auto Lons, ela tava dando muito problema no na hora de atrelar o coláter ao empréstimo, porque ele tava ficando atrelado, por exemplo, só a CCB mãe, não ou só Group e não tava ficando atrelado aí CCBs filhos. E aí isso causava muito refluxo na hora de fazer sessão, tá? a gente ainda tem uns problemas assim do contrato ele dele demorar para o Gravame ficar no coláteral ou para o colateral ficar em todos os contratos ele ser cedido.

**Aurelio Saraiva:** Vai,

**Guilherme Moreira:** Mas aí como consequência disso,

**Aurelio Saraiva:** vai.

**Guilherme Moreira:** né, o time de long management assumiu time o rapid col collaterals, então são os maintainers ali do projeto, mas ninguém ninguém entende de fato aquele negócio. Угуm.

**Aurelio Saraiva:** É, a gente vai, a gente vai matar o o serviço colátero, tá? Então assim, tinha um outro fórum que a gente tava discutindo e a gente vai unificar ele com asset, né?

  
  

### **00:10:32**

  

**Aurelio Saraiva:** Eh, então vai ser só um único serviço de asset mesmo, né? E aí dentro eu tenho eu tenho de certa forma um asset, né? que é um, em casa, um colátero, que ele tá amarrado a um contrato, não posso fazer nada com ele, né? Eh, outro processo, mas eu acho que isso vai ficar para um segundo momento, mas só para você saber que porque no final,

**Guilherme Moreira:** Sim.

**Aurelio Saraiva:** cara, o serviço é é a mesma coisa, né? E a gente dividiu e não faz muito sentido, né?

**Guilherme Moreira:** Uhum. Boa. Aí chegando onde onde eu quero chegar assim, eh, boa. Acho que tirar coláeral dessa esteira vai reduzir um pouquinho desse problema, dessa barreira de entrada, mas o pessoal ainda não conhece muito de gravâ de eh ou de baixa do próprio Gravame também, né? E aí a gente vai precisar fazer um trabalho para eles conseguirem dar suporte nisso ou dividir que essa parte vai ser trabalho de um outro time que eu não sei qual é.

**Aurelio Saraiva:** Então, mas é que tá, o time não precisa saber conhecer o processo de gravame.

  
  

### **00:11:30**

  

**Aurelio Saraiva:** Esse que é o ponto, né? Isso que eu tô tentando tirar essa complexidade de colateral, né?

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** Inclusive tirar essa complexidade de long, né? Eh, cara, longizado e eu preciso dar baixa no gravam. Como que é o processo de dar baixa gravando? Eu não preciso saber isso. Tá uma regra lá em long, ele segue o fluxo, né? Quem quem faz o fluxo de de baixa, né? Eh, é o BSP colateral, né?

**Guilherme Moreira:** M.

**Aurelio Saraiva:** E aí? Eh, eh, deixar o serviço pro BSP colar. um pouco mais eh cru em termos de regras, né? Eh, que ele só recebe uma requisição, executa o processo e devolve o resultado, né? Claro, não é não é instantâneo síncrono, né? Eh, acaba sendo assíncrono, né?

**Guilherme Moreira:** Mhm.

**Aurelio Saraiva:** Mas no final fica mais fácil para quem para quem tá gerenciando gerenciando longs aí, né? E e o próprio componentes em si, né? E aí essa parte do gravame a gente vai deixar com quem tá assumindo a parte de de bank, né?

  
  

### **00:12:30**

  

**Aurelio Saraiva:** Ou seja, né? Deixar o serviço mais cru ali,

**Guilherme Moreira:** Entendi.

**Aurelio Saraiva:** né? Ele na verdade ele vai ser só um adapter, né?

**Guilherme Moreira:** Isso aqui é é o que Colateras faz hoje,

**Aurelio Saraiva:** É.

**Guilherme Moreira:** né? Plugar no momento da quitação e avaliar não só o contrato, mas todo o arranjo em volta dele, né? contrato Luan Group e o cartão de crédito

**Aurelio Saraiva:** Sim. É. E aí?

**Guilherme Moreira:** tem.

**Aurelio Saraiva:** E aí isso deve simplificar para quem tá dando manutenção nesse nesses contextos aí, né?

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** Acho que não precisa se preocupar com eh como que funciona o gravâo da baixa no gravâo, né?

**Guilherme Moreira:** Sim. É só de tá em Lu, eu acho que já vai dar uma simplificada pra galera. Então,

**Aurelio Saraiva:** Sim.

**Guilherme Moreira:** boa. Hum.

**Aurelio Saraiva:** Tem outra coisa mais aí que você vê?

**Guilherme Moreira:** Aí, cara, é um ponto que eu eu mesmo tô tendo muita dificuldade quando tem conversas de fazer as coisas em pós originação, que é antigamente, ou antes, pelo menos de 2026, existiam muitas conversas de assim, qual que vai ser o futuro de service?

  
  

### **00:13:30**

  

**Guilherme Moreira:** a gente vai matar e quebrar esse serviço ou l vai morrer e aí vai para lan restructor esse contexto. Agora já se fala que restructuring é que vai morrer. Tá entendendo onde eu quero chegar?

**Aurelio Saraiva:** Aha. Sì.

**Guilherme Moreira:** E aí a gente tá falando agora de que, por exemplo, esse negócio vai ser parte de LOA. Então,

**Aurelio Saraiva:** Uhum.

**Guilherme Moreira:** estamos definido, tá definido que, por exemplo, La, então vai continuar nessa esteira de vai continuar sendo a porta de entrada ali para após a originação e Aí,

**Aurelio Saraiva:** Eh, sim. Eh, Long, eh, é a representação do da entidade eh do empréstimo, tá? E dentro da da CR, todo o ciclo de vida do empréstimo tá gerenciado pela pela Lon, tá? Long R deixa de existir, tá? Eh, e passa a ser o serviço de eh não lembro agora o nome. Tem que ver lá o Edu, o que que o Edu tinha visto lá. Mas é o long restruct eh acho que ele acho que seria collection platform alguma coisa assim acho que centralizado ali,

  
  

### **00:14:41**

  

**Guilherme Moreira:** Hum. Tá.

**Aurelio Saraiva:** não lembro agora exatamente, tá? Mas assim, long restruct deixa de existir, tá? A gente deve dar uma enxugada nesse processo.

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** Servicing é o que a gente tem menos divisibilidade ainda, tá? esse eh eu não tenho certeza se quebrar em vários serviços, tá? Eh, ou se a gente reescreve a aplicação, mas eh apenas enxugando uma parte, no máximo, eu assim, eu não quebraria um monte de microsserviço, sabe? E sim,

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** eh, talvez vá separado toda a parte de gestão de de stalment, né? Separado de gestão do contrato. Aí gestão do contrato passa a ser só long, né? Não tem mais service, né? E e tal. E aí um outro serviço só para ter a parte de de stalment mesmo, que é essa parte que no final do dia eh tem um processamento absurdo aí de de bet, né? Eh eh billing já tá separado, né? Então teoricamente eu não vejo mais tanta coisa para separar em services, não, tá?

  
  

### **00:15:44**

  

**Aurelio Saraiva:** Eh em si é que tem muita coisa misturada ali hoje por causa que tem o o o portal lá, o MDOD service, né? Misturado junto com as rotas, né? Eh, e sei lá, me parece que às vezes aí tem a calculadora de service tá saindo lá também agora, né, logo logo, né? Eh, então assim, não vai sobrar muita coisa lá, né? A gestão do contrato vai para long, né? O que vai sobrar é stalmit. E aí stalmit é uma outra aplicação só para stalmit, eu acho. Não sei, eu pelo menos eu não vejo tantas grandes mudanças ali claro, é uma mudança grande de escrita, né?

**Guilherme Moreira:** Uhum. É, eu vejo além disso, só pensando em alto nível, tá? Não é não é nem o o foco principal aqui, mas reestruturação tem uns requisitos específicos ali que hoje a gente guarda, por exemplo, um retrato do histórico de renegs ali dentro de servicing também. Isso nasceu primeiro lado, depois em Lestructuring, né? Aí a gente foi mantendo retrocompatibilidade e o Rafa Macedo já falou da importância disso para fins de auditoria.

  
  

### **00:16:50**

  

**Guilherme Moreira:** Então acho que parte do esforço vai ser desidratar esse histórico também para outro lugar. Além disso, tem tem uma perninha de fundos ali que ainda precisa, que ainda existe em servicing, que é uma espécie de dependência ali.

**Aurelio Saraiva:** Isso. Isso a gente deveria ter remover a dependência tanto de long, né, quanto de service de qualquer coisa relacionada a fundo, né?

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** Eh, eu acho que a gente pode ter ali o quem que é o er do daquele contrato, né? Eh, mas a gente deveria tentar tirar essa dependência o máximo possível, né? Eh, cara, é só gestando contrato. Quem entra a gerência no fundo não não interessa muito, né?

**Guilherme Moreira:** Não, exato, exato, exato. Mas aí era mais nesse ponto assim do todas essas conversas de mudança, de refector, que eu acho que tão tendo um foco diferente, né? ficar um pouco em segundo plano ali com mudança de tanta gente e de tanta maneira de desenvolver que que aí ficou difícil ver o horizonte para tomar essas decisões assim, sabe? Mas Dad.

  
  

### **00:17:59**

  

**Guilherme Moreira:** que então vai ter um lugar ainda.

**Aurelio Saraiva:** Uh.

**Guilherme Moreira:** Eu acho que a gente pode seguir sim dando esse contexto todo.

**Aurelio Saraiva:** Sì.

**Guilherme Moreira:** Eu tô falando isso porque, por exemplo, semana passada foi se falado de essa parte de reestruturação começar em servicing, sabe? E aí eu não sabia o futuro de servicing para falar: "Ó, isso é uma boa ideia, isso é uma má ideia".

**Aurelio Saraiva:** É, então também não começar em serv é meio complicado, mas eh eu vou eu vou dar uma olhada para ver o que que tá falando nessa parte aí,

**Guilherme Moreira:** Угу.

**Aurelio Saraiva:** tá? Service, mas assim sobre long, cara, eh, long a gente deve manter aí, tá? Então, cara,

**Guilherme Moreira:** Так.

**Aurelio Saraiva:** o máximo que talvez pode acontecer mais paraa frente com Lon, tá? Eh, é apenas ser renomeado ao serviço, tá? Porque pode ser que ele abranja mais coisas, como por exemplo, seguros e outras coisas que não ser já necessariamente só, mas assim, isso são só ideias por enquanto, né? Mas que nem o L application, né?

  
  

### **00:18:54**

  

**Aurelio Saraiva:** Llecation tem seguros também, né? Só que tá lá como longs, né? Era para renomear o serviço para application, mas só que o esforço de renomear é alto, né? E e não vai trazer um ganho tão grande nesse momento pra gente.

**Guilherme Moreira:** Putz. E logo low application logo acho que é um dos maiores aqui, né? Ou pelo menos é um dos mais cordas assim.

**Aurelio Saraiva:** É o agora agora é o de mais cor porque até então ele não era tão core assim até consignado e autoec novo, né?

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** Ele não era tanto tão tão importante, né? Agora se dá qualquer espirro lá já parou a operação. Mas tudo bem,

**Guilherme Moreira:** É o Becov.

**Aurelio Saraiva:** eh faz parte do processo,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** né? Assim,

**Guilherme Moreira:** Sim.

**Aurelio Saraiva:** ainda mesmo com a sua volometria aí, cara, ainda não considera serviço crítico pra gente. A volometria ainda é extremamente baixa comparando baseline de mercado, né?

**Guilherme Moreira:** Sim,

**Aurelio Saraiva:** Então,

**Guilherme Moreira:** sim,

**Aurelio Saraiva:** eh, dá para escalar muito a aplicação ainda.

  
  

### **00:19:50**

  

**Guilherme Moreira:** boa. E aí, cara? Eu acho que beleza. Acho que dá pra gente seguir na linha do que se desenhou ali. Aí é decidir se vai ser feito via Loan mesmo, dentro de Loan ou se Loan vai orquestrar colaterals.

**Aurelio Saraiva:** Uhum. É,

**Guilherme Moreira:** Dado que vai matar colateral,

**Aurelio Saraiva:** então tô pensando,

**Guilherme Moreira:** né? Se o plano é matar,

**Aurelio Saraiva:** é, tô pensando talvez tirar o colátero daí já porque a gente vai matar ele, né? E aí a gente volta para esse tema quando a gente voltar para Asset, né?

**Guilherme Moreira:** certo?

**Aurelio Saraiva:** Acho que tentar não colocar mais coisa dentro do colátero, porque esse sim, esse com certeza a gente eh vai unificar.

**Guilherme Moreira:** Uhum. Tá. Última aí pergunta, então essa toada de matar serviços e encerrar. Isso aí é mais pra gente conseguir consertar consertar entre aspas, né? Muita aspas aqui conseguir equalizar um pouco mais a lei de cono dos serviços, né? Dado que mudou tanto squad, mudou tanta gente ou é algo numa linha só de ter menos microsserviços mesmo?

  
  

### **00:20:58**

  

**Aurelio Saraiva:** Eh M. Eu nunca penei, passei, parei para pensar na lei de c\*\*\*, tá? Esse a redução assim,

**Guilherme Moreira:** É que isso isso sumiu assim, tá?

**Aurelio Saraiva:** isso acaba acaba se relacionando um pouco, tá? Mas a a o meu mindset é de matar serviço, diminuir o ecossistema e reduzir complexidade de carga cognitiva do desenvolvimento, tá? A gente tem muito os serviços fragmentados, né? Eh, cada um fazendo um pedacinho de da mesma coisa, né? E isso meio que tá espalhando, né, cara? a gente tem um maxistema. A gente não precisa de 500 aplicações, sabe? Não, não tem justificativa para isso. O time cada vez menor, porque a gente consegue entregar cada vez mais coisas com eh com IA, né? Então assim, quanto mais microsserviço eu tenho,

**Guilherme Moreira:** M.

**Aurelio Saraiva:** mais complexo, tá? Vai ser gerenciar isso, tá? Eh, e não só isso, tá? mais complexo eu é é eu orquestrar uma tarefa de em múltiplos repositórios ao mesmo tempo, sabe? Então, eh, por exemplo, cara, tem uns casos muito bons de sucesso aí que eu tenho acompanhado, cara, eh, empresas que estão usando, não é o caso que a gente vai usar múltiplos monorpers de cotlin, né, mas assim, cara, projetos que são em cotlin, né, e são múltiplo monorpers e aí el consegue gerenciar tudo de uma vez só, né?

  
  

### **00:22:22**

  

**Aurelio Saraiva:** Hoje a gente tem tantos repositórios aqui, tantos points diferente, com de configuração de lá, configuração para lá, SQS diferente, banco d'á diferente, cara, que no final do dia eh nem a gente entende. Imagina pedir para ir a entender.

**Guilherme Moreira:** Uhum. É originação mesmo. Eu me perco ali.

**Aurelio Saraiva:** Então, a gente tá reduzindo para caramba, tá? Então, só para ter uma ideia, a gente tem eh quase 150 serviços que vão morrer aí, né?

**Guilherme Moreira:** Caraca.

**Aurelio Saraiva:** eh com a migração de autoat, né, que já tá no finalzinho ali e seguros, né, aí eh consignado, tombando últimos contratos ali para long também, tá? A gente deve matar mais uns 30 serviços também que se relacionado a a consignado do ecossistema antigo, tá?

**Guilherme Moreira:** H

**Aurelio Saraiva:** Aí a gente vai eh reestruturar eh antecipação de salário também. E isso aí vai fazer com que a gente mate o restante dos outros 80 serviços de benefícios. Ou seja, cara,

**Guilherme Moreira:** Hum.

**Aurelio Saraiva:** eh deve enxugar aí, né? E e ir para o quê?

  
  

### **00:23:34**

  

**Aurelio Saraiva:** 250 aplicações, mais ou menos.

**Guilherme Moreira:** Pô, 80 serviços para rodar aquele antecipo de uma parcela a juro zero é complicado.

**Aurelio Saraiva:** É, é ridículo, é muito, muita coisa.

**Guilherme Moreira:** Uhum. Uhum.

**Aurelio Saraiva:** Então assim, a gente deve seguir aí para 250 serviço, tá? Eh, dá para reduzir mais ainda, tá? Mas eh esse é o que a gente tem mapeado até o momento. Eh,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** fora home, que é assim, a gente tem que fazer a migração, vai demorar, né? E autofim também, né? que daria para matar mais alguns também. Mas a gente vai deixar para depois também. Então assim, eh eh essa questão de diminuir diminui a quantidade de serviço, ela tá muito relacionada com a carga cognitiva e a complexidade que a gente criou, tá?

**Guilherme Moreira:** Beleza.

**Aurelio Saraiva:** Tá? E aí sim, uma vez que a gente faz isso, a gente consegue organizar organizar os times melhor por contexto, né? também

**Guilherme Moreira:** Uhum. Não, quando eu eu vi que assim a a minha alternativa para resolver os problemas em colateral quando acontecia, quando não achava lá o colateral, era o time assumir o rap de coláter porque não tinha, não existia mais um time dono daquilo ali.

  
  

### **00:24:40**

  

**Guilherme Moreira:** Eu falei: "Nossa senhora, complicou aqui". Mas beleza, então Arximos passos. Então, a ideia é que isso vire um backlog ali para as pessoas, os staffs ali do canal. Isso vai pros times.

**Aurelio Saraiva:** Eh, eu acho que a gente vai executar de ponto a ponto, tá? Eu acho que não vai para time nenhum,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** tá?

**Guilherme Moreira:** Boa.

**Aurelio Saraiva:** Tá.

**Guilherme Moreira:** E e não vai ser em 4 meses também.

**Aurelio Saraiva:** Eu acho que a gente vai não vai ser 4 meses, né? Eu acho que a gente tem que colocar para processar ali, tá?

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** Eh, eu acho que esse ponto da do Gravam,

**Guilherme Moreira:** Угуm.

**Aurelio Saraiva:** eu acho que é um ponto importante para sair já de cara, já tentar organizar isso e aí depois ir pra parte de de BSP contract, né, que é reorganizar o serviço para gerar os contratos CB mãe de forma mais consistente, né? Eh, ali dá um tempinho ali porque o time tá migrando paraa Fintec. Tá, então a gente tá descontinuando o serviço BSP contract,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** né? E ele foi migrado para Fintec,

**Guilherme Moreira:** Hum. Caramba.

**Aurelio Saraiva:** tá sendo que ele tá lá e não faz sentido, né? O serviço é o mesmo ainda, tá? Não, não mudou nada de código,

**Guilherme Moreira:** Uhum.

**Aurelio Saraiva:** tá? Eh,

**Guilherme Moreira:** Só infra.

**Aurelio Saraiva:** só tá mudando mudando a infra de de um band pro outro, né?

**Guilherme Moreira:** GTA tá certo.

**Aurelio Saraiva:** Fechou? Acho que é isso. A gente vai se falando no canal ali, a gente meio que tentar quebrar as tarefas e a gente se organizar.

**Guilherme Moreira:** Tá bom. Fechado. Então, valeu aí, Aurélio.

**Aurelio Saraiva:** Ó, Moreira.

**Guilherme Moreira:** Obrigado pelo tempo,

**Aurelio Saraiva:** Tchau,

**Guilherme Moreira:** cara.

**Aurelio Saraiva:** tchau.

**Guilherme Moreira:** Valeu,

  
  

### **A transcrição foi encerrada após 00:26:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
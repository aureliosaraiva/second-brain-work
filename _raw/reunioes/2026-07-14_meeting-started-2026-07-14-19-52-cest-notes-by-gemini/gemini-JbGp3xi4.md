# **ð Observações**  

 jul. 14, 2026

## **Reunião em 14 de jul. de 2026 às 19:52 CEST**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?usp=drive_web&tab=t.ch0at68ee510) 

  
  

### **Resumo**

Revisão estratégica da migração de plataforma, resolução de gargalos operacionais e reestruturação da capacidade técnica do time.  
  
**Atritos com prestador operacional**  
Decidiu-se manter o administrador atual apesar das falhas operacionais recorrentes, priorizando a melhoria do serviço em detrimento da substituição imediata.  
  
**Escopo e riscos técnicos**  
O projeto de migração enfrenta entraves críticos devido à falta de sincronização em tempo real com o sistema de cessão de crédito. Essa falha de integração gera inconsistências financeiras graves que ameaçam a integridade dos dados operacionais.  
  
**Recursos e planejamento futuro**  
A equipe será reforçada com 2 novos colaboradores para balancear a entrega de tecnologia. O planejamento será revisado para priorizar demandas e ajustar prazos contratuais de fornecedores.

  
  

### **Próximas etapas**

  - \[Ana Lucia\] Conversar com Margulho: Questionar o envolvimento do time de Produto e Tecnologia nas discussoes sobre a Canastra.
  - \[O grupo\] Explorar integracao CERC: Avaliar o status da integracao com a CERC na reuniao de sexta-feira.
  - \[Aurelio Saraiva\] Enviar planilha: Localizar e enviar o arquivo contendo a lista de tarefas e projetos entre Canastra e Creditas para Ana Lucia.

  
  

### **Detalhes**

  - **Contexto da Canastra e falhas operacionais**: A pessoa participante Aurelio Saraiva explicou que existem atritos significativos com a prestadora de serviços Canastra devido a falhas operacionais recorrentes. Sérgio, que está conduzindo a situação, prefere cobrar melhorias da Canastra a trocar o administrador neste momento, apesar da pressão exercida pela Érica e pelo Fábio Margulies ([00:00:07](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.v3zc96j4xml8)).
  - **Escopo e prazo de migração de plataforma**: Aurelio esclareceu que os planos atuais de migração da plataforma A para a plataforma B não resolvem todos os problemas, pois existem diversas obrigações além do processo de cessão de crédito. O projeto possui um prazo total de 90 dias, sendo que o primeiro mês foi dedicado ao mapeamento e restam dois meses para a execução ([00:01:29](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.jh0yzh2r19cx)).
  - **Envolvimento da equipe de Produto e Tecnologia**: Ana Lucia e Aurelio discutiram a ausência de membros da equipe de Produto e Tecnologia nas conversas iniciais, apesar da participação de Fábio Margulies. Foi ressaltada a importância de envolver esse time desde o início, dado que o escopo do projeto abrange todo o ciclo de vida do contrato, desde a originação do lead até a última parcela ([00:02:32](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.327i7bwuh4u3)).
  - **Conceitos de originação e aquisição**: Durante a reunião, foi mencionado que houve discussões anteriores confusas envolvendo a mistura de conceitos entre "originação" e "aquisição" (acquisition) em etapas de consideração. Os participantes concordaram que essas discussões geraram entraves no progresso do projeto ([00:04:54](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.gqw74djc8k7j)).
  - **Gestão de headcount e capacidade da equipe**: Ana Lucia detalhou conversas com Ricardo e Margulies sobre o quadro de pessoal. A estratégia definida envolve a adição de dois novos colaboradores, sendo uma posição destinada ao cargo de STF (a ser ocupada por Moreira) e a contratação de um desenvolvedor para substituir Moreira. O time pretende manter um equilíbrio, aceitando uma vazão (throughput) de entrega menor inicialmente, enquanto monitora a necessidade de solicitar maior capacidade no futuro ([00:05:57](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.dwn2mqesavrp)).
  - **Riscos da integração com a CERC**: Aurelio destacou um ponto crítico relacionado à integração com a CERC (Central de Cessão de Crédito), que exige uma sincronização de eventos em tempo real. Existe um custo de 45.000 por mês associado a essa necessidade, e a falta de uma solução definitiva para essa integração faria com que a migração de plataforma apenas transferisse os problemas existentes para o novo sistema ([00:08:27](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.ppsh2hh2ccfc)).
  - **Impactos técnicos da falta de sincronização**: Aurelio explicou que a ausência de sincronização com a CERC causa inconsistências nos dados, como o cancelamento de lotes inteiros de movimentação financeira. Isso ocorre porque o sistema interno pode dar baixa em uma parcela enquanto a CERC ainda não reconhece o pagamento, resultando em rejeição e divergência de informações, o que pode comprometer transações de até 100 milhões ([00:09:33](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.62rbdop2vxrx)).
  - **Revisão do roadmap e datas**: Ana Lucia comparou a pressão atual por prazos com uma experiência passada envolvendo a "Clique Sign", observando que prazos impostos por fornecedores muitas vezes são negociáveis. Os participantes concordaram em revisar o roteiro (roadmap), as tarefas e o escopo do projeto na reunião de sexta-feira, visando entender melhor o que é prioridade e separar as demandas de tecnologia das demais ([00:10:33](https://docs.google.com/document/d/1UagxJOcZmqHM4EG1uYjeqqx6riAGUCzd_mwJbGp3xi4/edit?ouid=108913238464406425154#heading=h.ehi8jaadnyzo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=i7910YRcVxF3fmk4HPeKDxIWOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 14, 2026

## **Reunião em 14 de jul. de 2026 às 19:52 CEST - Transcrição**

### **00:00:07**

  

**Ana Lucia:** No, eu já até priorizei, mas eu ainda não entendi o por que nós estamos correndo agora.

**Aurelio Saraiva:** Vou assim 5 minutos de fofoca. É, eh, então assim, o, pelo que eu entendi, tá, é o, eu entrei na conversa no meio de já deva, já tava correndo, tá? Eh, cara, a cadastra tem uma série de problemas de processo, eh, e atritos já com acreditas de de um monte de falhas operacionais que eles estão cometendo ali, tá? E pelo que eu entendi, o Sérgio tava inclusive eh eh ele só não troca a canastra, tá? Por outra ali assim, eh porque ele acha que nesse momento é melhor bater neles, né, e tentar ver, fazer com que eles se resolvam do que tentar trocar de administrador agora, tá? E aí,

**Ana Lucia:** Mas ele tem uma parte da canastra,

**Aurelio Saraiva:** junto com isso aí,

**Ana Lucia:** né?

**Aurelio Saraiva:** hã,

**Ana Lucia:** Ele tem uma parte da canastra.

**Aurelio Saraiva:** eh, não sei, talvez por isso que ele não quer dar o assim, tá ruim, mas ele não quer largar o osso, tá? Eh, e aí, eh, pelo que eu entendi, a Érica e o Fábio Margulho, eh, deram uma pressionada na Canastra, né, e no Sérgio também, porque as coisas não estavam funcionando.

  
  

### **00:01:29**

  

**Aurelio Saraiva:** Uma série de problemas, tá? Porque o problema é que eh não são endereçados durante muito tempo, né, e que tá lá parado em si, tá? E assim, não é só problemas de eh da sessão, tá? Tem relatório, relatório de despesa, tem outra outras obrigações ali envolvendo que não só necessariamente processo de sessão, tá? Eh, e aí entrou tudo no mesmo bolo, tá? Processos, reformulação, né, e tudo mais. E o Sérgio deu um, beleza, OK. Eh, eu compro a ideia, eh, canasta, eu quero um prazo de vocês aí para resolver isso aí, tá? E aí a canasta começou a trabalhar em projeto, né, ou seja, em planos de migração interna, de como é que mapeia os problemas, como é que mapeia as soluções, né? Eh, e aí vieram com a solução de temos que migrar da plataforma A paraa plataforma B, tá? Isso é uma parte dos problemas, porque existe uma série de outras coisas que a gente tê que fazer internamente lá para resolver os problemas da Creditas, tá? Eh, só migrar a plataforma não é o suficiente.

  
  

### **00:02:32**

  

**Aurelio Saraiva:** Isso vai reduzir uma boa parte das inconsistências, mas não é o suficiente, tá? Eh, e aí eh quando eu entrei já tinha já tinha um prazo que a canasta já tinha dado de 90 dias para resolver o problema. Aí a gente ficou um mês para falar da fazer o mapeamento do que que seria a parte de acredit, tá? eh que eu fiquei estudando Pia Ah, e entender o que que é os problemas e tudo mais ali assim. E de repente chegando numa reunião e beleza, OK, agora tem dois meses para executar o a o restante aqui, né, do da execução,

**Ana Lucia:** Que loucura,

**Aurelio Saraiva:** tá? Foi um negócio foi bem bem torto, tá?

**Ana Lucia:** gente.

**Aurelio Saraiva:** Assim, eh, eu só não envolvi mais gente antes, tá? Porque o Sérgio tinha pedido e a Érica para não envolver mais ninguém, que era um assunto ainda em,

**Ana Lucia:** Não,

**Aurelio Saraiva:** sei lá,

**Ana Lucia:** assim,

**Aurelio Saraiva:** em discussão.

**Ana Lucia:** eu nem apego nisso.

**Aurelio Saraiva:** É

**Ana Lucia:** Para mim é uma loucura, tipo,

**Aurelio Saraiva:** assim,

**Ana Lucia:** a gente ter esse prazo, o Margulhes estar nas conversas e o Margulhos não estar sinalizando pro time que atende ele de Prodtec.

  
  

### **00:03:41**

  

**Aurelio Saraiva:** sei isso que eu mais achei estranho também.

**Ana Lucia:** Depois eu vou vou trocar uma ideia com Margolis, falar Marguliz, se você tá participando das conversas e você tem um time hoje focado em resolver questões de otimização de sessão, por que que você não levou essa conversa ali, né?

**Aurelio Saraiva:** Pois não, por que que não tem alguém do time de produto tecnologia desde o começo essa

**Ana Lucia:** Se fosse o que,

**Aurelio Saraiva:** discussão?

**Ana Lucia:** se é uma questão de senioridade, né?

**Aurelio Saraiva:** Uhum.

**Ana Lucia:** Eu tando de férias o ou nem me envolvesse ou maçu mas envolvesse o Ricardo, sei lá, né?

**Aurelio Saraiva:** Sim, sim.

**Ana Lucia:** Uma

**Aurelio Saraiva:** É, e eu acabei entrando,

**Ana Lucia:** loucura.

**Aurelio Saraiva:** tá? Eh, porque o Sérgio queria que eu olhasse o processo de ponta a ponta, desde a originação do lead, né, até a até a última parcela do contrato você paga. e envolvendo, ou seja, como é que a gente otimiza todo o processo de modernização de ponto a ponta, tipo para não olhar para uma ah eh, vamos olhar só por originação e daqui a um ano a gente olha para outra parte lá e aí descobre que toda parte de pógenação não não flui direito com com modernização, com a parte de origção, tá?

  
  

### **00:04:54**

  

**Aurelio Saraiva:** E aí eu entrei de

**Ana Lucia:** É, isso não acontece.

**Aurelio Saraiva:** G,

**Ana Lucia:** A modernização não vai mexer em nada que impacte após originação do ponto de vista negativo, né?

**Aurelio Saraiva:** não também acho assim,

**Ana Lucia:** Agora

**Aurelio Saraiva:** mas é é difí é difícil entrar nessas discussões e a gente fica nesses loops de principalmente eh eh é que aí tem outra tem outros loops aí assim de conversa que é etapa de conspiração.

**Ana Lucia:** é,

**Aurelio Saraiva:** Essa aí é outra outra treta ainda.

**Ana Lucia:** mas aquilo é aquisition, gente.

**Aurelio Saraiva:** É aquisition. Sim, foi uma briga aí.

**Ana Lucia:** Eu

**Aurelio Saraiva:** E eu não sei se você tava na reunião do do MF de repórter de modernização que, sei lá, eu dei uma causada ali

**Ana Lucia:** tava a Ah, mas eu tava tão perdida nesse negócio aí de etapa de consideração

**Aurelio Saraiva:** que eu dei, eu dei eu dei uma causada ali falando que o Ses tava misturando conceito e o Mass

**Ana Lucia:** que

**Aurelio Saraiva:** tava misturando conceitos que sabe, a gente tava dois meses aqui discutindo um negócio e não tá saindo lugar.

**Ana Lucia:** é, eu tive que levar esse negócio de funding pro Ricardo num bolo de temas envolvendo heads, na verdade.

  
  

### **00:05:57**

  

**Ana Lucia:** falei, olha,

**Aurelio Saraiva:** الله

**Ana Lucia:** Eu tenho essa lista de coisas de projetos, discussões, troubls. Eu tenho uma meta de redução e eu tenho toda hora projeto novo priorizado precisando de head count. A conta não tá fechando, preciso conversar sobre isso. E aí eu tive um papo com ele com Margulho sobre isso. E aí eu falei sobre benefícios, alguns desafios que a gente tem ali, cartão de crédito também. E aí a gente falou dos temas de funding e aí foi onde eu levei. Eu falei: "Então tem uma frente, tá com Aurélio da Canastra que a gente vai ter que puxar ou ver se vai conseguir puxar.

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** Mas eu conversei com o Rodrigo, o manager, e acho que a estratégia ali vai tentar ser trazer só dois head counts adicional, eh, porque um desses head counts vai ser a posição de STF, que na verdade a gente vai tentar colocar o Moreira nessa posição.

**Aurelio Saraiva:** Угуm.

**Ana Lucia:** Eh, e aí a gente traz um dev, né, pro lugar do Moreira. E aí a gente vai ter dois times com dois desenvolvedores e o STF, porque time com duas pessoas é ruim, um tira férias, um fica doente, não tem ninguém.

  
  

### **00:07:13**

  

**Ana Lucia:** Então, pelo menos tendo o STF para balancear esses momentos mais caóticos, catalol, não consigo tirar pessoas ali, são três, mas eles cuidam de loanilling, funding, é muito contexto. Eu vou ter tentar me virar ali com esse capacit.

**Aurelio Saraiva:** Угу.

**Ana Lucia:** A questão é vazão. A vazão vai ser baixa, por mais que ponha IA e etc, a vazão desse time vai ser baixa. Mas eu vou assim e conforme as reclamações do da vazão de entrega, eu vou vendo se consigo pedir mais capacit. Se eu peço muito capacity agora, lá na frente, eu tenho que escolher mais pessoas para sair. Então, né, é um equilíbrio aí

**Aurelio Saraiva:** Eh, sim. E ah,

**Ana Lucia:** complicado.

**Aurelio Saraiva:** tem que ver como é que vai executar, tá? Mas é assim, eh, eu acho que na segund na na no FOP de segunda de sexta-feira, tá? Eh, eu acho que vale a gente dar uma explorada com eles como é que tá a integração com a com a SEC, tá? Porque assim,

**Ana Lucia:** a integração deles com a

**Aurelio Saraiva:** se eles não conseguir integração deles com a SEC,

**Ana Lucia:** C.

  
  

### **00:08:27**

  

**Aurelio Saraiva:** porque parece que o que eles precisam de mudança lá, eh, tava uma treta com a CERC que custaria, se eu não me engano, 75, não, eh, 45.000 1000 por mês para poder receber os eventos em real time da CERC e manter tudo sincronizado. E aí eles não estavam numa briga aí de quem que pagaria isso aí, se a a CERC deveria resolver isso por conta própria. Eh, tem uma treta eh envolvendo a SEC, tá? У. Mas assim, se a CERC não, se eles não resolvessem a integração deles com a CERC, eh, mudada a plataforma deles lá para IPI, a gente só vai transferir os problemas, tá? Porque a a grande o eh o é porque é o seguinte,

**Ana Lucia:** A sessão vai tá

**Aurelio Saraiva:** a gente vai lá e faz uma sessão,

**Ana Lucia:** registrada.

**Aurelio Saraiva:** tá? Que é fazer uma faz uma movimentação do de um contrato A do fundo A pro fundo B. Só que aí essa informação não tá atualizada na CERC. A C rejeita porque pertence a tal lugar. Aí a gente vai lá e dá baixa numa parcela.

  
  

### **00:09:33**

  

**Aurelio Saraiva:** Aí enquanto eu tô dando baixa numa parcela, eu tô fazendo movimentação do fundo também. Aí o que acontece? eh ou vai rejeitar a parcela ou vai rejeitar o fundo e aí vai dar divergência de informação. E isso é que tem gerado, por exemplo, o os cancelamentos do lote. Ou seja, eu vou lá, faço um lote lá de 100 milhões e de repente o lote inteiro na na da movimentação é é cancelado por causa que uma parcela dentro do processo tá desincronizada com a CERC. Ou seja, chega lá que a parcela foi paga, mas a CERC: "Não, mas a parcela não foi paga ainda, né? Por quê? porque a gente não fez o a sincronização do estoque, só que aí é eh a gente precisa ter essa informação interna pra gente excluir esse contrato no momento da da sessão, porque eu ainda não tô sincronizado, né, para garantir que e tenha todo o processo. Então tem uma uma série de dependências aí, tá? E eu acho que isso vai atrasar bastante, tá? Então por isso que é legal a gente ver isso na na sexta-feira.

**Ana Lucia:** Mas eu acho que isso aí é aqui nem a data que a qual que é a doida lá de assinatura Clique Sign que que além de assinatura dos contratos ela a gente fazia securição com

  
  

### **00:10:33**

  

**Aurelio Saraiva:** Угу.

**Ana Lucia:** ela. Eles bateram na nossa porta em dezembro do ano passado falando, então até fevereiro vocês têm que trocar de solução porque a gente vai descontinuar o produto. Só tem vocês lá e a gente a negociação, né? Vai daqui, vai dali, vai de lá. Aí dois meses atrás tava vencendo o segundo prazo que a gente já tinha acordado. Eu entrei porque o Margul estava com os braços para cima desesperado. Falei: "Não, pera, vamos conversar". Aí a gente negociou com eles e a gente tem até final de agosto agora, tá fazendo as coisas com calma, vai sair, entendeu? Então normalmente essas datas a galera faz para pressionar, mas assim não dá pra gente considerar minha visão, né? Ainda não participei da conversa. Vamos entender a conversa. tem uma lista de coisas e tal já com datas,

**Aurelio Saraiva:** Sim,

**Ana Lucia:** escopo que a gente trata nessa

**Aurelio Saraiva:** sim.

**Ana Lucia:** discussão.

**Aurelio Saraiva:** Vai ser tem um tem roadmap ali, tem datas, tem as tarefas, projetos, tudo mais, tá? E aí tem bastante coisa que não é daquitos,

**Ana Lucia:** Tá,

**Aurelio Saraiva:** tá?

**Ana Lucia:** tá bom.

**Aurelio Saraiva:** Deixa eu ver se eu acho aqui uma outra planilha. Ah, deixa eu ver. Canasta. Ah. aprofundamento. Deixa eu ver. Tinha uma planilha que tava circulando,

**Ana Lucia:** Eu tô atrasada para outra. Eu vou precisar sair,

**Aurelio Saraiva:** tá? Não,

**Ana Lucia:** mas se você achar,

**Aurelio Saraiva:** tranquilo. Eu vou achar,

**Ana Lucia:** você me

**Aurelio Saraiva:** eu vou achar e te mando, tá? Aí tem todas as tarefas ali,

**Ana Lucia:** manda.

**Aurelio Saraiva:** tá? A quantidade de coisas que tá entre cadastro e creditas, tá? Mas pouca coisa é tecnologia, só que essa pouca coisa tecnologia é bastante coisa pra gente.

**Ana Lucia:** Pois é. Tá bom.

**Aurelio Saraiva:** Tá bom?

**Ana Lucia:** Beleza, valeu. Tchau,

**Aurelio Saraiva:** Ciao Co.

**Ana Lucia:** cá.

  
  

### **A transcrição foi encerrada após 00:12:31**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Anotações  

 12 de jun. de 2025

## Alinhamento Semanal Tech

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Rodrigo Ferreira Da Costa Filho](mailto:rodrigo.filho@creditas.com) [Lucas Nakano Perez](mailto:lucas.perez@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com) [Bruno Rocha](mailto:bruno.rocha@creditas.com) [Ana Maria Mantovan](mailto:ana.mantovan@creditas.com) [Renata Bender Poluceno Pereira](mailto:renata.pereira@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Daniela Borges](mailto:daniela.borges@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Ann Williams](mailto:ann.williams@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Rafael Lucio](mailto:png@creditas.com.br) [Vagner Jesus](mailto:vagner.jesus@creditas.com) [Diogo Nunes](mailto:diogo.nunes@creditas.com) [Eric Ferreira](mailto:eric.ferreira@creditas.com) [Leandro Mendes Ferreira](mailto:leandro.ferreira@creditas.com) [Cleonice Dos Santos Cavalcante](mailto:cleonice.cavalcante@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Leandro Oliveira Gomes Corral](mailto:leandro.corral@creditas.com) [~~Renato Zannon~~](mailto:renato@creditas.com.br) [~~Mirella Rodrigues~~](mailto:mirella.rodrigues@creditas.com) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com)

Anexos [Alinhamento Semanal Tech](https://www.google.com/calendar/event?eid=Zjg4ZjJtb2pxM3Y5cnJoYzlrczhhZTY4ZDlfMjAyNTA2MTJUMTMzMDAwWiB0aGlhZ28uZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ) [Notas - Alinhamento Semanal Tech](https://docs.google.com/document/d/19saP_dbV8-gehdZKfo1k2Es0tQ-WTn-p994v9h75DW8/edit) 

Registros da reunião [Transcrição](?tab=t.letf9kp4dv1h) 

  

### Resumo

Os participantes Ana Lucia, Rafael Leonardo, Felipe Dias, Aurelio Saraiva, Jonattas Pedroso, Pedro Correia e André Paz discutiram o rateio de custos das cotas de log, a otimização do nível de logging, alternativas ao logging e a necessidade de maior visibilidade sobre o impacto do consumo de logs. Foram sugeridas ações como revisar a configuração de logging para "erro" por padrão, criar uma ADR sobre logs e registrar problemas via tickets para aumentar a visibilidade, com Eduardo Costa responsável por alterar o template padrão de log. A discussão sobre a estrutura de motores de decisão RDA foi reagendada para a próxima quarta-feira.

### Detalhes

  - **Rateio de Custos e Impacto das Cotas de Log** Ana Lucia iniciou questionando o rateio de custos da Trib Cross X% entre as business units e planeja entender o racional por trás com Icut. Rafael Leonardo sugeriu então discutir o impacto das cotas de log nos produtos de novo consignado.
  - **Otimização do Nível de Logging** Felipe Dias recomendou revisar a configuração de logging nas novas aplicações do novo consignado para evitar o volume excessivo de logs, sugerindo manter o log level em "erro" por padrão. Ele mencionou a dificuldade de desabilitar o log de debug do Kafka devido a um parâmetro com nome confuso. Rafael Leonardo concordou com a importância de padronizar e se preocupar com os eventos emitidos e indexados, alinhando isso com o propósito inicial das cotas de log para controle de custos ([00:01:26](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.i42er54mwbt8)).
  - **Alternativas ao Logging e Visibilidade de Impacto** Rafael Leonardo destacou que o logging nem sempre é a melhor forma de obter insights e mencionou o uso de métricas e APM como alternativas com menos restrições. Ele explicou que uma alteração profunda na dinâmica de cotas não foi priorizada devido à falta de visibilidade de impacto na engenharia, como tickets ou acionamentos via TechOps ([00:03:12](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.jhs0cufo4j9i)). Para mitigar o impacto das cotas enquanto se analisam os logs, Rafael Leonardo cogitou permitir que "principals" executassem operações de "ride", mas ressaltou os riscos devido a históricos de mau uso que geraram custos elevados ([00:04:39](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.kd0spaaxxyxl)).
  - **Entendimento das Cotas e Ações para Melhoria** Ana Lucia expressou dúvidas sobre o funcionamento das cotas, se o impacto é por empresa e como o consumo de uma área pode afetar outras ([00:06:22](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.6fh05x1nfoer)). Rafael Leonardo esclareceu que existem duas cotas: uma para aplicações de alto volume de logs e outra para todas as aplicações da Creditas, sendo a granularização uma prioridade futura em Foundation ([00:07:57](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.mh6y3cgf2byw)). Ana Lucia sugeriu ações como documentação para instruir os times sobre o uso do DataDog e a possibilidade de revisar a configuração atual das cotas ([00:09:13](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.pmpj7y1bl5h8)).
  - **Sugestões para Gerenciamento de Logs e Custos** Aurelio Saraiva propôs mover algumas aplicações do consignado para uma "blacklist" ou "block list" para restringir a cota e mencionou tentativas anteriores de controlar o "log info" que dependem de processos manuais e code review ([00:09:13](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.pmpj7y1bl5h8)). Ele também sugeriu reforçar a instrução sobre instrumentação para enriquecer dados no DataDog sem usar logs, restringindo logs a erros ([00:10:57](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.rqwuo9wspak3)). Jonattas Pedroso reforçou a sugestão de que apenas logs de erro deveriam ser necessários e defendeu a responsabilidade dos times e líderes no acompanhamento do uso de logs no DataDog ([00:12:06](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.1y74y6i9bu47)). Ele também apoiou a ideia de ter a divisão de custos por BU para gerar pressão nos times ([00:13:34](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.6851niw6sayg)).
  - **Ações Concretas e Próximos Passos** Felipe Dias informou ter enviado uma lista de TOS para auxiliar Ana Lucia e mencionou a necessidade de revisar os templates de novas aplicações, sugerindo definir um nível de log mais restritivo por padrão ([00:13:34](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.6851niw6sayg)). Ana Lucia propôs designar um responsável para alinhar as ações e marcou um checkpoint em duas semanas para verificar a evolução com os times ([00:14:58](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.2qj5w448ldb4)).
  - **Visibilidade do Problema de Logs e Sugestões Adicionais** Pedro Correia questionou o que mais poderia ser feito para dar visibilidade ao problema de logs, mencionando discussões anteriores e a sugestão de cotas de log por tribo, alinhando a responsabilidade de custo aos managers ([00:14:58](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.2qj5w448ldb4)). Ele expressou receio em restringir logs apenas a erros, sugerindo explorar outras ferramentas como Grafana para maior visibilidade ([00:14:58](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.2qj5w448ldb4)).
  - **Justificativa da Priorização e Coleta de Dados** Rafael Leonardo pediu desculpas pela sensação de discussões repetidas e justificou a não priorização da iniciativa de cotas para Q3 e Q4 pela falta de registros de impacto (tickets PSD, trades no Tech Devop) ([00:17:07](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.tp688nj5pojv)). Ele solicitou que os participantes listassem situações em que o estouro de cota de logs comprometeu atividades dos times para melhor direcionar uma possível solução, como cotas por tribo ([00:18:40](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.8otmv52fcy94)). Rafael Leonardo diferenciou logs gerados de logs indexados, explicando que não indexar logs "info" não impede a reidratação para troubleshooting, e concordou com a necessidade de mais discussão sobre o tema ([00:20:06](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.3rniw4ko8a6p)).
  - **ADR de Logs e Foco em Métricas de Negócio** Felipe Dias sugeriu a criação de uma ADR sobre logs a nível Creditas e reforçou a importância de distinguir logs para monitoramento de métricas de negócio, que deveriam ser tratadas com métricas da própria aplicação ou via Kafka para análise no Quicksite ([00:21:31](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.gtdt27lyzp1)). Ele também enfatizou a importância de conseguir executar aplicações localmente para facilitar a resolução de incidentes ([00:23:03](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.7t3rqyz1o9q2)).
  - **Desafios na Definição de Uso Ideal de Logs e Alternativas** André Paz ressaltou a mistura de temas sobre logs, o desafio de definir um uso ideal e a preocupação de que regras restritivas de "só logar erro" possam prejudicar o troubleshooting ([00:23:03](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.7t3rqyz1o9q2)). Ele mencionou problemas com cotas do APM e o sampling de traces, que podem levar à perda de informações importantes para análise. André Paz concordou com a necessidade de uma ADR e defendeu uma maior sensibilidade por contexto, apoiando a sugestão de cotas por tribo ([00:24:23](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.a8tauyduhskn)).
  - **Planos de Ação Definidos** Aurelio Saraiva propôs algumas ações concretas: alterar o template padrão para definir erro como log level default (mantendo a autonomia dos times para alterar), que Felipe Dias poderia liderar a criação de uma ADR de log, e que problemas de log fossem registrados em tickets para a FD para aumentar a visibilidade ([00:25:29](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.qj08o6ywwbt6)).
  - **Discussão sobre Permissão de Reidratação de Logs** Rafael Leonardo questionou se haveria vantagem em flexibilizar a permissão de reidratação de logs para "principals" em situações críticas, mas Aurelio Saraiva se mostrou cauteloso, preferindo mapear a necessidade via tickets para a FD antes de liberar permissões ([00:26:47](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.uxlfb2287ty9)). Pedro Correia e Eduardo Costa não consideraram a falta de permissão para reidratar logs como uma dor atual em seus contextos ([00:29:13](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.1whtb887ral4)). Rafael Leonardo esclareceu que a reidratação mencionada era para suprir gaps de não indexação imediata e concordou em seguir com os três pontos propostos por Aurelio Saraiva ([00:30:18](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.nv48jxkti2mv)).
  - **Responsabilidade pelo Template e Próxima Reunião sobre Decision** Aurelio Saraiva designou Eduardo Costa para alterar o template padrão para log level de erro ([00:31:32](https://docs.google.com/document/d/1bjLCikJu0KjU9UD-chbwSMRLqU4LhNZ4V04-0Bao7iM/edit?ouid=108913238464406425154#heading=h.4k9bsmul14h4)). Pedro Correia informou que a conversa sobre Decision, uma mudança na estrutura de motores de decisão RDA, foi movida para a próxima quarta-feira às 9 da manhã, pedindo priorização da agenda devido ao impacto na Creditas .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=xr-_JCrNHW0FNJlV2QYFDxIOOAIIigIgABgFCA)

# ð Transcrição  

 12 de jun. de 2025

## Alinhamento Semanal Tech - Transcrição

### 00:00:00

   
**Ana Lucia:** Então eu vou, eu anotei até aqui para depois eu pingar o Icut e entender qual que é o racional que ele faz por trás para dividir essa conta com as BS. Aí eu volto com vocês, tá? Yeah.  
**Rafael Leonardo:** Boa. Perfeito. Eh, acho que dada essa essa incerteza com relação a como funciona o rateio e tal, eu ia sugerir que talvez a gente voltar pra pra questão de experiência de como tá sendo eh eh ou na verdade do impacto, né, que as cotas de log estão gerando nos produtos de consignado. Eh, desculpa, nos produtos de do novo consignado. Eh, você quer falar, Felipe?  
**Felipe Dias:** Eu só recomendar que a gente tem uma discussão antiga sobre logou isso no contexto das novas aplicações do novo consignado, porque a gente teve algumas novas aplicações e por default logo level fica info ou debug ali e tipo fica um volume absurdo de logs. Eh, e às vezes a galera acaba habilitando isso para staging para outros cenários. esteja ainda faz sentido, mas eh mais quando de fato você tem uma abordagem mais intencional ali, tipo eu quero inspecionar, você vai lá e troca o log level, mas deixar habilitado por default acaba estourando essas cotas mesmo.  
   
 

### 00:01:26

   
**Felipe Dias:** Eh, ali dos modelos que a gente subiu, eu deixei tudo no nível de erro, então a gente só loga quando tem erro. E aí eu consegui reduzir. Eu acho que só tinha algumas coisas de default ali do data do Dog que eu não consegui desabilitar. Eu vou tentar depois ver se eu consigo, que eu achei um novo parâmetro, foi semana passada, mas ainda não testei. Eh, mas assim, gerava poucas linhas ali de log, não não impactava  
**Jonattas Pedroso:** Yeah.  
**Felipe Dias:** a cota, né? E outra coisa também é que dependendo de como tiverem usando Kafka, o log do Cafka ele tem um nível de debug que é bem chatinho de desabilitar porque a a o parâmetro ele tem um nome infeliz, então não é fácil de achar ele. E eu posso passar também se se os logs, se a cotaver sendo impactada por log de de cáfica a gente pode desabilitar, tá? Acho que não não precisa.  
**Rafael Leonardo:** Eh, pô, boa. Excelente, excelente ponto, Felipe. Acho que eh eh não padronização, mas uma preocupação com relação a eh que quais eventos a gente tá emitindo e quais eventos a gente gostaria de indexar é, pô, mega importante. E é justamente esse tipo de reflexão que a ideia de ter cotog lá atrás pretendia e se propôs a fomentar assim, eh, pô, a gente tem, enfim, custo relativamente alto com, eh, mesmo sendo mais barato hoje com com serviço de logs, em alguns casos, eh, em boa parte deles, inclusive, eh, a gente, eh, a gente teve um caso, enfim, acho que eu posso comentar, eh, em communication, por exemplo, onde a gente conseguiu reduzir de duas vezes  
   
 

### 00:03:12

   
**Rafael Leonardo:** pela metade o volume de logs. Eh, no final das contas, a gente ficou com, sei lá, um pouco menos de 33% do volume original, eh, por conta de qualidade, eh, de das mensagens que estavam sendo emitidas e o mesmo fluxo, a gente indexava três mensagens. Eh, pô, é importante como engenharia a gente olhar para isso. Eh, e, pô, não necessariamente eh log eh é a forma que a gente deveria tá usando, eh, é o sinal de observabilidade que a gente deveria tá usando para chegar em conclusões como eh qual que é a quantidade de simulações que estão rodando no momento, a quantidade de clientes que eh que eu tô fazendo simulação, esse tipo de coisa. Eh, porque sinais mais eh mais adequados para isso seriam, por exemplo, o uso do de métricas ou do próprio APM, onde a gente tem menos restrição. Eh, mas assim, acho que seria seria muito eh complicado falar de uma alteração muito profunda nessa dinâmica de cota agora, tá? Por motivos de eh a gente até tentou trazer isso pro planejamento de foundation. para esse trimestre, uma evolução de algo que a gente tava eh uma evolução que a gente já tinha anunciado quando falou dessa mecânica de de cota de logs e tal, mas eh por ser muito eh por ser relativamente profundo, assim, por por demandar muito capacity.  
   
 

### 00:04:39

   
**Rafael Leonardo:** Eh, e como a gente não tá recebendo ticket e nem eh acionamento via tecops, por exemplo, relacionado ao tema de log, eh a gente tava sem visibilidade de que isso tá impactando a engenharia. Então, até para que a gente consiga contribuir ou eh tentar eh ajustar esse tipo de coisa de forma mais cellery, é importante fazer o registro, né? tipo, seja via Tech DevOps ou ou via ticket para para Foundation, mas algo que a gente não tem no momento e que poderia eh ajudar a diminuir um pouco o impacto que as cotas estão fazendo enquanto a gente analisa as mensagens que estão sendo geradas e se as aplicações estão eh configuradas corretamente para emitir log de forma otimizada, para que a gente não perca visibilidade, mas também consiga controlar o aspecto de custo que isso vai gerar eh seria permitir a hoje algo que a gente não tem, que pessoas que são principal, por exemplo, possam fazer eh executar a operação de ride. Eh, hoje a gente não tem isso liberado de forma ampla na engenharia, porque assim como em gestão de logs, uma operação de reate mal configurada, ela facilmente estoura o nosso custo. Assim, acho que eh trazendo um pouco de histórico de porque que isso hoje não tá disponível para toda a engenharia, eh a gente teve algumas operações, enfim, apesar do do trabalho educacional que a gente tentou fazer, que eh acabaram impactando muito o custo do contrato, inclusive geraram grandes eh grandes excedentes no ano passado, onde, pô, a gente teve ocorrências de tentativa de rides de logs, assim, acredita produtos, se eu não me engano, atualmente 300 ou 400  
   
 

### 00:06:22

   
**Rafael Leonardo:** GB de log por dia. Então, pô, a gente pegou 300 GB por dia vezes eh vezes 6 meses e tentou rehidratar de uma vez só dentro da plataforma com pouquíssimo critério de filtro, assim. Então, eh, essa é uma operação muito sensível e por isso a minha preocupação em restringir o público. Mas talvez isso ajude a contornar, talvez não, né? Isso ajuda a contornar a falta de visibilidade que um log outro eh traz ali no momento de um trouble shooting. Isso. de novo, a depender do que a gente quer olhar, eh, que tá sendo gerado via log, a gente não deveria estar olhando para log, mas talvez para métricas a partir de logs, por exemplo, que requer quase zero reinstrumentação na aplicação, eh, mas não, mas acaba contornando a limitação de cota que a gente tem atualmente. Что?  
**Ana Lucia:** Sou eu.  
**Jonattas Pedroso:** Acho que você.  
**Ana Lucia:** Normalmente é quem pergunta que nem jogo, né? Quem é o próximo? É quem pergunta. Eh, beleza. Eu fiquei com uma dúvida ainda sobre como é que tá essa questão das cotas, porque eh durante os momentos que eu percebi que a gente teve eh essa questão de estouro de cota, me pareceu que a gente não tava com impacto só nas aplicações de benefícios.  
   
 

### 00:07:57

   
**Ana Lucia:** Eu eu tive a impressão de que a gente tava com impacto geral. Eu queria entender um pouco mais depois com vocês como é que funciona essa questão da cota,  
**Rafael Leonardo:** M.  
**Ana Lucia:** se a se a cota é por empresa e aí se uma área consome tudo e aí impacta o todo. Eu fiquei na dúvida disso. Угуm.  
**Rafael Leonardo:** É exatamente isso, né, Lu? Eh, a gente tem duas cotas, tá? Uma para aplicações específicas que tem um volume de logs muito alto, eh, para que elas não impactem a empresa como um todo e uma outra para todas as aplicações da Creditas. eh quebrar isso de forma mais granular, que é o que eu comentei que a gente eh pô, gostaria muito de priorizar em foundation, mas ia consumir um capacity eh enorme. É, acabou não entrando por falta de visibilidade de que isso estava sendo uma dor, mas sim, uma aplicação crashando, por exemplo, impacta todas as outras aplicações que estão usando aquele índice, virtualmente todas as outras aplicações da empresa naquele ambiente.  
**Ana Lucia:** Entendi.  
**Rafael Leonardo:** Yeah.  
**Ana Lucia:** Eh, e aí eu queria entender um pouco de eh quais tudos a gente pode sair aqui e como a gente pode se ajudar. Eu entendo que tem a questão, algumas questões que a gente falou, uma de atenção a log, outra sobre a galera tá usando data do Dog para tirar em sites de negócio.  
   
 

### 00:09:13

   
**Ana Lucia:** A gente sabe que isso acontece muito e não deveria, deveria tá usando Quicksite, né, nesse momento para isso e tudo mais. Eu queria pedir uma ajuda aqui para vocês de como vocês acham que a gente pode espalhar um pouco disso, amplitude e tudo mais. Eh, eu acho que gerar, minha visão, né? Acho que talvez gerar uma documentação, alguma coisa para instruir os times nesse sentido e a gente pulverizar um pouco dessas informações. Eu não sei se isso vai ser o suficiente pra gente eh manter os custos e a cota como estavam, tá, Rafael? Porque assim, por exemplo, o que vem da da CTPS ali pela data prév porrada mesmo. Eu não sei se de qualquer forma a gente não vai precisar revisitar alguma coisa de como tá hoje. Então eu eu vejo duas ações, uma que é de instruir os times sobre o uso do data do Dog, mas eu acho que tem uma outra também da gente entender se mesmo após a revisão de algumas coisas, se a gente não deveria mudar também a a forma a configuração que a gente tem de cota.  
**Aurelio Saraiva:** Bom, eh, ia comentar que, cara, a gente pode passar algumas aplicações ali pro time de FDO, tá? Principalmente do consignado pra gente talvez colocar numa blacklist aí ou uma block list, restringir melhor a sacota das aplicações, já que a gente tem alguns bloqueios por aplicações, né?  
   
 

### 00:10:57

   
**Aurelio Saraiva:** Então, a gente já coloca algumas, por exemplo, que a gente sabe que tem um volume alto aí, tá? Eh, sobre o o log info, tá? A gente já tentou várias iniciativas, tá? A gente tem um documento aí que a gente de recomendações, né? O problema dos log info é que depende do do time, né? Depende de quem tá fazendo code review, né? Se a pessoa que tá fazendo code review deixa passar, né? Não existe uma reestreção automática, né? Então assim, tudo que a gente depende de processo manual, né, para para pros times desenvolverem melhor, eh, acaba acaba funciona muito bem na primeira semana, na segunda semana já muda, já entra pessoa nova, a gente perde esse conhecimento, ele já é dissipado, né? E e muita gente acaba utilizando os logs aí, né, dentro das aplicações, né, justamente também por falta de conhecimento, porque a gente poderia estar utilizando instrumentação, que é enrique, eu posso enriquecer as informações de datadoc com informações, né, que estão disponíveis durante um ano, né, ou seja, eu não preciso de log para enviar as informações, né, eu posso instrumentar isso na nas aplicações, né?  
   
 

### 00:12:06

   
**Aurelio Saraiva:** Eh, a gente também pode passar esse tipo de de instruções novamente, reforçar o ponto do login info, né? Eh, e passar que alguns exemplos aí de documentação de como é que o pessoal consegue instrumentar, né, enriquecer os dados do dat dog sem necessariamente usar log, né? Isso a gente tem feito em várias outras aplicações aí que funcionam muito bem, né? E aí deixar o log restrito somente a erro, como o Felipe comentou, né? Mas assim, tudo isso aí depende de processo manual, né? A gente não consegue automatizar ainda um bloqueio ali, uma restrição no dia a dia do T.  
**Jonattas Pedroso:** Bom, o que eu comentar que eu tava na fila é justamente reforçar o ponto que o Felipe comentou. Já trabalhei inclusive em cenários onde só o log erro era necessário. Eu acho que complementando o que você falou, Aurélio, eh cara, acho que não nem deveria ter um processo meio que automático assim, cara. Acho que deveria ser mais responsabilidade dos times mesmo de desse fórum aqui que tá cheio de principles, dos staffs também de acompanharem isso. Inclusive a gente acompanhar ali no Datadog as aplicações que mais usam eh a questão do dos logs, né, pra gente justamente tomar essa estratégia de cara vai para erro ou só usa o info que precisa ou usa uma outra estratégia para conseguir fazer turbo shooting.  
   
 

### 00:13:34

   
**Jonattas Pedroso:** Inclusive a gente até poder fazer um esse ranqueamento mesmo do das aplicações que mais estão consumindo, né? E acho que por fim acho que a Analu ali as próximas atividades que os próximos TDU, essa divisão de custos, né? Acho que seria interessante ter essa divisão de custos por por BU, né? esse rateio, eu imagino que seja extremamente complexo fazer isso. Eh, mas acho que seria até mais adequado, porque aí gera pressure para dentro de cada time, né?  
**Felipe Dias:** Eu já mandei a listinha ali de TOS para ajudar na Lu. É, mas uma  
**Ana Lucia:** Obrigado,  
**Felipe Dias:** coisa que eu ia, imagina, uma coisa que eu ia comentar, tem alteração de template também, porque as novas aplicações eh às vezes utilizam um template que tá com lel com log setado eh paraa info, né? E eu acho que vale a gente revistar os templates que a gente usa na Creditas para ver como que tá. E a gente deixa como defult um nível mais restritivo. Eh, no conta de machine learning, a gente conseguiu resolver isso eh de novas aplicações, encapsulando na biblioteca e já setando o nível root do log. Então, eh, a galera instala a biblioteca e já fica com a biblioteca já seta o log porque precisa, sabe?  
   
 

### 00:14:58

   
**Felipe Dias:** E aí, se a galera quiser alterar, tem que alterar na mão.  
**Ana Lucia:** Eu vou furar fila, gente, só para pedir desculpa que eu vou precisar pular para outra. Eu tinha um outro tema que é o Ritu, mas eu eu falo em outra oportunidade. Sobre essas coisas que a gente falou, acho que vale só de repente alguém ficar como responsável, não para atacar tudo isso aqui sozinho, mas para garantir que a gente se alinha e saia com esses tudos.  
**Aurelio Saraiva:** Sei não. Ja.  
**Pedro Correia:** Eh, ô, Rafa, eu vou tirar jogar uma polêmica aqui, tá? Sendo muito sincero. Eh, assim, o que mais a gente pode fazer para dar visibilidade nessa problema de logs? Porque sendo muito sincero, isso não é algo que a gente vem discutindo há pouco tempo sobre impactos e o quanto a gente e quanto isso impacta as VUS. Eh, eu acho que a gente já trouxe esse fórum algumas vezes e a gente também já levou isso para, eu inclusive eu cheguei a abrir até um tópico dentro do do Cledida, se eu não me engano, eu marquei o Aurélio, Edu, acho que você também sobre isso. Então assim, eu tenho um pouco de dificuldade em entender assim o que mais mais a gente poderia fazer para dar essa visibilidade de o quanto isso é impactante e a a sugestão do Jonathas eu acho perfeita assim, a gente tem que ter logs não por aplicação, mas cota de logs por aplicação, mas sim por por tribo e que cada uma das tribos comece a cuidar, porque assim, isso já é uma responsabilidade de cada manager cuidar do  
   
 

### 00:17:07

   
**Pedro Correia:** custo de lobes, custo de aplicação de da sua da sua tribo. Então, eu não vejo que estaria ter isso a nível de repositório, tá bom? Eh, e o último ponto, eu tenho um pouco de receio da gente colocar log isso por erro, tá? a gente poderia ter isso daí acaba diminuindo o nível de detalhes que a gente possui, que a gente possui. Poderia pensar em outras serviços, sei lá, grafano, alguma coisa assim para dar mais eh visibilidade para pros desenvolvedores. Eu tenho o receio da gente querer pesar muito na mão de custo e do e a questão de visibilidade e auditoria ali, observabilidade, a gente começar a perder. Eu botei três pontos aqui, tá bom?  
**Rafael Leonardo:** Boa. É, pô, ainda bem que já era eu que tava com a mão levantada, né? Facilita. Mas, cara, assim, acho que primeiro ponto que eu sei lá, né? Queria te pedir desculpas por essa sensação. Acho que, pô, é muito ruim você achar que a gente tá batendo nessa tecla há bastante tempo, inclusive nesse fórum. É, tem a desculpa de que entrei há pouco tempo aqui, mas mas pô, acho que brincadeiras à parte, eh, cara, eu acho que na verdade a gente fala pouco sobre isso e é justamente por isso que a gente não conseguiu eh eh justificar a priorização dessa iniciativa para Q3 e Q4, eh porque a gente não tem tickets no PSD, a gente no no Borg de Foundation, a gente não tem eh tem poucas trades no Tech Devop  
   
 

### 00:18:40

   
**Rafael Leonardo:** sobre estouro de log de cota. Geralmente quando a gente tem uma tradiciada por alguém que já seguiu a doc de recomendação e com relação a uso de cota de logs e trouxe qualquer aplicação que está eh no índice default e que deveria estar no índice de apps que são eh raus, que são ofensoras da cota e que estão gerando esse impacto diário. Então assim, a a visão que eu pelo menos tenho do lado de foundation é que esse processo já tá em algum grau consolidado dentro da engenharia. Até me espanta eh saber que isso gera tanta dor assim. Inclusive, eh, um dos estudos que eu gostaria de sugerir é que a gente olhasse um pouco de forma de forma um pouco mais pragmática para quais dores estão acontecendo. E aí se vocês eh se você, Pedro ou enfim, acho que eh eh vale vale para todo mundo que tá aqui no fórum conseguir listar em quais situações a o estouro da cotage de logs e comprometeu qual skill que o time tava tentando fazer ou qual rotina que o time tava tentando fazer. Eh, cara, isso vai ajudar demais a conseguir direcionar eh se até de fato uma cota por tribo é o melhor caminho. Assim, a gente tem um desafio considerável com relação a a remover isso do PNEL da comunidade, desculpa, eh eh exclusivamente dos centros de custos da comunidade de corporate e levar isso paraas BU do ponto de vista de orquestrar isso com finance e e etc.  
   
 

### 00:20:06

   
**Rafael Leonardo:** Mas assim, eh, eu tô super comprado com a ideia. é o que se fala lá, eu venho martelando dentro de casa um ano e meio que a gente deveria estar caminhando para eh, mas eu acho que assim, bem ou mal, a resposta que a gente deu pro problema vem funcionando e ajudou a trazer a gente até aqui ou pelo menos essa visibilidade que a gente tem eh em Foundation. Daí, cara, se isso tá descolado da realidade, eh eu acho que é porque a gente tá falando pouco sobre isso. E aí sobre eh acho que só um um complemento assim ao ao que o F trouxe aí o o Aurélio, enfim, eh concordou em cima e tal. E aí que para você talvez tenha parecido um pouco eh exagerado, acho que eh eu só eu só eu só tentaria calibrar eh o conceito de eh logs que estão sendo gerados pelas aplicações para logs que estão sendo indexados no diaad dog. Porque o que que acontece? Apenas indexar logs do tipo erro não significa que a gente vai perder visibilidade dos logs que são gerados do tipo info, por exemplo. Significa que eles não serão indexados. Mas se eventualmente eu precisar olhar para uma transação ou pro para logs que rolaram em uma determinada hora de uma determinada aplicação que estavam com a classificação info, eu posso sim realizar o ridrate desses logs, eh, e não perder visibilidade.  
   
 

### 00:21:31

   
**Rafael Leonardo:** Acho que eh assim, não eh não do ponto de vista da plataforma, por eh pelo menos eh não indexar logs que são info eh para suprimir custo exclusivamente eh não significa uma regressão total de de experiência de trouble shooting ou que a gente vai estar descartando logs e, pô, ficando descoberto em caso de eh de gente precisar eh olhar no detalhe de algo que aconteceu no passado, como foi o caso do incidente que a gente teve, enfim, eh, do incidente que a gente teve, é bom quando a gente tem tantos incidentes que dá para falar no singular, né? Mas no incidente que a gente teve de segurança no ano passado, onde, pô, ter logs disponíveis foi eh foi crucial para conseguir identificar o que aconteceu, mas são coisas diferentes, tá? Uma coisa é e o que a gente tá se propondo a indexar e outra coisa é o que a gente pretende usar nas aplicações como logs que estão sendo emitidos. E aí, cara? Eu acho que a gente precisa falar mais um pouco sobre isso, sim.  
**Felipe Dias:** sugerido a gente puxar uma ADR sobre logs a nível acreditas. Acho que daria bastante trabalho, mas acho que ajudaria nesse tipo de direcionamento. E outra coisa é olhar pros logs e entender o o que que a informação que tá sendo gerada para monitoramento, porque tem como fazer isso ali utilizando métricas da própria aplicação e aí você não precisa logar todo.  
   
 

### 00:23:03

   
**Felipe Dias:** E você também pode enviar o dado por cáfica, né, e fazer análise depois lá no quicksite, algo do tipo, né? Então a minha preocupação em cima eh desse assunto é utilizar log como para querer acompanhar a métrica de negócio. Tipo, o log não foi feito para isso, sabe? E aí a gente acaba estourando a cota na maioria dos casos onde a gente tenta fazer isso, né? Porque a gente precisa de um nível de detalhe muito granular ali. Então acho que vale revisitar as aplicações ali e entender o que que tá sendo logado assim, tipo, ah, isso daqui é métrica de negócio, isso daqui de fato faz sentido a nível de aplicação, sabe? e pensar também se essas aplicações eh conseguem ser executadas localmente, assim, porque eh isso é super importante em cenário de incidente, assim, você ter que ficar analisando em stagem ou produção a nível de log para resolver um incidente. Você leva muito mais tempo do que fazer isso localmente, inspecionando a aplicação ali. Eu sei que tem alguns contextos que são difíceis de fazer isso, mas é algo que é legal da gente revisitar também assim.  
**André Paz:** Queria puxar um pouco em cima da da das dos comentários que foram feitos. Uma das coisas que eu acho que acontece, porque a gente mistura muito os temas dos logs.  
   
 

### 00:24:23

   
**André Paz:** A gente tem realmente o problema dos logs sendo usados indevidamente, por exemplo, para extrair métricas. Mas a sensação que eu tenho é que a gente normalmente volta muito nesses temas e não não consegue pacificar o que que seria realmente um desenho de uso de log ideal. Preocupação do Pedro ali, por exemplo, é uma que eu também tenho. Quando a gente vai para uma regra muito restritiva de que só loga erro, o trouble shooting ali em algumas situações, em alguns contextos, eu entendo que ele acaba ficando prejudicado. A gente às vezes tem a dependência de localizar algumas informações, de ter alguns logs mínimos ali para tentar rastrear no tempo. Quando um evento começou a acontecer e quando a gente restringe a sóga os erros, eventualmente esse trble shooting acaba sendo prejudicado. A gente precisa buscar outras maneiras de obter essas informações. Isso acaba atrasando. Então assim, me parece que a gente por causa de mau uso do log acaba tentando também criar uma regra muito genérica e muito restritiva que vai impedir da gente usar o log para aquilo que ele também seria útil. Essa é uma das minhas preocupações quando a gente fala que a gente poderia usar o APM. O APM também a gente já teve problemas com cotas deles ali. Eu sei que a gente tem várias aplicações, por exemplo, que a gente não sobe todos os dados pro APM.  
   
 

### 00:25:29

   
**André Paz:** ele faz sampling dos traces e eventualmente a gente fica cegas porque ele resolveu cortar o o trace específico que a gente precisava para poder fazer uma análise mais apurada, por exemplo, de um problema. Eu acho que a gente precisa de uma ADR, sim, mas eu acho que a gente precisa refinar um pouco melhor esses temas e o que que a gente coloca numa ADR global, regras globais do Acreditas. E eu acho que a gente precisa sim de um pouco de sensibilidade por contexto. A cota para as tribes me parece uma sugestão bem bem acertada, porque cada tribe vai ter ali suas peculiaridades, as suas suas questões ali que elas vão precisar ser tratadas e que talvez uma regra muito genérica provoque algumas dificuldades dentro daqueles contextos específicos.  
**Aurelio Saraiva:** S. Eh, eu pedi a palavra aí para só pra gente, é o que acho que a gente tá dando volta, gente, aqui no nos assuntos, tá? Eh, eu acho que a gente não tá chegando na solução e e tá uma sessão de terapia. Eh, eu acho que assim, não que a gente precisa, tá? Então, acho que a gente pode puxar uma outra reunião só pra gente fazer isso e trazer os problemas, mas eu acho que a gente tem que segar alguns planos de ações aqui nesse nesse aqui, né?  
   
 

### 00:26:47

   
**Aurelio Saraiva:** Eh, do que eu vi aqui, tá? Eh, eu acho que a gente pode aplicar algumas sugestões aí que foram aplicadas, né, sugeridas, como por exemplo, a gente pode alterar o template do cotton, tá lá para alguém pode puxar essa atividade para definir o erro como padrão, né? E beleza, o time tem autonomia, não é que a gente tá querendo uma restreção, tá tirando uma só o valor def, né? A ad eu acho que é uma boa. Felipe, você pode puxar esse ponto aí da DR do de log,  
**Felipe Dias:** Aha. Tá bom.  
**Aurelio Saraiva:** tá? E aí, eh, eu acho que um outro plano de ação aqui pra gente, eu acho que é para todo mundo, né? Eh, sempre que tiver um problema aí de log novamente, eu acho que abrir um ticket para FD, tá? Eh, por mais que não tenha uma solução de imediato, mas acho que é importante a gente ter visibilidade quanto isso está acontecendo no dia a dia e tá rolando problema. Então, se a gente puder compartilhar isso no dia a dia ali com eles, né, eh para dar essa visibilidade, eu acho que vai ajudar, né, que parece que o problema acontece às vezes uma vez por semana, né, eh, e não com frequência, né, eh, que nem sei pra gente publica no canal.  
   
 

### 00:28:03

   
**Aurelio Saraiva:** Podemos ficar com isso?  
**Rafael Leonardo:** Um último  
**Aurelio Saraiva:** А  
**Rafael Leonardo:** ponto, Aurélio, eh acho que complementando, vocês entendem que a gente tem alguma vantagem do ponto de vista de trazer flexibilidade pros times, permitindo que principals façam também tenham permissão para fazer operação de reate. Ah, porque, enfim, eventualmente, sei lá, a gente vai ter um incidente, alguma situação mais crítica de madrugada onde eh, putz, a gente estourou a cota, mas eu preciso muito olhar paraos logs desse determinado horário, de uma determinada aplicação. E a gente remove esse bloqueio. Será que faz sentido ou a gente evoluir nessas nesses três pontos que o Aurélio sugeriu primeiro?  
**Aurelio Saraiva:** Ah, eu, cara, eu vou dar minha opinião aqui, tá? Eu acho que tem que abrir tudo primeiro o ticket para faldex, tá? Mapear realmente quanto que tá rolando necessidade antes de de a gente sair liberando talvez permissão, tá? Eu acho que a gente tem que a gente não sabe exatamente ainda, tá? É assim, esse problema é recorrente, né? Eh, mas a gente também não tem métricas claras aí de quantas vezes tá acontecendo no dia e realmente precisa de um high trade.  
   
 

### 00:29:13

   
**Rafael Leonardo:** Cara,  
**Aurelio Saraiva:** Eh, meu  
**Rafael Leonardo:** eu  
**Aurelio Saraiva:** medo  
**Rafael Leonardo:** concordo  
**Aurelio Saraiva:** é a gente colocar  
**Rafael Leonardo:** integral.  
**Aurelio Saraiva:** lá as permissões, né? E aí, eh, a gente acabar usando isso eh para cenário que a gente fora de um incidente, fora de uma necessidade real, sabe?  
**Rafael Leonardo:** É, cara, eu concordo integralmente, tá? Eh, enfim, acho que seria seria legal ter um pouco mais de dados antes de tomar uma decisão como essa, mas pô, acho que a gente tá num fórum eh super sénior aqui, no sentido de eh, pô, são são poucas pessoas. A gente tem algumas documenta algumas documentações, não, a gente tem uma documentação muito sólida sobre eh o que que a gente não pode fazer quando tá fazendo um headrate. Eu acho que é mais eh entender se pô tem valor eh abrir para para mais pessoas para resolver uma dor que a gente tem nesse momento, assim, mas acho que se não dói tanto assim, se o se o caminho de tickets for viável, num primeiro momento, também me parece a melhor opção. M.  
**Aurelio Saraiva:** É, eu eu acho melhor assim, eu acho que a gente primeiro mitificar isso aí, tá? Porque eu eu eh eu acho que é o ponto, Rafa, assim, a gente vai liberar, né?  
   
 

### 00:30:18

   
**Aurelio Saraiva:** Eu entendo que a gente tem aqui um fórum de pessoas sem, né? A gente vai resolver o problema e isso não vai chegar em FDES, tá? Sabe? Eh, Fix não vai ter a visibilidade porque a gente resolveu o problema de chegar lá.  
**Rafael Leonardo:** Perfeito.  
**Pedro Correia:** Eu não sou principal, mas eu não acho que isso daí seja uma dor, tá, Rafa? Essa parte de retweet de redatar os logs, no caso.  
**Eduardo Costa:** É, eu lembro que antes a gente tinha permissão para fazer isso. Eu cheguei a fazer algumas vezes. Eh, mas já faz um bom tempo assim que eu não vejo alguém do time pedindo, sabe? Ah, a gente precisa analisar um log com mais de 7 dias e não tá disponível. Então, eh, pelo menos nos contextos onde eu tô, não é uma dor assim atualmente o fato de não conseguir reidratar logs. Eh, se a gente mudar a quantidade, a forma de gravar logs, talvez a gente tenha menos logs indexados e mais o ingested, né? Aí talvez a demanda por hidratação seja maior, mas hoje eu vejo que não é uma dor.  
**Rafael Leonardo:** Não, perfeito. Eh, eu tô me referindo à reidilatação nesse momento, eh, não para olhar logos mais antigos do que 7 dias, mas para suprir o gap que a não indexação causa.  
   
 

### 00:31:32

   
**Rafael Leonardo:** Então, eh, cara, assim, a gente parou de indexar um exemplo num cenário ficil aconteceu. A gente parou de indexar log eh 3 horas da tarde porque tinha uma uma app comer de car fica capotando e como comentou ela, putz joga o volume de logs lá para cima e a gente estourou a cota do dia. Eh, assim, a gente os logs que não são estão sendo indexados, eles podem ser rehidratados no minuto seguinte. Ah, então se eventualmente, pô, a gente estourou a cota e a gente sente que isso tá acontecendo com frequência, eh, e putz, eu preciso muito ter visibilidade para dar celeridade numa análise aqui. Eh, o que assim, de novo, fico com com a impressão de que algo assim como como você do que não tá acontecendo no momento, porque não tá chegando ticket de reidratação. Na verdade, a gente teve um essa semana, eh, não me parece gerar tanto valor agora, mas eh, pô, já que a gente converge para isso, perfeito, a gente segue só com os três pontos que o Aurélio trouxe. M.  
**Aurelio Saraiva:** Tá o template. Só faltou uma pessoa aqui. Quem que pega o template aí? Posso escolher alguém?  
   
 

### 00:32:43

   
**Pedro Correia:** Еду.  
**Aurelio Saraiva:** Edu para você.  
**Eduardo Costa:** Beleza, tranquilo.  
**Aurelio Saraiva:** Mandei, mandei aí, tá? Os itens poder  
**Leandro Oliveira Gomes Corral:** p\*\*\*\*,  
**Aurelio Saraiva:** mandar, tá? Só pra gente não sair daqui aqui  
**Leandro Oliveira Gomes Corral:** tem tempo que que você fala o o to kit.  
**Aurelio Saraiva:** template do coton lá para mudar lá o  
**Leandro Oliveira Gomes Corral:** Ah, tá. Ting.  
**Aurelio Saraiva:** é só o valor def lá só para para novas aplicações não começar com log info direto.  
**Felipe Dias:** Ah, na verdade identificar os templates que a gente tem e alterar neles, porque a gente não tem só o do Cotlin, a gente tem mais de um template, né?  
**Aurelio Saraiva:** Ah, tá beleza. Vou estar aqui. M.  
**Felipe Dias:** M.  
**Pedro Correia:** É, ô pessoal, sei que já acabou esse tempo, mas só falando, quer dizer, não sei se acabou esse tema, mas aproveitando os últimos minutinhos aqui, o último, na verdade, eh, essa semana ia ter uma conversa sobre Decision ali. Basicamente é uma mudança que a gente tá fazendo bem grande ali na estrutura de motores de decisão RDA. Eh, muita muitas pessoas que têm bastante contato com esses dois serviços, tanto CRAD Experience quanto o RDA, a External Data também Alexandria. Então, assim, eh, eu resolvi mover paraa semana que vem esse papo, eh, dado algumas conversas com Cross ali com iniciativas, mas eu peço, por favor, que vocês priorizem essa agenda, tá? Porque ele tem impacto na creditas inteira, principalmente nas unidades que trabalham com esse serviço. Tá bom? É quarta-feira, acho que quarta ou quinta-feira, desculpa, deixa eu dar uma olhada aqui. Hum. É quarta-feira, às 9 da manhã. Yeah.  
   
 

### A transcrição foi encerrada após 00:34:58

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
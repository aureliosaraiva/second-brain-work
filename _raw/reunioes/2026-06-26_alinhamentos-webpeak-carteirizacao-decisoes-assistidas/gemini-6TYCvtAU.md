# **ð Observações**  

 jun. 26, 2026

## **Alinhamentos WebPeak: Carteirização Decisões Assistidas**

convidado [Mônica De Paula](mailto:monica.depaula@webpeak.com.br) [Natasha Barros](mailto:natasha.barros@creditas.com) [Dalton Concencio](mailto:dalton.concencio@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Paula Carolina Silva](mailto:paula.silva1@creditas.com) [Ana Brun](mailto:ana.brun@creditas.com.br) <tulio.freitas@creditas.com> [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) <marcos.custodio@webpeak.com.br> <thairinck.silva@webpeak.com.br> [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Alinhamentos WebPeak: Carteirização Decisões Assistidas](https://calendar.google.com/calendar/event?eid=N2Y4YjdpbGJkbGJrMWxnY2VqbjZuZWhoYjJfMjAyNjA2MjZUMTMwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1xNqLh9kph20rSLxS547L95wEr1vMZHoxGox3dAS6zhA/edit?usp=meet_tnfm_calendar) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Recording](https://drive.google.com/file/d/1nALkCdti1BkJ9CDJEFDUbEhWo_hSLrVL/view?usp=drive_web) [Alinhamentos WebPeak: Carteirização Decisões Assistidas - 2026/06/17 14:00 GMT-03:00 - Chat](https://drive.google.com/file/d/1SErCBTEQXk1BYjmjd6S4LtAlHetPPv30/view?usp=drive_web)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?usp=drive_web&tab=t.p7wmbou5zhlc) 

  
  

### **Resumo**

Reunião de alinhamento técnico definindo a priorização de tarefas e a arquitetura operacional do sistema Zorro.  
  
**Cadência e priorização operacional**  
Reuniões passarão a ocorrer semanalmente para ajustar a demanda. Priorização seguirá critérios de SLA e faixas de atraso para organizar as tarefas automaticamente.  
  
**Modelo de orquestração**  
Decidiu-se adotar o modelo de puxada, onde o operador solicita a tarefa via interface, garantindo controle sobre a disponibilidade do sistema.  
  
**Desafios técnicos de concorrência**  
Identificou-se falha de atribuição simultânea de propostas por múltiplos analistas. A equipe buscará suporte técnico para implementar uma solução definitiva de bloqueio e evitar conflitos.

  
  

### **Próximas etapas**

  - \[Andre Da Silva Cardoso, Kauan Takeda, Dalton Concencio, Naionara Ramos De Maceda\] Preparar documentação técnica: Compilar o documento de requisitos técnicos com fluxos de trabalho, casos de uso e campos necessários para a carterização e enviar por e-mail para o time de suporte.
  - \[Dalton Concencio\] Adaptar documento técnico: Adaptar o documento compartilhado para incluir as regras de vistoria e liberação, refinando os detalhes técnicos.
  - \[Marcos Custódio\] Acionar suporte Zorro: Reabrir um caso de suporte com o time de desenvolvimento da Zorro para discutir o problema de concorrência na atribuição de propostas.
  - \[Andre Da Silva Cardoso\] Analisar custos: Realizar o levantamento da quantidade de usuários adicionais necessários e calcular o impacto financeiro para a próxima reunião.
  - \[The group\] Agendar reunião técnica: Agendar chamada com Thairinck Silva para discutir os detalhes técnicos de implementação e avaliação de necessidades no CRM.

  
  

### **Detalhes**

  - **Frequência de reuniões e modelo de cobrança do Zorro**: Andre Da Silva Cardoso sugere que as reuniões passem a ter uma cadência semanal devido à crescente demanda de diversos times pela funcionalidade de carterização no Zorro ([00:00:09](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.xonjfpfg7cbz)). Marcos Custódio esclarece que a cobrança do Zorro é realizada por usuário e não por consulta de API, sendo esta última irrelevante no contexto financeiro global em comparação aos custos de licenciamento ([00:01:27](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.w5gw62sido62)). Andre Da Silva Cardoso planeja avaliar o custo-benefício de separar usuários para as tarefas de carterização para otimizar o uso de tokens de API, embora precise verificar o volume de chamadas esperado ([00:03:13](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.8rgk691nb3vd)).
  - **Iniciativa de carterização para Auto Equity e critérios de priorização**: A próxima iniciativa focará na carterização do Auto Equity e em decisões assistidas ([00:03:13](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.8rgk691nb3vd)). Dalton Concencio detalha a lógica de priorização: o sistema deve considerar o SLA como primeira camada de decisão ([00:05:32](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.evs96bqel6ui)) ([00:08:58](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.qwbvsk5mq4ix)). Se houver tarefas vencidas, a ordenação prioriza a faixa de atraso e, em seguida, a prioridade da tarefa; caso não haja tarefas vencidas, a ordenação ocorre pelo menor prazo final ([00:07:44](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.3gx1hipqcyy)). A regra inclui a classificação de tarefas em uma escala de 0 a 6, cobrindo fluxos normais, retrabalho e erros operacionais ([00:05:32](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.evs96bqel6ui)) ([00:08:58](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.qwbvsk5mq4ix)).
  - **Modelo de orquestração de tarefas**: O grupo discute se a orquestração deve ocorrer via "empurrada" (sistema enviando registros aos operadores) ou "puxada" (aplicação Creditas buscando os registros). Optou-se pelo modelo de puxada, onde o operador aciona um botão na interface. O sistema deve calcular as regras de prioridade antes de entregar a tarefa ou, caso não haja tarefas disponíveis, retornar uma mensagem indicando a indisponibilidade, permitindo ao gestor ajustar as prioridades da fila conforme necessário ([00:10:04](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.rz537qcdc02n)).
  - **Requisitos de desenvolvimento técnico**: Thairinck Silva solicita a definição precisa das regras de negócio, campos e critérios no CRM para iniciar o desenvolvimento da consulta que o operador acionará ([00:11:15](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.qb549tby2mus)). Marcos Custódio utiliza o exemplo do módulo "Autofim" para ilustrar a estrutura necessária, que envolve quatro módulos principais: Contato (cliente final), Deals (tarefas), Filas e Usuários CRM (consultores Creditas) ([00:13:38](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.hxbhz1vl6o0u)).
  - **Considerações sobre estrutura de módulos e custo de usuários**: Andre Da Silva Cardoso e Kauan Takeda discutem formas de manter os custos controlados, evitando o licenciamento excessivo de usuários, e consideram a possibilidade de utilizar status em vez de usuários individuais para a carterização, embora Marcos Custódio alerte sobre o risco de atingir limites de crédito de API, conforme lições aprendidas anteriormente com o projeto de Mocelin ([00:18:08](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.gxhgtcez8yvf)). O grupo confirma que cada unidade de negócio, como Auto Equity ou Decisões Assistidas, terá seu próprio pipeline e módulos específicos, seguindo o espelho do que já é utilizado em outras áreas ([00:17:07](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.4oqriw2gnou6)) ([00:22:58](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.xh15ix76xadd)).
  - **Integração de fluxos de trabalho (workflows)**: Thairinck Silva explica que, além da carterização inicial, é possível utilizar automações e fluxos de trabalho dentro do CRM para realizar operações independentes baseadas em mudanças de status. Fica definido que uma pessoa da equipe técnica entrará em contato com Thairinck Silva para marcar uma reunião específica sobre a construção e avaliação dessas necessidades de workflow ([00:25:09](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.ryb8wvbr2vih)).
  - **Conflito de concorrência na atribuição de tarefas**: Naionara Ramos De Maceda identifica um problema técnico crítico: quando dois analistas clicam simultaneamente no botão de buscar proposta (com diferença de milissegundos), o sistema entrega a mesma proposta para ambos, gerando conflitos de comissão. Thairinck Silva sugere a avaliação de soluções externas, como o uso de webhooks para introduzir um atraso, enquanto Marcos Custódio recomenda reabrir um caso junto ao suporte do Zorro para buscar uma solução definitiva, visto que não há um procedimento padrão atual para este caso ([00:27:40](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.gow052ol6y91)).
  - **Próximos passos e alinhamento da documentação**: Andre Da Silva Cardoso orienta a equipe a preparar a documentação com os fluxos e casos de uso, utilizando como base o Google Doc compartilhado por Dalton Concencio ([00:29:46](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.t2y12127typ5)). Este material será enviado por e-mail para o canal de suporte centralizado indicado por Marcos Custódio para dar continuidade ao desenvolvimento ([00:30:54](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.df6d3466t0jr)). Andre Da Silva Cardoso tratará a questão do custo de usuários adicionais com a área responsável e, por fim, o grupo decide cancelar a reunião diária (daily) de hoje por considerar que os próximos passos já estão definidos ([00:32:03](https://docs.google.com/document/d/1toXftZLaLNiVve71nwHq6nPpkgtjeqRT-Rp6TYCvtAU/edit?ouid=108913238464406425154#heading=h.butrqxnik6jv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OtVVf5Ul_s64USNwOZQ2DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 26, 2026

## **Alinhamentos WebPeak: Carteirização Decisões Assistidas - Transcrição**

### **00:00:09**

  

**Thairinck Silva:** Bom dia, And. Tudo

**Andre Da Silva Cardoso:** E aí, T?

**Thairinck Silva:** bom?

**Andre Da Silva Cardoso:** Tudo bem?

**Marcos Custódio:** Bom dia.

**Andre Da Silva Cardoso:** E Marcos, tudo bem? Deixa eu ver só confirmar aqui que a minha equipe tá tá

**Marcos Custódio:** Beleza.

**Andre Da Silva Cardoso:** chamada.

**Dalton Concencio:** Bom dia.

**Andre Da Silva Cardoso:** Bom dia, Dalton.

**Dalton Concencio:** Bem por aí, gente?

**Marcos Custódio:** Tudo

**Andre Da Silva Cardoso:** Tranquilo, tá?

**Dalton Concencio:** Não,

**Marcos Custódio:** bem?

**Andre Da Silva Cardoso:** A Nai e o Kauan tão tão confirmados quem quem realmente importa.

**Dalton Concencio:** tá.

**Andre Da Silva Cardoso:** Cara, vou te dizer, essa, eu imagino que essa reunião se torne uma cadência semanal, se possível, porque a talvez não toda, não exatamente semanal, porque a gente provavelmente faz uma coisa, vai desenvolver, porque a quantidade de pessoas que está pedindo carterização na Zorro é quantidade de times, né, que estão enxergando eh que o nome

**Marcos Custódio:** tem o valor aí, né?

**Andre Da Silva Cardoso:** Exatamente. Oportunidades, né, nessa carterização. Então, assim, inclusive, isso é uma pergunta que eu gostaria de saber.

**Marcos Custódio:** Entendi.

**Andre Da Silva Cardoso:** Como a gente vai converso, né?

  
  

### **00:01:27**

  

**Andre Da Silva Cardoso:** Eh, não, provavelmente não sou eu que decido. Vão ser o pessoal da própria Creditas tem uma um time, mas eu gostaria de passar isso para eles, porque eu lembro que no final do ano passado eh é por usuário,

**Marcos Custódio:** É por usuário, André. É por usuário, tá? É por usuário. Inuma assim,

**Andre Da Silva Cardoso:** tá ótimo.

**Marcos Custódio:** é por usuário. E aí o usuário tem um valor de lista,

**Andre Da Silva Cardoso:** Perfeito.

**Marcos Custódio:** mas acredito é um valor negociado. Não sei o valor exato agora, tá?

**Andre Da Silva Cardoso:** Tem não, isso é só para ter uma noção mesmo.

**Marcos Custódio:** Mas cada usuário ele tem acesso ao sistema.

**Andre Da Silva Cardoso:** Bom dia, né?

**Marcos Custódio:** E aí o usuário, o o fato dele ter o acesso não é somente, mas meus usuários não logam na ferramenta. Eu sei que tem vários que não logam diretamente na Zor,

**Andre Da Silva Cardoso:** Sim,

**Marcos Custódio:** né?

**Andre Da Silva Cardoso:** sim.

**Marcos Custódio:** Mas aí esse usuário ele consome os recursos, né? Aí a caracterização é um assim na boa,

**Andre Da Silva Cardoso:** Entendi.

**Marcos Custódio:** tá? É um tipo de 1000 recursos que a gente tem dentro do

  
  

### **00:02:20**

  

**Andre Da Silva Cardoso:** Sim, sim,

**Marcos Custódio:** CRM.

**Andre Da Silva Cardoso:** tenho certeza. Sem, sem dúvida. Eh, é porque na verdade, eh, a ideia é, eu fico porque no final do ano passado a gente teve que pedir a adição de porque, se eu não me engano, a quantidade de consultas a API consome um valor também. Eu tô lembrando

**Marcos Custódio:** É, é, ó, existe essa,

**Andre Da Silva Cardoso:** errado?

**Marcos Custódio:** esse ponto da API, OK? Mas API é na boa, ó, palavra palavra popular, né? dinheiro de pinga, ó, comparando aí com o com o valor do do usuário.

**Andre Da Silva Cardoso:** Ah, sem dúvida. Sim, sim,

**Marcos Custódio:** Mas aí é importante saber também assim que quanto mais usuários entram, mais crédito de API você tem. Um usuário,

**Andre Da Silva Cardoso:** tá.

**Marcos Custódio:** ele vai te dar lá uma quantidade de de crédito de API numa janela de 24 horas,

**Andre Da Silva Cardoso:** Isso é bom. Ótimo.

**Marcos Custódio:** né?

**Andre Da Silva Cardoso:** É,

**Marcos Custódio:** Ele se multiplica na

**Andre Da Silva Cardoso:** eu eu Show. E por que que eu pergunto isso?

**Marcos Custódio:** organização.

**Andre Da Silva Cardoso:** Porque eu vou puxar isso com o maçã.

  
  

### **00:03:13**

  

**Andre Da Silva Cardoso:** Porque eu acredito que a gente separar cada uma das pessoas que tá querendo usar a carterização por usuário pode ajudar a gente na parte de custo, né, na E porque em vez da gente ter um usuário e talvez ter que aumentar a

**Marcos Custódio:** Mhm.

**Andre Da Silva Cardoso:** a quantidade de de tokens de API, né, para chamadas na API, a gente talvez tenha um usuário separado, mas aí eu tenho que ter uma noção da da do volume de chamadas que a gente vai ter, Mas a princípio a ideia é essa,

**Marcos Custódio:** Sim.

**Andre Da Silva Cardoso:** tá? Deixa eu ver aqui. Cara, eu acho, deixa eu ver. É, a gente tem que esperar mais algumas pessoas. Vou dar mais uns, não.

**Marcos Custódio:** Угуm.

**Andre Da Silva Cardoso:** Tá, eu acho que a gente pode começar. Eh, essa semana a gente conversou muito sobre os próximos passos que a gente vai tomar, né? Eh, as nossas próximas iniciativas serão eh a carteirização do auto equity, né, como a gente já tava falando,

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** e era aquela parte sobre decisões assistidas e de tarefas, né, na Kauan, vocês têm trouxeram tem alguma coisa que vocês que a gente tenha levantado? Como é que a gente vai fazer?

  
  

### **00:04:30**

  

**Andre Da Silva Cardoso:** Que que a gente tem de de contexto pra gente trazer? Ou ou não tem específico?

**Naionara Ramos De Maceda:** Hum. Específico, não. que estava mesmo esperando eh nome de função,

**Andre Da Silva Cardoso:** Ah,

**Naionara Ramos De Maceda:** esse tipo de coisa, para ver como é que a gente vai fazer a integração ali com ส.

**Andre Da Silva Cardoso:** tá. Então eu vou deixar eu vou deixar vocês falarem tecnicamente como a gente segue e aí eu tô aqui acompanhando. Qualquer coisa tô para tirar dúvida.

**Kauan Takeda:** Так. Yeah.

**Dalton Concencio:** Ô, gente, eu levantei a mão porque na outra reunião nós tínhamos comentado um pouco sobre aqui, né, entre formalização e BP,

**Marcos Custódio:** Угу.

**Dalton Concencio:** a gente trazer eh como que idealmente seria as regras ali para fazer essa carterização, né? a gente fez um um primeiro mapeamento ali. Eh, confesso que acabei foquei muito na parte da emissão, né, que seriam as tarefas mais prioritárias, acabei deixando vistoria e liberação de lado, mas eh até porque também na nova arquitetura a gente tem tratado mais da emissão do que necessariamente da vistoria e da liberação.

  
  

### **00:05:32**

  

**Dalton Concencio:** Então eu vou editar depois da da vistoria e da liberação. É, mas a princípio assim, hoje a gente considera sempre o o SLA, né? E aí a gente tem ali alguma algumas variáveis que t relação com o que é definido pelo pessoal da consultoria, coisas do negócio, né, no caso. E e daí, deixa eu só pegar o arquivo aqui e eu eu fiz um arquivo assim bem detalhado, porque são contextos bem específicos por aqui, mas tem uma parte aqui que eu deixei uma regra resumida. Ah, pera aí. Nossa, meu computador também, ele tá me ajudando bastante agora. Bom dia, Nati. Bom, a gente tinha comentado assim, né, que na real seria então a gente trazer premissas

**Marcos Custódio:** Угуm.

**Dalton Concencio:** específicas para as pessoas, né? Então eu defino primeiro como é que cada pessoa tá habilitada para atender e depois a gente eh daria para ela, né, o lead ali, né? Então, eh, a gente partiu do princípio que eu iria, por exemplo, de prioridade zero até prioridade seis, por exemplo, considerando tarefas de retrabalho, eh, tarefas que tiveram erro, tarefas que seriam prioridade e aquelas que estão dentro do fluxo normalmente, né?

  
  

### **00:07:44**

  

**Dalton Concencio:** Então, meio que a regra resumida seria primeiro identificar, né, que que a pessoa tá habilitada para atender entre essas tarefas disponíveis ali a entender qual é a classificação que elas estão, calcular qual é o prazo final para o atendimento, entender se existe alguma tarefa vencida, porque aí a ideia seria, né, tipo, atender tudo que tá vencido primeiro por conta do SLA e depois entrar no SLA normal, né? Então, se houver tarefa vencida, vai ordenar primeiro por faixa de atraso e dentro da mesma faixa ordenar pela prioridade aqui e e aí entregar qual é a que tá com o prazo final vencido, né? Então, se eu sou um analista que atende tudo, eu deveria apertar lá e vir o mais antigo de todos que tá parado lá na fila aguardando, né? E caso, se não houver nenhuma vencida, daí eu vou sempre pelo menor prazo final. Por que que eu digo isso? Nesse mês, exatamente aqui, a gente tá num volume baixo, então eu não tenho nada vencido na minha fila, tá todo mundo pegando tudo muito rápido, mas se a gente pegar um cenário,

**Marcos Custódio:** Угу.

**Dalton Concencio:** por exemplo, de fevereiro ou de outubro, que tá logo aí para chegar aí, que geralmente onde a gente tem bastante demanda, as coisas passam de 24 horas na nossa fila.

  
  

### **00:08:58**

  

**Dalton Concencio:** Então, seria mais ou menos isso, né? Eu posso depois mandar o documento certinho aqui, tá? Mas eh é meio que isso, assim, o SLA seria a primeira camada de decisão, daí a gente consa,

**Marcos Custódio:** Угуm.

**Dalton Concencio:** por conta disso sempre o atraso. Se não tiver atraso, a gente considera o que foi organizado no negócio como prioridade de atendimento. Então, erro operacional, retrabalho, coisas que a gente deveria fazer manualmente primeiro, né? Eh, aí meio que talvez isso que entre na parte lá do Zorro, que seria eh permitir configurar as atividades que cada pessoa pode realizar, permitir classificar as tarefas, né, de zero até seis.

**Marcos Custódio:** Aí só para só só perguntou essas quando você se refere lá a tarefa é o é

**Dalton Concencio:** Pode falar.

**Marcos Custódio:** o equiparável lá do do Lap, né, que o Mocelinho ele trata lá, né? É aquele aquele registro, não.

**Dalton Concencio:** Isso é isso é entenda como tarefa,

**Marcos Custódio:** Perfeito, perfeito, perfeito, perfeito.

**Dalton Concencio:** tipo o que a pessoa vai precisar pegar para fazer, tá?

**Marcos Custódio:** Ô, e aí uma outra pergunta. No último papo, a gente tinha parado ali naquele lá assim, ó, hoje como que nós vamos orquestrar isso, né?

  
  

### **00:10:04**

  

**Marcos Custódio:** Se é no modelo de Azorro empurrando esses registros para os operadores, OK? ou a aplicação creditas puxando isso para os

**Dalton Concencio:** Eh, a princípio,

**Marcos Custódio:** operadores.

**Dalton Concencio:** a como a gente tinha comentado que essa questão da empurrada não teria como colocar uma pausa, né, que cairia pras pessoas,

**Marcos Custódio:** É isso. É isso.

**Dalton Concencio:** a gente pensou na puxada mesmo. Então,

**Marcos Custódio:** Tá bom.

**Dalton Concencio:** a regra tá meio que definida para quando a pessoa apertar no botão, precisa ter acontecido tudo isso antes para entregar para ela dentro dessa ordem,

**Marcos Custódio:** Entendi,

**Dalton Concencio:** quando ela apertar lá no botão.

**Marcos Custódio:** entendi.

**Dalton Concencio:** Eh, e aí seria isso,

**Marcos Custódio:** Tá.

**Dalton Concencio:** né? ter os critérios de prioridade ali, calcular quais são as tarefas, né, que seria a LAP, eh, se tem vencido e não vencido, aplicar essas faixas de atraso, a prioridade delas quando houver e se não tiver tarefa disponível, né, eh, retornar como sem tarefa disponível. Por que que eu digo isso? Hoje a gente eh, e não precisa ser assim, tá? Mas é que é difícil pensar numa coisa totalmente nova quando a gente não olhou ainda para ela, né, para esse fluxo.

  
  

### **00:11:15**

  

**Dalton Concencio:** Mas meio que quando eu preciso focar em um perfil específico, eu coloco algumas pessoas atendendo só aquele perfil e aí eu faço aquela fila andar mais rápido.

**Marcos Custódio:** Угу.

**Dalton Concencio:** Então meio que essa necessidade seria também essa. E aí quando não tiver tarefa disponível, né, indicar que não tem, porque aí eu consigo dizer, bom, essa fila zerou, eu posso colocar mais prioridades para essa pessoa atender.

**Marcos Custódio:** OK, OK. Ô, Tik. Eh, aí pessoal, Tik que desenvolveu,

**Thairinck Silva:** Opa,

**Marcos Custódio:** ajudou no desenvolvimento ali com o com Moncelin lá naquele momento, né? E aí, assim, a gente precisa basicamente aqui é de um módulo, certo, Eric?

**Thairinck Silva:** tem.

**Marcos Custódio:** A gente precisa depois eh disponibilizar uma consulta com esses critérios. Você pode falar um pouquinho mais aí?

**Thairinck Silva:** É, aí o que eu precisaria, tá, em ponto de desenvolvimento é ter bem as regras definidas, eh, para paraa puxada, né? Porque vocês vão apertar um botão do lado de vocês, eu vou ter que rodar uma espécie de consulta do meu lado e devolver se possui ou não. Dentro dessa consulta, eu percebo que tem várias regras de negócio para devolver a tarefa mais o usuário que vai puxar essa tarefa, certo?

  
  

### **00:12:38**

  

**Thairinck Silva:** Aí eu só precisaria ter bem definido as regras e os critérios, né? Quais campos a gente vai utilizar no CRM e para fazer esse filtro, tá? Então, para começar o desenvolvimento, acho que esse é o principal, né? Tem os módulos, os campos e os critérios bem definidos para aplicar as regras de negócio,

**Marcos Custódio:** Aí,

**Thairinck Silva:** tá?

**Marcos Custódio:** traduzindo o que o Tá falando aí, o Dalton mostrou a regra escrita, OK? Aí, traduzindo agora pro nosso mundo, tá? Vou compartilhar minha tela. Eh, eu tô pegando o exemplo lá de alto fim, tá? É, vocês acham que é o exemplo mais coerente aí, gente? Aí vocês me guiem, tá? Porque eu sei que tem vários outras, tem outros módulos aqui, né, de outras áreas que

**Andre Da Silva Cardoso:** É, mas nesse eh nesse primeiro momento eu acho que funciona bem.

**Marcos Custódio:** utilizam

**Andre Da Silva Cardoso:** Eu acho que essa ideia é justamente se vocês pass, eu acho que a gente pode fazer uma situação, vocês passam pra gente o que a gente precisa, precisa passar para vocês, a gente passa para vocês e aí depois a gente conversa sobre isso.

**Marcos Custódio:** não, já vou te passar, já vou te falar agora eh nesse momento,

  
  

### **00:13:38**

  

**Andre Da Silva Cardoso:** E a maravilha. M.

**Marcos Custódio:** porque, ó, autofim, ele tem essas dependências aqui, tá? São quatro módulos. Contato, que é a pessoa em si, né, o o cliente final Creditas. Vocês vão ver também o deals, que é o vínculo, né, que são as tarefas, como vocês estão chamando, beleza? Aí você tem as filas também aqui, né, que é as filas que vão controlar essas regras, ó. Aí eu tô mostrando o de alto fim especificamente, tá? Eh, se a gente falasse, pô, isso aqui não cabe para essa operação, a gente criaria uma outra regra de fila. Perfeito. Então, fila, vocês estão vendo aqui nome da fila, produto, né? Prioridade SLA, os usuários que recebem aqui é o MET que eu vou ter aí dos usuários da aplicação Creditas aqui na Zorro, né, para eles poderem consumir esses recursos. Eh, e aí o de efetivamente aqui eu acho que tem mais coisas aqui, tá? Eh,

**Andre Da Silva Cardoso:** ali.

**Marcos Custódio:** isto daqui

**Andre Da Silva Cardoso:** Desculpa só voltando um pouquinho ali.

**Marcos Custódio:** e

**Andre Da Silva Cardoso:** O último que você falou era qual o anterior é o pessoal são os consultores de Acreditas, né?

  
  

### **00:14:47**

  

**Marcos Custódio:** isso,

**Andre Da Silva Cardoso:** Dentro da fila.

**Marcos Custódio:** exato. Aqui assim,

**Andre Da Silva Cardoso:** Tá.

**Marcos Custódio:** ó, são as pessoas, isso aqui são usuários CRM, tá?

**Andre Da Silva Cardoso:** É, eles são usuários CRM. Perfeito. Usuários do Zro. Tá.

**Marcos Custódio:** Aí esses caras aqui que a gente precisa licenciar nessa nova operação aí dentro do deal, ó, aqui o o deal seria um novo módulo que a gente vai criar aqui, né, para a gente vem separando, né, de acordo com as operações. Esse layout aqui a gente precisa que vocês compartilhem, ó.

**Kauan Takeda:** Eh, essas informações aí vão servir para a gente fazer as prioridades, as regras de negócio que o T comentou, né?

**Thairinck Silva:** Iso.

**Marcos Custódio:** É isso,

**Kauan Takeda:** É isso.

**Marcos Custódio:** é isso, é isso. Ó, lá pelo pelo que eu entendi lá naquele momento lá,

**Kauan Takeda:** Tá?

**Marcos Custódio:** e aí digo isso porque eu não tive acesso à aplicação Creditas, né? Mas lá na regra do Mcelin, isso daqui é apenas uma parte do da tabela completa. Essa parte é a necessidade para carterização. Então, pô, preciso ter todos os dados aqui, não, porque o operador tá trabalhando na aplicação Creditas, mas o que é necessário para fazer a carterização aí a gente precisa ter aqui dentro, né?

  
  

### **00:16:04**

  

**Marcos Custódio:** Aí no geral o que que o tem um botão na aplicação Creditas, né? Aí a gente desenvolve aqui dentro com base na fila e com base nesse nesse de é que aqui na na do Mcelin tem esse lance da garantia. Eu não sei se para vocês tem também, tá? Que aí é um um outro módulo, mas ele é bem bem pequeno.

**Kauan Takeda:** Ja.

**Marcos Custódio:** Eu aí tá isso aqui usa também na carteirização para gerar a função lá para você dizer quem que é o registro.

**Thairinck Silva:** Cara,

**Marcos Custódio:** usa.

**Thairinck Silva:** usa

**Marcos Custódio:** Tem, você consegue resgatar depois a regra lá,

**Thairinck Silva:** assim, o fez algumas alterações, mas eu tenho mais ou menos lá o o contexto inicial,

**Marcos Custódio:** né?

**Thairinck Silva:** tá?

**Kauan Takeda:** Mas, mas essa parte aí usa porque precisa para Zorro ou usa para fazer uma regra que a gente quis, que a gente acredita quis?

**Thairinck Silva:** Cara, eu vou ter

**Marcos Custódio:** É que acredita que com certeza acredita que,

**Kauan Takeda:** Tá,

**Marcos Custódio:** tá?

**Kauan Takeda:** tá bom. Então a gente tem que ver as nossas regras aqui para ver se vai continuar precisando ou não,

**Marcos Custódio:** É isso. Perfeito. Ó, o que eu tenho certeza, nós vamos ter contato,

  
  

### **00:17:07**

  

**Kauan Takeda:** tá?

**Marcos Custódio:** com certeza, porque tem uma pessoa vinculada lá para entrar em contato. Beleza. Aqui tá o telefone lá, o e-mail do cara. Eh, o o que eu tô chamando aqui de, né, mas de vocês vai ser lá o pipeline da área, que esse aqui é o mais importante,

**Andre Da Silva Cardoso:** cada um. Só, só complementando,

**Marcos Custódio:** ó.

**Andre Da Silva Cardoso:** o D pode ser, a gente pode ter mais de uma, de uma situação, tá? O D do nosso lado do Kauan e Nai e eh vai ser uma isso, falando decisões assistidas, vai ser uma uma determinada tarefa. a gente vai ter um identificador único para aquela tarefa. Eh, e aí a gente tem que pensar, ka, como é que a gente faz se a gente cria um identificador especial? Porque não adianta a gente usar o da Lap, porque não é só a Láp, né? O é a situação da Láp específico. Mas a gente vai pensar nisso. Eh, a fila, OK, a gente, a nossa vai ser provavelmente decisões assistida,

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** vai ser uma específica. O do Dalton vai ser outra, né?

  
  

### **00:18:08**

  

**Andre Da Silva Cardoso:** Eh, provavelmente para auto equity. Aí a gente vai ver. E o consultor realmente são pessoas são os consultores, podem ter pessoas diferentes pra gente também. O que eu tava pensando só e aí Marcos, isso é uma dúvida técnica. em vez de ter uma vários consultores, a tarefa tem também pra gente fazer no mesmo estilo. Exatamente. Boa. É, em vez da gente ter diversos consultores, a gente poderia ter apenas uma pessoa. Só que se a gente só tivesse uma pessoa, a gente não ia conseguir carterizar para aquela pessoa,

**Marcos Custódio:** É, é isso. Porque aí,

**Andre Da Silva Cardoso:** né?

**Marcos Custódio:** lembram, lembram daquele recurso lá de carterização que a gente falou? Ele é baseado em usuário,

**Andre Da Silva Cardoso:** Tem.

**Marcos Custódio:** ele não é baseado no registro, né?

**Andre Da Silva Cardoso:** Tá beleza. Tá. É só, eu tô pensando assim uma forma de de vó ser honesto,

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** de não ter tantos usuários para não pagar tanto nesse ponto, porque eu tô pensando aqui hoje carterização, vamos dizer que Autofim tem 15 pessoas, aí vou dizer que o Dalton vai botar mais 20, a gente para para decisões certiza talvez coloque 5, 10. Quando a gente for somando isso tudo, talvez fique, cara, mas se é a empresa decidiu isso, que esse é o objetivo,

  
  

### **00:19:16**

  

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** a gente vai usar o Zorra. Então assim, isso é uma decisão técnica deles. O que tô pensando em alternativas financeiras pra gente ter uma uma diminuição nisso, mas isso aí é outra coisa. Olha lá, ó, 45 analistas. Então isso talvez a gente tenha que que dar uma pensada só. Então, a gente tem que ver o custo, tem que fazer uma uma análise de custo disso.

**Thairinck Silva:** Ja.

**Andre Da Silva Cardoso:** Mas diga lá,

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** Kauan.

**Kauan Takeda:** Eh, eu tava vendo uma, na verdade, tava estudando um pouco sobre Hoground dentro do da Zorro com algumas formas e ele

**Marcos Custódio:** B

**Kauan Takeda:** deu umas soluções que eu acho que dá para encaixar aqui, que era basicamente Você vai dois consultores, ele tinha proposto de uma forma, mas eu acho que dá para encaixar, tipo, dois consultores, um falado descarterizado e um carterizado. E daí em uma das dessas propriedades aí, acho que detalhes, não sei como é chamado, aí colocava para quem tava carterizado, sabe? não necessariamente pro um usuário. Então ele ficava alterando só a caracterização e descarcterização de como usuário mesmo da Zorro, eu usava mais como um status, sabe?

  
  

### **00:20:34**

  

**Kauan Takeda:** Daí ele ficava treinando assim.

**Marcos Custódio:** Uhum.

**Kauan Takeda:** Não sei se realmente é possível. Eu sei bem pouco de Zorro, na verdade.

**Marcos Custódio:** ele vai trabalhar com dois usuários, da mesma maneira que eu trabalharia aqui com 1000, OK? Eh, aí você tem que adaptar sua regra. Só que aí, gente, que vocês têm que pensar é que a Zorro também é macacia, tá? Eh, você poderia fazer isso aqui com um usuário, poderia fazer isso com um usuário, só que você vai ter volume, eles vão te brecar nos créditos de API. O crédito de API ele é bem barato comparando ao usuário, só que ele te deixa vulnerável em algumas situações. Você não previu a quantidade de crédito da API e a aplicação para, você entendeu? Aí a gente discutiu sobre isso no início. Mocelin inclusive eh tentou trabalhar em um momento com uma quantidade reduzida de usuários e a gente impactou nisso, né? parou, parou nisso, teve um impacto nessa, nessa questão da distribuição. Aí eu tô compartilhando aqui já por conta das lições aprendidas também, né? Porque naquele momento falou minha, qual foi minha fala, né? É desesão do negócio, vocês podem seguir assim, mas eu deveria ter dito que olha, isso vai gerar um impacto mesmo.

  
  

### **00:21:47**

  

**Marcos Custódio:** Eu não deixei tão claro quanto eu estou deixando agora, tá? Então, eh, é uma decisão que vocês podem tomar. E aí a gente seguiu essa linha hoje que é muito mais fácil de replicar já baseado nessa maneira, entendeu? a gente teria um a mudança de um processo hoje que já tá bem definido aqui dentro para fazer esse desenvolvimento e trazer para para vocês. Mas hoje aí naquele momento também, né, eh a Zorra ela fez essa condução aí de de um preço diferenciado para viabilizar isso, que no passado era feito um seos force isso daí,

**Kauan Takeda:** Угуm.

**Marcos Custódio:** né, tinha lá os seus forces fazia tal. Então que eu posso garantir para vocês, tá? Eh, talvez menos da metade do que era Seos Force comparando com a Zorro hoje, gente. Mas, ó, e essa essas informações aqui, ó, é o que vão guiar o Tire que a fazer essa função para depois para devolver os registros,

**Kauan Takeda:** Угу.

**Marcos Custódio:** né? Eh, o devolver o registro, quem seleciona é o é o Hobbing. Só que você aqui dentro tem uma vai vai ter uma quantidade, né? Se eu olho aqui, por exemplo, pipeline lá do Mcelin tem produção lá, existe uma quantidade de registros aqui dentro, né?

  
  

### **00:22:58**

  

**Marcos Custódio:** Então, para acertar qual é o o correto, depende muito dessa função e desses campos aqui, ó. Se se é uma coisa que a gente precisa ter no próximo ou durante essa semana pra gente tornar isso possível, é esse layout aqui, tá? Do que a gente tá chamando aqui de tarefas. Aí vocês vão falar assim: "Pô, são,

**Kauan Takeda:** Tá.

**Marcos Custódio:** eu vou colocar duas unidades aqui de negócio novas". Aí eu criaria dois dios desse aqui, tá? Vejam quando eu olho parcerias B2B,

**Kauan Takeda:** Угу.

**Marcos Custódio:** ele também tem aqui o seu pipeline de oportunidade, né? Quando eu olho aqui no benefício BC também tem a sua oportunidade. A gente vai seguir essa mesma linha, tá? Eh, na composição dos módulos aqui,

**Andre Da Silva Cardoso:** Vem sim.

**Marcos Custódio:** tá? O que a gente o que a gente acaba usando espelho para todos?

**Andre Da Silva Cardoso:** Não.

**Marcos Custódio:** Contato,

**Andre Da Silva Cardoso:** Eh,

**Marcos Custódio:** contas, tarefas, meetings, entendeu? Os demais são todos personalizados de acordo com as unidades.

**Andre Da Silva Cardoso:** sim. Não, isso é melhor mesmo pra gente não ter uma dor de cabeça de ter que fazer uma coisa tão genérica que atenda todo mundo.

  
  

### **00:24:03**

  

**Andre Da Silva Cardoso:** Eu não acho que vale a pena não. Eu acho que é mais interessante cada um ter o seu modelo. Eu também não sei o quanto, quantas quantas caracterizações, entre aspas, a gente vai ter, tá? Mas num primeiro momento, ontem a gente teve uma reunião na Ikauan, vocês estavam ontem, né, de PIP? Acho que não, né, cara? Ontem a gente teve uma reunião de 4 horas que era falando de interdependências e programação para Q3.

**Marcos Custódio:** Угу.

**Andre Da Silva Cardoso:** A quantidade de gente que botou CJIT como dependência porque queriam fazer algum tipo de carterização, entendeu? São absurdas. Então assim, é importante a gente ter isso bem definido. Por quê? Porque o nosso time é quem vai definir a as melhores práticas e outras pessoas vão usar,

**Kauan Takeda:** Оп.

**Andre Da Silva Cardoso:** entendeu? Mas e eh cada um vai ter direito, entre aspas, a fazer a sua forma, como a gente teve essa conversa essa semana com seguros, né, só trazendo essa informação.

**Marcos Custódio:** Sim.

**Kauan Takeda:** Uhum. Eh, então, tentando resumir um pouco a são os tok points que a gente tem com azorro.

  
  

### **00:25:09**

  

**Kauan Takeda:** Vão ser um para criar vai uma deal, digamos, né? para inserir uma uma nova tarefa na fila, né? Esse é um to point. Outro é para quando a gente tem clica no botão e carteriza, certo? E tem mais algum, por exemplo, precisa de um para sei lá, a gente falar que a proposta tá concluída. Isso é necessário para ou não?

**Marcos Custódio:** Ó, TC, você pode falar um pouquinho mais

**Thairinck Silva:** É, eu ia comentar isso. O Mcelin ali no projeto dele,

**Marcos Custódio:** aí?

**Thairinck Silva:** ele utiliza uma série de automações dentro do próprio CRM. Eh, então, por exemplo, assim, você pode atualizar um status e ter um fluxo de trabalho ali dentro com uma função, uma automação que faça determinadas ações. Então, a gente consegue fazer outras operações ali independentes do CRM, sem você precisar atuar de fato do seu sistema para cá. Eh, aí de novo, a regra de negócio ali o que vai editar. O que que eu sugiro, né? que seja uma pessoa da equipe de vocês. Faça uma chamada comigo. A gente pode marcar uma hora, não precisa envolver todo mundo.

  
  

### **00:26:20**

  

**Thairinck Silva:** Acho que não, não precisa botar o fórum completo, tá? Mas eh façam uma chamada comigo pra gente bater ali como é que vai construir e avaliar essas necessidades ali, tipo, ah, entrou no status lá, igual o Mcilin tinha status underwriting lá e tudo mais e tinha algumas mudanças ali que ele fazia, tá?

**Marcos Custódio:** E aí,

**Kauan Takeda:** Угуm.

**Marcos Custódio:** esse aqui é um exemplo,

**Andre Da Silva Cardoso:** É, esse é o workflow

**Marcos Custódio:** ó. esses esses essas atualizações aqui,

**Andre Da Silva Cardoso:** mesmo.

**Marcos Custódio:** elas são todas orquestradas aí dentro dessa integração, né? Então, cria depois tem uma série de atualizações aqui, ó, que vão acontecendo e também que orientam o pipeline, né,

**Andre Da Silva Cardoso:** É isso.

**Marcos Custódio:** que vai mover ele aqui dentro das

**Andre Da Silva Cardoso:** Tá, tá no sangue da Nai já, né, Na?

**Marcos Custódio:** etapas.

**Naionara Ramos De Maceda:** É, eu não entendi, desculpa.

**Andre Da Silva Cardoso:** O teu sangue já você participou do autofim, né? essa parte aí de dessa comunicação já tá

**Naionara Ramos De Maceda:** Ah, eh, eu só queria levantar uma dúvida, já que o pessoal da webp que tá aqui, visto que o o Dalton falou que são 45 pessoas, eh, tem um problema que acontece hoje em Altofim, que é nessa questão da da Zorra empurrar a proposta Quando dois analistas clicam no botão de buscar proposta ao mesmo tempo e ao mesmo tempo eu digo milésimos de segundo de diferença, Azorro entrega a mesma proposta para eles.

  
  

### **00:27:40**

  

**Marcos Custódio:** Угу.

**Naionara Ramos De Maceda:** Eh, e isso gera um conflito pro pessoal porque eles trabalham por comissão, né? Então, se um eh se um pega uma proposta e termina ela e o outro pega a mesma proposta,

**Thairinck Silva:** F.

**Naionara Ramos De Maceda:** um deles vai ficar sem comissão. Então, queria saber de vocês se tem alguma forma de impedir isso dentro da Zorra.

**Marcos Custódio:** Угуm. E aí, Tik?

**Thairinck Silva:** Não, aí eu tô tô pensando aqui, tá?

**Naionara Ramos De Maceda:** Угу.

**Thairinck Silva:** É porque isso aí eu lembro desse dessa conversa ali com o Mocelin, porque existe realmente um delayzinho, né? Aí assim, ó, dentro da Zorro, eu acho que a gente não conseguiria eh resolver esse problema. Talvez por fora algum algum canal por fora, por exemplo, web Hook.

**Andre Da Silva Cardoso:** Proxy কি?

**Thairinck Silva:** é um hook externo ali que eu coloco um delay e aí eu bato ali nas, mas aí tipo tem que ser avaliado isso aí, não só eh, enfim, tem que ser avaliado se funcionaria ou não, tá? E se é viável, né? Porque a gente estaria utilizando um recurso por fora da Z, né?

  
  

### **00:28:48**

  

**Naionara Ramos De Maceda:** Hum. Beleza. Eu só queria saber se tinha se esse é um problema conhecido e se tinha alguma solução dentro do do

**Marcos Custódio:** Ó,

**Dalton Concencio:** É, esse é um ponto importante mesmo.

**Marcos Custódio:** conhecido,

**Dalton Concencio:** Так.

**Marcos Custódio:** conhecido é eh o que a gente pode fazer eh levar para Zorro esse tema.

**Naionara Ramos De Maceda:** CRM.

**Marcos Custódio:** A gente falou isso aí lá no passado, eh, mas a gente pode reabrir um caso e apresentar lá pro time de desenvolvimento. Acho que é importante, táic?

**Thairinck Silva:** Tá bom.

**Naionara Ramos De Maceda:** Vocês já tiveram algum cliente que passou por isso? que se conseguiu resolver pra gente ter alguma pode

**Marcos Custódio:** Nesse não, nesse sentido exato que que você tá falando.

**Naionara Ramos De Maceda:** usar. Uhum. Beleza? Então,

**Marcos Custódio:** Não,

**Naionara Ramos De Maceda:** a gente pode tentar conseguir uma solução aqui dentro também em paralelo.

**Marcos Custódio:** é isso.

**Naionara Ramos De Maceda:** Obrigada, gente.

**Marcos Custódio:** Que é isso? Bom, aí gente, como que vocês querem conduzir agora aí, ó?

  
  

### **00:29:46**

  

**Andre Da Silva Cardoso:** Eu acho que nesse momento a gente vai ter uma um trabalho de

**Kauan Takeda:** Eu

**Andre Da Silva Cardoso:** separar de preparar documentação com como a gente precisa e trazer para vocês e conversar com vocês como a gente encaixa o que a gente precisa com como como fazer do lado da Zurra. Eu acho que é isso.

**Marcos Custódio:** Uhum.

**Andre Da Silva Cardoso:** Isso a gente pode fazer por e-mail. A gente não precisa esperar uma reunião inteira para isso, entendeu? Então eu,

**Marcos Custódio:** Tá bom.

**Andre Da Silva Cardoso:** eu, Anai e o Kauan e provavelmente o Dalton, a gente conversa, a gente gera documentação com os casos separados, óbvio, e aí a gente passa para vocês por e-mail e a gente fala: "Olha, isso aqui é a necessidade que a gente tem. Aí eu vou tentar, eu, eu, André, vou tentar e Kauan e Dalton. Seria legal se a gente, o Dalton já tem um documentozinho, de repente a gente pode usar até ele de parâmetro, mas a gente também montar o workflow, que é aquele negócio que aconteceu no que tinha no autofine, nes steps underwrite, pending, pending, pá, pá, pá,

**Naionara Ramos De Maceda:** Угуm.

**Andre Da Silva Cardoso:** a gente vê qual desenhar o flow dessa dessa estrutura, os os use cases que a gente vai ter mais ou menos e aí o Dalton, um encaixe o que ele tem também ali pra gente passar isso para vocês.

  
  

### **00:30:54**

  

**Andre Da Silva Cardoso:** Eu acho que pelo menos num primeiro momento funciona. Que que vocês

**Marcos Custódio:** Beleza? Não, perfeito.

**Andre Da Silva Cardoso:** acham?

**Marcos Custódio:** Eu só vou pedir a gentileza eh concentrar os e-mails nesse endereço que eu mandei aqui no chat, ó,

**Andre Da Silva Cardoso:** Perfeito.

**Marcos Custódio:** que aí, como eu falei, a gente vai tratar essa demanda aí basicamente com hora de suporte que a gente tem, tá?

**Andre Da Silva Cardoso:** Tá ótimo. 100%.

**Marcos Custódio:** E aí essa esse canal ele ele centraliza todos os atendimentos lá em tickets.

**Andre Da Silva Cardoso:** Tá perfeito. Tá

**Dalton Concencio:** Ô André, eu ia comentar que se você o eu compartilhei o arquivo aqui que é um Google Doc e aí se

**Andre Da Silva Cardoso:** ótimo.

**Dalton Concencio:** vocês quiserem deixar algum comentário lá, porque de uma certa forma ele tá um pouco generalizado, né? E e aí falta realmente essa linguagem mais técnica do que que é que consulta e tudo, mas a gente pode ir adaptando assim. Eu já tinha batido ele com a Natasha e com a Paula,

**Andre Da Silva Cardoso:** Com certeza.

**Dalton Concencio:** que não conseguiu participar por conta daquele conflito que a gente comentou no grupo, né, conflito de agenda, mas aí a gente pode ir usando ele e eu também complemento com a parte da vistoria e tudo para deixar como se fosse um documento único ali de como que esse fundo deveria ser,

  
  

### **00:32:03**

  

**Marcos Custódio:** Mônica pediu acesso ao ao documento aí.

**Dalton Concencio:** tá?

**Marcos Custódio:** Tá

**Andre Da Silva Cardoso:** Beleza, mas eu acho que a gente pode encerrar por aqui hoje. Nesse sentido, né?

**Marcos Custódio:** fechou.

**Andre Da Silva Cardoso:** Que que vocês acham?

**Marcos Custódio:** Estamos

**Andre Da Silva Cardoso:** Alguém ficou com alguma dúvida?

**Marcos Custódio:** falado.

**Andre Da Silva Cardoso:** Porque eu não estou com nenhuma dúvida no momento,

**Dalton Concencio:** Seg

**Andre Da Silva Cardoso:** mas se alguém tiver alguma dúvida, por favor, eu não quero passar por cima de ninguém.

**Naionara Ramos De Maceda:** Minha parte tá claro. Что?

**Marcos Custódio:** Ô,

**Andre Da Silva Cardoso:** Maravilha.

**Marcos Custódio:** é legal também vocês verem lá depois a quantidade de usuários assim adicionais,

**Dalton Concencio:** M.

**Marcos Custódio:** né?

**Andre Da Silva Cardoso:** Ah,

**Marcos Custódio:** Aí eu já consigo trazer o valor na próxima já.

**Andre Da Silva Cardoso:** isso eh, isso aí eu vou ter uma reunião agora 11 horas com a parte de componentes.

**Dalton Concencio:** M.

**Andre Da Silva Cardoso:** E aí isso é uma conversa que eu posso puxar ali, mas que eu também tenho que levar para de para de be, porque essa é uma parte mais complexa um pouco, não complexa no na necessidade, complexa na não depende só da gente.

  
  

### **00:33:04**

  

**Andre Da Silva Cardoso:** Eu vou vou conversar isso bastante com o pessoal pra gente poder ter essa noção.

**Marcos Custódio:** Beleza, é isso.

**Andre Da Silva Cardoso:** Perfeito. Pessoal,

**Marcos Custódio:** Ótimo dia,

**Andre Da Silva Cardoso:** bom dia a todos.

**Marcos Custódio:** hein? Tamamos junto.

**Andre Da Silva Cardoso:** Valeu.

**Marcos Custódio:** Bom final de

**Dalton Concencio:** Tchau pessoal,

**Andre Da Silva Cardoso:** E rapidinho,

**Thairinck Silva:** Valeu, valeu.

**Dalton Concencio:** bem final.

**Andre Da Silva Cardoso:** completamente aleatório,

**Marcos Custódio:** semana.

**Andre Da Silva Cardoso:** imagina e Kauan.

**Thairinck Silva:** Abraço.

**Andre Da Silva Cardoso:** Não, não vamos, não precisa do daily hoje não, tá bom? A gente já discutiu aqui o que a gente vai seguir,

**Naionara Ramos De Maceda:** Beleza, beleza.

**Andre Da Silva Cardoso:** tá bom?

**Naionara Ramos De Maceda:** Valeu,

**Marcos Custódio:** Fechou.

**Naionara Ramos De Maceda:** pessoal.

**Andre Da Silva Cardoso:** Valeu.

**Marcos Custódio:** Valeu,

**Dalton Concencio:** D um abraço.

**Marcos Custódio:** pessoal.

**Andre Da Silva Cardoso:** Tchau.

**Marcos Custódio:** Até mais.

**Thairinck Silva:** Valeu,

**Andre Da Silva Cardoso:** Tchau.

**Marcos Custódio:** Ciao.

**Thairinck Silva:** valeu.

**Marcos Custódio:** Ciao.

**Thairinck Silva:** Tá.

  
  

### **A transcrição foi encerrada após 00:33:32**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
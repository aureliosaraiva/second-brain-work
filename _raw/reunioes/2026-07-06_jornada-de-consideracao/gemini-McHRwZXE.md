# **ð Observações**  

 jul. 6, 2026

## **Jornada de consideração**

convidado [Andre Sanches Baliulevicius](mailto:andre.sanches@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Luccas Speranzini](mailto:luccas.speranzini@creditas.com) [Ana Peres](mailto:ana.peres@creditas.com.br) [~~Fabio Zveibil~~](mailto:fabio.zveibil@creditas.com.br) [~~Vinicius Goromar~~](mailto:vinicius.goromar@creditas.com)

Anexos [Jornada de consideração](https://calendar.google.com/calendar/event?eid=NGZtamY3OHVhNnIwamJmNGtucGxlZnI0MGMgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?usp=drive_web&tab=t.smofrgwayx5i) 

  
  

### **Resumo**

Reunião definiu arquitetura para etapa de consideração com foco em jornada conversacional e consultiva.  
  
**Arquitetura e Escopo Definidos**  
Equipe decidiu criar nova arquitetura específica para a fase de consideração, separando-a da originação. O sistema deve atuar como um assessor financeiro, permitindo exploração multiproduto.  
  
**Estratégia de Experiência Conversacional**  
Foco migrou para jornadas fluidas e conversacionais em vez de formulários estáticos. Definição técnica abrange desde o interesse inicial até a prontidão documental para formalização contratual.  
  
**Otimização de Custos e Identificação**  
Decidiu-se evitar motores de crédito custosos inicialmente para reduzir custos de aquisição. A identificação do usuário ocorrerá de forma gradual, priorizando a segurança sem criar fricção.

  
  

### **Próximas etapas**

  - \[Ana Peres\] Compartilhar aprendizados marketing: Atualizar e compartilhar com o time os resultados dos testes realizados em marketing sobre a camada de consideração.
  - \[O grupo\] Rever pré-qualificação: Avaliar e revisar a estrutura atual de prequalificação para alinhar com o novo conceito de consideração discutido.
  - \[Gabriela Marques\] Investigar registros históricos: Investigar se existem registros ou dados históricos sobre o processo antigo de atendimento humano em etapas de pré-crédito no MDO.
  - \[Marcos Masuchi\] Criar canal Slack: Criar um canal no Slack para centralizar o resumo das reuniões, a troca de documentos e o acompanhamento das próximas etapas do projeto.
  - \[The group\] Definir etapa consideração: Conceituar de forma clara a etapa de consideração, definindo o ponto de início, o ponto final, o objetivo principal e o que não compõe essa etapa.
  - \[The group\] Ilustrar jornadas: Ilustrar as jornadas do cliente com 10 a 15 cenários típicos e desenhar a experiência ideal focada no viés conversacional.
  - \[Marcos Masuchi\] Agendar reunião: Agendar uma nova reunião do grupo para a próxima semana para discutir o documento estruturado com os pontos amadurecidos.

  
  

### **Detalhes**

  - **Contexto Inicial da Discussão e Arquitetura**: Ricardo Forcano Garcia abriu a reunião revisitando a discussão anterior sobre a modernização da arquitetura de "Autoequity" e a viabilidade de adaptar o componente de "proposals" para cobrir a fase de "consideração". A conclusão, apoiada pela equipe de engenharia, foi que flexibilizar os componentes de originação atuais seria excessivamente complexo e transformador, sendo mais adequado pensar em uma arquitetura ou ferramenta específica para essa etapa prévia ([00:05:17](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.nikpo3vpacqo)) ([00:34:05](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.ndb4h73vu7r1)).
  - **Definição do Funil de Consideração**: Marcos Masuchi delimitou a "etapa de consideração" como o período que ocorre entre a interação inicial da pessoa cliente (estimada em cerca de 10% dos leads) e o momento da originação, onde o cliente está definido e o fluxo de dados está estruturado ([00:08:19](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.8m2gewvs41v)). A equipe concordou que esta fase deve ser separada da aquisição de leads e da jornada de originação, pois envolve um processo mais caótico de exploração e descoberta ([00:09:23](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.kqdiiiz0rkcn)).
  - **Flexibilidade de Produtos e Multiprodutos**: Ricardo Forcano Garcia e Eduardo Maçan destacaram que a arquitetura para esta etapa de consideração deve ser "cross-product", permitindo que a pessoa cliente explore múltiplas garantias ou produtos simultaneamente, podendo inclusive alterar o valor ou o tipo de empréstimo desejado ao longo da jornada ([00:10:34](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.ovdsm14hm0tz)).
  - **Marketing e Estratégia de Captação**: Ana Peres e Aurelio Saraiva pontuaram que as estratégias de marketing atuais focam excessivamente no final do funil de conversão, perdendo oportunidades com usuários que realizam simulações meses antes de originar o crédito ([00:12:49](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.olqbce2g3ybk)). Uma jornada de consideração mais fluida permitiria que marketing trabalhasse essas pessoas de forma mais eficiente ao longo do tempo ([00:13:50](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.uo3j7xmbk09a)).
  - **Refinamento do Conceito de Consideração**: Renato Gonçalves expressou preocupação com a amplitude do termo "consideração", levando Luccas Speranzini a propor uma definição técnica: o processo começa na primeira demonstração de interesse (como o preenchimento de um campo inicial) e termina quando a pessoa cliente estruturou todos os documentos necessários para a formalização do contrato ([00:14:56](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.9ftc2amm2gu)) ([00:22:39](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.yn7zo99hhu4n)).
  - **Custo e Assertividade na Simulação**: Andre Sanches Baliulevicius alertou sobre o alto custo de manter "simulações assertivas" (que utilizam motores de crédito e birôs) logo no início da jornada. A equipe discutiu que o ideal seria oferecer faixas de preço e prazos menos determinísticos nesta fase de exploração, evitando o alto CAC (custo de aquisição de cliente) associado aos motores de crédito ([00:17:32](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.60mjmwif2zzc)).
  - **Experiência do Usuário e Prototipagem**: Marcos Masuchi argumentou que a experiência atual de formulários estáticos não precisa ser replicada na nova etapa de consideração; o foco deve ser criar uma jornada mais fluida e conversacional. Marcos Masuchi mencionou que já existem protótipos de jornadas e se comprometeu a compartilhá-los com o grupo ([00:18:41](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.sywx3e2j41zv)) ([00:44:36](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.oopbzb1pcen8)).
  - **Privacidade e Identificação do Cliente**: Renato Gonçalves, Aurelio Saraiva e Marcos Masuchi debateram como identificar a pessoa cliente sem criar fricção ao exigir CPF imediatamente ([00:35:27](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.b2djsa8ozh1n)). Aurelio Saraiva enfatizou o risco de segurança ao fornecer dados sigilosos sem confirmação de identidade, enquanto Marcos Masuchi sugeriu uma abordagem de engajamento gradual, onde a pessoa cliente revela informações conforme a necessidade, similar a um atendimento em loja física ([00:37:31](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.nlme2yvy611m)).
  - **Papel de Assessor Financeiro**: Ricardo Forcano Garcia e Luccas Speranzini concluíram que o papel do sistema na etapa de consideração deve ser o de um "assessor financeiro" que auxilia na descoberta das necessidades da pessoa cliente, em vez de um "vendedor" focado na originação imediata ([00:40:20](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.yvtizbmi4fmm)) ([00:49:36](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.r4eisu6tq6v8)). A abordagem deve ser conversacional, permitindo perguntas e respostas iterativas ([00:45:41](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.ucz6mhvl5jhc)).
  - **Próximos Passos e Iteração**: Marcos Masuchi definiu o plano de ação: 1) Refinar o conceito de consideração; 2) Ilustrar 4 a 5 jornadas principais de clientes com diferentes cenários; 3) Desenhar a experiência ideal focada no viés conversacional; e 4) Criar um canal no Slack para centralizar as discussões e documentos. A equipe decidiu adotar um processo iterativo, com a meta de revisitar uma versão mais madura destes pontos na próxima reunião ([00:44:36](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.oopbzb1pcen8)) ([00:50:37](https://docs.google.com/document/d/1WBgiO6MvrGLOrLVwRj6f3xjbfK5dUSqtHCeMcHRwZXE/edit?ouid=108913238464406425154#heading=h.izvhamo7z3hx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=uDspCFlv5xGh7T46qpjyDxIVOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 6, 2026

## **Jornada de consideração - Transcrição**

### **00:00:21**

  

**Andre Sanches Baliulevicius:** Fala maszuk, tudo bom?

**Marcos Masuchi:** E aí, André? Beleza?

**Andre Sanches Baliulevicius:** Beleza.

**Marcos Masuchi:** Não, também

**Andre Sanches Baliulevicius:** E aí, dureza ontem, né? Eu nem sou grande torcedor assim, mas é meio triste, né?

**Marcos Masuchi:** não sou. Sou meio eu curto mais por causa da minha filha, cara, que eu assisto com ela e ela ela nem liga muito também, mas é mas é legal assistir com V,

**Andre Sanches Baliulevicius:** É, é isso. Aqui também mesma coisa,

**Marcos Masuchi:** Gabi.

**Andre Sanches Baliulevicius:** Gabi. Gabi também tá de luta pela seleção hoje. Todos estamos.

**Gabriela Marques:** Nada.

**Marcos Masuchi:** Ricardo tarde.

**Ricardo Forcano Garcia:** Boa tarde.

**Andre Sanches Baliulevicius:** É o

**Ricardo Forcano Garcia:** Está tudo bem?

**Gabriela Marques:** Oi,

**Marcos Masuchi:** Eh

**Andre Sanches Baliulevicius:** Fortuna.

**Ricardo Forcano Garcia:** recuperados fena che

**Andre Sanches Baliulevicius:** É, é chato. Mas, eh, a verdade é que nessa sala aqui,

**Ricardo Forcano Garcia:** pena

**Andre Sanches Baliulevicius:** pelo que eu tô percebendo, tanto Mazuk quanto a Gabi e eu, nenhum de nós é grande torcedor, assim, a gente não esperava, não sofre tanto porque não espera muita coisa também.

  
  

### **00:01:41**

  

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** meor varios equipes. Non, eu estaba torcendo a Brasil, a España, Marroco,

**Marcos Masuchi:** É, cara,

**Ricardo Forcano Garcia:** alguno

**Andre Sanches Baliulevicius:** Podemos torcer paraa Espanha

**Marcos Masuchi:** é exatamente,

**Andre Sanches Baliulevicius:** agora.

**Marcos Masuchi:** porque o México foi embora também, né? O México também perdeu ontem, então Oh.

**Gabriela Marques:** Não.

**Ricardo Forcano Garcia:** sì.

**Gabriela Marques:** E e os mexicanos estavam zoando para caramba. A gente a menina tava tava assistindo uma reportagem ontem e e ela falando do jogo do Brasil, os mexicanos passavam, faziam tudo assim, ó. Brasil, Brasil zoando até e a gente torcendo para eles.

**Andre Sanches Baliulevicius:** Não,

**Ricardo Forcano Garcia:** Ah.

**Andre Sanches Baliulevicius:** o mais incrível é quantidade de brasileiros torcendo paraa Argentina, porque isso é uma richa muito forte. Brasil, Argentina, eu não entendo isso.

**Carolina Gancev:** A, eu tô torcendo pra Argentina.

**Andre Sanches Baliulevicius:** Ó lá,

**Carolina Gancev:** Eu gosto tanto do Messi.

**Andre Sanches Baliulevicius:** ó lá.

**Carolina Gancev:** É, é muito, é muito gostoso ver ele jogar assim. Aí eu tô eu tô torcendo para

  
  

### **00:02:44**

  

**Andre Sanches Baliulevicius:** É o carisma do mestre,

**Aurelio Saraiva:** Torc para Noruega,

**Carolina Gancev:** eles.

**Ricardo Forcano Garcia:** Sì,

**Aurelio Saraiva:** gente.

**Andre Sanches Baliulevicius:** né?

**Ricardo Forcano Garcia:** queor sin duda Fran

**Aurelio Saraiva:** Tá.

**Carolina Gancev:** É, também acho. Tá,

**Andre Sanches Baliulevicius:** É.

**Ricardo Forcano Garcia:** Franor

**Carolina Gancev:** tá difícil. Mas a Espanha também, eu tô achando que tá jogando super

**Ricardo Forcano Garcia:** está bastante si conseguimos a Portugal.

**Carolina Gancev:** bem.

**Ricardo Forcano Garcia:** O próximo partido que sería máis fácil porque Estados Unidos ou Bélgica depois de ser Franifinal paso a paso.

**Carolina Gancev:** É,

**Ricardo Forcano Garcia:** Primeiro temos que ganar a Portugal a

**Carolina Gancev:** é. O meu,

**Ricardo Forcano Garcia:** Cristiano.

**Carolina Gancev:** o meu Clou disse que afinal vai ser Espanha e Inglaterra.

**Gabriela Marques:** Nossa\!

**Carolina Gancev:** É.

**Ricardo Forcano Garcia:** Veremos, veremos. Vamos.

**Marcos Masuchi:** Pera aí que Mas que Mas que linguagem você usou, Carol? Você que modelo você usou? Você usou o Fable? Usou?

**Carolina Gancev:** Não foi no foi no meu pessoal.

  
  

### **00:03:34**

  

**Carolina Gancev:** Eu usei o sonzinho lá do começo da cópia.

**Marcos Masuchi:** Ah,

**Ricardo Forcano Garcia:** Bic

**Carolina Gancev:** Eu eh eu pedi para ele fazer uma avaliação probabilística da da de como ficariam as

**Marcos Masuchi:** pera.

**Carolina Gancev:** chaves e tal. Aí ele fez e realmente ele previu que o Brasil cairia nas quartas paraa Inglaterra. na verdade no meu

**Thiago Goncalves:** Yeah.

**Marcos Masuchi:** Ô, Ricardo, eu vou abrir para você fazer uma uma introdução, mas eu só tô pensando se não era melhor esperar esperar um pouco o Lucas entrar. Vamos mandar uma mensagem para ele aqui, porque como tem bastante discussão de negócio para fazer hoje. Deixa eu ver se ele vai entrar

**Ricardo Forcano Garcia:** Sì, sì.

**Marcos Masuchi:** aí.

**Renato Gonçalves:** Pessoal tá chegando em casa já que de um almoço eu já abro a câmera em casa, tá?

**Marcos Masuchi:** Mandei uma mensagem para ele aqui. Vamos ver se ele responde, mas também acho que a gente podia ir começando daqui a pouquinho, né? Porque já são duas tempo.

**Ricardo Forcano Garcia:** Vamos ir comando. se une non si un po tal vez como

**Marcos Masuchi:** Perfeito.

**Ricardo Forcano Garcia:** contexto do partida desta reunión non durante o último imperso a gente teve una discusão sobre na verdade o comenzo da discus foi sobre a arquitectura e modernização da arquitectura de autoequity na verdade estáamos falando de arquitectura de originas No, tiñamos esa dúbida de si a nova arquitectura de Autoquity de Origin poderia ser usada també para esa etapa previa de consideração que para estar todos alinados que ver con

  
  

### **00:05:17**

  

**Ricardo Forcano Garcia:** ese punto en que o cliente aa no está seriamente buscando contratar un empréstimo má simplemente está explorando, testando presos, prazos, con diferentes entidades en paralelo, etcétera, non? Que un contexto o o punto de serio era que un contexto ben diferente do contexto de originasal, no? Cuando cliente está focado en un tipo de empréstimo con un tipo de garantía tratando dear a tratando de negociar as condiciones lógicamente, etcétera, non? E na verdade como a final do día na nova arquitectura o elemento crítico entendendo

**Eduardo Maçan:** Yeah.

**Ricardo Forcano Garcia:** e você me correr e particularmente talvez Aurélio e Gabi, a visão máis un pouco de arquitectura, produto, etcétera, mas entendo que o elemento crítico é o o componente de proposal, non? esa dúbida de si componente de propulsas eh podía ter suficiente flexibilidade como para gerenciar ese contexto de consideração previa origina mas a conclusi a conclusão desa reunião foi que probablemente no não que que parecía un camino tratar de dar flexibilidade a componente de propós e arquitectura original para cubrir etapa de originas pasado porque na verdade no estaba pensada para iso e o traballo sería bastante grande e sería bastante transformas dos componentes actuais e que por tanto talvez sería mellor pensar en una arquitectura o que iso quere decir temos que falar una arquitectura previa para esa etapa de eh consideração, no un poco punto de partida se concordan eh non sei se alguén quere comentar algo, apuntar algo sobre

  
  

### **00:07:13**

  

**Marcos Masuchi:** Não, acho que acho que é isso mesmo, Ricardo. Eu eu fiz um materialzinho bem resumido da última discussão.

**Ricardo Forcano Garcia:** iso.

**Marcos Masuchi:** Não sei se vocês querem gastar 5 minutinhos no material e aí a gente a gente abre a maior parte

**Eduardo Maçan:** Bora. Ja.

**Marcos Masuchi:** para pra discussão. Pode ser? que é bem basicamente você resumiu quase o material inteiro, mas acho que é importante a gente só dar uma passada aqui.

**Ricardo Forcano Garcia:** Aí

**Marcos Masuchi:** Aí, vamos ver se eu consigo. Vocês estão vendo agora a tela?

**Ricardo Forcano Garcia:** Sì,

**Marcos Masuchi:** Sim.

**Gabriela Marques:** A gente tá vendo a gente.

**Ricardo Forcano Garcia:** ma vemo infinito daente.

**Ana Peres:** Sim.

**Marcos Masuchi:** Ah, é, não sei por que é um PDF.

**Gabriela Marques:** É.

**Marcos Masuchi:** Deixa eu ver se eu consigo colocar aqui. Ah, foi agora. Agora sim o material, né? PDF.

**Gabriela Marques:** Agora sim. M.

**Andre Sanches Baliulevicius:** Agora sim.

**Marcos Masuchi:** Boa. Legal. Bom,

**Eduardo Maçan:** Sì.

**Marcos Masuchi:** eu fiz um, acho que eu fiz um resumo aqui mais para tangibilizar um pouco da desse ponto aí que o Ricardo já, já colocou.

  
  

### **00:08:19**

  

**Marcos Masuchi:** Mas basicamente uma das coisas que a gente delimitou bem é o que eh o o pedaço no funil que a gente tá chamando de de etapa de consideração, tá? Então, basicamente o que a gente diz é que não é a etapa de aquisição do lead, tá? Então, eu tô falando bem em termos táticos aqui do nosso funil esteira, tá? Aí pode ser que eu use conceitos aqui que a gente vai mudar no tempo, mas é mais para tentar tangibilizar na forma como a gente olha hoje. Então não é a aquisição do lead, né? E aí o próprio Sérgio fez um, quando a gente começou a discutir isso, ele fez um exemplo que a gente adquire 1000 leads. Aí desses 1000 leads, 100 deles, eles começam a interagir com a gente. Então a partir daí é é a a a o que a gente tá chamando de consideração começaria a partir daí, a partir desses hipotéticos 100 leads que começam a interagir com a gente. Aí esses 100 leads eles passam pela PQ e aí viram 50 leads e em algum momento eles uma pessoa define, né, desses 100, uma pessoa define de fato adquirir um empréstimo e fazer originação.

  
  

### **00:09:23**

  

**Marcos Masuchi:** Então o que a gente chama de jornada de consideração seria desse do 100 até o um, tá? Tá, faltou unzinho aqui nesse nesse slide para tangibilizar, para eh mostrar bem aqui, mas seria do 100 até um. Então, toda a conversa que acontece nesse nessa etapa. Então, não tem relação com a aquisição do lead, não tem relação também com o processo de originação e pós-originação, tá bom? Então, esse é o é o momento ali que a gente nós estamos falando aí. O eu vou abrir já pra gente discutir, tá? Vou até o finalzinho, são três slides só. a gente já a gente já debate aqui. Aí o que o Ricardo comentou agora, né, que a originação ela a gente já tem o cliente identificado, a gente já teria todos os dados dados cadastrais, o fluxo já tá estruturado, enfim, e o objetivo do cliente é claro, ele já ele já sabe que ele vai contratar o crédito. Quando a gente fala de consideração, eh, a gente muitas vezes o cliente não sabe quem o que ele que ele quer o crédito. A gente não sabe também quem o cliente é ainda, né? Porque ele, o cliente, ele vai revelando pra gente informações ao longo da jornada, se é casado, se não é casado, se tem, se o carro é quitado, se não é quitado, se vai compor renda, se não vai comprenda.

  
  

### **00:10:34**

  

**Marcos Masuchi:** Então, por isso que é uma conversa muito mais aberta. Ela vai e volta, ela muda o valor, o cliente ele tá satisfeito com uma hoje com com uma operação, aí ele volta a semana que vem, ele diz que ele não quer mais aquele valor, ele quer mudar, aumentar, reduzir o número de parcelas. Então ela ela é uma o que a gente chamou de uma conversa muito mais caótica, onde o cliente de fato ele tá considerando. E aí o ponto que o Ricardo falou, né? Então a a a estrutura hoje de originação, se a gente fosse alterá-la, exigiria um trabalho muito grande pra gente poder incorporar essa essa parte da consideração, tá bom? Então por isso que a gente decidiu separar as duas conversas. Vai lá,

**Ricardo Forcano Garcia:** No, un comentario adicional que na etapa de originação tal como a

**Marcos Masuchi:** Ricardo.

**Ricardo Forcano Garcia:** gente hoy está focada num produto, non? temos original de auto equity, origin de home equity, etcétera. Eh, iso poder mudar a futuro, no? Como hoy funciona, non? Na parte de consideração entendo que temos que pensar cross product que o cliente pode estar o estar considerando diversas garantías para poder pedir un empréstimo parte del volta ser mudar de garantía, mudar de produto, etcétera, no?

  
  

### **00:11:51**

  

**Eduardo Maçan:** E até no que a gente testou eh tinha também a possibilidade de contratar dois produtos,

**Marcos Masuchi:** Perfeito.

**Eduardo Maçan:** o que aconteceria gerando duas originações em paralelo, né? né? Também tem esse cenário depois da consideração.

**Marcos Masuchi:** Sim.

**Thiago Goncalves:** Ô, só uma dúvida que eu fiquei aqui lá naquela última conversa que a gente fez na semana passada até, eh, uma das coisas que a gente falou era tipo, ah, talvez o que a gente tá falando que é um mix ali do do lead form, algumas coisas assim. Eh, eu fiquei só na dúvida se na sua delimitação ali do 100 ao se essa é etapa de consideração, se ela também não pega uma abarca uma parte dos 1000 ali,

**Marcos Masuchi:** Sì.

**Thiago Goncalves:** dos 1000 pro 100. Aí eu fiquei com essa dúvida da

**Marcos Masuchi:** Sim. O que eu o que eu quis dizer quando não tem a ver com com a aquisição,

**Thiago Goncalves:** delimitação

**Marcos Masuchi:** Thiago, acho que é muito mais na no no domínio ali do time de de marketing ali, de aquisição de lí. Aí a Ana também pode me ajudar aqui.

**Thiago Goncalves:** ou a warning talvez de marketing, né?

  
  

### **00:12:49**

  

**Marcos Masuchi:** É criar o É isso,

**Ricardo Forcano Garcia:** campagna CRM

**Marcos Masuchi:** tá? Mas uma vez que entrou na esteira ali com C tá certamente tem muita relação com o nosso domínio de acquisition, né? Quando a gente fala aqui dos times de acquisition. Mas vá lá, Aureliana.

**Aurelio Saraiva:** Só ia complementar também aí que é eh os 1000 ali, o Thaago, é tudo que vende tráfico, sabe? Basicamente, né? Assim, um monte de gente pode entrar na na nossa página ali e entrar no leit, chegar na primeira página e não fazer nada,

**Thiago Goncalves:** Ah, tá. Ah, entendi. Entendi.

**Aurelio Saraiva:** sabe? É o que chega, é todo o tráfego que chega. Então assim,

**Ricardo Forcano Garcia:** Si,

**Aurelio Saraiva:** é só a gente uma divisão que a gente tá fazendo,

**Ricardo Forcano Garcia:** por iso e é o resultado das campas de CRM,

**Aurelio Saraiva:** né?

**Ricardo Forcano Garcia:** de Pedia, todo iso trae tráfico a web, mas ese o contacto inicial. Aí a partir de ahí comenzamos a ter quedas, non?

**Ana Peres:** É, e até em marketing a gente hoje acaba seguindo estratégias que focam muito na conversão por a gente justamente não ter esse fluxo de consideração.

  
  

### **00:13:50**

  

**Ana Peres:** Então tem até buscas que são volume de 200, 300.000 buscas mensais de pessoas que só querem simular. E aí a gente vai acompanhando elas ao longo do período. Ela faz um lead procurando uma simulação, mas ela só converte realmente de virar uma originação seis meses depois. Então, nesse primeiro momento, a gente pagou muito caro por um lead que não ia fechar. A gente poderia pagar menos se a gente tivesse essa jornada mais fluida de só entender o momento dele e criando essa jornada ao longo do tempo com outras soluções. Então, acho que faz muito sentido para marketing, pode mudar muito até a forma como a gente cria as estratégias hoje, né, que a gente acaba focando 95% ali no final de funil, sendo que existem essas outras camadas. M.

**Renato Gonçalves:** Eu acho, é, para mim, quando vocês falam de consideração, eu tô achando o conceito muito amplo, tá? Ainda porque acho que são vários, são vários momentos de consideração do cliente. Então, para mim não tá claro muito ainda e que etapa a gente tá falando, tá? Porque um cliente que simula é um tipo de consideração. Um cliente que clicou no link só e não fez nada é o tipo de consideração. Então eu acho que a consideração também é amplo aqui para mim.

  
  

### **00:14:56**

  

**Renato Gonçalves:** a gente tá falando de alguma de alguma parte específica, porque quando você fala ali Mazuk, que é do 100 ao né, esse 100 é o quê? É o 100 que interagiu comigo, é o 100 que me deu algum sinal.

**Marcos Masuchi:** Sim,

**Renato Gonçalves:** Qual é a definição, né, de consideração? Yeah.

**Marcos Masuchi:** perfeito. O, e cara, acho que um pedaço, um papel nosso aqui de fato é tirar essas dúvidas aí, talvez conceituar melhor, mas pegando esses dois exemplos que você deu, um cliente que só clicou e não interagiu, eu entendo que ele não, nós não estamos falando desse cliente, tá? Porque ele só clicou no link, mas se ele clicou, interagiu com a gente de alguma maneira, foi embora e voltou dali há um ano e virou um returning, sim, teve um pedaço ali que ele entrou nesse no fluxo de consideração. Oh.

**Ricardo Forcano Garcia:** Si, euo que a forma de entender é estamos falando dese cliente. que algún tipo de interes nos produtos de acreditas, algún tipo de interese nos produtos de acreditas que aa no certeza de querer contratar nada, no un po es espo entre se interese ninguém, no no estamos falando, no se si simplemente ficou la landing page un poco por casualidade porque clicou eh en un momento dado e algún tipo de interesse que se intereses se traducen algú tipo de exploração, algún tipo de consulta, algún tipo de simulación,

  
  

### **00:16:19**

  

**Ricardo Forcano Garcia:** algún tipo de requerimento de informação eh quer captar informação da proposta de valor, no dos produtos que acreditas ofrece eh en su catálogo de produtos, não? Então, quere captar informação, mas ainda não tem certeza de querer fechar nada, eh, e simplemente está explorando, está eh avaliando, está comparando, não é un poco o conceito, non?

**Renato Gonçalves:** Então é porque esse conceito, desculpa, André, é porque esse conceito, Ricardo, aqui na minha visão, como é que é hoje, tá? E é por isso que eu acho que é legal ter essa conversa. Ele acontece depois da aprovação,

**Andre Sanches Baliulevicius:** Yeah.

**Renato Gonçalves:** porque primeira assim parte dele, né? Não todo ele, porque tem muita gente que considera e nem chega na parte de aprovação, mas hoje a gente se importa com essa parte do o around para o cliente de crédito aqui com a gente. Muitos deles acontecem depois que ele sabe o preço que ele vai pagar e aí ele começa shop around. E aí a etapa de consideração dele ali é importante também.

**Ricardo Forcano Garcia:** Claro,

**Renato Gonçalves:** também tem uma etapa de consideração ali de

**Ricardo Forcano Garcia:** pero iso pero iso seria un ego do processo,

**Renato Gonçalves:** decisão.

**Ricardo Forcano Garcia:** não? O que estamos falando, não deberíamos facer passar o cliente a etapa de aprobação para poder facer esa simulação de preo, de prazo, de parcela, etcétera.

  
  

### **00:17:32**

  

**Ricardo Forcano Garcia:** Deveria ser previo, não? Porque para probar vamos a requerir una serie de dados que o cliente no estar dispuesto a dar aa porque aa no sabe si realmente facer algo conente

**Renato Gonçalves:** Entendi.

**Andre Sanches Baliulevicius:** Ótimo.

**Renato Gonçalves:** Yeah.

**Andre Sanches Baliulevicius:** Eh, esse é o ponto que eu ia tocar mesmo.

**Ricardo Forcano Garcia:** M.

**Andre Sanches Baliulevicius:** Hoje a gente tá indo para um caminho chamado simulação assertiva. O cliente começando a interagir conosco, mas já tendo essa avaliação de crédito para ter um um preço já assertivo. Se ele decidir fechar, esse é seu preço desde o começo da simulação até o final. Isso tem um custo muito alto, né? custo de birôs, custo de motor, custo de um monte de coisa. E quanto mais a gente estimula isso, mais o CAC vai CAC dados, CAC motor vai aumentando. Eh, o ideal seria a gente achar um meiotermo onde pudesse ter várias simulações com um range de preço, algo não tão assertivo assim nesse momento de consideração que a gente nem pegou dados.

**Marcos Masuchi:** Ô, ô, ô, Lucas, posso desculpa só, só reagir um ponto aqui rapidinho, cara.

  
  

### **00:18:41**

  

**Marcos Masuchi:** Foi mal aí te, te te pular. O, o que que eu fiquei pensando aqui, Renato do teu comentário e do e do André também, um pouco do Ricardo, é que se a gente, e eu não tô falando que você fez isso, tá? Mas muitas vezes quando eu me pego pensando nesse tema, eu meio que me apego muito à jornada que a gente tem hoje, que não necessariamente quando a gente definir qual, depois que a gente conceituar bem o tema, evoluir bem o tema, quando a gente defineir a experiência, não necessariamente a experiência que a gente vai ter de interação com o cliente vai ser a mesma que a gente tem hoje, porque hoje tem um lead form, o cliente ele passa ali as informações, recebe a oferta e aí muitas vezes ele ele ele vai começar ali, né, a, como você falou, shopping around com a gente ou ficar discutindo com a gente, quando a gente pode ter uma experiência no fim das contas muito mais fluida, que ela começa como uma conversa muito mais aberta e vai afunilando até que em algum momento a gente vai decidir dar uma oferta pro cliente, tá? Então acho que esse esse ponto é ponto importante aí também. A gente fez até uns alguns protótipos aí para tangibilizar também, que não sei se se é o caso mostrar hoje, mas em algum momento vale a pena a gente ter essa discussão.

  
  

### **00:19:38**

  

**Marcos Masuchi:** Sim. M.

**Renato Gonçalves:** Não, para mim tá claro e nem é isso que eu tô falando, Ricardo. Acho que o Lucas vai até falar alguma, pode até falar alguma coisa assim que eu tô dizendo, mas o que eu tô falando, não ignore o aprendizado que a gente já teve em parceria, a gente já teve simulação assertiva, simulação genérica e tudo isso faz sim parte da etapa do concentração do cara no cliente de crédito. Pode não ser o que a gente tá querendo falar lá em relação à conversão e dinheiro, mas hoje eh eu pelo menos aprendi aqui que dar para o cliente eh eh qual é o nosso preço ou quanto ele tem aprovado, é importante para eles continuar o processo ou não, né? E é isso que eu tô querendo trazer aqui. E eu não sei se é só isso.

**Ricardo Forcano Garcia:** No, es que son etapas diferentes, pero Lucas desculpe.

**Luccas Speranzini:** Não, pode reagir, pode reagir.

**Ricardo Forcano Garcia:** No, que es que son etapas diferentes, no? De novo eu acho que a mellor forma de distinguir as etapas es desde o punto de vista do cliente mesmo, não? como cliente como cliente pue estar en un momento en el que tiene bastante certeza de queere contratar un autoequity incluso a inclina de contratar con créditas está disposto a recorrer a estera a dar os dados e todo o processo conseguir aprovação.

  
  

### **00:21:03**

  

**Ricardo Forcano Garcia:** Isso não quita que você ainda poda querer fazer uma simulação. Ou sea, simulação não é exclusiva de consideração. A simulação pode ser parte da originação porque eu como cliente quero simular diferentes escenarios de para un empréstimo de autoequity con esta garantía con estos con este cliente que eu sou que dados de como cliente etcera comparar eh prazos, parcelas etcera ya con un foco claro en tratar de fecha un un empréstimo, no es un caso. que eu simplemente estou explorando que que o que créditas me ofrecer, inclusive simplemente estar explorando que produtos acreditas. Tá ver? Eu ni sé que tipo de empréstimos créditas, que tipo de garantías, no? Qual é o prazo máximo que eu puo conseguir? Eu posso conseguir se a garantia é o meu carro, o qual é o máximo prazo, se a minha garantia é o meu imóvel. Então, nesse espaço e você ainda não está tratando de ter uma cotização de um preço eh fechado que você quer comparar com outra entidade para fechar uma negociação, não é? una exploração das posibilidades, não entendo o punto que temos que ver si damos algum tipo de banda ena parte de considera un tradeofativente medando una banda de o de prazo de parcela etca etcétera.

  
  

### **00:22:39**

  

**Ricardo Forcano Garcia:** Eso, eso è certo, no?

**Luccas Speranzini:** Eu não quero chover numa molhada aqui, mas acho só voltando ali para pro ponto de conceito, o conceito que para mim tá ficando e acho que vai bem na linha do que o Ricardo tava falando sobre a ótica do cliente, é, a gente vai ter que definir qual que é esse gatilho, mas assim, existe um gatilho de interesse de crédito, ele entrou no meu denominador. e ele vai sair do meu denominador quando ele já tiver estruturado. Para mim, esse é o tentando tirar, porque a gente é inevitável fazer analogia à nossa a nossa jornada aqui, le conceitos, mas esquece tudo isso. Para mim, esses são os dois conceitos. Ele entra no denominador de consideração quando ele, como o Mazuk e o que Ricardo falaram, né? quando ele demonstra o interesse em crédito e ele em tese sai desse desse momento de consideração quando ele já estruturou, ou seja, tá em processo de originação, estruturou uma proposta que que a gente usa aí tentando fazer a analogia que é inevitável ao nosso modelo de jornada atual, o que seria a estruturação, originação é a nossa pasta completa. Eu tenho em tese todos os documentos suficientes.

  
  

### **00:23:40**

  

**Renato Gonçalves:** mandou documento, né?

**Luccas Speranzini:** Isso, já tenho todos os documentos suficientes para formalizar uma um contrato. é assim que que eu tenho na minha cabeça estruturação. Eh, então ele já passou inclusive lá por pricing, passou por todas as partes de crédito e já mandou todos os documentos, já já estou. Então esse é o fim. E o início, o início é antes do lead, eh porque senão a gente não tá falando sobre essa esse processo de interação que hoje acontece no LFM. Então o início é na verdade, sei lá, o primeiro campo que ele interagiu hoje no nosso conceito aqui no Lform. Então para mim o conceito de consideração é esse,

**Marcos Masuchi:** Зно.

**Luccas Speranzini:** tá? Essa banda que fica entre, do jeito que a gente tem jornada, né? Amanhã vai ter uma jornada conversacional, mas hoje, né? Entrando pelo leador, o primeiro campo preenchido, ou seja, um uma primeira demonstração de interesse. A gente poderia colocar outro momento, mas essa poderia ser a primeira demonstração de interesse até o que é todos os os dados necessários para formalizar um contrato realizado. Isso é uma etapa de consideração gigante, né?

  
  

### **00:24:39**

  

**Luccas Speranzini:** É mais do que do 100 para um aqui, né? Mas ouk no final se for olhar porque o 100 do jeito que você tava colocando até num num lead que já já superou todas as etapas ali do do Elite Form, sei lá, é no 200 para um na minha cabeça aqui ou no 200 para dois, né, que é o momento ali que já tá estruturado, que ainda tem uma quebrinha. Sì.

**Ana Peres:** Boa. Eh, eu só queria trazer um ponto, né, que nessa parte de consideração, olhando aqui para marketing, eh, não é que a pessoa conhece Creditas, acho que o Ricardo falou assim: "Ah, ele quer saber os produtos de Creditas", mas eu não concordo muito porque a nossa marca é bem pouco conhecida ainda no mercado, então a pessoa tá mais no momento de entender as soluções financeiras existentes para uma dor dela. Então, a pessoa que tá procurando mais, pesquisando mais, ela entra nessa etapa de consideração. Então acho que só não tem muito relação diretamente com a nossa marca, mas sim com o momento ali do usuário e entender as possibilidades. Eu só queria trazer um gancho que no passado a gente fez um teste que ficava nessa camada de consideração aqui para marketing, que é a pessoa tá procurando algum produto financeiro, seja empréstimo ou empréstimo com garantia, que já é o nosso core, e a gente tentou pegar ali alguns dados mínimos pra gente entender o que acontecia ao longo da jornada, né?

  
  

### **00:25:51**

  

**Ana Peres:** E aí o primeiro dado é que a gente vê que o nosso CPL ali de entrada é muito mais barato, é um formulário bem mais simplificado. E a gente foi fazendo alguns testes de CRM ao longo da jornada para entender se quando ele voltasse ele voltava mais preparado, como eficiência melhor e etc. Mas nesse teste específico acabou que a gente não conseguiu tirar assim grandes aprendizados. O C ficou muito semelhante ao longo dos do corrote aí de 5 se meses, mas eu vou depois atualizar e compartilho com vocês um pouco desse aprendizado que a gente teve aqui em marketing. Mas eu entendo que a consideração entra nesse momento. A pessoa precisa de um produto, ela começa a pesquisar e a gente aparece ali como uma opção, uma possibilidade para ir trabalhando aí ao longo da jornada para ela acabar escolhendo a gente, né, como decisão final. Yeah.

**Ricardo Forcano Garcia:** Ver a persona precisairo. Bicamente entrada a persona precisa. Esse punto de partida no va a explorar. como eu posso conseguir R.000, no? Então, eu posso ir a Itaú, eu posso ir a NUA, eu posso ir a créditas. Então, vou a créditas, vou a explorar como eu posso conseguir de 1000 de créditas. Então, eh, aínda estou inclusive disposto a dar os meus dados, que eu não sei se quero facer nada con créditas, mas eu posso eu eu quero saber se acreditas pode ofrecerme algo que poda ser eh una proposta para dar-me 1.000,

  
  

### **00:27:14**

  

**Ricardo Forcano Garcia:** non? Então é un proceso de ninguén dado do cliente a todos os dados para entrar na estera proceso intermedio, não? Então é um processo progressivo e que el primer momento seria casi a landing page. A landing page primeiro momento de consideração que você tem já bandas de de de facto Renato já estamos falando de que a tasa é desde 5.9 no estamos dando una banda landing page una primera banda saber nada do cliente absolutamente nada podemos comear a pedir algum dado você tem um carro teno un carro en propiedad ya podo focar eh en poder ofertar ese produto. Você tem un imóvel no enti a gente não tem eh ninguém dado do cliente o cliente precisa dinheiro. punto de partida desde ahí atente ya os dados do cliente necesarios para entrar na estera de origin e o cliente descubriu qual pode ser o produto da crédita, que é interesante para ele e e a outra parte de outro extremo da estela de consideração, non?

**Gabriela Marques:** Acho que só uma uma reflexão e daí eu confesso que eu não eu não participei, não tava tão presente dos testes, Ana, que foram feitos lá dessas dessas simulações. Eu acho depois que é legal você compartilhar com a gente pra gente dar uma olhada e aprender com o que foi feito. Mas é parando para pensar aqui rapidamente assim, hoje quando a gente fala em originação, acho que se a gente para para pensar, ela é uma esteira muito que ela é de trás para frente, né?

  
  

### **00:28:58**

  

**Gabriela Marques:** É assim, juridicamente o que eu preciso, aí vou vou vou simplificar só falando em jurídico, o que eu preciso para poder fechar uma operação com aquele cliente em termos de dado de precificação, de então ela vem de trás para frente, né? E o cliente ele vai preenchendo todos os dados, porque a gente vai precisar daquilo para poder fechar a operação com ele. Eu acho que aqui é a etapa de consideração, a gente tem que esquecer um pouco isso, falar, vamos deixar de lado esse essa esteira de trás para frente que a gente tem originação e vamos tentar entender qual que é o problema que a gente quer resolver com aquele cliente. Qual que é o problema? O cara tá curioso, ele não sabe o que ele quer. Às vezes ele não sabe se ele quer 1000, se ele quer 100, se ele quer um auto weet, um homeet. às vezes no meio disso tudo ele vai descobrir que ele precisa de um seguro. Falei: "Nossa, eu vou trocar meu seguro. Eu entrei aqui querendo um auto equity, agora eu vou sair com seguro." Então acho que a gente se desprender de todas essas coisas eh de jurídico, de preenchimento e de fato tentar fazer uma etapa de consideração que a gente resolva o problema daquele cliente e o output dela pra gente vai ser aumentar a nossa taxa de conversão, né?

  
  

### **00:30:14**

  

**Gabriela Marques:** vai ser mais gente entrando dentro da nossa esteira e de fato saindo com uma operação contratada.

**Andre Sanches Baliulevicius:** É, concordo, concordo com a Gabi. Todos os pontos aqui, acho. E era mais ou menos a linha que eu ia fazer uma reflexão e a gente precisa rever até o que a gente tem hoje como PQ, né? Porque para cada produto eu tenho uma PQ diferente que considera considera eh modelos de propensão desse cliente fechar ou não naquele produto. Então, se eu tô falando de uma experiência de convite pro cliente nos conhecer e até ele entrar pensando em um produto e oferecer outro, eu não posso barrá-lo antes disso. Eu tenho que ter essas conversas e esse convite. Eu preciso conquistar o cliente antes disso, antes de eu barrar, porque um modelo meu diz que provavelmente ele não vai fechar comigo naquele produto, né? E aí concordo, a gente não precisa de dados nenhum. Por outro lado, eu tenho que ver aqui com o pessoal, principalmente do comercial, Renato, que tem a parte de parcerias, né? Aquele outras iniciativas da simulação assertiva por causa das parcerias, tem que entender o impacto nisso também, né?

  
  

### **00:31:30**

  

**Andre Sanches Baliulevicius:** tem alguns acordos aí de não poder mudar taxa de juros depois, alguma coisa assim para uma segunda reflexão,

**Ricardo Forcano Garcia:** eu deixar parcerías para una segunda reflexão.

**Luccas Speranzini:** Eh,

**Andre Sanches Baliulevicius:** né?

**Eduardo Maçan:** Eh,

**Luccas Speranzini:** deixa eu só dois comentários aqui. Eh, acho que um comentário, acho que importante é a definição do gatilho. Acho que a gente foi falando aqui, aí o Ricardo no seu último exemplo, o teu gatilho foi diferente do meu exemplo. Então quando você fala que o teu gatilho é o tráfego, ele tá nos 1000 lá do Mazuki, não tá nos 200 ou nos 100. Então is isso é importante a gente definir. A gente quer abranger o tráfego total ou aonde que começa? Acho que esse perímetro para mim é super importante a gente definir, tá? Pela conversa aqui já deu para ver que tem diferenças aqui conceituais. E a segunda, eh, que eu acho que era o o objetivo inicial aqui também da conversa, eu saí daquela conversa não entendendo que era uma discussão de arquitetura para consideração, era uma discussão de flexibilidade dos componentes atuais para que consigam abarcar os problemas dessas outras etapas também.

  
  

### **00:32:39**

  

**Luccas Speranzini:** Eh, tanto que a gente falou da da flexibilidade do componente de proposal, né, pegando case de proposal como exemplo, né? Então, eu quero conseguir dar uma proposta para alguém que eu tenho só o CPF e a placa ou só o CPF, eu deveria conseguir e eu já tenho um componente que consegue fazer isso, só que não tem a inteligência ainda construída, sofisticada suficiente para conseguir fazer isso. Ela ainda parte de 10, 15 campos, porque é do formato como nossa jornada. Eu tinha levado para esse caminho, mas eu posso ter entendido totalmente errado, tá?

**Ricardo Forcano Garcia:** No má a discus Lucas foi si ese tipo de flexibilidade que a gente precisa ter para esta etapa que estamos falando de consideração de by volta, mudo de producto, mudo de garantía, mudo de empréstimo seguro, no quero dar dados todo ese mundo. Si toda esa flexibilidade temos dos do escenarios. Un escenario es partir dos componentes que ya temos fundamentalmente propousas dentro da nova arquitectura e transformar ese componente para dar esa flexibilidade que oye no ten ou criar un componente novo con un deseo de partida que já te eh por deseño essa flexibilidade. Era un pouco o tradeor, não? Na minha conclusão dessa conversa, escutando e principalmente a de engenhería foi que que dá para flexibilizar tanto componente de proposals que case seria melor crear un componente novo básico.

  
  

### **00:34:05**

  

**Ricardo Forcano Garcia:** Também os componentes desta fase de consideração son máis básicos porque non precisan ser tan determinísticos, tan asertivos, eh, como na na parte de originação, non? Eu entendi que que no dava para flexibilizar tanto propusas y que era mellor pensar una arquitectura arquitectura una palabra demasiado grande para o que estamos falando una mínima ferramenta tecnológica para acompañar ao cliente en esas pesquisas explora etc. Mas talvez aí eh Aurelio, mas ambos poden comentar se concordan ou non ou o aí podemos ter esa discusi aberta,

**Eduardo Maçan:** Deixa eu atravessar você, Renato, então, porque eu ia justamente falar isso. Eu concordo. a gente começou com essa discussão de flexibilização e a gente entendeu que esse caminho era muito complexo pra gente seguir adiante justamente, porque o momento do cliente eh requere algumas coisas bem mais simples do que a gente tava lidando eh depois da PQ. E eu acho que isso é uma um outro fator importante nessa discussão, porque tudo que acontece na originação é depois da pré-qualificação. Então aqui a gente tá falando de alguma coisa que potencialmente acontece antes desse momento. Então também tem esse outro trigger ali importante pra gente considerar. Yeah.

**Aurelio Saraiva:** É, e assim, só complementar também aí, mas assim, eh, dá para flexibilizar o propósito?

  
  

### **00:35:27**

  

**Aurelio Saraiva:** Dá, ô, Lucas, mas o ponto é, a gente vai fazer com que o componente esteja extremamente complexo e a gente não tem uma clareza aqui que a desse componente também, sabe? Porque a gente vai estar falando de uma etapa que ele é aquisição, né? Outra, uma etapa de originação, né? A gente tem muita gente envolvida aí num único componente que vai virar eh ele vai ter multiparâmetro, né? Vai ser difícil de alguém conseguir entender o que tá lá dentro, né? Então a gente vai separar os os conceitos aqui, tá?

**Renato Gonçalves:** Nós temos parâmetros que são muito claros que a gente tem hoje, que facilitam a nossa vida no modelo atual, que a gente tem que tentar jupitar, que é para crédito, o cliente ele não é resistente dar o CPF. E com CPF a gente já sabe muita coisa. E o CPF ele tem várias vantagens, porque a gente consegue identificar o cliente unicamente até o final se a gente quiser para dar uma experiência personalizada. Eu tô pensando em personalização agêntica aqui, tá, Ricardo, no final das contas, porque o mundo ideal seria qualquer interação que eu tenho com o cliente e ele pode não querer me dar o CPF, e com certeza tem muita gente que a gente não pega porque não quer me dar o CPF e esse ponto é válido, não tem, a pessoa não quer dar o CPF, eu não vou dar meu CPF para qualquer coisa.

  
  

### **00:36:29**

  

**Renato Gonçalves:** Mas se existe uma, eu não sei se isso tem a ver com engenharia, tá maçã aqui, Aurélio, mas se tivesse como identificar quem é essa pessoa que tá me considerando para eu poder acompanhar ela de maneira diferente, em termos de conversão, isso seria matador, eu acho, pra gente, né? Porque se eu sei que o Renato já foi ali, fez uma experiência e depois o Renato, só que como é que eu sei que é o Renato se que que ele precisa saber, o comportamento dele me diz, dá para identificar o Renato? Isso, depende de algum componente de engenharia que eu tenho que dar um ID para ele? Não sei. Tô tentando pensar se isso influencia ou não nessa construção de arquitetura, sabe?

**Aurelio Saraiva:** Se o cliente, se o cliente for o CPF dele em qualquer momento do do fluxo, tá? a gente já sabe quem é esse cliente, a gente consegue acessar todas as informações.

**Renato Gonçalves:** Se não fornecer o Se não fornecer o CPF.

**Aurelio Saraiva:** Sem informação de CPF, a gente não consegue, a gente consegue inferir, mas não ter certeza. Aí a gente entra no risco de vazar dados, né? Eh, dados sigilosos por falta de que a gente não conseguiu confirmar o cliente.

**Marcos Masuchi:** Mas eu acho que Mas aí, Aurélio, acho que a gente tá se apegando a um paradigma, cara, que eu acho que essa, eu entendi seu ponto, Aurélio, eu acho que faz sentido, mas pegando, acho que esse exemplo que o Renato deu,

  
  

### **00:37:31**

  

**Marcos Masuchi:** que eu achei muito bom, quando a gente fala de consideração, de fato, é que às vezes é quando você entra numa loja, cara, você entra numa loja querendo comprar um negócio ali, você não falou o seu nome ainda, você não, o vendedor vem, ele chega perto de você, você começa a falar sobre aquilo que você quer. E aí aos poucos você vai engajando, aí você fala: "Então meu nome é tal." Aí ela fala: "Posso pegar teu CPF?" Pode. Eu acho que o nosso paradigma hoje é assim: "Eu tenho que primeiro dar o CPF. É como se entrasse numa loja e já te pedisse: "Ó, fala do CPF". Fala: "Cara, não, calma, nem entrei". Então, acho que a gente tá criar essa flexibilidade. Eu eu eu entendi o que você falou, tá? Tipo, da forma como tá desenhado hoje, né? Eu dependo muito de pegar o CPF, mas esse exemplo do Renato foi um exemplo muito bom e eu acho que ele ilustra bem Renato que a gente tá querendo construir, que é uma flexibilidade muito que a gente tem

**Aurelio Saraiva:** Mas ô,

**Ricardo Forcano Garcia:** Ahora

**Aurelio Saraiva:** masc,

**Thiago Goncalves:** Nice.

  
  

### **00:38:14**

  

**Marcos Masuchi:** hoje.

**Aurelio Saraiva:** mas assim, só só corrigindo o ponto, tá? Assim, não é que a gente vai pedir o CPF para dar entrada, sabe? a pessoa tá ali conversando, como você citou,

**Marcos Masuchi:** Certo?

**Aurelio Saraiva:** certo? Em algum momento a cliente fala: "Ó, meu CPF é X", sabe? Eh, ou seja, a gente teoricamente a gente sabe quem é essa pessoa internamente, a gente sabe o histórico dessa pessoa,

**Marcos Masuchi:** Beleza.

**Aurelio Saraiva:** né? Eh, o ponto é que aqui é eh assim, a gente só tem que tomar cuidado, né, de simplesmente uma vez que eu forneci o CPF, eu usar essas informações e e retroalimentar o cliente com informações sigilosas, né? Por quê? Porque eu posso começar uma conversa ali,

**Marcos Masuchi:** Profet,

**Aurelio Saraiva:** eu pego seu CPF,

**Marcos Masuchi:** ourélio caiu. Fui eu aqui?

**Aurelio Saraiva:** o Bot começa a falar assim: "Ah, Léo, eu vejo que você já tem um empréstimo aqui de home,

**Eduardo Maçan:** Aleluja.

**Aurelio Saraiva:** né?

  
  

### **00:39:05**

  

**Aurelio Saraiva:** E e falta 15 parcelas para você terminar de pagar aqui. O endereço do seu imóvel é esse. Você quer refinanciar? Ou seja, né? Existe um risco aqui, né? Só que eu tô usando teu CPF. Então, eh,

**Ricardo Forcano Garcia:** Eu

**Aurelio Saraiva:** baseado só um detalhe pra gente pensar porque eh na hora da da conversa mesmo,

**Thiago Goncalves:** All

**Aurelio Saraiva:** tá?

**Ricardo Forcano Garcia:** acho que a diferença é que a função objetivo da gente no capturar os dados do cliente. obtivo gente ena etapa es audar a cliente arir o queere no porque inclusive pode ser que aa sabe o que quer, no un proceso de acompañar na descuberta eh de tipo de necesidade que a pessoa non tal para iso eh non vou a estar pidendo datos que eu preciso para facer abalazado de crédito, non vai a estar preguntando información que poida ser relevante para entender que é o que a pessoa precisa, que é o que está buscando, abordo diferente.

**Thiago Goncalves:** É, e esse nesse, nesse sentido, eu acho que a gente tem algumas coisas que que tão tentando atacar isso de maneira não tão estratégica, sei lá.

  
  

### **00:40:20**

  

**Thiago Goncalves:** Tô pensando aqui, a gente tem o um agente lá que o time de acquisition tá construindo faz um tempo, que é um de lead formes do que você falou, certo? Ele pergunta, tenta entender um pouco melhor a pessoa e afins, eh, para fazer alguma simulação eh ali com um objetivo um pouco mais específico em transformar o nosso leador hoje que a gente tem web em conversacional. Aí tem a parte de educação do Gui Casagrande que tava tocando lá, o agente de educação financeira, que também tem como objetivo tentar entender a pessoa, dor da pessoa, eh propor algum tipo de solução financeira para ele. Então, tem vários coisas que a gente tá fazendo de uma maneira distribuída que tem objetivos muito parecidos. Tem o lead formis. Então, acho

**Ricardo Forcano Garcia:** Si, si no é un pouco o papel que estamos falando é un papel de asesor financeiro, não é un vendedor, é un asesor financeiro. Não é como se você está asesorando a un amigo, non? Un amigo, eu preciso dinheiro, não sei que facer. Então você começa a falar, não? que se te algún tipo de garantía que possa usar ou non, eh, una conversa para entender a necesidade da persoa, para entender as garantías que a pessoa pode usar e si que un empréstimo e va rodando esa conversa, no?

  
  

### **00:41:48**

  

**Ricardo Forcano Garcia:** Eh, etapa de originado o papel es de vendedor e a pessoa a gente quere vender un produto concreto, non? un pouco la diferencia en términos prácticos e primeiro eu temos que fechar un pouco esta conversa con una definiciado clara no se do que conversamos de tratar de escrever qual é o punto do comenzo, qual é o punto do final da etapa que estamos chamamando de consideração. Qual é o objetivo dessa etapa? Quales son as cousas que no son otivo principal etapa, no? Entender un pouco eh o que estamos falando. Iso sería o primeiro. Eh, segundo, o último que queremos facer es a parte tecnológica, non? Entender que precisamos ter desde o punto de vista de arquitetura antes diso no pensando en alto, eh, tal vez seria bom 10 15 customer journeys para que estamos falando ilustrar con 10 15 customer journeys típicos, no? del cliente que comenza preciso R000 pregunto si carro no carro y luego a mitad conversa no realmente mearía con 5000 no preciso 10 o incluso 2000 ahora mismo tal de repente ser un un crédito consignado eh un poco ese tipo de de proc o situacies de cliente entendendo o factor com ese factor com qué componentes de tecnologemos precisar

  
  

### **00:43:31**

  

**Luccas Speranzini:** Isso você fala no já no cenário hipotético TB, né? Porque isso não existe hoje. E essa essa interação que você acabou de descrever, ela não existe, que é o interação conversacional sobre qual que é o produto que você quer ou esse produto é melhor para você. Isso não existe, porque isso acontece hoje num cenário estático de telas, né? Então,

**Ricardo Forcano Garcia:** Sì.

**Luccas Speranzini:** eh, acho que a gente pode criar essas esses cenários hipotéticos de de jornadas, mas eu também acho que a gente se aprofundar no que é ou o que vai ser essa jornada conversacional agêntica em nessa etapa aqui bem inicial, acho que isso aqui vai ajudar a gente a ter mais materialidade sobre isso. M.

**Marcos Masuchi:** Ô Lucas, boa. Deixa eu, ô Thiago, só vou só colocar alguns pontos aqui pra gente fechando o porque já tá dando horário da reunião, né, que era 2:45. Mas esse esses cenários que você falou, Lucas, o Sérgio mesmo fez algumas simulações que a gente inclusive usou na discussão de se o se o componente de proposal seria adequado ou não. A gente tem lá umas cinco ou seis simulações.

  
  

### **00:44:36**

  

**Marcos Masuchi:** É porque é o que você falou, não existe essa jornada hoje, mas mas ele simulou lá alguns cenários que ficaram bem legais pra gente poder testar. Eu vou te passar depois para passar na verdade pro grupo todo aqui para ter conhecimento. Aí, Ricardo, na nossos que você colocou, que eu concordo, eu acho que é conceitual um pouco melhor a a consideração. Eh, você falou, né, sobre trazer as simulações, esse esses customer esses exemplos. Eu colocaria só em uma etapa que talvez não seja a nossa próxima interação, mas uma um pouquinho mais paraa frente, que a gente já desenhar possíveis experiências, quando a gente tiver um pouco mais maduro também na discussão do grupo aqui, a gente já desenhar algumas possíveis experiências, seja na web ou conversacional ou os dois juntos e aí sim a gente afunila para alguma discussão mais de solução de tecnologia mesmo.

**Ricardo Forcano Garcia:** Так.

**Marcos Masuchi:** Eh, acho que é isso. Thiago, quer quer fazer um complemento aí final pra gente fechar?

**Thiago Goncalves:** Não, só eh o meu era a dúvida com o posicionamento do Lucas ali de a gente não ter a conversação. que a gente não tem, mas eu queria discutir, aprofundar depois qual que seria a diferença com Lead Form Cross. É uma evolução da da ideia do lead formem algumas coisas, mas

  
  

### **00:45:41**

  

**Marcos Masuchi:** Mas é que eu acho que esses temas de lidi eles,

**Thiago Goncalves:** eu

**Marcos Masuchi:** eu ia falar que os temas de lidi eles estão muito presos à visão do liforme em si, né?

**Thiago Goncalves:** por isso é uma evolução.

**Marcos Masuchi:** E e a gente tá,

**Thiago Goncalves:** Para mim é uma evolução.

**Marcos Masuchi:** mas não sei se é evolução,

**Ricardo Forcano Garcia:** Non,

**Marcos Masuchi:** porque eu não sei se a gente deveria partir dele.

**Ricardo Forcano Garcia:** verdade o que estamos falando

**Marcos Masuchi:** Sim.

**Ricardo Forcano Garcia:** una oferta ning canal etapa de considera que criar de no estando estamos hoy no 6 de jullio de 2026 e tipo de inter cliente que estamos falando, o lógico sería pensar una intervacional para ese tipo de de conversa de facto estamos falando una conversa, un asesor finanando con cliente para tratar de entenderl a verdadeira necesidade de cliente de facto acompañar o cliente a descubrir qual é a necesidade que probamente ainda no sabe ben e aor forma de facer iso é una conversa, no que se pregunta, o cliente responde otra pregunta resposta tornar de volta volver a preguntar no bastante ese conceito de ida y volta eso una conversa puede gerenciar bastante Ben, una tela va terita dificultade porque vamos a precisar moitas telas, moitas alternativas es como que estamos anclando en un real estate que a tela, algo que é muito máis dinámico flexible e por definía de deseñar isto como conversa, eh, e porque de facto podemos criar así como primeira opção, non?

  
  

### **00:47:16**

  

**Ricardo Forcano Garcia:** Logo despois podemos pensar si queremos tambén ter telas ou no para iso seria un poco secundario de conceptual de que estamos falando falamos deapa de consideração onde comenza, onde fecha qual é o objetivo etc etc. Segundo ilustremos quais son essas customer essas necessidades do cliente con diferentes escenarios que nos ayudan a entender bem na casuística que estamos falando. Terceiro, como podemos entregar esa espera? idealmente o primera usado a través de una conversa o inclusive de un humano no ser una pensar un humano ser o script para humano no un posi de asesor finanal sería o script daríamos a esa de gerenciar esa conversa que o mesmo que para gente dego con todo podemos a pensar en la parte de tecnolog un pro engulo, sino de como esse acompañamento de descoberta do cliente podemos fazer de forma inteligente, não?

**Renato Gonçalves:** Ricardo, não sei se a gente tem dados, Aurélio, a gente tem dados aqui porque antigamente, no processo que a gente tinha de autoecut existia inclusive uma etapa antes da aprovação que era feito com humano, tá? O que acontecia? Ele, o cliente, ele mostrava o interesse com a gente. Alguém, exatamente o que você disse, alguém ligava para esse cliente, fazia esse cliente se interessar, inclusive pegava dados para precisava ligar pro cliente para pegar alguns dados antes de dar para ele a proposta de crédito.

  
  

### **00:49:03**

  

**Renato Gonçalves:** Não sei, Aurélio, se tem histórico disso de aprendizado lá atrás ou essa base de clientes ali que não sei se tem alguma coisa registrada em algum lugar, tentando lembrar

**Aurelio Saraiva:** Eh, provavelmente tem Renato,

**Renato Gonçalves:** aqui.

**Aurelio Saraiva:** tá? Mas assim, vai ser difícil da gente encontrar dentro do nosso confluência aí,

**Luccas Speranzini:** Não,

**Aurelio Saraiva:** tá?

**Luccas Speranzini:** não. A

**Aurelio Saraiva:** É difícil achar nosso confluência, né?

**Luccas Speranzini:** gente

**Aurelio Saraiva:** E a gente teria que encontrar pessoas que trabalharam nesse projeto há um tempo

**Renato Gonçalves:** Não, no MDO tem no MDO.

**Aurelio Saraiva:** atrás.

**Renato Gonçalves:** Não,

**Ricardo Forcano Garcia:** Sì.

**Renato Gonçalves:** deveria ter no MDO.

**Gabriela Marques:** Eu eu posso pedir pro Claud vasculhar e ver se ele acha alguma

**Luccas Speranzini:** não, mas é que eu não acho que é uma boa analogia.

**Aurelio Saraiva:** É.

**Renato Gonçalves:** Eu não sei.

**Luccas Speranzini:** Eu não acho que é uma boa analogia.

**Gabriela Marques:** coisa?

**Aurelio Saraiva:** Ne.

**Luccas Speranzini:** Eu não acho que a Para mim a melhor analogia é o é o Corban. A melhor analogia do que o Ricardo tava falando para mim é o é o assessor financeiro,

  
  

### **00:49:36**

  

**Renato Gonçalves:** Eu

**Luccas Speranzini:** é a instrução que a gente dá pro assessor financeiro, parceiro nosso. Eh, então quando a gente vai lá e dá um tool kit sobre os nossos produtos, como que ele tem que vender, como que ele tem que receber o cliente pela primeira vez quando ele demonstra interesse, para mim é esse o o assessor que a gente tem quer criar aqui, é o nosso nosso assessor interno.

**Renato Gonçalves:** acho que é, eu acho que é uma mistura, cara.

**Luccas Speranzini:** Esse cara que você falou,

**Renato Gonçalves:** Eu acho que são os dois.

**Luccas Speranzini:** ele já vinha depois de de interesse de ele já tava lá depois dos

**Renato Gonçalves:** Nem sabia que era acredita. Ele nem sabia que era acredita cara,

**Luccas Speranzini:** campos.

**Renato Gonçalves:** na época. Ele nem sabia que era acreditas. A gente ligava pro cara porque o cara não ligava pra gente.

**Luccas Speranzini:** Ah,

**Renato Gonçalves:** A gente ligava pro cara.

**Luccas Speranzini:** era o do Alt Bound.

**Ricardo Forcano Garcia:** Sì,

**Renato Gonçalves:** É. Não,

**Luccas Speranzini:** Está

**Renato Gonçalves:** eu vou te ligar.

**Ricardo Forcano Garcia:** o único Renato pode ser interesante se poderamos ter acceso a esos dados no estruturados. A a única dúbida teria con iso é que na parte da créditas as preguntas da genteente estar enfocadas no dire que estamos falando sino

  
  

### **00:50:37**

  

**Renato Gonçalves:** É, pode

**Ricardo Forcano Garcia:** direcemos

**Renato Gonçalves:** ser.

**Ricardo Forcano Garcia:** una encontrante

**Renato Gonçalves:** Então é, OK. Só para só eu concordo. Não acho que não. Enfim. E sobre o agente de educação financeira que algum assessor criou, a gente tem criado aqui. Pode falar também com o Gu ali.

**Ricardo Forcano Garcia:** Si,

**Renato Gonçalves:** A gente táa falando com ele agora que que ele já testou,

**Ricardo Forcano Garcia:** si eu que conecta moito con ese conceito de educación

**Renato Gonçalves:** né? Então,

**Ricardo Forcano Garcia:** financeira e que que by the way conecta con esa idea que venimos falando de como diferenciar a gente de concorrentes en esa etapa inicial, no que no vamos directamente a vender un producto, que queremos acompañar a clientes. fase previa no

**Marcos Masuchi:** Bom, é o próximos passos aqui eu vou,

**Ricardo Forcano Garcia:** enti

**Marcos Masuchi:** bom, a gente falou sobre conceitual melhor etapa de consideração. Ponto um, ponto dois, ilustrar essas jornadas principais, ponto três, desenhar experiência ideal com esse viés conversacional e depois a gente funilar para soluções de tecnologia. E aí, vamos pegar esses aprendizados que a gente falou agora no final aqui para ver se dá para explorar alguma coisa. E ponto, eu vou criar um canal no Slack, tá? Pra gente poder colocar esses resumo das reuniões lá e a gente e e ir já eh colocando os documentos e eu ia propor a gente fazer mais uma conversa desse grupo semana que vem já em cima de um documento com esses esses quatro ou cinco pontos aí mais mais amadurecidos.

**Ricardo Forcano Garcia:** Si, como esta es una conversa bastante aberta, eu aor forma de traballar un poco iterativa, non?

**Marcos Masuchi:** Sim,

**Ricardo Forcano Garcia:** Vamos a tratar de una primera vers 1 2 3 c\*

**Marcos Masuchi:** sim.

**Ricardo Forcano Garcia:** así rápida en unos días conversar próxima semana

**Marcos Masuchi:** Vamos trocando no canal.

**Ricardo Forcano Garcia:** iteremos algo.

**Marcos Masuchi:** Perfeito.

**Ricardo Forcano Garcia:** Vamos avanzando perfetto.

**Marcos Masuchi:** Fechado. Valeu, pessoal.

**Renato Gonçalves:** Tchau pessoal, obrigado.

**Ricardo Forcano Garcia:** conversa.

**Renato Gonçalves:** Valeu, gente.

**Ricardo Forcano Garcia:** Obrigado,

**Marcos Masuchi:** Valeu, pessoal. Co?

**Gabriela Marques:** Valeu,

**Eduardo Maçan:** Valeu, gente. Tchau.

  
  

### **A transcrição foi encerrada após 00:52:30**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
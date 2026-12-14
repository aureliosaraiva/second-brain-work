# **ð Observações**  

 set. 10, 2026

## **\<Touch point\> AI Factory Software Development**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com)

Anexos [\<Touch point\> AI Factory Software Development](https://calendar.google.com/calendar/event?eid=MzVpcWM3M2Z2amJtbnZ1MGZtN2lscm5jbG9fMjAyNjA5MTBUMTYxNTAwWiBkYW5pZWwuZ29uY2FsdmVzQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?usp=drive_web&tab=t.ypq4dgtb1ri4) 

  
  

### **Resumo**

Reunião de engenharia debateu métricas de desenvolvimento com foco na adoção do Harness.  
  
**Apresentação de Métricas de Desenvolvimento**  
Métricas semestrais apontam lacuna na adoção do Harness e aumento no tempo de ciclo.  
  
**Debate sobre Obrigatoriedade do Harness**  
Lideranças discutiram a imposição do uso do Harness para padronizar o fluxo de desenvolvimento.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção padrão do Harness para engenharia** O Harness foi estabelecido como a forma padrão de trabalho e desenvolvimento na companhia, contando com curadoria centralizada e flexibilidade para especializações locais dos times.

  
  

### **Próximas etapas**

  - \[Daniel Gonçalves, Thiago Goncalves\] Agendar Reunião: Agendar reunião para discutir a estratégia de comunicação e os gargalos sobre a obrigatoriedade do uso do Harness, abordando tokens e escalabilidade.
  - \[Marcos Masuchi\] Compartilhar Referência: Localizar e compartilhar com o grupo o texto sobre reforço positivo de um CTO relacionado ao uso de IA.
  - \[Daniel Gonçalves\] Unificar Iniciativas: Unificar as iniciativas de desenvolvimento agêntico em curso, centralizando a comunicação com Carol e Raul para garantir uma visão alinhada do ciclo de vida.
  - \[The group\] Estudar Ferramentas: Estudar ferramentas como Statsig e Apple para a implementação de testes AB agênticos.
  - \[Daniel\] Alinhar com Zaca: Estabelecer alinhamentos semanais com Zaca sobre as iniciativas de desenvolvimento da equipe de HRTEC.
  - \[Daniel\] Incluir Rafa: Adicionar o Rafa nas próximas reuniões deste grupo.

  
  

### **Detalhes**

  - **Apresentação do Ponto de Contato Periódico de Engenharia e Desenvolvimento Agêntico**: Daniel Gonçalves abriu o primeiro ponto de contato mensal para lideranças de engenharia com o objetivo de alinhar o planejamento da fábrica de desenvolvimento de software e as estratégias de desenvolvimento agêntico de software que afetam diretamente os times e as tribos. Thiago Goncalves ([00:01:20](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.csoa5hf6pmtk)) ([00:04:10](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.35f9j72w5wfk)) concordou com a importância de aproximar as lideranças de tecnologia para ter uma visão ampla de todas as frentes.
  - **Apresentação de Métricas de Desenvolvimento e Lacuna na Adoção do Harness**: Daniel Gonçalves ([00:05:35](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.m156qj3ipv0v)) apresentou métricas do semestre, destacando uma lacuna significativa entre o uso geral de inteligência artificial para escrita de código (linha verde) e a adoção efetiva do plugin de desenvolvimento Harness (linha azul), além de apontar que o tempo de ciclo mediano aumentou desde maio devido a gargalos na revisão de código. Ana Lucia ([00:08:51](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.955bg13s73jb)) destacou que instabilidades no ambiente de homologação também aumentam o tempo de validação dos times, enquanto Aurelio Saraiva ([00:10:15](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.i7jawja0jmqs)) comentou que a divisão de solicitações de pull request em partes menores aumenta o tempo de processo síncrono.
  - **Composição de Pull Requests, Erros de Classificação e Throughput**: Eduardo Maçan questionou o impacto de pull requests grandes gerados por inteligência artificial na qualidade final do código, enquanto Daniel Gonçalves ([00:11:15](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.tke20si7qokz)) indicou que a taxa de alteração permanece estável e baixa. Aurelio Saraiva ([00:12:33](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.989o2kg2c0qm)) explicou que o aumento de pull requests classificados como bugs decorre em parte de erros de classificação automática dos agentes ao interpretarem termos genéricos como "fix". Thiago Goncalves ([00:13:39](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.3un6vth6ggsa)) e Daniel Gonçalves ([00:14:49](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.905u8imdjtsu)) discutiram o throughput, mencionando que em agosto foram entregues 3.316 pull requests (o dobro de janeiro), embora o tempo de ciclo médio seja de cerca de 4 horas, com pull requests de cauda longa chegando a 50 horas, conforme apontado por Renato Zannon ([00:16:01](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.pflw60gfmsjz)).
  - **Debate sobre a Obrigatoriedade e Evolução do Uso do Harness**: Daniel Gonçalves ([00:17:38](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.qpkvhmpdz4f)) propôs tornar o uso do Harness obrigatório para padronizar o fluxo de desenvolvimento agêntico nas squads. Aurelio Saraiva ([00:19:15](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.npqsz0jw8r54)) apoiou estabelecer a ferramenta como a forma padrão de trabalhar na Creditas, enquanto Renato Zannon ([00:20:20](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.l1buqzr9dign)) argumentou que impor obrigatoriedade gera resistência, sugerindo focar nos benefícios e na correlação com a performance. Eduardo Maçan ([00:21:31](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.pk8n8ww3v28i)) e Renato Zannon ([00:31:58](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.jnsoflleq35e)) defenderam a necessidade de adaptar o Harness para contextos específicos (como produtos voltados ao cliente versus plataformas) e manter a fábrica como curadora. Ana Lucia ([00:22:55](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.a4l4bv105yow)) defendeu uma postura mais firme, afirmando que os times carecem de maturidade para decidir autonomamente e apoiando a obrigatoriedade com embaixadores e contribuições estilo código aberto. Thiago Goncalves ([00:27:22](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.m7hnbvm2ywos)) concordou com a obrigatoriedade, alertando sobre os limites de tokens e a dependência de especificações de produto. Marcos Masuchi ([00:29:35](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.eonbl6y3z310)) pontuou que a adoção de competências de produto está em 30% com meta de chegar a 80%, e Daniel Gonçalves ([00:33:22](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.5j1q4zw7snba)) concluiu que o Harness deve ser tratado como um produto com suporte a descoberta a montante.
  - **Visão do Ciclo de Vida do Desenvolvimento Agêntico de Produtos**: Daniel Gonçalves ([00:36:11](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.fo2dacdpbfxy)) detalhou o panorama completo do ciclo de desenvolvimento agêntico, abrangendo desde a definição de indicadores-chave de desempenho, descoberta, prototipagem, criação de requisitos, desenvolvimento com Harness, homologação, acompanhamento pós-implantação até a entrega e testes. Marcos Masuchi ([00:40:16](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.pnb5mknxrx5x)) ([00:43:29](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.lvl2o1lrpn7c)), Thiago Goncalves ([00:41:23](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.9p0iyc8sf2ki)) e Renato Zannon ([00:44:28](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.t9ty6jfj8ekc)) discutiram iniciativas fragmentadas em andamento, como o agente de análise de dados do Mixpanel liderado por Raul, prototipagem no Figma com Cloud Code na squad de orquestração, e a lacuna de ferramentas para testes A/B agênticos e observabilidade.
  - **Proposta de Teste Prático com o Time de HR Tech e Conclusões**: Ana Lucia ([00:47:04](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.ky07xfr16cds)) propôs testar a integração de ponta a ponta a montante com o código utilizando o time de tecnologia de recursos humanos na frente de cartão de benefícios e portal de recursos humanos sob a liderança técnica de Zaka. Marcos Masuchi, Fabricia Doria e Daniel Gonçalves ([00:48:21](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.b5xy5kakusxb)) concordaram com a iniciativa e sugeriram incluir Rafa nas próximas discussões. A reunião foi encerrada com a avaliação positiva de Fabricia Doria ([00:49:29](https://docs.google.com/document/d/1_kI0fDUh5oFBEjhVsF6fOx-E5LnMMX9YnQ8cIiqgg1k/edit?ouid=108913238464406425154#heading=h.l2hweu9ek5ao)) sobre a relevância da agenda integrada.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=PMFPo_cx3pEFKwpfKCCHDxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 10, 2026

## **\<Touch point\> AI Factory Software Development - Transcrição**

### **00:01:20**

  

**Marcos Masuchi:** E aí, Daniel? Fala,

**Daniel Gonçalves:** Beleza.

**Marcos Masuchi:** tudo bem?

**Aurelio Saraiva:** E aí, Daniel? E aí, Massock?

**Marcos Masuchi:** Beleza,

**Daniel Gonçalves:** Tem uma agendinha aí pós alço, né?

**Marcos Masuchi:** porel. É pós quase no café da tarde aí, cara.

**Aurelio Saraiva:** Eh, prenta,

**Marcos Masuchi:** Tando a janta.

**Aurelio Saraiva:** pranta.

**Daniel Gonçalves:** Não adianta.

**Aurelio Saraiva:** É, deixa eu ver. 6 da tarde. Sol, a pouco tem que jantar.

**Daniel Gonçalves:** Aí tá comade de verão ainda, né?

**Aurelio Saraiva:** Verão ainda. Ô Daniel, depois a gente tem que ver aí. Eu acho que tem que fazer um um handoff do do agente para para vocês aí, né? Tem começar a fazer.

**Daniel Gonçalves:** do zelador.

**Aurelio Saraiva:** Sei. É isso aí.

**Daniel Gonçalves:** Sim, inclusive é parte de um tema aqui da Touch Point. Acho que

**Aurelio Saraiva:** Ah,

**Eduardo Maçan:** Olá,

**Aurelio Saraiva:** e o maç Па.

**Marcos Masuchi:** Fala maçã.

**Fabricia Doria:** Oi. Oi, pessoal.

  
  

### **00:02:31**

  

**Fabricia Doria:** Boa tarde.

**Marcos Masuchi:** Tarde.

**Daniel Gonçalves:** peguei o horário de almoço mesmo da galera aí.

**Fabricia Doria:** Eu nem vou conseguir almoçar hoje porque eu saí da reunião agora, corri, peguei um pedacinho de cuca, comi e vim para cá. Eu

**Thiago Goncalves:** Fala pessoal, tudo bem?

**Marcos Masuchi:** Beleza. No.

**Daniel Gonçalves:** Beleza.

**Thiago Goncalves:** Gente, só para avisar, começou uma tempestade aqui foi alguns minutinhos, então se gerar alguma estabilidade aqui é porque o clima tá feio,

**Fabricia Doria:** olhei pra rua porque aqui também eu disse é

**Thiago Goncalves:** cara. do nada. p\*\*\* vento.

**Ana Lucia:** Hello.

**Fabricia Doria:** Hello Ho.

**Eduardo Maçan:** Ja.

**Daniel Gonçalves:** Acho que estamos quase todos. Falta só e né,

**Eduardo Maçan:** Ah.

**Daniel Gonçalves:** que confirmaram também.

**Thiago Goncalves:** O o Ricardo talvez não consiga mesmo participar, tá?

**Daniel Gonçalves:** Não, beleza.

**Thiago Goncalves:** Mas a gente manda as notas para ele lá e para ele dar uma olhada nas notas.

**Daniel Gonçalves:** Combinado. Cara, eu odeio esse negócio aqui, mas é o único feedback que eu vou ter do que tá só. É, como a gente tem pouco tempo, eu acho que eu já vou começar.

  
  

### **00:04:10**

  

**Daniel Gonçalves:** Eh, a ideia aqui desse touch point é ele ser periódico. Acho que a gente pode experimentar mensal a gente precisa estender ou diminuir ali a periodicidade. Que tava conversando com o Thiago outro dia, a gente entende que seria importante as lideranças de engenharia terem ciência do que que a gente tá planejando

**Aurelio Saraiva:** เ

**Daniel Gonçalves:** aqui enquanto a factory de software development e acaba que afeta diretamente ali os times, as tribes eh dos times de vocês também. A ideia que também é pegar, né, inclus, né, às vezes temos contribuições de eh de pessoas de lideranças de tecnologia aqui ou até de membros dos teams, eh, pra gente se apoiar nessa nova fase aí de desenvolvimento de software agêntico, né, tá temos algum tempo nisso, mas eh toda semana é um flash novo, né, tipo novas novidades, eh novas estratégias. Eu acho que vale a pena a gente sempre estar perto um dos outros aqui pra gente poder discutir os temas. Eh, não sei se você quer comentar alguma coisa, Thiago? Eu posso seguir aqui?

**Thiago Goncalves:** É, tô falando. Acho que é isso mesmo aqui. Acho que aproximar. Aurélio tava acompanhando mais próximo ali as frentes como um todo, mas acho que vai ser legal aqui a gente ter visão de todo mundo.

  
  

### **00:05:35**

  

**Daniel Gonçalves:** Boa. Beleza. Eh, trazendo uma agenda aqui, né? Primeiro, quero sempre trazer uma visão de métricas, algumas métricas que a gente tá perseguindo ao longo do semestre ou quáter e afins. Eh, um segundo momento para falar da adoção do Harness, né, pra gente entender ali se a gente consegue tornar isso de certa forma obrigatório. Eh, tem algumas estraté até que que eu mapei, o time mapeou também. Eh, uma terceira parte da agenda é mostrar o que que a gente tá entendendo com o desenvolvimento, o ciclo de vida do desenvolvimento de produtos digitais, né? Aí não engloba somente engenharia, envolve produto, envolve design também. e como que a gente dentro da factory a gente consegue encaixar tudo isso num ciclo agêntico, né, que é um panorama, uma visão de praia que a gente vê ali, eh, em termos de desenvolvimento de produtos digitais dentro da Creditas. E por último também trazer o roadmap atual, né, do que que a gente tá trabalhando, o que que a gente vê de eh daqui poucos meses e o que que a gente vê no médio longo prazo ali no eh na evolução aqui das dos produtos e frentes que a gente tá atacando. Eh, trazendo uma visão de métricas, eh hoje eu trouxe quatro métricas aqui.

  
  

### **00:07:01**

  

**Daniel Gonçalves:** Eh, uma delas, eu acho que talvez todos aqui já estejam cientes, né, que a gente já meio que a gente consolidou o uso de a dentro do Creditas, eh, para quando a gente fala em nível de, eh, código sendo escrito com IA, eh, essa linha verde, ela é o que representa o uso da IA como um todo, né? Tipo, eu abri uma um por request, escrevi um código usando o IA, independentemente se é harness ou não. E o azul aqui, ele é a adoção do harness de fato, né? Quando a gente vê o trail eh do harness ali do nosso plugin de desenvolvimento, ele só é a gente só tem a o tracing ali desse dos quando o PR ele é aberto via nosso comando, né? Então a gente tem um gap bem grande hoje, né, tipo do uso do IA versus do uso do Harness. Se a gente olha desde aado adoção da IA também a partir de maio ali, né? Em maio a gente já tinha cerca de 50% do uso de A via do uso de A para escrita de código. Eh, a gente tem alguns comportamentos curiosos também quando a gente olha para outras métricas, como late time, a mediana, a composição dos PRs no período e os PRs por dev ativo, né? Tipo, a gente olha pro lead time, curiosamente, né, a gente tem uma percepção, talvez a gente seja mais rápido para desenvolver software, desenvolver código com IA, mas se a gente olha o lead time mediano, eh, ele, na verdade, ele cresceu um pouquinho desde maio, nada muito absurdo, mas a gente não necessariamente diminuiu o tempo de vida do T request ali, né?

  
  

### **00:08:51**

  

**Daniel Gonçalves:** Tipo, a gente escreve o código rápido, mas a gente eh demora certo tempo pra gente entregar ele em produção.

**Eduardo Maçan:** M.

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** a gente já conhece alguns gaps eh botonex que a gente eh tem nesse ponto. Hoje ele tá no code review, né? Tipo, hoje a IA escreve código, mas ainda é um humano que tem que revisar. Então a gente tem algumas iniciativas quanto a isso também que a gente tava dando paralelo.

**Eduardo Maçan:** Ja.

**Daniel Gonçalves:** Mas trazer essa visão também porque ela é importante, né? a gente eh entende ali quanto tempo em um PR médio, né, um PR típico gasta eh para ele até ele chegar em um ambiente produtivo. Pode falar.

**Ana Lucia:** desse ponto aí, Dani, alguns dos meus times, e a gente já tem uma frente sobre isso, eu vejo que além da questão do tempo ali para aprovar o PR, tem o tempo para eles conseguirem fazer os testes em ambiente de stage. É, os times, acho que ainda os times que dependem de muitas plataformas, muitos sistemas para fazer teste, para fazer uma validação, eles demoram muito porque o o ambiente de stag muito instável. Então, acho que em alguns times também tem esse efeito colateral, a gente tá melhorando e etc. Tem algumas ações, mas talvez depois quando você for fazer um deep dive, alguns times você pegue também esse fenômeno, tá?

  
  

### **00:10:15**

  

**Ana Lucia:** Yeah.

**Daniel Gonçalves:** Boa. Ja.

**Aurelio Saraiva:** Eh, só também complementando analô aí, né? Eh, nesse ponto do listage, né? Tipo, a gente seguiu com uma estratégia ali, ah, vamos tentar reduzir o número de perrs, ou seja, vamos reduzir, não, reduzir o tamanho de perr e vamos quebrar o perr em vários perses, né? Isso também acabou gerando, na minha percepção, outro efeito aí que é muito similar ao que a Lu comentou, né? Que é se eu tenho mais perres, né? Eu tenho que fazer o deploy, tenho que acompanhar isso durante 15 minutos, um no tempo médio. Então, se eu tenho 10 P, são 10 vezes 15 minutos, quando na verdade às vezes eu poderia ter um PR, 15 minutos de acompanhamento de produção. Tô dando um exemplo aqui. Então, assim, quanto mais perrs, né, mais o aumento o tempo de processo síncrono que um um dev faz,

**Eduardo Maçan:** É,

**Aurelio Saraiva:** né?

**Eduardo Maçan:** mas isso tem assim eh eh quando você tem um humano programando um PR menor é desejável para que seja fazil.

  
  

### **00:11:15**

  

**Eduardo Maçan:** Agora, essa é uma premissa que vale também para para Iar. a gente tá, quando a gente faz PRs muito grandes usando IA, eh, e a gente abraça isso para ter menos PRs, eh, que consequência a gente eventualmente pode ter no no resultado final do código? Uma coisa que tava notando aqui,

**Daniel Gonçalves:** Sì.

**Eduardo Maçan:** né, nesse gráfico de PR composition aqui, é que assim tem uma tendência, não sei se ela se mantém ou se é, mas são quatro meses ali, de aumentando o número de PRs de bug e de refactors, né, é o topo e a base ali da Isso é uma consequência também da gente, sei lá, do código que tá sendo gerado com Ja. a gente tá tendo que revisar mais, voltar atrás mais vezes ou a gente já chegou a dar uma olhada nessa nessas hipóteses?

**Daniel Gonçalves:** É, reagindo a isso, estudos preliminares, a gente ainda precisa ter um drip drive maior, mas não é que a gente tá piorando a qualidade de coisas em produção. Eh, quando a gente olha change rate, outras métricas ali, ela tá estável e baixa, saudável. Eh, o que a gente tem visto é que há mais proatividade do dev em atividades do tipo bug, eh,

**Eduardo Maçan:** Ага.

  
  

### **00:12:33**

  

**Daniel Gonçalves:** enquanto ele tá trabalhando numa feature, ele consegue paralisar outras atividades ali e eh atividades de de bug ali são menores, costumam eh ter essa produtividade do dev. E também tem o a o programa de KLO, que a gente tem visto que pegou um share bem interessante desse desse percentual de bugs aí,

**Aurelio Saraiva:** É, tem mais um fator, tá? Daniel, aqui é a classificação errada da pelo pelo agente, né? O agente às vezes interpreta o PR, né, ou ah, com outra outra coisa. Por exemplo, corrigir um texto que tava errado, sabe? Isso normalmente não entra como bug, muitas vezes, né? Entra como um ajuste de tarefa, né? E aí quando ele vê a palavra fix, coisas muito gera eh desse tipo assim, ele classifica o PR como bug, né? E o dev não vai revisar se o título do PR tá OK, se a classificação tá OK, muito dificilmente, né? Então tem o erro de classificação automática também aqui que ocorre também em alguns cenários,

**Eduardo Maçan:** Ага.

**Aurelio Saraiva:** tá?

**Daniel Gonçalves:** Sì.

**Thiago Goncalves:** É, deixa eu só trazer uma reflexão também sobre esse número do lead time, né?

  
  

### **00:13:39**

  

**Thiago Goncalves:** Quando a gente olha lead time, eh, vamos pegar a base de comparação. Eu deveria conseguir, eu, eu olho de time, eu penso assim, cara, é uma tarefa ou uma feature, sei lá, qual é a definição que a gente tá olhando aqui de quanto tempo ela demora para sair naquele naquele momento. Então, 4 horas. Então, peguei uma tarefa, demorei 4 horas para executar aquela tarefa. Então, isso eu tô olhando para ele de time e tô vendo quanto tempo teve aqui. A gente teve um aumento relativo e a gente sabe onde estão os gargalos e afins, né? Estamos trabalhando para conseguir melhorar isso. Só que na prática, eh, meu leditime é uma métrica, mas qual é o meu truput no final, né? Tipo, na verdade tô conseguindo entregar, posso estar com um aumento marginal em lead time e de repente eu tô conseguindo entregar cinco, seis features em paralelo, sabe? Eh, ao invés de uma só. Então, embora o lead time seja uma méica importante pra gente reduzir, esse truput do que a gente tá conseguindo entregar também, que gera valor pro cliente final,

**Aurelio Saraiva:** M

  
  

### **00:14:49**

  

**Thiago Goncalves:** eu sei que a gente tem uma dificuldade ainda em metricar o que gera valor pro cliente final. Eh, embora essa esse PR composition ajuda também é um ponto importante porque E no final agosto a gente teve 3.316 ferres. É um sinal, talvez não seja médico ideal, mas é o dobro de janeiro. Да.

**Daniel Gonçalves:** Sim. É tipo, tem isso mesmo, né? O Truput ele realmente é é relativo ali. Ah, só que também vale a gente sempre ficar de olho no lead time, porque mesmo com Tropult alto, né? Foi esses 3.000, 3.500 PRs a mais que a gente a mais não, que a gente fez em agosto, a mediana dele que a gente gastou 4 horas me quase para para entregar, né? Mesmo tando truput, a gente entrega mais coisas ao mesmo tempo, talvez, mas é bom a gente olhar pro tempo para ver se a gente não se a nossa esteira, a pipeline de desenvolvimento, ela não tá sendo prejudicada de alguma forma.

**Thiago Goncalves:** Eh, Eu acho que a gente não tem que olhar. É isso mesmo. Eu acho só que o olhar só pro lead time e falar:"Não, estamos tendo sucesso porque a gente aumentou o o triputanamente é real. A gente não aumentou,

  
  

### **00:16:01**

  

**Thiago Goncalves:** reduziu o lead time, perdão.

**Renato Zannon:** Pô, é, também tem uma questão que aí é um pouco que aí a mediana, né? Eh, a gente pode ter um volume grande de PRs com tempo bem mais curto que esse, eh, e alguns de cauda longa. Não sei se chegou a ter uma trazer também uma distribuição, Danil só, só mediana.

**Daniel Gonçalves:** É, o de calda longa ele fica bem mais extenso que esse volume aqui. Chega perto de 50 horas a média.

**Renato Zannon:** Sim, imagino. Imagino.

**Daniel Gonçalves:** Então,

**Renato Zannon:** E deve que algumas com minutos.

**Daniel Gonçalves:** sim.

**Aurelio Saraiva:** M.

**Thiago Goncalves:** Só uma sugestão, controla o tempo aí para para você ver se você não deixar de passar os pontos que você acha mais importante, tá bom?

**Daniel Gonçalves:** Beleza?

**Thiago Goncalves:** Yeah.

**Daniel Gonçalves:** Então assim, eh, algumas métricas que a gente tem olhado, eh, eu acho que vale a gente sempre trazer, tipo, algumas métricas mais gerais como essas e dependendo do touch point a gente pode trazer algumas métricas mais específicas ali, eh, a nível do detalhe. Só que dado isso, né, tipo essas quatro métricas, eh, atualmente a gente tem olhado bastante pro L time, olhando lá pro PowerQuest, eh, pro code review e afins, pra gente automatizar aquele processo, mas, eh, chamou muita atenção pra gente esse gap da adoção de A versus adoção do R. Eh, um ponto que a gente queria propor aqui para trabalho, seja em setembro, outubro, segundo, quarto trimestre ali da de 2026, eh, pra gente tentar trazer uma doção do Harness mais gradual, eh, mais afinca ali,

  
  

### **00:17:38**

  

**Daniel Gonçalves:** que, eh, teve alguns cenários, né, tipo ali no primeiro semestre, a gente fez o start kit mais para impulsionar o uso de ar prosi, que às vezes não ten tinham muita conhecimento ou habilidade na implementação com uso de a e esse harness ele não era de certa forma obrigat ele era opcional pra pessoa poder utilizar conforme ela quisesse. Só que a o que a gente tem visto também é que a adoção da IA não necessariamente trouxe uma mudança na forma de trabalho ali da do time ou do Square ou da Tribins que exige talvez uma um planejamento maior, né, em cima da das atividades que vai ser construídas e afins. E queria trazer aqui, eu sei que algumas pessoas levantaram a mão, ainda não tô vendo aqui no feedback, eh, mas queria trazer uma proposta da gente tornar o uso do HNES de certa forma obrigatório. Eh, a gente não consegue a nível de factory tornar isso obrigatório porque o uso do Hines ele tá dentro do cloud code, né? Então o Dev ele decide fazer usar ou não eh arbitrariamente ali. Eh, só que aí a gente queria fomentar esse uso dentro do das tries squads, porque a gente acredita que o uso do Harness ele traz outros benefícios além do drift time, além de outras métricas que a gente mencionou ali para pro fluxo de desenvolvimento agêntico, né?

**Aurelio Saraiva:** Bom, eh, não deu para para trazer para você, mas na terça a gente já falou sobre esse tema aí, tá?

  
  

### **00:19:15**

  

**Aurelio Saraiva:** Eh, do Harners, né? E e a gente vai intensificar mais o uso do Harners, né? e não como uma opção, eh, não como opcional, mas sim como forma de trabalhar acreditas, né? Então, a ideia é a gente talvez levar agora já no rendes, pegar um espacinho ali, tá, do próximo agora de setembro e e já passar essa mensagem aí que, tipo, eh, cara, não dizendo que assim obrigatório de cara assim, mas ele não é, mas dando uma mensagem que ele não é opcional, né? Ele é a forma de trabalhar acreditas. Então, eu acho que isso vai ajudar também. Aí tem o reforço de todo o time, né, para controlar isso no dia a dia, né?

**Renato Zannon:** Pô, é o o Orelho acabou tocando num ponto que eu ia tocar, acho que só para para linha mensagem também. Eu acho que falar que uma ferramenta de desenvolvimento é obrigatória, gera um atrito que não não necessariamente é útil. Aí você vai ter um pushback da galera falar:"Ah, p\*\*\*, não, porque eu tenho deu jeito especial aqui, eu prefiro o meu jeito. E é muito melhor,

  
  

### **00:20:20**

  

**Renato Zannon:** muito mais eficiente." Eh, tá beleza. A gente nunca foi alguém falar que, por exemplo, você tem que usar determinado editor ou não. Eh, então não vejo tanto problema assim, mas eu concordo em oficializar. Não, gente, isso aqui é o jeito que a gente trabalha. Não é que você vai ser punido se você não seguir,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** mas sei lá, se você tá divergindo disso, sua performance tá pior, cara. justifica o porquê. Eh, eu eu iria contra, pelo menos como primeira estratégia, falar de de obrigatoriedade.

**Daniel Gonçalves:** trazer os benefícios, né, de usar Tá.

**Renato Zannon:** É, os benefícios é assim,

**Eduardo Maçan:** Não.

**Renato Zannon:** mostrar que você vai ter uma vida mais difícil se Não zá

**Daniel Gonçalves:** É, concordo.

**Thiago Goncalves:** Ah, eu tava esperando. Ô, fala aí na frente. Eu falo já.

**Eduardo Maçan:** Não ia comentar também que eh um pouco do que o Aureli disse, a gente já começou a a fazer um um push até na na última reunião, eu falei pro pessoal isso, né, que era o jeito que do jeito da acredit trabalhar a gente devia adotar. Isso é parte da dessa desse discurso que a gente tá alinhando de tornar isso obrigatório.

  
  

### **00:21:31**

  

**Eduardo Maçan:** Se eu eu acho eu eu entendi o que você quis dizer, Zon, mas eu colocaria uma vírgula ali porque assim eh me pareceu uma proposta de valor muito ruim dizer que se você não usar sua vida vai ser pior. Mas eu eu entendi o seu ponto. Eu acho assim, a gente tem sim que mostrar que a sua vida vai ser melhor usando e a gente tem que que fazer de uma maneira que seja mesmo, né? Tipo, se a gente tem alguma coisa aqui no no processo de um dev individual ali que é melhor do que o harness, pô, isso é uma oportunidade da gente melhorar o harness, pelo menos para para um determinado contexto. Eu acho que a dificuldade maior vai est em a gente encontrar esses momentos em que eh o Harners ainda não tá bom para determinados contextos. Eu queria depois ver um pouquinho mais em detalhes do do das últimas atualizações ali sobre o processo, porque, por exemplo, eu vejo que o processo de desenvolvimento em um produto customer facing é diferente do processo de desenvolvimento em uma plataforma. Então a gente, provavelmente nesses contextos são alguns que a gente vai ter que ter adaptações no harness. E aí entra naquilo que a gente tava discutindo, né, Dani? como é que a gente cria um mecanismo de colaboração e de especialização que faça sentido, que não vire também a casa da mãe Joana, todo mundo fazendo modificações no Harness, como é que a gente cria essa, entre aspas governança, mantendo uma colaboração.

  
  

### **00:22:55**

  

**Eduardo Maçan:** Eu acho que esse é o ponto que a gente para pra gente poder realmente ver a doção crescendo e a gente ter isso como obrigatório, a gente vai precisar resolver, né? Porque se simplesmente deixar obrigatório e depois eu acho que vai cair nesse cenário do Zanon mesmo, do pushback.

**Ana Lucia:** Eu vou trazer uma visão um pouco polêmica, não me batam, tá?

**Aurelio Saraiva:** Что?

**Ana Lucia:** Mas eu lembro de uma frase da An que it's not a democracy. Eu acho que aqui a gente tá sendo muito, meu Deus, cuidado, não vamos falar que é obrigatório e etc, mas vai. Eh, a gente pode amenizar as palavras e afins, mas é esse o caminho. Eh, a gente equalizar o modelo de trabalho dos times também vai facilitar a adoção da IA, vai facilitar a qualidade de trabalho que hoje os times estão com uma qualidade de trabalho. Vou falar por mim, tá? que eu tenho tido muitas preocupações. participa de várias conversas comigo, Aurélio e Afins. Eh, e essa questão de ai Deves, façam o que vocês acharem, mas tá aqui uma alternativa. Eu acho que a gente não tem no time de desenvolvimento maturidade para esse tomada de decisão sozinho, né? Eles num geral, eu acho que tem times que tão mais maduros, mas quando a gente olha pro espectro creditas, eh, quando a gente dá muita alternativa paraa galera, não necessariamente eles vão tomar ali as melhores decisões.

  
  

### **00:24:29**

  

**Ana Lucia:** A sugestão que eu dou aqui, uma coisa que eu tô fazendo ali com o meu time é nós definimos os embaixadores, certo, do hardness nos times. Os embaixadores não estão usando hardness, isso é um problema. Então, o que que eu tenho conversado com os times? O, a pessoa que tá como embaixadora, ela tem que usar, ela tem que ver, tá funcionando pro meu time, não tá funcionando pro meu time, tem um gap, chamar o Dani, o time que d ali da E Factory, levar os feedbacks do por que não tá funcionando, eventualmente alguma coisa. E aí esse ponto que eu acho que a Factory vai virar um gargalo muito rápido, eh eles não vão dar conta de desenvolver tudo que precisa. a gente tem que ter uma política de contribuição de código meio que formato open source de mercado, sabe assim, para que a gente tenha contribuições e a gente consiga avançar na velocidade que precisa. E quando a gente leva o Harness pro time, precisa ficar claro para eles que a gente não tá falando de um apoio de desenvolvimento só do ciclo de código. O Harness, ele precisa chegar num ciclo ali do começo, que é da ideação, da construção de uma iniciativa da história afins até uma validação constante produtiva, que é o zelador do Aurélio, com evoluções ali para validações de negócio.

  
  

### **00:25:54**

  

**Ana Lucia:** É, é esse ponta a ponta que o Haers precisa entregar, né? Hoje a gente ainda tá aqui nesse meio e a gente precisa chegar nesse ponto a ponto, na minha visão, esse ano ainda e aí o time de factor sozinho não vai conseguir. Então alguns times que estão com algumas dores, se conseguirem ir evoluindo coisas do seu lado alinhado com o time aqui da E Factory, a gente vai avançar muito mais rápido. Em resumo, acho que a gente pode levar em doses homeopáticas pro time, mas a verdade é, a gente vai adotar para todo mundo. A gente tem que pensar, obviamente na melhor forma de comunicação, mas me preocupa, a gente tá com muitos dedos, talvez aqui. E o outro ponto é como a gente coloca mais gente para contribuir pra gente chegar nesse ponto a ponta mais rápido, né? M. Yeah.

**Thiago Goncalves:** Bom, não vou ser repetitivo porque minha visão é é a mesma e eu já tinha até falado alguns tópicos com o Dani. É, para mim, eu concordo assim, acho que a gente não tem que deixar como opcional. Eh, mas a gente tem que ter cuidado com dois gargalos que são reais. Um é o gargalo de como o Hernes vai evoluir. Eh, eu até conversei com o Dani essa semana e a gente chegou na mesma conclusão de tipo, cara, o Hernes tem que ser quase um projeto open source interno, eh, com evolução, com um time e eh fazendo a curadoria,

  
  

### **00:27:22**

  

**Thiago Goncalves:** evoluindo o que é mais estratégico e afins, mais um pouco aberto. Acho que não aprofundamos essa discussão e o Dani pode ter uma visão até um pouco contrária. Eh, não tem nenhum problema, tá, Dani? Se tiver, a gente discute sobre isso. E tem um outro que é o tokens. Em algum momento o token do dev vai acabar. E o que que ele faz a partir disso? Porque parte desse IA ali que não tá desenvolvendo com com Harness também é a galera usando alguma outra forma de conseguir utilizar tokens e afins. Então acho que é um cenário, são os dois gargalos que eu acho que a gente tem que pensar. para mim, eu faria um parking lot aqui eh dessa discussão alinhada com o Dani. Talvez na semana que vem a gente puxar pra gente pensar em como a gente vai fazer essa comunicação e qual que vai ser a estratégia eh também desses pontos, olhando pros dois gargalos, tokens e olhando pro gargalo de escalabilidade para abarcar mais os escaes dentro do do Harness. Só para fechar mais um ponto importante na minha visão, que é maior integração também com as frentes de produto, porque o Hernes tem uma grande dependência de como as histórias, especificações são criadas.

  
  

### **00:28:37**

  

**Thiago Goncalves:** Então, se esse lado aí, Masuchi, ele tiver descasado, quando a gente obrigar, pode ser que as coisas não, não tá funcionando. E a fo, porque esses padrões que precisam estar bem acordados, eles não estão sendo oberecidos. Então tem que ser algo aqui também junto com um produto na minha visão.

**Eduardo Maçan:** É, e aí é um dos pontos que eu acho diferenças entre times que são customer face e times de plataforma que provavelmente a gente vai ter que atacar

**Marcos Masuchi:** Ah, não. Tô usando não. Posso falar rapidinho? Só só um segundinho. O muito rápido aí. Eu tô eu tô na ponta da Lu. Assim, eu tive exatamente o mesmo. Eu, eu acho que super empático, que ao ponto que você colocou, Zanão. Acho que tem que tomar cuidado mesmo com a forma, mas eu acho que tem que ser uma decisão assim. Então, eu tô mais na linha do que do que a Nalu colocou total. Eu tava aqui tentando achar um texto que eu li, não sei se foi algum mentor da Endvor que o Sérgio mandou, não me lembro agora, ou se foi um do do da Vert, alguma coisa que ele passou, aonde um CTO fala de um reforço positivo que ele fez.

  
  

### **00:29:35**

  

**Marcos Masuchi:** Ele fez um hack positivo pro time do Taiá. Então foi alguma coisa muito inteligente que agora eu vou tentar achar para encaminhar pra gente aqui para para acho que pra gente juntar nesse pacote que a gente quer colocar. E adiciona o ponto do embaixador também. Eu lembrei do lance dos embaixadores. E aí o ponto que eu ia colocar e aí talvez Daniel pra gente trazer nesse fórum aqui, que eu achei bem legal a iniciativa de criar essa criar essa conversa, as iniciativas que a gente tem feito para poder fazer com que 100% do time do produto use a skill,

**Aurelio Saraiva:** M.

**Marcos Masuchi:** a gente tem uma skill descrita da especificação que conecta no harness, que o que o próprio o o Sony montou quando foi montado o harness do CC. E aí 30% do time de produto faz isso. É que eu não sei se é só produta, eu acho que engenharia abre também spec e eu não sei se a engenharia tá usando skill, a gente precisa estudar isso, mas 30% hoje, então eu quero chegar a 80. E a gente tá, o ponto que o M colocou, a gente tá na squad de orquestration, a gente basicamente conseguiu montar um harness para pronte, quando é a construção de componente a partir do zero, usando design system novo.

  
  

### **00:30:39**

  

**Marcos Masuchi:** Agora a gente vai começar a testar em acquisition a migração de design system antigo pro novo. Então isso é um harness linha aqui dois que a gente precisa juntar aqui também nessa conversa toda, tá? que que em breve a gente vai chamar vocês para apresentar, pra gente rolotar pros times. E aí tem toda a discussão que a gente fez no offsite mais ampla, que é, cara, como é que a gente consegue construir um loop do início ao fim e de ação eh em planta e checa métrica, tá? Que essa é uma conversa, tá? A gente vai ter semana que vem na reunião de first

**Renato Zannon:** Pô, só comentando, acho que um ponto bem rápido, eh, talvez a, talvez ataque de forma lateral até o ponto do Thiago que tinha comentado a questão de tokens. Eh, eu acho que a gente tem que talvez fechar o escopo do Harmes, tá? Porque falar exatamente aqui que ele se propõe resolver versus ser, por exemplo, uma coleção de skills aleatórias que acho tem na internet, acho legal, vou colocar lá dentro. Eh, se a gente fecha esse escopo e coloca o que ele se propõe, acho que a gente reduz o potencial de fricção da galera falando não quero adotar. Eh, e acho que ajuda a direcionar também as contribuições, tá, para que seja algo que realmente evolua do com o objetivo do hardware muito específico e não só.

  
  

### **00:31:58**

  

**Renato Zannon:** Gente, olha que bacana que eu trouxe aqui. Porque acho que a tendência de ser muito aberta é a galera só realmente virar um contrib assim, uma uma miscelânia muito grande.

**Eduardo Maçan:** É o que eu ia falar vai um pouco na linha do do Zanon. Eu acho que assim, a gente tem, não dá para ser tudo open source, tipo, todo mundo mexendo em tudo, como eu tinha mencionado. Eu acho que assim, o time Factory tem que ser o curador do alto nível do harness, do tipo esses passos, essas skills. Eh, é assim que a gente faz o o processo desde a ideação até a entrega do código. Dentro de cada um desses passos, a gente tem que ver uma maneira de criar ali um uma margem para que cada time faça uma uma alteração local, mas sem ferir a estrutura do Harness, né? E e aí a gente vê aquilo que foi contribuído dentro dessa dessas realidades mais locais que tiver fazendo sentido aí a gente incorporar no harness de mais alto

**Thiago Goncalves:** M.

**Aurelio Saraiva:** Yeah.

**Eduardo Maçan:** nível como padrão para todo mundo. A gente vai ter que bolar alguma coisa meio assim pra gente equilibrar entre a curadoria que a gente precisa ter, a definição end to end, o que que é, o que que ele o que que ele é e o que que ele não é, como o Zanon falou, e a liberdade dos times explorarem a sua realidade local e contribuírem com alguma descoberta pro Harness oficial, sabe?

  
  

### **00:33:22**

  

**Eduardo Maçan:** Eh, e acho que a gente pode elaborar um pouquinho mais nesse nesse espaço.

**Daniel Gonçalves:** Com certeza. Eh, tô achando ótimo que a gente tá ali, tudo que vocês falaram tá tá alinhado aqui com a P. eh a gente definir, né, tipo, igual o Zanão comentou, o tratar o Harness como um produto, né, tipo a estratégia dele, né, tipo até onde ele vai, eh, que que seria expansivo ou não. O Maçan comentou, né, tipo, ah, o core do Harn é esse. Se um time quiser especializar em alguma coisa, ele pode fazer e eventualmente a gente elege aquela especialização para dentro do core ali também. Então, é, é bem nessa linha. Eh, a gente tem entendido que alguns realmente tem alguns cenários, algumas personas, tipo times customer facing, time de plataforma, tem umas diferenças mesmo, mas a principal delas é que normalmente o time de plataforma normalmente não tem uma pessoa ou uma esfera de produto ali guiando aquela plataforma. eh que aí acaba que as pessoas técnicas, os engenheiros, eles precisam também fazer discovery e fazer entendimento ali da do que que precisa ser feito. E isso já tá a nível de código, né? Então, eh umas eh uma evolução que a gente tá fazendo dentro do Harness é habilitar esse upstream, né, tipo de discovery, de prototipação, de validação ali de n coisas antes de fato de implementar uma solução final, eh, que a gente já vê que melhora para esse cenário de time de plataforma ali também.

  
  

### **00:34:54**

  

**Daniel Gonçalves:** Mas assim, aí entra na esfera de estratégia do Harit como um produto. Eu acho que talvez vale até a gente ter um forum mais dedicado sobre isso, mas então acho que eu estamos alinhados com a ideia de tornar essa novo modelo de trabalho obrigatório, né? Acho que a gente pode discutir o discurso igual o Thiago comentou, talvez semana que vem a gente eh troque uma ideia sobre isso lá no Imperson, mas eh acho que eu sou ótimo aqui dessa desse slide seria isso, né? Tipo estarmos todos comprados com essa ideia. Beleza? Eh, falando, a gente tá um pouquinho tempo, mas eu queria passar uma visão. Eh, tem até a ver com o que o Mauk comentou por último aí, que é como que a gente vê um ciclo de desenvolvimento de produto agêntico, né? Isso aqui, claro que dependendo do cenário tem uma ou outra caixinha mais, uma menos e afins. Mas se a gente olha imaginariamente num produto customer facing,

**Aurelio Saraiva:** Yeah.

**Daniel Gonçalves:** que Acho que é o mais prático, mais simples da gente olhar como que a gente veria eh o ciclo de desenvolvimento agêntico, né? Cada uma dessas caixinhas, né? Ela tem o seu microuniverso próprio ali com n cenários ali que elas podem ser

  
  

### **00:36:11**

  

**Aurelio Saraiva:** О.

**Daniel Gonçalves:** evoluídas. Mas idealmente, né, o que que a gente vê ali com o desenvolvimento de produtos ali, que eu acho que não compete somente a factory de software development, mas eu vejo que a gente deveria fomentar eh um ciclo como esse, né, que é a concepção de um de uma evolução de código, ele nasce de uma definição no KPI, vai no Discovery, faz uma prototipação de alto nível, chega na na criação do card ali, né, no requisito que que de fato precisa ser feito. Aí chega no development loop que é o aí o harness está aqui, né? Ele tá nessa caixa, ele interfere nos demais, mas ele tá dentro do develop. implementou, validou code review e afins, foi para um ambiente de preview ou ambiente de staging, eh validou ali a implementação, vai para momento de hyper care, né, para ver se a aplicação ali, aquele código, ele tá funcional em produção, teve que dar back, f rate, afins. E aí sim chega na etapa de delivery, que é aquele que o Mazuk e a Nal comentou também, né? Tipo, revisa ali, né? Tipo, se aquele aquela implementação gerou resultado esperado em cima do KPI ou não. Eh, até uma provocação do Ricardo também da gente retroalimentar esse ciclo de alguma forma automatizada, né?

  
  

### **00:37:33**

  

**Daniel Gonçalves:** Então, eh, isso é um caminho também que aí não é só da factory, acho que é cada produto tem sua estratégia, mas a gente fomentar e possibilitar esse tipo de interação. E o último deles também é um ponto que ainda a gente ainda não faz muito bem isso na Creditas, que é fazer experimentos abomados ou não, e a gente possibilitar isso também enquanto factory, enquanto companhia dentro do círculo de desenvolvimento agêntico aqui. esse tipo de de comportamento que a gente vê como relevante também.

**Marcos Masuchi:** Você tem mais slide aí, Daniel? Sen não deixa você falar, cara.

**Daniel Gonçalves:** Então, o outro slide que eu ia mostrar é onde estamos hoje. Eh, que o foco da factory hoje ele está no downstream. Eh, e o que eu queria trazer o solot aqui é o ciclo de desenvolvimento agente completo, ele não está pronto, né? Tipo, a gente tá, a gente entende que a gente implementou o Harness, ele ainda tá em evolução contínua, porque enquanto o produto existir, a gente vai sempre evoluir ele. a gente tá trabalhando em cima de uma revisão autônoma, do autofixo autônomo ali, até com o agente que o Aurel implementou, o zelador e afins, mas até o código chegar no ambiente produtivo, ainda Tem. um caminho a ser feito, né?

  
  

### **00:39:00**

  

**Daniel Gonçalves:** Tipo, a gente não tá com esse ciclo completo, pronto de implementação a gente. Eh, que aí o que eu queria trazer isso, né? Tipo, a gente tem o harness, tem a gente produz código con, mas dali paraa frente ainda tem um caminho até árdo pra gente conseguir implementar isso, né? Então, queria trazer um pouco dessa visão aqui.

**Marcos Masuchi:** Não, total, cara. Excelente. Eu acho que é é um é a é a conversa que a gente tá estimulando agora, né? Como é que a gente junta essas essas peças todas? Você pode voltar um, Daniel? Eu acho que era importante, cara, você conversar lá mais mais próximo da Carol e do Carol, Raul, o Renan também lá do do Renan e Ronaldo, para você começar a trazer nos materiais que você monta essa visão mais ampla e aí a gente começar a acompanhar em grupo aqui, tá? Mas o que que a gente tem tem feito de maneira fragmentada, definição de KPI e discovery, o Raul, ele tá montando um agente que ele chamou lá de X Loop, que tá lendo, dá o exemplo aqui, lendo data do Mix Panel para poder capturar eh sugestão de solução, tá? E para dar um exemplo, ele capturou lá uma, ele criou um PR que a gente viu que tinha um botão nosso que tava quebrado, que os clientes estavam clicando 90 vezes e não ia.

  
  

### **00:40:16**

  

**Marcos Masuchi:** E aí se esse agente capturou então então o primeiro primeiro quadradinho de KP definition e o segundo o Raul ele tá ele tá desenvolvendo lá, tá? A parte de protótipo a gente tá dentro do time de orchestration também tentando prototipar via gente já dentro do Figma usando cloud code. Então esse é um outro ponto que tá dentro da squad de orquestration. O definition of ready é essa essa busca que a gente tá agora para evoluir a especificação que eu falei que tá em 30% a gente precisa chegar a 100%. E quando você fala development loops, eu acho que tem tanto harness que você menciona aqui da factory, mas também tem o development loop do time de de orchestration, que tem mais relação com o o e componentes customer facing. Então isso também tá lá. E aí um ponto que a gente tem e aí você viu, né? Eu tô descrevendo aqui um negócio totalmente fragmentado que a gente precisa de alguma forma juntar e é isso que você tá, essa proposta que você tá fazendo aqui que que é excelente. E onde a gente tá mais defasado que aquela discussão que a gente teve no canal sobre os experimentos AB, aquele aquele super artigo lá que o Sérgio passou que eu achei fantástico, que a gente não tem hoje um ferramental de teste AB agêntico.

  
  

### **00:41:23**

  

**Marcos Masuchi:** E aí tem aquelas ferramentas statsig, Apple que a gente vai estudar e eventualmente fazer um APOC com eles. né? Como é que a gente, como é que a gente efetua esses testes, esses testes AB e no final como é que a gente fecha o loop? Que eu acho que a gente não a gente não tá, acho não, nós não estamos trabalhando nisso também ainda. Como é que a gente captura a métrica e fecha um loop e ele volta lá no início? Talvez o zelador esteja, né? Acho que é o mais próximo disso. Então a gente tem várias iniciativas já que cobrem essas caixinhas, mas fragmentadas e a gente precisa agora juntar e algumas delas nós não estamos cobrindo, que é, por exemplo, essa de teste AB. Yeah.

**Thiago Goncalves:** Oh. Oh. Não, deixa eu só trazer aqui com o Marcos rapidão, eh, porque ontem, Marcos, eu tava conversando com a Carol justamente sobre isso. As iniciativas estão bem fragmentadas e em produto tem várias pessoas tocando em várias outras coisas, né? Falei, Carol, quem que eu centralizo isso pra gente puxar mais para próximo aqui para sentar junto com o Dani e conseguir mapear, pensar de maneira mais conjunta nossas frentes.

  
  

### **00:42:22**

  

**Thiago Goncalves:** Acho que a gente tem um desafio mesmo para pensar nisso. Eh, aqui eu não sei se tem uma pessoa centralizando essas iniciativas em produto. No final tá meio que rodando várias em paralela, né,

**Marcos Masuchi:** Não é a Carol e o Raul,

**Thiago Goncalves:** Carol e Raul.

**Marcos Masuchi:** porque essa essa parte de criar esse esse aqui no final das contas a gente vai ter, na minha visão, nós vamos ter um harness único que ele captura a métrica datad, mix panel, repositório de código e ele vai trazer alguma uma algum tema para trabalharmos, que pode ser um tema mais próximo a um bug simples ou pode ser uma coisa mais complexa, que é estou sugerindo um produto novo, tá? Mas vamos simplificar aqui com o bug, que é o mais simples. Isso, na minha visão, vai ter que ser um harness único que parte dessa identificação e ele vai até o final, um PR que checa depois do deploy se a métrica funcionou e ele volta num loop, tá? Então isso isso para mim acho que tem que ser a nossa nossa visão aqui de chegada. Mas se você pegar a parte ali no início desse UX lloop que tá lendo métrica de cliente da prototipação e dessa parte mais vinculada a customer facing, isso tá muito concentrado na squad de orquestration, onde você tem a Carol e o Raul do lado de produto barra design.

  
  

### **00:43:29**

  

**Marcos Masuchi:** São eles quem estão tocando isso. E do lado de engenharia é o Renan e o Ronaldo. E o Maçã acompanha também aqui nas reuniões que a gente faz semanais. Então, Renan e Ronaldo são as pessoas de engenharia que estão olhando mais para essa para esse lado e do lado de produto a Carol e o Raul.

**Thiago Goncalves:** Tá, a gente precisa pensar numa proposta de unificar isso para trazer nesse planejamento

**Marcos Masuchi:** Perfeito.

**Thiago Goncalves:** mais

**Marcos Masuchi:** Eu acho que pedi pro Daniel procurar a Carol como que a gente unifica e aí como é que a gente migra, como é que a gente expande para fronteiras que a gente não tá olhando, como por exemplo os experimentos a Bo. Nós não estamos mesmo. Essa é uma frente que a gente precisa iniciar.

**Thiago Goncalves:** e experimento saber. Para mim, acho que tem até mais do que só testar algumas ferramentas, tem a evolução de infraestrutura para ser feito pra gente conseguir fazer isso de uma maneira,

**Marcos Masuchi:** Perfeito. Sim, sim.

**Thiago Goncalves:** não sei se os Anon ou a FA conseguem até falar um pouco mais sobre isso, mas na minha visão acho que tem coisas que a gente precisa evoluir em Foundation, digo, e afins, para conseguir fazer isso de uma maneira mais bem fundamentada.

  
  

### **00:44:28**

  

**Renato Zannon:** É, eu ia eu ia tocar nesse ponto até que eh esse loop acho que ele tem duas vertentes diferentes, né? A gente pode olhar para isso aqui como um loop de entrega. Então, por exemplo, ó, monitorar uma entrega depois que ela chega em produção para entender se a gente deveria fazer um RBEC, se tem algum bug fix, alguma coisa voltada, a qualidade da entrega que a gente terminou de soltar do ponto de vista de código. E uma coisa diferente de feedback mais longo é uma um feed é uma questão de produtos

**Aurelio Saraiva:** Yeah.

**Renato Zannon:** sobre melhorias que a gente deveria fazer com base no que tá chegando em produção agora. Eu acho que essa questão de teste AB entra mais nesse nesse segundo loop maior, tá? Porque não algo que você soltei o deploy agora, eu vou ficar olhando a métrica uma hora e tenho feedback sobre isso. Eh, é um negócio mais,

**Marcos Masuchi:** Sim.

**Renato Zannon:** né, é diferente. Eh, só que dentro desse aspecto aqui, algo que já até começou a conversar em foundation, tem tudo a ver com o tema de observabilidade, é essa qualidade da entrega do código agêntico, eh questões de delivery do tipo, eh, canary deployment aqui, eh, e como que a gente faz com que esse processo de entrega possa ter maior qualidade, principalmente pensando em talvez uma redução da ênfase no code review como de qualidade.

  
  

### **00:45:51**

  

**Renato Zannon:** Isso para parece mais próximo do que pensar em juntar isso tudo com uma questão de produto e evolução

**Daniel Gonçalves:** Так.

**Renato Zannon:** do produto e num ciclo maior.

**Marcos Masuchi:** Mas eu acho que são perspectivas diferentes, né, Zanão, rapidinho, Nalo, desculpa. Eu acho que você trouxe duas duas leituras, né? Uma leitura. Ah, eu preciso garantir que o código que entrou ele tá correto e aí eu tenho eu tenho tá correto com boa qualidade. Eu tenho estratégias ali de deploy como Canary, esse esse que você couer e tudo mais. Eh, e aí tem um outro lance que é o constru loop, que ele vai implantar uma uma ou três ou uma ou niciativas, né? Imagina um teste ABC. Ele vai implantar o teste ABC, movimentar um botão de lugar, por exemplo. Ele vai colocar em três lugares diferentes. E aí ele vai ficar checando constantemente se a métrica e qual delas que tá dando certo. Vamos supor que o A tá dando certo. Aí ele vai pô, tá legal? O A deu certo, eu vou fazer um deploy do A e vou seguir acompanhando.

**Ana Lucia:** Eu só ia trazer uma proposta aqui.

**Renato Zannon:** Concord Ah.

**Ana Lucia:** Se a gente quiser testar alguma coisa, a gente pode testar com o meu time ali de HRTEC na frente de cartão de benefícios que eles vão ter que entregar agora meio que correndo e tudo.

  
  

### **00:47:04**

  

**Ana Lucia:** Já falei um pouco com eles ali hoje mais cedo. Por exemplo, a parte do portal do RH, uma ferramenta que a gente precisa entregar pros RHs. Eh, já tem o sistem, né? Não tá no padrão novo lá que é o Lemon Pie. É Lemon Pie, né? O nome, eu nunca lembro.

**Marcos Masuchi:** Sì.

**Daniel Gonçalves:** M

**Marcos Masuchi:** M.

**Aurelio Saraiva:** Sì.

**Ana Lucia:** Lemon Pie. Mas eh é um padrão super de mercado já, né? De Mati e etc. E aí eu tava falando, gente, a gente tinha que pegar o que quer que a Carol de Design crie e não deveria levar mais de uma, duas semanas pra gente ter esse front pronto desenvolvido com o back end mocado. Tudo bem. Então eu acho que ali o time da Earttec, como vai criar muita coisa agora de novo do zero, é um bom time pra gente pegar essas coisas que tão meio, sabe, cada um fazendo de um jeito e tentar colocar numa linha deem. entre aspas produção mesmo ponta a ponta com IA, pelo menos de partes disso. E aí, Dani, a liderança ali é o Zaka. Talvez vale você puxar o Zaca e vocês irem alinhando semanalmente alguma coisa ali. Eu também vou fazendo p com o time, mas acho que é uma frente boa pra gente estressar um pouco com cenário real isso tudo que a gente tá falando.

  
  

### **00:48:21**

  

**Marcos Masuchi:** de acordo. Eu acho que excelente porque ali a gente consegue testar a parte de prototipação com IA porque uma Cher Y é mais simples, então imagino que a gente consiga total handoff 100% com IA para código e coloca o front em produção. O que eu acho que não dá para testar ali na lua ainda, eu imagino que não seja sua essa sua proposta, é esse loop do início ao fim,

**Ana Lucia:** Não é,

**Marcos Masuchi:** chegando a meta e voltando e e não é o que precisamos ali,

**Ana Lucia:** eu acho que é mais conectar o upstream com o código,

**Marcos Masuchi:** o Pronto.

**Ana Lucia:** acho, né? Na hora que a tentar fazer essa conexão pro código sair meio que, entre aspas, sozinho com alguém a ajustando o que for necessário, tá? do preview paraa frente ali, eu acho que tem um caminho ainda.

**Daniel Gonçalves:** Sim, que aí envolve também foundation, talvez observabilidade e tudo mais, mas beleza, galera. Eh,

**Fabricia Doria:** Até acho que faria sentido,

**Daniel Gonçalves:** primeiro eu queria saber se

**Fabricia Doria:** Dani. Acho até que faria sentido o Rafa participar dessa reunião também, tá?

**Daniel Gonçalves:** Pois é,

**Fabricia Doria:** Eu sinceramente senti falta aqui dele.

**Daniel Gonçalves:** eu vou passar a incluíe também. Sim. Eh, a gente já estourou o tempo.

  
  

### **00:49:29**

  

**Daniel Gonçalves:** Eu queria primeiro saber se fez sentido a agenda para vocês. Eh, eh, qualquer feedback também, tipo, ah, talvez a gente poderia abordar outros temas ou de uma forma diferente. E tudo bem a gente fazer isso mensalmente, a gente entender eles eh se a gente vai um pouco mais pra frente, um pouco mais para trás,

**Fabricia Doria:** Dani, eh, eu até conversei um pouco com com o Thiago sobre isso. Para mim fez muito sentido, porque eu acho que a gente teve momentos aqui onde muitas coisas aconteceram muito, muito rápido, né? E agora a gente vê várias frentes de trabalho, assim, acho que uma que eu sou um pouco disso, né? sendo tocadas, mas a gente precisa ter uma ligação disso, entender o que que impacta no outro, construir as coisas um pouco, ter um olhar mais holístico do todo, né? Eu sinto falta de conseguir enxergar algumas coisas aqui também. Então, acho que foi ótima agenda, tá? Só talvez a gente tenha que ver quem tal quem talvez fizesse sentido também estar aqui para poder contribuir, tá? Mas eu achei que foi muito boa.

**Daniel Gonçalves:** Uhum.

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** Beleza. Combinado. Vou puxar o o Zaca então na para ver se a gente consegue andar.

**Ana Lucia:** Já tô dando um toque nele aqui. Valeu, gente. Ciao. Ciao.

**Fabricia Doria:** Tchau, gente. Obrigada.

**Daniel Gonçalves:** Entendeu?

**Fabricia Doria:** M. Yeah.

  
  

### **A transcrição foi encerrada após 00:51:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 jun. 30, 2026

## **Plano Pressure Test**

convidado [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Plano Pressure Test](https://calendar.google.com/calendar/event?eid=NHBtZXBudXFpMXNia2hoa3U1cHE5cmdxbW8gcm9uYWxkby5kaWFzQGNyZWRpdGFzLmNvbS5icg) [Plano Pressure Test](https://docs.google.com/presentation/d/1U0i9Yr3UfxvXpu6iMm1as0JsBmtcDVty3pysJhADR9M/edit?usp=drivesdk)

Registros da reunião [Transcrição](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?usp=drive_web&tab=t.pqz3b6a3kkdi) 

  
  

### **Resumo**

A equipe definiu a arquitetura de testes do orquestrador via Python com isolamento de produtos fictícios.  
  
**Arquitetura e Ferramentas**  
Python foi selecionado para o desenvolvimento devido à robustez, enquanto a biblioteca Hypothesis validará cenários automaticamente. A estratégia de isolamento utiliza produtos fictícios para evitar efeitos colaterais em produção.  
  
**Escopo de Testes**  
Os testes focarão na robustez do orquestrador frente a cenários adversos na formalização. A equipe mapeou 115 cenários de refluxo para integrar ao plano estrutural.  
  
**Roadmap e Priorização**  
O fluxo linear está em revisão, com refluxos de decisões assistidas sendo priorizados para a sequência. A priorização entre edições de dados e débitos permanece pendente de definição.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Apresentar estrutura: Expor a arquitetura proposta e o roadmap para o colaborador Malvar.
  - \[Ronaldo Dias\] Atualizar sobre teste: Informar Eduardo Maçan sobre o progresso do teste unificado de quinta-feira.
  - \[Ronaldo Dias\] Desabilitar gestos: Configurar o sistema operacional para desativar o reconhecimento de gestos nas mãos.
  - \[Eduardo Maçan\] Inserir slide: Adicionar o slide resumo dos casos de refluxo mapeados na apresentação principal.
  - \[Eduardo Maçan\] Atualizar planilha: Incluir informacoes detalhadas sobre os refluxos de credito na planilha de mapeamento.

  
  

### **Detalhes**

  - **Workflow de Utilização de Inteligência Artificial**: Ronaldo Dias e Eduardo Maçan discutiram dificuldades técnicas ao processar arquivos de vídeo diretamente no Google para criação de apresentações. Ambos compartilharam que a melhor prática encontrada consiste em quebrar as tarefas em partes menores, como gerar um slide por vez, mantendo um controle incremental sobre o contexto fornecido, em vez de solicitar gerações complexas de uma única vez.
  - **Definição do Pressure Test**: O objetivo do "Pressure Test" é estabelecer uma estrutura de testes focada em validar a capacidade do orquestrador de lidar com diferentes cenários sem disparar componentes reais. Foi definido que o teste utiliza um produto fictício exclusivo para garantir isolamento total, evitando qualquer automação ou efeito colateral externo, como disparos de tarefas para o time de formalização ou crédito ([00:02:57](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.pzcrg270e4ux)).
  - **Escolha da Linguagem de Programação**: Foi debatida a preferência pela linguagem Python, escolhida devido à sua organização de código e bibliotecas disponíveis. Eduardo Maçan e Ronaldo Dias discutiram que, embora Java possua vantagens para cálculos financeiros e o Go seja superior em performance bruta, o Python atende melhor à necessidade atual de robustez e desenvolvimento, evitando o custo excessivo que o Go poderia trazer neste estágio ([00:04:13](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.jwjxwavux11m)).
  - **Objetivo dos Testes e Robustez**: Ficou estabelecido que o foco do "Pressure Test" é a robustez e a resposta do orquestrador em cenários adversos, e não testes de carga ou capacidade de volume de transações por segundo. O sistema foi desenhado como uma "caixa preta" para garantir que o orquestrador tome a decisão adequada diante de retornos negativos de componentes em diferentes ordens ([00:07:33](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.9xcf6pcpk0bi)).
  - **Abordagem Técnica com a Biblioteca Hypothesis**: A arquitetura de testes utiliza a biblioteca 'Hypothesis', escolhida por permitir testes baseados em propriedades. Ela possibilita definir intervalos de entrada de dados, dos quais a ferramenta gera automaticamente diversos cenários e valida a saída, o que foi considerado a solução mais eficiente para o desafio proposto ([00:09:44](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.ry1vtj3nzel7)).
  - **Isolamento com o Produto Dummy (DAM)**: Para garantir que os testes ocorram sem afetar sistemas de produção ou staging, foi criado um produto fictício denominado 'DAM'. Isso permite que a equipe execute os testes localmente via Docker, simulando a movimentação da aplicação sem disparar eventos em outros serviços da Creditas ([00:12:22](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.b1zmr0x8m6fr)).
  - **Roadmap de Desenvolvimento**: O desenvolvimento foi dividido em fases graduais: uma primeira etapa estrutural focada no fluxo linear, que já está em fase de revisão de código; uma segunda etapa focada em refluxos derivados de decisões assistidas, que já possui refinamento; e uma terceira etapa para refluxos por modificação de dados, que ainda será planejada ([00:14:54](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.qgd3wbwv383e)).
  - **Documentação de Casos de Teste**: Foi reportada a identificação de 115 cenários de refluxo, mapeados por equipes de operação. Eduardo Maçan e Ronaldo Dias acordaram em integrar um slide resumo desses casos na apresentação oficial, linkando a planilha detalhada para consulta ([00:18:25](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.w90vjecg3agv)).
  - **Complexidade do Fluxo Atual**: Ronaldo Dias apresentou o fluxo atual, caracterizado como linear, mas que contém alta complexidade devido a múltiplos pontos de paralelismo e regras rígidas de precedência. A estrutura base do "Pressure Test" foi desenvolvida para suportar essa complexidade, e o código correspondente já está em processo de revisão ([00:20:52](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.3kz7jdpjg735)).
  - **Refluxos de Decisões Assistidas**: Detalhou-se que os refluxos baseados em decisões assistidas, como falhas em vistorias, exigem que o orquestrador saiba reagir adequadamente, podendo envolver ações do cliente ou de áreas internas. Este item já está refinado e a equipe deve priorizá-lo assim que as tarefas atuais forem concluídas ([00:22:51](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.f3h6hphawn3o)).
  - **Refluxos por Modificação de Dados**: Existe uma discussão pendente sobre a priorização entre tratar edições de dados no meio da esteira ou lidar com débitos. Devido à incerteza sobre o que priorizar primeiro para liberar para o público, esta etapa permanece com previsão TBD (a definir) dentro do trimestre ([00:23:57](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.ysq8g6uqh5ei)).
  - **Gestão de Acesso a Documentos**: Durante a reunião, foram resolvidos problemas técnicos de permissão de acesso aos arquivos de mapeamento de refluxos. Ficou definido que o documento será incluído no apêndice da apresentação para garantir visibilidade dos cenários mapeados ([00:28:16](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.icvzjzpmtnc)) ([00:30:58](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.ie0inpn3zf5x)).
  - **Escopo de Formalização**: Ronaldo Dias e Eduardo Maçan confirmaram que o foco inicial dos testes é a etapa de formalização. O mapeamento de refluxos para crédito também existe, mas o foco imediato permanece na formalização por ser a área onde os testes estão concentrados ([00:32:45](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.khm36h6lblk5)).
  - **Planejamento de Testes e Recrutamento**: Ronaldo Dias pretende apresentar a estrutura e o roadmap para Malvar, com o objetivo de trazê-lo para o time. Quanto à execução, a equipe decidiu adiar o teste da esteira unificada para quinta-feira, visando garantir a estabilidade do ambiente antes da execução oficial ([00:36:16](https://docs.google.com/document/d/10lFAcEEvqGMKmC0TdQYeNitblE1XBM9LDuZUuMdbf-I/edit?ouid=108913238464406425154#heading=h.w4op67h5wda7)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KMBy0dv3Q7oDSRgEXvRBDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 30, 2026

## **Plano Pressure Test - Transcrição**

### **00:00:01**

  

**Eduardo Maçan:** 17 minutos de atraso começamos a nossa reunião.

**Ronaldo Dias:** Deixa eu boa. Deixa eu aproveitar até tirar uma dúvida. Maçã, você que já usou mais o cowork aí. Eh, eu usei o cork para tentar fazer essa apresentação. Eu tentei subir o vídeo da gravação do papo com o Marcelinho. Eu falei: "Pô, tá, foi uma conversa bem rica". Foi onde a gente pegou bastante contexto, eh, só querendo não ver arquivo MP4. Eu fiz o download para subir, né? Eu falei: "Putz, vamos ver se eu consigo de algum outro jeito aqui subir o vídeo". Ele não conseguiu ver o vídeo, eu tive que subir a transcrição. Você já converteu, já fez alguma coisa ou só usou, sempre usou transcrição mesmo para para

**Eduardo Maçan:** Ainda não tive esse ainda não tive esse caso,

**Ronaldo Dias:** fazer

**Eduardo Maçan:** mas eu acho que o transcrever o vídeo de repente no Gemini,

**Ronaldo Dias:** primeiro,

**Eduardo Maçan:** no próprio Google e depois passar o contexto da da transcrição,

**Ronaldo Dias:** né?

**Eduardo Maçan:** eu acho que é suficiente. O uma a experiência que eu tive,

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** que eu posso compartilhar é que assim, se você pedir para ele fazer qualquer coisa no Google Drive, vai ser um parto.

  
  

### **00:00:56**

  

**Ronaldo Dias:** É por isso que eu fiz

**Eduardo Maçan:** Então eu faço download,

**Ronaldo Dias:** download.

**Eduardo Maçan:** eh, eu gero, às vezes eu peço para ele assim, eh, um slide por vez, eu preciso de um slide que sintetize isso, ele faz e deixa um pptxinho ali. Daí eu dou import slide no drive, eh, ou edito com ele, aquele slide até ficar bom, depois importa,

**Ronaldo Dias:** Aham.

**Eduardo Maçan:** porque é o o workflow que mais funcionou para mim. às vezes falar para ele fazer assim, gera uma apresentação sobre tal tema, ele gera umas coisas, eu acho, meio viajadas às

**Ronaldo Dias:** É, foi foi um pouco da experiência que eu tive.

**Eduardo Maçan:** vezes.

**Ronaldo Dias:** Eu aproveitei alguns elementos, mas no geral ele viajou

**Eduardo Maçan:** Eu acho que a experiência é muito parecida com um programar. Eh,

**Ronaldo Dias:** bastante.

**Eduardo Maçan:** o você até pode falar para ele, dá uma tarefa de alto nível, ele vai e resolve. Mas o a minha experiência é que o resultado é muito melhor se você quebra bem em tarefas e vai avaliando e e e fazendo o coaching tarefa a tarefas ali, sabe?

**Ronaldo Dias:** É,

**Eduardo Maçan:** Slide a slide foi a melhor maneira que que eu achei até

**Ronaldo Dias:** eu tentei passar para ele,

  
  

### **00:01:57**

  

**Eduardo Maçan:** agora.

**Ronaldo Dias:** eu passei os arquivos todos, passei meio que o quebra de temas que eu achei que seria relevante e pedi para ele perguntar para mim o que mais ele precisasse de contexto, né? Tentei explicar um pouco para quem era apresentação e tudo mais, mas mesmo assim não ficou legal. Preciso praticar mais aqui. Mas agora com o work já dá para fazer as brincadeiras que antes com o code eu não conseguia. Já facilitou a vida.

**Eduardo Maçan:** Beleza.

**Ronaldo Dias:** Mas boa, vamos lá. Deixa eu só passar aqui o conteúdo. Então, que que eu pensei aqui, maçã? Eh, primeiro uma definição até para deixar claro. Pá, eu preciso desligar esse negócio do dos gestos. Família italiana, a gente fala com a mão. Tem hora que sai cada coisa aí que é uma loucura.

**Eduardo Maçan:** Ainda bem que não italianos,

**Ronaldo Dias:** Mas é,

**Eduardo Maçan:** né? Tipo a esse talvez até tenha a mãozinha de

**Ronaldo Dias:** mam minha. É,

**Eduardo Maçan:** coxim

**Ronaldo Dias:** mas eu fico assim, ó. Tem hora, tem uma hora que são show de fogos aqui. Já aconteceu uma vez aí. Eu não sei como é que eu fiz, eu só tava me gesticulando.

  
  

### **00:02:57**

  

**Eduardo Maçan:** no

**Ronaldo Dias:** É, agora tem essas coisas.

**Eduardo Maçan:** Mac.

**Ronaldo Dias:** Preciso desabilitar isso aí, preciso encontrar como que desabilito. Mas que que eu pensei, né? Uma definição deixar claro, tipo, o que que a gente entende que deveria ser e o que não deveria ser. Esse eh pressury test, tá? Uma visão mais high level da arquitetura, bem simples mesmo, tá? Acho que não não é muito inventar roda aqui, explicar um pouco do que a gente tá usando, um pouco da das etapas e como que a gente pensou em dividir essa frente de trabalho, tá? E aí depois um detalhamento do que seria cada frente, tá? Foi um pouco da linha que eu pensei. Então, pensando no na definição, né, o que é o a nosso atendimento aqui do pressury test, né, é uma estrutura com de testes com foco em validar a capacidade do orquestrador de atender diferentes cenários, né? Para isso ele utiliza um produto fictício, né, criado exclusivamente para esse teste e ele permite eh enviar eventos e criar entidades pra gente analisar sem disparar nenhum componente real, nenhuma ação, eh, visual ali pro do da esteira, tá? Eh, e aí tem alguns highlights principais, né? Então, isolamento total, esse foi um cuidado que a gente teve aqui na construção, né?

  
  

### **00:04:13**

  

**Ronaldo Dias:** Então, automações, side effects externos, eles não são disparados eh durante esse teste. Por isso que a gente criou um produto exclusivo e e até um workflow exclusivo para garantir esse isolamento, tá? Eh, workflow replicado, né? Eh, o fluxo do orquestrador ele é validado por meio da manipulação da Low Application, eh, usando uma aplicação em Python para isso, tá? Aí no próximo slide a gente explica o porque que escolhemos Python aqui, tá

**Eduardo Maçan:** Tá. E eu gosto da escolha.

**Ronaldo Dias:** boa?

**Eduardo Maçan:** Para mim não precisa justificar. Acho que primeira pergunta que eu fiz pro Aurélio quando eu entrei. Falei: "Por que a gente não faz tudo em Python?" Eu fale, eu souonista também, mas a gente chegou no passado a ter problemas ali com bibliotecas,

**Ronaldo Dias:** e

**Eduardo Maçan:** coisas de financeiras, né, arredondamentos e

**Ronaldo Dias:** tem umas facilidades do ecossistema Java para lidar com aspecto financeiro,

**Eduardo Maçan:** eh a tipagem forte fez diferença.

**Ronaldo Dias:** né?

**Eduardo Maçan:** Então, eh convergiram para Python, para Python,

**Ronaldo Dias:** Cóp.

**Eduardo Maçan:** para Cotlin já.

**Ronaldo Dias:** É, eu eu pessoalmente eu eu não sou muito versado, já fiz coisinhas muito simples, na faculdade sempre tem, né?

  
  

### **00:05:22**

  

**Ronaldo Dias:** Eh, e já precisei da manutenção em API, mas criado zero mesmo, algo mais robusto, nunca fez. Mas eu acho que é uma linguagem que ela elas ela é elegante, né? Ela força uma uma organização de código bacana só pela pelo pelo lint mesmo, né? Só pela quebra ali, porque a gente vê entrevista de vez em quando, o pessoal que não fazentação direito no piton não tem conversa, né?

**Eduardo Maçan:** Se você não fizer não funciona.

**Ronaldo Dias:** Non funziona.

**Eduardo Maçan:** Eu acho até eh se eu se eu fosse criar uma empresa do zero hoje, eu faria em Python, assim, exceto se esbarrassem alguma alguma limitação,

**Ronaldo Dias:** Ja.

**Eduardo Maçan:** tipo essa que a gente tava falando, ah, ele tem todo um framework financeiro que é melhor atendido por Java. OK. Mas se fosse para pensar em termos de aplicação, eu faria para qualquer coisa que não precisa escalar, eu usaria Python. alguma coisa que precisa escalar muito rápido e etc, eu consideraria gol, mas eu deeng

**Ronaldo Dias:** É gol. Eh,

**Eduardo Maçan:** não.

**Ronaldo Dias:** mas gol tem o eu programava em Gol antes de entrar na Creditas, né?

**Eduardo Maçan:** Ah,

**Ronaldo Dias:** É. Eh,

**Eduardo Maçan:** é?

  
  

### **00:06:32**

  

**Ronaldo Dias:** o Gol tem muita performance, muito bom, muito bom para performance, mas é o ponto que você colocou. Eu acho que ele vira um tiro de canhão, ele traz um overhead de desenvolvimento que você não tem nas outras, em algumas outras linguagens, que às vezes quando você não precisa da robustez toda que ele traz de velocidade, ele fica muito custoso para um cenário que você não tenha esse ganho todo. Então,

**Eduardo Maçan:** tratamento de mais reclama,

**Ronaldo Dias:** é,

**Eduardo Maçan:** né, que que você precisa tratar erro de tudo, né,

**Ronaldo Dias:** nossa, é, primeiro não tem trquete, né? Você tem que ficar verificando o erro. Então, esse é o lado que fica um pouco feio da linguagem, eu acho.

**Eduardo Maçan:** Mas agora se o o agente gerar para você essa parte

**Ronaldo Dias:** Mas ela é,

**Eduardo Maçan:** chata,

**Ronaldo Dias:** então,

**Eduardo Maçan:** é uma coisa que eu até t preciso arranjar um tempo aqui, um dia para brincar de novo com isso, mas vamos voltar aqui.

**Ronaldo Dias:** bora, bora,

**Eduardo Maçan:** Eh, vai me fez diverg

**Ronaldo Dias:** vamos voltar. Testes exploratórios, né? Então, a gente vai olhar além do caminho feliz, né? Então, vai ver execução em paralelo, vai ver concorrência, vai ver cenários adversos, tá?

  
  

### **00:07:33**

  

**Ronaldo Dias:** Então, independência do orquestrador, então a Infred Test foi desenvolvida com uma caixa preta, ela é ela é ela é isolada ali, né? E ela não interfere na implementação do orquestrador. Ela usa o orquestrador, mas ela não tá, apesar de estar versionado junto ali como uma ferramenta dentro do do projeto, ela não interfere diretamente no código do orquestrador, tá? Ela gera um relatório automático ali no final da execução em HTML, né, pra gente poder ver o que aconteceu. E aqui um ponto importante, tá? A gente tá com foco em robustez, não em carga. A gente chamou de robustez aqui. Eh, a ideia não é é validar a modelagem,

**Eduardo Maçan:** Perfeito.

**Ronaldo Dias:** concorrência, não a infraestrutura, a capacidade de da gente de atender volume,

**Eduardo Maçan:** Vê se entendi muito bem, porque assim,

**Ronaldo Dias:** tá?

**Eduardo Maçan:** é a é o que eu acho que que a gente precisa dizer lá. a gente a gente vai validar todos os cenários de falha de de falha no sentido de eh retorno negativo dos componentes em diferentes ordens para garantir que o orquestrador tome uma decisão adequada para aquele cenário.

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** É isso que a gente tá desenhando,

**Ronaldo Dias:** Exatamente.

  
  

### **00:08:40**

  

**Eduardo Maçan:** né?

**Ronaldo Dias:** E aí, só para isolar, como isso aqui tem característica de a gerar um monte de cenários, a ideia não é testar carga. Eh, o foco é muito mais se o orquestrador responde nesses cenários adversos da forma esperada,

**Eduardo Maçan:** Até a ideia não é ter um volume por,

**Ronaldo Dias:** tá?

**Eduardo Maçan:** sei lá, por de testar cenário,

**Ronaldo Dias:** Transações por segundo, não é

**Eduardo Maçan:** de um monte de cenários válidos batendo no orquestrador para ver se ele,

**Ronaldo Dias:** isso?

**Eduardo Maçan:** mas a gente tem um monte de cenários ao contrário, inválidos e e ter certeza que as regras que o orquestrador estão implementando são adequados para cada um desses daqueles cenários.

**Ronaldo Dias:** Exato. Exatamente. Tá.

**Eduardo Maçan:** Да.

**Ronaldo Dias:** Aí aqui um pouco da arquitetura. Trouxe uma visão bem simplista, tá? É uma uma visão mais high level, talvez até para dar uma melhorada nesse slide aqui, mas eh então a gente tem o o pressury test, tá? Eh a gente tá construindo ele eh numa é um um módulozinho ali dentro do orquestrador mesmo, tá? Eh versionado junto ali. Ele tá em Python e a gente fez a escolha de uma biblioteca chamado Hypóteses, tá?

  
  

### **00:09:44**

  

**Ronaldo Dias:** Eh, ela é uma biblioteca de testes baseada em propriedades que tem uma característica bem interessante de permitir que a gente eh forneça um intervalo de entrada, né, de de dados de entrada. Eh, e ela consegue aleatorizar dentro desse range. Eu não preciso desenhar todos os testes, eu mando os limites que eu quero ali de entrada e ele aleatuiza testes e cenários dentro desse intervalo e ele valida a saída no final, tá? Então, pro escopo que a gente queria, eh, foi a solução mais interessante que a gente encontrou e até por isso que motivou um pouco a escolha do Python, porque a gente encontrou essa solução que parecia atender muito bem com o desafio que a gente tinha, tá? Então, vou te

**Eduardo Maçan:** Então aí a gente tá em Não é só não é só a

**Ronaldo Dias:** falar.

**Eduardo Maçan:** gente simular, sei lá, o a a nossa, tô com verificação na cabeça. A vistoria falhou. Não é só isso. A vistoria retornou negativo. É, a gente se a gente testar com diferentes valores, sei lá, se a pessoa disse que tinha x de a gente bota um range de de renda e ele vai gerar cenários aleatórios com diferentes ranges de renda dentro

**Ronaldo Dias:** Eh, daria para fazer isso, mas não é não não é esse o foco que a gente tá, tá?

  
  

### **00:11:11**

  

**Ronaldo Dias:** Eh, é muito mais entende o cenário do tipo, se eu tiver sucesso nesses steps e falha nesses, vai, vamos dizer que eu tive sucesso no Ben e no crédito, mas eu tive um fluxo de greyzone em documentoscopia. Qual que é o resultado esperado? Se eu tive sucesso em todos, qual que é o resultado esperado? Se eu tive falha em todos, qual que é o resultado esperado? E aí ele consegue manipular todas essas entradas. ele ele trabalha na nossa construção manipulando os steps da L application, tá? Então ele fala diretamente com a Low Application. Por de trás o orquestrador ele interpreta, né, essas essas mudanças do L application, usa o temporal ali também para orquestrar a coisa, né? E aí o pratory test ele basicamente tá conversando com a LAP porque ele manipula as entradas e afere a saída para ver se ficou de acordo com o que ele esperava, tá?

**Eduardo Maçan:** Entendi.

**Ronaldo Dias:** E aí ele tem essa capacidade de manipular, dado o intervalo ali de condições, né, uma rei de steps, digamos assim, ele vai ali autorizando o cenário de que um passou, um contra um passou, ele vai gerando exponencialmente ali cenários,

**Eduardo Maçan:** E aí você fala em algum ponto ali,

**Ronaldo Dias:** tá?

**Eduardo Maçan:** você colocou alguma coisa sobre o o Dam,

  
  

### **00:12:22**

  

**Ronaldo Dias:** Eh, especificamente, não, tá?

**Eduardo Maçan:** tá?

**Ronaldo Dias:** Esse até o ponto eu citei de certa forma aqui, né, que a gente criou um produto específico, né,

**Eduardo Maçan:** Então,

**Ronaldo Dias:** com

**Eduardo Maçan:** e aí nesse nesse caso, eh,

**Ronaldo Dias:** isolamento.

**Eduardo Maçan:** a gente consegue carregar as regras de um, a gente diz, use o produto Dame e as regras do orquestrador elas estão disponíveis também independente do

**Ronaldo Dias:** Para, é, para esse produto dame,

**Eduardo Maçan:** produto.

**Ronaldo Dias:** as regras são essas, né? E aí ele manipula ali as entradas e saídas esperadas, tá?

**Eduardo Maçan:** E da mesma maneira como ele manipularia se o produto fosse

**Ronaldo Dias:** Auto equity.

**Eduardo Maçan:** autoect.

**Ronaldo Dias:** É, hoje o nosso DAM ele é uma uma imagem de autoecity,

**Eduardo Maçan:** Só que aí o que acontece?

**Ronaldo Dias:** né?

**Eduardo Maçan:** A gente economiza, como é que a gente isola? Porque eu lembro que a ideia de teu dame era para não bater em stage, em

**Ronaldo Dias:** É, não,

**Eduardo Maçan:** prodine

**Ronaldo Dias:** nenhum não tem nenhum acionamento externo, né?

**Eduardo Maçan:** é o é o próprio produto.

**Ronaldo Dias:** é o produto produto. Então, por exemplo, eh quem houve alguma movimentação de de low application ali, o orquestrador, isso tá associado diretamente a um produto, né?

  
  

### **00:13:34**

  

**Ronaldo Dias:** Eh, então, se eu crio um produto novo, no caso do DAM, eh, eu vou ter todas as ações acontecendo, o orquestrador criando ali, eh, próximos steps e tarefas e coisas que deveriam acontecer quando alguma coisa muda, mas eu não tenho nenhuma outra aplicação ouvindo isso, porque é um produto que não existe na Acreditas, então ele não tem, você não tem sistemas sendo trigados fora dessa, do quarteto aqui, tá? acaba ficando isolado dentro desse fluxo. Não dá para limitar mais do que isso, porque senão a gente não tá testando, né? Se eu tiro o orquestrador e o temporal da jogada, eu não tô testando efetivamente,

**Eduardo Maçan:** Não, não, não. Perfeito.

**Ronaldo Dias:** né?

**Eduardo Maçan:** Mas é é só para entender a necessidade do Dame e se ele ele é o que vai fazer com que a gente não precise que que a gente consiga rodar esse teste localmente sem bater em serviços externos

**Ronaldo Dias:** É, é tanto que dá para rodar tudo, você roda em Docker, né,

**Eduardo Maçan:** e

**Ronaldo Dias:** local essa solução aqui, e ele aciona algumas coisas em stage, tá? Eh, só que como tem esse produto específico nosso, então sei lá, B2B não vai reagir a isso, motores não vai ter nada, não vai ter nenhum trust não vai responder, não vai ter essas outras coisas que aconteceriam, né, eh, de execução,

  
  

### **00:14:54**

  

**Eduardo Maçan:** ele ainda continua algumas coisas em stagem, mas ninguém vai reagir a essas ações porque ninguém tá ouvindo produto

**Ronaldo Dias:** ninguém vai reagir a essas ações. Exato. Tá? Eh,

**Eduardo Maçan:** beleza?

**Ronaldo Dias:** e aí etapas de desenvolvimento, tá? a gente dividiu aqui em quatro fases, permitindo que a gente avançasse ali de forma mais gradativa, né, na na solução, tá? Eh, uma primeira é mais estrutural, então a gente definir arquitetura, criar workflow, criar esse produto DAM, estruturar as coisas para poder rodar com essa camada de isolamento, tá? Isso já tá feito. Então, o Marcelinho já deixou pronto, tá? Eh, na sequência o Marcelinho já deixou eh da cara do Goa, já tá em code review, tá? Essa parte eh que é o teste do fluxo atual, tá? Eh, hoje a gente tem um fluxo linear, mas que ele tem paralelismos, ele tem precedências, controle de do que pode rodar antes do que. Então,

**Eduardo Maçan:** Ага.

**Ronaldo Dias:** tem alguns controles ali que são complexos também, né? Então, e esse primeiro teste o Marcelinho já deixou na cara do gol, tá? já para pra gente subir e testar, né? Já, na verdade, tá testando, né?

  
  

### **00:16:03**

  

**Ronaldo Dias:** A gente só tá ali no no review. O time acho que só não avançou tanto porque a gente tá bem focado, entrega do fim do quarter, tá? Eh, e na sequência a gente tem os refluxos. Os refluxos a gente classificou em dois tipos, tá? Eu tenho refluxos que são derivados de decisões assistidas. Então,

**Eduardo Maçan:** Pô, eh, eh, é aquilo que eu tava falando,

**Ronaldo Dias:** eh,

**Eduardo Maçan:** né? Chegou lá uma decisão assistida para vistoria, aí a resposta foi negativa, isso não vale.

**Ronaldo Dias:** você precisam repetir essa essa vistoria. Por exemplo,

**Eduardo Maçan:** Угу.

**Ronaldo Dias:** esse é o refluxo que entra aqui, tá? Eh, esse aqui já tá refinado, tá? Porque o que o que que precisa acontecer? O orquestrador precisa estar implementado esse refluxo, ainda que não tenha nenhum componente de fato pronto para reagir a isso, mas pelo menos o orquestrador tem que tá lá. funcionando, tá? Então, já tá refinado, o time já deve, assim que liberar aqui das tarefas atuais, já deve puxar para fazer, tá? Eh, e aí na sequência a gente já tem um pouco da bastante da base da estrutura. Eu acho que para testar seria mais ajustar a configuração ali do do da ferramenta ali no pressure retest para validar esses cenários todos,

  
  

### **00:17:14**

  

**Eduardo Maçan:** Ja.

**Ronaldo Dias:** né? Gerar cenários ali e aferir o resultado, tá? Eh, então esse a gente já tá mais na cara do gol. O próximo tipo de refluxo, ele é um que a gente ainda não refinou, tá? Mas ele é quando a gente tem alguma modificação de dado. Então, imagina que eu tô no meio da esteira e do nada o cliente ou a nossa operação foi lá e trocou a garantia. Eu preciso rodar uma série de coisas por conta disso, coisas que eu já tinha rodado antes. Eh, ou sei lá, refluxo porque alguém enviou um novo documento de renda. Eu já tinha validado renda, alguém subiu um documento novo, uma renda adicional. Eh, o oador precisa saber reagir a isso, tá? Então, a gente isolou em dois. Então, esse aqui é um próximo passo que a gente saber quais dados, né, a gente precisa mapear bem ainda, né? Quais dados que a gente pode modificar e quais dados a gente e o reflexo dessa mudança gera no fluxo como um todo, tá? Então, esse a gente ainda tem que eh refinar como vai implementar,

**Eduardo Maçan:** F. E você acha que assim,

**Ronaldo Dias:** tá?

**Eduardo Maçan:** uma coisa que o que o Ricardo vai querer ver, que ele já tava cobrando, seriam os casos de teste que a gente vai cobrir?

  
  

### **00:18:25**

  

**Eduardo Maçan:** A gente já tem uma lista desses desses casos ali, alguma coisa que a gente pudesse

**Ronaldo Dias:** pro decisões assistidas.

**Eduardo Maçan:** colocar.

**Ronaldo Dias:** É uma planilha gigante, dá para talvez linkar para ela ou trazer alguns exemplos, tá? Eh, pro alteração de dados ainda não, tá? Esse aqui a gente tem que estruturar mais.

**Eduardo Maçan:** coloca uma uma ideia de quando que a gente vai tá apto a olhar para isso. E e aí eu acho que o a planilha foi uma que você compartilhou comigo que

**Ronaldo Dias:** Não lembro,

**Eduardo Maçan:** era uma peada pela ou foi a Tati,

**Ronaldo Dias:** eu preciso ver.

**Eduardo Maçan:** não lembro que era uma

**Ronaldo Dias:** Pode ser a Tati, pode ser a Tati, porque ela que tava levantando esse controle qual com qual a operação?

**Eduardo Maçan:** piada

**Ronaldo Dias:** Então, dado cada pendência possível, que que eu preciso fazer? Ela, ela e o Gui levantaram com a operação ali os esses possíveis refluxos. É balista bem grande.

**Eduardo Maçan:** seria isso. aqui. Deixa eu compartilhar com você

**Ronaldo Dias:** Á, deixa eu voltar para cá.

**Eduardo Maçan:** rapidinho.

**Ronaldo Dias:** Motivo parecer de risco. Eu acho que pode ser essa sim.

  
  

### **00:19:43**

  

**Eduardo Maçan:** Quem tá na?

**Ronaldo Dias:** Maçã

**Eduardo Maçan:** Deixa eu ver qual que é. que aqui quem quem tá nela? Júlia Santos e

**Ronaldo Dias:** Santos é da operação e a Érica que é designer. Só vai um pouquinho pro lado só para eu ver se é esse aí mesmo,

**Eduardo Maçan:** aí,

**Ronaldo Dias:** para ver se tem o que que deveria acontecer, porque a gente tava mapeando. Ah, ó, tem, ó, refazer tarefa. Tem aí. Acho que é isso mesmo.

**Eduardo Maçan:** a gente tem uns 115 cenários aqui. Então, eu gerei uma eu gerei um slide

**Ronaldo Dias:** Isso.

**Eduardo Maçan:** com o o Cloud a partir dessa dessa Achei que ele girou. OK. Eh, vou colocar ele, incluir ele como slide resumo dos casos e linkar então essa

**Ronaldo Dias:** Boa, boa. Então, na sequência, moção,

**Eduardo Maçan:** Да.

**Ronaldo Dias:** o que eu coloquei aqui, tá? eh um detalhamento do que é cada uma dessas próximas etapas aqui, né, que a gente tá em doing to do e o to do, tá? Eh, então o fluxo linear foi a forma que eu me eu encontrei para chamar o fluxo atual.

  
  

### **00:20:52**

  

**Ronaldo Dias:** Eh, aqui do lado tem uma foto, não dá para ler, ficou bem pequenininho, tá? Eh,

**Eduardo Maçan:** Ага.

**Ronaldo Dias:** que ela mostra uma representação até da complexidade, né? A gente pode falar que o fluxo é linear, mas ele é bastante complexo. Isso é uma representação visual do fluxo de do novo autoecot,

**Eduardo Maçan:** E aí?

**Ronaldo Dias:** tá?

**Eduardo Maçan:** E aí esse monte de coisinhas em paralelo lá na coluna mais sobressalente, sobressainte ali da essa do meio, tem um monte de verdinho ali. Aqui você tem todas as coisas que podem ser paralelizadas naquele naquele

**Ronaldo Dias:** Exato.

**Eduardo Maçan:** step.

**Ronaldo Dias:** Naquela etapa que é muito depois que você sai da escolha da proposta, né? Passou a escolha da proposta TP, aí você abre um leque de opções do que você pode fazer. a gente direciona na experiência, né, para ser sequencial, mas na prática do ponto de vista do orquestrador ele poderia acontecer em qualquer qualquer ordem. Eu não preciso fazer biometria primeiro, posso fazer documentoscopia, posso fazer validar Pix. A ordem pro orquestrador é diferente, tá?

**Eduardo Maçan:** Ага.

**Ronaldo Dias:** Então aqui já tem um cenário bem interessante, né? Então é o formato atual, né?

  
  

### **00:21:52**

  

**Ronaldo Dias:** É o que tá em uso hoje. Ele possui diferentes pontos de paralelismo e um controle, eu chamei um controle de precedência, né? Que precisa acontecer antes da da outra coisa.

**Eduardo Maçan:** Sì.

**Ronaldo Dias:** E a gente usou ele como base para criar a estrutura ali do pury test, né? Então ele tá em code review validação, tá? Eu, o time até falou que já revisou o PR, tá? Então eu acho que já talvez poderia até colocar com aqui. E eu coloquei 10 do7, mas acho que dá para puxar para antes, tá? Eh, porque o time tá muito focado essa semana e até o dia 6 pra gente colocar as coisas no ar.

**Eduardo Maçan:** Sim,

**Ronaldo Dias:** Então eu botei uma gordurinha para,

**Eduardo Maçan:** sim.

**Ronaldo Dias:** sei lá, se tivesse alguma coisa. Até quando eu fiz o material ontem, eu não tinha informação de que eles tinham mergeado o PR, tá? Então foi mais uma tratativa ali de margem de tolerância, tá? Na sequência eh tem o refluxo de decisões assistidas. Esse slide eu mudei, tá? O a a previsão, eu conversei com o time de manhã, eh, e aí vê com você o que você acha também, tá?

  
  

### **00:22:51**

  

**Ronaldo Dias:** Eh, mas primeiro explicando aqui, né? Eu coloquei uma foto ali do decisões assistidas, representando como se fosse uma pendência realmente, né? Se é uma pendência de lá. Isso sinaliza paraa Low Application. A L application sinaliza o orquestrador, provavelmente vai falar com o tempor, né, que é uma visão simplificada, né? E ele e o orquestrador define que vai ter o componente de vistoria na jornada pro cliente, tá? Eh, então são refluxos baseados em pendências que ocorrem no backoffice, né? E eles podem exigir tanto ações do cliente final quanto ações de outras áreas de backoffice, né? Então pode ser que alguém veja algum problema aqui e sei lá, vai para aí uma pendência pro time de, sei lá, formalização, vi uma pendência pro time de crédito, por exemplo, tá? Ou pode ser de fato uma tarefa de usuário que precisa ser eh realizada novamente, tá? Esse trabalho já tá refinado. Eh, e eu acredito que o time vai pegar logo na sequência, tá? Aqui tá com uma margem bem generosa, tá? Eh, esse 31/07, o que tá mais em aberto, acho que daria pra gente puxar para antes, tá? O que tá mais em aberto é esses próximo, tá?

  
  

### **00:23:57**

  

**Ronaldo Dias:** Porque ele depende um pouco da ordem que a gente vai priorizar algumas outras coisas dentro do quarter.

**Eduardo Maçan:** M.

**Ronaldo Dias:** Eh, muito provavelmente a gente vai ver esse ponto aqui quando a gente olhar paraa edição de dados e ainda tá meio em aberto se a gente olha edição de dados ou se a gente olha pro pros débitos. primeiro, tá? Então,

**Eduardo Maçan:** Tá?

**Ronaldo Dias:** talvez a gente dê uma pausa nessa evolução.

**Eduardo Maçan:** Alterações de dados ou

**Ronaldo Dias:** Oi, o débitos,

**Eduardo Maçan:** débitos.

**Ronaldo Dias:** porque débitos aumenta o nosso nosso range de perfil e aí talvez entrar nessa concorrência da gente querer olhar para isso um pouquinho mais paraa frente, tá?

**Eduardo Maçan:** Beleza.

**Ronaldo Dias:** Mas aqui, só exemplificando de novo, né? Eu coloquei um music case aqui de um ator, pode ser backoffice, pode ser um agente, pode ser o cliente, uma pessoa qualquer, alguém, né? Mudou a garantia. Então isso muda asset, muda na low application, né? E a partir disso, né, o orquestrador aciona uma série de coisas, né? Aciona política, aciona vistoria, aciona oferta novamente pro cliente rever as condições que tem agora com uma nova garantia. Então, a versão simplificada também pode ser que acione até mais coisas que isso,

  
  

### **00:25:07**

  

**Eduardo Maçan:** Beleza,

**Ronaldo Dias:** tá?

**Eduardo Maçan:** compartilha comigo então.

**Ronaldo Dias:** E aí está do e a previsão eu coloquei um TBD porque tem essa dependência da gente talvez querer

**Eduardo Maçan:** Não.

**Ronaldo Dias:** priorizar antes ou depois de acordo com a nossa sede ali por liberar mais público, tá? Eu sinto que a gente vai querer liberar mais público antes. Talvez isso vai ficar um pouquinho mais paraa frente no quarter, tá? Mas é dentro do quarter, não vai fugir do

**Eduardo Maçan:** Beleza. Deixa eu ver aqui só

**Ronaldo Dias:** quarter.

**Eduardo Maçan:** a Ah, cadê? Cadê? Deixa eu ver as minhas pastinhas para ver se eu se eu acho aqui com você aitura.

**Ronaldo Dias:** Quer que eu compartilhe o link da apresentação que eu mandei por às vezes vai no e-mail?

**Eduardo Maçan:** Ah, tá. Clica, manda para mim também no slack.

**Ronaldo Dias:** Opa. Já dei um charco Aurélio também, que se ele tiver algum pitaco, eh,

**Eduardo Maçan:** Não, não é essa pasta.

**Ronaldo Dias:** Eh

**Eduardo Maçan:** Nova arquitetura ser nessa testes arquitetura PPTX. Será que eu copiei? Eu vamos ver aqui na devo ter copiado e não usado na Monthy review.

  
  

### **00:26:41**

  

**Eduardo Maçan:** Deixa eu ver.

**Ronaldo Dias:** Eu falando no mudo aqui. Será que tá nos esquipados lá embaixo? Você tá querendo,

**Eduardo Maçan:** Não.

**Ronaldo Dias:** você tá procurando aquela visão que você comentou do da planilha, né, que o Clou gerou.

**Eduardo Maçan:** É porque o que aconteceu quando eu quando eu eu eu vi que eu ia deletar um monte de coisa, eu fiz uma cópia, cara. Será que eu perdi? Mas beleza.

**Ronaldo Dias:** Não tem o histórico do seu cloud.

**Eduardo Maçan:** Eu eu eh não,

**Ronaldo Dias:** Se você gera local, ele deve ter o histórico dele.

**Eduardo Maçan:** bem lembrado. Ele deve tá ele deve tá ali na própria pasta dele. Luxo cases executive summary. Agente conversacional origina. Não era esse. Achei um refluxos, um slide PPTX. A tá. Você você mandou para mim a apresentação. Vou copiar e colar esse esse slide nela para pra gente ver.

**Ronaldo Dias:** Вот.

**Eduardo Maçan:** Não dou. Legal. Só não posso acessar. E a organização que que é proprietária desse item não permite que eu acesse.

  
  

### **00:28:16**

  

**Ronaldo Dias:** Oxe, o que eu passei?

**Eduardo Maçan:** É.

**Ronaldo Dias:** Que estranho.

**Eduardo Maçan:** Ah, acredita. Deixei dessas coisas. Eu tô na pasta, não sei o que. Você tá na pasta, você que lá

**Ronaldo Dias:** É estranho que eu você tá até no share com acesso mesmo o arquivo de

**Eduardo Maçan:** tá. Não,

**Ronaldo Dias:** fato.

**Eduardo Maçan:** esquece, esquece. Eu tava, eu cliquei com um

**Ronaldo Dias:** Ah,

**Eduardo Maçan:** browser.

**Ronaldo Dias:** tava sua conta pessoal. Provavelmente a foto é a mesma. Você é que nem

**Eduardo Maçan:** Não, a foto não é a mesma não. Mas pronto, normal. Eh, eu tava culpando, acreditas,

**Ronaldo Dias:** eu.

**Eduardo Maçan:** mas a culpa era minha. Porque tem esses dias eu eh eu tentei acessar alguma coisa que o que o pessoal de seguros fez e não consegui. Vou importar no último slide ali. Insert import slides file upload. Agora, cadê aqui, ó? Refluxos slide. E você me ajuda a conferir se isso fez sentido?

**Ronaldo Dias:** What?

**Eduardo Maçan:** Ei,

  
  

### **00:29:38**

  

**Ronaldo Dias:** Eu

**Eduardo Maçan:** esse é um resumo do que que ele pegou a partir daquele Ле.

**Ronaldo Dias:** acho que o olhando rápido aqui, tá? O único ponto que não conversa bem é porque ele tá, eu eu trouxe tipos de refluxo com uma quebra diferente, né? Eu trouxe refluxos de assistidas e refluxos de dados, né? Aqui ele traz outra quebra possível, né?

**Eduardo Maçan:** Ага.

**Ronaldo Dias:** que é você dividir em refluxos pro cliente, recusa manual, descart com revisão humana e recusa automática, descart sistêmico sem ação do time. Então, meio que acho que esse é o ponto,

**Eduardo Maçan:** Isso aqui,

**Ronaldo Dias:** talvez que não converse com a quebra anterior que eu coloquei.

**Eduardo Maçan:** mas isso daqui é uma visão do todo, né? a gente pode manter isso daqui e falar,

**Ronaldo Dias:** É.

**Eduardo Maçan:** olha, a gente tem ali esses tipos de refluxo, né, que e eles estão todos combinados aqui. A gente tá separando, a gente tá fatiando de uma maneira eh os o linear primeiro, depois a o refluxo de decisões assistidas, seria recusa manual e automática ali,

**Ronaldo Dias:** Isso.

**Eduardo Maçan:** né?

**Ronaldo Dias:** E pode o decisões assistidas pode eh tá dentro dele esses três tipos também, né?

  
  

### **00:30:58**

  

**Ronaldo Dias:** Esses três tipos possíveis tá dentro tanto do decisões assistidas quanto do

**Eduardo Maçan:** Eh, eu vou dizer que esses são os refluxos totais que a gente tem mapeados, categorizados por diferentes motivos de refluxo que a gente quer testar eh aí nessa sequência, né? Eh, do do da edição de dados no fim. eh o o refluxo da jornada linear, as falhas na jornada linear, no primeiro, refluxos por eh por decisões assistidas no na sequência e aí os restantes, que seriam as recusas automáticas e os refluxos ao cliente ali. É tal.

**Ronaldo Dias:** É que aqui é são tipos de resolução de de refluxo aqui, maçã. O que eu cito antes é o originador do refluxo, por isso que tem diferença, porque aqui é como resolve o refluxo lá é o que gerou ele.

**Eduardo Maçan:** Tá. para que

**Ronaldo Dias:** E aí ele agrupou por etapas do que a gente tem ali dos componentes,

**Eduardo Maçan:** eu

**Ronaldo Dias:** né?

**Eduardo Maçan:** bom, eu posso dizer que esse é um mapeamento que a gente tá fazendo que vai eh que vai detalhar

**Ronaldo Dias:** Eh,

**Eduardo Maçan:** os os casos que a gente ainda não colocou em produção, né?

**Ronaldo Dias:** isso.

**Eduardo Maçan:** Depois da nas próximas semanas, eh, a gente vai ter esse primeiro e aí a gente vai refinar os casos e atualizar aqui na na no plano.

  
  

### **00:32:45**

  

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** Não, eu vou dizer que esses são todos o mapeamento que a gente tem de todos os refluxos até agora com a maneira como e as maneiras como eles são resolvidos hoje e que é a fonte do dos casos que a gente vai colocar em produção. Vou falar isso. Não, não dá para não dá para ir muito fundo também na já que a gente tá também

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** refinando isso agora. Acho que tá bom assim.

**Ronaldo Dias:** Boa. Aí acho que é só colocar lá no começo na agenda, né? seria um para referenciar,

**Eduardo Maçan:** Oi. Ah,

**Ronaldo Dias:** né? Deixa eu ver só.

**Eduardo Maçan:** sim.

**Ronaldo Dias:** Eh, ah, e esses aqui são específicos de formalização, tá? Porque tem diferença de crédito, formalização, é para para alta é crédito e formalização, só tá formalização,

**Eduardo Maçan:** Tá. A gente tá olhando pra formalização primeiro.

**Ronaldo Dias:** tá?

**Eduardo Maçan:** E aqui eu vou colocar apêndice e mapa de refluxos mapeados. E aí nesse último é aqui tá refluxo de formalização. Será que tem crédito misturado aqui no meio?

**Ronaldo Dias:** Não, eu acho que pela planilha ela classificava pelo tipo, né?

  
  

### **00:34:09**

  

**Ronaldo Dias:** Cadê? Acho que você tava com a planilha fácil. Você só compartilhou a tela,

**Eduardo Maçan:** Ja.

**Ronaldo Dias:** mas eu acho que tinha um ou uma outra aba ou uma um uma tipagem diferente. Pode ser que era uma aba diferente para

**Eduardo Maçan:** Refluxos com componente,

**Ronaldo Dias:** crédito.

**Eduardo Maçan:** refluxos sem componente que não tem nada. Novos comentários, um monte de comentários, tendências e refluxos original.

**Ronaldo Dias:** Será que não tá na na primeira aba mesmo lá que você levantou? Só que talvez não tem, talvez não tá preenchido de crédito. Tem esse risco que a gente tava bem focado, não tem backoffice ainda para para crédito, né? Então, a gente focou em formalização.

**Eduardo Maçan:** É, eu vou vou dar bom, eu vou fazer um link dessa aí. Você pode olhar também. Copy link. Cadê a sua? E aqui texto texto texto ponte. Link, link, link, link. Tá, colocar uma coisa mais, qual é que é o nome desse documento mesmo? Tanta coisa aberta. Tendências, refluxos, formalização. Agora diminuir o tamanho dessa fonte aqui.

  
  

### **00:36:16**

  

**Ronaldo Dias:** visto. Tenho. Ah, ó, tem crédito. Não sei se ele tá todo detalhado que nem o de formalização. Eu acho que não. Tá, talvez foi por isso que ele não mapeou ali. Mas tem esses refluxos são os de

**Eduardo Maçan:** colocar crédito.

**Ronaldo Dias:** crédito.

**Eduardo Maçan:** Pronto. Beleza. Acho que é que é isso.

**Ronaldo Dias:** Boa.

**Eduardo Maçan:** Muito obrigado, Ronaldo,

**Ronaldo Dias:** Imagina. Tamo junto.

**Eduardo Maçan:** pela

**Ronaldo Dias:** E bastar até aproveitando à tarde eu vou vender o peixe pro Malvar para ver se ele ele fica com a gente aqui,

**Eduardo Maçan:** Seifica

**Ronaldo Dias:** tá? Então vou falar um pouquinho do do que a gente imaginou de estrutura ali para ele e do que a gente tem de roadmap daqui pro fim do

**Eduardo Maçan:** Venda,

**Ronaldo Dias:** ano. E vamos ver se ele gosta da ideia de vir para

**Eduardo Maçan:** não venda venda assim.

**Ronaldo Dias:** cá.

**Eduardo Maçan:** Eh, acho que a gente vai precisar de todo toda ajuda e toda a senioridade para entregar esse

**Ronaldo Dias:** Exato. E vou te colocar no teste, não sei se você consegue participar, tá? Mas senão eu vou te atualizando também,

  
  

### **00:37:28**

  

**Eduardo Maçan:** negócio.

**Ronaldo Dias:** tá? Vou te colocar no teste de quinta da esteira p unificado ali, tá? O de amanhã vai ser mais a gente fazendo as primeiras, a gente vai deve fazer já os primeiros testes hoje à tarde, né? O de amanhã já é mais para valer, né? Eh, mas aí vai que a gente estoura em algum problema logo de cara.

**Eduardo Maçan:** Beleza.

**Ronaldo Dias:** A galera vai ficar meio constrangida, então deixar o de amanhã pra gente estabilizar o terreno e aí no de quinta deve tá quinta,

**Eduardo Maçan:** Beleza.

**Ronaldo Dias:** não sei. Aí

**Eduardo Maçan:** A gente a gente pode estabelecer um protocolo. Se quebrar alguma coisa,

**Ronaldo Dias:** você

**Eduardo Maçan:** a galera não precisa ficar constrangida e eu bato em você por fora da

**Ronaldo Dias:** então só não bate muito forte porque eu já tô eu já tô morrendo por mim mesmo aqui. Essa minha tosse que não passa.

**Eduardo Maçan:** Você se cuida, cara. Se bem que é eu eu também não posso falar muito não,

**Ronaldo Dias:** Ai,

**Eduardo Maçan:** porque essas mudanças de tempo, um dia faz calor, outro dia faz frio, acaba

**Ronaldo Dias:** acaba. Nossa, agora eu tô bem.

**Eduardo Maçan:** comigo.

**Ronaldo Dias:** Só só tossa. É só essa tossa aí que eu vira e mexe todo co, mas dor no corpo, essas coisas que eu tava bem zoado antes, graças a Deus. Dor de cabeça.

**Eduardo Maçan:** Eu agora no depois da consulta de ontem descobri que eu vou entrar em mais um

**Ronaldo Dias:** Eita lasqueira.

**Eduardo Maçan:** tratamento.

**Ronaldo Dias:** M.

**Eduardo Maçan:** Yeah.

  
  

### **A transcrição foi encerrada após 00:38:45**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
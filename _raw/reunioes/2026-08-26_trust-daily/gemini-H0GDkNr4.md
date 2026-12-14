# **ð Observações**  

 ago. 26, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjZUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?usp=drive_web&tab=t.wlj12n4rq003) 

  
  

### **Resumo**

Atualizações técnicas sobre credenciais e documentos avançaram com a análise crítica de gargalos de desempenho em ambiente.  
  
**Atualizações de Integração e Documentos**  
Credenciais de acesso foram finalizadas e um novo tipo de documento foi liberado para uso. Decidiu-se implementar alteração para salvar validações de documentoscopia diretamente nos registros.  
  
**Implantação e Estado Atual**  
O código VTL foi enviado para homologação e frentes de persistência de dados seguem avançando. Demandas de risco e tecnologia estão sendo alinhadas para o desenvolvimento.  
  
**Desempenho do Ambiente Stage**  
Identificou-se lentidão crítica no consumo de filas em ambiente de testes devido a falhas na infraestrutura. A análise técnica foca na configuração de threads dos contêineres.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Consultar times: Consultar equipes de Risco e TS para validar informacoes e prosseguir com o desenvolvimento das tarefas.
  - \[Gustavo Akira Uekita\] Investigar SQS: Realizar a verificacao de recursos, threads e fluxos de processamento nas filas do ambiente de staging para identificar a causa da lentidao no consumo de mensagens.

  
  

### **Detalhes**

  - **Atualização de Tarefas e Credenciais da CAF**: Luiz Morais iniciou a reunião informando que um cartão pendente foi colocado em produção na segunda-feira e deixado em estado bloqueado. Adicionalmente, Luiz Morais concluiu o provisionamento das credenciais da CAF, subiu um endpoint para testes, gerou o token diretamente e abriu leads para acompanhamento. Como próximos passos, Luiz Morais seguirá com a validação em produção e executará a troca do Benefit Lead Force para o Beneficios utilizar o certificado ([00:06:09](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.nmac58qdi4by)).
  - **Adição de Novo Tipo de Documento e Validações**: Gustavo Akira Uekita relatou que a adição do novo tipo de documento foi concluída e liberada para utilização. Em contrapartida, a implementação das políticas ainda depende da Transunion e permanece pendente. Gustavo Akira Uekita também identificou que as validações de documentoscopia do documentoscopy manager não estavam sendo salvas nos documentos, por isso está implementando uma alteração para salvar essa validação e marcar o documento como validado, antecipando uma necessidade do time de orquestração ([00:07:43](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.6sul6pjekvvr)).
  - **Investigação de Lentidão nas Filas SQS em Stage**: Gustavo Akira Uekita reportou um problema crítico de lentidão nas filas SQS no ambiente de stage, onde mensagens demoravam até duas horas para serem consumidas e executadas, impactando testes de bugs, enquanto o ambiente de produção permanece normal com um tráfego baixo de cerca de 20 mensagens ([00:07:43](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.6sul6pjekvvr)). Gustavo Akira Uekita observou que o consumo ocorre em curtos surtos e que não há registros de exclusão explícita (\*delete message\*) no Datadog desde o dia 24, ocorrendo apenas exclusões automáticas pela AWS ([00:11:58](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.j5cyxmqet3je)). Para solucionar o caso, Gustavo Akira Uekita planeja verificar recursos, threads, fluxos e analisar se há escassez de recursos em stage ou se será necessário configurar um tempo limite de espera (\*wait timeout\*) ([00:13:15](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.dwilsv7ah7sf)) ([00:16:01](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.9iajaygxiulo)).
  - **Implantação do VTL e Tarefas em Andamento**: Thiago Lobo da Silva informou que o VTL foi enviado para o ambiente de homologação/prova no dia anterior, agradecendo a revisão de todos. Atualmente, Thiago Lobo da Silva está focado em duas frentes: a persistência de dados, que está próxima da conclusão, e as transações atômicas, que exigem um esforço adicional. Além disso, Thiago Lobo da Silva dedica o dia a confirmar demandas com os times de risco e TS para posteriormente encaminhá-las ao desenvolvimento ([00:10:17](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.y93ps8fyaa92)).
  - **Análise Técnica de Recursos e Consumo de Filas**: Gustavo Akira Uekita destacou que as frentes de Android e iOS já estão prontas, mas retomou a análise técnica do problema de desempenho no SQS em stage ([00:10:17](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.y93ps8fyaa92)). Gustavo Akira Uekita apontou que tanto o SQS quanto o KFC constituem pontos únicos de falha (\*single points of failure\*) críticos que podem impedir o fluxo do sistema ([00:13:15](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.dwilsv7ah7sf)). Detalhando a infraestrutura, Gustavo Akira Uekita explicou que cada pod possui 10 threads para consumo de filas e, com dois pods em stage, totalizam-se 20 filas SQS consumidas simultaneamente ([00:14:48](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.bbdn6eupe6c)). Como exemplo, a fila Trust Provider Events registrou 109 mensagens disponíveis e zero em andamento, evidenciando anomalias no consumo ([00:16:01](https://docs.google.com/document/d/1gkj3pLGxzvCjAE3Opw6_3_oiEoyH4VvwHmfH0GDkNr4/edit?ouid=108913238464406425154#heading=h.9iajaygxiulo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=4Xt89w0kvCpMhGh0CC9xDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 26, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:20**

  

**Erika Miwa Takahama:** Bom dia,

**Thiago Lobo da Silva:** Bom dia, E

**Erika Miwa Takahama:** Você tomou vacina de sarampo?

**Thiago Lobo da Silva:** não tomei. Achei que você

**Erika Miwa Takahama:** Fui tomar hoje de manhã.

**Thiago Lobo da Silva:** tomou.

**Erika Miwa Takahama:** Nossa, o postinho tava lotado. Lotado.

**Thiago Lobo da Silva:** Achei que era só para crianças.

**Erika Miwa Takahama:** Não é maior de 17 anos. Pode tomar alguma coisa assim de 14 anos, não lembro.

**Thiago Lobo da Silva:** falou lá. Vamos lá. Então, tem um posto aqui perto de

**Erika Miwa Takahama:** Nossa, vá, vá de tarde assim porque,

**Thiago Lobo da Silva:** casa.

**Erika Miwa Takahama:** nossa, eu pensei real ia tá vazio assim, porque na quando eu ia na quando eu morava lá no carrão no na zona leste, eu ia assim finalzinho de tarde, tava não demorava nem 10 minutos. Nossa,

**Thiago Lobo da Silva:** f\*\*\*.

**Erika Miwa Takahama:** lotado aqui. Não sei se aí a saúde é essa que eu fui agora que ela é ruim, ela é cheia, mas lotado, lotado, lotado.

  
  

### **00:02:25**

  

**Erika Miwa Takahama:** Nossa,

**Thiago Lobo da Silva:** Cara, sarampo não é legal,

**Erika Miwa Takahama:** não.

**Thiago Lobo da Silva:** né?

**Erika Miwa Takahama:** Eu já tive esse arame quando era criança. Mas estamos aí,

**Thiago Lobo da Silva:** É, então calma aí.

**Erika Miwa Takahama:** né?

**Thiago Lobo da Silva:** Eu tenho que mandar gripe também. Eu não

**Erika Miwa Takahama:** É, eu aproveitei, eu perguntei para ela,

**Thiago Lobo da Silva:** fui

**Erika Miwa Takahama:** tá disponível da gripe? Ah, não tá. Você quer tomar? Quero. Eu tomei os dois de uma vez só.

**Thiago Lobo da Silva:** boa. Bom dia, pessoal. né? Eu tenho eu tenho que ir lá também porque eu acesso o olha que confusão,

**Erika Miwa Takahama:** Yeah.

**Thiago Lobo da Silva:** eu acessava os o aplicativo do SUS para ter minha carteira de vacinação,

**Erika Miwa Takahama:** Угуm.

**Thiago Lobo da Silva:** né, que eu vou viajar em novembro e eu preciso da febre amarela. E aí eu tenho essa vacina. E aí eu vou, eu cliquei lá e cliquei em exportar para ter o documento e aí sumiu assim, tipo, agora agora eu acesso,

  
  

### **00:03:16**

  

**Erika Miwa Takahama:** Oxe.

**Thiago Lobo da Silva:** entro lá em minhas vacinas, eu não consigo nem ver, não consigo ver nem as da Covid.

**Erika Miwa Takahama:** Nossa, eu assim faz acho que uns faz um tempinho, na verdade. Acho que já faz uns seis meses que eu baixei a minha de febre amarelo também.

**Thiago Lobo da Silva:** É, então, e aí eu não consigo mais, cara. E aí eu vou ter que ir lá e falar:"Meu, o que tá acontecendo?

**Erika Miwa Takahama:** Cadê

**Thiago Lobo da Silva:** Preciso da su de vocês. Eu acho que não vai me ajudar muito, mas se me ajudar um pouco já

**Erika Miwa Takahama:** eles estranho mesmo porque eu tô até abrindo aqui para ver se o meu tá aparecendo ainda,

**Thiago Lobo da Silva:** porque

**Erika Miwa Takahama:** mas eh no aplicativo mostra tudo mesmo. Estranho

**Thiago Lobo da Silva:** não eu tava mostrando também.

**Erika Miwa Takahama:** isso

**Thiago Lobo da Silva:** De repente eu cliquei em exportar lá, nunca mais apareceu.

**Erika Miwa Takahama:** deletou seus dados.

**Thiago Lobo da Silva:** Preciso entender.

**Erika Miwa Takahama:** Exportou, mas exportou tudo para

**Thiago Lobo da Silva:** Mas sabe que eu fui uma vez lá numa UBS,

  
  

### **00:04:01**

  

**Erika Miwa Takahama:** fora.

**Thiago Lobo da Silva:** eu fi uma vacina, sei lá, algo desse tipo, e aí tinha dois cadastros meus lá no SUS.

**Erika Miwa Takahama:** Nossa, tem dois Thiago passando,

**Thiago Lobo da Silva:** É.

**Erika Miwa Takahama:** colocando vacina.

**Thiago Lobo da Silva:** E a e aí tipo, meio que a mulher deixou um só e daí eu acho que pode ter sido isso. Eu vou lá ver porque é possível.

**Erika Miwa Takahama:** Entendi.

**Thiago Lobo da Silva:** Preciso da preciso desses

**Erika Miwa Takahama:** Eu também tomei um sustinho. Confesso que a mulher me falou:

**Thiago Lobo da Silva:** comprovantes.

**Erika Miwa Takahama:** "Ué, qual que é o seu CPF?" Porque deu erro ali no sistema. Aí falei:"Meu Deus, sou indigente, não tenho CPF válido."

**Thiago Lobo da Silva:** É, então bizarro,

**Erika Miwa Takahama:** Ai

**Thiago Lobo da Silva:** bizarro. E tipo da Covid, sabe? Eu preciso desse

**Erika Miwa Takahama:** é

**Thiago Lobo da Silva:** histórico.

**Erika Miwa Takahama:** importante.

**Thiago Lobo da Silva:** Vou lá depois da almoça.

**Erika Miwa Takahama:** Aproveite. Vão tomar vacina, galera.

  
  

### **00:04:58**

  

**Erika Miwa Takahama:** É bom. Luiz não não tá não é afetado, né? Quem não tá em São Paulo.

**Thiago Lobo da Silva:** Ué, sar como são os caras p

**Luiz Morais:** Vacina que mesmo tá.

**Thiago Lobo da Silva:** saripe.

**Luiz Morais:** Ah, cara tava aí uma vez aqui nunca aqui. Eu nunca nunca tenho essas coisas de gripe, mas só mais para idoso.

**Erika Miwa Takahama:** de gripe.

**Luiz Morais:** Só, só quem tem uma maiso

**Erika Miwa Takahama:** Nossa,

**Luiz Morais:** aqui.

**Erika Miwa Takahama:** aqui todo ano a campanha vai tomar vai tomar vacina. Yeah.

**Gustavo Akira Uekita:** Tor

**Thiago Lobo da Silva:** No.

**Luiz Morais:** É, só tomei a única vez que eu tomei vacina de gripe foi aí quando eu morava

**Thiago Lobo da Silva:** Ô louco, ô louco.

**Luiz Morais:** aí.

**Thiago Lobo da Silva:** Acho que tem questão da população, né? Que tem muito mais gente contato no metrô, sei lá.

**Luiz Morais:** Mais anticóf. Pega mais anticorpos aqui. Eu tô

**Thiago Lobo da Silva:** Ah, pode ser, pode ser.

**Luiz Morais:** brincando, tô usando assim não.

**Gustavo Akira Uekita:** É só para mim o Luiz tá travando bastante.

  
  

### **00:06:09**

  

**Luiz Morais:** Bora começar.

**Thiago Lobo da Silva:** É, a Luiz tá travando.

**Luiz Morais:** Não,

**Gustavo Akira Uekita:** Ть.

**Luiz Morais:** cara, desde ontem não sei o que tá acontecendo. Minha red quando eu ligo a transmissão aqui de tela,

**Thiago Lobo da Silva:** Вот.

**Luiz Morais:** fica travando. Vou ver se dá aqui. Começar por essa ordem aqui inversa da última vez. Eh, deixar essa telinha. Esse card aqui, na verdade, tá em blocked porque coloquei aqui na segunda para produção e deixei de lado carinho aqui. Ah, atualizar esse daqui. Ontem terminei de provisionar as credenciais da CAF, fiz até um, subi até um end point para testar credencial, bateu na CAF, gerou o token direitivo. Eh, comecei a abrir leads para poder acompanhar. Ah, hoje eu peguei um lead aqui que quando tá 23, né? Então, parei aqui, fechei, tô investigando aqui para poder resolver. Eh, então sigo a validação e produção. Eh, e assim que eu me liberar de alguma coisa, ficar só acompanhando, sigo também no swap do Benefit Lead Force pro Benefitos utilizar certa também. Resumo é só isso.

  
  

### **00:07:43**

  

**Luiz Morais:** tá atribuído para mim, mas na verdade não vai por

**Gustavo Akira Uekita:** Boa. E em relação à tarefa de ontem de adicionar o novo tipo já foi feito, então já te fim ou te poder utilizar o novo tipo. A gente já liberou para eles. A questão das políticas ainda dependemos da transúion, ainda não foi feito. E da parte de document, eu percebi que a gente não tava salvando as validations de documentoscopia manager dentro dos documentos. Eu tô fazendo essa mudança agora para salvar essa validation, a gente marcar o documento como validado já. Isso vai ajudar no futuro também para fazer a validação de a isenção de documentos, né, do da parte de documentos fica mais fácil, né? E também por causa que aparentemente tinha um o time de orquestration usar isso. Então eu já tô adiantando caso precise mesmo. Não é nada demorado, é só mudar umas coisas do próprio consumer que já existe. Sem impedimentos. Eu tô investigando, na verdade, agora um problema de stage que as nossas filas esqu estão demorando. demais, demais, demais, demais. Isso tá ocasionando em erros e também atrapalhando testes de das buas.

  
  

### **00:09:08**

  

**Gustavo Akira Uekita:** Então,

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** eu tô fazendo essa investigação. Eh, foi me reportado desse erro, acho que ontem à 6 horas da tarde eu fui ver hoje de manhã. Então, eu tô analisando esse erro agora para tentar liberar isso o mais rápido possível. Eh, só para ter uma noção, nossa, tem mensagens que demoraram 2 horas para serem consumidas e executados. Então, isso realmente tá impactando alguns testes.

**Luiz Morais:** Mas só stage,

**Gustavo Akira Uekita:** Isso só esteja produção,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** tá tudo normal.

**Luiz Morais:** Tráfego alto, não é, né?

**Gustavo Akira Uekita:** Não, tem, sei lá,

**Luiz Morais:** Será?

**Gustavo Akira Uekita:** 20 mensagens. Não, não faz

**Luiz Morais:** Ah, é inexplicável. aqui

**Gustavo Akira Uekita:** sentido.

**Luiz Morais:** procurar Thagão. M.

**Thiago Lobo da Silva:** Boa. Ah, VTL foi pra prova de ontem. Valeu pelo review de todos. Agora eu tô tocando essas duas, uma de persistivado, né? já tá quase no pé desse cara.

  
  

### **00:10:17**

  

**Thiago Lobo da Silva:** E o outro é ah transações atômicas. Esse tá dando um pouquinho mais de trabalho, mas eu acho que também boa expectativa aí para hoje.

**Luiz Morais:** M.

**Thiago Lobo da Silva:** No geral, sem impedimentos. O dia todo também vendo as tarefas que é não de código ali, que é confirmar algumas coisas com time de risco e de TS. E aí passa esses caras para development também quando tiver a resposta da galera.

**Luiz Morais:** Maravilha deles.

**Gustavo Akira Uekita:** Não, vale. Eh, não, basicamente é a mesma coisa de ontem.

**Luiz Morais:** Pozes.

**Gustavo Akira Uekita:** Já tá a parte de Android, iOS já tá pronta. Eh, só esse a parte do do stage com SQS bem demorado que tá que eu tô investigando. Não deu para fazer uma investigação muito forte ainda, né? Eu só tive uma hora para fazer isso e que eu ainda primeiro precisa. Eh, mas resumindo o problema, a gente tá com uma fila, as filas SQS muito demoradas.

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** A gente tá com também um problema de e tecnicamente é troput, mas não é quer dizer que tenha muitas mensagens, mas sim quer dizer que o consumers não estão consumindo de forma muito assídua, né?

  
  

### **00:11:58**

  

**Gustavo Akira Uekita:** Ha. a gente tá com os consumers eh consumindo em bush, em short busts, né? Poucos poucos momentos de muito processamento. Isso é estranho por causa que o short polling tá configurado para bater lá frequentemente. Tô dando uma investigada. Desde o dia 24 a gente não tem delete messag delete messag de forma explícita. Tanto que você vai ver no datadog, desde dia 24 a gente não tem nenhum delete message. Eh, claro, você vai ter os delete messes automáticos pela própria WS, mas a gente normalmente tem os delete messages explícitos pela nossa própria aplicação. Ã, também temos alguns problemas em relação a isso, por causa que se bloqueia tanto biometria quanto documentoscopia, quanto documentoscopia manager, quanto praticamente todo o nosso sistema. Se esse cair, a gente tá ferrado. É simples, não tem outra palavra. Eh, que essa é basicamente a nossa principal tipo de fila, porque sem ela não existe execução.

**Luiz Morais:** É bom até entender o que tá acontecendo.

**Gustavo Akira Uekita:** É, e o ruim também que se o SKS é nosso principal é a nossa principal fila. A gente tem um single point ofer muito grande,

  
  

### **00:13:15**

  

**Luiz Morais:** PR

**Gustavo Akira Uekita:** mas assim, é um risco que a gente tomou, né? Tanto STS quanto KFC. são single points que tecnicamente impedem o fluxo das funcionáriem direito. O SKS impede o nosso fluxo de funcionar, o KFC impede a gente dar continuidade. Então, eh, são dois pontos de falha bem importantes para aqui para tr eh,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** não é questão de rate limiting. Eu fui verificar o truput station, tá? a mesma coisa de sempre, não aumentou muito nem diminuiu,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** então tá na média. Então eu tô analisando se tem alguma questão com algum deploy recente ou se teve ou se é por causa que a gente aumentou o número de filas aí cada aí deu o starve nas trads de stage, mas aí é mais uma questão de analisar se a gente precisa aumentar alguma coisa em stagem ou se a gente vai configurar, fazer uma configuração específica para não ter um polling fazendo star, Mas também acho difícil,

**Thiago Lobo da Silva:** О.

**Gustavo Akira Uekita:** mas eu vou analisar se tá tendo star de recursos e se tiver eu trago algum trago algumas alternativas.

**Luiz Morais:** É, pode ser também que a gente tem menos recursos,

  
  

### **00:14:48**

  

**Gustavo Akira Uekita:** Sim. E era isso que eu tava pensando.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Tem vendo recursos. O simple message contêiner pega uma trada, então, tecnicamente, Cada cada pó tem 10 trads, né, para fazer consumo de filas de p de de p, né? Então ele vai ser 10 filas por pod, vai ter 20, a gente tem dois podes em stage. Então são 20 filas que a gente pode ter de SQS sendo consumida pelos dois podes ã juntos tecnicamente.

**Luiz Morais:** Aí não tá mandando para DL aqui.

**Gustavo Akira Uekita:** Isso tá demorando para entregar.

**Luiz Morais:** ficando lento, né? Demorando para

**Gustavo Akira Uekita:** Não tem,

**Luiz Morais:** entregar.

**Gustavo Akira Uekita:** a gente não tem casos de mensagens indo para quem. Exatamente. A gente tem problemas de consumo, a gente tá com basicamente eh memória, ué, uma mensagem é reproduzida no minuto cinco, a gente tá consumindo ele no 35. Então eu tô analisando se tem e também se eu tô analisando se algum consum tá tendo algum tipo de erro pelado ou eles estão dando alguma coisa nesse sentido para ver se não é isso exatamente.

  
  

### **00:16:01**

  

**Luiz Morais:** ต

**Gustavo Akira Uekita:** Beleza?

**Luiz Morais:** Boa. Característica, consumo não puxou do

**Gustavo Akira Uekita:** É,

**Luiz Morais:** pó.

**Gustavo Akira Uekita:** eu tô analisando porque não tem muitas mensagens em flight, mas ao mesmo tempo que não tem muita coisa para ser. É bem complicadinho por causa que tecnicamente as filas estão ficando muito

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** extensas e tá acumulando bastante coisa porque se for pensar Trust Provider

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Events, quando eu fui ver tinha 109 mensagens disponíveis zero em flight, que é problemático. Flight é mensagens de andamento, né?

**Luiz Morais:** Uhum. Então é isso, né?

**Gustavo Akira Uekita:** Verificação. Eu vou fazer a verificação de recursos, verificação de trads, verificação também dos dos fluxos se não tá tendo nenhum tipo de eh demora de processamento. Se se tiver tudo tranquilo, quer dizer que stagem tá faltando só e só questão de recurso mesmo. Vou pensar em maneiras de ou aumentar isso ou simplesmente fazer um wait time out em stage para não ficar fazendo polem toda hora na WS. Beleza?

**Luiz Morais:** Beleza,

**Gustavo Akira Uekita:** Valeu para pessoal,

**Luiz Morais:** valeu. Valeu pessoal,

**Gustavo Akira Uekita:** até mais. Ciao.

**Luiz Morais:** até mais.

**Thiago Lobo da Silva:** É nós.

**Gustavo Akira Uekita:** Ciao.

**Thiago Lobo da Silva:** Yes.

  
  

### **A transcrição foi encerrada após 00:17:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
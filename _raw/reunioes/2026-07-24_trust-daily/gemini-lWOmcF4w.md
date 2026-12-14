# **ð Observações**  

 jul. 24, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MjRUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?usp=drive_web&tab=t.qiu4i8wk6ock) 

  
  

### **Resumo**

Reunião abordou atualizações técnicas e cronogramas de entrega para alinhar pendências no ambiente de stage.  
  
**Status técnico e bloqueios**  
Pull Requests foram movidos para o ambiente de stage. A equipe definiu a inclusão de campos no Crio como solução para inconsistências de dados.  
  
**Atualizações de eventos e monitoramento**  
Novos monitores e painéis foram criados para a CAP. A documentoscopia foi ajustada para tornar a verificação opcional no fluxo atual.  
  
**Cronogramas e testes pendentes**  
As entregas de interface do cartão seguem em finalização. A equipe validou a necessidade de realizar testes na flag do ambiente de stage.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Validar campos: Confirmar se os campos da politica estao presentes no crio ou se a alteracao do driver e necessaria.
  - \[Luiz Morais\] Solicitar licenca: Abrir chamado para requisitar uma licenca com maior limite de tokens no Claude.
  - \[Henrique Luiz Sousa\] Verificar prioridade: Consultar Ronaldo sobre a urgencia da entrega do Thiago e atualizar a equipe posteriormente.
  - \[O grupo\] Configurar flag: Auxiliar Gustavo Akira Uekita com a flag de ambiente de homologacao para realizar os testes.

  
  

### **Detalhes**

  - **Abertura e Logística da Reunião**: O encontro teve início com saudações entre Luiz Morais, Thiago Lobo da Silva, Henrique Luiz Sousa e Gustavo Akira Uekita. Os participantes discutiram brevemente a dificuldade de adaptação aos novos efeitos sonoros da plataforma Google Meet. Houve também uma conversa sobre o cronograma de entrega de Thiago Lobo da Silva, sendo esclarecido que, embora a expectativa fosse de conclusão hoje, não se tratava de uma data limite rígida, sendo aceitável a extensão caso necessário ([00:01:28](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.ja9ceskqk4f7)).
  - **Atraso na Entrada de Gustavo Akira Uekita**: Gustavo Akira Uekita explicou o motivo de sua entrada tardia na reunião, informando que estava concentrado na análise de um Pull Request de Caroline sobre edições na Lapid no Segnit, além de revisar questões relacionadas ao trabalho de Gabriel sobre o processamento de terceiros ([00:03:07](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.ye4wulqrp71g)).
  - **Status do Projeto e Bloqueios de Luiz Morais**: Luiz Morais apresentou o status de seu trabalho, informando que os Pull Requests já estão no ambiente de "stage" e que os testes integrados foram realizados ([00:03:07](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.ye4wulqrp71g)). O problema identificado é que o retorno da política não está trazendo os campos esperados. A equipe discutiu a possibilidade de acrescentar esses campos no retorno do Crio como a solução mais provável, com Luiz Morais verificando essa viabilidade ([00:04:14](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.e8nzeemp1yax)).
  - **Discussão Técnica sobre Crio, Driver e Decisioning**: A equipe analisou se a necessidade de inclusão dos campos exigiria alterações no Crio ou no Driver ([00:04:14](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.e8nzeemp1yax)). Henrique Luiz Sousa explicou o fluxo de dados, no qual a informação chega ao Decisioning, é consumida pelo Driver, e então a política analisa e adiciona o resultado ao "output". Luiz Morais está validando se um ajuste no filtro que o Decisioning realiza resolveria a pendência, sem a necessidade de outras mudanças, e poderá solicitar apoio de Livia, Maxwell ou Zagueto caso precise de ajuda na análise do Decisioning ([00:05:34](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.bbqsgl2mahr9)).
  - **Consumo de Nuvem e Gestão de Tokens**: Luiz Morais relatou um alto consumo de recursos na nuvem devido ao trabalho simultâneo em múltiplos repositórios ([00:06:32](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.1dw5291p52lp)). Luiz Morais prefere utilizar ferramentas pessoais em vez do Copilot para evitar a migração de contexto. Henrique Luiz Sousa orientou que, se o consumo de tokens estiver excedendo o limite frequentemente, Luiz Morais deve abrir um chamado para solicitar uma licença com maior capacidade de tokens ([00:07:25](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.r42l961nwrms)).
  - **Atualizações de Gustavo Akira Uekita sobre Eventos e Dashboards**: Gustavo Akira Uekita informou que está aguardando a revisão de código para a adição de eventos ao orquestrador da CAP e BR Scan. Gustavo Akira Uekita realizou uma correção para ignorar resultados quando o "PF verify doc" não estiver presente, tornando-o opcional, e está trabalhando na parte de "Iners" para filtrar a documentoscopia para o Crio. Além disso, Gustavo Akira Uekita criou os monitores e o painel da CAP, confirmou que o "document manager" já verifica por provedor e está prestando apoio ao trabalho de Gabriel e à equipe de Widgets ([00:08:25](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.dcnez7d7t5zs)).
  - **Progresso e Cronograma de Thiago Lobo da Silva**: Thiago Lobo da Silva está finalizando a interface do cartão, testando o preenchimento dos dados com a renda estimada e preparando a seleção dos motivos de pendência ou reprovação. Apesar de um atraso na revisão de código no dia anterior, Thiago Lobo da Silva pretende concluir as tarefas até segunda-feira, podendo dedicar tempo no fim de semana se necessário ([00:09:39](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.yahm6ug6fc8o)). Henrique Luiz Sousa mencionou que conversará com Ronaldo para confirmar a prioridade dessa entrega ([00:11:01](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.4hmycgk5eykx)).
  - **Finalização de Pull Requests e Testes no Ambiente de Stage**: Luiz Morais confirmou a aprovação do Pull Request de Thiago Lobo da Silva. Gustavo Akira Uekita solicitou assistência de alguém da equipe para o período da tarde, a fim de testar a flag no ambiente de stage referente à caixa, sendo acordado que quem estivesse disponível primeiro auxiliaria ([00:11:57](https://docs.google.com/document/d/1J95lPTh6Z79HJmy5zHlwx3An8Dy6KDIZDeIlWOmcF4w/edit?ouid=108913238464406425154#heading=h.wur772pwn9nv)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=JAM6gIh2-zxo8dJB1X7KDxIROAIIigIgABgFCA&detailid=standard&screenshot=false&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 24, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:28**

  

**Luiz Morais:** E aí, Thagão? Bom dia.

**Thiago Lobo da Silva:** Bom dia.

**Luiz Morais:** Tudo bom?

**Thiago Lobo da Silva:** Beleza.

**Luiz Morais:** que Henrique botou mensagem no grupo.

**Henrique Luiz Sousa:** E aí, gente?

**Luiz Morais:** Tá.

**Henrique Luiz Sousa:** Bom dia,

**Luiz Morais:** Bom dia.

**Henrique Luiz Sousa:** cara. Esse sonzinho novo do Meet aqui, não, não consigo me adaptar ainda ele de

**Luiz Morais:** A Kira não entrou ainda.

**Henrique Luiz Sousa:** você.

**Luiz Morais:** Será que ele tá bem? Um dos primeiros a entrar. Eh, a entrega do Thiago seria para hoje também. A expectativa é para hoje também, né? A minha e a do Thago,

**Henrique Luiz Sousa:** Eh,

**Luiz Morais:** né?

**Henrique Luiz Sousa:** a do Thaago, eu acho que não, a gente não tinha fechado que que era para hoje não,

**Luiz Morais:** Não, né?

**Henrique Luiz Sousa:** mas é importante também, né? se a gente conseguir,

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Bom dia, pessoal.

**Luiz Morais:** Ô,

**Gustavo Akira Uekita:** Desculpa demora.

**Henrique Luiz Sousa:** Bom dia.

**Luiz Morais:** bom dia, Kira. Tava até falando aqui, você é o primeiro a entrar.

  
  

### **00:03:07**

  

**Henrique Luiz Sousa:** Ja.

**Luiz Morais:** Você tava bem.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** É para te dar alguma

**Gustavo Akira Uekita:** não tava, eu tava concentrado,

**Luiz Morais:** coisa.

**Gustavo Akira Uekita:** tava analisando PR de da Caroline, né,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** que ela tava fazendo algumas edição da Lapid lá no Segnit. Tava vendo também algumas questões lá do do Gabriel, né, que ele tá retirando a parte do do terceiro.

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** Aí eu perdi o tempo.

**Luiz Morais:** Bom, já compartilhei aqui e voltando ao assunto, eh, eu falei da entrega do Thiago porque na daily de ontem o Henrique conseguiu entrar, o Ronaldo entrou, ele até falou: "Ah, Se eu, eu, o Luiz terminar primeiro, ah, puxar alguma coisa do Thiago para ajudar a acelerar também, porém eu estou com alguns bloqueios aqui e não vou conseguir apoiar, então eh se no caso a Kira tiver mais tranquilo para dar essa acelerada aí,

**Thiago Lobo da Silva:** Угуm.

**Luiz Morais:** porque no meu caso já puxar logo o assunto aqui,

**Henrique Luiz Sousa:** Kom.

**Luiz Morais:** começar logo pelo meu. Ah, já coloquei os PR em stage e fiz o teste integrado conversando direitinho,

  
  

### **00:04:14**

  

**Thiago Lobo da Silva:** M.

**Luiz Morais:** mas o retorno da política lá não tá trazendo os campos. A política de auto até verifiquei que aquela forma que eles se passaram funcionava bem em auto. expliquei, já levantei algumas opções. O pessoal tá propenso a seguir mais pela dois, que seria de acrescentar esses dois campos na no retorno do crime. Marcelinho e Renato colocaram algumas referências aqui. Eu tô verificando se já vai funcionar. Eh, não deu tempo de concluir essa verificação ainda, mas se vocês tiver contexto, vocês acham que para acrescentar esses campos no crio teria que fazer alguma solicitação para mais algum lugar os motores para atrasar mais, né?

**Henrique Luiz Sousa:** Vai levar um tempão.

**Luiz Morais:** É, eu ia levantar

**Gustavo Akira Uekita:** Depende muito se a informação já tá no crio ou não,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** porque assim, se for para fazer o driver, aí demoraria mais

**Luiz Morais:** É provável que já esteja. Eu vou confirmar ainda,

**Gustavo Akira Uekita:** tempo.

**Luiz Morais:** mas eu tô achando que tem um retorno e num ponto aqui ele não passa o outpot, faz um uma um filtro.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Se eh confirmando aqui porque eu tenho que confirmar os achados do Claudinho, quer dizer coisa, confirmando é maravilha, né?

  
  

### **00:05:34**

  

**Luiz Morais:** Porque só ajustar mais internamente algum PR. Aí se tiver que mexer alguma coisa no crio, eu já sinalizo bem rápido aqui também. Então tô praticamente nesse ponto aí.

**Henrique Luiz Sousa:** Boa. Aí você vai precisar dar uma olhada se tem que alterar o driver, né, que é a fonte que o cribo consulta,

**Gustavo Akira Uekita:** a parte trágica.

**Henrique Luiz Sousa:** né? Eh, se tiver que alterar o driver, tem que ver se o dado tá chegando em decisioning.

**Thiago Lobo da Silva:** Оп.

**Henrique Luiz Sousa:** Chega em decisioning, driver consome, a política eh analisa e adiciona no output.

**Gustavo Akira Uekita:** Consegue pegar?

**Henrique Luiz Sousa:** Então aí o output acho que é do driver também,

**Luiz Morais:** Parece que é aí. Eh,

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** né?

**Luiz Morais:** o Claudinho achou uma coisa que aparentemente ajustando o filtro que Decision não faz do que vem no drive resolve, mas eu tô confirmando para ver se não tem achado.

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** Se for uma maravilha, a gente já manda mais um PR para decision e resolve a parada aqui. Mas essa parte eu vou tô confirmando ainda porque às vezes

**Henrique Luiz Sousa:** Boa.

  
  

### **00:06:32**

  

**Luiz Morais:** no no que tá no código lá, como tava lá no código sinalizando que memória recebia,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** mas na política quando veio foi diferente, né?

**Henrique Luiz Sousa:** Tá.

**Luiz Morais:** Então, na minha parte é

**Henrique Luiz Sousa:** Se você precisar de apoio nessa na análise do lado de Decisioning,

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** Угуm.

**Henrique Luiz Sousa:** você pode dar um ping na Lívia ou no Maxwell que eles tão nesse contexto aí eles conseguem ajudar

**Luiz Morais:** L Max tá ligado?

**Henrique Luiz Sousa:** também.

**Luiz Morais:** A liv até já tem um contato aqui logo ali

**Henrique Luiz Sousa:** Uhum. E tem o Zagueto também que não tá não tá nesse contexto,

**Luiz Morais:** do

**Henrique Luiz Sousa:** mas tem muito conhecimento também.

**Luiz Morais:** Então da minha parte é isso, pessoal. Além disso que o os créditos do Cláudio tá estourando aqui como nunca,

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** nunca baixei tanto e para você tá rápido assim também,

**Gustavo Akira Uekita:** É, tá um pouco que tá rápido,

**Luiz Morais:** tá? Mas,

**Gustavo Akira Uekita:** mas tá

**Luiz Morais:** né? Acho que é porque eu tô trabalhando multicontexto também. Aí tô lendo vários repositórios também tem isso,

  
  

### **00:07:25**

  

**Henrique Luiz Sousa:** О.

**Luiz Morais:** pega, mas eu pesquisei que tem algumas coisas que ele tá realmente consumindo mais também.

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** Toque

**Luiz Morais:** Eu até entrei no pessoal aqui, horas que estourou. Tô usando até o pessoal aqui. Mas

**Henrique Luiz Sousa:** E e quando acaba o cloud,

**Gustavo Akira Uekita:** Nice.

**Henrique Luiz Sousa:** você você tá usando copilot

**Luiz Morais:** lá,

**Henrique Luiz Sousa:** também?

**Luiz Morais:** rapaz,

**Thiago Lobo da Silva:** A gente não pai

**Luiz Morais:** eu prefiro usar o meu pessoal do que o compai. O compil também ler para até passar o contexto de novo.

**Henrique Luiz Sousa:** É.

**Luiz Morais:** O cloud só faço barra login e sigo a vida.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** Tá.

**Luiz Morais:** como eu nem não uso o pessoal 100%, acaba sendo melhor e mais rápido do que ficar tentando migrar contexto pro

**Henrique Luiz Sousa:** Tá? Eh,

**Luiz Morais:** copilot.

**Henrique Luiz Sousa:** se o seu tá acabando sempre, eh, abre um chamado para pegar a licença do uma licença que tem mais tokens, tá? Então, a gente pode solicitar isso. Eh, aí eles vão analisar, claro, o consumo, mas se tá acabando bastante, faz bastante sentido você se você já abrir, tá?

  
  

### **00:08:25**

  

**Luiz Morais:** Boa. Eu tenho até essa justificativa que eu tô atuando agora em mais repositórios, o que naturalmente vai consumir mais tokens.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** parte só isso.

**Gustavo Akira Uekita:** Eh, da minha parte, eh, eu tô esperando o pessoal fazer o code review da adição na emissão dos eventos para o orquestrador da CAP e do BR Scan, tá?

**Henrique Luiz Sousa:** Оп.

**Gustavo Akira Uekita:** Eu também já aproveitei e fiz uma um fix que eu percebi que teria que fazer para a gente ignorar quando o que o resultado Yeah. não tiver o PF verify doc, que antes era obrigatório, agora é opcional, né? Agora a gente tem tantos eventos de documentoscopia quanto de verify AI pela

**Henrique Luiz Sousa:** F.

**Gustavo Akira Uekita:** CAP. Eh, percebi também que eu vou ter que fazer mais um iners lá em 10 para adicionar documentoscopia lá dentro, né, para eles filtrarem de forma correta, para disponibilizarem pro crio. Já vou, já tô fazendo essa parte do inerce. Eh, também tô já fazendo a parte do monitor dashboard. Já criei os tantos monitores da CAF e o dashboard da CA, os recursos da CAF também pra gente verificar essa parte.

  
  

### **00:09:39**

  

**Gustavo Akira Uekita:** E me certifiquei que em document manager a gente já tá verificando por provider, então não vai ter problema. Eu não teria modificações naquele dashboard. Beleza? Além disso, tive fiz algumas verificações de PF do principalmente do Gabriel e estou também fazendo alguns apoios para pro pessoal lá em Widgets quando precisa, OK?

**Henrique Luiz Sousa:** Beleza.

**Thiago Lobo da Silva:** Boa.

**Henrique Luiz Sousa:** Так.

**Luiz Morais:** О.

**Thiago Lobo da Silva:** Eu tô subindo agora o que falta de basicamente de interface, né? Os esquemas por trás já foram eh mergeados. Eu tô testando agora o a interface do card e o preenchimento dele ao carregar da página, né? com a renda já estimada do do cliente que Persons. E o que faltaria é ter eh já tá em draft, né, esse PR do card, mas faltaria só dividir lá a seleção dos motivos de pendência ou reprovação. Eh, mas aí se for o caso, eu quero terminar isso hoje o máximo possível, mas se for o caso, eu fico e até final de semana para conseguir terminar essas tarefas, tá? para segunda-feira tá pronto, mas eu vou focar bastante aqui

  
  

### **00:11:01**

  

**Henrique Luiz Sousa:** Boa.

**Thiago Lobo da Silva:** hoje.

**Henrique Luiz Sousa:** Eh, você eh desculpa.

**Thiago Lobo da Silva:** De uma atrasadinha ou pode

**Henrique Luiz Sousa:** É, não cortou. Cortou.

**Thiago Lobo da Silva:** falar.

**Henrique Luiz Sousa:** Não entendi o que você falou.

**Thiago Lobo da Silva:** Não, eu falei que deu uma atrasadinha nos nos reviews ontem,

**Henrique Luiz Sousa:** Hum.

**Thiago Lobo da Silva:** mas tá tudo

**Henrique Luiz Sousa:** Ah, beleza. É, é mais para para entender ali.

**Thiago Lobo da Silva:** certo.

**Henrique Luiz Sousa:** Você acredita que entre entre hoje e segunda-feira você já consegue fechar esse esse

**Thiago Lobo da Silva:** Uhum.

**Henrique Luiz Sousa:** esse Boa, boa. Não, beleza, cara. Beleza. Eh, vou bater um papo depois com o Ronaldo. Eu tinha, eu havia entendido que, eh, a mais crítica era a entrega do Luís de hoje e que a sua poderia entrar na no começo da semana que vem também, mas eu vou só pegar com ele se teve alguma atualização e aí qualquer coisa a gente fala à tarde, tá? Mas pode seguindo com as suas atividades.

**Thiago Lobo da Silva:** Não. Mais tranquilo, qualquer coisa eu fico mais aí.

  
  

### **00:11:57**

  

**Luiz Morais:** Oh.

**Thiago Lobo da Silva:** de bom.

**Luiz Morais:** M. Eu já provei o PR lá, Thaagão.

**Thiago Lobo da Silva:** Uhum. Mergi aí. Valeu.

**Luiz Morais:** Agora faltando. Janejou já aprovou também. Nossa.

**Thiago Lobo da Silva:** Não.

**Luiz Morais:** Pós dele, pessoal. Acho que não, né?

**Gustavo Akira Uekita:** Não, eu só preciso de à tarde, provavelmente quando passar os PRs, eu vou precisar que alguém me ajude com a o a flag em stage para mim testar a parte da caixa. Aí, provavelmente,

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** já que o Henrique ou Henrique ou Luía,

**Thiago Lobo da Silva:** Ja.

**Gustavo Akira Uekita:** eu vou chamar um dos dois para ver quem pode me ajudar.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Ah,

**Henrique Luiz Sousa:** Manda no Trust Devs quem quem pegar primeiro faz,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** é quem pegar primeiro.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Tomara que eu já esteja com resolvido lá, tá? Só matando os PR.

**Gustavo Akira Uekita:** Bum.

**Luiz Morais:** Os PR tá tudo em draft já em stage já.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** É só teste validação mesmo que eu tô fazendo aqui. Mas vai precisar de mais um PR. Tomara que tenha sorte aí que vai. OK.

**Henrique Luiz Sousa:** Boa. Bom. Beleza, gente. Valeu.

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Pessoal,

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** bom dia e bom trabalho.

**Henrique Luiz Sousa:** Bom dia,

**Luiz Morais:** Bom dia,

**Henrique Luiz Sousa:** galera.

**Luiz Morais:** bom trabalho.

**Thiago Lobo da Silva:** Yeah.

  
  

### **A transcrição foi encerrada após 00:13:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
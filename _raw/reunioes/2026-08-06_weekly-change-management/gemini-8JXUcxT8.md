# **ð Observações**  

 ago. 6, 2026

## **Weekly - \[Change Management\]**

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Ariel Kauan~~](mailto:ariel.souza@creditas.com)

Anexos [Weekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=ZGZ0dXRmZG1yNGlpb3VrOXVzNzlscjJlOHJfMjAyNjA4MDZUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?usp=drive_web&tab=t.s29g5xwurj6g) 

  
  

### **Resumo**

Reunião de alinhamento sobre a Gestão de Mudanças com foco em escalabilidade e ajustes operacionais necessários.  
  
**Contexto do GEMUD**  
O processo de Gestão de Mudanças foi acelerado devido a exigências do Banco Central. O novo fluxo utiliza o PR Analyzer para garantir conformidade técnica.  
  
**Ajustes e Gargalos**  
Foi identificado que a exigência de 2 revisões por pares é inviável para times pequenos. A decisão tomada foi reduzir a exigência para 1 revisão de par.  
  
**Desafios de Delegação**  
A ausência de gestores trava o fluxo, exigindo a criação de mecanismos de delegação. O foco é desenhar processos escaláveis e eficientes para toda a empresa.

  
  

### **Próximas etapas**

  - \[Julia Campos Torres Lage\] Comunicar Processo Benefícios: Enviar para Leandro as orientações sobre o fluxo de mudanças adotado pela equipe de benefícios. Acionar Rodrigo pelo Slack caso ocorram dúvidas durante esse processo.
  - \[Julia Campos Torres Lage\] Expandir Escopo GEMUD: Incluir no projeto de Gestão de Mudanças a discussão sobre processos para infraestrutura e ferramentas externas. Abordar mudanças que não fazem parte do fluxo padrão de desenvolvimento de software.
  - \[Julia Campos Torres Lage\] Solicitar Ajuste Revisão: Abrir um chamado para alterar a obrigatoriedade no fluxo de aprovação de uma revisão de código para uma única revisão por par.
  - \[Jefferson Schwantes\] Implementar Revisão Analisador: Coordenar a execução técnica da alteração da regra de revisão dentro da ferramenta Pull Request Analyzer.
  - \[Julia Campos Torres Lage\] Criar Fluxo Delegação: Investigar soluções para delegar aprovações em situações de ausência ou férias dos responsáveis. Avaliar a utilização de formulários e a gestão via sistema de acesso para viabilizar essa funcionalidade.
  - \[Julia Campos Torres Lage\] Analisar delegação: Avaliar possibilidades tecnicas para resolver o processo de escolha de grupos de acesso.
  - \[Julia Campos Torres Lage\] Desenvolver pares: Trabalhar na definicao dos pares visando simplificar o fluxo de controle.
  - \[O grupo\] Levantar sugestoes: Pesquisar opcoes para a implementacao eficiente do sistema solicitado.
  - \[O grupo\] Estressar Hback: Testar e validar o modelo customizado durante a proxima semana.

  
  

### **Detalhes**

  - **Abertura e Contexto Pessoal**: Rodrigo Silva De Carvalho, Julia Campos Torres Lage e Jefferson Schwantes realizaram uma abertura informal, conversando sobre suas localizações geográficas e experiências profissionais anteriores, incluindo menções ao Banco BS2 ([00:00:11](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.kz3alwpm18xd)).
  - **Objetivo da Reunião e Contexto de Gestão de Mudanças**: Julia Campos Torres Lage e Rodrigo Silva De Carvalho retomaram a pauta de reuniões após o período de férias, contando com a participação de Jefferson Schwantes, que busca alinhar a gestão de mudanças com iniciativas de observabilidade e gestão de incidentes ([00:03:44](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.lrxiv0xtrn2x)). Rodrigo Silva De Carvalho explicou que o processo atual de Gestão de Mudanças (GEMUD) foi acelerado após uma solicitação do Banco Central (BACEN) em janeiro, referente a uma divergência em relatórios contábeis (CADOC) que expôs a vulnerabilidade do processo anterior, que era apenas um registro minimalista no Jira sem aprovação formal de liderança ([00:05:35](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.mmckjzmr8hsv)).
  - **Desenvolvimento e Expansão do Processo GEMUD**: Rodrigo Silva De Carvalho detalhou a construção de um novo fluxo utilizando o PR Analyzer, que implementa aprovações e guardrails necessários, substituindo o modelo anterior ([00:08:16](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.ljoebzzdv196)). O processo foi validado com um piloto na SCD (Banking) e está sendo estendido para outros repositórios, visando uma implementação gradual que evite fricção excessiva com as tribos, com o objetivo de escalar o modelo para toda a Creditas futuramente ([00:09:26](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.ndoy3v599nto)).
  - **Escopo de Mudanças de Infraestrutura**: Jefferson Schwantes trouxe à tona a necessidade de incluir mudanças de infraestrutura, rede e ferramentas corporativas no escopo de gestão de mudanças, além do foco atual em software ([00:11:54](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.wivqlgj50qx)). Julia Campos Torres Lage e Rodrigo Silva De Carvalho confirmaram que o tema é conhecido e relevante, citando casos anteriores como as atualizações do Slack e do ARP, e que, embora o foco inicial fosse atender ao regulatório, a expansão para esses tipos de mudança é um próximo passo planejado ([00:12:49](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.yldcm0q1i830)).
  - **Status do Fluxo de Aprovação e Necessidade de Contingência**: Rodrigo Silva De Carvalho informou que o processo está funcionando conforme o previsto, mas identificou um gargalo operacional: quando aprovadores das camadas STF e EL estão ausentes ou de férias, não há um mecanismo de substituição, deixando o processo travado ([00:14:54](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.4zephu2adruv)). Foi discutida a necessidade de criar um fluxo de delegação para que outros aprovadores possam atuar em situações de contingência ([00:16:59](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.ev7kwub9u4bk)).
  - **Revisão da Quantidade de Pares em Pull Requests**: Rodrigo Silva De Carvalho observou que a exigência de duas revisões por pares é inviável para times menores, compostos por apenas duas ou três pessoas ([00:17:45](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.oqlqgthasejq)). O consenso entre Rodrigo Silva De Carvalho e Julia Campos Torres Lage é que reduzir a exigência para apenas uma revisão de par é suficiente, visto que as alterações ainda passam por uma camada de aprovação da liderança ([00:18:57](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.nb673vqebsdf)).
  - **Implementação Técnica da Alteração de Revisões**: Julia Campos Torres Lage, Jefferson Schwantes e Rodrigo Silva De Carvalho discutiram a execução técnica para reduzir a exigência de revisões no PR Analyzer ([00:20:01](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.dt4mksn9y4so)). Foi decidido que o time abrirá um ticket para solicitar que Rafa, ou o responsável técnico pertinente, realize o ajuste nas configurações do PR Analyzer no GitHub ([00:20:57](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.vkp6dh9nvrt)).
  - **Fluxo de Delegação de Aprovadores**: Rodrigo Silva De Carvalho propôs o estabelecimento de um fluxo de "atribuidor" de aprovações, permitindo que gestores solicitem formalmente substitutos durante períodos de ausência ([00:23:34](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.2wj83dqf0q0x)). A discussão envolveu a necessidade de garantir que o processo seja documentado e eficiente, evitando sobrecarga operacional ([00:24:49](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.iefzihvm5oif)).
  - **Desafios da Gestão de Grupos no GitHub**: O grupo debateu as dificuldades de gerenciar permissões no GitHub, já que os grupos de aprovação são estruturados por tribos ou repositórios, o que torna a inclusão manual de substitutos complexa e passível de erros ([00:27:13](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.jj7a5nz4zkpx)). Matheus Albarello ressaltou que o processo precisa ser eficiente e não "artesanal", para evitar um overhead operacional desnecessário ([00:32:07](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.bejfimiredz2)).
  - **Escalabilidade e Próximos Passos**: Matheus Albarello enfatizou a importância de desenhar um processo que seja escalável para toda a Creditas, mitigando riscos de segurança e conformidade ao evitar disparidades entre as áreas da companhia ([00:36:28](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.hfwq1j7nvy2r)). Julia Campos Torres Lage concluiu a reunião definindo que, para a próxima semana, trabalharão na implementação da redução de pares e continuarão a avaliar soluções para o fluxo de delegação de aprovações ([00:37:36](https://docs.google.com/document/d/1iofycTC7NfQZ_o8WxYeA5MMbIR2Gw20sBu98JXUcxT8/edit?ouid=108913238464406425154#heading=h.fsgelck5npwr)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=78XOvMDJrPp4FxDrgmyZDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 6, 2026

## **Weekly - \[Change Management\] - Transcrição**

### **00:00:11**

  

**Rodrigo Silva De Carvalho:** Olá.

**Julia Campos Torres Lage:** Igo, tudo bem?

**Rodrigo Silva De Carvalho:** E aí, você

**Julia Campos Torres Lage:** Ô, viajei,

**Rodrigo Silva De Carvalho:** viajou?

**Julia Campos Torres Lage:** fui para, fiquei uma semana lá e minha família em casa lá e aí depois eu voltei, fiquei uns dias em casa e depois fui pro meu pai. Meu pai mora em Patino.

**Rodrigo Silva De Carvalho:** Patingar.

**Julia Campos Torres Lage:** Aí

**Rodrigo Silva De Carvalho:** Você tem sotaque mesmo.

**Julia Campos Torres Lage:** é,

**Rodrigo Silva De Carvalho:** Eu fiquei de perguntar e não perguntei depois. Você fica em BH.

**Julia Campos Torres Lage:** eu fico em BH. É,

**Rodrigo Silva De Carvalho:** BH fica em São Paulo.

**Julia Campos Torres Lage:** você fica onde? Em São Paulo

**Rodrigo Silva De Carvalho:** Aham.

**Julia Campos Torres Lage:** mesmo.

**Rodrigo Silva De Carvalho:** Mas eu viajava muito para BH porque eu trabalhava no banco BS2.

**Julia Campos Torres Lage:** Ah, conheço demais.

**Rodrigo Silva De Carvalho:** Não sei se você conhece.

**Julia Campos Torres Lage:** Eu tenho uma amiga que já trabalha lá.

**Rodrigo Silva De Carvalho:** Ah, já trabalhou.

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** Quem quem que era? Só para ver se é da minha época.

**Julia Campos Torres Lage:** ela chama Rafaela Vidot. Ela tem uma mecha branca no cabelo assim, ó.

  
  

### **00:01:12**

  

**Rodrigo Silva De Carvalho:** Não, acho que não é da minha época não.

**Julia Campos Torres Lage:** Natural.

**Rodrigo Silva De Carvalho:** Acho que não. Pois é.

**Julia Campos Torres Lage:** tem bastante

**Rodrigo Silva De Carvalho:** Trabalhava, trabalhava lá antes de vir para cá,

**Julia Campos Torres Lage:** tempo.

**Rodrigo Silva De Carvalho:** inclusive. E aí eu viajava sempre, né, quase todos os meses, ou pelo menos mês sim, mês não. Tava lá porque a matriz é lá. E eu gosto muito de BH, né? BH,

**Julia Campos Torres Lage:** É nós.

**Rodrigo Silva De Carvalho:** BH é tipo São Paulo. É tipo São Paulo, só que com o povo mais educado,

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** mais mais boêmio, menos corrido.

**Julia Campos Torres Lage:** realmente quando eu entrei na Creditas

**Rodrigo Silva De Carvalho:** É tipo isso

**Julia Campos Torres Lage:** no primeiro dia que eu fui no Impéal,

**Rodrigo Silva De Carvalho:** assim.

**Julia Campos Torres Lage:** aí o pessoal você é mineira. Eu é aí eu entro no táxi, saindo do aeroporto, cara, você é de Minas, né? Eu é do bom dia,

**Rodrigo Silva De Carvalho:** Ah, é inconfundível.

**Julia Campos Torres Lage:** a pessoa já sabe.

**Rodrigo Silva De Carvalho:** É

  
  

### **00:02:00**

  

**Julia Campos Torres Lage:** Mas é, eu gosto muito de BH também.

**Rodrigo Silva De Carvalho:** inconfund.

**Julia Campos Torres Lage:** Mas eu eu é São Paulo é complicado. O trânsito de São Paulo me surpreendeu demais. As pessoas, eu até entendo que as pessoas são mais estressadas, que é de enlouquecer mesmo.

**Rodrigo Silva De Carvalho:** É, é muito difícil, muito difícil. A vida aqui é bem difícil assim, na verdade, né? Tem um lado muito positivo, tem muita oportunidade, as coisas estão muito de fácil acesso aqui, mas São Paulo tem isso, né? é trânsito é caro, eh, não é seguro. Então, para ter isso, para morar num lugar que você não pegue tanto trânsito, para morar num lugar mais seguro, é tudo muito caro, o custo de vida fica alto.

**Julia Campos Torres Lage:** Mas é daí mesmo Ah,

**Rodrigo Silva De Carvalho:** Sou daqui.

**Julia Campos Torres Lage:** é porque eu achei que você era até de outro de outro lugar assim que você tem um que às vezes eu achei parecido com daí é do sul, né? Então é de Curitiba,

**Rodrigo Silva De Carvalho:** Eh,

**Julia Campos Torres Lage:** eu acho.

**Rodrigo Silva De Carvalho:** Curitiba, quem tá no sul, Jefferson, né? Jefferson tá no sul.

  
  

### **00:02:58**

  

**Rodrigo Silva De Carvalho:** Yeah.

**Jefferson Schwantes:** Tô em Porto Alegre. Aham.

**Julia Campos Torres Lage:** É,

**Jefferson Schwantes:** Porto Alegre.

**Julia Campos Torres Lage:** é por aí. Aí demora por aí também.

**Jefferson Schwantes:** A a ida é a ida é a ida Curitiba e a Fabrícia Porto Alegre também.

**Julia Campos Torres Lage:** A fá e é,

**Jefferson Schwantes:** É isso

**Rodrigo Silva De Carvalho:** Ah, é

**Julia Campos Torres Lage:** eu lembro que é próximo.

**Jefferson Schwantes:** aí.

**Julia Campos Torres Lage:** Boa.

**Rodrigo Silva De Carvalho:** verdade.

**Julia Campos Torres Lage:** É, mas é mineira mesmo. Mas e por mais incrível que pareça, eu sou uma mineira que não come eh queijo puro assim,

**Rodrigo Silva De Carvalho:** Não, isso não faz o menor sentido,

**Julia Campos Torres Lage:** igual por parte queijo e e toma café.

**Rodrigo Silva De Carvalho:** né? Primeiro que não comeijo,

**Julia Campos Torres Lage:** Porque eu não tomo café.

**Rodrigo Silva De Carvalho:** você não toma café,

**Julia Campos Torres Lage:** Não tomo café.

**Rodrigo Silva De Carvalho:** mas não toma porque não gosta porque

**Julia Campos Torres Lage:** Não é meu paladar? É. Não, não é meu paladar. Eu já tentei,

**Rodrigo Silva De Carvalho:** Ah,

**Julia Campos Torres Lage:** tá? E gostaria muito de aprender a tomar café, inclusive, mas não é uma prática que eu aprendi.

  
  

### **00:03:44**

  

**Rodrigo Silva De Carvalho:** nossa, quando você soltou um nu várias vezes, eu falei: "Ah, é de BH,

**Julia Campos Torres Lage:** Outro dia com você no chat,

**Rodrigo Silva De Carvalho:** é de BH".

**Julia Campos Torres Lage:** eu dei eu eu falei uma expressão que eu esqueço que as pessoas não são de mim. E aí eu falei para você assim: "Não, mas calma, porque eu tava te respondendo item aí". Mas não era aí você me mandou:

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** "Mas eu tô calma". Eu pensei, ai s mas

**Rodrigo Silva De Carvalho:** É, mas eu

**Julia Campos Torres Lage:** boa.

**Rodrigo Silva De Carvalho:** entendi.

**Julia Campos Torres Lage:** Ô, então, eh, não sei se acho que durante minhas férias não teve essa reunião, né? Eu vi sua nota na

**Rodrigo Silva De Carvalho:** Não, a gente tinha feito esse combinado, né, que retomaria no seu retorno.

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** Então, estamos retomando hoje.

**Julia Campos Torres Lage:** Boa. Beleza. Eh, você quer contextualizar o Jeferson assim para trazer ele para pagamos ou não sei, Jef, se de repente você teve a oportunidade de conversar com o Mateus e ele

**Jefferson Schwantes:** Não,

**Julia Campos Torres Lage:** te

**Jefferson Schwantes:** na verdade eu acho que o Rafa tava mais participando aqui,

  
  

### **00:04:35**

  

**Rodrigo Silva De Carvalho:** Так.

**Jefferson Schwantes:** representando Foundation. Hoje, especificamente,

**Julia Campos Torres Lage:** Uhum.

**Jefferson Schwantes:** ele tá ele tá um pouco mais ausente. E aí eu eh intencionalmente vim para participar aqui, tá? Mas eu não quero tumar a agenda também.

**Julia Campos Torres Lage:** Ah, legal.

**Jefferson Schwantes:** Eu quero mais eh entender porque esse esse tema de de gestão e mudanças conecta com muitas outras coisas que a gente vem falando aí, né, Rodrigo, de observabilidade, gestão de incidente, pósmem.

**Rodrigo Silva De Carvalho:** Sei.

**Jefferson Schwantes:** Eh, então eu tô aqui mais para tentar conectar com as outras coisas que eu também tô puxando aqui com o time,

**Julia Campos Torres Lage:** Tá

**Jefferson Schwantes:** tá?

**Rodrigo Silva De Carvalho:** Ach,

**Julia Campos Torres Lage:** bacana.

**Rodrigo Silva De Carvalho:** acho que acho que vale a pena dar um pouco de contexto até para falar em que momento a gente tá.

**Jefferson Schwantes:** Uhum. Boa.

**Rodrigo Silva De Carvalho:** essa discussão toda sobre gestão de mudança, assim, até onde eu entendi, né, é uma discussão que ela antecede a nossa chegada aqui, que eu sei que você também eh a sua jornada é relativamente recente. Houve algumas tentativas de iniciar um processo de mudança mesmo. E aí o que se existia até pouco tempo era um processo minimalista, digamos assim.

  
  

### **00:05:35**

  

**Rodrigo Silva De Carvalho:** existia ali um registro no Gira, o vínculo com os com os PRs e tudo mais, mas não tinha aprovação de nenhuma camada de liderança.

**Julia Campos Torres Lage:** M.

**Rodrigo Silva De Carvalho:** O que tinha eram os reviews, né, a nível de código mesmo dos pares, dos engenheiros e a vida seguia. Até então não tinha acontecido nenhum problema, nenhum acionamento de nenhuma eh entidade. externa até janeiro. Janeiro, nós tivemos um ofício do Bassem diante de um relatório contábil que a gente reporta, que são os cadocs, de uma divergência que existia. Eh, essa esse apontamento foi feito pelo Bassé em novembro, dezembro, se eu não me engano, sobre a irregularidade no relatório. Aí foi corrigido o relatório, eh, foi reprocessado, foi enviado para o Bassem. Fala aí, Mateus.

**Matheus Albarello:** Boa tarde,

**Rodrigo Silva De Carvalho:** E aí em janeiro eles receberam, né, o relatório corrigido e aí eles fiz lançaram um ofício pra gente dizendo legal, importante saber que foi corrigido, mas o que que vocês estão fazendo ou quais são os seus processos para garantir que isso não aconteça mais. E apesar do problema não ter sido necessariamente ocasionado por uma implementação de um engenheiro ou qualquer coisa parecida, o que a gente percebeu é que o processo inteiro, não só na engenharia, era extremamente vulnerável.

  
  

### **00:07:01**

  

**Rodrigo Silva De Carvalho:** Não existia uma validação contábel, o complice não fazia nenhuma validação, fazia minimamente para ver se passava pelo validador do próprio Bassen, mas a consistência dos dados que estavam no relatório não eram validad. Então, a gente precisou criar um comitê e discutir quais seriam as ações ou os desdobramentos de cada uma das áreas para colocar dentro da resposta para o ofício e se comprometer com uma data de resolução desses processos. Então, todo mundo se desdobrou, né? eh contabilidade, compli todo mundo. E aí a gente aqui como engenharia não foi diferente. Quando a gente começou a rastrear qual foi a correção aplicada, Jefferson, para aquela correção do relatório, a gente chegou em cards que não tinham nada escrito, só para você ter uma ideia. Então, daria para saber o que tinha sido feito se a gente, né, fosse fazer um fuscano código que foi implementado naquela PR e assim por diante. Mas nem a solicitação que deveria vir de uma área regulada, sei lá, contabilidade ou complice, com a necessidade de uma implementação de ajuste no relatório, não dava para traquear.

**Julia Campos Torres Lage:** F.

**Rodrigo Silva De Carvalho:** E aí foi que a gente entendeu que o processo de Gemud era extremamente vulnerável, né?

  
  

### **00:08:16**

  

**Rodrigo Silva De Carvalho:** Ele tinha ali um registro mínimo, mas não tinha as garantias necessárias que respondiam as perguntas da auditoria. Aí a gente, eu, Júlia, a galera aqui entramos nessa saga de como é que a gente constrói um modelo que não injece, porque acreditas tem um um uma flexibilização, há uma velocidade, há um mindset de de startup e tudo mais, mas como é que a gente garante minimamente um processo de requisição, uma aprovação, um eventual plano de rollback e assim por diante? E aí passamos semanas aqui discutindo. Inicialmente a gente foi para uma abordagem no Gira, acho que muito envieszado por outras casas que a gente passou e tudo mais.

**Matheus Albarello:** M.

**Rodrigo Silva De Carvalho:** E aí quando o Rafael entrou aqui com a gente,

**Matheus Albarello:** Так.

**Rodrigo Silva De Carvalho:** ele expandiu assim nosso horizonte e sugeriu por que que a gente não olha para as ferramentas que a gente já tem. Foi onde surgiu a sugestão de fazer todo o fluxo dentro do do analizer mesmo,

**Julia Campos Torres Lage:** Sì.

**Rodrigo Silva De Carvalho:** garantindo as aprovações, os guardios e tudo mais, mas seguindo um fluxo que a gente já tá habituado, né? aprovação de PR não geral. E aí foi isso.

  
  

### **00:09:26**

  

**Rodrigo Silva De Carvalho:** E aí a gente foi construindo em cima do PR Analyer, colocando os guardios necessários. Então, há um grupo de aprovadores para mudanças normais, há um grupo de aprovadores para emergenciais. Emergencial requer um link de BOP. Eh, o revert a gente garante que tá voltando para para mim. Só o que só o perk fato, o artefato, então há uma garantia mínima desse rback defult. Eh, a gente validou os grupos de aprovadores, então eu tentei aprovar uma normal, por exemplo, e eu não tô nesse primeiro grupo, nesse primeiro escalão de aprovação. Não passou. O meu liderado, o EL tentou aprovar uma uma emergencial, por exemplo, não passou. Então a gente fez um checklist, bateu se todos os guard reis que a gente tinha estabelecido estavam funcionando e no que a gente se comprometeu a fazer numa primeira fase, tá entregue. Nós fizemos o piloto com uma com um repositório ali na SCD e aí depois do piloto a gente estendeu

**Julia Campos Torres Lage:** Угу.

**Rodrigo Silva De Carvalho:** para todos os repositórios da SCD que estão dentro da estrutura de banking ali, né, no catal de banking. Aí a gente já começou a dar alguns passos porque tem outros repositórios que estão na SCD que é lá do cartão de benefícios.

  
  

### **00:10:42**

  

**Rodrigo Silva De Carvalho:** Então, a gente já começou junto com a Júlia aqui trocar uma ideia com o time, apresentar qual é o processo, sugerir o piloto com um repositório para depois expandir. E aí o que a gente discutiu aqui em todos os fóruns e foi unânime é esse processo ele pode ser desdobrado para toda acredita-se, né? A gente tá fazendo agora, amadurecendo, entendendo as possibilidades de melhoria, mas nada impede de rola para toda a companhia. Vai gerar algumas discussões eventualmente? Sim, né? Entra um fluxo de aprovação, coisa que não existia. Isso nos traz outras reflexões, né? Mas eu entendo que isso é necessário, por isso que a gente tá, principalmente a Júlia, tomando o cuidado de fazer isso de maneira gradual, com os times, com as tribos e assim por diante, para não gerar uma fricção muito grande com todo mundo.

**Jefferson Schwantes:** Não, perfeito. Obrigado pelo pelo contexto. Tá tá super claro e eh já tem uma bela evolução aqui,

**Matheus Albarello:** Так.

**Jefferson Schwantes:** né, falando de acho que do ciclo todo de desenvolvimento de software. E aí, dúvida minha que e aí imagino que que não tenho entrado nesse ponto, mas eu acho que é é a provocação que inclusive em outras agendas a gente tem falado.

  
  

### **00:11:54**

  

**Jefferson Schwantes:** Eh, outros tipos de mudança, né? Pô, eh, a gente tem um exemplo aqui, A gente tá trabalhando uma mudança de eh infraestrutura, né? Pô, como é que hoje a gente registra uma mudança desse tipo? Como é que a gente dá clareza, visibilidade daquilo que é o plano, daquilo que é o rollback, né? Então, outros tipos de mudança aí falando muito mais eh de infraestrutura, de rede, enfim. Mas a gente também precisa olhar para isso, né? Mas eu eu entendi que o trabalho de vocês aqui tá muito focado aqui no no contexto de de software e a gente já aproveitar o P requestalizer aqui e evoluir colocando os controles e depois rolar outando aqui eh conforme faz sentido paraas squads, né, trazendo essa discussão,

**Julia Campos Torres Lage:** Isso.

**Rodrigo Silva De Carvalho:** Eh

**Jefferson Schwantes:** né?

**Julia Campos Torres Lage:** Ô Jeferson, só acrescentar sobre esse tema, eh, isso sim é um,

**Jefferson Schwantes:** Uhum.

**Julia Campos Torres Lage:** essa questão sobre mudanças eh de infraestrutura, por exemplo,

**Jefferson Schwantes:** Uhum.

**Julia Campos Torres Lage:** é algo que a gente já entendeu e até levantou na época que foi implementado o ARP. Eh, mas com essa questão do Banco Central ter identificado eh sobre o relatório do CADOX e tudo,

  
  

### **00:12:49**

  

**Jefferson Schwantes:** Угуm.

**Julia Campos Torres Lage:** a gente entendeu que naquele momento a prioridade era fazer essa melhoria dentro do processo de eh mudanças de software, tá? Mas eh não descartamos, né? E até vou anotar aqui isso mesmo, que é um próximo passo aí do do projeto de GEMUD, a gente sim eh inclui uma discussão para mudanças que não sejam desse fluxo

**Jefferson Schwantes:** Uhum.

**Julia Campos Torres Lage:** de CD, né, código, enfim.

**Jefferson Schwantes:** Perfeito.

**Rodrigo Silva De Carvalho:** inclusive soluções que não são da própria Creditas,

**Jefferson Schwantes:** Perfeito.

**Rodrigo Silva De Carvalho:** né?

**Julia Campos Torres Lage:** Угуm.

**Rodrigo Silva De Carvalho:** uma atualização de uma ferramenta corporate ou coisa do tipo. Eu me lembro que quando eu cheguei,

**Jefferson Schwantes:** Sim,

**Rodrigo Silva De Carvalho:** acho que a gente tava em vias de ou tava fazendo uma atualização do Slack, por exemplo, lembro que uma galera ficou sem histórico e tudo mais e e e apesar acho que da

**Jefferson Schwantes:** sim. Sim.

**Rodrigo Silva De Carvalho:** Fabrícia ter comunicado isso no BPM, que eu me lembro que ia rolar,

**Jefferson Schwantes:** Uhum.

**Rodrigo Silva De Carvalho:** parece que saiu do previsto, demorou,

**Jefferson Schwantes:** Sim.

**Rodrigo Silva De Carvalho:** sei lá,

**Jefferson Schwantes:** Invadiu a janela.

**Rodrigo Silva De Carvalho:** quatro ou cinco dias a mais.

  
  

### **00:13:51**

  

**Jefferson Schwantes:** Acabou. Exato. Foi isso. Foi isso

**Julia Campos Torres Lage:** É, esses foram alguns casos levantados foi ess do SLEC e também o do ARP também foram casos mencionados que a gente

**Rodrigo Silva De Carvalho:** Justo.

**Jefferson Schwantes:** mesmo.

**Julia Campos Torres Lage:** tem ali oportunidade de melhoria nesse fluxo, pensando em em infraestrutura e outros softwares, mas não foi uma prioridade, visto que a gente precisava atender

**Jefferson Schwantes:** Regulatório, né? Regulatório tem tem mais prioridade.

**Rodrigo Silva De Carvalho:** É,

**Julia Campos Torres Lage:** Isso,

**Rodrigo Silva De Carvalho:** esse tinha data limite, né?

**Jefferson Schwantes:** Sim, sim.

**Rodrigo Silva De Carvalho:** Era junho e a gente tinha que correr atrás.

**Julia Campos Torres Lage:** isso,

**Jefferson Schwantes:** Não, super super compreensivo.

**Julia Campos Torres Lage:** isso. Beleza. Eh, tá. Ô, Rodrigo, eu queria eh entender com você porque assim, a ideia agora a gente falar eh dois pontos, né? um que já startamos para conversar com o time de benefício. Então eu vou mandar pro Leandro lá o que ele precisa levantar qualquer dúvida eu te aciono no Slack. Acho que é bem tranquilo, porque a gente já fez o processo com você. E outra eu queria entender das melhorias, né?

  
  

### **00:14:54**

  

**Julia Campos Torres Lage:** a gente tá tá buscando aí implementar outras melhorias e pensar no que a gente precisa. processo. Eu queria saber como foi esse tempo aí que vocês estão com o fluxo rodando, se entende que tá tudo ok ou se, enfim, surgiu algumas coisas, você mencionou na agenda mais cedo e eu queria que você explicasse melhor o que que é, você entende que é mais prioritário pra gente poder pensar nessa semana aí, o que que a gente ataca e aí na próxima agenda a gente tem uma evolução em cima

**Rodrigo Silva De Carvalho:** Tá bom, combinado.

**Julia Campos Torres Lage:** disso.

**Rodrigo Silva De Carvalho:** Acho que são assim, primeiro que tem rodado muito bem, tá funcionando como a gente previu,

**Julia Campos Torres Lage:** Beleza?

**Rodrigo Silva De Carvalho:** as aprovações, os guardreios, ninguém tá conseguindo dar bypés em nada. Dois pontos que surgiram de dificuldades que apareceram no dia a dia mesmo. E e isso até tava previsto, né? a gente colocou como aprovadores no primeiro grupo EES e STF, que são as primeiras camadas de liderança. Então,

**Julia Campos Torres Lage:** Certo.

**Rodrigo Silva De Carvalho:** esses caras aprovam mudanças eh planejadas e não planejadas, né, que foi o que a gente estabeleceu.

  
  

### **00:15:49**

  

**Julia Campos Torres Lage:** Угу.

**Rodrigo Silva De Carvalho:** Apesar da gente não diferenciar muito hoje o que é planejado e não planejado, né? Talvez uma hora a gente precise usar para algumas aplicações que são mais críticas, algo do tipo, mas por enquanto a gente não usa, mas deixou a nomenclatura lá. E aí o que aconteceu foi que numa determinada situação a contingência de um é o outro, né? Então ou aprova ou L.

**Julia Campos Torres Lage:** Emerg.

**Rodrigo Silva De Carvalho:** E nessa situação o EL, o STF, perdão, estava de férias e o EL teve um problema pessoal e se ausentou. Então consequentemente não tinha ninguém para aprovar as mudanças. Esse foi o primeiro ponto. E aí já me veio na cabeça o fluxo de atribuidor de aprovações. Exatamente. Que aí nesse caso poderia, por exemplo, me atribuir como um aprovador e mesmo eu estando num segundo grupo, né, como como aprovador de emergenciais, eu poderia aprovar no lugar do Ivan como uma situação de contingência. Aí eu dei esse exemplo,

**Jefferson Schwantes:** ele como ele como teu reporte direto,

**Rodrigo Silva De Carvalho:** mas exatamente

**Jefferson Schwantes:** tu substituiria, né?

**Rodrigo Silva De Carvalho:** exato.

  
  

### **00:16:59**

  

**Rodrigo Silva De Carvalho:** Esse foi o primeiro cenário.

**Julia Campos Torres Lage:** Tá, só uma dúvida sobre esse cenário.

**Rodrigo Silva De Carvalho:** O segundo é

**Julia Campos Torres Lage:** É, mas você chegou a testar essa opção para poder seguir e

**Rodrigo Silva De Carvalho:** testei. Não, eu testei assim,

**Julia Campos Torres Lage:** funcionou.

**Rodrigo Silva De Carvalho:** eu estando só no segundo escalão de aprovadores, eu tentei aprovar no lugar dele, eu não consegui, eu não estava naquele grupo.

**Julia Campos Torres Lage:** Hum.

**Rodrigo Silva De Carvalho:** Então cabe o teste,

**Julia Campos Torres Lage:** Eu teria que estar nos dois.

**Rodrigo Silva De Carvalho:** né,

**Julia Campos Torres Lage:** É.

**Rodrigo Silva De Carvalho:** me colocar também no outro grupo para eu tentar aprovar e aí eu acredito que vai

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** passar,

**Julia Campos Torres Lage:** tá, tá.

**Rodrigo Silva De Carvalho:** mas não tem fluxo hoje para isso.

**Julia Campos Torres Lage:** Beleza.

**Rodrigo Silva De Carvalho:** Então não tava estabelecido,

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** a galera ficou meio perdida, a gente acabou resolvendo, pedindo ajuda do EL mesmo, ele deu um jeito lá, entrou e aprovou e aí a vida seguiu. Mas a gente se viu num fluxo sem escape assim nessa

**Julia Campos Torres Lage:** Sim.

**Rodrigo Silva De Carvalho:** situação. Outro é sobre o nível,

  
  

### **00:17:45**

  

**Julia Campos Torres Lage:** Beleza.

**Rodrigo Silva De Carvalho:** a quantidade na verdade de revisões. Nem todos os times t efetivo suficiente para ter duas revisões além do PR que foi feito. Porque tem time, por exemplo, que só tem duas pessoas. Quando a gente for rola isso para outras frentes e tudo mais, eu não sei se vale a pena a gente granularizar por estrutura de time ou algo parecido de alguma maneira, ou se a gente determina que só uma revisão de um par, no caso do engenheiro, seria o suficiente para a partir daí pegar a aprovação da liderança, porque, por exemplo, nesse nesse time que a gente tá executando o processo, são cinco engenheiros. Então, ter duas revisões é muito fácil, né? Eles tem oito grupos aqui, sinaliza ali que tem um PR aberto, alguém vai lá e revisa,

**Julia Campos Torres Lage:** Sim.

**Rodrigo Silva De Carvalho:** rapidamente supera os dois. Mas time com duas pessoas, isso é impraticável. E tem bastante cenário aqui de times com duas, no máximo três pessoas. É um time de três, mas se uma tiver de férias, a gente não faz de mood, por exemplo.

**Julia Campos Torres Lage:** Sim.

**Rodrigo Silva De Carvalho:** Não precisamos

**Julia Campos Torres Lage:** E mas aí você pensa da gente, por exemplo,

  
  

### **00:18:57**

  

**Rodrigo Silva De Carvalho:** pensar.

**Julia Campos Torres Lage:** se a gente fosse segregar nessa questão de de aprovação, a gente aplicar o eh explicar, a gente mudaria isso como um todo no fluxo, ou seja, até pros times que são maiores,

**Rodrigo Silva De Carvalho:** Eu

**Julia Campos Torres Lage:** a gente pediria um só. Ou você pensa em segregar hubos times ali, que esse eh esse repositório vai exigir uma aprovação só ou esse aqui pode exigir outras?

**Rodrigo Silva De Carvalho:** eu fiz esse exercício antes da gente falar e honestamente eu acho que mais uma revisão de par é o suficiente, até porque ainda vai passar pela aprovação de uma liderança também.

**Julia Campos Torres Lage:** Tá. Sim.

**Rodrigo Silva De Carvalho:** né?

**Julia Campos Torres Lage:** É, é, é. Tem um crio maior,

**Rodrigo Silva De Carvalho:** Então,

**Julia Campos Torres Lage:** né? De toda forma. Ao invés de ser um, seris pares, então ser um, porque pelo menos atende a todo mundo.

**Rodrigo Silva De Carvalho:** exato. E é um double check, né?

**Julia Campos Torres Lage:** Aham. Tá.

**Rodrigo Silva De Carvalho:** É um double check de um outro engenheiro e ainda tem a instância do líder aprovando, seja ele um STF ou um EL, que na grande maioria aqui os EL são extremamente técnicos também.

  
  

### **00:20:01**

  

**Rodrigo Silva De Carvalho:** Então, acho que pro nosso tamanho,

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** para nossa estrutura, uma revisão é o

**Julia Campos Torres Lage:** tá? Eh, para essa alteração da matriz de aprovação,

**Rodrigo Silva De Carvalho:** suficiente.

**Julia Campos Torres Lage:** eh, vocês, no caso, você ou alguém do seu time consegue abrir como um PR e aí vai só para pro, por exemplo, Rafa ou para alguém aplicar ou tem que ser o Rafa diretamente para fazer dentro do GitHub, por exemplo, vai ter que alterar lá,

**Rodrigo Silva De Carvalho:** Hum.

**Julia Campos Torres Lage:** né? Mas eu não sei se você consegue abrir um por request para pedir essa alteração lá.

**Rodrigo Silva De Carvalho:** Mas como assim? Acho que eu não

**Jefferson Schwantes:** É, eu eu acho que a J tá perguntando se eh a fazer esse ajuste no pull

**Julia Campos Torres Lage:** É porque a

**Rodrigo Silva De Carvalho:** entendi.

**Jefferson Schwantes:** request analyzer se é algo que o teu time faria e daí o Rafa faria aprovação.

**Julia Campos Torres Lage:** é no guit na

**Jefferson Schwantes:** Eu acho que eu acho que não,

**Julia Campos Torres Lage:** live.

**Jefferson Schwantes:** tá? Eu acho que seria algo que que o próprio Rafa puxaria no código do PQU

**Julia Campos Torres Lage:** Ah, beleza.

**Jefferson Schwantes:** analyzer.

**Rodrigo Silva De Carvalho:** Mas isso é dentro do request.

  
  

### **00:20:57**

  

**Julia Campos Torres Lage:** É, é isso mesmo que eu perguni.

**Rodrigo Silva De Carvalho:** analyzer ou do grupo? Acho que é do grupo, não. Ah,

**Julia Campos Torres Lage:** Então,

**Rodrigo Silva De Carvalho:** você tá falando do engenheiro ou tá falando do aprovador,

**Julia Campos Torres Lage:** eu não, não tô falando do aprovador,

**Rodrigo Silva De Carvalho:** da Câmara de Aprovador de liderança.

**Julia Campos Torres Lage:** da camada de aprovação, pra gente tirar os dois pares que tá lá e colocar um só,

**Rodrigo Silva De Carvalho:** Ah,

**Julia Campos Torres Lage:** fazer esse ajuste.

**Rodrigo Silva De Carvalho:** tá.

**Julia Campos Torres Lage:** Eu eu acredito que tem eh a minha dúvida é essa mesmo, J. Você entendeu?

**Rodrigo Silva De Carvalho:** Ah,

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** eu acho que a regra é a regra lá mesmo.

**Julia Campos Torres Lage:** eu acredito então que vai ter que ser o Rafa, né?

**Rodrigo Silva De Carvalho:** Eu acho que

**Jefferson Schwantes:** É,

**Rodrigo Silva De Carvalho:** sim.

**Julia Campos Torres Lage:** É

**Jefferson Schwantes:** é o o enforce deve tá no no P request analyzer.

**Rodrigo Silva De Carvalho:** Sim.

**Jefferson Schwantes:** A gente a gente vai ter que vai ter que pedir eh abrir um ticket aqui para para

**Julia Campos Torres Lage:** isso.

**Jefferson Schwantes:** atualizar para ajustar no no request analyzer.

**Julia Campos Torres Lage:** Beleza. É porque a minha dúvida era se essa solicitação que a gente fosse fazer,

  
  

### **00:21:35**

  

**Jefferson Schwantes:** Uhum.

**Julia Campos Torres Lage:** por exemplo, Rafa, se ia pelo pelo próprio GitHub ou se é o É,

**Jefferson Schwantes:** Sim, sim, sim. Se se alguém do time de engenharia poderia abrir o APR lá pro pro

**Julia Campos Torres Lage:** é,

**Jefferson Schwantes:** request.

**Julia Campos Torres Lage:** é boa.

**Rodrigo Silva De Carvalho:** Entendi. A,

**Julia Campos Torres Lage:** Beleza,

**Rodrigo Silva De Carvalho:** achei que tava falando da do atribuidor, né? o atribuidor,

**Julia Campos Torres Lage:** não é para abrir

**Rodrigo Silva De Carvalho:** eu entendo que aí aí teria que ter um fluxo como solicitação lá no IAM mesmo para isso ser formal,

**Julia Campos Torres Lage:** um grupo, é ou para editar.

**Rodrigo Silva De Carvalho:** sabe?

**Julia Campos Torres Lage:** Mas aí aí é que tá, tô pensando, eh, a quantidade de pessoas que tá dentro do grupo não interfere, né? uma vez que uma das pessoas que forem pares aprovando. Tipo assim, eu posso ter exemplo no grupo Triple Leadership, aí você pode ter lá três líderes que se um deles aprovar a regra já vale, né? Não, não interfere a quantidade de pessoas que você tiver no

**Rodrigo Silva De Carvalho:** É, entendi a sua sugestão,

**Julia Campos Torres Lage:** grupo.

**Rodrigo Silva De Carvalho:** mas vamos fazer um exercício aqui. Se a gente coloca todo mundo todo mundo em todos os grupos,

  
  

### **00:22:34**

  

**Julia Campos Torres Lage:** Ah, não é.

**Rodrigo Silva De Carvalho:** a gente derruba a eficiência da aprovação,

**Julia Campos Torres Lage:** Você não teria separação. É,

**Rodrigo Silva De Carvalho:** né? Talvez.

**Julia Campos Torres Lage:** é verdade.

**Rodrigo Silva De Carvalho:** Esse é o ponto.

**Julia Campos Torres Lage:** Ah, tá.

**Rodrigo Silva De Carvalho:** E aí o que eu acho, o que eu entendo que é interessante, acho, não entendo que é interessante,

**Julia Campos Torres Lage:** Beleza.

**Rodrigo Silva De Carvalho:** o fluxo de aprovação é uma maneira de traquear uma solicitação de delegação de aprovação. Então, eventualmente meu L de férias,

**Julia Campos Torres Lage:** Aham.

**Rodrigo Silva De Carvalho:** ele vai lá e coloca alguém como aprovador de fato e existe um registro disso,

**Julia Campos Torres Lage:** Hum.

**Rodrigo Silva De Carvalho:** entende?

**Julia Campos Torres Lage:** Tá beleza. Tá. Não, beleza. Eh, esse do esse ajuste dos pares,

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** eu acho que é um ajuste relativamente mais simples de fazer e a gente conseguir evoluir com isso até a próxima reunião. Eu eu vou ver aqui para abrir o ticket e aí o Jefferson vê lá quem pode atender, se vai ser o Rafa mesmo ou como fazer. Eu só confirmo com você então, Rodrigo, pelo Snack para ver se se o que eu tô mapeando aqui tá certo para abrir a solicitação lá.

  
  

### **00:23:34**

  

**Rodrigo Silva De Carvalho:** Tá

**Julia Campos Torres Lage:** Mas eh acho que é relativamente simples.

**Rodrigo Silva De Carvalho:** bom.

**Julia Campos Torres Lage:** Agora o outro ponto sobre eventualmente eh alguém estar de férias e alguém estar ausente. tem que pensar um pouco como fazer, porque teria que

**Rodrigo Silva De Carvalho:** É, sabe por que que eu falei sobre ter um fluxo? Porque o que que acontecia em casas passadas? Às vezes eu cobria,

**Matheus Albarello:** M.

**Rodrigo Silva De Carvalho:** por exemplo, até uma área que não estava sobre a minha gerência, porque um gerente tava saindo de férias e aí precisava de um gerente como aprovador de mudanças que iam subir. Óbvio que eu não teria a mesma profundidade que ele nas avaliações do que eu tava aprovando, mas era uma forma de garantir que isso tava passando por uma liderança e que isso estava sendo comunicado de uma subida e de possíveis impactos. E se tivesse que escalar alguém diante de um problema daquela mudança, o meu contato era o que tava lá como aprovador da mudança. Então, só tô trazendo esse histórico para ver se faz sentido também compartilhar compartilhando com vocês.

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** Mas por isso a necessidade de colocar um fluxo de atribuidor e não só a gente abrir eventualmente uma solicitação ali no no portal do Service Desk pedindo para ser incluída num grupo, sabe?

  
  

### **00:24:49**

  

**Julia Campos Torres Lage:** Sim. Não entendi. Eh, mas quando você fala de criar um fluxo de atribuidor, você fala da gente ter, aí eu não sei se eu entendi, você fala da gente ter uma forma da pessoa solicitar, por exemplo, eu solicitar que o Rodrigo responda por mim as minhas requisições de aprovador dentro do GitHub durante aquele período X.

**Rodrigo Silva De Carvalho:** Exato.

**Julia Campos Torres Lage:** Beleza?

**Rodrigo Silva De Carvalho:** Inclusive,

**Jefferson Schwantes:** na data início,

**Rodrigo Silva De Carvalho:** acho que a gente tem uma das nossas ferramentas.

**Julia Campos Torres Lage:** Tá.

**Jefferson Schwantes:** data início, data fim, né? Ped pediria por um período,

**Julia Campos Torres Lage:** É.

**Jefferson Schwantes:** né?

**Rodrigo Silva De Carvalho:** Isso.

**Julia Campos Torres Lage:** Aham. Isso. O

**Rodrigo Silva De Carvalho:** Eu não sei se é na Lina ou na Siior também tem um fluxo de atribuidor de aprovações.

**Julia Campos Torres Lage:** período

**Rodrigo Silva De Carvalho:** Eu acho que é na na Siior.

**Julia Campos Torres Lage:** é, costuma ter, porque não é de forma automática,

**Rodrigo Silva De Carvalho:** É,

**Julia Campos Torres Lage:** tá?

**Rodrigo Silva De Carvalho:** mas

**Julia Campos Torres Lage:** Eu eu vejo assim, eh, em relação ao giro, eu sei que é totalmente possível a gente fazer um formulário, né, de de que solicitação desse tipo.

  
  

### **00:25:47**

  

**Julia Campos Torres Lage:** O que precisamos entender e fechar é,

**Rodrigo Silva De Carvalho:** Mm.

**Julia Campos Torres Lage:** por exemplo, tendo esse formulário, eh, ele vai para quem fazer esse ajuste, sabe? seria eh foundation ou ou quem quem que consegue lá e e atender esse ticket, porque a gente tem que pensar também se esse time atende a do giro.

**Rodrigo Silva De Carvalho:** Quem vai, quem vai atender?

**Julia Campos Torres Lage:** É, e deixa eu pensar, é, eu vou, tá,

**Rodrigo Silva De Carvalho:** Just

**Julia Campos Torres Lage:** eu vou pegar esses dois casos e dar uma analisada no que a gente tem de soluções, mas eu entendo que o primeiro caso sobre o par ou não é é simples. A gente já fechou aqui esse do do ter um fluxo de de aprovador, né, para solicitar substituição. No caso, eu tenho é a gente só tem que ver assim, eh, o que eu penso que seja um uma problemática é a gente conseguir fazer com que esses tickets sejam atendidos pela pelo por um time que consiga fazer todas as movimentações independente de quem esteja pedindo, entendeu? Por exemplo, a Fabrícia vai abrir uma solicitação lá para ser substituída dentro do GitHub. A gente, se a gente direcionar esses tickets, como um exemplo para Foundation, qualquer qualquer ticket de qualquer pessoa que chegar para eles, eles conseguem lá dentro do GitHub alterar ou existe uma segregação lá dentro, sabe?

  
  

### **00:27:13**

  

**Julia Campos Torres Lage:** Eu não sei aí,

**Rodrigo Silva De Carvalho:** do time que faria o atendimento.

**Julia Campos Torres Lage:** não sei se é do time que faria o atendimento,

**Rodrigo Silva De Carvalho:** É isso.

**Julia Campos Torres Lage:** tipo eu, Rafa, eu, Júlia, né, peguei esse ticket aqui da Fabrícia para ir lá e ajustar durante o período de férias dela pro Rodrigo aprovar

**Rodrigo Silva De Carvalho:** Falar

**Julia Campos Torres Lage:** os por requests no lugar dela. Mas eu sou do time de GRC. Será que eu consigo ter a visibilidade de todos os repositórios ou onde a fabrícia tá atribuída lá dentro? Eu não sei se a gente tem esse mapeamento,

**Matheus Albarello:** M.

**Julia Campos Torres Lage:** entendeu? Porque eu poderia atender o Ticket e falar: "Ô, ô, Fabrício, tá feito, o Rodrigo vai atender pegar nas séries da Fabrícia e tem um tanto de repositório que eu não vi e que o Rodrigo não não vai est porque eu

**Rodrigo Silva De Carvalho:** Entendi.

**Julia Campos Torres Lage:** acho tá aí totalmente opinião que eu eu não sei se a gente tem esse mapeamento do GitHub, sabe?

**Matheus Albarello:** Mas os grupos de aprovação estão a nível de repositório, né?

**Julia Campos Torres Lage:** Hum.

**Rodrigo Silva De Carvalho:** estão estão também

**Jefferson Schwantes:** É, acho que

  
  

### **00:28:19**

  

**Julia Campos Torres Lage:** Estão também.

**Rodrigo Silva De Carvalho:** também.

**Matheus Albarello:** Sim, sim.

**Julia Campos Torres Lage:** Eh,

**Matheus Albarello:** Mas é é uma relação de um para muitos, né?

**Jefferson Schwantes:** Amém.

**Matheus Albarello:** Eu ten um grupo de aprovação para muitos repositórios.

**Rodrigo Silva De Carvalho:** Eh,

**Matheus Albarello:** Se eu adicionar pessoa grupo,

**Rodrigo Silva De Carvalho:** é N para

**Matheus Albarello:** eu não preciso adicionar ela repositório a repositório,

**Rodrigo Silva De Carvalho:** N.

**Matheus Albarello:** né? Eu vou adicionar outra pessoa nesse grupo onde a Fabrícia está,

**Julia Campos Torres Lage:** É,

**Matheus Albarello:** né? Porque se a gente for fazer essa gestãoória repositório, a gente vai ficar louco, né?

**Jefferson Schwantes:** Mhm.

**Rodrigo Silva De Carvalho:** Acho até que nem precisa. Tô pensando aqui, se eu vou substituir as aprovações de PR, eu entendo que é

**Matheus Albarello:** Uhum.

**Rodrigo Silva De Carvalho:** tudo.

**Matheus Albarello:** É tudo que ela pode aprovar,

**Rodrigo Silva De Carvalho:** Eventualmente aprovaria no gate.

**Matheus Albarello:** né?

**Rodrigo Silva De Carvalho:** É justo.

**Julia Campos Torres Lage:** é incluir ela, incluir a pessoa substituta dentro de todos os grupos que aquela pessoa pertence.

  
  

### **00:29:17**

  

**Julia Campos Torres Lage:** É

**Rodrigo Silva De Carvalho:** É isso. É

**Julia Campos Torres Lage:** mesmo?

**Matheus Albarello:** Por que você fala todos os grupos?

**Rodrigo Silva De Carvalho:** isso.

**Matheus Albarello:** Eh, eu não tô conseguindo visualizar como que a gente vai fazer a gestão desses grupos. Vão ser muitos grupos.

**Julia Campos Torres Lage:** Ah, não. Eh, todos os grupos que eu tô considerando aqui,

**Rodrigo Silva De Carvalho:** Acho que os grupos estão por tribo,

**Julia Campos Torres Lage:** é os grupos existentes já dentro eh por tribo dentro do KitHub.

**Rodrigo Silva De Carvalho:** né?

**Matheus Albarello:** Угу.

**Rodrigo Silva De Carvalho:** Então, por exemplo,

**Julia Campos Torres Lage:** E aí,

**Rodrigo Silva De Carvalho:** se se eu saísse de férias, acho que para esclarecer um pouco melhor, se eu saísse de férias e atribuísse Ana Lúcia como aprovadora das minhas PRs, ela tem pelo menos três tribos. Então, ela teria que ser incluída eh em três tribos, por exemplo,

**Matheus Albarello:** Boa.

**Rodrigo Silva De Carvalho:** ou ser incluída só na minha, ou ao contrário. Se ela tiver fazendo aprovação, eu teria que ser incluído em três grupos, porque ela aprovava em três tribos diferentes. Mas acho que tá um, acho que é um processo mais simples de

  
  

### **00:30:06**

  

**Matheus Albarello:** Porque daqu daqui a pouco já pode pensar nos

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** resolver.

**Matheus Albarello:** substitutos como também membros dos grupos, né? Porque vamos pensar no caso que nem seja férias, sei lá, você por alguma razão tá fora ou não conseguir acessar o Rodrigo, sei lá. tá num evento de família lá na festa de aniversário, sabe? e não conseguiu atender naquele momento. Sei lá, é um incidente, algo grave, a gente precisa de imediato. É legal que já exista dentro desse grupo o secundário, né, o aprovador secundário para que ele também possa ser acionado e também pra

**Julia Campos Torres Lage:** Sim.

**Rodrigo Silva De Carvalho:** É a a contingência de aprovação até tem

**Matheus Albarello:** gente

**Rodrigo Silva De Carvalho:** porque nós falamos pro primeiro grupo de aprovação é o STF e o EL.

**Julia Campos Torres Lage:** Eh,

**Matheus Albarello:** boa.

**Rodrigo Silva De Carvalho:** Pro segundo grupo é o manager ou principal. Então o aprovador primário secundário, na verdade não é primário, secundário porque é ou não é e então pode ser um ou outro, entendeu? Eh,

**Matheus Albarello:** Aham.

**Rodrigo Silva De Carvalho:** nesse caso seria de fato a a não contingência, né?

  
  

### **00:31:19**

  

**Rodrigo Silva De Carvalho:** Mas é a delegação. É

**Julia Campos Torres Lage:** É aí não pode falar,

**Matheus Albarello:** Poderia por,

**Rodrigo Silva De Carvalho:** isso.

**Matheus Albarello:** mas eh vale lembrar que nem são poucos os times que tem principles,

**Julia Campos Torres Lage:** Mus.

**Matheus Albarello:** tá? São bem poucos. Não são todos que terão um.

**Rodrigo Silva De Carvalho:** É,

**Matheus Albarello:** Então,

**Rodrigo Silva De Carvalho:** acho que tá por tá por estrutura,

**Jefferson Schwantes:** que o é que o principal tá no nível da tribo,

**Rodrigo Silva De Carvalho:** né?

**Jefferson Schwantes:** né?

**Rodrigo Silva De Carvalho:** É

**Jefferson Schwantes:** É, ele tá no nível da tribo,

**Rodrigo Silva De Carvalho:** isso.

**Jefferson Schwantes:** não é?

**Matheus Albarello:** mas eu acho que essas tribos que tem é acho

**Jefferson Schwantes:** que tem principal.

**Rodrigo Silva De Carvalho:** Mas, mas Stef é um bom exercício. Nem todo o time tem. Tem alguns que suportam eventualmente quando há necessidade. E aí talvez possa caber um alinhamento de falar: "Olha, numa eventual aprovação aqui você fica com contingência desse time". Acho que dá para combinar,

**Julia Campos Torres Lage:** Mhm.

**Matheus Albarello:** Boa.

**Rodrigo Silva De Carvalho:** né?

  
  

### **00:32:07**

  

**Julia Campos Torres Lage:** Eh, nesse caso de delegação, eh, se a gente seguir por esse caminho de ter ali um formulário que a pessoa preencher, aí nós estamos falando de coisas previstas, né? Eh, férias, licenças, enfim. Eh, se tiver esse formulário mesmo, Mateus, eu entendo que nesse fluxo quem atenderia IAM, porque IAM que faz a gestão ali de inclusão ou remoção das pessoas dentro dos grupos de aprovação do GitHub. Eh, e aí vale a gente estressar um pouco isso, tipo,

**Matheus Albarello:** É, tem que tem que entender bem o caso de uso.

**Julia Campos Torres Lage:** é isso mesmo. Uhum.

**Matheus Albarello:** Eu só me preocupo aqui eh a gente pensar em algo que seja eficiente para não gerar um overhead operacional, né?

**Julia Campos Torres Lage:** Sim, sim.

**Matheus Albarello:** Não, toda vez que as pessoas saem querendo de férias, que são muitos managers, né? A gente vai ter que fazer isso manualmente, né? De lá colocar os delegados no grupo, depois tem que lembrar de revogá-los quando Então é,

**Julia Campos Torres Lage:** Eh,

**Matheus Albarello:** a gente vai burocratizar demais ou criar um overhead operacional meio não inteligente, né? Eh, pode ser a exceção, né?

  
  

### **00:33:22**

  

**Matheus Albarello:** Ah, pode ter, sei lá, um caso de exceção onde eu precise trazer paraa delegação, porque o meu secundário também não vai tá ou Mas tem que ser a exceção, né? Porque se for a regra são centenas de managers,

**Julia Campos Torres Lage:** Sim.

**Matheus Albarello:** então é não 60 70 managers. E aí isso escala pross e pros pros leads, toma uma proporção operacional gigante, né?

**Rodrigo Silva De Carvalho:** Mas acho que de engenharia o volume é bem menor,

**Julia Campos Torres Lage:** Sim.

**Rodrigo Silva De Carvalho:** certo, Mateus? É que aí você tá falando na totalidade de managers da estrutura da acreditos,

**Matheus Albarello:** Eh,

**Rodrigo Silva De Carvalho:** mas quando a gente olha paraa engenharia, engenharia mesmo, é é bem menor,

**Matheus Albarello:** verdade, é verdade.

**Rodrigo Silva De Carvalho:** né?

**Matheus Albarello:** Acabei olhando numa na visão de todo aqui, mas é um número menor. Mas de qualquer forma, né, até para evitar que a gente esqueça ou enfim, né, tem algum erro operacional,

**Rodrigo Silva De Carvalho:** Sim.

**Matheus Albarello:** o ideal seria a gente tentar pensar algo que não dependesse de um humaninho, né, um ser humaninho lá pegar, botar nos grupinhos,

  
  

### **00:34:21**

  

**Julia Campos Torres Lage:** Aha.

**Matheus Albarello:** grupinhos, né? Aí isso é bem, né, nada muito eficiente,

**Rodrigo Silva De Carvalho:** Talvez vale a pena até,

**Matheus Albarello:** né?

**Rodrigo Silva De Carvalho:** não sei se dá para fazer, mas no próprio ticket, quando você entrar para fazer uma solicitação, ele já listar quais são os grupos que você tá e você marcar quais você quer colocar o a pessoa como atribuidor, entendeu?

**Matheus Albarello:** Boa.

**Rodrigo Silva De Carvalho:** Aí, só exercitando aqui, mas acho

**Matheus Albarello:** Ja.

**Julia Campos Torres Lage:** É, eu confesso que eu não sei se um IDM faria isso de forma automática. Eu tenho alguns algumas vivências com IDM.

**Rodrigo Silva De Carvalho:** Eu

**Julia Campos Torres Lage:** Mas eu não cheguei a aprofundar se ele acessaria a ferramenta para fazer e esse processo. Igual, por exemplo, a gente tem revisão de acesso de AM que vai pelo chat, né? Chega paraa pessoa aprovar ou não, ela dá ali o clique e já revogu continua com acesso. Eu confesso que eu não sei se tem como fazer isso pelo pro GitHub, mas é alguma coisa

**Matheus Albarello:** Eh,

**Julia Campos Torres Lage:** pensa.

**Matheus Albarello:** a gente tá em processo de contratar aqui uma ferramenta de DM, né?

  
  

### **00:35:22**

  

**Matheus Albarello:** eh, que é o loco,

**Julia Campos Torres Lage:** É.

**Matheus Albarello:** estamos numa etapa de de definição de orçamento, eh, mas enfim,

**Rodrigo Silva De Carvalho:** M.

**Matheus Albarello:** nem temos ainda a solução de IDM. Então, se a gente, claro, depois a gente pode pensar em como deixar isso mais a gente com daqui a pouco a gente para fazer isso,

**Julia Campos Torres Lage:** อ

**Matheus Albarello:** mas já vale acho que o exercício da gente estressar para já não ser bem eficiente esse processo, né? não nascer algo eh muito artesanal, quero dizer, né? a gente ir lá,

**Julia Campos Torres Lage:** Sì.

**Matheus Albarello:** enfim, né? E mesmo os grupos, né? Os grupos a gente já pensar de uma de uma maneira bem eficiente ali a gestão disso, porque depois alguém vai ter que dar o a manutenção, né, nesses grupos e tudo mais. Então, eu não imagino que sejam muitos, né, olhando só para as engenharias, talvez não tenham tantos grupos assim, né? Mas eh e eu não sei de cabeça, não sei, Júlia, se tu sabe quantas tribes a gente tá falando aqui, enfim, se a gente já tem esse número.

  
  

### **00:36:28**

  

**Julia Campos Torres Lage:** No. Não sei te dizer de cabeça também. Eh, mas de toda forma, uma coisa que eu ia falar é, por mais que nesse momento a gente esteja falando de um escopo reduzido, como a ideia é esse fluxo futuramente ser aplicado para credidas como um todo, não adiantaria também a gente implementar coisas que funcionem muito bem para um espopo reduzido e depois a gente ter que alterar

**Matheus Albarello:** Isso.

**Julia Campos Torres Lage:** tudo para caber dentro da acreditas total, sabe? Acho que não valeria o esforço.

**Matheus Albarello:** que eu não sei o Rodrigo, mas eu já tô sonhando lá na frente e a gente expandir isso aqui para todo acreditas, né, não ser algo só da SCD, né, que vamos lá, esse negócio de fazer eh política ou a gente tem, eu tenho tentado desmistificar isso, né? Putz, eu vou ter um controle de segurança para scd, mas eu não vou ter para fintec, cara. Não, não dá. Lá na frente o auditor vai bater aqui, vai, a gente vai se vai se perder nisso, né? Do que que é, ah, não, mas isso aqui é só fintech, isso aqui é só esse CD, né?

  
  

### **00:37:36**

  

**Matheus Albarello:** Então, quanto antes daqui a pouco a gente já nascer com algo, aqui tem um case, né? A gente vai ter um p\*\*\* case. Então, pô, se funciona para sc,

**Julia Campos Torres Lage:** Sim,

**Matheus Albarello:** se funciona pro escopo do Rodrigo, pô, tem que funcionar pros demais, né? Não tem, não tem porqu não,

**Julia Campos Torres Lage:** sim.

**Matheus Albarello:** né?

**Julia Campos Torres Lage:** Eh, eu acho que dá pra gente fazer assim.

**Matheus Albarello:** Pô,

**Julia Campos Torres Lage:** É, perdão,

**Matheus Albarello:** isso aqui, isso aqui mitiga uma porção de riscos, né, da companhia.

**Julia Campos Torres Lage:** Mus,

**Matheus Albarello:** Então dentro tá redondinho esse CD e o resto tá tudo um car é o é o quartinho aquele quartinho da destruição, né? Que tu não mostra paraas visitas, né? Não, não, mano. A Ftec não entra aqui. Что?

**Julia Campos Torres Lage:** acho que paraa próxima semana dá pra gente trabalhar em cima da da questão dos pares ali que a a gente viu que é uma coisa mais simples e pensar, eu vou tentar estressar isso aqui também durante a semana, ver o que que eu acho de possibilidades pra gente resolver essa questão da delegação e aí, enfim, se vocês puderem também buscar aí algumas sugestões, opções e aí na próxima agenda a gente discutiu o que que de fato conseguimos chegar de assim, temos soluções, não temos, temos que aguardar, temos que conviver, aí a gente define em mim, porque Porque é bem isso, assim, eu acho que a preocupação também não é só o fazer funcionar, mas é pensar que no momento que aplicar isso para todo mundo, tem que funcionar também.

**Matheus Albarello:** Deus fechado. Fechado.

**Rodrigo Silva De Carvalho:** Boa.

**Matheus Albarello:** Vou

**Julia Campos Torres Lage:** Beleza.

**Rodrigo Silva De Carvalho:** E aí na semana, na semana que vem a gente estressa o Hback

**Matheus Albarello:** pular.

**Rodrigo Silva De Carvalho:** customizado.

**Julia Campos Torres Lage:** Ah, sim. Aham. É, eu tô com ele anotada aqui também.

**Rodrigo Silva De Carvalho:** Boa. Fechado. Então,

**Julia Campos Torres Lage:** Eh, beleza,

**Rodrigo Silva De Carvalho:** belê. Valeu,

**Julia Campos Torres Lage:** então valeu pessoal.

**Rodrigo Silva De Carvalho:** pessoal.

**Matheus Albarello:** Valeu,

**Jefferson Schwantes:** Valeu,

**Rodrigo Silva De Carvalho:** Até mais.

**Matheus Albarello:** pessoal.

**Jefferson Schwantes:** turma.

**Matheus Albarello:** M.

**Jefferson Schwantes:** É nós.

  
  

### **A transcrição foi encerrada após 00:39:34**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
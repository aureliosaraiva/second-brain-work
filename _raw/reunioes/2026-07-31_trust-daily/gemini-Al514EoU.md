# **ð Observações**  

 jul. 31, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MzFUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?usp=drive_web&tab=t.l6oh635j4301) 

  
  

### **Resumo**

Reunião alinhou monitoramento via Software Development Kit e ajustes de design com definição de status de risco.  
  
**Implementação de monitoramento SDK**  
Tags de monitoramento foram implementadas no Software Development Kit para facilitar a análise de experiência do usuário. O time alinhou a visibilidade dos componentes com as ferramentas de observabilidade.  
  
**Ajustes de design e fluxo**  
As telas de desktop foram simplificadas para otimizar o fluxo do cliente. Falhas técnicas em agentes e processos de análise foram corrigidas para garantir maior estabilidade.  
  
**Definição de status intermediário**  
Foi decidido criar um status intermediário para análises de risco médio visando a melhoria da rastreabilidade. Essa medida separa fluxos específicos antes do envio para o backoffice.

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Alinhar padronizacao: Discutir com Cov a padronizacao de tags e definir melhorias estruturais para o projeto.
  - \[Guilherme Malinski\] Comunicar mudancas: Publicar atualizacoes sobre renda minima e modal no canal da equipe. Avisar a lideranca de credito sobre a nova dinamica antes da liberacao definitiva.

  
  

### **Detalhes**

  - **Implementação de tags de monitoramento para Documentoscopia**: Gustavo Akira Uekita informou que subiu as tags para o SDK de Documentoscopia e que os eventos estarão disponíveis no Mixpanel para Érica Miwa Takahama na segunda-feira ([00:00:20](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.lptjrt5woypc)). O objetivo é fornecer insumos para as equipes de design e operação, sendo que, inicialmente, o monitoramento foca apenas em documentoscopia, não em biometria, embora Gustavo Akira Uekita verifique a viabilidade de expandir para biometria na documentação do Serasa ([00:01:21](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.5y2ocd81uwt8)).
  - **Coordenação e padronização de métricas**: Henrique Luiz Sousa questionou sobre o alinhamento das tags com a equipe de componentes, e Gustavo Akira Uekita confirmou que já comunicou o Gabriel ([00:02:23](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.m5p9qngt8t2p)). Sobre a padronização com o modelo do Alcova, Gustavo Akira Uekita optou por não seguir estritamente o padrão existente para evitar complexidade excessiva e facilitar a manutenção, garantindo que não haverá problemas de cruzamento de dados, pois o ID de usuário permanece o mesmo ([00:03:30](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.a8atmshqr61y)).
  - **Visibilidade e monitoramento de SDKs**: Érica Miwa Takahama elogiou a visualização dos componentes no Mixpanel criada por Gustavo Akira Uekita, que facilitará a análise da experiência do usuário ([00:04:47](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.nd8sh5bfq70o)). Ambos concordaram que os novos dados de tags resolvem uma dor antiga da equipe, que era a falta de visibilidade sobre o funcionamento interno dos SDKs e sobre erros que impactavam a conversão, permitindo agora uma análise crítica mais precisa ([00:05:51](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.ctca4xhqxj58)).
  - **Estratégia de ferramentas de monitoramento**: Luiz Morais sugeriu discutir com o pessoal do Alcova a criação de uma camada de ACL no monorepo para padronizar o recebimento de eventos de diferentes SDKs ([00:06:45](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.nwgkwa1yjb9f)). Houve um debate sobre o custo e a necessidade de manter tanto o Datadog Run quanto o Mixpanel, com Henrique Luiz Sousa sugerindo manter apenas uma amostragem pequena no Datadog para análise, caso seja necessário, dada a natureza mais cara da ferramenta ([00:07:57](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.s1pitccpd23i)).
  - **Alinhamento de fluxo de trabalho e refinamento**: Durante a atualização diária, Luiz Morais reportou que está revisando a especificação e enviará para refinamento assíncrono ([00:08:56](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.b4zwsupwhqat)). Henrique Luiz Sousa orientou a equipe a focar na realização do refinamento ainda hoje para evitar bloqueios, e Luiz Morais planeja implementar as telas baseadas nos protótipos de baixo risco enquanto aguarda o retorno do refinamento ([00:10:16](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.x7d97vt51cde)).
  - **Atualizações nas telas do Figma para desktop**: Guilherme Malinski esclareceu ajustes feitos nas telas do Figma, incluindo telas de sucesso e a tela de introdução para desktop, visando evitar confusão para o cliente ([00:11:29](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.hyhr678akw2u)). Érica Miwa Takahama reforçou que, no desktop, o fluxo deve pular a introdução e a seleção de envio, indo direto para a tela de anexo, simplificando o processo ([00:12:17](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.tucf788797rq)).
  - **Correção em agente conversacional**: Luiz Morais compartilhou que auxiliou em um erro no agente conversacional relacionado à Documentoscopia, identificando que o problema não era no Trust, mas em um handler que ressolicitava a documentoscopia indevidamente. Luiz Morais propôs a correção, que foi aceita por Henrique Luiz Sousa e Marcelinho ([00:13:33](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.ut492whwyrt)).
  - **Correção de análise pendente na CAF**: Gustavo Akira Uekita relatou ter corrigido um problema onde análises na CAF ficavam pendentes eternamente devido a regras configuradas incorretamente, exigindo aprovação manual ([00:13:33](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.ut492whwyrt)). Gustavo Akira Uekita enviou o caso para o time de fraude avaliar se a aprovação ou reprovação pode ser automática e planeja desfazer uma solução paliativa (workaround) na próxima semana, assim que o novo certificado for implementado ([00:15:00](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.n1tg8vass9l8)).
  - **Definição de status para análises de risco intermediário**: Discussão sobre como lidar com resultados de "médio risco" (muitas vezes screenshots) antes da aplicação da política. Luiz Morais e Gustavo Akira Uekita alinharam que o ideal é criar um status intermediário para essas análises, evitando misturar com outros fluxos, e posteriormente encaminhar para o backoffice, facilitando a manutenção e a rastreabilidade do processo ([00:21:04](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.u7sf9c56ydpd)).
  - **Coordenação de release e comunicação**: Guilherme Malinski confirmou a conclusão das tarefas de renda mínima e modal, aguardando apenas os campos da política para ir a produção ([00:26:17](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.rzfcg0c2ksjs)). Foi acordado que Guilherme Malinski avisará a equipe de crédito (Lilian) hoje sobre a atualização, garantindo que estejam cientes antes da subida em produção, para evitar surpresas, conforme recomendado por Érica Miwa Takahama ([00:27:00](https://docs.google.com/document/d/1C2ftztVRvrMSFqVycZJALokC7s_wzNPoSo7Al514EoU/edit?ouid=108913238464406425154#heading=h.h6ooqs43uxlm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LpKyIoWKF1U_5_n5Xaf4DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 31, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:20**

  

**Gustavo Akira Uekita:** Henrique,

**Henrique Luiz Sousa:** E aí, Akira? Bom dia.

**Gustavo Akira Uekita:** tranquilo,

**Henrique Luiz Sousa:** Tranquilo. E você?

**Gustavo Akira Uekita:** tranquilo.

**Henrique Luiz Sousa:** Tranquilo que nem o grilo. Ai,

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** ai.

**Gustavo Akira Uekita:** subir as tos lá ser hoje de manhã.

**Henrique Luiz Sousa:** Hum. Ah, é. Hum.

**Gustavo Akira Uekita:** Então vai chegar os eventos paraa Érica só na segunda, provavelmente,

**Henrique Luiz Sousa:** Hum. Uhum.

**Gustavo Akira Uekita:** porque é D1.

**Henrique Luiz Sousa:** Boa. Os ev os eventos das tags vão entrar lá no Mixpanel.

**Gustavo Akira Uekita:** Isso.

**Henrique Luiz Sousa:** Ah, boa, boa.

**Gustavo Akira Uekita:** A ideia é para deixar e dar insumo pro pessoal de design e também pra

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** gente,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** como como tipo não é não são dados de operação tão

**Henrique Luiz Sousa:** Maravilha.

**Gustavo Akira Uekita:** críticos, não sei se não sei se eu ia mandar pro run também, mas eu mandei foi pros dois.

**Henrique Luiz Sousa:** Hum.

**Erika Miwa Takahama:** الله

  
  

### **00:01:21**

  

**Henrique Luiz Sousa:** Boa. Eu acho que para pra gente fazer um estudo inicial é é importante, né? Pelo menos paraa gente ter uma visibilidade do que que ele gera de

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** insumos.

**Gustavo Akira Uekita:** Sim, mas assim é muito callback assim,

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** eles colocam tudo lá, tipo, eh, carregou a carregou a página de escolha de documento, escolheu o documento X,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** fez, carregou a tela de tirar foto,

**Henrique Luiz Sousa:** Mhm. Cara, isso é bom então,

**Gustavo Akira Uekita:** tirou a foto,

**Henrique Luiz Sousa:** hein?

**Gustavo Akira Uekita:** eh,

**Henrique Luiz Sousa:** É muito bom porque a gente vai, a gente consegue agora ter visibilidade do que tá rolando nesse DK deles, o que era uma caixinha preta. agora começa a dar informações pra

**Gustavo Akira Uekita:** Sim. O bom é que dá até Pode

**Erika Miwa Takahama:** É só no, ô, perdão, você perguntar se é só no documentoscopia,

**Gustavo Akira Uekita:** falar,

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** né? Eh, biometria não tem.

**Gustavo Akira Uekita:** pois aí eu tenho que dar uma checada por causa que eu chequei documentoscopia por causa que era um assunto mais quente,

  
  

### **00:02:23**

  

**Erika Miwa Takahama:** Uhum.

**Gustavo Akira Uekita:** mas dá para ver lá no no site do na documentação do Serasa se não não tem essa parte também para biometria.

**Erika Miwa Takahama:** Да.

**Henrique Luiz Sousa:** Uhum. Essa essa entrega chegou a ser comentada com o pessoal de components também ou não das tags.

**Gustavo Akira Uekita:** do quê? Do ah do das tags. Sim,

**Henrique Luiz Sousa:** É

**Gustavo Akira Uekita:** sim, sim. Eu comentei com o Gabriel,

**Henrique Luiz Sousa:** sim.

**Gustavo Akira Uekita:** comentei, comentei com o Gabriel, falei para ele, falar pessoal.

**Henrique Luiz Sousa:** Ah, maravilha. Boa. Acho que é importante eles ficarem por dentro disso também para conseguir fazer tracking de algum problema,

**Erika Miwa Takahama:** É,

**Henrique Luiz Sousa:** né?

**Erika Miwa Takahama:** é bom ponto.

**Gustavo Akira Uekita:** Sì.

**Erika Miwa Takahama:** Eh, o Alcova, ele tem um esqueminha lá de um docétricas de Pedville que eles estão traqueando. Eh, será que a gente tem que falar com eles para deixar, tentar deixar mesmo padrão ou a gente já tá seguindo o padrão deles ou não tem como fazer isso?

**Gustavo Akira Uekita:** Em primeiro momento, eu não coloquei no padrão específico deles porque ia deixar um pouquinho confuso,

  
  

### **00:03:30**

  

**Erika Miwa Takahama:** Entendi.

**Gustavo Akira Uekita:** ia ser muita propriedade e além disso poderia deixar o nosso a série um pouco um pouco difícil de manter, tá? Eh, eu vou conversar com o Cov se a gente coloca num padrão novo para fazer isso, porque é muito, eu coloquei uma CL já pra gente não ter um problema com,

**Henrique Luiz Sousa:** Sì.

**Gustavo Akira Uekita:** por exemplo, ter métricas diferentes entre a CAF e a Cerasa e a gente ter que ficar fazendo um li para cada, isso já seria um problema, mas isso daí não vai acontecer.

**Erika Miwa Takahama:** Entendi.

**Gustavo Akira Uekita:** Agora, o padrão em si, é que o padrão em si ele determina que tudo é um form button click e

**Erika Miwa Takahama:** É,

**Gustavo Akira Uekita:** isso não faz muito sentido em algumas

**Erika Miwa Takahama:** é, eu confesso que eu também quando a gente tava pensando sobre essas métricas,

**Gustavo Akira Uekita:** partes.

**Erika Miwa Takahama:** eu não concordo como tá estruturado, mas a gente só seguiu a padrão que já existe.

**Gustavo Akira Uekita:** Como é uma coisa extremamente nossa, né? é mais inter o controle mais interno, tipo,

**Erika Miwa Takahama:** Eh,

**Gustavo Akira Uekita:** como é uma coisa que eu não sei se pessoal de da experiência em si tem que saber que das dos passos internos do próprio componente, porque para mim é uma métrica nossa pra gente melhorar, saber?

  
  

### **00:04:47**

  

**Erika Miwa Takahama:** mas aí,

**Gustavo Akira Uekita:** Então,

**Erika Miwa Takahama:** perdão, pode terminar.

**Gustavo Akira Uekita:** então eu acho que ter os nossos próprios padrões para seguir uma uma padronização mais fácil de a gente identificar para nós, eu acho mais viável do que ficar seguindo um padrão geral.

**Erika Miwa Takahama:** Tá? Eh, mas não gera problema de de eh fazer aquele cruzamento dos dados, não, né?

**Gustavo Akira Uekita:** Não, isso não,

**Erika Miwa Takahama:** Tá

**Gustavo Akira Uekita:** por causa que é o mesmo ID de usuário,

**Erika Miwa Takahama:** beleza.

**Gustavo Akira Uekita:** ele vai estar padronizado junto com os outros, os outros propriedades que já existem, né, como PU, produto, etc.

**Erika Miwa Takahama:** Uhum. Tá

**Gustavo Akira Uekita:** A a única diferença vai ser nome de evento e possivelmente algumas

**Erika Miwa Takahama:** sucesso.

**Gustavo Akira Uekita:** propriedades que eu adicionei a mais, mas não é nada muito muito diferente do padrão também,

**Erika Miwa Takahama:** Perfeito.

**Gustavo Akira Uekita:** não.

**Erika Miwa Takahama:** Boa. Eu só deixar um elogio aqui público, porque eu eu vi o seu mixpion lá que você deixou com alguns eh algumas visões dos componentes que a gente tem, né?

  
  

### **00:05:51**

  

**Erika Miwa Takahama:** E eu achei ótimo. Eu não sabia que dava pra gente já ter essa visualização certinha daqueles componentes. É, eu até falei pra Rafa, né, a minha manager aqui, e ela ficou também bem feliz com essa visualização. A gente vai, eu vou copiar mais ou menos a sua visualização para um board nosso que a gente tem. Eh,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** então já adiantou bastante o nosso trabalho, assim, então, parabéns assim. E aí,

**Gustavo Akira Uekita:** Obrigado.

**Erika Miwa Takahama:** eh, eu acho que esses dados da Serasa também vai ser ótimo pra gente conseguir complementar a visão do todo assim, né? Então vai ser ótimo.

**Gustavo Akira Uekita:** Que é uma grande dor da gente da gente desde o começo que a gente tem esses SDKs que eu não consigo ter visibilidade, a gente nunca conseguiu ter visibilidade, na verdade, nem dos erros que acontecem internamente da SDC. Isso sempre foi um problema pra gente, porque a gente não sabia nem como mandar um e-mail pro explicando, que a gente ia falar assim: "Olha, deu um erro aqui, a gente tá com uma baixa conversão, é, é um pouco subjetivo demais".

  
  

### **00:06:45**

  

**Gustavo Akira Uekita:** Então, com esse com essas novas tags, com esses novos insumos, a gente pode até criticar de forma melhor a própria experiência.

**Luiz Morais:** Ah, muito bacana. Parabéns, Akira. Eh, eu acho que vale no papo com o Alcova, ver se eles mesmos queriam,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** acho interessante criar um ACL do próprio monorap, porque aí já pode ser usado de forma compartilhada e aí a gente tem eh menos camadas para não ficar com dois padrões, porque a gente precisa padronizar eh ao receber isso de SDC diferentes, tem uma necessidade. E aí a gente poderia já unir isso com alguma camada de ACL do próprio repô, né? Pode ser

**Gustavo Akira Uekita:** Ah, não sei. Eu vou conversar com ele mesmo. Eu queria, eu já vou marcar essa conversa pra gente também deixar ele cientes de algumas coisas que a gente vai

**Luiz Morais:** interessante,

**Gustavo Akira Uekita:** fazer, outras melhorias também e também definir padrão, porque eu não sei se o dat dog run vai ficar aí para sempre também. É uma dúvida que eu tenho na minha cabeça, porque aí a gente mantém o mixp, mantém o o segment, mantém o dat dog run, aí vai ter que ficar meio que duplicando evento pros dois.

  
  

### **00:07:57**

  

**Luiz Morais:** acho que O o mix talvez fique mais barato seguir só com o mix

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** panel.

**Henrique Luiz Sousa:** É isso que eu ia comentar.

**Luiz Morais:** Talvez segue aqui

**Henrique Luiz Sousa:** O dat dog run ele é mais caro,

**Luiz Morais:** também.

**Henrique Luiz Sousa:** né? Então talvez com ele a gente siga com uma amostra bem pequena assim, só para facilitar em algum em alguma análise,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** Mas isso, mas assim, eu já dupliquei pros dois. Se precisar de duplicar, a gente a gente retira depois,

**Luiz Morais:** para sua primeira versão tá tá ótimo,

**Gustavo Akira Uekita:** não há problema.

**Luiz Morais:** tá muito bom. Tem até um MVP para testar e tudo. Então tu aguarda o o monr defir isso daí. A gente não pode ficar esperando eles muitas coisas não, porque eles estão num arquitetural por ser algo muito grande. E aí se a gente for esperar tudo,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** aquela biometria via link, a gente até tem que forçar a barra lá.

**Gustavo Akira Uekita:** Ah, não.

**Luiz Morais:** M.

**Gustavo Akira Uekita:** A gente tem que realmente forçar barra uma hora porque senão a gente vai ficar para sempre com dois repositórios e não vai ser muito legal não.

  
  

### **00:08:56**

  

**Gustavo Akira Uekita:** Beleza, pessoal. Eu acho que tá todo mundo aqui já. Vamos, vamos para del compartilhar a tela aqui. Beleza. Começando da direita pra esquerda. O Thiago falou que ele tá nessa, quase terminando essa parte do dashboard. Quando ele terminar, ele vai colocar lá no grupo pra gente poder analisar, ver o que foi feito. E basicamente é isso, Luiz. M.

**Luiz Morais:** Boa. Eh, ontem fiz o repile, eh, fiz todo contact briefing, fiz também o a spec, inclusive usando o harness da AI Factory, aquele comando, eh, spike. Estou fazendo a revisão agora da spec. Ah, e vou mandar pro refine assinc. Enquanto aguarda o refinc, eh, como não tem nada em tudo priorizado, vocês acham que aí acho que já poderia já implementando essas que são baseadas em protópico que o risco é muito baixo de de mudança no retino.

**Henrique Luiz Sousa:** O as telas de fronte. Acho que sim, cara. Acho que faz sentido, sim.

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** Aham. Eh,

  
  

### **00:10:16**

  

**Guilherme Malinski:** Pode deixar sim.

**Luiz Morais:** О.

**Henrique Luiz Sousa:** como você já tá puxando isso, não? Eh, vamos marcar uma agenda para fazer o refin já puxa pelo menos entre vocês vocês devu agora de manhã ou no período da tarde. inclui todo mundo, né? Mas já foca em puxar ainda hoje esse refinamento para não ficar bloqueado com dependendo disso.

**Luiz Morais:** Boa. Eh, eu preciso do tempo do repine ainda. Eh, eu provoquei mais essa pergunta porque eu estimo que possa ser lá mais pro final do dia que eu vou finalizar e aí aquela final do dia pode ser que não dê tempo marcar. E para não ficar aí meio ocioso, já adiantei essa parte aí. Qualquer coisa, enquanto eu aguardo o refine A5, acho que é ideal fazer o refine a5 primeiro, né? Jogo no SL, faz na C. Enquanto isso eu já vou puxando alguma testa.

**Gustavo Akira Uekita:** É, seria interessante sim, porque as telas em si não vão mudar, né? Porque são as telas que a Érica já prototipou. Não vejo muito problema em pegar aquelas telas mais básicas, né, sem ser a parte de captura.

**Guilherme Malinski:** Inclusive tá atualizado,

  
  

### **00:11:29**

  

**Gustavo Akira Uekita:** Eh,

**Guilherme Malinski:** tá? Ô Luiz, aquelas telinhas lá do Figma que tá dentro do Spike. A gente deu aquela mexida final que era sobre as telas de sucesso e sobre qual que seria a tela de introdução do desktop lá para não gerar confusão pro cliente, tá?

**Luiz Morais:** Boa. Até falei com a Érica ontem,

**Erika Miwa Takahama:** Mas eh,

**Luiz Morais:** ela me passou duas telas, duas telas que foi atualizad

**Erika Miwa Takahama:** mas Gui, eh, o Luiz tava me mandando uma parte da mensagem lá sobre atualizar o sim na mensagem. Isso eu não lembro da gente ter falado.

**Guilherme Malinski:** Ah, não. Isso daí é mais sobre o outro tipo de documento lá, mas aí pelo que eu vi, time de formalização ainda vão seguir só com o documento de identidade por enquanto, tá?

**Erika Miwa Takahama:** Ah, tá

**Henrique Luiz Sousa:** Sì.

**Guilherme Malinski:** Para enviar ali no upload.

**Erika Miwa Takahama:** beleza.

**Guilherme Malinski:** O sim, eles estão avaliando ali se a gente vai colocar ainda, tá? Eu sei que a Serasa coloca, mas eu tô validando com eles ali se eles vão querer incluir nessa da certa.

**Erika Miwa Takahama:** Tá.

  
  

### **00:12:17**

  

**Guilherme Malinski:** Se precisar vai ser uma coisa simples ali de cópia pra gente pôr, né? Porque no geral a certa já aceita também.

**Erika Miwa Takahama:** Tá.

**Guilherme Malinski:** M.

**Erika Miwa Takahama:** Tá. Então, Luí, eh, sobre esse segundo ponto, eh, no desktop, não sei se o Gui falou isso quando apresentou para vocês, mas no desktop a gente pularia, entre aspas, aquela tela de introdução que a gente tem um textinho básico e aquela tela onde seleciona o tipo de envio, né, se é o documento físico ou se é o documento digital. E a gente já mostra como se fosse a tela de introdução pro desktop, a tela que é o de envio, eh, por anexar, né, o documento que é o documento digital.

**Luiz Morais:** Pronto. Porque não tenho não tenho a captura em desktop, né? Então já vai

**Erika Miwa Takahama:** Exato. É isso.

**Luiz Morais:** direto.

**Erika Miwa Takahama:** Mas qualquer dúvida também você me chama.

**Luiz Morais:** Beleza. Obrigado.

**Gustavo Akira Uekita:** Mais algum ponto?

**Luiz Morais:** Eh, sobre isso não. Eh, durante, aliás, ontem o teve um grupo que o Ronaldo colocou a gente, o grupo de estão criando um agente conversacional.

  
  

### **00:13:33**

  

**Luiz Morais:** E tava dando um erro em documentoscopia. O Henrique Aik, alguma coisa assim, Kawai,

**Gustavo Akira Uekita:** É o

**Luiz Morais:** tava pedindo ajuda lá.

**Gustavo Akira Uekita:** redet.

**Luiz Morais:** Eu analisei, mas a causa não era em Trust, era um handler, um handle lá que ficava ressolicitando a documentoscopia quando recebi um pen eh, em autoepic Lance. Não era no nosso contexto, mas eu já que eu tava lá propus logo fix em aut mesmo. O e o Henrique e o Marcelinho concordaram. Foi bom que eu pegue mais um pouco de contexto. Foi até algo rápido. É só isso. Sou em pós deles?

**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu já fiz a parte de tags, né? Adicionar as tags lá de do STK de documentoscopia. Eles estão enviando os eventos agora para Segment e pro data do Dogbr. Isso vai melhorar nossa observabilidade geral dos SDC, do que que acontece dentro dele. Ã, também fez um fix de da análise da CAF. percebi que tinha alguns alguns, vamos falar assim, algumas análises ficando em pend eternamente, por causa que, basicamente uma das regras lá dentro da CAF que a gente configura tava C. pendente de análise.

  
  

### **00:15:00**

  

**Gustavo Akira Uekita:** O que que acontece quando fica pendente de análise? Tem que ir lá alguém dentro do do da página da CAF, né, dentro da plataforma da CAF e aprovar ou reprovar manualmente. Eu mandei isso pro time de fraude para eles analisarem se a gente aprova, reprova automaticamente nesses casos, tá bom? Porque senão vai ficar pendente para sempre. A gente vai rejeitar quando tiver o worker passado tempo limite, né? a gente rejeita e continua. Só que fica meio estranho porque vai tá em progress, né, a recomendação e meio que não era para ter. E também eu acho que o a política não tá pronta para eles. Falando em política, o driver ficou pronto, a gente já tá fazendo tudo certinho, já testaram, tá funcionando o driver. Então eles devem fazer a política nos próximos dias. Espero eu. E dessa parte da CAF é isso. Eu vou ficar analisando também agora a parte do data dogram, como tá chegando os eventos lá das TEXs. E eu tô conversando com a Eduardo Cot sobre essa action do PM lá em Deb Exper. Além disso, eu tô respondendo, eu tô fazendo o póstmorting dos BOPs, tanto da COT quanto do Ser. A COD nos respondeu, ela falou que provavelmente semana que vem ela vai est fazendo os últimos testes para colocar em produção o certificado novo.

  
  

### **00:16:40**

  

**Gustavo Akira Uekita:** Então, a gente provavelmente poderá fazer a parte de eh desfazer o work around semana que vem. E com isso a gente se não tem mais o problema de ter um certificado de um fornecedor dentro das nossas aplicações de trending. Beleza? da minha parte. É isso.

**Luiz Morais:** Beleza. Acho que com o pós dele vale ver se a causa aí do do da questão de pendente de análise é algo aleatório ou seria algo que se

**Gustavo Akira Uekita:** Ah, não. É, é,

**Luiz Morais:** cancelar vai repetir e vai ficar com o mesmo tempo.

**Gustavo Akira Uekita:** é uma coisa específica.

**Luiz Morais:** Então se cancelar e a pessoa fazer de novo,

**Gustavo Akira Uekita:** É uma coisa específica.

**Luiz Morais:** vai ficar com o mesmo tempo e ela ficaria repetindo.

**Gustavo Akira Uekita:** E não. Sim, é isso mesmo. É.

**Luiz Morais:** Aí nesse caso,

**Gustavo Akira Uekita:** Eh, é.

**Luiz Morais:** vale pensar até e estender algum time out, né? fazer alguma medida que a pessoa possa conseguir.

**Gustavo Akira Uekita:** Ah, não é que pensa assim, a gente tá na CAF, certo? Lá a gente configura regras de eh validação, certo?

  
  

### **00:17:45**

  

**Gustavo Akira Uekita:** Lá dentro do próprio portal da CAF, a gente tem uma regras de validação. O que que acontece? as regras de validação de médio risco e as regras de validação de não tem uma análise pronta, ou seja, não deu para processar. Só elas ficam pendentes. Quando elas ficam pendentes, alguém vai ter que ir lá. Só que a gente não tem esse processo de alguém ir lá no portal da CAF e fazer essa parte de, ah, aprovei ou reprovei, tá? Tanto que mesmo que eu a gente mandasse de novo,

**Luiz Morais:** Esse alguém seria o pessoal do do de risco,

**Gustavo Akira Uekita:** ia dar médio risco,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** ou poderia ser risco, poderia ser formalização, mas só que como é um processo automático no meio da esteira, isso não faz sentido, tá? Pelo menos por mim não faz sentido a gente ter uma decisão no uma decisão sem ter uma política antes também, porque o que que acontece aqui? Eu tô falando da resposta do fornecedor, não tô falando da resposta de uma política que deu guaison ou deu ao reprovado e precisa de uma ação manual. Tô falando de uma resposta do fornecedor que depende de uma ação manual nossa.

  
  

### **00:19:07**

  

**Gustavo Akira Uekita:** Aí é um pouco mais complicado. Tanto que foi uma das coisas que eu pergun como tá configurado agora, né, alguns casos para ver o que que o pessoal de risco

**Luiz Morais:** É só uma última pergunta.

**Gustavo Akira Uekita:** fala.

**Luiz Morais:** Desculpa se você já colocou lá, mas eu não lembro. Tu chegou a ver o volume disso? Tá muito

**Gustavo Akira Uekita:** Sim. Eh, dos 82 casos dos últimos eh 82 eh,

**Luiz Morais:** alto.

**Gustavo Akira Uekita:** casos gerais, né, que deu certo ou deu errado, foram 11. 11. Eh, eu coloquei o número lá,

**Luiz Morais:** Taxa alta,

**Gustavo Akira Uekita:** mas hum é uns 17%,

**Luiz Morais:** né? 17%.

**Gustavo Akira Uekita:** 20%, se eu não me engano, se a gente for pegar em porcentagem. Eh, só que eh muitas desses casos, tá, pessoal, é sping shot. Eu já até vi o que acontece, porque é médio físico. Eh, pensa assim, eu tenho um cliente que meio que deu um print da tela dele e mandou pra gente. Isso é médio risco. Teve alguns casos, a gente já foi pego umas vezes já pela CAF e ela deixou como médio risco pra

  
  

### **00:20:19**

  

**Luiz Morais:** Então, nesse caso aí,

**Gustavo Akira Uekita:** gente.

**Luiz Morais:** provavelmente ser reprovado.

**Gustavo Akira Uekita:** É isso que eu perguntei pro pessoal de fraude. Falei assim: "O pessoal de fraude,

**Luiz Morais:** É isso aí é uma resposta boa.

**Gustavo Akira Uekita:** me responda,

**Luiz Morais:** Ninguém levantou a mão

**Erika Miwa Takahama:** Não seria

**Gustavo Akira Uekita:** po falar aqui." Ah, não. É,

**Erika Miwa Takahama:** pendiciado.

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** é que isso daí é a resposta do fornecedor. Então, não passou pela, não passou nem por formalização e nem passou por por

**Erika Miwa Takahama:** Mas, mas se avançasse paraa formalização,

**Gustavo Akira Uekita:** política

**Erika Miwa Takahama:** eu acho que eles tendenciariam pedindo outro documento.

**Luiz Morais:** É, poderia ser aqui a solução,

**Erika Miwa Takahama:** Então,

**Luiz Morais:** cara.

**Gustavo Akira Uekita:** também. É, é que vamos pensar assim,

**Luiz Morais:** gerar uma análise,

**Gustavo Akira Uekita:** eu preciso que exato eu gerar uma análise no backof.

**Luiz Morais:** gerar uma análise no backoffice e resolve

**Gustavo Akira Uekita:** Porque nem todo médio risco vai ser com Jot.

  
  

### **00:21:04**

  

**Gustavo Akira Uekita:** Aí a gente já estaria fazendo regras de validação anterior, que é basicamente a gente faz, a gente truste já fazer um refluxo a partir de alguma coisa.

**Luiz Morais:** Problema é que aí é tá antes da política,

**Gustavo Akira Uekita:** Isso daqui é antes da política ainda.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Aqui a gente tá falando de resposta de análise do fornecedor pré-política. Ou seja, a política ainda nem foi acionada.

**Luiz Morais:** A menos que mande isso aí para política, a política já devolva que o a partir desse resultado aí já sempre gere uma análise do backf,

**Gustavo Akira Uekita:** Pode ser também.

**Luiz Morais:** igual tá grezone hoje,

**Gustavo Akira Uekita:** A gente pode,

**Luiz Morais:** sempre que cai isso aí, análise de becofs

**Gustavo Akira Uekita:** é, a questão é o que que eu considero isso dentro de trust, porque eu não posso deixar penduste.

**Luiz Morais:** É, tem que ter um status aí diferente para não misturar com os

**Gustavo Akira Uekita:** Eu tem exato.

**Luiz Morais:** outros.

**Gustavo Akira Uekita:** Mas aí a gente pode conversar com fraude e analisar isso certinho, mas eu concordo que seria um refluxo e screenshot.

**Luiz Morais:** Acho que criar um status intermediário, depois na frente mandar pro refluxo,

  
  

### **00:22:06**

  

**Gustavo Akira Uekita:** Eu acho que isso deveria ficar na

**Luiz Morais:** eu acho que mata essa questão aí.

**Gustavo Akira Uekita:** políticas por causa que teria algumas regras adicionais de fraud, por exemplo, se pegou médio risco, mas tem também algo de alto risco, eu acho que vale a pena. Ou tem vários de baixo risco também, como são vários fatores que existem dentro de uma análise da CAF, eu acho mais fácil a o própria análise ser de fraude do que da gente em

**Luiz Morais:** É,

**Gustavo Akira Uekita:** específico.

**Luiz Morais:** faz sentido até mesmo porque as análises estão sendo criadas nesse ponto aí e aí até facilita padrão pós política.

**Gustavo Akira Uekita:** Sim, acho que vai ser bom

**Luiz Morais:** As análises backups estão sendo criad política aí fica até segue o padrão,

**Gustavo Akira Uekita:** isso

**Luiz Morais:** facilita a

**Gustavo Akira Uekita:** sim. de manutenção,

**Luiz Morais:** manutenção.

**Gustavo Akira Uekita:** fluxo continuo mesmo. Ah, não tem nenhuma quebra de expectativas, pelo menos eh pelos

**Luiz Morais:** Então, resum, então resumindo, criar um status intermediário para não misturar com os outros.

**Gustavo Akira Uekita:** pelistrador,

**Luiz Morais:** a gente poder rastrear direitos aí e aí a partir da conversa com a questão de política aí já pode resolver automaticamente gerando essa análise de backers.

  
  

### **00:23:21**

  

**Gustavo Akira Uekita:** isso não vai, isso não causa problemas no fluxo atual, tá, pessoal? Isso não,

**Luiz Morais:** Massa

**Gustavo Akira Uekita:** isso não impacta em fluxo atual por causa que primeiro a gente não tenha nada de político. Depois de um certo tempo a gente rejeita, então o lead vai passar de qualquer forma, mas aí chega informalização de qualquer forma.

**Luiz Morais:** e ele passa, mas ele pode, ele vai com provavelmente vai rejeitar daí vai com informação imprecisa. Então isso impacta na conversão, né? a gente resolver isso daí.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Acho que pode aumentar.

**Gustavo Akira Uekita:** não tem impacto em conversão nesse ponto por causa que você vai ter great zone

**Luiz Morais:** A política não rejeita.

**Gustavo Akira Uekita:** pol é por causa K.

**Luiz Morais:** A política não rejeita a partir dessa informação

**Gustavo Akira Uekita:** Não tem política nessa parte.

**Luiz Morais:** completa.

**Gustavo Akira Uekita:** Lembra que é documentoscopia? É verify AI. Ainda a política ainda não tá pronta. A gente não,

**Luiz Morais:** Não falo depois.

**Gustavo Akira Uekita:** a gente tá chamando MOC por enquanto.

**Luiz Morais:** A política não vai pegar informação eh incompleta.

  
  

### **00:24:10**

  

**Gustavo Akira Uekita:** Isso gera formalização. Isso vai para formalização.

**Luiz Morais:** Tá.

**Gustavo Akira Uekita:** Aí formalização vai decidir a partir do que ele tiver de documento se vai ser aprovado, reprovado. Isso é uma, isso já é uma análise um pouco mais humana, né? depende mais de um critério humano. Não sei se tem uma critério muito subjetivos, mas eh é mais uma checagem humana do que realmente computacional. Nesse caso, a política vai pegar o resultado do analista, ou seja, o analista de formalização falou que foi aprovado.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** É

**Luiz Morais:** é só um último comentário. já tá estressando aqui,

**Gustavo Akira Uekita:** isso.

**Luiz Morais:** mas a gente mandando pro backofice, só quer ajuda, porque essa análise humana a gente vai ficar com dados que a gente pode relacionar, relacionar pra gente entender qual o impacto disso daí acontecendo.

**Gustavo Akira Uekita:** Ah, sim. Mas eh a gente teria que ter o o quanto foi aprovado, reprovado de acordo com o com o step, né? Seria bem interessante, na verdade, pra gente ter noções do de como tá sendo a conversão de dos

  
  

### **00:25:15**

  

**Luiz Morais:** muito que a gente

**Gustavo Akira Uekita:** do posts, né, que a gente tem a noção até

**Luiz Morais:** mapear causa e consequência ficaria muito bom pra gente entender mais ou menos ponta a ponta a gente mapeando

**Gustavo Akira Uekita:** aqui.

**Luiz Morais:** ponta a ponta porque hoje tá acontecendo coisas que a gente não vê aí nesse tipo de lead,

**Gustavo Akira Uekita:** Sim, faria sendido.

**Luiz Morais:** então passo por esse problema, né?

**Gustavo Akira Uekita:** Ah, sim. a gente ainda não tem visibilidade. Tem alguns que ainda tem parâmetros inválidos, por exemplo, que eu peguei era nove, mas aí é outra é outro problema que a gente pode resolver depois. Pode falar

**Guilherme Malinski:** É, o meu era só para perguntar,

**Gustavo Akira Uekita:** aqui.

**Guilherme Malinski:** então a gente já finalizou a renda mínima lá de inclusão dentro do backoffice e também a separação lá do modal que o Thiago comentou acho que anteontem lá que ele tinha finalizada. Eu vou fazer um post disso lá no no na trash que a gente

**Luiz Morais:** Mas não tá em produção ainda não, viu? Opa, n, desculpa. Tá em produção,

**Guilherme Malinski:** ah,

**Luiz Morais:** só que tá aguardando a inclusão de campos da política, né?

  
  

### **00:26:17**

  

**Gustavo Akira Uekita:** Essa tarefa aqui

**Luiz Morais:** Não sei se você vai querer fazer o release agora ou

**Guilherme Malinski:** tá. Ah, não, depois era só quando tivesse realmente disponível para os analistas usarem para eles poderem saberonde que tá,

**Luiz Morais:** depois.

**Gustavo Akira Uekita:** embaixo.

**Guilherme Malinski:** como que vai funcionar a dinâmica lá. Eu entendi que já tinha subido também, mas tá

**Luiz Morais:** É, e esse chamado paraa política ainda está em backlog.

**Guilherme Malinski:** bom.

**Luiz Morais:** O Ronaldo na dele de ontem falou que o pessoal precisa terminar algum sprint urgente lá para poder pegar isso. Então,

**Guilherme Malinski:** Beleza.

**Luiz Morais:** provavelmente pegue na próxima semana.

**Gustavo Akira Uekita:** A parte de renda confirmada já foi,

**Guilherme Malinski:** Tá show de bola.

**Gustavo Akira Uekita:** né, que é a parte do Thago em si, mas a parte de renda mínima precisa ainda ter a parte da política.

**Guilherme Malinski:** É,

**Luiz Morais:** Asim mesmo.

**Guilherme Malinski:** é que um depende do outro ali, então acho que um só nem nem vale a pena o post.

**Luiz Morais:** ficar incompleto porque fica ficaria meio estranho.

**Guilherme Malinski:** Isso.

**Luiz Morais:** confuso um pouco,

**Guilherme Malinski:** O o maior ganha é o renda mínima mesmo ali, mas tudo bem,

  
  

### **00:27:00**

  

**Luiz Morais:** né?

**Erika Miwa Takahama:** Eh, eu só ia falar,

**Guilherme Malinski:** beleza.

**Erika Miwa Takahama:** Gui, eh, para mandar naquele canal de Temp, novos perfis até que lá, não sei lá qual que é o nome, muito grande.

**Guilherme Malinski:** É ele mesmo.

**Erika Miwa Takahama:** Eh,

**Guilherme Malinski:** É isso aí.

**Erika Miwa Takahama:** mas manda talvez um dia antes de lançar em produção, tá? Porque aconteceu com o comercial do Renan mandar,

**Guilherme Malinski:** Tá bom.

**Erika Miwa Takahama:** tipo, de manhã e à tarde tava em produção e eles estavam assim desesperados, coitados. Então, melhor mandar antes de subir

**Luiz Morais:** Então, já tá tudo em produção.

**Erika Miwa Takahama:** tudo.

**Luiz Morais:** Assim que o pessoal liberar os campos da política já vai aparecer lá. Aí se for algum problema, a gente pode eh colocar algum tipo de flag aí.

**Erika Miwa Takahama:** Não acho que é problema, tá? Acho que só a gente saber quando eles vão vão eh entregar as o negócio da política e aí a gente já fala estimativa certinho?

**Luiz Morais:** Não.

**Guilherme Malinski:** Oh. ou eu posso postar hoje e já abrir a trad ir tirando as dúvidas ali também de alguma coisa. Eu marco a Lilian já de crédito lá para que é mais pro time dela e aí eles já vão vendo como que vai ser a dinâmica e aí a gente só avisa quando subir.

  
  

### **00:28:07**

  

**Guilherme Malinski:** Eu já deixo eles meio já antes do susto,

**Gustavo Akira Uekita:** M.

**Guilherme Malinski:** né? Já tá preparado de que vai subir a qualquer momento por conta da política lá. Daí a gente não precisa fazer flag nem nada. Eu já aviso hoje. Então vai ficar no mesmo campinho lá, né, Luiz?

**Luiz Morais:** Boa.

**Guilherme Malinski:** ou renda mínima que eu tinha te pedido lá para ficar, né, naquele junto daquelas condições de proposta lá, né?

**Luiz Morais:** Já está lá.

**Guilherme Malinski:** Ah,

**Luiz Morais:** Aí aparece com o default de vazio no backs,

**Guilherme Malinski:** boa. Ah,

**Luiz Morais:** que é assim,

**Guilherme Malinski:** legal.

**Luiz Morais:** viu?

**Guilherme Malinski:** Ah,

**Luiz Morais:** Mas assim que liberarem os dois campos,

**Guilherme Malinski:** legal.

**Luiz Morais:** já vai aparecer.

**Guilherme Malinski:** Perfeito.

**Luiz Morais:** O formado tá aí no chat.

**Guilherme Malinski:** Boa. Já deixei ele aqui para me acompanhar, então. E aí eu já vou avisar lá hoje, sim, pro pessoal. Show. Belê.

**Gustavo Akira Uekita:** Você

**Guilherme Malinski:** Alguém tem mais algum ponto?

**Luiz Morais:** Beleza,

**Guilherme Malinski:** Show. Então, galera, valeu aí, boa sexta e bom final de semana.

**Luiz Morais:** valeu,

**Erika Miwa Takahama:** Valeu,

**Guilherme Malinski:** Alo.

**Luiz Morais:** pessoal.

**Henrique Luiz Sousa:** Valeu,

**Erika Miwa Takahama:** pessoal.

**Henrique Luiz Sousa:** gente.

**Erika Miwa Takahama:** Ciao. Ciao.

**Luiz Morais:** Nice.

**Henrique Luiz Sousa:** Bom final de semana.

**Gustavo Akira Uekita:** Tá.

  
  

### **A transcrição foi encerrada após 00:29:06**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
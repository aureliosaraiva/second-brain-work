# **ð Observações**  

 ago. 25, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjVUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?usp=drive_web&tab=t.rga6s7j89u80) 

  
  

### **Resumo**

Revisão focada em ajustes operacionais de documentos, melhorias técnicas na integração CAF e atualizações de produção.  
  
**Ajustes de documentos e fluxos**  
A equipe implementou o grupo de documentos de veículo no tipo de nota fiscal. Atividades dos aplicativos foram finalizadas, aguardando definições para testes em produção.  
  
**Integração CAF e refatoração**  
O refactoring da integração resolveu limites de tempo na sessão de captura. O componente já está em produção, dependendo apenas do provisionamento de credenciais de front-end.  
  
**Monitoramento e decisões técnicas**  
Foi decidido utilizar o Datadog para monitoramento imediato devido à latência do Segment. O uso de CSS customizado foi aceito apenas como medida temporária de agilidade.

  
  

### **Decisões**

## **Alinhada**

  - **Consulta ao fornecedor sobre limitações técnicas** O time definiu a estratégia de consultar o fornecedor para tratar das limitações do tempo de sessão de 45 segundos e das opções de customização via CSS.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=r4JEViIIb5IUxFXkbyPBDxIROAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=r4JEViIIb5IUxFXkbyPBDxIROAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Adicionar Grupo: Adicionar o grupo de documentos de veículo ao tipo de nota fiscal. Isso permitirá que o time de alto consiga utilizar esse tipo para notas fiscais de veículos.
  - \[Thiago Lobo da Silva\] Finalizar Modelo: Finalizar o modelo de DTO e resultados por documentos. O PR para estas alterações deve ser aberto hoje, após a conclusão do code review.
  - \[Thiago Lobo da Silva\] Tornar Transições Atômicas: Tornar as transições atômicas na tarefa 3038. Este trabalho visa resolver questões discutidas na semana passada sobre a persistência de resultados.
  - \[Henrique Luiz Sousa\] Consultar Provedor: Consultar o pessoal da certa sobre o limite de 45 segundos da captura e as opções de CSS. O objetivo é verificar se há ajustes possíveis para evitar problemas de usabilidade.
  - \[Luiz Morais\] Provisionar Credenciais: Finalizar o provisionamento das credenciais no front-end. Após a conclusão, realizar o teste de fumaça para validar a funcionalidade de captura em produção.
  - \[Luiz Morais\] Criar Dashboard: Criar um painel de monitoramento do segmento para acompanhar os eventos na CAF. O painel deve facilitar o acompanhamento detalhado dos dados.
  - \[Erika Miwa Takahama\] Verificar Dados: Verificar se os dados no segmento estão sendo exibidos corretamente. Confirmar se a latência D-1 está afetando a visualização correta das métricas.

  
  

### **Detalhes**

  - **Atualização do Grupo de Documentos de Veículo**: Gustavo Akira Uekita esclareceu que está adicionando o grupo "Vehicle Document" ao tipo "invoice" no sistema, corrigindo um problema onde o time de Auto não sabia onde alocar a nota fiscal de veículo. O processo envolve ajustar a relação entre tipos e grupos, que funciona em uma estrutura de um para N ([00:00:29](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.e4z3zo8vfm7d)).
  - **Fluxo de Comunicação e Mensagens**: Luiz Morais e Gustavo Akira Uekita comentaram sobre o alto volume de mensagens em canais de comunicação, observando que o ritmo acelerado de interações dificulta o acompanhamento de todas as discussões em tempo real ([00:07:45](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.km9pjxyu8mae)).
  - **Tendências Tecnológicas e Agentes**: Gustavo Akira Uekita e Luiz Morais discutiram brevemente tendências do mercado, mencionando que a Nvidia tem investido em agentes de código aberto e que o Google ADK com Python pode auxiliar na criação de agentes através de chamadas de API ([00:08:52](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.j9ecy4ysubvn)).
  - **Progresso da Tarefa 302 e 3038**: Thiago Lobo da Silva relatou que o PR 302, referente a uma parte sensível do CR, foi aprovado e implementado em produção sem causar problemas. O trabalho atual foca na tarefa 3038, que visa tornar as transições atômicas e persistir resultados, com a expectativa de abrir novos PRs ainda hoje ([00:10:25](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.pjar9cbxj72z)).
  - **Status do Unico App e Android**: Gustavo Akira Uekita informou que as atividades relacionadas ao "Unico App" e "Unico Android" foram finalizadas. O time aguarda a subida da aplicação pelo time responsável e a definição das políticas necessárias para permitir testes em produção ([00:11:40](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.g69n20opjvvm)).
  - **Prazo e Escopo da Tarefa de Invoice**: Gustavo Akira Uekita detalhou que a inclusão do grupo de documentos de veículo no tipo "invoice" é crucial para o time de Auto, visto que o sistema antes apenas contemplava a categoria de renda (incomment). A entrega desta tarefa está programada para ocorrer até a próxima sexta-feira ([00:13:05](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.u1zmmdu1f7e3)).
  - **Integração CAF e Tratamento de Erros**: Luiz Morais explicou o refactoring realizado na integração com a CAF para solucionar o limite de 45 segundos na sessão de captura. A solução implementada verifica e renova o token automaticamente caso a sessão expire, evitando mensagens de erro genéricas. Henrique Luiz Sousa sugeriu contatar o fornecedor para verificar se esse limite de tempo pode ser ajustado oficialmente no futuro ([00:14:25](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.llz1t199fbzt)).
  - **Uso de CSS Customizado**: Gustavo Akira Uekita, Luiz Morais e Henrique Luiz Sousa discutiram o uso de CSS para realizar ajustes visuais na interface de captura. Embora o uso de CSS próprio seja uma solução temporária para agilizar a entrega, Gustavo Akira Uekita pontuou riscos de manutenção e retrabalho futuro, ressaltando que essa abordagem não deve ser definitiva ([00:19:38](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.j75nyrefi31f)).
  - **Status de Produção da CAF**: Luiz Morais confirmou que o componente da CAF já está em produção, aguardando apenas o provisionamento das credenciais de front-end para iniciar a captura. Henrique Luiz Sousa pediu para ser notificado assim que os testes de fumaça começarem, com a expectativa de que esta solução melhore a conversão na esteira ([00:23:07](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.it84su3rggy8)).
  - **Monitoramento e Dashboards**: Luiz Morais propôs a criação de um dashboard para acompanhar detalhadamente o desempenho da CAF. O time discutiu a dificuldade técnica de monitoramento via Segment, que apresenta uma latência de um dia (D-1) para processar métricas, em contraste com o Datadog, que oferece dados instantâneos para validação imediata do tráfego ([00:24:03](https://docs.google.com/document/d/1UI7ucAgknMqGRATVQVMeHFlci8BrQkvvNEXDohGpgSE/edit?ouid=108913238464406425154#heading=h.ltat0y8hr8hk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=r4JEViIIb5IUxFXkbyPBDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 25, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:29**

  

**Thiago Lobo da Silva:** Вот.

**Gustavo Akira Uekita:** Pá, fala.

**Thiago Lobo da Silva:** Bom dia, mano. Beleza.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo da Silva:** Buenas.

**Gustavo Akira Uekita:** За

**Thiago Lobo da Silva:** Mano, o Vini te chamou aí.

**Gustavo Akira Uekita:** Sim,

**Thiago Lobo da Silva:** Ah, boa,

**Gustavo Akira Uekita:** tô ajudando ele.

**Thiago Lobo da Silva:** boa, boa,

**Gustavo Akira Uekita:** Já tô até fazendo atividade aqui de me

**Thiago Lobo da Silva:** boa.

**Gustavo Akira Uekita:** passou. Basicamente eles estavam com problema que eles não sabiam onde colocar o invoice, né, que é a parte de nota de de veículo. Aí o que que eu o que que eu vou fazer para ele?

**Thiago Lobo da Silva:** Isso.

**Gustavo Akira Uekita:** Eu vou adicionar o grupo Vicle Document dentro do invoice. A gente já tem o tipo invoice, né, que é a nota fiscal. Aí eu vou adicionar um novo grupo nela,

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** porque o que que acontece? a gente em document a gente tem os tipos e os grupos, né? Cada tipo ele é meio que ligado a vários grupos.

  
  

### **00:04:32**

  

**Gustavo Akira Uekita:** É uma relação um para N para

**Thiago Lobo da Silva:** É verdade,

**Gustavo Akira Uekita:** N.

**Thiago Lobo da Silva:** lembrei disso.

**Gustavo Akira Uekita:** Aí o que que eu vou fazer?

**Thiago Lobo da Silva:** Aham.

**Gustavo Akira Uekita:** Eu vou adicionar o invoice. Só tava ligado a incomment. Eu vou adicionar agora o grupo de veículo document. Rapidinho aqui.

**Thiago Lobo da Silva:** Tranquilo,

**Gustavo Akira Uekita:** Tranquilo, tranquilo, tranquilo. Tá quase acabando

**Thiago Lobo da Silva:** né?

**Gustavo Akira Uekita:** já. Falou isso.

**Luiz Morais:** Pessoal, bom dia. Bora. Henrique vai entrar.

**Erika Miwa Takahama:** Bom dia,

**Gustavo Akira Uekita:** Ярик

**Luiz Morais:** Hva a Kira tava igual eu escrevendo lá na Pred, os caras tavam falando tão rápido que eu escrevia quando eu gerava resposta, o pessoal já respondia só, achava sozinho lá.

**Gustavo Akira Uekita:** Ah, sim. Eu eu ia até responder lá, mas os caras responde tão rápido que eu só falei:"Ah, tá bom.

**Luiz Morais:** tava a discussão frenética lá cada minuto, mensagem, mensagens e aí eu preparava mensagem quando depois ele já comentava embaixo que era a própria resposta tinha achado sozinho.

  
  

### **00:07:45**

  

**Luiz Morais:** Eu falei:"Não, melhor deixar esse sozinho aqui".

**Gustavo Akira Uekita:** Se precisarem de nós, que eles falam mais

**Luiz Morais:** Eu gastei,

**Gustavo Akira Uekita:** fácil.

**Luiz Morais:** eu gastei um tempão só lendo lá. Era tantas mensagens,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Henrique.

**Gustavo Akira Uekita:** ainda tinha du tinha duas três tradementando.

**Luiz Morais:** Zé,

**Gustavo Akira Uekita:** Aí vai.

**Luiz Morais:** cara,

**Gustavo Akira Uekita:** Aí eu tô, eu respondi uma e depois eu falei assim:"Se precisar nas outras me

**Luiz Morais:** se não sair daqui, senão eu não faço nada

**Gustavo Akira Uekita:** marco."

**Luiz Morais:** hoje.

**Gustavo Akira Uekita:** Nossa,

**Luiz Morais:** Henrique disse que uns 2 minutos entra.

**Gustavo Akira Uekita:** boa. Ah, bom que já acabou a parte da Único Mobile, agora só questão de ah das políticas em si, né? É, não dá para colocar no ar sem política, fez

**Luiz Morais:** Política não é aquela que vai separar ainda não, né? É só a da S também,

**Gustavo Akira Uekita:** não,

**Luiz Morais:** hein?

**Gustavo Akira Uekita:** mas ao mesmo tempo, como vai demorar praticamente o mesmo tempo, já dá para fazer os dois juntos.

  
  

### **00:08:52**

  

**Gustavo Akira Uekita:** Eu não duvido que demore pelo menos pelo menos umas duas, eu acho.

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** levando em consideração que o time de motor está bem ocupado, né, e eles trabalham com sprints certinhos, então não duvido.

**Luiz Morais:** Motores não tem pressão lá não.

**Thiago Lobo da Silva:** Ja.

**Luiz Morais:** Chega lá e diz assim:"Bota na fila".

**Gustavo Akira Uekita:** Bota na fila. Tem ah, tem pressãozinha às vezes vai tem, sei lá, quando Ronaldo faz um pedido lá e é uma pressãozinha. Mas eh falando em relação a motores, a gente ainda tem que ver a questão dessas separação de políticas que hoje me perguntaram se a gente já separou ou não. Eu falei aqui.

**Luiz Morais:** Meu Deus, trabalhando para as novidades de parou de de aparecer agora procurando, acho.

**Gustavo Akira Uekita:** Cara, tem uma coisinha ou outra, mas são muitas, é muito mais em relação ao que as empresas estão fazendo. por exemplo, ah, tão tentando fazer o a Nvidia, por exemplo, agora tá apostando em agentes, por exemplo, open source,

**Luiz Morais:** É, eita,

**Gustavo Akira Uekita:** que a tá investindo muito nisso agora.

  
  

### **00:10:25**

  

**Luiz Morais:** tem um Google ADK, Google ADK também Python ajudar a fazer agentes,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** né? Você pode chamar, apontar para pra API, né? facilita bastante.

**Henrique Luiz Sousa:** E aí, gente, bom

**Gustavo Akira Uekita:** Henrique.

**Henrique Luiz Sousa:** dia.

**Gustavo Akira Uekita:** Sì.

**Luiz Morais:** Opa,

**Henrique Luiz Sousa:** Desculpem a demora aí, tava terminando outra agenda aqui.

**Luiz Morais:** valeu. Bora começar. Tiag hoje.

**Thiago Lobo da Silva:** Boa. Eh, ontem a 302, que é uma das partes mais sensíveis ali do do CR, foi para pra Doni. Valeu pelo review, pessoal. Ã, eh, a gente tá passando no estado de processe, né? Mas o work el de captura junto com a ingestão. Então, ah, e a gente conseguiu subir ali sem, eh, influenciar na gestão de hoje, né? Ã, então não teve nenhum problema em produção, testamos em staging antes também. Eh, tá em code de review o modelo de DTO e os resultados por eh documentas. O Luiz deixou dois comentários ontem que já foram resolvidos.

  
  

### **00:11:40**

  

**Thiago Lobo da Silva:** Aí eu eh peço o review. novamente de vocês e tô atuando ali principalmente na pode fechar aí, Luiz rapidinho, na 3038, que é que tornar as transições ali atômicas, né? Depois uma discussão.

**Luiz Morais:** Yeah.

**Thiago Lobo da Silva:** que a gente teve na semana passada e também a de persistir o resultado. Aí acho que estamos caminhando bem.

**Gustavo Akira Uekita:** Угу.

**Thiago Lobo da Silva:** Ã, mas quero abrir pelo menos um PR dessas duas aí ainda hoje também sem

**Luiz Morais:** B essa transi essa transição é o ciclo de vida,

**Thiago Lobo da Silva:** impedimento.

**Luiz Morais:** né? Inspiração, finalização.

**Thiago Lobo da Silva:** Isso se terminou uma ingestão, terminou o CR e as duas não influenciam uma na outra.

**Gustavo Akira Uekita:** Boa. Da parte de único Android, né, único app já foi finalizada, então já subimos todos os pers em relação a único app. Só estou esperando agora para subir definitivamente o time de app, fazer a parte de subida do aplicativo e também a parte da política em si, né? A gente tem que esperar as políticas estarem prontas pra gente poder fazer pelo menos um teste em produção.

  
  

### **00:13:05**

  

**Gustavo Akira Uekita:** E como já tá usando o orquestrador, que é de peometria, então já tá feita a parte de fallback também. H da parte de em progress, estou fazendo a adição de vehicle documento válido de invoice. O time de Alto Fim,

**Henrique Luiz Sousa:** Так.

**Gustavo Akira Uekita:** eu acho, pediu para fazer essa parte de adição do de como um grupo

**Luiz Morais:** pessoal de

**Gustavo Akira Uekita:** válido.

**Luiz Morais:** Uber.

**Gustavo Akira Uekita:** Na verdade, é para uma nota fiscal de veículo, né? Porque pensa assim, antes tava só com a nota fiscal relacionado a incomment, né, que é a parte de renda para você provar que sua a renda é válida. Agora a gente tem a nota fiscal do veículo em si, então isso impedia com que os time de alto conseguisse usar esse tipo. Ia ficar com ficar meio estranho, né? Como st de um veículo. Meio que isso não existe. Eu já tô finalizando. Na verdade, isso daí já eu já abri o PR agora. Peço que vocês vejam que eles estão com um prazo bem apertado, que eles têm que entregar isso até sexta, se eu não me engano.

  
  

### **00:14:25**

  

**Luiz Morais:** Deve ser só,

**Gustavo Akira Uekita:** Ah, não,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** não. Só adicionei o grupo Type lá e já era.

**Luiz Morais:** Boa. Eh, para entender melhor, eh, como ontem só pode entrar na Daily fazer um resumo um pouquinho da de antes de ontem. Antes de ontem eu subi uns PRs, eh, porque no review com Érica, a gente tinha Érica tinha questionado a questão do da da mensagem de erro Quando para atrapasso? A de 45 segundos, dava uma mensagem genérica, né? E foi entendido que talvez eh ele tivesse dificuldade por pode até achar que era questões de quadramento, tentar enquadrar melhor, gastar mais tempo ainda e nunca resolver essa mensagem de não ajudar ele. Aí como a mensagem não tinha sido pensado isso, daí a gente eh não tinha protótipo ainda e eu abri esse PR, essa tesc para criar essa tela nova. H, aproveitei, fiz logo o outro PR paraa questão de quando a pessoa troca a captura, quando ela troca a captura, faz o verso, também iria ultrapassar os 45 segundos e a mensagem pode não ajudar nesse caso, porque sempre o a jornada seria mais longa. Então fiz ref para que toda vez que ele abra a câmera ele faça, ele verifique se tá stale o toque de sessão que a CAF tem, os outros não têm.

  
  

### **00:15:58**

  

**Luiz Morais:** E se necessário ele renove para ele ter menos problemas com esse token aí na jornada. Eh, mandei isso daí paraa produção eh ontem, esses PS que restavam para produção. Iniciei a validação em produção, já provisionei todas as credenciais de BEC. A gente tem que entrar, fazer um cadastro lá no portal da carre, cadastrar aplicação, gerar cliente adicente cicl no na CLIT, dei refresh nos plots para pegar e tudo. Agora estou fazendo provisionamento dessas credenciais no fronte também, porque tem que fazer outros cadastros de gerar um token mob, outras coisas que a cap bastante coisa fazendo provisionamento dessas credenciais no fronte e aí fazer o teste de fumaça e começar a soltar alguns lotes e acompanhar para seguir com a validação em produção. O resumo é isso. Enquanto algumas coisas processam, vou ficar fazendo teste aqui no inource, no beneficado. Em resumo, é isso. Sem impedimentos, sem pós dele também.

**Erika Miwa Takahama:** Eh, eu só ia perguntar sobre a questão do tempo, se você chegou a ver se teria como aumentar, se faz sentido, porque que 45 segundos, né?

**Luiz Morais:** É, eu verifiquei em toda a documentação, procurei bastante, não tem. Inclusive esse tempo eles mesmos aumentam.

  
  

### **00:17:31**

  

**Luiz Morais:** Teve algumas vezes que passou de 45 segundos, parece um controle deles mesmos. Não sei se é alguma questão com o troput deles lá. Eh, mas não tem como a gente controlar. Eh, mas eu identifiquei que isso foi pensado só para sessão de captura,

**Erika Miwa Takahama:** M.

**Luiz Morais:** porque existe outro que e é necessário para quando carrega o bando, não chama ele lá, que é o setup que a gente chama, e esse outro paraa sessão de captura. Eh, então não tem como alterar Tá, mas eu fiz esse refractor aí para que toda vez que ele precise desse token, ele vai lá, verifica se tá inspirado, se tiver, ele ele faz a renovação automática e aí evita qualquer tipo de problemas com esse

**Erika Miwa Takahama:** Hum. Ah, tá, entendi.

**Luiz Morais:** tempo.

**Erika Miwa Takahama:** Então, eh, não mostraria aquela tela de erro, então

**Luiz Morais:** É só se ele abrir, passar 40, mais de 45 segundos só tirando uma captura.

**Erika Miwa Takahama:** tem. Tá,

**Luiz Morais:** Aí sim pode acontecer,

**Erika Miwa Takahama:** entendi. Tá,

**Luiz Morais:** mas mesmo assim se tem algumas situações que ele vai lá,

**Erika Miwa Takahama:** mas mal,

**Luiz Morais:** checa,

  
  

### **00:18:28**

  

**Erika Miwa Takahama:** tá,

**Luiz Morais:** verifica que o token inspirou e resolve sem mandar para aquela mensagem, né? Pequeno cenário, só que ele vai acontecer aquilo ali, só se ele demorar demais

**Erika Miwa Takahama:** entendi. Tá.

**Luiz Morais:** mesmo.

**Henrique Luiz Sousa:** esse ponto aí, Luiz, eh você, eh, não achamos onde ajusta isso.

**Luiz Morais:** Não, na documentação dele eu procurei, não tem eh o tempo deles mesmos. Parece que eles já pensaram isso para ser o tempo da Câmara.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Você tem que passar umas 45 minutos tirando a foto. Passou de que isso? Ele passou disso, ele já tira. Mas acho que já tá razoável para tirar foto. O problema é que a forma que a nossa arquitetura tava, ela chamava isso um pouco antes. Aí a pessoa ia ler a tela, ia fazer ler algumas coisas juntando com tempo de captura.

**Henrique Luiz Sousa:** Tá, a gente tem um canal eh de de comunicação com

**Luiz Morais:** passando.

**Henrique Luiz Sousa:** o pessoal lá da certa. Eu vou te adicionar e faz uma consulta com eles ali sobre esse tema. Eh, acho que que vale aí se eles não tiverem para eles adicionarem pelo menos no backlog deles ali pra gente ter isso em algum

  
  

### **00:19:38**

  

**Luiz Morais:** Bom, é bom se eles tiverem pra gente controlar,

**Henrique Luiz Sousa:** momento.

**Luiz Morais:** porque eles controlam, a gente pode controlar praticamente tudo o pael deles lá, credenci

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Tem um ponto em relação a isso que também é o que gostaria de fazer uma indagação a ele sobre a parte

**Henrique Luiz Sousa:** Tá bom.

**Gustavo Akira Uekita:** do CSS, né? A gente tava modificando uma parte do CSS bem na mão, entre aspas, né? como a gente fazia com o Ceraz e não é tão saudável em relação à mudança de opções mesmo. Vocês podem mudar os tipos de seletor, isso pode quebrar o nosso nosso sistema se a gente for atualizando o CSDK sem fazer essa verificação,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** além de um retrabalho bem grande.

**Luiz Morais:** essa parte,

**Henrique Luiz Sousa:** Não.

**Luiz Morais:** iso, essa parte também vale discutir com eles. Eh, é um ponto que eu discuti com Érica lá na no review que a gente fez.

**Henrique Luiz Sousa:** Diet

**Luiz Morais:** Eh, eu fiquei de passar paraa Érica a como fica o semcss. Basicamente fica três quadros. E aí achei ficou bem diferente do protópo, que ele fica o quadro da câmera, um quadro, uma borda deles, mas a borda geral.

  
  

### **00:20:41**

  

**Luiz Morais:** Eh, e aí precisou de um CSS é pequeno para poder tirar essa esses quadros, um monte de quadro. E verificando na documentação dele, né, eh, ele recomenda usar CSS para algumas coisas da câmera que ele não tem nas options, nem nas mensagens. pode alterar comportamento de câmara em options e mensagens, né? Nessa parte não tem. Eles recomendam usar CSS, mas a gente tem o a situação histórica já tiras que desalterou e tudo. Então a gente sabe que existe algum risco SSS, apesar deles terem recomendado, mas acho que vale a gente conversar com eles para ver se eles têm essa opção. E também eu não cheguei a discutir aqui porque eu falei com Érica que eu ia mandar para elas para ver se ela até aceita esse essa versão aí de repente se a gente aceitar. Eh, não seria necessário esse

**Gustavo Akira Uekita:** Sim, é, é exatamente por isso, né?

**Luiz Morais:** CSS.

**Gustavo Akira Uekita:** a gente já tem histórico como certos fornecedores em relação a CSS, principalmente em conflitos entre eles. Isso já ocasionou vári vários problemas pra gente em relação a,

**Luiz Morais:** Isso, pessoal.

**Gustavo Akira Uekita:** é só relação a retrabalho também que verificação de CSS não é tão fácil de pegar, entre aspas por testes.

  
  

### **00:22:00**

  

**Luiz Morais:** Eh, só para sentir um pouquinho mais seguro. E o motivo dessa vez, eh, a gente colocar o FCS. Eh, eu fiz essa análise aí, além da questão da documentação, que eu falei que tem essa recomendação. O bandon dele também eh é UMD, não é não é CDN. Então, tipo assim, não tem risco de quebrar se a gente vê, né? Toda vez que for fazer uma mudança, a gente vai ter que fazer eh pegar o o bano deles, hospedar e fazer o teste. Então, também em tese não teria esse risco da gente deles alterarem se a gente vê o risco que existe é da gente trocar e não fazer o teste, né, não olhar se quebrou alguma coisa. Eh, então para agilizar, resumindo, recurtar a conversa, para agilizar e também não colocar um negócio bem diferente que tava no protótipo, eu apliquei CSS pequeno aí e aí vou verificar tanto com Érica quanto agora o Ricas nesse canal a gente verifica, mas enquanto a gente não mudar não tem risco nenhum que a mudança é por a gente, viu? Então não tem perigo.

**Gustavo Akira Uekita:** Sim, mas trabalho ainda existe e ainda é um trabalho bem grande se eu vou pensar,

**Luiz Morais:** Eh, não tá definitivo.

  
  

### **00:23:07**

  

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Então a gente tem que resolver isso daí. Eu só para agilizar mesmo, aplica esse CSzinho, porque a gente não vai ficar mudando por agora, não tem perigo de quebrar e a gente resolve essa questão em seguida,

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** viu?

**Gustavo Akira Uekita:** M.

**Henrique Luiz Sousa:** Eh, e queria, eu, eu não sei se eu perdi uma partezinha da dele, tá? Mas eh a gente já tá com o componente em produção

**Luiz Morais:** tá tá em produção,

**Henrique Luiz Sousa:** rodando.

**Luiz Morais:** porém ele não consegue fazer a captura ainda porque eu tô provisionando as credenciais, já tá provisionada a deck, inclusive preditas e tudo e agora provisionando fronte.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Aí vai fazer o teste de fumaça e e aí tendo todas as credenciais provisionadas já pode

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** abrir.

**Henrique Luiz Sousa:** Tá.

**Luiz Morais:** Não precisa mais nenhum da PR.

**Henrique Luiz Sousa:** Tá. A gente já tem expectativa para começar hoje.

**Luiz Morais:** Então, hoje é para, Certo? Hoje a deback foi até relativamente rápida.

**Henrique Luiz Sousa:** Tá bom,

**Luiz Morais:** A de front acho que é mais rápido

**Henrique Luiz Sousa:** boa.

  
  

### **00:24:03**

  

**Luiz Morais:** ainda,

**Gustavo Akira Uekita:** Угу.

**Henrique Luiz Sousa:** Beleza. Eh, não, tá bom. Me avisa a hora que for começar a testar. H,

**Luiz Morais:** tá?

**Henrique Luiz Sousa:** a gente tem bastante expectativa de melhorar a conversão na esteira, então vale a gente focar em desbloquear isso quanto

**Luiz Morais:** Boa. E eu acho que a CAF vai ser melhor do que os outros,

**Henrique Luiz Sousa:** antes.

**Luiz Morais:** viu? Porque a tela da CAF mesmo é só tem duas telas, a capturar front e back. E elas funcionam muito bem,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** é muito rápido elas capturam. Não sei se a minha câmera também ver, mas eu tô com uma expectativa muito boa.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Quando terminar aqui, eu vou ver questão de criar um dashboard do segmento pra gente acompanhar direitinho o que acontece na CAF,

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** porque a gente tem controle quase tudo,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** né?

**Henrique Luiz Sousa:** Tá. E o o dashboard que a gente tem de agora de documentoscopia, ele a gente tem o provider lá também, não tem? a gente já conseguiria ativando saber o que tá passando por lá e e validar, né?

  
  

### **00:25:07**

  

**Luiz Morais:** Já só o

**Henrique Luiz Sousa:** Boa. Uhum. Não,

**Luiz Morais:** petráfego.

**Henrique Luiz Sousa:** beleza. Maravilha.

**Gustavo Akira Uekita:** O único problema de segment é que é D-1, né? que a gente tem que esperar pelo menos um dia para fazer a

**Luiz Morais:** É.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** atualização.

**Henrique Luiz Sousa:** É. Aí agora o Data Dog vai ajudar bastante essa valização.

**Erika Miwa Takahama:** As

**Luiz Morais:** Vai. E e eu aproveitei também, coloquei logs, mais logs, quando acontece,

**Erika Miwa Takahama:** dem

**Luiz Morais:** por qualquer tipo de erro, aumentei a quantidade de logs no da capa vai ajudar também.

**Erika Miwa Takahama:** o d -1 da segment que vocês estão falando é só as métricas do da da certa.

**Gustavo Akira Uekita:** é que tecnicamente demora um dia para fazer a parte de ingestão dos das métricas, né? Então só apareceria amanhã, por exemplo, as coisas das as coisas acertas que sairiam hoje.

**Erika Miwa Takahama:** Mas por que que tem esse D

**Gustavo Akira Uekita:** É processamento da própria plataforma,

**Erika Miwa Takahama:** -1?

**Gustavo Akira Uekita:** né, que é do parte do mixpanel de segment que eu lembre por causa que porque,

  
  

### **00:26:10**

  

**Erika Miwa Takahama:** Ah, não sabia.

**Gustavo Akira Uekita:** por exemplo, eu colocava uma coisa na terça, na terça-feira só ia as coisas de terça na quarta. Então, por isso que demorava um pouco para eu fazer a parte de verificação e produção da dos dados que chegavam no segment,

**Erika Miwa Takahama:** Entendi.

**Gustavo Akira Uekita:** etc.

**Erika Miwa Takahama:** Nossa, não sabia que era D1. Porque até se você puxar os dados,

**Luiz Morais:** Se não é legal.

**Erika Miwa Takahama:** tipo, dos últimos s dias, eu acho que o de hoje conta, mas eu posso estar enganada.

**Gustavo Akira Uekita:** Pelo menos das vezes que eu testei era D1, por causa que os eventos em si que só chegavam no dia seguinte, os novos eventos,

**Erika Miwa Takahama:** Caramba,

**Gustavo Akira Uekita:** por exemplo.

**Erika Miwa Takahama:** coisa louca. Tá beleza. Vou verificar aqui também se eu tô vendo os dados errados, tá? M.

**Gustavo Akira Uekita:** M. Tanto que modificações sempre demoravam demorava um dia para ser liquidados, então era bem difícil, era um pouquinho mais chato de testar. Dava para saber que tava enviando pelos pelo próprio Datadock, por exemplo. Você podia ver lá que tava chamando segment, mas o próprio processamento desses dados era um pouco mais demorado. Diferente do rank, o Data Dog é instantâneo. Chegou lá, já dá para saber.

**Erika Miwa Takahama:** Só poderia ser mais tempo, né, do que s dias. Yeah.

**Gustavo Akira Uekita:** É isso é verdade. Podia mesmo. Aí é detalhe. Beleza, pessoal. Mais algum ponto?

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Beleza pessoal?

**Henrique Luiz Sousa:** Valeu, gente. Bom, bom dia para todos aí. não trabalha.

**Gustavo Akira Uekita:** Valeu, pessoal. Bom dia,

**Thiago Lobo da Silva:** Bom dia, time.

  
  

### **A transcrição foi encerrada após 00:28:14**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
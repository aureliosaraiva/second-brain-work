# **ð Observações**  

 dez. 9, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Leonardo Willers Alves Pinto](mailto:leonardo.willers@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEyMDlUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Anotações do Gemini](https://docs.google.com/document/d/17zEgRnp8Rw28ntto2fgyLooxeUZSFXzasWMCxlLAB0k/edit?usp=meet_tnfm_calendar) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?usp=drive_web&tab=t.nentdc17yol5) 

  
  

### **Resumo**

Revisão técnica de alertas com alinhamento de crédito e estruturação de arquitetura via refatoração  
  
**Mapeamento e Ajustes Iniciais**  
Alertas vigentes foram distribuídos para análise e testes em staging superaram instabilidades de concorrência. Eventos de descarte foram integrados às aplicações consumidoras.  
  
**Análise de Crédito Dividida**  
Estratégias de crédito foram estruturadas em fases distintas com limitadores ajustados em mesa. O status cancelado gerou debates sobre clareza comercial.  
  
**Arquitetura e Refatoração Final**  
Estratégias de rollout com feature flags foram propostas para transições seguras. Blocos de análise foram refatorados para reutilização em fluxos principais.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Estruturação da análise de crédito em fases** A divisão da análise de crédito em duas etapas e a necessidade de uma nova etapa de limitadores foram debatidas, avaliando-se a alternativa de consolidar as verificações de alçada na própria etapa de análise de crédito.

  

## **Alinhada**

  - **Envio do evento de motivo de descarte** O envio do evento de motivo de descarte da Low Application para as aplicações consumidoras será possibilitado sem regras de negócio complexas na esteira antiga nesta primeira entrega.
  - **Criação de nova etapa automática de crédito** Será criada uma nova etapa de análise automática chamada 'credit analysis automatic' para incorporar as novas regras de alçada sem alterar diretamente o step legado atual.
  - **Refatoração do bloco de análise de crédito** O bloco de análise de crédito do backoffice será refatorado para se tornar reutilizável e público, refletindo as alterações para múltiplos fluxos simultaneamente.

  
  

### **Próximas etapas**

  - \[Leonardo Willers Alves Pinto\] Ajustar ambiente local: Configurar a variável de ambiente de desenvolvimento com o ID da etapa correto para evitar erros de renderização.
  - \[Renato Filippelli\] Revisar Jira: Verificar a configuração do quadro do projeto para garantir que o ticket de descarte de aplicação apareça corretamente.
  - \[Gustavo Bertolino\] Alinhar status backoffice: Definir uma mensagem clara para o status cancelado na interface do backoffice em conjunto com a Erika Miwa Takahama.
  - \[Vinicius Rodrigues\] Discutir arquitetura de análise: Avaliar com o Marcelo Rodrigues se a verificação de alçada deve ser incorporada na etapa de análise de crédito para simplificar o fluxo.
  - \[Mateus Alcova\] Auxiliar em testes: Ajudar o Leonardo Willers Alves Pinto com orientações sobre os testes da aplicação em ambiente local.
  - \[Gustavo Bertolino\] Refatorar Análise de Crédito: Extrair o bloco de análise de crédito de backoffice para um método público reutilizável. Submeter o código atualizado para revisão em um pull request.
  - \[Vinicius Rodrigues\] Atualizar Workflow Proposal: Implementar a etapa de análise automática de crédito com a verificação de alçada integrada no sistema proposal. Utilizar feature flags para gerenciar a transição entre as etapas de processamento.

  
  

### **Detalhes**

**Mapeamento e Correção de Alertas**: Mariana Munari iniciou a reunião detalhando o envio de um documento ao canal contendo sugestões e dúvidas sobre os alertas vigentes, esclarecendo que melhorias voltadas ao bot de análise podem ser executadas de forma independente, enquanto o mapeamento dos alertas da equipe de reestruturação foi enviado e os demais estão sob análise para posterior repasse aos componentes ([00:03:33](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.dwl7hlx61n08)).

-----

**Testes do Sistema em Ambiente de Staging**: Leonardo Willers Alves Pinto relatou instabilidades durante testes em staging decorrentes de envios concorrentes realizados por outras pessoas no ambiente, levando Mateus Alcova a orientar sobre a configuração local da identificação da aplicação no arquivo de ambiente para evitar telas em branco ([00:06:07](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.8zkxoqi8sexx)).

-----

**Envio de Evento de Motivo de Descarte**: Renato Filippelli informou o alinhamento realizado com Marcelinho, Edu Costa e Aurélio Jad para possibilitar o envio de um evento de motivo de descarte da low application às aplicações consumidoras, detalhando que a implementação está sendo subida em produção e os motivos para reativação de leads na esteira antiga serão mapeados em momento oportuno ([00:07:05](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.qoejji22yrtt)).

-----

**Regra de Refluxo para Direcionamento à Mesa**: Gustavo Bertolino apresentou uma PR para estabelecer que leads com histórico prévio de passagem pela mesa sejam direcionados a ela durante a cadeia de refluxo de renda e situação profissional, mesmo em caso de aprovação automática, requisitando a validação da equipe ([00:10:11](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.sj5xrng9mei7)).

-----

**Implementação de Endereço Incompleto na Esteira**: Mateus Alcova comunicou a conclusão das implementações referentes ao endereço incompleto na low application com a remoção da trava de descarte, registrando que iniciou os testes em staging lidando com a concorrência entre dois microsserviços ([00:10:11](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.sj5xrng9mei7)).

-----

**Correção de Limitadores Definidos em Mesa pelo Pricing**: Vinicius Rodrigues relatou alinhamento com a equipe de pricing para sanar a falha em que os limitadores definidos em mesa não eram aplicados em simulações subsequentes, como na tela de oferta e no cálculo de valor máximo ([00:11:26](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.7hjmko3sn4i6)).

-----

**Captura de Dívidas do Bacen**: Vinicius Rodrigues explicou que, embora a recomendação ideal seja concentrar o cálculo na AC, as limitações atuais exigem que a equipe continue consultando o Bacen RDA, cadastrando os dados na Lap e aplicando a verificação de alçada na etapa de credit limits após a análise de crédito ([00:12:36](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.80fn6pe53jy1)).

-----

**Status Cancelado na Escolha de Proposta no Backoffice**: Gustavo Bertolino apontou um ponto de atenção sobre a exibição do status cancelado na tela de oferta do backoffice durante a reanálise de crédito na cadeia de refluxo, questionando se o comportamento atual é adequado para a visualização comercial ([00:13:57](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.7s1x8v98g95x)).

-----

**Análise Semântica do Status Cancelado**: Renan Santos, Erika Miwa Takahama e Vinicius Rodrigues debateram a semântica do status cancelado na etapa de escolha da proposta, ponderando que a etapa em si não foi cancelada sistemicamente, mas sim a proposta associada, o que pode gerar interpretações equivocadas para a equipe comercial se não houver um termo descritivo mais adequado ([00:15:13](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.ce7oje50qhvq)).

-----

**Divisão da Análise de Crédito em Duas Fases**: Vinicius Rodrigues explicou a necessidade de estruturar a análise de crédito em duas fases distintas, separando a avaliação de política da verificação posterior de alçada baseada nos limitadores, com o objetivo de preservar o subrecurso da Lap contra alterações indevidas após a aprovação inicial ([00:26:30](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.h1xm5qacnfgd)).

-----

**Abordagem de Macroetapas no Orquestrador**: Renato Filippelli e Vinicius Rodrigues discutiram se a validação de alçada deveria ser incorporada como uma macroetapa ou mantida separada, visando manter o orquestrador agnóstico em relação às regras de negócio de produtos ([00:28:38](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.3hgygnjztyne)).

-----

**Participação de Marcelo Rodrigues na Discussão de Arquitetura**: Marcelo Rodrigues participou da discussão para ponderar sobre o conceito de macroetapas no orquestrador, sugerindo testes em ponto temporário para avaliar a viabilidade de estruturação sem duplicação de dados ([00:33:25](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.ptsts0wm11sa)) ([00:37:52](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.lniulgykd7x)).

-----

**Impacto da Análise de Crédito em Duas Fases no Subrecurso da Lap**: Vinicius Rodrigues avaliou os trade-offs técnicos de incorporar a consulta ao Bacen e a verificação de alçada em um único bloco de análise de crédito, ponderando sobre o custo de reprocessamento e a necessidade de garantir a idempotência em cada etapa ([00:35:27](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.1or0yisi143m)) ([00:39:19](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.aa426tloeniy)).

-----

**Uso de Filas e Multiplexação no Orquestrador**: Marcelo Rodrigues e Vinicius Rodrigues discutiram o emprego de filas multiplexadas no orquestrador para reaproveitar estruturas de processamento e tratar eventuais falhas sem elevar excessivamente a complexidade sistêmica ([00:42:23](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.w2xtpf2h6g23)).

-----

**Estratégia de Rollout com Novo Nome de Etapa**: Marcelo Rodrigues sugeriu a criação de uma nova etapa denominada análise automática de crédito em conjunto com o uso de feature flags para realizar uma transição gradual e segura, descontinuando o fluxo legado de forma controlada ([00:44:18](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.mco7k4b2mprw)) ([00:47:43](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.iipotmrmifsh)).

-----

**Refatoração do Código para Reutilização de Cadeias**: Gustavo Bertolino propôs extrair o bloco de análise de crédito do backoffice para um método público reutilizável, assegurando que a alteração reflita de maneira unificada tanto no fluxo principal quanto nas cadeias de reanálise ([00:51:21](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.a9j9nh35fpw1)).

-----

**Alinhamento Final sobre Formalization Analysis e Conclusão**: Vinicius Rodrigues pontuou que etapas como formalization analysis também concentram múltiplas atribuições funcionais, e a equipe encerrou a reunião após consolidar os entendimentos para prosseguir com as implementações e refatorações acordadas ([00:53:45](https://docs.google.com/document/d/1bJPWwnLpN_Xk2BcmxJLidRhWaJO-I9hmJH0DJFfFuOY/edit?ouid=108913238464406425154#heading=h.3fm4l1guccpq)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LBI-CwOH3Pw5wt7w6UqzDxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 dez. 9, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:01:29**

  

**Leonardo Willers Alves Pinto:** Opa\! E aí, Ren?

**Renan Santos:** E aí, bom dia.

**Leonardo Willers Alves Pinto:** Bom dia.

**Renan Santos:** Tô no caminho para aqui. Pouco mutado para ouvir barulho do

**Leonardo Willers Alves Pinto:** Aí, fica em paz.

**Renan Santos:** Eu

**Leonardo Willers Alves Pinto:** Tá trânsito hoje. Pera aí, pera aí.

**Renan Santos:** vou à técnica. É bem pertinho.

**Leonardo Willers Alves Pinto:** Ah\! Ah\! Você mora aí perto?

**Renan Santos:** Não, não venho. Eu venho, eu venho. Eu sou de Curitiba. Eu venho para cá só para in personar perto d para ir a pé,

**Leonardo Willers Alves Pinto:** Ah, é verdade. Você é de Curitiba.

**Renan Santos:** né?

**Leonardo Willers Alves Pinto:** É verdade. Eu esqueço aqui.

**Erika Miwa Takahama:** Bom dia,

**Leonardo Willers Alves Pinto:** Bom dia, Erica. Ja.

**Gustavo Bertolino:** Bom dia,

**Vinicius Rodrigues:** Bom dia,

**Leonardo Willers Alves Pinto:** อ

**Mateus Alcova:** Bom dia, pessoal.

**Gustavo Bertolino:** Pessoal,

**Mateus Alcova:** Bom dia,

**Gustavo Bertolino:** bom dia.

  
  

### **00:03:33**

  

**Gustavo Bertolino:** Bom dia.

**Mariana Munari:** Gente, pode começar.

**Gustavo Bertolino:** Acho que podemos Sim,

**Mariana Munari:** Eh, bom dia, primeiramente, né, começar aqui por mim. Eh, sobre essa primeira tarefa aqui, eu mandei para vocês um documento lá no canal, não sei se alguém chegou a ver, se não deu tempo ainda, tem algumas sugestões e algumas dúvidas, né, em relação aos alertas que a gente tem hoje aí. É, beleza. Só que tem alguns que eu já consigo fazer, né, que não precisa da, tá? Não preciso eh de vocês porque é mais questões de melhoria também na questão do bote lá de análise, só que eu não puxei ainda porque eu tava eh nessa outra tarefa aqui que é aquela parte do mapeamento dos alertas que a gente tem no no nosso canal. Aí os alertas que a gente tem do pessoal de reestruturação, já tô mandando para eles e os outros eu tô entendendo aqui como eu posso corrigir para poder passar pro pessoal de componentes também. E da minha parte é isto alar. American.

**Leonardo Willers Alves Pinto:** Boa. Bom, gente, o meu ontem eu tava testando, Vini até me deu um apoio lá com algumas coisas que eu não, com algumas perguntas lá, coitado dele.

  
  

### **00:06:07**

  

**Leonardo Willers Alves Pinto:** Mas eh eu subi paraa Stage, consegui testar o problema que em Stage tá meio que tipo toda hora tem alguém subindo alguma coisa e aí tipo na hora que eu tava testando funcionou. Aí tipo depois que eu fui testar de novo para gravar o vídeo, já tinham subido outra coisa em seguida já. Aí o até o Alcova tinha me falado: "Ah, tenta testar em stage eh, localmente aí e não consegui." Aí depois você puder dar um dar um help.

**Gustavo Bertolino:** É, eu acho que subcal é seguir o ridm ali. Ô, ô, Léo. E aí você força a lap, pega uma lap porque precisa colocar lá no env, pega uma lap existente e coloca no step que você deseja. Tipo, força no step que você quer para ver o comportamento ali, sabe?

**Leonardo Willers Alves Pinto:** É, então eu tô achando estranho que na hora que eu subo o local, a tela toda fica em branca. Eu tô usando o mesmo authentication do lead staging, mas eu não entendi o que que

  
  

### **00:07:05**

  

**Gustavo Bertolino:** Eh,

**Mateus Alcova:** É na aplicação root lá você precisa colocar no Env de dev a lapid, sabe? Ela não vai pegar pelo URL local, sabe?

**Leonardo Willers Alves Pinto:** Ah, beleza.

**Mateus Alcova:** Talvez faltou isso, mas a gente fala depois. Eh, bora falar.

**Leonardo Willers Alves Pinto:** É quando você tiver um tempo depois.

**Mateus Alcova:** Aham. um to.

**Leonardo Willers Alves Pinto:** Ah,

**Mariana Munari:** Marcelin não tá aí, né? Quer falar alguma coisa?

**Renato Filippelli:** Oi, bom dia, pessoal. Eh, Mari, dá um refresh aí. Vamos ver se o Cláudio conseguiu até impotalizar. Não, eu acho que tá no board errado as minhas meus giras aqui. Mas bom, eu mandei ali no para vocês no canal um refinamento a que eu alinei com o Marcelinho, com Edu Costa, com Aurélio Jad a gente mandar um um evento de motivo de descarte da Low Application para as aplicações consumidoras conseguirem saber que aconteceu alguma coisa e fazer alguma coisa. Eh, na prática, a gente vai reviver o lead na serra antiga por alguns motivos, mas essa primeira entrega é a gente possibilitar o envio do evento com essa informação.

  
  

### **00:08:33**

  

**Renato Filippelli:** Tô subindo agora em stage. É, desculpa, tô subindo em produção o evento. E a próxima etapa é a gente mapear no na esteira atual, na esteira antiga, quais eh motivos a gente vai habilitar para reviver na ser antigo. esse esse a lista dos motivos ou quais aí eu compartilho com vocês em outro giro, tá?

**Gustavo Bertolino:** É porque lá no artefato não tinha definido ainda, né, do ponto de vista de negócio, produto, quais os motivos seriam, né?

**Renato Filippelli:** Isso. A nossa ideia foi quebrar a aplicação do low application, enviar para quem eh essa informação, né, possibilitar o envio. E aí a regra de negócio de quem vai fazer o que com essa informação vai ficar na na estira legada. É isso. Não sei porque não apareceu aí o giro. Estranho. Eu vou dar uma revisada. Criou no OL mesmo. Nosso board é OL, né? É.

**Gustavo Bertolino:** Eh,

**Renato Filippelli:** Depois eu dou uma olhada. Que isso?

**Mariana Munari:** Gustav

**Gustavo Bertolino:** Boa. Tem essa esses essa stack de perr ali do de forçar o o lead pra mesa quando ele já tiver uma quando na no seu ciclo de vida ele já tiver ido para paraa mesa alguma vez.

  
  

### **00:10:11**

  

**Gustavo Bertolino:** Ah, isso ali na cadeia ali de refluxo. Então, se o lead passou alguma vez pela pela mesa e depois ele cai cai na cadeia de refluxo ali de renda e situação profissional, ah, e mesmo que ele tenha sido, mesmo que ele seja aprovado na etapa automática, ele ainda assim vai ser derivado pra mesa ali, porque em algum momento antes ele foi derivado pra mesa. Então, a gente alinhou essa regra ontem. Então esse PR diz respeito a isso aí, se puderem dar um approve lá, já tem evidências lá no PR. E aí o próximo passo seria hã já fazer a liberação da flag ali do orquestrador e logo em seguida a liberação do backoffice. Yes.

**Mateus Alcova:** Boa, pessoal. Eh, do meu lado, referente ao endereço incompleto, então, por assistir na nossa esteira, eh, eu já implemente fiz todas as eh implementações, tanto na low application ali de retirando a trava, né, para não descartar. Eh, e aí eu tô com cenários de teste e já tô iniciando uns testes aqui, tá? testar em stage. O desafio vai ser testar em stage duas,

  
  

### **00:11:26**

  

**Renan Santos:** M.

**Mateus Alcova:** dois microsserviços bem concorrentes ali. Eh, mas assim que tiver tudo validado, tudo certinho, com todos os critérios aceitos aqui, eu mando para review, tá? As PR estão criadas, né? Mas só queria validar antes. E é isso.

**Mariana Munari:** B

**Vinicius Rodrigues:** Boa. Vocês conseguem me ouvir?

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** Boa. Tá bem lento aqui. Eh, ontem a gente teve um papo ali com o time de pricing. Eh, então al alinhamos aquele problema que nós identificamos, né, que é os limitadores definidos na mesa não estavam sendo acatados nas simulações sequentes, né, por exemplo, na tela de oferta ou para calcular o valor máximo. E aí eles já corrigiram isso, era uma correção simples. Eles só esqueceram, eles só não não se atentaram a esse detalhe, né, que os militadores definidos em mesa tem que valer por toda a jornada. Então, já corrigiram isso. E a outra questão que a gente também debateu com eles é sobre eh habilitar ali a captura de dívidas do Bassem para todos os leaders.

  
  

### **00:12:36**

  

**Vinicius Rodrigues:** a gente entendeu a eles eh o Marcelo da sugestão, né, de que isso tem que dar dentro da AC, porque hoje a AC ela já calcula o valor das dívidas do bar 100, porém ela não detalha, ela não consegue, ela não manda pra gente os detalhes de de cada dívida. Então, mas e aí o ideal seria esse, mas enquanto motores ainda não faz isso, a gente vai continuar fazendo do nosso lado, tá? que é bater no bac RDA, pegar essas dívidas e cadastrar na Lap, porque se o lead dele vai paraa mesa, essas essas dívidas estarão detalhadas lá. E aí o a solução paraa alçada vai ser como a gente combinou mesmo, tá? Depois de análise de crédito, a gente passa ali pelo step de limiters, né? Crédit limits. E é isso aí. Eu tenho só um um detalhe que eu posso falar no póst dele.

**Gustavo Bertolino:** Eu

**Vinicius Rodrigues:** E caí. Io valeu.

**Mariana Munari:** Marcelin tá aí a mais algum ponto daqui?

**Gustavo Bertolino:** tenho um post também do backoffice ali da tela de de oferta quando o status for

  
  

### **00:13:57**

  

**Vinicius Rodrigues:** Yeah.

**Gustavo Bertolino:** canceled da do cardzinho ali de de backofice

**Renan Santos:** Boa. Vamos pro pós então. Quer quer começa com o teu então, Gustavo. Ah, o V, V Vou já também.

**Gustavo Bertolino:** tá o meu é rápido, é só para entender como que a gente vai, se a gente vai seguir da maneira como está ou se a gente vai fazer algum ajuste aqui no backoffice. que é quando esse step aqui de escolha da proposta eh lá na cadeia de refluxo, quando tiver uma reanálise de crédito, se tiver algum step pendente ou concluído dessa etapa aqui, ela vai ser cancelada para rodar reanálise de novo, porque logo em seguida vai ser reaberta uma nova uma um uma nova precificação. Então vai reabrir o proposal plan e o proposal choice se for aprovado o proposal plan. Nesse meio tempo vai ficar canceled aqui. E pelo que eu tava vendo aqui dos testes, ele só vai ficar com status canceled. Ele não vai colocar nenhuma mensagem aqui pro pro consultor comercial. Eu acho que é para esse para esse primeiro rollout seria seria interessante colocar alguma mensagem dizendo, ó, tá em reanálise, alguma coisa assim ou segue como tá?

  
  

### **00:15:13**

  

**Renan Santos:** O nome do status novo é canceled.

**Gustavo Bertolino:** É, a gente a gente vai fazer a gente a gente alinhou de quando tivesse a reabertura da da análise de crédito, a gente colocar cancelaria o as ofertas que estiverem que estivessem em aberto ou que estivessem concluídas, mas ainda com lead ali na etapa de de reanálise, né?

**Renan Santos:** Tá aí, só antes da Érica comentar, eu acho que a gente não apeiou esse status, né? Não existe um texto cancelado que aparece ali, imagino eu, porque na época não existia essa esse status pros customer. Então, o mais provável se o que aconteceria, tá? Pode ser que ele fique só uma bolinha cinza vazia, não tem um texto.

**Gustavo Bertolino:** Não, eh,

**Renan Santos:** Não sei o que que ele fez.

**Gustavo Bertolino:** eu já eu já validei isso. Ele mostra o cancelado em vermelho, então ele faz um depara do status.

**Renan Santos:** Ah,

**Gustavo Bertolino:** Tem, ele só não mostra nenhuma mensagem. Então, talvez pro consultor ali, eu acho que ele vai. É bom, é bem provável que ele vai saber que tá em reanálise ali, mas pode ser que ele não saiba.

  
  

### **00:16:15**

  

**Erika Miwa Takahama:** É que eu não sei se vai saber porque vai est alguma alguma tag lá em cima, não, né? A gente não dá status lá em cima. Eu acho legal a gente dar assim na tag, é que eu levantei a mão porque esse é um status novo que vai ser específico para esse momento ou ele vai ser reutilizado para outras coisas futuramente? M.

**Gustavo Bertolino:** é para esse momento por enquanto, mas pode acontecer que outras pode ocorrer de outras cadeias de refluxo também precisarem cancelar o eh fazer o cancelamento ali da dessa etapa, né?

**Vinicius Rodrigues:** já é usado inclusive para residência, tá? A gente cancela a coleta de residência caso o endereço seja modificado. Так.

**Renan Santos:** É, mas acho que não tem um, não dá para mapear o status aqui. Porque a semântica do status é cancelado. Não faz sentido eu colocar um outro texto, porque ele pode ser cancelado por outro motivo. Se eu falar que tá em análise é uma coisa, posso ter cancelado residência, por exemplo, cancelou porque não vai pedir mais.

  
  

### **00:17:13**

  

**Renan Santos:** Seria o que até o que o Renato colocou, seria tipo skipedit, por exemplo, que é um outro contexto. Eh, eu não sei. E acho que não é bom colocar cancelado porque é uma step obrigatória, né? Não faz sentido,

**Erika Miwa Takahama:** Também acho que não é.

**Renan Santos:** não faz sentido a oferta ser cancelada, sabe?

**Erika Miwa Takahama:** E assim, ler cancelado aqui embaixo, eh, eu sei que não vai est talvez descontinuado lá em cima, mas ler cancelado aqui embaixo me dá a impressão de que foi cancelada a proposta, né? A gente tava falando que a escolha da proposta foi cancelada. É meio estranho. Eh, eu acho que deveria ser um outro termo, só que eu tô em dúvida qual o que deveria ser. Você tinha falado em análise, né? Ah,

**Gustavo Bertolino:** Então, eh, um texto auxiliar, mas o status continuaria como canceled ali, porque a proposta foi de fato cancelada, né?

**Erika Miwa Takahama:** É, mas só que ele vai ter a possibilidade de de escolher novamente, né?

**Vinicius Rodrigues:** depois de passar pela análise de crédito,

  
  

### **00:18:09**

  

**Gustavo Bertolino:** Ele vai porque depois de passar pela reanálise

**Vinicius Rodrigues:** né? E aí pode ser que ele não tenha

**Renan Santos:** Mas você você entende,

**Gustavo Bertolino:** Так.

**Renan Santos:** você entende? Ó, só só para entender aqui, ó. Escolha da proposta, tá? Uma coisa é a proposta, uma coisa é a etapa. A etapa não foi cancelada, a proposta foi cancelada. Por isso que eu tô achando estranho ter esse step de status de cancelado aqui, porque na prática ela não foi cancelada, ela só tava em aberto e a gente tem que trancar, né, tipo, o professor não poder selecionar uma oferta. Eh, acho que aqui isso que causa confusão aqui, tá? Porque, o outro exemplo que vocês deram de residência, eu entendi que quando cancela não precisa mais colocar residência, não precisa mais subir um documento.

**Vinicius Rodrigues:** Não,

**Renan Santos:** Aí é cancelado mesmo ou não?

**Vinicius Rodrigues:** não, não necessariamente. É, a gente,

**Renan Santos:** Ainda ainda é estranho.

**Vinicius Rodrigues:** a gente é porque veja bem, ó, a gente identificou que houve uma mudança,

  
  

### **00:18:54**

  

**Gustavo Bertolino:** Угу.

**Vinicius Rodrigues:** vamos falar de residência que é mais simples. Houve uma mudança no endereço, porém a gente já tem um step de coleta aberto. A gente precisa cancelar essa step porque nesse refluxo a gente pode eh,

**Gustavo Bertolino:** Зат

**Vinicius Rodrigues:** por exemplo, originar outra step de coleta. Então, a gente teria duas na mão e aí o orquestrador o orquestrador esperaria as duas serem concluídas para poder avançar. Porque ela sempre viria, ela sempre ia no cancelador até que não, mas o BFF, o front end, né, o custom journey web, ele sempre ele veria, pô, tem uma tesque pendente ainda de coleta e aí ele redirecionaria o lead para pro ID de coleta, mesmo já tendo coletado e o documento validado.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Por isso que esse step tem que morrer.

**Gustavo Bertolino:** eu ia comentar, é, eu ia comentar justamente isso que o V falou do ponto de vista do front, é ruim esse esse step, porque na a etapa de fato ela vai ser reaberta a escolha da oferta, mas do ponto de vista aqui do da da sequência da cadeia ali do orquestrador, eu preciso ter um status ali eh mais explícito e para ele ter um fluxo determinístico, porque senão vai cair no que o Vini falou, ele vai est como pend ali, eu posso gerar um efeito colateral que eu não desejo, que reabrir de novo a coleta ou a escolha ali ficar pendente, ele aparecer de novo a escolha da oferta, né?

  
  

### **00:20:09**

  

**Gustavo Bertolino:** sendo que não, que não pode ocorrer porque a reanálise tá em andamento ali.

**Renan Santos:** Tá, eu tô entendendo que é um status que para nós ele é um status mais sistêmico.

**Gustavo Bertolino:** Isso,

**Renan Santos:** É só para eu poder ignorar aquela step, porque eu não tenho opção de excluir ela, por exemplo.

**Vinicius Rodrigues:** Exato.

**Renan Santos:** Ela tem que desistir ali.

**Gustavo Bertolino:** exato. Eu é, na verdade, eu crio outro outro outro step do mesmo tipo que é o proposal choice e aí eu coloco ele como canceled, né? Então o o orquestrador vai olhar esse step e o front vai sempre olhar o último step, né? Então, ah, tá cancelanding, então eu não mostro a oferta. Agora, se se eu deixo como pending, aí isso gera efeitos colaterais ruins e eu não consigo controlar tão de maneira tão determinística o fluxo ali do lado do do orquestrador também.

**Renan Santos:** Tá. É, acho que a gente vai ter que pensar melhor, cara. Porque pense no front, por exemplo, do cliente lá na na hub. Que que eu coloco lá de status?

  
  

### **00:20:57**

  

**Renan Santos:** Porque o o front ele vai mapear status da Lap. Ele não vai ter uma lógica para ficar pensando porque que o status é aquele. Vou mostrar cancelado pro cliente. A oferta não aparece,

**Gustavo Bertolino:** Não,

**Renan Santos:** né?

**Gustavo Bertolino:** aí aí a gente a gente já fez a tratativa aqui do lado da hubo do lado do widget. Então assim, se tiver com status canceled ou pending com a reanálise em aberto, ele não vai mostrar a tela. Não é questão de, ah, ele não sabe o que fazer, o front já sabe com essas implementações que a gente fez agora. A questão é o backoffice. O backoffice que não tá que não tá da maneira como está, não está lidando tão bem com esse com esse cenário. Só tá aparecendo como cancelet.

**Renan Santos:** Tá, a gente tem um statum disponível ali embaixo. Éca, você lembra o que que é ele? É quando a STEP não existe,

**Erika Miwa Takahama:** É quando eh ainda não foi liberado porque tá pendente de outras coisas para acontecer.

  
  

### **00:21:50**

  

**Renan Santos:** é que para mim seria o status que a gente precisa aqui. A oferta não tá liberada ainda porque ela tá dependendo de alguma outra coisa.

**Gustavo Bertolino:** Im seria in

**Renan Santos:** Na prática tudo aqui seria disponível, né?

**Vinicius Rodrigues:** Угуm.

**Renan Santos:** Se eu tivesse rodando uma análise de crédito, não, não precisa,

**Gustavo Bertolino:** não,

**Renan Santos:** né?

**Gustavo Bertolino:** as outras coisas podem ficar abertas.

**Renan Santos:** S. Correto. Elas continuam abertas que ele pode seguir, só oferta que não, mas seria um status de disponível, né?

**Gustavo Bertolino:** Hum.

**Renan Santos:** Que é isso pensando em texto aqui, né? Não que na step precisaria estar lá assim. Boa. Eh, tem que pensar aí, tá? Como que a gente trata? Mas se vocês já trataram no fronto, não sei bem qual foi a regra que foi feita lá. Dá para tentar algo parecido aqui, mas aí só alinharia com a Érica para ver a questão de texto, explicar-lhe o que que foi feito no front, no fronte do cliente, no caso, né, para pra gente repensar o que colocar aqui, tá?

  
  

### **00:22:38**

  

**Renan Santos:** Aqui é menos crítico porque não é o usuário final, só que o pessoal se perde também com esses status, né? Se colocar cancelado eles podem confundir. Agora que eu falou que a step foi cancelado e tal.

**Gustavo Bertolino:** É, eu eu já penso no cenário em que o pessoal do comercial já vai acender os olhos ali falar: "Ó, pessoal, como assim tá cancelado?" Né? Não cancelei. O cliente não cancelou nada.

**Mateus Alcova:** É, ou até ir para descartar a Láp, né, Go? Imagina caso drástico.

**Gustavo Bertolino:** É, ó. É verdade, Mat. Bom ponto.

**Renan Santos:** Boa. Aí tem essa questão só para destravar aqui a entrega e tem a questão mais conceitual do status cancelado, tá? Que eu também acho estranho a gente usar para step, porque a step em si não foi cancelada.

**Gustavo Bertolino:** Mas, mas veja, Renan, a do ponto de vista sistêmico, ela foi cancelada. Ela foi cancelada porque vai reabrir outra. Então, assim, ela ela não atualiza o que existe, ela cria uma nova. Então assim, aquela que tava a a aquela que que tava pendente, ela foi sobrescrita por uma nova que foi que realmente tá tá ali com status cancel.

  
  

### **00:23:45**

  

**Gustavo Bertolino:** E de fato, nesse meio tempo, a proposta que tava ali viva, ela ela morreu, ela não vai ser mais válida. Então, no ponto de de sistema, conceitualmente falando, a proposta tá cancelada. Yeah. Nesse nesse intervalo de tempo ali.

**Renan Santos:** Para mim é, mas acho que eu é porque a gente tá é que tem os dois conceitos. Eu tenho conceito da step da LAP, que eu concordo que no fluxo dela, ali, porque eu falei que é sistêmico, né? Mas da orquestração que a gente faz aqui é um resultado, deveria ser um resultado terminal para steps. Normalmente ela foi concluída, rejeitada, deu erro, eu tenho uma ação para fazer, foi greyzone, ela não retorna sozinho, ela retorna se eu é, poderia ser tipo alguma coisa ali de de enfim que ela não retorna mais. Nesse caso, não é não é o caso. Tipo, para mim ela é pending ainda,

**Vinicius Rodrigues:** Não é porque veja bem,

**Renan Santos:** ela não foi cancelada. A oferta,

**Vinicius Rodrigues:** ela foi cancel.

**Renan Santos:** pô, a seleção da oferta que o cliente escolheu foi cancelada, a etapa não, a etapa ainda tá pendente porque ele tem que escolher de novo.

  
  

### **00:24:44**

  

**Vinicius Rodrigues:** Ah,

**Renan Santos:** Só que eu entendo o que você,

**Vinicius Rodrigues:** boa.

**Renan Santos:** eu entendo que a gente tentou resolver, que é, ele não pode selecionar ainda uma oferta enquanto eu tiver qualquer etapa,

**Gustavo Bertolino:** Exato.

**Renan Santos:** mas não sei se a status da da step que deveria representar isso,

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** É o isso.

**Renan Santos:** né?

**Gustavo Bertolino:** o bloqueio já ele já ele ele já tá ele já tá garantindo que a calculadora ali não vai

**Renan Santos:** Угу.

**Gustavo Bertolino:** ser mostrada de fato, porque ela ela tá olhando ali o step de todos os steps de de crédito, mas o ponto é o status, né? o status no card ali. Isso que vai, isso que pode gerar uma, uma interpretação errada ali.

**Vinicius Rodrigues:** Isso é um ponto que, por exemplo, é oferta, é porque ele ele vai ter que escolher uma uma outra uma oferta, né? ele tem que passar por essa etapa de novo. Mas residência, por exemplo, até a gente eh cancelou a coleta, mas talvez na próxima não foi refluxo, ele vai ser dado como isento.

  
  

### **00:25:37**

  

**Vinicius Rodrigues:** E aí essa tesque de coleta, ela não precisa mais existir. Então por isso que não dá para voltar ela para pend, não dá para deixar ela como pendente porque ela ela finalizou ali, a gente vai rodar o refluxo, a gente pode ou não precisar de uma nova coleta,

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** mas pode ser que não, caso ele seja insento. Então tem esse detalhe também que cancelou aquela tarefa porque ela ela pode não mais ser reaberta, sabe?

**Renan Santos:** Entendi.

**Vinicius Rodrigues:** Boa. Mas aí conceitos, né? A gente tem que semântica,

**Gustavo Bertolino:** Tá. Eh, então é verdade,

**Vinicius Rodrigues:** na verdade.

**Gustavo Bertolino:** bem problema semântico mesmo. Eh, tá, vamos conversar então, Érica, pra gente ver um uma solução para isso. Pode ser.

**Erika Miwa Takahama:** Uhum. Pode ser.

**Gustavo Bertolino:** Troca ide.

**Erika Miwa Takahama:** Eu tô pedindo ajuda também pro Cloud aqui pensar em alguns nomes e aí eu chamo você no slide.

**Gustavo Bertolino:** Fechou.

**Renan Santos:** Boa. Tinha um outro pós do Vined, né?

**Vinicius Rodrigues:** É boa.

  
  

### **00:26:30**

  

**Vinicius Rodrigues:** É um detalhe que eu peguei aqui, tá? Que que acontece? Eh, hoje a gente hoje a gente tem aquele subrecurso c análise da Lap que é usado que é usado por pricing para para ver quais quais foram os limitadores sobrescritos, né? Além das dívidas do BACEN. Então hoje quando a gente aprova nascer, a gente já a gente já escreve nesse a gente já muda o status desse desse subrecurso para aprovado. E aí depois que aprova você não pode mais alterar aquele subrecurso, tá? Ele fica ele ele não é mais editável. Porque a gente isso foi porque que a gente negociou com pricing, porque o receio deles era ter esse recurso na LAP que é alterado por qualquer um, por qualquer um a qualquer momento. Então a gente colocou a regra, pô, aprovou, fechou. Você não pode alterar limitador, você não pode adicionar mais dívida do Ben, tá fechado. Agora a gente tá caminhando para uma solução onde a análise de crédito, ela vai ser dividida em duas etapas. Então, primeiro tem a cratálise, respectiva política e aí depois a gente tem uma segunda etapa, que é aquela de dos e de crash dos dos limiters lá, né?

  
  

### **00:27:37**

  

**Vinicius Rodrigues:** Então, a gente ainda vai olhar pro lead e ver se ele passa na regra de alçada. Se ele se o valor for menor do que a alçada, do que o limite, aí sim que a gente deveria assumir aquela análise de crédito como aprovada. Então, a gente vai ter que para adotar esse essa alçada, a gente vai ter que adotar esse esse ponto no proposo, que é eh quando eu terminar a análise de crédito, a a credit análise, eu só marco qual foi o resultado da política, mas eu ainda mantenho o status do subrecurso como pendente depois que passar depois que ele passar pela step de credit limits, aí que ele toma a decisão se aprova ou não. Então a gente vai, então a análise de crédito do ponto de vista do orquestrador, ele ficou em duas fases, né? a análise da política e a análise posterior que a gente faz baseado nos nos dados liberados pro cliente. E isso acontece porque hoje a política ela não tem autonomia para fazer as duas coisas, né? analisar o lead e analisar propostas em pricing, porque hoje crio não bate em pricing.

  
  

### **00:28:38**

  

**Vinicius Rodrigues:** Então tem esse detalhe aí, tá, que a gente vai ter que trabalhar para poder lidar com essa análise de crédito em duas fases. E aí não sei se alguém vê outra saída ou se step é macroetapa. Boa. Macroetapa? Eu fiquei na dúvida se se era para ser macro ou o contrário.

**Gustavo Bertolino:** Так.

**Renato Filippelli:** É o macro. Se precisar consultar 900 coisas, acho que tem que consultar para finalizar ela.

**Vinicius Rodrigues:** Boa.

**Renan Santos:** Mas nesse nesse nesse sentido eu poderia fazer isso na própria credit análisis,

**Vinicius Rodrigues:** Entendi.

**Renan Santos:** o que a gente tá fazendo na Limiters.

**Renato Filippelli:** Entendo que sim.

**Vinicius Rodrigues:** Bom ponto.

**Gustavo Bertolino:** M.

**Renato Filippelli:** É,

**Vinicius Rodrigues:** Bom ponto.

**Renato Filippelli:** eu não não vejo necessidade do novo step não.

**Vinicius Rodrigues:** Eh,

**Renato Filippelli:** for do processo de credit análise.

**Vinicius Rodrigues:** Aham. Bom, esse é um bom ponto. Eh, essa é uma alternativa, tá? Porque por que que a gente pensou em fazer na Credit Limiters? Porque hoje ela ela já existe, eh, ela já existe.

  
  

### **00:29:38**

  

**Vinicius Rodrigues:** E aí a gente tava tentando concentrar todas essas regras dentro dessa step, porque depois que isso virar uma política, a gente já vai ter da onde tirar. Mas cara, de fato, se vocês entenderem que é mais fácil seguir pelo caminho de deixar a regra dentro da step de credit análisis, f duplicado ali, não vejo problema, tá?

**Renato Filippelli:** Eh,

**Vinicius Rodrigues:** Угуm.

**Renato Filippelli:** assim vamos pensar em sem ser alto com Venome vai acontecer a mesma coisa. Benefícios vai ter outro cenário que a análise de crédito compõe várias outras camadas. Eh, eu entendo que o orquestrador não ter que entrar na regra de negócio do produto. A ideia é a gente ser o mais agnóstico possível. Então, eu entendo que deveria ser o crédito de análisis fazendo isso aí.

**Vinicius Rodrigues:** Cara,

**Renato Filippelli:** O que que ele faz por dentro?

**Vinicius Rodrigues:** bom ponto. Bom, não, bom ponto.

**Gustavo Bertolino:** Mas,

**Vinicius Rodrigues:** Ótimo ponto. Pode falar,

**Gustavo Bertolino:** ô V,

**Vinicius Rodrigues:** pode falar.

**Gustavo Bertolino:** aí dentro do step crash análisis lá em um propôs já ele pegaria esse resultado e antes verificaria essa questão da alçada.

  
  

### **00:30:34**

  

**Gustavo Bertolino:** É isso.

**Vinicius Rodrigues:** Exato, exatamente. Eh, nós, esse ponto, Renato faz muito sentido. Eu tô tentando lembrar porque que a gente eh criou esse step. Ehm,

**Renato Filippelli:** É, talvez aí tem uma hard, uma quebra hard, né, que é low application proposal e low and products reagindo ao mesmo evento. Não é o mesmo evento porque um depende da resposta do outro, talvez,

**Vinicius Rodrigues:** é.

**Renato Filippelli:** mas eu isso não invbializaria o uso do macroetapa.

**Vinicius Rodrigues:** Aham, entendi.

**Renato Filippelli:** No meu ponto de vista,

**Vinicius Rodrigues:** Tá, cara. Bom ponto.

**Renato Filippelli:** eu tô eu tô sem contexto do que vocês estão falando por dentro.

**Vinicius Rodrigues:** Não,

**Gustavo Bertolino:** Você tá

**Vinicius Rodrigues:** não,

**Renato Filippelli:** Eu tô falando mais a visão de fato do orquestrador,

**Vinicius Rodrigues:** Pedro,

**Renato Filippelli:** tá?

**Vinicius Rodrigues:** não,

**Gustavo Bertolino:** falando que o Opa,

**Vinicius Rodrigues:** deixa não.

**Gustavo Bertolino:** desculpa, V,

**Vinicius Rodrigues:** Vai lá,

**Gustavo Bertolino:** perdão.

**Vinicius Rodrigues:** vai lá, vai lá, vai lá.

**Gustavo Bertolino:** O você tá falando, Renato, que o credit análise ele pode ser entendido com macroetapa.

  
  

### **00:31:18**

  

**Gustavo Bertolino:** É isso? É isso tá querendo dizer.

**Renato Filippelli:** Na verdade, a essência deles deveria

**Vinicius Rodrigues:** Boa. Aí daí, Renato, só um contexto. Essa etapa de credimers, ela nasceu para acomodar justamente essa verificação, eh, de antes da gente derivar pra mesa de crédito, olhar se o lead tem eh se o lead tem alguma proposta, porque a análise de crédito, ela não garante isso, né? E aí, por que que a gente criou uma step? Porque a gente associou a a a step de cor análises muito baseado no no resultado da política. Então o status da step é o status da política.

**Renan Santos:** Yeah.

**Vinicius Rodrigues:** Mas ent agora se a gente tratar como macroetapa, não necessariamente, né? Porque veja bem, a política pode dar aprovado, mas eu mas se eu não encontrar oferta para aquele cliente, na verdade ele foi um rejeitado e aí a step é rejeitada. Então, só só muda esse a gente só tem que lembrar desse conceito porque hoje quando a gente abre o dashboard, por exemplo, a gente vê credit análisis e a gente já associa aquele resultado ao resultado da política.

  
  

### **00:32:22**

  

**Vinicius Rodrigues:** Mas se a gente colocar novas regras dentro da step,

**Renato Filippelli:** Eu

**Vinicius Rodrigues:** não necessariamente, sabe? Por exemplo, se a gente se a gente passar a ver um grayzone lá, por exemplo, a gente tem que entender que não necessariamente é um grayzone da política, é um grayzone da nossa regra, por exemplo, da alçada. Se o lead passar da, por exemplo, a gente dá um GR zone porque ele tem que cair pro pra mesa de crédito. Então, se a gente concordar nesse conceito, cara, para mim facilita muito, tá? Porque aí eu não preciso mudar esse subcurso credit análise que eu comentei com vocês, ele permanece igual.

**Renato Filippelli:** troco com idei com Marcelinho aqui também. Mas assim, essa é a essência do orquestrador,

**Vinicius Rodrigues:** Beleza?

**Renato Filippelli:** tá? Talvez a gente entrou muito no detalhe e acabou eh esquecendo ou passando por

**Vinicius Rodrigues:** Não, boa.

**Renato Filippelli:** cima disso.

**Vinicius Rodrigues:** Não, boa. Pode trocar um uma ideia aí depois. Aí se aí, Renato, se você encontrar aí alguma eh alguma coisa que impede da gente ir nessa abordagem mais simples de tratar com acretapa, você já me fala, porque a gente tá com acho que o Renan queria adiantar essa parte antes da gente poder liberar o volume maior de lei.

  
  

### **00:33:25**

  

**Vinicius Rodrigues:** Ah, o cara aí, ó.

**Renato Filippelli:** Já vou pegar o Marcelinho aqui. Quem?

**Gustavo Bertolino:** Oh.

**Marcelo Rodrigues (Marcelinho):** E aí, pessoal?

**Renato Filippelli:** Ah, o Marcelinho,

**Marcelo Rodrigues (Marcelinho):** Desculpa dem que eu tava em conversas

**Renato Filippelli:** eu tava olhando para ele aqui,

**Mateus Alcova:** Caraca.

**Renato Filippelli:** ele entrou aqui.

**Marcelo Rodrigues (Marcelinho):** aqui filosóf tirando, aproveitando todas as dúvidas aqui com Aurélio. Nossa, estão falando um monte. M.

**Renato Filippelli:** Mas deixa eu puxar isso com Marcelinho para não ocupar vocês. Que que você acha? Qualquer coisa eu volto assim que tudo bem. Só para não segurar todo mundo. Se for só essa pendência aí a gente pode encerrar ainda. Faz sentido ou não?

**Leonardo Willers Alves Pinto:** Eu acho que o Vini caiu.

**Renato Filippelli:** Acho que o Vini travou, né?

**Leonardo Willers Alves Pinto:** É.

**Renato Filippelli:** Eu vou pegar o Marcelinho aqui de eh de Eu tô pensando o termo que eu vou usar aqui. Qu brincar ou não. Eu vou sentar do lado do Marcelinho e trocar uma ideia com ele.

  
  

### **00:34:18**

  

**Gustavo Bertolino:** Oh. Mas aí e a ideia, a a questão para para debater pro Marcelinho seria qual? Se pode ou não ir para para credit análise esse essa verificação de alçada.

**Renato Filippelli:** O conceito de macroapa.

**Marcelo Rodrigues (Marcelinho):** pelo menos não tá dirigindo as macroetapas, eu tava falando aqui com Aurélio também,

**Renato Filippelli:** Eh

**Marcelo Rodrigues (Marcelinho):** ele sugeriu eh dessa questão de macroetapa a gente fazer um ensaio assim de dessas coisas, né? Ele deu uma ideia interessante do de repente da gente colocar no tempor point lá para testar, mas não conectar ainda talvez. Enfim, pra gente ver se faz sentido para não duplicar esse dado, tal.

**Vinicius Rodrigues:** p\*\*\*\*, aí minha linha, acho que o ponto que o Renato queria falar, só para te dar já um um adiantar que a o problema pra gente conseguir chegar mais rápido no na na solução. Que que acontece? Eu tava comentando que como a gente a gente tá pensando em usar aquela etapa de credimers para avaliar se o leit se ele passa ou não alçada. Perfeita? Então perceba e então a análise de crédito de de olhando de fora, ela ela vai ficar em duas etapas.

  
  

### **00:35:27**

  

**Vinicius Rodrigues:** a step credit analisis que só olha paraa política e credimers que olha se tá na alçado ou não, porque se ele se ele ultrapassar na verdade a gente tem que tratar isso como grayzone porque tem que ir pra mesa. E aí eu comentei que o problema disso é que hoje o subcurso cr análise lá da Lap, aquele que a gente tava trabalhando esse dia de botar o ano a ID, lembra? Hoje ele já recebe o approve da política assim que o resultado chega,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** mas perceba que esse approv ele vai ele pode virar um gray zone. Então, pô, a, mas o recurso não tá preparado para mudar você mudar de de resultado se não for baseado uma política.

**Marcelo Rodrigues (Marcelinho):** О.

**Vinicius Rodrigues:** Daí o Renato sugiriu uma a seguinte ideia: deixa tratar a a step de cr análise de forma macro. Então você na mesma step, você olha o resultado da política e e olha para essas regras de alçada. ão tudo dentro da step. A gente não precisa ter um step para cada coisa, faz tudo lá.

  
  

### **00:36:19**

  

**Vinicius Rodrigues:** Aí eu aí essa é legal porque aí aí a gente não precisa mudar esse subcurso cr análise, né? Permanece igual. Aí só um detalhe que é importante que é hoje a gente associa muito que o resultado da dessa step é o

**Marcelo Rodrigues (Marcelinho):** Pior.

**Vinicius Rodrigues:** resultado da política. Então, por exemplo, quando a gente abre o dashboard, a gente vai lá um GR zone, a gente fala: "Pô, a política tá retornando muito greatzone ou ou tá retornando muito rejected". Então, se a gente passar colocar regras dentro da step, o resultado vai mudar, né? Então, a gente pode ter políticas aprovando, mas a gente rejeitando por causa da alçada e aí a gente perde essa visão da política.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** Aí a gente só tem que trabalhar isso,

**Marcelo Rodrigues (Marcelinho):** Os motivos, né?

**Vinicius Rodrigues:** isso.

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Vinicius Rodrigues:** A gente só tem que trabalhar esse conceito, se a step deve ser macro ou não. E para pra gente poder mudar a visão que a gente tem do dashboard ali, por exemplo, sabe?

  
  

### **00:37:06**

  

**Vinicius Rodrigues:** desociar que aquilo lá não é só a política,

**Marcelo Rodrigues (Marcelinho):** Sim.

**Vinicius Rodrigues:** é o conjunto da análise de crédito como um todo. E aí esse step de credit limiter, ela morreria porque ela não prec ela não precisa existir.

**Gustavo Bertolino:** Ah, é isso que eu tava, é isso que eu tava encrado na cabeça. Tipo, se vai tu colocar tudo, se se vai colocar tudo na credit análisis, então por que manter a de credit limiters?

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Isso que eu tava tentando inferir.

**Vinicius Rodrigues:** Isso. E ela morre. É.

**Marcelo Rodrigues (Marcelinho):** Isso contigo.

**Vinicius Rodrigues:** E aí é legal.

**Gustavo Bertolino:** Ah.

**Vinicius Rodrigues:** É legal, porque aí a gente voltou na step o conjunto das duas coisas, né, que é a análise do crio mais a análise que a gente faz em price, né? Como cri não consegue fazer as duas coisas, a gente faz as duas numa etapa só e aí aquilo comportaria a nossa análise de crédito, né?

**Marcelo Rodrigues (Marcelinho):** Eh, é,

**Vinicius Rodrigues:** Mas aí é

**Marcelo Rodrigues (Marcelinho):** eu acho que o step não não deve resolver isso, tá?

  
  

### **00:37:52**

  

**Marcelo Rodrigues (Marcelinho):** Eu acho que não é no step que a gente vai resolver essa parada aí de qual que é qual realmente talvez na entidade de

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** análise realmente a gente possa colocar esse detalhe,

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** né? Ah, é porque não atingi o limitador, qual o motivo, né, que foi de cada um.

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** Porque o step ele vai falar assim, o a ideia do step é o marco, qual que é o posso, próximo passo no fluxo, né? Ó, eu faço isso, eu faço aquilo. É que quando vocês falaram fluxo macro, eu até liguei a outro assunto, sabe aquele lá de B2B, que é tipo, ah, análise de crédito, mas análise de crédito tem a parte manual, se não passar da Gzone tem a outra. Aí às vezes a gente de limitadores, por exemplo, então um step se, na verdade, uma etapa se traduz a macro, tipo um conjunto de outros steps, sabe? Aí,

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** esse tipo de coisa é outro,

  
  

### **00:38:34**

  

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** mas aí aí teria que ter um step guarda-chuva, né? Aí um outro conceito, certo?

**Marcelo Rodrigues (Marcelinho):** isso é outro conceito.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** Por isso que eu confundi as coisas,

**Vinicius Rodrigues:** Tá.

**Marcelo Rodrigues (Marcelinho):** mas é outro assunto meio que ligado aqui.

**Vinicius Rodrigues:** Faz sentido.

**Gustavo Bertolino:** Ah, ô Vini,

**Vinicius Rodrigues:** Aham.

**Gustavo Bertolino:** aí no caso você falou que, ah, colocando o a questão da alçada eh nesse único step de credit análise, eu não precisaria mudar o subrecurso credit análisis.

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** Mas por quê?

**Vinicius Rodrigues:** Так.

**Gustavo Bertolino:** Porque lá também eu já vou gravar os limit. adores vindos da da opravação automática de de crédito, né?

**Vinicius Rodrigues:** E hoje a gente hoje a gente já grava na na na de crédito.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Aí a gente a gente não grava só limitadores, a gente também grava o resultado e aí fecha aquela caixinha.

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** Aprovou, você não pode mexer mais. Se a gente for, se a gente ter a segunda etapa que é a de limiters, eu falo: "Opa, pera aí".

  
  

### **00:39:19**

  

**Vinicius Rodrigues:** Mas na verdade é um GR zone mesmo, só trabalha se esse subrecurso tiver como greyzone.

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** Então tem que reabrir.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** Só que aí, gente, um eu pensei num detalhe aqui que talvez a gente não não eh não levou em consideração que não é só alçada. Antes da alçada, por exemplo, eu tenho que consultar a dívida do BA 100. Então a gente teria uma mini uma mini orquestração dentro da step.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** E a gente já aprendeu.

**Marcelo Rodrigues (Marcelinho):** Não tem problema.

**Vinicius Rodrigues:** Eh, não tem exato, não tem problema, mas tem um detalhe. a gente a gente teria trê três três ações, coletar eh trabalhar com resultado da análise de crédito, consultar dívidas 100 e verificar a alçada. Qualquer uma dessas pode falhar e aí se falha eu caio no meu retraio, tenho que reprocessar tudo. Eh, em contrapartida, se eu tenho isso em etapas distintas, eh quando uma delas falha, eu só reprocesso aquele ponto que falhou, porque a gente dividiu em etapas, né? Então tem esse tem esse tem esse tradeoff aqui da gente analisar,

  
  

### **00:40:17**

  

**Gustavo Bertolino:** Tradeof.

**Vinicius Rodrigues:** pô, por exemplo, eu posso eu posso falhar na alçada, aí eu vou reprocessar tudo de novo, de novo vou bater no 10, de novo vou verificar se tem que constar dívidas para 100. Pô, agora sim a alçado funcionou. Aí é concluída.

**Gustavo Bertolino:** Mas por que reprocessar seria um problema?

**Vinicius Rodrigues:** Então não

**Gustavo Bertolino:** Você acha que vai mudar o resultado? Porque se não mudar é só uma questão de de de volume,

**Vinicius Rodrigues:** não isso. Overhead, overhead,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** É.

**Vinicius Rodrigues:** É overhead refazer uma coisa que já tava concluída.

**Marcelo Rodrigues (Marcelinho):** Mas Pode,

**Vinicius Rodrigues:** Fala aí. Fala aí.

**Marcelo Rodrigues (Marcelinho):** mas pode ser uma regra de potência só,

**Gustavo Bertolino:** Eh,

**Marcelo Rodrigues (Marcelinho):** né?

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** Como se fossem checkpints que a gente bota.

**Vinicius Rodrigues:** não. Sim,

**Marcelo Rodrigues (Marcelinho):** Acho que tem alternativa aí.

**Vinicius Rodrigues:** isso não. Se for dep se for não, a gente vai garantir depotência. Acho que aqui a questão é só overhead de processar a mesma coisa, mas se a gente entender que isso não é problema,

  
  

### **00:41:00**

  

**Marcelo Rodrigues (Marcelinho):** Então,

**Vinicius Rodrigues:** a gente descata isso aqui do

**Marcelo Rodrigues (Marcelinho):** mas a regra de indepotência que resolveria? Eu fiz indepotência em cada pedacinho.

**Gustavo Bertolino:** cada ponto,

**Marcelo Rodrigues (Marcelinho):** Ah, já fiz isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Ah, não, isso aqui já funcionou. Dá bypass, não preciso rodar de novo. Não tem overhead.

**Vinicius Rodrigues:** Ah, tá. A gente tentar. Tá, entendi. É mais barato olhar.

**Marcelo Rodrigues (Marcelinho):** né? Não, isso aí já fiz.

**Vinicius Rodrigues:** Perfeito. É, é que às vezes dá para saber se fez ou não, né? Em out às vezes sim.

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** Às vezes se aqui até que dar porque eu posso bater no subcrusto crédit de análise, ver que meu anid já tá lá. Opa, ótimo. Não tem que fazer nada.

**Marcelo Rodrigues (Marcelinho):** que é o mesmo, né?

**Vinicius Rodrigues:** Dívida dos bassem tá cadastrado.

**Gustavo Bertolino:** Porque as é ah

**Vinicius Rodrigues:** Opa, não tem que cadastrar. Então só só termina fazer a alçada.

  
  

### **00:41:32**

  

**Vinicius Rodrigues:** Fechou? Terminou.

**Gustavo Bertolino:** e o de limiters também ele ele se baseia no subcurso credit análisis, tendo o anaid ali, ele ele vai saber que se precisa rodar ou não, né?

**Vinicius Rodrigues:** E ah, se se eu precisar usar o E

**Gustavo Bertolino:** É, naquela naquela etapa de limiters também tem a verifica também teria a possibilidade de verificar

**Marcelo Rodrigues (Marcelinho):** vai criar

**Gustavo Bertolino:** o o One ID dentro do subrecurso credit análisis, entendeu? Caso precis precisasse de alguma potência ali também. Yeah.

**Mateus Alcova:** M.

**Vinicius Rodrigues:** É, mas é é que nessa ideia essa essa essa etapa morreria, né?

**Gustavo Bertolino:** Isso,

**Vinicius Rodrigues:** A gente não precisaria mais dela.

**Gustavo Bertolino:** isso. Mas é falando tipo ela eh essas esses três esses esses três blocos dentro lá do do

**Marcelo Rodrigues (Marcelinho):** Hora de consolidar.

**Gustavo Bertolino:** cred da da do macro do macro step de crit,

**Marcelo Rodrigues (Marcelinho):** Outra

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** Eu precisaria fazer a depotência pros três.

**Vinicius Rodrigues:** perfeito.

**Gustavo Bertolino:** Então, para cada um deles eu já teria um mecanismo ali de depotência, só para só pra gente meio que deixar claro assim.

  
  

### **00:42:23**

  

**Vinicius Rodrigues:** Feito.

**Marcelo Rodrigues (Marcelinho):** opção é fazer o pela fila,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** né? E aí você faz uma fila cada um ou na mesma fila, de repente você coloca só, lembra aquela multiplexação, né? Que a gente já faz no orquestrador para reaproveitar a fila e não não aumentar tanta complexidade. E aí cada etapa tá uma etapa da fila. Então quando ele dá paula, você falou:

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** "Tá dando muito erro nessa etapa.

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Aí na fila também trata.

**Vinicius Rodrigues:** Boa.

**Marcelo Rodrigues (Marcelinho):** tem alternativas mesmo,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** mas é assim, uma boa discussão assim, um bom ponto.

**Vinicius Rodrigues:** Hã. Daí só uma questão só um ponto, a gente eh acho que até a gente tá tem tava imaginando aqui, né, uma mudança de conceitos de macroetapa, de uma etapa absolver mais uma coisa, só que eu preciso disso para para hoje.

**Gustavo Bertolino:** Угуm.

**Vinicius Rodrigues:** Aí eh, porque qual que é o ponto, né? eh paraa gente aumentar o volume.

  
  

### **00:43:12**

  

**Vinicius Rodrigues:** Eh, essa semana a gente já tem que já tem que já tem que garantir essa questão da da alçada, porque senão a mesa vai receber porque porque hoje hoje a gente não pode deixar aprovar automaticamente esses leads com valor muito alto. E aí eu não sei se a gente consegue encontrar uma solução eh intermediária, parcial, antes de chegar nessa ideal aí, tá? Porque você acha que esse ideal pode levar mais um tempo a gente estressar e tentar deixar ela redondinha?

**Gustavo Bertolino:** Mas, por exemplo, colocar já no credit análise essa verificação de alçada já poderia ir agora.

**Vinicius Rodrigues:** poderia se a gente entender.

**Gustavo Bertolino:** Ah, eu acho que eu acho que isso já já te desbloqueia, não, V? Depois a gente repensa em matar o o step de limiters e eh deixar ali tudo dentro do bloco de credit análise. Essa questão da ID potência, a gente também poderia ir vendo como como o fluxo se sai ali pra gente já ir fechando

**Vinicius Rodrigues:** Não, ela é fácil. Aham.

**Gustavo Bertolino:** esses pontos, né? Aqui precisa verificação também do subrecurso cred análise ou de alguma outra eh chave de depotência, sabe?

  
  

### **00:44:18**

  

**Gustavo Bertolino:** Mas eu acho que o principal é esse é esse deslocamento, né? pegar o a verificação de alçada e trazer pro credit análisis, né? Porque aí você não precisaria mudar o subrecurso de credit análise ali, como você bem disse, né?

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Mas mas a gente poderia aproveitar, lembra que a gente tá com o nome errado do credit análise? a gente já poderia aproveitar criar um step novo,

**Gustavo Bertolino:** Para mudar.

**Marcelo Rodrigues (Marcelinho):** credit análise automátic e a gente não mexe no atual step,

**Gustavo Bertolino:** Ah, o step. Entendi.

**Vinicius Rodrigues:** Mas,

**Marcelo Rodrigues (Marcelinho):** como se fosse um step novo.

**Vinicius Rodrigues:** mas e como eu vou conseguir lidar com as duas steps ao mesmo tempo reagindo ao ao resultado da política?

**Gustavo Bertolino:** Hum.

**Marcelo Rodrigues (Marcelinho):** Então, se for o step antigo, continua do jeito que tá. Se for o step novo, a regra tá no novo. E é o orquestrador que tá controlando isso, né? novos workflows que passaram por ali, ele já pegou o novo step,

  
  

### **00:45:05**

  

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** que o step atual é credit análises,

**Gustavo Bertolino:** mas precisaria precisaria verificar pros dois,

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** né, alçada para quando para tanto como para pro para leads que chegam com credit análisis, o step ali e também para leads com credit análisis automatic,

**Marcelo Rodrigues (Marcelinho):** Eh,

**Gustavo Bertolino:** né? Os dois precariam da mesma do mesmo do mesmo subfluxo ali.

**Marcelo Rodrigues (Marcelinho):** é que a ideia é a gente já ativar, a gente não ativou ainda a análise de crédito ou a gente já não tá com ela ativa.

**Vinicius Rodrigues:** Não, análise de crédito manual tá ativa,

**Gustavo Bertolino:** Já tá ativo.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** funciona.

**Marcelo Rodrigues (Marcelinho):** Então, a ideia acho que não é implementar esse limitador hoje, não tem, certo? A gente já tá com esse problema hoje, a ideia de transição, né? A gente usa a diferença de nome como uma feature flag para saber o líd que tá no modo antigo e no modo novo. A gente tá no processo de transição.

**Vinicius Rodrigues:** Aham.

  
  

### **00:45:54**

  

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** A vez a gente mexa no step existente,

**Vinicius Rodrigues:** a que sim.

**Marcelo Rodrigues (Marcelinho):** a gente coloca o novo.

**Gustavo Bertolino:** Ah, tá.

**Vinicius Rodrigues:** É porque então per, deixa eu só entender bem. A gente vai a gente vai alterar a step de de análise automática de crédito, que é a credit análisis.

**Marcelo Rodrigues (Marcelinho):** Isso,

**Vinicius Rodrigues:** Beleza? a de a de backoffice eh da mesa, ela permanece inalterada porque hoje ela ela é uma atividade uma atividade.

**Marcelo Rodrigues (Marcelinho):** perfeito.

**Vinicius Rodrigues:** E aí sua ideia então é vamos criar vamos já vamos criar ali a nova step com o nome correto que é o crat análise automatic e só ela que vai ter essas novas regras e a outra ainda fica defasada. Então quem passa por essa essa step antiga ainda não tem essas regras de alçada. Mas minha dúvida é como que a gente no orquestrador vai eh porque as duas ST vai estar reagindo aqui ao resultado da análise de crédito. Como eu decido qual vai qual vai ser eh qual vai ser usada?

  
  

### **00:46:50**

  

**Vinicius Rodrigues:** Não, dúvida,

**Marcelo Rodrigues (Marcelinho):** Na verdade,

**Vinicius Rodrigues:** ó.

**Marcelo Rodrigues (Marcelinho):** a gente vai simplesmente deixar de usar, né? É que assim, é pra gente não, é que a gente não tem como subir deploy casado, né? Uma coisa, bom,

**Vinicius Rodrigues:** Hum.

**Marcelo Rodrigues (Marcelinho):** se bem que até a gente sobe lá, eh, assim, a gente vai subir, são dois sistemas, L Products e Orquestrador.

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** Vou lá no Luxs e subo lá, inclusive que seja lá o proposal, né? Hoje é proposal, né?

**Gustavo Bertolino:** É proposal, não é?

**Marcelo Rodrigues (Marcelinho):** Esse é outro assunto também que eu tava falando com é outro assunto também que eu tava conversando com a Aurélio pra gente

**Gustavo Bertolino:** Não é no producte

**Marcelo Rodrigues (Marcelinho):** unificar, tá? Mas depois cenas dos próximos capítulos aí.

**Vinicius Rodrigues:** Certo.

**Marcelo Rodrigues (Marcelinho):** Eh, proposal, então proposel escuto essa eh esse step.

**Gustavo Bertolino:** novo e o step antigo.

**Marcelo Rodrigues (Marcelinho):** Isso, exato. Então, a princípio, não vai ter ninguém me emitindo step novo. E a gente sobe esse código, ele ficou lá paradinho bonitinho, é como se tivesse uma fiture flag desligada, porque o step novo não vai fazer nada, então ele não vai aplicar limite, é tudo como tá hoje.

  
  

### **00:47:43**

  

**Marcelo Rodrigues (Marcelinho):** Aí a gente vem e sobe e liga o orquestrador. No momento que a gente liga o orquestrador,

**Gustavo Bertolino:** M.

**Marcelo Rodrigues (Marcelinho):** a gente simplesmente para de emitir aquele step antigo e emitir o novo. Quando a gente emite o novo,

**Vinicius Rodrigues:** Entendi.

**Marcelo Rodrigues (Marcelinho):** ele vai lá,

**Vinicius Rodrigues:** Uhum.

**Marcelo Rodrigues (Marcelinho):** pega e começa a processar já do modo novo e já automaticamente o outro vai, se tiver algum tá na fila,

**Vinicius Rodrigues:** Ah.

**Marcelo Rodrigues (Marcelinho):** tal, ele já vai meio caino em desuso e depois a gente lima tudo.

**Vinicius Rodrigues:** Ah. Perfeito. Uhum. Ah,

**Marcelo Rodrigues (Marcelinho):** pra gente aproveitar para fazer rollout,

**Vinicius Rodrigues:** legal.

**Gustavo Bertolino:** É,

**Marcelo Rodrigues (Marcelinho):** né, nesse

**Gustavo Bertolino:** mas no que eu subi o novo, eu tenho que fazer o, eu tenho que permanecer com a eu tenho que conviver os dois num determinado período ali, né? Step antigo e step novo lá em Law Proposal,

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** né?

**Marcelo Rodrigues (Marcelinho):** Isso. Mas é bem curtinho.

  
  

### **00:48:24**

  

**Gustavo Bertolino:** para ele reagir a ambos, né?

**Marcelo Rodrigues (Marcelinho):** Sim,

**Vinicius Rodrigues:** Eh eh

**Marcelo Rodrigues (Marcelinho):** mas é bem curtinho porque os é só o tempo de terminar o que já tava processando porque logo depois morreu, já era

**Gustavo Bertolino:** O É porque o orquestrador que dá o que dá o start, né? Então, uma vez que ele só passar a emitir step novo,

**Marcelo Rodrigues (Marcelinho):** isso.

**Vinicius Rodrigues:** vô não.

**Gustavo Bertolino:** só vai ser o step novo que vai ser acatado, né?

**Vinicius Rodrigues:** Bom ponto.

**Gustavo Bertolino:** É realment

**Vinicius Rodrigues:** Bom ponto. É, como vai mudar muita coisa na step, né? Acho que realmente vai casar muito bem com que a gente já tem um nome novo para adequar, né?

**Marcelo Rodrigues (Marcelinho):** Já útil agradável,

**Vinicius Rodrigues:** E aí a gente vai testando. Dá é,

**Marcelo Rodrigues (Marcelinho):** hein?

**Vinicius Rodrigues:** dá para usar future flag para ir aumentando aos poucos ali para garantir de que não vai,

**Marcelo Rodrigues (Marcelinho):** Já tá assim também.

**Vinicius Rodrigues:** parece que não tem como, não tem como ter future flag, né? Porque quando o orquestrador subir atinge a ID,

  
  

### **00:48:59**

  

**Marcelo Rodrigues (Marcelinho):** Pode ter também não,

**Vinicius Rodrigues:** já era, né?

**Marcelo Rodrigues (Marcelinho):** mas pode pode ter fature flag. Você pode conser flag uma activity.

**Vinicius Rodrigues:** Ah, é da mesmo com ID, eu ainda posso olhar, se você passar na flag, você vai paraa step nova, mas não, você ainda vai usar a antiga e ele vai fazendo perfeito.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** Ô, mas e paraas cadeias de reanálise que ainda se baseiam no step credit análisis?

**Vinicius Rodrigues:** Cadê reanálise?

**Gustavo Bertolino:** É de

**Marcelo Rodrigues (Marcelinho):** Ah,

**Vinicius Rodrigues:** Ah,

**Marcelo Rodrigues (Marcelinho):** não tem problema.

**Vinicius Rodrigues:** refluxo.

**Marcelo Rodrigues (Marcelinho):** Se for análise nova, porque assim,

**Vinicius Rodrigues:** É, não tem.

**Marcelo Rodrigues (Marcelinho):** se for uma análise nova,

**Vinicius Rodrigues:** É.

**Marcelo Rodrigues (Marcelinho):** não tem problema, ele vai bater de novo na flag. É que é que tudo depende como é que você consulta a flag, né? Você tá sempre chamando activo e te obtendo,

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** ele vai sempre pegar isso.

**Gustavo Bertolino:** vai ter uma verificação de flag no orquestrador ali para ele saber.

  
  

### **00:49:44**

  

**Gustavo Bertolino:** Ah,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Gustavo Bertolino:** é o step novo ou step antigo de credence.

**Vinicius Rodrigues:** Isso é,

**Gustavo Bertolino:** Entendi.

**Marcelo Rodrigues (Marcelinho):** Exato.

**Vinicius Rodrigues:** a gente já a gente já adotou o Future Flag pro Agora esqueci qual foi o fluxo que a gente ativou esses dias, mas bom ponto.

**Gustavo Bertolino:** E consulta de de fature flag do flagsmith, via activity mesmo, né?

**Vinicius Rodrigues:** Be activity.

**Marcelo Rodrigues (Marcelinho):** E activity.

**Vinicius Rodrigues:** Isso aí.

**Gustavo Bertolino:** Ah, tá,

**Marcelo Rodrigues (Marcelinho):** Tá top.

**Gustavo Bertolino:** entendi.

**Marcelo Rodrigues (Marcelinho):** Agora pra gente já fazer teste AB.

**Gustavo Bertolino:** É porque assim,

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** as minas as minhas Entendi. Porque assim, a minha cadeia lá de de reanálise,

**Marcelo Rodrigues (Marcelinho):** Eu acho que

**Gustavo Bertolino:** ela tá ainda se baseando no credit análisis, não no step novo de credit análisis automatic, entendeu?

**Vinicius Rodrigues:** Não. Sim.

**Marcelo Rodrigues (Marcelinho):** é assim, dá para você fazer realmente numa reanálise aí ou aí de duas uma, se você não quer migrar isso agora para nova, você vai botar um if. É, não sei se if, né?

  
  

### **00:50:31**

  

**Marcelo Rodrigues (Marcelinho):** Enfim.

**Gustavo Bertolino:** Então eu já precisaria do IF agora nessa minha nessa minha implementação.

**Marcelo Rodrigues (Marcelinho):** Se você não é incompatível,

**Gustavo Bertolino:** É isso que eu é essa

**Marcelo Rodrigues (Marcelinho):** eu acho que não é incompatível, né? É uma análise nova de crédito, não é? Por mais que seja refluxo,

**Gustavo Bertolino:** é uma análise é isso.

**Marcelo Rodrigues (Marcelinho):** é uma nova análise de crédito.

**Gustavo Bertolino:** É uma é reaberto uma análise nova. Exato.

**Marcelo Rodrigues (Marcelinho):** Ah, então, então assim, não é incompatível, que a única dúvida que a gente tem, a gente não queria, pá, de zer a 100, né? Vamos debilitar aos poucos, né? Mas tanto faz se é reanálise ou primeira análise. Acho que aqui não tem. É que se vocês vissem alguma coisa que, putz, na reanálise é melhor não ligar aí teria que ter o if, né? Mas não sei, eu pelo menos não enxerguei. Não sei se vocês viram alguma coisa em reanálise poderia impactar

**Gustavo Bertolino:** É porque por mais que eu eu vou reabrir uma análise nova, é uma cadeia nova ali, um um sequência de steps novos, né?

  
  

### **00:51:21**

  

**Gustavo Bertolino:** Não é a,

**Marcelo Rodrigues (Marcelinho):** isso.

**Gustavo Bertolino:** por exemplo, não é a cadeia principal lá de de análise de crédito que rodou a primeira vez.

**Marcelo Rodrigues (Marcelinho):** Não, mas beleza.

**Gustavo Bertolino:** É um novo novo conjunto de steps. Então,

**Marcelo Rodrigues (Marcelinho):** Mas não é o mesmo método.

**Gustavo Bertolino:** como que eu Ah,

**Marcelo Rodrigues (Marcelinho):** Deveria ser o mesmo método,

**Gustavo Bertolino:** tá, entendi

**Marcelo Rodrigues (Marcelinho):** não deveria?

**Vinicius Rodrigues:** Bom ponto. É bom ponto. Inclusive, Gaz, acho acho que dá pra gente criar um bloco de análise de crédito que você que sua team vai chamar e o

**Gustavo Bertolino:** isso?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** workflow principal também chama.

**Gustavo Bertolino:** mas é exatamente.

**Vinicius Rodrigues:** Então a gente só altera um lugar.

**Gustavo Bertolino:** Eu acho que já tem para o já tem um um sub uma subcadeia lá de credit análise backofice, que é o que o Vini tinha criado dentro do workflow privado. Agora eu peguei esse esse método e extraí ele para ficar com eh ficar reutilizável. Inclusive foi um uma implement um um refactor que eu fiz dentro dos PRs meus ali de refluxo.

  
  

### **00:52:08**

  

**Gustavo Bertolino:** Ou seja, aquele bloco de crash análise backofice, ele não tá mais como um método privado dentro do workflow principal, ele tá agora eh reutilizável ali e tá como público. Então dá para reutilizá-lo e mudar numa única vez ali o a questão do step,

**Vinicius Rodrigues:** Hum.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Só que esse do backoffice ele só trata backofice, né? Que é o caso de Greyzone. Acho que ele nasceu para isso.

**Gustavo Bertolino:** Ah, tá, tá, entendi.

**Vinicius Rodrigues:** É, mas a gente pode a gente pode jogar tudo de crédito lá dentro,

**Gustavo Bertolino:** Entendi.

**Vinicius Rodrigues:** independente se é backofice, se não é esse método, essa chain, né? Trata tudo de crédito,

**Gustavo Bertolino:** Pronto, pronto.

**Vinicius Rodrigues:** de nada de crédito até a mesa.

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** Pô, legal. É, senão a gente, senão vou ter, senão a gente vai ter que alterar vários pontos, né? Então, a partir do momento que você fizer isso, quando eu vier com minha alteração, já vai refletir pros dois, né?

**Gustavo Bertolino:** Então eu,

**Vinicius Rodrigues:** A sua chain também já vai tá baseada nessa nesse novo formato de das 12 steps de crédito.

  
  

### **00:52:58**

  

**Vinicius Rodrigues:** A nova é antiga.

**Gustavo Bertolino:** então a ideia é fazer já nesse meu último PR aqui,

**Vinicius Rodrigues:** Eu faria para facilitar essa transição,

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** sabe?

**Gustavo Bertolino:** Tá bom.

**Marcelo Rodrigues (Marcelinho):** Não pode deixar funcionar porque a pessoa não conseguear,

**Gustavo Bertolino:** Beleza. Vou já faço esse refactor e aí eu coloco PR para review de novo,

**Marcelo Rodrigues (Marcelinho):** Mas eu consegui a gente

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** porque é só refactor,

**Vinicius Rodrigues:** Enquanto isso.

**Gustavo Bertolino:** é só refactor de código, então não é para mudar o comportamento,

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Perfeito. Boa. Enquanto isso,

**Gustavo Bertolino:** Beleza.

**Vinicius Rodrigues:** eu vou a gente acatou essa ideia, então assim,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** tranquilo.

**Gustavo Bertolino:** para mim ficou entendido até com o Renan lá que, tipo, passar para crédit para crédit de análise seria mais fácil ponto de vista de fluxo ali.

**Vinicius Rodrigues:** Boa. É, fechou.

**Gustavo Bertolino:** E aí, tipo,

**Vinicius Rodrigues:** Então uma mudança de isso é tá uma mudança de

**Gustavo Bertolino:** e aí já usando o automatic, né?

  
  

### **00:53:45**

  

**Vinicius Rodrigues:** paradigma aqui, mas por exemplo, formalization análise hoje também faz mais coisas do que deveria, tá? Formalize análise, por exemplo, ele trata o resultado da política de contrato, cadastra débitos do do veículo e ainda sincroniza o endereço do cliente, do veículo com endereço do cliente e faz tudo.

**Marcelo Rodrigues (Marcelinho):** Mas,

**Vinicius Rodrigues:** Eh,

**Marcelo Rodrigues (Marcelinho):** mas faz parte do do macro step,

**Vinicius Rodrigues:** a gente vai isso,

**Marcelo Rodrigues (Marcelinho):** realmente é análise de formalização. O que que a formalização fazia? Ela analisava e atualizava alguns dados, né?

**Vinicius Rodrigues:** perfeito, cara.

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** Exato.

**Marcelo Rodrigues (Marcelinho):** Mas realmente o nome não é perp.

**Vinicius Rodrigues:** É mudar esse essa visão, pô.

**Marcelo Rodrigues (Marcelinho):** É boa.

**Vinicius Rodrigues:** Fechou aí para aí, Gan. Você vai fazendo isso enquanto isso. Eu vou só tando proposo. Depois que tiver tudo certo, a gente mescla essas duas coisas.

**Gustavo Bertolino:** Fechou.

**Vinicius Rodrigues:** Boa. Aí, ó. Fech.

**Marcelo Rodrigues (Marcelinho):** Inclusive a conversa foi longe com Aurélio.

**Vinicius Rodrigues:** Saímos. Falei.

**Marcelo Rodrigues (Marcelinho):** Aqui tem muita coisa, mas depois eu vou falando aos poucos, tá?

**Gustavo Bertolino:** É legal ver a cara do Vini de aliviado assim, porque ele consegue destravar as coisas e mexer com código.

**Vinicius Rodrigues:** Não é? Porque, cara, essa semana a gente falou, vamos botar um an aqui porque se você vai reabrir se tiver uma análise automática. A gente falou assim, fechou, gente, fechou. decretado. Aí agora, p, pô, mas não sempre, cara. E e se você cair na mesa depois de uma aprovação automática? Aí eu falei, p\*\*\* m\*\*\*\*, o trem ainda não ficou adequado.

**Gustavo Bertolino:** Vou vou vou ter que reabrir o trem de novo, né?

**Vinicius Rodrigues:** É, vou ter que vir o trem de novo. Ai, ai. Mas belê,

**Gustavo Bertolino:** Beleza, pessoal.

**Mateus Alcova:** Boa galera,

**Gustavo Bertolino:** Valeu.

**Mateus Alcova:** top, velho. Valeu.

**Vinicius Rodrigues:** fechou.

**Gustavo Bertolino:** Bom trabalho.

**Marcelo Rodrigues (Marcelinho):** Valeu, pessoal.

**Mateus Alcova:** Falou.

**Vinicius Rodrigues:** Valeu.

**Mateus Alcova:** M.

  
  

### **A transcrição foi encerrada após 00:55:15**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 nov. 5, 2026

## **KTLO Agent Platform**

convidado [Gabriel Da Costa Alves Junior](mailto:gabriel.junior@creditas.com) [Samuel Chagas](mailto:samuel.chagas@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Fernando Matheus](mailto:osf.fmatheus@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [~~Evandro Chimatti de Camargo~~](mailto:evandro.camargo@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=N2xxNDR2amdmbTBocTVjczVsY2o0dW92cmZfMjAyNjExMDVUMTkwMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ) [Anotações do Gemini](https://docs.google.com/document/d/1MGehLERGyeC_3xUVZuPVZ-8MztmU-gFrXUgaP_aCNuE/edit?usp=meet_tnfm_calendar)

Registros da reunião [Transcrição](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?usp=drive_web&tab=t.g7or3k7n9r1j) 

  
  

### **Resumo**

Avaliação da fase zero com lançamento agendado para terça-feira via onboarding controlado  
  
**Avaliação de Escrita**  
Operações de escrita habilitadas após validação de salvaguardas e custos de modelos.  
  
**Estratégia de Lançamento**  
Decisão de realizar o lançamento na terça-feira com onboarding progressivo e controlado.  
  
**Entregáveis Finais**  
Consolidação de apresentação e documentação agendada para revisão na segunda-feira.

  
  

### **Decisões**

## **Alinhada**

  - **Aprovação do rollout de escrita** O grupo concordou em realizar o rollout da escrita da plataforma hoje e monitorar os resultados no dia seguinte.
  - **Estratégia de lançamento progressivo** O grupo definiu manter a data de lançamento da plataforma para a próxima terça-feira com uma estratégia de onboarding progressivo por fases.
  - **Definição dos entregáveis de lançamento** Ficou acordado que os entregáveis para o lançamento serão uma apresentação conceitual, caso de uso, documentação e o roadmap de onboarding.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin\] Realizar Rollout: Executar o rollout da funcionalidade de escrita na plataforma. Monitorar o sistema após a implementação para garantir a estabilidade do processo.
  - \[Gabriel Mocelin\] Criar Esboço: Elaborar o esboço inicial da apresentação para o lançamento da plataforma. Este material deve servir como base para os próximos passos.
  - \[Lucas Souza\] Consolidar Apresentação: Reunir os materiais de apresentação incluindo conceitos, estudos de caso, documentação e o cronograma de integração. Enviar o documento final consolidado na segunda-feira.

  
  

### **Detalhes**

**Avaliação da Fase Zero e Confiança para Habilitação de Escrita**: Gabriel Mocelin relatou que Fernando Matheus avaliou os cartões como satisfatórios, apontando que os problemas anteriores decorriam do agente ou da base de conhecimento e não do serviço em si. Fernando Matheus abriu com sucesso a primeira solicitação de pull request e implementou correções em um pacote isolado sem modificar o código principal, validando a estratégia arquitetural ([00:02:55](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.x0em1d1qx0h6)). Gabriel Mocelin propôs habilitar as operações de escrita, explicando que cláusulas de salvaguarda foram implementadas para garantir que chamados já resolvidos não sejam rementidos, reduzindo custos de uso de modelos de linguagem de grande escala ao eliminar verificações redundantes ([00:04:03](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.osj9p8eg0pmd)).

-----

**Plano de Execução do Lançamento e Monitoramento**: Gabriel Mocelin detalhou o cronograma de implantação, oferecendo-se para iniciar a execução imediatamente após a reunião para que sexta-feira sirva como uma janela de observação estendida com o suporte de Fernando Matheus e da equipe de Collections ([00:05:05](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.gojn5h1m1l8j)) ([00:08:55](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.ygreaqjvxg6z)). Fernando Matheus confirmou sinal verde para o rollout, explicando que uma rotina no Datadog foi estruturada para rastrear traces e distinguir erros centrais de plataforma de lacunas de conhecimento, estimando que de 90% a 99% dos casos envolvem ausência de contexto na base de conhecimento, passíveis de atualização incremental ([00:07:05](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.rm8lpwag98ie)). Gabriel Mocelin delineou as etapas de deploy, que incluem escalar a réplica legada para zero e atualizar variáveis de ambiente de escrita no Jira e na Creditas no mesmo dia, mantendo procedimentos de reversão disponíveis caso ocorram problemas ([00:08:55](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.ygreaqjvxg6z)).

-----

**Complexidade do Processo Plug-and-Play e Melhorias na Plataforma**: Gabriel Mocelin e Gabriel Da Costa Alves Junior abordaram o feedback sobre o processo de adoção plug-and-play da plataforma, reconhecendo que este ainda apresenta complexidade e exige conhecimento específico da plataforma além do domínio de negócio. Para mitigar essa barreira, Gabriel Da Costa Alves Junior informou que melhorias e novas solicitações de pull request estão sendo implementadas para que a criação futura de agentes exija alterações exclusivamente dentro do pacote do agente. Embora tais melhorias ainda precisem de validação prática completa, Gabriel Da Costa Alves Junior e Igor Oliveira concordaram que mirar o lançamento para o início da próxima semana é viável, mantendo a abertura para ajustes caso testes revelem entraves ([00:09:55](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.59roj9r66gh2)) ([00:12:38](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.tvvnewde75v)).

-----

**Estratégia de Lançamento e Onboarding Beta Controlado**: Diante da alta demanda interna de partes interessadas como Renato Rodrigo Chinaglia e Aurélio para adotar agentes, Igor Oliveira e Samuel Chagas recomendaram a adoção de um roteiro de onboarding progressivo e controlado, em vez de liberar a plataforma simultaneamente para todas as equipes na terça-feira ([00:14:57](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.u20lxabvugce)) ([00:20:25](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.szx09tln11r2)). Renato Rodrigo Chinaglia sugeriu testar funcionalidades em ambientes de staging ou produção, o que levou Gabriel Mocelin a esclarecer que os ambientes de staging possuem chaves separadas de modelos leves de linguagem e custos isolados, embora dependências de bancos de dados de terceiros possam restringir testes completos em staging ([00:18:25](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.8jpqpyyh7wsx)). Ao final, o grupo concordou em realizar o lançamento da plataforma na terça-feira acompanhado de um roadmap estruturado de onboarding, definindo Renato Rodrigo Chinaglia e a equipe de Lowan como participantes do projeto piloto inicial ([00:23:40](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.np555neh1zj2)).

-----

**Limites de Consumo de Tokens e Estratégia de Monitoramento**: Renato Rodrigo Chinaglia levantou preocupações sobre os limites de consumo de tokens, alertando para o risco de que fluxos de alta demanda esgotem a chave única compartilhada e interrompam fluxos críticos de produção. Gabriel Mocelin esclareceu que, embora uma média de uso com margem de segurança tenha sido calculada para Collections, as fases dois e três incorporarão métricas de monitoramento geridas pela equipe de Support Tooling ([00:20:25](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.szx09tln11r2)). Gabriel Mocelin acrescentou que a equipe de Machine Learning, incluindo Aurélio, optou deliberadamente por uma arquitetura de chave única por motivos de manutenção, e que a equipe acionará a equipe de Identity and Access Management para expandir os limites caso o consumo atinja o teto ([00:21:33](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.33kogrllnnm)). Henrique Luiz Sousa sugeriu que Renato Rodrigo Chinaglia inicie a integração utilizando as solicitações de pull request preparadas por Gabriel Mocelin ([00:22:27](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.jiu9z48c4k3n)).

-----

**Entregáveis Finais e Cronograma de Reuniões para o Lançamento**: Igor Oliveira definiu quatro entregáveis centrais para a reunião de lançamento na terça-feira: uma apresentação conceitual da plataforma, casos de uso práticos demonstrando o onboarding de componentes ou collections, a documentação do kit inicial e o cronograma escalonado de onboarding. Lucas Souza assumiu a responsabilidade de consolidar a apresentação final, e Igor Oliveira agendou uma reunião de alinhamento presencial no escritório para segunda-feira, garantindo a revisão dos materiais antes da implementação de terça-feira ([00:25:58](https://docs.google.com/document/d/12YdIcMgoyH5BEj3wmHVoR5GCJxaE97IVtglpTUAf818/edit?ouid=108913238464406425154#heading=h.ui4zi79unup5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=EfoXum07aGATbjL_SDibDxIOOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 5, 2026

## **KTLO Agent Platform - Transcrição**

### **00:00:00**

  

**Igor Oliveira:** Ah. E aí? Forora que eu fui entrar que eu vi que tava sem link. quando duplica ele perde o link, né?

**Gabriel Mocelin:** É isso.

**Igor Oliveira:** É isso. Sempre esqueço desse detalhe.

**Samuel Chagas:** Boa tarde,

**Igor Oliveira:** Tarde.

**Samuel Chagas:** Sì.

**Igor Oliveira:** Boa tarde. Como eu atrapalhei a turma aqui, vamos deixar minutinhos aí pro pessoal entrar.

**Lucas Souza:** E aí,

**Gabriel Da Costa Alves Junior:** Boa tarde, pessoal.

**Samuel Chagas:** Boa tarde,

**Igor Oliveira:** Falei agora como eu atrapalhei aqui o andamento do negócio, vamos dar uns minutinhos a mais aí para todo mundo entrar.

**Lucas Souza:** Beleza.

**Igor Oliveira:** Tô perdidinho. Hoje de manhã achei que eu tava atrasado pra reunião de hoje. A bem que o Gabriel me avisou.

**Gabriel Mocelin:** Falei, mas ué, não me colocou nessa reunião aí. Eu sou um grande interessado sobre o assunto.

**Igor Oliveira:** Não, sabe quando você tá correndo aí você bate o olho no lugar ler outra coisa assim? Era KTLO. Ei, gente, não sei que lá. Eu achei que era essa.

  
  

### **00:01:32**

  

**Gabriel Mocelin:** Pode crer.

**Igor Oliveira:** É, a velice faz isso com as pessoas perdendo.

**Gabriel Mocelin:** Tá pegando a transcrição, né? Boa. Fechou.

**Igor Oliveira:** Tá.

**Gabriel Mocelin:** Que isso? Mudou o ícone aqui do captions and translation.

**Igor Oliveira:** Agora tá gringos, viu?

**Gabriel Mocelin:** Que é esse, né?

**Igor Oliveira:** Tá cheio de Eles tinham falado que iam implementar essa

**Gabriel Mocelin:** Translate spe

**Igor Oliveira:** pitrun meses atrás e e sumiu. Ninguém falou mais nada. Agora apareceu aqui.

**Gabriel Mocelin:** nada.

**Igor Oliveira:** Isso se for real assim, funcionar de verdade, muda o mundo, né?

**Gabriel Mocelin:** p\*\*\*\*.

**Igor Oliveira:** A barreira da língua deixa de existir.

**Gabriel Mocelin:** Oi. Parece que o suporte é bem bem grande aqui de de línguas. Curioso, né? Porque o a transcrição, o português segue em beta, aparece beta alfa, alguma coisa assim.

**Igor Oliveira:** É, eles estavam falando que iam pôr no óculos. Aí fica doido. Você pode andar na rua.

**Gabriel Mocelin:** Bom, acho que vamos começar agora.

**Igor Oliveira:** Tem mais alguém? Collections tá aqui com o Fernando.

  
  

### **00:02:55**

  

**Igor Oliveira:** Eh, Lucas também aqui. Henrique entra ou vai você, Lucas?

**Lucas Souza:** Vamos todos nós aqui. Estamos todos representando componentes aqui.

**Igor Oliveira:** Ah, Samuel e o Gabriel também. Verdade.

**Lucas Souza:** Então aí,

**Igor Oliveira:** Então, vamos lá. Eu eu marquei aqui dois pontos principais antes de qualquer coisa. Estatus da fase zero e status da fase um. Eh, quem quiser começar aí,

**Gabriel Mocelin:** Posso puxar? Eu fiz um mini contexto aqui, um roteiro do que eu acho que é importante a gente debater aqui.

**Igor Oliveira:** tá bom?

**Gabriel Mocelin:** Eh,

**Igor Oliveira:** Vamos lá.

**Gabriel Mocelin:** primeiro ponto, eh, os cards que o Fernando avaliou, eh, eles me pareceram bem satisfatórios. A gente teve alguma questãozinha ali, mas era muito relacionado mais ao agente do que ou da base de conhecimento do que efetivamente ao serviço. Então, isso nos deixa mais seguro para ligar a escrita. Eh, um fato bem positivo é que o Fernando já conseguiu abrir o primeiro PR e criar umas correções ali, então, sem mexer no cord, então ele mexeu só no pacote dele, o que isso já prova que funciona eh a nossa estratégia.

  
  

### **00:04:03**

  

**Gabriel Mocelin:** Então isso foi um pouito positivo. E daí o primeiro ponto, né, eh, com isso dito, né, que é efetivamente a gente entender se a gente liga a escrita eh após esse checkpoint aqui. A gente começa a derrubar outra aplicação, já sobe, faz isso amanhã, ah, sexta-feira vamos paraa segunda, não tem problema. Eh, eu não não sei se existe um certo ou errado aqui, mas eu não me oporia em começar a fazer fazer isso agora. Eh, as duas podem conviver desde que o pessoal não mencione nas duas, se elas estiver com a com a escrita ligada. Ninguém menciona desde o momento que a gente ligou o drun na aplicação antiga, mas é um risco, né, que a gente pode ter problemas ali. Eh, a gente criou alguns guard cluses ali nesse meio tempo. Então, o que diminui esse risco, que é efetivamente um chamado que foi resolvido, ele não é remencionado, ele não pode ser remencionado.

**Igor Oliveira:** Так.

**Gabriel Mocelin:** Se ele for remencionado, ele vai bater nesse guard cloud e vai falar: "Poxa, esse aqui já tá resolvido, eu não tenho nada o que fazer".

  
  

### **00:05:05**

  

**Gabriel Mocelin:** O que é bom porque isso diminui o custo de uso de LLM. Então não fica batendo na LLM para verificar se vai ajustar, se não vai. Então acho que esse é um fator positivo que contribui pra gente ligar a escrita. Eh, então acho que esse esse é o esse é o esse é o ponto que eu queria trazer. Se a gente ligar hoje, a gente tem um acompanhamento curto e à noite tem uma rotina que escreve as coisas no Gira. Então não vai ter ninguém olhando e ela precisa de uma aprovação. Se a gente fizer isso amanhã de manhã, a gente tem um dia inteiro e daí o Fernando também pode acompanhar.

**Lucas Souza:** Agora não pode, meu amor.

**Igor Oliveira:** Ла.

**Lucas Souza:** Agora não, cara. Desculpa, gente. Desculpa.

**Gabriel Mocelin:** Imagina, Fernando.

**Lucas Souza:** M.

**Gabriel Mocelin:** Eh,

**Lucas Souza:** M.

**Gabriel Mocelin:** então amanhã a gente teria o o Fernando ou o time de Collections auxiliando no dia todo, olhando para o que aparecer. Não sei se vai aparecer. Ontem, por exemplo, apareceram diversos chamados no final do dia.

  
  

### **00:05:54**

  

**Gabriel Mocelin:** Então isso pode ser que aconteça e pode ser depois o nosso expediente que ninguém vai olhar no final das contas. Eh, e com isso a gente precisa saber se pá se der algum problema, como é que a gente puxa o RBAC, eh, quem que fica de backup para olhar para isso e tudo mais. Eu acredito que o a questão de backup para olhar para isso manualmente pode continua com collections, não faz muito eh sentido que a gente olhe para pros chamados ali. Eh, acho que é isso sobre ligar a escrita. Eu tenho mais uma série de tópicos aqui, mas eu queria ouvir um pouquinho vocês.

**Igor Oliveira:** com vocês, vocês que decidem.

**Fernando Matheus:** Boa. Eh, acrescentando um pouco, eu tava agora à tarde vendo o processo lá do da plataforma e realmente ela não consegue resolver alguns casos por falta de contexto ou alguns que estão um pouquinho mais restritos, né? E aí foi o primeiro caso que eu até tava falando com o Mocelin, que é o registro de parcelano na recupera. a gente só realmente criou uma nova base de conhecimento e alterou um guard sem mexer em nada da plataforma em si.

  
  

### **00:07:05**

  

**Fernando Matheus:** E aí a gente tá na espera de um chamado que consiga realmente de fato rodar esse esse carinho. E aí como a gente tá no começo de mês, né, dia 5, é geralmente que um pessoal entra em contato para fazer pagamento e tudo mais, e a gente tem um fluxo de tickets um pouco maior, realmente e a gente pode tá tá fazendo essa transição, mas referente à escrita, eu acho que dá super para seguir, sim. E a gente ficar aqui de olho no eh monitorando, né, a parte da plataforma e ver se foi realmente alguma coisa de base de conhecimento ou se tem alguma outra coisa, que a gente não fica impedido de de resolver os tickets de qualquer forma, porque a gente tem o nosso agente também que resolve esse ticket, né? Então, se der errado, a gente tem uma uma segunda via aí pra gente poder tratar também.

**Gabriel Mocelin:** Boa. Boa.

**Igor Oliveira:** Tô entendendo que é,

**Gabriel Mocelin:** Pode falar, Igor. Perdão.

**Igor Oliveira:** tô entendendo que é sinal verde pro rollout. É isso, né, Fernando?

  
  

### **00:08:02**

  

**Fernando Matheus:** Sì.

**Igor Oliveira:** Tá. E aí, só uma dúvida. Eh, e então, beleza, subimos, desligamos as outras. Você tem o cloud code para resolver. Aí o que você tá falando é tá no rollout. Conforme vai aparecendo as casas eu vou ajustando o que falhar. É isso.

**Fernando Matheus:** Isso aí, tipo, eu eu montei uma rotinazinha no no data Dog que a gente consegue ver todos os traces, todos os nós que ele tá percorrendo, eh, pra gente saber se é alguma coisa do core, né, alguma coisa de plataforma ou se é alguma falta de conhecimento de fato, né? E aí,

**Igor Oliveira:** Так.

**Fernando Matheus:** acho que 90% é falta de conhecimento. E a gente vai incrementando esse conhecimento à medida do tempo, né?

**Igor Oliveira:** Maravilha. Aí é vida normal, né? Aí é vida de de bloque,

**Gabriel Mocelin:** É, acho que isso vai ser 99% dos casos vai ser isso, né? Eh, o pessoal vai ir incrementando os seus agentes conforme os corner cases forem aparecendo.

**Igor Oliveira:** tá?

  
  

### **00:08:55**

  

**Gabriel Mocelin:** Não tem muito para onde correr,

**Igor Oliveira:** E é e rollout hoje ou amanhã? F. Desse jeito.

**Gabriel Mocelin:** cara. Tem coisas que eu consigo puxar hoje, tipo, derrubar outra aplicação, já não tem ninguém chamando ela, então eu posso derrubar ela, escalar a réplica para zero. Então isso isso é bem bem tranquilo de de subir. É, a gente tem uma ordem, a gente vai ter que mudar duas variáveis e a gente já tem uma ordem de deploys aqui muito bem definida pr pra subir que contribui pra troca da do valor da variável que precisa rodar um deploy novamente, que é efetivamente as variáveis de escrita tanto no gira quanto na bater na na creditas pra solução do dos casos, né? Então isso dá para fazer, dá para fazer hoje e amanhã a gente fica só com um acompanhamento assim. Não, não, não acho que a gente tem algum problema eh para além disso, sabe? E de novo, o máximo que pode acontecer é não funcionar e a gente subir de volta outra aplicação. Não tem muito muito segredo assim.

  
  

### **00:09:55**

  

**Gabriel Mocelin:** Ou só dar um rollback ali nas variáveis e voltar pro dry run e a gente segue como tá para e entender e ajustar a casinha. Então eu me disponibilizo em após esse papo aqui já começar a fazer o rollout. É mais tempo de observação na sexta-feira, inclusive.

**Igor Oliveira:** Boa. Tô tô falando no mudo aqui, mas para mim convidado. Se ninguém sou pro Zé, vamos embora.

**Gabriel Mocelin:** Boa. Eh, outro ponto que eu tenho aqui, eh, que já tá, tá anotado aqui, mas acho que já tá OK. O Fernando já tinha passado a lista de pessoas que aprovam os chamados lá. Então, já vou vou vou seguir com vou seguir com aquela com aquela lista. Não sei se foi o Fernando, se foi o Mateus, mas alinei me passou lá quais são os e-mails das pessoas que aprovam, elas já estão no canal e tudo mais. Então isso isso já não é eh isso seria um impedimento, né, porque você não bloquearia isso já tá OK. Eh, algo que depois se se os meninos ali, o Gabriel e o e o Samuel que estão mais mais por dentro quiserem comentar, que é a gente ainda assim achou o processo de plug and play na plataforma um pouquinho complexo, eh, e que a gente já tem uma tem uma série de cards já criados aqui, eu acho que valoria pontuar, eh, para que a gente chega numa num estado em que nenhum arquivo fora do pacote do agente precisa ser

  
  

### **00:11:17**

  

**Gabriel Mocelin:** alterado paraa adoção da plataforma. Acho que é onde vai mais brilhar o olho do pessoal, assim. E acho que é isso, é isso do do meu lado, assim, dos pontos mais relevantes que eu tinha para trazer em relação a isso.

**Igor Oliveira:** Aí, só uma dúvida para ver se eu tô com às vezes vocês falam no idioma de vocês, eu preciso traduzir, tá? meu cabeça. Mas o, se eu tô, se eu entendi bem, ô Mocelinho, eh, você falou que tem algumas pendências ainda quanto ao pacote de instalação, eh, mas que tá já mapeado para desenvolvimento. É isso.

**Gabriel Mocelin:** É tipo, a Genteко. consegue adotar da maneira que a gente tem hoje e discriminado o runbook de adoção, mas a os meninos sentiram que ainda há uma certa complexidade mesmo com o uso de a e a ideia é reduzir essa complexidade para ser uma coisa um pouco mais fluida. Vamos colocar assim.

**Igor Oliveira:** Tá bom. Aí a dúvida é, eh, pensando na nossa data de lançamento aí pré-setada terça-feira, dá tempo de fazer esse reajuste ou isso vira um um segundo um segunda versão que vai ser entregue na sequência ou isso inclusive é um impeditivo para lançar na terça?

  
  

### **00:12:38**

  

**Igor Oliveira:** Vamos ter que repensar aqui.

**Gabriel Da Costa Alves Junior:** M. Ah, não é impetitivo para lançar. Ah, como o Gabriel também já adiantou, eh, já é possível adicionar novos agentes ali, seguindo que a as as escrios de criação existentes, mas a gente sentiu uma dificuldade e isso porque a gente participou de todo o processo de reestruturação a criar esses novos agentes. E a gente notou que era necessário ter conhecimento de coisas ah da plataforma, não só do domínio ali. Então essa reunião de agora ela, assim todo o aval for dado, a gente já tem vários PRs ali de melhorias tirando algumas dessas barreiras, tá? Então nós criamos dois agentes fora de collections, no caso ali de components. Tivemos essa dificuldade, implementamos melhorias que vão entrar hoje. A ideia é com essas melhorias a gente testa elas criando os próximos agentes que a gente espera serem bem mais fluidos, né? Ah, inclusive assim com um roteiro assistido pela própria por novas skills de a para que a perguntas de produtos sejam respondidas e a pessoa consiga ali na hora criar algo mais rápido.

  
  

### **00:14:03**

  

**Gabriel Da Costa Alves Junior:** Mas isso ainda não foi testado.

**Igor Oliveira:** Ah, tá. Então, então quer dizer que tinha, vocês identificaram pontos de melhoria, já atacaram os pontos de melhoria, vão testá-los agora. Então, um prognóstico para um lançamento no começo da semana que vem não é nenhum absurdo. A gente poderia trabalhar com isso eh de agora já imaginando que o teste vai ser OK. Se não for, tudo bem. A gente tá pelo menos com uma versão melhor. É isso,

**Gabriel Da Costa Alves Junior:** Isso não é um absurdo pensar nisso,

**Igor Oliveira:** né?

**Gabriel Da Costa Alves Junior:** mas eu sempre mantenho um pouco de de de cuidado que ainda não foi

**Gabriel Mocelin:** ПS.

**Igor Oliveira:** Não, claro não.

**Gabriel Da Costa Alves Junior:** testado.

**Igor Oliveira:** Tá bom, então tô mais tranquilo aqui do E tudo bem se a gente chegasse na conclusão que tivesse que adiar, tá?

**Gabriel Da Costa Alves Junior:** Uhum.

**Igor Oliveira:** Não ia ser o ideal, mas vida é assim, né? É melhor lançar uma coisa que consiga ter aderência imediata, eh, do que a gente dar um tiro no pé aí e acabar complicando a nossa vida.

  
  

### **00:14:57**

  

**Gabriel Da Costa Alves Junior:** Exato.

**Samuel Chagas:** M. Yeah.

**Igor Oliveira:** Что? Samuel travou.

**Samuel Chagas:** Voltei.

**Igor Oliveira:** Voltou. Voltou.

**Samuel Chagas:** Ah, era, acho que foi minha conexão, ficou congelado para todo mundo. Eu ia perguntar o seguinte, ah, sobre expectativas, eh a expectativa ali de lançamento da plataforma na terça-feira, ela já vem acompanhada com a expectativa de a partir de, pô, quarta-feira termos times já querendo plugar aqui ou não. a gente lança, mas ainda dá uma pequena segurada para ajustes finos. Como que seria? Como que você tava pensando ali, sabe?

**Gabriel Mocelin:** Já tô dando risada aqui porque a expectativa do pessoal era ter isso pronto o ano passado.

**Igor Oliveira:** Oh. Oh.

**Gabriel Mocelin:** Quantidade de gente que me chama por dia aqui para perguntar se já dá para colocar a gente aí. Tá f\*\*\*.

**Igor Oliveira:** Ó o Renato. O Renato tá aí, ó. O Renato é um dos interessados.

**Renato Rodrigo Chinaglia:** Sim, tô bem interessado.

**Gabriel Mocelin:** É, então o Renato já me chamou, o Aurélio 5 minutos antes de começar essa reunião já me marcou numa trade.

  
  

### **00:16:06**

  

**Gabriel Mocelin:** Então, eh, a expectativa é é essa, assim, não acho que não podia deixar de perder a piada assim.

**Samuel Chagas:** é lançar e já abrir a plataforma.

**Gabriel Mocelin:** É, tipo,

**Samuel Chagas:** Ага.

**Gabriel Mocelin:** tem

**Igor Oliveira:** Não, e assim, se vocês aí, gente, é nossa a iniciativa, tá? Se a gente quiser fazer uma fila de de onboard em beta, assim, a gente pode fazer essa estratégia, tá? Eh, não tem problema. A gente fala: "Ó, Renato, você tá aqui com a gente mais perto, vence a cobaia número dois, a gente faz uma filinha, faz sabe, uma escala, não tem problema. É nossa estratégia é nossa. O ideal é que tivéssemos prontos para entrar mais alguém. Vai, eh, se fosse todo mundo, maravilhoso. Se não for, tá tudo dentro do esperado também. A gente só é só ter uma estratégia clara para demonstrar na hora e não virar bagunça ali pra turma. Boa noite.

**Samuel Chagas:** É porque sobre as melhorias que a gente apontou hoje, principalmente o Gabriel trouxe várias melhorias, eh eu esperava na minha cabeça a gente implementar essas melhorias, trazermos mais agentes do nosso contexto, ver se as melhorias de fato surtiram efeito para a partir daí, poxa, beleza, fluiu bem, vamos liberar.

  
  

### **00:17:16**

  

**Samuel Chagas:** Meu medo é assim, o medo sincero de não dá tempo de fazer isso tudo até terça, tá? Eu não sei, Gabriel, os dois Gabriéis, né, Mocelinho e Gabriel Júnior, se vocês estão com a mesma mesmo feeling assim, sabe, do que eu tive aqui. Meu medo é a gente não conseguir implementar as melhorias, validar as melhorias a ponto de na terça já poder falar, pô, tá testado, tá validado, vamos abrir para para outros times entrarem. uma uma estratégia de onboard de outros times mais controlado, como você citou, Igor. Eu acho, pelo menos para hoje, para mim,

**Igor Oliveira:** Всё.

**Samuel Chagas:** na minha cabeça, é o que faria mais sentido ali para a partir de terça, tá? M. do que liberar geral ali para todo mundo querer já pro lugar. É assim, é, é o meu feeling, tá galera? Não sei se vocês têm a mesma mesma o mesmo sentimento ali.

**Renato Rodrigo Chinaglia:** Uhum.

**Igor Oliveira:** Aí eu troco no final.

**Renato Rodrigo Chinaglia:** Poxa, eu ia perguntar sobre isso mesmo, se a gente pode tentar, sei lá, plugar alguma coisa, tentar testar alguma coisa, sei lá, em stage ou ou tentar jogar algo para prod também, sei lá, uma skill que seja, só para testar.

  
  

### **00:18:25**

  

**Gabriel Mocelin:** Bom, a gente conseguiu separar os ambientes eh de staging. Eh, então staging é bem bem tranquilo de de subir, né? É só cuidar ou deploy lá,

**Renato Rodrigo Chinaglia:** Aham.

**Gabriel Mocelin:** mas acho que isso domínio de suporte touring que tem que fazer o approval review ali para subir pra Prod, né? já que a gente mudou estratégias de CI há um há um tempo,

**Renato Rodrigo Chinaglia:** Aham.

**Gabriel Mocelin:** então eu acho que tá tá tá dá para dá para dar uma brincada ali já com a

**Renato Rodrigo Chinaglia:** Mas ah, boa.

**Gabriel Mocelin:** aplicação,

**Renato Rodrigo Chinaglia:** Eu tava pensando justamente isso de tentar subir algumas coisas em stagem e tentar ver o que que ele faz, sabe?

**Gabriel Mocelin:** não, ela tem chaves de da do light ll separado, é tudo outro custo,

**Renato Rodrigo Chinaglia:** Uhum.

**Gabriel Mocelin:** tá tudo separado ali, eh, o uso de de staging, porque o ideal é que naça lá, né,

**Renato Rodrigo Chinaglia:** Mãe,

**Gabriel Mocelin:** acho que vai ter cenários que a gente vai pegar aqui em que não é possível testar um stage porque, sei lá, bate em um banco de 1 terceiro e que a gente não existe um banco ali para testar e tudo mais.

  
  

### **00:19:17**

  

**Renato Rodrigo Chinaglia:** nem

**Gabriel Mocelin:** Então, sei lá, alguma coisa no na incrível recupera, enfim, eh tem coisas que de fato não vai dar,

**Renato Rodrigo Chinaglia:** Aham.

**Gabriel Mocelin:** então por isso a gente preferiu separar ali o os ambientes. Acho que vale vale a pena dar uma olhada assim.

**Renato Rodrigo Chinaglia:** E nas questões de melhorias, a gente pode fazer in join e depois só mandar o PR, dar uma olhada se tá tudo certo.

**Gabriel Mocelin:** Eu não me oponho.

**Renato Rodrigo Chinaglia:** É porque eu tô tô me disponibilizando aí. me ajuda. Eu acabei de a gente mudou o time ali de L man, tipo, peguei, tô pegando contexto de collection também, mas poxa, se precisar de alguma ajuda também nesse sentido, pode contar comigo. M.

**Gabriel Mocelin:** Так. Yeah.

**Gabriel Da Costa Alves Junior:** Acho que vai ser até corroborando aqui como Samuel falou, eh, nós temos já melhorias para esse onboard mapeadas e prestes a serem implementadas. Ah, e eu acredito que na terça-feira a gente vai ter essa validação, mas não segurança de que todo qualquer todos os times vão, a gente vai conseguir dar suporte se necessário, se todos eles tentarem.

  
  

### **00:20:25**

  

**Gabriel Da Costa Alves Junior:** Eu acho que um boarding progressivo, a gente escolhe um de piloto que não tenha nenhum contexto da plataforma para para de fato validar ali o quão fácil tá. pode ser o caso do seu, Renato, eh,

**Renato Rodrigo Chinaglia:** Sim.

**Gabriel Da Costa Alves Junior:** de de trazer novos agentes ali, eh, e, e o seu feeling de o quanto fácil tá isso, que a gente pode até ter tá envieszado aqui, né, pensar Uhum M.

**Renato Rodrigo Chinaglia:** Assim, uma visão de fora, né? E poxa,

**Henrique Luiz Sousa:** Ha.

**Gabriel Da Costa Alves Junior:** பண்ண

**Renato Rodrigo Chinaglia:** tem limite nos tokens porque conforme mais gente vai entrando e mais a gente vai atuando, mais card vai sendo resolvendo. A gente tem toque para tudo isso. M.

**Gabriel Mocelin:** Eh, sinon eh, vamos colocar, a gente tem um limite de uso daqui do do LM. Eh, foi calculado uma média olhando para collections e um uma grande sobra gordinha ali. Porém, eh, uma coisa que a gente vai evoluir está mais pra fase dois, três, que era um papo que a gente tinha lá atrás, eh, o Igor talvez deve lembrar que é em relação a métricas.

  
  

### **00:21:33**

  

**Gabriel Mocelin:** E o time de Sport Tuling eh vai ficar responsável para olhar para isso e cobrar o pessoal. Imagina que você tenha um um agente lá que tá gastando uma nota, tá vindo muito chamado e se estourar os tokens daquela daquela chave,

**Renato Rodrigo Chinaglia:** Угу.

**Gabriel Mocelin:** ele vai derrubar todos os outros, que a chave é única. Então a gente vai precisar ainda evoluir nas questões de monitoramento, tá? Acho que é o complemento da da resposta e qual que estratégia a gente tem.

**Samuel Chagas:** Что?

**Gabriel Mocelin:** De qualquer forma, se a gente entender que, pô, tá subindo muito, muita coisa, muito rápido, a gente já vai acionando ali IAM, eh, para eles irem aumentando o limite.

**Renato Rodrigo Chinaglia:** Eh, era um dos pontos que eu tinha anotado aqui, porque imagina se você tem um fluxo ali que é muito importante, não pode parar de jeito nenhum e daí por causa de outro fluxo ali, consumiu todo o token, o fluxo principal ele ele morre, né?

**Gabriel Mocelin:** Sim, sim. Mas foi foi uma foi um debate ali com o Auréli, com o pessoal de Machinani,

  
  

### **00:22:27**

  

**Renato Rodrigo Chinaglia:** Угуm.

**Gabriel Mocelin:** qual seria a melhor estratégia ali. E eles o o Auréli trouxe trouxe uns motivos ali do do uso de de uma K só para muito voltado à manutenção. Teve até uma troca de uma DR ali do lado deles. Então isso foi bem bem bem detalhado e tá todo mundo ciente de que vai funcionar assim.

**Renato Rodrigo Chinaglia:** Beleza. Obrigado.

**Henrique Luiz Sousa:** Só é trazer um ponto de aqui, voltando um pouquinho atrás ali, eu gosto da ideia também já de um time eh de fora entrar na na na esteira aqui na plataforma. E só ia sugerir pro Renato começar eh com a entrada do dos das PRs que que o Gabriel comentou aí que que já estão prontas e

**Renato Rodrigo Chinaglia:** Não vi.

**Henrique Luiz Sousa:** que que vão vão passar por revisão, né? Então, eh, com isso já vai tá numa versão mais próxima do que a gente tá tá pensando. É claro que pode ter algum ajuste, alguma coisa, mas só entrando com ela em sequência para já ajudar a gente a validar, a entender se tem mais algum outro ponto também.

  
  

### **00:23:40**

  

**Igor Oliveira:** Bom, ponto aí, só para então resumir aqui, tentar direcionar a gente paraa estratégia de lançamento, tá? Eh, temos algumas opções na minha cabeça, ver se vocês me acompanham, a gente decide qual que a gente quer. A opção A para mim é mantemos o lançamento na terça-feira. Eh, A gente faz a reunião, apresenta a plataforma que ela é o que é, não tem muito o que que mudar, faz um show, um um cas, mostra o use case de de components, como a gente já tinha previsto, e acaba a apresentação falando. Agora, próximos passos são experimento piloto aqui, onboarding piloto número dois, que vai ser Renato e o pessoal de de Lowan lá. Eh, fase dois, no dia tal, a gente já bota uma data, liberação pros demais, ou senão fase dois, piloto de mais três contexto, depois, sabe, já monta um cronograma de de escala. Opção um. Opção dois, adiamos a reunião paraa quarta. Sei lá, vocês me contam quando dá quinta, quando dá mais mais tempo e a gente já faz tudo de uma vez e libera tudo.

  
  

### **00:24:49**

  

**Igor Oliveira:** Eh, eu vejo esses dois caminhos pra gente e a gente escolher seguir. Eu acho que minha opinião, estou confortável com ambos, mas às vezes a gente adia e não tá confiante também. Então, eh, queria ouvir vocês, mas eu vejo esses dois caminhos aqui pra gente bater o martelo que a gente faz semana que vem. Que que vocês acham? Tive um terceiro também fica à vontade.

**Samuel Chagas:** É, eu tô mais inclinado em apoiar a primeira primeira versão ali. Lançamento na terça,

**Gabriel Mocelin:** Boa também.

**Samuel Chagas:** um board mais controlado para um time daí x dias, depois mais X times daí um outros dias.

**Gabriel Mocelin:** Eu gosto dessa dessa ideia.

**Samuel Chagas:** Eu acho que eu gosto dessa dessa abordagem.

**Gabriel Mocelin:** um roadmap bem estabelecido ali.

**Igor Oliveira:** Tá bom.

**Henrique Luiz Sousa:** Concord Achou achou mais segura também.

**Lucas Souza:** a gente no na agenda de lançamento,

**Gabriel Mocelin:** О.

**Lucas Souza:** a gente apresenta esse Worldap também.

**Igor Oliveira:** É isso.

**Lucas Souza:** Acho que é dá essa visibilidade e aí já tranquiliza a turma também.

**Igor Oliveira:** É isso aí, combinados.

  
  

### **00:25:58**

  

**Igor Oliveira:** Aí vamos eh ser pragmático aqui e falar do dos entregáveis. Então, tinha falado com o Gabriel ontem. O que que eu tô imaginando? Super aberto aqui paraas sugestões. De novo, a iniciativa é nossa. Eu imaginei três coisas, uma que pode ser uma apresentação só, tá? Tanto faz, mas três elementos. Uma apresentação do que é a plataforma conceitual, a plataforma é isso, ela funciona assim, era um repositório único, blá blá blá blá blá, tudo em programes. Dois, use case. Aí mostrar como foi o onboarding de de components ou de collection. Vocês escolhem aí quais os exemplos vocês querem dar. Só pra gente tangibilizar. Quatro. entrega da documentação, ou seja, starter kit, ó, tá aqui, vocês têm que ler isso, eh, ou quando atualizar vai tá tudo aqui, tudo mais. quatro agora que a gente combinou, roadmap de de onboarding. Aí a gente já conta como vai ser essas essas fases de de onboard. Vocês estão fechados com esse esquema? Eh, alguém se opõe?

  
  

### **00:27:04**

  

**Igor Oliveira:** Eu tenho alguma refino para fazer,

**Gabriel Mocelin:** Não, eu posso, a minha pode contribuir com o esboço inicial aí da apresentação.

**Igor Oliveira:** tá? Aí eu peço para alguém aqui seu pedir eh seu de concatenar essa apresentação ou esses materiais e manda, por favor, na segunda-feira, pode ser no canal, a gente vê junto e terça-feira vocês

**Lucas Souza:** Eu eu pico com essa

**Igor Oliveira:** aprendem,

**Lucas Souza:** responsa de mandar a apresentação final.

**Igor Oliveira:** tá bom? Aí você coordena aí, Lucas.

**Lucas Souza:** Uhum.

**Igor Oliveira:** Segunda-feira a gente faz um touch point A5 mesmo. Eu vou estar lá no escritório, se precisar a gente eh quem tiver lá se junta e a gente terça-feira faz a reunião. Beleza?

**Lucas Souza:** Ш.

**Igor Oliveira:** Eh, tem um outro ponto que eu ia dizer. Bom, é isso. Muito bom, hein? Vai sair esse negócio. Já saiu, né? Agora já vai ligar aí collections e componí. Muito bom. Parabéns.

**Samuel Chagas:** Agora é sair daqui e testar em prod igual doido aqui agora.

**Igor Oliveira:** Ó, eu quero dizer aí, esse monte de factor aí, tem até o Mateus na factor, nós estamos lançando um produto bem bacana, tá? É digno de de desta tarja aí.

**Samuel Chagas:** Ok.

**Lucas Souza:** pode chamar de factory, tá?

**Igor Oliveira:** Eh,

**Lucas Souza:** Esse esse batalhão aqui.

**Igor Oliveira:** mas isso aí, pessoal. Parabéns mesmo. Bem bacana. Acho que é só o começo. Eh, final do ano eu quero ver esses números aí de KTLO eh, selfine voando. Beleza? Algum outro ponto vocês querem trazer pra gente fechar ou tudo certo? Todo mundo sabe o que fazer?

**Gabriel Mocelin:** É isso.

**Gabriel Da Costa Alves Junior:** Tudo certo?

**Gabriel Mocelin:** Fechou.

**Igor Oliveira:** Valeu,

**Samuel Chagas:** Beleza.

**Igor Oliveira:** turma.

**Gabriel Mocelin:** Valeu,

**Gabriel Da Costa Alves Junior:** Valeu,

**Gabriel Mocelin:** galera.

**Gabriel Da Costa Alves Junior:** pessoal.

**Samuel Chagas:** Valeu, pessoal.

  
  

### **A transcrição foi encerrada após 00:29:10**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
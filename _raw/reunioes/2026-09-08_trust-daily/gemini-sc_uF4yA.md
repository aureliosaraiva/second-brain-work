# **ð Observações**  

 set. 8, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA5MDhUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?usp=drive_web&tab=t.va2e8bkfj8qx) 

  
  

### **Resumo**

Reunião abordou bloqueios técnicos e status de políticas de biometria para otimizar fluxos operacionais e desenvolvimento.  
  
**Status de formulários e biometria**  
Formulários de benefícios enfrentam bloqueios técnicos exigindo suporte adicional para testes. Políticas de biometria avançam com integrações em progresso.  
  
**Desafios e integrações Único**  
Implementações de mitigação de erros na Único foram concluídas. O lançamento aguarda prontidão das políticas de recuperação de conta.  
  
**Pendências e automação OCR**  
OCR foi desbloqueado com uso previsto para segunda-feira. Tarefas de backoffice seguem para o backlog após validação.

  
  

### **Decisões**

## **Alinhada**

  - **Estratégia de testes compartilhada adotada** A estratégia de testes será alterada para envolver os membros da squad, visando otimizar a preparação de ambiente e a carga de trabalho na criação de massa de dados.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Resolver Bloqueio: Resolver o bloqueio do formulário no ambiente de teste e realizar os retestes necessários.
  - \[Luiz Morais\] Contatar Flávia Casagrande: Pingar a contata caso Rodrigo Antas não responda sobre a interação com os benefícios.
  - \[Gustavo Akira Uekita\] Adicionar Políticas: Conversar com a equipe sobre a inclusão de regras específicas para Autoecity e Autofim.
  - \[Guilherme Malinski\] Detalhar Entregas: Atualizar o quadro de tarefas com os detalhes das entregas de inercer sem benefícios.
  - \[Guilherme Malinski\] Criar Driver OCR: Solicitar a Bruna a criação do driver para estruturar regras baseadas em dados extraídos pelo reconhecimento de caracteres.
  - \[O grupo\] Negociar Testes: Articular a colaboração com outros times para otimizar os procedimentos de testes em ambientes de staging.

  
  

### **Detalhes**

  - **Atualização do formulário de benefícios**: Luiz Morais identificou quatro problemas anteriores no formulário de benefícios, incluindo a repetição de cabeçalhos e espaçamentos excessivos. Atualmente, Luiz Morais encontrou um novo bloqueio no formulário que impede o avanço necessário para a geração de uma nova proposta. Luiz Morais entrou em contato com Rodrigo Antas sobre o problema, e a meta é resolver este bloqueio, realizar testes no ambiente de \*stage\* e manter o projeto nesse ambiente enquanto a pessoa trabalha em outras demandas ([00:03:10](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.uw2e07v6fdy9)).
  - **Contatos de suporte para a área de benefícios**: Diante do bloqueio relatado por Luiz Morais, Gustavo Akira Uekita sugeriu que, caso Rodrigo Antas não responda, a equipe pode contatar Fábia Casagrande ou "Rio", que são outros contatos de referência para a área de benefícios, para auxiliar na resolução ([00:05:13](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.czd5bhum1cvn)).
  - **Desenvolvimento de políticas e centros de custo**: Gustavo Akira Uekita informou que o mapeamento de centros de custo já está em \*trust\*, e a integração entre política e centro de custo de biometria está em progresso. Além disso, Gustavo Akira Uekita está adicionando uma \*Pull Request\* para expandir a análise de biometria, incluindo novos campos e índices, processo que encontra-se em revisão de código ([00:05:13](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.czd5bhum1cvn)).
  - **\*\*Implementação de \*Quick Wins\* e mitigação de \*race conditions\*\*\***: Gustavo Akira Uekita concluiu a implementação de \*refresh result\* para evitar o desperdício de resultados da Único causados por \*race conditions\*, deixando de considerar apenas aprovações. Adicionalmente, Gustavo Akira Uekita possui uma \*Pull Request\* em revisão de código referente a outra mitigação para evitar a perda de requisições, visando reduzir custos operacionais com a Único ([00:05:13](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.czd5bhum1cvn)).
  - **Status das políticas de documentoscopia e biometria**: Gustavo Akira Uekita verificou que a política de documentoscopia atual cobre apenas crédito consignado, sendo necessária a inclusão de \*auto\* e \*city\*. A política de biometria já cobre o consignado e está apta para testes. Quanto ao aplicativo Único, as políticas de recuperação de conta não estão prontas; a equipe de fraude deve abrir um chamado para a equipe de motores, e a equipe de fraude informará quando o processo estiver concluído ([00:06:45](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.hybruc4lqe8s)).
  - **Desafios técnicos na implementação da Inércia**: Luiz Morais comentou sobre a dificuldade técnica de realizar a transição apenas por inversão, dado que contratos novos exigem \*tokens\* e requisitos adicionais. Luiz Morais sugeriu que, para fluxos complexos como o do formulário de benefícios, seria ideal obter mais apoio do time responsável nos testes, pois a preparação de ambiente e massa de dados demanda horas de trabalho manual ([00:08:18](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.bw4nj350w2fj)).
  - **Alinhamento de capacidade e colaboração entre times**: Gustavo Akira Uekita e Henrique Luiz Sousa discutiram a importância de alinhar a disponibilidade de outros times durante a fase de \*spike\*. Henrique Luiz Sousa esclareceu que a Inércia é geralmente utilizada justamente quando os outros times não possuem capacidade (\*capacity\*) para parar e codificar ou testar, mas concordou que negociações de apoio são válidas sempre que possível ([00:09:52](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.8loed3z8vnky)).
  - **Impacto no lançamento da Único**: Gustavo Akira Uekita confirmou que, devido à falta de prontidão das políticas de recuperação de conta, não é possível subir a Único no momento. É necessário aguardar as modificações na equipe de motores antes de realizar a subida em produção, apesar de a parte do aplicativo já estar funcional e testada ([00:11:29](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.t0ik6j1dryuw)).
  - **Desempenho das telas de benefícios**: Luiz Morais relatou que as telas de benefícios estão em 100% de operação há quase duas semanas, apresentando uma conversão cerca de 20% superior à do Serasa. Embora existam ajustes menores no \*backlog\* e questões de observabilidade, o fluxo está mais fluido e rápido, e a maioria dos problemas críticos já foi tratada ([00:13:53](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.r3kb59mc2wof)).
  - **Pendências de desenvolvimento**: Guilherme Malinski e Luiz Morais revisaram as tarefas pendentes, incluindo a separação da orquestração por domínio (biometria e documentoscopia) e a criação de funcionalidades de documentoscopia e biometria no \*backoffice\*. Luiz Morais confirmou que essas tarefas estão no \*backlog\* e que o trabalho nelas será iniciado após a resolução dos testes atuais ([00:16:03](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.ol3nez5u5q6d)).
  - **Ajustes na agenda da equipe**: Henrique Luiz Sousa moveu a retrospectiva para o horário do refinamento. Guilherme Malinski concordou com a alteração, informando que a equipe possui outras tarefas para focar e que não há pontos pendentes urgentes para discutir no refinamento neste momento ([00:17:08](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.y3ydsq1o5ahr)).
  - **Status do Reconhecimento Óptico de Caracteres (OCR) e próximas etapas**: Guilherme Malinski informou que o bloqueio do OCR foi resolvido, com a previsão de uso disponível a partir da segunda-feira. O próximo passo de Guilherme Malinski será solicitar a criação de um \*driver\* para estabelecer regras baseadas nos dados extraídos pelo OCR (como identificação de documentos de renda ou verificação de senhas), permitindo a automatização de fluxos de decisão ([00:17:59](https://docs.google.com/document/d/1ZUzF-lfjQQXIfpFhs_tAGJoTMtItT_Jm4Aisc_uF4yA/edit?ouid=108913238464406425154#heading=h.awmalwv2hqv3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=q16H5MuXVtO90o2Okz8xDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 8, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:59**

  

**Gustavo Akira Uekita:** Onde

**Guilherme Malinski:** Á.

**Guilherme Malinski:** E aí, Gu? Belê de volta,

**Gustavo Akira Uekita:** é aqui?

**Guilherme Malinski:** hein, mano.

**Luiz Morais:** Bom dia, pessoal.

**Guilherme Malinski:** E aí, Luiz? Belê?

**Luiz Morais:** Beleza.

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** Tá mais

**Guilherme Malinski:** Graças a Deus, mano. Quase que sabe me entubar lá, ia virar uma cagada só,

**Gustavo Akira Uekita:** Isso.

**Guilherme Malinski:** mas graças a Deus deu tudo certo.

**Luiz Morais:** certo,

**Gustavo Akira Uekita:** De

**Luiz Morais:** cara.

**Guilherme Malinski:** Peguei uma inflamação na garganta, afetou todos os músculos da garganta, aí deixou tudo minha garganta, né? Eu tava conseguindo falar. não tava conseguindo respirar direito. Aí só com antibiótico na aveia, né, intravenosa lá, já começou a surtir efeito. Aí fiquei internado três dias lá tomando sem remédio lá, mas daí tô tô 10 agora, graças a Deus.

**Luiz Morais:** pauta de ano é uma sensação boa, né?

**Guilherme Malinski:** Você é louco, mano. Não sei comer, não sei falar, mano, que eu tava sentindo.

  
  

### **00:02:05**

  

**Guilherme Malinski:** Dava para falar, não sei falar nada.

**Luiz Morais:** Bom dia.

**Gustavo Akira Uekita:** Jika

**Guilherme Malinski:** Tava f\*\*\*. Foi da hora, graças a Deus.

**Luiz Morais:** Eu passei só um episódio,

**Guilherme Malinski:** Па.

**Luiz Morais:** comi, eu suspeito que foi um camarão, mas comi uma pimentinha esquisita também. Aí começou a arder. De madrugada eu acordei com as narinas assim fechada. Eu quase não conseguia respirar. Foi algo terrível. A sorte que eu tomei o corticode lá e meu corpo reagiu muito rápido,

**Guilherme Malinski:** Você tem alergia?

**Luiz Morais:** rapaz. De um tempo para cá como camarão, povo, né? Dói mais ou menos essa região e às vezes para aqui sim,

**Guilherme Malinski:** Uhum.

**Luiz Morais:** mas nos últimos meses eu tenho comido,

**Guilherme Malinski:** Você

**Luiz Morais:** tá até para ver se aos poucos volta e é comendo devagarinho, como só o caldo de camarão, a veio do camarão todo, timamente comendo ovos também. E aí, Quase não nem coça não. Não sei se é meu corpo que tá voltando a obstar ou se é impressão minha place.

  
  

### **00:03:10**

  

**Guilherme Malinski:** é louco. Se tivesse que viver sem camarão, não vivia não, cara. Camarão, gosto muito. Você tá doido.

**Luiz Morais:** 10:37 vamos puxando, né? A del entrar aí entrou não entrou,

**Guilherme Malinski:** Bora.

**Luiz Morais:** óbvio, né? lá nessa ordem inversa dessa vez. Eh, na última dele eu falei, desculpa, na última da eu falei que tinha achado quatro problemas aqui no Benefit L Forbs. falando bem rápido para quem não tava tava repetindo cabeçalhos, puters, muitos espaços acima, eh, entre outros, outros dois aqui do brador. Aí de lá para cá testei mais para ver se achava mais coisas, ataquei esses quatro aí. E hoje fazendo um reteste aqui, encontrei um bloqueio o formulário que eu do benes ainda que eu preenchia para avançar para gerar a nova proposta e refazer o teste. Não tá avançando como avançava antes. Já pinguei Rodrigo Antas e foi quem interagiu com PR. Até a próxima dele. A meta é resolver esse bloqueio, fazer os testes em stage e deixar isso uns dias rodando stage enquanto eu puxo outra coisa.

  
  

### **00:05:13**

  

**Luiz Morais:** E como ele foi só isso da minha parte.

**Gustavo Akira Uekita:** Boa. Se o Rodrigo Antes não responder, a Fáb Casagrande também é uma das nossas contatos para lá em benefícios.

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** Pode dar um ping nela.

**Luiz Morais:** boa. Casa grande.

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** Rio. Fala aí.

**Gustavo Akira Uekita:** Rio também é bom. A gente tem bastante contato com benefícios. Tá beleza, pessoal? Em relação à parte de políticas, eu tô continuando as tarefas. Desce um pouquinho, Luiz. Eu terminei a parte de coster, né? Já tá agora os centros de custos já estão em trust. a parte também de fazer o mapeamento entre política e centro de custo de biometria. Agora eu tô adicionando o PR de expandir biometric análisis, né, com todos os campos novos junto com os indexes novos e tô continuando as tarefas. Beleza? Esse já tá em pé code review. Esse daqui eu estou fazendo no momento. Na parte de quick wins, eu passei sim, na parte quick eu já passei a parte do refresh result, ou seja, a gente não tá mais considerando o error somente approvs para não ter a questão de desperdício de algum resultado da único ou resultado de do ser por algum race condition, certo?

  
  

### **00:06:45**

  

**Gustavo Akira Uekita:** Isso limita os nossos problemas com race conditions. Resolve, mas já é uma mitigação. Eh, também tô com code review em mais uma mitigação nesses nesses race conditions pra gente não perder requests para Único, né? Que isso custa pra gente, né? Todo request para Único custa um certo dinheiro pra gente, né? É um CA a mais. H, na parte de políticas, a parte política eu já verifiquei que documentoscopia já existe o a política apartada, só que só a política de consignado. Eh, então vou ter que ir lá conversar com o pessoal sobre adicionar política para autoecity, autofim, etc. Porque o ecosignat e a gente ainda não tá não tá abrangendo nesse momento, né? é uma política de documentoscopia digital que seria diferente da que a gente planejou para agora. Ã, de biometria também já existe, mas também é só préconsignado, mas esse a gente já tá abrangendo, então já vai dar para testar com ela. E na parte de políticas para Único app, nenhuma das duas aparentemente estão prontas, né? A gente tinha a ideia que a de recuperação de conta já estava pronta, mas eu acabei de confirmar hoje de manhã lá no lá com time de fraude, que na verdade não estão prontos, eles vão abrir o chamado para motores hoje.

  
  

### **00:08:18**

  

**Gustavo Akira Uekita:** Aí quando tiver pronto eles vão informar pra gente. Beleza? A minha parte é isso.

**Luiz Morais:** Pronto. Pois dele, só comentar um pouco o Iness. Eh, sei que tá dando trabalho, a gente gasta um tempo aí, mas realmente só virar não dá, né? Porque a gente viu esses erros eh que não dá pra gente prever, não dá pra gente prever.

**Gustavo Akira Uekita:** Yeah.

**Luiz Morais:** T Tem tem a diferença de contratos. Só virar também é tecnicamente inviável porque o contrato novo ele pede token, ele pede algumas coisas a mais. Poderia a gente até até cogitou só virar pelo mas funciona assim por causa do da experiência de contrato. E sobre o quem faz, se é a gente nesso, se é eles, eu seria bom se eles pudessem ajudar pelo menos com teste mais, né? se pudesse conversar com eles para a gente mandar colocar em stage, eles testar, porque, por exemplo, o fluxo do benetformes é muita coisa que tem que fazer, tem que habilitar o P no datapev, tem que eh mandar outros posts lá para poder fazer algumas configurações, depois gerar proposta, é muita coisa manual, então se eles pudessem nos ajudar com testes, ajudaria bastante.

  
  

### **00:09:52**

  

**Luiz Morais:** Mas eu acho que eles fazerem sozinho também seria complicado, porque tem coisas que a gente só resolve com PR interno. Essa questão de repetir o o repetir o putter, eh, responsividade muda muito na forma como o nosso NF ele se comporta no modo widget, que é interno dentro de outro, para o modo application, que é ele lá no lead form. Eh, boa. Éc falou sobre testar juntos aí. Seria uma boa, seria interessante também se princialmente nos próximos o pessoal da squad mesmo pudesse testar, porque a gente teria uma carga menor de de preparação de ambiente e tudo, entendeu? O custo também de preparar o ambiente, de criar eh eh massa de dados, que ele já tá, é um curso que leva horas e horas. E aí eu faço eu falo eles testar mais com a massa de dados que ele tem, com o ambiente que ele já tem estão rodando, entendeu? pudesse trocar ideia com eles seguir, conseguiria falar nos próximos aí. Aí a gente já bolar e já articular dessa forma. Acho que seria mais rápido.

**Gustavo Akira Uekita:** Faz sentido. é que muit das vezes quando a gente faz um spike, né, eh, a ideia era pra gente já também organizar com os outros times necessários pra gente ter o tempo deles para fazer esses testes.

  
  

### **00:11:29**

  

**Gustavo Akira Uekita:** Por exemplo, eu já deixei um tempo ser, a gente poderia ter falado com o pessoal de alto na questão de top, eh, a parte de benefícios também, mas tecnicamente isso foram coisas que a gente foi pegando no meio do caminho, certo? É bom a gente ir conversando com eles durante o spike para já combinar esses esses capacites, né, se como assim dizer.

**Henrique Luiz Sousa:** É só um detalhe que normalmente quando a gente faz o inersce é porque eles já não têm capacity Bo.

**Gustavo Akira Uekita:** Sim. M.

**Henrique Luiz Sousa:** apoiada. Então, winerce é exatamente pra gente entregar algo que eles precisam, mas não tem como parar alguém para para codificar e testar também. Vale, claro, a gente alinhar e tentar sempre essa negociação, mas em geral o Enercarse já é para resolver esse problema. Yeah.

**Gustavo Akira Uekita:** Certo. na na parte de impactos, tá, pessoal? Só só porque o Henrique chegou, é o impacto lá de não estar pronto à políticas de recuperação de contenente top faz com que a gente não consiga subir a único no momento. Então a gente vai ter que esperar as modificações de motores para aí sim a gente poder fazer a subida da única em produção.

  
  

### **00:12:46**

  

**Henrique Luiz Sousa:** Recuperação de conta também não.

**Gustavo Akira Uekita:** Não, eu confirmei hoje de manhã com a ADL.

**Henrique Luiz Sousa:** Hum.

**Gustavo Akira Uekita:** Eu fiz o teste lá,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** coloquei na trada,

**Henrique Luiz Sousa:** Uhum. Beleza.

**Gustavo Akira Uekita:** mas do nossa parte de app tá tudo certinho, já funciona, já testei em produção, a único já aceitou, mas realmente na parte de política ainda não tá preparado para aceitar esses novos campos da UNICO.

**Henrique Luiz Sousa:** Beleza. S.

**Luiz Morais:** Да.

**Guilherme Malinski:** Eu tenho só uma dúvida, ô Luiz. Daquele da criação das telas ali que você tá tocando, é aquele inercer sem benefícios ainda, né?

**Luiz Morais:** Isso. Benéfic. O a nova esteira já tá rodando faz dias. Já tem até uma trad,

**Guilherme Malinski:** Tá,

**Luiz Morais:** uma trad no canaltec

**Guilherme Malinski:** tá em 100%. As telas passando pela certa e a validação pela cerosa. É isso, né?

**Luiz Morais:** já tá em 100% faz quase duas semanas já e tá

**Guilherme Malinski:** Aí a gente não tá desligando mais, né?

  
  

### **00:13:53**

  

**Guilherme Malinski:** A gente tá deixando em 100%, tá deixando os lads passar. Não, não estamos testando mais nada, né?

**Luiz Morais:** isso.

**Guilherme Malinski:** Tá.

**Luiz Morais:** Inclusive tá com 20% a mais a média assim 20% a mais de conversão do que o SEASA.

**Guilherme Malinski:** Ah, legal,

**Luiz Morais:** Óbvio que tem um volume diferente,

**Guilherme Malinski:** legal.

**Luiz Morais:** né? Volume diferente, mas ele realmente parece ser melhor porque ele é mais rápido, mais leve. Tem algumas algumas coisas a tratar, mas a gente tá até somando um backlogzinho, mas resta coisa pequena agora, tipo tela para abaixo

**Guilherme Malinski:** Travou. Voltou.

**Luiz Morais:** ele.

**Guilherme Malinski:** Voltou. Travado. Voltou agora.

**Luiz Morais:** Às vezes quando a pessoa dá muito scroll, ele a câmera mesmo fica torta assim, pessoal. dois livos que a gente pegou, coisa pouca. O maior a gente já tratou, a gente já pegou algumas melhorias, a observabilidade dele ainda é muito boa. É tanto que o Lucas já trouxe os tickets também, coisas que Lucierada não consegue ver.

**Guilherme Malinski:** Так.

**Luiz Morais:** Até falando aquela questão do Lucas, nós já tratamos dois dos três tics que ele trouxe com o PE, que foi, por exemplo, que alguém tava abria para substituir a câmera, apertava sem querer, fechasse lá, ele voltava tudo.

  
  

### **00:14:59**

  

**Luiz Morais:** Yeah. fluxo de novo. É, inclusive é um dos problemas que tá tratando em benéfice também. Ele emiti lá e aí o benéf tá é o caf close erro, alguma coisa assim. É benfit lá para trás, ele tem que voltar tudo do começo. Eh, não sei por benfis ainda tá esse comportamento. Agora vai ficar isso daí. Ele ele transforma. Isso é uma action, ele tá considerando um erro, né? Essas coisas mais graves a gente já tratou a maioria. tá tratando em benéfes agora aqui. E fora isso só resta coisas que afetam muito poucos leaders. Mesmo assim não é impeditivo e no geral ele tá mais fluido do que o Seraz. Ele tá com observade melhor no run a gente consegue ir lá e ver todas as actions do usuário. Cada ação abriu, fechou, escolheu coisa rápida, coisa bem. E aí por isso, provavelmente a gente vai ter mais reportes, mais coisas do que o Seraza, mas ele já tá performando melhor com esse volume, né? Espero

**Guilherme Malinski:** Top. Eu vou deixar detalhado aqui no no ro que a gente tá tocando esse inercer sem benefício também, tá?

  
  

### **00:16:03**

  

**Guilherme Malinski:** Só para separar que são duas entregas separadas aqui desse das telas da certo. Stop.

**Luiz Morais:** terminar hoje aqui se tiver mais impedimento para Henrique chegou por último.

**Guilherme Malinski:** Beleza.

**Luiz Morais:** Tá bloqueado o botão aqui que eu tava seguindo. Tô apertando ele não avança, mas eu já falei, já pinguei no pessoal lá. Sei se alguma coisa que subiu em stage. E a meta é é resolver esses quatro e testar esses quatro problemas que tem em benéf de for deixar ele uns dias em stage outra coisa enquanto isso.

**Guilherme Malinski:** Beleza. Aí das coisas que estão pendentes da gente puxar, só para eu ver se é isso mesmo, é a separa separar a orquestração por domínio lá de biometria e documentoscopia, que ainda tá em backlog e a criação de documentoscopia e biometria lá no backoffice, né?

**Luiz Morais:** Isso, isso,

**Guilherme Malinski:** Beleza?

**Luiz Morais:** essa primeira que você falou, a gente tá incluindo tudo no orquestrador aí. Eh, e eu já vou puxar assim terminar esse teste aqui na

**Guilherme Malinski:** Beleza,

**Luiz Morais:** eago vai puxar o outro.

**Guilherme Malinski:** top.

**Henrique Luiz Sousa:** Ô,

**Guilherme Malinski:** Eh,

  
  

### **00:17:08**

  

**Henrique Luiz Sousa:** ô, Gui,

**Guilherme Malinski:** oi. Pode falar,

**Henrique Luiz Sousa:** eh,

**Luiz Morais:** Yeah.

**Guilherme Malinski:** pode falar,

**Henrique Luiz Sousa:** eu acabei movimentando aqui a nossa retrospectiva pro horário do refinamento, mas eu queria ver com você, você tem tem algum ponto, alguma coisa que você queria aproveitar para trazer para refinar que aí Aí a gente reajusta aqui, eu jogo para amanhã a retrospectiva, qualquer coisa.

**Guilherme Malinski:** não, não tem nada não. Acho que eu já tinha passado lá, tem essas duas pendentes ali. Eu tô fazendo um discovery da Bom transacional lá, caso dê tempo de puxar ainda nesse quarter. Eu já chamei o Lúria na semana antes de eu internar,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** já tinha desenhado com ele o fluxo, então acho que não, não tem nada. A galera tem coisa para fazer aqui, então tá tá tranquilo. Dá pra gente fazer a retro hoje e aí a gente pode remarcar o refim para outro dia,

**Henrique Luiz Sousa:** Ah, beleza,

**Guilherme Malinski:** não tem problema.

**Henrique Luiz Sousa:** beleza? Beleza.

**Guilherme Malinski:** Pô, eu tenho eh p\*\*\*, eu não lembro o que eu Ah, lembrei.

  
  

### **00:17:59**

  

**Guilherme Malinski:** Eh, o OCR, galera, ele tinha um blocker lá que parece que ele não tava contratado aqui no nosso produto, né? Até mandei lá na trad lá com a Bruna, mas parece que deu tudo certo aqui, tá? Ela me mandou uma mensagem na quinta da semana passada e parece que já vai tá pronto até essa segunda que era o feriado, pra gente poder utilizar o OCR, tá? Então não vai ter blocker ali pra gente poder testar também, utilizar o OCR. O que eu vou pedir para ela é a criação do do driver para poder criar as regras a partir do OCR lá no crio, né? Então, p\*\*\*, se eu conseguir extrair os dados do documento, eu vi que ele não é um documento de renda e eu tô pedindo uma renda, já posso fazer um refluxo. Ah, se eu vê que o documento tem senha, pô, tu não conseguir extrair nada, já dá para fazer um refluxo também. Então já vou chamar ela aqui para ela construir essas regras lá que eu já tinha falado antes. E aí acho que não trava essa entrega lá, que é o que o Thigo tá tocando. Eu olhei aqui no board, parece que ele tem tá desenvolvendo bastante coisa aqui ainda. Mas é isso, só para avisá-los aí. Belê, só tudo isso, então. Boa. Fechou, galera. Boa semana. Então, tamo junto aí com vocês me chamem. Tô pegando aqui as coisas que eu deixei aí.

**Henrique Luiz Sousa:** Valeu, pessoal.

**Erika Miwa Takahama:** Valeu,

**Luiz Morais:** Valeu,

**Erika Miwa Takahama:** pessoal.

**Luiz Morais:** pessoal.

**Henrique Luiz Sousa:** Boa semana.

**Guilherme Malinski:** Valeu,

**Gustavo Akira Uekita:** So

**Guilherme Malinski:** Valeu.

  
  

### **A transcrição foi encerrada após 00:19:26**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
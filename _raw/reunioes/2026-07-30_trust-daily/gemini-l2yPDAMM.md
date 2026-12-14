# **ð Observações**  

 jul. 30, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MzBUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?usp=drive_web&tab=t.ua09zfvjqpva) 

  
  

### **Resumo**

Relatório abrange atualizações de tarefas, padronização de ferramentas e gestão estratégica de custos com infraestrutura.  
  
**Atualizações de desenvolvimento técnico**  
Finalizadas confirmações de renda e segmentação de documentos com atualização do kit de desenvolvimento de software. Nova política exige que painéis do Mixpanel sejam criados apenas no ambiente do time.  
  
**Monitoramento de filas e padrões**  
Filas de mensagens ultrapassaram limites críticos de visibilidade. A equipe padronizará clientes utilizando o Web Client via Microsoft Toolkit para aumentar a resiliência do sistema.  
  
**Otimização de performance e custos**  
O sistema sustenta 2 milhões de requisições semanais, com planos para futuras otimizações de escala. A vigilância sobre custos de nuvem foca em reavaliar tecnologias de persistência.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Finalizar dashboard: Adicionar contexto de Consumer Journey ao dashboard em desenvolvimento.
  - \[Gustavo Akira Uekita\] Analisar custos de infraestrutura: Comparar custos entre armazenamento em Cache e MongoDB para otimização de gastos.
  - \[Gustavo Akira Uekita\] Mapear performance de Document: Criar baseline de performance para o serviço de Document.
  - \[Gustavo Akira Uekita\] Notificar time de componentes: Informar o time de componentes sobre as métricas de latência e filas SQS para melhorias na resiliência.
  - \[Luiz Morais\] Revisar código: Analisar o código da segmentação de política e a atualização do SDK entregues pelo Gustavo.
  - \[O grupo\] Definir padronização Mixpanel: Realizar uma discussão para definir os acordos de criação de dashboards no Mixpanel evitando passivos futuros.

  
  

### **Detalhes**

  - **Thiago Lobo da Silva - Atualizações de Atividades**: Thiago finalizou a confirmação de valores de renda no seletor, bem como a persistência da renda, com os ajustes já em produção. A pessoa participante está focada na tarefa do dashboard, complementando o contexto da Jornada do Consumidor, e iniciará um Spike de OCR, sem impedimentos no momento ([00:00:56](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.u49yr0x2k3wj)).
  - **Gustavo Akira Uekita - Entregas Técnicas**: Gustavo concluiu a segmentação por política de BRFOI, separando a documentoscopia de identidade da Verify AI dentro do SD IDF, visando reduzir erros e permitir a criação da política de Verify Doc ([00:02:08](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.eimr3mygburq)). Além disso, atualizou o SDK SD IDF para a versão 2.0.13 e submeteu para revisão de código a adição de tags e AC para melhorar a observabilidade do SDK ([00:03:13](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.np1e29pt8zy1)).
  - **Estratégia de Dashboard no Mixpanel**: Foi discutida a necessidade de definir um padrão para a criação de dashboards no Mixpanel, evitando o uso contínuo de dashboards pessoais que gerariam um passivo de migração futuro ([00:04:22](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.k5icwkx73x0y)). A decisão é que novas criações devem ser direcionadas para o ambiente do time, e Gustavo está aguardando a revisão de Eduardo Costa em uma solicitação relacionada à experiência ([00:05:25](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.bjdv1zwpaw1t)).
  - **Luiz Morais - Atualizações e Materiais para Componentes**: Luiz realizou a troca da tarefa do dashboard com Thiago e moveu o card referente ao cálculo de renda mínima para o status de concluído. Luiz também está dedicando tempo para preparar um material estruturado contendo referências de arquitetura para apoiar o time de componentes ([00:06:34](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.uk0ohmlrpj7o)).
  - **Monitoramento de Filas e Saúde do Sistema**: Gustavo apresentou um painel de monitoramento que rastreia a idade das mensagens nas filas SQS. Foi destacado que, embora o tempo de visibilidade padrão seja de 15 minutos, observou-se uma fila com mensagens atingindo 21 minutos, o que é classificado como crítico e requer atenção ([00:08:02](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.xuxj6t7l8ibn)).
  - **Padronização de Clientes e Resiliência**: O time discutiu a importância da resiliência na aplicação e a necessidade de padronizar os clientes, substituindo padrões antigos, como o Fuel, pelo Web Client via Microsoft Toolkit, que é o padrão atual recomendado ([00:11:08](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.26rkkrpbjtib)).
  - **Métricas de Performance e Throughput**: O sistema processa um throughput médio de 2 milhões de requisições por semana ([00:15:33](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.dvru994bx5ga)). Gustavo pontuou que, embora o volume atual seja manejável, é necessário planejar futuras otimizações, como a adoção de threads virtuais para evitar gargalos de escalabilidade ([00:14:10](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.at9rlku1cw4n)).
  - **Visão de Performance e Observabilidade**: O time concordou sobre a utilidade de manter dashboards de performance geral para monitorar o impacto de novas funcionalidades e identificar gargalos de fornecedores em comparação com o histórico, permitindo uma postura mais proativa diante de possíveis falhas ([00:16:52](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.iz48xs1jvqj2)).
  - **Gestão de Custos e Infraestrutura**: Foi debatida a necessidade de vigilância constante sobre os custos de infraestrutura via AWS e Datadog para evitar gastos desnecessários ([00:18:49](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.7auakbv8bt9y)). Gustavo mencionou o custo do Elasticache (4,60) como ponto de atenção, e o grupo discutiu a possibilidade de reavaliar opções de persistência mais econômicas, como o DynamoDB, no futuro ([00:21:14](https://docs.google.com/document/d/1hyJ6ShTVO8YmF_mEm7GvkJIGNcobnpsr2Mul2yPDAMM/edit?ouid=108913238464406425154#heading=h.izmenveb6v0d)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=H3c9W6sTB81GcO6pGax7DxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 30, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:03**

  

**Gustavo Akira Uekita:** Pá, quanto tempo, pessoal? Quanto tempo?

**Thiago Lobo da Silva:** E aí, galera?

**Luiz Morais:** Bora para ele. Thagão, tô deixando a barba aqui você também aí. Uma barba,

**Thiago Lobo da Silva:** Cara, tô tô tomando oxidio, cara. Então tá crescendo mais que mais que o normal

**Luiz Morais:** tá crescendo, ó.

**Gustavo Akira Uekita:** Tá

**Luiz Morais:** Oxido. É top, ó. Mas assim,

**Gustavo Akira Uekita:** crescendo.

**Luiz Morais:** ó. Ó,

**Thiago Lobo da Silva:** ainda.

**Luiz Morais:** esse esse cantinho aqui vai ficar bem retinho aí. Aqui o gavonha tá ficando massa, bicho.

**Thiago Lobo da Silva:** Completar completar um mês agora são três meses aí. Vamos ver como vai

**Gustavo Akira Uekita:** Fora

**Luiz Morais:** Minxid é poderoso,

**Thiago Lobo da Silva:** ser.

**Luiz Morais:** velho. Eu tô usando de novo aqui para preencher uns cantos ralos aqui e eu um mês eu já tô sentindo que ele tá melhorando aqui também. Eu tô usando aqui porque é

**Thiago Lobo da Silva:** É o negócio,

**Luiz Morais:** top.

**Thiago Lobo da Silva:** o negócio tá bom. E aí,

  
  

### **00:00:56**

  

**Luiz Morais:** Bora lá.

**Thiago Lobo da Silva:** pessoal, bora lá. Bom, ontem eu finalizei, né, a confirmação de valores de renda no seletor e também a persistência da renda lá no pelo que o analis informa, né? Eh, verifiquei tudo certo. Valeu pelos comentários lá ontem, Luiz. O me ajudou bastante. Eh, a gente subiu lá, tá tudo certo. Ã, e aí, como fiquei livre ontem, peguei a outra tarefa ali do dashboard, né? Vou completar o que o o Luiz fez, já tá bem meio completinho, mas vou finalizar ele até um pouco mais de contexto ali do Consumer Journey, né? E é isso, sem impedimentos. Tô pegando o contexto todo que o Luiz deixou ali no card. E aí depois disso tô tendo que tocar o spike ali da o CR da seta, se não me engano, é

**Luiz Morais:** Boa. Eu vi lá o card de confirmação,

**Thiago Lobo da Silva:** isso.

**Luiz Morais:** ficou bem legal. Parabéns do livro foi um contexto transversal que tinha aquelas questões e peçam de lapó bem complicado. Você tourou o os bloqueios e foi bem rápido.

  
  

### **00:02:08**

  

**Thiago Lobo da Silva:** Valeu pessoal pela

**Luiz Morais:** Eu tava até olhando assim, poxa,

**Thiago Lobo da Silva:** ajuda.

**Luiz Morais:** isso aqui preciso Thago quando você já tinha resolvido. Foi massa. Aí ficou bem legal.

**Thiago Lobo da Silva:** Então, valeu pessoal,

**Gustavo Akira Uekita:** Tem parabéns.

**Thiago Lobo da Silva:** valeu pelo apoio nos pés aí também os

**Luiz Morais:** Parabéns,

**Thiago Lobo da Silva:** comentários.

**Luiz Morais:** Akira. Toda vez que eu falo essa aqui coisa, eu lembro de um filme que fala Aquilas. Desculpa, desculpa.

**Gustavo Akira Uekita:** Justo. Ã, coloca recentemente atualizados que eu não lembro que exatamente eu entreguei ontem. Tô meio a gente se perde meio no tempo. Ã,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** ontem eu entreguei a parte de fazer segmentação por política de BRFOI, que é a questão de a gente dividir entre o que é documentoscopia de identidade e o que é verify AI dentro de 10, tá? Isso já foi feito e já foi aprovado por e já tá em produção, isso vai diminuir os erros em política de de documentoscopia e vai também permitir a gente criar a política de verify doc, tá bom?

  
  

### **00:03:13**

  

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** até deixar aqui para eu dar uma olhada no no código pegar contexto.

**Gustavo Akira Uekita:** não é muita coisa, mas se é bom saber. Ah, eu também atualizei o SDF, o SDK IDF paraa versão mais atualizada de Transpers. Então, a nossa baseline de versão está com a de baseline de versão de trash apps, que é a 2.0.13. A gente passou da 2.0.8 para 2.0.13 em documentoscopia, em biometria já tá, mas aí eu já vou de aí a gente já deixa essa parte pro time de components no futuro, tá? Essa é uma tarefa, essa atualização constante de SDC é a do escopo de components. Claro, a gente pode dar uma mãozinha quando a gente perceber que tá bem difícil para eles, mas não é uma tarefa exatamente nossa, tá bom? E por fim, eu deixei para code review o adicionar tags e AC para fommentar observibilidade lá do SD e DFSDK. Eu marquei vocês lá no code e core component code review, dei uma olhada, eu mandei pro spec para vocês ontem, eu segui mais ou menos o que eu mandei no spec, tá?

  
  

### **00:04:22**

  

**Gustavo Akira Uekita:** Para não perder tanto tempo, eu já implementei, não deve ter uma mudança muito brusca de de comenta no geral é isso. Com isso a gente vai poder finalmente ter uma visibilidade maior do que acontece no frontend.

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** E ah,

**Luiz Morais:** Chegou abrir um card para dashboard também.

**Gustavo Akira Uekita:** esse esse nesse caso eu vou adicionar isso posteriormente. Eu que tô esperando primeiro a gente passar isso para eu para eu destrinchar realmente o que que a gente vai fazer nos dashboards, tá bom? Isso também é uma parte que eu ia falar com vocês que o mix panel,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** eu não sei se a gente faz um dash norcio no no mixpanel. Por enquanto eu tô usando o meu pesso, o meu pessoal entre aspas,

**Luiz Morais:** Achei interessante a gente fazer uma discussão,

**Gustavo Akira Uekita:** né?

**Luiz Morais:** cara, para naqueles acordos,

**Gustavo Akira Uekita:** Certo.

**Luiz Morais:** um acordo do time já, pra gente definir isso daí, para não ficar criando e depois ter um passivo para migrar pro mix

**Gustavo Akira Uekita:** Ah, sim. É, é o a o passivo principal,

**Luiz Morais:** panel.

**Gustavo Akira Uekita:** na verdade, é migrar para um dashboard do time no Mixpan.

  
  

### **00:05:25**

  

**Gustavo Akira Uekita:** Porque o que que eu tô fazendo? Eu tô fazendo um dash um dashboard no meu dashboard pessoal, entre aspas, né? Todo mundo tem o dashboard pessoal da empresa dentro do mixpanel. Mas aí criar um específico para cada fluxo, etc. A gente pode decidir como

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** time

**Luiz Morais:** Eu acho que já vale as coisas novas a gente já ir criando mixpel que a gente vê que vai migrar para lá, entendendo?

**Gustavo Akira Uekita:** o lembrando que todo o usal vai mandar pro mixpel, tá pessoal? E da parte D experience, eu tô esperando o Eduardo Costa dar uma olhada no pé.

**Thiago Lobo da Silva:** Sì.

**Gustavo Akira Uekita:** Só tecnológico ou leadership podem aprovar também. Não quero tirar tempo do time para fazer isso.

**Luiz Morais:** О.

**Gustavo Akira Uekita:** Se quiser dar uma olhada, tá em draft. Eu tô eu tô esperando o Eduardo Costa dar uma olhada, mas no geral é isso, tá, pessoal? Eu vou pegar eh próximas tarefas a partir do momento que eu zerar essa parte de obstabilidade.

**Luiz Morais:** Boa. Eh, eu fiz a troca com o Thiago, né?

  
  

### **00:06:34**

  

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** I o o do dashboard para ele para puxar do Spike, mandei para Don aquele card que tava em blocked aqui da da criação do cálculo de renda mínima para ficar em block aqui ficou ficou mais limpinho assim. Mandei para Don criei outro card aqui para acompanhar a inclusão dos campos na política. Eh, estou no Spike, não avancei muito nele ontem. Eu tirei um tempo também para para preparar os materialzinho legal para pessoal de componentes. Devido essa minha parte ser uma parte que eu deveria introduzir mais questão da arquitetura, todas as diferenças, eu vai resolver um tempo mais legal para para esse materialzinho e os links para as referências para

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** ele. Ah, e é isso, até a próxima daily continuar atuando nesse spike aqui e começar a profundar mais dele. Em geral é isso, sem póses também, sem impedimentos.

**Gustavo Akira Uekita:** tenho um pós dele, que é o que eu falei para vocês no lá No na outra reunião a gente tem uma fila específica dentro de Trust para Document Injeestion que tá com um

**Thiago Lobo da Silva:** อ

**Gustavo Akira Uekita:** old message muito alto, tá? Eh, eu até compartilhar a tela aqui que eu tenho um dashboard para isso. Eh, vocês estão vendo minha tela?

  
  

### **00:08:02**

  

**Luiz Morais:** Ainda não. Agora sim.

**Gustavo Akira Uekita:** Vou abrindo das aqui. Fut. Ah, não liguem para essas latências APM aqui, essas coisas aqui. Aqui é momentos em que o Serasa quebrou nossas pernas. Aqui é coisas que eu quero colocar depois para trusth,

**Thiago Lobo da Silva:** У.

**Gustavo Akira Uekita:** tá? que é a gente poder verificar o health da JVM. Depois eu mostro para vocês o resto dessas coisas. Eu tô fazendo algumas alguns truputs aqui. O que eu queria mostrar? Essas são as nossas filas que e a idade da imagem. mensagem mais antiga por filma. Certo. Olha a idade da mensagem mais velha.

**Luiz Morais:** 15

**Gustavo Akira Uekita:** 21 minutos e 32 segundos.

**Luiz Morais:** minutos.

**Gustavo Akira Uekita:** 15 minutos eu já considero que é o visibility time out, tá? Que é o nosso visibility time out padrão. 5 minutos eu já fico meio alerta porque já é não é muito recomendável. Certo? De 5 a 15 minutos tá margem de erro de não recomendável, mas ainda degradado, mas não, mas não é crítico.

  
  

### **00:09:39**

  

**Gustavo Akira Uekita:** Passou de 15 minutos, é crítico. Que que acontece? Esse cara aqui tá em 21 minutos. Lembrando que a média você pegando de provavelmente umas belas horas. Se você for pegar, por exemplo, da hora específica aqui, ó, vamos pegar da dia 8 de julho, julho 8, às 5 da tarde, né? Então vamos pegar das quatro às 5 oit 14 minutos 48 segundos é muita coisa, tá? Mas é só para mostrar que às vezes a gente tá deixando algumas métricas de lado. Não é nenhum ninguém reclamou por enquanto, não é o fim do mundo. Tá vendo aqui,

**Luiz Morais:** Agora isso aí,

**Gustavo Akira Uekita:** ó?

**Luiz Morais:** eh, pessoal de componentes, deveria fazer alguma coisa,

**Gustavo Akira Uekita:** Ah, sim. Por isso que eu vou mandar para eles.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Mas assim, é bom a gente ter noções quando a gente tiver implementando novas filas da

**Luiz Morais:** Não é boa.

**Gustavo Akira Uekita:** SKS,

**Luiz Morais:** Bom o aprendizado, o conhecimento. Aí tem que tomar essa consciência e aí pensar de uma forma mais resiliente,

  
  

### **00:11:08**

  

**Gustavo Akira Uekita:** porque senão Sim,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** porque senão olha a distorção. Você tá vendo as outras

**Luiz Morais:** E e cara,

**Gustavo Akira Uekita:** filas?

**Luiz Morais:** acho que a partir de agora a gente vai começar, precisa começar a pensar mais em resiliência, porque está aumentando a quantidade de de o overload aí dos nossos recursos. É muita coisa, cara, que a gente já tem.

**Gustavo Akira Uekita:** É umas coisas bem grande, por isso que a gente precisa verificar tanto a parte de latência dos nossos fornecedores, eh, padronização dos nossos dos dos nossos clientes, por exemplo, que é os nossos clientes não estão padronizad Tem coisa em fuisa em openine, tem coisa que tá no padrão certo que é o único e os únicos dois

**Luiz Morais:** Agora você vai tá procurando Yeah. É briga mexendo tantas coisas.

**Gustavo Akira Uekita:** A a gente só tem duas, só tem dois parâmetros,

**Luiz Morais:** Mexer muito aí dusão.

**Gustavo Akira Uekita:** só a a gente só tem dois client que tá no padrão

**Luiz Morais:** Não tô brincando. Tem que mudar para Microsoft do kit,

**Gustavo Akira Uekita:** certo.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eh, e na verdade o Microsoft Kit usa o web client,

  
  

### **00:12:10**

  

**Luiz Morais:** Fu.

**Gustavo Akira Uekita:** que é o novo padrão, é o padrão correto. O Fuel, ele é um padrão de trust antigo que o Eduardo Costa já falou que não é para usar.

**Luiz Morais:** É, os novos a gente já deve ir já matar o fuel.

**Gustavo Akira Uekita:** A gente se tenta usar web client como a gente usou no na UNICO, como a gente usou na CAF. Esse é o novo padrão.

**Luiz Morais:** Mas me recorde que quem criou esse lá no será no CAP client foi tu já usou o web client através do Microsoft ou foi em line Microsoft Kit,

**Gustavo Akira Uekita:** Isso, isso é Microsoft to kit,

**Luiz Morais:** né? Boa,

**Gustavo Akira Uekita:** tudo do toit.

**Luiz Morais:** boa,

**Gustavo Akira Uekita:** Tanto que o to

**Luiz Morais:** bom. Tô, o padrão é esse aí pra gente não ficar com débito,

**Gustavo Akira Uekita:** kit,

**Luiz Morais:** não, não, não ir aumentando esse

**Gustavo Akira Uekita:** isso porque a gente já tem esse débito,

**Luiz Morais:** débito.

**Gustavo Akira Uekita:** mas a ideia é não criar mais débitos.

**Luiz Morais:** Daqui a pouco Claudinho faz você aí rápido sua troca,

**Gustavo Akira Uekita:** Ó,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** eu também tô calculando requisições por segundo, error rate.

  
  

### **00:13:10**

  

**Gustavo Akira Uekita:** As requisições por segundo tá baixa, tá, pessoal? Sendo bem sincero, ainda é um número bem baixo pra gente considerar, mas também a gente tem que considerar também que é uma janela pequena de tempo que eu tô pegando aqui, por exemplo, pegar no M. É, é bem pequeno. É por causa que a gente tem horários de pico também que aumentam muito e tem horários que são muito diminutos a a sequest. Por exemplo, se você pegar de madrugada, eh, a gente tem request nenhuma quase. A gente tem tipo três requests a cada duas horas.

**Luiz Morais:** Publicado.

**Gustavo Akira Uekita:** Não é um fluxo muito não.

**Luiz Morais:** Tá publicado essa daí. Eu tô pesquisando aqui. Não tá aparecendo a luz.

**Gustavo Akira Uekita:** Tá publicado sim. Tá, tá aqui,

**Luiz Morais:** Per.

**Gustavo Akira Uekita:** ó. Trust performance True Putut. Te mand o link aqui.

**Luiz Morais:** Achei pelo lá embaixo tem muita coisa sobre achei

**Gustavo Akira Uekita:** Vou mandar aqui.

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** Eu mandei lá no nosso no nosso chat também, se vocês quiserem dar uma olhada.

  
  

### **00:14:10**

  

**Luiz Morais:** Tá massa, tá massa aqui. Parabéns. Muito legal. Tá uma boa visibilidade.

**Gustavo Akira Uekita:** E esse aqui é e a principal, o meu principal medo, pessoal, é os nossos gargalos em SQS. os nossos gargalos em fornecedor e e os nossos gargalos propriamente de trad, tá? Futuramente, tá? Esse daqui é o menor dos problemas agora, mas o que que acontece? A gente não tá usando virtual trad, tá? A gente tá usando por enquanto antigo método tronquete viabes. Isso uma o que que acontece? Toda, toda requisição ela ocupa uma trad inteira, certo? Como o nosso número de requisições por segundo atual é bem baixo, não é um problema, mas futuramente isso pode se tornar um problema e a gente pode usar virtual trad isso e a gente também pode tentar padronizar o método de assim que é assim que que a gente usa, mas aí detalhes, beleza?

**Luiz Morais:** Beleza, se procurar dar umas boas melhorias agora.

**Gustavo Akira Uekita:** Ah, sim, com certeza.

**Luiz Morais:** Acho que vale dar o toque pro pessoal de componentes também fazer essas melhorias de performance aí.

  
  

### **00:15:33**

  

**Luiz Morais:** Não sei como é que tá o backlog. Eles eles devem ficar muito eh muito com suporte mesmo, né?

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** Gastar muito tempo com suporte.

**Gustavo Akira Uekita:** Na verdade nem

**Luiz Morais:** Quase que eu falava Quase que eu falava correndo atrás do rabo,

**Gustavo Akira Uekita:** ass

**Luiz Morais:** mas isso é uma palavra muito coloquial. Esquece. Não vou falar isso.

**Gustavo Akira Uekita:** nossa, mas lembrando, gente, a gente tem 2 milhões de requisições por semana praticamente, tá? O nosso Truput atual é 2 milhões de requisições por semana, basicamente numa média 2.830.000, 2.Hõ700 aí depende muito da semana. Eh, maioria deles é positivo, ou seja, a gente tem muito 200, pouco 400 e quase nenhum 500. Então, no geral, o nosso o nosso sistema é muito residente. Mas lembrando também o trueput é baixo se fomos pensar, tá? A gente tem que analisar isso futuramente com quando tiver maiores entradas, etc. Quando a gente for adicionando novas BU, eh, sempre pensar no que a gente já tem troot, quanto vai aumentar, fazer um cálculo de botex básico e é

  
  

### **00:16:52**

  

**Luiz Morais:** Aí tá,

**Gustavo Akira Uekita:** isso.

**Luiz Morais:** tá. Aí tá. a infra geral, né? Então, por exemplo, erro rate,

**Gustavo Akira Uekita:** Isso tá é é geral por

**Luiz Morais:** erro rate não tá filtrando, né? É geral, geral, por exemplo,

**Gustavo Akira Uekita:** trusth,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** ou seja, é geral do serviço de trust, ou seja,

**Luiz Morais:** Eu ano depois se a gente tivesse um erro rate pro provider,

**Gustavo Akira Uekita:** zero é

**Luiz Morais:** pro serviço já tá bem massa aí, tá? Não, para não parecer que eu tô fazendo crítica.

**Gustavo Akira Uekita:** provim

**Luiz Morais:** Tá muito ótimo. Tô falando assim com depois a gente, esse painel aí tá tópico para essa visão assim mais panorâmica.

**Gustavo Akira Uekita:** a a ideia minha é aqui e a gente ter a versão do True Putut da nossa aplicação para questões

**Luiz Morais:** performance geral.

**Gustavo Akira Uekita:** de performance. É que eu queria uma performance geral porque assim de fornecedor até que tenha lá o recurso do

**Luiz Morais:** Perfeito.

**Gustavo Akira Uekita:** TACAF, recurso do Serasa a gente tem o P95, P99 isso já para mim era tá até que OK.

  
  

### **00:17:45**

  

**Gustavo Akira Uekita:** Eu quero aqui, eu quero saber de trust em relação aos nossos consumidores e aos nossos clientes.

**Luiz Morais:** E isso aí vai servir muito pra gente monitorar a o impacto na performance que novas features, né, gente de comparar o a performance histórica com a qualquer variação na curva após lançarmos

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** uma fit nova.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** É bom, muito

**Gustavo Akira Uekita:** A a ideia,

**Luiz Morais:** bom.

**Gustavo Akira Uekita:** a minha ideia por enquanto é deixar cada vez mais fácil pra gente verificar coisas que a gente mantém. Ou seja, aqui eu fiz o performance triput de trust. Eu vou fazer vou também de document paraa gente ter uma baseline de performance que a gente existe já.

**Luiz Morais:** também ajuda a gente entender o o a pressão eh por período, né? Início do mês,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** final do mês, onde é que mais presta? Não,

**Gustavo Akira Uekita:** para a gente também entendeu total.

**Luiz Morais:** quais são os meses que tem essa aí? Tá baseado em métricas, né? Em logos, né?

**Gustavo Akira Uekita:** Isso é métricas.

**Luiz Morais:** Então tem uma uma validade, acho que tem algumas métricas que passa de um de um ano, né?

  
  

### **00:18:49**

  

**Luiz Morais:** Faço alguma consulta aí, tem coisas que a gente consegue achar até mais de um ano.

**Gustavo Akira Uekita:** Tem tem coisa que a gente acha tipo 2 anos, um ano e

**Luiz Morais:** É bom pra gente saber se dezembro o pessoal realmente dá uma pressão aqui.

**Gustavo Akira Uekita:** meio.

**Luiz Morais:** A gente vai ter que a curva tá apontando que dezembro a infra não vai aguentar e a gente vai ter que fazer alguma coisa.

**Gustavo Akira Uekita:** Sim, mas isso, essa é a ideia principal, tá gente? A gente se prevenir e também ser proativo em melhorias. e na nossa resiliência da aplicação. Eu não quero esperar dar um problema de memória em produção, igual a gente teve o problema de memória em

**Luiz Morais:** Isso,

**Gustavo Akira Uekita:** stage,

**Luiz Morais:** a resiliência e também a gente eh observar também a questão do custo, que se a pressão está muito alta,

**Gustavo Akira Uekita:** o custo

**Luiz Morais:** é significa que ele tá consumindo muito recurso, tanto o custo já tá um pouco alto agora,

**Gustavo Akira Uekita:** também.

**Luiz Morais:** mas indica que eh quando aumentar qualquer truput, ele vai ter um custo muito maior, além de problemas. Bom, bem, a primeira medida quando estoura os limites é aumentar a infra. Eh,

  
  

### **00:19:56**

  

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** uma escalabilidade de infra,

**Gustavo Akira Uekita:** é a mais fácil,

**Luiz Morais:** mas é mais cara também.

**Gustavo Akira Uekita:** né? Entre as Sim.

**Luiz Morais:** Então a gente ficar sempre de olho aí, principalmente cada feature nova que a gente subia, cada período que a gente sub uma pressão diferente, ajuda a gente a evitar que ir acumulando um débito aí de má performance para chegar alguns momentos, como eu já peguei no governo, tipo assim, matrícula servidores não tá aguentando, aumenta mais 20% na infra.

**Gustavo Akira Uekita:** Ah, é por exemplo aqui, cara.

**Luiz Morais:** época que era tinha que dobrar a infra na época de matriz era

**Gustavo Akira Uekita:** Ah, se vocês quiserem uma

**Luiz Morais:** porque a gente já pegava um sistemas sistemas suspeitas pressas de 5 anos atrás ou

**Gustavo Akira Uekita:** metim.

**Luiz Morais:** mais aí não tinha muita solução, tinha que ficar subindo a intra. Mas nesse caso aqui é o momento da gente ficar de olho e evitar criar esse débito aí ou aumentar.

**Gustavo Akira Uekita:** Ah, lembrando pessoal, se vocês quiserem ter uma visão de quanto tá os custos aqui dentro da dentro dos serviços, né? Lá aqui embaixo no Datadog a gente vai ter todos os custos de serviço AWS, por exemplo, você quiser WS, o próprio DataDadog também já vai te falar o que que tá custando mais pra gente.

  
  

### **00:21:14**

  

**Gustavo Akira Uekita:** Por exemplo, customric do Data Dog é a principal coisa que custa pra gente aqui no serviço de trust, mas nem e também é um dos maiores maiores custos do DataD.

**Luiz Morais:** Fatura boa,

**Gustavo Akira Uekita:** O a WS em si, ela tem um preço até que alto também,

**Luiz Morais:** hein?

**Gustavo Akira Uekita:** ó. Se você for ver o Elastic Cash, que é o nosso cachê, tá em 4,60. É um pusto até que alto. Agora que eu parei para pensar, nossa, era 460.

**Luiz Morais:** É, cara, esse cash tá alta, tem que ver essa questão de orquestração também. Tem cuidado com tudo que a gente usa cash demais.

**Gustavo Akira Uekita:** Eh, mas assim, o resto dos nossos custos tá menos de dó, tá vendo? Então, sempre que a gente tiver alguma coisas que pode aumentar muito valor,

**Luiz Morais:** chegou a ver se o o custo de cash aí é mais alto do que o custo de persistência em mongolo,

**Gustavo Akira Uekita:** pô, isso é uma boa pergunta. Eu acho

**Luiz Morais:** porque pra gente ver nem tudo a gente precisa colocar em cash.

**Gustavo Akira Uekita:** que

**Luiz Morais:** Às vezes o o ID em potência mesmo pode fazer com cash ou pode fazer com mongo. Tem outro carinha Dynamic DB, ele é até mais

**Gustavo Akira Uekita:** sim,

**Luiz Morais:** barato.

**Gustavo Akira Uekita:** por exemplo, aqui, vamos ver. Depois eu analiso isso certinho.

**Luiz Morais:** É, depois é bom, é vale a gente olhar pra

**Gustavo Akira Uekita:** A gente pode pra gente ter uma noção de custos,

**Luiz Morais:** gente.

**Gustavo Akira Uekita:** né?

**Luiz Morais:** Eu lembro tem um carinha da WS que é melhor para algumas coisas que a gente às vezes joga para cash.

**Gustavo Akira Uekita:** Vai. Mas é isso, pessoal. É bom sempre a gente ter a visibilidade dos custos, a visibilidade do do nosso truput pra gente ter para provisionar e também para fazer previsões de melhorias que serão necessárias. Beleza, pessoal?

**Thiago Lobo da Silva:** Beleza,

**Luiz Morais:** Boa. Valeu. Parabéns pelo melhor aí.

**Gustavo Akira Uekita:** Valeu, pessoal.

**Luiz Morais:** Valeu. Valeu, pessoal. Até mais.

  
  

### **A transcrição foi encerrada após 00:23:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
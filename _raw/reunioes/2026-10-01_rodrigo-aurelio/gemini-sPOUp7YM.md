# **ð Observações**  

 out. 1, 2026

## **Rodrigo / Aurelio**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rodrigo Blaudt Lima Da Silva](mailto:rodrigo.lima@creditas.com)

Anexos [Rodrigo / Aurelio](https://calendar.google.com/calendar/event?eid=MGk4cmVrODBxcDVwNWVncG9lYmNyNmNjYmMgYXVyZWxpby5zYXJhaXZhQGNyZWRpdGFzLmNvbS5icg)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?usp=drive_web&tab=t.l4yy7sy81mgr) 

  
  

### **Resumo**

Rollout do LangFuse e Backstage com relatórios de custos e tags via LiteLLM.  
  
**Rollout da imagem LangFuse**  
Atualização de versões exigiu mapeamento de equipes. Pull request aberto para avisos aos responsáveis.  
  
**Classificação no Backstage**  
Nova catalogação criada para agentes e aplicações. Custos e especificidades separados por anotações.  
  
**Relatório e custos de tags**  
Página de custos publicada com gráficos baseados em tags. Dados cruzados para bloquear requisições sem tags.

  
  

### **Decisões**

## **Alinhada**

  - **Catalogação de agentes no Backstage** Ficou acordado oficializar o mapeamento e a catalogação de aplicações, agentes e subagentes como entidades separadas no Backstage para melhor controle.
  - **Bloqueio de requisições sem tags** Acordou-se adotar o bloqueio de requisições recebidas pelo LightLLM que estejam sem as tags de conformidade após a adoção geral pelas equipes.

  
  

### **Próximas etapas**

  - \[Rodrigo Blaudt Lima Da Silva\] Abrir PR: Abrir o PR da nova imagem do Lang Flow e notificar Aurelio Saraiva sobre a abertura.
  - \[Rodrigo Blaudt Lima Da Silva\] Obrigar Uso: Comunicar aos times do Redec e de vendas que a utilização da biblioteca será obrigatória.
  - \[Aurelio Saraiva\] Mapeamento RIDEC: Conversar com o time do RIDEC sobre a oficialização do mapeamento de agentes no catálogo do Backstage.
  - \[Rodrigo Blaudt Lima Da Silva\] Bloqueio Tags: Investigar a possibilidade de implementar o bloqueio de requisições no Light LLM que não contenham tags obrigatórias.

  
  

### **Detalhes**

  - **Rollout do LangFuse e Mapeamento de Usuários**: Aurelio Saraiva iniciou a discussão sobre a realização do rollout da nova imagem do LangFuse, que sobe duas versões major devido à transição para o SAS. O problema central foi identificar e mapear quais pessoas e equipes precisam da imagem, com a sugestão de abrir um pull request para facilitar o processo. Rodrigo Blaudt Lima Da Silva relatou que a organização realizou reuniões com equipes não técnicas para apoiar a migração, enquanto Aurelio Saraiva enfatizou que a responsabilidade pelas aplicações deve ser atribuída a alguém técnico ([00:03:40](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.8hpa7dm58a5j)). Como consenso, Rodrigo Blaudt Lima Da Silva concordou em abrir o pull request e solicitar avisos aos responsáveis. Adicionalmente, sobre a biblioteca, Rodrigo Blaudt Lima Da Silva conversou com Daniel, comunicou o uso em canal próprio e indicou que, embora poucos repositórios a usem atualmente, os times da Redec e de vendas deverão adotá-la obrigatoriamente ([00:04:41](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.18ym82fatpka)).
  - **Classificação de Agentes no Backstage**: Aurelio Saraiva explicou que, em conjunto com Rafael Lelson, criou uma nova classificação no Backstage para catalogar aplicações e agentes, incluindo subagentes, descrições e ciclo de vida ([00:05:36](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.xunf329p4z2l)). O problema abordado envolve a separação correta de custos e especificidades quando um único repositório abriga múltiplos agentes com funções distintas, como descoberta, refinamento, execução e correção de pull request ([00:06:40](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.3ek3uog1fis5)). Aurelio Saraiva apontou que, embora esses casos utilizem o Bedrock e não chaves de Large Language Model por repositório, é fundamental normalizar o catálogo com anotações que especifiquem o local de execução e o harness utilizado, como OpenHands ou LangGraph ([00:07:53](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.suhqzs764j90)). Rodrigo Blaudt Lima Da Silva comentou sobre a necessidade de adaptar o LangFlow para injetar o nome correto do fluxo correspondente ao agente ([00:09:50](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.34x674xn6od7)).
  - **Manutenção e Visualização do Catálogo de Agentes**: Aurelio Saraiva destacou que o nome do agente ou fluxo deve corresponder estritamente ao nome registrado no catálogo do Backstage para facilitar a geração de relatórios no LiteLLM. O desafio discutido foi que projetos baseados em interfaces como o LangFlow exigem intervenção periódica e mapeamento manual por parte da equipe para manter os agentes atualizados, ao contrário de projetos como LangGraph ou Bedrock, onde o cadastro é embutido diretamente no código ([00:10:41](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.b0shdjowckwd)). Como alinhamento, Aurelio Saraiva propôs a criação de uma página dedicada exclusivamente aos agentes no Backstage para categorizar tipos como agentes de cliente e de desenvolvimento, decidindo excluir da catalogação os agentes locais executados individualmente nas máquinas de cada participante ([00:11:42](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.6tg25wy54fau)).
  - **Relatório de Custos, Tags e Futuro Bloqueio de Requisições Sem Tags**: Rodrigo Blaudt Lima Da Silva apresentou a publicação de uma página de relatório de custos com gráficos baseados em tags, contemplando o LangFlow Lab e tags de Software Development Kit ou cliente recebidas pelo LiteLLM ([00:12:33](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.x7t7ovl83yu3)). Aurelio Saraiva sugeriu aproveitar os dados de cliente para mapear também o harness utilizado nas chamadas ([00:14:38](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.lhnalblqkfku)). Como decisão final, Aurelio Saraiva e Rodrigo Blaudt Lima Da Silva planejam cruzar os dados dos agentes cadastrados no Backstage utilizando a interface de programação de aplicações (API) do Backstage ou Model Context Protocol (MCP) para identificar lacunas, alinhar a adoção com a equipe da Redec, e explorar a possibilidade futura de bloquear requisições enviadas ao LiteLLM que não contenham as tags obrigatórias, evitando assim a necessidade de engenharia reversa ([00:15:35](https://docs.google.com/document/d/1BgFbF6aBXxp-en1KnSAunnc2MsACjq0fYM4sPOUp7YM/edit?ouid=108913238464406425154#heading=h.loxs2nn4z3o)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=jR1IrAEcG9GYVj-MpR45DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 1, 2026

## **Rodrigo / Aurelio - Transcrição**

### **00:03:40**

  

**Rodrigo Blaudt Lima Da Silva:** Oi, Aurélio,

**Aurelio Saraiva:** E aí, Rodrigo,

**Rodrigo Blaudt Lima Da Silva:** tudo bom?

**Aurelio Saraiva:** tudo bom?

**Rodrigo Blaudt Lima Da Silva:** Tudo bem. você.

**Aurelio Saraiva:** Tudo ótimo. Eh, cara, eu queria ver pra gente ver a questão do, né, pra gente fazer o rollout ali, né?

**Rodrigo Blaudt Lima Da Silva:** Tá.

**Aurelio Saraiva:** Eh, eu acho que o que acontece, né, tem que ver, se a gente puder mapear quem que precisa da da imagem, né?

**Rodrigo Blaudt Lima Da Silva:** Ah.

**Aurelio Saraiva:** Quem precisa de imag, né, pra gente acionar ali, né? Eh, talvez até abrir o PR já pras pessoas, simplesmente sóar, né? Se não for um grande problema, ele poderia ser feito isso, né?

**Rodrigo Blaudt Lima Da Silva:** É, eu acho que essa imagem que a gente tá subindo, ela sobe acho que duas versões major do Lang Fus, porque a gente tá com SAS agora.

**Aurelio Saraiva:** Uhum.

**Rodrigo Blaudt Lima Da Silva:** Achei aí o time aqui organizou em fazer calls com os outros times, principalmente os não técnicos para apoiar a migração,

  
  

### **00:04:41**

  

**Aurelio Saraiva:** Não, técnico,

**Rodrigo Blaudt Lima Da Silva:** mas

**Aurelio Saraiva:** mas tecamente não tinha ninguém num num técnico usando.

**Rodrigo Blaudt Lima Da Silva:** é, eu não sei.

**Aurelio Saraiva:** É alguém é alguém alguém técnico tem que ser responsável pela aplicação, entendeu? Então assim,

**Rodrigo Blaudt Lima Da Silva:** Tá beleza. Então eu acho que eu vou seguir nessa linha então abrir o PR e pedir para eu te avisar.

**Aurelio Saraiva:** tá? E aí a gente tem a questão da LIB, né?

**Rodrigo Blaudt Lima Da Silva:** Isso. A Lib tem poucos repositórios e aí outro eu tava trocando uma ideia com Daniel. Acho que vai ser mais fácil pedir para eles usarem. Eu fiz a comunicação no canal.

**Aurelio Saraiva:** A gente só tem o quem que a gente tem ali usando? É só o só tem um time usado, o Alibe.

**Rodrigo Blaudt Lima Da Silva:** Acho acho que não. Eh, ali pa nenhum, né? mas que poderiam usar acho que dois times, o time do Redec e algum time do de sals,

  
  

### **00:05:36**

  

**Aurelio Saraiva:** Uhum.

**Rodrigo Blaudt Lima Da Silva:** se eu não me engano. Eu ainda tô mapeando assim essa relação, mas eu vou mandar como obrigatório para eles.

**Aurelio Saraiva:** Tá. Eh, OK. E aí um outro detalhe, tá? Eh, onde eu tava fechando isso aqui com o Rafa, tá, em alguns pontos que acontece é o Rafa Lelson.

**Rodrigo Blaudt Lima Da Silva:** Rafael. Tá.

**Aurelio Saraiva:** Eh, e a gente criou uma um uma nova classificação lá dentro do eh dentro do backstage, né, pra gente começar a catalogar todas as aplicações ali em si, tá? eh todos os agentes. Então, por exemplo, aqui is,

**Rodrigo Blaudt Lima Da Silva:** Так.

**Aurelio Saraiva:** né, do agente de codificação do do zelador, né? Então, assim, ele tem vários subregentes, né? E aí tem a descrição, né, do que que ele faz, né, o life cycle dele, essas informações, né, e aí a gente consegue ver os dessa dessa aplicação, né,

**Rodrigo Blaudt Lima Da Silva:** Ah,

**Aurelio Saraiva:** dessa desse agente,

**Rodrigo Blaudt Lima Da Silva:** isso é bom.

  
  

### **00:06:40**

  

**Aurelio Saraiva:** tá? E aí, é como que isso aqui funciona, tá? Deixa eu abrir aqui. E aí, gente? Deixa eu abrir o repositório.

**Rodrigo Blaudt Lima Da Silva:** Isso é tudo baseado no cataloguinho e aqueles

**Aurelio Saraiva:** Isso. Eu tô no bado no catálogo

**Rodrigo Blaudt Lima Da Silva:** casos, não sei se vai chegar nisso, se eu tô adiantando, mas aqueles casos de um repositório ter mais de um agente,

**Aurelio Saraiva:** é, então eu vou te mostrar aqui eh que acontece aqui no

**Rodrigo Blaudt Lima Da Silva:** tá?

**Aurelio Saraiva:** catálogo info, tá? Eh, a gente tem o primeiro aqui a informação se é sobre o repositório em si, tá? O do ecossistema, né? E aí, né, a gente tem outras anotations aqui embaixo, tá? Que elas são referente a cada agente que esse repositório tem,

**Rodrigo Blaudt Lima Da Silva:** H

**Aurelio Saraiva:** tá? Eh, a ideia é assim, é ter eh é ter uma uma entidade dessa aqui para cada gente, tá?

**Rodrigo Blaudt Lima Da Silva:** Угуm.

**Aurelio Saraiva:** Então, mesmo que o mesmo que o repositório, por exemplo, ah, eh, vamos supor, eu tenho eh eu tenho esse caso aqui que é um agente de desenvolvimento que é um Ialup, tá,

  
  

### **00:07:53**

  

**Rodrigo Blaudt Lima Da Silva:** Угу.

**Aurelio Saraiva:** cara? Ele tem um monte de processo dentro dele ali, só que no final do dia a gente separa em vários eh a gente considera que a gente tem vários agentes aí dentro, não somente um único agente que faz tudo. Ou seja, eu tenho um agente especializado que faz o discovery, outro que faz o a investigação e refinamento, outro que faz execução, outro que faz fix de PR, né? Então assim, eu tenho vários,

**Rodrigo Blaudt Lima Da Silva:** Так.

**Aurelio Saraiva:** né, especialidades diferentes. Então para cada um deles, eu categorizei eles como se fosse um agente separado, por mais que eles sejam parte do mesmo projeto,

**Rodrigo Blaudt Lima Da Silva:** Uhum, entendi.

**Aurelio Saraiva:** até porque a gente contabiliza eh teoricamente deveria contabilizar custo separado deles,

**Rodrigo Blaudt Lima Da Silva:** Tem faz sentido.

**Aurelio Saraiva:** tá? Até porque assim, quanto que custa o discovery versus desenvolvimento, sabe?

**Rodrigo Blaudt Lima Da Silva:** Sim. É, mas nesse caso ainda continua aquela lógica de uma chave light lelm por repositório ou não

**Aurelio Saraiva:** Isso, isso, isso. Nesse, nesse caso aqui a gente não usa LDM, tá?

  
  

### **00:08:51**

  

**Aurelio Saraiva:** Esse caso aqui a gente usa, ele é via bedrock, né? Mas eu acho que assim, a a questão do catálogo, né, a gente deveria ia normalizar ele para independente do da onde que tá executando, né? Até inclusive eu deveria ter uma anotation aqui,

**Rodrigo Blaudt Lima Da Silva:** Sim.

**Aurelio Saraiva:** talvez falta uma anotation pra gente colocar que é onde que ele tá executando, né? Se ele tá executando via bedchrock,

**Rodrigo Blaudt Lima Da Silva:** Угуm.

**Aurelio Saraiva:** né? Eh, tá executando via bedrock, light ll e até trazer mais algumas outras informações. Qual que é o harness que ele tá usando, sabe? No meu caso aqui,

**Rodrigo Blaudt Lima Da Silva:** Так.

**Aurelio Saraiva:** eu tô usando open hands, né? é o harness que eu tô usando. Mas quando a gente fala das aplicações que usam o L graph, L graph é o harness, sabe? Eh, e a e aí que tá, né? Por exemplo, aí tem outro caso, por exemplo, Leng Fer, cara, Link Fness do do negócio, sabe? Não tô eh qual que é a tecnologia que eu tô usando por baixo para para executar, sabe?

  
  

### **00:09:50**

  

**Rodrigo Blaudt Lima Da Silva:** Entendi.

**Aurelio Saraiva:** Então,

**Rodrigo Blaudt Lima Da Silva:** Tá.

**Aurelio Saraiva:** talvez a gente possa aumentar os catálogos, né, e começar a ter essas informações, tá? E aí, o que eu quero ver lá com depois é eh a hora que a gente vai ter que pedir para as pessoas começarem começarem a cadastrar isso aqui, tá?

**Rodrigo Blaudt Lima Da Silva:** Sim. É,

**Aurelio Saraiva:** Os que pode falar.

**Rodrigo Blaudt Lima Da Silva:** não tô pensando em essa tag aí. Você aproveitou um pouco do que eu fiz, né? Eu vou fazer alguma modificação, acho no Leng Flow lá. Ele tá considerando o flow como o agente. E aí fazendo o injection do nome do flow, eu vou ter que adaptar algumas coisas.

**Aurelio Saraiva:** Eh, não, mas é que lá no láim não precisa seramente, né? Você pode chamar de outra coisa depois lá, né? Mas eu acho que acho eu acho que é assim,

**Rodrigo Blaudt Lima Da Silva:** É, seria legal se tivesse competido, né?

  
  

### **00:10:41**

  

**Aurelio Saraiva:** o ponto é que eh o nome do agente, né, ou o flow lá, não sei, eh deveria bater com esse nome aqui sempre,

**Rodrigo Blaudt Lima Da Silva:** Isso.

**Aurelio Saraiva:** tá? Deveria sempre bater com esse nome.

**Rodrigo Blaudt Lima Da Silva:** Mhm.

**Aurelio Saraiva:** Por quê? Porque isso a gente ajuda a gente a a gerar um relatório. Gente, olha só o que que tá entrando dentro do talvez do light llá no no catalogado. Isso aí a gente corre atrás, por exemplo, das pessoas para manter atualizado. Por quê? Porque eh criar isso aqui atualizado eh quando o projeto, por exemplo, Leging Graph ou Brock aqui é um pouco mais fácil porque o time cadastra isso aqui durante o código, né?

**Rodrigo Blaudt Lima Da Silva:** M.

**Aurelio Saraiva:** Só que outros projetos não é tão simples assim. Por exemplo, via Link F, cara, a galera queria ver interface, como é que ela vai criar isso aqui, né? Então,

**Rodrigo Blaudt Lima Da Silva:** Exato.

**Aurelio Saraiva:** então alguém alguém vai ter que entrar no alguém, né, de vez em quando, né, eh, e algum tipo de processo vai ter que entrar no leng f lá, né, no repositório daquela aplicação e e mapear ali,

  
  

### **00:11:42**

  

**Rodrigo Blaudt Lima Da Silva:** Isso.

**Aurelio Saraiva:** por exemplo, quais são os agentes que essa esse negócio tá produzindo aqui, né?

**Rodrigo Blaudt Lima Da Silva:** É, pode ter uma rotina também, né?

**Aurelio Saraiva:** É, vai tá perfeito, 100% atualizado. Não, mas sempre vai tá,

**Rodrigo Blaudt Lima Da Silva:** Tá melhor.

**Aurelio Saraiva:** mas assim, o assim, mas pelo menos a gente tem uma visão do que que tá rodando, eh, aí, né? E aí a gente consegue lá no backstage, tá? Depois a gente gerar uma gerar uma página, né? Eh,

**Rodrigo Blaudt Lima Da Silva:** M.

**Aurelio Saraiva:** dedicada só os agentes, cara. O que que é agente de cliente? Agente de desenvolvimento, né? Agente de eh aí a gente meio que categoriza lá, né? E consegue ter uma visão clara da empresa, né?

**Rodrigo Blaudt Lima Da Silva:** É.

**Aurelio Saraiva:** Isso olhando só passa via light ll via bedrock, né?

**Rodrigo Blaudt Lima Da Silva:** Aham.

**Aurelio Saraiva:** Eu não tô nem considerando aqui o o exagente que roda na máquina de cada pessoa, que eu acho que esse daí eu acho que a gente não deveria catalogar, né?

  
  

### **00:12:33**

  

**Rodrigo Blaudt Lima Da Silva:** É, é isso. É uma questão, mas é bom isso, né? Dá até para, tipo, medir se o a gente tá usando cash ou não e aí forçar, tipo, estratégia de redução de custo, né? cois assim, não sei.

**Aurelio Saraiva:** Sim,

**Rodrigo Blaudt Lima Da Silva:** É,

**Aurelio Saraiva:** sim. Não, não, não, não só é execução de custo, né? Mas é otimização, né? E a a galera saber que existe o agente que faz tal coisa ali também, né? Porque veo o pessoal adora fazer coisas duplicadas, né?

**Rodrigo Blaudt Lima Da Silva:** sim. Eh, eu publiquei o a página de relatório de custo já com o custo, os gráficos de custo por tag. Eu não sei se você vai usar isso e eu também não sei se esse é o melhor lugar para estudar.

**Aurelio Saraiva:** Deixa eu ver.

**Rodrigo Blaudt Lima Da Silva:** Era uma iniciativa que já tinha e eu usei ela mesmo.

**Aurelio Saraiva:** Ah, tô pera aí que eu tô sem acesso a VPN conectando aqui.

  
  

### **00:13:26**

  

**Rodrigo Blaudt Lima Da Silva:** Tam

**Aurelio Saraiva:** Угуm.

**Rodrigo Blaudt Lima Da Silva:** para esses agentes tipo local que rodam tem a intenção Vai ser a última ala lá cost. Aí o que tá feito por enquanto em Geno Tags é o Link Flow Lab, né, que é nosso mesmo,

**Aurelio Saraiva:** Uhum.

**Rodrigo Blaudt Lima Da Silva:** mas tem alguns stakeholders que usam aí alguns tags.

**Aurelio Saraiva:** Ah, tá. Audiência, né? Uau, né?

**Rodrigo Blaudt Lima Da Silva:** Isso

**Aurelio Saraiva:** Legal. O agente aqui, esse agente aqui, ele é ele é uma tag que a gente manda também, não?

**Rodrigo Blaudt Lima Da Silva:** é, a gente manda como o aí uid do flow do L flow. Eu tô tentando resolver esse ID pro nome, aí ficaria melhor.

**Aurelio Saraiva:** Tá. É, se a gente conseguir resolver para nome ali automático, melhor de qualquer jeito, né? Eh, teoricamente vai,

**Rodrigo Blaudt Lima Da Silva:** Dá para cruzar?

**Aurelio Saraiva:** é, vai, vai não, mas eh os outros projetos vão vir com o nome que tá lá no no processo,

  
  

### **00:14:38**

  

**Rodrigo Blaudt Lima Da Silva:** Sim.

**Aurelio Saraiva:** né? Eh,

**Rodrigo Blaudt Lima Da Silva:** Isso é uma tag defold SDK

**Aurelio Saraiva:** cliente. Esse aqui é nosso, não?

**Rodrigo Blaudt Lima Da Silva:** do do que o LightM recebe quando a chamada enviada. Aí pode ser esses daí, ó. top cinco cliente, que na verdade é o SDK, pode ser assim que open chain node Tem gente

**Aurelio Saraiva:** Ah, tá.

**Rodrigo Blaudt Lima Da Silva:** que chama até com HTTPX ali, vai saber.

**Aurelio Saraiva:** Ah, tá. Entendi. Open. A assim caiu. É, talvez esse eh esse client que tag, qual que tag é essa?

**Rodrigo Blaudt Lima Da Silva:** é do próprio LDB, ele recebe, tipo, dependendo de como a aplicação construiu o client,

**Aurelio Saraiva:** Uhum.

**Rodrigo Blaudt Lima Da Silva:** isso foi enviado. Então esse método assim que PNA e o app tá usando esse método para chamar o

**Aurelio Saraiva:** Ah, tá.

**Rodrigo Blaudt Lima Da Silva:** L,

**Aurelio Saraiva:** Ah, tá. Talvez a gente possa usar esse então para, tipo, mandar o harness também, sabe?

  
  

### **00:15:35**

  

**Aurelio Saraiva:** Tipo, eh,

**Rodrigo Blaudt Lima Da Silva:** tá?

**Aurelio Saraiva:** no final do dia, no final do dia a gente tá falando do Harness aqui também igual, né? Tipo, vou mandar eh tivesse rodando via operands, né? que seria o opens, né?

**Rodrigo Blaudt Lima Da Silva:** Isso. Boa.

**Aurelio Saraiva:** Eh,

**Rodrigo Blaudt Lima Da Silva:** Legal.

**Aurelio Saraiva:** poderia usar o mesmo a mesma estrutura já, não, precisaria criar uma nova, né?

**Rodrigo Blaudt Lima Da Silva:** Isso. Por enquanto é isso. Eu vou

**Aurelio Saraiva:** Tá legal? É, e aí eu acho que depois a gente consegue ah cruzar, por exemplo, os agentes que estão aqui, né?

**Rodrigo Blaudt Lima Da Silva:** direitinho.

**Aurelio Saraiva:** Garantir que eles estão todos no backstage, né? Aí dá para consultar a IPI do backstage ou via MCP, né? e meio que cruzar e fazer um relatório, cara, o que que tá faltando aqui dentro do dentro do processo, né?

**Rodrigo Blaudt Lima Da Silva:** Táct aquele do developer hubies, acho que é, né?

  
  

### **00:16:24**

  

**Aurelio Saraiva:** Developer hub é

**Rodrigo Blaudt Lima Da Silva:** Tá beleza. OK. Acho que é isso.

**Aurelio Saraiva:** isso. Acho que falar com o RIDEC então pra gente colocar e a gente vai ver de oficializar que essa esse mapeamento do catálogo ali, né, na para as pessoas, tá?

**Rodrigo Blaudt Lima Da Silva:** Tá ótimo. É bom isso. Eu tava sentindo falando, não sabia da onde as coisas. Mais uma dúvida, você pretende ou acha que faz sentido travar? as requisições que o Light LM recebe sem tags, tipo, ele bloqueia, se não tiver as tags, em conformidade, a gente bloqueia em algum momento ou não?

**Aurelio Saraiva:** Se tiver opção. Sim.

**Rodrigo Blaudt Lima Da Silva:** Beleza, legal.

**Aurelio Saraiva:** Eh, se assim, se tiver opção de de a gente bloquear e de definir um enforcement ali, né? Eh, é a melhor coisa que a gente teria fazer é bloquear, sabe?

**Rodrigo Blaudt Lima Da Silva:** Tá bom.

**Aurelio Saraiva:** Pra gente evitar que a gente tenha que ficar fazendo engenharia reversa aí de de um monte de coisa, né?

**Rodrigo Blaudt Lima Da Silva:** Tá bom. Depois desse todo mundo adotar, eu vou explorar essa possibilidade. Parece que tem como sim.

**Aurelio Saraiva:** Não, fechou. Eu acho que com isso aí a gente consegue mapear já bastante coisa.

**Rodrigo Blaudt Lima Da Silva:** Tá bom. Mais alguma coisa ou é isso?

**Aurelio Saraiva:** Não, não, não, não. É isso.

**Rodrigo Blaudt Lima Da Silva:** Obrigado. Ali qualquer coisa só chamar.

**Aurelio Saraiva:** Fechou. Valeu,

**Rodrigo Blaudt Lima Da Silva:** Co?

**Aurelio Saraiva:** hein? Yeah.

  
  

### **A transcrição foi encerrada após 00:17:51**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
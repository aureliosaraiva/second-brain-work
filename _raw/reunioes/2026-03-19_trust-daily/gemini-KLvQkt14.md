# ð Observações  

 19 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjAzMTlUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.98ib65htz6op) 

  

### Resumo

Revisão do progresso incluiu resolução de conflitos em Pull Requests e refatoração de serviços de roteamento com foco em métricas customizadas e tarefas concluídas com sucesso.  
  
**Resolução de Conflitos e Refatoração**  
Um conflito no PR foi resolvido após uma fusão no orchestrator, e o serviço de roteamento foi refatorado para ser reutilizável na implementação de métricas customizadas. A equipe confirmou que as tarefas de CAF e as novas chamadas do document manager estão concluídas.  
  
**Centralização de Código e Biometria**  
Foi detalhada a refatoração de pacotes e a introdução de um flag para habilitar ou desabilitar a orquestração para resolver o débito técnico de centralização de provedores. Instruíram o time de cartões a confiar apenas no evento de callback do backend para a resolução da biometria.  
  
**Direcionamento de Problemas de Sustentação**  
O problema com o salvamento de dados de OCR em Autofin e o custo dobrado da documentoscopia foram classificados como problemas de sustentação para serem escalados ao time de Core Component. Foi decidido que a orquestração da Documentoscopia Manager será centralizada para controlar redundâncias, e foram definidos 4 épicos para o PI Planning.

### Detalhes

  - **Atualizações de PR e Resolução de Conflitos**: Thiago Lobo Da Silva mencionou que eles passaram no teste de validação, gerando biometrias sobre o que estava em \*code review\* ([00:04:23](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.8yn8glyjas05)). Foi identificado um conflito no PR (Pull Request) de Thiago Lobo Da Silva devido a uma \*merge\* recente de Luiz Morais, que envolvia alterações no \*orchestrator\*. Thiago Lobo Da Silva estava ativamente resolvendo o conflito para continuar o progresso ([00:05:48](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.ue65th2aar2m)).
  - **Melhorias de Roteamento e Estrutura de Serviços**: Luiz Morais refatorou o serviço de roteamento, anteriormente chamado de \*vendor fallback\*, para que pudesse ser mais reutilizado, especialmente na implementação de métricas customizadas ([00:05:48](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.ue65th2aar2m)). Eles criaram um \*job schedule\* para chamar métodos desse serviço e evitar \*gaps\* sem métricas. A mudança de nome para "serviço de roteamento" foi para manter o alinhamento conceitual, já que o serviço agora contém mais regras do que apenas \*fallback\* ([00:07:18](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.b3b8k89iwr0c)).
  - **\*\*Status das Tarefas Concluídas (\*Done\*) e em Progresso\*\***: Gustavo Akira Uekita confirmou que as tarefas relacionadas à CAF (incluindo documentação e estratégias de resultados) e as novas chamadas do \*document manager\* no \*microservice do kit\* estão todas em \*done\*. Atualmente, eles estão trabalhando na transformação do \*callback\* do Serasa em um serviço polimórfico, o que permitirá processar \*callbacks\* de outros provedores como CAF. Luiz Morais também subiu um \*job\* para métricas customizadas que atualiza o \*snapshot\* a cada 30 segundos, e o \*dashboard\* de métricas foi enviado para \*done\* ([00:08:25](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.2nyqa450yowt)).
  - **Refatoração e Centralização de Código**: Luiz Morais detalhou a refatoração de pacotes para padronização de nomes e a introdução de uma \*flag\* para habilitar ou desabilitar a orquestração. Eles estão focados em um item para centralizar a resolução de provedores e o mapeamento no orquestrador, o que é visto como um pequeno débito técnico. Também foi mencionada a correção de uma inconsistência no mapeamento de provedores, onde o \*fallback\* estava sendo forçado mesmo sem necessidade ([00:10:11](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.itqdsnn002to)).
  - **Comunicação com o Time de Cartões e Melhorias em Biometria App**: Gustavo Akira Uekita conversou com o time de cartões para esclarecer nuances dos fluxos de biometria, como rejeição por tentativas ou \*greyzone\*. Eles instruíram o time de cartões a confiar apenas no evento de \*callback\* do \*backend\* para resolução e verificação. Além disso, Gustavo Akira Uekita ajudou o pessoal de \*app\* com testes no Android do CMS e identificou melhorias futuras, como permitir a alteração do número de tentativas e o tempo de expiração da biometria \*app\*, que serão adicionadas ao \*backlog\* ([00:12:05](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.1sw4syxx0202)).
  - **Problema com Salvamento de Dados OCR em Autofin**: O time de \*Autofin\* está enfrentando um problema onde os dados de OCR não estão sendo salvos após a documentoscopia e, consequentemente, não estão sendo lidos nas políticas. Gustavo Akira Uekita notou que atualmente não existe um \*endpoint\* dedicado para salvar esses dados de OCR. Eles discutiram duas abordagens: criar um \*endpoint\* para salvar os dados de OCR em \*Trust\* a qualquer momento ou encapsular o salvamento dentro de um \*process flow\* que inclua a etapa de \*extract document data\* ([00:13:28](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.9t0gz2fpb4sc)).
  - **Análise de Domínio e Fluxo do OCR**: Luiz Morais argumentou que o domínio de OCR pertence conceitualmente a \*Trust\* e que, para seguir os princípios de DDD (Domain-Driven Design), o domínio responsável deve comandar o processo ([00:14:53](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.koa8tblyhpvi)) ([00:18:10](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.g9l9pzaijk5i)). O fluxo de \*Autofin\* é estranho, pois eles rodam uma política de OCR e depois a documentoscopia, e parece que o problema reside no fato de os dados de OCR não estarem sendo salvos em \*Document\* para serem usados pela política final ([00:19:15](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.p0cy51pd3hut)). A equipe discutiu que o ideal seria usar um \*process flow\* para extrair o \*metadata\* e salvar os dados de OCR no documento, tirando a responsabilidade da BU de fazer a chamada duas vezes ([00:18:10](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.g9l9pzaijk5i)).
  - **Direcionamento do Problema de Autofin para Core Component**: O grupo identificou que o problema de a \*Autofin\* e a \*Autoequity\* estarem chamando a documentoscopia mais de uma vez (gerando custo dobrado) e a falta de um \*endpoint\* para salvar dados de OCR é um problema de sustentação ([00:22:59](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.2s8n7sjg10h4)) ([00:30:24](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.ajc75pr4std1)). Henrique Luiz Sousa esclareceu que problemas de esteira e recursos implementados que geram problemas devem ser direcionados ao time de \*Core Component\* (Cateló) para análise e priorização, a fim de não desviar o foco da equipe de \*Trust\* ([00:28:54](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.gaxlg8qx86uf)) ([00:33:58](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.kkovel810p83)). Gustavo Akira Uekita deve adicionar todos os detalhes da discussão, incluindo o custo dobrado e a ausência do \*endpoint\* de salvamento de OCR, no chamado já aberto para o time de \*Component\* ([00:31:18](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.svdo5dx7bhb)).
  - **Proposta de Orquestração Única para Documentoscopia Manager**: Luiz Morais sugeriu que a orquestração da \*Documentoscopia Manager\* deveria ser centralizada, em vez de deixar que cada BU orquestre de sua própria forma, o que ajudaria a controlar redundâncias e outros critérios técnicos importantes. Henrique Luiz Sousa concordou que essa centralização faz sentido e deve ser considerada em conjunto com a próxima entrega, que é a integração de um segundo fornecedor de documentoscopia. Eles também reconheceram a necessidade de conectar a \*Documentoscopia Manager\* à ingestão, um débito técnico atual ([00:35:03](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.pgj5agp6u8mg)).
  - **Definição de Épicos para o PI Planning**: Guilherme Malinski buscou orientação de Henrique Luiz Sousa para a criação de épicos para o PI Planning, especificamente para a implementação da Serasa como segundo fornecedor ([00:37:24](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.63fak5dics7q)). Eles concordaram que a implementação do fornecedor deve ser feita em um épico dentro da iniciativa de solução adicional de documentoscopia ([00:38:27](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.bkqi4l8qw56n)). Henrique Luiz Sousa sugeriu desmembrar o esforço em dois épicos: um para a inclusão da Serasa e outro para a orquestração de provedores. Além disso, Guilherme Malinski deve abrir mais dois épicos dentro de \*Verify\* para caracterizar os componentes de renda e residência ([00:39:28](https://docs.google.com/document/d/1sO4-FOay9hZd3EexbA6KKpuG7BbgS1GteLGKLvQkt14/edit?ouid=108913238464406425154#heading=h.o4sijygkk484)).

### Próximas etapas sugeridas

  - Luiz Morais irá partilhar com os outros as novas skills que criou para mandar para stage.
  - Gustavo Akira Uekita irá falar para Adriele e Vinícius que o time de component irá tocar a questão do problema da Autofim a partir de agora, após a priorização.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=8nL-hEHdUCLleM95i-qEDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 19 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** Bom dia, He.  
**Gustavo Akira Uekita:** Eu vi o seu per, cara. A única coisa que eu ia falar para você que deu erro de tá dando erro de mer conflict  
**Thiago Lobo Da Silva:** Ah, é porque o Luiz subiu agora o dele.  
**Gustavo Akira Uekita:** no  
**Thiago Lobo Da Silva:** Eu tô resolvendo aqui. Так.  
**Gustavo Akira Uekita:** tranquilo. Luiz também, maluco. Subiu, subiu PR ontem às sei lá que horas.  
**Thiago Lobo Da Silva:** no cara tá insano.  
**Gustavo Akira Uekita:** Nossa senhora. Falei, ué, por que meus tá pitando agora? 9:10 da noite. O Luí sub em pé. Gente, a gente não táado assim não,  
**Thiago Lobo Da Silva:** Tá fire,  
**Gustavo Akira Uekita:** gente.  
**Thiago Lobo Da Silva:** velho. Угу.  
**Gustavo Akira Uekita:** Nem eu que tô fazendo eh mudança de refactory. Tô tô tão afinco para tentar tentar entregar isso logo. que eu tô fazendo refactoring do do de um do serviço de callback para aceitar eh vários os vários callbacks de dos nossos fornecedores, né?  
   
 

### 00:02:32

   
**Gustavo Akira Uekita:** Não só o do Ceraz. Bom,  
**Erika Miwa Takahama:** Bom,  
**Gustavo Akira Uekita:** Jésico tudo  
**Erika Miwa Takahama:** tudo bom com vocês?  
**Gustavo Akira Uekita:** certo.  
**Erika Miwa Takahama:** Tudo bem? Eu pensei que hoje já era sexta-feira.  
**Gustavo Akira Uekita:** Quem dera fosse  
**Erika Miwa Takahama:** Olhei feliz.  
**Gustavo Akira Uekita:** sexta-feira.  
**Erika Miwa Takahama:** Bom  
**Luiz Morais:** Bom dia,  
**Gustavo Akira Uekita:** Bom dia,  
**Luiz Morais:** pessoal.  
**Gustavo Akira Uekita:** Luis.  
**Erika Miwa Takahama:** dia,  
**Gustavo Akira Uekita:** Tá on fire, hein, Luiz? Abrindo PR 9 da noite. Quase quase 9 horas da noite abrindo PR, bicho. Que isso?  
**Luiz Morais:** Foi.  
**Gustavo Akira Uekita:** Era 8 hor não lembro  
**Luiz Morais:** Eu abri não.  
**Gustavo Akira Uekita:** mais.  
**Luiz Morais:** Ah, é porque eu deixei processando aí no nas ias da vida aí. Aí depois de jantar e tudo de uma paradinha disogo isso aqui, senão desligar o computador se pode acontecer.  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** Eu criei novas skills aqui. Novas não, uma na verdade no depois eu vou partilhar com vocês, né?  
   
 

### 00:04:23

   
**Luiz Morais:** Ele uma tarefa simples, mas que gasta um tempo da gente todo dia, né? É para mandar para stage, por exemplo. Aí eh,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** aí precisa fazer aquelas coisas puxar master, atualizar brank, puxar o stage, atualizar stage, fazer o mé stage, fazer o clush. É, eu criei uma skillzinha aqui do open code só mande para stage, ele já faz tudo isso e se der conflito no meio do caminho interrompe e cria um relatóiozinho.  
**Henrique Luiz Sousa:** E aí, pessoal, bom dia.  
**Gustavo Akira Uekita:** Bom dia, Henrique.  
**Erika Miwa Takahama:** Yeah.  
**Gustavo Akira Uekita:** Vim te trazer problemas, Henrique.  
**Henrique Luiz Sousa:** Aí sim, Kira.  
**Gustavo Akira Uekita:** Gente trazer problemas aquela hora.  
**Henrique Luiz Sousa:** Você tem que trazer soluções.  
**Gustavo Akira Uekita:** também soluções para esse problema, mas os primeiro Да.  
**Thiago Lobo Da Silva:** Beleza.  
**Luiz Morais:** Hoje a esquerda pra direita Thaagão.  
**Thiago Lobo Da Silva:** Ah, boa.  
**Luiz Morais:** M.  
**Thiago Lobo Da Silva:** Eh, bom, passei o teste aí para paraa validação, basicamente, né? A gente tá testando o fluxo completo aí, gerando algumas biometrias sobre o que tá em code review.  
   
 

### 00:05:48

   
**Thiago Lobo Da Silva:** Eh, foi da discussão que a gente teve ontem no sobre o self invocation lá do das métricas, né? Eh, eu abri o PR, mas tô resolvendo um conflito agora, porque nessa última merge do Luiz, ã, acho que tem tinha algumas mudanças ainda no orchestrator que eu passei pro pro para pro para um helper ali que tá dando conflito, mas eu já tô resolvendo aqui. Ah, e a outra ali? Ah, essa eu tá em tudo ali, mas depois do do resolver o conflito, eu vou pegar essa para para progress, pegar o contexto aí e resolver essa daí também. Acho que tinha uma indônia ali que eu passei ontem também. Deixa eu ver. Essa a gente fez ontem,  
**Luiz Morais:** daqui os métodos de foi ontem também.  
**Thiago Lobo Da Silva:** né? Boa. A gente passou o merge de ontem, finalmente esperando a flag smitif, né? E deu tudo certo.  
**Luiz Morais:** Eu  
**Thiago Lobo Da Silva:** Aparentemente só resolveu a métrica lá que chama quando não deveria, né? No mais é isso.  
**Luiz Morais:** precisei refaturar um pouquinho o serviço de roteamento porque ele vai ser mais reutilizado alguns métodos dele no na questão das métricas customizadas.  
   
 

### 00:07:18

   
**Luiz Morais:** Tinha momentos que podia ficar com gap sem métricas. E aí eu criei um job, um schedule que vai chamar alguns métodos daquele serviço. É que eu ficaria reutilizar para você quebrar alguns métodos para usar parte daquela lógica.  
**Thiago Lobo Da Silva:** É o o que a gente chamava de eh vender faller virou o hosting service,  
**Luiz Morais:** Isso porque aí entrou regras também que não são só de fallback e aí para ele não ficar com  
**Thiago Lobo Da Silva:** né?  
**Luiz Morais:** atito conceitual. Aí eu mudei logo para serviço de roteamento. Beleza,  
**Thiago Lobo Da Silva:** Não,  
**Luiz Morais:** tem muitas regras de roteamento  
**Thiago Lobo Da Silva:** perfeito.  
**Luiz Morais:** lá.  
**Thiago Lobo Da Silva:** Tava vendo aqui as diferenças do snapshot. Beleza, aí já atualizo minha meu PR lá também.  
**Luiz Morais:** Aquira.  
**Gustavo Akira Uekita:** Pou, eu acho. Tem alguma indônia? Não lembro. Eu acho que não tem mais nenhuma endone. Eu acho que vai nos filtros rápidos, rapidinho, só para eu lembrar. Filtros rápidos.  
**Luiz Morais:** F atualizadas essas três.  
**Gustavo Akira Uekita:** Recentimentos.  
   
 

### 00:08:25

   
**Gustavo Akira Uekita:** Ah, sim. a da finalizada a parte da da CAF, né, da parte de documentális result documento analis strategos resultados da CAF em callback e da strategy também a mesma coisa, tão todos em done. Eu tô adicionar novas chamadas que era de document manager em microservice do kit também tá em don. Agora eu tô fazendo o a parte de transformar o callback que a gente tem do serasa no servimórfico, né? Para que a gente não seja só atrelado ao cero, a gente processa também callback da CF, etc. e possíveis outros provedores com strategy. Eh, isso daí daqui a pouquinho eu já tô colocando stage para testar. Tem alguns pós deles, mas no geral é isso.  
**Luiz Morais:** Beleza. Deixar el ontem eu subi essa foi a que eu falei e tem as métricas customizadas. Eh, criei um job também que ele fica a cada 30 segundos ele fica mandando, lendo o snapshot, mandando para lá, mesmo que não haja evento, só para garantir que aquele dashboard nunca vai ficar todo sem métricas. Eh, mandei o dashboard também para Don, a gente já usou ele ontem para ver, eh, confirmar que não tava funcionando, não tava mandando eventos.  
   
 

### 00:10:11

   
**Luiz Morais:** O link dele tá tá aqui dentro, se alguém quiser dar uma olhada ainda. Mandei também essa flag que é criada para gente habilitar, desabilitar o a orquestração. Fiz uma refaturação de pacotes eh para padronizar nomes eh padronizar nome 14 e pacotes. Tô nessa daqui para centralizar a resolução do provider. Centralizar a resolução de provider e mapeamento no orquestrador. Aqui aqui é aquele débito tecnozinho pequeno que a gente nos nas conversas de PR a gente o time concordou em criar eh em uma próxima tesque para não ficar segurando o PR. Aí eu achei também outro pequenininho que era, é muito pequenininho que era inconsistência de mapeamento de provider, onde tem situações de que mesmo sem fback pode mapear, por exemplo, e o Ala sempre por ser DF, como se tivesse forçando mesmo que mesmo sem necessidade. Aí até a próxima dele terminar esse card aí pegar essa aqui, vai atacar e tem o teste de produção. parte  
**Gustavo Akira Uekita:** p\*\*\*\*, os dele. Então, alguém tem dos meus? Aparentemente não. Então, bora lá. H, ontem o pessoal, eu conversei com o time de cartões, eles estão verificando lá a experiência deles.  
   
 

### 00:12:05

   
**Gustavo Akira Uekita:** Tive que explicar para eles quais são os as nuances, né, que, por exemplo, quando ele é rejeitado por tentativas, quando ele é quando o usuário é leva greyzone. Eu tava perguntando para eles quais eram os fluxos que eles iam usar. Eles não sabiam muita coisa, então eles estão planejando ainda essa parte. Eh, eles nem sabiam, na verdade, que não era para confiar no no callback do front. Esse agora eu esti para eles confiarem somente no callback do eh o evento do back, né, para resolverem o evento do back, conferirem no back end para ter certeza. da parte de cartões. É isso. Ajudei o pessoal de app também com Mas isso daí foi mais rápido. Você só precisa um teste em Android do CMS, né? Já que o nossa biometria app tá indo pro CMS também como componente. Eh, também vi algumas melhorias que a gente tem que fazer tanto no em biometria épica para permitir alterar, por exemplo, o número de tentativas. permitir alterar tempo de inspiração futoriamente eu vou deixar no backlog da parte de eh da parte de cartões. É só isso.  
   
 

### 00:13:28

   
**Gustavo Akira Uekita:** Da parte de alto a gente tá tendo um a gente o Autofim tá tendo um problema que não tá salvando os dados de OCR, né? Os dados de OCR quando vão pra documentoscopia paraa política, eles não estão sendo lidos. Eh, eu percebi que eles não estão salvando os dados de OCR também porque não tem um end point para isso, mas aí eh detalhe eh aí eu queria conversar com vocês sobre isso, né? Se a gente faz um end point paraa gente salvar os dados de CR ou a gente se a gente fala para eles ou a gente faz um um processo flow só com só com o passo de strat OCR e deixa tudo isso dentro encapsulado em document.  
**Luiz Morais:** Como é? Você poderia repetir no Não,  
**Gustavo Akira Uekita:** Ah, o problema é o seguinte,  
**Luiz Morais:** só o só as sugestões,  
**Gustavo Akira Uekita:** as duasões,  
**Luiz Morais:** a ideia final.  
**Gustavo Akira Uekita:** beleza? Temos duas sugestões. Ou a gente cria um end point pra gente, para as Bem salvar a qualquer momento os dados de OCR dentro de Trust, mas aí a gente deixa muito livre para eles colocarem qualquer coisa que eles quiserem lá. Ou a gente deixa isso encapsulado dentro de documento flow, que a gente já tem o passo lá de extract documentadata.  
   
 

### 00:14:53

   
**Gustavo Akira Uekita:** E a gente só ia chamar esse passo num processo flow separado para eles não fazerem documentoscopia manager, não, documentoscopia digital.  
**Luiz Morais:** Isso aí é domínio do do processo flow, né?  
**Gustavo Akira Uekita:** Eh, tecnica,  
**Luiz Morais:** O CR faz parte,  
**Gustavo Akira Uekita:** eh, tecnicamente,  
**Luiz Morais:** qual domínio mesmo?  
**Gustavo Akira Uekita:** tecnicamente o domínio de OCR é dentro de Trust.  
**Luiz Morais:** É de trust, né? É,  
**Gustavo Akira Uekita:** Esse é o nosso,  
**Luiz Morais:** então,  
**Gustavo Akira Uekita:** é a funcionalidade é dentro de Trust.  
**Luiz Morais:** até mesmo pra gente não contaminar os domínios, né? seguindo os princípios do DDD, é ideal que o domínio que tem essa responsabilidade aí, ele mesmo comande isso, seja raionável ou não. Por exemplo, eles podem, do jeito que tem a análise da gente, a gente pode colocar quando eles abrem a documentoscopia, analyze true ou false, fazer ou não,  
**Gustavo Akira Uekita:** Ja.  
**Luiz Morais:** mas quem fazer ser trust. Nesse caso aí eu acredito também que eles poderiam decidir se eles querem o CR ou não, mas não como fazer e quem faz e como faz deveria ser o próprio domínio, que no caso é trusth, né?  
**Gustavo Akira Uekita:** Eh, tá,  
   
 

### 00:15:56

   
**Luiz Morais:** a gente  
**Gustavo Akira Uekita:** temos duas questõ eh temos algumas questões, na verdade, em cima disso,  
**Luiz Morais:** integrar.  
**Gustavo Akira Uekita:** tá, pessoal? Eh, primeiro que Autofim não usa em gestão. Eh, eles os eles os documentos deles vem de algum algum outro lugar. Não faço muito muita noção de onde vem.  
**Luiz Morais:** Aí a gente faz a a CR sem gestão. Desculpem.  
**Gustavo Akira Uekita:** Na verdade o é feito a partir do momento que a BU chama Trust. Tá, pode falar, Henrique.  
**Henrique Luiz Sousa:** Boa. Só para tentar dar minha contribuição também, eh, eu tenho a sensação que quem chama o OCR já deveria salvar o resultado. E aí eu não sei, o OCR ele é assíncrono.  
**Gustavo Akira Uekita:** Não é  
**Henrique Luiz Sousa:** Síncrono, né? Então significa que ele foi chamado,  
**Gustavo Akira Uekita:** c  
**Henrique Luiz Sousa:** ele já tem um response, só que ele ignora o response. É isso.  
**Gustavo Akira Uekita:** e na verdade o que que acontece,  
**Henrique Luiz Sousa:** Hã?  
**Gustavo Akira Uekita:** pessoal,  
**Henrique Luiz Sousa:** Ah, tá, tá.  
**Gustavo Akira Uekita:** atualmente?  
   
 

### 00:17:00

   
**Henrique Luiz Sousa:** é que eles é que não tá no o de alto fim não tá no process flow, eles chamam o end point separado para é eles chamam o end point  
**Luiz Morais:** Então eles que fazem a CR separarem,  
**Gustavo Akira Uekita:** Isso,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** para fazer o ACR. E quando é no process é é exatamente esse comportamento,  
**Luiz Morais:** Não  
**Gustavo Akira Uekita:** isso,  
**Henrique Luiz Sousa:** né? O processo flow pega o resultado e e executa. Uhum.  
**Gustavo Akira Uekita:** exatamente. Eh,  
**Luiz Morais:** tem uma sobreposição aí,  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** eh,  
**Luiz Morais:** uma redundância  
**Gustavo Akira Uekita:** eh, tem,  
**Luiz Morais:** não?  
**Gustavo Akira Uekita:** porque os processos são diferentes, né, Lu? Se você for pensar o que que acontece, a gente tem a ingestão, certo? A na ingestão, a gente tem o process flow da ingestão, né, que é o runis, só que autofim não usa inestão, eles já tem o documento salvo, então eles mandam pro aí,  
**Luiz Morais:** Ou eles fazem a ingestão  
**Gustavo Akira Uekita:** beleza.  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** É, o ideal, né, seria ser como a a capacidade de OCR é separado, né, de document, a gente poderia criar um ou fazer tudo ser chamado a partir de document, né?  
   
 

### 00:18:10

   
**Gustavo Akira Uekita:** A gente, por exemplo, fala para B de autofim, falar abrir o processo flow a partir daquele documento e a gente fazer um processo flow só de metadata. Aí a gente tira essa responsabilidade da BU chamar duas vezes  
**Luiz Morais:** Aí ele ele faz a gestão, mano.  
**Gustavo Akira Uekita:** do Eh,  
**Luiz Morais:** manda para documents e aí documents que chamou CR.  
**Gustavo Akira Uekita:** na verdade seria basicamente nem precisaria do da ingestão, seria ah, BU já tem documento salvo em documente,  
**Luiz Morais:** Ah, é,  
**Gustavo Akira Uekita:** ela  
**Luiz Morais:** ele já tem o documento, não importa de como,  
**Gustavo Akira Uekita:** chama  
**Luiz Morais:** manda para document que chama a ingestão, o OCR, né?  
**Gustavo Akira Uekita:** isso aí.  
**Luiz Morais:** Document OCR do da ingestão da nossa documentoscopia.  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** É, então é isso, ó. Voltando, conectando ao ponto que tá falando de DDD, é como se document fosse responsável pelo OCE, responsável sim, conceitual a nível de domínio de balded context. Então o OCR é algo que em tese pertence ao contexto de documentos. Então é ideal que eh essa questão de OCR seja uma responsabilidade, um comportamento de documents. Quem quiser mandar coisas para lá pode pedir para o próprio document fazer o OCR.  
   
 

### 00:19:15

   
**Luiz Morais:** Seria o assim ideal pela dos MOS, né? A menos que já exista algo de outra forma, você refatorar considerando algum fluxo  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** legal.  
**Gustavo Akira Uekita:** temos alguns pontos de Autofim que Autofim chama, é, é bem estranho na verdade, que eles chamam uma política de OCR no meio do do meio do processo. Então, pensa assim, a gente salgou o documento, roda uma política de OCR com os dados que eles pegaram dentro de OCR e depois manda para e depois disso faz a documentoscopia. Eh, eu tô tentando entender com com eles até agora porque tem essas três partes, né? Porque eles rodam uma política de OCR no meio. Eh, é diferente de autoecity, por exemplo, que tudo roda no final, né, numa política só lá em documentoscopia. E não, não daria para fazer desse jeito, só teria que mudar como a fins tá fazendo as coisas no agora, por exemplo, ia chamar document, né? Eles salvaram os documentos, inicia o processo flow, terminou o processo flow, aí eles vão lá buscar os dados de OCR, manda para política, pega os pega o documento e manda para documentos copiamentos.  
**Luiz Morais:** Eles precisam da CR também paraa política,  
   
 

### 00:20:30

   
**Gustavo Akira Uekita:** Daria  
**Luiz Morais:** né? Acho que deve ser uma das motivações pelo qual ele eles fazem,  
**Gustavo Akira Uekita:** Exato. Eh, paraa primeira política.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Eh, na verdade tá dando problema por causa que eles não estão conseguindo ver a os dados de OCR na última política. no último passo, né, lá no crio, sempre tá dando erro. Então eu acredito que seja mais por causa que os dados de OCS não estão sendo salvos em document, por causa que a política  
**Luiz Morais:** Mas tu acha que isso é um é um uma falha técnica ou é o fluxo que é assim  
**Gustavo Akira Uekita:** de eu  
**Luiz Morais:** mesmo?  
**Gustavo Akira Uekita:** acho que eu acho que é uma falha  
**Luiz Morais:** Aí não se salvó novidade.  
**Gustavo Akira Uekita:** de fluxo se for pensar, por causa que se se não tá sendo salvos dados sem document aquele metadata não faz muito sentido. Por causa que, por exemplo, eu fiz um OCF, aquele OCS são os dados daquele documento.  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** Na teoria deviam estar salvos naquele documento. Eh, e a o e o documento ser usado como fonte de verdade também, por causa que aí senão você pode fazer OCRs em tempos diferentes, não tá salvo em document, precisa só mandar e não ter registro  
   
 

### 00:21:44

   
**Luiz Morais:** É o certo mesocr tá num lugar só e quem precisar usava ele, né?  
**Gustavo Akira Uekita:** assim.  
**Luiz Morais:** Muita gente fazer CR acaba sendo eh acaba sendo redundância de contexto.  
**Gustavo Akira Uekita:** Eh, a gente poderia, por exemplo, fazer trusth, salvar os mandar os os dados de OCR pro document que tá foi feito também. Mas eu acho que é mais fácil fazer via processo fogo, porque já tá pronto. Mas aí é mais uma questão do time conversar sobre a melhor a melhor forma possível, porque eu é pelo que eu analisei, é esse o problema para autofim, né, para eles não conseguirem ver os dados.  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** Eh, auto equity, tá tudo tranquilo, tá, pessoal? Eh, apesar de que eu tô eh achando muito estranho que eles estão fazendo documentoscopia digital também, eh eu também acho,  
**Luiz Morais:** acho que tem algumas redundâncias, mas enfim depois  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** mas  
**Henrique Luiz Sousa:** acho que é um ponto importante, a gente não pode deixar acontecer, né?  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** eh sim,  
**Henrique Luiz Sousa:** Porque é, será que eles estão passando o parâmetro lá de para rodar o processo flow?  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** então sim, então  
   
 

### 00:22:59

   
**Henrique Luiz Sousa:** Então, custo dobrado. Acho que a gente precisa pedir o ajuste disso.  
**Gustavo Akira Uekita:** É, aí eles vão cair no mesmo problema. Então, por isso mesmo eu tô já a gente já faz o ajuste e já fala para o Tet mudar também, mas é o custo dobrado mesmo que eu tô,  
**Henrique Luiz Sousa:** Era  
**Gustavo Akira Uekita:** pelo menos nos documentos que eu vi até agora, todos rodaram processo flow que fizeram ingestão via auto equity, então rodou tudo,  
**Luiz Morais:** Aí eles roda lá,  
**Gustavo Akira Uekita:** mas pelo menos os dados de OCR ali é basicamente o  
**Luiz Morais:** depois o processo flor roda de novo.  
**Gustavo Akira Uekita:** OCR já roda o OC OC já é dentro do processo, então,  
**Luiz Morais:** Sol  
**Gustavo Akira Uekita:** mas o autoe equity não roda OCR depois. A o autoequity já consegue ter os dados de OCR tudo certinho dentro documento, porque o processo flow faz isso já bonitinho. É igual acontece para benefícios. O único problema, o R análisis é só para documentoscopia digital por enquanto. E então se você faz isso pro com run análisis, você vai ter os dados de OCR bonitinho. O problema você fez documentos copi digital de tabela, isso é custo porque é uma chamada pro Sera, é análise ou eles ainda vão chamar documentoscopia manager.  
   
 

### 00:24:20

   
**Gustavo Akira Uekita:** Eu até ten um exemplo aqui, pessoal, se vocês quiserem ver depois.  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** Mas eh cobrado para  
**Luiz Morais:** Acho que redundância e enxugar, né?  
**Gustavo Akira Uekita:** Exato. Eh, isso é um problema. Eh, que tipo assim, se a gente deixa custo dobrado, apesar de que realmente documentos  
**Luiz Morais:** Desculpa, tô mostrando minhas anotações aqui.  
**Gustavo Akira Uekita:** Ah, tranquilo, cara. Já eu conheço suas anotações quilométricas já. Mas o que vocês acham? Então, pessoal,  
**Luiz Morais:** tirar  
**Gustavo Akira Uekita:** a gente segue com processo, a gente segue com a construção de um processo flow só para fazer o OCR,  
**Luiz Morais:** aqui  
**Gustavo Akira Uekita:** salva o documento e e fala para Autofim buscar a partir daquele documento ou a gente  
**Luiz Morais:** aí. Aí ele vai ficar sempre vai executar o OCR nesse dessa forma,  
**Gustavo Akira Uekita:** faz Sim,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** por causa que aí o que que acontece? Eu vou fal, a gente fala assim para você, pr para alto fim, ó. Salvou o documento, beleza?  
   
 

### 00:25:24

   
**Gustavo Akira Uekita:** Tá lá em document, pega esse docida, para manda para fazer esse processo flow. A gente vai fazer um name específico para esse processo flow. E  
**Luiz Morais:** Mas, mas tem caso,  
**Gustavo Akira Uekita:** o  
**Luiz Morais:** tem fluxo em que ele não precisa ou não quer o OCR ou quer deixar para depois simplesmente ele pode pode então decidir se o processo flow ele vai querer o OCR ou não.  
**Gustavo Akira Uekita:** tem  
**Luiz Morais:** caso o processo for, o se ficar no processo for, mas eles decidirem se querem ou não, ou de repente eles se chamarem, pedirem depois deixar ele mais flexível  
**Gustavo Akira Uekita:** eh é que o processo flow em  
**Luiz Morais:** assim ou independência do  
**Gustavo Akira Uekita:** eh é que é que o processo flow a gente,  
**Luiz Morais:** processo  
**Gustavo Akira Uekita:** eu tô falando nele por causa que é uma questão de facilidade por causa que a gente já tem o passo de abstract de metadata. Ele já faz a parte de OCR e já faz a parte de salvar os dados de OCR no  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** documento.  
**Luiz Morais:** Isso é agora vai ter pode ter caso em que eles não precisam do ACR e vai fazer o ACR sem necessidade.  
**Gustavo Akira Uekita:** Processo flow não,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** por causa que aí eles chamariam voluntariamente processo flow.  
   
 

### 00:26:28

   
**Gustavo Akira Uekita:** Aí, por exemplo, eh, o processo flow não existe para documentos copia manager, eles fazem isso de forma separada. Então, se eles fossem fazer documentos copia manager sem o como acontece agora, funciona. Então, não teria impacto. A única questão seria mudar a forma como eles fazem o OCR em si, né? O único, a única mudança seria a na parte de fazer o CR, em vez de você chamar trusth, você chama documento flow, chamado, sei lá, a gente podia falar extract metadata, ã, n questões de nomes, para fazer  
**Luiz Morais:** Aí, enfim, eh, assim,  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** falando um pouco mais alto nível, seria eles não fazer o OCR diretamente, mas sim através do processo flow, né, e pegar o resultado.  
**Gustavo Akira Uekita:** Isso.  
**Luiz Morais:** Eu acho que isso tá mais alinhado com o DDD, óbvio, tá querendo forçar a questão do DDD, mas assim também já resolve o problema da redundância, né, e também da organização de contexto, melhorar do lado técnico, fica mais escalável, já se para outras coisas, né? Então, seria realmente eles não fazerem o processo flow e se impedirem para, desculpe, o OCR, se impedirem pro process OCR, já que já é o o contexto, o domínio que é dono dessa capacidade, digamos assim,  
   
 

### 00:27:47

   
**Henrique Luiz Sousa:** Tá. Eh,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** acho que de qualquer forma isso deveria entrar por por components, né?  
**Gustavo Akira Uekita:** Eh, sim. Não depende.  
**Luiz Morais:** É, vai mudar um pouquinho aí o fluxo.  
**Gustavo Akira Uekita:** É uma melhor é é uma melhoria do nosso  
**Luiz Morais:** É.  
**Henrique Luiz Sousa:** né? Ó,  
**Gustavo Akira Uekita:** sistema.  
**Henrique Luiz Sousa:** a gente essa melhoria e isso a gente tem que ter o foco que aqui em Trust a gente tá entregando coisas novas, componentes, integrações e tudo mais. Isso já é um recurso, uma é uma coisa que já tá implementada, que já foi entregue e que tá gerando problema, tá gerando problema na esteira. Essa análise tem que ser feita por core component. Core component fazer a sustentação disso. Agora, o ponto da melhoria de ajustar aí a a manager e o e tudo mais, isso a gente vai integrar a CAF, a certa. Quando a gente for integrar a certa, que a gente for desenhar o componente, aí acho que faz todo sentido a gente passar por uma revisão de experiência. E aí a gente redesenha isso, né? Ahã.  
   
 

### 00:28:54

   
**Henrique Luiz Sousa:** Quando a gente fez o release da documentoscopia manager, a gente estabeleceu que quem fosse chamar ela precisava colocar o documento em documents, precisava chamar OCR e precisava salvar o resultado do OCR em documents, né? Então, eh, se a Autofim não está fazendo isso, o processo hoje é que eles façam, sigam essas etapas para utilizar manager, senão é conhecido que vai ter problema. A, a gente não tá com planejamento de olhar para isso agora, a gente tá com o planejamento de fazer a a experiência lá dos dos comprovantes e fazer a integração da da certa também como segundo fornecedor de de documentoscopia. Então, nesse cenário, eh, é sempre procurarem procurarem vocês com problemas, abre um chamado paraa gente analisar. A gente não pode fazer análise sem chamado. Essa análise é é componente de quem faz, é cateló esse esse tema. E aí a gente vai entender a priorização lá em component, olhando pro tamanho do problema. Ah, nós estamos tendo X casos aqui que não estão passando na documentoscopia. Então o Lucas precisa fazer um mapeamento do impacto, reportar para paraa frente de de Cateló para que a gente direcione as iniciativas.  
**Gustavo Akira Uekita:** Ah, sim. Eh, beleza.  
   
 

### 00:30:24

   
**Gustavo Akira Uekita:** Eh, já o chamado já tá aberto, na verdade. Essa essa parte essa parte,  
**Henrique Luiz Sousa:** Já tá.  
**Gustavo Akira Uekita:** na verdade,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** esse chamado já desde ontem. Eh,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** eu tô tocando esse chamado só por causa que já tava tocando mesmo,  
**Henrique Luiz Sousa:** Já tava com contexto, né?  
**Gustavo Akira Uekita:** já tava com contexto, já meti bala. Eh, eu vou colocar logo no comentário os doos dois pontos, né? Autoequity tá fazendo dois duas coisas por causa disso, tá? Então são duas documentoscopias do mesmo lugar, mesmo documento. Eh, a gente não tem um end point para salvar os metadas de OCR. para eles fazerem essa esse essa parte.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Então, tecnicamente as be estavam de mãos  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** atadas  
**Henrique Luiz Sousa:** é por isso que a Autofim tá chamando a documentoscopia digital,  
**Gustavo Akira Uekita:** digital. Isso.  
**Henrique Luiz Sousa:** então.  
**Gustavo Akira Uekita:** Por isso que eu tô colocando tudo no mesmo no mesmo problema.  
   
 

### 00:31:18

   
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Então, tipo,  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** a BU tá de mão,  
**Henrique Luiz Sousa:** Tá,  
**Gustavo Akira Uekita:** a B1 tá de mãos atadas porque não tem o que fazer.  
**Henrique Luiz Sousa:** tá bom. Tá. É, então esse esse caso tem que vai precisrar lá em componentes mesmo. A gente precisa mapear o os o quanto a gente tá gastando com documentoscopia digital por conta desse problema paraa gente conduzir a solução lá, tá?  
**Gustavo Akira Uekita:** Não. Beleza. Eu vou colocar então tudo isso lá no na nos comentários do daquele  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** daquele chamada. Vou colocar,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** eu vou escrever tudo certinho pro time de passar pro time de componentes.  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** Beleza?  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Aí eu vou falar paraa Adriele e pro Vinícius que a gente o time de compon vai tocar a partir de agora e que eh possivelmente depois  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** das melhorias que depois de uma certa priorização, quando eles forem fazer aí vai dar tudo certo.  
   
 

### 00:32:14

   
**Gustavo Akira Uekita:** Mas até lá vai ter esses problemas que eles estão  
**Henrique Luiz Sousa:** Tá bom, tá bom, tá bom. Eh,  
**Gustavo Akira Uekita:** tendo.  
**Henrique Luiz Sousa:** aí já vale eh, se você quiser me adicionar nessa nessa thread com eles,  
**Gustavo Akira Uekita:** Hum.  
**Henrique Luiz Sousa:** eu já dou já dou um pouquinho de contexto também, mas a gente precisa priorizar lá em components, né? Isso não não é não está dentro do do nosso escopo de atuação. Eh, é um pouquinho conflitante, né? Ele tá dentro da nossa aplicação, mas a gente acaba que tem contextos divididos aqui dentro. Então, eh, mas a gente vai tratando isso.  
**Gustavo Akira Uekita:** confuso.  
**Henrique Luiz Sousa:** É, né?  
**Gustavo Akira Uekita:** É que na minha cabeça é na minha cabeça muita coisa funcionava, né? Mas na minha cabeça melhorias tecnicamente eram nossas, eram mais relacionados a,  
**Henrique Luiz Sousa:** Ah,  
**Gustavo Akira Uekita:** por exemplo, ah, será as atualizações de SDK,  
**Henrique Luiz Sousa:** hum.  
**Gustavo Akira Uekita:** etc. Ia ficar para cá até ali,  
**Henrique Luiz Sousa:** Ah, tá.  
**Gustavo Akira Uekita:** ó.  
**Henrique Luiz Sousa:** Eh, a gente pensa meio assim, por que que isso tá chegando até mim?  
   
 

### 00:33:12

   
**Henrique Luiz Sousa:** Ah, tá chegando porque tá tendo problema na esteira. Opa, Cateló,  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** entendeu? Ah, por que por que que isso tá chegando para mim? Ah, não. É, é um recurso novo que a gente precisa habilitar, né? Ah, não, beleza. Eh,  
**Luiz Morais:** Bom,  
**Henrique Luiz Sousa:** faz sentido.  
**Luiz Morais:** bom conceito.  
**Henrique Luiz Sousa:** Tá com a gente.  
**Luiz Morais:** Gostei dessa aí como ele bem mais claro agora pra  
**Henrique Luiz Sousa:** É, é,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** gente  
**Henrique Luiz Sousa:** acho que isso pode ajudar um pouquinho mais a gente entender, mas é o, é sempre olhar o porquê, né?  
**Luiz Morais:** é  
**Henrique Luiz Sousa:** Ah, sei lá. É,  
**Luiz Morais:** corte  
**Henrique Luiz Sousa:** tá tendo erro na esteira de benefícios,  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** cara. É cató, né?  
**Luiz Morais:** se é no uso da coisa é mais suporte lá ó, né? Mas se é na estrutura da coisa, se tem que mudar a coisa,  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** criar uma coisa nova ou é mais estrutural, é mais com a gente, né?  
   
 

### 00:33:58

   
**Henrique Luiz Sousa:** e gente, o time de Cateló nasceu, né, para blindar a gente aqui em trust de atendimentos e de coisas que tiram a gente do nosso planejamento. Então, a gente precisa eh sempre direcionar para eles, né? E aí, se vocês tiverem dúvida, me pergunta, ó, esse aqui é catelol ou não? Mas esse essa essa pergunta do porqu acho que vai ajudar bastante, mas a gente direciona para lá para que a gente consiga focar em atender a esteira de auto e habilitar  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** recursos novos. Boa. E aí vale registrar já também no lá no chamado Aquira essa esse essa discussão que nós tivemos no pré dele aqui para para já agregar para eles também. Fala aí, Gui.  
**Guilherme Malinski:** Você vai comentar aqui, ô Luiz, desse assunto eu ia trocar. Se quiser pode reagir.  
**Luiz Morais:** Tu vai entrar com outro assunto já?  
**Guilherme Malinski:** É,  
**Luiz Morais:** É o mesmo?  
**Guilherme Malinski:** se quiser pode falar com vontade.  
**Luiz Morais:** Então é no mesmo assunto.  
**Henrique Luiz Sousa:** Qu  
**Luiz Morais:** Eu sei que a dele já tá se estendendo, mas eu vou ser rápido só enquanto a gente tá com ele.  
   
 

### 00:35:03

   
**Luiz Morais:** Eh, na questão da documentoscopia manager, né? Eu sei que ela foi pensada para ser, pelo que eu entendo, para ser mais flexível, né? eles decidirem o que querem, quando querem, mas me parece que a orquestração disso, cada um tá orquestrando de uma forma e acaba perdendo o controle.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** Eh, e a gente deixa de controlar coisas importantes como redundância, etc. Talvez se sentido, né, a gente pensar em criar uma orquestração única para a doutoscopia manager e eles não mais orquestrarem cada um do seu modo, mas se impedirem essa orquestração para fazer tal coisa e na hora que eles querem, mas sempre essa orquestação controlar tudo, porque aí ela mesmo garante que não vai ter redundância e outros critérios importantes técnicos  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** também. Beš.  
**Henrique Luiz Sousa:** Boa. Eu eu acho que faz sentido sim e acho que esse tema deveria entrar junto com a com o segundo fornecedor de documentoscopia que a gente vai adicionar. E aí, nesse momento que a gente tiver já olhando paraa experiência, a gente vai precisar sim conectar a documentoscopia manager com a ingestão,  
**Gustavo Akira Uekita:** Ah.  
**Henrique Luiz Sousa:** que é que hoje é um um débito técnico que nós temos, né?  
   
 

### 00:36:16

   
**Henrique Luiz Sousa:** não tem essa conexão e aí quem for fazer a ingestão já vai poder utilizar automaticamente a manager. Aí a gente pode até seguir uma linha com process, algo semelhante ao que a gente já tem lá na na digital, mas eh é um tema que vale sim a gente incluir junto com a próxima entrega, com o próximo  
**Gustavo Akira Uekita:** Eu acho que a gente já pode ir pensando,  
**Henrique Luiz Sousa:** documentoscopia.  
**Gustavo Akira Uekita:** na verdade,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** por causa que a a CAF que a gente tá já fazendo a implementação agora, ela é uma documentoscopia menos. Então ainda a gente já tem dificuldade lá de fazer a gente a gente ter fazer essa orquestração e  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** também a a gente já pode ir pensando, né?  
**Henrique Luiz Sousa:** Boa.  
**Luiz Morais:** De repente aí depois do do projeto CAF,  
**Guilherme Malinski:** Boa.  
**Luiz Morais:** se Henrique concordar já jogar isso daí, porque É bom que ajuda a organizar, né? Senão as coisas vão saindo muito e ao controle, vai ficando muito débito técnico e depois a gente vai ter que atacar esse, gastar muita energia atacando esses débitos técnicos. Yeah.  
**Gustavo Akira Uekita:** Mas a gente pode pensar  
**Henrique Luiz Sousa:** Оa.  
   
 

### 00:37:24

   
**Gustavo Akira Uekita:** depois.  
**Guilherme Malinski:** Aí, só para tirar uma dúvida, eh, Henrique,  
**Henrique Luiz Sousa:** Угуm.  
**Guilherme Malinski:** eu tô criando aqui as os épicos que tem que fazer lá do PI Planning. E aí, só para tirar uma dúvida, esse pra gente implementar a certa, eu posso criar dentro daquele solução adicional de documentoscopia e usar apenas esse épico para definir que a gente implementou o fornecedor. E aí eu pensei em criar mais dois épicos dentro do verify lá, um para renda e um paraa residência na construção das telas só. Você acha que faz sentido? Ah, eu teria que criar mais um,  
**Henrique Luiz Sousa:** Ah,  
**Guilherme Malinski:** na verdade, para revisão de documentoscopia também.  
**Henrique Luiz Sousa:** tá. Eh, eu não consegui, eu eu me perdi no no raciocínio com a sua com a parte a primeira parte da pergunta do do de adicionar na segunda solução  
**Gustavo Akira Uekita:** Ah.  
**Guilherme Malinski:** Tá,  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** ali,  
**Guilherme Malinski:** eu eu que eu tô criando os épicos aqui para PI Planing lá que tem que criar aqui pro time de  
**Henrique Luiz Sousa:** tá?  
**Guilherme Malinski:** PPMA.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** E aí eu eu crio apenas um épico dentro ali da solução adicional de documentoscop de documentoscopia para caracterizar o nosso esforço de implementar o fornecedor,  
   
 

### 00:38:27

   
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** certo? Pode ser naquele é naquela iniciativa mesmo ou você vem colocando em outro lugar.  
**Henrique Luiz Sousa:** Uhum. Não, pode é lá. Pode ser lá mesmo. Eh, vocês acham que vão que a gente vai precisar de um de implementação e ajuste pro orquestrador também? ou aí perguntando pro a Kira Luiz e Thiago é isso.  
**Luiz Morais:** tá falando já dessa orquestação que a gente tava falando aí de  
**Henrique Luiz Sousa:** Pensando nessa orquestração dos dois fornecedores,  
**Luiz Morais:** daoscopia.  
**Henrique Luiz Sousa:** a gente vai precisar adaptar também paraa documentoscopia.  
**Luiz Morais:** Me desculpe,  
**Henrique Luiz Sousa:** Sim,  
**Luiz Morais:** você tá falando do orquestrador de providers ou do orquestrador de de  
**Henrique Luiz Sousa:** de providers. É,  
**Luiz Morais:** documentoscopia menos.  
**Henrique Luiz Sousa:** não, de providers.  
**Luiz Morais:** A gente precisa fazer alguns ajustes mínimos, por exemplo, ele controla os vendors, eles só tem ceras único, mas a gente fez de uma forma estrutural, escalável, que era para ir adicionando novos providers,  
**Henrique Luiz Sousa:** Uhum. Tá.  
**Luiz Morais:** mas não é para ser coisa grande, é estrutural,  
**Gustavo Akira Uekita:** Eh,  
   
 

### 00:39:28

   
**Henrique Luiz Sousa:** É para ser menor dessa vez.  
**Gustavo Akira Uekita:** eh, na parte de orquestrador,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** sim. eh na parte da própria documentoscopia da própria documentoscopia em si,  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** eh se for para fazer, por exemplo, da digital para manager, alguma coisa nesse sentido,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** vai ter que fazer uma, vai ter que fazer uma mudança até aqui  
**Henrique Luiz Sousa:** Hum. Tá.  
**Gustavo Akira Uekita:** substancial.  
**Henrique Luiz Sousa:** Não, a digital a gente eh entende que vai ser só para benefícios e o time de fraude não quer usar para mais nada, então não teria entre elas, não. Eh, respondendo para você, Gui, então eu acho que a gente pode separar em dois como como nós podemos ter dois entregáveis ou até ou até mais, né? Mas acho que poderia separar em dois por enquanto, que seria um para para essa paraa inclusão da certa como segundo fornecedor de documentoscopia e um segundo pro para  
**Guilherme Malinski:** Tá,  
**Henrique Luiz Sousa:** orquestração de providers, semelhante ao que a gente fez em  
**Guilherme Malinski:** tá, tá bom.  
**Henrique Luiz Sousa:** biometria.  
**Guilherme Malinski:** E aí depois eu abro mais dois dentro lá do verify para caracterizar o componente de renda e residência, certo? que por mais que vai ser uma,  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** enfim, é uma é uma é um fornecedor que coleta os dois tipos de documento, mas provavelmente vai ter uma diferenciação de uma tela para outra, alguma coisa do tipo. Então já deve ter um separado, tá bom? Não, fechou. Valeu. Obrigado.  
   
 

### A transcrição foi encerrada após 00:41:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
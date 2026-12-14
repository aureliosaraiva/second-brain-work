# ð Observações  

 abr. 28, 2026

## Aurelio / Carol

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com)

Anexos [Aurelio / Carol](https://calendar.google.com/calendar/event?eid=MGpidmIxMDh1a25nbjBjY3JxOHVodnBjaHQgY2Fyb2xpbmEuZ2FuY2V2QGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?usp=drive_web&tab=t.qqxyzhendg4e) 

  
  

### Resumo

Discussão de arquitetura focada no mapeamento de intenções e na complexidade operacional de agentes conversacionais autônomos.  
  
**Arquitetura de Agentes Conversacionais**  
O foco mudou para a intenção do usuário em sistemas não lineares. Decidiu-se implementar múltiplos agentes orquestrados para gerenciar a complexidade do fluxo.  
  
**Mapeamento de Intenções e Jornada**  
Definiu-se a necessidade de distinguir entre as etapas da jornada do cliente. A arquitetura deve processar informações recebidas em ordens variadas com flexibilidade.  
  
**Padronização de Entidades e Assets**  
A nova arquitetura estabeleceu CPF e bem como entidades únicas. O sistema deve garantir a persistência de dados independentemente do canal utilizado.

  
  

### Próximas etapas

  - \[Carolina Gancev\] Enviar Mapa: Enviar o mapa de intenções construído com Decker. Compartilhar o documento para fornecer contexto sobre intenções de clientes.
  - \[Aurelio Saraiva\] Gerar Exemplo: Tentar gerar um exemplo utilizando o fluxo caótico. Usar o mapa de intenções fornecido para análise.

  
  

### Detalhes

  - **Discussão sobre a Captação de Informações Não Lineares e a Intenção do Usuário**: Carolina Gancev levantou o desafio de captar informações de maneira não linear, referindo-se a um "sistema caótico" onde os dados são liberados pelo usuário conforme o desenrolar da conversa. A discussão focou em como o design de agentes conversacionais deve se concentrar na "intenção" do usuário (como contratar um crédito ou tirar uma dúvida) em vez de apenas nas tarefas. O trabalho de design envolve mapear essas intenções e traduzi-las em respostas do agente, permitindo que ele gere uma proposta sem necessariamente fazer todas as perguntas, desde que tenha contexto suficiente ([00:00:59](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.vu1s19l8o2kx)).
  - **Conclusão sobre a Arquitetura e a Camada do Agente Conversacional**: Aurelio Saraiva afirmou que a arquitetura de design existente ("o novo Autoact") já resolve o problema da não-linearidade no fluxo ([00:00:59](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.vu1s19l8o2kx)). A complexidade reside na criação e gerenciamento da "camada do agente", que é responsável por mapear a intenção, extrair valores e persistir informações nas APIs até que o mínimo necessário para avançar com uma proposta seja alcançado ([00:02:04](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.a13le8dvnnhh)). A definição dessa camada é o desafio principal a ser resolvido ([00:02:51](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.rnau3pmkxy1)).
  - **Desenvolvimento da Camada do Agente e Mapeamento de Intenções**: Carolina Gancev mencionou o trabalho com o time de Auto Equity para mapear as intenções dos clientes com base em conversas passadas, gerando um mapa de intenções com formas de melhor responder a cada uma. O desafio central é criar agentes eficientes que usem \*prompts\* e bases de conhecimento de forma mista para evitar \*prompts\* muito extensos, e Aurelio Saraiva concordou que a arquitetura precisa definir essa camada ([00:02:51](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.rnau3pmkxy1)). A necessidade de múltiplos agentes (para conversação, proposta, negociação) foi sugerida por Carolina Gancev, dada a complexidade do processo de aquisição ([00:03:39](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.3ikliwn5g6lj)).
  - **Distinção entre Etapas da Jornada do Cliente e Agentes Necessários**: Aurelio Saraiva destacou a diferença entre a jornada de aquisição (que lida com \*lead form\*) e o processo de contratação em si (da PQ até o desembolso), que a modernização está cobrando ([00:03:39](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.3ikliwn5g6lj)). Ambos concordaram que o processo de crédito não é uma coisa só, existindo pelo menos três momentos distintos: aquisição, contratação (jornada do cliente) e pós-originação, sendo que o pós-originação se quebra em diferentes grupos (adimplentes e inadimplentes por faixa de atraso). Carolina Gancev sugeriu que existem cerca de cinco etapas, reforçando a necessidade de múltiplos agentes para lidar com a complexidade ([00:05:32](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.1c9ezoydmw2)).
  - **\*\*Análise da Arquitetura do Novo Auto Equity e o Conceito de \*Asset\*\*\***: Aurelio Saraiva reforçou que a arquitetura do novo Auto Equity foi desenvolvida sem preocupação com o canal de aquisição, focando em garantir os pré-requisitos mínimos, como ter uma \*person\* (pessoa) e informações sobre o \*asset\* (bem) ([00:06:14](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.1iyg9gnr27cs)). Discutiu-se o conceito de \*asset\*, onde no modelo antigo um CPF poderia ter múltiplos \*assets\* mesmo que o veículo fosse o mesmo, mas na nova arquitetura, um \*asset\* (com placa única) se relaciona com "n pessoas" ([00:07:05](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.80yayws8j29s)). Aurelio Saraiva esclareceu que CPF e \*Asset\* são entidades únicas e não duplicadas no novo modelo ([00:07:59](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.7enjogmbi8dq)).
  - **Flexibilidade da Ordem de Execução das Etapas e Desafio do Caos Conversacional**: Aurelio Saraiva explicou que, dentro do fluxo de contratação, a pessoa pode trocar de canal (WhatsApp para web e vice-versa) mantendo o mesmo estado da proposta, e a ordem de envio de documentos (como biometria, RG, chave Pix) pode ser flexível, sendo os pré-requisitos de emissão de contrato definidos pelo orquestrador ([00:09:36](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.9ndxooihaz0f)). Carolina Gancev, citando boas práticas de usabilidade, alertou que mandar muitas solicitações de uma vez normalmente não funciona ([00:10:29](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.jflxawl3lr4x)). O principal desafio está na camada do agente, que deve lidar com o "caos" de receber informações em qualquer ordem, intercaladas com perguntas e mudanças no valor do empréstimo ([00:11:21](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.ml5zqli1h1nn)).
  - **Próximos Passos e Contexto do Mapa de Intenções**: Carolina Gancev se comprometeu a enviar a Aurelio Saraiva o mapa de intenções que construiu com o Decker, destacando que o contexto desse mapa é o convencimento e a venda, e não apenas a coleta de informações ([00:12:04](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.4h3l7he1huh9)). Eles concordaram que o grande desafio é a arquitetura da camada de agentes, que deve ser quebrada em vários agentes com um orquestrador, e pretendem discutir o assunto mais tarde ([00:12:58](https://docs.google.com/document/d/19PQB7ig-D-tnyeXtTlS12GPbPrZfnpKEw98XRbcFHXE/edit?ouid=108913238464406425154#heading=h.w74rjsposvs5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=bQqqukHUy6lVur6mGXiMDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de abr. de 2026

## Aurelio / Carol - Transcrição

### 00:00:00

   
**Carolina Gancev:** que eu vou precisar pedir, elas não são, elas não vão ser lineares. Eh, o a gente vai pedir conforme o desenrolar da conversa e conforme a pessoa vai liberando as informações. Ali vai ter informação que a gente nem vai precisar pedir porque a pessoa já falou numa fala corriqueira. Então, acho que esse é um ponto. Como que a gente faz para captar todas essas informações de maneira não linear? Por isso o o sistema caótico aqui que ele menciona, né?  
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** Eh, porque a gente vai est ao longo do mistério captando essas informações. A, o que eu tenho estudado sobre isso, o trabalho de agentes conversacionais,  
**Aurelio Saraiva:** Угуm.  
**Carolina Gancev:** principalmente trabalho de design com agentes conversacionais, é que o design ele passa a trabalhar com a intenção da pessoa usuária. Então, hoje a gente fala muito de tarefa. Qual é a tarefa que a pessoa vai realizar? Porque a gente tem uma interface gráfica que existe um affordance e a pessoa precisa trabalhar nessa interface gráfica. Quando eu tô falando de chat e conversação, na verdade eu tô falando, a pessoa o que ela tá depositando naquela conversa é uma intenção.  
   
 

### 00:00:59

   
**Carolina Gancev:** Eu tenho a intenção de contratar um crédito, eu tenho a intenção de tirar uma dúvida, eu tenho a intenção de resolver o meu minha fricção, meu problema. Então eu o o trabalho de design é mapear essas intenções, o que está por trás quando a pessoa está mandando uma mensagem. E a gente traduzir essas intenções em respostas do agente conversacional. Então, eu tenho que entender primeiro quais são as informações que eu preciso para gerar uma proposta e quais são as intenções que a pessoa vai ter desse chat. E aí eu faço um cruzamento das duas coisas, porque aí eu vou conseguir dizer pro agente quando tá suficiente para dar uma  
**Aurelio Saraiva:** Uhum.  
**Carolina Gancev:** proposta. E às vezes ele não vai precisar fazer todas as perguntas porque ele tem o contexto geral, entendeu? F  
**Aurelio Saraiva:** Não, não. Sim, sim. Ficou, ficou bem claro, né? Eh, eu já, eu já,  
**Carolina Gancev:** claro.  
**Aurelio Saraiva:** eu já imaginava algo nesse, nesse sentido aí, né? D dessa forma, tá? Eh, no geral, eh, pelo que eu na na assim na conversa, eu entendo que a o design de arquitetura que a gente fez aqui resolve esse problema aí, tá?  
   
 

### 00:02:04

   
**Aurelio Saraiva:** Eh,  
**Carolina Gancev:** Você diz do novo autoe equity,  
**Aurelio Saraiva:** só que o o novo Autoact,  
**Carolina Gancev:** por exemplo.  
**Aurelio Saraiva:** tá? Então, assim, a gente trabalha com esse processo aí,  
**Carolina Gancev:** Pronto.  
**Aurelio Saraiva:** né? Eh, porque assim, a complexidade não tá na no na arquitetura. Nesse caso aqui, a complexidade para mim tá num agente, né? é ele que vai ter que lidar.  
**Carolina Gancev:** É no  
**Aurelio Saraiva:** E essa camada e essa e essa camada do agente, essa camada do agente não não existe.  
**Carolina Gancev:** prompt.  
**Aurelio Saraiva:** Alguém tem que criar ela, né? Que toda essa interação aí prompt eh eh mapear a intenção, extrair os valores, né?  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** E e persistindo, por exemplo, valor a valor nas IPIs, né? Até eu ter o mínimo de informação necessária para conseguir para conseguir avançar com a proposta com  
**Carolina Gancev:** Isso.  
**Aurelio Saraiva:** cliente, né? Então, eh, então me parece que eh dentro do que a gente olhou aqui não é um problema.  
   
 

### 00:02:51

   
**Aurelio Saraiva:** Problema maior é a gente eh definir essa camada do agente para resolver esse ponto aí,  
**Carolina Gancev:** Ah,  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** é, eu acho que deve ter bastante aprendizado já.  
**Aurelio Saraiva:** Porque o fluxo não é linear, né? Aqui,  
**Carolina Gancev:** É, ele não é linear ali na EI Factor,  
**Aurelio Saraiva:** né?  
**Carolina Gancev:** principalmente no squad de sales que o Decker tá tocando, provavelmente tem bastante aprendizado. Eu rodei com ele, eu ten umas três semanas já, eu rodei com ele uma documentação sobre as intenções dos clientes. Então, ele me deu, ele deu na minha mão uma base de conversas eh dos dos clientes de autoequity.  
**Aurelio Saraiva:** Угу.  
**Carolina Gancev:** E com essa base eu usei o cork para fazer uma análise das intenções dos clientes. Então eu peguei essa base e eu transformei num mapa de intenções e eu entreguei para ele um documento que tinha até uma tabela assim com 10 linhas paraa intenção tal, melhor forma de responder, intenção tal, melhor forma de responder. Acho que esse esse trabalho ele é a parte fácil de fazer, principalmente com as automações que a gente tem agora.  
**Aurelio Saraiva:** Угу.  
   
 

### 00:03:39

   
**Carolina Gancev:** O que é difícil é justamente você falou do lado de vocês essa camada de agentes e e a inteligência desses agentes, porque a gente precisa ter um prompt eficiente que consiga responder a intenção do cliente, que não seja grande, mas ao mesmo tempo a gente precisa dar muito contexto para esse prompt. Então, o que o Decker me falou é que ele tava trabalhando numa mistura entre prompt e base de conhecimento. E aí,  
**Aurelio Saraiva:** Угуm.  
**Carolina Gancev:** dependendo do contexto, eh, a gente ia pra base de conhecimento, dependendo do contexto, a gente usava o prompt para não fazer um promptão grande. Então, deve ter alguns aprendizados ali sobre como arquitetar essa camada. Eu imagino que para aquisição a gente vai precisar de mais de um agente, porque vai, a gente tem o agente que conversa aí vai ter o agente que faz a proposta, o a gente que negocia a proposta, porque eu acho que não vai caber tudo num agente  
**Aurelio Saraiva:** É, então é porque a gente tem inclusive tem dois momentos,  
**Carolina Gancev:** só.  
**Aurelio Saraiva:** né? Eh, tipo, quando a gente tá falando da jornada de Autoe que tá tocando a a modernização, né, a gente tá falando da PQ até a etapa de desembolso em si.  
   
 

### 00:04:41

   
**Aurelio Saraiva:** Ele ela não ela não lida com ela não pega aquisição,  
**Carolina Gancev:** Não pega a aquisição.  
**Aurelio Saraiva:** não tem lead form. Então se for analisar o leit  
**Carolina Gancev:** O time de acquisition tá fazendo o time dequisition fez um agente de criação  
**Aurelio Saraiva:** formi fez o jeito de criação de  
**Carolina Gancev:** de lead.  
**Aurelio Saraiva:** leite, né? Só que beleza. Aí isso vai lá pr para aquisi né? uma vez que aquisiu definiu qual que é o lead completo ali,  
**Carolina Gancev:** Угу.  
**Aurelio Saraiva:** né? Eh, ele vai mandar para pra arquitetura aqui com tudo pronto já. Ou seja, eu já vou receber qual que é o veículo da pessoa, qual que é quem é a pessoa, né? Eh, e ele vai criar uma solicitação e ele começa a entrar no fluxo, o fluxo nosso aqui, né? Então, assim,  
**Carolina Gancev:** Угу.  
**Aurelio Saraiva:** são são dois momentos, né? Até esse é um ponto bem interessante pra gente abordar, porque as pessoas acham que tudo é uma coisa só, né? Assim, a gente tem três momentos que acreditas,  
   
 

### 00:05:32

   
**Carolina Gancev:** É, não é?  
**Aurelio Saraiva:** né? Eh, a gente tem um momento de aquisição, a gente tem o momento da jornada do cliente,  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** que é de contratação em si, e eu tenho um momento pós pós orinação, ou seja, eu tenho três grupos muito distintos, né, de inclusive de agentes e de processos,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** né,  
**Carolina Gancev:** e o pós originação ele ainda se quebra, né?  
**Aurelio Saraiva:** quebra várias  
**Carolina Gancev:** Porque no pós-originação eu tenho adimplantes e na adimplantes. Então o tratamento para adimplantes é um tratamento para implantes é outro. E se você quiser mais profundidade você ainda quebra mais os inadines por faixa de atraso, porque o tratamento que você dá para as pessoas de acordo com a faixa de atraso,  
**Aurelio Saraiva:** Sim,  
**Carolina Gancev:** ele é diferente. Então é é são são mais,  
**Aurelio Saraiva:** sim,  
**Carolina Gancev:** eu colocaria que são umas cinco etapas, não só três, né? Eu acho que tem cinco,  
**Aurelio Saraiva:** sim, sim.  
**Carolina Gancev:** dependendo do estado da pessoa.  
**Aurelio Saraiva:** Bem, bem,  
   
 

### 00:06:14

   
**Carolina Gancev:** Por isso que eu falo que são,  
**Aurelio Saraiva:** bem.  
**Carolina Gancev:** eu acho que são vários agentes, entendeu?  
**Aurelio Saraiva:** Sim. É. E assim, e o a arquitetura que a gente fez da Nobel AutoCT, né?  
**Carolina Gancev:** Угу.  
**Aurelio Saraiva:** Não importa, a gente não se preocupou com canal de aquisição. Para mim não eh não me importa se o lead vem via leador, se vem via BTP, se vem via mobile, por exemplo, ou se a gente criou manualmente um monte de propostas e enviou pro cliente, né? Ou seja, eu tenho modelo de contratação, eu tenho os pré-requisito. Pré-requisito é eu preciso de uma pessoa, de uma person. Então, alguém tem que criar uma peça, seja aquisition ou seja mobou seja o agente, alguém tem que criar um o asset, tem que coletar o mínimo de informação do asset, né? Ou seja, o agente ou lead form, né? Ou qualquer um. Uma vez que eu tenho esse pré-requisito, eu consigo analisar PQ e aí sim ele avança para pra parte de propostas em si,  
**Carolina Gancev:** A,  
   
 

### 00:07:05

   
**Aurelio Saraiva:** né?  
**Carolina Gancev:** deixa eu te fazer uma pergunta. Você falou de criar o asset para eu tenho um CPFN assets ou é um CPF, um asset? Como é que tá  
**Aurelio Saraiva:** Eh,  
**Carolina Gancev:** isso?  
**Aurelio Saraiva:** eu tenho um CPF, tá? Hoje e dentro do modelo que existe na Acreditas, eh, até na nos produtos atual, eh, eu tenho um CPF, eu tenho um asset. Se aquela, se aquela mesma pessoa, ela solicitou 10, 10 simulações de ali, eu tenho 10 assetes diferentes para mesma pessoa mesmo.  
**Carolina Gancev:** Ah, então é um CPFNAS.  
**Aurelio Saraiva:** Isso mesmo que o mesmo que a placa do carro seja a mesma,  
**Carolina Gancev:** Tá.  
**Aurelio Saraiva:** tá? Porém, na nova arquitetura de de Autoec que a gente tá desenvolvendo, esse modelo já não já não é assim. Ou seja, uma vez que eu cadastrei uma placa, eu tenho um asset para n pessoas.  
**Carolina Gancev:** É o contrário.  
**Aurelio Saraiva:** É o contrário. Ou seja,  
**Carolina Gancev:** Mas  
**Aurelio Saraiva:** eu ten eu assim porque assim, CPF,  
**Carolina Gancev:** pessoa  
   
 

### 00:07:59

   
**Aurelio Saraiva:** CPF é uma pessoa única baseada no CPF. Eu não duplico. Asset, a mesma coisa.  
**Carolina Gancev:** sim.  
**Aurelio Saraiva:** Uma vez que eu tenho Acer com uma a uma a placa do carro da pessoa, ele é um er único ele acreditas, né?  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** Eu não duplico ele hoje como como acontece na nas estruturas,  
**Carolina Gancev:** Ah, tá bom.  
**Aurelio Saraiva:** tá?  
**Carolina Gancev:** Não,  
**Aurelio Saraiva:** Então, eh,  
**Carolina Gancev:** mas o meu a minha preocupação é Não,  
**Aurelio Saraiva:** se a pessoa volta, eu consigo reaproveitar essa informação. Hoje eu não  
**Carolina Gancev:** beleza, entendi.  
**Aurelio Saraiva:** consigo  
**Carolina Gancev:** Mas se a pessoa tem um carro e uma casa, eu consigo fazer essa esse cruzamento? Tipo dois aços distintos.  
**Aurelio Saraiva:** isso. É que aí eu tenho dois, duas distinção, né?  
**Carolina Gancev:** Ah,  
**Aurelio Saraiva:** Eu tenho eu tenho veículo único,  
**Carolina Gancev:** tá bom.  
**Aurelio Saraiva:** né? E móvel único,  
**Carolina Gancev:** e móvel único.  
**Aurelio Saraiva:** né?  
   
 

### 00:08:36

   
**Carolina Gancev:** Tá,  
**Aurelio Saraiva:** Tá? Ou eu posso ter outros bens aí,  
**Carolina Gancev:** entendi.  
**Aurelio Saraiva:** são únicos também. Eu só preciso de uma chave única para identificar eles, né?  
**Carolina Gancev:** É, eu vou precisar sair eh daqui 5 minutos para resolver a teta do consignado lá, mas a gente precisa levar algum material hoje à tarde. Eu não tava com isso no radar.  
**Aurelio Saraiva:** É, então não sei. Eh, eu tava fazendo material que até vou compartilhar com você aqui. O meu a Claudinha aqui trabalhando. Eh, tipo, eu tava trabalhando aqui, depois eu posso te mandar aqui, né? Mas que assim, eu tenho aquisição, né,  
**Carolina Gancev:** Sim.  
**Aurelio Saraiva:** que são coisas diferentes de processo de contratação, tava trabalhando, né,  
**Carolina Gancev:** Mhm.  
**Aurelio Saraiva:** mas pro fluxo que o que o FCAN tinha pedido, né, eu tinha trazido aqui, por exemplo, as etapas, né, em si, né, ou seja,  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** a pessoa ela pode continuar um fluxo, ela pode no WhatsApp hoje, tá? Eh,  
**Carolina Gancev:** Uhum.  
   
 

### 00:09:36

   
**Aurelio Saraiva:** simplemente ela pode trocar para um fluxo na web e depois voltar pro WhatsApp. sabe, tranquilamente. E o estado da proposta dela é exatamente o mesmo.  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** Ela não vai repetir processos dentro do dentro da jornada, tá?  
**Carolina Gancev:** Sim.  
**Aurelio Saraiva:** Eh, a gente consegue garantir esse estado aqui.  
**Carolina Gancev:** Entendi. É, mas mesmo aí no seu na sua no seu desenho,  
**Aurelio Saraiva:** E aí isso aqui ele tá pensando uma  
**Carolina Gancev:** tá tá pensando numa linearidade,  
**Aurelio Saraiva:** linearidade,  
**Carolina Gancev:** né?  
**Aurelio Saraiva:** porque assim, alguém tem que definir quem que vai definir essa linealidade, sabe? Nesse ponto é o frontend que decide, tá? Eh, talvez nessa etapa aqui, eh, o que que acontece, tá? Eh, aqui eu só dei um exemplo aqui, tá? Eu posso mandar uma mensagem de chat para pessoa com tudo ao mesmo tempo, se eu quiser. Olha só, tá aqui o link da biometria,  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** tá aqui o link da foto, me manda o RG, me manda a chave Pix, né?  
   
 

### 00:10:29

   
**Aurelio Saraiva:** E me manda a ordem que você quiser,  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** sabe?  
**Carolina Gancev:** Isso normalmente não funciona,  
**Aurelio Saraiva:** E ah não,  
**Carolina Gancev:** tá? Eh,  
**Aurelio Saraiva:** não,  
**Carolina Gancev:** boas práticas de usabil Não, assim, eu tô só trazendo boas práticas de usabilidade.  
**Aurelio Saraiva:** assim,  
**Carolina Gancev:** Ideal é uma é mandar uma coisa por vez, porque a pessoa ela esquece o que ela tem que  
**Aurelio Saraiva:** ah sim.  
**Carolina Gancev:** fazer.  
**Aurelio Saraiva:** Mas assim, eu posso mandar tudo ao mesmo tempo se eu quiser e assim, tanto faz a ordem que ela executa, sabe?  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** Eh, o que eu tenho é são eh eu tenho pré-requisitos definidos pelo orquestrador do tipo,  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** eu não posso emitir um contrato se eu não tiver algumas etapas concluídas antes, né?  
**Carolina Gancev:** Mhm.  
**Aurelio Saraiva:** Então assim, isso eu tenho, mas documentoscopia, biometria, documento de renda,  
**Carolina Gancev:** A ordem varia,  
**Aurelio Saraiva:** pixel, assim,  
**Carolina Gancev:** né?  
**Aurelio Saraiva:** o agente ele pode ter até até ter uma inteligência e mudar essa ordem dinamicamente por cliente, fazendo vários testes AB e ver o que que faz sentido ou não,  
   
 

### 00:11:21

   
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** tá? O que que o que que talvez a gente precisa estressar aqui,  
**Carolina Gancev:** Sim.  
**Aurelio Saraiva:** tá? Eh, é respons. A pessoa mandou um Pix, depois mandou o nome dela, depois mandou o telefone, depois mandou o documento de de RG, depois mandou o documento do carro, depois botou o documento do dela novamente. Ou seja,  
**Carolina Gancev:** Depois fez uma pergunta,  
**Aurelio Saraiva:** eu tenho uma depois fez uma pergunta.  
**Carolina Gancev:** tirou uma dúvida, depois voltou e mudou o valor do empréstimo.  
**Aurelio Saraiva:** Sim, sim.  
**Carolina Gancev:** É isso que vai acontecer,  
**Aurelio Saraiva:** No geral, no geral eu entendo que assim, a arquitetura tá preparada para isso, tá? Porque assim,  
**Carolina Gancev:** tá?  
**Aurelio Saraiva:** só precisa ir armazenando. A dificuldade para mim aqui tá na eh no no time de afect, como é que eles vão curtir o agente para capturar isso,  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** né? e mandar essa mandar essas  
**Carolina Gancev:** esse é o desafio mesmo. Sim, esse é o maior desafio, eu acho.  
   
 

### 00:12:04

   
**Carolina Gancev:** É exatamente esse. Eu vou mandar para você, Nisleque,  
**Aurelio Saraiva:** informações.  
**Carolina Gancev:** o o que eu construí com o Decker, tá? Esse mapa de intenções, só para você entender do que eu tô falando, que não é uma coisa difícil de construir, mas é importante a gente ter esse mapeamento, quais são as intenções e quais são os os as informações que eu preciso, porque aí o agente tem que fazer esse MET das duas coisas.  
**Aurelio Saraiva:** Tá legal. me manda me manda isso com ver se eu consigo gerar uma um exemplo aqui com aqui algo tem algum fluxo caótico,  
**Carolina Gancev:** Uhum.  
**Aurelio Saraiva:** né? E daí ele, por exemplo, por mais que a pessoa forneceu uma informação, eu não completei uma etapa ainda, né? Eu apenas registrei ela, ela tá,  
**Carolina Gancev:** Sim,  
**Aurelio Saraiva:** ela tá parcialmente completa, mas a pessoa não mandou todas as informações para eu completar aquela etapa do do workflow  
**Carolina Gancev:** sim, verdade. Eh, só lembra que o contexto dele é o convencimento ali,  
**Aurelio Saraiva:** ainda.  
**Carolina Gancev:** né? Então ele tá muito mais numa esfera de é menos sobre coletar informações do cliente, mais sobre como que eu convenço o cliente de que esse é o que é importante seguir,  
   
 

### 00:12:58

   
**Aurelio Saraiva:** Uhum.  
**Carolina Gancev:** que é o contexto de venda. Só lembra disso, mas é só para você entender mais ou menos. E aí a gente pode rodar um teste se a gente conseguir uma amostra de, vamos ver, né? Uma amostra de conversa. É porque a gente não tem essa interação conversacional.  
**Aurelio Saraiva:** É, é, é, é que o, é que é o, o que a Yak tá fazendo ali, né? Eles estão trabalhando com um fluxo muito, muito fechado, né?  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** E aqui a gente tá trabalhando,  
**Carolina Gancev:** tem pequeno  
**Aurelio Saraiva:** aqui é um fluxo muito mais amplo,  
**Carolina Gancev:** ali.  
**Aurelio Saraiva:** do momento da contratação até o momento do Então é é muito mais complexo do que uma caixinha fechada de alguma etapa específica.  
**Carolina Gancev:** É,  
**Aurelio Saraiva:** Eu posso fazer um agente muito bom para fazer convencimento, para a pessoa completar interesses.  
**Carolina Gancev:** é,  
**Aurelio Saraiva:** Mas assim, mas eu tô numa  
**Carolina Gancev:** é, é. A gente, acho que, por isso que eu falei, acho que vai ter que quebrar, entendeu?  
**Aurelio Saraiva:** etapa  
**Carolina Gancev:** Vai ter um agente para cada etapa. Tem que ter um orquestrador que chama esses agentes de acordo com a etapa. Acho que é esse a E aí o a dificuldade é o prompt mesmo ali. Mas beleza, eu vou te mandar e aí qualquer coisa vou a gente fala sobre isso hoje à tarde.  
**Aurelio Saraiva:** bom, então.  
**Carolina Gancev:** Fechou? Valeu.  
**Aurelio Saraiva:** Valeu,  
**Carolina Gancev:** Obrigada.  
**Aurelio Saraiva:** Carol.  
**Carolina Gancev:** Tcho.  
   
 

### A transcrição foi encerrada após 00:14:13

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 ago. 12, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA4MTJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?usp=drive_web&tab=t.m5l4uhldhsmc) 

  
  

### **Resumo**

Atualizações de esteiras técnicas antecederam debates sobre a nova arquitetura da Cédula de Crédito Bancário e exceções.  
  
**Atualizações técnicas e transição**  
Esteiras de desenvolvimento apresentaram instabilidades durante 2 dias e a migração de sistemas segue bloqueada por dependências externas. O compartilhamento de conhecimento técnico foi organizado para garantir a sustentação futura.  
  
**Arquitetura da Cédula Bancária**  
A priorização da criação de uma máquina de estados para a Cédula de Crédito Bancário via Kafka foi estabelecida como estratégia. Essa decisão estruturará o ciclo de vida do produto.  
  
**Tratamento de casos excepcionais**  
Cenários de cancelamento, arrependimento e expirados exigem mapeamento detalhado para evitar impactos na operação. Falhas em consultas de banco de dados impactam a baixa automática de garantias.

  
  

### **Próximas etapas**

  - \[Renata Dias Batista\] Abrir PR: Abrir o pull request relacionado aos passos da esteira para viabilizar a liberação da funcionalidade.
  - \[Natan Rodrigues De Oliveira\] Ajustar acompanhamento: Alterar o texto de acompanhamento de pedidos para uma mensagem mais genérica sobre o processamento de assinatura. Validar a proposta com o designer João antes da implementação.
  - \[Natan Rodrigues De Oliveira, Maicon Barbosa Fiuza, Renata Dias Batista, Renato Filippelli\] Passagem conhecimento: Dividir as responsabilidades e mapear os itens pendentes para realizar a passagem de conhecimento ao time de components sobre a migração para a versão 3, telas e componentes.
  - \[Guilherme Malinski\] Alinhar solução: Alinhar com Zaca a melhor solução técnica entre emissão de eventos ou uso de endpoint para a baixa de gravame e encerramento do ciclo de vida da CCB mãe.
  - \[Guilherme Malinski\] Criar épico: Elaborar um épico para gerenciar os cenários de ciclo de vida da CCB mãe, contemplando casos de expiração e cancelamento sem assinatura.
  - \[Guilherme Malinski\] Alinhar filtro: Discutir com Gabi a responsabilidade sobre o filtro de CCB mãe na consulta de BSP, garantindo que novos casos não sejam exibidos indevidamente para análise manual.

  
  

### **Detalhes**

  - **Atualização de Inner Source e Esteira de Consignado**: Renata informou que está finalizando a alteração dos nomes dos passos ("steps") de inner source e executando testes para realizar a liberação do Pull Request ([00:01:29](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.9zdt2vgdya1e)). Natan relatou ter enfrentado dificuldades nos últimos dois dias para rodar a esteira do consignado, que utiliza steps da "Lap" para o gerenciamento de workflow, e está solucionando o problema ao dar "complete" manualmente nos passos que apresentavam falhas ([00:06:04](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.5rkjmkldmdxz)).
  - **Ajustes no Acompanhamento de Pedidos e Rollout**: Natan está enfrentando dificuldades técnicas para atualizar uma tela específica em um processo assíncrono e, para contornar, sugeriu alterar o texto exibido após a assinatura do cliente, tornando-o mais genérico — informando que a assinatura está sendo processada — em vez de direcionar o cliente por e-mail ([00:06:04](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.5rkjmkldmdxz)). A expectativa para o rollout do card de observabilidade, anteriormente prevista para hoje, foi adiada para amanhã devido aos atrasos na esteira ([00:07:24](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.z7lxf0hmcj0a)).
  - **Migração de SCD para Fintech**: Natan informou que a migração está bloqueada aguardando uma resposta de Rafael sobre a definição de IPs ([00:07:24](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.z7lxf0hmcj0a)). Maicon está trabalhando na migração e decidiu dividir o Pull Request em duas partes: uma focada exclusivamente na criação da migração de banco de dados, que já aguarda revisão de Zagueto, e outra contendo o restante da implementação, visando evitar conflitos com atualizações paralelas feitas pelo time de "banquinho" ([00:08:29](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.sds9rbizrtx4)).
  - **Ajustes no Widget de Auto Equity**: Renato está trabalhando nos ajustes para consumir novas APIs e eventos da última página de contratos e do Widget. A previsão é concluir essas tarefas até amanhã, apesar da agenda intensa de Renato ([00:09:31](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.mhz2mat7172l)).
  - **Passagem de Conhecimento para o Time de Componentes**: Henrique organizou uma reunião para amanhã com o time de componentes para iniciar a passagem de conhecimento sobre as entregas atuais ([00:09:31](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.mhz2mat7172l)). Henrique solicitou que Natan, Maicon, Renato e Renata se dividam para cobrir as pendências, incluindo a migração para a V3 da Click, as telas entregues recentemente e os componentes, para que o time de componentes possa realizar a sustentação e atender chamados futuros com autonomia ([00:10:45](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.kqf0j68pi5en)).
  - **Nova Estrutura de CCB Mãe e Regra de Negócio**: Guilherme apresentou a nova regra para a estrutura de "CCB mãe", onde, ao quitar todas as contas em aberto, a CCB mãe deve permanecer ativa e o Gravame não deve ser baixado automaticamente, facilitando novas solicitações de crédito ([00:12:10](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.sden601308ob)). Caso o cliente solicite a baixa, o time de BSP deverá verificar as condições no portal de servicing, como cartões ativos sem uso ou faturas em aberto, antes de proceder ([00:14:07](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.689a8rped1fc)). A solução definitiva, prevista para cerca de duas semanas, envolverá um novo componente de colateral sendo desenvolvido por Zaka e pelo time de cartões, que emitirá um evento para encerrar o ciclo de vida da CCB mãe automaticamente ([00:15:06](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.6b8lt0k69btf)).
  - **Definição da Estratégia para o Ciclo de Vida da CCB Mãe**: O time discutiu a viabilidade de realizar uma versão inicial manual para o encerramento do ciclo de vida da CCB mãe versus aguardar o desenvolvimento do evento automatizado do time de colaterais ([00:17:17](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.jb87lwixhc3q)). Natan e Renato constataram que, atualmente, não existe uma estrutura de estados para a CCB mãe, o que impossibilita até mesmo o cancelamento manual ([00:19:04](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.wiuaf443qu8)). Renato sugeriu priorizar a criação da máquina de estados da CCB mãe como uma atividade do time, utilizando uma arquitetura de eventos via Kafka, conforme recomendado por Aurel, evitando a comunicação direta entre serviços ([00:20:04](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.ml3w4saq8osw)).
  - **Casos de Exceção para CCB Mãe**: Guilherme mapeou cenários adicionais que exigem definição, como contratos expirados ou cancelados sem assinatura, onde a CCB mãe também deve ter seu ciclo de vida encerrado ([00:21:14](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.o6bhvmr266cw)). Natan também levantou dúvidas sobre o direito de arrependimento (lei dos 7 dias) e como o sistema deve reagir caso a plataforma de Finops reverta um contrato. Guilherme ficou responsável por investigar esses processos junto ao time de "green care" ([00:22:10](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.ajins67sezo6)).
  - **Ajuste na Consulta do Time de BSP**: Guilherme identificou uma falha na consulta SQL utilizada pelo time de BSP, que está listando novos casos de CCB mãe que não deveriam ser incluídos na baixa automática de gravame ([00:23:03](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.cr2t1h3z6agv)) ([00:25:20](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.90sm65behqjs)). Como o time de cartões não possui domínio sobre as tabelas e não conseguiu ajustar a consulta, Henrique sugeriu envolver alguém da equipe de dados ou contatar o time responsável pelo onboarding de contratos, possivelmente o time de Elisa, para entender a estrutura da tabela "onboarding\_contracts" e filtrar esses casos indevidos da consulta utilizada pelos analistas ([00:28:17](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.fjxvfycskekw)) ([00:30:15](https://docs.google.com/document/d/1yF7rplWRTVlKgpdRyLjDX0VBNiKWRllQzc5itCAtXDY/edit?ouid=108913238464406425154#heading=h.2sv81t446h8e)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=tfZXhRTfuX3EvSTyPrzSDxISOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 12, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:43**

  

**Maicon Barbosa Fiuza:** E aí, gente? Bom

**Natan Rodrigues De Oliveira:** Alô. Bom dia. Bom dia.

**Renato Filippelli:** Alô.

**Natan Rodrigues De Oliveira:** Eu quase desliguei o computador aqui,

**Maicon Barbosa Fiuza:** dia.

**Natan Rodrigues De Oliveira:** mano. Vi que o cloud tava tava off.

**Renato Filippelli:** Não tá off não.

**Natan Rodrigues De Oliveira:** É, já voltou essa m\*\*\*\*.

**Renato Filippelli:** O modelo é alguns modelos só.

**Natan Rodrigues De Oliveira:** Hum. Deixa eu ver.

**Renato Filippelli:** Eu tô tô online ainda.

**Natan Rodrigues De Oliveira:** Eu não aqui também.

**Renato Filippelli:** Modelo.

**Natan Rodrigues De Oliveira:** Eu tô usando sonete.

**Renato Filippelli:** Truts. Você não entendeu a minha piada.

**Natan Rodrigues De Oliveira:** Não,

**Renato Filippelli:** O o Michael entendeu?

**Natan Rodrigues De Oliveira:** perdão, perdão, perdão.

**Renato Filippelli:** Eu acho envergonhai.

**Natan Rodrigues De Oliveira:** Passou por mim, passou por

**Renato Filippelli:** É isso aí.

**Natan Rodrigues De Oliveira:** mim.

**Maicon Barbosa Fiuza:** OS

**Renato Filippelli:** Não vou, não vou repetir. Você vai ter que ler a transcrição. Vamos ver o que que o Geminai

  
  

### **00:01:29**

  

**Maicon Barbosa Fiuza:** P.

**Renato Filippelli:** acha.

**Natan Rodrigues De Oliveira:** Focus mode.

**Renata Dias Batista:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom dia.

**Renato Filippelli:** Bom

**Maicon Barbosa Fiuza:** Bom dia.

**Renato Filippelli:** dia,

**Guilherme Malinski:** E aí, galera?

**Natan Rodrigues De Oliveira:** Yeah.

**Guilherme Malinski:** Bora aí começar. Sei se o R que vem e aí eu já consigo passar no pós lá para vocês antes do almoço para falar da solução de negócio lá.

**Natan Rodrigues De Oliveira:** Bora.

**Guilherme Malinski:** Bu.

**Natan Rodrigues De Oliveira:** Posso compartilhar aqui?

**Henrique Luiz Sousa:** E aí, gente? Bom

**Renata Dias Batista:** Bom dia,

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** Bom dia,

**Natan Rodrigues De Oliveira:** Tá.

**Henrique Luiz Sousa:** dia,

**Natan Rodrigues De Oliveira:** Eh, pequenas revoluções, só temos tudo. Ah, vamos fazer igual o Henrique fez uns dias atrás. Aí a pessoa já fala direto, né? R aqui contigo só tem winner sords. Manda aí.

**Renata Dias Batista:** Eh, se aí eu só tô torando. No. último nome ali que a gente mudou de novo os nomes dos steps. Eh, e rodando aqui de novo para poder conferir.

  
  

### **00:06:04**

  

**Renata Dias Batista:** Já abro o PR olhada já e já liberou essa.

**Natan Rodrigues De Oliveira:** Fechou eu. Eh, tá aqui o inner não. Hã. Ah, tá. Tem que tirar, Renato. Pera aí. inner source de consignado. Cara, tive bastante dificuldade nesses últimos dois dias para rodar esteira. Tava dando muito, muito erro. Aí hoje de manhã parei um pouco para analisar ali com Rodrigo tal, eh eu entendi que o consignado também usa alguns steps da Lap para poder gerenciar o workflow deles ali. Eh, então eu tô conseguindo passar um pouco mais rápido essa manhã porque eu tô meio que dando complete a alguns steps que não estavam indo paraa frente, tá? Então, tô voltando com isso. Eh, aparentemente tá tudo certo. Vou fazer um último vídeo agora para levantar um ponto ali com o João, que é o designer de de consignado, porque eu não tô conseguindo atualizar uma tela ali específica. Vai ser um pouco difícil também, porque é um é um processo assinc. E aí eu vou sugerir da gente mudar um texto ali no acompanhamento de pedidos depois que o cliente faz a assinatura em tela para não direcionar ele por e-mail para fazer assinatura e sim falar: "Ah, estamos processando assinatura, tal". Uma coisa um pouco mais genérica ali,

  
  

### **00:07:24**

  

**Natan Rodrigues De Oliveira:** tá? Depois desse ajuste, acho que é só subir mesmo esse card de observabilidade e começar a fazer o rollout, tá? Eh, e aí por eu tinha falado anteriormente, né, que a expectativa era para hoje, mas aí por conta desse atraso aí da da esteira, dos erros, tal, talvez amanhã, tá, gente?

**Renata Dias Batista:** M.

**Natan Rodrigues De Oliveira:** atualizando aí vocês. Eh, indo aqui pro p\*\*\*\*, perdão, perdão, perdão. Eh, pequenas evoluções, não tem nada com Mon aqui. Tá bloqueado. É migrar da SCD para

**Maicon Barbosa Fiuza:** Bom, eu dei uma fregada nesse cara aí que o Rafael ainda tá com o chamado lá aberto, né? ainda não respondeu lá sobre os os IPs, né? Diga,

**Renato Filippelli:** a gente não consegue evoluir a questão das filas.

**Maicon Barbosa Fiuza:** Renato.

**Renato Filippelli:** Eh, e o que que a gente precisa mudar nas outras aplicações para migrar de fato nesse spike?

**Maicon Barbosa Fiuza:** Acho que rola rola, rola, porque a gente chegou.

**Renato Filippelli:** É que você tá tocando duas em paralelo, né?

  
  

### **00:08:29**

  

**Renato Filippelli:** Aí não sei se a gente prioriza isso ou a outra que você vai falar que eu te cortei no meio,

**Maicon Barbosa Fiuza:** É, não, tranquilo.

**Renato Filippelli:** desculpa.

**Maicon Barbosa Fiuza:** Não, mas dá para tirar a frega aí também. Acho que a outra também já tá bem encaminhada. A outra eu dei uma quebradinha ali na parte do banquinho. Como tem uma migration que precisa ser rodada, sempre que eu atualizar o PR ali, o pessoal do banquinho já criava uma migration, aí ficava desatualizado, né? Aí eu separei o PR só com a criação da migration. pedir já o review ali do Zagueto, que é quem o Ivan inicialmente é indicado ali para nos apoiar no ensino resource. E o resto da implementação tá no outro per ali que tá no indur. Eu vou aí subindo esse da migration, né? já libera o teste ali desse cara.

**Natan Rodrigues De Oliveira:** Boa. Fechou. Eu acho que debord é isso. Tem alguma coisa com o Renato? Esse aqui o Renato.

  
  

### **00:09:31**

  

**Renato Filippelli:** Bom, eu tô puxando os ajustes ali da parte de do Auto, né, pra gente eh chamar as novas APIs e e consumir novos eventos do da última page de de contracts, a o Widget e as as últimas APS que a gente liberou. Previsão essas hoje eu tô com bastante agenda, mas acho que até amanhã eu consigo terminar.

**Natan Rodrigues De Oliveira:** Beleza. Eh, fechou então, gente.

**Guilherme Malinski:** Boa. Posso puxar o meio aqui? Boa. Boa.

**Natan Rodrigues De Oliveira:** Manda.

**Guilherme Malinski:** Galera, ontem eu apei lá com com a Nai, com a Gabi, e com o André, tá? O que que eles estão fazendo. E aí eu desenhei aqui os dois fluxos, tá? De como que eles estão mexendo lá e as duas possíveis soluções já para seguir, tá?

**Henrique Luiz Sousa:** Ô Gui,

**Guilherme Malinski:** Oi,

**Henrique Luiz Sousa:** deixa eu só trazer um ponto também rapidão.

**Guilherme Malinski:** pode falar.

**Henrique Luiz Sousa:** Eh, é bem rápido, tá? A gente tem uma agenda amanhã com o time de components. Eh, eu marquei no formato de Monfle pra gente começar a fazer as passagens de conhecimento para eles das nossas entregas.

  
  

### **00:10:45**

  

**Henrique Luiz Sousa:** E e aí eu já queria pedir para você, Natã, Maicon e R, Renata, para vocês eh se dividirem das coisas que a gente tem pendente para passar para eles, que é ã a migração ali para V3 da Click, as telas que a gente tá entregando agora, os componentes para para pra gente já fazer essa passagem, falar um pouquinho do que de como funciona, mostrar algum código, tirar alguma dúvidas. das da deles sobre isso, para que eles possam eh seguir com a sustentação depois, né, atacar os chamados que chegarem com tranquilidade. Aí depois eu vou mandar para vocês uma alguns itens que que eu acho que que vale a gente cobrir, mas se vocês quiserem já ir mapeando também as últimas coisas que a gente entregou, já vai vai ser importante para compartilhar.

**Natan Rodrigues De Oliveira:** Boa.

**Henrique Luiz Sousa:** Beleza? Valeu, Gui, pode seguir.

**Guilherme Malinski:** Imagina. Boa.

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** Eh, aí, enfim, tem a discussão em aberto ali sobre quem que puxa o ajuste e tal, mas eu falei com a Gabi lá, se a gente tem braço para puxar aqui, eu não vejo problema também, tá? Eu acho que o que eu falei para ela ontem lá, é que se realmente a intenção era o time fazer o inercer e a gente fazer a evolução dos produtos ali, que é o que acabou acontecendo agora, era o pessoal fazer uma passagem de conhecimento pra gente,

  
  

### **00:12:10**

  

**Guilherme Malinski:** pra gente entender o fluxo de negócio, o que que tá faltando olhar, o que que não tá, porque eu acabei sendo muito pego de surpresa ontem lá na agenda, direcionando para mim começar a olhar para essas coisas, sendo que eu não tava sabendo de nada, né? Então eu comentei com ela, tal, só que eu não vejo o problema da gente assumir aqui, dado que tá bem bem explicado aqui, o que que a gente vai precisar fazer, tá? E aí vocês podem ir me cortando ali o que você conforme que vocês forem entendendo. Mas, ó, só para explicar o contexto, eles querem lançar a estrutura aqui de CCB mãe e essa nova estrutura de CCB mãe, ela não vai ter o encerramento do Gravame ali de forma automática, né? Eh, quando o cliente ele quitar todas as contas em aberto, a gente tem que deixar essa CCB mãe dele ativa ainda. A gente não pode encerrar o ciclo de vida dela e nem fazer a baixa do Gravam, porque daí facilita a solicitação de um novo crédito ali por esse cliente. Beleza? Esse seria o novo formato. Atualmente, assim que encerra a quitação de todas as faturas, service entende isso e a baixa do Gravame já cai lá numa lista lá que o time de BSP roda uma query lá e já vai vendo o que que dá para fazer abaixa automática e o que que não vai dar para fazer a baixa automática.

  
  

### **00:13:19**

  

**Guilherme Malinski:** Então isso daí já tava assim e o time de cartões eles colocaram uma trava lá para não quitar esses novos casos de CCB mãe ali e nem fazer a baixa do gravam.

**Henrique Luiz Sousa:** Oui,

**Guilherme Malinski:** Não,

**Henrique Luiz Sousa:** isso só se tem cartões ou mesmo se ele não tem cartão? A mesma coisa.

**Guilherme Malinski:** isso sem ou com cartão. Cartão é um produto que não não é grudado com CCB mãe, tá?

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** É isso. Se tiver CCB mãe,

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** vai entrar nessa estrutura

**Henrique Luiz Sousa:** Se o cliente quiser fazer a baixa do Gravame,

**Guilherme Malinski:** aqui.

**Henrique Luiz Sousa:** ele vai ter que solicitar pra gente fazer.

**Guilherme Malinski:** Isso é isso aí. Se ele não solicitar,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** vai ficar ativo lá essa CCB mãe que ela tem acho que o prazo de validade de até 60 meses ali para ela ficar ativa.

**Henrique Luiz Sousa:** até a data de inspiração da da CCB mãe.

**Guilherme Malinski:** Isso.

**Henrique Luiz Sousa:** Aí quando inspirar CCB mãe,

**Guilherme Malinski:** Isso é aí.

**Henrique Luiz Sousa:** aí a gente faz a baixa do gravame. Se ele não tiver dívida.

  
  

### **00:14:07**

  

**Guilherme Malinski:** Aí essa evolução de a quando expirar é com time de cartões.

**Henrique Luiz Sousa:** Hã.

**Guilherme Malinski:** Eu separei já essa responsa que é deles, que é uma evolução do de uma coisa que nem nem surgiu ainda.

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** Eles que têm que saber a regra de negócio desse produto, sabe? Então isso daí o pessoal nem viu ainda o que que vai acontecer depois que inspirar lá, porque é bastante tempo, né? Então eles estão indo com essa entrega aos poucos lá,

**Henrique Luiz Sousa:** Mhm.

**Guilherme Malinski:** mas eu já garanti que é do lado deles essa evolução ali. Boa. É, aí esse cliente ele vai entrar em contato através de CX e se atender todas as regras ali de que todas as CCBs filhotes foram quitadas e não tem pendência no cartão de crédito, caso tenha um cartão de crédito contratado, o time de BSP vai fazer uma visualização lá dentro do MDO de servicing que o time de cartões construiu para verificar. Nossa, tá muito ruim a qualidade porque eu tirei print da lá da gravação da agenda, mas eles têm lá um esse portal aqui lá em services vão conseguir ver se o cartão tá ativo e sem uso, se ele tem uma linha de crédito ativa e se tem fator em aberto.

  
  

### **00:15:06**

  

**Guilherme Malinski:** Caso aqui dê tudo não, que tá tudo quitado, tudo bonitinho, aí eles vão abrir um ticket aqui pra gente numa primeira versão, pra gente vir aqui e encerrar esse ciclo de vida dessa CCB mãe, tá? Por que que seria essa primeira versão aqui nesse primeiro momento, tá? Que a gente ainda não tem esse ciclo de vida aqui, porque vai tá tendo uma evolução do componente de colateral, que vai ter todas essas regras ali de CCB mãe, ciclo de vida dela ali para quando puder baixar o Gravame desse cliente. Ou seja, quitou todas as faturas, não tá usando mais o cartão, não tem nenhuma fatura pendente lá. Isso tudo vai est dentro desse componente de colátero, que é o Zaka que tá criando lá com o time de cartões, tá? E aí a evolução é que com a evolução desse componente, ele vai ter uma solicitação manual lá pelo time de BSP de que é para fazer uma baixa de Gravame lá na na plataforma de BSP. E aí Colatras vai emitir ou um evento pra gente, pra gente vir aqui e encerrar esse ciclo de vida, ou eles vão acionar algum end que a gente vai criar aqui para poder encerrar esse ciclo de vida, tá? E aí a gente não se não não cuida dessa regra de negócio que ficaria dentro de colateral, tá?

  
  

### **00:16:16**

  

**Guilherme Malinski:** Isso aqui deve durar umas duas semanas para ficar pronto, pelo que eu vi lá com Edu Costa. E então a a primeira versão duraria pouco tempo, não? Eu acredito que não passaria nenhum caso, tá? Para fazer a baixa do gravame manual aqui com a gente por forma de ticket, porque além de entrar pouco caso ali na no primeira na primeira semana, ia ter esse esse problema ali, né? Falei

**Natan Rodrigues De Oliveira:** Ô, ô, Gui, eh, pergunta.

**Guilherme Malinski:** na

**Natan Rodrigues De Oliveira:** Hoje já existe esse evento que colatera os emite na baixa do gravâ a existir daqui a duas semanas?

**Guilherme Malinski:** entendido.

**Natan Rodrigues De Oliveira:** Hoje já existe esse evento que colatera os emit quando quando acontece a parte do

**Guilherme Malinski:** Não,

**Natan Rodrigues De Oliveira:** Gravam?

**Guilherme Malinski:** não, ainda não.

**Natan Rodrigues De Oliveira:** Vai passar a existir daqui a duas semanas.

**Guilherme Malinski:** Isso aí a gente tem duas duas soluções, tá? que daí eu preciso ver lá com o Zaka ainda, que o Zaka hoje tá num evento externo. Eu não consegui falar com ele ontem também, que eu tava falando com Edu Costa primeiro, que foi o Edu que fez o a spike dessa solução, só que é o time do Zaka lá que vai executar.

  
  

### **00:17:17**

  

**Guilherme Malinski:** Eu preciso ver lá com Zaca qual das duas soluções é melhor. Ele emitiu um evento de em coláteros quando for uma solicitação manual para fazer uma baixa de gravame e a gente escutar esse evento. Ou quando o analista quer essa não sei se eu tenho a print da tela de BSP, cara, se tivesse a tela ia ser mais fácil, mas lá na tela de BSP o time de cartões está fazendo várias evoluções lá.

**Natan Rodrigues De Oliveira:** Угуm.

**Guilherme Malinski:** Uma delas é no botão de baixar o gravam que tem lá. Quando for apertar esse botão para baixar o gravam dentro do lead, ele vai buscar a regra lá em colateral. E se a regra de colaterals for OK, ele vai poder fazer a baixa desse gravame. E daí o ideal era já lincar nesse momento ali a chamada para encerrar o ciclo de vida da CCB mãe também, sabe? E aí tem esses dois formatos. Ou eles emitem um evento que alguém pediu abaixa do Gravame, ou a partir do momento que eles entendem que alguém apertou aquele botão lá para baixar o Gravame e a regra foi consultada em coláteros, eles chamam o end point para já encerrar o ciclo, pra gente não precisar ouvir nada.

  
  

### **00:18:16**

  

**Guilherme Malinski:** Aí eu não sei qual que é melhor, tá? Para pra gente também.

**Natan Rodrigues De Oliveira:** É o evento,

**Guilherme Malinski:** Você já tem o evento,

**Natan Rodrigues De Oliveira:** tá?

**Guilherme Malinski:** eles emitem um evento,

**Natan Rodrigues De Oliveira:** Pois é,

**Guilherme Malinski:** a gente escuta o evento e encerra o ciclo,

**Natan Rodrigues De Oliveira:** isso seria melhor.

**Guilherme Malinski:** tá?

**Natan Rodrigues De Oliveira:** Ah, então, mas eh como como o Renato comentou aqui, talvez a gente nem faça essa V1, então, né, tipo abrir ticket pra gente poder atuar, porque se daqui a duas semanas eles conseguem entregar esse evento pra gente ver a CAFCA, a gente já faz aqui do nosso

**Guilherme Malinski:** É, pode ser,

**Natan Rodrigues De Oliveira:** lado.

**Guilherme Malinski:** porque daí o eles vão emitir esse evento, a gente só vai ter que ouvir o evento e encerrar o ciclo da CCB mãe, certo? Seria essa atividade,

**Natan Rodrigues De Oliveira:** É,

**Guilherme Malinski:** né? É,

**Natan Rodrigues De Oliveira:** é.

**Guilherme Malinski:** pode ser também. Eu só não sei se e se pingar um

**Natan Rodrigues De Oliveira:** Beleza.

**Guilherme Malinski:** caso.

**Natan Rodrigues De Oliveira:** Ah, não, mas eh mas aí a gente entende que até lá seria realmente fazer como a gente faz aqui, quer dizer, seria fazer de uma maneira manual,

  
  

### **00:19:04**

  

**Guilherme Malinski:** Hoje a gente consegue hoje a gente consegue matar uma CCB mãe forçado aqui ou

**Natan Rodrigues De Oliveira:** né, cara?

**Guilherme Malinski:** não?

**Natan Rodrigues De Oliveira:** Eu acho que ela não tem nem status para tu ter ideia. Então, a gente não consegue nem falar que é uma CCB mãe ativa ou não, tá ligado?

**Guilherme Malinski:** Entendi.

**Natan Rodrigues De Oliveira:** Teria que evoluíso também.

**Guilherme Malinski:** É porque daí o o meu o meu cenário é pingar algum caso e a gente não tá nem com essa primeira estrutura pronta, entendeu? Como que a gente vai ficar numa correria para poder fazer isso, entendeu?

**Renato Filippelli:** É, pelo que o Nata comentou, eh, o que a gente precisa é estruturar o domínio de CCB mãe corretamente para propor para funcionar nesses cenários, né? Acho que isso a gente consegue puxar, mas isso não, sem isso não dá nem para cancelar uma CCB mãe.

**Guilherme Malinski:** Isso.

**Renato Filippelli:** É o que, é o que o Nat comentou. Então, na API, eu entendo que poderia ficar no daqui a duas semanas que o pessoal vai desenvolver o evento e talvez a gente priorizar aqui na como atividade do time essa máquina de estado do CCD mãe para aí sim conseguir linkar as próximas fases, porque hoje já não tem como,

  
  

### **00:20:04**

  

**Guilherme Malinski:** No.

**Renato Filippelli:** né? Como está agora não é a PI que vai resolver. a gente precisa de fato reformular a estrutura da CCB mãe para compor status do estado da CCB mãe, no caso.

**Natan Rodrigues De Oliveira:** Boa. Mas aí só tem um outro ponto que é importante ressaltar. O Maicon tá fazendo a spike pra gente fazer a migração da SCD paraa Fintec. Eh, em teoria, até então ninguém me disse o contrário, mas a ASCD não pode ter uma comunicação direta com a FINTEC, tem que ser tudo via evento CAFCA. Então, seria muito importante que a gente já nascesse com esse com essa com esse padrão de eventos. Até mesmo na última no último refining que a gente teve, que o Aurel participou,

**Renato Filippelli:** เฮ

**Natan Rodrigues De Oliveira:** ele falou que a comunicação entre serviços,

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** né, eh tem que ser via eventos cáficas ali. pelo menos para esse tipo de natureza, né? A gente não precisa de um end point para comunicação direta. Pode ser uma coisa assim.

**Guilherme Malinski:** Boa. Tá, então a gente vai ter que ter esse ciclo de vida da CCB mãe.

  
  

### **00:21:14**

  

**Guilherme Malinski:** Mapei aqui também já lá com a Gabi, esses outros status aqui que a gente ainda não tem para bater a regra, que é o status inspirado sem assinatura e que o contrato foi cancelado também sem assinatura, que a gente precisa definir o ciclo, tá? E aí aqui é é do nosso lado, uma vez que foi inspirado o contrato, a gente ouviu esse evento que tá inspirado, a gente também pode encerrar o ciclo de vida da CCP mãe. Se foi cancelado, ou seja, solicitou o cancelamento desse contrato ali, a sem assinatura, a gente também vem aqui e encerra o ciclo de vida dessa CCB mãe, tá? Então depois eu vou criar lá um um épico para pra gente tratar todos esses cenários aqui, além do desse desse ciclo do da de vida da CCB mãe que o Natã comentou ali pro pros outros casos, né? A gente foi pensar, olha aí, eu não sei nem como que eu começo, tá? Fala aí,

**Natan Rodrigues De Oliveira:** Gu, eh, beleza. Só para pegar mais um cenário aqui.

**Guilherme Malinski:** Чу.

**Natan Rodrigues De Oliveira:** A gente vai ter esses dois cenários de inspirado e cancelado, que isso acontece antes, né, da da assinatura, que é nosso escopo. E você comentou do da baixa do gravame.

  
  

### **00:22:10**

  

**Natan Rodrigues De Oliveira:** Eh, tem algum outro cenário de cancelamento, tipo lá em Finops, alguma coisa do tipo, que a gente meio que reverte o contrato do cliente? Tem aquela lei dos 7 dias, né? Não sei se é aplicável aqui, que o cliente pode desistir em até 7 dias.

**Guilherme Malinski:** Tem tem essa. O André comentou alguma coisa disso aí, cara. Ele fica lá num tal de green care, é isso? Uma plataforma de green care lá. O pessoal tava comentando disso,

**Natan Rodrigues De Oliveira:** F.

**Guilherme Malinski:** tá? Mas esses casos aí eles vão nessa plataforma aí e aí tem que não sei se o cliente tem que devolver o dinheiro. Tem todo um processo lá que acontece mesmo nesse daí dos s dias, tá?

**Natan Rodrigues De Oliveira:** Mas boa.

**Guilherme Malinski:** Eu preciso ver lá como que é.

**Natan Rodrigues De Oliveira:** Você sabe como é que funciona? Se Finops emiti algum evento,

**Guilherme Malinski:** Não,

**Natan Rodrigues De Oliveira:** tal.

**Guilherme Malinski:** não. Eu preciso ver lá como que é.

**Natan Rodrigues De Oliveira:** Tranquilo.

**Guilherme Malinski:** Não sei não. Tá, tem mais esse cenário aí.

  
  

### **00:23:03**

  

**Guilherme Malinski:** Deixa eu anotar ele aqui. Tá beleza? Aí, além desse, tem um outro ajuste que é o quê? Lá em BSP, eles rodam uma query lá dentro desse rides aqui, que é para poder retornar os casos ali que pode ser baixado o Gravam, tá? E aí o time de cartões não conseguiu fazer o ajuste para não mostrar pros novos casos. Calma aí, deixa que eu consigo falar. O time de cartões não conseguiu ajustar essa query lá do time de BSP para não exibir esses novos contratos com CCB mãe que vão passar lá, porque eles não têm domínio aqui das nossas tabelas, tá? E aí o André que pediu, deu uma levantada de mão ali para poder ajudar aqui, paraa gente conseguir remover aqui, não exibir pros analistas lá de BSP, essa esses novos casos que vão passar de CCB Mã a partir do momento que a gente ligar para não atrapalhar a baixa deles que eles vão fazer de forma manual lá, tá? Porque nem todos os casos que pode fazer a baixa de gravam, eles vão cair lá dentro da plataforma de BSP. Eles têm que rodar essa query aqui que ela busca um monte de tabela lá e vai trazer todos os casos ali para eles fazerem uma conciliação de de listas ali que eles fazem.

  
  

### **00:24:23**

  

**Guilherme Malinski:** É muito ruim o processo dos caras lá.

**Henrique Luiz Sousa:** Ô Gui, eu ia te pedir para dar um pouquinho mais de contexto do que eles fazem para por favor e e o que que essa query retorna para eles, pra gente tentar entender como que ajuda

**Guilherme Malinski:** Cara,

**Henrique Luiz Sousa:** também.

**Guilherme Malinski:** é que a reunião durou 1 hora e meia dela me explicando o processo ela. Tô tentando lembrar, tá? Mas eu tenho a gravação da agenda. Acho que é melhor eu mandar a gravação, tá? Para vocês entenderem o processo lá.

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** Se for explicar, eu vou falar besteira, tá? Mas eu eu fiz uma agenda com a Nai, ela ela me explicou todo o processo que eles fazem, tá? Mas essa tabela aqui, ela vai devolver todos os leads que podem ter uma baixa de gravame já, ou seja, já tá tudo quitado,

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** já não tem nenhuma pendência ali com CCB do cliente fazer a quitação.

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** E a B3 liberou para fazer a baixa do Gravando nessa

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** lista.

**Henrique Luiz Sousa:** E aí precisa remover dela quem tem CCB mãe para que não faça baixo do

  
  

### **00:25:20**

  

**Guilherme Malinski:** Isso, os novos casos de CCB mãe,

**Henrique Luiz Sousa:** gravame.

**Guilherme Malinski:** tá? Porque alguns já passaram lá na esteira, não sei se a gente consegue fazer isso, tá?

**Renato Filippelli:** os novos

**Guilherme Malinski:** É que a gente vai ligar,

**Renato Filippelli:** casos.

**Guilherme Malinski:** a gente tá querendo ligar hoje CCB M de novo,

**Renato Filippelli:** Mas por que ter que distinguir novos casos? Não é só verificar se é só CD.

**Guilherme Malinski:** porque só dá é porque agora o ajuste lá de de barrar o a baixa do gravam só vai acontecer pros novos casos, né, de forma automática.

**Renato Filippelli:** Então, CCB mãe que entrou ontem,

**Henrique Luiz Sousa:** Так.

**Renato Filippelli:** vai dar para baixar gravando

**Guilherme Malinski:** Pelo que o pessoal comentou,

**Renato Filippelli:** isso.

**Guilherme Malinski:** vai, porque não tá ligado ainda a estrutura de CCB

**Renato Filippelli:** Não, mas espera,

**Guilherme Malinski:** mãe.

**Renato Filippelli:** se a regra é tem CB mãe ou não, acho que a regra é em cima disso.

**Guilherme Malinski:** Não, mas

**Henrique Luiz Sousa:** a partir de agora,

**Renato Filippelli:** Что?

**Henrique Luiz Sousa:** porque tem alguma outra regra que não vai pegar os antigos.

**Guilherme Malinski:** impressado.

  
  

### **00:26:12**

  

**Henrique Luiz Sousa:** Então deve ser alguma coisa assim a partir da data de de X, momento de criação da CCB mãe e da CCB e que tem CCB mãe, que é só pros novos casos. É novos casos eu entendo que é a partir do momento que religar,

**Renato Filippelli:** Tur

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Isso porque pelo que o pessoal comentou, já tem caso rodando em produção que já tá na estrutura de CCB mãe e aí o ajuste não valeu para esses casos ali dessa de barrar essa baixa do gravame automático, tá?

**Renato Filippelli:** Não entendi ainda, gente.

**Henrique Luiz Sousa:** É, os casos que já tem CCB mãe,

**Renato Filippelli:** Desculpa.

**Henrique Luiz Sousa:** o eles vão permanecer como estavam, tá? Então vai ter baixa de gravame normal. eh a partir de tal momento que teve alguma alteração do lado deles lá, lá que eles precisam remover da consulta.

**Renato Filippelli:** Mas que que mudou de processo de negócio para a CCB mãe de antes não ter baixa de

**Guilherme Malinski:** Ah,

**Renato Filippelli:** gravando?

**Guilherme Malinski:** antes quando quitava todas as faturas tava encerrando o ciclo de vida da CCB mãe. Agora eles não não vai acontecer mais isso pros quando a gente

**Renato Filippelli:** Mas a gente não tem nem esse ciclo de vida de CCB mãe ainda.

  
  

### **00:27:19**

  

**Guilherme Malinski:** tem

**Renato Filippelli:** Tá tudo ativo no BSP

**Guilherme Malinski:** eh é baixa de gravando,

**Renato Filippelli:** Controx.

**Guilherme Malinski:** não é CCB mãe, acho que por isso tá ficando confuso. É baixa de gravando. Os casos que o cliente quitava todas as as faturas pendentes ali, a gente fazia abaixa de gravame de forma automática lá pelo time de BSP. Agora não vai fazer abaixo

**Henrique Luiz Sousa:** E aí o time de BSP vai eh o time de BSP vai parar de fazer a baixa automática a partir de

**Guilherme Malinski:** mais.

**Henrique Luiz Sousa:** X data.

**Guilherme Malinski:** Isso que é quando a gente ligar de novo a CCB mãe. Isso. Isso.

**Henrique Luiz Sousa:** Hum.

**Guilherme Malinski:** E aí a gente tem que remover,

**Henrique Luiz Sousa:** Então,

**Guilherme Malinski:** tá? Dessa. Eu tenho essa quer que eu já peguei lá com a Nai, ela me mandou.

**Henrique Luiz Sousa:** tá.

**Guilherme Malinski:** Depois eu mostro para vocês aqui, mas aqui retorna certinho aqui os leads, a data de quitação aqui dos das últimas faturas que ele teve, as informações desse cliente aqui. E aí essas informações aqui a gente não pode exibir os leads aqui que tem estrutura de CCB mãe ali.

  
  

### **00:28:17**

  

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** Então p\*\*\*,

**Henrique Luiz Sousa:** Tá.

**Guilherme Malinski:** o cara queou todas as CCBs filhotes da CCB mãe ali,

**Henrique Luiz Sousa:** E tem alguma tabela nossa aí nessa query que eu tô vendo alto refim aí os nomes

**Guilherme Malinski:** ele já tá apto para fazer a É,

**Maicon Barbosa Fiuza:** Eu acho que não.

**Guilherme Malinski:** foi o André,

**Henrique Luiz Sousa:** dela.

**Guilherme Malinski:** foi o André que falou para mim.

**Natan Rodrigues De Oliveira:** Não tem

**Maicon Barbosa Fiuza:** A não tem nada no RID.

**Guilherme Malinski:** Foi o André que falou para mim, por isso que eu nem sei,

**Henrique Luiz Sousa:** É, então é o cara,

**Natan Rodrigues De Oliveira:** não.

**Guilherme Malinski:** cara.

**Henrique Luiz Sousa:** o ideal é pegar alguém de dados lá da da não sei quem que atende a estrutura, mas pegar alguém de dados para apoiar com esse com isso, porque o o Maicon comentou aqui, acho que não tem nada nosso no RID. da nossa estrutura,

**Guilherme Malinski:** Tá, tá.

**Henrique Luiz Sousa:** né?

**Guilherme Malinski:** Eu já levantei essa trad do time de cartões lá. Eu vou falar lá que a gente não conhece muito o domínio, então tá dessa dessa tabela aqui.

**Renato Filippelli:** Mas o que me chamou atenção foi o próprio Neri que construiu isso não sabe como pegar o

  
  

### **00:29:05**

  

**Henrique Luiz Sousa:** É.

**Guilherme Malinski:** Não, não. O esse essa tabela aqui já tava pronta, tá? Eu que achei um uma falha aqui que eles não não mapearam,

**Renato Filippelli:** dado.

**Guilherme Malinski:** tá? Que era justamente vai devol vai ia continuar devolvendo aqui os casos que pode fazer a baixa do gravam na estrutura do CCB mãe, não ia remover da mão dos analistas e eles iam baixar. Ia dar um problemão isso aqui. Aí eu até falei para Na lá disso, né? E aí tem que remover daqui.

**Renato Filippelli:** ter que é é o que a gente sempre tá falando, ter que entender como foi criada a estrutura do CCB ban nas outras plataformas, porque elas têm que passar informações para esses para essas tabelas aí. Se não tiver informação, não tem da onde tirar,

**Henrique Luiz Sousa:** tem uma tabela onbarding contracts,

**Renato Filippelli:** né?

**Henrique Luiz Sousa:** onboarding underline contracts. né? Então, acho que o ponto aqui é, a gente precisa de alguém de dados, alguém que conhece essa estrutura pra gente ver se consegue fazer um deparo ou ajudar de alguma forma, mas eh não tá muito relacionado com as nossas tabelas.

**Guilherme Malinski:** Tá, eu vou mandar lá depois.

  
  

### **00:30:15**

  

**Guilherme Malinski:** Mas enfim, dessa dessa tabela deles aqui, eles vão querer um filtro, que é o filtro que classifica se tem se tá ou não na estrutura de CCB mãe.

**Henrique Luiz Sousa:** Tá. Ô, ô, Gui, aí uma dúvida. Será que essa tabela não tá apontando paraa esteira antiga de auto de auto equity, aquela que não passava por contracts? essas consultas.

**Guilherme Malinski:** p\*\*\*, você falou um bagulho, né, mano?

**Renato Filippelli:** Quem que é o time de servicing?

**Henrique Luiz Sousa:** É,

**Renato Filippelli:** que essas tabelas são tudo de ser.

**Guilherme Malinski:** Não sei,

**Natan Rodrigues De Oliveira:** É,

**Guilherme Malinski:** não sei quem

**Natan Rodrigues De Oliveira:** é o time da Elisa.

**Renato Filippelli:** Sim.

**Henrique Luiz Sousa:** aí a gente faz onboarding lá, né? a gente faz, quando a gente faz onbard em Finops,

**Natan Rodrigues De Oliveira:** Sim.

**Henrique Luiz Sousa:** a gente manda os dados ali de contrato, né? Então, talvez possa refletir o que a gente tá passando lá. É uma aí foi aí já deu uma luz. Eh, talvez dá o ping no time que é Elisa, né, Natã?

**Natan Rodrigues De Oliveira:** Beleza.

**Henrique Luiz Sousa:** É, talvez dá um ping nela aqui para entender essa estrutura.

  
  

### **00:31:22**

  

**Guilherme Malinski:** Tá. É, não. Aí aqui é aqui não deve tá apontando pro para fluxo de esteira, não tá de alto, antigo ou novo. Aqui é tudo que foi feito,

**Henrique Luiz Sousa:** Uhum.

**Guilherme Malinski:** o finalizou,

**Renato Filippelli:** M.

**Henrique Luiz Sousa:** Barding

**Guilherme Malinski:** é, na verdade, é o que finalizou lá de service e aquitação dos dos contratos ativos,

**Henrique Luiz Sousa:** serv.

**Guilherme Malinski:** tá? Então não tem problema de tá passando nenhum caso aqui que de outra esteira, não. Eles olham só porque chegou em service e foi quitado todas as faturas lá.

**Henrique Luiz Sousa:** Uh.

**Guilherme Malinski:** essa data deitação aqui, ó, que finalizou a última parcela deitação aqui do do contrato.

**Natan Rodrigues De Oliveira:** Mas só um ponto sobre isso aí, quem fez essa esse innerce também foi o time de cartões. Por isso eu até perguntei se isso cai pra gente, porque a gente não a gente não faz ideia de como tá representado a a estrutura de CCB mãe para pós- originação, entendeu? Para fin, servicing, essa galera aí. Eu acho que faz mais sentido ir pro time de cartões, que eles sabem mais o que que eles fizeram lá dentro.

**Guilherme Malinski:** Так.

**Renata Dias Batista:** M.

**Guilherme Malinski:** Então beleza, eu vou tentar falar na trad lá, pessoal. Acho que não não me ajudou muito aqui não.

**Natan Rodrigues De Oliveira:** Olha,

**Guilherme Malinski:** Eu vou tentar ver lá com a Gabi como que eu sigo aqui. Beleza?

**Henrique Luiz Sousa:** Boa.

**Guilherme Malinski:** Valeu, então junto.

**Natan Rodrigues De Oliveira:** gente.

**Henrique Luiz Sousa:** Valeu,

**Natan Rodrigues De Oliveira:** Bom moço.

**Henrique Luiz Sousa:** gente. Vamos.

**Renata Dias Batista:** Cadê, gente? Yeah.

**Maicon Barbosa Fiuza:** Ч.

  
  

### **A transcrição foi encerrada após 00:32:47**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
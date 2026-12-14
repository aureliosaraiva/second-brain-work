# ð Observações  

 abr. 23, 2026

## Reunião em 23 de abr. de 2026 às 20:33 CEST

Registros da reunião [Transcrição](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?usp=drive_web&tab=t.i81igtag6chu) 

  
  

### Resumo

Revisão da arquitetura via análise de flexibilidade e fluxos para otimizar jornadas de clientes e entregas.  
  
**Arquitetura e Fluxos Flexíveis**  
A arquitetura deve suportar conversas desordenadas e sustentadas. Foi decidido que a estrutura deve focar em pré-requisitos ao invés de ordem fixa.  
  
**Integração e Multicanalidade**  
Simulações confirmaram a viabilidade de transição entre canais independentes. A plataforma central atuará como a fonte única de verdade para os dados.  
  
**Entrega e Backlog**  
O progresso atual cobre 80% do backlog de jornada do cliente. A equipe focará na integração desses resultados nas apresentações estratégicas futuras.

  
  

### Próximas etapas

  - \[Eduardo Maçan\] Agendar Revisão: Agendar reunião de revisão do material Manfle às 9 horas da manhã de amanhã. Incluir Aurelio Saraiva, Gabi, Mazuk e Ronaldo Dias no convite.
  - \[O grupo\] Revisar Estrutura: Revisar estrutura organizacional (linhas de reporte) de 2050 da Acreditos. Concluir revisão ainda hoje.
  - \[Aurelio Saraiva\] Criar Visualização: Criar nova visualização da arquitetura para elucidar flexibilidade e pré-requisitos para a reunião do comitê.
  - \[Eduardo Maçan\] Compartilhar Métodos IA: Reunir staffs e seniores para compartilhar métodos de uso da IA. Incentivar o uso e a exigência desses métodos nos times.

  
  

### Detalhes

  - **Agendamento de Revisão de Material (Muffles) e Estrutura de 2050**: Eduardo Maçan comunicou que o material dos Muffles deve ser concluído até amanhã e agendou uma reunião de revisão para amanhã às 9h, incluindo Aurelio Saraiva, Aal, Gabi, Mazuk e Ronaldo Dias. Adicionalmente, Ricardo solicitou a revisão da estrutura de reporte da Creditos para 2050, que deve ser feita ainda hoje. Ambos os participantes expressaram estar sobrecarregados com as tarefas e o cronograma apertado.
  - **Análise da Arquitetura do Ponto de Vista de Agentes**: Aurelio Saraiva levantou o pedido de Carla para revisar a arquitetura, focando em como ela lida com agentes e se a abordagem atual está considerando isso. A principal confusão na solicitação era a menção a "coisas desordenadas", que poderia significar uma ordem variável ou que a estrutura atual não está clara sobre o que é ou não desordenado ([00:01:44](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.wq4wugpdewiq)). O pedido foi encontrado em um canal do Comitê Prodtec Leadership ([00:02:43](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.sehcphfo5p2b)).
  - **Discussão sobre Fluxos de Trabalho Fixos e Processos Temporários**: Eduardo Maçan leu a solicitação para repensar a arquitetura para que ela não seja orientada a um fluxo de trabalho fixo (\`lead for workflow\`) ou a um "processo temporário" ([00:03:39](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.yfld2vsncg54)). Aurelio Saraiva questionou o significado de "processo temporário", notando que todas as propostas têm datas de expiração e não são eternas, embora não sejam meramente momentâneas. Eles discutiram cenários raros onde um usuário interrompe um processo (ex: Auto Equity) e retorna depois para um diferente (ex: Home Equity) ([00:04:51](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.yyczvarxkavf)).
  - **Requisitos de Flexibilidade e Desordem na Arquitetura**: A solicitação pedia que a arquitetura tivesse a flexibilidade necessária para gerenciar uma "conversa aberta, desordenada e sustentada ao longo do tempo" ([00:05:53](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.gjf6mn32bqv0)). Eles concluíram que "desordenada" significa a capacidade de um agente solicitar documentos (como um comprovante de residência) fora de uma ordem estrita, o que é um gerenciamento de fluxo de responsabilidade do agente. O orquestrador define quais passos estão disponíveis, mas os canais (como o agente ou a web) são quem concluem o passo no \*Long Application\* ([00:06:53](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.o4i6j7oehxig)).
  - **Restrições Estruturais e Autonomia do Agente**: Aurelio Saraiva esclareceu que o agente não tem autonomia total para realizar ações sem a coleta de dados, pois existem restrições estruturais definidas pelo orquestrador sobre o que está disponível para ser feito. A questão principal levantada era se a arquitetura atual permite que o \*step 4\* seja concluído antes do \*step 3\*, se estiver disponível, o que foi confirmado como possível ([00:07:57](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.vy7wlgx6kawi)).
  - **Visualização de Arquitetura e Simulação Interativa (Cloud)**: Aurelio Saraiva compartilhou que usou uma ferramenta de IA (o Cloud) para criar uma visualização da arquitetura e uma simulação interativa de multicanalidade para auxiliar na discussão, achando-a muito superior a outras ferramentas ([00:07:57](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.vy7wlgx6kawi)). Esta simulação mostrava um \*workflow\* onde o usuário pode transitar entre canais (como WhatsApp e Web) e o processo (como coleta de documentos e biometria) avança de forma independente do canal ([00:08:51](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.6frvcdfzwnzo)).
  - **Conclusão de Steps e Estrutura do Kafka**: A discussão focou em como o status do \*Long Application\* muda quando um passo é concluído, o que gera uma mensagem no Kafka ([00:13:15](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.2jrokrgnktc8)). Aurelio Saraiva explicou que existe um tópico geral de \*step\* para todas as ações de conclusão, não sendo necessário escutar 20 tópicos diferentes. Eles clarificaram que se 10 instâncias da mesma aplicação estiverem consumindo eventos, são necessárias 10 partições no Kafka, mas se forem 10 aplicações diferentes (ex: \*person\*, \*document\* e \*biometria\*) consumindo o mesmo tópico, 10 partições ainda são suficientes ([00:14:20](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.5ewl73v58w60)).
  - **Componentes da Arquitetura e Fonte Única de Verdade**: Aurelio Saraiva listou os componentes da arquitetura que ele modelou, incluindo canais (agentes, web, portal de operação), \*adapters\* (MCP, agentes), BFFs (web, backoffice) e os dados da plataforma ([00:15:31](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.uln0h0wwzzwz)). Ele enfatizou que todos os canais acessam a plataforma, que serve como a "Fonte Única da Verdade" ([00:16:27](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.rae9mxpc367o)).
  - **Garantia de Fluxo Fora de Ordem (Pré-requisitos)**: Eduardo Maçan ressaltou que o ponto principal da solicitação era garantir a capacidade de que os passos da aplicação ocorressem fora de ordem, desde que os pré-requisitos fossem atendidos. A estrutura deve determinar pré-requisitos em vez de forçar uma ordem fixa, permitindo que fases sem dependências ocorram em paralelo ou em ordem variável ([00:16:27](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.rae9mxpc367o)).
  - **\*\*Contribuição para o Backlog do \*Customer Journey\*\*\***: Aurelio Saraiva informou que o trabalho que ele desenvolveu já está em produção e representa mais de 80% do \*backlog\* do \*Customer Journey\*. Eduardo Maçan sugeriu que esse avanço fosse incorporado ao material que será apresentado na segunda-feira ([00:19:12](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.jt8uabmpemky)). Aurelio Saraiva esclareceu que o trabalho atual consiste em visualização de todos os dados relativos a uma proposta (pagamento, contrato, biometria, políticas), e a definição de conceitos para intervenção manual (como um operador inserir um documento) ainda está em andamento ([00:20:20](https://docs.google.com/document/d/1plZKUWeEKNBn8-fmNC5s6x1Utxx81Xs-43vFPG7S6_Q/edit?ouid=108913238464406425154#heading=h.marykucabp7r)).
  - **Iniciativa de Compartilhamento de Conhecimento de IA**: Eduardo Maçan mencionou uma próxima iniciativa com a equipe sênior e \*staffs\* para compartilhar como eles estão usando a IA em seus processos . O objetivo é que esses colaboradores também utilizem e exijam o uso de IA em suas equipes para acelerar a entrega de projetos .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=IwSvsZkdqP63InCAkjfLDxIQOAIIigIgABgDCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 23 de abr. de 2026

## Reunião em 23 de abr. de 2026 às 20:33 CEST - Transcrição

### 00:00:00

   
**Eduardo Maçan:** Um monte de coisa pela metade que que eu não consegui terminar. E a gente tem que fazer material de eh até amanhã, né, do do dos Muffles.  
**Aurelio Saraiva:** Ah, é, eu nem tive tempo para isso aí, porque eu tô focado nesse do comitê que  
**Eduardo Maçan:** Eu vou eu vou marcar amanhã. 9 horas da manhã,  
**Aurelio Saraiva:** Ricardo.  
**Eduardo Maçan:** o o review do material da Manfle. Já vou deixar marcado agora. Vou colocar você também. Aal. O a Gabi. Ah, deixa eu ver o Mazuk. pro Ronaldo Dias. Acho que tá tá bom aqui do do meu lado.  
**Aurelio Saraiva:** Ja.  
**Eduardo Maçan:** Pronto. É, e ainda o Ricardo pediu pra gente revisar lá a estrutura, quem que tá respondendo para quem não sei o quê, pra gente começar falar da estrutura de 2050 da Acreditos.  
**Aurelio Saraiva:** 50.  
**Eduardo Maçan:** E é para hoje.  
**Aurelio Saraiva:** A gente nem chegou até o final do ano vivo. A gente nem chegou até o final do ano  
**Eduardo Maçan:** Oi,  
   
 

### 00:01:44

   
**Aurelio Saraiva:** vivo.  
**Eduardo Maçan:** nem me fale.  
**Aurelio Saraiva:** Ai  
**Eduardo Maçan:** Mas vamos lá. Qual que era mesmo o o ponto que eu tô eu tô vivendo um dia de cada vez?  
**Aurelio Saraiva:** ai.  
**Eduardo Maçan:** Eu tô pensando só nesse momento nessa de  
**Aurelio Saraiva:** Ah, tá. Eh,  
**Eduardo Maçan:** segunda.  
**Aurelio Saraiva:** eh, Carla pediu alguma coisa lá sobre pra gente olhar a arquitetura do ponto de vista de agentes, né?  
**Eduardo Maçan:** Ah,  
**Aurelio Saraiva:** ver se a gente tá olhando para pra gente,  
**Eduardo Maçan:** sim.  
**Aurelio Saraiva:** ver se o que a gente tem. Só que ele colocou lá coisas desordenadas ao longo com com a gente, né? Eh, não tá muito claro o que que é o que que é desordenado,  
**Eduardo Maçan:** Eu  
**Aurelio Saraiva:** né? Tipo, ah, agora eu vou pegar dá bancário, agora eu vou pegar endereço, agora vou pegar o cliente e sei lá, coisas aleatórias ou se eu tenho, né, eh, um fluxo definido. Então, se  
**Eduardo Maçan:** não entendi ele coisas de desordenadas,  
**Aurelio Saraiva:** explora  
**Eduardo Maçan:** tipo, e pra gente ter um um fluxo com ordem variável.  
   
 

### 00:02:43

   
**Eduardo Maçan:** É  
**Aurelio Saraiva:** é acho que não ordem variável,  
**Eduardo Maçan:** isso.  
**Aurelio Saraiva:** mas é que tá, ele não não ficou claro esse ponto com da mensagem dele,  
**Eduardo Maçan:** Onde que foi?  
**Aurelio Saraiva:** né? Foi no canal lá de comitê.  
**Eduardo Maçan:** Onde que foi essa?  
**Aurelio Saraiva:** Hã.  
**Eduardo Maçan:** Onde que foi essa? Eh,  
**Aurelio Saraiva:** Ah,  
**Eduardo Maçan:** ele tá em um canal.  
**Aurelio Saraiva:** tá no canal do canal do comitê do comitê de  
**Eduardo Maçan:** Qual a especificação dele?  
**Aurelio Saraiva:** leadership. Que tá aqui? Não. Ah, comitê prodtec. Deixa eu ver se é esse. É esse.  
**Eduardo Maçan:** Comitê engineer.  
**Aurelio Saraiva:** Comitê Prodtec Leadership.  
**Eduardo Maçan:** Ah, tem um engineir também. Eh, eh, tex, a gente tá ficando muito agêntico. Ah, essa foi hoje,  
**Aurelio Saraiva:** É, foi. mandou hoje mais uma para hoje.  
**Eduardo Maçan:** cara. Eu eu botei um o Cloud para ser o meu resumidor de de e eu falei especificamente eh varra, né?  
   
 

### 00:03:39

   
**Eduardo Maçan:** Esses canais aqui, eu tenho que até conferir se o o comitê Prodtec tá, porque eu pedi para ele listar todos os canais que eu participava no Cloud, no no no Slack. Ele foi lá, eu ele fez isso pela web, eu loguei na web no no Slack. que aí ele foi lá, usou o JavaScript para pegar os canais,  
**Aurelio Saraiva:** Ага.  
**Eduardo Maçan:** porque o Slack não tem API e tal, tal, tal. E eu falei: "Eh, monitore mensagens no nos canais importantes dessas pessoas chave." Então,  
**Aurelio Saraiva:** Hend.  
**Eduardo Maçan:** pedi o Sérgio, pediu Ricardo, eh, dos meus liderados, você, o Ronaldo, e ele falhou em me mostrar essa aqui. Eu não tive tempo desde hoje de manhã de sair fuçando todos os canais. Ai ai cara tá tá o hein? Bom dia. Gostaria de aproveitar a reunião do comitê para técnica na próxima para que durante a primeira meia hora escutamos como repensar nossa arquitetura de modo que ela não seja orientada para um lead for workflow fixo processo temporário. Acho que bom. Até aí me parece que a gente tá indo nessa direção.  
**Aurelio Saraiva:** de não ser orientado a lei de for, né?  
   
 

### 00:04:51

   
**Eduardo Maçan:** É.  
**Aurelio Saraiva:** É. E assim, o o outro ponto é processo temporário. O que que ele quer dizer com isso? Tá? Porque toda proposta tem eh pela proposta tem data de inspiração. Nenhuma proposta é eterna, né? Eh, tipo, ela não é momentânea ali, né? Ou seja, a pessoa volta, ela volta no fluxo, né?  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** Independente do canal.  
**Eduardo Maçan:** eu tava eu tava eu tava falando sobre isso com a Rebeca agora a pouco, que ela perguntou: "Ah, ela tá voltando licença maternidade, vai ficar acho e liderando a eh a BU de home ali, né, a a comunidade. E aí ela tava me perguntando sobre nova arquitetura, etc., se daria para fazer essa coisa. Olha, tem uma série de coisas que dá. Eu já ouvi falar, por exemplo, da gente oferecer um um produto diferente pro pro usuário. Até imagino que a gente vai ter alguma coisa do tipo, ele começou por um pedido de autoe equity em algum momento no futuro, não é mesmo case que a gente tá olhando. E de repente ele percebeu que era melhor ele finalizar com home equity.  
   
 

### 00:05:53

   
**Eduardo Maçan:** De repente a gente vai fazer isso dentro da mesma. Agora ele começar uma interromper, depois voltar por home equity, por exemplo, ele começou em alta, voltou em home, aí ele começou uma nova proposta.  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Não é que ele vai sempre reaproveitar, sempre continuar de onde ele  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** parou.  
**Aurelio Saraiva:** e a gente nem tem a gente nem tem cas esse tipo de cenário, cara. Aí, eh, esses,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** esse,  
**Eduardo Maçan:** pois é.  
**Aurelio Saraiva:** esses casos aí é são raríssimos. Eh, é tão é tão raro, cara, que não vale nem o esforço de pensar no  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** pensamento.  
**Eduardo Maçan:** eh, processo temporário, será que ele tem alguma coisa do do temporal que que ele pegou para  
**Aurelio Saraiva:** Hum. Ah,  
**Eduardo Maçan:** e  
**Aurelio Saraiva:** não sei não. Processo temporário, não sei. Tem que entender ali um pouquinho mais, né?  
**Eduardo Maçan:** mas tem a flexibilidade necessária para gerenciar uma conversa aberta, desordenada e sustentada ao longo do tempo.  
   
 

### 00:06:53

   
**Eduardo Maçan:** Ah, tá. é tipo desordenada no sentido de que, ah, eu agora tô mandando um um documento aqui e daqui a pouco eu peço uma outra coisa que é um um comprovante de residência fora de ordem, porque o agente chegou e falou agora acho que seria uma boa fazer  
**Aurelio Saraiva:** Eh, então Mas aí eu acho que é o agente que tem que gerenciar isso,  
**Eduardo Maçan:** isso.  
**Aurelio Saraiva:** né? A gente vai ter que persistir isso nos componentes e aí tá persistindo ao longo do tempo,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** e aí a escolha dele fazer o que ele Acho que a questão ali talvez seja hoje quem é que marca o avanço do da da Long Application? é o orquestrador do  
**Aurelio Saraiva:** Eh, não é o tipo o avanço, o avanço é o orquestrador em si,  
**Eduardo Maçan:** componente  
**Aurelio Saraiva:** né, para as novas tarefas, mas quem conclui ela são as pontas, os canais,  
**Eduardo Maçan:** os componentes  
**Aurelio Saraiva:** eh são os canais. Então, por exemplo, se a tare foi concluída via no agente, no agente, ele que conclui a step na Lompix, ele foi concluído na web e a web conclui a step.  
   
 

### 00:07:57

   
**Aurelio Saraiva:** Então, eh, o canal concluir a step, né? E aí quando eu mudei de uma de um canal pro outro, a step tá concluído,  
**Eduardo Maçan:** E aí acho que o ponto dele seria a gente eh,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** sei lá, se a gente tem cinco steps e a gente foi até a até a step três, sei l até a step dois no na web, o agente poderia escolher fazer o step 4 em vez da  
**Aurelio Saraiva:** Sim. Se tiver disponível, sim. Aí que tá. Quem define o que tá disponível é o orquestrador,  
**Eduardo Maçan:** três.  
**Aurelio Saraiva:** né? Então assim, o agente não tem autonomia para fazer o que ele quer, né? Eh, ele não pode simplesmente, ah, vou fazer a assinatura do contrato e sendo que eu não coletei os dados.  
**Eduardo Maçan:** É beleza.  
**Aurelio Saraiva:** Então, existe,  
**Eduardo Maçan:** Esse é o  
**Aurelio Saraiva:** eu tenho isso, eu tenho restrições eh estruturais, né?  
**Eduardo Maçan:** último.  
**Aurelio Saraiva:** Ó, mas aí que tá. Olha só, eu tava trabalhando nesse nessa visão aqui de arquitetura. Ó, o Claudinha trabalhando para mim.  
   
 

### 00:08:51

   
**Aurelio Saraiva:** Olha só, muito melhor do que usar o milho, cara. Até. Tem, eu posso botar instruções, tudo mais aqui,  
**Eduardo Maçan:** É  
**Aurelio Saraiva:** ó, das coisas. E tem o workflow aqui, né, da jornada.  
**Eduardo Maçan:** isso aí. Foi tudo feito com com o Cloud.  
**Aurelio Saraiva:** Sei até, cara,  
**Eduardo Maçan:** Sì.  
**Aurelio Saraiva:** eu tenho eu tenho até um demo interativo. Olha, isso aqui, né, para simular a múltiplas, eh, canalidade, né? Então, por exemplo,  
**Eduardo Maçan:** Eh,  
**Aurelio Saraiva:** ó, pessoa tá aqui, ó, tô no canal de WhatsApp. né, fazendo algumas coisas, né? Eh, o pessoal pode avançar paraa próxima step, né? E aí de repente aqui, né, ela trocou de canal, aí eu tô aqui na próxima step já que é o próximo canal de proposta. Posso ir avançando, ela segue um canal, né, OTP ou e aí de repente troca de canal novamente, voltou pro para cá, né, sendo que eu tenho todos os traces aqui, né, do que acontece que é independente do canal,  
   
 

### 00:09:55

   
**Eduardo Maçan:** Como é que você fez esse?  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** Eu fiquei curioso. Esse foi o que que você deu de  
**Aurelio Saraiva:** Eu falei para ele,  
**Eduardo Maçan:** input?  
**Aurelio Saraiva:** eu quero que você crie uma eh uma uma eh uma simulação interativa, né, de multicanalidade eh para uns componentes, né? Claro, eu tinha eu tinha dado uma porrada de contexto antes, né, de step, de longo mais, né? Mas aqui, ó, o Mas é o que eu acho que é interessante para, principalmente pra gente discutir lá,  
**Eduardo Maçan:** Bem,  
**Aurelio Saraiva:** que é o seguinte, a pessoa vai ter que sair do canal, tá? Em alguns casos, como por exemplo, eh, aqui eu não preciso do canal, sair do canal, aqui também não. Por exemplo, eu posso fazer validação ATP via WhatsApp, né?  
**Eduardo Maçan:** tranqu  
**Aurelio Saraiva:** Eh, documento eu recebo via SDK ou recebo. Ou a pessoa pode tirar uma foto, eu posso fazer a validação e mandar também, tá?  
**Eduardo Maçan:** Eh  
**Aurelio Saraiva:** Vi WhatsApp. Eh, comprovante de renda também. Eh, mas quando eu chego em biometria, tá, eu preciso tirar a pessoa do canal.  
   
 

### 00:10:59

   
**Aurelio Saraiva:** Ou seja, olha, eh, agora vem a biometria, prova de vida faz parte de uma de uma página segura. Ou seja, eu vou mandar o link pra pessoa, né? Pessoa conclui a biometria, né? Tipo, OK, biometria concluída, foi lá, finalizou, eu simplesmente de uma interação aqui. Se eu tiver no canal de web, né, esse fluxo é fluído, né? A mesma coisa eu tenho para vistoria. Vistoria tem um aplicativo do parceiro, né? que eu também mandaria um link paraa pessoa fazer a vistoria. Eh, ou se eu tô no canal de de web, né, ele segue o fluxo padrão, né? Então, eh, achei interessante que deu uma só pra gente lucidar ali, né, a chamada, né, porque todas ess as ess as as operações aqui que ele faz, né, de marcar, elas são independentes do canal, né?  
**Eduardo Maçan:** Sim. E aí no meio, essa tela preta que você que ele fez ali é para registrar as operações que são feitas em um nível conceitual. Assim,  
**Aurelio Saraiva:** Sim, em nível conceitual,  
**Eduardo Maçan:** é a passagem de C.  
   
 

### 00:12:07

   
**Aurelio Saraiva:** né, do tipo, por exemplo, ó.  
**Eduardo Maçan:** É porque tá é que tá muito pequeno para para eu conseguir  
**Aurelio Saraiva:** Eh, ah, tá. Desculpa, deixa eu ver.  
**Eduardo Maçan:** ler.  
**Aurelio Saraiva:** Ah, não, não. Eu não sei mais  
**Eduardo Maçan:** Não, tudo bem. Eu deixa eu ver se eu eu vou colocar Ah,  
**Aurelio Saraiva:** como  
**Eduardo Maçan:** pronto. Eh, eu deixei um pouquinho melhor agora que aí você e eu ficamos pequenos e a e a tela aumentou aqui. Maximizei aqui o browser.  
**Aurelio Saraiva:** eu não sei.  
**Eduardo Maçan:** Ah, tá bom.  
**Aurelio Saraiva:** Eu tô com eu mudei,  
**Eduardo Maçan:** Vai para ver.  
**Aurelio Saraiva:** eu mudei de teclado e aí eu não sei mais fazer algumas coisas. Eu tô com o teclado split e aí eu tô apanhando aqui algum.  
**Eduardo Maçan:** Tranquilo.  
**Aurelio Saraiva:** Eh, mas aí acontece, né? Eu tenho, por exemplo, o as ações, né, que ocorre, né, e são independente, né, de de canal, né, tá? Ou pelo de documento ou storage, né, notifica uma application que a step foi concluída.  
   
 

### 00:13:15

   
**Aurelio Saraiva:** né? Tipo, isso é um comando que alguém vai ter que dar, sabe? Seja o agente ou seja a web, alguém vai ter que dar esse step concluído, né?  
**Eduardo Maçan:** Угу.  
**Aurelio Saraiva:** Aí é isso, ó. Eu tô trabalhando nessa negócio aqui para poder dar uma jogada. Aí tem mais coisas aqui, tá? benefício, né? Tem umas coisinhas legais aqui.  
**Eduardo Maçan:** Pô, bem bacana.  
**Aurelio Saraiva:** Eh, ah,  
**Eduardo Maçan:** Bem bacana.  
**Aurelio Saraiva:** contrato também tem que sair a pessoa, né? Eu tenho que mandar a pessoa para fora, né?  
**Eduardo Maçan:** Mas o legal é que a gente consegue, né, ver a eh porque uma vez que o que o passo seja concluído e o status da low application mood, isso gera uma mensagem avisando no tópico lá que a que a que o processo andou, né?  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** Como é como é que a gente tá organiza o KFCA para isso? Então é um tópico para cada para cada fase ou é um tópico geral assim de de low application?  
   
 

### 00:14:20

   
**Aurelio Saraiva:** Existe um tópico de step que é geral para qualquer step. Eu não preciso escutar 20 tópicos diferentes, né? Existe um único step para todas as ações de conclusão de  
**Eduardo Maçan:** E aí, se a gente precisar de 10 pessoas,  
**Aurelio Saraiva:** step.  
**Eduardo Maçan:** 10 clientes ouvindo, a gente cria 10 partições dentro desse desse tópico.  
**Aurelio Saraiva:** Eh, as partições, sim, mas é depende, tá? Eh, como se eu tiver grupos diferentes, no caso aplicações diferentes, cada uma delas pode se conectar. O ponto é quando só se eu tiver uma aplicação, eu preciso de de mais partições. Por exemplo, se eu tenho a a a aplicação de person, ela escuta eventos de long, tá? Eh,  
**Eduardo Maçan:** А  
**Aurelio Saraiva:** se eu tiver 10 podes consumir devendo cáfica, eu preciso ter 10 partition no CFCA, tá? Agora, se eu posso ter 10 pessoas consumindo cáfica em person, 10 pessoas consumindo cáfica em document e biometria ao mesmo tempo no mesmo tópico, né? E eu não preciso de 30 partition, eu só preciso de de 10 ainda.  
   
 

### 00:15:31

   
**Aurelio Saraiva:** Por quê? Porque só aplicações diferentes.  
**Eduardo Maçan:** Tá só se se Então, eh, tá, é um conceito que nunca me materializei muito bem. Então, assim, se são 10 e instâncias da mesma aplicação, aí a gente divide em partitions. Se são se são 10 aplicações diferentes,  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** elas podem assinar o o mesmo tópico e na mesma  
**Aurelio Saraiva:** Sim, sim,  
**Eduardo Maçan:** partição,  
**Aurelio Saraiva:** sim. É uma questão de como é que ele faz a distribuição, né?  
**Eduardo Maçan:** tá? Não. Beleza.  
**Aurelio Saraiva:** Entendeu? Então, mas assim, ó, o ponto que é interessante que a gente mostrar aqui, eu tenho canais, né? Eu tenho agentes, né? A jornada web, o portal de operação, nada mais é que um canal também, né? Só que interno. Eu tenho a os nossos adapter, tá? Em si. Eu vou ter que ter um adapter de MCP, né? de de fluxo. Tenho para pros agentes.  
   
 

### 00:16:27

   
**Aurelio Saraiva:** Eu tenho MC, eu tenho um BFF, no caso da web e eu tenho BFF do backofice por causa de ferramentas internas.  
**Eduardo Maçan:** vídeos.  
**Aurelio Saraiva:** Todos eles acessam applications, os dados de plataforma com ponto central, né? Fonte única da verdade tá aqui  
**Eduardo Maçan:** Aham.  
**Aurelio Saraiva:** dentro.  
**Eduardo Maçan:** Não, tá bem completo, cara. tá bem completo e bem didático. Agora, o único ponto dele lá que seria acho que essa esse enfoque na em como é que a gente garante que essa que essas coisas podem acontecer fora de ordem, que como é que a gente expressa para ele essa questão das eh das dos pré-requisitos de cada fase,  
**Aurelio Saraiva:** Mhm.  
**Eduardo Maçan:** não necessariamente a uma ordem estabelecida que a gente não tá tá forçando uma ordem, a gente não tá determinando uma ordem,  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** a gente tá determinando sempre pré-requisitos, né? Tipo, a fase de de assinatura do contrato não pode acontecer sem antes da aconteceroscopia, sem antes acontecer, né? No, no caso da assinatura de contrato foi meio que obriga todas as anteriores, né, serem completadas, mas a a algumas dessas anteriores elas podem ocorrer em paralelo e essas que podem ocorrer em paralelo são as que a gente pode mudar de ordem.  
   
 

### 00:17:54

   
**Eduardo Maçan:** Eu acho que é esse que é o que é o conceito que a gente teria que se mentar bem com ele e com o Sérgio. Eu eu sinto muito ele o Sérgio falando através dele nesse nesse pedido.  
**Aurelio Saraiva:** É, também acho isso acontece alguns anos já, tá?  
**Eduardo Maçan:** Ah, é com outras pessoas,  
**Aurelio Saraiva:** com outras pessoas,  
**Eduardo Maçan:** inclusive.  
**Aurelio Saraiva:** bem comum, mas eh mas eu acho que assim, esse ponto aí do do que pode fazer, o acho que o Ricardo ele tá bem por dentro, tá? Ele acho que ele ele tá bem claro para ele que tipo ele não vou fazer assinatura de contrato se eu não seguir um pré-requisito antes, tá? Eu acho que eu acho que a gente, só pra gente elucidar e garantir que a gente tá na mesma página nesse, nesse fluxo mesmo, né? Eu vou tentar criar uma outra forma de visualização para elucidar isso também ali com a Claudinha.  
**Eduardo Maçan:** Boa, pô. Fiquei eh fiquei muito impressionado com o que você gerou aí.  
**Aurelio Saraiva:** Ficou legal, né? Achei, achei legal isso também.  
**Eduardo Maçan:** E no final aquele monte de interface que você Eu tentei entrar, mas eu não tenho acesso a muita coisa mesmo em stage no Preciso até ver como é que eu faço para ganhar acesso a tudo lá no pelo menos em staging, né?  
   
 

### 00:19:12

   
**Aurelio Saraiva:** tem que pedir acesso para de AM eh para algumas  
**Eduardo Maçan:** Em staging também.  
**Aurelio Saraiva:** coisas assim, tá?  
**Eduardo Maçan:** Mas é, mas enfim, você no final das contas já matou o backlog do ano de customer jours, foi isso?  
**Aurelio Saraiva:** Ah, não. Eu fiz um monte de coisa ali, né? Mas ainda falta muita coisa  
**Eduardo Maçan:** Não, eu sei. Tô zoando. Eh,  
**Aurelio Saraiva:** ainda.  
**Eduardo Maçan:** mas o eu queria ter uma noção mais precisa do do quanto eh o que você fez já contribui ali pro pro backlog que a gente tem. Se foi mais assim o desenho das telas ou você já botou funcionalidade,  
**Aurelio Saraiva:** Não tá em profissão já.  
**Eduardo Maçan:** tipo esse negócio.  
**Aurelio Saraiva:** Não, tudo aquilo tá em produção já em todas as etapas ali assim,  
**Eduardo Maçan:** Maravilha.  
**Aurelio Saraiva:** em produção já em código já com usando as IP, consumindo e mostrando já. Eh, eu diria que foi, cara, mais de 80% do backlog do CJ to talvez.  
**Eduardo Maçan:** Cara, isso é isso é uma coisa que a gente de alguma maneira eu acho que deveria materializar no nesse material da segunda-feira,  
   
 

### 00:20:20

   
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** porque a gente a gente vai a gente deve fazer um bloco sobre sobre o o a visão para jorn pro portal de operação. Uma parte da da visão você já materializou isso. Isso que você materializou veio da do do design que o que o que a Thaís lá T fez. Eh,  
**Aurelio Saraiva:** Não veio de coisa que eu já sabia que precisava  
**Eduardo Maçan:** aquele trabalho,  
**Aurelio Saraiva:** ter,  
**Eduardo Maçan:** tá? É isso que eu acho que é que  
**Aurelio Saraiva:** que são que são coisas que são coisas básicas que a gente precisava  
**Eduardo Maçan:** a  
**Aurelio Saraiva:** ter.  
**Eduardo Maçan:** ideia ali, o que que no final das contas foi para eu tentar ver que eu vou eu vou tentar dedicar mais um tempo hoje à noite para chegar amanhã de manhã com a apresentação com esqueleto um pouquinho melhor. Então, eu tava pensando em colocar isso também no bloco de  
**Aurelio Saraiva:** Tá bom.  
**Eduardo Maçan:** eh aí seriam eh as edições necessárias que o operador precisaria fazer para um Ah,  
**Aurelio Saraiva:** É visualização, tá? Eu trou da visualização de tudo.  
**Eduardo Maçan:** tá. Por enquanto visualização, não tem nenhum passo ali de,  
   
 

### 00:21:34

   
**Aurelio Saraiva:** Sim.  
**Eduardo Maçan:** sei lá, o cliente parou no negócio, eu falei diretamente com ele pelo WhatsApp, eu vou entrar um documento  
**Aurelio Saraiva:** Não, não. A gente tá definindo, a gente tá definindo esses conceitos ainda.  
**Eduardo Maçan:** manualmente.  
**Aurelio Saraiva:** Como é que a gente vai fazer esse processo?  
**Eduardo Maçan:** Tá, mas a visualização de cada um do dos dados, de todos os  
**Aurelio Saraiva:** Sim. Dados de pagamento, dados de contrato,  
**Eduardo Maçan:** dados  
**Aurelio Saraiva:** dados de biometria, dados de políticas para para visualização de tudo já uma  
**Eduardo Maçan:** relativos a um a um dado a uma dada proposta  
**Aurelio Saraiva:** proposta.  
**Eduardo Maçan:** ali. Pô, legal. Já é um baita avanço, ainda mais feito na noite de ontem.  
**Aurelio Saraiva:** Com certeza, cara. Eu preciso ir.  
**Eduardo Maçan:** Então, beleza. Última coisinha, a gente só precisa ver agora. tava puxando com o Malvá também, tava falando comigo.  
**Aurelio Saraiva:** K  
**Eduardo Maçan:** Eu vou eu vou juntar os nossos staffs e pessoas mais sniors ali. Vamos tentar dar um push e compartilhar como é que a gente tá fazendo essas coisas com Iá para que eles façam e também exijam nos times deles, tá? Porque eu acho que esse vai ser o que vai salvar a nossa lavoura para para botar esse negócio na rua.  
**Aurelio Saraiva:** não fechou.  
**Eduardo Maçan:** Valeu,  
**Aurelio Saraiva:** Valeu,  
**Eduardo Maçan:** ciao.  
   
 

### A transcrição foi encerrada após 00:22:48

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
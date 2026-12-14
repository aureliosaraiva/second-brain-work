# ð Observações  

 11 de mar. de 2026

## \[Contracts\] Daily

Convidados [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Renata Dias Batista](mailto:renata.batista@creditas.com) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Maicon Barbosa Fiuza](mailto:maicon.fiuza@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=Y29lb2Jic29yN2xmYmdwMGdtdm40YXQ4N2dfMjAyNjAzMTFUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.8416ci23ku64) 

  

### Resumo

O encontro de refinamento focou na discussão e planejamento do novo end point e MFE, com atualizações importantes sobre Open Code e as decisões do CCB de Cartão.  
  
**Análise do Open Code**  
Henrique Luiz Sousa apresentou o Open Code como uma alternativa de assistente de código aberto para substituir ferramentas proprietárias, mencionando que a ferramenta está em testes e será tema de uma próxima apresentação Hands-on. Foi levantada a possibilidade de usar ferramentas de código aberto que rodam modelos locais, o que ajuda a isolar dados pessoais.  
  
**Decisões de Cartão LAP**  
Foi decidido que o time de Cartão implementará informações específicas na LAP, incluindo opt-in e elegibilidade do cliente, para que o contrato de cartão de crédito seja ou não incluído no envelope de assinatura. Também foi definida a utilização da infraestrutura de comunicação de status já existente para otimizar o tempo de comunicação da assinatura e do gravame do carro.  
  
**Discussão de Evento de Conclusão**  
O grupo concordou que é necessário implementar um mecanismo para que o orquestrador saiba quando as ações do componente de contrato terminaram. Sugeriu-se a emissão de um evento Kafka para sinalizar a conclusão, semelhante à abordagem da biometria, e considerou-se introduzir uma tela de sucesso para evitar erros em chamadas repetidas.

### Detalhes

  - **Discussão sobre Refinamento e Open Code**: Maicon Barbosa Fiuza agendou um refinamento para a parte do "contratis" após realizar um Spike. Henrique Luiz Sousa confirmou a possibilidade de participar até as 15h00 e precisou remarcar um compromisso em conflito ([00:00:00](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.cd59qgss67fl)). Henrique Luiz Sousa mencionou a ferramenta Open Code, um assistente de código aberto que pode ser usado em substituição a ferramentas como Open Cloud ou Copilot C. Eles relataram que o Open Code permite o uso de modelos existentes, como os do Copilot do Hub, e que está sendo testado e achado interessante ([00:02:11](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.wt0k0rf82kvm)).
  - **Apresentação de Temas e Ferramentas**: Henrique Luiz Sousa deu um "spoiler" de que o Open Code seria um tema de apresentação no próximo Hands-on. Renata Dias Batista comentou sobre a possibilidade de usar ferramentas de código aberto que rodam modelos locais, o que permite isolar dados pessoais. Henrique Luiz Sousa também mencionou o Open Agents Control, outra ferramenta em sua lista de análise, que permite criar múltiplos perfis de agentes (Dev, Produto, etc.) para diversas utilizações ([00:04:20](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.a8bz38w0kj5w)).
  - **Atualização do Board e Hot Dog**: Renata Dias Batista informou que não houve entregas recentes, pois Maicon Barbosa Fiuza já havia concluído as tarefas anteriores, incluindo a documentação. Eles estão trabalhando em uma tarefa de "Hot Dog" para encontrar contratos parados, mas encontraram problemas de monitoramento no DataDog. Após encontrar e corrigir a causa do erro, o código foi enviado para o ambiente de \*stage\* e está sendo validado em ciclos de 5 minutos ([00:05:44](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.t60erpr4khb6)).
  - **Novo End Point e Adequação do MFE**: Maicon Barbosa Fiuza mencionou que realizou um Spike no mapeamento do novo \*end point\* e usou uma ferramenta de inteligência artificial para resumir as mudanças. Eles agendaram um refinamento para as 14h30 para discutir os pontos e sugerir atividades. Renata Dias Batista atualizou que Natan Rodrigues De Oliveira está analisando a adequação do MFE (Micro Frontend) para multiprodutos ([00:07:16](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.a2eyollzkon2)).
  - **Atualização de Tarefas por Natan Rodrigues De Oliveira**: Natan Rodrigues De Oliveira informou que terminou a implementação para receber o status do contrato da nova esteira, o que é necessário para carregar a tela de revisão de contrato. A expectativa é subir esta mudança para produção hoje, e a tarefa de chat configurável deve ser enviada amanhã ([00:08:25](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.rvu0dz23f6g2)).
  - **Decisões da Reunião de CCB (Cartão)**: Natan Rodrigues De Oliveira compartilhou as decisões tomadas na reunião de CCB de Cartão, incluindo a implementação de informações específicas na LAP (Layer API) pelo pessoal de Cartão, pois a criação do contrato e a assinatura ainda serão responsabilidade do Auto Equity ([00:09:29](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.qfozmkk40lo9)). Foi decidido que a LAP deve incluir informações sobre se o cliente fez o \*opt-in\* e se eles são elegíveis, o que permitirá decidir se o contrato de cartão de crédito será incluído no envelope de assinatura. Eles também decidiram aproveitar a infraestrutura existente de comunicação de status (Banking para Contracts e Contracts para Fintech) para otimizar o tempo de comunicação da assinatura e do gravame do carro ([00:10:54](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.bsmegva3zb6r)).
  - **Dúvidas sobre o Componente e Orquestrador**: Henrique Luiz Sousa questionou como o orquestrador saberá que as ações do componente de contrato terminaram para que possa chamar a próxima etapa. Eles discutiram se um evento Kafka é emitido para indicar que o microfrontend concluiu suas ações ([00:12:06](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.v4mfy1comqgi)). Natan Rodrigues De Oliveira explicou que, no frontend, as telas atuais são as últimas do consignado e que não existe uma preocupação nativa com esse tipo de sinalização ([00:13:41](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.qprjavr6oaa8)).
  - **Definição de Evento de Conclusão e Gestão de Estado**: Natan Rodrigues De Oliveira notou que a última tela do componente de contrato solicita a assinatura, mas o evento de "assinatura pendente" acontece posteriormente ([00:13:41](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.qprjavr6oaa8)). Henrique Luiz Sousa sugeriu a abordagem da biometria, onde um evento Kafka (por exemplo, "biometria finalizada") é emitido para sinalizar o fim da etapa ao orquestrador. O grupo concordou que precisa ser pensado um caminho para emitir um evento que indique a conclusão das ações do componente ([00:14:51](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.7cydsx8g84f7)).
  - **Tratamento de Chamadas Repetidas e Tela de Sucesso**: A equipe discutiu o que acontece se o componente for chamado uma segunda vez com os mesmos parâmetros após a conclusão do processo, pois hoje isso resultaria em erro. Henrique Luiz Sousa sugeriu um \*redirect\* para a última tela, evitando erros e o travamento da esteira ([00:16:07](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.wy5mi66mztu6)). Erika Miwa Takahama e Natan Rodrigues De Oliveira observaram que atualmente não existe uma tela de finalização no consignado, apenas a da ClickSign. Eles sugeriram que, como a assinatura em tela está sendo considerada, talvez seja o momento de introduzir uma tela de sucesso ([00:17:24](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.3nfiv5cz0dn2)).
  - **Divisão de Responsabilidades pela Solução**: Henrique Luiz Sousa pediu para Natan Rodrigues De Oliveira analisar os pontos de evento de finalização e saber lidar com o estado do contrato. Eles concordaram que a gestão do estado do contrato e o controle da tela a ser carregada deveriam ser implementados junto com a assinatura em tela, que é de responsabilidade de Renata Dias Batista. Natan Rodrigues De Oliveira se encarregará da questão do evento de \*backend\* para sinalizar que a tela foi concluída, e Renata Dias Batista se responsabilizará pela tela de \*feedback\* pós-frame ([00:18:24](https://docs.google.com/document/d/1t9jqb2LADTZvExmWWa2xKvM0Wj5qFINBtCbaNp8Z6ck/edit?ouid=108913238464406425154#heading=h.4rrp4zosrwor)).

### Próximas etapas sugeridas

  - Natan Rodrigues De Oliveira pegará a questão do evento de back end para avisar que a tela deles já foi concluída, abordando a análise do ponto de finalização do componente.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=wkvsk6zWRbjN6vRSHk6-DxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 11 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Henrique Luiz Sousa:** Bom dia. Acho que eu tô sem som.  
**Maicon Barbosa Fiuza:** U agora acho que não,  
**Henrique Luiz Sousa:** Agora sim.  
**Maicon Barbosa Fiuza:** né?  
**Henrique Luiz Sousa:** Era o meu, era o meu fone. E aí, Mar,  
**Maicon Barbosa Fiuza:** Massa.  
**Henrique Luiz Sousa:** tudo bem?  
**Maicon Barbosa Fiuza:** Tudo bem? Bom dia. Ah, marquei um refiná daquela parte do contratis lá. Fiz o Spike ontem. Falei: "Ah, vou marcar um." Eu vi que tua agenda tá bem complicada. Aí eu te coloquei como opcional, mas aí marquei lá já.  
**Henrique Luiz Sousa:** Beleza. É, eu acho que eu consigo participar até às 3.  
**Maicon Barbosa Fiuza:** Boa.  
**Henrique Luiz Sousa:** Aí depois eu vou paraa outra. Beleza. Aproveitando aqui, deixa eu já remarcar uma agenda que tava que tava conflitando com a com refinamento.  
**Renata Dias Batista:** Bom dia,  
**Henrique Luiz Sousa:** Bom  
**Maicon Barbosa Fiuza:** B  
**Henrique Luiz Sousa:** dia. você olhar ali do  
**Erika Miwa Takahama:** Bom dia.  
   
 

### 00:02:11

   
**Maicon Barbosa Fiuza:** Bom dia,  
**Renata Dias Batista:** Bom dia,  
**Henrique Luiz Sousa:** ligar mais à esquerda tem o ligar aí adicionação só que isso não deveria ser feito manualmente deveria pegar automaticamente você deve então assim Vai só cois ouviram falar do open code?  
**Maicon Barbosa Fiuza:** Não.  
**Henrique Luiz Sousa:** Não,  
**Maicon Barbosa Fiuza:** Ah.  
**Renata Dias Batista:** Acho que não.  
**Henrique Luiz Sousa:** ele ele é um assistente open que é ao invés da gente usar tipo Open Cloud, né, ou o Copilot C, a gente consegue utilizar ele. E ele tem ele é ele ele por ser open source ele já tem ele começa a usar um protocolo ali de comunicação e começa estabelecer alguns padrões, né? E tô achando bem interessante. E aí é legal que a gente consegue configurar ele para que ele use os modelos que que a gente tem ali, por exemplo, do do copilot, né, do Hub. Aí, tá? Tá bem legal. Comecei a testar ontem assim, tô tô achando bacana. Já mandei ele analisar aqui o o projeto de contras, mandei ele me ajudar a entender um pouquinho melhor os pontos de entrada, maneando, mapeando os modelos, tal. É bem interessante.  
   
 

### 00:04:20

   
**Henrique Luiz Sousa:** E então, dando um spoiler, acho que a gente vai ter um tema sobre ele na no próximo ao rentã, né?  
**Maicon Barbosa Fiuza:** He.  
**Renata Dias Batista:** Acho que  
**Henrique Luiz Sousa:** É o é no rendes de amanhã a gente vai ter uma apresentação falando um pouquinho  
**Renata Dias Batista:** é legal.  
**Henrique Luiz Sousa:** dele.  
**Renata Dias Batista:** Tem um agora que você consegue baixar, né, deixar na sua máquina alguns um tanto lá também. Aí você consegue usar coisas protegidas suas, pessoais, que você não quer dividir. Bem interessante também.  
**Henrique Luiz Sousa:** Uhum.  
**Renata Dias Batista:** M.  
**Henrique Luiz Sousa:** Ah, legal. É, ele é nesse formato também. Ele ele roda modelos locais também, né? Então você consegue se isolar bastante aí da modelos  
**Renata Dias Batista:** M.  
**Henrique Luiz Sousa:** na internet. E tem um outro que é legal também que tá na minha lista para para dar uma olhada, que é o Open Agents Control. Esse aqui você consegue criar vários perfis de agente para você ir utilizando isso. Você cria um agente com perfil dev, um agente com perfil de produto, um outro agente com e você vai criando vários perfis ali. Você tem uma coleção de agentes que que você põe para  
   
 

### 00:05:44

   
**Renata Dias Batista:** Uhum. Aí é bom. Dá paraicar bastante ali.  
**Henrique Luiz Sousa:** rodar.  
**Renata Dias Batista:** Um analisar o outro.  
**Henrique Luiz Sousa:** Exato. Então generalizando, não sei se é 40% é o top. E aí é, perdão, só resumir também e é cerca de 25% outro lugar que eu acho esse que você pensa que eu faria assim  
**Renata Dias Batista:** Deixa eu começar aqui.  
**Henrique Luiz Sousa:** de produto aí.  
**Renata Dias Batista:** Então de entrega aqui por enquanto não teve nada. Acho que o Michael já tinha entregado os outros já.  
**Maicon Barbosa Fiuza:** Já já sói a doc que a tinha feito,  
**Renata Dias Batista:** Michael.  
**Maicon Barbosa Fiuza:** mas já tava provado acho que desde ontem.  
**Renata Dias Batista:** Uhum. Eh, eu tô com isso aqui do do hot Dog para achar os contratos parados. Eh, ontem eu subi e aí fui eh monitorar ali no no data Dog, não apareceu nenhum dos logs que deveriam e aí eu fiquei ali analisando o que que tava de diferente, de errado. Aí agora de manhã eu encontrei que que podia ser e subi ali para stage e aí tô esperando. Coloquei para rodar ali de cinco em 5 minutos para poder eh ir mais rápido e e aí eu vou olhar aqui se agora subiu ou não.  
   
 

### 00:07:16

   
**Renata Dias Batista:** Aí, se não tiver funcionado, eu vou pedir na tampinha comigo ali o que que pode ter acontecido de de configuração, o que que faltou, alguma coisa assim. Mas então esse aqui tá em validação ainda. Eh, com o M acontece se mapear o o novo end point eh, que a gente conversou ontem ali,  
**Maicon Barbosa Fiuza:** Isso,  
**Renata Dias Batista:** né?  
**Maicon Barbosa Fiuza:** esse mesmo. Aí esse cara aí, eu fiz o spikezinho dele ontem, usei o nosso aqueleço geminar ali para me ajudar a fazer um resuminho da das mudanças aí nesse cara. Aí eu marquei um refin ali era de 2:30. Aí eu vou levar os pontos paraa gente discutir, mas já vou deixar meio que separar ali mais ou menos as atividades já pra gente ter uma sugestão ali já da como seguir.  
**Renata Dias Batista:** Eh, beleza. Enquanto isso, o Natan tá tá olhando a questão do da adequação do MFE pros multiprodutos. Ontem a gente conversou, ele passou ali pra gente eh aqui as eh as as atividades que ele separou aqui. Então, eh já tem algumas aqui que ele já tá pegando.  
   
 

### 00:08:25

   
**Renata Dias Batista:** Eh, e ele acabou de chegar.  
**Maicon Barbosa Fiuza:** invocado ele.  
**Renata Dias Batista:** Se ele quiser sumir aqui com  
**Maicon Barbosa Fiuza:** Sumonado.  
**Renata Dias Batista:** sucesso.  
**Natan Rodrigues De Oliveira:** Gente, vocês vão me perdoar, viu? Primeiramente, bom dia. Eu tava focado numa coisa aqui e esqueci da da eh, Renato, você tá com a minha história aberta, né?  
**Renata Dias Batista:** É, eu já já contei aqui,  
**Natan Rodrigues De Oliveira:** Beleza?  
**Renata Dias Batista:** mas pode ficar à vontade.  
**Natan Rodrigues De Oliveira:** Não, beleza.  
**Renata Dias Batista:** Ч.  
**Natan Rodrigues De Oliveira:** Eh, esse cara eu tô implementando, já terminei, na verdade. Vou fazer os testes agora para ver como é que tá se comportando, né, com o consignado, principalmente. Eh, esse é pelo menos pra gente adaptar ali a receber o status do contrato da nova esteira pra gente poder carregar a tela de revisão de contrato. Aí depois eu parto para aquela tarefa do chat, tá? Mas a expectativa é subir pelo menos essa hoje em produção e aí amanhã eu subo o chat configurável, beleza?  
**Renata Dias Batista:** Beleza. Ã, aqui não tem mais nada.  
   
 

### 00:09:29

   
**Renata Dias Batista:** Eh, eu conversei com com o Gui ontem sobre o Spike, ele falou que não conseguiu fazer, mas aí eu tava continuei dando ali a minha eh olhadinha ali mesmo por fora para para poder começar ali a adiantar alguma coisa. Eh, e aí vai ser mesmo se ele definir mais alguma coisa, né, eu dou uma complementada depois ali. Eh, e aí de de board é isso. Mais alguém com alguma, algum aviso, alguma coisa para hoje?  
**Natan Rodrigues De Oliveira:** Hum. Não, para hoje não, mas só para compartilhar com vocês,  
**Henrique Luiz Sousa:** Não, não, não, não.  
**Natan Rodrigues De Oliveira:** ontem teve ontem teve a reunião ali de CCB fluxo cartão e aí a gente já chegou em  
**Henrique Luiz Sousa:** Eh,  
**Natan Rodrigues De Oliveira:** algumas decisões, tá? Eh, o pessoal de cartão vai implementar na LP algumas informações que a gente vai precisar, porque quem vai ficar responsável para criar o contrato aqui dentro de casa, está assinatura ainda vai ser autoequity. cartão não vai fazer isso. Só que como que a gente vai saber se essa requisição vai ter o cartão ou não, né? Eh, e aí o pessoal tava pensando em passar pelos end points, né, como a gente já trata consignado hoje, mas eu comentei que pela nova arquitetura a gente vai ter um end point V2 que vai receber só a LAP, né, que é o que o Micon vai est puxando.  
   
 

### 00:10:54

   
**Natan Rodrigues De Oliveira:** E isso não vai ser possível. Então, o pessoal tá vendo agora, tá fazendo essa implementação na LAP de colocar informação se o cliente primeiro fez o aptin, se ele é elegível, aí sim a gente vai entender de pegar o contrato do cartão de crédito e mandar no envelope de assinatura do cliente, tá? Então essa foi a mudança mais impactante. E aí teve uma outra também que o pessoal de cartão ele precisa saber da assinatura. Assinatura vai ficar na LAP, né, como já tá hoje para Auto equity. e também o gravame do do carro. Quando o processo de alienação for concluído, tava falando ali, né, a gente tava conversando como é que a gente poderia resolver esse problema. E aí eu comentei também que hoje a gente já tem uma infraestrutura pronta, né, de comunicação de status, de atualização de status do contrato, de banking para contracts e contracts que eh faz essa comunicação para Fintec, a gente poderia aproveitar essa infraestrutura para otimizar o tempo também. E eu acho que faz sentido, né? Eh, então, aparentemente a gente também iria por esse caminho, tá? Só para atualizar vocês. Então, a gente parece que não vai ter tantas mudanças assim quando a gente fazer essa refatoração, quando a gente fazer essa questão de CCB mãha, que não, a gente não vai fazer, né?  
   
 

### 00:12:06

   
**Natan Rodrigues De Oliveira:** Mas quando a gente produzir o documento que eh ficar tudo certinho, aparentemente as mudanças não vão ser tão grandes. Menos mal, menos mal. Ah.  
**Henrique Luiz Sousa:** dados validar a gente começar a validar. É,  
**Natan Rodrigues De Oliveira:** Você  
**Henrique Luiz Sousa:** eu tenho uma dúvida rápida sobre o componente. Eh, como que o orquestrador ali que vai adicionar o componente sabe que que terminou a as ações ali do nosso componente? A gente emite um evento cáfica. Como que como que tá desenhado isso?  
**Natan Rodrigues De Oliveira:** comentou o componente, tá falando do front,  
**Henrique Luiz Sousa:** Isso. Tô falando do forte.  
**Natan Rodrigues De Oliveira:** tá? Eh, você tá falando também sobre a finalização do que exatamente? Perdão.  
**Henrique Luiz Sousa:** Eh, pensando aqui na esteira nova, a gente tem um orquestrador que adiciona ali o microfrontend na experiência  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** e inicia o processo. Eh, esse orquestrador, ele vai precisar saber que aquela aquele microfront concluiu para que ele marque a etapa que tá sendo executada como concluída e possa chamar a próxima depois, né? E aí a minha pergunta é, eh, a gente tem algum evento que indica que o nosso componente já concluiu as ações que ele que ele precisaria executar  
   
 

### 00:13:41

   
**Natan Rodrigues De Oliveira:** Olha,  
**Henrique Luiz Sousa:** ou como esse orquestrador poderia saber, né, que que o nosso componente já foi finalizado?  
**Natan Rodrigues De Oliveira:** bom, bom ponto, tá? Pelo fronte a gente não a gente não teve essa preocupação, ou pelo menos eu não conheço, tá? Pode ser isso também, mas no frontend a as nossas telas são as últimas do consignado. Então assim que acaba a nossa tela, não tem mais nenhuma outra, né? Por isso que eu não vou saber te responder agora. Mas via back end a gente tem como saber,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** mas vai ser vai ser uma coisa muito mais gambiarra do que exatamente correta.  
**Henrique Luiz Sousa:** Tá. A gente tem algum evento?  
**Natan Rodrigues De Oliveira:** Então,  
**Henrique Luiz Sousa:** Contrato assinado,  
**Natan Rodrigues De Oliveira:** a gente a gente tem o a gente tem porque a última tela do nosso  
**Henrique Luiz Sousa:** contrato concluído, não sei.  
**Natan Rodrigues De Oliveira:** front é a solicitação de assinatura, só que a gente tem um evento que trafega de assinatura  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** pendente, só que isso já é um tempinho depois, é quando a gente já confecciona as coisas, manda para ClickSign a Clix Sign envia pro cliente.  
   
 

### 00:14:51

   
**Natan Rodrigues De Oliveira:** Nesse tempo a gente não sabe, mas o o nosso fronte ele já concluiu o processo de solicitação de assinatura,  
**Henrique Luiz Sousa:** Uhum. Tá, entendi.  
**Natan Rodrigues De Oliveira:** entendeu?  
**Henrique Luiz Sousa:** Tá. Eh, vou dar um exemplo. Por exemplo, na como na biometria, né?  
**Natan Rodrigues De Oliveira:** Tá.  
**Henrique Luiz Sousa:** A gente inicia ali o processo e quando a biometria é concluída, ah, Trust emite um evento no Cafca que fala biometria finalizada. Aí, eh, a partir desse evento, o orquestrador marca na lapa, aquela etapa foi finalizada para que a gente o temporal IO lá, que é o o nosso pipeline ali,  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** né, ele eh sinalize a próxima etapa para ser executada. Então, e aí a minha pergunta é muito nesse sentido, né? como que a gente vai tornar eh repassar essa informação pro proquestrador ali de que o contrato de que o componente de contrato concluiu ali, né, que não tem mais tela, que já tá tudo finalizado. Eh, acho que vale a gente pensar um caminho, né? Acho essa abordagem de eventos funciona bem para eles. Então, de repente a gente pode pensar emitir um evento para que eles marquem isso como finalizado e avance a esteira.  
   
 

### 00:16:07

   
**Natan Rodrigues De Oliveira:** Ah,  
**Henrique Luiz Sousa:** Ah, e aí tem um outro ponto, eh, a gente, eh, se eles chamarem o componente uma segunda vez, né, com os mesmos parâmetros, o que acontece, né, o que, como que a gente trata? a gente tem um controle de estado daquele daquele contrato. Ele a experiência reiniciaria  
**Natan Rodrigues De Oliveira:** Um bom ponto.  
**Henrique Luiz Sousa:** também.  
**Natan Rodrigues De Oliveira:** Eh, hoje se o contrato já já passou pela esteira e esse componente é chamado de novo, acho que eh daria erro, tá?  
**Henrique Luiz Sousa:** Aqui é uma sugestão quando eu  
**Natan Rodrigues De Oliveira:** É, não, não erro, mas a a tela de carregar as informações ficaria carregando para sempre até dar o erro.  
**Henrique Luiz Sousa:** ol  
**Natan Rodrigues De Oliveira:** É, no caso daria erro.  
**Henrique Luiz Sousa:** tá aí.  
**Natan Rodrigues De Oliveira:** Bom,  
**Henrique Luiz Sousa:** Será que vale a gente pensar num redirect ali de repente? Pô, eh, já concluí, né, esse contrato, então a gente já mostra a última tela, se ela tela de finalização ou, né, ou sei lá, mas a gente pensar em formas de tratar isso para não deixar propagar erro e travar esteira.  
**Natan Rodrigues De Oliveira:** Bom  
**Henrique Luiz Sousa:** Pode  
   
 

### 00:17:24

   
**Erika Miwa Takahama:** É, eu acho que não tem uma tela de finalização no consignado.  
**Henrique Luiz Sousa:** falar.  
**Natan Rodrigues De Oliveira:** ponto.  
**Erika Miwa Takahama:** Tô dando uma olhada aqui para entender um pouco melhor, mas é um bom ponto. Assim, acho que talvez vale a gente tentar ter isso no no nosso componente, mas eu também fico pensando eh já que a gente vai fazer a assinatura em tela, eh assinatura em tela, a gente já tá pensando isso de ter uma tela de sucesso, né, que vai depois da assinatura já receber esse evento de alguma forma que eu não sei qual que  
**Natan Rodrigues De Oliveira:** M.  
**Erika Miwa Takahama:** é, vai receber esse evento e já fazer eh já mostrar essa tela de sucesso, assim, não sei se dá pra gente já tentar até adiantar um pouco essa parte ali dessa assinatura em tela para fazer da mesma forma que a gente vai fazer no futuro, né? E aí a tela também posso pensar assim e a gente já utiliza a mesma que a gente tá pensando para assinatura em tela.  
**Natan Rodrigues De Oliveira:** Bom ponto,  
**Erika Miwa Takahama:** M.  
**Natan Rodrigues De Oliveira:** Éric. A gente realmente não tem nenhuma tela de feedback, a não ser aquele lá da Click Sign só. Verdade. Что?  
   
 

### 00:18:24

   
**Henrique Luiz Sousa:** Legal, tá? Eh, você puxa Natã essa a a análise desses dois pontos também aí já para incluir no componente, tanto a a o o evento ali de finalização, quanto a saber lidar com a fase ali do contrato, né, se ele já tá assinado ou não e direcionar para uma  
**Natan Rodrigues De Oliveira:** Tá,  
**Henrique Luiz Sousa:** tela.  
**Natan Rodrigues De Oliveira:** eu eu posso puxar esse do evento, eu acho que é um pouco mais direto, mas só sobre esse último ponto, Henrique. É, a gente a gente vai, pera aí, deixa eu reformular. A gente vai adaptar essa a o nosso microfront sem a tela de assinatura, sem aquele iframe,  
**Henrique Luiz Sousa:** Bom ponto também, né? Assinatura hoje é por e-mail,  
**Natan Rodrigues De Oliveira:** porque isso porque o que eu tava pensando é eh se a gente for só subir  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** nessa nova arquitetura com a tela de com frame eh eh talvez acho que faça sentido mais fazer parte da história da Renata, porque aí ela já faz as duas coisas ali e já fica tudo pronto,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** porque se eu fizer, acho que a gente vai estar compartilhando o contexto.  
**Henrique Luiz Sousa:** Uhum. É, eu acho que faz sentido isso entrar já junto com a assinatura em tela, né? Aí a gente já faz esse controle de quase um controle de estado, né?  
**Natan Rodrigues De Oliveira:** Não.  
**Henrique Luiz Sousa:** para saber ali a as o ponto onde tá o contrato e que tela nós deveríamos carregar  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** pro usuário. Acho que pode entrar junto por e aí a gente fala  
**Natan Rodrigues De Oliveira:** Ah, fechou.  
**Henrique Luiz Sousa:** este  
**Natan Rodrigues De Oliveira:** Beleza. Então, só para só para ficar aqui eh registrada, eu vou pegar essa questão do evento do back end,  
**Henrique Luiz Sousa:** caraum.  
**Natan Rodrigues De Oliveira:** né, para avisar que a nossa tela já foi concluída e a Renata pega a questão do dessa tela de feedback, né, pós frame. Fechou?  
**Henrique Luiz Sousa:** Beleza. Valeu pessoal. Bom dia para todos.  
   
 

### A transcrição foi encerrada após 00:20:38

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
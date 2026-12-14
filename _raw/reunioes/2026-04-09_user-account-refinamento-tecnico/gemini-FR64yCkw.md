# ð Observações  

 9 de abr. de 2026

## \[User Account\] Refinamento Técnico

Convidados [User Account Squad](mailto:user-account-squad@creditas.com) [Lucas Souza](mailto:lucas.souza2@creditas.com) [David Alves Pereira](mailto:david.pereira@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[User Account\] Refinamento Técnico](https://www.google.com/calendar/event?eid=MGlhYjhsMXJ1bWg2cWtkZTZzc205dG9xZGtfMjAyNjA0MDlUMTgwMDAwWiBhbmRyZS5jYXJkb3NvQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.4op2f32twhpl) 

  

### Resumo

A reunião estabeleceu a estratégia para a comunicação assíncrona utilizando AB e BFF, focando na segurança dos dados e na redução do polling excessivo via canal de notificação.  
  
**Estratégia Assíncrona e Segurança**  
Foi determinado que o canal de comunicação assíncrona AB deve enviar apenas um ID ou 'ping', exigindo que o front-end realize uma consulta de confirmação a um end point seguro. Essa abordagem substitui 15 a 16 requisições de polling por apenas 2 requisições no cenário feliz.  
  
**Definição do Channel e Autenticação**  
A chave de combinação para o nome do channel será o nome do step do orquestrador seguido pelo Deposit Account ID. Foi decidido que o BFF deve criar o channel e gerar o token para que o front-end apenas se inscreva (subscribe), garantindo a segurança das permissões do token.  
  
**Fluxo de Comunicação Definido**  
O fluxo estabelecido requer que o front-end gere o nome do channel, o BFF crie o channel e retorne o token para inscrição. A Loan Application publicará apenas um sinal de finalização (OK) no channel, forçando o front-end a consultar o end point final para obter o status seguro.

### Detalhes

  - **Estratégia de Comunicação Assíncrona e Uso do AB:**:  A discussão inicial focou na estratégia de usar uma solução assíncrona para comunicação, considerando a implementação de um Backend For Frontend (BFF). Foi determinado que a principal preocupação seria a segurança dos dados transmitidos, decidindo que o canal deveria enviar apenas um identificador (ID) ou um "ping" para evitar a exposição de informações sensíveis, como o status final, exigindo que o \*front-end\* realize uma consulta de confirmação (sonda) a um \*end point\* seguro para validar o status. O Rudolfo Borges Oliveira sugeriu que a Lap faria a consulta de confirmação, sendo chamada uma vez para o \*polling\* e outra vez para a confirmação ([00:06:20](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.6mt4kw7ycjmx)).
  - **Natureza do AB e Implementação do Channel:**:  Foi esclarecido que o AB não utiliza tópicos tradicionais, mas sim \*channels\* via \*web socket\*. O Thiago Kido explicou que o \*front-end\* pode criar um \*channel\* dentro do AB, tornando-se um \*subscriber\*, e o \*back-end\* deve publicar neste mesmo \*channel\* ([00:01:16](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.gxzd6burr8n)). O consenso foi que o \*channel\* seria criado pelo \*front-end\* no momento da tela de carregamento (\*loading\*) ([00:02:33](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.1rb8pm1nqfja)).
  - **Definição da Chave de Combinação para o Channel:**:  Foi acordado que o nome do \*channel\* (a chave de combinação) deve ser padronizado para garantir que tanto o publicador quanto o consumidor usem a mesma identificação ([00:02:33](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.1rb8pm1nqfja)). A combinação proposta foi inicialmente LAP (Loan Application) e Deposit Account ID, mas evoluiu para o nome do \*step\* do orquestrador (Bank Data ou Bank Data) seguido pelo \*Deposit Account ID\*, visando facilidade e potencial de reuso ([00:05:26](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.7r0n66int9ay)) ([00:16:25](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.95hrv7z9iqyo)). Essa abordagem elimina a necessidade de persistir a chave em um banco de dados ([00:10:39](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.qpnnw8h515jm)).
  - **Melhoria no Número de Requisições:**:  A adoção do AB visa substituir o processo de \*polling\*, que atualmente realiza cerca de 15 a 16 requisições, por um evento único de notificação ([00:07:41](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.hwu3v4lfq12q)). A nova estratégia exigirá apenas duas requisições no "cenário feliz": uma para consultar o status na tela de \*loading\* (que seria a primeira chamada para o \*polling\*) e uma segunda chamada para confirmar o status na tela de confirmação (devido à recarga em caso de F5) ([00:06:20](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.6mt4kw7ycjmx)).
  - **Estratégia de Segurança do Channel:**:  Foi reiterado que o \*channel\* não deve conter informações sensíveis, como o status de aprovação, pois qualquer informação trafegada poderia ser interceptada no \*front-end\*. Mesmo que o status fosse enviado, a segurança exige que o \*front-end\* realize uma nova consulta ao \*end point\* para confirmar a informação e confiar apenas no retorno desse \*end point\* ([00:06:20](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.6mt4kw7ycjmx)) ([00:08:38](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.cdv7swobncx6)). O objetivo do evento é apenas indicar a finalização do processo ([00:09:32](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.8lbc32ptcayw)).
  - **Fluxo de Autenticação para o AB:**:  A autenticação para o AB deve ser feita via BFF, que pode gerar o \*token\* diretamente ou chamando o AB para gerar o \*token\* ([00:17:35](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.me6rc8ben2m4)). A forma mais segura, embora mais demorada, foi considerada a de o BFF chamar o AB para gerar o \*token\*, garantindo que o \*token\* seja aceito ([00:19:10](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.9yflyorygny)).
  - **Permissões de Token e Criação do Channel:**:  Surgiu a preocupação de que o \*token\* fornecido ao \*front-end\* possa ter permissões excessivas (\*capabilities\*), permitindo que um usuário crie \*channels\* aleatórios ([00:20:35](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.rk45f4pnz6nu)). Foi discutida a possibilidade de o BFF criar o \*channel\* em vez do \*front-end\*, simplificando a permissão do \*token\* para apenas \*subscribe\* ([00:21:51](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.5nsneo1gterh)).
  - **Definição de End Point Compartilhado (Shared BFF):**:  Foi proposta a criação de um \*end point\* genérico no componente \*shared\* do BFF para gerenciar a conexão com o AB, devido à natureza específica da operação em relação à autenticação do cliente ([00:23:56](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.jqm3ku16zlpu)) ([00:27:15](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.b7pc2zgy2q5u)). Este \*end point\* compartilhado no BFF receberá o nome do \*channel\* (gerado pelo \*front-end\*) e fornecerá o \*token\* para que o \*front-end\* se inscreva (subscribe) ([00:29:03](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.l7ju9q7gllj4)).
  - **Definição do Fluxo de Comunicação e Mensagem:**:  O fluxo definido é: o \*front-end\* gera o nome do \*channel\* (Bank Data + Deposit Account), o BFF recebe este nome, cria o \*channel\* e retorna o \*token\* ([00:29:53](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.lv5zu017ekcd)). A \*Loan Application\* (LAP) será responsável por publicar uma mensagem (apenas um OK de finalização) no AB, notificação que levará o \*front-end\* a consultar o \*end point\* para o status final ([00:32:50](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.tpk2xc524d6)).
  - **Conteúdo da Mensagem e Eventos de Erro:**:  A mensagem publicada no \*channel\* deve ser o mais simples possível, como um "procedimento finalizado" ou um JSON vazio, pois o \*front-end\* não deve confiar nesta informação ([00:34:17](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.9ftz775b2rw8)). Houve uma discussão sobre a possibilidade de a mensagem incluir o status de erro ou sucesso do processo, mas foi decidido que o cliente sempre fará a consulta de confirmação, independentemente do conteúdo da mensagem ([00:36:28](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.pcgf7uash65v)).
  - **Confirmação Obrigatória do Status:**:  Ficou estabelecido que, para garantir a segurança e prevenir ataques de manipulação, o \*front-end\* deve sempre chamar o \*end point\* de validação após receber o evento do AB ([00:36:28](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.pcgf7uash65v)). O evento do AB serve apenas como um sinal de que o processo terminou ([00:40:03](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.hsc4i8u2yywz)).
  - **Próximas Etapas e Atividades Pendentes:**:  As atividades imediatas envolvem a criação de AP I Keys nas aplicações, especificamente na Loan Application e no Customer Journey ([00:40:50](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.9lzpqbkbky8r)). O Thiago Kido já estava em contato com a Kate para obter as informações necessárias. É necessário listar os \*end points\* específicos do AB para a criação do \*channel\*, \*subscribe\* e publicação da mensagem ([00:41:59](https://docs.google.com/document/d/1zsRAOMnXyKWSIDPkTlfS6AiZw0Kk0xRauG5FR64yCkw/edit?ouid=108913238464406425154#heading=h.h2ok2zt664bu)).

### Próximas etapas sugeridas

  - \[Thiago Kido\] Testar AB: Testar mecanismo de exclusão/cleanup dos canais (channels) do AB após fechar a conexão de escuta (subscribe).
  - \[Thiago Kido\] Solicitar Chaves: Solicitar criação das chaves API (API Keys) necessárias para as aplicações Customer Journey e Loan Application junto à Kate.
  - \[Thiago Kido\] Listar Endpoints: Enviar endpoints para a criação do canal (channel), subscribe e token e o endpoint de publicação da Loan Application para o desenvolvimento das tarefas.
  - \[David Alves Pereira\] Criar Atividades: Criar atividades de implementação (tasks) com base nas definições da reunião.
  - \[David Alves Pereira\] Localizar Documentação: Enviar o link do pacote ou documentação do AB no chat.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_j8vZ4cvkttszNRRd2oGDxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 9 de abr. de 2026

## \[User Account\] Refinamento Técnico - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** mais cedo, mas aí dá pra gente pensar ali nesse nessa estratégia que ele comentou também de ter o BFF. Eh, acho que esse não seria um problema, mas acho que um o grande ponto, na verdade, seria os dados que a gente estaria colocando dentro desse tópico. Independente se a gente iria usar uma fake direto para só só leitura, né? O seente faria via PFF, independente da da forma, a gente iria obter essa IP aqui e a gente teria que consultar depois o end point para confirmar esse esses esse dado, né? Esse essa informação que estaria chegando pra gente. Então viria pra gente, por exemplo, o ID e eu acho que não precisa nem do status porque que a gente a gente vai ter que consultar, né? Então só o ID e a gente pegaria esse ID e faria uma consulta para verificar qual o status, né? que de fato a gente tem ali na nessa decisão. Se for um status de verificado, a gente segue ali com a tela de confirmação. Se for um status de rejeitado, a gente rejeitado dá dá opção de retentado. Acho que é isso,  
**Thiago Kido:** Então,  
**Rudolfo Borges Oliveira:** ó.  
**Thiago Kido:** pelo que eu tava vendo aqui do AB, ele não tem um tópico.  
   
 

### 00:01:16

   
**David Alves Pereira:** Tem não, ele é web socket mesmo.  
**Thiago Kido:** É  
**David Alves Pereira:** E mas ele faz, ele tem até integração com CAFCA, pelo que eu vi aqui, né, que dá para, tipo, em vez de você eh ser um websocket,  
**Thiago Kido:** ele.  
**David Alves Pereira:** tipo, tu publica a mensagem, não publica mensagem, mas tu faz a requisição e o web socket publica num tópico capa, sabe? Tipo, é isso que ele faz, mas é meio rolê assim, é estilo daquele que tem na confluente que tipo tu, ô, esqueci o nome do bagulho agora, velho. Mas tem tipo um os connections lá, né, da client, não sei se vocês já viram lá também, é bem parecido com isso aí que tem como tanto você eh em cima de alguma parada do Rhift, de uma base de dados, ele também publicar uma mensagem no casco assim, é mais ou menos a mesma ideia, sabe? Tipo, é como se ele fosse um conector  
**Rudolfo Borges Oliveira:** É, eu acho  
**Thiago Kido:** Então o que que acontece?  
**David Alves Pereira:** mesmo.  
**Thiago Kido:** o esses seria mais ou menos o equivalente ao ao tópico, né? Por exemplo, o o que é criado dentro do AB são channels, que eles chamam. Então, tipo assim, esse esse o front pode criar um channel aqui.  
   
 

### 00:02:33

   
**Thiago Kido:** Quando entrar naquela telinha de load,  
**David Alves Pereira:** Isso.  
**Thiago Kido:** o front cria um channel dentro do AB e ele mesmo entra como subscriber ali no nesse channel, né? Só que aí tem que ter alguém aqui que vai publicar nesse channel que tem que ter o mesmo nome que foi criado. Então esse esse cara tem que ser combinado, né? Então, por exemplo, se a gente usar uma combinação de LAP com depósito ID lá,  
**Rudolfo Borges Oliveira:** Sì.  
**Thiago Kido:** o depósit account ID, é o mesmo que tem que se ah, se for o a lap que for, a low application que for publicar nesse nesse channel, eh, tem que usar a mesma combinação, né?  
**David Alves Pereira:** É, tanto o publicador quanto o consumidor tem que ter a combinação igual.  
**Rudolfo Borges Oliveira:** É,  
**David Alves Pereira:** Você fala,  
**Thiago Kido:** É,  
**David Alves Pereira:** é uma chave que a gente manda.  
**Thiago Kido:** a gente po é o pode ser criar o channel,  
**Rudolfo Borges Oliveira:** pode criar o  
**Thiago Kido:** ele é criado aí,  
**Rudolfo Borges Oliveira:** cha.  
**Thiago Kido:** provavelmente ele vai ser criado pelo front, né? Na hora que ali na tela de load, ele vai ser criado naquele momento porque você tem que instanciar o o AB e criar o channel e se  
**Rudolfo Borges Oliveira:** Exato,  
   
 

### 00:03:36

   
**Thiago Kido:** inscrever.  
**Rudolfo Borges Oliveira:** exatamente.  
**David Alves Pereira:** Ah, eu achei que era ao contrário. Tipo assim, eu achei que a gente, tipo, a gente criava um channel lá dentro do dashboard lá do ab, sabe? Tipo um nome específico, sei lá, vamos colocar aí Pix que a gente criava lá. E aí o o app se inscrevia nesse Pix, então ele vai tá sempre escrito, né, vamos se dizer assim. Mas faz sentido o que você falou, porque ele só vai tá habilitado a ficar escutando a partir do momento que ele se inscreve, né? Então não,  
**Rudolfo Borges Oliveira:** Sì.  
**David Alves Pereira:** ele não vai est a todo momento escutando.  
**Rudolfo Borges Oliveira:** É exato.  
**David Alves Pereira:** M.  
**Rudolfo Borges Oliveira:** Quando como eu falei de tópico, na verdade acho que foi cham que tinha escutado ali que associópico. Agora acho que esse ponto de ter a um channel for  
**Thiago Kido:** Ja.  
**Rudolfo Borges Oliveira:** e deposit account,  
**David Alves Pereira:** He.  
**Rudolfo Borges Oliveira:** acho que vale a gente entender como fica isso lá no dashboard, se isso aparece lá,  
**Thiago Kido:** Aparece aqui, ó. Vou mostrar aqui para  
**Rudolfo Borges Oliveira:** porque daí se começar a aparecer channels no dashboard,  
   
 

### 00:04:34

   
**Thiago Kido:** vocês.  
**Rudolfo Borges Oliveira:** a gente começa a ter um monte de channel que vai ser cada lap depois de acalel  
**Thiago Kido:** Eu acho que ele, eu acho que ele já tá, ó. Isso aqui é produção aqui, ó.  
**Rudolfo Borges Oliveira:** Ah, tá.  
**Thiago Kido:** Ele vai criando para cada um,  
**Rudolfo Borges Oliveira:** Ver,  
**Thiago Kido:** ó.  
**Rudolfo Borges Oliveira:** mas não aparece o o nome,  
**Thiago Kido:** Cara,  
**Rudolfo Borges Oliveira:** né?  
**Thiago Kido:** eu cheguei uma hora aqui que eu entrei em um lugar que ele aparece. Eu não não lembro qual que era o caminho,  
**Rudolfo Borges Oliveira:** É,  
**Thiago Kido:** mas ele aparece aqui em algum  
**Rudolfo Borges Oliveira:** ó, mas vale um teste ali,  
**Thiago Kido:** lugar.  
**Rudolfo Borges Oliveira:** Kid. Dá para perceber que ele vai excluindo também, né? Então tem  
**Thiago Kido:** É depois que você,  
**Rudolfo Borges Oliveira:** que  
**Thiago Kido:** eu acho que ele deve ser alguma coisa lá do SDK, né? Porque quando você termina ali de escutar, você tem que fechar a conexão, né?  
**Rudolfo Borges Oliveira:** fazer um  
**Thiago Kido:** Não close ali.  
**Rudolfo Borges Oliveira:** subscribe  
**Thiago Kido:** E aí eu acho que ele meio que automaticamente ele vê que não tem mais ninguém ali inscrito nem publicando.  
   
 

### 00:05:26

   
**Thiago Kido:** deve  
**Rudolfo Borges Oliveira:** e aí acho acho que boa. Eu gostei também da ideia porque daí a gente só só tem uma um único cliente ali escutando,  
**Thiago Kido:** fechar.  
**Rudolfo Borges Oliveira:** né? Acho  
**David Alves Pereira:** É, e aí, tipo, a gente só vai ter que definir, tipo,  
**Rudolfo Borges Oliveira:** que  
**David Alves Pereira:** uma combinação para para que a Loan consiga publicar igualzinho, né? Vamos se dizer assim. Então,  
**Rudolfo Borges Oliveira:** tem fechar o  
**David Alves Pereira:** tipo, antes da LAP e do account ID, pensando mais em plataforma mesmo,  
**Rudolfo Borges Oliveira:** padrão.  
**David Alves Pereira:** né? Talvez vale, né, a gente mandar um um inicial, tipo assim, de dados bancários ou de alguma coisa nesse sentido, sabe?  
**Rudolfo Borges Oliveira:** Não  
**David Alves Pereira:** Ah, não, mas já é o account ed,  
**Rudolfo Borges Oliveira:** entendi.  
**David Alves Pereira:** já é os dados bancadas. Calma, não ficou de boa mesmo.  
**Rudolfo Borges Oliveira:** É o deposit account, né?  
**David Alves Pereira:** É que já é o dado bancário,  
**Thiago Kido:** Eh  
**Rudolfo Borges Oliveira:** Deposit. Isso.  
**David Alves Pereira:** né?  
**Thiago Kido:** Ja.  
**Rudolfo Borges Oliveira:** Só que aí no chain a gente manda o quê?  
   
 

### 00:06:20

   
**Rudolfo Borges Oliveira:** Só manda uma confirmação, uma uma mensagem para ele sondar, né? fazer a sonda e a gente não pode mandar nesse nesse canal nenhuma informação, só um ping ali para pro clientar o resultado.  
**Thiago Kido:** É só tipo um terminei e não pode nem ter o a status,  
**David Alves Pereira:** Eh  
**Rudolfo Borges Oliveira:** Isso dá para ter status,  
**Thiago Kido:** tipo, que foi aprovado. Да.  
**Rudolfo Borges Oliveira:** só que não dá para confiar, né? Eu posso, dá para pegar o status, mas eu vou ter que pingar, eu vou ter que fazer a sonda para poder verificar de fato qual é esse status e aí confiar no retorno do end point. Esse mesmo point que a gente usa hoje, precisa criar um novo end point, só que a gente chama ele várias vezes. Eu vou esperar o o a a o evento do da AB para daí chamar uma vez só. Na verdade, para chamar duas vezes.  
**David Alves Pereira:** É bom porque a gente não É bom porque a gente não prefere informação sensível,  
**Rudolfo Borges Oliveira:** Oi,  
**David Alves Pereira:** né, dentro do você que diz assim.  
**Rudolfo Borges Oliveira:** exatamente. É, eu vou chamar duas vezes porque a gente vai chamar na tela de pulling, que hoje é de pulling, né? a tela de loading lá para pegar o status, saber para onde vai saber para onde redirecionar essa men essa o cliente e se ele for pra tela de confirmação, ele chama novamente.  
   
 

### 00:07:41

   
**Rudolfo Borges Oliveira:** Porque eu passo o account, deposit account na URL, porque se o cara fizer um F5 ali naquela tela de confirmação sei lá, por engano e atualizar a tela, ele iria perder tudo, ele estaria tudo em memória, ele perderia todo o processo. E aí eu tô passando deposit, ele recarrega a tela sempre que cai ali com deposit account, passo na RL, então vai chamar duas, só que ele tá chamando 15 hoje, né?  
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** Então acho que já  
**David Alves Pereira:** o que vai perder o pulling, só vamos dizer assim, né? Vai ser vai ser vai tirar o pulling,  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** vai receber a requisição aí do que terminou, né, o processo, vamos se dizer assim, que finalizou o processo.  
**Rudolfo Borges Oliveira:** Uhum.  
**David Alves Pereira:** E a partir daí você vai buscar informação para saber qual foi o resultado, né?  
**Rudolfo Borges Oliveira:** Exatamente. A gente faria, a gente faz 16 requisições, a gente vai passar a fazer duas, né, no caso no cenário feliz,  
**David Alves Pereira:** Uhum. Se a gente já puder,  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** tipo assim, se você ligar só pro status nesse primeiro momento, talvez a gente já pudesse passar só o status também.  
   
 

### 00:08:38

   
**David Alves Pereira:** Ia ser ia ser uma regressão a menos.  
**Rudolfo Borges Oliveira:** Mas daí se você passa o status, eu eu não posso confiar no no que vem no no que vem no ab, entendeu? Porque por mais que a gente faça um end point de BFF para retornar chave, esse end point pode ser pode a gente essa chave ela tá no vai ser testida no  
**David Alves Pereira:** Entendi.  
**Rudolfo Borges Oliveira:** front, né? Então alguém pode capturar essa chave e sei lá.  
**David Alves Pereira:** Aham. Tu quer garantir, né, que de fato tá aprovado mesmo.  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** Você tá falando de ataque, esse tipo de coisa mesmo.  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** E acho que esse é um processo, é um um ponto de validação de sexo.  
**David Alves Pereira:** Угуm.  
**Rudolfo Borges Oliveira:** Quando a gente cria um bhook, a gente a gente abre um bhook,  
**Thiago Kido:** M.  
**Rudolfo Borges Oliveira:** sempre que a gente recebe uma mensagem nesse, nesse handphook, a gente tem que depois chamar o outro end point confirmando se aquela informação é válida. De fat dá para mandar, não tem, teria problema mandar, só que a gente teria que confirmar.  
**David Alves Pereira:** Não, mas não faz sentido. Então a gente só tem que tipo avisar que acabou,  
   
 

### 00:09:32

   
**Rudolfo Borges Oliveira:** É exato.  
**David Alves Pereira:** vamos se dizer assim, né? Com essa chave de se recebeu é porque acabou. Eh, beleza. Se tiver eh,  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** assim, o que o que eu vi, mas o fluxo pareceu um pouco diferente do que a gente tá pensando e o que a gente tá pensando para mim tá fazendo mais sentido, era que eh pelo que eu vi aqui no backend, tipo, ele já tinha o tipo, é como se ele tivesse recebendo o channel do do Fronte, sabe? Tipo assim, o assim que ele na hora de publicar aqui, ele já tinha o channel. Eu não eu não lembro aqui se ele pegaram na base de dados o time lá de de home lá, se eles pegam da base de dados porque salvou em algum momento ou se Mas na hora de fazer a requisição pro AB ele já tem esse channel, sabe? Tipo assim, ele não chegou a gerar ali naquele momento. O que a gente tá combinando aqui é legal porque vai ser igual, mas tipo assim, de alguma forma ele já tinha essa informação porque o front já tinha informado para ele qual que ia ser o channel, entendeu? antes mesmo de criar. E aí quando recebeu essa informação, ele mandou esse channel que era exatamente esse que ele ia receber lá, entendeu?  
   
 

### 00:10:39

   
**David Alves Pereira:** Tipo,  
**Rudolfo Borges Oliveira:** Entendi.  
**David Alves Pereira:** a gente tá meio que fazendo um combinado, vai ser, sei lá, lapos account id, né? Tá, tá combinado, legal. Mas tipo, se alguma coisa muda nesse meio do caminho, a gente perde essa informação, né? Isso que eles fizeram é um pouco mais seguro, mas um pouco mais trabalhoso. Tipo assim, sei lá, no validate, eh, porque logo depois que você recebe a resposta do validate, você já vai pra parte, né, do abre lá. Então, talvez no validate a gente já tivesse que criar essa chave de passar isso via BFF pra gente salvar em algum lugar para quando receber essa informação a gente dê essa chave para poder mandar pro lado, entendeu? Sabendo que tipo Front já vai ter criado essa conexão com esse channel lá,  
**Rudolfo Borges Oliveira:** Угуm.  
**David Alves Pereira:** né? É, é mais ou menos assim pelo que eu entendi que eles estão fazendo, mas e achei mais fácil do jeito que a gente vai fazer porque a gente não precisa de salvar nenhuma informação. A gente sabe que o achar o channel, né, desculpa, vai ser lap mais mais account.  
**Thiago Kido:** O pior é que na no fluxo como tá hoje de fato vai ter que salvar essa informação mesmo, porque ela é assíncrono, né, lá, né,  
   
 

### 00:11:39

   
**David Alves Pereira:** É  
**Thiago Kido:** na Long Application. vai ter que salvar para depois quando receber o evento recuperar esse cara e  
**David Alves Pereira:** sim.  
**Thiago Kido:** poder.  
**Rudolfo Borges Oliveira:** Então,  
**David Alves Pereira:** Isso se a gente quiser seguir esse que eu falei. Agora,  
**Thiago Kido:** É isso.  
**Rudolfo Borges Oliveira:** Mas  
**David Alves Pereira:** se a gente fizer só um combinado, tipo assim, pô, vai ser lá para ID, mas a ti, os dois já t essa informação e vai conseguir, entendeu? Minha questão é é só isso se perder em algum momento,  
**Rudolfo Borges Oliveira:** é  
**David Alves Pereira:** porque tipo, a gente não tá trafegando essa chave, vamos se dizer assim, tipo, a gente não tá trafegando e não tá persistindo isso em lugar nenhum. Então, se o front erra, o back end erra,  
**Rudolfo Borges Oliveira:** se a gente se a gente usasse só o  
**David Alves Pereira:** a gente perdeu a informação, sabe? É isso.  
**Rudolfo Borges Oliveira:** deposit não faria sentido?  
**Thiago Kido:** Pode ser também é aquele som e o ali.  
**Rudolfo Borges Oliveira:** Dep,  
**David Alves Pereira:** É melhor  
**Thiago Kido:** Simples assim, não  
**Rudolfo Borges Oliveira:** porque independente do não tem nada sensível nesse tópico,  
**David Alves Pereira:** dia.  
**Thiago Kido:** sei.  
**Rudolfo Borges Oliveira:** por mais que a gente tenha essa chave no front end, a gente tem até na URL, mas mesmo que a pessoa consiga acessar e a manipular esse tópico, esse esse channel, a gente vai confirmar isso no backend depois.  
   
 

### 00:12:45

   
**Rudolfo Borges Oliveira:** Ve problema,  
**Thiago Kido:** Deixa eu ver como que tá hoje.  
**Rudolfo Borges Oliveira:** sabe?  
**Thiago Kido:** Ver se eu consigo achar de novo aquele para ver como é que tá sendo  
**David Alves Pereira:** Ah. Assim, eu minha questão não, tipo, nem foi eh questão só de segurança assim,  
**Thiago Kido:** Так.  
**David Alves Pereira:** foi mais persistência de dados mesmo. Tipo assim, eu fiquei com medo disso se perder em algum momento, sabe? Eh, o front gerar de algum jeito errado, o back end fazer alguma besteira, não sei, né? Tipo, a gente não tem essa persistência desse dado, mas é mais fácil se a gente não tiver, mas eu acho mais confiável se a gente tiver. Aí eu não sei para que caminão a gente prefere, tipo, seguir, sabe?  
**Thiago Kido:** Ó, como que tá o que eu volto aqui, velho. Vocês estão vendo? Não, não tá vendo?  
**David Alves Pereira:** que a gente vai publicar essa mensagem,  
**Rudolfo Borges Oliveira:** Não,  
**Thiago Kido:** Tô compartilhando aqui,  
**David Alves Pereira:** né,  
**Rudolfo Borges Oliveira:** agora  
**David Alves Pereira:** se confirmação no consumo do CAFCA,  
**Thiago Kido:** ó.  
**Rudolfo Borges Oliveira:** sim.  
**David Alves Pereira:** né?  
**Thiago Kido:** Ele tem uma Esse aqui eu acho que ele é parece ser de de insurance, né?  
   
 

### 00:13:41

   
**Thiago Kido:** Eu vara aqui.  
**Rudolfo Borges Oliveira:** É, então eu gostei dessa ideia aí,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** cara.  
**Thiago Kido:** Что?  
**Rudolfo Borges Oliveira:** poderia ter o bank tos ou se você pensar já no nome da step, né, que tá lá no orquestrador, seria bem da Acho que aí fica com o nome da porque se quiserem mudar depois o nome do componente fica mais fácil. E aí o na step da do da do orquestrador  
**David Alves Pereira:** É bem queira que tá no Cada coisa tá com nome diferente,  
**Rudolfo Borges Oliveira:** tá  
**David Alves Pereira:** velho. p\*\*\* m\*\*\*\*. Back tá com o nome,  
**Rudolfo Borges Oliveira:** é  
**David Alves Pereira:** o front tá com outro.  
**Thiago Kido:** Os caras não gostaram mesmo do Bank Days, né,  
**David Alves Pereira:** Não,  
**Thiago Kido:** mano?  
**David Alves Pereira:** e assim tá deposite account no na application,  
**Rudolfo Borges Oliveira:** não  
**David Alves Pereira:** tá ligado? Aí no tá bem que ds e agora bem que deira. Mas é legal agora tá ficando  
**Rudolfo Borges Oliveira:** é tanto que o os dados adicionais  
**David Alves Pereira:** bom.  
**Rudolfo Borges Oliveira:** eu eu mandei mensagem pro Marcelinho para certificar de como estava lá na lá no orquestradora Step do orquestrador para fazer igual, né? Tá adiando a aldeira,  
   
 

### 00:14:36

   
**David Alves Pereira:** Ah,  
**Rudolfo Borges Oliveira:** né? Acho que esse ficou casado.  
**David Alves Pereira:** é se a gente soubesse,  
**Rudolfo Borges Oliveira:** Mas isso é fácil de mudar.  
**David Alves Pereira:** tinha feito assim.  
**Rudolfo Borges Oliveira:** É,  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** é o o ID é fácil de mudar. Mas acho que eu faria assim, eu colocaria o nome do componente e o deposite account. Cara, eu acho  
**David Alves Pereira:** Eh, eu eu acho que faz sentido, mas tipo, pensando de uma regra geral,  
**Rudolfo Borges Oliveira:** que  
**David Alves Pereira:** eh a gente tá fazendo muito específico para uma parada, né? Tipo assim, eu tô fazendo para confirmar o resultado do meu bank detays, né? Do meu do bank de do meu deposit account.  
**Rudolfo Borges Oliveira:** isso.  
**David Alves Pereira:** Eh,  
**Thiago Kido:** Ja.  
**David Alves Pereira:** eu tô pensando, tipo assim,  
**Rudolfo Borges Oliveira:** S.  
**David Alves Pereira:** num futuro, se forem usar alguma coisa relacionada e aí aí iam precisar de criar um novo channel com nome bem diferente, né? Tipo, não sei o que vão querer fazer, né? Mas  
**Rudolfo Borges Oliveira:** É que é que quando eu consigo enxergar a possibilidade, sabe? Eu acho que esse é uma coisa até porque a porque não tem nenhuma informação valiosa dentro desse channel,  
   
 

### 00:15:33

   
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** É  
**Rudolfo Borges Oliveira:** A única informação que nós temos é concluímos aqui uma etapa de validação,  
**David Alves Pereira:** verdade.  
**Rudolfo Borges Oliveira:** não sei nem qual o status dela, né? E confirme você. Então acho que não sei se isso seria reaproveitado de alguma forma, sabe? Utilizado de alguma forma em outro local.  
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** Eu acho que essa ideia de ter ali o nome do componente e pô, eu colocaria só o deposit, não sei, porque o deposit é fácil de pegar,  
**David Alves Pereira:** Eu acho que Aham.  
**Rudolfo Borges Oliveira:** né, em qualquer parte do fluxo.  
**David Alves Pereira:** E faz sentido na lua lá, né? Mas aí o do o do eu acho mas eu acho que no futuro vai acabar caminhando pro sentido do  
**Rudolfo Borges Oliveira:** Exato.  
**David Alves Pereira:** do step, né? Talvez do nome do step de bem deira,  
**Rudolfo Borges Oliveira:** Como assim?  
**David Alves Pereira:** né?  
**Rudolfo Borges Oliveira:** Ah,  
**David Alves Pereira:** De É,  
**Rudolfo Borges Oliveira:** acho que eu colocaria o nome do ST.  
**David Alves Pereira:** eu acho que faz sentido da gente colocar bem, é bem deira, né, que você falou.  
**Rudolfo Borges Oliveira:** Exato.  
**David Alves Pereira:** Bem deira tracinho,  
   
 

### 00:16:25

   
**Rudolfo Borges Oliveira:** Bem que deira o deposit account.  
**David Alves Pereira:** né? O o ID,  
**Rudolfo Borges Oliveira:** Pode ir,  
**David Alves Pereira:** né?  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** O idzinho, o ID aí que se que vai ser gerado presente account ID.  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** Boa.  
**Rudolfo Borges Oliveira:** Aí fica fácil pro front e  
**David Alves Pereira:** Eu vou deixar eu não sei se lá aceita, né? Se aceitasse aqui meu case ficava  
**Rudolfo Borges Oliveira:** fica fica  
**David Alves Pereira:** bom.  
**Rudolfo Borges Oliveira:** fácil pro front e fica fácil pro back também, né? Porque acho que o deposita count tem todo toda etapa ali, né?  
**David Alves Pereira:** Sim.  
**Rudolfo Borges Oliveira:** de e aí fica ali só você quiserem mandar a o status no channel pode mandar,  
**David Alves Pereira:** Acho que não faz  
**Rudolfo Borges Oliveira:** mas aí daí acho que é de qualquer forma a gente vai ter que confirmar esse status acho  
**David Alves Pereira:** sentido.  
**Rudolfo Borges Oliveira:** que não vai ter jeito.  
**David Alves Pereira:** Tinha uma uma outra parada que eu vi. Deixa eu ver, deixa eu lembrar aqui que eu até esqueci agora a  
**Rudolfo Borges Oliveira:** Se tivesse uma forma do ABL se conectar diretamente no CFCA,  
**David Alves Pereira:** Угу.  
**Rudolfo Borges Oliveira:** né? É, mas ainda assim teria algum tipo de race condition, né?  
   
 

### 00:17:35

   
**Rudolfo Borges Oliveira:** Porque tem a lap escutando o tópico e tem teria o Lab escutando o tópico também, né? Talvez não houvesse possibilidade de confirmação. Acho que o lá, o próprio Lap pode criar esse  
**Thiago Kido:** Ó, deixa eu fazer uma sequência aqui rapidinho,  
**Rudolfo Borges Oliveira:** evento.  
**Thiago Kido:** só para ver se a gente tá cobrindo que a gente precisa aqui. Primeira coisa que a gente precisa é fazer autenticação.  
**David Alves Pereira:** He.  
**Thiago Kido:** A gente tem que resol tem que ver como que a gente vai fazer esse cara.  
**David Alves Pereira:** M.  
**Thiago Kido:** Na aqui na documentação ele tem duas formas que ele comenta. A primeira é o front chamando o BFF para pegar para e o BFF ele gera esse token sem chamar o. Então eles têm lá, eles mostram qual é o o a forma de gerar esse token ali e ele devolve sem chamar o hábito. Só que aí teria que gerar isso no BFF,  
**Rudolfo Borges Oliveira:** Certo.  
**Thiago Kido:** tá? A segunda é de fato o Front chamando BFF. O BFF que tem o API token chama o  
**David Alves Pereira:** Eu  
**Thiago Kido:** AB e o AB gera esse token e e aí ele devolvido pro pro Front e aí o front consegue abrir o channel.  
   
 

### 00:19:10

   
**Thiago Kido:** tem essas duas  
**David Alves Pereira:** acho a doble mais segura,  
**Thiago Kido:** formas.  
**David Alves Pereira:** mas mais demorada, mas é mais segura, tipo que a gente tem garantia de que aquele token eles vão aceitar mesmo que foi que eles devolveram, né?  
**Thiago Kido:** Boa. Então, vou fazer assim, ó. Que que vai ficar? vai ficar eh o  
**David Alves Pereira:** Угу.  
**Thiago Kido:** BFF fornece o token para Pronto. O abre isso, né? Tá. Segundo passo é o front  
**David Alves Pereira:** Угуm.  
**Thiago Kido:** criando o channel. Tudo isso eu já tô pensando que ele já tá naquela telinha de loading, tá? Channel  
**Rudolfo Borges Oliveira:** Tá  
**Thiago Kido:** assim.  
**Rudolfo Borges Oliveira:** criar o cha fazer o subscriber, basicamente.  
**Thiago Kido:** É, tem que criar o channel e fazer o subscribe.  
**Rudolfo Borges Oliveira:** Ah, faz os dois também. Ah, o nosso token tem permissão para para  
**Thiago Kido:** É,  
**Rudolfo Borges Oliveira:** criar.  
**Thiago Kido:** como assim?  
**Rudolfo Borges Oliveira:** Se o nosso token tem permissão para criar esse channel, que é o token que vai pro pro  
**Thiago Kido:** Ah,  
**Rudolfo Borges Oliveira:** front.  
   
 

### 00:20:35

   
**Thiago Kido:** então esse é o token que o aí tem que tem que entender no quando for criar aquele end point que o BFF vai fornecer e vai chamar o AB, tem que entender como que cria isso, permitindo que o front eh possa criar esse channel e se inscrever, porque eles têm umas paradas chamada de capabilities, né? E aí tem várias permissões ali que você gera o token de acordo com esses caras aí.  
**Rudolfo Borges Oliveira:** É, aí eu acho que a gente pode ter uma falha de segurança, hein, porque eu não sei como é cobrar. ado ali o serviço, né? Não sei como a gente paga pelo serviço, mas se a gente se for por criação de channels, alguém pode interceptar esse token e entender que a gente tem permissão de criar a partir do front e começar a criar chasers aleatórios. Só pode ser uma preocupação exacerbada, mas de certa forma a gente pode ter esse problema.  
**David Alves Pereira:** Vai ser f\*\*\* porque senão ele vai ter que criar dois token o VFF porque ele ia ter que criar Bem que pelo que  
**Rudolfo Borges Oliveira:** Eu  
**David Alves Pereira:** eu vi aqui tem uma forma de autenticação que você faz só sem sem toquinho, tipo, você põe um ap lá na na opção e ele já faz o que você quer, sabe?  
**Rudolfo Borges Oliveira:** acho que acho que não seria um problema, cara, porque a gente a gente sóentaria uma um passo naquele point,  
   
 

### 00:21:51

   
**David Alves Pereira:** Eh,  
**Rudolfo Borges Oliveira:** no post que a gente já tem hoje, que ele faria a criação da deposit account,  
**Thiago Kido:** Так.  
**Rudolfo Borges Oliveira:** faria a chamada pro verify verification e faria a criação do channel junto com autenticação. Retornaria pra gente aí dá para retornar o channel e dá para retornar o  
**David Alves Pereira:** então, mas aí Uhum. É, mas porque assim, para mim criar um chino,  
**Rudolfo Borges Oliveira:** token.  
**David Alves Pereira:** eu vou precisar de um token, certo?  
**Rudolfo Borges Oliveira:** Isso. Mas aí quem vai criar o token, quem vai quem vai criar o channel é o BFF, né?  
**David Alves Pereira:** Sim. Beleza.  
**Rudolfo Borges Oliveira:** W FF ele pode ter um API key,  
**David Alves Pereira:** É, é, é isso que eu queria ver,  
**Rudolfo Borges Oliveira:** aí não sei,  
**David Alves Pereira:** tipo, se só com IP aqui eu já consigo criar um channel ou se eu preciso de pegar um token, sabe?  
**Rudolfo Borges Oliveira:** um token,  
**David Alves Pereira:** Porque se eu precisar,  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** aí eu vou ter que pegar um token e criar o channel.  
**Rudolfo Borges Oliveira:** É um bom  
**David Alves Pereira:** Aí depois vou ter que pegar o token de novo para devolver.  
**Thiago Kido:** É,  
**Rudolfo Borges Oliveira:** ponto.  
**Thiago Kido:** mas você vai precisar passar um token de qualquer jeito pro front para ele se  
   
 

### 00:22:50

   
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** É isso.  
**David Alves Pereira:** de qualquer jeito eu tenho que passar um,  
**Thiago Kido:** inscrever.  
**Rudolfo Borges Oliveira:** Mas o o  
**David Alves Pereira:** mas se eu tiver que criar um channel no BFF pro fon não precisar de criar, talvez vou ter que ter dois token, porque se eu devolver um token pro fonte só de subscribe,  
**Rudolfo Borges Oliveira:** Exato.  
**David Alves Pereira:** eu tenho que ter um token anterior de de para criação do channel.  
**Rudolfo Borges Oliveira:** E pra criação, né?  
**David Alves Pereira:** Mas se eu conseguir criar só com a IPIK, aí delicinha, tá ligado? Mas contudo, entretanto, eu acho que não faz sentido a gente fazer naquele post.  
**Rudolfo Borges Oliveira:** Onde?  
**David Alves Pereira:** Talvez essa conexão com AB faça sentido a gente fazer num naquele pacote de authentication alguma parada nesse sentido, sabe? Porque no naquele não sei num pacote novo ou no authentication porque tipo é relacionado ao ab, né?  
**Rudolfo Borges Oliveira:** no componente de de  
**David Alves Pereira:** É, é porque tipo, é uma autenticação que eu tô te devolvendo,  
**Rudolfo Borges Oliveira:** autentication,  
**David Alves Pereira:** né?  
**Rudolfo Borges Oliveira:** mas daí a gente teria que ter um aí complica porque você precisa ter um um gestor de estado amplo, eh, mais amplo ali, sabe? Porque teria que ter uma um estado gerenciado pelo orquestrador, porque se eu crio esse token no  
   
 

### 00:23:56

   
**David Alves Pereira:** Não, mas tipo assim, a não não você nem precisa token eu tô falando do end point do BFF,  
**Rudolfo Borges Oliveira:** authentication,  
**David Alves Pereira:** entende?  
**Rudolfo Borges Oliveira:** ah, tá, você fala um hand point de autenticação dentro do contexto de Pix ou dentro do contexto  
**David Alves Pereira:** Isso faria mais sentido no BFF lá de autenticação.  
**Rudolfo Borges Oliveira:** do componente de autenticação do ATP.  
**David Alves Pereira:** Aí você chamaria ele em vez de chamar o de o de do BFF para poder pegar esse toquen, entendeu?  
**Rudolfo Borges Oliveira:** Pô, não sei, cara. Eu não sei porque esse token ele vai tá associado a um channel específico, né, que é esse channel que a gente tá criando para bank data, né?  
**David Alves Pereira:** Pior que não, porque o token ele é para você se inscrever, assim, é um token que você vai se inscrever no nome que você escolher lá, entendeu? Eh, porque o subscribe não é em cima do token, pelo que eu entendi, né? Tipo, tu vai usar o subscribe lá para poder aí tu vai passar o ID que você quer do Bank de o ID e o seu token para você poder se inscrever, sabe?  
**Rudolfo Borges Oliveira:** Mas eu posso escutar qualquer chel não.  
**Thiago Kido:** Eu  
**David Alves Pereira:** Não, você tem que passar o channel.  
   
 

### 00:25:06

   
**Rudolfo Borges Oliveira:** Sim, mas aí eu posso passar qualquer chale.  
**David Alves Pereira:** Acho que pode.  
**Thiago Kido:** eu acho que sim,  
**David Alves Pereira:** Aham.  
**Thiago Kido:** viu?  
**David Alves Pereira:** Acho que  
**Rudolfo Borges Oliveira:** Mas ainda assim,  
**David Alves Pereira:** pode.  
**Rudolfo Borges Oliveira:** eu acho que não cabe dentro do componente de autenticação, cabe, porque autenticação é autenticação do cliente, sabe?  
**David Alves Pereira:** Aham, entendi. Ah,  
**Rudolfo Borges Oliveira:** É.  
**David Alves Pereira:** a gente pode fazer no dentro do mesmo fluxo, mas eu pensei mais em em reaproveitamento mesmo,  
**Rudolfo Borges Oliveira:** Você  
**David Alves Pereira:** sabe? Preparado. Agora, se a gente quiser fazer só pro Pix, aí é isso aí mesmo. Mas dá para fazer lá dentro.  
**Rudolfo Borges Oliveira:** tá pensando em ter algo, alguma coisa que possa se aproveitar depois, né?  
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** Faz sentido  
**David Alves Pereira:** é porque tipo assim,  
**Rudolfo Borges Oliveira:** também.  
**David Alves Pereira:** faz sentido até eu criar o channel dentro do desse fluxo que eu tô te falando, mas tipo o token talvez faz sentido ter na autenticação porque, tipo, todo mundo vai conseguir usar. Você chama lá, você vai ter um token que você consegue escutar algum algum channel ou criar, né? Ou ou criar não criar porque vai ser só subscriber, mas eh eu não sei, assim, eu não sei como é que a galera tá pensando em fazer.  
   
 

### 00:26:10

   
**David Alves Pereira:** Se vocês quiserem fazer só pro Pix por enquanto, talvez faz sentido a gente fazer já lá dentro da Falou, no final lá a gente já cria o channel, já devolve o token, né? Ou tem, sei lá, um end point dentro de pics ali que faz isso também, tipo, cria o channel e devolve o token. Você passa o o channel que você quer que seja criado e eu vou te devolver o o token, entendeu? que eu vou criar esse channel e vou e vou devolver o  
**Rudolfo Borges Oliveira:** né? É para para implementar o que o asidex ess estratégia de  
**David Alves Pereira:** todo.  
**Rudolfo Borges Oliveira:** ter um uma gerência compartilhada de autenticação, a gente teria que ter um BFF compartilhado, cara, porque nós temos não,  
**David Alves Pereira:** É porque o de autenticação já é compartilhado. É,  
**Rudolfo Borges Oliveira:** autenticação é específico contenticação.  
**David Alves Pereira:** não, qualquer um, qualquer um consegue chamar. Eu consigo chamar via post, mano.  
**Rudolfo Borges Oliveira:** Não, não,  
**David Alves Pereira:** Você consegue chamar?  
**Rudolfo Borges Oliveira:** tudo bem. O BFF dá para você chamar qualquer end point, mas a regra é que cada componente chame os seus end points.  
**David Alves Pereira:** É.  
**Rudolfo Borges Oliveira:** É tanto que é barra authentication e a partir dali tem a tem as rotas.  
   
 

### 00:27:15

   
**Rudolfo Borges Oliveira:** Dá pra gente criar no shared,  
**David Alves Pereira:** Aham.  
**Rudolfo Borges Oliveira:** tem também um BFF lá. Não tem rota nenhuma sendo usada, só tem o health, mas dá para criar fazer lá. Acho que faz sentido. Você falou, eu só não colocaria dentro do authentication. Acho que eu colocaria dentro desse desse shared ali uma rota nesse PF.  
**David Alves Pereira:** Aham. É, a autenticação lá no Backoffs Platform, eu acho que inclusive é assim,  
**Rudolfo Borges Oliveira:** CFS.  
**David Alves Pereira:** ela o client, né, de authentication que chama, ele tá dentro desse shed do BFF aí, sabe? Eh, só que ele não é um end point,  
**Rudolfo Borges Oliveira:** Eu acho que faz sentido.  
**David Alves Pereira:** não, é só um gate mesmo que tem, né, que é compartilhado, como se dizer assim. Eu nunca fiz um end point lá no shod,  
**Rudolfo Borges Oliveira:** Uhum.  
**David Alves Pereira:** eu não sei como é que como é que ficaria, sabe? essa rota compartilhada lá na hora de colocar, mas dá para fazer também.  
**Rudolfo Borges Oliveira:** Eh,  
**David Alves Pereira:** Só que eh vai ser f\*\*\* que quando você quando você cria aquele módulo de pacote lá,  
**Rudolfo Borges Oliveira:** ai  
**David Alves Pereira:** ele cria um pacote dentro de packages mesmo, sabe?  
   
 

### 00:28:10

   
**David Alves Pereira:** Tipo num lá dentro do shodá.  
**Rudolfo Borges Oliveira:** não, já a gente já tem aqui dentro do package um chard com BFF.  
**David Alves Pereira:** É  
**Rudolfo Borges Oliveira:** A gente só não registrou o BFF dentro do app BFF, né? Se você olhar as rotas lá do appb,  
**David Alves Pereira:** verdade.  
**Rudolfo Borges Oliveira:** a gente não tem, tem biométrics, tem authentication, tem de tem o adicional de tem o bank e tem o offer. A gente só teria que adicionar lá esse o shar das rotas e acho que a gente já teria condições de usar, entendeu? A gente já tem o componente criado. Eu acho que dá para fazer aqui. Não sei se pensaram em algo.  
**David Alves Pereira:** Fala dentro de shared tem um BFF, né? Ah, entendi.  
**Rudolfo Borges Oliveira:** Exato.  
**David Alves Pereira:** Tem um controle e o health control.  
**Rudolfo Borges Oliveira:** Exatamente.  
**David Alves Pereira:** Ah, legal. Já tem.  
**Rudolfo Borges Oliveira:** Isso dá para fazer ali.  
**David Alves Pereira:** Beleza. Dá, dá para fazer.  
**Rudolfo Borges Oliveira:** E aí realmente fica dá para reaproveitar depois no futuro quem quiser se conectar com AB tem esse canal,  
**David Alves Pereira:** Dá mesmo. É. E aí, tipo,  
   
 

### 00:29:03

   
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** a gente espera um um channel, né, e um ID, que vai ser o channel que vai ser criado e e devolve um token, porque aí é um é um end point que cria um channel e da e levava um token paraa inscrição.  
**Rudolfo Borges Oliveira:** Acho que fica bom  
**Thiago Kido:** BFF fornece o token e o channel.  
**David Alves Pereira:** Que que você é o BFF recebe o channel e  
**Thiago Kido:** Certo? Deixa eu mudar  
**David Alves Pereira:** fornece o token.  
**Rudolfo Borges Oliveira:** isso porque agora vai ser genérico.  
**Thiago Kido:** aqui.  
**David Alves Pereira:** É porque ele vai ser genérico. Aqui daí, tipo assim, eu vou devolver, eu não vou devolver para ele porque ele já tem o channel, eu vou devolver só o token. O channel eu vou criar com que ele me passar, entendeu? Como é  
**Rudolfo Borges Oliveira:** O token inspiração do token, né?  
**David Alves Pereira:** autenticado,  
**Thiago Kido:** Não,  
**Rudolfo Borges Oliveira:** Se tiver o do  
**Thiago Kido:** ele recebe de quem o o channel do front.  
**Rudolfo Borges Oliveira:** front,  
**Thiago Kido:** Front vai criar o channel,  
**David Alves Pereira:** é?  
**Thiago Kido:** então não,  
**David Alves Pereira:** Ele não vai criar, né, o channel.  
**Rudolfo Borges Oliveira:** isso um padrão,  
   
 

### 00:29:53

   
**David Alves Pereira:** Ele vai criar um ID e vai passar.  
**Thiago Kido:** tudo bem, mas é o front passar,  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** É isso.  
**Thiago Kido:** então  
**Rudolfo Borges Oliveira:** partner.  
**David Alves Pereira:** O front vai passar o ID do channel. Aí o BFF cria o channel e devolve o token de  
**Rudolfo Borges Oliveira:** No caso ali o do nosso de bank seria bank data e o deposit account,  
**David Alves Pereira:** subscribe.  
**Rudolfo Borges Oliveira:** né, como você colocou ali. E aí o share lá do BFF vai criar esse channel e devolver pra gente um um token para usar depois  
**Thiago Kido:** Tá.  
**David Alves Pereira:** Sim.  
**Thiago Kido:** Então, pera aí. Tá faltando ordem aqui a parada.  
**Rudolfo Borges Oliveira:** no  
**David Alves Pereira:** É porque o BFF eh recebe ali, tá? Tá assim, ó. BFF recebe o channel e fornece o token. É isso. Só pro fonte chamar o ab.  
**Rudolfo Borges Oliveira:** olhando ali pro fluxo de de de bank, né? Eh, a gente vai fazer o post que a gente já faz hoje, fazer criação e verify. A gente recebe o deposit account. Aí é com o deposit account, eu chamo esse share e vai criar o canal e o channel e devolver o token.  
   
 

### 00:30:58

   
**David Alves Pereira:** Uhum.  
**Rudolfo Borges Oliveira:** Vai ser uma chamada depois do post.  
**David Alves Pereira:** É isso aí. Bom, eu acho que que ficou legal assim.  
**Rudolfo Borges Oliveira:** E aí? E aí eu chamo a tela de de loading, na verdade a tela de loading que vai startar esse processo com os effects. Chama a tela de load, ele recebe deposit account, ele chama o shadication, cria o o channel e começa a fazer escutar, né?  
**David Alves Pereira:** É isso  
**Rudolfo Borges Oliveira:** Subscribe  
**David Alves Pereira:** aí.  
**Thiago Kido:** Tá? Então, VF recebe o channel gerado pelo front, certo?  
**Rudolfo Borges Oliveira:** iso.  
**David Alves Pereira:** Uhum.  
**Thiago Kido:** O nome gerado pelo front token. Retorna o token e cria o channel.  
**David Alves Pereira:** Ah.  
**Thiago Kido:** Certo. V. Certo. Beleza.  
**David Alves Pereira:** Угу.  
**Thiago Kido:** Aqui o front faz o subscribe, certo? Chanel. Boa. Aí aqui entra a parte lá do do back end. vai ser a L application que vai publicar  
**David Alves Pereira:** Até que serum assim que você receber a mensagem lá  
**Thiago Kido:** esse  
**David Alves Pereira:** do eh que a gente receber a mensagem ali do Cafa, né, com a resposta aí salva lá no banco de dados e publica a mensagem.  
   
 

### 00:32:50

   
**Thiago Kido:** é só um OK de final de processamento,  
**David Alves Pereira:** publica não, né?  
**Thiago Kido:** certo?  
**David Alves Pereira:** faz a request, né, pro abent.  
**Rudolfo Borges Oliveira:** M.  
**Thiago Kido:** quê?  
**David Alves Pereira:** É, eu só tava me corrigindo assim, é uma aplication eh,  
**Thiago Kido:** Entendi.  
**David Alves Pereira:** na hora que recebe o evento, né, de eh da do resultado lá, ela da política, né, que a gente chama,  
**Thiago Kido:** Mhm.  
**David Alves Pereira:** na hora que ela receber, ela vai salvar os dados na que ela já faz hoje e fazer a request pro AB, né? É request barra publicação,  
**Thiago Kido:** Sim.  
**David Alves Pereira:** eu não sei direito, né? Quero meio que uma request de que um é um publish que que mandou mensagem.  
**Thiago Kido:** Tá. Falta a gente definir a mensagem em si. Como que vocês vai ser o quê? tipo retornar um  
**David Alves Pereira:** Nada pra gente colocar tipo um procedimento finalizado em em eh, como é que é o nome do bagulho?  
**Thiago Kido:** Deixa eu ver se tem uma estrutura da mens  
**David Alves Pereira:** Depois account.  
**Thiago Kido:** aqui,  
**David Alves Pereira:** Ah, é verdade. É um Jason, pelo que eu vi  
**Thiago Kido:** não é?  
   
 

### 00:34:17

   
**David Alves Pereira:** aqui.  
**Thiago Kido:** Mas tem uns campos aqui, ó. Ele não fala exatamente o que  
**David Alves Pereira:** Ah, eu achei que era um Jon.  
**Thiago Kido:** que  
**David Alves Pereira:** Você acredita?  
**Thiago Kido:** channel.  
**Rudolfo Borges Oliveira:** Serem mandar o status, mas assim eu vou confirmar, entendeu? Independente eu vou confirmar, tá?  
**Thiago Kido:** Não dá para mandar alguma coisa simples. É que acho que só precisava definir o que que é que vai ser essa coisa simples.  
**David Alves Pereira:** É porque, tipo assim, meio que o front não vai olhar para isso, sabe? Ele vai receber a mensagem,  
**Rudolfo Borges Oliveira:** Vou dar  
**David Alves Pereira:** então você pode mandar o que você quiser dentro da lua ali,  
**Rudolfo Borges Oliveira:** isso.  
**David Alves Pereira:** você não quiser mandar nada, tudo bem também. Um body vazio. É isso.  
**Rudolfo Borges Oliveira:** Quiser mandar um Jason vazio.  
**David Alves Pereira:** Eh,  
**Rudolfo Borges Oliveira:** Exatamente. Eu só vou receber o evento.  
**Thiago Kido:** Ah,  
**Rudolfo Borges Oliveira:** do  
**Thiago Kido:** mas será que em algum momento a galera não vai querer escutar aquele? Porque assim, ó, o evento de de decisionine, ele tem um evento de sucesso e um de falha.  
   
 

### 00:35:08

   
**Rudolfo Borges Oliveira:** evento.  
**Thiago Kido:** Quando a gente tiver aquela questão da das retentativas, talvez aquele evento de falha de decision passa a ser importante, a gente começa a escutar ele lá na L application e a gente possa depois, de repente retornar esse nesse cara aqui do ABL se teve sucesso ou teve falha. Não exatamente uma falha de Pix inválido, mas uma falha na validação ali, por exemplo,  
**David Alves Pereira:** Uhum.  
**Thiago Kido:** da NETRIN, entendeu?  
**David Alves Pereira:** Eu entendi. É, é assim o que a gente vai devolver aí, eu acho muito sensível, né? Qualquer coisa que a gente devolva dentro do ali, não sei. Eu sei que tem aqui o rod da acredita separado e tal, igual com Caf, né? Que a gente meio que confia no Caf que manda um monte de parada lá, né? Mas assim, eh, pareceu a mesma parada, só que talvez vale a gente mandar um, é, porque de qualquer jeito, quando a gente fala, igual o Rodolfo falou, quando a gente fala do Web Socket, a gente sempre tem que confirmar de novo, né, a parada de qualquer  
**Thiago Kido:** Não, mas você não vai tá mandando o status.  
**David Alves Pereira:** jeito.  
**Thiago Kido:** Eu só tô te falando qual é o o status do processo e não o status do final, entendeu?  
   
 

### 00:36:28

   
**Thiago Kido:** Vou te mandar um OK, eu vou te mandar um erro, entendeu?  
**David Alves Pereira:** Não, mas para ele tanto faz, ele sabe porque, tipo assim, ele tem que saber que terminou porque ele vai consultar, aí ele vai saber se foi um sucesso ou um erro, né? E aí ele vai tomar a  
**Thiago Kido:** Não, mas mas o mas o a grande questão é que se de repente retornar um  
**Rudolfo Borges Oliveira:** Eu  
**David Alves Pereira:** decisão.  
**Thiago Kido:** erro, ele não precisa chamar para poder ver que teve um erro, entendeu?  
**David Alves Pereira:** Então,  
**Thiago Kido:** Ele já direciona pra tela de  
**David Alves Pereira:** mas foi literalmente o que o Rodolfo falou,  
**Rudolfo Borges Oliveira:** vou chamar de qualquer jeito.  
**Thiago Kido:** erro.  
**David Alves Pereira:** porque ele tem que confiar, porque o AB pode ser usado e, sei lá, pensa num ataque, aí, tipo assim, ele vai devolver todo o sucesso e você vai seguir sua vida,  
**Rudolfo Borges Oliveira:** É,  
**David Alves Pereira:** entendeu? Ou ele vai devolver tudo o erro e ninguém vai conseguir continuar mesmo dando sucesso.  
**Rudolfo Borges Oliveira:** aí eu vou é,  
**David Alves Pereira:** Se ele intercepta essa mensagem,  
**Rudolfo Borges Oliveira:** se alguém conseguir, por exemplo,  
**David Alves Pereira:** né?  
**Rudolfo Borges Oliveira:** inscrever nesse chaner, ele vai colocar um erro. O cara vai pra tela de erro, chama um erro do orquestrador, finaliza o processo e na verdade esse processo foi validado com sucesso.  
   
 

### 00:37:27

   
**Rudolfo Borges Oliveira:** É, são situações eh hipotéticas, mas a gente isso pode acontecer. A gente tá falando ali de um de uma área onde a gente não tem domínio, né, que é o front, a gente não tem controle. Eh, eu assim, eu independente do que do que rolar, eu vou esperar 15 segundos. Se você me retornar, ó, terminei. Se você me retornar um evento, qualquer coisa, né, nesse tópico, nesse channel, eu vou confirmar. Se a confirmação for positiva, OK, tela de confirmação. Se for negativa, se forado, tela de retentativa. E se você não me retornar nada em 15 segundos, é um error. Não, como a gente não tem controle de retentativa hoje, é um erro, entendeu?  
**David Alves Pereira:** Só um outro cenário que vale pensar no fronte é tipo assim, por algum motivo, sei lá também, eh, tipo assim, você recebeu o evento e na hora que você foi consultar ainda tá validate, tinha lá, sabe? Aí tem que pensar o que que você vai fazer, tipo assim,  
**Thiago Kido:** É o que é o que eu tava falando,  
**David Alves Pereira:** vai retornar pro erro,  
**Thiago Kido:** pô. Você é que é o que vai  
   
 

### 00:38:25

   
**David Alves Pereira:** tipo assim,  
**Thiago Kido:** acontecer.  
**David Alves Pereira:** não,  
**Rudolfo Borges Oliveira:** Não,  
**David Alves Pereira:** não vai acontecer não,  
**Rudolfo Borges Oliveira:** não tem como isso.  
**David Alves Pereira:** porque você vai persistir na tabela,  
**Thiago Kido:** Não,  
**David Alves Pereira:** o dado depois vai  
**Thiago Kido:** mas se mas se você se você receber,  
**David Alves Pereira:** publicar.  
**Thiago Kido:** se uma hora a galera quiser escutar o evento de erro, ele não terminou a validação,  
**David Alves Pereira:** Ah, agora eu entendi o que tu tá falando aqui por causa do decisione.  
**Thiago Kido:** entendeu? É isso. É o erro lá na netrino,  
**David Alves Pereira:** Aham.  
**Thiago Kido:** não é uma validação que não que foi rejeitada,  
**David Alves Pereira:** Uhum.  
**Thiago Kido:** entendeu?  
**Rudolfo Borges Oliveira:** Mas por que esse erro esperaria um evento do do Ablin?  
**David Alves Pereira:** Não é, é porque assim eh pensa no fluxo anterior, tipo assim, esquece o AB, tipo assim, quando a gente eh faz uma requisição lá, a gente vai chamar a política, certo? E aí a gente tem um retorno dessa política num ambiente controlado.  
**Rudolfo Borges Oliveira:** Ага.  
**David Alves Pereira:** Então a gente vai receber um sucesso ou um erro, beleza? um sucesso ou um rejeitado, um aprovado a um rejeitado.  
   
 

### 00:39:16

   
**Rudolfo Borges Oliveira:** Ага.  
**David Alves Pereira:** Mas pensa num cenário onde eh a letrin deu muito problema. E aí o que que Deci joinar tem? Ele ele só devolve uma resposta na naquele de sucesso rejeitado, aprovado ou rejeitado quando ele tem uma resposta. Se ele não tem, ele fica publicando numa fila de erro. E é isso que o Quido tá falando. Quando a gente decidir consumir dessa fila de erro,  
**Rudolfo Borges Oliveira:** Certo.  
**David Alves Pereira:** tipo, o que que a gente vai fazer, entendeu? Aí ele teoricamente a gente também teria que publicar no AB para quando tivesse a retentativa fazer alguma coisa, mas eu acho que isso é pro futuro.  
**Thiago Kido:** É,  
**David Alves Pereira:** Tipo assim,  
**Thiago Kido:** já também daria daria também para para alterar o status para erro,  
**David Alves Pereira:** a gente não tá escutando a fila de erro agora, de qualquer  
**Rudolfo Borges Oliveira:** É,  
**Thiago Kido:** né?  
**David Alves Pereira:** jeito.  
**Thiago Kido:** Lá no na L application na hora que você for consultar, você vai encontrar erro. Aí não precisaria também depender da mensagem do  
**Rudolfo Borges Oliveira:** isso. Exato.  
**David Alves Pereira:** É,  
**Rudolfo Borges Oliveira:** Acho que esse é o fluxo.  
   
 

### 00:40:03

   
**Thiago Kido:** AB.  
**David Alves Pereira:** só que nunca vai ser publicado  
**Rudolfo Borges Oliveira:** Acho que quem quem vai escutar o evento,  
**David Alves Pereira:** também.  
**Rudolfo Borges Oliveira:** quem conhece o domínio ali de integração com faz integração com com Decision é é a LAP. A láp que vai entender se vai colocar validado,  
**David Alves Pereira:** Aham.  
**Rudolfo Borges Oliveira:** vai colocar rejeitado, se vai colocar como erro. Eu só preciso de um evento para bater lá e confirmar,  
**David Alves Pereira:** Aham.  
**Rudolfo Borges Oliveira:** sabe?  
**David Alves Pereira:** É isso mesmo.  
**Rudolfo Borges Oliveira:** Acho que é isso. Não preciso saber se foi um evento de erro,  
**David Alves Pereira:** É que acabou o  
**Rudolfo Borges Oliveira:** se a neutrina tá fora. Só preciso de evento, ó. Tá aqui, terminando,  
**David Alves Pereira:** processo, né?  
**Rudolfo Borges Oliveira:** acabou. Depende.  
**David Alves Pereira:** que o processo tá finalizado.  
**Rudolfo Borges Oliveira:** Foi com erro, sucesso, ajeitado, acabou o processo.  
**David Alves Pereira:** Mandar tipo um finalizado só aí se quiser, sei  
**Rudolfo Borges Oliveira:** É exato. E aí eu vou confirmar.  
**David Alves Pereira:** lá.  
**Rudolfo Borges Oliveira:** E se chegar nos 15 segundos, que é a regra de hoje, a gente dá um error e devolve pro orquestrador.  
   
 

### 00:40:50

   
**Thiago Kido:** Beleza,  
**Rudolfo Borges Oliveira:** E essa regra também se  
**Thiago Kido:** então dá para mandar qualquer coisa,  
**Rudolfo Borges Oliveira:** aplicável.  
**Thiago Kido:** entendeu?  
**David Alves Pereira:** Então, beleza. Então, a gente meio que tem as atividades já que a gente precisa de fazer, né, também já eh uma atividade anterior é só a criação dessas AP e key nas aplicações, tanto na lo application quanto no customer ridit. A gente precisa desse dado aí.  
**Thiago Kido:** É o eu tô falando aqui com a Kate, ela vai, ela perguntou quais são as aplicações aqui.  
**David Alves Pereira:** Ah,  
**Thiago Kido:** Aí eu vou passar para ela o customer journey lá e  
**David Alves Pereira:** tá.  
**Thiago Kido:** o e a application provavelmente ela deve criar  
**David Alves Pereira:** É aplication.  
**Thiago Kido:** ali. Boa. São três atividades, então.  
**David Alves Pereira:** É, contando com essa aí, já que você já tá com já tá seguindo, né? Só isso. Tendo essa já dá para tendo essa aí que é as APKs na aplicação, a gente já consegue seguir com isso aí. Já só tem que dar uma olhada depois quais são os end points que a gente precisa chamar.  
**Thiago Kido:** Beleza.  
**David Alves Pereira:** Mas se a gente tem a toc, né?  
   
 

### 00:41:59

   
**David Alves Pereira:** Depois tu manda pra gente aqui, tipo, qual que é o end point para criar o tia, não, qual que é o end point pro subscribe e qual que é o o end point da Luan também application. Talvez isso é importante, só pra gente colocar nas tesques lá, né, que a gente for criar, tipo assim, ah, o end point doble para subscribe e e pro token, para pegar o token e pro para criar o channel é isso aqui. E o para publicar a mensagem publish e é isso aqui, né? Vamos colocar isso. Se bem que eu acho que não é bem um não é bem um end point, né? Eu acho. Não consegui entender muito bem. A gente vai ter que instalar um pacote aqui  
**Thiago Kido:** Acho que vai. Acho que vai.  
**David Alves Pereira:** do porque ele tem o publish, né? O create. Cadê a parada aqui? Eu tinha chave aqui. Ah, tem umas chave aqui,  
**Rudolfo Borges Oliveira:** Aqui tem um pacote pro fronte e pro FS,  
**David Alves Pereira:** né, velho? Não consegue criar mesmo. Não tem do MDO,  
**Rudolfo Borges Oliveira:** né?  
**David Alves Pereira:** do backend Hermes, interface e oferta de seguro. Mensagem, p\*\*\*\*. tá em português aí tá do sozinho, né?  
**Thiago Kido:** Tem mais alguma coisa ou fechamos? Aí eu mando as as  
**David Alves Pereira:** Boa. Acho que vale a gente criar as atividades e só tem que colocar na atividade.  
**Thiago Kido:** atividades.  
**David Alves Pereira:** Eu mandar ali na naquele nosso chat lá onde que a gente acha esse decho desse negócio aqui que eu perdi, né? Tiver fácil aí.  
   
 

### A transcrição foi encerrada após 00:43:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
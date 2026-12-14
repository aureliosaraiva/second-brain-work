# ð Anotações  

 20 de out. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTEwMjBUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.56s5loillv0q) 

  

### Resumo

Aurelio Saraiva e Henrique Luiz Sousa discutiram a baixa participação e a visibilidade da reunião, sugerindo que Pedro recriasse o evento com as configurações corretas, enquanto Henrique Luiz Sousa enviou um ping para Daniely Luz Santos para verificar sua entrada. Aurelio Saraiva forneceu atualizações sobre a plataforma MDO, que está quase pronta para uso em produção, e tanto ele quanto Eduardo Costa relataram problemas de conectividade e desempenho, atribuindo as instabilidades à autenticação do Cloudflare e à falta de *auto-scaling*. Henrique Luiz Sousa compartilhou o avanço da equipe na iniciativa de *servicing*, e Daniely Luz Santos, ao chegar, abordou a caótica reunião de cancelamento de conta, propondo um MVP e o envolvimento de Carol (PPMA), Cíntia e Pedro para organizar as etapas, além de se oferecer para representar a equipe na próxima reunião com a Data PM, Iara.

### Detalhes

  - **Ausência de participantes e visibilidade da reunião** Aurelio Saraiva e Henrique Luiz Sousa notaram que poucos participantes estavam na reunião, levantando a questão de que a agenda estava configurada para ocultar os convidados. Henrique Luiz Sousa mencionou que havia descoberto como ajustar a visibilidade, mas apenas o criador da reunião, Pedro, poderia fazê-lo. Aurelio Saraiva sugeriu que Pedro deletasse a reunião e criasse outra com as configurações corretas, e Henrique Luiz Sousa enviou um ping para Daniely Luz Santos para verificar sua entrada ([00:00:00](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.f9mdxjf7gjbs)).
  - **Atualizações sobre a plataforma MDO** Aurelio Saraiva informou que a plataforma MDO estava funcionando bem, precisando apenas de ajustes finais. Ele mencionou que a ideia era pedir a um consultor para usá-la em produção, em paralelo com a versão antiga, para identificar problemas. Eduardo Costa perguntou sobre os testes, e Aurelio Saraiva explicou que o acesso ao MDO no ambiente de stage era feito via backoffice stage ([00:02:02](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.64azigrg9og7)). Houve problemas de autenticação com o Cloudflare e a CSO, causando instabilidade no acesso ao MDO via backoffice, mas o acesso direto ao MDO funcionava ([00:04:55](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.wfcce51n5peg)).
  - **Problemas de conectividade e desempenho** Henrique Luiz Sousa observou um incidente na Atlas, com a maioria dos serviços fora do ar, e Eduardo Costa confirmou problemas no login do MDO via backoffice ([00:04:55](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.wfcce51n5peg)). Aurelio Saraiva explicou que o login via backoffice tem duas camadas de autenticação, uma via Cloudflare e outra via CSO, e que o Cloudflare estava apresentando instabilidades ([00:06:36](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.eko8vvc7kxml)). Eduardo Costa também relatou que os *deploys* estavam demorando muito para provisionar novos *pods* em produção, o que Aurelio Saraiva atribuiu à falta de *auto-scaling* das máquinas e memória insuficiente ([00:08:16](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.i6aleuqxrx1e)).
  - **Atualizações sobre o status do time e iniciativas** Henrique Luiz Sousa compartilhou que o time estava avançando na iniciativa de *servicing*, focando em um novo *card* com Rodolfo. Aurelio Saraiva perguntou se os impedimentos relacionados a *collection* e *fins* haviam sido destravados, e Henrique Luiz Sousa disse que verificaria, lembrando que Rodolfo havia pedido ajuda a Vinícius. Aurelio Saraiva sugeriu dar um "ping" em Val e Alê para que se resolvessem as pendências que estavam se acumulando no canal de *collection* ([00:10:57](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.bppzmkyho3n6)).
  - **Reunião sobre cancelamento de conta** Daniely Luz Santos chegou e mencionou uma reunião caótica sobre o processo de cancelamento de conta, que estava "dando uma volta e parando no mesmo lugar" ([00:12:18](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.vx946krdl42x)). Ela pretendia envolver a Carol (PPMA) para tentar quebrar as responsabilidades e focar no MVP (Produto Mínimo Viável), que, em sua opinião, não envolvia o cancelamento real da conta, mas sim a mudança na comunicação com o cliente ([00:13:52](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.rnfn4tbtzvei)) ([00:16:10](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.opxe2o1ed9fj)). Daniely Luz Santos também sugeriu que Cíntia, com o apoio de Pedro, organize as etapas do projeto ([00:15:18](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.4fwcoa3rxy3w)). Ela se ofereceu para representar o time na próxima reunião e levar a Data PM, Iara, para ajudar a definir os requisitos ([00:16:10](https://docs.google.com/document/d/1XQFy8vpyy1a55Q_m3J9CNKuxiXrRg1_eEwMj4m1EV1o/edit?ouid=108913238464406425154#heading=h.opxe2o1ed9fj)).

### Próximas etapas sugeridas

  - Henrique Luiz Sousa vai verificar se os PEs dependentes de collection e fins foram destravados, e dará um ping na Val e no Alê de Collection para atenção à questão.
  - Daniely Luz Santos vai tentar chamar a Carol (PPMA) e a Cíntia para quebrar as responsabilidades e definir as etapas do processo de cancelamento de conta, organizando isso para o Pedro quando ele voltar de férias.
  - Daniely Luz Santos vai representar o time na reunião de cancelamento de conta, levando a direção de que o MVP é focado apenas em mudar a forma como o cliente é informado.
  - Daniely Luz Santos vai levar a Iara (Data PM) à reunião, apresentá-la e fará com que Iara comece a desenhar os requisitos com o grupo junto com a GRE.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=b8-oXUmclKcJaYUGAQ1IDxIYOAIIigIgABgFCA&detailid=unspecified)

# ð Transcrição  

 20 de out. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** E aí, bom dia.  
**Henrique Luiz Sousa:** Fala, Aurélio. Bom dia.  
**Aurelio Saraiva:** Só deu nós, hein?  
**Henrique Luiz Sousa:** Oi. Eu não, eu não sei se a Dani vai vir.  
**Aurelio Saraiva:** Só vai ouvir nós aí. Tem mais ninguém?  
**Henrique Luiz Sousa:** O Edu tá aqui, né? Acho que se vier mais alguém é só a Dani, mas eu não consigo ver se as pessoas convidadas para esse para essa agenda aceitaram ou não.  
**Eduardo Costa:** É, tá oculto, né? Que estranho.  
**Henrique Luiz Sousa:** É.  
**Aurelio Saraiva:** É, então já falei pro pro Pedro para ele deletar essa reunião e criar outra, né?  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Nem ele sabe como é que ele fez isso.  
**Henrique Luiz Sousa:** É, é, eu descobri como que ajusta. Você edita o evento, aí a hora que você tem na naquela na área onde tem as pessoas, tem uma tem três opções ali que fala se as pessoas podem editar, podem podem visualizar e convidar outras pessoas. É, é, seria só editar aquilo, mas é só ele que consegue fazer.  
**Aurelio Saraiva:** É só quando vou dar fé, então e aí do Edu MD lá pro proxy até que tá tá  
   
 

### 00:02:02

   
**Henrique Luiz Sousa:** Ai, ai. Vou dar um ping na Dani aqui. Vamos ver se ela vai conseguir entrar.  
**Aurelio Saraiva:** fácil, hein?  
**Eduardo Costa:** Tá fácil.  
**Aurelio Saraiva:** Tá fácil. Não tá difícil não, hein? plataforma não assim ele tá funcionando ali, sabe?  
**Eduardo Costa:** Falta muita coisa.  
**Aurelio Saraiva:** O o só tô fazendo os ajustes fins ali, né? Mas a ideia é pegar um algum consultor, né? E pedir para ele usar em produção, né? Em paralelo, né? Tipo, usar ali em produção, né? Se se ele vê algum problema, usa o a versão antiga, né?  
**Henrique Luiz Sousa:** О.  
**Eduardo Costa:** Ага.  
**Aurelio Saraiva:** Mas a princípio parece que tá funcionando, não tem muita coisa não. Só precisei ajustar as rotas lá mesmo lá, desativar autenticação e parece que o MDO conseguiu resolver todos os outros problemas. Sinal que ele foi bem feito, hein? Ó, pelo pelo próprio mesmo de Sim, tem lá o do de autofim e o de autoet,  
**Eduardo Costa:** Mas por onde que você fez os testes? Ah, tá.  
   
 

### 00:03:18

   
**Eduardo Costa:** Se abrir lá o backofice stage, vai ter o link do MDO.  
**Henrique Luiz Sousa:** Não desce.  
**Aurelio Saraiva:** né? O de home eu não cheguei a olhar para ver se tá tudo funcionando né?  
**Henrique Luiz Sousa:** Ela respondeu aqui, ela já ela já vai entrar aqui.  
**Aurelio Saraiva:** Mas o vídeo alto parece que tá fluindo bem.  
**Henrique Luiz Sousa:** Ela tá saindo de outra agenda.  
**Aurelio Saraiva:** Foi, foi mais difícil pegar permissão em stage do que fazer um mudança premio ideal. Ed. Eh, eu não atualizei as URL que ele não as URL do quê?  
**Eduardo Costa:** Mas dentro do MDO teve que atualizar todas a as URLs que ele se integra.  
**Aurelio Saraiva:** Então você tá falando do dos back.  
**Eduardo Costa:** É.  
**Aurelio Saraiva:** Sim, eu mudei lá, né? Aí tem o arquivo de propriedade lá que eu faço um deploy, né? É exclusivamente pro back, né? Então em vez de eu usar o host lá do do cong, né? Eu coloco só relativo, né?  
**Eduardo Costa:** Угу.  
**Aurelio Saraiva:** Coloco só relativo. Então ali eu substituo, né? Só que eu acho que, cara, eu acho que tem umas, pelo que eu vi, eu acho que tem umas 30, 40 rotas de aplicativo diferente lá, só que eu acho que a maioria não é nem mais usada.  
   
 

### 00:04:55

   
**Henrique Luiz Sousa:** มา  
**Aurelio Saraiva:** ou se tiver alguma ali muito pontual, porque eu configurei eh um cara para caramba diferente ali porque assim eu coloquei, eu configurei quatro rotas e meio que foi suficiente para para tudo funcionar que eu te mandar Oh.  
**Eduardo Costa:** diz 30 serviços diferentes. Угуm.  
**Henrique Luiz Sousa:** Parece que teve um incidente na Atlas. Tô olhando status page dele aqui. Só basicamente só a página de status que que tá OK operacional. O restante tá tudo fora.  
**Aurelio Saraiva:** Eita, parece, eu não sei, tem um problema com cloud player também aí com autenticação Eu tá, tô tendo alguma, algumas instabilidades com a CSO aí, né?  
**Eduardo Costa:** Ш.  
**Henrique Luiz Sousa:** Hum.  
**Eduardo Costa:** É, eu ia falar, eu ia falar isso, eu não consegui não usar abrir o o MDO aqui pelo backofice, depois que ele faz o login, ele não carregou mais não.  
**Aurelio Saraiva:** É, então ele tá meio que tá instável, né? Até mandei lá no tec devol lá para ver se tem alguma relação com o pessoal.  
**Eduardo Costa:** Só que, tipo, abrindo o MDO direto, aí eu consegui abrir. Não sei se tem alguma diferença nos logins.  
**Aurelio Saraiva:** O é que o login do direto do MDO ele passa pelo office só, né?  
   
 

### 00:06:36

   
**Henrique Luiz Sousa:** Что?  
**Aurelio Saraiva:** E o login do BOFS ele tem duas camadas de autenticação. Eu tenho a primeira camada de autenticação é é o via cloud flare, né? E a segunda é viaf, né?  
**Eduardo Costa:** Ah, é o Cláudio Fer, então que tá com problema.  
**Aurelio Saraiva:** Aí o Cláudio F tá na ponta ali servindo tudo. Não, tá dando problema.  
**Eduardo Costa:** É, tem umas ocorrências também no status da Cloud Fair.  
**Aurelio Saraiva:** É, cara, eu acho que essa esse negócio de Virgíia afetou. A se foi Virgínia ali, aperta metade do mundo, né?  
**Eduardo Costa:** Quebrou todo mundo. É.  
**Aurelio Saraiva:** É, eu te mandei ali o que que eu tive que mudar ali de configuração. Foi só aquelas três ali, rotas de backend e sei lá.  
**Eduardo Costa:** Mas tem mais serviços que ele acessa além desse, né?  
**Aurelio Saraiva:** Não tem mais. É isso aqui, por exemplo, aqui só aquele ponto do Cong ali, né?  
**Eduardo Costa:** Aham.  
**Aurelio Saraiva:** O Kong ali ele ele tem vários vários subpf, né? Entendeu? É para document, asset, peron mais, né?  
   
 

### 00:08:16

   
**Eduardo Costa:** Tá.  
**Aurelio Saraiva:** Aí, se eu não me engano, cara, eh, tem, eu te confirmo, tem 11, são 11 aplicações que até agora que eu vi ele acessando aqui, né? Mas não só, mas tem home tarifita, carteritas, acquisition, né, o cor, né? Se engagement, Journey, personal, home risk, topup, feck India, um, os 11 serviços aí, provavelmente deve ter mais aí, tá? Mas eh só que eu não consegui chegar no ponto na tela que eu descobri que deu um erro da operação, sabe?  
**Eduardo Costa:** É, e os deploys também eles estão tá tá demorando bastante para provisionar novos pods. em produção. Então eu fiz uns dois deploys agora de manhã e demorou bastante assim, tipo mais de 5 minutos para ele conseguir criar um pod.  
**Aurelio Saraiva:** É que se não tiver não deve estar fazendo alto esqueiro das máquinas. Aí não deve ter memória suficiente.  
**Henrique Luiz Sousa:** É, é, é, tá vendo agora você passa. Bom, não sei se ela vai conseguir vir, não. Eh, vocês têm algum ponto para para falar de user account hoje?  
**Aurelio Saraiva:** Hum. Não.  
   
 

### 00:10:57

   
**Henrique Luiz Sousa:** Não, boa. Eu ia compartilhar o dashboard do das iniciativas, mas sem gira não tem como. Eh, mas eh trazendo assim um status para vocês dentro do time, acho que vocês estão acompanhando o andamento, né? Mas a gente tá avançando em servicing, né? aqui do pegando um card agora também junto lá com o Rodolfo. E é bom, basicamente é nessa iniciativa que a gente tem trabalhado aí, né, durante a semana.  
**Aurelio Saraiva:** Ô, o o o pessoal conseguiu destravar os pés lá que tava lá dependendo de collection e e fins?  
**Henrique Luiz Sousa:** E hum, eu vou dar uma verificada. Eu eu acho que ainda não. Eu lembro que o Rodolfo comentou na sexta que ia pedir ajuda lá pro Vini, né, Vinícius, mas não sei se já conseguiu liberar ainda.  
**Aurelio Saraiva:** Mas a gente tá mandando lá, eh, deixa até verificar. A gente tá mandando aquele canal collection lá, user account, tá, cara?  
**Henrique Luiz Sousa:** Uhum. User account collections.  
**Aurelio Saraiva:** Eu acho que vale dar um ping na Val, cara, e no alê. ali tá lá em collection, né?  
   
 

### 00:12:18

   
**Henrique Luiz Sousa:** É.  
**Aurelio Saraiva:** E a val assim pede para eles dar uma questão fica acumulando ali, né? E aí não flui, né?  
**Henrique Luiz Sousa:** Uhum. Tá bom. Eu vou vou olhar para isso. Hum. Beleza.  
**Aurelio Saraiva:** É, não tem nada não também.  
**Henrique Luiz Sousa:** Uhum.  
**Aurelio Saraiva:** Beleza, eu vou lá então. Vou lá tentar resolver os problem aqui, ó.  
**Henrique Luiz Sousa:** Beleza.  
**Eduardo Costa:** Опа.  
**Aurelio Saraiva:** Só falou que vai embora que aparece  
**Daniely Luz Santos:** Desculpa, gente, o atraso tava uma reunião caótica começar segunda-feira, mas eu não tenho nenhum ponto grande hoje, não, tá?  
**Henrique Luiz Sousa:** M. Boa.  
**Daniely Luz Santos:** Desculpa se tiver vocês tiverem algum ponto para me trazer.  
**Henrique Luiz Sousa:** Não. Eh, a gente tava falando só falando um pouquinho do dos status do time, né? A gente segue o segue no nos cards ali de servicing, né? E mas também acho que nem ninguém tinha nenhum ponto para para trazer também, não.  
**Daniely Luz Santos:** Na verdade, eu lembrei de um ponto aqui. Amanhã tem uma reunião de processamento, o processo de cancelamento de conta que foi caótica da última vez, lembra, Auréli?  
   
 

### 00:13:52

   
**Aurelio Saraiva:** Lembro, lembro porque eu até perguntar se tava bravo na reunião.  
**Daniely Luz Santos:** Eu acho que essa ela tá dando um uma volta assim, tipo, e parando no mesmo lugar. Eu vou tentar chamar a Eu vi que a Carol agora tá aqui, a PPMA.  
**Aurelio Saraiva:** É que ela tá recorrente. О. О, да.  
**Daniely Luz Santos:** Eh, acho que a gente tem que sair só para próximos passos. Esse negócio tá meio confuso. Eu vou tentar chamar a Carol pra gente talvez quebrar a as coisas em responsabilidade, porque ali tá tipo tá uma grande área cinzenta de quem vai ser responsável por cada coisa ali no cancelamento de conta. E eu acho que tem uma para o MVP não tem nada a ver com a gente.  
**Aurelio Saraiva:** Ah.  
**Daniely Luz Santos:** Tipo assim, a primeira versão é mudar a experiência do cliente, mudar o que a gente fala para ele ali. Tem o moito que vai entrar com a gente, mas hoje eles a a o que é falado parece que eh tá muito mais tá muito mais crítico do que é. Realmente, eu não lembro direito o contexto do que é falado ali, mas eu acho que talvez se a gente quebrar, vou tentar puxar a Carol paraa gente quebrar no que vai ser o foco.  
   
 

### 00:15:18

   
**Daniely Luz Santos:** Primeiro, a gente vai entrar no foco segundo e aí a gente primeiro fazer a primeira solução, depois a gente entra, que e aí a gente vai ter que ter os requisitos muitos muito definidos do que que vai ter  
**Aurelio Saraiva:** É, e ou, né?  
**Daniely Luz Santos:** que acontecer quando solicitar e tal.  
**Aurelio Saraiva:** Sim. E e assim, tem várias áreas desenvolvidas, né? Tem que ter alguém que tá liderando o programa, né? É um programa isso complexo.  
**Daniely Luz Santos:** É exato, exato.  
**Aurelio Saraiva:** É complexo mais para um time só.  
**Daniely Luz Santos:** Eh, eu vi que a Cíntia também tá. A Cíntia acho que é boa para puxar essas coisas. Eu vou dar uma puxada na Cíntia pra gente quebrar assim etapas assim, tipo, ah, gente, primeira etapa é só mudar a experiência.  
**Aurelio Saraiva:** M. É, só que ela ela tá ela tá recorrente a cada duas semanas.  
**Daniely Luz Santos:** Então, vamos seguir aqui e fica a GRE como responsável. Eu também vou alinhar com a GRZ, que na última vez eu chamei a GR para falar se a gente não podia quebrar. Ela concordou. Não, mas eu acho que é isso.  
   
 

### 00:16:10

   
**Daniely Luz Santos:** Loucura essa reunião. Eu fiquei até triste. Aí o Pedro tá de férias agora, né?  
**Aurelio Saraiva:** Sì.  
**Daniely Luz Santos:** Não, mas aí a gente combina que vai cancelar. Eu deixo uma mensagem pro Pedro quando voltar para cancelar que é tipo assim, ó, vamos quebrar e aí faz uma reunião só com essa primeira etapa e aí vai estruturando em etapas. Eu vou chamar a Cíntia aqui para ela organizar isso e ela organiza pro Pedro também quando voltar de férias. Mas acho que é isso, gente. Tirando esse caos. Valeu, gente.  
**Aurelio Saraiva:** Prometo que não vou entrar lá na reunião eu dessa vez eu já porque eu já Ah, eu tenho outras coisas para fazer, gente.  
**Daniely Luz Santos:** Ah, eu ia falar é muito caro para tá na red. Essa reunião ali nem eu queria entrar, só vai entrar porque acho que é bom, importante. Mas pelo amor de Deus, acho que o acho que o Edu também tá. Não tá Edu nessa reunião? O Henrique também tá.  
**Henrique Luiz Sousa:** O Pedro me adicionou nela agora.  
**Aurelio Saraiva:** Henrique doit tem tanta gente ali que não precisava estar e a gente não sabe nem o que tem que fazer.  
**Henrique Luiz Sousa:** Eu eh eu eu acho que eu não estava e o Pedro me colocou porque ele foi de férias.  
**Daniely Luz Santos:** Eh, é, acho que ô, acho que a gente pode combinar que eu represento a gente, mas vamos vamos ser mais eh otimizada, eficiente em reuniões.  
**Henrique Luiz Sousa:** Uhum.  
**Daniely Luz Santos:** Eu vou nessa reunião, represento o nosso time e eu vou tentar levar pra direção, tá gente? a o MVP não é envolvendo real cancelamento de conta, é só mudar a forma como é falado pro cliente, então fica com app. Depois a gente e aí a gente começa a desenhar, mas primeiro precisa quebrar os requisitos. Eu vou levar a Iara também, que vai ser a Data PM que vai tá ajudando aqui a gente. Aí eu vou levar a Iara junto porque daí eu já apresenteiara e aí boto a Iara como a Iara vai começar a desenhar o que que é o requisito com vocês junto com a GRE. As duas já fizeram alguns trabalhos juntos, então acho que funciona bem. Fechou? Valeu. Gente, você não tava nela não, Edu? Sorte.  
   
 

### A transcrição foi encerrada após 00:18:36

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Anotações  

 10 de jul. de 2025

## Reunião em 10 de jul. de 2025 às 10:57 GMT-03:00

Registros da reunião [Transcrição](?tab=t.1asdflhohywb) 

  

### Resumo

Daniely Luz Santos e Eduardo Costa conversaram sobre a coleção de bonecos de Aurelio Saraiva e o alto custo dos itens. Andrew Edberg e Aurelio Saraiva discutiram a verificação de dados no backoffice do novo consignado e a sincronização de dados entre as versões Person V1 e V2. Eles também abordaram a diferença entre "personal" e "account" na plataforma e a confiabilidade dos dados. Daniely Luz Santos sugeriu remarcar a reunião com André Paz, mas Pedro Correia recomendou buscar alternativas para não atrasar as discussões.

### Detalhes

  - **Coleção de bonecos e jogos** Daniely Luz Santos iniciou uma conversa sobre a coleção de Aurelio Saraiva, que inclui itens da Marvel, Death Note, Dragon Ball, Naruto, Pokémon e Bleach. Eles comentaram sobre os altos preços dos bonecos e a experiência de Daniely em viagens onde desistiram de comprar devido aos custos ([00:03:48](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.tgop77bcnpnf)). Daniely expressou o desejo de ter um boneco de The Witcher, mencionando um de R$5.000 que achou "muito f\*\*\*" ([00:06:39](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.fc9a7hshyc0c)). Eduardo Costa e Daniely também conversaram sobre a franquia The Witcher, confirmando que jogaram o segundo e terceiro jogos, e que há um novo jogo a ser lançado ([00:07:29](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.nhpq412legim)).
  - **Verificação de Dados no Backoffice** Andrew Edberg levantou uma dúvida sobre o status "verificado" e "não verificado" dos dados de cliente no backoffice do novo consignado ([00:08:35](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.t3olscqzszx)). Aurelio Saraiva explicou que "verificado" significa que houve validação por OTP (senha de uso único) no telefone ou e-mail, garantindo que o número ou e-mail existe e a pessoa tem acesso a ele. Ele também esclareceu que dados antigos ou informações fornecidas por consultores podem aparecer como "não verificado" ([00:11:41](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.215xothkhah1)). Aurelio ainda mencionou que casos de leads ou autenticações via "lead form" ou "home" também podem resultar em dados "não verificados", pois não há validação ATP ([00:12:56](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.q7d7u6a7rfpf)).
  - **Sincronização de Dados e Contatos** Andrew Edberg questionou se os dados de contratos de migração do novo consignado usam os dados da Person V1 ou se há uma nova verificação. Aurelio Saraiva afirmou que a V2 copia os dados da V1 e os edita a partir da V2, devendo estar "verificado" em todos os casos de consignado novo, com pelo menos um contato (e-mail ou telefone) verificado ([00:12:56](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.q7d7u6a7rfpf)). Andrew destacou que os novos onboards 100% V2 devem ser verificados devido às autenticações obrigatórias. A baixa taxa de contato com sucesso levantou a questão da origem dos dados, e Daniely Luz Santos apontou que o prefixo 303 de ligações pode ser um fator para as pessoas não atenderem ([00:14:14](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.x3kxtep95tq4)). Aurelio sugeriu investigar casos específicos e como os dados da Person V2 estão sendo filtrados ([00:16:07](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.nqr3uov22rgt)).
  - **Person vs. Account e Confiabilidade dos Dados** Andrew Edberg perguntou sobre a diferença entre "personal" e "account" na plataforma. Aurelio Saraiva explicou que "account" são dados que vêm do ALF, sendo uma réplica e read-only, indicando que a pessoa passou pelo fluxo auto-indicado e que telefone/e-mail são válidos ([00:16:07](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.nqr3uov22rgt)). Ele acrescentou que "account" foi replicado para a Person V2 para que os consumidores não precisassem também consultar o ALF. Aurelio também mencionou que se não houver "account", o CPF não possui um login acreditado, mas expressou dúvidas se é possível originar sem autenticação ([00:16:56](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.1qp7zxxpfg94)). Eduardo Costa concordou que não deveria haver dados de Person sem uma conta criada, e Aurelio Saraiva reconheceu que alguns casos iniciais do novo consignado tiveram problemas de sincronização com o ALF, mas que novos onboards não deveriam ocorrer sem "account" ([00:18:04](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.7aysqpwat7lx)).
  - **Próximos Passos e Contato com o André Paz** Daniely Luz Santos informou que André Paz não respondeu e propôs remarcar a reunião para otimizar o tempo, verificando a disponibilidade dele antes de suas férias. Pedro Correia interveio, sugerindo que não se deve travar a discussão pela ausência de André Paz. Ele recomendou explorar alternativas, como falar com Manuel ou César, ou considerar outras abordagens para avançar nas discussões. Pedro sugeriu "pingar" César nas próximas vezes para agilizar o processo ([00:19:11](https://docs.google.com/document/d/13JZ1ceVYM3ZBDn7JiRW89jvM66aMCXHH8tkl_o0yEAk/edit?ouid=108913238464406425154#heading=h.dk9y2j4hx7v3)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ZErFXkWRwANlreaEYU21DxIWOAIIigIgABgFCA)

# ð Transcrição  

 10 de jul. de 2025

## Reunião em 10 de jul. de 2025 às 10:57 GMT-03:00 - Transcrição

### 00:00:00

   
**Daniely Luz Santos:** Bom dia.  
**Aurelio Saraiva:** Oi, Dani, bom dia.  
**Daniely Luz Santos:** Aí por lado  
**Aurelio Saraiva:** Eh, tá bem longe o frio.  
**Daniely Luz Santos:** oposto, né?  
**Aurelio Saraiva:** É, tá bem, tá bem o oposto aqui.  
**Daniely Luz Santos:** Ai, ai.  
**Aurelio Saraiva:** Tá  
**Daniely Luz Santos:** É  
**Aurelio Saraiva:** mais,  
**Daniely Luz Santos:** que  
**Aurelio Saraiva:** tá  
**Daniely Luz Santos:** também  
**Aurelio Saraiva:** mais para, tá mais para inferno.  
**Daniely Luz Santos:** aqui que tá geladinho hoje.  
**Aurelio Saraiva:** Tá, tá gelado aí.  
**Daniely Luz Santos:** Tá, tá bem gelada. Caiu a temperatura de novo, né? tava melhorando, aí caiu de novo. Ah,  
**Aurelio Saraiva:** Seria bom se o planeta voltasse para ela. Era glacial, né? Então seria mais interessante assim eu não ficaria com inveja de vocês aí. AT  
**Daniely Luz Santos:** exatamente já estaria junto todo mundo barco.  
**Rudolfo Borges Oliveira:** Bom dia, pessoal. Tudo bem?  
**Aurelio Saraiva:** bom  
**Daniely Luz Santos:** Joia.  
**Aurelio Saraiva:** dia,  
**Henrique Luiz Sousa:** Oi, gente.  
   
 

### 00:03:48

   
**Daniely Luz Santos:** Bom dia, Ja.  
**Rudolfo Borges Oliveira:** Bom dia,  
**Aurelio Saraiva:** Eh  
**Daniely Luz Santos:** Edo. Ja.  
**Eduardo Costa:** Olá, bom dia.  
**Rudolfo Borges Oliveira:** Opá, bom dia,  
**Daniely Luz Santos:** Aurel, a sua coleção aí dos fundos tem Marvel ou eu tô enxergando errado? Tem um Homem de Ferro no canto, tem  
**Aurelio Saraiva:** Eh,  
**Daniely Luz Santos:** Star  
**Aurelio Saraiva:** tem  
**Daniely Luz Santos:** Wars.  
**Aurelio Saraiva:** vários da e da Marvel. Tem Death Note. Death Note. Aí tem Dragon Ball, Naruto e Pokémon. Ah, tem Bllech também.  
**Daniely Luz Santos:** Ah, aqui em casa a gente fica enrolando assim, sempre fala que vai começar, tipo, só que daí a gente sai para viajar, descobre os preços e desiste. Assim, a gente foi na loja da Nintendo, tipo, ai, não, com certeza lá a gente vai comprar. voltou para casa feliz, sem nada, porque pagar em dólar ainda,  
**Aurelio Saraiva:** É  
**Daniely Luz Santos:** tipo,  
**Aurelio Saraiva:** assim,  
**Daniely Luz Santos:** sem  
**Aurelio Saraiva:** tem  
**Daniely Luz Santos:** condições,  
**Aurelio Saraiva:** uns tem  
**Daniely Luz Santos:** mas acho  
   
 

### 00:06:39

   
**Aurelio Saraiva:** uns  
**Daniely Luz Santos:** muito  
**Aurelio Saraiva:** buraquinhos  
**Daniely Luz Santos:** legal.  
**Aurelio Saraiva:** que são bem caros, né? E aí, eh,  
**Daniely Luz Santos:** É.  
**Aurelio Saraiva:** eu, na verdade, eu comecei quando eu fui, eu fui ali paraa Disneia de Paris, né? E aí dentro da Disney tinha  
**Daniely Luz Santos:** Aham.  
**Aurelio Saraiva:** tinha uns pacotes com todos os bonequinhos, vinha 18 de uma vez só e o preço era o preço era muito bom. Aí eu comprei  
**Daniely Luz Santos:** Ah.  
**Aurelio Saraiva:** esses pacotes aí e aí beleza. Eh, então se fosse comprar isolado cada um ia sair uma fortuna.  
**Daniely Luz Santos:** Ah, eu sou doida para ter um do The Witcher, que para mim foi meu primeiro jogo  
**Aurelio Saraiva:** Mhm.  
**Daniely Luz Santos:** que eu joguei inteiro sozinha assim. E, e tem um assim de R$ 5.000 que eu gosto, que eu já vi na Liberdade, que eu acho muito f\*\*\* assim, mas  
**Eduardo Costa:** Qual que  
**Daniely Luz Santos:** tipo  
**Eduardo Costa:** você jogou?  
**Daniely Luz Santos:** coragem  
**Eduardo Costa:** O dois  
**Daniely Luz Santos:** na  
**Eduardo Costa:** ou  
   
 

### 00:07:29

   
**Daniely Luz Santos:** não.  
**Eduardo Costa:** três? Você jogou o três  
**Daniely Luz Santos:** O  
**Eduardo Costa:** também?  
**Daniely Luz Santos:** dois,  
**Eduardo Costa:** Eu joguei o  
**Daniely Luz Santos:** três  
**Eduardo Costa:** três, não,  
**Daniely Luz Santos:** também  
**Eduardo Costa:** o dois. Mas muito bom.  
**Daniely Luz Santos:** é  
**Eduardo Costa:** Vai ter  
**Daniely Luz Santos:** muito  
**Eduardo Costa:** o  
**Daniely Luz Santos:** bom,  
**Eduardo Costa:** novo,  
**Daniely Luz Santos:** né?  
**Eduardo Costa:** né? Em breve.  
**Daniely Luz Santos:** Eu sou  
**Eduardo Costa:** Uhum.  
**Daniely Luz Santos:** Eu joguei duas vezes. Vai, vai.  
**Eduardo Costa:** Olá,  
**Daniely Luz Santos:** Eu joguei o bem viciadinha. O três eu joguei duas vezes assim. E aí, Andre? Oi,  
**Andrew Edberg:** E  
**Daniely Luz Santos:** Pedro.  
**Andrew Edberg:** aí, Tomar?  
**Daniely Luz Santos:** Eu tinha visto que o pai tinha dado sim ou eu viajei aqui porque acho que precisava do pais aqui também, né, pra gente fechar. que não respondeu.  
**Andrew Edberg:** É o pai de o pai não sei como ele tá vivo até agora tá maluco. Só pancadaria.  
**Aurelio Saraiva:** Vamos. Vamosar.  
**Daniely Luz Santos:** Eh, e aí, que que vocês acham?  
   
 

### 00:08:35

   
**Daniely Luz Santos:** A gente começa. S  
**Aurelio Saraiva:** É, não sei. aqui o pai que tinha trazido os pontos de de dúvida, né, de problemas do passado comarin, né, dar Internet. Угуm.  
**Andrew Edberg:** Ô, ô, Aurélio, uma dúvida, né? Aproveitando que eh quando a gente olha ali no backoffice novo conseg eh consignar trabalhador, a gente tem lá os dados do cliente e tal. Aí tem uns steps ali de verificado, não verificado. A maioria dos casos que a gente viu tava não verificado. É normal porque tipo foi verificado, né? tipo foi verificado  
**Aurelio Saraiva:** Verificado.  
**Andrew Edberg:** porque autenticou o cliente, biometria, etc.  
**Aurelio Saraiva:** Verificado o quê? Como cliente não  
**Andrew Edberg:** o  
**Aurelio Saraiva:** verificado.  
**Andrew Edberg:** o  
**Aurelio Saraiva:** Bom.  
**Andrew Edberg:** dado ali do cliente tem um tem um outro stepzinho lá dentro da plataforma que você clica e vai pro como se fosse paraa edição ali e o histórico  
**Aurelio Saraiva:** M.  
**Andrew Edberg:** do fluxo daqueles dados ali, né, do novo consignado. E aí e lá dentro você tem ali um, por exemplo, o dado do telefone tem lá verificado, não verificado, verificado, não verificado.  
   
 

### 00:11:41

   
**Andrew Edberg:** Esse status, esse status ele tá tá na person.  
**Aurelio Saraiva:** Tá, tá lá, parça. Esse verificado fica, fica lá. significa que houve uma validação de OTP, né,  
**Andrew Edberg:** Uh.  
**Aurelio Saraiva:** naquele número. Ou seja, eh, no telefone ou o e-mail ele existe de verdade, né? E e a pessoa que tem que informou tem acesso a esse e-mail, né?  
**Andrew Edberg:** Aí quando fica não verificado, tem essa possibilidade de ser não verificado.  
**Aurelio Saraiva:** Eh, sim. Eh, por exemplo, dados antigos pode estar com não verificados no caso do porque como tá usando personal ali, né, eh, do consignado, pode ser que, eh, tem algum telefone ou e-mail que foram e já existia antes do novo consignado, sabe? Então, vai tá, por exemplo, não verificado, né? Eh, tem outros casos aí que se for informado pelo consultor também fica não verificado, né? porque o consultor não tem como garantia se existe de fato ou não, né? Eh, e se eu não me engano, existe alguns casos lá no ALF, tá?  
   
 

### 00:12:56

   
**Aurelio Saraiva:** Que ele retorna essa informação com não verificada, tá? Eh, isso  
**Andrew Edberg:** Entendi.  
**Aurelio Saraiva:** isso acontece com os casos, por exemplo, de leads, né, de autenticações criadas via lead form ou de home, né, que cria o usuário automaticamente e aí não também não faz validação ATP, né?  
**Andrew Edberg:** Mas aí aí a dúvida essa galera do novo consignado, é incluindo ali os contratos de migração e tal que a galera tombou, são quase 3.000 já, né? Eh, existe os dados na por V1, mas tem de novo toda essa verificação lá ou não para essa galera que migrou vai usar os dados da porção V1.  
**Aurelio Saraiva:** É, ele só faz uma cópia dos dados da pers V1 para não começar do zero, né? Mas aí ele começa, ele dita tudo a partir da da V2, né? Então na V2 deveria estar com verificado ali, né? os dados, né? Isso em todos os casos do consignado, do consignado novo ali, né? Eh, todas as propostas devem ter pelo menos um contato verificado ou e-mail ou telefone, tá?  
**Andrew Edberg:** Aí os novos onboard 100% V2, né?  
   
 

### 00:14:14

   
**Andrew Edberg:** Então, e aí tudo verificado porque tem que passar pelas autenticações lá obrigatórias.  
**Aurelio Saraiva:** Isso no caso consegnado. Sim.  
**Andrew Edberg:** Show de bola. Eu pergunto porque o pessoal tá questionando a gente aqui porque o índice de contato com o sucesso tá baixo.  
**Aurelio Saraiva:** Uhum.  
**Andrew Edberg:** Ah, mas que dados são esses, né? E tá fal. São os dados que o cara acabou de onbordar. Porque aqui na plataforma a gente usa por V2, né, para fazer os onbard lá pro recupere. E aí o pessoal tem questionado a gente bastante. Eu falei: "Ó, garanto para você são os dados que o cliente acabou de originar, né, que é o que a gente usa, né? Então eles estão: "Ué, mas como que pode, né? O cliente acabou de originar e eu não consigo contato com ele.  
**Aurelio Saraiva:** É, cara, que tem o telefone não vai atender, né? Você principalmente aparece como espan lá ou credilho, sei lá, qualquer coisa assim. Cara, não vai  
**Daniely Luz Santos:** Ah, eu  
**Aurelio Saraiva:** ganhar  
**Daniely Luz Santos:** eu ia eu ia já cpar aqui o 303, né, pessoal?  
   
 

### 00:15:13

   
**Daniely Luz Santos:** Tem que lembrar que agora é a ligação aparece, a gente já tá, né, no 303 lá no no aquele prefixo que é cara de de  
**Andrew Edberg:** Cara de  
**Daniely Luz Santos:** comunicação,  
**Andrew Edberg:** golpe. Cara de  
**Daniely Luz Santos:** né?  
**Andrew Edberg:** golpe,  
**Daniely Luz Santos:** Cara de golpe. Exatamente. Eu não queria falar  
**Andrew Edberg:** car.  
**Daniely Luz Santos:** não, tá claramente. Então acho que tem essa questão porque o telefone é quente da pessoa, a pessoa não querer atender, né? Acho que se a gente tivesse casos eh de não tá funcionando, tipo assim, da pessoa não tá recebendo a ligação, eu acho que daí pode ser um caso para investigar. Acho que nem dá, porque aqui a gente tá numa linha reta, né? A pessoa acabou de verificar o telefone, não tem onde  
**Andrew Edberg:** Ah, sim.  
**Daniely Luz Santos:** onde  
**Andrew Edberg:** É,  
**Daniely Luz Santos:** ter  
**Andrew Edberg:** não tem muito o  
**Daniely Luz Santos:** a  
**Andrew Edberg:** que fazer.  
**Daniely Luz Santos:** jornada.  
**Andrew Edberg:** Se não  
**Daniely Luz Santos:** Eh,  
**Andrew Edberg:** tiver funcionando, é uma questão lá do discador já e tal, galera.  
**Daniely Luz Santos:** é. M.  
   
 

### 00:16:07

   
**Aurelio Saraiva:** É, A gente pode pegar alguns casos aí para dar uma olhada, tá? E até ver, né? Eh, a gente pode fazer um check aqui, né? Como é que vocês estão pegando esse dato lá da Pon V2, né? Como é que vocês estão filtrando o que que é talvez o verificado ou o contato mais recente. Não sei como é que vocês se vocês estão se baseados nessa flag ou não, né?  
**Andrew Edberg:** Qual que é o, aproveitando, qual que é a diferença lá do personal para account, que, por  
**Aurelio Saraiva:** Eh,  
**Andrew Edberg:** exemplo,  
**Aurelio Saraiva:** account  
**Andrew Edberg:** tem  
**Aurelio Saraiva:** é  
**Andrew Edberg:** person,  
**Aurelio Saraiva:** o que vem do alf. Eh, vem do alf, é uma sincronização.  
**Andrew Edberg:** o account é o que vem do Alf.  
**Aurelio Saraiva:** Account é o que vem do alfi, né? E aí é ele é uma réplica, né, do Alfi, né? E é ridol dentro de person, ou seja, não dá para modificar VIPI, né? Eh, mas é uma informação de autenticação, ou seja, né?  
   
 

### 00:16:56

   
**Aurelio Saraiva:** essa pessoa tá conseguiu passar pelo pelo fluxo auto indicado, né? Eh, o telefone e meio são válidos, né? Então, a gente a gente replicou para lá, né? Para para quem tá consumindo peça V2 não precisar ter que consumir também o ALF, por exemplo, para pegar informações de contato mais atualizadas, né?  
**Andrew Edberg:** Legal, legal.  
**Aurelio Saraiva:** O do  
**Andrew Edberg:** É que a gente  
**Aurelio Saraiva:** account  
**Andrew Edberg:** é  
**Aurelio Saraiva:** que fica  
**Andrew Edberg:** que  
**Aurelio Saraiva:** tá disponível  
**Andrew Edberg:** quando  
**Aurelio Saraiva:** na  
**Andrew Edberg:** só  
**Aurelio Saraiva:** V1,  
**Andrew Edberg:** tá  
**Aurelio Saraiva:** tá?  
**Andrew Edberg:** personal, o cara ainda não fez uma autenticação.  
**Aurelio Saraiva:** Eh, se não tá se não tiver account, significa que aquele CPF não tem um login acredit  
**Andrew Edberg:** Então não seria um dado confiável.  
**Aurelio Saraiva:** não sei, não sei se seria um dado confiável não, né? Mas é o ponto, eu não sei  
**Andrew Edberg:** M.  
**Aurelio Saraiva:** se a gente tem alguma forma de originar sem a pessoa tá auticada em algum momento do da do fluxo, né? Eu tenho tenho minhas dúvidas, né?  
   
 

### 00:18:04

   
**Aurelio Saraiva:** Não  
**Eduardo Costa:** É  
**Aurelio Saraiva:** tenho.  
**Eduardo Costa:** isso que eu i comentar. Não deveria chegar um dado de Person em Finops, DSP, etc., sem já ter a conta criada. Então, eh, se tiver algum caso a serra bom a gente analisar.  
**Andrew Edberg:** Vários, vários. A gente teve que fazer um if aqui porque vários onboards do novo consignado, ora tinha o personal, ora tinha o account. E aí  
**Aurelio Saraiva:** Eh, pode  
**Andrew Edberg:** tinha um monte  
**Aurelio Saraiva:** ser.  
**Andrew Edberg:** de dado de novo  
**Aurelio Saraiva:** Eh,  
**Andrew Edberg:** consiliado sem contato.  
**Aurelio Saraiva:** eh, podemos dar uma olhada aí em alguns casos, que assim, no começo, quando a gente liberou o novo consignado ali, né, eh, teve um problema de sincronização com o ALF, né, e a gente acabou tendo que rodar algumas vezes e tiver que corrigir ali, tá? Pode existir algumas peças com uma falha aí nesse nessa S inicial, né? Mas, por exemplo, não deveria mais ter ocorrer nenhum board novo, né? Eh, sem account. Se se tá correndo,  
**Andrew Edberg:** Entendi.  
**Aurelio Saraiva:** deveria ter um a gente deveria dar uma verificada, tá?  
   
 

### 00:19:11

   
**Andrew Edberg:** Boa. Posso ver aqui com time?  
**Aurelio Saraiva:** É, pode ser que seja antigo, tá? Eh, alguns casos mais antigos aí.  
**Daniely Luz Santos:** Pessoal, o André Paz não não respondeu aqui não.  
**Aurelio Saraiva:** É para mim também não.  
**Daniely Luz Santos:** Acho que só pra gente otimizar o tempo aqui que o Andre já passou pra gente todo o conhecimento que ele podia passar. Acho que a gente pode eh remarcar. Eu vou ver com ele a hora que ele me responder aqui, eu vejo com ele um horário se a gente consegue ainda antes das férias dele. Pode ser fechado. Então gente,  
**Andrew Edberg:** Вот.  
**Daniely Luz Santos:** dá tchau.  
**Pedro Correia:** Pera aí, pera  
**Aurelio Saraiva:** Valeu,  
**Pedro Correia:** aí, pera aí, Dani,  
**Henrique Luiz Sousa:** Yeah.  
**Pedro Correia:** Dani, desculpa. Oi, só um ponto. Eu acho que assim, a gente não deveria eh ficar muito muito travado por essa por esse motivo, tá? Acho que assim, se a gente não consegue andar, a gente deveria pensar em algumas alternativas, talvez o Pazle poderia ou indicar outras pessoas ali pra gente falar. Tem o Manuel ali que agora tá em como staff de BSP. Hoje pode pedir para Aval também, mas eu recomendaria a gente não travar muito nesse nesse aspecto assim, a gente pode começar também pensar em outros outros aspectos ali, outras abordagens. A gente pode falar com o Andre aqui para eh falar sobre eu esqueci qual quais são os serviços lá. Eu vi na terça, mas já não esqueci. Mas a gente poderia começar a olhar um pouco mais para esse caso do que ficar muito travado aqui, tá?  
**Andrew Edberg:** Sim. E o César tá aqui na agenda também, né? O César é o cara que pode ser o foco lá em Fofice, tirando p e o  
**Pedro Correia:** Boa.  
**Andrew Edberg:** pode tá de  
**Pedro Correia:** Eh,  
**Andrew Edberg:** férias semana que vem também, né?  
**Pedro Correia:** é, então, nesse caso, eh, eh, Dani, vamos pingar o César das próximas vezes até pra gente conseguir andar um pouquinho mais rápido. Tá boa.  
   
 

### A transcrição foi encerrada após 00:21:47

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
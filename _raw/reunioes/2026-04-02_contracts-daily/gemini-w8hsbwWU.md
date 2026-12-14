# ð Observações  

 2 de abr. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MDJUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.z0dc2w345lup) 

  

### Resumo

O encontro começou com atualizações pessoais sobre a mudança de Maicon Barbosa Fiuza, passando para o status das entregas técnicas cruciais, e terminou com a discussão sobre a disponibilidade para o plantão de sobreaviso.  
  
**Discussão Pessoal Sobre Mudança**  
Os participantes debateram as dificuldades da mudança de Maicon Barbosa Fiuza para o apartamento novo. Henrique Luiz Sousa e Natan Rodrigues De Oliveira discordaram sobre se a fase mais difícil é antes ou depois de empacotar todos os pertences.  
  
**Status de Entrega do Backend**  
Natan Rodrigues De Oliveira implementou em produção o endpoint de solicitação de pagamento manual. Maicon Barbosa Fiuza subiu a opção de cancelamento de contrato para testes e ajustará com travas para evitar requisições em estados terminais do documento.  
  
**Plantão e Migração de Contracts**  
Natan Rodrigues De Oliveira está na 1ª fase da migração dos contracts, focando em comandos nos CJ widgets. A equipe discutiu a necessidade de plantão de sobreaviso para a esteira nova na sexta-feira e sábado, provavelmente via grupo no WhatsApp.

### Detalhes

  - **Atualizações Pessoais e Mudança de Maicon Barbosa Fiuza**: Maicon Barbosa Fiuza relatou que estava em seu novo apartamento (AP novo) para instalar a internet ([00:00:00](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.mptm7nabuh77)). Eles estão se mudando oficialmente no sábado, mas já estão no local para pintar e cuidar de preparativos. Maicon Barbosa Fiuza mencionou que a mudança é desafiadora, compartilhando uma anedota sobre um motorista de Lalamu que questionou a necessidade de ajuda para carregar ([00:01:12](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.1mtglxlaoyec)).
  - **Discussão sobre as Dificuldades da Mudança**: Henrique Luiz Sousa e Natan Rodrigues De Oliveira discordaram sobre o pior momento de uma mudança, com Henrique Luiz Sousa acreditando que o pós-mudança é o mais difícil devido à necessidade de arrumar tudo que está encaixotado ([00:02:10](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.xkhku06fdw2o)) ([00:03:54](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.1qvjhof2fxpx)). Natan Rodrigues De Oliveira argumentou que o momento antes da mudança é pior, pois se está na casa antiga com tudo já empacotado. Renata Dias Batista comentou sobre embalar coisas que acabam sendo necessárias na última semana ([00:03:17](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.5g7qwkea9gv0)).
  - **Organização Pós-Mudança e Doações**: Renata Dias Batista mencionou que demora meses para se organizar após a mudança e que tem feito obras, resultando em muita bagunça ([00:03:54](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.1qvjhof2fxpx)). Henrique Luiz Sousa compartilhou a regra de sua esposa de doar itens não utilizados em um ano. Eles fizeram uma breve referência a um episódio de uma série sobre não querer doar coisas, embora Natan Rodrigues De Oliveira não estivesse lembrando do episódio ([00:04:42](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.daj2bc12vtp8)).
  - **Atualização de Entrega: Solicitação de Pagamento Manual**: Natan Rodrigues De Oliveira informou que subiu em produção o endpoint de solicitação de pagamento manual na manhã do dia da reunião. Com isso, quando a \*flag\* de pagamento manual for habilitada, a nova esteira de \*auto equity\* será ignorada, e o processo será enviado via endpoint ([00:06:35](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.ba2dh1fhz0p0)).
  - **\*\*Atualização de Entrega: Reescrever \*Webhooks\* e Cancelamento de Contrato\*\***: Renata Dias Batista comunicou que começou a codificação para reescrever os \*webhooks\* e que está em andamento. Maicon Barbosa Fiuza reportou que subiu a implementação da opção de cancelamento de contrato para \*staging\* para testes. Maicon Barbosa Fiuza precisará subir novamente o código, pois adicionará travas para evitar requisições caso o documento já esteja em um estado terminal (como assinado ou cancelado) ([00:07:37](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.xv47l3o6u6gh)).
  - **\*\*Atualização de Entrega: Migração de \*Contracts\*\*\***: Natan Rodrigues De Oliveira explicou que está na primeira fase da migração dos \*contracts\*, que consiste em rodar um comando nos CJ \*widgets\* e organizar o resultado. Eles precisam revisar o código e abrir um \*Pull Request\* para revisão da equipe e também para Mateus Alcova ajudar ([00:08:49](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.g3olthd9l790)).
  - **\*\*Confirmação de Acesso e Configuração de \*Flag\*\*\***: Henrique Luiz Sousa perguntou a Natan Rodrigues De Oliveira se o acesso e a configuração da \*flag\* haviam sido concluídos. Natan Rodrigues De Oliveira respondeu que o acesso ainda estava em atendimento e que eles configurariam a \*flag\* após a liberação do acesso. O código subiu para produção com um \*fallback\* que trata a ausência da \*flag\* como desligada ([00:08:49](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.g3olthd9l790)).
  - **Disponibilidade para Plantão de Sobreaviso no Final de Semana**: Henrique Luiz Sousa e Natan Rodrigues De Oliveira discutiram a necessidade de suporte no orquestrador na esteira nova para sexta-feira e sábado. Henrique Luiz Sousa havia combinado com Ronaldo que a equipe ficaria apenas de sobreaviso para esses dias. A comunicação será via Slack ou WhatsApp, sendo mais provável a criação de um grupo no WhatsApp para o plantão de suporte, caso ocorra ([00:09:51](https://docs.google.com/document/d/1Z2V0XB1qYhvPlaBjDnKXWcsaifes_G_wtrgw8hsbwWU/edit?ouid=108913238464406425154#heading=h.l3nbkgyw5c4s)).

### Próximas etapas sugeridas

  - \[Maicon Barbosa Fiuza\] Atualizar Cancelamento: Subir novamente código de cancelamento para staging. Adicionar travas de estado terminal e liberar para revisão.
  - \[Natan Rodrigues De Oliveira\] Revisar Migração: Revisar primeira casca da migração contracts. Abrir Pull Request para equipe e Mateus Alcova.
  - \[Natan Rodrigues De Oliveira\] Configurar Flag: Configurar a flag de acesso assim que o acesso for liberado.
  - \[Henrique Luiz Sousa\] Confirmar Sobreaviso: Validar com Ronaldo sobre trabalho orquestrador. Confirmar status de sobreaviso com a equipe.
  - \[Henrique Luiz Sousa\] Criar Grupo: Abrir grupo no WhatsApp para comunicação da equipe se plantão for confirmado.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=yHZW5oTymCeat2hLFd4WDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 2 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, quem?  
**Henrique Luiz Sousa:** dia ee tá  
**Maicon Barbosa Fiuza:** Bom dia.  
**Henrique Luiz Sousa:** bem?  
**Maicon Barbosa Fiuza:** Tô bem, tô bem.  
**Henrique Luiz Sousa:** Pode  
**Maicon Barbosa Fiuza:** Tô no vind no AP novo hoje aqui já colocar internet.  
**Henrique Luiz Sousa:** mais  
**Maicon Barbosa Fiuza:** Aí eu tô tô em estáo de barril por enquanto aqui no 4G, mas tá tá terminando de instalar  
**Henrique Luiz Sousa:** aí sim.  
**Maicon Barbosa Fiuza:** já.  
**Henrique Luiz Sousa:** Legal, cara. Bacana. Você tá mudando de cidade também, né?  
**Maicon Barbosa Fiuza:** Sim, é, as cidades são bem próximas, né? que aqui no ABC aí eu tava em Mauá ali que de se fosse de carro dá uns 15  
**Henrique Luiz Sousa:** Uhum.  
**Maicon Barbosa Fiuza:** minutos,  
**Henrique Luiz Sousa:** Uhum.  
**Maicon Barbosa Fiuza:** é bem pertinho. Aí eu tô indo para Santo André agora que é um pouco mais próximo de São Paulo,  
**Henrique Luiz Sousa:** Certinho.  
**Maicon Barbosa Fiuza:** né?  
**Henrique Luiz Sousa:** Legal.  
**Natan Rodrigues De Oliveira:** E pessoal,  
**Maicon Barbosa Fiuza:** E aí,  
**Natan Rodrigues De Oliveira:** bom dia.  
   
 

### 00:01:12

   
**Henrique Luiz Sousa:** Bom dia,  
**Maicon Barbosa Fiuza:** Natã?  
**Henrique Luiz Sousa:** Natã.  
**Natan Rodrigues De Oliveira:** Bom dia. Quando que você se muda mesmo, ô  
**Maicon Barbosa Fiuza:** Cara,  
**Natan Rodrigues De Oliveira:** Michael?  
**Maicon Barbosa Fiuza:** sabadão agora, mas hoje eu tô aqui, tô no AP novo já para colocar internet. Aí de noite também eu tenho vindo aqui para pintar, né? Aí eu tô quase me mudando, mas oficialmente eu mudo no sábado.  
**Natan Rodrigues De Oliveira:** Legal, mano.  
**Renata Dias Batista:** Bom dia,  
**Henrique Luiz Sousa:** Bom  
**Maicon Barbosa Fiuza:** Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renata Dias Batista:** Ja.  
**Maicon Barbosa Fiuza:** R.  
**Henrique Luiz Sousa:** dia.  
**Natan Rodrigues De Oliveira:** Ja.  
**Henrique Luiz Sousa:** Essa fase de mudança me traz recordações, mas é gostoso, né? Gostoso. Você vai para um lugar novo, tal,  
**Maicon Barbosa Fiuza:** Terrível.  
**Henrique Luiz Sousa:** casa nova.  
**Maicon Barbosa Fiuza:** Hoje eu acordei 8 da manhã com o cara da Lalamu ligando falando assim: "Ei, mano, precisa mesmo levar alguém para ajudar?" Aí eu falei: "Preco, porque eu paguei, né? Que delícia.  
   
 

### 00:02:10

   
**Henrique Luiz Sousa:** É, não, não precisa não. Fica de bônus para você aí o  
**Maicon Barbosa Fiuza:** Aham. Fica aí para tu o dinheiro  
**Henrique Luiz Sousa:** dinheiro.  
**Natan Rodrigues De Oliveira:** É cada uma, né, cara?  
**Maicon Barbosa Fiuza:** f\*\*\*,  
**Henrique Luiz Sousa:** Pois é. Você fala para ele assim:  
**Maicon Barbosa Fiuza:** bicho.  
**Henrique Luiz Sousa:** "Se você for carregar tudo sozinho, não precisa, fica à vontade." Ai  
**Maicon Barbosa Fiuza:** Aham. Se gan por dois tudo bem.  
**Henrique Luiz Sousa:** ai. Eh, o o ponto o pior ponto, na minha opinião, é o pós-mudança, né? que aí tá tudo ainda precisando dos seus lugares, encachotado, e você tem que ir fazendo cômodo por cômodo,  
**Maicon Barbosa Fiuza:** M.  
**Henrique Luiz Sousa:** arrumando isso aí me lembra muito muito sofrimento que eu já tive aí,  
**Natan Rodrigues De Oliveira:** Eu  
**Henrique Luiz Sousa:** mudei, já mudei várias vezes,  
**Maicon Barbosa Fiuza:** Chega,  
**Henrique Luiz Sousa:** né? Mas depois que a gente deixa tudo bonitinho aí fica fica legal.  
**Maicon Barbosa Fiuza:** né?  
**Henrique Luiz Sousa:** Mas alguns vão algumas semaninhas aí para colocar tudo em ordem,  
   
 

### 00:03:17

   
**Natan Rodrigues De Oliveira:** vou eu vou discordar de você,  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** Henrique. Para mim, o pior é o momento antes da mudança, porque você tá na sua casa antiga, ou seja, você ainda não tá aproveitando o seu novo lar,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** só que tá tudo encachotado.  
**Henrique Luiz Sousa:** Ah, é ruim também,  
**Natan Rodrigues De Oliveira:** E aí,  
**Henrique Luiz Sousa:** cara. É  
**Natan Rodrigues De Oliveira:** e aí assim, você tem que fazer limpeza,  
**Henrique Luiz Sousa:** ruim.  
**Natan Rodrigues De Oliveira:** você tem que esperar o pessoal da mudança, tem que Nossa, para mim é o pior momento.  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** E eu falo com propriedade porque eu já fiz umas cinco, seis mudanças na minha vida,  
**Maicon Barbosa Fiuza:** Ah.  
**Renata Dias Batista:** E aí você embala tudo em ordem certinho,  
**Natan Rodrigues De Oliveira:** viu?  
**Renata Dias Batista:** pessoal.  
**Henrique Luiz Sousa:** É,  
**Renata Dias Batista:** Isso aqui eu não uso nunca.  
**Maicon Barbosa Fiuza:** Eu  
**Renata Dias Batista:** Nunca precisei. E vai. Aí que que você precisa na última semana? Aquele negócio que tá no último.  
**Natan Rodrigues De Oliveira:** Aquele negócio,  
   
 

### 00:03:54

   
**Renata Dias Batista:** Ai,  
**Natan Rodrigues De Oliveira:** é verdade,  
**Renata Dias Batista:** que ótimo.  
**Natan Rodrigues De Oliveira:** que tá numa caixa lá embaixo,  
**Renata Dias Batista:** Odeio quando você acontece.  
**Henrique Luiz Sousa:** verdade.  
**Natan Rodrigues De Oliveira:** abaixo de todas.  
**Maicon Barbosa Fiuza:** me exatamente,  
**Renata Dias Batista:** Exatamente. Gente,  
**Henrique Luiz Sousa:** É,  
**Natan Rodrigues De Oliveira:** M.  
**Maicon Barbosa Fiuza:** eu me encontro com três peças de roupa a usar até sábado. Vamos fazer o revezamento  
**Henrique Luiz Sousa:** eh,  
**Maicon Barbosa Fiuza:** delas.  
**Henrique Luiz Sousa:** mas eu acho muito ruim também isso, viu, Natã? Eu só não colocaria na na minha opinião isso como o pior,  
**Renata Dias Batista:** Eu  
**Henrique Luiz Sousa:** porque pós mudança você já tá cansado, você tá de saco cheio, porque você já tá semanas mexendo com isso, você ainda tem que arrumar tudo.  
**Natan Rodrigues De Oliveira:** É,  
**Henrique Luiz Sousa:** Então esse é isso me traz mais sofrimento.  
**Natan Rodrigues De Oliveira:** entendi, entendi.  
**Renata Dias Batista:** eu demoro mais de meses para poder organizar assim. E aí da última vez a gente organizou mais ou menos e aí eu fiz fiz obra e aí ficou mais um tempão de obra. A minha casa parece você entra parece o quê?  
   
 

### 00:04:42

   
**Natan Rodrigues De Oliveira:** No.  
**Renata Dias Batista:** Mas dentro dos armários tá lá do jeito que que Deus quis e Narnia deixou ficar porque não cheguei lá ainda e não pretendo chegar tão cedo. É muita bagunça. Nossa. E aí você vai vendo tanto de itens que você podia, né, não usar e tal. Aí a maioria dessas coisas eu tô pegando e doando, mas não é é muita coisa mesmo.  
**Henrique Luiz Sousa:** Uhum. É, a minha minha esposa colocou uma regra aqui em casa do que o que a gente não usa e não pega em um ano a gente doa, né? Então, de vez em quando ela vai fazendo os limpas ali. Aí eu tenho que usar alguma coisa meio nada a ver assim, só para não ser doada. Não, tô brincando. Só só brincadeira.  
**Renata Dias Batista:** Tem um episódio de como é que é? Eh, eu patro das crianças que que eles fazem isso assim,  
**Henrique Luiz Sousa:** Ah,  
**Renata Dias Batista:** veste de Michael Jackson para não jogar as coisas.  
**Henrique Luiz Sousa:** verdade.  
**Natan Rodrigues De Oliveira:** Ah,  
**Henrique Luiz Sousa:** Foi muito divertido esse  
**Natan Rodrigues De Oliveira:** não tô lembrando.  
**Renata Dias Batista:** Quase isso.  
   
 

### 00:05:45

   
**Natan Rodrigues De Oliveira:** Eu não tô lembrando desse.  
**Henrique Luiz Sousa:** episódio.  
**Renata Dias Batista:** Esse é bem legal. Yeah.  
**Natan Rodrigues De Oliveira:** Que série boa, né, gente? Eu  
**Henrique Luiz Sousa:** Eu gosto  
**Renata Dias Batista:** É muito bom.  
**Natan Rodrigues De Oliveira:** adoro.  
**Henrique Luiz Sousa:** também.  
**Renata Dias Batista:** É tipo que você pode assistir 50 vezes que você não  
**Natan Rodrigues De Oliveira:** É muito bom.  
**Henrique Luiz Sousa:** Verdade.  
**Renata Dias Batista:** cansa.  
**Henrique Luiz Sousa:** Boa demais.  
**Natan Rodrigues De Oliveira:** Гла  
**Henrique Luiz Sousa:** Pena que acabou sem ter um fim, né? É. Eh,  
**Maicon Barbosa Fiuza:** Caramba.  
**Henrique Luiz Sousa:** a na última temporada, em algum momento lá, eles interromperam, tipo, não não chegou a ter uma conclusão, né,  
**Maicon Barbosa Fiuza:** Hum.  
**Henrique Luiz Sousa:** dos últimos episódios dela,  
**Natan Rodrigues De Oliveira:** Ah ja.  
**Maicon Barbosa Fiuza:** É que aquele tipo de série, né,  
**Henrique Luiz Sousa:** né?  
**Maicon Barbosa Fiuza:** que passa na TV, que tu vê, você viu todos os episódios numa ordem totalmente aleatória, né? Aí, você nunca sabe qual que temporada é qual.  
**Renata Dias Batista:** É, no último ela fica grávida,  
   
 

### 00:06:35

   
**Henrique Luiz Sousa:** Не.  
**Renata Dias Batista:** tipo assim, no último episódio, né? E aí, tipo assim, ela já é avó toda tranquilo, tal. Aí,  
**Henrique Luiz Sousa:** Uhum.  
**Renata Dias Batista:** que que vai acontecer depois disso? Ninguém sabe. Fica aí no  
**Henrique Luiz Sousa:** Né?  
**Renata Dias Batista:** ar.  
**Natan Rodrigues De Oliveira:** Vamos lá, minha gente,  
**Henrique Luiz Sousa:** Vamos lá.  
**Maicon Barbosa Fiuza:** Boeira bateu.  
**Natan Rodrigues De Oliveira:** que a fome aqui tá  
**Renata Dias Batista:** Deixa eu compartilhar aqui.  
**Natan Rodrigues De Oliveira:** braba.  
**Maicon Barbosa Fiuza:** Oh.  
**Renata Dias Batista:** Pelo meno fica de mau humor. Tinha um amigo meu que, nossa mãe, a gente começarava a fazer reunião, tava demorando. Ele ficava de muito mau humor, muito assim, sabe? sem controle. Eh, alguma entrega aqui que alguém quer comentar alguma coisa?  
**Maicon Barbosa Fiuza:** Lado não. No.  
**Natan Rodrigues De Oliveira:** Ah, sim. Eh, eu, perdão, eu já subi em produção hoje de manhã o end point de solicitação de pagamento manual. Então, quando a gente habilitar a flag de pagamento manual, apenas autoe equity nova esteira vai esquipar e a gente manda via end point ali.  
   
 

### 00:07:37

   
**Renata Dias Batista:** Beleza. Eh, aqui é indo em tá comigo o reescrever os webs. Então, ontem eu fiz ali aqueles de para poder ver o que que ia alterar de um pro outro. Comecei a codificação e aí tá em andamento mesmo, não tem muito o que dizer não. O M tem aqui o SGM também e implementar opção de cancelamento de contrato.  
**Maicon Barbosa Fiuza:** Boa. Esse cara eu subi ontem para sta para testar, aí tava dando bom, mas eu fiz alguns ajustes. Aí eu vou subir novamente porque eu não tinha colocado nenhuma trava ali, né, para ver se o documento já tava em algum estado terminal que a gente chama ali, né, se ele já foi assinado ou se já foi cancelado. Aí ele, eu tava deixando fazer request mesmo nesses casos. Aí eu vou colocar essa trava para testar em stage de novo e liberar para review ali.  
**Renata Dias Batista:** Beleza. E esse aqui, migração do contracts com Natão.  
**Natan Rodrigues De Oliveira:** Tá. Esse cara, Eita,  
**Renata Dias Batista:** mesmo.  
**Natan Rodrigues De Oliveira:** ficou até meio, ficou até meio junto aí essa descrição, né? Ó, mas culpa da Iá, não é culpa minha não.  
   
 

### 00:08:49

   
**Natan Rodrigues De Oliveira:** Eh, esse cara eu tô pegando ele e tô fazendo aquela primeira casca. né? Basicamente rodar um comando que tem ali nos no CJ widgets e organizar, né, o o que o que sair desse comando. Eh, eu já fiz aqui, eu só preciso revisar mesmo e aí abre um PR tanto para vocês revisarem, mas também pro Mateus Alcova me ajudar ali, tá? É isso aí. As outras fases eu vou pegando em seguida.  
**Renata Dias Batista:** Beleza.  
**Maicon Barbosa Fiuza:** Boa, mano.  
**Renata Dias Batista:** Ã, alguma coisa que não tá no board? Não.  
**Henrique Luiz Sousa:** Acho que hoje não. Só queria eh confirmar com o Natã.  
**Renata Dias Batista:** M.  
**Henrique Luiz Sousa:** Deu certo o acesso, conseguiu configurar a flag lá. Tranquilo.  
**Natan Rodrigues De Oliveira:** Eh, ah, não, ainda não, ainda tá em atendimento. E aí eu tô esperando o pessoal me liberar o acesso.  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Aí quando me derem eu configuro a flag, tá? Eu só subi em produção porque a gente tem meio que um fback ali, então se ele não acha flag, ele ele dá como false.  
   
 

### 00:09:51

   
**Henrique Luiz Sousa:** Ah,  
**Natan Rodrigues De Oliveira:** Aí é como se a flag tivesse desligada.  
**Henrique Luiz Sousa:** beleza.  
**Natan Rodrigues De Oliveira:** Aqui é o padrão dela mesmo. Beleza,  
**Henrique Luiz Sousa:** Maravilha.  
**Natan Rodrigues De Oliveira:** fechou. Henrique, a perguntinha. Você você tem noção aí se o pessoal vai precisar da nossa ajuda  
**Henrique Luiz Sousa:** Oi.  
**Natan Rodrigues De Oliveira:** amanhã se sábado.  
**Henrique Luiz Sousa:** Uhum. Tá. Eu falei com o Ronaldo,  
**Natan Rodrigues De Oliveira:** Так.  
**Henrique Luiz Sousa:** ele ele tá levantando com o pessoal, acho que tinha uma ou duas pessoas que tinha manifestado já que viria trabalhar. Eh, mas ele ficou de me confirmar eh o quanto antes se se eles irão trabalhar lá no no orquestrador, na esteira nova. E aí o que eu combinei com ele já é que nós ficaríamos apenas de sobreaviso. Então se em eh na sexta e sábado de sobre aviso, né? Ele ele falou que não pretende no domingo, mas aí se for necessário eles acionam a gente e aí a gente entra, dá um um suporte ali e sai assim que que possível.  
**Natan Rodrigues De Oliveira:** Beleza. Então já tá combinado que pelo menos um sobreaviso vai ter, né?  
**Henrique Luiz Sousa:** Eh, aí, então, ele ainda vai confirmar se eles vão conseguir trabalhar como que vai ser,  
**Natan Rodrigues De Oliveira:** Tá.  
**Henrique Luiz Sousa:** tá? Mas para nós é apenas se houver esse esse trabalho  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** deles. Aí eu vou vou validar ainda e eu confirmo com vocês.  
**Natan Rodrigues De Oliveira:** Что?  
**Renata Dias Batista:** E aí a comunicação vai ser pelo Slack mesmo, né?  
**Henrique Luiz Sousa:** Hum. Pode ser slack ou eu eu chamo,  
**Renata Dias Batista:** Se houver algum mais  
**Henrique Luiz Sousa:** a gente fala via WhatsApp,  
**Maicon Barbosa Fiuza:** do zap.  
**Henrique Luiz Sousa:** mas é mais fácil também.  
**Renata Dias Batista:** fácil de olhar, né?  
**Henrique Luiz Sousa:** Acho. Não, qualquer coisa,  
**Renata Dias Batista:** Yeah.  
**Henrique Luiz Sousa:** então eu a gente eh se for ter o plantão mesmo, a gente abre um grupo no WhatsApp para pro time aqui e aí a gente vai conversando por lá, aí vê quem consegue dar um apoio, eh, e a gente vai combinando. Fechou?  
   
 

### A transcrição foi encerrada após 00:12:07

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
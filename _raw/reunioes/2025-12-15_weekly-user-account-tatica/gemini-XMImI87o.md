# ð Anotações  

 15 de dez. de 2025

## \[Weekly\] - User Account tática

Convidados [Pedro Correia](mailto:pedro.correia@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [\[Weekly\] - User Account tática](https://www.google.com/calendar/event?eid=MXFxc2JmcGdza2J1ZmJ1aXZ2aHU0dGtubGNfMjAyNTEyMTVUMTMwMDAwWiBwZWRyby5jb3JyZWlhQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.adi3h5gzlpi3) 

  

### Resumo

Rudolfo Borges Oliveira e Henrique Luiz Sousa discutiram inicialmente a migração de Finops e Collections, onde Rudolfo Borges Oliveira confirmou que o erro 415 nas chamadas de *servicing* para *person* foi corrigido devido a um descasamento de *content type*, garantindo que ambas as versões agora estão em V2. Rudolfo Borges Oliveira e Eduardo Costa abordaram o risco da execução automática de *scripts* de migração no *side kick* ("pastelaria") após o *merge*, levando Rudolfo Borges Oliveira a enfatizar a necessidade de alinhamento para a execução da migração, que forçará a execução de outros *scripts*.  
  
A validação do *script* de migração de endereços foi ajustada por Rudolfo Borges Oliveira, removendo níveis administrativos desnecessários da comparação, e a principal pendência é definir a estratégia para lidar com endereços diferentes entre V2 e *debitors* que impedem a migração. Henrique Luiz Sousa sugeriu priorizar *debitors*, mas Eduardo Costa e Rudolfo Borges Oliveira propuseram analisar o *metadata* para manter a V2 se a alteração foi feita pelo cliente via aplicativo.  
  
Eles concordaram em retomar a estratégia de *rollout* progressivo, utilizando um *endpoint* que permite a migração por *range* de dados, o que Rudolfo Borges Oliveira se comprometeu a recuperar para maior segurança na execução. Além disso, Henrique Luiz Sousa e Eduardo Costa levantaram uma preocupação de Operações sobre a remoção de todos os contatos e endereços via aplicativo, com Eduardo Costa sugerindo que o histórico de telefones versionado seja fornecido para Cobranças em vez de impedir o cliente de deletar.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Assuntos Iniciais e Guarda-Roupa** Rudolfo Borges Oliveira e Henrique Luiz Sousa iniciaram a reunião com saudações e conversaram sobre o fim de semana, que para Rudolfo foi preenchido com a tarefa de montar um guarda-roupa, uma atividade que ele descreveu como frustrante, a ponto de decidir chamar um montador para a segunda parte ([00:00:00](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.qq02sqg68jx0)). Henrique Luiz Sousa se identificou com a experiência, mencionando um momento em que também levou um dia inteiro para montar um guarda-roupa, o que gerou arrependimento por não ter contratado um montador. Ambos concordaram que o resultado final das montagens feitas por eles nem sempre é satisfatório ([00:02:59](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.n09wfavt57gf)).
  - **Status da Migração Finops e Collections** Henrique Luiz Sousa iniciou a discussão sobre a migração de Finops e Collections, mencionando a execução do script na semana passada e o erro 415 que estava ocorrendo nas chamadas de *servicing* para *person*. Rudolfo Borges Oliveira informou que o problema já foi corrigido; a causa era um descasamento entre a *per* de migração que ficou aberta em *person*, e a mudança do *content type* que não foi atualizada no script, resultando em uma inconsistência de versões (V1 versus V2) ([00:03:51](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.ecsfkjolyuij)). Rudolfo Borges Oliveira confirmou que ambas as versões agora estão em V2 ([00:04:58](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.jipv7vz2a1hq)).
  - **Processo de Merge e Execução de Scripts** Rudolfo Borges Oliveira explicou a Eduardo Costa que o *merge* do *script* de migração não pode ser feito devido a um problema anterior onde o *script* era executado automaticamente no *side kick*, através de uma fila chamada "pastelaria", após o *merge* para a *master* ou *main* ([00:04:58](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.jipv7vz2a1hq)). Eduardo Costa e Rudolfo Borges Oliveira reconheceram o risco dessa execução automática, pois ela roda todos os *scripts* que estão *mergeados*, o que pode causar problemas se houver outros pendentes ou que causem quebra ([00:05:59](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.cmy763q1bvjc)). Rudolfo Borges Oliveira afirmou que será necessário alinhar com a equipe sobre a execução, pois a migração deles forçará a execução de outros *scripts* também ([00:07:03](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.c06w1pymdru6)).
  - **Controle de Execução de Scripts** Henrique Luiz Sousa questionou se havia um controle para garantir a execução única dos *scripts* na fila da "pastelaria". Rudolfo Borges Oliveira esclareceu que o controle é feito criando um novo *script* com uma data diferente caso seja necessária uma reexecução, garantindo assim que o *script* original não seja executado novamente ([00:08:07](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.4fbohhk5ww4o)). Portanto, o risco é limitado a *scripts* que ainda não foram executados ([00:09:10](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.fn7nrybqcewu)).
  - **Validações e Pendências do Script de Migração** Rudolfo Borges Oliveira detalhou um ponto de validação na sexta-feira onde endereços idênticos em *debitors* e V2 estavam sendo identificados como diferentes pelo processo de migração ([00:10:02](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.d558eskivudn)). Eles corrigiram isso removendo os níveis administrativos 2, 3 e 4 da comparação, já que não são usados em *debitors*, focando apenas nos níveis 1 e 2. Rudolfo Borges Oliveira mencionou que a principal pendência restante é decidir o que fazer com endereços do mesmo tipo que são diferentes entre V2 e *debitors*, pois o *person* impede a migração se encontrar essa diferença ([00:10:59](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.twoaawf4i47t)).
  - **Estratégias para Endereços Conflitantes** Henrique Luiz Sousa sugeriu que o correto seria remover o que está em *person* e seguir com os dados de *debitors*. Rudolfo Borges Oliveira ressaltou que isso seria mais simples se a migração tivesse ocorrido antes da ativação da funcionalidade de adição de endereço pelo usuário via aplicativo, pois agora existe o risco de sobrescrever dados adicionados pelo próprio usuário ([00:13:47](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.7qp24nv9h9lt)). Henrique Luiz Sousa propôs analisar se o dado na V2 foi alterado pelo próprio cliente através do aplicativo (usando o *metadata* para verificar se a atualização veio do *mobile* ou *BFF*), e se sim, manter a V2; caso contrário, migrar o dado de *servicing* ([00:15:57](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.muu431jbj98f)) ([00:18:05](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.o6ki1su645dm)). Eduardo Costa concordou que testar uma amostra desse cenário seria importante ([00:20:05](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.yv7372x87c6)).
  - **Estratégia de Rollout Progressivo** Rudolfo Borges Oliveira defendeu a estratégia de *rollout* progressivo, especialmente após a experiência com a execução de *scripts* automática ([00:21:14](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.h7e93znsmt6i)). Rudolfo Borges Oliveira mencionou que havia implementado um *endpoint* que permitia a migração por faixa de dados (*range*), como por data, para testar o comportamento antes de rodar os 500.000 registros de uma vez ([00:22:25](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.kg6apwv2stes)). Eles concordaram que seria uma boa ideia recuperar esse *endpoint* para rodar a migração em amostras controladas por *ID* ou *range* de datas, o que oferece mais segurança ([00:23:41](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.656lxq8qnodx)) ([00:25:41](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.2acrx5ak1lyg)).
  - **Próximos Passos e Data de Execução da Migração** As dependências para a migração incluem definir o comportamento para endereços e contatos em conflito e recuperar o *endpoint* de migração por *range* ([00:29:07](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.jz3yug7xnhz1)). Henrique Luiz Sousa sugeriu quarta-feira como data para a execução, considerando a definição do comportamento de endereços/contatos ([00:26:49](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.1q9032gluzcm)). A estratégia de migração por *range* permite adiar a virada de *flag* no Green Car até o final do processo, aumentando a segurança ([00:28:05](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.u88pph5xgzxq)). Rudolfo Borges Oliveira confirmou que tentará recuperar o *endpoint* que permite a migração por *range* de dados ([00:25:41](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.2acrx5ak1lyg)).
  - **Preocupação com Remoção de Contatos e Histórico** Henrique Luiz Sousa levantou uma preocupação de Operações sobre a remoção de contatos ou endereços via aplicativo, onde o usuário poderia potencialmente remover todos os seus dados de contato, o que é problemático para o fluxo de cobranças ([00:31:10](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.6ozkd216xudt)). Eduardo Costa sugeriu que, embora o cliente possa alterar/remover dados em sua área logada, não deveria ser permitido que ele delete *todos* os contatos (devendo manter pelo menos um e-mail e um telefone). Eduardo Costa propôs que uma solução para Cobranças seria fornecer o histórico de telefones (que está versionado no *person*) em vez de impedir o cliente de deletar ([00:32:08](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.2rl3prg5yanh)). Rudolfo Borges Oliveira mencionou que o recurso de *Histor* (histórico) existe, mas tem *bugs* e pode ser confuso para quem não é da área ([00:33:01](https://docs.google.com/document/d/1PLS95H0lIbaQ8mDner1zNoZOi-Caw0RH0AtXMImI87o/edit?ouid=108913238464406425154#heading=h.qq70dm1v6zvl)).

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira irá alinhar com o pessoal sobre a execução do script no Sidekiq, que executa todos os scripts prontos na master, e o risco de rodar outros scripts junto com o dele.
  - Rudolfo Borges Oliveira irá recuperar o endpoint de rollout progressivo para que a migração possa ser executada por amostra (range de dados ou ID de persona).
  - Henrique Luiz Sousa irá dar um ping em Will para verificar se há um log fácil de alterações feitas no app (via mobile BFF) para ajudar na validação da estratégia de migração de endereço e contato.
  - Henrique Luiz Sousa irá puxar a conversa na thread sobre a estratégia de migração do Green Card após a discussão da reunião para alinhar as expectativas.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=n5Lbe2NCICWHiwHJooDWDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 15 de dez. de 2025

## \[Weekly\] - User Account tática - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** Opa, bom dia, Henrique.  
**Henrique Luiz Sousa:** E aí, Rodolfo, bom dia.  
**Rudolfo Borges Oliveira:** V tranquilo,  
**Henrique Luiz Sousa:** Beleza? E você? Ah,  
**Rudolfo Borges Oliveira:** cara.  
**Henrique Luiz Sousa:** tá bom. E aí, como é que foi o final de semana?  
**Rudolfo Borges Oliveira:** Mais do mesmo, cara. Só correria arrumando as coisas por aqui. Ventar de arrumar, montar um guarda-roupa. Comecei sábado, terminei domingo. Aí só montei uma parte, a outra a outra eu me arrependi e falei assim: "Cara, não vou montar não, deixar chamar um montador porque ficou uma bosta. As vou deixar o outro pro montador montar,  
**Henrique Luiz Sousa:** Eh,  
**Rudolfo Borges Oliveira:** a gente vai tentar fazer as coisas. Enfim, era só para poder arrumar as coisas, sabe? E a correria era para arrumar as coisas,  
**Henrique Luiz Sousa:** eh,  
**Rudolfo Borges Oliveira:** né? Tudo espalhado dentro de caixa para meio da casa. Mas enfim, assim  
**Henrique Luiz Sousa:** é,  
**Rudolfo Borges Oliveira:** mesmo.  
**Henrique Luiz Sousa:** uma vez eu eu comprei um guarda-roupa e eu falei Falei: "Ah, não, isso aqui é um monto rapidão.  
   
 

### 00:02:59

   
**Rudolfo Borges Oliveira:** De boa,  
**Henrique Luiz Sousa:** Vou pagar pagar pro pro montador nada.  
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** Isso aqui duas horas de trabalho eu monto tudo e tá tá tranquilo,  
**Rudolfo Borges Oliveira:** Bem, isso  
**Henrique Luiz Sousa:** cara.  
**Rudolfo Borges Oliveira:** aí  
**Henrique Luiz Sousa:** Passei o dia inteiro montando o guarda-roupa.  
**Rudolfo Borges Oliveira:** é bem isso aí, cara.  
**Henrique Luiz Sousa:** Ai, acho que quando deu umas três, quas 4 horas de de trabalho naquilo,  
**Rudolfo Borges Oliveira:** É,  
**Henrique Luiz Sousa:** eu já falei: "Ah, meu Deus, por que que eu não chamei? Bate o arrependimento, né?  
**Rudolfo Borges Oliveira:** exatamente. E o resultado no final ainda não ficou bom, cara. Aí você fica mais decepcionado ainda.  
**Henrique Luiz Sousa:** É, fica chateado,  
**Rudolfo Borges Oliveira:** Não tem jeito.  
**Henrique Luiz Sousa:** né, cara?  
**Rudolfo Borges Oliveira:** É assim  
**Henrique Luiz Sousa:** Ai, tem uns manuais que que são bons,  
**Rudolfo Borges Oliveira:** mesmo.  
**Henrique Luiz Sousa:** né, que trazem informação, passo a passo certinho, você monta tranquilo, mas tem alguns que são complicados, né?  
**Rudolfo Borges Oliveira:** Não ajuda em nada,  
**Henrique Luiz Sousa:** Aí fica difícil.  
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** Eh,  
   
 

### 00:03:51

   
**Rudolfo Borges Oliveira:** Não ajuda em nada.  
**Henrique Luiz Sousa:** pois é.  
**Rudolfo Borges Oliveira:** É assim mesmo. É bom que fica fica a lição aprendida aí.  
**Henrique Luiz Sousa:** Bom, é isso aí. Não sei se mais alguém vai vir,  
**Rudolfo Borges Oliveira:** อ  
**Henrique Luiz Sousa:** mas acho que a gente podia já começar a bater um papo aqui. Eh, a o Edu, tudo bem, Edu?  
**Eduardo Costa:** Bom dia,  
**Henrique Luiz Sousa:** Bom dia.  
**Rudolfo Borges Oliveira:** Dia  
**Eduardo Costa:** Ja.  
**Henrique Luiz Sousa:** Nós íamos já começar a falar um pouquinho aqui sobre a migração de Finops e Collections. Eh, então eu eh eu vi que teve a execução lá na semana passada do script e a gente tava tomando 415, né, no nas chamadas lá de servicing para personal. E se tá em investigação?  
**Rudolfo Borges Oliveira:** Foi,  
**Henrique Luiz Sousa:** Já tem alguma ideia do que que tá acontecendo?  
**Rudolfo Borges Oliveira:** não, aí já corrigiu já. O que aconteceu foi por,  
**Henrique Luiz Sousa:** Já corrigiu.  
**Rudolfo Borges Oliveira:** já corrigimos, o que aconteceu foi porque a per de migração ficou ali em person ficou aberta e aí mudamos o  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** content type e não mudamos lá no script, então ficou descasado.  
   
 

### 00:04:58

   
**Rudolfo Borges Oliveira:** Aí eu já alterei.  
**Henrique Luiz Sousa:** Ah.  
**Rudolfo Borges Oliveira:** Aí ficou V2 dos dois lados. Agora lá tava V1 e em person tava V2. Já tá V2 dos dois lados.  
**Henrique Luiz Sousa:** Mhm.  
**Rudolfo Borges Oliveira:** Agora eu não posso fazer o merge por conta daquele problema lá que nós tivemos semana passada, né? Eh, não sei se é do pego ali, mas se a gente faz o merge do script e alguém executar lá a  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** pastelaria, aí alguém abrir a pastelaria, aí já começa a executar todos os scripts que estão ali prontos em em produção, né? E aí nós subimos o nosso e o Renato acho que subiu um também executou e o nosso foi junto. Por sorte a migração não aconteceu por conta desses 415 foi até uma uma p\*\*\* de uma sorte mesmo. Mas ele são apreendida, nosso script vai ficar ali aprovado para poder mergiar e executar. Mas esse ponto ali já corrigimos já.  
**Henrique Luiz Sousa:** Ah, beleza.  
**Eduardo Costa:** Mas como funciona? Assim que faz o merge,  
**Henrique Luiz Sousa:** Да.  
**Eduardo Costa:** ele já roda o script. A a como que  
**Rudolfo Borges Oliveira:** Não, você vai lá no side kick,  
   
 

### 00:05:59

   
**Eduardo Costa:** é?  
**Rudolfo Borges Oliveira:** lá no painel do Sid Kick, aí tem uma uma fila lá chamada pastelaria. Aí você manda executar a fila.  
**Eduardo Costa:** Tá.  
**Rudolfo Borges Oliveira:** Aí todos os scripts que estão ali no na master, né, em na main o master, não lembro agora, em merergeados na, né, no na na raiz ali, ele executa. E aí eu fiz tava com com o M com PR aprovado, eu fiz o merge, não sabia. Aí o Renato fez também, depois executou dele, o nosso foi junto. Basicamente isso. Aí vou ter que deixar ali o a PR aprovada. A gente faz o merge e vai lá e executa na no site kick.  
**Eduardo Costa:** Que perigo, hein?  
**Rudolfo Borges Oliveira:** É, cara.  
**Henrique Luiz Sousa:** É, acho que nesse caso a gente tem que ver se tem algum script pendente também, né? que se a gente for executar a migração e tiver algum outro deles lá que quebre  
**Eduardo Costa:** É porque o bom era que essas tarefas fossem independentes, né?  
**Henrique Luiz Sousa:** Угу.  
**Eduardo Costa:** Você fala: "Eu quero executar essa ou essa,  
**Rudolfo Borges Oliveira:** Uma  
**Eduardo Costa:** etc." Eu acho que é porque acho que eles sempre executam tudo que tem ali,  
   
 

### 00:07:03

   
**Eduardo Costa:** né? Então, nunca teve essa necessidade. Eh, porque a gente vai executar uma vez só, né? Depois não  
**Rudolfo Borges Oliveira:** vez só, uma vez só. A gente vem aqui, ó, compartilha a tela com vocês.  
**Eduardo Costa:** precisa.  
**Rudolfo Borges Oliveira:** Aí tem aqui uma, tem uma que chamada pastelaria. Aí se a gente manda executar, aí ele pega todo mundo ali que tá  
**Eduardo Costa:** Então, quando a gente for executar o nosso, a gente obrigatoriamente vai rodar todos esses outros  
**Rudolfo Borges Oliveira:** aqui.  
**Eduardo Costa:** aí.  
**Rudolfo Borges Oliveira:** Exatamente. Se a gente executar esse cara aqui, ah, aí a gente executa todo mundo que tá ali na já na master ali.  
**Henrique Luiz Sousa:** Ne.  
**Rudolfo Borges Oliveira:** Acho que é, na verdade, lá é bem.  
**Eduardo Costa:** Não pode ser um problema rodar algum desses processos qualquer hora do dia aí de  
**Rudolfo Borges Oliveira:** Você  
**Eduardo Costa:** boa?  
**Rudolfo Borges Oliveira:** falou o que dos demais aqui?  
**Eduardo Costa:** Não, da pastelaria.  
**Rudolfo Borges Oliveira:** Ah, a gente vai ter que alinhar certinho ali. Um bom ponto que o que colocou, porque não só o nosso, a gente tem que se preocupar com o pessoal lá também, né? subir alguma coisa vai junto.  
   
 

### 00:08:07

   
**Rudolfo Borges Oliveira:** Mas eu vou alinhar ali com o pessoal ali pra  
**Eduardo Costa:** Mas o o que que ele faz hoje quando você clica aí,  
**Rudolfo Borges Oliveira:** gente  
**Eduardo Costa:** ele pega vários processos e e meio que joga numa fila do do do S  
**Rudolfo Borges Oliveira:** é essa aqui é uma fila,  
**Eduardo Costa:** kick.  
**Rudolfo Borges Oliveira:** né? Aí ele pega todos os scripts que estão lá prontos na master e executa um a um ali. E usa a mesma fila que na verdade a fila é essa aqui, né? E caramba, tá rolando direto também. Mas aqui é aqui é stage, mas a fila é a defult, que é a fila que é compartilhada com todo mundo ali, é o job que chama pastelaria. Então, todos os jobs que estão vinculados à pastelaria é executado e os processos vão pra fila de fogo, que é a fila que a gente tá usando ali como padrão. Vamos ver  
**Henrique Luiz Sousa:** Mas ele tem um controle que garante a execução uma vez estilo  
**Rudolfo Borges Oliveira:** aqui.  
**Henrique Luiz Sousa:** migration ou não?  
**Rudolfo Borges Oliveira:** Não, não,  
**Henrique Luiz Sousa:** Vai sempre  
**Rudolfo Borges Oliveira:** não tem não.  
**Henrique Luiz Sousa:** reexecutar.  
**Rudolfo Borges Oliveira:** No nosso aí quem quem já executou. Aí você tem que criar um outro script com a data ali diferente.  
   
 

### 00:09:10

   
**Henrique Luiz Sousa:** Ah, tá.  
**Rudolfo Borges Oliveira:** Foi o que eu fiz.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Eu tive que criar um script diferente com a data,  
**Henrique Luiz Sousa:** Entendi,  
**Rudolfo Borges Oliveira:** porque ele controla quem já foi executado e quem não foi.  
**Henrique Luiz Sousa:** entendi. Ele versiona o script e aí ele garante que não vai executar de novo.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** Então o risco para nós é só se tiver algum script que não foi executado ainda,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** que aí vai executar junto,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** né?  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** Tá?  
**Rudolfo Borges Oliveira:** Ele usa essa fila def aqui que é compartilhada com outros jobs também, mas todo job que tiver vinculado a pastelaria ali,  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** vai executar e vai aparecer a fila de aqui. Basicamente,  
**Henrique Luiz Sousa:** Tá.  
**Rudolfo Borges Oliveira:** eu achei que acho que pintia teria sido melhor depois dessa experiência ali.  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** Acho que teria sido melhor, porque a gente teria condições de executar ali independente sem tá travado ali com o pessoal de service. Mas bom, então esse ponto já foi superado, já tem essa lição preenchendida aí também.  
   
 

### 00:10:02

   
**Eduardo Costa:** E se a gente executar e der certo, aí amanhã alguém executa de novo, tem  
**Rudolfo Borges Oliveira:** Não, porque daí ele já tira o script ali da lista ali,  
**Eduardo Costa:** problema?  
**Rudolfo Borges Oliveira:** já fica como executado. Eh, ele tem uma, quando você cria o script, você coloca P, aí coloca a data comoation ali, né? 2025 pa p pa pá p p pá e a hora. Então fica uma lista certinha ali ordenada de scripts e aí quando você executa ele não executa mais. Depois que você executa eles, você tem que criar um outro script. Se não deu, se não, por algum, por algum motivo não funcionar, você tem que criar um outro script com mesmo, com nome diferente ali na data diferente, poder executar  
**Eduardo Costa:** Ah, beleza.  
**Rudolfo Borges Oliveira:** ele.  
**Henrique Luiz Sousa:** Boa. E da das nossas validações do script, já tá tudo certo? Ainda tem alguma pendência?  
**Rudolfo Borges Oliveira:** Teve um ponto na sexta-feira que nós pegamos que era um caso que a gente analisou ali  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** que comparando os endereços eram endereços idênticos, a gente não conseguiu encontrar e nenhuma diferença entre o que tá lá no em debitors e o que tá  
   
 

### 00:10:59

   
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** no na V2, mas passando pelo processo de migração, ele encontra diferença. Aí eu subi na sexta-feira já no final do dia uma alteração para tirar aquele administrator administrativ administrativo level 2 3 e 4 porque lá não usa né lá em débit não usa então eu tirei da comparação para usar só o um e o dois aí eu não sei ali, eu acho que executar hoje ali,  
**Henrique Luiz Sousa:** Tá.  
**Rudolfo Borges Oliveira:** não sei se o quido que tava validando esse caso ou se já chegou a executar mas seg-feira já no final do dia já foi até du que aprovou ali a  
**Henrique Luiz Sousa:** Tá bom. Eh, tô perguntando porque seria mais seguro, então, a gente executar a migração mais pro meio da  
**Rudolfo Borges Oliveira:** Eu acho que sim,  
**Henrique Luiz Sousa:** semana.  
**Rudolfo Borges Oliveira:** cara.  
**Henrique Luiz Sousa:** É.  
**Rudolfo Borges Oliveira:** Tem aquele ponto ali que a Micadu comentou, acho que vale até a gente discutir aqui, que vai fazer com com esses endereços ali do de mesmo tipo  
**Henrique Luiz Sousa:** M.  
**Rudolfo Borges Oliveira:** e diferentes entre V2 e DPters, né, que acho que talvez é o único ponto que tá esteja pendente ali pra gente seguir. Hoje, da forma como tá, a gente não consegue fazer migração, porque ele mesmo ele verifica a diferença no endereço,  
   
 

### 00:12:20

   
**Henrique Luiz Sousa:** О.  
**Rudolfo Borges Oliveira:** verifica que já tem o endereço do mesmo tipo e aí ele aborda ali a execução do E isso eu tô falando não só da migration, isso é o comportamento normal do de person, né? Point de criação. Se você tentar criar um endereço do mesmo tipo, ele tem esse mesmo comportamento. Endereço e contato, né? esse contato.  
**Eduardo Costa:** Hoje quando rodar todo esse processo de migração, vai ficar salvo alguma coisa sobre dado que foi considerado, alguma coisa em sentido ou nesse nível de detalhe  
**Rudolfo Borges Oliveira:** A gente tinha pensado,  
**Eduardo Costa:** não?  
**Rudolfo Borges Oliveira:** né? Acho foi até uma sugestão do Henrique no passado, mas Aurélio achou que não valeria a pena criar uma collection só para guardar essas informações, mas o Henrique tinha sugerido isso no passado, a gente manter ali o o DIF, né, que foi feito de DIF ali, mas não tem nada. A gente tá validando esses casos aí, esse esse que nós subimos na sexta-feira de correção foi justamente para tentar pegar casos assim, né, que tenha o mesmo tipo endereços diferentes ali em em debitors e e2. Não sabemos quantos casos eh vão cair nesse eh eh quantos casos estaria dentro dessa condição, mas já pegamos alguns já, né?  
   
 

### 00:13:47

   
**Rudolfo Borges Oliveira:** Tem alguns casos ali que já entrou nessa condição já de tá em DEBT diferente, tem o mesmo tipo diferente em em V2.  
**Henrique Luiz Sousa:** a A gente não deveria considerar direto o que vem de lá.  
**Rudolfo Borges Oliveira:** É, esse foi o entendimento da meu, é o meu entendimento de entendimento, acho que tem do time também, mas  
**Henrique Luiz Sousa:** É, então,  
**Rudolfo Borges Oliveira:** daí  
**Henrique Luiz Sousa:** mas aí nesse caso a o certo seria remover o que tá em persos, então, e seguir com o deles, né?  
**Rudolfo Borges Oliveira:** é, eu acho que se a gente tivesse realizado a migração ali um pouco antes da da ativação do endereço via app, eu ficaria mais tranquilo,  
**Henrique Luiz Sousa:** Hum,  
**Rudolfo Borges Oliveira:** né? Porque daí a gente teria só possivelmente lixo do dentro da V2,  
**Henrique Luiz Sousa:** entendi,  
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** entendi.  
**Rudolfo Borges Oliveira:** Mas a gente já tem esse processo ali sendo alimentado pelo usuário, né? É possível que a gente acabe escrevendo o endereço que foi adicionado pelo usuário,  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** né? endereço ao contato e  
**Henrique Luiz Sousa:** Tá.  
**Eduardo Costa:** É porque é o único cenário,  
**Rudolfo Borges Oliveira:** aí é o único cenário.  
   
 

### 00:14:49

   
**Eduardo Costa:** né,  
**Rudolfo Borges Oliveira:** Isso é cenário.  
**Henrique Luiz Sousa:** Угу.  
**Rudolfo Borges Oliveira:** E aquelas sugestões que você tinha dado, não dá pra gente trabalhar porque a data da person de debitor sempre vai ser maior, mais recente do que a data da B2, porque o script ele faz um patch para poder pegar os dados debitters e depois ele faz a processo de migração.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** sempre vai est mais atualizado ali do que a atualização  
**Henrique Luiz Sousa:** É que aum, mas a eh mas por que na migração a gente primeiro a gente insere na V1 e a gente migra da V1 para V2, mas e se a gente olhar pra versão original aí não vai ter esse problema?  
**Rudolfo Borges Oliveira:** Isso é porque aí teria que mudar o o end point porque o end point recebe o e o personage ID e a versão.  
**Henrique Luiz Sousa:** Entendi.  
**Rudolfo Borges Oliveira:** Aí teria que o perso a versão e a versão original que tá lá em inde,  
**Henrique Luiz Sousa:** Hum,  
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** entendi, entendi.  
**Rudolfo Borges Oliveira:** A a gente recebe a versão, a versão que é criada, né? que a gente faz um pet,  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** aí cria uma versão,  
**Henrique Luiz Sousa:** É,  
**Rudolfo Borges Oliveira:** retorna para aí a CPS manda de volta para pra migração.  
   
 

### 00:15:57

   
**Rudolfo Borges Oliveira:** Aí teria que passar as duas versões pra gente olhar.  
**Henrique Luiz Sousa:** entendi.  
**Rudolfo Borges Oliveira:** É possível também.  
**Henrique Luiz Sousa:** Tá. Eh,  
**Rudolfo Borges Oliveira:** É possível.  
**Henrique Luiz Sousa:** a gente tem alguma data de atualização do endereço em  
**Rudolfo Borges Oliveira:** Beleza.  
**Henrique Luiz Sousa:** Person?  
**Eduardo Costa:** Ah, é geral,  
**Rudolfo Borges Oliveira:** Só da própria,  
**Eduardo Costa:** né?  
**Rudolfo Borges Oliveira:** é só da  
**Henrique Luiz Sousa:** É a geral. E a gente tá e a gente tem como saber que foi o próprio dono do  
**Rudolfo Borges Oliveira:** própria  
**Henrique Luiz Sousa:** dado que é o que fez a edição,  
**Eduardo Costa:** Dá para saber. Ele estava na auditoria,  
**Henrique Luiz Sousa:** dá?  
**Eduardo Costa:** né? É.  
**Henrique Luiz Sousa:** É,  
**Rudolfo Borges Oliveira:** pelo metal data.  
**Henrique Luiz Sousa:** então e se a gente olhasse assim,  
**Rudolfo Borges Oliveira:** Dá para ver.  
**Henrique Luiz Sousa:** se esse dado foi alterado pelo próprio dono dele, a gente mantém, sei lá, entendeu? Tipo assim, eh, vou migrar conta do Rodolfo, mas se foi o Rodolfo que fez a última atualização na nos dados dele, aí eu não eu não atualizo, não migro. Será que a gente consegue pegar esses cenários de endereço?  
**Rudolfo Borges Oliveira:** Dá, dá para usar nem pegar ali a pessoa, acho que pegar o mobile, o BFF, a gente já identifica que veio do do app, né?  
   
 

### 00:16:58

   
**Eduardo Costa:** É. E mas como é que ficariam as versões? né? Nesse cenário que a pessoa atualizou o dado a partir da área logada, a versão mais nova vai ser a que a pessoa atualizou ou vai ser a versão que tá em service? Tá nessa estrutura de de qual que vai  
**Henrique Luiz Sousa:** a linha que a a gente tá seguindo hoje seria de servicing,  
**Eduardo Costa:** ser?  
**Henrique Luiz Sousa:** né?  
**Rudolfo Borges Oliveira:** Na verdade, a forma como tá hoje, a gente não faz Nada, porque o comportamento do de person não não permitir dois  
**Henrique Luiz Sousa:** Hum.  
**Rudolfo Borges Oliveira:** endereços ou contatos do mesmo tipo. Isso falando de backoffice também. Se você tentar cadastrar o endereço lá no backoffice, ele não dá um erro, porque simplesmente ele abafa o erro ali, esconde o erro, mas ali por trás acontece um erro.  
**Eduardo Costa:** Não,  
**Rudolfo Borges Oliveira:** Então hoje  
**Eduardo Costa:** mas eu digo assim, eh, se a pessoa foi lá e alterou o endereço,  
**Rudolfo Borges Oliveira:** não  
**Eduardo Costa:** ele sobrescreve, né, e foi a pessoa que fez edição, Aí isso gerou a versão 10, tá? Quando rodar essa migração,  
**Rudolfo Borges Oliveira:** certo.  
**Eduardo Costa:** a gente vai apontar pra última versão que tá em service, não é isso?  
   
 

### 00:18:05

   
**Rudolfo Borges Oliveira:** Pra versão que tá em C.  
**Eduardo Costa:** Vai usar qual?  
**Rudolfo Borges Oliveira:** Isso.  
**Eduardo Costa:** E aí,  
**Rudolfo Borges Oliveira:** A versão que tá em C.  
**Eduardo Costa:** provavelmente,  
**Henrique Luiz Sousa:** Não,  
**Eduardo Costa:** ela  
**Henrique Luiz Sousa:** não vai fazer o V1 primeiro.  
**Eduardo Costa:** não,  
**Rudolfo Borges Oliveira:** Faz o V primeiro.  
**Henrique Luiz Sousa:** Então,  
**Rudolfo Borges Oliveira:** A gente pega,  
**Henrique Luiz Sousa:** service insere na V1,  
**Rudolfo Borges Oliveira:** a gente pega isso.  
**Henrique Luiz Sousa:** cria a versão 11, aí a gente migra a versão  
**Rudolfo Borges Oliveira:** Exatamente.  
**Eduardo Costa:** tá? Tá.  
**Henrique Luiz Sousa:** 11.  
**Eduardo Costa:** É que aí a ideia do Henrique para fazer a comparação,  
**Rudolfo Borges Oliveira:** Isso.  
**Eduardo Costa:** eu teria que, sei lá, pegar uma versão anterior para ver se a versão anterior foi uma pessoa  
**Henrique Luiz Sousa:** Não, eu vou pegar a V2.  
**Eduardo Costa:** que  
**Rudolfo Borges Oliveira:** Mas a  
**Henrique Luiz Sousa:** Eu vou pegar a V2 do cliente e vou ver se a V2 dele  
**Rudolfo Borges Oliveira:** V2,  
**Henrique Luiz Sousa:** eh foi editada lá no app pelo cliente.  
**Eduardo Costa:** tá  
**Rudolfo Borges Oliveira:** mas a depois fala isto  
**Henrique Luiz Sousa:** Se a V2 é então esse a V2,  
**Eduardo Costa:** Ja.  
**Henrique Luiz Sousa:** se tá nesse cenário, eu mantenho ela.  
   
 

### 00:18:51

   
**Henrique Luiz Sousa:** Se não,  
**Rudolfo Borges Oliveira:** inteiro.  
**Henrique Luiz Sousa:** eu migro a 11 lá que a gente comentou agora para para V2. Funciona? Será?  
**Eduardo Costa:** É bom a gente pegar um caso.  
**Rudolfo Borges Oliveira:** É, acho que funciona, cara, porque a V2 gira sempre, vai ser sempre uma V1, né? Mas o pet de server só altera V1. Então a gente teria uma V1 mesmo que na no metadata tenha não, metadata vai ser diferente, vai tá como service e a gente vai ter a V2 com mobile BFF. Acho que funciona. Funciona sim. É, a gente não tem, aí tem um ponto, a gente não tem garantia do da informação que foi atualizada. Naquela person da V2, por exemplo, eu não não tenho como garantir que o endereço foi atualizado na person que tá na V2, que foi atualizado pelo  
**Henrique Luiz Sousa:** É, tá. É, aí a gente teria a premissa de que se o usuário alterou alguma coisa no app,  
**Rudolfo Borges Oliveira:** usuário.  
**Henrique Luiz Sousa:** significa que os dados dele tá é estão mais atualizados ali, né? Tão consistentes.  
**Rudolfo Borges Oliveira:** Aí seria tudo, né?  
   
 

### 00:20:05

   
**Henrique Luiz Sousa:** É, é esse que seria o  
**Rudolfo Borges Oliveira:** Nada.  
**Henrique Luiz Sousa:** problema ainda. Para mim faz sentido porque se se você foi no app, atualizou alguma coisa, você viu o seu endereço errado, eu não consigo deixar, né? Eu não sei os outros,  
**Eduardo Costa:** Sim.  
**Henrique Luiz Sousa:** mas em geral é mais  
**Eduardo Costa:** É, aí eu acho que seria legal a gente pegar alguns casos,  
**Henrique Luiz Sousa:** consente.  
**Rudolfo Borges Oliveira:** Ja.  
**Eduardo Costa:** eh, e só fazer um simular, né, como tipo, vai, vai pegando as versões,  
**Henrique Luiz Sousa:** Hum.  
**Eduardo Costa:** vê se vai dar tudo certo, vê se essa atualização só mudou o endereço. Eu não sei se quando tem mudanças a partir da área logada,  
**Rudolfo Borges Oliveira:** M.  
**Eduardo Costa:** tem algum fluxo ali no mobile bff que ele gera algum log, alguma coisa assim, que a partir disso a gente poderia encontrar alguns casos, sabe? Mas eu acho que tem que pegar algum caso de produção e fazer os gets e confirmar que, sei lá, como se fosse um teste de mesa, né? Só para ver se a gente não tá deixando passar algo.  
**Rudolfo Borges Oliveira:** Sì. Acho que dá para pegar o caso do Henrique desse ano passado que você alterou seu endereço,  
**Henrique Luiz Sousa:** Eu fiz a alteração.  
   
 

### 00:21:14

   
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** É boa.  
**Rudolfo Borges Oliveira:** Dá para pegar o Jord Henrique ali. Ah,  
**Henrique Luiz Sousa:** É, qualquer coisa eu altero de novo no no app  
**Rudolfo Borges Oliveira:** mas você não tem Mas você, ah,  
**Henrique Luiz Sousa:** também.  
**Rudolfo Borges Oliveira:** mas aí você não tem contrato, não tem contrato em serv, né? Tem que ter uma pessoa que também tenha contrato em serví.  
**Henrique Luiz Sousa:** Ah, é, entendi.  
**Rudolfo Borges Oliveira:** É, mas a gente a gente encontra aqui.  
**Henrique Luiz Sousa:** Ué, é, tá.  
**Rudolfo Borges Oliveira:** A gente  
**Henrique Luiz Sousa:** É,  
**Rudolfo Borges Oliveira:** encontra.  
**Henrique Luiz Sousa:** vou dar um ping no Will aqui, veja se ele já tem um log fácil lá do em app.  
**Rudolfo Borges Oliveira:** Eu acho que o caso ali que a gente tava tratando, que já caiu nesse cenário, acho que é possível que já esteja dentro desse dessa condição ali de mobf e service ali na veio. É bem é bem provável. É bem provável.  
**Henrique Luiz Sousa:** Por  
**Rudolfo Borges Oliveira:** Bom, acho que são esses os pontos mais críticos ali da migração.  
**Eduardo Costa:** Eh Vai, tem que olhar muito bem essa execução aí, né? Vai rodar um monte de coisa junto, etc.  
**Rudolfo Borges Oliveira:** É, eu ainda defendo a ainda ainda defendo a aquela estratégia do rollout progressivo.  
   
 

### 00:22:25

   
**Rudolfo Borges Oliveira:** Acho que agora ficou mais ainda mais forte, né? Cidade que  
**Henrique Luiz Sousa:** Mas a gente ainda consegue partir para esse lado.  
**Rudolfo Borges Oliveira:** dava a gente teria que recuperar aquele end point lá que que eu tinha subido. Eu acho que eu devo ter ainda uma com isso, talvez, porque aí saiu, eu troquei d point pro script, né? Scriptou nada. Vai os 500.000 Vez  
**Henrique Luiz Sousa:** Então é, eu acho que vale ainda vale pensar. Eh, só não,  
**Rudolfo Borges Oliveira:** ali.  
**Henrique Luiz Sousa:** eu não gostaria de agora a gente perder muito tempo para recuperar, para partir para essa estratégia, mas se ainda for rápido, eu não vejo, não vejo nenhum problema de considerar, não. Que que você acha,  
**Eduardo Costa:** mudar a estratégia.  
**Rudolfo Borges Oliveira:** É que eu tinha implementado em point que você conseguia pegar range ali de dados, né? Acho que era era por data, então para poder querer pegar ali um dia, por exemplo, dava pegar e aí observar o comportamento, né? E a ideia era não rodar os 500.000 de vez e rodando aos poucos para entender. Mas aí depois veio essa ideia ali do do script e tal e mudou pro script.  
   
 

### 00:23:41

   
**Rudolfo Borges Oliveira:** Scriptou ou nada, né? Todos os 500.000  
**Eduardo Costa:** E a gente começou a rodar pelo range, aí vai ter que fazer pelo range. Aí não dá para usar mais script ou dá?  
**Rudolfo Borges Oliveira:** ã dá daria, né? A gente não teria que faria o processo novamente pra mesma persona, mas aí tem aquela questão do DIF que acontece que meio que garante que não vai acontecer nada no final do dia, porque a gente tem, a gente faz o DIF e se não tem diferença não persiste, que foi até o que aconteceu com aqueles 400.000 registro lá do de account lá naquela época. Ah, mas na teoria ele iria pegar novamente os mesmos  
**Eduardo Costa:** Ah,  
**Rudolfo Borges Oliveira:** caras.  
**Eduardo Costa:** eu acho que é uma boa a gente conseguir rodar uma amostra, né? Porque é uma um processo bem sensível. Então, vou dar uma amostra, validar ali que funcionou para depois ter uma segurança de rodar  
**Rudolfo Borges Oliveira:** Tá, eu vou eu vou recuperar esse end point aqui.  
**Eduardo Costa:** tudo.  
**Rudolfo Borges Oliveira:** Então, acho que eu tenho essa brint ainda com esse end point.  
**Eduardo Costa:** É, o donado é um pouco assustador,  
**Rudolfo Borges Oliveira:** Sempre foi,  
**Eduardo Costa:** né?  
**Henrique Luiz Sousa:** Cara,  
   
 

### 00:24:49

   
**Rudolfo Borges Oliveira:** cara.  
**Henrique Luiz Sousa:** eu tô batendo nesse nessa tecla desde quando a gente começou a falar do script,  
**Eduardo Costa:** Quais são os filtros desse end point?  
**Rudolfo Borges Oliveira:** Eu tinha feito por data,  
**Henrique Luiz Sousa:** cara.  
**Eduardo Costa:** Só por data.  
**Rudolfo Borges Oliveira:** mas dá pra gente tentar colocar um personal ID também, alguma coisa assim. Na verdade, teria que ser o É,  
**Eduardo Costa:** É só que o que que acontece se  
**Rudolfo Borges Oliveira:** pode ser o Sadinho. Tá bom. Qual é isso  
**Eduardo Costa:** eu se eu gero um eu faço para um person depois eu faço de novo,  
**Rudolfo Borges Oliveira:** aí?  
**Eduardo Costa:** ele vai gerar uma versão a mais ou ele consegue identificar que não tem diferença e ele só dá um skip no processo?  
**Rudolfo Borges Oliveira:** Ele cai naquele dif lá do modif save e aí dá aí o skip faz nada.  
**Eduardo Costa:** Ah, legal. Então,  
**Rudolfo Borges Oliveira:** É,  
**Henrique Luiz Sousa:** a gente cria uma V1 de novo, né?  
**Eduardo Costa:** seria  
**Rudolfo Borges Oliveira:** a gente não não vão também não cria porque daí ele faz o pet,  
**Henrique Luiz Sousa:** Não.  
**Rudolfo Borges Oliveira:** o pet também não tem diferença e aí ele cai cai na mesma condição.  
**Henrique Luiz Sousa:** Ah, boa boa.  
**Rudolfo Borges Oliveira:** Tudo passa para aquele modifying save, né,  
**Eduardo Costa:** é por isso que você acho que seria legal point aceitar um person ID,  
   
 

### 00:25:41

   
**Rudolfo Borges Oliveira:** no final.  
**Eduardo Costa:** porque a gente consegue validar um caso e até validar esse skip se realmente vai funcionar, entendeu? A gente tipo roda duas vezes, tal, e a gente consegue pegar casos específicos. Então, se a gente pegar aí um person que fez uma atualização cadastral recentemente,  
**Rudolfo Borges Oliveira:** Beleza.  
**Eduardo Costa:** a gente já olha para esse caso que é mais sensível. Eu acho que faz todo sentido a gente testar uma amostra por IDs, depois a gente pode uma amostra aí por data e depois que a gente tiver mais confortável a gente manda rodar  
**Rudolfo Borges Oliveira:** Tá beleza. Eu vou reparar esse end point.  
**Eduardo Costa:** tudo,  
**Rudolfo Borges Oliveira:** P era por data, range, mas aí dá para colocar um ID ali do da  
**Eduardo Costa:** tá?  
**Henrique Luiz Sousa:** Mas aí a gente pode seguir migrando até por range,  
**Rudolfo Borges Oliveira:** person.  
**Henrique Luiz Sousa:** né?  
**Eduardo Costa:** Pode ser.  
**Henrique Luiz Sousa:** Vai, certo? Hum. Um range  
**Eduardo Costa:** Eu eu aí eu acho melhor a gente do jeito que tá controlar do nosso lado que  
**Henrique Luiz Sousa:** grande.  
**Eduardo Costa:** usar esse script aí do L Service, que eu acho que se fosse para rodar lá em service deveria, a gente era melhor mesmo ter um end point que gasse o nosso processo só, né, para não pra gente ter uma dependência aí.  
   
 

### 00:26:49

   
**Henrique Luiz Sousa:** Uhum. Com certeza.  
**Rudolfo Borges Oliveira:** É,  
**Henrique Luiz Sousa:** E e se a gente consegue ir rodando ele eh de do nosso lado  
**Eduardo Costa:** Угуm.  
**Henrique Luiz Sousa:** aqui de forma controlada, a gente não precisa iniciar o processo, sei lá, segunda, 7 da noite e ficar até até sei lá que hora terminar. a gente pode deixar e vai executando gradativamente e e sem impacto do lado de  
**Rudolfo Borges Oliveira:** Eu  
**Henrique Luiz Sousa:** service.  
**Rudolfo Borges Oliveira:** concordo.  
**Henrique Luiz Sousa:** Boa.  
**Rudolfo Borges Oliveira:** Acho que a gente tem mais controle ainda. Eu vou recuperar esse esse esse  
**Henrique Luiz Sousa:** Tá, partindo por essa estratégia,  
**Rudolfo Borges Oliveira:** pontinho.  
**Henrique Luiz Sousa:** se eh por essa ou pela tudo ou nada, eh a gente consegue pensar em que dia para executar isso? O Rodolfo.  
**Rudolfo Borges Oliveira:** Eu acho que a gente tem que definir o que vai o comportamento ali desse do endereço e contato. Acho que basicamente isso, né? Definindo esse comportamento,  
**Henrique Luiz Sousa:** Hum.  
**Rudolfo Borges Oliveira:** acho que tá pronto, tá? Não tem mais nenhuma pendência.  
**Henrique Luiz Sousa:** Tá. Eh, quarta-feira seria seguro, pensando aí que a gente conseguiu definir o endereço, contato para qualquer uma das estratégias.  
   
 

### 00:28:05

   
**Rudolfo Borges Oliveira:** Sim, acho que sim.  
**Henrique Luiz Sousa:** pensar em quarta.  
**Rudolfo Borges Oliveira:** Acho que sim. Acho que dá. Dá para dá pra gente aí aquele ponto lá do pessoal do do Green Car,  
**Henrique Luiz Sousa:** Sim.  
**Rudolfo Borges Oliveira:** a gente vai aguardar eles ali ou a gente  
**Henrique Luiz Sousa:** Então, eu ia, eu tava esperando a gente ter essa conversa para eu puxar na trader, né? Eles iam partir para aquela estratégia de permitir que pessoas chaves façam alteração no começo e depois vai ia expandindo ali, né? Então, nessa estratégia, acho que fica bom para todos os  
**Rudolfo Borges Oliveira:** É, é o que eu tô perguntando,  
**Henrique Luiz Sousa:** lados.  
**Rudolfo Borges Oliveira:** porque daí quando a gente começar a migração ali dos dados, a gente tem que desativar o, né? Tem que mudar lá a flag para passar a ver a tela ali de de  
**Henrique Luiz Sousa:** É, mas se a gente for por range de data,  
**Rudolfo Borges Oliveira:** aviso.  
**Henrique Luiz Sousa:** a gente precisa ainda assim fazer essa virada agora ou teoricamente  
**Rudolfo Borges Oliveira:** É, se for é se for pelo r não entender.  
**Henrique Luiz Sousa:** a hora que terminar só?  
**Rudolfo Borges Oliveira:** Só quando terminar, porque daí a gente pega aquele update lá da tapa do próprio do  
   
 

### 00:29:07

   
**Henrique Luiz Sousa:** É.  
**Rudolfo Borges Oliveira:** próprio e considera  
**Henrique Luiz Sousa:** Uhum. É. Aí a gente consegue falar assim:  
**Rudolfo Borges Oliveira:** ele.  
**Henrique Luiz Sousa:** "Ah, vou virar agora". Executa o range final. Vira aí. Iniciou, né?  
**Rudolfo Borges Oliveira:** Exatamente.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** fica até mais mais eh eh seguro o processo.  
**Henrique Luiz Sousa:** Certo. Tá. Então, dependência do nosso lado, a gente precisa fechar o comportamento relacionado ao endereço e contato, que a gente vai olhar o o caso do meu da minha alteração pra gente validar como que tá, né? E recuperar o script por range.  
**Rudolfo Borges Oliveira:** Isso. A sua não.  
**Henrique Luiz Sousa:** Ã,  
**Rudolfo Borges Oliveira:** A a gente vai pegar alguém que tenha contrato em service,  
**Henrique Luiz Sousa:** ah, boa.  
**Rudolfo Borges Oliveira:** na verdade.  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** Agora,  
**Henrique Luiz Sousa:** O Hum.  
**Rudolfo Borges Oliveira:** agora deixa eu eu cheguei a fazer esse questionamento ali, mas honestamente eu não sei qual o impacto, qual seria o impacto. Se a gente passasse a considerar dois tipos de endereços do eh endereços diferentes do mesmo tipo, teria teria problema,  
   
 

### 00:30:12

   
**Henrique Luiz Sousa:** Cortou.  
**Rudolfo Borges Oliveira:** impactaria outros.  
**Henrique Luiz Sousa:** Não entendi, cara.  
**Rudolfo Borges Oliveira:** É o que eu cheguei até levantar essa possibilidade da gente ter dois endereços diferentes do mesmo tipo, mas daí eu não sei se isso acaba impactando em outros lugares aqui, que daí seria mais fácil, tipo, a gente não jogaria tudo de debitors para para dentro de AV2 e não substituir o que tá lá. Mas eu não sei se a gente teria problema em outros em outros serviços.  
**Eduardo Costa:** É que eu acho que não faz sentido você ter dois endereços principais ou dois de cobrança, dois de entrega. Eh,  
**Rudolfo Borges Oliveira:** É, teria esse teria esse comportamento,  
**Eduardo Costa:** a não ser que a não ser que você pegasse o endereço e cadastrasse ele como outro,  
**Rudolfo Borges Oliveira:** né?  
**Eduardo Costa:** sabe, numa categoria diferente. Eh, mas eu acho que ter dois iguais é vai ficar meio confuso assim, porque é muito comum você seu cadastro no site é um só assim, né? Termos de endereço.  
**Henrique Luiz Sousa:** E você pode quebrar alguém que consome isso,  
**Rudolfo Borges Oliveira:** Tá, tá,  
**Henrique Luiz Sousa:** né?  
**Eduardo Costa:** É.  
**Rudolfo Borges Oliveira:** a gente tem a opção do outro, mas o outro também entra na regra de só ter, só pode ter um tipo  
   
 

### 00:31:10

   
**Henrique Luiz Sousa:** É,  
**Rudolfo Borges Oliveira:** outro.  
**Henrique Luiz Sousa:** e vai, a gente vai acabar caindo em cenários que que alguém tem outro também e vai dar o conflito do mesmo jeito,  
**Eduardo Costa:** Ah.  
**Henrique Luiz Sousa:** né?  
**Rudolfo Borges Oliveira:** Sim, sim.  
**Henrique Luiz Sousa:** Talvez vale a gente olhar esse esse caminho mesmo, se foi alterado via app, a gente não atualiza. A gente só atualiza de quem não passou por app.  
**Rudolfo Borges Oliveira:** Tá beleza, então fechar.  
**Eduardo Costa:** É,  
**Henrique Luiz Sousa:** Boa.  
**Eduardo Costa:** aí a gente faz essa mudança, a gente tenta achar um caso, aí dá até para rodar ele individualmente,  
**Henrique Luiz Sousa:** É.  
**Eduardo Costa:** ver se for certinho.  
**Henrique Luiz Sousa:** Uhum. Boa. Eh, na reunião que a gente teve com operações, uma outra preocupação, Edu, foi com relação à remoção de contatos ou de endereço, né? a pessoa consegue ir lá no app remover, simplesmente remover os dados de contato dela. E aí eles trouxeram até o questionamento,  
**Eduardo Costa:** Eu  
**Henrique Luiz Sousa:** será que deveria ser permitido que isso acontecesse, né? Eu deveria poder não ter nenhum contato mais, porque quem tá no fluxo de cobranças vai cair nesse cenário, né?  
   
 

### 00:32:08

   
**Henrique Luiz Sousa:** Pô, eu não quero que a Creditas entre em contato comigo mais. Ele entra no app e vai lá e deleta os celulares dele.  
**Eduardo Costa:** acho que tem que manter. Ah, é que acho qualquer site, né? Acho que você pode ir lá e alterar.  
**Henrique Luiz Sousa:** Hum,  
**Eduardo Costa:** Talvez tenha que ter no mínimo um cadastrado, né? Não deixar ter menos de um. Aí eu acho que, tipo assim,  
**Henrique Luiz Sousa:** exatamente.  
**Eduardo Costa:** eh, se isso é uma dor de cobrança, a gente não tem que mudar o comportamento aí da jornada e da PI por causa deles. Tipo, que que cobrança quer?  
**Henrique Luiz Sousa:** Hum.  
**Eduardo Costa:** O histórico de telefones. E se a gente tivesse uma forma de listar todos os telefones que já foram cadastrados em person, porque tá versionado, a gente não tá perdendo o dado.  
**Henrique Luiz Sousa:** É, é possível.  
**Eduardo Costa:** Aí digamos que a gente retorne às vezes até no backoffice ali, sabe? Do tipo assim, ah,  
**Henrique Luiz Sousa:** Uhum.  
**Eduardo Costa:** todos os telefones, ah, já teve esse na de tal data, etc, etc. Aí resolve o problema deles.  
**Henrique Luiz Sousa:** Uhum.  
**Eduardo Costa:** Mas acho que do ponto de vista do cliente de uma área logada,  
   
 

### 00:33:01

   
**Henrique Luiz Sousa:** Sim.  
**Eduardo Costa:** ele ele pode deletar. Só que eu concordo que não faz sentido ele deletar todos, tipo, e-mail e telefone,  
**Henrique Luiz Sousa:** Exatamente.  
**Eduardo Costa:** tem que manter um pelo menos.  
**Henrique Luiz Sousa:** Não, tem que ter um pelo menos um e-mail e pelo menos um telefone. Cara,  
**Eduardo Costa:** É.  
**Henrique Luiz Sousa:** você pode tentar entra no Itaú para você ver se você consegue remover. Você não consegue,  
**Eduardo Costa:** Não, aí não é,  
**Henrique Luiz Sousa:** então.  
**Eduardo Costa:** mas você pode remover algum.  
**Henrique Luiz Sousa:** Ah, você pode, você tem dois, você remove um. Agora você não pode deixar 100.  
**Eduardo Costa:** É.  
**Henrique Luiz Sousa:** Fala aí, Rodolfo.  
**Rudolfo Borges Oliveira:** né? Sobre esse ponto Dedu ali de ter uma alguma visão ali com o histórico. Acho que a gente tinha até conversado ali sobre ter usar aquela funcionalidade lá do do Histor, né, que é complementado, mas honestamente eu não sei se aquilo ali vai atender, sabe? Eu eu acho um pouco confuso, especialmente para quem não é da área, pra gente que já tá acostumado ali com DIF de GitHub, eu acho que até OK, mas para quem não é da área, talvez tenha dificuldade.  
   
 

### 00:33:58

   
**Henrique Luiz Sousa:** Eh  
**Rudolfo Borges Oliveira:** E tem um bug lá também que a gente,  
**Henrique Luiz Sousa:** Eu  
**Rudolfo Borges Oliveira:** acho que no dia que eu tava apresentando ali, que não sei se você percebeu, eu dei uma, eu meio que scrolei a porque tem um bug ali, você tem que abre a tela,  
**Henrique Luiz Sousa:** percebi.  
**Eduardo Costa:** Eu  
**Rudolfo Borges Oliveira:** aí você dar um F5 na no dá um reload depois você muda de versão, muda de versão, dá um reload, depois você volta pra versão que você quer ver, aí ele acaba mostrando ali a o que fica correto.  
**Henrique Luiz Sousa:** Hum.  
**Rudolfo Borges Oliveira:** Mas tem esse bug também que se for usar uma ferramenta, a gente teria que resolver o bug ali para realmente conseguir o pessoal conseguir ver o histórico.  
**Henrique Luiz Sousa:** Tá.  
**Eduardo Costa:** acho que para essa dois de cobrança e o do jeito que tá hoje não atende, porque eh teria que ser uma  
**Henrique Luiz Sousa:** Não. E eles precisam em massa. É, um a um para eles é ruim também.  
**Eduardo Costa:** segunda  
**Henrique Luiz Sousa:** Eles falaram que precisam de, sei lá, n personons saber ali o o o o o histórico  
**Eduardo Costa:** aí acho que já virou uma demanda analítica já.  
**Henrique Luiz Sousa:** que é,  
**Eduardo Costa:** Eu não  
**Henrique Luiz Sousa:** eu até dei um ping na Dani, eu achei que ela ia entrar hoje aqui,  
**Eduardo Costa:** sei.  
**Henrique Luiz Sousa:** mas eu dei um ping nela para perguntar se já não tem alguma coisa assim no MDO lá de de pessoas.  
**Eduardo Costa:** Mas é isso. Eu eu não mudaria o comportamento, mas a gente tem que pensar em uma solução para ele. Assim,  
**Henrique Luiz Sousa:** É.  
**Eduardo Costa:** como a gente tem o histórico, né, a gente não tá deletando o dado, a gente consegue, tá?  
   
 

### A transcrição foi encerrada após 00:35:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
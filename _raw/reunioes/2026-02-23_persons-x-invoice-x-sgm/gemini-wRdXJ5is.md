# ð Observações  

 23 de fev. de 2026

## Persons X Invoice X SGM

Convidados [Lucas Souza](mailto:lucas.souza2@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [Persons X Invoice X SGM](https://www.google.com/calendar/event?eid=MHV1dG4xODkzaW5pNjJiaTBtdnRxdmg2cGcgcnVkb2xmby5vbGl2ZWlyYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.shjp8hg6khvm) 

  

### Resumo

Rudolfo Borges Oliveira, Andre Da Silva Cardoso e Aurelio Saraiva discutiram problemas de migração para V2 nos serviços \`Invoice\` e \`SGM\` (Security Group Manager), identificando falhas na ausência do \`full name\` no SGM devido a versões desatualizadas da V2 e a problemas de endereço vazio no \`Invoice\`. Para o SGM, foi acordado que o serviço \`Lowa Restructure\` deve passar a versão utilizada no processo, e Aurelio Saraiva afirmou que não há impedimento em liberar a edição do nome no *backoffice* para que consultores resolvam a ausência de \`full name\`, já que o processo é auditado. A solução final definida foi rodar uma migração sobre os IDs de \`person\` e \`Invoice\` da base LOA que ainda não foram migrados, adaptando a migração para utilizar a última versão da V1 se a V2 não estiver disponível.

### Detalhes

  - **Discussão de Problemas de Migração V1/V2 (Invoice e SGM)**: Rudolfo Borges Oliveira iniciou a conversa para discutir pontos relacionados aos serviços \`Invoice\` e \`SGM\` (Security Group Manager), que ainda consomem a V1 devido a problemas encontrados após a ativação da V2 ([00:00:00](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.stn6xyvmn5zv)). No contexto do SGM, o problema surge quando uma pessoa não tem o nome completo (\`full name\` nulo), e o SGM espera o \`full name\` como obrigatório no *parser* do JSON, causando uma falha. Para o \`Invoice\`, o problema está relacionado ao endereço, que chega como *string* vazia, quebrando o fluxo, pois um endereço inválido é pior do que a ausência de endereço ([00:02:32](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.o6acjy79ny3f)).
  - **Análise do Comportamento da Ausência de \`full name\` no SGM**: Rudolfo Borges Oliveira explicou que a Business Unit (BU) atualiza os dados, e em uma determinada versão (32), o \`full name\` e outras informações estavam presentes, permitindo que o fluxo de *onboard* fosse concluído e um evento \`Lua created\` fosse gerado ([00:03:53](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.q5rrpea20br1)). O \`person\` consome esse evento e, olhando sempre para a V2, pega uma versão sem os dados atualizados (V2 na versão 2) e a joga no topo (versão 33), resultando na ausência do \`full name\`. Rudolfo Borges Oliveira observou que, para o SGM, não haveria alternativa, pois ele não utiliza a versão, caindo na mesma situação independentemente de estar consumindo V1 ou V2 ([00:06:01](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.mzdfyis5owe5)).
  - **Discussão sobre Fluxo e Necessidade da Versão no SGM**: Aurelio Saraiva levantou a questão de que o SGM deveria estar recebendo o número de versão da \`person\`, especialmente por se tratar da assinatura de um contrato, onde o resultado final precisa ser conhecido ([00:07:09](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.odi88nd4ypvr)). Rudolfo Borges Oliveira confirmou que a versão chega no serviço \`Lowa Restructure\`, mas não é enviada ao SGM ([00:08:09](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.svlh9xwm12yb)). Eles concluíram que o \`Lowa Restructure\` deveria estar passando a versão utilizada no processo para o SGM, concordando que a última versão atualizada pelo consultor deveria ser a considerada ([00:09:04](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.s55zlus0874x)).
  - **Acesso e Edição de Dados pelo Consultor no Backoffice**: Um ponto levantado por Rudolfo Borges Oliveira foi que o consultor consegue alterar o contato e o endereço, mas não o nome, o que impede a resolução do problema de ausência do \`full name\`. Aurelio Saraiva afirmou que não vê problema em liberar o acesso para edição do nome, pois todo o processo é auditado, garantindo rastreabilidade completa sobre qual usuário realizou a alteração ([00:10:56](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.gl3ik2atydav)).
  - **Alternativa para Prevenir Valores Vazios e o Problema da Migração V1/V2**: Andre Da Silva Cardoso questionou se seria possível impedir a atualização de um valor para vazio, como o nome. Aurelio Saraiva esclareceu que o controle para impedir a mudança de nome para vazio já existe, e o problema atual é uma falha de processo entre V1 e V2, onde a V2 foi criada em um momento sem nome, e as edições subsequentes na V1 não foram refletidas automaticamente na V2 ([00:11:48](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.9rokw7bqvlls)). Rudolfo Borges Oliveira detalhou que a V2 foi gerada a partir de uma versão antiga (V2 na versão 2) que não continha o nome, apesar de atualizações posteriores na V1 (até a versão 32) terem nome ([00:12:41](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.ika5i3ikinru)).
  - **Proposta de Migração para V2 no \`Platform\` e Casos Antigos Pendentes**: Aurelio Saraiva sugeriu que, uma vez que o processo passou pela formalização (\`5 al refim\`), o \`Platform\` poderia executar a migração para a V2 ([00:13:20](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.kj1dfo5jf4ol)). Rudolfo Borges Oliveira concordou, mas ressaltou que os novos casos não devem mais apresentar o problema, pois a LOA já estaria realizando a migração ([00:14:14](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.napt0dxgv13p)). O problema persiste nos casos antigos que ainda não foram migrados, como participantes de contrato que não estão na base de *debtors* ([00:15:03](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.ic5v2bpulf2u)).
  - **Decisão de Roda de Migração nos IDs de \`Person\` e \`Invoice\`**: A principal conclusão alcançada foi a alternativa de rodar a migração sobre os IDs de \`person\` da base de LOA, que ainda não foram migrados. Rudolfo Borges Oliveira concordou que esta seria a forma mais rápida de ligar a migração e resolver o problema do SGM ([00:15:52](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.qvkrve3o4h9n)). Eles decidiram aplicar a mesma solução para o problema do \`Invoice\`, que lida com dados desatualizados de consignados legados, que também não foram migrados ([00:17:57](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.h5w1hxj16k2a)). A migração será adaptada para que, se a versão não estiver disponível, ela utilize a última versão da V1, resolvendo também o problema em casos que entram em LOA sem versão ([00:19:01](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.hsykjh17v7u)).
  - **Sinalização no Histórico e Próximos Passos**: Foi confirmado que a execução da migração deve entrar no histórico de alteração e sinalizar que uma migração foi rodada, garantindo a rastreabilidade e auditoria da modificação ([00:16:34](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.pd9my527u0xg)). Rudolfo Borges Oliveira sinalizou que criará as tarefas no quadro para dar continuidade. Aurelio Saraiva se comprometeu a verificar com a equipe de contrato (Henrique) para garantir que a versão seja passada ao SGM, o que exigirá uma mudança no fluxo do \`Lowa Restructor\` do SGM ([00:19:47](https://docs.google.com/document/d/1yO-BSp7ffvDT4Q3ipxgrcdETzVkFTiIngbawRdXJ5is/edit?ouid=108913238464406425154#heading=h.uipguroihxc)).

### Próximas etapas sugeridas

  - Rudolfo Borges Oliveira irá criar as tarefas no quadro para realizar a migração das bases de LOAN e de Invoice.
  - Aurelio Saraiva irá falar com a equipe de contract (Renato e Henrique) para garantir que a versão seja passada no fluxo do low restructor do SGM.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=aBLgzznnNt8XI6-zoZkQDxIUOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 23 de fev. de 2026

## Persons X Invoice X SGM - Transcrição

### 00:00:00

   
**Rudolfo Borges Oliveira:** Pá, bom dia, Aurélio,  
**Aurelio Saraiva:** E aí, Rodolfo? Bom dia.  
**Rudolfo Borges Oliveira:** tudo bom?  
**Aurelio Saraiva:** Tudo ótimo?  
**Lucas Souza:** E aí, gente, bom  
**Rudolfo Borges Oliveira:** Lucas  
**Aurelio Saraiva:** E aí,  
**Lucas Souza:** dia.  
**Aurelio Saraiva:** Lucas?  
**Lucas Souza:** Vocês não se importam se eu tiver comendo, não, né?  
**Rudolfo Borges Oliveira:** Não, eu também tô aqui,  
**Lucas Souza:** Boa.  
**Rudolfo Borges Oliveira:** cara.  
**Andre Da Silva Cardoso:** Pessoal,  
**Aurelio Saraiva:** No.  
**Rudolfo Borges Oliveira:** Bom dia, André.  
**Andre Da Silva Cardoso:** vocês estão me ouvindo?  
**Rudolfo Borges Oliveira:** Agora sim,  
**Andre Da Silva Cardoso:** Maravilha. Desculpem o atraso.  
**Rudolfo Borges Oliveira:** sem problema. Acho que o o Henrique acho que não vai participar. Acho que é só a gente. Então podemos começar,  
**Andre Da Silva Cardoso:** Uhum.  
**Rudolfo Borges Oliveira:** né? Bom, acho que a ideia da dessa essa conversa, mas pra gente discutir ali os pontos do invoice e do SGM, né? Tem uma trad e são detalhes, né? Acho que na trad do do problema e das das possibilidades, opções, etc. Achei que conversei coméli, acho que valeria a pena a gente marcar uma uma colga, né?  
   
 

### 00:02:32

   
**Rudolfo Borges Oliveira:** Aí até para colocar o o Lucas e o André na mesma página, eh nós fizemos ali o processo de migração, né, e e adaptação do serviço de Fiopsy Collections para V2. de todos os serviços foram lembrar agora de cabeça, mas esses 12 serviços ali ficou ali ficaram o o invoice SGM ali ainda consumindo a V1 por conta de alguns problemas que nós pegamos depois que ligamos a a V2. E é para trazer contexto eh do SGM. Basicamente o que acontece que quando cai uma person que não tem nome, é o full name ali tá nulo,  
**Andre Da Silva Cardoso:** Yes.  
**Rudolfo Borges Oliveira:** eles esperam lá na na no parcel do do Jason deles o o full name obrigatório e aí quebra, então quebra no passo do consumo do de person, isso do SGM e do invoice, basicamente é o endereço. conversando até com o pessoal lá de de collections, eh, com Reginaldo, ele falou que o problema não é nem ter o endereço, não ter o endereço, é ter o endereço inválido, porque o endereço chega com como string vazias, então se não chegasse endereço, não teria problema, mas como chega o endereço inválido, acaba quebrando ali o a a o fluxo deles também. Aí acho que o problema é esse.  
   
 

### 00:03:53

   
**Rudolfo Borges Oliveira:** E bom, eu vou tentar compartilhar ali o que eu analisei ali da dos casos, alguns casos que a gente vai entendendo aqui. Aí foi ali é o ponto da discussão na trad, né? Eu coloquei alguns casos na trad o problema e pensar em alternativas. Deixa eu abrir rapido aqui. Esse caso aqui é um caso.  
**Andre Da Silva Cardoso:** Nossa,  
**Rudolfo Borges Oliveira:** Alô, me escutando?  
**Aurelio Saraiva:** Tô tô ouvindo  
**Andre Da Silva Cardoso:** ô, não tem nada aí,  
**Rudolfo Borges Oliveira:** É que deu uma Não,  
**Andre Da Silva Cardoso:** nada,  
**Aurelio Saraiva:** sim.  
**Andre Da Silva Cardoso:** nada, nada,  
**Rudolfo Borges Oliveira:** esse piscou aqui minha minha tela. Perdão, acho que eu voltei agora.  
**Andre Da Silva Cardoso:** né?  
**Rudolfo Borges Oliveira:** Bom, esse aqui foi um caso de SGM, é justamente esse ponto, né? ele quebra pela falta do nome. Eh, e aí olhando aqui histórico para entender aqui o que acontece, dá pra gente perceber que a BU ela vai atualizando ali os dados. Então, nessa versão aqui, na versão 32, a gente tem o o full name, temos mais informações, não só o full name, como o contato, etc. E aí ele entra no fluxo de onboard de low.  
   
 

### 00:06:01

   
**Rudolfo Borges Oliveira:** Aí aqui não, isso aqui é contrato, contratação, não é, não é renegociação. Entra no fluxo de onboard de LOA. Lua faz todo o processo, valia os dados aqui da BU, no caso, esses dados aqui são válidos, passa pelo fluxo e gera o evento de Lua created, que é esse evento aqui que é gerado. E aí o person consome esse evento, só que ele sempre olha paraa V2. Então acho que a V2, nesse caso, acho que tá aqui na na três ou na dois, eu não lembro agora. É, acho que aqui na dois que a gente recebe o evento de alto, gera V2. Então, V2 tá nessa versão com com dados atualizados. Ele pega essa versão aqui e gera 33. Então, ele acaba jogando a 33 no topo.  
**Andre Da Silva Cardoso:** Sì.  
**Rudolfo Borges Oliveira:** E por isso que a gente acaba tendo esse comportamento de não ter aqui o full name, né? Eh, no caso do SGM não teria alternativa porque o SGM não usa não não olha pra versão. Então, independente de qual versão ele estivesse consumindo ali, caria na mesma na mesma situação. Se fosse V1, V2, caria na mesma situação.  
   
 

### 00:07:09

   
**Aurelio Saraiva:** Tá beleza? Mas aí nesse caso aí é é do SGM assim. A gente precisa ver lá no SGM porque lá precisa receber a V2, receber V2, desculpa, precisa receber o número, a versão da da persa. Porque o seguinte, a gente tá falando de um sistema, e eu sei que não é o problema do do de user account aqui, sabe, do problema, mas assim, cara, a gente tá falando de assinatura de um contrato,  
**Rudolfo Borges Oliveira:** Угуm.  
**Aurelio Saraiva:** sabe? E aí, eh, eu tô mandando a assinatura de contrato onde eu não sei o resultado final do contrato. Eu não sei se o nome vai est em branco, se o nome vai tá escrito Maria, quando deveria estar João, sabe? Eu não sei se o endereço é XPTO ou é o outro, sabe? Então, eh, a gente tem um problema de fluxo de de processos aqui, sabe? Eh, lá da provavelmente tem que resolver isso lá em alto refim. Se se esse for um caso de só de alto refim, a gente resolve isso lá, sabe? Mas o SGM a gente deveria tá recebendo a versão aí com obrigatório, né?  
   
 

### 00:08:09

   
**Rudolfo Borges Oliveira:** Então, a versão ela chega no lowa restructure, acho que é esse o nome, o serviço, não vou lembrar agora. E só que ele não manda pro SGM, mas essa versão que chega lá, ele é a versão do contrato, ou seja, beleza, por fluxo de de assinatura de contrato acho que funciona, porque a a atualiza os dados, manda pra LOA, LOA vai mandar ali o processo de de geração desse de assinatura do contrato, né? envio do do do e-mail para assinatura do contrato com aquela versão que acabou de passar por  
**Aurelio Saraiva:** Não, mas mas não deveria passar pro long.  
**Rudolfo Borges Oliveira:** Lua.  
**Aurelio Saraiva:** Só tô falando de uma estatura de contrato. Isso vem da BU, né? Não de long.  
**Rudolfo Borges Oliveira:** Não, esse esse essa chamada vem do Luan  
**Aurelio Saraiva:** Ah, tá.  
**Rudolfo Borges Oliveira:** Restrictor.  
**Aurelio Saraiva:** Então a gente tá falando de um topup e uma reestruturação, não de uma originação no normal.  
**Rudolfo Borges Oliveira:** Nesse caso aqui,  
**Aurelio Saraiva:** É.  
**Rudolfo Borges Oliveira:** sim. Nesse caso aqui, sim.  
**Aurelio Saraiva:** Tá? É, nesse caso também mesma coisa.  
   
 

### 00:09:04

   
**Aurelio Saraiva:** Então, o long restruct deveria estar passando a versão a versão que foi utilizada no processo ali, né, para pro SGM, né?  
**Rudolfo Borges Oliveira:** Mas a gente cai numa situação, Orélio, que ah foi um dos casos que eu peguei também, eh, do consultor alterar o e-mail. Se a gente for olhar paraa versão de LOA do contrato, a gente não teria também essa alteração, né? teria que ser a a última versão atualizada pelo consultor. Isso.  
**Aurelio Saraiva:** Beleza? A última versão atualizada pelo consultor nesse caso, porque assim, se eles vão atualizar os dados via consultor, eh, lá no no caso de restauração, eu entendo que vai ser via Greencare, correto? Porque é um contrato que tá na estrutura de  
**Rudolfo Borges Oliveira:** Eles fazem via backoffice hoje, né?  
**Aurelio Saraiva:** vão fazer, estão fazendo isso a backofice,  
**Rudolfo Borges Oliveira:** Exatamente. Que foi o que nós fizemos a desatal,  
**Aurelio Saraiva:** tá?  
**Rudolfo Borges Oliveira:** eh, continuamos o o custom registration, né? Direcionando pro pro backoffice.  
**Aurelio Saraiva:** Uhum. Isso. Beleza.  
   
 

### 00:10:03

   
**Rudolfo Borges Oliveira:** Aí eles fazem via backoffice hoje.  
**Aurelio Saraiva:** Mas aí, mas eles fazem viafice, né? Ou seja, eles estão corrigindo os dados, né?  
**Rudolfo Borges Oliveira:** Isso.  
**Aurelio Saraiva:** Teoricamente eu tô pegando, eu tô salvando na última versão de da V2,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Aurelio Saraiva:** então ali deveria tá OK.  
**Rudolfo Borges Oliveira:** Ч.  
**Aurelio Saraiva:** Aí quando eu gerar o contrato o long restruct deveria pegar a a última versão de talvez V2, porque foi o que o cliente acabou de de mandar e mandar o e mandar a versão  
**Rudolfo Borges Oliveira:** fe  
**Aurelio Saraiva:** junto, né? Não só com V12, ele deveria mandar a versão junto. Por quê? Porque foi o que ele editou. Porque outra pessoa pode,  
**Rudolfo Borges Oliveira:** certo.  
**Aurelio Saraiva:** enquanto tá sendo o processo de assinatura de contrato, alguém pode lá editar dado e e manipular o processo.  
**Rudolfo Borges Oliveira:** Perfeito. Então são dois pontos. eh, ele teria que ter acesso aqui essa aba de alteração de dados, porque a gente, no fluxo que nós temos, ele não consegue acessar, por exemplo, o nome, não consegue alterar o nome.  
   
 

### 00:10:56

   
**Rudolfo Borges Oliveira:** É um dos pontos que eles eles tinham relatado ali que eles conseguem alterar o contato,  
**Andre Da Silva Cardoso:** Iso.  
**Rudolfo Borges Oliveira:** endereço, mas eles não conseguiam resolver o problema porque não dava para adicionar o nome,  
**Aurelio Saraiva:** É, aí a gente teria que dar dar acesso e assim eu não vejo o problema da dar o acesso,  
**Rudolfo Borges Oliveira:** dá acesso ao nome.  
**Aurelio Saraiva:** tá? Eh, todo o log de toda a estrutura aqui,  
**Rudolfo Borges Oliveira:** Угуm.  
**Aurelio Saraiva:** cara, é tudo auditado. A gente tem rastreabilidade completa, cara. Eu sei exatamente quem é o usuário que fez isso, sabe? Então, OK, a gente tem um problema lá que devia estar se agregando acesso por perfil cliente e tudo mais, não acredita? Deveria, mas isso é um trabalho complexo que a gente tem que mapear ao longo da lance inteira, sabe? É muito difícil a gente chegar aqui e dizer assim: "Olha, a equipe XPTO aqui não eh não consegue editar o nome, né, porque as nossas estruturas de operação são disfuncionais, né?  
**Rudolfo Borges Oliveira:** Tá.  
**Andre Da Silva Cardoso:** Beleza.  
**Aurelio Saraiva:** Então fala aí,  
**Andre Da Silva Cardoso:** Deixa,  
   
 

### 00:11:48

   
**Aurelio Saraiva:** fala aí que a gente tá falando  
**Andre Da Silva Cardoso:** deixa eh não,  
**Rudolfo Borges Oliveira:** É, é  
**Andre Da Silva Cardoso:** tranquilo. Não, não,  
**Aurelio Saraiva:** aí.  
**Andre Da Silva Cardoso:** não. vocês estavam seguindo uma linha de pensamento e eu vou,  
**Rudolfo Borges Oliveira:** verdade.  
**Andre Da Silva Cardoso:** talvez eu saia duas coisas. Eh, esse cara teve nome em algum lugar? Ele teve nome no passado.  
**Rudolfo Borges Oliveira:** He.  
**Andre Da Silva Cardoso:** Pergunta: "Fica com a gente a atualização? Será que a gente não, isso eu tô perguntando, perdão, ignorância. Não, não tem como a gente analisar e impedir a gente de atualizar para um um valor vazio. Eu entendo a gente atualizar um valor, tipo assim, nome para mudar o nome da pessoa, mudar o endereço da pessoa. Agora a gente mudar para vazio, seria melhor a gente impedir isso. Não.  
**Rudolfo Borges Oliveira:** Então aí são eh  
**Aurelio Saraiva:** Isso já já tem esse controle, tá? Só repir, já tem esse controle, tá, André? Ele impede já de de mudar o nome para vazio, tá? O que acontece é uma é um processo aí entre V1 e V2, tá?  
   
 

### 00:12:41

   
**Aurelio Saraiva:** Onde eu criei uma V2 e em um momento que não tinha nome e ele se se manteve,  
**Andre Da Silva Cardoso:** Entendi.  
**Aurelio Saraiva:** tá? E aí, enquanto isso, o pessoal foi editando na V1,  
**Andre Da Silva Cardoso:** Entendi.  
**Aurelio Saraiva:** só que os dados da V1,  
**Rudolfo Borges Oliveira:** É que foi criado aqui.  
**Aurelio Saraiva:** eles não vão para V2 automaticamente, né?  
**Rudolfo Borges Oliveira:** É,  
**Andre Da Silva Cardoso:** Entendi.  
**Rudolfo Borges Oliveira:** ele foi editado aqui. A a V2 foi criada aqui nesse momento.  
**Andre Da Silva Cardoso:** E aí a V2 foi criada sem  
**Rudolfo Borges Oliveira:** E aí depois vá a V1,  
**Andre Da Silva Cardoso:** número,  
**Rudolfo Borges Oliveira:** exatamente aqui não tinha nome e aí várias atualizações aqui na V1. Até aqui tinha nome,  
**Aurelio Saraiva:** M.  
**Rudolfo Borges Oliveira:** até essa versão 32 tinha nome. Aí veio a assinatura do contrato,  
**Andre Da Silva Cardoso:** tá?  
**Rudolfo Borges Oliveira:** a gente consome um evento lá de LOA, né, que ele se torna o cliente e aí a gente gera aqui uma uma V2 a partir desse  
**Andre Da Silva Cardoso:** Uhum.  
**Rudolfo Borges Oliveira:** evento, né? E para gerar V2, a gente pegar a última V2 que já tá no na nossa base,  
   
 

### 00:13:20

   
**Aurelio Saraiva:** Uhum.  
**Andre Da Silva Cardoso:** Tá.  
**Rudolfo Borges Oliveira:** que no caso seria a base para essa 33, foi a versão dois aqui, que não tinha nome.  
**Aurelio Saraiva:** Entendi.  
**Rudolfo Borges Oliveira:** E aí esse ponto  
**Andre Da Silva Cardoso:** Tá.  
**Aurelio Saraiva:** Ô Rodolfo, uma alternativa aí, né? Porque assim, pelo que o fluxo vem porque assim, se passou se passou pela plataforma 5 al refim, tá? Significa que a gente tá lidando com o caso de top, tá?  
**Rudolfo Borges Oliveira:** Ага.  
**Aurelio Saraiva:** Eh, e assim, uma vez que passou na formalização, na formalização de de alto fim, tá? Eh, a parte de long é é apenas a etapa final, sabe? A assinatura do contrato,  
**Rudolfo Borges Oliveira:** Sì,  
**Aurelio Saraiva:** tudo mais,  
**Rudolfo Borges Oliveira:** sì,  
**Aurelio Saraiva:** tá? Eh,  
**Rudolfo Borges Oliveira:** sì.  
**Aurelio Saraiva:** talvez faça sentido o plataform, né? No momento que eu já rodou as formalizações, daí sim ele fazia a migration para V2, tá? Mas nesse momento aqui,  
**Rudolfo Borges Oliveira:** Tá aqui,  
**Aurelio Saraiva:** sabe?  
   
 

### 00:14:14

   
**Aurelio Saraiva:** Ou seja, não é esse,  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** não é o FGM que faz isso, sabe?  
**Rudolfo Borges Oliveira:** Aqui,  
**Aurelio Saraiva:** É porque ali é um momento que eu já passei pela validação,  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** já sei, tá tudo certo. Então, talvez ali eu eu poderia eh poderia não, nesse caso, eu poderia confiar já, porque já passou por política, validação de um monte de coisa,  
**Rudolfo Borges Oliveira:** Sim,  
**Aurelio Saraiva:** né? E aí se rodar V2,  
**Rudolfo Borges Oliveira:** eu concordo.  
**Aurelio Saraiva:** aí eu preencho todos os dados da V2, né, com os dados da V1,  
**Rudolfo Borges Oliveira:** Sim, concordo.  
**Aurelio Saraiva:** né?  
**Rudolfo Borges Oliveira:** Mas acho que esse problema, Aurélio, deve deve acabar. Acho que a gente não teremos mais casos assim a partir de janeiro, porque se você for olhar,  
**Aurelio Saraiva:** Угуm.  
**Rudolfo Borges Oliveira:** essa aqui é uma versão foi atualizada no dia 11 de dezembro, que foi antes ali da gente ligar a migração em Lua. Então aqui, como a gente tá passando por LOA, Lua já teria feito a migração. Aí teria aqui uma migration antes e Lua passa a usar agora os dados ali da V2, entendeu?  
   
 

### 00:15:03

   
**Rudolfo Borges Oliveira:** Acho que os novos casos não não teremos problema. O problema são os casos antigos que ainda estão ali e que não foram migrados. não for, esse caso aqui, por exemplo, é um participante do contrato, ele não tá lá na base de detters, ele não foi migrado, então, eh, e então não teve essa esse ajuste de verão. Acho que próximos próximos casos a gente já tem já tá já tem a solução em La,  
**Aurelio Saraiva:** Tá certo.  
**Rudolfo Borges Oliveira:** né?  
**Aurelio Saraiva:** Mas,  
**Rudolfo Borges Oliveira:** Acho que não teria problema aqui em Lua.  
**Aurelio Saraiva:** mas a gente não tem a lista do dos participantes  
**Rudolfo Borges Oliveira:** Aí teria que teria que migrar essa base de lua.  
**Aurelio Saraiva:** não. Não, mas aí mas é que tá,  
**Rudolfo Borges Oliveira:** É.  
**Aurelio Saraiva:** mas lá low a gente tem essa, essa a gente tem os ID de person de todos os participantes que não foram me ligados, tá? Long,  
**Rudolfo Borges Oliveira:** Tá,  
**Aurelio Saraiva:** é isso,  
**Rudolfo Borges Oliveira:** nós temos a ID inversão,  
**Aurelio Saraiva:** tá?  
**Rudolfo Borges Oliveira:** não temos os dados como débitros,  
**Aurelio Saraiva:** E beleza.  
**Rudolfo Borges Oliveira:** mas temos a  
   
 

### 00:15:52

   
**Aurelio Saraiva:** E aí minha dúvida,  
**Rudolfo Borges Oliveira:** diversão.  
**Aurelio Saraiva:** por que que a gente não roda migration em cima desses IDs de de  
**Rudolfo Borges Oliveira:** É uma alternativa.  
**Aurelio Saraiva:** persa?  
**Rudolfo Borges Oliveira:** É justamente esse o ponto que a gente que era pra gente chegar aqui nessa conclusão.  
**Andre Da Silva Cardoso:** menos frixção, né?  
**Rudolfo Borges Oliveira:** a gente vai para um caminho mais rápido de ligar a migração em algum ponto ou se a gente faz a migração dessa base de de LAN, né? São duas bases, na verdade. Esse é o problema da SGM.  
**Aurelio Saraiva:** É,  
**Rudolfo Borges Oliveira:** Aí depois tem a base do Invice que a gente pode conversar  
**Andre Da Silva Cardoso:** Quantos?  
**Aurelio Saraiva:** não, beleza. É, eu acho que por, cara,  
**Rudolfo Borges Oliveira:** depois.  
**Aurelio Saraiva:** por causa do do SGM aí, cara, a gente poderia pegar todas essas ID e já migrar, sabe? Para mim roda migration ali e jogo,  
**Rudolfo Borges Oliveira:** É.  
**Aurelio Saraiva:** tá? O ponto que eh eu tinha questionado a última solução ali era a gente colocar o processo de migration num código, né, oculto, né? Ou seja, uma vez que a gente colocou lá, cara,  
   
 

### 00:16:34

   
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** a gente vai voltar para esse problema,  
**Rudolfo Borges Oliveira:** Sim, sim.  
**Aurelio Saraiva:** né?  
**Rudolfo Borges Oliveira:** Então,  
**Aurelio Saraiva:** Então assim,  
**Rudolfo Borges Oliveira:** eu acho que a solução a  
**Aurelio Saraiva:** eu preferia, é, é melhor que a gente rolde, sabe? Rode.  
**Rudolfo Borges Oliveira:** Certo.  
**Aurelio Saraiva:** Provavelmente deve rolar mais algum outro caso aí que algum side effect que a gente não saiba, beleza,  
**Rudolfo Borges Oliveira:** Sim.  
**Aurelio Saraiva:** deixa acontecer e a gente pensa no processo, tá? Mas eu acho que é melhor do que ficar o código lá oculto lá resolvendo automaticamente quando não deveria estar fazendo isso,  
**Rudolfo Borges Oliveira:** Não, eu acho  
**Aurelio Saraiva:** sabe?  
**Andre Da Silva Cardoso:** E se a gente rolar, perdão,  
**Rudolfo Borges Oliveira:** que  
**Andre Da Silva Cardoso:** se a gente rolar essa migration, entra nesse histórico aí de alteração.  
**Rudolfo Borges Oliveira:** entra, entra. Porque a migration ele pegaria a versão dois, né, que é a versão que tá aqui sem nome,  
**Andre Da Silva Cardoso:** Uhum.  
**Rudolfo Borges Oliveira:** sem alguns dados, pegaria a versão da V1 que tá em lua e faria faria um merge ali dos dados, sabe?  
   
 

### 00:17:19

   
**Rudolfo Borges Oliveira:** né,  
**Andre Da Silva Cardoso:** Não,  
**Rudolfo Borges Oliveira:** de um sobreposição de alguns dados.  
**Aurelio Saraiva:** É, a gente poderia sinalizar aí,  
**Andre Da Silva Cardoso:** não é essa  
**Aurelio Saraiva:** né,  
**Rudolfo Borges Oliveira:** Vou deixar aqui.  
**Aurelio Saraiva:** ô Rodolfo, né? A gente podia sinalizar aí que rodou uma migration, né? Assim,  
**Rudolfo Borges Oliveira:** Sinaliza,  
**Aurelio Saraiva:** esses dados vem lá da Isso.  
**Andre Da Silva Cardoso:** isso.  
**Rudolfo Borges Oliveira:** sinaliza.  
**Andre Da Silva Cardoso:** Então,  
**Aurelio Saraiva:** poderia  
**Andre Da Silva Cardoso:** maravilha, porque aí fica informado para todo mundo o que que aconteceu, ter um audit entender. Se alguém chegar lá na frente e falar assim: "Pô, cara, mas o cara apareceu aqui um número que um nome que a gente não sabe de que veio e tudo, mas beleza, foi a gente que fez". Então, tipo assim, não vai ser uma modificação aleatória sem sem origem,  
**Rudolfo Borges Oliveira:** A gente tem essa,  
**Andre Da Silva Cardoso:** entendeu?  
**Rudolfo Borges Oliveira:** deixa eu só pegar aqui o meu o meu cadastro que aí dá para mostrar para vocês como fica ali no histórico, mas nós temos sim, nós temos essa sinalização ali do foi rodada a  
**Andre Da Silva Cardoso:** Maravilha.  
   
 

### 00:17:57

   
**Rudolfo Borges Oliveira:** migration alguma aqui. Aqui tem um update, tem um patch lá de service, né, que é da, no caso aqui do fluxo de service, né, tem um patch de service e tem depois ali a execução da migration. A gente tem aqui essa sinalização.  
**Andre Da Silva Cardoso:** Boa.  
**Aurelio Saraiva:** Tá, fechou então, cara.  
**Rudolfo Borges Oliveira:** Eh,  
**Aurelio Saraiva:** Já manda bala esse negócio.  
**Andre Da Silva Cardoso:** É,  
**Aurelio Saraiva:** Roda  
**Andre Da Silva Cardoso:** também acho. Bom, eu focaria hoje  
**Aurelio Saraiva:** aí.  
**Rudolfo Borges Oliveira:** tá. E aí outro ponto acho que vai vai pelo mesmo caminho,  
**Andre Da Silva Cardoso:** nisso.  
**Rudolfo Borges Oliveira:** que é outro ponto é a base de de invoice. Os casos de invoice ali são casos eh são casos de consignado legado, que é aquele ADM lá. Essa base não foi migrada, então eh cai casos ali de  
**Andre Da Silva Cardoso:** M.  
**Rudolfo Borges Oliveira:** em no fluxo de invoice com dados também desatualizados. Porque não passou pelo fluxo migração. Acho que é o mesmo, é o mesmo, acho que é a mesma solução, né? Pegar essa base.  
**Aurelio Saraiva:** Mas a gente tem acesso A gente tem o acesso ao ID, tem acesso,  
   
 

### 00:19:01

   
**Rudolfo Borges Oliveira:** Tem acesso a ID e a versão.  
**Aurelio Saraiva:** tem acesso ao ID e a versão correta,  
**Rudolfo Borges Oliveira:** A versão não tenho certeza, Aurélio. A ID nós temos a versão não consigo. Eu preciso confirmar ali com o Reginald,  
**Aurelio Saraiva:** tá? É, a gente pode,  
**Rudolfo Borges Oliveira:** mas o ID nós temos.  
**Aurelio Saraiva:** é, eu acho que a gente pode fazer a mesma coisa, cara. A gente faz é o processo de migração ali, tá? Se a gente tiver o ID, a gente usa o ID, né? Senão a gente usa a última versão mesmo de da  
**Rudolfo Borges Oliveira:** usar diversão, né?  
**Aurelio Saraiva:** V1.  
**Rudolfo Borges Oliveira:** É, o a migração já tá adaptada para isso. Se não tem a versão, a gente pega a última da V1, porque tem uns casos de home que vai entra em lua sem versão. Então, a gente adaptou a migração para ele pegar a última da V1 e resolve também um problema lá de voz. Acho que é a mesma coisa.  
**Aurelio Saraiva:** Não fecha, cara. Cara, roda, tu roda, roda para tudo isso aí.  
   
 

### 00:19:47

   
**Aurelio Saraiva:** E aí é, cara, depois a gente vê histórica, tá tudo ali, tá? Tem tudo mapeado.  
**Rudolfo Borges Oliveira:** Tá beleza,  
**Aurelio Saraiva:** Eh,  
**Rudolfo Borges Oliveira:** então.  
**Aurelio Saraiva:** e aí a gente fecha esse esse problema aí pra gente dar como encerrado esse essa migração dentro também,  
**Rudolfo Borges Oliveira:** Tá beleza. Então,  
**Aurelio Saraiva:** né?  
**Rudolfo Borges Oliveira:** fechado. Então eu vou criar essas tes lá no quadro e a gente conversa mais tarde ali na  
**Andre Da Silva Cardoso:** Boa.  
**Aurelio Saraiva:** Tá. E aí é o SGM, cara, depois eu vou ver com eu vou falar com o time de contract lá. vai ficar na mesma tribe aqui também com o Rodolfo. Mas o Rodolfo não, com Renato, né, pra gente garantir que a gente tá passando a versão  
**Rudolfo Borges Oliveira:** Ah,  
**Aurelio Saraiva:** lá.  
**Rudolfo Borges Oliveira:** tá. Ah, o Henrique que tá lá, né? O Henrique tá sente do problema.  
**Aurelio Saraiva:** Ah, tá.  
**Rudolfo Borges Oliveira:** O Henrique consegue fazer o track.  
**Aurelio Saraiva:** Ó,  
**Rudolfo Borges Oliveira:** Então,  
**Aurelio Saraiva:** boa.  
**Rudolfo Borges Oliveira:** fechado porque realmente aí tem que mudar o fluxo lá do low restructor do SGM para poder passar a receber versão.  
**Aurelio Saraiva:** Sim.  
**Rudolfo Borges Oliveira:** Beleza? Então, acho que é isso. Eu vou criar as testes aqui, a gente começa mais tarde. Tá beleza?  
   
 

### A transcrição foi encerrada após 00:21:01

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
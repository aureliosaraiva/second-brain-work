# **ð Observações**  

 nov. 4, 2026

## **Reunião em 4 de nov. de 2026 às 15:05 CET**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?usp=drive_web&tab=t.xw07ym9mw8xq) 

  
  

### **Resumo**

Problemas de versionamento debatidos com riscos mapeados e migração para API V2 definida  
  
**Problemas na API V1**  
Versões V1 e V2 geram sobreposição de dados e histórico inconsistente.  
  
**Vantagens da API V2**  
Atualizações atômicas evitam sobrescrever dados não relacionados.  
  
**Migração e Pull Requests**  
Fechamento de pull requests incorretos e adoção da V2 em produtos.

  
  

### **Decisões**

## **Alinhada**

  - **Retorno da esteira de proposal ao toolkit** Ficou alinhado que o fluxo de proposal voltará a utilizar a implementação padrão do toolkit.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Fechar PRs: Encerrar os pedidos de alteração que não seguem as normas da versão 2.
  - \[Gustavo Bertolino\] Reverter implementação Proposal: Ajustar o fluxo Proposal para utilizar o toolkit, garantindo a integridade dos dados durante o processo.

  
  

### **Detalhes**

**Problemas de versionamento e sobreposição de dados na API Person V1**: Aurelio Saraiva aponta que a API Person V1 pode causar problemas de sobreposição de dados e inserção de dados sujos devido à independência do número incremental de versões entre V1 e V2, embora o identificador de pessoa seja o mesmo. Gustavo Bertolino relata que não havia considerado esse cenário de interferência nas versões geradas pela V2 ([00:01:10](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.ycmv99dbt2hs)).

-----

**Riscos de dados inconsistentes em consultas retroativas**: Aurelio Saraiva ilustra como edições combinadas na V1 (como o nome cadastrado em uma peça V1 e o nome social em uma peça V2) geram um histórico fundido e problemático ao ser consultado retroativamente para contratos assinados. Gustavo Bertolino concorda que imputar dados incorretos na pessoa mascara problemas na versão correta ([00:03:29](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.u3k46cqsp6i9)).

-----

**Falhas no uso de operações PATCH sem referenciar a versão**: Aurelio Saraiva explica que requisições GET em bases de histórico e coleções V2 geram divergências quando operações PATCH são usadas sem fixar a versão correta. Gustavo Bertolino aponta que esse bug ocorreu em proposal e em home, onde equipes utilizavam o PATCH sem apontar para uma versão, resultando em perda de dados, e Aurelio Saraiva detalha que o procedimento correto na V1 exige buscar o payload completo, editar e reenviá-lo por completo ([00:08:43](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.zf673bsud63o)).

-----

**Vantagens da V2 e atualizações atômicas**: Aurelio Saraiva destaca as vantagens da V2 por permitir atualizações atômicas e o uso de sub-recursos para manipulação de endereços e contatos, evitando que o PATCH sobrescreva dados não relacionados. Gustavo Bertolino corrobora que essa estrutura delimita adequadamente a porta de entrada para atualizações ([00:12:50](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.g7xpcurqbhrx)).

-----

**Decisões sobre Pull Requests e uso do Toolkit**: Gustavo Bertolino confirma que fechará os pull requests incorretos e reverterá o proposal para utilizar a implementação do toolkit com base na versão correta de referência. Aurelio Saraiva relata que produtos como cartão de benefício, pós-originação, consignado e a nova esteira de automóveis já utilizam a V2, enquanto o home antigo ainda usa a V1 e passará por modernização ([00:14:44](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.dyt6r4c0kxhr)).

-----

**Migração da esteira de Auto Equity e persistência da V1**: Aurelio Saraiva e Gustavo Bertolino discutem a migração da nova esteira de auto equity para a V2, avaliando a necessidade de uma frente separada devido aos efeitos colaterais em propostas em andamento e à sincronização de dados. Aurelio Saraiva esclarece que a V1 continua sendo utilizada exclusivamente em formulários de lead e ambientes B2B, onde dados abertos não podem ser expostos diretamente na V2 ([00:18:31](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.j1r9jh2vicda)).

-----

**Tokens de sistema e fluxo de integração com Alf**: Aurelio Saraiva esclarece que a V2 restringe edições a tokens de cliente ou consultor, mas planeja liberar tokens de sistema para a esteira de auto equity realizar atualizações pontuais controladas. Gustavo Bertolino aborda o fluxo de atualização de contatos via eventos do Alf, e Aurelio Saraiva detalha que dados de contato do tipo conta são sincronizados e centralizados em Person quando alterados ou verificados via OTP, evitando chamadas duplas a sistemas externos ([00:21:28](https://docs.google.com/document/d/1I3QGN7UHssSMEF5nnQ_v5Iwib9UXfEsi9kNqDlrf5tA/edit?ouid=108913238464406425154#heading=h.mqw7o2sv36zx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=FlQnJi1qDdwGadg2oU1fDxIXOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 4, 2026

## **Reunião em 4 de nov. de 2026 às 15:05 CET - Transcrição**

### **00:01:10**

  

**Aurelio Saraiva:** E aí, Gustavo?

**Gustavo Bertolino:** E aí, Aurélio?

**Aurelio Saraiva:** Beleza?

**Gustavo Bertolino:** Beleza.

**Aurelio Saraiva:** Então, vamos falar ali da de perto ali,

**Gustavo Bertolino:** É,

**Aurelio Saraiva:** porque eh o M ali pode causar alguns problemas,

**Gustavo Bertolino:** não entendi seu ponto,

**Aurelio Saraiva:** né?

**Gustavo Bertolino:** cara. Eu não tinha pensado nesse cenário em que a gente não quer sobrepor dados porque realmente pode ter nessa sobreposição uma interferência, né, um dado sujo que não deveria estar ali na na versão gerada por V2, né?

**Aurelio Saraiva:** Isso, isso. O ponto é o seguinte, né? A a person ID, né? Eh, ele é o mesmo tanto na V1 quanto na na V2, tá? E e o número de versões que é utilizado na no incremento, ele é o único independente da da versão. Ou seja, eh, eu tenho 1 2 3 4 5,

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** né, para para V1 quanto para V2, tudo junto, né, como se fosse uma coisa só. Ou seja, então eu posso ter eh uma versão 1 na V0, uma versão 2 na V1, uma versão 3 na V e assim vai,

  
  

### **00:02:09**

  

**Gustavo Bertolino:** Ah,

**Aurelio Saraiva:** né? Ou seja, cada vez que eu coloco uma versão ali, eu incremento uma, tá? eh, independente da de onde eu tô escrevendo, ou seja,

**Gustavo Bertolino:** se é se é API V1 ou V2,

**Aurelio Saraiva:** é é

**Gustavo Bertolino:** vai ter o mesmo mesma quantidade de de versões ali.

**Aurelio Saraiva:** mesma quantidade de versões, só que só que é assim eh não existe não existe uma uma person, né, eh, na V1 e outra na V2, ou seja, eh, ou ela é V1 ou ela é V2.

**Gustavo Bertolino:** Hum, entendi.

**Aurelio Saraiva:** Entende?

**Gustavo Bertolino:** Ela pode estar replicada na V1, mas ela tem como origem a V2.

**Aurelio Saraiva:** Sim, ela é sempre replicada na V1, né? Porque a V1 é uma foto da da do histórico de de todas as a as edições, tá? Deixa eu vou ficar mais fácil aqui. Vou ilustrar aqui rapidinho. Pera aí. Eh, OK. O que acontece, né? Eu posso ter cada um disso aqui é uma uma versão ali,

**Gustavo Bertolino:** Угуm.

**Aurelio Saraiva:** tá?

  
  

### **00:03:29**

  

**Aurelio Saraiva:** Então, ops, perda. OK. Ou seja, aqui, ó, tenho 1 2 3 4, tá? É, isso aqui é o único CPF, tá? eh, por CPF, tá? Só o que acontece nessa versão aqui? Quem criou ela pode ter sido criada eh numa numa peça V1, tá? Pode ser a peça V1, só que aí nessa versão aqui, tá? Eu tenho o nome da pessoa cadastrado, só isso que eu tenho, tá?

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** Aí eu eh alguém foi lá e cadastrou uma peça um V2, tá? E aí eu tenho aqui agora uma peça um V2, tá? Só que nessa peça V2 eu não tenho o nome da pessoa, eu tenho só nome social, tá? E aí que tá quando quando eu consulto eh pelo pelo personage ID, me traz a versão um, ele vai me trazer essa versão aqui. Quando eu falo assim, me retorna versão dois, né, da daquele CPF, né, ele vai me retornar somente com o nome nome social,

**Gustavo Bertolino:** Угуm.

**Aurelio Saraiva:** tá? E assim assim a gente a gente vai fazendo aí, vamos supor que Person V2 aqui colocou e aí o nome aqui da pessoa, tá?

  
  

### **00:05:03**

  

**Aurelio Saraiva:** É XX, tá? E aí a rolou uma edição na peça V2, né? Que agora eu coloco o nome da pessoa, ele vai na V2, só que agora eu tenho o nome social, né? Mais o nome que na verdade é Y y Y, tá? Ou seja, agora eu tenho a V3 aqui com esses dois dados aqui, ou seja, porque na verdade é o merge da informação, tá? Eh, e a V1 continua igual. O que que acontece? Eh, esse caso aqui, deixa eu ver, vou apagar esse aqui só para ilustrar novamente aqui o problema, tá?

**Gustavo Bertolino:** Boa. Угу.

**Aurelio Saraiva:** Eh, aí vamos supor o seguinte, tá? Dentro da da solução que você tava propondo ali, né? O que acontece? Rolou uma edição na V2, tá? E você quer fazer um merge, né? Eh, V1 + V2, tá? O que que vai acontecer agora? Agora eu tenho nome XX e tenho o nome

**Gustavo Bertolino:** nome social.

**Aurelio Saraiva:** social, tá? Só que aí é, só que essa person aqui, ela foi usada numa assinatura de um contrato.

  
  

### **00:06:19**

  

**Aurelio Saraiva:** Então, quando eu olho o histórico no eh daqui a 2 meses, daqui a três meses, né, quando eu bato naquela pessoa, significa, olha, eh, essa peça aqui que foi usada na assatura do contrato, eu tenho um nome social, tá? Ou no caso tem um nome XX ali assim, tá? E aí eu olho essa informação, ela não bate às vezes com a informação do contrato. Assim, por que que eu por que que eu coloquei essa informação sendo que eu tinha essa reformação na época? Só que aqui na da onde que veio aquela informação? Aquela informação veio da veio de uma sujeira na V1 que ela pode ser coerente, né, com a comididade da pessoa e e pode passar batido, mas também pode não ser coerente. Pode ser que seja o nome Gustavo, mas com o CPF do Aurélio, sabe? Eu começo ter um risco de de aqui,

**Gustavo Bertolino:** Aha.

**Aurelio Saraiva:** tá? Eh, quando eu olho para a última versão de Person V2, ou seja, me traz a última versão da Personal ali, isso não isso não vai acontecer com problema.

  
  

### **00:07:20**

  

**Aurelio Saraiva:** Isso só vai ocorrer com problema quando eu for buscar um dado eh recroativo, porque aí o dado recroativo vai est fundido. Não sei se fiqueiou confuso,

**Gustavo Bertolino:** É, é que esse caso de uso que você trouxe realmente é problemático, né? Eu tô eu tô imputando dado no, na person que não deveria estar ali. Eh, independente ali se eh se aquele contrato deveria ir sem nome ou não. Aí é um outro ponto, uma outra questão, mas eh o fato de ter um nome quando na verdade a versão correta não tem, eu posso estar mascarando um problema ali, né?

**Aurelio Saraiva:** Sim, porque assim, porque se eu se eu pesquisar, olha só que louco, né? Eh, se eu olha o que vai acontecer, tá? Eu tenho lá o meu meu person aqui, tá? Meu end point. E aí, eh, se eu faço um get aqui, tá? Vai me trazer só nome social, tá? Se eu faço um get, eh, eu nem é o perso, é o person ID restor eh,

**Gustavo Bertolino:** É o version, né?

  
  

### **00:08:43**

  

**Gustavo Bertolino:** Tipo,

**Aurelio Saraiva:** que é o version,

**Gustavo Bertolino:** é o version igual a versão

**Aurelio Saraiva:** tá? Eh,

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** versão TR, tá? Eh, ele vai me trazer o nome, tá? Xx e nome social, tá? Por quê? Esse get aqui, ele vai direto na numa collection que é direto da V2, ou seja, ele pega sempre a o dado mais fresco que que existe, tá? Esse aqui ele vale uma outra base de dados onde tem o histórico e eu tenho uma uma relação do paradi com o número da versão. Então, eh as duas aqui teoricamente deveriam trazer a mesma versão, né?

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** Eh,

**Gustavo Bertolino:** Hum.

**Aurelio Saraiva:** mas não trazem.

**Gustavo Bertolino:** E eu acho que é esse o problema, tá? Por exemplo, pets que a que os, por exemplo, o retorno de pets da person, ele retorna esse primeiro get aí, né? É como se fosse esse primeiro get, certo?

**Aurelio Saraiva:** Quando eu dou um pet, é o primeiro get. Sim, sempre.

**Gustavo Bertolino:** Boa.

  
  

### **00:09:51**

  

**Gustavo Bertolino:** É, e não necessariamente a lapamente a versão que a lap tinha ali apontando, né? Então,

**Aurelio Saraiva:** Угуm.

**Gustavo Bertolino:** muit das vezes a LAP apontava para uma versão que tinha mais dados. Aí de repente eu utilizo um pat e pego o retorno desse pat, a versão que tá retornada desse tá retornando desse patteiro. Só que eu atualizo para uma versão já incorreta, entendeu? E aí esse é o problema de se usar esses essas operações de maneira eh de maneira sem ter a clareza desses detalhes, né? Porque isso foi o bug que a gente pegou ali em propôel, né,

**Aurelio Saraiva:** Ага.

**Gustavo Bertolino:** ao passo que a gente tá vendo algo parecido em home. Eu acho que eles estão fazendo algum procedimento via PET ali, tão pegando o retorno desse pet, que é esse primeiro caso aí, esse primeiro get.

**Aurelio Saraiva:** Угу.

**Gustavo Bertolino:** Então, gente, simplesmente seguindo com essa versão e, vamos dizer assim,

**Aurelio Saraiva:** É

**Gustavo Bertolino:** a proposta parou de olhar a a person que eles olhavam antes, né?

**Aurelio Saraiva:** isso.

**Gustavo Bertolino:** E aí isso gera uma é gera uma um apagamento, uma perda de dados ali para aquela proposta que tá seguindo ali na esteira da BU, né?

  
  

### **00:10:59**

  

**Aurelio Saraiva:** Sim. Eh, o o ponto que assim é eh eh é que a gente tá usando ali a a V1, tá? A última versão da V1 nunca deveria ser confiável, tá?

**Gustavo Bertolino:** Exato.

**Aurelio Saraiva:** E aí é, por exemplo, se você não quer perder os dados, né, o que que você deveria tá tá fazendo, tá? Vamos supor, a LAP tá na tá na V10, tá? Láp tá na V10. Antes de eu fazer um pet, tá? Eu tenho que pegar os dados da V10, fazer um get, ou seja, eu tenho pelo completo com lá com 20 campos preenchidos.

**Gustavo Bertolino:** Mhm.

**Aurelio Saraiva:** Edito o que eu quero e aí eu mando agora o pelo inteiro novamente para para V1. Aí ele vai me gerar uma V1 sem perda de dados, sabe? Agora se você fizer um PET somente do campo, eu quero editar só o nome social na última versão,

**Gustavo Bertolino:** Так.

**Aurelio Saraiva:** com toda a certeza você vai ter problema nesse cenário na V1, tá? E é isso. E assim, e é por isso que a gente foi para V2,

  
  

### **00:11:57**

  

**Gustavo Bertolino:** Угу.

**Aurelio Saraiva:** porque todos os produtos estavam usando dessa forma, né? E aí eles começaram a trabalhar com esse pet, né? Com pelad completo, né? Porque na verdade o que que o pessoal fazia era a Sync, né? Eu tinha uma cópia dos dados lá em home, uma cópia dos dados lá em alto, né? Sempre na base de dados do core ali, né? E toda vez que eh eu tinha que sincronizar os dados, eh, eu não editava o nome da pessoa, né? Eu pegava todo o meu conjunto de dados que eu tenho na minha base do cor, montava o pelú inteiro e mandava tudo de uma vez só,

**Gustavo Bertolino:** mesmo que você não fosse atualizar os outros campos, né?

**Aurelio Saraiva:** mesmo se não fosse atualizar o tamp.

**Gustavo Bertolino:** Sopra

**Aurelio Saraiva:** Ou seja, eu pego tudo e mando novamente. Pego tudo novamente. Tanto é que é eh existe o o put assim, pega o registro e faz o post direto, né? Ou a galera usa muito o create pedit, né? E na verdade é o pad inteiro e sobrescreve o pelo inteiro lá, né?

  
  

### **00:12:50**

  

**Aurelio Saraiva:** E aí que tá aí ele gera uma versão, né? Aí essa versão eu salvo dentro de dentro do do cor, sei lá, qualquer coisa do gênero ali, tá? Então eh esse é o problema da V1, tá? Por isso que a a ideia de que eu tive conversando com o Edu, né, cara, vamos usar a V2 de ponta a ponta aqui, porque isso não, isso não, esse esse problema não existe na V2. Tá? Por quê? Eh, eu não consigo fazer um put de dos dados de persa, né? Eu não consigo mandar uma lista de endereço, eu não consigo mandar uma lista de contato. Se eu quero editar um contato, eu edito contato via subrecurso. Se eu quero criar um contato, eu cria contato via subrecurso. Eu não cria via PET, né? Que hoje é uma, ele tem que ele tem que fazer uma magia para tentar fazer o merge da dos dados ali, né? E aí acontece,

**Gustavo Bertolino:** He.

**Aurelio Saraiva:** tem informação profissional,

**Gustavo Bertolino:** Aham.

**Aurelio Saraiva:** mesma coisa.

  
  

### **00:13:51**

  

**Aurelio Saraiva:** Informação profissional também é um sub recurso na V2. Não, não dá mais para eu editar via PET. O que que o PET edita? Nome, sobrenome, data de nascimento, nacionalidade, só mais nada,

**Gustavo Bertolino:** Aham.

**Aurelio Saraiva:** né?

**Gustavo Bertolino:** É,

**Aurelio Saraiva:** Todo o resto tá em sobre recurso.

**Gustavo Bertolino:** você você você delimita a porta de entrada para atualizações, né? Porque o problema do PET é justamente ele atualizar e apagar dados eh que não concernem aquele dado que você tá atualizando, né? Ou seja,

**Aurelio Saraiva:** Isso.

**Gustavo Bertolino:** você vai atualizar nome e aí ele ele ele apaga também o endereço, por exemplo. Esse é o problema do pet,

**Aurelio Saraiva:** Isso é o que a gente chama de a gente chama ali de eh que a

**Gustavo Bertolino:** né?

**Aurelio Saraiva:** V2 ela permite eh atualizações atômicas, né? e não eh atualizações de sobreescrita completa, né, que nem a V1. Se eu quero editar dados da pessoal da pessoa, eu faço um pet. Se eu quero manipular endereço, eu vou no subcurso de endereço.

  
  

### **00:14:44**

  

**Aurelio Saraiva:** Se eu quero manipular contato, eu vou no subcurso de contato,

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** né? Eh, tu se eu quero deletar um contato, eu uso um sub recurso de deletar contato, especificamente aquele contato. Não fala assim, ó. Limpa a lista, manda uma lista inteira agora com registro que eu não quero, sabe?

**Gustavo Bertolino:** Hum. Sim. Não. Beleza. Eh, eu entendi que ali os perrs não vão pra frente, então só o fix de proposal mesmo, porque o proposal faz justamente a a volta pra implementação que tava antes, tá?

**Aurelio Saraiva:** Mhm.

**Gustavo Bertolino:** Lá em Long Proposal. Tipo, a gente vai passar a usar a implementação do tool kit, que é o o que é usado pelos outros fluxos ali da no pega essa foto

**Aurelio Saraiva:** Isso que o tokit,

**Gustavo Bertolino:** completa,

**Aurelio Saraiva:** isso que o tokit é,

**Gustavo Bertolino:** faz o put.

**Aurelio Saraiva:** eu passo a versão, né? Eu passo uma versão qualquer de referência.

**Gustavo Bertolino:** Isso.

**Aurelio Saraiva:** Olha, eh, não importa, vamos supor que a person V1, né, ela tá na na versão 20, tá?

  
  

### **00:15:39**

  

**Aurelio Saraiva:** Mas Long application tá na versão 10, né? Quando eu faço update via tokit, né, eu faço update com base na versão 10, não na versão 20.

**Gustavo Bertolino:** Isso.

**Aurelio Saraiva:** Aí eu gero a versão 21,

**Gustavo Bertolino:** Да.

**Aurelio Saraiva:** né, só que com os dados corretos, com base na V10, mais atualização, atualizo a LAP agora com a versão 21, ou seja, a LAP, né, ela não deu um salto incremental ali, ah, agora tá na V10, V1, V2, V3, né? Não, ele simplesmente, ele tava na V10, simplesmente pulou para 21, né?

**Gustavo Bertolino:** Exato. Aí o o que me chamou atenção foi o o dev. Eu não sei de qual contexto elé. ele reportou um problema sobre exatamente sobre isso de eu acho que eles estão usando justamente eh o caminho errado, né, que é não sem versão,

**Aurelio Saraiva:** sem versão. Sim.

**Gustavo Bertolino:** sem apontar para uma versão.

**Aurelio Saraiva:** Aí também cartão, cartão de benefício também. Eh, tem vári vários produtos aí. a esteira de autocket antiga também, eh, auto finim também tem mais falhas ali ainda usando também.

  
  

### **00:16:45**

  

**Aurelio Saraiva:** E assim, volto meio eh várias vezes quando a gente começou a fazer esses updates na V2 aí, tá? e sincronização com Alf Trust, né? Começou a gerar bastante problema e o pessoal sempre abriu umas trades sobre esse assunto. Cara, eu tenho uma ten dezena de trado.

**Gustavo Bertolino:** Aham.

**Aurelio Saraiva:** E eu e eu que eu falo para ele o seguinte,

**Gustavo Bertolino:** Tá.

**Aurelio Saraiva:** ó, cara, isso não é um problema do perso. Isso é um problema que vocês não estão fixando qual é a versão correta que vocês deveriam estar persistindo,

**Gustavo Bertolino:** E boa.

**Aurelio Saraiva:** né? E aí é meio que a galera tá se resolvendo, sabe?

**Gustavo Bertolino:** Não, boa. Então, foi o que eu respondi na última na última resposta ali. Eh, até dei um arroba no rapaz aí de home. Eu falei: "Ó, eh, vocês estão gerando uma versão sem travar a versão que vocês tinham ali como referência, né, para essa atualização? E aí vocês acabam per tendo perda de dados eh nessas nessas atualizações que não tem a versão travada ali, né?

  
  

### **00:17:40**

  

**Gustavo Bertolino:** Então

**Aurelio Saraiva:** Sim, porque assim, eles têm que fazer o update lá em person, né? Eles têm que no retorno, ele ele retorna qualquer versão. Eles têm que salvar do lado dele. Olha qual que é a versão que eles atualizaram, né?

**Gustavo Bertolino:** sim. Não, beleza. É, então tipo, é mais orientar, não tem o que fazer, certo?

**Aurelio Saraiva:** Não, né? Não, não tem o que fazer não. Ali é orientar, tá? Eh,

**Gustavo Bertolino:** Beleza.

**Aurelio Saraiva:** não é o problema causado pela gente. Quer dizer, é causado pelo problema sistêmico, né, pelo pelo uso intensivo da V2, né? Isso vai aumentando mais, né? Mas se for analisar,

**Gustavo Bertolino:** Ага.

**Aurelio Saraiva:** tá? Eh, assim, cartão de benefício, eu tô desligando a peça o V1 e transfer e mudando para V2, tá? Essa daqui a pouco não vai ter mais, tá? Vai ter V2 só. Toda parte de pós originação já tá usando V2. Consignado inteiro usa V2, tá? A nova esteira de auto usa V2, tá?

  
  

### **00:18:31**

  

**Gustavo Bertolino:** А,

**Aurelio Saraiva:** Eh, quem tá usando V1? Só o home antigo que a gente vai fazer uma modernização e vai mandar para V2 também.

**Gustavo Bertolino:** a nova esteira de auto equity, ela usa V2?

**Aurelio Saraiva:** Não, desculpa,

**Gustavo Bertolino:** Já usa V1.

**Aurelio Saraiva:** não usa não. Não usa V1, usa V1. É que Mas assim, eu falei já pro pro Felipe, para vocês aquela na reunião ali,

**Gustavo Bertolino:** Renato.

**Aurelio Saraiva:** pra gente mudar isso para V2 ali, né? Eh, e assim só ajuste simples pra gente mandar para V2, sabe?

**Gustavo Bertolino:** Uhum. É tipo, com edição de dados ali, com os meninos puxando, eu não sei se eles vão conseguir eh colocar isso na mesma iniciativa ou se vai ter que puxar uma frente

**Aurelio Saraiva:** Não, tem que ser uma uma nova porque tem que ver tem que ver o side effect,

**Gustavo Bertolino:** separada, né?

**Aurelio Saraiva:** tá? Tem que ver o side effect do tipo propostas em andamento,

**Gustavo Bertolino:** Ah,

**Aurelio Saraiva:** tá?

**Gustavo Bertolino:** entendi.

**Aurelio Saraiva:** principalmente tem que pensar o que que a gente vai fazer com a proposta de andamento e como é que a gente sincroniza o que tá na V1, na V2, né,

  
  

### **00:19:29**

  

**Gustavo Bertolino:** É.

**Aurelio Saraiva:** do que tá em andamento para para não perder dados, né?

**Gustavo Bertolino:** É porque vai ter que ter essa convivência, né? Não, não tem como virar assim.

**Aurelio Saraiva:** Não dá para virar, sabe? Dá para virar. É só uma questão da gente eh preparar eh organizar bem o jogo, né?

**Gustavo Bertolino:** Entendi. Não. Beleza. Ô, ô, Aurélio, obrigado pelo esclarecimento, cara. E foi bom ter perguntado. Acho que sempre é bom perguntar antes de fazer uma mudança estrutural assim.

**Aurelio Saraiva:** É, cara, é perso, persa é meio meio nebuloso ali. E essa questão de, cara, esse aqui é bastante confuso. É bastante, cara. Não é fácil, é confuso essa questão de versão. Eu tenho versão dentro de uma person ID, aí eu tenho versão da Person V1, Person V2, né? E como ela se sobrescrevem. Então é é confuso assim, é é por isso que a gente tô querendo lá matar ess matar esse negócio de V1 de uma vez.

**Gustavo Bertolino:** É porque a com só com a V2, tendo só a V2 ali e como como API Aí as coisas se simplificam demais, bastante, né?

  
  

### **00:20:32**

  

**Aurelio Saraiva:** Sim, simplifica bastante, né? Eh, assim, o único ponto é que eu não consigo usar a V1, a V2, né? Eh, no lead formis e na na parte B2B. é o único ponto que não consigo fazer, por isso que tem a V1 ainda. Por quê, né? Porque a pessoa vai lá, edita um dado aleatório lá no na no formulário aquisition, né? Não tem autenticação. Simplesmente eu posso pegar o teu CPF e colocar meus dados e sobrescrever a person ali. Então isso eu não posso fazer na V2,

**Gustavo Bertolino:** Ah.

**Aurelio Saraiva:** deixar deixar o dado aberto eh a ser manipulada dessa forma, né? Depois da depois de autenticado eu consigo gerenciar, ou seja, toda a parte de proposo é autenticado, toda a parte de autoect novo é autenticado em seguida, né? Então, dá pra gente confiar um pouco mais aí no nos dados, né? É,

**Gustavo Bertolino:** Ô,

**Aurelio Saraiva:** é imune,

**Gustavo Bertolino:** ô,

**Aurelio Saraiva:** não é imune, sabe? Daí pode ter problema, mas é b menos, né, que a gente teria se tivesse aberto.

  
  

### **00:21:28**

  

**Gustavo Bertolino:** entendi. É porque tem as portas de entrada específicas ali. Agora, cada subbrecurso só permite fazer os updates daquele subrecurso, né? E também tem a questão do dos dados verificados, né?

**Aurelio Saraiva:** Sim.

**Gustavo Bertolino:** E na V2 é sempre a premícia que sempre o a atualização ali é de uma fonte verificada,

**Aurelio Saraiva:** É mais ou menos,

**Gustavo Bertolino:** mas o

**Aurelio Saraiva:** tá? O P V2 não tem essa esse essa regra de inteligência não tá não tem. A gente nunca implementou essa inteligência, né? O ponto aqui é é que a V12 ela tava com duas restrições de edição de dados. Eu só podia editar o dado com token de cliente ou um token de consultor, nunca um token de sistema, né? E aí, só só que o que que a gente vai fazer agora na em autoecit, né? É liberar os token de sistemas para fazer a edição,

**Gustavo Bertolino:** St.

**Aurelio Saraiva:** tá? Eu vou liberar o serviço, eu te propôo a editar pontualmente alguns dados. Eu vou liberar o long o auto longs, né, a editar pontualmente alguns dados.

  
  

### **00:22:31**

  

**Aurelio Saraiva:** Não vou permitir fazer tudo. Vou dizer, olha, ele pode editar o que tá dentro do do planejado, que é essa esse conjunto de informação, né? Por quê, né? Porque se a gente abre aí, né, o que que a o pessoal faz? Pega o token de cliente, vai lá no N8 ou N da vida, pega uma planilha dos cheats aleatório e começa a fazer update master person e editar os dados.

**Gustavo Bertolino:** É, aí acaba tira a premissa de serem eh serem eh

**Aurelio Saraiva:** Aí vira suja. É, vira a sujeira.

**Gustavo Bertolino:** fontes verificadas aí eh confiáveis, né?

**Aurelio Saraiva:** Sim.

**Gustavo Bertolino:** Ô, Orel, eh deixa eu aproveitar, tem um fluxo de de ALF que notifica eh via evento Personaliza para atualização de contato ali, né?

**Aurelio Saraiva:** Sim, para atualização do assim tem dois claim de contato, né? Dois tipos de contato que são específicos de account, né? E a gente sincroniza e mantém ali para ser utilizado, ou seja, como verificado e tudo mais,

**Gustavo Bertolino:** Ага.

**Aurelio Saraiva:** né? E também a gente usa isso para salvar qual que é o o ID da conta da pessoa dentro de perso.

  
  

### **00:23:42**

  

**Gustavo Bertolino:** Ah.

**Aurelio Saraiva:** Então tem o ID da conta da pessoa. Então, teoricamente, se eu pegar o token do cliente, eu consultar o end point eh get current user, eu retorno a perto da pessoa só com token, sem precisar do do do personal ID ou CPF da pessoa.

**Gustavo Bertolino:** E esse fluxo de alt account, né?

**Aurelio Saraiva:** Isso. Ele não modifica contato do tipo endereço, do tipo pessoal, trabalho, coisas assim.

**Gustavo Bertolino:** Tá? Porque aí tem um outro fluxo aí, o widget de OTP mesmo na nova esteira, ele tga também a atualização lá de de contato em person, só que é do contato do tipo personal, né? Personal,

**Aurelio Saraiva:** Isso,

**Gustavo Bertolino:** pessoal.

**Aurelio Saraiva:** isso,

**Gustavo Bertolino:** Não entendi.

**Aurelio Saraiva:** ele, isso. Ele usa a mesma informação do Alf, né? E aí atualiza os dados de person.

**Gustavo Bertolino:** Ah, tá, entendi. Não, era só para entender como que esse fluxo ocorre ali, porque eu tava, como eu tava com esse eh investigando esse problema, eu tinha que entender ali como que era esse fluxo de autenticação.

  
  

### **00:24:50**

  

**Aurelio Saraiva:** É, essa parte do do ALF ali, a gente só tá replicando a informação do ALF para dentro de Person, né? Eh,

**Gustavo Bertolino:** Aham.

**Aurelio Saraiva:** muito para simplificar quem tá consumindo informações de contato,

**Gustavo Bertolino:** M.

**Aurelio Saraiva:** porque senão é eh porque assim, todo mundo consome PON já, então é muito mais fácil eh me dar os dados de contato dessa pessoa, né? E quais são os tipos de contato que eu tenho. E aí eu consigo fazer ranqueamento ali, olha, se eu tentei no dado pessoal falhou, né? Eu posso tentar nos dados do da conta da pessoa, né? Eu posso fazer escalation ali, né, de de ordem. Agora, se eu não tivesse dado em person, o que que acontece com quem tá consumindo dados de contato, né? Eu bato em personal, OK, eu não consegui contato. Agora eu tenho que ter que bater lá em off também para descobrir os dados de contato também, né? Ou seja, a gente só centralizou ele para no ponto.

**Gustavo Bertolino:** Ah, tá. para evitar duas chamadas.

  
  

### **00:25:41**

  

**Gustavo Bertolino:** Vocês centralizaram tudo em Person,

**Aurelio Saraiva:** Eh,

**Gustavo Bertolino:** né?

**Aurelio Saraiva:** não só do chamado, mas no final do dia eu não preciso acessar o, né? No final do dia, eu preciso saber informações de contato para para aquela pessoa.

**Gustavo Bertolino:** Hum.

**Aurelio Saraiva:** E às vezes eu quero informação mais atualizada. E a informação mais atualizada geralmente é o é eh os dados de de account.

**Gustavo Bertolino:** Entendi. Então, por exemplo, toda vez que ele faz um login por algum e-mail, esse fluxo de off, ele sensibiliza a personar os o contato do tipo account.

**Aurelio Saraiva:** Não, não, não é sempre que faz login, tá? é quando eu adiciono um contato novo, né, e quando eu faço a verificação desse contato com o OTP,

**Gustavo Bertolino:** Ah, tá.

**Aurelio Saraiva:** né? Eh, mas assim, não é a cada login a gente a gente não recebe essa informação, não, tá?

**Gustavo Bertolino:** Tá, entendi.

**Aurelio Saraiva:** É só quando eu altero o estado de de alguma de alguma clan lá dentro do do Alf,

**Gustavo Bertolino:** Mas como que isso ocorre? Eh, quando o cliente altera o e-mail dele por eh,

**Aurelio Saraiva:** quando eu altera o e-mail dele. Sim.

**Gustavo Bertolino:** tá, tá, entendi. E e ele tem alguma porta de entrada para essa alteração? É, é pelo ladit ali que ele que ele altera.

**Aurelio Saraiva:** Eh, ele pode fazer isso via mobile, tá? Dado de contato, ele os editar os dados, recuperação de conta também, né? E aí tem o fluxo do nosso lado, de autoet quanto de consignado, né? Permite fazer a edição.

**Gustavo Bertolino:** Entendi, entendi. Então, nessa edição, triga lá o Alf, o Alf vai sensibilizar a person para atualizar o contato account.

**Aurelio Saraiva:** É isso aí.

**Gustavo Bertolino:** Beleza? Bom, cara, acho que era isso. E então vou fechar os PRs lá, não vou seguir adiante, só do proposo que vai voltar paraa implementação lá do kit,

**Aurelio Saraiva:** Uhum.

**Gustavo Bertolino:** tá?

**Aurelio Saraiva:** Fechou, então.

**Gustavo Bertolino:** E é isso.

**Aurelio Saraiva:** Fechou. Valeu aí.

**Gustavo Bertolino:** Valeu. Tchau.

  
  

### **A transcrição foi encerrada após 00:27:36**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
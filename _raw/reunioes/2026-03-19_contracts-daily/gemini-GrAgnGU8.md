# ð Observações  

 19 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMTlUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.wml4arvli8i) 

  

### Resumo

A transição de responsabilidade para o time Catelhó foi decidida para lidar com erros de política de contrato, enquanto se revisavam *bugs* de concorrência e *pull requests* pendentes para produção.  
  
**Tratamento de Cards de Contrato**  
Muitos *cards* de contrato não processados devido a um erro de política não puderam ser reprocessados e foram cancelados. Foi decidido que esses casos serão transferidos para a equipe Catelhó o mais rápido possível.  
  
**Plano de Transição de Conhecimento**  
Para a transição de responsabilidade, um documento de *runbook* detalhando a análise de casos será criado para treinamento do time Catelhó. Uma agenda foi planejada para o início da próxima semana para repassar o conhecimento a Gabriel e Samuel.  
  
**Atualização de Bugs e Revisão de Código**  
O *bug* de concorrência na origem de contratos está sendo resolvido com uma fila FIFO, e o código será corrigido em produção em breve. Um conflito de *rebase* foi resolvido, e a correção será aprovada para a *main*.

### Detalhes

  - **Discussão sobre Cards de Contrato e Erro de Política**: Natan Rodrigues De Oliveira informou que muitos cards surgiram solicitando o envio de contratos porque os clientes não os receberam. A maioria desses cards se deve a contratos que não foram processados devido a um erro na política de contrato, que não conseguiu obter as informações do empregador. Para a maioria desses erros, Natan Rodrigues De Oliveira não conseguiu reprocessar os casos, pois eles possuem um ID específico de decisão que impede o reprocessamento, levando-o a fechar os cards como cancelados ([00:05:59](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.kfo02jc10mbl)).
  - **Tratamento de Cards de Contrato e Transição para Catelhó**: Natan Rodrigues De Oliveira e Erika Miwa Takahama discutiram que os casos de erro de contrato deveriam idealmente ir para a equipe Catelhó, mas a transição de responsabilidade ainda não foi finalizada ([00:05:59](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.kfo02jc10mbl)). Natan Rodrigues De Oliveira mencionou que pediu à equipe para cancelar os pedidos e solicitou que os clientes refizessem a esteira, pois esses erros são "clássicos" e não há como simplesmente reprocessar, embora tenha havido um caso que pôde ser reprocessado. Henrique Luiz Sousa e Natan Rodrigues De Oliveira concordaram que esses casos deveriam ser transferidos para o time Catelhó o mais rápido possível ([00:08:54](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.hqmketfpo3g4)).
  - **Plano de Transição de Conhecimento para Catelhó**: Em preparação para a transferência de responsabilidade para o time Catelhó, Henrique Luiz Sousa solicitou que Natan Rodrigues De Oliveira criasse um documento ou \*runbook\* detalhando as análises e o tratamento desses casos. Eles planejaram uma agenda para o início da próxima semana para repassar o conhecimento ao Gabriel e Samuel da equipe Catelhó, fornecendo uma visão geral da aplicação e do problema. Natan Rodrigues De Oliveira se comprometeu a criar um \*card\* para a preparação dessa documentação e apresentação ([00:09:54](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.kujqoiwo3lze)).
  - **Atualização do Bug de Concorrência na Origem de Contratos**: Natan Rodrigues De Oliveira relatou que está testando com Dan um bug relacionado a problemas na origem dos contratos, que estava causando o processamento da mensagem SQS mais de uma vez ao mesmo tempo ([00:06:58](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.ij4uvhfimcg)). A solução definitiva foi criar uma fila \*FIFO\* (First-In, First-Out) para garantir a entrega de "exatamente uma vez" e evitar o problema de concorrência. Natan Rodrigues De Oliveira está realizando testes na \*staging\* e em breve subirá a correção para a produção ([00:07:49](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.tgyah0c4wrb4)).
  - **\*\*Revisão de Código (\*Code Review\*) e Próximos Passos\*\***: Maicon Barbosa Fiuza informou que validou o \*pull request\* (\*PR\*) que estava testando com Dan e confirmou que o fluxo antigo não foi quebrado, e planeja subir essa correção para produção em breve ([00:07:49](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.tgyah0c4wrb4)). Além disso, ele mencionou que o \*pull request\* de \*Docx\* já recebeu aprovação e será subido logo em seguida. Natan Rodrigues De Oliveira observou que um \*card\* de \*iframe\* seria sinalizado para avaliação na próxima semana ([00:07:49](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.tgyah0c4wrb4)).
  - **\*\*Discussão sobre \*To-dos\* e Card de Benefícios\*\***: Natan Rodrigues De Oliveira mencionou um card de benefícios que estava parado no BSP e foi esquecido após a mudança de equipe ([00:10:55](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.gfog26z6z2vs)). Ele está aguardando a resposta da PM de consignado, Malu, para saber se ainda faz sentido dedicar tempo a ele. Natan Rodrigues De Oliveira também complementou a descrição de dois \*cards\* abertos por Henrique Luiz Sousa com os objetivos a serem alcançados ([00:11:52](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.mgke1ernap6p)).
  - **\*\*Resolução de Conflito de Rebase em \*Create Control Service\*\*\***: Maicon Barbosa Fiuza enfrentou problemas de conflito ao tentar um \*rebase\* no \*create control service\* ([00:12:48](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.lkwgrs8jwyu0)). Natan Rodrigues De Oliveira sugeriu que o problema poderia estar relacionado ao \*rebase\* reescrever os \*commits\*, e aconselhou que Maicon Barbosa Fiuza tentasse um \*merge\* em vez disso ([00:13:47](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.kx8y1sc07idp)). Após o \*merge\*, Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza confirmaram a resolução do conflito, e Maicon Barbosa Fiuza solicitou a aprovação do Igor para levar o código para a \*main\* ([00:14:43](https://docs.google.com/document/d/1HfvIHIW-2ks63DUXS3VHJu8d6OT5dDCy3qiGrAgnGU8/edit?ouid=108913238464406425154#heading=h.6g0f6zvyg0j1)).

### Próximas etapas sugeridas

  - Maicon Barbosa Fiuza vai subir os dois primeiros itens em code review e depois a doc na sequência para produção.
  - Natan Rodrigues De Oliveira vai criar um card para documentar a preparação da apresentação e o levantamento das possíveis causas raízes para o time de Catelhó.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hsI8CqglPtUCn9Q9xSZMDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 19 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** E aí,  
**Maicon Barbosa Fiuza:** E aí, mano?  
**Erika Miwa Takahama:** Bom dia,  
**Maicon Barbosa Fiuza:** Bom dia,  
**Natan Rodrigues De Oliveira:** 500 minutos. Ah.  
**Erika Miwa Takahama:** Vocês sabem do Henrique? Será que ele participa?  
**Maicon Barbosa Fiuza:** Putz\!  
**Erika Miwa Takahama:** Será que vale a gente fazer ou pular esse?  
**Natan Rodrigues De Oliveira:** podemos fazer ele eh eu acho que essa reunião tá com as notas aí do Giminai.  
**Erika Miwa Takahama:** Ah, boa, boa,  
**Natan Rodrigues De Oliveira:** Vou compartilhar aqui rapidão.  
**Erika Miwa Takahama:** boa.  
**Natan Rodrigues De Oliveira:** Desculpa, gente.  
**Maicon Barbosa Fiuza:** Beleza.  
**Natan Rodrigues De Oliveira:** Tava focado em outra  
**Erika Miwa Takahama:** Ah, tranquilo.  
**Natan Rodrigues De Oliveira:** coisa.  
**Erika Miwa Takahama:** Também tava aqui. Outra coisa  
**Maicon Barbosa Fiuza:** Aproveitando  
**Natan Rodrigues De Oliveira:** Vai lá.  
**Maicon Barbosa Fiuza:** também.  
**Natan Rodrigues De Oliveira:** Eh, beleza. Que que aconteceu? Vamos aqui. Eu vou eu vou falar da coluna Dani aqui, tá? porque apareceram muitos cards aqui pra gente,  
**Maicon Barbosa Fiuza:** Mhm.  
   
 

### 00:05:59

   
**Natan Rodrigues De Oliveira:** eh, pedindo para enviar contrato, porque o cliente não tinha recebido esses contratos, mas eu vi que a grande maioria aqui, na verdade, o contrato não foi processado devido a erro na política de contrato. A gente bate na política de contrato para pegar informações do empregador e aí sem informações do empregador a gente a gente não consegue ir pra frente. Então, esses contratos nem foram solicitados assinatura. Aí para esses erros aqui, geralmente a gente tem um ID específico lá de de decision, né, onde a gente parte nessa política de contrato. E aí para o mesmo ID eles não conseguem tipo reprocessar. Então esse caso aqui em específico não é reprocessável, tá? Por isso que eu só fechei aqui. Eh, depois eu posso ver ali com o Henrique se Pera  
**Maicon Barbosa Fiuza:** Угу.  
**Natan Rodrigues De Oliveira:** aí. É, não. Ah, abriu.  
**Erika Miwa Takahama:** Esse esses casos eh não deveria estar com catlo  
**Natan Rodrigues De Oliveira:** Manda aí, Erica. Eh, deveria,  
**Erika Miwa Takahama:** com comp Ah,  
**Natan Rodrigues De Oliveira:** só que a gente ainda não fez o repasse,  
**Erika Miwa Takahama:** tá beleza.  
   
 

### 00:06:58

   
**Natan Rodrigues De Oliveira:** por isso que por enquanto a gente tá puxando, tá? Eh, aí eu só vou ver com o Henrique se eu coloco cancelado ou não, tal, mas eu coloquei cancelado porque não tem não tem atuação, tá?  
**Maicon Barbosa Fiuza:** Just.  
**Natan Rodrigues De Oliveira:** Depois eu eu vejo ali com ele. Vamos começar de fato, então, validation. Eh, vamos pular o da Renata aqui, tá? Ainda tá aberto o BR, mas a gente vê, a gente vê quando ela voltar.  
**Maicon Barbosa Fiuza:** Acho que vale depois a gente fregar esse cara aí,  
**Natan Rodrigues De Oliveira:** Indo aqui.  
**Maicon Barbosa Fiuza:** só para não ficar.  
**Natan Rodrigues De Oliveira:** Boa. Faz sentido, sim,  
**Henrique Luiz Sousa:** E aí, pessoal,  
**Maicon Barbosa Fiuza:** E aí, Henrique? Bom dia,  
**Natan Rodrigues De Oliveira:** Henrique,  
**Henrique Luiz Sousa:** bom dia. Quase bom almoço.  
**Natan Rodrigues De Oliveira:** eu gosto de de dele assim, perto do almoço. Eh, esse daqui, problemas em origem a contratos, é o bug que tá aberto. Eu tô testando ali com Dan, tá?  
**Henrique Luiz Sousa:** Hum.  
   
 

### 00:07:49

   
**Natan Rodrigues De Oliveira:** Ontem a gente fez uma uma subida paraa produção porque eu achava que dava para consertar ali, mas a gente viu depois que, na verdade, eh, a gente tava processando mais de uma vez ao mesmo tempo, a mensagem do SQS. Aí a gente tá usando o SKS padrão ali do repositório, que é um standard. E aí ele entrega, né? Ele entrega pelo menos uma vez, então ele pode entregar mais vezes. Eh, então o fix definitivo foi criar uma fila FIFO para garantir a entrega exatamente uma vez pra gente não ter esse problema de concorrência. E aí eu tô fazendo uns testes com DAN ali em stage e já já eu subo em produção. Beleza? Em code review, a gente tem uns três aqui. Acho que os três você pode falar, né, ô Michael?  
**Maicon Barbosa Fiuza:** Boa, boa. Esse cara aí eu tava testando com Dan também para ver se não quebrava o fluxo antigo. Aí terminou de valer da agua de banhar, não quebra. E acabando a dele aqui já vou subir já a produção.  
**Natan Rodrigues De Oliveira:** Esses dois aqui,  
   
 

### 00:08:54

   
**Maicon Barbosa Fiuza:** Isso aí. A Docx também já tá com approve.  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** Aí vou aproveitar, vou subir os dois primeiros ali e depois já subo a doc na sequência.  
**Natan Rodrigues De Oliveira:** Fechou? Então esse daqui já tá engatilhado, né?  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** Isso.  
**Natan Rodrigues De Oliveira:** Esse daqui do iframe eu vou colocar fle também, como o Mon comentou. E aí semana que vem a gente avalia. Eh, beleza, gente. Só para repassar, o Henrique, eu acho que é um ponto importante, chegaram vários cards aqui sobre cliente, não recebeu e-mail de assinatura, tudo mais, iria para Catossa, que por enquanto a gente tá pegando, né, conforme a gente alinhou. Eh,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** mas esses contrat a eh todos os contratos aqui, na verdade, eles tiveram erro na busca da política de contrato. E aí política de contrato para consignado tem as informações do empregador,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** né? E aí com isso a gente não consegue ir pra frente porque é basicamente a a garantia, né?  
   
 

### 00:09:54

   
**Henrique Luiz Sousa:** Mhm.  
**Natan Rodrigues De Oliveira:** E aí como a gente não conseguiu pegar e tem um ID fixo ali de decision, a gente não consegue simplesmente reprocessar. Esses erros aqui são clássicos, né? Eh,  
**Henrique Luiz Sousa:** Tá,  
**Natan Rodrigues De Oliveira:** e aí eu só pedi mesmo pro pessoal cancelar e pedir pro cliente refazer a esteira. Não tem jeito.  
**Henrique Luiz Sousa:** tá  
**Natan Rodrigues De Oliveira:** Só teve um aqui que deu para reprocessar e aí a gente,  
**Henrique Luiz Sousa:** bom.  
**Natan Rodrigues De Oliveira:** eu já consegui reprocessar,  
**Henrique Luiz Sousa:** Tá bom. Eh,  
**Natan Rodrigues De Oliveira:** tá?  
**Henrique Luiz Sousa:** esses casos de eh de SGM, eles já seriam poderiam ser considerados existentes, né? eles não foram implementados agora por conta da refator da separação de contracts que a gente fez, né?  
**Natan Rodrigues De Oliveira:** Não, não foi feito. Inclusive,  
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** é um ponto que eu até queria ver contigo se a gente já pode jogar para Cató.  
**Henrique Luiz Sousa:** Eh, e era exatamente aí que eu queria chegar. Eh,  
**Natan Rodrigues De Oliveira:** Ab.  
**Henrique Luiz Sousa:** sim, vamos eh só eu só iria pedir para fazer um documento, um runbook de das análises que a gente tem que fazer e como que a gente trata.  
   
 

### 00:10:55

   
**Henrique Luiz Sousa:** E vamos puxar já entre amanhã já é sexta, né, na na no começo da próxima semana, uma agenda de passagem de conhecimento pro pro Gabriel e Samuel lá, pro time de Catelhó. Aí a gente dá um overview da aplicação, dá um overview do problema e eles começam a atender. E aí eu já tiro do nosso board e volto pro pro board deles.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** E aí,  
**Natan Rodrigues De Oliveira:** E aí a gente Ah,  
**Henrique Luiz Sousa:** inclusive, né, eh,  
**Natan Rodrigues De Oliveira:** não pode  
**Henrique Luiz Sousa:** e aí nesse overview faz sentido até a gente já trazer ideias ali se a  
**Natan Rodrigues De Oliveira:** falar.  
**Henrique Luiz Sousa:** gente tem caminhos para não permitir que aconteçam mais esses chamados, tá? que aí já levar como sugestão,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Henrique Luiz Sousa:** porque um dos objetivos dos times de catelhor é resolver na causa raiz.  
**Natan Rodrigues De Oliveira:** Perfeito, perfeito. Fechou.  
**Henrique Luiz Sousa:** Beleza?  
**Natan Rodrigues De Oliveira:** Eh, eu vou criar um card para isso, tá, Henrique?  
**Henrique Luiz Sousa:** Para documentar. Boa.  
**Natan Rodrigues De Oliveira:** Só para eh porque também tem que tem que preparar essa essa apresentação e também já  
   
 

### 00:11:52

   
**Henrique Luiz Sousa:** É.  
**Natan Rodrigues De Oliveira:** levantar o as ca as possíveis causas  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** raízes.  
**Henrique Luiz Sousa:** É, não precisa, não precisa gastar muito tempo levantando as causas raízes,  
**Natan Rodrigues De Oliveira:** Não, não, não.  
**Henrique Luiz Sousa:** tá? É, é mais dar uma dar um overview para eles.  
**Natan Rodrigues De Oliveira:** O foco é outra coisa.  
**Henrique Luiz Sousa:** Eles vão analisar a causa raiz depois também.  
**Natan Rodrigues De Oliveira:** Sim. Não, de boa, não vou gastar tanto tempo com isso, não.  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** É só para deixar registrado aqui mesmo para não perder.  
**Henrique Luiz Sousa:** Perfeito.  
**Natan Rodrigues De Oliveira:** Eh,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** não é um épico, é uma tesqu  
**Maicon Barbosa Fiuza:** Так.  
**Natan Rodrigues De Oliveira:** ali.  
**Henrique Luiz Sousa:** Fou isso.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Não,  
**Natan Rodrigues De Oliveira:** Aí, só para falar dos toos, eh,  
**Henrique Luiz Sousa:** não.  
**Natan Rodrigues De Oliveira:** tem esse cara aqui que é um me ajuda até que também de benefícios, foi aberto há muito tempo, ele ficou meio parado lá em BSP. E aí, com essa mudança do time, a gente esqueceu de trazer para cá também.  
   
 

### 00:12:48

   
**Natan Rodrigues De Oliveira:** Mas eu perguntei paraa Malu, ela que abriu, é a PM de consignado. Eu perguntei paraa Malu se ainda faz sentido a gente continuar, a gente, né,  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** se se debruçar em cima desse card, eu tô esperando a resposta dela, então eu não vou tocar nele por enquanto, tá? Esse esses dois aqui você abriu,  
**Henrique Luiz Sousa:** Beleza.  
**Natan Rodrigues De Oliveira:** Henrique? Aí eu só complementei o a descrição aqui para colocar o objetivos a serem alcançados,  
**Henrique Luiz Sousa:** Ah, perfeito.  
**Natan Rodrigues De Oliveira:** tá?  
**Henrique Luiz Sousa:** Uhum.  
**Natan Rodrigues De Oliveira:** Nos dois.  
**Henrique Luiz Sousa:** Beleza.  
**Natan Rodrigues De Oliveira:** Isso aqui é o que agora.  
**Henrique Luiz Sousa:** Uhum. Fechado.  
**Natan Rodrigues De Oliveira:** Fechou, minha gente. É isso.  
**Henrique Luiz Sousa:** É isso aí.  
**Natan Rodrigues De Oliveira:** Beleza. Bom almoço para vocês, viu? Tchau. Valeu.  
**Maicon Barbosa Fiuza:** Deixa eu mandar aqui, meu bom.  
**Natan Rodrigues De Oliveira:** Tá vendo como as coisas são? Mar, tu falando de de slack, slack, slack.  
   
 

### 00:13:47

   
**Natan Rodrigues De Oliveira:** Aí a primeira o primeiro share lá, você fala: "Ah, bora pro meet". Tá vendo como as coisas são?  
**Maicon Barbosa Fiuza:** Não é tão legal quanto eu lembrava.  
**Natan Rodrigues De Oliveira:** Então, o que que tá, quais são os arquivos, mano? Que que tá  
**Maicon Barbosa Fiuza:** Velho, o que tá me pegando assim, me deixando meio maluquinho assim,  
**Natan Rodrigues De Oliveira:** acontecendo?  
**Maicon Barbosa Fiuza:** é que, p\*\*\*\*, esse cont service aqui, ele tá pegando um bagulho no rebase de um código tipo que não qu certeza que ele não está na p\*\*\*\* da nossa brinch aqui. Cadê service? E nem na M, porque na M eui. Ai, cadê? É o create control service,  
**Natan Rodrigues De Oliveira:** Tá,  
**Maicon Barbosa Fiuza:** deixa eu dar o rebase man  
**Natan Rodrigues De Oliveira:** eu acho que eu sei. Não, não, não, não. Calma aí, calma. Eh,  
**Maicon Barbosa Fiuza:** aqui.  
**Natan Rodrigues De Oliveira:** é porque esse pode ser o problema, entendeu? Eh, porque o que acontece, essa nova branch, eu peguei, eu peguei comits da tua e a tua tinha alterações,  
   
 

### 00:14:43

   
**Maicon Barbosa Fiuza:** Ah, não.  
**Natan Rodrigues De Oliveira:** só que quando a gente faz o rebase,  
**Maicon Barbosa Fiuza:** Sim.  
**Natan Rodrigues De Oliveira:** a gente faz a escrita de todos os commits que passaram, entendeu? Então, nesse caso, eu sugiro você fazer o merge. Tenta, tenta aí fazer o merge aí em vez do rebase,  
**Maicon Barbosa Fiuza:** P.  
**Natan Rodrigues De Oliveira:** ele foi direto, né?  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Maicon Barbosa Fiuza:** Será que eu já posso mandar lá  
**Natan Rodrigues De Oliveira:** É, vê, vê aí pra gente para ver se foi, porque ele tá tava falando de conflitos ali e tal.  
**Maicon Barbosa Fiuza:** para  
**Natan Rodrigues De Oliveira:** Eu não sei se se vai continuar, né? Mas vê aí, faz o push. Aí a gente analisa lá no PR.  
**Maicon Barbosa Fiuza:** que vou meter assim, p\*\*\*\*, pedi ajudo pro maluco, deu um segundo.  
**Natan Rodrigues De Oliveira:** Não acontece, pô. Acontece. É, resolvido. Beleza. Beleza.  
**Maicon Barbosa Fiuza:** pediu aprova então.  
**Natan Rodrigues De Oliveira:** Ei, putz, você subiu agora, né? Nós dois somos autores.  
**Maicon Barbosa Fiuza:** Eh, ah, p\*\*\*\*,  
**Natan Rodrigues De Oliveira:** Hum.  
**Maicon Barbosa Fiuza:** nenhum de nós pode. Ai, que bosta.  
**Natan Rodrigues De Oliveira:** Não. Beleza. Sabe quem vai dar o approf pra gente? Igor,  
**Maicon Barbosa Fiuza:** Esse cabra aqui mesmo. Deixa eu  
**Natan Rodrigues De Oliveira:** mestre Igor, porque aí você fala: "Bichão, precisamos levar paraa mente o código que tu tá querendo mergiar, tudo mais,  
**Maicon Barbosa Fiuza:** já.  
**Natan Rodrigues De Oliveira:** então acelera aí para nós." Beleza, mano. Eh, que aconteceu aqui?  
**Maicon Barbosa Fiuza:** Tem que usar o emoji aqui apelão, que é o ursinho pidão, senão não dá certo. É isto, mano.  
   
 

### A transcrição foi encerrada após 00:17:10

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 abr. 23, 2026

## \[Contracts\] Daily

convidado [Core Components Contracts](mailto:core-components-contracts@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MjNUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?usp=drive_web&tab=t.byv4h7p5fjtd) 

  
  

### Resumo

A discussão técnica focou na reformulação de testes integrados e ajustes de API, com a equipe alinhando a solução para o cancelamento de documentos de contrato em vários sistemas.  
  
**Reformulação de Testes e Ajustes**  
Natan Rodrigues De Oliveira reformulou testes integrados para validar a velocidade na esteira, enquanto Maicon Barbosa Fiuza revisou um novo teste para uma nova esteira. Houve um ajuste na API em revisão relacionado à jornada e a satisfação com a solução da RFC para descontinuar funcionalidades e criar um novo endpoint.  
  
**Solução para Cancelamento de Contratos**  
Um problema foi identificado nos testes de auto equity onde o cancelamento de contrato não acionava o cancelamento de documentos no sistema. A decisão foi tomada de ajustar o fluxo para garantir que o cancelamento de documentos seja sempre acionado no step de cancelamento, padronizando a chamada via API.  
  
**Implementação do SGM e Migração V3**  
A implementação do SGM estava em code review, incluindo uma funcionalidade complexa de criptografia e assinatura imediata de outro colega. A integração utiliza elementos da V3 para assinatura, mas ainda cria pacotes e envelopes na V1, sendo uma adaptação para o ambiente atual.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Rodar Testes: Executar testes integrados na esteira de CI/CD. Validar o tempo de execução dos testes.
  - \[Maicon Barbosa Fiuza\] Ajustar Cancelamento: Ajustar fluxo de erro de contrato. Garantir que o cancelamento de documentos permaneça no step de cancelamento.
  - \[Renata Dias Batista, Manu\] Alinhar Testes: Conversar com Manu para alinhar questão dos testes integrados falhos. Resolver problemas de criptografia e assinaturas automáticas.

  
  

### Detalhes

  - **Discussão sobre o Kit e Disponibilidade de Documentos**: Maicon Barbosa Fiuza, Renata Dias Batista e Natan Rodrigues De Oliveira começaram a reunião com as saudações iniciais e a verificação do acesso ao kit de documentos. Renata Dias Batista notou que o kit não estava abrindo para ela, mas Maicon Barbosa Fiuza e Natan Rodrigues De Oliveira confirmaram que para eles estava funcionando. Natan Rodrigues De Oliveira e Maicon Barbosa Fiuza notaram que seriam os únicos participantes do dia ([00:00:00](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.fh3i8xrxbery)).
  - **Atualizações de Testes e Revisões de Código (Code Review)**: Natan Rodrigues De Oliveira informou que estava reformulando os testes integrados e esperava finalizá-los no mesmo dia, indicando que pareciam estar mais rápidos, embora precisassem ser validados na esteira para checar o tempo real. Maicon Barbosa Fiuza mencionou que tinha um novo teste em revisão para validar uma parte que Natan Rodrigues De Oliveira ajudou a executar e também havia ajustes relacionados a uma nova esteira ([00:05:37](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.qukupi2dij99)).
  - **Revisão da API e Documento RFC**: Maicon Barbosa Fiuza mencionou um ajuste na API relacionado à revisão da jornada que estava em \*code review\*. Natan Rodrigues De Oliveira esclareceu que essa era uma Proposta de Mudança (RFC) e que estava aguardando comentários adicionais, pois já havia notado um comentário de Maicon Barbosa Fiuza e enviado o documento para Aurélio e Renato ([00:05:37](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.qukupi2dij99)). Maicon Barbosa Fiuza expressou satisfação com a solução encontrada para descontinuar funcionalidades e criar um novo \*endpoint\* ([00:06:42](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.vxibt9m4iftk)).
  - **Ajuste no Cancelamento de Documentos de Contrato**: Maicon Barbosa Fiuza levantou um problema notado durante os testes de \*auto equity\*, onde um erro na geração do contrato resultava em cancelamento em outros sistemas, mas não no cancelamento dos documentos. A solução considerada por Maicon Barbosa Fiuza é ajustar o fluxo para que o cancelamento de documentos seja sempre acionado no \*step\* de cancelamento, garantindo que a API e outros fluxos usem o mesmo local para a chamada de cancelamento ([00:06:42](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.vxibt9m4iftk)).
  - **Implementação de Renata Dias Batista no SGM e Desafios de Teste**: Renata Dias Batista introduziu o tópico sobre a implementação do SGM que estava em \*code review\*, mencionando que incluía muitas tarefas e a necessidade de escrever um "livro" no seu \*Pull Request\* (PR) ([00:06:42](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.vxibt9m4iftk)). Ela explicou que tentou manter o PR pequeno, mas não conseguiu, e que precisou integrar a funcionalidade de um colega (Manu) que envolvia criptografia e assinatura imediata para certos tipos de assinantes. Renata Dias Batista notou que os testes integrados de Manu não rodaram e que ela já o contatou para alinhar essa parte ([00:07:49](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.il1ixa9jkepx)).
  - **Discussão sobre a Migração V3 e a Integração de Sistemas de Assinatura**: Natan Rodrigues De Oliveira comentou que a implementação visa a migração para V3, mas Renata Dias Batista esclareceu que a integração atualmente utiliza elementos da V3 para a assinatura, mas continua criando o pacote e o envelope na V1. Ela descreveu o esforço como uma adaptação, já que outras partes do código já estavam mais alinhadas com a V3 do que com a V1 ([00:07:49](https://docs.google.com/document/d/1rAGdkVeEsiUTIFUuesUTzsMcTi72oIE9_F88R32OrZ4/edit?ouid=108913238464406425154#heading=h.il1ixa9jkepx)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=kkrjkbel9B_LLjwacYxPDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 23 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, tá nós de volta aqui.  
**Renata Dias Batista:** Bom  
**Maicon Barbosa Fiuza:** Bom dia. R.  
**Renata Dias Batista:** dia.  
**Natan Rodrigues De Oliveira:** Bom  
**Maicon Barbosa Fiuza:** Bom  
**Natan Rodrigues De Oliveira:** dia,  
**Maicon Barbosa Fiuza:** dia.  
**Renata Dias Batista:** É só meu kit que não tá abrindo de vocês  
**Maicon Barbosa Fiuza:** Eita.  
**Renata Dias Batista:** também.  
**Maicon Barbosa Fiuza:** Deixa eu ver aqui agora.  
**Natan Rodrigues De Oliveira:** o meu tava abrindo já, ô, agora a pouco.  
**Maicon Barbosa Fiuza:** Ah, o meu tá bem,  
**Renata Dias Batista:** Gente,  
**Maicon Barbosa Fiuza:** ó.  
**Renata Dias Batista:** internet não embora pagar abrindo não, hein?  
**Natan Rodrigues De Oliveira:** M. Bora lá.  
**Maicon Barbosa Fiuza:** Bora lá. Deixa eu mandar aqui pra gente.  
**Natan Rodrigues De Oliveira:** Vai ser só nós  
**Maicon Barbosa Fiuza:** É.  
**Natan Rodrigues De Oliveira:** hoje.  
**Maicon Barbosa Fiuza:** Hum. Pequenas evoluções. Tem o dos testes aqui. Nada.  
**Natan Rodrigues De Oliveira:** Pô, esse cara acho que eu termino hoje os testes integrados. Tô reformulando.  
   
 

### 00:05:37

   
**Natan Rodrigues De Oliveira:** Eh, agora parecem tá mais rápidos, tá? Eu só preciso rodar na esteira para validar o tempo mesmo. Na minha máquina é uma coisa, na pipe é outra.  
**Maicon Barbosa Fiuza:** Bom demais, mano. Tem o do MF Nat me deu um help ali para não conseguir rodar esse cara. Aí eu criei mais uns testes ali também para validar essa parte aí tá em review já. Ã, adequação nova esteira. Tem um encode review aqui, mano. Ajuste API contra revisão da jornada.  
**Natan Rodrigues De Oliveira:** Ah, esse daí é o RFC, tá? Eu ainda tô esperando os comentários.  
**Maicon Barbosa Fiuza:** Ah.  
**Natan Rodrigues De Oliveira:** Eu vi que você deixou um Maelon,  
**Maicon Barbosa Fiuza:** Uhum.  
**Natan Rodrigues De Oliveira:** mas esperando os comentários do dos outros, eh, e revisão, né? Eh, eu já mandei ali no privado pro Renato, acho que hoje ele não trabalha, mas mandei pro Aurélio também, tá? Aí eu tô esperando eles olharem ali.  
**Maicon Barbosa Fiuza:** Boa. Ah, ficou bem massa, mano.  
   
 

### 00:06:42

   
**Maicon Barbosa Fiuza:** Curti o jeito de a gente deprecar as coisas lá e criar o zent point novo seguindo o negócio de header lá. Ficou, ficou show. A induen tem este aqui que eu acho que surgiu ontem nos testes lá do pessoal de auto equity. Pegaram um cenário lá que quando rola algum erro no na geração do contrato, a gente cancela do nosso lado, atualiza na LAP, mas a gente não tá fazendo cancelamento dos documentos. Na PI que eu fiz lá, o fluxo só hoje em dia só engatilha pela aquela PI, né, para cancelar os documentos naquele sign. Aí eu acho que eu vou ajustar esse cara para talvez deixar esse cancelamento sempre no step de cancelamento. Aí tanto a API quanto o outro tá indo no mesmo lugar ali, né? A chamada para cancelar os documentos. Vamos lá. Deixa ver aqui. Tem o esse do SGM que você abriu agora para review, né, Renata?  
**Renata Dias Batista:** Isso. Eh, porque aí tá a história, né? Então tem as tarefas. Eh, então eu coloquei em code review,  
   
 

### 00:07:49

   
**Maicon Barbosa Fiuza:** Ah.  
**Renata Dias Batista:** você pode até abrir que são 51 milhões de tarefas. Eh, e aí o meu PR eu tentei fazer ficar pequeno, mas não teve jeito. Escrevi um livro ali. Eh, que que tem? Acontece aqui as coisas que o Manu colocou, eh, ele, eu não acabei não trocando ele de lugar por causa de alguns conflitos. Eu já chamei ele ali para conversar, porque a questão do teste não rodou mesmo. Eh, que ele precisa de que alguns alguns tipos de assinantes que eu não sei exatamente quem, eh, assim que ele recebe lá o documento, ele já tem que assinar na hora, sabe? Meio que automático assim. Então, eh, essa questão de criptografia e tudo mais que ele colocou no código é para essa parte. E aí eu consegui integrar, então agora o meu tô passando ali junto, eh, eu já consigo ali criar o envelope certinho. E aí tem que ver só essa outra parte dele, dos testes que não não passaram ali os testes integrados, mas eu já mandei mensagem para ele aqui. Quando ele conseguir conversar comigo, a gente eh alinha certinho essas com essa parte.  
**Natan Rodrigues De Oliveira:** Bom,  
**Maicon Barbosa Fiuza:** Um demais.  
**Natan Rodrigues De Oliveira:** então, eh, a gente tá fazendo essa implementação para migrar para V3, mas ele também tava  
**Renata Dias Batista:** Então essa parte que ele precisa, ele col, pelo que eu entendi, ele integrou os dois, sabe? Meio que faz a assinatura no V3 e o e continua criando o pacote, tudo, criando envelope e tudo mais na V1. Então, eh, mais ou menos isso. A gente também já tinha uma outra parte que já chamava essa parte de envelope, que também não é a V3, mas já tava ali mais alinhado com a V3 do que com a V1. Então é é mais assim uma parte de adaptação mesmo. M.  
**Maicon Barbosa Fiuza:** Ar. Ô, esse cara aqui ainda não. Esses estão em dan. Eu acho que de quadro é isto, turminha.  
**Natan Rodrigues De Oliveira:** Fechou, minha gente. É isso. Bom almoço para vocês.  
**Renata Dias Batista:** Isso também.  
**Natan Rodrigues De Oliveira:** Então,  
**Maicon Barbosa Fiuza:** M.  
   
 

### A transcrição foi encerrada após 00:10:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
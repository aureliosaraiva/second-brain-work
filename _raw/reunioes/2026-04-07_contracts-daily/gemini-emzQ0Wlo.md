# ð Observações  

 7 de abr. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA0MDdUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.t2qfsvd51ed0) 

  

### Resumo

O projeto está avançando com pendências em ativos e políticas, com foco na implementação de microfrontend e no desenvolvimento da API de cancelamento de contrato, utilizando uma chamada SQS para comunicação assíncrona.  
  
**Status do projeto e pendências**  
O projeto está em ritmo acelerado, mas com pendências em ativos, políticas e integrações incompletas, embora se pretenda usar o microfrontend para a nova visão de consignado. Foi decidido usar uma chamada assíncrona via SQS para comunicar o status de cancelamento de contrato para a Unidade de Negócios.  
  
**Desenvolvimento e revisão de código**  
Renata Dias Batista concluiu a reescrita dos hooks e está na fase de teste, enquanto Natan Rodrigues De Oliveira fez alterações em um item em code review. A tela de assinatura ainda não foi iniciada, e Maicon Barbosa Fiuza está auxiliando na correção do pipeline para o PR da API de cancelamento de contrato.  
  
**API de cancelamento e Backoffice**  
O pull request para a API de cancelamento de contrato (parte do SGM) está pronto, mas está enfrentando problemas no pipeline. Há o planejamento de um portal de operações Backoffice unificado, que incluirá uma aba para o componente de contratos, com funções como gerar e cancelar contratos.

### Detalhes

  - **Atualizações de status e pendências do projeto**: Renato Filippelli informou que o projeto está em ritmo acelerado e complicado, com pendências em ativos (assets), políticas ainda não prontas e integrações incompletas. Eles ainda não atingiram o ponto de "BSP Cont", embora algo relacionado a isso estivesse sendo criado no microfrontend ([00:00:00](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.svlu6mr948lq)).
  - **Uso do microfrontend para contratos**: Foi confirmado que eles pretendem usar o microfrontend, passando o número do contrato para a nova visão de "consignado" (auto equity) ([00:00:00](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.svlu6mr948lq)). Houve uma discussão sobre a necessidade de cadastrar o produto "auto equity" no sistema, visto que não é um "auto refim", e Maicon Barbosa Fiuza sugeriu que ele pode estar apenas padronizado/mocada (mocked) no código ([00:12:51](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.tuafunlqj92t)). Natan Rodrigues De Oliveira se comprometeu a verificar a pendência do tipo de produto no lado do BSP, que teoricamente já deveria estar pronto ([00:14:09](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.ty88d46nwl8x)).
  - **Revisão de documentação e desenvolvimento**: Renato Filippelli compartilhou um documento gerado anteriormente para verificação se já havia sido contemplado ([00:14:09](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.ty88d46nwl8x)). Renata Dias Batista concluiu a fase de desenvolvimento de reescrever os \*hooks\* e estava na fase de teste e verificação para liberação. Maicon Barbosa Fiuza notou que a criação da tela de assinatura ainda não foi iniciada ([00:15:40](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.72dfnla66khe)).
  - **Revisão de código e atividades de Natan Rodrigues De Oliveira**: Natan Rodrigues De Oliveira mencionou que fez uma alteração em um item em \*code review\* a pedido de Mateus e estava aguardando aprovação. Eles também deixaram a fase quatro rodando e planejam revisar a documentação compartilhada por Renato Filippelli enquanto isso acontece ([00:16:40](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.q45n7p9hhce7)).
  - **Desenvolvimento da API de cancelamento de contrato**: Maicon Barbosa Fiuza indicou que o \*pull request\* (PR) para a API de cancelamento de contrato (parte do SGM) está pronto, mas eles estão enfrentando dificuldades com o \*pipeline\* para passar essa funcionalidade. Natan Rodrigues De Oliveira está prestando auxílio para solucionar o problema no \*pipeline\*. A próxima tarefa de Maicon Barbosa Fiuza, após resolver o problema de cancelamento, será trabalhar no \*endpoint\* de BSP Cont ([00:16:40](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.q45n7p9hhce7)).
  - **Comunicação do status de cancelamento de contrato**: Guilherme Malinski levantou a questão de como comunicar o status de cancelamento do contrato para a Unidade de Negócios (BU), pois a BU precisaria ouvir um evento de cancelamento para liberar a tela para geração manual de um novo contrato ([00:17:45](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.1w2rb4dzgp8z)). Natan Rodrigues De Oliveira sugeriu que, em vez de um evento \*Kafka\* (como se pensava inicialmente), poderia ser mais adequado fazer uma chamada assíncrona, enviando um evento via SQS para sinalizar o cancelamento. Maicon Barbosa Fiuza concordou que essa seria uma boa solução ([00:18:43](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.ilt7nfqs3yrc)).
  - **Planejamento do portal de operações (Backoffice)**: Guilherme Malinski informou que planeja convocar uma reunião, possivelmente na próxima semana, para discutir o portal de operações. Eles estão desenhando o \*discovery\* para um \*backoffice\* que será unificado para todos os produtos (créditos, \*home\*, \*auto\*, consignado e seguros). Este portal deverá incluir uma aba para o componente de contratos, com funções como gerar, cancelar e reenviar o contrato ([00:18:43](https://docs.google.com/document/d/1AcufMzb8QGNRNpLfbtS3zlvvpknoSdBYAaeemzQ0Wlo/edit?ouid=108913238464406425154#heading=h.ilt7nfqs3yrc)).

### Próximas etapas sugeridas

  - \[Natan Rodrigues De Oliveira\] Checar Produto BSP: Verificar tipo de produto BSP (auto equity). Checar se dados estão prontos.
  - \[Natan Rodrigues De Oliveira\] Revisar Documentação: Analisar a documentação compartilhada. Adiantar tarefas pendentes.
  - \[Maicon Barbosa Fiuza\] Implementar Endpoint: Iniciar desenvolvimento endpoint BSP cont. Chamar API de quadra.
  - \[Guilherme Malinski\] Desenhar Discovery: Finalizar desenho discovery portal operações.
  - \[Guilherme Malinski\] Apresentar Discovery: Apresentar discovery do portal de operações. Coletar feedback do grupo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=T7cIyeV9E5FLrbfhA5-JDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 7 de abr. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** E aí, R? Bom,  
**Renato Filippelli:** Oi. Tava vendo se tava desmutado. Beleza. E você?  
**Natan Rodrigues De Oliveira:** mais, mano, tudo certinho?  
**Renato Filippelli:** Boa.  
**Natan Rodrigues De Oliveira:** Como é que tá alto lá? Eles estão testando ainda?  
**Renato Filippelli:** Tá correria,  
**Maicon Barbosa Fiuza:** Yeah.  
**Renato Filippelli:** velho. Tá complicado.  
**Natan Rodrigues De Oliveira:** Aposto.  
**Renato Filippelli:** Bastante coisa ainda. Tem dependências da de assets que o pessoal tá tocando. As políticas não estão prontas ainda.  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** Algumas integrações também não. A gente ainda não chegou em BSP Cont. Na verdade, o Mate ou você ou o Mate alguma coisa assim estavam criando alguma coisa, né? Ou no Adess,  
**Natan Rodrigues De Oliveira:** encontro. Não,  
**Renato Filippelli:** é no microfrontend.  
**Natan Rodrigues De Oliveira:** não é não, não, não, não é para isso.  
**Renato Filippelli:** Boa,  
**Natan Rodrigues De Oliveira:** Não,  
**Renato Filippelli:** cara. A gente vai usar o microfrontend ali passando o número do contrato, né?  
   
 

### 00:12:51

   
**Natan Rodrigues De Oliveira:** entendi.  
**Renato Filippelli:** É isso, né? na visão de vocês também,  
**Natan Rodrigues De Oliveira:** É assim,  
**Renato Filippelli:** como é o novo  
**Natan Rodrigues De Oliveira:** o nosso antigo ali.  
**Renato Filippelli:** consignado.  
**Natan Rodrigues De Oliveira:** Isso.  
**Renato Filippelli:** Boa, eu lembro que a gente não tinha o producto. Você sabe se a gente cadastrou  
**Natan Rodrigues De Oliveira:** Productт  
**Maicon Barbosa Fiuza:** Cara, eu acho que não.  
**Renato Filippelli:** auto?  
**Maicon Barbosa Fiuza:** Acho que a gente tava deixando meio que mocado aqui padrão, né, no código, mas eu acho que não vinha não.  
**Renato Filippelli:** Deixa eu ver. Teve uma doc que eu fiz que ele falou que precisava criar  
**Natan Rodrigues De Oliveira:** Em qual parte vocês estão vocês estão comentando? Em qual momento ali do  
**Renato Filippelli:** na hora de É que o na lap type vai ser auto equity,  
**Natan Rodrigues De Oliveira:** contract?  
**Renato Filippelli:** não vai ser auto refim.  
**Natan Rodrigues De Oliveira:** Sim.  
**Renato Filippelli:** Só por isso não  
**Natan Rodrigues De Oliveira:** Mas em qual momento?  
**Renato Filippelli:** bur do  
**Natan Rodrigues De Oliveira:** Mas para para fazer alguma coisa,  
**Renato Filippelli:** contrato.  
**Natan Rodrigues De Oliveira:** alguma algum condicional, alguma busca diferente?  
   
 

### 00:14:09

   
**Renato Filippelli:** Não, acho que é só o tipo de operação mesmo aí produto do lado de BSP, sabe?  
**Natan Rodrigues De Oliveira:** Tá, eu vou vou dar uma olhada nisso então porque em teoria era para tá pronto, mas beleza. Vou vou dar uma olhada após dele.  
**Renato Filippelli:** Ó, mandei um doc aqui que eu gerei há um tempo atrás que não sei se ele já foi  
**Natan Rodrigues De Oliveira:** Aham. Tá.  
**Renato Filippelli:** contemplado.  
**Natan Rodrigues De Oliveira:** Quer cara, eu tô eu tô sentindo que quando chegar aqui na gente assim, não acho que vai ter tanto problema, mas pelo menos algum vai.  
**Renato Filippelli:** Ah, sempre tem, mano. Relaxa.  
**Natan Rodrigues De Oliveira:** alguns com certeza vai  
**Maicon Barbosa Fiuza:** Ah,  
**Renato Filippelli:** M.  
**Maicon Barbosa Fiuza:** eu acho que é na hora que a gente salva no banco aqui no tipo do produto.  
**Guilherme Malinski:** E aí, galera, bom dia.  
**Natan Rodrigues De Oliveira:** Alô. E aí, Gui?  
**Renata Dias Batista:** Bom dia,  
**Maicon Barbosa Fiuza:** Hallå.  
**Natan Rodrigues De Oliveira:** E rei, bom dia.  
**Renato Filippelli:** E  
**Natan Rodrigues De Oliveira:** Acho que dá para começar, né?  
**Guilherme Malinski:** Bora, bora.  
   
 

### 00:15:40

   
**Natan Rodrigues De Oliveira:** Alguém manda a tela  
**Maicon Barbosa Fiuza:** Posso mandar hoje? Pera  
**Natan Rodrigues De Oliveira:** aí.  
**Maicon Barbosa Fiuza:** aí,  
**Natan Rodrigues De Oliveira:** Yes.  
**Maicon Barbosa Fiuza:** tá aparecendo boa. Esse pequenas evoluções não tem nada novo. Esse orquestração tá em done. Esse frame eu acho que ele aí não foi. Ah, não tá carata. Bom dia. R. Tem um indu aqui de reescrever  
**Renata Dias Batista:** Isso. Eh,  
**Maicon Barbosa Fiuza:** oswooks.  
**Renata Dias Batista:** esse eu finalizei ontem a parte de desenvolvimento. Tô fazendo a parte de teste e teste e verificação, na verdade,  
**Guilherme Malinski:** อ  
**Renata Dias Batista:** né, para poder ver se tá tudo certinho ou não. E aí essa de vou liberar  
**Maicon Barbosa Fiuza:** Bom demais, mano.  
**Renata Dias Batista:** hoje.  
**Maicon Barbosa Fiuza:** Eu acho que é esse daqui de criação de tela de assinatura que ainda não Isso  
**Renata Dias Batista:** Isso. Isso que não começou.  
**Maicon Barbosa Fiuza:** né boa.  
**Renata Dias Batista:** Yeah.  
   
 

### 00:16:40

   
**Maicon Barbosa Fiuza:** os componentes do Wid. Tem alguns com Nathan. E aí,  
**Natan Rodrigues De Oliveira:** E aí, eh, esse,  
**Maicon Barbosa Fiuza:** Natã?  
**Natan Rodrigues De Oliveira:** esse que tá em code review, Mateus pediu para eu fazer uma alteraçãozinha, eu fiz, tô esperando o aprove dele, tá? E o fase quatro eu já deixei o agente aqui rodando. Eh, enquanto isso eu tô vendo aquele problema contigo, né?  
**Maicon Barbosa Fiuza:** Mhm.  
**Natan Rodrigues De Oliveira:** E aí também vou dar uma olhada nessa documentação que o que o Renato compartilhou, só para tentar adiantar alguma coisinha enquanto o agente roda aqui,  
**Renato Filippelli:** Ча.  
**Natan Rodrigues De Oliveira:** tá?  
**Maicon Barbosa Fiuza:** Perfeito, mano. Boa. É, acho que tem esse comigo de cancelamento do contrato que é a PI, né? A parte do SGM aqui, o PR tá pronto. Aí só tô com uma dificuldade ali na pipe para conseguir passar esse cara. Aí o not dando um help ali paraa gente ver o que tá rolando na pipe. Aí resolvendo esse CAD eu parto já pro end point aqui de BSP cont que vai chamar essa P de quadra.  
   
 

### 00:17:45

   
**Maicon Barbosa Fiuza:** Eu acho que é isto.  
**Guilherme Malinski:** Ô Mael, aí uma dúvida. Eh, esse pante do cancelamento,  
**Maicon Barbosa Fiuza:** Uhum.  
**Guilherme Malinski:** a gente nem chegou a ver lá sobre do momento que eu cancelar eu mandar um status sobre esse contrato paraa BU, né? Isso aí a gente não puxou ainda,  
**Maicon Barbosa Fiuza:** Cara,  
**Guilherme Malinski:** né?  
**Maicon Barbosa Fiuza:** eu acho que ainda não, Mais  
**Guilherme Malinski:** É porque só para dar um exemplo, tá?  
**Maicon Barbosa Fiuza:** Что?  
**Guilherme Malinski:** Tipo, a gente ia acionar o end point de cancelamento lá em alto e ele teria que ouvir o evento de que esse contrato contra generation foi cancelar para ele poder liberar a tela pro analista gerar um contrato manualmente lá, sabe? Meio já tem isso tudo pronto quando a gente tava discutindo isso lá em dezembro,  
**Maicon Barbosa Fiuza:** Угу.  
**Guilherme Malinski:** sabe? Mas daí quando você puxar o end point ali, a gente pode ver no detalhe como f de boa.  
**Natan Rodrigues De Oliveira:** Ah, boa. É o É que ma eu tava pensando que a gente ia receber a gente ia receber via eventos ali do Cafa,  
**Maicon Barbosa Fiuza:** Угу.  
   
 

### 00:18:43

   
**Natan Rodrigues De Oliveira:** que esse cara foi cancelado, né? Mas como como tá sendo planejado para fazer uma uma chamada Sync, talvez vha a pena a gente ver isso para mandar um evento ali via SQS para cancelar o contrato. Quando ele cancela o contrato, ele já manda pra lap do contract generation canceled,  
**Maicon Barbosa Fiuza:** Ah,  
**Natan Rodrigues De Oliveira:** né?  
**Maicon Barbosa Fiuza:** de  
**Natan Rodrigues De Oliveira:** Aí, aí a BU consegue gerar  
**Maicon Barbosa Fiuza:** boa.  
**Natan Rodrigues De Oliveira:** manual.  
**Guilherme Malinski:** Ou é isso.  
**Maicon Barbosa Fiuza:** Uma boa. Uhum.  
**Guilherme Malinski:** Bom, galera, fechou. Eu acho que eu só devo chamar a gente, não sei se essa semana, mas na outra vou ver, porque a gente vai ter que fazer também a parte do portal de operações lá. Daí é só para tirar umas dúvidas de como que a gente pode fazer lá. Eu tô desenhando um pouquinho aqui o discovery e aí eu apresento para vocês também para ver se vocês têm algum ponto, tá? Mas em resumo vai ter um backoffice lá, né, que é para todos os produtos que vai ficar de acreditas, né, home,  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** auto, consignado, seguros. E lá a gente tem que ter uma aba do nosso componente de contracts, né, que deve fazer algumas funções, como gerar o contrato, cancelar, enviar um novo, essas coisas assim, sabe? Aí eu tô desenhando aqui, daí eu mostro para vocês, só para ver se tá tudo mapeado também. Fechou? Valeu então, galera.  
   
 

### A transcrição foi encerrada após 00:20:11

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 mai. 28, 2026

## IQ Externo na NOVA e Antiga arquiteuta

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Anderson Goncalves Alves](mailto:anderson.goncalves1@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com.br) [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [André Nery](mailto:andre.nery@creditas.com)

Anexos [IQ Externo na NOVA e Antiga arquiteuta](https://calendar.google.com/calendar/event?eid=MnN2aHRoYzRjdWlpcDV0ZWtsOTcwdjdkbzAgZ3VpbGhlcm1lLm1hbGluc2tpQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?usp=drive_web&tab=t.u4psd1mtlm93) 

  
  

### Resumo

Reunião de alinhamento técnico definiu a persistência estruturada de dados de quitação via novas etapas.  
  
**Fluxo de Quitação e Arquitetura**  
Decisão tomada para integrar a estrutura de débitos na LAP, centralizando informações de boletos e credores para automatizar a comunicação com o BSP Contracts.  
  
**Limitações da Esteira Legada**  
Processos manuais na esteira antiga permanecem, mas serão suportados por uma nova etapa de controle de documentos na LAP. A automação via interface é inviável devido à dependência de consultores.  
  
**Integração Técnica e Auditoria**  
Sistemas serão ajustados para auditar a conclusão de tarefas via requisições POST. A nova estrutura de etapas permitirá consistência operacional entre as arquiteturas antiga e nova.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Guilherme Malinski, Renato Filippelli, Henrique Luiz Sousa, Time de Contracts\] Desenhar fluxo: Desenhar o fluxo de interação entre a esteira atual e o BSP Contracts para gerenciar o IQ externo e o represamento do contrato.
  - \[Time de Contracts\] Definir etapa: Definir a etapa de controle específica para o IQ externo na LAP para facilitar o gerenciamento do processo.

  
  

### Detalhes

  - **Alinhamento do fluxo de Quitação (Q) na nova arquitetura e Cartões**: Guilherme Malinski iniciou o alinhamento sobre como lidar com a Quitação (Q) de dívidas externas. Na nova arquitetura, o time de Lucas coletará o IP (Informação de Pagamento) externo, e o objetivo é salvar o ID do boleto na LAP para que o time de Contratos (Contracts) possa buscar essa informação e realizar o pagamento via Business Service Platform (BSP). Para o time de cartões, atualmente o fluxo é manual via planilhas, e Guilherme Malinski buscou entender se haveria a necessidade de salvar esse boleto externo na LAP também. Renato Filippelli e Anderson Goncalves Alves pontuaram que, na esteira atual, não deveria haver mudanças no fluxo de cartões, mantendo o processo manual de envio de boleto para o analista de formalização ([00:01:02](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.k3o5wpiupvn0)).
  - **Limitações da esteira legada e marcação de Quitação**: André Nery explicou que, na esteira legada, a Quitação (Q) é marcada manualmente pelo analista de formalização no MDO (Master Data Object) através de um botão, e esse campo não é persistido na LAP. Guilherme Malinski confirmou que, ao chamar o BSP Contracts, todo lead de primeira originação acaba caindo em um fluxo manual para verificação de Q, pois o sistema não disponibiliza o boleto automaticamente para o time de BSP, sendo necessário buscar essa informação em planilhas ([00:03:34](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.glhvmpucb8fm)).
  - **Estratégia para persistência de dados de dívidas**: Aurelio Saraiva questionou sobre a disponibilidade de informações de dívidas (multas, financiamentos) antes da geração do contrato ([00:04:51](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.h7deu9fqu78)). Guilherme Malinski esclareceu que, embora essas informações existam antes, a estratégia legada exige o boleto apenas após a assinatura do contrato para evitar que o documento vença antes do desembolso. Foi discutido que, para organizar o processo, seria ideal salvar na LAP uma estrutura de débitos contendo o valor, o documento do boleto e o credor, permitindo que o sistema tenha visibilidade estruturada dessas informações ([00:05:39](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.p4727jta39qd)).
  - **Coordenação operacional entre BSP e Contratos**: Renato Filippelli ressaltou a importância de desenhar o fluxo de forma clara, garantindo que as informações de dívida estejam sumarizadas na LAP antes de chamar o BSP Contracts ([00:08:52](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.b502aqh4je3)). Ronaldo Dias e André Nery discutiram a natureza manual do processo atual, onde analistas trocam arquivos, e concordaram que, embora o processo seja manual, a centralização desses dados estruturados facilitaria a operação para o time de BSP, independentemente de ser um fluxo de esteira antiga ou nova ([00:10:00](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.3m9g9ns3ayz3)).
  - **Desafios no bloqueio de desembolso**: Guilherme Malinski explicou o problema técnico de integrar o fluxo: após a assinatura do contrato, o sistema solicita o desembolso, mas, se houver uma Quitação (Q) externa, o processo precisa ser pausado até que o boleto seja anexado ([00:13:28](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.s5mkzjibdqus)). Ronaldo Dias mencionou que travar a liberação de pagamento é necessário para garantir que o processo não avance sem a quitação da dívida, evitando problemas operacionais. O grupo discutiu que, para a esteira antiga, não há uma orquestração automatizada e que o processo depende da intervenção de analistas ([00:14:34](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.qulqhc3la0y6)).
  - **Proposta de nova etapa (Step) para controle de processo**: Guilherme Malinski propôs a criação de um novo 'Step' (etapa) na LAP para gerenciar o processo de Quitação (Q). A ideia é que, uma vez que o contrato seja gerado e assinado, o sistema aguarde uma etapa de 'Pending Document Q'. Apenas após a conclusão dessa etapa, com o boleto anexado, o sistema estaria pronto para solicitar o pagamento no banquinho, enviando todos os dados estruturados ([00:17:10](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.vime6umgiaqx)) ([00:26:57](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.ehpsfogmwvs0)).
  - **Dificuldades na experiência do usuário para esteira antiga**: Henrique Luiz Sousa sugeriu solicitar o boleto para quitação diretamente pela experiência do usuário após a assinatura ([00:21:17](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.v2g4c6tize7v)). Contudo, Guilherme Malinski esclareceu que, na esteira antiga, o cliente mantém contato direto com consultores via WhatsApp e não utiliza o site/portal, tornando inviável a aplicação de componentes de interface (UI) para coletar boletos de forma automatizada naquele fluxo específico ([00:22:30](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.uis61w3x1g2e)).
  - **Ajustes no fluxo de MDO e BSP Contracts**: O grupo discutiu que o MDO precisará de ajustes para gravar a conclusão da etapa de Quitação (Q), e o BSP Contracts deverá reagir a essa atualização na LAP ([00:28:18](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.8urt18evj5w2)). Aurelio Saraiva pontuou que, independentemente do orquestrador da esteira nova ou antiga, é possível utilizar a estrutura de etapas (steps) da LAP para auditar quem concluiu a tarefa, como o botão de liberação de pagamento, permitindo que o processo seja mais consistente entre as arquiteturas ([00:25:50](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.ncyqcdfsts1v)).
  - **Detalhes técnicos da integração**: André Nery, Renato Filippelli e Ronaldo Dias finalizaram o entendimento técnico, confirmando que o sistema deve integrar com a ferramenta de documentos, salvar as informações de débitos na LAP e concluir a etapa via requisição POST nas 'low application steps' ([00:29:09](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.u8xoueaxwvvv)). Foi esclarecido que o recurso de débitos na LAP é independente da versão da LAP, mitigando riscos de descasamento de dados ([00:30:20](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.ix9zj3dv3wnn)). Guilherme Malinski assumiu a responsabilidade de alinhar com o time de Contratos para a implementação das mudanças necessárias ([00:31:29](https://docs.google.com/document/d/1o2Oeai9lEasBz_e_ZoKAO_wT9niTKRzl8AwPwFRaw_k/edit?ouid=108913238464406425154#heading=h.hm4azz8ni5d6)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OoHTcMpLw4IcOGaiL-poDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de mai. de 2026

## IQ Externo na NOVA e Antiga arquiteuta - Transcrição

### 00:00:00

   
**Guilherme Malinski:** Mas é bem rapidinho aqui também, tá? Só para não pegar muito tempo de vocês. A gente tava falando de Q e aí é só para alinhar aqui como que a gente tá pensando em fazer de que, tá? Eu tinha falado com o Renato já na daily lá de contracts e aí pra nova arquitetura e pro time de cartões é importante só a gente tá vendo se é isso mesmo para em contrax a gente prevê algum ajuste caso seja necessário. Se não for esse o alinhamento que a gente tem de Q, tá? Eu vou falar primeiro da nova arquitetura, que é o que vocês estão construindo agora. em Q3 vai entrar lá a coleta do IP externo pelo time do Lucas. Eu já falei com ele também, então só vou repassar o alinhamento depois daqui. Uma vez que ele coleta esse Q externo, hoje em contracts, a gente não consegue buscar esse Q externo e passar ele lá pro banquinho para poder quitar, tá? Então, o que que eu tinha falado com o Renato que ele que deu de sugestão era no momento que a gente coletar esse Q externo na experiência de autoserviço lá, que o cliente enviar esse boleto de equitação, a gente salva esse esse ID do boleto na Lap.  
   
 

### 00:01:02

   
**Guilherme Malinski:** Aí Contrax consegue buscar esse Q externo na LAP e repassar lá pro banquinho. Beleza? Aí para cartões, o IT externo, como eles salvam no MDO, salva na base do core lá,  
**Renato Filippelli:** Так.  
**Guilherme Malinski:** é repassado hoje de forma manual por uma planilha lá pros analistas de BSP, isso segue de forma manual como é hoje, tá? Porque eu não sei se o time de cartões vai salvar o Aí é mais uma dúvida, Anderson. André, não sei se vocês chegaram até lá. Eu não sei se vocês vão salvar esse boleto externo que coletar na lap também já.  
**Renato Filippelli:** Mas eh esse assunto do Nova Arquitetura, né? Não não deveria, a gente não deveria estar falando, no meu ponto de vista sobre na esteira atual salvar a IQ na Lap.  
**Anderson Goncalves Alves:** É, eu entendo que na atual não deveria mudar nada independente do cartão.  
**Guilherme Malinski:** É, é que vai passar por contract também, entendeu?  
**Ronaldo Dias:** Só se fosse  
**Guilherme Malinski:** E para que o fluxo E para que o fluxo aconteça como é, é porque o que que acontece hoje? Assim que assina em contract, a gente já vai solicitar o desembolso. E se tiver um IQ externo, a gente vai ter que entender que tem um IQ.  
   
 

### 00:02:11

   
**Guilherme Malinski:** Só que o boleto, ao invés da gente encontra que se enviar, vai ser o analista lá de formalização que vai est recebendo por um envio manual, entendeu? Eu acho que é só para só sobre isso, entendeu? meio que influencia um pouquinho. Hoje, uma vez que se chama contracts, eu faço a emissão do contrato aqui dentro e solicito as assinaturas pros clientes, né, pros participantes ali. Uma vez que assina, ele já entra pra fila de desembolso, a não ser que tenha alguma marcação de que tenha IQ. O IQ interno para top a gente já tem, só que o IQ externo hoje não existe nada disso, por isso que é manual ali em na esteira atual. Então meio que contra que se entenderia que tem um IQ externo, só que a gente não passaria isso pro banquinho seia entre os analistas ali. Caso o time de cartões não salve essa informação na lápis, se salvar vai seguir o mesmo fluxo da nova arquitetura. Aí eu não sei, sabe? Só para alinhar que tem esses caminhos que dá para seguir. Eu acho que é menos esforço vocês precisarem salvar essa informação na LAP lá com acho que é assim muita discussão disso, mas se a gente precisar for uma uma regra aí pra gente seguir aí pra gente aqui não tem nenhum impacto também.  
   
 

### 00:03:34

   
**André Nery:** Ah, só para entender, eh,  
**Guilherme Malinski:** Andra.  
**André Nery:** na esteira antiga, atual legada, eh, eh, o IQ ele é marcado ali pela analista de formalização de auto no MDO.  
**Guilherme Malinski:** Sim. Isso. Isso.  
**André Nery:** ficha boa.  
**Guilherme Malinski:** Tem um botãozinho lá. Esse  
**Renato Filippelli:** M.  
**Guilherme Malinski:** aí  
**André Nery:** E este campo a gente não persiste na lap.  
**Guilherme Malinski:** eu entendo que hoje não tá.  
**André Nery:** Beleza? Então, se a gente chama BSP contrex, todo o lead de primeira originação, ele vai cair num fluxo manual para verificar o IQ.  
**Guilherme Malinski:** No externo. Sim, seria lá na fila manual TBSP.  
**André Nery:** Uhum. Mas todo lead de primeira originação ia cair nessa fila manual, porque se a gente não mandar o IQ, vai presumirse que ele não tem Q.  
**Guilherme Malinski:** Se mandar o parâmetro de que ele tem que por por esse botãozinho, a única coisa que a gente não teria disponibilizado lá pro time de BSP diretamente é o boleto. Só que daí internamente ele já saberia onde buscar essa informação para poder quitar e anexar o código de barras que daí é naquela planilha o que eles usam hoje.  
   
 

### 00:04:51

   
**Aurelio Saraiva:** Tá? Eh, dúvida. Eh, na esteira, na esteira atual ali a gente tem, a gente consegue saber quais são as dívidas do cliente externo, tipo tudo que ele informou antes que chegar em contract,  
**Guilherme Malinski:** multa, essas coisas assim.  
**Aurelio Saraiva:** multa, se tem financiamento, a gente sabe tudo isso, né?  
**Guilherme Malinski:** Sim, sim.  
**Aurelio Saraiva:** A gente sabe, a gente sabe qual que é,  
**Guilherme Malinski:** Tudo antes.  
**Aurelio Saraiva:** qual que é o banco, a gente sabe qual que é o  
**Guilherme Malinski:** Toi que a gente sabe se tem ou não e o valor,  
**Aurelio Saraiva:** valor.  
**Guilherme Malinski:** só que quem manda o boleto paraa quitação é o cliente. Então a gente tem que esperar ele ele enviar.  
**Aurelio Saraiva:** Isso.  
**Guilherme Malinski:** A gente não consegue buscar antes de gerar o  
**Aurelio Saraiva:** Mas isso uma do boleto é enviado eh antes ou depois do de contract,  
**Guilherme Malinski:** contrato.  
**Aurelio Saraiva:** antes de gerar contrato.  
**Guilherme Malinski:** Na verdade,  
**Aurelio Saraiva:** Então, antes de gerar contrato,  
**Guilherme Malinski:** desculpa.  
**Aurelio Saraiva:** a gente já a gente sabe qual é o qual que é o banco, qual que é o valor da dívida.  
   
 

### 00:05:39

   
**Guilherme Malinski:** Na verdade, hoje existe uma estratégia legada dos analistas que depois que gera o contrato que é solicitado o boleto para quitação, porque fica perto do desembolso, não corre o risco de vencer o boleto quando chegar no banquinho. Mas é uma estratégia legada hoje só para isso.  
**Aurelio Saraiva:** Uhum.  
**Guilherme Malinski:** Mas a gente pode ser antes, a gente já tem antes informações,  
**Aurelio Saraiva:** Tá,  
**Guilherme Malinski:** mas acontece depois.  
**Aurelio Saraiva:** porque assim, se a gente já tem todas as informações aí, né, eh, o certo é a gente salvar isso na lap, tá? a gente criou uma estrutura nova lá de de débitos, né, e lá a gente coloca o valor, né, e outras informações, eh, o documento com boleto do cliente, se for o caso, qual que é o credor, né, se é externo ou é interno, né, eh, e lá a gente consegue saber todos esses detalhes, né?  
**Guilherme Malinski:** Isso. E aí dá para fazer isso eh no momento que solicitar uma geração de contrato aqui em contra se for informado que tem um IQ externo, deve-se também ser enviado ali o doc ID na LAP pra gente consultar em contrax e mandar pro  
**Aurelio Saraiva:** Угуm.  
**Guilherme Malinski:** banquinho para meio que ser tudo em conjunto, sabe?  
   
 

### 00:06:48

   
**Guilherme Malinski:** É que hoje é que tem um problema. Eh, hoje tem meio que uma orquestração no legado, que é eu mando o contrato pro cliente, ele assina e aí fica uma outra pessoa ali em formalização aguardando para solicitar o pagamento. Por isso que pede o boleto depois que o cliente assina, porque eu já tenho approve para pagar, para quitar a dívida, né? Porque acho que o contrato espir em cinco, mas o boleto em dois. Então, pô, eu posso gerar um contrato na segunda, o cliente tem até sexta-feira para assinar. esse contrato. Só que se ele me mandou o boleto na segunda e só assina na sexta, eu não consigo quitar o boleto dele. Eu tenho que pedir de novo. Então eu não sei. Esse ponto é embaçado. Tem que pensar como que seria.  
**Aurelio Saraiva:** Eh, dois minutinhos.  
**André Nery:** Eh,  
**Aurelio Saraiva:** Já volto aí, gente.  
**André Nery:** só para compartilhar aqui para visualizar que hoje aqui no MDL tem esta campo aqui. Ã, cadê este campo aqui?  
**Guilherme Malinski:** Boa  
**André Nery:** Veículo está quitado? Não. E aqui a gente marca o IQ,  
   
 

### 00:07:52

   
**Guilherme Malinski:** isso.  
**André Nery:** se é o Q interno e o Q interno. Ã, e aí a gente coloca o valor do IQ. Essas informações geralmente eh teríamos antes de gerar o contrato.  
**Guilherme Malinski:** Eu  
**André Nery:** Eh, não seria mais simples a gente mandar essa informação? É porque a gente depende muito do analista atualizar essa essas infos no momento, mas faria sentido a gente persistir na LAP, no fluxo atual ali pelo core e quando a gente chama BSP contract, a gente já ter esse valor persistido na LAP. Porque aí  
**Guilherme Malinski:** entendo.  
**Ronaldo Dias:** É que eu acho que esse tipo de informação a gente consegue pegar até via política, né? Eu não sei se antiga tá depende da do preenchimento de de alguém ou se ele já pegaria isso do em alguma política, sabe?  
**Guilherme Malinski:** É, hoje é manual. Hoje ele olha lá no Isso.  
**Ronaldo Dias:** É manual.  
**Guilherme Malinski:** Hoje ele olha lá na B3 o valor que devolve, que é a consulta da política que devolve e anexa no MDO. Só que junto com essas informações do André, eles também vão lá na ficha de doc e anexo o boleto para quitação.  
**André Nery:** Uhum.  
**Ronaldo Dias:** É,  
**André Nery:** O único  
**Ronaldo Dias:** teoria seria tudo isso, então, né?  
   
 

### 00:08:52

   
**Ronaldo Dias:** Teria que, né?  
**André Nery:** problema  
**Ronaldo Dias:** Eh, tá, tá salvando só no core esse esse arquivo, você sabe, André, ou vai para documents também?  
**André Nery:** eu acho que salva no cor. Acho que ainda não tá ali esteira legada não tá salvando coisas no tocm. Eu não sei, eu tenho que  
**Ronaldo Dias:** É só o só o fluxo contrário que ele faz em alguns documentos,  
**André Nery:** confirmar.  
**Ronaldo Dias:** né? Você vai para documents, ele replica pro core, mas não o contrário, né?  
**André Nery:** Uhum.  
**Ronaldo Dias:** Né? Aí teria que ter esse fluxo porque o a gente precisaria do document lá no na lap para poder não seria o core, né? O core document ID.  
**André Nery:** Eh  
**Guilherme Malinski:** Так.  
**André Nery:** Ja.  
**Renato Filippelli:** M Mas trazendo o que o Aurélio tava comentando, eh, antes de gerar o cont, eu sinto falta de desenho, tá, gente, de de fluxo para ficar mais claro. Ã, antes de gerar o contrato, a gente tem todas essas informações. O cliente enviou ou o consultor pediu. Então, acho que é um processo antes de chamar BSP Contracts sumarizar isso dentro da LAP. Aí, como que qual quem que vai pegar o gatilho posterior desse desse arquivo?  
   
 

### 00:10:00

   
**Renato Filippelli:** Vai chegar por onde? No MDO também, entende? Ou não? Quem que vai pagar de fato? Quem que vai atuar em cima desse?  
**Guilherme Malinski:** É o banquinho,  
**Ronaldo Dias:** Não é o banquinho é lá em  
**Guilherme Malinski:** ó. Vou desenhar aqui.  
**Ronaldo Dias:** BSP.  
**Guilherme Malinski:** Vamos fazer junto então que o Renato falou um bagulho. É verdade. Tem que ter,  
**Renato Filippelli:** Então,  
**Ronaldo Dias:** É bom. Miro, Miro,  
**Renato Filippelli:** mas o banqua ele faz de  
**Guilherme Malinski:** ó.  
**Ronaldo Dias:** ajuda.  
**Renato Filippelli:** um jeito. Quando tiver BSP contras, a gente tem que normalizar isso. É por isso que a gente tá discutindo  
**Ronaldo Dias:** Não é que hoje é manual, né?  
**Renato Filippelli:** aqui.  
**Ronaldo Dias:** Então hoje as pessoas se conversam, sei lá, passa o arquivo Vlex, sei lá, bota na planilha, é bem manualzão, não é assistente,  
**Renato Filippelli:** É, mas não deveria mudar,  
**Ronaldo Dias:** né?  
**Renato Filippelli:** né? É esse que é o meu ponto. Não,  
**Ronaldo Dias:** poderia não mudar.  
**Renato Filippelli:** na história  
   
 

### 00:10:48

   
**Ronaldo Dias:** É, poderia não mudar, mas eu acho que a gente tá num caminho que talvez faça sentido mudar,  
**Renato Filippelli:** antiga.  
**Ronaldo Dias:** ficar igual na vel na na esteira antigna nova,  
**André Nery:** E eu acho  
**Ronaldo Dias:** porque até para quem tá operacionalizando do outro lado, para quem tá no banquinho, fica até estranho também, né? Você tem um fluxo que é de um jeito e o outro fluxo que é de outro jeito e tipo o produto é o mesmo. Para quem tá lá em BSP não muda tanto a coisa, né?  
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** Pode  
**Aurelio Saraiva:** eu acho, eu acho, só um detalhe que eu acho que a gente não precisa se atentar em querer automatizar, tá? Eu acho que a gente precisa nesse momento agora centralizar,  
**Ronaldo Dias:** comendo.  
**Aurelio Saraiva:** né? eh e criar um ponto único pro para conferir e pagar e  
**Henrique Luiz Sousa:** Ja.  
**Aurelio Saraiva:** pagar essas operações, né?  
**André Nery:** É, eh, a minha provocação foi mais pra gente conseguir ter um filtro do do da estreleado. Eu acho que com document e mandar o document seria muito complexo para se ajustar, mas só mandando o IQ para referenciar a gente conseguiria filtrar qual os leads que tem Q e qual os leads não tem Q para não para para sei lá automatizar o processo de leads que que não tenham IQ consigam ser automatizados ser pago sem de forma automática e os que tm IQ aí cairia no fluxo manual como é agora Да.  
   
 

### 00:12:01

   
**Aurelio Saraiva:** Não, mas a gente não eh tipo, a gente tá comentando de não ter o processo automatizado, né? Tipo, independente de qualquer casa, nesse caso aqui, assim, tudo vai cair no manual, então não tem automatizado aqui, né? O ponto é que eh só saber se é um IQ não é o suficiente. A gente precisa eh enviar as informações para BSP de forma estruturada, né? Com o valor da dívida, com informações se interno, se é externo, sabe? E não só um parâmetro tipo é IQ e depois a pessoa corre atrás do consultor, né? para perguntar e aí qual que é o boleto para eu pagar aqui, né? Eu acho que nesse processo é que a gente precisa organizar aqui para organizar, né?  
**Guilherme Malinski:** E aí o principal problema também não é nem só salvar as informações. Eh, hoje contrax ele funciona aqui como, né? E eu expliquei, uma vez que eu chamo e esse cliente ele assina o contrato, ele já vai entrar na fila de desembolso lá em BSP. Só que eu só peço o boleto de de externo depois que ele já assina o contrato. Então, depois que ele assina, eu teria que esperar para solicitar o desembolso enquanto eu tô coletando esse boleto externo e salvando essas informações na LAP, porque daí meio que eu já tenho um approve do cliente do que que eu vou quitar para ele e já posso mandar pra fila lá do  
   
 

### 00:13:28

   
**Guilherme Malinski:** banquinho. Então, eu acho que aqui tem um trabalho de contrax também, tá? Mas eu não sei como que faria isso para esteira legada, cara, porque hoje já tem a fila de liberação lá, eles ficam apertando um botãozinho para solicitar o pagamento. Só se a gente disponibilizasse um end point para isso e e nesse botão fizesse isso também, sabe? Uma vez que eu entendo que tem Q externo esse cliente  
**Henrique Luiz Sousa:** Ja.  
**Guilherme Malinski:** e eu sei que eu só posso pedir esse Q externo depois que ele assina,  
**André Nery:** M.  
**Guilherme Malinski:** eu vou ter que gerar o contrato em comprax, aguardar o time de liberação, pegar o boleto para quitação e anexar lá na no MDO. Uma vez que ele anexa, eu salvo esse doc ID na LAP para contrax entender que recebeu isso. Aí eu solicito o pagamento da  
**Ronaldo Dias:** Essa trava já meio até que tem,  
**Guilherme Malinski:** conta,  
**Ronaldo Dias:** né? Porque a gente usou isso na nova esteira no começo. O primeiro pagamento a gente travou a liberação  
**Guilherme Malinski:** cara. É, eu não sei como que vocês travaram. Eu lembro que o Natan falou que não tinha como travar porque eram eram um  
   
 

### 00:14:34

   
**Ronaldo Dias:** e aí, mas depois travou. Eu não sei como que foi feito,  
**Guilherme Malinski:** fluxo.  
**Renato Filippelli:** É,  
**Ronaldo Dias:** mas travamos.  
**Renato Filippelli:** foi um negócio bem artesanal mesmo, só pra gente validar e e ficou em carga de engenharia a rodar um um  
**Guilherme Malinski:** Ah, via Postman lá mesmo,  
**Renato Filippelli:** API.  
**Guilherme Malinski:** né? Ah, lembrei,  
**Ronaldo Dias:** Tá lind  
**Guilherme Malinski:** lembrei disso daí. A gente acionou via Postman lá, tá? Lembrei.  
**André Nery:** é que hoje o botão, se o cliente passa pelo fluxo de de BSP compact, o solicitar pagamento não fica disponível no  
**Guilherme Malinski:** Isso é isso.  
**André Nery:** MDO.  
**Guilherme Malinski:** É isso aí. Porque hoje é automático,  
**André Nery:** Uhum.  
**Guilherme Malinski:** a gente não tem essa orquestração preparada e nem tem isso lá no banquinho. Pelo que o Natã tinha comentado, isso é para conseguir nada, é só pro dia seguinte. É um agendamento, não é nem tipo, ah, você solicita, eu vou pagar.  
**Ronaldo Dias:** É, eu não tô vendo um caminho que dê para fugir muito de alguma coisa nessa linha mesmo. A gente, se a gente antecipa o pedido do boleiro, do boleto, do bolea, a gente corre o risco do boleto vencer até chegar no desembolso e tem que pedir de novo.  
   
 

### 00:15:46

   
**Guilherme Malinski:** Segui isso.  
**Ronaldo Dias:** Então já é um problema. Eh, então tem que ser mais ou menos como é hoje. Imagino eu que é o é o cenário otimizado aqui para evitar boleto vencido, né? Então, pós assinatura, se o analista de formalização preencheu que a gente tem uma uma dívida, a gente tem que interromper o processo, não deixar ele ter o desembolso até a gente receber o boleto. Eh, o ponto é, a gente não tem, então, na laps, o boleto desse cliente, ele vem depois. Aí, como que a gente passaria isso para contracts? Tipo, eu atualizo a LAP e faço um pet contract, alguma coisa do tipo, bato num end point específico para sinalizar, emito um evento, como que a gente vai sinalizar que eu tenho esse arquivo agora ou isso não a gente não faz sistemicamente aqui pro pro arquivo?  
**Henrique Luiz Sousa:** Так.  
**Guilherme Malinski:** É,  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** eu não sei.  
**Ronaldo Dias:** Só um minutinho que tô com a campanha aqui.  
**Guilherme Malinski:** Hoje a gente hoje a gente é acionado por end, né? Se eu não me engano, ali na esteira antiga, né? A gente chama o end point para geração de contrato e daí a gente vai atualizando as steps ali, só pending se tá concluído e só vai atualizando pro pro restante das steps, né?  
   
 

### 00:17:10

   
**Guilherme Malinski:** Só se criasse um step novo, né? Não sei. E aí conta que você entendesse esse step aí. pensando tudo.  
**Aurelio Saraiva:** É mais um step acopulado dentro de de cont.  
**Renato Filippelli:** Угу.  
**Aurelio Saraiva:** para  
**Guilherme Malinski:** É só que daí pensando,  
**Aurelio Saraiva:** matar.  
**Guilherme Malinski:** p\*\*\*, que para que o orquestrador não tá na esteira antiga, mas isso vai ter que ter para a nova esteira na lá no no orquestrator lá, vai ter que ter isso. Foi a primeira coisa que a gente conversou ainda, né, que o orquestrador que ia solicitar o desembolso, a assinatura, a gente tem tinha que deixar isso bem bem flexível ali, né, bem bem modular, mas daí a antiga arquitetura não consegue se beneficiar do orquestrador, então vai jogar fora o trampo mesmo que a gente fizer agora.  
**Renato Filippelli:** E nesse meio do caminho que precisa coletar o boleto, não tá no banquinho ainda, né?  
**Guilherme Malinski:** Ainda não. Isso aí, uma vez que eu coleto esse boleto, nesse momento aqui que o cliente já assinou e eu já gerei um contrato para ele, aí esse boleto é enviado lá pro time de BSP que realiza a quitação do boleto desse Q e aí faz o desembolso do valor restante pro cliente.  
   
 

### 00:18:30

   
**Guilherme Malinski:** Что?  
**Renato Filippelli:** É, eu acho que a gente tem que desenhar esse fluxo no VSP contract mesmo ou via API que quando receber seja notificado. para BSP contra que te dá seguimento. Não vejo de outra forma  
**Guilherme Malinski:** Tá aí, André. E e aí, Anders? Acho que o André tem mais contexto aí, ele pode espalhar para vocês depois lá naquela tela de liberação.  
**Renato Filippelli:** não.  
**Guilherme Malinski:** S, na verdade, é a tela de emissão, né? Uma vez que a tela de emissão ela tá pronta para gerar um contrato, eu vou solicitar a geração de contrato via contrax. Ele vai ter que aguardar, caso tenha algum alerta na LAP de que tem um IQ externo, o envio desse doc ID na LAP. Só que eu não sei se é contracts que vai ter que ouvir esses eventos.  
**André Nery:** Isto na geração de  
**Guilherme Malinski:** Quer ver? Ó, deixa eu abrir o MDO aqui. Vai ficar mais legal da gente ver, ó. Aí depois a gente desenha lá lá em contrax o Renato falou para ficar bem mais claro.  
**André Nery:** contrato.  
**Guilherme Malinski:** Aí a gente compartilha. Deixa eu abrir o MDO aqui.  
   
 

### 00:19:35

   
**Guilherme Malinski:** Vai ficar bem mais fácil. Pera aí. Pera aí que minha VPN caiu. Mano, a VPN de vocês demora muito para abrir também. A minha demora um minuto quase para abrir. É inacreditável.  
**André Nery:** A minha demora muito para subir e é muito rápido para cair.  
**Guilherme Malinski:** É isso aí. Boa. Eu ten um link aí. Boa pegar aqui. Tá 89. Calma aí. Eu ten que ver como que a gente vai fazer esse encontrox lá, porque se no banquinho não tem essa função de esperar, tem que fazer um gato lá. Oi. Eu logar aqui. Compartilhar a tela aqui.  
**Ronaldo Dias:** A gente vai ter que represar em controx de alguma forma,  
**Guilherme Malinski:** É,  
**Ronaldo Dias:** hein?  
**Guilherme Malinski:** vai ter que ser isso. Mas, ó, resumindo tudo aqui. Hoje quando tem um IQ externo, eles identificam lá pela política. Eles vêm aqui no campo de IQ, se está quitado ou não, informa que não. Tipo de Q externo responsável pelação, vai ser a gente aqui. E aí o valor do equilíbrio, então sei lá, 10.000 aí de financiamento que falta pagar.  
   
 

### 00:21:17

   
**Guilherme Malinski:** Beleza? Uma vez que salva essas informações aqui, o cliente gera um, o analista de formalização gera um contrato para esse cliente. Esse contrato é enviado lá pro cliente assinar. Uma vez que ele assina, essa tela aqui muda. Uma vez que o cliente assina essa tela aqui, ela vai mudar. E vai aparecer apenas um botãozinho aqui embaixo. Eu acho que é solicitar o pagamento. Durante esse momento. Faz um refluxo pro time comercial. solicitar o boleto para quitação desse dessa dívida ali. O cliente envia, anexa aqui. Uma vez que ele anexa, a gente tá pronto para solicitar o pagamento. Aí o time de formalização usa as planilhas deles lá para enviar esse boleto externo pro time de PSP pegar e poder quitar.  
**Henrique Luiz Sousa:** Uma dúvida. Não faria sentido a gente eh após a assinatura do contrato pelo cliente eh já exibiu uma tela solicitando o boleto para quitação do IQ. Pensando na experiência do componente ali de contracts, né? Ele assinou. Aí a próxima etapa, quando ele tem o IK, a gente já pediu para ele fazer o o upload desse arquivo e a gente já salva em  
   
 

### 00:22:30

   
**Renato Filippelli:** Ok.  
**Henrique Luiz Sousa:** documents e atualiza na láp o nosso próprio componente.  
**Guilherme Malinski:** O o problema é que para esteira antiga isso aqui que é tudo fora do  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** autoserviço,  
**Ronaldo Dias:** É,  
**Guilherme Malinski:** é com o consultor no WhatsApp.  
**Ronaldo Dias:** acho que para esteira nova acho que vai ser,  
**Henrique Luiz Sousa:** E é,  
**Ronaldo Dias:** deve ser isso que a gente deve fazer,  
**Guilherme Malinski:** Vai ter que ser assim,  
**Ronaldo Dias:** tá?  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** né?  
**Ronaldo Dias:** Mas prig não  
**Henrique Luiz Sousa:** Pra antiga não vai funcionar, né?  
**Guilherme Malinski:** Isso.  
**Henrique Luiz Sousa:** Mas a antiga ela tem o componente lá de que ele que que a  
**Ronaldo Dias:** riste  
**Henrique Luiz Sousa:** parte dela que faz a assinatura, né?  
**Guilherme Malinski:** Tem, mas é tudo de alto.  
**Renato Filippelli:** Ja.  
**Guilherme Malinski:** Eles não usam nada de  
**Henrique Luiz Sousa:** É tudo. Tá, entendi.  
**Guilherme Malinski:** complexo  
**Henrique Luiz Sousa:** Mas ainda assim eles poderiam usar o micro, o esse microfone front end para solicitar o boleto na experiência deles, né?  
**Guilherme Malinski:** aqui.  
**Henrique Luiz Sousa:** Adicionaria esse componente,  
**Guilherme Malinski:** muda.  
**Henrique Luiz Sousa:** é que o componente não tá não tá nem existe,  
   
 

### 00:23:15

   
**Renato Filippelli:** О.  
**Henrique Luiz Sousa:** né?  
**Ronaldo Dias:** ainda.  
**Henrique Luiz Sousa:** Mas se teoricamente existisse poderia adicionar na experiência e já usar isso,  
**Guilherme Malinski:** Eh,  
**Ronaldo Dias:** M.  
**Henrique Luiz Sousa:** né?  
**Guilherme Malinski:** e mudaria muito o fluxo, porque hoje o cliente ele tá direto no WhatsApp com o consultor. A gente teria que ter um alinhamento com o time comercial para enviar um link pro cliente abrir o site e enviar o boleto.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Ia ser um, acho que ia demorar muito,  
**Henrique Luiz Sousa:** É,  
**Guilherme Malinski:** mas não,  
**Henrique Luiz Sousa:** mas ele não assina em tela já.  
**Guilherme Malinski:** ele assina no WhatsApp o contrato ou VSMS.  
**Henrique Luiz Sousa:** Ah, tá. Não que me lembro.  
**Guilherme Malinski:** Hoje é VSMS,  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** se eu não me engano. Hoje tá VSMS.  
**Henrique Luiz Sousa:** Tá. É, não, não funcionaria. Então,  
**Guilherme Malinski:** É, e já não abre lá.  
**Henrique Luiz Sousa:** p\*\*\*\*,  
**Guilherme Malinski:** Depois que ele já cai com o consultor, ele esquece o site. Hoje é essa esteira,  
**Henrique Luiz Sousa:** tá  
   
 

### 00:23:54

   
**Guilherme Malinski:** tá? Então eu acho que a gente vai ter que represar isso daí em cont mesmo, que é o que o Ronaldo e vocês falaram mesmo.  
**Henrique Luiz Sousa:** bem.  
**Guilherme Malinski:** A gente vai ter que de alguma forma aguardar alguma coisa. Aí eu não sei o que a gente tem que desenhar lá para fazer uma sugestão. Não sei se a gente aguarda um evento de alta falando que agora tem um IQ externo que pode solicitar o pagamento. Não sei. Faço ideia de como que é. Mas a gente vai ter que represar porque paraa nova arquitetura isso vai ter que acontecer. Uma vez que o cliente assina, eu vou pedir o boleto de Q para quitar e aí eu posso mandar isso pro banquinho.  
**André Nery:** Boa. Então isso mudaria o fluxo de como tá a experiência de BSP Complex MDO, né? Então teria que então de solicitar pagamento para todos os leads  
**Guilherme Malinski:** mudaria isso pro perfil ouro  
**André Nery:** ali. Isso impacta até o perfil ouro também, se eu não me engano.  
**Guilherme Malinski:** não precisaria porque ele já não tem que aí a gente não tem que aguardar essa informação, não precisa mudar esse fluxo, tá? Uma vez que tá aprovado em todos os critérios da política,  
   
 

### 00:24:49

   
**André Nery:** Uhum.  
**Guilherme Malinski:** é aquele gatilho todo. Agora, pro que não tá aprovado na política, que é o gatilho que chama geração de contrato em BSP Contrax, a gente faz esse fluxo novo. Fluxo novo assim, né? reaproveita tudo que tem hoje acionando o cont. A gente, eu acho que não, acho que acho que nem tem tanto, acho que esse nem é o principal problema para para pensar, é mais salvar os dados na lap e o represamento lá em contatem os end points, não sei,  
**André Nery:** É, eu acho que vai ter um ajuste no MDO, né? Porque acho que foi mudada a experiência por conta de BSP Contracts. Aí só de como tava MDO ali,  
**Guilherme Malinski:** mas o que não é  
**André Nery:** foi estruturada para BSP  
**Guilherme Malinski:** perfil ouro mantém igual a MDO.  
**André Nery:** Contracts.  
**Guilherme Malinski:** Então, dá para reaproveitar, entendeu? Eu acho que não, obviamente vai ter esse ajuste para chamar, mas acho que dá para reaproveitar quase toda a tela que tem do que não passar por cont hoje.  
**André Nery:** Boa, fechou.  
**Aurelio Saraiva:** Tá? Eh,  
   
 

### 00:25:50

   
**André Nery:** Да.  
**Aurelio Saraiva:** queria comentar que assim, a gente pode eh todo esse fluxo de represamento, liberação aí, né? a gente pode, por mais que a esteira antiga não está utilizando uma série de orquestrador tudo mais aí, né, a gente consegue usar a estrutura de step para isso, sabe? Então,  
**Guilherme Malinski:** Так.  
**Aurelio Saraiva:** eh, algumas steps elas não vão ser orquestradas pelo pelo orquestrador, nem na esteira nova, nem na esteira antiga. Tudo que acontece depois do contract, né, não vai pro pro orquestrador, né, mas eh a gente tem registrado essas steps aí na na LAP, correto, né? Renato, tipo, a medida que essas coisas acontecem lá,  
**Renato Filippelli:** Mhm.  
**Aurelio Saraiva:** né? Eh, então, eh, essas a gente pode continuar utilizando essa essa estrutura, né? Então, em algum momento vai ter ali uma tarefa humana, né,  
**Henrique Luiz Sousa:** Sì.  
**Aurelio Saraiva:** de backoffice, talvez, né, eh, que foi criada eh logo após ação via BSP Contract,  
**Renato Filippelli:** P  
**Aurelio Saraiva:** mas quem dá ela como concluída, né, algum processo da esteira antiga. Então, o processo da esteira antiga, sei lá, esse botãozinho liberar pagamento, sabe?  
   
 

### 00:26:57

   
**Aurelio Saraiva:** Ele pode ser essa etapa que bate na lap, né, e conclui aquela aquela tarefa, né, ou aquela step. Eh, e aí BSP Contract escuta essas alterações, quando liberar, ela segue o fluxo, né? Eh, e esse step é auditado, a gente sabe quem apertou o botão todo o processo, então dá para daria para ser o utilizado como uma marcamada também aí, tá? Ou seja, a gente deixa um pouco mais próximo já da da estrutura nova, reaproveita bastante  
**Guilherme Malinski:** Top. Então, eu gosto mais da step que fica mais visível como que a gente resolve esse problema,  
**Aurelio Saraiva:** coisa.  
**Guilherme Malinski:** né? Então, uma vez que eu tenho o contract generation concluído, a gente sabe que foi gerado o contrato. Uma vez que eu tenho o signates concluído também, que aqui o cliente assinou, eu vou ter que ter uma step pending. Quando ele alertar que tem IQ, então vou ter que ter um pending document IQ. Concluiu esse IQ, ele fica pronto para chamar a step dement desenvolv, sei lá, não lembro o nome da step em inglês que vocês botaram o nome lá, mas essa aí. Aí a gente fica pronto para poder chamar o pagamento desse contrato lá no banquinho já enviando todos os dados.  
   
 

### 00:28:18

   
**Renato Filippelli:** Não faz sentido. Para mim, na verdade, o MDO que vai precisar entender, gravar esse step concluído, né? E da SP cont reagir a atualização do step da  
**Guilherme Malinski:** Isso.  
**Renato Filippelli:** LP.  
**Guilherme Malinski:** Faz sentido ou não?  
**Aurelio Saraiva:** Sim,  
**Guilherme Malinski:** Não entendi o que você falou. Faz ou não? Ah, tá  
**Aurelio Saraiva:** é, faz sentido, né? E e uma outra coisa que talvez eh faça sentido também é que  
**Guilherme Malinski:** boa.  
**Aurelio Saraiva:** eh o processo de pagamento, tá, do dos ZQ, né, eh poderia ser um poderia ser uma tarefa também ali que a gente possa delegar também, né, que em algum lugar a gente vai ter que exibir essas informações para concluir, né,  
**Guilherme Malinski:** É,  
**Aurelio Saraiva:** exibir todos os boletos para pagaria.  
**Guilherme Malinski:** sim.  
**Aurelio Saraiva:** Que onde que a gente vai exibir todos os boletos papagaio? Sei lá, tem que pensar ali, né?  
**Guilherme Malinski:** É,  
**Aurelio Saraiva:** Mas seria uma opção. Eu preciso ir para para outra, tá gente?  
**Guilherme Malinski:** fechou.  
   
 

### 00:29:09

   
**Guilherme Malinski:** Não, beleza.  
**Aurelio Saraiva:** Pode ir aí.  
**Guilherme Malinski:** Vamos desenhar aqui, a gente faz um retorno aí, tá bom?  
**Aurelio Saraiva:** Valeu,  
**André Nery:** Boa. A dúvida é que eh o core vai vai agora vai esperar, né? Ter esse vai ter solicitado pagamento, tá sendo tudo mais. A gente vai habilitar para solicitar o pagamento. Nessa aí que ele colocou o o débito de IQ. Vamos persistir na LAP novamente o valor de Q e o document ID, né?  
**Renato Filippelli:** Isso.  
**André Nery:** Boa. Porque também acho que vai ser mais uma perninha, porque eu acho que o core não persiste esse document ID e eu acho o dos cas também não  
**Renato Filippelli:** Uhum.  
**André Nery:** manda para  
**Renato Filippelli:** É,  
**André Nery:** documents.  
**Renato Filippelli:** teria que teria que salvar na LAP essas informações, na verdade, integrar com document, salvar na no recurso de débitos da Lapcluir o  
**André Nery:** Uhum.  
**Renato Filippelli:** step.  
**André Nery:** Fechou. Isso a gente não chamaria nenhuma request,  
**Ronaldo Dias:** Eu  
**André Nery:** completaríamos o step de o efeito que a gente emitiria para completar essa parte, né, de documents de quê?  
**Renato Filippelli:** É, é um post no, na low application steps com o tipo do step e o status  
   
 

### 00:30:20

   
**André Nery:** Ah, boa, fechou.  
**Renato Filippelli:** concluído.  
**André Nery:** Beleza.  
**Ronaldo Dias:** tô só pensando num ponto aqui, não sei se pode dar ruim de alguma coisa. Quando a gente chama contro para gerar um contrato, a gente gera com base numa versão específica da LAP. Se a gente tá fazendo uma atualização nela para colocar o o documento, a gente tá gerando uma versão nova,  
**Renato Filippelli:** Não é um recurso à parte.  
**Ronaldo Dias:** certo?  
**Renato Filippelli:** Débito tá fora da da versão do LAP.  
**Ronaldo Dias:** Ah, então perfeito. Então esquece aqui que o meu medo era ter um descasamento, né? Tipo, subiu em teoria, se modificasse subiria uma versão. A gente poderia até assumir essa versão nova, mas o contrato que o cliente assinou era uma versão diferente e vai que subiu junto nessa mudança de versão alguma outra mudança eh que não era desejável aí, né? Mas  
**Renato Filippelli:** se mudar alguma condição,  
**Ronaldo Dias:** beleza.  
**Renato Filippelli:** o recurso principal da Lap é condição, data, nome, pessoa, tal. Isso se mudar de fato, muda a versão da LAAP.  
**Ronaldo Dias:** Uhum.  
**Renato Filippelli:** Mas esse recurso que a gente criou de débitos, não, nem de steps, ele não conversa com a versão da  
**André Nery:** E hoje no MDO,  
   
 

### 00:31:29

   
**Renato Filippelli:** LAP.  
**André Nery:** quando a gente gera o contrato, a gente trava a ficha. A ficha não é atualizada.  
**Ronaldo Dias:** Perfeito.  
**André Nery:** Então, acho que só seria ele postar ali no documents ou no na aba de documento e solicitar o pagamento.  
**Guilherme Malinski:** Isso aqui teria que tá liberado, pegado daqui esse doc ID e salvar na lápis. Aqui já estaria salvo a informação antes de do contrato.  
**Ronaldo Dias:** Boa.  
**Guilherme Malinski:** É isso aí.  
**Ronaldo Dias:** É, mas André em alta é desse jeito. No restante não não é desse jeito aí não. Não trava a ficha não.  
**Guilherme Malinski:** É,  
**Ronaldo Dias:** Não existe essa feature de travar ficha. Provavelmente isso aí foi criado porque rolou problema em algum momento para ter um guardio.  
**Guilherme Malinski:** essa parada é antiga aqui também,  
**Ronaldo Dias:** É porque deu ruim de uma hora.  
**Guilherme Malinski:** né? Muita gente trabalhando junto na mesma ficha às vezes, né? Sei lá.  
**Ronaldo Dias:** Eh,  
**Guilherme Malinski:** Aqui tem muita gente que mexe na mesma ficha. Stop. Beleza. Eu vou eu vou chamar daí o Natão,  
**Ronaldo Dias:** bora.  
**Guilherme Malinski:** Renato, Henrique lá, o time de conts pra gente desenhar aqui e tal, o que que precisa fazer. Aí só uma dúvida, a step, ela é responsabilidade de alta ou é de contrax? Só pra gente prever  
**Ronaldo Dias:** Hum.  
**Guilherme Malinski:** isso,  
**Ronaldo Dias:** Nenhum dos dois. Na verdade, ela ela é da Lap, mas ela é ela acho que vale um combinado com orquestração e plantação, mas o Renato tá lá que ele faz a ponte,  
**Guilherme Malinski:** tá?  
**Ronaldo Dias:** mas ela é a para criar um step novo, a gente não precisa passar por por ninguém necessariamente,  
**Guilherme Malinski:** Tá  
**Ronaldo Dias:** tá?  
**Renato Filippelli:** É,  
**Guilherme Malinski:** bom.  
**Renato Filippelli:** acho que mais contract definir qual que vai ser o step específico para controlar isso e a gente repassar para para esteira atual.  
**Guilherme Malinski:** Beleza, tá bom. Fechado.  
**André Nery:** Fechou.  
**Guilherme Malinski:** Belê.  
**Ronaldo Dias:** Valeu,  
**Guilherme Malinski:** Valeu então galera,  
**Ronaldo Dias:** galera.  
**Guilherme Malinski:** estamos junto  
**Anderson Goncalves Alves:** Valeu, gente.  
   
 

### A transcrição foi encerrada após 00:33:17

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
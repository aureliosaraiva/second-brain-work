# ð Anotações  

 2 de jul. de 2025

## User Account \<\> Collection

Convidados [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com) [Pedro Correia](mailto:pedro.correia@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Cezar Gabriel Heinen Zaleski](mailto:cezar.zaleski@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Victor Barros Maciel](mailto:victor.maciel@creditas.com)

Anexos [User Account \<\> Collection](https://www.google.com/calendar/event?eid=NW1wcDdlNW81ZmcwaDlkNDA4djFkNTY1OGcgcGVkcm8uY29ycmVpYUBjcmVkaXRhcy5jb20) [Kickoff :: User Account \<\> Collection - 2025/06/24 09:01 GMT-03:00 - Notes by Gemini](https://docs.google.com/document/d/1BH4PIvwJXfQ6-Fs_p-b7eAyI2vQEp9UDT3vE8VeFUpA/edit?usp=meet_tnfm_calendar) 

Registros da reunião [Transcrição](?tab=t.3ua6dxrdsg1w) 

  

### Resumo

Andrew Edberg apresentou um documento sobre mapeamento de integrações com dados de PII, detalhando serviços como Negotiation Synchronizer, serviço de negativação, NPI e Green Care, e como eles reagem a eventos e consultam dados, com fluxos que abrangem eventos de pagamento e novos contratos, e a equipe "resolution ops", sob a gestão de Jean e Viv, monitora e trata erros de negativação. Aurelio Saraiva, Pedro Correia, André Paz, Valdeli Moscatelli, Daniely Luz Santos, Eduardo Costa, Henrique Luiz Sousa e Cezar Gabriel Heinen Zaleski participaram da discussão sobre a confiabilidade dos dados, versões de Person, gerenciamento de erros e a separação de dados de "birô" dos dados fornecidos pelo cliente, com Pedro Correia sugerindo que dados de "birô" devem ir para o MDM e não para "Person". Os principais pontos incluíram o desafio de transição entre Person V1 e V2 devido a produtos legados e a confusão de identidade da pessoa, os problemas de referência cadastral e a imutabilidade do CPF, e as medidas protetivas adotadas pelas equipes, como a criação de "bolhas de dados", para mitigar a mistura de informações de "leads" com dados reais de clientes e a representação incorreta de veículos pelo mesmo "asset ID".

### Detalhes

  - **Mapeamento de Integrações e Dados de PII** Andrew Edberg apresentou um documento compilando discussões e apontamentos para mapear integrações com dados de PII, eventos relacionados a "person" em "collection", dados utilizados, identificadores cadastrais, status históricos e informações de renda. Eles utilizam um Miro para consolidar as aplicações e serviços em "collection" que se relacionam com "person".
  - **Serviço Negotiation Synchronizer** Andrew Edberg detalhou o serviço Negotiation Synchronizer, que realiza "gets" em "person" para "onboardings" de contratos no Ecoopera. Este serviço é "stateless", apenas mapeando informações como nome completo, documento, nome social e dados de contato sem guardar histórico. Pedro Correia questionou como a versão de "person" chega a eles, e Andrew Edberg esclareceu que eles não usam versionamento, mas coletam sempre a última versão dos dados ([00:01:28](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.3r7sxhxygapk)).
  - **Reação a Eventos e Consulta de Dados** Andrew Edberg explicou que o Negotiation Synchronizer reage a eventos de "Lowa", varrendo processos para obter o "person ID" e realizar consultas para clientes. Este fluxo abrange eventos de pagamento e novos contratos em atraso, buscando informações de contrato e pessoa em diversos serviços ([00:02:52](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.meqg5wwx9vq5)).
  - **Serviço de Negativação** Andrew Edberg apresentou o serviço de negativação, responsável por fluxos de negativação e exclusão de negativação para Creditas, que considera dados financeiros do cliente para segmentação em birôs como Serasa e BVS. Eles utilizam informações adicionais como endereço e CPF completo para cumprir os requisitos dos birôs, exceto a informação de renda que não é repassada ([00:04:10](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.c838xyo2smc1)). Andrew Edberg confirmou que este serviço armazena dados, e em caso de adimplência, um arquivo de exclusão é enviado com base nos dados que foram utilizados no momento da negativação ([00:05:36](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.lq2qfu3ywh64)).
  - **Gerenciamento de Erros de Negativação** Andrew Edberg mencionou a existência de um dashboard para o serviço de negativação que expõe erros como dados faltantes ou incorretos. A equipe de "resolution ops", sob a gestão de Jean e Viv, monitora e trata esses dados diariamente ([00:07:01](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.obsia0hfa2dx)).
  - **Problemas com Versão de Dados e Fallback** Aurelio Saraiva levantou a questão da confiabilidade dos dados em "collection" devido à coleta da última versão, que pode ter sido alterada por uma BU ou estar vazia ([00:07:01](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.obsia0hfa2dx)). Andrew Edberg explicou que o Negotiation Sync lida com esses erros através de um "fallback" que busca a versão de "service" quando a versão de "person" está incompleta ou vazia ([00:08:19](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.c8zapq8f8ijj)).
  - **Serviço NPI e Emissão de Boletos** Andrew Edberg descreveu o serviço NPI, que opera de forma similar ao Negotiation Sync, mas trabalha com benefícios legados e usa dados do Dexter para emissão de boletos ([00:09:14](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.2d4ivjkjehjn)). Eles não reaproveitam dados históricos de negativação, sempre utilizando os dados mais recentes ([00:05:36](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.lq2qfu3ywh64)). Houve casos de boletos emitidos com nomes incorretos devido ao "invoice" não guardar a versão, mas a orquestração de dados e validação com Dexter resolveu o problema ([00:10:16](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.8l03htu2wkyb)).
  - **Green Care e Desalinhamento de Dados** Andrew Edberg explicou que o Green Care permite a edição de informações do cliente por usuários da operação, mas o serviço de cobrança não o utiliza. Ele mencionou problemas de precedência e discrepâncias no formato de endereços no CRM, que muitas vezes resultam em erros ([00:11:35](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.f1tf0k24ofoe)). André Paz acrescentou que o Green Care edita dados no "debitor" de "servicing", e um processo tenta sincronizar de volta com "person", mas falhas nessa integração podem levar ao desalinhamento dos dados entre "servicing" e "person" ([00:21:14](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.pcv03t1y5cda)).
  - **Demand e Collections Platform** Andrew Edberg comentou sobre o serviço "demand", que classifica clientes para atendimento com base em score, embora seja pouco utilizado atualmente e esteja planejado para ser descontinuado. Ele afirmou que a "Collections Platform" já utiliza "Person V2" sem problemas, exceto por uma inconsistência no tipo de contato (account vs. personal) ([00:13:18](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.tyoiucfvproi)).
  - **Direcionamento dos Dados de Cobrança** Andrew Edberg esclareceu que a maioria dos dados coletados pelos serviços como Negotiation Synchronizer, NPI e Collections Platform são direcionados para o Recupera e a operação de cobrança. Aurelio Saraiva e Andrew Edberg confirmaram que o fluxo para o Recupera é unidirecional, sem retorno de alterações ([00:16:08](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.qti2gdu24b42)).
  - **Endereços Secundários e Informações de Retomada** Andrew Edberg e Valdeli Moscatelli discutiram a existência de endereços secundários no Recupera para localização de veículos, que não impactam o endereço primário e não são replicados para os sistemas internos ([00:17:34](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.v8m58voektbl)). André Paz acrescentou que havia uma integração com PipeFi para manter o endereço do veículo em "colateral", e mencionou problemas de seguro relacionados à discrepância entre o endereço do cliente e o da garantia. Cezar Gabriel Heinen Zaleski questionou a categorização de múltiplos endereços ([00:18:55](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.f4zgwrg887zn)).
  - **Confiabilidade e Validação dos Dados** Pedro Correia indagou sobre a confiabilidade dos dados nos cinco serviços relacionados a pessoas ([00:22:24](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.vw1ssrkn3p5r)). Valdeli Moscatelli e Andrew Edberg afirmaram que não há validação direta dos dados, exceto pela guarda da versão de "person" em alguns casos. André Paz explicou que a validação ocorre em caso de dados obrigatórios ausentes, acionando um "fallback" para buscar o dado do "debitor" ou "servicing", que é uma base mais trabalhada para garantir dados completos ([00:23:29](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.u8vekpb0ouuc)).
  - **Fonte de Dados Confiável e Atualizações** Daniely Luz Santos questionou a confiabilidade dos dados quando um dado obrigatório não está preenchido, sendo buscado em "service" em vez de uma versão confiável de "person". Andrew Edberg e Daniely Luz Santos concordaram que "service" é considerado o guardião dos dados para emissão de boletos, pois mantém uma versão que "funciona" ([00:24:56](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.m4rw372opeoq)). Eduardo Costa e André Paz esclareceram que as atualizações em "service" são feitas por um time específico de "resolution ops", não por consultores em geral ([00:26:41](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.q080vx4ho57q)).
  - **Cenários de Processamento em Massa** Aurelio Saraiva perguntou se, similar ao "Funding", haveria necessidade de dados locais para processamento em massa em "Collections" ([00:27:38](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.cucwyy5odhoi)). André Paz respondeu que "Servicing" tem uma dependência similar devido aos "knabs" e que "Collection" joga os dados para o CRM. Andrew Edberg esclareceu que o NPI não salva dados, e o Recupera, sendo uma plataforma fechada, guarda dados ali ([00:28:50](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.mkgeyrve5das)).
  - **Sincronização de Dados e Enriquecimento** Daniely Luz Santos e Pedro Correia debateram a replicação de dados para o Recupera, com Andrew Edberg confirmando que os dados de "collection" são uma réplica para essa finalidade. Aurelio Saraiva e Andrew Edberg concordaram que uma versão única de "person" permitiria o envio direto ao Recupera, facilitando edições via "backoffice" de "person" ([00:32:19](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.28hrlk987wee)). Pedro Correia sugeriu adicionar no diagrama uma indicação de dados adicionados manualmente ou por sistema no Recupera, o que Daniely Luz Santos chamou de "enriquecimento" ([00:37:29](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.p0asrfvsxk0d)).
  - **Separação de Dados de Birô e Dados Fornecidos pelo Cliente** Pedro Correia e Valdeli Moscatelli discutiram a separação de dados de "birô" e dados fornecidos pelo cliente, com Pedro Correia argumentando que os dados de "birô" (como endereço de veículo) devem ir para o MDM e não para "Person", que deve conter apenas dados transacionais para contato e contrato ([00:38:26](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.ym6dcnnyblh2)) ([00:40:15](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.8vzcysz9gjmw)). André Paz reforçou a necessidade de manter separados os dados fornecidos pelo cliente dos dados descobertos de outras fontes, devido à sua importância para todos os fluxos ([00:41:13](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.4otbi2sedws5)).
  - **MDM e Campanhas de Cobrança** Daniely Luz Santos informou sobre a iniciativa no MDM para coletar dados do Recupera para fins de cobrança e campanhas de WhatsApp ([00:41:13](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.4otbi2sedws5)). Ela destacou que o enriquecimento no MDM será apenas para cobrança, e a origem dos dados será filtrada para não impactar campanhas de marketing. Pedro Correia sugeriu que esses dados poderiam ser usados para análise de crédito. Daniely Luz Santos mencionou discussões com o time de cobrança e o Danilo GPM sobre a viabilidade técnica de ingestão desses dados ([00:42:38](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.lmcf09i1h850)).
  - **Integração com Person V2 e Legado** Aurelio Saraiva discutiu a migração para Person V2, propondo que "servicing" apenas escute eventos de Person para manter os dados atualizados, em vez de escrever neles ([00:47:20](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.5snreiur45a1)). André Paz ressaltou a dificuldade de transição devido aos produtos legados que ainda utilizam Person V1, o que poderia gerar complexidade para "servicing" ([00:53:12](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.6k7slj4abz74)). Andrew
  - **Discussão sobre Person V1 e V2** Pedro Correia iniciou a discussão sobre a transição de V1 para V2, expressando que o fluxo de dados seria o mesmo para coleções e fins. No entanto, André Paz levantou a preocupação de que novos contratos poderiam causar perda de identidade da pessoa, resultando em duplicação de cadastros ([00:59:17](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.7ugyyl7tbp0j)).
  - **Problemas de Referência Cadastral** André Paz explicou que a Auto envia referências cadastrais de V1 que precisam ser correspondidas com V2, o que gera um problema de sobreposição e perda de noção de identidade da pessoa ([01:00:13](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.x92yjywny8mr)). Aurelio Saraiva expressou sua confusão inicial sobre a questão, mas André Paz detalhou que diferentes versões do mesmo ID de pessoa (Person ID) podem conter dados de indivíduos completamente distintos, um problema já enfrentado com Person V1 ([01:01:15](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.lanb2n2w2q8q)).
  - **Imutabilidade do CPF** André Paz afirmou que o CPF da pessoa também muda nessas referências, o que Aurelio Saraiva contestou, defendendo que o CPF dentro de 'person' é imutável. André Paz, no entanto, reforçou que a equipe já enfrentou problemas com a mudança de CPF em versões de dados cadastrais ([01:03:26](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.pmc3tmea7pwy)).
  - **Histórico de Problemas com Dados Cadastrais** Henrique Luiz Sousa questionou se os casos de problemas com CPF eram recentes ou históricos ([01:03:26](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.pmc3tmea7pwy)). André Paz esclareceu que são problemas históricos, que levaram a adoção de medidas protetivas, e que se estenderam também a dados de veículos (asset), onde o mesmo ID de asset modelava veículos diferentes em contratos distintos ([01:04:35](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.uihgkehsxvex)).
  - **Medidas Protetivas e Impactos** Daniely Luz Santos e Valdeli Moscatelli complementaram, explicando que as equipes criaram "bolhas de dados" para mitigar esses impactos, pois o sistema misturava informações de "leads" com dados reais de clientes que assinaram contratos ([01:04:35](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.uihgkehsxvex)). Valdeli Moscatelli descreveu casos extremos onde o mesmo "asset ID" chegava a representar veículos completamente diferentes em diversos contratos, o que gerou muito trabalho para identificar as versões corretas ([01:05:47](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.sgr0e83pkfm0)) ([01:07:42](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.xj9ozkr2y9oe)). Andrew Edberg reforçou que, em um caso de "asset", precisaram excluir e recriar o banco de produção várias vezes ([01:08:55](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.rcmbdlonaue4)).
  - **Próximos Passos e Agendamento** Pedro Correia propôs que a próxima conversa se concentrasse na "borda" entre "person" e "onboard". Daniely Luz Santos sugeriu antecipar a reunião para a próxima quarta-feira, uma vez que André Paz estaria de férias em 15 dias, e a agenda foi ajustada para que a reunião ocorra na semana seguinte ([01:09:42](https://docs.google.com/document/d/1uKjZkbKvwYzlSw__eT2jKikH-r-1YF_FeGjumJtDrt0/edit?ouid=108913238464406425154#heading=h.azmamivx229c)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=UI1okziuAVoqzQ63FRfoDxIWOAIIigIgABgFCA)

# ð Transcrição  

 2 de jul. de 2025

## User Account \<\> Collection - Transcrição

### 00:00:00

   
**Andrew Edberg:** Mas resumindo, né, eu copilei aqui nesse documento tudo aquilo que a gente tinha discutido e que o Pedro tinha colocado lá no lá no canal e e os apontamentos do Aurélio também. E aí eu acho que tá compilando aqui o que a gente precisa fazer inicialmente, tá? Então, mapeiar ali as integrações que a gente tem com dados de PII, eh, os eventos e triggers relacionados a person que a gente tem aqui em collection, os dados utilizados, identificadores cadastrais, status históricos, informação de renda também a gente usa, né, olhando ali pros diretos e indiretos e de que forma esses dados consomem, né, esses dados sensíveis aí, impacto técnico e o que que a gente já tem em collection. olhando para V2. Aí ao longo da semana um Miro foi construído aqui em cima disso, né, dessas requisições, uma parte dele que eu acabei de perder o link, já peguei de  
**Pedro Correia:** consegue  
**Andrew Edberg:** novo, vou  
**Pedro Correia:** mandar  
**Andrew Edberg:** colocar,  
**Pedro Correia:** pra  
**Andrew Edberg:** tô mandando aqui no chat. Aí, esse Miro aqui eu vou eu vou consolidar isso aqui, tá? Porque aqui a gente foi em cima das aplicações de fato, né?  
   
 

### 00:01:28

   
**Andrew Edberg:** Então aqui é o grupo de todo de todos os nossos serviços aqui em parte os principais que a gente usa aqui em collection, né? Que que olha ali para personal. Então, começando pelo pelo primeiro, que eu acho que essa é a ordem mais correta também, a gente tem um serviço aqui chamado Negotiation Synchronizer, que faz um get lá em person para fazer os onboardings dos nossos contratos pro Ecoopera. Ele é um serviço stateless, ele não guarda informação, ele só passa pra frente, né? Então ele mapeia aqui algumas informações importantes, nome completo, documento, nome social, dados de contato, né? Então isso aqui é importante para para mandar lá os contratos pro recupera, né, aqui dentro. Então a gente ele mesmo que ele não guarda nenhum tipo de formação ou histórico. O ali, Pedro.  
**Pedro Correia:** Deixa eu já perguntar, tirar uma dúvida. Como que chega eh o a versão do de person para vocês? Ele chega uma person e um um versionamento. Como que funciona isso? M.  
**Andrew Edberg:** Aqui nesse fluxo não, a gente não olha pra versão, tá? Foi até um um dos apontamentos do Aurélio lá atrás que o correto seria nós guardarmos a versão. A gente não guarda a versão de Poison aqui em collection.  
   
 

### 00:02:52

   
**Andrew Edberg:** A gente  
**Pedro Correia:** Não, pera  
**Andrew Edberg:** reage,  
**Pedro Correia:** aí, deixa eu ver se eu entendi. Então, vocês recebem esses dados ou vocês coletam os dados dentro de Perso?  
**Andrew Edberg:** a gente coleta esses dados, a gente só faz consulta, a  
**Eduardo Costa:** É,  
**Andrew Edberg:** gente  
**Eduardo Costa:** vocês  
**Andrew Edberg:** faz  
**Eduardo Costa:** olham  
**Pedro Correia:** Eh,  
**Eduardo Costa:** paraa última versão, né?  
**Andrew Edberg:** isso, a gente olha pra última  
**Pedro Correia:** perfeito.  
**Andrew Edberg:** versão. A gente só coleta  
**Pedro Correia:** Da onde  
**Andrew Edberg:** esses  
**Pedro Correia:** que  
**Andrew Edberg:** dados.  
**Pedro Correia:** vem? E da onde que vem esse esse pa?  
**Eduardo Costa:** Qual que é o trigger para entrar  
**Pedro Correia:** Isso.  
**Eduardo Costa:** nesse processo de sincronização?  
**Andrew Edberg:** Ah, é porque a gente pega, a gente reage aos eventos de Lowa, né? E aí a gente vai a partir dos eventos de low ver, a gente vai fazendo, vai varrendo aí todos os os processos e aí a gente chega no person ID para fazer a consulta lá do impor desse cliente. Esse carinho é que ele reage ao evento de long verd, né? Então, todos os os fluxos ali de pagamento, evento de pagamento e evento de de novos contratos em atraso, todo esse processo aqui, ele tem todo uma estrutura que ele vai varrendo todos os serviços em busca das informações pertinentes do contrato do cliente e da pessoa.  
   
 

### 00:04:10

   
**Andrew Edberg:** Aí na sequência, esse carinha aqui se comporta de uma maneira bem parecida, né? que é o negotiation. Esse aqui é um outro serviço responsável pelo fluxo de negativação, exclusão de negativação da da Creditas aqui, né, do nosso lado. Ele fica aqui. Então, hoje ele olha para todas as BIOS. Eh, e aqui ele já tem algumas informações adicionais, como, por exemplo, dados financeiros do cliente. Por que dados financeiros do cliente, né? Eh, para auto existe uma segmentação e aí foi até feito um teste, acho que tem três testes ainda ativos, né, Víor, em relação a esse cara aqui que usa esses dados eh financeiros. Então, a gente fez um teste lá baseado na numa classificação de renda, ele vai para um birô ou ele vai para outro. E aqui, caso a gente tá falando de eh Serasa e BVS. Então, para determinado tipo de renda, em um determinado momento de atraso, esse cliente vai ser negativado no biror X ou esse cliente vai ser negativado no birô Y. Então, a medida que o tempo vai passando. E aí o layout do perfil, do perfim pro RID da Serasa, né, e  
**Aurelio Saraiva:** เฮ  
**Andrew Edberg:** da BVS, eles exigem dados mais complementares, endereço, CP, dado tudo completo, né?  
   
 

### 00:05:36

   
**Andrew Edberg:** exceto a informação de renda que não passa para frente. Então esse aqui é um outro serviço nosso que também reageento de longue, né? Aqui o  
**Pedro Correia:** Só uma dúvida, esses dados ficam salvos nesse negotiation e  
**Andrew Edberg:** esses dados  
**Pedro Correia:** no  
**Andrew Edberg:** aqui  
**Pedro Correia:** anterior?  
**Andrew Edberg:** ficam salvos. Esse aqui,  
**Pedro Correia:** Ah, perfeito.  
**Andrew Edberg:** esses dados ficam salvos.  
**Pedro Correia:** Ou seja, então quer dizer que se se entrou um dado mais atualizado entre um momento e outro, vocês têm dados distintos e em serviços distintos.  
**Andrew Edberg:** Sim, sim. Que o que vale para Serasa é o dado daquele momento, né? Então, por exemplo, se esse se eventualmente esse cliente ele fica eh adimplente, a gente manda um arquivo de exclusão, né? Baseado nos dados que já foram. Então é a fotografia do que foi aqui no componente. Então na fotografia do que foi, a gente manda exatamente a exclusão do que a gente mandou. Se eventualmente esse cliente entra em inadimplência novamente, e aí a gente busca os dados, os últimos dados dele, né? Então, eh, a gente não reaproveita os dados dos arquivos que já foram historicamente para negativação. É sempre o último último dado.  
   
 

### 00:07:01

   
**Andrew Edberg:** E tem um, a gente tem um dashboard também do daqui do do serviço de negativação, tá? que a gente expõe os erros lá, dados faltantes, nome errado, CF errado, e tem um time específico que trata esses dados que é o time de resolution ops ali que tá debaixo do Jean, que tá debaixo da Viv, né? Então eles olham para esse fluxo aqui de negativação diariamente. Ч.  
**Pedro Correia:** Bom, legal. Daí, ô Aurélio, eu acho que um ponto que eu queria ver, invalidar, eh, aqui eles estão pegando dados mais atualizados, mas a gente tava falando, eu não sei como que isso entraria naquela nível de confiabilidade de dados de collection, que em teoria quando a gente faz onboarding, a gente já tem esses dados coletados de uma forma autenticada, né? Pera que eu subi correndo escadar. Mas aí se eu se eles pegam sempre os últimos dados, pode ser que, sei lá, a BU tenha alterado esse dado. Então,  
**Aurelio Saraiva:** Eh, não, mas já teve teve caso, não sei se nesse que flux isso aqui, mas é de, por exemplo, não tem endereço, não ter contato, né, todos os dados que foram pagados, né, eh, de uma versão para outra já rolou, né?  
   
 

### 00:08:19

   
**Aurelio Saraiva:** Eh, aqui é é porque assim como o fluxo vem lá de FOPS, né? Eh, Finops tem a versão, né? Então é uma questão só de propagar a versão para paraa primeira camada lá de sincronizer, né? E e coletar sempre a partir da de uma versão específica, né? Aí sim, né?  
**Andrew Edberg:** Ah, tem um  
**Aurelio Saraiva:** A gente evita esse  
**Andrew Edberg:** bom ponto,  
**Aurelio Saraiva:** problema.  
**Andrew Edberg:** esqueci de comentar. aqui no negotiation sync, eh, a gente nós tivemos muitos erros por conta disso, né, de pegar a última versão e a  
**Aurelio Saraiva:** M.  
**Andrew Edberg:** versão tá vazia, o nome tá vazio, alguma coisa não existe, dado de contato. Quando isso acontece, tem um fall aqui que vai lá em service, pegar a versão de service. Então, quando eu esqueci de comentar, né, tem um fall aqui no no negotiation  
**Aurelio Saraiva:** M.  
**Andrew Edberg:** que vai bater em service para pegar a versão que eles tem lá.  
**Cezar Gabriel Heinen Zaleski:** Mas a versão de person  
**Andrew Edberg:** A versão  
**Cezar Gabriel Heinen Zaleski:** para bater  
**Andrew Edberg:** não,  
**Cezar Gabriel Heinen Zaleski:** em person  
   
 

### 00:09:14

   
**Andrew Edberg:** o dado  
**Cezar Gabriel Heinen Zaleski:** de novo  
**Andrew Edberg:** do cliente.  
**Cezar Gabriel Heinen Zaleski:** ou pega o débito lá, né, que tá lá em serv,  
**Andrew Edberg:** Isso. Pega o débito. Exato.  
**Cezar Gabriel Heinen Zaleski:** tá? Yeah.  
**Andrew Edberg:** Bate lá no débito e pega a informação de lá. Quando a informação não existe, não é a versão, né? Ele pega o que esse serviço tá mostrando lá. Nunca falta dado, né? Você entra lá, tá sempre lá um débitoro. Legal. A gente tem o NPI aqui também que faz uma coisa muito parecida com o que faz ali negotiation 5, só que diferente. E aí ele já pega lá do Dex informações, aí bate em person, né? Também ele faz um fallback lá quando não tem informação. Então e aqui esse carinha ele trabalha diretamente com o benefício legado hoje, né? Então, mas é a mesma coisa. Eh, e aqui a gente usa esses dados principalmente para emissão dos boletos, que diferente do dos outros serviços nossos, eh, a gente usa service direto, então o service já trata diretamente os dados e informação de boleto dos clientes.  
   
 

### 00:10:16

   
**Andrew Edberg:** E aí é pacificado, isso é abstraído pra gente quando a gente fala de benefício legado, como a gente tem que usar invoice. Invoice muitas vezes não garantem voice não garante o dado correto porque ele pega a a última versão da Personal também, né? Invice não guarda a versão. Então, algumas vezes a gente chegou a emitir boleto com o nome de outras pessoas, né? A gente já sei se para lembrar, né? A gente entrou numa trad com a turma para rever isso, mas alguns momentos a gente chegou e chegou pra gente: "Ah, o CPF da pessoa não é esse? o nome tralado de CPF, tá assim do boleto nome de outra pessoa. Então, e aí a gente começou ah a fazer aqui uma uma orquestração também, né? Se o dado tá vazio ou ou fazer uma comparação, se o nome daquele cliente é o nome que tá cadastrado realmente lá no Dexter, por exemplo, que é uma outra base de validação, a gente manda o dado correto ali paraa emissão do boleto e nunca mais chegou nenhum caso pra gente relacionado a isso. Boleto saindo com o nome de outras pessoas.  
**Pedro Correia:** E daí, nesse caso, vocês não atualizam em nenhum momento, né? É só uma uma escuta.  
**Andrew Edberg:** Isso.  
   
 

### 00:11:35

   
**Andrew Edberg:** E o Green Care aí não tem como não usar, né? E aqui no que cabe aqui a nossa parte, o Greenc mais use é possível editar as informações do cliente por aqui também, né? Então, quando a gente tem alguma discrepância ou alteração de informação, algumas pessoas da operação têm autonomia para fazer a alteração de dado do cliente aqui, né? Nós já tivemos alguns problemas em relação a à precedência, né? Onde alterou primeiro causou algum tipo de de intermitência no fluxo, mas a gente pouco tem encontrado eh esse problema. O que tem aparecido mais, eh, que é que pra gente o problema já é mais lá no CRM, eh, é na composição do endereço. Então, por exemplo, vem ali, né, Rua Araguaia 275, apartamento 101. Eh, esse dado do número pro CRM, ele precisa ser numérico e único ali, único assim, né? Ele precisa ter, ele tem uma limitação de campos. Muit das vezes o endereço ele vem numa linha só. Então vem lá, rua Araguaia, número 275, eh, número de apartamento, CEP, estado. Aí vem tudo onde deveria ser o complemento, vem o apartamento, o endereço. é uma das coisas que tem ali em personal também, que a gente pega bastante e cai na nossa DLQ aqui porque o CRM não sabe lidar com essa informação, porque pra gente onde tá a posição eh do endereço deveria ser a posição do número, né, ali da casa da pessoa ou do ou do apartamento ou do lugar onde ela mora, né?  
   
 

### 00:13:18

   
**Andrew Edberg:** Então acontece com uma certa frequência isso daqui também, né, da de o dado do onde onde deveria ser o endereço, tal, o número onde onde deveria ser o número, tal, o endereço completo da pessoa. Legal. E a gente tem o demand aqui também, que ele é bem mais simples, né? Eh, mas ele tem, ele é pouco usado hoje em dia. Ele tinha ali muito atrelado ao fluxo de atendimento no green né, onde ele fazia o ranqueamento baseado em score, em precedência, qual cliente que vai ser ranqueado primeiro para atendimento basear determinado fluxo, né? Então ele fazia uma classificação dos nossos clientes, faz ainda, mas não é mais utilizado, né? Uma classificação de ranqueamento de de atendimento dos nossos clientes, né? Então esse carinha aqui, ele ele também é um outro serviço que agrega aqui até o próprio Greenc e o Camunda lá, né, que a gente tá querendo matar ele já aqui no nosso processo. E a plataforma, o Collections Platform atualmente ele já usa Person V2 e até o momento nenhum problema foi encontrado, tá? Eh, só uma questão ali do do tipo de contato, um tá account, outro tá personal, que a gente precisa entender qual que seria a diferença entre os dois. Um, em alguns momentos a gente percebeu que eh um existe, às vezes o outro não existe.  
   
 

### 00:14:51

   
**Andrew Edberg:** E a gente precisa lidar com isso, né? Hoje que a gente já encontrou isso no onboard do novo consignado, né? por novo consignado, alguns alguns clientes, algumas pessoas estão com dado do contato em account e outros estão com personal. E aí a gente depois precisaria entender qual que é a diferença entre um e outro e e porque um tem e outro não tem, né? Mas a gente já criou ali uma orcastração, inclusive  
**Apresentação de Andrew Edberg:** Tur  
**Andrew Edberg:** subiu ontem lá o ajuste para saber lidar com se um tiver vazio, a gente pega do que tem, né? Porque a gente não pode ficar sem dado de contato do cliente lá no CRM, porque ele sai proicador, né? E aqui todo aquele fluxo que a gente já já contribui. E aí no futuro a ideia é que todos esses carinhas aqui,  
**Aurelio Saraiva:** Так.  
**Andrew Edberg:** o NPI e o próprio Recupera Gateway, eles sejam incorporados aqui. Então todo mundo vai começar a usar V2 aqui por padrão, né? Como já usa hoje aqui no Collections Platform, tá? Então isso que é um resumo bem resumido. Ainda tem alguns serviços que a gente precisa mapear, por exemplo, o aplicativo ã reposo agora que foi incorporado aqui em collect, como que esses dados são para pegados ali, porque usa também.  
   
 

### 00:16:08

   
**Andrew Edberg:** E é isso. E da operação vou trazer aqui a visão do uso mais na ponta lá, tá? Que eu ainda não consegui trazer numa próxima conversa. A gente faz a cinque ali.  
**Pedro Correia:** Eh, eu fiquei com algumas dúvidas aqui. Então, desse serviço que você mostrou aqui, Andrew, eh, esse negotiation, syncronizer e assim por diante, para onde esses dados vão? Vocês coletam esses dados, mas eles são utilizados em mais algum local?  
**Andrew Edberg:** São dados de cobrança, né? Eles vão eles vão parar no recupera na maioria das vezes. Um aqui todo esse fluxo de negotiation syncronizagem, NPI e Collections Platform, eles vão pro recupera, eles vão pra nossa operação de cobrança. O fluxo aqui do negotiation, ele vai lá para CERASA, BVS e assim por diante. não é utilizado em outro em outros lugares.  
**Aurelio Saraiva:** Mas o recupera tem volta ou a gente só manda recupera ou a gente eh recebe recupera também alterações de dados.  
**Andrew Edberg:** Não tem volta, não tem  
**Aurelio Saraiva:** Não  
**Andrew Edberg:** volta.  
**Aurelio Saraiva:** tem volta, só  
**Andrew Edberg:** Eh,  
**Aurelio Saraiva:** vai.  
**Andrew Edberg:** tudo que é alterado lá no recupera fica lá. Inclusive, eh, eles têm um processo de alteração de endereço muito forte lá também, que são endereços secundários que não impactam o endereço primário que a gente manda.  
   
 

### 00:17:34

   
**Andrew Edberg:** Então, por exemplo, se você for hoje logar lá no Recupera, jogar uma CCB lá, um CPF de um cliente, o endereço que aparece na tela é o endereço primário, que é um endereço de onboard, mas por trás ali existem eh iniciativas de cadastro de novos endereços, né? Então, por quê? Porque tem um, a gente descobriu que tem uma perna, né, do fluxo  
**Aurelio Saraiva:** Угу.  
**Andrew Edberg:** de retomada que tá plugando com algumas assessorias que precisam desses dados, né, para localizar veículo do cliente e etc. Eh, e mas tudo que é alterado lá não tem volta para cá.  
**Valdeli Moscatelli:** É, esse esse é um é um ponto importante porque fica só em ferramenta externa, né? E e elas são importantes paraa gestão de retomada também. E na parte de gestão de retomadas também tem um pedaço lá que o pessoal acho que guardava até no Pipefi, né? F.  
**André Paz:** Eu ia comentar sobre isso. Na verdade é uma informação que transitava pelo Pipefi, ficava lá, mas a gente tinha desenhado o endereço do veículo especificamente para ele chegar lá no componente de colateral. A gente puxava dessa integração ali do PipeFi para manter em colateral essa informação do endereço alternativo do veículo.  
   
 

### 00:18:55

   
**André Paz:** Não lembro se isso quebrou e parou de funcionar,  
**Valdeli Moscatelli:** Eh,  
**André Paz:** né? Mas tinha isso.  
**Valdeli Moscatelli:** eu não lembro.  
**André Paz:** Tem modelagem prevista pro para isso em coláter. Se tá funcionando 100%, aí eu preciso confirmar lá com os meninos. Mas a gente a gente já usou esse endereço diferente, né, do do de coláteros ali. Em algumas situações do time de seguros ali teve um problema também por causa de home numa época ali. Eles vieram buscar com a gente essa informação que eles queriam o endereço da própria garantia e no contrato vinha o endereço do cliente que não era da garantia que ele usou. A gente teve ali alguns cenários e que a gente precisou dessa informação.  
**Cezar Gabriel Heinen Zaleski:** Mas, mas dúvida, o endereço da garantia não seria diferente do endereço da pessoa ou sei lá, eu teria vários endereços em que eu iria, sei lá, categorizar eles, né?  
**André Paz:** Então, no endereço da garantia, esse caso  
**Apresentação de Andrew Edberg:** Ora  
**André Paz:** específico que vai parar no lá no Colaterals Journey, ele é um fluxo até um tanto, né, controverso ali pro pros dias de hoje lá da da LGPD. A gente tem um serviço que descobre aonde a pessoa tá guardando o veículo, porque ela não tá guardando nos locais e eh eh especificados.  
   
 

### 00:20:14

   
**André Paz:** E aí a gente descobre essa informação porque a gente usa isso para poder informar o oficial de justiça que, por exemplo, tá tá fazendo a apreensão do carro, mas sempre que ele chega lá na casa da pessoa, o veículo nunca tava nunca tá lá. Então, a gente descobre esse outro endereço aonde de fato o veículo se encontra para poder passar essa informação pro conseguir  
**Andrew Edberg:** Esse  
**André Paz:** conclução.  
**Andrew Edberg:** essa essa uma coisa que a gente tá discutindo, né, Víor, aqui é justamente esse ponto. por exemplo, é uma informação que a gente ainda não consegue levar pro pra operação, porque a gente não sabe se realmente qual é o endereço de quem, né? Se é o endereço da garantia ou se é o endereço da pessoa, né? Então foi é uma fature que tá faltando ainda ali justamente por conta dessa dúvida, né? A gente não tem essa essa certeza, né? principalmente para home.  
**Aurelio Saraiva:** Tá. E e só uma pergunta aqui. E no caso do Kell, quando os dados são editados, ele edita o quê, né? Base interna  
**André Paz:** Eu  
**Aurelio Saraiva:** ou quais que são? Eu  
**André Paz:** mandei  
**Aurelio Saraiva:** fiquei na dúvida.  
   
 

### 00:21:14

   
**André Paz:** no chat aqui, aquela tela dali, na verdade, é a que eu mandei no chat falando. Isso é uma edição que acontece no debitor de servicing e existe um processo em servicing de quando acontece essa edição, ele tenta sincronizar de volta com person, mas tem acontecido por causa das últimas mudanças ali disso dá erro. Então a gente fica com o debitor in servicing de sincronizado da informação que tá registrada em person porque falhou essa integração. Ja.  
**Andrew Edberg:** Isso.  
**Aurelio Saraiva:** Não entendi. Se você tava falando da da do negócio anterior de endereço ou tava falando do Winter. Eu  
**André Paz:** eh,  
**Aurelio Saraiva:** perdi a  
**André Paz:** da edição dos dados do cliente. Essa daí a  
**Aurelio Saraiva:** Se  
**André Paz:** gente  
**Aurelio Saraiva:** eu colocar  
**André Paz:** consegue  
**Aurelio Saraiva:** o nome,  
**André Paz:** editar,  
**Aurelio Saraiva:** Se eu colocar o nome do cliente aqui,  
**André Paz:** se você trocar o nome do cliente, ele ele troca em servicing, porque servico, né, o debitor, e por baixo dos panos, esse processo tenta trigar uma atualização em person dessa informação. Só que se a atualização em person falar falhar, o dado já foi atualizado em servicing e a informação que tem em servicing fica desalinhada com a com person.  
**Aurelio Saraiva:** Uhum.  
   
 

### 00:22:24

   
**Aurelio Saraiva:** Tá. E aí esse ele tem uma cópia de todos os dados da pessoa?  
**André Paz:** É, o deor ele é como se fosse uma a visão de servicing dos dados de cobrança do cliente. Ele é uma cópia dessas informações.  
**Aurelio Saraiva:** Так.  
**Andrew Edberg:** É daí que são os boletos, né?  
**André Paz:** Isso é a informação usada para colocar no boleto.  
**Pedro Correia:** Aí, paz, uma dúvida. Eu vi que ele tem são cinco serviços pelo pelo que eu tava vendo de dados de pessoas, né? Quais são quais serviços ou qual o serviço que a gente tem maior confiabilidade dos dados?  
**André Paz:** Não sei se  
**Cezar Gabriel Heinen Zaleski:** Yeah.  
**André Paz:** eu entendi a pergunta.  
**Pedro Correia:** Porque assim, eh, vários desses vocês coletam os dados apenas de person, né? É isso. Mas tem algum deles que vocês têm alguma interação paraa validação que esses dados estão corretos?  
**André Paz:** M.  
**Andrew Edberg:** A gente não faz validação do  
**Valdeli Moscatelli:** validação.  
**Andrew Edberg:** dos dados,  
**Pedro Correia:** Ok.  
**Valdeli Moscatelli:** O  
**Andrew Edberg:** a  
**Valdeli Moscatelli:** que a  
**Andrew Edberg:** gente não  
**Valdeli Moscatelli:** gente  
**Andrew Edberg:** faz  
**Valdeli Moscatelli:** tem  
**Andrew Edberg:** uma  
**Valdeli Moscatelli:** é  
**Andrew Edberg:** comparação.  
   
 

### 00:23:29

   
**Valdeli Moscatelli:** guardando a versão de persones. Agora, fora isso, a gente não tem validação de nada.  
**André Paz:** Validação, na verdade, é erro de falta algum dado que foi percebido como obrigatório e o fall que o o Andre comentou de tentar buscar o dado do débito ou de servicing. Aí a base de servicing nesse caso ela supre um pouco dessa falta quando dá erro em alguma outra parte dessas na base de surfing, como eu falei, quando fica dando problema lá, tem aquela tela que, né, permite essa edição ali. O pessoal procura manter essa base coerente com todos os dados preenchidos e corretos, né? É quando a gente tem problema ali de endereço que gerou rejeição no boleto por causa de atualização no CEP, era um problema que acontecia. O CP que o cliente cadastrou era um CP 00 e ele foi atualizado e a base que o banco usava tinha a versão já atualizada de CP, ele falava: "Esse CP00 é um CP inválido". e ele rejeitava a emissão do boleto por causa disso. Então, a gente tinha um fluxo operacional que o pessoal entrava nessa tela, corrigia o CEP do endereço para poder fazer a emissão do boleto, por exemplo. Então ela é uma base um pouco mais trabalhada, vamos vamos dizer assim, usada de falling.  
   
 

### 00:24:56

   
**Pedro Correia:** Tá boa. Perfeito. Era isso. Eu falei validações, mas esse essa era minha dúvida. E isso fica dentro do green care.  
**André Paz:** a tabela de debitors de service.  
**Pedro Correia:** Ah, que legal.  
**Daniely Luz Santos:** Nesse caso, quando o dado, né, o dado, um dado obrigatório não tá preenchido, bate em service e pega o dado de service, não  
**Aurelio Saraiva:** Угуm.  
**Daniely Luz Santos:** a versão da person confiável, né? Pega a dentro de service o dado que tá lá salvo, né?  
**Andrew Edberg:** É porque em relação a personal V1 a gente não sabe qual é a versão confiável, né?  
**Daniely Luz Santos:** Perfeito.  
**Andrew Edberg:** Cada um é como se cada um tivesse a sua versão confiável. E a gente confia em service porque da onde sai os boletos e é o guardião ali do do processo,  
**Daniely Luz Santos:** É  
**Andrew Edberg:** né?  
**Daniely Luz Santos:** service salvou a versão que ele confia, né?  
**Andrew Edberg:** Isso.  
**Daniely Luz Santos:** Nesse cenário,  
**Andrew Edberg:** Então  
**Daniely Luz Santos:** o service  
**Andrew Edberg:** service  
**Daniely Luz Santos:** fez a salvou a versão que  
**Andrew Edberg:** eh  
**Daniely Luz Santos:** ele vai  
**Andrew Edberg:** é que  
**Daniely Luz Santos:** mais  
**Andrew Edberg:** service  
**Daniely Luz Santos:** confiar.  
   
 

### 00:25:45

   
**Andrew Edberg:** já tem essa inteligência, né? Service tem uma inteligência que ele grava ali a versão mais fiel, né? Acho  
**Aurelio Saraiva:** É,  
**Andrew Edberg:** que o pai  
**Aurelio Saraiva:** salvou  
**Andrew Edberg:** pode  
**Daniely Luz Santos:** Aham.  
**Andrew Edberg:** falar  
**Aurelio Saraiva:** não  
**Andrew Edberg:** um  
**Aurelio Saraiva:** foi  
**Andrew Edberg:** pouco melhor.  
**Aurelio Saraiva:** uma cópia,  
**Andrew Edberg:** Ja.  
**Aurelio Saraiva:** né? Eu diria que é é uma cópia, né? Não é salvou a versão,  
**André Paz:** É,  
**Aurelio Saraiva:** né?  
**André Paz:** a visão ali, na verdade, é assim, servicing mantém uma visão dos últimos dados que funcionaram. A gente pode trocar a interpretação para isso, porque aí quando dá pau na emissão de boleto, dá pau em algum processo, existe o processo de ir lá e fazer uma correção desses dados. que é, como eu falei, existe uma tentativa de eh gerar uma cópia desses dados lá para person, mas não é um fluxo impeditivo. Se a gente não conseguiu sincronizar em person, a gente tem o dado que a gente, né, tá usando ali pra frente.  
**Eduardo Costa:** e esses dados que estão em service, né, que originalmente foram uma cópia, eh, a partir de uma versão de person, etc., Eles são atualizados em alguns momentos para correção de algum dado.  
   
 

### 00:26:41

   
**Eduardo Costa:** Eh, essas atualizações sempre são feitas por algum consultor ou tem algum processo que uma própria aplicação através de algum fluxo vai lá e altera um dado eh em services referente à pessoa.  
**André Paz:** Essa tela do Greencare, ela é o uso interno, é consultor.  
**Andrew Edberg:** Mas aí não não é já  
**Cezar Gabriel Heinen Zaleski:** Não  
**Andrew Edberg:** tá  
**Cezar Gabriel Heinen Zaleski:** tem  
**Andrew Edberg:** mais  
**Cezar Gabriel Heinen Zaleski:** nenhum  
**Andrew Edberg:** um pouco  
**Cezar Gabriel Heinen Zaleski:** processo  
**Andrew Edberg:** restrito,  
**Cezar Gabriel Heinen Zaleski:** aqui.  
**Andrew Edberg:** não é nem um consultor, né? É um é um time específico que altera os dados. É um time que altera os dados, é o time de resolution ops. Só é uma ou duas pessoas, né? O consultor  
**Eduardo Costa:** Ah, é quando  
**Andrew Edberg:** ali,  
**Eduardo Costa:** eu diz  
**Andrew Edberg:** ele  
**Eduardo Costa:** consultor  
**Andrew Edberg:** não tem essa  
**Eduardo Costa:** é  
**Andrew Edberg:** autonomia,  
**Eduardo Costa:** mais a  
**Andrew Edberg:** é o  
**Eduardo Costa:** figura de  
**Andrew Edberg:** o  
**Eduardo Costa:** uma  
**Andrew Edberg:** perfil,  
**Eduardo Costa:** é uma pessoa  
**Andrew Edberg:** né?  
**Eduardo Costa:** que não acreditas, né?  
**Andrew Edberg:** Yes.  
**Valdeli Moscatelli:** E e teve uma época que a gente estava tendo muito problema com o CEP, então o o que acontecia?  
   
 

### 00:27:38

   
**Valdeli Moscatelli:** A gente girava o boleto, batia lá no banco e o banco rejeitava o CP porque teve alguma atualização, cidadezinha pequena, mudou o CP e aí voltava, tinha que alterar o CEP aqui, aí sim gerar um novo boleta. E aí o pessoal utilizava essa tela. Faz tempo que eu não escuto esse bozinho do CEP. Não, eu não.  
**André Paz:** do C.  
**Aurelio Saraiva:** Certo. Daí eu vou mudar de a pergunta, tá? A dúvida tá vontar.  
**Valdeli Moscatelli:** Pode falar,  
**Aurelio Saraiva:** Eh eh eu sei que ali em Fund a gente tem um caso atípico, né? Eh onde a gente salva os  
**Andrew Edberg:** Não.  
**Aurelio Saraiva:** dados, os dados de perso, né? Por causa do do processamento em massa dos kinabes e tudo mais lá, né? Ou seja, eu acabo precisando realmente dos dados copiados locais, né, para poder rodar as ques mais avançadas lá, né, e e otimizar em vez de chamar IPI para um kinab com 4.000 linhas aí, né, sei lá. Eh, beleza. Esse é o cenário.  
   
 

### 00:28:50

   
**Aurelio Saraiva:** A gente tem eh algum outro cenário, no caso de collections, que similar a isso, onde eu preciso realmente dos dados locais para algum processamento em massa rápido?  
**André Paz:** Servicing tem a mesma dependência, porque de servicing hoje ainda saem knabs. Eh, pensa talvez nesses dois casos.  
**Cezar Gabriel Heinen Zaleski:** É, e Collection tem meio que isso, só que  
**André Paz:** Não,  
**Cezar Gabriel Heinen Zaleski:** basicamente ele não salva o dado, né? Ele joga pro CRM, né? Ele salva o dado dentro do CRM lá, né? Acho que  
**Aurelio Saraiva:** Ja.  
**Cezar Gabriel Heinen Zaleski:** o NP também salva, não salva  
**Andrew Edberg:** O NP ele não,  
**Cezar Gabriel Heinen Zaleski:** dados  
**Andrew Edberg:** ele não salva também.  
**Cezar Gabriel Heinen Zaleski:** também  
**André Paz:** recupera  
**Cezar Gabriel Heinen Zaleski:** não. Ele  
**André Paz:** lá,  
**Cezar Gabriel Heinen Zaleski:** só joga  
**André Paz:** vai  
**Cezar Gabriel Heinen Zaleski:** no  
**André Paz:** guardar  
**Cezar Gabriel Heinen Zaleski:** CRM.  
**André Paz:** porque ele é uma plataforma fechada, né? Solução.  
**Aurelio Saraiva:** Ah, tá.  
   
 

### 00:29:49

   
**Daniely Luz Santos:** É isso que  
**Aurelio Saraiva:** Mas  
**Daniely Luz Santos:** eu perguntar.  
**Aurelio Saraiva:** aí é, mas aí a  
**Daniely Luz Santos:** CRM  
**Aurelio Saraiva:** gente replica  
**Daniely Luz Santos:** sempre  
**Aurelio Saraiva:** baseado  
**Daniely Luz Santos:** recupera,  
**Aurelio Saraiva:** em evento,  
**Daniely Luz Santos:** né?  
**Aurelio Saraiva:** né?  
**Andrew Edberg:** E aí quando precisa fazer um por exemplo, né, é baseado ali no no que vai acontecendo. A, então o o indicador ele lida ali com tentativa de contato simultaneamente por cliente de até 12 números. Então, se dentro de uma semana, dado recorte de e vai caindo ali o a curva, né, de contato com o cliente, a galera manda fazer uma higienização aí forçada e toda essa atualização de dados, novos contatos e dados mais quentes ficam lá no recupéro, que a galera precisa continuar eh a cobrança ali, mas isso não chega aqui, não chega aqui nessa questão massiva aí de precisa entrar em contato com essa Essa turma aqui não tá conseguindo. É uma faixa crítica em que a recuperação caiu. Isso fica lá dentro do fluxo operacional ali que eu não vou trazer uma visão mais desenhada aqui para vocês, mas fica lá dentro, então não chega pra gente  
**Eduardo Costa:** Então, quando algum dado é atualizado não recupera, ele não é replicado para service.  
   
 

### 00:31:02

   
**Andrew Edberg:** não.  
**Eduardo Costa:** Hoje existe algum fluxo eh de sistema automatizado onde a gente reage algo que o recupera faz, alguma ação, alguma coisa assim?  
**Andrew Edberg:** Sim, todo o fluxo de simulação, cálculo de saldo atualizado da dívida, na ele a gente não reage, ele ele consome todas as informações daqui, né? Bate em collections, a gente vai lá, bate em service, service devolve. E em relação às atualizações, a gente tem os web hooks, né, que eles mandam pra gente. E essa questão de solicitação de web hook é totalmente factível ali pedir, mas a gente não reage a algo que eles fazem lá sem a gente saber. Então, tipo assim, olha, alteraram o endereço, alteraram o telefone, a gente não sabe o que eles, quando que foi alterado e e quando que foi atualizado. A gente não reage a isso. A nossa integração direta com eles é todo o fluxo core ali, né? Cálculo de dívida, emissão de boleto, eh comunicação, disparo de e-mail com boleto pro cliente, tudo parte daqui via recupero, né? Tipo, ah, eu quero enviar esse boleto por e-mail, bate no nosso serviço, a gente pega o boleto e envia por e-mail. sai pelo nosso SMTP.  
   
 

### 00:32:19

   
**Aurelio Saraiva:** tá? Dado dado isso, né? Eh, então se for analisar os dados que eu tenho salvo aqui  
**Daniely Luz Santos:** Че?  
**Aurelio Saraiva:** dentro da estrutura collection, ele só ele só uma réplica para replicar pro pro recuper, né, em si, né?  
**Andrew Edberg:** Sim.  
**Aurelio Saraiva:** É isso, né? Se e se tivesse uma versão única de uma versão única de person que você tivesse associado, vocês poderiam bater diretamente em pers e mandar isso para o recupera. né? E aí  
**Andrew Edberg:** Sim.  
**Aurelio Saraiva:** se precisar editar alguma coisa manualmente numa person, né? Eh, tipo, porque o recupera, não suporta, eh, daria para usar tranquilamente o backofice de berson para editar o nome da pessoa, acrescentar alguma coisa mais lá que ela que precisa, né? Porque não tem nenhum processo de background que faça atualizações em massa, né? Invero, né?  
**Andrew Edberg:** Não tem. Eu entendo que sim. Eu entendo que sim.  
**Aurelio Saraiva:** Да.  
**Andrew Edberg:** Se tivesse essa opção aí, acho que seria o ideal. tirando ali a negativação que a gente que a gente salva, porque precisa mandar o arquivo, né?  
   
 

### 00:33:33

   
**Andrew Edberg:** precisa mandar o arquivo no layout lá e não tem como, a gente precisa salvar  
**Aurelio Saraiva:** Mas  
**Andrew Edberg:** esses  
**Aurelio Saraiva:** esse arquivo,  
**Andrew Edberg:** dados aqui.  
**Aurelio Saraiva:** mas daí você não precisa salvar a estrutura da tabela. Você pode gerar o arquivo na hora consultando perto, né?  
**Andrew Edberg:** Isso eh não, a gente não salva a estrutura da tabela, a gente salva algum algumas informações obrigatórias pro arquivo. A gente não salva tudo, a gente salva algumas informações obrigatórias só paraa geração do arquivo lá,  
**Aurelio Saraiva:** Uhum. Entendi.  
**Andrew Edberg:** tanto  
**Aurelio Saraiva:** M.  
**Andrew Edberg:** BVS quanto Será.  
**Daniely Luz Santos:** Eu fiz um, eu fui tentando entender aqui esse desenho que vocês foram falando. Eu posso salvar sua tela rapidinho, Andra?  
**Andrew Edberg:** Uhum. Pode.  
**Daniely Luz Santos:** Ver se eu tô se eu não tô errada, né? Eu peguei só o primeiro, tá? Porque eu entendi que os outros também seguem o mesmo fluxo e aí se eu tiver guardado você me corrige. Mas basicamente aqui eu vou salvar dados de pessoas eh dentro do negociation synchronizer e aí eu vou bater na person pedindo a última, pegando sempre a última versão da person.  
   
 

### 00:34:50

   
**Daniely Luz Santos:** Mas se na hora da do retorno esses dados eu faço uma validação, se eles não tiverem completos, eu bato service e se eles tiverem completos, eu bato aqui. Servicing mantém sempre a última versão da person. Eh, não, desculpa, mantém a versão, eu até escrevi aqui, mantém uma versão onde os dados funcionam. Person vai manter uma versão que é é  
**Andrew Edberg:** M.  
**Daniely Luz Santos:** um misto entre a person que vai salva diretamente dentro de servicing e esse dado do green care a gente não tem dentro de Corret Ser  
**Eduardo Costa:** Yeah.  
**André Paz:** Quase tem o detalhe. Servicing tenta sincronizar de volta e gerar uma versão em person, mas nem sempre a integração funciona. Erros têm aparecido e algumas dessas atualizações têm sido perdidas do registro de person.  
**Daniely Luz Santos:** então aqui tem um  
**Andrew Edberg:** É, aí só também um ponto, o negotiation 5 ele ele não grava, tá? Ele  
**Daniely Luz Santos:** Ah,  
**Andrew Edberg:** ele  
**Daniely Luz Santos:** ele  
**Andrew Edberg:** é  
**Daniely Luz Santos:** não  
**Andrew Edberg:** stat,  
**Daniely Luz Santos:** grava,  
**Andrew Edberg:** mas  
**Daniely Luz Santos:** ele  
**Andrew Edberg:** ele não  
**Daniely Luz Santos:** Só  
**Andrew Edberg:** grava  
**Daniely Luz Santos:** pega.  
**Andrew Edberg:** isso.  
**Daniely Luz Santos:** Perfeito,  
   
 

### 00:36:04

   
**Andrew Edberg:** É  
**Daniely Luz Santos:** perfeito.  
**Andrew Edberg:** tudo  
**Daniely Luz Santos:** Que bom que eu coloquei o quadradinho tava naqui. Eh, então ele tenta sincronizar, mas não tá funcionando. Então, na teoria para ter esses dados do green care dentro de person aqui.  
**André Paz:** Deveria  
**Daniely Luz Santos:** Perfeito.  
**André Paz:** existir uma versão que continha essas informações lá em person.  
**Daniely Luz Santos:** E aí dentro do recupera é meio que ele pega daqui e tem outras origens também que mandam pro recupera, pelo que eu entendi, né? Algumas outras origens de negciation que vai pro recupera, mas todas elas param dentro do recupera. A gente não.  
**Andrew Edberg:** É isso do isso tem o tem o NPI, né? É que entre o Negotiation Sync e o Recupera a gente tem o Recupera Gateway, né? Que que é o orquestrador, mas ele só ele só vai colocando as informações paraas rotas específicas ali, né? Negotiation que monta ali tudo que precisa em relação a dados de contrato, pessoa, manda pro Recuperagate, Recupera Gate pega isso e vai distribuindo. Ah, agora eu vou paraa API de dado de pessoa, agora eu vou para pra PI de dados de contrato, plano de parcela. Isso é segmentado dentro do recupero, mas ele também não grava.  
   
 

### 00:37:29

   
**Daniely Luz Santos:** ele vai trazer aqui que vai trazer pro eh eu vou chamar que recupera dados de pessoas, né, que seria o nosso caso.  
**Andrew Edberg:** Isso. Ele grava outras coisas, mas não dados de pessoas.  
**Daniely Luz Santos:** Ah, só para deixar aqui.  
**Pedro Correia:** Eu eu acho que vale só colocar de alguma forma uma pessoazinha que adiciona os dados dentro do recupera, só para mostrar que também tem dados ali  
**Daniely Luz Santos:** Ah, sim, sim.  
**Pedro Correia:** adicionados  
**Daniely Luz Santos:** Perfeito.  
**Aurelio Saraiva:** M.  
**Pedro Correia:** por pessoa. No.  
**Daniely Luz Santos:** Eu vou deixar aqui como um quadradinho, depois eu ajusto isso que é eh enriquecimento.  
**Valdeli Moscatelli:** pessoa e sistema,  
**Daniely Luz Santos:** Eu vou  
**Valdeli Moscatelli:** né? Porque tem contratações lá que o pessoal também faz.  
**Daniely Luz Santos:** virou, vou colocar como enriquecimento.  
**Valdeli Moscatelli:** Uhum.  
**Aurelio Saraiva:** E  
**Daniely Luz Santos:** Eh,  
**Aurelio Saraiva:** o o requecimento ele vai direto para recupera hoje. É isso.  
**Andrew Edberg:** Isso  
**Aurelio Saraiva:** É, vai direto, né? Tá.  
**Valdeli Moscatelli:** É, a gente não tem não tem conexão com  
**Andrew Edberg:** ele  
**Valdeli Moscatelli:** eles.  
   
 

### 00:38:26

   
**Pedro Correia:** Aí  
**Andrew Edberg:** vai  
**Pedro Correia:** só um  
**Andrew Edberg:** direto.  
**Pedro Correia:** ponto ali, Daniel. Acho que eu colocaria duas formas separadas ou talvez um cardzinho que tem dados pessoa e dados de birô ali, tá? Porque  
**Daniely Luz Santos:** aqui.  
**Pedro Correia:** nem não não nesse enriquecimento,  
**Daniely Luz Santos:** Aqui.  
**Pedro Correia:** porque os  
**Daniely Luz Santos:** Ah,  
**Pedro Correia:** dados  
**Daniely Luz Santos:** sim.  
**Pedro Correia:** de pessoa ele devem ir para pro para person. O dado de birô não devem ir para person, deve  
**Daniely Luz Santos:** Perfeito.  
**Pedro Correia:** ir para MDM.  
**Valdeli Moscatelli:** Mas por que não deveria?  
**Pedro Correia:** É que assim, putz, você contrata uma uma fonte que tem o endereço do o endereço onde tá o carro da da pessoa que ela  
**Valdeli Moscatelli:** Sim.  
**Pedro Correia:** que ela tá  
**Valdeli Moscatelli:** É,  
**Pedro Correia:** tá coisando.  
**Valdeli Moscatelli:** mas eu uso  
**Pedro Correia:** Isso daí não pode ir  
**Valdeli Moscatelli:** então, mas eu  
**Pedro Correia:** não,  
**Valdeli Moscatelli:** uso  
**Pedro Correia:** eu sei, mas não pode ir para Person porque Person são os dados transacionais, é o dado que a pessoa vai informar, é o dado que a gente vai entrar em contato com a pessoa.  
**Valdeli Moscatelli:** e então  
**Pedro Correia:** Esses dados eles têm que ser tratado como virou.  
   
 

### 00:39:24

   
**Aurelio Saraiva:** É o ponto,  
**Valdeli Moscatelli:** mas  
**Aurelio Saraiva:** ô Val, o ponto Val, é que é o seguinte, né? Eh, os dados de birô, tá, eles vêm todas as tentativas, né? Então, assim, eh, você  
**Valdeli Moscatelli:** isso  
**Aurelio Saraiva:** vai pegar um telefone  
**Valdeli Moscatelli:** tem  
**Aurelio Saraiva:** lá  
**Valdeli Moscatelli:** uma  
**Aurelio Saraiva:** que  
**Valdeli Moscatelli:** que  
**Aurelio Saraiva:** o  
**Valdeli Moscatelli:** dá  
**Aurelio Saraiva:** o  
**Valdeli Moscatelli:** certo.  
**Aurelio Saraiva:** telefone o telefone não é o telefone não é seu, o telefone é da é da sua esposa, é do seu vizinho, sabe? Ele vai tentar um monte de forma de contactar. E aí, eh, esse tipo de enriquecimento de dados, por mais que você consiga contato com a pessoa, né, ele não é uma informação que pertence a pertence à pessoa, né? Eh, você eh você pode usar, mas não é não é dela.  
**Valdeli Moscatelli:** Tudo bem que não é dela, mas a gente não tá querendo ter aqui centralizar todas as informaçõ ações que a gente precisa para para acreditas. Então, num caso de cobrança, num caso de gestão de retomada, se essa é uma informação quente, ela é importante.  
   
 

### 00:40:15

   
**Pedro Correia:** E não, mas ela vai ser importante, só que a gente tem que tratar de duas formas. O dado que a gente vai colocar em Person são os dados que a gente vai utilizar para para contrato, para contar com a pessoa, assim por diante. Às vezes, quando a gente vai comprar uma base, putz, eh você vai achar um endereço ou um telefone que a pessoa não informou, mas você consegue entrar em contato com ela porque ela, sei lá, você comprou esse esse dado. Esse  
**Valdeli Moscatelli:** Sì.  
**Pedro Correia:** dado ele não pode ser reutilizado para nenhum nenhum momento onde a gente vai falar com relação a dados cadastrais posteriormente, no caso de um top, no caso de um, principalmente no topup aqui, esses dados eles têm que ser utilizados como dados de birô para cobrança, para recuperação e assim por diante, tá?  
**Valdeli Moscatelli:** Tá, mas aí ele estaria a tô vendo a setinha aqui, ele estaria  
**Pedro Correia:** Isso daí  
**Valdeli Moscatelli:** guardado  
**Pedro Correia:** ele estaria no MDM.  
**Valdeli Moscatelli:** no Ah, é isso.  
**Pedro Correia:** Isso.  
**Valdeli Moscatelli:** A minha preocupação  
**Pedro Correia:** Perfeito.  
**Valdeli Moscatelli:** é a gente precisa guardar essa informação quente. É, é isso que  
**Pedro Correia:** E  
**Valdeli Moscatelli:** eu tava querendo trazer aqui.  
   
 

### 00:41:13

   
**Pedro Correia:** a gente vai a gente vai ter até até tem que bater um papo com o o Andre para falar sobre isso, mas daí tem que ser outra conversa, tá? pra gente não eh pra gente não se confundir um pouco aqui.  
**Daniely Luz Santos:** Так.  
**André Paz:** Acabamos falando boa parte do que eu ia comentar, mas é isso, Val. a gente tem que ter uma separação dos dados que foi o cliente quem forneceu pra gente do restante dos dados que a gente  
**Daniely Luz Santos:** Что?  
**André Paz:** descobriu sobre ele, mas não exatamente são dados dele que ele forneceu. Isso é um ponto importante que a gente precisa manter separado e é uma, na minha opinião aqui, uma das grandes dificuldades que a gente tem no mundo de pós, porque a gente precisa desses dados que a gente descobriu  
**Aurelio Saraiva:** เ  
**André Paz:** por outras fontes, por outras formas. a gente tem essa necessidade. E aí, justamente por isso que a gente tem essa dificuldade de estar trabalhando com cadastro centralizado só com as informações que o que o cliente forneceu pra gente. Elas não atendem todos os nossos fluxos, todos os nossos casos.  
**Daniely Luz Santos:** Aí aqui eh a gente tem uma iniciativa dentro de MDM para esse quarter para coletar os dados do Recupera. E a gente tá discutindo com o Danilo de como o Recupera poderia, bem inicial consumir esses dados, mas também communication, porque não é só na visão de também teria as campanhas de WhatsApp que acontecem, que precisaria desse dessa riqueza desses dados.  
   
 

### 00:42:38

   
**Daniely Luz Santos:** E aí um ponto importante que até foi uma das frentes que o Pedro Correa puxou, eh, esse dado, ele só vai ser enriquecido para fins de cobrança. Ele não vai funcionar para campanhas de CRM. Então o nosso nossa, a gente enriquece no MDM, mas ele só vai  
**Aurelio Saraiva:** M.  
**Daniely Luz Santos:** funcionar para cobrança. No MDM a gente consegue marcar a origem, né? Então, essas origens elas são filtradas e elas não vão para segment para fim de campanhas de marketing.  
**Pedro Correia:** Só curiosidade, esses dados eles podem podem até ser utilizados como birô mesmo para análise de crédito futuramente assim, tá? Então, sei lá, hoje a gente paga a clear sale, validade de dados hot, pô, se a gente tem esses dados aqui, a gente já paga, às vezes não precisaria pagar novamente esses dados, tá?  
**Andrew Edberg:** Eh, ô,  
**Pedro Correia:** M.  
**Andrew Edberg:** ô, Dani, fiquei Danilo tá tocando o Danilo GPM.  
**Daniely Luz Santos:** Sim, a gente fez  
**Andrew Edberg:** Так.  
**Daniely Luz Santos:** uma primeira conversa com o time de que o time de cobrança tava time de cobranças tava pedindo pra gente da visão de business. Vivian eh tava pedindo pra gente, a gente fez um a primeira conversa junto com o Danilo, mas a gente ainda vai fazer uma conversa mais técnica para ver o quanto é viável.  
   
 

### 00:43:54

   
**Daniely Luz Santos:** Comunication já foi uma conversa mais técnica que a gente já fez para e já entendeu que Comunication  
**Aurelio Saraiva:** Oi,  
**Daniely Luz Santos:** consegue hoje absorver e consumir esses dados.  
**Andrew Edberg:** Tá, porque o que que acho que a gente vai ter algum alguns pontos aí justamente para alinhar, porque eu já tinha feito o alinhamento com o Danilo, né? A gente tá tocando ali junto com a SS Open o projeto do ambiente espelho que a gente faz com as nossas outras plataformas, né? Então como que a Sisop pode disponibilizar o banco banco do Recupere e a gente startar o projeto aqui de fazer essa ingestão como a gente faz com a Projuris, como a gente faz com outras plataformas que a gente tem. Então eu acho que já seria uma um ganho, né? O dado já vai tá sendo injetado aqui dentro da Credita, que todas as informações ali, contrato, cliente, já pode ser um ganho aí, né, da gente utilizar desse processo para alimentar essas informações.  
**Daniely Luz Santos:** Perfeito, perfeito. Ótimo. Aí, eh, uma dúvida, hoje o Green Care salva diretamente em serve, sim, né? A gente poderia fazer eh faz sentido service chamar a personia que manter aqui por conta do kinab.  
   
 

### 00:45:18

   
**Cezar Gabriel Heinen Zaleski:** É, nem seria acho que por conta do kinab em si, né? Seria por conta da boletagem mesmo, né? Que é preciso ter esse dado atualizado para gerar boleto e tudo mais.  
**Aurelio Saraiva:** Mas deve ser só os dados atualizados, né? Então ele poderia consultar em persona, né? Mas é, eu não tenho nenhum tipo de, é, porque assim, eu lembro que lá na lá em Fândia, quando eu mexi lá, né, no geradores, né, tinha umas  
**Cezar Gabriel Heinen Zaleski:** Uhum.  
**Aurelio Saraiva:** queres eh extremamente otimizada que trariam trazia, por exemplo, dados do contrato, dados da pessoa, né, uma uma linha completa para poder gerar o knab, né, ou seja, é muito muito otimizada, né? Eh, service também tem esse cenário ou a gente vai fazendo isso fluxo a fluxo e e vai consultando os dados individualmente, né? Ou seja, né? Eh, eu poderia substituir uma chamada de dados com uma chamada de claro, tem todas as questão latência que a gente precisa ver, né? Mas eh seria  
**Cezar Gabriel Heinen Zaleski:** É,  
   
 

### 00:46:11

   
**Aurelio Saraiva:** factível.  
**Cezar Gabriel Heinen Zaleski:** tem a geração de boleto. né? Massiva ali, né? Então teria que bater lá em person para pegar o endereço e gerar o boleto ali.  
**Aurelio Saraiva:** Uhum.  
**André Paz:** paraa geração, deixa, deixa eu só interromper, César, para geração de  
**Aurelio Saraiva:** Ja.  
**André Paz:** boletos até dá, a gente tá entrando numa discussão ali sobre, né, trocar um um acesso ali numa numa informação sensível por uma uma fragilidade ali, uma questão de resiliência, você vai agregar uma chamada mais no meio de um processo de geração de boleto, né? eh, ao invés de fazer uma uma resolução mais local, mas tem o problema do kinab, sim, a gente ainda não transportou os quinabs para fora. A gente tem tanto, no caso, as conciliações ali que a gente recebe, a gente depende dessa informação e já é um processo pesado que roda pra gente ainda ter uma dependência de espanar eh milhares de chamadas para personar esses dados no  
**Aurelio Saraiva:** M.  
**André Paz:** momento de fazer esse processamento. É, tanto na parte de conciliação dos pagamentos ali e tal, as resoluções ali dos dados que vem do banco, quanto na parte do KNAB que a gente gera para prestação de contas.  
   
 

### 00:47:20

   
**André Paz:** É um fluxo que precisa ser movido para funding, esse de prestação de contas, mas por enquanto ele ainda tá em service. Então a gente tem essa dependência.  
**Aurelio Saraiva:** Tá. E aí, beleza? Eh, eu entendo que dado a volume cria é meio que inviável a gente assim, me parece que inviável a gente ir para perqu  
**André Paz:** Isso.  
**Aurelio Saraiva:** modelo abordagem. Eh, é viável a gente tirar a capacidade de service de escrever nesses dados e que service só escute evento de Berson, que ele foi editado para manter os dados atualizados.  
**André Paz:** Só se a gente criar uma outra interface por onde o time de Resolution Ops consiga fazer essas atualizações direto em Person e a gente tenha um bom mecanismo de saber identificar que essa atualização que foi feita por eles é uma atualização que a gente precisa escutar e gravar nos na na nossa visão de dados. Porque eh esses impactos, essa possibilidade, essa abertura que a gente dá para eles editarem os campos, ela geralmente vem de uma de um é um incidente que a gente precisa tratar, tá? É uma cobrança que ela não tá conseguindo ser emitida. a gente não tá conseguindo fazer a cobrança pro cliente. A gente tem um problema de um contrato, uma negociação que tá sendo feita com o cliente, mas o contrato não não tá conseguindo ser gerado.  
   
 

### 00:48:39

   
**André Paz:** O boleto que o cliente precisa pagar não tá sendo emitido. O contrato não tá indo pra caixa de e-mail do cliente porque  
**Aurelio Saraiva:** M.  
**André Paz:** o e-mail que tá cadastrado tá defasado e o cliente tá dizendo que não tá recebendo. Então normalmente são casos são incidentes e com uma sensibilidade de tempo. Então isso precisa existir, esse fluxo. A gente não pode simplesmente cortar o fluxo dessas atualizações acontecerem.  
**Aurelio Saraiva:** Tá, entendi. É, é  
**Andrew Edberg:** is  
**Aurelio Saraiva:** nesse caso  
**Andrew Edberg:** isso  
**Aurelio Saraiva:** aí,  
**Andrew Edberg:** que faz  
**Aurelio Saraiva:** por exemplo,  
**Andrew Edberg:** importante  
**Aurelio Saraiva:** eh,  
**Andrew Edberg:** é só porque tem a questão da  
**Aurelio Saraiva:** vamos  
**Andrew Edberg:** negativação também, né, que é outro fluxo. Então rola essas alterações também por conta de negativação. Então isso  
**Aurelio Saraiva:** tá,  
**Andrew Edberg:** que o pode falou importante saber definir o que é em relação a a uma cobrança, qual que é o tipo, porque essa alteração porque impacta diversos fluxos, né? Yeah.  
**Aurelio Saraiva:** tá? Eh, pô, vamos lá. Eh, beleza.  
   
 

### 00:49:32

   
**Aurelio Saraiva:** Eh, eu acho que interface para conseguir disponibilizar para editar o dados, OK, né? Eh, controlar o que que vocês escutam lá, eh, me parece também fatível, tá? Aí eu tenho dois cenários aqui de, talvez de dados alterados em person, né? Talvez seria o tratado diferente, tá? Se eu tô escutando alterações de nome e nome social da pessoa, né? Isso vocês teriam que escutar n de qualquer pessoa, né? Independente da alteração, né? Porque nome da pessoa, né? Eu entendo, né? Agora, se eu tô editando um dado de contato relacionado à cobrança e o endereço de cobrança, né? Eh, ter essa distinção para você só escutarem esse informação relacionada à cobrança, né? Eh, faz mais sentido nesse caso para vocês. Eh, faz sentido o que eu falei ou não?  
**André Paz:** É porque na na minha opinião aqui é porque não é só a questão do do dado da cobrança. A fonte da atualização é importante, já que a gente ainda tem as outras edições que acontecem nas outras plataformas e os dados que são sobrepostos em novas versões, que já não são as informações mais confiáveis, a gente precisa ter um mecanismo de filtrar e saber que a gente tá recebendo de um fluxo específico de correção de um dado que a gente de fato precisa escutar.  
   
 

### 00:50:49

   
**André Paz:** Porque o que acontece hoje é isso, a gente mantém versão cadastral funcional e aí a gente edita e mantendo ela numa nova versão funcional. Se ela sofrer sobreposições de outras edições que corrompem os dados, a gente não deveria estar escutando essas atualizações. Essa é, essa é a dificuldade que a gente tem hoje, a gente ser capaz de filtrar, que foi um update de qualidade.  
**Aurelio Saraiva:** Não, beleza. É que aí a gente tá falando já eh eh tá, a gente a gente tem um controle é que é que per a gente teria um controle maior, né? É assim, eu não tenho edições de dado sendo feito via processo de background, né, e nem e nem processos de eh sei lá, um script via PP fazendo atualizações de massa, tá? Eh, ali a gente tem o a informação de quem que editou a informação, né? Ou seja, qual que é o consultor, porque eu faço microedições, né? não faz edições de massa ou é o cliente que editou seu próprio dado, né? Então, se o cliente editou o dado de cobrança, eu deveria talvez replicar isso para estrutura de de service, né? Ou se um consultor da NCX foi lá, recebeu uma ligação de cliente, alterou o dado de cobrança porque precisa, talvez eu deveria entrar e atualizar isso também, né?  
   
 

### 00:52:10

   
**Aurelio Saraiva:** Ou não, porque assim, eh, eu tenho esse eu tenho esse nível de confiança hoje, tá? Assim, eu sei que o dado não é alterado em massa. Eu sei que o dado ele é intencional de forma humana  
**Andrew Edberg:** E por onde que a que a que a turma tá alterando dados de porção V2 ou ainda não tá?  
**Aurelio Saraiva:** hoje. Não entendi.  
**Andrew Edberg:** Tipo assim, tem alguma interface um fronte que o pessoal já altera dados da da porção V2 ali?  
**Aurelio Saraiva:** Eh, sim. O backofice de Person é o que centraliza os dados hoje da edição. Então ali eu tenho as validações já, né? E o controle de acesso do que pode não pode digitar o dado, né? Hoje ele tá sendo usado pelo time de CX, só que o time CX só tem a eh hoje ele só tá utilizando a para visualizar os dados, tá? Ele não eh inclusive ele tá sem permissão ainda de editar os dados, né? Mas eh seria nessa plataforma aí que seriam editados os dados, claro. E aí dá  
**André Paz:** Eu  
**Aurelio Saraiva:** para daria também para controlar eh o nível de de edição de dados, né?  
   
 

### 00:53:12

   
**Aurelio Saraiva:** Eu posso criar grupos de dados que só pode ser alterado por certos grupos de pessoas, né? Para aumentar esse grau de confiança aí para vocês escutarem o evento com o que precisa realmente, né?  
**André Paz:** entendo que isso melhora. O ponto que ainda me levanta de preocupação é o fluxo de como é que isso tá sendo atualizado pela esteira em person. Eh, se a gente realmente tá tá tá garantindo que é o cliente que a gente já validou, que tá fazendo as edições dos dados cadastrais ali, eu acho que torna a coisa mais confiável. E um segundo ponto de preocupação é porque a gente pode migrar para portão V2, beleza? Mas a gente trabalha com todos os produtos da Creditas e nem todas as esteiras ainda estão trabalhando com porção V2. Então eu vejo isso como um segundo problema, que é a gente falar que vai migrar para person, mas continuar tendo que trabalhar com produtos que não estão em person. Acho que isso vai gerar um volume de complexidade que a gente vai agregar dentro de servicing para, por exemplo, conseguir fazer esse chaveamento. Então isso é um ponto de preocupação também que a gente  
**Aurelio Saraiva:** Tá,  
**André Paz:** coloca essa migração para rodar.  
**Aurelio Saraiva:** tá. É que eu acho que eh um dos motivos da gente ter escolhido vocês é justamente para não ver esse chaveamento, tá?  
   
 

### 00:54:27

   
**Aurelio Saraiva:** Eh, ou seja,  
**Andrew Edberg:** Yeah.  
**Aurelio Saraiva:** se eu se eu tenho os dados já na estrutura de Finópoles, né, eh, um contrato que foi feito on board, teoricamente, tá, não é uma uma 100%, teoricamente eu poderia pegar a as versões que foram geradas de contrato dessa dessas estruturas, né, migrar eles automaticamente para V2, tá? E vocês passarem só a usar V2 ali no fluxo de onboard, né, já. Então, eh, você já estaria utilizando, eh, sempre V2, né? Por quê? Porque você não escuta alterações de V1 da de outras estruturas. Você faz uma cópia, né? Ou vocês fixam numa numa num congelamento de versão, né?  
**André Paz:** Entendi.  
**Aurelio Saraiva:** Então,  
**André Paz:** a gente pegaria  
**Aurelio Saraiva:** a ideia seria  
**André Paz:** todas  
**Aurelio Saraiva:** é a ideia seria migrar todos os contratos, né? Claro, a gente ter criar algumas validações, né? Algumas estruturas melhores, né? Mas seria uma mudança para V2 e não um chaveamento aí.  
   
 

### 00:55:19

   
**Andrew Edberg:** É,  
**Aurelio Saraiva:** produto alto dá para V1, produto benefício dá para 2, né? Por isso que  
**Andrew Edberg:** é, hoje  
**André Paz:** Ah.  
**Andrew Edberg:** já tá assim, né, com a plataforma nova, a gente já faz onboard pro recupera de person, mas os boletos vão continuar saindo de person, que é a versão que tá lá em service, né? Então, se tiver alguma discrepância do que tá em personal V2 service, vai sair o boleto,  
**Aurelio Saraiva:** sim.  
**Andrew Edberg:** sei lá, entre aspas aqui no nome de outra pessoa e não no bolet e não no nome da pessoa que sofreu onbard lá de Coron  
**Aurelio Saraiva:** Sì.  
**André Paz:** Só para eu entender, a gente tá falando, na verdade, de fazer um tombamento, tipo os dados da person que a gente entende que estão associados a contratos, nas versões em que eles foram associados do contrato, a gente cadastraria isso em V2 como primeira visão confiável dos dados daquelas pessoas seria isso,  
**Aurelio Saraiva:** Sim, isso. Uma primeira  
**André Paz:** tá?  
**Aurelio Saraiva:** assim, eh, claro, eh, eu não tenho uma informação ali dentro, eh, eh, eh, tipo, ah, se o nome foi editado pelo cliente, se o nome foi editado pelo consultor, né?  
   
 

### 00:56:20

   
**Aurelio Saraiva:** Não, tudo vai est num processo background único, né? Mas seria uma primeira eh um primeiro espelho, né, do dos dados que eu vou mandar para para V2. Por quê? Porque isso me permitiria tombar tombar a estrutura de pós de verde inteira, né? Por quê? Porque eu posso eh eu poderia assumir um pequeno risco, né? que é considerando que os dados do contrato que foram aprovados já, né, assinados, ou seja, que eu poderia já considerar ele como uma versão um pouco mais confiado de pera gente começar da al em diante.  
**André Paz:** Entendi.  
**Cezar Gabriel Heinen Zaleski:** Mas aí  
**André Paz:** Sì.  
**Cezar Gabriel Heinen Zaleski:** a gente não ia ficar com as duas versões pensando em novos novos contratos, né? Porque só que você comentou, a gente ainda vai trabalhando com auto trabalhando na V1.  
**Aurelio Saraiva:** Ah, isso é Auto vai continuar trabalhando com a V1 lá ainda e enquanto a gestão migrada, mas toda parte de pós-venda a gente já teria os dados centralizados já, né?  
**Cezar Gabriel Heinen Zaleski:** Não, mas pensando no onboard, né? Quando eu recebo aqui, eu recebo um edit de person, né?  
   
 

### 00:57:16

   
**Cezar Gabriel Heinen Zaleski:** Então eu vou ter que bater da V1, pego os dados da V1 e depois miga pra V2.  
**Aurelio Saraiva:** É,  
**Cezar Gabriel Heinen Zaleski:** Kí  
**Aurelio Saraiva:** a gente vai teria que pensar. Eu eu não exercitei esse fluxo aí, tá? Tem que pensar, tá? Eu tô só ideias macros aqui, tá?  
**André Paz:** É, então para todo o legado a gente resolve, mas o problema é porque todo dia continua entrando contratos que vão estar usando referências legadas. O ponto do César ali ele é ele é crítico. A gente vai fazer um tombamento, mas vai continuar entrando dados que a gente vai ter um problema para resolver isso aí. Só se a gente conseguir começar a fazer um mapeamento de que o dado da Person V1 que tá sendo enviado, por exemplo, pela esteira de alto corresponde a um dado que a gente já migrou paraa V2. A gente teria que começar a fazer um match de identidade e a gente não vai ter recurso para fazer isso. A gente inclusive vai subir versões de persons V2 iniciais que a gente não tem boa parte dos dados que foram criados na API de V2. Eles não vão ter  
**Aurelio Saraiva:** Uhum.  
**André Paz:** dados biométricos associados.  
   
 

### 00:58:10

   
**André Paz:** Os dados de contatos ali eventualmente não vão estar bem bem tipados. Acho que a gente teria alguns desafios nesse desenho ainda também.  
**Aurelio Saraiva:** Não é ter que ter que explorar, tá? Eh, mas é mas a ideia seria eh a gente ir mais ou menos pro por esse caminho, né? Para não para vocês não terem que tombamento de ah metade V1, metade V2, né? teri que criar esse mecanismo ainda de como é que a gente faz o onboard de uma V1 e qual que é a versão da V1 que é confiável para vocês fazerem onbard, né?  
**Eduardo Costa:** É porque na teoria, uma vez que o onboard é feito, todo o fluxo já foi finalizado, né? Contrato, pagamento, etc. Normalmente todos os dados ali daquela versão de pers são confiáveis e validados. Aí eu não sei se a gente poderia pensar em se de alguma forma esses dados poderiam entrar no V2, sabe? Eu não sei como é que seria o fluxo, porque se tudo que chegasse em Finops só fosse V2, acho que simplificaria, né, o fluxo. Mas não sei, tem que pensar se  
**Pedro Correia:** É,  
**Eduardo Costa:** a gente poderia fazer essa conversão nesse momento da V1 para V2, dado que o tá sendo feito.  
   
 

### 00:59:17

   
**Eduardo Costa:** B  
**Pedro Correia:** eu acho que  
**Aurelio Saraiva:** Да.  
**Pedro Correia:** a gente podia discutir mais, mas ao passo que a gente vai tombar tudo que tá na V1 para V2 é mesmo fluxo. A gente tá falando, a gente vai tombar tudo que tá dentro de collections ou de fins ali, para V2. É meio que o mesmo o mesmo fluxo que chegaria dentro de collection ali de BSP, perdão, deveria já entrar em person V2. É o meio que mesmo fluxo. Eu eu não vejo qual que seria a mudança de dados aqui, uma atualização de dados de collection.  
**Aurelio Saraiva:** É,  
**André Paz:** O  
**Aurelio Saraiva:** é  
**André Paz:** problema  
**Aurelio Saraiva:** que eu acho  
**André Paz:** é  
**Aurelio Saraiva:** que talvez  
**André Paz:** mais dos  
**Aurelio Saraiva:** aí,  
**André Paz:** novos contratos.  
**Aurelio Saraiva:** desculpa, Pedro. Vai lá, vá.  
**André Paz:** Só só, só comentar. O problema que eu vejo maior aqui, o Pedro é tá nos novos contratos que vão estar entrando depois da gente fazer isso, porque a gente tá recebendo como se fosse um outro cadastro da mesma pessoa. A gente vai perder a noção da identidade daquela pessoa. Eu vou gerar uma réplica  
**Pedro Correia:** Ah, entendi,  
**André Paz:** aquela pessoa como se fosse outra, entendeu?  
   
 

### 01:00:13

   
**Pedro Correia:** entendi, entendi. Tá,  
**Aurelio Saraiva:** Não,  
**Pedro Correia:** esse  
**Aurelio Saraiva:** eu  
**Pedro Correia:** esse é um caso bem bem específico.  
**Aurelio Saraiva:** não eu não entendi. Eu não entendi.  
**André Paz:** Auto vai tá mandando uma referência cadastral fechada de uma pessoa que a gente ainda não identificou como a outra pessoa. É como a gente recebe hoje. A gente recebe versões diferentes das pessoas e cada uma pra gente representa um conjunto de dados, uma referência de uma pessoa específica, um conjunto de dados de uma pessoa específica. Eh, a minha preocupação aqui é justamente assim, a gente vai começar a a tentar trabalhar só com V2, mas ainda recebendo referências de V1 que a gente precisa corresponder. Essa, esse cadastro que tá vindo dessa versão de V1 ainda é dessa mesma pessoa, porque esse MET hoje ele não existe,  
**Aurelio Saraiva:** Ah,  
**André Paz:** tá?  
**Aurelio Saraiva:** tá. Mas o o ID  
**André Paz:** A gente tem  
**Aurelio Saraiva:** o  
**André Paz:** problemas  
**Aurelio Saraiva:** a versão  
**André Paz:** de  
**Aurelio Saraiva:** é  
**André Paz:** sobreposição.  
**Aurelio Saraiva:** a mesma.  
**André Paz:** Так.  
**Aurelio Saraiva:** Ô, ô paz, a versão a versão na quando você bate na IPI de Person, tá? E você quer a versão 10 e assim ter uma referência, eh, ele procura a versão 10. Ela, a versão 10 ela é independente de V1 ou V2, tá?  
   
 

### 01:01:15

   
**Aurelio Saraiva:** Só que essa a versão 10 ela pode retornar os dados com uma referência. Olha, e essa versão 10 é uma V1 ou ela é uma V2? Só que eh eu não tenho duas versões 10, por exemplo, cada uma numa versão diferente. Eu tenho uma única versão para para um único personag.  
**André Paz:** Então, o que eu tô dizendo é porque é o seguinte, a gente lida com esse problema no mundo de pós, que é o seguinte, A person do ID 1 2 3 na versão 10 é a Valdeli e na versão 13 é a Daniele e na versão 28 é o César. A gente tem esse problema hoje, entendeu? Que ele vem justamente desse uso do porção V1.  
**Aurelio Saraiva:** Mas o contrato foi assinado. Como é que o contrato  
**André Paz:** Isso.  
**Aurelio Saraiva:** foi assinado com com três pessoas diferentes?  
**André Paz:** Ele não foi assinado com três pessoas diferentes. A CCB 123 da Valdeli foi assinada com a Person, a CCB 456 da Daniele foi assinada, mas a gente recebeu como referência a Personal 1 23 contendo os dados cadastrais da Daniele. E a CCB entendeu o problema?  
   
 

### 01:02:27

   
**André Paz:** a gente recebe person de onde a gente tem que copiar os dados que são referentes àquela versão, mas a persona não mantém essa essa essa essa noção de identidade.  
**Aurelio Saraiva:** Угу.  
**André Paz:** A gente tem teve muitos casos de acidentes que o mesmo platform ID de person em versões distintas continha dados cadastrais de pessoas completamente diferentes. Esse é o desafio.  
**Andrew Edberg:** Por isso que  
**André Paz:** E  
**Andrew Edberg:** a  
**André Paz:** aí  
**Andrew Edberg:** M.  
**André Paz:** essa é a minha preocupação. Se a gente for tentar manter, continuar recebendo Person V1, eu vou ter um problema de como é que eu dou o Mat para saber se essa person V1 que tá chegando nesse novo cadastro realmente são os mesmos dados da minha person que eu tô trabalhando como a a minha referência confiável daquela pessoa.  
**Aurelio Saraiva:** Так. Eh, vamos buscar outro papo para ver sobre esse caso aí, tá? Vai, a gente vai resolver esse esse ponto aí. Mas vamos puxar,  
**André Paz:** Beleza?  
**Aurelio Saraiva:** vamos puxar um papo só pra gente pensar nesse caso aí, eh, porque me parece meio estranho, né? Porque eu tenho dois CPF, eu tenho um único CPF com nome diferente que chegou lá no onboard. Não, isso não deveria acontecer.  
   
 

### 01:03:26

   
**André Paz:** É, então o CPF da pessoa também muda nessa referência. Aurélio, esse é um problema que a gente enfrentou  
**Aurelio Saraiva:** Não, mas  
**André Paz:** tanto  
**Aurelio Saraiva:** CPF  
**André Paz:** com  
**Aurelio Saraiva:** muda uma versão de P. O CPF é imutável.  
**André Paz:** o CPF que eu me lembro, ele mudou também. A gente teve esse problema com CPF.  
**Aurelio Saraiva:** Não posso afirmar com 100% de certeza que o CPF dentro de peron é ele imutável. Não muda,  
**Andrew Edberg:** Sei não.  
**Henrique Luiz Sousa:** É, eu  
**Aurelio Saraiva:** não  
**Henrique Luiz Sousa:** ia  
**Aurelio Saraiva:** muda.  
**Henrique Luiz Sousa:** fazer uma pergunta  
**André Paz:** Cabeç.  
**Henrique Luiz Sousa:** exatamente eh assim, eh, tem casos recentes que aconteceu ou sei? É tipo, é uma, é um incidente um pouquinho mais histórico assim que trouxe as medidas de proteção para vocês?  
**André Paz:** Eu preciso voltar com a estatísticas, as últimas vezes que a gente teve esse tipo de problema, mas nós estamos falando aqui de problemas históricos que a gente enfrentou. A gente teve esse problema, inclusive tanto com dados cadastrais das pessoas, quanto com dados cadastrais da dos veículos. A gente teve que sair da do uso de referências de asset pelo mesmo motivo. A gente tinha o mesmo asset ID também modelando veículos diferentes usados em contratos diferentes.  
   
 

### 01:04:35

   
**André Paz:** E aí por isso que a gente teve que adotar essas medidas protetivas. Eu não sei realmente falar se continua acontecendo ou parou, mas a gente teve que adotar por causa desse tipo de acidente.  
**Daniely Luz Santos:** Hoje vocês não sentem os impactos porque vocês criaram uma bolha de dados para vocês. E  
**André Paz:** A  
**Daniely Luz Santos:** aí,  
**André Paz:** gente  
**Daniely Luz Santos:** se  
**André Paz:** teve  
**Daniely Luz Santos:** a gente  
**André Paz:** que  
**Daniely Luz Santos:** for  
**André Paz:** criar  
**Daniely Luz Santos:** a bolha,  
**André Paz:** o nosso  
**Daniely Luz Santos:** a gente não  
**André Paz:** municípo.  
**Daniely Luz Santos:** sabe quais são as consequências desse ambiente  
**André Paz:** Exatamente  
**Daniely Luz Santos:** mais controlado.  
**André Paz:** isso.  
**Valdeli Moscatelli:** Porque pelo pelo passado que acontecia asset eh e person, né, eh as versões, a cada nova versão, ela não fica com a pessoa que assinou o contrato, ela fica com o nome do lead. Então, uma vez é a esposa que colocou o CPF, aí depois foi o marido que testou. Então, toda a informação que foi sendo jogada de lead, ela foi sendo cadastrada. E aí a versão a gente não sabe, nunca é a primeira, dificilmente eu acho que é a primeira, né? Então tem tem assim, é muito louco quando a gente saiu de para montar colateral, a gente via os carros assim, sabe, de uma Brasília podia mudar para combi, que foi para uma Ferrari.  
   
 

### 01:05:47

   
**Valdeli Moscatelli:** Eh, era um negócio assim muito maluco. Então, a gente teve assim muito trabalho para para achar a versão correta, guardar a versão correta e usar essa informação. Então, o histórico, eh, Henrique que você continuou era isso. As informações de leads se misturavam com informações de fato do cliente que assinou com a informação do contrato. E pra gente o que importa é a informação do contrato. E depois em pós- originação, a primeira informação importante é a que tá no contrato e depois  
**Aurelio Saraiva:** He.  
**Valdeli Moscatelli:** são as tentativas, né, que aí tem esses birôs, eh, tem um contato quente, aí ela vai sendo eh incrementada para ter um contato de cobrança. Então, por isso que parece esquisito, né? Mas a mesma pessoa, ela pode ter um monte de contatos aí por conta desse histórico,  
**Daniely Luz Santos:** Eu  
**Valdeli Moscatelli:** tá?  
**Aurelio Saraiva:** Tá  
**Daniely Luz Santos:** acho  
**Aurelio Saraiva:** legal.  
**Daniely Luz Santos:** que eu  
**Valdeli Moscatelli:** Yeah.  
**Daniely Luz Santos:** tenho algum, acho que até algumas marcações de casos que vocês passaram, foram passando para mim lá em março do ano passado, enquanto não tinha aquele bloqueio.  
   
 

### 01:06:49

   
**Daniely Luz Santos:** A gente pode até usar alguns casos para estressar cenários e validar se a solução que a gente pensar aqui em personar para pras versões.  
**Aurelio Saraiva:** Tá? Você puderem passar esses casos aí, ô Dani, para eu até dar uma olhada no histórico dessa da dessas prestas, entender mais que aconteceu, tá? Eh, o CPF  
**Daniely Luz Santos:** Sim, sim.  
**Aurelio Saraiva:** se  
**Daniely Luz Santos:** Vou pegar  
**Aurelio Saraiva:** não muda  
**Daniely Luz Santos:** aqui.  
**Aurelio Saraiva:** os dados se que muda assim, eu posso mudar os dados que eu fizer lá, tá? Eh, mas aí, ô ô, pais, a gente estressa mais esse caso aí. Vamos puxar uma uma agenda só sobre esse esse ponto aí, eh, de como é que a gente poderia fazer essa migração de dados e de estressar esses dados, esses cenários aí.  
**André Paz:** Beleza.  
**Daniely Luz Santos:** Service V2,  
**Henrique Luiz Sousa:** Mas  
**Daniely Luz Santos:** né?  
**Henrique Luiz Sousa:** vem,  
**Daniely Luz Santos:** Service  
**Henrique Luiz Sousa:** o entendimento  
**Daniely Luz Santos:** board V2.  
**Henrique Luiz Sousa:** aqui, né, acho que o entendimento aqui, só pra gente alinhar, é que um person ID deveria ter sempre o mesmo CPF, né?  
   
 

### 01:07:42

   
**Henrique Luiz Sousa:** Isso não deveria acontecer. Boa.  
**André Paz:** O caso de person, eu preciso checar ali o que que foi que aconteceu, as referências que a gente teve. Pode ser que a gente tenha experimentado muito mais o exemplo que a Val comentou, que na tentativa de trabalhar com uma versão de dados cadastrais atualizados, a gente tenha percebido que a atualização cadastral recebeu dados de um lead em que a pessoa tava fornecendo outras informações ou, enfim, eh, né, usou ali, digitou um CPF errado e preencheu um cadastro errado. Aí eu preciso conferir o caso de asset. Eu lembro que eu tenho assim, a gente chegou a mapear casos de múltiplos contratos que receberam o mesmo asset platform ID, modelando car veículos completamente distintos. Esse eu me lembro que aconteceu. A gente não tinha uma checagem ali de que o asset não podia ter trocado de chassi, por exemplo, ou de placa ou alguma coisa do gênero. E a gente chegou a ter, se eu não me engano, tinha um ACID que chegou a participar de pelo menos 20 contratos, representando veículos diferentes.  
**Aurelio Saraiva:** Caramba.  
**Andrew Edberg:** Acet, acet, eu tava lá um pouquinho, né? A gente teve  
**Valdeli Moscatelli:** O  
**Andrew Edberg:** que  
   
 

### 01:08:55

   
**Valdeli Moscatelli:** louco,  
**Andrew Edberg:** teve que excluir o banco de produção umas cinco vezes, tá? E recriar de novo por conta de asset lá no colátero,  
**Valdeli Moscatelli:** você  
**Andrew Edberg:** né?  
**Valdeli Moscatelli:** imagina  
**Andrew Edberg:** Porque  
**Valdeli Moscatelli:** os  
**Andrew Edberg:** tinha  
**Valdeli Moscatelli:** bo.  
**Andrew Edberg:** esses negócios aí,  
**Valdeli Moscatelli:** A gente chegou a  
**Andrew Edberg:** era  
**Valdeli Moscatelli:** ter,  
**Andrew Edberg:** um negócio  
**Valdeli Moscatelli:** imagina no aplicativo, o cliente abriu o aplicativo e ele olhava o carro que não era dele. Ó, a gente já passou por poucas e boas. Tem muitas histórias aqui, gente, muitas histórias.  
**Andrew Edberg:** Olha,  
**Aurelio Saraiva:** Per  
**Andrew Edberg:** isso aqui é um caso, ó, rapidinho, só para desculpa, ó, esse daqui, ó. A BVS fez um apontamento. Put, ah, por que que é inglês? Porque a BVS é uma solução gringa, né? Eles batem numa solução gringa e tudo é inglês. Mas olha aqui, ó, o nome não dá met ou não corresponde com o registro da síntese. Então, provavelmente esse cara aqui não é o dono desse CPF.  
   
 

### 01:09:42

   
**Andrew Edberg:** Isso aqui foi de ontem, né? Então a gente mandou negativar esse cara e a BVS já devolveu esse eu pra gente, ó. Esse cara que você tá mandando aí com esse CPF não é essa pessoa. Então já  
**Aurelio Saraiva:** Copia  
**Andrew Edberg:** tem  
**Aurelio Saraiva:** para mim depois.  
**Andrew Edberg:** já tem um, já tem um, já tem um caso aqui que foi ontem, né?  
**Aurelio Saraiva:** cop para mim depois mandar  
**Andrew Edberg:** copiar  
**Aurelio Saraiva:** aqui.  
**Pedro Correia:** É, eu só queria dado tempo aqui, eu queria falar sobre próximos passos, tá? Pra gente não passar tanto. Então, entendo que a próxima conversa a gente vai falar sobre a borda ali entre person. Seria isso?  
**Aurelio Saraiva:** É, é. Eu acho que a gente pode falar de on board, eu acho. Onbard  
**Pedro Correia:** É  
**Aurelio Saraiva:** contrato.  
**Pedro Correia:** a border.  
**Aurelio Saraiva:** Aí a gente  
**Pedro Correia:** É. Tá beleza.  
**Daniely Luz Santos:** A gente tem, a gente tem um papo para daqui 15 dias. Vocês acham que vale a gente antecipar para fazer na próxima quarta? Que vocês acham ou deixa?  
**Aurelio Saraiva:** voltaria paraa próxima quarta. Eu acho que ele quer queridiana.  
**Daniely Luz Santos:** Então, já vou,  
**André Paz:** Daqui  
**Daniely Luz Santos:** eu já tô  
**André Paz:** 15  
**Daniely Luz Santos:** puxando  
**André Paz:** dias  
**Daniely Luz Santos:** aqui, tá,  
**André Paz:** eu vouar  
**Daniely Luz Santos:** Pedro?  
**André Paz:** de férias. Eu para eu participar tem que ser semana que vem.  
**Pedro Correia:** Ah, então beleza.  
**Daniely Luz Santos:** Já, já  
**Pedro Correia:** Opaz.  
**Daniely Luz Santos:** tá ajustada a agenda. Vou mandar com todo mundo aqui. Aí todo mundo já sabe o contexto. Se tiver alguém que acha que não faz sentido, só não participar. Beleza, já mandei, gente, qualquer coisa.  
   
 

### A transcrição foi encerrada após 01:11:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
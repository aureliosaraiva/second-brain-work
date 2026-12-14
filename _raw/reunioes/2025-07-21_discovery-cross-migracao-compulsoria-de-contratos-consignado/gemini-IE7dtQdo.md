# ð Anotações  

 21 de jul. de 2025

## Discovery Cross Migração Compulsória de Contratos Consignado

Convidados [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Vanessa Tsubone](mailto:vanessa.tsubone@creditas.com) [Elisa Basbaum De Souza Vieira](mailto:elisa.vieira@creditas.com) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Carine Alexandra Rio Grande Esnaola](mailto:carine.esnaola@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Isabela Machado](mailto:isabela.machado@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com.br) [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Walkirya Silva](mailto:walkirya.silva@creditas.com) [Alexandre Santos](mailto:alexandre.santos1@creditas.com) [Hudson Silva](mailto:hudson.santos1@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Iarema De Lima Soares](mailto:iarema.soares@creditas.com) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Isabelle Baldussi Chagas](mailto:isabelle.chagas@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Marcos Borba](mailto:marcos.borba@creditas.com) [~~Miriam Komatsu~~](mailto:miriam.komatsu@creditas.com) [~~Maria Luíza Amado Servilhano~~](mailto:maria.servilhano@creditas.com)

Anexos [Discovery Cross Migração Compulsória de Contratos Consignado](https://www.google.com/calendar/event?eid=MHZzNjNwM2huaXVqdThyZ2UwZTJxcXAyOGEgaHVkc29uLnNhbnRvczFAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.tex2a7wn6ay) 

  

### Resumo

Hudson Silva discutiu a migração compulsória de contratos de "benefits" para "Finops" até 21 de agosto, vital para evitar a perda de elegibilidade e repasse de empresas. Gabriela Marques e Hudson Silva relembraram que a tentativa anterior falhou em integrar contratos da "Sinal" ou anteriores a uma "data X", sugerindo Valdeli Moscatelli que a "data X" pode ser o início dos desembolsos pela SCD. Gabriela Marques e Ivan Domingos Francisco destacaram que uma nova API será usada, a taxa não precisa ser alterada, nem biometria ou novo contrato.

Ana Lucia propôs analisar a volumetria dos contratos para identificar quais seriam mais complexos ou teriam maior probabilidade de sucesso na migração. Valdeli Moscatelli sugeriu focar nos contratos ativos devido ao prejuízo direto, enquanto os rescindidos, embora em grande volume, podem ser tratados com iniciativas de portabilidade. Andrew Edberg ressaltou problemas com os 124.000 contratos rescindidos, muitos renegociados e não refletidos no sistema, enquanto Andrew Edberg, Ivan Domingos Francisco e Hudson Silva discutiram as diferenças entre renegociações em diferentes sistemas.

Hudson Silva sugeriu um card para consistência de cálculos e um "bypass" para o cálculo por produto, enquanto Fábio Margulies sugeriu marretar o valor da parcela. Vanessa Tsubone propôs "parcela fantasma" ou Creditas assumir a diferença como prejuízo. Hudson Silva e Fábio Margulies discutiram a necessidade de ajustar as datas de vencimento em Finops e Valdeli Moscatelli explicou que a carência é sistêmica, não para o cliente. Hudson Silva e Walkirya Silva divergiram sobre a necessidade de adequação de cobrança e tipo de produto em Finops.

Valdeli Moscatelli e Hudson Silva debateram se as decisões sobre o cálculo dos contratos são de negócio ou viabilidade técnica. Vanessa Tsubone sugeriu alternativas para a migração que não envolvam "chumbar" todas as variáveis de cálculo, como a opção de lançar a diferença de saldo devedor como prejuízo ou lucro para a Creditas. Hudson Silva, Isabela Machado e Fábio Margulies discutiram problemas com a "parcela balão" de iPhones. Hudson Silva pediu a Isabela Machado para levantar números e dados sobre os ativos, diferenciando "só sinal", "reestruturação" e "ativo liso", e Hudson Silva e Valdeli Moscatelli discutiram as decisões de negócio para nortear as decisões de produto e tecnologia.

Hudson Silva e Fábio Margulies discutiram categorias de contratos ("ativo não renegociado", "ativo renegociado", "rescindidos") e inadimplência PJ. Valdeli Moscatelli e Hudson Silva debateram se a averbação deveria ocorrer antes ou depois de "tombar" o contrato. Valdeli Moscatelli também explicou o impacto da migração no collection, e Isabela Machado ressaltou a celeridade crucial em collection para lidar com o aumento de rescisões. Ivan Domingos Francisco e Andrew Edberg reiteraram que a equipe deve decidir o que é aceitável em termos de divergência de cálculos.

### Detalhes

  - **Migração Compulsória de Contratos** Hudson Silva iniciou a discussão sobre a necessidade de uma migração compulsória de contratos, especificamente de "benefits" para "Finops", com prazo até 21 de agosto para entrar em produção. Esta migração é crucial, pois, caso contrário, os contratos perderão elegibilidade e a empresa deixará de ter repasse das empresas, transformando-se em empréstimos pessoais ([00:08:39](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.1yk8f0spno9o)).
  - **Desafios da Migração Anterior** Gabriela Marques e Hudson Silva relembraram que a tentativa anterior de migração não conseguiu integrar contratos originados pela "Sinal" ou anteriores a uma "data X" específica em Finops, devido a restrições de tempo e à complexidade dos cálculos antigos. Valdeli Moscatelli sugeriu que essa "data X" pode ser o momento em que a empresa começou a fazer os desembolsos pela SCD, usando a plataforma de pricing onde o cálculo já estava em Finops ([00:01:21](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.5ii6rk5apxja)) ([00:09:57](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.vdqyvu7tzmzt)).
  - **Planejamento e Cenários** Gabriela Marques sugeriu que a equipe deve identificar os entraves do passado para não repeti-los e que, devido à falta de definições claras da "Data Prév", é necessário criar cenários hipotéticos baseados em premissas e, assim, já ter soluções prontas para diferentes situações quando o manual e a portaria forem divulgados ([00:01:21](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.5ii6rk5apxja)). Hudson Silva concordou, enfatizando a importância de não ficar refém da falta de definições externas ([00:02:48](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.4pq024t3ozip)).
  - **Certezas e Incertezas Atuais** Gabriela Marques e Ivan Domingos Francisco destacaram algumas certezas sobre a migração: haverá uma nova API em um ambiente separado para envio de informações, a taxa não precisa ser alterada, e não será necessária biometria ou a assinatura de um novo contrato pelo cliente ([00:02:48](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.4pq024t3ozip)). Além disso, o contrato herdará a data de contratação, e a averbação seguirá essa lógica para prioridade em caso de estouro de margem ([00:03:35](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.5v1rhkbmjbm)).
  - **Análise Volumétrica e Segmentação de Contratos** Ana Lucia propôs analisar a volumetria dos contratos para identificar quais têm maior probabilidade de sucesso na migração (aqueles originados pela SCD e com motor de risco), e quais seriam mais complexos (anteriores às alterações ou reestruturados) ([00:04:52](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.oie2nslv5ofi)). Isabela Machado e Ivan Domingos Francisco apoiaram a ideia, sugerindo segmentar esses clusters e levantar regras para dimensionar os contratos que terão problemas de divergência ([00:06:15](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.xka053knpr79)).
  - **Contratos Rescindidos e Ativos** Valdeli Moscatelli sugeriu focar prioritariamente nos contratos ativos, pois a perda deles significaria um prejuízo direto, enquanto os contratos rescindidos, embora em grande volume, já estão "perdidos" em termos de vínculo ativo e podem ser tratados com iniciativas de portabilidade de vínculo ([00:17:41](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.hejjq3k1bppy)). Isabela Machado e Isabelle Baldussi Chagas concordaram que os ativos são a urgência principal, e a migração de rescindidos pode ser uma questão interna de organização futura, dependendo das diretrizes da Data Prév ([00:19:58](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.dwcfazezlunl)).
  - **Contratos Renegociados e Legado** Andrew Edberg levantou o problema dos 124.000 contratos rescindidos, muitos dos quais são renegociados e não têm suas renegociações refletidas no sistema atual ([00:14:06](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.21wj2zmf29xc)). Ele explicou que a equipe de engenharia já está analisando um dump do banco de dados para entender como esses contratos se relacionam ([00:15:19](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.pppd395hgozm)). Andrew Edberg também ressaltou que as novas renegociações feitas após a migração para o "Recupera" provavelmente não terão problemas de cálculo ([00:16:29](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.6cutjbc60msn)).
  - **Consistência de Cálculos e Soluções Técnicas** Hudson Silva sugeriu a criação de um card para abordar a consciência de cálculos e Fábio Margulies levantou a questão dos contratos renegociados com parcelas "banguelas" ou balão, questionando se poderiam ser on-boarded em Finops ([00:16:29](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.6cutjbc60msn)) ([00:24:27](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.id4qn93sqpkc)). Hudson Silva propôs um "bypass" de cálculo por produto para simplificar o processo, enquanto Fábio Margulies sugeriu marretar o valor da parcela, cadastrar os parâmetros do contrato e evitar validações rigorosas por questões de segurança ([00:25:44](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.khms606vzm3l)).
  - **Alternativas para o Cálculo de Parcelas** Gabriela Marques sugeriu duas situações hipotéticas: uma onde o fluxo do contrato permanece estático e outra onde as datas de vencimento podem ser alteradas, usando a calculadora de Finops para refazer os cálculos e o contrato se encaixar no sistema, apoiada por previsão legal ([00:28:16](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.3wwuo0dgo7xq)). Vanessa Tsubone propôs uma alternativa de "parcela fantasma" ou "invisível" para absorver a diferença de saldo devedor, ou ainda, que a Creditas assuma essa diferença como prejuízo ou lucro ([00:52:23](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.eceva789ux30)) ([00:54:41](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.a2momnv1h0es)).
  - **Avaliação do Volume e Estratégia de Convívio** Ana Lucia enfatizou a importância de quantificar quantos contratos ativos migrarão sem problemas e quantos podem apresentar divergências, para definir estratégias e avaliar a viabilidade de "bordar" contratos complexos em Finops ou, em último caso, mantê-los no sistema "admin" por um período determinado ([00:34:03](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.ubuv49tu8vkg)). Isabela Machado informou que há cerca de 70.000 contratos que deveriam seguir um fluxo simples, representando 73% do total, e que a leitura rápida da situação será crucial para decidir se os sistemas precisarão conviver simultaneamente ([00:35:27](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.rvvghiiz5y0i)).
  - **Ajustes de Datas de Vencimento e Regras** Hudson Silva e Fábio Margulies destacaram a necessidade de ajustar as datas de vencimento dos contratos em Finops, pois os contratos antigos vencem em dias diferentes. Eles discutiram se seria viável fazer um "bypass" de regras ou se seria melhor "apagar" o que existe e refazer tudo novamente ([00:36:38](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.6umke86363x9)).
  - **Carência no Tombamento Compulsório** Valdeli Moscatelli compartilhou um print da Tata Prév explicando que, para evitar lacunas nos descontos em folha, é recomendado que a instituição avalie, caso a caso, se uma parcela ainda deve ser enviada pela metodologia antiga, mesmo com o novo contrato já cadastrado na nova plataforma ([00:43:28](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.y6iotdayhk1p)). Vanessa Tsubone esclareceu que a carência não existe para o cliente, mas sim sistemicamente, para garantir a continuidade do desconto, com a última parcela sendo paga via boleto ([00:46:05](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.qlyh9fniufoh)).
  - **Adequação de Cobrança e Tipo de Produto** Hudson Silva levantou a questão da necessidade de alterar o tipo de produto em Finops para "e-consignado" e adequar a cobrança em "billing", além de desativar a integração entre "admin" e Finops após a migração ([00:47:18](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.ejc9ypa9j7h6)). Walkirya Silva, entretanto, argumentou que se o contrato estiver na Data Prév e a cobrança seguir o fluxo normal, a empresa será responsável pelo recolhimento do valor, não necessitando de adequação por parte da Creditas ([00:48:25](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.w8fcjhhxgjoi)).
  - **Decisões de Negócio vs. Viabilidade Técnica** Valdeli Moscatelli afirmou que a decisão sobre o cálculo dos contratos não é do "Pai", mas sim uma definição de negócio que a equipe deve tomar, como, por exemplo, pegar o saldo devedor e fazer um novo plano de parcelas ([00:49:41](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.51ogr1qxlvt5)). Hudson Silva concordou que muitas definições são de negócio, mas ressaltou a preocupação com a viabilidade técnica, pois uma decisão de negócio pode não ser tecnicamente possível em tempo hábil ([00:51:35](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.bfv6p8youaoi)).
  - **Alternativas e Próximos Passos** Vanessa Tsubone sugeriu explorar alternativas para a migração que não envolvam "chumbar" todas as variáveis de cálculo, como a opção de lançar a diferença de saldo devedor como prejuízo ou lucro para a Creditas. Hudson Silva propôs discutir isso no próximo papo técnico, enfatizando a importância de confrontar os cálculos dos contratos em Finops com os do "admin" para decidir se vale a pena refazer tudo ([00:52:23](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.eceva789ux30)) ([00:54:41](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.a2momnv1h0es)). Ivan Domingos Francisco e Andrew Edberg reiteraram que a decisão sobre o que é aceitável em termos de divergência de cálculos deve ser tomada pela equipe ([00:55:49](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.99cy2ixsvtu7)).
  - **Parcela Balão e Dívidas de iPhone** Fabio Margulies, Hudson Silva e Isabela Machado discutiram problemas com a "parcela balão" de iPhones, onde os usuários continuam pagando mesmo após o aparelho ser roubado ou danificado. Isabela Machado mencionou que o iPhone "nem existe mais", e Hudson Silva adicionou que o aparelho pode ter sido roubado ou caído na água ([00:59:27](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.k0rxl2uq91aw)).
  - **Levantamento de Dados e Ativos** Hudson Silva pediu a Isabela Machado para levantar números e dados sobre os ativos, diferenciando entre "só sinal", "reestruturação" e "ativo liso" (ativo sem negociação BSP) ([00:59:27](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.k0rxl2uq91aw)). Isabela Machado focou em ativos, não incluindo os rescindidos inicialmente, mas mencionou que pode gerar dados sobre eles também ([01:00:27](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.v55vd5ww54s)). A data de corte para o Tiger Team e casos antigos, possivelmente de janeiro de 2024 ou antes, foi um ponto de discussão entre Hudson Silva, Isabela Machado e Valdeli Moscatelli, buscando entender quais ativos seriam incluídos ([01:01:13](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.eilmu6n03ptv)).
  - **Decisões de Negócio e Impacto Tecnológico** Hudson Silva enfatizou a importância de definir as decisões de negócio para nortear as decisões de produto e tecnologia. Ele destacou que a falta de clareza nas decisões de negócio dificulta a condução do "discover". Valdeli Moscatelli também reforçou a relevância de definir as decisões de negócio para o futuro do projeto ([01:01:46](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.hum86uvj1ehv)).
  - **Tipos de Contrato e Inadimplência** Hudson Silva e Fabio Margulies discutiram as categorias de contratos: "ativo não renegociado", "ativo renegociado" e "rescindidos" ([01:04:44](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.pnigll83vu7t)). Eles também abordaram a inadimplência, incluindo a inadimplência PJ (quando a empresa não repassa o pagamento), que exige um cuidado especial para não negativar o cliente ([01:05:28](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.fdirtzncroou)). Walkirya Silva questionou se esses casos de inadimplência PJ poderiam ser inseridos como "consignado rescindido" em Finops, mas Fabio Margulies ressaltou a necessidade de garantir que as marcações corretas sejam feitas para diferenciar a inadimplência da PJ da PF ([01:07:11](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.5mcpdla0s5jp)).
  - **Averbação e Transição de Contratos** Hudson Silva e Valdeli Moscatelli discutiram se a averbação (confirmação do contrato) deveria ocorrer antes ou depois de "tombar" o contrato para o novo sistema. Valdeli Moscatelli sugeriu que a averbação deveria ser feita primeiro para garantir que a migração ocorra sem problemas, mencionando que a API de tombamento seria similar à de averbação, mas sem as restrições do "data prév" ([01:09:12](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.uwd1amva702)). Eles também mencionaram que a responsabilidade pela averbação recairia sobre as equipes de BU ou One, liberando a BSP ([01:10:08](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.595lxllqwf09)).
  - **Impacto da Migração Compulsória no Collection** Hudson Silva perguntou sobre o impacto da migração compulsória no collection, e Valdeli Moscatelli explicou que os ativos já em Finops não seriam afetados, pois o fluxo de "recupera" para rescindidos já funciona ([01:10:08](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.595lxllqwf09)). Isabela Machado ressaltou que a celeridade em collection é crucial, pois as novas rescisões do novo consignado aumentarão rapidamente o portfólio de rescindidos, necessitando de ações no backlog como negativação, comunicação e renegociação ([01:10:59](https://docs.google.com/document/d/1hiiXKISSEtZcIaVT2t4Hn817oEMpbzFEUUSIE7dtQdo/edit?ouid=108913238464406425154#heading=h.8t63dgw169v)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Xaiec7p4mwF2GAMO471DDxIWOAIIigIgABgFCA)

# ð Transcrição  

 21 de jul. de 2025

## Discovery Cross Migração Compulsória de Contratos Consignado - Transcrição

### 00:00:00

   
**Hudson Silva:** Miguel X9.  
**Elisa Basbaum De Souza Vieira:** já mudou seu Google para português,  
**Hudson Silva:** Mudei, cara.  
**Elisa Basbaum De Souza Vieira:** certo? Ah, boa.  
**Hudson Silva:** Eu eu fui meio burro também, né? Não tinha pensado nisso, galera. Eu queria um Miro aqui, mas tipo assim, tá 100% cru, mas a ideia é a gente alimentando ele com com as áreas que que a gente vai afetar, tá? Conto com a colaboração de vocês aí. M.  
**Gabriela Marques:** Mas qual que é a ideia aqui, gente vai passando área por área e fazendo um brainstorming de impacto? O que que você pensou?  
**Hudson Silva:** É isso, Gabi. Pensei exatamente nisso. Muito semelhante que a gente fez no tombamento lá no começo, quando a gente fez tombamento sem compulsório, né? A gente, cara, botou todo mundo na sala, eh, as áreas foram levantando os pontos, mas eu acho que aqui a gente pode muito mais focar no na etapa da migração de de benefits para Finops, né? Acho que é o mais crítico, porque uma vez os contratos estem finops ali, eh, a gente consegue lidar muito mais fácil com eles, né? E o processo  
   
 

### 00:01:21

   
**Gabriela Marques:** Eh,  
**Hudson Silva:** de natural.  
**Gabriela Marques:** aud, eu acho que a gente poderia fazer algumas coisas aqui, talvez, tipo, que ajudem. Primeiro, a gente sabe por que a gente não conseguiu no passado. Então, talvez seja legal a gente recapitular e falar: "Cara, por que que a gente não conseguiu quando a gente tentou? O que que o qual foi o entrave?" Que aí a gente já sabe qual é o  
**Hudson Silva:** Já  
**Gabriela Marques:** problema.  
**Hudson Silva:** vai, já mira nele, né?  
**Gabriela Marques:** Isso. E e assim, e agora não tem essa da gente não conseguir,  
**Hudson Silva:** Вот  
**Gabriela Marques:** vai ter que conseguir. E aí eu acho que a segunda coisa é talvez tenhamos várias soluções para esse problema, só que essas várias soluções talvez dependam de algumas premissas da Tata Prév que a gente ainda não tem. E aí eu não acho que vale a gente ficar esperando a data prév soltar alguma coisa pra gente falar: "Ah, beleza, agora vamos começar". Tipo, não. Então, talvez a gente já tenha que, enfim, colocar essas premissas aqui e a gente vai criando cenários. Se data prévudar número do contrato, a solução é essa. Se data prévudar número de contrato, tal coisa acontece.  
**Hudson Silva:** Perfeito,  
**Gabriela Marques:** atualização no fundo deeném, entendeu?  
   
 

### 00:02:48

   
**Hudson Silva:** perfeito.  
**Gabriela Marques:** Porque aí quando eles soltarem o manual e a portaria, a gente já vai no caso de uso que a gente colocou a premissa que a gente achava que era. Deu para entender? Ok.  
**Hudson Silva:** Super claro, Gabi. Acho que falta muita definição deles ainda que não quer ficar refém. O ponto é isso, né?  
**Ivan Domingos Francisco:** Mas já tem algumas certezas, alguma coisa assim, algumas certezas ou ou  
**Gabriela Marques:** Au,  
**Hudson Silva:** Algumas  
**Ivan Domingos Francisco:** nada  
**Gabriela Marques:** au.  
**Ivan Domingos Francisco:** ainda  
**Hudson Silva:** tem. Vai ter que ser feita até o dia 21.  
**Ivan Domingos Francisco:** tá tirando da data.  
**Hudson Silva:** É,  
**Ivan Domingos Francisco:** Essa é que  
**Hudson Silva:** essa é a  
**Ivan Domingos Francisco:** essa  
**Hudson Silva:** principal  
**Ivan Domingos Francisco:** não conta,  
**Hudson Silva:** certeza. Sim. Eh,  
**Isabela Machado:** Vai ter que ser feito.  
**Hudson Silva:** vai ter que ser feito até o  
**Gabriela Marques:** Não,  
**Hudson Silva:** dia  
**Ivan Domingos Francisco:** tá?  
**Hudson Silva:** 20ar  
**Gabriela Marques:** ó, o que que a gente o que que a gente sabe? Vai ter uma API nova. é um ambiente,  
**Hudson Silva:** quadra de certezas aqui. Então, Угу.  
**Gabriela Marques:** é um ambiente separado, isolado do ambiente do dia a dia.  
   
 

### 00:03:35

   
**Gabriela Marques:** Então, a gente vai ter que enviar informações nessa API. Aí depois a gente vai vai ter que pensar qual time vai fazer esse envio dessas informações, se vai ser FINOPS, enfim, se vai ser collections. Aí eu acho que é outra discussão. Eh, aí tem a data, né, que o Wood comentou. Outra coisa que a gente sabe, não precisa mexer na taxa. Então, a taxa, ela pode permanecer a mesma que ela é hoje. Eh,  
**Ana Lucia:** precisa de biometria, documentos  
**Gabriela Marques:** isso  
**Ana Lucia:** essas coisas,  
**Ivan Domingos Francisco:** документация  
**Ana Lucia:** né?  
**Ivan Domingos Francisco:** Ja.  
**Gabriela Marques:** não precisa. Todos esses checks, eles eles vão dar bypass. Então,  
**Marcela Mele Lucato Siffert:** não  
**Gabriela Marques:** o contrato,  
**Marcela Mele Lucato Siffert:** vai ter que assinar contrato novo também, né?  
**Gabriela Marques:** isso, o contrato, o cliente não precisa assinar um contrato novo.  
**Hudson Silva:** Vou  
**Gabriela Marques:** Eh,  
**Hudson Silva:** organizar  
**Gabriela Marques:** o contrato ele fala, desculpa,  
**Hudson Silva:** não tô falando que eu vou organizar depois jogando  
**Gabriela Marques:** tá?  
**Hudson Silva:** aqui depois.  
**Gabriela Marques:** O contrato ele herda a data de contratação e a averbação ela segue a lógica de data de contratação desse contrato. Então, se o cliente estourar a margem, vai  
   
 

### 00:04:52

   
**Ivan Domingos Francisco:** Так.  
**Gabriela Marques:** estourar a margem nos últimos IFs que deram consignado para ele. Então, não é quem averba primeiro, não tem nada a ver. Você não precisa sair correndo para ver um contrato. é se o seu contrato foi contratado numa data anterior a uma outra instituição financeira, a sua verbação, ela tem prioridade.  
**Ivan Domingos Francisco:** Entendi.  
**Hudson Silva:** Resumindo, uma baita treta aqui que a gente vai se meter, tá?  
**Ivan Domingos Francisco:** Sim.  
**Hudson Silva:** Mas vamos. O que quer falar aí na L? Deu, deu, deu M.  
**Ana Lucia:** Uma coisa que eu tava pensando aqui com os meus botões que não tem, eh,  
**Apresentação de Hudson Silva:** Er  
**Ana Lucia:** a gente fala muito dos casos que foi difícil tomar para Finops, a gente não conseguiu e etc, mas eu imagino que tem uma volumetria de contratos que a gente já originou pela SCD, usando a plataforma de pricing, batendo no motor de risco. Então, uma dúvida que eu tenho é desse volume todo que a gente fala aqui, a gente conseguiria separar por data que foi originado ou algo do tipo a a porcentagem que tem mais probabilidade de ir bem e não dar muito trabalho e qual seria uma porcentagem que seria mais complicada, porque foi anterior a essas alterações todas, sabe?  
   
 

### 00:06:15

   
**Ana Lucia:** M.  
**Isabela Machado:** Ô, Nalu, eu acho ótima a sua provocação, tá? Porque até no primeiro papo que que eu participei na semana passada, o o pessoal até levantou esse ponto de, ah, tinha divergência de cálculo, etc. Mas eu acho que tem uma massa assim que a gente não vai ter isso e que para acho que já dá um conforto de saber quanto que é esse número ou não, né? Pode dar uma preocupação se for 5%, mas quem  
**Ana Lucia:** A gente vê  
**Isabela Machado:** sabe  
**Ana Lucia:** que tem  
**Isabela Machado:** é  
**Ana Lucia:** três  
**Isabela Machado:** 80.  
**Ana Lucia:** contrat bom aí.  
**Isabela Machado:** Mas provavelmente vão ter algumas coisas que a gente vai a acabar descobrindo, que é, por exemplo, a reestruturação do legado. Gente, a gente chumbava no admin, não existe cálculo feito pelo admin, era chumbado. Assim, eu ouso dizer que todos os contratos que passaram por uma reestruturação vai vão dar divergência, vai ser um dos casos que vão dar problema ali para migrar para FOPS, que dá que não daria a migração perfeita. Mas talvez a gente conseguir segmentando esses esses clusters, tá gente? Até se vocês tiverem regras assim que vocês saibam de cabeça, até eu consigo ajudar a gente dimensionando esse negócio, tá?  
   
 

### 00:07:25

   
**Ivan Domingos Francisco:** Acho que  
**Isabela Machado:** Yeah.  
**Ivan Domingos Francisco:** já coloca no risco lá, né? Acho que na coloninha ali.  
**Hudson Silva:** Tem um tem um ponto aí, tem um ponto aí também, Isa que a gente comentando reistão, tem esse ponto. Existe um legado disso sinal, por exemplo, que a carência era feita em juro simples. Cara, se a gente botar esse contrato ativo bonitinho, a gente pagou todas as parcelas, já vai quebrar aqui. Eh, então, cara, acho que é um ponto que a gente vai precisar quebrar a cabeça ali com esses caras, né?  
**Ana Lucia:** muito.  
**Isabela Machado:** Eu  
**Hudson Silva:** Não, não tenho clareza. Nal pode levantar esse número  
**Isabela Machado:** ouso dizer que Boa parte já tá rescindido na Lu, mas eu posso estar sendo otimista. Eu a gente consegue olhar, tá gente?  
**Valdeli Moscatelli:** Vamos colocar um lugarzinho de de questões pra gente responder num próximo bate-papo.  
**Hudson Silva:** aqui, ó. Gente, bora lá. Eh, acho que entrou bastante gente aqui. Vamos só, pô, fazer um apanhadão aqui e a gente já parte pro para paraa ideec do papo. Eh, a gente recebeu aqui uma a a a novidade aqui que a gente vai precisar fazer uma migração compulsória, né?  
   
 

### 00:08:39

   
**Hudson Silva:** Só prar todo mundo na mesma página. Ela tem uma data ali pro dia 21 de agosto, tá? E a 21 de agosto, cara, que vai entrar em produção, né? Você vocês me corrigem se tiver falando besteira aqui, gente. Ou seja, a gente tem que ter desenvolvido, testado, posto em produção até dia 21 para começar a executar esses caras. Eh, não sei, V. Eh,  
**Gabriela Marques:** A princípio, todos os nossos contratos perdem elegibilidade e a gente fica sem margem averbada. Então eles viram contratos de empréstimo pessoal e a gente para de ter repasse das empresas. É horrível uma  
**Hudson Silva:** é  
**Gabriela Marques:** situação.  
**Hudson Silva:** como se fosse uma sanção ali, então, né? Tipo, eh, e aí, gente, a gente tem alguns números aqui. E aí eu tentei atrás de algumas informações do TIM ali, eh, pedi para Aurélio, pedi pros deves que participaram, eh, a gente levantou algumas situações, tá? Eh, o que que aconteceu no passado, né, só para acho que nem todo mundo tava contextualizado aqui, a gente tinha dois sistemas, né, tinha um sistema de FINOP, sistema da biure de de benefícios e em um momento a gente migrou alguns contratos, a ideia era migrar tudo para pra Finops, tá?  
   
 

### 00:09:57

   
**Hudson Silva:** Então, foi criado um um time à parte ali com uma galera cross ali, o Aurélio era o era o principal, se eu não me engano. Eh, e aí eles trouxeram muitos contratos para cá, tá bom? Só que esse projeto teve uma restrição, tá bom? A gente não conseguiu integrar aqui em FINOPS contratosidos, tá? Contratos que foram originados pela sinal e contratos antes de uma data X. Eu não consegui levantar que data é essa, tá? Imagina que na linha do tempo você tem uma data X de X para trás, esses contratos não entraram aqui, independente de qual de qual bancarizador e se tá ativo, rescindo, ele foi, tá bom? Eh, isso também foi uma restrição, eh, acredito que referente a tempo, tá bom? E aí a ideia,  
**Valdeli Moscatelli:** por conta. Tô tô tentando lembrar, desculpa te interromper.  
**Hudson Silva:** pronto, fica à  
**Valdeli Moscatelli:** Eh,  
**Hudson Silva:** vontade. Ча.  
**Valdeli Moscatelli:** eu acho que foi o momento que a gente começou a fazer o desembolso pela SCD, que aí tinha o cálculo por fins, porque antes o cálculo não tava em FOPS. Então, eu acredito que seje, a Valquiria tá fazendo assim, que seja  
   
 

### 00:11:04

   
**Hudson Silva:** M.  
**Valdeli Moscatelli:** esse essa a data. Contratos novos. Ah, boa, Val. Contratos novos. Então, a partir daquela data tava tudo certo e o passado a gente até ficava assim: "Ah, em algum momento esses contratos vão acabar? Yeah.  
**Hudson Silva:** Boa. Bele aí, tipo, deixa morrer lá, né? Acho que foi, chegou, foi uma ideia dessa, né, cara, deixa morrer relá, uma hora vai acabar, só que a gente não contava que havia uma migração compulsória, que a gente teria que migrar esses caras, né? E aí, ã, a ideia aqui, gente, é a gente falar, pô, sobre prod, né? Isso aqui é uma iniciativa gigantesca que envolve acreditas toda, né? Então, vai ter o pessoal de comunicação, vai ter o pessoal do leitão lá que vai fazer o contato com os RGs, enfim. Aí, a nossa ideia aqui é falar sobre Prodtec, cara, como que a gente como produto, tecnologia vai atuar. E aqui a gente tem uma limitação também de escopo, né, as coisas que a gente vai lidar. E aí eu eu botei algumas algumas tribos aqui que eu que eu entendo que vão ter atividades a serem feitas, tá?  
   
 

### 00:12:11

   
**Hudson Silva:** Eh, a BSP eu não não me recordo se tem muito escopo, mas eu botei ela aqui só pra gente não deixar passar a batida. Eh, e aí a ideia é a gente ir, ã, preenchendo de forma conjunta aqui eh cada fluxozinho de cada tribo, tá bom? Aí isso como vocês preferirem, que a gente pode passar ã tribo por tribo ali. Acho que tem representante de todas elas aqui. Eh, e aí a gente vai avançando nessa etapa, tá bom? Eh, eu levantei alguns números ali que a que a mostrou mais cedo. A gente tem 1200 eh 124.000 1000 contratos recindidos, tá? Ou seja, esse aqui são os principais eh que eu entendo problemas pra gente fazer o onboarding aqui. Esses caras podem ter sido renegociados, esses caras têm podem ter tido contas feitas chumbadas, igual a Isa comentou. Enfim, e desses ativos aqui, eu entendo que eles não têm tanta limitação de integração aqui. Entretanto, eles podem ter sido renegociados também. H eu, pô, sei lá, desses desses 82.000, 1000, cara, um uma porcentagem deles podem ter problema de interação.  
   
 

### 00:13:20

   
**Hudson Silva:** Então, assim, cara, a risco dizer que, sei lá, 70% dos contratos aqui vão tá eh incapacitado de fazer um board naturalmente aqui, né? Então, cara, a gente vai precisar fazer ajuste na plataforma, vai precisar, cara, empurrar ali de alguma forma pro sistema, enfim, a ideia é a gente quebrar a cabeça aqui, tá bom? Aí já passo a palavra para vocês, gente. Depois que a gente pensar nessa questão de pobu finals, tem uma questão de collection, né? Sei que o recupera eh tá tá tá fazendo a cobrança desses caras já, né? A gente já tem uma já tem a integração lá, mas eu não sei se se já tá tudo certo para eles. A ideia é a gente bater esses pontos também, tá? Então,  
**Andrew Edberg:** Não  
**Hudson Silva:** pô,  
**Andrew Edberg:** ia  
**Hudson Silva:** gente, esse aqui foi uma  
**Andrew Edberg:** comentar  
**Hudson Silva:** foi uma  
**Andrew Edberg:** um  
**Hudson Silva:** breve introdução  
**Andrew Edberg:** alguns  
**Hudson Silva:** aqui.  
**Andrew Edberg:** pontos, né?  
**Hudson Silva:** Acho que a gente já  
**Andrew Edberg:** Não  
**Hudson Silva:** pode  
**Andrew Edberg:** sei  
**Hudson Silva:** mergulhar  
**Andrew Edberg:** se a gente vai  
**Hudson Silva:** aqui  
**Andrew Edberg:** começar  
**Hudson Silva:** no no  
**Andrew Edberg:** por collection  
**Hudson Silva:** nos pontos, tá?  
**Andrew Edberg:** na  
**Hudson Silva:** Quer  
   
 

### 00:14:06

   
**Andrew Edberg:** bio,  
**Hudson Silva:** falar aí,  
**Andrew Edberg:** mas  
**Hudson Silva:** Andre?  
**Andrew Edberg:** por exemplo, nesse dentro desses 124.000 recindidos, a a gente teve muito muito trabalho, né? A gente teve muita dor de cabeça nos últimos seis meses aí migração para lá, migração para cá, né? E e sobe na data prévia para lá, exclui da data prévia para cá. A gente que fez todo esse fluxo, né? COB+ recupera eh collections benefits data prévia ali. Dentro desses 124.000 de rescindidos, nós temos um outro problema também. Não sabemos ao certo volume, mas contratos renegociados cuja a renegociação não está refletida em nenhum lugar, nem no admin, nem collections e nem tá perdido em algum lugar. tá na base da está na base do CB+. Nós não conseguimos ainda estreito das informações, né? Não conseguimos recuperar tudo, mas ficou alguma coisa por aí ainda que a gente ainda não conseguiu eh desvendar esse mistério aí, tá? Não sabemos, talvez seja pouco, tá? talvez não seja tão representativo, mas existe esse cenário  
**Hudson Silva:** Tipo, são  
**Andrew Edberg:** que  
**Hudson Silva:** caras que renegociaram pelo COB mais e não subiu para de mim.  
   
 

### 00:15:19

   
**Hudson Silva:** É isso, tipo,  
**Andrew Edberg:** isso não tá refletido nem no admin, nem no uma renegociação ficou travada lá por algum motivo, tá?  
**Hudson Silva:** aí você fala, aí você fala só renegociação ou pagamento também?  
**Andrew Edberg:** É possível que tenha pagamento também.  
**Hudson Silva:** Pagamento,  
**Andrew Edberg:** É possível.  
**Hudson Silva:** cara. Como é que a gente pode pegar esses stories?  
**Ivan Domingos Francisco:** Teria que levantar.  
**Andrew Edberg:** A gente tem, a gente, a gente conseguiu o dump do banco do COBM, tá? tá dentro da Credito, a gente tá na nossa base analítica,  
**Hudson Silva:** Tá bom.  
**Andrew Edberg:** eh, é um SQL Server, tá dentro da base da Minuto. E aí o time de dados conseguiu eh a gente conseguiu acesso à VPN da Minuto para ter acesso ao diagrama de relacionamento de tabelas dentro do SQL Server para poder ver como que essas coisas se relacionam, porque são tabelas muito complexas de analisar diretamente. Eh, e aí a gente já a gente já tem uma iniciativa do nosso lado aqui de engenharia que startou essa avaliação, tá? a gente tá já há algum tempinho fazendo essa análise de dados ali, mas acho que nesse meio tempo aí a gente pode apoiar aí nessa nessa questão.  
**Hudson Silva:** Você fala  
**Andrew Edberg:** Eh,  
**Hudson Silva:** até tipo dia 20 de de agosto assim.  
   
 

### 00:16:29

   
**Andrew Edberg:** aí vai ter que acelerar mais um pouquinho, chamar alguns  
**Hudson Silva:** Boa,  
**Andrew Edberg:** especialistas ali para ajudar a gente na nessa questão do banco lá de dados, tá?  
**Hudson Silva:** pô.  
**Andrew Edberg:** Eh,  
**Hudson Silva:** Valeu  
**Andrew Edberg:** outro  
**Hudson Silva:** por avisar, cara. Eu não fazia ideia disso, tá? Acho  
**Andrew Edberg:** eh aí outro ponto, outro ponto acho que só para facilitar em relação às novas renegas que foram feitas pós COB ali, já tudo certo, oriundas do recupera, eh, a gente tomou a preocupação quando fez a migração do do COB pro Recupera, eh, ter o mesmo comportamento que service, né? Então as renegs, provavelmente as novas pós migração pro Recupera, não terão problemas. A ideia é que a gente não tenha um problema de cálculo da X, não conseguir voltar no valor original do contrato, que era o impacto inicial ali, né? Então não reconhecer. Então, a gente tá falando desses desses problemas de impacto de contratos renegociados legados dos legados ali. Então, provavelmente esses mais antigos nós teremos problemas. Os novos, entendo que não, tá? as novas renegociações pós migração.  
**Hudson Silva:** Tá bom. Boa. Eu eu coloquei um cardzinho aqui para consciência de cálculos, cara, paraa gente ter essa ideia aqui, tá bom?  
   
 

### 00:17:41

   
**Hudson Silva:** Eh, quer falar aí, Val?  
**Valdeli Moscatelli:** Eh, eu queria sugerir aqui que a gente olhasse em cenários, até o Ivan comentou, né, coisas distintas. Uma coisa é contratos rescindidos. Contratos rescindidos a gente pode atacar de várias formas. tem até iniciativa de portabilidade de vínculo, porque se ele tá rescindido, ele pode ter entrado numa outra empresa. Eh, e eles estão sendo cobrados, então eles não estão perdidos e a gente pode ganhar com eles olhando paraa iniciativa de portabilidade de vínculo. O que eu acho, na minha opinião, que a gente poderia focar aqui seriam os contratos que estão ativos, porque se a gente perder os ativos, perdemos, perdemos. O rescindido já tá perdido, ele não tem vínculo, ele não é descontado data prév. Agora os ativos, a gente fazendo a migração, eles vão estar lá sendo eh depositados o dinheiro lá pelo dataprv na caixa. Então esses eu acho que é prioritário pra gente olhar nesses cenários. Hã, e outra sugestão a gente  
**Hudson Silva:** M.  
**Valdeli Moscatelli:** fazer, você colocou FINOPS aí, a caixinha de FINOPs, fazer um levantamento.  
   
 

### 00:18:55

   
**Valdeli Moscatelli:** Quais são os contratos que já estão em FINOPS, que que são de benefícios? Não não do novo consignado, mas do que a gente tem no admin e foi refletido, né? Então, fazer um levantamento, quais são os contratos que estão em FOPS lá, que foram rescindidos e estão lá, que estão ativos e estão lá. Pra gente ter uma noção também se a gente tem que limpar FOPS ou não, como é que tá lá servicing, porque a gente teve no passado aí esse trabalho de migração e a gente não fez ele 100%. Então hoje eu não faço ideia se a gente tá bonitinho. Tenho de todos que estão no admin, todos estão lá em FOPS. Eu acredito que não depois dessa determinada data.  
**Hudson Silva:** Ah, total. V. Inclusive, a gente já pegou  
**Ivan Domingos Francisco:** tem  
**Hudson Silva:** algumas  
**Ivan Domingos Francisco:** consistências, né?  
**Hudson Silva:** de pagamentos lá, por exemplo, pagou lá, não refletiu aqui.  
**Valdeli Moscatelli:** Isso  
**Hudson Silva:** É  
**Valdeli Moscatelli:** porque  
**Hudson Silva:** de fato  
**Valdeli Moscatelli:** era para tá para tá bonitinho, né? E, e aí eu sei que tem essa divergência toda, de  
   
 

### 00:19:58

   
**Ivan Domingos Francisco:** Uma  
**Valdeli Moscatelli:** repente vai valer a pena pagar tudo que tá em  
**Hudson Silva:** fazer  
**Valdeli Moscatelli:** service,  
**Hudson Silva:** tudo de novo, né?  
**Valdeli Moscatelli:** zera, zera tudo, né? A gente tinha deixado lá uma uma marca até vermelha para ninguém utilizar. De repente assim, a solução mais rápida seja limpa tudo que tá lá e aí a gente vai olhar de novo o que tá ativo agora. Então, a minha sugestão é a gente focar agora nos ativos.  
**Isabela Machado:** É.  
**Ivan Domingos Francisco:** dúvida nesses dados. Opa, pode falar.  
**Isabela Machado:** Não, o o que eu ia eu ia falar na linha da van, tá? Da da Val, gente. Van, gente, tô já tô pirando. Ô, Val, que era assim, na minha cabeça, eh, a menos que o dataprévio dê uma surpresa boa pra gente, tá, gente? Porque se o data prév falar: "Ah, vocês vão poder levar o rescendido pro novo vínculo?" Aí eu acho que é onde vai ter o a correria do rescindido. Mas se não tiver isso, honestamente, eu acho que o rescindido é uma eu tô tô pensando aqui, tá, gente?  
   
 

### 00:20:56

   
**Isabela Machado:** Pode ser que não seja só isso, mas é uma comodidade nossa da gente acabar, meio que acabar com a admin, né? Levar tudo para servicing e ficar num lugar centralizado. Porém, são, eu concordo que são urgências bem diferentes. O ativo é o que a gente precisa garantir até essa data. O rescindos, eu acho que aí cabe um a gente tem mais flexibilidade, né? Se eu não vou ter nenhum benefício do datapev, terminar em agosto, terminar em setembro ou outubro, aí é só questão nossa de priorização, alinhamento e perspectiva de ganhos e e do que que a gente tá deixando de fazer para conseguir levar esses rescendidos para lá. Eu acho que é muito mais uma questão nossa interna de optar por tudo, estar em service do que qualquer  
**Isabelle Baldussi Chagas:** O Isa,  
**Isabela Machado:** outra  
**Isabelle Baldussi Chagas:** a gente  
**Isabela Machado:** coisa.  
**Isabelle Baldussi Chagas:** não tem  
**Isabela Machado:** Yeah.  
**Isabelle Baldussi Chagas:** a resposta ainda se a gente vai conseguir migrar compulsoriamente clientes que t novo vínculo, né? Não tem a resposta ainda.  
**Isabela Machado:** Isso não, não temos. O que a gente tem certeza é o ativo, o recindido. Me parece bom demais ser verdade que tem alguma  
   
 

### 00:21:55

   
**Isabelle Baldussi Chagas:** É,  
**Isabela Machado:** coisa para eles, tá gente? M.  
**Isabelle Baldussi Chagas:** se já viesse atualizado seria lindo demais, né? Mas vamos  
**Hudson Silva:** Boa. Acho que Gabi levantou a mão. Quer falar, Gabi? Boa, gente. Então, acho que vale a pena a gente mirar nesse nesse ponto aqui, seguindo a sugestão da Val, da IS aqui, os contratos ativos. Acho que a gente direciona mais o papo, vocês têm razão. Eh, e aí a gente, pô, vamos passar uma por uma aqui, eh, no que a gente tem noção do que tá do que a gente tem hoje, do que a gente precisa para essa migração ser feita. Beleza? Eh, quer falar, Gabi?  
**Gabriela Marques:** Vale a pena separar ativo renegociado e ativo não renegociado? Não sei. Tá.  
**Andrew Edberg:** Vale a pena, vale a pena, vale a pena, porque a gente já ter essa dor aí. Vale a pena separar.  
**Ivan Domingos Francisco:** Sì.  
**Hudson Silva:** Começou um boi grandão, né? Vamos fatear ele.  
**Isabela Machado:** Mas o o ativo não, o renegociação aqui é a reestruturação, né, gente?  
**Gabriela Marques:** É, se teve um  
   
 

### 00:22:56

   
**Isabela Machado:** É,  
**Gabriela Marques:** ativo com uma parcela banguela que a gente  
**Isabela Machado:** é,  
**Gabriela Marques:** jogou pro final,  
**Isabela Machado:** é.  
**Gabriela Marques:** mas  
**Isabela Machado:** M.  
**Gabriela Marques:** para saber se houve alguma mudança ali no fluxo dele. Sì.  
**Fabio Margulies:** Pessoal, cheguei atrasado, desculpa. Eh, vocês estão só primeiro entendendo o o que seria o cronograma, a melhor forma de fazer na migração ou já chegaram a discutir? Porque pela pergunta, Gabi, ah, vale a pena o o renegociado fazer depois? Eh, vocês estão pensando também em metodologia de cálculo conseguir refletir o fluxo de parcela certinho ou não chegaram nesse ponto ainda?  
**Isabela Machado:** Ô, Fábio, a gente não chegou, né, em cálculos.  
**Fabio Margulies:** Tá bom?  
**Isabela Machado:** É que a provocação que a Nalu tinha feito é da gente conseguir entender também o tamanho das coisas, assim, o quanto de contratos a gente já conseguiria migrar de forma mais fluida, sem problemas de cálculos, etc., que hoje a gente honestamente não sabe se é 5% dos contratos ou 80%. Tem  
**Fabio Margulies:** Tá.  
**Isabela Machado:** alguns casos que a gente já falou  
**Fabio Margulies:** Ja.  
**Isabela Machado:** aqui que possivelmente são os casos aonde a gente vai ter que achar alguma solução diferente de cálculo, né, que são contratos que já passaram por alguma reestruturação no legado, porque a gente fazia uma reestruturação chumbada, né, não era com cálculo de nenhuma das plataformas e contratos que foram originados na social, né, então também coisas mais antigas ali que a gente potencialmente vai ter esse problema aí que a gente vai ter que encontrar uma solução paralela ali.  
   
 

### 00:24:27

   
**Fabio Margulies:** Não, beleza. Tá bom, tá claro. Quebrando, quebrando, quebrando em pedaços ali os diferentes tipos de problema que podem aparecer,  
**Hudson Silva:** Boa.  
**Fabio Margulies:** dada a origem de cada problema.  
**Hudson Silva:** Perfeito. Gente, quanto aos aos aos contratos de benefícios aqui, vocês acham que os ativos renegociados eles devem ter com consistência de cálculo? Só se sinal talvez, né? Mais algum?  
**Fabio Margulies:** Então o quando você renegocia essa reestruturação que a gente fazia, a gente jogava a parcela pro final do contrato, eh, incorrendo só juros, a gente não cobrava nada de multa. Eu não sei qual poderia ser o problema. E aí a gente tem casos de contratos que você quebrou em em várias parcelinhas e você vai ter uma última parcela, provavelmente num valor menor. Eu não sei como que é ficar isso, ou no valor menor do que as outras. E você vai ter casos que você tem uma parcela balão lá na frente. Você tem esses dois tipos de contrato. Não sei se isso pode ser algum problema.  
**Hudson Silva:** mesmo para ativo, né?  
**Fabio Margulies:** Sim, ativo.  
**Hudson Silva:** Tá bom. E aí, será que esses casos acho que a Val consegue responder, a gente consegue fazer um board aqui em Finops?  
   
 

### 00:25:44

   
**Hudson Silva:** Tá no M se tiver falando.  
**Valdeli Moscatelli:** A gente tem que levantar. Não sei dizer assim de cabeça. vai entrar de boa.  
**Hudson Silva:** Tá bom. a gente conseguiria, gente, assim, pensando em solução técnica, assim, fazer um um bypass de cálculo por produto, assim, cara, esse produto aqui não valida nada, assim, tipo, poderia fazer sentido por esse caminho,  
**Fabio Margulies:** só marretar o valor de parcela que a gente tem com a data de vencimento e depois cadastrar os parâmetros do contrato, que seria a taxa diária e a taxa mensal.  
**Hudson Silva:** sem  
**Fabio Margulies:** M.  
**Hudson Silva:** fazer xir, sem fazer nada, porque, cara, se a gente for fazer essa, assim, a gente faz tudo isso por segurança, tá gente? assim para evitar que o cliente seja cobrado errado. Enfim, tem fundamento que a gente faz hoje paraos outros produtos, mas para benefícios eu não sei se vale a pena a gente ter esse negócio, sabe?  
**Valdeli Moscatelli:** O a como é que a gente fez o onboarding da BCRED? Não tinha uma planilha, depois a gente fez uma API, porque  
**Hudson Silva:** É,  
**Valdeli Moscatelli:** a BRED  
**Hudson Silva:** foi  
**Valdeli Moscatelli:** era um baita de um problema, né?  
**Hudson Silva:** eu não tava aqui, mas pelo que eu onde eu tava vendo muito tempo atrás, a galera pegou o contrato, abriu, montou uma planilha, botou na mão tudo  
   
 

### 00:26:56

   
**Fabio Margulies:** Eu  
**Hudson Silva:** e a gente chumbou aqui.  
**Fabio Margulies:** eu te falo,  
**Hudson Silva:** Ah, o Fábio, obviamente, o Fábio participou disso.  
**Fabio Margulies:** a gente tinha todo o controle em planilha e aí o João, famoso João, eh, fez o recálculo na mão de todos eles, tanto que alguns nunca bateram, nunca deram pau ali e a gente enfrenta o problema até hoje, mas ele tentou recriar a memória de cálculo e aí a gente, ele conseguiu recriar de vários deles, mas teve uma leva de contratos que ele não conseguiu. E aí acho que eram contratos renegociados e a gente não conseguiu porque a BCRED não mandava pra gente a memória de cálculo, não mandava pra gente o que que tinha sido exatamente refeito naquele contrato. Então a gente não tinha não tinha como fazer, mas  
**Gabriela Marques:** Ó,  
**Fabio Margulies:** a gente  
**Gabriela Marques:** pensando,  
**Fabio Margulies:** validou os contratos. M.  
**Gabriela Marques:** ó, pensando alto aqui, de repente a gente pode criar duas situações hipotéticas, porque a gente não sabe o que vai vir da data préve. A primeira delas é, não vai mudar o fluxo do contrato, ele vai ter que ser estático, ou seja, eu não vou poder mudar data de vencimento, nem parcela, nem nada.  
   
 

### 00:28:16

   
**Gabriela Marques:** E a segunda é posso mudar o fluxo do contrato, eh, para poder, enfim, readequar a data de vencimento, porque o cronograma de pagamento do produto novo é outro e tudo mais. E aí, nessa segunda situação hipotética, o cliente também não assina contrato, tá bom? Não é que vai ter que ter um aditivo, tipo, não, a lei vai respaldar a gente pra gente poder fazer essas alterações. Aí pensando nesse contrato, entrando no sistema e indo na linha da ideia que o que o Wood trouxe de tipo usar uma palavra feia, esquece a Xir tal P, bota o contrato dentro do sistema, porque assim, se ele é um contrato ativo eh adimplente, ele tem um fluxo de pagamento. E aí tô indo num caminho feliz aqui, tá? Ele tem um fluxo de pagamento que ele não vai mais acro juros porque as parcelas já foram calculadas, ele tá fixo. Olha, você vai pagar R$ 100 todo mês. 100, 100, 100. Se o cliente de fato pagar, é lindo, porque você vai colocar esse contrato dentro do sistema, você tira todas as validações e ele vai ter lá o plano de de parcela dele. Aí eu vejo que a gente tem duas implicações. A primeira é se a gente não puder.  
   
 

### 00:29:48

   
**Gabriela Marques:** Mas você não vai ceder? Ele já tá cedido.  
**Hudson Silva:** É fato que ele vai estar sempre no último fundo que isso aí a gente elimina esse risco.  
**Gabriela Marques:** Não, mas aí eu vou entrar no segundo ponto aqui. Esses contratos eles possivelmente em algum momento eles vão sair do Hangá e ir pro end. Não. E uma coisa não tem nada a ver com a outra. Não é porque ele vai ser tombado que ele vai sair do angá e ir probank. A gente pode separar esses momentos, tá? Aí você tira todas essas validações e vai jogar ele dentro do sistema. Você vai chumbar lá o plano de parcela dele. Se a gente puder mudar a mudar a data de vencimento, nós vamos aproveitar isso, porque o cliente não vai assinar bosta nenhuma. Vamos mudar a data de vencimento e a gente já pode utilizar a calculadora de Finops para refazer todo o cálculo desse contrato. Concorda? E aí ele entraria dentro de um plano de parcela de Finops. Eu vou mudar a data, eu vou mudar a parcela do cliente. Eu já, o cliente não sabe que calculadora que eu tô usando, ele já vai entrar dentro da calculadora de Finops. Agora, o problema é, e se eu não puder mudar essas parcelas?  
**Fabio Margulies:** Mas só posso só só colocar um ponto, Gabi.  
   
 

### 00:31:09

   
**Fabio Margulies:** Eh, eu acho que o a grande questão de a gente usar a calculadora e e que tava dando divergência é que se a gente jogar na calculadora de FOPS as mesmas condições originais que toma aquele contrato, a gente vai ter divergência de valor.  
**Gabriela Marques:** Uhum.  
**Fabio Margulies:** Esse é o grande ponto, né? Então, se a gente fizer recalcular em Finals, vai mudar o valor de contrato.  
**Gabriela Marques:** Mas vai mudar de qualquer jeito, porque  
**Fabio Margulies:** É que  
**Gabriela Marques:** se você  
**Fabio Margulies:** aqui  
**Gabriela Marques:** muda a data de vencimento da parcela, você também vai mudar todo o plano de parcela dele.  
**Fabio Margulies:** não concordo. É que mudando mudando a data de vencimento. Sim, mas vamos colocar vamos se a gente vamos supor que a gente nem vai mudar a data de vencimento. Se a gente for manter a data de vencimento e jogar na calculadora de de service.  
**Gabriela Marques:** Não, aí você não vai jogar na calculadora de surface. Aí é a outra situação que é  
**Fabio Margulies:** Tá,  
**Gabriela Marques:** não posso mudar o plano de parcela. Aí ele  
**Fabio Margulies:** mas  
**Gabriela Marques:** vai ter que ser estático e a calculadora de service vai ter que  
**Fabio Margulies:** mas mas eu tenho só eu tenho só um ponto quanto a mudar a data e mudar o valor.  
   
 

### 00:32:13

   
**Fabio Margulies:** Se a gente muda a data de vencimento e altera o valor da parcela, aí eu entendo que a gente corre um risco de eh dar problema do cliente não ter concordado com isso. Só.  
**Gabriela Marques:** esquece isso, porque a data prévia, nós falamos sexta-feira com o secretário Carlos Augusto, ele disse que se for dessa forma a lei vai dar respaldo pra gente fazer. Então, tipo, nós vamos ignorar o cliente e vai existir, vai sair lá na portaria que a instituição financeira ela pode readequar o cliente, o contrato e o cliente é tipo: "Tchau, querido, aceite  
**Fabio Margulies:** É, a gente só vai ter que combinar isso com o fundo.  
**Gabriela Marques:** isso aí. Tem que atualizar no fundo. Exatamente. Agora, o problema é se isso não puder acontecer. Se isso não puder acontecer, o contrato ele vai tá com um plano de parcela chumbado e se eventualmente tiver uma parcela em atraso ou repasse da data prévou, a gente não tem como fazer nenhum tipo de de cálculo. Ele vai ser um contrato estático dentro de FINOPS. Eu não sei também o quanto na prática isso é é viável até para, enfim, fundo, baixar parcela. Tá, tem todas essas questões que vem junto.  
**Ana Lucia:** Eu vou precisar sair, pessoal. Mas o ponto que eu tava pensando, eu acho que a gente partir das volumetrias vai ser muito importante até pra gente tomar decisão, porque assim, dependendo do volume de contratos que a gente tiver nesse cenário, a gente já delimitou ativos, beleza?  
   
 

### 00:34:03

   
**Ana Lucia:** Eh, desses ativos, quantos a gente avalia que deve passar reto e vai dar certo? Porque já foi na SCD, já tava usando price lá lá lá. Quantos a gente imagina que pode dar problema, seja porque passou por uma renegociação, eh, pelo admin, seja porque tava na nossa sinal e etc e tal. E aí, dependendo do volume, a gente define estratégias. Eh, eu confesso que minha preocupação aqui vai um pouco além de se de fato vai ser viável a gente bordar esses contratos que estão muito rapengas dentro de Finops ou se dado a correria do tempo vai a gente vai ter que também ter um plano B de pensar em não tirar isso do adm  
**Hudson Silva:** Tava pensando nesse cenário  
**Ana Lucia:** e a gente  
**Hudson Silva:** também.  
**Ana Lucia:** tem que conviver com esse negócio, sei lá, vamos supor que é 10% desse volume e a gente vê que o prazo máximo para esses contratos vencerem é um ano. Aí a gente tem que colocar na balança o esforço, entendeu? Agora não, estamos falando que é 50% e esses contratos eles só morrem daqui 5 anos. Putz, aí a gente tá falando de outra coisa.  
**Isabela Machado:** Ô, ô, Nalu, eh, eu concordo plenamente, tá, gente? Eu, enquanto a gente tava falando, eu fui levantando alguns números, tá gente?  
   
 

### 00:35:27

   
**Isabela Machado:** A estimativa Isa é que a gente tem 70.000 contrat aí atualizando, tá, Bell? Até eu que não te passei o número, acho que não tava considerando W. Seriam 96.000 contratos ativos. Eh, porque a gente tem alguns problemas de marcação, tá? Que eu já considerei aqui.  
**Hudson Silva:** No.  
**Isabela Machado:** Aparentemente 70.000 na na SCD e sem ter passado por nenhum tipo de reestruturação. Então, a gente tá falando de 73% dos nossos contratos, tá? Que deveriam seguir o fluxo simples ali. Só que mesmo esse fluxo simples, eu não ficou claro para mim se ele é simples ou se ele não é. Qual é a complexidade pra gente fazer o caminho mais fluído possível, tá?  
**Hudson Silva:** Eu  
**Isabela Machado:** E aí eu concordo totalmente com a luta, que eu acho que o ponto aqui vai ser a gente ter essa leitura rápida da situação de se as coisas vão precisar conviver ali simultaneamente ou não, né? Qual que é o caminho menos doloroso pra gente no dia 21 tá com isso no er? Mas, ô, depois se você quiser eu te ajudo a gente aí fazendo as quebras conforme  
**Hudson Silva:** ia falar  
**Isabela Machado:** você  
   
 

### 00:36:38

   
**Hudson Silva:** isso  
**Isabela Machado:** for  
**Hudson Silva:** contigo,  
**Isabela Machado:** mapeando.  
**Hudson Silva:** se puder me mandar os números depois que eu fiquei meio Beleza. Eu eu trouxe alguns questionamentos aqui para Finops, cara. Isso que a gente vai precisar ver com o Manuel. Acho que o pai tá de férias ainda, né, gente? Eh, se a gente consegue fazer a data de vencimento, porque eu entendo que o consignado vence no dia 20, não é? E o e o consignado antigo vence dia 15, certo? Acho  
**Fabio Margulies:** Temos  
**Hudson Silva:** que isso  
**Fabio Margulies:** que  
**Hudson Silva:** aí,  
**Isabela Machado:** Mando,  
**Fabio Margulies:** temos  
**Isabela Machado:** mando  
**Fabio Margulies:** que ajustar essa data dia 10  
**Isabela Machado:** a 10.  
**Fabio Margulies:** e a gente tem que ajustar esse 20 aí para uma outra data.  
**Hudson Silva:** isso aí, isso é um problema aqui, né? porque você muda o valor cúblo do contrato aqui, né? Eh, se a gente pode fazer algum bypass de regra e se é dirigente fazer isso também, né? Não sei se se vale a pena a gente fazer isso. E é esse ponto da Val aqui, se vale a pena a gente fazer tudo de novo, cara. A gente apaga o que tem lá e faz tudo de novo, refaz o negócio.  
   
 

### 00:37:26

   
**Hudson Silva:** Cara, são questionamentos que a gente pode validar se faz sentido, tá, gente? Eh, so sobre benefícios aqui, eu consegui levantar só em consistência de cálculos aqui. Vocês vem algum ponto aqui que a gente precisa validar tenha mais cuidado com isso? A gente tá falando de ativos, ativos não não renegociados, tá gente?  
**Gabriela Marques:** UD, rapidão, daria pra gente tentar manter o valor da parcela do contrato utilizando o cálculo de Finops? Você faz uma conta de é contrária, né? Tipo assim, você coloca o target da parcela eh utilizando o cálculo de FINOPS, eh aí provavelmente talvez o saldo devedor vai ser diferente, porque o cálculo é outro. O que sobrar do saldo devedor, seja para mais ou para menos, a gente não pode jogar em uma parcela invisível no final do contrato.  
**Hudson Silva:** Não sei, Gab precisa validar isso. Você sabe disso aí, Ivan?  
**Ivan Domingos Francisco:** Então, mas eu não  
**Valdeli Moscatelli:** Mas  
**Ivan Domingos Francisco:** assim que  
**Valdeli Moscatelli:** a  
**Ivan Domingos Francisco:** eu fiquei com é com  
**Valdeli Moscatelli:** a  
**Ivan Domingos Francisco:** uma  
**Valdeli Moscatelli:** ideia  
**Ivan Domingos Francisco:** dúvida  
**Valdeli Moscatelli:** é  
**Ivan Domingos Francisco:** aqui.  
**Valdeli Moscatelli:** a gente mudar. É assim, sistemicamente se a gente for desenvolver, a gente consegue fazer,  
   
 

### 00:38:39

   
**Ivan Domingos Francisco:** Sim.  
**Valdeli Moscatelli:** né? Eh, eu não vejo que isso é é problema, mas você falou que dessa forma também mudaria, né, Gabi? Ficaria  
**Gabriela Marques:** É.  
**Valdeli Moscatelli:** um valor diferente  
**Ivan Domingos Francisco:** Mas aumentar  
**Valdeli Moscatelli:** e  
**Ivan Domingos Francisco:** a  
**Valdeli Moscatelli:** depois  
**Ivan Domingos Francisco:** parcela  
**Valdeli Moscatelli:** ia pegar  
**Ivan Domingos Francisco:** pro cliente.  
**Valdeli Moscatelli:** e jogar no final.  
**Gabriela Marques:** É porque imagina assim, cenário hipotético,  
**Valdeli Moscatelli:** Угуm.  
**Gabriela Marques:** você tem parcelas de R$ 50 numa taxa X, aí você jogou essa taxa X em FOPS, aí  
**Ivan Domingos Francisco:** Так.  
**Gabriela Marques:** ele deu uma parcela de 60. Fala: "Putz, não dá, porque a parcela original do contrato é 50". Aí a gente tentaria manter as parcelas de 50 e pegando esses 10 que sobraram e joga numa parcela no final do contrato que a gente não sabe o que fazer com ela.  
**Valdeli Moscatelli:** Aí parece que é é pegar o saldo devedor e fazer um plano de parcelas.  
**Hudson Silva:** fazer o plano de parcela, né?  
**Valdeli Moscatelli:** É.  
**Gabriela Marques:** É, tem bom, enfim.  
   
 

### 00:39:33

   
**Ivan Domingos Francisco:** Não, mas nesse caso para o cliente ele ia ver que aumentou o número de parcela dele ali.  
**Fabio Margulies:** Essa é a ideia, esconder isso,  
**Gabriela Marques:** Isso. Você  
**Fabio Margulies:** jogar  
**Gabriela Marques:** esconde  
**Fabio Margulies:** tipo,  
**Gabriela Marques:** a última dele, ele  
**Fabio Margulies:** jogar  
**Gabriela Marques:** não vai ver.  
**Fabio Margulies:** no para acreditas, isso,  
**Ivan Domingos Francisco:** Tá.  
**Fabio Margulies:** pagar  
**Ivan Domingos Francisco:** Ah, joga para acredit. Entendi.  
**Valdeli Moscatelli:** Ah, entendi.  
**Hudson Silva:** Nossa, isso, isso  
**Valdeli Moscatelli:** Assume  
**Hudson Silva:** sistemicamente  
**Valdeli Moscatelli:** perda.  
**Hudson Silva:** a gente não tem, tá? O Gabi, é movimento.  
**Valdeli Moscatelli:** Não tem, não tem. Dá para construir,  
**Hudson Silva:** Eu não sei  
**Valdeli Moscatelli:** dá,  
**Hudson Silva:** se rolar  
**Valdeli Moscatelli:** mas  
**Hudson Silva:** dia 21 também, né? Tem um  
**Valdeli Moscatelli:** aí  
**Hudson Silva:** mês para  
**Valdeli Moscatelli:** não  
**Hudson Silva:** fazer isso,  
**Valdeli Moscatelli:** tem  
**Hudson Silva:** né?  
**Valdeli Moscatelli:** não.  
**Hudson Silva:** Foi exatamente um mês, né? dia 21 de julho.  
**Gabriela Marques:** É.  
**Valdeli Moscatelli:** E mas de qualquer forma aqui, eu acho que vale colocar as regrinhas que a gente já sabe, né?  
   
 

### 00:40:18

   
**Valdeli Moscatelli:** O o número do  
**Hudson Silva:** A  
**Ivan Domingos Francisco:** Então  
**Valdeli Moscatelli:** contrato  
**Hudson Silva:** gente não  
**Ivan Domingos Francisco:** não  
**Hudson Silva:** sabe  
**Ivan Domingos Francisco:** sabe  
**Hudson Silva:** disso.  
**Valdeli Moscatelli:** ele  
**Ivan Domingos Francisco:** ainda.  
**Valdeli Moscatelli:** não muda.  
**Hudson Silva:** A gente não sabe disso. Acho que é uma indefinição, né? Isa, Gabi, acho que  
**Gabriela Marques:** Uhum.  
**Hudson Silva:** a gente não sabe,  
**Valdeli Moscatelli:** Já tem essa questão.  
**Hudson Silva:** já anotei.  
**Valdeli Moscatelli:** Vamos.  
**Gabriela Marques:** Sabemos  
**Valdeli Moscatelli:** Ah,  
**Hudson Silva:** Tá aqui  
**Valdeli Moscatelli:** você já anotou  
**Hudson Silva:** definição  
**Valdeli Moscatelli:** em algum  
**Hudson Silva:** aqui.  
**Valdeli Moscatelli:** lugar, UD?  
**Isabela Machado:** Mas tecnicamente  
**Valdeli Moscatelli:** Tá.  
**Isabela Machado:** tudo que é compulsório não deveria ter a geração de um novo contrato, tá gente? E aí na obviamente eu não não sou a melhor pessoa para falar dessa do lado de legal, mas a minha interpretação é que não deveria mudar o número do contrato, senão minimamente a gente deveria ter um adjetivo ali pro cliente, né? Yeah.  
**Valdeli Moscatelli:** Vai ter a história da  
**Gabriela Marques:** vai,  
**Valdeli Moscatelli:** carência? É outra  
   
 

### 00:40:57

   
**Gabriela Marques:** vai  
**Valdeli Moscatelli:** pergunta.  
**Gabriela Marques:** ser igual. Só que aí no meio do caminho o RH tem que pagar um um boleto. Então assim, a carência existe sistemicamente, na prática não.  
**Valdeli Moscatelli:** Acho que vale escrevendo isso aí, né? Porque eu lembro que eles falaram que com a migração o a próxima parcela ainda ficaria no modo antigo e aí a outra  
**Gabriela Marques:** Isso.  
**Valdeli Moscatelli:** competência  
**Gabriela Marques:** Exatamente  
**Valdeli Moscatelli:** ficaria dentro  
**Gabriela Marques:** é isso aí.  
**Valdeli Moscatelli:** do datapé.  
**Ivan Domingos Francisco:** e sem  
**Hudson Silva:** Você  
**Ivan Domingos Francisco:** acro juras, mesmo dando a carência.  
**Gabriela Marques:** Isso aí o valor da é a parcela normal que o cliente já tem hoje.  
**Hudson Silva:** fala carência após após o tombamento compulsório, né? A gente vai tombar e vai dar uma carência de xx pro cliente. Vocês sabem de quantos dias vai ser essa carência ou vai ser uma competência direto?  
**Gabriela Marques:** É de acordo com a competência,  
**Hudson Silva:** Tá,  
**Gabriela Marques:** tem que pegar o cronograma deles lá de de competência.  
**Hudson Silva:** tá  
**Gabriela Marques:** M.  
**Hudson Silva:** bom. Eu vou, eu, eu coloquei uma competência aqui. Faz sentido. M.  
**Ivan Domingos Francisco:** Essa é aquele é aquele caso que dependendo a data pode durar 60 dias, não é?  
   
 

### 00:42:08

   
**Ivan Domingos Francisco:** Ou mais.  
**Vanessa Tsubone:** Não, eu entendo que na verdade assim, a carência não existe pro cliente, ela existe sistemicamente, não é isso? Durante esse período a gente o o vai ter uma parcela em trânsito que ela vai ser paga via boleta, da mesma forma como ela tá sendo feita hoje na de mim. E era aquele papo, Valdo, tipo, ah, a gente migra tudo pro paraa Finops e depois, né, porque pode ser que a empresa não pague, pode ser que o cliente se rescinda, a gente já garante essa parcela mesmo que em trânsito. E se der tudo certo, a gente vai lá e só abaixa no no Infinops, eh, do que ficar uma para trás e a gente meio que ficar descoberto, sabe? M.  
**Ivan Domingos Francisco:** Ah.  
**Isabela Machado:** Mas a gente migrando 21 de agosto, gente, a primeiro vencimento é 21 de novembro, tá? Ou seja, o cliente só na folha ali do final de outubro, comecinho de novembro, que ele vai ser descontado de fato para fazer um repasse aqui pra gente via caixa, não via RH. Yeah.  
**Hudson Silva:** Gente, eu fiquei com uma dúvida aqui. A gente vai precisar fazer alteração do tipo de produto ou eu não lembro?  
   
 

### 00:43:28

   
**Hudson Silva:** Fica tudo consignado, vai, né?  
**Valdeli Moscatelli:** Posso posso compartilhar rapidão o negócio aqui? U,  
**Hudson Silva:** Claro. Vamos lá.  
**Valdeli Moscatelli:** eh, que eu achei aqui, só pra gente relembrar essa história da dessa questão. UD, ó, procedimentos. Isso daqui foi da Tata Préve, tá? Que eu tirei um print. Eh, diante da dinâmica do produto da carência natural ante contratação e primeiro desconto, é importante que as instituições se atentem aos prazos e tomem os cuidados necessários para evitar as lacunas nos descontos em folha para o trabalhador. Durante o processo de tombamento compulsório, recomenda-se que a instituição avalie caso a caso, se ao menos uma parcela ainda deve ser enviada na metodologia antiga, mesmo que o novo contrato já tenha sido cadastrado na nova plataforma. Então, talvez não tem, ó, porque agora ele tá, tô lendo aqui de novo, ele tá falando, avalie caso a caso. Exemplo: Maria possui um vínculo data prév e tem um empréstimo ativo com o banco X. Após o dia 21/08, o Banco X realiza o tombamento compulsório desse contrato.  
   
 

### 00:44:51

   
**Valdeli Moscatelli:** Nesse cenário, o contrato da Maria passa a ter a primeira competência de desconto prevista para 10 de 2025, 2 meses depois, com o desconto efetivo acontecendo na folha de outubro, conforme a carência do produto. No entanto, para evitar qualquer vacância de desconto, o banco X deve manter o envio da parcela referente à competência nove, ainda no sistema antigo. Convênio legado. A partir da competência 10, o envio passa a ser exclusivo na nova plataforma. Não, só o silêncio. Eu vou te mandar esse print.  
**Hudson Silva:** Cara, que que significa? Eu fiquei perdido.  
**Vanessa Tsubone:** Então, então é  
**Ivan Domingos Francisco:** Parece  
**Vanessa Tsubone:** é  
**Valdeli Moscatelli:** Sì.  
**Ivan Domingos Francisco:** não  
**Vanessa Tsubone:** essa  
**Ivan Domingos Francisco:** tem  
**Vanessa Tsubone:** dúvida  
**Ivan Domingos Francisco:** carência,  
**Vanessa Tsubone:** aqui  
**Ivan Domingos Francisco:** né?  
**Vanessa Tsubone:** que eu tinha entendido, gente, tipo, pro cliente o o que ele tá colocando ali em letras vermelhas no início, né, da da história toda aqui, é que a ideia é que seja contínuo, ó, evite lacunas, descontos em folha pro trabalhador para que ele não sinta nada, para que seja transparente pro cliente.  
   
 

### 00:46:05

   
**Vanessa Tsubone:** Então, se ele tá tendo um desconto de R$ 100, a ideia é que ele continue tendo desconto de R$ 100. A carência na inserção desse contrato no modelo da de consignado e trabalhador, o consignado trabalhador, ele vai existir porque o sistema da data prévia funciona dessa forma. O que ele tá falando é: "Então preveja isso e faça o desconto eh da lacuna que houver por conta dessa migração. Faça o desconto da na na da forma anterior, que é o que a gente tá falando aqui, que vai ser a última dele, vai ser em boleto, certo? É isso. Então, pro cliente, em tese, ele não deixa de pagar nenhum mês. Eh, ele não terá nenhum nenhuma carência nessa nessa  
**Valdeli Moscatelli:** É  
**Vanessa Tsubone:** migração compulsória,  
**Valdeli Moscatelli:** exato.  
**Vanessa Tsubone:** entendeu? Okay.  
**Valdeli Moscatelli:** Significa que no mês 9 ainda esse contrato estaria lá no admin. A empresa ia pagar o boleto, ia ia dar baixa lá no admin e apenas a parcela 10 é que começa a contabilizar o pelo datapev o valor ã do mês 10.  
**Vanessa Tsubone:** É isso.  
**Valdeli Moscatelli:** L tá com uma cara tão pensativa ainda.  
   
 

### 00:47:18

   
**Valdeli Moscatelli:** Eu vou eu vou mandar isso aqui para você para você eh amadurecer  
**Hudson Silva:** Dormi com isso.  
**Valdeli Moscatelli:** aqui.  
**Hudson Silva:** Dormi com isso.  
**Valdeli Moscatelli:** É muita informação, né?  
**Hudson Silva:** Eu eu vou dormir com isso. Vou sonhar com isso hoje.  
**Valdeli Moscatelli:** Ah.  
**Hudson Silva:** Boa. Gente, eu eu coloquei alguns tópicos aqui que eu acho que que que seria interessante a gente fazer, que seria alterar alteração do tipo de produto em Finops, né? Por mais que ele esteja como consignado e no admir, ele precisa vir para cá como e consignado e adequar a cobrança do e consignado em billing, né? A gente vai precisar fazer isso também, que eu entendo que o contrato lá no Admir não tem, por exemplo, uma conta, né? Acho que a gente faz uma cobrança diferente do que é feito hoje e a gente precisa ter esse essas informações. Aí Elisa Valquíria, me corri se eu tiver falando besteira. Eh, da da bi de benefícios. Após migração, eu coloquei desativar a integração com Finops, porque entendo que morre a integração para esses caras, né? Não vai ter aquela comunicação entre de mim e Finops, certo? Ã, vocês vem mais algum ponto aqui em Finops aqui, gente?  
   
 

### 00:48:25

   
**Hudson Silva:** Quer falar aí, Val?  
**Walkirya Silva:** Eh, eu não tô vendo que a gente teria que adequar aqui, porque em teoria se o contrato estiver na data préve e a cobrança segui o fluxo normal,  
**Apresentação de Hudson Silva:** Ora  
**Walkirya Silva:** eh, vai ser vai ser a empresa que vai que vai fazer essa cobrança, porque daí ele vai seguir o fluxo normal, não teria adequação do nosso lado.  
**Hudson Silva:** É que a partir do momento que ele entra em Finops como e consignado, já tá tudo configurado a princípio de cobrança e biling, porque se tiver, cara, não precisa adequar. Então,  
**Walkirya Silva:** Sim,  
**Hudson Silva:** esse é o ponto.  
**Walkirya Silva:** sim. Desde que a empresa seja responsável por, enfim, fazer ali a o recolhimento do valor no alerite da pessoa, né? Pague a guia de pagamento e aí segue o fluxo normal.  
**Hudson Silva:** Tá bom. Então, a gente não precisaria adequar nada, né? ent  
**Walkirya Silva:** Ja.  
**Ivan Domingos Francisco:** Mas nesse caso, rodaria aquele processamento de carteira para ele com os novos cálculos ou não? Ou teria que chumbar craca o valor do da das parcelas ia manter, né, cara, com o mesmo plano. Aí eu não sei se vindo para cá ele ia calcular mês a mês ali se ia mudar o valor da parcela.  
   
 

### 00:49:41

   
**Walkirya Silva:** Mas é saque, não é? Não, o tipo assim, eh, é fixo, não é o valor da parcela do do  
**Hudson Silva:** na Price os contratos de consernação é fixo, tá? no  
**Walkirya Silva:** Então, aí aí isso vai depender, se a gente chumbar, a gente vai ter que chumbar uma taxa também pro processamento de carteira poder rodar.  
**Hudson Silva:** quem consegue,  
**Ivan Domingos Francisco:** para poder manter  
**Hudson Silva:** cara,  
**Ivan Domingos Francisco:** o plano ali, né?  
**Hudson Silva:** eu acho que isso tá sendo bem bem latente aqui. Quem consegue bater o martelo se a gente consegue chumbar ou não. Entendo que essa pessoa seria o pai, né? Mas ele tá de férias assim que quem conseguiria  
**Valdeli Moscatelli:** A, é, eu, eu, eu discordo. Eu acho que não vamos deixar isso na mão do paz, não.  
**Hudson Silva:** quem  
**Valdeli Moscatelli:** Eu acho  
**Hudson Silva:** vai  
**Valdeli Moscatelli:** que essa  
**Hudson Silva:** ser  
**Valdeli Moscatelli:** decisão é nossa. É nossa. A gente tem que  
**Hudson Silva:** falando  
**Valdeli Moscatelli:** decidir.  
**Hudson Silva:** do campo técnico. No campo técnico eu não entendo aqui. Eu entendo que a gente também não, eu não sei as  
   
 

### 00:50:36

   
**Valdeli Moscatelli:** Então,  
**Hudson Silva:** consequências técnicas disso, sabe?  
**Valdeli Moscatelli:** eh,  
**Ivan Domingos Francisco:** É,  
**Valdeli Moscatelli:** campo  
**Ivan Domingos Francisco:** tem que  
**Valdeli Moscatelli:** técnico.  
**Ivan Domingos Francisco:** refinar nos times, né?  
**Valdeli Moscatelli:** É, eu acho que assim, o que a gente tem que fazer primeiro é o que precisamos fazer, levar os contratos.  
**Hudson Silva:** Perfeito.  
**Valdeli Moscatelli:** a gente vai levar os contratos com a mesma taxa. Então assim, primeiro vamos definir quais são quais são os desejos e depois a gente pensa na parte técnica,  
**Hudson Silva:** Uhum.  
**Valdeli Moscatelli:** né? Então assim, quais são os desejos? Você já começou a colocar ali, o número do contrato vai ser o mesmo,  
**Hudson Silva:** Угу.  
**Valdeli Moscatelli:** isso já muda se ele vai ser igual, se já tá em fops ou não, ele vai ser um o novo número, vai ser o CS5 ou não? ou a gente vai criar um novo tipo CS6, sei lá, isso isso já muda. Que que a gente vai fazer? Eh, se os cálculos estão diferentes, a gente vai pegar o saldo devedor e fazer um novo plano de parcela. Isso é uma definição de negócio, uma definição nossa, não é do paz.  
   
 

### 00:51:35

   
**Valdeli Moscatelli:** Então  
**Hudson Silva:** Não,  
**Valdeli Moscatelli:** assim, é possível  
**Hudson Silva:** esse  
**Valdeli Moscatelli:** que a gente faça isso?  
**Hudson Silva:** não, eu falei exclusivamente sobre chumba cálculo. V, acho que eh esse é o ponto assim da minha dúvida, sabe? Tecnicamente os os outros pontos eu concordo contigo. É de negócio, cara. se falar que vai mudar taxa, vai mudar vencimento, enfim, acho que é é uma coisa de negócio, de fato,  
**Valdeli Moscatelli:** Uhum.  
**Hudson Silva:** é uma que cabe a todo mundo aqui, mas eu tenho essa preocupação porque às vezes o negócio pode definir uma coisa que tecnicamente não é viável, sabe? Eh, e  
**Valdeli Moscatelli:** Tá tudo tudo  
**Hudson Silva:** esse é  
**Valdeli Moscatelli:** bem.  
**Hudson Silva:** o  
**Valdeli Moscatelli:** Eu eu concordo. Pode ser que tenha um ponto sim que que para desenvolver seja muito complexo e aí não daria pra gente fazer. Concordo com você. Eh,  
**Hudson Silva:** Uhum.  
**Valdeli Moscatelli:** eu só não queria assim a gente chegar num ponto da reunião e falar assim: "Ah, o passo tá de férias, então a gente não consegue andar".  
**Hudson Silva:** Não, isso nunca vai acontecer, né? Alguém  
**Valdeli Moscatelli:** É,  
   
 

### 00:52:23

   
**Hudson Silva:** tem isso? Não, pô.  
**Valdeli Moscatelli:** é, é, é essa a minha preocupação é a gente explorar como que a gente vai trabalhar com esses contratos, quais são as regras que a gente vai seguir. S.  
**Vanessa Tsubone:** Tenho uma dúvida. Existe alguma alternativa que não seja, né, pra gente migrar toda essa base, que não seja chumbar todas essas variáveis do cálculo? Porque se existe a gente pode explorar,  
**Hudson Silva:** Вот.  
**Vanessa Tsubone:** se não existe, é essa a nossa necessidade. E aí amanhã hoje eh tem até um papo logo cedo, enfim, pra gente falar da parte mais técnica, a gente fala: "Então, olha, dado que não existe eh uma outra alternativa, a nossa necessidade é essa, quais são os impactos que a gente vai ter pensando no negócio tomado essa decisão, entendeu?  
**Hudson Silva:** Ô, ô banco, qual que é o ponto? Assim, a gente no passado a gente tinha várias diversas assim indefinições de cálculo, por exemplo, lá em lá lá no de mim, tá? Vou te dar um exemplo delas. O a sinal ela fazia um cálculo de carência, juro simples. Assim, o contrato todo era juros composto, tá? Mas a carência era juro simples. Cara, se a gente botar esse contrato em umbard aqui, ele já vai quebrar, porque Finops tem um monte de validações que funcionam pro contrato funcionar, tá bom?  
   
 

### 00:53:41

   
**Hudson Silva:** E aí, cara, isso já é um problema, sabe? Se a gente trazer esse cara aqui para dentro, ele já vai quebrar. A Isa levantou um ponto aqui que é supor super pertinente, que é o seguinte. No passado a gente fez a neeg, que a gente não refletia de forma sistêmica lá no no admin, sempre que a gente pegava o cálculo, pô, passar lavar x, cara, você chumbava lá. A gente não sabia se aquilo tinha consistência matemática nenhuma, era simplesmente chumbado. Pode ser que mudava a taxa ou não, a taxa real e no sistema tava uma outra taxa. A gente não consegue bater o martelo, falar assim, ó, as taxas que estão no adminim vão bater 100% em qualquer sistema que a gente colocar. A gente não consegue dar essa certeza, entendeu? Por isso que seria importante a gente ter essa esse cuidado em Finóps. Cara, se a gente conseguisse definir que no admin tudo correto, pô, acho que a dor de cabeça seria muito menor assim, sabe? O o e e esse é o ponto de do admin ter essa divergência para fins, entendeu? Então, por isso que seria importante a gente ter essa dirigência matemática, digamos assim. Não sei se ficou claro para você, né, nessa dúvida.  
   
 

### 00:54:41

   
**Vanessa Tsubone:** ficou e só reagindo e eu já te passo a palavra assim, meu ponto é a Gabi colocou uma alternativa, né, que seria tal da parcela fantasma,  
**Hudson Silva:** Fantasma.  
**Vanessa Tsubone:** não é, é invisível, tá? Se não dá para fazer porque existe um desenvolvimento, será que não faz sentido a gente olhar o saldo devedor, fazer o cálculo com base na memória do de Finops e a diferença? Óbvio que a gente vai ter que ter um estudo, né? em vez de colocar na parcela invisível, não vai cobrar do cliente anyway. Joga prejuízo ou a a lucro, entendeu? O resultado aqui, enfim, talvez seja uma alternativa. Se nenhuma das outras funcionar, eh a gente tem essas alternativas à mesa também, sabe?  
**Hudson Silva:** Boa. Eu  
**Vanessa Tsubone:** M.  
**Hudson Silva:** eu coloquei isso aqui, ô ô ô Van, tipo contrato Finops versus contrato no admin, né? a gente a gente confrontando um com o outro com cálculos ali se vale a pena a gente fazer tudo de novo. Acho que acho que esse ponto fala muito sobre isso, tá?  
**Vanessa Tsubone:** É porque o que eu entendi é que precisa de desenvolvimento para deixar isso daí de forma transparente, certo? Mas jogar prejuízo ou jogar lucro, eu entendo que não, né?  
   
 

### 00:55:49

   
**Hudson Silva:** A gente pode nem colocar no sistema isso aí.  
**Vanessa Tsubone:** É, então  
**Hudson Silva:** Boa. Beleza. Acho que vale a pena a gente falar  
**Isabela Machado:** Yeah.  
**Hudson Silva:** isso  
**Andrew Edberg:** Olha,  
**Hudson Silva:** no papo de amanhã lá, tá?  
**Andrew Edberg:** acho que a gente tem uma prévia, a gente tem uma prévia desse, desse problema aí, tá? Quando a gente fez a migração lá para data prévia, a gente correou no mesmo problema para ativos, né? Então, a gente teve que recalcular tudo, alguns não bateram, a gente, a Isa participou um pouco ali, o Fábio um pouco mais também foi tomada uma decisão daqui que a gente ia levar para lá para informar para data prévia. Assim, não tem, entre aspas, né? Não tem solução. Não bate, não bate decisão igual a comentou aí, uma decisão do que aceitável, né? Que que eu aceito? O que que eu não aceito?  
**Hudson Silva:** Boa. Quer falar isso?  
**Isabela Machado:** Ô, ô, gente, a gente tá falando desses casos de alteração e tudo mais, mas para mim ainda não ficou claro no caso assim, supondo que eu não mudo nada do contrato, que as contas batem e tudo mais, é simples ou não é?  
   
 

### 00:56:57

   
**Isabela Machado:** Porque assim, a gente tem um mundo teórico  
**Valdeli Moscatelli:** É simples.  
**Isabela Machado:** que é o cara que nasceu na SCD, que não foi reestruturado e que é 70% do volume.  
**Valdeli Moscatelli:** Uhum.  
**Hudson Silva:** Esse cara  
**Isabela Machado:** Para essa parcela deveria ser tranquila.  
**Valdeli Moscatelli:** Sim.  
**Isabela Machado:** Tá,  
**Hudson Silva:** e esse  
**Isabela Machado:** tá  
**Hudson Silva:** cara  
**Isabela Machado:** bom.  
**Hudson Silva:** inclusive já deve est no em service,  
**Valdeli Moscatelli:** Isso.  
**Hudson Silva:** tá?  
**Isabela Machado:** Tá, tá  
**Hudson Silva:** Esse cara  
**Isabela Machado:** bom.  
**Hudson Silva:** inclusive já deve est lá.  
**Isabela Machado:** Tá.  
**Hudson Silva:** O errado seria se ele não tivesse, entendeu?  
**Isabela Machado:** Aham.  
**Hudson Silva:** Isso  
**Valdeli Moscatelli:** É,  
**Hudson Silva:** seria super simples.  
**Valdeli Moscatelli:** eu acho que esse esse é um número que que vai ser bem bacana. O que já tá enfim, que tá idêntico ao admin. Se a gente vê assim, putz, 60% já tá bonitão, ufa, já é mais do que meio caminho andado, né? E aí a gente vai atacando os outros cenários que são mais complexos aí, porque a quantidade é menor. Então eu acho que na próxima reunião a gente tendo esses números, a gente vai ficar mais tranquilo, porque o contrato já está lá.  
   
 

### 00:57:57

   
**Isabela Machado:** Ô, gente, aí uma outra dúvida. A gente tem alguma alguma conclusão se contrato de store vai entrar nisso? Você  
**Hudson Silva:** Não.  
**Isabela Machado:** vai ser caracterizado como um consignado.  
**Hudson Silva:** Os contratos de isolação social sinal não são  
**Isabela Machado:** Eu acho que sim, né? Porque são bem antigos,  
**Hudson Silva:** antigos, né? Eles não  
**Valdeli Moscatelli:** Mas  
**Hudson Silva:** tão fins.  
**Isabela Machado:** tá?  
**Valdeli Moscatelli:** o  
**Isabela Machado:** Que aí eu tô eu tô refinando o meu número aqui, Taúdio, eu te  
**Hudson Silva:** Aham.  
**Isabela Machado:** passo certinho,  
**Hudson Silva:** Eles não tão nem fins  
**Isabela Machado:** tá?  
**Hudson Silva:** assim.  
**Isabela Machado:** Beleza.  
**Hudson Silva:** Eles eles já não entram nesse nesse escopo  
**Valdeli Moscatelli:** ainda  
**Hudson Silva:** aqui.  
**Valdeli Moscatelli:** existe. Eu achava que já tinha acabado tudo  
**Isabela Machado:** Ih,  
**Valdeli Moscatelli:** isso.  
**Isabela Machado:** infelizmente ainda existe.  
**Hudson Silva:** Ah, são os caras que rescindiram,  
**Vanessa Tsubone:** Mas  
**Hudson Silva:** né,  
**Vanessa Tsubone:** eles  
**Hudson Silva:** velho?  
**Vanessa Tsubone:** não tão ativos, né, Isa?  
**Hudson Silva:** É,  
**Vanessa Tsubone:** Ou tem ainda  
**Isabela Machado:** Tem  
**Vanessa Tsubone:** ativa  
**Isabela Machado:** contratativa.  
**Vanessa Tsubone:** descar.  
   
 

### 00:58:37

   
**Hudson Silva:** tem conertativo.  
**Valdeli Moscatelli:** Acho  
**Isabela Machado:** Uhum.  
**Valdeli Moscatelli:** bom notar. Se tem contratativo e a empresa tá descontando em folha, eh, pode ser poucos, mas então a gente tem que olhar para isso também, né?  
**Isabela Machado:** Ó, pera aí, eu falo para vocês quantos são.  
**Hudson Silva:** Curioso, tá? Tá tipo porque cara, a gente não faz história tem uns 4 anos já.  
**Isabela Machado:** Hum.  
**Hudson Silva:** 3 4 anos.  
**Isabela Machado:** Não parou quando eu tava  
**Hudson Silva:** Não,  
**Isabela Machado:** aqui. Aí quando eu já tava em benefícios, então faz menos de 4 anos.  
**Hudson Silva:** então tudo bem então.  
**Isabela Machado:** Tem 2700 contratos ainda de store ativos.  
**Hudson Silva:** História ativ  
**Isabela Machado:** É.  
**Vanessa Tsubone:** bastante até.  
**Fabio Margulies:** Tem, tem aqueles com parcela balão ainda não. Aqueles  
**Isabela Machado:** Tem  
**Fabio Margulies:** de de iPhone  
**Isabela Machado:** querida  
**Fabio Margulies:** ainda tem.  
**Isabela Machado:** Parcela Balão. Aham.  
**Fabio Margulies:** Meu Deus  
**Isabela Machado:** A gente  
**Fabio Margulies:** do  
**Isabela Machado:** tem  
**Fabio Margulies:** céu.  
**Isabela Machado:** 98 paraa balão.  
**Fabio Margulies:** Meu Deus.  
   
 

### 00:59:27

   
**Hudson Silva:** o iPhone até estragou já e o cara tá pagando, né?  
**Isabela Machado:** É, nem existe mais o iPhone.  
**Hudson Silva:** iPhone roubado. O iPhone caiu na na água.  
**Fabio Margulies:** É, essa parcela balão, assim, foi uma cagada fazer isso. Mas eu lembro a TT, a TT falou assim: "Pô, o que que é esse valor absurdo que tirar debitaram?" Aí fui olhar, falei: "Ué, TT é a parcela balão, você compra um iPhone se a TT reclamou, imagina o que uma pessoa comum  
**Hudson Silva:** Boa, gente. Gente, tá acabando o nosso horário aqui. Eu acho que esse ponto dos números vai ser bem interessante para nortear nosso papo aqui. Aí, ô, é você que tá levantando esse número? A gente precisa pedir pro Pedro lá.  
**Isabela Machado:** Tô levantando agora, UD.  
**Hudson Silva:** Ai, que maravilha.  
**Isabela Machado:** O que que você precisa? Se é só sinal, ó, o que que eu tô trazendo?  
**Hudson Silva:** É, vamos levantar  
**Isabela Machado:** Se é  
**Hudson Silva:** esse  
**Isabela Machado:** só sinal, se tem reestruturação.  
**Hudson Silva:** se tá ativo liso lá, né? Eu acho que o o ativo  
**Isabela Machado:** Aham.  
**Hudson Silva:** liso é o ativo sem negociação BSP.  
   
 

### 01:00:27

   
**Hudson Silva:** Eu acho que é isso, né? Não sei se tem mais coisa, né, gente?  
**Isabela Machado:** Tá.  
**Hudson Silva:** Eh, sou sinal. Eu acho que isso é um problema. Pera aí, pera aí. O cachorro tá latindo aqui. Pera aí, gente. Eu não sei se isso se isso é um problema. Eh, mas acho que só sinal a gente pode ver a parte e  
**Isabela Machado:** Uhum.  
**Hudson Silva:** rescinda.  
**Isabela Machado:** Tá.  
**Hudson Silva:** E  
**Isabela Machado:** Não,  
**Hudson Silva:** aí  
**Isabela Machado:** aí recindidos eu não nem tô trazendo nesse bolo, tá gente? Eu tô focando primeiro em ativos.  
**Hudson Silva:** ativos. Tá bom, tá bom.  
**Isabela Machado:** Aí  
**Hudson Silva:** Acho que a  
**Isabela Machado:** recindidos  
**Hudson Silva:** gente pode  
**Isabela Machado:** a  
**Hudson Silva:** quebrar,  
**Isabela Machado:** gente consegue gerar também.  
**Hudson Silva:** eu acho que a gente pode quebrar nisso aí.  
**Isabela Machado:** Uhum.  
**Hudson Silva:** Eh, e aí seria interessante ali. Eu vou perguntar para Aurélio de novo. Acho que ele tá, ele tá em outro fuso, né? Principalmente ele já tá off. Eh, sobre os casos, a data de corte ali do Tiger Team, porque eu acho que é importante, porque pera aí, cara, que da data X para trás, esses caras não vão estar aqui também, né?  
   
 

### 01:01:13

   
**Isabela Machado:** que é o o janeiro do ano passado, né?  
**Hudson Silva:** Então, eu não sei se é janeiro. Acho que o Andrew  
**Isabela Machado:** É,  
**Hudson Silva:** falou uma data aqui, mas eu não  
**Valdeli Moscatelli:** Eu  
**Hudson Silva:** eu não  
**Valdeli Moscatelli:** acho  
**Hudson Silva:** me  
**Valdeli Moscatelli:** do,  
**Hudson Silva:** recordo.  
**Valdeli Moscatelli:** eu acho que é do retrasado, Isa.  
**Hudson Silva:** É, então  
**Isabela Machado:** não  
**Hudson Silva:** faz  
**Isabela Machado:** é  
**Hudson Silva:** tempo.  
**Isabela Machado:** passado, gente. Tem certeza? Esse, esse eu tenho certeza, porque a gente teve que mudar a lógica de reestruturação,  
**Hudson Silva:** É janeiro  
**Isabela Machado:** porque  
**Hudson Silva:** de 24, então.  
**Isabela Machado:** é é janeiro de 24, só  
**Hudson Silva:** Então,  
**Isabela Machado:** que  
**Hudson Silva:** car,  
**Isabela Machado:** assim, eu não sei se é primeiro de janeiro, eu acho que é tipo 20 de janeiro.  
**Hudson Silva:** Pois é, cara. Acho que se  
**Isabela Machado:** É.  
**Hudson Silva:** tivesse a data corte, tudo que tiver para trás não tá aqui,  
**Isabela Machado:** É.  
**Hudson Silva:** cara. A gente pode olhar também. E aí  
**Isabela Machado:** Uhum.  
**Hudson Silva:** esses caras podem ter os ativos bonitão lá que vão passar liso também.  
**Isabela Machado:** Uhum.  
   
 

### 01:01:46

   
**Hudson Silva:** Eu acho que ele ele quebra em mais coisa também, sabe?  
**Isabela Machado:** Tá, tá bom.  
**Hudson Silva:** Então assim,  
**Isabela Machado:** Eu vou trazer na quando a gente reestruturava contrato, a gente tinha uma forma de trazer uma marcação, tá? Se ele nasceu em ambos os lugares ou não. Eu vou resgatar isso aqui. Aí eu tento te passar, tá? U, aí a gente vai montando esse número e vai refinando conforme a gente for descobrindo  
**Hudson Silva:** boa, Isa.  
**Isabela Machado:** novas  
**Hudson Silva:** Acho que  
**Isabela Machado:** quebras.  
**Hudson Silva:** acho que isso é importante, cara. E, e, e acho que esse ponto que a Val trouxe também é super importante da gente definir meio que as decisões de negócio aqui, né? Porque elas vão nortear as decisões de produto e tecnologia e eu acho que a gente tá muito perdido nisso ainda, né? Então, fica difícil a gente guiar o discover se a gente não sabe muitas as decisões de negócio, sabe? Então, acho que se a gente puder olhar para esse cara também para um papo de amanhã, acho que a conversa com vai ter 9 horas amanhã, vai trazer bastante isso também, né? Acho que seria interessante também. Beleza, gente.  
**Isabela Machado:** Muito bom.  
**Hudson Silva:** Então, acho acho que é isso, gente.  
   
 

### 01:02:45

   
**Hudson Silva:** A gente a gente fala amanhã tem um papo às 9 horas que o o Fábio me colocou aqui. A gente traz os insightes ali desse papo também, tá bom? A gente vai melhorando esse material aqui, que um kickof aqui, ideia que a gente melhore ele. A a gente tem exatamente um mês para colocar isso de pé. Fechado.  
**Isabela Machado:** Vai dar certo,  
**Fabio Margulies:** tem  
**Isabela Machado:** gente.  
**Fabio Margulies:** tempo suficiente para fazer com um monte de coisa do bank. Tá  
**Hudson Silva:** É  
**Fabio Margulies:** tranquilo.  
**Hudson Silva:** exatamente o bank que a gente tinha uma semana para botar de pé, tá duas meses aqui, não saiu ainda.  
**Valdeli Moscatelli:** Ó, vai, vai dar tudo certo. 70% já vai tá em fim ops, lindão, igual o admin.  
**Hudson Silva:** Não, se Deus quiser vai dar, vai dar  
**Ivan Domingos Francisco:** Então  
**Hudson Silva:** tudo  
**Ivan Domingos Francisco:** v,  
**Hudson Silva:** certo.  
**Ivan Domingos Francisco:** mas mesmo estando em Finops, tem que mudar o tipo do produto, não tem? Até para  
**Hudson Silva:** Ah,  
**Ivan Domingos Francisco:** dar  
**Hudson Silva:** não,  
**Ivan Domingos Francisco:** manutenção  
**Hudson Silva:** mas  
**Ivan Domingos Francisco:** nesse contrato depois, né?  
**Hudson Silva:** eu  
**Valdeli Moscatelli:** Então,  
   
 

### 01:03:31

   
**Hudson Silva:** eu coloquei isso  
**Ivan Domingos Francisco:** Vai  
**Valdeli Moscatelli:** mudar  
**Hudson Silva:** aqui,  
**Ivan Domingos Francisco:** ter  
**Hudson Silva:** ó.  
**Valdeli Moscatelli:** o  
**Ivan Domingos Francisco:** vai ter  
**Valdeli Moscatelli:** tipo  
**Ivan Domingos Francisco:** um trabalhinho aí.  
**Valdeli Moscatelli:** é  
**Ivan Domingos Francisco:** Ah,  
**Valdeli Moscatelli:** assim, mudar o tipo é um script.  
**Hudson Silva:** Mas um  
**Valdeli Moscatelli:** E  
**Hudson Silva:** pastelão  
**Valdeli Moscatelli:** de qualquer  
**Hudson Silva:** lá em  
**Valdeli Moscatelli:** forma,  
**Hudson Silva:** cai.  
**Valdeli Moscatelli:** de qualquer  
**Ivan Domingos Francisco:** Так.  
**Valdeli Moscatelli:** forma tem a PI  
**Fabio Margulies:** Uma  
**Valdeli Moscatelli:** eh, para avisar data prév, né?  
**Hudson Silva:** Isso aí eu coloquei isso aqui, tá gente?  
**Fabio Margulies:** uma dúvida.  
**Vanessa Tsubone:** Yeah.  
**Fabio Margulies:** Desculpa, V. Pode falar. Acho que alguém ia falar.  
**Vanessa Tsubone:** Não vai ter, vai ter, vai ter essa API, eles vão informar. Vai ser uma  
**Valdeli Moscatelli:** Eles  
**Vanessa Tsubone:** API  
**Valdeli Moscatelli:** eles  
**Vanessa Tsubone:** diferente,  
**Valdeli Moscatelli:** deram a  
**Vanessa Tsubone:** num  
**Valdeli Moscatelli:** data,  
**Vanessa Tsubone:** ambiente diferente, tá bom? Não, sem data, nem do manual,  
**Valdeli Moscatelli:** eles  
   
 

### 01:04:02

   
**Vanessa Tsubone:** nem  
**Valdeli Moscatelli:** falam  
**Vanessa Tsubone:** da  
**Valdeli Moscatelli:** assim: "Ah,  
**Vanessa Tsubone:** portaria  
**Valdeli Moscatelli:** até dia  
**Vanessa Tsubone:** e  
**Valdeli Moscatelli:** 21  
**Vanessa Tsubone:** nem  
**Valdeli Moscatelli:** você tem que fazer  
**Vanessa Tsubone:** nada.  
**Valdeli Moscatelli:** e não manda e não  
**Ivan Domingos Francisco:** Era  
**Valdeli Moscatelli:** manda, né?  
**Vanessa Tsubone:** Yeah.  
**Valdeli Moscatelli:** Tá bom.  
**Hudson Silva:** Ah,  
**Ivan Domingos Francisco:** dia  
**Hudson Silva:** mas  
**Ivan Domingos Francisco:** 20.  
**Hudson Silva:** foi assim com a primeira migração também. A gente ficou sabendo na véspera o que que era para ter feito. A gente que quebrou a cabeça antes, né?  
**Fabio Margulies:** Mas eu tenho só uma dúvida. Eh, a gente precisaria de alguma forma ter o CNPJ da empresa em algum lugar. A gente tem aqui, a gente já tem um novo consignado lá no em service hoje, né?  
**Hudson Silva:** Tem já tem  
**Fabio Margulies:** Já tem, né? Tá bom.  
**Hudson Silva:** esse dado, inclusive importante para fazer sessão, tá, Fábio? Cobrança,  
**Fabio Margulies:** Uhum.  
**Hudson Silva:** eu acredito que seja também, mas é importante também.  
**Fabio Margulies:** Tá.  
**Hudson Silva:** Beleza.  
**Fabio Margulies:** E aqui vocês vocês quebraram também nos tipos eh eh  
   
 

### 01:04:44

   
**Hudson Silva:** É, a gente quebrou por  
**Fabio Margulies:** na  
**Hudson Silva:** a,  
**Fabio Margulies:** implant  
**Hudson Silva:** a gente colocou  
**Fabio Margulies:** ou  
**Hudson Silva:** ativo, não renegociado, ativo, renegociado e e rescindidos. Eu acho que dá pra gente quebrar mais no detalhe aqui  
**Fabio Margulies:** adimplente  
**Hudson Silva:** depois.  
**Fabio Margulies:** na adimplente porque você tem na adimplência PF do rescindido, você tem na implência PF também do ativo e você tem na de implência PJ também, mas não sei  
**Hudson Silva:** Tudo  
**Fabio Margulies:** se isso  
**Hudson Silva:** aqui  
**Fabio Margulies:** impacta  
**Hudson Silva:** quebra,  
**Fabio Margulies:** de  
**Hudson Silva:** né?  
**Fabio Margulies:** alguma forma.  
**Hudson Silva:** Tudo isso é quebra em adimplant na admant.  
**Fabio Margulies:** É, eu não sei se só se tem se isso impacta de alguma forma. Não  
**Hudson Silva:** Mas  
**Fabio Margulies:** deveria.  
**Hudson Silva:** o cara ativo, qual é a diferença do carativo não renegociado adimplant ativo não renegociado inadimplente no quesito compulsório? A gente não vai fazer da mesma forma.  
**Fabio Margulies:** Vai. Então, deveria, por isso acho que não deveria ter nenhum problema. Se tá de implant ou não adimplante. Não deveria mudar nada, né?  
   
 

### 01:05:28

   
**Fabio Margulies:** Só tô tentando pensar, ver se alguém tem pensa diferente.  
**Isabela Machado:** Então, a minha dúvida é o cara que só tiver aí na de influência PJ, né? aqueles casos de recuperação judicial, etc. Que que a gente vai fazer? Se vai deixar quietolo na admin e tratando isso da forma que a gente tá tratando  
**Hudson Silva:** Ah, tipo, a empresa que o cara trabalha tá  
**Isabela Machado:** a  
**Hudson Silva:** devendo,  
**Isabela Machado:** eh a empresa que não repassou pra gente.  
**Hudson Silva:** tá bom?  
**Fabio Margulies:** É, esse é o pior, porque se a gente não pode perder o controle,  
**Isabela Machado:** É,  
**Fabio Margulies:** o acompanhamento tem que continuar acontecendo, a gente tem  
**Isabela Machado:** é  
**Fabio Margulies:** que saber  
**Isabela Machado:** isso.  
**Fabio Margulies:** exatamente o que tá acontecendo. É,  
**Isabela Machado:** Uhum.  
**Fabio Margulies:** não sei. Esse aí é o único, é, são  
**Isabela Machado:** E  
**Hudson Silva:** Perí.  
**Fabio Margulies:** pouquíssimos  
**Isabela Machado:** precisa tomar  
**Fabio Margulies:** casos,  
**Isabela Machado:** cuidado porque se a gente leva isso para para fins, a gente precisa garantir que a gente tá com uma marcação de na influência PJ pra gente não cair num cenário de reestruturar o contrato do cliente, cobrar o cliente, negativar o cliente.  
   
 

### 01:06:20

   
**Fabio Margulies:** porque esse cara foi descontado. Esse é o grande ponto.  
**Isabela Machado:** Exatamente.  
**Fabio Margulies:** conto e a empresa não repassou pra gente.  
**Hudson Silva:** Ô gente, na migração não compulsória a gente gerou um crédito novo, né? Nesse aqui a gente não definiu se a gente vai ter um crédito novo ou não, né?  
**Isabela Machado:** Não vai ter para ser compulsório, pelo  
**Hudson Silva:** Não vai  
**Isabela Machado:** menos é  
**Hudson Silva:** ter.  
**Isabela Machado:** o que a gente entende.  
**Fabio Margulies:** em algum em algum momento a gente quer  
**Hudson Silva:** É, mas então ele não vai passar pela BSP, então, né? Ele ele vai mudar literalmente de tipo de produto aqui. Então, tá bom. É porque eu tava pensando para esse caso na plantasse um contrato novo, o fundo ia barrar, a gente ia ter aqueles mesmos problemas lá que a gente tá tendo com os contratos de BSP,  
**Fabio Margulies:** por isso a  
**Hudson Silva:** mas  
**Fabio Margulies:** gente não  
**Hudson Silva:** não  
**Fabio Margulies:** pode  
**Hudson Silva:** vai, tá bom? E aí, e  
**Fabio Margulies:** Sério,  
**Hudson Silva:** aí eu entendo que vai, algum time aqui vai ter que pegar esse cara e jogar para data prévio, né?  
**Fabio Margulies:** na verdade, na verdade eu não sei, tá, Wson?  
   
 

### 01:07:11

   
**Fabio Margulies:** É, é meio complexo. Vamos supor que o cara agora tá em outra empresa, inclusive vai saber ele. E e o que tá e o contrário na teoria foi quitado. Pensa que era a última parcela, a empresa a empresa não repassou, a gente deveria ter dado a baixa, não deu. O cara tá em outra empresa. Beleza, de repente a gente não vai fazer só para não arrumar mais problema.  
**Walkirya Silva:** Então, mas esses casos não é só a gente não enviar eh pra data préve e inserir eles aqui em FOPS como um consignado recindido?  
**Fabio Margulies:** É que não necessariamente essa pessoa tá recindida, né? O problema é que você vai ter ativo que vai estar com parcela inadimplente, mas não porque não descontou do salário dele, porque a empresa não repassou o valor. E  
**Walkirya Silva:** Verdade.  
**Fabio Margulies:** aí a gente não pode cobrar esse esse cara, a gente não pode cobrar porque esse cara ele teve. Então a gente tem que garantir que tem as marcações corretas. A gente tem que saber quem é essa pessoa, que aí na implência tá na PJ e não na PF. Porque se  
**Walkirya Silva:** É.  
   
 

### 01:08:09

   
**Fabio Margulies:** diferente do cara que, ah, a empresa não descontou o salário dele, não não descontou o salário dele, ele deve. Isso é a pessoa  
**Walkirya Silva:** Uhum.  
**Fabio Margulies:** deve, por mais  
**Walkirya Silva:** É,  
**Fabio Margulies:** que a empresa  
**Walkirya Silva:** a gente não  
**Fabio Margulies:** errada.  
**Walkirya Silva:** tem uma marcação para PJ que tá na DM Plant. Ele é um é consignado normal que o pessoal de BP faz o controle ali manualmente para cobrar a empresa.  
**Fabio Margulies:** Eh, então, e isso é um cenário que pode acabar se repetindo novo consignado, inclusive, né? A gente tem que pensar nisso. É um ponto que a gente tem que pensar. Mas eu trouxe mais para para ficar na cabeça aí, pessoal. Eu não tenho uma resposta também.  
**Hudson Silva:** Boa. Ô gente, quem é verba  
**Fabio Margulies:** Eu  
**Hudson Silva:** é BSP, né? Hoje eh pros casos tombados também vai ser BSP, tipo,  
**Valdeli Moscatelli:** Não.  
**Hudson Silva:** não vai ser tem que ser BU ou Finops, né?  
**Valdeli Moscatelli:** Sim.  
**Hudson Silva:** Buu ou Finops.  
**Fabio Margulies:** entendo que teria que ser fins, né? Porque a gente tá tombando o contrato para lá, mas não sei.  
   
 

### 01:09:12

   
**Fabio Margulies:** M.  
**Valdeli Moscatelli:** Então, e se o contrato já tá lá? Sei.  
**Apresentação de Hudson Silva:** Ora  
**Hudson Silva:** Pois é, porque essa essa é a minha dúvida assim, né? Se a gente a gente é verba antes de tombar ou tomba para depois aver, né? Porque aí isso isso define onde  
**Valdeli Moscatelli:** A gente é e eu  
**Hudson Silva:** vi  
**Valdeli Moscatelli:** acho uma  
**Hudson Silva:** todos os  
**Valdeli Moscatelli:** pendência  
**Hudson Silva:** contatos.  
**Valdeli Moscatelli:** data prév porque vai que a gente vai aver, não consegue e migrou. Eu eu  
**Hudson Silva:** Exatamente.  
**Valdeli Moscatelli:** entendo que deveria primeiro aver eh,  
**Hudson Silva:** E tomar  
**Valdeli Moscatelli:** para garantir eh tombar, né? tombar que eles falaram que o que eles disseram que ia ser uma PI parecida com averbação, só que eles iam tirar as restrições lá do datapev. Foi essa mensagem que eles eh passaram.  
**Hudson Silva:** bom. Então, possivelmente vai ficar em benefício.  
**Valdeli Moscatelli:** Talvez só abre lá para long fazer isso.  
**Hudson Silva:** É. Eu vou deixar aqui no meio aqui.  
**Valdeli Moscatelli:** É, eu acho que aí a gente não não discutiu aí tecnicamente,  
   
 

### 01:10:08

   
**Hudson Silva:** Tá bom.  
**Valdeli Moscatelli:** mas é ou ouan que vai fazer ou é a BU que vai fazer.  
**Hudson Silva:** Beleza.  
**Valdeli Moscatelli:** PSP dessa vez tá livre,  
**Hudson Silva:** Livrou. Tá vazio aqui. Vamos botar coisa  
**Valdeli Moscatelli:** pelo  
**Hudson Silva:** pros caral.  
**Valdeli Moscatelli:** amor de Deus. Já tem um monte lá.  
**Hudson Silva:** Gente, acho que acho que é isso aqui. Não sei se a gente tem mais coisa aqui hoje. Acho que a  
**Valdeli Moscatelli:** Tá.  
**Hudson Silva:** ideia  
**Apresentação de Hudson Silva:** Ora  
**Hudson Silva:** é amanhã a gente levantar mais alguns pontos aqui. E eu queria falar sobre collection, cara. É porque eu tô, eu não sei se, se, se eu tô excluindo um pouco collection dos meus pensamentos, mas eu entendo que muda bastante coisa aqui também, né?  
**Valdeli Moscatelli:** O que o que já tá de rescindidos? Eh, não, não vamos falar de rescindidos, né, para não confundir,  
**Hudson Silva:** É um ativos, né?  
**Valdeli Moscatelli:** tá?  
**Hudson Silva:** Ativos  
**Valdeli Moscatelli:** Vamos falar  
**Hudson Silva:** falar,  
**Valdeli Moscatelli:** de  
**Hudson Silva:** né?  
**Valdeli Moscatelli:** ativos, né? O que tá de ativo novo consignado já tá bordando aqui em FOPS.  
   
 

### 01:10:59

   
**Valdeli Moscatelli:** Se aqui ele tiver um ativo, ativo não vai pro recupera,  
**Hudson Silva:** Exatamente.  
**Valdeli Moscatelli:** então se ele se tornar rescindido, se esse ativo que entrar em fim se torna rescindido, aí ele vai pro recupera e já tá tudo certo. O fluxo já funciona.  
**Hudson Silva:** Então, por enquanto  
**Isabela Machado:** Yeah.  
**Hudson Silva:** para ativo não tem nenhuma ação.  
**Valdeli Moscatelli:** Não, se ele  
**Hudson Silva:** Aham.  
**Valdeli Moscatelli:** tá ativo, tá tudo certinho. Não, não tô enxergando nada não.  
**Isabela Machado:** É, eu acho que o ponto em collection, gente, é que a gente tá tendo que refazer tudo. Então, a gente vai precisar da celeridade lá pra gente não cair com problema de inadimplência logo, porque agora toda a nova rescisão vai ser, a partir do momento da migração compulsória, toda a nova rescisão vai ser uma nova rescisão do novo consignado. Então, a gente vai crescer bem rápido o portfólio rescindido do produto novo, bem  
**Valdeli Moscatelli:** Tá.  
**Isabela Machado:** mais rápido do que tá crescendo hoje. Então, acho que é mais uma questão de celeridade no que já tá no backlog lá, do que propriamente a migração compulsória em si  
   
 

### 01:11:59

   
**Valdeli Moscatelli:** Mas  
**Isabela Machado:** impactar  
**Valdeli Moscatelli:** mas Isa,  
**Isabela Machado:** em mais  
**Valdeli Moscatelli:** o  
**Isabela Machado:** alguma  
**Valdeli Moscatelli:** recindido  
**Isabela Machado:** outra coisa.  
**Valdeli Moscatelli:** novo consignado, ele já tá lá no recupero,  
**Isabela Machado:** Ele tá, Való, é que a gente tem várias coisas para fazer ainda, né? Então a gente tem várias vários pontinhos ali de a negativação, comunicação,  
**Valdeli Moscatelli:** tá?  
**Isabela Machado:** renegociação e assim por diante que a gente precisa fazer que existe  
**Valdeli Moscatelli:** Tá,  
**Isabela Machado:** no  
**Valdeli Moscatelli:** mas  
**Isabela Machado:** legado e ainda não existe no novo. Mas assim, ele nascer  
**Valdeli Moscatelli:** isso  
**Isabela Machado:** no recupera,  
**Valdeli Moscatelli:** isso  
**Isabela Machado:** ele  
**Valdeli Moscatelli:** o ponto é  
**Isabela Machado:** já  
**Valdeli Moscatelli:** esse,  
**Isabela Machado:** nasce, tá gente?  
**Valdeli Moscatelli:** nascer no recupera, isso já funciona. Agora que precisa evoluir lá no recupera, sim. Então aqui se a gente ficar aqui no escopo, que é a migração compulsória, não tem nada.  
**Hudson Silva:** renegociação de ativo tá sendo feito como para para esses casos.  
**Isabela Machado:** Eu  
   
 

### 01:12:45

   
**Hudson Silva:** Vou dar  
**Valdeli Moscatelli:** Não,  
**Hudson Silva:** um exemplo aqui. Eh, extensão de prazo, quando a gente precisa fazer com super margem lá, ele ele não vai pro recupero ainda, né? Ele é feito internamente aqui com a gente. Tá bom. Acho que beleza.  
**Valdeli Moscatelli:** tá aqui ainda emops.  
**Hudson Silva:** Beleza. Então aqui o collection continua sem escop ainda nesse ponto.  
**Valdeli Moscatelli:** Isso. Exato.  
**Hudson Silva:** Mas FPS precisa.  
**Valdeli Moscatelli:** Tem um monte de coisa para Fi  
**Hudson Silva:** Segunda,  
**Valdeli Moscatelli:** o O Vini. O Vini volta quando? Segunda.  
**Hudson Silva:** segunda  
**Valdeli Moscatelli:** Ah, chegou hoje.  
**Hudson Silva:** não, segunda que vem,  
**Valdeli Moscatelli:** Ah, tá,  
**Hudson Silva:** inclusive, ô, acho que a gente precisa falar num fora apartado aqui sobre capacity  
**Valdeli Moscatelli:** tá bom.  
**Hudson Silva:** dois eu puxo.  
**Valdeli Moscatelli:** Vamos, vamos, vamos ver se a gente consegue conversar amanhã.  
**Hudson Silva:** Tá bom.  
**Valdeli Moscatelli:** Beleza. Amanhã você falou que tem a reunião às 9. Eh, eu eu tenho médico às 7:20. Eu acho que até às 9 eu tô em casa, tá?  
**Hudson Silva:** Beleza. A gente acho que é isso, né?  
   
 

### A transcrição foi encerrada após 01:14:08

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
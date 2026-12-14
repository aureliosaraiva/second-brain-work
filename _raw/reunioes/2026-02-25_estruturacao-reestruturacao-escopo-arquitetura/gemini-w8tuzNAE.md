# ð Observações  

 25 de fev. de 2026

## Estruturação & Reestruturação\[Escopo/Arquitetura\]

Convidados [Eduardo Costa](mailto:jose.costa@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Amanda Martins Castanheira](mailto:amanda.castanheira@creditas.com) [André Paz](mailto:andre.paz@creditas.com) [Ivan Domingos Francisco](mailto:ivan.francisco@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [~~Cintia Soares Da Silva~~](mailto:cintia.soares@creditas.com)

Anexos [Estruturação & Reestruturação\[Escopo/Arquitetura\]](https://www.google.com/calendar/event?eid=NGg3aHNqcjI3cDdvMGVicGo4OXVoY2IxNG4gcm9kcmlnby5jYXJ2YWxobzFAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.qha4x6931e03) 

  

### Resumo

Os participantes Amanda Martins Castanheira, Rodrigo Silva De Carvalho, Eduardo Costa, Ana Lucia, André Paz, Marcelo Lucio Onofre Nogueira, Aurelio Saraiva e Ivan Domingos Francisco discutiram a iniciativa de modernização da arquitetura de empréstimos, com Amanda Martins Castanheira apresentando o planejamento que inclui a Central de Negociação para Auto Equity no Q3 e Consignado no Q4, e Eduardo Costa e André Paz detalhando a arquitetura unificada focada em um componente central "Loan Proposal" para gerenciar crédito e ofertas em todas as jornadas. O grupo debateu a centralização dos fluxos de oferta, concordando que a padronização e a unificação da arquitetura são o caminho preferível para evitar gargalos e otimizar processos, mesmo com as particularidades de cada produto. Além disso, Ana Lucia sugeriu incluir no cronograma o Home Equity para 2027, condicionado à modernização, e André Paz, Aurelio Saraiva e Ivan Domingos Francisco discutiram o status e a viabilidade do *cross-sell* na nova estrutura.

### Detalhes

  - **Duração da Viagem e Localização dos Participantes**: A conversa começou com comentários sobre a distância entre as localizações de Amanda Martins Castanheira (Zona Leste) e Rodrigo Silva De Carvalho (Zona Norte), com Rodrigo Silva De Carvalho mencionando que o trajeto é complicado e que levou duas horas e meia para chegar ao Morumbi no primeiro dia. Amanda Martins Castanheira relatou que seu percurso de metrô e trem leva cerca de uma hora e pouco, enquanto Eduardo Costa, que mora no Jardim São Paulo, próximo a Santana, descobriu que reside a menos de 1 km de distância de Rodrigo Silva De Carvalho ([00:00:00](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.g7o6mt5ta740)).
  - **Discussão sobre o Orto Florestal**: Ana Lucia mencionou o Parque Orto Florestal, perguntando sobre parques na Zona Norte. Rodrigo Silva De Carvalho e Eduardo Costa descreveram o Orto Florestal como um local bem legal e diferente do Ibirapuera, sendo mais voltado para a natureza e com trilhas e um restaurante, o que Eduardo Costa destacou como sendo mais fechado e com menos contato com ruas. Ana Lucia expressou o desejo de visitar o parque em um futuro passeio por São Paulo, já que para quem não é da Zona Norte, é considerado distante ([00:02:20](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.af4brjccuyrf)).
  - **Condições Climáticas em Brasília**: André Paz informou que estava frio e chovendo onde eles estavam, descrevendo o clima como esquisito, enquanto Ana Lucia relatou estar com o ar-condicionado ligado. Rodrigo Silva De Carvalho compartilhou uma experiência de corrida em Brasília, onde o clima era seco e a temperatura chegava a quase 30 graus, o que o fez terminar a corrida com o nariz sangrando ([00:03:30](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.3lsr8cns1ol2)). André Paz mencionou que o período de setembro é de seca e baixas temperaturas noturnas, sugerindo que não venham para lá no meio do ano ([00:04:36](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.90kwyglv9gmt)).
  - **Ausências e Atrasos na Reunião**: Ana Lucia comunicou que Gabi se atrasaria devido a um compromisso sobre crédito consignado com a Febraban, pedindo que começassem a reunião. Rodrigo Silva De Carvalho perguntou sobre a participação de Cíntia, mas Amanda Martins Castanheira informou que ela provavelmente não participaria ([00:04:36](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.90kwyglv9gmt)).
  - **Contexto e Objetivos da Iniciativa**: Eduardo Costa introduziu a discussão notando que os novos programas estão em fases variadas, mas que este time já tem clareza sobre o que precisa ser feito devido aos monográficos. Eles passaram as últimas semanas discutindo a proposta de solução e arquitetura, incluindo conversas com o time de Auto Equity e o time de Acquisition, para esclarecer dúvidas sobre o começo da esteira ([00:05:39](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.zbubc31lmfca)). Ana Lucia sugeriu que, para garantir o alinhamento, eles revisitassem a introdução e o cronograma macro, dedicando a segunda parte à arquitetura e aos aspectos técnicos ([00:07:15](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.fbc30ujrm23)).
  - **Revisão da Experiência do Usuário e Termos**: Amanda Martins Castanheira confirmou que não houve alterações na experiência do usuário e começou a apresentar o planejamento, que inclui comunicação após análise de elegibilidade e visibilidade no painel e na aba de empréstimos ([00:07:15](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.fbc30ujrm23)). Ana Lucia apontou que Sérgio e Eno não gostaram do termo "reorganize", que a Giovana Design estava substituindo por "oferta central de negociação", apesar de o Itaú usar termos de reorganização ([00:08:37](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.1m8lt1mkyx38)). As opções de escolha do cliente, como Top-Up e troca de data de vencimento, são seguidas por um resumo e etapas obrigatórias, como biometria ([00:10:20](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.vfnepzw3tayz)).
  - **Desembolso e Estrutura de Contratos**: Amanda Martins Castanheira detalhou a fase opcional, que inclui validação de chave Pix e emissão/assinatura de contrato, e o desembolso, que também é opcional. Ana Lucia questionou se seria realista oferecer feedback instantâneo de desembolso na tela, pois o processo tem passos internos (conexão com BTG e realienação de garantia para Top-Up) que levam tempo ([00:11:42](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.f52nbo56pqfw)). Aurelio Saraiva afirmou que, atualmente, nenhuma experiência possui um fluxo pós-assinatura de contrato e que o time não está preparado para um feedback instantâneo ([00:12:58](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.cmoqhhpblbo4)).
  - **Integração com Cartões e Cronograma Macro**: Marcelo Lucio Onofre Nogueira levantou a possibilidade de integrar o Top-Up com cartões de crédito como meio de desembolso ([00:14:10](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.2w5tojw4o3i8)). Ana Lucia concordou que faz sentido preparar algo para a integração com cartões e sugeriu que Amanda Martins Castanheira converse com Gabi e João (designer) sobre onde isso se encaixaria na jornada ([00:15:47](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.oynhqrxmigxi)). O cronograma macro planejado por Amanda Martins Castanheira focaria em arquitetura e partes fundacionais no Q2, com o caso de uso Top-Up para Auto Equity, disponibilização da Central de Negociação para Auto Equity no Q3, e para Consignado no Q4 ([00:17:40](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.nonauozab1u4)).
  - **Alinhamento de Cronogramas e Desafios com Consignado**: Aurelio Saraiva informou que a iniciativa do novo Auto Equity, focado em First Loan (primeiro empréstimo), planeja começar a rodar os primeiros contratos por volta do início ou meados de abril. Ele estimou que o Top-Up poderia ser colocado em produção e testado em meados ou final de abril ([00:19:07](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.f7rhptkpx3bn)). Ana Lucia antecipou que Sérgio questionaria a necessidade de um trimestre inteiro para disponibilizar a Central de Negociação para Consignado, sendo que a mesma já estaria disponível para Auto Equity no Q3 ([00:20:09](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.ikzo8ukkijx1)). Aurelio Saraiva explicou que a complexidade do Consignado envolve a integração de ida e volta com o Dataprev, o que o torna um produto diferente e que justifica o tempo ([00:21:28](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.mgeq3hidjnzl)).
  - **Inclusão de Home Equity no Cronograma**: André Paz notou a ausência de Home Equity no cronograma, mencionando que a mudança de arquitetura deve cobrir todos os produtos ([00:21:28](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.mgeq3hidjnzl)). Aurelio Saraiva estimou que Home Equity demoraria para entrar, e o Top-Up para este produto só seria viável em 2027, e não em 2026, devido à migração necessária. Ana Lucia sugeriu incluir "2027 Top-Up e Central de Negociação para Home Equity" no cronograma, condicionado à modernização ([00:22:35](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.n7g9dnk9v7p)).
  - **Planejamento Técnico e Discovery de Home Equity**: Aurelio Saraiva afirmou que o discovery técnico para a nova esteira de Auto Equity começará em abril, após o lançamento do primeiro contrato. Ele explicou que, após isso, o esforço será dividido para Home Equity, focando no planejamento de componentes e desafios para que possam se preparar ([00:23:44](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.go5861dgli53)).
  - **Automação de Aditivos no Top-Up Auto Equity**: Eduardo Costa destacou que o Top-Up Auto Equity possui duas categorias: reestruturação (quitação) e aditivos, sendo a reestruturação já parcialmente automatizada com pré-aprovados ([00:23:44](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.go5861dgli53)). Por outro lado, o processo de aditivo é manual, envolvendo sistemas antigos e consultores, e o objetivo é automatizá-lo completamente, desde a pré-aprovação até a análise de crédito, para criar uma jornada de autoatendimento ([00:25:02](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.1cqoc88iopk1)). Eles ainda precisam definir se a primeira entrega do Q2 incluirá ambos os tipos ou se o aditivo será lançado separadamente ([00:26:30](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.tbza62ds9f8u)).
  - **Estrutura de CCBs (Cédulas de Crédito Bancário) e Top-Up**: Ana Lucia informou que o time de Cartão de Crédito está definindo um novo formato de CCBs com uma "CCB mãe" para todos os contratos de Auto Equity, o que facilitará o fluxo de Top-Up, eliminando a necessidade de realienações e atualização de documentos ([00:26:30](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.tbza62ds9f8u)). Em um cenário de Top-Up, se o contrato original do cliente for no formato antigo, o movimento de Top-Up será aproveitado para criar a nova estrutura (CCB mãe e CCB filhote) para ele ([00:28:22](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.o40s4uye6ms3)) ([00:30:52](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.7ol6uyqxmdk9)). Ana Lucia orientou Amanda Martins Castanheira a procurar Gabi e Margulhes para discutir essa estrutura de CCBs, pois ela é importante para o Top-Up no Q2 ([00:29:35](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.u0h8nxer0i7q)).
  - **Ajustes Finais no Cronograma e Início da Discussão de Arquitetura**: Amanda Martins Castanheira confirmou os ajustes no cronograma: incluir o disclaimer de Home Equity para 2027 e remover a unificação dos backends de collections. Eduardo Costa então começou a apresentar o desenho da arquitetura unificada, resumindo a estratégia, os problemas atuais e os objetivos da iniciativa ([00:32:23](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.xqywinkbhzsg)).
  - **Arquitetura Unificada: Captação e BFF**: Eduardo Costa explicou que o desenho da arquitetura visa unificar os componentes para fluxos de estruturação e reestruturação, focando inicialmente no Top-Up e reestruturação. A captação incluirá várias origens (App, Web, WhatsApp, Consultor). Eles planejaram um componente BFF (Backend for Frontend) que traduzirá as requisições das ferramentas de frontend (telas) para os sistemas internos de backend e que se integrará ao Recupera, que por sua vez se conectará ao time de modernização de collections ([00:33:43](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.8bixhqjmtar2)).
  - **Acquisition e Componente Loan Proposal**: A gravação de dados em Acquisition é opcional, focada em registrar informações de campanhas de marketing ([00:35:10](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.fg0vslavccy)). Eles decidiram criar um componente central chamado "Loan Proposal" (Proposta de Empréstimo) para a etapa de crédito e oferta, que cobrirá todos os fluxos (First Loan, Top-Up, Reestruturação) ([00:36:40](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.la3k6ylb6f7b)). O objetivo do Loan Proposal é gerar uma proposta de simulação que o cliente pode aceitar ou não ([00:37:59](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.q1er2yk5zqpd)).
  - **Orquestrador, Low Application e Execução de Tarefas**: O fluxo de crédito e oferta usará a nova arquitetura do Auto Equity, que inclui um orquestrador padronizado (usando Temp.IO) integrado ao componente de Loan Application ([00:37:59](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.q1er2yk5zqpd)). A Loan Application representará a solicitação de empréstimo e gerará tarefas, e o Loan Proposal reagirá a essas tarefas para executá-las ([00:39:18](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.44wc80cc15ap)). Após a aceitação da proposta, o orquestrador gera novas tarefas que serão executadas nas experiências da BU (Business Unit), como biometria e validação de documentos, antes de seguir para a fase final de contrato e desembolso ([00:40:33](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.xdvx5u33fn78)).
  - **Consultas de Saldo Devedor e o Componente Billing**: Ana Lucia perguntou como seria tratada a dependência de Billing para recuperar o valor presente da dívida, que é essencial para o cálculo do plano de parcelas em reestruturação ([00:42:01](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.4wtw1wblc9gc)). André Paz esclareceu que o componente Loan Proposal faria essa consulta de saldo devedor, que seria imputado para o Offers/Pricing, o que significa que o Loan Proposal precisaria de uma conexão direta com Loan para buscar esses dados ([00:43:28](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.pmj07itzi32k)).
  - **Plataforma de Negociação (Negotiation Platform) e Cobrança**: Ana Lucia questionou o papel da Plataforma de Negociação (Negotiation Platform) no desenho, notando que ela parece estar mais ligada ao fluxo de cobrança (Collections) ([00:44:46](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.2ngqn1zha57u)). Ana Lucia sugeriu que, em vez de o Loan Proposal consumir o Negotiation Platform, seria mais lógico o inverso: o Negotiation Platform consumiria as opções de renegociação geradas por essa nova estrutura para ações de cobrança ([00:46:00](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.mskcu0zkybb)). No entanto, dados de negociação (como histórico de inadimplência) do Negotiation Platform poderiam ser compartilhados com o Decision Engine para subsidiar políticas de concessão de propostas ([00:47:15](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.8pkbhtds2bsd)).
  - **Unificação do Crédito e Oferta (First Loan)**: Eduardo Costa apresentou um segundo desenho, muito semelhante, que incorpora o First Loan, reforçando a ideia de que o mesmo componente Loan Proposal seria responsável pelo crédito e oferta para todas as jornadas de estruturação e reestruturação ([00:48:44](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.5fg8oy6ll5wq)). Essa centralização forçará a padronização do fluxo de crédito e oferta entre as BUs. Aurelio Saraiva concordou que a opção de centralizar e padronizar o fluxo de crédito e oferta é o melhor caminho, apesar das preocupações com a especificidade das BUs ([00:51:33](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.ksggjgd9y66a)) ([00:58:05](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.4ia3saacd6mc)).
  - **Central de Negociação e Componentes Visuais**: Ana Lucia questionou onde a Central de Negociação (a tela que exibe as ofertas) se encaixaria no desenho ([00:53:15](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.42nkyijoeccs)). Aurelio Saraiva explicou que essas telas são componentes de frontend separados do Loan Proposal, mas que usam o Loan Proposal para tomada de decisão e orquestração de alternativas de fluxo ([00:54:40](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.lkbd7y2v77g)). André Paz perguntou, então, de quem seria a responsabilidade pelas telas do First Loan, já que a experiência do reorganize não se aplicaria ([00:55:41](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.legw16aibxgc)). Eduardo Costa concluiu que o App/Web e seus BFFs usariam o Loan Proposal como backend para exibir as opções e condições de simulação, o que significa que o mesmo backend Loan Proposal atenderia tanto a central de renegociação quanto as telas de First Loan ([00:56:48](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.j68mi1b0m4wm)).
  - **Centralização de Fluxos de Oferta**: Aurelio Saraiva argumentou a favor da centralização dos fluxos de geração de ofertas de reestruturação e ofertas First Law, apesar das suas particularidades. Mesmo que isso envolva ter fluxos ou alternativas diferentes dentro do mesmo serviço (\`loan proposal\`), é preferível a ter as soluções espalhadas, pois a centralização permite analisar o que há em comum e otimizar os processos ([00:59:36](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.7yu4yvjcq4zc)). A centralização possibilitará que a equipe de oferta na Credit evolua ([01:00:49](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.arqcsh1i0adn)).
  - **Riscos da Abordagem Centralizada Multiproduto**: André Paz levantou a preocupação de que ter múltiplas alternativas em um único fluxo pode levar o componente \`Loan Proposal\` a desenvolver o Product Feature Definition (PFD) para cada produto, transformando-o em uma plataforma multiproduto em vez de uma plataforma agnóstica ([01:00:49](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.arqcsh1i0adn)). Eles expressaram que essa abordagem pode gerar conflito entre os múltiplos produtos e um único time responsável pode se tornar um gargalo na otimização de funil, caso as business units (BUs) demandem um alto nível de particularidade ([01:02:02](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.bpp24rc1204a)).
  - **Unificação versus Parametrização**: Ana Lucia expressou otimismo, sugerindo que é viável criar uma plataforma unificada em vez de cair em um cenário multiproduto, vendo as diferenças entre produtos (como Auto Equity e Home Equity) mais como uma questão de parametrização de políticas do que de funcionalidade fundamental. Aurelio Saraiva concordou com a ideia de uma plataforma unificada, mas enfatizou a necessidade de avançar com o fluxo de Auto Equity na nova esteira ([01:02:50](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.9we47guony3r)). Eles sugeriram que, em um primeiro momento, a solução será centralizada para evitar atrasos, e a unificação arquitetônica será desenvolvida posteriormente ([01:02:02](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.bpp24rc1204a)) ([01:04:26](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.vg4awasnifjs)).
  - **Priorização da Abordagem de Plataforma**: Ana Lucia sugeriu que o time deve começar com a premissa de que a plataforma unificada é possível, e só então considerar alternativas se a abordagem inicial falhar ([01:04:26](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.vg4awasnifjs)). Eles pediram para incluir um ponto de atenção sobre o componente de \`negotiation\` no material de experiência e destacaram que falta definir a data de início do plano para apresentar a proposta a Sérgio. Eduardo Costa sugeriu gerar visões que conectem a experiência aos componentes de forma mais resumida para a conversa executiva ([01:05:14](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.wdr9nlv7lbui)).
  - **Discussão sobre Cross-sell**: Marcelo Lucio Onofre Nogueira questionou se o *cross-sell* de produtos (como mudar a garantia de carro para casa) caberia na centralização, possivelmente como uma parametrização do \`Loan Proposal\`. Eduardo Costa e André Paz notaram que um *cross-sell* que envolve a quitação de um contrato anterior para gerar um novo com uma nova garantia pode ser similar a um *First Law* ou a um *Topup Refin* entre produtos ([01:06:31](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.gy42r8yh7900)).
  - **Status do Cross-sell no Foco Atual**: André Paz esclareceu que a discussão sobre *cross-sell* apareceu anteriormente, mas foi removida do foco atual, pois Aurelio Saraiva indicou que não era de interesse desenvolver isso no momento ([01:06:31](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.gy42r8yh7900)) ([01:09:21](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.iljcf5bzcsqn)). Eles observaram que, embora o suporte técnico para esse cenário esteja próximo devido à estrutura de *fallbacks*, a possibilidade de alteração de garantia não está detalhada na central de renegociação atual ([01:08:07](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.urqu517q65zr)) ([01:10:33](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.s0k0fxh0cn5x)).
  - **Diferença entre Cross-sell e First Law**: Ivan Domingos Francisco levantou um cenário onde a nova garantia não cobriria toda a margem, e o cliente apenas gostaria de um contrato adicional ([01:09:21](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.iljcf5bzcsqn)). André Paz diferenciou que o *First Law* ocorre quando o cliente deseja manter os dois contratos, enquanto o cenário de *cross-sell* debatido envolve a alteração do perfil da dívida do cliente, trocando um contrato pelo outro, como em uma renegociação de taxa que exige uma nova garantia ([01:10:33](https://docs.google.com/document/d/1ELwlPEP-j3pk6aAxas5sz_HN4nfFecJV6sAw8tuzNAE/edit?ouid=108913238464406425154#heading=h.s0k0fxh0cn5x)).

### Próximas etapas sugeridas

  - Amanda Martins Castanheira buscará Gabi e Margulhes para discutir a questão das estruturas de CCBs e a opção de cartão na experiência de auto equity para o Q2.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=DfUE03pjXfp6RDJjNfMGDxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 25 de fev. de 2026

## Estruturação & Reestruturação\[Escopo/Arquitetura\] - Transcrição

### 00:00:00

   
**Amanda Martins Castanheira:** Bom dia. Bem, bem também. Tô com você. Zona norte. Tô na zona leste.  
**Rodrigo Silva De Carvalho:** É, não é longe não,  
**Amanda Martins Castanheira:** Não tá  
**Rodrigo Silva De Carvalho:** só é, só é contramão,  
**Amanda Martins Castanheira:** perto.  
**Rodrigo Silva De Carvalho:** né? Para ir pro escritório é  
**Amanda Martins Castanheira:** É.  
**Rodrigo Silva De Carvalho:** complicado.  
**Amanda Martins Castanheira:** Nossa, para você também, né? Só de sair da zona norte já  
**Rodrigo Silva De Carvalho:** O primeiro dia do inverso,  
**Amanda Martins Castanheira:** é  
**Rodrigo Silva De Carvalho:** né, porque era não sabia como funcionar, enfim, estacionamento, entre outras coisas. Eu saí daqui às 6 horas da manhã. Eu cheguei no Morumbi 8:30. Sem sem condições.  
**Amanda Martins Castanheira:** surreal.  
**Rodrigo Silva De Carvalho:** Sem condições,  
**Amanda Martins Castanheira:** Muito ruim mesmo.  
**Rodrigo Silva De Carvalho:** né? Mesmo de moto aí. Agora vou de moto,  
**Amanda Martins Castanheira:** Eu  
**Rodrigo Silva De Carvalho:** mas de moto ainda são 40 minutos.  
**Amanda Martins Castanheira:** não tá perto não. Eu se eu vou de metrô e trem dá uma hora e pouquinho também.  
   
 

### 00:01:14

   
**Rodrigo Silva De Carvalho:** É linha vermelha, né? Tem vermelha,  
**Amanda Martins Castanheira:** Uhum.  
**Rodrigo Silva De Carvalho:** amarela, tem esmeralda.  
**Amanda Martins Castanheira:** É. Eu pego no  
**Rodrigo Silva De Carvalho:** Difícil.  
**Eduardo Costa:** Qual a estação que você pega na linha vermelha?  
**Amanda Martins Castanheira:** tatuapé.  
**Eduardo Costa:** Ah, tá. É um tempo atrás eu morava perto da estação Vila Matilde, que é um pouquinho antes, né? Mas agora eu tô na zona norte faz uns 4,  
**Amanda Martins Castanheira:** Sei  
**Eduardo Costa:** 5 anos.  
**Amanda Martins Castanheira:** tudo  
**Eduardo Costa:** E e o mais curioso é que eh conversando com o Rodrigo,  
**Amanda Martins Castanheira:** agora.  
**Eduardo Costa:** a gente descobriu que mora a menos de 1 km a pé, eu acho. É muito perto.  
**Rodrigo Silva De Carvalho:** É muito perto.  
**Eduardo Costa:** Impressionante.  
**Amanda Martins Castanheira:** Onde que vocês estão?  
**Rodrigo Silva De Carvalho:** Vamos  
**Eduardo Costa:** É no Jardim São Paulo,  
**Rodrigo Silva De Carvalho:** ver.  
**Eduardo Costa:** que é um depois de Santana, na zona norte.  
**Rodrigo Silva De Carvalho:** É lado da estação praticamente.  
**Eduardo Costa:** Zona norte a gente sempre fala Santana porque o pessoal não conhece. Tá igual o tatuapé da zona leste.  
**Rodrigo Silva De Carvalho:** É essa é  
**Amanda Martins Castanheira:** Tá bem isso.  
**Rodrigo Silva De Carvalho:** referência.  
   
 

### 00:02:20

   
**Ana Lucia:** Exatamente. Que eu conheço de zona norte é o eh Santana. Olha, trabalhava com um rapaz que morava perto do, como é que é o nome? De um parque grande que tem uma vegetação assim aí na zona norte.  
**Rodrigo Silva De Carvalho:** do orto orto florestal é bem  
**Ana Lucia:** É borc.  
**Ivan Domingos Francisco:** Ok.  
**Ana Lucia:** Eu tento falar.  
**Eduardo Costa:** É bem legal lá.  
**Rodrigo Silva De Carvalho:** bonito,  
**Eduardo Costa:** É bem diferente do Birapuera, né? Porque no Birapuera, apesar de ter ser grande,  
**Rodrigo Silva De Carvalho:** Mais  
**Eduardo Costa:** vira e mexe você dá de cara com rua,  
**Ana Lucia:** Qualquer  
**Eduardo Costa:** tal assim, né? Já no orto é totalmente fechado assim, tem umas trilhas lá dentro, então é um parque bem diferente assim.  
**Rodrigo Silva De Carvalho:** tem a pedra ali para subir, né? Tem um restaurante lá em cima para tomar café. Bem legal.  
**Eduardo Costa:** É, é mais natureza assim.  
**Ana Lucia:** dia eu vou fazer um rolê alternativo.  
**Eduardo Costa:** É para quem não é da zona norte é longe para vir até  
**Rodrigo Silva De Carvalho:** Ne.  
**Ana Lucia:** É assim, um dia eu vou me deslocar a São Paulo para passear, fazer coisas e  
**Eduardo Costa:** aqui.  
**Ana Lucia:** aí  
**Ivan Domingos Francisco:** อ  
**Ana Lucia:** tudo bom, gente?  
   
 

### 00:03:30

   
**Ana Lucia:** Paz, tá frio aí?  
**André Paz:** Esfriou  
**Ana Lucia:** Caramba, eu tô aqui com ar ligado no talo.  
**André Paz:** aqui.  
**Eduardo Costa:** Tô vendo uma fumaça ali do lado do do passe.  
**André Paz:** Ah, não. Aí não é, aí é o o negócio doidificador aqui. Mas tá frio, tá chovendo, tá bem, o tempo aqui tá bem esquisito.  
**Eduardo Costa:** É o frio de Brasília. É 20º, 21º.  
**Ivan Domingos Francisco:** Acho que até mais,  
**André Paz:** Não, mas aqui aqui é zona de deserto.  
**Ivan Domingos Francisco:** viu?  
**André Paz:** Depende. Se você tá falando assim durante o dia pode ser 20º, tá? Tá fresco, tá tá tá coisa. À noite aqui a temperatura cai bastante. Gente  
**Marcelo Lucio Onofre Nogueira:** Mora onde aí,  
**Rodrigo Silva De Carvalho:** Já fiz uma prova de corrida Em Brasília,  
**Marcelo Lucio Onofre Nogueira:** pai?  
**Rodrigo Silva De Carvalho:** quase morri, cara. Extremamente seco assim. Foi, foi terrível. Tava, era verão, tava durante e começou cedo, né? Minha largada foi tipo 6:30 da manhã, mas já tava quase 30º assim, seco, seco, seco, seco.  
   
 

### 00:04:36

   
**Rodrigo Silva De Carvalho:** Terminei a corrida com o nariz  
**Marcelo Lucio Onofre Nogueira:** Ah, bom, bom. É, bom.  
**André Paz:** É aqui.  
**Marcelo Lucio Onofre Nogueira:** Em setembro aí,  
**Rodrigo Silva De Carvalho:** sangrando.  
**Marcelo Lucio Onofre Nogueira:** hein, Rodrigo. Ficou para setembro ali. Tá seco que não tem nada  
**André Paz:** Se você sofreu vida aqui no verão,  
**Marcelo Lucio Onofre Nogueira:** aí.  
**André Paz:** nunca venha para cá no meio do ano, nessa faixa aí que o Marcelo tá falando, cara.  
**Rodrigo Silva De Carvalho:** Setembro.  
**André Paz:** É porque aqui assim, esse é o período que a gente preenche as as reservas ali, os reservatórios de água e tal, as coisas para passar o ano. Se chover pouco nessa época tem que ter racionamento de água, porque quando vai chegando ali pelo meio do ano,  
**Ivan Domingos Francisco:** Угу.  
**André Paz:** para de chover, a próxima chuva cai nessa faixa aí depois de setembro para outubro ali.  
**Rodrigo Silva De Carvalho:** Nossa, doideira.  
**Ana Lucia:** Falta alguém.  
**André Paz:** Yeah.  
**Ana Lucia:** Todos. A Gabi vai atrasar, tá? Ela falou: "Comecem aí que ela tá numa agenda de consignado com a Febraban".  
**Rodrigo Silva De Carvalho:** Tem a Cíntia também.  
   
 

### 00:05:39

   
**Rodrigo Silva De Carvalho:** Ela vai participar ou não?  
**Amanda Martins Castanheira:** Acho que não. mais respondeu.  
**Eduardo Costa:** Bom,  
**Rodrigo Silva De Carvalho:** Bom, beleza.  
**Eduardo Costa:** o que o que eu ia comentar é que sobre esses programas, né, que a gente tá iniciando agora nos times novos, eu vejo que cada programa tá em uma fase diferente, assim, tem programa que tá bem no começo, tá até sobre o que tem que ser feito, que não é o caso aqui, porque a gente conseguiu colher muita coisa dos monográficos, né? Então, já tem bem claro o que é para ser feito. Tem outras iniciativas que já sabe o que tem que ser feito, já tem a visão de arquitetura, de solução, já tá eh com a estimativa, quebrando atividades, começando a fazer. Então, tô vendo que varia bastante aqui no cenário que a gente tá, como eu falei, a gente tem bem claro o que tem que fazer do ponto de vista que afeta negócio e o produto que tem que ser construído. Mas a gente passou as últimas semanas conversando bastante sobre a proposta de solução, a parte de arquitetura e tudo mais. A gente conversou internamente, a gente fez conversas também com outras áreas, como a gente tá falando de juntar ali estruturação e reestruturação. A gente conversou com o time que vai construir a estranova de auto equity, a gente conversou também com pessoal dequisition porque a gente teve várias dúvidas ali sobre essa parte da esteira ali no começo, leades e tudo mais.  
   
 

### 00:07:15

   
**Eduardo Costa:** E até ontem mesmo a gente ficou 1 hora e meia conversando, né? a gente conseguiu evoluir, eh, ter uma visão mais clara do para onde a gente quer seguir como uma proposta de solução. Eu só ia perguntar se vale a pena, antes de talvez de passar por um desenho, falar dos componentes do fluxo, não sei se vale repassar pelo a iniciativa, o desenho da experiência, alguma coisa assim. Eh, não sei o que você acha  
**Ana Lucia:** Eu acho que vale, mas para garantir que a gente tá na mesma página. De repente mudou alguma coisa aí nos últimos dias, não sei. Acho que a gente não precisa tomar a agenda toda com isso, mas talvez dividir em duas partes, né? A gente vai até umas 9:30, só repassando essa introdução, por onde vamos começar, qual que é a nossa ideia macro de cronograma. a gente sabe que vai começar por top por causa de aute essa coisa toda. E aí a segunda parte aí a gente dedica mais na parte técnica mesmo de arquitetura. Faz sentido?  
**Eduardo Costa:** Tudo bem? Ô Manda, você consegue puxar essa primeira parte, dar uma visão mais geral, até porque você conhece bastante e talvez passar pela experiência também que a gente tem ali no Figma.  
**Amanda Martins Castanheira:** Sim, não teve alteração, tá, da experiência, pelo menos até a última versão, mas eu mostro aqui o que a gente tinha planejado.  
   
 

### 00:08:37

   
**Amanda Martins Castanheira:** Eu vou até voltar pro meu gráfico, gente, mostrar. Esse foi o que a gente fez ali pro dia 2/ do que foi a apresentação pro Sérgio. A gente tem, né, a macroapas jornadas. Mas vou direto pro paraa experiência. Isso precisar a gente abre no fake. Ã, aqui tá o exemplo. Então começamos pelo invit push, comunicação após uma análise de elegibilidade, também uma visão no dash, na dashboard de banner, de widget. A visão de empréstimos também tem um um card informando que tá elegível a estruturação, reestruturação. Sem estar elegível não apareceria e não receberia comunicação. Temos planejado uma tela de onboard, então informando, a gente ainda tá com termos antigos aqui, que é o hero organise, mas a a Giovan design tá alterando para novos termos e aí a gente atualiza aqui.  
**Ana Lucia:** É isso que eu ia falar. O Sérgio e a não gostaram, né, do termo reorganize. A Eno falou:  
**Amanda Martins Castanheira:** Sim.  
**Ana Lucia:** "Ah, se eu visse um negócio, reorganize seu contrato, eu não ia fazer nada.  
**Amanda Martins Castanheira:** Sim. Só um detalhe, o Itaú usa bastante essa esse reorganização, mas a gente tá já com essa esse tidor de alterar oferta central de negociação.  
   
 

### 00:10:20

   
**Amanda Martins Castanheira:** Então apareceriam as opções também essa aquela primeira versão. Então apareceria top, apareceria uma troca de data de vencimento, algumas opções pro cliente escolher. A gente fez teste do protótipo na personais. A ideia é trazer também um retorno dessa pesquisa para ver se tá claro essas etapas de poder escolher múltiplas escolhas, porque isso viram variáveis pro cliente decidir. Então, a gente tá fazendo bastante teste. Eh, escolheu cliente escolheu as opções. Tem aqui uma escolha como organizar um resumo. Então, como ficariam as parcelas? Eh, taxa como output, prazo, valor de parcelas, enfim, um resumo depois disso e ali etapas todas obrigatórias por enquanto, tá? Retorno oferta aprovada ou não, né? que no caso tá só aprovada e aí iria paraa etapa de biometria, confirmando o a pessoa, né, que tá em acesso. Confirmação e validação de dados. Aqui a gente tá considerando que eu já tenho as informações. É mais uma confirmação, ó. Vamos validar os seus dados e entraria nas partes opcionais de BUs.  
   
 

### 00:11:42

   
**Amanda Martins Castanheira:** Então, tanto validação de chave Pix, no caso de top, e aí ideia que seja tudo modular e a gente acione as BU para escolherem as etapas também. Validação chave Pix, se for caso de top, opcional. Emissão de assinatura de contrato, contrato assinado. Parte de desembolso também é opcional. Esses também são parte de top, né? E no final uma opção not client, que é o first low, no caso, seria um criar conta pro final.  
**Ana Lucia:** Só essa parte do desembolso,  
**Amanda Martins Castanheira:** Га?  
**Ana Lucia:** eu não tinha me atentado para para essa experiência. Eh, é realista a gente aí é mais pro meu time aqui, né?  
**Amanda Martins Castanheira:** Você  
**Ana Lucia:** É realista a gente imaginar uma experiência onde a gente dá um feedback na tela de que a gente já depositou esse troco?  
**Amanda Martins Castanheira:** diz pelo momento ou pela  
**Ana Lucia:** Eh, pela parte técnica por baixo que tá acontecendo,  
**Amanda Martins Castanheira:** instantâneo?  
**Ana Lucia:** né? Depois que o cliente assina, aí tem algumas coisas para acontecer dentro de banking,  
**Amanda Martins Castanheira:** Угу.  
**Ana Lucia:** aí a gente faz a conexão com o BTG tal, não é tão imediato assim,  
**Ivan Domingos Francisco:** Após a confirmação.  
   
 

### 00:12:58

   
**Ana Lucia:** sabe? Não é assim, o cliente assinou, deu 5 segundos, o dinheiro tá na conta. Eu não sei hoje a média de tempo que leva entre assinatura de contrato e desembolso. aqui eu não sei, principalmente falando de top, se tem uma questão de realienação de garantia e tudo mais,  
**Aurelio Saraiva:** Eh, eu acho que tem que ser avaliado mesmo, tá? Porque hoje em nenhuma experiência a gente tem um fluxo pós e assinatura do contrato, tá? Hoje quando a assina o contrato encerra basicamente o processo, tá? Salva umas exceções, talvez ao fim que tem um processo diferente, tá? Mas geralmente acaba o contrato ali, tá? E aí a partir desse momento, né, ocorre os processos que internos nossos, que é se tiver baixa de gravamos, se tiver eh mudança eh baixa de de contrato no fundo ou, né, eh que tá sendo contrato anterior, aí tem o processo de fazer o pagamento retentativa, se der alguma falha, né? Então eh é assim eh pra gente ter o feedback na tela, a gente tem que pensar também na experiência e talvez como esses componentes funcionam aí, tá? De imediato, diria que hoje a gente não tá preparado,  
   
 

### 00:14:10

   
**André Paz:** Eu diria  
**Aurelio Saraiva:** tá, assim, em termos de fase nada.  
**André Paz:** que assim é factível para alguns casos, mas para uma experiência genérica de todos os fluxos, eh eh a gente precisaria pensar em vários vários desvios disso daí, assim, daria para apresentar pensando ali na esteira de de BSP, ali, a gente tem os eventos a gente tem as questões, ela corre no caminho feliz ali, alguns fluxos correm realmente bastante rápido, mas é como Aurel falou, não são todos. A gente tem, né, vários, várias pedras no caminho ali que a gente tem que dar muita sorte de não tropeçar em nenhuma delas para conseguir um fluxo uma experiência dessas. Então, pelo menos o caminho alternativo de, ó, estamos aqui processando alguma coisa assim e tal, eu acho que precisaria existir. Não daria para contar que a experiência faria seria assim para todos. Não.  
**Aurelio Saraiva:** M.  
**Marcelo Lucio Onofre Nogueira:** Eh, a gente tá pensando top também ter algo integrado com cartões.  
**Ana Lucia:** Pera.  
**Marcelo Lucio Onofre Nogueira:** Alguém que algum que porque também não teve  
**Ana Lucia:** Topup integrado com cartões. Sim. Eh, a gente imagina que cartão de crédito possa ser um meio  
**Marcelo Lucio Onofre Nogueira:** quanta  
**Ana Lucia:** de desembolso, entre aspas. Não, a gente não não é um cartão pós-pago, mas vocês entenderam.  
   
 

### 00:15:47

   
**Ana Lucia:** Eh, um meio de pagamento desse topup. poderia  
**Marcelo Lucio Onofre Nogueira:** é só para alinhar,  
**Ana Lucia:** ser.  
**Marcelo Lucio Onofre Nogueira:** para ver como é que tá também a questão da da reesturação e na rsturação, porque vai aparecer uma telinha também dizendo, olha, você tem cartão, você tem,  
**Ana Lucia:** Uhum.  
**Marcelo Lucio Onofre Nogueira:** acho que tem um também que ela aceita, comprar tal acho que deveria poderia ter encaixado aí também, né?  
**Ana Lucia:** Eu acho que faz sentido a gente deixar a algo preparado. Sim, faz sentido só para vocação, Marcelo, para cartão, né? Eh, aí depois, Amanda, vale trocar uma ideia com com o pessoal que tá em cartão, que é a Gabi e o João. O João tá designer elá aqui pra gente. Ah, não, aqui é a Giovana, né? a Giovana conversar com o João, amor, pra gente entender onde entraria que né, uma opção de cartão. M.  
**Amanda Martins Castanheira:** Tá bom. Da experiência em si. É isso. Nessa versão e aí quando tiver uma nova versão também eu compartilho, né? De alguma mais alguma dúvida de experiência? Eu vou então tinha planejado esse as macros de Então, cronograma de entrega, a gente também continuou com essa versão dando eh vamos ter alguma uma convers com o time para mostrar se faz sentido, que que o time pode começar a mexer.  
   
 

### 00:17:40

   
**Amanda Martins Castanheira:** Então, que seriam focados na arquitetura, partes fundacionais, unificação dos backends de collections, integração dos sistemas de portfólio comion engine e pring uso pode falar  
**Ana Lucia:** Eh, eu não, eu acho até que valeria a gente tirar essa unificação dos backend de collections, talvez daqui. Me parece que ficou meio depois das, eu não sei, depois aí a gente vai ver o desenho de arquitetura, né? Mas me parece que ficou um pouco desconectado.  
**Amanda Martins Castanheira:** Aí pode ser que fique lá, né, em modernização, na verdade,  
**Ana Lucia:** Não tem alguma coisa aí que não sei.  
**Amanda Martins Castanheira:** tá? Q2 a gente focaria no uso do case do top com auto equity e Q3 disponibilizário central de negociação aplicativo para auto equity e Q4 para consignado. Macro cronograma. É isto.  
**Ana Lucia:** Tá. Fala aí. Yeah.  
**Eduardo Costa:** Ô, ô, Aurélio, você sabe dizer se na iniciativa do novo Auto equity tem um cronograma macro assim de quando que teria os primeiros clientes do fluxo e talvez depois  
**Ana Lucia:** Pilolo,  
**Eduardo Costa:** quando que Topap a gente poderia colocar top nessa jornada. Amen.  
**Aurelio Saraiva:** Eh, o pessoal tá fechando ainda, tá?  
   
 

### 00:19:07

   
**Aurelio Saraiva:** Mas eh, assim, em preliminar a gente tá imaginando colocar começar a rodar pelo menos com um cliente, nem que seja manual ali de alguém nosso, tá? Eh, início de abril ali, tá? Início de abril, meados de abril por aí, tá? Significa que tá pronto para gente colocar no top já,  
**Ana Lucia:** né?  
**Aurelio Saraiva:** não sabe, teria que esperar um pouquinho mais, né? Mas eh assim, dentro desse cronograma de top aí para mim talvez faça sentido já pelo pelo momento, tá? Quem falou alguma coisa? Desculpa.  
**Ana Lucia:** Não, eu que falei, mas em abril não tem top, é fortil, né?  
**Aurelio Saraiva:** Isso é first low, isso. O foco de first low, tá? A gente não tá olhando para top. Então o topuper vai entrar aqui quando eh quando vocês falarem que a gente já pode começar a testar esse esse fluxo, tá? Então assim, eh, estaria preparado pra gente começar a fazer um top, eu diria que ali meados de abril e final de abril por aí, tá? Que a gente poderia colocar em produção alguma coisa, tá?  
   
 

### 00:20:09

   
**Aurelio Saraiva:** Se tivesse alguma coisa pronta.  
**Eduardo Costa:** É, então os tempos estão alinhados assim.  
**Aurelio Saraiva:** Sim, sim. para mim para fazer  
**Ana Lucia:** O que eu fico pensativa, eu tenho certeza que o Sérgio vai perguntar quando a gente tratar aqui o cronograma. Então, faz de conta que eu sou o Sérgio Boiablar portunhol, mas a ele vai questionar, ah, mas se a gente tá fazendo uma central de negociação no aplicativo para Autoec, por que que a gente precisa de um quarter para ter isso para conseguir nada? A gente tá fazendo coisa específica por BO, a gente não tá fazendo uma coisa genérica. Tá, tá, tá. O que que quer dizer? disponibilizar central de negociação para consignado que seja diferente de alquity, né? Certeza que ele vai questionar isso, tá?  
**Amanda Martins Castanheira:** pelo que eu lembro aqui na era mais de ter o time de consignado ali benefícios eh apto para usar essa a nossa ferramenta, a nossa jornada, tá? Então era realmente para tentar alinhar junto com o time de das beus.  
**Aurelio Saraiva:** Eh, na verdade o problema é um pouco mais complexo, tá? Do que só usar o componente. Eh, consignado.  
   
 

### 00:21:28

   
**Aurelio Saraiva:** Aí a gente tem toda a integração de vai e volta com data prévia, tá? Então, assim, por mais que a gente faça um componente agnóstico ali para autocket, né, para fazer top, outras coisas de renegociação, eh ele por si só não funciona se eu não tiver integrada com data premium. Então, eh, eu usaria essa esse argumento aí com com você, ô, ô, Sérgio, sabe? Porque são produtos diferentes,  
**Ana Lucia:** Caraco,  
**Aurelio Saraiva:** tá?  
**Ana Lucia:** Aurélio, não, brincadeira. Eh, tá. Eh, eu não sei. Me parece que falta alguma coisa ainda olhando esse cronograma. Não sei. Não sei se a gente olhando a arquitetura,  
**Amanda Martins Castanheira:** Aqui,  
**Ana Lucia:** de repente a gente tem uma visão aqui que complemente,  
**André Paz:** Eu  
**Amanda Martins Castanheira:** aqui.  
**Ana Lucia:** depois a gente revisite esse cronograma.  
**André Paz:** sinto falta nesse cronograma da menção a home. que é um produto.  
**Amanda Martins Castanheira:** M.  
**Ana Lucia:** É que a gente depende da migração de home, né? Aí, Aurélio, a migração de Rome tá para.  
**Aurelio Saraiva:** Eh, gente, home vai demorar para para entrar, tá?  
   
 

### 00:22:35

   
**Aurelio Saraiva:** Assim, mesmo que a gente entre, eh, assim, supondo que a gente comece ali no terceiro, quarto eh tri, né? Eh, provavelmente a gente deve ir para um fluxo muito mais simples. A gente não deveria colocar top nesse fluxo básico aí já de imediato esse ano, tá? Eu diria que se a gente for colocar alguma coisa topup nesse componente para home, seria para 2027, tá? Não para 2026. Essa é a minha assim a minha leitura mais  
**André Paz:** Eh,  
**Aurelio Saraiva:** otimista.  
**André Paz:** não é nem que eu acho que devia ou a questão é só porque como a gente tá falando de uma alteração da arquitetura para cobrir todos os produtos, parece um ponto que falta.  
**Aurelio Saraiva:** He.  
**André Paz:** Não tem nada no cronograma mencionando quando é que a gente vai fazer nada para home. Só nesse nesse sentido, não é? bem que eu acho que realmente a gente deveria colocar, mas parece que falta um pedaço pro argumento.  
**Ana Lucia:** Acho que a gente pode colocar 2027 top e central de negociação para home e aí um asterisco assim condicionado a evolução de modernização de homeet, alguma coisa do tipo, sabe?  
**Aurelio Saraiva:** É,  
   
 

### 00:23:44

   
**Ana Lucia:** Ora  
**Aurelio Saraiva:** a gente deve começar já a fazer ah fazer o descover técnico de como é que a gente vai desenhar a nova esteira de de autocket ali para abril, mais ou menos, né? Assim que a gente lançar o primeiro contrato no AutoC, aí a gente deve dar uma eh dividir um pouco o esforço para pra home, tá? Eh, significa que a gente vai começar a colocar a mão no código, não, mas a gente consegue já ter um cheiro de pra gente começar a planejar os componentes aqui para preparar para homex também, entender os desafio e o que que vai precisar ser adaptado, tá?  
**Eduardo Costa:** Eh, o que eu ia comentar, que acho que é bom a gente falar agora, porque quando tiver ali na parte do desenho de solução, a gente não vai entrar nesse nível de detalhe. Quando a gente fala de top, Autoequity, eh, topapequity hoje tem duas categorias, né, que é o que a gente chama de reestruturação, né, que é o de quitação lá, e tem os aditivos. Eh, hoje o primeiro aí, reestruturação queção, ele já tá automatizado no sentido de que já existe uma lista de pré-aprovados, eh, que tá num padrão antigo e tá sendo migrado agora pro padrão novo, mas existe, já existe políticas de crédito para fazer todo esse essa análise automática.  
   
 

### 00:25:02

   
**Eduardo Costa:** Então, colocar aqui dentro da experiência é mais fácil. Já o caso de aditivo, a gente não tem nada automatizado, assim, eh, tem algumas coisas, tá? Eh, então não tem a base de pré-aprovados para aditivo. Eh, quando entra na esteira, na hora de verificar a elegibilidade de aditiva ali, análise, tem uma parte que tá em sistemas antigos de auto, tem uma parte que tá eh é feita manualmente pelos consultores, o fluxo é bem manual. E essa é uma essa é uma parte que a gente tá discutindo também, fazendo o levantamento das regras, porque hoje uma um processo muito ruim que tem top Autoquet é que ele sempre vai ser aprovado no reestruturação, na quitação e uma vez que ele é aprovado, ele pode ser elegível aditivo e ele pode fazer a troca. Só que essa troca ela é toda manual, gera refluxo e tudo mais. E dentro da experiência que a gente tá pensando, não faz sentido eu aprovar ele no modelo, seguir na esteira, depois voltar ainda dependendo de uma ação manual, porque a gente quer fazer uma jornada de alto serviço. Então, toda essa parte de aditivo a gente também tem que automatizar desde lá da da pré-aprovação, elegibilidade até as análises de crédito. Eh, então a gente tá trabalhando para entender todos os pontos, eh, e colocar as regras e também a gente vai precisar conversar com o time de motores, o time de risco, porque a gente vai precisar automatizar essa parte.  
   
 

### 00:26:30

   
**Eduardo Costa:** Eu não sei se no futuro a gente pode entrar no detalhe de quando a gente começar a olhar para esses holds, considerar ter uma primeira entrega que só considere o eh estrutura reestruturação que tá sem o aditivo, aí depois coloca o aditivo. Então a gente não desceu nesse nível de detalhe assim, por enquanto tá tá aberto que em Q2 vai ser top de forma geral, mas a gente ainda não tem uma visão clara assim do do esforço que vai ter para trazer aditivo. se a gente lança junto ou separado.  
**Ana Lucia:** Foi bom você ter citado aí mais uma tarefa, Amanda, para você buscar a Gabi e o Margulhes, tá? Eh, trazendo visibilidade para vocês. A gente tá discutindo dentro da frente de cartão de crédito eh a questão da estrutura de CCBs, de contratos e etc. E a intenção, eles ainda tão fechando algumas coisas, foi contratada uma consultoria para ajudar a gente a fechar a questão do formato das CCBs, dos contratos e afins. Eh, e isso tá sendo definido ainda, tem alguns pontos em aberto, mas tudo caminha para uma frente onde a gente vai começar para todo contrato de autoequity, independente se o cliente vai pegar cartão ou não, a gente ter um formato de CCB mãe, tá? Eh, a gente foi nessa linha por conta do cartão de crédito, mas eh entendi ali nas provocações da Érica, do Margulhos, da Gabi, da Camila e etc, que a gente começar a ter essa CCB mãe, ela também facilita o fluxo de top.  
   
 

### 00:28:22

   
**Ana Lucia:** A gente em teoria também tá numa validação e etc. não precisaria fazer as realienações, atualização de documentos e etc, porque estaria previsto nessa CCB, né, guarda-chuva, essa CCB mãe dentro das cláusulas e etc, algumas coisas. E a gente simplesmente criaria CCBs filhotes em top debaixo dessa CCB guarda-chuva. Aí, Aurélio, não sei se você vai lembrar de um papo que a gente teve, que eu até falei ali que a nova esteira de autoec é importante a gente prever que já vai estar no formato das novas CCBs.  
**Aurelio Saraiva:** Eu lembro, eu lembro disso aí, né? A gente vai,  
**Ana Lucia:** É,  
**Aurelio Saraiva:** vai ter que depender do time de contract ali jurídico para garantir que tá tudo certo,  
**Ana Lucia:** sim.  
**Aurelio Saraiva:** né?  
**Ana Lucia:** É.  
**Aurelio Saraiva:** E não tenho certeza, tá?  
**Ana Lucia:** E aí,  
**Aurelio Saraiva:** Mas tá planejado isso aí, tá?  
**Ana Lucia:** é, e aí qual que vai ser o ponto? Quando o cliente entrar para fazer um top de auto equity, pode ser que o contrato original dele tenha sido no formato antigo, né, que não tem a CCD mãe e etc. E aí, no momento do top a gente vai criar essa nova estrutura, vai criar uma CCB mãe para ele, a filhote, etc.  
   
 

### 00:29:35

   
**Ana Lucia:** para ele ficar no formato novo e a partir dali os próximos topups a gente só ir pendando. E pode ser que o topup tem entrado no fluxo novo já, né, que já tem a CCB mãe e aí seja só adicionar a CCB filhote. Então eu acho que essa questão das estruturas de CCB ali vai ser importante nesse case de de autoequity Amanda. E as melhores pessoas para você conversar sobre isso vai ser a Gabi e o Margules mesmo,  
**Amanda Martins Castanheira:** Tá.  
**Ana Lucia:** aqueles que estão nessa frente junto com a Érica, conversando com essa consultoria, tá? M.  
**Amanda Martins Castanheira:** Isso para agora.  
**Ana Lucia:** para top pro Q2 já. Então seria importante a gente ir amadurecendo isso agora pra gente tá preparado no Q2. Mas a Gabi até entrou, mas aí depois você puxar ela tem algumas coisas aí, Gabi. O que eu tava falando depois é para mandar procurar você e o Margulhes sobre a estrutura de CCBS que a gente vai começar a colocar em auto equity, porque isso depois vai impactar aqui no Q2,  
**Gabriela Marques:** Beleza.  
**Ana Lucia:** na questão do top, tá?  
**Gabriela Marques:** Fechadoí eu explico para vocês.  
**Eduardo Costa:** É, a gente vai ter que tá preparado para essa nova estrutura, mas também preparado paraa antiga, né, que vai ser a maior base de clientes.  
   
 

### 00:30:52

   
**Eduardo Costa:** Eh,  
**Ana Lucia:** Eh,  
**Eduardo Costa:** não é isso?  
**Ana Lucia:** mas eu acho que o ponto é, se tudo der certo, vamos entender o tempo das coisas,  
**Amanda Martins Castanheira:** Угу.  
**Ana Lucia:** né? Se tudo der certo, quando o cliente entrar nessa nova experiência de auto equity, ao invés da gente seguir os padrões que já tinham, a gente eh vai identificar, esse cliente é um cliente no formato CCD antigo? Se sim, a gente não vai fazer o o top do jeito que a gente faz hoje. A gente vai criar a estrutura nova de contratos para ele assinar, para ele a partir dali tá dentro da estrutura nova. Então a gente vai aproveitar o movimento de top. para colocar esse cliente dentro da estrutura nova de contrato de CCBs, entendeu?  
**Eduardo Costa:** Entendi. Ah, é bom porque aí padroniza, né?  
**Amanda Martins Castanheira:** Gente,  
**Ana Lucia:** E com o tempo a gente vai quase que matando, vai ficando só aqueles clientes que pegaram first lon mesmo e não estão fazendo topup na estrutura antiga. M.  
**Amanda Martins Castanheira:** amiga todo mundo para essa nova nova versão, né? Bom, Gabi, a gente passou, passei rápido pela experiência e roadmap, um cronograma de entrega que a gente tem e alguns pontos aqui para para levantar.  
**Ana Lucia:** Vou eh eu acho que aqui então vale só aquele disclaimer, né?  
   
 

### 00:32:23

   
**Ana Lucia:** Tipo home equity 2027 condicionado à modernização lá, né? A gente não vai conseguir atuar muito enquanto eles não tombarem.  
**Amanda Martins Castanheira:** Isso. E a retirar daqui da unificação, né,  
**Ana Lucia:** Isso.  
**Amanda Martins Castanheira:** de backends. Tá bom. Acho que agora querem falar do fluxo, então arquitetura.  
**Eduardo Costa:** Sim, pode ser.  
**Amanda Martins Castanheira:** Ah.  
**Eduardo Costa:** Vou compartilhar aqui a tela. Bom, a gente tava, como eu falei, a gente fez várias discussões e conversas e até então a gente tava muito em cima de desenhos aqui no Miro, né? Mas aí seguindo a ideia de que o Miro é uma boa ferramenta para Breorm, mas para depois pelo menos ter documentado, a gente jogou aqui uma uma um resumo do que a gente tem discutido, o que a gente quer trazer como proposta, né, dentro dessa página do Conference aqui no começo. É basicamente um resumo ali do que tem de estratégia sobre o programa, sabe? O que é a visão geral, os problemas que existem hoje, basicamente o que tá ali no monográfico, etc. Então é só para se alguém cair direto aqui na página tem algum contexto. E aqui também os objetivos principais dessa iniciativa, né?  
   
 

### 00:33:43

   
**Eduardo Costa:** E sendo bem sincero, o que mais gerou trabalho pra gente nas discussões é essa parte da arquitetura unificada, né, que é justamente juntar eh uma visão dos componentes nas nos fluxos de estruturação e reestruturação. Aí assim, no começo a gente tava falando muito sobre o desenho de solução, olhando pra estruturação de top e reestruturação, ou seja, a gente não tava olhando muito pro cenário de first law, né, ou um novo contrato ali de uma nova garantia. Aí eu vou passar por esse desenho aqui, mas em seguida eu já mostro o de o restante de estruturação que vai ser o de first low. Eh, só para ficar claro que a gente tá convergindo assim pro mesmo lugar. Esse mesmo desenho aqui tá no miro. Aí se a gente precisar fazer algum ajuste ou entrar no detalhe, dá para ir por lá também. Então assim, aqui do lado esquerdo a gente tem a parte de captação, né, que basicamente a gente entende que vai ter várias origens. A gente desenhou ali no eh no fluxo uma experiência muito focada no app, né? Mas nada impede de a gente ter algo no web, até mesmo para as vezes ser um primeiro contato ali de alguma campanha, se não for no app, não sei, ou mesmo no WhatsApp para construir algum fluxo no futuro. E também a gente deixou ali mapeado os fluxos de consultor, tanto de alguma ferramenta interna de becovs, portal de operação, até a parte do recupera ali.  
   
 

### 00:35:10

   
**Eduardo Costa:** Na parte do recupera, a gente já tá considerando um componente que vai ser feito lá pelo time de modernização de collections, que basicamente a gente vai ter uma abstração para as ferramentas de CRM de cobrança. Então, eh, para que o recupera não conheça vários componentes aqui internos, então já vai ter essa abstração. E a gente colocou ali uma figura de um BFF, que basicamente é um sistema ali que ele faz essa conversão entre essas ferramentas de frontend, de tela para os sistemas de internos de de back end. Quando a gente fala dequisition, aqui gerou bastante dúvida, tá? Porque hoje no no fluxo atual da de primeira originação, eh, o dado em aquisição ele é obrigatório, tá, para depois seguir para paraa esteira, mas a gente entendeu que ele não deveria ser obrigatório mesmo no cenário de primeira originação. Então, tem muitas dúvidas sobre o futuro de acquisition, mas a gente entende que tem valor a gente registrar dados em acquisition, principalmente em relação a dados de campanha de marketing. Então, imagine que eu tenho uma campanha para eh oferecer um uso de reestruturação, mudança de contrato, isso pode partir e a gente quer ter isso registrado. Hoje faz isso bem, que ele armazena ali uma estrutura de um lead, ele tem já toda uma forma de armazenar dados de marketing, de campanhas, de source e e o time lá de Martec e de CRM conseguir avaliar isso.  
   
 

### 00:36:40

   
**Eduardo Costa:** Então, a gente deixou aqui nessa etapa, mas de uma forma opcional, tá? Talvez a gente ainda vai eh entrar nos detalhes de quando isso vai ser usado, porque a gente entende que nesse cenário de top e reestruturação é um cliente que já tá dentro de casa. Não faz sentido eh eu criar um lead como se fosse uma alguém novo que tá chegando na Creditas, né? Mas tem esse ponto aí da parte de campanha de marketing. Então imagine que quando chega aqui nesse BFF ele pode salvar dados em que existe, mas não é obrigatório. O fluxo principal ele passa para esse componente aqui. Esse componente lopro proposal, inclusive ele é o nome que surgiu ontem e a gente nem fechou defini o martelo, tá? podem bater o martelo. Inicialmente a gente tava pensando em um componente que ele usava muito no nome ah, componente de estruturação, componente de reestruturação. Só que como a gente entendeu que a ideia que esse componente para essa etapa de crédito e oferta, ele vai contemplar todos os fluxos, first low, eh, ou seja, estruturação firstilow, estruração, top, estruturação, eu não preciso no nome dele falar que ele é estruturação e estruturação, porque ele já vai atender todos os cenários. Aí a ideia é pensar em o nome da etapa que ele vai atuar, tá?  
   
 

### 00:37:59

   
**Eduardo Costa:** E a ideia é que ele atue nessa etapa aqui de crédito e oferta, que basicamente é o momento que a gente já eh já chegou a intenção do cliente, a gente já tem os dados dele, a gente precisa basicamente eh seguir ali para análise de crédito para contemplar alguns dados, fazer um cálculo de plano de parcelas de oferta. E a gente tá pensando, esse nome foi pensado de proposa, no sentido de que durante esse processo e é feita uma simulação e é entregue uma proposta pro cliente. Essa proposta ela contempla o valor que ele vai ter obter, tem as condições ali de juros, etc, etc. ele pode aprovar ou não. Se ele não quiser e mudar alguma coisa, eh, ele vai ficar nesse fluxo, né, alterando as condições, fazendo nova simulação. Mas a ideia era pensar que o objetivo desse componente é gerar uma proposta, porque uma vez que a proposta foi gerada e aceita, aí é onde a gente entra pra parte da BU, que aí a parte de validação de dados e tudo mais. Eh, a ideia é a gente já usar a nova estrutura de arquitetura que vai ser usada na esteira nova de autoequity, que é a gente vai ter um orquestrador padronizado, que a gente vai usar inclusive uma ferramenta de mercado, que é essa tem pro IO, e que isso vai est muito integrado à application.  
   
 

### 00:39:18

   
**Eduardo Costa:** A low application é o componente que representa solicitação de empréstimo. E aqui a gente considera que qualquer fluxo de reestruturação, topup e reestruturação, a gente sempre vai criar uma low application para fazer esse esse gerenciamento aí do dos dados, tá? E aí o fluxo é basicamente quando chegar nesse componente aqui de proposta de lowa, a gente cria uma nova solicitação de empréstimo e aí as regras para definir o que tem que fazer, quais são as tarefas, vai tá dentro desse orquestrador em subfluxos ali específico. E aí a ideia é que low application ele vai gerar tarefas. Então, por exemplo, ele fala assim: "Eu preciso que alguém faça essa tarefa". Tá? Aí esse componente que o objetivo dele é gerar essa proposta pro cliente, ele vai reagir a essas tarefas e ele quem vai de fato executar elas. Então eh aqui a gente colocou um cenário aqui alível de talvez ele vai precisar se integrar ali num num contexto de negociação. Acho que a gente precisa evoluir isso aqui ainda. Mas basicamente é ele quem vai executar as políticas no crio a partir da decisione. Ele que vai se integrar ali ao componente de offer para fazer o cálculo do plano de parcela. E dessa forma que vai ser gerado essa simulação e no fim gerado essa proposta aí pro cliente aceitar ou não.  
   
 

### 00:40:33

   
**Eduardo Costa:** Uma vez que ele termina de executar essas tarefas, não é esse componente que fala eh eu preciso mandar para as beativo, ou seja, ele só tá executando tarefas que tá definido na Low Application. Uma vez que terminou a proposta, foi aceite e tudo mais, a gente vai seguir no fluxo do orquestrador, que ele vai gerar novas tarefas. E aí a diferença é que essas novas tarefas elas vão ser executadas nas experiências da BU. Então a ideia é que lá do lado da BU, né, novo modelo, a gente vai ter um componente central para cada um dos produtos. E aí esses componentes que vão fazer a gestão daquela jornada, né, após o o a oferta ali, que é aqui a gente colocou alto nível, biometria, documento, vistoria, análise da garantia, dados adicionais, a quantidade desses passos vão mudar, né, dependendo da experiência do produto. Mas uma vez que tudo isso é feito, aí depois segue a mesma estrutura. A gente vai ser gerado novas tarefas e aí a gente entra no fluxo final ali do contrato, que a ideia é padronizar e ter uma política de contrato que vai no crib, etc. para no fim chegar até banking e posteriormente funging. Então, eh esse seria o desenho para esse caso de uso aí de top e reestruturação. É, aí depois tem outro desenho que aborda o cenário de primeira originação, só pra gente ver as diferenças e as e o quanto que tá parecido.  
   
 

### 00:42:01

   
**Eduardo Costa:** M.  
**Ana Lucia:** Ah, ficou bem legal essa forma que vocês criaram de visualização, mil vezes melhor do que o desenho que eu tinha feito. Eh, duas dúvidas aqui. Eh, tem um ponto que a gente sempre fala sobre hoje a dependência de billing dentro desse desse mundo aqui para trazer o valor do contrato, o valor da dívida ali a valor presente, etc. Nessa visualização, LAN tá abstraindo isso. A gente vai em Lan, Luan bate em Bing trás ou de fato falta uma perninha com biling? Não sei se vocês chegaram a discutir nessa nesse ponto.  
**Eduardo Costa:** El diz aqui na hora de calcular o plano de parcela,  
**Ana Lucia:** É porque quando a gente falou ali do, não sei se Marcelo vai lembrar dessas conversas das calculadoras, né? Hoje tem calculador em billing, tem calculador em pricing. Nosso objetivo é que plano de parcela saia de pricing, que na verdade é offers, né? Em algum momento vai virar offers. Eh,  
**Eduardo Costa:** Eu  
**Ana Lucia:** só que tem algumas coisas como o valor da dívida, que obviamente pring pricing é como se fosse uma calculadora. No foron, isso é um valor imputado pela BU. Quando a gente fala aqui de reestruturação, é um valor que a gente tem que recuperar, né, que é o valor da dívida no, né, recuperar a dívida no valor presente, trazer.  
   
 

### 00:43:28

   
**Ana Lucia:** E aí isso vai entrar em pricing pra gente fazer esse cálculo do plano de parcelas. Aí eu só fiquei na dúvida se a gente vai bater em Loan, Lan vai em Billying ou se é uma discussão que a gente ainda precisa aprofundar mesmo.  
**Eduardo Costa:** não sei a resposta, não sei se o Marcelo ou o Passo tem, mas de qualquer forma vai ter um componente que vai gerenciar esse fluxo, né? Aí eu não sei se ele poderia coletar esses dados e passar para offers barrapricing ou ficaria já dentro desse componente,  
**André Paz:** A ideia era que Luan Proposal fizesse essa consulta. não tá contemplado no desenho porque ali o LOAN tá sendo acessado pelo cria, a gente tá falando mais ali na parte de políticas, né? Então o consumo do saldo devedor para ser imputado para offers, ele estaria no Luan Proposal. Seria uma  
**Ana Lucia:** Teria mais uma caixinha ali.  
**Eduardo Costa:** É como se é  
**André Paz:** casinha  
**Ana Lucia:** Loan propôs ou batendo em Loan para pegar os dados do  
**Eduardo Costa:** como se fosse isso aqui, né?  
**Ana Lucia:** contrato.  
**Eduardo Costa:** que ele pega aqui antes de fazer o  
**André Paz:** isso. Iso.  
**Ana Lucia:** Bom,  
**Eduardo Costa:** cal.  
**Ana Lucia:** é, e a outra dúvida que eu fiquei é realmente o papel de Negociation Platform, mas é que nem você falou, acho que vocês ainda vão aprofundar, né?  
   
 

### 00:44:46

   
**Ana Lucia:** Fiquei meio na dúvida que que ele vai fazer no rolê.  
**Eduardo Costa:** Sendo bem sincero, eu mantive porque eu vi que ele tava presente em vários desenhos, mas eu não consegui detalhar. Eu não sei se às vezes só vai precisar desse dado para executar uma política e aí na verdade ele vai est aqui, sabe? Não sei. Ele só vai prover dados dentro da política ou se é um fluxo por fora. Eu eu não sei dizer.  
**Ana Lucia:** É, a gente vai precisar entender porque é porque a gente vai precisar entender. Eu acho que a gente  
**Marcelo Lucio Onofre Nogueira:** Mas eu acho que faz certeza,  
**Ana Lucia:** ainda  
**Marcelo Lucio Onofre Nogueira:** eh porque hoje hoje inclusive em Price a gente tá construindo integração com Low e Bill. Se tivesse componente na frente, a gente não precisaria ter ter feito essa  
**Ana Lucia:** mas é que são coisas diferentes na minha visão. Negociation platform tem mais a ver com cobrança, né? Fluxo de cobrança. Cobrança. Aí, por mais que a gente fale, tem horas que a gente fala: "Ah, a gente vai tratar de implente também lá". Eu acho que essas coisas ainda tão tão meio confusas, sabe? Eu ainda não tô vendo na prática, nas discussões que a gente tá tendo, a gente tratar a de implantes dentro do Negociation Platform.  
   
 

### 00:46:00

   
**Ana Lucia:** Para mim, ele ainda tá bastante com cara de collections, que é cobrança de de cliente na implant mesmo. E não acho que seja um problema. Acho que é só um ponto que que eu acho que a gente vai precisar entender. Na minha cabeça, eu não sei se faz sentido bater em Negociation Platform, sabe? Na minha cabeça é como se Negociation Platforma fosse um consumidor disso aqui.  
**Eduardo Costa:** Угуm.  
**Ana Lucia:** Tipo, para numa ação de cobrança, eu preciso saber quais são as opções de reestrutura, de renegociação que eu posso ofertar. E aí é o consumo dessa, dessa estrutura. Me parece mais que, entendeu? Que Negociation Platform consome isso aqui do que isso aqui consome lá.  
**Marcelo Lucio Onofre Nogueira:** É porque são dois são são duas são duas formas de oferta, né? É, na verdade oferta não, de de consulta aí, né? Na em first low e no pós originação, né? Quando você tá falando da originação e pós originação.  
**Ana Lucia:** Não,  
**Marcelo Lucio Onofre Nogueira:** Na originação,  
**Ana Lucia:** mas exatamente na pós originação que eu tô falando.  
**Marcelo Lucio Onofre Nogueira:** é porque eu acho que aqui a gente tá falando ainda da originação, né? ou não.  
   
 

### 00:47:15

   
**Eduardo Costa:** Sim, na hora de o novo contrato aqui, né? Pode ser top, reestruturação, mas  
**Marcelo Lucio Onofre Nogueira:** É, é porque eh acho que pode ser dois momentos diferentes, né? Por mais que que a gente vai consultar alguns componentes de plataforma, mas são pode ser fluxos totalmente diferentes, né?  
**Ana Lucia:** É, não sei.  
**Marcelo Lucio Onofre Nogueira:** Ah.  
**Ana Lucia:** Eu acho que vale depois eles refletirem.  
**Aurelio Saraiva:** Да.  
**Ana Lucia:** Na minha cabeça, ontem a gente teve essa mesma agenda ali com o time de collections. Eu acho que Negociation Platform vai ser consumidor disso aqui. E talvez o que Negociation Platform traga para cá, e aí eu acho que cabe melhor ali no crio. Então eu não sei nem se diretamente no crio ou para modelos e etc. É compartilhar dados de negociação para que a gente tome decisões melhores do tipo: esse cliente já ficou inadimplente não sei quantas vezes, já fez x tipos de renegociação nos últimos x dias. Isso a gente consegue extrair de negotiation platformar que tipo de proposta a gente vai dar pro cliente. Isso eu acho que faz sentido. Agora ali em cima eu tenho dúvida, mas tá bom. Depois vocês aprofundam, tá? é que realmente eu tendo a achar que vai ser uma dependência inversa do que tá no desenho.  
   
 

### 00:48:44

   
**Eduardo Costa:** Tá bom? Então, aqui é onde a gente tava mais discutindo e aí conforme as discussões foram iniciando, né? Eh, a Amanda até trouxe pra gente, pessoal, mas a ideia é que todas estruturações, mas reestruturações seguissem o mesmo caminho, né? Por quê? Quando a gente tava desenhando aqui uma um fluxo de fertil, quando é um contrato com a nova garantia, deixa eu passar por outro cenário aqui. A gente tava no começo pensando em algo assim. Vocês vocês conseguem ver que o desenho é bem parecido, ou seja, do lado esquerdo eu tenho cenário de captação. Aqui muda porque tem cenários de parcerias, tal, mas enfim, tem vários cenários que vai chegar aqui um componente que traduz front change de backend, mesma coisa de acquisition. Eh, aí a primeira ideia era que esse componente ele low a proposal, ele entraria só para padronizar a criação da L application, mas no primeiro momento a gente tava com a ideia de que os componentes da BU que seriam responsáveis por fazer o crédito e oferta. Então o mesmo componente que hoje faz aqui de eh formalização paraa frente, digamos assim, seria ele que faria a parte de analisar crédito e calcular o plano de parcelas. E aí o que a Amanda trouxe essa provocação é a gente não conseguiria ter eh uma padronização, né?  
   
 

### 00:50:10

   
**Eduardo Costa:** Porque aqui, por mais que o desenho tá parecido, né, a gente tem uma forma diferente. Eh, aí, apesar de ter alguns desafios, uma ideia que a gente pode seguir é essa que é muito parecida com o cenário lá de eh estruturação topap e estruturação. As fontes de entrada mudam, que é captação, aquisi continua sendo algo opcional que precisa ser estudado ao longo do tempo, só que é o mesmo componente de L propos que vai ser responsável no cenário de crédito oferta. Isso a gente tá falando paraa força de longo, tá? Então vai mudar o fluxo, as políticas podem ser diferentes, a na hora de calcular o plano de parcela também pode ter alguma diferença, mas a ideia é que dentro do mesmo componente ele tivesse ali os fluxos eh separados, né? ele conseguisse fazer eh, e de alguma forma a gente forçar a ter essa padronização, né? Eh, isso pode funcionar muito bem se a gente conseguir padronizar esse fluxo de crédito oferta, né, dentro das BUUS. Eh, e uma vez que isso é feito, eh, uma vez que termina aqui a oferta, que tex de proposta, etc., na parte da direita não muda nada, né? É literalmente igual que a BU ela vai ter que assumir ali a jornada, né? fazer as etapas de verificação, contrato, então nada disso muda, né?  
   
 

### 00:51:33

   
**Eduardo Costa:** Então, inicialmente, no documento, a gente colocou até duas opções, né? Que seria o cenário centralizado, que é o mesmo componente que faz o crédito de oferta e o cenário dois, que seria para dar uma flexibilidade maior para as BUUS, que é o componente da BU que faz crédito e oferta, né? Aí depois tem até uma tabela aqui comparando os dois cenários e tudo mais, né? Eh, mas enfim, eh, eu tava até falando com Aurélio ontem no fim da tarde e me parece que a opção de a gente de a outra opção, né, que a gente padronizar, né, e ter todo o fluxo de crédito oferta para todas as jornadas de estruturação e resturação é o melhor caminho. a gente fica preocupado de talvez conforme se evoluir apareçam necessidades muito específicas das BUUS, mas ao mesmo tempo pode servir de uma provocação, né? Porque a gente sabe que hoje a gente tem um problema porque as jornadas da das B são muito diferentes. É como se a gente tivesse mini empresa, sabe? Cada um tá indo por um caminho. Então, talvez a gente começar centralizando aqui e trazendo um pouco mais de restrição e padronização pode ser uma coisa boa no começo. Eh, e aí conversando também com Aurélio, se se fizer sentido, a ideia é que o novo auto equity, ele vai ser feito usando essa visão, ou seja, esse mesmo componente que vai ser usado nesse time para fazer top e reestruturação para crédito e oferta é o mesmo componente que no first low seria usado para calcular crédito e oferta na nova esteira também.  
   
 

### 00:53:15

   
**Ana Lucia:** Eu gosto e eu acho que isso vai de encontro numa discussão que a gente tá tendo de cartão de crédito. Eu não lembro quem tava de vocês comigo se a gente falou até de padronizar a tela ali, né? O componente que mostra a oferta. a gente tem nesse componente eh até de microfrontend encapsulado, a gente abstrai essas chamadas a decision in pricing. A B nem tem que mais conhecer decision in pricing no final do dia. Conhece o componente, chama, recebe uma simulação, vai precisar talvez conhecer a decisão aí de em alguma etapa específica e tal, mas pra exibição da oferta não. E aí no fortil isso fica bem claro para mim. parece fazer bastante sentido. A dúvida que eu fiquei é quando a gente olha para aquele desenho que a Amanda mostrou que tem aquela central de renegociação que vai mudar de nome, eh, vai ser a atribuição de L proposal ou é um outro componente que a gente vai criar para ser a central? M.  
**Eduardo Costa:** Você diz ali na jornada, né?  
**Ana Lucia:** Isso.  
**Eduardo Costa:** Ver se consigo abrir o fix  
**Amanda Martins Castanheira:** ali na tela, a tela onde aparece as variáveis, né? Onde está oferta  
**Eduardo Costa:** aqui.  
**Amanda Martins Castanheira:** mesmo?  
**Eduardo Costa:** Essas telas,  
**Aurelio Saraiva:** Tá?  
   
 

### 00:54:40

   
**Aurelio Saraiva:** Eh,  
**Eduardo Costa:** né?  
**Aurelio Saraiva:** essas telas aí, tá? Eh, assim, são componentes à parte do long proposalo, tá? Eh, porque são componentes de frontend ou vão ser agentes de a, coisa do gênero, tá? Eh, mas eles vão usar o long proposal como para tomar qualquer decisão de exibição de dados e fluxo de alternativas aí, tá? A ideia seria essa, tá? Então, tem esses componentes, né? Mas ele tá usando l propósito por baixo, tá? Para qualquer tomada de decisão e orquestação para bu é abstraído, né? Ou seja, é um componente e ele vai chamar tudo que tem que chamar por baixo.  
**André Paz:** Eh,  
**Ana Lucia:** A nem conhece, na verdade,  
**André Paz:** eu acho que a pergunta da Lu,  
**Ana Lucia:** né?  
**Aurelio Saraiva:** Nem conhece.  
**André Paz:** então é que eu acho que a pergunta da Lu era a mesma que eu tava pretendendo fazer, porque é o seguinte, aqui a gente tem toda uma esteira de reestruturação, a gente tá desenhando partindo da premissa, o reorganize mesmo que foi a discussão ali, a gente tá partindo da premissa que o cliente tá modificando um contrato já existente.  
   
 

### 00:55:41

   
**André Paz:** o fluxo de first lan eh essa experiência é incompatível, o cliente não tem contrato para ele reorganizar, ele não tem nada. Quem ficou com essas telas, eh, a tela de cada produto, como é que como é que vai funcionar? Aonde tá essa experiência de first low nesse desenho aí? De quem é a responsabilidade? Acho que essa era a pergunta, né, Nalu,  
**Ana Lucia:** É inverso.  
**André Paz:** porque era a mesma pergunta que eu queria fazer.  
**Aurelio Saraiva:** Так.  
**Ana Lucia:** A minha pergunta é o inverso. Para mim faz muito sentido L proposal,  
**Aurelio Saraiva:** เฮ  
**Ana Lucia:** não sei se é a ideia de vocês, cuidar da tela de oferta das Bills ali do first low, tá? Que é um ponto que a gente até tinha pensado em colocar em pricem barra offers, né? Mas acho que nesse escopo caberia melhor ali. Eh, aí minha dúvida na verdade é o inverso é tipo assim, é na a central de renegociação entra onde? No desenho.  
**Eduardo Costa:** Eu acho.  
**Ana Lucia:** Então, pelo que você tá falando, Aurélio,  
**Eduardo Costa:** Что?  
**Ana Lucia:** é uma camada de captação.  
**Aurelio Saraiva:** Uhum.  
**Ana Lucia:** Vai entrar ali nessa estrutura de captação e vai integrar com a propos.  
**Aurelio Saraiva:** Eh, sim, sim.  
   
 

### 00:56:48

   
**Aurelio Saraiva:** Tem que ter essa estrutura de ali integrar com a propósito, tá? Eh, só pro fluxo de telas ali, tá? Não necessariamente a gente precisa exatamente do mesmo componente altamente dinâmico aí, tá? a gente pode ter, né, fluxo de telas aí, né, específico para renegociação, pra central de eh central de negociação e um específico para para first low, tá? Mas o ponto central é que ele tá batendo na mesma central de regra, né, e muito provavelmente ele vai ficar responsável pelo mesmo time, tá? Ou seja, a gente vai ter um único time, né, na Creditas, que é responsável em eh ofertar qualquer tipo de proposta de crédito em qualquer produto. Aí a responsabilidade dele gerenciar essa essas opções aí, né, e particularidade de cada eh de cada produto, tá? Mas o ponto é que a gente estaria centralizando isso com ponto único, né?  
**André Paz:** provocado.  
**Eduardo Costa:** é que no desenho a gente não entrou nesse nível de detalhe dos componentes visuais, né? Mas, por exemplo, essa central de renegociação, eu acho que essa parte aqui, tá? App Web, ele vai ter o seu BFF e aí quando ele precisar exibir os dados aqui do quais opções ele tem para pro cliente escolher, eh quais são as opções da simulação, eh aqui seria as condições finais para ele continuar.  
   
 

### 00:58:05

   
**André Paz:** M.  
**Eduardo Costa:** Aí eu entendo que é como se esse componente da web, que é desse time de desse programa, ele vai ter lá uma abstração e ele vai tá constando isso em l proposal. Assim, não significa que todos os dados que aparecem aqui necessariamente tem que vir de lá, né? por exemplo, sei lá, eh, às vezes o o mesmo componente web, ele, esse BFF, ele consulta dados em outro lugar, mas pelo menos essa parte aqui do da do que ele pode fazer de personalizar a simulação e no final quais são as condições ele aprovar, eu entendo que é a no proposal, é o componente web chegando até lá. Aí o que vai mudar aqui no first low é outro componente web, talvez é outro BFF, só que ele vai usar o mesmo backend que é o long proposal. Pensei isso agora,  
**Ana Lucia:** Então  
**Eduardo Costa:** talvez até para ter outros desenhos mais nessa visão de experiência, né? Como que ficaria? Mas que que vocês acharam dessas duas propostas?  
**Ana Lucia:** Eu  
**Eduardo Costa:** Porque a gente tava na dúvida, né, de forçar essa centralização ou de fato dar autonomia para as busem crédito e oferta.  
**Ana Lucia:** forçaria já. Mude Aurélio aí.  
**Aurelio Saraiva:** É, eu eh eu também, tá, eu já forçaria também essa esse novo modelo, tá?  
   
 

### 00:59:36

   
**Aurelio Saraiva:** Apesar de que eh conversando com com Edu, né? Eh, eu acho que eu já também expliquei algum momento, na minha visão, o fluxo de de gerar ofertas de reestruturação, né, e oferta do Ftilon, ele ainda é tem várias particularidades de diferência que é muito difícil talvez criar um fluxo único ali, pelo menos nesse momento, tá? Eh, porém, né, eh, mesmo que tenha dentro daquele daquele serviço long proposal, né, eh, fluxo diferente ou alternativa diferente de caminhos para first law reuração, ainda assim é melhor do que eu estar espalhado na crítico. Então, é melhor que eu tenha duas soluções relativamente, talvez diferente num ponto único de aplicação sobre a sobre um time como responsável do que tá espelhado. Por quê? Porque isso me permite analisar o que que tem em comum e fazer a otimização, né? Talvez é uma vez que a gente coloque os dois lado a lado, né? Na mesma aplicação, a gente começa a fazer a otimização de eh para seguir o mesmo fluxo,  
**André Paz:** Eu  
**Aurelio Saraiva:** né? Hoje é muito difícil a gente entender essa essa separação porque tá espalhado, tá? Então eu acho que seria um caminho interessante aí a gente centralizar isso, né?  
   
 

### 01:00:49

   
**Aurelio Saraiva:** e eh vai permitir com que a gente consiga evoluir e realmente ter um time de oferta na Credit, né?  
**André Paz:** entendi a argumentação, mas era uma dos pontos que a gente estava discutindo ontem ali antes do do Edu conversar contigo, Aurélio. Eh, tem o outro lado da moeda, né? O que vai provavelmente acontecer se a gente entrar num fluxo de ter múltiplas alternativas ali? É a gente fazer o componente de lan proposals quase que ter que desenvolver o PFD de cada produto. E aí a gente não vai ter uma plataforma realmente agnóstica, a gente vai ter uma plataforma multiproduto, desenhada como ponto de entrada ali da esteira. E isso daí pode virar um ponto de conflito ali entre os múltiplos produtos, né?  
**Aurelio Saraiva:** Eh, e ainda ainda assim eu vejo vantagem, tá? O passe assim, mesmo que a gente tenha fluxo diferente, tá, de multiproduto, tá? E é melhor que a gente tenha esse processo centralizado, porque assim, a gente ainda tem um nível de de eh o nível básico de reaproveitamento e fluxos são similares. Talvez a gente não saiba todos, mas ainda assim é melhor centralizar, né? Porque aí assim aí um único time olhando para isso aí, né?  
   
 

### 01:02:02

   
**Aurelio Saraiva:** Consegue trabalhar em desenhar uma arquitetura de unificação, né? Talvez num primeiro momento a gente não consiga fazer isso, tá? E tá tudo bem.  
**André Paz:** M.  
**Aurelio Saraiva:** Eu acho que nesse momento não é forçar para fazer que o fluxo de first low, reesturação seja exatamente o mesmo em termos de execução das coisas, mas é garantir que eles estão num num único ponto, né? Eh, talvez com a mesma assinatura de contrato de entrada, de saída e padronização de orquestração. E aí depois a gente evolui para ver o que que o que que a gente pode fazer de de alternativa, tá? Mas assim, concordo com você, tá? Vai gerar isso aí, tá? Na minha primeiro primeiro momento vai ser um produto multiproduto,  
**André Paz:** É porque eu só queria ressaltar o,  
**Ana Lucia:** Yeah.  
**Aurelio Saraiva:** não  
**André Paz:** então, é porque eu só queria ressaltar o tradeoff,  
**Aurelio Saraiva:** plataforma.  
**André Paz:** porque a gente tá falando de uma centralização do do fluxo multiproduto.  
**Ana Lucia:** Eu  
**André Paz:** Eh, vai ter um time responsável por esse sistema e ele pode virar um ponto de gargalo, por exemplo, da otimização de funil das bius se elas de fato demandarem esse nível de  
   
 

### 01:02:50

   
**Aurelio Saraiva:** Угуm.  
**André Paz:** particularidade. Eh, só queria deixar na mesa o que eu vejo esse risco, tá?  
**Ana Lucia:** não sei, eu não sei se eu tô otimista demais, porém eu acho que dá para fazer uma plataforma aqui. Eu eu não acho que a gente precise cair num cenário multiproduto. Eu acho que uma coisa é um um componente de long proposal que entende um cenário de estruturação e de reestruturação e aplica alguma regra, alguma coisa diferente pelo cenário. Agora, por produto, eu acho que tem mais uma questão de parametrização do tipo, eh, loan proposal vai exibir uma oferta de first low de auto equity. em algum lugar tem que estar configurado quais são as políticas que vão ser executadas, porque as políticas de auto equity são diferentes das políticas de home equity, mas isso é uma questão de parametrização. A funcionalidade no final em longa proposal é calcular a oferta independente de produto. Então eu não sei, na minha cabeça, eu ainda forçaria sim eh um desenho onde Loan propôs ou seja uma plataforma. Me parece viável. Tá.  
**Aurelio Saraiva:** É, essa essa é a ideia, tá, Nalor? É assim, essa é a ideia, tá? O ponto é que o que eu comentei é assim, eh, em último caso, se a gente vê que a gente não tá chegando num acordo entre o, eh, negociação entre entre fluxo em si e ou parametrização, tá?  
   
 

### 01:04:26

   
**Aurelio Saraiva:** Eh, ainda aí a gente ainda assim a gente vai seguir colom para propuser, né? E é centralizado e depois a gente vai analisar, tá? Por quê? Porque a gente precisa eh avançar, né, com fluxo de de autoec nova esteira. E eu não posso ficar ali, por exemplo, às vezes uma um mês, né, discutindo como é que a gente vai unificar esses dois fluxos, tá? Eh, só que eu também não quero criar solução separada, então a gente vai criar solução centralizada, né, pra gente avançar. É esse é esse só o ponto, tá? Eu concordo com você, eu acho que dá para fazer, mas talvez é eh a gente não tenha tempo hábil o suficiente para desenhar uma solução, né, que realmente seja parametrizada, tá?  
**Ana Lucia:** É, mas não vamos partir dessa premissa.  
**Aurelio Saraiva:** que para viabilizar as soluções.  
**Ana Lucia:** Vamos partir da premissa que dá. Aí se não der a gente vê,  
**Aurelio Saraiva:** Se não der, a gente não vê é que a primeira solução a gente tentar vai analisar.  
**Ana Lucia:** tá? É,  
**Aurelio Saraiva:** M.  
**Ana Lucia:** acho que vamos tentar fazer o certo e depois a gente vê se não der, tá bom?  
   
 

### 01:05:14

   
**Ana Lucia:** Mas gente, eu preciso ir para outra. Parabéns pelo trabalho de vocês aí. Ficou bem legal. Acho que só fica esses esse ponto de atenção do negotiation, acho que pra gente aprofundar um pouquinho. Eh, deixar não deixa nada, talvez só um postit ali na parte da experiência pra gente colocar que central de negociação tá por ali pra gente misturar também a questão de fluxo com desenho da arquitetura, né? deixar separado. Eh, e aí, Amanda, a gente combinar com a Gabi ou retorno com o Sérgio. Eu acho que a gente tá no no ponto aqui. Eu acho que para votar com o Sérgio, só falta uma coisa. Qual que é a nossa data de start desse plano aqui? Tá.  
**Eduardo Costa:** Eu pensei, acho que a gente pode gerar algumas visões, eh, mostrando a experiência e como se conecta ao aos componentes, sabe? Meio que complementar. E aí depois a gente conversa de porque talvez esses diagramas são muito muito detalhados. Aí quando for ter essa conversa, talvez a gente pode ter algo mais resumido.  
**Ana Lucia:** Sim, mas acho que assim, o ponto é,  
**Amanda Martins Castanheira:** Sim.  
**Ana Lucia:** acho que vocês têm agora a base para pensar no material executivo pra gente levar, entendeu?  
**Amanda Martins Castanheira:** fazer,  
   
 

### 01:06:31

   
**Ana Lucia:** A base tá aí,  
**Amanda Martins Castanheira:** vamos fazer essa versão.  
**Ana Lucia:** tá bom?  
**Marcelo Lucio Onofre Nogueira:** rapidinho, vocês chegarão, eu não sei se nesses fluxos também e cabe ou não, mas você chegaram a discutir sobre o crossell nesse nessa centralização, se é mais uma parametrização também ali no no low composo ou que a gente tá falando muito first low ou resturação e se croceria também caberia ali também se se o cliente tá com com a com a com a vontade de renegociar o mal contrato, mas ele quer mudar garantia.  
**Eduardo Costa:** é que Crossell tem o cenário que ele simplesmente vai ser uma nova, um novo contrato porque uma nova garantia, então é como se fosse um first low, né? Eh, a gente tem cenário de reestruturação que seria corcel porque ele teria que quitar um contrato para gerar um novo. Eh, eu consigo pensar nesse que que vai é como se fosse o first low, né? que a garantia nova, mas teria algum além  
**Marcelo Lucio Onofre Nogueira:** É, ele termina parecendo,  
**Eduardo Costa:** desse?  
**Marcelo Lucio Onofre Nogueira:** termina sendo ficando similar a um first low, mas e ele já tem tem uma, ele já tem uma garantia do de um carro e agora quer passar para um para uma para um uma casa.  
**André Paz:** Essa discussão ela chegou a passar ao longo do ano passado, a gente chegou a passar por ela, mas eu me lembro especificamente do Aurélio falando que foi um negócio que ele soltou, mas que não tava no interesse do da gente desenvolver nesse momento.  
   
 

### 01:08:07

   
**André Paz:** Então a gente meio que abstraiu e voltou um passo atrás.  
**Marcelo Lucio Onofre Nogueira:** Abra,  
**André Paz:** A gente passou por uma discussão sobre isso. Tecnicamente o que a gente tá falando é como se fosse um o topup reestruturação. É um topup refim, só que entre produtos.  
**Marcelo Lucio Onofre Nogueira:** Ah.  
**André Paz:** Então a gente faria um novo contrato usando o saldo devedor do contrato anterior com um IQ precisava pagar o saldo do contrato anterior. Aí nisso a gente faria uma troca de produto, troca de garantia, né? por baixo daria para para colocar dentro dessa esteira ali, mas tem aparecem algumas peculiaridades ali. A gente precisa de um de um de uns conceitos um pouco mais amplos do que o que a gente tem ali, senão eu acho que não funciona.  
**Marcelo Lucio Onofre Nogueira:** Eu  
**André Paz:** Você precisavia começar a olhar pro que o cliente tá devendo como uma dívida composta, por exemplo, ali, você pensar em fazer um update de produto da do empréstimo dele, né? um update da do tipo de de garantia e é uma coisa  
**Marcelo Lucio Onofre Nogueira:** confesso, eu confesso que eu não conheço muito do crossell, mas é um é um, eu acho que era uma complexidade mais ali do do pós ali do pós originação de gerar quitar o contrato anterior, mudar, criar um novo com a garantia nova.  
   
 

### 01:09:21

   
**Marcelo Lucio Onofre Nogueira:** Mas enfim, só é só para colocar também na mesa que se se estão pensando nisso aí também para pra  
**André Paz:** Então apareceu, mas saiu do foco. Tinha um período que, inclusive,  
**Marcelo Lucio Onofre Nogueira:** gente  
**André Paz:** eu trazia sempre essa provocação. Ah, pensa no consignado que tá lá estourado porque tá rescendido e a gente convence o cara a botar um carro como garantia para baixar a taxa, sabe? Dá para enxergar o argumento de venda ali. Teoricamente daria para fazer como uma reestruturação da dívida dele, certo? Mas a gente não explorou nesse desenho ali, essa conversa ela apareceu e como eu falei ali, o momento que o Aurélio falou assim: "Não, mas isso não tá no foco do interesse, a gente não tá entrando nessa discussão." A gente tirou isso do circuito ali de complexidades que precisavam ser analisadas para chegar no desenho.  
**Marcelo Lucio Onofre Nogueira:** ب  
**Ivan Domingos Francisco:** Mas aí uma dúvida pegando o gancho aí, mas poderia ter cenário também de eh da nova garantia não contemplar a margem do contrato que já tem atual com o novo que ele quer, né? Então ele só quer mais um contrato. Aí entraria por First low com uma outra garantia.  
**André Paz:** Aí, aí assim,  
   
 

### 01:10:33

   
**Ivan Domingos Francisco:** Mas não muda nada,  
**André Paz:** é porque first low é que você do que o cliente quer ficar com os dois contratos.  
**Ivan Domingos Francisco:** né?  
**André Paz:** Esse cenário que a gente tá debatendo é uma alteração do perfil da dívida do cliente, né?  
**Ivan Domingos Francisco:** Sim.  
**André Paz:** E ele tá pedindo uma renegociação de taxa, mas a gente tá falando para esse teu produto, eu não posso te dar essa taxa, mas se você me der um carro, eu consigo te dar uma taxa melhor para você continuar pagando. Entendeu? o cenário, eh,  
**Ivan Domingos Francisco:** Entendi.  
**André Paz:** você tá realmente trocando um pelo outro, né? Mas a gente não contempia para discutir,  
**Ivan Domingos Francisco:** Troca garantia pega  
**André Paz:** né, e tal,  
**Ivan Domingos Francisco:** mais.  
**André Paz:** essa coisa toda. Com o que a gente fez, eu diria que a gente tá muito próximo de dar o suporte. Eh, só precisaria tomar alguns cuidados ali com essa questão do do dos conceitos ali. Eu acho que ainda é viável com toda a parafernalha que a gente discutiu ali, a estrutura que a gente tem de fallbacks ali para os problemas de elegibilidade, ela se não contempla chega perto, certo? Só que a gente não explorou em detalhes ali essa essa possibilidade. Também não tá desenhado ali na central de renegociação a possibilidade de alteração da, né? Não tem o card ali previsto.  
   
 

### A transcrição foi encerrada após 01:12:23

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
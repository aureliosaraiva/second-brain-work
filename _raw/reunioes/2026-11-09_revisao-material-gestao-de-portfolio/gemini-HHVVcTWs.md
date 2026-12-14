# **ð Observações**  

 nov. 9, 2026

## **Revisão Material - gestão de portfólio**

convidado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Andre Zandona](mailto:andre.zandona@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Jean Meira](mailto:jean.meira@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com)

Anexos [Revisão Material - gestão de portfólio](https://calendar.google.com/calendar/event?eid=MGtqbjBtbjk2NGFuZnE0dm1tNzYzbTFzb2QgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?usp=drive_web&tab=t.3f8lovslrow) 

  
  

### **Resumo**

Revisão estratégica da arquitetura de crédito alinhada com novas ferramentas para entrega da versão 1 até dezembro.  
  
**Alinhamento e Arquitetura Inicial**  
A reunião começou com debates sobre o acesso a dados e a simplificação do material exigida pela liderança. A arquitetura foi estruturada com foco na plataforma de negociação e no uso de ferramentas internas para a versão 1.  
  
**Testes de IA e Estratégia**  
Resultados de testes com inteligência artificial revelaram alta taxa de novas inadimplências nas negociações tradicionais. A equipe decidiu refinar as regras para ampliar o alcance das ofertas de extensão de prazo.  
  
**Ajustes Finais e Prazos**  
O grupo optou por manter a nomenclatura Control Desk e ajustar os textos para reduzir atritos na apresentação. A versão inicial da extensão de prazo no aplicativo será entregue até o final de dezembro.

  
  

### **Decisões**

## **Alinhada**

  - **Escopo da primeira versão da plataforma de negociação** A primeira versão do produto de negociação focará na extensão de prazo utilizando uma ferramenta interna parametrizada pelas regras de negócio do time do Zandoná.
  - **Limitação de reestruturação na versão inicial** A primeira versão da plataforma tratará exclusivamente de aditivos contratuais voltados à extensão de prazo, postergando reestruturações de dívida mais complexas.
  - **Inversão de foco para evitar polêmicas** Ana Lucia e Gabriela acordaram inverter a apresentação para que eventuais polêmicas fiquem no TOB e o time possa avançar no desenvolvimento da V1.
  - **Simplificação de termos no diagrama arquitetônico** O grupo decidiu simplificar os termos e a representação visual no diagrama de arquitetura para minimizar atritos com a gestão, mantendo a infraestrutura separada na prática.

  
  

### **Próximas etapas**

  - \[Gabriela Marques\] Agendar reunião com André Nelli: Solicitar a presença de André Nelli para demonstrar as funcionalidades do sistema de serviços.
  - \[Ana Lucia\] Enviar material de suporte: Compartilhar o material da reunião com os demais participantes.
  - \[Gabriela Marques, Thiago Goncalves\] Validar dados: Verificar a acurácia dos dados apresentados no documento compartilhado.
  - \[O grupo\] Preparar reunião: Refinar a introdução e delimitar os objetivos da apresentação para o encontro com Sérgio.
  - \[Ana Lucia\] Atualizar Material: Atualizar o material da apresentação focando na visão de futuro (TO-BE), removendo a menção ao agente generalista e detalhando o funcionamento da memória transversal.
  - \[Thiago Goncalves\] Revisar Arquitetura: Revisar o diagrama da arquitetura considerando as discussões prévias com Ricardo e os ajustes necessários nos componentes de portfólio.
  - \[Thiago Goncalves\] Criar Exemplo Testes: Gerar um exemplo prático de teste da memória transversal para demonstrar o funcionamento e a viabilidade da proposta aos executivos.
  - \[Ana Lucia\] Alinhar Ricardo: Entrar em contato com Ricardo para alinhar a visão da estratégia de gestão de portfólio.
  - \[Thiago Goncalves\] Refinar Apresentação: Realizar ajustes adicionais no material de apresentação para as próximas reuniões de acompanhamento estratégico.

  
  

### **Detalhes**

**Alinhamento Inicial e Acesso a Sistemas**: A reunião iniciou com debates logísticos sobre a falta de um adaptador de notebook e a preparação para uma apresentação a Sérgio ([00:00:12](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.azcr1htunhqg)) ([00:06:22](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.5lsazgeuw776)). Ocorreu uma discussão sobre inconsistências na visualização de dados de clientes, especificamente em operações de \*auto equity\* que quitam faturas de cartão de crédito, gerando dúvidas sobre a categorização correta dos produtos ([00:02:41](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.8ux3zvx8yl33)) ([00:04:34](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.ldxujzyeue9m)). Ana Lucia e Gabriela Marques planejam consultar André Nelli e Lurian (da equipe de antifraude) no dia seguinte para verificar o acesso à base de dados no sistema ([00:03:41](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.wvaj0igj9wyl)). Foi mencionado que o valor médio das compras é baixo, variando entre R$ 140 e R$ 150 ([00:05:15](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.cqkxldhuspef)).

-----

**Feedback da Reunião Anterior e Simplificação do Material**: Ana Lucia relatou o retorno crítico recebido de Sérgio em uma reunião prévia, descrita como focada em modelos de inteligência de decisão para gestão de portfólio, mas considerada excessivamente complexa ([00:07:38](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.nac5w4lldfyc)). Sérgio exigiu uma abordagem mais simplificada para o início do projeto. Como resposta, o material foi ajustado para priorizar uma camada transversal de informação do cliente acessível por todos os canais e um catálogo de alternativas parametrizadas ([00:08:36](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.jwx4yfff0a6o)).

-----

**Arquitetura de Dados e Histórico de Negociações**: Apresentou-se a arquitetura de dados estruturada de baixo para cima, englobando dados cadastrais, birôs, dados calculados e a evolução de \*low application\* para \*application\* (incluindo produtos de não-empréstimo como seguros) ([00:09:47](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.4cc2mshxxdb9)). Destacou-se a criação da fonte \*negotiations\* para registrar o histórico de ofertas de negociação feitas aos clientes em diferentes canais, centralizadas na \*Negociation Platform\* ([00:11:06](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.bvp3xrlpn6dc)) ([00:13:16](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.9myh1glabt2j)). Thiago Goncalves questionou a padronização das ações e a emissão de eventos padronizados para alimentar a linha do tempo e o \*Decision Hub\* ([00:12:07](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.pcxv6jgp7v9w)) ([00:14:22](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.av4t2l1kmvka)).

-----

**Motor de Decisão e Ferramentas para a Versão 1**: Para a Versão 1 (V1), voltada à negociação de extensão de prazo, o motor de decisão utilizará uma ferramenta interna criada por Edu, permitindo que a equipe de Zandoná parametrize as regras de negócio por meio de um colaborador chamado Thalis ([00:15:29](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.380eo31emph)). A \*Negociation Platform\* comunicará via API com aplicativos, web e \*Recupera\*, além de uma camada de \*MCP\* (Model Context Protocol) dedicada aos agentes da \*E-Factory\* ([00:16:47](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.a9frz0dwxe3j)). O \*control desk\* permanecerá manual para disparos de comunicação (SMS, e-mail, discador e WhatsApp), com discussões em aberto sobre futura automação via marketing ([00:17:59](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.52r2dzkqisbq)).

-----

**Plataformas de Comunicação e Campanhas**: Houve uma discussão sobre o uso de plataformas de disparo como \*Customer\* e \*Braz\*. Thiago Goncalves apontou que a plataforma \*Customer\* tem descontinuação planejada em favor da \*Braz\*, embora testes anteriores tenham enfrentado barreiras de custo e migração de fluxos ([00:20:29](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.4tyomcmldini)). Ana Lucia mencionou a utilização de um \*Score Channel\* para direcionar os contatos preferencialmente para canais de maior engajamento, como o WhatsApp ([00:21:33](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.965q2wupj1q7)).

-----

**Reutilização da Calculadora de Precificação e Estruturação de Contratos**: A nova arquitetura reaproveita a calculadora de originação (\*Proposal & Pricing\*) para propostas de negociação, eliminando discrepâncias matemáticas geradas pelo uso de diferentes linguagens de programação em sistemas separados ([00:22:36](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.55ep06gea067)). Na frente de reestruturação de contratos, a V1 focará em aditivos contratuais para adimplentes com foco em extensão de prazo, preservando a flexibilidade para futuras operações sem troco nos moldes de \*topup\* ([00:23:40](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.5qja6q488nsc)).

-----

**Análise dos Testes do Agente de Inteligência Artificial**: Foram analisados os resultados de um teste realizado em agosto com um agente de inteligência artificial na faixa de atraso de 1 a 30 dias, que contabilizou 63.950 atendimentos conversacionais (cerca de 25.000 CPFs). Destes, 8.357 CPFs eram elegíveis à extensão de prazo, mas apenas 76 receberam ou solicitaram a oferta devido a restrições rígidas no código (\*hardcoded\*), gerando 24 assinaturas, das quais 83% dos clientes adimpliram a primeira parcela do novo plano ([00:25:55](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.uw602oj8w20v)). Discutiu-se a necessidade de refinar métricas entre atendimento e CPFs ([00:26:56](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.cm0i16g1z9rw)).

-----

**Gargalos nos Produtos de Negociação Vigentes**: Constatou-se que 70% das negociações tradicionais atuais resultam em nova inadimplência em até três meses, evidenciando falhas nos produtos atuais que apenas aumentam o valor das parcelas do cliente ([00:31:01](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.zijzhqphslsc)). As regras restritivas do teste, que exigiam que o cliente mencionasse explicitamente que a parcela estava alta para receber a oferta de extensão, foram alteradas para novos testes a fim de ampliar o alcance ([00:29:49](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.ixauo2x6xhuw)) ([00:31:57](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.529yoqqcrha8)).

-----

**Estratégia para Alinhamento e Gestão de Portfólio com Sérgio**: Ana Lucia, Gabriela Marques e Thiago Goncalves alinharam a condução da próxima reunião com Sérgio, definindo limites claros no escopo para evitar desvios longos sobre segmentação ([00:35:49](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.m1fgpyq7g2vw)). A discussão reforçou que a gestão de portfólio visa expandir a carteira e reter clientes internamente sem elevar o Custo de Aquisição de Clientes (CAC), integrando estratégias de \*cross-sell\* e modernização de cobranças ([00:37:36](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.e00avcsceq3l)).

-----

**Arquitetura de Futuro com Agentes e Protocolo de Contexto**: Apresentou-se a visão de futuro (\*To-Be\*) integrada a canais como \*ChatGPT\* e \*Gemini\* por meio de \*MCP\* (Model Context Protocol), seguindo a arquitetura utilizada pelo \*PicPay\* ([00:40:46](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.b2ci97nq8qig)). Para o tráfego de dados sensíveis e autenticação de devedores, será exigido o protocolo \*OAuth 2\*, conectando os agentes diretamente à \*Negociation Platform\* ([00:41:44](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.lzm707edlkgb)).

-----

**Restrições na Exposição do Agente Generalista**: Thiago Goncalves recomendou remover o conceito de "agente generalista" da apresentação principal a Sérgio para mitigar debates improdutivos sobre segmentação de clientes ([00:44:07](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.6da6q3cpfsjy)) ([00:46:23](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.idcid8l47oaq)). A prioridade será demonstrar a arquitetura de memória transversal e visão unificada 360 graus para agentes especializados, bem como a forma como essas informações serão resumidas para atendentes humanos ([00:47:28](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.957mdbnkiknx)).

-----

**Implementação de Memória Episódica e Transversal para Agentes**: Thiago Goncalves detalhou a arquitetura de memória episódica (registro sequencial de tentativas via SMS, WhatsApp e ligações para identificar padrões de atendimento e horários ideais de contato) e sua transição para memórias de longo prazo (até 360 dias) com consolidação de racionais estratégicos ([00:54:32](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.ggai5wp7vxhs)). O primeiro MVP integrará a memória conversacional com eventos de \*back-end\* e dados de \*pricing\* e crédito aprovado oriundos da jornada do aplicativo ([00:56:36](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.3na8edox8inl)).

-----

**Diretrizes Finais da Apresentação e Prazos do Projeto**: Ana Lucia definiu que a apresentação a Sérgio ocorrerá de trás para frente, iniciando pela visão de futuro (\*To-Be\*) e pela arquitetura de memória dos agentes, omitindo o agente generalista e mantendo as explicações sobre segmentação. A reunião foi encerrada reforçando que, em paralelo ao desenvolvimento da arquitetura de longo prazo, a versão inicial da extensão de prazo no aplicativo será entregue até o final do ano ([00:57:38](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.kp566alvgx47)).

-----

**Alinhamento com a Diretoria e Estratégia da Versão 1**: A reunião aborda a falta de alinhamento entre a visão da equipe e as expectativas da liderança (Sérgio, o Big Boss) ocorrida em reuniões anteriores ([00:58:35](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.lb46t1x55659)). Ana Lucia relata que realizou reuniões diárias com a equipe para montar o material a tempo, expressando frustração com o desalinhamento perante a liderança ([01:00:18](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.s4e4w8anx6fk)). Thiago Goncalves e Gabriela Marques discutem a surpresa com a reação da diretoria ([00:58:35](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.lb46t1x55659)). Sobre Zandonato, que sairá de férias amanhã, Ana Lucia confirma que já alinhou o material previamente na sexta-feira ([00:59:39](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.d5hzs4miqo0f)). Como consenso, a equipe decide avançar com a versão 1 (V1) para tangibilizar melhor a proposta para a liderança ([00:58:35](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.lb46t1x55659)).

-----

**Definição da Terminologia do Control Desk**: O grupo debate se a utilização do termo Control Desk na documentação gerará ruído ou atrito com a liderança. Ana Lucia aponta que o Control Desk evolui de um processo manual para autônomo utilizando o histórico do cliente. Thiago Goncalves e Ana Lucia avaliam se devem alterar o termo para "inteligência de canal", mas Thiago Goncalves argumenta que manter "Control Desk" evita parecer uma proposta de produto totalmente nova e simplifica a venda interna da ideia ([01:00:18](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.s4e4w8anx6fk)). Como decisão, a equipe opta por manter a nomenclatura Control Desk para reduzir pontos de atrito na discussão com a chefia ([01:01:25](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.fm1x6x479py)).

-----

**Gestão de Portfólio e Estruturação de Plataforma Separada**: A discussão aborda a gestão de portfólio, retomadas e a arquitetura das plataformas. Gabriela Marques explica que a gestão de portfólio engloba etapas como retomadas, quitações de contratos e alterações de datas de vencimento para clientes adimplentes e inadimplentes. Thiago Goncalves e Gabriela Marques debatem a separação de infraestruturas, concordando que apresentar a solução como uma plataforma separada simplifica a discussão e reduz atritos com os stakeholders ([01:03:25](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.c97oj1ly18w4)) ([01:05:14](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.gq3xwt4njvrj)). Como deliberação, a equipe decide ajustar os textos e caixas no material utilizando termos como retomada, simulação e registro ([01:04:19](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.t5r97kvbodty)).

-----

**Gestão de Clientes Adimplentes, Inadimplentes e Reutilização de Dados**: O grupo aborda o tratamento de clientes adimplentes e inadimplentes, além do reaproveitamento de dados entre componentes. Gabriela Marques e Ana Lucia destacam ações preventivas e de oferta para adimplentes (como pular parcelas ou antecipação) e cobrança para inadimplentes ([01:05:14](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.gq3xwt4njvrj)). Ana Lucia esclarece que a identificação da propensão ao cross-sell ocorre no escopo, mas a execução compete à unidade de negócios (BU) ([01:06:16](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.hgn60vc5rkz)). Adicionalmente, Ana Lucia explica que componentes centrais gerenciam a reutilização de dados (como biometria), enviando identificadores para as unidades de negócios reaproveitarem informações dentro de parâmetros vigentes ([01:07:21](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.vvsflp1k0ugz)). Thiago Goncalves menciona que a Braz está desenvolvendo um produto de Next Best Offer alinhado à estratégia de crescimento de Vini ([01:08:34](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.cl9kw3ahku3v)). Como encaminhamento, Ana Lucia e Thiago Goncalves pontuam que Ricardo e Vini devem ser contatados após esta semana para alinhar a visão de portfólio e negócios ([01:05:14](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.gq3xwt4njvrj)).

-----

**Revisão Final do Material e Encerramento**: A equipe avalia o estado final do material de apresentação para a diretoria. Ana Lucia menciona que incluiu narrações em áudio no desenho de arquitetura para narrar estudos de caso de forma lúdica. Thiago Goncalves elogia a qualidade do material produzido por Ana Lucia. Como decisão final, Thiago Goncalves compromete-se a realizar ajustes adicionais no material para avançar nas respostas, e Ana Lucia encerra a reunião agradecendo a presença de todas as pessoas participantes ([01:09:38](https://docs.google.com/document/d/1nRQRhvfeqHXGmLD2Z-QQkwgxYcZMpq4GQH8HHVVcTWs/edit?ouid=108913238464406425154#heading=h.qyavsyhycsqy)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ZV1pwCav7cuqcfnJ91BpDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 9, 2026

## **Revisão Material - gestão de portfólio - Transcrição**

### **00:00:12**

  

**Ana Lucia:** Olá, tudo bom?

**Gabriela Marques:** E aí, Nu, tudo e você?

**Ana Lucia:** Tem o adaptador do note.

**Gabriela Marques:** Mas eu tô ouvindo bem.

**Ana Lucia:** Bom, vamos ver se vai dar quórum também, senão marquei mais para garantir só que todo mundo bateu o olho que a gente tá ali quarta final do

**Gabriela Marques:** Amanhã.

**Ana Lucia:** dia. Aí marquei hoje para eu ter tempo de mexer no material amanhã, né? Se precisar.

**Gabriela Marques:** Essa aqui da 6 a 7, né?

**Ana Lucia:** Isso. Tentei mais dia.

**Gabriela Marques:** É que amanhã tem umas agendas.

**Ana Lucia:** Tentei. But recebi uma mensagem do chat falando,

**Gabriela Marques:** É, eu imagino.

**Ana Lucia:** então não posso. Você pode tal horário, tal dia? Ah, na verdade quem falou comigo não foi ele, foi a assistente dele,

**Gabriela Marques:** Assistente.

**Ana Lucia:** foi ela que me mandou mensagem. Aí agora ele manda só que é a MP, né? Mas quando ele me mandou,

**Gabriela Marques:** Uhum.

**Ana Lucia:** ele falou que era a Money Pen. E aí, tudo bom?

  
  

### **00:01:36**

  

**Ana Lucia:** É aqui mesmo. Pode, pode entrar. Tá miado assim, mas pode entrar. Fique em paz. Cancelou, né? O Jean chegou. É, o Thiago tinha prometido para mim que ligue também. Pera aí.

**Gabriela Marques:** O Aurélio não vem.

**Ana Lucia:** Tudo bom? Me mandou mensagem.

**Gabriela Marques:** Não, mas ó, o Edu confirmou.

**Ana Lucia:** O Rodrigo deu aceit, o Edu também. Vamos ver se se a galera vai chegando aí. Hum. Já eu conto com você. Je tava falando com o Zandona na sexta porque ele falou que ia tirar férias. Aí eu fui deixar as coisas alinhada com ele, ele falou: "Ah, põe um ge". Falei: "Beleza". Não, eu eu não sei como é que vai ser a força esteja conosco. É isso. Ele me mandou a lista aqui. Falei: "Pô, quando ele tá aqui, a gente se consegue se divir. Férias quando o chefe sai de férias é o terror da galera, né? Nossa\! Só recebe aquele documento de passagem, né?

  
  

### **00:02:41**

  

**Ana Lucia:** Só o PSC. E um boa sorte. Boa sorte. E aí e um qualquer coisa me liga. É, qualquer coisa tô no celular. Aí você fala assim: "Cara, não vou ficar ligando para qualquer coisa." Não vou não. Eu falei para ele, falei: "Cara, vou chamar não, mas pode ligar." Falei: "Não, não, não vou tirar.

**Gabriela Marques:** Não,

**Ana Lucia:** A Gabi é doida. Ela nas férias me mandou mensagem. Tal coisa foi. A Gabi, sai daqui, Gabi. Eu não gosto, cara. Não gosto. Até proibi mesmo. Proibir não,

**Gabriela Marques:** mas só coisas pontuais.

**Ana Lucia:** Gabi, você é doida. Ô, Gabi,

**Gabriela Marques:** Oi,

**Ana Lucia:** aproveitando a marcação lá,

**Gabriela Marques:** diga.

**Ana Lucia:** não, cara,

**Gabriela Marques:** Não tá aparecendo.

**Ana Lucia:** não tá mesmo,

**Gabriela Marques:** Fiquei estranha.

**Ana Lucia:** viu? aquele, eu peguei assim alguns exemplos eh que pra gente continuam como auto equity

**Gabriela Marques:** Tá, vamos fazer assim. Amanhã eu tô no escritório, você fica no 10º, né?

  
  

### **00:03:41**

  

**Ana Lucia:** no 10o.

**Gabriela Marques:** Eu vou, eu te escrevo pra gente sentar com o André Nelli. Aí eu puxo ele. Ele não tá presencial,

**Ana Lucia:** Hum.

**Gabriela Marques:** né? Nalu, o André não.

**Ana Lucia:** Andar não. O André,

**Gabriela Marques:** Mas aí,

**Ana Lucia:** André Nara.

**Gabriela Marques:** mas aí não tem problema.

**Ana Lucia:** Não vi ele hoje aí. De repente você viu, eu não vi.

**Gabriela Marques:** Enfim, amanhã eu descubro se tá aí,

**Ana Lucia:** É porque

**Gabriela Marques:** mas aí a gente senta e puxa ele para ele mostrar o que tem no sistema,

**Ana Lucia:** boa.

**Gabriela Marques:** em service para ver se realmente tá faltando alguma coisa ou se é a gente que não tá sabendo olhar o

**Ana Lucia:** Pode ser, pode ser.

**Gabriela Marques:** que tem.

**Ana Lucia:** Que perguntei pra pra Elisa, perguntei pro Vittor, eu chamei até um dos meninos que tava na reunião, esqueci o nome, eu falei: "Ó, qualquer coisa me dá sua acesso, porque aí eu marco pelo menos o cliente, né?" Nurian. Lurian. O Luren é de antifraude, porque acho que ele tava naquela reunião também, se eu não me engano.

  
  

### **00:04:34**

  

**Ana Lucia:** Mas é que o Len não devia marcar nada em lugar nenhum, não. Não, eu só quero,

**Gabriela Marques:** É,

**Ana Lucia:** eu só quero a base. Eu só quero ter acesso à base porque mesmo que não tenha,

**Gabriela Marques:** não, mas você tem que conseguir ver no sistema. Tá estranho isso. Você você lembra,

**Ana Lucia:** então a gente,

**Gabriela Marques:** né, Na?

**Ana Lucia:** a gente marcou.

**Gabriela Marques:** A gente marcou aí

**Ana Lucia:** E o exemplo que eu mandei para pra Gabi, tipo, o cliente lá tá com auto normal e assim aquilo não é um não é um

**Gabriela Marques:** é que ele vai ele vai

**Ana Lucia:** algo que não seja o cartão de R$ 50, não é que na verdade é um auto equity que quitou uma fatura de cartão.

**Gabriela Marques:** isso.

**Ana Lucia:** Beleza? Então o produto não é cartão, não. Beleza, mas como que eu sei o que é cartão? Ah, em teoria a gente, né,

**Gabriela Marques:** É isso que eu tô falando.

**Ana Lucia:** tinha uma demanda que entrava como auto equity mesmo,

  
  

### **00:05:15**

  

**Gabriela Marques:** Nós isso uma

**Ana Lucia:** e com uma lei ou uma marcação campo lá que fala que é um auto equit proveniente de

**Gabriela Marques:** flagzinha, uma label de cartão.

**Ana Lucia:** um um cartão de crédito. É porque assim, eu quero começar a identificar esse cliente para mim na na na influência.

**Gabriela Marques:** Uhum.

**Ana Lucia:** Sim.

**Gabriela Marques:** Sim.

**Ana Lucia:** E foi por isso a gente até pensou que, tipo, até Pienel alguma coisa podia ser apartada desse negócio. É, porque senão ele tá ele tá entrando no meu bolo de ação, entendeu? Uhum. E aí não, não é o que eu quero fazer. Eu quero 50 conto, é parcela de R$ 50, parcela de R$ 70, que é a fatura,

**Gabriela Marques:** Não.

**Ana Lucia:** né? Mas e aquelas faturas de 2000, 3000? É que tem umas então que é 3.000 e outra que R$ 50, que é a média tá aqueles 2000 e pouco. Entendi.

**Gabriela Marques:** A compra média é R$ 150, R$ 140, então é baixo mesmo.

**Ana Lucia:** Deixa eu só dar um ping no meu pessoal aqui pra gente começar.

  
  

### **00:06:22**

  

**Ana Lucia:** É que eu fico com uma preguiça, eu começo a explicar, aí as pessoas começam a chegar, aí você volta, você explica. Minha paciência, ela vai um pouco pro bebé. Você subiu uma sexta, uma quarta-feira também, né? Hum. Teve uma que você subiu quarta-feira também, né? aretura. Ah, essa que serve. Essa é a agenda para mostrar esse material. Só queria repassar antes, só pra gente ver se tá alinhado, se alguém tem uma polêmica, alguma coisa que acho que é muito diferente, sabe? O Renato, você que não vai participar porque ele tá, ele inclusive tá vindo, tá indo no conser agora. Uhum. Não, mas fica em paz. Eu vou compartilhando aqui com você e com a Gabi. Eu falei pra Gabi, eu só tô com problema que eu tô sem adaptador. Eu esqueci em casa. Vamos lá. A gente já teve uma agenda. Deixa eu só achar aqui a A gente já teve uma agenda,

**Gabriela Marques:** Eu

**Ana Lucia:** vocês dois não participaram.

  
  

### **00:07:38**

  

**Ana Lucia:** Ah, tá. Eu tava com Aurélio lá, achando que o Aurélio ia vir aqui e nós tava esperando para frente da frente da reunião. Falei: "c\*\*\*\*\*\*, vai ti. Eu tô sem um adaptador. A Gabi tá remoto.

**Gabriela Marques:** tô eu tô ouvindo super bem vocês. Nem precisa,

**Ana Lucia:** Eu entro aqui na reunião.

**Gabriela Marques:** né, Lu?

**Ana Lucia:** Aí você para vocês acompanharem o material, vocês puderem entrar na reunião que aí vocês vão acompanhando o que eu tô passando e vendo o que a Gabi tá vendo, tá? Eh, enquanto isso, eu só vou dando contexto para Gabi e pro J que não estavam na primeira reunião. Então, a primeira reunião foi, como diria o Sérgio, uma m\*\*\*\*. Eh, que tá passando acontece, vou pegar água. Tá bom. Sérgio olhou pra minha cara e falou: "Tá uma m\*\*\*\*". Falei: "Tá, obrigada". Eh, eu sou sincera. É, não é isso aqui que você tem para apresentar? Tá uma m\*\*\*\*. Falei: "Ah, tá bom. eh vou trabalhar para melhor atendê-lo.

  
  

### **00:08:36**

  

**Ana Lucia:** E e aí por quê? Na outra agenda a gente focou muito na camada de inteligência de decisão de uma gestão de portfólio, tá? Meio nas assim, então a gente falou muito de modelos e tralalá. E aí o Sérgio trouxe uma provocação que queria trazer um pouco mais a gente para um mundo mais simplificado e etc. nesse começo, principalmente, tal. E aí eu comecei o material com os pontos que saíram dessa agenda, que foi no último imperson dia 6/10. Então, focar em camada transversal de informação do cliente, então que para todos os canais a gente consiga enxergar as mesmas coisas sobre o que tá acontecendo com o cliente, que não é o que acontece hoje, né? Isso. São sistemas completamente apartados, né? É, eh, um catálogo de alternativas parametrizadas do que o cliente vai poder ver. Então assim, a gente quer evoluir para uma coisa super mega inteligente, sim, mas vamos começar com alguma coisa, nem que seja chumbado. É, o cliente perdeu X catálogo aqui 2028, né? Né? Enfim, simplicidade primeiro, eh, fluxos concorrentes no mesmo desenho.

  
  

### **00:09:47**

  

**Ana Lucia:** Então, o cliente pode acabar indo paraa reestruturação e retomada e tudo mais,

**Thiago Goncalves:** Ja.

**Ana Lucia:** beleza? E enfim, não vou chover muito no molhado, mas então aí com base nisso eu saí com um outro desenho, tá? Mais simplificado, focando mais nas camadas que a gente tinha falado. Então eu vou de baixo para cima aqui, tá? A gente tem uma camada que são as nossas fontes. E aí algumas dessas coisas eu fui colocando anexo lá embaixo para se a gente precisar abrir a gente detalha, tá? Porque, por exemplo, a gente tem pers como uma fonte e aí aqui a gente tem tando o dado cadastral, o dado que a gente coleta de birô, que são os dados enriquecidos, quanto os dados calculados, né? Então, persets, que é uma coisa que a gente vai ter que trabalhar aí que, né, tá lá mais mais ou menos aon application que tá evoluindo pra application. Então, G, só para você entender, a Lowa application hoje ela é o registro de uma operação de empréstimo, tá? Eh, antes de virar um empéstimo, então o lead passando na jornada, a L application, ela vai agregando criei esse person, é esse asset, a adesão na política de risco.

  
  

### **00:11:06**

  

**Ana Lucia:** E aí a gente vai fazer uma evolução que a application vai virar application porque a gente também quer usar a application para produtos de não empréstimo, como é a parte de seguro, né? Tá? Aí a gente tem de fato as lo que aí são as é a base de empréstimos, é service. Uhum. o que a gente tem lá, empréstimo X pro Personal, do asset tal, lá lá lá, que a gente vai criar na V1 que tem a ver já com o nosso MBP, com as coisas que estão andando ali em modernização de negociação. A gente começa a criar uma fonte chamada negciations. Então, hoje a gente não tem um track de todas as negociações que são ofertadas para um cliente histórico. Ah, tá beleza. Histórico. No canal tal, no dia tal. Opá, a gente ofertou tal coisa. Só que venceu, não venceu. A gente vai começar a criar isso. Tem uma outra coisa que tá sendo criada com o Thiago ali que é o interactions, né, que é a parte quantidade de interação que o cliente tem.

  
  

### **00:12:07**

  

**Ana Lucia:** Negócio com communication. Eu coloquei que estamos criando. Sendo criada. É uma palavraidade.

**Thiago Goncalves:** muito forte, mas tem uma estratégia em

**Ana Lucia:** É isso aí, cara. Mas tem

**Thiago Goncalves:** communication de inteligência de canais pro próximo pro próximo ano que eu Não sei exatamente se tá no interactions aqui. Anal, deixa eu só fazer uma pergunta. Você vai entrar em alguma questão um pouquinho mais técnica? Acho que não, né? Super mais.

**Ana Lucia:** lá embaixo quando a gente falar daquela questão só do da segment para onde vai Não.

**Thiago Goncalves:** Tudo bem, tudo bem. Mas é como que vocês estão pensando em fazer essa essa padronização da forma que vocês vão falar sobre todas as ações daquele cliente, sabe? Tudo que pode ser feito. O que que você acabou de comentar? Não são ações, né? Ou seja, é o cliente fez tal coisa no dia X. É, vocês estão pensando em fazer as negociações. É.

**Ana Lucia:** essa plataforma aqui que a gente tá construindo, que é essa azul.

  
  

### **00:13:16**

  

**Ana Lucia:** Então, toda a negociação, ela vai partir da Negociation Platform, ela não vai ser distribuída como é hoje, onde inclusive o negócio é criado não recupera e às vezes não reflete não sei onde. É criado não sei onde, não refle. Então, independente do canal, toda a negociação. E a negociação ela pode ser um top, ela pode ser uma negociação de uma dívida, que é um desconto que eu vou aplicar simples, ou eu posso fazer uma reestruturação da dívida mesmo do cliente, do contrato.

**Thiago Goncalves:** EV,

**Ana Lucia:** E é por isso que a gente vai ter essa centralização, tá? Entendeu? Não entendi. Entendi. Essa é tão perguntando mais

**Thiago Goncalves:** não tá? Tá. Eh, eu eh parte talvez do que a gente vai entrar lá na na segment e e CDP que eu eu nem sei se a gente deveria entrar tanto no detalhe aqui, sabe? talvez falar, gente, isso daqui é uma outra discussão que não tem relação com a discussão que enviou completamente o assunto naquela última conversa. Eh, mas não por causa disso.

  
  

### **00:14:22**

  

**Thiago Goncalves:** Minha pergunta foi porque a forma que a gente tá pensando em como resolver aquele problema de criar

**Ana Lucia:** Ah.

**Thiago Goncalves:** timeline, que não vai ser só é um snapshot daquele que é exatamente. Minha dúvida era se vocês vão emitir eventos padronizado, porque no final é o que a gente precisa fazer para criar aquela visão presente lá embaixo. explico.

**Ana Lucia:** Quando a gente entra na versão TBI futuro, eu coloquei aquele agente que a gente falou e aí a gente explica essa questão do ccacalo. Boa, boa, boa.

**Thiago Goncalves:** Então, e aí tem esse consenso

**Ana Lucia:** que também tá criando ali, né, que a gente vai armazenar os teams no futuro, talvez entendesse aqui ou alguma coisa que vai est armazenado, o canal de preferência do cliente que ele mesmo declara, alguma coisa assim pra gente lidar com esses domínios. Eh, aí tem uma camada que é a Decision Hub, que ela nada mais nada menos vai ser do que o que a gente já tem de decisão indine hoje, que hoje tá em cima do motor do crigo,

**Thiago Goncalves:** Ja.

**Ana Lucia:** só que ela passa a ser uma camada multimotores, né?

  
  

### **00:15:29**

  

**Ana Lucia:** E para a V1 aqui do que a gente tá falando, que vai ser o primeiro user case, vai ser a negociação de extensão de prazo, a gente vai usar uma ferramenta interna pelo Edu como motor, tá? E aí o próprio time ali do Zandoná, o que é regra de negócio, eles vão poder parametrizar na ferramenta. Depois a gente pode estender conforme as regras foram complicando, se for ter regra de risco de antifraude de crédito, a gente pode também ter essas políticas dentro dessa ferramenta que criou e programadas ali pelo time de risco, como é ali na originação. Aqui estão todas as regras de inteligência para falar se o cliente

**Thiago Goncalves:** Ja.

**Ana Lucia:** pode ou não pode ter fazer determinado determinada negociação. Isso. E aqui também vai tá a Anal vai ser essa ou é a ideia ou a ideia futuro? A ideia futuro, tá? Na V1 acho que é ter uma lista. No futuro é a gente ranquear por NPV e etc. que na primeira conversa a gente foi por essa discussão do calcular o melhor NPV, usar os modelos e aí lascou.

  
  

### **00:16:47**

  

**Ana Lucia:** Fala aí, Gabi.

**Gabriela Marques:** E aí, Nalu, nessa primeira versão, eu entendo que quem vai parametrizar essas regras é o próprio time de negociação que existe hoje,

**Ana Lucia:** Usando é um rapaz que é o Thalis até que já

**Gabriela Marques:** tá bom?

**Ana Lucia:** foi apresentada ali rapidamente a ferramenta do Edu, mas que ainda precisa passar por mais treinamento, tudo mais ali, tá? Eh,

**Thiago Goncalves:** Eh

**Ana Lucia:** e aí a plataforma a Negociation Platform, ela que de fato é a negocia é a plataforma de negociação, né? E e aí ela vai comunicar com os canais e aí ela vai comunicar neste momento com app web e o recupera via API, né? E para atender o atendimento com os agentes de Ali da E Factory, a gente vai ter uma camada de MCP para isso aqui. O que não muda o control desk que hoje existe, que é manual e etc, que o uso tava me explicando que o pessoal faz que é tipo um CRM da pós originação. É, fica comigo esse time também. É que isso vai continuar sendo manual.

  
  

### **00:17:59**

  

**Ana Lucia:** né? É esse time que hoje dispara SMS, e-mail, descador, WhatsApp para chegar nesse cliente, né? E aí daí paraa frente a gente entra com as plataformas. Mas por que esse rapaz?

**Thiago Goncalves:** parte do control des se é disparo de comunicação e afins, não tá na parte de inteligência de canais de Ah, a ideia é que até pegando o gancho, a ideia é que no futuro a gente consiga clusterizar tão bem

**Ana Lucia:** esse cliente a ponto da comunicação com o Thiago, por exemplo, tá mais automatizada de acordo com o atraso dele, porque hoje depende muito de uma ação. Então assim, eu tenho algumas réguas automatizadas lá hoje, mas eu também tenho muitas regras complementares. Ah, putz, se você é um cara que tá mais difícil de recuperar, eu vou lá, pego o seu CPF, cadastro um temp lá e mando para você, entendeu? Então eu tenho um determinado histórico, mas a ideia é que mais para frente o control também seja meio que

**Thiago Goncalves:** M.

**Ana Lucia:** um

**Thiago Goncalves:** Um motor ali de Isso é comunicação transacional do ponto de vista é é quase isso é comunicação transacional de cobrança que vocês fazem ou é tipo um CRM de cobrança?

  
  

### **00:19:13**

  

**Thiago Goncalves:** Não é comunicação transacional.

**Ana Lucia:** cobranço. Comunicação transacional.

**Thiago Goncalves:** Todos os dias eu vou ali, separo um p de clientes. Isso tá alinhado de marketing de ir para para marketing em algum momento. Em termos de quê? De a gente já bateu com eles em alguns momentos já até com lingo também para ver se não. Eu falo porque tem uma estratégia de que Mar iria assumir toda inclusive além da relacional.

**Ana Lucia:** Acreditas

**Thiago Goncalves:** É porque hoje marketing não olha para para transacional, eles olham só para réguas relacionais. Não sei se eles olham até para relacionar do ponto de vista de cobrança. Tem a

**Ana Lucia:** Fica 100% aí.

**Thiago Goncalves:** minha dúvida, marketing vai assumir essa parte também que vocês fazem hoje? priv eu acho que não foi discutido. M.

**Ana Lucia:** Acho que não. Talvez você esteja com essa visão mais na frente porque você trabalha com a galera lá de marketing. Sim. E talvez em algum momento, acho que em algum fórum já surgiu esse questionamento, eh, de market ter, né, também esse esse nível de acesso e também assumir essa responsabilidade dos

  
  

### **00:20:29**

  

**Gabriela Marques:** Угуm.

**Ana Lucia:** indivíduos, mas a gente não chegou a avançar nessa conversa até por questão de skill mesmo ali. E qual plataforma vocês vejam?

**Thiago Goncalves:** A custom. Custom. Vocês já testaram uma braz? A gente fez um teste ali, fez um um teste com alguns clientes, consign

**Ana Lucia:** usou bastante a Brazy ali na época que o Otávio tava aqui, inclusive. Uhum.

**Thiago Goncalves:** eh,

**Ana Lucia:** eh não avançou por questão de custo,

**Thiago Goncalves:** mas M.

**Ana Lucia:** porque pelo que o Vini V também tinha

**Thiago Goncalves:** me falado tinha uma questão de ah quando migrar

**Ana Lucia:** que a custom vai morrer quando vier tudo para braz e quando vai passar braz só tinha muita coisa que tinha dentro da custom que tinha que ser criado na na braz e a gente não conseguia usar essa ferramenta por não ter é porque tem um plano para matar Ja.

**Thiago Goncalves:** a customer mesmo. Exato. Exato. Aí mais para saber quanto vocês também têm essa visão. E aí toda essa inteligência que você tá tá falando que vocês fazem manual hoje é o que a gente quer fazer de inteligência de canais.

  
  

### **00:21:33**

  

**Thiago Goncalves:** seria uma V2 da inteligência de canais, porque na inteligência de canais, no primeiro momento, a gente quer falar, pô, qual é o melhor canal para comunicar o cliente e como achar ele, mas depois é começar a trazer outros níveis de personalização. Isso, por exemplo, a gente faz ache

**Ana Lucia:** tem um, a gente chama de Score Chanel lá, então a gente atribui isso, a gente faz além de tudo do time mesmo. Então, ah, se eu falo muito com o Thiago no

**Thiago Goncalves:** é eu queção,

**Ana Lucia:** ir para não vai não. É porque assim, a gente criou um nosso ali. Então, ah, se o cliente respondeu muito no WhatsApp, eu forço mais o WhatsApp do que ligar

**Thiago Goncalves:** por exemplo, e assim sucessivamente. Então, na minha percepção, o Eu não sei como é que tá lá para baixo, esse control desk, na verdade, ele deveria ser mais de comunication como responsabilidade futuro do que necessariamente de Acho que a gente não deveria

**Ana Lucia:** tem um rolê aqui interno, mas, né, só para gestão de portfólio. É, também acho que não.

  
  

### **00:22:36**

  

**Ana Lucia:** E aí também só aproveitar aqui para reforçar, né, que os negócio que o Sérgio gosta de ver aqui, a gente reaproveita as plataformas do da originação aqui. Então, a oferta que é a proposta da negociação, ela para de sair de um sistema de portfólio e ela sai da única de uma única calculadora. Então, as originação hoje tudo sai de proposal de pricing ali. Uhum. Aqui a gente também passa a utilizar a mesma calculadora. Que que é o benefício disso? Tá para você entender. Muda não sei o que de coisa def. Não deveria mudar nunca. Desde que eu tô na acreditas, a gente já teve que refazer cálculo de F umas 10 vezes, né? Eh, aí são dois sistemas para alterar. E tem uma particularidade, cada sistema é desenvolvido uma linguagem. Só pelo fato deles estarem em linguagem diferenças diferentes, tem décimos baix que a conta fica diferente só por ser de linguagem diferente, sabe? Ah, não deve arredondar número lá. Com certeza. É, tem algumas coisas.

  
  

### **00:23:40**

  

**Ana Lucia:** E aí também toda a parte de reestruturação do contrato, quando a negociação, né, ela for cair numa reestruturação, também sai utilizando toda a plataforma que a gente já montou ali para Top, que é usada pro firstow. Então,

**Thiago Goncalves:** Ja.

**Ana Lucia:** a gente criou um aplication aqui nessa V1 a gente tá falando ainda de aditivo, a gente não tá falando de reestruturação, eh, topup quitativo, que aquela ideia que a galera tem,

**Thiago Goncalves:** He.

**Ana Lucia:** atualização do contrato em servicem em funding, tá? No fim é manter o ciclo do cliente entreligado em todas em todos esses tema que hoje a gente não consegue fazer. É, e a ideia é que a Negociation Platform, ela sendo plataforma única, todos os canais enxergam o que ela tem. E aí a gente armazenando toda a negociação dentro de negociations também como uma só, como uma fonte. Uhum. Vários pontos da esteira podem ler o mesmo dado. Fala, Gabi.

**Gabriela Marques:** Só para ver se eu entendi, a primeira versão do top dentro dessa plataforma, ele vai ser só adjetivo.

**Ana Lucia:** Não, não é que o top, eu falei top porque assim, vamos usar as mesmas coisas, etc.

  
  

### **00:24:50**

  

**Gabriela Marques:** Uhum.

**Ana Lucia:** Mas o top ele ainda não tá entrando negociform. a gente fez antes, né, de desenhar Negociation Platform,

**Gabriela Marques:** Uhum.

**Ana Lucia:** tá naquela estrutura toda nova, só vai ficar faltando essa etapa de negciation platform.

**Gabriela Marques:** Tá bom.

**Ana Lucia:** Quando a gente for tombar o top para cá, aí a gente já tem que sair com os dois topapsos, porque o aditivo é quase nada, tá? Aqui é só a a reestruturação da negociação mesmo, porque eu sei que tem um desejo muito grande da gente fazer reestruturações estilo top, sem troco, né, nessas operações pra gente ter mais flexibilidade, principalmente com os adimplantes, etc. Mas na V1 a gente só vai tratar de na adimples, a gente vai tratar de uma operação que é extensão de prazo. Então o aditivo ele atende a nesse momento, tá? Aí aqui eu explico um pouco, eu não, né? O cloud explica um pouco como é que cada coisa funciona. Aí o primeiro caso de uso sem extensão de praça, depois eu só precisava validar com vocês já esses dados, mas porque a gente começa por ela.

  
  

### **00:25:55**

  

**Ana Lucia:** E aí eu fui puxando isso aqui, que o estudo do agente de IA na faixa de 1 a 30 mostrou que o produto funciona, mas trava no alcance e nas regras. Então a gente tem 63.950 atendimentos. onde 8357 eram elegíveis a extensão de prazo, só que só 76 receberam ou pediram a oferta. E disso a gente só teve 24 assinaturas. 83% de quem estendeu o prazo na primeira parcela do novo plano primeira parcela pagou, né? Eh, então a gente acha que é um uma um bom produto de negociação e as regras elas estão fixas no código e mudar a gente consegue mais exige deploy, que é o que a gente tá fazendo nesse momento, né? Tem regras que a gente quer colocar aí.

**Thiago Goncalves:** Provavelmente a gente não vai nem explorar isso para não dar margem para não funcionar.

**Ana Lucia:** Sim, mas sim. E aí é só importante, né? 63.000 atendimentos, né? Então, ah,

**Thiago Goncalves:** A gente foram 63.000 CPFs não.

**Ana Lucia:** conversas. Uhum. Né?

  
  

### **00:26:56**

  

**Ana Lucia:** É, eu acho que a gente pode tirar os atendimentos que pode gerar ruído. Eu também acho. Ó, 8357 atendimentos. Pera aí, por tudo isso e tal. Pronto, a gente já corta aqui para não dar, tá bom? Eh,

**Gabriela Marques:** É 8.357 numa base de quanto?

**Ana Lucia:** ah, a de um, falando de 1 a 30, eu tô falando de mais ou menos 25.000 no CPFs, CPFs,

**Gabriela Marques:** Não. Atendimento CPF.

**Ana Lucia:** CPFs aqui. E assim, é importante lembrar que esse foi um teste da extensão feito no mês

**Gabriela Marques:** Eu

**Thiago Goncalves:** No.

**Ana Lucia:** de agosto, se eu não me engano, né? Acho que não foi essa visão, a gente foi chamado de agosto. Pode até confirmar, acho que a gente te mandou essa essa análise.

**Gabriela Marques:** eu Vamos.

**Ana Lucia:** Isso aqui meu code achou nas mensagens toda que a gente tá conversando desse tema. É porque eu tenho quase certeza que esse foi referente ao teste que foi feito na 1:30. Uhum. Da IA em agosto.

  
  

### **00:27:55**

  

**Ana Lucia:** Tá. Tá. É, acho que é só importante. Depois confirma para mim dar uma referência. Eu eu te mando o material e você me confirma os dados, tá bom?

**Gabriela Marques:** Eu posso ter um CPF sendo atendido mais de uma vez?

**Ana Lucia:** Pode, pode.

**Gabriela Marques:** Por que que a gente não fala de CPF ali ao invés de atendimento?

**Ana Lucia:** Aí assim, eu participei de uma conversa que o Zandona puxou essa informação, acho que com o Léo, mas não tá fazendo assim.

**Thiago Goncalves:** Porque assim, na verdade, eh, eu deveria o eh se for um a 30 é É a taxa de conversão que a gente tá no, porque um A30 tá sendo 100% atendido por IA, correto? Pelo menos primeiro atendimento antes de transporte no É no conversacional. Eh,

**Ana Lucia:** Vou até pegar aqui rapidão.

**Thiago Goncalves:** deixa eu bem mais conversão do que

**Ana Lucia:** Parece que eu tenho janela

**Thiago Goncalves:** isso. É porque assim,

**Gabriela Marques:** É porque aqui é atendimento.

**Thiago Goncalves:** eu sei que esse aqui é uma

**Ana Lucia:** pequena, tá?

  
  

### **00:28:57**

  

**Ana Lucia:** É uma janela pequena que ele, eu não sei de quanto tempo ele ele confirmar,

**Thiago Goncalves:** controu aí. É bom

**Ana Lucia:** porque eu sei que foi uma semaninha, 15 dias de teste que foi feito lá pra extensão. Mas qual teste

**Thiago Goncalves:** especificamente o que que o teste queria fazer? que a extensão de prazo, extão de prazo, o cliente queria aceitar a extensão de Ah,

**Ana Lucia:** prazo como negociação.

**Thiago Goncalves:** tá, tá, tá,

**Ana Lucia:** Ah,

**Thiago Goncalves:** tá. Entendeu? Eh, tanto que ele não era nem com a primeira oferta, por exemplo,

**Ana Lucia:** ele só recebia essa oferta caso o cliente identificasse a palavra a caso a IA identificasse a palavra falando: "Olha, parcela está cara ou quero uma extensão". Entendeu? Mas só uma dúvida que eu

**Thiago Goncalves:** que aqui, qual é o problema que a gente quer destacar? A integrabilidade, entregabilidade ou a estratégia? Porque tipo assim, de 80, de 8.000 76 receberam e parece que o problema tá mais em atingir o cliente do que necessariamente em ter feit, mas é por causa das regras.

  
  

### **00:29:49**

  

**Ana Lucia:** por conta da regra, foi isso mesmo. A gente nem tinha regra, por exemplo, né? Tinha muita regra em tec. Então, por exemplo, eu só poderia fazer até eh, a até 30 dias t pago. Tinha algumas regras de técnicas. A gente acabou de mudar mesmo no que tem hoje, hardcoded, a gente acabou de mudar as regras para fazer um novo teste pra gente entender mesmo antes dessa entrega aceitação. Ah, tá. Então,

**Thiago Goncalves:** Não, acho que talvez foi a forma que eu fiquei confuso na minha cabeça, porque para mim não pareceu que era de 8000 legíveis, só elegíveis, só 76 acabou por causa de uma regra. Me pareceu que só 76 receberam a comunicação que eles poderiam ter a extensão de prazo. Mas é, é isso. Mas é porque recebeu por conta da conversa, né?

**Ana Lucia:** que foi colocado no prompt da IA, por exemplo, que a extensão ela só seria ofertada E aí acho que tá até no material, só seria ofertada caso ela capturasse o cliente falando parcela está alta ou aí ofertasse uma extensão ali como última, como a última opção e ele falasse: "OK, então assim, ela não tava implícita dentro da negociação, entendeu? para esse teste aqui.

  
  

### **00:31:01**

  

**Ana Lucia:** Então não eu não entendi.

**Thiago Goncalves:** O que que a gente tá querendo resolver? Não, que a gente tá tentando resolver.

**Ana Lucia:** É que a gente já viu que quando a gente consegue dar pro cliente uma extensão de prazo, ela performa melhor do que os outros produtos de negociação que a gente tem hoje. Sim. Hoje 70% do das negociações que a gente faz, o cliente fica na implant em até 3 meses de novo. Ou seja, nosso produto de negociação não tá funcionando pro cliente. Ah, entendi. A gente não tem extensão de prazo,

**Thiago Goncalves:** com a possibilidade de e acima de 30 dias,

**Ana Lucia:** então não tem dificuldade ou

**Thiago Goncalves:** o percentual de cliente que

**Ana Lucia:** fala que a parcela tá tá alta para ele é muito muito grande. E eu não consigo fazer porque todas as minhas reneg só aumenta a parcela do cliente. Uhum. Eu não tenho nenhuma que alivie a parcela dele. É, então eu não sei se eu levaria.

**Thiago Goncalves:** dado nessa maneira assim, porque me parece até que a gente possa tá dando um destaque para um outro, não sei se é um outro problema na verdade, mas só que o Sérgio, lembra que o Sérgio

  
  

### **00:31:57**

  

**Ana Lucia:** Bateu muito para saber os números do teste no último imperson. E aí os meninos falaram Lucas e o e o Zandoná. Ah, é que acabou de colocar para rodar. A gente ainda tem que lembrar no último a gente

**Thiago Goncalves:** Aqui Perf.

**Ana Lucia:** faz aí, vê se você consegue um pouco dessa informação. Aí a gente valida o que que a gente põe aqui ou não é até para não gerar, né, algum é muito ruído,

**Thiago Goncalves:** Eu

**Gabriela Marques:** Ô,

**Ana Lucia:** mas assim pode ser uma coisa que pode ser tocada porque a gente falou muito do no último papo sobre

**Gabriela Marques:** masculpa,

**Ana Lucia:** isso.

**Gabriela Marques:** mas aí uma dúvida. Se a gente tá falando aqui que o problema é regra, o que que eu não ofereço pro cliente?

**Ana Lucia:** Uhum.

**Gabriela Marques:** por para uma questão de regra, precisa ter essa plataforma de negociação.

**Ana Lucia:** Não, não, não, não. Vamos lá, gente, só para voltar. Ó, é por isso que é bom testar. Eu acho que eu

**Thiago Goncalves:** tem, mas assim, se vocês achar que isso não é o problema, os questionamento que eu tô fazendo, passem aí pro próximo tópico.

  
  

### **00:32:55**

  

**Gabriela Marques:** É.

**Thiago Goncalves:** Eu posso assim,

**Ana Lucia:** vamos só Kom.

**Thiago Goncalves:** só vou

**Ana Lucia:** falar algumas coisas. A visão de gestão de portfólio e a e a modernização das negociações são temas que vão andar a ponto. E aí vamos começar por onde? Vamos começar pela extensão de prazo, porque a gente viu que tem esses ganhos aí em começar pela extensão de prazo. A gente aqui embaixo eu coloco, a gente não tá parado enquanto a gente tá modernizando a arquitetura e colocando a extensão de prazo como o primeiro produto de negociação nessa nova arquitetura. No paralelo, a gente tá alterando as regras hardcoded, que também a gente falou na agenda com Sérgio que a gente faria isso, né? E aí, outra coisa que eu ia ver com você, se até amanhã, final do dia, começo da quarta, a gente tem algum número que maturou. Sei que ligou hoje, né? Ligou hoje. Ligou hoje. Na verdade, eu vou e eu vou divulgar para operação amanhã de manhã. É, eu acho que a gente não vai ter insumo ainda aqui, né?

  
  

### **00:33:56**

  

**Ana Lucia:** Difícil. É, mas eu acho que aí a gente leva aqui atualizou na sexta, no fim do dia e eu fiz um teste e alguns casos deu muito bom e ela atualizou hoje. Mas eu vou pensar dado as provocações aqui no que que é real entender um pouquinho

**Thiago Goncalves:** assim,

**Ana Lucia:** melhor

**Thiago Goncalves:** talvez é, e eu não conheço nem nos produtos que nós temos. Eu gostei quando você falou assim: "Ah, quais são os produtos de negociação que a gente tem?" P a Ia

**Ana Lucia:** quase não. E para mim é aquelas estratégias que a gente tava falando,

**Thiago Goncalves:** vai falar estratégia A, B e C. Mas a gente tá falando disso, eu achei que as estratégias já existiam. Eu não sabia que elas não existiam.

**Ana Lucia:** eh, existe noit bem.

**Thiago Goncalves:** Não existe aquela parte seja mais

**Ana Lucia:** É, exatamente. Então, talvez a

**Thiago Goncalves:** de destacar isso, né? Tipo, pô, a gente tem as estratégias que nós temos são as as X. Eu não sei se isso tá claro pro Sérgio, mas se tiver só não tá claro para mim, não, não precisa colocar.

  
  

### **00:34:50**

  

**Thiago Goncalves:** Mas tipo, a gente tem, sei lá, três, quatro, cinco estratégias produtos de de negociação, de negociação, tá? Eh, e não sei se esse é o principal gargalo, mas pelo que o Jan tá me falando, é um dos principais gargalos. A gente precisa melhorar os produtos de negociação. Uhum. E além de parece melhorar os produtos de negociação, tem esse esse ponto que você falou de dar mais autonomia pra área criar novos produtos. de de Então, me parece que o Gargalo tá nessas duas vertentes que aí a ideia do que a plataforma de negociação vai resolver, correto? Meu entendimento agora, agora eu entendi de fato os problemas. Agora tô pensando muito bem como amarrar, porque quando entra na parte de renovação com Sérgio. Ah,

**Ana Lucia:** É uma tristeza. Ó, já apanhei algumas monfas por conta disso. A Gabi tá até rezando.

**Thiago Goncalves:** já apanhei com ele na no em algum.

**Gabriela Marques:** Eu

**Ana Lucia:** Uma agenda desse tema que eu não apanho. Então assim, ó, tá aqui, tá aqui,

**Gabriela Marques:** é,

  
  

### **00:35:49**

  

**Ana Lucia:** tá aqui. Extensão. Vamos testar. Ligou o dia? Eu não sei se valem é,

**Gabriela Marques:** eu acho que vale Eu

**Ana Lucia:** mas é, pode ser Só

**Thiago Goncalves:** entendimento, como vocês estão discutindo esse assunto direto com ele, para mim, ainda não tava claro, tipo, esse tipo, esse problema é fundamental, mas agora eu entendi qual é o problema da nossa pública.

**Ana Lucia:** Lucas, pra gente ver o que que a gente leva sobre o case de extensão de prazo para levar informação suficiente,

**Gabriela Marques:** acho que de repente de repente Nalu,

**Ana Lucia:** mas não tá.

**Thiago Goncalves:** Так.

**Gabriela Marques:** amarrar bem a introdução da reunião,

**Ana Lucia:** Uhum.

**Gabriela Marques:** sabe? Tipo, qual que é o objetivo?

**Ana Lucia:** Porque estamos aqui.

**Gabriela Marques:** Isso porque estamos aqui, aí você a gente lá, né? Não, você dá todo histórico, isso pá. E delimitar muito bem o que vai ser discutido e o que não vai. Por exemplo,

**Ana Lucia:** Uhum.

**Gabriela Marques:** o Sérgio vê esses esses diagramas aqui, Sérgio, nós não vamos entrar no mérito em como a gente vai fazer, tá?

  
  

### **00:36:41**

  

**Ana Lucia:** É fúltima,

**Gabriela Marques:** aqui só para ilustrar que vai ser feito.

**Ana Lucia:** meu. Vocês não t noção, Gabi. O Sérgio cismou em perguntar. Acho que a gente ficou 20 minutos falando de segment.

**Gabriela Marques:** Eu não tava.

**Ana Lucia:** 30 minutos.

**Gabriela Marques:** É, então ele ele é,

**Thiago Goncalves:** Não, porque ele cismou Nossa,

**Gabriela Marques:** então vale a pena talvez trazer isso.

**Thiago Goncalves:** segue ment.

**Ana Lucia:** Ia ser a fonte da gente saber tudo do histórico daquele cliente. Tá, tá, tá tentando uma discussão lá.

**Gabriela Marques:** Imagina.

**Thiago Goncalves:** E e aí a reunião que era uma seja um

**Ana Lucia:** Hora levou 1 hora e meia, mas eu mas eu gostei, tá? Talvez isso

**Thiago Goncalves:** sinal que a gente realmente nessa introdução lá da última vez não não deu.

**Ana Lucia:** eu dei, eu falei, não vamos falar de solução. Ah, não é, você falou isso, eu deixei bem explícito. Não vamos falar de solução. Isso aqui é uma validação de um mapa mental. Não adiantou de nada. A sol a gente não vai se prender a solução agora.

  
  

### **00:37:36**

  

**Ana Lucia:** Tá, tá, tá. Não adiantou de p\*\*\*\* nenhuma. Não, mas é

**Thiago Goncalves:** Eh, mas eu acho que para mim não tinha ficado ainda claro o problema especificamente. Nem acho que foi por causa da falta da sua explicação. Talvez eu que não tô mais.

**Ana Lucia:** vamos lá,

**Thiago Goncalves:** Tem muitas coisas

**Ana Lucia:** só para todo mundo ficar na mesma página. Existe um tema de negócio mais o Sérgio tá tentando resolver chamado gestão de portfólio. Que é isso? E eu fui por causa,

**Thiago Goncalves:** disso. Exato. É o, a gente já

**Ana Lucia:** tem o cliente aqui dentro com algum produto, como a gente coloca inteligência aqui na acreditar top, crossell, os melhores produtos de negociação, resolver a vida dele, tudo isso é gestão de portfólio e também é uma forma da gente aumentar o nosso portfólio sem aumentar CAC. Uhum. Porque o cliente já tá aqui dentro. Beleza? Isso é uma coisa. E aí, sabendo que isso dentro da Acreditas é um buraco, nunca nem lá de negócio assim foi tipo, ah, você está designado para essa função.

  
  

### **00:38:42**

  

**Ana Lucia:** Sempre que foi uma coisa meio distribuída, ele começou a organizar o rolê ali, aí calhou pro Zandonar, né? Zandonar é você ser a pessoa responsável, qualquer coisa de gestão de portfólio tá contigo. Mas porque o Vinho não tá envolvido?

**Thiago Goncalves:** Porque o Vini parece que tá com bom,

**Ana Lucia:** Eu

**Thiago Goncalves:** tem Mm. relativamente parecido. Não tem a menor ideia porque eu

**Ana Lucia:** tô muito distante do vídeo, não sei não, porque é o que a gente fica falando também. A gente tem que

**Thiago Goncalves:** nosso portfólio, eu falo de saber para reduzir o KC, não sei o quê, é a mesma coisa. E aí todas as discussões lá do porque a Braz vai resolver todos os problemas é tipo em cima dessa.

**Gabriela Marques:** Ка.

**Thiago Goncalves:** Não,

**Gabriela Marques:** M.

**Thiago Goncalves:** mas eu acho que a parte do Vin com a Brazin

**Ana Lucia:** etc. É uma ponta, mas não é a inteligência, não é, não é o Vini que vai determinar quais são os produtos. Tentando falar, faz 20.

**Thiago Goncalves:** semanas eles que não é o que vai resolver o problema dele, entendeu?

  
  

### **00:39:37**

  

**Thiago Goncalves:** Bom, sei lá, mas isso é uma coisa.

**Ana Lucia:** Beleza? Guarda essa informação. No paralelo, a gente já tinha times com projetos andando de modernização de collections e de estruturação, reestruturação que já reescreveram top para tá ajustando coisas, tá nesse vai não vai que nem lá o fortil, beleza? e que já tinha uma segunda etapa que era a modernização das negociações, já com mindset de que a gente ia fazer uma plataforma para adentes e na implementes, porque a gente vem discutindo isso desde ano passado já com o Sérgio, né, que na verdade a gente não é collections, a gente é gestão de portfólio, né? Então é tudo esse rolê mais de carteira. É, e no meio disso tudo veio um rolê assim, uma agenda definindo quem são as pessoas da gestão do portfólio na acreditas. Tá tá tá tá tá e de arquitetura pra gente fazer essas coisas acontecerem. Aí o que eu estou quebrando? Estou quebrando em duas coisas. Uma coisa que é a V1 já era meio que a gente tinha mapeado com o time extensão de prazo, né?

  
  

### **00:40:46**

  

**Ana Lucia:** A gente não era um pedido antigo inclusive e a gente não tinha falado assim o produto de negociação vai ser esse, mas a arquitetura já era mais ou menos isso aqui que a gente desenhou, beleza? independente dessa dessa discussão aqui de gestão de portfólio, agora tem um tubi que vai amadurecendo, que é o outro desenho aqui, que aí começa a envolver muito mais coisa do que a gente estava imaginando. Que que eu coloquei aqui nessa visão tib da gestão do portfólio, a gente tem eh chat deptinar, por exemplo, como canal de entrada, que eu sei que isso aqui o Sérgio vai encher o saco para perguntar. Eu coloquei um MCP Creditas aqui, Thiago. Aí preciso da sua ajuda aqui. Porque que que eu vi? Como é que o PicPay tá conectado? E eu coloquei um anexo no final para justificar, porque eu sei que todo mundo vai falar assim: "Ah, tem que plugar esses caras com os agentes". O PicPay nesse momento tá plugado via MCP. Não, mas é é isso mesmo.

**Thiago Goncalves:** a arquitetura que a gente tá fazendo,

  
  

### **00:41:44**

  

**Ana Lucia:** M.

**Thiago Goncalves:** inclusive é o que a gente tá submetendo pro pro GPT e pro Gemini. pode ser pros agentes pessoais também como MUSI, é através do MCP, não é através do nosso nossos agentes. É isso mesmo. Essa é a conexão. Pode ser que em algum momento possa ser que tenha uma conexão direta com algum agente especializado. Uhum. Mas na prática é através dos M. Porque hoje não tem nada sem

**Ana Lucia:** feito de negociação e de alteração, né? Pelo que eu vi, tudo que tá sendo feito feito até agora é consulta. É. E no o nosso case que

**Thiago Goncalves:** a gente tá submetendo para eles é para fazer uma simulação fria, inclusive, porque a gente inclusive não tem comosc

**Ana Lucia:** indicação

**Thiago Goncalves:** pra gente tirar isso do papel. Então, em nenhuma dessas plataformas a gente consegue fazer ou compartilhar informação de enviar dados sobre o cliente ou coletar dados sensíveis sobre o cliente, porque para isso a gente precisa de um método de autenticação ALF 2. Só depois disso a gente vai conseguir, por exemplo, conectar esse MCP com a parte de negociação, sabe, pro cliente consultar só do devedor e afins, que porta.

  
  

### **00:43:00**

  

**Thiago Goncalves:** E aí deveria

**Ana Lucia:** conectar no MCP da Negociation Platform para chegar. Só que a arquitetura que a gente tá discutindo é

**Thiago Goncalves:** justamente essa, tá? É um MCP padrão de

**Ana Lucia:** posição Uhum. para externo conectado com

**Thiago Goncalves:** uns NMCPs por dos domínios créditas. Ó, tá vendo? tava conect

**Ana Lucia:** tá, deixa. Eh, outra coisa que muda aqui nos canais web CRMP, eu coloquei uma setinha para API, que aí a gente tá falando de minha experiência tradicional e também uma setinha para esse agente generalista que eu já vou explicar o que que ele é, tá? Eh, por quê? Porque todos esses canais eles poderiam ter duas versões. Eles poderiam ter uma versão tradicional de uso e uma versão que você entra e começa a conversar com um agentezinho lá, né? Num independente da função dele. Independente, porque aí o que que muda? A gente cria aqui que eu já tinha falado com o Thiago, um agente generalista. E aí eu vou explicar pro Sérgio que é esse agente generalista.

  
  

### **00:44:07**

  

**Thiago Goncalves:** essa discussão.

**Ana Lucia:** Muito cuidado com essa

**Thiago Goncalves:** Você pode perder a discussão quando você falar generalista nessa porque ele perguntar do

**Ana Lucia:** lance da segment e eu vou conectar com isso aqui embaixo. Ah, não. da segment. Eu acho que tá

**Thiago Goncalves:** Eu eu tô falando se você eu acho que a discussão do agente de como vai ser se um agente generalista que vai filtrar todas as mensagens e vai

**Ana Lucia:** Так.

**Thiago Goncalves:** direcionar isso para outros Gentes, eu acho que pode dar

**Ana Lucia:** Eu

**Thiago Goncalves:** algum nível de discussão que você não queira entrar, porque eu acho que is pouco relacionado com a parte do cap do Sent, não? Ou tá bastante? Eu acho que tá bom.

**Ana Lucia:** acho que tá bastante, porque quem que vai ler o snapshot? Yeah. agentes pode ler porque

**Thiago Goncalves:** Na verdade, eu tenho uma memória, eu tenho uma memória transversal. Já vou, já vou.

**Ana Lucia:** tá vou falar aqui o lance da segment tal eu explico mais embaixo. Eh, mas

  
  

### **00:45:15**

  

**Thiago Goncalves:** caindo aqui. Tem um ponto que é o que a gente discutiu que tem uma tem uma inteligência de de eh eu acho que tem até um outro termo que a gente utiliza que é um agent holter mais ou menos, né? que é um agente que às vezes recebe um e só uma porta de entrada entrada e

**Ana Lucia:** porta de entrar.

**Thiago Goncalves:** joga isso pros agentes especialista quando ele não sabe que no final praticamente é o agente de CX, né? Consulta agentes especialistas dentro do É porque assim quando é o Outbald, né, eu o meu o meu agente da intenção que eu tenho é o meu agente que vai entrar em contato com o cliente. Uhum. Então, se é o agente de seio, se é o agente de cobrança e afins, ele que vai falar. Agora, o agente que vai receber o embalde, ele precisa entender a intenção do cliente. Uhum. E delegar essa intenção para qualquer outro agente. Isso acontece mais no canal de CX, é um pouco mais raro de de acontecer.

  
  

### **00:46:23**

  

**Thiago Goncalves:** Então, esse agente generalista que manda para outros agentes, na prática, ele seria o agente de de CX. Agora tem um agente que aí eu acho que seria mais interessante se você quiser trazer esse mérito de discussão que é o aquele agente banqueiro, um agente por cliente, que é o agente que sabe o cliente mesmo, né? Que sabe o que o cliente quer, qual eu tenho que acionar, cadê? Esse esse é o que faz bastante sentido, que é o que a gente tava falando, que talvez você colocou como, mas eu tô falando mais se você quer entrar no mérito dessas discussões dos agentes, porque qualquer discussão de agente dá pano paraa manga às vezes sem necessidade. Mas dá não, mas eu vou fazer o quê?

**Ana Lucia:** Muito bom. Vou arrancar e aí eu vou ah aquela discussão sobre como os agentes vão ter o histórico do cliente, etc. Memória transversal. Eu vou trazer embaixo e aí eu falo aí a gente entra. Porque colocar tudo num desenho não dá, gente. É muita caixinha e fica muito poluído.

  
  

### **00:47:28**

  

**Ana Lucia:** Aí eu vou tirar horas vai ter essa reunião. É, enfim, eu vou tirar esse agente generalista e vou deixar só a gente já tirou agora. E aí, Ti, se você puder só depois revisitar esse desenho, porque eu peguei com base naquela agenda que a gente teve pro Ricardo, qual coisa precisa alterar? Na verdade, na verdade acho M.

**Thiago Goncalves:** nem ten uma uma visão. Eu tenho uma dúvida que é sobre esse desenho e para mim tá muito claro. como a gente vai resolver na camada do agente. Uhum. Porque vai ser muito voltado pra memória transversal e a visão 360 que a gente vai conseguir construir.

**Ana Lucia:** através de todos os eventos que já são gerados e afins.

**Thiago Goncalves:** Uhum. A gente vai unificar via eventos padrões que vão ser ou enviados pro Cafca ou que já tão já tão lá. Uhum. A minha dúvida ainda é na exposição desse dado para quem não é cliente, para pro não agente, que é, por exemplo, sei lá, para um atendimento humano, que foi uma das coisas que a gente tinha discutido lá.

  
  

### **00:48:41**

  

**Thiago Goncalves:** Mas por que você não

**Ana Lucia:** Ah, ela tá sendo contaminada pelo boss. Le boss. Mas por que que um agente não pode eh, como é que fala? Popular uma interface de um de um atendente, por exemplo? Ele pode, eu

**Thiago Goncalves:** posso pegar essa memória transversal que vai ser compartilhada e crio uma versão resumida e coloco lá no flex ou coloco em qualquer coisa, que é inclusive o conceito de resumo das memórias transversais. Uhum. Eh,

**Ana Lucia:** pode ser.

**Thiago Goncalves:** eu ainda tenho um pouco de dúvida do do fluxo, mas não não tenho todas as dúvidas, né?

**Ana Lucia:** Sei só tem alguns.

**Thiago Goncalves:** Mas eu tenho só dúvida,

**Ana Lucia:** Pode ser, pode ser. depois

**Thiago Goncalves:** tipo assim, é porque a minha principal dúvida é o C também quer ter acionáveis com esse com esse ponto na minha percepção. Uhum. Então paraa criação de campanhas, para n e outras coisas aqui vai ser uma questão mais a memória em si, ela é voltada pro agente e não para um CRM.

  
  

### **00:49:55**

  

**Thiago Goncalves:** Eu ainda sinto que ele tem aquela aquele desejo de ter um CRM tipo sales force que tem todo o histórico e vida do cliente, entendeu? Completo, né? É, exatamente. Você, a gente, se a gente padronizar todos os eventos, né, tipo assim, mapeia todas as jornadas e afins, vejo todos os eventos que já existem. Eu consigo consolidar isso, seja viagentes na memória e assim, mas eu também consigo consolidar isso no portal de operações, por exemplo. Uhum. Não é uma agora não deve ser um bicho de de sete cabeças. A dificuldade vai tá em garantir a qualidade de todos esses eventos. Uhum. E fazer entender qual o evento é mais relevante ou não e afins de tomar decisão em cima desses eventos que são emitidos. Eh, o meu ponto, a a dúvida também é esse desejo dele de ter esse acionável e essa visão meio que para tomada de decisão de marketing, de o que back. que a gente pode fazer sobre aquele cliente e enfim, eu sempre sinto que ele também tem esse desejo, mas não sei se é um sentimento meu porque para mim tá muito claro, é que para mim Ah.

  
  

### **00:51:12**

  

**Ana Lucia:** A a nossa plataforma, é que você tá vendo aí, né? A nossa plataforma geral critas, ela meio que deveria sair crescendo coisas. Aqui embaixo tem a Negociation Platform. Aí o pessoal das Bills na originação tá criando, como é que é o nome lá, Gabi? Origination. Não, mas eh como é que é? Faz sentido, né? Eh,

**Gabriela Marques:** nas

**Ana Lucia:** sim que é um eh alguma coisa de Long Products. Application. Não, não. É uma camada que você cria um novo produto de empréstimo, meio que assim, usando as coisas. Acho que é L Products alguma coisa. Então assim, na teoria a gente tem na minha cabeça uma evolução, só que eu não vou entrar nesse mérito nessa reunião não, só compartilhando com vocês. Mas na minha cabeça isso aqui é o esqueleto da nossa futura plataforma Creditas. entra só uma uma camada aqui para representar originação que a Luan Products e etc. Mas no final, independente de ser negociação, oferta do primeiro empréstimo, etc.

  
  

### **00:52:25**

  

**Ana Lucia:** Eh, isso que a gente tá vendo não muda essa estrutura. Eu tenho uma oferta que sai de proposal de pricing, eh, acessando sources internas para ver o que eu já tenho, que que eu não tenho desse cliente. A decision hub é a camada de decisão. Eu tenho uma camada de reestruturação que cria aluno application e etc. Falta representar bancarização, outras coisas, mas num cenário geral a gente consegue expandir isso aqui para começar a ter o desenho da arquitetura macro da Creditas no futuro. Na minha cabeça, sabe? Eu acho que não deveria nada ser muito diferente disso, mas isso é voices in my head. Mas é isso, vai ser simples. Eh, parece que nem vai dar discussão. Parece que nem vai dar discussão, né? É, não, mas essa parte aqui de baixo para mim agora tá bem.

**Thiago Goncalves:** Hum. Tá bem resolvido. A minha dúvida ainda é sobre como ele quer ver isso? Como ele quer ver um a gente já vai até até fazer até começa pelo final.

  
  

### **00:53:27**

  

**Thiago Goncalves:** A gente já sabe até como a gente já vai fazer e a gente vai p\*\*\*. Eu vou tentar ver se eu consigo. Ah, mas ainda não tá com dado real, então tá bem ruim. Mas eu posso tentar gerar um exemplo do que a gente vai testar para tá aqui para para demonstrar para ele, porque o o fe fez teste de conectar o cfum

**Ana Lucia:** Kom. No.

**Thiago Goncalves:** transversal. Então o que que a gente vai conseguir pegar? Tudo que for falado com o cliente. em texto, em atendimentos, a gente vai conseguir resumir e trazer pra memória transversal, pra memória do do agente ou memória do que tá fazendo o atendimento pelo domínio e depois passar isso a memória transversal em qualquer camada de texto.

**Ana Lucia:** tipo, ah, WhatsApp, chat, qualquer camada Че?

**Thiago Goncalves:** A gente vai começar com os agentes no canal do WhatsApp, mas a ideia é a gente pegar todas as comunicações e conseguir criar aquela lá. Inclusive, tem a memória que a gente chama de memória episódica. E o que que é a memória episódica?

  
  

### **00:54:32**

  

**Thiago Goncalves:** É assim, ó. Eu mandei um SMS 2 horas pro cliente. Ele abriu SMS. Depois eu mandei um WhatsApp tentando falar para ele eh com ele 3:30. Ele não WhatsApp dele 4

**Ana Lucia:** respondeu. Mandei um WhatsApp, liguei no

**Thiago Goncalves:** horas ele não atendeu. Mandei uma mensagem perguntando qual era o melhor horário para ele falar. Uhum. Ele retornou que liguei 6 horas da tarde,

**Ana Lucia:** Ele pode falar 6 horas da tarde.

**Thiago Goncalves:** ele não atendeu, mas eu liguei 8 horas e ele atendeu.

**Ana Lucia:** E eu consegui fechar o negócio

**Thiago Goncalves:** A memória episódica tem tudo isso aí. Essa memória episódica, que é uma memória de contexto de curto,

**Ana Lucia:** prazo.

**Thiago Goncalves:** ela leva isso para uma memória de longo prazo, que até 360 dias não é tão longo prazo assim. Só que ele leva o racional disso. É isso na memória de longo prazo.

**Ana Lucia:** Ele leva o racional de

**Thiago Goncalves:** Ele fala: "O cliente tem maior probabilidade de atender 8 horas da noite para

  
  

### **00:55:30**

  

**Ana Lucia:** a gente fechou e a gente visou estratégia tal. Eh,

**Thiago Goncalves:** é para isso. Ele leva isso pro para de longo prazo e a gente vai disponibilizar um mecanismo para cada área conseguir fazer esse tipo de verão de memória. E aí a gente vai, os times de de factor vão implementar isso e todas as outras

**Ana Lucia:** vai implementar via communication.

**Thiago Goncalves:** comunicações é

**Ana Lucia:** gente ter criar um coisa

**Thiago Goncalves:** grande. Só que além do das conversas, existe todas as informações que vão acontecendo com o cliente ao longo da jornada. E aí a gente deixou um mecanismo da qual a gente pega os eventos que já existem e faz um dumping via.

**Ana Lucia:** também para memória.

**Thiago Goncalves:** E aí a memória ligação, por exemplo, não, esse daí já vai tá lá. Mas posso ter, se o cliente atendeu, posso ter os metadados da ligação, o cliente atendeu, não atendeu, na linha,

**Gabriela Marques:** Угу.

**Ana Lucia:** Quanto tempo ele ficou na de coisa?

**Thiago Goncalves:** posso atender Mas um exemplo é posso pegar informações de pricing de quanto que tá o crédito aprovado ou se o crédito deleento falando

  
  

### **00:56:36**

  

**Ana Lucia:** ou pricing, por exemplo, pode emitir um evento, cara,

**Thiago Goncalves:** a tava aprovado e agora ele tem um um crédito aprovado.

**Ana Lucia:** não tá

**Thiago Goncalves:** Posso emitir esse evento,

**Ana Lucia:** evento e receber esse evento lá na plataforma, sabe? Uhum. Ou o cliente entrou na jornada do app, posso pegar um evento lá da CDP e tá lá na e mandar pra memória.

**Gabriela Marques:** Угу.

**Thiago Goncalves:** o primeiro Primeiro passo do MVP vai ser criar a memória conversacional integrada com alguns eventos específicos,

**Ana Lucia:** da jornada.

**Thiago Goncalves:** tanto de back end quanto enderminado momento ou

**Ana Lucia:** Você já vai olhar histórico que a gente já tem dentro de Não,

**Thiago Goncalves:** se e tudo pra

**Ana Lucia:** primeiro vai ser de

**Thiago Goncalves:** frente, né? Aí depois a gente vai precisar pensar em como fazer o histórico e tentar fazer um um enriquecimento. Ó, vou fazer o seguinte.

**Ana Lucia:** gente. Vou começar então o material de trás paraa frente.

**Thiago Goncalves:** Uma

**Ana Lucia:** Eu já vou começar no Tubi, eh, e aí depois se der tempo a gente fala: "Tá, mas segue

  
  

### **00:57:38**

  

**Thiago Goncalves:** bosta. Façam, refaçam.

**Gabriela Marques:** E aí você vai tirar esse negócio do agente, né?

**Thiago Goncalves:** Oi, Gabi.

**Gabriela Marques:** Essa parte do agente você vai cortar

**Ana Lucia:** porque essa parte, essa parte aqui sim,

**Gabriela Marques:** isso.

**Ana Lucia:** esse aqui sim.

**Gabriela Marques:** Isso. Isso aí.

**Ana Lucia:** Mas essa explicação de baixo eu vou manter porque é onde o Sérgio cobrou a gente na

**Gabriela Marques:** Perfeito.

**Ana Lucia:** última sobre segment,

**Gabriela Marques:** Perfeito.

**Ana Lucia:** não segment. Eh, então eu vou deixar o material bastante focado nesse nesse visão de futuro com essa explicação e a explicação aqui sobre a memória dos agentes,

**Gabriela Marques:** Uhum.

**Ana Lucia:** como é que isso funcionaria. Se der tempo, a gente fala: "Tá, mas isso aqui tudo vai demorar um tempo para ficar pronto". Isso a gente não quer dizer que a gente vai ficar aqui parado esperando tudo isso ficar pronto. A gente já tinha projeto X assim assim assim andando e a gente já vai sair com uma versão um prevista até o final desse ano no aplicativo de extensão de prazo, né?

  
  

### **00:58:35**

  

**Ana Lucia:** E aí o desenho é esse. Faz sentido para vocês? Faz.

**Gabriela Marques:** Sim.

**Ana Lucia:** Aí eu inverto porque se der polêmica dá pelo menos dá no TOB e não na V1. E aí eu deixo o time trabalhando na V1, senão a gente não sai do lugar.

**Gabriela Marques:** Não. Beleza.

**Ana Lucia:** Olha,

**Thiago Goncalves:** uma dúvida. Aquela reunião a gente falou: "Pô, aqui era pra gente alinhar o mindset e aí deu 5 minutos, deu um minuto e aí o Sérgio falou: "Não, não estamos com mindset é alinhados". Alinhados.

**Gabriela Marques:** Obrigado.

**Thiago Goncalves:** Aí a minha dúvida é, a gente alinou mindset com ele? A visão. Eu peguei o Ricardo. Falei, Ricardo.

**Ana Lucia:** eu fiz esse material umas coisas. Tô no vácuo até agora. Ah, tá, tá, tá tudo bem.

**Thiago Goncalves:** Eu também tô no socorro. Eu assim é isso que

**Ana Lucia:** Você e o Sérgio esperam. Só que assim, na última reunião eu também tinha compartilhado material com Ricardo, tinha falado: "OK, a gente vê lá na reunião".

  
  

### **00:59:39**

  

**Gabriela Marques:** Ah,

**Ana Lucia:** É,

**Gabriela Marques:** gente, é uma caixinha de surpresas,

**Ana Lucia:** mas acho que aí é Mas

**Gabriela Marques:** tipo,

**Thiago Goncalves:** eh é também,

**Gabriela Marques:** vamos embora.

**Thiago Goncalves:** eu também, mas a minha dúvida era mais tipo, não, acho que não ten dúvida não. Vamos lá. Aí a gente já vai com a V1 e vai tangibilizar melhor para ele e ele já quer dizer,

**Gabriela Marques:** E se o Zandonar puder,

**Thiago Goncalves:** vai noite Deixa eu ver abandonar no

**Gabriela Marques:** eu acho que vale ele ele Yeah. Ele dá uma olhada.

**Ana Lucia:** Tá, o Zandonato tá de férias, por isso já está entre nós. Parteir de amanhã.

**Gabriela Marques:** Ah,

**Ana Lucia:** É, eu ia perguntar se ele tava,

**Gabriela Marques:** mas não vale a pena. Mesmo ele estando de férias, eles ele sabe o que a gente tá falando. Não vale a pena ele olhar e de repente ver se ele tem algum ponto para trazer.

**Ana Lucia:** eu já bati com Zandona na sexta o material, tá?

**Gabriela Marques:** Ah, tá bom.

**Ana Lucia:** Mas a gente tá alinhado,

  
  

### **01:00:18**

  

**Thiago Goncalves:** A gente tava também, a gente também tava na na E a gente estava achando que a gente ia arrasar que tem uma pessoa aqui no partido desse a gente achou Sor

**Ana Lucia:** sabe? Eu fui chata, eu fui chata de fazer reunião diária com com o pessoal para montar esse material a tempo do último.

**Thiago Goncalves:** Eu

**Gabriela Marques:** Cada tá bom.

**Ana Lucia:** Então assim, a gente estava muito alinhado sobre o material, entendeu?

**Gabriela Marques:** Beleza.

**Ana Lucia:** O problema não foi a gente, foi o Big Boss.

**Gabriela Marques:** Não, fechou. Beleza.

**Ana Lucia:** Ah, Thago, só uma dúvida. Eu coloquei aqui de novo no TB, ó, o Control Desk. Ah, então eu eu colocou aí que ele evolui de manual para autônomo, uso histórico do cliente.

**Thiago Goncalves:** acho que se a gente coloca assim inteligência de canal, a gente pode gerar de novo aquela discussão. Bom, não sei. Bom ponto você deixar control desk e falar vai tá de vai tá de manual para automático. Internamente a gente sabe que na verdade vai ser o futuro da inteligência de canal.

  
  

### **01:01:25**

  

**Thiago Goncalves:** É mais tipo assim, pô, será que colocar inteligência de canal isso vai gerar mais ruído na discussão ou deixar o control das 10 que vai gerar mais ruído? para mim é uma decisão do que de onde a gente quer ou não gerar um. Eu vou tentar cutucar o

**Ana Lucia:** O nosso boss aí de novo. Na última sitou contra Sim. Acertou, tô

**Thiago Goncalves:** E passou ele. Mas assim, ó, quer resolver o problema para discutir nessa parte com

**Ana Lucia:** o desenho. Ele tinha umas partes, a gente parou nas duas primeiras linhas do desenho. Ficou uma sugestão.

**Thiago Goncalves:** a sugestão. Se colocar inteligência de canal vai aparecer que uma outra prov. Se você colocar assim, ó, control desk gente vai vender o peixe e vai, pronto, a gente já altera. Pronto,

**Ana Lucia:** Aí a gente fala: "Ah,

**Thiago Goncalves:** tá resolvides que o time faz hoje que a

**Ana Lucia:** é um é uma série de ativ

**Thiago Goncalves:** gente vai fazer tudo assim, não é, não é novidade também nem para ele.

  
  

### **01:02:18**

  

**Thiago Goncalves:** O Fcano vai par, certo?

**Ana Lucia:** inclusive na última monfle o forcan falando:

**Thiago Goncalves:** jogando pode sim.

**Ana Lucia:** "Mas esse contro desk, gente, pode ser um sistema,

**Thiago Goncalves:** A passou é

**Ana Lucia:** pode ser pelo que você

**Thiago Goncalves:** justamente que a gente quer chegar em communication nível de personalização e afim numa visão de usar ferramentas para fazer isso de uma maneira simplificada.

**Ana Lucia:** né? Mas eu já tinha conectado esse control desk aqui com o sources, entendeu? com as fontes ali de dados embaixo. Tomando é tipo assim,

**Thiago Goncalves:** É mais um ponto de onde Yeah. Um desviar o assunto, sabe? O que tiver risco de desviar o assunto, a gente Gabi, você acha que eu deixo essa

**Ana Lucia:** você acha um plataforma aqui ou arranco. Eu eu eu coloquei, mas fiquei na dúvida porque assim, na minha cabeça tá muito claro que vai ser outra plataforma, mas que eu não tenho a menor ideia nesse momento do que que vai ser. E não aprofundamos.

**Gabriela Marques:** Assim, quando a gente

**Ana Lucia:** Eu falei com o Zandonar, eu falei Zandonar, cenas do próximo capítulo.

  
  

### **01:03:25**

  

**Ana Lucia:** Ele falou: "Eu sei porque eu também ainda não me aprofundei nisso." Falei:

**Gabriela Marques:** é,

**Ana Lucia:** "Pois é,

**Gabriela Marques:** então tira, eu acho que vai chegar um momento porque assim, gestão de portfólio é tudo, né? A parte de retomada,

**Ana Lucia:** tá?" É.

**Gabriela Marques:** ela também entra da na gestão de portfólio.

**Ana Lucia:** É. Porque não coloca

**Thiago Goncalves:** Ah, aí vai só de negoci como é que é o termo que você acabou de usar, Gabi? Tá aqui, ó, do lado a reposta.

**Ana Lucia:** plataforma? Não, não.

**Gabriela Marques:** Retomada.

**Ana Lucia:** Você usou outra?

**Gabriela Marques:** Retomada.

**Ana Lucia:** Não.

**Gabriela Marques:** Gestão do portfólio.

**Thiago Goncalves:** Você usou é portfólio plataforma, alguma coisa assim. E aí nas caixinhas você coloca a de plant.

**Gabriela Marques:** Mas vai ser uma plataforma separada, né, Nalu? Ela não tá dentro de negociation, pelo que eu tô entendendo.

**Thiago Goncalves:** É, não vai ser separada.

**Gabriela Marques:** É,

**Thiago Goncalves:** Na prática ela vai ser separada, mas se simplifica a discussão.

**Gabriela Marques:** entendi.

**Thiago Goncalves:** Então vai ser dois repositórios ou duas infraestruturas,

  
  

### **01:04:19**

  

**Gabriela Marques:** É,

**Thiago Goncalves:** sendo bem honesto.

**Gabriela Marques:** acho é, de repente é uma boa ideia.

**Thiago Goncalves:** É,

**Ana Lucia:** Ótimo.

**Thiago Goncalves:** eu acho menos negocia,

**Gabriela Marques:** Coloca plata eh por isso.

**Ana Lucia:** Quanto menos quanto

**Thiago Goncalves:** quanto menos ponto de atrito tiver, melhor. Aí chega lá e fala: "Aí só tenho que eu falo vai ser separado é

**Ana Lucia:** mais repos

**Thiago Goncalves:** uma plataforma diferente".

**Gabriela Marques:** É isso.

**Thiago Goncalves:** Aí eu vou olhar pra cara de vocês.

**Ana Lucia:** faz assim de Exatamente. Exatamente.

**Thiago Goncalves:** Não sabe que eu é, enfim,

**Gabriela Marques:** É. Aí aí eu acho que você só arruma o textinho ali,

**Ana Lucia:** Fala,

**Gabriela Marques:** né? Ó, negocia,

**Ana Lucia:** tem que mudar um monte de coisa.

**Gabriela Marques:** simula e registre.

**Ana Lucia:** É só uma dúvida.

**Gabriela Marques:** Aí você coloca retomada.

**Ana Lucia:** OK.

**Gabriela Marques:** O quê?

**Thiago Goncalves:** mas eh tem a parte de gestão de adiplente e na admente é cobrança basicamente. E a diplente é a diplente.

**Ana Lucia:** e ofertat picrossel e também negociações para evitar que cliente fique na implante.

  
  

### **01:05:14**

  

**Ana Lucia:** Então, ofertar um pulo a parcela que hoje a gente não tem essa possibilidade de ofertar um pulo a parcela pro cliente adimplente para evitar porque

**Gabriela Marques:** E a parte de adinentity, por exemplo, se o cliente quiser antecipar uma parcela, isso faz parte da gestão do portfólio também,

**Ana Lucia:** sim, sim.

**Gabriela Marques:** entendeu? Quero quitar meu contrato,

**Ana Lucia:** Eh,

**Gabriela Marques:** quero alterar minha data de vencimento. Então tem os adimplentes e os inadimplentes. Tudo depois que o dinheiro caiu na conta dele é gestão de portfólio.

**Ana Lucia:** era bem o nosso preventivo, né? que acho que hoje a gente negligencia um pouco. Então, na verdade, tudo M.

**Thiago Goncalves:** que é originação é first low definição queudo e tudo vai virar depois gestão de portfólio.

**Gabriela Marques:** Sim.

**Thiago Goncalves:** Isso. Papo inclusive sai também questão de portfólio.

**Ana Lucia:** Aí repeat.

**Thiago Goncalves:** É, então eu vejo o Vin aqui sendo importante para essa discussão. Você dá um toque no Ricardo.

**Ana Lucia:** Ai, mas eu não traria

**Thiago Goncalves:** Eu vi nessa Não, não nessa semana.

  
  

### **01:06:16**

  

**Thiago Goncalves:** Depois passou essa semana. Depois eu Aí você dá um uma colada.

**Ana Lucia:** Ricardo. Pô, Ricardo, a gente tá naquela conversa e tal, eu tô ali, tô aqui. Será que tá? É porque

**Thiago Goncalves:** Eh, precisa casar essa, como você tem o contexto lá, essa visão aqui com porque em tese eles que vão ser o dono desse negócio,

**Gabriela Marques:** Acho que o Vini talvez é o Vini talvez mais para

**Thiago Goncalves:** só é que ele tá com estratégia de Grof.

**Gabriela Marques:** adimplente do que inadinente, né?

**Ana Lucia:** Угуm.

**Thiago Goncalves:** Sim. É, eu adoro a ideia. Vai simplificar muito, provavelmente vai melhorar muito a vida dele que deles que são os os principais problemas que eles trouxeram. Para mim tá mais muito menos relacionado com comunicação e muito mais relacionado com saber as informações necessárias para otimizar a minha base de Agora Crossell

**Ana Lucia:** É, só para explicaris, é a inteligência de identificar que a gente tem uma propensão de fazer um crossel, mas não que vai executar o crossel. Perfeito. Só que do do

  
  

### **01:07:21**

  

**Thiago Goncalves:** tem que ir lá para BU para fazer É, exatamente, exatamente bastante é

**Ana Lucia:** produto, mas por exemplo, uma das coisas que eles trazem

**Thiago Goncalves:** não consegue ter reaproveitamento da informação. É como se o cliente tivesse entrando na jornada de novo, mas e saber o que tem que resolver?

**Ana Lucia:** isso a gente não consegue resolver por aqui. Isso a gente resolve quando a BU identificar que tá que trata-se de um cliente que já existe e reaproveitar os dados que já estão aqui.

**Gabriela Marques:** Что?

**Ana Lucia:** Isso aqui não a gente não vai resolver, tá? Aqui a gente resolveria quase o

**Thiago Goncalves:** o qual é o melhor próximo produto para aquele cliente, OK? E a execution

**Ana Lucia:** então de top e de negociação. Eu vou ainda me expodi um dia. É, mas é que assim tem muita coisa que agora com as plataformas que a gente tá fazendo para auto home, etc. A ideia é que cada componente tem o seu próprio mecanismo de reaproveitamento de dados. Então, por exemplo, o cliente ele entra numa jornada, ele já fez a biometria um dia, tem uma parametrização de por quanto tempo aquela biometria pode ser reaproveitada e não precisa pedir de novo biometria para esse cliente.

  
  

### **01:08:34**

  

**Ana Lucia:** E aí o próprio componente de biometria,

**Gabriela Marques:** Sì.

**Ana Lucia:** ele manda uma mensagem paraa Bu falando: "Pode me pular, você já tem uma biometria para reutilizar, tomar aqui o ID, tá?" Então, eh, essa questão do reproveitamento dos dados tá muito mais com as plataformas de core components, a dependência e as BUUS usarem essas plataformas. O que que com isso aqui? Não, mas é aqui uma das ter

**Thiago Goncalves:** também lá da Braz que a Braz tá criando um produto que não existiu ainda. Uhum. Que é de Next Best Offer. Nem me fala mais desse next. Que é uma do Vini lá

**Ana Lucia:** uma das apóster.

**Thiago Goncalves:** com com a migração para eles, por exemplo, para ter informação e tudo mais. Não sei se vai lembrar que

**Ana Lucia:** naquela agenda lá. É,

**Thiago Goncalves:** eu não lembro.

**Ana Lucia:** eu não lembrava material dis eu tava eu

**Thiago Goncalves:** É que eu comecei um Ah, eu tava eu tava cima disso, eu tava remoto, né? que tava lado. É verdade.

  
  

### **01:09:38**

  

**Thiago Goncalves:** Então assim, eu comecei no material.

**Ana Lucia:** que o motor de inteligência ia ter o next best offer com de acordo com NPV que a gente usa modelos e n e foi aí que eu sai daí, entendeu? Beleza. É, tetra. Eh, vai ser uma m\*\*\*\*, mas conto com vocês para me darem apoio moral.

**Gabriela Marques:** Isso.

**Ana Lucia:** Acho que não vai ser uma m\*\*\*\* não.

**Gabriela Marques:** Estaremos lá.

**Ana Lucia:** A primeira

**Thiago Goncalves:** Foi uma m\*\*\*\*, mas não foi uma m\*\*\*\*

**Gabriela Marques:** Acho que não vai ser boa.

**Thiago Goncalves:** por culpa sua ou por culpa do material. Tá aí, cara. O material tava bom para caramba. Sendo bem honesto, eu falei: "p\*\*\*, vai ser sucesso." Olha que legal que a gente fez. Gabi, eu coloquei.

**Ana Lucia:** coloquei narração para narrar o case em cima do desenho da arquitetura. O cliente de Topap chegando, acreditas com a vozinha assim, sabe?

**Thiago Goncalves:** Agora eu vou mostrar que eu sou builder.

**Ana Lucia:** Agora

**Thiago Goncalves:** Olha só,

**Gabriela Marques:** Ela usou todas as ferramentas.

**Thiago Goncalves:** até uma narração do

**Ana Lucia:** cases não passei do segunda linha ali, ó. Mas travando uma discussão tão

**Thiago Goncalves:** top,

**Gabriela Marques:** Não vai ser bom,

**Thiago Goncalves:** mas eu acho que vai ser bem melhor essa por causa disso.

**Gabriela Marques:** vai ser bom.

**Thiago Goncalves:** Acho que já vamos avançar, já vamos trazer resposta. Eu vou mexer de novo no material.

**Ana Lucia:** e se acho que Deus quiser. Obrigada pelo tempo de vocês. Beijos.

**Gabriela Marques:** Valeu, beijinhos. M.

**Thiago Goncalves:** Sei lá, cara, as últimas discussões assim

  
  

### **A transcrição foi encerrada após 01:11:03**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
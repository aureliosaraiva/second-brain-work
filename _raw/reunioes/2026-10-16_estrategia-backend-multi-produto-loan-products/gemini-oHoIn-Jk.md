# **ð Observações**  

 out. 16, 2026

## **Estratégia backend multi produto (loan-products)**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Core Components - Orchestration](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com)

Anexos [Estratégia backend multi produto (loan-products)](https://calendar.google.com/calendar/event?eid=MmVmc3VtZHB1cm04Nmtzc2sxbGZzdGY1ajYgcmVuYXRvLmZpbGlwcGVsbGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?usp=drive_web&tab=t.8begfrodiw7n) 

  
  

### **Resumo**

Arquitetura e migração de componentes centrais para multiproduto via Luan Products.  
  
**Migração para Luan Products**  
Migração do AutoActions para Luan Products com reaproveitamento de 80 porcento do código.  
  
**Estratégia de Rollout**  
Rotas direcionadas pelo Kong para nova aplicação sem alterar Front-End For Backends.  
  
**Transição e Testes**  
Time de Home Equity liderará o projeto inicial com testes de integração segregados.

  
  

### **Decisões**

## **Alinhada**

  - **Padronização do backend em Luan Products** A equipe adotou a migração do autoactions para um novo backend unificado chamado Luan Products com capacidade multiproduto.
  - **Utilização de consumer único e filas SQS** O sistema utilizará um consumer Kafka centralizado que deriva mensagens para filas SQS e workers dedicados por produto.
  - **Estratégia de rollout com Kong e feature flags** O rollout da nova aplicação será gerenciado pelo Kong nas rotas e por feature flags para pausar o fluxo durante a virada.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Solicitar acessos: Solicitar acessos necessários para o serviço de backend Luan Products, incluindo o usuário de creditos ALF, Schema Registry e as ferramentas de CI/CD.
  - \[Renato Filippelli\] Documentar migração: Criar uma documentação detalhada com o passo a passo da migração, especificando os procedimentos de cópia de offset e as configurações de infraestrutura necessárias para a transição dos consumers.
  - \[O grupo\] Evoluir Assets: Aplicar melhorias e evoluções estruturais nos componentes de ativos.
  - \[O grupo\] Alterar Políticas: Ajustar as políticas e processos de decisão para garantir a compatibilidade com a nova estrutura.
  - \[O grupo\] Envolver Plataforma: Solicitar o apoio da equipe de plataforma para viabilizar as migrações e mudanças na infraestrutura.

  
  

### **Detalhes**

**Contexto e Evolução da Arquitetura de Core Components**: O problema inicial abordado por Renato Filippelli em foi a evolução da arquitetura de componentes centrais, iniciada em março com AutoApps, utilizando monorepos, Temporal e uma base única de aplicação low application. Renato Filippelli explicou em que o AutoActions, inicialmente criado com banco de dados, tornou-se stateless e seu código pode ser estendido para outros produtos. A proposta apresentada por Renato Filippelli em ([00:01:38](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.irma7otfr4lv)) consiste na migração do AutoActions para um novo backend chamado Luan Products, com foco multiproduto para abranger Home Equity, Auto Financing e Payday ou Consignado, reaproveitando cerca de 80% do código existente conforme estudo realizado em conjunto com o Cloud.

-----

**Reuso de Código e Regras Específicas de Produto**: A discussão levantada por Eduardo Costa em questionou quais partes do código atual são específicas do produto de automóveis. Renato Filippelli e Marcelo Rodrigues (Marcelinho) esclareceram em que o reuso de 80% abrange a infraestrutura comum, enquanto os 20% restantes envolvem regras específicas, como débitos veiculares e parametrizações de política. Para lidar com essas especificidades sem duplicar código, Renato Filippelli e Marcelo Rodrigues (Marcelinho) propuseram em ([00:04:27](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.h9q148tsz9c3)) a utilização de padrões de projeto (strategy) para manter a arquitetura multiproduto, mantendo a chamada de política estruturada a partir dos eventos do orquestrador.

-----

**Orquestração de Filas e Plataformas de Crédito**: O problema da complexidade das regras de negócio em produtos como Home Equity foi levantado por Marcelo Lucio Onofre Nogueira em ([00:07:51](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.x5dq8xuvypo8)), que destacou múltiplos participantes, regras de renda e cálculos de débito do Banco Central (Bacen) que atualmente não são suportados totalmente pelas plataformas. Em resposta, Renato Filippelli afirmou em ([00:09:00](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.ru72vpnehs8q)) ([00:12:11](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.eyzwfq233qt3)) que a meta é evoluir as plataformas (como biometria, documentoscopia e pricing) para suportarem Home Equity, centralizando a orquestração no Luan Products e reduzindo regras espalhadas, deixando eventuais diferenças nos 20% de regras específicas do produto.

-----

**Escalabilidade por Produto e Arquitetura de Repositório**: A preocupação com a escalabilidade diferenciada entre produtos como Payday e Home Equity foi apontada por Marcelo Lucio Onofre Nogueira em ([00:13:13](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.vgs2naja93lu)). Para resolver isso, Renato Filippelli apresentou em a proposta de um único repositório, uma única aplicação e um único pipeline, onde o consumer do Kafka recebe os eventos de forma centralizada e os direciona para filas SQS específicas por produto. Dessa forma, conforme detalhado por Renato Filippelli em ([00:14:14](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.ffgyg8yg4b1i)), cada produto contará com um worker dedicado (por exemplo, para Auto, Home ou Payroll), permitindo a escala independente de cada componente sem afetar as demais esteiras.

-----

**Estratégia de Rollout e Migração de Rotas no Kong**: A estratégia de rollout inicial foi detalhada por Renato Filippelli em, que propôs não alterar inicialmente os Front-End For Backends (BFFs) ou URLs das aplicações legadas, delegando ao Kong o tratamento interno das rotas para direcionar o tráfego para a nova aplicação Luan Products. Adicionalmente, Renato Filippelli indicou em ([00:16:50](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.qku2ep4uv517)) que o pré-filtro para first flow será migrado para a low application, e que a aplicação será desenvolvida em Kotlin, passando pelas fases de configuração de acessos, cópia de código e rollout gradual.

-----

**Migração e Sincronização de Consumers do Kafka**: O processo de transição dos consumers do Kafka entre o Auto Actions e o Luan Products gerou debate entre os participantes nas passagens ([00:19:30](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.4er5xy7mdl3p)) a ([00:26:45](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.asps3kyir05j)). Renato Filippelli propôs parar a aplicação antiga, coletar o offset e configurar a nova aplicação para iniciar a partir daquele ponto. Marcelo Rodrigues (Marcelinho) sugeriu o uso de feature flags (FlagSmith) para evitar paradas e garantir determinismo sem alterar offsets manualmente. Contudo, Aurelio Saraiva esclareceu em ([00:25:55](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.g3m47hdzn9gf)) que o controle de offset pertence ao tópico e o ponteiro é individual por grupo de consumidor (group ID), e Renato Filippelli argumentou em ([00:23:51](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.eu25lalg09zo)) ([00:27:49](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.kjg5abbpemi1)) que, devido ao baixo volume de requisições fora do horário comercial, a abordagem conservadora de ajuste de offset com parada temporária é mais segura do que adicionar a complexidade de múltiplos consumers simultâneos.

-----

**Janela de Manutenção e Mitigação de Perda de Leads**: A preocupação com o impacto financeiro e a perda de leads durante a janela de transição foi expressa por Marcelo Rodrigues (Marcelinho) em ([00:28:47](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.aoflbjs5ssk0)) ([00:32:14](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.lk70fxlgyhjc)), alertando que atrasos na análise de crédito podem fazer clientes desistirem. Para mitigar esse risco, Filipe Zonatto Gusson e Marcelo Rodrigues (Marcelinho) sugeriram em ([00:29:35](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.vrqbzaba34q)) ([00:32:14](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.lk70fxlgyhjc)) fechar temporariamente os pontos de entrada ou desligar as feature flags (tanto de topup quanto de first loan) para concentrar o fluxo na esteira antiga antes de realizar a troca de offsets. Renato Filippelli concordou em ([00:31:20](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.1b0wopi5j17i)) ([00:32:54](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.jpv8396xwh4c)) que a utilização do FlagSmith para fechar as rotas de forma controlada é viável e alinhada para a próxima semana.

-----

**Dono da Aplicação e Arquitetura de Build no Gradle**: A atribuição de responsabilidade pela nova aplicação foi tratada em ([00:33:56](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.tr3cgq5hhu39)), onde Renato Filippelli indicou que o time de Home Equity liderará o projeto inicial para acelerar o desenvolvimento. Em seguida, Mateus Alcova levantou preocupações em sobre o tempo de build e possíveis gargalos com o crescimento de regras de negócio. Em resposta, Renato Filippelli argumentou em ([00:35:03](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.jpt4odz334e5)) que o reuso de 80% do código e o foco em originação mitigam esse risco. Complementando, Eduardo Costa sugeriu em ([00:36:04](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.2ltq1piuy4ld)) monitorar e otimizar testes conforme necessário, e Marcelo Rodrigues (Marcelinho) lembrou em ([00:36:56](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.xkxw15t29c6)) que o orquestrador já utiliza testes de integração segregados por caminho alterado (com duração de cerca de 5 minutos), servindo de modelo.

-----

**Estrutura Stateless e Conclusão da Migração**: A confirmação de que a estrutura para Home Equity será stateless foi dada por Renato Filippelli em ([00:39:12](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.mg33vlboatkl)), com Marcelo Lucio Onofre Nogueira pontuando a importância de futuras melhorias na forma como políticas e decisões são chamadas. Por fim, Vinicius Rodrigues questionou em o motivo de criar um novo projeto em vez de renomear o existente, ao que Renato Filippelli respondeu em ([00:41:08](https://docs.google.com/document/d/1_FWL3dxO3QLHpUfcUm3UD3x8_opEOczyC-ToHoIn-Jk/edit?ouid=108913238464406425154#heading=h.rs5l9rl4f6y8)) que a separação é necessária devido ao envolvimento do time de plataformas e à necessidade de controle técnico rigoroso durante a convivência com o ambiente atual.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=afpSPCd_E3i3PZvJfynkDxIROBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 16, 2026

## **Estratégia backend multi produto (loan-products) - Transcrição**

### **00:00:11**

  

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Renato Filippelli:** Bom dia. Bom, pessoal, eh a ideia da nossa conversa aqui é passar um pouco a evolução que a gente tá pensando no que diz a arquitetura de core components. Então, só dando um recap, eh, começamos ali em março com Autoecut, aonde a gente criou eh os monohpos para serem utilizados como multiproduto. é o orquestrador, sendo também é utilizando a ferramenta externa o temporal, mais uma aplicação ali lidando com o fluxo do orquestrador que o Marcelinho chegou a apresentar em algumas agendas, usando a low application como de fato uma base única ali e as plataformas com cada uma com sua responsabilidade, né? Person, asset, ah, plataformas de decisão, biometria, documentoscopia. na parte do back end, aonde de fato reage aos eventos ali mais de de integração com essas plataformas creditas, a gente acabou criando o Autoactons. Ele foi pensado inicialmente com banco de dados, eh, porque a gente não sabia se a gente ia conseguir encaixar nas plataformas todas as informações. Eh, porém, nesse momento, a gente entendeu que não temos banco de dados nessa aplicação.

  
  

### **00:01:38**

  

**Renato Filippelli:** Ela é stateless. o que de fato ela faz é entender o processo ali do do produto e e reagir ao eventos do orquestrador. Com isso, eh, estamos para começar, na verdade, as discussões já começaram referente a home equity, então a gente vai começar a trazer home também para esse fluxo, né, de da nova arquitetura. E aí a gente entendeu que o Autoacticolons ele, o código que pertence a ele, na verdade, ele pode ser estendido a aos demais produtos. Eh, e eu vou explicar um pouquinho aqui como a gente chegou nessa conclusão. Então, pessoal, pode me parar, levantar a mão se quiserem complementar, tá? Fica à vontade. Então, qual que é a ideia aqui? é a migração de autoectance para um novo backend chamado products. Esse nome foi de fato pensando ser multiproduto, tá? e com o contexto ali de lowan, que acho que a gente vai começar a ver um pouquinho mais a médio e longo prazo nas aplicações já existentes. Então, eh, trazendo aqui o contexto, hoje a gente tá começando com home equity, mas a gente já sabe que vamos ter autofim e payap ou consignado.

  
  

### **00:02:56**

  

**Renato Filippelli:** E a ideia é a gente conseguir reaproveitar o que a gente já fez hoje em Autilans e pelo estudo que fizemos eh que eu fiz com o cloud aqui, 80% do cloud não, do código é reaproveitado. Então, a gente ainda tem eh algumas questões de produto, de subproduto ou talvez alguma regra de negócio específica, mas basicamente 80% do código ele ele vai ser utilizado para n produtos, né? Ou seja, o que que seriam esses chamadas as plataformas de crédito, né? no caso, eh, integração com biometria, documentoscopia, a parte do Bassen, que hoje tá também nesse contexto de eh de plataforma. Então, qual que é a ideia aqui, né? Por que que a gente eh pensou em fazer isso já agora, chegada de home? Em vez de a gente duplicar o projeto para Homeactance, entendemos que já faz sentido a gente padronizar um repositório backend, sendo um código único com capacidade de multiproduto, tá? Então isso a gente já conseguiria mais facilmente ali já ter possibilidade de de habilitar um novo produto. Ã, mais ou menos o monep, mas sim, vamos dizer que sim.

  
  

### **00:04:27**

  

**Renato Filippelli:** Mas é isso, Mat. Aqui eu comentei quais alguns processos que a gente que compõe esses 80% de reuso, né? Ah, a gente levou em consideração também o risco operacional. Então eu vou explicar um pouco mais para frente aqui, mas na prática eh o Autoact ele tem consumers CAFCA, ele não publica nenhum evento. Hoje os eventos publicados estão em plataformas, né? low application, eh, decision pricing, não sei se pricing pro bilic event, mas foi um exemplo. E a nossa estratégia é o consumidor ser único, mas derivar para filas para cada produto. Então, a gente teria um worker dedicado ali para autoecity, um worker dedicado para home consignado, a fim de evitar qualquer eh troput do produto e também alterações que podem impactar ali o andamento de outras esteiras.

**Eduardo Costa:** Você você comentou ali que 80% do código hoje é comum para qualquer produto. Eh, vocês lembram exemplos de coisas que tem ali hoje e talvez sejam mais específicos do produto de alta?

**Renato Filippelli:** Sim, tem a parte de débitos, se eu não me engano, eh, que de acordo com um retorno da política,

  
  

### **00:05:51**

  

**Marcelo Rodrigues (Marcelinho):** Podeš.

**Renato Filippelli:** a gente acaba interagindo ali, fazendo uma regra específica, né, para para débitos veiculares

**Marcelo Rodrigues (Marcelinho):** parametrizações de política em geral,

**Renato Filippelli:** de

**Marcelo Rodrigues (Marcelinho):** né, que tem políticas que são específicas para auto.

**Renato Filippelli:** boa. É a chamada da política, né? Você disse, mas isso é a ideia a gente usar um strategy para deixar multiproduto,

**Marcelo Rodrigues (Marcelinho):** É isso,

**Renato Filippelli:** tá? Como assim?

**Marcelo Rodrigues (Marcelinho):** a chamada Sim. Aí a única coisa que é localizada é só a configuração mesmo, mínima, né? Mas toda a ínfra ali, eu acho que é bem parecido mesmo.

**Eduardo Costa:** Quando a gente fala de chamada de política, eh, hoje a aplicação entende que ela precisa executar um caso de uso e para executar o caso de uso eu chamo política ou é algo já meio que não tem essa abstração, sabe? Meio que tem um caso lá que ela sabe que tem que executar uma política. Como que tá hoje? do código.

**Renato Filippelli:** Au ele é reagido a eventos do orquestrador.

  
  

### **00:06:53**

  

**Renato Filippelli:** Então, o evento do orquestrador ele deriva e se de fato

**Marcelo Rodrigues (Marcelinho):** Cated.

**Renato Filippelli:** for um step mapeado para uma política, ele deriva pro us.

**Marcelo Rodrigues (Marcelinho):** Então a tratativa que é comum, acho que é o step listener do carro que é de step created, aquela enfim, aquele enfileiramento no SQS para tratar isso e o tratamento ali de direcionar. Então todo mundo teria que fazer isso aí, todo produto teria que fazer isso daí. Esse é um exemplo do que fica abstraído. Você não precisa criar cá fica novo. Você tem o list centralizado. O no orquestrador acho que é bem parecido o que a gente faz, né? No orquestrador a gente tem lá, por exemplo, lap created que vai disparar alguma coisa. Aí a gente olha o product.É um product que o orquestrador vai atender. Se for um dos products,ele pega e enfilera e ele vai lá e trata e direciona pra fila correspondente ao produto tratar. Então ele vai lá dar o start.

  
  

### **00:07:51**

  

**Marcelo Rodrigues (Marcelinho):** Mas então toda essa infra de captação do gráfico para colocar na fila, retentativa, fica tudo aqui numa numa infra compartilhada e só aquela que é específico do produto vai alertar pro produto, né? Se ele der algum problema ali. Eu imaginei que seria algo assim, né? Parecido que a gente ia fazer em nesse serviço, né, Renato? M.

**Renato Filippelli:** Sc quer comentar, Marcelo?

**Marcelo Lucio Onofre Nogueira:** Eh,

**Gustavo Bertolino:** Eh,

**Marcelo Lucio Onofre Nogueira:** eu acho que é pegando,

**Gustavo Bertolino:** SC

**Marcelo Lucio Onofre Nogueira:** é mais pegando esse gancho aí do do que é do que é do que foi calculado 80% igual do código. Eh, eu não sei como é que tá octour por dentro em cima de regras específicas, né? Porque regras específicas de homem, elas são bem complexas em cima de multiparticipantes, de até a forma que chama política diferente. Eh, tem múltiplos participantes, ele tem renda, ele varia de uma de uma forma ou de outra. A os débitos do Bassen, ele tem várias regrinhas de de débitos de BACEN para fazer simulação e colocar como comprometimento de renda.

  
  

### **00:09:00**

  

**Marcelo Lucio Onofre Nogueira:** Só minha preocupação é só esse esses essas regras. Home é bem bem chatinha, bem complexa ali. Tem muita regra em cima de de do próprio produto mesmo, sabe? Porque às vezes nem passado paraa plataforma é porque não não ou não tem o conhecimento da plataforma, mas termina absorvendo vários cálculos que a plataforma não dá suporte. Por exemplo, Price não calcula hoje múltiplos participantes. Então eles somam, tiram as regras dele e manda para trás um valor somando alguns participantes, outros não. Tem regra lá do lado deles. Aí eu queria ver como é que como é que entender na verdade qual é a proposta para trazer isso para o London se tem essa premissa ou se a gente vai começar a infla mais esse LAN products para para ter muitas regras de produtos aí dentro, sabe?

**Renato Filippelli:** Na prática, as plataformas devem ter essa capacidade, tá, Marcelo? Mas de fato acho que se encaixa nesses eh 20% que são regras do produto em específico, mas quanto eh a nossa ideia é cada vez menos ter regras de negócio espalhadas, né?

  
  

### **00:10:07**

  

**Renato Filippelli:** Então vamos dizer assim, se hoje o core de home faz alguma coisa referente a a pricing, a nossa ideia é que pricing tenha essa característica. se for de fato uma um domínio de price, mas se não ele estar em long como uma regra em um lugar único, sabe? Não sei se eu consegui responder sua pergunta,

**Marcelo Lucio Onofre Nogueira:** Não, eu entendi,

**Renato Filippelli:** mas tem cenários que de fato são são regras mais eh aqui a gente vai usar as

**Marcelo Lucio Onofre Nogueira:** mas éando

**Renato Filippelli:** plataformas para cada responsabilidade, né? Então, quando a gente for trazer home, a nossa intenção é evoluir todas as plataformas para suportar esse produto.

**Marcelo Lucio Onofre Nogueira:** o almoço, tá?

**Renato Filippelli:** E hoje vai ser o Lan Products que vai fazer a orquestração dessas plataformas. De novo, tem pode ter informações de entrada de política que ainda não tem os drivers eh publicados. a gente vamos ter cenários que home pode mandar uma coisa diferente de Auto que a gente sabe que isso vai acontecer, mas isso é faz parte dos 20% de regra do produto, sabe?

  
  

### **00:11:11**

  

**Marcelo Lucio Onofre Nogueira:** Entendi. É porque hoje hoje tem muita coisa, por exemplo, que a gente não colocou nem pring no RDA por conta de uma regra muito forte deles. Eh, a gente não conseguiu nem absorver porque não teve agenda para para evoluir as plataformas para atender em home, até porque é regra muito específica do produto, né? E aí eu não sei se a a ideia da gente agora é pegaris do jeito que tá lá home e trazer para cá e depois a gente ir ir fazendo essa esse refinamento e e se aprofundando para colocar nas plataformas ou colocar agora nesse momento nas plataformas que aí vai ter um trabalho bem maior. Eu acho que a ideia é super válida, tá gente? Não é, não tô, acho que a ideia é, acho que é centralizar, ficaria show de bola mesmo. Eu só fico preocupado ali vendo o lado de plataforma ali e vendo como os produtos eles não são tão iguais, se a gente vai começar a inflar demais esse esse esse produto aqui para para ter muita regra, sabe?

  
  

### **00:12:11**

  

**Renato Filippelli:** É, isso pode acontecer, mas o ideal, o, no cenário que a gente tá propondo vai tá tudo no mesmo lugar. Então, vamos ver assim, a gente consegue saber características de produto, sabe? se tem alguma coisa que não estão hoje, que deveriam estar em alguma plataforma e não estão, pelo menos estão no lugar único. Acho que essa a nossa principal, o nosso principal objetivo, não ter core para cada aplicação. Hoje a gente tem o core de Auto tem o core de home e tem o core de benefícios, que teoricamente tá, tem o novo consignado que já tá plataformizado, mas tem algumas características que ainda estão isoladas. A nossa ideia é trazer tudo para um para um serviço responsável com essas regras. se as plataformas não atenderem e aí a gente evoluindo. Aí acho que se a gente vai atacar iss ou vai evoluir, acho que a gente vai discutindo durante o o quarter de priorização, mas pelo menos tando aqui fica mais fácil a gente portar paraa plataforma.

**Marcelo Rodrigues (Marcelinho):** F.

**Marcelo Lucio Onofre Nogueira:** É, é só, eu acho que você deve chegar lá.

  
  

### **00:13:13**

  

**Marcelo Lucio Onofre Nogueira:** Tô, desculpa aí se eu tô atravessando aí, gente,

**Renato Filippelli:** Eh,

**Marcelo Lucio Onofre Nogueira:** mas é é o ponto de escalabilidade,

**Renato Filippelli:** Ah.

**Marcelo Lucio Onofre Nogueira:** né? Como é como é que a gente pensa? Porque a gente ou escala para todo mundo e às vezes você sabe, a gente sabe que Peiro, por exemplo, ele tem um volume muito maior de chamadas do que home ou do que o próprio auto, né?

**Renato Filippelli:** Sim.

**Marcelo Lucio Onofre Nogueira:** Eh, e aí se a gente tem a ideia, a gente ter works espalhados, na verdade, específicos pro produto para ter escalabilidade para cada um desses work específicos.

**Renato Filippelli:** Boa. Eh, aqui tem um pouco mais de detalhe do do análise de 80% do reuso de código. Eu vou passar um pouquinho pra gente ir pro que eu cheguei a comentar, mas a gente pode discutir se alguém tiver mais alguma dúvida, tá? Eh, bom, qual que é a proposta? Um repositório e uma aplicação só e um pipeline, né? Então, na prática, acho que o desenho fica mais claro aqui pra gente.

  
  

### **00:14:14**

  

**Renato Filippelli:** A gente tem eh os eventos ali de low application, no caso o Step, como o Marcelinho comentou, a gente tem os eventos de plataforma eh que hoje essa aplicação iria, eh, tratar a nível de um consumer só, né? Ou seja, ele não é quebrado por produto. A quebra seria só quando a gente de fato começar o processamento. Então, a o recebimento desse evento nessa aplicação vai ser feito e o direcionamento paraa fila específica para ser tratado. A regra do produto vai ser utilizando o SQS para cada produto, no caso. Então, pensando no cenário que o Marcelo trouxe, cara benefícios, teve uma campanha, eh, o governo deu isenção, que acho que tá, não vou entrar no mérito, né, mas enfim, deu isenção aí, tá todo mundo pedindo. Eh, qual que seria a estratégia? O worker aqui no caso, né, eh, de não ter listado, mas de payroll, ele seria escalado, né? ele seria, ele conseguiria escalar. Aí a gente usa o Clitas e algumas configurações ali que não me recordo de fato, mas a escala seria nesse componente.

  
  

### **00:15:32**

  

**Renato Filippelli:** Então um produto na prática eh na teoria não afeta outro. A gente sabe que temos outras plataformas. Eh, o que a gente tá garantindo aqui, pelo menos, é o processo workflow de originação. Eh, as outras plataformas a gente não entrou no detalhe, tá, de como a escala, mas a segregação aqui de eh de Troput seria mais ou menos nesse cenário. E temos casos eh hoje em Auto Actiriam para Lowan Products, que é o BFF fazendo as chamadas ali de criação de solicitação de documentoscopia, de biometria. Esse processo seria um rest para n produtos também,

**Vinicius Rodrigues:** Yeah.

**Renato Filippelli:** porque a gente entende que não tem um uma regra específica, tem parâmetros diferentes e a gente consegue tratar isso com strategy property, mas não tem uma regra diferente. A gente tá chamando a plataforma enviando os dados que ela prevê. Eh, bom, então no resumo, a gente teria, se temos quatro produtos na Credditas, a gente teria quatro filas e suas respectivos workers com suas respectivas escalas aqui, tá? Trazendo o que que muda, né, de como tá hoje.

  
  

### **00:16:50**

  

**Renato Filippelli:** Tem não, eu achei que tinha alguém com a mão levantada, desculpa. eh, como tá hoje, como que é, como a gente imagina, né, um pouco mais falando de rollout e talvez estratégia de migração. Hoje o Cong a gente consegue definir o PEF, eh, e dedicar a rota para uma nova aplicação. O que que eu quero dizer aqui? A nossa estratégia inicial é não mexer nos BFFs, nas aplicações. Por exemplo, Autoecut hoje tem autoecut, tem o legado que chama o Autoecut. Eh, a nossa proposta é não mexer eh nessas aplicações, né, no no no URL para mudar para nova aplicação e sim o Cong tratar isso internamente. Hoje ele já tem essa capacidade. Então, é a mesma rota por enquanto e o Congressiona se vai para um lugar ou pro outro. Isso a gente consegue centralizar em um ponto de alteração num único ponto e depois de rollout de C 100% a gente acaba voltando e alterando as aplicações de origem, tá? Um ponto importante que tem para falar aqui, eh, hoje o AutoC tem uma característica que ele cria láp né, diferente para for, diferente de reestruturação, que esse contexto já está na low application.

  
  

### **00:18:08**

  

**Renato Filippelli:** Então a nossa estratégia aqui é também levar isso paraa low application, ou seja, o pré-filtro que é realizado hoje com perceitual rollout para first flow, a gente também tá prevendo levar pra low application e deixando de fato segregado a responsabilidade de criação de LAAP dentro do serviço de estudo de low application. Boa. Eh, na prática a gente tá subindo ali emit stage por enquanto, esse essa aplicação, né? O L Products é vai ser em Cotlin e a gente tá em definição, a gente tá pedindo acessos ali paraa criação de tanto de de usuário de creditos ALF, quanto dos Kima Registry e as DLCs. A próxima fase seria a gente fazer um copypaste do código já na estrutura que o repositório permite eh separar os as regras de negócio de produto ali. Na fase dois seria essas alterações no Kong, podendo ser até um personalout que hoje o Kong permite. Na parte de de APIs web, a gente pode Ah, só voltando um pouco, né? Como essa aplicação Autoact e Luan Products, ela é stateless, a gente isso facilita a gente conseguir eh direcionar a rota para um caminho ou pro outro.

  
  

### **00:19:30**

  

**Renato Filippelli:** não tem problema de eh de a gente fazer essa essa chamada, né, em duas aplicações. A fase três é a virada dos consumers. Aqui é um pouco mais complexo porque eh a gente pode ter dois grup, dois consumers consumindo a mesma mensagem cáfica. A a estratégia resumida que a gente propôs aqui é parar o o consumo da aplicação Auto EC Loans, identificar se foram todos respondidos e depois ligar em LAN Products. Isso via acreditas scale mesmo. Eh, e configurando o offset de cada de cada grupo ID e de cada consumer dentro da nova aplicação também. Então, a gente vai precisar de uma PR. O bom que a gente não tem tanto volume, então acho que dá para fazer fora do horário comercial e com todo se a gente fizer melhor, né? Daqui a pouco vai começar a aumentar a porcentagem. E após virada é aquele ganho que eu comentei de migrar o a criação da LAP para low application. E aí, de fato, entrando no eh no mesmo padrão que a gente fez ali paraa reestruturação.

  
  

### **00:20:45**

  

**Renato Filippelli:** Pode ir falar.

**Marcelo Lucio Onofre Nogueira:** Nesse nesse cenário do CAFC aí, Renato, não sei se eu entendi bem, mas a ideia é é conviver os dois os dois consumidores, tanto em L products quanto em Auto L no mesmo no mesmo evento. Yeah.

**Renato Filippelli:** Não, a ideia é a gente conseguir desligar um e ligar outro.

**Marcelo Lucio Onofre Nogueira:** Tá, entendi. Então não tem não tem, digamos, possibilidade de do não, né? É só, é só de fato mata um e o outro fica consumido. Ч.

**Renato Filippelli:** Exato.

**Gustavo Bertolino:** É, não vão ter os dois grup,

**Renato Filippelli:** Aí para isso a gente

**Gustavo Bertolino:** não vai ter os dois grupos consumidores ao mesmo tempo, né? Entend que vai ser isso.

**Renato Filippelli:** é eh como são dois são aplicações diferentes, eles não enxergam o mesmo offset, né? por conta do grupo de de diferente, nossa estratégia em autoectance, parar as aplicações, pegar qual que é o offset na nova aplicação, setar esse offset e subir. Então é ou é um ou é outro.

  
  

### **00:21:41**

  

**Renato Filippelli:** Se a gente precisar fazer hallback, a gente tem que fazer o mesmo processo em autoactil, setar o offset para a gente garantir que não vai ter essa duplicidade de processamento. Так.

**Eduardo Costa:** É, lá lá nas configurações do Spring do CAFCA, você tem três modos, né? Você pode pedir para ele ler o offset desde o começo, que não é o padrão. Eh, você pode pedir para ele consumir, ele criar, ele ele começar a apontar pro final do offset e tudo que chegar a partir de agora ele faz. Ou apontar para um momento específico do offset. Eu não lembro se a gente já fez isso alguns tempos, mas é possível, né? Aí a gente só vai ter que ver certinho, né, como acessar o ponto exato que a gente tem que processar. Eh, mas eu acho que essa é a ideia.

**Renato Filippelli:** Exato. A ideia é ser via configuração da aplicação mesmo, tá, pessoal? É possível fazer com o pessoal de data. Eu já tentei fazer em alguns bops que a gente teve, né?

  
  

### **00:22:46**

  

**Renato Filippelli:** Mas é um processo que demanda um pouco parar todos os consumers do topic, então é um pouco mais complicado.

**Marcelo Rodrigues (Marcelinho):** M.

**Renato Filippelli:** Nesse aqui é um pouco mais crítico, mas a janela é que a gente entende é bem pequena, né? entre um commit, um merge para a aplicação, sobe a outra, vê se tá consumindo e deixa rolar lá na nova aplicação,

**Marcelo Rodrigues (Marcelinho):** com com hit flag não simplificaria,

**Renato Filippelli:** cara. Não, porque não sabem, não temos de potência, né? Acho que esse é o ponto.

**Marcelo Rodrigues (Marcelinho):** mas a gente não tem o identificador lá no header do Cafka.

**Renato Filippelli:** Não sei dizer se a gente tá trafegando nesse momento.

**Eduardo Costa:** M.

**Marcelo Rodrigues (Marcelinho):** Porque a gente não precisa até potência, na verdade, porque o percentual de rollout lá dentro ele, bom, enfim, eh, o próprio fature flag, a filter flag lá do flag smmih, ela consegue fazer o cálculo sem persistir, caindo no bucket ligado ou desligado. Aí funciona tanto zero, 100% ou os intermediários, né?

**Renato Filippelli:** É.

**Marcelo Rodrigues (Marcelinho):** Aí eu entendo que se a gente usar a mesma chave,

  
  

### **00:23:51**

  

**Renato Filippelli:** E tá,

**Marcelo Rodrigues (Marcelinho):** ele sempre vai cair em um ou outro.

**Renato Filippelli:** entendi. A sua sugestão seria a gente implementar uma feature flag eh nas duas aplicações e ainda potência ser tratado ou por um

**Marcelo Rodrigues (Marcelinho):** Isso não precisaria nem de cash porque ele

**Renato Filippelli:** cash.

**Marcelo Rodrigues (Marcelinho):** ele é determinístico, né?

**Gustavo Bertolino:** Ele é determinístico,

**Marcelo Rodrigues (Marcelinho):** Um cálculo do culminío é um restinho.

**Gustavo Bertolino:** né?

**Renato Filippelli:** É uma opção, mas eu vejo um pouco mais de trabalho. Eh, eu acho que a gente não tem um volume tão grande e a gente conseguiria parar o a aplicação e subir somente garantindo ali com os offsets, sabe? Se fosse um cenário que, cara, não temos controle, benefícios tá aqui, eh, né, onde tem mais volume, nível de volume, eu entendo que seria uma boa opção, mas como é mais controlado, no que eu disse, no que eu digo, não temos tantas, o troput é um pouco baixo, eu sugiro a gente ir para uma estratégia mais conservadora.

**Eduardo Costa:** É, e se eu não me engano o offset é sequencial,

  
  

### **00:24:47**

  

**Renato Filippelli:** Essa é a minha proposta aqui.

**Eduardo Costa:** então e eu acho que dá para pegar ele a partir de algum header ali que chega do do consumer. Se a gente deixar registrado, qual foi o último processado, na teoria a gente tem uma base de qual que é o offset que a outra aplicação tem que começar.

**Marcelo Rodrigues (Marcelinho):** Mas a gente tem que definir isso para cada tópico.

**Gustavo Bertolino:** para cada consumer, né?

**Renato Filippelli:** Para cada tópico. Hoje temos cinco, por exemplo, três ou cinco seria para cada um.

**Eduardo Costa:** Exato. Aí é como se eu desligo uma aplicação, espera terminar, eu coleto esses IDs de offset. Aí talvez vai ter que fazer um deploy na aplicação nova, apontando os offsets de cada um,

**Marcelo Lucio Onofre Nogueira:** Mas é o grupo tem que ser o mesmo, né?

**Eduardo Costa:** não é diferente.

**Renato Filippelli:** Não.

**Gustavo Bertolino:** diferente.

**Eduardo Costa:** E o novo grupo ID, a gente vai falar para ele começar a partir de um ponto específico, né, do offset. Eh,

**Marcelo Rodrigues (Marcelinho):** Eh blid

**Eduardo Costa:** mas o bom é que a gente consegue simular isso em stage, né?

  
  

### **00:25:55**

  

**Renato Filippelli:** É, acho que o Marcelo perguntou, Offset é por group ID? Entendo. Não, não é, Marcelo, ele é global, entendeu?

**Aurelio Saraiva:** É mais ou menos,

**Renato Filippelli:** Então,

**Aurelio Saraiva:** tá? Pela, vamos corrigir essa essa ponta, tá? O offset, tá? O controle dele é por group ed, ou seja, né, o grupo ele tem um offset específico, tá? Eh, o offset do tópico inteiro ele é global, ou seja, né, eu tenho uma contagem de 1 a 1000, né, e ela tá disponível para todos os consumidores, tá? Mas a a contagem ela é por consumidor, tá? O número do offset.

**Gustavo Bertolino:** é que é que cada consumer group pode estar num offset diferente,

**Aurelio Saraiva:** Isso,

**Gustavo Bertolino:** né? Mas o offset em si pertence ao topópico.

**Aurelio Saraiva:** isso,

**Gustavo Bertolino:** Acho que essa é a ideia do da estratégia aqui.

**Aurelio Saraiva:** isso. O offset é o mesmo globalmente, tá?

**Gustavo Bertolino:** Isso.

**Aurelio Saraiva:** Mas a o ponto, o ponteiro, né? O ponteiro de onde cada grupo tá,

**Gustavo Bertolino:** Uhum.

  
  

### **00:26:45**

  

**Aurelio Saraiva:** isso é individual de cada de cada consumidor,

**Marcelo Lucio Onofre Nogueira:** ligada com o grupo ali, né?

**Aurelio Saraiva:** tá?

**Renato Filippelli:** É, na prática a gente tá olhando do tópico, né? A gente tá falando no nível tópico, não no nível consumidores.

**Gustavo Bertolino:** Ja. Ups.

**Filipe Zonatto Gusson:** Mas est já parece bem bem manual, né? Ah, e o que o Marcelo, Marcelinho comentou, a gente perderia talvez mais tempo desenvolvendo, mas seria mais automático, né? Caso dá para não precisa nem replicar Fit Flag para outros sistemas, né? Dá para fazer tudo. Acho que quem dispara a maioria dos tópicos é é a própria application, né? Dá para compartilhar o o sistema que deve responder ao evento via header mesmo, né? E e só quem emite o header em si é no application, né?

**Aurelio Saraiva:** É,

**Filipe Zonatto Gusson:** Eu acho que foi mais automático assim,

**Aurelio Saraiva:** mas eu não sei se é eu não sei é que eu não sei se vale a complexidade,

**Filipe Zonatto Gusson:** né?

**Aurelio Saraiva:** tá, Felipe?

  
  

### **00:27:49**

  

**Aurelio Saraiva:** também aí que a gente tá falando de assim, eh, é o tempo de eu derrubar uma aplicação e subir uma outra aplicação e setar uns valores ali, tá? A gente tá falando o quê? 15 minutos aí entre o tempo de de deploy de uma aplicação e subir e subir outra, né?

**Filipe Zonatto Gusson:** Bom,

**Aurelio Saraiva:** Eu acho que tá nesse ponto,

**Filipe Zonatto Gusson:** mas a gente não depende Gzie?

**Aurelio Saraiva:** né? Eh, esse é certo se a gente tem algum risco de fazer haback, sabe? Se a gente for b que claro, beleza? o flag smit mais rápido porque eh a gente tá falando que a gente vou eu vou ter que fazer o novo PR no Auto Act, né, com os novo novos offset, sei lá, talvez, né, para ele recomeçar do do ponto, né, não sei.

**Marcelo Rodrigues (Marcelinho):** que a gente vai perder vários leades na esteira, né? a gente vai causar 15 minutos de atraso na execução da análise de crédito, por exemplo.

**Renato Filippelli:** É, lembrando, pessoal, a gente tá, o volume que a gente tem hoje fora do horário é baixo, então acho que a oportunidade é justamente essa.

  
  

### **00:28:47**

  

**Renato Filippelli:** Eu não entendo uma necessidade de a gente ser o de a gente ter essa complexidade de precisar eh ter dois ambientes no ar e garantir isso. Como Aureliocomentou,

**Marcelo Lucio Onofre Nogueira:** Não ter não

**Renato Filippelli:** janela que desce,

**Marcelo Rodrigues (Marcelinho):** Mas,

**Renato Filippelli:** uma janela que sobe.

**Marcelo Rodrigues (Marcelinho):** mas será que vale a gente desligar a flag antes então de derivação de auto

**Renato Filippelli:** Que

**Marcelo Rodrigues (Marcelinho):** equity? Senão a gente tá dropando vários leads que vai ficar lá carregando a tela dele lá, ele vai desistir e vai fechar com outra empresa.

**Renato Filippelli:** não, de novo, eh, nesse momento a gente pega uma janela que não tem entrada, tá? a gente pode avaliar o melhor horário,

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Renato Filippelli:** mas eu entendo que a gente tem, a gente não tá eh de madrugada, por exemplo, de manhã ou final do dia,

**Marcelo Lucio Onofre Nogueira:** M.

**Renato Filippelli:** o volume é muito baixo.

**Marcelo Rodrigues (Marcelinho):** Então, a gente poderia desligar e deixar tudo na esteira antiga por esse momento. Joga tudo pra esteira antiga,

  
  

### **00:29:35**

  

**Eduardo Costa:** É isso que eu ia perguntar.

**Marcelo Rodrigues (Marcelinho):** desliga.

**Eduardo Costa:** Perguntar. Dá para deixar por uma hora tudo na esteira antiga?

**Marcelo Rodrigues (Marcelinho):** Dá,

**Renato Filippelli:** Tá.

**Marcelo Rodrigues (Marcelinho):** né?

**Gustavo Bertolino:** Tá pelo pré-filtro.

**Eduardo Costa:** Вот.

**Marcelo Rodrigues (Marcelinho):** Uhum. Tem uma flag já, né? Lá no no ligado, inclusive.

**Renato Filippelli:** é uma opção,

**Gustavo Bertolino:** Mas e e reestruturação como que ficaria?

**Renato Filippelli:** mas No.

**Marcelo Rodrigues (Marcelinho):** É, esse é um problema.

**Filipe Zonatto Gusson:** reestruturação também tem flag, né? É só desligar a flag e não, ninguém reestrutura nada.

**Gustavo Bertolino:** Ah, olha, vocês t uma flag de fechar, abrir a porteira.

**Filipe Zonatto Gusson:** Isso é que

**Marcelo Rodrigues (Marcelinho):** Mas e no caso de reestruturação,

**Eduardo Costa:** M.

**Marcelo Rodrigues (Marcelinho):** acho que não tem muito como, né? porque eh alguns casos Угу.

**Filipe Zonatto Gusson:** depende, é que depende de quem já tá na quem já tá

**Marcelo Lucio Onofre Nogueira:** Não, mas se l o volume é baixo, topup restração é baixíssimo,

**Gustavo Bertolino:** mais baixo ainda.

**Marcelo Lucio Onofre Nogueira:** tá?

  
  

### **00:30:31**

  

**Marcelo Lucio Onofre Nogueira:** Mais baixo ainda. E e outro, a gente consegue fechar para não aparecer nenhum card pro cliente lá, que é o início da esteira é no é apresentar o cardente no app, então a gente só tem um ponto de entrada e aí a gente consegue fechar isso

**Filipe Zonatto Gusson:** Olha, Marcelo,

**Marcelo Lucio Onofre Nogueira:** também.

**Filipe Zonatto Gusson:** acho que não é tão baixo não, hein? A gente tá com a esteira ativa para 5% de tombamento, que é quem não tá fora da estrutura. E o pessoal gosta, hein? O pessoal cria a proposta até não poder mais. 5%.

**Marcelo Lucio Onofre Nogueira:** aparece lá,

**Filipe Zonatto Gusson:** Abrir para 100.

**Marcelo Lucio Onofre Nogueira:** né? Não, mas aparece lá.

**Filipe Zonatto Gusson:** Caraca. Yeah.

**Marcelo Lucio Onofre Nogueira:** Uma coisa é fazer a proposta, outra coisa é é seguindo o fluxo, fazer a proposta, inclusive dá pra gente deixar britado.

**Eduardo Costa:** Ô, ô, Renato, a ideia é fazer quando essas alterações? É uma demanda para agora já.

  
  

### **00:31:20**

  

**Renato Filippelli:** É uma demanda para semana que vem.

**Eduardo Costa:** Tá bom. É,

**Renato Filippelli:** daí já fechar a semana que vem com produção.

**Eduardo Costa:** é, na hora de fazer o rollout, provavelmente a gente vai fazer de noite, né?

**Renato Filippelli:** É, eu eu entendo que a gente tem possibilidade de fechar canal, fechar a entrada, mas eu preciso coletar dados, mas eu acho que é muito preciosísimo no meu ponto de vista. Vai passar um ou dois e o cliente vai voltar.

**Gustavo Bertolino:** M.

**Renato Filippelli:** Hum. Acho que vale deixar claro, né, qual a expectativa de de downtime ou de algum problema, mas eu não

**Gustavo Bertolino:** Mas se, por exemplo, se ele entrar e de algum algum problema, a gente não consegue forçar pelo step e aí ele eh ressuscita esse step e cai já na no na aplicação nova.

**Renato Filippelli:** é que assim,

**Marcelo Rodrigues (Marcelinho):** Não,

**Renato Filippelli:** não vai não vai dar erro,

**Marcelo Rodrigues (Marcelinho):** mas eu acho que isso não vai vai congelar só

**Renato Filippelli:** vai,

**Gustavo Bertolino:** Entendi.

**Renato Filippelli:** ele vai ficar em processamento, a gente não vai perder ninguém,

  
  

### **00:32:14**

  

**Marcelo Rodrigues (Marcelinho):** o

**Renato Filippelli:** a gente só vai talvez ter um delay a mais que hoje já acontece por n cenários, né?

**Marcelo Rodrigues (Marcelinho):** Então,

**Gustavo Bertolino:** Uhum.

**Marcelo Rodrigues (Marcelinho):** só que em autoact é mais crítico porque, cara, cada segunda tela a gente perde. Já tem um número disso daí até o E o número é alto, por mais que a gente tenha um percentual baixo, né? Então,

**Gustavo Bertolino:** Não,

**Marcelo Rodrigues (Marcelinho):** pô, é barato.

**Gustavo Bertolino:** mas aí entra no ponto da gente fazer uma janela que tenha pouquíssimo líd ou ou zero líde,

**Marcelo Rodrigues (Marcelinho):** Desliga e pronto.

**Gustavo Bertolino:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Não,

**Gustavo Bertolino:** aqui.

**Marcelo Rodrigues (Marcelinho):** mas a gente tem a carta na manga, simplesmente desliga, entendeu? Não, sim, tem vai est num coisa que tem pouco lead, mas a gente desliga para não ter esse problema, porque a gente não perde lead, é só mudar ali a fature flag. Então é barato. Muda fiture flag, zera, beleza? Agora aplica, depois liga de novo,

**Vinicius Rodrigues:** Ok.

  
  

### **00:32:54**

  

**Marcelo Rodrigues (Marcelinho):** senão a gente vai perder à toa.

**Marcelo Lucio Onofre Nogueira:** Ah.

**Marcelo Rodrigues (Marcelinho):** Que sejam, sei lá, R$ 10.000 perdidos, cara, já é alguma coisa, né? Já é uma um valor que você tem na esteira. A Fter Flag é simples de virar, mas eu acho que tem que ir pelo caminho mais simples, realmente, é que eu nunca fiz essa parte do offset, aí eu só fiquei preocupado com isso, né? Então, mas se é simples de fazer, vamos embora.

**Renato Filippelli:** Bom, não vejo problema em desligar, não. É só agendar ali no flag smith e fica tranquilo.

**Gustavo Bertolino:** Aí desligamos as flags ali,

**Marcelo Rodrigues (Marcelinho):** M.

**Gustavo Bertolino:** tanto topup como first lona, e fazemos o a a troca de offset ali. É isso.

**Renato Filippelli:** Ai, isso aí. Desculpa, pessoal, passou um pouco do tempo. Acho que aqui a a ideia era mais compartilhar o por que a gente tá fazendo isso, tá? Acho que de fato o plano de imigração a gente pode coletar esses feedbacks e aí alinhar novamente eh assim que ou em outra agenda.

  
  

### **00:33:56**

  

**Renato Filippelli:** Acho que é assim que a gente consegue. Mas eh só trazendo, né, o de novo o motivador e evolução média longo prazo. Eh importante o reuso do código.

**Gustavo Bertolino:** M.

**Renato Filippelli:** A gente sabe que temos com com IA. Hoje o Cláudio ajuda bastante, então quanto mais a gente concentrar um domínio no lugar, mais facilidade a gente vai ter. E acho que o objetivo é é justamente esse, deixar eh eh plataformizado o que for necessário e o que não, pelo menos estar num lugar único pra gente conseguir saber o impacto, né? Só vai ver o tamanho.

**Marcelo Lucio Onofre Nogueira:** Ô Renatão, quem vai ser o dono dessa aplicação aí?

**Renato Filippelli:** Parabéns,

**Mateus Alcova:** Você,

**Renato Filippelli:** você foi o primeiro. Tô brincando,

**Mateus Alcova:** cara, quem mandou você falar M.

**Renato Filippelli:** cara.

**Marcelo Lucio Onofre Nogueira:** Obrigado, hein?

**Renato Filippelli:** A gente tá começando com o time de home, tá?

**Marcelo Lucio Onofre Nogueira:** Ла.

**Renato Filippelli:** Então, a ideia é a gente puxar. Então tem eu e mais algumas pessoas lá, mas a princípio eu queria, como esse é um eh vai e vai uma vez, né?

  
  

### **00:35:03**

  

**Renato Filippelli:** Ou seja, não é uma feature, a minha ideia é tentar puxar o máximo isso para tentar acelerar.

**Mateus Alcova:** Renato, a a dúvida que eu tenho também é, visto que vai nascer com com home equity e talvez eh como vai plataformizar muita coisa lá, eh meu meu receio é o tempo de build assim também, sabe, da app. Eh, isso virar um gargalo assim para deploy e tal. Pelo que eu pesquisei aqui agora, o Gradle tem um sistema bem legal de módulos também e ele consegue fazer algo que o front lá faz também, né? Que é tipo a nível de PR eu saber, ah, eu devo buildar só esse módulo aqui alterado, sabe? E até um deploy disso se a gente quiser, sabe? Você pensa em algo assim já também, já nasceu automatizado esse nível de ser inteligente,

**Renato Filippelli:** Cara,

**Mateus Alcova:** code owners também.

**Renato Filippelli:** na prática não, porque 80% é reuso, né? Então não vai inflar tanto o código,

**Mateus Alcova:** Ah.

**Renato Filippelli:** lógico, a gente vai entender cenário cenário quando entrando o produto é uma alternativa a gente usar.

  
  

### **00:36:04**

  

**Renato Filippelli:** Estando no mesmo lugar,

**Mateus Alcova:** Aham.

**Renato Filippelli:** é mais fácil a gente entender o que que faz, né? Mas eu não enxergo essa necessidade não.

**Mateus Alcova:** Entendi.

**Renato Filippelli:** Talvez testes, tudo bem, em algum momento a gente precisa estressar, mas não vejo esse problema por agora.

**Mateus Alcova:** Ah, legal. Beleza. Acho que o gargalo vai ser se tiver muita regra de negócio em home equity centralizada nele, né? Aí vai começar a inflar e aí o build demora, né?

**Renato Filippelli:** É, e aqui a gente tá falando de originação, né, pessoal? Então é bem menor do que o core que a gente conhece das outras aplicações. Só que é o a gente tá muito plataformizado em alguns conceitos já e a ideia é a gente continuar

**Mateus Alcova:** Top. Yeah.

**Eduardo Costa:** É, o que pode demorar muito são testes, né? Mas eu acho que vale a gente acompanhar e ir otimizando conforme a necessidade.

**Renato Filippelli:** fechou,

**Marcelo Rodrigues (Marcelinho):** No orgestador a gente já faz teste segregado,

**Renato Filippelli:** pessoal.

**Marcelo Rodrigues (Marcelinho):** né?

  
  

### **00:36:56**

  

**Marcelo Rodrigues (Marcelinho):** Ele roda de acordo com PEF alterado. Acho que dá para fazer essa abordagem ela também.

**Eduardo Costa:** Bom isso, hein? Acho que não tem outros projetos

**Marcelo Rodrigues (Marcelinho):** É porque de integração são 5 minutos o teste. Integration um teste lá que ele roda uma porrada de coisa lá, né?

**Eduardo Costa:** aí. Não é muito não. 5 minutos pegar em bank ali.

**Marcelo Rodrigues (Marcelinho):** É.

**Renato Filippelli:** Marcel

**Marcelo Lucio Onofre Nogueira:** esqueci que eu ia perguntar, esqueci.

**Renato Filippelli:** Enquanto você você lembra

**Marcelo Lucio Onofre Nogueira:** Deixa para

**Gustavo Bertolino:** Então, deixa eu eu tenho uma pergunta. Eh, eu fiquei mais com dúvida com relação a esse copia do ou a cópia do offset para passar para outra aplicação e tal. Eh, eu coloquei até lá no Renato, eh, é mais para deixar tipo talvez documentado na na sua no seu artefato, eh, qual o passo a passo desse desse copy paste ali de offset e se envolve algum tipo de infra, se a gente consegue resolver, pelo que eu entendi, só pelo parâmetro ali de offset da própria aplicação, a gente já conseguiria resolver, né?

  
  

### **00:38:02**

  

**Gustavo Bertolino:** Mas só para ter mais clareza ali na doc,

**Renato Filippelli:** É,

**Gustavo Bertolino:** sabe?

**Renato Filippelli:** é isso. É de fato já, já é são as tescas quebradas, né, Gu? Mas a ela vai ter esse detalhe aqui. Tá um pouco mais macro, sabe?

**Gustavo Bertolino:** Uhum. Boa.

**Renato Filippelli:** Mas a gente vai ter de fato um passo a passo. Ah, olha lá para saber, pega aquela informação, coloca aqui, abre comite, pede aprovação. A gente vai ter que ter isso detalhado, sim. que ia comentar é que o orquestrador, como o Marcelinho comentou, dois Marcelo dá uma travada, eh, tá, mas eh bem nesse conceito também de eh de escala por produto, né? Então, a gente usou de fato essa mesma abordagem para trazer aqui no no backend também. Beleza, pessoal? Acho que dúvidas a gente pode ir tratando. Acho que era eh, pergunto, né? Faz sentido para vocês o que a gente apresentou? Eh, podemos continuar ou vocês veem além dos pontos levantados de desligar flag e essas coisas que a gente vê assim que algum outro ponto para se preocupar.

  
  

### **00:39:12**

  

**Gustavo Bertolino:** A gente prevê para home eh uma estrutura states também ou a gente vai depender de alguma persistência de dados,

**Renato Filippelli:** Stateless.

**Gustavo Bertolino:** tá?

**Renato Filippelli:** Vamos evoluir assets. Fica a dica.

**Marcelo Lucio Onofre Nogueira:** Eh, eu concordo. Eu acho que inclusive tem, eu não sei se a ideia é pegar ois, mas se pegar o exis, eu acho que tem muita, muito ponto de melhoria em homem, tá? a forma que chama política, decision e e afins, acho que tem que, não sei se vai ser o momento agora, mas talvez precise alterar algumas políticas para que eles se encaixem no processo.

**Renato Filippelli:** Mas de novo, né, isso a questão de plataforma, quem tem que chamar ou não, na prática continua mesmo. Os entry points, mais explicitamente assim.

**Marcelo Lucio Onofre Nogueira:** Ah, mas é show de bola.

**Renato Filippelli:** Acho que o ganho é justamente esse.

**Vinicius Rodrigues:** Ô,

**Marcelo Lucio Onofre Nogueira:** Вот.

**Vinicius Rodrigues:** ô,

**Marcelo Rodrigues (Marcelinho):** É,

**Vinicius Rodrigues:** ô,

**Marcelo Rodrigues (Marcelinho):** a gente já tem algumas situações que,

**Vinicius Rodrigues:** Renato,

**Marcelo Rodrigues (Marcelinho):** tô desculpando,

  
  

### **00:40:10**

  

**Vinicius Rodrigues:** pode seguir, pode seguir, pode seguir. Yeah.

**Marcelo Rodrigues (Marcelinho):** eh, a gente já tem umas situações, algumas situações que a tectil acaba acaba fazendo porque a plataforma não suporta, não tem problema. Acho que é isso aí a gente começar a ver. E aí o ponto é que estando ali centralizado, dá para compartilhar isso daí, não deixar algo localizado realmente, né? Eh, mas a ideia é que a gente eh modularize bem isso daí, né? Então, um diretório de auto, um diretório de home e aí lá dentro tem um code, então se você quiser mexer, tem uma independência, não precisa no time core ali ficar toda hora provando tudo. A gente tá usando essa abordagem inclusive no já no orquestrador também, né, de localizar o Code, acho que evoluiu muito, as ferramentas evoluíram bastante, né, com mono né, acho que agora ajuda muito. Так.

**Vinicius Rodrigues:** Tenho só uma dúvida, eh, eh, só para aproveitar esse esse esse case, né, da gente fazer a migração completa de um projeto para outro para reaproveitar o código.

  
  

### **00:41:08**

  

**Vinicius Rodrigues:** É, por qual motivo a gente não simplesmente trocou o nome do projeto e aí fez as alterações no próprio projeto, sabe? essa essa estruturação que você fez de isolar os consumers e aí ter módulos ali dentro, módulos por BU,

**Renato Filippelli:** É,

**Vinicius Rodrigues:** Ok,

**Renato Filippelli:** hoje a gente não tem uma feature cliditas para isso.

**Vinicius Rodrigues:** velho.

**Renato Filippelli:** Acho que é mais esse envolvimento do time de plataforma que a gente vai precisar, sabe? Essa é a primeira barreira. A segunda, a gente conviver com o ambiente atual e como que fica o a nova, né? Eh, assim, ou nessa verdade que você trouxe ou vai ou racha. Aqui a gente tem um pouco de controle, talvez nem tanto, mas tem mais controle. O Cong consegue direcionar, a gente consegue subir a aplicação num lugar ou no outro.

**Vinicius Rodrigues:** Não,

**Renato Filippelli:** É mais nesse cenário.

**Vinicius Rodrigues:** boa imitações técnicas.

**Renato Filippelli:** Beleza, gente, muito obrigado a todos. Vamos conversando aí.

**Vinicius Rodrigues:** Vale,

**Gustavo Bertolino:** Valeu,

**Vinicius Rodrigues:** valeu, gente.

**Mateus Alcova:** Valeu, galera. Yeah.

  
  

### **A transcrição foi encerrada após 00:42:29**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
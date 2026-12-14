# ð Anotações  

 20 de jan. de 2026

## Arquitetura Creditas - Orquestração

Convidados [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com)

Anexos [Arquitetura Creditas - Orquestração](https://www.google.com/calendar/event?eid=NXRiZzZqanUwbjJ1NjE1aXUwNGRuNDc4bG0gZWR1YXJkby5tYWNhbkBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.5do177irfvou) 

  

### Resumo

Eduardo Maçan conduziu a reunião apresentando Jonattas Pedroso, Aurélio Saraiva, Ronaldo Dias e Sérgio Orugian Scudelari Telles e introduziu a visão da nova arquitetura de orquestração, motivada pela fragmentação da plataforma atual e o objetivo de centralizar todos os pedidos de empréstimo em andamento na entidade *Loan Application*. Ricardo Forcano Garcia sintetizou os princípios arquiteturais, que incluem o uso de componentes reutilizáveis, multicanalidade e a visão única do cliente para o *cross-sell*, enquanto Ana Lucia e Aurélio Saraiva detalharam a função do *Loan Application* como o mantenedor do estado e as diferenças entre *Macro Workflow* (jornada do cliente) e *Micro Workflow* (regras internas dos componentes).  
  
Jonattas Pedroso apresentou a iniciativa de arquitetura em Insurance, focada na migração para um modelo de autoatendimento e integração com o ecossistema Creditas devido aos altos custos e baixa velocidade do sistema legado, com o objetivo de lançar um MVP até o final de março. Ronaldo Dias e Eduardo Maçan discutiram o progresso da modernização em Auto e Home Equity, que enfrentavam problemas de orquestração e a limitação do Camunda, motivando a transição tecnológica para o Temporal IO devido ao seu custo e flexibilidade, visando a construção de uma nova jornada *end-to-end* em Auto e alinhamento com a nova visão arquitetural em Home Equity.  
  
Ricardo Forcano Garcia e Ana Lucia discutiram os próximos passos, incluindo o refinamento do design arquitetural, a priorização de componentes e a estruturação de reuniões futuras focadas nas frentes de Seguros, Auto Equity, Home Equity e a modernização do *Las* (pós-originação), garantindo uma visão integral do programa.

### Detalhes

  - **Estado Inicial e Apresentações** Eduardo Maçan mencionou uma complicação com uma coleta de sangue em dezembro que resultou em um grande hematoma em seu cotovelo, obrigando-o a usar compressão ([00:00:00](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.wdf8gvb2q5fq)). O time comentou sobre o clima pós-chuva, preferindo o clima fresco ao calor anterior e discutindo a necessidade de chuva prolongada para reabastecer as reservas de água de São Paulo ([00:05:27](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.fkse0a7h8mpm)). Eduardo Maçan iniciou as apresentações, explicando que a reunião abordaria a arquitetura de orquestração, e apresentou Jonattas Pedroso (Principal em Insurance), Aurélio Saraiva, e Ronaldo Dias (Manager que cuidou dos Tiger Teams de Autos e continuará o tema em Home), além de dar as boas-vindas a Sérgio Orugian Scudelari Telles (Principal de Insurance) ([00:07:35](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.6gmqyfpkgtey)) ([00:10:43](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.1r3fyvs6uud7)).
  - **Motivação e Visão da Arquitetura de Orquestração** Eduardo Maçan destacou a necessidade de abordar a fragmentação da plataforma atual, onde a "fonte da verdade" está em locais separados, dificultando o *cross-sell* e impactando a implementação de novas funcionalidades ([00:10:43](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.1r3fyvs6uud7)). A proposta é criar uma arquitetura unificada de orquestração e da fonte da verdade para pedidos de empréstimo, focando em componentes de experiência reutilizáveis e uma abordagem multicanal. O objetivo central é ter todos os pedidos de empréstimo em andamento centralizados em *Loan Application* (entidade/API) ([00:11:49](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.4tbh7wok4d2q)).
  - **Princípios da Nova Arquitetura** Ricardo Forcano Garcia sintetizou que os princípios fundamentais incluem a migração para uma arquitetura baseada em componentes reutilizáveis para reduzir custos, melhorar segurança, complexidade e resiliência. Ele também identificou a multicanalidade, que significa manter o estado da jornada do cliente independentemente do canal, permitindo que a jornada continue em diferentes canais. Eduardo Maçan acrescentou que a uniformidade arquitetural é importante para ganhar mobilidade e agilidade em engenharia entre as BUs, reduzindo o *onboarding* ([00:16:23](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.p4gi62ug9v9z)). Ricardo Forcano Garcia adicionou o princípio de ter uma visão única do cliente para avançar na estratégia de *cross-sell* ([00:18:15](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.a82kd1buqpax)).
  - **O Conceito de** ***Loan Application*** **e Componentes** Ana Lucia esclareceu que *Loan Application* é uma API que armazena o estado de uma operação em andamento (por exemplo, cliente preencheu celular, passou por análise de crédito), agindo como o mantenedor do estado, e não contém os componentes reutilizáveis. Ela exemplificou que domínios como *Trust* (validação de identidade) e *User Account* (dados do usuário) possuem seus próprios conjuntos de componentes, como biometria, documentoscopia e dados de contato ([00:20:15](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.jyv6gyq5fgvw)). Ana Lucia mencionou lições aprendidas em consignado, onde faltou um orquestrador único, o que dificulta a extração de uma visão analítica unificada da jornada e a visão de *troubleshooting* ([00:14:55](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.48jl7wyuucti)).
  - **Macro e Micro** ***Workflows*** Aurélio Saraiva detalhou a diferença entre *Macro Workflow* e *Micro Workflow* ([00:21:40](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.h0r10cepoje9)). O *Macro Workflow* trata da jornada do cliente e do ciclo de vida da proposta, sendo agnóstico às regras detalhadas dos componentes (por exemplo, biometria e documentoscopia), sabendo apenas que precisa deles. O *Micro Workflow* é encapsulado dentro dos componentes (como biometria ou análise de risco) e gerencia as regras de negócio internas, como o número de tentativas e reprocessamento em *background* ([00:22:40](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.uuk6jox3wlc6)). Aurélio Saraiva confirmou que os componentes são únicos para vários produtos e que o *Macro Workflow* é a primeira camada de orquestração ([00:24:56](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.n3x1fa396yqz)).
  - **Visão de Cliente Única e Reutilização de Componentes** Ana Lucia usou um cenário de consignado para ilustrar a falta de inteligência nos componentes, onde a mesma jornada é apresentada a todos os clientes, mesmo que a documentoscopia já tenha sido realizada e seja válida, o que é ineficiente e custoso ([00:26:19](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.dwomrkmafd0q)). Ricardo Forcano Garcia ligou isso ao princípio de ter uma visão única do cliente, garantindo que as informações do cliente estejam disponíveis para qualquer jornada ou produto ([00:27:44](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.6kzj8vtbh0n5)).
  - **Arquitetura Flexível para Agentes de IA** Ricardo Forcano Garcia introduziu a necessidade de pensar na arquitetura em termos de Agentes de IA, onde a arquitetura atual deve suportar a evolução para um mundo conversacional ([00:27:44](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.6kzj8vtbh0n5)) ([00:32:48](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.lytgl91xuet2)). Aurélio Saraiva concordou que o *Macro Workflow* deve ser o mesmo para a jornada com IA ou Web, mas as "caixinhas" de interação (componentes) mudarão de acordo com o canal (agente, *frontend* Web, tela Mobile) ([00:29:30](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.49budtmnp338)). Renato Zannon reforçou que a base do orquestrador atual permite grande flexibilidade para o futuro mundo dinâmico sem reescrever componentes ([00:33:51](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.u65wbje6kwcn)). Ricardo Forcano Garcia sugeriu que a mudança é de um *workflow* para um conjunto de estados que precisam ser validados (*Loan Application* armazena esses estados), permitindo que os processos sejam menos lineares e mais abertos ([00:35:14](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.r0nvajlq6ae1)).
  - **Atores Principais da Orquestração** Aurélio Saraiva identificou três atores principais: o **Orquestrador Central**, que define as regras do *workflow* e a próxima etapa, mas não executa tarefas; a **Loan Application**, a entidade principal que armazena todos os dados, o status e a referência da proposta, sendo a fonte da verdade; e o **Produto**, que consome o estado da *Loan Application* e executa as tarefas (incluindo as jornadas Web ou IA) ([00:37:01](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.t267yup467id)). Aurélio Saraiva reiterou que a *Loan Application* é fundamental para permitir a conversão de uma solicitação de empréstimo (por exemplo, de Auto para Home) ([00:38:15](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.8ho35wnjmftl)).
  - **Produtos Atuais e Componentização** A arquitetura de orquestração envolverá o Orquestrador Central e a *Loan Application* trabalhando em conjunto. Produtos como Auto, Home e Consignado chamarão componentes genéricos (por exemplo, Personal, Biometria, Price) e componentes de *Customer Journey* (coleta de biometria, assinatura de contrato) ([00:40:58](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.41gljhylpxyt)). Aurélio Saraiva esclareceu que a maioria dos produtos legados (como o Core Antigo) ainda são monolitos, mas a meta é alcançar um modelo onde idealmente apenas 20% do código seja específico do produto, e 80% seja chamadas para componentes reutilizáveis, um modelo já em uso em Consignado ([00:42:19](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.h3a3f1emk9lp)) ([00:45:03](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.yypgz3ees4k2)). Para Auto, componentes específicos como Vistoria de Veículo precisarão ser criados, mas poderão ser utilizados por outros produtos relacionados a Auto ([00:46:22](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.woxfeafclfp6)).
  - **Tecnologias de Orquestração** Aurélio Saraiva discutiu a transição do Camunda para o Temporal IO como tecnologia de orquestração. Ele explicou que o fluxo da Creditas não é linear (incluindo vai e volta, espera por eventos e saltos de etapas), o que não era bem suportado pelo Camunda (BPMN), que deixava o fluxo "engessado" ([00:47:46](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.19qos6tne9f9)). Renato Zannon e Ronaldo Dias explicaram que, embora o Camunda prometesse colaboração de times não técnicos, na prática isso não se concretizou, e a manutenção se tornou complexa e cara ([00:49:52](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.pd0vsrszglho)). Ana Lucia e Eduardo Maçan mencionaram o alto custo de licença (250.000 euros por ano) e infraestrutura (mais de 10.000 dólares/mês em AWS só para o Camunda de Home) do Camunda, motivando a busca por soluções mais flexíveis e com melhor custo-benefício como o Temporal IO ([00:50:58](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.uvwy8f2xufsu)).
  - **Iniciativa de Arquitetura em Insurance** Jonattas Pedroso apresentou a frente de Insurance, iniciada no meio do ano passado, para alinhar a estratégia sistêmica com a estratégia de negócio atual do produto. O principal motivador é o alto custo (em torno de 130 aplicações e $70.000/mês) e a baixa velocidade para atender às demandas de mercado, devido à infraestrutura apartada e antiga do produto, que foi adquirido pela Creditas ([00:54:20](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.ssnanrgoaqlf)). A iniciativa visa simplificar os sistemas, integrá-los completamente ao ecossistema Creditas (utilizando *Loan Application*, *assets*, *persons*) e alcançar a paridade tecnológica, aproveitando as plataformas existentes da Creditas para infraestrutura, segurança, resiliência e análise de dados ([00:56:46](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.p5k8jx6jg0gy)).
  - **Estratégia de Negócio de Insurance e Próximos Passos** O plano de Insurance é focado em migrar do modelo de força de vendas (*core business* anterior) para um modelo de autoatendimento (*self-service*), dando mais autonomia ao cliente para realizar a compra de seguros. A estratégia de arquitetura é construir essa jornada de *self-service* na nova arquitetura, e Jonattas Pedroso prevê o lançamento de um MVP no final de março ([00:59:03](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.nt2yo4z6avzw)). Eles estão reconstruindo e reaproveitando código "do zero", o que é uma reconstrução profunda e não uma simples migração ([01:01:37](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.3o7f4vxo4qyb)). Eduardo Maçan acelerou a agenda, passando rapidamente para Autos para garantir o feedback de Ricardo Forcano Garcia ([01:02:43](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.p1wytb3ouzim)).
  - **Progresso da modernização e desafios de orquestração em Auto** Ronaldo Dias detalhou o trabalho de dois "Tiger Teams" no quarto trimestre do ano passado para resolver problemas de orquestração e padronização em Auto, que anteriormente utilizava múltiplos orquestradores e executava orquestração fora deles. Eles também iniciaram um movimento para que *person asset low application* e *documents* se tornassem a fonte da verdade, afastando-se do monólito legado de Auto ([01:02:43](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.p1wytb3ouzim)). Embora o time tenha pivotado a estratégia devido a um caminho de estrangulamento, eles obtiveram avanços, como a correção de inconsistências em *persons* e o mapeamento de informações necessárias. O time também aproveitou a capacidade para migrar a parte de *BSP contracts* para a plataforma, que era um elemento vertical ([01:04:12](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.j6eyuq3bh4ob)).
  - **Nova Estratégia e Próximos Passos para Auto e Home Equity** A nova estratégia para Auto envolverá um olhar mais intenso para orquestração com um único orquestrador usando *LAAP*, o que exigirá ajustes ([01:04:12](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.j6eyuq3bh4ob)). Além disso, eles planejam a construção de uma jornada 100% nova, *end-to-end*, focada em um perfil mais simples para um MVP. Em Home Equity, as dores eram semelhantes às de Auto, incluindo baixa aderência e problemas de integração com plataformas, e o desafio da limitação sequencial do orquestrador Camunda. O time criou uma nova aplicação para integração síncrona com a plataforma, diminuindo a relevância do *homecore* (um *fork* do *core* de Auto) ([01:05:33](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.tgs3qcwj47as)). Eduardo Maçan mencionou que o trabalho em Home Equity foi interrompido porque estava seguindo um caminho diferente da visão de futuro identificada por Aurélio Saraiva ([01:07:05](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.kynpqt6qjoqp)).
  - **Próximos Passos e Consolidação de Iniciativas** Eduardo Maçan ressaltou a interrupção do trabalho em Home Equity por não estar alinhado com a visão de futuro, o que leva à definição de uma estrutura de *squads* para atacar o orquestrador e a implantação. Eles precisam refinar o design arquitetural, priorizar componentes e incluir a multicanalidade de agentes no plano ([01:07:05](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.kynpqt6qjoqp)). Além disso, a visão de programa é crucial para consolidar as iniciativas de Home Equity e Auto, que começaram em momentos diferentes, em um plano comum e consistente para todas as BUs, uma novidade de 2025 para 2026. Ricardo Forcano Garcia concordou com os próximos passos, destacando a necessidade de um design arquitetural e a visão integral do programa ([01:08:26](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.dwe4no3u58b7)).
  - **Estruturação de Reuniões Futuras e Tópicos de Arquitetura** Ricardo Forcano Garcia sugeriu tópicos de arquitetura para as próximas sessões, como o design arquitetural (*elas y el tob*) para Seguros, Auto Equity e Home Equity, entendendo o ponto de partida do monólito. Ele também gostaria de ver uma visão de custos, comparando os custos recorrentes de manutenção da plataforma legada versus a nova arquitetura, e uma análise de segurança, que deve melhorar ao migrar para a plataforma Creditas ([01:10:04](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.m4x04yr361mp)). Ele também propôs discutir o planejamento para o ano, avançando nos três frentes (Seguros, Auto Equity, Home Equity) de forma sequencial ou paralela, e a arquitetura do futuro, imaginando um cenário de longo prazo em 2028 ([01:12:35](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.eyo7bzgxa9ul)).
  - **Discussão sobre Abrangência e Foco do Programa** Ana Lucia questionou se as próximas reuniões deveriam focar apenas na jornada de contratação/originação (que envolve orquestração) ou se deveriam incluir a modernização do pós-originação, que se intersecta em pontos como *riscment* e *offer* e está contemplada nos planos com *Las* ([01:12:35](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.eyo7bzgxa9ul)). Ricardo Forcano Garcia respondeu que seria bom ter uma visão integral de tudo, mesmo que não fosse tão profunda inicialmente. Aurélio Saraiva enfatizou que deveria haver um monográfico exclusivo sobre *Las* (modernização e iniciativas dentro desse contexto), argumentando que, caso contrário, a discussão seria muito superficial, faltando o foco necessário para temas críticos de organização ([01:14:31](https://docs.google.com/document/d/1GvJraQgDcRXXpu2Jergz3fEYiCtw-IlVO6JKF5geSNM/edit?ouid=108913238464406425154#heading=h.hs75o6rio29p)). Ricardo Forcano Garcia concordou e propôs aproveitar os três *slots* do dia 29: o primeiro para Seguros, o segundo para Auto Equity e Home Equity, e o terceiro para a parte de *Las* e a arquitetura do futuro a longo prazo .

### Próximas etapas sugeridas

  - Eduardo Maçan irá refinar o design arquitetural e a priorização/identificação dos componentes.
  - Eduardo Maçan irá estruturar a visão do programa de modernização como uma iniciativa consistente para todas as BUs, consolidando as iniciativas em um plano comum.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=MJvN9oKTqGBfrNdpiKMNDxIROAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 20 de jan. de 2026

## Arquitetura Creditas - Orquestração - Transcrição

### 00:00:00

   
**Ana Lucia:** Bom dia,  
**Eduardo Maçan:** Olá, bom dia. Terminar de colocar a minha bandagem aqui. Dezembro, eu fiz uma coleta de sangue para fazer um teste de alergia e tive uma complicaçãozinha. Aí acho que deve ter estourado alguma veia e formou um hematoma gigante no meu cotovelo. Agora tô ainda há um mês já lidando, tentando reverter aqui e voltar meu cotovelo tamanho original. E Ronaldo,  
**Ronaldo Dias:** Já,  
**Eduardo Maçan:** bom dia.  
**Ana Lucia:** Caramba.  
**Eduardo Maçan:** É, tem que usar negócio de compressão aqui.  
**Ronaldo Dias:** pessoal.  
**Eduardo Maçan:** Comprei um muito pequeno, aí tive que cortar. Ele tá desfiando agora. Olá, Renato.  
**Renato Zannon:** Olá.  
**Ronaldo Dias:** Ah.  
**Renato Zannon:** E aí, Ronaldo? Bom dia. Quanto  
**Ronaldo Dias:** Bom dia. Sim, faz tempo.  
**Renato Zannon:** tempo?  
**Eduardo Maçan:** Já hoje acordei, saí dar uma caminhada, escorreguei bastante porque meu tênis de caminhada tá tá liso e e choveu.  
**Renato Zannon:** Hum.  
**Aurelio Saraiva:** E pessoal, bom dia.  
**Renato Zannon:** Bom  
**Eduardo Maçan:** Dia caí na besteira de ir pro parque.  
**Aurelio Saraiva:** Так.  
   
 

### 00:05:27

   
**Renato Zannon:** dia.  
**Eduardo Maçan:** O parque tava empossado ainda. Foi a viagem no pântano.  
**Renato Zannon:** É, pós-chuva tem isso. A vantagem é o clima, a desvantagem é isso aí.  
**Eduardo Maçan:** Tá bem fresquinho, bem  
**Jonattas Pedroso:** Gelo.  
**Eduardo Maçan:** gostoso.  
**Ronaldo Dias:** Bom dia. Deu uma virada,  
**Jonattas Pedroso:** Ja.  
**Ronaldo Dias:** deu uma virada boa de tempo, né? Não vou reclamar não. Prefiro esse clima do que o calorão que tava fazendo.  
**Renato Zannon:** É também.  
**Eduardo Maçan:** precisa ter pelo menos um mês desse clima para ver se a a reserva de água aqui de São Paulo dá uma uma  
**Aurelio Saraiva:** M.  
**Ronaldo Dias:** É, pelo menos aqui choveu ontem o dia inteirinho.  
**Eduardo Maçan:** respirada.  
**Ronaldo Dias:** Não, não tão forte, né? Mas choveu o dia inteirinho. Tem que chover desse jeito no cantareiro, né? Às vezes chove aqui, não chove lá.  
**Eduardo Maçan:** É, não é só chover, né? Tem que chover e e e ficar eh um tempo assim para para não evaporar tudo imediatamente, né?  
**Ronaldo Dias:** É,  
**Eduardo Maçan:** O solo tenta absorver.  
   
 

### 00:06:36

   
**Ronaldo Dias:** tem que ser uma chuva mais prolongada, né? O pessoal fala: "Não é uma chuva necessariamente muito forte e rápida. Ideal, é uma chuva que dure mais, né?  
**Eduardo Maçan:** E até essa neblina, neblina não, essa garoazinha e essa esse tempo nublado ajuda a manter assim esse até. Olá, Ricardo,  
**Ricardo Forcano Garcia:** Bom dia.  
**Eduardo Maçan:** bom dia.  
**Ronaldo Dias:** Bom dia,  
**Aurelio Saraiva:** E bom dia,  
**Ana Lucia:** Ja.  
**Aurelio Saraiva:** Ricardo.  
**Renato Zannon:** Bom dia,  
**Ricardo Forcano Garcia:** Tudo  
**Eduardo Maçan:** Tudo bem?  
**Ricardo Forcano Garcia:** bem?  
**Eduardo Maçan:** Só dar mais dois minutinhos porque o o Sérgio não tava no no invite, ele me apontou isso. Eu adicionei agora. Ele deve entrar, então só esperar mais dois.  
**Ana Lucia:** Não é o Sérgio. Sérgio. Vamos explicar pro Ricardo que Ricardo fez uma cara do Sérgio.  
**Eduardo Maçan:** É verdade.  
**Ana Lucia:** Não é outro Sérgio.  
**Ricardo Forcano Garcia:** serio. OK. OK.  
**Ana Lucia:** É o príncipe de benefícios.  
**Ricardo Forcano Garcia:** No está si fora serio tambén está però pensa que serio furió estar reun  
**Renato Zannon:** A gente tem que renomear esse Sérgio para Teles.  
   
 

### 00:07:35

   
**Renato Zannon:** Ele é o pis,  
**Eduardo Maçan:** É,  
**Renato Zannon:** ele não  
**Eduardo Maçan:** eu t  
**Ana Lucia:** Mas assim, mas eu acho que como aconteceu, a gente pode tocando e depois ele entra sem problema.  
**Eduardo Maçan:** que eu queria aproveitar o o comecinho aqui para apresentar algumas as pessoas que o Ricardo ainda não teve tanto contato. Então, o Sérgio vai entrar daqui a pouco, o Teles, Sérgio Teles, eh, ele é o principal de de insurance. Aí, vou pedir pro Jonatas dar um tchauzinho ali. O Jonathas Pedroso é o principal em Insurance. O Aurélio Analce o Ronaldo Dias, ele é um manager que tem cuidado de home e mais recentemente ele cuidou dos Tiger Teams que estavam implementando a primeira primeiro avanço na arquitetura de autos. Então ele vai seguir com esse com esse tema e o conhecimento que ele adquiriu já vai ser levado  
**Ricardo Forcano Garcia:** Ok,  
**Eduardo Maçan:** para para home na no no próximo passo.  
**Ricardo Forcano Garcia:** perfecto. para conos  
**Eduardo Maçan:** E acho que enquanto o Sérgio Teles não entrar, somos nóses aqui, os demais ou não também você já conhece bem. Eu vou iniciar aqui a a apresentação. Só um instantinho. Então, a ideia eh é a gente falar da da arquitetura de orquestração principalmente.  
   
 

### 00:09:14

   
**Eduardo Maçan:** E ela e ela tem um impacto maior, não exclusivo, mas bem maior na experiência ali das Bus e na originação, na, né? Depois ela tem algum impacto também, ela tem eh consequências ali para para pós originação, mas eh acho que o a grande transformação aqui acontece na arquitetura das BU que passam a usar uma coisa diferente. Então a ideia é falar um pouquinho sobre a orquestração. Depois, eh, bem resumido, a gente quer fazer two pagers aqui de cada uma da das iniciativas que a gente teve recentemente, a de insurance, que continua, né, que ela começou antes das demais e continua agora. Aos, que começou um pouco depois de Insurance e agora a gente também tá reformulando a luz dessa dessa orquestração. Eh, ela tá meio que começando simultaneamente com a proposta de orquestração. Então, já tão já tá bebendo dessa, dessa iniciativa, influenciando também essa iniciativa. e Rome rapidamente para dizer o que aconteceu no ano passado. Foi uma iniciativa que a gente começou,  
**Ricardo Forcano Garcia:** Mhm.  
**Eduardo Maçan:** interrompeu e depois com agora o novo contexto, em algum momento a gente vai retomar agora com novas definições. E aí um pouquinho dos dos próximos passos.  
   
 

### 00:10:43

   
**Ricardo Forcano Garcia:** OK. Perfeito.  
**Eduardo Maçan:** Ah, bom,  
**Ricardo Forcano Garcia:** Ja.  
**Eduardo Maçan:** a gente a motivação, a gente tem uma plataforma muito fragmentada, né? Hoje a fonte da verdade ela existe em lugares separados. E a gente tem dificuldade em em pensar coisas como cross cell, porque a gente tem que se conectar a múltiplos sistemas, as coisas não tão modeladas adequadamente. Então, e e mesmo que dentro de cada BU a gente já tem já sente algum impacto do eh na nas novas implementações, né? Então assim, chegou o momento da gente rever e a proposta é, como eu disse, a gente tem uma arquitetura. Ah, o Sérgio chegou aí, Sérgio, de um tchauzinho ali só para se identificar ali pro pro Ricardo DVC.  
**Sergio Orugian Scudelari Telles:** Ah, bom  
**Ana Lucia:** De novo Sérgio. Dei aquela confusão.  
**Sergio Orugian Scudelari Telles:** dia.  
**Eduardo Maçan:** É,  
**Sergio Orugian Scudelari Telles:** É,  
**Eduardo Maçan:** é o Teles.  
**Sergio Orugian Scudelari Telles:** tudo certo.  
**Ricardo Forcano Garcia:** Ha,  
**Sergio Orugian Scudelari Telles:** Bom dia, pessoal. Obrigado.  
   
 

### 00:11:49

   
**Eduardo Maçan:** Então,  
**Ricardo Forcano Garcia:** Ja.  
**Eduardo Maçan:** a ideia é a gente ter essa uma arquitetura unificada, né, de orquestração e da fonte da verdade da do dos pedidos de empréstimo e trabalhar os componentes de uma forma, né, os componentes de experiência de forma componentizada e reaproveitada, né, e introduzindo os elementos de arquitetura necessários pra gente ter uma abordagem multicanal, pra gente poder ter a, então, a, o que a a gente identificou aqui como central nisso. Primeiro ter dentro de Low Application, né, que é o a entidade que a gente tem, o conjunto ali de APIs que a gente tem, que expõe informações e a e a e a e APIs para alterar a o status de um de um pedido de empréstimo. Então, a gente a ideia é centralizar todos os pedidos de empréstimo em andamento na durante a fase de originação em la application. Eh, essa essas APIs e essa camada de orquestração, elas vão se influenciar, né? Então, a orquestração altera o estado de uma LAN application. Uma alteração feita por alguma outra API, por algum outro processo em Luan Application também influencia a orquestração, mas a ideia é que a fonte da verdade desses pedidos de empréstimo e andamento estejam todas dentro dessa entidade, dessa API, né, da da Longan Application.  
   
 

### 00:13:16

   
**Eduardo Maçan:** E do lado eh mais customer facing, eh que a as camadas que vão interagir nos diferentes canais, elas vão ter acesso ao mesmo estado de cada pedido de de empréstimo. Então assim, isso permite que a gente eh resolvidos algumas questões de experiência, a gente comece o processo num canal e continue no outro quando fizer sentido, né? porque a gente não tá mais atrelando a implementação verticalmente desde do estado da aplicação até a experiência com o cliente final, né? Então a gente tá fazendo isso separadinho. Isso eh a gente não incluiu eh eu não inclui aqui na naquela na nos two pagers a benefits, né? eh porque Benefits nasceu já utilizando todos esses esses componentes. Então, provavelmente vai ter em algum momento alguma adequação de benefits, mas eles já estão muito próximos do que a gente tá fazendo aqui. Inclusive benefits é uma fonte eh bastante importante de insumos para essa discussão que a gente tá tendo. Não, Lu, se você quiser complementar com alguma  
**Ana Lucia:** Não, acho que trazendo eh algumas lições aprendidas ali de consignado, né, para para compartilhar aqui, que até trouxe alguns insumos dessa visão de futuro consignado. Embora a gente tenha feito num modelo mais novo de arquitetura, tentando já usar boa parte disso, a gente teve uma questão de tempo, né?  
   
 

### 00:14:55

   
**Ana Lucia:** a gente tinha basicamente 40 dias para lançar um produto novo. Então, parte dessa estratégia a gente conseguiu fazer em consignado. Eh, um exemplo disso foi biometria e documentoscopia que a gente conseguiu fazer essa componentização, mas a gente não criou ali essa questão de um orquestrador único. E o orquestrador único, a gente sente hoje no dia a dia, né, a falta dessa visão até para coisas como uma forma unificada de extrair uma visão analítica do que tá acontecendo nessa jornada que o orquestrador tá, né, orquestrando, uma visão de trouble shooting e etc. Então, a gente, eu, o Sérgio aqui, o Edu, que também entrou agora aí, o Edu, ele foi principal de alto por muito tempo. Recentemente ele tá nas plataformas ali comigo. A gente junto com o Maçã e os meninos que hoje estão ali na trincheira das bios, a gente foi trocando essas experiências do que que deu certo em consignado, do que que a gente sente que faltou para ajudar a fomentar essa visão de Tubi, né? Acho que fic um pouco disso.  
**Eduardo Maçan:** Boa.  
**Ricardo Forcano Garcia:** OK. Só só para asegurar eh que entendo ben, eh volvendo a anterior eh mas só um segundo, os principios básicos do que queremos facer, entendo que son primeiro tratar de ir mudando a una arquitectura basada en componentes reutilizábles, no?  
   
 

### 00:16:23

   
**Ricardo Forcano Garcia:** Eu acho que eso es o principio fundamental desde o punto de vista de reducir costos, mellorar seguranza, reducir complexidor resilencia, todas esas variables en la medida que en lugar de tener arquitecturas verticales por producto podamos ter componentes reutilizables across products vamos a obtener en todos estos elementos não de eficiência, segurança, resiliência, etc. Então, entendo que isso é o princípio fundamental, o o primeiro, não? O o segundo entendo que eh esse punto de multicanalidade que entendo que quere decir mantener o estado da jornada de cliente para que independentemente do canal que o cliente está usando ese estado eh continua aornada en distintos canales, non? Eh, e está no se ha algúro principio básico e tratando de simplificar, pero por entender son os principios de o quem construi  
**Eduardo Maçan:** Acho tá bem sim,  
**Ricardo Forcano Garcia:** básic João.  
**Eduardo Maçan:** acho que tá bem sintetizado. a eu acho que a uniformidade da uma outra coisa importante é que a  
**Ricardo Forcano Garcia:** No.  
**Eduardo Maçan:** uniformidade dessa, dessa arquitetura também é talvez seja até um benefício, não um princípio, mas também permite que a gente tenha mais mobilidade e engenharia, porque hoje uma pessoa atuando no na BU de Insurance, eh, se ela migrar paraa BU de Autos, ela tem que aprender todo um ambiente completamente novo, uma arquitetura completamente nova.  
   
 

### 00:18:15

   
**Eduardo Maçan:** Então, ao a gente ter essa uniformidade arquitetural,  
**Ricardo Forcano Garcia:** Ok.  
**Eduardo Maçan:** a gente também ganha mobilidade de engenharia e agilidade para pra gente criar times, iniciativas como o Tiger Team que a gente teve, né? a gente reduz a o onboarding eh de todo mundo.  
**Ricardo Forcano Garcia:** No, tal vez o tercero eh principio é tener ter una visão única do cliente, não? Porque na medida que vamos a querer eh avanzar con crossell eh a futuro no que os clientes de seguros tengan produtos de crédito cliente de auto de home etc. importante una visica do cliente across products and channels ok solo para tener as ideas principais en mi cabe no enton reutilizables,  
**Eduardo Maçan:** Sim.  
**Ricardo Forcano Garcia:** mantener estado da jornada para poder ter una multicanalidade e e manter una visão visão única do cliente para poder avanar estrategia de crosser os principios básicos Eh, é una pregunta, non estou seguro de entender ben eh que inclui eh orquestas. Entendo que tenemos application son esos componentes reutilizables que son necesarios para poder dar un empréstimo que son expostos via API, no? Ego componentes customer facen son canales no orquestado entendo que es la fortornada cliente a lo largo funil noer esas llamadas ais entregar a los canales  
**Eduardo Maçan:** Sim. É, eu diria que é a o motor responsável, engine responsável por fazer o sequenciamento dessas ações.  
   
 

### 00:20:15

   
**Eduardo Maçan:** Mas não só isso, o Aurélio acho que vai começar falar um pouquinho mais sobre a orquestração em si no próximo bloco. Acho que a gente pode aprofundar mais nisso.  
**Ana Lucia:** É, e Low Application não tem os componentes. Não sei se foi isso que você entendeu, Ricardo. Lo application é basicamente uma API que guarda o que acontece dentro  
**Ricardo Forcano Garcia:** Ok  
**Ana Lucia:** de uma operação em andamento. Então, vai armazenando o estado daquela operação. Cliente preencheu celular, o cliente fez isso, o cliente, né, passou por uma análise de crédito.  
**Ricardo Forcano Garcia:** falando de mantener o estado, non é application.  
**Ana Lucia:** Isso é,  
**Eduardo Maçan:** Esatto.  
**Ricardo Forcano Garcia:** OK.  
**Ana Lucia:** e os componentes, cada domínio tem um conjunto de componentes que servem esse domínio. Então, trust é um domínio de validação de identidade e confiabilidade que tem biometria e documentoscopia, por exemplo. user account, né, que a parte de usuário, vai ter a parte de dado de contato. Hoje não tem, né, mas vai ter a parte de dado de contato da esteira, de endereço e por aí vai. M.  
**Ricardo Forcano Garcia:** No, no está claro en este deseo componentes estarían debaixo de orquesta, então e a orquesta estaria conectando conos componentes, não?  
   
 

### 00:21:40

   
**Eduardo Maçan:** Sim. É,  
**Aurelio Saraiva:** É,  
**Ana Lucia:** Sim.  
**Aurelio Saraiva:** eu acho que nos próximos slides eh vai mostrar um pouquinho mais eh  
**Eduardo Maçan:** é  
**Ricardo Forcano Garcia:** Vamos, vamos,  
**Aurelio Saraiva:** onde que  
**Ricardo Forcano Garcia:** vamos, perdonar.  
**Eduardo Maçan:** esse esse esquemático aqui foi mais para dar ideia de que Long Application é o estado que tá na base e no  
**Aurelio Saraiva:** também  
**Ricardo Forcano Garcia:** Ok,  
**Eduardo Maçan:** topo, no customer face estarão os componentes de experiência.  
**Ricardo Forcano Garcia:** ok.  
**Eduardo Maçan:** Então eu vou passar a bola pro Aurélio agora.  
**Aurelio Saraiva:** tá? É bom, eu só trouxe um slide aqui só pra gente falar, por exemplo, da diferença de dois tipos de de workflow que a gente tem, tá? A gente tem hoje, eh, macro workflow, tá? E microrkflow, tá? Qual que é a diferença? Quando eu tô falando de macro workflow, né? Eu tô falando da jornada do cliente. Olha, né? Ele vai preencher, ele precisa preencher primeiro esses documentos, depois enviar um, enviar um arquivo lá com a foto da sua do seu documento identidade, um comprovante de endereço.  
   
 

### 00:22:40

   
**Aurelio Saraiva:** Depois ele precisa fazer biometria, depois ele precisa passar para uma análise de de crédito, né? Ou seja, né? É o conjunto macro, né? Eh, da orquestração do cliente em si, tá? Basicamente é o ciclo de vida da proposta, né? Ela tem um início, meio e fim, né? em si, tá? Eh, ela é uma diagnóstica, ela não conhece regras a fundo dos detalhes, ela não sabe como a biometria funciona, ela não sabe como documentoscopia funciona. Ela ela sabe o seguinte: olha, aqui eu preciso de uma documentoscopia, aqui eu preciso de uma biometria, tá? Eh, e aí a gente tem o outro ponto aqui que é microrkflow, né, que aí são os componentes em si, né? Ou seja, eu tenho um componente de biometria, eu tenho um componente de documentoscopia. Eh, esses componentes eles são autoconto, auto eh são encapsulados, né, com as suas próprias regras de de negócio. Então, ele sabe quantas vezes ele tem que tentar a validação de biometria, sabe quantas vezes ele tem que fazer uma uma retentativa, talvez de algum processo em background, alguma chamada de IPI com fornecedor externo, né?  
   
 

### 00:23:49

   
**Aurelio Saraiva:** Então, eh, aqui eu tenho dois modelos, tá? Então, macroorkflow e microorkflow. Aí, se puder, mostra lá o próximo aí, só para exemplificar aqui, tá? Quando a gente tá falando de de orquestração, tá?  
**Ricardo Forcano Garcia:** Mhm.  
**Aurelio Saraiva:** A gente tá falando dessa primeira camada de cima aqui que é o macroorkflow, né? Onde me fala o seguinte: "Olha, eu tenho que fazer autenticação depois a biometria, aí eu tenho uma tomada de decisão se eu vou para documento ou vou para uma ação manual do consultor, né? Eu tenho várias pequenas etapas, né?  
**Ricardo Forcano Garcia:** Okej.  
**Aurelio Saraiva:** E aí eu tenho o microorkflow, que é, por exemplo, nessa caixinha ali, análise de risco, né? Eh, como ela funciona, ela tem um workflow também e é um workflow daquele componente, daquela estrutura. Como ele funciona, eh, o a orquestração principal, ela não conhece esses detalhes aí, tá?  
**Ricardo Forcano Garcia:** Okej.  
**Aurelio Saraiva:** Então, eh, e aí por que que isso aqui é importante para essa definição aqui, tá? Eh, quando a gente tá falando de orquestração, né, dos componentes de acredita, a gente tá olhando a orquestração da primeira camada, macroorkflow.  
   
 

### 00:24:56

   
**Aurelio Saraiva:** A parte que é microorkflow, né, é responsabilidade dos domínios. Aí cada um tem a sua própria estratégia ali de eh nesse momento, né, de como é que eles resolvem essas chamadas aí, né? Por quê? Porque eu dei chamado empar de fornecedor, eu tenho tentativa com eh reprocessamento de de AWS com SQS, né? Eu tenho várias outras regras de negócios que a gente precisa, que é do domínio daquele daquele componente em si, tá? Então assim, para quem tá pro produto é uma caixa preta.  
**Ricardo Forcano Garcia:** no entendí entend perfectamente desde punto de vista do principio de ter componentes entendo que por un lado quem una orquesta reus que podemos utilizar para diferentes jornadas de diferentes productos idealmente no má en os microrflows tambén vamos a tener componentes como biometría por exemplo sería un microorflow entendemos utilizables  
**Aurelio Saraiva:** Sim,  
**Ricardo Forcano Garcia:** entre distintos productos Não.  
**Aurelio Saraiva:** sim, sim. Dentro de de biometria, né? Ele é um microorkflow, né? com sua próprio regra encapsulada para vários produtos, né? E aí ele tem parametrizações, né?  
   
 

### 00:26:19

   
**Aurelio Saraiva:** Eh, para fazer alterações. Ah, preciso que faça três tentativas, duas tentativas ou se interar o produto, eu preciso um fornecedor diferente ou o não sei, né? Eh, várias regras diferentes para cada para cada componente em si,  
**Ricardo Forcano Garcia:** Sì.  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** Si, o digo porque você mencionou que os microrflows eh son de dominios, não eh entendo que ellos gerencian os microbflos de acordo con reglas de negocio de cada dominio o componente único para todos.  
**Aurelio Saraiva:** O componente é único. Sim. O componente é único para todo mundo.  
**Ricardo Forcano Garcia:** OK.  
**Aurelio Saraiva:** Sim.  
**Ana Lucia:** E hoje, só compartilhando um cenário real, né? Eh, por exemplo, em consignado, a gente fez biometria e documentoscopia dessa forma. o resto da jornada não, mas hoje e falta a gente adicionar mais inteligência nesses componentes pra gente ter, por exemplo, uma jornada onde eu identifico que o cliente entrou, eu já tenho um documento salvo na base e ainda é válido.  
**Ricardo Forcano Garcia:** Hm.  
**Ana Lucia:** Então eu enquanto componente que sei retornar pra Bill falando assim: "Olha, você não precisa coletar documentoscopia, tá aqui o ID do documento, só usa".  
   
 

### 00:27:44

   
**Ana Lucia:** Então,  
**Ricardo Forcano Garcia:** Claro, iso conecta con o terceiro principio que eu trataba de falar antes de a visão única do cliente,  
**Ana Lucia:** É,  
**Ricardo Forcano Garcia:** não?  
**Ana Lucia:** hoje  
**Ricardo Forcano Garcia:** Que en todo momento você tenha a informação do cliente disponível e para qualquer jornada de qualquer produto, não?  
**Ana Lucia:** na prática inconsignado todos os clientes vem a mesma jornada com o mesmo tamanho  
**Ricardo Forcano Garcia:** Ok,  
**Ana Lucia:** praticamente de jornada, mesma complexidade, mesmo custo pra gente. Então o cliente já tá aqui dentro, eu tenho dado, tenho coisa e peço de novo pro cliente. Isso é ruim, né? M.  
**Ricardo Forcano Garcia:** un timo comentario anterior Aurelo, no para agora mesmo, mas pensando a futuro euo que está distinado entre macroflows e microrflow orquestra versus microetapasem comenar a pensar  
**Aurelio Saraiva:** Угуm.  
**Ricardo Forcano Garcia:** en equivale en mundo de AI agents, no? Eh, a medida que os agentes de van a comenzar a facer partes eemos queguna manera replicar esta arquitectura para caso deentes, no? que manera ser entendo que orquesta conecta con avis multiente no como tenemos un una jornada multiente que os microgórfolos serentes especialistas que están tareas concretas elis mesmo o el llamando API de estos componentes de los microorfow No,  
   
 

### 00:29:30

   
**Aurelio Saraiva:** Não, mas essa essa essa é a ideia mesmo,  
**Ricardo Forcano Garcia:** Sì.  
**Aurelio Saraiva:** tá, Ricardo, por exemplo, é que não tá claro aqui, né? Mas, por exemplo, esses essas caixas aqui que são vermelha, né, são né, eh, são de certa forma as interações com o usuário,  
**Ricardo Forcano Garcia:** Угуm.  
**Aurelio Saraiva:** tá? Então, são componentes com usuário. Não necessariamente aqui eu tô falando que é é um componente web ou mobile, tá? Aqui eu tô falando, ó, eu tenho uma interação com o usuário de autenticação, eu tenho uma interação com o usuário final de biometria. Eh, dependendo do canal, a gente vai para um caminho de um componente web. Dependendo do canal, eu vou para um agente especializado em biometria ou um agente especializado em coleta. E aí sim, né, o agente é especializado com seu próprio micro workflow, né, para lidar com essa a coleta do documento, né, e seguir pra próxima etapa, né? Então assim, a macroorkflow ela é igual, né,  
**Ricardo Forcano Garcia:** Okay.  
**Aurelio Saraiva:** tanto para jornada com IA quanto paraa web, provavelmente, né, só que essas caixinhas aqui elas vão mudar de acordo com o canal, né?  
   
 

### 00:30:35

   
**Aurelio Saraiva:** Se eu tiver falando com uma IA, né, é um agente. Se eu tiver na web, é um componente frontend. Se eu tiver no mobile, né, uma uma interação lá de uma tela,  
**Ricardo Forcano Garcia:** Si,  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** eu eu concordo, só un comentario e que que creo eu acho que pode haver una diferencia també la jornada porque eh o deseño actual daornada eh como estamosendo  
**Aurelio Saraiva:** Угу.  
**Eduardo Maçan:** M.  
**Ricardo Forcano Garcia:** ahora mismo no con los fronts de los canais deseno del workflow de la jornada es un deseo moito lineal, não tira una etapa, passa etapa,  
**Eduardo Maçan:** Sì.  
**Ricardo Forcano Garcia:** pasa etapa, passa etapa e dirigido dessa maneira, não? Eh, conforme vaiamos mudando a mundo conversacional a través de agentes de front  
**Aurelio Saraiva:** Угу.  
**Ricardo Forcano Garcia:** conversacionais, eu acho que talvez pode ser que não todas as jornadas sean tan lineales, não? na medida que está tendo una conversa natural con una eh workflow ser un workflow único lineal pode de repente ha otras combinaes de os mesmos elementos que estamos orquestando aquí una secuencia distinta no dependendo o que o cliente quere en cada momento a través da conversa conente  
**Eduardo Maçan:** Sim.  
   
 

### 00:31:59

   
**Ricardo Forcano Garcia:** algo para ir pensando  
**Aurelio Saraiva:** Uhum. Sim. Inclusive, eh,  
**Eduardo Maçan:** en  
**Aurelio Saraiva:** inclusive tem em outros slides até é que esse desenho acabou não ficando muito muito claro, né? Mas a nossa jornada na acredita, ela não é linear, né? A nossa, inclusive, a jornada de de contratação, ela não é linear. Eu tenho vários vai e voltas, né? Eh, em etapas, né?  
**Ricardo Forcano Garcia:** M.  
**Aurelio Saraiva:** Eu tenho mudança de alteração de fluxo de acordo com o perfil cliente, de acordo com algumas regras, tá? Então esse essas caixinhas elas elas podem eh mexer bastante, não é um BPM, né, normal, como a gente tem assim, né? Eh, acaba parecendo que é muito linear, mas a nossa a nossa jornada ela é bem dinâmica,  
**Ricardo Forcano Garcia:** E hai refluxos,  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** non?  
**Aurelio Saraiva:** Isso é que eu não consigo representar aqui porque é muita coisa da nossa nossa representação,  
**Ricardo Forcano Garcia:** Eh, non,  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** non entendo, entendo.  
**Aurelio Saraiva:** Mas sim.  
   
 

### 00:32:48

   
**Ricardo Forcano Garcia:** Buon punto. Mas, mas de novo, o meu comentário,  
**Aurelio Saraiva:** Uhum.  
**Ricardo Forcano Garcia:** eu acho que vai un pouco máis alá, máis allá, non? desde punto de vista de que incluso con refluxos e o workflow es  
**Eduardo Maçan:** Ja.  
**Ricardo Forcano Garcia:** determinista, no? Eh,  
**Aurelio Saraiva:** Sì,  
**Ricardo Forcano Garcia:** en cada momento está determinado unívocamente o que va a pasar, non?  
**Aurelio Saraiva:** sì.  
**Ricardo Forcano Garcia:** Eh, en o mundo conversacional pode ser máis aberto, non? Eh, pode haber saltos porque de repente o cliente estaba facendo a jornada de home equity, a inventar, non?  
**Aurelio Saraiva:** Mhm.  
**Ricardo Forcano Garcia:** eh e de repente decide que no quere ter eh aa casa como garantía, mas que estaría conforme con tener eh o seu carro,  
**Aurelio Saraiva:** Угу.  
**Ricardo Forcano Garcia:** o seu auto como garantía e de repente podemos saltar da jornada de jornada de auto, no? Eh, trasendo todo o que o cliente fiz previamente, non? Es tipo de cambios entendo que ahora mismo en canais no son posibles,  
**Eduardo Maçan:** Sì.  
**Ricardo Forcano Garcia:** no pensando en vamos a introducir os agentes conversacionais  
**Aurelio Saraiva:** Não,  
   
 

### 00:33:51

   
**Ricardo Forcano Garcia:** deberíamos pensar una arquitectura que podiro, no flexible, aberta  
**Aurelio Saraiva:** não. Perfeito. Vamos,  
**Eduardo Maçan:** É aí.  
**Aurelio Saraiva:** vamos estudar um pouquinho mais essa esse ponto aí. A gente analisa e ajusta para suportar esse tipo de de interação,  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** aí a gente fala  
**Aurelio Saraiva:** Mas acho que o ponto principal aqui é é uma vez que a gente centraliza tudo, todos os os dados do cliente num componente centralizado, independente do produto, né, isso facilita muito a gente fazer essas mudanças, como você citou,  
**Ricardo Forcano Garcia:** esatto.  
**Aurelio Saraiva:** né?  
**Renato Zannon:** É, o que eu ia comentar é que a gente chegou a a discutir um pouco,  
**Eduardo Maçan:** M.  
**Renato Zannon:** não exatamente sobre agentes, mas sobre não linearidade no fluxo e resolução de de dependências, etc. Tem até um ponto, acho que um ponto ótimo aqui entre eh quão flexível a gente quer deixar o workflow versus complexidade na hora de decidir para onde jogar o usuário na próxima, né, falando no fluxo tradicional. e quanto que a gente quer pensar em um workflow que seja independente de canal, né? Acho que tem a gente acabou chegando, né, num consenso de que pelo menos curto prazo faz sentido a gente ter um workflow um pouco mais direcional do tipo, vamos fazer isso, depois isso, depois isso, eh, mas que a base do orquestrador ela permite uma flexibilidade muito grande,  
   
 

### 00:35:14

   
**Renato Zannon:** sempre ter que reescrever os componentes depois. Então acho que independente da gente não estar num mundo dinâmico ainda com esse desenho, a gente não precisa repensar a arquitetura como um todo para conseguir chegar nesse mundo numa numa etapa  
**Ricardo Forcano Garcia:** Exacto. Exacto.  
**Renato Zannon:** futura.  
**Ricardo Forcano Garcia:** Ese era exactamente o meu punto, non? Pero entendo que agora mesmo estamos focados en esta forma porque precisamos ter a corto prazo como eh diso eu queremos comenzar a  
**Aurelio Saraiva:** Mhm.  
**Ricardo Forcano Garcia:** pensar una una forma de entenderlo es que en lugar de tener unaornada que vas cubriendo etapas puedes tener refluxo volves a jornada cubrir etapas de forma como workflow extremo conentes e você tenderia eh um conjunto de estados do cliente e o que você precisa validar um set de estados que cumpliu la documentação, la biometria, que cumplió aprobação de risco, etcétera, non? Mas eh como como iso ocurriu pode ser de diversas maneiras, não desde a orquesta que vea conversa con cliente,  
**Aurelio Saraiva:** Угуm.  
**Ricardo Forcano Garcia:** non? Então es como mudar de um workflow a un conunto de estados, non? E quando todos os estados han sido validados, então o o empréstimo pode ser entregado ao cliente, não entendo que un poco como eh o punto es precisamente o que não falou, não como a arquitectura que estamos criando ahora mismo eh la facemos con esa flexibilidade para o futuro, aunque ahora mismo os workflow sean más lineales, má que cuando queramos romper esa linealidar por estados do cliente, que eso ser fácilmente eh feito con con orquestas adoconentes que estamos creando,  
   
 

### 00:37:01

   
**Ricardo Forcano Garcia:** non?  
**Eduardo Maçan:** Perfeito. Passando pra próxima.  
**Ricardo Forcano Garcia:** Ok.  
**Aurelio Saraiva:** Eh, bom, aqui é só para exemplificar um pouco, né? Eh, a gente, basicamente a gente vai tem três, eh, são três atores principais aqui, tá?  
**Ricardo Forcano Garcia:** Угу.  
**Aurelio Saraiva:** A gente tem o orquestrador central aqui, tá? Esse orquestrador é onde vai ter as regras, né? Eh, de workflow ligado ao produto, né? Só que o orquestrador, né, ele, o orquestrador ele não executa, né? O orquestrador ele apenas diz qual que é a próxima etapa e diz o que o que deveria fazer uma vez que tal atividade foi concluída, tá? Então meio que ele vai ele vai liberando etapas, né, ou status, né, sobre o sobre o o a solicitação de empréstimo. E aí a gente tem aqui a a Long Application, né, eh como entidade principal, né, sobre a proposta. Então, ela que vai guardar os dados, eh, referência dos dados da pessoa, referência do da garantia, qual que é as condições eh ofertad pelos clientes para o cliente, né?  
   
 

### 00:38:15

   
**Aurelio Saraiva:** Quantas vezes, qual taxa de juros, né? Então, qual que é a etapa do processo,  
**Ricardo Forcano Garcia:** Угуm.  
**Aurelio Saraiva:** quais etapas cliente concluiu, quais etapas não concluiu, se ele assinou o contrato, se ele não assinou o contrato, são, ele vai guardar o status e tudo isso, né? E a gente tem o produto, né? O produto ele de certa forma ele tá consumindo a long, né? E e é o produto, né? A jornada do produto é que vai eh executar as tarefas conforme a o status da Long Application, né? Então, eh aqui dentro do produto eu posso ter várias jornadas, jornada web e jornada de IA, né? Eh, e todas elas estão consumindo da mesma fonte que é a Long Application, né? Então, a Long Application ela acaba sendo um papel central aí, né, para eh é uma foto, né, da a fonte da verdade aí sobre aquela solicitação de empréstimo, que aí sim eu posso transformar essa solicitação de auto, posso converter depois para para home, né, eh,  
**Ricardo Forcano Garcia:** Ok.  
**Aurelio Saraiva:** dentro do desse processo em si, tá?  
   
 

### 00:39:25

   
**Ricardo Forcano Garcia:** Então só un segundo, volvendo anterior de novo con esta avisado dos a futuro entendo que o que eu falaba de estados es residation tiene estados de o cliente pasó o no pasó en los diferentes elementos que son precisos para poder aprobar un empréstimo Eh, então iso debería ser eh común e válido para front tradicional o paraentes, no? Eh, e o que pode mudar a futuro es de novo que orquestrador central  
**Aurelio Saraiva:** Sì.  
**Ricardo Forcano Garcia:** que o que define próximo paso que os arquitectura deentes o principalmente de fronto a poco, no que no tanto un próximo paso definido que es una conversa que application definir etapas Não.  
**Aurelio Saraiva:** Sì. Sì. Uma vez que o agente vão completando alguma algumas atividades, né, eles comunicam aplication, olha, eu finalizei, finalizei a coleta de documento, finalizei biometria, né? E o orquestrador vai dizer: "Olha, tá preparado? Qual que é a próxima etapa? Preciso rodar uma política ou não, né? Eh, tá, tá como não aplication como fonte da verdade aí, né? Então assim, independente se é web, se é mobile, se é agente, todo mundo tem que comunicar l application eh a finalização de alguma tarefa,  
   
 

### 00:40:58

   
**Ricardo Forcano Garcia:** H  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** Ok.  
**Aurelio Saraiva:** Tá? Se quiser, eh, passa pra próxima. Ô, Marcel, acho que é eh é mais do mesmo desenho ali, tá? Mas eh o ponto é que é, beleza, a gente vai ter o orquestrador em si, né, junto com a Long Application, né, trabalhando em conjuntos, tá? application como fonte da verdade. A gente ainda tem aí as aplicações aqui, né, auto fim, home consignado, né, que a gente precisa são cada produtos aqui e eh e o e cada produto, basicamente, está chamando os componentes que a gente tem genérico, né? A gente tem o componente de personal, componente de biometria, a gente tem algumas atividades que são de backoffice, né, que depende de eh depende de ação manual da nossa operação interna para validar alguma coisa. os componentes de customer journey é aqui que são coleta de biometria, coleta de documento, né, assinatura de contrato, coleta de dados bancários, né,  
**Ricardo Forcano Garcia:** Ja.  
**Aurelio Saraiva:** eh os componentes aqui de price, né, que são as ofertas, a estrutura de decisão, né, que executa as políticas, né, eh, a parte de pagamento para fazer desembolso, né, comunicação.  
   
 

### 00:42:19

   
**Aurelio Saraiva:** Aqui eu exemplifiquei só alguns componentes, tá? a gente tem muitos outros componentes aí eh dentro dessa estrutura aqui, tá? Então, a quem é responsável por executar, né, é o produto ainda, né, quem diz da orquestação, eh, ela que diz o que que tem que ser feito, mas não necessariamente ela fala como que teve que ser feito.  
**Ricardo Forcano Garcia:** Humm. Então, entendo que por exemplo, se collemos autoequity, arquitectura antiga, que vamos a mudar agora, eh, estos componentes están dentro do produto em geral, talvez no todos, no, algunos deles,  
**Aurelio Saraiva:** É,  
**Ricardo Forcano Garcia:** no?  
**Aurelio Saraiva:** os componentes eles estão fora do produto como reutilizáveis, né? Mas eh o produto ele tá executando esses componentes com as suas configurações especificamente, né, para pro seu contexto.  
**Ricardo Forcano Garcia:** Má iso sucede ahora mismo con eh o core antigo  
**Aurelio Saraiva:** Eh, com o coro antigo, eh, eu diria que a maioria do cenário não,  
**Ricardo Forcano Garcia:** Men  
**Aurelio Saraiva:** alguns cenários, como Anal comentou aí, né, que a gente acabou utilizando biometria, documentoscopia no cenário antigo, né, conseguimos ir lá colocar esses componentes, né? Então assim, existe uma parte pequena que é utilizada, né, mas a grande maioria ainda é um grande monolito,  
   
 

### 00:43:43

   
**Ricardo Forcano Garcia:** exo poro que entendo que o que estamos tratando de fazer es para cada produto  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** identificamos componentes, non, que son reutilizables, que ten sentido ter e los vamos criando, non? Então, desde ese punto de vista, os productos monolíticos podemos ir eh reducéndolos, alerándolos, no? porque en lugar de ter todo dentro van a ir eh llamando a esos componentes cuando sea preciso. final todo ese proceso o que ho produto autoequity debería ser algo bastante pequeño, no seguirá sempre algo entendendo como producto aut producto autofin un porcentaje grande seram a component Não.  
**Aurelio Saraiva:** É, é isso aí. Eh, a, eh, ainda vai existir uma aplicação, ainda um serviço para cada produto, né? Então assim, eh, consignado tem uma aplicação, né, que é o um serviço exclusivo, né, e esse serviço é que chama os componentes genéricos, né, chama biometria, chama documentoscopia, né? Então, vai ter que ter um componente, a mesma coisa também, né? Porque às vezes eu tenho que transferir dados de um de um contexto para outro ou às vezes eu tenho algum parâmetro, algum dado que é muito específico contexto daquele produto, né, que eu preciso salvar, eu preciso orquestrar, né, eh,  
   
 

### 00:45:03

   
**Ricardo Forcano Garcia:** Exato.  
**Aurelio Saraiva:** que não necessariamente faz sentido eu criar alguma coisa genérica,  
**Ricardo Forcano Garcia:** Exacto.  
**Aurelio Saraiva:** né? Então, assim,  
**Ricardo Forcano Garcia:** Exacto.  
**Aurelio Saraiva:** sempre vai ter algum contexto mínimo aí, tá?  
**Ricardo Forcano Garcia:** En geral poderíamos falar de que vamos a passar de 100% monolito vertical do produto a un modelo que no extremo pode ser 20% específico do produto e 80% llamadas a componentes utilizables idealmente.  
**Aurelio Saraiva:** Sim, é algo que acontece hoje já com com o consignado, né?  
**Ricardo Forcano Garcia:** Não.  
**Aurelio Saraiva:** O consignado já é assim, tá? Eu diria que uns 20% ali é é coisa muito específica do produto. Eh, o restante é são coisas que são genéricas, né?  
**Ricardo Forcano Garcia:** Então segundo solo, mas tenemos então una visão e por exemplo con autoequity, não de que elementos van a ser ese 20%, que que cousas do do coreal van a permanecer como específicas do auto e ques ros componentes vamos aer porque non sei se vamos a tener que criar componentes novos para autoequity, imagino que tal vez si o ou vamos a simplemente a usar que existen para benfits  
**Aurelio Saraiva:** Eh, não, a gente vai usar o mesmo de benefício, né, também, tá?  
   
 

### 00:46:22

   
**Aurelio Saraiva:** Que a grande maioria utiliza é a mesma, mas a gente deve criar algumas coisas específicas para para auto,  
**Ricardo Forcano Garcia:** C  
**Aurelio Saraiva:** como por exemplo vistoria, né? Vistoria de veículo é só para veículo, né? Não serve para consignado. Então, a gente tem que criar um componente eh não significa que é um componente específico para para auto equity, né? Mas ele pode ser usado para autoet e para alto fim, que são dois produtos de alto,  
**Ricardo Forcano Garcia:** Exacto, exacto.  
**Aurelio Saraiva:** né?  
**Ricardo Forcano Garcia:** punto de vista ser creo euo que ser útil para má para ser para todo mundo si podríamos tener un aviso aunque sea un poco conceptual no cono detalle técnico del asis y del tub desde punto de vista de asis es un monolito no 100% porque estamos usando biometremplo no tal vez 80% monolit 20% algunas llamadas a componentes utilizadores e e que es o que está dentro do monolito como elementos funcionais como eh tu vi que va permanecer dentro de produto específico de autoeguit 20% que funções específicas a permanecer aí dentro e quais são todos os componentes utilizares que autoequity vai estar chamando. entend un poc no es do mapas euo que ser  
   
 

### 00:47:46

   
**Aurelio Saraiva:** Uhum.  
**Ricardo Forcano Garcia:** útil en un diso conceptual  
**Aurelio Saraiva:** Perfeito.  
**Eduardo Maçan:** passando. Eu ia fazer um comentário, mas eu faço no final. Você é em prol do tempo.  
**Aurelio Saraiva:** Não, se quiser pode avançar aqui. Já é só para explicar aqui outras coisas. Aí eu trouxe algumas coisas aqui que é algumas tecnologias que a gente vai utilizar, né? a gente vai tá olhando pro temporal IO, né, como uma opção. Eh, a gente usou o Camund aqui no passado, né? Eh, não sei se você conhece, Ricardo. Eh, é de uma empresa alemã, tá? é uma ferramenta de BPMN, né, para fazer orquestração. Mas é como a gente tinha comentado,  
**Ricardo Forcano Garcia:** No.  
**Aurelio Saraiva:** né, o nosso fluxo de credita, ela da acredita não é linear, né, ele é ele tem vai e volta, tem espera de evento, tem eu posso saltar para uma etapa, voltar para uma etapa, né? E isso não é como eu citei aqui, né? Não é um não é uma exceção, é uma regra.  
   
 

### 00:48:51

   
**Aurelio Saraiva:** É assim, né? Né? A gente tentou amarrar isso aí no passado com BPMN e fizemos muito fizemos muito mal aí o processo, né? E deixou o nosso fluxo mais inessado, né? Então a gente tá indo para uma abordagem aí com temporal IO,  
**Ricardo Forcano Garcia:** Да.  
**Aurelio Saraiva:** né? Para ser um pouco mais flexível aí, né? eh, e permitir a gente eh trabalhar em múltiplos canais,  
**Ricardo Forcano Garcia:** Ok.  
**Aurelio Saraiva:** eh trabalhar ordens de execuções diferentes, né?  
**Ricardo Forcano Garcia:** Ok.  
**Aurelio Saraiva:** Tá bom? Eh,  
**Ricardo Forcano Garcia:** F.  
**Aurelio Saraiva:** fala Renato. Tá, mudou.  
**Renato Zannon:** comentário rápido aí sobre o sobre o Camunda também. Acho que um ponto que é legal comentar com o Ricardo. Eh, no passado a gente tinha uma expectativa,  
**Aurelio Saraiva:** Ah,  
**Renato Zannon:** desejo de que times não técnicos pudessem colaborar na construção de workflows e tomadas de decisão sobre a ordem das coisas. Então o o Camunda tem essa essa promessa, né? O BPM e como um todo tem essa promessa.  
   
 

### 00:49:52

   
**Renato Zannon:** Na prática, o que a gente viu acontecendo é que isso não se realizava.  
**Ricardo Forcano Garcia:** Hm.  
**Renato Zannon:** o fluxo em si, ele ficava muito complexo, eh, a ponto de que ninguém não técnico conseguia entender. Eh, e o custo de manutenção daquilo pro time técnico ficava mais alto porque tinha uma indireção grande do que era executado na prática e o e o dia e o dia a dia do código. Então, acho que parte da tomada de de decisão aqui é até abrir mão dessa promessa de que a gente vai ter pessoas não técnicas tomando decisão sobre orquestração, eh, e para um mundo um pouco mais direto pro desenvolvedor aqui que eu tenho  
**Ronaldo Dias:** Na prática, na prática,  
**Ricardo Forcano Garcia:** Okay.  
**Ronaldo Dias:** em home, acho que é onde mais utiliza o Camundo ali, o time de BP modela os fluxos em BPMN, mas o time técnico traduz isso de uma forma mais sistêmica, porque o o a orquestração roda em cima desse desenho, né? Então, apesar representa o que foi feito por BP de uma forma um pouco diferente para funcionar sistemicamente, justamente para essa complexidade que o Zan descreveu.  
**Ricardo Forcano Garcia:** Ja, ja, ja.  
**Aurelio Saraiva:** É,  
**Ricardo Forcano Garcia:** Okej.  
**Aurelio Saraiva:** a gente a gente ainda usa a Camuda aqui aqui dentro, tá?  
   
 

### 00:50:58

   
**Aurelio Saraiva:** O Rome é o principal utilizador aí, né? Eh, o Ronaldo pode compartilhar depois alguns workflow aí de BPMN,  
**Eduardo Maçan:** Mas altos também tem.  
**Aurelio Saraiva:** né? Eh,  
**Ana Lucia:** S.  
**Aurelio Saraiva:** exemplificando a complexidade que é o uso do Camunda hoje, né?  
**Ana Lucia:** É, mas já foi feita uma mudança importante.  
**Ricardo Forcano Garcia:** Да.  
**Ana Lucia:** A gente pagava pelo Camunda, a gente não usava a versão free e a cobrança do Camunda era uma coisa absurda assim,  
**Aurelio Saraiva:** 250.000€ 1000€ por por ano.  
**Ana Lucia:** a cada e a cada fatura que vinha, a metodologia de cálculo mudava, então a gente não conseguia também ter previsibilidade do custo com camunda, era bem difícil. Yeah.  
**Ricardo Forcano Garcia:** Vale  
**Eduardo Maçan:** Mas ainda, mas ainda tem um custo relevante em AWS para manter o Camunda de home que acho que tá em mais de 10.000 000 mês.  
**Ronaldo Dias:** são é o só o RDS dele é ó por mês já foi bem mais a gente fez um trabalho  
**Eduardo Costa:** Yeah.  
**Ronaldo Dias:** bem robusto aqui de é redução de custo de infraestrutura, esse banco já chegou a custar uns 30 e poucos mil dólares.  
   
 

### 00:52:01

   
**Ronaldo Dias:** Então, reduziu bem, mas ainda assim é considerando o home,  
**Ricardo Forcano Garcia:** M.  
**Ronaldo Dias:** hoje é o custo de infraestrutura mais expressivo. É,  
**Aurelio Saraiva:** Eh,  
**Ronaldo Dias:** é, é esse servidor de, de banco de dados, essa aplicação.  
**Eduardo Maçan:** E isso até é uma coisa que a gente tá levando muito em conta na hora de decidir que o temporal IO também pode ser self  
**Ricardo Forcano Garcia:** Угу.  
**Eduardo Maçan:** hosted, ele é uma parte considerável dele é open source. Eh, mas dada essa experiência passada e as estimativas que a gente tava fazendo aqui, que o Aurélio tava buscando do eh de custos, parece que ir para uma solução cloud seria mais sensato, mas a gente ainda tava finalizando essa validação. Yeah.  
**Aurelio Saraiva:** Eh, aqui aí eu trouxe algumas tabelas de de referência apenas,  
**Ricardo Forcano Garcia:** Mhm.  
**Aurelio Saraiva:** né, pra gente se embasar para ajudar a tomar decisão depois aí se a gente vai para soluções oncy, né, self host ou ou contratar a solução em cloud, tá? Eh, essa aí eu peguei 250.000 leaders, é uma referência hoje da volumetria de autoet inteiro no mexe, né? Então, autoet entra mais ou menos 250.000 1000 L por mês, né?  
   
 

### 00:53:10

   
**Aurelio Saraiva:** Então, teria que fazer a estimativa de custo para todo creditor, tá? Mas ainda assim, ó, o investimento se for só para autoet seria 1.000 por mês, né? Claro, mais impostos aí ele tem que tem que ser calculado, mas ainda assim é muito mais barato do que eh manter uma infraestrutura interna e  
**Ricardo Forcano Garcia:** H  
**Aurelio Saraiva:** todas as pessoas envolvidas para manter isso rodando, né? Fora team. Aí a gente tem que fazer o cálculo final aqui de de tudo, né?  
**Ricardo Forcano Garcia:** Okej.  
**Aurelio Saraiva:** são valores de referência. E aí de orquestação é isso, tá? Eh, era bem alto nível pra gente passar como é que tá aí.  
**Eduardo Maçan:** E agora, eh, olhando, a gente teve três frentes de arquitetura, né, duas em andamento agora. E aí, só mega rápido aqui, um síntese de do de qual visão e onde a gente tá em cada uma delas e a gente já vai pros próximos passos aqui. Então, insurance, Jonatas.  
**Jonattas Pedroso:** Boa. Vamos lá tentar fazer super rápido aqui. Eh, a gente começou a revisitar um pouco do plano de seguros, né, mais ou menos no meio do ano passado.  
   
 

### 00:54:20

   
**Jonattas Pedroso:** O nosso motivador principal foi revisitar a estratégia sistêmica de acordo com a estratégia de negócio que a gente tinha dentro desse produto. Lembrando que esse produto é um produto com mais de 12 anos de vida, que obviamente a tecnologia não necessariamente acompanhou a estratégia de negócio, ou seja, a gente deixou bastante coisa ao longo do caminho, que é algo totalmente natural e precisava ser revisitado ao longo do tempo, né? Isso pra gente gera um custo muito alto ali de não só de infraestrutura, mas também eh de manutenção da das aplicações que a gente tem. Então a gente tem realmente números bem expressivos para manter o business de seguros de pé, tá? Em torno de 130 aplicações, um custo mais ou menos de 70.000 por mês. Isso falando de uma infraestrutura totalmente apartada da Creditas, pois esse produto ele foi adquirido ao longo do caminho. Então,  
**Ricardo Forcano Garcia:** M.  
**Jonattas Pedroso:** a integração entre o produtos de seguros com o restante daquele ditas que a gente tava complementando agora pouco com Aurélio é bem pouca, embora a gente tenha, tá? Não seja zero, é bem pouca.  
**Ricardo Forcano Garcia:** M.  
   
 

### 00:55:28

   
**Jonattas Pedroso:** Então esse também acabou sendo um dos motivadores e obviamente com um sistema um pouco mais idoso, assim, a gente acaba tendo um custo de velocidade muito mais baixo para atender a demanda SAMIT Marketing. Então esse foi o motivador eh principal, assim, que a gente começou a pensar em revisitar um pouco da estratégia de seguros e obviamente viu a essa oportunidade de revisitar não só estratégia sistêmica, mas também de como Seguros pode fazer parte de todo o ecossistema Creditas, eh tirando vantagem de todos esses outros componentes e aplicações que a gente tava eh olhando agora a pouco, né? Então, para não ser tão repetitivo na minha frase, então a gente quer aproveitar um pouco mais do que seguros tem eh de business e acoplar junto com a parte de negócio da Creditas e como a gente consegue tirar vantagem dos dois mundos. E obviamente, como bem comentou, fazem com que o Crossello, um ponto principal ali da integração dos produtos, que de fato o Crossell foi o motivador da gente, como creditas adquirir o business de seguros, tá? Então, acho que um pouco do problema,  
**Ricardo Forcano Garcia:** M.  
**Jonattas Pedroso:** um pouco da oportunidade e e aí a gente começou a pensar em como já começar a executar esse plano.  
   
 

### 00:56:46

   
**Jonattas Pedroso:** A gente dividiu, para ser muito simplista ali em três pilares principais, né? O primeiro é a questão da simplicidade sistêmica. Então, assim, vamos adequar os nossos sistemas com a estratégia que a gente tem hoje de negócio e o que que a gente quer daqui paraa frente. A gente não vai olhar a estratégia que a gente tinha 5, 10 anos atrás. que que a gente quer de seguros daqui para frente. Então, vamos adequar os sistemas. E quando eu falo adequar, eu falo também adequar, jogar coisas foras, reconstruir e reaproveitar. Então, é esse é o o o conceito que eu tô trazendo aqui com adequação. Obviamente a parte de interação com acreditas completo, então a gente tá falando de low application, a gente tá falando de assets, a gente tá falando de persons ou mesmo cliente ser em todos os produtos aqui daqu do de seguros. Então, a gente tá falando dessa interação completa também. Isso voltado para a parte de business. A outra parte, o outro último pilar é a parte de paridade tecnológica.  
   
 

### 00:57:47

   
**Jonattas Pedroso:** Ou seja, vamos sair de um modelo hoje que a gente suporta, quando eu falo, a gente tô falando só BU de seguro, suporta toda a sua infraestrutura, toda a parte de segurança, toda a parte de resiliência, que eu não preciso nem explicar que a gente não dá tanta atenção para isso, porque o time também está focado em construir coisas e fazer manutenção. Vamos tirar vantagem das plataformas já existentes aqui da Creditas. Então, utilizar a mesma infraestrutura, utilizar o mesmo padrão de segurança, eh utilizar o mesmo data também para ter todos os dados de um lugar só pra gente conseguir tirar insites muito mais produtivos. Hoje até a parte de dado de banco de dados em termos de analytics, ela é separada entre seguros e creditas, ou seja, para cruzar informações entre produtos distintos da Creditas com seguros, ele acaba sendo um parto para fazer isso.  
**Ricardo Forcano Garcia:** Угуm.  
**Jonattas Pedroso:** É um pouco difícil. você tem que exportar a planilha, não tem nada fácil que a gente consiga ver no quickite, por exemplo, para conseguir tirar sites, principalmente para corel. Então, obviamente, isso reduz muito custo, vai trazer muita agilidade ali pro time focar no core business mesmo de vender seguros e delegar atividades que hoje já não fazem mais sentido pro time manter.  
   
 

### 00:59:03

   
**Jonattas Pedroso:** Nem temos pessoas para isso. E hoje o time ele acaba sendo bem grande justamente para suportar todo esse aparato de coisas. Ou seja, é uma empresa dentro de uma holding. Na prática é é isso que acontece com Siguras. a gente suporta tudo e ter que deixar tudo em pé. Eh, a gente vai começar a tirar vantagem mais plataformas e do do desse pavement road já construído aqui pela Credit. Vai lá,  
**Eduardo Maçan:** Não. E aí o fluxo é muito manual em seguros,  
**Jonattas Pedroso:** Marcel.  
**Eduardo Maçan:** né? É orquestrado manualmente. E a estratégia que a gente alinou com o Sérgio lá atrás foi vamos construir uma jornada self service e e vamos construir essa jornada nessa nova arquitetura e também com incentivo de da gente ir eh levando insurance para para self service nessa eh nessa arquitetura nova. Então, a ideia é a gente construir uma jornada muito mais simples, direta e tentar investir em transferir cada vez mais parte do nosso fluxo de vendas manual para essa jornada nova também.  
**Ricardo Forcano Garcia:** Então vendo isto entendo que a previsão é finalizar este proecto en tero trimestre.  
**Jonattas Pedroso:** Sim, no terceiro trimestre, eh, a gente já quer lançar um MVP no final de março.  
   
 

### 01:00:25

   
**Jonattas Pedroso:** Então, como o Massan comentou, a gente tem algumas etapas aqui de seguros que a gente faz de forma manual, outras de forma automática. E esse é um ponto muito importante, Ricardo, porque isso começou como uma frente tecnológica. aqui por nós e depois ele acabou eh se expandindo com uma frente de negócio. Então, antes o nosso core business ou ou melhor o nosso diferencial competitivo era a força de venda. Que que é a força de venda? As pessoas ligando, as pessoas dando atenção pro cliente para conseguir fazer a venda de seguros. Isso obviamente acaba sendo muito custos. Independente se você utiliza o WhatsApp,  
**Ricardo Forcano Garcia:** Hm.  
**Jonattas Pedroso:** uma pessoa consegue atender 20 pessoas, acaba sendo custoso porque você depende de um humano. A gente teve essa mudança também de negócio para que indo numa linha de dar mais autonomia pro cliente, então ele conseguir fazer o self service e conseguir resolver os problemas. Foi uma disputa que a gente teve aqui e agora a gente tá, inclusive as pessoas consultoras estão indo nessa linha também, não só com a, mas também com web, com WhatsApp, tudo que a gente imaginar com o direcional. O cliente precisa fazer a compra de um seguro, assim como ele consegue fazer uma compra de um livro na Amazon.  
   
 

### 01:01:37

   
**Jonattas Pedroso:** Então, é esse é o direcional que a gente tá indo.  
**Ricardo Forcano Garcia:** M.  
**Jonattas Pedroso:** Então, teve essa mudança de negócio também. Eh, dito isso, no primeiro trimestre, agora no final de março, a gente já quer colocar parte desse processo já na rua. Então, além das mudanças do componente,  
**Ricardo Forcano Garcia:** Ok.  
**Jonattas Pedroso:** a gente também tá refaturando muita coisa já existente, já colocando dentro do mundo do Creditas, então saindo um pouquinho do que era seguros. Então, realmente teve reconstrução profunda de código, não é simplesmente uma migração. Inclusive, a gente não está fazendo migração, a gente não tá fazendo nesse momento, a gente tá realmente construindo e reaproveitando coisas do zero. Então, dá para falar tranquilamente que é um segundo produto, tá? que eles vão conviver ao longo do tempo.  
**Ricardo Forcano Garcia:** Mhm.  
**Eduardo Maçan:** Vou passar rapidinho aqui para ver se dá pra gente falar sobre autos. E aí eu queria pegar os feedbacks do Ricardo, não sei se a gente vai ter muito tempo aqui para para as próximas agendas também, né? Então, Ronaldo, fica aqui um tweet Gente,  
**Ronaldo Dias:** Tá, eu vou passar bem rapidamente aqui o histórico, né?  
   
 

### 01:02:43

   
**Ronaldo Dias:** A gente já discutiu um pouquinho das dores que vem enfrentando em alto ali com orquestração, como um desenvolvimento mais vertical de algumas soluções que poderiam e talvez algumas já estavam até disponíveis em plataformas creditas. Então, a gente montou eh no Q4 do ano passado o dois Tiger Teams para atacar esses temas, né? Um deles ficou direcionado para resolver orquestração. A gente tinha problemas de orquestração e auto múltiplos orquestradores, espadronizados, eh orquestração acontecendo fora dos orquestradores também. Então o trabalho aqui foi muito de arrumar a casa, de padronização também, eh pra gente conseguir ter de forma mais estruturada esses processos. Eh, e iniciou também um trabalho de tornar person asset low application e documents a fonte da verdade, né? Eh, até então a base do core, o monulito de alto, uma aplicação já mais legada, né? Eh, eh, representa ali a a verdade desses dados paraa BU e a gente começou um movimento de levar esses dados pra plataforma que já era mais a nossa mais alinhada a nossa visão, né? Eh,  
**Ricardo Forcano Garcia:** No.  
**Ronaldo Dias:** nesse processo a gente pivotou porque a gente tava num caminho de estrangulamento, né? Acho que a gente até abordou esse tema no monográfico ali do do que nos levou à estratégia da construção do do novo autoecity aqui nos modelos como como a gente tá alizando agora.  
   
 

### 01:04:12

   
**Ronaldo Dias:** Eh, mas ainda assim que esse trabalho que foi mudado de direção, ele ele teve algum incremento pra gente, ele tirou ali uma inconsistência eventual que a gente tinha em persons para as principais entidades. Eh, trouxe um mapeamento, um aprendizado do do que a gente precisa ter em person, do que a gente precisaria adicionar. A gente já mapeou boa parte disso e adicionou, né? Então, ainda que mudando de caminho, a gente teve um avanço e após essa mudança de direção, a gente aproveitou, né, o o capacity do time já para também eh atacar eh uma outra frente de migração paraa plataforma, que é a parte de BSP contracts, que cuida de toda questão de emissão até o onboarding service. Eh, esse processo era todo feito dentro da BU e é um dos exemplos de elementos verticais aqui que a gente poderia aproveitar de forma mais cross na Creditas. Então, a gente tá reaproveitando boa parte da estrutura eh que essa plataforma já provia para benefícios. O time de BSP tá fazendo ajustes, obviamente, para adequar o produto e a gente vem avançando. Os próximos passos, né, a gente mudou a a estratégia, então a ideia é é ter um olhar mais intenso ali para orquestração com um único orquestrador usando a LAAP. A gente já tentou se alinhar um pouco mais a isso, mas vão ter ajustes em relação a esse ponto, né?  
   
 

### 01:05:33

   
**Ronaldo Dias:** e a construção de uma jornada 100% nova, end to end num primeiro quarter aqui, focado num perfil mais simples, até pra gente ter um recorte de MVP, eh, e poder ter uma entrega mais gradual, não ser um grande big bang de um novo produto. Então, a gente escolheu esse caminho eh como sendo um processo melhor paraa gente chegar no ganho incremental e contemplar todos os perfis de auto.  
**Ricardo Forcano Garcia:** Mum. Ok, ok, perfetto.  
**Ronaldo Dias:** Eh, em Romec,  
**Eduardo Maçan:** Vou pular.  
**Ricardo Forcano Garcia:** Так.  
**Ronaldo Dias:** se quiser passar bem rapidinho, não sei se o Ricardo tinha alguma dúvida, em Romecit, a gente teve uma uma também uma frente de trabalho no ano passado. Ela foi com investimento mais curto e menor, acho que foi praticamente um desenvolvedor alocado junto com o nosso principal na época. Eh, as dores eram bastante semelhantes com as de alto, então a gente tava menos aderente às plataformas, bastante problema de integração com as plataformas e o problema do orquestrador do Camunda, né, que a gente citou ali a questão em grande parte ali a a limitação sequencial que ele traz pra gente. Isso é um dos maiores desafios que o Rome enfrenta hoje em orquestração, né? Eh, então a gente começou um trabalho de cri criamos uma aplicação nova, eh, que teria o papel de fazer toda essa integração de forma síncrona com plataforma, né, numa estratégia da gente ir diminuindo a relevância do nosso monolito, que é o homecore, que é um forque do cord alto, tá?  
   
 

### 01:07:05

   
**Ronaldo Dias:** Eh, e ele também teria o papel mais para frente de resolver a questão de orquestração substituindo o Camunda. Então, a gente conseguiu avançar no reapontamento dos sistemas, eh, validação de dados, não de todos, mas de uma boa parte deles, que acho que era um pré-requisito pra gente ir pra plataforma de uma forma mais eh estável, né? Eh, e na sequência a gente teria eh trabalhos ali de levar para de fato ligar a integração com plataforma nessa aplicação, que até então tá sendo feito ainda pelo Monolito, e trabalhar a questão de orquestração e tinha ficado para um momento da sequência.  
**Eduardo Maçan:** É, e aí acho que eh a gente interrompeu também porque a gente tava indo por um caminho que era diferente do que o Aurélio a gente tava vendo que era a necessidade de a visão de futuro. Então a gente também interrompeu. O que nos leva, eu acho que pros próximos passos aqui pra gente concluir, que os próximos passos a gente tem definido uma estrutura de squads para atacar o arquestrador e a gente chamou de implantação por falta de um de um nome melhor agora na dessa dessa estrutura nos BUUS. Eu acho que a gente ainda tem que fazer refinar um pouquinho mais o design arquitetural e a priorização, identificação e priorização desses componentes e o passo ali da multicanalidade agentes para você mesmo colocou, né, que a gente precisava ter isso num num plano.  
   
 

### 01:08:26

   
**Eduardo Maçan:** Acho que é é isso e ah essa visão de programa, porque a gente começou essas iniciativas em momentos diferentes, a home lá atrás e agora a gente precisa consolidar isso de num plano comum e eh que foi uma novidade de 2025 para 2026 que até então a gente não tinha.  
**Ricardo Forcano Garcia:** Hm.  
**Eduardo Maçan:** Então eu acho que um próximo passo é a gente estruturar isso como uma iniciativa consistente para todas as BU. E isso é só parte da modernização de arquitetura que a gente tá falando, né? Uma parte significativa dela também tá lá com las com Ana Luno nos planos que a gente tá que a gente tá fazendo, mas não tava contemplada aqui. Então acho que a gente tem agendas, acho que você puxou pro dia 29 e até seria interessante a gente ter alguns inputs também pra gente começar a organizar essas agendas, né? Que aqui uma parte do problema só.  
**Ricardo Forcano Garcia:** Sì. Si,  
**Eduardo Maçan:** Yeah.  
**Ricardo Forcano Garcia:** no, perfecto, perfecto. Eu concordo conos próximos pasos e con esa necesidade de tener un deseño arquitectural e integrar todo programa e visão integral do programa, non? Então não obrigado e foi interessante no como primeira aproximação en una hora moito rápido paraitos temas como a semana que vemos tres sessões no a quinta-feira un monográfico para arquitectura de seguros un monográfico para arquitectura autogo un monográfico para arquitectura podemos profundizar máis aí, non?  
   
 

### 01:10:04

   
**Ricardo Forcano Garcia:** Então, e cousas que eu gostaria ver para asores, non? Que de novo, creo, eu acho que un elemento interessante o que estaba falando antes de elas y el tob no como diseño arquitectural no una reas, no de seguros, autoequity, home equity, entender o punto de partida do monolito, no? en la que prticamente todo está dentro y son funes conceptualmente segmentadas, no tub que 20% va a quedar dentro do produto que 80% van a ser llamadas aquí componentes en cada caixo, non? Porque dependen dependendo do produto as llamadas algunhas serán as mesmas máas serán distintas dependendo do produto, non? ser algo interesante que podamos ver próxima no diseño conceptual versus elegado ao una visión de custos no comparos del esos custos del no medida que vamos a cambiar como vocês estaban falando a a temporal no que vamos a mudar a plataforma de créditas no caso de seguros no una estima non tiene por ser moito fina de os custos recurrentes de manutenas da plataforma en el punto de partida antigo en arquitectura novao que ser intero inclusive siem compar Así est en términos de seguranza, no? Porque entendo que tambén vamos a mellorar a segurança, por exemplo, en seguros a medida que migramos a a plataforma de crédit beneficios de seguranza, no es avisado, no de así estuvi en tres linhas deseo arquitectural no de monolito a uso de componentes eh custos seguranza, no podemos ver para cada uno de tres casos, no seguros, autoequity, home equity Luego para ver o planeamento para este anoal vez podemos verlo  
   
 

### 01:12:35

   
**Ricardo Forcano Garcia:** todo no programa como esta falando de vamos est planeando avanar en estos tres frentes no de seguros autequity home equity a lo largo de forma sequencial en paralelo una vis integral del programa en laal no solo vis produtos tambén la vis da plataforma forma componentes utilizables para ver sentido ir desenvolviolos en función de necesidades de los distintos productos no sero que podemos ver ego almo almo a era una sesión un poco má aberta de arquitectura do futuro no podamos falar tamb de ser elas de o perd el de todo imaginemos que estamos en 2028 no que hemos feito a mudanza de seguros a mudanza de autoequity a mudanza de home equity desenvolvido todos componentes más estamos integrandoentes de en la parte conversacional tambén backofice no tratar de esboar o diseño de pue ser eso una visão longo prazo non sentido  
**Ana Lucia:** Sim, meu ponto de dúvida aqui, Ricardo, tudo isso que a gente falou hoje de orquestração, etc, tá bastante focado na jornada de contratação da originação. Quando a gente olha para lá, tem um ponto de intersecção,  
**Ricardo Forcano Garcia:** Só  
**Ana Lucia:** principalmente no riscment, na offer, etc. E tem um mundo de pós-originação ali que também tem algumas coisas que precisam ser modernizadas, tem alguns programas priorizados.  
   
 

### 01:14:31

   
**Ana Lucia:** Você prefere que, por exemplo, semana que vem a gente foque nesse ponto que a gente tá falando de orquestração para fechar algumas coisas ou você também espera que parte dessas outras coisas que a gente vai tocar ali em las a gente compartilha com você? M.  
**Ricardo Forcano Garcia:** Boa pregunta. Eu acho que seria bo ter a vis integral de todo, non? Aunque no sea tan profunda, mas para comenzar ao que probemente ver un  
**Ana Lucia:** Tá bom.  
**Aurelio Saraiva:** Eh,  
**Ricardo Forcano Garcia:** poendo.  
**Aurelio Saraiva:** mas a eu assim, beleza, a gente vai ter uma visão de autos seguros e home, né? Eh, mas eu ainda sente falta que eu acho que a gente deveria ter um monográfico só sobre lá, sobre a modernização e as iniciativas que estão dentro desse contexto, né? Eh, porque senão a gente vai trabalhar de forma muito superficial nessa visão, né? E e a gente não vai dar o foco necessário que a gente precisa pros temas que são ali de uma organização,  
**Ricardo Forcano Garcia:** Ja.  
**Aurelio Saraiva:** que são bem críticos também, tá? Então eu acho que a gente deveria ter,  
**Ana Lucia:** Sì.  
**Aurelio Saraiva:** talvez ter algum algum horário de monográfico só pra gente falar de las também, tá,  
**Ricardo Forcano Garcia:** OK. Ok. Perfecto.  
**Aurelio Saraiva:** Ricardo?  
**Ricardo Forcano Garcia:** Como temos tres slots o día 29, podemos aproveitar o primeiro slot para seguros como está previsto o segundo slot para autoequity e home equity como está previsto de  
**Aurelio Saraiva:** Угуm.  
**Ricardo Forcano Garcia:** nuevo un slot un poco más largo no hora y media con almoí la parte de las no adicionalmente a la dos produtos e tamén falar un pouco desa arquitectura do futuro a longo prazo. Non podemos cubrir ambas cousas e se se vocês concordan.  
**Ana Lucia:** Sim.  
**Aurelio Saraiva:** Sim.  
**Ricardo Forcano Garcia:** Perfecto.  
**Aurelio Saraiva:** Uh.  
**Ricardo Forcano Garcia:** Pues moito moito útil e o tema eh a min para ter una primeira aproximación non porque esto esoo complexo moito grande estou a tratando de entender mas esta sesión foi útil e continuamos na próxima semana no esito.  
   
 

### A transcrição foi encerrada após 01:16:55

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
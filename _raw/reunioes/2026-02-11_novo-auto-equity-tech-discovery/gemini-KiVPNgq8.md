# ð Observações  

 11 de fev. de 2026

## Novo Auto Equity - Tech Discovery

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Tatiana Nogueira](mailto:tatiana.nogueira@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues](mailto:marcelo.rodrigues@creditas.com.br) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Rudolfo Borges Oliveira](mailto:rudolfo.oliveira@creditas.com) [Debora Araujo Pereira](mailto:debora.pereira1@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [Andre Massafra Almeida](mailto:nexmuv.aalmeida@creditas.com) [~~Vinicius Rodrigues~~](mailto:vinicius.souza1@creditas.com)

Anexos [Novo Auto Equity - Tech Discovery](https://www.google.com/calendar/event?eid=NHM4MTloNHJlcDczY3VsbnFqcjd1ZjUyNnUgcmVuYW4uc2FudG9zMkBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.zcfvchegxkcx) [Novo Auto Equity - Tech Discovery - 2026/02/11 15:56 GMT-03:00 - Recording](https://drive.google.com/file/d/1whBhSmfdQN6VxlLPG_6NpLOS4QnqIN8r/view?usp=drive_web) 

  

### Resumo

Aurelio Saraiva, Renan Santos, Gustavo Bertolino, Renato Filippelli, Marcelo Rodrigues (Marcelinho), Tatiana Nogueira, Eduardo Maçan e Rudolfo Borges Oliveira discutiram a reestruturação da arquitetura Auto WC, com foco na descontinuação dos monolitos legados ("core" em Ruby e "MD Office" em JSF) e na implementação de uma visão futura (To Be). A nova arquitetura utilizará componentes autossuficientes (*widgets*) e serviços de plataforma (Asset e Vehicle Inspection), sendo o "Loan Application Orchestrator" (usando Temporal IO) crucial para gerenciar o fluxo de negócio, os passos do empréstimo (LAP) e o reprocessamento de tarefas. O grupo também abordou a necessidade de garantir que o "AutoEquity API" evite replicar o problema do monolito, definindo um escopo claro para dados específicos da BU e priorizando a plataformização, além de planejar sessões de *Tech Discovery* na próxima semana para fechar pontos pendentes e envolver outros times, como o de *assets* de Rudolfo Borges Oliveira, em futuras discussões.

### Detalhes

  - **Contexto e Estrutura Atual (As Is) do Auto WC** Aurelio Saraiva iniciou a reunião avaliando o conhecimento da equipe sobre o contexto atual da estrutura Auto WC. Saraiva detalhou a arquitetura atual, que inclui dois monolitos principais: o "core" em Ruby e o "MD Office" para backoffice, que é compartilhado com Home e AutoFin. O MD Office utiliza a tecnologia JavaServer Faces (JSF), que está depreciada e torna difícil a manutenção e contratação de desenvolvedores especializados ([00:01:11](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.6u3v5sz559l2)).
  - **Serviços Atuais e Descontinuação Planejada** Saraiva mencionou a existência de serviços de orquestração (dois principais), voltados para TopAP e backoffice adicional, além de contextos como veículos (coleta de dados, integração externa e vistoria) e política (consulta de BACEN e Trust ao Refin) ([00:01:11](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.6u3v5sz559l2)). Aurelio Saraiva destacou que os serviços com tracejado vermelho serão descontinuados na estrutura Auto Equity, e os serviços em laranja estão em avaliação quanto à possibilidade de reaproveitamento ou nível de dependência com a estrutura core ([00:02:13](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.aeo7cjxnw4xo)).
  - **Componentes de Plataforma vs. BU** Gustavo Bertolino questionou se o sistema "Asset" estaria incluso no contexto de "veículo, vistoria e API". Aurelio Saraiva esclareceu que a API de Asset é um componente de plataforma e, portanto, não está listado na visão de Auto WC, que foca nos componentes da Business Unit (BU) ([00:03:23](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.3uhypd6rl7is)).
  - **Visão Futura (To Be) e Abordagem de Remoção Gradual** Aurelio Saraiva apresentou a visão futura (To Be) de alto nível para a evolução da arquitetura ([00:03:23](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.3uhypd6rl7is)). Renan Santos adicionou que a remoção das aplicações legadas será um projeto de um ano, dividido em entregas parciais, com a descontinuação total prevista para o final do ano. A estratégia é não adaptar as aplicações antigas, mas sim removê-las gradativamente, garantindo que o novo fluxo de originação não crie conexões com os serviços descontinuados para evitar *side effects* futuros ([00:04:13](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.ht2vd5vhbynl)).
  - **Nova Jornada do Cliente e Componentes Widgets** A nova jornada de contratação para Auto WC será implementada com um novo frontend, abrangendo etapas como *lead form*, envio de documentos, biometria e assinatura de contrato. Essa nova estrutura utilizará *widgets*, que Aurelio Saraiva descreveu como componentes autossuficientes, análogos a plugins, com seu próprio BFF e regras de negócio, comunicando-se autonomamente com os componentes de plataforma ([00:05:11](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.c20rfxb5y46q)).
  - **Implementação de Widgets e Processo de Sessão** Renato Filippelli questionou se a ideia dos widgets é similar à experiência em Consignado, onde uma API de plataforma é chamada para iniciar a criação de um contexto. Aurelio Saraiva confirmou que sim, a aplicação intermediária terá que consultar e retornar as chaves de validação para iniciar o processo de sessão de biometria e, similarmente, para documentoscopia e contrato ([00:06:25](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.ysp5cv284gpd)).
  - **Backoffice e Criação de Novos Módulos** O novo backoffice utilizará o "backoffice platform" do CD Tools, incorporando módulos existentes como "person" e "carteira," além de novos módulos específicos, como "asset de vistoria" e "autoequity" ([00:07:21](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.yik79beo2nuf)). Renato Filippelli perguntou sobre o propósito do módulo "carteira". Aurelio Saraiva explicou que este módulo é para a carteirização de clientes e distribuição de filas de atendimento (leads que precisam de atendimento manual, como validação de biometria ou análise de comprovante de renda) ([00:08:39](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.700rcz2qd7y6)).
  - **Priorização do Fluxo Automatizado e Derivação Manual** A jornada principal do Auto Equity deve ser *self-service* e automatizada. O fluxo manual será apenas uma alternativa de último recurso, para casos em que todas as alternativas automatizadas falharem ([00:08:39](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.700rcz2qd7y6)).
  - **Integração de Dados de Veículo com Assets** Renato Filippelli levantou a questão sobre onde informações de veículo (como posse do carro) serão armazenadas na nova estrutura. Aurelio Saraiva confirmou que essas informações estarão dentro do serviço Asset. Eles planejam utilizar a V1 do Asset, mas será necessário fazer evoluções adicionais e uma revisão de campos para garantir que a estrutura de dados atenda às novas necessidades, como armazenar o proprietário do veículo e vincular a vistoria ao Asset ([00:09:37](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.mfne9e4elnrh)).
  - **Funcionalidade de Carteira (Empurrado vs. Puxado)** Marcelo Rodrigues (Marcelinho) detalhou a funcionalidade de "carteira" no contexto de Auto Equity, mencionando a separação entre caracterização e o conceito de *surprise* (regra de priorização de tarefas) ([00:11:27](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.ox148cx7iw8c)). Saraiva confirmou que a solução utilizará um componente de plataforma que suporta os modelos *puxado* (surprise) e *empurrado* (distribuição automática). As regras são configuradas no Zoho CRM, e o backoffice faz uma busca (fetch) nessas regras ([00:12:33](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.60hfcjprd93b)).
  - **Gestão de Regras de Negócio e Autonomia da BU** Aurelio Saraiva esclareceu que o componente de plataforma da carteirização já foi estruturado para AutoFin e será usado para Auto WC, mas pode exigir adaptações em colaboração com o time de CJ Tools ou Zoho CRM ([00:12:33](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.60hfcjprd93b)). Tatiana Nogueira observou que a estruturação das regras (empurrado e puxado) será importante, e que a ideia é dar autonomia para o time de Business Process (BP) mudar as regras sem depender da Tecnologia ([00:13:23](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.aiho2jzdws81)).
  - **Diferenciação entre AutoFin e Auto Equity** Aurelio Saraiva explicou a diferença entre AutoFin e Auto Equity. Auto Equity (Auto Refin) é um refinanciamento de veículo, onde o carro quitado ou parcialmente pago é dado como garantia para obter dinheiro adicional ([00:14:19](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.ox84dno4b3b5)). Já AutoFin é um financiamento para compra de um veículo, geralmente em uma concessionária, para alguém que ainda não tem um carro ([00:15:28](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.wliicm6husi4)).
  - **Função do AutoEquity API e Armazenamento de Dados** O "AutoEquity API" servirá como uma ponte de orquestração, agregando informações e se comunicando com os componentes de plataforma (Person, Asset, Document). Esta aplicação também terá sua própria estrutura de banco de dados para salvar IDs e informações que não fazem parte do contexto de plataforma, mas são específicas da BU (Business Unit), como a "cor favorita do cliente" ([00:16:36](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.8nkyozv4eeu9)).
  - **Risco de Monolito e Estratégia de Plataformização de Dados** Renan Santos expressou preocupação de que o armazenamento de dados específicos da BU no AutoEquity API possa levar ao mesmo problema que o monolito "Core" atual, onde dados não plataformizados ficam isolados. Aurelio Saraiva concordou que o risco existe e que a equipe precisará avaliar campo a campo para evitar salvar informações aleatórias sem contexto, mas priorizará a plataforma sempre que fizer sentido para mais de um produto ([00:17:44](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.plzvyhgefr1m)).
  - **Exemplo de Dados Não Plataformizáveis no Consignado** Renato Filippelli mencionou o exemplo do consignado, onde o número de matrícula (que vem da DataPrev e tem formatos diferentes por empresa) não se encaixa em nenhum componente de plataforma. Nesse caso, o dado é armazenado na aplicação própria do consignado. Marcelo Rodrigues (Marcelinho) e Renato Filippelli confirmaram que há uma correlação com a L Application ID ([00:19:41](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.2uoghv13ej9v)) ([00:21:41](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.s8p667xopouw)).
  - **Importância do Policiamento e Definição de Escopo de Dados** Aurelio Saraiva enfatizou a necessidade de policiamento diário e revisão rigorosa de Pull Requests (PRs) e refinamentos para garantir que a decisão de não plataformizar um dado seja baseada em um motivo sólido, e não apenas na facilidade de implementá-lo no contexto da BU ([00:22:34](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.kgpx6tyselpj)).
  - **Loan Application (LAP) como Fonte da Verdade** A L Application (LAP) será a fonte da verdade para a operação de empréstimo, cobrindo seu início, meio e fim ([00:24:05](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.c774kntmx55x)). Eduardo Maçan observou que a LAP não é perene, mas os dados nos outros componentes permanecem ([00:20:48](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.16fz6517qzv8)). A equipe espera que a LAP existente tenha a maioria das informações necessárias, mas evoluções adicionais podem ser feitas para atender às necessidades do Auto Equity ([00:25:04](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.wcf0ngf66n8e)).
  - **Loan Application Orchestrator (Temporal IO)** O "Loan Application Orchestrator" é uma nova aplicação a ser criada, responsável por orquestrar os steps dentro do empréstimo (LAP), como a próxima tela, a execução de políticas e tarefas de backoffice ([00:25:04](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.wcf0ngf66n8e)). Aurelio Saraiva sugeriu o uso do Temporal IO ([00:26:07](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.rkqauxe2eeli)). Os serviços de negócio (incluindo o Orchestrator) só conhecerão a L Application, não o Orchestrator em si ([00:25:04](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.wcf0ngf66n8e)).
  - **Comunicação e Componentes de Plataforma** A aplicação de comunicação existente (consumindo eventos e replicando informações para Hermes ou Iris) será reaproveitada, separando a orquestração de negócios da orquestração de comunicação. Aurelio Saraiva destacou dois componentes de plataforma a serem utilizados: Assets e Vehicle Inspection (vistoria), sendo a vistoria um item que precisa ser plataformizado, diferente do status atual ([00:26:07](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.rkqauxe2eeli)).
  - **Separação de Asset e Inspection e Integração Externa** Gustavo Bertolino sugeriu integrar a inspeção no Asset, mas Aurelio Saraiva justificou a separação para abstrair e integrar fornecedores externos de vistoria ([00:27:15](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.gvpxgewkxl3)).
  - **Analytics e Eventos (Segment e Data Product)** Para analytics, o Segment será usado no frontend para capturar eventos ([00:28:22](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.p9uw1yvho7rr)). Além disso, Aurelio Saraiva mencionou a frente "Data Product" que está construindo uma nova estrutura de dados para funil baseada nos componentes de plataforma e L Application, visando servir a Auto Equity, Home Equity e Consignado, evitando a replicação direta de bancos de dados ([00:29:37](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.4pwfidxd2cjg)).
  - **Comunicação com Customer Mail e Estrutura de Eventos** Renan Santos questionou se a nova estrutura de dados para analytics também seria usada para comunicação com o Customer Mail ([00:31:38](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.47ktcno9hfuo)). Aurelio Saraiva confirmou que a parte de envio para o Customer Mail ainda será manual, dentro do serviço de comunicação que escutará eventos da plataforma e da LAP para enviar dados agregados para Hermes e Iris ([00:32:43](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.qejp9i3r0k9n)). Renan Santos mapeou eventos necessários com viés de comunicação que podem ser considerados em entregas futuras ([00:33:36](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.fyv856grzdzj)).
  - **Padronização de Steps e Orquestração** Marcelo Rodrigues (Marcelinho) enfatizou a necessidade de padronizar os *steps* para comunicação entre aplicações, especialmente com a plataforma. Aurelio Saraiva concordou que será necessário refatorar e definir uma estrutura padrão de steps para a orquestração, além de uma estrutura mais flexível para a BU ([00:34:43](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.xw3sugv8ybb4)).
  - **Prevenção de Falhas e Redrive de Etapas** Renato Filippelli apontou a dor de plataformas que rodam políticas ou devolvem status de documentos, onde falhas de fornecedores externos podem fazer com que a proposta se perca em jornadas automatizadas ([00:35:38](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.fyfmvmnawkge)). Aurelio Saraiva e Marcelo Rodrigues (Marcelinho) concordaram que a solução para possibilitar o *reprocessamento* ou *reexecução* de etapas está conectada ao orquestrador (Temporal IO) e à padronização da plataforma ([00:36:57](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.u49g66z6phed)).
  - **Modelo de Orquestração Baseado em Tarefas** Aurelio Saraiva detalhou o modelo de orquestração: o Orchestrator escuta eventos da L Application e decide a próxima etapa (step), que pode ser de três tipos: Tarefas Automáticas, Tarefas de Backoffice (lista de tarefas para consultores) ou Tarefas de Usuário (ex: biometria, assinatura de contrato) ([00:38:23](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.l03ismdl4q8t)). O Orchestrator define a tarefa a ser executada, mas não os detalhes internos de como a tarefa funciona ([00:40:30](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.nxbrt54jgqxg)).
  - **Visão da Próxima Etapa e Desacoplamento do Frontend** A L Application (LAP) é consultada para saber o status atual, mas não o que acontecerá dali a duas etapas (não tem visão do futuro) ([00:41:56](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.td84kal6y775)). Renato Filippelli perguntou sobre a possibilidade de ter uma API que retorne os steps defaults do processo, visando melhorias na experiência do usuário (porcentagem de conclusão) e no backoffice (timeline) ([00:43:00](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.6ryyzf8ot3ei)). Aurelio Saraiva não soube responder, mas indicou que o Orchestrator pode retornar informações se for preciso, embora o ideal é que o frontend não dependa muito do Orchestrator para evitar latência ([00:44:14](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.h7iqy05zsbwi)) ([00:47:07](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.oygopp1ix74v)).
  - **Orquestração de Navegação vs. Fluxo de Negócio** Marcelo Rodrigues (Marcelinho) distinguiu entre macroetapas (para feedback do usuário) e tarefas detalhadas ([00:45:19](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.lu5y9z22dmxq)). Aurelio Saraiva esclareceu que o Orchestrator gerencia o fluxo de negócio, e o frontend gerencia o fluxo de navegação, sendo este último responsável por decidir a ordem de apresentação de tarefas independentes (ex: biometria, documentoscopia e dados bancários) ([00:48:09](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.93xjlocqu7nl)). O Orchestrator apenas sinaliza as tarefas que o usuário precisa completar ([00:49:09](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.9nofukqohdg6)).
  - **Agentes de IA e Consistência da Arquitetura** Eduardo Maçan levantou a necessidade de a arquitetura se ajustar a mudanças de estado da L Application, mesmo quando alteradas por um agente de IA ou outro canal (multicanalidade) ([00:53:49](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.8xna0r139dcp)). Aurelio Saraiva explicou que a "AutoEquity API" será a camada intermediária, garantindo a consistência ([00:56:53](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.rliiovkj16bv)). Os agentes de IA serão especializados em cada etapa e orquestrados pelo Orchestrator, assim como os microfrontends ([00:54:58](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.jjedmxlmfv1m)). A máquina de estado do Orchestrator é crucial para garantir que as ações sejam realizadas apenas nos momentos apropriados do fluxo ([00:56:12](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.2jal3f8mqabp)).
  - **Conceito de SAGA e Rollback** Gustavo Bertolino questionou o conceito de SAGA, associando-o a um fluxo transacional distribuído com a necessidade de *rollback* em caso de falha de pagamento ou transações dependentes, como o cancelamento de um contrato ([00:59:41](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.tgsq0097kqb2)). Aurelio Saraiva esclareceu que, embora usem o conceito de SAGA para orquestração de eventos e tarefas distribuídas, eles não necessariamente implementam um *rollback* completo de desfazimento de dados, como remover dados bancários. Eles optam por retornar o usuário a um estado anterior para correção, como o estado de coleta de dados bancários, ao invés de desfazer transações de dados ([00:58:41](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.r3k8hcax2hzy)) ([01:00:40](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.1slewktg76wm)).
  - **Próximos Passos e Agenda de Trabalho** Renan Santos informou sobre o plano de trabalho e a agenda futura, mencionando que nesta semana não haverá mais sessões sobre o assunto específico, mas discussões paralelas continuarão para o avanço do projeto. Eles programaram mais sessões de *Tech Discovery* para a próxima semana, nas quartas e quintas-feiras, para fechar alguns pontos ([01:01:46](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.yqmy9quomagi)). Renan Santos também marcou um evento na quinta-feira da próxima semana para troca de conhecimento, incluindo a apresentação de Marcelo Rodrigues (Marcelinho) sobre Temporal e discussões sobre arquitetura e desafios de benefícios com Renato e Mateus ([01:02:48](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.sn0w7jauskdi)).
  - **Envolvimento de Times e Tópicos Adicionais** Renan Santos sugeriu que, após a semana do carnaval, quando a agenda estiver mais tranquila, outros desenvolvedores, incluindo os do time de *assets* de Rudolfo Borges Oliveira, deveriam começar a ser envolvidos no projeto para discussões de nível de tribo e abordar tarefas derivadas ([01:03:37](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.boze38hhc5pd)). Aurelio Saraiva sugeriu a inclusão de uma discussão sobre o processo de *rollout* do novo sistema ([01:02:48](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.sn0w7jauskdi)). O objetivo é fechar os pontos pendentes no time atual para se dedicarem integralmente ao Novo Auto, o que envolverá a necessidade de tratar dependências de contrato e envolver o time de compras ([01:03:37](https://docs.google.com/document/d/11gAYwAE6ArTvpryk69K-LWTQQRJuLcwstR6KiVPNgq8/edit?ouid=108913238464406425154#heading=h.boze38hhc5pd)).

### Próximas etapas sugeridas

  - Aurelio Saraiva irá organizar uma conversa sobre IDdats, que são componentes autossuficientes para injeção.
  - Aurelio Saraiva irá revisar e planejar os ajustes necessários na parte de vistoria (Veículo Inspection), que ainda não está plataformizada.
  - Renan Santos irá mostrar a lista de possíveis eventos solicitados pelo time da BU para comunicação.
  - Renan Santos organizará uma sessão de troca de conhecimento na quinta-feira da próxima semana para: (1) Marcelo Rodrigues (Marcelinho) apresentar sobre Temporal, (2) Renato e Mateus falarem sobre desafios e arquitetura do time de benefícios, e (3) o grupo discutir sobre o microfrontin (que Mateus está por dentro) e a esteira atual do Autoeclique e suas expectativas.
  - O grupo entrará em detalhes no processo de rollout e como isso será feito.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=AY0lhVW4pK3nQkHWYAFZDxIPOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 11 de fev. de 2026

## Novo Auto Equity - Tech Discovery - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** Todo mundo aqui tem contexto de alta ou não? Não. Sim.  
**Mateus Alcova:** Eu tô pegando aos poucos, Aurélio. O o coisa já tinha falado sobre o Eduardo Costa, já já tinha me explicado. Então, mas vai lá, cara. Tranquilo.  
**Aurelio Saraiva:** Não, legal. Qualquer coisa pergunta aí, tá? Tá. Eh, bom, acho que vamos começar aqui pela pelo que a gente tem hoje de Auto WC, tá? Essa aqui é uma visão simplificada, tá? Eh, meio com agrupamento das principais aplicações em autocket. Eh, claro, algumas aqui são ajustes que não deveriam estar aqui depois que a gente refez, mas eu não modifiquei ainda, tá? Mas vamos lá, tá? Hoje a, tá, a gente tem ali basicamente dois monolitos, tá? Eh, a gente tem o core, né, que é em ru ou seja, agrega todas as informações. E a gente tem o MD Office, que é o backoffice, né, do de auto, tá? Esse backoffice aqui, ele é compartilhado tanto em auto quanto home e uma parte autofim, tá?  
   
 

### 00:01:11

   
**Aurelio Saraiva:** Então, eh, tipo, é um monolito bem grande aí, né? Eh, um, eh, com uma tecnologia capa que tá bem depreciada ali, que é, tá? Eh, e meio que ficou abandonado um bom tempo aí, tá? Então é difícil de encontrar gente que mexe em Jess, né? E o pessoal hoje em dia só corte react, né? É a hype da do momento, né? E aí meio que ficou abandonado, mas vamos lá. OK. Aí a gente tem alguns outros serviços ali, tá? De orquestração. A gente tem basicamente dois serviços de orquestração dentro de de Autocket. Temos alguns serviços ali voltado para TopAP, tá? alguns serviços voltado para backoffice, tá? Backoffice adicional, tá? Assim, além desse aqui, foi feito alguma tentativa no passado, né, de criar uma aplicação de backofice reparada, mas que ainda assim tá conectada com o backoffice, né? Ou seja, dentro do backoffice eu abro essa essa outra aplicação aqui, tá?  
   
 

### 00:02:13

   
**Aurelio Saraiva:** Alguns outros contextos aqui de veículos, né? a gente acaba tendo um serviço aqui responsável por coletar, integrar dados de veículo, a parte de enfocar, né, com o fornitor externo e a parte de vistoria, tá? Eh, temos alguns serviços de política aqui, né, tipo consulta de BACEN, né, de trust ao refim, que ele faz validação de endereço e renda e renda informada pelo cliente, né, alguns serviços de apólice, né, não vou entrar em detalhes em todos aqui, tá? Mas só para exemplificar, tá? Eh, basicamente todos que estão com tracejado, linha vermelha, eh, a gente não vai usar, tá? São serviços que teoricamente, né, eh vão ser descontinuados dentro da da estrutura de autoecity. Os que estão ainda em laranja aqui são serviços que a gente ainda tá avaliando se eles devem continuar ou não, né? Se a gente reaproveita ou não. A gente não sabe qual é o nível de dependência, né, de de amarração que tem com a estrutura do corpo, tá? Então, basicamente são tão em aberto aqui ainda, tá?  
**Gustavo Bertolino:** Eh,  
   
 

### 00:03:23

   
**Aurelio Saraiva:** Pergunta aí.  
**Gustavo Bertolino:** o sistema de asset ele não fic não estaria incluso nessa nesse balde de veículo historia a pid  
**Aurelio Saraiva:** Sistema de asset. Qual a aplicação?  
**Gustavo Bertolino:** asset.  
**Aurelio Saraiva:** Isso é que a PI de não faz parte do contexto de asset, né? Então assim, ele é componente de plataforma,  
**Gustavo Bertolino:** Ah,  
**Aurelio Saraiva:** então eu nem coloquei aqui, né?  
**Gustavo Bertolino:** boa.  
**Aurelio Saraiva:** Então se eu observar aqui, né?  
**Gustavo Bertolino:** Entendi.  
**Aurelio Saraiva:** Aqui eu não tenho nenhum componente de plataforma em si,  
**Gustavo Bertolino:** É,  
**Aurelio Saraiva:** né?  
**Gustavo Bertolino:** entende-se ele como um componente plataforma, então não um componente da da BU, né?  
**Aurelio Saraiva:** Isso, isso não é um componente da BU, né?  
**Gustavo Bertolino:** Beleza.  
**Aurelio Saraiva:** É um componente de plataforma, né? Aí aqui embaixo talvez fique um pouco mais claro, tá? E aí essa é uma visão mais eh to be, tá? De onde a gente vai caminhar, tá? Ela ainda também é alto nível, né? Eh porque senão a gente fica eternamente parado ali no C4 model, né?  
   
 

### 00:04:13

   
**Aurelio Saraiva:** Fala aí, Renan.  
**Renan Santos:** B o ia comentar ali sobre essas emoções, tá? A gente tem um projeto de um ano com o a novo AutoT e a gente vai dividir em entregas, tá? parciais, assim, em algumas entregas a gente vai puxar alguns perfis, vai evoluindo aos poucos ao longo do ano. Então, aquela visão ali de remover todas aquelas aplicações é lá mais pro final do ano, tá? a gente vai removendo aos poucos e ou enfim, substituindo quando necessário.  
**Aurelio Saraiva:** É, acho que bom bom bom deixar claro esse ponto aqui, tá? A gente não vai fazer nenhuma adaptação nessas aplicações aqui, assim, vamos remover elas gradativamente, tá? tipo, elas vão continuar existindo, significa que a gente não vai utilizar elas, tá? Ou seja, significa que a gente não pode criar nenhum tipo de de conexão com essas aplicações que estão estrategiadas, tá? Por quê? Né? Uma vez que eu tenho todo o fluxo de originação passando pela esteira, né? Eu vou sempre primeiro vou desligar essas aplicações aqui, sabe? Gradativamente, mas eu vou desligar elas, né?  
   
 

### 00:05:11

   
**Aurelio Saraiva:** O ponto, por isso que é importante sinalizar aqui é que esse serviço a gente não vai conectar e em nenhum ponto do da nova esteira, tá? Por quê? Porque a gente não quer criar essa amarração para poder chegar lá no momento e desligar isso sem me preocupar com side effect, tá? Eh, bom, olhando aqui para pra nova visão, tá bom? Basicamente aqui, tá, gente, a gente vai ter aqui eh uma nova frente, tá? Então, basicamente, como é uma nova jornada de contratação, tá? Tudo que é a partir do do lead form do cliente, parte de contratação, envio de documento, biometria, assinator de contrato, comprovante de renda, né, vai ficar como se fosse uma aplicação, um novo, um novo frontend, né, especificamente para fazer essa coleta. Então, a gente vai ter uma nova jornada do cliente na interface, tá? Eh, então é uma nova aplicação que a gente vai criar, né, só que diferente da estrutura atual, tá, a gente vai trabalhar com IDdats, tá? que são componentes que são autossuficientes para para injeção, tá? Eh, é um pouquinho difícil de às vezes entender isso aqui, né?  
   
 

### 00:06:25

   
**Aurelio Saraiva:** Eh, mas depois com o tempo eh a gente pode fazer só um uma conversa sobre isso aqui, tá? Mas pensa nesses nessas caixinhas aqui, tá? como se elas fossem eh como se fosse um plugin de Z que sabe como a gente coloca na página e ele simplesmente injeta um HTML pronto pra gente, sabe? Então assim, são etapas que a gente vai injetar na na nossa experiência que são altamente eh prontas já ela tem seu próprio BFF, tem sua própria regra de negócio e ela se comunica com a sua com seus componentes de plataforma eh automaticamente. Tá? Pode falar,  
**Renato Filippelli:** Boa. Eh, trazendo um pouco do que a gente vivenciou ali do lado do consignado,  
**Aurelio Saraiva:** Renato.  
**Renato Filippelli:** eh, na prática, tecnicamente a gente chama uma API dessa plataforma para dar o start paraa criação do plataforma Edig, né, do contexto. A ideia é ainda ser dessa forma, oré, não falando de autenticação, mas vamos falar de biometria, por  
**Aurelio Saraiva:** Eh, sim, tá? Sim, tem que startar o processo de sessão, tá? a acessão de abometria.  
   
 

### 00:07:21

   
**Renato Filippelli:** exemplo.  
**Aurelio Saraiva:** Então isso vai ser feito por essa aplicação aqui intermediária, tá? Então essa aplicação intermediária vai ter que consultar e devolver as chaves de de validação, né, para ele conseguir seguir o fluxo normal, tá? Assim como documentoscopia, contract e outro, né?  
**Renato Filippelli:** Mhm.  
**Aurelio Saraiva:** Tá? Os que estão tracejado com inverdinho, tá? Eles não existem ainda, tá? A gente vai precisar criar, tá? Precisa criar tudo imediatamente? Não, a gente vai criar gradativamente à medida que a gente vai avançando na jornada do dos cas, tá? Eh, só que alguns deles já estão, por exemplo, o fluxo inteiro já funciona na na jornada de consignado. Ponto aqui a gente vai ter que tirar esses componentes de lá, né, e transformar no componente eh auto contido, né, mas a gente vai pro parte, tá? eh backoffice, né? A gente deve utilizar ali a o backofice platform do CD Tools. E aí a gente deve utilizar alguns módulos ali dentro que é de de person, né, de carteira que já existe e outros módulos que a gente vai criar ali dentro, né, asset de vistoria, autoecket e assim por diante, tá?  
   
 

### 00:08:39

   
**Aurelio Saraiva:** Então a gente deve criar o novo ferramenta de backofice e também tem um outro aqui,  
**Renato Filippelli:** Que que seria esse de carteira?  
**Aurelio Saraiva:** TBD.  
**Renato Filippelli:** Desculpa. De carteira.  
**Aurelio Saraiva:** Oi.  
**Renato Filippelli:** Que que seria?  
**Aurelio Saraiva:** A carteira é para poder fazer carteirização de de clientes, né? Fazer distribuição de filas, filas de atendimento, né? Então eu tenho 20 leads, né? E ele precisa de atendimento manual, né? Para alguma situação, sabe? Eh, tipo uma validação de biometria manualmente, uma análise de comprovante de renda, né? Tipo,  
**Renato Filippelli:** É tipo um perf  
**Aurelio Saraiva:** o objetivo principal da jornada é ser self service, tá? Sempre. Só que a gente sabe que vai chegar em determinado ponto que a gente não vai conseguir. É um pouco diferente de autoet de consignado, né? Então aqui a gente não vai ter como escapar da do fluxo manual, porém, né? Eh, a gente só vai derivar para esse ponto aqui quando for a gente chegar no exploramos todas as alternativas e falhamos, tá?  
   
 

### 00:09:37

   
**Aurelio Saraiva:** Não é a primeira opção fazer o manual. Uma primeira opção é fazer automatizada.  
**Renato Filippelli:** Beleza.  
**Marcelo Rodrigues (Marcelinho):** Eh, aí eu fiquei Pode falar  
**Renato Filippelli:** Um um não,  
**Aurelio Saraiva:** Так.  
**Renato Filippelli:** uma dúvida que eu tenho ainda do contexto de trazer os dados do que o pessoal preencheu lá na em em acquisition paraa nova estrutura, a gente vai ter que ter informações de veículo se ele é dono do carro ou não dentro de assets ou a low application deveria ter essa capacidade?  
**Aurelio Saraiva:** Eh, dentro de AS que vai ter essa essa  
**Marcelo Rodrigues (Marcelinho):** Eu  
**Aurelio Saraiva:** informação.  
**Renato Filippelli:** Então já ter que nascer no D Z0 aí junto com a gente, né?  
**Aurelio Saraiva:** Isso, isso. Acer já já existe, já tá. E a questão é que eh tá numa V1, né? Tá numa V, existe uma V0, existe uma V1, tá? A gente vai usar V1 e a gente precisa fazer algumas evoluções adicionais lá dentro desse serviço, tá?  
**Marcelo Rodrigues (Marcelinho):** acho que é um trabalho de revisão de campos, né? Quais campos não existem, né?  
   
 

### 00:10:33

   
**Marcelo Rodrigues (Marcelinho):** Acho que é um trabalho grande que a gente vai ter no início mesmo.  
**Aurelio Saraiva:** Sim, é, tem que revisar a estrutura de dados,  
**Marcelo Rodrigues (Marcelinho):** Что?  
**Aurelio Saraiva:** ver se assim eh, vê se tudo que tem lá faz pra gente, né? A princípio eh é mais incremento de algumas coisas do que uma grande mudança, tá? Muito provavelmente tem algumas coisas adicionais aqui que é as conseguir amacenar qual que é o da eh o dono do veículo, né? E até vincular a vistoria também, né? que é outro ponto que a gente vai precisar, né? Ou seja, a vistoria ela tá associada a um acet, né? A vistoria ela não tá associada a uma longation, né? Eh, agentes de A, tá? Aqui é TBD, a gente não sabe exatamente o que vai ser ainda, tá? Mas a ideia é a gente ter agente de A na mesmo modelo que que os componentes aqui, ou seja,  
**Marcelo Rodrigues (Marcelinho):** M.  
**Aurelio Saraiva:** eu vou ter um agente especializado em coleta de dados bancários, um agente especializado em coleta de documento do cliente, né? Eh,  
   
 

### 00:11:27

   
**Marcelo Rodrigues (Marcelinho):** Eu  
**Aurelio Saraiva:** não tá no nosso escopo aqui. Isso tá, mas para vocês saberem que isso tá sendo vislumbrado, tá? Então é importante a gente ter esse mapeado. Fala aí, Marcelinho.  
**Marcelo Rodrigues (Marcelinho):** fiquei em dúvida só ali, Aurélio, o ponto da carteira, ainda voltando só aquele módulo, né, que o Mateus tinha perguntado, eh, ali a ideia é a gente contemplar toda aquela funcionalidade que a gente fala de carteira, porque hoje tem dois conceitos separados, né? caracterização é a associação de quem tá atendendo, qual consultor está atendendo, qual cliente e a gente tem outro conceito que é o de surprise, por exemplo, que é uma regra de priorização da próxima tarefa, porque isso até dando um pouquinho de contexto de produto, né? Eh, em autoecity, a gente não pode simplesmente mostrar uma lista aberta e falar deixar o consultor chegar, porque acontecia antes do consultor chegar cedo e pegar a melhor fruta da feira,  
**Aurelio Saraiva:** Mhm.  
**Marcelo Rodrigues (Marcelinho):** né, para ter o fechamento. Então, a gente tem um botãozinho surprise, né, que esse é o famoso surprise que a gente chama, ele aperta ali, ele ele puxa o próximo, o próximo mais prioritário baseado em algumas regras e essa regra é imutável.  
   
 

### 00:12:33

   
**Marcelo Rodrigues (Marcelinho):** Aí vai ter um componente de mais de plataforma, CD Tools, como que ficou esse ponto?  
**Aurelio Saraiva:** Isso é aqui. Esse aqui já é um componente de plataforma, tá? Eu tenho dois modelos ali. Eu tenho empurrado e puxado, tá? O puxado, o puxado é o surprise,  
**Marcelo Rodrigues (Marcelinho):** Ah.  
**Aurelio Saraiva:** né? O empurrado é a distribuição automática, tá? A gente pode trabalhar com esse modelo. As regras, né, que vão para, inclusive diferente por time e por produto, é configurado na Zorro, na Zorro CRM, tá? Então é gerenciado por lá. E basicamente o backoffice aqui ele faz um face com as regras de negócio que estão na na Sor CRM em si, tá? É um componente já de plataforma que a gente já estruturou ali para autofim, né? E a gente deve utilizar aqui para para autoec, tá? Tem tudo que precisa, não, não tem tudo que precisa. Talvez a gente vai descobrir alguma coisa ali para auto action que é diferente de de alto fim, né?  
   
 

### 00:13:23

   
**Aurelio Saraiva:** E a gente vai ter que eh envolver o CJ to ali para poder fazer essa mudança, né? ou até mesmo a pessoal da Zorro CRM, né, para adaptar alguma coisa no CRM pra gente, tá? Mas o consultor ele só acessa o backoffice,  
**Tatiana Nogueira:** Ah.  
**Aurelio Saraiva:** né? Ele não acessa o Zor CRM, tá?  
**Tatiana Nogueira:** É, essa parte aí até são parênteses da carterização. Depois eu vou entender um pouquinho melhor lá com comercial, etc. Qual que é o melhor formato pra gente estruturar? Porque hoje tem isso de empurrado e puxado, mas eu já tive uma discussão que talvez deveria ser tudo empurrado, né? Eh, e talvez dar autonomia pro time ali de BP poder mudar essa regra, né? Ah, hoje eu quero tudo empurrado, amanhã não. Amanhã eu quero surprise empurrado, né? Eh, ou quero tudo surprise. Então acho que a gente tem que pegar um pouquinho melhor o como que a gente entende que é o melhor modelo e aí ver como que a gente constrói aqui também para atender essa necessidade, né?  
**Aurelio Saraiva:** Boom. Eh, as regras estão n na nas zorras CRM, né?  
   
 

### 00:14:19

   
**Aurelio Saraiva:** Então, a ideia foi feito usar essa ferramenta, né, que aí o time de BP consegue ter eh uma certa autonomia sem depender de tecnologia para mudar as regras, tá? Eh, se precisar de alguma coisa mais avançada ali assim, né, eles podem consultar a Webpic, né, que é a empresa terceira que dá suporte pra gente, né, para auxiliar eles na na mudança, né, mas o projeto ele foi feito para para ter eh pouca dependência com tec, tá? Para mudar mandança de regras, tá? Eh, Renato, autofim, tá? Autofim e auto refim, né? É o autoet, né? Eh, o Autocket eh, e o Auto refim é a mesma coisa, tá? Ele é um produto de refinanciamento de veículo. Você tem um veículo quitado, tá? Eh, e você e você quer pegar um dinheiro adicional refinanciando ele, ou seja, você coloca o seu carro como garantia, né, e pega um dinheiro adicional, tá? Também tem outra modalidade, mesmo que não esteja quitado, que é seu carro tá financiado com, por exemplo, Santander, né? Eh, você já pagou a metade do do veículo, então você quer pegar um dinheiro adicional.  
   
 

### 00:15:28

   
**Aurelio Saraiva:** Então, acreditavalaquita o empréstimo da do Santedé. Eh, o veículo fica alienado a a creditas, né? E a Credit desembolsa uma parte adicional do dinheiro, tá? Então, no final acaba sendo esse processo aí de de auto equity, tá? Não muda muito. O autofim, eh, já é alguém que não tem um veículo, tá? Mas ele tá indo, por exemplo, numa loja de um logista, eh, alguma concessionária da vida, tá comprando um carro de de uma pessoa, tá? E aí eu tenho o financiamento do desse veículo, tá? No final vira um refim também, tá? Mas o ponto é que é o ponto de partida ele não tem um veículo, né? A existeira deveria ser a mesma, tá? no futuro, mas a gente tá vai demorar um pouquinho ainda. Eh, boa. Aí, gente, eh, voltando aqui, eh, então, basicamente, OK, toda essa parte de cima aqui vai ter uma aplicação de autoeit API, tá? Que ela que basicamente vai estar fazendo a ponte, tá?  
   
 

### 00:16:36

   
**Aurelio Saraiva:** Então, se eu eh essa aplicação aqui, ela vai tá se comunicando com os componentes de plataforma, com a L application, né, fazendo todo o processo que ela precisa fazer, tá? Se ela precisa chamar peça, ela precisa chamar asset, document, coisas assim, é ela que vai agregar todas as informações, né? Se ela precisa chamar uma política, né? É essa a aplicação que vai fazer todo o processo, tá? Eh, a gente dá para entender ela como se fosse um pequeno monolito, sabe? só que de orquestração de API de plataforma, tá? Além disso, né, essa aplicação aqui, ela deve ter uma estrutura de banco de dados, tá? Onde salva todos os IDs possíveis ali que a gente vai salvando do processo, né, plataforma. E também vai ser usado como camada pra gente salvar informações que não fazem parte do contexto plataforma, tá? Por exemplo, eh, para autoact pode ser que faça sentido ou salvar qual que é a cor favorita do cliente. Essa formação poderia estar em persa, mas só serve para para autoex, então talvez não faça sentido. Então, eu vou salvar essa informação lá dentro do contexto, sabe?  
   
 

### 00:17:44

   
**Aurelio Saraiva:** Não vou inserir essa informação num dentro de um contexto compartilhado que não faça sentido pro para acreditas, tá? Então pode ter rolar a necessidade, a gente não sabe os casos que vamos precisar ainda, tá? Mas seria o ponto de partida ali nessa aplicação.  
**Renan Santos:** A longo prazo, isso poderia gerar o mesmo problema que a gente tem hoje com core,  
**Aurelio Saraiva:** ز  
**Renan Santos:** de ter dados que eu só tenho uma BU e não estão plataformizados. Vou chegar no momento em que eu vou ter isso, eu não vou estar 100% plataformizado, porque eu tenho informações que estão só aqui, por exemplo.  
**Aurelio Saraiva:** eh ter o risco, mas o ponto é que a gente pode se deparar com algum campo que a gente não tem resposta. Esse que é que é o problema. A gente não tem claro em termos de escopo de domínio se aquilo ali deveria estar dentro do de algum componente ou não, né? Eh, a gente vai ter que avaliar campo a campo, né, que a gente vai precisar para evitar  
**Renan Santos:** É, eu pergunto por boa,  
**Aurelio Saraiva:** Ja.  
**Renan Santos:** porque hoje a gente tem, por exemplo, a placa do carro do carro, né? Tipo, que para home não faz menor sentido, só para a talvez para autofim no futuro, desde que ele se adeque.  
   
 

### 00:18:49

   
**Renan Santos:** Nesse caso, a gente ainda tá pensando em placa do carro, acho que é mais, né? Mas vamos dizer que é um dado que é dado de home que auto não precisa,  
**Aurelio Saraiva:** Ah.  
**Renan Santos:** por exemplo. Isso ainda ficaria em persondequar a 100% da plataforma. Ou mesmo nesses casos atuais a gente não deixaria plataformizado, já teria aqui nessa  
**Aurelio Saraiva:** Não, se der pra gente colocar dentro plataforma,  
**Renan Santos:** estrutura.  
**Aurelio Saraiva:** a gente vai colocar dentro plataforma, tá? O ponto é a gente entender qual que é a informação que a gente quer colocar na plataforma, sabe? Se ela faz sentido dentro de algum componente, porque eu posso ter uma informação enfiada ele dentro de um campo dentro de componente plataforma só pra gente tá dentro plataforma, talvez não resolva o problema, né? Talvez eu esteja criando uma um componente que ele tá agregando um monte de informações aleatórias, né? Sem contexto, né? Então a gente tem que avaliar campo a campo, né? Não sei. Tá, Renan. É, a gente vai ter que tomar cuidado com esse ponto aí, tá?  
   
 

### 00:19:41

   
**Aurelio Saraiva:** no dia a dia.  
**Renato Filippelli:** É, eu acho que o primordial é entender se as plataformas faz sentido n para mais de um produto, né? O primeiro caminho seria esse e e caso não, aí sim a gente ir pro caminho de de trazer para  
**Aurelio Saraiva:** Uhum. É, quer ver? Eu vou dar um exemplo do consignado,  
**Renato Filippelli:** cá.  
**Aurelio Saraiva:** tá? Consignado tem o número do do contrato do cliente lá na data prévia. Cara, isso não faz parte de nenhum contexto de plataforma, sabe? Eh, fica dentro do contexto dessa aplicação aqui. Então, eh, são exemplos de situações que, cara, não encaixam em lugar nenhum,  
**Renan Santos:** E no caso do consignado,  
**Aurelio Saraiva:** né?  
**Renan Santos:** você fizeram dessa forma também, tipo, vocês t lá uma aplicação própria do consignado que armazen esses dados que não faz sentido ter plataforma.  
**Aurelio Saraiva:** Sim.  
**Renan Santos:** Beleza?  
**Renato Filippelli:** Isso  
**Renan Santos:** Yeah.  
**Marcelo Rodrigues (Marcelinho):** E aí correlaciona com a L application, tipo um ID de L application correlacionado ali,  
**Renato Filippelli:** É,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Renato Filippelli:** trazendo pro a gente fez de um novo consignado, a gente criou uma plataforma ID específico, né, do novo consignado e ele tem sempre um pers, uma LAAP e o número do contrato eh de BSP, no caso ele faz um biometria,  
   
 

### 00:20:48

   
**Renato Filippelli:** documentoscopia, né? Tem todos os IDs de plataforma, eh, fica nessa camada.  
**Aurelio Saraiva:** Mas é hoje é É uma relação de um para um, tá Marcel? Eh, Marcelinho,  
**Marcelo Rodrigues (Marcelinho):** Ашёл.  
**Aurelio Saraiva:** é uma relação de um para um, sabe? É um registro na plataforma, é uma lap, né? Me corrige, Renato, senão é isso,  
**Renato Filippelli:** Iso.  
**Eduardo Maçan:** Mas até porque,  
**Aurelio Saraiva:** né?  
**Eduardo Maçan:** pelo meu entendimento, a Láp é uma coisa que não é perene, né? uma vez que o contrato foi firmado, tal, já teve desembolso, ela deixa de existir. O que ficam são os dados que ficaram nos outros componentes, etc, etc, né? Então assim, nem tem,  
**Aurelio Saraiva:** É isso aí.  
**Eduardo Maçan:** então nem faz muito sentido eh preservar esse tipo de coisa como o contrato na data prév na LAP mesmo, né?  
**Renato Filippelli:** É,  
**Eduardo Maçan:** Teria que ser outro.  
**Renato Filippelli:** hoje assim,  
**Marcelo Rodrigues (Marcelinho):** Então,  
**Renato Filippelli:** na prática a gente salva na low application o número do contrato,  
   
 

### 00:21:41

   
**Aurelio Saraiva:** Não, não, não é que assim, não é o número contrário que eu me referiro, tá? Que o número contrário foi ruim, tá?  
**Renato Filippelli:** que  
**Aurelio Saraiva:** Mas eu posso ter o número da inscrição de de contrato lá na empresa eh que tá, por exemplo, cada funcionário que acredita tem um número um número de um número de contrato, tá?  
**Renato Filippelli:** é matrícula.  
**Aurelio Saraiva:** De contratação de matrícula. Matrícula.  
**Renato Filippelli:** É matrícula.  
**Aurelio Saraiva:** Boa. Obrigado aí. Então assim, tem o número de matrícula que é uma informação que vem na data prévia, tá? Ou seja, o contrato, beleza, é nosso, né? Mas a matrícula, cara, esse é lá da data prévia, pessoal. E cada empresa tem um formato diferente. Então, essa informação não é nossa e não faz parte de nenhum componente de plataforma.  
**Eduardo Maçan:** É isso aí. Faz sentido que isso seja algo que a própria BU ali, o produto cuide, né? mas que referencie todas as outros IDs de plataforma da dos dados que estão nos outros domínios.  
**Aurelio Saraiva:** Isso no final tá sempre vinculado a a à LAAP, né?  
   
 

### 00:22:34

   
**Aurelio Saraiva:** Então assim, o a informató tá sempre vinculada ao registro da lap mesmo do serviço.  
**Renato Filippelli:** É um dos desafios e a gente não conseguir nada, trazendo um pouco de do que a gente passou, né? a gente foi evoluindo a LAP justamente para pela necessidade ali do novo consignado, mas tem coisas que a gente não conseguiu eh entender se faz sentido tá lá ou não. E a gente acabou usando campos dentro do desse API que o Aurélio trouxe isso aqui, né? Eh, mas tem bastante coisas lá que a gente dá para melhorar também e trazer paraa Lap, que é em comum em outros produtos. Acho que isso sempre vai existir. Acho que o ponto é a gente entender se faz sentido e não deixar passar, né, quando a gente tomar uma decisão de não ir pro caminho ideal, mas deixar mapeado.  
**Aurelio Saraiva:** É, esse é o ponto que tem que ser bem policiado no dia a dia, né, por todo mundo, que é é muito mais fácil eu criar um campo aqui dentro e salvar os dados no dia a dia, sabe? Do que startar uma conversa para saber se aquela informação faz parte de algum componente plataforma. Então, eh, a gente vai precisar trabalhar com no dia a dia, esse ponto aí, né, revisão de PRS, né, no refinamento para garantir que, eh, eu tô colocando informação aqui porque ela é muito fácil de eu colocar e eu vou evitar estress de ter que discutir com alguém ou é porque não realmente não faz parte do componente de plataforma, né?  
   
 

### 00:24:05

   
**Aurelio Saraiva:** Então vai ter que ter essa discussão todo todo dia,  
**Renan Santos:** Boa.  
**Aurelio Saraiva:** né, a cada do novo campo.  
**Renan Santos:** É, eu acho que também vai depender muito de da nossa maturidade em relação à arquitetura ali, de quanto a gente conhece ela, porque qual que é o meu ponto, né, de plataformizar, sei lá, se eu preciso ter essa informação do datapé, quiser de exemplo a matrícula no contrato e e a minha PI de contracts ali, eu tenho contracts como componente separado e ele precisa acessar essa informação, ele não vai ter dano de prar essa afirmação porque não tá na AP, não tá em nenhum plataforma, ele vai ter que buscar direto os benefícios que só tá gravado lá.  
**Aurelio Saraiva:** Sì.  
**Renan Santos:** Então acho que é mais esse cuidado.  
**Aurelio Saraiva:** Cada casa, a gente tem. Boa. Eh, boa. Aí, gente, eh, da parte de long, tá, a gente deve ter aí a longation, ela vai ser a fonte da verdade, ou seja, sobre a sobre aquela operação de de empréstimo, tá? Ela tem início, meio e fim, tá? Como o Maçã comentou, ela é um item que fica um registro que fica ali eternamente aberto, né?  
   
 

### 00:25:04

   
**Aurelio Saraiva:** Ela precisa ser encerrada, né? ou ela expirou, ou ela foi cancelada, ou ela foi finalizada porque foi paga, tá? Eh, e aí a gente deve talvez evoluir algumas coisas dentro dela também, se precisar para autoec também, tá? Então, a princípio, eu acho que tem tudo que precisa lá dentro, mas se tiver necessidade vai, a gente deve criar alguns campos adicionais se precisar, tá? Eh, Long Application Orchestra, tá? Essa é uma aplicação que não existe, tá? Basicamente é uma aplicação que a gente deve utilizar aí para orquestrar as step dentro de long, tá? Então todo o fluxo de orquestação, qual que é a próxima tela, depois da próxima tela, se você tem que executar uma política, né? Se eu tenho que ter uma tarefa de backoffice em algum ponto isso tá sendo orquestrado pela pelo orquestrador, né? Eh, vinculado a longation, tá? Os serviços em si eles não vão conhecer a o orquestrador, né? Basicamente só conhece a Long Application, tá? Mas a aplicação que tá lá lá do com ela ali, tá?  
   
 

### 00:26:07

   
**Aurelio Saraiva:** É uma aplicação nova, tem que ser criada ainda. Aí o Marcelinho depois pode dar mais um overview aí, né? A ideia a gente usar o temporal IO aqui, tá? Ah, essa aplicação aqui que a gente provavelmente a gente deve reaproveitar ela, que é a parte de comunicação. Então, todo o fluxo de comunicação com CMIO, plataforma do Iris ou Hermes, né, a gente deve centralizar aqui dentro, tá? não deve misturar eh orquestração de negócio com orquestração de comunicação, tá? Então a gente deve separar isso e reaproveitar a aplicação que já existe hoje lá, tá? A gente entende que não é um problema utilizar a mesma aplicação hoje, né? Dado que ela tá basicamente consumindo eventos e replicando informação para para a plataforma de comunicação, né? E aí aqui embaixo, basicamente todos os componentes plataformas que a gente vai utilizar, tá gente? Eh, tem um monte de componente plataforma aqui, tá? Eh, não vou passar por todos eles, mas vou só destacar aqui dois aqui que é assets, né, e veículo eh inspection, que é pra gente fazer a parte de vistoria, tá?  
   
 

### 00:27:15

   
**Aurelio Saraiva:** Hoje a parte de vistoria não é plataformizada ainda, né? A ideia é a gente fazer a plata de de vistoria de veículo plataformizado, né? Conectado comes, tá? Assis tá aqui, aperdade de já existir, a gente precisa revisar ainda, tá? Por isso que ele tá aqui em verdinho pra gente eh revisar, porque eh falta bastante ajuste pra gente fazer ali. Fala,  
**Gustavo Bertolino:** É, inspeção.  
**Aurelio Saraiva:** Gustavo.  
**Gustavo Bertolino:** Não poderia ficar no mesmo contêiner ali no mesmo no mesmo sistema que asset, dado que é uma característica de um asset ter uma vistoria ou não.  
**Aurelio Saraiva:** É, provavelmente deve ter vínculo aqui, mas aqui a gente tá falando talvez de necessidade integração com parceiros externos para fazer o fluxo, sabe? Eh, vai est aqui dentro de ácido o processo, provavelmente, tá? Mas eh eu acho que não faz sentido o se conectar com os serviços externos aí de como fazer uma operação de como é que faz uma uma validação se o veículo tá OK ou não, sabe? Eh, a ideia é que aqui a gente consiga abstrair isso aí e consiga colocar outros fornecedores, né?  
   
 

### 00:28:22

   
**Aurelio Saraiva:** Então é mais essa separação aí, tá?  
**Gustavo Bertolino:** Entendi.  
**Aurelio Saraiva:** Mas tá, estaria amarrado, tá? Fala aí.  
**Renato Filippelli:** Ah, analytics. Eh, que que eu quero trazer aqui no novo consignado, a gente criou uma solução ali, né, em um MVP rapidinho, tal, pá, pá, pá, e fomos encaixando as pecinhas. Mas a gente, um dos pontos que a gente vê como eh a melhorar é como a gente gera eh insumos pro eh pro time de analíticas conseguir tirar métricas referente a essa jornada, né? O que que eu quero trazer aqui? Eh, eu não sei se a gente tem como deixar também nessa arquitetura um modelo ideal que a gente tenha de eventos, por exemplo, se é o caminho ideal a gente usar o CAF ou não para esse tipo de mensagem para deixar mais como deixar como um guideline Aurélio e e tentar a gente evoluindo esse ponto na hora dos refinamentos, entendeu?  
**Aurelio Saraiva:** Tá? Eh, eu acho que a gente tem dois pontos aqui, tá? Cash tá aqui. Cash não, né? O segmitio tá aqui na frente no frontend para capturar alguns eventos, né?  
   
 

### 00:29:37

   
**Aurelio Saraiva:** Eh, isso vai ter que ser feito no dia a dia, tá? Eh, mas agora que sobre eh as outras estruturas de dados, tá? Tem uma outra frente, tá? Que não tá junto com Autocket, que é a frente de data product. Eu acho que é isso, né? Maçã, eh, que é uma frente que tá construindo uma nova estrutura de dados para construir funil a partir dos componentes de plataformas. Eles estão fazendo isso a partir da para construir o novo funil de consignado, porque o consignado foi, pegamos a aplicação, replicamos para lá, né, e pegamos, emitimos um monte de evento, né, e tá uma eh hoje tá uma bagunça ali, sabe?  
**Renato Filippelli:** É, na prática a gente replicou o banco de dados ali,  
**Aurelio Saraiva:** Eh,  
**Renato Filippelli:** né?  
**Aurelio Saraiva:** isso replicou o banco de dados,  
**Renato Filippelli:** Então, qualquer mudança que a gente tem do lado do da BU,  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** a gente acaba impactando em números o funil, porque quebra coisas que a gente não  
**Aurelio Saraiva:** Sim.  
**Renato Filippelli:** enxerga.  
   
 

### 00:30:35

   
**Aurelio Saraiva:** Eh, a ideia não é a gente replicar esse o banco de dados também, tá? Porque a ideia é desconstruir os componentes de plataformas também na estrutura de dados. Ou seja, eu vou ter uma estrutura de coletar dados de person, de documento, de documentoscopia, de long, né? Então todas as operações vão estar a partir da Lication, inclusive, tá? Então eles vão construir uma única funivo que vai servir tanto para auto equity quanto para home equity, quanto para consignado tudo a partir da longation, tá? Funciona agora não, eles estão trabalhando nisso aí, tá? Eles estão começando para fazer com consegnado primeiro, tá? Mas eh tem uma outra frente que vai ajudar bastante aqui com a estrutura de dados, tá? Falei, Mateus.  
**Mateus Alcova:** Boa. Eh, mas puxando o gancho que o Renato falou. Eh, ô Renato, até uma dor da época que como o processo de autenticação, né, todo o fluxo de login ali, eh, nosso, é meio único, né? Precisa validar o celular e o e-mail. Eh, isso não tava lá na LAP, né?  
   
 

### 00:31:38

   
**Mateus Alcova:** Então, pro pessoal na época, tipo, no funil, né? dá até aquela planilha lá de fluxo de por onde o usuário passou. Eh, eles não tinham essa informação porque a gente não conseguia mandar, né? Tipo, se o usuário foi até o e-mail, se usuário parou no na questão do telefone.  
**Renato Filippelli:** é, misturou os conceitos, né? Você percebeu,  
**Mateus Alcova:** Aham.  
**Renato Filippelli:** né? A LAP pegou o conceito de de login de email.  
**Mateus Alcova:** Sim.  
**Renato Filippelli:** Então, é mais ou menos isso que a gente acabou caminhando ali para conseguir entregar um funil.  
**Renan Santos:** Pô, minha dúvida sobre isso, tá? É se essa estrutura Aurélio Videra lá também vai ser o que eles vão usar para comunicação. Hoje a gente usa evento Cafica para enviar pro customero. Então acontece determinada evento na cesteira, a gente emita evento cáfica. A gente escuta esse evento de uma aplicação centralizada nossa com de communication e a gente envia pro Customer para eles terem dados lá. No geral são sempre baseado em eventos. eh para comunicação, esse esse essa estrutura de dados também vai funcionar para que eles consigam extrair paraa comunicação ou será que ainda vai ter um outro necessário?  
   
 

### 00:32:43

   
**Renan Santos:** Porque eu acho que anda um pouco no que o Renato falou também, tá? Eh, eu posso até mostrar depois no final ali, tipo, uma lista de possíveis eventos que a gente costuma ser solicitado pelo time de de da BU para enviar pro cliente, para usar como insumo para enviar mensagens pro cliente. Eh, e alguns realmente são de front, eu entendo que é via segment, mas tem outros que tm muito mais relação com backend. Faz sentido front mandar. E a gente direciona isso manualmente, né, pro customer aí,  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** eu queria entender se também vai funcionar para pro customer também ou é só para dados, para analíticas mesmo.  
**Aurelio Saraiva:** Eh,  
**Renan Santos:** Sì.  
**Aurelio Saraiva:** não, a parte de enviar pro Crash maior é é manual ainda, tá? Ore dentro desse serviço aqui, tá? Esse serviço você vai est escutando vários eventos de plataforma, né? Eh, evento de plataforma, evento de longo, evento sei lá o qu, né? E ele vai ter que estar se conectando com Hermes e com Iris, tá? Para fazer o envio do evento lá pro Crush Mail. Esse processo não tá automático, a gente não sabe exatamente como fazer ainda, tá?  
   
 

### 00:33:36

   
**Aurelio Saraiva:** Então tem muita coisa lá em aberto aí na plataforma de comunicação, mas a gente deve ter uma única aplicação aqui ainda fazendo esse processo de enviar e agregar os dados pro CO, tá? Eh, não tá resolvido nessa estrutura ainda, tá?  
**Renan Santos:** Beleza.  
**Aurelio Saraiva:** Tá.  
**Renan Santos:** Bom, eu perguntei porque eu já mapei eventos que talvez sejam necessários, tá? Eh, para com viés mais de comunicação, que a gente pode ou não deixar paraa primeira entrega ali e tudo mais,  
**Aurelio Saraiva:** Uhum.  
**Renan Santos:** mas só para já ter uma visão aí. M.  
**Aurelio Saraiva:** Isso. Eh, tem várias dessas estruturas de comunicação que nada eh nada mais é do que são steps, tá? São etapas do da jornada, né? Isso talvez deveria estar dentro de um apquista, tá? Então, às vezes a gente pode pensar em como orquestrar isso para dar dentro de uma application. Não necessariamente tudo que tá na parte de step tá precisa estar gerenciando, sendo gerenciado pelo orquestrador, tá? Mas a a low application ela deveria ser a fonte da verdade da jornada do cliente inteiro, tá? Então eu deveria a partir dela conseguir entender por todos os caminhos que o cliente passou e quando passou, em que momento passou, quanto tempo levou, tá?  
   
 

### 00:34:43

   
**Aurelio Saraiva:** E é isso que o time de dados tá fazendo lá, tá? estar construindo, por exemplo, a visão lá de funil, né, a partir de long, né, para com todos os steps ali, tá?  
**Marcelo Rodrigues (Marcelinho):** É, esse ponto dos steps é bem interessante também, que acho que seria legal a gente padronizar, né? A gente tava falando de step ser também um um integrador, né? Eh, para dar sinais entre aplicações, que nem a gente tá fazendo BSP Contracts, né? Através do STEPS que a gente comunica que os eventos estão acontecendo, né? Que já completou uma tarefa ou não. Só que isso acho que a gente precisa ter um contrato mais forte com algumas coisas, uso de plataforma. Concordo que a BU vai ter liberdade para criar o delas, mas acho que a gente tem que ter um padrão de plataforma com o nome exato, né?  
**Aurelio Saraiva:** Isso, isso. A gente vai ter que eh refatorar aqui, né? Eh, sua responsabilidade aí ajudar a definir um padrão por esse ponto aí, tá? Porque isso precisa estar amarrado com a com a orquestração, tá?  
   
 

### 00:35:38

   
**Aurelio Saraiva:** Então, existe uma uma estrutura padrão que a gente vai ter que criar lá para salvar os step da orquestração, né? Eh, e criar uma outra estrutura que é um pouco mais flexível paraa BO fazer o que ela quiser, tá? Mas a gente ter que criar esses contratos, talvez criar os step que são padrões para qualquer produto e deixar aberto para outros que não são do contexto dela, né? Renato.  
**Renato Filippelli:** Gente, eu peço desculpas, eu tenho eh normalmente eu causo nas agendas, tá? Então se eu se tiver falando muito, me avisa aí. Eh, uma dor que a gente tem hoje lá também e em benefícios, eh, são plataformas rodando política, plataformas devolvendo status de um documento, documentoscopia ou mesmo para biometria. Que acontece, a gente tem fornecedores externos. Mas eu tô extrapolando aqui, talvez seja uma porcentagem muito pequena do que eu tô falando, mas pra gente ter também em mente uma de trazer alguma coisa técnica para possibilitar o o redrive dessas etapas. Em alguns momentos a gente tem que ela acaba caindo no limbo, principalmente novo consignado, lá na etapa de contrato, por a gente roda a política no começo e só no final a é uma forma como foi construído, tá?  
   
 

### 00:36:57

   
**Renato Filippelli:** BSP eh consulta a política, o resultado da política e vê que um fornecedor tava fora e não consegue extrair uma informação e a proposta se perde, porque hoje é uma jornada 100% automatizada, né? É, mas a gente conseguir pensar de alguma forma, não sei se é do lado doador ou da low application ou do próprio no backend aí, né, no autoec, a gente ter alguma possibilidade que no backoffice de reprocessar ou reexecutar alguma alguma etapa eh importante assim do do processo, sabe?  
**Aurelio Saraiva:** É bom ponto. É, eu acho que tá conectado com o orquestrador, tá? De garantir e sinalizar que deu alguma coisa errada nesse ponto, tá? Mas a gente pode pensar, tá?  
**Marcelo Rodrigues (Marcelinho):** Concordo. Acho que tem muito a ver com essa questão que a gente tá usando, temporalo, mais alguma coisa nossa de plataforma padronizada, né, pra gente se pra gente integrar na nossa stack aqui.  
**Aurelio Saraiva:** Boa. Desse ponto aqui foi, né? Deixa eu, já que a gente tá falando de orquestrador, acho que orquestrador daqui. Ah, bom, só para explicar um pouquinho o orquestrador aqui, tá?  
   
 

### 00:38:23

   
**Aurelio Saraiva:** A orquestração, tá? Eu assim, eh, basicamente tudo acontece a partir da aplication, tá? Essa é um fluxo de orquestração. Eh, eu vou ter uma aplicação que ela vai funcionar como um side car, tá? Eh, não necessariamente como sarcar, né? Mas ela funciona com a Long Application. Basicamente eu escuto o evento da Long Application e o orquestrador vai decidir a próxima etapa, tá? Então, assim, ocorreu alguma coisa, o orquestrador, beleza. A próxima etapa é esse aqui. O conceito de de step que a gente tá colocando aqui, tá? elas são tarefas e ela tem três tipos de tarefas que o orquestrador vai executar: tarefas automáticas, tarefas de backoffice ou tarefas de usuário, né? Então, eh a ideia é que a gente tem algum processo que escute, por exemplo, tarefas automatizadas via evento, né? Backoffice basicamente vira lista de tarefas que precisam ser priorizadas numa para consultórias, né? E tarefa de usuário nada mais é do que tarefas que o usuário final precisa concluir, uma biometria, uma documento, uma assinatura de contrato, né?  
   
 

### 00:39:27

   
**Aurelio Saraiva:** Alguma coisa precisa concluir para avançar aquela step, tá? Então, basicamente eh esse é o modelo, tá? Que a gente tá trabalhando com com a parte de de orquestração, tá? Sempre com três tipos de tarefas. Aí aqui embaixo aqui, por exemplo, tem um exemplo bem simples aqui, tá? Que era como se fosse um BPM, tá? Eu tenho tarefas de usuário, né, que precisa ser executado, né? Uma vez que eu executo essas tarefas de usuário, aí sim eu posso executar uma política, né? Dependendo do resultado da política, né? Ele pode derivar isso por uma tarefa manual, né, da operação. Eh, ou ele pode executar uma política automaticamente, ou ele pode depois de uma validação manual, né? Beleza, eu sigo no fluxo normalmente uma tarefa, outra tarefa automatizada, né? Tarefa do usuário, tarefa automatizada e assim por diante, sabe? Claro, não é tão linear assim, né? No dia a dia a gente tem bastante refluxo, mas só, por exemplo, fica aí um processo de de workflow, tá?  
   
 

### 00:40:30

   
**Aurelio Saraiva:** onde eu tenho essas tarefas aqui. O orquestrador não conhece detalh sobre como o documento funciona. Ele não conhece detalhes sobre como biometria funciona interamente. Ele só diz o seguinte: "Olha, eu preciso que o usuário faça biometria. Ponto. Quem sabe fazer a biometria, né, é o componente de biometria, tá? Então eu tenho vários pequenos workflows, né, eh, dentro dessas caixinhas, mas que eles são desconhecidos pro orquestrador, tá? dúvidas. Eu passei meio por cima aqui, tá? Mas a gente vai explorar um pouquinho mais essa parte de de orquestação aqui.  
**Renato Filippelli:** Cara, eu entendo conectando ali, né, esse on zoom do que a gente tava vendo lá na no na outra arquitetura mais macro, é que o o back end ali ou o front, não sei como que a gente vai fazer, vai precisar sempre estar de órgano em qual step para decidir o que que vai puxar ali de widget referente às plataformas ou user tasks lá.  
**Aurelio Saraiva:** Isso aí vai tá sempre olhando para alumation, tá? Nunca para orquestrador, né? A a inclusive assim, a L application, ela não sabe qual que é eh a qual que é a tarefa daqui a duas etapas concluídas.  
   
 

### 00:41:56

   
**Aurelio Saraiva:** Ela sabe o status dela atual, mas ela não sabe o que que vai acontecer daqui a se, sei lá, daqui a dois dias, sabe? dependendo de várias etapas que for ocorreram, ela sabe o que ela executa naquele momento.  
**Renato Filippelli:** Mhm.  
**Aurelio Saraiva:** Ela sabe o passado, né,  
**Renato Filippelli:** Uma  
**Aurelio Saraiva:** e sabe o que precisa ser feito nesse momento. O que precisa ser feito no futuro, ela não sabe.  
**Renato Filippelli:** dúvida do que você falou agora. Então, se eu executar um passo, eh, dando o exemplo ali das caixinhas de baixo, sei lá, o último vermelhinho, aí o low application, o orquestrador vai ouvir o evento e vai mandar para low application novo step só nesse momento.  
**Aurelio Saraiva:** Só nesse momento. Isso é melhor nesse momento. E aí a gente vai marcar uma tarefa lá como,  
**Renato Filippelli:** Entendi.  
**Aurelio Saraiva:** por exemplo, uing, pending, não sei, a gente que normalizar esses nomes ainda, né?  
**Renato Filippelli:** Mas vai ter alguma visão a nível de de aplicação, não, alguma API que a gente saiba quais são as steps defult daquele processo? Por que eu pergunto isso?  
   
 

### 00:43:00

   
**Aurelio Saraiva:** Não.  
**Renato Filippelli:** Eh, na própria experiência a gente tem a porcentagem ali em cima, né, de quanto que o cara tá para concluir a jornada dele. Eh, se pegar o o Figma, se eu não me engano, não lembro quem que fez,  
**Aurelio Saraiva:** Угуm.  
**Renato Filippelli:** mas tem ali os porcentagens de conclusão que o para dar ideia pro cliente quanto quanto ele tá perto de ter a grana dele, sabe? Esse é um uma utilidade que eu vejo. A outra é no backoffice também, né? Na timeline, não sei se a ideia ser parecido como é o novo consignado, Aurélio, de ter materializado as etapas ali, eh, e ir evoluindo elas, sabe? O status delas serem evoluídos, mas o o padrão a gente teria, sabe? eh os steps padrões necessários para aquela proposta no melhor cenário possível seriam aqueles. Lógico, pode mudar de acordo com a interação que o que o usuário tem ou enfim aplicação ou até o agente, mas não sei,  
**Aurelio Saraiva:** Mhm.  
**Renato Filippelli:** de alguma forma vejo uma vantagem ter essa informação antes, até pra gente conseguir, não sei, fazer testes de de experiência. Tô viajando na maionese aqui.  
   
 

### 00:44:14

   
**Aurelio Saraiva:** Uhum. Eh, não sei responder esse ponto aí, tá? Eh, assim, eh, na interface a gente consegue reconstruir os step, tá? Mas talvez não o futuro. O ponto é que aí, eh, a gente acaba tendo várias orquestração diferente. Por exemplo, eu posso ter um fluxo para cada perfil de cliente, tá? E os fluxos não são linear como como tá aqui, né? Por exemplo, benefício acaba sendo linear porque tá mais claro, né? Mas eh nem sempre eu sigo esse ponto. Eu eu vou e volto nesse fluxo aqui, né, por causa dos refluxos, né? Então acaba dificultando um pouco o processo, mas assim, nada impede de a gente também eh eh criar alguma algum mecanismo, se for preciso, tá? Para consultar essa informação no orquestrador, tá? O orquestrador ele consegue devolver a informação pra gente, né? Se a gente precisar, tá? A gente só tá considerando que não não deveria ser ser necessário ou não, pelo menos via application, né? Assim, mecanismo tem, tá?  
   
 

### 00:45:19

   
**Marcelo Rodrigues (Marcelinho):** Isso é,  
**Renato Filippelli:** No.  
**Marcelo Rodrigues (Marcelinho):** inclusive eu vejo até dois pontos,  
**Renan Santos:** Ja.  
**Marcelo Rodrigues (Marcelinho):** né? Uma coisa é o que que a gente dá de feedback pro usuário, então são macroetapas. Agora, as tarefas detalhadas, eu acho que já não faz tanto sentido realmente a gente ter isso na API, né? Que aí é só mais olhar o passado, porque o orquestrador ele vai est codificado lá dentro qual que é o workflow dele, né? Então o próprio código já diz como é que é o processo atual. E é que nem o Aurélio falou, você pode ter um teste AB, por exemplo, de 10 processos diferentes, ou por perfil ou por teste AB, tanto faz. Mas eu entendo que as macroetapas pelo menos seriam semelhantes, né, para não quebrar a experiência do usuário, para pelo menos falar para ele, olha, agora você vai assinar o contrato, agora é isso, precisa passar documento aqui. Pronto, aqui tá parado.  
**Renan Santos:** Boa. Eu ia só comentar, não sei se estão me ouvindo bem, eu tive que reiniciar o computador aqui que tava travando bastante, mas o um exercício legal,  
   
 

### 00:45:58

   
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** talvez pra gente ter essa visibilidade que Renato comentou é de realmente olhar o layout que a gente tem ali, tá? O mais simplificado que a gente tem e começar a esboçar ali o que que é arquitetura de fato para cada etapa. Então, começando a tela de oferta, o que que tá acontecendo na tela de oferta, o que que o orquestrador tá fazendo? Quem ele tá acionando? Quem que é o front tá ali? O que que o front tá acionando? Qual componente ele tá colocando ali? a gente começar a colocar isso num fluxo, pode ser aqueles blueprints mesmo, mais ou menos como a gente tem feito, ou um desenho de sequência, um diagrama de sequência, alguma coisa assim. Mas acho que vai dar, vai começar a dar um pouquinho essa visão assim de do que cada um faz, né? Porque a gente vai ter realmente a LOA, a LOA deveria ter só steps, né? Mas talvez o detalhe, tem alguns detalhes ali a mais que não deveria estar na low, mas ele vai estar no orquestrador, vai tá direto no componente. O componente vai tratar, vai tratar disso. Acho que são pontos que indo pelo layout ali, pelo caminho que o usuário vai seguir, a gente consegue tracejar melhor interface.  
   
 

### 00:47:07

   
**Renan Santos:** Primeiro ali o que usuário tá vendo, ah, é um front tá dentro do monorrepo que tá chamando um componente aqui que é em outro serviço. Eh, o back, o BFF que tá chamando é esse. E o orquestrador, orquestrador tá fazendo isso. Quando ele avança,  
**Aurelio Saraiva:** M.  
**Renan Santos:** clicou ali para escolher a oferta. O que que acontece na prática? Ah, o front vai primeiro falar com o registrador para esperar a mudança de status, entendeu? Acho que é um caminho interessante pra gente começar a visualizar melhor assim esses fluxos, tá?  
**Aurelio Saraiva:** Sim. E e a gente tinha chegado até numa conclusão um tempo atrás que a gente vai ter que ter alguma coisa no frontend também, tá? Eh, separado, sabe? Eh, só o orquestrador não é o suficiente. Por quê? Tá, o front end ele prec ele não pode depender muito do orquestrador, tá? O que que eu quero dizer com isso? Eu não posso perguntar pro orquestrador qual que é a próxima tela que eu deveria mostrar. Ora, o frontend deveria ser um pouco mais inteligente em saber como listar a tela, porque senão eu vou acabar degradando a experiência do cliente com fluxo de latência, né?  
   
 

### 00:48:09

   
**Aurelio Saraiva:** Vai e volta entre serviços para conseguir mostrar a próxima tela. Então assim, vai ter que ter um misto de algumas coisas aqui. A gente precisa equilibrar alguma eh um ponto, né? Tipo, orquestrador, ele orquestra fluxo de negócio, né? frontend, orquestra fluxo de de navegação, né? Então, nem tudo vai tá 100% vinculado. Claro, quando a gente tá olhando, por exemplo, uma etapa aqui, por exemplo, onde eu tenho uma política rodando e eu tenho uma uma ação do usuário, depois uma outra política rodando, né? Eh, ele não tem muita alternativa, sabe? Mas, por exemplo, quando eu tenho um cenário como esse aqui, ó, onde eu tenho, eu preciso que o usuário complete quatro tarefa. Qual é a ordem que o usuário vai completar essa tarefa? Não me interessa. Ele pode fazer documento primeiro, pode fazer dados bancários, pode fazer endereço, mas aí para um outro teste AB eu tô fazendo isso uma ordem diferente. Uma vez que eu completo todas as tarefas, eu avanço para para executando a política, né? Então, tem algumas coisas aqui que o frontend vai ter que ter ainda de informação, né?  
   
 

### 00:49:09

   
**Aurelio Saraiva:** Então o front ele não vai estar tão descasado com o orquestrador, né? A questão é que ele não vai ter só ele não vai ter as regras de orquestração do negócio,  
**Renan Santos:** Nesse cenário. Então, tipo, o meu orquestrador ali,  
**Aurelio Saraiva:** né?  
**Renan Santos:** ele não tem muita ação quanto usuário. É que eu tô pensando aí, né? Tipo, esse cenário seria o de oferta ali. Caiu na tela de oferta, eu tenho que escolher uma oferta que na prática não faz diferença porque a gente já seleciona uma por padrão, né? Se o cliente não escolher,  
**Aurelio Saraiva:** Угуm.  
**Renan Santos:** é só uma transição de tela, subir um documento, subir biometria, subir dados bancários. O front pode gerenciar isso direto com os componentes de plataforma. Componente de plataforma não, né? Com os componentes de front, né?  
**Aurelio Saraiva:** Isso eu vou eu vou dizer, olha só, o usuário precisa completar três tarefas, né? Biometria, documentoscopia e dados bancários. O orquestrador vai dizer isso. Olha, eu preciso com o usuário completo essas etapas aqui, né?  
   
 

### 00:50:00

   
**Aurelio Saraiva:** Como que vai, qual é a ordem que ele vai apresentar isso, né? É um problema do frontend, é um problema do teste AB às vezes, né?  
**Marcelo Rodrigues (Marcelinho):** São quatro steps pending lá que vão subir, né, ao mesmo tempo,  
**Aurelio Saraiva:** Sim, sim.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** Quarta tarefa. Quarto tarefa teste que pend,  
**Mateus Alcova:** Só  
**Aurelio Saraiva:** né? É do tipo do usuário, né?  
**Mateus Alcova:** só trazendo um um exemplo pessoal do que a gente fez lá, né, Renato, no consignado do trabalhador. Basicamente, eh, a gente tem lá ali um cara orquestrando o fluxo do cliente, né, mas voltado a LAP também, né, Renato. Eh, e no lado do BFF, daí, Aurélio, a gente abstraiu o step e criou um do nosso lado. Então, um BFF que retorna de acordo com os steps retornados, eh, tem justamente esse fluxo, sabe? Eh, da gente retorna uma kei, né, por fronte. Eh, então a gente acaba abstraindo ali o step em si da Lap, né, o que foi retornado pra gente, na verdade.  
   
 

### 00:51:04

   
**Mateus Alcova:** E de acordo com algumas condições,  
**Aurelio Saraiva:** Mhm.  
**Mateus Alcova:** a gente consegue mandar para para tela essas quatro telas que nem se falou aí, né?  
**Renan Santos:** a gente tem algo parecido na esteira atual de auto eh,  
**Aurelio Saraiva:** Sì.  
**Renan Santos:** que não é o front que faz, tá? Mas a gente tem uma uma simplificação das steps num num workflow que a gente chama timeliner. Então, a gente transforma as steps, porque a step ela é você, não lembro agora se é igual de autofim, tá? Porque eu lembro da versão de autofim lá, só que era tipo, se você fizer um refluxo, você cria um novo item no final no final da lista ali, né? E vai sempre tendo itens diferentes. Ele não tem uma ordem, cara. Enquanto para usuário, a gente precisa ter uma ordem mais clara se de timeline que a gente já concluiu ou não. Então a gente faz uma transcrição assim do que são as steps para uma timeline, mas isso é feito no backend ainda e o front consome disso. É uma versão simplificada.  
**Aurelio Saraiva:** M.  
**Renan Santos:** Acho que funciona de uma de forma parecida assim.  
**Aurelio Saraiva:** M.  
**Renan Santos:** É que o nosso front hoje não é sequencial.  
   
 

### 00:51:57

   
**Renan Santos:** Nosso front ele é igual esse quadro que Auréli mostrou, os vermelhinhos ali, os quatro. A pessoa pode escolher o que que ela quer fazer primeiro. Se ela quer subir documentos, ela quer fazer biometria, não lembro agora tá na ordem, mas documentos e dados adicionais ali, que a pessoa escolhe. E aí agora a gente tá voltando para modelo mais sequencial, que a pessoa não tem escolha necessariamente, o usuário não tem escolha do que que ele vai fazer primeiro, mas a BU pode querer ter escolha, que a gente da entra no que horário falou de teste AB. A B pode querer primeiro pedir documento e depois mostrar a oferta, por exemplo, eh, e testar se isso vai funcionar melhor ou não. Então, acho que é é uma mandança interessante. Talvez ainda precisa ter essa transcrição mesmo do front fazendo um serviço ali, um BFF,  
**Aurelio Saraiva:** É, e pode ser e pode pode ser que a gente tenha a gente a gente venha ter a necessidade de deixar o usuário escolher,  
**Renan Santos:** né?  
**Aurelio Saraiva:** sabe? Eu posso botar uma outra tela intermediária aqui, né, no futuro, né, e dar a opção pro usuário. O que que ele quer fazer? Documento primeiro, biometria e dados bancários.  
   
 

### 00:52:47

   
**Aurelio Saraiva:** Poderia dar essa opção aqui, sabe? E aí deixar o frontend selecionar, mas é eh tudo vai depender do do que que eh como é que vai ser a experiência, né? Se a gente vê que necessidade de colocar uma opção pro usuário, a gente vai acabar colocando, né? Então é é d essa flexibilidade, né? Tarefa do usuário não necessariamente são eh são necessárias a gente a gente estabelecer uma ordem, né? Se eu não tenho independência.  
**Gustavo Bertolino:** É, pegando o gancho com o que o Renan falou de uma visão de step pro front, uma visão de step para pro back end. Eh, nessa estrutura nova a gente vai ter o front olhando para essas steps de orquestrador diretamente. Eu queria entender mais melhor essa essa conexão.  
**Aurelio Saraiva:** Eh, sim, sim, sim. A gente vai ter o front end olhando para low application que vai ter as steps em  
**Gustavo Bertolino:** Ah,  
**Aurelio Saraiva:** si.  
**Gustavo Bertolino:** entendi. É realmente um fronte orientado ao orquestrador, né?  
**Aurelio Saraiva:** É isso. O front vai est orientado orquestrador, né? Até porque, né?  
   
 

### 00:53:49

   
**Aurelio Saraiva:** Ops, cadê? Até porque, ó, eh, cada caixinha dessa aqui, sabe, ele é um componente widget. Ou seja, é um microfront auto contido com suas próprias regras de negócio, tá? O orquestrador ele vai tá, a gente vai estar orquestrando esses componentes aqui. Claro, existe algumas telas intermediárias aqui, né? Tipo, talvez de vistoria base bancários, se precisar, não sei, tá? Eu tô dando um exemplo, mas mas são coisas pontuais, mas não é regras de não é um componente de ação do usuário, né? Mas no final eu tenho componentes aqui que eu tô orquestrando, né?  
**Eduardo Maçan:** E uma coisa que pode até ser óbvia,  
**Gustavo Bertolino:** M.  
**Eduardo Maçan:** mas vale mencionar, né? A gente pode ter alguém em algum lugar, sei lá, um agente de A no futuro alterando diretamente um em nome do usuário alguma coisa no numa L application. Aí esse estado vai ter que ser incorporado e e o orquestrador vai ter que saber qual que é, tipo, vai ter que dar tomar uma próxima ação, eh, mesmo que não tenha sido orquestrada por ele inicialmente, né?  
   
 

### 00:54:58

   
**Eduardo Maçan:** A gente vai ter que ter uma coisa que a L application, ela reage às mudanças de estado dela, emite sinais e a nossa arquitetura tem que se se ajustar independente de onde esse essa alteração veio. Yeah. que é um pouco da premissa da multicanalidade que a gente não vai necessariamente implementar a gente mesmo, mas a gente tem que habilitar.  
**Aurelio Saraiva:** S  
**Marcelo Rodrigues (Marcelinho):** É só esse ponto.  
**Renan Santos:** Вот.  
**Marcelo Rodrigues (Marcelinho):** A gente precisa tomar um pouco de cuidado também, Marcel, porque eu acho que eh de alguma forma a gente vai ter que ser mais opinativo então nos estatus. Por exemplo, não faz sentido um agente alterar algo que já tá lá na frente com contrato gerado, por exemplo. Então,  
**Aurelio Saraiva:** Ah, não,  
**Marcelo Rodrigues (Marcelinho):** algumas travas a gente tem que colocar,  
**Aurelio Saraiva:** mas aí o ô Marcelinho,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** é aqui. Cadê que tá? Eh, que que o que que eu me bater de agentes aqui, tá? A gente tem a camada de IPI e aqui é low application como fonte da verdade, tá? Eh, o que a gente vai ter, por exemplo, na parte de IPI, né, de de agente, do mesmo jeito que eu tenho microfrontend especializado em coleta de biometria, microfon especializado em coleta de dados bancárias, endereço, né, eu vou ter um agente especializado em cada etapa dessa aí,  
   
 

### 00:56:12

   
**Aurelio Saraiva:** tá? E aí é quem tá orquestrando isso aqui, cara, é o orquestrador também, ou seja, o estado do da Long Application, cara, é o que que manda aqui. Pessoal pode ter começado uma jornada via web e terminado na na IA, né? Porque na verdade eu tô eu tô orquestrando agentes, né, que vão executar tarefas que precisam do do usuário ali para finalizar,  
**Marcelo Rodrigues (Marcelinho):** Ah, último ponto. É, é, eu acho que tipo, sempre depende um pouco da máquina de estado ainda do orquestrador,  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** né? Para ele falar: "Não, nesse momento precisa ser feito isso daqui. Quem vai fazer realmente aí é flexível, né?" Mas eu acho que esse ponto é importante. Não é qualquer momento que você pode fazer qualquer coisa. Eu acho que essa ideia é meio perigosa que o time até costuma falar,  
**Aurelio Saraiva:** Sim, sim,  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** sim.  
**Eduardo Maçan:** É,  
**Aurelio Saraiva:** Por isso que a gente tem o orquestrador, né? Assim, não é que o agente de Ava,  
   
 

### 00:56:53

   
**Marcelo Rodrigues (Marcelinho):** Угу.  
**Eduardo Maçan:** não.  
**Aurelio Saraiva:** cara, você já passou um, se não chegou numa etapa de documento, por exemplo, cara, o agente de A não deveria conseguir escrever numa etapa documento.  
**Eduardo Maçan:** Mas veja,  
**Aurelio Saraiva:** Так.  
**Eduardo Maçan:** eh, eu não quis dizer que eles vão acessar diretamente os dados de long e tudo que eles que que eles vão poder fazer, eles vão fazer através de APIs e mecanismo que a gente fornecer.  
**Marcelo Rodrigues (Marcelinho):** Ah, sim.  
**Aurelio Saraiva:** Olha,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Eduardo Maçan:** Eh,  
**Marcelo Rodrigues (Marcelinho):** mas qual que é o ponto maçã? Que hoje é aluno application não valida nada. Então,  
**Eduardo Maçan:** não,  
**Marcelo Rodrigues (Marcelinho):** acho que é bem legal pontuar mesmo que a gente precisa colocar essas travas,  
**Eduardo Maçan:** beleza. Não. Pois é, mas o que eu tô o que eu tô dizendo é a gente precisa se preparar para isso tudo.  
**Marcelo Rodrigues (Marcelinho):** né?  
**Aurelio Saraiva:** mas vai ter essa aplicação aqui, ó. Ô, Marcelinho, vai ter essa aplicação aqui, tá? Intermediária também.  
**Marcelo Rodrigues (Marcelinho):** Então, a gente não acessa application direto, a gente acessa por ela.  
   
 

### 00:57:37

   
**Aurelio Saraiva:** Sim. É sempre através dela. Ela que tá se conectando com o front end outras outros pontos aqui,  
**Marcelo Rodrigues (Marcelinho):** Ah, show. Ótimo conto.  
**Aurelio Saraiva:** tá?  
**Marcelo Rodrigues (Marcelinho):** É bom a gente ter esse tipo de visão, sabe? assim, quem vai passar por onde? Quem que é o crio da do funcionamento da  
**Aurelio Saraiva:** Se não, não tá aqui dentro, tá?  
**Marcelo Rodrigues (Marcelinho):** coisa?  
**Aurelio Saraiva:** É aqui pra gente conseguir garantir a consistência do processo, tá? Porque assim, se esse agente aqui vir direto na L application, né, eh,  
**Marcelo Rodrigues (Marcelinho):** É,  
**Aurelio Saraiva:** eu posso ter alguma inconsistência aqui na hora de eu rodar na web, tá?  
**Marcelo Rodrigues (Marcelinho):** exato.  
**Aurelio Saraiva:** A gente tem que ter que equilibrar isso aqui, tá? Tem que tá centralizado.  
**Marcelo Rodrigues (Marcelinho):** Uhum.  
**Gustavo Bertolino:** É, um outro ponto é sobre a questão do orquestrador ter eh a característica de ser saga. No caso, está pensando em eh redrive ou alguma coisa que precisa ser eh voltada para trás, eu preciso ir cascateando os os processos para trás também, os processos que de alguma maneira são dependentes ou atrelados a esse processo que eu tô que eu tô fazendo.  
   
 

### 00:58:41

   
**Gustavo Bertolino:** RBC.  
**Aurelio Saraiva:** É, então é que a gente não tem, a gente, por mais que a gente tá usando o conceito de SAG aqui também, tá? Mas não necessariamente a gente vai usar a parte do hallback do Saga, tá? O SAGA aqui ele tá muito eh associado, por exemplo, orquestração baseada em Saga, ou seja, significa que eh eu vou est eu vou est emitindo eventos para orquestração,  
**Gustavo Bertolino:** Угуm.  
**Aurelio Saraiva:** ou seja, né? Eh, quer dizer, significa que eu tenho uma um serviço que tá orquestrando, dizendo qual que é as próximas etapas, tá? Eh, que precisa ser executado, mas eu não necessariamente eu tô gerenciando o o haback, tipo, eu não vou ter o RBEC aqui, tá? Eu não vou ter o estado de haback, por exemplo, para voltar todas as etapas, né? Até porque isso é o ponto que a gente entra aqui no no refluxo, né? Se eu precisar fazer uma biometria, né? Talvez, beleza, eu executo a biometria novamente do cliente, mas eu vou ter que executar uma outra política que já foi executada novamente, executada anteriormente.  
   
 

### 00:59:41

   
**Aurelio Saraiva:** Então, assim, talvez eu tenha algum, é, talvez eu tenha um pouco um rollback, mas é de alguma tarefa específica, tá? Isso vai ter que estar aqui dentro do orquestrador.  
**Gustavo Bertolino:** Eh,  
**Aurelio Saraiva:** Não sei se ficou claro.  
**Gustavo Bertolino:** quando eu eh quando eu ouço saga,  
**Aurelio Saraiva:** Acho que eu vou deixar fazer.  
**Gustavo Bertolino:** eu ouço mais a questão de ter um fluxo transacional distribuído, né? Por exemplo, efeitui um pagamento, mas de alguma maneira esse pagamento eh eu solicitei o pagamento, mas de alguma maneira ele não deu certo. Aí eu preciso fazer o rollback de outras transações que são dependentes desse pagamento. Por exemplo, sei lá, a geração do contrato, preciso cancelar o contrato que foi gerado, coisas desse tipo, entendeu?  
**Aurelio Saraiva:** Sim. Eh, então, eh, acaba sendo usando a mesma linha, tá? Só que essas tarefas aqui são feitas, eh, distribuídas, tá? Algumas dessas tarefas aqui pode retornar falha e eu preciso retornar isso pro longation, né, para ele então decidir com o orquestrador o que que ele deveria fazer, se deveria dar rback naquela tarefa, voltar uma etapa, né?  
   
 

### 01:00:40

   
**Aurelio Saraiva:** Eu tenho que tomar uma decisão em algum ponto, né? Mas sim, tá? Mas assim,  
**Gustavo Bertolino:** อ  
**Aurelio Saraiva:** eu acho que o só o único ponto aqui do saga do hallback, tá? É que eu não tenho o hallback de desfazer coisas, tá? Eu acho que essa não é uma característica do nosso do nosso fluxo de negócio, tá? Saindo, desfazendo. Por exemplo, cliente preencheu dados bancários, aí chegou no terário ponto da da esteira lá, descobrimos que o dado bancário é inválido. Eu não faço hallback removendo os dados, sabe? Eu sempre meto,  
**Gustavo Bertolino:** M.  
**Aurelio Saraiva:** ó, eu coloco de volta o usuário no estado de coleta de dados bancários, né, e ele preenche aquela informação ou eu auto completo com a informação anterior para ele corrigir, né, nesse ponto assim, ou seja, eu volto uma uma tarefa, não necessariamente eu removo os dados e e faço rollback,  
**Gustavo Bertolino:** Bora.  
**Aurelio Saraiva:** né,  
**Gustavo Bertolino:** Bora.  
**Aurelio Saraiva:** mas é um bom ponto aí, tá? É, até bom deixar claro essas coisas que não é rollback de dados, né, de transações, né?  
   
 

### 01:01:46

   
**Aurelio Saraiva:** É, gente, eu preciso também sair para jantar.  
**Renan Santos:** Boa, galera. Eh, eu entrei pelo celular aqui porque eu tô bem travado o PC e eu queria olhar o Cand, não tô conseguindo olhar no calendário, tá? Mas eu marquei, vou tentar lembrar de cabeça aqui. Eu marquei para, nessa semana não vai ter mais nada desse assunto específico, tá? Então aqui acho que era o primeiro, era um resumão aí que eu queria trazer paraas ideias também. A gente rol para essa parte técnica. Eh, em paralelo aqui algumas pessoas, STF e tal, a gente vai discutindo ainda essa evolução de alguma forma ali coisa pra gente puxar já, tá? Para na semana que vem já ter algo mais ou menos meio pronto. Mas eu tô vendo a semana do carnaval ainda como bastante estudo, tá? Bastante investigação, eh, bastante troca, conversa ali. A gente não vai ter board,  
**Aurelio Saraiva:** Так.  
**Renan Santos:** já vai ter um board pronto, mas não vai ter tanta tesque, não vai ter tanta preocupação ainda, tá? De board, tesque, enfim, isso aí a gente deixa pra semana seguinte, próximo carnaval. Na quarta-feira eu marquei mais uma sessão dessa, quarta e quinta da semana que vem de Tech Discovery ainda, tá?  
   
 

### 01:02:48

   
**Renan Santos:** Pra gente fechar alguns pontos. E eu marquei na quinta, eu peguei duas horas de reunião, acho ruim, tá? Mas depois a gente pode discutir lá na semana que vem, eh, pra gente fazer aquela troca de conhecimento que a gente comentou. Então, Marcelinho apresentar sobre temporal, eh, o pessoal de benefícios ali, o Renato e o Mateus, falar um pouquinho sobre os desafios lá e tal, arquitetura, a gente falar do microfrontin, que acho que o Mateus tá bem por dentro ali já, de como vai ficar, que até foi uma dúvida ali que o Gustavo perguntou, né, como é que vai ficar essa comunicação. Talvez já dê para dar uma visão legal. E caso a gente ainda queira, alguém ainda tem alguma dúvida sobre Autoeclique, sobre a esteira, como tá hoje, a gente pode entrar no detalhe também, tá? que que é a esteira atual, o que que é a expectativa que a gente tem. Eh, enfim, a gente pode entrar um pouco mais em detalhe disso.  
**Aurelio Saraiva:** É, eu acho que a gente pode entrar também um pouco detalhe no processo de rollout.  
**Renan Santos:** Beleza?  
**Aurelio Saraiva:** Como é que a gente vai rolloutar isso aí? Eu acho que é um ponto importante  
   
 

### 01:03:37

   
**Renan Santos:** Boa. Perfeito. Então,  
**Aurelio Saraiva:** também.  
**Renan Santos:** na quarta, quarta e quinta-feira lá a gente segue com as conversas. eh até lá fechar os pontos que a gente tem no time atual, eh fechar as pontas ali, não deixar sobrar muita coisa pra gente poder vir inteiro ali 100% pro Novo Auto e aí Aurélio e acho que Rodolfo também ali, tá? É, aqui eu trouxe os dev só dos dois times aqui de arquitetura e implantação, tá? Se vocês acharem que é legal começar a puxar alguém lá do time de assets, eu não lembro qual que é o teu time lá, Rodolfo, acho que é o teu de assets, né? As,  
**Rudolfo Borges Oliveira:** Exatamente isso.  
**Renan Santos:** pô, começar a chamar mais algum alguns devs do time ali, porque daí já vai estar mais tranquilo de agenda, tá? Teoricamente essas pessoas já vão estar 100% disponíveis aqui para começar a fazer algo um pouco mais nível tribo mesmo, tá? Principalmente a parte da tribo que está envolvida nesse projeto, porque acho que não são todos, tem pelo menos dois times ali que não tem envolvimento direto, mas é legal para essa galera também começar a participar, porque daqui a gente vai derivar algumas tarefas ali também.  
   
 

### A transcrição foi encerrada após 01:05:03

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
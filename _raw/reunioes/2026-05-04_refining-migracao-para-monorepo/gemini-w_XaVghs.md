# ð Observações  

 mai. 4, 2026

## Refining - Migração para Monorepo

convidado [Luiz Morais](mailto:luiz.morais@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [Refining - Migração para Monorepo](https://calendar.google.com/calendar/event?eid=Nmg5djI5aXIxdmpnNzcza3JkOGU4amk2bnYgbHVpei5tb3JhaXNAY3JlZGl0YXMuY29t) [Refining - Migração para Monorepo - 2026/05/04 16:30 GMT-03:00 - Recording](https://drive.google.com/file/d/1xQaoMoMTMkxsTwBAM2P90JOKyqiICfHZ/view?usp=drive_web)

Registros da reunião [Gravando 2](https://drive.google.com/file/d/10XLixqjIe1dhn5JlsosobUZNtSDD-HDg/view?usp=drive_web) [Gravação](https://drive.google.com/file/d/1xQaoMoMTMkxsTwBAM2P90JOKyqiICfHZ/view?usp=drive_web) 

  
  

### Resumo

Reunião definiu arquitetura para migração de microfrontends para monorepo via estimativas detalhadas de esforço técnico.  
  
**Estrutura do Novo Monorepo**  
A iniciativa migra microfrontends para o monorepo customer-journey-widget utilizando orquestração centralizada e modo de renderização application. A equipe adotou um padrão de organização modular separando configurações de interface e chamadas de API.  
  
**Estimativas e Planejamento**  
Foram estimadas as tarefas técnicas para biometria e documentoscopia, focando na migração de UI e resolução de dependências. A decisão final fixou pontuações para cada etapa, priorizando o fluxo de trabalho integrado.  
  
**Riscos e Dependências**  
A equipe identificou desafios como a complexidade de testes integrados e potenciais bloqueios externos relacionados a integrações com terceiros. A estratégia mitigará atrasos através de programação em par e foco total na migração.

  
  

### Próximas etapas

  - \[Luiz Morais\] Verificar Observabilidade: Consultar informações atualizadas sobre observabilidade. Atualizar a seção ou remover o conteúdo caso não haja informações novas.
  - \[A Equipe\] Criar MFE: Criar estrutura inicial do Micro Frontend de biometria. Rodar script de automação, limpar arquivos e configurar estrutura básica.
  - \[A Equipe\] Criar MFE: Criar estrutura inicial do Micro Frontend de documentoscopia. Rodar script de automação, limpar arquivos e configurar estrutura básica.
  - \[A Equipe\] Migrar Variáveis: Transferir variáveis de ambiente e configurações para o novo MFE de biometria.
  - \[A Equipe\] Migrar Variáveis: Transferir variáveis de ambiente e configurações para o novo MFE de documentoscopia.
  - \[A Equipe\] Criar Módulo: Criar módulo/package de biometria, eliminando a pasta BFF temporariamente.
  - \[A Equipe\] Criar Módulo: Criar módulo/package de documentoscopia, eliminando a pasta BFF temporariamente.
  - \[A Equipe\] Configurar Code Owners: Configurar o arquivo Code Owners para o novo MFE de biometria.
  - \[A Equipe\] Configurar Code Owners: Configurar o arquivo Code Owners para o novo MFE de documentoscopia.
  - \[A Equipe\] Conectar Módulo: Conectar o package/módulo de biometria ao widget principal do Customer Journey.
  - \[A Equipe\] Conectar Módulo: Conectar o package/módulo de documentoscopia ao widget principal do Customer Journey.
  - \[A Equipe\] Configurar Roteamento: Configurar rotas iniciais de biometria no modo application. Importar estrutura de rotas e componentes placeholder.
  - \[A Equipe\] Configurar Roteamento: Configurar rotas iniciais de documentoscopia no modo application. Importar estrutura de rotas e componentes placeholder.
  - \[A Equipe\] Estruturar Layout: Estruturar Base Layout de biometria. Reutilizar componentes utilitários do pacote shared para header e footer.
  - \[A Equipe\] Estruturar Layout: Estruturar Base Layout de documentoscopia. Reutilizar componentes utilitários do pacote shared para header e footer.
  - \[A Equipe\] Migrar Componentes UI: Migrar código de componentes de interface (UI) de biometria. Separar chamadas de API, ajustar testes e garantir aprovação no build.
  - \[A Equipe\] Migrar Componentes UI: Migrar código de componentes de interface (UI) de documentoscopia. Separar chamadas de API, ajustar testes e garantir aprovação no build.
  - \[A Equipe\] Migrar Clientes HTTP: Migrar clientes HTTP (Axios) de biometria para o diretório client. Seguir o padrão de exemplo do additional data client.
  - \[A Equipe\] Migrar Clientes HTTP: Migrar clientes HTTP (Axios) de documentoscopia para o diretório client. Seguir o padrão de exemplo do additional data client.
  - \[Thiago Lobo Da Silva\] Comentar Pontos: Enviar comentários ou discordâncias sobre os pontos e estimativas após a reunião.
  - \[O grupo\] Negociar Foco: Conversar com Gui para garantir foco total na migração e adiar tarefas paralelas, assegurando garantias de prazo.

  
  

### Detalhes

  - **Introdução e Contexto da Migração para Monorepo**: O objetivo da gravação é apresentar o \*spike\* de migração dos microfrontends de biometria e documentoscopia de \*Trust Apps\* para o monorepo \`customer-journey-widget\`, seguindo os novos padrões arquiteturais. A iniciativa faz parte de uma padronização arquitetural da Creditas para eliminar silos de BU (Unidades de Negócio) e inclui pilares como padronização de entrada via Widgets com \*Shell Orchestrator\* e centralização do motor financeiro por APIs. O monorepo de \*widgets\* visa garantir autonomia das equipes (\*squads\*), composição flexível e observabilidade centralizada.
  - **Visão Geral da Arquitetura Monorepo e Fluxo de Usuário**: O fluxo do usuário é recebido pelo orquestrador \`customer-journey-web\`, que controla as etapas, enquanto os \*widgets\* residem no repositório \`customer-journey-widget\`. Dentro do \*widget\*, há um BFF (Backend for Frontend) que se comunica com serviços \*backend\*, sendo que o padrão futuro para composição de API, que exige dados de \*endpoints\* diferentes, é utilizar uma plataforma \*GraphQL\* centralizada para orquestração de APIs. O orquestrador integra os \*widgets\* e gerencia o fluxo de navegação do usuário.
  - **\*\*Estrutura de \*Widgets\* e Fluxo de Dados no Monorepo\*\***: O monorepo de \*widgets\* é visto como "instrumentos da orquestra", onde cada módulo (biometria, oferta, etc.) é independente para desenvolvimento, teste e atualização. A estrutura de um microfrontend tem uma pasta em \`apps/p\` para configurações (rotas e roteamento), mas os componentes de interface e chamadas de API ficam em \`packages\`. O fluxo de dados começa no orquestrador, passa pela camada de interface, camada \*client\* e, eventualmente, pelo BFF próprio do monorepo, embora inicialmente o projeto fará um \*bypass\* para o BFF externo.
  - **Criação de Novos Microfrontends e Documentação de Apoio**: A criação de novos microfrontends segue três etapas: criação da configuração inicial em \`apps/p\`, criação do módulo em \`packages\` (para UI e \*client\*) e configuração no \*shell app\*. O \*spike\* contém várias referências e documentações técnicas, incluindo materiais específicos para auxílio de modelos de IA e diretrizes de desenvolvimento (como tags NX e padrões de código).
  - **\*\*Modos de Renderização de \*Widgets\*\*\***: O \*Shell Orchestrator\* utiliza dois modos de renderização: \*application\* (que usa o \*router\* do \*browser\* e exibe as rotas na URL) e \*parcel\* (que usa \*memory router\* e é embutido sem aparecer na URL do \*host\*). A engenharia recomenda o uso do modo \*application\* devido às vantagens em observabilidade, e a equipe já havia decidido previamente seguir com este modo.
  - **Observabilidade e Diferenças Técnicas Mapeadas**: A seção sobre observabilidade será postergada, pois os \*links\* para a documentação do DataDog foram removidos, e a equipe concorda em manter a implementação atual e reavaliar o padrão de observabilidade futuramente. As diferenças técnicas entre o monorepo atual (\*Trust Apps\*) e o alvo são mínimas, geralmente de uma ou duas versões de \*libs\* (ex: React 17 para 18). Há um risco de duplicação de bibliotecas que pode quebrar \*hooks\* e \*context\* silenciosamente, exigindo a externalização de dependências.
  - **Análise de Custo e Viabilidade da Migração**: A migração do frontend terá um custo baixo, pois o código será transferido integralmente com atualizações mínimas, focando em ajustes de configuração e separação de UI e \*client\*. No entanto, a migração do BFF é classificada como de custo alto, devido à mudança de paradigma de um BFF unificado para um padrão de um BFF por \*widget\* e a introdução de composição de API via \*GraphQL\*.
  - **\*\*Questão da Biometria via \*Link\* e Coexistência de Repositórios\*\***: Há uma pendência sobre a criação de uma \*feature\* para exibição de biometria e documentoscopia via \*link\* (desejada pelo time de orquestração), que não inviabiliza a migração do frontend, mas deve ser monitorada por um \*spike\* separado. Foi confirmado que o sistema antigo e o novo irão coexistir por um tempo, e o orquestrador será configurado para direcionar o fluxo, o que significa que o trabalho de migração dos componentes pode prosseguir.
  - **Estimativa de Esforço para Criação Inicial do Microfrontend (Biometria/Documentoscopia)**: A criação inicial dos microfrontends de biometria e documentoscopia no monorepo (que envolve rodar o \*script\*, criar a estrutura e limpá-la) foi estimada em 3 dias para cada microfrontend. Esta estimativa é ligeiramente mais alta do que o esperado devido à necessidade de leitura extensa de documentação inicial e a possibilidade de atrasos no \*code review\* de outras equipes.
  - **\*\*Estimativa de Esforço para Migração de Variáveis e Criação do Módulo (\*Package\*)\*\***: A migração das variáveis (como arquivos \`.env\`) foi estimada em 1 dia para cada microfrontend, pois é considerada uma tarefa de baixo impacto. A criação do módulo ou \*package\* (onde ficarão os componentes e \*client\*), que também inclui a remoção da pasta do BFF, foi estimada em 2 dias para cada microfrontend.
  - **\*\*Estimativa de Esforço para Configuração e Conexão do \*Widget\* ao Módulo\*\***: A configuração dos \*builds\* (incluindo o entendimento da documentação e testes iniciais) foi estimada em 2 dias para cada microfrontend. A tarefa de conectar o \*widget\* (\*apps\*) ao módulo (\*package\*), um padrão novo e diferente da arquitetura atual, foi considerada mais desafiadora e estimada em 3 dias para cada microfrontend.
  - **\*\*Estimativa de Esforço para Configuração do Roteamento e Estruturação do \*Base Layout\*\*\***: A configuração do roteamento inicial, que envolve a estrutura de rotas e a aplicação do modo \*application\*, foi estimada em 2 dias para cada microfrontend. A estruturação do \*Base Layout\* (que inclui a migração do \*header\* e \*footer\* para utilizar componentes do pacote \`shared\` do monorepo) foi estimada em 3 dias para cada microfrontend, devido ao potencial de surgimento de conflitos na importação de bibliotecas e componentes.
  - **Estimativa de Esforço para Migração dos Componentes de UI**: A migração dos componentes de UI (Interface do Usuário) é considerada uma das tarefas mais pesadas, exigindo a separação do código de UI das chamadas de API, ajuste de testes e conformidade com o \*build\* do monorepo. O esforço para esta tarefa foi estimado em 3 dias para cada microfrontend, com a consciência de que pode haver estouro do tempo devido à complexidade de testar e ajustar os \*imports\* e padrões.
  - **\*\*Estimativa de Esforço para Migração dos \*Clients\* HTTP\*\***: A migração dos \*clients\* HTTP (chamadas do Axios, que antes chamavam o BFF externo) para o diretório de \*client\* do novo monorepo foi discutida. Foi decidido que a comunicação entre a UI e o \*client\* será testada em uma tarefa posterior, para manter o escopo desta tarefa focado apenas na migração e organização dos arquivos.
  - **Próximos Passos e Estimativa Geral**: A equipe está no meio da pontuação das tarefas de migração do frontend. O Guilherme Malinski solicitou um prazo para a conclusão da migração do frontend de biometria e documentoscopia, pois esta é a prioridade atual para a inclusão dos \*steppers\*.
  - **Discussão da Estimativa da Migração e Testes Unitários (17, 18)**: Luiz Morais detalhou três \*spikes\* futuros, incluindo a laminação do BFF, acompanhamento para biometria e melhoria de externalização. A equipe debateu a estimativa de esforço para a migração e testes unitários (17, 18), com Gustavo Akira Uekita e Luiz Morais concordando que três pontos seriam apropriados, dado o potencial de quebras e a necessidade de verificar a compatibilidade com o Axos. Eles notaram que o plano era focar apenas na migração e testes unitários, adiando testes integrados para mais tarde.
  - **Estimativa para Resolução de Dependências (19, 20)**: A discussão sobre a resolução de dependências (19, 20) foi reconhecida como incerta, sendo uma "caixinha de surpresas". Luiz Morais sugeriu dois dias como uma estimativa razoável, considerando que seria necessário apenas rodar, testar e corrigir funções \*deprecated\*. Gustavo Akira Uekita concordou que dois dias eram razoáveis, estabelecendo um meio-termo entre o cenário otimista de um dia e o pessimista de uma semana.
  - **Considerações sobre Bloqueios Externos (Serasa)**: A equipe expressou preocupação com bloqueios externos, especificamente em relação a integrações externas como o Serasa, o que pode exigir a abertura de uma nova URL devido a questões de CORS. Luiz Morais concordou que essa variável precisava ser considerada durante a fase de testes, pois pode haver bloqueios no Cong ou a necessidade de uma nova URL para comunicação. Thiago Lobo Da Silva precisou se ausentar da reunião, mas indicou que acompanharia o final da gravação e enviaria comentários se necessário.
  - **Aposta e Confirmação de Pontuação para Tarefas Iniciais**: Luiz Morais e Gustavo Akira Uekita consolidaram a aposta de três pontos para as primeiras tarefas, considerando-a razoável para mitigar riscos e evitar subvalorização do trabalho. Eles discutiram que essa estimativa deixaria uma margem para a etapa de testes. Luiz Morais confirmou que a pontuação para a tarefa 17, 18 e 19, 20 seria 3 e que a tarefa 19, 20 seria para resolver as dependências.
  - **Configuração do Fluxo Rejeitado no Widget de Biometria (21)**: A tarefa de configurar o fluxo rejeitado no \*widget\* de biometria envolve configurações no \*customer journey web\* e na orquestração. Eles esclareceram que é necessário configurar um parâmetro para que o sistema entenda que a biometria foi concluída (aprovada ou rejeitada) e avance para a próxima etapa. Eles concordaram que a estimativa seria de dois pontos, apesar de envolver regras complexas, pois o teste integrado ficaria para depois.
  - **Configuração da Orquestração do Widget (21)**: A equipe diferenciou a configuração do fluxo (quem manda e para onde vai) da configuração da orquestração do \*widget\*, que envolve a amarração do \*step\* do microfrontend. Gustavo Akira Uekita considerou esta tarefa, que conecta as configurações para que o orquestrador as execute, como sendo relativamente fácil, estimando-a em dois pontos, pois grande parte é apenas configuração e não teste completo.
  - **Configuração do Build e Teste Integrado Completo**: A configuração do \*build\* (24) foi estimada em dois pontos. A principal discussão de estimativa de esforço se concentrou no teste integrado completo (27, 28), o "ponto de ouro", que exige testar não apenas o \*widget\* em si, mas o fluxo integrado com outros \*widgets\*. Gustavo Akira Uekita sugeriu cinco pontos (equivalente a três dias) ou até oito (uma semana), devido à complexidade de testar múltiplos caminhos (felizes e ruins) e a possível dependência de outros times.
  - **Foco no Trabalho e Negociação de Prazo**: A equipe decidiu estimar cinco pontos para o teste integrado completo (27, 28) com a ressalva de que o prazo poderia estourar para mais em caso de dependências externas. Luiz Morais e Gustavo Akira Uekita concordaram que era essencial negociar com Gui para garantir foco total na migração, uma vez que o time é bloqueador. Eles planejam se concentrar nas tarefas até o ponto 30 e usar \*pair programming\* para gerenciar o prazo, garantindo que o contexto seja mantido para todos.
  - **Deploy e Teste de Produção**: A estimativa para o \*deploy\* e teste de produção foi decidida em três pontos, reconhecendo que, embora o teste de produção em si seja rápido, pode haver pequenas dependências ou reclamações que precisam ser resolvidas. Gustavo Akira Uekita reforçou que a prioridade é garantir que o sistema abra e esteja rodando, e não testar todo o fluxo em detalhe.
  - **Criação de Dashboard e Atualização de Documentação**: A criação do \*dashboard\* foi considerada trabalhosa, mas não excessivamente complexa, pois envolve replicar painéis existentes. A atualização da documentação (31, 32, 33, 34) foi estimada em cinco pontos (três dias) devido à grande quantidade de informações e o escopo da migração, que torna grande parte da documentação atual obsoleta, sendo um esforço considerável.
  - **Pontos de Incerteza (Observabilidade e Monitores)**: A equipe identificou a observabilidade, monitores de \*frontend\* e a biblioteca DataDog como grandes pontos de atenção e indefinição, já que a documentação foi alterada e os padrões para essas áreas ainda estão em discussão. Eles decidiram que, apesar das indefinições, o prazo externo para a entrega principal não seria afetado, pois se trata de prazo interno.
  - **Revisão e Encerramento da Estimativa**: Luiz Morais e Gustavo Akira Uekita concordaram com a granularidade das tarefas. Gustavo Akira Uekita sugeriu que a descrição da criação do \*dashboard\* poderia ser mais detalhada para facilitar o entendimento por terceiros. Eles decidiram que a estimativa final seria de três pontos para atualização da documentação e cinco para o \*dashboard\*.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=doTbC6dCFdHCZGv87qfHDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precis
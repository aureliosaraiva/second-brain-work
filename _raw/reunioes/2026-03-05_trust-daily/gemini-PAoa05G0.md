# ð Observações  

 5 de mar. de 2026

## \[Trust\] Daily

Convidados [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://www.google.com/calendar/event?eid=Y3VnaDJzYTRnMnZ0OG8wZDBlNDVyYzluZTFfMjAyNjAzMDVUMTQwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) [Anotações do Gemini](https://docs.google.com/document/d/1knuhr6vakBjlT7mHIs2MJXkDtOdnriRWqH2LRwPbdaI/edit?usp=meet_tnfm_calendar) 

Registros da reunião [Transcrição](?tab=t.idkrqfyhsuxc) 

  

### Resumo

Gustavo Akira Uekita compartilhou o andamento da revisão de *dashboards* e monitores para o Serasa e Único, visando aprimorar o monitoramento, e abordou questões de taxa de conversão e *drivers* de biometria. Thiago Lobo Da Silva atualizou o grupo sobre a reprodução bem-sucedida do *footer* do Único e sua implementação em *staging*. A equipe discutiu as preferências de praias na Bahia, com Rudolfo Borges Oliveira e Henrique Luiz Sousa compartilhando gostos por Porto Seguro e Morro de São Paulo, e Luiz Morais e Rudolfo Borges Oliveira recomendando resorts e o litoral em vez do Pelourinho, o qual Henrique Luiz Sousa e sua equipe acharam assustador.  
  
Luiz Morais informou sobre a conclusão da pontuação de tarefas no JIRA e a decisão de não seguir com a ID Wall para evitar grande impacto, além de adiar a demonstração de ingestão e documentoscopia para hoje com Thiago Lobo Da Silva, remarcando com Rudolfo Borges Oliveira para a próxima semana. Rudolfo Borges Oliveira e a equipe discutiram a nova arquitetura para o *custom journey* utilizando o Temporal IO como orquestrador, migrando componentes de biometria para um novo repositório com o padrão *application* (Single SPA) para melhorar o *caching* e a performance.  
  
Gustavo Akira Uekita alertou que a equipe Trust focará em novas funcionalidades *mobile*, enquanto a equipe de Componentes será responsável pela manutenção dos componentes existentes, e Rudolfo Borges Oliveira agendará uma reunião para apresentar a nova arquitetura e o fluxo de negócios, que envolve a migração de componentes de biometria para o *custom journey web*.

### Detalhes

  - **Revisão de Dashboards e Monitores**: Gustavo Akira Uekita informou que terminou de rever os dashboards e estava, em seguida, revisando alguns monitores, além de criar novos. Eles mencionaram testar algumas teorias e refatorar itens para o Serasa, incluindo a criação de alguns monitores para esse processo. O objetivo era testar novas ideias em relação aos componentes ([00:00:00](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.l1f337o0orag)).
  - **Questões Técnicas na Chamada**: Erika Miwa Takahama questionou se a entrada na chamada havia sido estranha para as outras pessoas, mencionando o aparecimento de um modal. Gustavo Akira Uekita e Rudolfo Borges Oliveira explicaram que isso provavelmente ocorreu devido ao assistente Gemai estar ligado, que é o que realiza a transcrição da chamada ([00:01:28](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.dbjbmahd3r6n)).
  - **Conversa sobre o Clima e Localização**: Thiago Lobo Da Silva perguntou a Rudolfo Borges Oliveira se eles estavam em Salvador ou Fortaleza, e Rudolfo Borges Oliveira confirmou que estava em Salvador. Eles relataram que havia chovido bastante até recentemente, mencionando três dias de chuva que afetaram algumas cidades no interior da Bahia, em um evento semelhante ao ocorrido em Minas Gerais ([00:01:28](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.dbjbmahd3r6n)).
  - **Preferências de Praias na Bahia**: Henrique Luiz Sousa expressou sentir saudades de Porto Seguro, enquanto Rudolfo Borges Oliveira afirmou preferir as praias de Porto Seguro e Morro de São Paulo em vez das de Salvador. Henrique Luiz Sousa destacou que gostou muito da praia de Guarajuba, embora ela seja mais distante de Salvador ([00:02:27](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.h8j6folxrhov)).
  - **Impressões sobre o Pelourinho e Recomendações de Resortes**: Henrique Luiz Sousa compartilhou que o Pelourinho os assustou, mencionando ruas estreitas e a presença de pessoas em situação de rua ou usuários de drogas, o que os levou a não descer do carro ([00:03:10](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.vogu8g2l04uk)). Luiz Morais sugeriu que a promoção do Pelourinho na TV, devido ao gasto de dinheiro público e valor histórico, faz com que as pessoas de fora pensem que é o melhor lugar de Salvador. Luiz Morais e Rudolfo Borges Oliveira recomendaram explorar o litoral, com Luiz Morais sugerindo o resort Catuçaba e outras praias do sul da Bahia, como Itacaré, que Rudolfo Borges Oliveira também recomendou por suas trilhas, surfe e cachoeiras ([00:04:50](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.badxuc1s4o9l)).
  - **Status da Implementação do Footer Único**: Thiago Lobo Da Silva informou ter conseguido reproduzir o \*footer\* do Único, que exigia tags específicas e o mesmo CSS usado no Serasa, e que a implementação funcionou. Eles mencionaram que o \*footer\* foi testado em \*staging\* e está em um \*draft PR\*, que seria revisado após o almoço ([00:08:18](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.5k3agown4nhz)). Eles discutiram sobre a ausência de um elemento específico no \*footer\* da Único (o "reclame aqui"), mas Erika Miwa Takahama aprovou manter o \*footer\* atual ([00:09:23](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.nudzlf2f6lrt)).
  - **Detalhes do Footer e Arquitetura**: Foi esclarecido que o \*footer\* em questão é o da página de benefícios, que tem o componente “reclame aqui”. Luiz Morais explicou que o \*footer\* de benefícios é adicionado pela aplicação deles, além do \*Microfrontend\* (MF) da equipe, e que a ideia é que o MF da equipe seja utilizado como um componente dentro das experiências externas ([00:10:15](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.8yvwh8b671zw)). Rudolfo Borges Oliveira notou que isso se encaixaria no \*basel\* que eles estavam construindo no novo repositório ([00:11:16](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.1dyspq8to90c)).
  - **Atualização e Planejamento de Tarefas (Tasks)**: Luiz Morais reportou que havia concluído a pontuação das tarefas (tasks), atualizando-as com os pontos e criando-as no JIRA ([00:11:16](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.1dyspq8to90c)). Eles mencionaram ter removido a tarefa de \*fallback\* de análise, simplificando o fluxo, e ajustado o nível de abstração nas descrições das tarefas, conforme discutido no dia anterior ([00:12:30](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.npeyjwnt6iys)). O total de pontos para as tarefas é de 29 ([00:13:55](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.ca3d69xbk5p3)).
  - **Revisão de Spikes e Recomendação da ID Wall**: Luiz Morais informou que iria revisar os \*spikes\* de \*CAP\* e o \*dial\* customizado feito por Gustavo Akira Uekita. A equipe concordou em não seguir com a ID Wall, embora a recomendação oficial do time seja sinalizar que a integração geraria um grande impacto, mas sem desclassificar o fornecedor. Gustavo Akira Uekita confirmou ter fornecido a matriz comparativa de todos os pontos e características consideradas para a ID Wall ([00:13:55](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.ca3d69xbk5p3)).
  - **Demonstração de Ingestão e Documentoscopia**: Luiz Morais havia agendado uma demonstração de ingestão e documentoscopia para o dia anterior com Rudolfo Borges Oliveira e Thiago Lobo Da Silva, mas a demonstração foi adiada para hoje. Eles decidiram realizar a demonstração apenas com Thiago Lobo Da Silva, pois Rudolfo Borges Oliveira não estaria disponível, e reagendar com Rudolfo Borges Oliveira na semana seguinte, já que Thiago Lobo Da Silva estava puxando as tarefas ([00:15:52](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.4nu2icfmmqj5)).
  - **Progresso em Métricas e Monitores para a Único**: Gustavo Akira Uekita relatou ter criado os dashboards de recursos para a Único e estava criando monitores, incluindo \*composite monitors\*, para aprimorar o monitoramento. A nova abordagem visa evitar falsos positivos nos monitores de taxa de erro (\*error rate\*) ao combinar monitores de \*throughput\* mínimo e \*error rate\* ([00:16:59](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.baece2wnsj83)). Eles também planejam criar um monitor único e multi-alerta para todos os \*endpoints\* da Único, diminuindo o número total de monitores ([00:18:24](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.a0ztguuy79lw)).
  - **Questões da Taxa de Conversão e Drivers de Biometria**: Gustavo Akira Uekita mencionou que o problema com a taxa de conversão não havia melhorado e que eles enviariam um e-mail com o \*status\* atual, mantendo o item bloqueado. Eles estavam em contato com as equipes de motores e Decision sobre o \*driver\* de biometria e agendaram uma reunião para repassar informações de iOS para a equipe de componentes ([00:18:24](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.a0ztguuy79lw)). Henrique Luiz Sousa solicitou que Gustavo Akira Uekita desse uma visão geral desses \*drivers\* para a equipe, e a participação de outros membros, como Luiz Morais, foi considerada para melhor contextualização e entendimento ([00:19:44](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.bzlmd0qcsrpt)).
  - **Divisão de Responsabilidades Mobile**: A equipe Trust focará em entregar novidades, como novos fornecedores e componentes de documentoscopia, incluindo a parte \*mobile\*. A manutenção e sustentação dos componentes \*mobile\* já existentes serão de responsabilidade da equipe de Componentes ([00:20:43](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.uiyndmbk8rl9)). Gustavo Akira Uekita alertou que o desenvolvimento \*mobile\* (iOS) é mais complexo de atualizar do que o \*web\* ([00:21:42](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.j3xnktb6sj75)).
  - **Arquitetura e Migração de Componentes de Biometria**: Rudolfo Borges Oliveira tinha um ponto para alinhar com Henrique Luiz Sousa sobre a migração dos componentes de biometria para o \*custom journey\*. Rudolfo Borges Oliveira estava portando componentes de benefícios para o novo repositório e a entrega dos componentes de biometria estava prevista para o \*roadmap\* de abril ([00:22:57](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.6gbysjg44toe)). A arquitetura do novo sistema envolverá um orquestrador (\*custom journey web\*) e \*widgets\* (componentes criados) ([00:24:04](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.9c1h0a4fopbe)).
  - **\*\*Orquestração de Fluxos e \*Sagas\*\*\***: Rudolfo Borges Oliveira explicou que o orquestrador fará a representação da jornada, e o temporal IO será usado para orquestrar os componentes e fluxos, trabalhando em conjunto com as implementações web ([00:25:03](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.pdxtjyyyeyg6)). A ideia é migrar os componentes de biometria do \*Trust App\* para o repositório de \*widgets\*. A nova arquitetura utiliza o padrão \*application\* (Single SPA) para microfrontends, onde cada componente é uma aplicação com rotas específicas, diferentemente do padrão \*partial\* usado anteriormente pela Trust ([00:26:17](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.nit9rd4qgdo3)).
  - **Benefícios da Nova Arquitetura e Evolução**: Luiz Morais e Gustavo Akira Uekita concordaram que a nova arquitetura de rotas específicas para cada componente pode melhorar o \*caching\* e a performance, facilitando o pré-carregamento de dados para melhorar a experiência do usuário ([00:28:07](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.kzv0g4ummfub)). Rudolfo Borges Oliveira confirmou que o orquestrador do \*backend\* é o Temporal IO, responsável por orquestrar os \*steps\* do fluxo, e os \*backends\* existentes (como \*LAP\* e \*Assets\*) serão adaptados, mas permanecerão os mesmos ([00:30:03](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.ehddim8u93cr)). A nova arquitetura seguirá um padrão de \*saga orquestrada\*, onde o \*LAP\* será responsável por salvar os \*steps\* da jornada, de forma semelhante à jornada de benefícios ([00:30:58](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.utzdmfby22g5)).
  - **Visão e Entendimento do Fluxo de Negócio**: A equipe reconheceu que a nova proposta de arquitetura era promissora para centralizar os fluxos e a documentação, tornando o processo mais claro ([00:31:36](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.eigp6ix77zag)). Eles discutiram a importância de entender o fluxo de negócios em um alto nível para mitigar a dependência de serviços externos, como a TransUnion, e compreender o impacto das mudanças nas comunicações externas, como com o PSP ([00:33:24](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.hk1el02q27wp)). Rudolfo Borges Oliveira se comprometeu a agendar um momento para apresentar a nova estrutura quando um membro da equipe retornar de férias ([00:34:15](https://docs.google.com/document/d/1D5-Fg8xFrbgSunb3MchYwPTB6kFxaLI2VKZPAoa05G0/edit?ouid=108913238464406425154#heading=h.pju2ft5jzd4u)).

### Próximas etapas sugeridas

  - Thiago Lobo Da Silva irá abrir o PR e postar um print ou vídeo demonstrando o funcionamento do footer e header reproduzidos no staging, conforme alinhado com o mesmo CSS do Serasa.
  - Luiz Morais irá revisar os spikes da CAP e do custom dial que Gustavo Akira Uekita fez.
  - Luiz Morais irá dar uma olhada superficial no spike do ID wall para se manter informado.
  - Luiz Morais irá fazer uma demonstração da ingestão e documentoscopia versus o código principal para Thiago Lobo Da Silva e gravar para Rudolfo Borges Oliveira assistir depois.
  - Gustavo Akira Uekita irá mandar um e-mail com os status de conversão e manter o item bloqueado.
  - Gustavo Akira Uekita irá puxar um overview com o time sobre o funcionamento dos drivers de biometria.
  - Rudolfo Borges Oliveira irá marcar uma reunião para apresentar a estrutura e compartilhar o entendimento da orquestração com o grupo, após a volta de Kid das férias.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=_7JhtAedYWXbVX58C2Y9DxIOOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 5 de mar. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Gustavo Akira Uekita:** Fala tchau.  
**Thiago Lobo Da Silva:** Opa,  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** beleza.  
**Gustavo Akira Uekita:** E você?  
**Thiago Lobo Da Silva:** Certo. Deixa eu botar o fone  
**Gustavo Akira Uekita:** Boa.  
**Thiago Lobo Da Silva:** aqui.  
**Gustavo Akira Uekita:** É.  
**Thiago Lobo Da Silva:** Agora sim.  
**Gustavo Akira Uekita:** Vou. Tô revendo os últimos. Tô revendo os dashboards. Acabei de agora, acabei de terminar os dashboards. Agora eu tô revendo alguns monitores.  
**Thiago Lobo Da Silva:** Ah, boa.  
**Gustavo Akira Uekita:** Bom dia,  
**Rudolfo Borges Oliveira:** Bom dia,  
**Gustavo Akira Uekita:** Rodolfo.  
**Thiago Lobo Da Silva:** Bom  
**Rudolfo Borges Oliveira:** pessoal.  
**Thiago Lobo Da Silva:** dia.  
**Gustavo Akira Uekita:** Sei que era pro time de componentes ver isso, mas queria testar  
**Thiago Lobo Da Silva:** Hum.  
**Gustavo Akira Uekita:** algumas teorias. Aí eu já queria testar algumas novas, algumas coisas novas também que eu tava estudando.  
**Rudolfo Borges Oliveira:** M.  
**Gustavo Akira Uekita:** Então já fiz algumas partezinhas, criei alguns monitores para único, para tava refatorando as coisas do será também.  
   
 

### 00:01:28

   
**Gustavo Akira Uekita:** Jer Ка.  
**Thiago Lobo Da Silva:** Bom dia,  
**Erika Miwa Takahama:** Dia pessoal,  
**Rudolfo Borges Oliveira:** Bom dia novamente,  
**Erika Miwa Takahama:** para vocês também foi estranho quando vocês entraram na call.  
**Rudolfo Borges Oliveira:** Eric.  
**Erika Miwa Takahama:** É que pareceu um modal no meio.  
**Thiago Lobo Da Silva:** Join  
**Rudolfo Borges Oliveira:** Para mim não apareceu não.  
**Thiago Lobo Da Silva:** Não.  
**Erika Miwa Takahama:** É porque  
**Gustavo Akira Uekita:** Só apareceu uma vez.  
**Erika Miwa Takahama:** acho que tá com Gemai ligado, alguma coisa assim. Aí ele pede permissão se eu quero entrar.  
**Gustavo Akira Uekita:** Sim. Que faz transcrição da Dailer, né?  
**Thiago Lobo Da Silva:** Ô, eu sempre esqueço. Ô, Rodolfo, você tá em Salvador ou Fortaleza?  
**Rudolfo Borges Oliveira:** Salvador,  
**Thiago Lobo Da Silva:** Calor por  
**Rudolfo Borges Oliveira:** cara, tava chovendo bastante até ontem. Hoje amanheceu um dia,  
**Thiago Lobo Da Silva:** aí.  
**Rudolfo Borges Oliveira:** tem uma nuvem no céu. Que é loucura. Assim, daqui a pouco chove novamente. Tá, acho que foram três dias de chuva, largaram algumas cidades aqui do interior da Bahia. Acho que bem semelhante aconteceu com Minas, infelizmente.  
   
 

### 00:02:27

   
**Thiago Lobo Da Silva:** Caraca.  
**Henrique Luiz Sousa:** E aí, gente? Bom  
**Rudolfo Borges Oliveira:** Bom dia.  
**Thiago Lobo Da Silva:** Bom  
**Rudolfo Borges Oliveira:** E aí,  
**Henrique Luiz Sousa:** dia.  
**Rudolfo Borges Oliveira:** Henrique?  
**Gustavo Akira Uekita:** Угуm.  
**Thiago Lobo Da Silva:** dia.  
**Henrique Luiz Sousa:** Salvador da saudade de Porto Seguro. Cara,  
**Rudolfo Borges Oliveira:** É,  
**Thiago Lobo Da Silva:** Quero muito  
**Henrique Luiz Sousa:** falou,  
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** falou da Bahia, Salvador, não. Falou da Bahia,  
**Thiago Lobo Da Silva:** ir.  
**Henrique Luiz Sousa:** eu lembro de Porto Seguro.  
**Rudolfo Borges Oliveira:** Eu também prefiro, cara, tipo, prefiro mais as praias assim, Porto Seguro,  
**Henrique Luiz Sousa:** Hum.  
**Rudolfo Borges Oliveira:** eh, mor de São Paulo. Eu não gosto muito das praias aqui da região M  
**Henrique Luiz Sousa:** Pô,  
**Rudolfo Borges Oliveira:** Salvador.  
**Henrique Luiz Sousa:** mas a praia de Guarajuba eu curti muito, cara.  
**Rudolfo Borges Oliveira:** É que já fica um pouco mais distante, né? Vai subindo,  
**Henrique Luiz Sousa:** Fica mais distante,  
**Rudolfo Borges Oliveira:** é,  
**Henrique Luiz Sousa:** né?  
**Rudolfo Borges Oliveira:** fica, vai subindo um pouquinho aí a partir dali já começa a ficar,  
   
 

### 00:03:10

   
**Henrique Luiz Sousa:** Eh,  
**Rudolfo Borges Oliveira:** já começa a melhorar um pouquinho também. Aí praia do forte, né? Não sei se chegou a ver na pria do forte,  
**Henrique Luiz Sousa:** eu fui, cara,  
**Rudolfo Borges Oliveira:** né?  
**Henrique Luiz Sousa:** fui sim.  
**Rudolfo Borges Oliveira:** Mas as praias aqui da da cidade mesmo assim na litoral, a orla aqui eu já não curto tanto.  
**Henrique Luiz Sousa:** É, a em aí em Salvador eu curti muito o pôr do sol lá na na eu não sei que eu eu não conheço muito,  
**Rudolfo Borges Oliveira:** Fala da barra.  
**Henrique Luiz Sousa:** né,  
**Rudolfo Borges Oliveira:** Não.  
**Henrique Luiz Sousa:** mas é no Farol da Barra.  
**Rudolfo Borges Oliveira:** Fala da barra.  
**Henrique Luiz Sousa:** Putz, é é lindo,  
**Rudolfo Borges Oliveira:** É bem É verdade.  
**Henrique Luiz Sousa:** hein? Muito bom. Mas Salvador me assustou.  
**Rudolfo Borges Oliveira:** Esse é bem famoso.  
**Henrique Luiz Sousa:** O o Pelourinho me assustou, cara.  
**Rudolfo Borges Oliveira:** É, então acho que todo mundo fala,  
**Luiz Morais:** Eu também não lá  
**Rudolfo Borges Oliveira:** né? Minha esposa não conhece o Pelourinho, cara. Minha esposa não conhece o Pelourinho. Ela de Curitiba,  
   
 

### 00:03:49

   
**Luiz Morais:** não.  
**Rudolfo Borges Oliveira:** ela não conhece e eu não levei ela lá porque eu não acho que tenha nada assim,  
**Henrique Luiz Sousa:** Uhum.  
**Rudolfo Borges Oliveira:** sabe? Realmente assusta. Acho que tem nada assim tão tá vendo?  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Pouca gente gosta.  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** Eu também não gosto de não.  
**Rudolfo Borges Oliveira:** Ninguém gosta.  
**Henrique Luiz Sousa:** quando eu quando eu cheguei de carro, eu a gente foi direto, né, pro pro Pelourinho e aí você começa a entrar em umas ruas estreitas e foi um choque assim, cara, o lugar.  
**Rudolfo Borges Oliveira:** Sì.  
**Henrique Luiz Sousa:** Cheguei na na em uma delas tinha uma galera sentada na rua assim com uma mesa na beirada da rua jogando baralho lá. Nem ligaram pro pro carro que que ia passar. Eu passei espremido assim do lado deles. Aí tinha tinha algumas pessoas lá, não sei se eram andarilhos, usuários de droga assim bem sinistros assim na rua.  
**Rudolfo Borges Oliveira:** Sim, tem bastante, tem  
**Henrique Luiz Sousa:** E aí a gente começou a andar ali pro carro e começ começou a ser abordado por fulaninha.  
**Rudolfo Borges Oliveira:** bastante.  
**Henrique Luiz Sousa:** Aqui vem parar aqui, para aqui você ver.  
   
 

### 00:04:50

   
**Henrique Luiz Sousa:** Aí eu acabei não curtindo falhã não vou nem descer aqui na no pelo cara.  
**Rudolfo Borges Oliveira:** Legal.  
**Henrique Luiz Sousa:** A gente deu uma olhada de de carro assim por uma das ruas que tava passando e seguimos viagem.  
**Rudolfo Borges Oliveira:** Acho que foi a melhor coisa que você  
**Luiz Morais:** É porque ali,  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** é porque ali gastou muito dinheiro público,  
**Rudolfo Borges Oliveira:** fez.  
**Luiz Morais:** questão histórica. de cultura, etc. É muito dinheiro que gasta ali. Então eles acabam promovendo muito na TV.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** As pessoas de Forum pensam que ali é o melhor lugar da Salvador da Bahia, né? Mas quando chega lá, na verdade,  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** é um monte de ruas com casas abandonadas e aí obviamente pessoas situações de ruas aproveitam para ficar ali. Então não é muito legal.  
**Henrique Luiz Sousa:** Eh,  
**Thiago Lobo Da Silva:** Yeah.  
**Luiz Morais:** Ah, eu mesmo prefiro o litoral, tem praias maravilhosas aqui, né? Uma coisa.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** Eh, depois vocês deram uma olhada, ó. Catuçaba, um dos hotéis resortes, na verdade, mais conhecidem gente do e até de outros países, para dar uma olhada.  
   
 

### 00:05:45

   
**Luiz Morais:** Então,  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** tem uns resortes aqui que são uma coisa tipo assim de outro mundo que parece você tá nas nas Maldivas.  
**Henrique Luiz Sousa:** Legal.  
**Thiago Lobo Da Silva:** Eh,  
**Luiz Morais:** Eu acho que o melhor daqui é mais esses resortos  
**Henrique Luiz Sousa:** Eh,  
**Thiago Lobo Da Silva:** eccaré é no é no sul da Bahia,  
**Luiz Morais:** cultural.  
**Thiago Lobo Da Silva:** né? Pro pro pro sul de Salvador,  
**Luiz Morais:** Itacaré também.  
**Thiago Lobo Da Silva:** né?  
**Luiz Morais:** Atacaré acho que é, acho que é litoral norte, né, Rodolfo?  
**Rudolfo Borges Oliveira:** Itacaré é su, é su,  
**Luiz Morais:** É sul, né? Sul.  
**Rudolfo Borges Oliveira:** é perto de Lus. Então é assim aí,  
**Luiz Morais:** Ah, El também é muito bonito.  
**Thiago Lobo Da Silva:** umas Mas aí,  
**Rudolfo Borges Oliveira:** Itacaré é muito bonito. Aí eu recomendo qualquer  
**Thiago Lobo Da Silva:** tipo,  
**Rudolfo Borges Oliveira:** um.  
**Thiago Lobo Da Silva:** se para quem vai de fora, viaja para Salvador e depois vai paracar de  
**Rudolfo Borges Oliveira:** E só você vai para Ilus, né, que tem o aeroporto e é mais próximo até do que Salvador.  
**Thiago Lobo Da Silva:** cá.  
**Rudolfo Borges Oliveira:** Mas Itacaré realmente é caré diferenciado.  
   
 

### 00:06:29

   
**Rudolfo Borges Oliveira:** Conheci minha esposa lá, né? Tem e tem já gostava, agora tenho esse carinho especial.  
**Thiago Lobo Da Silva:** Legal.  
**Henrique Luiz Sousa:** Itacaré.  
**Rudolfo Borges Oliveira:** Aí,  
**Henrique Luiz Sousa:** Ah, legal.  
**Rudolfo Borges Oliveira:** tacaré.  
**Henrique Luiz Sousa:** Pô, tacaré eu não fui, cara. Olha só, perdi,  
**Rudolfo Borges Oliveira:** A tacaria. Tacar tem de tudo,  
**Henrique Luiz Sousa:** hein.  
**Rudolfo Borges Oliveira:** cara. Tem trilha, tem praia, tem surf, tem cachoeira, você encontra tudo lá. Muito,  
**Henrique Luiz Sousa:** Ah,  
**Rudolfo Borges Oliveira:** muito legal. Eu tenho um colega de São Paulo lá do Food que foi para passar umas férias e ficou lá.  
**Henrique Luiz Sousa:** legal.  
**Rudolfo Borges Oliveira:** Acho que até o último que eu falei com ela tava morando lá ainda. Cara, eu não julgo,  
**Henrique Luiz Sousa:** Ó, que  
**Thiago Lobo Da Silva:** Ah.  
**Rudolfo Borges Oliveira:** não julgo não. Sinceramente,  
**Henrique Luiz Sousa:** legal,  
**Rudolfo Borges Oliveira:** se eu pudesse faria o mesmo. Se tivesse filho, eu faria o mesmo.  
**Henrique Luiz Sousa:** que legal. Tava falando o para ele, pro Rodolfo, Luiz, pro pro pessoal, né, que eu gostei bastante de Guarajuba quando eu fui por aí.  
   
 

### 00:07:19

   
**Luiz Morais:** Agora a Juba é muito legal. Agora para ser sincero, eu não fui, meu irmão foi muita gente que foi. É porque tantos lugares aqui, eu já fui bastante, né, para alguns lugares, mas é muitos lugares eh legais aqui. E a Bahia também é maior do que a França, né? Então é muitos lugares aqui.  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** Baraju foi um que eu nunca fui, mas o pessoal fala tão bem. Ah,  
**Thiago Lobo Da Silva:** M.  
**Henrique Luiz Sousa:** Eh.  
**Luiz Morais:** agora fui mais próximo em Baçaí, até aqui próximo,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** aqui mais próximo litoral norte tem bastante lugares também.  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** Ô,  
**Luiz Morais:** Caia do forte.  
**Henrique Luiz Sousa:** ô, hum.  
**Luiz Morais:** Vocês vão gostar muito do forte.  
**Henrique Luiz Sousa:** Paraia do Ford. Eu eu tenho um colega que falou que ele ele sempre passa férias com a família dele lá em Guarajuba. E ele tava falando que ela ganhou um prêmio internacional de de acho que de  
**Luiz Morais:** Uma  
**Henrique Luiz Sousa:** praia mais bonita, alguma coisa assim, né? E aí por causa disso, ele ele dessa referência que ele deu, eu falei: "Ah, então vou passar lá em Guarajuba, né?  
   
 

### 00:08:18

   
**Rudolfo Borges Oliveira:** vai conhecer.  
**Henrique Luiz Sousa:** Eu fiquei na na fiquei uma semana lá, né? Na época que eu tava fazendo a viagem lá.  
**Luiz Morais:** semana legal,  
**Rudolfo Borges Oliveira:** Да.  
**Luiz Morais:** hein?  
**Henrique Luiz Sousa:** É boa. Mas vamos lá. Bora para,  
**Gustavo Akira Uekita:** Bora começar dentro para bora lá,  
**Henrique Luiz Sousa:** galera.  
**Gustavo Akira Uekita:** pessoal. Compartilhando, começando da direita pra esquerda. Tiago. Ah.  
**Thiago Lobo Da Silva:** Boa. Essa daí eu consegui reproduzir lá o o tinha na verdade um um hid do header e do footer, né? E mas aí quando ele gera o provider da Único,  
**Gustavo Akira Uekita:** Угу.  
**Thiago Lobo Da Silva:** precisa pegar umas tags específicas que nem no aula do serasa lá. Aí, eh, eu coloquei essas tags lá, coloquei basicamente o mesmo, o mesmo CSS que tinha no Ceraza e deu bom. Eu testei em staging, tá em draft PR. Eu vou p almoço, eu abro ele aqui, vocês revisam lá e eu posto um print lá também, um videozinho do de rodã, mas deu bom.  
   
 

### 00:09:23

   
**Thiago Lobo Da Silva:** Eu só ia dizer que desce um pouquinho aí, Kira. Não tem, acho que nem lá no na imagem mesmo, tanto no Serasa quanto no Único não tem essa. Eu não, pelo menos não consegui notar esse do reclame aqui, né? Esse ambiente seguro ali, esse layer de baixo. Não sei se é necessário ter.  
**Gustavo Akira Uekita:** He.  
**Erika Miwa Takahama:** Tranquilo,  
**Thiago Lobo Da Silva:** Beleza,  
**Erika Miwa Takahama:** pode deixar o o footer que tem hoje em dia mesmo.  
**Thiago Lobo Da Silva:** fechou. Beleza, aí eu passo para CV desse cara aí.  
**Rudolfo Borges Oliveira:** Éric, mas a gente não ficaria fora ali do do padrão do novo repositório que a gente tava pensando, que acho que esses componentes vão para lá também, né, em algum  
**Erika Miwa Takahama:** É, é que eu não sei se tem como colocar fer nesse nesse fluxo,  
**Rudolfo Borges Oliveira:** momento.  
**Erika Miwa Takahama:** tá? Posso estar enganada, mas o serasa não tem.  
**Rudolfo Borges Oliveira:** Ah,  
**Thiago Lobo Da Silva:** É o SAS não  
**Luiz Morais:** Serasa não tem porque ele oculta isso no nosso app tem.  
**Rudolfo Borges Oliveira:** tá.  
**Gustavo Akira Uekita:** Eh,  
   
 

### 00:10:15

   
**Luiz Morais:** Aí o Serasa tava dando um conflito com a questão de sucesso customizado e aí eles pediram a ter uma flag que quando entra no CAS ele ele destrói o fer,  
**Rudolfo Borges Oliveira:** Ah, tá,  
**Luiz Morais:** ele não exibe na verdade o caso.  
**Rudolfo Borges Oliveira:** entendi. E sobrescreve o nosso filter.  
**Gustavo Akira Uekita:** Sim. Aí esse fut aqui, tá pessoal? Esse daqui era o de benefício. Daqui era do exemplo do Figma de benefício, se eu não me engano. Aí quando você vai pra experiência lá de benefícios, tem esse footerzinho aqui com o recame aqui.  
**Luiz Morais:** Mas essa janelinha aí é já é no fronte de benefícios, né?  
**Gustavo Akira Uekita:** Isso, isso,  
**Luiz Morais:** Não é no nosso min nosso min até esse esse copyright aí 2024  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** Aí isso é de baixo é do benefício.  
**Gustavo Akira Uekita:** Aí de baixo.  
**Erika Miwa Takahama:** Não.  
**Gustavo Akira Uekita:** Isso. a página deles engloba nosa eh,  
**Erika Miwa Takahama:** Mas então quando vai para aparece o footer.  
**Rudolfo Borges Oliveira:** ão vai cá.  
**Gustavo Akira Uekita:** o footer deles, né?  
   
 

### 00:11:16

   
**Luiz Morais:** É o nosso min carrega dentro do do da aplicação deles,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** do front deles. E aí esse eles colocam esse fo além do nosso MF, esse esse último de baixo.  
**Rudolfo Borges Oliveira:** Ah, então vai dar certo lá no repositório.  
**Gustavo Akira Uekita:** exato.  
**Rudolfo Borges Oliveira:** A gente vai ter que encaixar dentro daquele basel que que eu tô construindo lá.  
**Gustavo Akira Uekita:** Hum. foi foi desenhado assim para que as pessoas pudessem utilizar a gente dentro das experiências. Então você coloca ela, você importa o Min como componente,  
**Rudolfo Borges Oliveira:** Ла.  
**Gustavo Akira Uekita:** ele só ele só entra. Boa. Mais algum ponto, Thaago?  
**Thiago Lobo Da Silva:** Não,  
**Gustavo Akira Uekita:** Beleza, Luiz.  
**Luiz Morais:** Eu ontem nós fizemos a pontuação das testes eu fiz uma atualização pós conversa. A gente escutou mais uns contos, eu já atualizei tudo lá. Criei as testes que no gira também já estão lá as testes com os contos e tudo. Aí se o Henrique quiser já marcar um alguma coisa pra gente bater martelo e já já passar. Eh, depois disso,  
**Henrique Luiz Sousa:** É, eu levantei.  
   
 

### 00:12:30

   
**Henrique Luiz Sousa:** Eh, ficou alguma pendência ainda do das tesques,  
**Luiz Morais:** Toma,  
**Henrique Luiz Sousa:** porque assim, se vocês já refinaram e conseguiram pontuar todas, já pode puxar pro tudo, pode dar andamento no desenvolvimento. Não vou bloquear vocês não.  
**Luiz Morais:** a gente discutiu eh uma uns pontos ontem, Basicamente na config a gente discutiu, é bom até para você tá aqui ou é bom até a gente falar para você para ficar alinhado que tipo assim a gente não vai fazer o fallback de análise porque eh a análise vai ter que seguir o da captura e a gente só tirou, então ficou enxugou e tirou mais tarefas. E o outro ponto foi só a questão do nível de de abstração  
**Thiago Lobo Da Silva:** Ja.  
**Luiz Morais:** mesmo, a gente ficar um falar um pouco mais em conceito a invés de citar classes, etc. Já ajuste também já tá tudo ajustado, então já tá tudo igual o que a gente conversou ontem, mas se vocês quiserem deixa começar puxando, né?  
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** Maravilha.  
**Henrique Luiz Sousa:** eu vou precisar de uma informação depois, eh, da estimativa que a gente tem para concluir aí pode me passar depois pelo Slack, mas a gente precisa entender aí, eh, vamos considerar duas pessoas focadas nisso, né? Eh, e aí a gente tentar entender em quanto tempo deu,  
   
 

### 00:13:55

   
**Luiz Morais:** Uhum.  
**Henrique Luiz Sousa:** 29 pontos no total, tá?  
**Luiz Morais:** Isso.  
**Henrique Luiz Sousa:** Eu vejo aqui.  
**Luiz Morais:** Eh, depois disso eu peguei para revisar os spikes um pouco atrasado aqui, da CAP, do custom, a dial que Akira fez. Não revisei quando tava lá em review porque tava focado nos testes, acabar os testes de dar um prod e esse spike aí. Mas eu vou dar uma revisada agora. Agora o ID wall ainda faz sentido revisar agora ou deixa processo gastar tempo com ele? Focar direto no orquestrador, tá? Meio assim, né? Então acho que é melhor não gastar tempo com ele. Se por acaso voltar e vou dar uma revisada também, né? Pronto.  
**Henrique Luiz Sousa:** Eh, tá.  
**Luiz Morais:** Eh  
**Henrique Luiz Sousa:** Pera aí, pera aí, calma aí, calma aí.  
**Luiz Morais:** Ja.  
**Henrique Luiz Sousa:** Eh, a ID all gente tá recomendando não seguir com ela. É isso.  
**Gustavo Akira Uekita:** Eh, eu dei a matriz lá e foi a última coisa que eu fiz na teoria.  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Eu dei a matriz comparativa e eu tá lá na Excel os dois pontos,  
**Henrique Luiz Sousa:** Tá bom.  
   
 

### 00:15:13

   
**Gustavo Akira Uekita:** todos os pontos certinho, que as características que foram considerados,  
**Henrique Luiz Sousa:** Ah, não. Beleza.  
**Gustavo Akira Uekita:** etc.  
**Henrique Luiz Sousa:** Tá. Só fiquei na dúvida se tinha surgido mais alguma coisa. Fala aí,  
**Rudolfo Borges Oliveira:** Não, a gente tinha entendido também isso, né?  
**Henrique Luiz Sousa:** Rodolfo.  
**Rudolfo Borges Oliveira:** Que a gente tinha ali uma adaptação de fluxo, mas que não era nada, não seria o no go ainda,  
**Luiz Morais:** impeditivo, né?  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** Não se classificou ainda não,  
**Rudolfo Borges Oliveira:** É isso.  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** Tinha entendido.  
**Luiz Morais:** Beleza.  
**Henrique Luiz Sousa:** Não.  
**Rudolfo Borges Oliveira:** É isso também.  
**Luiz Morais:** Vou dar uma olhada nele também até pra gente poder trocar a ideia que não acompanhei muito.  
**Henrique Luiz Sousa:** Uhum. Tá. É, talvez possa olhar bem superficial,  
**Luiz Morais:** Ah.  
**Henrique Luiz Sousa:** viu? Viu, Luiz? Não, não vale gastar muito tempo não,  
**Luiz Morais:** Uhum. Uhum.  
**Henrique Luiz Sousa:** mas eh a gente vai repassar a nossa recomendação eh sem desclassificar  
**Luiz Morais:** Boa.  
   
 

### 00:15:52

   
**Henrique Luiz Sousa:** eles, mas vamos sinalizar que que geraria um impacto muito grande  
**Luiz Morais:** Uhum.  
**Henrique Luiz Sousa:** se eles forem os escolhidos.  
**Luiz Morais:** Boa. Bota só uma lida superficial mesmo, só para não ficar desinformado, porque eu acabei não acompanhando que tava focando nos outros lá para não me dividir outro.  
**Henrique Luiz Sousa:** Boa.  
**Luiz Morais:** Hoje também, na verdade, era para ontem, não conseguiu uma demonstração tinha marcado com Rodolfo Thaago, demonstração de ingestão e documentoscopia versus o código principal, comparar demonstrando, vendo que tá passando nos pontos principal do código. Aí não deu certo ontem, marcou para hoje. Só que o Rodolfo não vai poder agora eu acho interessante fazer logo com o Thiago aí depois a gente vê um momento contigo semana que vem, né, Rodolfo?  
**Rudolfo Borges Oliveira:** Acho justo,  
**Luiz Morais:** que o Thiago já tá já tá puxando as tescas aí.  
**Rudolfo Borges Oliveira:** justo,  
**Luiz Morais:** E aí seria importante para ele, né? Pronto.  
**Rudolfo Borges Oliveira:** justo.  
**Luiz Morais:** Eu vou fazer isso daí. Depois eu vou ver uma atividade já do do Spike de novo.  
**Rudolfo Borges Oliveira:** Qualquer coisa, grava, cara, que aí eu vejo  
**Luiz Morais:** Boa. Deixar gravado aí.  
   
 

### 00:16:59

   
**Luiz Morais:** Eh, aí depois vou ver a próxima atividade, né? Parso.  
**Gustavo Akira Uekita:** Boa. Eh, da minha parte eu tô foi revisando as métricas. Eu já criei o os dashboard de recursos do da Únic já, como o Luiz instruiu para fazer também. Eh, além dos dos outros dashboards, já tô criando monitores também para Único. Eu tô fazendo alguns testes em relação a composite monitors para ficar mais eh ficar melhor a parte de monitoria, porque basicamente hoje em dia a gente tá fazendo um thold baseado em números fixos, né, como o Seras hoje em dia. Hoje os monitor do de zerado é um é um número fixo. Ã, outro problema que a gente tinha era em relação a error rate, que quando o error o error rate ele se tiver uma requisição e um erro é literalmente 100% de erro.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Aí por isso que eu tô testando compotlight monitors para o quê? para juntar dois monitores, um de truput mínimo e um de error rate. Assim a gente consegue ter certeza que pelo menos tem um mínimo de requisições e um error rate alto, assim, fazendo o monitor ser útil mesmo, sem dar falsos positivos, etc.  
   
 

### 00:18:24

   
**Rudolfo Borges Oliveira:** Так.  
**Gustavo Akira Uekita:** Eh, e eu já tô fazendo esse monitor ser multialert, como a gente tinha combinado com o que seria o Cerasa no futuro, que é basicamente a gente ter um monitor que é responsável por vários alertas e vai ser um um monitor único que vai ser responsável por todos os ends da Único em relação a error rate, etc.  
**Luiz Morais:** Ja.  
**Gustavo Akira Uekita:** Aí a gente diminui o número de monitores ao mesmo tempo que a gente mantém uma um uma abrangência boa. Beleza? Em relação ao número de conversão, vou mandar um e-mail hoje porque não melhorou.  
**Luiz Morais:** Isso daí tá virando novela.  
**Gustavo Akira Uekita:** Isso aqui já é novela, gente. Eu vou adicionar os status lá e já e já mando para já vou manter blocked também, porque tecnicamente eu só dou uma olhada e mando o e-mail que é o que dá para fazer também, né? A gente atualiza, faz as coisas, mas não melhora e é difícil da minha parte. É isso. Eu tô conversando com o pessoal de motores e Decision sobre o driver de biometria também. E amanhã eu tenho uma reunião para fazer repasse de iOS pro pessoal de componentes.  
   
 

### 00:19:44

   
**Rudolfo Borges Oliveira:** Вот.  
**Henrique Luiz Sousa:** Aquira, eh, depois vale você puxar um minutinho com com o pessoal do time. Eu acho que ninguém tem muito contexto ainda desses drivers, né, de como que funciona. Dá um overview geral da do que a gente faz,  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** porque acaba que tudo que a gente entrega, a gente vai precisar puxar isso depois também.  
**Gustavo Akira Uekita:** Beleza. Eu puxo  
**Henrique Luiz Sousa:** Belê?  
**Gustavo Akira Uekita:** sim.  
**Rudolfo Borges Oliveira:** comentar até nessa nessa call também de amanhã com do do app, se quiserem colocar lá também, se não tiver agenda aí eu vejo depois quando eu gravo e tal, mas tiver a disponibilidade eu entro também para para entender um pouquinho. M.  
**Gustavo Akira Uekita:** Quem quiser participar também, eu posso adicionar, tá, pessoal? Eh, o time de compan pediu para fazer do iOS, mas eu acho que eles não ligam de adicionar mais  
**Luiz Morais:** vai ficar mais com eles,  
**Gustavo Akira Uekita:** gente.  
**Luiz Morais:** né? Aqui o móvel ou a gente vai continuar atuando um pouquinho aqui só  
**Gustavo Akira Uekita:** Atualizações, sim.  
**Luiz Morais:** atualizações ou a gente vai ficando aquela hora que é novo,  
   
 

### 00:20:43

   
**Henrique Luiz Sousa:** Eh,  
**Luiz Morais:** a gente vai fazer do móvel também?  
**Henrique Luiz Sousa:** então por enquanto a gente tá dividindo eh a assim coisas novas a gente faz, então um novo fornecedor, a gente tem a documentoscopia para fazer, depois tem integração com a CAF.  
**Luiz Morais:** Uhum.  
**Henrique Luiz Sousa:** Então nós aqui em Trust vamos focar no no em entregar coisas novas.  
**Luiz Morais:** Mas podemos se se essa coisa nova envolver móvel,  
**Henrique Luiz Sousa:** E aí o é se a gente for  
**Luiz Morais:** sempre que envolver a gente a gente vai atuar,  
**Henrique Luiz Sousa:** desenvolver o componente de documentoscopia em mobile,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** vai vir aqui para nós. Agora sustentar o que já existe,  
**Luiz Morais:** Uhum.  
**Henrique Luiz Sousa:** aí vai ser lá em component.  
**Luiz Morais:** É com eles, né?  
**Henrique Luiz Sousa:** É. M.  
**Luiz Morais:** Entendi. Por que eu tô perguntando? Porque eu tava, na verdade, nunca me envolvi muito, nunca desde que eu entrei nunca teve muita demanda no mob. E aí, nesse caso, coisas novas pra gente, vou dar uma olhada lá no repositório, mas aí como nunca nem na verdade nunca tive nem demanda no móvel, aí pode até fazer sentido eu dar uma acompanhada nessa cal aí aqui.  
   
 

### 00:21:42

   
**Luiz Morais:** Ne.  
**Gustavo Akira Uekita:** É bom para pegar contexto,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** né? Porque basicamente o mobile a gente tem várias diferenças em relação ao nosso fluxo web. Eh, é mais difícil atualizar o mobile do que atualizar web.  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** Já adiantando, é bem mais  
**Luiz Morais:** Isso eu falo,  
**Gustavo Akira Uekita:** difícil.  
**Luiz Morais:** eu nunca tô indo no mob nesse projeto Mobile, mas eu eu já tenho experiência MOB, já fiz uma pósgraduação MB. Valeu, Rick.  
**Gustavo Akira Uekita:** Mas se quiser depois também dá para fazer uma agenda de repasse também aqui interno de trust para  
**Rudolfo Borges Oliveira:** Pent.  
**Gustavo Akira Uekita:** que lá eu vou falar mais sobre o iOS em si, né? Tipo como atualizar a parte de games, etc.  
**Luiz Morais:** Uhum. Você quiser botar de de espião lá,  
**Gustavo Akira Uekita:** A vou colocar todo mundo como  
**Luiz Morais:** dou uma espiada depois.  
**Gustavo Akira Uekita:** opcional aí,  
**Luiz Morais:** О.  
**Gustavo Akira Uekita:** caso vocês queiram entrar, vocês entram se vocês conseguirem também. Mas as nossas realmente as nossas demandas de app é um pouquinho menor que nossos, bem menor na verdade do que as nossas demandas web, mas depois a gente vai ter bastante demanda app, principalmente com documentoscopia via app, tá?  
   
 

### 00:22:57

   
**Luiz Morais:** Hum. Não tem ainda não. Só tem biometria,  
**Gustavo Akira Uekita:** É, só tem biometria.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Documentos copiar ainda não tem nem via link, nem app.  
**Luiz Morais:** Aí, Érica, ó, tem que fazer as telas novas tudo aí,  
**Gustavo Akira Uekita:** Isso é verdade.  
**Luiz Morais:** ó.  
**Gustavo Akira Uekita:** Tem que fazer depois vai ter que fazer as telas de documentoscopia app. Fluxim.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Mas assim, dá para fazer um overview rápido também, que é bastante coisa ao mesmo tempo, mas é muita coisa de código mesmo. Mas é isso, pessoal. Mais algum post da?  
**Rudolfo Borges Oliveira:** Tinha um ponto para falar com o Henrique. Eu dou ele aqui depois, mas basicamente era para entender ali qual foi o combinado que ele fez com se de fato  
**Thiago Lobo Da Silva:** Что?  
**Rudolfo Borges Oliveira:** algum tipo de combinado ali sobre a migração desses componentes de geometria pro custom journey, né? Eh, eu tô criando os componentes, na verdade, tô fazendo a portabilidade componentes de benefícios para que agora são de user assets lá pro novo componente.  
**Gustavo Akira Uekita:** Угуm.  
**Rudolfo Borges Oliveira:** E dentro do map de abril tem ali também a entrega dos componentes de biometria, né?  
   
 

### 00:24:04

   
**Rudolfo Borges Oliveira:** Biometria acho que é uma biometria, acho. Lembro, mas eu vejo com ele depois. Eu acho que ele teve uma conversa com não sei se vai gra eu criei uma tes como já vi um puxando lá em assets, eu posso puxar o daqui também.  
**Gustavo Akira Uekita:** Boa.  
**Rudolfo Borges Oliveira:** Cinza ali.  
**Gustavo Akira Uekita:** Вот.  
**Luiz Morais:** Massa. Massa. Aí Rodolfo, o pessoal vai configurar, parametrizar lá e não precisa nem fazer integração direta. Tem um lugar aqui ficar parametrizar os componentes.  
**Rudolfo Borges Oliveira:** Oi.  
**Thiago Lobo Da Silva:** Ok.  
**Luiz Morais:** Acho que essa pergunta já é quase off top, né?  
**Rudolfo Borges Oliveira:** Então,  
**Luiz Morais:** Sì.  
**Rudolfo Borges Oliveira:** ah,  
**Gustavo Akira Uekita:** Ja.  
**Rudolfo Borges Oliveira:** é bem complexa a arquitetura, mas a gente vai ter um repositório, um que é o orquestrador, que é o custom journey web,  
**Thiago Lobo Da Silva:** Yeah.  
**Rudolfo Borges Oliveira:** e nós temos o custom journey widet, que são os componentes, né, são wids que a gente tá criando. E esse orcestrador ele vai representar a jornada e dentro da jornada você pode incluir ali qualquer tipo de comp. componente que estiver dentro desse outro componente widet, né?  
   
 

### 00:25:03

   
**Rudolfo Borges Oliveira:** Então a ideia é essa. E aí para orquestrar tudo, a gente vai subir um cara chamado temporal IO, que ele faz ali orquestração desses componentes, fluxos, etc., junto com a implementação também que a gente tá que o Mateus tá puxando ali na parte web. Então é é mais ou menos isso, assim, cara, para ser honesto, tá tudo muito obscuro ainda. Hoje é dia 5 de março, a gente tem que pegar dia 6 de abril. E honestamente eu não vi nada funcionando ainda, sabe?  
**Luiz Morais:** Provavelmente vai ter o próprio próximo a rentes, né?  
**Rudolfo Borges Oliveira:** É,  
**Luiz Morais:** explicar.  
**Rudolfo Borges Oliveira:** então eu tô puxando bastante coisa lá de fronte porque tem esses componentes que estão migrando, mas o mono tá bem tá bem cru ainda de exemplo. Só tem os nossos componentes na verdade que user e tá puxando por enquanto. Então quase nada. E o pessoal tá muito focado no backend ali do integrando com temporario, adaptando a a lap, né, o application para poder templar esse refluxo,  
**Gustavo Akira Uekita:** Mhm.  
**Rudolfo Borges Oliveira:** enfim, tem muita coisa, muita atividade. Mas aí de trust, pelo que eu entendi, a gente só tem a migração dos componentes, né, que hoje estão dentro do do Trust App, né, acho que é isso.  
   
 

### 00:26:17

   
**Rudolfo Borges Oliveira:** Trust app lá para esse componente de widget widget.  
**Gustavo Akira Uekita:** Eh  
**Rudolfo Borges Oliveira:** E na no Q2 nós temos alguma coisa que eu agora não lembro, que acho que aí em Q2 a gente tem algumas atividades de trust mesmo ali para ser desenvolvida já dentro desse fluxo, mas acho que em Q1 não tem nada não, é só migração desses componentes pro pro  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** novo  
**Gustavo Akira Uekita:** eles, esse aí mesmo padrão que a gente que era backofice  
**Rudolfo Borges Oliveira:** mais ou menos. Eu acho que na verdade Trust tá fora do padrão e vai ficar fora do padrão, porque o padrão que a gente tá seguindo lá,  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** o padrão é é o single spa, né, que é aquela biblioteca que a gente usa para fazer microfrontend.  
**Gustavo Akira Uekita:** Sim.  
**Rudolfo Borges Oliveira:** O padrão que que vocês seguiram foi um partial,  
**Gustavo Akira Uekita:** Ca  
**Rudolfo Borges Oliveira:** né, que você pode pegar o seu componente e inserir dentro de um outro componente, né, e o padrão que nós estamos seguindo lá é application, né,  
**Gustavo Akira Uekita:** application.  
**Rudolfo Borges Oliveira:** onde cada componente é uma é uma aplicação.  
**Gustavo Akira Uekita:** Sério?  
**Rudolfo Borges Oliveira:** É,  
**Gustavo Akira Uekita:** Caraca,  
**Rudolfo Borges Oliveira:** é.  
   
 

### 00:27:15

   
**Gustavo Akira Uekita:** é que a gente decidiu seguir partial por causa que a gente não queria ter rotas relacionadas a gente no no no aplicação PU, né? A gente não queria ter no contêiner s relacionadas a nós,  
**Rudolfo Borges Oliveira:** Sim,  
**Gustavo Akira Uekita:** tanto que o nosso é uma ro. Então a ideia é todo mundo ter uma rota específica lá dentro.  
**Thiago Lobo Da Silva:** Ah.  
**Rudolfo Borges Oliveira:** isso. Ardect não tem rotas.  
**Gustavo Akira Uekita:** Beleza?  
**Rudolfo Borges Oliveira:** Eu acho que tem uma discussão naquele canal. Não sei se vocês estão lá naquele canal de PR de de code review do do Cor Component. Se vocês não estiverem lá, eu vou adicionar vocês.  
**Luiz Morais:** Estamos,  
**Rudolfo Borges Oliveira:** Deveria ter estão,  
**Luiz Morais:** Estamos  
**Rudolfo Borges Oliveira:** né? Eu deveria ter feito isso,  
**Gustavo Akira Uekita:** Tam.  
**Rudolfo Borges Oliveira:** né? Quem não estiver ming que eu adiciono lá. Mas tem uma discussão do Mateus ali e a ideia é ficar, por exemplo, agora para auto equity, né? É barra autoe equity barra a rota do do componente. Então, por exemplo, barra autoecit barra biometria.  
**Gustavo Akira Uekita:** Barra biometria.  
   
 

### 00:28:07

   
**Rudolfo Borges Oliveira:** E aí tudo biometria barra autoecity barra authentication e todas as rotas  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** ali que partem de authentication, sabe? Então é a ideia é essa, né? ter um rotas realmente ali para cada etapa do do componente  
**Luiz Morais:** Aí vão integrar um só domínio,  
**Rudolfo Borges Oliveira:** widet.  
**Luiz Morais:** mas vão ter tipo basicamente pérfice raiz para cada cada componente,  
**Gustavo Akira Uekita:** Eh  
**Rudolfo Borges Oliveira:** Exato. Isso aí você vai ter,  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** por exemplo, home equity no futuro. Aí home equity barra authentication. Home equ cada um vai ter ali a jornada vai ser o o prefixo,  
**Luiz Morais:** V.  
**Rudolfo Borges Oliveira:** né? E o componente vai ser o  
**Gustavo Akira Uekita:** Ah,  
**Rudolfo Borges Oliveira:** sufixo.  
**Gustavo Akira Uekita:** então a gente vai ter navegação física,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** então faz sentido.  
**Rudolfo Borges Oliveira:** É, eu acho que a biometria não.  
**Gustavo Akira Uekita:** É,  
**Rudolfo Borges Oliveira:** Biometria vai seguir da forma que tá que a gente não vai alterar, mas os demais componentes nascem como application.  
**Luiz Morais:** Pode melhorar questão de cash,  
**Gustavo Akira Uekita:** beleza.  
   
 

### 00:28:58

   
**Luiz Morais:** essas coisas que fica num só performance.  
**Gustavo Akira Uekita:** É, a performance, a questões dos nossos SDK também fica melhor.  
**Luiz Morais:** Eh, pode pré-carrega, por exemplo, desculpa, entrou no só um exemplo, obviamente entrou num numa das beep, já pode prcarregar de lá algumas coisas da gente aqui e aí já acelera para quando  
**Thiago Lobo Da Silva:** Ah.  
**Rudolfo Borges Oliveira:** Ah, sim, sim,  
**Luiz Morais:** entrar aqui já tá carregado. quanto o usuário que tá fazendo leitura de tela,  
**Rudolfo Borges Oliveira:** sim.  
**Luiz Morais:** entendendo alguma coisa, tá fazendo algum processamento por trás para melhorar a experiência dele,  
**Rudolfo Borges Oliveira:** Aproveita,  
**Luiz Morais:** realmente aproveita bastante.  
**Rudolfo Borges Oliveira:** né? Dá sim. É,  
**Luiz Morais:** Passo.  
**Rudolfo Borges Oliveira:** eu acho que tem muita coisa para evoluir. Eh, nesse primeiro momento ali é só perfil ouro, né, de auto equity. Então, é só quem não precisa de de vistoria, de muitas validações, etc. Então tem são os componentes básicos para poder chegar ao final de uma esteira, mas tem muita coisa para fazer,  
**Luiz Morais:** Pelo que eu entendi,  
**Rudolfo Borges Oliveira:** então acho que até lá vai evoluir bastante.  
**Luiz Morais:** o back vai ficar, desculpa,  
   
 

### 00:30:03

   
**Rudolfo Borges Oliveira:** Pode  
**Luiz Morais:** pelo que eu entendi, o back vai ficar meio plug and play assim cada componente de um jeito que pode até colocar,  
**Rudolfo Borges Oliveira:** falar.  
**Luiz Morais:** por exemplo, no N8N lá. Não, ele ficar fazendo fluxo e conectando alguns componentes separados, né?  
**Thiago Lobo Da Silva:** S  
**Luiz Morais:** O caso fica bem separadinho cada coisa.  
**Rudolfo Borges Oliveira:** Não, não. O o orquestrador no caso,  
**Luiz Morais:** Não.  
**Rudolfo Borges Oliveira:** é o é o temporario,  
**Gustavo Akira Uekita:** No.  
**Rudolfo Borges Oliveira:** né? Temporio que que orquestra os steps do fluxo e os backends são os backends que a gente já tem.  
**Luiz Morais:** Hum.  
**Rudolfo Borges Oliveira:** A gente não não tem. A gente tá estão adaptando application lá.  
**Gustavo Akira Uekita:** Lap,  
**Rudolfo Borges Oliveira:** Eh,  
**Luiz Morais:** M.  
**Rudolfo Borges Oliveira:** vai ter adaptação em pur, vai ter adaptação em assets,  
**Gustavo Akira Uekita:** นะ  
**Rudolfo Borges Oliveira:** mas os os backend são os mesmos, a gente não tá mudando nada.  
**Luiz Morais:** Então não vai ser tipo como hoje, é tipo uma uma coreografia. Cada serviço conversa um pouco diretamente com outro, né? Vai ter agora um cara, um orquestador que ele vai ficar no meio entre todos e fazer uma saga mesmo,  
   
 

### 00:30:58

   
**Rudolfo Borges Oliveira:** Um saga. Agora é um saga.  
**Luiz Morais:** né? Basicamente vai ser uma saga coreografada,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Gustavo Akira Uekita:** Sacro.  
**Luiz Morais:** vai vir uma saga orquestrada agora.  
**Rudolfo Borges Oliveira:** Exatamente.  
**Gustavo Akira Uekita:** É  
**Rudolfo Borges Oliveira:** Aí a gente usa o tempio para poder tudo isso aí. Acho que é muito isso aí.  
**Luiz Morais:** Pera  
**Rudolfo Borges Oliveira:** Tá funcionando? Não,  
**Gustavo Akira Uekita:** a Sim,  
**Rudolfo Borges Oliveira:** ainda não. Ah, vai funcionar.  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** a Lap vai ficar responsável ainda por fazer a parte dos salvar os steps, né?  
**Rudolfo Borges Oliveira:** Oi.  
**Gustavo Akira Uekita:** A LAP vai ficar ainda responsável por salvar os  
**Rudolfo Borges Oliveira:** Isso.  
**Gustavo Akira Uekita:** steps.  
**Rudolfo Borges Oliveira:** A LAP salv a lap que conversa com o orquestrador ali, né?  
**Gustavo Akira Uekita:** Hum.  
**Rudolfo Borges Oliveira:** Lá starts, etc.  
**Gustavo Akira Uekita:** É, faz sentido isso.  
**Luiz Morais:** Low application.  
**Gustavo Akira Uekita:** É um  
**Rudolfo Borges Oliveira:** Isso aí tá rolando algumas alterações lá.  
**Luiz Morais:** Ele é o o é o o ele é o o guarda-chuva maior hoje.  
   
 

### 00:31:36

   
**Gustavo Akira Uekita:** aplication.  
**Rudolfo Borges Oliveira:** Oi. Ele deveria ser, né? foi criado com essa ideia, mas não funciona assim, né? Eh, vai passar a ser agora.  
**Gustavo Akira Uekita:** Mum. Vai.  
**Rudolfo Borges Oliveira:** A LAP deveria ter todos os dados ali de um de uma jornada de um cliente, né?  
**Gustavo Akira Uekita:** Não, eu só ia falar que é bem parecido com a jornada de benefícios, por exemplo. A jornada de benefícios, todos os steps são baseados na lua. Você vai lá, passou de, por exemplo, biometria, biometria passou, beleza? Salva lá na loa, salva o step, vai pro próximo step a partir da lonha e assim por diante. Loa é que nem um orquestrador de steps lá ficam salvos os steps, o que que aconteceu, etc. Ela é uma fonte de verdade, né?  
**Rudolfo Borges Oliveira:** É isso aí mesmo. Acho que a arquitetura foi bem que pensada realmente com base na experiência de benefícios. Acho que tem algumas alterações, algumas melhorias, mas foi pensado ali a experiência de benefício trouxe  
**Luiz Morais:** Deve ficar bem mais claro agora.  
**Rudolfo Borges Oliveira:** mesmo.  
**Luiz Morais:** para documentar todos os fluxos porque vão ficar no seu lugar, né?  
   
 

### 00:32:44

   
**Rudolfo Borges Oliveira:** Sim,  
**Luiz Morais:** A fonte de verdade dos fluxos aí as esteiras aí  
**Rudolfo Borges Oliveira:** sim.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** essa esse quad o tribo aí documentar para todo mundo entender. Eu acho que realmente é uma proposta, é porque a gente de nosso ponto não consegue ver todas as perspectivas, né? Mas como como quando a gente vai conhecendo cada vez mais essa ideia parece algo assim muito maduro,  
**Rudolfo Borges Oliveira:** Sim.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** É maduro. Eu não,  
**Luiz Morais:** Nossa,  
**Rudolfo Borges Oliveira:** não diria maduro, mas promissor,  
**Gustavo Akira Uekita:** Eh,  
**Rudolfo Borges Oliveira:** pelo menos.  
**Luiz Morais:** promissor,  
**Rudolfo Borges Oliveira:** Promissor.  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** Exato. Acho que maduro vai amadurecer em algum momento.  
**Gustavo Akira Uekita:** maduro,  
**Luiz Morais:** Promissor.  
**Rudolfo Borges Oliveira:** Eu acho que a gente vai  
**Luiz Morais:** Não,  
**Gustavo Akira Uekita:** maduro daqui pra frente.  
**Luiz Morais:** eu falo a ideia,  
**Rudolfo Borges Oliveira:** tomar  
**Luiz Morais:** a ideia de a expectativa é de construir algo bem maduro,  
**Gustavo Akira Uekita:** Bem legal aquela hora.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Ah,  
**Luiz Morais:** Mas hoje,  
   
 

### 00:33:24

   
**Rudolfo Borges Oliveira:** Sim,  
**Luiz Morais:** obviamente,  
**Gustavo Akira Uekita:** sim.  
**Rudolfo Borges Oliveira:** sim.  
**Luiz Morais:** ainda é uma um embrião.  
**Rudolfo Borges Oliveira:** Tá.  
**Gustavo Akira Uekita:** É, tá assim. Mas eh, por exemplo, quando explicar sobre drivers, por exemplo, vocês vão ver que muitos fluxos tem muitas coisas separadas, né? Tem driver separado, por exemplo, tem driver de benefício, tem driver de auto equity também, né? Por que faz driver diferente? Mas assim, tem drivers separados, tem coisas separadas. Então, eu acho que a ideia é unificar tudo, né? ou pelo menos simplificar, porque também depender tanto da transunion para fazer algumas coisas para mim é um problema, principalmente em relação à regra de negócio. Se a transir, por exemplo, a gente tá  
**Rudolfo Borges Oliveira:** É, né? Dependente,  
**Gustavo Akira Uekita:** ferrado,  
**Luiz Morais:** Se se conseguir melhorar,  
**Rudolfo Borges Oliveira:** né?  
**Luiz Morais:** é, se conseguir melhorar a visão de como acreditas funciona em alto nível, assim, já ajuda bastante. bastante que hoje a gente chega meses,  
**Gustavo Akira Uekita:** não. Sim.  
   
 

### 00:34:15

   
**Luiz Morais:** fica com meses aqui, a gente não sabe muito que acontece muito todo de fluxo do ponto a ponta,  
**Gustavo Akira Uekita:** Pessoal de BU sabe mais.  
**Luiz Morais:** né?  
**Rudolfo Borges Oliveira:** Isso aí.  
**Gustavo Akira Uekita:** Pessoal de BU sabe mais,  
**Rudolfo Borges Oliveira:** Exatamente.  
**Gustavo Akira Uekita:** mas a gente que é responsável por uma parte da plataforma, a gente realmente fica com uma visão bem eh o nosso  
**Luiz Morais:** E é importante saber pra gente saber o impacto que a gente causa  
**Gustavo Akira Uekita:** mundinho.  
**Luiz Morais:** em mudanças, né?  
**Gustavo Akira Uekita:** Ah, sim. Principalmente as nossas comunicações externas, né? Por exemplo, o PSP depende da gente, tem outros, tem outras partes que dependem de Trush, por exemplo, que a gente, se a gente muda muito, capaz de a gente quebrar o fluxo inteiro, porque BSP não vai saber mais ler um dado, não. Vai poder mandar para data prév, pum, aí a gente não origina mais. Então, em benefício, tá? Então isso é importante a gente ter noções dos nossos impactos aqui dentro.  
**Rudolfo Borges Oliveira:** Sim, mas é isso. Eu eu posso depois marcar com vocês um deixa só o Kid voltar de férias porque tá bem puxado lá tá eu e  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Nossa.  
**Rudolfo Borges Oliveira:** o e o David, mas quando o Kid volotar de férias vou dar uma aliviada.  
   
 

### A transcrição foi encerrada após 00:35:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
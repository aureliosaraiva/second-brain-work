# **ð Observações**  

 ago. 17, 2026

## **\<AF-SD\> Brainstorming & Roadmap**

convidado [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Aleff Alves Porto](mailto:aleff.porto@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com)

Anexos [\<AF-SD\> Brainstorming & Roadmap](https://calendar.google.com/calendar/event?eid=YzloNjZkcGk2c3FtNGI5bmM1Z2owYjlrNzFpNmFiOXA2MHBtYWI5ZzZoaTNpb3I2Y2dzNjZwMzY3MF8yMDI2MDgxN1QxMzMwMDBaIGRhbmllbC5nb25jYWx2ZXNAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?usp=drive_web&tab=t.6y0grrngpt82) 

  
  

### **Resumo**

Reunião focada na automação via Inteligência Artificial para aumentar produtividade e reduzir carga cognitiva de revisão.  
  
**Otimização e Inteligência Artificial**  
A equipe definiu a meta de elevar a produtividade via adoção intensiva de Inteligência Artificial para revisão de código e automação de fluxos. Decidiu-se priorizar o desenvolvimento de loops autônomos para reduzir intervenções manuais.  
  
**Qualidade e Processos**  
Debateu-se a necessidade de métricas refinadas para rework rate e a implementação de padrões documentais rígidos para facilitar a operação das IAs. O objetivo estratégico é migrar para ambientes de preview efêmeros com suporte a rollback automático.  
  
**Roadmap e Estratégia**  
Definiu-se que o projeto X atuará como uma solução interna equivalente ao Code Rabbit, focando em execução autônoma de tarefas. Será realizado um mapeamento de funcionalidades para evitar sobreposição entre as ferramentas internas.

  
  

### **Próximas etapas**

  - \[O grupo\] Consultar InfoSec: Validar a implementação de um proxy para centralizar as chamadas do Cloud Code com a equipe de segurança da empresa.
  - \[O grupo\] Criar cards de atividades: Formalizar as iniciativas mapeadas no brainstorming nos épicos de desenvolvimento após a reunião.
  - \[O grupo\] Ajustar métrica de retrabalho: Corrigir o cálculo do Request Analyzer para filtrar exclusivamente PRs de correção de bugs.
  - \[O grupo\] Analisar performance por tamanho: Avaliar o tempo de entrega de pull requests utilizando a classificação de tamanho por label em vez de contagem de linhas.
  - \[O grupo\] Padronizar Tarefas: Criar tarefas atômicas e testáveis para cada PR. Utilizar a stack de cada tarefa como um PR empilhado.
  - \[Manoel Jose De Freitas Neto\] Criar Skills Discovery: Desenvolver skills de mapeamento de problemas para Product Managers e outros membros do squad que não sejam desenvolvedores. Agilizar o uso do Harness para personas de negócio.
  - \[Manoel Jose De Freitas Neto\] Padronizar Documentação: Implementar um padrão de documentação técnica, como o AR 42, para evitar desatualização. Incluir a atualização da documentação no critério de conclusão do desenvolvimento.
  - \[Aurelio Saraiva\] Implementar Rollback Automático: Desenvolver um mecanismo para reverter alterações automaticamente em ambiente produtivo quando o Datadog identificar taxas de erro acima do baseline após o deploy. Notificar o desenvolvedor sobre a reversão realizada.
  - \[Manoel Jose De Freitas Neto\] Criar PR Babysitter: Implementar uma skill de agente responsável pela triagem, correção de erros e abertura de PRs. Monitorar o comportamento dessa skill antes de expandir para todo o time.
  - \[Daniel Gonçalves\] Priorizar Infraestrutura: Expor as necessidades de infraestrutura nos planejamentos futuros. Garantir que as melhorias sejam priorizadas no roteiro do time.
  - \[Manoel Jose De Freitas Neto\] Criar Tarefas: Desenvolver tarefas autocontidas a partir do plano definido. Organizar os itens em entregáveis práticos.
  - \[Evandro Chimatti de Camargo\] Documentar Roadmap: Escrever os cartões das funcionalidades do projeto K no Jira. Registrar os entregáveis previstos para garantir previsibilidade.
  - \[Evandro Chimatti de Camargo\] Registrar Ideias: Subir as ideias discutidas como testes no sistema. Facilitar a troca de feedback sobre os pontos levantados.
  - \[O grupo\] Alinhar Roadmaps: Agendar reunião com Aurelio para discutir o roadmap dos agentes. Verificar a integração entre as soluções existentes.

  
  

### **Detalhes**

  - **Proposta de Proxy para Cloud Code**: Evandro Chimatti de Camargo apresentou um protótipo de proxy desenvolvido no fim de semana para interceptar chamadas da Cloud Code, permitindo a estimativa de custos por sessão e por funcionalidade, além de otimizar o uso de cache ([00:05:30](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.2o2yodqq5z5o)). O grupo discutiu a viabilidade de escalar essa ferramenta dentro da Acreditas, com Aurelio Saraiva recomendando uma consulta com a equipe de Segurança da Informação para centralizar os acessos e garantir a conformidade ([00:06:47](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.xvn67tifmtae)).
  - **Dinâmica de Brainstorming e Objetivos Globais**: Daniel Gonçalves conduziu uma reunião focada em alinhar os objetivos da fábrica de software com os Objetivos e Resultados-Chave (OAs) globais da Acreditas, especificamente na iniciativa de Inteligência Artificial e agentes autônomos ([00:12:23](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.n5r3xnd0vvjv)). A dinâmica estabelecida envolveu a exposição do contexto, a produção individual de ideias, o agrupamento de temas e a priorização para gerar atividades concretas ([00:09:57](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.oqiaio2nf646)).
  - **Objetivos da Fábrica de Software**: O objetivo central definido por Daniel Gonçalves é aumentar a produtividade no desenvolvimento de software, convertendo a adoção de Inteligência Artificial em velocidade de entrega. As estratégias discutidas incluem a manutenção da adoção de Inteligência Artificial acima de 90% nos Pull Requests e a implementação de fluxos de "loop autônomo", onde a Inteligência Artificial revisa e codifica até que o código esteja pronto para produção ([00:13:51](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.szzmxr2rntd4)).
  - **Desafios no Lead Time e Revisão de Código**: Daniel Gonçalves destacou que o tempo de revisão (review time) tem aumentado, impactando o lead time, apesar de a equipe estar produzindo mais código, com recordes de deploys em julho ([00:16:38](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.k44tfd392x8l)). Foi discutida a necessidade de reduzir esse tempo sem sacrificar a qualidade ou a quantidade de código entregue ([00:18:03](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.novtybgrrvw5)).
  - **Métricas de Qualidade e Rework Rate**: O grupo debateu como medir a qualidade do código através do retrabalho (rework rate) ([00:19:36](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.j46h0qvhozt3)). Aurelio Saraiva argumentou que o retrabalho só deve ser considerado uma métrica de qualidade quando associado a correções de bugs, e não quando faz parte da evolução natural de uma funcionalidade em múltiplos Pull Requests ([00:20:49](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.wqgiy2gwygw0)). Manoel Jose De Freitas Neto mencionou ajustes no script do Pull Request Analyzer para refinar essa métrica, incluindo a análise do título do Pull Request ([00:21:40](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.95b0vydsoyyw)).
  - **Estratégias de Revisão e Automação**: Discutiu-se a possibilidade de implementar agentes revisores, como o Code Rabbit, para escalar o processo de revisão e permitir que humanos foquem apenas em partes críticas das aplicações, similar a práticas de outras empresas. O consenso é que o uso dessas ferramentas pode reduzir o tempo humano em revisões, mantendo a segurança ([00:24:28](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.pk4ef2v6jrsh)).
  - **Gestão de Pull Requests e Complexidade**: Foi abordada a preocupação com Pull Requests muito grandes, que aumentam o risco e dificultam a revisão ([00:38:53](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.su00duvr2a48)). Aleff Alves Porto e os demais participantes discutiram o uso de métricas baseadas na classificação do tamanho dos Pull Requests (tamanho da mudança) em vez de apenas linhas de código, visando uma análise mais precisa ([00:37:40](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.mtrjufx62pyo)) ([00:46:24](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.r3798hyregmr)).
  - **Abordagem de Pull Requests Empilhados (Stacked PRs)**: Manoel Jose De Freitas Neto e Aurelio Saraiva exploraram a ideia de "Pull Requests empilhados" para quebrar atividades grandes em tarefas menores, autocontidas e testáveis. A equipe concorda que, se for possível automatizar esse fluxo onde o agente entende as subtarefas e gera Pull Requests individuais, isso facilitaria a revisão e diminuiria o tempo de entrega ([00:50:10](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.42mgf6c5by3g)).
  - **Expansão da Adoção de Inteligência Artificial para Squads**: Manoel Jose De Freitas Neto sugeriu que o uso de ferramentas de Inteligência Artificial deve ser expandido para além dos desenvolvedores, incluindo Product Managers e outros membros do squad ([00:54:18](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.vta5l09gih7q)). O exemplo do Design System foi citado como um caso de sucesso onde essas personas já utilizam a Inteligência Artificial para relatórios e protótipos, reforçando o potencial de expansão para o trabalho de descoberta (discovery) ([00:55:53](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.rqtjpk1cw89e)).
  - **Gestão de Documentação e Contexto**: A equipe discutiu a defasagem na documentação de contexto da Inteligência Artificial (AI Context), que se torna obsoleta rapidamente com a evolução das aplicações. Manoel Jose De Freitas Neto propôs a adoção de padrões de documentação mais robustos, como o ARC42, para garantir que as informações sobre funcionalidades, regras de negócio e runtime estejam sempre atualizadas para os agentes de Inteligência Artificial ([00:57:16](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.xw5tlxtyxg1w)).
  - **Gestão de Documentação de Hardware e Aplicações**: Manoel Jose De Freitas Neto destacou problemas na gestão da documentação do hardware, que frequentemente permanece desatualizada, afetando a precisão das Inteligências Artificiais e das operações de desenvolvimento ([00:58:46](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.zbihth477g0s)). A sugestão apresentada envolve integrar a criação e atualização da documentação diretamente na esteira de desenvolvimento, tornando essa tarefa parte dos critérios de aceitação (Definition of Done) para cada funcionalidade, além da remoção de código morto ([01:00:27](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.fwlhmb410z39)).
  - **Padronização para Aumento da Eficácia da IA**: Manoel Jose De Freitas Neto enfatizou a necessidade de uma abordagem determinística em relação aos padrões de pastas e organização de documentos. A implementação de um padrão rígido permitiria que a Inteligência Artificial atuasse de forma mais precisa, facilitando a atualização de informações e aumentando a agilidade do time ([01:01:57](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.lldn54nsbvp8)).
  - **Revisão de Código e Qualidade**: Aurelio Saraiva abordou a exaustão dos desenvolvedores devido ao excesso de pedidos de revisão (Pull Requests) e a alta carga de apontamentos gerados por múltiplos agentes de revisão. Foi proposto estabelecer um "quality gate" onde a intervenção humana ocorra apenas após a aprovação da Inteligência Artificial, reduzindo a carga cognitiva e permitindo que a pessoa revisora se concentre em aspectos funcionais e conceituais em vez de erros de sintaxe ou código, os quais a Inteligência Artificial já teria validado ([01:03:39](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.ah0xnpck1ly4)) ([01:19:09](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.2ut4gy5hu6eb)).
  - **Loop de Feedback e Auto-correção**: Aurelio Saraiva defendeu a criação de mecanismos onde um agente de Inteligência Artificial trabalhe em conjunto com outros para aplicar as correções sugeridas automaticamente. O objetivo é que, ao chegar na revisão humana, o código não possua mais apontamentos pendentes, eliminando o ciclo repetitivo de "vai e volta" entre revisor e desenvolvedor ([01:06:10](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.zc2vsqbnnmnx)). Manoel Jose De Freitas Neto compartilhou experiências positivas com esse fluxo de trabalho automatizado ([01:07:27](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.qvv4dmpjjcjp)).
  - **Crítica às Implementações Atuais de Auto-correção**: Aurelio Saraiva criticou as atuais soluções de correção automática (auto-fix) de ferramentas como Code Rabbit, apontando que elas frequentemente realizam commits sem rodar testes ou linting, resultando em quebras no fluxo. Foi argumentado que o sistema deve ser capaz de executar a aplicação, rodar os mecanismos de qualidade e garantir o sucesso do processo antes de realizar qualquer commit ([01:09:47](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.i32akyomcmqs)).
  - **Estratégia de Implementação e Visibilidade**: Manoel Jose De Freitas Neto sugeriu adotar uma abordagem em duas etapas: primeiro, aumentar a visibilidade e clareza sobre o que os agentes estão fazendo para os usuários do Harness; segundo, preparar o desenvolvimento de uma aplicação autônoma. A proposta é evitar surpresas para a equipe, "catequizando" os usuários sobre as novas funcionalidades antes de uma implementação abrangente ([01:11:01](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.vufg2dnfyc4i)) ([01:15:43](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.fbeazgux8i68)).
  - **Independência de Ferramentas**: Aurelio Saraiva expressou a preocupação de que a equipe esteja muito dependente do ecossistema Harness e da execução manual local, sugerindo que o foco deve ser migrar para processos que rodem de forma autônoma (sem intervenção manual ou dependência de execução local) ([01:12:19](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.cr8o1wwtrd2b)). Evandro Chimatti de Camargo observou que, independentemente do provedor, o uso de "cloud code" continuará por um período, permitindo a transição ([01:14:17](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.wkdtpru0xbza)).
  - **Priorização da Autonomia vs. Otimização Humana**: Aurelio Saraiva propôs uma inversão na prioridade das ações: em vez de apenas otimizar o trabalho diário da pessoa desenvolvedora, o foco principal deve ser a remoção da intervenção humana do processo ([01:16:48](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.7ud564ssph40)). A meta estratégica para o terceiro ou quarto trimestre é alcançar loops de Inteligência Artificial sem necessidade de verificação humana ([01:17:47](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.4r2ek9xoky2g)).
  - **Ambientes de Preview e Testes de Integração**: Foi discutido o fim da utilização de ambientes de Staging em favor de ambientes de Preview (efêmeros) para testes ([01:20:28](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.g2cwacqc5578)). Aurelio Saraiva esclareceu que, embora agentes consigam testar funcionalidades a nível de interface de programação de aplicações (API) em Preview, testes ponta a ponta complexos exigem coordenação entre múltiplos serviços e, possivelmente, aprovações humanas em certas fases ([01:21:53](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.e4yx6o3bpuqr)).
  - **Orquestração de Agentes e Dependências**: Manoel Jose De Freitas Neto explorou a ideia de agentes que compreendem as especificações globais e dependências entre diferentes aplicações ([01:25:55](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.q70middqtz8)). A discussão avançou para como conectar múltiplos ambientes de Preview para validar funcionalidades que dependem de vários serviços simultaneamente, permitindo que a Inteligência Artificial gerencie essas referências de forma dinâmica ([01:27:57](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.48sdfs8gz0hh)).
  - **Necessidade de Rollback Automático**: Aurelio Saraiva ressaltou que a automação completa, especialmente para aplicações críticas (Tier 1), depende intrinsecamente de mecanismos de Rollback automáticos. A proposta é que a infraestrutura monitore métricas, como a taxa de erros no Datadog, e reverta automaticamente as alterações em caso de falha, notificando a equipe para correção manual posterior. Isso aumentaria a segurança e reduziria a necessidade de pessoas desenvolvedoras monitorarem cada deploy ([01:31:41](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.wvpvtdfrjqrf)) ([01:37:32](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.ukfbnopr6zqk)).
  - **Exercício de Priorização e Planejamento**: O grupo utilizou uma matriz de impacto e esforço para classificar iniciativas ([01:38:31](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.jrko2u7e1lgi)). A criação de tarefas auto-contidas (Pull Requests pilhados) foi classificada como de alto impacto e baixo esforço ([01:40:15](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.sciit08wy6sq)). A criação de habilidades de descoberta para serem usadas por outras pessoas foi vista como um ponto de valor, embora dependente de estudos (spikes) ([01:41:46](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.4728au4xnxgh)).
  - **Definição de Papéis na Revisão Humana**: Daniel Gonçalves e o grupo discutiram a necessidade de definir se a revisão humana deve ocorrer apenas após o agente garantir a qualidade técnica ([01:43:27](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.o1a0lc9flrgt)). Foi reafirmado que, se a Inteligência Artificial aprovou o código, a revisão humana deveria focar estritamente na entrega funcional e conceitual, evitando subjetividades sobre a sintaxe do código ([01:19:09](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.2ut4gy5hu6eb)).
  - **Configuração de Auto-merge**: Aurelio Saraiva esclareceu que o Auto-merge é um padrão disponível e habilitado para os repositórios, mas sua ativação continua sendo uma escolha manual por parte de quem desenvolve, não gerando riscos imediatos de deploy não supervisionado ([01:46:41](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.q3u4c6u7m443)).
  - **Próximos Passos e Avaliação de Agentes**: O grupo decidiu que é necessário realizar um estudo técnico para compreender as funcionalidades do agente desenvolvido por Aurelio Saraiva e comparar com o que já existe (como a skill do Harness), evitando redundância e conflitos de direção. O foco para a semana será analisar esses pontos e começar a estruturar as atividades dos épicos definidos ([01:52:15](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.grgdmny6wr29)).
  - **Definição do roadmap e identidade do projeto X**: Daniel Gonçalves questionou a existência de um roadmap definido para o projeto X. Evandro Chimatti de Camargo enfatizou a necessidade de evitar o problema do "Megazord", no qual o produto tenta resolver todos os problemas simultaneamente e falha em todos, esclarecendo que o bot de Aurélio foca em execução de tarefas e autorrevisão, enquanto o foco do X é revisão, sendo o autofix apenas uma funcionalidade e não o núcleo do produto ([01:57:02](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.yb55tpkbkpqi)).
  - **Posicionamento do X e comparação com o Code Rabbit**: Evandro Chimatti de Camargo estabeleceu que o objetivo para o X é torná-lo o "Code Rabbit da Creditas", buscando replicar o comportamento, a experiência de uso e os resultados do líder de mercado. Em contraste, foi definido que o agente de Aurélio opera como um "open handers" com o "harness" de Aurélio, possuindo um propósito distinto apesar de ser uma ferramenta bem desenvolvida ([01:58:07](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.6yyplth4px3n)).
  - **Visibilidade de funcionalidades e colaboração**: Manoel Jose De Freitas Neto expressou preocupação com a falta de visão sobre as funcionalidades de ambos os projetos, o que impede a previsibilidade sobre como o projeto X e o bot de Aurélio podem trabalhar em conjunto ou se há sobreposição de tarefas. Foi pontuada a necessidade de mapear as funcionalidades (A, B, C, D, E, F, G) de cada projeto para entender como eles podem evoluir de forma complementar ([01:59:21](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.69r4bnyjrlkx)).
  - **Estratégia de documentação e alinhamento com Aurélio**: Para resolver a falta de visibilidade, Evandro Chimatti de Camargo propôs a criação de cards no Jira para definir as funcionalidades. Manoel Jose De Freitas Neto reforçou a importância de conversar com Aurélio sobre esse planejamento, com Daniel Gonçalves sugerindo que a equipe deve levar os artefatos prontos para facilitar esse alinhamento. Também foi mencionada a sugestão prévia de Eduardo Costa de utilizar o projeto X ou o Code Rabbit dependendo da aplicação específica ([02:00:29](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.o6xqeb4ot3y8)).
  - **Custos do projeto e viabilidade**: Durante a discussão sobre a construção de uma solução interna comparável ao Code Rabbit, Evandro Chimatti de Camargo destacou que o alto custo de tokens continua sendo um problema persistente e oneroso para a viabilidade do produto ([02:01:32](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.si6bce42rgzz)).
  - **Próximos passos e organização do trabalho**: Daniel Gonçalves orientou que os participantes criem os cards das iniciativas no Jira para trabalhar ao longo da semana ([02:01:32](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.si6bce42rgzz)). A equipe planeja realizar a primeira retrospectiva na sexta-feira e estabelecer uma estrutura de atividades para priorização em futuras plannings, com o objetivo de cobrir as demandas até o fim do trimestre, sendo que Evandro Chimatti de Camargo se comprometeu a subir ideias para teste ([02:02:52](https://docs.google.com/document/d/1RnWjDLPDWusdvmGBMrKtht6_yGXGXt8vSv6Op1TYM6M/edit?ouid=108913238464406425154#heading=h.retim04cvp09)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Wqj2jLSkkM0pJKbWX4_iDxIXOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 17, 2026

## **\<AF-SD\> Brainstorming & Roadmap - Transcrição**

### **00:00:24**

  

**Daniel Gonçalves:** Opa, beleza. Foi tudo certo aí de fim de

**Manoel Jose De Freitas Neto:** Pô,

**Daniel Gonçalves:** semana?

**Manoel Jose De Freitas Neto:** tô tranquilo, velho. A churrasco ficou est

**Daniel Gonçalves:** Churrasco. Ah, é bom,

**Manoel Jose De Freitas Neto:** Uhum.

**Daniel Gonçalves:** hein?

**Manoel Jose De Freitas Neto:** Isso aí. Como é que foi?

**Daniel Gonçalves:** Oi, tranquilo.

**Manoel Jose De Freitas Neto:** Дай.

**Daniel Gonçalves:** Eh, na sexta a gente saiu para um restaurante aqui para comer alguma coisa, tomar alguma coisa. No sábado e domingo a gente ficou mais quieto. Essa noite eu fiz um desastre no quarto ali que normalmente eu deixo um copo de água, tipo, na mesa de cabeceira ali, né? Aí eu tinha ligado o ar condicionado porque tá quente para caramba.

**Manoel Jose De Freitas Neto:** Угуm.

**Daniel Gonçalves:** E no meio da noite, aí comecei a sentir frio. Aí falou: "Vou desligar, né?" Aí eu fui esticar o braço para pegar o controle, só que eu bati no copo. Copo caiu para todo lado a água ali. Aí era tipo umas 2:30 da manhã. Ah, eu não vou levantar agora para arrumar isso aqui, não.

  
  

### **00:01:50**

  

**Manoel Jose De Freitas Neto:** Just

**Daniel Gonçalves:** Eh, no outro dia, hoje cedo, eu esqueci disso, né, obviamente. Aí eu levantei de qual lado? Do lado da O chão tava molhado, né?

**Manoel Jose De Freitas Neto:** Caraca, gente. Mas, mas ainda é pior que não, se fosse aqui o chão não tava molhado mais não. Já tinha feitado. Mas aí é mais f\*\*\*,

**Daniel Gonçalves:** É.

**Manoel Jose De Freitas Neto:** né?

**Daniel Gonçalves:** Acontece. Agora eu tenho que mudar, né? Acho que como uma garrafinha fechada e colocar ela em outro lugar.

**Manoel Jose De Freitas Neto:** Sand. Falando em água, eu vou pegar uma água aqui e aí eu posso já qu enquanto o pessoal chega. Perí. Yeah.

**Daniel Gonçalves:** Que isso? Tava te mandando mensagem agora.

**Aleff Alves Porto:** Acho que eu esqueço. Bom

**Daniel Gonçalves:** Bom dia,

**Aleff Alves Porto:** dia,

**Evandro Chimatti de Camargo:** E aí, galera?

**Daniel Gonçalves:** bom dia,

**Evandro Chimatti de Camargo:** Oba, agora tô ouvindo.

**Daniel Gonçalves:** Ontem eu senti aquele meme do toda a proatividade será castigada, que é tipo,

  
  

### **00:04:05**

  

**Aleff Alves Porto:** Ну

**Daniel Gonçalves:** ontem à noite eu resolvi tipo, ah, eu vou adiantar umas paradas aqui paraa semana.

**Evandro Chimatti de Camargo:** Uhum.

**Daniel Gonçalves:** Aí na hora que eu acessei o PC aqui, eh, o cloud não tava funcionando. Aí eu fui olhar o status page do cloud, tava eh massage em todos ali,

**Evandro Chimatti de Camargo:** He.

**Daniel Gonçalves:** tipo cloud AI, cloud workk, cloud. Então agora eu já não sei trabalhar mesmo, né? Então,

**Evandro Chimatti de Camargo:** Ah,

**Daniel Gonçalves:** mas no fim deu certo.

**Evandro Chimatti de Camargo:** cara, tem um negocinho rápido para vou mostrar para vocês antes de mais nada, que foi uma brincadeirinha do fim de semana. H, que assim, eu não sei se é prático pra gente aqui dentro da Acreditas, sempre faz sentido o que dá para gerar que isso aqui é incrível, mas eu não sei se a gente consegue, né, de fato usar com todo mundo, saca só. Hum. Isso aqui é um carinha que eu eu copiei a ideia de um de um maluco que fez isso aqui pro Codex e eu basicamente fiz pro eh para o para o para o para o para o para o COD, né, para nossa situação aqui no COD.

  
  

### **00:05:30**

  

**Evandro Chimatti de Camargo:** Então isso aqui é um proxy que intercepta todas as chamadas da do cloud code e repassa Pantropic. Só que nisso, como ele tem acesso ao né, ao httpezzinho R ali na unha, eu consigo extrair literalmente tudo. Então eu consigo inclusive fazer estimativa de custo por sessão e por feature. Então, eu tenho algumas tinha algumas licenças sobrando ali nas organização que eu me atribuí. para fazer uns testes, consigo inclusive colocar várias contas e fazer um um balanceamento de carga entre elas para eh distribuir o o gasto do da cota, que inclusive estamos vendo aqui.

**Daniel Gonçalves:** Mm.

**Evandro Chimatti de Camargo:** E eu também consigo gerar dados de o quanto eu autonomizei com cash. Só para vocês terem uma ideia.

**Daniel Gonçalves:** Cara, isso aí é bom, hein? Tipo, dá para pegar bastante insumo

**Evandro Chimatti de Camargo:** Então, ó, em um dia só de hit de cash eu economizei o equivalente a 3500.

**Daniel Gonçalves:** de

**Evandro Chimatti de Camargo:** Ó, e aí,

**Aurelio Saraiva:** E aí, gente, tudo

**Evandro Chimatti de Camargo:** tudo bom, J?

**Aurelio Saraiva:** bom?

**Evandro Chimatti de Camargo:** E e cara que isso aqui isso aqui de fato dá um dado legal pra

  
  

### **00:06:47**

  

**Daniel Gonçalves:** É isso aí. Era uma coisa que eu tava tentando fazer, pegando coisas do token meter,

**Evandro Chimatti de Camargo:** gente.

**Daniel Gonçalves:** da Antropic e do Gira. quer dizer, do giro não, do request analyze. Eh, cara, muito bom. Acho que dá pra gente enchir.

**Evandro Chimatti de Camargo:** Aí o único porém é o seguinte, em teoria para isso aqui funcionar, eu teria que, né, deploiar a nível de creditas, fazer todo mundo usar um gateway, um proxy de de a pro cloud code e cada um tem uma sua chave de API ali que a gente vai ter que meio que fazer gestão e todo mundo ia ter que logar com a sua conta individual aqui dentro do balanceador. Então assim, não sei, é por isso que eu não sei se isso aqui vai escalar, vai dar para usar de fato, não acreditas? Mas eh o que eu consegui extrair de dado de uso com isso aqui foi

**Daniel Gonçalves:** Não, bacana

**Evandro Chimatti de Camargo:** interessante.

**Aurelio Saraiva:** Mas eh acho que vale uma conversa

**Daniel Gonçalves:** demais.

**Aurelio Saraiva:** com Infosc, né? O que que eles acham isso aí também, né? Centralizar toquinho em todo mundo aí nos acessos aí, tá?

  
  

### **00:07:56**

  

**Evandro Chimatti de Camargo:** Não, justo, justo. Até porque isso aqui nem isso aqui nem era o o Aurélio.

**Aurelio Saraiva:** É.

**Evandro Chimatti de Camargo:** Isso aqui foi uma brincadeira do fim de semana que eu tava usando para gerar uns uns dados, uns gráficos. E aí eu falei: "p\*\*\*\*, isso aqui é o tipo de dado que a gente queria ter antrop, sabe?

**Aurelio Saraiva:** Sim. Ah, eu acho fantástico assim,

**Evandro Chimatti de Camargo:** Eh,

**Aurelio Saraiva:** né? Para por mim poderia ligar para todo mundo aí já. Mas é eh só que eu acho que não vai ser tão

**Evandro Chimatti de Camargo:** é, então

**Aurelio Saraiva:** simples. Talvez tenha aqui mais conversas aí para organizar isso ainda, né?

**Evandro Chimatti de Camargo:** então se for ver bem bem bem assim,

**Daniel Gonçalves:** S.

**Evandro Chimatti de Camargo:** eh, talvez, cara, pro lado de Infossex seria até bom, porque eles vão conseguir ter uma visão de tudo. num lugar só e todo mundo vai passar obrigatoriamente por um único handp da empresa. Não sei se é tão ruim,

  
  

### **00:08:51**

  

**Aurelio Saraiva:** É, então eu acho que é mais é alinhar com eles,

**Evandro Chimatti de Camargo:** porque eu teria que fazer sim,

**Aurelio Saraiva:** né?

**Evandro Chimatti de Camargo:** eu teria que remodelar só para deixar, tipo, todo mundo logar, cada um cadastrar sua conta e a gerar uma chave de API para usar sua própria conta, alguma coisa

**Daniel Gonçalves:** Boa.

**Evandro Chimatti de Camargo:** assim.

**Daniel Gonçalves:** É isso aí. dependendo, dá para virar uma iniciativa aqui do brainstorming, eu acho que algumas coisas se conectam. Eh,

**Evandro Chimatti de Camargo:** Uhum.

**Daniel Gonçalves:** depois eu eh que eu passar essa introdução, vou mandar esse micro, que eu acho que aqui é mais pra gente todo mundo contribuir mesmo, né? Tipo, não é só uma pessoa, mas idealmente esse brainstorming, eh, tipo, essa abordagem aqui, ela deveria ser, eh, conduzida por uma pessoa neutra, né, que às vezes não tá nem no contexto ali, ela só eh traz a a dinâmica e propõe as coisas ali. Só que atualmente eu não conseguia achar uma não a não conseguia achar,

**Evandro Chimatti de Camargo:** He.

**Daniel Gonçalves:** mas pegar um voluntário para conduzir isso pra gente e eu ser só um participante também. Mas aí a gente dá nossos pulos aqui para isso funcionar.

  
  

### **00:09:57**

  

**Daniel Gonçalves:** Eh, que que eu pensei, né? Passar rapidamente aqui um contexto. Acho que eh a gente já conhece o contexto, mas como o Aurélio chegou aqui também, acho, não sei se o Thiago vai chegar, aí eu vou passar aquele ponto que a gente conversou na sexta, tipo, usou a as globais acreditas e o a local aqui nosso e as métricas que nós temos, né, em cima de cada alavanca. eh aqui da factory e a gente poder pensar em iniciativas, oportunidades ali dentro desse escopo ou se a gente entender também eh alguns outros ali. Acho que é aqu é é que a gente tem um uma discussão bem aberta mesmo. Eh,

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** não sei se a gente vai conseguir passar por todas as eh os pontos, mas eu não me preocuparia tanto com isso. Acho que é mais rico a gente debater bem mesmo sobre talvez uma alavanca específica, alguma coisa ali, eh, e aí eventualmente a gente marca outra. Eh, mas a gente vê aqui como é que a discussão vai seguindo e, eh, e partimos daí, né? Eh, eu vamos passar o Mil para vocês, mas antes de passar, eu só queria eh jogar aqui pela qual como que vai ser a dinâmica. Eh, primeiro eu vou passar os contextos, né, igual eu falei.

  
  

### **00:11:15**

  

**Daniel Gonçalves:** Depois a gente vai eh ter uma rodada aqui de tempo para a gente poder incluir cards ali dentro da de cada alavanca. Eh, vocês vão ver mais para frente. Depois desse tempo que a gente tá produzindo ali, escrevendo os cards, a gente vai ter um momento para cada um poder ler e também poder falar. Se cada algo não tiver tão claro ali, a gente também juntar, né? né? Às vezes o Aleff e o Evandro pensaram uma ideia parecida, mas escreveram diferente, né? Então, mas a gente clusteriza ali, eh,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** a gente poder votar também, tipo, ah, essa ideia aqui ela parece melhor, pior, mais rápida, mais lenta. que aí, tipo, a a gente converge, né, tipo, ah, beleza, as mais votadas a gente discutiu aí, isso aqui dá para ir paraa frente. Eu coloquei uma matriz ali de priorização pra gente poder mensurar mais ou menos a estimativa. E não precisa sair dessa agenda, né, mas um pós agenda, pós brainstorming, conforme o que a gente discutia, a gente cria os cards ali pra gente, eh, seja nos épicos existentes ou depois a gente pode criar outros, não tem problema. Mas a ideia é sair desse brainstorming com algumas atividades

  
  

### **00:12:23**

  

**Evandro Chimatti de Camargo:** Вот.

**Daniel Gonçalves:** eh mapeadas ali paraa gente.

**Aurelio Saraiva:** Угуm.

**Daniel Gonçalves:** Eh, tudo bem?

**Manoel Jose De Freitas Neto:** Suavinho.

**Daniel Gonçalves:** Beleza. Aí só trazendo um contexto, eh, vocês já conhecem, né? Mas aí, Aurélio, eh, a gente tem os OAs globais da Acreditas, né? tipo aqueles que a gente tá como empresa perseguindo ao longo do ano ali. E um ponto que eu tô tentando trazer aqui para factory a gente traduzir esses OAS globais em OAS locais aqui, né? Tipo dentro da factory de software development,

**Aurelio Saraiva:** Ah.

**Daniel Gonçalves:** a gente tem iniciativas que a gente visa eh atacar indicadores que eventualmente também ataquem os indicadores globais ali de alguma forma, né? Então, se a gente olha os dois globais, né, tipo que é o criar os pilares da Creditos do Futuro, eh tem uma alavanca de AI first e tem um indicador de agentes autônomos nas funções centrais ali, né? Isso aí eu peguei da página dos OAs mesmo. Eh, e o outro OAA é acelerar o crescimento de forma rentável. e tem um indicador que é muito divulgado ali pelos nossos levels, que é a receita anualizada por tripulante acima de 1.7 milhões.

  
  

### **00:13:51**

  

**Daniel Gonçalves:** Eh, aí nisso eu traduzi o objetivo da factory, que é aumentar a produtividade no desenvolvimento de software.

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** É algo bem genérico, que a gente pode eh explorar bastante. E a primeira alavanca local aqui seria converter a adoção de IA em velocidade de entrega. A segunda é sustentar a doção de AI first. No primeiro semestre a gente conseguiu colocar os requests ali, eh, a maioria deles já com IA e agora a gente já bateu 90% e tal. Então é como é que a gente mantém os 90% e eventualmente a gente até sobe um pouco mais, né, tipo e ou a gente consegue também medir de outras formas eh a adoção de a não somente pela label do PR escrito por IA e afins. E a gente tem uma grande aposta também que é o E loops, né? Tipo, a gente ter fluxos ali autônomos de movimentação, eh, tipo, a IA coda, a Iá revisa, revisa coda, revisa coda até uma hora que ela esteja satisfeita e em produção. e também não só ela satisfeita, mas o código seja coerente, né, que é o mais relevante ali. Eh, aí aqui, eh, já é a dinâmica pra gente poder debater. Eh, tem essa pergunta aqui, olhando paraa primeira alavanca, né?

  
  

### **00:15:14**

  

**Daniel Gonçalves:** O que que faria o lead time cair sem a gente sacrificar a qualidade, né? que é uma coisa também, a gente não pode entregar as coisas de qualquer jeito, porque pode dar incidente de produção, pode dar um intent drift de às vezes eh eu escrevo uma feature, o a IA implementa uma feature, mas ela não faz o que a gente pediu, tipo, não é um bug, mas também pode ser uma fature de nada a ver ali que ela implementa. Eh, ou também pode ser problemas, né? Tipo, então, como que a gente reduz esse lead time? Aqui eu trouxe a métrica de lead time. Essa aqui é uma mediana. mediana, diferente da média, ela pega o PR típico nosso aqui da Creditas, tipo, o PR típico ele normalmente ele exclui um pouco os outliers, né? Tipo um PR que tá aberto tem 3 meses, inclusive Foundation entregou um PR semana passada que a média nossa foi lá para cima, que um PR que acho que tinha 300 horas que ele tava aberto. Eh, tipo, esse tipo de PR não pega a mediana, né? Tipo, mediana não impacta tanto para esses caras. Se a gente olha aqui o ano, né, tipo de agosto deste ano até junho do ano passado, eh, a gente tá chegando muito próximo de uma do maior tempo histórico deste nesse período de ano para pro tempo de vida do PR, né?

  
  

### **00:16:38**

  

**Daniel Gonçalves:** Tipo, lá em outubro de 2025, a gente bateu 4.6 horas PR médio tempo de vida dele. Aqui em agosto, tá um, a gente tá no meio do mês ainda, né? Tipo, é uma média que não tá não é ferida digna para explicar a gosto, mas ela tá próxima neste momento. Eh, se a gente olha os steps do PR, né, comit para abertura, abertura pro review, review pro merge, aí a gente consegue ver claramente que é uma coisa que a gente já conhece mesmo, que é a etapa de review aqui, que ela tá começando a ela só sobe, eh, né, vai passando mês a mês. Se a gente considera maio como mês que a gente passou a adotar IA ali como eh, tipo, a maioria dos deves já usando IA ali para codar, isso aqui tem aumentado cada vez mais, né? Eh, se a gente olha também, não é necessariamente porque a gente tá mais lento, é, mas é porque a gente tá escrevendo bem mais código mesmo. Tipo, em julho a gente bateu o recorde também da cé história que a gente eh tem mais de 3.000 deploys no mês de julho ali. Eh, é um volume bem expressivo, né, de código novo que a gente produz. Se a gente olha a média também do de P por dev ativo, dev ativa que é o déve que fez algum PR naquele mês.

  
  

### **00:18:03**

  

**Daniel Gonçalves:** Eh, tô considerando esse esse conceito também desde maio vem subindo cada vez mais, né? Tipo, em agosto ainda tá no meio do mês, ainda tá baixo aqui, mas tudo indica também que vai chegar próximo ou até passar aqui também o mês de julho. Eh, então assim, a gente tá de fato produzindo mais código, né? Eh, e uma coisa que a gente poderia diminuir aqui a o tempo de review, ah, vamos fazer o deve escrever menos versões de código. Não é isso que a gente quer, né? a gente quer permanecer a galera escrevendo bastante código e a gente conseguir reduzir

**Evandro Chimatti de Camargo:** Так.

**Daniel Gonçalves:** essa esse tempo de review aqui. Eh, essa métrica aqui, ela também a gente olha paraa qualidade, eh, ela ainda tá com um cálculo um pouco errado ali na eh no powercast analyze. A gente tem até um PR, não sei se tá aberto, vai abrir para corrigir esse ponto, mas dá pra gente ter um um proxy, né? O que que é o rework rate de acordo ali com o que o pro request analyzer queria medir? Tipo, eu escrevi uma versão de código daquele daquela aplicação ali. Se em 15 dias aquele trecho que eu que eu fiz o deploy, ele foi modificado, né? tipo, nos 15 dias que eh passam daquele deploy ali, eh esse é o rework rate, que na verdade seria um code turnosse pegar a essência da métrica ali mesmo.

  
  

### **00:19:36**

  

**Daniel Gonçalves:** Mas aí tipo é como é que a gente consegue evitar isso, né? O rework rate, neste caso, eu entendo que é a gente evitar o intent drift do agente mesmo, né? ele implementou uma parada, não deu problema a ponto de acionar incidente, causar change fail rate e afins. Só que nesses 15 dias que passaram aí o eh ou seja, a pessoa de produto ou cliente ou afins eh viu que aquela funcionalidade, aquele ponto ali não tava funcionando, né? Tipo, aí alguém o B teve que ir lá de novo naquele trecho de código para mexer em alguma coisa ali. E tipo, é, código foi pro lixo no caso, né? tipo, muitas vezes. Então, eh, seu rrade seria mais esse ponto. Pode

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** falar.

**Aurelio Saraiva:** nessa análise aí, tá? O rework ele assim, na minha opinião, ele só deve ser analisado se o PR é do tipo bug, tá? Eh, porque eh retrabalho em cima da mesma linha, em cima do mesmo código, é comum, é normal, né? E não é um código desperdiçado no lixo, tá? Eh, isso é comum, por exemplo, quando a gente tá fazendo múltiplos per de features, né?

  
  

### **00:20:49**

  

**Aurelio Saraiva:** Eh, que estão encadeando uma sequência na outra, tá? P cada vez menores tende a ter cada vez mais rework, tá? Então,

**Evandro Chimatti de Camargo:** K. Yeah.

**Aurelio Saraiva:** eh, é normal isso acontecer, tá? Agora, eh, rework em cima, eh, com bug fix, né, em cima de alguma coisa de que foi criada, modificada recentemente, aí sim, tá? Eu acho que a gente só precisa analisar as genética corretamente, tá? O rework em si,

**Daniel Gonçalves:** Hum.

**Aurelio Saraiva:** por si só, ele não deveria ser uma métrica de qualidade,

**Evandro Chimatti de Camargo:** Eh,

**Aurelio Saraiva:** tá?

**Daniel Gonçalves:** É porque eu posso estar sempre incrementando a feature, né, tipo e faz

**Aurelio Saraiva:** Sim. Tá?

**Evandro Chimatti de Camargo:** Eh,

**Aurelio Saraiva:** Então é só pra gente estabelecer melhor aí o como é que a gente vai medir isso aí, tá?

**Daniel Gonçalves:** sentindo

**Aurelio Saraiva:** Dentro do por request line, eu acho que tá OK, a gente estabelece baseline lá como todo, né? Mas na hora que a gente mede aqui qualidade, né? A gente tem que ser para associar a PR de bugs, né?

  
  

### **00:21:40**

  

**Aurelio Saraiva:** Eh, para saber se realmente a gente tá tendo problema em cima do rework, tá?

**Daniel Gonçalves:** bom. О.

**Manoel Jose De Freitas Neto:** Mas a gente já fez isso aí, tá? Olora. Eh, eu fiz ali um do ele me deu o script que ele já era do Python ali. E aí eu fiz uma mudança nele que gerou uma diminuição de 0.7%. Só disso daí que é o foi exatamente isso que eu fiz. Eu peguei o, eu tirei o, o, deixei de olhar só pro, pra label. Olhei tanto pra label quanto pro, pra label, tipo, acredita car de reverst, só que eu também olho pro tipo do título, que se o título do título tá com com o fix lá, que é o que ele falou, isso diminuiu só 0.7 pontos. E aí eu acho que o uma das coisas que eu tô que eu tô pensando paraa gente de pra gente modificar isso daí e aí eu depois daí depois acho que eu posso falar de isso daí eh da gente criar outros outros eventos ali no porquest na live pra gente porque hoje a gente só vê o merge, mas a gente podia criar um de podia separar ele, sabe?

  
  

### **00:23:04**

  

**Manoel Jose De Freitas Neto:** ou ou melhorar o multimé. Mas foi uma coisa que eu falei pro Dani, o em work rate, que é o o CFR, né? Eu acho que a gente só vai medir medir mesmo depois que a gente evoluiu pro requalizer pra gente entender o que é deploy, entender o que é review e entender o que é incidente, por exemplo.

**Aurelio Saraiva:** Beleza. Aí a gente segue sobre relação e troca uma ideia depois. M.

**Daniel Gonçalves:** Boa. Aí eu eu mandei o link do Miro aqui, aí vocês vejem se tão conseguem acessar, eh, porque qual que é a ideia, né? Tipo, dado esse problema que a gente conhece aqui do review, tipo, a gente já tá olhando pro Code Rabbit, eh, eu acho que ele que soluciona algum ponto aqui do review, mas eu não sei se soluciona tudo. Eh, se eventualmente a gente corrige, eh, tipo, instrumenta melhor o review aqui e beleza, o review tá massa, a gente consegue resolver. Eh, só que às vezes a gente transpõe o problema para outra métrica, né? Tipo, talvez pra etapa do merge, pra etapa do deploy, que nem tá aqui no momento, eh, não causaria a gente reduzir time, né?

  
  

### **00:24:28**

  

**Daniel Gonçalves:** Então, seria legal a gente olhar paraa métrica máquma o eh do que a gente conhece também, do que que causa eh o downstream ali da do desenvolvimento de software além do review time, eh pra gente poder propor ideias. Eh, eu trouxe alguns pontos aqui. Esse aqui não é novidade só para acreditas, né? O mercado também tá tendo esse problema de diversos pontos, tipo alguns benchmarks que eu fiz, né? Tipo, a essa empresa, ela também causou por este mesmo problema. Eh, eles também colocaram agentes revisores como COD Rabbit e outros ali. Eh, só que no caso deles, né, essa empresa aqui ela não é um fintec, é tipo, o risco dela é diferente do nosso. E eles colocam pra escala, pro segundo mano só acima de uma régua de risco, que é aquele ponto que a gente já vem falando talvez do do tier de aplicação, dependendo se for tier tr ou afins não depender de um humano,

**Evandro Chimatti de Camargo:** Ка.

**Daniel Gonçalves:** quando chegar no tira um, tira zero, por exemplo, a gente poderia necessariamente obrigatório colocar obrigatório uma pessoa humana para revisar ali e afins, sei lá. Eh, só trouxe aqui uma provocação, tipo, como essa empresa foi puxando este ponto, né? E quando eles fizeram isso, eles colocaram um output de por engenheiro quase três vezes maior, eh, com reversões de incidentes sem terem aumentado, né?

  
  

### **00:25:57**

  

**Daniel Gonçalves:** Esse que é o motivo do flat aqui. Eh, economizaram 30% do tempo humano por review e a versão interna deles ali bateu eh esse ponto aqui, né? Tipo, estão custando 10 vezes menos. Acho que aqui no nosso caso a gente não tem que olhar tanto pro valor preço. Eh, é mais olhar paraa métrica ali de velocidade mesmo. Eh, aí eu sempre esqueço como é que faz isso aqui no Miro, mas eh para colocar como é que a gente coloca,

**Aurelio Saraiva:** O que você quer

**Daniel Gonçalves:** vocês lembram? Eh,

**Aurelio Saraiva:** colocar?

**Daniel Gonçalves:** tipo, se eu escrever um card aqui, aí, tipo, vocês não vão

**Aurelio Saraiva:** Ah, eu acho que ali do lado, tá?

**Daniel Gonçalves:** ler.

**Aurelio Saraiva:** Ali no lado esquerdo. Esquerdo não, direito. Ali perto do Sher. Tá vendo que tem um monte de concezinho montoado ali?

**Aleff Alves Porto:** Ja.

**Aurelio Saraiva:** M.

**Aleff Alves Porto:** Yeah.

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** alió no comecinho da dessa barra. Isso não, no comecinho da barra. Isso aí tá aí um private

  
  

### **00:27:06**

  

**Daniel Gonçalves:** Ah,

**Aurelio Saraiva:** também

**Daniel Gonçalves:** tipo, vocês ainda estão vendo a minha tela, mas se vocês estão vendo o LDO, vocês conseguem ler o que eu pus aqui,

**Aurelio Saraiva:** você. Sim, tá, mas eu acho que as outras pessoas é não tá. Ah, quer dizer,

**Daniel Gonçalves:** tá?

**Aurelio Saraiva:** a gente consegue ver porque você tá compartilhando a sua tela em si, tá? Mas se a gente abrir, deixa eu dar uma olhada no link

**Daniel Gonçalves:** É, não,

**Aurelio Saraiva:** aqui.

**Daniel Gonçalves:** não dá não.

**Manoel Jose De Freitas Neto:** Eu acabei de colocar o sticker.

**Daniel Gonçalves:** Boa.

**Aurelio Saraiva:** Então, deu certo,

**Daniel Gonçalves:** Deu.

**Aurelio Saraiva:** né?

**Daniel Gonçalves:** Aí eu queria eh primeiro eu queria ver se vocês acham que tá legal, tipo, a gente pode ver como é que sai o resultado disso, se vocês tiverem outra ideia também, mas é a gente pegar uns 5, 6 minutos aqui pra gente poder preencher. esses cards baseado nessa nesses problemas que eu trouxe aí.

**Manoel Jose De Freitas Neto:** Eu acho legal, pô. Eu acho que vai ser bacana.

**Aleff Alves Porto:** É para mim tranquilo.

**Aurelio Saraiva:** M

**Aleff Alves Porto:** M.

  
  

### **00:28:15**

  

**Daniel Gonçalves:** Vou colocar um timer aqui. A gente vai poder incluir. Х. Что?

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Como que vocês estão aí? Vocês querem mais tempo? Vejo que ainda tá rolando

**Manoel Jose De Freitas Neto:** escrever o meu último.

**Aurelio Saraiva:** Eh,

**Daniel Gonçalves:** um

**Aurelio Saraiva:** por

**Aleff Alves Porto:** Para mim também que discutir.

**Daniel Gonçalves:** cabou também.

**Evandro Chimatti de Camargo:** É, não tive muito a dizer, mas o pouco que eu disse, eu disse que

**Daniel Gonçalves:** Então,

**Evandro Chimatti de Camargo:** coração.

**Daniel Gonçalves:** revelar aqui, vou compartilhar a tela de novo aqui, mas aí vocês também leem aí. Eh, vamos ver. Instrumentar revisão de código assistida para aplicações que ainda precisam de aprovear skill do autofix para ser babá do PR. Eu acho que isso aqui tem a ver com isso aqui. aqui.

**Manoel Jose De Freitas Neto:** M.

**Daniel Gonçalves:** Cara, acho que esses aqui eles têm um grupo aqui, ó. Boa noite, Eu acho que não tem muita conexão, né? Pelo menos não inicialmente. Eu só vi esse cluster aqui dos

**Manoel Jose De Freitas Neto:** Tem estas duas aqui,

**Daniel Gonçalves:** revisores.

**Manoel Jose De Freitas Neto:** ó.

  
  

### **00:36:11**

  

**Manoel Jose De Freitas Neto:** V fix para sear.

**Evandro Chimatti de Camargo:** Так.

**Manoel Jose De Freitas Neto:** A gente para resolver apontamento de agenteores, ó. Mais ou menos parecido.

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** É a fase de que agente muito bem.

**Aurelio Saraiva:** É esse de hallback aí. Tem um de HBC aqui, ó, próximo desse aqui

**Evandro Chimatti de Camargo:** M.

**Manoel Jose De Freitas Neto:** Uhum.

**Aurelio Saraiva:** também.

**Manoel Jose De Freitas Neto:** Acho que esse de stage automático após a prova ele vai de criar também.

**Daniel Gonçalves:** L time PR muito grandes. Acho que esse cara aqui também é

**Aurelio Saraiva:** Так.

**Daniel Gonçalves:** um acho que esse evoluiu por request tem a ver com esse aqui, né? Hoje não temos um conceito efetivo de rollback. Rollback é um deploy para trás.

**Aurelio Saraiva:** É, não, acho que por request não tem relação não, tá? O por request ele só tem eh coleta de métricas, né? Ele não tem ação sobre o ambiente produtivo.

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** Ja.

**Daniel Gonçalves:** Boa. É, eu acho que a gente pode começar aqui, né? Tipo, então, eh, vou falar desse aqui que tá separado.

  
  

### **00:37:40**

  

**Daniel Gonçalves:** Eh, o lead time do PR pode estar sendo por PR muito grandes, ter alguma inteligência sobre isso. Aí alguém quer comentar quem

**Manoel Jose De Freitas Neto:** Pô, mas esse daqui eu vou a live,

**Daniel Gonçalves:** fez

**Manoel Jose De Freitas Neto:** então eu não tinha visto isso.

**Daniel Gonçalves:** a ver com esse aqui?

**Aleff Alves Porto:** É, eu eu pus esse aí, mas como uma pergunta, tá? Não sei se a gente tem métrica do tamanho do dos perrs, tá

**Manoel Jose De Freitas Neto:** Métro tá aqui.

**Aleff Alves Porto:** bem?

**Manoel Jose De Freitas Neto:** Não sei se a gente tá metrificando, mas que a gente tem mais cadê.

**Aurelio Saraiva:** Tem Sim,

**Daniel Gonçalves:** É.

**Aurelio Saraiva:** a gente usa padrão cubernet, tá? Eh, o projeto cobernet tem uma uma classificação de tamanho de perros e a gente usa ela para adamar de acordo com o tamanho de

**Daniel Gonçalves:** É esse essa métrica aqui,

**Aurelio Saraiva:** pé.

**Daniel Gonçalves:** né? Apesar do nome dela, talvez debatível. que eu acho que é esse ponto que comentou, né? Tipo, as linhas adicionadas e removidas dentro de um mesmo PR. Eh, essa aqui é uma média, né? Tipo, a média tá entre 600 e 800 linhas de código por PR.

  
  

### **00:38:53**

  

**Daniel Gonçalves:** Eh, eu vejo que quando a galera usa bem aí ali o PRB menor, tipo 200 linhas, 300 linhas, mas eu acho que 800 a 600 pode ser grande, dependendo do contexto. Acho que dependendo da Tribe, dependendo da do time ali, né, da aplicação que aquele aquela frente tá trabalhando, mas eu concordo. Acho que um PR grande ele tende a trazer mais problemas, né? Tipo, é mais tempo para revisar, eh, maior chance de bug, maior chance de incidente, afins. É, mas aí eu não sei exatamente o que que a gente poderia fazer, né? quanto factory ali para para esse tipo de cenário.

**Aurelio Saraiva:** É, eu tô dando uma olhada aqui para saber eh se a métrica é por tamanho de

**Daniel Gonçalves:** Так.

**Aurelio Saraiva:** PR ou se é por eh quantidade de arquivo, tá? Vou dar só uma verificada e já confirmo para vocês que isso muda, tá?

**Manoel Jose De Freitas Neto:** quantidade de linhas também do término. Porque ah sobre isso daí que você perguntou da sobre isso daí que você falou do tamanho dos pers, eu acho que a gente tem que ir com aquela ideia do de fazer os tecnurlio e eu tenho usado bastante e eu acho que, mano, resolve muito os nossos problemas.

  
  

### **00:40:28**

  

**Manoel Jose De Freitas Neto:** Se a gente conseguir colocar ele dentro ali do do pleno do TESC, a gente conseguiria ter PRs mais PRs menores, facilitar um RG.

**Daniel Gonçalves:** colocar a especificação dentro do é para você falar

**Manoel Jose De Freitas Neto:** Não sei colocar especificação, mas eu eu não olhei para isso ainda.

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** Eu sei que é uma boa saída para isso, sabe? de ter um per gigantesco.

**Aurelio Saraiva:** Ah, eu verifiquei aqui, tá? É por linha de código, tá? Tamanho do PR classificado por linha, linhas modificadas, tá? Não, independente se ela tá criando ou adicionando linha ou modificando, tá? Eh, sobre esse ponto do stack,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** ô manual, eh, cara, eu tô na dúvida. Eu fiz uma eh assim, eu uso bastante a parte de stack também, né? Mas eu não sei se ajuda tanto no é assim, ajuda talvez deixar o PR menor para review, tá? Mas no final do dia, eh, eu ainda tenho que fazer o o review em sequência. Eu não posso revisar tudo de uma vez só, tá?

  
  

### **00:41:38**

  

**Aurelio Saraiva:** Então, por exemplo, eu peguei um, eu usei a primeira vez a feature do stack do GitHub, tá? E funcionam, todos funcionam praticamente o mesmo, né, cara? O todos os perros eu tinha sido revisado.

**Manoel Jose De Freitas Neto:** V

**Aurelio Saraiva:** Aí a hora que eu a hora que eu fiz merge do primeiro, né, eu perdi rev de todo mundo. Hora que eu fiz o rebase, ou seja, tive que pedir,

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** vou ter pedir review ali, né? Pedi para Evandro dar uma revisada novamente, aprovar o PR a cada rebase, né? Manualmente um por um,

**Manoel Jose De Freitas Neto:** Então, mas aí não seria não seria a gente talvez mudar isso daí,

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** tentar achar uma uma forma da gente mudar,

**Aurelio Saraiva:** O

**Manoel Jose De Freitas Neto:** tipo,

**Aurelio Saraiva:** tipo,

**Manoel Jose De Freitas Neto:** se a gente identifica que aqui ele é um steck, não precisa fazer RB, sabe?

**Aurelio Saraiva:** mas é uma funidade do do GitHub, né? A gente não consegue fazer um bip nesse

  
  

### **00:42:30**

  

**Manoel Jose De Freitas Neto:** Não, desculpa. É, é porque por repo, o eu tô Mas assim,

**Aurelio Saraiva:** recurso.

**Manoel Jose De Freitas Neto:** a gente a gente já tem hoje caras eh botes que que aprovam o PR. Se a gente conseguir fazer com que o bote saiba que aqui ele é um PR stated e ele pode aprovar os PRO que ele pode ele pode fazer essa linha, sabe?

**Aurelio Saraiva:** É sim, daria para fazer isso, mas ainda assim ele vai ter que revisar cada um, né? A cada a cada revisionaria.

**Daniel Gonçalves:** É, eu acho que tem essa coisa também do tamanho do PR, é porque também não é bom revisar um um PR grande, né? Mas se a gente faz PRs menores também, a gente vai ter mais versões de código para serem revisadas, né? Tipo, enquanto eu teria um PR para revisar de 800 linhas, o que que é melhor, né? Tipo revisar um PR de 800 linhas ou quatro de 200 ou hum, não sei, né? Tipo, acho que teoricamente é o menor,

**Evandro Chimatti de Camargo:** Bem 4200

**Daniel Gonçalves:** né? Mas é

**Manoel Jose De Freitas Neto:** Cara, na minha opinião pode ser de 200 também, cara,

  
  

### **00:43:47**

  

**Daniel Gonçalves:** sim.

**Manoel Jose De Freitas Neto:** porque mesmo que aconteça que o horário falou, vai continuar, vai já vai tá diminuindo, né? E aí pode ser que a gente pegue problema antigo, até

**Daniel Gonçalves:** Boa. Eh, tá. Tipo, a gente tem alguma, que isso aqui é uma ideia, né? tipo uma um problema que a gente vê, tipo um caminho para solucionar isso. A gente tem tipo essa questão do stack que vocês comentaram ou alguma hipótese pra gente poder estudar e tipo não é pra gente resolver agora, é mais pensando o que que que a gente poderia atacar dado esse problema.

**Aurelio Saraiva:** Tá? É que eu acho que eh esse item especificamente, tá? ele acaba também sendo resolvido com outros itens mais mais abaixo,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** né? Porque assim, eh, por exemplo, habilitar automge e merge k também com aprovação de de agente de revisão, tá? M. Então ele tem meio que relação eh o mano, humano, né, ele só vai entrar no loop de revisão, né, quando o agente já aprovar. Ou seja, se eu não tiver uma uma revisão de um agente aprovando,

**Daniel Gonçalves:** Угуm.

  
  

### **00:45:13**

  

**Aurelio Saraiva:** o humano nem gasta tempo revisando aquele perde, né? E aí tem a parte de loop, né? eh loop de aplicar as alterações de de revisão, né, à medida que o agente de revisão também vai apontando melhorias,

**Daniel Gonçalves:** Угуm.

**Aurelio Saraiva:** né? Então isso por si só eh já vai reduzir drasticamente aí, né, a essa parte de de revisão, né? Aí eu acho que aí a gente tem um outro problema, né, que é separado, que é peres muito grande, né? Mas eu acho que peres muito grande,

**Manoel Jose De Freitas Neto:** muito grande,

**Aurelio Saraiva:** eu acho que a eles ainda são exceções,

**Manoel Jose De Freitas Neto:** né?

**Aurelio Saraiva:** não são tão tão corriqueiros assim, né?

**Daniel Gonçalves:** Sim. É, tipo, aquela ali é uma média que eu acho que PRs muito grandes talvez puxam ela para cima, né? Tipo, a o PR típico talvez ele tenha uma mediana bem menor

**Aurelio Saraiva:** É,

**Daniel Gonçalves:** assim.

**Aurelio Saraiva:** o ideal é que você olhasse a a métrica ali, tá? Comparando pela label, tá? Existe uma label size, tá?

  
  

### **00:46:24**

  

**Aurelio Saraiva:** Então,

**Daniel Gonçalves:** Угу.

**Aurelio Saraiva:** eh, nela você consegue ver a distribuição de como é que tá o os perrs, né? E aí você tira, né, da da equação, né, a o o os que são muito grande mesmo, né?

**Daniel Gonçalves:** Sim.

**Aleff Alves Porto:** É que tipo ali a a nossa média de linhas entregues aumentou também, né? Tipo, a gente abre mais PR, mas com mais linhas,

**Manoel Jose De Freitas Neto:** É,

**Aleff Alves Porto:** porque eu entendo que com a é mais fácil entregar mais.

**Manoel Jose De Freitas Neto:** aumentou também.

**Aleff Alves Porto:** Então, vê se, tipo, se eu olhar aqui, o lead time do PR aumentou, mas tipo, entregou mais linhas também, né?

**Aurelio Saraiva:** É,

**Aleff Alves Porto:** Ку.

**Aurelio Saraiva:** então, mas aí que tá, mas o ponto é que eh essa análise tá em cima de linhas, tá? Eh, linhas não é um bom pra gente analisar, porque 10 linha eu tenho uma métrica, 11 linha eu tenho outra métrica, 13 linhas, tem outra métrica, né? Eh, por isso que aí a gente tem a a label size, né? E aí ela tem as dimensões já classificadas corretamente, tá?

  
  

### **00:47:38**

  

**Aurelio Saraiva:** Ela já remove inclusive eh eh lockfile ou um monte de arquivos que não fazem sentido, tá, pro projeto eh para análise, né? E e aí sim, aí a gente analisa o lead time por size, ou seja,

**Evandro Chimatti de Camargo:** Amen.

**Aurelio Saraiva:** Perge pequeno, qual que é o lead time dele? Perge mediano, qual que é o leit time? Perge grande ou o largo? Qual que é o mil? Eu posso fazer uma análise de leitim, né, por classificação, né, em vez de olhar a o todo da Credita, né, de uma vez só, né?

**Aleff Alves Porto:** É, eu acho

**Aurelio Saraiva:** Então aí tá aí a gente tem a a maioria, né, que é peres pequenos, talvez medianos.

**Aleff Alves Porto:** Eh,

**Aurelio Saraiva:** Esses daqui a gente deveria conseguir ter um lead time melhor, né? E aí a gente tem os mais complexos que aí a gente tem que trabalhar como é que a gente faz para reduzir o le time deles, mas a gente pode olhar por por classificação, né? Fica mais fácil pra gente eh atuar,

**Aleff Alves Porto:** concordo.

**Aurelio Saraiva:** né?

  
  

### **00:48:42**

  

**Daniel Gonçalves:** Será que faria sentido, tipo, no harness a gente sugerir, eu acho que bloquear totalmente, não, mas eh porque o plugin, por exemplo, ele antes dele abrir o PR, ele sabe quantos arquivos, quantos as linhas, ele é de todo. É tipo, ah, eu vou abrir um PR de 1000 linhas de um XL, um ou um L, sei lá, se for um PR do tipo L, do tamanho L, eh, ele mesmo faz uma quebra em dois PRs menores, três,

**Manoel Jose De Freitas Neto:** Para isso, para isso a gente teria que ensinar isso aí para ele.

**Daniel Gonçalves:** Oh.

**Manoel Jose De Freitas Neto:** Vou fazer que nem no que que eu fiz ali no design system, que é ele ir dentro do do currículo analys para ele e o currículo analiser criar um artefato ali para cada release para pro a

**Daniel Gonçalves:** Угу.

**Manoel Jose De Freitas Neto:** gente lá e ele saber o que é cada coisa, sabe?

**Aurelio Saraiva:** É, eh, eu acho que vai ser complicado porque ele vai tentar inferir uma série de coisas aí, tipo, tem lock file, eh, tem documentação, tem mais um monte de coisa. Eh, às vezes tem linha que ele edita duas, três vezes entre processo e não sei se ele vai contar corretamente, né? Só que no final do comite e eu só tenho uma linha modificada, né?

  
  

### **00:50:10**

  

**Aurelio Saraiva:** Eh, o que dá para fazer também uma sugestão é eh no meu no que eu uso de agente ali para fazer o planejamento, né, ele sempre quebra a a spec, né, em tarefas, né, mesmo que ele esteja executando o mesmo loop. A cada tarefa, né, ela deveria ser autocida, testável, né, e comitável. Então, para aquela tarefa eu faço um comit, tá? Então, eh, num um comite só, né? Eh, e aí eu tenho duas opções. Se eu quero abrir um único PR com todos os comites, né, ou se eu quero transformar cada tarefa em um PR, ou seja, teoricamente cada tarefa em um PR, né? Aí ele faz o,

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** ele já faz automático. praticamente o stack, tá, de tudo automaticamente, né? Eh, é uma opção também, tá? Dá essa opção pro dev ali, sabe? Se eu tenho uma eh uma atividade que por si só ele já gerou spec de várias subtarefas em si, né, eu já posso transformar isso, cada uma delas em uma em uma PR, né?

  
  

### **00:51:23**

  

**Manoel Jose De Freitas Neto:** Então, eu sou muito mais a favor disso do que de vários comitos, tá? Porque se a gente olhar, se a gente olhar bem, a maioria dos pés eles tem o squash, todo mundo faz o squash. Então todos esses comits aí no fim das contas vão para viram um. E aí eu concordo que o eu concordo que o cada tarefa que o agente faria viraria um teclas ali que a gente tá falando.

**Aleff Alves Porto:** Ah, eu concordo. Eu acho que até pro revisor fica mais simples também, né?

**Daniel Gonçalves:** Aí, eh, como é que a gente traduz essa ideia num card aqui? Tipo, não precisa ser o título do card que a gente vai criar, mas é mais o direcional que a gente tem pensado aqui.

**Manoel Jose De Freitas Neto:** O título do quadro. do car vai ser fogo,

**Daniel Gonçalves:** Não, não precisa ser título.

**Manoel Jose De Freitas Neto:** velho.

**Daniel Gonçalves:** Pode ser o que você falou, como é que a gente escreve isso aqui, né? para a ideia, a

**Manoel Jose De Freitas Neto:** Eh, não criar eh criar tarefas modular

**Daniel Gonçalves:** solução

**Manoel Jose De Freitas Neto:** modularizadas, criar tarefas autocidas e caso a tarefa ser um PR, né, com stack de cada tarefa ser um PR empilhado, né?

  
  

### **00:52:50**

  

**Daniel Gonçalves:** aqui. Tarefa que a gente fala é tarefa do gira ou não necessariamente? É uma tarefa.

**Manoel Jose De Freitas Neto:** Cara, não necessariamente, tá?

**Daniel Gonçalves:** F.

**Manoel Jose De Freitas Neto:** Porque e isso aí vai ser bom, seria bom a gente começar a entender até pra gente falar pro pro que a gente vai precisar fazer isso lá quando pro quando a gente tiver olhando, falando o que é uma tarefa do gira e o que é uma tarefa realizada vindo de um plano, sabe? Por enquanto coloca tarefa vinda de um plano. Pronto. Isso vai ser, acho que dá certo.

**Aleff Alves Porto:** É, talvez até dá para tem a própria instrução das das tarefas que ele separar ali, ele separar ela em grupos e esses grupos serem prs, né? Tipo, eu acho que a LLM tem essa inteligência ali de separar isso.

**Daniel Gonçalves:** Uhum. Tá. Eh, boa. Acho que já gerou uma ideia boa. Eh, esses aqui eles estão alinhados, é isso. Melhorar a gestão de documentação do Harnes. Hoje o contexto dele acaba ficando defasado com a evolução da aplicação. criarmos skills de discovery para serem utilizados por outras pessoas além de deles, pianos, cles e afins.

  
  

### **00:54:18**

  

**Manoel Jose De Freitas Neto:** Cara,

**Evandro Chimatti de Camargo:** M.

**Manoel Jose De Freitas Neto:** eu eles não tão alinhados, mas eu queri essas duas. Se eu pudesse falar primeiro ali a da SK, eh, eu vejo hoje muita gente utilizando a IA, os PMS, a L e assim por diante, só que eles usam muito no freeform ou usam alguma coisa do tipo, principalmente usam com e a gente, eu tenho visto que a gente tem focado muito nos debs, eu acho eles são maravilhosos, bastante, só que o squad ele não funciona só de debits, não existe só deve no squad. E aí eu já vi eh PMS tem já vi PMs com acesso ao GIT para fazer relatório. Já vi tênis até abrir PR e já vi ensinando o que é o o que ensinando o contexto para uma pro co do mesmo jeito que eu vi a eles fazendo milhões de coisas aqui. E eu sigo na proposta de que quando a gente olha pro upstam ali, a gente tem um a gente tem o spike e vai e vai seguindo a linha do do que a gente já

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** conhece. Só que eu vejo que antes do spike, até mesmo antes de qualquer refinamento, vem um trabalho que ninguém ninguém ninguém fala que é um trabalho de descover, de um trabalho de mapear o que tá acontecendo, que não não necessariamente é um spike, porque o spike precisa ter a regrinha definida de tanto tempo, precisa ter a regrinha definida de de várias coisas.

  
  

### **00:55:53**

  

**Manoel Jose De Freitas Neto:** E aí quando eu penso nisso, quando eu penso no trabalho de um de um PM, por exemplo, eu vejo que o PM ele vai querer fazer como se fosse um mapa de entendimento do de um determinado problema, de uma determinada fitness, sabe? Então eu acho que a gente podia começar a atacar essas determinadas coisas também, esses determinados problemas. a gente conseguiria ter ter um avanço no no le no uso da do harness, que foi muito parecido com o que a gente fez no design system. Hoje hoje os PM já utilizam a a o plugin do design system para criar coisas lá dentro, criar protótipos e e até mesmo e relatórios e os PM

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** por tem PM fazendo coisa bacana para caramba. Então assim, e é muito nessa linha, sabe? Eu vejo que a gente tem uma oportunidade ali de agregar todo mundo, toda a squad e não só os dev, tá?

**Aurelio Saraiva:** Yeah.

**Daniel Gonçalves:** Não faz sentido. Eh, de fato o nosso foco ali tava bem dev,

**Evandro Chimatti de Camargo:** Olha,

**Daniel Gonçalves:** downstream, código, implementação, mas eu eu acho que eventualmente mesmo a gente pode expandir essa adoção, esse uso para outras personas ali, né, que trabalham dentro do squad.

  
  

### **00:57:16**

  

**Evandro Chimatti de Camargo:** posso fazer aqui Não é preciso.

**Daniel Gonçalves:** E essa aqui gestão de documentação, eh,

**Manoel Jose De Freitas Neto:** Sei foi o que eu coloquei também, tá? Eh,

**Daniel Gonçalves:** Eh

**Manoel Jose De Freitas Neto:** eu acho que a gente tem um AI context lá, que ele cara é legal para caramba, mas depois que eu comecei a usar ele, eu vi que o que várias funcionalidades elas não são atualizadas dentro do AI Compic defasada. Isso está acontecendo em diversos lugares. Tem Cloud MD que tá defasado para caramba, tem agente MD que tá defasado para caramba. Eh, eu já vi até o maluco que criou o cloud code falando para deletar o cloud MD de 6 meses. Mas enfim, eh, hoje a gente não tem um padrão de documentação também dentro das eh, e tem hoje hoje hoje existem documentações que estão sendo criadas, tem padrões de documentação criar que estão sendo criadas muito para que a muito voltadas para Iá. Eh, e aí um exemplo disso é o Ar 42, que ele já existia há muito tempo. Ele é um padrão criado na Alemanha que tem exatamente oito sessões de falando exatamente como funciona a aplicação, rantas, eh, decisões de negócio e afins.

  
  

### **00:58:46**

  

**Manoel Jose De Freitas Neto:** E quando eu uso, eu, eu apliquei isso no em servicing, por exemplo, e quando eu uso quando eu uso o hard servicing, não faço ideia do por ainda, mas ele quer atualizar a documentação. Ele prefere atualizar esse padrão do que atualizar do que se atualizar. Mas isso mas isso também tá ali no agd de do do tá tem referências do dessa documentação dentro do agente CMD de service. Pode ser isso. Mas enfim, a questão é hoje a gente faz toda, a gente tem hoje a gente tem hoje, na minha visão, a gente tem um problema de de gestão de documentação do próprio hardware e ele fica desatualizado. Quando eu fui fazer, quando eu fui fazer algumas spikes, ele se perdeu um pouco porque a própria, eu vi que a documentação de algumas aplicações estavam desatualizadas, tá?

**Daniel Gonçalves:** Uhum. Mas aí como é que seria? Tipo, é porque eu tenho lido sobre esse esse ponto e ainda não há um consenso, parece, por exemplo, e existe a documentação o EA context da de uma aplicação ali, eh, sei lá, dar um exemplo aqui, o T Flexborder, que tá faz integração communication ali com o vendor da Til. Eh, aí surge uma especificação nova, um uma história de usuário ali que às vezes vai alterar o comportamento daquela aplicação, né, tipo, vai incrementar uma feitature, fazer uma integração diferente, sei lá.

  
  

### **01:00:27**

  

**Daniel Gonçalves:** Aí nesse momento, né, tipo, ah, foi implementado, validou, OK, aí isso aqui agora a aplicação tem essa funcionalidade aqui também. Aí, tipo, atualizaria esse, seria um fluxo desse, tipo, sempre quando incrementar ou remover coisas daquela aplicação, tipo, manter essa documentação autorizada para aquele artefato para saber o que que é, qual que é o estado atual daquela daquela aplicação, por exemplo.

**Manoel Jose De Freitas Neto:** É, eu acredito que seria nessa linha, mas eu acho que a gente deveria ter um seguir um padrão de de documentação também a gente já tem, mas eu eu depois eu queria mostrar para vocês o AR 42 e algum e dois exemplos de de uso que que faz aqui. Não necessariamente precisa ser o AR 82. Por que que eu por que que eu falo disso? Quando eu tô desenvolvendo uma aplicação principalmente de produto, uma das coisas, um dos principais problemas é a gestão de documentação daquela aplicação. Eh, como eu resolvia isso daí sem a sem colocando a a criação e atualização da documentação eh dentro da esteira de desenvolvimento, certo? Isso, isso fazia com que os devs atualizassem a documentação, porque virava o don o dod do daquela funcionalidade, sabe?

  
  

### **01:01:57**

  

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** E remover código morto também. Eh, não coloquei aí, mas a gente também não remove código morto aqui. Isso faz com que a a IA se perca também. Mas o, a questão que eu quero trazer aqui é que a gente precisa ser mais determinístico nessas nessa questão, sabe? Tanto ali do das tarefas, quanto aqui do padrão de documentação. Se a gente força um padrão para eles dizendo isso daqui é isso daqui, essa pasta, essa pastaqui, essa pasta, essa é isso daqui, ela vai ela vai atuar melhor e ela vai atualizar melhor, sabe?

**Daniel Gonçalves:** Uhum. Não faz sentido. Eh, também traz agilidade aqui pro time, né? se eh se essa documentação tá atualizada, a IA implementa a coisa certa mais facilmente. Boa. Eh, aqui eu acho que é um conjunto de ideias que eu não acho que dá para colocar tudo no Não vai ser só uma ideia, mas é um cluster eh compartilhado aqui, né? Eh, humano só revisa se a já aprovou e não tem apontamento no modelo agente que ainda faz sentido o segundo aprovador humano para todos os casos. Pergunta: habilitar automerg em projeto de tier baixo e deixar o fluxo seguir automaticamente após revisão de agente.

  
  

### **01:03:39**

  

**Daniel Gonçalves:** Eh, acho que aqui deve ser tira alto, né? Porque o da Creditas é invertido, né? tira mais alto é menos crítico. Imaginar a revisão de código assistida para aplicações que ainda precisam de view humano. Querem comentar alguns pontos aqui?

**Aurelio Saraiva:** É, esse aí foi, eu coloquei a maioria deles aí. Eh, tipo, a gente precisa assim, as reclamações que eu tenho visto de muita gente é que, cara, cada vez tem mais perra para revisar, né? E as pessoas estão cansadas de revisar pernas, tá? É. Eh, cansado de revisar PR. Cada vez tem mais agentes de revisão também, né? Tipo, tem Copality, Gemini, Cer Habit e várias aí, né? Eh, e aí cada um deles faz um monte de apontamento. Aí tem um apontamento também de segurança também em cima do código, né? Eh, o feedback lopar per tá tá bem cansativo, né? porque tá bem poluído ali, né? Então, o que que eu imagino aqui que a gente poderia fazer para melhorar, né? É criar mecanismos, né, que a gente colocando um agente de revisão, a gente tem define o nosso quality gate aí, né?

  
  

### **01:05:04**

  

**Aurelio Saraiva:** E o humano só entra no loop quando a IA já provou per, tá?

**Daniel Gonçalves:** Mas isso para todos os tiers ou dependendo da aplicação ainda vai precisar de

**Aurelio Saraiva:** Eh, não, não, não. Tô toda ainda,

**Daniel Gonçalves:** um

**Aurelio Saraiva:** nesse caso, ainda não tô ainda nem considerando que não vai ter aplicação humana, tá?

**Daniel Gonçalves:** hum

**Aurelio Saraiva:** Vamos separar assim, tipo, em que momento que o humano entra para revisar,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** tá? Independente do tier, tá? Então assim, eh, independente do Tia, ele só entra para revisar se o agente já aprovou, porque isso reduz carga cognitiva de ter que o deve ir lá eh revisar algo que ainda tá com problema, que o agente vai revisar, que vai fazer um apontamento, né? Então, se o agente revisou, aí o humano consegue revisar. Ou seja, teoricamente ele não precisa analisar tantas coisas de código, ele tá analisando muito mais eh funcionalidade. p\*\*\*, será que o end point faz realmente o que deveria fazer? Que isso talvez a IA nem sempre vai conseguir eh vai conseguir pegar, né, quando eu tiver trabalhando com feature, tá?

  
  

### **01:06:10**

  

**Aurelio Saraiva:** Eh, então ele vai fazer uma revisão muito mais concentual, né, e não tão no código, né? Só que para isso funcionar, né, a gente ter que ter um modelo de a revisando código, né, estabelecido, que cria esse baseline aí, né? Eh, e não só isso, né, mas eu preciso de um segundo agente trabalhando em conjunto com agente de IA para poder aplicar as alterações. Ou seja, não adianta só a IA ir lá apontar 20 alterações de correções de código, né? E eu deve ainda ter que manualmente eh resolver cada uma delas. E é isso é isso que cansa, sabe? Eu entro no PR para revisar e tem um monstro apontamento. Aí eu volto pro código. Aí agora eu tenho que voltar e revisar novamente, né? E fica nesse loop e vai e volta, vai e volta até o agente da finalizar e dar um approf, né? Então dá pra gente pensar numa forma de ter um um loop de resposta, né? e automaticamente, né, eh, até que a IA aprove, né, em si, hum, né? Ou seja, quando chegar a rua mano para revisar, ele não tem mais apontamentos para serem resolvidos, né?

  
  

### **01:07:27**

  

**Daniel Gonçalves:** É isso aí, tá ligado, né?

**Manoel Jose De Freitas Neto:** Eh, pô, eu eu falei falei disso daqui, acho que a gente falou sobre isso daqui na sexta, velho. E eu uso esse fluxo aqui para caramba, sabe? Eh, eu tô exatamente, inclusive nesse momento, eu tô com monitor, um monitor aqui para provar os terra de design. Desde sexta-feira ele tá rodando aqui. Vida que segue a vida dele.

**Aurelio Saraiva:** Mhm.

**Manoel Jose De Freitas Neto:** Mas eu con mano, eu concordo super. Eu gosto para caramba disso daí. É por isso que eu é por isso que eu falo que o autofixo ali, ele tem que a gente tem que evoluir ele para ele ser ele parar de ser ababar do de PR, ele para ele, para ele, para ele ser ser babado do PR, sabe? Eh, mas eu acho que a gente devia fazer algo, alguma coisa mais maior do que isso daí, certo? Eh, foi o foi o dois e foi dois. Eu tô vendo aí uma um um grande avanço no mercado de de várias de várias bibliotecas fazendo o seu fazendo uma fábrica de software de agentes que eu já mandei ali no canal para pra gente dar uma olhada.

  
  

### **01:08:43**

  

**Manoel Jose De Freitas Neto:** O a Versel fez isso, a o Astro fez isso, tem algumas outras que eu não tô lembrando, mas eles fizeram um bote de tri exatamente isso, triagem. Eh, a triagem, o fix e o e abrir o pé. Tudo isso é separado em subagentes para que seja para que seja o para que eu tenha um contexto separado e tenha um supervisor na frente, certo?

**Aurelio Saraiva:** Tá. Eh, não ia comentar sobre isso aí. Eu ia comentar sobre o que você tinha comentado sobre o autofix ali, tá? Eh, minha opinião que assim, esses autofix aí, tanto do Code Rabbit quanto do eh como é que é o nome? Já até esqueci. É X. Vamos dar o vamos dar o nome aí para bonitinho para dar

**Manoel Jose De Freitas Neto:** Não, mas o X não tem,

**Aurelio Saraiva:** chique.

**Manoel Jose De Freitas Neto:** tá?

**Evandro Chimatti de Camargo:** Cara,

**Aurelio Saraiva:** Não, não,

**Evandro Chimatti de Camargo:** é assim mais fácil que isso.

**Manoel Jose De Freitas Neto:** Quem tem é o Code R e o Har.

**Aurelio Saraiva:** ele tem, ele não tem. Ah, eu achei que tinha alguma coisa aí.

  
  

### **01:09:47**

  

**Aurelio Saraiva:** Eh, eles são horríveis, tá? Esses autofix aí, tá? Porque eles não assim eles eles fazem um commit, né? Eh, só que eles não rodam teste, não roda o lint e aí o acontece, quebra quebra a lin do PR e o humano tem que lá e revisar,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** tá? Eh, então, eh, tem que ter um modelo de eh de aplicar as correções, dar respostas, né, e resolver os problemas eh dinamicamente, tá? Eh, isso eu tenho funcionando, por exemplo, no agente autônomo ali, tá? ele ele ele interage com os comentários dos revisores, ele responde se fizer sentido, né? Eh, aplica a correção, garante que o teste e o link da aplicação rode antes de fazer o commit do processo, tá? Então, eh, eu acho que tem que ter modelos nesse sentido, tá? Eh, o outfix, né? Ele ter que ser algum tipo de ambiente, algum tipo de estrutura que eu consiga eh rodar a aplicação para rodar o todos o os mecanismos de de quality gate corretamente, né? E não só aplicar a a correção, né?

  
  

### **01:11:01**

  

**Manoel Jose De Freitas Neto:** Então, mas aí o ô eu acho que a gente antes de criar um um agente autônomo para isso, a gente podia começar pequeno criando a o outfix que eu tô falando. É, é o skill que é um agente que a gente tem no rá ali que o o Aleff é ampliado. Eh, eu acho que a gente podia começar avançando avançando nisso daqui, dando essa visão pro pro pessoal que usa o Harness para que a gente não faça que nem o que aconteceu da gente ter ligado o que em todos os lugares e todo mundo ficar surpreso o que era aquilo, sabe? Eh, acho que a gente porque aí é é a gente gera muito, a gente com isso a gente poderia fazer em duas etapas. uma para primeiro provar o que tá o que tá acontecendo, provar o que tem que ser feito. Eu sei que a gente já sabe, mas aí dá essa dá essa visibilidade para para quem utiliza o Hars. Enquanto isso, a gente começa a preparar uma aplicação que faz exatamente isso, porque se a gente começa, se a gente faz alguma coisa, já coloca para funcionar em todo mundo, eh, pô, o pessoal vai ficar meio surpreso, vai ficar sem entender o que tá acontecendo, sabe?

  
  

### **01:12:19**

  

**Manoel Jose De Freitas Neto:** Eh, por isso que eu acho que vale a pena a gente primeiro criar uma skill de babá de PR mesmo. Ó, com esse vocês usando essa skill aqui, você ela vai fazer isso, fazer aquilo, fazer aquilo outro e vai ficar observando. E aí estamos pensando em evoluir para tal coisa, para este modelo.

**Aurelio Saraiva:** Então, mas o o a gente não precisa liberar para todo mundo, tá? A gente testa gradativamente, né? Mas é eh só que é assim, eu acho para mim esse tipo de coisa não vale não vale a pena evoluir no harness, tá? Eh, eu acho que a gente tem que sair um pouco da, a gente tá muito fechado na casinha aqui do Harness, tá em cima do Cloud Code, né? Eh, cara, e a gente tá se fechando dentro de um dentro de um fornecedor, tá? Eu acho que a gente tem que olhar um pouquinho mais mais adiante aí, tá? Em outras soluções,

**Manoel Jose De Freitas Neto:** Eu

**Aurelio Saraiva:** tá? Eh, para fazer as skill, fazer os processos fora dele, tá? Porque o harness, né, ele tá dentro de um processo que, cara, ele roda manualmente na máquina das pessoas.

  
  

### **01:13:24**

  

**Aurelio Saraiva:** Eu quero que a máquina, que o negócio rode desligado, né? Então a gente tem que começar olhar para um pro modelo,

**Manoel Jose De Freitas Neto:** bo, eu brigo com Evandro de medo.

**Aurelio Saraiva:** né? Eh, e assim e de certa forma, tá, a gente pode testar assim realmente em projetos menores, não não vale a pena ligar para todo mundo, né? Eh, assim, eu tenho funcionando esse fluxo já, tá? Esse fluxo já tá funcionando, por exemplo, no no loop de agente ali,

**Manoel Jose De Freitas Neto:** É aquele agente lá,

**Aurelio Saraiva:** né? E aí é é ele tá configurado para interagir com o comentário do Code Rabbit,

**Manoel Jose De Freitas Neto:** né?

**Aurelio Saraiva:** né? E os níveis de aprovações dele, tá? Então ele já consegue fazer esse loop automaticamente, rodar o teste de aplicação, rodar o link e só comitar quando passa o processo, né? Então, eh eh já tem algumas coisas pra gente dar uma a uma explorada e comentar, né? Mas e eu queria trazer essa mensagem aqui, eu acho que a gente tem que sair um pouquinho do harness, né?

  
  

### **01:14:17**

  

**Aurelio Saraiva:** Que o harness tá muito no processo manual aqui, né? Eu preciso, a gente precisa tirar o o mando do processo. Para tirar o mando do processo, eu não vou usar o cloud code local.

**Daniel Gonçalves:** Com certeza.

**Evandro Chimatti de Camargo:** Eh, só uma coisa falando especificamente de provedor de cloud code, gente, eh, ainda que a gente cancele canropica amanhã, a gente vai continuar usando o cloud code por um tempo, tá? independente e com qualquer provedor que seja que tiver pilot, open gmai, o que for,

**Daniel Gonçalves:** อ

**Evandro Chimatti de Camargo:** basicamente tendo um point comparable, pode continuar usando o cloud code sendo Не.

**Manoel Jose De Freitas Neto:** Mas eh eu eu concordo com tudo com com tudo que você falou, Aurelio eu sou eu falo muito sobre isso daqui que a gente tem que ser mais autônomo mesmo. Só que a só que eu acho que o o time os desenvolvedores, eles já tão muito acostumados com R. E eu acho que a gente fazer uma skill e explicar esse processo para eles não inviabiliza a gente continuar a fazer evolução. Foi o que eu falei da gente fazer seguir duas linhas separadas, sabe? Eu acho que a gente tem que ter um dois, a gente tem que se trabalhar em dois, em dois, em dois, em duas áreas aqui.

  
  

### **01:15:43**

  

**Manoel Jose De Freitas Neto:** Uma que é catequisar o uso da IA pro pessoal e explicar isso. E, mano, tirando tirando a gente aqui, eu não conheço ninguém que faz o esse processo de de tipo criar um monitor que faz aí que a que o cloud coach resolve, a gente resolve sozinho o P. Não, não conheço ninguém além, não conheço ninguém além da gente pode consegue fazer isso aqui. Eh, tomara que eu esteja muito errado.

**Daniel Gonçalves:** Ne.

**Manoel Jose De Freitas Neto:** E aí ela e aí fazendo, fazendo isso, a gente a gente catequina todo mundo para dizer: "Olha, isso daqui é o que a gente tá querendo, é o que tá querendo, é o que estamos evoluindo."

**Aurelio Saraiva:** Não se, cara, faz faz sentido, né? Eu acho que é só uma questão de de priorização aqui, tá? Até eu acho que pro Daniel também aí, tá, Daniel? Porque assim,

**Daniel Gonçalves:** Sì.

**Aurelio Saraiva:** eu acho que a gente tem que inverter a ordem de prioridade, tá, em cima da das ações que a gente faz, cara. Eh, que é a gente tá tentando aquela vez otimizar o trabalho do humano. Cara, eu não quero humano, eu não quero.

  
  

### **01:16:48**

  

**Aurelio Saraiva:** Assim, claro, a gente quer, vai ter humano ali, mas assim, eh, eu acho que a gente tem que botar mais esforço, né? E como tirar o humano da jogada, sabe? Eh, porque senão a gente vai tentar sempre otimizar o trabalho do ali, quantos PR o o dev consegue, quantos PR mais kill para poder otimizar ali o trabalho do dia a dia dinheiro deve.

**Daniel Gonçalves:** อ

**Aurelio Saraiva:** Vamos otimizar o harnet assim, cara, não, como é que eu faço? Como é que eu coloco mais gás, né, cba de processo que eu eh eu não dependa da da das pessoas, né? Eh, e aí a gente dá para dividir o foco aqui assim do do da frente, né? Mas eu acho que a gente deveria ter pelo menos uns 60, 70%, né, focado, né? em coisas realmente autônomas, né? Que eu eu não tô pensando em melhorar a vida do dev, eu não tô pensando em como eh evangelizar, eu não tô pensando em como educar o dev, né?

**Daniel Gonçalves:** Sim, é isso. É a estratégia eh não

**Aurelio Saraiva:** Desculpa aí,

**Daniel Gonçalves:** imediata,

  
  

### **01:17:47**

  

**Aurelio Saraiva:** não é? Não é bem isso não,

**Daniel Gonçalves:** não é?

**Aurelio Saraiva:** A

**Daniel Gonçalves:** Acho que não é tipo, talvez Q3 ou talvez Q4, mas é a estratégia tipo desse ponto de Ai loops de sem intervenção humana mesmo, né? Tipo, a gente não olhar o, tipo, o loop não deve ter o mano, né? Tipo, acho que é esse que é o ponto, né? Tipo, independente da fase ali, a gente não deve ter um um mano para cheercar alguma coisa.É, né? Tipo, eh, eh, faz sentido essa provocação. Eh, eu tinha colocado esse cara aqui, eh, é porque eu, mas eu acho que já cai por terra o que a gente tinha falado ali. É porque se a gente olha o Code Rabbit, por exemplo, numa aplicação tier zer, tier 1 ali, que é são as mais críticas, eh, por exemplo, eu fiz um PR, aí o Code Rapt ele faz o primeiro revisor ali, né? E o quando necessariamente uma aplicação precisa de um segundo revisor humano aí, tipo Alif, Aurélio, Manu, Evando, cada um vai ter sua forma de revisar código, né? Tipo, é meio subjetivo ali. Acho que tem algum uma algo comum entre todos, mas acho que cada um pode olhar um ponto, olhar de alguma forma.

  
  

### **01:19:09**

  

**Daniel Gonçalves:** Eu penso se seria o Code Rabbit ou alguma outra coisa pra gente instrumentar essa revisão de código mais fácil ali, tipo, eh, caiu num ponto que eu, pessoa, humano, vou ter que revisar de fato um código ali. Como que eu agilizo esse processo, né? Tipo, seria pelo Code Rabbit, seria outra ferramenta ou não? Eu tô viajando total aqui porque a impressão que dá que beleza, se caiu pro humano, como é que esse humano revisa rápido, sabe?

**Aurelio Saraiva:** é que se cai pulmando, ele deveria revisar eh conceitualmente a funcionalidade e o que tá sendo entregue e não o código. É, eu acho que aí que tá, porque conceitualmente e a gente consegue entrar num acordo com todo mundo deve

**Evandro Chimatti de Camargo:** M.

**Aurelio Saraiva:** código dificilmente. Então, a gente pode dizer que olha, se a Ia revisou o código, ela já aprovou, eh, ninguém deveria ser tão cri cri com revisão de código, né, cada um com seu estilo, né?

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** a função, a sua função era eh revisar conceitualmente, né, a se o que tá sendo proposto no PR faz sentido, né, para ser para ser enviado, né, dado alguma funcionalidade, dá algum cenário crítico,

**Daniel Gonçalves:** Então imagino que seria mais essa fase de QA ali,

  
  

### **01:20:28**

  

**Aurelio Saraiva:** né?

**Evandro Chimatti de Camargo:** อ

**Daniel Gonçalves:** né? Tipo, beleza? Aí a implementou, deixa eu conferir se essa funcionalidade, essa tela, essa essa PI tá funcional, né? Ele não vai revisar o código em si. Sim, o a entrega de fato, né?

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** É, faz sentido porque revisar código aí cai na naquele problema que a gente vem falando aqui, né, também. Se eu for começar a contestar o que que a IA tá implementando, então não faz sentido, né? Deixa eu ver. Boa. Aí vindo para esse cara aqui,

**Aurelio Saraiva:** Aí

**Daniel Gonçalves:** eh, fase de que é agêntico, objetivo é ter evidência que a fit funcionou em ambiente em staging e merge para staging automático após approv dos bots. Acho que tá ligado aqui também, né? Mas eh eu gosto dessas ideias aqui.

**Aurelio Saraiva:** Tá? Eh, só um detalhe é que a gente não existe merge para ambiente de stage, tá? Não deve. Eh, a gente tá eliminando esse se se algum projeto ainda tem, tá morrendo, tá? Stage e a stage a gente tá bloqueando, a gente vai bloquear, tá?

  
  

### **01:21:53**

  

**Aurelio Saraiva:** Ainda não tá bloqueado, mas eh a gente não deveria permitir com que o dev subisse peres e stage para fazer teste em sim ambiente de preview isolado, né? Então isso meio que começa a invalidar alguns cenários, alguns cenários aí, tá? Com relação a isso. O o bot, né, no caso, o agente, ele conseguiria fazer o deploy no ambiente de preview, testar aquela funcionalidade a nível de API, né? Eh, mas ele não conseguiria testar uma funcionalidade de ponta a ponta, tá? A gente tá caminhando para esse cenário aí, tá? para ele testar um ambiente ponta a ponta, precisaria de aprovações humanas e eh para poder eh deixar o momento de stage instável, né?

**Aleff Alves Porto:** Mas o preview ele não vai ser similar ao stage, não.

**Aurelio Saraiva:** É, o preview é assim, vamos supor, tá? Eu fiz um PR in person, low application, coisas assim, eu consigo testar a funcionalidade do a nível de IPI, tá? Mas ah, eu preciso testar eh eh testar que o botão na tela lá atualizou o dado em em persa, cara. Cada um com o seu contexto, né?

  
  

### **01:23:18**

  

**Aurelio Saraiva:** Ou seja, eu tenho que fazer o merge primeiro. Se eu fiz uma, eu tenho um PR no no frontend e um PR no em perso, por exemplo, né? Eu eu faço PR de person, faço outros testes em ambiente de preview, mando isso paraa produção, né? Então lá no outro PR lá de frontend, lá eu deveria subir o ambiente de preview e aí sim eu fazer o teste do que foi testado. Então assim, os testes acabam tendo que ser mais eh isolados e coordenados, né? Então eh entregas que dependem de vários serviços, né? eh fica um pouco mais complexo para agente conseguir testar de ponto a ponto. Ele tem que ser avisado em cada momento e quando que ele pode fazer cada teste, porque eu preciso fazer os merges antes, né?

**Aleff Alves Porto:** Entendi. Então, teria que ser mais voltado a integração mesmo, né? Testes de integração mesmo do projeto em si, né?

**Aurelio Saraiva:** do projeto.

**Daniel Gonçalves:** A gente poderia colocar aqui,

**Aleff Alves Porto:** Entendi.

**Daniel Gonçalves:** Al, em vez de staging colocar view, que eu acho que é parte do que você sugeriu, né?

**Aleff Alves Porto:** Sim.

  
  

### **01:24:28**

  

**Aurelio Saraiva:** Sim.

**Aleff Alves Porto:** É, sim, mas faz um pouco de diferença. Eu acho que a ideia aí era ter um ambiente de stage mesmo,

**Daniel Gonçalves:** Imagino.

**Aleff Alves Porto:** que, por exemplo, ah, eu mexi na PI, mas eu vou logar ali em stage e ver o realmente o funcional como cliente, vê um log, sei lá, que isso é costume a gente fazer isso em algumas features, algumas, mas como a gente não vai focar tanto nesse ambiente, a gente teria que focar mais em testes mesmo, né, de endi. Eh,

**Aurelio Saraiva:** Угуm.

**Aleff Alves Porto:** e isso tem no mercado, tipo, pelo que eu tava olhando, tipo, a galera vê a feiture do PR ali e a ideia do do agente ali é entender se o que mudou, os testes estão sendo cobertos e gerar sugestões, sabe? Acho que muda o foco um pouco.

**Manoel Jose De Freitas Neto:** Mas isso aí começa a a casar muito com a ideia do da gente criar um um agente loop autônomo, sabe? Que é muito sobre aquilo lá que eu tava falando da da fábrica de software e tudo mais. Eu penso assim, eh, eu vou ter um agente, eu vou ter uma aplicação, o que for, que ela vai saber uma funcionalidade.

  
  

### **01:25:55**

  

**Manoel Jose De Freitas Neto:** Essa funcionalidade, os times person e sei lá, collections precisam precisam estar em conjunto. Eu tenho um agente que sabe que sabe disso, sabe dessa spec, digamos assim, mais global e eu tenho um agenteiro, uma agente umit hub, ele vai conseguir saber. E aí é claro que tô falando disso, mas isso é difícil para trá de fazer, mas ele vai conseguir fazer que ele vai conseguir saber que para aquela funcionalidade específica eu vou precisar dessas três prints envolvidas e ele vai conseguir manter, sabe? Porque no fim das contas é tudo reto.

**Aurelio Saraiva:** Não de é desenvolver sim,

**Manoel Jose De Freitas Neto:** Não.

**Aurelio Saraiva:** tá, Manuel? desenvolver. Sim, mas o processo é mais complexo que isso, né? Porque eu tenho eu tenho várias aplicações de tiar diferente, tá? Envolvidas. Eh, por exemplo, personal, cara, é uma aplicação tier um, tá? Eh, nunca que o o o tot por si só, ele vai aprovar e revisar e fazer o merge de um pern.

**Manoel Jose De Freitas Neto:** Não,

**Aurelio Saraiva:** Então assim,

**Manoel Jose De Freitas Neto:** mas eu não tô falando nem isso.

  
  

### **01:27:05**

  

**Manoel Jose De Freitas Neto:** Eu tô falando da questão do preview, tá?

**Aurelio Saraiva:** ah, tá,

**Manoel Jose De Freitas Neto:** do do teste e do teste

**Aurelio Saraiva:** não, beleza, não, eu consigo fazer um eu consigo fazer uma bed preview, né? Mas aí é eh ele vai abrir, por exemplo, três pergs,

**Manoel Jose De Freitas Neto:** teste.

**Aurelio Saraiva:** né, um em cada projeto e cada um deles vai ter que testar isolado. Em nenhum momento ele vai conseguir testar eh em que momento, né, o agente, né, olhando por esse loop de eh de QA, né, ele vai testar a funcionalidade completa, tá? Eh, então ele vai ter que ter algum tipo de processo fora, tá? Que é assim,

**Manoel Jose De Freitas Neto:** Eli,

**Aurelio Saraiva:** quando todos os peres foram mergiado, aí ele consegue fazer algum teste no momento de stage para garantir que tá funcionando ali. Mas assim, ele só consegue dizer se dão OK ou não, né? Ele não consegue voltar, né, nesse caso, para ficar indo e voltando, fazendo merge até resolver o processo.

**Manoel Jose De Freitas Neto:** não, não, isso, isso. Sim, não penso, não penso nem que isso deveria ser feito, não.

  
  

### **01:27:57**

  

**Manoel Jose De Freitas Neto:** Mas eu penso que ele deveria ter,

**Aurelio Saraiva:** Isso.

**Manoel Jose De Freitas Neto:** ele deveria conseguir saber qual a referência de cada preview e ele deveria mudar a mudar o ali paliativamente o as URL para cada previ

**Aurelio Saraiva:** Mudar o RL para carrevu. Como

**Manoel Jose De Freitas Neto:** não mudar o URL,

**Aurelio Saraiva:** assim?

**Manoel Jose De Freitas Neto:** mas sabendo saber apontar que que o o preview se eu tô em lontar pro preview de serviço, sabe? de

**Daniel Gonçalves:** Mas Vi é um ambiente efêmero,

**Manoel Jose De Freitas Neto:** persone,

**Daniel Gonçalves:** não é? Tipo, ele só nasce para testar aquilo ali, depois ele cai, né?

**Aurelio Saraiva:** Sim, ele nasce ele para testar que ele perre dura três dias no máximo.

**Daniel Gonçalves:** Oh.

**Manoel Jose De Freitas Neto:** mas mesmo assim isso,

**Aurelio Saraiva:** M.

**Manoel Jose De Freitas Neto:** isso daí já se eu se eu conseguir fazer com que ele saiba o preview de cada um, eu posso testar no mesmo dia. Seria ruim se ele durasse uma hora, mas disso daí ele consegue,

**Daniel Gonçalves:** Ah, tá. Eu tô implementando uma feature que depende de duas outras aplicações.

**Manoel Jose De Freitas Neto:** pô.

  
  

### **01:29:03**

  

**Daniel Gonçalves:** Aí, tipo, na hora que eu subir o preview dessa, eu subo um preview das outras duas para eu validar. Aí seria tipo um semista,

**Manoel Jose De Freitas Neto:** Não seria exatamente o que a gente tá falando agora do preview,

**Daniel Gonçalves:** Ку.

**Manoel Jose De Freitas Neto:** né? Só que tendo as referências de cada preview, sabe?

**Aurelio Saraiva:** Hum. Tá falando que um preview conectado no outro preview.

**Manoel Jose De Freitas Neto:** Exatamente.

**Aurelio Saraiva:** Ah, pode, pode. É, se não sei como vai coordenar esse negócio aí no Parece

**Manoel Jose De Freitas Neto:** Eu falei,

**Aurelio Saraiva:** bem.

**Manoel Jose De Freitas Neto:** por isso que eu falei, falar é fácil, fazer é difícil,

**Aurelio Saraiva:** É,

**Manoel Jose De Freitas Neto:** mas a gente tá indo aqui no no no autônomo, velho. Tá,

**Aurelio Saraiva:** não.

**Manoel Jose De Freitas Neto:** tá, tá ficando

**Aurelio Saraiva:** M.

**Daniel Gonçalves:** Só colocando a ideia.

**Aleff Alves Porto:** M. Yeah.

**Daniel Gonçalves:** Go. Eh, esse aqui eh, foi você também, Alef, o do Mered Staging, mas é porque eu aí o comentou, né? Acho que já não aqui

  
  

### **01:30:19**

  

**Aleff Alves Porto:** morreu. M.

**Daniel Gonçalves:** não.

**Aurelio Saraiva:** É, não vai ter mergem.

**Daniel Gonçalves:** Uhum. Eh, acho que esse aqui eh foi você,

**Aurelio Saraiva:** ST

**Daniel Gonçalves:** Andro. Acho que tem qualidade do review, né?

**Evandro Chimatti de Camargo:** Sim, fui

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** eu.

**Daniel Gonçalves:** E tem um outro aqui que é a questão do rollback. Eh, eu tô um pouco na dúvida, tipo, eu entendo o problema, mas em que que ele ajudaria na questão do le time da da do PR

**Aurelio Saraiva:** É, ele não eh questão do Robec,

**Daniel Gonçalves:** ali?

**Aurelio Saraiva:** tá assim, por que que a gente não consegue delegar de fato, tá? Eh, um code review para uma IA e fazer com que ela faça merge sozinha, tá? É porque a após o merge ocorre o deploy, tá? E aí para cada para cada PR que eu que eu possiro fazer merge, dependendo da aplicação, o dev por conta própria precisa gastar um tempo dele, parar, fazer o merge, esperar o o deploy acontecer, monitorar o datadog por 10, 15 minutos para verificar se a aplicação não gerou algum problema, né?

  
  

### **01:31:41**

  

**Aurelio Saraiva:** Eh, para se gerou algum problema, ele vai ter que acionar o rollback automaticamente daquela fusionalidade, porque às vezes é um pouco crítica, tá? Então, se a gente tem um processo de haback automático, tá, no ambiente produtivo, é após o merge, né, eh, eu tô monitorando a taxa de erros. Olha, a taxa de erros dessa versão deploiada foi eh, sei lá, 2% acima, 5% acima da do baseline, né? Automaticamente o datalog poderia avisar o núcleo e o núcleo poderia já fazer o hback automaticamente daquela daquele PR e notificar o dev que ele precisa resolver manualmente aquele ambiente, tá? Eh, e isso permite com que a gente tire o a necessidade de ter uma pessoa revisando eh acompanhando o deploy daquela aplicação, tá? Isso dá um pouco mais de segurança pra gente, tá, Daniel? do tipo,

**Daniel Gonçalves:** M.

**Aurelio Saraiva:** eu consigo deixar ir a mandando porque eu sei que se der algum problema ali, né, crítico, né, eh, a gente consegue a a próprio, o própria infraestrutura consegue reverter a alteração antes de escalar um problema maior, né? Vai pegar todos os problemas? Não, não vai pegar.

  
  

### **01:32:58**

  

**Aurelio Saraiva:** tem problema silencios. né, que a gente não vai pegar, mas isso dava dá uma uma segurança maior pra gente, tá?

**Manoel Jose De Freitas Neto:** Pô, eu eu vou avançar nisso daí e falar que hoje já hoje os devs não fazem isso, tá? E seria muito importante que a gente tivesse esse processo automatizado. Quantas vezes eu já eu já peguei mop, já peguei coisa quebrando porque o deb um deb subiu sem saber que precisava subir um PR e aí o datadog tava lá estourando, apitando alerta para tudo que é lado. E eu tive que ir lá consertar porque o o o dev tinha nem tava vendo isso. E eu e a única coisa que eu fiz foi reverter direto no cubanetante e depois reverte o pé.

**Aurelio Saraiva:** Sim, sim. Não, e mas é o ponto é que é é aquela vez tem muito mais perí que tá com eh cara deve ter muito perão. Ou seja, se ele pegar para revisar um PR e acompanhar cada um deles, né, eh no dat dog, né, eh ele não consegue trabalhar e não consegue revisar todos os PR que ele tem que fazer no dia, tá? Então a a gente acaba eh julgando, ah, beleza, essa funcionária não é parece tão crítica, então ok, faço merge, deixa deploiar e eu não vou acompanhar.

  
  

### **01:34:19**

  

**Aurelio Saraiva:** Ah, agora essa aqui, p\*\*\*, essa aqui eu acho que talvez vai ter um impacto maior e aí eu vou acompanhar. Então, acaba sendo o julgamento do dev, tá? Eh, por exemplo, eu mesmo causei incidente na semana passada em longe. Eu fiz o eu fiz o me automaticamente de um PR que o bot aprovou, né? E eu deixei, eu deixei lá e não acompanhei, né? O que que ele tava fazendo? Resolvendo SKL injection. Então, né? Todos os testes passaram, passou tudo, para que que eu vou me preocupar? Aí o que que aconteceu? Deu falha no banco de dados porque inverteu uma uma parte lá da quer lá para resolver o SC injection, né? E começou a fazer fusc banco de dados, né? Ou seja, né? Eh, só que se tivesse o processo de Robck automágico, né? eh teria feito o hback daquela aplicação, me notificado, né? E tá tudo bem, vira segue, né? O problema é que ficou meia hora ali até alguém eh avisar que tava com o banco de dados de longication tinha sido derrubado praticamente, né?

  
  

### **01:35:25**

  

**Aurelio Saraiva:** Eh, então, eh, ocorre isso aí, né? Assim, a gente acaba julgando, olha, não, esse PR não precisa, PR precisa e se eu tiver um processo automático facilita bastante, né,

**Manoel Jose De Freitas Neto:** Mas é isso que eu tô falando. Até antes da I,

**Aurelio Saraiva:** né?

**Manoel Jose De Freitas Neto:** mano, eu pegava isso aí direto.

**Aurelio Saraiva:** Não, já acontecia.

**Manoel Jose De Freitas Neto:** Eu pegava só vai aumentar.

**Aurelio Saraiva:** Só que agora tem muito mais PR, ou seja, quanto mais PR, menos eu vou acompanhar.

**Manoel Jose De Freitas Neto:** Exatamente.

**Daniel Gonçalves:** É isso aqui.

**Aleff Alves Porto:** É, eu acho que o Só falar do parece que o processo aí talvez fazer um Tá, né? Ali deploy, né? Tipo ser padrão ali, só subir 10% da fit.

**Aurelio Saraiva:** É, mas assim, esse não é um problema para ir a factor, tá? Eh, eu acho que isso é um problema que tem que ser delegado para faltex, tá? Então, não necessariamente é daqui. Talvez aqui a gente seja uma o time aqui seja altamente demandante desse tipo de necessidade, né?

  
  

### **01:36:23**

  

**Aurelio Saraiva:** Mas é é com é com falde, tá? Eles estão olhando algumas coisas já. O Rafael tava olhando algumas coisas que eu tinha pedido para ele faz de um tempo, né? Esse tipo de estrutura, né? Então tá no radar deles, né? Mas eu acho que vale o Daniel ter. Esse é um item que deveria estar sempre muito exposto, talvez no nosflin, nos planejamento, de que isso é uma prioridade e isso é uma alimentação da nossa infraestrutura, tá? Para ser sempre norteada, pra gente conseguir priorizar esse tipo de indiação,

**Daniel Gonçalves:** Sim. É tipo,

**Aurelio Saraiva:** tá?

**Daniel Gonçalves:** no que eu tô entendendo, pro AI loop escalar nas aplicações, nos times ali, tipo, isso aqui é um, né? Acho que a gente precisa ter isso bem instrumentado ali para evitar do Sérgio pegar no nosso pescoço ali, a cada subida de bote, de código de

**Aurelio Saraiva:** É assim, tipo, a gente hoje consegue automatizar aí,

**Daniel Gonçalves:** bote.

**Aurelio Saraiva:** tipo, tier e tier 3, né, tier 2. Agora, se a gente quiser automatizar um tier um, cara, o roback é é essencial.

  
  

### **01:37:32**

  

**Aurelio Saraiva:** né?

**Daniel Gonçalves:** Mhm.

**Aurelio Saraiva:** Sem RB não dá para automatizar.

**Daniel Gonçalves:** Sim. Ô Evandro, desse ponto aqui de qualidade da revisão, eu acho que algumas coisas a gente foi conversando, mas você quer adicionar algum ponto, tipo que ou sei lá, alguma

**Evandro Chimatti de Camargo:** Não, eu acho que é uma coisa assim,

**Daniel Gonçalves:** Ah.

**Evandro Chimatti de Camargo:** tem a DR conectado com uma coisa com a outra. para a gente conseguir fazer o processo inteiro liso, beleza? A gente aceitar às vezes uma revisão ruim, né? Um questionável, digo isso de passagem, mas para fazer isso, que nem o Aer comentou, cara, a gente tem que ter um jeito de da mesma maneira que automaticamente a gente foi pra frente, automaticamente a gente volte para trás sem intervenção de um mano, porque senão eu só tô criando, só tô movendo gargalo para outro ponto, né? E de fato eu não tô conseguindo gerar nenhum insumo com isso.

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** E é

**Daniel Gonçalves:** Beleza. Eh, a gente não vai conseguir entrar na no na outra alavanca,

**Evandro Chimatti de Camargo:** isso.

  
  

### **01:38:31**

  

**Daniel Gonçalves:** mas eu acho que tá legal a gente terminar pegar esse restinho de tempo para ver se a gente consegue montar minimamente. Eu sei que estimar coisas é algo sempre muito difícil.

**Manoel Jose De Freitas Neto:** Ô, ô, Dani, mas eu acho que a gente falou de toda alavanca, sabe, mano.

**Daniel Gonçalves:** Pois é, eu acho que tem iniciativa para que ataca todas ali de alguma forma. Eh, a gente não precisa se ater muito, tipo, ah, essa atividade eu gastaria x dias ou x horas ou x semanas, mas eu acho legal a gente fazer um um exercício de estimativa baseado nesse conjunto de coisas que a gente pensou aqui, né? eh, e não num conjunto de coisas que às vezes nem está aqui.

**Evandro Chimatti de Camargo:** Ah.

**Daniel Gonçalves:** Eh, essa matriz é acho que vocês devem conhecer também, né, tipo uma bem básica de impacto e esforço. Eh, seria muito legal se a gente conseguisse encaixar algumas dessas ideias aqui em Quicin, né, que é tipo alto impacto e baixo esforço, mas eu acho que algumas delas ou a maioria delas talvez não seja tão simples assim da gente fazer. Eh, e a gente deveria talvez evitar também essa esse vermelho, né, que é uma atividade que a gente gasta muito tempo para fazer e a gente talvez não enxerga tanto impacto positivo ali. Eh, eu acho que a gente pode pegar essa aqui, curiosamente é a de foundation, né, mas talvez a gente consiga.

  
  

### **01:40:15**

  

**Daniel Gonçalves:** Acho que este mar aqui, exatamente, acho que não é conosco, né? Eh, acho que a gente pode pegar uma, a gente vê onde que ela encaixa. Aí conforme a gente vai pegando outras, aí a gente consegue comparar, né? Tipo, ah, baseada, tipo, a gente colocou essa como queimen, então essa aqui eu acho que vai ser mais difícil e afins. É mais pra gente conseguir pensar ali numa eh numa priorização aqui também no que a gente conversou. Eh, aí essa aqui, né? Criar tarefas vindas de um plano autocontidas e cada tarefa ser um um PR pilhado. Quão difícil vocês acham que é fazer isso aqui?

**Manoel Jose De Freitas Neto:** E eu acho que é um kit, velho. Đão.

**Aleff Alves Porto:** Acho que é só é mais instrução, né? Mas e teste, né?

**Daniel Gonçalves:** É um cuikuim porque, tipo, ela é um impacto baixo e ela eh é um esforço baixo, mas ela tem um impacto alto, tipo, ela vai, vocês entendem que ela é uma boa, gera valor boa. Eh, criarmos skills de discovery para serem utilizados por outras pessoas, além de dev PMS, LS. Aqui depende muito da de qual skill,

**Manoel Jose De Freitas Neto:** M. M.

  
  

### **01:41:46**

  

**Daniel Gonçalves:** né? Tipo, acho que não tem tanto, a não ser que você já tenha alguma ideia, mano, eh, que aí dá pra gente pensar, né? Porque acho que talvez caiba spike,

**Manoel Jose De Freitas Neto:** Eu tenho,

**Daniel Gonçalves:** não sei.

**Manoel Jose De Freitas Neto:** mas por por mim seria um que, mas aí eu vocês sabem disso. Yeah.

**Aleff Alves Porto:** Eh, seriam skills que compartilharíamos ali na com a organização, tipo, a ideia é essa.

**Manoel Jose De Freitas Neto:** Exatamente. Lá naquele lá no para ser usado no coco mesmo, sabe? Yeah.

**Aleff Alves Porto:** Entendi.

**Daniel Gonçalves:** É, eu não tenho tanto domínio aqui para falar se é click in ou quer dizer o esforço, né? Eu acho que a geração de valor pra galera de produto, de design ali, os eu acho que é é bem viável mesmo a gente poder impactar eles agora também.

**Aleff Alves Porto:** É, eu não, a minha dúvida é só tipo se a gente tá olhando ali pro Dm Tren, né, ainda o quão rápido a gente deveria puxar isso, porque isso seria mais pro upstream, né?

**Daniel Gonçalves:** É, esse aqui não impactaria diretamente o lead time ali do do PR, imagino. Você vê que impactaria,

  
  

### **01:43:27**

  

**Manoel Jose De Freitas Neto:** Pô,

**Daniel Gonçalves:** Manu.

**Manoel Jose De Freitas Neto:** não impactaria, não impactaria, mas eu acho que criaria mais, criaria mais, mais história, sabe?

**Daniel Gonçalves:** Uhum. É, tipo, a gente põe quick green, tá difícil falar isso hoje. Eh, mas aí a gente entende se prioriza neste momento,

**Aleff Alves Porto:** M.

**Daniel Gonçalves:** né, tipo agora ou a gente considera os outros pontos aqui e vê se cabe de fazer paralelo, né, tipo dado o tamanho do time e tal, ou a gente prioriza em outro momento. até pôr uma cor diferente aqui. Eh, humano só revisa se a IA aprovou e não tem apontamento.

**Manoel Jose De Freitas Neto:** Í a épica, né?

**Daniel Gonçalves:** E aqui eu acho que vale a gente decidir eh porque só o code

**Aleff Alves Porto:** Concordo.

**Daniel Gonçalves:** rabbit que consegue aprovar hoje, né? tipo GCA, eh, Git e o F.

**Manoel Jose De Freitas Neto:** O aqui M.

**Aleff Alves Porto:** Oxi, pô.

**Daniel Gonçalves:** É, então temos duas ferramentas pra gente poder trabalhar em cima,

**Aleff Alves Porto:** De

**Daniel Gonçalves:** só que isso aqui é fundamental, né? Tipo, acho que pro pro pro lead time ali, esse cara eh

**Aleff Alves Porto:** aqui,

**Daniel Gonçalves:** eh agent loop para resolver

**Aleff Alves Porto:** ó.

  
  

### **01:45:08**

  

**Daniel Gonçalves:** apontamento de agent revisores. É o mesmo patamar aqui.

**Manoel Jose De Freitas Neto:** Acho que mesmo que é mesmo época mesmo patamar.

**Evandro Chimatti de Camargo:** Eu

**Manoel Jose De Freitas Neto:** No.

**Daniel Gonçalves:** Não,

**Aleff Alves Porto:** Tá. Hum.

**Daniel Gonçalves:** tipo, é a mesma, vai tá dentro do mesmo époco ou ele são entregáveis diferentes? Escutou na vida.

**Evandro Chimatti de Camargo:** acho que são diferentes, embora primos.

**Daniel Gonçalves:** Угуm.

**Aleff Alves Porto:** A gente já tem um esboço aí com Aurélio.

**Daniel Gonçalves:** É, aí tem esse aqui habilitar automerg em projeto de ti abaixo e deixar o fluxo seguir automaticamente após revisão do agente.

**Manoel Jose De Freitas Neto:** Esse aí é Kit também, mas é só depois entregar uns aí.

**Aurelio Saraiva:** É isso aí que também tem que ajustar alguns projétils que algum pipeline quebra, mas é que

**Daniel Gonçalves:** Mas só depois do que que vocês falam que é tem dependência.

**Manoel Jose De Freitas Neto:** É que eu fale aí,

**Aurelio Saraiva:** é eh ah é que não tem

**Manoel Jose De Freitas Neto:** fala aí, oração. M.

**Aurelio Saraiva:** eh que que tá assim, dá para habilitar em todos os projetos agora, tá? Eh, não é um problema, né?

  
  

### **01:46:41**

  

**Aurelio Saraiva:** Eh, dá para ser configurado. Mudaria a forma de trabalhar do dev um pouco, mas de certa forma eu já habilitei em vários projetos e a galera tá usando e até agora não reclamou, né? É que a configuração do Gate Hub só, né?

**Manoel Jose De Freitas Neto:** Mas aí eu fico pensando se exatamente naquela naquela discussão que a gente teve mais perto de habilitar, o cara nem viu que passou e aí vai para cima. Ninguém, ninguém tá falando de observabilidade. Eu concordo. Eu também acho que isso. Acho que a gente vai fazer depois do dos épocas de de alguma coisa

**Aurelio Saraiva:** Ah, não,

**Manoel Jose De Freitas Neto:** aí.

**Aurelio Saraiva:** mas o os persis ser marcado como merge, tá?

**Manoel Jose De Freitas Neto:** M.

**Aurelio Saraiva:** O o magic kill é é é padrão, tá? Vem habilitado com padrão em todos os pers, tá? Então, automaticamente eh já entra na fila, mas o automge ainda precisa de precisa ser manualmente pelo pelo dev, tá? Então se dev ligou que pode fazer autom a hora que passar todos os cheques, então ele vai fazer merge automaticamente.

  
  

### **01:47:49**

  

**Aurelio Saraiva:** aí dentro na na fila, né, do magic no caso do do bote, né, se a gente quiser o processo automatizado, é quando ele abriu o pé, a gente M. manda para ele ligar o autom junto, tá? Então o automá habilitado pro padrão,

**Manoel Jose De Freitas Neto:** Угу.

**Aurelio Saraiva:** só diz que o rappo aceita automergia, tá? Não,

**Manoel Jose De Freitas Neto:** Yeah.

**Aurelio Saraiva:** não é, é, não geraria um problema pros dev, tipo, aprovar coisa e para produção automaticamente.

**Evandro Chimatti de Camargo:** Amor. Nossa, que gatinho gostoso.

**Daniel Gonçalves:** Acho que tá aberto o

**Evandro Chimatti de Camargo:** Amor,

**Daniel Gonçalves:** microfone.

**Manoel Jose De Freitas Neto:** Vand microfon aí, mano.

**Evandro Chimatti de Camargo:** todo mundo tá rindo. Deus.

**Daniel Gonçalves:** Eh, beleza. Aí tem criar padrão de documentação para o hardness. Acho que aí é um conjunto de atividades, né? Tipo, talvez é um épico também ou é um quick.

**Manoel Jose De Freitas Neto:** É, não, acho que é um tem que tá até um fight aí, não tem nem apresentar.

**Aleff Alves Porto:** Что?

  
  

### **01:49:09**

  

**Daniel Gonçalves:** Eh, avançar a skill do autofix para ser babado PR. Observar se e consertar testes.

**Aleff Alves Porto:** Queen. Isso aí.

**Manoel Jose De Freitas Neto:** eu votaria, mas eu também acho que seria less activity,

**Aleff Alves Porto:** Fiordo.

**Manoel Jose De Freitas Neto:** tá? Depende muito do que a gente entende se a gente vai colocar o vai colocar mais esforço na automação do que isso daí.

**Aleff Alves Porto:** Tipo prioridade, né?

**Manoel Jose De Freitas Neto:** Uhum.

**Daniel Gonçalves:** Tipo, ele é gera menos impacto do que esses outros caras aqui. Seria isso,

**Manoel Jose De Freitas Neto:** É, não,

**Daniel Gonçalves:** né?

**Manoel Jose De Freitas Neto:** exato. Tipo, ele ele foi e é é aquilo que eu que o Aurélio que eu e o Aurélio gente conversou mais cedo. Na minha visão continua sendo um picin, tá? Mas eu aceitaria tranquilamente um FR mais activity se a gente dizer que vai focar nos agente loops ali do que nisso daí.

**Aurelio Saraiva:** Sì.

**Daniel Gonçalves:** Uhum. Eh, ter evidências que a Fit funcionou em ambiente de preview.

**Aleff Alves Porto:** É,

**Manoel Jose De Freitas Neto:** Uhum.

  
  

### **01:50:29**

  

**Aleff Alves Porto:** eu acho que isso aí morreu da maneira que eu tava pensando, mas eu acho que a gente pode ter um uma análise ali dos testes do projeto. Eu sei que a gente tem C e tudo mais, né, mas pode ser um agente específico para isso também, mas eu acho que não é prioridade nesse momento.

**Daniel Gonçalves:** Ah, não, não precisa ser prioridade, mas eh em questão de geração de valor Yeah. e esforço.

**Aleff Alves Porto:** Ah, é um épico.

**Aurelio Saraiva:** Bom,

**Daniel Gonçalves:** Me beleza.

**Aurelio Saraiva:** gente, eu vou saindo aqui, tá?

**Daniel Gonçalves:** Valeu, a colocar em rosa aqui. Ah, isso aqui é, acho que é uma feature da do ambiente de preview ali,

**Manoel Jose De Freitas Neto:** Угу.

**Daniel Gonçalves:** né?

**Manoel Jose De Freitas Neto:** Yeah.

**Daniel Gonçalves:** Daí, bom, de dinâmica era isso. Eh, não sei o que que vocês acharam, se foi rico. Eu achei que foi. Eh, aí eu acho que tem atividades aqui que podem eh, dependendo que que a gente for focando, eu acho que a gente vai descobrindo coisas também, né? Acho que tem coisa que tem spike, eh, conforme a gente vai evoluindo, talvez, ah, tem que fazer outra coisa para isso aqui conseguir ser feito.

  
  

### **01:52:15**

  

**Daniel Gonçalves:** Eh, essa estimativa aqui é mais a a gente no olhômetro mesmo, né? Não foi a teve tanta profundidade ali para olhar se vai demorar mesmo ou não para fazer, mas aí eu queria ver com vocês para essa semana eh em que que a gente poderia focar ali, sabe? Eh, eu acho que a gente precisa começar a dar algumas respostas para essa questão do AI loop. Eh, aí eu penso se a gente poderia puxar eh não sei se esses dois épicos, eh, queria ver com você se cabe, não pra gente concluir essa semana, mas pra gente já começar a trabalhar ness em atividades dele. Eh, e claro, eh, se a gente conseguir atacar os que também geram valor. Eh, mas eu queria ouvir vocês assim se como é que a gente pode se organizar.

**Aleff Alves Porto:** Sim, questão do agente Lup. Aí, eu entendi que o Aurélio tem alguma coisa pronta. Eu não sei o que que a gente deve usar de lá, mas eu sei que o Xi, a ideia ter um autofix. E eu não sei o que se a gente vai querer um paralelo ou agregar isso ao X, entendeu?

**Manoel Jose De Freitas Neto:** Eu eu acho que a gente deveria,

**Aleff Alves Porto:** Ah.

**Manoel Jose De Freitas Neto:** nesse sentido Bro. entender qual Aurélio,

  
  

### **01:53:57**

  

**Aleff Alves Porto:** M.

**Manoel Jose De Freitas Neto:** qual é o que tá lá, que ele tem do agente, do agente autônomo que ele fez e realmente fazer um speack disso daí mesmo, sabe? Tipo, vamos pegar o, vamos pegar o e vamos pegar o esse agente, o o agente do horário. Vamos entender como os dois funcionam, se a gente consegue mediar ou se um se vale a pena fazer os dois de forma separada. Porque o se a gente, os dois estão trabal a gente tá trabalhando uma coisa, uma hora eu tô trabalhando noutra, eu tô achando que os dois estão se conflitando, sabe? Então, acho que valeria a pena a gente entender primeiro. E aí eu acho que eu acho que nesse sentido a gente pode fazer um evolu entender quais são as próximas funcionalidades do K que a gente quer fazer e ao mesmo tempo a gente pegar o agente do Aurélio e destrinchar ele para entender o que o que que ele já foi feito, sabe?

**Daniel Gonçalves:** Угуm.

**Manoel Jose De Freitas Neto:** talvez chamar o Aurélio pra gente entender qual é a visão dele do desse roadmap, do roadmap do agente dele para ver se para ver o que que a gente casa. Mas eu acho que a gente primeiro deveria ter que ter entender quais são todas as funcionalidades meio que geral que a gente quer colocar do que sabe?

  
  

### **01:55:22**

  

**Daniel Gonçalves:** Uhum. É, isso, eu acho que faz sentido. Eh, tipo, o que que a gente quer como propósito ali desse produto, né? Tipo, se a gente vai eh o

**Aleff Alves Porto:** Hm.

**Daniel Gonçalves:** olhar estratégico pro e ver se a gente vai continuar com ele ou a gente usa o do Aurélio para incorporar coisas do que, tipo esse ponto, né, que você comentou.

**Manoel Jose De Freitas Neto:** Oi. E de que eu posso fazer criar tarefas, tá? Criar criar tarefas aí do vida de um plano uma semaninha.

**Daniel Gonçalves:** Uhum.

**Manoel Jose De Freitas Neto:** R.

**Daniel Gonçalves:** Boa. Eh, sobre esse ponto, Evandro, que é bote do Aurélio e Afins, eh, como que estamos de roadmap,

**Evandro Chimatti de Camargo:** M.

**Daniel Gonçalves:** como que estava até então, né, tipo de roadmap eh de ideias para eles e eh porque eu acho que valeria a gente fazer esse estudo, sabe, para eu acho que não tem um lá no épico dele, acho que não tem a previsão dos cards, né? O que que tava prevendo ter de funçãoidade para ele e afin?

**Evandro Chimatti de Camargo:** Eh, vamos lá. F. Vamos lá a pergunta de novo para mim, por gentileza.

  
  

### **01:57:02**

  

**Daniel Gonçalves:** Eh, a gente tem um roadmap definido para o

**Evandro Chimatti de Camargo:** Você quer dizer um roadmap

**Daniel Gonçalves:** X.

**Evandro Chimatti de Camargo:** definido vozes da minha cabeça. Sim. Se você quer dizer escrito no papel, ainda

**Daniel Gonçalves:** É, mas pra gente pensar, tipo, o que que a gente quer dele para ver esse ponto,

**Evandro Chimatti de Camargo:** não.

**Daniel Gonçalves:** né? Tipo, a gente evolui ele e pega aquele bote do Aurélio e incorpora ele aqui ou eh a gente evolui um só, tipo, pega o conceito aqui, o que que já tá bom aqui e incorpora lá, sabe? É mais pra gente pensar

**Evandro Chimatti de Camargo:** Então é que assim,

**Daniel Gonçalves:** Sì.

**Evandro Chimatti de Camargo:** tem que tomar cuidado para o negócio não virar uma megazord, né? O famoso maluco que tenta resolver todos os problemas e acaba não resolvendo nenhum direito. O bote do Aurélio, foco deles é pegar a tarefa e executar de ponto em ponto, inclusive autorrevisão. Beleza? O foco do chi é revisão. O autofix é uma feature, não é o cor do produto, tá? Que que a gente quer?

  
  

### **01:58:07**

  

**Evandro Chimatti de Camargo:** O que que a gente quer que o X seja o code rabbit da Creditas, basicamente? Tá, a ideia é pegar as features que o líder de mercado tem e a maneira como o líder de mercado trabalha e a gente olhar pro pro X e falar: "O X se comporta como um Code Rabbit, parece um Code Rabbit". Eh, usar é igual a Code Rabbit, dá um resultado parecido com o code rabbit. Então, X é um code rabbit. Basicamente isso. Enquanto que o que é a agent é um open handers com o harness do Aurélio, que não é não é dizer que é pouca coisa, na verdade é muito bem feito, mas o propósito é outro.

**Daniel Gonçalves:** M. Mhm.

**Manoel Jose De Freitas Neto:** Mas aí, velho, eh, eu concordo contigo do da questão do Megazord, de tudo, mas eu entendo que o o Auré faz tá fazendo o agente dele, a gente tá fazendo o que? A gente precisa entender se a gente pode evoluir as coisas lá dentro e que é que o que pode ser pode ser usado com pode ser usado em paralelo também, tá? Por isso

**Evandro Chimatti de Camargo:** Na verdade pode,

  
  

### **01:59:21**

  

**Manoel Jose De Freitas Neto:** que

**Evandro Chimatti de Camargo:** tanto que o Aurélio já fez isso Só que o que tava ruim aí ele

**Manoel Jose De Freitas Neto:** não, mas é exatamente isso,

**Evandro Chimatti de Camargo:** desligou.

**Manoel Jose De Freitas Neto:** sabe? Tipo, como a gente não tem visão nenhuma do das funcionalidades, tanto de um quanto de outro, eh, e aí tá tu só na tua cabeça e na cabeça do Aurélio, a gente não consegue ter uma previsibilidade e uma junção do que os dois podem fazer e os dois podem tão fazendo igual ou tão não fazendo ou tão faz podem trabalhar entre em conjunto, sabe? que eu o que eu falei foi exatamente essa ideia, a gente evoluir saber o que é que vai ser de evolução do K,

**Daniel Gonçalves:** M.

**Manoel Jose De Freitas Neto:** ter o que é que vai ter de roadmap dele de todas as funcionalidades. Eu não tô falando nem ah, nem ro de isso daqui vai ser entregue tal dia, mas tipo funcionalidade A, B, C, D, E F G. E aí a mesma coisa a gente fazer com o, é isso que eu tô, é isso que eu tô falando. A gente precisa que os dois com se os dois vão trabalhar em conjunto, os dois precisam saber quais as finalidades que os dois têm, sabe?

  
  

### **02:00:29**

  

**Evandro Chimatti de Camargo:** Bom, eu acho que isso aí eu resolvo escrevendo as card no giro, certo?

**Manoel Jose De Freitas Neto:** Mas também conversando,

**Evandro Chimatti de Camargo:** Boa.

**Manoel Jose De Freitas Neto:** mas também a gente precisa conversar com Aurélio para fazer isso aí também. M.

**Daniel Gonçalves:** É, tipo, o que que ele tá pensando? Evolução.

**Evandro Chimatti de Camargo:** Fica mais fácil conversar com ele,

**Daniel Gonçalves:** É,

**Evandro Chimatti de Camargo:** né?

**Daniel Gonçalves:** quando a gente tiver os nossos artefatos, a gente traz para ele, ó, tipo, que a gente tá pensando é isso,

**Evandro Chimatti de Camargo:** Eu vou fazer isso

**Daniel Gonçalves:** né?

**Evandro Chimatti de Camargo:** já.

**Daniel Gonçalves:** Até pra gente ver, né? Tipo, se a gente entender que o Code Rapid tá atendendo muito bem, eu acho que vale a gente ter o nosso também até acho que foi uma sugestão em alguma trad do Eduardo Costa, né, que para determinadas aplicações a gente usa o Ky, para outras a gente usa o Code Rabit. Eu acho que é super válido, bem-vindo. Eh, mas pra gente pensar o quanto de esforço a gente quer tentar copiar uma Code Rabit, porque isso aí é uma empresa de milhões, né? Então, eh, a gente vai querer construir uma solução completa de COD Rabbit dentro de casa.

  
  

### **02:01:32**

  

**Daniel Gonçalves:** Éí, eu acho que o Evandro fica milionário, que pode vender a solução.

**Evandro Chimatti de Camargo:** É mais ou menos, né? Porque o o pesado é o custo do token. Isso ainda vai continuar sendo um problema.

**Manoel Jose De Freitas Neto:** Tu é doido, mano. O Sérgio te O Sérgio investe em ti, cara.

**Evandro Chimatti de Camargo:** É o quê?

**Manoel Jose De Freitas Neto:** O Sérgio investe em você,

**Evandro Chimatti de Camargo:** Ah, sim,

**Manoel Jose De Freitas Neto:** cara.

**Evandro Chimatti de Camargo:** claro. E aí depois a hora que tiver que dar lucro faz o quê? me demite.

**Manoel Jose De Freitas Neto:** faz o inicial.

**Evandro Chimatti de Camargo:** Entendi. Eu vou viver de Y combinator então. fazer que nem o sem, mano. passar de um golpe pro próximo.

**Daniel Gonçalves:** Bom, galera, é isso. Acho que deu o tempo certinho aqui da Eh, aí como é que vocês preferem, porque a gente tá pegando as notas aqui também desde agenda toda. Aí acho que é mais a gente criar os cards eh dessas iniciativas e e a gente poder trabalhar.

  
  

### **02:02:52**

  

**Daniel Gonçalves:** E eu acho que eh tem um temos uma visão legal aqui. Acho que aí que claro, né, a gente vai eh olhar na rota ao longo da semana. Eh, a gente faz a nossa primeira retro nessa sexta, né? A gente pensa ali no nosso formato ideal e idealmente toda planning a gente ter um eh uma estrutura ali de atividades, de iniciativas pra gente poder priorizar com base nessas nesses pontos que a gente vem conversando aí. Mas eu acho que aqui tem coisa até o fim do quarto aí pra gente fazer.

**Manoel Jose De Freitas Neto:** E de todas as alavanas. A gente era para ter falado só de

**Daniel Gonçalves:** Uhum. É porque elas estão interligadas, né?

**Manoel Jose De Freitas Neto:** ruma.

**Daniel Gonçalves:** E a aposta que é o E loop, ela tá inteiramente aqui nessa água.

**Manoel Jose De Freitas Neto:** E aí,

**Daniel Gonçalves:** Beleza,

**Manoel Jose De Freitas Neto:** almoçar, então? Sim. Bora.

**Daniel Gonçalves:** partiu. Mas aí cada um cria suas respectivas atividades aí, de boa.

**Evandro Chimatti de Camargo:** Eu vou subir uma as ideias

**Daniel Gonçalves:** Eu se quiser eu crio também.

**Evandro Chimatti de Camargo:** como teste que depois a gente troca uma ideia sobre elas.

**Daniel Gonçalves:** Uhum.

**Evandro Chimatti de Camargo:** Beleza? Valeu. Falou.

**Daniel Gonçalves:** Valeu,

**Evandro Chimatti de Camargo:** M.

**Manoel Jose De Freitas Neto:** Ho.

  
  

### **A transcrição foi encerrada após 02:04:23**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
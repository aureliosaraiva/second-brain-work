# ð Anotações  

 27 de nov. de 2025

## Arquitetura: Steering Committee

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Sergio Orugian Scudelari Telles](mailto:sergio.telles@creditas.com)

Anexos [Arquitetura: Steering Committee](https://www.google.com/calendar/event?eid=dWdhMWpxOGlqdnI3NWhmYXQ2ZTM5Z2tnNXJfMjAyNTExMjdUMTEwMDAwWiBlZHVhcmRvLm1hY2FuQGNyZWRpdGFzLmNvbQ) 

Registros da reunião [Transcrição](?tab=t.bc9zc2bq1zsq) 

  

### Resumo

Ana Lucia, Sérgio Orugian Scudelari Telles, Aurelio Saraiva, Eduardo Maçan, Renato Zannon, e Eduardo Costa discutiram a integração de Inteligência Artificial (IA) na orquestração de múltiplos canais, com Sérgio Orugian Scudelari Telles propondo o uso de IA para gerenciar etapas de contratação e evitar a codificação tradicional, enquanto Aurelio Saraiva alertou sobre o tempo de estruturação da multicanalidade e a necessidade de "agentes especializados" para canais como WhatsApp. O grupo debateu a necessidade de padronizar componentes e tarefas agnósticas a produtos (conforme sugerido por Aurelio Saraiva) como pré-requisito para a racionalização e integração da IA (como defendido por Eduardo Maçan e Renato Zannon) e concordaram em consolidar um *milestone* com as decisões tomadas sobre a definição do orquestrador para avançar com o tema.

### Detalhes

*Tamanho das anotações: Padrão*

  - **Discussão Estratégica sobre Orquestração e IA** Ana Lucia compartilhou que conversas com Sérgio levantaram novamente a questão do escopo da Business Unit (BU) versus plataformas, focando na agenda de benefícios e na necessidade de um orquestrador para múltiplos canais, incluindo um plano para vender consignado em múltiplos canais no próximo ano. O Sérgio demonstrou uma ideia muito fixa sobre a solução, sugerindo que a Inteligência Artificial (IA) deveria ser usada para gerenciar os *steps* de contratação, em vez de um fluxo de contratação tradicional, para evitar codificar as coisas da mesma forma que antes ([00:01:31](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.8zwl30cnu8x0)). A principal provocação de Sérgio é a necessidade de desenvolver funcionalidades que se propaguem pelos canais usando a IA como um elemento central, evitando que cada canal se torne uma demanda de desenvolvimento diferente ([00:03:04](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.7lmy7urijiis)).
  - **Abordagem para Multicanalidade e Reutilização de Componentes** Aurelio Saraiva concordou que componentes poderiam ser reutilizados entre a web e o aplicativo, mas alertou que isso levaria mais tempo para ser estruturado e desenvolvido com mais cenários. Ele expressou que a multicanalidade para o WhatsApp seria uma demanda diferente, sugerindo a criação de "agentes especializados" (em coleta de documentos, dados bancários, etc.) para que o orquestrador coordene esses agentes ([00:04:30](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.j2hu8xnpmz91)). Aurelio Saraiva ressaltou a importância de desmistificar a ideia de que a IA resolverá magicamente a multicanalidade, especialmente devido às particularidades visuais e de interação de canais como o WhatsApp ([00:05:47](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.p3vre0djtd0i)).
  - **IA na Orquestração e Abordagem de Desenvolvimento** Eduardo Maçan mencionou que a IA no elemento de orquestração era um ponto novo, e que a conversa inicial sobre orquestração era mais sobre padronizar e consolidar implementações diferentes em cada BU. Eduardo Maçan sugeriu que a abordagem ideal seria separar as coisas em módulos (web, app e agentes de conversação) para serem orquestrados, e só depois explorar um mecanismo dinâmico, como a IA, para tornar os fluxos mais fluidos ([00:07:16](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.koi05mkuia7h)). Renato Zannon trouxe a provocação de Sérgio sobre se a IA não poderia ser usada como um jeito mais fácil de implementar o que se deseja, por exemplo, usando um *prompt* para resolver a orquestração de serviços, em vez de steps escolhidos deterministicamente ([00:08:46](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.2g1lhkmxu6k9)).
  - **Estratégia para a Reunião com Sérgio** Ana Lucia sugeriu que, para a conversa com Sérgio, eles deveriam definir o escopo do time de benefícios e das plataformas (orquestração e componentes reutilizáveis). Ela propôs apresentar o que já está platormizado e componentizado, o que se deseja alcançar (módulos de chave Pix, endereço, etc.), e onde a responsabilidade da orquestração da experiência reside (na BU) ([00:11:25](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.8cwgwrerbym)). Aurelio Saraiva enfatizou a necessidade de criar componentes e tarefas padronizadas, agnósticas a produtos, para que o orquestrador possa coordenar essas atividades, reiterando que isso não é uma ideia nova, mas mais fácil de materializar hoje ([00:12:47](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.q401qqi1fbk9)).
  - **Componentes de Interface e Visão Arquitetural** Aurelio Saraiva destacou a importância de componentes de interface, mencionando ter envolvido o time de design para extrair componentes de jornadas em um catálogo, para que fique claro que blocos como documentoscopia e biometria são únicos e reutilizáveis entre produtos (Auto e Home) ([00:13:59](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.6bckuab9e665)). Eduardo Maçan concordou que um estado bem definido, compartilhado e centralizado, juntamente com componentes para diferentes canais, permitiria que a multicanalidade fosse alcançada como um "brinde". No entanto, Aurelio Saraiva reiterou que é crucial deixar claro que interfaces web/app não são a mesma coisa que interfaces conversacionais, e que a construção de um agente especializado é necessária para interagir e fluir nesse último canal ([00:15:24](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.8tclu58glgp9)).
  - **Dificuldade na Separação de Camadas e Implementação** Renato Zannon apontou a dificuldade de pessoas de negócio entenderem a separação clássica entre *front* e *back* no contexto do aplicativo, resultando em iniciativas duplicadas quando a funcionalidade de *backend* reusável ainda não existe ([00:16:38](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.yan2gwv9371y)). Eduardo Costa confirmou que, na prática, há casos em que fluxos são feitos apenas para o aplicativo, criando ecossistemas separados, e que a dificuldade de desenvolver no aplicativo e a centralização de expertise histórica na Creditas contribuem para essa dificuldade ([00:17:49](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.wopw4pcd9g3i)). Eduardo Maçan complementou que essa ideia de "tamanho único" (*one size fits all*) é falaciosa devido às linguagens próprias de cada canal, como o app e o WhatsApp ([00:19:08](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.z25zwlz18qh4)).
  - **IA para Desenvolvimento e Produtividade** Renato Zannon questionou se a provocação de Sérgio não seria sobre o potencial da IA para prototipagem (gerando web e app prontos a partir de um *prompt*), eliminando a necessidade de um time para fazer isso, o que exigiria estar "vacinado" para responder sobre tais ferramentas ([00:20:22](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.prfe067wh5iv)). Aurelio Saraiva admitiu que a IA pode ajudar a transcrever códigos para o nativo, mas destacou as dificuldades de manutenção, a necessidade de adaptação (*adaptabilidade*) e a complexidade de um componente estar "completo o suficiente" para a IA transcrever ([00:21:42](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.qtlpn4jjpb0l)). Ana Lucia revelou que Sérgio questionou a baixa adoção de IA nos times e a falta de otimização de recursos, estendendo a provocação para o uso de IA em Gabi (produto) e Masuk (design) para aumentar a produtividade ([00:22:44](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.pi1zztcft6zn)).
  - **Estratégias para Aumentar a Adoção de IA** Eduardo Maçan concordou que a equipe está perdendo uma oportunidade ao não utilizar a IA ([00:25:23](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.5366zk6cl7kb)). Aurelio Saraiva sugeriu contratar uma empresa especializada, como a Alura, para construir *workshops* e treinar o pessoal com foco nas necessidades e *stack* da Creditas, em vez de fazer isso de forma artesanal ([00:26:39](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.19c8tdfg35q)) ([00:29:11](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.hupsml28hgup)). Eduardo Maçan levantou a questão de como medir o retorno desse investimento ([00:27:48](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.1yj8chsstkyy)). Aurelio Saraiva indicou que a medição de produtividade (por exemplo, 30% mais produtiva) é um desafio em si, mas que o sucesso do curso deveria ser medido por métricas de produtividade, como o retorno do investimento ([00:29:11](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.hupsml28hgup)).
  - **Aceleração da Implementação com IA e Questões de Arquitetura** Sérgio Orugian Scudelari Telles argumentou que, além de dar o curso, é necessário um modelo *top-down* para acelerar as implementações nas *squads* usando IA ([00:32:48](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.rl3zsakqxbbx)). Ele expressou sua percepção de que a BU de Benefícios foca muito no *backend*, o que resulta na falta de experiências básicas de usuário, construindo produtos "de dentro para fora" ([00:33:56](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.tpf52l9k8uby)). Aurelio Saraiva reiterou que a falta de tarefas e componentes claros e auto-contidos leva o time a misturar lógica e amarrar atividades no código, dificultando mudanças na interface ([00:35:16](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.759eftavpcn1)). Eduardo Maçan concluiu que o *storytelling* para Sérgio deve abordar a necessidade de padronização e componentes como um pré-requisito para racionalização, sendo essencial se a IA for integrada ao processo ([00:36:32](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.me4ymutr69dj)).
  - **Dificuldade Cultural e Falta de Constraint** Sérgio Orugian Scudelari Telles citou exemplos de decisões que demonstram o desvio do estado ideal, como a recusa dos desenvolvedores em criar um componente global de autenticação, preferindo soluções pontuais (*puxadinho*) ([00:38:55](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.ix51xd7vo6i1)). Eduardo Costa observou que a cultura de "mini-empresas" e a prioridade da BU em entregar a experiência do produto, mesmo que a solução não seja reaproveitada, é enraizada, embora tenha havido alguma evolução ([00:39:43](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.2q8j115tcrv)). Renato Zannon concluiu que esse comportamento é uma falta de *constraint*, pois, quando há pouca restrição, o time opta pela solução de menor esforço ([00:42:12](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.3ujf22t4xffv)).
  - **Próximos Passos e Agenda** Ana Lucia informou que a reunião com Sérgio foi adiada e questionou como evoluir a visão do orquestrador ([00:44:29](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.wizftc89jlr2)). Aurelio Saraiva sugeriu adiar a reunião para fevereiro para apresentar um material mais bem planejado sobre orquestração, estrutura de tarefas e catálogo de componentes ([00:45:49](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.8xdrj83fqf9t)). Ana Lucia expressou preocupação de que Sérgio ficaria ansioso e gostaria de participar minimamente da discussão ([00:46:49](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.ic7ng12ph0gh)). Eduardo Maçan sugeriu que a equipe deve se concentrar em criar um diagrama concreto do orquestrador para forçar a evolução do design ([00:49:09](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.n1uxs39dlofh)).
  - **Evolução da Discussão sobre Orquestrador** Aurelio Saraiva explicou que, embora já houvesse caminhado bastante nas discussões anteriores, a falta de evolução recente se deve a dependências dele em relação a Provas de Conceito (POCs) de solução ([00:49:09](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.n1uxs39dlofh)). Eduardo Maçan sugeriu passar a régua no assunto do orquestrador, já que o *time box* foi estourado. Renato Zannon concordou que a dificuldade se deve às dependências e sugeriu abordar a definição de "tarefas" para concretizar a discussão ([00:50:09](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.lz3n6orj1nql)). Aurelio Saraiva propôs definir que o orquestrador coordena tarefas, o que ajudaria a delimitar o escopo, tirando a responsabilidade de orquestrar regras de risco complexas ([00:52:34](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.52w5q05yomum)). Eduardo Maçan e Renato Zannon se voluntariaram para consolidar um *milestone* com as decisões tomadas ([00:53:35](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.x4p0syju2d7n)).
  - **Próximos Tópicos e Estrutura Organizacional** Aurelio Saraiva enfatizou que é necessário começar a pensar em outros temas para discussão em paralelo, para evitar o foco exclusivo no orquestrador ([00:50:09](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.lz3n6orj1nql)) ([00:54:55](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.bcr4xe4pyf9c)). Eduardo Maçan sugeriu a revisão da estrutura de tribos, focando em limites, responsabilidades e qual produto se deseja, como um tema com forte componente organizacional, de produto e arquitetural ([00:55:48](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.i46mcml0ilfu)). A equipe concordou em manter a próxima reunião e possivelmente mudá-la para terça-feira, para permitir a participação de Aurelio Saraiva que estaria no escritório ([00:56:46](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.md95i0f7ycur)).
  - **Custo de Viagens em Classe Executiva** Aurelio Saraiva e Eduardo Costa discutiram o alto custo das passagens em classe executiva, com Aurelio Saraiva mencionando que a passagem Vionfly pode chegar a R$30.000, um valor que Eduardo Costa achou muito caro. Eduardo Costa comentou que achava que o custo não fazia sentido e que mesmo se tivesse dinheiro, hesitaria em gastar tanto, a menos que tivesse "muito" dinheiro ([00:58:53](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.abx4wwfr5fi3)).
  - **Viagens de Executivo e Trabalho a Bordo** Aurelio Saraiva e Eduardo Costa observaram que Sérgio Orugian Scudelari Telles viaja de executiva, e Aurelio Saraiva inferiu que ele continua trabalhando durante o voo, enviando mensagens de Slack e tarefas. Eduardo Costa brincou que Sérgio Orugian Scudelari Telles trabalha e descansa. Eduardo Maçan mencionou que o máximo de luxo em viagens que eles usufrui é o ônibus leito para o Paraná ([00:58:53](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.abx4wwfr5fi3)).
  - **Conexão e Benefícios de Viagem** Eduardo Costa perguntou a Aurelio Saraiva se a internet deles funcionava no avião, mas Aurelio Saraiva respondeu que estava em terra. Aurelio Saraiva mencionou que a única coisa que conseguiu no modo offline foi uma passagem prioritária, que permitiu evitar todas as filas ([00:58:53](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.abx4wwfr5fi3)).
  - **Encerramento e Próxima Reunião** Eduardo Maçan informou que precisava sair, indicando que a próxima reunião estava marcada para a próxima terça-feira. Eduardo Costa e Sergio Orugian Scudelari Telles se despediram ([00:58:53](https://docs.google.com/document/d/1PO5jrYXw-hEST0BqFa2JRD_uZFgcZ1GG_JEHhDxnwgs/edit?ouid=108913238464406425154#heading=h.abx4wwfr5fi3)).

### Próximas etapas sugeridas

  - Ana Lucia irá avisar os participantes e marcar uma conversa sobre o orquestrador para a próxima semana.
  - Aurelio Saraiva, Ana Lucia, Eduardo Maçan e Renato Zannon deverão começar a trabalhar no material sobre orquestrador e tentar remarcá-lo para fevereiro.
  - Aurelio Saraiva irá contratar uma empresa como a "Maloura" para construir um workshop focado nas necessidades da Creditas para treinar as pessoas no uso de IA.
  - Aurelio Saraiva irá conversar com a Carol para extrair os componentes de design para Dix das jornadas em uma estrutura de catálogo.
  - Eduardo Maçan irá revisar o material do orquestrador para consolidar as discussões e definir os próximos passos.
  - Renato Zannon irá escrever um resumo das reuniões anteriores para ajudar a consolidar as informações sobre o orquestrador.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=42u265q6FqmDUuPZCDfvDxITOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 27 de nov. de 2025

## Arquitetura: Steering Committee - Transcrição

### 00:00:00

   
**Aurelio Saraiva:** primeira bem bem bem intensa assim, muita informação. Ja.  
**Ana Lucia:** Sim. Eh, só aproveitando o começo aqui, aproveitar que o Mac entrou também. Bom dia, Maçã. Eh, tranquilo.  
**Eduardo Maçan:** a câmera porque eu estou tomando café da manhã.  
**Ana Lucia:** Nas eh nas conversas que rolaram do meu lado aqui com o Sérgio nessa semana, surgiu de novo a questão, principalmente na agenda de benefícios. Eh, o que que é o escopo da BE? Eu não sei se aconteceu também ali, maçã, em termos de Prodtec, né? que que é responsabilidade do time, o que que fica nas plataformas.  
**Aurelio Saraiva:** Ah.  
**Ana Lucia:** E o Sérgio provocou muito sobre, de novo a questão do orquestrador, né? Eh, e além da questão dessa questão ali em benefícios, a gente tem uma iniciativa eh pro ano que vem que é vender consignado em múltiplos canais, né? E aí ele veio de novo com essa questão de, pô, mas a gente não vai desenvolver um orquestrador que funciona no app? E aí depois eu tenho que fazer outra coisa pro WhatsApp. E aí depois eu tenho que fazer outra coisa para entregar na IA, né? Ele ele tá com uma ideia muito fixa na cabeça dele até de solução, assim, pelo que eh ele trouxe na agenda de benefício, sabe?  
   
 

### 00:01:31

   
**Ana Lucia:** que na cabeça dele eh ele trouxe como uma provocação. Eh, gente, e a gente vai continuar codificando as coisas da mesma forma que antes. no meio desse caminho entre essa orquestração e esses canais, deveria ter uma IA para e a gente deixar de ter um fluxo de contratação, mas a gente ter steps, né, que uma IA vai eh, enfim, ã, ajudando a  
**Renato Zannon:** Ora  
**Ana Lucia:** gente a passar por por esses steps e tudo mais e tudo. Então o o Sérgio tá trazendo uma provocação bem forte, pelo menos para mim ali na agenda e tal, de a gente vai começar a a programar as coisas de uma forma diferente ou não. Vamos continuar fazendo o mesmo. E aí, só para fechar, Aurélio, esse ponto também teve uma discussão que tem uma iniciativa em benefícios que assim, o produto não tá pronto, né?  
**Aurelio Saraiva:** Угу.  
**Ana Lucia:** Tem algumas ações que o cliente antes ele tinha a opção de fazer pelo aplicativo e agora ele não tem.  
**Renato Zannon:** Ora  
**Ana Lucia:** E a gente tem que colocar essas opções. E não é nem o time de benefícios que vai fazer isso, porque é a opção do cliente que tá sozinho pelo aplicativo, fazer antecipação de parcela, coisas lá de collections até. E e de novo o Sérgio falou assim: "Eu não quero discutir se a gente vai fazer isso ou não é meu ponto".  
   
 

### 00:03:04

   
**Ana Lucia:** Eu eu só quero que a gente tenha conversas estratégicas para entender. A gente poderia fazer isso de uma forma que cada canal não fosse uma demanda diferente. Então agora eu tenho que colocar isso no aplicativo, aí abre uma demanda. Aí agora eu tenho que colocar isso em outro canal, abre uma outra demanda. E ele mesmo tá fazendo coisas em IA. O Sérgio, ele tá brincando com agentes e etc e tal. Então ele tá testando coisas, ele tá sismado que a gente tá num caminho muito tradicional ainda de desenvolvimento, sabe? E que ele queria, porque queria que a gente colocasse a IA no meio disso tudo para as funcionalidades se propagarem pelos canais. Só trazendo para vocês o que rolou assim no nesse papo de benefícios ontem. E ele pediu para puxar uma conversa semana que vem sobre esse orquestrador e etc lá no impuro. Não sei o que a gente vai levar, mas eu fiquei com a missão de avisar vocês e marcar a agenda, tá? Ah.  
**Aurelio Saraiva:** Ah, fantástico, né? Eu nessa semana aí eu nem consegui avançar muito com com esse tema aí, né? Porque a minha expectativa é avançar, eh, eh, ter isso pronto, vamos lá para para início do ano, né? Mas beleza, a gente dá um jeito aí.  
   
 

### 00:04:30

   
**Aurelio Saraiva:** Mas aí eh sobre multi multicanalidade, né, para paraas corretações, tá? Eh, assim, entre web e e aplicativo, dá pra gente pensar em componentes que são reutilizados nos dois, tá? Eh, o ponto é, a gente eh precisa estruturar essa esses componentes, né? Eh, com certeza vai levar um pouco mais de tempo, porque a gente tem que pensar, tem que desenvolver mais cenários que não só o web em si, né? Eh, e daria para pra gente trabalhar nesse nesse tipo de coisa, tá? Agora, eh, em WhatsApp, por exemplo, né, eu já não vejo esse mesmo coisa. Por exemplo, eh, para mim são duas demandas diferente ainda. Eh, eu até posso utilizar algumas coisas de plataforma por baixo, né?  
**Renato Zannon:** Er  
**Aurelio Saraiva:** Mas eu entendo assim, assim como a gente fez o o componente de documentoscopia, componente de biometria, né, e a gente vai fazer os componentes ali de eh coleta e dados bancário, né, eu entendo que pra gente levar pro WhatsApp esse este recurso para eu fazer contratação, eh, eu iria na mesma pegada, né, só que eu criaria agentes especializados nisso, ou seja, agente especializado em coletar documentos, agente especializado, né, em coletar dados bancários, agente especializado em coletar  
   
 

### 00:05:47

   
**Renato Zannon:** Ora  
**Aurelio Saraiva:** comprovante de renda, ou seja, né, eu tenho vários pequenos agentes especializados em manter parte da esteira e aí sim o orquestrador ele tá orquestrando a os agentes, né? E aí eu tenho a IA em CBA ali, né? Eh, eu não vejo a gente conseguindo desenvolver alguma coisa eh paraa web, mobile e e WhatsApp e tudo ao mesmo tempo, tá? Até porque o WhatsApp tem particularidade muito específica de eh elementos visuais que são exclusivamente da plataforma, né? Se eu for para outro canal, eu já vou para outro tipo de elementos também, né? Então, eh, eu vejo que a gente precisa desmistificar esse ponto aí, né, de que a IA não vai resolver eh a multicanalidade magicamente, né?  
**Eduardo Maçan:** É, eu levantei a mão para comentar uma coisa que você comentou no finalzinho, falou que o orquestrador deveria orquestrar os agentes, que é porque aí a gente volta pro tópico inicial, né, que a gente eh eu acho que pegou bastante para ele aquilo que que aquela aquela eh material de arquitetura que circulou, que mostrou lá que a gente fazia coisas muito parecidas, de maneiras muito diferentes, né? Aí que, tipo, a gente tem um orquestrador no centro de cada BU, cada um implementado de um jeito e tal.  
   
 

### 00:07:16

   
**Eduardo Maçan:** E eu eu entendi até pela pela fala da Ana Lu, ele provocou sobre orquestração também em alto. Eh, mas esse elemento de IA na orquestração foi foi novo para mim. Ele não trouxe isso lá em alta. Ele perguntou quando é que se a gente, e a EN também me perguntou em off, se a gente tava falando da orquestração ali de formalização em auto fim, se era a mesma da orquestração que a gente tava fazendo em autoí aí eu mencionei, o Sérgio perguntou também, falei: "Olha, num primeiro momento não, no primeiro momento a gente tá setando o padrão fazer todo mundo igual e depois a gente vai consolidar isso, porque assim, fazer um só para todo mundo de cara e assim viável". Então, a gente tem que ir aproximando as coisas e depois fazer o fazer o merge. Eu acho que a gente tá um pouco distante ainda do de colocar IA no cérebro do orquestrador ali. Acho que a gente vai ter que ser essa coisa síncrona durante um tempo, mas para mim é um passo, né? a gente primeiro eh separa as coisas em módulos que sejam web, app e agentes de conversação que respondem a cada uma daqueles papéis, né, pra gente poder orquestrar, chamado orquestrador e depois a gente vê se a gente consegue fazer, ao invés de fazer uma coisa com fluxo definido, a gente usar algum mecanismo dinâmico, que seja a, que seja outro, para fazer com que esses fluxos sejam mais fluidos idos, né?  
   
 

### 00:08:46

   
**Eduardo Maçan:** Mas cheguem sempre no final. Acho que assim, para mim já a gente já teria material suficiente para estruturar isso como uma visão, como um plano e falar: "Olha, é assim que a gente vê a viabilidade de integrar todas essas coisas que estão na mesa agora". E para isso a gente precisa separar os módulos, tirar essas os hard codes dentro do do dos orquestradores que a gente já tem para depois para simplificar essa orquestração e poder colocar outro tipo de engine no meio dela depois. Yeah.  
**Renato Zannon:** Eh, só talvez eh defendendo um argumento que eu não necessariamente concordo, mas só para trazer paraa mesa, assim, eh eu acho que uma coisa que ele vai questionar é se a gente não poderia usar como um jeito mais fácil de implementar o que a gente quer implementar. Então, por exemplo, ao invés de eu ter uma toda uma série de steps escolhidos deterministicamente dentro do orquestrador, será que eu não posso fazer um prompt bem feito da meia dúia de servidor MCP na mão de uma IA, ela resolve a mesma coisa? Eh, eu acho que é esse tipo de coisa que ele vai querer questionar, tá? Não necessariamente eu eu não acho que nessa discussão aqui a gente tá falando necessariamente de, ah, eu vou ter uma grande feature pro usuário que vai dar uma um grande dinamismo e personalização, etc.  
   
 

### 00:10:05

   
**Renato Zannon:** Eu eu suspeito que tá mais na linha de não dá para fazer o que a gente tá fazendo, só que mais fácil.  
**Aurelio Saraiva:** É só só vou reagir esse ponto zelão mais rapidinho. Eh, é assim, eu eu concordo assim também, eu eu não vejo que a gente quer, ah, vamos usar Iá para orquestrar tudo, para fazer todo o fluxo, né, e tomar todas as decisões, né, mas eh eh go acho que assim, como é que a gente faz um, por exemplo, um componente de documentoscopia, vamos pegar o exemplo documentoscopia, tá? Como é que eu faço ele bem feito, né, e talvez eu use a para poder acelerar talvez nos três canais e e fazer bem feito por outros, talvez, né? e e não ficar ali, né, tendo que fazer três desenvolvimentos diferente, né, para poder três iniciativas, né, para poder entregar em três canais, né, aí se eu colocar um quarto, né, eu tenho mais uma iniciativa, né?  
**Ana Lucia:** É, que que eu tava pensando? Assim, eu tenho certeza que paraa semana que vem a gente não vai ter o material ideal e que a gente conversou e chegou na conclusão de que eu posso mandar uma mensagem para ele serando expectativa, falar: "Sérgio, olha, a gente conversou, a gente vai levar o que tá em discussão até o momento até para você participar desse momento de discussão, sabe assim, colocar um, né, e etc e tal.  
   
 

### 00:11:25

   
**Ana Lucia:** E aí, qual o que que seria a minha sugestão? O primeiro ponto que veio, né, dentro da agenda de benefícios, eh, o que que é o escopo desse time? O que que esse time faz quando a gente fala esse time e plataformas? Ah, faz a orquestração e aí veio um ponto, ah, a gente tá fazendo esses componentes das plataformas reaproveitáveis, etc. Então acho que tem uma questão de abrir talvez o material explicando o que que a gente já tem plataformizado, componentizado, coisas onde a gente quer chegar, né, Aurélio? Tipo que a gente tava falando, tipo chave Pix, a parte de endereço e etc, que a gente quer com o passar do tempo ir transformando tudo isso em módulos, né, e etc. Beleza? Eh, e isso aqui é a gente quer que as plataformas, os times cross eh tenham disponibilizem, tá bom? Aí tem uma coisa que é a orquestração da experiência do cliente na jornada, que aí é a responsabilidade da BU. Aí a gente traz a questão, aqui é o orquestrador, aqui são esses componentes e a gente desce nisso tudo que a gente tá falando. Mas eu concordo bastante com o ponto do Zanão. Eu acho que ele vai trazer bem essa provocação. Como é que de repente a gente usa a IA para fazer para ajudar a entender a ordem e orquestrar as coisas ao invés de tipo máquina de estado, sabe?  
   
 

### 00:12:47

   
**Ana Lucia:** que é um um paradigma mais tradicional de desenvolvimento.  
**Aurelio Saraiva:** Eh, eh, eu acho que, eh, a gente talvez entre numa linha também, né, que beleza, a gente vai levar o orquestrador, né, o orquestrador ele vai orquestrar tarefas, né? Mas eu acho que seria interessante a gente levar alguma coisa do tipo eh, queremos criar componentes e tarefas que são padronizadas, né, atividades eh que são agnósticas tanto a auto quanto a home, quanto a qualquer produto, né? Ou seja, é um componente autoilizável, tanto do ponto de vista de interface, quanto talvez do backoffice, né, que o orquestrador ele tá orquestrando ali, né, eh, essas atividades. Ou seja, né, se eu precisar criar um produto novo, né, eu vou pegar essas mesmas atividades, vou criar uma combinação ali junto com o orquestrador e eu, beleza, eh, vou lá, tenho um produto novo, tá? Eh, não é uma ideia nova, é uma algo que a gente já se tinha lá atrás quando se criou Camunda e orquest plataforma, mas eu acho que hoje tá um pouco mais fácil de materializar isso, que a gente já teve várias discussão, já teve vários exemplos aí de casos que deram certo, né?  
   
 

### 00:13:59

   
**Aurelio Saraiva:** Eh, e aí principalmente os componentes de de interface, eu acho que esse é um ponto aí importante, né? Eu até eh eu puxei a Carol, né, lá de design para Dix para conversar, pra gente extrair, né, eh os componentes que a gente tem das jornadas, né, em uma estrutura de catálogo, né, fora da jornada, né, porque toda vez que a gente leva, por exemplo, lá toda a estrutura da jornada lá, ah, ó, essa estrutura de alto, essa estrutura de de benefício, essa estrutura do novo, bá bá, né, eh, parece que a gente tá sempre reconstruindo a jornada inteira, Mas não tá claro naquele fluxo, né, que aquele bloco ali, né, de documentoscopia de biometria é igual tanto para alto quanto para home. E é um componente autoconto, pronto, ou seja, não significa que a BU vai ter que criar. Então a gente tem que pegar esses magros macros componentes aí, né, e levar eles como um catálogo. Ó, só isso aqui é reproveitado. Isso aqui isso aqui é um é é uma é uma tarefa que eu posso entregar pro usuário que a gente pode orquestrar, né? Então, a gente precisa talvez levar essa eh esse conceito, né, de que a gente tá tentando mudar esse paradigma, né, de desenvolvimento para um paradigma mais de atividades, né, pra gente conseguir reaproveitar, pra gente não ficar ali alto, vai criar um próprio documentoscopia dele, benefício dele, não, a documentoscopia é única, né?  
   
 

### 00:15:24

   
**Aurelio Saraiva:** Mas como é que a gente deixa claro que isso existe e como é que a gente deixa claro que a gente tá indo nesse caminho, né?  
**Eduardo Maçan:** E e se a gente tem ali um estado eh bem definido e compartilhado e centralizado e esses componentes pros diversos canais que a gente interage com o usuário, a multicanalidade meio que sai de brinde, né? Porque assim, eh, imagina que eu tô interagindo pela web, aí eu tenho esse estado centralizado ali acessível para qualquer um dos componentes independentes. Depois eu passo a interagir pelo WhatsApp. Se eu consigo recuperar esse estado no WhatsApp, eu posso continuar por aquela interface, né? É, então acho que é é a gente meio que com esse design a gente chega num caminho de multicanalidade tão tão bem sucedido quanto a gente for sucedido a implementar isso. Yeah.  
**Aurelio Saraiva:** Sim. Eh, só parinho, mas eh só tem que tomar cuidado pra gente deixar bem claro, né, que a interface, o web, né, e o app eh não é a mesma coisa que interface conversacional, né? Então aí é que a gente precisa deixar claro que a gente precisa precisa construir um agente especializado em coletar, interagir e fazer fluxo, né?  
**Eduardo Maçan:** Sim, entendi.  
**Aurelio Saraiva:** Porque a gente tem que ser eh a gente tem que desmistificar, né?  
   
 

### 00:16:38

   
**Aurelio Saraiva:** Que que uma coisa só vai resolver.  
**Eduardo Maçan:** Sim, sim. Concordo. Aí a o o equivalente conversacional de uma interface de coleta de documentos é um agente de coleta de documentos, né? Yeah.  
**Renato Zannon:** Eh, eu queria comentar só é eu vejo, não só no Sérgio, mas eu vejo até menos no Sérgio, mas pessoas de negócio de modo geral em discussões que envolvem o app, eles têm dificuldade de entender o que que é o app, o que que são as coisas que estão por trás para fazer o app funcionar, que que é o backend envolvido naquela funcionalidade. Então, por exemplo, quando a galera fal está com problema no app, na verdade 80% das vezes não tá eh eh algo na funcionalidade por trás que tá inclusive impactando o web também ou qualquer outro tipo de integração. Então, talvez até insistir um pouco nessa separação clássica de camadas entre front e back e deixar claro que que a gente reusa, que que não reusa. Dá para talvez deixar um pouco mais concreto o que que a gente tá falando quando a gente fala, eu preciso levar isso aqui pro app, né? Isso aqui é uma implementação no frontend do app. É usando uma funcionalidade que já existe por trás.  
   
 

### 00:17:49

   
**Renato Zannon:** Se a funcionalidade por trás não existe, então são duas iniciativas que a gente tem que fazer, uma para criar interface e outra para implementar a funcionalidade por trás, que isso vai ser reusado, então, inclusive no web ou eventualmente em conversacional, caso a gente queira. Então eu eu sinto ainda essa dificuldade de explicar isso, sabe? de eh que a galera acha que o enfim, é como se tudo estivesse dentro do web, sabe? E de um jeito até que eu não vejo tanto no na web, porque a gente a gente costuma fazer as coisas mais junto. Mas eu não sei se isso responde parcialmente também essa provocação do do Sérgio aí sobre não ter que fazer as coisas duas vezes, tá?  
**Eduardo Costa:** É porque hoje isso acontece na prática, né?  
**Ana Lucia:** Não, e não é também a ideia a gente ter uma agenda para mostrar pro Sérgio que a gente vai fazer o que ele vai, ele tá falando, é uma provocação, né? Então assim, Sérgio, isso aqui dá, isso não dá. E é isso.  
**Eduardo Costa:** É só comentar que tem casos que só acontece na prática de a gente ter um fluxo que foi feito e só pro app. é uma experiência só pensada no app, consequentemente o backend é só para esse app e a maioria das vezes a gente tem várias experiências na web que não estão replicadas no app.  
   
 

### 00:19:08

   
**Eduardo Costa:** Então de fato parecem ser dois ecossistemas assim separados. Eh, porque sempre tem isso, né? Algo é feito na web, aí depois, ah, agora a gente precisa levar pro app. Não é algo natural, né? Eu desenvolvi uma funcionalidade, uma experiência pro cliente, automaticamente ela já vai estar disponível. pelo menos nesses dois ambientes, eu acho que esse caso do especificamente tem uma questão aí já de algum tempo da Creditas, que é essa dificuldade em desenvolver no app e também a falta dessa expertize nos times, né, que até hoje está muito centralizado em uma tribo com dois times e até hoje é muito raro você ver iniciativas de iners, sabe? Ah, a BU tal fez um desenvolvimento no app, etc, etc. Então acho que tem um pouco desse fator histórico também que a gente precisa evoluir ainda essa questão de de, né? deixar que que é seja uma tribo, mas sim uma experiência dentro de cada um dos times.  
**Eduardo Maçan:** E e é o mesmo caso do WhatsApp, né? Cada um deles tem uma linguagem própria. Eh, tudo bem que a gente tem React Native, que meio que facilita um pouco essa aproxima um pouco essas experiências, mas no mundo ideal, a experiência para para pra app em tela pequena com outro tipo de interação, tem  
   
 

### 00:20:22

   
**Aurelio Saraiva:** Sor  
**Eduardo Maçan:** que ter uma atenção especial, né? É, esse one size fit sol eu acho que é meio falacioso, na verdade.  
**Renato Zannon:** É o que eu ia só comentar é o e o app é pensado justamente para permitir isso, né? A estrutura de mini apps é pensada para cada time ter seu projeto e poder evoluir de forma independente. Depois a tribo do app só juntar a clube num único artefato para publicar, né? Na prática, faz tempo que isso não funciona a maior parte dos casos. É, mas eu não sei também se o S não tá querendo levar a provocação. E concordo se preocupar na provocação não quer dizer que a gente vai fazer, mas e na linha de se ele tá brincando tanto com IA de cara de eh ferramentas de prototipação, assim que você faz um prompt e pronto, tem web e app pronto e e aí por que que você precisa de um time para fazer isso? Eh, então eu não sei quanto que a gente não tem que tá, talvez vacinado sobre para responder eh sobre esse tipo de ferramenta também, se é esse nível da provocação.  
**Aurelio Saraiva:** É isso, é web viw, né?  
**Ana Lucia:** também.  
**Aurelio Saraiva:** Eh, assim, eh, beleza, eu faço um prom ali, eu criei uma ferramenta que funcione na web e na web viw dentro do aplicativo funciona igual responsividade, sabe?  
   
 

### 00:21:42

   
**Aurelio Saraiva:** Adap adaptabilidade, né? De acordo com o screen que eu tô usando. Isso dá para fazer, mas não é a mesma coisa aqui nativo, né? Eh, com React pode ela pode aí que tá, ela pode até ajudar, ela pode ajudar a transcrever, sabe?  
**Ana Lucia:** Mas aí ela poderia te ajudar a transcrever em termos de programação pro nativo, né? M.  
**Aurelio Saraiva:** Eh, só que depois de transcrever, né, eh, cada alteração vai ser independente de cada um em um projeto, né? Aí acontece, eh, em que momento que eu digo que aquele componente eu posso, ele tá completo suficiente para eu falar para ir a transcrever para outro componente, né? Eh, porque em algum momento eu vou ter que mexer lá no em uma plataforma, depois eu vou ter que mexer na outra, né? Ou eu vou ter que sempre usar IA para poder inserir uma nova fit nas duas ali, né? Por quê, né? Porque talvez a a IA constru uma estrutura pro na hora da migração, né? Que não seja tão fácil do pessoal entender para dar manutenção depois. Por quê? Eh, porque não tem ninguém que mexeu, foi criado, né?  
   
 

### 00:22:44

   
**Aurelio Saraiva:** Beleza, ela vai criar uma estrutura dentro dos padrões dela, né? Dá pra gente especificar, dá para especificar também, né? Mas ainda assim é um projeto totalmente novo, né?  
**Ana Lucia:** Mas é, e aí só o Zanou, ele ele pesca, né, rápido ali umas coisas e e ele fez muita provocação de a pra gente, ele fez provocação quando eu falei da estrutura do time, quanto desses quantos deves estão usando IA? Ele ele trouxe. Aí eu falei, sinceramente, quase nada, fui honesta, eh, a adução tá baixa e etc e tal. Eu até comentei que eu e Maçã a gente tava falando, eu e Maçã a gente tá pensando como é que a gente fomenta mais isso nos times e tal para trazer. Só que ele foi para vários caminhos assim, ele trouxe Gabi, produto, quanto que vocês estão usando IA para ser mais produtivo, para escrever as histórias e pá e não precisar ter não sei quantos PMs para fazer um trabalho manual? Eh, Masuk, a parte de design, o quanto que vocês estão usando IA na ontem ele tava, ele cismou, ele pegou IA, ele usou a agenda de benefícios para perguntar para todo mundo, porque ele não aguentava mais as mesmas agendas, ele falou no mesmo formato, vamos falar de outra coisa.  
   
 

### 00:24:16

   
**Ana Lucia:** E aí ele cismou de trazer o tema da IA. M.  
**Renato Zannon:** É, para mim isso aí resume.  
**Eduardo Maçan:** Oo.  
**Renato Zannon:** Eh, ele tá fazendo uma pergunta, na verdade, que é eu tô jogando dinheiro fora, né? A gente dev, vocês estão fazendo o negócio mais l\*\*\*\* de graça, sendo que tem um negócio mais fácil de fazer. É isso que tá acontecendo?  
**Sergio Orugian Scudelari Telles:** Угуm.  
**Ana Lucia:** E e assim tem uma clara questão ali de estamos otimizando, né, os nossos recurso.  
**Aurelio Saraiva:** É claramente a gente não tá otimizando porque a gente tem aí, né? A gente até tava na discussão no no fórum de, acho que foi no fórum de príncipe lá, né? Cara, a gente tem ferramenta poderosa aí, com um monte de coisa e a gente não tá usando. A gente usa muito pouco. tá subutilizando ali, pagando ali pro pessoal e subutilizando.  
**Eduardo Maçan:** É, é um pouco o o impacto não é tão grande porque é a gente paga por uso, né? Tipo, se tem 20 pessoas usando naquele mês, a gente vai pagar 20. A gente não vai pagar o preço fechado, pelo que eu me lembro.  
   
 

### 00:25:23

   
**Eduardo Maçan:** Mas, eh, a gente tem uma oportunidade, a gente tá perdendo uma oportunidade, isso sim. E acho que o Aurélio mesmo tava tava comprovando a a utilidade disso, se usado de uma maneira estruturada, né, né? né? Não é aquela coisa que você simplesmente joga as coisas para, ah, a gente tem que instrumentar o repositório com, né? A gente tem que criar ali documentação de apoio que serve pra gente também. Era um pouco do que a gente tava discutindo ontem enquanto eu pude participar. Eh, então tá, acho que isso é uma, tava chamando a Lu paraa gente pensar junto lá sobre isso, porque acho que é uma coisa muito estruturante pra gente fazer e a gente vai precisar meio que primeiro dar eh  
**Sergio Orugian Scudelari Telles:** Чака.  
**Eduardo Maçan:** setar exemplos, demonstrar para as pessoas, olha só o quanto eu fui mais produtivo usando e fazer esses cases e começar também a a cobrar tanto o o pessoal ali na no chão de fábrica quanto multiplicadores ali intermediários entre a gente e essas pessoas para assessorar, porque óbvio que o grupo de principes não vai dar conta de de mentorar todo mundo na empresa, né? a gente vai ter que criar algum mecanismo de multiplicadores e cobrar desse mecanismo que que a gente avance, criar KPI, alguma coisa assim para acompanhar.  
   
 

### 00:26:39

   
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** É, minha sugestão era a gente contratar uma empresa para fazer isso, tá? Maçante, tipo uma maloura ou sabe, alguma alguma empresa especializada, sabe, que a gente pudesse vir, a gente pudesse treinar as pessoas, né, das ferramentas, né, eh, e fizesse os próprios workshop.  
**Renato Zannon:** Ora  
**Aurelio Saraiva:** Eles estão preparados para isso, são treinados para isso, para construir materiais, construir didáticas, né? Eh, a gente podia pensar em alguma coisa nessa linha, tá? eh, do que eh a gente fazer isso de forma artesanal, sabe? Eh, eu acho que pode vir eles e aí depois a gente entra para ajudar dar o impulso, né?  
**Renato Zannon:** É, eu acho que são coisas complementares. Eu gosto bastante da ideia de ter workshops assim, coisa que a gente faz relativamente pouco, né? Eh, a gente faz mais com fornecedores e tal, mas temas de desenvolvimento mais gerais a gente essencialmente não faz. Eh, gosto da ideia porque dá para colocar até como uma oportunidade pro pessoal, né? Tipo, cara, você vai ter contato aí educacional na empresas, vai poder deixar esse print de lado um pouquinho para focar em aprender e se desenvolver.  
   
 

### 00:27:48

   
**Renato Zannon:** E a gente junta isso com eh com alguma questão de divulgação e enfim de de compartilhamento de conteúdo, tal, painel de discussão, alguma coisa no Rends, enfim, para incentivar a galera e mostrar que sabe aquilo lá que você viu no workshop ou workshop que você não foi, mas deveria ter ido, ó, dá pra gente fazer tais coisas aqui e tá ficando para trás se você não quiser.  
**Eduardo Maçan:** né? Tava tava pensando na eh aqui como é que seria uma um envolvimento da Lura e como é que a gente de repente acompanharia e viidiria um sucesso disso. Por exemplo, se a gente eh vai ter um investimento, né? A gente vai basicamente pagar cursos para as pessoas que já estão muito provavelmente produzidos lá por esse pessoal. Aí tem que ver se se tipo a gente não vai dar curso de vibe coding pra galera, entendeu? que não é bem a ideia. A ideia é a gente fazer uma coisa num nível um pouco mais pé no chão e primeiro a gente teria que dar uma avaliada na na qualidade, né, no conteúdo desses caras e depois como é que a gente poderia medir um retorno desse investimento que provavelmente não vai ser tão barato assim.  
**Aurelio Saraiva:** É, mas eu eu não acho que a gente pegaria um conteúdo desse ali, sabe?  
   
 

### 00:29:11

   
**Aurelio Saraiva:** Para mim, eu contrataria uma empresa dessa aí, tá? E construiria um workshop com as nossas necessidades, sabe? Não é pegar um negócio pronto ali, sabe? E jogar aqui dentro. Eu acho que precisa vir mais alguém olhar, eh, entrevistar a gente aqui, entender a nossa necessidade, o que que a gente quer dentro das nossas steack, nossas estruturas, tá? E pedir para eles construírem treinamentos especializados para acreditas, pro nosso ecossistema, tá? Então, não é algo tão tão aberto assim, não, tá? E aí, e para mim assim, eh, o retorno, para mim, o retorno a gente vai ter que medir de qualquer jeito. Ou a gente vai medir com eles ou medir sem eles, sabe?  
**Eduardo Maçan:** Ja.  
**Aurelio Saraiva:** Eu como é que como é que eu vou medir? Como é que eu vou medir se a pessoa ficou mais produtiva com usando o IA ou não? Tipo, eu não faço nem ideia de como é que a gente vai medir que a pessoa tá 30% mais produtiva, né? Sendo que se eh como que a gente mede isso individualmente, né?  
   
 

### 00:30:05

   
**Aurelio Saraiva:** Então, eh, se a gente chega, né, descobrir como que a gente mede que a pessoa ficou mais produtiva de 30% individualmente, né, eh, para mim isso entra como, por exemplo, como no do retorno do curso também, ou seja, se o curso conseguiu fazer que a pessoa ficou ou aquele time, né, ficou mais produtivo, para mim também a métrica de sucesso é igual, né? O ponto é que eu tô tirando eh o treinamento artesanal aqui, né, das lideranças e tô transferido num treinamento estruturado, né, focado, né, em eh mais intencional, né,  
**Sergio Orugian Scudelari Telles:** Так.  
**Eduardo Maçan:** É, daí daí a gente acaba entrando naquela questão de métricas que do meio do ano para cá a gente deu aqui uma esfriada, né, que é Dora e e Space e aquelas outras métricas lá que a gente queria estruturar para justamente para isso. É tanta coisa, gente. Tanta coisa ao mesmo tempo.  
**Ana Lucia:** É, eu continuo acompendo, tá? Dora métricas todo mês aqui com os times e tal.  
**Sergio Orugian Scudelari Telles:** อ  
**Ana Lucia:** Eh, eu dei uma escorregada grande falando de Code Climate, que tem um negócio para atualizar, eu larguei, tem que retomar lá pra gente não perder eh esse acompanhamento de vista.  
   
 

### 00:31:10

   
**Eduardo Maçan:** É, também é o pessoal tá usando, a gente o o pessoal tá usando o code climate, inclusive até na no ciclo de último ciclo de conhecimento, ele foi mencionado várias vezes ali como, mas por exemplo, a gente não  
**Ana Lucia:** M.  
**Eduardo Maçan:** atualizou a ferramenta nova, eles também não não voltaram com isso, que em princípio a a antiga deixar de funcionar em setembro. Eh, eu acho a Code Climate também tá meio que não não vai não vai das coisas assim, nem sei se eles são o quanto eles estão se aguentando enquanto startup lá de de métricas com tanta oferta ao redor deles, né? Mas, mas eu acho que eles ainda são a alternativa que a gente tem e provavelmente a gente vai ter até mais 5 meses para ter a discussão de novo se a gente vai ficar com Code Climate ou se a gente vai seguir com aquela ideia que o Pedro tinha trazido da gente instrumentalizar isso no no próprio quicksite lá. Mas enfim, a gente viajou bastante aqui a partir do do orquestrador, hein?  
**Renato Zannon:** Mas línguas diri que alucinamos.  
**Sergio Orugian Scudelari Telles:** Não é ó, eu tava pensando nisso, mas só uma coisa, né?  
**Renato Zannon:** Eh, Eh  
**Sergio Orugian Scudelari Telles:** Acho que antes da gente deceptim, a gente deveria ter o plano que deveria ser executado, né?  
   
 

### 00:32:48

   
**Sergio Orugian Scudelari Telles:** Tipo, como que a gente acelera as implementações dentro das estruturas de squads usando IA, né? Não é só dar o curso para pra galera. Eu acho que tem que vir de cima para baixo um modelo que que a gente crítica que funcione, né? Eu eu acho que antes de qualquer coisa.  
**Eduardo Maçan:** É, esse é o meu ponto. Acho que o o próprio Aurélio já tava com bastante experiência ali que acho que jáia a gente na época o Leandro também tava trazendo coisas muito similares ali de setup, etc.  
**Sergio Orugian Scudelari Telles:** Uhum.  
**Eduardo Maçan:** até antes de do eh antes de virar feature do das ideias e do dos agentes, ah, vão ter aqui um documento paralelo que tem as definições, não sei o quê, os passos de implementação, de repente esse tipo de coisa passou a ser incorporada nas próprias ferramentas, né?  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Maçan:** Acho que é o natural que aconteça. Acho que tá, já tá na hora, a gente já consegue consolidar ali um conjunto de melhores práticas e pegar um número de pessoas mais experientes ali para refinar e começar a usar.  
   
 

### 00:33:56

   
**Eduardo Maçan:** Ver isso numa numa escala, sei lá, saiu da escala um, vai pra escala 10 e depois vê como é que faz isso para levar pro 100, sabe?  
**Sergio Orugian Scudelari Telles:** Perfeito. E aqui da, voltando no assunto da arquit de disponibilizar experiência para nossos clientes, eu concordo que hoje a gente tem uma dificuldade aqui dentro da SQU, da BU em implementar funcionalidades dentro do app, sabe? Eh, acho que a gente faz muito back end, sabe? sendo bem sincero, então, tipo, no final faltam coisas básicas de experiência, porque, meu, a gente tá resolvendo APIs, mas a gente não tá resolvendo experiência. Eu tenho essa percepção.  
**Eduardo Maçan:** A gente constrói nossos produtos de dentro para fora, né?  
**Sergio Orugian Scudelari Telles:** É, eu não pro fluxo web, Zanão, eu não acho que é dificuldade.  
**Renato Zannon:** Mas você tem a mesma percepção para pro fluxo web, Sérgio?  
**Sergio Orugian Scudelari Telles:** Eu acho que é o que o Maçã falou, é a construção. A gente constrói de dentro para fora. Eu eu acho que existem decisões de experiência que são baseadas na nossa parte de server side, sabe?  
   
 

### 00:35:16

   
**Sergio Orugian Scudelari Telles:** Pelo menos eu vejo aqui na BU, tô falando da da BU, benefícios nas discussões de discovery das squads que eu faço parte como lideran essa técnica.  
**Eduardo Maçan:** E a nossa parte server sideide geralmente é modelada nas restrições de do fornecedor, do negócio, da dos passos que a gente precisa eh completar para seguir um processo que a gente sabe que é engessado para financiamento, etc. Mas a gente fala pouco do como a gente acha que seria uma experiência ideal do do usuário atingir aquele objetivo.  
**Sergio Orugian Scudelari Telles:** Eh, M.  
**Eduardo Maçan:** E começa do ah, a gente tem esses todos esses passos aqui, todas essas burocracias, como é que a gente implementa essas burocracias e depois expõe uma interface pro usuário? M.  
**Aurelio Saraiva:** É o o Mas assim, o ponto o ponto disso aí é que eh se a gente não tem eh aí eu volto no ponto dos componentes, sabe? não tem componentes ou tarefas claras de execuções, né, autocidas, né, eh, o que que o time faz, né? O time vai lá, vamos pegar os benefícios aí, né? Vai ali, aí tem uma tarefa, por exemplo, de analisar dados da data prév. Aí ele mistura na tarefa da analidade da data prévas outras etapas do fluxo ao mesmo tempo na mesma execução para verificar se já executou, se não executou, para pegar dados, um monte de coisa.  
   
 

### 00:36:32

   
**Aurelio Saraiva:** Aí ele mistura tudo. Aí quando eu quero mudar isso na interface já não consigo mais mudar. Por quê? Porque aquela aquela atividade ali, ela tá ela tá tão amarrada a ordem de execução de outras coisas que eu não consigo mover ela pro pro lado, né?  
**Sergio Orugian Scudelari Telles:** Па. Угу.  
**Aurelio Saraiva:** Eh, porque ela depende de uma execução, né? Então, eh, tá muito também ligado à forma como a gente desenvolve, né? E se a gente não acelera, eh, na minha visão, se a gente não acelerar eh uma paralização de como criar essas, digamos assim, atividades, né? tarefa, né, de forma clara, a gente eh a gente sempre vai ter esse problema aí, sabe por quê? Porque o time ele ele tende a fazer o maranhado de chamadas dentro do código, né? por exemplo, eh.  
**Eduardo Maçan:** Pronto. Eu eu acho que a gente já tem o storytelling desse dessa dessa apresentação pro Sérgio. Eh, falar isso que você tá dizendo, eh, colocar essa questão da necessidade dos componentes. E o problema que a gente tem hoje que eles estão entranhados ali com o fluxo e fala: "Olha, esse é o caminho IA ou não Ia, eh, mesmo que a gente não fosse usar IA, a gente ia precisar  
   
 

### 00:37:40

   
**Eduardo Maçan:** fazer isso para ser mais racional. Se a gente quer colocar IA no meio, aí sim a gente precisa ter essa padronização.  
**Aurelio Saraiva:** É, então é esse que é o ponto, sabe? Assim, para mim, o o ponto, né, até como foco talvez, é a gente acelerar, né, eh a a padronização e os compadronização das coisas, definir padrões das coisas, assim, sair da livre criatividade que o time tem eh muito alta, né, e começar a delimitar um pouquinho mais a criatividade do time, eh, no bom sentido, né, mas para criar essas caixinhas mais eh, claras, de execução, né? Uma vez que eu tenho essas coisas mais padronizadas, mais estruturadas, né? Aí sim a IA consegue vir ajudar a gente, sabe? Agora, se cada um começar a desenvolver coisa diferente, a IA não vai ajudar muito. Por quê? Porque cada hora ela vai alucinar com uma arquitetura diferente.  
**Sergio Orugian Scudelari Telles:** É, um exemplo que teve também benefício foi, por exemplo, a autenticação dos dos clientes, né? a gente criou aqui dentro. A gente deveria ter criado um componente global e a gente chama mais componente.  
   
 

### 00:38:55

   
**Aurelio Saraiva:** Ah, isso foi uma decisão eh eh consciente, tá?  
**Sergio Orugian Scudelari Telles:** Então, não, eu sei, mas é que são decisões assim que a gente vai fazendo e a gente não chega no estado que a gente deveria, sabe?  
**Aurelio Saraiva:** É pelo o tempo o tempo que a gente tinha ali.  
**Sergio Orugian Scudelari Telles:** Eh, essa não é uma, tem outras, é, se a gente for enumerando. E e isso dá exposto.  
**Aurelio Saraiva:** É, tá dos bacários.  
**Sergio Orugian Scudelari Telles:** E e aí quando eu vou discutir com os devs uma solução, eles sempre querem fazer o puxadinho, eles nunca querem fazer a solução que deve ser feita, sabe? Por exemplo, teve uma discussão ontem que eu entrei para ver um problema e aí dentro da solução, cara, eles estavam reutilizando o BPL.  
**Eduardo Maçan:** Yeah.  
**Sergio Orugian Scudelari Telles:** Aí, aí por que que eles não criaram novo? porque eles teriam que fazer via código os passos da jornada para que o cliente tivesse uma experiência adequada. E isso, meu, eles vão puxando uma coisinha, uma coisinha, uma coisinha e vai virando cultura deles, sabe?  
   
 

### 00:39:43

   
**Sergio Orugian Scudelari Telles:** A gente tem que tomar cuidado como liderança nessas decisões, né? É, é o que eu sinto do time de benefícios. Mas voltemos.  
**Eduardo Costa:** É, é, eu acho que é meio cultural, não só de engenharia, mas até negócios, que é a questão da, acredita ser várias mini empresas, sabe? A questão da minha área, minha BU, ela é a minha prioridade, etc. E esses casos de não ser uma primeira escolha a ter um componente que pode ser usado em outras estruturas é uma coisa é meio enraizada que a gente realmente precisa melhorar. Eu acho que de uns tempos para cá a gente evoluiu, principalmente e em como foi desolvido o novo a esteira de benefícios, apesar desses exemplos aí que a gente poderia ter externalizado como dados bancários e autenticação, mas a gente trabalhou para criar uma esteira baseada em componentes que fossem reutilizados, etc. Então, acho que tá havendo uma mudança, mas eu vejo isso muito enraizado mesmo, né? A a e e tudo bem. Acho que nesse fórumo aqui a gente sempre tem essa preocupação de de como algum desenvolvimento ele vai ser usado de forma geral, mas eh acho que tem que ser um pensamento que tá dentro do time também, né?  
   
 

### 00:40:56

   
**Eduardo Costa:** Eh, sei lá, o pessoal de benefícios e home, eles estão muito preocupados em entregar aquela experiência para o produto. Eh, e essa é a prioridade, por mais que eh a solução não vai ser reaproveitada em outros contextos. Então, acho que tem essa parte de melhorar também. E aí eu concordo, uma vez que a gente incentiva mais esses componentes, acho que isso vai eh acho que vai entrando na cabeça de todo mundo e e passa a ser uma solução mais mais comum assim no dia  
**Eduardo Maçan:** É, para isso funcionar, atravessando zon rapidinho, para isso funcionar, a gente precisa ter produto e negócio on board, porque se chegar e falar lá, ah, não, a gente vai gastar duas semanas a mais para fazer uma coisa agnóstica.  
**Eduardo Costa:** a dia.  
**Eduardo Maçan:** duas semanas até pouco, mas vamos falar assim, não, vamos resolver o problema. Eh, depois a gente pensa em agnóstico, né? Assim, não dá pra gente só como engenharia, pelo menos hoje, eu acho, a gente não sei se a gente tem essa força para terminar que isso seja feito dessa maneira sozinho.  
**Ana Lucia:** Ah, mas eu externalizei essa minha indignação numa outra agenda de Time Cross.  
**Renato Zannon:** Eh, não, eu ia só na verdade concordar fazer eco com um ponto que o horário convocou antes, que é, eu acho que isso é falta de constraint.  
   
 

### 00:42:12

   
**Renato Zannon:** Quando você dá muito pouca constraint pro time, ele vai pro pra solução de menor esforço necessariamente, assim. Eh, eu acho que é natural do ser humano porque tá sendo cobrado da sprint que ele tem que entregar parada. Então ele vai dentro das conscientes que ele tem, ele vai fazer o que que ele consegue resolver com menor esforço. A não ser que seja uma pessoa muito disciplinada, muito cara, não, eu quero resolver isso aqui do jeito certo e tal, então eu vou colocar uma energia adicional. Mas via de regra, as pessoas não fazem isso. Não acho que é exclusivo de benefícios. Veja assim em todos os times. Eh, vejo isso nas nos agentes, inclusive se você não coloca os constraint set, ele vai fazer a maior gambar do mundo. Eh, então eu acho que vai um pouco da gente realmente estabelecer esses padrões e deixar esses padrões como claros, como um requisito, né? e ter exemplos de como isso é implementado na prática do tipo, já teve situações assim, por exemplo, teve um caso, se uns dois, três meses atrás que o time de home finim eh queria reusar a nossa interface de login, né, que subir uma interface de login. Eh, só que eles queriam, sei lá, trocar um texto, né, o texto, sei lá, não se aplicava case deles.  
   
 

### 00:43:26

   
**Renato Zannon:** Aí queria cursomizar e queria tirar um botão, um negócio assim. E eles estavam considerando implementar um projeto do zero para isso, um login home fin, eh, só para poder trocar o texto e tirar o botão. Gente, tem um tem uma tela de login. Vamos reusar a tela de login. Ah, mas ela tem essa coisa que a gente não precisa, vamos pensar em como parametrizar, né? Vamos ver como é que dá para fazer, como que não dá. Eh, ah, mas isso já foi feito, você tem algum exemplo e tal. Gente, lê o código. Sei lá, mano. Não, não é possível que isso seja impossível de fazer, sabe? Tudo bem, eu não fiz ainda, não tem um exemplo de código para dar, mas, tipo, é código. Vamos ler. No fim das contas, eles discutiram lá, acharam que ia ser muito complicado, tiveram a tela igual agora. Não é tão importante assim, mas eles teriam considerado fazer uma tela de login nova por causa disso. Eh, então eu acho que tem um pouco do not invented here. A galera não sabe ler código, não sabe, sabe? se virar num ambiente existente, então prefere fazer do zero pro seu local, pensando só em si.  
   
 

### 00:44:29

   
**Renato Zannon:** E acho que a gente tem que ter muitos contraexemplos para fazer com que a galera não vá para esse caminho.  
**Eduardo Maçan:** Bom, eu só levantei mesmo para dizer que essa história de não sabe ler código é uma das coisas que a I ajuda bastante. Se esses dias atrás eu peguei o, eu tava pedindo ajuda lá para tentar entender o o corpo. Eu peguei lá o baixei aqui, falou: "Ah, me explica o que isso que faz, me explica não sei o quê". E aí ele, por mais que tinha um monte de coisa que era baboseira, os caminhos para eu começar a olhar, ele foi dando. Então assim, isso é uma das coisas que a gente, eu acho que tem um potencial muito grande já de incentivar as pessoas a usarem IA para pra gente levar a barra, né? M.  
**Renato Zannon:** Ora  
**Ana Lucia:** que a gente definiu nessa reunião? Eh, olha, pra nossa sorte, eu olhei a agenda do Sérgio, não tem espaço semana que vem.  
**Eduardo Maçan:** Bom,  
**Aurelio Saraiva:** fevereiro.  
**Ana Lucia:** Eh, aí, né?  
**Aurelio Saraiva:** Ja.  
**Ana Lucia:** Aí eu eu vou eu tenho com a saindo aqui, vou vou falar um pouco disso com ela. Eh, mas eu acho que a gente precisa começar a trabalhar no material.  
   
 

### 00:45:49

   
**Ana Lucia:** E aí eu não sei como que vocês sugerem a gente evoluindo essa visão do Aurélio, né, em conjunto aí de solução.  
**Aurelio Saraiva:** É, eu tentaria jogar isso para ainda para para fevereiro, tá?  
**Eduardo Maçan:** Oh. Eh,  
**Aurelio Saraiva:** Eu acho que a gente tem um dia aí a gente vai levar o negócio mais ou menos, tá? Por mais que dá para levar pra discussão lá, mas eu acho que não vale a pena, tá? Eu acho que que a gente não vai sair com grandes ali, tá? Se a gente puder deixar pro próximo. E aí sim, eu acho que aí sim a gente leva uma umaal de orquestação, estrutura de tarefas, né? Essa parte de catálogo de componentes de interfaces autoconidos, né? Mais estruturados, né? a gente pode levar alguma coisa mais mais bem planejada, tá?  
**Ana Lucia:** Eu acho que ele não vai topar, tá?  
**Aurelio Saraiva:** Não sei. Me parece que tá semana para cá. É, não. Beleza. Eu t que tô dizendo que eu se a gente puder dar o Miguel aí.  
**Ana Lucia:** É, eu acho que ele vai ter ansiedade de falar: "Não, mas eu quero minimamente participar do que vocês estão discutindo, eu acho."  
   
 

### 00:46:49

   
**Ana Lucia:** Mas eu vou ver aqui e eu falo com vocês depois.  
**Aurelio Saraiva:** Tá.  
**Ana Lucia:** Yeah.  
**Aurelio Saraiva:** Marca 7 da manhã.  
**Eduardo Maçan:** E anyway, eu acho que E anyway, eu acho que assim, a o resumo aqui já provavelmente vai ter uma um pouco do que a gente falou que seria legal colocar no material.  
**Aurelio Saraiva:** Ele tá acordado. Ah.  
**Eduardo Maçan:** a gente pode começar por por que sair aqui do resumo do Gemini e depois ir evoluindo.  
**Ana Lucia:** Ele até citou foundation usando. Ele é porque eu acho que esse orquestrador, esse negócio aí, isso aí é foundation, né? Que depois cuida. Eu falei: "Não sei, Sérgio, a gente não defini porque a gente tem que ter um só, né? Ele  
**Eduardo Maçan:** M.  
**Ana Lucia:** tá tá tá tá assim, entendeu?  
**Renato Zannon:** É positivo. M.  
**Ana Lucia:** Né? Pelo menos agora ele sabe o nome das áreas, né? Ele quer centralizar. Vamos ver pro lado positivo.  
**Aurelio Saraiva:** Pelo menos ele sabe que falation é coisa de uma coisa só na empresa, né?  
**Ana Lucia:** Entendeu, né?  
**Eduardo Maçan:** É fácil, é só pôr no crivo. No.  
**Ana Lucia:** É só pôr no crimo.  
   
 

### 00:48:00

   
**Ana Lucia:** Ai, meu Deus.  
**Eduardo Costa:** Fala isso não.  
**Aurelio Saraiva:** Não, não, não, não fala essas frases aí em nenhum lugar.  
**Ana Lucia:** Aí o que a gente quer enfiar lá que faz sentido, a galera não quer ontem, Edu, aquela discussão de reestruturação.  
**Eduardo Costa:** É.  
**Ana Lucia:** Do nada o André não, porque isso não é crível, cobrança e não sei o quê.  
**Aurelio Saraiva:** Ah, ah, você não queria orquestrar fluxo aí dentro?  
**Ana Lucia:** E eu eu uma de assim, sabe? Tendo o que controlar.  
**Eduardo Costa:** Quero questrar só a parte boa, né?  
**Ana Lucia:** M. É, a parte da cobrança ele não quer não.  
**Eduardo Maçan:** Так.  
**Ana Lucia:** Tá bom, gente. Então, a gente vai se falando assim, mas eu tô com dúvida, eh, só 5co minutinhos aqui, eh, sobre essa agenda e e os outputs. A gente segue no foco da questão do orquestrador. Esse é o nosso objetivo. E aí, se sim, meu ponto é como é que a gente consegue talvez combinar pra gente ir de fato evoluindo. Eu eu sinto que estamos evoluindo muito devagar nessa discussão. Não sei a visão de vocês. E eu sinto que a gente de uma semana para outra quase não evoluindo o tema.  
   
 

### 00:49:09

   
**Eduardo Maçan:** É, eu eu acho, cara, eu não lembro que acho que umas duas atrás a gente falou de pôr um diagrama já do que seria esse orquestrador e eu acho que tá na hora da gente fazer isso e falar e se provocar. Isso daqui é o design que a gente vai mostrar. E aí fala: "Não, não é porque tem esse esse problema. Então vamos resolver esses problemas aqui e atualizar o design pra gente mostrar. Acho que tá faltando só essa concretização. Acho que no geral a gente sabe que tem que ter os módulos, que tem que ter a separação, que a lógica tem que ser interna, tem que ser simples.  
**Aurelio Saraiva:** Uhum. É, no geral, no geral a gente tem, tá, o diagrama que eu trouxe ali, tem que evoluir um pouco mais ali, né? Mas a gente tem alguma algumas coisas já, tá? Eh, o ponto é que a gente não fechou algumas coisas ainda porque eh tá com uma dependência minha aí com umas poc que eu tô fazendo, sabe? Tô fazendo po aí de solução, né? Eh, porque assim, muitas coisas estão meio que amarrada a solução. Eu tô preciso validar algumas coisas aí, tá?  
   
 

### 00:50:09

   
**Aurelio Saraiva:** E aí meio que eu não tive tempo na semana aí porque tem um monte de material para fazer paraa semana que vem, né? Então, da semana passada para essa realmente não evoluiu, né?  
**Eduardo Maçan:** Pois é.  
**Aurelio Saraiva:** Mas das outras a gente caminhou bastante, tá? Outro que eu acho aqui que a gente tem que ter outros temas aqui, não só orquestrador, tá? Paraa gente discutir, eh, porque me parece que a gente tá com foco aqui só do orquestrador, mas a gente tem que andar contra as coisas em paralelas aqui também, né? Em parâmetro.  
**Eduardo Maçan:** É, mas acho que tal a questão do time box que a gente tinha colocado, a gente tinha colocado um time box de quatro sessões. Eh, acho que a gente já estourou esse esse time box. A gente tem que de repente, não sei se a gente, eu gostaria de ver um assunto mais ou menos eh avançado pra gente ter um output antes de passar pro próximo. É, de repente a gente passa a régua nesse ponto, vai para um próximo assunto e depois retoma.  
**Renato Zannon:** É, eu acho que uma das dificuldades desse assunto aqui é o fato de ter dependências, né? Eh, do tipo, a gente vai discutindo e pr meio que vai percebendo pré-requisitos que a gente precisaria já tá resolvido para conseguir finalizar esse assunto.  
   
 

### 00:51:23

   
**Renato Zannon:** Por exemplo, esse tema das tarefas, de como definir o que que é uma tarefa e quais são os os outputs bem definidos. Eh, talvez a gente possa dar um um suitch para falar disso, porque aí a gente continua na mesma temática, mas ajuda a definir melhor algo que é mais concreto, tem tem mais clareza de como daria para fazer.  
**Aurelio Saraiva:** É que nem na última discussão. Discussão a gente tava falando de orquestrador, mas a gente tava discutindo sobre eh fluxo de interface versus fluxo de negócio, né? Sabe que o orquestrador deveria orquestrar telas ou orquestrador deveria orquestrar regras de negócio. Regras de negócio. Não, a gente tava entrando na discussão inclusive de o que que deveria estar dentro do orquestrador, regras de negócio e o que que era regras de negócio, né? Então assim, tem muita coisinha que a gente tá tá discutindo que a gente não sabe como responder, né, ainda.  
**Renato Zannon:** M. Sim. É, mas assim, eu concordo que a gente eventualmente vai ter que passar uma régua e talvez a gente não tenha todas as respostas, né?  
**Aurelio Saraiva:** E aí um tempo vai puxando o outro, né?  
**Renato Zannon:** Por exemplo, essa discussão que olhando retrospectivamente, nessa discussão de semana passada, talvez é um tipo de coisa que a gente vai ter que descobrir na prática onde definir essa linha aqui, né?  
   
 

### 00:52:34

   
**Renato Zannon:** Eh, e vai precisar de exemplos e tal e talvez a gente seja um pouco inconsistente e ficar, ah, put, aqui ficou uma m\*\*\*\*, tal. Cara, faz parte. Eh, mas pelo que a gente tá Sim, sim, eu sei, eu sei.  
**Aurelio Saraiva:** É, mas aí o mas é o ponto é que a gente ficou, por exemplo, uma reunião inteira falando, uma hora inteira falando praticamente disso. Sim. A e aí e aí o time box que a gente tinha, por exemplo, para estabelecer, né?  
**Renato Zannon:** E Uhum.  
**Aurelio Saraiva:** alongou e a gente não discutiu o foco para poder terminar o negócio, né?  
**Renato Zannon:** O que eu tô pensando é se a gente consegue até olhando para trás o da anterior, se a gente não consegue extrair uma decisão ali que é, cara, eh, a gente decidiu que definir essa linha é muito teme para agora, a gente não tem informação suficiente, mas tem alguns eh sei lá, alguns guidelines básicos aqui que a gente conseguiu extrair e definir para ter esse output.  
**Aurelio Saraiva:** Ah, para mim daria já para tirar o output. Para mim, a gente poderia deixar claro ali com o orquestrador orquestra tarefas. Aí depois a gente tem que talvez definir o o que que que é qual que é o limite da tarefa, né?  
   
 

### 00:53:35

   
**Renato Zannon:** Uhum. Uhum.  
**Aurelio Saraiva:** Porque se a gente fala que tá orquestrando tarefa, a gente meio que tira algumas coisas de regras de talvez de risco ou regras de orquestação de eh coisas mais complexas que não deveriam estar ali, né?  
**Renato Zannon:** Sim. Угуm.  
**Aurelio Saraiva:** Ou seja, eu tô orquestrando tarefas, né? Eh, do negócio para originação, né? Quem tem a regra de risco, né, tá dentro dessa tarefa. O que que ela tá fazendo? Não sei, não faço ideia. Uma caixa preta.  
**Renato Zannon:** О.  
**Eduardo Maçan:** Eu gosto da ideia da gente fechar ali um um milestone e depois falar assim: "A partir daqui a gente já decidiu, o que falta decidir próximo passo é isso daqui adiante." Ah, quem que quem é que pode então dar uma uma olhada no que a gente tem lá?  
**Aurelio Saraiva:** Ah.  
**Eduardo Maçan:** Eu eu vou ter que dar uma olhada de qualquer jeito, porque eu perdi umas reuniões, mas para consolidar eu posso tentar fazer isso se vocês me ajudarem com as informações que eu perdi ali.  
**Sergio Orugian Scudelari Telles:** M.  
**Eduardo Maçan:** Não teve, não foi tudo gravado.  
   
 

### 00:54:55

   
**Renato Zannon:** É, eu acho que gente que nem gravou, né? né?  
**Aurelio Saraiva:** No, no.  
**Renato Zannon:** Eu posso tentar escrever um resumo do que eu lembro e a gente e a gente evoluir no canal.  
**Eduardo Maçan:** Boa. A gente faz uma, a gente faz esse comit. Beleza, vai ser bom.  
**Aurelio Saraiva:** É, quiser pode fazer junto aí, a gente pega ali ponto que a gente define esse ponto eh tudo que precisa, tá?  
**Renato Zannon:** Что?  
**Eduardo Maçan:** Valeu, gente.  
**Aurelio Saraiva:** Mas a gente precisa começar a pensar em outros temas aqui, tá, gente? Eh, assim, não dá pra gente esperar assim eh assim terminar um tema para começar a avançar. Tem coisas que a gente pode estar avançando em paralelo aí, né? Não necessariamente tá aí discutindo, tá?  
**Eduardo Maçan:** Sì.  
**Aurelio Saraiva:** Senão a gente vai ser fal, né?  
**Eduardo Costa:** Que que você tem em mente? Só rapidinho de curiosidade, só no Twitch.  
**Aurelio Saraiva:** Não, não tenho, não tenho, não tenho.  
**Eduardo Maçan:** Eu acho que  
**Eduardo Costa:** Ah, tá beleza.  
**Aurelio Saraiva:** Aí que tá.  
**Eduardo Costa:** Achei que tinha alguma coisa já.  
   
 

### 00:55:48

   
**Aurelio Saraiva:** É, aí que tá.  
**Eduardo Costa:** Beleza, beleza.  
**Aurelio Saraiva:** Não tenho o que, o que que mais a gente vai discutir aqui, sabe?  
**Eduardo Costa:** Não concorda.  
**Aurelio Saraiva:** Beleza, tem um monte de coisa, mas eu não consigo imaginar o que que a gente vai discutir aqui, se são coisas pequenas, são coisas grandes, né? Acho que a gente precisa começar a trazer temas para discussão eh de opções, né?  
**Eduardo Costa:** Beleza. Aí tem coisas que já são dores no dia a dia, tipo essa questão do uso de a, né, que a gente poderia estruturar alguma coisa. Então tem várias coisas para colocar esforço.  
**Eduardo Maçan:** tem e acho que até a própria outra coisa que também tá sendo bem cobrada ali e acho que a gente vai começar a conversar sobre é a estrutura de vai não se assustem com o que eu vou dizer,  
**Aurelio Saraiva:** Так.  
**Eduardo Maçan:** né? Estrutura de tribos, mas mais pensando assim dos limites, as responsabilidades, o que fica onde, se a gente tá com a com a estruturação certa e qual que é o produto que a gente quer, né, que é uma outra discussão eh prévia muito importante pra gente saber que tipo de estrutura arquitetural e de design organizacional a gente precisa ter.  
   
 

### 00:56:46

   
**Eduardo Maçan:** Então eu acho que de repente uma revisão, eu ia até sugerir um um esquema de domain mapping que eu que eu usei lá na na OLX como parte desse trabalho pra gente levantar todas essas dependências, todas as responsabilidades que estão dentro e fora das tribos e ver qual que seria a melhor maneira da gente organizar isso arquiteturalmente falando, de forma alinhar com o fluxo de de de o stream de valor, né? Essa é uma coisa que para mim tem um componente organizacional muito forte, um componente de produto muito forte e um componente de arquitetura fortíssimo, porque essas coisas tem que estar alinhadas. Esse é um tema que eu acho que a gente tem que debater bastante aqui, mas se não temos comentários, eu vou indo paraa prag,  
**Renato Zannon:** Só, só uma última pergunta, na verdade, eh, a gente mantém a da semana que vem, é só porque tá com tá em cima do do breakfast.  
**Eduardo Maçan:** tá?  
**Sergio Orugian Scudelari Telles:** É Faz  
**Eduardo Maçan:** Vamos manter, né? Tipo, a gente fora, ali. Ah, tá. Vamos mudar o o dia então para quarta-feira. Será que tem alguma coisa? Deixa eu ver. Não, quarta-feira também tem.  
   
 

### 00:57:59

   
**Aurelio Saraiva:** Tem Tal.  
**Eduardo Maçan:** Tá, ó.  
**Renato Zannon:** Quarta-feira tem um tal para ser às 8 teria que ser na terça ou segunda.  
**Eduardo Maçan:** Vamos embora.  
**Sergio Orugian Scudelari Telles:** na sexta, né?  
**Eduardo Maçan:** É, mas aí, tipo, na terça a gente tem a vantagem de pelo menos uma parte tá tá tá na mesma sala. Acho que é legal isso.  
**Sergio Orugian Scudelari Telles:** Fechou.  
**Renato Zannon:** Você vê nisso impor, orélio.  
**Eduardo Costa:** Beleza.  
**Aurelio Saraiva:** Sì.  
**Eduardo Maçan:** Você vem.  
**Renato Zannon:** Ah, então é, lembra, tava lembrando que você falava que ia vir, ó.  
**Sergio Orugian Scudelari Telles:** Que legal.  
**Eduardo Costa:** Ué, achei aqui não viria.  
**Aurelio Saraiva:** Não vou. Sim. Ganhou esse fevereiro, março, abril.  
**Eduardo Maçan:** А  
**Renato Zannon:** Muitas milhas, muitas milhas.  
**Eduardo Costa:** É sério?  
**Aurelio Saraiva:** Sim, sim. Eu devo ir devo ir todos aí.  
**Eduardo Costa:** Tá bom. Ele vai vir junto com o Sérgio, um do lado do outro ali na executiva, tal.  
**Aurelio Saraiva:** Executivo. Não, sai caro.  
   
 

### 00:58:53

   
**Eduardo Maçan:** movia.  
**Aurelio Saraiva:** Sai caro. Executivo. Só olhei pegar a passagem Vionfly lá, né? sair 30.000 é muito, por exemplo, que o Sérgio, ele vai de vai de executivo, né?  
**Eduardo Costa:** Eu sempre olhei assim, tipo, a executiva paga só viagem inteira assim. Eu falei: "Pô, não fala, não faz sentido nenhum, é muito caro." Eu eu às vezes fico pensando, mesmo se eu tivesse dinheiro, eu ia ficar com dó de gastar, mas se eu tivesse muito aí, talvez eu gastaria.  
**Aurelio Saraiva:** Ele precisa de um lugar pro outro.  
**Eduardo Costa:** É, sim, sim.  
**Aurelio Saraiva:** É, ele vai lá fica mandando mensagem de Slack e tarefa para as pessoas dentro do avião.  
**Eduardo Costa:** Ele vai trabalhando, descansa, né?  
**Renato Zannon:** อ  
**Eduardo Maçan:** O máximo, o máximo o máximo de luxo que eu que eu que eu tenho é ônibus leito daqui pro Paraná.  
**Eduardo Costa:** Pô, e a internet Amen. dele funciona? E você lá no trem? Nada, né?  
**Aurelio Saraiva:** Nada, eu tava em terra, né, que ele tava no avião.  
**Sergio Orugian Scudelari Telles:** อ  
**Aurelio Saraiva:** Não, a única coisa que eu consegui lá no no offline lá é conseguir passagem eh prioritária, né? Aí eu não possível pegar as filas todas.  
**Eduardo Maçan:** Bom, pessoal, vou indo nessa lá para que tá passado pra próxima.  
   
 

### A transcrição foi encerrada após 01:00:11

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
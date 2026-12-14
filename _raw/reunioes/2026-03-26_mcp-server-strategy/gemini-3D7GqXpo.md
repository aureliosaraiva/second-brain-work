# ð Observações  

 26 de mar. de 2026

## MCP - Server Strategy

Convidados [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Lucas Oliveira Bispo](mailto:lucas.bispo@creditas.com) [Danilo Chicale](mailto:danilo.chicale@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Willian Dos Reis](mailto:willian.reis@creditas.com)

Anexos [MCP - Server Strategy](https://www.google.com/calendar/event?eid=M3UyNTE0dTg2NnM3Z3JmaDNhZms5NWluMTggdGhpYWdvLmdvbmNhbHZlc0BjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.nkxdi64e2cie) 

  

### Resumo

A discussão sobre a integração de MCPs em Engenharia e a padronização pela MLE Foundation revelou preocupações críticas de segurança, latência e autorização para o uso do Fast MCP e a necessidade de definir o escopo de aplicações.  
  
**Integração de MCPs e Responsabilidades**  
A Engenharia e a MLE Foundation debateram a definição de responsabilidades para a construção e padronização de MCPs, destacando que a experiência prática com o Fast MCP indicou a necessidade de uma solução mais robusta para escalabilidade produtiva. A decisão foi de evoluir esta discussão em uma Architecture Decision Record (ADR) para padronizar o tema.  
  
**Segurança, Domínio de Dados e Latência**  
Preocupações cruciais foram levantadas sobre segurança, especialmente sobre quais aplicações podem expor uma Tool (TU) e a definição dos domínios de dados nas aplicações integradas. A questão da latência do Light LLM foi mencionada, sugerindo a necessidade de testes para avaliar a performance.  
  
**Autorização e Estratégia de Curto Prazo**  
A necessidade de delimitar o uso de MCPs de serviço para o IA Factory e a dificuldade de autorização para agentes autônomos foram pontos centrais. Foi sugerido utilizar o Fast MCP no curto prazo para acelerar a experimentação e gerar aprendizado, mas reconhecendo a necessidade de uma solução de MCP dedicada para escalabilidade futura.

### Detalhes

  - **Discussão de MCPs e Responsabilidades de Engenharia e MLE Foundation**: Thiago Goncalves iniciou a discussão sobre as MCPs (Model-Controller Plans), destacando a falta de uma direção clara sobre como integrá-las às áreas de Engenharia. A preocupação central é definir a responsabilidade da Engenharia na construção das MCPs e a responsabilidade da MLE Foundation em definir e apoiar a padronização, o formato de comunicação, os níveis de permissionamento, as restrições de funcionalidade e a governança. Atualmente, existem mecanismos para fazer isso em um nível granular dentro do Light LLM, mas são necessárias evoluções. Thiago Goncalves também mencionou os testes e experimentos feitos pela equipe de MLE com o Fast MCP, e a experiência prática de Danilo Chicale (Dan) no contexto de CX (Customer Experience) e Collection. Essa experiência, embora tenha acelerado o processo, indicou a necessidade de uma solução mais robusta para escalabilidade produtiva. O objetivo é iniciar esta discussão para, em seguida, evoluir para uma ADR (Architecture Decision Record) e padronizar o tema ([00:00:00](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.9jryt517rpib)).
  - **Evolução da Discussão para ADR e Preocupações de Segurança e Domínio de Dados**: Felipe Dias informou que já havia subido uma ADR no dia anterior para centralizar a discussão, e Aurelio Saraiva (Aurélio) já havia adicionado alguns pontos, com o intuito de incluir os resultados desta reunião na ADR. Felipe Dias levantou preocupações importantes, alinhadas aos comentários de Aurelio Saraiva na ADR, sobre quais aplicações poderão expor uma Tool (TU). Outra preocupação crítica é a definição dos domínios de dados, uma discussão levantada por Mirela, no contexto das aplicações integradas nos fluxos construídos no Link Flow ou em nível de código. Felipe Dias também mencionou preocupações de latência ao revisar o APM do Light LLM, notando a existência do "AI Gator", um concorrente que, segundo o marketing, é significativamente mais rápido (cerca de 50 vezes) que o Light LLM, e questionou a influência desse 'gator' no gargalo das aplicações ([00:01:42](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.zf9dmu8rt6op)). Um último ponto de preocupação, também comentado por Aurelio Saraiva na ADR, é a segurança, especialmente após um incidente com o Light LLM. Sugeriu-se a necessidade de validações de segurança adicionais, uma vez que o Light LLM atua como o \*gateway\*, e mencionou a proposta de utilizar o trabalho de doutorado de Felipe Dias como uma camada de validação. Questionou-se se expor o serviço para a web (como discutido em uma \*inerson\*) seria um caminho adequado, dada a preocupação com ataques de \*supply chain\*, ou se seriam necessárias opções ou validações adicionais ([00:03:16](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.q1sjqsr7s3fk)).
  - **Definição de Escopo e Critérios de Uso para MCPs de Serviço no IA Factory**: Aurelio Saraiva reforçou a necessidade de delimitar o uso das MCPs de serviço para o IA Factory. Ele fez uma distinção fundamental: uma coisa é liberar MCPs para o IA Factory realizar experimentos em um ambiente controlado de Engenharia, e outra é liberar MCPs para uso irrestrito. As MCPs devem ser usadas em nível de Engenharia pelo IA Factory. A preocupação é que, se liberadas sem controle para, por exemplo, o time de BPX PTO para experimentos, elas estariam disponíveis em produção, permitindo a consulta de dados de \*person\* sem o controle de permissão adequado, o que poderia levar ao acesso a dados em produção ([00:04:44](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.ia48epm0iyoh)). Aurelio Saraiva enfatizou a necessidade de definir critérios claros sobre \*onde\* usar as MCPs e \*quem\* pode utilizá-las. Ele também destacou a importância de definir critérios para determinar quais aplicações devem ou não ter uma MCP, argumentando que nem todas as aplicações deveriam ter uma. A definição desses critérios pode permitir que o \*design\* de uma aplicação já explicite a necessidade de uma solução de MCP, talvez utilizando \*templates\* prontos no Kotlin que exponham esses processos, evitando iniciativas separadas para MCPs após a criação da API ([00:05:41](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.kqeowfhvfi6x)).
  - **Segurança e Propagação de Acessos**: Aurelio Saraiva reiterou a preocupação com a segurança, especificamente sobre como a propagação de acessos será tratada, desde a camada do agente até as aplicações. É crucial ter um desenho claro de toda a autenticação, pois expor uma MCP de forma simples (como adicionar um SDK) pode abrir o acesso de forma ampla, sem visibilidade sobre a camada de segurança até o MCP ([00:06:43](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.mbb4uzkrfpm4)).
  - **Estratégia de Curto Prazo e Uso do Fast MCP**: Aurelio Saraiva sugeriu que, no curto prazo (mais de seis meses), a estratégia deveria ser utilizar o Fast MCP através do Open API. Ele expressou ceticismo em relação à criação imediata de uma solução de MCP nos repositórios das aplicações, dada a pouca visibilidade sobre como as MCPs deveriam ser construídas e o fato de que as equipes de desenvolvimento estão sobrecarregadas. Por exemplo, o time que cuida de \*person\* está focado em modernização e não conseguiria priorizar o desenvolvimento de MCPs. Assim, a alternativa seria o IA Factory fazer o \*inner source\* para o MCP, ou usar o Fast MCP via Open API. Esta é uma discussão crucial para definir a estratégia de curto prazo ([00:07:52](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.1s3l2bwbffjy)).
  - **Riscos de Autorização ao Usar o Open API e a Necessidade de Identidade de Agente**: Renato Zannon (Zanon) levantou discordâncias sobre o uso de uma ponte sobre o Open API, principalmente devido aos riscos associados à autorização ([00:07:52](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.1s3l2bwbffjy)). Ele diferenciou a autorização que o Light LLM pode fazer (expor ou não uma TU para um agente) do nível de permissionamento e do ator que executa as ações em nível de API dentro da Creditas, uma vez que a TU está exposta. Se uma Tool de atualização genérica for exposta e usada via Fast MCP, ela se transforma em uma chamada de API para um serviço, como o de \*person\*. A questão crucial é: qual usuário está fazendo essa chamada e qual o nível de permissão dele ([00:09:10](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.7tbq30aqh2wl))? Renato Zannon explicou que, em casos de uso humano, o modelo de autorização envolve a delegação de acesso (como o OAuth usado pelo ChatGPT), onde o usuário autoriza o serviço MCP a fazer requisições em seu nome. Contudo, em casos totalmente autônomos (ex: um agente conversacional interagindo com o cliente), não há uma pessoa para autorizar o acesso. O caminho mais natural seria criar uma aplicação, mas isso envolveria um agente autônomo com acesso de aplicação, e atualmente não existe autorização granular para acesso de aplicação. Uma solução de curto prazo poderia ser um acesso em nível de consultor para a máquina, mas é necessário discutir mais a fundo ([00:10:30](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.7q4ch8zhri0c)).
  - **Discussão sobre o Nível de Autorização e o Trade-off entre Fast MCP e MCP Explícito**: Renato Zannon enfatizou que, dependendo da solução de autorização necessária, o cálculo muda entre ter uma camada explícita de MCPs com \*tools\* bem definidas e simplesmente fazer um \*de-para\* do Open API ([00:10:30](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.7q4ch8zhri0c)). Como as APIs tendem a ser genéricas em serviços como \*person\*, isso concede muito poder a um agente sem autorização granular. Ele se sentiria mais confortável com uma \*tool\* de "atualizar dados de contato" do que com uma genérica "atualizar \*person\*". Aurelio Saraiva concordou que essa questão de rastreabilidade, autenticação do usuário e como a informação é acessada (seja via Open API ou MCP nativo) é o ponto central da discussão de segurança ([00:11:56](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.cv9x907sl8ts)).
  - **Destravar Experimentação vs. Solução Escalável**: Aurelio Saraiva defendeu o uso do Fast MCP como uma forma de destravar o IA Factory para a experimentação ([00:11:56](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.cv9x907sl8ts)). Ele argumentou que não se deve criar um \*blocker\* exigindo o desenvolvimento de um SDK no serviço de \*person\* apenas para expor \*tools\*. O caminho mais simples é o Fast MCP para PoCs. Ele destacou que usar o Open API não significa expor todos os métodos (mencionando o Alf como exemplo, que tem \*endpoints\* que não fazem sentido para o agente). A prioridade é a velocidade para PoCs. Uma solução escalável deve ser pensada antes da escala, talvez envolvendo o desenvolvimento dentro da aplicação ou um \*pod\* rodando em paralelo ([00:12:59](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.had62l9xi98)). A urgência é evitar bloqueios e dependências, já que os times estão focados em outras prioridades (modernização) ([00:14:03](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.2cce4wbd31q1)).
  - **Pontos Críticos para Evolução: Restrições de Aplicação e Segurança**: Thiago Goncalves concordou que o Fast MCP pode acelerar alguns temas, mas ressaltou que os dois pontos mais importantes para a evolução são as restrições (quais aplicações podem ser expostas) e a segurança (garantir que o agente acesse apenas as funcionalidades permitidas, autenticação e afins). Ele fez uma distinção: a preocupação é menor no contexto do IA Factory, mas é significativa na estratégia do Cowork, que está sendo solicitada. O mapeamento das restrições para o Cowork precisa ser feito rapidamente ([00:14:03](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.2cce4wbd31q1)). Thiago Goncalves solicitou que Danilo Chicale compartilhasse a experiência prática do IA Factory sobre o uso e a solução desenvolvida, para tangibilizar o exemplo ([00:15:22](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.sfj978dx3w0u)).
  - **Experiência do IA Factory: Desafios com Open API e Solução Dedicada**: Danilo Chicale (Dan) compartilhou que o uso do Open API ajudou a começar a interagir rapidamente com as operações existentes. No entanto, a equipe começou a gastar muito tempo com \*prompt engineering\* e testes para \*tool argument assertion\*, pois não havia controle sobre como os parâmetros seriam preenchidos, mesmo com metadados definidos, resultando em muita inconsistência ([00:15:22](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.sfj978dx3w0u)). A solução foi simplificar, criando uma operação unificada e orientando muitas operações ao \*conversation ID\* da Tuilho. Isso tornou o acionamento das ferramentas mais consistente, exigindo apenas um parâmetro. No \*backend\*, questões de segurança e autorização entre serviços já estavam resolvidas ([00:16:46](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.kuxrb2709klb)).
  - **Responsabilidade pela Construção dos MCP Servers e Governança da MLE**: Danilo Chicale expressou que a construção dos MCP Servers deverá partir dos próprios times donos dos serviços (\*MCP Everywhere\*), pois é necessário conhecimento de domínio para o \*design\* das \*tools\*. A responsabilidade da MLE Foundation não seria a construção do serviço, mas sim auxiliar na governança, garantindo que o serviço esteja mapeado em um \*gateway\*. Atualmente, o Light LLM é o \*gateway\*. Danilo Chicale mencionou alternativas recentes, como o Agent Core da AWS (que está se separando do Bedrock), que possui um \*gateway\* equivalente ao Light LLM. Ele também mencionou a possibilidade de usar o Kong para a gestão desses MCP Servers, aproveitando a autorização já existente na Creditas e o mapeamento das operações ([00:18:06](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.x04ej2sm0d49)).
  - **Autorização e Permissionamento por Chave API no Light LLM**: Atualmente, os MCP Servers são mapeados no Light LLM, que disponibiliza os modelos de linguagem. Chaves de API virtuais, compatíveis com a chave da Open AI, são criadas, e nesta mesma chave é possível fazer o permissionamento das ações MCP. Danilo Chicale ofereceu-se para enviar um vídeo demonstrando o processo de mapeamento, autorização e utilização das ações MCP por chave ([00:19:40](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.eamwm5ctslbk)).
  - **Problema de Propagação de Permissões e Segurança Atual**: O problema de autorização persiste, como Renato Zannon comentou, pois existe autorização entre o \*gateway\* e o MCP Server e autorização via chave de API entre o cliente e o \*gateway\*. No entanto, o cliente consegue usar as chaves apenas pelo nome. Para propagar as permissões do cliente para o MCP Server (em vez de apenas delegar o que está configurado no \*gateway\*), seria necessário evoluir para um outro nível de autorização. Atualmente, o BFF (Backend for Frontend) da Tuilho, que é o MCP Server para operações como \*send message\* e \*escalate to human\*, usa \*basic authentication\* entre o BFF e o \*gateway\*, e há espaço para melhorar a delegação e a visibilidade. No entanto, é possível obter dados das chamadas no Light LLM e no Datadog ([00:21:07](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.pixgt4i0hjlf)).
  - **Segurança no Nível de Banco de Dados e Latência de Agentes**: Felipe Dias concordou com Danilo Chicale sobre a responsabilidade da construção caber aos donos dos serviços. Levantou a necessidade de usuários específicos para as operações em nível de banco de dados, para evitar a reutilização de usuários de aplicação com permissões desconhecidas ([00:22:30](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.utgbjx4wg6u)). Reiterou a preocupação de Renato Zannon com o desempenho e a latência dos fluxos de agente ([00:23:53](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.4zr5rzpyz0ef)). Ele sugeriu a criação de uma ADR separada focada especificamente em segurança, devido às múltiplas camadas envolvidas, e destacou que, apesar de ter algum conhecimento, não é a melhor pessoa para liderar ([00:22:30](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.utgbjx4wg6u)). Felipe Dias expressou dúvidas sobre se o Light LLM conseguiria atender casos com latência muito baixa e mencionou o concorrente com melhor marketing como uma opção a ser testada para casos críticos ([00:23:53](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.4zr5rzpyz0ef)).
  - **Monitoramento do Light LLM e Overload de Segurança**: Renato Zannon concordou com a pressão sobre o Light LLM e a necessidade de garantir um bom monitoramento, acompanhando as métricas de saúde e verificando proativamente se ele está sendo saturado ([00:23:53](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.4zr5rzpyz0ef)). Ele expressou surpresa se houvesse uma latência muito grande adicionada pela camada do Light LLM, sugerindo que o problema poderia ser o dimensionamento (\*sizing\*) ou \*tuning\*, e ofereceu-se para ajudar a analisar isso. Felipe Dias alertou que o plano inclui a adição de outro componente para avaliação de segurança nos fluxos, adicionando uma penalidade (\*penalty\*), o que justificaria o risco de latência. Renato Zannon concordou que esse \*overhead\* precisaria ser monitorado, talvez com testes sintéticos ([00:25:15](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.tgdvnwsw8jme)).
  - **Identidade de Agente e Autenticação de Plataforma**: Renato Zannon reforçou a necessidade de pensar na \*\*identidade do agente\*\*, reconhecendo que o modelo de autenticação atual pode não ser natural para este novo contexto. Ele apoiou o caminho sugerido por Danilo Chicale de que cada agente deve ter sua credencial, independentemente da aplicação que o executa, e que o agente deve assumir um papel ao interagir com a Tool. No entanto, ele preferiria que isso fosse gerenciado em nível de plataforma, e não delegado à aplicação ([00:26:28](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.j63b01ji5fj0)).
  - **Performance: Otimizar o Modelo vs. Light LLM**: Thiago Goncalves concordou com Renato Zannon sobre o ponto de desempenho. Ele argumentou que, mesmo que se adicione monitoramento ou segurança no Light LLM, isso também seria feito em qualquer outra ferramenta. Comparando a latência do modelo com a do Light LLM, a otimização do tempo de resposta do modelo teria um impacto muito maior do que a otimização do Light LLM. O Light LLM pode ser um problema no futuro, mas não é um problema imediato que justifique a troca. O ponto principal é aumentar o monitoramento e as métricas de saúde ([00:27:40](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.1rb8x7rc7e0x)).
  - **Barreiras de Priorização e Responsabilidade dos Times Donos da Aplicação**: Aurelio Saraiva reiterou seu alinhamento total de que a responsabilidade pela MCP é dos times donos da aplicação. No entanto, ressaltou que, devido ao foco em modernização e à redução de pessoal, não será possível realizar esse trabalho neste ano. Desviar o foco agora representa um risco alto de não entregar nem a modernização nem a MCP. Se isso for um impedimento crítico, será necessário um fórum para discutir novas estratégias. Thiago Goncalves reconheceu que este ponto está em seu radar ([00:28:58](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.18x702f4h4i4)).
  - **Próximos Passos: Estruturar e Priorizar a Discussão**: Thiago Goncalves indicou que o próximo passo claro é estruturar todos os pontos discutidos e os pontos da ADR, priorizando-os. O ponto mais sensível é o mapeamento solicitado por Ricardo (Zanon), que inclui quais aplicações expor, quais não expor e, principalmente, as restrições. A discussão de segurança (autenticação e identidade por agente) também é crucial. Thiago Goncalves propôs que, inicialmente, o Fast MCP seja usado para acelerar e gerar aprendizado, mas que em algum momento, será necessário reestruturar para um MCP dedicado, dadas as lições aprendidas (mencionando o aprendizado de Danilo Chicale). Quando chegar este momento, será necessário discutir recursos humanos e priorização com Ricardo Macan (Ricardo) ([00:29:53](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.vmtvatq21zof)).
  - **Problema da Open API na Evolução de Contratos de Serviço**: Danilo Chicale alertou para um problema da Open API e da exposição de APIs: se um serviço de \*backend\* sofrer uma alteração de contrato na API (ex: remoção ou inclusão de propriedades), o MCP Server refletirá isso imediatamente, mas o agente, que está rodando em \*staging\* e conhece a definição original, pode não estar preparado. Isso gerou impactos com alterações na API de serviço que estava exposta como MCP ([00:31:37](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.2t15m9gpmrg7)). Essa forte dependência do \*stack\* de desenvolvimento foi uma das vantagens de se ter uma operação dedicada para o agente, pois permitiu mitigar questões de segurança e ter uma operação isolada ([00:33:04](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.b08glflq34c4)).
  - **Framework de MCPs e a Necessidade de Testes para Componentes Baseados em AI**: Felipe Dias esclareceu que Fast MCP ou Kotlin MCP são apenas \*frameworks\*, e a exposição pode ser feita de diversas formas (via especificação da aplicação ou serviço específico). O Light LLM continua responsável por gerenciar os servidores disponíveis, mas essa funcionalidade ainda está em evolução. Ele concordou que a equipe está sujeita a mudanças em ambos os cenários (operação ou especificação) e que a falta de uma camada robusta de testes impede a detecção dessas mudanças ([00:33:04](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.b08glflq34c4)). Felipe Dias mencionou que testar componentes baseados em AI (generativos) é uma linha de pesquisa que precisa ser amadurecida, pois ainda não há uma estratégia ou camada definida para testar esses \*deployments\* ([00:34:37](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.u045sd49k5rf)).
  - **Finalização e Próximos Passos de Thiago Goncalves**: Thiago Goncalves encerrou a reunião devido ao limite de tempo. Ele combinou com Felipe Dias de estruturar todos os pontos discutidos e os da ADR em um documento com objetivos. Isso servirá para amadurecer a discussão com o IA Factory (especialmente segurança), Ricardo Macan e na Lu, focando em uma estratégia para escalar e expor as principais aplicações da Creditas via MCP com segurança e qualidade. Incluirá a discussão do "botão vermelho" (o que fazer em caso de problema) e os pontos de maior preocupação que precisam ser abordados para definir a prioridade de ataque ([00:34:37](https://docs.google.com/document/d/1gyaGWe2SLCJjQrYto67tGyTVQ-bW7aN8NkF3D7GqXpo/edit?ouid=108913238464406425154#heading=h.u045sd49k5rf)). A organização final será feita com Aurelio Saraiva, Renato Zannon e a equipe, e será passada de forma estruturada para a Lu .

### Próximas etapas sugeridas

  - \[Thiago Goncalves, Felipe Dias\] Estruturar Discussão: Estruturar pontos discutidos na reunião e ADR em documento com objetivo. Amadurecer discussão junto ao IA Factory, Ricardo Macan e Lu.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Hf8tJN84lKz5bzUtFUItDxIVOAIIigIgABgDCA&detailid=detailed)

# ð Transcrição  

 26 de mar. de 2026

## MCP - Server Strategy - Transcrição

### 00:00:00

   
**Renato Zannon:** Ah.  
**Thiago Goncalves:** E e uma das coisas que eu tava discutindo com o FE e com o Dan, é que a gente tá falando bastante de MCPs, mas a gente ainda não tem muito um direcional de como a gente trazer isso para pras áreas de engenharia. Qual que vai ser a responsabilidade de engenharia em cima do da construção dos MCPs? qual que vai ser a responsabilidade de MLE Foundation em em definir e apoiar nesses nessa padronização, formato de comunicação, eh, e afin e principalmente um olhar para para níveis de permissionamento e restrições também de funcionalidade e governança em cima disso. Então, hoje a gente tem mecanismos para conseguir fazer isso em um nível até que relativamente granular dentro do do Light LLM, mas com certeza a gente precisa de diversas evoluções eh para para esse tipo de coisa. E e aí a gente também tava falando bastante sobre o uso do Fashion MCP. O time de MLE fez uns testes e experimentos, só que o Dan usou na prática dentro do contexto de de CX e Collection, que teve experiências interessantes aqui, eh, que ajudou a acelerar, mas que no final precisou de algo um pouco mais robusto para conseguir de fato usar isso em escala produtiva, né? Então, acho que a ideia é começar essa discussão aqui para depois a gente evoluir para uma ADR, eh, começar a a padronizar um pouco essa discussão,  
   
 

### 00:01:42

   
**Aurelio Saraiva:** M.  
**Felipe Dias:** Eu já eh subi uma ADR ontem já pra gente começar a discutir  
**Thiago Goncalves:** sabe?  
**Felipe Dias:** e centralizar as coisas lá. O Auralia já colocou alguns pontos e aí eu acho que o que a gente tirar daqui também dá para levar para lá.  
**Thiago Goncalves:** Ah.  
**Felipe Dias:** Mas assim, eh a minha maior preocupação, que é um dos comentários que o Hor fez na DR, eu concordo, eh que aplicações vão poder expor ali uma TU, por exemplo, né? E e quais que vão ser, tipo assim, a gente pensar nos domínios de dados que a gente ainda não pensou, que é uma discussão que a Mirela puxou também, eh, quais que serão os domínios dentro desse contexto eh das aplicações que vão estar integradas nos fluxos eh que a gente construir no link flow ou a nível de código, né? Eh, então esse é um ponto de preocupação. Um outro ponto eh que eu tenho, eu não sei como eu tava dando uma olhada ali no APM do Light LLM, mas eu não sei como que se experimentou o nas questões de latência lá no contexto da AI factory. Eu tava vendo que tem um eh AI Gator ali que compete com Light LLM diretamente. galera explícita na definição que é o B eh Bfrost e ele vem de ser muito mais rápido do que o Light LLEM, tipo acho que 50 vezes mais rápido, algo do tipo.  
   
 

### 00:03:16

   
**Felipe Dias:** Sei que tem coisas de marketing aí no meio, mas um ponto que me preocupa nessa discussão e a gente se expressar o o quanto o o gator tá influenciando no gargalo das aplicações, né? E e aí o último ponto que o Aur comentou também na DR é sobre segurança. Teve um incidente ali com Light LLM, então ali ele estando numa eh ele estando como o nosso gato, a gente vai ter que ter alguns eh algumas validações adicionais ali de segurança. Tinha até a proposta ali pro pro TI, pro Dani a gente usar o que eu tô fazendo ali no doutorado como uma camada de validação. Eh, e a gente colocar outras eh e ver se o que a gente tava comentando no inerson dispor pra web se é de fato um bom caminho nesse, nesse cenário de de ataques de supply chain, se a gente teria alguma outra opção ou se precisaria de alguma validação adicional para expor esse serviço e se isso de fato é uma decisão que faz sentido ou não,  
**Thiago Goncalves:** Eu  
**Felipe Dias:** sabe?  
**Aurelio Saraiva:** Eh,  
**Thiago Goncalves:** acho que Vamos ouvir o Não,  
**Aurelio Saraiva:** po pode falar,  
**Thiago Goncalves:** não,  
**Aurelio Saraiva:** Tha,  
**Thiago Goncalves:** eu ia acho que é melhor a gente pegar todos os pontos e comentando, comentando eles.  
**Aurelio Saraiva:** tá bom.  
   
 

### 00:04:44

   
**Aurelio Saraiva:** Eh, que eu tenho para trazer sobre os MCP, né? A gente tá falando dos MCP de serviço aqui para ir à factory, tá? Eh, eu acho que assim, uma coisa é eu liberar o MCP para ir a factor, fazer os experimentos, né? Outra coisa é o liberar MCP para qualquer um sair utilizando, na acredita? Eu acho que a gente só precisa primeiro separar esse ponto aqui. Ou seja, eh, cara, os MCP são a nível de engen são para ser usado a nível de engenharia pelo IA Factory, né? Eh, em ambiente controlado, né? Até porque é o seguinte, né? Vai liberar o MCP, ele vai est disponível em produção, né? Então eu não posso simplesmente liberar ele lá para eh pro time de BPX PTO lá  
**Thiago Goncalves:** Mhm.  
**Aurelio Saraiva:** e começar a fazer experimentos, né, consultando dados de person, trazendo o exemplo, tá? Eh, por quê? Porque eu não tenho controle, eu tenho tenho controle de permissão, aí começa a colocar talvez acessar coisa em produção, né? Eh, a gente só precisa definir esses critérios aqui, tá?  
   
 

### 00:05:41

   
**Aurelio Saraiva:** Onde que a gente vai usar no MCP e quem pode utilizar, né? O outro que é o que eu tinha trazido também pro pro FE lá na DR lá, que é definir quais são os critérios pra gente eh eh ter MCP na aplicação ou não, né? Porque eu entendo que nem toda aplicação deveria ter uma MCP, né? E aí a gente precisa ter alguns critérios claros aqui, né? porque eh porque talvez faça sentido definir esse critério,  
**Thiago Goncalves:** Eh,  
**Aurelio Saraiva:** porque no momento que eu tô definindo uma aplicação, eu já poderia já eh explicitar que olha eh o design dela seria precisa talvez ter uma uma solução de MCP, né? Então a gente já consegue talvez ter template pronto já para isso lá no Cotlin, né? Que exponha esses processos, né? E não fica o negócio meio: "Ah, beleza, eu fiz AP"I, mas depois eu vou fazer uma outra iniciativa para MCP, né? Eh, não sei, é, é muito cedo pra gente decidir isso aqui, né? Mas tô ponto que são interessantes pra gente pra gente discutir,  
**Thiago Goncalves:** Mhm.  
**Aurelio Saraiva:** tá? Eh, o outro eh acho que é assim, a tinha um comentado sobre segurança, né?  
   
 

### 00:06:43

   
**Aurelio Saraiva:** a gente precisa ver como é que a gente vai propagar aí os acessos, né,  
**Renato Zannon:** Ah.  
**Aurelio Saraiva:** corretamente da eh desde a camada do agente, né, até a camada das aplicações, como é que vai fazer toda a parte da autentificação, né, isso a gente precisa estar muito bem desenhado, né, porque assim, não é só Expo MCP, beleza? Eu posso ir ali e colocar uma um STK ali e colocar e beleza, gerei o MCP, tá pronto para usar, mas eu vou acabar acabar abrindo ele para de uma e eu não sei como é que ele vai ser usado, eu não sei qual é a camada de segurança que para até chegar nessa nesse MCP, né? Então a gente precisa talvez ter um pouco mais claro aí, tá? Eh, meu último ponto é sobre eh você comentou ali, né, de como é que a gente eh coloca isso talvez pro responsabilidade, pro time de engenharia ou não, né? Eh, trabalhar com MCP ou não, assim, né? É assim, minha visão, pelo menos, é é no curto prazo aí. O curto prazo eu tô colocando aí mais de seis meses, tá? Pelo menos não é tão curtinho assim, não, tá?  
   
 

### 00:07:52

   
**Aurelio Saraiva:** Eh, para mim a gente deveria tá indo pelo Fest MCP, tá? Usando Open PII, né? Eh, eu acho muito difícil a gente sair agora já criando uma solução de MCP nos repositórios, né, com as aplicações, sendo que a gente tem pouca visibilidade de como é que a gente deveria construir os MCP, eh, ainda, né? Eh, além do mais, né, que os times estão sobrecarregados, né, ou seja, né, então assim, eu não consigo ir ali pedir para um time, por exemplo, o time que cuida de personar o MCP. Cara, a prioridade deles é modernização. Assim, você não vai fazer nada de MCP aqui. Então,  
**Renato Zannon:** Ja.  
**Aurelio Saraiva:** eh, ou a Factor vai fazer o inercance, né, dentro desse serviço para poder pro MCP, né, ou a gente vai acabar utilizando o Fest MCP ali, né, com através do Open MPI, né? Então eu acho que esse é um ponto, esse talvez é um curto prazo pra gente discutir talvez como é que como é que a gente seguiria, né?  
**Renato Zannon:** Tem muitas coisas para comentar. Eh, mas eu vou pegar esse esse gancho do do Aurélio, não sei se eu discordo exatamente do ponto de de usar uma ponte em cima do Open API, mas eu vejo riscos aí, principalmente associado ao ponto de autorização, porque assim, eh, acho que vale até distinguir, né?  
   
 

### 00:09:10

   
**Renato Zannon:** tava até conversando com TS outro dia.  
**Thiago Goncalves:** Uma aula.  
**Renato Zannon:** Eh, uma coisa é  
**Thiago Goncalves:** Tive uma aula.  
**Renato Zannon:** o tipo assim,  
**Thiago Goncalves:** Tive uma aula. Tive uma aula.  
**Renato Zannon:** a gente pode falar de autorização no nível que o Light Llm vai conseguir fazer, que é a gente expor ou não aquela atu para determinado agente, certo? Agora, é uma coisa muito diferente, dado que eu expus aquela TU, eu falar qual que é o nível de permissionamento, qual que é o ator que vai estar fazendo as ações nível API dentro da Creditos. Então, por exemplo, eu posso ter uma atu lá de atualizar, super genérica, provavelmente a gente não vai querer, mas enfim. Eh, atu de atualizar, que aí eu escolho expor para esse agente. Aí esse agente resolveu usar essa Tool. Isso assumido o caminho do FMC, principalmente, vai virar uma API, uma chamada de API pro serviço de person. Qual que é o usuário que tá fazendo essa chamada? Sabe que nível de permissão que ele tem? Eh, existem métodos quando a gente tá falando de um ser humano usando um MCP, né, vocês provavelmente tiveram essa, sei lá, de autorizar lá o o Cloud, o chatpt de usar o OOF, eh, para se autenticar em seu nome.  
   
 

### 00:10:30

   
**Renato Zannon:** Então, na prática, eh, você tá delegando acesso para aquele serviço, aquele servidor MCP, fazer requisições lá para pro resource provider, usando uma autenticação sua. Então, no fim do dia é você usando a gente que usa o MCP que faz um request em seu nome. Então, no fim é você que fez. Eh, isso funciona bem para casos eh que foi criado por determinada pessoa, mas casos totalmente autônomos talvez já não encaixe totalmente, né? Do tipo, cara, eu tenho, sei lá, um um agente conversacional que tá conversando com o cliente. Qual que foi a pessoa que autorizou esse acesso? Não tem,  
**Thiago Goncalves:** operação.  
**Renato Zannon:** né? O mais natural, pelo menos no nosso modelo até agora, seria criar uma aplicação. Só que aí eu tô falando de um agente autônomo com acesso e aplicação e a gente não tem uma autorização granular hoje quando f quando a gente fala de acesso de aplicação. Então eu acho que a gente vai ter que discutir um pouco mais eventualmente uma solução curto prazo seja um acesso nível consultor, só que paraa máquina, que a gente possa pensar em alguns casos, enfim. Eh, mas só para distinguir também os casos, porque eu acho que dependendo da solução de autorização que a gente for querer eh fazer, eu acho que muda um pouco o cálculo da questão do eh ter uma camada explícita de MCPs em que a gente desenha as tools versus algo,  
   
 

### 00:11:56

   
**Thiago Goncalves:** Eh,  
**Renato Zannon:** cara, vou só fazer um deparo do PNPA e acabou, sabe? Porque nossos as nossas APIs tendem a ser bastante genéricas, principalmente em serviços como person. E aí é muito poder que a gente dá para um agente que tem acesso à aquela turma, principalmente se a gente não tiver uma uma autorização granular,  
**Thiago Goncalves:** Ah.  
**Renato Zannon:** né? Então, por exemplo, eu me sentira muito mais confortável de ter uma de, sei lá, atualizar dados de contato do que uma de atualizar persa. para dar um exemplo.  
**Aurelio Saraiva:** Eh, não, assim, eh, assim, esse é o ponto que eu trouxe ali da parte de segurança, sabe? Que é, cara, como é que a gente vai fazer a rastabilidade desse ponto aí? Eh, cara, quem que é o usuário que tá autenticando? como é que o usuário que chega lá na informação, sabe? E seja ele via ou seja ele via MCP nativo, né? Eh, a gente vai precisar ver como é que a gente vai vai expor, né? O meu ponto do Fest MCP, tá? É assim, é destravar e a Fex, cara, para eles conseguirem fazer a experimentação deles, sabe?  
   
 

### 00:12:59

   
**Aurelio Saraiva:** Então, é, para fazer as experimentação, para mim segue com Fash MTP. Eu acho que não deveria gerar um blocker, né, do tipo, p\*\*\*, eu preciso desenvolver um SDK lá dentro do serviço de Pon para expatools, né, para tudo mais, né? Então, eh, eu iria pelo caminho eh mais simples pra gente conseguir andar eh com as poc, né? Claro. Eh, não é porque eu tenho um Open P inteiro ali, né, que eu tenho que expor todos os metros, né? Até porque, por exemplo, quando a gente for pro pro Alf, né, o Alf tem um monte de end point lá que é trampo chute. Não faz nenhum sentido tá com com a gente, talvez, né? Eh, não é nem para para expor, né? Eu acho que é mais aí questão de de velocidade mesmo, né? até a gente conseguir antes de escalar, ou seja, antes de escalar, a gente deveria pensar numa solução escalável, né, para colocar no talvez na aplicação, talvez algum pod que rode paralelo com a própria aplicação do eh HTP também, né? Eh, dá para pensar estratégias aí, né?  
   
 

### 00:14:03

   
**Aurelio Saraiva:** Mas demais é para não bloquear e para não gerar um bloque aí de dependência, porque os times hoje estão focados, né, em eh, cara, estão focado em um monte de coisas aqui, né?  
**Thiago Goncalves:** Sim. Eh, acho que dois par de comentários aqui sobre sobre esse ponto do Fash MCP, principalmente. Eh, eu entendo que pode ser uma uma saída para ajudar a a acelerar eh alguns temas. Eu acho que os dois pontos mais importantes pra gente conseguir evoluir nesse sentido é aquele ponto de restrições, quais aplicações eu vou poder expor. Eu acho que quando e e separar isso, né? Quando a gente tá falando de a factor, confesso que eu tô menos preocupado. Agora, quando eu tô falando de cowork e o que tá sendo pedido pra gente lá na naquela estratégia, essa tá me preocupando bastante. Então, a gente vai precisar fazer esse mapeamento eh de maneira meio que rápida na minha percepção aqui, porque a gente vai ter que lançar esse esse negócio do cowork com as restrições do que pode ou não pode ser feito. É, e essa parte de segurança, né, como que eu garanto ali que ele vai est injecionando, acessando as funcionalidades que ele tem que acessar a autenticação e afins que a gente tava conversando.  
   
 

### 00:15:22

   
**Thiago Goncalves:** Então, acho que esse é um ponto crítico pra gente tentar avançar um pouco mais rápido assim, você colocar um ti pra gente pensar aqui em próximos parceriais. Aí, Dan, eu queria só depois se você pudesse trazer um pouco de como foi dentro do contexto da da IA Factory, tanto o uso e o que que vocês fizeram de solução, mas mais para tangibilizar também um um exemplo prático. Acho que é interessante.  
**Danilo Chicale:** Ah, acabei acabei mandando aí no chat o caso,  
**Felipe Dias:** Ah.  
**Danilo Chicale:** mas ajudou bastante essa estratégia do de usar o open pack pra gente expor, pra gente não demorar muito para começar a interagir com as operações existentes, né? Mas a gente começou a gastar muito tempo em prompt engineering, em teste, em uma série de coisas pra gente fazer o eh to argumente assertion. Então, basicamente, toda vez que ele invocava as operações, a gente não tem controle de como esses parâmetros vão ser preenchidos, né? A gente pode orientar, a gente tem a definição do da MCP Action, que já tem todos esses metadados, enfim. Mas mesmo que você fale assim, ó, essa operação aqui, essa propriedade é uma string ou toma aqui esse o ID de 32 caracteres aqui, nada garante que esse parâmetro vai ser passado da forma correta, né?  
   
 

### 00:16:46

   
**Danilo Chicale:** Por isso que os testes são importantes. Como a gente começou a ter muito eh muita inconsistência em algumas consultas, em algumas operações, a gente acabou simplificando. Então, a gente criou uma operação, unificou. Eh, no contexto da Tilho, a gente tem o o conversation ID, né? Então, a gente acabou orientando muitas dessas operações ao conversation ID. Então, o agente já conhece essa informação, ele já usa ela e ficou bem mais consistente o acionamento das ferramentas, ou seja, um parâmetro só, né, para ele passar. E no backend a gente já resolvia questões de, pô, preciso consultar coisas em um outro serviço. Legal, ali no backend a gente já tem toda a questão de segurança e autorização entre os serviços resolvida. Então, outra coisa que a gente fez depois, ah, sobre quem constrói, eu queria dar uns c centavos aí do sobre quem constrói MCP Server, né? Eu já tô vendo que em várias, eu até brinquei já com o Thiago, peguei o nome de algumas iniciativas de umas outras empresas aí, umas BigTechs também, que é o MCP e Everywhere. É basicamente um top down assim, galera, expõe o que você tem aí em MCP.  
   
 

### 00:18:06

   
**Danilo Chicale:** O inner ccing que a gente tá fazendo aqui faz sentido, acho que pro contexto da factory, mas muitas vezes a gente vai precisar do conhecimento de domínio para fazer o design das fer das tools, para, enfim, para produzir elas. Então eu acho que vai ter que partir muito a construção dos times mesmo, dos serviços. Agora, e aí início eu tô falando de responsabilidade, né, da construção. Então, a gente sai da BU e vai paraa MLE, por exemplo, onde que MLE entraria nesse nesse ponto? Ele não ia construir o serviço, mas ele ia ter que ajudar no processo de governança, garantir que esse serviço tá mapeado num gateway. Hoje é o Lien que a gente tem. Ainda bem, a gente tá uma versão, ficou uma versão antes da Dubug. Não sei se se vocês viram, a gente passou assim muito perto, o Stripe não teve a mesma sorte, né? Mas de alternativas, a gente nos últimos meses evoluiu bastante a parte do agent core na WS. Inclusive eles estão tirando parte do produto ali de dentro do bedrock, né, e movendo pro agent core. Então a gente tem o gateway da própria AWS no agent core para ser o equivalente ao light. E uma conversa que eu tinha, até tinha puxado isso contigo usando a, sei lá, no último imperson que que eu fui, que era a questão do do Cong, né, se faria sentido no Cong, a gestão desses MCP servers,  
   
 

### 00:19:40

   
**Danilo Chicale:** enfim, para facilitar um pouco ali o universo onde já tem a autorização existente, né, aqui na Acreditas e o mapeamento das operações que vão nascendo, essas esses MCP servers. Então assim, o eu entendo que essas duas coisas elas são mais recentes, tanto o Congo o Gateway do Agent Core. Eu acho que eles são bons candidatos pra gente avaliar nesse em cima desse desse problema, né, de autorização. Mas por hora, os MCP servers que a gente tem hoje, a gente mapeia no LRLM, que é onde a gente já tá disponibilizando os modelos de linguagem, né? E quando as pessoas precisam do modelo de linguagem, a gente produz uma chave de API, uma virtual key lá que é compatível com a chave da Open AI, enfim. E isso permite com que nessa mesma chave a gente faça o permissionamento das ações MCP. Eu montei um videozinho, eu não sei se todo mundo tem esse contexto de como funciona, se já viu esse processo de autorizar as as ações MCP por chave, vê isso acontecendo mesmo na prática. Eh, eu posso mandar para vocês depois se vocês não não chegaram a ver, mas aí vocês conseguem ver todo esse processo de como mapear, como autorizar e como utilizar, né? Dito isso, a gente ainda se mantém no mesmo, não vou falar de problema, né?  
   
 

### 00:21:07

   
**Danilo Chicale:** Mas da a aquela questão que o Zanon comentou que a gente tem uma autorização entre serviços que acontece entre o gateway e o MCP Server. E aí você tem autorização com a chave de API do gateway entre o cliente e o gateway. E aí ali ele consegue basicamente usar as chaves só pelo pelo nome, né? Então essa é uma questão que pra gente endereçar eu acho que a gente ia ter que ir para um para um outro nível, né? Pra gente conseguir propagar as permissões do cliente em si pro para pro MCP Server, né? Não, só delegar o que tá configurado no Gate. Inclusive hoje tem eh acho que o BFF da Tuilho, que é basicamente o MCP que a gente criou e expôs para ter as operações tipo send message, close conversation, escalate to human, essas coisas. Essas são as operações que a gente tem nesse nesse MCP server. Basicamente ele tá com basic authentication entre o esse esse BFF e o gatory. Então eu acho que tem bastante espaço pra gente melhorar essa parte e delegar a execução das operações e ter mais visibilidade, né? Mas hoje a gente ainda consegue pegar eh tanto no Light Llm quanto eh no próprio data doog algumas dessas chamadas, né?  
   
 

### 00:22:30

   
**Danilo Chicale:** M.  
**Felipe Dias:** Só comentar que eu concordo com o que o Dan comentou ali de a responsabilidade ali ficar conto. Mas uma coisa que eu tava pensando também eh talvez a gente precise ter usuários específicos para essas operações a nível do banco, só que tipo a gente não reutilizar o usuário que a aplicação já tem. Aí eu é, mas pra gente porque às vezes o usuário foi criado há não sei quanto tempo atrás e tipo a galera nem sabe que permissão aquele usuário tem, sabe? E a gente vai lá e bota uma operação ali e expõe, sabe? Então acho que a gente precisa entrar nesse nível de detalhe também. E algo que a gente não discutiu aqui ainda aqui é sobre o desempenho. Eh, eu sei que o Z não tem bastante preocupação sobre eh qual ponto do  
**Thiago Goncalves:** do usuário.  
**Felipe Dias:** banco,  
**Thiago Goncalves:** Do usuário.  
**Felipe Dias:** tá? Tá, eu coloco lá. Eh, o Aurélio até tinha comentado de eu não sei se criar uma outra DR, não lembro se foram várias, mas criar outra DR sobre segurança especificamente,  
**Aurelio Saraiva:** Mhm.  
**Felipe Dias:** eh, porque a gente vai precisar, tipo, são várias camadas de segurança, sabe? Não sei se vale ficar nessa mesma ADR de MCP, eh, porque, cara, a gente tem que se estressar muitos níveis ali.  
   
 

### 00:23:53

   
**Felipe Dias:** E eu, por exemplo, eu acho que eu tenho algum conhecimento ali de segurança, mas eu não sou melhor pessoal para isso. Posso ajudar ali a galera na construção, tá? Mas eu quero comentar que eu sei que é uma preocupação do Zanão também é em relação ao à latência desses fluxos que a gente tá colocando os agentes. Eh, e aí olhando paraa escalabilidade, eu tenho minha dúvida se eh o Light LLM atenderia eh outros casos que precisam de uma latência muito baixa assim. Eh, achei hoje esse concorrente aí. Eu acho que eu mandei o link aqui para vocês. Deixa eu ver. H, não mandei. Vou mandar aqui o link do concorrente que tá fazendo o marketing de que é melhor do que o Light LLM, mas não sei, mas é algo pra gente testar, tá? Eu ficar como uma opção para esse cenário, para esses casos de uso mais mais crítico.  
**Renato Zannon:** Começando por trás, eh, por pelo final, eu acho sim que, eh, a gente vai colocar bastante pressão em cima do light LM, né, com essas mudanças. Então, eu acho no mínimo que vale a gente garantir que a gente tá monitorando ele bem, que a gente tá acompanhando as métricas de saúde dele, que a gente sabe proativamente se ele tá sendo saturado além do limite, sabe?  
   
 

### 00:25:15

   
**Renato Zannon:** Porque assim, o trabalho dele conceitualmente não é um trabalho complexo, né? falando assim, pelo menos olhando de longe. Então, eu não esperaria uma grande latência adicionada por essa camada. Às vezes é uma questão de sizing nosso, de tuning, sei lá. Eh, pode ser que a gente tenha que trocar de de opção, mas sei lá, me surpreende a gente ter uma latência muito grande nessa camada. às vezes a questão da gente só provisionar de acordo com a demanda, tipo, a gente talvez tenha uma demanda maior do que a gente tá preparado hoje, eh, ou enfim, tem uma variabilidade muito grande na demanda, tal. Eu acho que a gente tem que ser proativo nisso. E aí, não sei, eh, se você quiser sentar junto pra gente olhar isso depois, aí a gente dá uma, dá uma tunada.  
**Felipe Dias:** Só só para adicionar eh nisso que você comentou, eh a gente tá considerando adicionar um outro eh um outro componente para fazer a avaliação de segurança desses fluxos. Então tipo assim, a gente vai adicionar mais um penalti ali, entende? Então,  
**Renato Zannon:** Não, justo. Aí sim, aí sim. Eu acho que tem tem esse risco, tem que pensar talvez em teste sintético, enfim, alguma forma da gente monitorar essa esse overhead.  
   
 

### 00:26:28

   
**Renato Zannon:** Mas só queria comentar para eu não perder o gancho. Eh,  
**Aurelio Saraiva:** อ  
**Renato Zannon:** eu acho sim que a gente tem que pensar em identidade de agente aqui. Eh, e não necessariamente o modelo de autenticação que a gente tem hoje é tão natural para esse para esse novo mundo, tá? Eu acho que possivelmente a gente vai ter que pensar em um outro tipo de autenticação, tá? porque, enfim, o próprio mercado tá meio perdido com relação a isso. Eh, mas o, eu acho que o caminho que o Dan comentou aqui no chat de ter cara, de cada agente ter sua credencial e a gente fazer isso, independente de qual aplicação que tá rodando o agente, você ter o agente assumindo eh um papel no momento em que ele vai interagir com a T e faz sentido. Só não gostaria de delegar isso para aplicação, né? pensar em um jeito da gente fazer isso a nível mais plataforma, mas eu acho que o caminho pode ser esse sim. Eh, isso combinado com a autorização e perdi o que eu ia dizer. Continuei depois eu lembro. M.  
**Aurelio Saraiva:** Eh, se quiser falar dessa parte de segurança, eu vou falar outro  
**Thiago Goncalves:** Eu ia falar só da performance que eu concordo.  
   
 

### 00:27:40

   
**Aurelio Saraiva:** No.  
**Thiago Goncalves:** Eu ia trazer que eu concordo aqui com o ponto do dos anão, porque mesmo a gente colocando uma camada mais de aut de monitoramento, por exemplo, né, de segurança no light ll, eu entendo que na outra ferramenta a gente também colocaria. Então, e eu entendo, se a gente compara hoje a latência do do modelo com a latência do Light LM ali, eu acho que conseguir otimizar o tempo de resposta do modelo vai ter um impacto muito melhor, muito maior do que exatamente o lightme. Então, acho que pode ser um problema numa visão de futuro, mas eu não sei se é exatamente um problema agora assim que faria a gente, ah, vamos trocar o light ll por causa disso. especificamente, né? Eh, eu acho que tem outros pontos mais relevantes, mas é um ponto importante sim, e é um ponto importante, principalmente, eu até marquei aqui, da gente aumentar o monitoramento, ter mais métricas ali pra gente acompanhar a saúde, esse tipo de coisa para mim acho que é super relevante. É, aí depois a gente avaliar se de fato tem algum tipo de problema de performance específico em relação a ele. Ja.  
**Aurelio Saraiva:** Bom, eh, você ia ver pra gente ver qual vão ser nossos próximos passos aqui também, né?  
   
 

### 00:28:58

   
**Aurelio Saraiva:** E e aí também, só para também reagir ao ponto que eh sobre a responsabilidade, assim, eh eu tô super eu tô assim tenho 100% de alinhamento, né, que a responsabilidade é dos times que são dono da aplicação, tá? Isso eu eu não discordo, cara, em nada. O ponto é, a gente não vai conseguir fazer nada nesse ano. Esse ano o time, todo time que eu tenho, tá tá assim, tá focado para poder fazer a parte de modernização. Se eu desviar isso aí, a gente não entrega. Aí acontece aí no final do ano, a gente não entrega nem e nem modernização, né? A gente tem um risco altíssimo, até porque a gente tá com número reduzido de muitas pessoas em vários times, né? Então eu acho que esse é um ponto eh se isso for um impedimento crítico, tá? A gente precisa de um outro fórum pra gente discutir estratégias aí, tá? Só Thaago, acho que esse é um ponto para ficar no radar,  
**Thiago Goncalves:** Ah, não,  
**Aurelio Saraiva:** tá?  
**Thiago Goncalves:** esse ponto tá no tá no meu radar aqui.  
   
 

### 00:29:53

   
**Aurelio Saraiva:** É,  
**Thiago Goncalves:** Eh,  
**Aurelio Saraiva:** tá.  
**Thiago Goncalves:** eu acho que a gente vai ter que discutir e eu acho que o próximo do assim para mim que tem muito claro é, pô, pegar todos esses pontos e os pontos da ADR ou F,  
**Aurelio Saraiva:** M.  
**Thiago Goncalves:** eh, e a gente estruturar isso aqui em tudo e priorizar um pouco, mas para mim o ponto mais sensível nesse momento que eu vejo é em relação ao mapeamento daquilo que o Ricardo tá pedindo pra gente, principalmente, né? Então, o mapeamento que eu tô falando aqui é, cara, quais aplicações a gente vai querer expor, quais aplicações a gente não vai expor, eh quais são as restrições principalmente e aí essas questões de de autenticação e se a gente deveria ter uma identidade por gente ou eh alguma coisa do tipo, porque eu entendo que na maioria dos cenários talvez a gente não precise expor via MCPs as aplicações pra estratégia do cowork que o Ricardo tá pedindo agora. Agora, eh, mas eu entendo para que para alguns cenários, sim, então a gente vai ter que discutir um pouco as restrições, como a gente essa questão da segurança. E aí a terceira discussão é como que a gente vai fazer isso, porque aí para mim pode ser via Fash MCP no começo pra gente conseguir eh acelerar e ter e ter aprendizado, mas em algum momento com certe dado aprendizado ali do Dan até a gente vai precisar que isso seja reestruturado, vai precisar que seja um CP, aí a gente vai ter que discutir pessoas e priorização ali eh junto com com o Ricardo para que quando esse momento acontecer você, principalmente pessoas, né?  
   
 

### 00:31:37

   
**Thiago Goncalves:** Porque não tem como discutir a priorização que a gente tem agora em relação à modernização.  
**Danilo Chicale:** Posso jogar só mais um outro probleminha da Open UPI e de expor, só para só para todo mundo saber que existe, né?  
**Thiago Goncalves:** Claro.  
**Danilo Chicale:** Que é durante o processo,  
**Thiago Goncalves:** Так.  
**Danilo Chicale:** imagina que eu tô em staging, eu expulso a API, qual open é a spec lá bonitona, meu agente tá em tá rodando e ele conhece a definição que tá no MCP Server, né? E aí, basicamente teve uma, imagina que teve uma alteração no serviço que tá por trás ali, na API em si, muda o contrato, muda o MCP Server, ele vai refletir na hora. Não, o agente não vai estar necessariamente preparado se uma das da uma das propriedades sumir ou se você inclui uma nova ou se o funcionamento mudar. A gente teve alguns impactos com alteração em service. A PI que tava exposta, né, como MCP, mas era uma das dependências. Então a gente acaba tendo essas dependências mais fortes com com a Steck, com o processo de desenvolvimento que tá acontecendo, com a evolução da plataforma do time.  
**Felipe Dias:** Угу.  
**Danilo Chicale:** E é uma foi uma das outras vantagens da gente ter uma operação dedicada, né, pra gente.  
   
 

### 00:33:04

   
**Danilo Chicale:** Então ali mesmo no backend a gente já conseguiu mitigar tanto a questão de segurança quanto a questão de ter uma operação isolada pro pro agente em si.  
**Felipe Dias:** Uhum.  
**Danilo Chicale:** Enfim, mas eu  
**Felipe Dias:** O que eu comentar do vou ter que seguir daqui a pouco, mas o quando a gente tá falando do FCH MCP ou Copling MCP é só framework. Eh, e aí você pode expor isso de n formas. O que o que o Dan tava comentando ali é tipo assim, vocês põe tudo via a especificação da aplicação, eh, ou você cria um serviço específico, né? E aí quando a gente tá falando de ah, quem é que vai gerenciar isso? O Light LLM ele ainda continua sendo um componente responsável por gerenciar os servers ali do que a gente tem disponíveis dentro da eh, essa funcionalidade dele de gerenciar servers ainda tá em evolução, tá? Então, vale a gente acompanhar, mas o que o Dan falou, a gente tá sujeito nos dois cenários, tanto da operação quanto se vocês eh expor a especificação. Eh, se a gente não tiver teste ali de eh tipo uma camada robusta de teste, a gente não vai não vai conseguir pegar essas mudanças quem a galera tá fazendo, sabe? Porque eu posso ir lá na operação também e alterar o comportamento, sabe? Então, a gente precisa eh e isso é até uma linha de pesquisa eh que eu por um momento ia parar para escrever artigo sobre isso aqui no contexto da críticos.  
   
 

### 00:34:37

   
**Felipe Dias:** Meu meu orientador falou assim: "Ah, melhor não". Eh, mas aí tipo assim, como que a gente testa esses componentes que são AI e base, sabe? Tipo, olhando pro antes de chegar em produção, a gente já tem algumas camadas de teste ali no fluxo, eh, nos componentes preditivos, mas pro pros generativos é um ponto que a gente precisa amadurecer ainda. a gente não tem um uma camada ou tipo uma estratégia definida para fazer testes desses deploiments.  
**Thiago Goncalves:** Eh, já deu nosso tempo aqui, pessoal, mas o que que eu vou combinar? Tô mandando uma mensagem para você agora, F, pra gente pegar todos os pontos que a gente comentou aqui e os pontos também da ADR pra gente criar um estruturar aqui um pouco eh estruturar com um doquzinho, com objetivo ali pra gente até trazer e amadurecer essa discussão junto com a faca, acho que é importante pista de segurança e com Ricardo Macan e na Lu também uma estratégia pra gente escalar e conseguir expor por as principais aplicações acreditas eh via MCP eh com segurança e qualidade também, né? Ah,  
**Felipe Dias:** E o botão vermelho também,  
**Thiago Goncalves:** e aí é e o botão vermelho de se uma m\*\*\*\*,  
**Felipe Dias:** né?  
**Thiago Goncalves:** o que que a gente faz? E aí, principalmente com um plano, né, os pontos, na verdade, não precisa nem ser um plano, né, de como resolver, mas os pontos de maior preocupação que a gente precisa endereçar, eh, que são esses pontos que a gente tá falando, né, alguns desses pontos que a gente tá falando. Então, pra gente conseguir tangibilizar, tipo, qual vai ser o do prioridade, que que a gente vai atacar primeiro. Eh, mas aí a gente organiza isso, passa aí junto com o Aurélio Zão e o time também.  
   
 

### A transcrição foi encerrada após 00:36:46

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
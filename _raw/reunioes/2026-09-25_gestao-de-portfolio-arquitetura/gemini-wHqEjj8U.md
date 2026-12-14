# **ð Observações**  

 set. 25, 2026

## **Gestão de Portfolio - Arquitetura**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Caio Quini](mailto:caio.quini@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com)

Anexos [Gestão de Portfolio - Arquitetura](https://calendar.google.com/calendar/event?eid=NDVsZGllbWExZWg0ZGQ5aGNkczQyaXRodmUgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?usp=drive_web&tab=t.4l97km8ned5m) 

  
  

### **Resumo**

Revisão arquitetural detalhada via desenho estruturado e validação tecnológica  
  
**Apresentação do Desenho Inicial**  
Desenho de arquitetura estruturado a partir da pessoa usuária. Organização de camadas de dados e domínios definida.  
  
**Integração e Decisão Centralizada**  
Combinação de dados brutos e calculados alimentando o Decision Hub. Gatilhos externos avaliados para enriquecimento de bases.  
  
**Governança e Cronograma**  
Ferramentas como Braze avaliadas para centralização. Reuniões de alinhamento estabelecidas para o trimestre.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição do uso do DataBricks** A utilização do DataBricks como base da solução técnica foi debatida, mas sua adoção oficial permanece pendente de discussão.

  

## **Alinhada**

  - **Cronograma de amadurecimento e tração** O amadurecimento da visão e eventuais provas de conceito ficam definidos para o Q4, com a tração do projeto direcionada para o próximo ano.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Compilar desenho arquitetura: Compilar material e projetar um desenho técnico tangível que possa ser discutido com o Sérgio na terça-feira.
  - \[Ana Lucia\] Agendar reuniões diárias: Enviar convites para checkpoints diários de terça a sexta-feira da próxima semana para evoluir a frente de trabalho.
  - \[Ana Lucia\] Atualizar grupo projeto: Adicionar os integrantes da equipe do Thiago ao canal do Slack após o alinhamento interno dele.
  - \[Ana Lucia\] Avaliar comunicação cliente: Aproximar-se da equipe de marketing para aprofundar sobre o uso da Braze e avaliar o envolvimento de áreas de interface.
  - \[Caio Quini, Aurelio Saraiva\] Validar fundamentos solução: Conversar com Felipe para alinhar contexto de modelos e discutir a viabilidade do Databricks como base da arquitetura.
  - \[O grupo\] Unificar Calculadoras: Implementar a unificação das ferramentas de cálculo dentro do projeto de reestruturação.
  - \[Ana Lucia\] Alinhar Estruturação Contratos: Reunir com Margulhes para definir a lógica de reestruturação contratual necessária para o projeto.
  - \[Ana Lucia\] Alinhar Funding: Validar a questão de funding junto com Margulhes e Érica.
  - \[Ana Lucia\] Agendar Reuniões: Disparar os convites para as agendas a partir de terça-feira.
  - \[Ana Lucia, Thaago, Aurélio\] Reunião Preparatória: Realizar encontro prévio na segunda-feira para alinhar pautas antes da reunião geral de terça.

  
  

### **Detalhes**

  - **Discussão sobre a Reunião Anterior e Apresentação do Desenho de Arquitetura**: Eduardo Costa comentou sobre a transcrição da reunião com Mr. Peranzini e Zandoná, apontando a necessidade de detalhar melhor a arquitetura para a apresentação destinada ao Sérgio ([00:05:39](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.qlvuwwigfyr5)). Caio Quini apresentou um rascunho de arquitetura baseado em conversas anteriores e no Miro, estructurando o fluxo a partir da pessoa usuária e expandindo para dados brutos, calculados e de modelos ([00:06:41](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.1aumcpj1nfg7)).
  - **Organização das Camadas de Dados e Domínios**: Ana Lucia sugeriu adotar nomenclaturas padronizadas e domínios conhecidos para a camada de dados na reunião com Ricardo e Sérgio, definindo veículo e garantia como assets, contrato e operação como low (operações), e pessoa como persons. Além disso, destacou a inclusão do rastreamento de negociações na modernização de collections ([00:10:05](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.z81gwi1c7fn8)).
  - **Tratamento de Dados Cadastrais e Consultas a Birôs**: Ana Lucia e Eduardo Costa discutiram a separação entre os dados cadastrais informados diretamente pela pessoa usuária (gerando IDs de pessoa e garantia) e os dados enriquecidos por birôs externos ([00:10:05](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.z81gwi1c7fn8)). Ana Lucia pontuou que os dados cadastrais originais não devem ser alterados automaticamente pela empresa (como em atualizações de emplacamento), recomendando incentivar a própria pessoa a editar a informação no aplicativo da Creditas ([00:12:10](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.kd54r3t09dcp)).
  - **Integração de Dados Calculados e Componentes do Decision Hub**: Caio Quini detalhou a combinação de dados brutos (como localização e tabela FIP) com dados calculados para gerar visões como liquidez da garantia e Loan-to-Value do contrato. Esses elementos alimentam domínios de crédito, cobrança, garantia e propensão, convergindo para o Decision Hub, nome adotado para centralizar a tomada de decisão ([00:13:12](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.da2x6qhxyady)).
  - **Acionamento por Gatilhos Externos e Regras Operacionais**: Caio Quini e Aurelio Saraiva debateram a função de gatilhos externos (como novos leads ou eventos do Open Finance) no acionamento do sistema ([00:15:20](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.ytnh719n15tt)). Aurelio Saraiva esclareceu que os gatilhos servem para enriquecer as bases superiores (visão 360) antes de passarem pelo motor de decisão, evitando cálculos inadequados diretamente no motor ([00:16:17](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.xp77bbbusklp)).
  - **Desafios na Distribuição de Comunicações e Prevenção de Sobreposição**: Ana Lucia e Eduardo Costa levantaram preocupações sobre como a inteligência gerada deve se traduzir em comunicações coordenadas com o cliente via canais como aplicativo e WhatsApp, evitando o envio simultâneo de mensagens conflitantes de cobrança e propensão ([00:18:44](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.tz89eb4151v2)). Caio Quini sugeriu o uso de listas ou baldes por pessoa conectados a ferramentas de campanha para gerenciar réguas secundárias ([00:21:07](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.m6451l5zbo0c)).
  - **Divisão Conceitual da Arquitetura em Múltiplas Camadas**: Aurelio Saraiva sugeriu fatiar o problema em arquiteturas distintas para evitar complexidade excessiva, separando a coleta de dados e gatilhos, a camada de inteligência e modelos, o motor de decisão isolado, e a camada inferior de gestão da comunicação com a clientela ([00:22:21](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.ajhcsjsv252w)).
  - **Avaliação de Soluções de Mercado e Preparação para Apresentação**: Ana Lucia mencionou referências de mercado como Pega, Salesforce e Fico para ilustrar o conceito de um Decision Hub antes de definir a adoção de soluções internas ou externas ([00:24:36](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.6wyu9iwnf4s4)). Ana Lucia cobrou o alinhamento de próximos passos para a reunião com Sérgio e Ricardo marcada para o dia 6 ([00:27:22](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.ij0g1dlc9ofg)).
  - **Elaboração de Desenho Tangível para a Próxima Reunião**: Aurelio Saraiva comprometeu-se a compilar o material discutido e projetar um desenho de arquitetura mais tangível utilizando plataformas estáveis internas até a terça-feira seguinte, visando facilitar a discussão técnica com o Sérgio ([00:30:46](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.yi75p3f35a1k)).
  - **Inclusão de MDM, CDP e Databricks na Camada de Dados**: Ana Lucia e Aurelio Saraiva discutiram a ausência formal de Master Data Management e Customer Data Platform no desenho inicial, ressaltando a importância de esclarecer essas fontes para a liderança ([00:31:53](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.u6kmn3y7n5v8)). Aurelio Saraiva mencionou a possibilidade de utilizar o Databricks ou Airflow para estruturar os dados calculados ([00:33:05](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.h2kxjnw44ttr)).
  - **Governança de Modelos e Centralização de Campanhas com Braze**: Aurelio Saraiva explicou que a estrutura de modelos é mista, dividida entre equipes de dados e de engenharia. Sobre a comunicação com clientes, Aurelio Saraiva afirmou que a ferramenta Braze tem a promessa de centralizar toda a comunicação transacional e relacional, descontinuando sistemas legados, embora a eficácia total ainda precise de validação prática ([00:34:13](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.tmp23jx0f7r0)) ([00:36:46](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.2m2jtvwt6wyf)).
  - **Cronograma de Reuniões Diárias e Próximas Etapas**: Ana Lucia anunciou a criação de reuniões diárias de trabalho de terça a sexta-feira da semana seguinte, com base no esboço inicial que Aurelio Saraiva entregará na terça ([00:37:48](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.ceiorfjwfau5)). Rodrigo Silva De Carvalho questionou a inclusão do Databricks como base da solução, e Ana Lucia confirmou que o alinhamento conceitual deve preceder a escolha definitiva de ferramentas ([00:39:56](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.iugqo5qjcoca)).
  - **Envolvimento das Equipes de CX, Marketing e Perspectivas para o Quarto Trimestre**: Rodrigo Silva De Carvalho e Ana Lucia discutiram a separação estrutural entre as equipes de atendimento ao cliente e CRM/marketing ([00:41:51](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.10jfk662893k)). Eduardo Costa e Ana Lucia avaliaram que o amadurecimento da visão e eventuais provas de conceito ocorrerão no quarto trimestre, com tração operacional planejada para o próximo ano ([00:43:51](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.9r5q4lsps6ct)).
  - **Iniciativa Paralela de Rentabilidade e Modernização de Collections**: Caio Quini relatou uma iniciativa em andamento com Lucas e Karina focada em rentabilidade com base em dados de visão 360, sugerindo que essa frente sirva como teste prático (prova de conceito) para a nova estrutura de collections e tomada de decisão ([00:45:00](https://docs.google.com/document/d/1j1ZdtUdngLkIrgRwlYXqWZ5kZi1Mq3mEpU7wHqEjj8U/edit?ouid=108913238464406425154#heading=h.j9n1dk4ey4fe)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=Z2VVWx2gLme30RF74-5-DxIOOBEBMgUIigIgABgDCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 25, 2026

## **Gestão de Portfolio - Arquitetura - Transcrição**

### **00:00:06**

  

**Rodrigo Silva De Carvalho:** Olá.

**Ana Lucia:** E aí, tudo bom? Então, parece que quase quebrou o dedo, tá indo no hospital, no médico, sei lá. Por isso que ele não vai, ele vai tentar entrar, nem que seja no final, mas aí qualquer coisa eu entendo com vocês o fluxo e tal e ligo para ele na sequência, entendeu?

**Rodrigo Silva De Carvalho:** Uhum. É, de qualquer maneira, não acho que ele vai resolver nada hoje, mas seria importante ele ter o calor do tema.

**Miriam Komatsu:** Que isso?

**Ana Lucia:** Silêncio, né? Eu tenho dificuldade com silêncio, tá gente? Oh.

**Aurelio Saraiva:** Boa noite a todos quer

**Ana Lucia:** Копа. Desculpa,

**Aurelio Saraiva:** Não, não, de boa, tranquilo.

**Ana Lucia:** eu te pago uma taça de vinho no imposto.

**Aurelio Saraiva:** Mas ela tá valendo, hein? Eu tô curtindo. Quer marcar outra? Pode, são como a gente fica três noites aí, né? Então pode marcar mais duas ainda.

**Ana Lucia:** Entendi.

**Caio Quini:** Tarde. Putz, você me mandou um testão, eu não consegui nele ainda.

  
  

### **00:03:34**

  

**Ana Lucia:** Perdão, gente. Eu tô tentando ser uma pessoa melhor com os meus textos no Slack, tá?

**Caio Quini:** Não, tava ótimo a troca ali. Eu que vacilei, não consegui ler ainda, mas eu vou fazer isso agora.

**Ana Lucia:** Dá só um minutinho para ver se o EduardoThiago entra, que é importante. Vou pingando eles aqui no paralelo.

**Caio Quini:** Já li aqui. Tá chique. 10. Concordo. 100%.

**Ana Lucia:** Show. É que você não viu o documento que meu code criou. Ele viajou. Ele foi longe.

**Caio Quini:** A hora que você mandou, eu olhei, falei: "p\*\*\*, eu olhei 10 da noite". Falei: "Ah, eu vou ler amanhã, não vou ler agora não".

**Ana Lucia:** Ele foi longe assim, ó. Mas a ideia geral foi boa. Tá vendo? Até apareceu o nome do Decision Hub olhando para ele. Eu fui falar assim: "O que que o mercado tá fazendo?

**Caio Quini:** No.

**Ana Lucia:** Nós estamos ficando louco? Não estamos? Que que aí eu vi que as empresas que fazem isso tem não sei quantas milhões de modelos e eu falei: "Vai demorar a vida pra gente chegar nesse patamar, né? E por aí vai.

  
  

### **00:05:39**

  

**Ana Lucia:** Vale a pena quando vocês tiverem um tempo. Demanda tempo mesmo, tá?

**Caio Quini:** Ja. Yeah.

**Ana Lucia:** V esse outro documento que eu mandei do meu cloud pesquisando sozinho algumas coisas aí, não como uma fonte que dê digna, né? Mas assim, pelo menos uma coisa para trazer uns insightes. Acho que foi bom, mas vamos lá. P Sim, sim. Terminando o papo aqui já entro. Eduardo.Eu vou começando aqui, gente, perdão que eu não pude participar da agenda, mas eu vi a transcrição completa da agenda que rolou com Mr. Peranzini e com Zandoná e me pareceu que evoluiu bem, né, a agenda com eles. Parece que estamos indo numa mesma direção, apesar de eu ainda ter muitas dúvidas de alguns detalhes técnicos técnicos quando a gente fala de arquitetura. Acho que numa ideia muito geral, OK? Mas pra apresentação que a gente vai ter que fazer ali pro Sérgio, eu acho que a gente ainda vai precisar descer um pouquinho mais no detalhe. Aí Caio, eu vi que você começou um desenho.

  
  

### **00:06:41**

  

**Ana Lucia:** Você quer começar por ele? De repente a gente pode debatendo em cima. Eu chutaria que o Edu também deve ter trabalhado alguma coisa.

**Caio Quini:** Posso sim. Deixa só eu achar ele aqui que a gente tava falando, né? Eu vou colocar direto do Slack mesmo, tá gente? coisa a gente pode per aí, pera aí, inclusive não sei se você pegou esse ponto da transcrição, foi uma sugestão do Lucas também de, pô, nem falar tanto do primeiro caso de uso que a gente queria ver. e tudo mais, mas pegar a nossa ideia e sugerir componentes assim e tal, acho que é uma coisa que vocês conseguem fazer muito bem, assim, né? Pô, uma visão inicial de arquitetura seria assim e aí daria para fazer tal coisa, tal coisa, tal coisa. E aí nesse com após essa Vzero aí ele sugeriu que ele e o e Zandora poderiam propor um caso de uso com o que já tem mais pronto assim, sabe? Falá. Aí a gente vai ter tipo 40 casos de uso pra gente escolher.

  
  

### **00:08:07**

  

**Caio Quini:** mesmo. Bom, mas eu vou é é mais assim, eu eu peguei muito aquela análise que você fez lá, aquele desenho que você fez no Miro, né? E aí eu combinei com as conversas que a gente teve, tanto no SL quanto nas reuniões. E eu fui tentando estruturar, porque eu queria pensar num num cenário assim, partindo primeiro da pessoa e expandindo, mas também do do ponto que, ah, beleza, nós vamos ter dado bruto que já serve para algum para alguns casos, a gente vai ter dado calculado que vem do dado bruto, a gente tem dado de modelo e a gente tem que usar tudo isso para tomar decisão sobre aquela pessoa diariamente, sobre o que fazer, o que oferecer e tudo mais. Eh, e isso precisa ser fácil pra gente observar de pontos de vista diferente. Então, pô, se eu sou de engenharia de dados, eu preciso saber os dados que eu preciso levar para lá. Se eu sou de data science, eu preciso saber os modelos que compõem aquilo para eu monitorar, para eu retreinar, para eu ver o que tá faltando.

  
  

### **00:09:02**

  

**Caio Quini:** Se eu sou de engenharia, eu preciso olhar para os componentes e e como isso vai funcionar. Então eu tava tentando desenhar isso nesse sentido, assim, sabe, para vários pontos de vista diferente. E aqui, eu, tudo bem? Eh, a tô compartilhando aqui o o rascunho que eu fiz aqui das nossas conversas lá. E eu só tava comentando antes de minha intenção aqui era constru que dev pra gente olhar de vários pontos de vista diferentes, sabe? De dados, de dados calculados, de dados de modelo para que cada um dos nossos times conseguisse olhar para que precisa contribuir assim e ter um pouco de clareza, sabe? Eh, então assim,

**Ana Lucia:** Eh,

**Caio Quini:** pode falar

**Ana Lucia:** não, só te complementando, Caio. Aí o que eu interagi, caso não tenha dado tempo de outras pessoas verem também. Minha sugestão pro Caio foi nessa camada de dados a gente já começar a usar as nomenclaturas que a gente tá habituado e que são de fato nossos domínios. A gente sabe que a reunião ali com Ricardo e com Sérgio, a gente precisa aterrizá-los em coisas que eles já estejam acompanhando.

  
  

### **00:10:05**

  

**Ana Lucia:** Então, veículo e garantia para mim, a gente tá falando de assets, contrato e operação, a gente tá falando de low e pessoa, nós estamos falando de persons. interações de execução. Acho que tem um ponto aqui em aberto e tem uma outra camada de dados que a gente não tem, mas a gente vem debatendo eh na modernização de collections, que é o tracking das negociações, tudo que a gente negociou, como é que fechou e etc. Hoje a gente não tem uma estrutura única de negociações. E aí eu acho que talvez aqui vale vale a gente explicitar, né, que por exemplo pers assets,

**Caio Quini:** Ne.

**Ana Lucia:** são os dados cadastrais e a gente faz um enriquecimento, a gente tem mais dados de person assets a partir de birô, né? Porque eu eu sinto que quando a gente tem esses papos com ele, sempre fica muito confuso para eles. Eles eles associam que os dados da dos birôs vão estar em persons, os dados dos vão estar em persons. Na verdade, eu acho que não, né? Mas depois se aqui alguém do grupo discordar pode trazer.

  
  

### **00:11:09**

  

**Ana Lucia:** Tendo que ali é dado cadastral, a pessoa imputando aqueles dados, a gente gera um ID da pessoa, gera um ID da garantia e depois a gente consulta Biros e faz essa associação por ID, mas que não necessariamente é a mesma entidade. Eh, e aí eu acho que vale a gente colocar assim, eh, cadastral, eh, enriquecimento por birô e dados calculados, não sei, alguma coisa para aterrizá-los, talvez. Yeah.

**Caio Quini:** Ah, boa. É aqui no

**Eduardo Costa:** É porque as é um exemplo, né? A gente vai ter um dado já persistido do veículo lá que tá como um colateral, etc. Mas se a gente quiser pegar um dado atualizado, saber se o veículo passou a ter um débito, ter alguma restrição, não vai tá dentro de casa, a gente vai ter que consultar um birô, né? E aí também vai ter que ser uma inteligência ser tomada, né? Porque a gente não quer pegar a base inteira e consultar todos os birôs, né? Então é é um caso também.

**Ana Lucia:** E a gente não altera o dado cadastrado,

  
  

### **00:12:10**

  

**Caio Quini:** No.

**Ana Lucia:** não sei.

**Aurelio Saraiva:** O que é

**Ana Lucia:** Tô pensando num reemplacamento, por exemplo. A gente descobre que teve um reemplacamento. Eu acho que juridicamente a gente nem pode alterar o dado pelo cliente porque veio de um birô esse dado e quando ele abre o, né, o aplicativo da Creditas, o dado tá alterado. A gente pode colocar uma menção de que detectamos que houve uma mudança no seu veículo, entra aqui para editar. Mas então assim, dado cadastral, o cliente cadastra e a gente não altera, ele tem que alterar sozinho, a gente pode incentivar. e dado de birô é uma segunda camada complementária.

**Caio Quini:** Perfeito, perfeito. É, a aqui no desenho tem um pouco embaixo aqui algumas umas fontes, mas eu concordo que precisa ficar mais ajustadinho, né? E aí aqui chamar pelos pelos nomes que a gente já tem, acho que fica bem bem melhor mesmo. Mas aí parte um pouco dessa dessa ideia que a gente tá falando, pô, então eu tenho dados brutos, né? E aí aqui eu tenho uma combinação com dados calculados, né?

  
  

### **00:13:12**

  

**Caio Quini:** Então, putz, eu tenho aqui dados do carbig data, eu tenho localização, eu tenho o valor pela FIP, eh, mas aí daqui eu consigo evoluir para uma visão de tipo liquidez da garantia, que é o modelo que tá mais para baixo, mas o LTV do contrato. Então, assim, eu combino com informações calculadas que podem vir de dados internos, dados brutos. Aí tá naquela camada que você tinha sugerido, né, na Lu, da visão 360 do cliente ali, que aí que o Claudinho sugeriu isso aqui ficar numa feature store, mas eu não nem quero entrar nisso que acho uma discussão pra gente ter junto. E aí tem essa camada de inteligência aqui que aí combina, não vou nem falar de modelos, mas assim de de pilares eu acho assim, né, de acho que a gente chama em dados a gente chama de domínios, né? tem uma uma visão de crédito, uma visão de cobrança, uma visão de de garantia, visão de propensão. E aqui dentro a gente pode ter modelos ou pode ter dados, ajustes com regras e tudo mais. Aqui tem coisas que a gente já tem, muitas coisas a gente já tem, por mais, ah, não é a melhor versão do mundo, mas beleza, é alguma coisa pra gente já começar, né?

  
  

### **00:14:16**

  

**Caio Quini:** Tipo, a gente fala bastante disso. Ah, o modelo aqui de liquidez da garantia, ele tá num ponto que a gente precisa rever o conceito dele, ele precisa melhorar, mas ele já serve hoje. Hoje ele já serve para identificar um grupo que eu de veículos que eu recupero uma parte muito pequena do valor do contrato e tem um grupo que recupera uma parte grande. Então assim, minimamente ele ele separa esses grupos de veículos. Cabe melhoria, cabe, mas ele já pode ser uma uma Vzer aqui, né? E aí isso tudo compor o nosso Decision Hub, que é um nome muito melhor do que o modelo de de decisão. Adorei. Eh, e aqui aqui veio um pouco das das discussões que a gente teve na reunião passada, eu acho, né, de das sugestões que ele gera. E aí a gente até falou na na no papo passado de isso aqui não ser alimentado só por alguma um agendamento que vai isso aqui rodar todo dia e sugerir ações. Isso aqui também deveria ser alimentado por gatilhos externos que a gente tá monitorando, que servem pra gente tomar uma decisão rápida, né?

  
  

### **00:15:20**

  

**Caio Quini:** Daí que vem essa outra essa outra caixinha aqui que a gente pode ver alguma sugestão. De repente a pessoa criou um lead novo e chegou uma marcação do do Open Finance que a pessoa, né, contratou algum produto de crédito caro e assim por diante. Podem ser diversas coisas. E aí a sugestão do Zandoná no papo passado, se eu entendi bem, foi de que a gente deveria vir até aqui e aqui seria um lugar que aí entraria mais no lugar da operação de desenhar essa régua. Claro que acho que a gente vai estar junto o tempo todo, né? Mas aí aqui qual que é a ação a fazer e e como fazer? Aí tem um um aporte de operação aqui também, né? Mas acho que o o desenho é era mais esse que eu tentei consolidar aqui de uma forma visual. Tem um documento também, tá? Não tá tão rico que nem o seu nome, mas eu posso compartilhar depois também. Eu peguei só o desenho mesmo.

**Aurelio Saraiva:** É só um ponto aí,

  
  

### **00:16:17**

  

**Caio Quini:** M.

**Aurelio Saraiva:** tá? O gatilho ele não aciona o motor nesse caso, no meu entendimento, né? Ele aciona a base de cima ali, né? Porque, por exemplo, pagamento em atraso, né? eh, cliente entre entre contato, mudança de garantia, tudo isso alimenta o Avisão 360 que gera, passa novamente pro modelo que passa novamente pro motor de decisão, né? Então, eh, o gatilho sempre é um enriquecimento, né? A partir do enriquecimento, eu gero os eventos que eu preciso acionar, né?

**Caio Quini:** Eh, eu eu tô pensando se não deveria ter as duas coisas, Aurélio, sabe? Um gatilho, ele serve para acionar tudo ou se são gatilhos muito óbvios, se a gente não deveria ter uma ação direta também assim, sabe?

**Aurelio Saraiva:** É,

**Caio Quini:** Mas

**Aurelio Saraiva:** se for a gatilha eh de externo de alteração de dados, né, quando que a gente tá monitorando, né, ele vai primeiro para cima, né, eh porque ele precisa passar pelas camadas,

**Caio Quini:** sim.

**Aurelio Saraiva:** pela validação, pelos cálculos, né, para depois voltar paraa decisão, porque senão a gente vai fazer eh um cálculo de alguma coisa no motor de decisão, né, que deveria estar na camada de cima.

  
  

### **00:17:21**

  

**Aurelio Saraiva:** Ou seja, eu tô misturando as coisas. Então é só conceitualmente aqui,

**Caio Quini:** Uhum.

**Aurelio Saraiva:** né, que eu acho que é importante isso, né?

**Caio Quini:** Sim, com certeza.

**Ana Lucia:** É, talvez tentando fazer uma combinação. O Decision Hub ele tem já pré-programado uma rotina diária que ele vai rodando. Eh, além dessa rotina diária, tem esses outros gatilhos que talvez viessem pela camada de cima. a gente poderia desenhar o gatilho em dois lugares. Então esse ciclo diário bet tá plugado direto no decision hub esses outros gatilhos a gente fazer um caminho alternativo para eles aqui, né?

**Caio Quini:** Sì.

**Ana Lucia:** Eh, eu acho que tem uma grande dúvida na minha cabeça paira, pelo menos não sei na de vocês, mas essa camada até a inteligência para mim é mais uma questão de como a gente organiza, vai dando nome paraas coisas, mas ela tá entre aspas um pouco mais clara. Apesar de não estarmos falando de soluções ainda aqui, certo? A gente tá falando numa camada ainda mais abstrata. Quando a gente fala dessas camadas três e quatro, na verdade, como é que eu transfiro isso pros times operacionais, operacionalmente ou automaticamente?

  
  

### **00:18:44**

  

**Ana Lucia:** que tem essas duas opções para que isso desencadee numa comunicação com o cliente,

**Aurelio Saraiva:** Oké,

**Ana Lucia:** ou seja, ele ver algo no aplicativo, mandar um WhatsApp, eh, de fato, essa comuna, tá meio nebulosa essa parte da discussão. Eu ainda não tenho muito claro o desenho de como a gente vai sair dessa inteligência e chegar no cliente e garantir que ele não vai receber cinco coisas ao mesmo tempo.

**Aurelio Saraiva:** Tiro

**Ana Lucia:** do nada a gente vai mostrar para ele um top e aí a gente vai mostrar uma negociação e e esses canais vão se conversar, não vão? Sabe?

**Eduardo Costa:** É, hoje fazendo um paralelo do que foi construído para TopAP, né? A gente faz um processamento em BET e a gente pensa em como disponibilizar esse dado no contexto transacional. Então ele fica disponível em um componente e no contexto analítico, eh, a partir de um CSV, alguma coisa assim de eh o pessoal lá de CRM, ele reage a isso e decide disparar alguma campanha ou não analisando, né? Eh, acho que a preocupação seria essa mesmo, né?

  
  

### **00:19:53**

  

**Eduardo Costa:** Porque hoje a gente tem esses fluxos muito isolados, né? Esses são de top, deve ter algum outro de cobrança, tudo mais, eh, de ter um lugar centralizado, né? Porque o output dessa solução vai ser um monte de coisa aí do meio, né? O mesmo cliente pode ter vários possíveis acionáveis. E eu não sei se é que quem tomaria a decisão sobre qual desses acionáveis a gente prioriza, né? se é uma camada de fora ou já já sai com esse direcionamento. Mas acho que a gente sempre tem que pensar nos dois canais, né? Como que eu consigo consultar para um cliente só o resultado e como que eu já deixo no estrutura disponível para, não sei, rodar algum processo de CRM, alguma coisa assim.

**Caio Quini:** É, eu eu tava pensando e aí gente, perdoe aí meu o meu vocabulário, mas eu tava pensando num conceito meio de como se fosse listinhas assim, como se fosse em baldes, né? Se eu pensar em uma pessoa, eu vou rodar isso aqui tudo para uma pessoa e e aí eu vou ter alguns pilares ali, por exemplo, de propensão, que isso, o nome daquela pessoa pode ou não cair numa lista de pessoas propensas.

  
  

### **00:21:07**

  

**Caio Quini:** E aí isso tá precisa estar conectado com a braze para isso entrar numa régua automática de campanha. Se essa pessoa, ela tem um contrato em atraso pelo collection score, eu identifico se ela vai me pagar ou não. E ela entra dentro de uma régua que diz: "Eu vou oferecer um desconto para essa pessoa, uma retomada, uma entrega amigável ou não vou fazer nada porque eu acho que ela vai me pagar de volta". Então isso deveria entrar num outro motorzinho de de decisão aqui e alimento esse outro balde. E assim, cada pessoa, ela teria a capacidade de de cair em lugares diferentes e entrar numas régua secundária ali paraa tomada de decisão. Só que aí quando eu falo isso, eu fico pensando, putz, mas eu também preciso garantir que eu não vou, que eu tenho uma inteligência de gestão disso para eu não mandar comunicações eh que não faz falar de cobrança e de propensão para paraa mesma pessoa. Eu não sei se a CDP é o seria o lugar pra gente fazer isso, mas eh eu acho que a gente tem que olhar pro ponto de vista de para onde esse essa pessoa pode ir e ter algum tipo de gestão de do que tá acontecendo, né?

  
  

### **00:22:21**

  

**Ana Lucia:** Eh, o ponto que eu ia trazer, que eu não sei se é pertinente, que é esse conceito de next best action. Não, será que a gente também tá falando de um modelo aqui que pega o resultado desse decision hubo traz neste momento, para este momento do cliente, para esse horário do dia, etc., A melhor oferta a fazer pro cliente é essa, sabe? Não sei se viajei, se faz sentido, se não faz.

**Caio Quini:** E aí, a melhor oferta vai ser uma coisa só sempre.

**Ana Lucia:** Não sei.

**Aurelio Saraiva:** Eh, eu ia comentar pra gente tentar fatiar esse problema aqui, sabe? A gente tá tentando lidar isso com talvez como uma única arquitetura, tá? Mas assim, para mim tem quatro desenhos que são muito distintos aqui, né? Tipo, uma coisa é a coleta de dados, né? Todo gatilho, né? e dados calculado, né, toda aquela parte de cima. Isso deveria ser tratado como um desenho exclusivamente a parte, independente da camada de baixo, né? Eh, a gente tem toda a parte de inteligência e de motores que assim é outra camada, ele tá se aproveitando ali em cima.

  
  

### **00:23:44**

  

**Aurelio Saraiva:** Eu preciso pensar nesse desenho, o que que eu vou fazer, porque esses dados de modelos aqui, eles não são só disponíveis só para essa frente de portfólio, sabe? Eu tenho uma série de dados aqui que são para independente, inclusive a parte de cima, né? Eh, até o próprio motor de decisão é uma coisa separada, né? E aí depois eu tenho a camada que é, OK, agora como é que eu faço o uso da inteligência, como é que eu faço o uso dos dados da camada em cima, né? Que aí sim a gente tem que pensar nessa nessa parte que é eh como que eu não bombardeio o cliente com uma série de informações, né? Isso não é um problema das camadas de cima de inteligência, isso é um problema das camadas de baixo, né? Eh, eh, eu acho que talvez seja um bom exercício pra gente quebrar aqui isso, né? e tentar chegar uma solução em vez de tentar trabalhar como se fosse uma solução única, né? São sistemas bem complexos aqui, né?

**Caio Quini:** Quer que eu entre aqui,

  
  

### **00:24:36**

  

**Ana Lucia:** Sim.

**Caio Quini:** Dan pra gente olhar junto ou é pra gente olhar depois?

**Ana Lucia:** Não, só que só para referência. Nesse material muito louco que meu clude cuspiu de referências aí no mercado, veio esse nome aí dessa empresa. Eu preciso, eu também preciso aprofundar, tá, o que que eles fazem direitinho nesse decision hubo que eu vi o conceito, que acho que é o que importa aqui pra gente por trás, essa capacidade de entregar em diferentes canais, né, uma decisão ali pro cliente, sabe? M.

**Caio Quini:** Eh, Eu eu acho que assim, se a gente for procurar coisas prontas assim, eu acho que a Faiko oferece isso, que acho que é meio concorrente da pega, né? A própria Seos Force tem um uma visão assim no quando tava no CRM no Bradesco, eu peguei um pouco dessa transição para para Seus Force e eu tava num num time que tava cuidando de fazer um negócio parecido com isso aqui, mas era só para modelos de propensão, sabe? A ideia era levar lá para dentro para automatizar réguas e combinar com dados externos.

  
  

### **00:25:51**

  

**Caio Quini:** Era parecido, mas menor assim. Eh, mas eu não sei se essa a nossa intenção, né? Tô pensando que a gente aqui a gente quer mais construir as coisas eh pedacinho por pedacinho e e criando alguma coisa, né? Ou não. Ou isso também pode ser uma possibilidade? Vocês acham?

**Ana Lucia:** É, de novo, eu coloquei aqui o negócio da pega, não como vamos avaliar a necessariamente a empresa, mas entender qual que é esse conceito que eles têm. Eu acho que esse momento que a gente tá discutindo é um momento anterior à solução ainda. É de fato um passo anterior. Depois da gente ter entendido ter, né, temos que resolver uma questão de dados, temos que resolver uma questão de inteligência. Aí eu acho que a gente começa a falar de solução que podem ser ns internas, externas, acho que tudo tá na mesa pra gente analisar, sabe? E aí, Edu tá entrando de férias e a Aurélio tá umbordando nesse tema aqui com a gente, tá?

**Caio Quini:** Eu, você ia compartilhar alguma coisa?

  
  

### **00:27:22**

  

**Caio Quini:** Era isso na ou não?

**Ana Lucia:** Não, nem sei. Eu falei que eu achava que o Edu e você tinha alguma coisa para compartilhar, mas eu nem vi se o Edu tinha alguma coisa para compartilhar, tá?

**Caio Quini:** Só jogou ele na fogueira mesmo.

**Ana Lucia:** Eu só joguei só.

**Eduardo Costa:** Não tenho, não tenho. Só conversas, ideias mesmo.

**Ana Lucia:** É,

**Eduardo Costa:** Ah,

**Ana Lucia:** acho que um pouco

**Eduardo Costa:** ô, eh, não pode falar. Pode ir. Não, não era nada demis.

**Ana Lucia:** Não, o que eu ia falar é que eu acho que eh preciso de ajuda de vocês para entender quais são os nossos próximos passos, qual que é a melhor forma da gente desbloqueando essa frente ao longo da semana que vem, porque a gente vai ter que voltar com o CI, com o Ricardo Dia 6, a gente no dia 6 vai ter quais são as soluções de mercado internas que vamos contratar? E não, não vamos. Eu acho que o direcionamento tem que ser, ó, a visão estratégica de solução técnica parece ser em cima disso.

  
  

### **00:28:30**

  

**Ana Lucia:** Quais ferramentais? Mas o que que a gente não conseguimos ainda? A gente tem, né, próximos passos aqui, próximo imperson e eu acho que a gente vai ter uma agenda recorrente desse tema nos impersons para ir mostrando a evolução desse tema e dessa frente para eles. Mas eu acho que pelo menos o desenho alto nível a gente precisaria ir fechando. Aí eu não sei o que que vocês acham. É melhor a gente pegar de repente três, quatro agendas. Na semana que vem, a gente foca primeiro em dados, depois a gente foca todo mundo em inteligência, eh, e aí depois a gente vai entender essa parte de distribuição, que talvez seja o que vai mais nos tomar tempo, que essa questão da distribuição onde a gente tem mais dúvida. A gente combina assim que algumas pessoas ficam como responsáveis para evoluir alguns temas, a gente marca só um checkpoint. Queria meio só que entender com vocês a dinâmica, o que que vocês acham melhor pra gente tracionar, sabe?

**Caio Quini:** Eu sei que é mais difícil, mas se a gente conseguir fazer alguns encontros, eu acho que flui melhor assim, né?

  
  

### **00:29:37**

  

**Caio Quini:** Eu acho que essas trocas aqui elas são muito boas, mas entendo que é difícil, né, as agendas aqui. M.

**Ana Lucia:** Fala, Aurélio.

**Eduardo Costa:** ou talvez o misto,

**Ana Lucia:** Aurélio tá para falar ali,

**Eduardo Costa:** né?

**Ana Lucia:** ó. Okay. para falar ali,

**Eduardo Costa:** Deixa.

**Ana Lucia:** ó.

**Aurelio Saraiva:** M. M.

**Eduardo Costa:** deixar alguns algumas atividades, conversar no canal, mas já deixar uma primeira agenda para ver evolução. Ok.

**Aurelio Saraiva:** Ah, é que eu tô pensando aqui, né? Eh, a gente precisa talvez, é que tá tudo muito crom, né? Se a gente fizer qualquer reunião extra daí de trabalho aí, a gente vai ficar só discutindo e não vai sair muito do lugar, né? Esse aqui eu acho que é o ponto. E quando que a gente tem que levar o material na dia 6, né, que é na terça-feira do do Impéto,

**Ana Lucia:** Uma semana.

**Aurelio Saraiva:** né?

**Ana Lucia:** É.

**Aurelio Saraiva:** É uma semana, né?

**Ana Lucia:** Uhum. Yeah.

**Aurelio Saraiva:** Eh, assim, o que dá para fazer é uma duas s de férias hoje aí, né?

  
  

### **00:30:46**

  

**Aurelio Saraiva:** Mas é, posso tentar compilar todo esse material que tem aí, pegar todo o compilado também aí do que a gente tem de coisas de plataformas que são estáveis, não aquilo que a gente vai de certa forma descontinuar, né? E ver se a gente consegue fazer projetar um desenho, o nosso amiguinho aí, o Claudinho, né? Projetar um desenho de arquitetura eh um pouco mais próximo do que que a gente consegue eh tangibilizar, né? Porque o desenho que a gente tem aqui, né, ele funciona muito bem, ele tá muito conceitual, né? Eh, se a gente levar algo, é bom pra gente começar uma discussão, mas se a gente levar ele pro Sérgio, ele assim, eh, é um monte de coisas que Beleza. Agora, como é que eu executo isso, né?

**Ana Lucia:** Não. E ele vai falar,

**Aurelio Saraiva:** a gente não nem a gente sabe e eu

**Ana Lucia:** Inalu, e os, quando é que você vai resolver? Onde é que tá no meio disso tudo? Eu vou tomar essa ainda.

**Aurelio Saraiva:** acho é onde que então aí cheio de problema aí e então a gente tenta compilar tudo, fazer um desenho aí algo mais tangível com o que a gente tem internamente, né, pra gente começar a discussão, né?

  
  

### **00:31:53**

  

**Aurelio Saraiva:** Eu posso ficar de entregar alguma coisa aí para terça-feira, né? temos que compilar tudo isso na eh até segunda e a gente começar uma discussão assínc sobre esse ponto aí, né?

**Ana Lucia:** Tem um ponto que eu tenho muita dúvida. Infelizmente o Thiago não conseguiu entrar aqui, mas eu acho que de repente eu, você e o Thiago a gente pode tentar buscar um horário segunda-feira ou não sei se você tem essa visão também. Talvez você tenha que nesse falando da camada de dados e algumas coisas ali ainda, onde entra MDM CDP nesse desenho. Me parece estranho não constar MDM CDP nesse desenho,

**Aurelio Saraiva:** Toda a camada de cima é dados,

**Ana Lucia:** mas eu não Tudo

**Aurelio Saraiva:** né? Não é, não é engenharia.

**Ana Lucia:** bem, mas assim, a gente tem as nossas bases de cadastrais, que é persons, que é assets e afim, mas tem toda uma questão de MDM, CDP, que não são a mesma coisa, embora uma coisa alimente a outra. Eu acho que a gente precisa dar visibilidade, porque assim como essa dúvida vir e mexe Paira é o meu cérebro, a gente sabe que o cérebro das pessoas para as quais a gente vai apresentar isso aqui, sabe?

  
  

### **00:33:05**

  

**Aurelio Saraiva:** Sì.

**Ana Lucia:** A fonte deveria ser de algumas coisas, a CDP direto ou MDM ou eh entendeu?

**Aurelio Saraiva:** Uhum. Faz,

**Caio Quini:** Oh.

**Aurelio Saraiva:** faz sentido porque, eh, até quando a gente trouxer ali, por exemplo, a palavra visão 360, já vai gerar confusão já.

**Ana Lucia:** Eles já vão perguntar. É,

**Aurelio Saraiva:** Essa aí é SDP,

**Ana Lucia:** é da CDP. Então é Persons.

**Aurelio Saraiva:** né? Eh, o MDM resolve, né? Eh, é péssimo, né? Mas a assim, eh, eu acho que tem que trazer o Thiago para essa discussão, porque toda aquela camada ali, independente se tá usando persd, no final a CDP, o MDM, todo mundo usa person ali, né? Eh, em si, eh, e aquela camada ali é dados, né? Agora, e o que que a gente vai usar? Não faço a mínima ideia. Pode ser o airflow ali que a galera tá usando, pode ser uma solução mágica do data bricks que a galera tá olhando. Então a gente tem que talvez aterriçar esse tema do databicks inclusive inclusive aí, né, onde que ele entra para resolver esses dados calculados aí, inclusive, né, se isso é algo que o time de dados faria ou se é algo que o data brick já resolve pra gente de certa forma fácil, né?

  
  

### **00:34:13**

  

**Aurelio Saraiva:** Então não sei responder, né? O que eu mais o que eu menos tenho visão aí é do da parte de dos modelos, né? Eh, mas aí eu também posso puxar o Felipe. O Felipe tem bastante contexto essa parte para entender um pouco mais, né? Porque modelos não faz parte de Proditec, né? Essa parte aí ela pertence a à estrutura do Rômulo, né? E aí se a gente vai trazer isso para cá, como é que a gente gerencia isso no dia a dia,

**Ana Lucia:** Por isso que o Caio tá aqui. Não,

**Aurelio Saraiva:** né?

**Ana Lucia:** por isso que o Caio tá aqui. Não é que a gente gerencia e não é que a gente tá fazendo um desenho de Prodtec. Eu acho que por isso que o Caio tá aqui. Não é um desenho de Prodtec, é uma solução técnica da Creditas.

**Aurelio Saraiva:** Sì.

**Ana Lucia:** Quem vai ser responsável pelo que são outros 500. Depois a gente vai entender responsáveis e soluções. Mas qual que é a solução técnica a alto nível creditas paraa gente fazer uma gestão de portfólio para chegar nesse objetivo?

  
  

### **00:35:06**

  

**Ana Lucia:** Depois a gente quebra as pedras, entendeu? M.

**Aurelio Saraiva:** Sim, sim. Não, mas é é mais pra gente ter esse isso no contexto, né? Porque eh quando a gente olha, por exemplo, eh é importante a gente ver que eh toda a estrutura de modelos hoje, né, uma parte é gerenciada pelo time e outra parte é gerenciada pelo time de data, ou seja, eu tenho uma uma mescla aí de soluções.

**Ana Lucia:** Tem MLE e tem deitaçar isso, né? E aí são separados.

**Aurelio Saraiva:** Eh,

**Caio Quini:** É,

**Aurelio Saraiva:** então eu acho que ainda é para começar por aí,

**Caio Quini:** eu por coincidência,

**Aurelio Saraiva:** tá?

**Caio Quini:** Aurélio, eu tive um papo com o F mais cedo e eu aproveitei para alinhar sobre assunto, esse assunto aqui com ele, né? Então ele já tá por dentro também,

**Aurelio Saraiva:** Ah,

**Caio Quini:** se quiser puxar ele aí eu só não compartilhei o desenho com ele,

**Aurelio Saraiva:** legal.

**Caio Quini:** mas ele tem um contexto também.

**Aurelio Saraiva:** Chamo ele para tomar um café amanhã no sábado. Ja.

  
  

### **00:35:50**

  

**Caio Quini:** Que beleza.

**Ana Lucia:** vizinhos, né? Todo mundo em valência vizinho na minha cabeça.

**Caio Quini:** Ah, é,

**Ana Lucia:** Então,

**Eduardo Costa:** M.

**Caio Quini:** deve ter um prédio aqui. Só quem acreditas. M.

**Eduardo Costa:** É, pelo que eu entendo, o MLE ele é a ligação, né, entre a engenharia e os modelos de DS. Então aí a gente tem que, se a gente quiser nomear isso, né, tem que só validar com o pessoal se vai manter a solução que tem hoje ou evolui. Eh, sobre esse detalhamento aí, talvez quando for apresentar uma ideia seja ter uma primeira visão como essa que a gente tá vendo de alto nível, né, e depois ter até um slide por cada um desses quatro blocos, né, pra gente explicar aí mais detalhes do tipo lá em cima, MDM ali no meio, o que que é o Decision Hub e tudo mais. Eh, o que eu ia perguntar, eu fico até preocupado com a camada de baixo ali, que é o que a gente tava dizendo. Como é que eu garanto que eh em um único lugar eu controle a comunicação com o cliente?

  
  

### **00:36:46**

  

**Eduardo Costa:** Eu não sei se isso é algo resolvido hoje na Acreditas. E eu também não sei que é o responsável por isso. E, por exemplo, o Rodrigo comentou aqui que outra empresa usavam Hubsport e tudo mais. a gente já teve no mais, tem outras ferramentas, mas eh não sei se a gente tem que desmembrar isso também, né, para pelo menos colocar os nomes ali do que que vai resolver isso. Eu não sei se vocês t contexto de como que a gente resolve esse problema de comunicação hoje.

**Aurelio Saraiva:** Ah, eh, a gente vai para Brazy, tá? Eh, vai centralizar todo lá transnacional e relacional. E a promessa é a promessa, tá? eh, é que a Braz resolveria todo essa camada aí de não bombardear o cliente com excesso de comunicação relacional ou ao mesmo tempo que eu tô enviando um monte de coisa transacional também, tá? E até informações duplicadas entre produto, eh, coisas assim, tá? Foi testado? Não, nunca foi testado isso aí. A promessa é que lá centralizando lá se resolveria tudo isso aí, tá?

  
  

### **00:37:48**

  

**Eduardo Costa:** Mas tá em andamento. Em que p que tá o negócio da Bri?

**Aurelio Saraiva:** Eh, relacional, tá tudo dentro do tá dentro da braze. E o transacional a gente tá fazendo os cadastro de algumas coisas de e-mail para lá, WhatsApp já tá sendo mandado e a próxima fase agora é descontinuar o custo, né, e passar toda a comunicação para Braz, todos os workflow. Então assim, tá tá no caminho, né?

**Eduardo Costa:** Boa.

**Ana Lucia:** Tá bom. No paralelo aqui,

**Eduardo Costa:** Dá para nome dois.

**Ana Lucia:** eu tava trocando mensagem com o Thiago, ele não entrou porque o Ricardo capturou ele aí em um tema aleatório e ele teve que correlar. Ele vai falar com o Felipe e com o Alê do time dele para começarem a umbordar nessa frente aqui, tá bom? Aí depois que ele alinhar lá com eles, eu adiciono no canal para eles pegarem todo o contexto e afins. Eu vou ser a chata de colocar reuniões diárias a partir de terça-feira, considerando que na terça Aurélio vai ter um esboço inicial paraa gente trabalhar e vamos ter agendas de trabalho diárias terça, quarta, quinta e sexta.

  
  

### **00:38:59**

  

**Ana Lucia:** Press. A gente tem sossego na segunda-feira do Imperson e faz apresentação no dia

**Aurelio Saraiva:** Sorte pra gente.

**Caio Quini:** na a última vez que eu que eu te vi tanto assim foi na novo consignado. Já começou a dar gatilho aqui.

**Ana Lucia:** já deu gatilho. Prometo que eu não vou marcar às 6 da manhã, nem às 10 da noite.

**Aurelio Saraiva:** Tá, gente, eu vou saindo,

**Ana Lucia:** Não temos horário de terceiros aqui.

**Aurelio Saraiva:** tá?

**Ana Lucia:** Valeu.

**Aurelio Saraiva:** Eu vou precisar saindo já. Boa noite.

**Ana Lucia:** Valeu.

**Caio Quini:** Valeu,

**Aurelio Saraiva:** Boa noite para vocês.

**Caio Quini:** boa noite.

**Ana Lucia:** Boa noite. Não temos terceiros envolvidos para fazer agendas em horários malucos. Tá beleza? Já peço desculpas antecipada aí pelo atropelo.

**Rodrigo Silva De Carvalho:** Deixa eu só aproveitar e tirar uma dúvida. O Thiago não tá aqui, mas a gente já falou sobre data bricks fazer parte de todo esse fluxo aqui ou é uma discussão que ainda precisa acontecer?

**Ana Lucia:** É uma discussão que ainda precisa acontecer.

  
  

### **00:39:56**

  

**Ana Lucia:** Miriam teve já muito dessa visão aí, né? Conversei a muito por alto com o Thiago e ele acha que o DataBabic pode ajudar em muitas dessas coisas, tá? Eh, mas temos o martelo batido? Não, não temos. Tá, mas eu acho que é o ponto que a gente falou. Eu acho que a gente ainda tem que fechar conceitualmente onde a gente quer chegar e aí a gente começa a trazer solução para cima disso.

**Rodrigo Silva De Carvalho:** é que eu eu concordo o apesar da gente não fazer um desenho olhando para label de ferramenta, mas o databicks dá um bom norte de como faríamos isso. Então, acho que vale colocar na pauta, né, se essa vai ser o se vai ser o foundation da solução ou não. Se sim, ele encurta muito o caminho da discussão.

**Caio Quini:** Cara, eh, olhando só pro meu contexto ali, seja dos dados calculados, seja de atualização de tabelas ou de atualização de modelos, eh, encurta muito muito caminho pra gente sair do outro lado aqui mesmo,

**Rodrigo Silva De Carvalho:** É,

  
  

### **00:40:59**

  

**Caio Quini:** sabe? Eu eu não quero nem pensar nisso ainda, porque daí uma vez que você já imagina você fazendo lá, aí você tem que usar outra ferramenta, aí você fica chateado,

**Rodrigo Silva De Carvalho:** fica enviezado, né?

**Caio Quini:** né?

**Rodrigo Silva De Carvalho:** Sim.

**Caio Quini:** Mas eu concordo. Se isso tiver na na mesa,

**Rodrigo Silva De Carvalho:** Вот.

**Caio Quini:** acho que o nosso caminho vai ser bem mais curto. No fim, acho que nem muda nada depois ali naquelas camadas que a gente tá mais com mais incerteza, né? Porque aí a gente vai ter componentes que vão consumir ou do data bricks ou de algum outro, alguma feature store, feature view que a gente tenha. Mas mas a parte de dados acho que vai ajudar bem.

**Ana Lucia:** Sim. Ah, faz sentido. Tá bom. Eh, tô conversando com o Thiago, vou só esperar ele avisar os meninos para eu não atropelar ele antes de colocá-los no canal e inseri-los na

**Rodrigo Silva De Carvalho:** Так.

**Ana Lucia:** na agenda. Acabando aqui, eu já vou disparar os invites das agendas da semana que vem.

  
  

### **00:41:51**

  

**Rodrigo Silva De Carvalho:** Что?

**Ana Lucia:** Eh, e eu acho que o que eu posso ajudar aqui, talvez é eu me aproximar um pouco ali do time de CRE de marketing para aprofundar um pouco mais lá sobre questão de braz e tudo mais e talvez ver se em algum momento a gente envolva algum deles aqui nessa agenda também. Apesar que isso também está com o Thiago hoje. Quem cuida da frente de Acquisition é o Thiago. Talvez ele mesmo conseguindo priorizar a agenda, ele consiga ajudar a gente a destravar algumas coisas.

**Miriam Komatsu:** Так.

**Ana Lucia:** Mas eu vou no paralelo tentando ver algumas alternativas.

**Rodrigo Silva De Carvalho:** O time de CX hoje fica na estrutura de CRM ou é são duas entidades completamente separadas,

**Ana Lucia:** separados.

**Rodrigo Silva De Carvalho:** tá? E essas coisas a gente acabava convergindo, tá? nas casas passadas, só para não mesma área necessariamente, mas quando a gente falava sobre comunicação, essas duas áreas eram muito presentes.

**Ana Lucia:** Ô Caio tá pensando,

**Caio Quini:** Nossa,

**Ana Lucia:** eu falei m\*\*\*\*, Caio.

**Caio Quini:** não, não.

  
  

### **00:42:49**

  

**Ana Lucia:** Pode falar,

**Caio Quini:** Tô pensando no que o Rodrigo falou.

**Ana Lucia:** né? É porque hoje essa estrutura de CRN tá debaixo de marketing e CX tá em outro rolê

**Caio Quini:** É.

**Ana Lucia:** que é a estrutura do Renato que cuida de operação de venda, atendimento a cliente e cobrança.

**Rodrigo Silva De Carvalho:** Угуm.

**Ana Lucia:** E a é porque assim, em teoria a gente tem uma área que deveria tá gravando, ah, vou falar f\*\*\*-se. É, a gente deveria ter uma área que seria de marketing em growth, mas esse growth não é tão explorado quanto a parte de marketing. Acho que se a gente tivesse uma área mais forte de growth, essas coisas estariam mais próximas.

**Rodrigo Silva De Carvalho:** Marte que a gente tem aqui. Tem alguém responsável? Tem.

**Ana Lucia:** Tem fica dentro da área de marketing fazendo interface com o time de acquisition

**Caio Quini:** É a Ana.

**Ana Lucia:** ali do do Thiago.

**Rodrigo Silva De Carvalho:** Entendi.

**Caio Quini:** É,

**Ana Lucia:** Beleza.

**Caio Quini:** essa galera vai ter que ser envolvida porque no fim o o output ali vai virar input para eles, né?

  
  

### **00:43:51**

  

**Rodrigo Silva De Carvalho:** Sim.

**Caio Quini:** Mas eu acho que é mais simples, né? O eles tendo o output, o input eh para levar para lá é é mais fácil, né? que daí é sinal, por exemplo, que eles já usam hoje, eles já consomem da CDP, da os dados de modelo, dados eh atualizados ali diariamente. Eu acho que o mais complexo é a gente criar as coisas,

**Rodrigo Silva De Carvalho:** Se o Brazy fizer o que o Aurélio falou que vai fazer,

**Eduardo Costa:** Essa iniciativa, a gente tá num nessas conversas mais alto nível, mas vocês vem impossibilidade de algo começar a ser trabalhado em relação a isso ainda em Q4 ou deve ser algo mais paraa frente?

**Ana Lucia:** Eu acho que depende, Edu. Eu acho que no Q4 a gente deveria amadurecer essa visão, essa conversa. Talvez se a gente entender que tem algum case pra gente ir rodando uma poquezinha para validar o que a gente tá falando, mas eu acho que tração mesmo fica pro ano que vem, tá?

**Caio Quini:** Oh.

**Ana Lucia:** Yeah.

**Caio Quini:** Yeah.

**Ana Lucia:** O que eu acho é que lá naqueles nossos temas de estruturação,

  
  

### **00:45:00**

  

**Caio Quini:** Loro

**Ana Lucia:** reestruturação e modernização de collections, a gente tem que fazer muito bem a parte que não depende dessa discussão, que é a reestruturação em si, né? Então, matalon restructor, unificar as calculadoras, sentar com margulhas para entender qual que é a lógica de reestruturação de contrato que a gente tem que aplicar, alinhar muito bem com Margulhes e com a Érica, a questão de funding, isso e etc. E a gente vai ter uma camadinha de inteligência que ainda vai ser muito rudimentar, vai ser a nossa pó de um motorzinho interno e etc. A gente vai evoluindar aqui para entender no ano que vem para onde que essa parte dessa inteligência vai conectar nisso tudo, tá?

**Caio Quini:** Ô, ô, Nalô,

**Ana Lucia:** Alo.

**Caio Quini:** ontem aí na no papo que a gente fez, eh, o Lucas trouxe um ponto que eu tinha até, acho que eu tinha até comentado no primeiro papo que a gente fez sobre uma frente que ele tá puxando junto com a, com a Karina de Profitability ali e ele me me puxou ali para ajudar também, que a ideia é muito parecida com o que a gente tá querendo fazer, sabe?

  
  

### **00:46:13**

  

**Caio Quini:** De usar alguns inputs para tomar uma decisão mais numa visão 360 daquela pessoa, sabe? Será que eu ofereço desconto ou não para essa pessoa baseado nos inputs de rentabilidade que ela me traz, facilidade de eu encontrar a garantia daquela pessoa e tal? Acho que tem muito potencial de ser essa poquezinha que você tá comentando, porque ela tá andando meio que apartado do todo com pessoas com uma dedicação ali que não é exclusiva, sabe? Mas que tem uma importância, tem um viés muito analítico mesmo de pô, o que que faz sentido baseado no dado. Então, acho que pode ser bem legal da gente usar como teste aqui pra nossa estrutura, sabe? E no fim do dia vai ser isso, rodar o o um algoritmo para um uma base do nosso portfólio e decidir para quem com quem que a gente fala, com quem que a gente dá desconto e tudo mais, sabe? Pode ser um caminho.

**Ana Lucia:** Sim, essa frente tá em andamento ali com modernização de collections, mas ainda numa estrutura não tão inteligente assim, ainda tá bastante fixa as regras, mas a gente vai falando, vou precisar migrar para outra, vou disparar as agendas a partir de terça, vou tentar segunda-feira sentar, pelo menos eu, Thaago, Aurélio pra gente bater algumas coisas antes da agenda de terça com todos vocês, tá bom?

**Caio Quini:** Muito obrigado.

**Ana Lucia:** Valeu.

**Rodrigo Silva De Carvalho:** Belê, valeu,

**Ana Lucia:** Bom final de semana para quem não vira mais aí.

**Rodrigo Silva De Carvalho:** até mais. Co?

**Ana Lucia:** Ciao.

**Caio Quini:** Boas férias,

**Ana Lucia:** Ciao.

**Caio Quini:** Edu.

**Eduardo Costa:** Ciao.

  
  

### **A transcrição foi encerrada após 00:47:41**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Anotações  

 23 de jun. de 2025

## Monográfico - User Account

Convidados [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Ann Williams](mailto:ann.williams@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Sergio Furio](mailto:sergio@creditas.com.br) [Pedro Freitas](mailto:pedro.freitas@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Pedro Correia](mailto:pedro.correia@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Camila Maria Goncalves Biancho](mailto:camila.biancho@creditas.com) [Vinicius Goromar](mailto:vinicius.goromar@creditas.com.br) [Vivian Mazzoni Cavalcante](mailto:vivian.cavalcante@creditas.com)

Anexos [Monográfico - User Account](https://www.google.com/calendar/event?eid=NnRwdWJnanJjdmcxN2ducjFkaDQzZHN0Y20gcGVkcm8uZnJlaXRhc0BjcmVkaXRhcy5jb20uYnI) [User Account Squad - jun/25 - v2](https://docs.google.com/document/d/1Qk5jv_WUv4Oxq9hwoZqDzr8MGQBfiohCyA1T7SlXmQ8/edit?tab=t.0) 

Registros da reunião [Transcrição](?tab=t.rh9zjiq2xbc7) 

  

### Resumo

Marcos Masuchi iniciou a discussão sobre a confusão de dados cadastrais e a necessidade de um registro único de clientes com o Persons V2, visando resolver problemas da LGPD e centralizar informações. A proposta inclui validação de dados e distinção entre dados informados e enriquecidos, com o Persons alimentando o MDM para inteligência de dados, embora preocupações sobre a duplicação de dados históricos e o escopo exato do projeto tenham sido levantadas por Marcos Masuchi e Aurélio Saraiva. Os participantes discutiram o fluxo de dados, a implementação gradual por sistema e os benefícios da centralização para conformidade regulatória.

### Detalhes

  - **Visão Geral da Arquitetura Atual e Confusão de Dados** Marcos Masuchi iniciou a discussão abordando as dores relacionadas à arquitetura atual e à arquitetura imaginada para as histórias dos clientes, mencionando a confusão entre "user account personal". Ele ressaltou que a arquitetura atual centralizada em tecnologia possui diferentes registros para o mesmo cliente, dificultando a obtenção de um registro único na migração para o V2.
  - **Evolução da Persons para Registro Único** Marcos Masuchi explicou que a Persons V2 se propõe a evoluir da V1 para criar um registro único e centralizado dos dados cadastrais informados pelo cliente, distinguindo-os dos dados enriquecidos. Ele levantou dúvidas sobre o conceito, questionando se informações básicas como CPF e nome seriam suficientes para o registro único ([00:01:41](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.fxy3d02acfik)).
  - **Prioridade do Dado Cadastral e Desafios da LGPD** Marcos Masuchi enfatizou a prioridade de resolver a parte do dado cadastral do cliente devido a desafios como a LGPD, mencionando a dificuldade em deletar ou alterar dados em diferentes bancos de dados. Ele questionou se a exclusão ou alteração de dados se aplicaria apenas aos dados informados pelo cliente ou também aos dados enriquecidos ([00:03:09](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.9bap7ygrt0ni)).
  - **Persons como Solução para LGPD e Centralização de Dados** Marcos Masuchi ponderou se o Persons seria uma solução para a LGPD, discutindo se a exclusão de um registro apagaria o dado central e os dados acessórios. Ele mencionou a importância de ter uma plataforma única e centralizada para lidar com as obrigações da LGPD, como a exclusão de dados, e questionou se as plataformas não centralizadas continuariam existindo ([00:04:43](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.gm8g16xk7c8k)).
  - **Identificação Única do Cliente e Visão Unificada** Marcos Masuchi destacou que o Persons visa identificar a pessoa por um ID único, facilitando a localização de dados em diferentes partes da estrutura. Ele explicou que a intenção é ter uma chave primária para obter uma visão única do cliente, mesmo que seus dados estejam em diferentes aplicações e momentos ([00:06:12](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.2h5cahhx2h3h)).
  - **Distinção entre CPF e ID de Persons e Anonimização** Marcos Masuchi ressaltou que o ID de Persons não precisa ser o CPF e não deve sê-lo para garantir a anonimização dos dados. Ele explicou que as áreas que precisam de dados específicos os solicitarão por meio desse ID, coletando apenas as informações necessárias ([00:07:46](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.fkjquw7x5y2)).
  - **Validação de Dados no Persons V2** Marcos Masuchi informou que a proposta da versão 2 do Persons inclui a validação dos dados informados pelo cliente, tanto na inserção quanto na edição, com a colaboração do time do André para definir as validações necessárias. Ele mencionou a evolução das validações estáticas, como a verificação dos dígitos do CPF ([00:09:34](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.v2dcr5rz75eg)).
  - **Tratamento de Dados Incorretos e Verificação na Jornada do Cliente** Marcos Masuchi discutiu o cenário em que o cliente informa dados incorretos, como um nome errado. Ele explicou que esses dados serão recebidos, mas não marcados como verificados inicialmente. A verificação ocorrerá conforme o cliente avança na jornada, melhorando a experiência e marcando o que é confiável ([00:10:46](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.av34rmbw4xn0)).
  - **Riqueza das Verificações e Casos de Alteração de Nome** Marcos Masuchi detalhou que, após a verificação do nome, se o cliente retornar em uma jornada não confiável, o nome não será alterado. No entanto, em casos de alteração de nome por decisão judicial, a alteração poderá ser feita mesmo que o dado esteja verificado ([00:11:58](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.9t4etwtr6wyn)).
  - **Uso do Dado Cadastral em Diferentes Momentos da Jornada** Marcos Masuchi explicou que, mesmo que um dado cadastral possa estar incorreto, ele ainda será usado em certos momentos da jornada. Por exemplo, o cliente verá o nome "Xuxa" ao logar no aplicativo, mesmo que a empresa saiba que está errado. Ele ressaltou a importância do controle do dado cadastral informado pelo cliente ([00:13:08](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.xok74p715wz5)).
  - **Reaproveitamento de Dados Válidos e Simplificação da Jornada** Marcos Masuchi mencionou a possibilidade de reaproveitar dados já validados do cliente, como documentos, através da amarração com o ID de Persons, evitando solicitar informações repetidamente. Ele destacou os ganhos em simplificar a jornada do cliente que se identifica corretamente no início ([00:14:21](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.txvstzkh2nv9)).
  - **Ganhos de Custo e Regulatórios com a Centralização** Marcos Masuchi apontou ganhos de custo ao evitar múltiplas cópias de dados e processos como biometria, e ganhos regulatórios ao centralizar os dados cadastrais, desde que esses dados deixem de ser informados em outros lugares. Aurélio Saraiva complementou explicando que os outros sistemas não verão mais o CPF, consumindo os dados do Persons através do ID ([00:15:34](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.6fx4ds1jfrt4)).
  - **Críticas à Apresentação Visual e Necessidade de Diagramas Claros** Marcos Masuchi expressou sua frustração com a apresentação visual do Miro e do Word, considerando-os inadequados para explicar a arquitetura. Ele enfatizou a necessidade de diagramas claros e completos em uma única página para facilitar o entendimento ([00:16:45](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.d745iqxd5s4z)).
  - **Fluxo de Dados Cadastrais para o Persons** Marcos Masuchi descreveu o fluxo dos dados cadastrais informados pelo cliente em diferentes jornadas de originação, que são centralizados no Persons. Ele esclareceu que os dados da jornada de originação que vão para o Persons são um subconjunto dos dados coletados ([00:19:08](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.52wnvq3au6uo)).
  - **Uso de Dados Cadastrais para Comunicações e Cobrança** Marcos Masuchi explicou que os dados cadastrais no Persons servem para comunicações recorrentes e transacionais. Ele diferenciou o e-mail informado para uma solicitação específica do e-mail para cobrança recorrente, que pode ser o cadastrado ([00:20:20](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.2qxxvnhgcky0)).
  - **Multiplicidade de Contatos e Definição de Primário** Marcos Masuchi levantou a questão de como lidar com múltiplos e-mails e telefones de um cliente no Persons, sugerindo a definição de um e-mail e telefone primários. Ele indicou que o Persons pode salvar múltiplos dados por usuário ([00:21:19](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.3jrjyno6zsos)).
  - **Legitimidade para Buscar Informações e Foco no Dado Informado** Marcos Masuchi discutiu a necessidade de ter legitimidade para buscar informações do cliente, uma vez que o cadastro inicial é a fonte primária. Ele reforçou que o Persons servirá para os pontos da jornada em que se quer usar o que o cliente informou ([00:22:38](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.ipijruhlczrw)).
  - **Desafio de Centralização e Integração com MDM** Marcos Masuchi expressou preocupação em criar um problema semelhante ao atual dentro do Persons devido à diversidade de processos de coleta de dados. Ele explicou que o Persons alimentará o MDM (Master Data Management), que será o produto de dados de inteligência para determinar o melhor contato ([00:24:04](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.9876hjitxhje)).
  - **Histórico de Dados e Inteligência do MDM** Marcos Masuchi detalhou que o Persons manterá o histórico das informações fornecidas pelo cliente, permitindo ao MDM identificar padrões e o melhor contato. O MDM atuará como um "birô interno" da Acreditas, enriquecendo e limpando os dados ([00:25:22](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.ylgu9jhnyzd7)).
  - **Funcionamento Integrado do Persons e MDM** Marcos Masuchi descreveu o Persons como um intermediário que valida dados e os envia para o MDM, onde o histórico é mantido. O MDM, por sua vez, fornece dados limpos e enriquecidos para outros sistemas, como o CRM, e pode identificar dados inválidos ([00:27:01](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.lv2zpthlgo4i)).
  - **Dependência do MDM das Melhorias do Persons** Thiago Goncalves questionou Dani sobre a dependência do MDM das melhorias do Persons, como a redução da quantidade de contatos na quarentena. Marcos Masuchi complementou com o exemplo de nomes incorretos e a dificuldade em identificar o dono dos dados ([00:28:27](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.ce456c55adoo)).
  - **Validação de Dados na Jornada de Benefícios** Marcos Masuchi informou que na jornada de benefícios, o telefone e o e-mail do cliente são validados, e essa informação verificada será enviada para o Persons e compartilhada com o CRM como o melhor contato do cliente ([00:31:02](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.b4b3krkxlwxc)).
  - **Escopo do Projeto Persons e Dúvidas sobre o MDM** Marcos Masuchi explicou que o time está delimitando o escopo do projeto Persons, focando nas evoluções relacionadas a ele. Ele expressou dúvidas sobre a integração com o MDM e a definição exata de quais dados pertencerão ao Persons ([00:32:18](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.8uok70rvh5zn)).
  - **Limitação do Escopo do Projeto para Entregas Rápidas** Marcos Masuchi enfatizou a importância de limitar o escopo do projeto Persons para atacar problemas de forma mais eficiente e obter resultados mais rápidos. Ele sugeriu reduzir o número de campos a serem implementados inicialmente ([00:33:49](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.f5bke5bbmpd6)).
  - **Definição dos Dados Cadastrais no Persons** Marcos Masuchi buscou uma definição exata dos dados cadastrais que farão parte do Persons, distinguindo entre dados de contato (e-mail, telefone), endereço, patrimônio, renda e dados profissionais. Ele propôs isolar patrimônio e renda do escopo inicial ([00:35:27](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.3sx597rpjgl)).
  - **Situação Profissional como Dado Cadastral ou de Crédito** Marcos Masuchi questionou se a situação profissional do cliente seria um dado cadastral ou um dado específico para solicitação de crédito, sugerindo que, por ter alterações menos frequentes que outros dados, poderia ser tratado separadamente ([00:36:44](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.xhnyeh8npeyr)).
  - **Implementação Gradual do Persons por Sistema** Aurélio Saraiva explicou que a implementação do Persons pode ser feita gradualmente, sistema por sistema, começando a alimentar e consumir dados do Persons a cada nova solicitação. Marcos Masuchi exemplificou com o sistema de aquisição ([00:36:44](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.xhnyeh8npeyr)).
  - **Migração de Dados Pessoais para o Persons e Centralização** Aurélio Saraiva reforçou que o ideal é que os sistemas não possuam dados pessoais (PII), e que tudo seja centralizado no Persons (Pil). Marcos Masuchi questionou o processo de migração de dados existentes no Auto Equity para o Persons, incluindo o histórico ([00:39:19](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.259pfableki6)).
  - **Migração do Histórico e Dados Inválidos** Aurélio Saraiva esclareceu que a migração do histórico completo de solicitações não seria realizada devido ao grande esforço e à presença de muitos dados inválidos. Ele propôs que a migração para o Persons V2 se concentrasse nos dados a partir de um certo ponto, mantendo o histórico no MDM ([00:40:33](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.m8bzojro0nq3)).
  - **Benefícios da Centralização para a LGPD** Aurélio Saraiva destacou que, para questões relacionadas à LGPD, a centralização dos dados no MDM ou data lake com a chave do Persons permitirá remover dados de um único ponto, em vez de múltiplos sistemas ([00:41:36](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.69ojendhzgxd)).
  - **Continuidade da Duplicação sem Migração Histórica** Marcos Masuchi expressou preocupação de que, sem a migração dos 20 milhões de registros históricos, a duplicação de dados persistiria, com dados no sistema legado e novos registros no Persons, não trazendo o benefício esperado a longo prazo ([00:41:36](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.69ojendhzgxd)).
  - **Migração de Contratos e Dados de Clientes Ativos e Inativos** Aurélio Saraiva informou que a migração para o Persons contemplará todos os contratos e dados de clientes ativos e inativos, com os quais a empresa tem confiança, como os dados das estruturas de collect e bifinops. Ele esclareceu que as solicitações de empréstimo antigas que não foram concretizadas não serão migradas para o V2 ([00:42:53](https://docs.google.com/document/d/1Prs-RF3azJou4ZTi0D0PkhuPbcyL6AkB-NVDxPPyalk/edit?ouid=108913238464406425154#heading=h.h538qhrzu823)).
  - **Revisão da Solução em Relação ao Problema Inicial** Marcos Masuchi concluiu expressando sua dúvida se o projeto Persons realmente resolverá o problema de dispersão e duplicação de dados definido inicialmente, ou se a solução proposta não aborda completamente o problema original .

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=g8o4EuT4GogUN9EeiGPUDxIQOAIIigIgABgFCA)

# ð Transcrição  

 23 de jun. de 2025

## Monográfico - User Account - Transcrição

### 00:00:00

   
**Marcos Masuchi:** Basicamente se propõ tá no está no arquitetura atual e não é que vocês fizeram aí um par de gráficos que é importante que vocês se referam a eles, não para ajuda esse desenho para no e isto e bom estou percebendo claramente o seguinte, tá? para narrativas o Word funciona muito bem para mostrar uma página na tela não funciona bem tá porque tem a metade da página está ocupada por coisas que não são então às vezes de verdade tá tem uma chama PowerPoint que também funciona tá não esqueçamos que ele funciona tem uma utilidade serve para algumas coisas tá o Miro também funciona bem para arquitetura pode mas hoje hoje na aretura atual hoje a gente usa uma plataforma que ela já existia, né? foi criada no passado de trazer de refutar esse foro. A questão é que ela foi criada de uma forma que sempre inserido um dado novo. Então se o cliente tá indo por alto e o registro alto ali, se vem alcido. Também fala que eh tá centralizado em tecnologia, mas são diferentes registros pro mesmo cliente. Então na migração da parte do V2 a gente quer que tenha de fato um registro, que seja um registro para aquela pessoa.  
   
 

### 00:01:41

   
**Marcos Masuchi:** É, e aí quando a gente e aí n Então ali é a representação mais ou menos hoje de personinho é uma mesma plataforma, mas cada bi fazendo a sua inserção de registro ali, essas coisas vão necessariamente se comunicando, né, e tudo mais. Desculpa. Eh, quando a gente desce pro aí a gente tá falando de de algumas mudanças aqui, mas principalmente só para exemplo, né, pessoal? Sempre pergunta, user account é a mesma coisa que person? User account squad e persons é a plataforma que a gente quer evoluir da user account é o nome do meu pai. É de um fod hum não, não, que é f\*\*\*. Quando eu trabalhar já eh, mas ele se propõe basicamente a evoluir a Persons da V1 para V2, que aí de fato é para ver essa centralização e a gente tem esse registro único. E aqui quando a gente tá falando desse registro único, é o dado cadastral que o cliente informa pra gente. versus é o dado que ele cadastra, não é o dado que a gente enriquece pro Miros e etc. Esse conceito para mim é bem estranho, tá? Então se eu entro lá e boto meu CPF e boto nome posso e sobrenome posso, serve ou não serve? Então persons, eh na nessa proposta cada pessoa tem o seu ID, um ID único dessa pessoa.  
   
 

### 00:03:09

   
**Marcos Masuchi:** Então através do ID de persons, eu consigo chegar no ID dele e encontrar dados enriquecidos. Então funciona como uma ponte, mas o que a gente quer resolver primeiro com a Squad, de fato, é a parte do dado cadastral do cliente transacional, dado que o cliente se cadastra, tá? E qual é a utilidade disso? E por isso é o mais prioritário que a gente tem, qual é o motivo para qual você faz que essa é a maior prioridade? Hoje a gente tem alguns desafios, né? Então, por exemplo, eh, quando a gente tá falando até de LGPD, chegando, a gente tem algumas questões hoje que a gente já tem de LGPD que são muito difíceis pra gente, a questão de entre aspas deleção de um dado de um cliente, a gente tem que sair por aí varendo diferentes vagos. A gente também tem questão de alteração de Isso é válido para o dado informado pelo cliente e também para o dado requerido ou só para o dado e informado para o cliente? só informar só informar isso me traz um CPF e aí tenho na outra tabela tem o CPF e o monte de informação que eu coletei nesse cliente é até uma questão de bem também ele mé faz inspeção em masso de dados cadastrados e ele pede me mostra onde que você tem informação pro cliente te informou e se você tem créditos e ele foi pedindo essas alterações para ele já terer também fal identifica o que que foi dado que o cliente foi te informando para saber que a informação que é dele ou você pode enriquecer, você fala, você pode enriquecer não tem nenhum lugar falando você tem que deletar ou você tem que alterar essa informa  
   
 

### 00:04:43

   
**Marcos Masuchi:** que é o que é a unidade aqui, por exemplo, com eu preciso apagar o sistema ou não apagar é útese para entende se o person é uma solução para LGPD então temos que aprofundar LGPD e esquecer sobre o resto e depois resgatamos o resto. Se um cliente vendo falar, eu quero que vocês apaguem no registro segundo LGPD, e por isso vai apagar o dado central e também os dados acessórios ou só dados? Tem nos trazido outro contexto muito diferente da maneira que a gente tem enxergado LGP. Então, e essa história de que eu tinha que excluir, pelo que ela tinha explicado, não existe. Verdade. Você tinha uma série de de ferramentas para você conseguir deixar o cliente não pedir exclusão e com e e até se pedir exclusão. Eh, peruntar um pouco eu assustei, eu confesso quando eu cheguei porque mas a pergunta a pergunta é você está falando, temos dificuldades a palavra ou excluir você pode fazer boca com Deus não me importa masagar artigo 10 atacando con um uma plataforma única centralizada mas o ponto é que tenho um monte de plataformas que van a continuar sendo não centralizadas nos permite não fazer o o resto de coisa só para ser desacentralizada. Isso que estavam falando é não. Se você tiver obrigação, se você perder impostos, tem que eliminar o darizar mais você vai ter que adonizar mais.  
   
 

### 00:06:12

   
**Marcos Masuchi:** Então por que isso que você está trazendo resolve o problema? Porque aí eu identifico a pessoa como idioma. Hoje para eu encontrar, eu acho que a Dani consegue aprofundar melhor como é que isso lá em dados a gente tem essa confusão. A gente hoje tem muita dificuldade de identificar os dados de uma pessoa porque a gente não tem esse ID, esse registro. Então, se o cliente entra em contato com a gente, eu não consigo fazer uma pesquisa rápida e saberem todos os lugares da estrutura onde a gente tem dado daquela pessoa. Então hoje isso aqui não, não, perfeitamente. Então esse carner então que não terá não terá CPF em nenhum outro lugar que acho que pertence essa pergunta não faz sentido. Levaria para verantes para poder apagar se você tivesse que apagar. faz sentido, mas talvez não seja o ponto principal aqui. Se você depois se você tem um primary key, onde eh todos os dados do cliente que que são eh específicos para, por exemplo, cobranços, como exemplo que estávamos falando da outra vez, aí você decide lá na lá d política que você está seguindo de LGPD, se você vai apagar tudo, anonimizar tudo ou só daquela parte. Acho que o grande propósito aqui é a gente entender como vai funcionar esse negócio de ter um primer que que é o cliente para a gente poder ter a visão única do cliente e se trabalhando em diferentes eh aplicações e momentos e eus, mas não sem estar conectado ao central.  
   
 

### 00:07:46

   
**Marcos Masuchi:** Então se você faz com aí em expliquem isso porque isso é diferente do que vocês acabaram de falar. Outra coisa parece ótima, mas é diferente se isso é assim só tem CPF num só lugar não tem CPF nenhum outro lugar de todas as porque no momento que tem CPF em outros lugares já acabou essa eu acho que assim no prazo conforme forem conectando a gente passa eu personal ID que é a chave principal que um ID um ID não precisa necessariamente ser o CPF não deve ser um CPF CP Além do que você também não trafega as outras informações que não são necessárias, né? Então assim, a área que precisa de nada, ela vai coletar eh eh bem numa linha de vou chamar de soss aqui, ó, desculpa a utilização, mas é ó, para esse ID eu quero os contatos dele. Para esse ID ele você vai perdindo o dado e vai coletando a informação que você só que você precisa. Essa visão de a único, ela faz com que a gente consiga entregar a mesma experiência do cliente, né, na B de alto. como consen claro que me estou perdendo en como se executa isto e porque me está dando una sensação un pouco de dor de barriga de diferentes contextos que non necesisamente se falan uns com outros, então um a está falando eh dado está anonimizado e portanto o CPF não está por rodando em nenhum lugar estaria só na persona lá dentro tem um ID e o ID é o que trafega CPF não existe em outro lugar não isso necessariamente esse você tem assim ou não é assim Prime o único ID, mas o primer key não pode ser CPF porque nesse momento você quebra o princípio da anonim anonimização do dado.  
   
 

### 00:09:34

   
**Marcos Masuchi:** Se você tem CPF em todos os lugares acabou, então eu vou ter um Sim. E o CPF que está guardadinho para que no momento que o cliente fale para ti o CPF acabou. Já tem um ID que um ID pode ser posso. Tá bom. Aí você na tá falando dentro do person só está o que cria ou falho. As coordas acessórias não. Então se eu fio errado e a gente não corrige esse erro, esse dado estará lá errado. E se o cliente não quer mudar, a gente vai continuar com um um um dado informado para cliente que errado. Mas entre aspas faz validações. A a proposta da vers2 é que esse dado também seja validado. A gente tá conversando com o tio do André para entender em cada etapa, seja na inserção do dado ou na edição, quais validações a gente teria que fazer com vírus e etc. E também a gente já tá evoluindo com a parte das eh validações estáticas. Então, por exemplo, a gente sabe que o CPF, os últimos dois dígitos são uma verificação dos dos primeiros, né, dígitos. E aí a gente tem uma fórmula que valida isso, é nome, tem que ter nome e sobrenome, data de nascimento não pode ser anterior a 1900, não pode ser no futuro, etc.  
   
 

### 00:10:46

   
**Marcos Masuchi:** Então tem validações básicas que a persona já se propõe a fazer, tá? E aí em conjunto com o André a gente vai Sim. Sim. Mas mas é isso, só que insisto nisto porque que não se est um pouco perdido, tá? Se o cliente fala a aconteceu o tempo todo, tá? Uhum. que o cliente não quer botar o nome dele, não quer, tá? Então bota o nome errado. Se o cliente bota o nome e o nome está errado, se nome vai ficar claro. E se o cliente não fala que ele quer mudar, ele vai ficar errado. É isso aqui tem. Eu eu tenho um ótimo exemplo pro nome errado. Eh, tem Xuxa e sa nossa base. Oi. Xuxa e sa alegria. A pessoa escreveu isso apenas simulando. A gente vai receber esse dado sim. Só que ele não tem uma marcação de verificar. Quer dizer, se a Be quiser consumir, ela vai consumir, mas ela ela sabe que não sabemos, foi o que a pessoa informou. Assim, conforme a pessoa vai avaliçando na nossa jornada, que eu acho que é o grande ponto que a gente melhora na experiência, é a gente vai marcando o que é verificado, o que é confiado.  
   
 

### 00:11:58

   
**Marcos Masuchi:** E aí, nesse momento, a Xuxa vai ser sugestida pelo nome correto. Quando ele vai no contrato, tem que funcionar de contrato, alguém vai validar ela no final. É. Aí, aí a gente validou hoje essa riqueza de ter validado que faz, eu tenho cinco versões, uma é Xuxa e outra é o nome da pessoa correta. essa riqueza que quer dizer a partir desse momento que ela verificou, a gente, se ela voltar numa outra jornada com uma jornada que a gente sabe que não é confiável, a gente não vai alterar o nome dela. Mas ao mesmo tempo, se a gente tiver um caso de que a gente tem caso de pedido de nome morto, né, a pessoa alterou o nome na justiça, ela quer pedir uma alteração, aí a gente tem esse caso, a gente consegue alterar mesmo estando verificado. Então o que que a gente quer trazer aqui é essa riqueza do das verificações. Então olha, essa é uma renda verificada. A pessoa colocou, desculpa, desculpa, eu não falei isso. Estou quero entender o contexto que estamos limitando o papel do Mas eu acho que só adicionando um ponto aqui, acho que tem essas questões da verificação e comentaram, mas assim como a Dani comentou sempre vai poder ter um dado errado ali no máximo a gente vai tentar marcar.  
   
 

### 00:13:08

   
**Marcos Masuchi:** Só que o ponto é ainda assim a gente tem momentos na jornada em que a gente quer usar o dado cadastral, por mais que ele possa estar errado. Então, por exemplo, pessoa colocou o nome Xuxa, quando ela loga no app, ela tem que ver o Xuxa, por mais que a gente saiba, saiba que está errado. Então, tem pelo menos ou ela vai fazer uma solicitação nova do empréstimo, por mais que a gente sabe que aquele dado dá errado, a gente não pode substituir para um birô para ela ver ali o que a gente tá usando. Então acho que a gente t esse controle do dado cadastral que é o que pois nos bancos o que acontece é que existe um nome cadastral, mas é que é um nome que precisa de validação e senão o cliente não acaba o cadastro. É coisas que dá pra gente checar aí começaria a fazer a checagem que dá para fazer, a gente começaria a fazer, a gente começaria a fazer, mas isso a originação está alinhado com esse tema porque que acontece, não se for em um banco você entra entre verificar o seu ID, senão continua não pode abrir conta sem ter uma verificação de na jornada não se de originação o cliente fazendo home que tem 3 meses até o último minuto onde ele tem que tem que assinar o contrato não validado tudo no avaliador e o problema é que se você bota validação no meio aí você trabalha os de contratação e essa e além disso, 99% dos nossos  
   
 

### 00:14:21

   
**Marcos Masuchi:** personam o produto, não portanto nunca deveriam eh necessariamente ter qualidad tendo um pouco de dificuldade. Lidamos com issos importantes só uma discussão que gente, desculpa, o Pedro levantou a mão lá também só para não levantem a mão, gente. Fale não se não se vê. Mas  
**Pedro Correia:** Desculpa,  
**Marcos Masuchi:** continua aí, depois ele fala.  
**Pedro Correia:** não.  
**Marcos Masuchi:** Eu vou continuar.  
**Pedro Correia:** Eh, tá  
**Marcos Masuchi:** Não, que eu ia falar assim, aí você puxa na sequência, Pedro, por favor. Eh, um exemplo que a gente tá falando lá em benefícios, por exemplo, que é aquela questão, ah, ao invés da gente ter várias jornadas, a gente deveria ver que a gente já tem desse cliente que ainda está válido e a gente aproveitar nem exibir para ele pedir. Por exemplo, documentoscopia. Eu eu já tenho uma base de documents e etc, né? Que numa amarração de uma ide de person documents, eu poderia reaproveitar e falar: "Esse documento ainda é válido e eu nem peço isso pro cliente". Então tem uma questão de como é que a gente trabalha para não gerar muita aflição ali no finil, de repente vai deixando ele colocar algumas coisas não estão verificadas e a gente coloca um ponto a partir de onde essas coisas começam a ter que ser verificadas para poder avançar.  
   
 

### 00:15:34

   
**Marcos Masuchi:** Mas eu acho que tem ganhos da gente conseguir eh resumir a jornada dos clientes que se identificar corretamente lá no começo e a gente fazer uma jornada mais simplificada e tem até oportunidade de edição de custo. Então muitas copias que eu faria essa biometrinha ela válida, eu poderia bometria, uma série de coisas. essa essa avaliação serve até que deixa de servir, não tem uma velocidade do caráter que sucede e aí acho que esses ganhos regulatórios que a gente já comentou tem um ganho opacional que é toda mudança de dado cadastral hoje é basicamente dado regulatório são válidos sempre que a gente deixe de informar esse mesmo dado em outros lugares porque se a gente continuar informando esses dados em outros lugares deixamos ter o ganho regulatório. Ah, voltando lá que se tiver lá que a gente abriu outra. Sim, a ideia era aquela os outros todos outros sistemas iam ter um peri eles não iam mais ver CPF. Inclusive ele tava me explicando isso. A ideia seria, por exemplo, chegou um novo cadastro lá em Autoept, você perde todo o dado cadastral, esse dado automaticamente já vai pra persone. Quando o auto precisar de novo, auto consume consome de person através do personag. Eh, mas aí eu acho que outros ganhos também são que entram nas outras que a gente trouxe no último que era versus MDM.  
   
 

### 00:16:45

   
**Marcos Masuchi:** O MDM sim inteligência de MDM é o quê? Onde está isso? Aqui está. É conecta, tá? Esse é aquele produto de dados de você. Isso é o que fala, eu fico este gente. Ele precisa melhorar isso, gente. Não dá. O miro é uma bosta. O Word é uma bosta. Não dá para ler. Se você está aí, olhem, olhem isso. Olhem isso. Se coloquem aqui, se coloquem aqui. Não dá, não dá. Pensem que quando você est em casa pensem numa tela que é desse tamanho e que a tua sessa tila, se foi quando o meu conselho para explicar as coisas outra m\*\*\*\* não posso levar o Miro, não posso levar o Excel, não posso levar o Word, tenho que mostrar algo porque sei que só tem aquela página, gente, pelo amor de Deus, tenha respeito com vocês mesmo, porque senão vocês parecem amadores simplesmente por não dedicar o tempo para botar em uma página inteira o diagrama que vocês querem neciar. Aí sim dediquem uma p\*\*\* hora a fazer o diagrama e às vezes a gente eu deixi de enxergar com você.  
   
 

### 00:17:47

   
**Marcos Masuchi:** Desculpem eu falar preocupar, mas aí não dá para ver se é muito mais fácil ver aqui no miro aqui entre a gente porque dá para expandir o niro. Mas e aqui como eu tô apresentando tempo igual que eu faço a colocar só direito e pensar em cada palavra que aparece aqui para que a fonte caiba. Se cara cabe. Óbvio que cabe. Óbvio que cabe. Mira o telão que tem. que que olha o hotel 80% do hotel está dedicado a ver más fos que não se ven para nada um infinito que está lá uns comentar isso que aí nos é uma tela, unidade de comunicação de verdade uma tela cabe cab c tá entendido tá entendido. A gente vai melhorar pr as próximas. Mas tenta tenta o Walcast pro negócio mesmo assim. Isso fala aí não é que eu acho que tem um problema para a gente não conseguiu projetar aqui. Mas beleza, tá entendido. Vamos fala. Mas eu acho que o ponto era mais que eh na última discussão a gente discutiu muito os casos de negociação, por exemplo. Tem volta alguém, por favor diagrama. É, acho que antes de negócio de de pergunta e resposta específica pessoal online aí vocês acompanhem o documento aí, por favor.  
   
 

### 00:19:08

   
**Marcos Masuchi:** Pode ser fazer um presencial. O pessoal que está revoltou f\*\*\*. Desculpe cara que não dá. Que não dá. Ah, ó. Vamos lá. Assim. Acho que como tá pequeno, talvez é mais fácil você ver no seu. Mas enfim, tem que o cliente ele vai gerar esses dados cadastrais, então são dados informados para ele em qualquer jornada de originação, pode ser novo, return, repeating, cross e e aí po ser jornal, originação ou não, tem um jornal e cadastro. Exato. Aí é o que a gente falou meio alto serviço na edição de dados. Então isso, essa parte no auto serviço na edição de dados também parte de desses spend, tá bom? Eh, e esses dados ele iam para pur, centraliza esses dados. Eh, isso vai para cobrança recorrente, então ou qualquer comunicação. Os dados da jornal de originação que descem para o person é um subconjunto dos dados que están lá dentro. Tem dados que a person não se importa. Sim. Dentro da zona de originação se colet 85 dados, mas para person só vai ter ah cinco, por exemplo, então só descem um subconjunto dos que são informados na originação e atrelados à pessoa e dá uma solicitação.  
   
 

### 00:20:20

   
**Marcos Masuchi:** Perfeito. Tá bom. Beleza. Eh, aí esses dados servem tanto para comunicações recorrentes ou transacionais. Então, por exemplo, o cara acabou de fazer um pedido de empréstimo, eu não vou pegar o melhor e-mail dele, eu tenho que pegar o e-mail que ele acabou de informar para aquela solicitação, eh, ou pro cobrança recorrente. Eu tenho que mandar o boleto recorrente no e-mail que ele informou. Por isso que a importância que eu tava comentando, tem coisa que a gente vai querer usar, o dado cadastral e não o dado mais inteligente. Mas tem outras coisas que a gente vai querer usar o dado Isso é isso aí. Isso aí. O o cara fez a originação, fez com um e-mail e aí depois vamos para processo de cobrança. No processo de cobrança resulta que o e-mail tem que ser diferente ao e-mail que está informado no contrato. Isso pode ou não pode? Pode ser. Ah, sim. Pode ser diferente, tá no contrato. Acho que tem o lance da cobrança recorrente e a cobrança quando vira na implantica. A cobrança recorrente eu preciso mandar para um e-mail que ele cadastrou.  
   
 

### 00:21:19

   
**Marcos Masuchi:** Não necessariamente é o e-mail do contrato. Se houve uma atualização cadastral depois do contrato, eu posso usar porque eu tenho dois proponentes. Às vezes pode ser que eu seja tenha uns dois e-mailos ou não e depois o e-mail de cobrança pode ser que seja um dos dois e ou não? Estou meio que falando que quando falamos de um dato aí um problema que me surge que nos pode acontecer o mesmo de sempre que surge de um jeito e ao final ele se vai mudando com o tempo. E aí o que você está falando é qualquer email ou qualquer telefone que esteja no transacional para FinS vai ter necessariamente também que ser colocado no persus e pode ter vários e-mails e pode ter vários telefones então vai ter mais de um então quando eu estou fora que é um dos grandes benefícios que a gente falava para ter aí um negócio clínico, quando eu estou fora e falo me passa o e-mail deste cara, qual passo e-mail um ou e-mail dois? Acho que a gente não chegou lá, mas provavelmente poderia passar os dois. Person salva mais de um dado pro usuário. Então você pode ter, acho que isso é uma evolução que a gente, né, todo o time vai precisar ter, é a questão de e-mail de cobrança, e-mail cadastral e endereço de cobrança, endereçoal, né?  
   
 

### 00:22:38

   
**Marcos Masuchi:** Então a pessoa pode normalmente coisas também ter um endereço, um e-mail que ele fala qualquer coisa de propagandas o meu e-mail para você enviar o cadastro extra, mas este boleto a cobrança queriment uma uma eu tenho vários e-mails, mas eu coloco que para aquele produto eu quero que a cobrança seja enviada neste e-mail aqui em específico. eh cadastro foi alimentado, você precisa mostrar que você tem legitimidade para buscar essa informação, porque se o cliente te mandou a informação principal no cadastro, em tese essa essa informação principal. Se ele te questionar, vamos tá tirando meu segundo e-mail, se justificar para ele, ele tem informado. É, realmente o pessoal é deixa legado, né? Eh, replica esse contato de Instagram, etc. E aí, se a pessoa quiser mesmo, ela tira a e fala mãe que boletou endereço. Certo. Acho que o ponto só era um filme personing vai servir para essas pontos da jornada em que eu quero usar o que ele me informou. Então, seja pro acho que no transacional é mais simples. Tentando voltar a problema que não está entendido. Só que estou tentando voltar a o problema que estou tentando atacar. Hai um problema de negóci. O problema que estou tentando atacar é o problema de que diferentes bu, diferentes processos tem diferentes mecanismos para coletar informações de referência dos clientes, não?  
   
 

### 00:24:04

   
**Marcos Masuchi:** E a a vida é dura porque os clientes são f\*\*\*, não? E a e aí o que me vai acontecer que pode ser que que na tentativa de resolver esse problema crie um problema igual a esse dentro do person e porque a vida é dura. Eh, e não sei até que ponto me resolve toda a parada da frustração que tenho hoje, que é uma frustração muito lícita, né? Vamos assim, ele vai cadastrar coisas diferentes em cada jornada de validação diferente, porque vai acontecer, mas acho que a ideia seria justamente começar a tentar centralizar isso ele foi fazer, ele já fez uma solicitação em alta, foi tentar fazer em home, já fala, a gente tem esse e-mail aqui, você quer editar, editou, editou para que editas todo. Eh, aí personal alimenta o MDM, que esse assim é o produto de dados de inteligência, quer eu saber, ah, qual que é o melhor contato, qual que é o melhor e-mail, independente do que ele me informou. E aí o o MDM também dá tipo e aí o MDM seria usado para, por exemplo, comunicações de cobrança ou todos os dados de CVN marketing, que inclusive já é usado hoje. Eu dizendo a diferença entre o, ou seja, onde que os dados ficam o MDM ou person em dois. É o MD ele vai ter, por exemplo, a gente fala ali sobre substituição, né?  
   
 

### 00:25:22

   
**Marcos Masuchi:** na person que vai fazer ele tá intercendo toda história. Então a partir do momento que a pessoa vai mandando informação pra gente, a gente vai salvando toda a história e a gente faz a pegar a riqueza das informações da acreditas. Por exemplo, a esse WhatsApp é o caminho que a pessoa tende a responder. Ela costuma responder no WhatsApp de noite a gente é a próxima parte que a gente vai trazer. Então, a gente tem o dado de cobrança, que é, ó, esse telefone que ela filmou, eh, ele não é mais Lid, então ele tem que vai trazer todos os contatos inflamados, vai categorizando e limpando, né? Então esse contato ser disponibiliza pra gente que esse meio não funciona, a gente vai lá limpa ele. DM ele é o nosso birô, alguém falou em alguma reunião aqui, ele passa a funcionar muito como o nosso birô interno creditas, que é pegar toda a riqueza de informação que o cliente já trouxe pra gente ou que os nossos consultores ajudaram ou mesmo que a gente pergamente. O mesmo que a gente pergamente. Eh, backlog não trazer os do que a gente não utiliza o lá. para trazer também categorizando essas informações. Então a gente vai trazer uma inteligência, por isso que eu trouxe muito essa palavra de inteligência, que é baseado em tudo que tá acontecendo, né, na jornada desse cliente na acreditas, qual que é o melhor contato, mas eu também posso fornecer, ah, não quero o melhor contato, quero o contato que a pessoa forneceu origem X, me entrega por origem, pro contato, melhor contato, pro contato mais atualizado, conforme for a melhor experiência do cliente.  
   
 

### 00:27:01

   
**Marcos Masuchi:** trabalho como se fesse uma roda com aplicações aqui a trabalho no meio conversando com cada um e validando e aí ele joga de volta e de volta para MDM e aqui que tem todo históico e aí o o MDM ele vai precisa dessa riqueza de saber qual é o cont, por exemplo, nome e CP. Essa pessoa não tem esse nome CP. Os casos que eu contei, né, pela Xuxa é um caso que a gente barrou lá numa quarentena. e tudo mais que é fácil de bar são dois nomes que tá vinculado a um CPF só, né? Então essas validações conforme ela vai enriquecendo o contato, ela vai fornecendo pro MD, pro RD e limpando e deixando só as pessoas corretas, né? A fonte única da verdade, né? Então a ela constrói a única da verdade vai construindo tudo isso. Pergunta para Milane e também envia. ela só envia, é nesse primeiro momento, mas tem uma possibilidade que a gente estava discutindo de trazer todo esse enriquecimento paraa força. Então, a precisa saber a partir da inteligência eh do qual é o melhor contato ou até um dado que a gente já excluiu, que é principalmente acho que os dados inválidos tem um grande ganho financeiro nosso, né, de não dar comunicação para essas pessoas, pros dados invalidados já pela MDR.  
   
 

### 00:28:27

   
**Marcos Masuchi:** Desculpa, porque se perguntaria para person esse livro aqui e o CR perguntou para ele já e ainda ele pegou da person. É, ainda ele pegou da persone pega da person e ele tem pega do CM. da agora que a gente tá na migração para isso, eh, a gente já tá trazendo toda a inteligência que tá nas consas, que é a ferramenta anterior, que é quais são os contatos válidos e válidos. Limpa e devolve pro ZN. Olha, esse contato não é válido, mas eu tenho um outro dele, então se eu não tiver eu já não mando de novo pr CRM para poder ir limpando, a gente já manda hoje para CRM. Pode falar.  
**Thiago Goncalves:** Eh, acho que só aproveitando aqui para falar mais questões relacionadas ao MDM e person aqui. Eh, ô, Dani, você pode falar também um pouco do  
**Marcos Masuchi:** Eu  
**Thiago Goncalves:** quanto o MDM depende das melhorias de person? Por exemplo, a gente tem lá X números de contatos na nossa quarentena, né? Eh, a personal melhorando, a tendência é que a gente reduza essa quantidade de contatos que tem na quarentena e tenha mais contatos na base da MDM. A gente pode falar um pouquinho sobre isso aí pro pessoal  
   
 

### 00:29:45

   
**Marcos Masuchi:** dei o exemplo da Xuxa, eu vou usar de novo. A gente tem muitos casos de nomes incorretos. É, as pessoas não entendem muito bem a nossa jornada e às vezes colocam o nome dela ou o CPET dela com o nome da mãe. Então, a gente tem eh duas pessoas com nomes que são aparentemente estão corretos, só que a gente não tem não sabe quem é o dono. Então, a gente o que faz hoje, né? Se eu não tenho nenhuma das duas pessoas verificadas, nenhuma das duas tem contratos, se nenhuma das duas tem nenhum tipo de validação que a gente possa usar, a gente barra ela hoje na quarentena porque eu não sei quem é o dono e a gente tem um risco ali de falar que que é consigo eleger, né? Isso me aconteceu com me aconteceu com um com um banqueiro de Morgan Stanley que p\*\*\* estimamente fazendo muita comunicação, muito marketing, muito email e a normal e não recebendo aí de novo um monte de coisas. Ah, me passa aí. Então a gente checou e a basicamente era o e-mail cadastrado, mas não correspondia com o CPF e sei lá quem tinha cadastrado esse negócio vai saber de onde vem esse cadastro. A gente tem muito caso aqui hoje de pessoas acreditas, né, que recebem e-mail marketing.  
   
 

### 00:31:02

   
**Marcos Masuchi:** Acho que já deve ter pego alguma coisa, porque eh na hora de fazer o cadastro em benefícios, colocar e-mail da pessoa, aí a gente vai mandar o e-mail, a gente acaba mandando para dentro, acredito, a gente já fez um bloque para esses casos, mas mesmo assim, muito caso de e-mail que se repete em vezes e-mail da RH. Então aqui a gente conforme a gente vai tendo o tem uma marcação que o benefícios hoje a gente já tem, a gente vai passar a consumir dentro do que é na jornada de benefícios, a pessoa valida o telefone e o e-mail. Isso acontece para todo mundo que entra em benefícios. A gente vai começar a mandar essa informação aqui. Esse é o e-mail verificado e e esse é um telefone verificado para dentro do e-mail. Compartilhar já com CRM. Bom, esse é o melhor e-mail da pessoal. gostei. Mas esse é o que a gente acabou de verificar, né? Então, eh, eu esperava ver nessa conversa a delimitação do que que está dentro e o que que está fora e me parece que não não com no mínimo aqui no texto não consegui ver e a consegu falar, né, que eu esqueci também eh o MP tem 20 milhões de cerca de 20 milhões de dados, 4 milhões não bloqueados.  
   
 

### 00:32:18

   
**Marcos Masuchi:** explicou que a gente não sabe qual é, se esse dado passa vir da persona, né? Você validou, ele sai dessa quarentena. Então tem esse ganho de mais. É, eu acho que em termos de time a gente tá delimitando um esco que vai se atentar mais às evoluções focadas em persos, mas a gente faz, mas o que que está dentro de Perso a gente colocou uma ideia não bem certo? É que a gente assim sendo muito sincero, como esse pad ainda não tá montado, isso foi justo tudo preliminar do Auré. Eu acho que a gente ainda não tem 100% de certeza. Por isso a gente deixa uma Mas eu não sei de novo se vale a pena explicar um pouco esse o negócio do MDM. Muitas vezes a gente fala também MDM de person que ajuda. Você está querendo inventário de datas que está que tipo de data person esse aqui ou não é? Esse é person, tá? Então e aqui só a ver se conseguimos nos entender, tá? E a o problema que estamos tendo atacar é é múltipo, não tem várias coisas, não? E a dá eh tem um regulatório LGPD, mas tem um outro de da dispersão de informações, alto custo de manutenção, não tem prasta aí nas nas coisas e tal eficiência, então menos e mais, tá?  
   
 

### 00:33:49

   
**Marcos Masuchi:** Porque a gente tenta atacar um problema muito grande, a gente não acaba nunca, então menos e mais. Então eu gostaria realmente que limitasse ao máximo. Se podemos ter três campos em vez de 30, eu preferi porque três tocamos a campana, conseguimos, vamos para a frente. Então aqui, por exemplo, o e-mail não está aparecendo aqui, é dado de contato. Hã? Dados de compacto ali, tá? Não, não, mas mas claro, por iso estou querendo saber a definição exacta para não se perder porque ten vários e então quería ver como vocês estaban pensando en tocar isso ten que esperar aquí a fazer un microcover e tal para entender que nos entendemos non porque tamén informações persoais podería ter sido información pessoais e a entas que e a desde muitas informações pessoais coisas que não mudan o que muda muito pouco vai n o nome sobrenome Nacionalidade, estado civil, género, data de nascimento. Até aí eu acho que estou super tranquilo. escolaridade um campo de eu não sei para que usa a gente isto não sei para que a gente usa, mas e a assumindo que fal imagino que está relacionado com renda ou está relacionado com benefícios a gente precisa do grau de escolaridade para determinar se a pessoa ela é alfabetizada ou não, porque se a pessoa não alfabetizado processo na extremamente específico de comad no caso de do carro que ver a placa do carro aqui e tal.  
   
 

### 00:35:27

   
**Marcos Masuchi:** Estou falando para para tentar ver e a para que penso cada uma das coisas que tenho aqui dentro. Os resto son dados cadastrais normais, pessoais, que me está parecendo razoável dentro do que vocês chamaman dados de contacto. São dados de contacto, mas são também dados que são meio que chaves de acesso praticamente e-mail às vezes é chave de acesso, né? Mas aí estamos falando de e-mails, estamos falando de telefone, e-mail celular, e-mailos e celulares, todos os quais o que vamos a querer é que se defina um e-mail primário, não? Que o cliente vai selecionar este e-mail primário e que vai ser o e-mail de acesso, por exemplo, etc. e um celular que vamos a ver um celular primário, não iso que a gente vai estar pedindo aí endereço, não? a gente precisa ter um endereço e a que pode ser un endereço ou varios endereços eh porque a pessoa pode ter variários endereços quer informar varios endereos e patrimonio, renda para mim isto é outro bicho e eu realmente gostaria isolar e deixar fóra de projeto no mínimo por enquanto porque eu eu acho que isto tem que ser tocado como uma módulo separado onde precisamos da do time de pr time de crédito da patrimonio, mesma escolha tal e a dados profissionais que é isto isto tá é parecido a à escolaridade ou que que é isso?  
   
 

### 00:36:44

   
**Marcos Masuchi:** Se não me engano, essa situação profissional que a gente costuma perguntar que ele tem autônomo, isto é um dado cadastral ou é um dado de solicitação de crédito? Pensando que ele é alterado em longo prazo diferente no CP, ele tende a ser mas operação, eu acho, né? Então paraaria porque não não sinto que isto se precisa como dado cadastral e a e a e legal e então aí beleza aí vocês van a a definir o número de campos e quantos menos e a vai vai ser mellor então o que que vocês van a facer desde o punto de vista de plantas louco o que vocês falan e para min fica un pouquiño confuso vocês falando se isto a ver si e primeiro crear uma fundação antes de envolver o simi d un pouco de medo clásico aquele Vou trabalhar aqui coisas sem ter em conta a esos 20 milhões de registros que já eh que já tenho, não para depois fazer um tombamento de todo antigo para todo novo. Exato. Eu acho que o Aurélio se quiser complementar aí, mas eu acho que a ideia é você pode implementando sistema a sistema, começar a alimentar e se alimentar de puring. Então, por exemplo, acquisition que eu conheço melhor, a gente poderia pegar a partir do momento de cada solicitação para ordinação, né?  
   
 

### 00:38:05

   
**Marcos Masuchi:** A gente poderia cada vez que surgiu uma nova solicitação de empréstimo ver hoje a acquisition guardar esse dado prinalmente. O cara fez ali uma substitação CBF está guardado em acquisition. A gente já poderia começar a fazer essa abstração. Eu mando pra persono as regras de validação de person etc. Tá então  
**Aurelio Saraiva:** É,  
**Marcos Masuchi:** direcionalmente.  
**Aurelio Saraiva:** não  
**Marcos Masuchi:** Fala  
**Aurelio Saraiva:** é,  
**Marcos Masuchi:** aí.  
**Aurelio Saraiva:** é, é, é isso mesmo, tá? é que o Pedro comentou, tá? Assim, a gente consegue fazer migração de produto a produto, tá? Eh, gradativamente, a gente não precisa fazer uma migração aí eh de tudo ao mesmo tempo, né? Eh, tanto é que benefício hoje já utiliza a peça V2, né? Então, assim, a gente consegue ir expandindo aí eh contexto a contexto entre acreditas, né? E a gente consegue eh aproveitar essa sincronização de dados, né?  
**Marcos Masuchi:** Mas Aurélio, então aí o que estaríamos fazendo desde ponto de vista de imigração seria iríamos a originação de Auto Equity. temos 10 milhões de solicitações historicamente retirar todos os campos que está lá na plataforma de autoequity e levaríamos para o  
   
 

### 00:39:19

   
**Aurelio Saraiva:** Sim, correto. É assim, eh, a ideia é é aquele que R comentou do começo, né? O ideal é que as BU, né, eh, ou os produtos não tivesse nenhum dado PII, né, dados pessoais das pessoas e tudo tivesse centralizado em Pil, tá?  
**Marcos Masuchi:** Tá. Então, deixa-me aprofundar aí. Eu tenho autoe equity, sim, que hoje tem lá um lead e esse lead tem um ID posso que foi criado lá na autoe equity e um CPF, um nome, um sobrenome, nacionalidade e a eu retiraria isso de lá e alocaria aquele ID bosso, alocaria um ID de person, não? iria buscar o ID de person. Então todo o histórico estaria eh estaria lá. Mas dentro de Auto imagino que vários lugares usou dados como CPF para você consultar de buró que trouxe aí um monte de coisas. faremos a migração de todos histórico. Entendo que cada  
**Aurelio Saraiva:** do  
**Marcos Masuchi:** vez  
**Aurelio Saraiva:** histórico,  
**Marcos Masuchi:** você vai  
**Aurelio Saraiva:** não tá? Eu acho que assim, do histórico passado, eu acho que não, Sérgio. Eu acho que é muito eh é um esforço muito grande, tá?  
   
 

### 00:40:33

   
**Aurelio Saraiva:** Eu acho que a partir da migração aí a gente deve levar a partir de um certo ponto vai para pers B2, né? E o que é histórico passado ficaria ficaria na estrutura do MDM ali, que ele já tem backup, já tem histórico de todas essas informações, tá? Eh,  
**Pedro Correia:** Porque o histórico a gente não tem confiança.  
**Aurelio Saraiva:** é, é que é que o histórico histórico é tem muito dado  
**Marcos Masuchi:** Mas eu  
**Aurelio Saraiva:** inválido.  
**Marcos Masuchi:** vou voltar de novo aos nosos objetivos que era LGPD e reducir complexidades. Se não fas migração de 20 millóns de registros que ten histórico, non pasa nada porque vou ter 20 milles de registros que están no legado e no primeiro m vou ter 50.000 registros que van a estar no novo. 50.000 sobre 20 millones no me absolutamente de nada si alguien que fala que tal chances obviamente que van a estar dentro 20 millones de registros dentro.  
**Aurelio Saraiva:** Não, mas ô ô Sérgio, ô Sérgio, assim, a gente não precisa fazer essa migração, né? A gente deve deletar esses dados aí históricos, provavelmente, tá, na BU, mas esses dados eles estão centralizados no MDM lá ou na base de data leak com a chave do person ali, né?  
   
 

### 00:41:36

   
**Aurelio Saraiva:** Então, se eu precisar acionar alguma coisa relacionada LGPD, tá? Eu tenho um único ponto para remover esses dados aí, que é lá na estrutura de de Lake, tá? Eu não tenho mais 20 sistemas que eu tenho que sair caçando dados para remover.  
**Marcos Masuchi:** está com dupla. Eh, mas eu acho que é uma resposta não foi a resposta da pergunta, né? históricas  
**Aurelio Saraiva:** M.  
**Marcos Masuchi:** para MDM. É, o MDM já tem hoje todos os dados históricos, inclusive de ferramentas que a gente já desabilitou como que e a gente já tem todos esses dados. Acho que o ponto que o Aurel trouxe aqui é que em vez de migrar tudo nesse primeiro momento, a gente usar o IT, o ID, porque por mais que essa pessoa ela tenha o histórico separado, eu consigo chavear ela utilizando CBF e falar: "Ó, esse é todo o histórico dela, então eu consigo traquear ela, só que eu vou parar". É como se a ideia, acho que a estratégia aqui é fechar a torneira da duplicação da É se não me aportar não, dentro de 20 anos vou conseguir ter benefício disso se não migra os 20 milhões de registros de novo volto a e eu sei que ah não, mas é que isto é como vai perpetuar para sempre a nossa dor.  
   
 

### 00:42:53

   
**Marcos Masuchi:** é que temos 20 miles de registros que não se a gente tem que esperar 10 anos a que grande parte do nos registros estejan bem, ben sinceramente non aporta valoriz  
**Aurelio Saraiva:** É, ô, ô, Sérgio, eu acho que tem um ponto aí, tá? É que assim, eh, migrar as solicitações de empréstimo, tá? Eh, não tem um ganho tão grande assim pra gente, para person, tá? Mas assim, eh, o que tá contemplado no projeto é emigrar todos os contratos, tá? Todos os dados de cliente, tá? Cliente ativo ou inativo, tá? Que já quitar empréstimo.  
**Marcos Masuchi:** Так.  
**Aurelio Saraiva:** Isso a gente vai migrar para personal, tá? Isso é o que tem, a gente vai migrar na estrutura de collect, na estrutura de bifinops ali, né? Então, assim, os dados que a gente tem confiança de contratos, a gente vai migrar para person, tá? Isso vai ser centralizado. O que eu tô falando é a gente não vai levar para para V2, né, o que é solicitações de empréstimo que a gente eh de dois anos atrás, por exemplo, que nunca concretizou.  
**Marcos Masuchi:** morreu do todo o que preciso para o retorno, que era um dos benefícios que estávamos vendo aqui. E vamos vamos parar porque não não tem tempo, tá? Para mim isto continua ficando uma eh realmente estou atacando com este projeto problema que eu estava definindo ou simplesmente eu defini um problema e depois venho com uma solução e esqueço de rever se aquele problema se solucionou completamente com aquela solução. E me parece que a resposta é não se soluciona esse problema.  
   
 

### A transcrição foi encerrada após 00:44:49

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
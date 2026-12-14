# ð Observações  

 23 de mar. de 2026

## Alinhamento CJ Tools

Convidados [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Tulio Coelho Lemos Freitas](mailto:tulio.freitas@creditas.com) [Andre Da Silva Cardoso](mailto:andre.cardoso@creditas.com)

Anexos [Alinhamento CJ Tools](https://www.google.com/calendar/event?eid=MjBjNzFycGRwNmxkMWN0YjIzZDliaTIxMGUgZ2FicmllbGEubWFycXVlczFAY3JlZGl0YXMuY29t) 

Registros da reunião [Transcrição](?tab=t.1j31nvmtjhly) 

  

### Resumo

O foco atual da equipe está na entrega do visualizador de LAP com uma arquitetura modular agnóstica para facilitar a delegação de componentes às Business Units e eliminar ferramentas satélites, mas o tomamento da operação do MDO e o projeto CRGIA enfrentam obstáculos técnicos e de custo.  
  
**Arquitetura Visualizador LAP Definida**  
Foi decidido que o visualizador de LAP deve residir no monorepo de backoffice com uma arquitetura agnóstica de produto. A estrutura deve ser modular para carregar componentes React de diferentes contextos, garantindo uma tela única para seguros e auto.  
  
**Delegação e Foco CJ Tools**  
O time CJ Tools irá construir a visualização básica e a arquitetura, delegando a evolução (V2 e V3) e a manutenção de componentes específicos aos times das BUs. O objetivo estratégico do CJ Tools é mapear e eliminar ferramentas satélites fragmentadas como Pipefy e Zorrodesk.  
  
**Obstáculos de Migração e CRGIA**  
A migração do MDO só será concluída após o tomamento da operação, que enfrenta problemas de URLs antigas e a necessidade de envolvimento do time Foundation para redirects. O projeto CRGIA (assistente conversacional) está sendo reavaliado devido a custos e complexidade inesperados.

### Detalhes

  - **Foco no Visualizador de LAP (Loan Application)**: O visualizador de LAP é o foco atual, com a expectativa de entrega no final do Q1 ou início do Q2. O time planeja trabalhar nisso no dia seguinte para alinhar o visual com Érica e resolver quaisquer dificuldades técnicas ([00:00:00](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.utacld8wkaeg)). A preocupação é onde alocar o visualizador de LAP, já que ele está atualmente mais conectado à arquitetura nova de \*auto equity\* ([00:01:22](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.pkmd5tm9pxky)).
  - **Localização da Plataforma do Visualizador**: Foi determinado que o visualizador de LAP deve residir dentro do \*monorepo\* de \*backoffice\* e funcionar de forma agnóstica à estrutura ([00:01:22](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.pkmd5tm9pxky)). Eduardo Maçan levantou a dúvida se haveria áreas separadas para \*autos\* e \*seguros\* ou uma área única que se especializaria depois. Aurelio Saraiva confirmou que a área será uma área de \*loan application\* (aplicação de empréstimo) ([00:02:29](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.7gjc9fjgl8fe)).
  - **Modularidade e Complexidade da Visualização**: A visualização da LAP é considerada simples, pois se trata de plotar dados na tela e organizar o \*layout\*, algo que não deve demandar muito tempo ([00:02:29](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.7gjc9fjgl8fe)). No entanto, Aurelio Saraiva enfatizou a necessidade de criar uma estrutura modular que possa se adaptar a diferentes cenários e produtos, como \*seguros\*, carregando componentes React diferentes. Isso garante que a tela seja única para qualquer produto ([00:03:21](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.2uixova0epaf)).
  - **Estrutura de Componentes e Contextos**: Os componentes da LAP precisam ser organizados em módulos separados dentro do \*backoffice\* ([00:04:23](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.makt9pxqj4th)). O módulo de \*loan application\* irá agregar e renderizar componentes de diversos locais, sendo que a responsabilidade pela evolução de cada subcomponente deve ser delegada ao contexto da \*Business Unit\* (BU) e seus respectivos times. Cada time (por exemplo, \*person\*, \*assets\*, \*seguros\*) deve evoluir seu próprio modelo, mas a arquitetura deve suportar essa agregação ([00:05:23](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.dwr1f0vsq6xy)).
  - **Responsabilidade Inicial e Delegação**: O time CJ Tools deve criar toda a visualização básica da LAP, que será apenas \*read only\* neste momento. Depois de criar a estrutura básica de visualização da \*person\* e \*assets\*, a responsabilidade pela evolução e manutenção, como a adição de recursos de edição de dados, deve ser delegada aos times de contexto, como \*Trust\*, \*Person\*, e \*Assets\* ([00:06:29](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.4cgfvhcyu344)). A delegação é crucial para evitar problemas de priorização no futuro ([00:07:31](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.uvc0atpab9si)).
  - **Alinhamento com o Time de Seguros**: O time de seguros procurou o grupo sobre o visualizador de LAP, gerando dúvidas sobre a responsabilidade pela criação das LAP para seguros ([00:07:31](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.uvc0atpab9si)). Aurelio Saraiva defende que o time de seguros deve usar exatamente a mesma arquitetura e componentes criados para \*auto\*, sendo que as diferenças se limitariam a abas adicionais específicas, como informações sobre apólice. A criação desses componentes específicos de seguros deve ser delegada ao time de seguros ([00:08:37](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.9bxh0t9wu8ej)).
  - **Foco da Entrega do CJ Tools**: O time CJ Tools se concentrará na construção da arquitetura básica do visualizador, usando a nova arquitetura de \*auto equity\* como referência. Após entregar essa visualização básica, cada contexto de negócio (BU) assumirá a evolução dos seus respectivos componentes, pois não faz sentido o CJ Tools construir as funcionalidades de seguros ([00:09:36](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.30cgt4r55bib)). A questão da experiência quebrada de navegação para o usuário de seguros não deve ser um problema, pois a navegação deve ser transparente, sendo a LAP uma página agnóstica acessível via \*link\* ([00:11:21](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.anrf9au931vz)).
  - **Comunicação entre Times de Design e Produto**: Eduardo Maçan expressou preocupação com o alinhamento entre Produto e Design, mencionando que o design de seguros deve estar alinhado com o design base que está sendo construído ([00:13:51](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.gtkkyaxc4rfq)). Aurelio Saraiva sugere que os times de design conversem, pois se a Érica tem uma visão para o portal de operações, ela deve checar com o design de seguros para garantir que a proposta seja convergente, evitando visões distorcidas ([00:15:01](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.mf36zn5o5654)).
  - **Acesso e Visualização no Portal de Operações**: Gabriela Marques questionou como seria o acesso e visualização das diferentes informações de produtos (\*seguros\*, \*auto\*, \*home\*) para um mesmo cliente no Portal de Operações ([00:18:22](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.eamnzebcnat4)). Aurelio Saraiva explicou que, ao digitar o CPF de um cliente, o sistema já lista todos os produtos e simulações que eles possuem ([00:21:37](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.tsshvbbjig5x)). O visualizador de LAP será uma tela única com informações básicas da aplicação no topo e abas para conteúdos específicos da operação, com alguns dados sendo genéricos para todos os produtos ([00:24:03](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.4qxzg4b09fk6)).
  - **Modelo de Composição de Telas e Capacidade do Time**: A visualização final é uma composição de telas, onde o time CJ Tools orquestra a estrutura, e os times das BUs (ex: \*user and assets\*, \*seguros\*) são responsáveis pelo conteúdo específico de cada aba ([00:26:07](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.9ko78ercikw5)). Andre Da Silva Cardoso sugeriu que o CJ Tools pode apoiar ou trabalhar junto com outros times caso eles enfrentem problemas de capacidade ou \*roadblocks\*. O principal objetivo do envolvimento do CJ Tools é estruturar e sair do zero, delegando o trabalho depois ([00:27:20](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.3imvjmi0hwvx)).
  - **Status da Migração MDO e Tomamento de Operação**: O time está finalizando a integração com os MDOs, sendo que o \*home equity\* está tecnicamente finalizado, mas não foi para Produção a pedido do time de \*home equity\*. Aurelio Saraiva enfatizou que a entrega só estará concluída quando a operação for migrada (\*tombada\*) e o acesso antigo for desligado, para evitar que o time continue usando o recurso antigo ([00:28:33](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.r3giwilbj4hz)). O grupo concordou que o tomamento da operação é o marco de entrega ([00:29:36](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.obbztminxws7)).
  - **Obstáculos Técnicos da Migração**: A migração de acesso pode encontrar problemas não mapeados e \*links\* antigos que a operação utiliza em documentos externos, o que pode causar bloqueios. A estrutura de \*URL\* do MDO antigo está em uma máquina \*proxy\* antiga e de difícil acesso, o que impede a criação de \*redirects\* simples ([00:31:17](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.jf9pcuus04w)). A equipe deve envolver o time de \*Foundation\* para discutir soluções para os \*redirects\* ([00:33:08](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.81g3c4chvm3f)).
  - **Progresso e Complexidade do CRGIA**: A tela inicial está 80% completa, faltando apenas pequenos ajustes de \*frontend\* ([00:33:40](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.sj5tcy8acyzf)). O projeto CRGIA (assistente conversacional) está enfrentando dificuldades inesperadas devido à burocracia para criar uma instância própria. O custo e a complexidade do CRGIA podem não superar o benefício, o que levou a uma reavaliação do projeto para evitar a "falácia do custo irrecuperável" (\*sunken cost fallacy\*) ([00:34:26](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.6l5m0khx2onj)).
  - **Escopo e Nomenclatura da V1 do Visualizador de LAP**: A primeira versão (V1) do visualizador de LAP deve incluir a busca por CPF, resumo superior, dados básicos da proposta, detalhes da proposta e os \*steps\* da LAP ([00:36:32](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.1y5do5rmuldw)). Houve uma discussão sobre a nomenclatura de "histórico", que é um termo ambíguo; Aurelio Saraiva sugeriu usar termos como "Timeline" ou "Steps" para os eventos da LAP, evitando confusão com histórico de edição ([00:37:30](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.op73cfqfwddl)) ([00:38:43](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.av6xm1sbjuvn)).
  - **Próximos Passos e Evolução do Visualizador de LAP**: Após a entrega da V1, a evolução para uma V2 (mais campos) e V3 (edição) não será responsabilidade primária do CJ Tools, mas sim dos times das BUs, que evoluirão a visualização conforme a necessidade ([00:39:13](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.58ury2moc2yf)) ([00:46:02](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.spul91avpygq)). O CJ Tools pode priorizar pontualmente o desenvolvimento de componentes específicos, como a parte de vistoria de veículo, se algum time estiver sobrecarregado ([00:46:57](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.c0zohtbrcu1b)). A parte de permissionamento e perfis é um aspecto importante a ser considerado no futuro ([00:47:51](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.3ga2l08n3sux)).
  - **Definição de Objetivo Estratégico do CJ Tools**: Aurelio Saraiva reiterou que o objetivo principal do CJ Tools é garantir que não haja ferramentas de \*backoffice\* fragmentadas, centralizando o acesso ao Portal de Operações ([00:49:08](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.9qu0ws2mfiwu)). O foco do time deve ser em mapear e eliminar ferramentas satélites e externas como \*Pipefy\*, \*Zorrodesk\* e \*Zorro CRM\* ([00:50:17](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.r5wm1532ujry)).
  - **\*\*Próximo Roteiro e Necessidade de Alinhamento com \*Stakeholders\*\*\***: Gabriela Marques propôs seguir com a entrega da V1 e agendar um alinhamento de expectativas com PMs (Nati e Tati) e Design, deixando claro que o CJ Tools não será responsável pelas personalizações ([00:51:22](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.kk0hm3t3ozzp)). O próximo passo deve envolver um estudo aprofundado do \*backoffice\* e das ferramentas de operação para planejar a redução da complexidade e centralização no Portal, com uma visão que atenda tanto às necessidades humanas de curto prazo quanto a uma futura visão mais agêntica ([00:54:12](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.5r77u3bgvein)). Tulio Coelho Lemos Freitas concordou, mas ressaltou a necessidade de comunicar e obter o engajamento dos \*stakeholders\* (como Renato e Forcano), cujas expectativas atuais parecem estar focadas em ferramentas de \*workflow\* ([00:55:33](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.f0rgekwx8ucz)).
  - **Persistência da Necessidade de Backoffice**: Aurelio Saraiva afirmou que é impossível eliminar as ferramentas de backoffice nos próximos dois anos devido à necessidade de operadores humanos que atendam ao telefone e visualizem informações do cliente ([00:58:59](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.54nxbw6uufip)). Eles argumentam que a operação demorará para ser totalmente automatizada por IA, e que, mesmo com a automação de parte das análises de documentos de clientes (como a verificação manual de \*verzone\*), ainda será necessário ter pessoas nas operações. O consenso atual é que a empresa não pode se desfazer completamente do backoffice dada a estrutura atual ([00:59:59](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.ox317wz9n1x6)).
  - **Função do Time de CT e Backoffice na Visão de Aurelio Saraiva**: Aurelio Saraiva explicou que, na visão deles, as ferramentas de backoffice, mesmo que envolvam IA, continuam sendo responsabilidade dos \*squads\* originais, e não do time de CT. Eles argumentam que a conexão aos componentes da plataforma é simplesmente um plug-in do MCP em um serviço, e que o máximo que o time de CT desenvolverá é o "chat" com perguntas ([01:01:06](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.1qmlp1701r3p)). Aurelio Saraiva não vê um \*roadmap\* de IA para o time de CT, sugerindo que a responsabilidade deve ser delegada aos outros times ([01:01:58](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.52qjd9nxns7)).
  - **Riscos e Pré-requisitos para Integração de IA/MCPs**: Andre Da Silva Cardoso trouxe a visão de que a priorização dos MCPs para o Q2 depende da melhoria e documentação das APIs existentes, pois as APIs atuais estão muito "cruas" ([01:01:58](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.52qjd9nxns7)). Aurelio Saraiva reforçou que a criação dos MCPs é responsabilidade dos times dos componentes, e não do time de CT, porque criar e plugar um MCP sem uma análise de segurança pode levar a um vazamento de dados gigantesco. Andre Da Silva Cardoso e Tulio Coelho Lemos Freitas concordaram que sem um bom permissionamento, uma pessoa poderia usar o chat para obter informações e causar problemas sérios ([01:02:56](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.jkaz7kn4vqan)).
  - **Próximos Passos e Encerramento da Reunião**: Tulio Coelho Lemos Freitas solicitou que o ponto sobre a fragmentação de ferramentas e a saída do lado oposto (aparentemente o lado do cliente) seja trazido para discussão novamente na quarta-feira. A reunião foi finalizada rapidamente porque os participantes estavam atrasados para outros compromissos ([01:02:56](https://docs.google.com/document/d/1d-21ti1DaAHtBPXYN1RSLoAGmx2PnQnepgubRH2ii9Y/edit?ouid=108913238464406425154#heading=h.jkaz7kn4vqan)).

### Próximas etapas sugeridas

  - Andre Da Silva Cardoso vai perguntar para a Nai se a operação inteira foi migrada para o service e se o acesso antigo foi desligado, e em seguida, Tulio Coelho Lemos Freitas e Andre Da Silva Cardoso vão fazer um double check sobre a conclusão da migração dos MDOS.
  - Tulio Coelho Lemos Freitas vai colocar uma caixa de atenção no roadmap para garantir o tombamento de operação caso não tenha sido feito.
  - Andre Da Silva Cardoso vai puxar a informação de tombamento da operação com o pessoal de operação e formalização, caso eles não terminem.
  - Andre Da Silva Cardoso vai estressar o máximo com o pessoal sobre a CRGIA para decidir se segue ou cancela o projeto.
  - Aurelio Saraiva irá puxar a conversa sobre backoffice com Ricardo.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=iDBHneQAUctXO4lhAu5tDxIYOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 23 de mar. de 2026

## Alinhamento CJ Tools - Transcrição

### 00:00:00

   
**Andre Da Silva Cardoso:** Eu acho que a dúvida ficaria mais aonde a gente vai colocar o visualizador de lápis e qual a estratégia de crescimento desse visualizador, né, que a gente tinha dito. A gente vai entrar primeiro visualizador de LEPS, a a informação da LEP, né, aquela aquele resumo em cima, os dados da LEP embaixo. Eh, eu até confirmei com a Érica e com o pessoal eh a busca na no end point de LAEP traz aqueles dados todos que ela colocou na tela. Então não tem que fazer nada, é só, é basicamente, aí eu até brinquei com o pessoal, cara, desculpa se eu tiver passando por cima de vocês, mas isso é get no end point e e popular o negócio aí eles falaram: "Não, não é isso mesmo". Falei: "Ótimo." E aí a gente trazer os dados complementares, como dados de usuário e outros dados que viriam conectados na LAP em evoluções, né? Então, a gente já deve trabalhar isso amanhã pra gente ver e eles baterem o visual com a Érica e a parte técnica, dificuldades técnicas que vão ter ou não. Então esse é o nosso foco nesse momento. Mas novamente isso final de Q1, levemente início de Q2.  
   
 

### 00:01:22

   
**Andre Da Silva Cardoso:** Eu espero, eu não acho que vai vazar, mas eh esse é o ponto que a gente tem nesse momento. Q2 a gente tem a a princípio, né, Túlio, você obviamente me para para confirmar qualquer coisa. Início de Q2, provavelmente início, porque eu acho que não é tão complexo assim, a gente complementa esse visualizador de lápis. Qual é o problema nesse momento? Pelo que eu entendi, a gente conversou na sexta-feira também. O visualizador de lápis tá muito conectado nesse momento na em auto equity, porque auto equity é o único que está com arquitetura nova, né? Então fica pra gente uma pergunta, aonde vai ficar esse visualizador de labs, né?  
**Aurelio Saraiva:** Tá? Eh, dentro do nosso monorp, do mono de de backofice, isso assim tudo vai ficar ali dentro, sabe? O ponto vai ficar de forma agnóstica ali a a estrutura. Então, tá dentro da tá dentro da mesma plataforma. Então, isso eh sei lá, para mim não não tem não tem dúvida nesse ponto, tá?  
**Eduardo Maçan:** Eu eu acho que a dúvida é muito mais,  
**Andre Da Silva Cardoso:** Tá bom.  
**Aurelio Saraiva:** Eh,  
**Eduardo Maçan:** Aurélio, tipo,  
   
 

### 00:02:29

   
**Aurelio Saraiva:** o  
**Eduardo Maçan:** se a gente vai ter uma área de altos e uma área de seguros ou se a gente vai ter uma área long depois ela tealiza.  
**Aurelio Saraiva:** eh não, uma área low application, tá?  
**Eduardo Maçan:** Então, pois é,  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** é o meu ponto também.  
**Aurelio Saraiva:** é uma área uma área low application, né? O que a gente tem, tá?  
**Eduardo Maçan:** Tak.  
**Aurelio Saraiva:** É que aí que tá ah, assim, eh, montar a parte de visualização da LAP, tá? Ela é extremamente simples, cara. Assim, eu tenho os dados ali assim, eu tenho que plotar os dados na tela, organizar layout, tá? Como como eu tinha comentado até algumas vezes, gente, eh eu deveria ser capaz de fazer isso aí com uma IA e pouco tempo, tá?  
**Andre Da Silva Cardoso:** Sim,  
**Aurelio Saraiva:** Então a gente não deveria ficar aí sem para fazer isso aí,  
**Andre Da Silva Cardoso:** por isso que a gente falou. Beleza,  
**Aurelio Saraiva:** tá?  
**Andre Da Silva Cardoso:** com certeza não.  
**Aurelio Saraiva:** Porém, porém assim, porém no entanto, tá? Ã, eh, a gente precisa tomar um pouco de cuidado também com esse ponto aí, tá?  
   
 

### 00:03:21

   
**Aurelio Saraiva:** Por quê? Porque eu tenho que criar uma estrutura, eh, que seja modular, né? Eu, por exemplo, eu posso simplesmente copiar tudo que tá ali, jogar lá na tela e depois eu me ferrar depois, né, pra gente começar a crescer esse negócio,  
**Andre Da Silva Cardoso:** Угуm.  
**Aurelio Saraiva:** tá? Então, preciso ser modular. Por que que preciso ser modular? Por causa que essa essa tela de de da long, né, ela precisa se adaptar a cenários eh eh diferentes, né? Eu preciso carregar componentes reacts, né, eh, diferente de acordo com o tipo de produto que eu tô visualizando. Por isso que ele tem que eh para ser único para qualquer produto, inclusive para seguros, né? Porque assim, dados de pessoa vai coletar dados de peça, não muda, é o mesmo componente. Só que a hora que eu tiver que criar uma aba, né, uma aba ali assim com informações sobre a pólice de seguro, sobre transmissão, né, que são específicos de seguro, eu preciso carregar isso aí de forma eh automática, né? Eu posso ter uma estrutura lá de eh de condicional,  
**Andre Da Silva Cardoso:** Sì.  
   
 

### 00:04:23

   
**Aurelio Saraiva:** beleza? Ó, se for seguros, eu vou carregar esses componentes. Se for alto, vou carregar esse, né? Não vejo problema, sabe? A gente pode não precisa ser automaticamente detectar e carregar todo o dinâmico,  
**Andre Da Silva Cardoso:** através de contexto,  
**Aurelio Saraiva:** né? Eh, então assim, dá pra gente simplificar bastante,  
**Andre Da Silva Cardoso:** etc.  
**Aurelio Saraiva:** tá? Eh, o a gente só precisa organizar a estrutura para que seja componente react, né, em contextos separados, né, onde vai ficar esse componente, né? Aí sim gera uma eh gera alguma algumas dúvidas aí, tá? Por quê? OK? Eles vão precisar ser organizados em módulos separados dentro do backoffice, tá? O que que eu quero dizer com isso? Eu vou ter o módulo da longation que vai permitir visualizar tudo, tá? Só que o componente, o componente que carrega os dados da pessoa não fica dentro do da estrutura de longe, fica dentro do componente de de persa, sabe? Então eu tenho que levar para lá. O que é dado de veículo, eu tenho que levar paraa parte de veículo.  
   
 

### 00:05:23

   
**Aurelio Saraiva:** O que é coisa de seguro, eu vou levar pro contexto de seguro. O a application, né, ali o componente l visualização, né, ele vai chamar vários componentes de vários locais e vai renderizar, tá? E até por isso aqui eh por isso que eh quem vai deveria ficar por cada subcomponente desse aí é o contexto da BU, é o contexto da BU do do time, né? Então, persono responsável por seu, ácido pro seu, seguro pelo seu, cada um evolui por conta própria o seu modelo,  
**Andre Da Silva Cardoso:** Eu esse isso que você acabou de  
**Aurelio Saraiva:** né? Só que a arquitetura, isso, só que a arquitetura,  
**Andre Da Silva Cardoso:** falar,  
**Aurelio Saraiva:** né, em si precisa estar preparada e para suportar essa agregação de  
**Andre Da Silva Cardoso:** tá? Quando você disse cada um vai ficar responsável pelo seu,  
**Aurelio Saraiva:** tudo.  
**Andre Da Silva Cardoso:** isso quer dizer que a gente vai criar a base e aí as pessoas vão adicionar os seus conteúdos com o seu essas análises, esses pontos, esses módulos ou CJUS vai criar  
**Aurelio Saraiva:** Então, a parte de visualização é assim,  
**Andre Da Silva Cardoso:** isso  
**Aurelio Saraiva:** eh, a ideia é que ela é C to Tools criasse toda a visualização da LAP, tá?  
   
 

### 00:06:29

   
**Aurelio Saraiva:** Eh,  
**Andre Da Silva Cardoso:** e as alterações  
**Aurelio Saraiva:** nesse momento, então vai criar read only, então ela vai fazer, ela vai fazer a visualização de de person, visualização de assets, né, e assim por diante, tá? Com base noada que tá ali,  
**Andre Da Silva Cardoso:** Tá,  
**Aurelio Saraiva:** só que ela vai criar esse componente no contexto de de cada de cada time, tá? Beleza?  
**Andre Da Silva Cardoso:** tá.  
**Aurelio Saraiva:** CJ criou a estrutura básica ali de funcional tudo bonitinho. Não é mais responsabilidade, a gente tem que delegar isso pro pro contexto dos times. Deveria deveria estar lá com o time de Trust,  
**Andre Da Silva Cardoso:** Tá.  
**Aurelio Saraiva:** time de Person, time de ES e assim por diante. Eles evolu Ah, agora tem que criar uma recurso para editar essa data de persegar pros squads, tá?  
**Andre Da Silva Cardoso:** Concord. É, isso era a visão que a gente já tinha,  
**Aurelio Saraiva:** Eh,  
**Andre Da Silva Cardoso:** né,  
**Aurelio Saraiva:** é, não dá,  
**Andre Da Silva Cardoso:** T?  
**Aurelio Saraiva:** não dá para CG ficar fazendo essas manutenção de todos os times aí dentro do processo, tá? É assim, eh, vocês começam, ajuda a estruturar, sair do zero.  
   
 

### 00:07:31

   
**Aurelio Saraiva:** Uma vez que saiu do zero, estruturou, cara, delega e não é mais responsabilidade de vocês. Vocês entram para de apoio, né, para gerar dúvida, né, paronização e outras questões e eh que vierem a surgir aí, tá?  
**Andre Da Silva Cardoso:** Até porque a gente teria problema de priorização,  
**Tulio Coelho Lemos Freitas:** M.  
**Eduardo Maçan:** No.  
**Andre Da Silva Cardoso:** tipo, quem vai ser o próximo. Ah, não, vai, faz o meu user porque eu não sei.  
**Aurelio Saraiva:** Угуm.  
**Andre Da Silva Cardoso:** Não, não, pera aí, mas tem o galera de de seguro, precisa antes e tal. Não. Então realmente a gente evita esse tipo de dor de cabeça.  
**Tulio Coelho Lemos Freitas:** É,  
**Andre Da Silva Cardoso:** Га?  
**Tulio Coelho Lemos Freitas:** aí tava estaria meu ponto porque o time de seguros veio nos procurar na sexta-feira, eh, falando exatamente desse visualizador de lápis. E aí, eh,  
**Eduardo Maçan:** Ja.  
**Tulio Coelho Lemos Freitas:** a gente falou que a gente tava construindo algo que fosse agnóstico e tal, eh, mas que nosso primeiro use case ia ser auto auto fim, ó, autoequity. E aí ficou uma dúvida se a responsabilidade da criação das lápis para seguros seria eh algo como se fosse consumindo que a gente tá construindo nessa V1 ou se eles por ser seguros e talvez ser uma um pouco diferente a arquitetura que eles estão construindo, se eles fariam fossem donos de todo o processo da visualização de lápis no processo interno de desenvolvimento deles.  
   
 

### 00:08:37

   
**Tulio Coelho Lemos Freitas:** Você tem alguma novidade disso ou sabe o que tá  
**Aurelio Saraiva:** Eh,  
**Tulio Coelho Lemos Freitas:** rolando?  
**Aurelio Saraiva:** eh, eu entendo, eu entendo que eles deveriam usar exatamente a mesma coisa que tá sendo feito de auto, tá, cara? É assim, eles vão usar exatamente a mesma coisa, tá? Porque assim, vai, talvez mude lá em cima o cabeçalho, né? que eu tenho que colocar as coisas específicas de seguro. Dados de pessoa é a mesma coisa, dados de veículo, a mesma coisa, né? Eh, o que talvez eles vão ter adicional ali é talvez umas duas abas diferentes, que é informação sobre a policy, informação sobre transmissão. A transmissão é o processo de assinatura de uma pollice, tá? De de formalização dela com a seguradora. Então, criar essas abas, por exemplo, ah, vou criar uma aba de apólice e de eh e de transmissão. Cara, quem vai criar esse componente? A gente delega isso pro time de seguro, já tá?  
**Andre Da Silva Cardoso:** Tá,  
**Aurelio Saraiva:** Eh, já delega-se pro time seguro.  
**Andre Da Silva Cardoso:** a gente teve uma reunião forte na semana  
   
 

### 00:09:36

   
**Aurelio Saraiva:** Não precisa, não precisa nem nem se ser o CJ,  
**Andre Da Silva Cardoso:** passada.  
**Aurelio Saraiva:** tá? Porque assim, o sujeito vai construir agora nesse momento, é arquitetura básica desse negócio. Só que não dá para construir arquitetura básica sem nada para visualizar.  
**Andre Da Silva Cardoso:** Угуm.  
**Aurelio Saraiva:** Então é beleza, vamos construir arquitetura básica usando auto eh a nova arquitetura de autoecity como referência. Então queria visualização básica das coisas ali e autoec, beleza? Entregou ali, né? E aí é como comentei, né? Cada contexto vai pro seu pro seuer depois ali, né?  
**Tulio Coelho Lemos Freitas:** Tá,  
**Aurelio Saraiva:** Só que assim, não faz sentido vocês criarem as coisas de seguro também,  
**Tulio Coelho Lemos Freitas:** mas é isso não.  
**Aurelio Saraiva:** tá?  
**Tulio Coelho Lemos Freitas:** Beleza, uma só porque é relacionado à pergunta que eu fiz, tá? Eh, então beleza, alinhados aí, André? Aquele ponto que a gente tinha falado é um pouco diferente do que a gente tinha falado hoje de manhã. Eh,  
**Andre Da Silva Cardoso:** M.  
   
 

### 00:10:23

   
**Tulio Coelho Lemos Freitas:** a gente já vai fazer seguros não deveria fazer algo totalmente diferente. E aí, minha pergunta é o que eles levantaram lá é que pro além dessa parte de lápis, seguros vai construir um tanto de outras coisas novas ali dentro. Eh, provavelmente eles vão ter uma caixinha ali dentro do portal de operações de seguros que vai ter um tanto de coisa ali dentro aí.  
**Aurelio Saraiva:** Угуm.  
**Tulio Coelho Lemos Freitas:** Eh, a Natalie, né, que é a PM lá, levantou o seguinte: "Pô, mas pensa na visualização, eh, pensa no usuário de seguros que vai tá usando ali. Ele vai, quando ele entrar no portão de operações, ele vai ter a caixinha ali de seguros,  
**Andre Da Silva Cardoso:** Ah.  
**Tulio Coelho Lemos Freitas:** que ele vai entrar e fazer tudo que ele tem que fazer de seguros. Porém, a LAP ele vai ter que ir numa outra caixinha ali que é de Lap, que é que a gente tá construindo. Ele vai ficar uma experiência meio quebrada. Esse deveria ser um problema que o time de seguros vai resolver ou alguma coisa que nós aqui deveríamos tomar alguma ação? Entendeu?  
**Aurelio Saraiva:** Cara, eh, isso não deveria ser um problema, tá, em nenhuma situação aí, tá?  
   
 

### 00:11:21

   
**Aurelio Saraiva:** Por quê? Porque tudo tá dentro do portal de operação, sabe? Eh, eles têm que construir, eles têm que construir o layout que do que eles estão fazendo novo lá, se essa caixinha de seguros, tá?  
**Tulio Coelho Lemos Freitas:** M.  
**Aurelio Saraiva:** Ela vai abrir alguma coisa que é, cara, é o portal da operação mesmo, cabeçalho e tudo, tá? Eh, e tem a a LAP ali,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** tá tudo bem também separado ali, tá? Ponto é eh quando eles tiverem uma opção lá que é visualizado dados da póli seguro, né, ou da solicitação de cotação, né, ele vai abrir a a application e deveria ser transparente, não deveria mudar nada pro cliente, é apenas um link, é como se fosse uma outra tela. Eles não precisam ir até a parte de ah clicar na caixinha low application, eh, digital CPF, localizado. Não, eles já tem essa referência lá. Eles podem ter sua própria listagem, né, com as cotações que eles têm, com o link que vai direto para para essa página, que é ela é agnóstica, sabe? Então, essa questão de caixinha de seguro, caixinha de eh de long, ela deveria ser agnóstica, né?  
   
 

### 00:12:28

   
**Aurelio Saraiva:** Não deveria ser deveria ser transparente toda essa navegação, tá? Então não deveria afetar eles,  
**Tulio Coelho Lemos Freitas:** Boa.  
**Aurelio Saraiva:** tá? Eh, porque assim, alto também pode ter uma caixinha deles de alto em algum momento.  
**Tulio Coelho Lemos Freitas:** Tá  
**Aurelio Saraiva:** Seguro consignado também pode ter uma caixinha. Mas os componentes por baixo são os mesmos  
**Tulio Coelho Lemos Freitas:** boa. Acho que só tem que ficar mais claro para para tipo assim para sair dessa página.  
**Aurelio Saraiva:** ainda.  
**Tulio Coelho Lemos Freitas:** Ficou 100% claro para mim, tá?  
**Andre Da Silva Cardoso:** S  
**Tulio Coelho Lemos Freitas:** Obrigado. É mais assim com com a questão do time de seguros mesmo. Eles eles que estão com muitas dúvidas aí. Eles estão nos trazendo as dúvidas, aí eu tô trazendo elas aqui, mas tipo, se se isso aqui for despejado lá também aí aí acho que diminui um pouco da incerteza,  
**Aurelio Saraiva:** É,  
**Tulio Coelho Lemos Freitas:** mas tá claro.  
**Aurelio Saraiva:** a gente pode,  
**Andre Da Silva Cardoso:** E vamos entrar na parte do Man da  
**Aurelio Saraiva:** a gente pode fazer uma a gente pode fazer um alinhamento com eles,  
   
 

### 00:13:06

   
**Andre Da Silva Cardoso:** Gabi.  
**Aurelio Saraiva:** tá? E eu posso dar um overview um pouco mais mais amplos aí, tá?  
**Andre Da Silva Cardoso:** A gente a gente fez na semana passada,  
**Aurelio Saraiva:** Mas assim, eh,  
**Andre Da Silva Cardoso:** mas infelizmente você tava fora. Não é não é reclamando não, só comentando. A gente chegou a fazer. Mas sobre isso, só para falar,  
**Aurelio Saraiva:** Aham.  
**Andre Da Silva Cardoso:** Túlio, eles já fazem isso hoje. User tá num lugar, a lap tá em outro. O cara já abre várias telas hoje, entendeu? Só só adicionando essa informação.  
**Aurelio Saraiva:** É,  
**Andre Da Silva Cardoso:** Então,  
**Aurelio Saraiva:** e assim não é assim não é vária plataforma diferente,  
**Andre Da Silva Cardoso:** por favor.  
**Aurelio Saraiva:** cara. É a mesma plataforma.  
**Andre Da Silva Cardoso:** Sim.  
**Aurelio Saraiva:** São só telas navegando internamente ali pro usuário é é fluído esse processo.  
**Andre Da Silva Cardoso:** Isso.  
**Eduardo Maçan:** Eh, eu tentei eh, bom, Bom, a gente acabou já, vocês acabaram comentando algumas coisas que eu ia comentar dessa última reunião. Eu acho que tem uma uma dúvida ali que vem muito mais de produto e design do que de engenharia.  
   
 

### 00:13:51

   
**Eduardo Maçan:** Quer dizer, vem de engenharia também porque eu senti que o que o Jonathas não tava sem com uma opinião 100% formada a respeito de como de como fazer isso. O dilema lá era, beleza, a gente tem que seguir,  
**Andre Da Silva Cardoso:** M.  
**Eduardo Maçan:** a gente tem que criar o nosso nosso admin aqui. E a gente tá trabalhando nisso e tá saindo com um design, né? Então eles já eh a dúvida deles é como é que a gente faz de maneira que a gente desenhe esse produto de seguros alinhado com o desenho que a gente estaria fazendo de uma  
**Andre Da Silva Cardoso:** Угу.  
**Eduardo Maçan:** coisa eh não digo genérica, né, mas dessa dessa coisa base que a gente tá construindo aqui. E aí essa questão da navegação entrou também porque eles imaginam tipo você chegando num painel de controles de seguros e nunca saindo de lá, né? E o que a gente tava falando é não, a gente e eu fiz esse ponto também, a gente vai ter uma visualização básica que vai instanciar uma lap tiver detalhes de um produto, a gente vai, eu até brinquei, falei que é quase que orientação objeto aqui,  
**Aurelio Saraiva:** Угуm.  
**Eduardo Maçan:** a gente vai pegar e vai falar: "Opa, esse aqui é um é uma lapsurance".  
   
 

### 00:15:01

   
**Eduardo Maçan:** E aí essa lapsurance vai ter módulos específicos que vão carregar e mostrar informação específica daquele produto, né? Mas eu acho que essa coisa da gente alinhar eh produto e design, eu acho que vai ser muito importante pra gente sair do outro lado, tá? Porque o timing disso seria a gente fazer uma uma lap que atende a todos os cenários e depois e eles incorporarem isso com as especificidades deles. Então, a gente tem uma sobreposição, uma interdependência aqui.  
**Aurelio Saraiva:** Uhum.  
**Andre Da Silva Cardoso:** responsabilidade.  
**Aurelio Saraiva:** E sim, eh,  
**Andre Da Silva Cardoso:** Uhum.  
**Aurelio Saraiva:** sobre essa parte de alinhar produtor design, eu acho que é nem produtor de design meu minha minha visão, tá? Para mim, eu acho que é o time de design que tá deveria estar se comunicando aí, tá? Porque acontece, né? Se a Eric é responsável, tá? Se a Eric tá com uma visão aqui de que olha, esse é o portal de operação, esse é o wireframe de como é que as coisas deveram funcionar, né? Eh, e a gente tá olhando essa mesma situação de criar uma ferramenta lá em em seguros, né? Eh, cara, os times design tem que conversar se eles não não são dois times separados, é um time só trabalhando na mesma solução visual aqui.  
   
 

### 00:16:16

   
**Aurelio Saraiva:** Então, eles têm que conversar aqui como é que eh isso atende. Olha só, a Érica veio aqui, ela fez uma proposta de uma estrutura ali, né, de como agregar todas as informações, né, cabe a ela, né, aqui conversar com o PM que tá o PM não, com o design que tá responsável lá pro pra parte seguro e e fazer um double check.  
**Andre Da Silva Cardoso:** M.  
**Aurelio Saraiva:** Olha só. Isso bate com as expectativas de vocês também? E algum conflito, alguma coisa que falte aqui que pode eh comprometer a o que vocês estão tendo divisão. Então assim, tá faltando essa conversa do lado deles lá também de visualização. Por quê? Porque se design não consegue chegar num acordo de uma visão única, né? Quando chega aqui pra gente aqui,  
**Eduardo Maçan:** Ah.  
**Aurelio Saraiva:** eh, a gente chega com duas visões distorcidas e a gente quer eu juntar e aí não consegue, sabe? E aí a gente fica nesse negócio, não, ah, funciona diferente, funciona assim, do meu jeito é é assim, do teu jeito é de outro jeito. E assim vai, né?  
**Tulio Coelho Lemos Freitas:** Ô Gabi, antes de você falar só sobre esse ponto rapidinho,  
   
 

### 00:17:17

   
**Gabriela Marques:** Deixa eu lá.  
**Tulio Coelho Lemos Freitas:** tá? Eh, eu eu comentei que esse ponto que você trouxe aí, Aurélio, aí o André que tava lá na reunião de sexta, foi a mesma coisa que eu falei, cara, a Érica, quem quem que é o design lá? Era o Felipe França, ele tava na reunião, tava os dois lá. Eh, e aí o Felipe falou: "Não, tô conversando com a com a com a Érica, a gente tá bem alinhados". Então, acredito que isso não seja um problema, tá? Segundo eles, eles estão se conversando, estão convergindo paraa mesma direção. Eh, acho que é mais a questão técnica de que a gente falou do de orientação objeto que uma trouxe aí, eh, que a gente sai do outro lado. Acho que não tá tendo tanto ruído relacionado a isso. Gabri.  
**Gabriela Marques:** Deixa eu fazer uma pergunta meio básica aí, me desculpem. Imagina assim, o portal de operações, ele vai ser é como se fosse um componente, certo? Ele tem por trás vários outros componentes, mas ele vai trazer uma visualização, digamos assim, centralizada do cliente, de todos os pedidos que esse cliente tem aqui com a gente.  
   
 

### 00:18:22

   
**Gabriela Marques:** Aí o acesso ao portal de operações, ele é o mesmo para todo mundo. Então, se eu sou uma consultora de auto, de home, de seguros, tipo whatever, qualquer produto, o portal de operações é o mesmo para todo mundo. Aí eu vou acessar a tela do portal. Aí, Túlio, você me perdoe, eu acho que você já me mostrou isso umas duas vezes, tá? Não precisa botar de novo aqui, não. Aí eu vou acessar o portal e vou colocar lá o CPF do Aurélio.  
**Eduardo Maçan:** estabeleco.  
**Gabriela Marques:** Coloquei. Aí o portal vai me trazer todas as informações que ele tem do Aurélio, toda a parte de eh garantia, quem é o Aurélio, e documentações relacionadas a ele, cadastro, pá, pá, vai tá tudo no portal. Só que eu sou uma consultora de seguros. Aí eu imagino que seguros tenha uma visualização de informações diferente de alto, não relacionada ao cliente, porque eu entendo que o cliente são, acho que são informações básicas, deve ser meio que é um cadastro, né, todo mundo, mas relacionada à operação,  
**Eduardo Maçan:** M.  
**Gabriela Marques:** sim, tem especificidades cada operação. Aí minha dúvida é aonde eu vou clicar para enxergar o que o Aurélio tem de seguro, o que o Aurélio tem de alto, o que o Aurélio tem de home?  
   
 

### 00:19:42

   
**Gabriela Marques:** São abas dentro do portal? Eh, ou é isso que a gente ainda precisa definir? E aí eu entendi pelas falas aqui que cada time vai ser responsável pela sua visualização, pelo que você quer ver dentro daquela operação de auto, de seguro, de home. Ficou um pouco confuso na minha cabeça como que vai ser a construção disso.  
**Andre Da Silva Cardoso:** É, deixa eu ver se eu eu tô tentando achar o Figma aqui da da Érica, mas uma visão inicial que a gente tinha era que os dados bases da da da LEP, né, da do application, que é nome da pessoa quando foi tomada e tudo mais, qualquer um poderia ver porque elas são para todos.  
**Aurelio Saraiva:** Угуm.  
**Andre Da Silva Cardoso:** Eh, e aí os dados, os dados em comum, a gente criaria provavelmente uma adição de alguns dados que continuam sendo comuns para todos, como usuário e histórico, também apareceria para qualquer um a princípio. E aí os times começariam a colocar, cara, eu preciso, eu tô chutando aqui, tá? Mas não é, não é exatamente isso, mas eu preciso de dados bancários. Esse é o portal hoje. Eu preciso de dados bancários. Aí quem quem precisar disso vai botar se for, por exemplo, seguros, seguros precisa de dados do seguro em si, eles desenvolveriam e e entraria como se fosse uma É, esse aqui mesmo.  
   
 

### 00:21:11

   
**Andre Da Silva Cardoso:** Pera aí, deixa eu só ver se eu acho aqui a tela do visualizador de LED.  
**Aurelio Saraiva:** É,  
**Andre Da Silva Cardoso:** Deixa eu ver qual Mas pode falar.  
**Aurelio Saraiva:** não, não, pode terminar aí que eu já  
**Andre Da Silva Cardoso:** Não, eu tô tentando achar aqui no Figma, então não sei quanto que eu não vou sei nem se eu vou achar aqui,  
**Aurelio Saraiva:** Ah,  
**Andre Da Silva Cardoso:** porque eu não sei se é esse Figma  
**Aurelio Saraiva:** não,  
**Andre Da Silva Cardoso:** necessariamente.  
**Aurelio Saraiva:** não, tranquilo. Aqui, ó.  
**Tulio Coelho Lemos Freitas:** Eu tenho aqui,  
**Aurelio Saraiva:** Eh,  
**Tulio Coelho Lemos Freitas:** tá? Eu consigo abrir aqui,  
**Andre Da Silva Cardoso:** Ah,  
**Tulio Coelho Lemos Freitas:** mas vai lá,  
**Aurelio Saraiva:** consegue,  
**Andre Da Silva Cardoso:** se quiser abrir depois  
**Aurelio Saraiva:** tá?  
**Tulio Coelho Lemos Freitas:** el consigo,  
**Aurelio Saraiva:** Tá,  
**Tulio Coelho Lemos Freitas:** eu consigo.  
**Aurelio Saraiva:** já,  
**Tulio Coelho Lemos Freitas:** Deixa eu abrir aqui.  
**Aurelio Saraiva:** já, já passe aí. Ô, Gabi, então assim, só uma pergunta que você fez anteriormente, tá? Ou só onde que você vai visualizar todos os dados da do da pessoa X do  
   
 

### 00:21:37

   
**Tulio Coelho Lemos Freitas:** เฮ  
**Aurelio Saraiva:** Aurélio, né, e as propostas de seguro,  
**Andre Da Silva Cardoso:** Ela  
**Aurelio Saraiva:** de alta e tudo mais, tá? Dentro do backofice de Pon, tá? Eu acho que perdeu aí, gente. Eu acho que com vários. Vocês estão vendo a minha tela como principal ainda?  
**Andre Da Silva Cardoso:** tá aparecendo, ela tá com pausa.  
**Gabriela Marques:** Não, isso. Deixa isso.  
**Aurelio Saraiva:** Ah,  
**Tulio Coelho Lemos Freitas:** Ah.  
**Aurelio Saraiva:** bom. Eh, assim, eh, eu consigo hoje digitar um CPF no cliente, tá? E eu descobri tudo sobre ele, tá? E aí eu tenho aqui dentro tudo que vai acontecer sobre aquele cliente, tá? Então eu consigo ver aqui os produtos que que esse cliente tem contratado, se é contrato, se é seguro, alto, tá tudo sendo listado aqui, produtos antigos lá do admin e no caso a pólice de seguro da da minula, tá? Então isso a gente já tem essa informação aqui, tá? Uma vez que eh eh os novos seguros eles vão para pra Lap também, né?  
   
 

### 00:22:41

   
**Aurelio Saraiva:** Eles vão aparecer aqui dentro também como um produto contratado e tudo mais, tá? A mesma coisa com simulações. Então, qualquer simulação ou cotação de seguro, né, vai aparecer aqui, tá? Eh, deixa eu ver aqui.  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** Nesse caso, eu não tenho nenhuma cotação de seguro, tá? Mas eu conseguiria visualizar aqui, tá? Eh, onde que eu vejo os detalhes dessa operação, tá? É aí que você perguntou ali, sabe? Eh, eu vou usar isso. Eu vou clicar nessa opção. Deixa eu pegar aqui meu botãozinho. Eh, cadê? É que abrir uma nova tal gente  
**Eduardo Maçan:** Так.  
**Aurelio Saraiva:** aqui. Ah, com lápido, com esse contato. Ah, pera aí que essa base de dados de tage tá ruim.  
**Gabriela Marques:** Mas,  
**Aurelio Saraiva:** busca  
**Gabriela Marques:** mas deu para entender porque aí naquele acessar cada produto vai ter sua particularidade de  
**Aurelio Saraiva:** isso vai ter sua  
**Gabriela Marques:** informações.  
**Aurelio Saraiva:** particularidade, tá?  
   
 

### 00:24:03

   
**Aurelio Saraiva:** E aí, beleza? Essa é uma parte, tá? Só que aí o que a gente tá discutindo aqui, Gabi, é que a gente vai ter uma tela única, tipo essa de person, deixa eu pegar esse aqui de novo aqui. Tá tudo bem. Eu acho só como  
**Andre Da Silva Cardoso:** A ideia é que isso aí esteja no topo da do da home,  
**Aurelio Saraiva:** referência.  
**Andre Da Silva Cardoso:** mas é uma é uma ideia, tá? Pode no final das contas não ser.  
**Aurelio Saraiva:** Eh, mas vamos lá. Supondo, supondo assim, supondo que isso aqui seja visualizador de lápis, tá? Que vai ser uma estrutura muito similar a isso aqui, tá, Gabi? Apesar do layout ser um pouco diferente, tá? Mas a estrutura muito similar. Aqui em cima, tá? A gente tem eh vão ser informações da LP, tá? Ou seja, operações da da operação. Quem que é a pessoa que tá tomando empréstimo, qual que é o valor do veículo, qual que é o estatus da proposta, que etapa que tá, né? Quando que foi criada a proposta, então vai ter vários detalhes aqui em cima, tá?  
   
 

### 00:24:57

   
**Aurelio Saraiva:** E eu vou ter abas aqui, né, que são conteúdos, né, sobre aquela operação. Eu tenho condições de proposta, dados de pagamento, veículo, dado de pessoa, né? Então, os dados aqui em cima eles vão mudar de acordo com o tipo de produto. Então, se eu for alto, eu vou informar, vou colocar informações sobre garantia de veículo, estático da proposta. se for seguro, né, sobre cotação, qual que a seguradora, né, e assim por diante. Então isso aqui muda, né, de acordo com o tipo de produto. Eh, e aí, né, eu vou ter abas, né, com conteúdos específicos, né, por eh, por produto também, só que algumas abas elas são genéricas, ou seja, ela é igual para qualquer um. dados pessoais de cliente é igual, então vai ser o mesmo componente. Dados de contato, mesma coisa, endereço, né? Mas eventualmente algum produto vai ter uma aba diferente. Por exemplo, auto pode ter uma aba aqui que é vistoria de veículo, mas home ele vai ter laudo do imóvel, né? Ou seguros vai ter uma aba aqui que é eh transmissão da pollice que não tem nos outros.  
   
 

### 00:26:07

   
**Aurelio Saraiva:** Então, ah, o que vai mudar de um produto para outro vai ser a quantidade de abas, né, que ele vai aparecer, eh, de acordo com o produto. Quem que é responsável pelo conteúdo dessa aba, né? Algum time que componentes que são cross vão ser responsáveis do time, por exemplo, dados pessoais, quem vai ser responsável? Time de user e assets, dados de veículo, time de user e assets, que vai responsar por esse esse pedacinho aqui. Só que aí eu posso ter alguma coisa que é muito específica do contexto. Por exemplo, transmissão de novamente da police seguro. Cara, a gente não tem um time squad de de apóli, que que é responsável? Times seguros. Então eles vão ficar responsáveel por esse conteúdo aqui dentro, né? Então assim, a gente vai montando essa eh é uma composição de de tela, né? E aí, quem é responsável por orquestrar isso aqui é é o time de CJ, né? Otô, quer mostrar a  
**Andre Da Silva Cardoso:** Só como adendo e rapidinho, como adendo,  
**Aurelio Saraiva:** tela?  
**Andre Da Silva Cardoso:** se os times tiverem problemas de capacity e se estiver sem problemas de capacity, a gente, eu acho que vale obviamente a gente fazer uma análise e talvez apoiar ou trabalhar junto, se for possível, né?  
   
 

### 00:27:20

   
**Andre Da Silva Cardoso:** Porque também não adianta a gente eh não imaginar que pode acontecer, pode acontecer o time de repente Cuch pode tá avançando, avançando, chega lá bate no road block, tipo, cara, aqui eu tenho que esperar outro time ou eu não tenho o que, entre aspas, tenho que fazer nesse Q ou nesse mês. A gente pode trabalhar.  
**Eduardo Maçan:** Se a gente tem as APIs bem definidas,  
**Aurelio Saraiva:** Sì.  
**Eduardo Maçan:** desenvolvidas e funcionais, acho que o trabalho de interface não é pesado. Então acho que dá para sim paraa gente entrar mais se necessário, como você tá dizendo.  
**Aurelio Saraiva:** É, mas aí que tá. Eh, eu acho que tem que ajudar a sair do zero, tá? Para mim é essa visão. Por que que esse J usar entrada aqui para construir o a parte de da Lap,  
**Eduardo Maçan:** Sim.  
**Aurelio Saraiva:** cara? Pra gente sair do zero, porque tem tanta coisa para fazer que eu não consigo sair do zero em outras estruturas. Então, sujeitos ele entra, estrutura, organiza, sai do zero e depois delega e pega outra coisa para para fazer.  
**Tulio Coelho Lemos Freitas:** Ótimo. E aí, já que estamos nesse ponto interessantíssimo, eu vou aproveitar para voltar à fala inicial da da Gabi aí, da introdução que ela fez, no qual a gente volta no roadmap aqui de CJ Tools.  
   
 

### 00:28:33

   
**Tulio Coelho Lemos Freitas:** Então, eh, o que a gente tá fazendo agora? A gente tá finalizando, graças a Deus, a essa parte de integração com os MDOS. Tá faltando só finalizar o de home equity e do green care.  
**Andre Da Silva Cardoso:** Só como comentário, o home terminou,  
**Aurelio Saraiva:** Vai  
**Andre Da Silva Cardoso:** só não foi pra Produt pediu para não mandar pra Prod agora, porque eles falam que o a última semana do mês é a mais complicada, o finalzinho do mês é muito ruim para eles, mas a na Eonara já  
**Aurelio Saraiva:** tá,  
**Andre Da Silva Cardoso:** terminou.  
**Aurelio Saraiva:** só deixa eu perguntar rapidinho um negócio sobre isso, tá? Eh, quando a gente tava falando que tá pronto o parte de service, eh, a gente a operação inteira foi migrada? Porque assim, eh, uma coisa é eu ter eu ter eh service e o MDO funcionando dentro do portal de  
**Andre Da Silva Cardoso:** Boa pergunta.  
**Aurelio Saraiva:** operação, outra coisa é o tombar a operação, né? Então, para mim eh eh só tá concluído quando eu tombei a operação e desliguei a o acesso antigo, tá? Então,  
**Andre Da Silva Cardoso:** Vou perguntar pra Nai agora.  
   
 

### 00:29:36

   
**Aurelio Saraiva:** só para só para recetar as é só só para resetar as expectativas,  
**Andre Da Silva Cardoso:** Isso. Muito bem pensado.  
**Aurelio Saraiva:** tá? Porque não dá pra gente integrar aqui, né? e esperar que o time leve seis meses para dar operação, né, este líder e continue acessando pelo recurso antigo ainda,  
**Tulio Coelho Lemos Freitas:** É, acho que aí a gente vai ter que fazer um double check,  
**Aurelio Saraiva:** tá?  
**Tulio Coelho Lemos Freitas:** mas de qualquer forma concordo com você que a entrega só é entregue mesmo quando tiver operação tombada, mas aí é mais a questão da gente alinhar e pressionar entre aspas o pessoal eh não usar mais os MDOS raíz ali,  
**Aurelio Saraiva:** Não, beleza. É só pra gente não dar como dane, tá? Eu acho que senão a gente vai ficar e vai esquecer esse ponto,  
**Tulio Coelho Lemos Freitas:** tá?  
**Andre Da Silva Cardoso:** Bem importante.  
**Tulio Coelho Lemos Freitas:** Vou colocar um uma caixinha aqui na frente aqui para garantir a tomamento  
**Aurelio Saraiva:** tá?  
**Andre Da Silva Cardoso:** Sim.  
**Tulio Coelho Lemos Freitas:** de operação caso não tenha sido feito.  
**Andre Da Silva Cardoso:** Eu acabei de perguntar paraa Nai  
**Tulio Coelho Lemos Freitas:** Aí André, a gente vai fazer um double check com cada um desses aí,  
   
 

### 00:30:22

   
**Eduardo Maçan:** Eh,  
**Tulio Coelho Lemos Freitas:** tá  
**Andre Da Silva Cardoso:** já e aí eu eu respondo quando ela responder.  
**Tulio Coelho Lemos Freitas:** bom?  
**Andre Da Silva Cardoso:** E eu acho que se ela, se eles não terminarem, eu faço essa, eu puxo essa informação, eu puxo essa frente com o pessoal de, de operação e formalização para não ter, não ter deve preso com  
**Eduardo Maçan:** Excelente ponto esse do Aurélio.  
**Andre Da Silva Cardoso:** isso.  
**Eduardo Maçan:** Uma pergunta assim, teoricamente a operação mudar para para aqui é é só mudar o ponto de entrada de acesso deles,  
**Andre Da Silva Cardoso:** Uhum.  
**Eduardo Maçan:** porque assim a operação em si é exatamente igual, né?  
**Tulio Coelho Lemos Freitas:** É para ser.  
**Aurelio Saraiva:** É o isso eh deveria ser eh eh deveria ser transparente para eles, tá? Eh,  
**Eduardo Maçan:** E a gente desliga o acesso direto ao  
**Aurelio Saraiva:** o ponto aqui assim eh isso,  
**Eduardo Maçan:** RDO.  
**Aurelio Saraiva:** o ponto é que uma vez que tombe uma boa parte da operação, a gente começa a encontrar problemas que não foram mapeados, tá? E precisa ser corrigido com velocidade, tá? Isso é normal, tá? aconteceu em várias migrações que eu fiz aí,  
   
 

### 00:31:17

   
**Andre Da Silva Cardoso:** S  
**Aurelio Saraiva:** que a gente encontrou problemas de coisas que a gente nem sabia que existia, tá? E outra, eh, existe muito link da operação, eh, Google Sheets com o link pro MDO antigo, sabe? Então, eh eh então a operação tá acostumada a trabalhar eh propagando esses links antigos, tá? E que tá em vários cheats aí. Então, eh, quando for fazer a migração e a hora que eu desligar o acesso da da plataforma antiga, eh, com toda a certeza vai deveria rolar algum algum BOP. Com toda a certeza. Então,  
**Eduardo Maçan:** Mas a a estrutura a estrutura  
**Aurelio Saraiva:** eh, aí tem que pensar em como é que resolve resolve isso rápido.  
**Tulio Coelho Lemos Freitas:** He He  
**Eduardo Maçan:** de URL se mantém dentro do portal de operações. Daria pra gente fazer redirects para essas coisas? Não.  
**Aurelio Saraiva:** Daria eh em parte sim,  
**Eduardo Maçan:** M.  
**Aurelio Saraiva:** daria para fazer retirect, tá? Mas o time precisa ajustar isso aí.  
**Tulio Coelho Lemos Freitas:** he  
**Aurelio Saraiva:** E só que só que o o redirect dessa dessas URLs aqui, né, elas estão em uma máquina prox que é eh muito antiga aí que a gente não tem acesso  
   
 

### 00:32:24

   
**Andre Da Silva Cardoso:** Mas elas estão em uma máquina direto.  
**Aurelio Saraiva:** direito.  
**Andre Da Silva Cardoso:** Tem tem. É,  
**Eduardo Maçan:** Ура\!  
**Andre Da Silva Cardoso:** não tem cloud flir assim pra gente meter uma rota lá.  
**Aurelio Saraiva:** Não,  
**Andre Da Silva Cardoso:** Não,  
**Aurelio Saraiva:** não, não. Tanto, tanto que o motivo dessa migração,  
**Andre Da Silva Cardoso:** cacetada,  
**Aurelio Saraiva:** dessas migrações aqui, é porque se dá um crash nessa máquina, é, a operação para de funcionar e o MDL para de funcionar e a gente não tem nem imagem para conseguir recuperar essa  
**Andre Da Silva Cardoso:** cara.  
**Aurelio Saraiva:** essa esse esse servidor criado manualmente.  
**Andre Da Silva Cardoso:** Tá,  
**Eduardo Maçan:** É aprend  
**Andre Da Silva Cardoso:** isso é uma isso é uma coisa técnica que a gente pode discutir em outro fórum,  
**Eduardo Maçan:** Ш.  
**Andre Da Silva Cardoso:** mas a gente não pode meter um um Hout 53 jogando de um lado pro outro e aí a gente zera e vê se funciona. Se não funcionar a gente liga de novo.  
**Eduardo Maçan:** Então,  
**Aurelio Saraiva:** É,  
**Eduardo Maçan:** André,  
**Aurelio Saraiva:** pode discutir com Fation, né?  
**Eduardo Maçan:** eu entendi que tem que ser máquina.  
**Andre Da Silva Cardoso:** Oi, perdão, maçã.  
   
 

### 00:33:08

   
**Aurelio Saraiva:** A  
**Eduardo Maçan:** Eu entendi que tem que ser nessa máquina que a gente não tem acesso. A gente teria que ir lá e colocar os redirects é  
**Andre Da Silva Cardoso:** Não, mas ela tem uma URL. É porque o Hout 53, é o que eu tô falando aqui pra gente ter tempo de fazer isso.  
**Eduardo Maçan:** DNS.  
**Andre Da Silva Cardoso:** A gente bota no R 53 e bota 100% pro novo e 0% pro antigo.  
**Aurelio Saraiva:** Isso.  
**Eduardo Maçan:** Mas o R3 é só DNS,  
**Andre Da Silva Cardoso:** Deu problema?  
**Eduardo Maçan:** não é a estrutura inteira do URL,  
**Andre Da Silva Cardoso:** Sim.  
**Aurelio Saraiva:** É, mas assim,  
**Eduardo Maçan:** né?  
**Aurelio Saraiva:** mas só pra gente não ficar muito tempo aqui,  
**Andre Da Silva Cardoso:** Não é?  
**Aurelio Saraiva:** eh, troca uma ideia com deixa,  
**Andre Da Silva Cardoso:** Tá,  
**Aurelio Saraiva:** tá, gente? Eh,  
**Eduardo Maçan:** Tá bom.  
**Aurelio Saraiva:** essa parte de infraestrutura tem que passar por eles ali,  
**Andre Da Silva Cardoso:** tá beleza.  
**Aurelio Saraiva:** tá? Eu não sei como é que tá essa eh esse isso,  
**Andre Da Silva Cardoso:** Eu talvez não entenda muito bem como tá essa estrutura.  
   
 

### 00:33:40

   
**Andre Da Silva Cardoso:** É.  
**Aurelio Saraiva:** mas eh eu sei que tem bastante limitação aí, tá? Mas é é legal envolver falation para tentar fazer ess redirect ali, tá?  
**Tulio Coelho Lemos Freitas:** Boa. Vamos continuar aqui. Eh, e aí o próximo que a gente tem aí, aí, André, a gente dá uma olhada nessa questão do tombamento da operação, tá? Eh, aí a gente tem a parte da tela inicial que a gente fez praticamente eh 80% aí do que  
**Andre Da Silva Cardoso:** Sì.  
**Tulio Coelho Lemos Freitas:** tava previsto. Eh, o que tá faltando, vão ficar faltando são coisinhas pequenas ali de fronte mesmo, de tipo assim, deixar os cards mais bonitinhos e tal, como a gente sabe que isso não é não é  
**Eduardo Maçan:** Ah.  
**Aurelio Saraiva:** Fo Fui eu.  
**Andre Da Silva Cardoso:** Travou. Ah,  
**Gabriela Marques:** Ele travou.  
**Tulio Coelho Lemos Freitas:** prioritário.  
**Andre Da Silva Cardoso:** eu achei que eu fui imediatamente. Caraca, fui eu. Não,  
**Gabriela Marques:** Voltou, voltou,  
**Tulio Coelho Lemos Freitas:** Voltei.  
**Gabriela Marques:** voltou.  
**Tulio Coelho Lemos Freitas:** E e o terceiro ponto que a gente tem que é o da CRGIA,  
   
 

### 00:34:26

   
**Andre Da Silva Cardoso:** voltou.  
**Tulio Coelho Lemos Freitas:** que a gente táava falando aqui no início do do papo, né, que a gente tá tendo algumas dificuldades que não eram esperadas, eh, mas que a gente ainda tem a expectativa de entregar eh final do mês, mas não tem problema também se isso atrasar um pouco devido à complexidades que estão sendo encontradas. Lá, Marcel.  
**Eduardo Maçan:** Não, só sobre isso, né? Porque quando a gente especificou, eh, a gente tinha a expectativa de que seria só instanciar a interface dentro da do portal.  
**Tulio Coelho Lemos Freitas:** Угу.  
**Eduardo Maçan:** E depois a gente, só na hora de pôr a mão na massa, a gente descobriu que tem toda uma burocracia, que a gente precisa criar uma instância própria do pra gente,  
**Andre Da Silva Cardoso:** um projeto próprio no brain. Ho.  
**Eduardo Maçan:** pra gente ter o nosso próprio CRIA. E aí, pô, aí eu acho que o o custo tá igualando se superando o benefício, né? Se a gente tiver que fazer tudo isso para só para ter uma uma interface conversacional básica de algo que a gente já tem  
**Tulio Coelho Lemos Freitas:** А  
**Eduardo Maçan:** no Slack,  
**Andre Da Silva Cardoso:** Não, e logo com e logo com assistente de bordo, tipo, não tô não tô desmerecendo o assistente de bordo, mas eu fazer essa volta toda para conversar com assistente de bordo, talvez realmente não seja o ganho.  
   
 

### 00:35:41

   
**Eduardo Maçan:** Não.  
**Andre Da Silva Cardoso:** A visão de futuro funciona, né? É, é porque a gente tava falando que a Crei se tornaria a visão agêntica, aquele negócio que a gente comentou na reunião que a gente teve, mas é, agora eu não vejo esse ganho, mas obviamente eu não queria cortar porque parece que a gente tá na boca do gol. Então eu vou eu vou bater isso mais uma vez com o pessoal e aí a gente  
**Eduardo Maçan:** Tá, mas aí não vamos ficar muito na falácia do apostador,  
**Andre Da Silva Cardoso:** decide.  
**Eduardo Maçan:** não. Fala, falta pouco, falta pouco, falta pouco. Vamos colocar mais, vamos colocar mais.  
**Andre Da Silva Cardoso:** É, como é que é o nome?  
**Eduardo Maçan:** E o negócio,  
**Andre Da Silva Cardoso:** Sun sun cost fascy. A gente vai entrar na falácia  
**Eduardo Maçan:** exatamente. Eh, mais uma, mais uma ficha, eu ganho, né?  
**Andre Da Silva Cardoso:** de  
**Eduardo Maçan:** Eh, vamos tentar ser bastante crítica em relação a isso.  
**Tulio Coelho Lemos Freitas:** Tá bom aí, André, vamos estressar o máximo aí pra gente ou vai ou cancela. meio que  
**Andre Da Silva Cardoso:** acordo.  
   
 

### 00:36:32

   
**Andre Da Silva Cardoso:** Eu vou vou vou puxar isso agora.  
**Tulio Coelho Lemos Freitas:** eh  
**Andre Da Silva Cardoso:** Vou já vou perguntar lá no canal. É porque o Eduardo não tá aí.  
**Tulio Coelho Lemos Freitas:** boa.  
**Andre Da Silva Cardoso:** Mas eu acho que Kauan tá mais por dentro até do que o Eduardo nisso. Quer dizer, os dois estão muito bem nisso,  
**Tulio Coelho Lemos Freitas:** Uhum. Bom, e aí a gente chega no papo final, que é o interessante, acho que foi o o start pra gente tá falando aqui, que é aí o o next step para a nossa squad aqui de CJ Tools, eh, seria o desenvolvedor de lápis no portal de operações. Eh, e aí o que foi conversado com Aurélio, com o Renan na semana passada, foi que a primeira versão, né, tô chamando aqui de V1, eh, deveria ter esses blocos aqui que estão nessa dentro da V1. Então, busca da LEP pelo pelo CPF, aquele resuminho superior, dados básicos e atual da proposta, eh detalhes da proposta, aquela abinha de detalhes da proposta, eh o histórico básico, né, dos steps da Lap. Aí conversando  
**Aurelio Saraiva:** Isso. O histórico não tem, tá?  
   
 

### 00:37:30

   
**Aurelio Saraiva:** O histórico não é preciso,  
**Tulio Coelho Lemos Freitas:** com tá  
**Aurelio Saraiva:** tá? É só os step, tá?  
**Tulio Coelho Lemos Freitas:** então, mas assim, então,  
**Andre Da Silva Cardoso:** Mas o histórico não são os steps da lap ou eu tô Ah,  
**Tulio Coelho Lemos Freitas:** pera aí.  
**Aurelio Saraiva:** É, é que vocês botaram dois itens aqui, tá? Eu não sei se vocês estão falando de histórico de de de edições ou se estão falando de histórico de ponto.  
**Andre Da Silva Cardoso:** tá  
**Aurelio Saraiva:** Por isso que é a gente tem que ver essa nomenclatura que tá gendo confusão aí.  
**Tulio Coelho Lemos Freitas:** Ô,  
**Andre Da Silva Cardoso:** aqui. Perdão.  
**Tulio Coelho Lemos Freitas:** mas André,  
**Aurelio Saraiva:** É.  
**Tulio Coelho Lemos Freitas:** isso é importante, tá? Eh,  
**Andre Da Silva Cardoso:** Tenho  
**Tulio Coelho Lemos Freitas:** porque o histórico,  
**Andre Da Silva Cardoso:** certeza.  
**Tulio Coelho Lemos Freitas:** o histórico que tá sendo, eu vou até apagar isso aqui, eh, os steps da Lap não estão sendo considerados. Aí a gente tem que ver se cabe os steps da LAP, entendeu? Porque você havia falado que nada  
   
 

### 00:38:06

   
**Andre Da Silva Cardoso:** Quando você diz os steps da Láp, a gente visualizar uma por uma. O que eu entendi do histórico que tava na no gráfico da da Érica é aquela sequência de eventos com o número do lado, tipo versão 1, 2, 3, blá blá blá. Não era isso ou eu tô lembrando errado? Eu peço desculpas agora,  
**Aurelio Saraiva:** É o step.  
**Andre Da Silva Cardoso:** pessoal.  
**Aurelio Saraiva:** Step é só o nome da step, a hora e data que ocorreu, se ele foi finalizado,  
**Andre Da Silva Cardoso:** Isso.  
**Aurelio Saraiva:** não foi?  
**Andre Da Silva Cardoso:** E um número, um número sequencial,  
**Aurelio Saraiva:** Só isso.  
**Andre Da Silva Cardoso:** não é isso?  
**Tulio Coelho Lemos Freitas:** Isso aqui,  
**Aurelio Saraiva:** Eh, eu acho que o número,  
**Tulio Coelho Lemos Freitas:** ó.  
**Aurelio Saraiva:** ah,  
**Tulio Coelho Lemos Freitas:** Ja.  
**Aurelio Saraiva:** não sei se como é que tá na solução dela aí,  
**Tulio Coelho Lemos Freitas:** É isso aqui, ó.  
**Andre Da Silva Cardoso:** Ah,  
**Aurelio Saraiva:** mas Sim,  
**Tulio Coelho Lemos Freitas:** Vocês estão vendo?  
**Andre Da Silva Cardoso:** mas aí é isso,  
**Tulio Coelho Lemos Freitas:** É isso.  
**Andre Da Silva Cardoso:** é  
   
 

### 00:38:43

   
**Tulio Coelho Lemos Freitas:** É isso que é  
**Aurelio Saraiva:** sim, sim. Pode ser, sim, poderia ser isso aí, tá?  
**Andre Da Silva Cardoso:** isso.  
**Aurelio Saraiva:** Mas eh é,  
**Tulio Coelho Lemos Freitas:** esperado.  
**Aurelio Saraiva:** a gente só precisa trocar o nome de de histórico, tá? Histórico é um péssimo nome pra gente colocar aí, porque a gente vai ter outras coisas voltadas a histórico, que é histórico de edição de outras coisas aqui em si,  
**Andre Da Silva Cardoso:** Tá aqui.  
**Aurelio Saraiva:** tá?  
**Andre Da Silva Cardoso:** Tá. Qual, qual o nome você sugeriria?  
**Tulio Coelho Lemos Freitas:** Tá steps da lap.  
**Aurelio Saraiva:** Timeline, steps,  
**Andre Da Silva Cardoso:** Timeline,  
**Aurelio Saraiva:** né?  
**Andre Da Silva Cardoso:** steps up. Beleza,  
**Tulio Coelho Lemos Freitas:** Boa.  
**Aurelio Saraiva:** Não sei, a gente pode pensar no nome depois,  
**Andre Da Silva Cardoso:** eu sou sempre aí,  
**Aurelio Saraiva:** a gente pode definir o nome depois aí,  
**Tulio Coelho Lemos Freitas:** Eh,  
**Aurelio Saraiva:** tá? Mas é só para ter no radar,  
**Andre Da Silva Cardoso:** tem que ver com que a operação usa,  
**Aurelio Saraiva:** tá?  
**Andre Da Silva Cardoso:** né?  
   
 

### 00:39:13

   
**Andre Da Silva Cardoso:** Mas é porque eu eu prefiro sempre usar tudo em português, mas tudo bem.  
**Tulio Coelho Lemos Freitas:** tá boa.  
**Andre Da Silva Cardoso:** Perfeito.  
**Tulio Coelho Lemos Freitas:** E aí, eh, a data esperada, coloquei como ponto de atenção porque tá meio em cima da hora, mas cara, acho que como disse, a também falou, André já falou, não é algo que parece ser muito complexo, acho que dá sim para entregar. E aí vem o grande discussão de beleza e agora e e depois do dia 6 de abril que a gente entregou esse componente de visualizador de lápis V1, qual seria o próximo passo para nossa VS aqui de eh de CJ Tools? a gente deveria evoluir mais um para 1 V2, 1 V3 da de visualizador de lápis, por exemplo, trazendo esses outros campos aqui, eh, que a Érica acho que chegou a mostrar o protótipo para vocês. Eh, ou tem alguma edição, porque a gente tá falando só de visualização, tem alguma coisa de edição, etc., ou não?  
**Andre Da Silva Cardoso:** A edição é responsabilidade dos donos da informação,  
**Tulio Coelho Lemos Freitas:** A gente deveria ter algum outro.  
**Andre Da Silva Cardoso:** por isso que a gente não pode passar por cima disso.  
**Tulio Coelho Lemos Freitas:** É, não, tudo bem,  
   
 

### 00:40:11

   
**Andre Da Silva Cardoso:** Sim, só só adicionando essa  
**Aurelio Saraiva:** Ah,  
**Tulio Coelho Lemos Freitas:** eu tô só levantando a bola.  
**Aurelio Saraiva:** pass se quiser passar,  
**Andre Da Silva Cardoso:** informação.  
**Aurelio Saraiva:** pode passar. e assumir assim para fazer para fazer gente não precisa pedir pedir permisão.  
**Andre Da Silva Cardoso:** Se tivermos, se a gente não tiver um bom direcionamento, não é um bom direcionamento, perdão, se a gente não tiver um roadmap claro para para Q2, obviamente isso pode entrar no nosso no nosso Q2, entendeu? Mas é só pensando em priorização mesmo, entendeu?  
**Tulio Coelho Lemos Freitas:** Exato. E aí, aí que tá o ponto. A gente não tem, por isso que nós estamos puxando isso, a gente não tem um direcionamento claro se a gente deveria ter uma eh antes de falar de edição, tá? A edição tá até como uma V3, uma V2 seria trazer eh mais campos, né, daquele Figma que a que a Érica já construiu, que tem meio que tudo. Eh, porque aqui na V1 a gente tá falando de trazer só algumas coisas básicas.  
**Aurelio Saraiva:** Угуm.  
**Tulio Coelho Lemos Freitas:** Então, uma V2 seria evoluir, trazer mais campos, uma V3 edição.  
   
 

### 00:41:02

   
**Tulio Coelho Lemos Freitas:** Mas aí eu volto. Será que a gente deveria pegar algum outro componente que não alap e fazer alguma coisa parecida com o que a gente tá fazendo? dentre outras opções que eu tenho aqui num slide próximo, eh, que eu queria mostrar para vocês. Mas vamos lá. Quero escutar o maçã primeiro aí.  
**Eduardo Maçan:** Bom, eu acho o seguinte, a gente tem eh de construção de componentes, a menos que eu esteja com uma visão muito limitada do do escopo que a gente tem, para mim são os quatro principais domínios ali de informação da da de core components, né? Low application, assets e persons e documents, né? Uma vez que a gente tenha isso tudo e a gente esteja apoiando os outros times a construir a ã os especificidades deles a partir desses componentes que a gente tem, um outro tema que tá muito quente e que o Renato me puxou para conversar é sobre a integração de eh componentes de workflow eh pros operadores na no portal de operações. Porque segundo ele, isso que a gente tá construindo aqui, e é um ponto que a gente vai ter que que estressar bem, não é suficiente paraa operação trabalhar.  
**Andre Da Silva Cardoso:** trabalhar.  
   
 

### 00:42:22

   
**Eduardo Maçan:** Então ele tava falando, poxa, a gente não deveria usar mais a a Azorro, construir algumas coisas em cima da Zorro e fazer o mesmo trabalho que foi feito com carterização aqui e também levar a carterização para outros temas. Mas então acho que tem uma uma coisa ali desse dessa outra vocação de customer journos que a gente vai precisar estressar também. Então para mim são essas duas coisas. Não sei se uma substitui a outra ou se a gente vai levando em diferentes alocações, mas é provável que a gente tenha alguma coisa de integração de ferramentas externas também. Diga,  
**Aurelio Saraiva:** Tá.  
**Eduardo Maçan:** aliás, era a Gabi tinha levantado também.  
**Aurelio Saraiva:** Eh, eh, quer falar, Gab? Não, tá boa a  
**Gabriela Marques:** Pode falar.  
**Aurelio Saraiva:** comida.  
**Gabriela Marques:** Pode falar. Tava.  
**Andre Da Silva Cardoso:** Fiquei com medo dela pensar não vale o estresse agora.  
**Aurelio Saraiva:** É, não.  
**Andre Da Silva Cardoso:** Preocupa.  
**Aurelio Saraiva:** Eh, tá, eu vou vou responder por por ordem aqui assim. O Marcel comentou, por exemplo, dos componentes básicos ali, né, que é inclusive assets e document, tá? Asset document.  
   
 

### 00:43:29

   
**Aurelio Saraiva:** a gente não precisa construir um backoffice para uma ferramenta de backoffice para eles, tá? Por, né? Eh, pelo menos não por enquanto, porque a gente não tem use case de buscar um documento aleatório do sem ser através de uma operação, tá? Então, a gente vai ter este componente, mas é dentro de uma operação de da Lap. Então, vai ter uma aba lá de Lápic documento, né? Então, vai ter ali eh asset também a mesma coisa, né? A gente tem eh asset reside, né? dentro de uma operação de empréstimo. Então eu vou ter um componente que vai pegar de lápis, mas eu não preciso de uma de um de uma área dentro do portal de operação que é o digita a placa do carro, né? Eh, e traga o veículo com todas as informações sobre ela. Então, a gente não tem use case hoje para esse cenário. Então, a gente não precisaria fazer isso hoje. A mesma coisa documento, sabe? Ah, eu quero encontrar um documento XPTO na Creditas, né? de alguma de algum cliente assim, a gente não tem também us case para isso, tá?  
   
 

### 00:44:26

   
**Aurelio Saraiva:** Se eu precisar de case, geralmente eu vou dentro de person ou vou dentro de uma operação, tá? Então, só para que pra gente limitar que eu acho que talvez não precise a gente avançar, tá?  
**Eduardo Maçan:** Oh.  
**Aurelio Saraiva:** Com esses dois para mim é só long são os mais importantes aí pra gente ter, tá?  
**Tulio Coelho Lemos Freitas:** dizer nessa tela aqui que se a gente fizer essas duas abas aqui, tá? Tá OK. É isso.  
**Aurelio Saraiva:** já tá OK, porque eh essas reformações elas residem dentro da proposta, né, nesse momento, né, ela reside fora, dá para pesquisar, dá, mas a gente não tem que us para para esse tipo de de tela, sabe, de acessar essa informação separada,  
**Tulio Coelho Lemos Freitas:** Não, então,  
**Aurelio Saraiva:** né?  
**Tulio Coelho Lemos Freitas:** então na verdade,  
**Eduardo Maçan:** Mas eu imagino que eles possam não,  
**Tulio Coelho Lemos Freitas:** na Ah, vai  
**Eduardo Maçan:** eu falei, imagino que eles possam aparecer. Concordo com Aurélio que a gente não precisa priorizar para agora, mas assim,  
**Tulio Coelho Lemos Freitas:** lá.  
**Eduardo Maçan:** eu imagino que eles possam aparecer porque a gente vai ter informações não necessariamente ligadas a uma LAP, né?  
   
 

### 00:45:20

   
**Eduardo Maçan:** E aí, sei lá, LGPD, etc. Talvez a gente tenha que em algum momento verificar tudo que a gente sabe sobre um determinada pessoa. E eu não sei, aí de repente um veículo tem uma dado de propriedade, só que aquela pessoa não é nosso cliente. Eh,  
**Aurelio Saraiva:** Uhum.  
**Eduardo Maçan:** sabe?  
**Aurelio Saraiva:** Não, não.  
**Eduardo Maçan:** Pode ter alguns casos  
**Aurelio Saraiva:** Eu acho que eu acho que assim vai ter vai ter, tá? Eu assim, o ponto é, nesse momento a gente não tem esse esses uso e case, tá? Então eu acho que não vale a pena a gente antecipar,  
**Eduardo Maçan:** Exato.  
**Aurelio Saraiva:** né? Eh, sem a gente saber onde a gente vai usar, né? E aí  
**Tulio Coelho Lemos Freitas:** Então, então isso significa que eh essa V2 aqui morreu.  
**Aurelio Saraiva:** eh  
**Tulio Coelho Lemos Freitas:** Tipo, pelo menos por enquanto, não existe isso. A gente não vai fazer nada do que tá aqui. A gente só vai entregar o que tá  
**Aurelio Saraiva:** é que na verdade é que a V2 aí seria as coisas que vão dentro da lap,  
   
 

### 00:46:02

   
**Tulio Coelho Lemos Freitas:** eh  
**Aurelio Saraiva:** né? eh, ou seja, que vão ficar responsável de cada time, né, assim, não é,  
**Tulio Coelho Lemos Freitas:** pera  
**Aurelio Saraiva:** não é que morreu, tá? Eh,  
**Tulio Coelho Lemos Freitas:** aí.  
**Aurelio Saraiva:** uma vez que eu tenho a estrutura básica da visualização, né, os próprios times vão, por conta própria, eles vão evoluir, né? Ah, o time precisa colocar ali o parâmetro do cálculo, gente. O próprio time lá de alto oeste que tá lá fazendo, vai lá e coloca esses campo e exibe, ele, sabe? Não tem que abrir, pedir para CJ superiorizar e esse tipo de coisa, né? Já tem a estrutura pronta. Então, eh, a partir do momento que vocês entregarem a estrutura básica da da Long Application, tá? Eh, o restante eles vão eles vão eh vai ser evoluído eh de forma orgânica, conforme a necessidade. Vai  
**Tulio Coelho Lemos Freitas:** Tá? Então, a V1, a V1 é a nossa responsabilidade.  
**Aurelio Saraiva:** aparecer  
**Tulio Coelho Lemos Freitas:** Aí essa V2 não é que ela deixe de existir, é a V2 ela passa a ser responsabilidade das próprias  
   
 

### 00:46:57

   
**Aurelio Saraiva:** isso. Assim,  
**Tulio Coelho Lemos Freitas:** B.  
**Aurelio Saraiva:** o que o que pode acontecer para C to é eh surgir alguma alguma necessidade pontual em alguma frente aqui, tá? Por exemplo, cara, o time de o time bastante sobrecarregado dentro do core component é user e assets, tá? Eh, então, eh,  
**Tulio Coelho Lemos Freitas:** M.  
**Aurelio Saraiva:** para eles fazer todos os componentes lá, mais uma enferm de beof, talvez fique sobrecarregado. Então, talvez, eh, acabe surgindo, olha, será que esse título consegue fazer a parte de vistoria do veículo dentro do do da long?  
**Tulio Coelho Lemos Freitas:** Угу.  
**Aurelio Saraiva:** Então, beleza. E talvez a gente priorize, né? pontualmente, olha, fazer a vistoria de veículo então aplication não significa que eu vou priorizar tudo isso aqui. Eu vou priorizar somente aquilo que é necessário para alguma necessidade de de um time, né? Não sei, eu tô tô chutando aqui a a ideia, tá? Mas para mim deveria surgir esse tipo de coisa, tá? E não vocês estir priorizando várias coisas dentro de  
   
 

### 00:47:51

   
**Tulio Coelho Lemos Freitas:** Угуm.  
**Aurelio Saraiva:** Lápis.  
**Andre Da Silva Cardoso:** Só uma adição de informação, eh, tem uma coisa que eu acho que é importante a gente pensar e colocar na nessa tela ou nessa parte mais paraa frente, que é a parte de permissionamento e perfis, que nesse primeiro momento não tá super bem definido, tá? Tá? Eu acho que é uma coisa que a gente sim tem que pensar e colocar de uma forma que seja clara e fácil de implementação para todo mundo, porque tem muito ainda tem aquele a gente usou Aurélio, aquela sua parte de permissionamento, que a gente fazia o P request e tudo mais. Aquilo ali talvez seja complexo demais para todo mundo implementar nesse portal. Então, se a gente conseguisse abstrair de alguma forma para para para quem usa, né, seria interessante. E sobre o carterização maçã, acho excelente um ponto, mas é uma ideia que precisa discutir, ser discutida com uma certa antecipação. Por quê? Porque tem que conversar com a Zorra, tem que ver. Hoje em dia não tem ninguém responsável pela Zorra, é uma consultoria, foi o Mocilin que fez a maior parte do desenvolvimento. Não tô dizendo que a gente não faria, claro, muito pelo contrário, eu só tô falando que a gente gastaria um tempinho até conseguir engatilhar, entendeu?  
   
 

### 00:49:08

   
**Aurelio Saraiva:** É, e já já passo a palavra rapidinho, Gabi. Só responder só a parte da da carterização. Eh, eu acho que assim, a carterização, eu até entendo o negócio lá, por exemplo, do Renato, né? Eh, mas a gente tem que avaliar eh aquilo que faz sentido a gente fazer migração. Por exemplo, eu não não faz sentido a gente fazer eh migração da carterização de autoet atual, sendo que o meu nosso objetivo é descontar o o produto atual, eu tenho que migrar pro novo, tá? Então, eh, eu teria que olhar para para para frentes, né, que talvez faça, que vai demorar mais tempo para a gente fazer imigração. Então, talvez eles precisam focar aqui, tá?  
**Eduardo Maçan:** Yeah.  
**Aurelio Saraiva:** Que aí entra o meu outro ponto que é sobre eh, cara, qual que é o objetivo desse jeito? Sabe eh que foi o ponto que a Gabi trouxe lá no começo, né, cara? assim, para mim é assim, eh, beleza, a gente falou da Lap, priorização, tudo mais daqui, mas gente, o objetivo sujeitoso é garantir que a gente não tem ferramenta fragmentada dentro acreditas de backoffice, sabe?  
   
 

### 00:50:17

   
**Aurelio Saraiva:** A gente tem um monte de ferramentas espalhadas, service, Greencare, eh, ID auto, de home. A gente tem plataforma lá na parte de de liberação de cartão, tá? a liberação de de saldo de cartão que tá lá na eh eu acho que não tá nem mapeado dentro do estrutura. Aqui eu tenho um monte de ferramenta, eu tenho OGM funcionando por fora, né? Ou seja, a gente tem que garantir que tá todo mundo acessando um único local, portal de operação, sabe? Usando.  
**Andre Da Silva Cardoso:** Mhm.  
**Aurelio Saraiva:** Esse para mim o objetivo principal aqui, tá? Segundo, tá? A gente tem um monte de ferramentas paralelas, né? Que é pipefi, sabe? A gente tem Pfi, a gente tem Zorrodesk, a gente tem Zorro CRM. Eh, até então a gente tinha seis forces,  
**Andre Da Silva Cardoso:** RM.  
**Aurelio Saraiva:** mas a gente objetivo do time também matamos o seis force, ou seja, a gente tem hitols também, tá? Ou seja, tem um monte de ferramentas aí também de backofice espalhada que não necessariamente foram construídas pela gente, mas são satélites criados para ao longo dos anos de acreditos.  
   
 

### 00:51:22

   
**Aurelio Saraiva:** Gente, para mim o CJ é ter que olhar para essas ferramentas e ver como é que eu mato essas ferramentas. aqui para reduzir a complexidade de todas essas ferramentas, tá? Então esse é o objetivo de sujeitos,  
**Andre Da Silva Cardoso:** Sim,  
**Aurelio Saraiva:** sabe?  
**Andre Da Silva Cardoso:** de acordo. É o que quando a gente começou a fazer, quando eu tava no time de Altofim, a gente fez um negócio da carteirização dos CRM, tinha uma uma ideia de que no futuro se desenvolvesse uma solução de caracterização da Creditas para não ter que usar uma solução externa que era tão limitada quanto Zor CRM, mas com a com a reorganização e fica muito complicado também desenvolver isso, entendeu?  
**Aurelio Saraiva:** Gabi.  
**Gabriela Marques:** Não. rapidinho, só pra gente fechar aqui próximos passos e tudo mais e ver se estamos todos na mesma página. Então eu acho que assim, para um primeiro momento, a gente segue com aquela entrega da V1 que a gente havia combinado dentro do portal de operações. Aí Túlio, eu acho que nesse meio, nesse meio tempo, a gente tem que chamar a Nati e a Tati para poder fazer um alinhamento  
**Tulio Coelho Lemos Freitas:** M.  
**Gabriela Marques:** de expectativas sobre como vai funcionar as construções dentro do portal de operações.  
   
 

### 00:52:34

   
**Tulio Coelho Lemos Freitas:** Угу.  
**Gabriela Marques:** Nós aqui de CJ to não vamos ser responsáveis pelas personalizações que eles querem fazer. Nós vamos disponibilizar o que precisa ser disponibilizado em termos de informações e tudo mais. E eles constróem as visualizações que eles acharem melhor ali para cada necessidade de cada um dos produtos. Então, acho que vale a gente puxar as duas junto com design e junto com tec pra gente poder fazer esse esse alinhamento. Aí como um próximo passo, eu acho que talvez a gente tenha dois caminhos. Eu acho que tem um caminho que é de olhar pros outros componentes, porque hoje a gente tá falando aqui de de application. a gente tem eh documents persons. Aí o Aurélio já deu a letra que ele acha que documents e asset não vale a pena a gente trazer porque não temos caso de uso. Então aí sobra a sobra só person, né?  
**Tulio Coelho Lemos Freitas:** Sobrou  
**Eduardo Maçan:** Вот.  
**Gabriela Marques:** Sobrou nada.  
**Aurelio Saraiva:** É Pcel já tem Pcel já tem já tá com time dele.  
**Tulio Coelho Lemos Freitas:** nada.  
**Gabriela Marques:** Então pronto. Então tudo bem. Então acho que mais aí que túlio investigar para ver se realmente não tem nenhum caso de uso que a gente precisa incorporar esses outros dois esses dois outros dois componentes aqui. E aí pra gente conseguir ter clareza sobre qual vai ser a nossa próxima entrega, eu acho que o que a gente vai ter que fazer aqui é um estudo profundo em relação a backoffice, trabalho do backoffice, ferramentas que são utilizadas, cara.  
   
 

### 00:54:12

   
**Gabriela Marques:** mergulhar nesse mundo de backoffice, nesse mundo de operação, para entender como que a gente reduz essa complexidade, centraliza cada vez mais tudo dentro do portal. E aí a gente talvez tenha que criar uma visão como como vai ter que ser hoje, que é uma visão que ela é humana. Nós temos pessoas trabalhando e no curto prazo a gente não vai tirar essa galera daqui. como que vai ser essa visão em longo prazo,  
**Andre Da Silva Cardoso:** Mhm.  
**Gabriela Marques:** que aí é uma visão que não necessariamente a gente vai ter um fronte, eu não vou ter um monte de pessoas de backoffice trabalhando, a gente vai ter uma coisa talvez mais agêntica num futuro,  
**Tulio Coelho Lemos Freitas:** Eu  
**Gabriela Marques:** mas é importante a gente colocar essa bola no chão de que até a gente chegar lá, é, minimalmente alguém vai ter que estar trabalhando dentro dessa ferramenta. Eu acho difícil a gente não construir alguma coisa pros times eh interagirem aqui.  
**Andre Da Silva Cardoso:** Sì.  
**Tulio Coelho Lemos Freitas:** concordo. gênero número grau. Eh, o ponto é que talvez não eh isso não esteja 100% alinhado. Então, assim, o ponto que o Aurel trouxe, cara, esse J é pra gente não ser mais ser muito fragmentado e a gente centralizar num lugar só e etc.  
   
 

### 00:55:33

   
**Tulio Coelho Lemos Freitas:** Concordo, mas parece que em algum momento isso se perdeu eh nas nossas discussões. A gente tirou sales force e aí a parece que a gente entrou num num ficou meia deriva no mar, mas se realmente for isso, concorda. Aí é fazer de novo aquele mapeamento mais geral de todas as ferramentas para que a gente tenha  
**Andre Da Silva Cardoso:** Ja.  
**Tulio Coelho Lemos Freitas:** um plano de de migração. É, o ponto é que se se isso realmente for o objetivo, a gente tiver todo mundo no mesmo barco, a gente precisa levar essa visão pros stakeholders. Eh, exemplo, Renato, exemplo Forcano, eh, porque acho que a expectativa deles para com CJ Tools não é essa, ou não me parece ser essa pelas discussões que a gente teve. Acho que maçã tava em todas aí e acho que deve concordar comigo. Então, a gente precisa traduzir isso de uma forma que eles também estejam comprados na decisão. E aí eh não sei o quão fácil vai ser,  
**Eduardo Maçan:** Eu  
**Tulio Coelho Lemos Freitas:** mas a gente tem que sair do outro lado eh o quanto antes,  
**Eduardo Maçan:** eu tô rindo, Tú,  
**Tulio Coelho Lemos Freitas:** né?  
   
 

### 00:56:34

   
**Eduardo Maçan:** porque eu tava formulando aqui a minha o que eu ia falar, eu ia ia começar com eu discordo de você, mas eu discordo de você Mas eu discordo de você em um ponto só, só a questão do estarmos a deriva, porque assim, eh, a gente precisa, eh, a gente sempre pensou em customer journos como um framework de componentes pra gente fazer essa essas ferramentas que centralizariam e diminuiriam essa fragmentação. Então, assim, para mim, isso que a gente está fazendo aqui sempre foi parte do escopo. E a o que eu acho que que a gente meio que a gente,  
**Andre Da Silva Cardoso:** Sì.  
**Eduardo Maçan:** óbvio, a gente parou de olhar pras ferramentas porque agora a gente precisa realmente subir a base aqui, a o baseline dessa desses componentes básicos que a gente que a gente precisa ter. Eh, mas aí o outro ponto eu concordo plenamente. Eu acho que existe uma expectativa de que eh o Renato colocou dessa da seguinte maneira: "O que vocês estão produzindo, esses admins desses componentes básicos não atendem o a operação, o dia a dia da operação. O que atenderia o dia a dia da operação é uma ferramenta de workflow, tipo um zorro da vida. Então o meu receio é que esse essa essa expectativa de que a  
   
 

### 00:57:51

   
**Andre Da Silva Cardoso:** K.  
**Eduardo Maçan:** operação vai ter um lugar na nova arquitetura em que ela consiga atuar de maneira mais simples, mais rodimentar, talvez, OK? Mas que ela consiga atuar eh como ela atuava na na anterior, se torne um empecílio pra gente colocar nova arquitetura no ar.  
**Tulio Coelho Lemos Freitas:** เฮ  
**Eduardo Maçan:** Tipo, ah, a gente não tem como operação fazer um transbordo para um humano de um lead que não sei o que, não sei o quê. Ah, então não dá pra gente escalar isso para novos case em auto equity.  
**Tulio Coelho Lemos Freitas:** เ  
**Eduardo Maçan:** Cara, se a gente chegar nesse ponto, a gente ferrou. Então, acho que a esse é um é um dos próximos passos, esse para mim, do entendimento que a Gabi tava falando ali com o pessoal de operações e tal, é um dos mais importantes. Então, acho que eu discordei parcialmente do que você disse, né? Yeah.  
**Aurelio Saraiva:** É,  
**Andre Da Silva Cardoso:** Sim.  
**Aurelio Saraiva:** e eu posso termino que fazer um dever de casa aí também com com o Ricardo pessoal, porque assim, gente, eh eh eu posso eu posso apostar o meu salário do ano inteiro aqui, assim, que é tecnicamente impossível, tá?  
   
 

### 00:58:59

   
**Aurelio Saraiva:** Eh, pelo menos em dois anos a gente falar que a gente não vai ter ferramenta de backoffice, tá? É assim, é impossível. É impossível, tá? Por quê? Eh, assim, eu preciso de alguém atender no telefone. Alguém vai atender. Eu não vou botar IA para atender todo. Essa pessoa, ela vai ter que visualizar.  
**Tulio Coelho Lemos Freitas:** He.  
**Aurelio Saraiva:** Ela não pode perguntar só para um chat, né, por ali assim e eu trazer um monte de informação cuspida na numa mensagem de chat, né, sobre a informação do cliente, como é que ela edita a informação, como é que ela opera. Não tem, né? Eh, a nossa operação, ela vai demorar muito para para beleza, eu posso ter uma parte de operação trabalhando com com IA, né, ali. Mas assim, eu não consigo fazer isso, né, assim, não tem como a gente colocar uma operação de plash, eh,  
**Tulio Coelho Lemos Freitas:** He.  
**Aurelio Saraiva:** uma operação que a gente tem hoje na empresa 100%, né, com com IA hoje, sabe? A gente eh a gente precisa evoluir muito nesse sentido aí, tá?  
   
 

### 00:59:59

   
**Aurelio Saraiva:** Eu ainda vou ter com Verzone, sabe? Eu ainda tenho verzone que eu preciso de pessoas manualmente analisando o documento do cliente, sabe? Porque eu não vou descartar e assim o negócio não vai querer descartar o cliente porque a gente não vai fazer zone. Então eu vou ter que ter uma ferramenta que exiba o cliente e o botão de aprovar. Posso automatizar boa parte se colar? Posso, posso automatizar, mas ainda vou ter gente com nessas operações, sabe? Então assim, a gente tem muita coisa para para fazer em termos de de becofice aí para eh que a gente precisa pode ser que mude daqui algum alguns anos, mas nos próximos dois anos, gente, acredite da forma como ela tá estruturada, a gente não consegue sair do backoffice eh atualmente, tá? Então, só para pra gente aceitar as expectativas aqui, mas eu vou também puxar essa conversa também com eh com o Ricardo, tá? Uma coisa é a gente habilitar e começar a liberar novos recursos,  
**Tulio Coelho Lemos Freitas:** เ  
**Aurelio Saraiva:** outra coisa é a gente falar que a gente não vai ter mais backoffice e a gente deixar de lado esse todo esse processo, porque a gente vai precisar ainda ainda assim,  
   
 

### 01:01:06

   
**Andre Da Silva Cardoso:** Não,  
**Aurelio Saraiva:** tá?  
**Andre Da Silva Cardoso:** em defesa dele,  
**Aurelio Saraiva:** E o outro ponto  
**Andre Da Silva Cardoso:** não era exatamente isso que ele falou. Pera aí, a gente tá falando do Eu confundi Renato com Ricardo,  
**Aurelio Saraiva:** é isso,  
**Andre Da Silva Cardoso:** perdão.  
**Aurelio Saraiva:** recado. Eh, e aí, eh,  
**Andre Da Silva Cardoso:** Continua.  
**Aurelio Saraiva:** o outro ponto é que na minha visão, tá, ferramentas de backoffice, tá? Mesmo que eu esteja falando de, ah, para mim não é jeito também quem vai fazer isso aí, tá? Porque assim,  
**Tulio Coelho Lemos Freitas:** เ  
**Aurelio Saraiva:** não é não é esse jeito outro para mim é continua sendo os squads responsável por isso, porque eh se conectar nos componentes de plataforma não tem eh eh é um MCP plugado num serviço, que eu vou plugar isso dentro de uma estrutura de chat, sabe?  
**Andre Da Silva Cardoso:** Exatamente.  
**Aurelio Saraiva:** Não tem o que não tem o que CT desenvolver,  
**Andre Da Silva Cardoso:** Eu falei  
**Aurelio Saraiva:** sabe?  
**Andre Da Silva Cardoso:** isso.  
**Aurelio Saraiva:** No máximo para mim, o CT vai criar o que vocês estão criando ali, que é o chatzinho ali com perguntas, né?  
   
 

### 01:01:58

   
**Aurelio Saraiva:** para perguntar agora o que tá rolando por baixo ali assim, quais que oponente tá conectado, é responsabilidade de cada contexto, não tem o que vocês desenvolverem aí, tá?  
**Andre Da Silva Cardoso:** Ah, inclusive a gente conversou  
**Aurelio Saraiva:** Então assim, para mim, para mim você, para mim vocês não tem roap de de EA,  
**Andre Da Silva Cardoso:** isso.  
**Aurelio Saraiva:** pelo menos, pelo menos não. Olhando nossa estrutura atual, eu não vejo, por exemplo, vocês atuando em alguma coisa nesse sentido. para mim é delegar isso pro restante dos times.  
**Andre Da Silva Cardoso:** Sim. Nesse sentido, Aurélio,  
**Tulio Coelho Lemos Freitas:** Concordo.  
**Andre Da Silva Cardoso:** eu falei justamente isso. A gente fez uma reunião e eu comentei que a gente podia, deveria pensar em colocar no Q2 a priorização do, vai lá, maçã, deveria começar a pensar no Q2, a priorização dos MCPs relativos à sua entregas. Só que aí aí o Eduardo Costa me trouxe a visão de que a o open API da galera ainda tá muito crua. Então é uma sequência. Primeiro tem que melhorar a API, documentar melhor a PI para depois desenvolver o MCP, porque se a gente fizer isso, a gente vai entregar um MCP que não vai não vai conseguir interpretar  
   
 

### 01:02:56

   
**Aurelio Saraiva:** É, não. E assim, e mesmo e mesmo que eh, cara, mesmo que a gente tem esteja ali, cara,  
**Andre Da Silva Cardoso:** nada.  
**Aurelio Saraiva:** é responsabilidade do time, daquele componente criar o MCP. Não faz sentido vocês criarem. Por quê? Porque se vocês criarem um MCP e plugar ali sem de viran análise, cara, a gente vai expor uma vazamento de dados gigantesco,  
**Andre Da Silva Cardoso:** Sim, vai dar uma cagada muito grande,  
**Aurelio Saraiva:** porque eh vai ter sido consumido.  
**Andre Da Silva Cardoso:** cara. Eu eu preciso ir também.  
**Aurelio Saraiva:** Aí eu plugo,  
**Andre Da Silva Cardoso:** Perdão,  
**Aurelio Saraiva:** eh, aí eu plugo o MCP no chat aberto da no site do  
**Andre Da Silva Cardoso:** mas não tiro que tiro no pé do Silda.  
**Aurelio Saraiva:** cliente.  
**Andre Da Silva Cardoso:** Não. E operação, cara, uma pessoa se não tiver permissionamento bom ainda,  
**Tulio Coelho Lemos Freitas:** Ah,  
**Andre Da Silva Cardoso:** a pessoa entra, mete lá umas perguntas, faz umas cagadas e aí como é que a gente resolve isso?  
**Aurelio Saraiva:** Sim.  
**Andre Da Silva Cardoso:** Mas beleza, a gente vai conversando. Vamos.  
**Tulio Coelho Lemos Freitas:** gente,  
**Andre Da Silva Cardoso:** Eu acho que esse fã claro.  
**Tulio Coelho Lemos Freitas:** gente, eh,  
**Aurelio Saraiva:** Beleza.  
**Tulio Coelho Lemos Freitas:** 20 segundos pra gente finalizar que todo mundo acho que tem que ir. Eu tô atrasado para uma reunião que eu sou o líder dela, tem 10 minutos.  
**Aurelio Saraiva:** Eu preciso banheiro.  
   
 

### A transcrição foi encerrada após 01:04:20

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
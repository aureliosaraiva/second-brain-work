# ð Anotações  

 2 de set. de 2025

## High Level Architecture - 2nd session - watch video before session

Convidados [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Ann Williams](mailto:ann.williams@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ana Lucia](mailto:ana.lucia@creditas.com) [Sergio Furio](mailto:sergio@creditas.com) [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Pedro Freitas](mailto:pedro.freitas@creditas.com.br) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [~~Cadu Shintani~~](mailto:carlos.shintani@creditas.com.br)

Anexos [High Level Architecture - 2nd session - watch video before session](https://www.google.com/calendar/event?eid=bDY3a2ZjNWFnZTBnZWkwY2VuNW03YTZkNTggYW5uLndpbGxpYW1zQGNyZWRpdGFzLmNvbS5icg) 

Registros da reunião [Transcrição](?tab=t.9swyeyoysiq5) 

  

### Resumo

Thiago Goncalves liderou uma discussão abrangente sobre a reestruturação da arquitetura e do produto, propondo que a empresa comece com um diagrama genérico de originação de crédito focado em um produto simplificado e que standardize as abordagens para evitar avanços reativos, destacando a necessidade de um orquestrador único e um design unificado para as BUs. Ele apresentou uma jornada de exemplo de crédito, abordando desafios atuais como a complexidade e duplicação de funcionalidades, e analisou lições aprendidas de projetos anteriores, enfatizando a importância de extrair funcionalidades existentes em vez de construir do zero. Thiago Goncalves e Aurelio Saraiva concordaram que a arquitetura deve equilibrar o cenário ideal com a realidade das BUs, com Thiago Goncalves sugerindo um plano de ação focado em um backlog e roadmap compartilhados, além de introduzir o componente "Person" para centralizar e gerenciar dados do cliente de forma confiável, discutindo os desafios e oportunidades de sua adoção.

### Detalhes

  - **Reestruturação da Arquitetura e Produto** Thiago Goncalves discutiu a necessidade de reestruturação da arquitetura e do produto, propondo que se comece com um diagrama genérico de originação de crédito, focando em um produto simplificado. Ele enfatizou a importância de padronizar as abordagens e evoluir intencionalmente a arquitetura para evitar avanços ocasionais e reativos. Thiago Goncalves também mencionou que a estrutura ideal deveria ter um único orquestrador e um design unificado para as BUs, mas que essa discussão ainda não está consolidada ([00:04:08](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.wef9jp5pviuu)).
  - **Jornada do Cliente e Componentes de Crédito** Thiago Goncalves apresentou uma jornada de exemplo de crédito, que inclui pré-qualificação, simulação, análise de crédito, proposta e formalização, destacando que a BU é responsável por orquestrar esse fluxo ponta a ponta. Ele explicou que o "application" representa a operação completa e que a BU interage com componentes especializados em cada etapa ([00:05:14](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.ed2nggl3mes1)). Componentes como "Decision" (para decisões baseadas em políticas) e "Pricing" (para geração de planos de parcelas) foram destacados como centrais na jornada ([00:06:27](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.8bwj26kysr4q)).
  - **Desafios Atuais da Arquitetura** Thiago Goncalves expressou frustração com a complexidade e a desorganização da arquitetura atual, apontando que existem "camadas para limpar o lixo" e que, idealmente, muitos processos deveriam ser unificados ([00:04:08](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.wef9jp5pviuu)). Ele criticou a duplicação de funcionalidades e a falta de um plano claro para a evolução da arquitetura ([00:13:54](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.gofamnifkadl)) ([00:16:48](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.pi1oca7wfscs)). Thiago Goncalves também mencionou que a equipe de consignado simplificou seus processos, saindo de 40 para poucos componentes ([00:08:49](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.6fue5sr8zf7p)).
  - **Lições Aprendidas de Projetos Anteriores** Thiago Goncalves analisou projetos passados, como o de 2018, que falharam devido a uma visão muito "clean" e isolada da arquitetura, desconectada da realidade das BUs ([00:19:08](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.juygew40itt6)). Ele destacou que o sucesso veio da extração de funcionalidades já existentes e funcionais, como nos casos de "pricing" e "risk analysis", em vez de tentar construir do zero ([00:22:01](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.h1nk838uatjk)). A equipe agora busca soluções que abarquem a forma como as BUs funcionam atualmente, em vez de idealizar e depois tentar integrar ([00:23:09](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.scu361s27i4i)).
  - **Visão de Arquitetura "To Be"** Thiago Goncalves propôs a criação de uma visão de arquitetura "to be" (como deveria ser) que seja independente de BU, focando na jornada do cliente ([00:19:08](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.juygew40itt6)). Ele enfatizou que essa visão deve ser um fluxo de preferência para otimizar os recursos existentes ([00:11:07](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.255yzim5f5ng)). A equipe busca frameworks semelhantes entre os produtos e uma arquitetura de referência para a "originação na Creditas", que deve ser o modelo a ser seguido ([00:24:21](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.tm9ybgbe896m)).
  - **Equilíbrio entre Cenário Ideal e Realidade da BU** Thiago Goncalves e Aurelio Saraiva concordaram que a arquitetura deve ser uma mescla entre o cenário ideal e a forma como a BU funciona, buscando equilibrar os dois lados. Thiago Goncalves ressaltou a importância da colaboração entre os times de plataforma e as BUs para que a arquitetura funcione, citando o exemplo de Aurelio Saraiva dedicando tempo para entender a arquitetura de consignado ([00:25:16](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.fayqthr4mefc)).
  - **Plano de Ação para a Evolução da Arquitetura** Thiago Goncalves ressaltou a necessidade de concordar com um backlog e um roadmap para os avanços arquitetônicos, compartilhando-o com as BUs para priorização ([00:26:30](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.fkzyarz9lkzn)). Ele também mencionou a importância de não "esquecer" iniciativas e de não deixar projetos parados, destacando a necessidade de tomar decisões mais assertivas para evitar perdas de tempo e energia ([00:29:09](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.ur8vgvhhuhw0)). A sugestão é focar 100% dos esforços em arrumar a arquitetura, mesmo que o produto fique parado temporariamente ([00:32:03](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.jddd3isjwmh9)).
  - **Centralização de Dados e o Componente "Person"** Thiago Goncalves apresentou o componente "Person" como o concentrador de dados de conta do cliente, com o objetivo de centralizar informações e evitar que as BUs persistam esses dados separadamente ([00:39:50](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.6gh12a1spt4x)). Ele explicou que o "Person" terá dados verificados e dados brutos, e que a ideia é coletar informações no início da jornada sem se preocupar com validação, mas evoluindo para um ambiente "verified" quando o cliente se autentica ([00:39:50](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.6gh12a1spt4x)).
  - **Evolução e Confiabilidade dos Dados no "Person"** Thiago Goncalves detalhou a evolução dos dados no "Person", desde a simples recepção até a validação por políticas e biometria, aumentando a confiança nas informações ([00:46:08](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.mwdatdm7692f)). Ele explicou que o "Person" visa ser a fonte de dados cadastrais, e que as áreas devem consumir e parar de salvar dados localmente para garantir a atualização e a segurança das informações ([00:47:15](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.m655caqsjgn8)). A alteração de dados verificados só será permitida por pessoas autenticadas ou consultores com permissão, para evitar "sujeira" nos dados ([00:44:01](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.qgh5wy3p5ltn)) ([00:52:58](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.lnnrv43w1582)).
  - **Desafios na Adoção do "Person"** Thiago Goncalves reconheceu que a adoção do "Person" pelas BUs implica refatorar o que já existe e desacoplar sistemas, o que é um trabalho significativo ([00:49:35](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.b8i64whdovs3)). Ele também destacou que a centralização dos dados no "Person" muda os processos operacionais, exigindo que a edição de dados seja feita de forma controlada para garantir a confiabilidade das informações ([00:50:53](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.4su6ax5qcb2f)). A nova arquitetura contempla verificações para assegurar que os dados sejam sempre os mais confiáveis possíveis.
  - **Integração e Gestão de Acesso a Dados** Thiago Goncalves e Aurelio Saraiva discutiram a unificação da interação do usuário com os dados do cliente por meio do "backoffice de Person", que substituirá os MDOs específicos das BUs ([00:51:52](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.mc4ttxiuilg3)). A ideia é centralizar a consulta de dados pessoais usando um ID único, permitindo uma gestão de acesso mais eficiente e evitando o compartilhamento desnecessário de informações sensíveis dos clientes ([00:55:47](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.ips3xiy4arxe)).
  - **Desacoplamento de MDOs e Estratégia de Migração** Thiago Gonçalves discutiu a dificuldade de controlar informações dispersas e a necessidade de desacoplar os MDOs da jornada, visando uma orquestração independente de ações operacionais ([00:59:34](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.crws5s8mkk1v)). Ele ressaltou que a implementação do "person" não deve ser isolada, mas parte de uma redefinição completa da visão arquitetônica, preferindo não implementar o "person" sem uma visão abrangente ([01:00:55](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.v3j3x51uu705)).
  - **Tratamento de Dados Históricos e Verificação** Thiago Gonçalves abordou a migração de dados históricos para um ambiente onde todo o dado estará dentro da partição, entrando sem validação inicial. Ele também explicou a estratégia de verificação de dados, onde dados de portfólio são considerados mais confiáveis e clientes existentes terão seus dados forçosamente verificados, mesmo que historicamente haja documentos obsoletos ([01:03:30](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.6wrup2dask9i)).
  - **Validação e Atualização de Dados de Clientes** Thiago Gonçalves destacou que cada campo de dados terá uma regra específica de validação, exemplificando com CPF e nomes que podem divergir da Receita Federal, o que deveria travar o processo para correção. Ele enfatizou que o campo de contato, por ter validade, precisa ser constantemente atualizado e que a gestão centralizada dos dados de pessoas pela equipe responsável simplificará o consumo para outras aplicações ([01:06:06](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.thupc6hftyvc)).
  - **Oportunidades do Cadastro Único Creditas** Thiago Gonçalves explicou que a estratégia visa entender as principais dores dos usuários com os dados de cadastro para que o produto oferecido seja realmente um diferencial. Ele mencionou que um dado verificado na Receita Federal, por exemplo, permitiria etapas de segurança como biometria, trazendo oportunidades para jornadas como o "auto complited" e "returning" ([01:07:16](https://docs.google.com/document/d/1Oo3k8qTCt71vgjkp07v8sxKmJXBqM92OYt6InOJhZb4/edit?ouid=108913238464406425154#heading=h.wxutxfsbj8fn)).

### Próximas etapas sugeridas

  - Thiago Goncalves vai compartilhar o documento inicial com os participantes.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=hd70JtaALnxAqvR1oMecDxIVOAIIigIgABgDCA&detailid=unspecified)

# ð Transcrição  

 2 de set. de 2025

## High Level Architecture - 2nd session - watch video before session - Transcrição

### 00:00:00

   
**Thiago Goncalves:** Eu acho que uma das coisas que que aqui é que seira criaria no produto criaria como comado. Não é mentira. Eu acho que está errado o consignado, não acho que está feio, porque se estivesse bem, teria um cliente direitinho, teria um aplication, teria um crédito, teria uma estruturação, uma reestruturação, teria um monte de coisas que não estão pensadas. umínio feito em tr meses modelo startup bom ainda tem coisas muito robustas coisas muito mais legais para fazer masal não está assim está bonitinho e claro quando vamos a criar essa essa visão do que querer originar um crédito eh no alto nível a minha primeira aposta seria aquele diagrama genérico é de como a gente faz uma uma imaginação. começaria por ali e um produto simplificado, claro, se for começar do zero, teria aquela estrutura básica. Acho que a intenção é justamente a gente olhar o que a gente faz de comum em todas essas diferentes faces que a gente tem e como é que a gente se alinha para fazer isso, né, de uma maneira mais eh mais uniforme e através de uma evolução intencional da nossa arquitetura que a gente eu entendo que olhando pro pro como a gente tá Eh, a gente teve avanços, mas foram mais ocasionais e reativos.  
   
 

### 00:01:44

   
**Thiago Goncalves:** É, ah, pode não sei se ajuda pr pra agenda de reestruturação. Pode comentar isso. Tem um ponto que a gente trouxe que é um pouco de uma jornada de exemplo de estruturação e como esses componentes se relacionam. Até pra gente tirar um pouco essa questão, ah, a gente vai reconstruir tudo para fazer reestruturação pra gente exemplificar que não, que tem esses reúos. Mas acho que vale a gente abrir aqui. De repente eu compartilho com você para você ficar. Tô a gente manda aí o link. Não, pode ser porque assim está falando de uma tá partindo de uma visão generalista. Manda a gente vai ter consequências e relacionamentos essa visão mais específica com a visão generalista. Visão generalista. Qual é? Sabe visão generalista. Então é essa do do da originação ali que é quer que eu ponho aqui a gente focou a gente focou na jornada de originação nessa apresentação. Essa não originação na originação é essa aqui não. Essa deition é isso aí. Isso como originação funcionaria e tipo dá um zoom.  
   
 

### 00:02:57

   
**Thiago Goncalves:** E aí o o que acontece, né? Criado criado zeros fosse criado zero hoje para jornal deação. Seria isso? Seria isso? E só aquele negócio que eu falar para vocês, não, ele tem contexto aqui para mim não faz sentido esse contexto, ele é um agrupamento só, certo? Porque assim, você pode ter sim documentos e assets separados de application ali ele referencia esse é que por para simplificar teria setinhas de quase todos para cada mandou. Eu vou abrir aqui o application, na verdade é a representação de uma operação que tá em andamento. Perfeito. Isso tá tá super entendido. Isso na verdade que a evolução de um le a evolução de um le, ou seja, o conceito na verdade que um le não é mais do que um application. uma application que tem completa, que tem um monte de coisas lá se abre o aplication, se abre o link, exatamente o mesmo. Só que a gente cria uma bagunça do c\*\*\*\*\*\* porque temos aí contente uma estrutura que tem aqui depois tem uma aplication tem uma simulação. p\*\*\* porque tem todo é o mesmo. Todo é o mesmo.  
   
 

### 00:04:08

   
**Thiago Goncalves:** Só que a gente está pegando e bota camadas para limpar o lixo que vem na anterior e botar a seguinte e vamos limpando. E dentro de Auto equity, a estrutura da da orquestração, ela foi dividida em duas para refletir os culos da BU. Então tem um em pré-crédito e outro em pós-cédito. Por isso que a gente tem dois orquestradores, um que é o Luan Simulation e fala de simulation porque era o nome do time de Simulation. E depois a gente tem Luan Formalization que é o, né, o time que cuida da estrela de formalização. Então essa a estrutura e esse é um clássico, né, a estrutura do Steam se refletiu na arquitetura, mas e de idealmente seria um só. Imagina que a gente deveria ter um orquestrador que deveria ser uma uma recomendação que ditas de como a gente faz orquestração dessa dessas coisas. Dev ter um design único. A gente tá usando muito arquitetura de referência como eh e a gente deveria mirar ter essa similaridade entre be. Hoje a gente não tem essa discussão, né? Mas eu acho que essa essa visão aqui é boa, né? Né?  
   
 

### 00:05:14

   
**Thiago Goncalves:** Para dar uma olhada paraizar. Aqui é uma jornada de exemplo, né? A jornada necessariamente nenhum produto, mas são coisas em comun. Uma jornada de crédito. A gente tem normalmente uma pré-qualificação, cliente simula análise de crédito, proposta, geometria, documentoscopia e a pó de dados adicionais, o cliente assina um contrato. E aí as últimas etapas, na etapa, na partida de originação, a gente tem a alienação da garantia desembolse. Eh, a BU ela é responsável por fazer a orquestração desse fluxo ponta a ponto, né? Aqui eu não coloquei tá gente, aquisição do na agenda de reestruturação não faria muito sentido. Então a gente já começa a pera questão aí. E aí a BU fazendo a orquestração do fluxo, ela vai interagindo com todos esses componentes que estão lá abaixo, que são especialistas em determinados pontos, eh, pra gente conseguir fazer as etapas. Então o application é a representação da operação ponta a ponta. Conforme o cliente vai adicionando seus dados, a gente vai armazenando em persons. E aí a relação que a gente tem de la eh de lock ration com persons e ass por exemplo, é referência, né?  
   
 

### 00:06:27

   
**Thiago Goncalves:** A gente tá numa operação que cria um ID in person, é só uma referência, precisa existir. A gente precisa saber o que que tá compondo essa operação. Então é um é um relacionamento por referência. E aí, por exemplo, na etapa de PQ, de uma análise, eu preciso eh rodar uma política para uma tomada de decisão. A gente tem ali a decisão de batendo no crime. O crime tem a política que ele vai bater em dados internos, externos, modelos, etc. Para dar uma resposta. Simulação, a mesma coisa. O nome do componente é Pricing, mas estamos revisitando. Na verdade, o Pricing é o comandante responsável por gerar plano de parcelas. Preço é um input, seguro, IoF, tem várias coisas que compõe, mas é plano de parcela de pring na simulação. Na simulação é um plano de parcelas que a gente gera pro cliente visualizar. Depois a gente tem uma análise de crédito normalmente que a gente roda de novo através da decisão indígeno crime, acessando dados internos externos e tudo mais, modelos. Depois a gente tem uma proposta que aí é um estágio mais avançado da simulação.  
   
 

### 00:07:36

   
**Thiago Goncalves:** De novo a gente usando pringeta, documentoscopia tá centralizada em trusth, que a gente faz uma camada de abstração com cera, que é o fornecedor provavel. Aí normalmente as bios, sim ou não, tem uma etapa de dados adicionais, alguma coisa. E de novo, quando esses dados vem, a gente tem que rodar provavelmente alguma política, até para garantir algum, alguma caminha final é resumo de contra e assinatura. Então a gente tem o BSP Contracts hoje criado para abstrair essa questão. Então as BU elas cadastram no BSP Contracts ou tem os templates de contrato delas que elas precisam gerar. a gente centraliza essa comunicação com a para se amanhã a gente for usar o fornecedor, alguma coisa assim também e também para facilitar o bording desse contrato na pósorigenação. Esse é um modelo que consignado já tá usando. Alto ainda não. Então alto tem que uma uma questão aí de ficar eh gerindo a comunicação com a parte, gerindo a comunicação com a própria legendação. Aqui a gente simplifica. Eh, e aí por fim, bom, ali terminou a parte com o cliente, a gente entra numa ainda numa originação que o cliente já não tá mais em tela com a gente.  
   
 

### 00:08:49

   
**Thiago Goncalves:** E aí os times cross que orquestram acabou ali, encerrou meio que o trabalho da B. A gente começa a parte da alienação, no caso de alta a gente faz o gravando e no caso da data prévia a gente faz a aberção da mágica e pro fim a gente desembolsa. Óbvio que depois disso ainda bem algumas etapas, mas em alto nível representando tudo que o Massa trouxe no material e uma jornada dezembro de estruturação, seria esse ponto. E é mais ou menos assim que a gente tá consignado. Bu tá fazendo aquela orquestração, então a gente simplificou bastante. A gente saiu ali de uns 40 componentes que a gente tinha dentro da BU para fazer isso lá dentro do Dexter e algumas coisas pra gente ter pouquíssimos componentes que fazem essa orquestração eutilizam essas coisas que quis ou não sei se ajudar tá visualizando. Acho que um bom ponto entre o que era consignado. Era de noite diferente, né? O próprio simplificou bastante, mas já dá uma boa noção da é que não consegue nada. Todas as etapas são a serviço. Então a pessoa recebe quando a gente vai pras bu home, por exemplo, home para ali na análise de crédito proposta, a partir dali é consultor time de consultoria.  
   
 

### 00:10:03

   
**Thiago Goncalves:** Mas por que o fato de ter um construtor tem que mudar as circulares de componentes ou Não, eu não acho que muda, só muda a experiência. Na verdade, acho que é bom, é que às vezes o que a gente fez acoplou eh regras de negócio dentro de uma plataforma de consultó e aí é isso mesmo. E acabada de orquestração da aí só complementando, eu acho que aqui resume um pouco do que talvez deveria ser, né, que é um pouco do Canelo trouxe junto com um compilado do Maçã. E lá no no documento que o Massan criou junto com eh tem lá no finalzinho tem uma tabelinha que resume talvez um pouco disso, né? eh as diversas bius e e como elas se integraram a esse ecossistema ou estão se integrando nesse ecossistema. Aí como essa falta de integração nesse ecossistema por n razões, desafios de arquitetura, de regras de negócio mesmo, gera toda essa essa fricção, né? Então ali tem a minha pergunta era um pouco disso. A gente então acredita que essa é a arquitetura ideal, essa é o que a gente vai buscar. Qual? Não, não acho que ela é o fluxo, né?  
   
 

### 00:11:07

   
**Thiago Goncalves:** um fluxo de preferência pra gente utilizar o máximo que a gente tem. Mas que ponto é aqui estamos fazendo uma visão de jornada. É muito difícil a gente não concordar na visão de jornada porque quem puxa é cliente em uma jornada. O problema é na arquitetura que tem por atrás para cobrir essa jornada. E aí é onde eu estou tendo dificuldades em ver o que que estamos construindo. Mas pegando um pouco dos comentários, eu acho que era como é que você transpõe para fazer um jornado de referência na zona de arquitetura de referência? É que não abre o rosto do desenho e faz acho que esse aqui os componentes macros estão aqui. Mas a pergunta é alto deveria esse tipo de Isso aqui reflete aquela jornada, aquela ali aquele ali tá linear. É porque aí tem uma questão de de cíclica ali que tá representada que ele não tá ali e é linear, né? Saiz aquela condução aqui do direto pra gente vídeo. Putz, eu tenho que fazer no zoom. Eu gravei aquilo no Zoom, gente. Mas assim, eh, o que a aluno representou ali, basicamente foi a coisa chegando do de forma, a pré-qualificação é o que foi chamado de specific aqui, porque eh isso até foi uma dúvida que eu tive, mas o lead form app não gera uma low application de caração, não é só para qualificação não tem que ser bu específico.  
   
 

### 00:12:34

   
**Thiago Goncalves:** É, não escolha mais não, mas a ela é essa plataforma que vai rodar a política, mas a indine que roda é igual para tá assim, é a BU que faz isso, que recebe isso, não uma coisa que eh a gente recebe pronto, tá aqui um lead segue com ele. A gente e só pensarbu ali dentro desta parada a mim é completamente porque a gente está falando de PU aqui. É um componente que foi desenhado por um time e esse componente é o componente que faz pequeno. É, se você pensar sentisse uma B1 só, como seria o desenho? A gente não tem um componente que faz. A gente a gente tem um componente responsável por fazer análises de risco. Exatamente. Pode ser que análise de crédito. Tá aqui eu eu simplifiquei nesse outros serviços internos aqui. Trust risk. A B consulta isso. Na nossa visão de jornada muito do que a BU precisa fazer é orquestrar coisas que a gente centralizou com áreas específicas. A decision tá muito associada, que é a parte de políticas, tomada de decisão, tá muito associada ao crialho em conjunto ali com o time do André que é especialista independente de BU sobre isso.  
   
 

### 00:13:54

   
**Thiago Goncalves:** Deixa eu só pôr, quer que eu ponha na de benefícios que talvez de benefícios tenha o detalhe. Só para fazer um vou só um comentário aqui. Aqui nesse bloco, grande bloco, a gente tá falando muito mais dos dados e, né, da aquisição de formações de clientes e de serviços relacionados a isso, eh, a aquisição de dados e a estruturação dos dados. Aqui a gente tá muito mais falando desse consumo plataformizado de serviços de análise de risco, de crédito, que também são compartilhados entre as BU, né? a só eh eh orquestra os momentos e eh e que isso precisa ser chamado. Pode pode mês se ti, mas eh eu sinto que se a gente for olhar, por exemplo, alter, que seria o drill daqueles daquela caixa de quadrado em círculo, não sei se encontrei vértices. Uhum. Eh, porque eu sou vocês falando, a gente precisa eh ajudar a Biro a conseguir usar os recursos que a gente tem. Só que pelo que você explicou nessa tem, porque se a gente olha esse diagrama de auto tem muito clean up para fazer aqui. Tem caixas duas duas ou três caixas às vezes fazendo a mesma coisa. você tem vidas e voltas que não fazem sentido.  
   
 

### 00:15:16

   
**Thiago Goncalves:** E aí eu queria entender, aí minhas perguntas eram muito colocadas nisso, nessa orquestração dentro do que eu acho que a gente não como acreditos, a gente não prestou adante ao crescendo um pouco como design e me parece que tem que resolver isso aqui eh em todos eles para poder eh seguir esses fluxos que estão mostrando. E aí uma das minhas perguntes para o próximo passo é quem como pand a gente vai conseguir fazer isso? Qual que é o plano da gente conseguir pegar cambunda e journey e sabe todas as coisas que você citou na gente eh porque são são duas coisas que tem que estão acontecendo ao mesmo tempo. E aí eu entendi ao final do vídeo que você falou, a gente tem essa história de 2019, 2025, tá? desespero e também tem um pouco de bloqueio positivo ali é que o que foi feito no lado do das desses plataformas intermediários está muito mais maduro e pronto. Então o que eu entendo, se a gente consegue criar um eficiente aqui nessas caixas, eh, a gente tem já coisas que são muito mais prontos que o em 2019 e provavelmente o que acontecer em 2019, a gente falava sobre isso, mas não estava pronto.  
   
 

### 00:16:48

   
**Thiago Goncalves:** frustrão, frustração e a gente virou e criava aqui e gabia aqui dentro. Não sei se vai não faz. Eh, o plano que a gente tá tendo aqui eh em autoecity, a gente começou a avançar algumas coisas em relação ao ao core, mas cara, quando deixa eu cara que começar a algo se eu não sei o que que é o modelo final, para mim me custa muito, cara. Eu não, não sigo não consigo saber se estou fazendo mais não porque aquele inici anterior tinha tinha uma bola que falava orquestração de alto esse modelo é ótimo. Mas o que quer dizer isso? O que quer dizer essa bola essa essa bola é tudo isto essa bola isto uma bagunça, não é? de específico. p\*\*\*\*, já entendi. Então tenho toda a bagunça, falo isto é o lixo, é o legal, isto é deu específico e por fora coloco quatro componentes que están bonitios e tá pá pá pá. Então o único que eu facer é extrair isso não? E agora entendi agora pega isto, imagina que não tem nenhum outro produto. O que que é isto no tub?  
   
 

### 00:17:59

   
**Thiago Goncalves:** Isso. Eu acho que a gente tem que tem que desenhar isso. Talvez a gente tem que desenhar a próxima passa de discussão. Exatamente. E que esse eu cometi que você tá falando, né, de entender de muitos qual que é o desse aqui e colocar uma e colocar uma um wordmap intencional de evolução disso para para onde a gente vai. Eh, primeiro, acho que assim, eh, simplificar isso daqui, a gente precisa ter duas orquestrações diferentes. Eh, essas orquestrações chamam todos aqueles serviços que já são fornecidos. A gente tem a isso aqui a gente precisa eliminar. Eh, aqui você apontou muito bem se foi autônio, uma das coisas. O que acontece aqui no MDO de autos não é refletido na na Mas é que gente, é que isso é um ponto. Eu não vou resolver o problema simplesmente vou pegando componentes isolantes e botando aqui debaixo são componentes utilizados. Só que o corpo continua igual, não vai pular. Então me frustra isso, gente. Me frustra. Posso fazer uma sugestão aqui de próximo passo?  
   
 

### 00:19:08

   
**Thiago Goncalves:** Eu acho que a gente fazer aqui a o as is, independente de ser qualquer bi, a gente faz um um is, não, perdão, um to be independente de ser, não, um tob independente de bu, como que deveria ser o fluxo de Exatamente. Aí a gente pega o caso de auto e como é oisc que é esse e como que ficaria com essa migração com roadmap. Isto isto um pouco se fez no projeto plataforma em 2018. Então eh você antes falou e a e a dos problemas que a gente teve nesse momento e tal, falar um pouquinho mais para que a gente não se enfoque dentro de coisas que são obriedades, tá? Porque senão a gente já falando obriedade, tá? 5 anos e quantos 5 anos falar, não fala aí um pouco me ajudaria a a entender o que que o que que a gente vai errar com esta eh com esta mentalidade, tá? Eu acho que um problema que a gente teve em 2018, aí proentado, foi que a gente teve uma visão muito clean de arquitetura. Então eu tenho tentando fazer do zero, tentando imaginar eh um produto muito abstrato, eh tensado do zero, eh astronauta de arquitetura.  
   
 

### 00:20:32

   
**Thiago Goncalves:** Eh e começou a construir isso em um time que tava desconectado da realidade dos livros. Então, a gente criou esses poucos componentes de forma completamente isolada, enquanto as BS continuavam no dia a dia. E depois a gente falou: "Agora vocês precisam integrar sem ter muita noção do de como as coisas estavam orquestradas dentro das BIOS". Eh, e aí o resultado foi que as BIOS fizeram essas integrações que eram basicamente sincronizações right only em alguns componentes eh da plataforma porque era a única coisa que era que só só escreve e não lembro. Só este não é só que tá usado na plataforma. Exato. Só tô jogando não tem comportamentos nenhum, ela só vai gravando. Isso é ela tem que ter comportamento. Sim. E eu acho que desculpe um pouco o que me está acontecendo com aquele long documen que não é componente cor e um componente usar maravilhoso mas não está dentro. Está dentro p\*\*\* meu não vou conseguir resolver nada. Sim. Me ajuda engenheiro, se me ajuda depois para ter as coisas bem bonitinhas e aí que o Thaago tem uma vida mais legal, mas o problema daqui se resolve assim pode e eu e aí eu vejo era até uma discordância na época que eu hoje não consegui, fui volização de de serviços foram justamente os que a gente pegou algo que a P já fazia.  
   
 

### 00:22:01

   
**Thiago Goncalves:** e conseguiu extrair de um jeito usado, que é diferente de você desenhar do zero de um jeito completamente isolado. Então, os casos de pricing, os casos de risc análises, os casos de autenticação, etc., são casos que a gente pegou o que já funcionava e pensou de um jeito que todos os conseguiriam usar e outras são plataformas super consolidadas. Eu acho que a parte complicada eh é justamente olhar paraa jornada um pouco mais alto nível, porque a gente conseguiu fazer isso em casos que eram serviços mais backend, casos que, sei lá, eu troco uma um módulo do meu serviço aqui para uma jornada lá para decision. Aí tudo bem. Só que quando eu preciso tocar na jornada e preciso pensar em um jeito de uniformizar ou plataformizar essa jornada, a gente meio que fala, depois a gente vê isso cabelo que eu vejo a jornada aqui está atacando orquestração que está dentro da regulo as chamadas de diferentes carinhas de uma forma que seja eh difícil, não como está aqui que o cara tem las cima já mandando uns aqui outro já mandando a outro então tem uma bagunçado. Exato. Exato. E a gente basicamente postergou isso para nunca, né?  
   
 

### 00:23:09

   
**Thiago Goncalves:** Naquela época que ficou somente os componentes mais baixo nível na plataforma. Eu acho que a grande diferença do que a gente tá tentando fazer aqui é justamente encarar ois das e partir da premissa que a gente vai ter que encontrar soluções de plataforma que consigam abarcar forma que as blues funcionam hoje ao invés de tentar pensar do zero e depois a gente ver como integra. Então eu acho que essa é a diferença e talvez não seja uma solução linda, maravilhosa, desenhamos acreditando zero, mas é algo que tá mais próximo de funcionar na realidade, tá? só contar isso faz sentido e ataca este ponto de pegamos aqui, mergulhamos dentro, buscamos uma completa paraentar, mas mas ainda minha visão não deu as duas coisas, eu acho que pegar o exis e deixá-lo melhor, que é que indicar um pouco que você escreveu e ao mesmo tempo acho que é o comentário que o Thiago fez de vamos olhar qual é, qual seria um subir meio que do zero e tentar fazer as duas coisas convergentem. Eu sei que eu sei que sou meio óbvio, mas parece que estava falando mesmo, né? Aqui eu acho que o que o o está falando é o que não dá é para fazer uma extração da realidade que tem atualmente nos quatro rodos.  
   
 

### 00:24:21

   
**Thiago Goncalves:** Exato. Pegar um e abstrai a partir desse um específico. Tá no esta plataforma que está assim eu faria desse outro jeito. Aí uma vez que você faça esse desenho, aí você faça o mesmo para outro produto e veja se encaixa bem ou se não encaixa. Às vezes vai encaixar, se não vai encaixar, mas no mínimo o que temos que buscar são frame por semilhantes. O que não dá para fazer como você falava é que cada um faz um jeito. Até que todo mundo está bem, mas cada um faz um jeito. E é exatamente o conceito que a gente tá colocando aqui em vários de arquitetura de referência. É isso. Como é que é fazer a originação na creditos? E se você não é assim, você deveria se aproximar disso, né? Ter essa. E só conectando, desculpa, conectando com o papo de reestruturação à tarde, o que a gente vai desenhar aqui como tubers com o tub de reestruturação, certo? Porque é essa é a provocação. É, tinha que ser a mesma coisa.  
   
 

### 00:25:16

   
**Thiago Goncalves:** Mesma coisa. É. E eu acho que também um ponto que o Z não trouxe aqui pelo C que faz bastante sentido, eh, eu não posso pensar na minha arquitetura muito by, n? Eu tenho que ter uma mescla que é o que eu mas colocou entre o cenário ideal e como a Bio funciona, que é o que a gente viu que deu certo para encaixar os dois. Não quer dizer que a gente não vai fazer alteração do lado da bi também, isso vai escutar ela, mas quer dizer que a gente vai ter que equilibrar um pouco esses dois lados. Eu que eu o que eu quis dizer antes quando foi demissão do é que acho que é o que diferente hoje também quando você fala sobre isolado não isolado é porque o time está trabalhando no conjunto ou não é que tem um time de plataforma um time de tem um time que está olhando a arquitetura entrega da das soluções que adquis algo que tem que que funcionar junto. Então, eh, antigamente a gente tinha, sabe, o diretor de engiros bios nem falava com quem estava fazendo protoco. E totalmente liberante hoje, tanto que o mas que o quando ele entrou já paraos menos consignado, ele passa muito tempo comorélio para entender arquitetura.  
   
 

### 00:26:30

   
**Thiago Goncalves:** Então é uma convergência que eu acho que tende a funcionar melhor. Eh, eu confesso que ainda eu fico um pouco ansiosa sobre esses exer aqui e e o ritmo que a gente vai ter para conseguir fazer algo que funciona e e não demorar 11 anos fazendo isso, porque eu acho que apesar da gente ter feito esse organização no lado de liderança, ainda os times dos bios e os times de plataforma do Qual tanto como deveria, eu sei que tem iniciativas com isso também, com os prédicos, né? Mas acho que é são essas iniciativas que a gente tem que apocar muito para para fazer acontecer o que você está falando aqui. Como podemos correr mais para criar esse a foto e a como o que que vamos fazer para mais? Porque isso não está feito não porque a gente eh demora muito tempo, simplement não se está pronto para fazer. Então fazemos outras coisas o que que vamos fazer para a gente eh conseguir aí? É, acho que o o primeiro ponto é a gente concordar nessa nesse backlog, nesse roadmap que a gente no que a gente precisa atacar e compartilhar isso dentro das nossas estruturas mais específicas ali de PU pra gente priorizar essa esses avanços. Eu acho que para para pegar comentário, eu não posso pegando este como exemplo, tá?  
   
 

### 00:27:58

   
**Thiago Goncalves:** Não me serve de nada. Bom, você para o Tiago, vou insistir, mas não me de nada. Então calma, está aqui, tá dentro do corpo e e então alguém sabe o que que você tem que fazer para mudar isto? Ou ou ou não temos noção? Noço, a gente tem, a gente não tem um um plano estruturado de o que que, por exemplo, eh, vamos extrair, vou inventar aqui agora. O Danão e o Aurélio podem puxar minha orelha porque provavelmente vou falar alguma, algum exemplo ruim, mas digamos que a gente vai tirar completamente todas as referências a pessoas dentro do core da BU para fazer referência aos dados da da pessoa de de plataforma. A gente faz isso antes ou depois de de documentos? Como é que a gente tá com integração com assets? A a a ordem dessas coisas a gente ainda não tem. A gente não olhou para cada uma delas e viu as a complexidade de desmembrar isso dentro do do corpo. A gente sabe que a gente precisa fazer isso. A gente não colocou um num plano. Precisamos fazer isso, precisamos fazer isso na sequência.  
   
 

### 00:29:09

   
**Thiago Goncalves:** Depois a gente conclui com isso daqui e apresentando isso para dentro da dos times, pra gente ver como é que a gente aloca esse esforço dentro do tempo. Aí é a questão da da né? Eh, como é que a gente faz também de uma maneira para não demorar demais? Um problema que eu acho que a gente já resolve, que já melhora a situação, é como é que a gente eh não esquece que tem que fazer isso e e deixa iniciativas paradas no meio do caminho para retomar depois que a gente não retoma. Mas que é vou pegar aí o problema. O Dexter quanto tempo demorou matar o Dexter? Tanto tempo quanto o Dexter teve que morrer. Então o Dexer morreu. A gente não conseguiu matar. morreu. Não consegui a gente ainda tem cartão de benefícios, mas não conseguir ele morreu. Não matei não. Ele ele ele morreu. E a Então e acho que a pergunta se aqui tem coisas que tem que morrer para a gente matar. Eh, forma que tenham e a aqui debater m\*\*\*\* para bom a Espanha fala para parar um trem, tá?  
   
 

### 00:30:23

   
**Thiago Goncalves:** tr mer se eu ir dentro e ir desmembrando o perso documentos quando tal para pegar este negócio entrar aqui isso trabalho para para não parar não e e então até que ponto isso não se resolve mais jogando no lixo e colocando um negocinho novo. Eu adoraria. Mas mas não, mas eu entendi que você adoraria, mas mas porque não tem um plano para fazer isso. Uhum. Agora um exemplo e as partes são mais rápido, só que obviamente tem que jogar no lixo e a aí vocês queram um componente que demorou uma série de componentes como aquelas coisas como uma application e uma casset só que ele fica em desuso até que não se mata o o zombie que eu tenho aqui dentro. E a quanta energia e quanto tempo quanto código eu perco por não tomar decisões mais voltear, né? Ah, não é que é que não quero frenar a inovação. Inovação já tem um ataque que não pode mais esperar aí porque demora para cet seguros seguros você fío de seguros de seguros p era me sentia no meio de Monte Python, tá? Estava Monte Python isso é louco, tá? E a e a turma ainda falando aí de como eu fazer para ir a a frase foi boa a do vídeo de de seguro.  
   
 

### 00:32:03

   
**Thiago Goncalves:** Ou seja, hoje estou dedicando 65 75% do tempo em fazer fichas para BU e 15% para fazer eh adaptações de estrutura e eu quero mudar para 65 e 25. Tudo isso depois de explicar que tudo está uma m\*\*\*\*. E você quer continuar dedicando 65% de tempo aar fix para mandar c\*\*\*\* a PU e foca em arrumar a p\*\*\*\* da arquitetura mas foca 100% dos esforços a fazer isso. Deixa o produto parado e foca em menor cor porque se não avança, não avança nunca o estaria aí. Pera a desacoplar daqui para um segundo como integra como essa história sabe a gente hoje tem as coisas muito mais claras e já tem componentes que estão desacoplados. Tem um país que está desacoplado, tem um trá que está desacoplado, tem um un um crédito que está desacoplado, um monte de pequenas coisas, nos falta a orquestração e essa orquestração, p\*\*\*, se tenho que ir mexendo nela, não vale a pena que o coiso de ser gostoso. Eu entendo que a igreja um comitê de de para arquitetura e e criar esses diferentes arquiteturas diferentes justamente para fazer ido e volta por esse benefício de fazer novo ou usar parte ou não.  
   
 

### 00:33:25

   
**Thiago Goncalves:** E mas também teve sempre um gol ali do oer de onde a gente tá querendo chegar. É, então essa visão é é esse arquitecto to be, né, que vai ser o arquitecto referência que criamos, por exemplo, tanto para que par e hoje então parou tomado decisão sobre kit e tomado em cima desse arquitetura que a gente quer chegar é tomar e aí às vezes é tomar que não vamos fazer, vamos usar isso aqui, outras vezes eu não, vamos usar um pouco disso, um pouco disso por um exemplo. Essa é a ideia, esse é o caminho para a frente. Agora o que a gente precisa são, né, aqueles arquitetos, arquiteturas aques que vão ter a diferença para a gente tanto fora como dentro. E e aí também foi vai triangulando, né? Esse triângulo. Exatamente. E isso daqui separado, quebrado assim por be tentando olhar para foi um pouco também de eh como é que a gente coloca uma coisa tão complexa em discussão. Se a gente colocasse, desenhasse num papel A1 toda a arquitetura da Acreditas, a gente viu que a gente não conseguiria foco para para avançar, né? a gente tem muita complexidade e uma complexidade em áreas que a gente olhou pouco para elas, né?  
   
 

### 00:34:47

   
**Thiago Goncalves:** Então vamos olhar para essas áreas, vamos desenhar esse esse plano macro e como é que essas áreas aí algumas decisões podem ser, não vale a pena fazer isso aqui pedacinho a pedacinho, então qual que é o plano pra gente matar isso e fazer um novo? a gente vai olhar dentro de contexto. E aí eu acho que a gente tem que ser um pouco mais coisas como se tiver dois times trabalhando, um é um com Mercury triangulando, tentando chegar lá, a gente devia falar, a gente não vai trabalhar em como é que ou não vai trabalhar ou não vai trabalhar em pr em crédito, nas estratis também que não não podemos só no que está lá nas be também um monte de gente que está em outra coisa cara fico feliz com esse que percentual de está em BU está no resto e 30 70 por favor não nos esqueçamos de isso. Senão claro RBU tem pouca gente além disso tem toda esta para gerenciar acho que a mesma ideia de de benefícios né a gente pegou tinha gente de dados tinha gente de de de alto de pricing, tinha todas as áreas ali envolvidas para conseguir cumprir o o backlog num tempo extremamente Mas todo mundo focava na outra época por Exatamente. A mesma a mesma ideia.  
   
 

### 00:35:59

   
**Thiago Goncalves:** A mesma ideia. Não vai não dá não. Um mês não deu. Um mês próxima do que desculpa. Próxima faixa próxima as próximas. A gente vai voltar aqui. Semana próxima vai falar de novo já com planos. Bom, não é evolução que não, cara, é que de verdade que sinto que vocês van a continuar trabalhando amanhã nas reuniões que tem para semana para amanhã e a turma vai continuar trabalhando num Titanic que vai com um que está lá, tá perdendo tempo. Tem uma perda de tempo. Eu uma perda de tempo. Eu acho que tem um pouco. Vocês têm uma responsabilidade de mudar o qu? Gente, parem que estão fazendo, arrumem e depois já. Eu acho que tem um ponto até quando o pessoal fala a gente fez conseguir nada em um mês e tal, sempre trago muito, mas a gente passou um tempo desenhando o que seria o produto. Exatamente. Eh, até do ponto de vista produto mesmo e tomando algumas premissas porque a data prévio não tinha definido alguns pontos. Então, depois que a gente criou aquele material, que é o que o produto vai ser, aí a gente levou um mês para implementar, né?  
   
 

### 00:37:19

   
**Thiago Goncalves:** Então acho que tem um ponto que é talvez seja a gente redefinir o produto. Mas a parte gostosa daqui que a gente já sabe coinado, não sabíamos o que não sabíamos. Aqui sabemos está definido, sabemos o que é, não? Então acho que aí o pedido é dado que sabemos o que é e que simplemente temos que definir, se isto for desde zero, esse produto, o produto são o que que seria, o que que teño, quais são os componentes que já tenho aqui e o que que me está faltando para facer esse negócio? Qual seria o senho? E aí tô com você mesmo indefinido, mas se eu não paro para definir esse negócio não vai acontecer. Eu acho que norte estudo também não se que ele é só um té pé que ela é inspiracional, mas ela também acho que serve para ajudar essa Sim. E isso fala bastante com o trabalho que tá sendo feito lá de simplificação de de jornada, né? a gente quer ter uma jornada mais simples, a gente quer eliminar passo, a gente quer eh então a partir desse desenho de jornada que tá sendo feito lá, isso é inclusive parte aqui da da do ponto que tá fazendo pra gente derivar essa arquitetura de bicó passo.  
   
 

### 00:38:39

   
**Thiago Goncalves:** passamos equity para eu tenho, tá? Eu vou te mandar. Beleza. É aqui. Então eu vou sair antes para receber. Perfeito. Vai. Temos e a T145, tá? Aqui neste caso é é hardcore, tá? O Aurélio tá aqui online. Eu vou aqui. O Aurélio, eu vou Aurélio agora. Vou passar você pra TV aqui rapidinho, tá bom? para conseguir participar aqui de maneira mais efetiva. O pessoal vai conectando. Acho que não, acho que já tem um link só para fazer aqui, certo? Com a discussão que a gente acabou de ter. Eu tenho aqui, mas temos só 25 minutos e não querendo vocês guiar aqui ou não? Então eu só vou fazer uma introdução que eu acho que tem enquanto eles estão se organizando aqui que eu acho que tem a ver com a discussão que a gente acabou dele em user account. Acho que boa parte do objetivo é a gente pegar aquele person que o Zanon comentou que hoje é WR only.  
   
 

### 00:39:50

   
**Thiago Goncalves:** Au só passa o dado ali paraa persona. Ele só recebe dado ou não faz nada? Ele só recebe, só não conseguir nada realmente usa e passar a ser um componente de verdade que é nele que tá os dados de conta. Nadal ele usa completo usa completo. E aí tem no documento a descrição de como esse usa e aí ele realmente ser o concentrador dos dados da conta. Eh, e as BU não persistem mais esses dados.  
**Thiago Goncalves:** um falou de olhar a realidade. Então, eh, você vai ver no documento, por exemplo, a gente tá tratando a person que ela vai ter habilidade de dados que são verificados e dados que são cruos, porque dependendo do momento da B1, ela vai precisar de dados da compra que vai falando aí, a gente só, tá? É, mas eu acho que assim, que nem tá ali no começo, a ideia de fato é uma agenda mais para trazer todos que ficarem abertos, a última e a gente compartilhar o documento iniciais, né? Bora. Eh, acho que quer quer sentar aqui, Dan para você mover o documento, se precisar. Bom, acho que a gente pegou muito dos feedbacks que você deu do último, então lembro que você mencionou a questão da gente focar.  
   
 

### 00:41:41

   
**Thiago Goncalves:** Então você vê aqui no início, essa aqui tá compartilhando, é focar uma série de atributos que sabemos com certeza que são daquela persona e que não vamos quer ir outro lugar. Exato. Exato. A gente focou muito nos dados de identificação, contatos, endereço. Aí alguns não vão eh a gente a gente vai só mais direcionar pro cadastro da pessoa. Acho que esse é o ponto principal, de trazer uma visão mais focada no cadastro da pessoa e garantir que nesse cenário todo mundo consiga eh ter segurança, porque eles são corpo. A partir do momento que eu acredito que aquela pessoa é aquela pessoa, eu posso assumir uma segurança maior. Não quer dizer que eu vou ter essa segurança a nível de atributo. E aí o que que a gente aí descendo aqui um pouquinho porvor aqui. Aí qual é a ideia? Acho que o pessoal falou aqui, mas a ideia é a gente ter um ambiente onde no início da jornada eu quero coletar dados. Eu não importo muito se tá validado, verificado, eu nem quero trazer complexidade pro pessoar essa informação para as pessoas consumirem num lugar só.  
   
 

### 00:42:51

   
**Thiago Goncalves:** Então a gente construiu aqui o que a gente tá chamando da person. A R Aceita todos os dados e ali eu consigo falar que eh eu vou ser sem vou ter sempre o mesmo CPF, eu não vou ter duplicação, não é uma uma sbox toda cheia de duplicação, mas aqui eu tô trazendo um ambiente mais de coleta de informação. Conforme a pessoa evolui ou se na jornada a gente incluir coisas como verificação, a que a gente tá trazendo primeiro como autenticação, né? né? A partir do momento que a pessoa loga, a gente passa a trazer ela para que a gente chama de very fight. Aqui nesse momento a gente confia uma estatus ou que que é? É aí são são é o mesmo serviço, só que daí são camadas distintas dentro desse serviço. O raw é como que a Dan comentou, são todos os dados ali dependente deles serem validados. E quando a gente tem os dados validados, que é a partir de OTP, que basicamente é e-mail ou via token celular, a gente passa isso a um outro nível de de componente dentro desse mesmo serviço. Uhum. É, antes de começar, né?  
   
 

### 00:44:01

   
**Thiago Goncalves:** E aí eu acho que aqui eh a pessoa pode escolher também o que ela quer consumir, porque aqui a gente tá falando, a pessoa às vezes quer consumir o dado que foi, acabou de inserir noform ou ela quer obrigatoriamente trazer, né, no caso de pós-origenação, um exemplo, ela quer consumir dados que ela tenha confiabilidade, que não tenha risco de alterar o nome de uma pessoa que tem contrato hoje ser alterado. Então aqui a gente separa esses dois. E aí aqui acho que eh esses são os ganhos que a gente já identificou. Mas só só complementando um outro ponto e a partir que o dado chega em verificado, ele só pode ser alterado por uma pessoa autenticada e não pode ser alterado por uma pessoa não autenticada, que esse é um dos problemas que acontece hoje. A gente não tem uma garantia do dado do cliente e isso acaba acontecendo muita sujeira ali no meio desses dados. Uhum. Eu acho que muda aqui também eh a gente vai descer, tem um desenho aqui até trás, né? Os dados, os dados que estamos falando são estes sete boletões que tem aqui. São sete, sete grupamentos.  
   
 

### 00:45:01

   
**Thiago Goncalves:** Exato. Cada um deles tem diversos dados ali dentro. dados de identificação, contato, endereço, escolaridade, profissão, relacionamento. Exatamente. Mas aí verificação de profissão é o que a gente é a o que a gente aqui é o que que a gente tá focando. O o core é a parte da identificação contatos, que é onde a gente vai ter realmente verificações, né? Então eu vou descer pro desenho. Pedro que acho que ajuda a gente. Verificação. Eh, por exemplo, a verificação de um e-mail. O que quer dizer uma verificação de um e-mail? você pode verificar o e-mail e isso é uma coisa, eu lanço, ele clica, confirma que ele recebeu, isso não quer ser que você verificou que aquele e-mail está associado a aquele identificador. E aí e al e ali a gente tem é ali a gente tem uma visão muito mais clara e esse daqui se conecta até com o caso do consignado trabalhador que a gente possui hoje, tá? Então é basicamente uma linha de tempo ali, onde a gente tem menos confiança até mais confiança.  
   
 

### 00:46:08

   
**Thiago Goncalves:** E cada um deles a gente vai pass tendo mais confiança do dado. O primeiro é a gente simplesmente recebe os dados e a gente não sabe se é daquele cliente ou simplesmente informou o dado. Depois a gente faz a validação viap simplesmente, put, você é uma pessoa realmente que tá digitando esses dados. Posteriormente a gente faz uma validação por algumas políticas que é pra gente validar que aquele dado realmente é daquela pessoa que tá sendo examente. Eu acho que aqui o ponto também é que a gente vai utilizar hoje etapas que acontecem na acredit que já existem, né? Eu faço uma verificação do contato aqui. Eu não tô afirmando que esse contato é dessa pessoa. Eu tô falando que esse contato ele existe e ele funciona. Então eu vou fazendo as evoluções em algum momento a gente tem, né, nesse primeiro momento a ideia é marcar. Eu sei que esse documento ele é da pessoa no documentoscopia esse nome tá correto, esse f tá correto. E aí depois eu sei que essa essa pessoa que formou esse documento é a mesma pessoa aqui na na biometria. É o que a gente quer fazer, né? esse primeiro momento utilizar o que acontece.  
   
 

### 00:47:15

   
**Thiago Goncalves:** Eu tenho uma frente junto com o rômulo, né, que a frente que a gente quer utilizar um pouco mais de inteligência. esse que é a hora que a gente vai começar a falar, esse contato pertence a essa pessoa, a gente tem segurança nisso. Então a gente acho que é um é primeiro usar o que a gente já tem hoje, que a gente acaba perdendo, centralizar e usar o que tenha isso. E depois a gente começar a utilizar eh criando camadas de segurança com de menos a mais e e colocando ex Isso. Isso a gente teria um começar a ter scores por campos, né? quanto que você pode confiar naquele campo, até mesmo paraa gente poder ter jornadas mais seguras de alteração, de cadastro, de verificação, eh, dentro do nosso ambiente. Então, aqui é, acho que até olhando para esse desenho, a ideia é a gente ir evoluindo, ir evoluindo esse cadastro. A a ideia é que a gente seja a fonte, né, de de dados para cadastro de pessoas. Então, toda vez que a pessoa for consumir lá, e o core nosso é melhorar esse cadastro cada vez mais. Então as pessoas não precisam se preocupar com cadastro, elas conectam ali, elas pegam a informação que eles precisam e a gente vai sempre evoluindo para que eles tenham maior segurança.  
   
 

### 00:48:26

   
**Thiago Goncalves:** Acho que esse é o grande core aqui. E aí hoje a gente já eh consegue marcar dentro da apoió biometria. Então, ah, eu tenho eh eu sei que essa pessoa que formou as informações é a dona dos dados e a gente tá evoluindo cada vez mais ali dentro para que a persone. E aí eu acho que um grande desafio que a gente tem é que as áreas, que acho que vocês estavam falando antes, a gente precisa que as áreas consumam e deixem de salvar os dados. O que a gente tá fazendo é atrelando isso aos caves como estratégia, por exemplo, é pós originação hoje não salva, eles salvam, pegam a versão do contrato e salvam no ambiente deles e ficam usando essa versão. O impacto é no processo de retomada eles estão com dado desatualizado. Então a gente já conseguiu entender que se eles não salvarem nada, está com valorizado, pode estar, né? Não necessariamente, mas porque eles salvaram a versão do contrato, eles deixam salvo lá e todas as vezes eles usam aquela versão que a versão que a pessoa atualizou lá. Só que não necessariamente a pessoa não informou pra gente com um novo dado. Então aqui a ideia é o quê?  
   
 

### 00:49:35

   
**Thiago Goncalves:** Ela ao informar um novo dado, ela, como o Pedro mencionou, ela precisa est autenticada. Então, nesse ambiente onde ela tá autenticada, a gente consegue garantir e ter segurança cada vez mais nesse dado. A gente disponibilizaria pro time de pós originação. Olha, esse é um novo contato, um novo endereço dessa pessoa. E a gente começa a, eu ali a gente consegue perceber que hoje por eles não necessariamente estarem sempre batendo para pegar, né, escutar o nosso evento de atualização, eles acabam perdendo eficientes. Então a gente tá tentando atrelar muito essa visão de melhoria do processo deles conectando dentro da person para que eles salvem lá dentro só o ID da persona. E aí eles pegam esse ID, coletam a informação e aqui a gente resolve o segundo ponto. usando a a conversa de antes, eu entendo que a turma não é que não usa person porque tem raiva da persona, senão que eles sabem que usar a person implica refaturar todo o que tem lá dentro, desacoplar do que tem lá e ter quear aí acho que outra coisa além disso, trabalho para para adotar tem o fato de que adotar não não é a mesma coisa de eu deixo salar meu banco de dados e troco por uma chave chamada pro.  
   
 

### 00:50:53

   
**Thiago Goncalves:** Eh, tem todos esses requisitos que a gente precisa ter para que a gente tenha um dado confiável lá. Então isso quer dizer que pegar um exemplo, eu tenho lá o GMDO de Auto tem a ficha gig texto assim que você vai lá e edita o nome do cliente e aperta o botão e salvou salva. não vai poder ser mais assim, vai poder, vai ter que centralizar e normalizar forma que esses dados chegam perto para que você não pegue um dado que bati na receita federal e troque para que outro cliente tá te falando no telefone. Então, eh, acho que muda eh muda os processos operacionais à toa. Exato. Exato. E inclusive nos fres do do ponto de vista de jornada do cliente. Polo cual não só é p\*\*\*, eu tenho que desacupar todo o que tenho refaturo cóo boto aqui dentro, senão que depois espera espera e agora quando mdo além disso tenho que travar toda a edição porque tenho que ir por outra via porque senão me vai causar uma confusão aqui da nada. E a Exato. E por isso que não dá para ser insideout, tem que levar em conta a jornada.  
   
 

### 00:51:52

   
**Thiago Goncalves:** E acho que o Z comentou um ponto aqui muito relevante para mim, que é a confiança naquele dado, né, que é tipo, putz, eu tenho a informação aqui dentro do meu MDO que eu validei na Receita Federal e aí lá na Person tem uma versão daquela pessoa que eu ela só ligou para mim e falou que esse dado era um dado novo, né? Então essa nova arquitetura contempla esse tipo de verificação para ter sempre essa informação mais confiável possível, que é essa camada aqui de E daí tem um ponto só um ponto que eu acho que vale a pena mencionar eh hoje a gente tem aí talvez conecte com outro ponto de jornadas do usuário dos MDOs e assim por diante. Hoje a gente tem MDOs de home de auto, temos eh o admin e assim por diante. Quando a gente tá falando de unificar nisso daqui, a gente também tem a camada de interação do usuário acreditas, né? Então do consultor com os dados desse cliente que é o backs de perso. Ou seja, isso daqui tá tudo unificado. Se você pegar a jornada de consignado, consignado trabalhador, a alteração desses dados tá no backup person. Eles não têm um MDO específico para isso.  
   
 

### 00:52:58

   
**Thiago Goncalves:** Então também daria a forma com que os consultores de das BU de auto home trabalhariam. delix usar o MTO, começariam a utilizar esse backof, né? Se um fugiu, eh, se um cliente ele está fazendo umação de consignado e a e trava e quer falar com um consultor e tal, o consutor pode fazer isso, pode mexer onde esse sãoão são dois pontos do dado verificado. Quem pode alterar ali? ou é o próprio a própria pessoa com o dado autenticado ali via TP e assim por diante ou é o próprio cliente, aí sim ele reflete em person verificado ou um consultor eh que tenha essa permissão onde dentro do backofice de person que eu quando não é tá mas que person é uma série de dados específicos, mas application tem outra série de coisas application onde se muda no lado do consultor é porque acho que tem duas coisas estou tentando ver o de auto que incorpora coisas do pers e coisas da transação. Como é isso equivalente no caso de consignado? Então, no caso de consignado, a gente criou eh o equivalente ao MDO eh responsável pra gente avaliar o fluxo, a jornada daquela daquela operação, eh, ponta a ponto.  
   
 

### 00:54:25

   
**Thiago Goncalves:** Então, a gente vai andando e a gente vai atualizando os estatus aqui. Acho que o ponto do Pedro é se no meio dessa jornada acontece alguma coisa, alguém da operação precisa intervir dados II, a gente tem uma jornada que por baixo redireciona pro backs específico de persons que garante todas essas garantias que a gente tá falando. Então, não é só uma questão de organização do dado, mas também uma questão de experiência no user account, tanto de normalizar a questão da experiência do cliente com dado tá ali com a operação. Mas acho que não explicar tô tentando entender o MDO de auto, ele não tem informações que hoje em dia deveriam estar no person. Uhum. e informações que são próprias da transação. Qual é o valor doado ou qual é o valor do veículo tipo de isso no caso de consignado como funciona? A gente tem uma ferramenta similar aí como se fosse o MD, um MDO de consignado. Consignado. Exato. Temos um MDO de consignar e esse eu esqueci o nome horário a gente então esse esse é na mesma plataforma também está no mesmo ambiente ou são dois ambientes diferentes?  
**Aurelio Saraiva:** Deco ele consegue nada.  
   
 

### 00:55:47

   
**Thiago Goncalves:** Quando eh, bom, assim, quando tu acessa uma ferramenta de integração com todos os MDOs, vocês vai ter um link para backoffice de personoffice de do consignado. São links distintos. É, mas  
**Aurelio Saraiva:** É, eu eu ia eu ia comentar que assim, eh, apesar de ser duas ferramentas diferentes ali, tá? Pro consultor, tá? O consultor que tá operando é transparente. Pro consultor interno de acredit se ele tivesse acessando a mesma plataforma. Poderia ser uma única coisa. Ele tá acessando o backofice de acessando o backofice de consignado, né? Para ele é transparente, para ele é é só uma ferramenta, é só uma tela mais. Ele não sabe que existe duas ferramentas diferentes ali.  
**Thiago Goncalves:** tá claro? É, eu acho que aqui no ponto do backoffice tem coisas que são críticas hoje, não acreditas que a ideia é a gente conseguir facilitar, né? Eh, as a gente acaba vindo muita gente compartilhando dados pessoais dos clientes em eh slabes e tudo mais. Aqui a ideia é a gente passe a também gerar eh você vai consultar, você tem você tá liberada para ver esses dados pessoais totais, a gente consegue fazer uma gestão de acesso ali muito mais eficiente e a gente pode a ideia é que no longo prazo passar a compartilhar o ID da pessoa, né?  
   
 

### 00:57:06

   
**Thiago Goncalves:** Não. Então deixa eu já perguntar porque afinal um ponto crítico aí é o cliente liga para alguém e tal que dá é o CPF, né? Não tem uma ID cliente, não tem um CPF, ele pegar o CPF, botar no lá, pegar outro, né? Uma bagunça, como matar isso? É, a ideia é a gente centralizar todo mundo utilizando o mesmo ambiente, né, onde eles consigam consultar utilizando um ID. Eh, acho que acho que aqui é não tem uma resposta muito simples e muito rápida. a gente tá começando a investigar esse ambiente, a gente tem uma frente junto com com as áreas que utilizam hoje para conseguir saber o melhor caminho, mas a ideia é chegar num ponto final onde a gente pare de compartilhar dados pessoais e sim a identificação daquele usuário, como acabou acontecendo no início, por exemplo, do novo consiliado, a gente compartilhava um número da solicitação, né? Então acho que é muito da gente saber o que a gente consegue disponibilizar para as pessoas para elas conseguirem migrar. Salário funcionário onde está tá no pé ou não? Não, você tirou lá? Não, a gente não tirou ainda em termos de estrutura, mas a gente tá considerando já que não é o domínio que deveria ficar ali.  
   
 

### 00:58:13

   
**Thiago Goncalves:** A gente tá entendendo onde é que ele vai seocar. Uma saind ainda tá, mas não tá disponível no backup. Não tá disponível no backup. assim, tudo que a gente tá construindo de novo, a gente tá meio que ignorando que esse cara tá lá pra gente entender onde ele vai se alocar. É que normalmente eh existem níveis de perfecionamento mesmo na operação que normalmente nas empresas a gente vê a pessoal poder ter um dado aberto ou não ver o dado aberto, certo? Então, mesmo o cliente formando o CPF, não necessariamente eh faz com que todo mundo da operação devesse ter aquele dado em aberto. Dependendo do que a aquela operação faz em específico, ele precisa entender mais sobre a jornada do cliente, não necessariamente ter todos os dados pessoais em aberto ou então confirmação de identidade, né? Eu eu já vi cenários, trabalhei ali que a o próprio processo de confirmação de identidade no telefone, o atendente não via os dados da pessoa, então vinha uma ficha ali com coisas randomizadas pra pessoa perguntar o que ela ouvia, ela colocava de resposta e no final ela tinha validado ou não validad? Valeid. É, eh, o ponto é que centralizando isso na plataforma só, a gente tem capacidade de construir esse tipo de funcionalidade.  
   
 

### 00:59:34

   
**Thiago Goncalves:** Do momento que tá tudo espalhado, fica muito difícil você controlar, tá? Não, persona, está claro. Uhum. Tá. Eh, agora depois tem a vida própria da transação do onde tem um texto, tem um salto e tal. Claro, voltando ao problema da arquitetura de antes, e a os MDO são componentes hoje em dia que são bem são bem em toda a jornada. E qual não ser a estratégia para desacoplarem os MDOs da jornada? É boa. Eu acho que assim, a primeira parte que a gente tá mirando, desculpa, porque o o person já falaram, você vai ter um que se conecta com com um negócio de personal e e e pronto. Mas eu acho que essa discussão que vai talvez com eh dicas que tudo, certo? É, eu acho que tem duas coisas, tem a questão da da ferramenta para alteração em si, que entra no indústrio, mas tem uma orquestração eh que deveria ser independente de uma ação da operação e que nos principalmente nos produtos mais antigos acaba sendo acoplado uma coisa na outra. Então eu tenho que ter alguém que aperta o botão para que empreste o cí e a gente precisa pensar num jeito que isso fique independente.  
   
 

### 01:00:55

   
**Thiago Goncalves:** Bem, as operações tem que tomar uma ação, mas isso poderia vir de outras fontes e aí presta sem a dependência da pessoa estar agindo em determinada plataforma. Acho que é são pontos. Não sei se vale a pena, se você gostaria de a gente também só trazer de volta o tema count estratégia de migração. Você quer explorar outro de arun? Eu acho que a gente só queria fazer o último ponto aqui sobre Vou tentar dar um tweet, mas eh seria começar por portfólio, depois a gente imagina ter que ter ali provavelmente para que existe que aquele porque também é uma só plataforma mais fácil ela depois provavelmente de uso para migrar cada um deles. Não, não dá para mudar só com depount a gente precisar duas falando. Tipo, ó, autoep não é implementar o person porque vocês falam que implementa person porque isso é o projetão. Então ou vocês pegam e entram lá dentro para entender como tem que ser reestruturado e a orgção de equipamentar. É acho que a gente prometi entrar, mas a gente também vai precisar do time. Mas mas desculpa e posar no meu anterior, não? Sim. Então o ponto é o person não é simplesmente implementar o person e não me sirve de nada isso.  
   
 

### 01:02:15

   
**Thiago Goncalves:** Aí os meers van a dedicar se implementar o person e depois vamos falar na sequência que também tem que tem que migrar o application que tem que ser diferente e vai falar c\*\*\*\*. O ponto é ou entramos para definir o que que a gente quer fazer como um todo ou não implementamos o person. não implementaria o personagia para implementar o person que a gente passe para eles a visão completa e por isso estamos falando que peguem auto equity e redefin a visão completa. aquela visão da anterior antes de claro porque se a gente pega e tal como está a arquitetura pede para os times da autoequipe que insan person lá dentro para usar operson eu já me estou condicionando ao que que vou fazer com a orquestração de dentro de auto estou falando que vou manter todo o resto. Porque se não vou manter todo o resto, então porque estou desplugando o perso negado para plugar o perso novo? Devo para entender? Então não acho que a estratégia tenha que ser pedir à tomar que implemente no person antes da gente tomar uma decisão sobre qual é a camis. Beleza. E o outro ponto só que era tinha ficado pendente da nosso último papo de usar countra sobre os dados sólidos.  
   
 

### 01:03:30

   
**Thiago Goncalves:** Então além de migrar as aplicações existentes, entendido nesse ponto, não seramente você vai querer migrar uma aplicação que pode morrer. Eh, mas fora isso já a questão dos dados históricos. A princípio a gente tá pensando em trazer também os dados históricos para ver se que vai entrar sem validação. É isso, eles entram na camada sem validação. E aqui a gente passa a ter um ambiente onde todo o dado vai est dentro da parção e as pessoas, né, eu acho que tem todas as informações necessárias. São parênteses, o que vai entrar em dados verificados são todos que estão em portfólio. São dados que a gente tem mais confiança desses dados. os dados que não estão em portfólio, a gente deixaria no naquela camada que a gente não tem confiança desses dados. Quem tiver cliente tá com a gente, a gente vai colocar, vai colocar verificado, vai forçar verificado. Exatamente. Mas a gente, acho que a ideia aqui é segue a mesma linha da questão. Eu não estou, eu estou afirmando que ele é verificado por conta de ser cliente. A gente tem o verificado porque ele autenticou contato e as pessoas eu tenho a minha eu tenho a minha conta com a aerolíneia.  
   
 

### 01:04:35

   
**Thiago Goncalves:** A aerolíia tem o meu passaporte. O passaporte ele eh faz o escaneo e tem a data de vencimento. Quando o meu passaporte está vencido, ele me pita lá para cara botar um negócio de não e a qual é o equivalente de isso ao que estão falando da migração? Eu vou pegar tudo isso que está no vai ter documento que está eh que está no obsoleto, vai ter geralmente tem estratégias de atualização para isso, né? já trabalhei num projeto. Assim, a gente trouxe históricos e aí depois começamos, a gente tinha um indicador que a gente monitorava o quanto que precisava estar verificado e aí a gente criava campanhas para entender quais dados são mais eficiente para vai virar o máximo falou que vai vir os que tinha agora o cara que era do Itaú. Entón quando abren a porta se poen saí todos menos por non não pode facer ese favor porque o marcos falou que non podemos atrasar a eu fico a sorpreso que o marcos não ve con cravata hoje podes facer ese favor quando abra não pode se já se sair aí uma forma eu acho que aqui o ponto também principal é tratar campo aacampo principal é tratar campo aacamp Aqui eu tenho, desculpa, eu tenho quando a gente olha o o foco que a gente olhar eu acho que isso, exatamente.  
   
 

### 01:06:06

   
**Thiago Goncalves:** Então deixaar um exemplo. O cara fou CPF e um nome que na época imaginamos que estava bem, agora vem para o CPF e se e se rodasse o mesmo pro verificação que rodaria agora bate na receita, vem com um nome diferente, eh, Cassor ou sei lá que o que seja, nãoé? Então isso deveria travar fazer essas verificações, corrigir ou não corrigir ou que seja. Exato. Acho que aqui é até tem casos que a gente já identificou como nome morto que eles chamam, né? Então a pessoa agora ela tem um novo nome, esse caso eu altero o nome, mas se eu já tinha o dado verificado na receita e a pessoa chega com um novo nome eh sem a gente ter uma forma de validação, a gente manteria validado na receita. Acho que esse é o grande ponto aqui, é olhar, cada campo vai ter uma regra específica. O campo de contato, ele é um campo com validade, então a gente precisa olhar para ele como a gente vai atualizando e mantendo o contato mais atualizado da pessoa. Por isso que eh quando eu falo que a gente vai tomar conta dos dados de pessoas e as outras aplicações vão eh só consumir, elas param de ter essa complexidade de olhar.  
   
 

### 01:07:16

   
**Thiago Goncalves:** A gente pode mandar para elas, olha, é sempre que você entregue algo legal para ele, não é aquele clássico, né? Se você não entregar algo legal, a a turma vai querer ter a sua, o seu repositoria de informação, informações eh quentas, não? Sim. E a claro aí o ponto é como podemos pegar o expertiz turma para garantir que o que a gente entregar para ele seja um produto bacana, né? É, a gente também tá entendendo para essa estratégia de garantir que um produtos realmente seja um change point para eles, é entender as dores principais que eles têm hoje com dados de dados de cadastro, né, digamos assim. que é, por exemplo, a questão de eh eles não conseguem colocar um auto complited na jornada com segurança, porque o dado pode estar errado. Aí aqui a gente, pô, a gente tem a marcação de um dado que é verificado. Por exemplo, no momento em que a gente tiver um dado verificado na receita, a gente pode mandar pra pessoa, eles fazem etapas de segurança como biometria antes de fazer essa essa jornada. Então, a gente tá tentando entender quais são as oportunidades que um cadastro Único Creditas traria. para amarrar isso na estratégia, que é a questão que você falou, eles eles alteram lá, mas eles alteram por conta de ganho, né? Então, jornadas de returning também. Então, tem vários outros pontos que a gente já mapeou e a ideia é começar a discutir com ele sobre essas oportunidades. Bom, como é? Tá todo acho acho que foi o tempo. Passou. Será?  
   
 

### A transcrição foi encerrada após 01:08:55

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
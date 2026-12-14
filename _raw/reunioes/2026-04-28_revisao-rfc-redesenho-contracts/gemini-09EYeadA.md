# ð Observações  

 abr. 28, 2026

## revisão RFC redesenho contracts

convidado [Natan Rodrigues De Oliveira](mailto:natan.oliveira@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [revisão RFC redesenho contracts](https://calendar.google.com/calendar/event?eid=N2lxdWcwaHFydTZxY3NzYW1nNXNjMTNoMmsgbmF0YW4ub2xpdmVpcmFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?usp=drive_web&tab=t.y7nrhh2cwxya) 

  
  

### Resumo

Reunião focada no redesenho da arquitetura de contratos, visando desacoplar jornadas e unificar APIs para produtos.  
  
**Arquitetura e APIs RFC**  
A equipe estabeleceu pilares para segregar jornadas no frontend e unificar APIs seguindo o padrão Creditas. Decidiu-se que a responsabilidade pela criação e edição de templates será das Unidades de Negócio.  
  
**Redesenho das jornadas**  
Proposta de separar as jornadas de revisão e assinatura, permitindo que as Unidades de Negócio controlem os fluxos via eventos. O novo modelo adota callbacks para confirmação e solicitações de assinatura.  
  
**Implementação e infraestrutura**  
Acordou-se avançar com a nova arquitetura mantendo o legado temporariamente para facilitar a migração futura. A transição para a infraestrutura da Fintech será avaliada após a consolidação dos novos componentes.

  
  

### Próximas etapas

  - \[Natan Rodrigues De Oliveira\] Mapear Discussão LAP: Mapear, finalizar, implementar discussão aberta sobre armazenar débitos na plataforma LAP.
  - \[Natan Rodrigues De Oliveira\] Adicionar Version: Incluir campo version no payload do recurso de assinatura.
  - \[Guilherme Malinski\] Ligar para Malô: Ligar para Malô esta semana para discutir interesse e priorização de migração para o Q3.
  - \[Guilherme Malinski\] Alinhar com Tati: Alinhar esforço mínimo de migração com Tati e equipe.
  - \[Guilherme Malinski\] Desenhar Roadmap: Ligar para Natan para desenhar roadmap, definir próximos passos, criar iniciativa e mapear ganhos.

  
  

### Detalhes

  - **Objetivo e Contexto da Reunião**: Natan Rodrigues De Oliveira convocou a reunião para discutir a Request for Comments (RFC) e alinhar os próximos passos para o desenvolvimento, com o objetivo de entregar a solução antes da "top Auto equity" para fornecer suporte imediato ([00:00:00](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.w6is2gqro5g1)). O problema central que a RFC busca resolver é o acoplamento da jornada no \*frontend\*, especificamente a tela de revisão de contrato e solicitação de assinatura, e a necessidade de redesenho das APIs de \*backend\* para seguir o padrão Creditas ([00:01:21](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.snp7y5p6mjow)). A RFC também aborda a segregação do \*frontend\* e a necessidade de alinhar a arquitetura de \*Contrix\* com a \*Fintech\* ([00:00:00](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.w6is2gqro5g1)).
  - **Problemas Atuais com a Arquitetura**: A arquitetura atual apresenta uma jornada de usuário acoplada em uma única tela de revisão e confirmação de contrato, o que impede evoluções como a assinatura em tela e a edição de informações pelo cliente ([00:01:21](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.snp7y5p6mjow)). No \*backend\*, há um desvio do padrão Creditas, e o gerenciamento de templates está complicado, especialmente para o \*auto equity\*, onde informações como templates e SMS estão \*hardcoded\* ([00:02:28](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.3fzy25yeecqv)) ([00:04:41](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.o41n2wgvxct4)). Para produtos como o consignado, o \*backend\* solicita a criação do contrato passando a maior parte das informações no \*request body\*, com poucas buscas em outras plataformas ([00:03:39](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.xg4734djx7p7)).
  - **Pilares Principais da RFC**: A proposta da RFC se baseia em três pilares principais: segregar as jornadas no \*frontend\* (separando a tela de revisão da experiência de assinatura), unificar e redesenhar as APIs do \*backend\*, e utilizar um \*platform ID\* (como o \*Lap ID\* ou um \*Contract ID\*) como identificador público em vez do número do contrato ([00:04:41](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.o41n2wgvxct4)). O uso do \*Lap ID\* foi debatido, e Renato Filippelli levantou a possibilidade de um contrato não se originar via \*LAP\*, sugerindo que o ideal seria um \*platform ID\* do domínio de contrato ([00:05:58](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.lw2bit8uftko)).
  - **Redesenho das APIs (Padrão e Recursos)**: O redesenho das APIs visa a adesão ao padrão, incluindo uma nomenclatura padronizada para criação, obtenção, edição, cancelamento de contrato e solicitação de pagamento. A assinatura é tratada como um sub-recurso para criar, buscar e cancelar a solicitação de assinatura, o que é importante para casos como o \*auto equity\* que precisa do link para envio via WhatsApp ([00:07:05](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.g4dqw59tsrjf)).
  - **Otimização do Request Body e Uso da LAP ID**: A equipe discutiu a redução do \*request body\* para o \*post contracts\*, onde as informações obrigatórias seriam a \*LAP version\* e as informações de débitos e políticas, que atualmente não estão totalmente disponíveis nas plataformas ([00:08:14](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.wcepknheiaf)). Renato Filippelli e Aurelio Saraiva confirmaram que as informações de débitos não estão atualmente na LAP, mas que há uma discussão em aberto para armazená-las lá, e que as políticas executadas (\*underwriting\*) podem ser obtidas via \*external ID\* (LAP ID) e não precisam ser requisitadas no \*body\*. Foi anotado que a remoção desses campos pode ocorrer conforme as Business Units (BU) se adaptem, sem a necessidade de criar uma V3 da API ([00:09:23](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.ljbcxhtyvvgl)).
  - **Payload do Sub-recurso de Assinatura**: O \*payload\* de assinatura foi bastante reduzido, utilizando o \*external ID\* (LAP) para solicitar a assinatura, incluindo o \*expiration date\* e documentos ([00:12:27](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.t4sug1oxw4fc)). A equipe planeja trafegar o \*Person ID\* e o canal de assinatura para cada participante, permitindo a seleção de canais diferentes (web, chat) e garantindo flexibilidade para futuras evoluções, como para \*auto fim\* ou \*home equity\* ([00:13:30](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.9da3mmgq3b15)). No entanto, foi observado que também está faltando incluir a \*version\* para o \*Person ID\* no recurso de assinatura, para garantir que o contato correto seja recuperado, especialmente se o contrato não depender da LAP ([00:15:54](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.ug32tgg2kf9a)).
  - **Responsabilidade pela Criação de Templates**: A equipe decidiu que a responsabilidade pela criação e edição dos templates de contrato deve ser da Business Unit (BU), pois elas detêm todas as informações ([00:17:11](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.5h8hg9cgaw5)). No entanto, houve um debate sobre quem avaliaria as alterações nos templates (como inclusão de campos), pois mudanças no HTML enviado pela BU podem quebrar a geração do contrato, sugerindo que o time de \*Contracts\* precisaria de uma avaliação mínima ([00:18:09](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.460ixitj5ldw)).
  - **Redesenho da Jornada Frontend e Desacoplamento**: Natan Rodrigues De Oliveira apresentou a proposta de desacoplamento da experiência no \*frontend\* em duas jornadas independentes: revisão e assinatura, visando permitir futuras evoluções ([00:19:26](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.hehmz53z2i0i)). Atualmente, o \*MFE\* é chamado imediatamente após o \*post contracts\* retornar 201, antes que o evento de \*contract generation completed\* finalize ([00:21:31](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.b9tji211xwbc)).
  - **Nova Proposta de Fluxo da Jornada de Revisão**: Na nova proposta, a BU esperaria pelo evento \*contract generation completed\* antes de chamar o \*MFE\*. Isso eliminaria a necessidade da tela de \*loading\* ou a reduziria para uma tela mais rápida, pois a integridade dos dados e a aprovação de crédito estariam garantidas. Para montar a nova tela de revisão (V2), o \*MFE\* faria um \*GET\* em \*contracts\*, e a BU forneceria \*custom props\* adicionais, como a data limite de expiração da assinatura ([00:22:40](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.6w7oubdg9lex)).
  - **Controle da Tela de Carregamento e Confirmação**: Henrique Luiz Sousa destacou que o time de \*Contracts\* deveria manter o controle da tela de carregamento, pois se a tela for chamada antes do contrato ser gerado, isso pode causar um erro na exibição, e é importante mostrar algo ao usuário durante o \*GET\* ([00:24:43](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.x5lky3tzpkkz)). Além disso, o botão de confirmação na tela de revisão não se comunicaria mais com o \*backend\* de \*BSP Contracts\*, mas sim atuaria como um \*on-click\* ou \*callback\* para alertar a BU de que o cliente aceitou, cabendo à BU solicitar a assinatura ([00:25:53](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.4jwk0j8lk9cb)) ([00:28:32](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.taedhcussiq3)).
  - **Segunda Jornada de Assinatura e Novos Status**: A segunda jornada de assinatura começaria quando a BU reagisse ao \*callback\* do aceite, solicitando o \*POST\* para criar o envelope de assinatura ([00:25:53](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.4jwk0j8lk9cb)). O contrato ganharia um novo status intermediário, \*signed\*, após a assinatura, pois o objetivo é desacoplar a assinatura da solicitação de pagamento. Após a BU receber o evento \*contract signature completed\*, ela poderia solicitar o \*issuance\* (solicitação de pagamento) ([00:27:15](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.mq8dpsblj4gz)).
  - **Integração com o Orquestrador e Estrutura Legada**: Discutiu-se a possibilidade de já incorporar os \*steps\* do orquestrador no novo modelo. Guilherme Malinski e Natan Rodrigues De Oliveira concluíram que nascer com essa dependência impediria que produtos como o consignado (que ainda não estão na estrutura do orquestrador) utilizassem a nova tela de assinatura ([00:32:02](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.75axitdefe7v)). Foi acordado seguir com a flexibilização para que as BU decidam quando executar os processos, o que permite que, no futuro, o orquestrador acione esses processos sem que o \*Contracts\* precise estar 100% amarrado a ele ([00:34:45](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.icsfyvmojtdv)).
  - **Ajustes e Argumentos para a Implementação Imediata**: A equipe concordou em avançar com o redesenho, com a ideia de manter o componente legado de Benefícios e \*Auto Equity\* intacto por enquanto. A motivação para as BUs migrarem para a nova arquitetura (novos \*endpoints\* e \*widgets\*) seria a funcionalidade de assinatura em tela ([00:30:40](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.tach08teol2z)) ([00:45:24](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.dnds911kopyj)). Henrique Luiz Sousa questionou o \*timing\* da implementação, mas Guilherme Malinski argumentou que é necessário implementar agora para evitar a criação de regras de negócio complexas para qualificar templates no lado do \*Contracts\*, dada a expansão de produtos como o \*top Auto Equity\* ([00:40:15](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.juuoyrf06bgd)) ([00:42:57](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.lkvgnee56rke)).
  - **Discussão sobre Migração de Infraestrutura (SCD para Fintech)**: Henrique Luiz Sousa provocou a discussão sobre migrar o projeto da estrutura SCD para Creditas simultaneamente ([00:41:26](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.4nmqhyqlri6p)). Renato Filippelli desaconselhou a criação de uma nova infraestrutura na \*Fintech\* em paralelo com a atual, pois isso duplicaria informações e complicaria a unificação, sugerindo que a transição seria mais fácil depois que todos migrarem para a nova arquitetura do \*Contracts\* ([00:46:20](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.euafwpg6at3s)). A equipe decidiu que, após o novo componente estar estável e consolidado, eles podem reavaliar a virada para a infraestrutura da \*Fintech\* ([00:48:25](https://docs.google.com/document/d/15Uycz5COZ9gGvpQ5dBRwXoS8wNoBXT_jEKk09EYeadA/edit?ouid=108913238464406425154#heading=h.6xbimsjsslnm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=grnHhY5hqi8Ixre-Mc38DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 28 de abr. de 2026

## revisão RFC redesenho contracts - Transcrição

### 00:00:00

   
**Natan Rodrigues De Oliveira:** Então tá. Eh, eu chamei essa reunião pra gente conversar cara a cara. Pera aí. Eh, chamei essa reunião pra gente conversar cara a cara sobre a RFC, acordar nos pontos que precisam ser acordados e partir pro desenvolvimento, né? É porque a ideia é a gente entregar ali antes de top Auto equity com objetivo de já dar essa esse suporte para eles, né? Inclusive foi o Edu de autoim ao auto, não sei, foi o Edu que entrou em contato falando sobre essa questão dos templates e que faz bastante sentido, né? Se a gente começar a colocar todos os templates de todos os perfis de Autoe equity e outros produtos também que vão começar a entrar, vai começar a ficar bastante complicado esse gerenciamento aqui dentro de casa, né? Eh, a RFC que eu que eu fiz lá, que eu mandei para todo mundo, ela trata sobre várias coisas, vários pontinhos. Eh, mas o principal é essa esse ponto do redesenho, né, das API, do back end e também da segregação ali do front. Mas ela, eu já aproveitei para pegar as últimas ADRs que a gente que a gente teve ali com Aurélio para poder também arrumar a nossa casa aqui, né?  
   
 

### 00:01:21

   
**Natan Rodrigues De Oliveira:** Eh, contrix era de BSP, BSP por ter, enfim, deve ter acontecido muitas coisas, mas eu acho que muito pelos motivos de ser bem segregado da Fintec, tanto do ponto de vista dos repositórios ali do GitHub, quanto também de infraestrutura, eh, talvez ela foi meio que para um caminho bem diferente do que a Fintec tava indo, assim, com relação à arquitetura mesmo, né? Então, eu já também já aproveitei para abordar isso, só que o ponto focal mesmo aqui é a questão das APIs e do front, né? arrumar dentro de casa, a gente pode fazer conforme vá aparecendo o tempo aí, né, a gente fica um pouco mais desafogado. Eh, pedir pro pro Cláudio montar aqui uma uma apresentação HTML, tá? Do que basicamente tá lá no RFC, a gente vai seguindo por ela para ser um pouco mais eh inxuto também. Então o problema no geral, né, a gente tem uma jornada acoplada no frontend, basicamente a gente tem uma tela, né, a gente pode reduzir o nosso componente a uma tela. A tela de revisão de contrato e confirmação de e solicitação de assinatura. Então na mesma tela, tem um botão ali, o cliente clica e já pede assinatura.  
   
 

### 00:02:28

   
**Natan Rodrigues De Oliveira:** Isso tem vários pors, né? eh bloqueia a gente de fazer as evoluções que eu ouvi aí no meio do caminho pelos corredores, de que talvez tenha nessa em ambas as telas uma evolução já muito concreta, que a Renata tá liderando ali, que a questão da assinatura em tela eh que precisa ser apartada, né? Muito porque a gente solicita assinatura e só no retorno da assinatura que a gente vai conseguir de fato o link ali da Click Sign. Então já é um porém, é um outro porém ali que eu vi a Érica, se eu não me engano, comentando sobre uma possível evolução da tela de revisão para que o cliente possa editar algumas informações. E eu vi pelos corredores também de que talvez essa tela poderia ir para outro time. Então, por conta desses todos porenses, faz sentido a gente desacoplar um pouco, né, essas jornadas para tornar essas evoluções um pouco mais eh factíveis, né? E também a questão do back end. de backend. Foi um alerta ali que o Renato e o Aurélio trouxe para mim, muito porque a gente tava fugindo bastante do padrão Creditas, né, do padrão da Fintec. Então, eh, primeiro talvez começar com esse redesenho, com essa adaptação das interfaces das nossas API, né?  
   
 

### 00:03:39

   
**Natan Rodrigues De Oliveira:** Adaptar as nossas API porque Acreditas eh tem como padrão. E a partir disso ficaria até um pouco mais fácil de segregar o front, tá? Então, hoje como é que funciona? Eh, o backend ele solicita a criação do contrato, passando bastante coisas ali. Isso para um produto que é o consignado, né? Ele passa tudo pelo request bar. Pouquíssimas coisas a gente busca nas plataformas, como em políticas, em pricing. Eh, hoje a gente também tem a V2, que é a nova esteira de autoecity. E a gente tem também, não está aqui, mas a gente tem, ah, tá, é, é esse, só que tem outro também, né? Eh, que também é um end point de auto equity. E cada end point tá fazendo um malabarismo ali para poder buscar as informações de acordo com o que recebe e de acordo com o que tem na Lap, né? E o microfront também tem que lidar com várias coisas ali, principalmente os dois principais que é do consignado. Eh, do consignado, a gente passa só a CCB e a partir da CCB a gente consegue buscar todas as coisas que tem aqui no backend.  
   
 

### 00:04:41

   
**Natan Rodrigues De Oliveira:** Então, a gente que sabe quais são os templates a ser usados, né? é um dos pontos que a gente quer remover. E o atual é que a gente tem que colocar muita coisa hardcoded ali, muito por conta do tempo para solicitação de assinatura de autoequity. Então, por exemplo, informação de SMS, informação dos templates, essas coisas, se eu não tô enganado, tá tudo hardcoded código, tá? E esse é um dos pontos que a gente não pode escalar de jeito maneira, beleza? Esse é um problema, esse é a problemática resumida, tá? E aí a proposta da RFC para além, né, da adequação das ADRs, eh, fica aqui em basicamente três pilares, que é a segregação das jornadas lá no frontend. Então, separar o que que é a tela de revisão de contrato, separar o que que é a experiência de assinatura. Esse é o primeiro ponto. Segundo ponto, eh, a gente poder unificar, eh, as nossas APIs, né, fazer um redesenho das nossas API do backend, que foi também o que eu comentei. E o terceiro ponto foi um ponto que o Renato trouxe, na verdade, pra gente, em vez de trafegar o o número do contrato como um identificador público para as outras plataformas, a gente usar um um plataforme ID.  
   
 

### 00:05:58

   
**Natan Rodrigues De Oliveira:** E aí, como eu eu não eu não achei uma motivação muito forte pra gente criar o nosso próprio, então talvez, perdão, então talvez usar o Láp ID eh já seja suficiente, tá? Esse um dos pontos aqui. Esses são os principais pilares aqui dessa RFC, tá? Então, o novo modelo do das API, já seguindo o padrão, Renato, manda aí.  
**Renato Filippelli:** Já vou causar.  
**Natan Rodrigues De Oliveira:** Pause.  
**Renato Filippelli:** Pode ser que a contrato não se origine através de LAP. Alguém me contou isso.  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** Um  
**Natan Rodrigues De Oliveira:** Esse é esse passarinho. É esse esse papo ainda não chegou em mim.  
**Renato Filippelli:** passarinho.  
**Natan Rodrigues De Oliveira:** A gente pode discutir isso. Então, se não for via LAP, talvez um contract, né, seja na forma de do  
**Renato Filippelli:** É, eu acho que o ideal aí seria um plataforma edi do do domínio de de contrato mesmo.  
**Natan Rodrigues De Oliveira:** contrato. Perfeito.  
**Renato Filippelli:** Acho que o caminho ideal.  
**Natan Rodrigues De Oliveira:** Fechou. Fechou. Aí se isso for verdade, né, pro futuro, a gente já tá mais preparado também.  
   
 

### 00:07:05

   
**Natan Rodrigues De Oliveira:** Beleza. É um ponto a se considerar.  
**Renato Filippelli:** Aí você falou da falta do motivador. Trouxe o motivador.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Renato Filippelli:** Se vai acontecer ou não, não sei também. Yeah.  
**Natan Rodrigues De Oliveira:** Não, beleza. É um, mas é um ótimo ponto. Eh, então falando sobre as API, eh, mais aderentes ali, ass, né? Então, a gente tem uma uma nomeação um pouco mais padronizada, né, para criar contrato, para pegar contrato dado o plataforma ID, né, no caso eu coloquei externo pensando na LAP para fazer edição de contrato, isso aqui a gente fala um pouco mais para frente, para fazer cancelamento de contrato, que hoje é muito usado por autoequity. e para fazer solicitação de pagamento, que, né, de acordo com a evolução aí da dos da orquestração, eh, vai ser natural, né, vai ser inerente ali a a ao fluxo e a assinatura como um subrecurso. Então, eh, para criar assinatura, né, para solicitar assinatura, no caso, para buscar a assinatura, esse cara mais autoequit ali para pegar o link e mandar pro cliente via WhatsApp e para fazer o cancelamento de uma assinatura, né?  
   
 

### 00:08:14

   
**Natan Rodrigues De Oliveira:** Hoje a gente também precisa desse use case. Beleza? Aqui basicamente o que eu falei, eh, só para terminar o ponto do backend, já a gente parte pro ponto principal, né, que é a jornada. Mas para falar do request bar foi um ponto que também levantaram eh pra gente acertar exatamente o que que vai ter, o que que não vai ter. Então por enquanto a proposta é, né, a gente poder fazer o content negotiation via header accept. Então esse esse V2, né, essa evolução do post contracts seria já via accept. Aqui a gente reduziu bastante o request bar, então a gente tem as informações obrigatórias ali da LAP, todo contrato teria que mandar isso. Lap versão é o ponto. E aí por enquanto a gente também iria pedir eh a questão dos débitos a ser mandados via request bar e também a questão das políticas, né? Eh, atualmente a gente não tem essas informações nas plataformas e não sei como é que seria a evolução disso. Eu acho que não tem uma definição.  
**Aurelio Saraiva:** Так.  
**Natan Rodrigues De Oliveira:** Então, até a gente ter definição, a gente pode trabalhar com esse request bar e assim como tá lá nas ADRs também, se a gente precisar remover porque foi para alguma plataforma,  
   
 

### 00:09:23

   
**Aurelio Saraiva:** Ja.  
**Natan Rodrigues De Oliveira:** a gente pode consultar a partir da LAP, a gente pode ir removendo mesmo, né? Não precisa criar um V3 para isso. Conforme as B vão se adaptando, a gente vai fazendo a adaptação aqui do nosso lado também. Alguém levantou a mão?  
**Renato Filippelli:** Fui eu.  
**Natan Rodrigues De Oliveira:** Renato,  
**Renato Filippelli:** A gente não tem hoje na Lap essa questão de débitos. Tenho dúvidas.  
**Natan Rodrigues De Oliveira:** eu também tenho dúvidas.  
**Aurelio Saraiva:** Não tem Renato. Cheguei, gente. Tudo bom? Desculpa atrasei.  
**Natan Rodrigues De Oliveira:** E Arurélia.  
**Renato Filippelli:** Eu  
**Aurelio Saraiva:** Eh, não tem, a gente tem uma uma description aberta para inserir a circumação, se eu não me engano, acho que foi você que criou, Renato, inclusive,  
**Renato Filippelli:** não lembro disso.  
**Aurelio Saraiva:** se não foi, é, eu não lembro agora. Acho que tem uma discussion, tá aberta pra gente armazenar essa informação lá, tá?  
**Renato Filippelli:** Вот.  
**Aurelio Saraiva:** Eh, mas a gente nunca finalizou ela de fato, tá?  
   
 

### 00:10:16

   
**Aurelio Saraiva:** Porque nunca eh a gente precisou ter essa informação ainda, ou seja, não tinha us pra gente implementar isso de fato, tá? Eh, mas deveria estar na lap também uma lista de débitos lá, tá? A gente vai precisar isso no Autocket ali para colocar os débitos veiculares, débitos de outros empréstimos e que coisas assim, sabe?  
**Renato Filippelli:** Boa. Aí a parte do underwriting,  
**Natan Rodrigues De Oliveira:** Ка.  
**Renato Filippelli:** eh, hoje a gente, na verdade assim, decision tem o pelo LAPID, é possível obter todas as políticas que foram executadas.  
**Natan Rodrigues De Oliveira:** Era  
**Renato Filippelli:** O que que seria esse campo underwriting, por a gente tá precisando receber isso?  
**Natan Rodrigues De Oliveira:** mais pensando em benefícios, mas por exemplo eu não sabia que dava para buscar pela Lap. Então pode ser que seja um campo a eh candidato a remoção, né?  
**Renato Filippelli:** Na verdade assim, é pelo external ID, então até benefícios talvez através do BPL, no que eu não sei se tá, eu não lembro,  
**Natan Rodrigues De Oliveira:** P.  
**Renato Filippelli:** eu acho que ainda tá BPL lá ou não, a gente mudou para Lap, na verdade.  
**Aurelio Saraiva:** Que que que é o under pode repetir?  
**Renato Filippelli:** Foi Lap mesmo.  
   
 

### 00:11:25

   
**Renato Filippelli:** É aqui era um campo no request body para para ser enviado as informações de  
**Aurelio Saraiva:** Tá.  
**Renato Filippelli:** políticas executadas. O que eu tô comentando é que a gente já consegue através do external ID obter isso direto de  
**Aurelio Saraiva:** Ah, tá.  
**Renato Filippelli:** 10.  
**Aurelio Saraiva:** Isso é tanto de 10 quanto de de crédito experiência, tá? Eh, pelo Externad, você deveria informar a LAP e retornar todas as políticas eh todas as política daquela daquela lápita que foi executada.  
**Renato Filippelli:** Aí eu entendo que isso poderia ser obtido e não requisitado. O Nat obtido no caso com base no external de trafegado,  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Aurelio Saraiva:** É,  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** Tô anotando aqui. Perfeito, gente. Muito bom.  
**Aurelio Saraiva:** eu achei a discus ali, tá? Eu não foi você não, que Renato que criou,  
**Renato Filippelli:** Вот.  
**Aurelio Saraiva:** falei na verdade fui eu. Mas está lá, tá? Tem uma discurso pra gente armazenar as informações de débitos na na lápid, tá?  
   
 

### 00:12:27

   
**Aurelio Saraiva:** Só precisa evoluir ela e a gente pode armazenar ela essa informação, tá? Criar essa informação é bem simples ali,  
**Natan Rodrigues De Oliveira:** Legal.  
**Aurelio Saraiva:** tá? Natan, a gente pode mapear aquela description, né? E se for o caso,  
**Natan Rodrigues De Oliveira:** Ah,  
**Aurelio Saraiva:** já finaliza ela, implementa ela e aí você nem precisa considerar essa informação aí,  
**Natan Rodrigues De Oliveira:** pô, legal. Então, o nosso request bar tá tendendo cada vez mais a voltar a application em versão,  
**Aurelio Saraiva:** né?  
**Natan Rodrigues De Oliveira:** lapersão. Muito bom. Muito bom. Eh,  
**Aurelio Saraiva:** Sim.  
**Natan Rodrigues De Oliveira:** então eu coloquei aqui basicamente como é que ficaria, né, caso a gente precisaria desses dois campos, eh, porque a gente não tem, até então eu não sabia que a gente tinha acesso via plataformas, então pela Lap a gente conseguiria tudo, né, o produto, as contas, eh, todas as informações ali de garantia, eh documentos, por aí vai, tá? Seria por aí. Eh, indo pro próximo payload aqui, que seria o subcurso agora de assinatura, a gente conseguiu enxugar bastante, né, colocando externoid aqui como como a própria LAP.  
   
 

### 00:13:30

   
**Natan Rodrigues De Oliveira:** Então, você solicita uma assinatura para LAP. Eh, coloquei o expiration date aqui na raiz desse objeto, então ele fica ele fica como propriedade do envelope, né? Os documentos também. Eh, deu uma reduzida aqui bastante, ficamos apenas com template, com os assinantes, né? No caso, a gente traficava, a gente traficava bastante a role do participante. Eh, então, por exemplo, aqui era proposer, guaranter, essas coisas aí. Então, acho que faz sentido a gente começar a trafegar o Person ID mesmo e o canal de cada participante. Então, agora a gente também vai dar opção ali para cada template, para cada participante, um canal devido a aquele participante poder assinar, né? Isso também é um ganho aqui para para dentro de casa, porque futuramente, caso a gente precise, né, ali com autofim, com home equity, diferentes canais, a gente já vai ter, não vamos precisar se preocupar com evolução. Beleza? Eh, a ideia é que a BU fornecesse todos esses  
**Renato Filippelli:** É uma dúvida.  
**Natan Rodrigues De Oliveira:** pontos.  
**Renato Filippelli:** Hoje em teoria lá a Person a ID tá dentro da LAP, então já poderia ser obtido também não e não tá trafegado esse person ID, certo?  
   
 

### 00:14:46

   
**Renato Filippelli:** Só poderia, talvez, somente a seleção do do canal que que vai ser solicitado a  
**Natan Rodrigues De Oliveira:** É, é só o ponto aqui que eu que eu observei,  
**Renato Filippelli:** assinatura.  
**Natan Rodrigues De Oliveira:** né? Se eu não ter o signer, como é que eu vou, como é que eu iria trelar o canal de assinatura?  
**Renato Filippelli:** Não, beleza. Eh, acho que essa parte do canal de fato deve existir, mas o person você já tem na LAP em teoria.  
**Natan Rodrigues De Oliveira:** Mas, mas assim, se se eu tenho mais de um participante para assinar, eh, como que eu vou descobrir qual o canal de cada participante?  
**Renato Filippelli:** Talvez por tipo, por ro de participante, você informar qual que é o canal, é só perguntar para BU, né? Qual que é o canal? Por exemplo, o principal, que é o a pessoa que tá pedindo, vai ser o canal tal.  
**Aurelio Saraiva:** Eh,  
**Renato Filippelli:** Ah,  
**Aurelio Saraiva:** eu acho que tem que especificar,  
**Renato Filippelli:** é.  
**Aurelio Saraiva:** tá? Eu acho que nem sempre a gente vai conseguir ter pelo pela autenticação, tá? Porque é o seguinte, a gente pode ter um agente aí trabalhando, eu posso estar em canais diferentes, eu posso ter um agente trabalhando tanto na web quanto na no chat.  
   
 

### 00:15:54

   
**Aurelio Saraiva:** Aí eu não consigo diferenciar esse esses dois  
**Henrique Luiz Sousa:** É,  
**Aurelio Saraiva:** aí.  
**Henrique Luiz Sousa:** e tem aquele detalhe que você comentou também, Renato, eh, de o contrato eh em algum momento poder não ser pela Lap, né?  
**Renato Filippelli:** Sim, eu dei o contexto aqui, Auréliia, sobre um pouco antes de você entrar que o Natan tinha comentado de que ele não tinha visto uma necessidade de ter um plataforma ID para BSP Contract, que poderia se utilizar LAAP, mas aí eu comentei por cima que em algum momento a gente pode não ter a LAAP para fazer um contrato.  
**Aurelio Saraiva:** Sì. É, eu poderia usar contract para assinar qualquer contrato, né? Não só eh uma proposta,  
**Renato Filippelli:** Aí eu falei do passarinho,  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** o passarinho chegou, o passarinho me contou, eu lembro que foi Oregou isso comigo.  
**Aurelio Saraiva:** Hum.  
**Renato Filippelli:** Então vamos lá recapitulando, talvez eh a versão de Person tá faltando ainda,  
**Natan Rodrigues De Oliveira:** A versão de person. A versão de  
**Renato Filippelli:** porque só o Person ID não,  
**Natan Rodrigues De Oliveira:** person.  
**Renato Filippelli:** a gente não consegue de fato saber qual que é a versão que a gente vai precisar pegar o contato.  
   
 

### 00:17:11

   
**Renato Filippelli:** Faz sentido, Ora?  
**Aurelio Saraiva:** Não, a versão, a versão não precisa porque a versão tá na lap,  
**Renato Filippelli:** Então,  
**Aurelio Saraiva:** né?  
**Renato Filippelli:** mas a gente não pode ser 100% amarrado da láp. A ideia aqui a  
**Aurelio Saraiva:** Ah, tá. que aqui tá aqui na verdade eu vou tá eh se eu tiver modelo  
**Renato Filippelli:** gente  
**Natan Rodrigues De Oliveira:** M.  
**Aurelio Saraiva:** assinatura sem  
**Renato Filippelli:** sem Person ID,  
**Aurelio Saraiva:** Sim.  
**Renato Filippelli:** o version desse  
**Natan Rodrigues De Oliveira:** Perão de ver,  
**Renato Filippelli:** person.  
**Natan Rodrigues De Oliveira:** é, tá faltando version aqui, então, né? Anotei aqui, tá?  
**Aurelio Saraiva:** Угу.  
**Natan Rodrigues De Oliveira:** Adicionar o version no recurso de assinatura. Fechou, gente. E aí a ideia, um outro ponto aqui também que é muito importante, a gente fica dependente da BU, tá? A ideia aqui é colocar essa responsabilidade paraa BU, uma vez que ela detém, aí ela é o de todas essas informações.  
**Renato Filippelli:** Tá? Eh, na prática a gente cria um template na solução de BSP,  
   
 

### 00:18:09

   
**Natan Rodrigues De Oliveira:** Beleza?  
**Renato Filippelli:** né? Mas assim, mesmo que acontece em Price Minto, em política, hoje a gente abre um ticket para pedir a criação de uma eh de cadastrar uma nova política. Eu acho que isso também se aplicaria  
**Natan Rodrigues De Oliveira:** Não, aqui quem quem cria mesmo é a própria BU.  
**Renato Filippelli:** aqui.  
**Natan Rodrigues De Oliveira:** A gente só auxilia ali caso eles necessitem, mas eles que criam, eles que editam os templates.  
**Renato Filippelli:** É isso trazendo no mão mão na massa. Isso era uma dor pra gente que a gente não tinha nem noção do que que era para fazer, tá? Talvez a gente possa evoluir isso em conversas futuras, porque quem vai usar precisaria ter esse contexto ou o próprio time de contracts poderia atuar na criação desses templates,  
**Natan Rodrigues De Oliveira:** Eh, não pode crer. Eh,  
**Renato Filippelli:** sabe?  
**Natan Rodrigues De Oliveira:** era um ponto de discussão que a gente tinha aqui mesmo, mas, por exemplo, eh, essa questão de criação e edição é só um é só um post ali, basicamente que a gente usa pelo Postman. E aí a gente não queria ficar responsável pelo conteúdo do HTML que é enviado aqui pra gente. Por isso que a gente só meio que provia, né, esse esses end points na via PMA e a BU que cuidava do  
   
 

### 00:19:26

   
**Renato Filippelli:** Mas, por exemplo,  
**Natan Rodrigues De Oliveira:** resto.  
**Renato Filippelli:** se a BU quer incluir um nome do filho,  
**Aurelio Saraiva:** Что?  
**Renato Filippelli:** quem que vai avaliar se tem essa informação e se não vai quebrar a geração de contrato?  
**Natan Rodrigues De Oliveira:** É, aí é um  
**Renato Filippelli:** Eu acho que por isso precisa ter pelo menos uma avaliação do de  
**Natan Rodrigues De Oliveira:** ponto  
**Renato Filippelli:** quem provou o serviço Mas aqui a gente tá saindo um pouquinho  
**Natan Rodrigues De Oliveira:** não. Beleza. Eh, fechou agora o front. É, eu achei que eu ia falar do Não, eu tenho que falar do front, pô. Pera aí, gente, rapidão. Problemas técnicos. Eu vou abrir aqui o Figma. Vocês estão vendo a tela toda, né? Eu vou abrir aqui o Figma. e deixar lado a lado aqui. Bom, então, falando da experiência como um todo, como que eu pensei aqui, eu gostaria da da revisão de vocês, que é o seguinte, né? Como a ideia é separar, deixar as telas, as experiências totalmente independentes entre si, tanto para orquestração, para futuras evoluções, que eu já comentei lá no começo, eh a gente teria essa forma aqui, né?  
   
 

### 00:20:39

   
**Natan Rodrigues De Oliveira:** Hoje, como é que funciona hoje? Basicamente é uma tela. Érica, eu até ia comentar contigo que parece tem um uma layer aqui verde,  
**Erika Miwa Takahama:** Tem uma, é que tem uma outra versão.  
**Natan Rodrigues De Oliveira:** mas controles  
**Erika Miwa Takahama:** Você consegue, eh, ligar os controles laterais.  
**Natan Rodrigues De Oliveira:** laterais.  
**Erika Miwa Takahama:** É,  
**Natan Rodrigues De Oliveira:** Que que isso?  
**Erika Miwa Takahama:** você escondeu, né, o as duas laterais,  
**Natan Rodrigues De Oliveira:** Ah, tá  
**Erika Miwa Takahama:** direita e esquerda. É, eh,  
**Natan Rodrigues De Oliveira:** sim.  
**Erika Miwa Takahama:** clica nesse V1 assinatura em tela em no lado de esquerdo.  
**Natan Rodrigues De Oliveira:** Ah, boa, boa, boa.  
**Erika Miwa Takahama:** É isso.  
**Natan Rodrigues De Oliveira:** Valeu, viu? Eh, aqui é o exis. É, então aqui basicamente foi aquilo que eu comentei, né? As tela, os outros componentes aqui, eles são bem eh orbitais, né? E a gente só tem uma tela, né? Que é a tela de revisão. Todas essas informações vêm de contracts mesmo pelo end point get.  
   
 

### 00:21:31

   
**Natan Rodrigues De Oliveira:** E a gente tem um botão aqui de confirmar a solicitação que vai solicitar a assinatura. Hoje para consignado é só a CCB porque a gente já tem todas as regras dentro do do backend. e para auto equity, eh, hardcoded, a gente colocou lá no código mesmo quais eram os canais, tudo mais, uma coisa que a gente tem que evoluir. E agora, né, como é que seria pelo menos para essa primeira para essa primeira proposta? A BU vai, isso aqui continua, né? A BU solicita o post contracts passando ali todas as informações necessárias, aparentemente só a LAP version ou futuramente outras coisas que não a LAAP. a gente retorna a um 2011 quando a gente consegue pelo menos validar e pegar algumas informações na LAP, né, para fazer a validação do contrato de maneira síncrona. A gente monta a CCB, a gente monta todo o contrato eh buscando nas plataformas e a gente enviaria o cont generation completed. A partir daí, e aqui tá uma quebra, né, da experiência atual, porque a BU, assim que ela recebe esse 2011, ela já chama o MFE. Aí a gente mostra essa tela aqui de carregamento, né, enquanto esse A5 não finaliza.  
   
 

### 00:22:40

   
**Natan Rodrigues De Oliveira:** Então a ideia aqui é pelo menos a gente a APU poder esperar esse computer para depois chamar o MFE. Eh, por quê? Porque facilita o nosso trabalho aqui, né? A gente teria uma tela menos para se preocupar. Eh, mas eu não sei o quão o quão isso quebra, tá? Toda a experiência. Por isso que eu queria a revisão. Mas para essa primeira proposta aí eu não precisaria nem da tela de de loading, né? Ou apenas ali um load rapidinho só para ter. Mas a PU só chamaria o widget a partir do completed porque a gente garante que todas as informações estão completas ali e que a análise de crédito foi aprovada também. Eh, o MFE faria um get no contracts para montar essa tela aqui. A gente tá falando da nova experiência, então vou paraa V2 aqui para montar essa tela aqui que vocês já conhecem. No entanto, a gente pediria aqui alguns custom props, né? Hoje a gente já pede ali a questão do chat da Trial, se não me engano, eh, pra última tela ali de da Click Sign, né?  
   
 

### 00:23:45

   
**Natan Rodrigues De Oliveira:** né? Veja no seu e-mail, veja no seu SMS, mas a gente pediria outras coisas também, como não sei se pro Type, porque a gente tem também no backend, mas, por exemplo, isso foi um ponto eh que foi levantado ali pelos testes de Autoecut. Essa data aqui é a data de validação da da assinatura, né? A data limite de assinatura, expiração da assinatura. E a gente só tem acesso a essa data no segundo end point, que é no segundo momento, na segunda jornada. Então, a BU poderia mandar pra gente também via custom props, já que eles já vão mandar pra gente viapo, eles também podem eh imputar aqui no nosso custom props, tá? E aí a tela se mantém basicamente a mesma coisa, adicionando essa custom props aqui solicitada pela BU. Gente, eu mensurei mal aqui a a agenda e já vai dar o nosso tempo, mas eu vou continuar aqui, tá? E aí, quem puder continuar também, por favor. Beleza. Alguém levantou a mão?  
**Henrique Luiz Sousa:** Eu eu levantei, eu tenho só um comentário com relação à tela de loading que a gente vai eh se a  
   
 

### 00:24:43

   
**Natan Rodrigues De Oliveira:** No.  
**Henrique Luiz Sousa:** gente retira essa essa tela eh e se alguém chamar antes daquele evento, né, de de contract generated, a gente vai pode ter algum problema na hora de exibir, né? Então eu acho que nós deveríamos manter o controle disso ainda. E se chamou a nossa tela antes de tá pronto no no estado, a gente deixa essa tela de carregando, senão teria que dar um erro na nas chamadas, né?  
**Natan Rodrigues De Oliveira:** Não, de fato não. Isso sim, Henrique, de fato, você tá correto. Até porque a BU, deixa eu ver se a gente lança, tem uma segunda validação. Pra gente mostrar essa tela, tem que tá no status proposit e tem a validação da análise de crédito, tá? Eu não sei se hoje a gente condiciona esse competit para análise de crédito aprovada. Eu acho que sim, mas por exemplo, ah, faz sentido, faz sentido que você comentou, a gente primeiro precisa pegar e durante esse get é importante mostrar alguma coisa pro usuário, né? Faz sentido. E aí paraa segunda jornada de assinatura assim, ah, tem um ponto aqui, né? O usuário revisa e confirma.  
   
 

### 00:25:53

   
**Natan Rodrigues De Oliveira:** Eh, e aí uma outra mudança também do widget que eu pensei, esse botão não mais se comunica com back end, até pra gente tirar o acoplamento com BSP Contracts. Se ela, se essa tela for evoluir, se essa tela mudar ali de squad e tudo mais, a gente não mais trafegaria essa informação pro BSP Cont, até porque o que importa pra gente a partir de aqui é a solicitação de assinatura. como a BU que vai fazer a solicitação de assinatura, essa tela seria só um onite, seria só um callback para mostrar ali pra BU que o cliente aceitou, que o cliente confirmou a solicitação. Isso também é um outro ponto de alteração ali, tá? Eh, segunda jornada, então, assinatura. A partir de ser um complite, a a BU pode reagir, né, a esse callback, fazendo justamente o post pra gente. Com esse post a gente continua basicamente as mesmas coisas, tá? cria envelope, retorna 2011, eh, manda paraa LAP que tá pending. Assim que a gente recebe o evento lá do SGM, eh, a gente trafega o contract, ah, não, perdão, a gente trafega para cá, a BU escuta, né, esse evento do pending e assim ela chamaria a nossa tela de assinatura em a nossa experiência de assinatura em tela, que aí já é o que a gente tá que a gente tá desenvolvendo agora, né?  
   
 

### 00:27:15

   
**Natan Rodrigues De Oliveira:** Então ficaria mais ou menos assim a partir do cont signature pending. Assim que o cliente assinou também tem se mantém, né, os mesmos eventos traficados ali via SGM para nós. Eh, a gente teria um novo status pro contrato signed. Uma vez que a gente quer também desacoplar a assinatura da solicitação de pagamento, a gente precisa colocar esse status intermediário. Atualmente, como a gente iria direto da assinatura paraa solicitação de pagamento, né, de maneira automática, a gente nem tinha a representação desse status, então agora teria. Então o contrato vai paraa signed, assim que a BU recebe o contract signature completed, ela poderia solicitar então o issuance, que aí é a ideia do contrato ir para para esse CD, para ser bancarizado de fato, para ser pago, né, formalizado e pago. Renato, manda aí.  
**Renato Filippelli:** Pra gente assinar, a gente precisa de um contrato,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** porque tá sendo componente à parte aí. E daí a gente consiga assinar antes, mas nesse momento ainda não.  
**Natan Rodrigues De Oliveira:** Um componente à parte que a gente consiga assinar antes. Como assim?  
   
 

### 00:28:32

   
**Renato Filippelli:** Eu falei duas coisas e pensei na terceira. Na verdade é assim,  
**Natan Rodrigues De Oliveira:** Hã,  
**Renato Filippelli:** hoje tem um onboard em BSD contract, certo?  
**Natan Rodrigues De Oliveira:** isso que esse cara  
**Renato Filippelli:** Eh,  
**Natan Rodrigues De Oliveira:** aqui  
**Renato Filippelli:** e ele pode ser executado sem precisar de um, de uma ação do usuário, por exemplo.  
**Natan Rodrigues De Oliveira:** sim.  
**Renato Filippelli:** Ele não precisaria ver a tela de clicar no botão da tela que tá sendo desacoplada do back end  
**Natan Rodrigues De Oliveira:** Não, não, isso é, isso é anterior. Eh, quem faz é a BU. Aí depois que cria o contrato,  
**Renato Filippelli:** ali.  
**Natan Rodrigues De Oliveira:** a BU chama o nosso MFE. Então, a premissa que a gente tem é que o nosso MFE só é chamado quando o contrato já existe.  
**Renato Filippelli:** Mas que esse eh qual é a ação desse botão de confirmar  
**Natan Rodrigues De Oliveira:** Hoje,  
**Renato Filippelli:** embaixo?  
**Natan Rodrigues De Oliveira:** hoje ele solicita assinatura, mas aí a ideia é colocar no onite. Esse on seria um aviso paraa BU para ela poder solicitar assinatura e não mais a gente, né? Aí a BU que solicitaria a assinatura.  
   
 

### 00:29:42

   
**Renato Filippelli:** Então, na prática, eu não precisaria nem formar essa tela e eu não quiser informar o resumo,  
**Natan Rodrigues De Oliveira:** É, a gente é se a gente não quiser,  
**Renato Filippelli:** por exemplo.  
**Natan Rodrigues De Oliveira:** realmente não precisa. Depois do Pix ali,  
**Renato Filippelli:** Não, beleza.  
**Natan Rodrigues De Oliveira:** né? Já pode solicitar.  
**Renato Filippelli:** É só pensando se de fato tá sendo desacuplado.  
**Natan Rodrigues De Oliveira:** Aham. Aham.  
**Renato Filippelli:** Então, sei lá, por algum motivo, se a gente quiser colocar isso logo depois da seleção de proposta lá na frente mesmo, na verdade nem precisa da tela, né? Se a gente quiser executar a assinatura de contrato em qualquer  
**Henrique Luiz Sousa:** É,  
**Renato Filippelli:** momento,  
**Henrique Luiz Sousa:** depois do contract generated, pelo que eu entendi, já poderia ir paraa assinatura, né? É.  
**Renato Filippelli:** e a gente consegue editar o contrato, vai ter um recurso de delite ou de petmações do  
**Natan Rodrigues De Oliveira:** Sì. É uma evolução que a gente vai  
**Renato Filippelli:** contrato? É,  
**Natan Rodrigues De Oliveira:** ter.  
**Renato Filippelli:** acho que aí sim ficaria, eu entendo que ficaria flexível paraa BU decidir se se pode solicitar assinatura antes ou não e até gerenciar isso,  
   
 

### 00:30:40

   
**Natan Rodrigues De Oliveira:** Bora.  
**Renato Filippelli:** tá? Eu ia perguntar uma outra coisa, na verdade. A gente tá indo na esquema de step ser gerenciado pelo orquestrador ou não?  
**Natan Rodrigues De Oliveira:** Então, por enquanto eu mantive os steps do contracts que já existem hoje.  
**Renato Filippelli:** Eh, minha outra pergunta, vai impactar a BU de benefícios essas ajustes,  
**Natan Rodrigues De Oliveira:** Não,  
**Renato Filippelli:** né?  
**Natan Rodrigues De Oliveira:** a ideia é que a gente mantenha o componente legado, né, que tá hoje em produção, benefícios e autoe equity, ele vai se manter da mesma forma que ele já existe hoje, né? Aí essa nova experiência eh vai ser end points novos, vai ser uma coisa apartada. E aí a motivação que a gente vai dar para as BUUS para fazer a migração é a tela de assinatura. Então, se a BU quer assinar pela tela, até para agilizar ali o contrato e tal, eh, ela vai ter que entrar na nova esteira, né? Nova esteira de plataformas e vai ter que se adequar também aqui esses novos end points do contracts.  
**Renato Filippelli:** M.  
**Natan Rodrigues De Oliveira:** Então, a gente não quebra nenhuma experiência. Beleza.  
**Renato Filippelli:** Eh, eu não, eu não sei se na parte,  
   
 

### 00:32:02

   
**Natan Rodrigues De Oliveira:** Ah,  
**Renato Filippelli:** desculpa, eu tô pensando,  
**Natan Rodrigues De Oliveira:** não pode  
**Renato Filippelli:** não sei se na parte ali do Você não daria para incluir no os steps do orquestrador  
**Natan Rodrigues De Oliveira:** passar.  
**Renato Filippelli:** nesse novo modelo.  
**Natan Rodrigues De Oliveira:** Não. Ô, R. É, como é uma coisa nova, eu acho que dá, cara. É  
**Renato Filippelli:** Mas assim, vamos pensar,  
**Natan Rodrigues De Oliveira:** que  
**Renato Filippelli:** talvez isso gere outra dependência que os produtos precisem estar novo orquestrador também,  
**Natan Rodrigues De Oliveira:** então é que quando Hum.  
**Renato Filippelli:** né?  
**Guilherme Malinski:** É isso que eu ia falar.  
**Natan Rodrigues De Oliveira:** Mano, manda  
**Guilherme Malinski:** É porque se a gente adapta para ser step exclusivo do orquestrador,  
**Natan Rodrigues De Oliveira:** aí.  
**Guilherme Malinski:** né, tipo orientado ao orquestrador aqui essa nova experiência, por exemplo, consignado não ia conseguir migrar sem que tudo estivesse pronto, porque eles ainda não estão na estrutura de orquestrador lá,  
**Renato Filippelli:** He.  
**Guilherme Malinski:** né? Home, é que não entra, mas enfim, home, autofim, tipo, todo mundo que ainda não tá na estrutura de orquestrador não ia conseguir usufruir da tela por conta dos steps,  
   
 

### 00:32:48

   
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** né, que aí a gente não ia ser, a gente não ia ter o nosso gerenciamento, né? Seria a estrutura de orquestrador. Aí não sei, sabe? Tipo, eu não sei o esforço da gente incluir do Não sei, sabe?  
**Natan Rodrigues De Oliveira:** Oi, gente, é que eu tô um pouco por fora dessa questão de orquestrador.  
**Guilherme Malinski:** Acho que é,  
**Natan Rodrigues De Oliveira:** Quando vocês falam orquestrador, para mim é nova esteira,  
**Guilherme Malinski:** mas é,  
**Natan Rodrigues De Oliveira:** mas uma coisa não tá.  
**Guilherme Malinski:** mas é tipo, é que assim, todos os produtos em algum momento,  
**Renato Filippelli:** M.  
**Guilherme Malinski:** Nathan, eh,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Guilherme Malinski:** eles vão ser feitos pelo orquestrador.  
**Natan Rodrigues De Oliveira:** Perfeito.  
**Guilherme Malinski:** Então, cada jornada lá, vamos consignado, que é o que tá mais fresco para você. hoje consignado, tem o seu próprio sistema de chamar as telas, falar: "p\*\*\*, agora eu quero assinatura, agora eu quero validar o Pix, eu quero fazer isso." Em algum momento vai chegar o time da orquestrador, que é o time do Renato, outro time dele com a o outro pessoal lá, o Renan também, e vai implementar o orquestrador em cima do consignado.  
   
 

### 00:33:49

   
**Guilherme Malinski:** Então,  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** vai fazer lá o que tem que refazer. Eu não sei se tá assim hoje, tá? Posso estar falando muita besteira. Aí a gente vai construir o orquestrador em cima do fluxo do consignado. Isso visando ter uma experiência de todos os produtos aonde todos estejam ligados ao orquestrador, tá? E aí tanto contrax quanto biometria, documentoscopia, em algum momento eles vão ser acionados por esse step. Então eles mandam um step lá de contract generation pending, automaticamente ele chama a experiência de contracts aqui em tela pro usuário, sabe? Então hoje é tudo end point, certo?  
**Natan Rodrigues De Oliveira:** Ага.  
**Guilherme Malinski:** Consignado aciona um end point, ele chama a experiência, certo? Que eles têm hoje. Em algum momento não vai ser a chamada do end point, vai ser o evento lá no no orquestrador. Esse é um resumão assim, sabe? Muito louco, mas é só para dar um norte,  
**Natan Rodrigues De Oliveira:** Não entendi.  
**Guilherme Malinski:** mas seria mais ou menos assim, sabe? E aí a provocação do Renato é já nascer no esquema de orquestrador,  
   
 

### 00:34:45

   
**Natan Rodrigues De Oliveira:** Entendi.  
**Guilherme Malinski:** porque em algum momento a gente vai chegar lá, só que não vai ser agora.  
**Natan Rodrigues De Oliveira:** Não. Perfeito. Então, como como essa é uma experiência totalmente nova, eh, eu acho que dá, não dá não pra gente já nascer com com essa estrutura. Aí, re, principalmente você tá para fazer isso, principalmente para top ali, eh, pensando que no final de Q2 top já entraria por esses end points.  
**Renato Filippelli:** Quando você fala R, eu fico na dúvida,  
**Natan Rodrigues De Oliveira:** Renato, é Renato,  
**Renato Filippelli:** porque eu sei que tem outro re que na daily quase eu falei e não era.  
**Natan Rodrigues De Oliveira:** perdão.  
**Renato Filippelli:** Ainda bem que eu não falei nada. Eh, não sei, mas assim, meio termo, a gente já tá quebrando para possibilitar as BU fazerem a o deixar para as BUUS executarem os processos, né? Não tá mais 100% amarrado no MFE ou em BSP  
**Natan Rodrigues De Oliveira:** Isso aí.  
**Renato Filippelli:** Cont. Eu acho que a gente pode seguir assim. Eh, e aí se tiver de fato a orquestração eh desses outros produtos, as BUUS, em vez de se chamar por livre espontânea vontade, vai se chamar porque o orquestrador pediu,  
   
 

### 00:36:05

   
**Natan Rodrigues De Oliveira:** Mandou.  
**Renato Filippelli:** então a gente já consegue desacoplar. Eu acho que é um bom caminho. Eu só precisa garantir que de fato todas as ações que hoje tá 100% BSP contract vai ser acionável via end point. Então, tem a criação do contrato, tem a assinatura, tem o desembolso, não  
**Natan Rodrigues De Oliveira:** Crescendo contrato,  
**Renato Filippelli:** sei.  
**Natan Rodrigues De Oliveira:** tem aeget, tem assinatura, tem a solicitação desembolso,  
**Renato Filippelli:** Tem mais algum step forte que eu esqueci de mencionar?  
**Natan Rodrigues De Oliveira:** step forte, não.  
**Renato Filippelli:** Um boarding lo,  
**Natan Rodrigues De Oliveira:** Um bardan é automático quando o contrato é  
**Renato Filippelli:** talvez.  
**Natan Rodrigues De Oliveira:** ativo.  
**Renato Filippelli:** Tá, mas isso não seria interessante? Tem a gente quebrar também é provocação, tá? Não, não, desculpa,  
**Natan Rodrigues De Oliveira:** Não sei não.  
**Renato Filippelli:** não tenho contexto muito forte  
**Natan Rodrigues De Oliveira:** Tranquilo. Foi. Acho que a gente até discutiu isso, mas é que quando a gente faz um pagamento lá na SCD,  
**Renato Filippelli:** disso.  
**Natan Rodrigues De Oliveira:** o contrato tem que ser ativado independente se a BU quer ou não.  
   
 

### 00:37:03

   
**Natan Rodrigues De Oliveira:** Então a gente, na minha opinião, acho que daria para manter esse fluxo  
**Guilherme Malinski:** É que ele é dependência do pagamento.  
**Natan Rodrigues De Oliveira:** automático,  
**Guilherme Malinski:** Ô Renato, tipo, a gente pode é isso, a gente pode deixar o orquestrador o desembolso, né, para ver o chamar o pagamento quando ela quiser,  
**Renato Filippelli:** desembolso.  
**Guilherme Malinski:** que isso não existe hoje, né?  
**Natan Rodrigues De Oliveira:** não.  
**Guilherme Malinski:** Consignado tem uma feature muito simples lá que ele joga pro dia seguinte, mas orquestrar o desembolso e a partir do desembolso ele já chama o boarding lu lá que é quando paga que  
**Natan Rodrigues De Oliveira:** Não.  
**Guilherme Malinski:** aí não tem volta, sabe? É outro meio que um fluxo chamo outro. É show. E aí, ô Natã, tipo, eu não sei se aqui vale revisar também, mas tipo, o mindset que a gente tem que ter aqui também de contraxo, falar, galera, eu quero vender o componente de contrax para outra empresa usar a emissão de contrato e solicitar pagamento, isso tudoja muito flexível para isso,  
**Natan Rodrigues De Oliveira:** Угу.  
**Guilherme Malinski:** sabe? Isso não serve só para isso, mas para encaixar em outro produto vai ser mais fácil, sabe?  
   
 

### 00:38:01

   
**Guilherme Malinski:** Quando a gente chega lá em Autofim, eu já comentei muito de Autofim, que é o exemplo mais legal para isso. Autofim gera o contrato lá no início da esteira, ele só solicita uma assinatura, eu acho, um pouco depois e o pagamento também é muito depois na esteira, né? Então acho que isso aqui é é só pra gente ficar alinhado ali, tá? A gente já conversou sobre,  
**Natan Rodrigues De Oliveira:** Perfeito,  
**Guilherme Malinski:** mas é só para ficar registrado aqui também, que é esse o pensamento.  
**Natan Rodrigues De Oliveira:** perfeito, perfeito. Não,  
**Renato Filippelli:** Bom.  
**Natan Rodrigues De Oliveira:** acho que a gente tá seguindo e talvez isso seja um argumento até mais forte ali para mais forte não,  
**Guilherme Malinski:** Eu  
**Natan Rodrigues De Oliveira:** mais um argumento pra gente criar o o plataforma ID, né, ô Renato. Então, talvez faça sentido, sim. Eh, beleza. Eu acho que a gente tá conseguindo ir para um caminho assim, né? de acordo com essa com esse desenho aqui. Bom ponto.  
**Renato Filippelli:** Sì.  
**Guilherme Malinski:** eu tô muito de acordo com tudo. Tá aí.  
**Natan Rodrigues De Oliveira:** Ô, então aí eu só queria ouvir principalmente é de vocês, Érica, PM, dos deves ali também, Renato Henrique.  
   
 

### 00:39:01

   
**Natan Rodrigues De Oliveira:** Dá pra gente já começar a quebrar, a gente pode ir por esse caminho e fazer finos ajustes conforme a gente vai andando? Na minha opinião, dá. Tem algum ponto que a gente não tá  
**Guilherme Malinski:** Ó, por mim sim também.  
**Natan Rodrigues De Oliveira:** vendo?  
**Guilherme Malinski:** Por mim sim também. Aí eu vou até deixar claro aqui meu ponto também é que Topap tem uma forte dependência dessa da gente começar esse trabalho aqui também por conta dos templates, né? Só Auto ECOT vai ter lá seus quatro templates de contrato e a gente que teria que criar uma regra de negócio para fazer essa busca separada por produto lá. E aí quando a gente ajusta isso aqui, a BU que informa já certinho o template AD pra gente, a gente já não precisa cuidar de nenhuma regra de negócio, né? até para estruturação e reestruturação lá do outro time, isso aqui já encaixa também, tá? E enfim, até para outras coisas a gente desenvolver aqui o cancelamento do contrato, editar uma proposta já gerada, que o Natã até comentou, é coisas que a gente pode começar a pensar pro futuro quando a gente tiver essa arquitetura bem definida aqui, tá? Então para mim é muito aprovado. Aqui a gente puxaria logo na sequência ali já os spikes pra gente começar a quebrar as os entregáveis aqui, tá?  
   
 

### 00:40:15

   
**Natan Rodrigues De Oliveira:** Fechou. É isso, então.  
**Guilherme Malinski:** Bora, vamos, vamos fazer então, né?  
**Natan Rodrigues De Oliveira:** Bora.  
**Guilherme Malinski:** Bora. Tem algum ponto, Henrique, Renato, alguma coisa aí.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Acho que não sei se o o Aurélio ele acabou de sair, não sei se ele precisa provar também, mas se eu for por dentro aqui também.  
**Henrique Luiz Sousa:** Ô, eu tenho. Quer falar primeiro, Renato? Pode ir, se quiser.  
**Renato Filippelli:** Não, eu ia falar que tô de acordo,  
**Henrique Luiz Sousa:** Eh,  
**Renato Filippelli:** mas manda aí.  
**Henrique Luiz Sousa:** não, eu só ia mais uma provocação também, mas eh a primeira primeira pergunta é assim, tipo, a gente precisa fazer isso agora, né? Eh, eu sei que tem a necessidade, mas quando efetivamente isso vai ser utilizado por alguém, né? E aí a talvez o Gui tenha um pouco de visão disso, mas eh pensando assim, né, tipo, esse é o melhor local pra gente gastar nossas energias nesse momento. E e outra provocação também é eh a gente tem comentado em alguns momentos de tirar, né, da estrutura de SCD lá e trazer para Creditas, né, o projeto.  
   
 

### 00:41:26

   
**Henrique Luiz Sousa:** Será que não seria um momento de fazer isso junto também? E aí, eh, entendo que esse essa decisão ela tá relacionada até à resposta da primeira pergunta, né? Mas acho que são esses dois pontos.  
**Guilherme Malinski:** Tá mutado. Anota.  
**Natan Rodrigues De Oliveira:** Não, eu eu só falei eu só falei que é meu sonho, tá? Tá? Porque deixar ali na estrutura da fintec seria muito bom pra gente, principalmente em trouble shoot, a gente não ficar alternando ali entre contas do data Dog, né? Pensando mais em Warhome mesmo, que a gente tem que ser um pouco mais incisivo, um pouco mais rápido nas nossas investigações, mas também pensando no banco, né? Hoje a gente sofre um pouco ali com Mongo para fazer eh pensando em fazer algumas queries, alguns dashboards, tal, que a gente não tem index e no Mongo é um pouco mais delicada essa questão. Eh, mudar para um post gris da vida, que já é também o padrão creditas, eh, também seria um ganho bastante legal pra gente, né? Eh, eu só queria entender mesmo a questão do tempo.  
**Guilherme Malinski:** Tá? Eh, essa estrutura aqui de agora, não desse daí do SCD para acreditas, mas desse daqui que o Natã apresentou, eh, se a gente não faz ele agora, a gente tem que criar em contra de negócio para meio que ser um qualificador de qual que é o template que tá chegando de alta.  
   
 

### 00:42:57

   
**Guilherme Malinski:** Então, é um top aditivo, é um top da antiga esteira, é um novo autoeco de perfil ouro, é um autoecot perfil ouro da esteira antiga, é um cartões. Então, tipo, todos esses fluxos a gente ia ter que segmentar, pelo que eu entendi, do nosso lado, a regra de negócio para poder buscar esses templates que hoje o template quem gera acho que é a BU e a gente que busca. Tá? Então, conforme tá crescendo essa várias esteiras ao mesmo tempo, não sei se vale a pena a gente construir isso agora de regra de negócio aqui dentro. Eu acho que vale a pena a gente já tentar fazer esse modelo novo, que é o que o Natan apresentou, e quando que as BUUS utilizariam, que é o principal ponto, tá? Eu acho que consignado, como a gente não alinhou essa dependência lá no comecinho do ano, provavelmente Q3, que daí eu já levaria a dependência para eles lá, que se eles quiserem utilizar a assinatura em tela, precisaria se adaptar ao novo ed point e ver se eles gostariam de utilizar, tá? Então eu já posso,  
**Henrique Luiz Sousa:** Так.  
**Guilherme Malinski:** eu já tô ancipando aqui, eu vou chamar a Malô essa semana para conversar, para ver se ela tem interesse, se ela consegue começar a priorizar isso lá para Q3, pro início de Q3, para ela utilizar as outras BU, tipo, enfim, auto aí eu não sei, nataí, é transparente aqui pra nova arquitetura?  
   
 

### 00:44:21

   
**Guilherme Malinski:** Muda alguma coisa? Só para mim entender melhor de auto  
**Natan Rodrigues De Oliveira:** Transparente para nova arquitetura. Tu diz não,  
**Guilherme Malinski:** equity.  
**Natan Rodrigues De Oliveira:** não. Autoe equity tá tá rodando ali pelo componenteis, né? O antigo legado. Eles não seriam afetados, não.  
**Guilherme Malinski:** Mas eles já receberiam esse benefício ou eles teriam que migrar também  
**Natan Rodrigues De Oliveira:** Teriam que migrar. Então, só só a questão do end point, tá, Gui? E tem algumas mudanças também. Ah, não, Gui, desculpa, tem tem que migrar sim, tá? Porque essa experiência ela vai est implementada no widget e não no MFE component de agora. Então, eles teriam que fazer essa essa mudança, né? E essa mudança exige que eles passam alguns parâmetros a mais, exige que eles batem em end points novos, específicos por aí.  
**Guilherme Malinski:** Não, mas a nova arquitetura que também já tá usando widgets  
**Henrique Luiz Sousa:** Так.  
**Natan Rodrigues De Oliveira:** Não,  
**Guilherme Malinski:** agora.  
**Natan Rodrigues De Oliveira:** então eles eles estão na nova arquitetura, mas eles estão apontando pro componentado de de contracts, tá?  
   
 

### 00:45:24

   
**Natan Rodrigues De Oliveira:** Então assim, eles não precisariam fazer alteração de arquitetura porque eles já estão na nova. Seria só essas mudancinhas mesmo de implementação, chamar os novos end points e chamar o widget de de contrato. Ficou claro? Eu não sei se se eu tô confundindo as coisas também.  
**Guilherme Malinski:** É que a gente não migrou para Widgets, o nosso componente de contras.  
**Natan Rodrigues De Oliveira:** Não, não. A gente fez a migração da nossa Codebase para preparar para essas evoluções, mas todo mundo ainda tá usando o component, não tá usando o edit.  
**Guilherme Malinski:** Entendi. Experiência de contrato atual, ela ainda não tá lá no monorpência de alto de de alto serviço aqui. Tá, tá bom. Entendi. Ah,  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** mas aí com certeza é um, pô, isso aí é outra provocação, né, pô? A galera de alta só consegue ter assinatura em tela se migrar para o end point lá. E aí tudo bem, sabe? Eu acho que tranquilo aqui também.  
**Natan Rodrigues De Oliveira:** Esse é o nosso argumento, né? nossa  
**Guilherme Malinski:** Sim. Exatamente.  
   
 

### 00:46:20

   
**Guilherme Malinski:** Eu já posso até antecipar com a Tati, tá? Porque a gente já tinha meio que previsto esse mínimo esforço,  
**Natan Rodrigues De Oliveira:** motivação.  
**Guilherme Malinski:** teria aí ela a gente desconsiderou porque achou que seria transparente,  
**Renato Filippelli:** Eu  
**Guilherme Malinski:** mas eu posso alinhar lá depois com eles também, tá?  
**Henrique Luiz Sousa:** Por  
**Renato Filippelli:** ia reagir na no que o Henrique trouxe de Fátomo migrar a infra, né, para Fintec. Foi até um dos questionamentos que eu fiz na RFC e acabei não comentando aqui. Eh, o que a gente tem que tomar cuidado é não duplicar informações, né? Então o que que eu entendo que a gente tá reestruturando em SCD mesmo, mas quando todo mundo migrar pra nova arquitetura, vai ser mais fácil a gente mover para pra estrutura da da Fintec. Se a gente criar uma nova na Fintec e com a atual,  
**Natan Rodrigues De Oliveira:** M.  
**Renato Filippelli:** eu acho que vai trazer mais complicadores, no meu ponto de vista, do que vai ajudar. Então, em questão de unificação de informação de contrato, assim, basicamente, eu acho que o ideal seria de fato essa estar na Fintec, mas essa transição eu não vejo ela tão fácil se a gente criar um uma nova infra.  
   
 

### 00:47:31

   
**Renato Filippelli:** E como que a gente vai conviver com esses dois? Acho que a que o Natan trouxe aqui de todo mundo começar a utilizar a nova estrutura, depois fica mais fácil de fato mudar a organização, sabe? Todo  
**Henrique Luiz Sousa:** é que a gente vai ter que ter dois esforços, né? Primeiro vai ter um esforço para todo mundo migrar para estrutura nova,  
**Renato Filippelli:** mundo.  
**Henrique Luiz Sousa:** para pro frontend novo e depois todo mundo vai ter que ter um esforço de novo para migrar nas chamadas pro paraa estrutura da fintec, né?  
**Renato Filippelli:** Mas aí é só  
**Henrique Luiz Sousa:** Mas é,  
**Renato Filippelli:** RL.  
**Henrique Luiz Sousa:** mas ainda assim tem que ou a gente vai fazer iners ou a gente vai ter que conseguir priorização dentro dos times  
**Renato Filippelli:** Eu acho que não  
**Henrique Luiz Sousa:** para fazer. Mas beleza, beleza. Eh, entendi.  
**Renato Filippelli:** tem não,  
**Henrique Luiz Sousa:** Hum.  
**Renato Filippelli:** não tem tipo ganha ganha não.  
**Henrique Luiz Sousa:** Né?  
**Renato Filippelli:** Eu até conversei com o Aelga sobre isso. Ele falou: "Ah,  
**Henrique Luiz Sousa:** p\*\*\*\*.  
**Renato Filippelli:** só pensem bem nessa transição porque é a quarta vez que Acreditas vai tentar criar um componente de contrato." Então eu trouxe justamente esse  
   
 

### 00:48:25

   
**Natan Rodrigues De Oliveira:** Nossa\!  
**Renato Filippelli:** ponto, tá, Henrique?  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** Mas se você entender que vale a pena a gente discutir de novo de ter esses dois ambientes conversando paralel  
**Henrique Luiz Sousa:** Uhum.  
**Renato Filippelli:** e no mesmo momento, né, ele só trouxe a provocação de como a gente unificaria as informações.  
**Henrique Luiz Sousa:** Uhum. Uhum. Sim. Eh, não,  
**Renato Filippelli:** Isso.  
**Henrique Luiz Sousa:** não, não. Eu, a minha provocação foi mais pra gente, eh, estimular essa conversa mesmo e, e pensar um pouquinho nos caminhos, né? Mas, eh, entendo que estando lá, a gente consegue também finalizar o componente, deixar ele estável, consolidar, né, já que é a quarta vez que a gente tenta criar e depois disso a gente avalia e fazendo essa essa virada. Beleza?  
**Natan Rodrigues De Oliveira:** Beleza, gente. É isso. Então, fechamos.  
**Henrique Luiz Sousa:** Fechamos.  
**Natan Rodrigues De Oliveira:** Boa.  
**Renato Filippelli:** Muito bom.  
**Guilherme Malinski:** Ô,  
**Renato Filippelli:** Parabéns aos envolvidos.  
**Guilherme Malinski:** Natan,  
**Natan Rodrigues De Oliveira:** Beleza,  
**Guilherme Malinski:** então eu eu te chamo ali depois pra gente começar a desenhar isso no roadmap,  
**Natan Rodrigues De Oliveira:** gente.  
**Guilherme Malinski:** tá? Pra gente começar definir os próximos passos ali quando que a gente puxa para eu criar a iniciativa, ter a visão clara do ganho,  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** só pra gente mapear.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Guilherme Malinski:** Beleza, mas vamos fazer assim.  
**Natan Rodrigues De Oliveira:** Valeu, gente.  
**Guilherme Malinski:** Valeu,  
**Natan Rodrigues De Oliveira:** Até mais.  
**Guilherme Malinski:** galera.  
**Henrique Luiz Sousa:** Valeu,  
**Natan Rodrigues De Oliveira:** Falou.  
**Erika Miwa Takahama:** Valeu, pessoal.  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** pessoal.  
**Erika Miwa Takahama:** Tchau, tchau.  
**Renata Dias Batista:** É, gente.  
   
 

### A transcrição foi encerrada após 00:49:59

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
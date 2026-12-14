# **ð Observações**  

 nov. 9, 2026

## **authorization**

Registros da reunião [Transcrição](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?usp=drive_web&tab=t.4n7npymzgn8r) 

  
  

### **Resumo**

Revisão do modelo de autorização com proposta de novos tokens e pilares de segurança  
  
**Panorama atual de autorização**  
O modelo atual desenhado em 2018 apresenta baixa adoção e dificuldades com agentes modernos. A ausência de verificação de propriedade de dados expõe falhas de segurança e riscos operacionais nas aplicações.  
  
**Proposta de novo modelo**  
Apresentou-se um modelo baseado em transaction tokens e catálogo centralizado de permissões. A separação entre autenticação de usuário e workload garantirá maior robustez e delegação estruturada.  
  
**Planejamento e capacidade**  
Estima-se a alocação de três desenvolvedores para entregar uma versão funcional em 3 meses. O projeto exige remanejamento interno e alinhamento executivo para superar desafios de capacidade.

  
  

### **Detalhes**

**Contexto e Visão Geral do Problema de Autorização**: Foi apresentado um panorama de alto nível sobre os problemas atuais de autorização nas aplicações, cujo modelo inicial foi desenhado em 2018 e apresenta baixa adoção de funcionalidades opcionais ao longo dos anos, tornando-se insuficiente para atender a cenários modernos com agentes ([00:02:03](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.8gv3s9vndenv)) ([00:03:15](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.o6ubxcd2gmy2)).

-----

**Evolução da Exposição de Aplicações e Regras**: Observou-se uma variação na quantidade de aplicações expostas no Kong devido à descontinuação de legados, enquanto esforços recentes pós-incidente impulsionaram a adoção de regras básicas de autorização nas estruturas existentes ([00:03:40](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.yhfbnt3yndb)) ([00:04:49](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.jzlv2vh2mu5l)).

-----

**Sobreposição entre Autenticação de Usuário e Autorização de Workload**: O modelo atual combina a autenticação de usuários com a autorização de comunicação entre workloads, o que dificulta a adoção do modelo em casos de uso que não estão diretamente ligados aos aplicativos, mas que se beneficiariam da autorização ponta a ponta ([00:06:25](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.p11oirggww9m)).

-----

**Fluxo Atual de Autenticação e Contexto de Requisição**: O sistema atual utiliza o gateway de API e o Kong para emitir o token original do usuário e propagar um token intermediário interno de contexto de segurança, permitindo que serviços downstream identifiquem a origem da requisição ([00:08:53](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.gca7gpfmz4in)).

-----

**Localização Atual das Regras de Autorização**: As regras de autorização são declaradas atualmente de duas formas: em nível de configuração no próprio Kong (distinguindo usuários internos e externos) e diretamente no código das aplicações para regras mais granulares ([00:11:52](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.zgcp1z7h7f9q)).

-----

**Desafios de Autorização com o Uso de Agentes**: Mensagens enviadas por canais como WhatsApp chegam aos agentes de forma descontextualizada e sem autenticação nativa de usuário na plataforma, exigindo que o próprio agente determine a identidade e abrindo brechas para riscos de segurança e movimentação lateral ([00:14:24](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.ydqpch2bg2v1)).

-----

**Ausência de Verificação de Propriedade de Dados**: Constatou-se que a maioria das aplicações não verifica se o usuário solicitante possui permissão específica para acessar determinado registro de dados, havendo poucas instâncias na plataforma que checam o ownership do dado buscado ([00:19:47](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.3clrpvho32)) ([00:21:05](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.vs0hefa5y7h3)).

-----

**Proposta de Novo Modelo de Autorização**: Foi apresentado um novo modelo fundamentado em quatro pilares principais: transaction tokens, modelo de permissões explícitas com catálogo, delegação explícita de acesso e separação entre autenticação de usuário e de workload ([00:22:53](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.t7hktahsmmce)) ([00:24:02](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.isapxrfh0upw)).

-----

**Implementação de Transaction Tokens Obrigatórios**: Propõe-se tornar obrigatório o uso de transaction tokens gerados pelo gateway de API no momento da entrada da requisição, contendo o contexto imutável do usuário e sendo rejeitadas as requisições que não o possuam ([00:24:31](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.atfe1ux07et4)).

-----

**Modelo de Permissionamento Explícito e Catálogo Centralizado**: Sugere-se a criação de um repositório central com um catálogo de permissões e concessões, separando a aplicação que faz o enforcement da decisão daquele componente que decide a política por meio de ferramentas externas ([00:31:23](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.bn2txa87hh2u)) ([00:33:48](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.38ojaex80q64)).

-----

**Modelo de Delegação Explícita para Agentes**: Introduz-se uma forma estruturada para que aplicações e agentes assumam o papel de um usuário específico de forma condicional, garantindo que operem estritamente dentro de um subconjunto das permissões concedidas ao próprio cliente ([00:35:44](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.so9d2idzn3kx)) ([00:37:07](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.yso8mllz86mu)).

-----

**Separação entre Autenticação de Usuário e de Workload**: O novo modelo prevê a dissociação da autenticação de usuários da autenticação de workloads, adotando mecanismos modernos como contas de serviço, SPIRE ou malha de serviços para gerenciar a comunicação ponta a ponta entre aplicações ([00:39:35](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.94nx57343zpw)).

-----

**Alinhamento com o Mercado e Desafios de Capacidade**: Discutiu-se que o problema de falhas de autorização e vulnerabilidades do tipo BOLA é comum no mercado, havendo padrões em desenvolvimento, embora grande parte da solução dependa de ajustes na arquitetura interna e na capacidade técnica disponível ([00:45:25](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.px31ydt94dtt)) ([00:50:01](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.hy3lrwzf4uqu)).

-----

**Caminho de Migração e Experiência do Desenvolvedor**: Foram debatidas preocupações sobre a experiência do desenvolvedor ao utilizar repositórios centrais para permissões, a necessidade de estratégias de bootstrap para clientes internos e a priorização da adoção do modelo partindo das bordas e dos agentes ([00:41:50](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.abtk2j72vlg9)) ([00:57:25](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.dhyi6xzcvij7)).

-----

**Estrutura de Pessoal e Alinhamento Executivo**: A falta de pessoas e prazo é apontada como o principal obstáculo para resolver o problema de autenticação e segurança. É sugerida a criação de um cronograma para oficializar o tema como um programa apartado ou factory no próximo ano ([01:00:11](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.gtzq5accvlhx)). O assunto precisa ser endereçado com agilidade por meio de pessoas dedicadas, sendo necessária uma apresentação aos líderes para expor a complexidade e a quantidade de recursos necessários ([01:00:50](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.pgi34i2muasw)). Também se discute a possibilidade de despriorizar demandas em outros times para alocar pessoal e avaliar se os perfis atuais atendem ao desafio ou se é preciso buscar especialistas no mercado ([01:01:47](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.7ms9qricgtaf)).

-----

**Hipóteses de Produto e Abordagens de Autenticação**: Estima-se a necessidade de um time pequeno de dois a três desenvolvedores, com dedicação técnica contínua ([01:02:29](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.hipudr3zrliz)). Antes da implementação, propõe-se testar hipóteses específicas de atendimento via canais de mensagens e métodos de autenticação de usuários ([01:03:04](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.aflvci99mbva)). São consideradas abordagens de menor risco com conjunto restrito de permissões ou propostas mais rígidas de autenticação no aplicativo, avaliando o impacto na jornada do usuário ([01:03:28](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.r3qwbpxkyvlm)).

-----

**Desenvolvimento, Adoção e Prazos do Projeto**: Diferencia-se a fase de desenvolvimento da solução do desafio posterior de adoção pelas aplicações, que exige alinhamento semântico a nível de produto ([01:04:15](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.lo1gwvxvyknb)). Aponta-se a carência de uma figura de produto para definir regras e fazer o contraponto a exigências de segurança ([01:05:22](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.szn71wpzfis2)). Estima-se um prazo de três meses para a entrega de uma versão funcional inicial e de seis meses para alcançar uma visão mais estável com os primeiros repositórios ([01:06:10](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.6qf13se3ycz5)).

-----

**Capacidade Atual de Equipes e Mapeamento de Talentos**: O escopo é voltado para a segurança de plataformas, embora a equipe atual conte com afastamentos temporários por paternidade e adoção ([01:07:03](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.fg5ruifu5743)). Para suprir a necessidade de recursos, são levantados nomes de colaboradores internos de outras áreas para integrar a frente de desenvolvimento ([01:08:20](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.ezx4ktvipp98)).

-----

**Modelo Operacional e Integração de Segurança**: Discute-se que o modelo de factory isolada não se aplica totalmente, sendo o desafio comparado ao trabalho do time de observabilidade, com engajamento pontual por meio de guildas e campeões nas equipes ([01:10:22](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.ri7mv3iahhpw)) ([01:11:12](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.5qlzqctlc3we)). O design de permissões e o projeto de segurança são considerados passíveis de absorção dentro da estrutura de segurança de identidade ([01:12:44](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.owjiq2ou3zq7)).

-----

**Marcos do Programa e Cronograma de Lançamento**: O planejamento do programa inclui marcos como a liberação de componentes de inteligência artificial, protocolos de contexto de modelo, memória transversal e a evolução das aplicações ([01:15:07](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.kkf36nu3crso)) ([01:17:14](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.lfsahcx5b8fw)). Define-se como meta uma versão zero com o primeiro caso de uso em três meses, seguida de ondas de expansão e rollout das aplicações ([01:18:37](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.gbj8d35z8ha9)) ([01:21:33](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.dxe9xpv2iulq)).

-----

**Estratégia de Migração e Integração com Aplicações Existentes**: A implementação deve trabalhar em conjunto com componentes centrais para evitar quebras e versões incompatíveis ([01:22:48](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.1as2lknb5ofr)). Destaca-se a necessidade de uma estratégia cuidadosa de adoção e camadas de reforço na infraestrutura para forçar a migração e evitar cenários em que aplicações fiquem desatualizadas ([01:23:46](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.g98i47czblib)).

-----

**Avaliação de Terceirização e Fechamento do Plano de Recursos**: Avalia-se que a terceirização é difícil para esse tipo de trabalho, sendo preferível o remanejamento interno temporário ou a alocação de pessoas para o projeto de inicialização ([01:26:38](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.yciq0bb9xcqu)) ([01:28:33](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.tyr5ia2sjzix)). O planejamento de capacidade prevê a atuação de três pessoas dedicadas no projeto, com apoio de produto e engenharia para gerenciar o backlog e estruturar o cronograma definitivo ([01:29:03](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.oqzbm8w2ju2g)) ([01:31:22](https://docs.google.com/document/d/1RA_FU4ZylRtO5jo4DHQZJ2F7KPMY2Qv5XERT6eM15kE/edit?ouid=108913238464406425154#heading=h.8jr2xno9ik4s)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=7MFZvjtGVwptBqm45yJ0DxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerInPersonMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 9, 2026

## **authorization - Transcrição**

### **00:00:00**

  

exato. Mas é um tema relevante a esse Olha só. É, cadê o Big Boss? Achei que eu tava atrasado. É, você está atrasado, mas o Big Boss não vem, então tudo bem. Ele é o quê? Como tu não estava, ele não ia participar. Como você não estava?

  
  

### **00:00:23**

  

Ah, tá. E aí? E aí? Beleza. Eh, é festa de aniversário e aniversário a gente não veio. É, então, mas tudo bem. Tudo bem. Vai. Eu eu sou palhaço, sabe? Contratado aí tem que chamar alguém do pegar uma água que eu vindo correndo. A gente esperou até agora.

  
  

### **00:00:46**

  

A gente espera. É isso. Esperou 20 minutos, né? esbaforido e o não tá mesmo não. Não, ele recebeu uma boa notícia, né? Pois é. A reunião no imperson não dá para ter muitas expectativas de de começar no horário. Eu e o Sérgio tinha algum comitê no Bank. Ah, tá justo.

  
  

### **00:01:23**

  

Talvez o Claudinho tinha tenha até terminado o bagulho que eu pedi para ele fazer. Deixa eu ver. Ah, daqui a pouco eu tenho tenho uma sessão para ver o resultado também. que F decidist não. Vamos lá tentar ser mais breve aqui na introdução, mas o, galera, o ponto aqui é tentar trazer uma visão alto nível do problema que a gente tem hoje relacionado à autorização, eh, com o cheiro da proposta que eu e o Fonseco, enfim, a gente tem conversado bastante.

  
  

### **00:02:03**

  

Eh, e aí dá um cheiro de como a gente poderia começar a nível de implementação, como fazer, apesar da gente ainda ter questões de capacity, mas aí a gente fala mais paraa frente. Bom, para começar eh nosso modelo de autorização hoje, né, a forma que as nossas aplicações se autenticam, autenticam o usuário, se autenticam, se autorizam, ela foi desenhado lá em 2018, né?

  
  

### **00:02:34**

  

Por isso que vos falo, inclusive, eh, estamos ocupados. É, exato, cara. Exato. Exato. Eh, era uma empresa muito diferente, tinha um modelo muito menor. Eh, e ele foi pensado muito como uma premissa de retrocompatibilidade para cada mudança que a gente fez, tá? Então, eh, a empresa foi crescendo, a gente foi introduzindo novas funcionalidades de autorização, só que por um receio de quebrar o parque inteiro, tudo isso que era sendo introduzido era introduzido de um jeito opcional, optin, eh, que faz sentido em cada decisão local,

  
  

### **00:03:15**

  

mas quando você olha, né, 8 anos depois, você vê que a adoção dessas funcionalidades ela foi muito baixa no decorrer do tempo. É, e aí o que a gente vê é que apesar desse e mesmo com isso tudo que foi implementado, eh esse modelo ele tá muito longe do que a gente precisaria para atender bem o mundo com agentes, tá?

  
  

### **00:03:40**

  

Então, eh, os agentes eles tensionam esse modelo precisando de maior dinamismo na autorização, de um jeito que mesmo que o modelo atual fosse 100% adotado, ele não conseguiria atender. Só para dar um cheirinho de quando a gente desenhou a parada a nível de quantidade de aplicações e como a gente tá hoje, né? Essa queda aqui é fruto de do Aurélio essencialmente, eh, trabalhando aí para reduzir, é, reduzindo aplicações eh descontinuadas, legadas e tal.

  
  

### **00:04:19**

  

Eh, isso aqui são aplicações expostas no Cong, tá? Só para manter aí o conceito. Inclusive, tem não são todas aplicações da Acreditos, tem também. Só uma pergunta linda. Por que com regra de autorização tem várias que não tem? Eh, primeiro por uma dificuldade de adoção no historicamente, né? Então, antes era um crescimento mais que dependia da eh da iniciativa do time que tava colocando a aplicação no ar.

  
  

### **00:04:49**

  

Aí, esse ano, tá, pós incidente, a gente colocou uma energia forte em fazer uma adoção maior, por isso desse salto. É, minha dúvida era um salto também. foi aquele foi aí vocês fizeram um epá foi e aí teve uns alguns pequenos incidentes que foram gerados com isso, mas teve no forceps uma adoção maior das regras de autorização.

  
  

### **00:05:15**

  

Eh, ainda não é 100% porque ainda tem aplicações que usam uma autenticação diferente, são baseadas no hook, etc. Mas hoje esse pse nível mais básico básico ele é obrigatório, certo? Então, que no passado a gente traduziu como optim, hoje em dia você não consegue subs é, mas a dúvida é nesse total dessas 24, 24% que não tem, não?

  
  

### **00:05:38**

  

Quantos por não tem? Ah, não trouxe aqui quantas não tem. Ah, mas sei lá, tudo bem. Eh, 15%, 20% que tá faltando, né? Da barra quais são os 20%. esses 20% que estão faltando, é porque realmente não precisa ou a gente deveria ter uma força para ter e ser algo obrigatório em todas as aplicações?

  
  

### **00:05:59**

  

Mas porque pode ter algumas que por conceito igual você falou não faz sentido ou que é um uso muito restrito interno e afin é uso uso restrito interno ainda seria sim, mas tem tem bastante case cara de web hook, aplicações que não são transacionais, que estão no mesmo cluster e aí acaba não entrando pelo mesmo modelo de autenticação. É, eu acho que o que seria ideal também a gente definir bem o que que seria o uso obrigatório, o que que não seria o uso obrigatório, sabe?

  
  

### **00:06:25**

  

pra gente não colocar muita, deixar muita opção. Sim, sim. Concord. Mas, mas assim, esse eu vou até entrar disso mais pro final, mas parte do problema desse modelo aqui é que ele junta duas coisas diferentes, tá? A gente junta o nosso modelo de autenticação do usuário da Acreditas, que é ah, você se autentica no app, no authentication, aí mandou access token assim, assim, assado com o que a gente usa para autorizar workloads falarem um com o

  
  

### **00:06:53**

  

outro. Tá? A gente mistura essas duas coisas na mesma coisa e aí eh isso acaba dificultando a adoção de alguns usas que não são do tipo, ah, servi uma parada que tá no app, mas que ainda assim se beneficiariam de autorização workload ponto a ponta. Sim. Cara, a única coisa que quero comentar, só pegando da dúvida do Ti, eh, se a gente olhasse só separasse o com regra de autorização pro total, se for recircular o material para outros públicos depois, é do que não tem regra nenhuma,

  
  

### **00:07:30**

  

do que tem alguma regra, tipo a IPA, etc. O to ali parece em 2025 parece que eh a situação era muito ruim e ela não era boa, mas ou enfim que agora a gente tá eh a gente ainda tá longe de bater o 100%, mas eh putz, essencialmente o que tem nada de nada é muito menos do que os 20, 30% tá representado ali.

  
  

### **00:07:53**

  

Justo, justo, justo. É, aqui tem razão. Acho que vale traz complementar com para não dar impressão que não existe restrição nenhuma nessas, né? É, eu achei alguma, é uma boa, porque dependendo, bom, imagino que a gente vai mandar pro Ricardo ou pelo menos bater um papo com a sobre isso amanhã, um overview no comitê, alguma coisa assim.

  
  

### **00:08:12**

  

Eh, aí é interessante porque senão parece que de fato porque tem ainda aí umas 100, umas 80 que não tem nada de Uhum. Tem, não é, não é isso aí, só um gostinho assim sobre como funciona essa autorização atual. Eu tô adorando agora esses diagramas. Estão ficando muito bons, né? Vários. Sim, sim, sim, sim.

  
  

### **00:08:35**

  

Cara, eu passei várias horas desenhando isso aqui. Você sabe? Exatamente. Boa. Mas eu sempre fui fã de Sequence Diagram, tá? Você pode ver a apresentação minha de 10 anos atrás. Tem Sequence Diagram. A de 2018. É, tem, pô. Tem. É para ter. Não tão bonito quanto isso, mas vai ter.

  
  

### **00:08:53**

  

Boa. Mas só para dar um gostinho, eh, o authentication é a aplicação responsável por emitir o access token original do usuário. O usuário, quando ele faz a requisição, ela passa para entrar na nossa infraestrutura pelo API Gator e pelo Kong, que aqui dentro tem um plugin nosso, que é o famoso credita JWT. Quando essa requisição passa do Congo, ele repassa tanto o token do usuário quanto o que a gente chama de request security context.

  
  

### **00:09:24**

  

que é um outro token, um token intermediário interno que serve para repassar o contexto da requisição paraa aplicação. Resumo da história, tá? A ideia aqui é a gente ter um jeito desse serviço, ter uma garantia que a esse cara que filtrou a a requisição que ele autenticou, que tinha que autenticar, eh ter um jeito de repassar esse contexto para as aplicações que estão downstream dele.

  
  

### **00:09:56**

  

Então, quando esse cara aqui vai falar com ele, com esse outro, ele passa novamente pelo Cong, repassa esse mesmo contexto. Então ele vai encadeando esse contexto de uma requisição para outra. E quando esse cara aqui recebe essa request, ele sabe que recebeu uma request de a, só que quem iniciou foi o usuário tal. Resumo, resumo da história do que só uma dúvida aqui, Leiga também, tá bom?

  
  

### **00:10:22**

  

Uhum. Eh, o quanto confiável a gente vai precisar com a propagação do person, por exemplo, para que isso funcione bem bastante, mas aí eu vou vou chegar nisso, tá? Eh, nesse modelo aqui, o person ID não é propagado. O que é propagado é o ID do usuário do contexto, poderia, a forma que ele recupera a informação daquele contexto, eu achei que poderia tá associado com um versão ID, alguma coisa assim.

  
  

### **00:10:53**

  

Podia, poderia, mas hoje não está. Hoje o que ele carrega é só ID do usuário, que é diferente do ID da persona, tá? Mas esse ID do usuário vende onde? Do autentication. Authentication. É essencialmente ID da conta do usuário no app, tá? Que é o account ID. Só que esse ID é propagado em todas as aplicações.

  
  

### **00:11:17**

  

Ele é propagado para as aplicações que implementam corretamente, que é 25% do total. Isso. Essa é minha segunda pergunta. Eh, bom, aí antes de entrar mais nesse detalhe, eh, onde que moram as regras de autorização hoje? Porque tudo isso aqui serve para regras de autorização, que é eu poder dizer, cara, esse tipo de usuário, ele pode acessar determinada rota ou determinado serviço, sim ou não?

  
  

### **00:11:52**

  

Eh, a gente tem dois lugares onde a regra é declarada, tá? no próprio Cong a nível de configuração. Então você vai lá e diz: "Meu serviço ele só pode receber eh requests de usuários internos ou ele só pode receber de usuários externos". Esse é o tipo de configuração que no passado era opcional, hoje em dia obrigatório.

  
  

### **00:12:11**

  

Uhum. Eh, outro nível é código direto das aplicações. Então, se eu tenho uma regra mais granular, então eu vou dar um exemplo. Acho que é o único exemplo que a gente tem. Eh, mas pricing, pricing condiciona determinados campos no payload, que você só consegue enviar determinado campo no payload se você é um usuário com o grupo do Google Tal.

  
  

### **00:12:37**

  

Então ele condiciona bem granularmente, né? Não a nível de end point, mas a nível de campo do payload. Grupo do do grupo do Google. É, por exemplo, eles querem habilitar mais features pro time de pricing do que pro resto da tripulação. Ah, tá. Tá. Entendeu? Eh, então eles fazem isso no nível da aplicação, não no nível do cong, porque no cong você não consegue ter esse nível de granularidade.

  
  

### **00:13:00**

  

Esse tipo de coisa num futuro mudaria para alguma coisa de GCB ou é o acho que o equivalente poder ser o do grupo do Google seria no OCT, sim, mas o regra de autorização entra na aplicação. Só forma que tiver entregar esses processos. É, o enforcement tem que tá na aplicação. Isso tá configurado hoje via um y lá da outra aplicação, eh, via uma DSL do Spring Security, então via anotation.

  
  

### **00:13:31**

  

Pô, eh, e aí, enfim, tudo isso acontece via esse secret que eu mencionei, que ele é assinado pelo Cong e repassado pelas aplicações. Isso também se a gente decidir que a gente venceu o passes que não sou. Sim, perfeito, perfeito. É, mas de todo jeito é só a informação de de eh identidade de grupo. É, não é só isso lá que tá bolando.

  
  

### **00:14:01**

  

É, exato. Exato. Tem tem muito mais coisa, mas enfim, nesse nesse contexto sim. Legal. E aí, passando bem rapidinho, como acontece no caso de agentes, eh, um cliente enviou uma mensagem que vai passar pela, aqui foi bem resumido, na verdade, porque o público, né, era menos técnico, mas o cliente vai mandar uma mensagem via WhatsApp.

  
  

### **00:14:24**

  

Essa esse WhatsApp vai ser atendido pela plataforma. Aí, enfim, tem Twitter, enfim, tem várias coisas aqui que tá resumido, mas isso vai chegar como uma requisição para um agente. Essa requisição quando ela chega, ela não tá autenticada como usuário, porque eu teve vários intermediários aí no meio. Então, é uma uma request que chega descontextualizada pro agente e no design atual é o próprio agente que decide qual que é o usuário que tá autenticado, porque eu não tenho nada na plataforma que gana essa autenticação.

  
  

### **00:14:55**

  

Uhum. Então ele que tem que saber que, cara, eu tô falando com o Mateus, então é o CPF do Mateus que eu vou usar na hora de fazer minhas buscas. Eh, e é o próprio agente que poderia ser confundido e consultar dados de outras pessoas, tá? Hoje não tem nada na plataforma que evita que isso possa acontecer.

  
  

### **00:15:15**

  

A gente não tem nenhum ray padrão, né? Isso fica dependendo do próprio desenvolvedor, do agente, garantir que ele coloque uma restrição eh explícita no pronto, por exemplo. É, é isso. Isso poderia estar em duas camadas, né? Poderia tá no guard rail, como você tá falando, mas também é uma questão de design da tool.

  
  

### **00:15:39**

  

Apesar da é da da gente da PI, por exemplo, quando tu vai chamar algum, quero listar os incrédos de tal pessoa, aí tu recebe esse ID, esse ID pode ser randômico e tu tu precisa realmente validar se esse ID que foi passado pertence ao Mateus, não só receber. Se no end point não ter tratamento, vai dar o o o agente consegue acessar qualquer coisa, né?

  
  

### **00:16:11**

  

E aí eu acho que a gente assim muito disso é a questão de desenvolvimento do próprio agente, mas também é a plataforma não ajudando, porque diferente do us case de uma request síncrona que você tem com secrete contas, que você propaga, etc. Nesse cenário de agentes você não tem nada. Beleza. Eh, aqui o figura que o que o Rafa comentou, eh, cara, 78%, na verdade não é essa, até mais para frente, 78% dos serviços aceitam requisição de qualquer outra aplicação interna.

  
  

### **00:16:51**

  

Então, pensando nesse cenário aqui, né, cara, esse agente, se ele é um agente que ele tá autenticado como uma aplicação interna, significa que ele acessa 78% das aplicações da Creditas, mesmo que ele só precise falar com uma. Se a gente tiver um negócio que é mais inteligente ali, por exemplo, ele pode pegar um teste de 70% das É porque a nossa, os nossos agentes hoje eles têm pouca autonomia, sim, né?

  
  

### **00:17:19**

  

Eles só tem as as tools que a gente explicitamente delega para eles, mas a tendência não é necessariamente a gente ficar nisso, né? A gente dá mais autonomia para eles. Meu ponto é mestre brecha também ali, né? Não sei se teria com talvez um imprompt, né? Inje intencionado. Poderia. É, é que o o agente ele vai achar a brecha eventualmente nas Tols que a gente dá para ele.

  
  

### **00:17:47**

  

Então, a gente insegecuta nada, né? Só chamado de inferência. Então, mas se a gente dá tools com maior nível de autonomia, e aí é só uma questão de design da tool, cara. Hoje pode ser alguém que tá criando uma TU de chamada de request arbitrária. A gente não tá sabendo. É dois palitos pra gente ter um prompt injection com movimentação lateral.

  
  

### **00:18:07**

  

Mas ali você considerou que tá 100% sendo via MCP e tudos, né? Eu acho que tem a gente que bate direto na aplicação. Não sei se tem ainda, mas antes até não, mas é de todo jeito. Bater na aplicação é uma Tol que a gente expôs. É. Ah, tá. A tudo que você tá falando não é tudo um cluster MCP.

  
  

### **00:18:27**

  

É, não, não digo tudo ponto de vista de o que que a gente tá expondo para LLM. Não, não. E um outro ponto, esse enforcement que a gente tá dando é no código onde o agente roda, né? Exato. A gente não tem nenhum enforce do lado do MCP Server ou do IP G que fazer exposição para dizer que esse agente tem esses pode chamar esses esses points, não é?

  
  

### **00:18:52**

  

O que a gente tem é no nível do LLM, né? As pergunta do Thiago, a gente tem algum agente hoje usando plantar as opressões? Tem. Então, sinceramente são todos são diretos. Não, não é uma é uma mas é, mas é uma tool do serviço. É isso que eu diz. É, é uma tool no sentido, não é um MCP, mas é uma tool no sentido de que assim, tu baixo nível, né?

  
  

### **00:19:18**

  

Você chama o LM e você fala: "Olha, se você precisar, você tem essas tools disponíveis. Uma dessas tools pode ser chamar apda Creditas". Ah, exato. Sei. É, exato. É que o muitas vezes hoje se usa Tool igual MCP, não é a mesma coisa porque dentro do MCP tem tools também. Boa. Eh, e além disso, eh, quase ninguém checa de quem que é o dado.

  
  

### **00:19:47**

  

Isso aqui é bola, tá? eh, é o tipo de vulnerabilidade que a gente teve no incidente, que é as aplicações recebem a requisição, não verificam de quem se a quem tá recebendo aqu quem se o herner que tá fazendo aquela requisição pode acessar aquele registro em específico ou se há contexto para justificar você tá acessando aquele registro.

  
  

### **00:20:11**

  

No máximo a gente valida que aquela aplicação ou enfim, aquele usuário ele está em determinado grupo do Google. que deveria poder acessar esse tipo de registro, mas não aquele registro em específico. Eh, a gente tem toda aquela metodologia de do security context, mas a maior parte do nosso tráfego não carrega um security context que traga qual que foi o usuário que originou a cadeia de requisições.

  
  

### **00:20:39**

  

Então, ou essa cadeia é perdida no meio, ou então são coisas bets internos, etc., que fazem isso eh sem contextualizar. Então, na prática não dá para aplicar isso porque eu tenho um serviço como Persons ou enfim qualquer outro serviço mais interno da plataforma que tá recebendo uma requisição de outra aplicação, o GET. Так. a edital e ele não tem como se basear para saber se aquele get deveria ser autorizado ou não.

  
  

### **00:21:05**

  

Tudo que ele pode fazer é autorizar, que ele não sabe qual que é o usuário que requisitou lá no início. Eh, aí uma busca aqui, enfim, acho que vale um asterisco nesse eh nesse número porque foi Claudinho buscando, mas ele só encontrou seis instâncias de aplicações que de fato estão checando o ownership do dado sendo buscado. É, então é algo bem comum na plataforma, tá?

  
  

### **00:21:32**

  

Seis seis seis seis seis seis eh das 6 de 400. É, vamos lá. E nenhuma das credenciais de uma das dos casos de agentes fazendo chamada de API que ele encontrou tavam carregando o contexto do usuário original. Faz sentido, né? Porque no caso de WhatsApp a gente não consegue fazer isso até e no log a gente também não conseguiria pegar nada disso não, porque não tem nada.

  
  

### **00:22:01**

  

Você vai ver o payload do Leb Hook. Só esse é o ponto que eu tenho. Bom, o pessoal de negócio não gosta, né? Mas eu tenho falar para eles de como a gente garante que o usuário que a gente tá falando lá é o usuário mesmo que a gente quer falar, né? Uhum. Provavelmente deveria ter algum tipo de sistema que conseguisse checar isso para garantir que não fosse só me fala só CF.

  
  

### **00:22:22**

  

Uhum. E um contato. Eu garantia. É, tem duas camadas aí. Tem a autenticação do usuário, que é isso que você tá tocando, né? Saber que o usuário é ele mesmo. Aí sei lá, você pode falar de biometria, você pode falar de uma autorização no app, alguma coisa assim. Mas dentro de casa, a gente também tem que ter um jeito de propagar essa autenticação para dentro, porque do jeito que tá, eh, como a gente não tem como propagar, a gente pode acessar dado de qualquer cliente.

  
  

### **00:22:53**

  

Boa aí, proposta de novo modelo. Agora vai, hein? Feca vai tocar. Legal. Eh, cheio de de buzwind. Sim, sim. moda. É isso, é isso. Se apresenta isso aí, já era. É isso, é isso. Eh, cara, quatro pilares diferentes, tá? Eh, eu até apanhei um pouco para saber que ordem que eu falava isso aqui, porque uma coisa meio que correlaciona com a outra, mas primeiro deles é Transaction Tokens.

  
  

### **00:23:29**

  

Eh, aquele modelo lá do Security Contest, Renatinho, lá em 2019, ele tava com uma ideia legal. Porque esse mesmo modelo ele virou algo, não idêntico, mas algo muito parecido com ele. Hoje é um padrão em stand. Uhum. Tá? Eh, então é algo que muitas empresas encontraram com problema em comum. Então, a questão é que a gente tá com um modelo proprietário que tem problemas, tem um modelo mais padronizado que tá emergindo, a gente poderia aproveitar para migrar para um modelo padronizado.

  
  

### **00:24:02**

  

Era bom que menino que é futuro. Eh, isso aí. Eh, segundo um modelo de permissões explícitas com catálogo de permissões, aí eu explico melhor depois. modelo de delegação, eh, de acesso. Então, ter um jeito estruturado de como aplicações assumem o papel do usuário e identidade de workload de um jeito separado de identidade de usuário.

  
  

### **00:24:31**

  

Mas todas as coisas se combinam. Primeiro, transaction tokens. Eh, cara, acho que muito do que a gente falou até aqui com o Secret Context, mas tentando ser mais sintético, tornar isso obrigatório. Eh, então hoje a gente criou, a gente até hoje criou um modelo do request security context que era optin, que se você passar, legal, parabéns, se não passar, tudo bem.

  
  

### **00:24:56**

  

A ideia é ter uma quebra aqui e exigir que ele seja sempre repassado, tá? eh, e que as aplicações principais da plataforma eventualmente passem a rejeitar requisições que não tenham esse transaction token. O transaction token sem sendo algo que é criado pelo pelo nosso APGAT no momento que a requisição entra na infraestrutura e é imutável a partir dali e que descreve qual que é o usuário, o contexto da requisição, né?

  
  

### **00:25:27**

  

Não só usuário, tem, por exemplo, a gente pode carregar ali IP de origem, eh, sei lá, qualquer tipo de contexto relevante para autorização dentro desse token que é imutável. As aplicações elas passam a ser obrigadas a repassar esse cara. Eh, e em casos em que a gente precisa de uma transação sendo iniciada internamente, né? Por exemplo, algo que é um bet agendado que processa 10.000 requisição, 10.000 clientes por noite.

  
  

### **00:25:59**

  

Tudo bem? Esse serviço passa a ter a permissão de criar novas transações internamente, mas é só ele. Eh, não algo, né, solto como como é hoje. Então, isso aqui sozinho ele não muda muita coisa, mas o fato dele ser obrigatório, eh, ele junto com a questão da da do catálogo de permissões, ele começa a desbloquear algumas coisas, tá?

  
  

### **00:26:26**

  

Então, segundo pilar, modelo de permissionamento explícito. Então, hoje a gente não tem um modelo de permissionamento. O que a gente tem é autorização eh associada direta à identidade do usuário. Então, eu não digo esse serviço está protegido pela permissão read personal. Eu digo, esse serviço ele é acessível por pessoas com grupo do Google Tal.

  
  

### **00:26:51**

  

Eh, e aí eu fico implícito no meio do caminho que existe alguma alguma decisão de permissionamento que eu tomei ao fazer isso, só que não tem nenhum lugar que eu consigo olhar e falar: "p\*\*\*, deixa eu pegar o Mateus aqui e ver todas as permissões que ele tem. Isso não existe." Eh, e dado que eu não tenho isso como conceito, eu também não tenho como condicionar isso dinamicamente, né?

  
  

### **00:27:14**

  

Por exemplo, tem algumas permissões, aprovar crédito. Cara, talvez eu queira ter uma uma restrição de dizer que aprovar crédito é algo que eu só posso fazer em horário comercial. Eh, hoje eu não tenho onde enforçar isso, não tenho onde declarar isso, porque a permissão de de aprovar crédito não existe, só existe pertencimento ao grupo do Google de crédito.

  
  

### **00:27:38**

  

Eh, além disso, eh, como essa permissão, essa autorização é muito orientada à identidade eh e não a o contexto da requisição, ela não tá associada naquele ponto do dos contexto de segurança da request. Eh, e aí minha proposta aqui seria a gente associar uma coisa a outra, né? E o melhor exemplo, né? Enfim, trouxe aqui uma tabelinha de diferentes tipos de permissão que eu estaria propondo, mas acho que o melhor deles é esse da transação.

  
  

### **00:28:13**

  

Então, imagine um tipo de permissão que é escopado para a transação. Eh, e aí a semântica dela seria de eu dizer que essa aplicação ela tem permissão de ler pessoa, alterar pessoa, etc., desde que essa seja a pessoa sob a qual é a a transação atual, entendeu? Então eu tenho uma aplicação que eu tô dizendo, cara, você vai receber um transaction token porque ele é obrigatório.

  
  

### **00:28:45**

  

Esse transaction token, ele vai me dar o ID da pessoa que veio lá do início. Você usa esse cara, você propaga ele para falar com persons. Se você tentar ler ou alterar, enfim, whatever. O ID dessa pessoa você consegue de outra não. Chato, o cara quer matar a Edward Design, cara. É, é, é, é a tentativa.

  
  

### **00:29:07**

  

E aí a premissa aqui é que boa parte do que a gente tem de workload é orientado a uma transação que tá acontecendo, né? Então, se eu tô lendo o dado do Mateus, é porque eu estou falando sobre o Mateus por algum motivo, não é porque eu aleatoriamente quis bater no ID dele. Eh, então a grande maioria das concessões de permissão deveria ser desse tipo aqui.

  
  

### **00:29:31**

  

Vai ter exceções, vai, sei lá, preciso fazer algum bet que eu quero ler todos os usuários e nadin plantes. É fazer essa pergunta agora. Qual é a chance de todo mundo? Ah, eu isso aqui é muito difícil de implementar. Eu vou colocar um Todo mundo vai poder ter todo acesso aqui. Sim, cara.

  
  

### **00:29:47**

  

Existe, existe. Mas eu acho que é, pelo menos a gente tá dando a opção da pessoa não fazer assim. Agora é, tem uma pressão para você fazer de um jeito diferente. Tem alguns serviços centrais que se a gente focalizar energia neles e falar: "Olha, por exemplo, Persons é um ótimo exemplo. Persons, cara, não vai dar permissão de all.

  
  

### **00:30:08**

  

Você vai ter que estar muito bem justificado. Caso contrário é da transaction. Cara, você já engasga boa parte dos cases, sabe? Outra partida a gente vai ter galerinha fazer pr test, encontrar vulnerabilidade pro time para fazer coisa. É, e fica um pouco mais eh enumerável esses casos, sabe? Porque você vai ver quais são serviços que tem permissão de vai tá em um lugar estado, sabe?

  
  

### **00:30:40**

  

Exato. Mais do que isso hoje o Thaago a gente dá a possibilidade do deve ter como corrigir. A gente vai lá ponta o cara vai, sei lá, inventar uma forma de corrigir. Uhum. Então isso também é ou ele vai devolver a bola pra gente, mas como é que eu corrijo isso? Exato.

  
  

### **00:30:57**

  

Não tem a primitiva para você corrigir do jeito certo. É. E aí, putz, pegando o gancho nessa dúvida do Thago, eh, isso é definido no repositório da aplicação ou isso é definido em um repositório central, como é a dinâmica do Cong, né? E aí, enfim, essencialmente isso acaba permitindo que a gente não só enumere, mas até corrija de forma relativamente esse tipo de causa.

  
  

### **00:31:23**

  

A intenção é ser um repositório central. Legal. Tanto a declaração da permissão, eh, que declaração da permissão, pensa, cara, é um yamel dizendo, existe a permissão person, certo? E aí tem uma descrição humanos e tal e tal e tal. Beleza. É, e os seus é seus estagiários. Eh, e no mesmo repositório, enfim, um repositório análogo, você tem um catálogo listando.

  
  

### **00:31:56**

  

Eh, perdemos já. Acabou. Era 45. Era 45. f\*\*\*, né? f\*\*\*, né? c\*\*\*\*\*\*. Ok. Mas quer quer? Vamos continuar no mesão lá do outro lado. Vamos, vamos. Pode ser. pergunta se marcando 15 minutos nem vai bem a gente terminar não não fica a gente muda exam pode só em três em vários obrigado.

  
  

### **00:32:35**

  

Obrigado, viu? Eu eu o para mim o surpreendente não é nem reunião terminando em 45, é reunião começando em 45. Boa. E aí um repositório declarando quem? M. o que que existe de permissão e quem pode usar e outro repositório declarando eh declarando a concessão de permissões para aplicações, certo? Quais aplicações tem quais, certo?

  
  

### **00:33:10**

  

Pode ser o mesmo repositório. Enfim, acho que é acho que é isso, é miner, mas mas acho o ponto principal é isso, tá fora do, isso ele tá centralizado. Eh, aí a gente tem o repositório central com esse ponto, né? Até tem um spoiler aqui do connection, depois a gente fala. Eh, aí a gente passa a usar um modelo de separação de de policy enforcement policy decision, que é modelo em que a aplicação ela é responsável por fazer o enforcement da permissão, ou seja,

  
  

### **00:33:48**

  

recebi uma request para ler pessoa. Eu preciso confirmar que essa request está autorizada para isso. Só que a aplicação ela não é quem sabe se essa request está autorizada, ela pergunta para um police decision point. Então o a aplicação ela faz o enforcement da decisão, mas não é quem decide. Quem decide é um outro componente que é o o PDP.

  
  

### **00:34:15**

  

Aí aqui tem várias instâncias possíveis. Tem o Open Policy Agent, tem o Open FGA, tem eh a WS Verifieds, né, via, enfim, tem n implementações diferentes aqui. Mas essa arquitetura de separar as duas coisas, ele até tá melhor especificada nesse padrão, nessa convenção chamada Alfzen. acho muito bonito, eh, que é começou muito com o Open Poly Agent, né, o Opa, mas hoje em dia é mais eh tem vários implementadores.

  
  

### **00:34:50**

  

E a ideia é separar isso porque, cara, eu tenho minha aplicação que ela foca em uma permissão específica, enfim, as permissões que ela conhece e aí a concessão de permissões fica separada da aplicação. Hoje a própria aplicação tem que saber, por exemplo, esse exemplo de pricing que eu dei, tem tá hardod pring o grupo pricing @accreditas tem essa permissão, pode acessar esse independ.

  
  

### **00:35:13**

  

A ideia ser para isso. Beleza? Próximo pilar, delegação explícita. Eh, aqui vai ficar um pouco mais alto nível, mas o ponto é que a gente hoje não tem um jeito de casos como agentes assumirem o papel do usuário, certo? Ali o agente ele precisa receber hoje uma identidade de workload como qualquer outro, uma permissão de workload que pode fazer qualquer coisa.

  
  

### **00:35:44**

  

A ideia aqui seria a gente ter explicitamente o design de eh de delegação de acesso que essas aplicações elas passam a ter essa permissão e a gente cria condicionais em volta disso Tá. o que que o que que o agente tem que demonstrar para poder assumir o papel daquele usuário. Então aí no caso do agente que fala por WhatsApp, ele precisa, por exemplo, parar para um serviço de de concessão de acesso o ID da conversa com o qual ele tá falando com o usuário.

  
  

### **00:36:18**

  

E aí a gente vai bater lá na plataforma de comunicação e vai verificar, não, beleza, esse usuário aqui é o Rafa Lel, eh, você de fato tá falando com ele, então a partir de agora você pode assumir o papel dele e aí você, o agente pode fazer requisições em nome dele, não em nome de qualquer usuário. Eh, esse mesmo modelo, ele se aplica também para casos de BFFs que hoje também se apresentam como uma aplicação qualquer, sendo que elas na prática deveriam fazer só o que o usuário pode fazer.

  
  

### **00:36:47**

  

Então tem duas coisas que a gente tenta atender aqui. Uma coisa é você assumir o papel de um usuário específico, não qualquer outro. E segundo é você estar limitado aqui o que eles o que aquele usuário pode fazer. Então se o Rafa não pode aprovar o próprio crédito, um agente assumindo o papel do Rafa também não pode.

  
  

### **00:37:07**

  

Droga. O agente ele vai assumir então o papel. O agente recebe as autorizações do do cliente no final. Uhum. Exato. Permissões do cliente. Exato. Um subset das permissões do cliente. Sim. Então ele pode no máximo fazer tudo que o cliente pode, mas aí a gente faz um design também de dizer, cara, o cliente ele pode alterar o próprio endereço, mas esse aqui é um agente de, sei lá,

  
  

### **00:37:39**

  

de negociação que não faz sentido essa ação nesse contexto. Ele chamar um agente, aí sim, exato. Exato. Ele não pode alterar a própria senha, o próprio celular e aí mandar um reset de senha pro celular Exato. Ele não pode fazer um takeover da conta do usuário. Exatamente. e de repente deligar para uma outra pessoa, porque daí vira uma fonte.

  
  

### **00:38:01**

  

Só mais uma dúvida aqui. Eh, o, não sei se você vai falar mais para frente aqui, mas o quanto essa essa parte de habilitar o ALF e a Pins, ela tá ela tá como dependência da primeira parte ali do sistema de de propagação. Eh, o contrário, na verdade. E essa parte aqui depende do resto, na verdade.

  
  

### **00:38:32**

  

É, não, minha pergunta porque isso daí é um caso mais urgente, minha dúvida é porque isso daqui é uma camada mais do usuário, né? Sim. Então, por exemplo, pra gente habilitar as coisas que necessitam de autenticação de do cliente ali, eh, no ou no chatt, a gente precisa ser via, que é o padrão a Sim. Se a gente consegue habilitar isso, a a gente consegue habilitar os cases lá autentindicados, né?

  
  

### **00:39:03**

  

Não necessariamente isso vai refletir uma grande mudança no nosso backend. Aí minha dúvida é mais se nesse caso a gente consegue fazer as duas em paralelo para não travar, por exemplo. Vou eu vou tocar nesse ponto no final. Pegar pegar. Eh, aí, só para fechar o último pilar, eh, a gente precisa separar a autenticação de usuário da autenticação de workload, porque hoje a gente trata os dois da mesma forma e acaba trazendo restrições de um pro outro também e acaba

  
  

### **00:39:35**

  

não atendendo nenhum dos dois bem. Então, a intenção aqui seria a gente trazer modelos até mais modernos de como autenticar workloads. Aí a gente pode desde token do do próprio Cubnet, da Service Account, falar de adotar spire SPEFV Spire ou Service Mash, mas formas que não dependam do nosso mesmo modelo de autenticação eh de usuário. Eh, e ter também um modelo de de autorização ponto a ponto aqui, né?

  
  

### **00:40:06**

  

Aí eu gosto, eu não gosto desse nome, o connections, mas enfim, a ideia é separar do permissions, tá? que é eu poder dizer que inclusive workloads que não falam com o usuário, não tem nada a ver com o usuário, eles possam ser autorizados para par também. Então eu dizer aplicação A só pode falar com a aplicação B e C, independente de qual que é o usuário que eles estão falando.

  
  

### **00:40:30**

  

É, uma vez lá em a gente tava falando sobre isso também, tipo, no passado, sabe? Tem uma autorização par a par de quem pode chamar os modelos, tem tem tudo a ver, tá? Tem tudo a ver. que isso aqui é uma uma um tema essencialmente de infraestrutura, mas que a gente no modelo atual tenta resolver na camada de aplicação.

  
  

### **00:40:52**

  

E aí eu acho que isso que gerou essas tensões e acabou não ficando no modelo legal, tá? Então o mecanismo em si tá em aberto, acho que tem bastante para discutir aqui em termos operacionais ainda, mas o ponto é, a gente precisa separar essas duas coisas. tem um jeito padronizado de autenticar as aplicações que permita conceder aquelas permissões lá do início de um jeito forte, permitir comunicação lateral entre aplicações sem depender do IP gatway, como a gente depende hoje.

  
  

### **00:41:22**

  

Eh, mas ainda ter o mesmo modelo. E aqui eu, né, mais alto nível, gostaria de colocar isso no mesmo repositório declarativo que a gente coloca de permissão de usuários, eh, da permissão, né, granular. eh dizer qual aplicação fala com qual. Eh, e aí isso tira a pressão do resto do modelo de lidar com a aplicação também.

  
  

### **00:41:50**

  

Boa aí, cara, tabelinha, Claudinho, assim do que que do tipo de iniciativa que tá meio que bloqueada nesse tema. Acho que eu vou passar mais alto nível porque a gente já falou. Eh, e aí, como que a gente chega lá? Eh, que é a pergunta anterior do Thiago. Cara, eu acho que isso aqui assim para funcionar ele tem que ser deploado no todo, mas é perfeitamente plausível a gente começar com foco nos agentes em si e a borda do que eles acessam hoje.

  
  

### **00:42:19**

  

Então, começar com esse modelo de delegação, começar com o modelo de assumir papel do usuário, eh começar com transaction tokens nessa borda e começar com permissionamento nessa borda. Eh, acho que a gente consegue desbloquear as iniciativas que estão mais pegando e consegue começar de cima para baixo no enforcement dessa parada até que eventualmente a gente chega eh em todas as aplicações.

  
  

### **00:42:51**

  

Eh, não é muito simples. Eh, tem ainda mais detalhes do do Migration Pf que tem que desenhar, mas eu enxergo que é plausível. Eh, aí a gente fala de como implementar. Acabou. Eh, eh, que cara, acho que grande ponto aqui é a gente não tem gente suficiente para tocar isso hoje. É, aí a minha dúvida aqui é também, eu imagino que de modo geral, não sei a impressão de vocês, o quão atrasado a gente tá no tema não de agentes.

  
  

### **00:43:30**

  

Esquece agentes. Uhum. Se não fosse o desafio de agora, o quão atrasado do ponto de vista de solução c a gente tá comparado com mercado, quais são as soluções padrões para resolver esse tipo de problema? Esquecer um agência. Por que eu tô falando isso? Porque eu imagino que vão ter eh debater padrões de mercados bem definidos, ferramentas que solucionam já esse desafio que não é o desafio de hoje.

  
  

### **00:43:59**

  

Uhum. E aí a segunda pergunta é, olhando pro mercado também, eh, todo mundo deve estar passando um desafio parecido quando a gente tá falando de agentes, né? e o qual essa solução tá alinhada com os padrões que estão nascendo no no mercado e se há algum tipo de ferramenta que possa também se todo o processo. Isso aí quanto que a gente tá pensando qu em desenvolver isso dentro de casa só ou se a gente tem alguma solução e poderia acelerar o processo também.

  
  

### **00:44:34**

  

Essa eu queria que os Mateuses respondessem, porque eu vou dar uma percepção muito envezada de se a gente tá atrasado ou não. Enfim, eu acho que o desafio aqui é muito mais do que a gente falou de arquitetura. Então, quanto a gente tá atrasado ou não, não se depende muito de, enfim, o que eu já vivi, né?

  
  

### **00:44:56**

  

que eu posso falar eh bom Tem o santoer do tamanho que é. E a gente tinha desafios parecidos. Tem um de não temos mais sem das aplicações conversarem entre si e que ainda não ainda não atual de agente ainda. Falou gira o contexto a gente. Eu acho que cara tem empresas que estão muito muito mais à frente da gente obviamente, mas esse é um cenário meio geral, cara.

  
  

### **00:45:25**

  

Eu diria que boa parte do que a gente vê de vulnerabilidades hoje no mercado são em decorrência de bola, de falas de autorização. A o bola, que é o que a gente pegou no incidente passado, é geralmente um tá entre os stop que a gente pega de contabilidade, é broken objectization, de autorização, basicamente é o famoso que é isso, né?

  
  

### **00:45:53**

  

É um tema avaliação de autorização quando você chama o serviço, que é o que a gente um incidente, que é o que a gente tá vendo agora. Eh, cara, solução, acho que não tem uma solução de prateleira assim, que a gente possa ir lá e comprar, resolver problema, porque, enfim, arquitetura que a gente falou aqui, tem muita questão de decisão de arquitetura do passado das nossas aplicações que talvez vão ter que se readequar, se reajustar, ainda que a gente queira comprar uma solução de prateleira para resolver.

  
  

### **00:46:24**

  

Sim. Eh, eu tem uma posição bem parecida, principalmente quando trabalhei até com o Varelo na plataforma digital, a gente tinha uma abagem muito parecida com o que a gente tem aqui hoje, que é ter uma Lib Spring. A partir dessa Lib Spring, a gente ã divulga pros times e eles usam para autenticar e autorizar os usuários, mas ainda tinha alguns defeitos, principalmente paraa comunicação Lest entre as aplicações.

  
  

### **00:46:53**

  

tava sendo mirado muito a nível de service, só que service colocando dentro do teu clâncer traz muita complexidade em em vários temas. Eu acho que a gente tá eh na grande maioria no mesmo no mesmo problema assim de tentar resolver. E até eu acho pouqu complementando, eh, quer dizer, indo um pouquinho além, falando um pouquinho de agentes.

  
  

### **00:47:22**

  

Esse problema de agentes, eu acho que tá eh eh todo mundo tá na mesma página, trabalhando na mesma página e isso se reflete até nas especificações que estão sendo construídas, porque a grande maioria delas e ainda estão em desenvolvimento, elas não estão publicadas. Então é um desafio que todo mundo tá trabalhando junto. É, eu não ia falar sobre isso, mas eh cara, ETF ainda tem bastante eh request aberta, né, sobre sobre o TR.

  
  

### **00:47:52**

  

Então, todos, pô, é o primeiro passo antes de você começar a ter, sei lá, bigtec tacando dinheiro em produtizado. O próprio Tokens que o o comentou é que tá em fase de desenvolvimento. Tem o ID Jago que tá em fase de desenvolvimento e às vezes ainda tem ramificações. Por exemplo, a O tá puxando uma que ele tá chamando de chá, que é a mesma ideia do ed.

  
  

### **00:48:22**

  

Nossa, ó. É, mas é é um assunto bem quente. Não, eu tô tô perguntando porque se a gente assim se várias empresas três estão tendo problemas, mas a grande questão também é, pô, como é que eles estão resolvendo esses problemas agora? Porque na verdade o ponto dos agentes deixa isso mais lá dentro. Será que eles estão indo para um mesmo caminho de solução nosso?

  
  

### **00:48:46**

  

Pode ser complexo e difícil ou eles estão olhando de uma maneira diferente? Eh, e tendo uma outra forma de solucionar, só dúvida mesmo, provocação pra gente talvez até tentar uma conversa com grandes players que a gente acha que pode estar mais avançado nesse sentido para entender como eles estão resolvendo o problema. O próprio Pick Pay, por exemplo, ele já tem exposto um MCP, a gente já tem como fazer algumas coisas via eco dele, fazer chamos através de Ari.

  
  

### **00:49:17**

  

É interessante um pouco a gente não, eu não sei exatamente como que funciona por baixo, mas seria um norte interessante. Lá no PP eu consigo contato pra gente uma conversa. Certo. Se a gente já tivesse com essas questões de autorização resolvidas, né? Se isso a gente não tivesse olhando para É, nesse sentido a gente tá atrasado.

  
  

### **00:49:38**

  

É, é por isso a pergunta se se tipo assim a gente tá no mesmo nível e outras empresas tm um problema de autorização parecida, eles estão indo para dois caminhos. Ele também não resolver isso na raiz, que resolveu o problema de atualização, que é o que a gente tá indo aqui, ou eles estão indo para um caminho talvez diferente que a gente não sabe como, mas conhecer um pouco os caminhos ali e direções que o pessoal tá tomando.

  
  

### **00:50:01**

  

Provavelmente eles estão mais um desafio de agente, que esse que o Anteus trouxe, um passinho à frente. A gente ainda tem que corrigir o É por isso que a minha pergunta era se a gente tá atrasado, né? Mas assim, eu eu eu entendo que sim, tá? Eu acho que 80% do que eu mostrei aqui é débito técnico nosso.

  
  

### **00:50:20**

  

Eh, é coisa de da nossa arquitetura que tá defasada em termos de autenticação e autorização. E aí o resto do argumento dos 20% é voltado pra gente falando que olha, pra gente resolver esses 20% que são específicos de a gente, a gente tem que resolver os 80. Então assim, obrigatoriamente a gente tem que resolver os 80. A gente não tem um caminho aqui.

  
  

### **00:50:43**

  

É assim o o pouco esse design de de começar pelas bordas é isso do tipo, olha, eu tento começar pelo mundo novo aqui, sim. Só que isso vai ser limitado se eu não se eu não expandir pro resto, tá? A gente não tem a gente tem como conversar pela board, a gente precisa resolver os 80% e a gente não tem uma solução padrão de mercado queia a gente acelerar nesse momento.

  
  

### **00:51:07**

  

É, na verdade aqui dentro tem soluções de mercado que eu que eu toquei, sabe? Tanto a RFC de transaction tokens quanto o ponto de ter um PDP separado, etc. Isso não é desenvolvimento nosso, isso é adoção de ferramentas do mercado. Pens. Ah, não, mas n uma plataforma que cara, até pode ter do tipo tem ferramentas de autorização nesse mesmo modelo, eh, signal fizens, etc., que são, por exemplo, SAS, a WS Permission, AWS Permissions, tem, sei lá, o osso, tem,

  
  

### **00:51:38**

  

sei lá, tem mais uns cinco que eu é que eu que eu me deparei pesquisando, mas assim, a maior parte do problema é dentro de casa. Eh, adotar esse cara pode dar um painel bonito ao invés da gente ter um repositório no GitHub, mas não vai mudar o fundamento do problema, tá? Eh, mano, você você pode volar dois slides por favor quebrar toda a nossa teoria.

  
  

### **00:52:05**

  

Não, não, não, não, não. Que isso? Eh, eu já resolvi isso. Certeza. gente aqui um pou eh acho que assim, essencialmente e eu entendo talvez pensando em segmentação de responsabilidade de capacity eh o ponto de connections é onde mais conseguiria contribuir dado o contexto, sei lá, as alternativas de token federado ou serviceh, etc.

  
  

### **00:52:31**

  

aí separar eh eh connection entre aplicações de autorização e autenticação. Acho que perfeito. Eh, só assim, eu tenho uma opinião a respeito, talvez muito envezada, mas o quanto você vê esse assunto, eh, evolução das connections como um bloqueio para evolução no assunto de autenticação e autorização via transaction token, eh, uma é pré-requisito para outra? Eu acho que elas eh, deixa eu formular, eu acho que o modelo de transaction tokens é um pouco blocker,

  
  

### **00:53:15**

  

pelo menos para esse modelo de identidade de workloads e connections funcionando full. Porque o ponto é hoje qual que seria uma dor, se você começasse só com isso aqui, qual que seria a dor que você ia bater pro Secret? Não, justo, justo, né? Então o o transaction token, ele surge como um jeito de habilitar que isso aqui seja possível.

  
  

### **00:53:39**

  

É, é justamente por isso que eu tava, eu tava imaginando que a ordem das coisas seria o inverso. Não começo com connection, mas sim com transaction token. Eh, até como forma de de acelerar a adoção de É, é que eu não preciso disso para acelerar a adoção de cor. É, é, é. Eu eu entendo que conseguiria, pelo menos um mapeamento, essa para ver quais são as aplicações que aquela aplicação conversa.

  
  

### **00:54:03**

  

Não, não. Perfeito. É, é que aí o grande ponto é o a adoção de transaction token e facilita a adoção de uma de uma solução de connection ponto a ponto, mas o contrário não é verdade. Então eu não ter um mecanismo de connection não me bloqueia na adoção de transaction token, eh, da migração do modelo atual para modelo baseado em em connection token, mas eu ter uma uma um modelo de autenticação, na verdade até o modelo atual já seria o suficiente.

  
  

### **00:54:32**

  

eh, salva a premissa de que hoje a gente faz isso e fora do cluster e fazer isso dentro e eventualmente eh eh causar um pouco mais de fricção pensando no modelo de de transição, mas isso daqui não é um requisito essencialmente para eh para que os agentes possam impersonar corretamente a a identidade de um usuário, enfim, trar o modelo de transf Eu eu concordo, não é um pré-requisito.

  
  

### **00:55:03**

  

O que isso aqui habilita é a gente parar de usar o internal client e parar fire e aí você limitar a movimentação lateral. Exato. Eliminar a a movimentação lateral e você ter um jeito eh de da outra aplicação fazer o enforcement da poli sem depender do gator centralizado. Eh, de todo jeito a gente vai precisar de um modelo de transição, beleza?

  
  

### **00:55:28**

  

Eh, até para falando como us case, como você falou, uses fora do cluster ou mesmo no cenário de de migração, a gente vai precisar de algo que não dependa, sei lá, digamos que a gente adopte um serviceh, algo que não dependa desse service, tá? Então eu concordo com vocês, só que não é blocker pro resto, tá? E e aí até pegando esse gancho que você falou de modelo de transição, eh, o quanto faria sentido, porque assim, a gente deu um passo que foi tornar eh, a mudar o comportamento do Crditas eh JWC, JT para denai por default.

  
  

### **00:56:05**

  

E essencialmente você precisa explicitar quais tipos de de conta, com qual tipo de de conta você eventualmente, enfim, eh eh autoriza para aquela roda. O quanto faz sentido pensando em modulo de transição, te dar um step além e forçar com que seja necessário que você defina quais são, inclusive os internal internal clients que falam com você, porque isso a gente já consegue aferir, conseguiria fazer uma onda de loading inicial, eh, pensando em facilitar essa transição pro modelo de transaction token que você comentou.

  
  

### **00:56:42**

  

E esse caso do Bootstrap é algo que eu tinha considerado também. Eh, aí para mim é uma questão aberta se a gente faz isso ainda dentro do modelo de internal clientou, se a gente usa como forma de bootstrap de um modelo de eh com um diferente de de identidade de workload, tá? Yeah. É, eu eu só tava pensando que o custo de implantação seria baixo, mas mas justo.

  
  

### **00:57:04**

  

Então é é que assim, o enforcement hoje teria que ser declarativo no no nível do cong pegate, né? É, é, não estaria já, já ajudaria a reduzir. Boa. E aí, eh, volta mais um slide, por favor. Al deve ser grande ali. Desculp. É, exato. Mais um, mais um.

  
  

### **00:57:25**

  

p\*\*\*\*, desculpa. Ah, não, era aí, era aí, era aí. Eh, putz. Essencialmente essa dinâmica de repositório central para catálogo de concessão e permissão me parece um desafio do ponto de vista de developer experience, eh porque é um retrocesso considerável em relação ao que a gente tem de possibilidade hoje de definir no rap da aplicação e a gente não faz.

  
  

### **00:57:50**

  

Eh, e tudo bem, mas acho que o grande ponto é enquanto eu tô desenvolvendo uma nova permissão, tô testando algo em staging, por exemplo, eh, putz, eu preciso fazer merge daquela alteração para que eu consiga testar aqui o instaging e eh eventualmente eu vou aumentar o loop de desenvolvimento tanto no meu rapo quanto num rapo remoto, que não necessariamente eh eu faço parte do Codeers.

  
  

### **00:58:15**

  

e do quanto isso eventualmente não vai acabar acabar impactando nos prazos de entrega. Mas acho que só essa essa preocupação com developer experience é algo que eh cara eventualmente talvez acabe gerando mais fricção eh na adoção do modelo do modelo novo, porque ele me parece complicar mais do que o modelo atual. Eu concordo. Eh, só acho que o meu argumento seria que um novo end point estar construindo, está demandando uma nova permissão não é para ser algo tão comum assim.

  
  

### **00:58:46**

  

Beleza? Eh, e até por conta disso que vem a separação com connections, que é, cara, minha, na verdade, eu tô partindo da premissa que a maior parte das eh das chamadas internas não vão estar eh dependendo de determinada permissão, de uma permissão explícita. Permissão é algo mais alto nível, eh, que eu uso essencialmente quando eu tô pensando em casos de uso que são super relevantes pro usuário final.

  
  

### **00:59:14**

  

eh, e autorização ponta a ponta de aplicações e concos. Então, o us case de estou desenvolvendo um end point novo e ao mesmo tempo uma nova permissão pode acontecer. Concordo com você que a fricção é maior e aí talvez a gente até pense em um developer mode, alguma coisa assim para facilitar o a validação, né? Por exemplo, desenvolvimento local, né?

  
  

### **00:59:38**

  

eu vou ter que ter algum mock server do PDP para conseguir validar minhas permissões. Eh, mas eu acho que isso deve ser relativamente raro. Beleza. Eh, sem opiniões fortes a respeito, mas me surgiu a preocupação, mas não, eu acho que é válida. Acho que é válida. Ô Zenão, eh, bom, eu e Mateus, nesse caso, ah, indo mais pros finalmentes aí, se vocês quiserem depois continuar a discussão e mais técnica, faz bastante sentido, tá?

  
  

### **01:00:11**

  

Hoje o que falta é são pessoas e praço, basicamente para a gente resolver esse esse esse problema. Mas qual é a estrutura ideal aqui que a gente precisaria com as pessoas? Qual a especialidade? Eu acho que a gente precisaria montar um cronograma assim ainda essa semana pra gente abordar esse tema. Inclusive, se a gente deveria colocar isso como um programa apartado e oficial o ano que vem ou montar tipo uma uma factory factory nãois nãois infractor sei lá alguma coisa assim

  
  

### **01:00:50**

  

sabe porque esse tema acho que tá batendo bastante na porta mesmo, né? Eh, é um tema que a gente precisa endereçar com uma certa agilidade e uma boa uma boa solução. No final, acho que é realmente ter pessoas que vão ficar dedicadas pensando em como resolver esse problema um tempo, sabe? E aí eu acho que a gente precisa colocar isso em perspectiva pra gente levar isso pro Masuk e pro Vicar.

  
  

### **01:01:21**

  

Acho até que foi bom ele não ter participado hoje, tá? Uhum. Uh, porque aí deu mais ideia aqui pra gente de como Sim, sim. tocar o o tema. E aí eu pegaria 15 minutinhos com ele para falar ainda para falar ainda numa imporção sobre sobre isso, sabe? Tema complexo, o problema é esse e quantidade de pessoas independente do que a gente tem ou não que a gente precisaria para resolver.

  
  

### **01:01:47**

  

Aí a gente vai começar uma discussão de tip, pô, tem algo que eu poderia despriorizar em FSEC, em Foundation, em outros times para trazer pessoas para alavancar isso? E inclusive, na verdade, deveria ter uma discussão se os perfis que a gente tem são dão conta desse tipo de desafio, se a gente precisa ir para mercado com perfis especializados no no tema ou alguma coisa do tipo, né?

  
  

### **01:02:10**

  

Bem que o Fonseca aqui é o cara. Fonseca é o cara. Eh, qual qual que é a minha leitura que ti? Eu acho que o perfil que a gente precisa que é dev, principalmente, por mais que tenha temas de infraestrutura aqui também. Eh, eu acho que é primariamente deve. Ah, isso eu já tinha falado, verdade.

  
  

### **01:02:29**

  

Eh, que é construção da parada. É um time pequeno, sem pequeno. É, eu acho que é duas pessoas, assim, três no máximo. Mas e o Fonseca? e o Fonseca junto sempre dedicado. Não tem como. Aí vocês já vão contra o princípio. Eh, eu assim, eu não sei como que é a estrutura, mas eu acho que também tem algumas hipóteses que é bem interessante a gente testar antes mesmo de começar a a implementar algumas coisas.

  
  

### **01:03:04**

  

Então, por exemplo, quando eu tava conversando algumas semanas atrás com o Zanon, eh, como que ele já dá essa experiência de um caso específico, atendimento via WhatsApp, como que a gente, foi o ponto que comentou, né? Como é que a gente autentica esse usuário? Então, tenho diversas maneiras de fazer isso. Tipo, eu olhei até pro olhando pro Open Fes, como é que eles fazem esse tipo de coisa?

  
  

### **01:03:28**

  

E aí a questão é, a gente pode ir para uma abordagem um pouco mais de risco, assim, ah, ele vai ter um set de permissões muito pequeno porque a gente não confia nesse cara, ou a gente vai passa por uma uma proposta muito mais rígida, que ele vai que se autenticar no app e depois voltar pro WhatsApp. Só que tem essa quebra de da jornada.

  
  

### **01:03:52**

  

Então, até entender como que o usuário final se comporta quando forne essas opções, sabe? Para pra gente direcionar o nosso desenvolvimento. Tem tem umas decisões de produto, né? Mas é uma dúvida, são duas pessoas. É, a minha mece é uma outra preocupação aqui. Calma aí, deixa eu falar. São duas pessoas para desenvolver a solução.

  
  

### **01:04:15**

  

É minha leitura. Sim. para botar mão pode 100% desenvolvido e aí sei lá 50% do faker direcionando o que precisa ser feito algo essa mão. Beleza? Só que aí tem todo o pós que é a adoção dessa solução. Isso não tá sendo considerado nessas duas pessoas. A do cara, eu acho assim, adoção é algo que tem que ser mais distribuído, porque tem não tem uma parte de update de código das aplicações, que é algo mais mecânico e que dá para centralizar, né, Claudinho deita e rola.

  
  

### **01:04:52**

  

Eh, mas tem uma parte mais semântica de cada caso, né, que quer declarar cada permissão que faz sentido em cada contexto. Isso não dá para imaginar de forma centralizada. Isso aí é mais nível de produto para conseguir definir essas coisas muito bem. É que não não tem nunca sou de produto para isso. Minha dúvida é quem quem vai definir isso de pra galera conseguir trabalhar.

  
  

### **01:05:22**

  

Certo? Cara, eu eu acho assim, a gente e é uma dor que a gente já teve em outros temas relacionados à segurança, eh seria muito bom ter uma pessoa de produto que seja um ponto focal para esse tipo de decisão, né? Por exemplo, hoje sem Fossec resolve que a complexidade de senha mínima é 15 caracteres com três símbolos diferentes.

  
  

### **01:05:44**

  

Qual que é a pessoa de produto que vai fazer contraponto a isso e falar que isso é um problema pro usuário? Hoje não tem essa pessoa definida. Então eu acho que é o mesmo o mesmo perfil, tá legal? e tras pessoas. produto e essas duas pessoas, quanto tempo vocês imaginam? três. Vamos pôr aqui uma pessoa de Não, não, não.

  
  

### **01:06:10**

  

Tomar tem que pegar o espírito. É três meses. Não, eu acho, eu acho que uma V1 é perfeitamente plausível em três meses. É, acho que é isso, entendeu? Um então só para ver. Não, não tem uma continuidade depois. Não é, não é depois de banda, mas é, tipo, quando é o entregável fazer o o do projeto, né?

  
  

### **01:06:40**

  

Quantas pessoas de casas? Uhum. É, eu pensei fim a fim, né? O programa todo. É, eu colocaria em três meses para uma vez ou seis meses para ter uma visão mais estável com os primeiros repositórios para implementar talvez. E aí depois mais continuidade do do projeto, que aí tem que entender se isso seria absorvido por infos.

  
  

### **01:07:03**

  

Sim, sim, sim. Tem tem outros temas fora disso que precisam de desenvolvimento relacionado à autenticação exato. É, é imaginar porque a gente tem ali hoje o Ari, né, Aristof, inclusive tá saindo de paternidade e mais velhas 60 dias. A também para quem quiser dar parabéns, ela tá adotando três cantos que tá saindo essa semana. Sério?

  
  

### **01:07:33**

  

Sério? adotamos três são irmãos, são irmãos. Essa aí essa semana tr gênos sei o que vocês estão se passar. Eh, mas assim, eu só para talvez complementar o raciocínio do Mateus, para mim isso é essencialmente o o escopo de platform security, só que o platform security hoje não tem step. Ah, então isso é um ponto bom.

  
  

### **01:08:01**

  

Não, usei a palavra errada. Quis dizer não tem gente. É isso, isso é que eu isso isso é uma pessoa. Eu e o Ari e o apoio dos. Só que o Ari não vai poder estar dedicado a sua frente porque ele tem outras coisas para fazer. Aí seriam duas pessoas exas pro time.

  
  

### **01:08:20**

  

E ele só volta em fevereiro. Ele vai voltar, vai encontrar algo realmente novo rodando. Ah, tá. Tá beleza. Tá. E só mais uma, uma pergunta. Se vocês pudessem escolher qualquer pessoa da Creditas hoje para trazer para essa frente, quais serão os nomes? Moreira e Ridik, c\*\*\*\*\*\*. Ele falou qualquer pessoa.

  
  

### **01:08:44**

  

Qualquer pessoa. Quem que é o Moreira? Moreira é de Moreira. Guilherme Moreira tá em Finops. Guilherme Moreira e o Ridec. Que é o Ridec para? Isso é um bom sinal. Eu não conheço. Sim. Tá. E o segundo escalão? p\*\*\*, não, não, não pensei nesse, nessa pode entrar, tá?

  
  

### **01:09:06**

  

Oc que eu acho um pouco mais difícil porque a gente vai blendar um pouco ainda no próximo ano. Uhum. Moreira, eu acho bem. Ambos dev. Ambos dev, sim. Amboss, né? Está pra parte de foundation al consegue acomodar desafio de smash ou algo equivalente. É, mas eu acho que a forma eu acho que a gente tá pensando errado.

  
  

### **01:09:39**

  

A gente tá pensando em duas pessoas aqui. Desculpa, perdão. Eu acho que o que a gente precisa pensar para esse programa é quais são as perfis que eu preciso para resolver ponto a ponta. É igual e a Fact preciso de alguém de MLE, preciso de alguém de home equity, preciso de alguém de infraestrutura que foi o Joseph entum.

  
  

### **01:10:00**

  

Então eu acho que o que a gente precisa sentar aqui é pensar na superfície, porque a gente, você falou agora, pô, dependência lá, será que a gente vai ter em foundation, né? também deveria ter esse tipo de para trabalhar junto no projeto. É, mas aí eu acho que a gente acomoda. A minha preocupação é esse perfil de authentication que difícil, né?

  
  

### **01:10:22**

  

Sim. É, é assim, eu acho que o modelo da factory não se aplica tão bem aqui porque não é um trabalho que dá para fazer de forma isolada. É, até depois a gente vai precisar eh não de forma isolada eu falo talvez aqui nessa estrutura que eu falo esse conhecimento que vai ser as frentes de infraestrutura que tá um pouco mais próxima, talvez dê para fazer um bolado um pouco melhor.

  
  

### **01:10:48**

  

para fora. Eu entendo que sim, tem bastante coisa que vai ser dependência com engenharia e tal, mais na uso mesmo da ferramenta, mas se dentro da das nossas estruturas aqui que são um pouco mais próximas nesse sentido, infra segurança e afim, ele é um projeto bem cross e é um conhecimento que vai ser gerado e precisa ser internalizado de volta em Foundation POSEC, por exemplo.

  
  

### **01:11:12**

  

Certo. Ou Se com quem que ser. Uhum. Perdão, o Rafa tá com um braço doendo. Já é, já até desistir. Eh, pô, eu ia comentar que o desafio me lembra muito mais o modelo de trabalho de observability do que o das factories, inclusive. Eh, porque assim, essencialmente a gente vai esbarrar em adesão eh logo depois que a gente tiver uma ver um concluído.

  
  

### **01:11:40**

  

Eh, e aí nesse contexto, putz, o engajamento pontual com um time que vai servir de showcase aí dinâmicas como como a guilda, pessoas sendo escolhidas como champion do tema dentro das dentro das squads. E aí, ajudando a alavancar esse esse tema, talvez faça até mais sentido. do ponto de vista de de impacto, times alcançados e mudança de cultura, de autorização e autenticação do que o formato dos talvez então mais parecido com o formato do time de software develop mais associado que é

  
  

### **01:12:16**

  

tipo de observabilidade para seradorador. É, o que eu acho é que é um é uma frente que tem mais dependência com o resto de foundation, principalmente Infoset, do que as factories tem. Então é é um time que tem vai ter mais dificuldade de andar de forma com com as próprias pernas assim, mas até pegando esse gancho assim de essa parte mais eh de enablement de de de colar junto e tal.

  
  

### **01:12:44**

  

Cara, isso é algo que eu enxergo a gente conseguindo fazer com a Ident Security. assumindo isso aqui pronto ou usável, eh, a gente fala: "Olha, gente, as permissões se declaram assim, essas são as vozes práticas, a gente tem que pensar nisso, nisso, naquilo, pensar em matriz SD, pensar nesse design." Cara, eu acho que é algo que a gente consegue absorver dentro de Infossec.

  
  

### **01:13:06**

  

E eu ia comentar, tem toda uma análise que a gente precisa fazer no nos RBS que a gente vai entregar. Exato. É para perpetuidade disso. Exato. Então não é algo nem é algo tão engenharia, né? Isso é assim, óbvio, envolve engenharia para implementação, mas é um design de segurança que eu acho que daria para absorver dentro de Identity.

  
  

### **01:13:30**

  

Eh, lógico, a implementação não, mas o design do permissionamento. Sim. Eh, rapidão, só para pra gente organizar. Gostei bastante da provocação do Rafa aqui, sempre muito boa. Eh, a gente tem alguns marcos que vão ser importantes do programa. Aquilo que a gente conversou, de modo geral, eu tô pensando mais na visão do que a gente quer atingir como negócio, tá bom?

  
  

### **01:13:54**

  

Menos do que é técnico e assim. Uhum. Uma conversa densa e eu preciso estudar mais, bem transparente. Eh, tem um marco que vai ser relevante que é a questão do do Uau\! Gente, e deu branco como que eu escrevo alto aqui. A U A U. Boa. Falta um A, mas não tem.

  
  

### **01:14:19**

  

Tá certo, tá certo, tá bom, tá bomente. Bom, bom, a gente entende. Aí, c\*\*\*\*\*\*. Aqui tem o Alf que é pro Vamos lá no P. Oi, tudo bem? Tá bom. Não dá para dar carteirada agora. Agora a carteira ficou pequena. Acabou o limite. Ah, é lá, deixa eu apareço aqui.

  
  

### **01:15:07**

  

A gente vai abrir aqui, ó. A gente vai no tá vazo. Ô louco, a moral desse Thaago, cara. Recusado. Ele fez o qu? Um consignado na até escrever correto agora. Ô, olha só. Tá maluco, hein? Caraca, hein? Semanalfabeto. Então, o Alf aqui olhando para GPT, MILS, o Paila e tudo mais.

  
  

### **01:15:49**

  

Isso daqui é um marco relevante porque é o que habilita muita coisa pra gente com essas parcerias, com essas empresas, tá? Por isso que eu tô colocando como marco relevante, que é a borda do que a gente tem falando. Aí tem o outro lado que é os MCPs, eh, das factories, né? E aí depois tem o o ponto dos MCPs que são de quem a galera lá fica pedindo para automatização e que a gente falou uns tempo atrás da C developers.

  
  

### **01:16:36**

  

É, p\*\*\*, agora você Aí é agora você pegou aqui, vai ser mais difícil de escrever. Eh, e por último tem a estratégia que é de p\*\*\*, não, antes desse aqui tem um que é mais importante. Na prático da factor vai pegar quase todos, mas aqui eu colocaria factor e mais eh não, tudo bem que os casos do GPT e o M vai tá aqui, então vai tá contemplado.

  
  

### **01:17:14**

  

Depois eu vou ter o Ah, antes esse daqui, ó, tem a memória transversal. Memória transversal que pode ou não depender disso daqui, né? Se for usar o agent core, o próprio agent core tem uma noção de permissionamento dele. É, então, eh, se mas a memória transversal não vai ter nenhuma, não. Não tem, né?

  
  

### **01:17:42**

  

A gente quer utilizar o agente. Se não usar, tem dependência. Se usar não tem. É, a gente tá tendendo a utilizar. A gente vai fazer o teste afim, mas pode ser que memória transversal. É o mapa. Aham. Aham. Tô abstrindo. Eh, e aí tem o o MCP do povão.

  
  

### **01:18:11**

  

Aham. E aí, por último, tem as próprias aplicações mesmo que precisam evoluir, né? Sim, sim. É, você tô eu tô pegando do do maior impacto que a gente precisa mais rápido, por que depois é a gente ir consertando a casinho aqui e sim. É, pensando em entregável de negócio. Entregável mais de de negócio, tá?

  
  

### **01:18:37**

  

A gente precisa ter, estamos aqui começo de novembro agora, né? Dezembro a gente forma o time, já tem 100% dessas pessoas dedicadas. Precisa ter uma V0 com um primeiro caso de uso escolhido. Qual que vai ser o primeiro caso de uso pra gente resolver o problema? Sei lá, eh, final de fevereiro, então março, seria uma V z0 de uma primeira onda.

  
  

### **01:19:09**

  

Aí é uma segunda onda, que cada vez mais a gente vai trabalhar por trimestres dentro da acreditos, inclusive com distribuição de de capacites, né? uma V1 com uma segunda onda, talvez para pegar os MCPs das Fas, que aí já é mais aplicação, mas eu acho que a gente tinha que ter um primeiro case em três meses mais do produto implementado com o primeiro caso de uso associado à aquele produto que aí para mim seria, eu não sei se o Out entra como talvez um primeiro caso de uso, talvez os MCPs aqui a parte da da parte dos MCPS é mais difícil.

  
  

### **01:19:47**

  

Na verdade, o o do público não vejo tantas dependências assim. Você acha que o Alf daria para ser menos de três meses, então? Acho. Tá legal. Realmente a gente teria que pararizar isso, não sequenciando, senão o último, tá? Eu eu acho assimada aqui, né? Eu não eu não vejo essa frente atacando esses problemas diretos, sabe?

  
  

### **01:20:13**

  

Do tipo isso aqui serem itens do board. Eh, são diferentes peças da arquitetura que são sequenciadas para habilitar essas coisas, mas eu não colocaria como entregável, sabe, nisso, porque acho que isso aqui são feitos de negócio. É, mas eu acho que tem um eu acho que a gente tem que ter pelo menos um caso de uso que a gente coloca como entregável do projeto, que não necessariamente vai est associado com com vocês ali, mas tipo um primeiro a gente precisa tá,

  
  

### **01:20:42**

  

porque aí a gente tem que decidir qual que a gente vai habilitar. E depois é um world map de rollout. Eu acho que é igual o Rafa falou, p\*\*\*, é o o programa de observabilidade, por exemplo, sabe? Que a gente vai criar dependência para as áreas. Só que a gente deveria ser muito mais intencional nesse programa.

  
  

### **01:21:01**

  

A gente deveria falar: "p\*\*\*, as áreas hoje quais são as principais aplicações que a gente precisa olhando pro universo da gente?" Aí a gente vai ter, sei lá, talvez 30, 40, 50 aplicações que vão estar eh ou domínios que vão est acho que mais aplicações vão estar mais associados. Eu acho que essas a gente deveria colocar dentro do programa, não necessariamente com esse time implementando, mas a gente garante capacite dos times que são responsáveis por essas aplicações para eles eh colocar e depois ter um mapeamento por tier,

  
  

### **01:21:33**

  

sabe? Tipo, cara, a gente aí a gente coloca um objetivo que vai ser um objetivo compartilhado com acredit, mas Renato, concordo que em final de 27 100% das aplicações como objetivo aderindo a ao modelo. Uhum. ou pelo menos 100% dos MCPs que a gente a gente tinha falado aquela estratégia, né, de vez esquecer um pouco, principalmente pra parte de agente, esquecer a aplicação e partir da criação do MCP e implementa isso primeiro no

  
  

### **01:22:04**

  

MCP. Sim, sim. É aquele aquilo que eu comentei no final, a gente começa pela borda dos agentes, mas para para completar tem que falar de tudo. É, mas eu acho que a gente precisaria criar esse esse World Mac assim, mas para mim, sei lá, três meses com no meio ALF e em março o primeiro user case aqui funcional seria bom e depois pelo menos 3s meses de amadurecimento do programa, pegando aí mais um, dois, três de uso, principais aplicações, alguma coisa assim, e depois um roadmap mais alongado, talvez, mas acho que a gente precisa precisaria definirse bem assim essas uma dúvida, por exemplo, ah,

  
  

### **01:22:48**

  

pensando no em algum case que a gente precise lidar com person e que ele é utilizado por várias outras aplicações, a gente teria o apoio do time que mantémos ou a gente teria que mexer também em ps? Eu acho que também depende da estratégia que a gente quer abordar. Eu eu acho que os dois no sentido assim de que eu não colocaria eh do tipo um requisito do tipo tem que esperar o backlog do time de core components pra gente entregar isso, então puxaria junto, puxaria para para dentro,

  
  

### **01:23:23**

  

ainda mais no caso como personal, mas eh não faria ao largo do que do outro time. puxaria junto para discutir a solução e tal e e estarem por dentro, mas eu puxaria a implementação. Sim, pelo menos nesse caso, não das 400 aplicações, porque senão, tipo, se a gente implementar no como tá hoje, a gente pode quebrar toda ter um versionamento.

  
  

### **01:23:46**

  

Então, tipo, o versionamento de ter que puxar e pedir a revisão deles, no caso. Sim. um versionamento ou então que seja um acompanhamento dos outros do dos clients existentes e mapeamento do tipo, tem que ter uma estratégia cuidadosa para não cair num cenário que nem a gente fez no passado, que é fiz um modelo novo, optim, gente, é só migrar, chega 2045, ninguém migrou.

  
  

### **01:24:11**

  

Isso. Eh, então tem que ter um negócio bem cuidadoso, mas assim, acho que é é vai ter que criar camadas de reforço na infraestrutura para forçar o cara a migrado. Talvez pensar, ele tá muito em cima de quais são as todas as aplicações são os domínios e afar de map, mas assim, pensando em marco, seria tipo na metade aqui dos três primeiros meses, a gente teria o ALF liberado.

  
  

### **01:24:37**

  

No primeiro, no final dos três meses, a gente teria um o novo modelo, colocar como um primeiro caso de uso. Sim, né? Dá. Sim. Alguns dos agentes de Efector, por exemplo. Pode ser, pode ser. primeiro agente aí, eh, no final aqui que daria os seis meses, o amadurecimento. Aí eu não sei o que que ah, a parte da solução, né?

  
  

### **01:25:16**

  

Aí a gente começa a falar de adoção, mas de adoção, né? Eh, mais modelo com modelo de adoção, mas também já com mais casos implementados, talvez aí 10, alguma coisa assim. Aí depois eu precisar detalhar esse Sim. Quais são os esse backlog e afins, né? Mas só tô pensando em Marcos aqui. Aí seria o modelo de adoção.

  
  

### **01:26:01**

  

E e Marcos, eu não sei, não é o Marcos Mar novos Marcos. Bora. Beleza. E aí depois disso entra dentro do KLO e o desenvolvimento do time de Platsec. Segundo, um time de Platsex sai de um. A ideia seria então o time do Platsex sair de um hoje, zero até daqui 75 dias.

  
  

### **01:26:38**

  

E aí ficaria uma estrutura com três pessoas. Aí tem que ver depois vocês acho que vão ser três que um Uhum. para manter, né? Depois de sei a princípio seria isso. Uhum. Beleza. internasiva terci é a gente tinha pensado terceirização. Eu é eu acho difícil terceirizar esse tipo de trabalho.

  
  

### **01:27:09**

  

seria o melhor, não? Acho que pensando em cara timeline temporária principalmente que a gente tem um trampo grande de bootrirape, mas depois eh trampo não tão grande assim de evolução e manutenção. A a estratégia de usar o modelo da F para puxar a gente de outras squads e rampar e aí depois entender o que funciona a no longo prazo.

  
  

### **01:27:32**

  

É, provavelmente seria isso, tipo assim, três pessoas no projeto e aí depois vão ficar duas pessoas para sustentar tudo isso aí. Aí, Mateus, vai ser você entendeu junto com com o que que o que que de fato precisa ou não ali. Se eles conseguem otimizar isso com já vemos que vai ser difícil segurar o VIDEC depois se ele vier inclusive que vem tá garant a carteira dele de novidade depois para continuar, né?

  
  

### **01:28:08**

  

O Gari volta lá em fevereiro, senão já vai ter andado, mas a gente nunca conseguiu botar um para por Guari, né? Exato. Exato. É, não, isso aqui com certeza vai virar um time de pessoas, pelo menos. É que aí você vai ter que ver se é um perfil que a gente vai trazer para trabalhar aqui ou se vai ser um perfil de alguém que vai ou ir para mercado ou se é o perfil de alguém que o Jeff que vai doar para você.

  
  

### **01:28:33**

  

Já doei o Ari. eh, se é alguém de Inosc mesmo aí, aí é uma vocês vão precisar avaliar, mas eu tô entendendo também que a gente precisa aqui dessas aqui três pessoas não estamos considerando ali, correto aqui desenvolvimento. Então a gente precisa ir atrás de três pessoas dentro do acredit mesmo. Então é que aí a gente estaria falando temporariamente de chegar a quatro.

  
  

### **01:29:03**

  

Então chegar a quatro no pico por causa do Arissa. É sim. Mas é mas é isso que precisa ou você acha que é três com um Ari? Para para ser honesto, eu pensava em três com ai. Três com a É porque assim, eu não acho que esse trabalho é tão paralelizável, tá? E vai ter Zanvelmente envolvidos.

  
  

### **01:29:28**

  

Tá, então tá bom. Melhor ainda. Três com Ari. Talvez aqui a gente possa pedir um apoio de algum de produto. Uhum. Olhando para cá para ajudar. É, e eu acho que é pontual. Eu acho que assim, não é nem tanto de uma necessidade do dia a dia do time.

  
  

### **01:29:42**

  

Eh, a gente precisa localizar em produto quem que tem um ownership da parte de autenticação do cliente. Exato. Esse é o problema. É o que eu te falei hoje. Mas assim, mas a Carol é a pessoa que tá um pouco mais perto da parte do ponto de vista de experiência. Sim. Eu acho que o produto, isso daria pra gente falar com o designer, por exemplo, para pensar na ex em cima de autenticação e coisas do tipo.

  
  

### **01:30:07**

  

Não, tudo bem, mas eu eu não acho que é esse o problema. Eu eu acho que é quem toma decisão sobre stre autenticação. Deveria ser design, deveria ser o time tamanho do convibilizão. Mas o meu ponto é, eu acho que isso é mais fácil da gente resolver do que o ponto de o ponto de, tipo assim, o que eu falo é, pô, precisando de alguém para ajudar a pensar em todo esse backlogs.

  
  

### **01:30:37**

  

É aqui eu não falo só o backlog que vai ser o backlog de desenvolvimento de vocês, mas o backlog de pensar quais vão ser as próximas aplicações. Primeiro, roadmap completo do programa. Precisa de alguém que ajude nisso ou vocês conseguirão tocar isso para outro? Cara, eu não vejo alguém de produto que conseguiria ajudar nisso. É mais um backlog da engenharia mesmo.

  
  

### **01:31:01**

  

Eu acho que só se tivesse um perfil tipo Dani. É, é, eu tinha pensado na Dan, mas não teremos Dan por se meses. É, eu falei o Dani, na verdade, mas Ah, o Dani, Dani. Ele entendeu, ele só falou: "Não, já vou dar carteirada do Ridec." É, é Dan Gonçalves. O Dan Gonçalves.

  
  

### **01:31:22**

  

É, ele conseguiria apoiar um pouco para subir nesse sentido, mas provavelmente vai ter que nascer aqui nessas cabeças. É, mas é assim, é um backlog muito engenharia isso aqui. É, é, talvez eu possa pedir pro Dani ajudar a pensar no que seria fundamental para Ictory como um todo para todos os projetos que a gente fala com IA e ali com o Felip memória transversal e afin usar essa estrutura de IA e IML para criar esse backblog nesse sentido, seria mais essencial no começo.

  
  

### **01:32:00**

  

E aí? E aí depois é um backlog da talvez mais junto com Aurélio na lua e maçã. Uhum. Pensar. Beleza. Parece que a gente tem um plano. Agora a única coisa, Mateus, consegue colocar isso numa timeline assim e já uma fotinha aqui. p\*\*\*\*, essa daí acho que nem o Claudinho vai entender, hein?

  
  

### **01:32:26**

  

Faz tempo que eu não vi uma técnica tão cansada de criptografia, cara. Isso aqui eu tô competindo comuk. Ah, p\*\*\*, daqui pouco a pessoa vai entender, né? A piada. Mas a gente no offsite tem umas horas que a gente é igual as astecas e escreve a e eu acho que era impossível a galera Ele tava desistindo.

  
  

### **01:32:59**

  

Vocação pra medicina. Vocação pra medicina. E aí eu tô competindo com ele comigo. Mas muito bom. Acho que a gente tem um caminho agora aí, Mateus, aí a gente atrás do recurso. Eu te apoio a pensar nisso, mas vamos tentar ter um essa esse desenho meio que do cronograma com os marstones e talvez uma versão só mais simplificada pra gente passar em 15 minutos, por exemplo, do que a gente precisa fazer com o Ricardo para depois a gente discutir estrutura.

  
  

### **01:33:36**

  

É, eu tentei simplificar o tema, acabou saindo mais complexo ainda. Não é que é difícil, é um tema complexo mesmo, mas era mais, talvez mais focado um pouco nos números do que a gente tem, do que a gente não tem e assim para pra gente realizar. Mas o bom que o tema tá quente, então eu acho que a gente não vai ter muito problema de priorizar.

  
  

### **01:33:59**

  

Uhum. É, e a gente não tá pedindo três times com três pessoas, né? Exatamente. É uma estrutura pequena. Uma estrutura pequena. Acho que o problema tá em quem seria ideal. Não, acho que tem que pensar um pouco melhor. Eu pensei no Moreira primeiro porque ele tem bastante tempo de casa, segundo ele deve roubista.

  
  

### **01:34:16**

  

Terceiro, o cara tá sempre com tá sempre tocando em tema de autenticação também. E pring é um dos contextos que tá mais avançado nesse sentido, né? Foi um dos que fez obtindo no interessante. Pringe passou pelo passou, passou. Pode crer, pode crer. É que agora ele tá em Finop. Exatamente.

  
  

### **01:34:33**

  

Pode crer. Pode crer. E a gente vai seguindo cara, eu não colocaria uma conversão do authentication no meio desses pontos autentication. Pô, você jogou aquela não quer aproveitar já e moldar. Beleza, mas a gente vai construir novas coisas. Não, não, não, não, não, não. Isso não. Nem o cara do rub mais em rubo mais.

  
  

### **01:35:02**

  

Você acha que pode alguma coisa? Olha só, o cara que construiu a linguagem, né? O o rap contra archiv não. Beleza. Temos temos um bom um bom plano aqui, tá? A de pessoas, o Jeff ali tiveram bastante dificuldade alguém como segundo do Pardo ali naquela época e a gente sabe que enquanto pessoas talvez seja um desafio, né?

  
  

### **01:35:34**

  

É o que o foi contratar pro mercado, né? Cara, eu acho que as construintes eram diferentes essencialmente. Eh, primeiro porque teve lance de foco em outros processivos e por isso de que não avançou. Segundo porque era uma construente que precisava ser uma vaga via consultoria. Então a gente acabava ficando preso nos perfis que a consultoria trazia.

  
  

### **01:35:58**

  

E a gente acabou de fato tinha outras vagas de fundate momento e só chegou o candidato de uma única consultoria. A gente acabou não conseguindo abranger outras consultorias e o perfil Rubentication foi bem difí, mas eu não descartaria do mercado, tá? Tipo assim, se vocês acharem que tem que a gente pode tentar trazer uma pessoa interna contexto e uma pessoa que tenha um conhecimento de mercado para complementar o conceo, por exemplo, se vocês acharem que faz sentido, mas era lá do É,

  
  

### **01:36:28**

  

então principalmente se tiver um cara bom assim, já vai atual os car salário do Ricardo você tem grana agora. Bom, mas foi bom o papo você, principalmente que a gente vai est resolvido tudo em três é isso. Ah, gravado. Isso, isso tá falado. Quem falou não, não vai pegar porque não vai, não vai. Ele não faz. Exatamente.

  
  

### **A transcrição foi encerrada após 01:37:07**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
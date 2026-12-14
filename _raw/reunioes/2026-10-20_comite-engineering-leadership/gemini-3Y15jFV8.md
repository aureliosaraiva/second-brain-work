# **ð Observações**  

 out. 20, 2026

## **Comitê Engineering Leadership**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjEwMjBUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?usp=drive_web&tab=t.wfigjgpzrfj6) 

  
  

### **Resumo**

Reorganização estrutural da engenharia e otimização do consignado e alinhamento regulatório da SCD  
  
**Reorganização da Engenharia**  
Anúncio de mudanças estruturais dividindo a engenharia em Infosec e na fusão de Foundation com IT Ops. Redistribuição de escopo para os principais desenvolvedores com foco em eficiência.  
  
**Otimização do Consignado**  
Aplicação de melhorias na plataforma de decisão reduziu a latência das propostas de consignado. Equipe definiu busca de benchmarks de mercado para alinhar arquitetura.  
  
**Definições Arquiteturais e SCD**  
Apresentação de proposta de arquitetura para agentes de inteligência artificial. Restrição do escopo do ambiente da SCD estritamente aos requisitos regulatórios do Banco Central.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Análise de mercado prévia para reestruturação arquitetural** Definiu-se que a realização de uma análise de mercado comparativa e de definição de objetivos é pré-requisito obrigatório antes de deliberar sobre eventual reformulação arquitetural do tempo de resposta de propostas.

  

## **Alinhada**

  - **Segregação de infraestrutura entre SCD e Fintec** Alinhou-se manter na SCD estritamente o essencial do ponto de vista regulatório em um ambiente isolado com infraestrutura própria, transferindo o restante do fluxo de dados e operações para a Fintec.

  
  

### **Próximas etapas**

  - \[Ricardo Forcano Garcia\] Comunicar nomeações: Informar Rafao sobre as novas nomeações e reestruturação das áreas de Infosec e Foundation ITOs.
  - \[Ana Lucia\] Analisar concorrência: Levantar dados de mercado e realizar comparativos para definir o objetivo de redução no tempo de resposta das propostas de consignado.
  - \[Ana Lucia\] Compartilhar resultados: Publicar o comparativo de mercado obtido no canal de comunicação da equipe.
  - \[O grupo\] Definir estrutura: Elaborar uma proposta estruturada sobre o modelo organizacional do próximo ano para ser discutida em uma reunião presencial.
  - \[Thiago Goncalves\] Alinhar respostas: Garantir o alinhamento com Ricardo sobre as respostas demandadas na reunião mensal da Business Intelligence Unit e comunicar prazos de análise.
  - \[Analu, Gabi\] Analisar Fluxos de Dados: Avaliar quais informações devem ser mantidas na SCD e quais podem ser compartilhadas com a Fintech. Identificar restrições regulatórias e de negócio para definir o compartilhamento de dados anonimizados.
  - \[O grupo\] Enviar Resumo Infraestrutura: Compartilhar no canal de comunicação o resumo da reunião sobre a nova definição de infraestrutura de dados.

  
  

### **Detalhes**

**Reorganização Estrutural do Time de Engenharia**: Ricardo Forcano Garcia anunciou as mudanças organizacionais resultantes da saída de FA, dividindo a estrutura em duas áreas principais: Infosec, liderada por Mateus Alvarelo (Head of Infosec), com apoio de Renato Zannon; e a fusão de Foundation e IT Ops, liderada por Jefferson. Jefferson assumirá uma responsabilidade ampliada com maior autonomia e, juntamente com Mateus Alvarelo, passará a se reportar diretamente a Ricardo Forcano Garcia e a integrar o comitê de liderança de engenharia. Dentro do time de Jefferson, Leandro Raia foi promovido a gerente, liderando a área de IT Services (ITS), enquanto Rafael Leonar continuará integrando a equipe ([00:01:02](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.hfantyniwuoj)). A comunicação formal desses nomeamentos será realizada publicamente em poucas horas por Ricardo Forcano Garcia, após a conclusão das conversas individuais pendentes, incluindo uma com Rafael Leonar ([00:02:30](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.fnci41wgyx2n)).

-----

**Alinhamento do Time de Ops**: Thiago Goncalves informou que alinhou com Jefferson uma nova estrutura para a frente de Ops, aproximando-a das equipes de Machine Learning Engineering (MLE) e Foundation devido à sinergia de tópicos ([00:18:28](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.tat16rqf6evr)). A equipe de Infosec apoiará no primeiro caso de uso focado em Sales, identificado como o cenário mais complexo pelo alto volume de interações. Adicionalmente, Thiago Goncalves destacou a superação das dificuldades na alocação de pessoas internas da Creditas para compor a equipe ([00:19:45](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.94gabmri0rhq)).

-----

**Atribuições dos Principals e Transição de Liderança**: Ana Lucia, Aurelio Saraiva e Eduardo Maçan acordaram uma redistribuição de escopo para os Principals com o objetivo de impulsionar seus desenvolvimentos e cobrir lacunas operacionais. Edu assumirá a frente de modernização de Home Equity em parceria com Eduardo Maçan, recebendo apoio de Aurelio Saraiva durante a transição ao longo do quarto trimestre, com a meta de estar 100% focado em componentes core e em todas as BUs (incluindo Insurance) no primeiro trimestre do ano seguinte ([00:29:06](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.grunmey6copc)). Consequentemente, Jonatas deixará a área de Insurance no início do próximo ano para liderar, ao lado de Ana Lucia, as frentes de Banking e pós-originação, aproveitando sua experiência prévia em Banking. Ricardo Forcano Garcia aprovou os rearranjos antes de se ausentar da reunião ([00:30:09](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.l2sm7j6s7xcy)).

-----

**Equilíbrio entre Planejamento e Inovação**: Aurelio Saraiva refletiu sobre a necessidade de manter o planejamento estratégico nas iniciativas, argumentando que a busca por inovação não deve servir de justificativa para a desorganização ou para a ausência de processos estruturados. Ricardo Forcano Garcia concordou com a premissa, mas ressaltou a importância de preservar a capacidade de testar, aprender e iterar com agilidade no ecossistema, recomendando cautela para não sufocar ciclos rápidos de aprendizado com burocracia excessiva ([00:05:16](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.kpgf6sk9is79)).

-----

**Otimização do Tempo de Envio de Propostas de Consignado**: Ana Lucia relatou uma degradação severa do tempo de resposta na proposta de consignado enviada à Dataprev, fator crítico de competitividade no leilão da carteira de trabalho, onde a ordenação de exibição considera a menor taxa e o menor tempo ([00:06:50](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.70uabwf8z998)). Como os gargalos derivavam da política de crédito e da migração da plataforma interna da solução de \*decisioning\*, a equipe aplicou otimizações na última semana que permitiram atingir um patamar inédito no produto, registrando mais de 70% das requisições respondidas em até 5 segundos ([00:07:58](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.np0mr9xc8up9)).

-----

**Análise de Competitividade de Mercado para Consignado**: Em resposta às melhorias operacionais, Ricardo Forcano Garcia solicitou uma comparação direta entre os tempos de resposta da Creditas e os dos principais concorrentes de mercado . Ricardo Forcano Garcia destacou que o objetivo não deve ser a busca abstrata por milissegundos, mas sim o estabelecimento de uma meta fundamentada no mercado (como responder a 70% em 3 segundos ou 80% em 5 segundos), a qual definirá a urgência e a necessidade real de reestruturar a arquitetura legada ([00:10:30](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.c0ogv74dd9gv)). Ana Lucia comprometeu-se a levantar esses dados com o time de negócios por meio de iniciativas como cliente oculto ([00:11:36](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.rpop7thhftnq)) ([00:14:07](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.qawg7ns3nbkm)).

-----

**Discussão Arquitetural do Módulo de Filtro e Crível**: Thiago Goncalves e Renato Zannon ponderaram que a solução atual de pré-filtro utiliza modelos complexos de \*machine learning\* projetados para maior latência em uma tarefa simples de filtragem ([00:11:36](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.rpop7thhftnq)). Ana Lucia esclareceu que o filtro foi construído em caráter emergencial próximo ao lançamento para evitar que todas as requisições consultassem o motor do Crível — o que inviabilizaria o negócio financeiramente —, resultando em papéis mal definidos ([00:16:18](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.nuysm973kxea)). Aurelio Saraiva destacou que o principal gargalo atual reside na análise da política dentro do Crível, que consome cerca de 3 segundos isoladamente ([00:15:08](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.ygs9orr2av6w)).

-----

**Estratégia de Resolução para a Latência do Consignado**: A equipe concordou em dividir a atuação em duas frentes complementares: o alinhamento de governança e calibração do filtro para diminuir o volume enviado ao Crível e a otimização direta da política e das conexões com a plataforma de \*decisioning\* no Crível para reduzir a latência de 3 segundos ([00:16:18](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.nuysm973kxea)). Ricardo Forcano Garcia concluiu o tópico orientando que o time primeiro valide os \*benchmarks\* de mercado com a área de negócios para então determinar se ajustes pontuais bastam ou se haverá necessidade de desenhar uma nova arquitetura completa ([00:18:28](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.tat16rqf6evr)).

-----

**Arquitetura de Contexto e Memória para Agentes de Inteligência Artificial**: Thiago Goncalves e Ana Lucia apresentaram uma proposta de arquitetura de dados visando centralizar a visão do cliente por meio da padronização de eventos no Kafka a partir dos domínios transacionais, Twilio e canais de conversa ([00:20:59](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.e7wc8ilhr0df)) ([00:27:40](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.s7utggs6ymef)). A estrutura se divide em duas partes: a geração de um \*snapshot\* enxuto de baixa latência para acesso rápido via AWS Agent Core Memory (com suporte de banco DynamoDB por trás) e o registro histórico completo de interações . Ricardo Forcano Garcia ressaltou que a criação de um \*timeline\* estrito é opcional, desde que o histórico contenha o contexto temporal das interações ([00:26:14](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.5frkio6eu4dx)).

-----

**Planejamento da Estrutura Organizacional para o Próximo Ano**: Eduardo Maçan expressou preocupação com o prazo reduzido para definir a estrutura de engenharia do ano seguinte e com a dependência de entradas das áreas de produto e negócios sobre os projetos futuros ([00:32:14](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.bwtp062dxmso)) ([00:34:56](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.6vkqpabym0lv)). Ana Lucia e Thiago Goncalves propuseram um modelo onde aproximadamente 30% da equipe permaneça fixa em sustentação e evolução contínua das aplicações (\*Catálogo/BU\*), enquanto 70% seja alocado dinamicamente em projetos prioritários definidos a cada trimestre, como iniciativas no formato Tenex .

-----

**\*\*Propriedade e Sustentação de Aplicações (\*Ownership\*)\*\***: Aurelio Saraiva e Eduardo Maçan alertaram para o risco de manter um número reduzido de engenheiros no time fixo de Catálogo, o que geraria sobrecarga na gestão e monitoramento de centenas de aplicações ([00:38:01](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.yxnupgt8nk64)). Aurelio Saraiva enfatizou que ter cinco pessoas responsáveis por quinhentas aplicações inviabiliza a governança adequada ([00:39:17](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.laiger12pevi)). Os participantes concordaram em elaborar uma proposta de estrutura internamente para ser apresentada a Ricardo Forcano Garcia e Maçuk em uma sessão presencial dedicada (\*impersonal\*) ([00:33:15](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.1lgyz6dxm4mx)) ([00:40:18](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.b8t4qjdmsr6s)).

-----

**Definições Tecnológicas e Regulatórias entre SCD e Fintech**: Thiago Goncalves detalhou o alinhamento realizado com Camila do time jurídico/regulatório para restringir o escopo do ambiente da SCD estritamente ao exigido pelo Banco Central (Bacen), migrando os demais componentes tecnológicos para a Fintech via contratos de prestação de serviços ([00:41:21](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.tkrd0ca7rrg2)). Ficou definido que a infraestrutura de dados terá um ambiente reduzido e isolado para a SCD (com \*mini lake\* e DataBricks dedicados) para manter a segregação física, enquanto 99% dos fluxos residirão no núcleo da Fintech ([00:43:16](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.a3uz3rwhxawy)). Regras de anonimização e mecanismos de compartilhamento seguro de dados serão implementados com o suporte das equipes de produto (Ana Lucia e Gabi) para cobrir eventuais restrições ([00:44:33](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.976dg4sdhlzd)).

-----

**Mapeamento de Dependências e Consolidação de Infraestrutura**: Aurelio Saraiva informou que levantou as aplicações ativas na SCD e identificou preliminarmente cerca de dez sistemas passíveis de migração direta para a Fintech ([00:47:58](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.qwcf6axgr8m)). A redução adicional encontra barreiras em acoplamentos regulatórios e operacionais complexos, como integrações com a rede RTM, BTG e partes do ERP ([00:48:51](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.ev7jv0ondnta)). Adicionalmente, Aurelio Saraiva e Eduardo Maçan comentaram sobre discussões para avaliar o eventual desligamento da SCD no futuro, utilizando o Andbank como alternativa para centralizar os processos bancários ([00:46:52](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.k9bhl7ahezph)).

-----

**Descontinuação da Ferramenta Minuto BI**: Eduardo Maçan e Thiago Goncalves abordaram o encerramento iminente do Minuto BI, ressaltando que alinharam previamente com Ricardo Forcano Garcia o gerenciamento de expectativas sobre eventuais prazos maiores na elaboração de análises solicitadas por Sérgio ([00:31:10](https://docs.google.com/document/d/1dWSwLHr8PWsG14rho7wi11Z56zaPKLnTOfG3Y15jFV8/edit?ouid=108913238464406425154#heading=h.3kqextc5gals)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=bLRtGGky9q1J298aMfxCDxITOBEQAjIGCIoCIAAYBQg&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 20, 2026

## **Comitê Engineering Leadership - Transcrição**

### **00:00:00**

  

**Eduardo Maçan:** chamou ela lá e começou a conversa por lá. Eh,

**Thiago Goncalves:** Sim,

**Eduardo Maçan:** enfim,

**Thiago Goncalves:** sim.

**Eduardo Maçan:** e aí me pegou de surpresa isso, né? A gente tentando matar ferramentas antigas e e alguém usando uma ferramenta antiga para solucionar um

**Thiago Goncalves:** É,

**Eduardo Maçan:** problema dentro da arquitetura nova me fez subir uma bandeirinha.

**Thiago Goncalves:** mas tem uma meia culpa nossa, tá bom? A gente fez um mapeamento de tudo que precisava ser evoluído do ponto de vista de experiência pro consultor ali e acabou que algumas coisas não foram priorizadas.

**Ricardo Forcano Garcia:** Ok,

**Thiago Goncalves:** Então o pessoal volta às vezes quando não tem alguma featware específica.

**Eduardo Maçan:** Не.

**Ricardo Forcano Garcia:** então vamos lá. Desculpen que eu atrase o comezo da reunión, mas tiña moitas conversas que facer en paralelo e eh de facto eu a ter que deixaros eh 15 minutos antes das 3 de Brasil, mas vamos aproveitar e vocês podem continuar con aenda. Eh eh o parte das conversas ten que ver con o que vou aproveitar para comunicar a vocês agora aínda un pouco confidencial, non?

  
  

### **00:01:02**

  

**Ricardo Forcano Garcia:** que sobre como vai ficar a estrutura do time tras a saída da FA, non? Que eu estive un pouco analisando iso. Então, a decisión foi que vamos a ter eh duas áreas, uma área vai ser Infosc, eh que vai estar liderada pelo Mateus, como como ya está facendo ele, non? como outro apoio de Sanón, como ya era o caso con con promover a a Mateus para Ged como consecuencia de ter de facto ter una maior responsabilidade, non? Porque ele antes tinha fá e apoiando moito ele, agora va estar reportando directamente a poder dedicar tanto tempo como fa porque eu teño un má grande, non? Então en esa parte temos Infosc con la lideran de Mateus Alvarelo como head ofc e que va pasar a formar parte de comité de lideran deería. Ok a ideara área que va a ser a combinação de foundation it que va a estar liderada pelo Jefferson. Então Jefferson va Foundation ITOs e Leandro Raia e e Rafa Leonar con parte do time área e e Jefferson va tambén a promo a

  
  

### **00:02:30**

  

**Aurelio Saraiva:** M.

**Ricardo Forcano Garcia:** a un aumento deopo de responsabilidad tambén va maior autonomía responsabil a passar a reportar directamente a mi en de fa e tambén va

**Thiago Goncalves:** M.

**Ricardo Forcano Garcia:** passar a forma parte d comité de liderança de enxenería, non? Então va quedar va ficar deseito, non? e Mateus con Infosc e Jefferson con Fundation Masti e con Rafaleo e L dentro de do seu time, não? Eu já falei con com con Leandro, bueno, con Jefferson e falei com Leandro também, que também aproveitamos aproveitamos para promover a Leandro a manager, não? porque el ele de fato tiña que ser manager e mas iso estaba pendente e então eh Leandro va ficar como manager bando toda a área de ITS en vez de reportándome a reportando a Jefferson e eu falei con con Jefferson Leandro e teño ainda pendente falar con Rafao para comunicar iso que por iso vai a ter que sair a 45 antecipo todo isto a que vocês sepan e logo má tarde no probablemente comunicará dentro do nos nombramentos de Mateus en Infosc e de Jefferson en ITS e iso não sei se ten alguna dúvida algum comentario sobre isto

  
  

### **00:04:07**

  

**Eduardo Maçan:** Так.

**Thiago Goncalves:** Não, acho que tranquilo.

**Ricardo Forcano Garcia:** fico claro no den apoio no estas

**Aurelio Saraiva:** No.

**Ricardo Forcano Garcia:** estas primeiras semanas particularmente a Mateus, a Jefferson, no? Quees ya eh conenas áreas e bu un salto de responsabilidade para eles. Então qualquer apo que podamos dar a estas primeras semanas seguro que é útil, no?

**Thiago Goncalves:** Maravilha. Eh,

**Ricardo Forcano Garcia:** Ok.

**Thiago Goncalves:** podemos dar parabéns para eles daqui a pouco. Então, a hora que

**Ricardo Forcano Garcia:** Eh si, mas eu diría que esperen a recibir o mensagem de nosso porque como aa eu aa teño que falar con Rafao, eles están falando con case o mellor es esperar que dentro de 2 ou tr horas e fará a comunicação a aoen falar con eles problema e conos etc. Perfecto. Eso era primeiro punto. Logo aquí temos a frase do dia que eu não sei quem incluiu aqui a frase do dia eu deu ser Aurélio talvez.

**Aurelio Saraiva:** Com certeza fui eu.

**Ricardo Forcano Garcia:** Eh, eu adivinei, eu adivinei.

  
  

### **00:05:16**

  

**Ricardo Forcano Garcia:** Você ten que compartilhar aqui a frase do dia e o motivo dela.

**Aurelio Saraiva:** Não, não é porque assim, eu participo de algumas discussões aqui, ô Ricardo, que o pessoal assim: "Ah, não, mas o o Sérgio e o Ricardo falaram que a gente tem que inovar, mas aí, OK, tem que inovar, né? Vai, você tem que se planejar, né, para fazer algumas coisas, né? você não pode aleatoriamente achar que falta de planejamento, né, é uma inovação, né, assim, pensa numa solução, né, não no na desorganização, né?

**Ricardo Forcano Garcia:** Eh,

**Aurelio Saraiva:** Então eu trouxe minha frase do dia aí para a gente trazer como reflexão, né? Porque tá tá tá se repetindo bastante aí.

**Ricardo Forcano Garcia:** ya puntoora en algunos casos quando estamos innovando de verdade temos esa fase de testar aprender e iterar

**Eduardo Maçan:** M.

**Ricardo Forcano Garcia:** moito rápido, não planear máis difícil, não porque basicamente obter un ciclo de aprend rápido va descubrendo ao longo do camino, no má perfectamente que innovación no ser unausa para dear de planear as cosas, as necesidades as dependencias, etcétera, no entemos que ter cuidado con iso, mas ao mesmo tempo proteger un poco capac de estar aprender, literar con con agilidade, non entendido entendido.

  
  

### **00:06:50**

  

**Aurelio Saraiva:** Нет.

**Ricardo Forcano Garcia:** Então vamos continuando com a Nú não sei se você quer

**Eduardo Maçan:** Так.

**Ricardo Forcano Garcia:** comentar aqui um pouco sobre sobre reducir o tempo de envío da proposta de consignado e a dificultade que estamos tendendo etcera.

**Ana Lucia:** É, acho que rápido para socializar que eu falei com o Ricardo, o Aurélio tá um pouco por dentro também. Eh, a gente teve uma degradação forte aí nos últimos meses do tempo de resposta para enviar uma proposta de consignado para data prévia. Isso é muito estratégico pro produto, porque como a gente funciona sendo um leilão na carteira de trabalho, existe uma ordem de priorização do que a pessoa vê lá. na carteira e a ordem é menor taxa e menor tempo. Menor taxa a gente já sabe que não tem no mercado. Então o nosso diferencial para tentar aparecer mais pro topo é sempre tempo. Então quando esse tempo degrada, o produto se torna menos atrativo e o topo do finile. E aí dificulta a gente chegar na conversão que a gente precisa, nos números e tudo mais.

  
  

### **00:07:58**

  

**Ana Lucia:** Eh, a maior parte do que tava ofendendo ali tava em política e na nossa solução interna de decision que a gente fez uma migração de plataforma e a gente não fez o turning para consignar do que existia na plataforma anterior, então tava dentro de casa. Mas o Sérgio fez uma provocação, né, na mensal da BIU, que a gente deveria estar falando de milissegundos, não deissegundos e etc e tudo mais. Então eu dividi o problema em duas partes. Semana passada a gente atuou no que tava mais crítico e a gente chegou num patamar que ainda não havia chego na Bill desde o lançamento do produto. Então sexta-feira, o último número que eu tinha visto, mais 70% das requisições ali de proposta, a gente tava retornando em até 5 segundos. Eh, mas a gente sabe que parte da solução que manda a proposta, a gente fez muito perto do lançamento do produto do consignado, que é aquela solução de filtro ou Prep.

**Thiago Goncalves:** Yeah.

**Ana Lucia:** que a gente fez com data science, miliier, engenharia, todo mundo ali junto. E isso ficou um pouco a Deus dará, né, um pouquinho largado ali que a gente precisa de fato voltar a entender se essa é a melhor solução, estruturar alguma coisa e evoluir.

  
  

### **00:09:16**

  

**Ana Lucia:** Para esse ano, eu acho que não cabe muito. A gente ainda tem que descer, aprofundar o que que seria uma solução alternativa. Eh, mas eu já também sinalizei pra Tati Monsef, que é a pessoa da biorresponsável, que eu vou levantar um uma discussão sobre isso aqui em engenharia, produto e tudo mais, pra gente ter uma noção de tamanho de revisitar essa arquitetura pra gente entender se é uma coisa que vale a pena a gente investir esforço no Q1, tá? Em linhas gerais, acho que é isso.

**Ricardo Forcano Garcia:** una por entender o problema eh porque vost falou que a gente já fez alguns melhoras e con eso reducimos o tempo de resposta para que 70% foran eh até 5 segundos, non?

**Ana Lucia:** Isso.

**Ricardo Forcano Garcia:** Como era antes desas melorías? Eh, non sei se sabemos como compara iso con que está facendo o mercado. Ja.

**Ana Lucia:** Tá bom. Eu consigo mandar o comparativo no nosso canal, mas a gente nunca tinha chego eh nesse nível. O máximo que a gente chegou foi uns 30% de requisições em até 5 segundos e depois isso vai escalando até passar de minutos, tá?

  
  

### **00:10:30**

  

**Ana Lucia:** ali ao retorno. Então, é a primeira vez que a gente, de fato, a maior parte do volume a gente retorna nesse patamar de tempo. Eh,

**Ricardo Forcano Garcia:** Okay.

**Ana Lucia:** o mercado eu não tenho muito aqui o comparativo, eu posso ir atrás e também se eu conseguir eu mando ali no canal, tá? Mas de novo, assim, eh, aí eu vou começar agora a puxar algumas conversas pra gente entender quais seriam os ganhos de

**Ricardo Forcano Garcia:** Ok,

**Ana Lucia:** mexer nessa etapa, principalmente do filtro que a gente fez ali, eh, se isso se pagaria e se vale a pena a gente pensar em priorizar, revisitar essa solução.

**Ricardo Forcano Garcia:** mas é importante entender o comparativo con mercado, non?

**Ana Lucia:** Sim.

**Ricardo Forcano Garcia:** Porque precisamos ter un objetivo. Obletivo. Eu entendo que o serio falou de milisegundos, mas o objetivo no ser simplemente milisegundos, noo. Euo que objetivo debería ser entender como está respondendo o resto de mercado, no os principais pres, conalsta deles, como comparar iso cone 70% até 5 segundos, etc. e con iso marcar un objetivo, no?

  
  

### **00:11:36**

  

**Ricardo Forcano Garcia:** Porque dependendo diso a urgencia ou a necesidade incluso de facer esa nova infraestrutura pode variar, no? De repente ser que con alguna maoria adicional podemos ter eh 80% até 5 segundos. que iso fica bo para ser competitivos no mercado e non temos que mudar a infra a estrutura

**Eduardo Maçan:** Yeah.

**Ricardo Forcano Garcia:** actual ou non? Ou de repente o obxectivo debería ser ter 70% até 3 segundos ou 2 segundos para ser realmente competitivos e então iso realmente precisa mudar, non? Então eu acho que antes de tomar a decisão de facer esa mudança, deberíamos facer esa análise de mercado, non? Para entender qual é a oportunidade, qual é o objetivo e ya dependendo de inclusive qual é a urgencia, non? E ya con iso entender qual é o copo de traballo e poder priorizar máis ou menos, non? dependendo

**Thiago Goncalves:** Ah, o que eu ia comentar é putz, eu não sei como evoluiu aquela parte do dos filtros e afim se que teve todo um tening ali que o Felipe fez, algumas coisas assim, mas lá a gente usa toda uma arquitetura de inteligência, de machine learning, vamos dizer assim, né, ali para modelos para fazer uma coisa que é muito simples, que é só fazer um filtro.

  
  

### **00:12:55**

  

**Thiago Goncalves:** Eh, então, de fato, quando a gente para para pensar, me parece que se não tem nenhuma inteligência, se a gente não evoluiu para nenhum modelo lá, parece que a gente tá utilizando uma ferramenta que foi desenvolvida para um propósito, que aí é um propósito que tem uma latência maior, geralmente mesmo para para algo que precisa ser muito rápido ou que poderia ser muito mais simples de ser feito. M.

**Renato Zannon:** Bom, comentário mega rápido, mas eu ia na linha do Thiago também. Eh, eu quando eu participei lá do lançamento do produto, quando a gente fez as primeiras otimizações, eh, tinha algumas low rain fruit assim bem importantes que a gente inclusive precisou fazer meio correndo ali e tal para desbloquear por conta do volume. Eh, eu acho que tem questões de arquiteturais ali que realmente foram otimizados para processos em betão pensados para para processos de baixa latência. Eh, e vale sim questionar se a arquitetura que tá ali é o que faz mais sentido, tá? Eh, se a gente não tá dependendo pesadamente de recursos externos,

**Aurelio Saraiva:** Что?

**Renato Zannon:** aí se é tudo só dentro da acredita 5 segundos, é muito alto.

  
  

### **00:14:07**

  

**Eduardo Maçan:** Eh, eu ia perguntar assim, sim, eu imagino que a gente tem bastante coisa daqui daqui de dentro para melhorar e para comparar com nossa própria performance, mas eh esse leilão acontece dentro da data prévia, né? a gente tem alguma hipótese, alguma eh para testar como a gente se compara com as outras pessoas participando desse leilão? Data prév dá algum tipo de de benchmark pra gente?

**Ana Lucia:** O que a gente tem às vezes, que é isso que eu vou puxar o time de negócio, a gente tem uma questão de cliente oculto, algumas coisas que as meninas normalmente fazem para tentar nos comparar com o

**Eduardo Maçan:** Aham.

**Ana Lucia:** mercado. Eu sozinha, com certeza não vou conseguir, mas eu vou falar com as meninas de negócio, entender por quais caminhos elas têm ido para fazer algumas comparações e ver se eu consigo chegar lá também.

**Eduardo Maçan:** Tá.

**Ana Lucia:** Yeah.

**Eduardo Maçan:** É porque nesse caso um cliente verdadeiro mesmo mesmo que fake, ele consegue ver, né, quem chega primeiro na na e quantas vezes a gente chega primeiro e em que posição a gente chega quando e acho que é é o tipo de coisa que a gente precisa ter.

  
  

### **00:15:08**

  

**Ricardo Forcano Garcia:** o

**Eduardo Maçan:** E a propósito, antes de eu fechar aqui, bonita camisa Zannon.

**Aurelio Saraiva:** Eh, Eh

**Ricardo Forcano Garcia:** o de negócio debe ter essa informação. Eles têm que ter essa informação porque é moito relevante para eles, não para poder crescer, ser competitivos, etcétera. partir de lá, mas de novo, como comentou Xan eh também não sei se temos que refacer toda a arquitectura ou às veces podemos ter eh algú elemento da arquitectura como ser esos modelos de machine learning que te falou e tal vez como mínimo podemos rápido mudar algunos dos tres elementos de arquitectura para mellorar o tempo de resposta e de estar pendente una nova arquitectura por completo ve Má adiante, no?

**Aurelio Saraiva:** Uhum. Ah, não, eu tocar nesse ponto lá que é necessariamente a gente precisa refazer a arquitetura, tá? A gente precisa refazer alguns ajustes aí, tá? E e hoje o maior gargalo tá na análise do crio ainda, né? Tipo, que são 13 segundos ali nesse nesse processo. Não sei se eh não tenho certeza se entra essa parte do pré-filtro nesse momento, né?

  
  

### **00:16:18**

  

**Aurelio Saraiva:** Mas assim, só o cri é 3 segundos. Então assim, eu eu só tenho um elemento eh que eu deveria estar focando em resolver,

**Ana Lucia:** É,

**Aurelio Saraiva:** né? pelo menos nesse momento. Так.

**Ana Lucia:** eh, o ponto do filtro, gente, eu acho que é mais porque a gente acabou adotando uma solução que hoje ela não tá bem resolvida até em termos de responsabilidades dentro da Creditas, tá? que é o filtro, porque na solução original todas as a gente com certeza não estava pensando direito, porque olha que loucura na solução original todas as solicitações de proposta das da carteira de trabalho iam bater no crio para pedir uma proposta. Não é só que o produto não ia se pagar, a gente ia fechar as portas da Creditos, né? Então, meio que supercorrendo, a gente criou o filtro. Então, o filtro, minha preocupação com o filtro é que a gente foi correndo, eh, as responsabilidades não tão bem definidas em cima do filtro e evoluções. E é um ponto bastante estratégico e crítico, mas concordo com Aurélio que em termos do que mais afeta o tempo, a gente ainda tem a política dentro do crio afetando mais do que o filtro.

  
  

### **00:17:24**

  

**Ana Lucia:** Aí ali tem muito trabalho com o time de motores pra gente fazer otimização da política e a própria conexão da decisão in que é a plataforma interna que comunica com C também, né?

**Aurelio Saraiva:** Так.

**Ana Lucia:** M.

**Aurelio Saraiva:** É, só rapidinho, é que eu acho que então a gente pode separar isso em duas frentes, né? Uma é o o o Alder, né? A continuidade dessa frente do filtro, né? Porque aí não tá claro e precisa ser resolvido, né? E o outro é talvez atacar o problema de latência, latência não, de tempo de de resposta da da crível mesmo, né? Eh, porque me parece que são dois problemas diferentes, né? Yeah.

**Ricardo Forcano Garcia:** Sì. No. problema de cri concorrentes tambén ten algunos estarán usando o creo ferramentas similares imaginar Não.

**Renato Zannon:** Pô, acho que só adicionando aqui, eu concordo que são problemas diferentes, mas eles se comunicam, tá? Porque se a gente tiver um filtro, inclusive não falando só de tempo de resposta, mas falando quanto ele filtra de fato, né? às vezes melhorando a calibragem dele, a gente diminui o volume de clientes que a gente precisa ir para crio e aí isso diminui a

  
  

### **00:18:28**

  

**Aurelio Saraiva:** Угу.

**Renato Zannon:** saturação dos sistemas que são mais lentos e eventualmente ajudam a a melhorar a performance lá na lá na ponta da cadeia. Ah.

**Ricardo Forcano Garcia:** Ok, perfecto. Un resumo. Vamos primeiro de todo a entender un pouco con do negócio qual é a comparativa do mercado, qual é o objetivo que deberíamos marcar, etc. E a partir de ahí, con ese objetivo en mente, eh, vemos como podemos mellorar tanto na parte do eh do filtro, a parte do crio, a comunicação entre as dois, etcétera, e se iso vai requerir eh finalmente refacer toda a arquitectura ou non e se fora o caso, quando e como podemos ter o time para facer iso, non? OK. o segundo punto era sobre a configuração do time para o proecto de ops, mas entendo, Tiago que foi resolvido mais ou menos e ainda estamos confirmando os do developers, não?

**Thiago Goncalves:** É, a gente tá, a gente tá só tô conversando com o Jefferson aqui, mas a gente tem um caminho agora bem bem traçado ali.

  
  

### **00:19:45**

  

**Thiago Goncalves:** Eu acho que que a gente chegou num numa boa estrutura. Eh, aí só para dar visão para todo mundo, essa frente de ops, a gente vai aproximar também ali de de MLE, mas também de foundation. A ideia é aproximar desses dois times que tem uma certa sinergia em alguns tópicos. Ah, e a gente também vai usar a parte doec para apoiar no primeiro caso de uso,

**Ricardo Forcano Garcia:** Ok,

**Thiago Goncalves:** que é vai ser em Seos, que lá é o o caso mais complexo e afins também, que tem muito retorno, vai e volta da conversa e e o Danilo, a gente tava com bastante dificuldade de tentar de achar pessoas dentro da Acreditas para formar essa estrutura e afins, mas a gente conseguiu chegar no meio do caminho aqui. M.

**Ricardo Forcano Garcia:** ok, perfetto. Vamos pela frente con isso e vamos vendo, não? Logo tiña aquí Tiago continuada a conversar semana passada sobre contexto paraentes Ja.

**Thiago Goncalves:** É, eu acho que aí eu, Naurélio até conversamos hoje de manhã, eh, não sei se a Yeah.

  
  

### **00:20:59**

  

**Thiago Goncalves:** Entra tanto no detalhe aqui, Nalu, que que você acha? A Nalu até preparou o T pages ali, a gente preparou o material, talvez acho que vale mais a gente compartilhar assim para para ter tempo de

**Ricardo Forcano Garcia:** Si, eu eu teño 5 minutos, mas vocês podem continuar.

**Thiago Goncalves:** Não, tudo bem. Mas eh o que que a gente tava conversando, né? Eu acho que a primeira pergunta era aquela sobre a segment, se a segment é a ferramenta união para fazer isso. Eu acho que a gente chegou numa conclusão de que a segment é uma fonte para é uma fonte de informação para onde que vai centralizar toda essa visão do cliente. E aí tem dois cenários aqui. Deixa eu pegar aqui material só.

**Ricardo Forcano Garcia:** M.

**Thiago Goncalves:** Ó, tô com uma tela só para projetar aqui bem rápido. Vocês estão enxergando aí?

**Ana Lucia:** Sim.

**Thiago Goncalves:** Bom, eh, aqui tem bastante contexto, acho que vale a leitura depois. Aí, material mérito da Luta, ela que pegou e e simplificou um pouco toda aquela discussão.

  
  

### **00:22:20**

  

**Thiago Goncalves:** E aí o que a gente tava discutindo é que aqui é o caminho de arquitetura que a gente enxerga, onde eu tenho as fontes que são os domínios transacionais. Eu tenho a segment como a responsável por essa parte de interações com o cliente e tenho ali toda a parte de comunicação que tá na na TWI e os canais de comunicação, conversação no final. O caminho padrão para transporte de toda essa informação, a gente quer centralizar cada vez mais no CFCA, então utilizar mais cada vez mais eventos eh dentro do do Cafca. Isso elimina até dependências que a gente tem com plataforma de terceiros. E aí eu crio, eu tenho dois contextos diferentes para criar aquela visão que a gente tava discutindo. Eu tenho a visão do timeline, que sendo bem honesto, a gente tem até uma discussão de quanto esse timeline realmente é relevante ou não. E tenho a discussão do da memória dos agentes. É, a gente explorou algumas ferramentas e a gente entendeu que uma das melhores ferramentas pra criação dessa memória entre agentes é o setup rápido também para para no momento que o cliente dá o alô com a gente, a gente montar todo o contexto para esse cliente.

  
  

### **00:23:38**

  

**Thiago Goncalves:** É uma ferramenta do da WS que chama Agent Core. Ela facilita bastante toda a configuração, já integra com os bancos de baixa latência e afens. E aí tem uma outra estrutura que é da criação da timeline, que seria mais cfica mais dynamo aqui, que a gente tem que pensar um pouquinho melhor eh na solução fin. para isso, né? Mas basicamente aquela frente que a gente tava discutindo, ela casa com a discussão de memória e a discussão da criação dessa timeline via KFC mais dynam. E aí essa base alimenta aqui todos os os agentes ferramentais e af motores de decisão que a gente precisa. Maneira bem resumida aqui por causa do tempo, mas quem levantou a mão fala.

**Ana Lucia:** Acho que o ponto principal é a gente criar uma espécie de um snapshot que

**Thiago Goncalves:** Bora.

**Ana Lucia:** tem uma inteligência do dado reduzido com baixa latência para ser recuperado rapidamente. Isso é uma coisa. Outra coisa é o registro de tudo que eu tenho com o cliente, porque toda vez a gente for ler tudo, a gente acaba não conseguindo chegar nesse ponto.

  
  

### **00:24:46**

  

**Ana Lucia:** Então, acho que a criação dessa camada que a gente cria esse snapshot vai ajudar a gente aí com essas tecnologias que o Thiago trouxe, né? Por um lado, a gente tem o Dynamo, eh, para ajudar a gente a criar essa trilha meio que completa e depois a gente tem o Agent Core Memory para ajudar a gente a acessar rápido o snapshot.

**Ricardo Forcano Garcia:** Então, se estou entendendo bem A parte da esquerda com dynamo seria esse timeline, mas que não é tan importante o timeline como que maior quantidade de informação do cliente que foi traída dos dominios transcion da T, etc. Ego se cria ese snapshot no momento que oente despertou no despertoo se acordou no

**Thiago Goncalves:** Pertou também.

**Ana Lucia:** Despertou também existe em português.

**Aurelio Saraiva:** Sì.

**Ana Lucia:** Yeah.

**Ricardo Forcano Garcia:** ah ok despertou e non e Transformers no Naru e mas eh o que seria a memória realmente seria o que está armaenado na Dynam Não.

**Eduardo Maçan:** Eh,

**Thiago Goncalves:** Eh

**Eduardo Maçan:** eu costumo chamar de memória de short term, né? Tipo, a gente snapshot é uma coisa que tá ali disponível, rápido, resumida pra gente e depois ele, se ele precisar, ele busca no no Sim,

  
  

### **00:26:14**

  

**Ricardo Forcano Garcia:** Sì, mas Snapshot se alimenta do dynamo para ser criado.

**Eduardo Maçan:** sim, sim.

**Ricardo Forcano Garcia:** E logo quando o snapshot fica pequeno ou quando a gente precisa de mais informação tem que lamar a o dynamo para traer informação mais detalhada mais granular o que seja, não?

**Aurelio Saraiva:** S

**Ricardo Forcano Garcia:** Que entendi no sentido? Eh, e logo o tema do timeline que você comentou, Tiago, na verdade não precisamos realmente ter um timeline se não encontramos um motivo de ter, não? que precisamos ter una caracteriza do acontecen esos dados que estamos damos His na perspectiva histórica, no? De quando aconteceron as cousas, non? Se estamos falando de conversas con cliente que que estamos traendo informas a dato, precisamos entender sea conversa foi ontem ou fo una semana ou fas un mes, non? Mas eh entendo que para ter esa información eh de quando as cousas aconteceron, non necesariamente precisamos ter estritamente un timeline como base da estrutura de dados, non? Eh, então temos aíbilidade para o que possa ter mais sentido, não?

**Thiago Goncalves:** Ah, o mais importante para mim aqui é essa padronização do do envio dos eventos pro Cafka.

  
  

### **00:27:40**

  

**Thiago Goncalves:** Eh, até uma discussão parecida que a gente tá tendo lá com Agent e afins. Tem algumas discussões se cfc openemetry. Eh, e aí aqui as definições de tipo o que que vai ser a memória do do agente que vai tá ali dentro, que é a memória conversacional que a gente vai extraindo, o que que é esse snapshot que a gente vai criar, que vem informações eh heterogêneas da Creditas como um todo, né, dos domínios específicos para criar o snapshot, como a analô comentou.

**Ricardo Forcano Garcia:** Ok, só uma pregunta porque vou a ter que sair, não? Mas se é como vocês falan, e Snapsot que é a parte de da memoria dos agentes de EN Core memory de AWS, eh, o inputa, desa caixa debería ser eh o o dynamo, não? Porque agora as linas están apuntando desde capta directamente para core memory. Entendo que o que está falando es que o input para creo con memory estáo de dynamo no deca directamente Ok,

**Thiago Goncalves:** Eh, posso ter envio direto do Cafica, mas por trás dos pânos, o agent core ele tem o dynamo também, eh, ele abstrai ali o uso do dynamo por trás, mas sim, eu posso ter uma setinha daqui para cá também.

  
  

### **00:29:06**

  

**Ricardo Forcano Garcia:** ok, ok.

**Ana Lucia:** O Ricardo precisa sair.

**Ricardo Forcano Garcia:** Entendido.

**Ana Lucia:** Pera aí, mas 30 segundos. Prometo, muito rápido.

**Ricardo Forcano Garcia:** Sì, sì.

**Ana Lucia:** É só porque tem duas pessoas esperando um retorno aqui que a gente ficou de alinhar com você.

**Eduardo Maçan:** Eh Ja.

**Ana Lucia:** Maçã, Aurélio e eu conversamos essa semana entre a gente e com o Edu e o Jonatas, os dois príncipes que a gente tem aqui, sobre uma mudança de atribuições para eles ali, visando tanto os desafios para eles crescerem, se tornarem, né, mais engajados aí com algumas coisas, quanto a gente cobrir um pouco mais as nossas coberturas aqui.

**Eduardo Maçan:** Mm.

**Ana Lucia:** Que que a gente pensou? O Edu é uma pessoa muito engajada com originação, as beuls t muita sinergia com o Edu e etc. Então a proposta é o Edu já começar na frente de modernização de Homept junto com Maçã. M. Enquanto ele ainda tá com alguns temas meus,

**Ricardo Forcano Garcia:** Угуm.

**Ana Lucia:** aí o Aurélio vai me ajudar a suprir um pouco algumas coisas que a gente vai soltando aqui do Edu para ele assumir a modernização de homeet.

  
  

### **00:30:09**

  

**Ana Lucia:** O Aurélio vai continuar de olho ajudando, mas o Edu vai estar mais no dia a dia ali do time, vai passar a reportar aos poucos ali também. A gente vai combinando ao longo do Q4 essa transição pro maçã. E aí a a o objetivo é que em Q1 o Eduja focado em core components e todas as BIOS. inclusive insurance, tá? Eh,

**Eduardo Maçan:** E eu juntas.

**Ana Lucia:** e aí o Jonathas sairia de insurance no começo do ano que vem e passaria a cuidar junto comigo da parte de banking e todo pós- originação. Então, Edo cobre originação e o Jonathas cobre comigo pós originação e banking.

**Eduardo Maçan:** E isso é algo que

**Ricardo Forcano Garcia:** perspectiva de priorizar o desenvolvimento o creento etcétera.

**Eduardo Maçan:** Sim,

**Ana Lucia:** Sim.

**Eduardo Maçan:** isso isso agradou a todo mundo,

**Ana Lucia:** M.

**Ricardo Forcano Garcia:** Sì, desculpe.

**Aurelio Saraiva:** อือ

**Eduardo Maçan:** inclusive porque o porque o Jonatas ele já trabalhou no passado com banking, então ele tem essa experiência e e por uma questão de circunstâncias ele ficou muito fechado dentro de insurance quando ele começou.

  
  

### **00:31:10**

  

**Eduardo Maçan:** Sou, eu tinha três principles, um em cada bu, e aí a gente ficou só com principal em insurance e ele acabou ficando por lá. Então isso também interessa para ele para expandir os

**Aurelio Saraiva:** Era

**Ricardo Forcano Garcia:** Ok. Ok. Perfecto. Perfecto. da miña parte. Ent, teño que saí,

**Ana Lucia:** Tá bom.

**Ricardo Forcano Garcia:** non?

**Ana Lucia:** Obrigada.

**Eduardo Maçan:** beleza.

**Thiago Goncalves:** Eh, qual é a próxima pauta aqui?

**Aurelio Saraiva:** essa.

**Eduardo Maçan:** É,

**Thiago Goncalves:** Não, não tinha o alinhamento da Minuto BI, mas era mais o era pro Ricardo manda nocro

**Eduardo Maçan:** é headsup, né? Tipo, parece que vai acabar finalmente, né?

**Thiago Goncalves:** finalmente. Mas acho que eu não sei se você tava, Marc, até a hora que a gente abordou esse top com é que a gente falou

**Eduardo Maçan:** Eu tive que sair um pouquinho antes só.

**Thiago Goncalves:** que ia só garantir aí o alinhamento do Ricardo e afins de

**Eduardo Maçan:** Sim,

**Thiago Goncalves:** que algumas respostas que o Sérgio pode perguntar pode demorar um pouquinho mais ali pra galera fazer a análise, mas acho que você tava nessa.

  
  

### **00:32:14**

  

**Eduardo Maçan:** né? É, mas acho que isso vale vale vale uma c no nosso canal ali.

**Thiago Goncalves:** Sim, esse é de boa. E tinha mais uma pauta aqui que também era minha, que eu não lembro qual que era. Cadê, cadê, cadê, cadê? Que é que também era mais pro Ricardo, nova base de BPM, status, mas tá tranquilo. Mas se vocês quiserem, eu posso falar um pouco sobre isso com vocês também.

**Eduardo Maçan:** Um ponto que eu não trouxe aqui por não ter dado tempo, mas que era uma coisa que eu até tinha externalizado, voltando um pouquinho no tópico anterior, né, com a Lu com Aurélio, é que esse desenho, essa minha preocupação ali e a adequação dessa proposta pro Jonathas vinha muito de um uma conversa que eu tinha tido com eles de de expandir Yeah. para para as BU, né, o a influência dele. Só que a gente não sabe muito bem qual que é a estrutura que a gente vai ter no ano que vem. E essa eh essa locação, esse pensar a estratégia ali, pensar o o a visão de futuro para as pessoas, passa também por isso.

  
  

### **00:33:15**

  

**Eduardo Maçan:** Eu tô sendo bastante questionado sobre a nossa estrutura do ano que vem. E aí, aproveitando a frase do dia do Aurélio, né, eu acho que a gente precisa eh eh eu acho que a gente tá chegando muito em cima da hora para não estar falando disso ainda, sabe? Isso é um um receio aqui até para poder passar essa mensagem de forma adequada pros

**Thiago Goncalves:** Ah, concordo.

**Eduardo Maçan:** meus. Mas esse é o último comentário do tópico que já passou. Agora eu me considero completo. Eu talvez eu traga de novo esse tópico paraa semana que vem.

**Thiago Goncalves:** É, é, é um bom ponto, sabe? Porque aquela reunião, eu confesso com aquela reunião que o Massuk tinha puxado, eu achei que a gente ia puxar de lá a discussão, mas sendo bem honesto, não saímos do lugar, né, com aquela discussão, né? Eh,

**Ana Lucia:** Sim.

**Thiago Goncalves:** mas acho que é um ponto que vale a gente retomar,

**Aurelio Saraiva:** Mas então,

**Thiago Goncalves:** tá? Pra gente ver se a gente puxa no imperson uma discussão sobre isso.

  
  

### **00:34:09**

  

**Aurelio Saraiva:** mas será que talvez vale a pena a gente puxar uma uma reunião persona, uma um foco dedicado, ela só proposta já da nova nova estrutura já sabe porque se eh eu acho que a

**Thiago Goncalves:** Uhum.

**Aurelio Saraiva:** gente entra numa reunião para discutir isso aí, olha, vamos discutir nova proposta aí traz o Ricardo, traz o Maçu, traz mu gente E aí a gente acaba não fluindo, né? Talvez eu acho que a gente pode fazer um dever de casa nosso aqui de propor. A gente já tinha feito essa reunião junto com o Igor,

**Eduardo Maçan:** Sim,

**Aurelio Saraiva:** né? Eh, na no impresso, né? Eu acho que a gente já marcaria uma pauta pro próximo ou já trazer uma proposta já.

**Eduardo Maçan:** é também acho.

**Aurelio Saraiva:** Eh, eu tenho a lista de de projetos do do ano que vem também.

**Ana Lucia:** Também acho.

**Thiago Goncalves:** Só um ponto, tá? Eh,

**Ana Lucia:** Você não tem tudo não.

**Thiago Goncalves:** o Igor,

**Eduardo Maçan:** É,

**Thiago Goncalves:** o Igor

**Ana Lucia:** O Dani tá levantando. Ele me chamou para conversar, para saber projetos daqui.

  
  

### **00:34:56**

  

**Eduardo Maçan:** sim.

**Ana Lucia:** Ele tá chamando todo mundo. A gente ainda não tem a lista, tá?

**Aurelio Saraiva:** Ah, ele me mandou aqui,

**Eduardo Maçan:** A gente não tem lista para ele mandou já,

**Aurelio Saraiva:** ó. Tá aqui a lista de tudo.

**Eduardo Maçan:** porque para mim ele não mandou nada. Ele só perguntou o que eu tinha de visibilidade e eu e eu falei para

**Aurelio Saraiva:** Ele é, ele tinha,

**Eduardo Maçan:** ele,

**Aurelio Saraiva:** ele tinha ele tinha mandado para mim porque eu tinha eu tinha pedido para uma que levantar essa lista lá no canal.

**Eduardo Maçan:** sim. Então, mas assim, e a visibilidade que eu tenho é parcial, a de vocês aqui também é parcial e a gente não vai não tem como ter uma melhor visibilidade sem o input de negócio e produto. Eh, eu eu provoquei isso com o Mazuk, Mazuk, não, desculpa, com o Sveel também. Ele falou: "Olha, eu falei e os TNEX, aqueles projetos." Falou: "Bom, eu tô menos preocupado com o Tenex porque eu entendo que vai ser uma coisa mais à parte, mais no modelo e a factor a gente vai alocar um time, dar um problema e aí cai um pouco na história do planejar versus improviso, né?

  
  

### **00:35:48**

  

**Eduardo Maçan:** Eu eu tô achando que o pessoal tá achando que vai ser assim uma coisa muito aberta. Vamosar ali e ver o que que dá para fazer. que a gente descobre com essa com essas frentes de Tenex. Eh, mas sei lá, e aí como é que a gente organiza o restante da estrutura? Eh, quanto quanta gente vai ser necessária? Qual que é essa, quais são as apostas? O que que é o bal do ano que vem?

**Thiago Goncalves:** É, mas eu confesso que toda vez que eu tento pensar na nossa estrutura vinculada muito forte aos projetos do ano, isso me dá uma agonia. Eh, mas eh não é,

**Eduardo Maçan:** Não concorda.

**Thiago Goncalves:** eu eu tô eu tô pensando assim, pô, a gente tem que garantir como engenharia qual que é a estrutura mínima que que a gente imagina que seria o cenário ideal para as estruturas que a gente tem aí, tipo, vai ter uma parte que vai ser uma parte mais maleável, vamos dizer assim, né? Que é talvez algum time dedicado para um projeto, tipo Tenex, igual você comentou, alguma coisa assim.

  
  

### **00:36:49**

  

**Thiago Goncalves:** Mas eu eu tenho dúvida se a nossa estrutura ela deveria mudar muito ao longo do tempo, a não ser que seja otimizações, porque já não começa a fazer sentido só,

**Eduardo Maçan:** É, mas por exemplo, desculpa, eu falo depois.

**Ana Lucia:** Não, eu acho que a gente pode chamar o Igor, até porque a gente tava tendo essas conversas com ele, mas eu acho que pro ano que vem tá na minha cabeça fazendo sentido a gente ter aquela linha de cat, ó, só uma linha que de fato é mais das aplicações e onde a gente tem as pessoas mais seniors que faz as evoluções do dia a dia e cuida das aplicações e etc, mas a maior parte dos desenvolvedores eles vão estar locados em projetos. Então tem que, eu eu acho que o que vai atender a gente ano que vem vai ser um mix parecido com o que a gente fez hoje hoje, não, esse ano, só que eh com algumas evoluções do que esse ano não deu muito certo, do que eu já entendi e já ouvi. A cada quáter a gente vai entender quais são os projetos que são prioritários e a gente vai ter que se acomodar para atender esses projetos.

  
  

### **00:38:01**

  

**Ana Lucia:** Então, eu acho que não vamos fugir de ter a maior parte do dos times eh sendo alocadas em projetos que a gente vai tocar e e aí isso

**Eduardo Maçan:** Eu

**Ana Lucia:** é mais dinâmico e uma estrutura que ela é mais fixa, que sustenta, cuida, realmente é aler dessas coisas e evolui, sabe?

**Eduardo Maçan:** eu também acho que é mais ou menos assim, mas eu tô preocupado justamente com essas estruturas mais fixas. Eu, por exemplo, acho que cada BU eh, deveria ter uma estrutura mais fixa, mesmo que um time de três pessoas para cada, para aos, para, porque tem muita coisa ali do Bal que vai ter que existir, que a gente não sabe ainda justificar. E essa é a minha ansiedade, tipo,

**Thiago Goncalves:** M.

**Eduardo Maçan:** eu eu sinto que a gente precisa, mas sentindo é o bastante. Eh, e aí a hoje a estrutura de cateló, por exemplo,

**Aurelio Saraiva:** Yeah.

**Eduardo Maçan:** que sobrou pr para mim Agora no frigir dos ovos são duas pessoas compartilhando os contextos de home e auto. Eu sinceramente acho que não é suficiente. A gente vai fazer esse experimento, a gente vai entender o que funciona, o que não, mas me preocupa a gente simplesmente replicar essa estrutura e dar continuidade para ela no ano que vem, assim, por default, sabe?

  
  

### **00:39:17**

  

**Eduardo Maçan:** Ok.

**Ana Lucia:** Não, eu concordo. Eu acho que a gente tem que aprofundar ainda. Eu não acho que aquilo ali que a gente fez com Igor já é uma visão fechada. Eu acho que é uma primeira visão, rascunho.

**Aurelio Saraiva:** É, o o que eu me preocupo mais, tá, com a questão de estruturas aí, que a gente não tem claro o que que vai acontecer para mim é a unip das aplicações, cara. Dizer que dizer que a gente vai ter catelor, dono das aplicações, eu tô falando que eu vou ter cinco pessoas, né? Digamos assim, eu tô dando um exemplo, tá? Cinco pessoas praticamente dono de 500 aplicações, né? Que eu tenho que fazer update, tenho que fazer um monte de coisa, tenho que fazer monitoramento, cara. Não tem como essa galera ter esse alum disso aí, né? Eh, é inviável, né? Então, eh, a a estrutura ela não só vai afetar como noss a gente trabalha, como vai afetar como que a gente vai gerenciar todo o ecossistema. Por mais que a gente fez redução ainda é muita coisa.

  
  

### **00:40:18**

  

**Ana Lucia:** Ok.

**Thiago Goncalves:** É,

**Eduardo Maçan:** Ja.

**Thiago Goncalves:** eu assim Eu era esse ponto ali que eu tava querendo trazer,

**Ana Lucia:** Yeah.

**Thiago Goncalves:** tipo assim, putz, acho que tem um um fixo aqui que sei lá, vai ser 30% do time que talvez não mude, que vai ser mais fixo e eu tenho 70 que eu vou ser via projetos igual a gente tá

**Ana Lucia:** É mais ou menos isso,

**Thiago Goncalves:** fazendo,

**Ana Lucia:** inclusive a conta,

**Eduardo Maçan:** Ja. M.

**Ana Lucia:** viu? Ficou mais ou menos 70 30 mesmo.

**Thiago Goncalves:** tá? Aí tem que ver se o 70, o 30 dá. E aí eu acho que a gente pode fazer essa avaliação das aplicações e afins. Eu eu acho que é uma discussão importante mesmo da gente puxar já com uma proposta igual Aurélio trouxe no impersonal.

**Ana Lucia:** Eu também acho. Eh,

**Thiago Goncalves:** Pessoal, eu queria 2 minutos para falar de SCD Fintec com Maçã e Zanão, que a gente não conseguiu conversar, mas eu consegui conversar com Nalu e Aurélio. Eh, aí tem só uma novidade que depois a gente conversou também com dados ali o time de Foundation e a gente também chegou em algumas definições.

  
  

### **00:41:21**

  

**Thiago Goncalves:** Eh, em relação a isso, posso aproveitar aqui?

**Eduardo Maçan:** Pode.

**Aurelio Saraiva:** الله

**Eduardo Maçan:** pessoal vai precisar pular rapidinho ali, então a gente vai ter que ser meio sucinto.

**Thiago Goncalves:** Não pode sair, Nel. Pode sair, pode sair.

**Eduardo Maçan:** A gente a gente tem uma agora a gente vai comentar com o negócio que a gente vai fazer esse movimento de enxugar os times de Cataló e eu tenho certeza que vai ter choro e rangeiro de dentes. Então eles pediram para estar presente.

**Thiago Goncalves:** Não, não. Pode ir.

**Eduardo Maçan:** Então,

**Thiago Goncalves:** Então eu faço conteú.

**Eduardo Maçan:** vamos lá uns minutinhos eu consigo. M.

**Thiago Goncalves:** Mas basicamente, ô Marcan, até tem relação com aquela questão que eu levei para você.

**Aurelio Saraiva:** Что?

**Thiago Goncalves:** a gente tá discutindo o que que deveria ter na SCD e o que que deveria ter na Fintec do ponto de vista de tecnologia até geral. Isso começou com uma discussão por causa do projeto do Data Bricks para, tipo, a gente já aproveitar esse projeto para corrigir problemas que a gente tem dentro da infraestrutura de

  
  

### **00:42:03**

  

**Eduardo Maçan:** Ага.

**Thiago Goncalves:** dados. Basicamente ontem eu conversei com a Camila e a visão deles é a gente manter dentro da SCD só o que é fundamental do ponto de vista regulatório. Eh, então o que de fato precisa ser feito pela ECD, isso deveria ser a única coisa que deveria estar na ECD. Isso tem até relação com uma frente que o Aurélio tava puxando, que é de enxugar scd, removendo coisas que tem na scd e trazendo para fintecs,

**Eduardo Maçan:** Aham.

**Thiago Goncalves:** porque a ideia de legal é manter apenas o que for necessário e tudo que dentro

**Eduardo Maçan:** Entra SCD. Ча.

**Thiago Goncalves:** da ECD e tudo que for tecnologia, eh, eu consegui amarrar via contrato de prestação de serviço entre Fintec e SCD, refazendo o o que a gente tem. Eh, então esse é o objetivo deles, o que casou também bastante com objetivo que já tava sendo discutido aí, Aurélio, Rafael, Zanon, Imaginel, o time como um todo pensando nisso, qual é a grande dificuldade? A gente não sabe o que precisa ficar lá e o que não precisa ficar lá, que foi o ponto que eu fui conversar com com a Camila para ver se a gente consegue

  
  

### **00:43:16**

  

**Aurelio Saraiva:** Так.

**Thiago Goncalves:** chegar em um consenso e uma clareza do que precisa tá. Eles estão revisitando toda a parte do Bassen, afins para entender isso. E aí muito provavelmente a gente vai precisar envolver aqui porque a gente tentou responder ali também com uso de a algumas coisas, mas com certeza a gente vai precisar do envolvimento da ANALU e da Gabi de produto que tem bastante conhecimento sobre a SCD para explicar algum alguns fluxos. O que que isso ajuda a gente no ponto de vista de tomada de decisões? Muitas coisas que tem na SCD, de fato, dá para sair da SCD. com tranquilidade. Eh, então a gente vai precisar pensar em como priorizar isso. Eu acho que traz aqui bastante simplificação também pro time de foundation ou não, pelo que o Rafael comentou, isso simplifica alguns processos e do ponto de vista de dados, a gente também conseguiu fazer a definição de como fica a nossa infraestrutura de contas e a gente chegou num caminho ali hoje com o time de foundation, tá? a gente vai ter um um ambiente de de dados específico para scdem pequeno, com foco de manter só o que precisa estar na scd de maneira isolada com segregação física.

  
  

### **00:44:33**

  

**Thiago Goncalves:** Então vai ter um mini lake e um ambiente Eita Bricks também para isso. E o foco vai ser em ter uma conta da Fintec núcleo específico dedicado para para dados ali. É, e aí 99% de todo o workflow de dados eh vai tá dentro da da fintec. E o que que a gente vai deixar essas infraestruturas prontas? E o que que vai ficar em aberto depois vai ser o que tá na SCD, eh, definir o que que precisa estar na SCD e não pode ser compartilhado. Então, a gente vai criar um mecanismo ali de compartilhamento de informação entre esse CD e Fintec até o processo de migração, né, do que é transacional ir de fato paraa Fintec, pra gente conseguir trazer essa informação para Fintec. Mas a gente também vai criar um processo de ter o compartilhamento de dados de maneira anonimizada, porque pelo que eu conversei com a Camila, a gente vai poder ter essa troca de informação, só que pode ser que tenha algum tipo de restrição, que um dado específico eu posso compartilhar, mas eu vou poder compartilhar ele de maneira anonimizada ou qualquer coisa do tipo.

  
  

### **00:45:51**

  

**Thiago Goncalves:** E aí eu trago para cá de uma maneira anonimizada, tá? Então, no ponto de vista de infraestrutura, a gente consegue andar agora com as definições. O que vai faltar agora como parte do processo é definir quais são os dados ali que eu não posso compartilhar com Fintec e Fens, que aí é um trabalho mais de entender o fluxo de negócio, o que que tá associado com Barsen afins. Na Lua até trouxe alguns exemplos hoje lá, mas aqui acho que vai ter um esforço maior de na L Gabi pensar um pouco sobre isso, tá?

**Eduardo Maçan:** E uma pergunta rápida, eu sei que tá fora do escopo, muito provavelmente, Mas eh e o Endbank nessa brincadeira toda, porque deu uma sumida o assunto Bank, principalmente depois da saída da da Fadória, né? Mas a gente entendia o Endbank também como uma parte da nossa infraestrutura e até umas questões de compartilhamento de APIs e dados.

**Aurelio Saraiva:** Eh

**Eduardo Maçan:** Isso entrou na na na equação de alguma maneira essa discussão? Não, eu imaginei que não.

**Renato Zannon:** Não,

**Thiago Goncalves:** Não,

**Eduardo Maçan:** Mas mas é aqui.

  
  

### **00:46:52**

  

**Thiago Goncalves:** não,

**Renato Zannon:** não,

**Thiago Goncalves:** não entra.

**Renato Zannon:** nunca nunca pautamos nenhum tipo de unificação combank.

**Thiago Goncalves:** Acho que

**Renato Zannon:** O que a gente falou foi de compartilhamento a nível de comercial, no máximo.

**Eduardo Maçan:** Tá bom.

**Renato Zannon:** Então, ah, temos tal fornecedor, vamos compartilhar aqui. Tem tem algum tipo de desconto, só isso.

**Eduardo Maçan:** Mas nada de aproximação de infraestruturas, de trabalho, etc. Porque eu tinha entendido isso do Sérgio lá atrás e eu não sei o quanto isso tinha evoluído ou não.

**Renato Zannon:** Eh, eh, aproximação no sentido de longo prazo unificar as escolhas de soluções, mas não que um time gerenciaria os dois. í

**Aurelio Saraiva:** É,

**Eduardo Maçan:** Perfecto. Yeah.

**Aurelio Saraiva:** até até até porque pelo pelo ov o nível de distribuição do do NBank, né, o nível de reestrição deles é é assim é muito mais alto do que o nosso DSCD, sabe? Unificar meio que traria uma série de problemas pra gente, tá? E o que eu tenho também ouvido também bastante de unidificação, tá? é da gente usar a a a Endbank como SCD, ou seja, existe uma possibilidade da gente desligar esse CD, né, e passar a fazer todo o processo viab, porque eh eu tô, de certa forma, eu tô duplicando esforço aqui, tá?

  
  

### **00:47:58**

  

**Aurelio Saraiva:** A gente só tem CD por causa por causa de que a gente não tinha um banco no passado,

**Eduardo Maçan:** É por isso eh um um pouco da

**Aurelio Saraiva:** né?

**Thiago Goncalves:** Um ponto

**Eduardo Maçan:** minha da minha do meu questionamento sobre o bbank nisso tudo foi por conta dessa percepção também. Ja.

**Aurelio Saraiva:** Sim.

**Thiago Goncalves:** é,

**Aurelio Saraiva:** Eh,

**Thiago Goncalves:** mas esse é um bom ponto. M.

**Aurelio Saraiva:** o bom o o senhor que comentar que assim eh o eu tô fazendo levantamento, né, do das aplicações. Até mandei um documento ali pro Thiago já de tudo que a gente tem que deixar na SCD e tudo que a gente pode tirar, tá? Então eu tô meio que tentando, tô tentando mapear ali o que que tem dependência com SR, de fato, independência com RTM, coisas assim, né, que são regulatórios e de certa forma eu tenho que manter lá e versus o que eu deveria estar mantendo para fora, tá? E aí isso vai gerar um documento, vai gerar insumo pra gente analisar, tá? Eh, o que fica, o que não, o que sai, tá?

  
  

### **00:48:51**

  

**Thiago Goncalves:** É esse poderia ser.

**Aurelio Saraiva:** Mas a princípio mas a princípio umas 10 aplicações só eh que sairia de lá, tá?

**Thiago Goncalves:** Ah,

**Aurelio Saraiva:** Parece que daria para reduzir mais, mas tem bastante dependência ainda.

**Thiago Goncalves:** ah, é. Ah,

**Aurelio Saraiva:** Tem tem BTG,

**Thiago Goncalves:** achei que fera mais coisa.

**Aurelio Saraiva:** BTG parte do RP, eh tem muita coisa relacionada à rede RTM. Então, eh, tem esses maranhado aí que essas aplicações não dá para sair lá.

**Thiago Goncalves:** Uhum. Boa. Não, beleza. Mas acho que pelo menos a gente conseguiu uma definição clara aqui. Eu acho que o mais difícil vai ser a gente entender no nível de dados mesmo com eles. Dados, eu falo, tem no mapeamento das aplicações que você tá fazendo aí também é mais simples para eles conseguirem trazer esse tipo de de informação pra gente.

**Aurelio Saraiva:** É,

**Thiago Goncalves:** Mas

**Aurelio Saraiva:** eu acho que tem que olhar também eh assim dentro da dentro dessas aplicações, sabe? O que que hoje existe demanda de dados, sabe? Porque assim, eu tenho umas aplicações lá, como por exemplo, uma aplicação que é só de transação ou eh débitos, né, da das transações, a gente faz alguma coisa com isso, beleza, eu tenho relatório lá, mas assim, talvez eu não preciso consumir essa informação, isso é uma informação transacional lá, né?

  
  

### **00:50:06**

  

**Aurelio Saraiva:** Então, eh, tem que ver de fato o que que realmente são informações de SCD que a gente deveria estar consumindo, sabe? E às vezes a gente tá são duas, três aplicações só.

**Thiago Goncalves:** Sì.

**Renato Zannon:** É, acho que nesse ponto tem aquele os famosos metadabases da SCD, né, também. E às vezes a gente vai automaticamente pensando, ah, isso aqui tem que ir pro pipeline de dados normal, mas cara, às vezes é algo que tá sendo usado transacionalmente, né? Tipo, ao invés de ser um relatório, né, analítico que não tá construído, na verdade é uma funcionalidade da aplicação que não tá construída.

**Thiago Goncalves:** Tá,

**Aurelio Saraiva:** Kom.

**Thiago Goncalves:** no metabase tem bastante isso lá, na verdade. Eh, mas é isso. Eu acho que o ponto o ponto relevante que é aquela discussão de como deveria ser a infra, a organização de contas e afins. Acho que a gente chegou numa conclusão hoje de como de como vai ser. O pessoal vai até mandar naquele canal que a gente tá um resumo da discussão com o que foi com o que foi definido. Aí vocês depois deminha lá se tiver algum ponto que vocês acham que tão tá fora, vocês eh questiona lá o pessoal pra gente entender se é a melhor decisão de fato. Mas acho que sim. O pessoal conseguiu chegar num consenso bom ali no no meio do caminho, tá? E e aí fica emerto aberto essa discussão do que deve estar ou não lá dentro da da SCD, que aí é a discussão ali com legal, mas a gente matou aquela ideia de que p\*\*\*, a gente não vai precisar dar CD, será? Será que a gente consegue unificar tudo e afim? Isso não vai acontecer. A gente vai precisar ter uma uma parte pequena ali. Beleza? Fechou?

**Aurelio Saraiva:** Fechou.

**Renato Zannon:** Boa. Você tem 5 minutos para outro assunto rapidinho?

**Thiago Goncalves:** Tem, tem sim.

**Aurelio Saraiva:** gente.

**Thiago Goncalves:** Só um minutinho, perdão. Deixa eu só deixa eu avisar aqui só o

**Renato Zannon:** Ah.

**Thiago Goncalves:** Qual é?

  
  

### **A transcrição foi encerrada após 00:52:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
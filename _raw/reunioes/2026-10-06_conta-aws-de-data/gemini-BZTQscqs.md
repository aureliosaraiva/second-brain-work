# **ð Observações**  

 out. 6, 2026

## **Conta AWS de Data**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com) [Daniely Luz Santos](mailto:daniely.santos@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com) [Katia Nakamura](mailto:katia.nakamura@creditas.com) [Paulo Haddad](mailto:paulo.filho@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Joao Victor Rodrigues](mailto:zup.jrodrigues@creditas.com) [Eduardo Lemons Francisco](mailto:impulso.efrancisco@creditas.com) [Paola Oliveira Mota](mailto:paola.mota@creditas.com) [~~Fabricio D'Morison Da Silva Marinho~~](mailto:fabricio.marinho@creditas.com)

Anexos [Conta AWS de Data](https://calendar.google.com/calendar/event?eid=MmFhMGwyMWVnNzViazZyMDI4NHV0ZjR0cjYgYWxleGFuZHJlLmtlbGxlckBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?usp=drive_web&tab=t.qv35ayyl1er6) 

  
  

### **Resumo**

Reestruturação arquitetural debateu migração em ondas e consolidação tecnológica com Databricks e Kubernetes dedicado  
  
**Migração em Ondas**  
Estratégia de migração em ondas prioriza metas claras e desativação imediata do legado. Arquitetura fragmentada gera sobrecarga cognitiva excessiva.  
  
**Planejamento Arquitetural**  
Plano de 2 anos visa reestruturar operações de engenharia substituindo Redshift. Cluster Kubernetes dedicado garante autonomia operacional aos dados.  
  
**Desafios Operacionais**  
Gargalos práticos no uso do núcleo geram atrasos recorrentes nos projetos. Alinhamento regulatório com jurídico pende definições finais.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Adiamento da definição do ambiente de dados** A decisão sobre a escolha das contas e o local definitivo para a infraestrutura do novo ambiente de dados foi adiada até a realização da conversa com a diretoria jurídica sobre restrições regulatórias.

  
  

### **Próximas etapas**

  - \[Alexandre Keller Albalustro, Paulo Haddad\] Compartilhar Proposta Arquitetura: Compartilhar com o grupo a proposta de arquitetura futura para validar os próximos passos e definir a estrutura de contas e o uso de Kubernetes.
  - \[Eduardo Lemons Francisco\] Documentar Restrições no CLIditas: Documentar e apresentar as restrições atuais encontradas no Nucleon / CLIditas para embasar a decisão técnica sobre a nova infraestrutura.
  - \[A equipe\] Definir Direcional: Consolidar a discussão e levar para o Thiago para obter um direcional estratégico sobre os próximos passos.
  - \[Alexandre Keller Albalustro, Aurelio Saraiva\] Mapear Data Science: Mapear os casos de uso de Data Science e Machine Learning na nova arquitetura para avaliar a viabilidade de migração para o Databricks.
  - \[O grupo\] Feedback documentos: Analisar a lista de documentos disponibilizada, incluindo o desenho da arquitetura e as DRs. Enviar feedbacks e apontar necessidades específicas de melhoria.
  - \[Paulo Haddad\] Compartilhar documentos: Publicar os documentos de arquitetura e as DRs mencionadas no canal da equipe. O objetivo é garantir que todos tenham acesso ao material para consulta e análise.
  - \[Aurelio Saraiva, Alexandre Keller Albalustro\] Reunir jurídico: Realizar reunião com a responsável pelo setor jurídico para compreender as restrições regulatórias vigentes. Utilizar o input obtido para definir a infraestrutura de dados adequada.

  
  

### **Detalhes**

  - **Estratégia de Migração em Ondas**: Alexandre Keller Albalustro discutiu a necessidade de realizar a migração em ondas com metas claras para evitar que elementos antigos fiquem para trás sem uso, inspirando-se no modelo de migração adotado pela Nubank ao sair do GCP. Alexandre Keller Albalustro enfatizou que o ambiente legado deve ser desativado imediatamente após a migração para obrigar a transição completa dos usuários.
  - **Complexidade Operacional e Arquitetural do Ambiente de Dados**: Alexandre Keller Albalustro apontou os desafios operacionais decorrentes de decisões históricas sobre Data Lake e Data Warehousing, que resultaram em uma arquitetura fragmentada com múltiplas contas cruzadas (staging e produção para Fintech e SCD) e instâncias dispersas como o Metabase rodando em SCD Prod ([00:01:18](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.312a1v80xo7m)). Essa dispersão gera sobrecarga cognitiva excessiva para os times de dados e de fundação, justificando a definição de uma nova direção de longo prazo com o Databricks para os próximos 10 a 12 anos ([00:03:55](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.tickdwhs3omg)).
  - **Proposta de Requisitos e Redução de Complexidade**: Paulo Haddad e Alexandre Keller Albalustro debateram a lista de requisitos publicada no canal para organizar a arquitetura espalhada, reduzir contas cruzadas e regiões, ajustar acessos IAM complexos e limitar os grupos de engenharia de dados a no máximo quatro níveis operacionais ([00:06:22](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.tobix4lxcn8f)). Paulo Haddad destacou que o plano de dois a três anos exige centralizar as operações utilizando Terraform e governança de InfoSec, isolando cargas computacionais pesadas fora das aplicações de produção padrão ([00:08:47](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.rsmxf3qoyri9)).
  - **Necessidade de Comprometimento com a Nova Arquitetura**: Alexandre Keller Albalustro ponderou que a criação de um ambiente novo no curto prazo pode aumentar a complexidade inicial, exigindo um compromisso firme da equipe para suportar essa fricção e atacar a complexidade em vez de fugir dela, como ocorreu anteriormente com o SCD Data ([00:11:19](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.n4thxjmuqks5)). A proliferação de personas com acesso de administrador na conta Bem Fácil foi apontada por Alexandre Keller Albalustro como fator que contribuiu para a dificuldade de governança, levantando a necessidade de definir o escopo abrangido pela plataforma de dados ([00:13:24](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.pa3z0vqpbd8r)).
  - **Alinhamento sobre Workloads e Descomissionamento de Legados**: Alexandre Keller Albalustro e Felipe Dias debateram a necessidade de compartilhar o mapa arquitetônico para alinhar a desativação de ferramentas legadas, como o Metabase, que será desidratado e encerrado em conjunto com a adoção do Databricks ([00:15:56](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.4ckxxpvuu10g)). Felipe Dias argumentou que cargas de trabalho de machine learning e ciência de dados na conta Bem Fácil representam problemas menores, e que a dependência cross-account ocorre principalmente devido à localização dos dados no Redshift ([00:17:55](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.uwcd0g7d6ypj)).
  - **Roadmap de Reestruturação da Engenharia de Dados**: Paulo Haddad apresentou o planejamento de dois anos para reestruturar cerca de 90% das operações de engenharia de dados da Creditas, adotando uma abordagem de "terra arrasada" que reconstrói todo o fluxo desde a chegada dos dados no S3 até a camada medalhão, substituindo Redshift, Metabase e Open Metadata ([00:20:21](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.h08eb9xjg15t)). Paulo Haddad reconheceu que a complexidade será alta, mas reiterou a intenção de revisar toda a regulação e organização interna dos times de engenharia ([00:22:58](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.oioxva5x2114)).
  - **Uso de Kubernetes Dedicado versus Núcleo**: Alexandre Keller Albalustro avaliou que o ecossistema de dados não precisa necessariamente utilizar o "núcleo" de aplicações transacionais, sugerindo a criação de um cluster Kubernetes (EKS) dedicado para dados com forte restrição macro (sem IPs públicos ou comunicação com contas produtivas) e alta autonomia interna ([00:26:29](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.yje2kt4b57c5)). Felipe Dias e Paulo Haddad concordaram com a definição de barreiras macro e restrições de segurança estruturadas em conjunto com a equipe de fundação ([00:28:24](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.gro2lfh8ugpr)).
  - **Revisão de Decisões Periféricas e Escopo de Dados**: Alexandre Keller Albalustro destacou que a definição de barreiras aumentará a complexidade a curto prazo, mas servirá como propósito para um novo conjunto de contas, permitindo revisar decisões como o uso de contas na região de Ohio para o Data Lake e backups em contas separadas. Alexandre Keller Albalustro ressaltou que a camada analítica principal substituirá o Redshift pelo Databricks, além de readequar o Airflow e abranger workloads de ciência de dados para permitir o descomissionamento total do Redshift ([00:30:32](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.tpywpmi5cxi6)).
  - **Abordagem Pragmática sobre a Utilização do Núcleo**: Aurélio Saraiva sugeriu uma linha mais pragmática, partindo da premissa de que os dados deveriam residir na estrutura interna existente (Creditas Fintech e Creditas SCD) e mapear exatamente quais restrições técnicas impedem o uso do núcleo, em vez de excluí-lo de imediato ([00:33:28](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.gp7d8e2f945e)). Paulo Haddad esclareceu que o objetivo não é obter acesso administrativo total às contas, mas sim dispor de um Kubernetes que permita instalar ferramentas de mercado sem os bloqueios rígidos aplicados pelo núcleo ([00:35:14](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.hjb6krr09zle)).
  - **Compartilhamento da Proposta de Arquitetura Futura**: Alexandre Keller Albalustro propôs compartilhar com o grupo a proposta de arquitetura de futuro elaborada nos últimos dois meses, visando esclarecer o destino de workloads de ciência de dados, feature stores e modelos preditivos ([00:37:42](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.kmvip877sz8j)). Alexandre Keller Albalustro indicou que a apresentação da proposta ajudará a validar se faz sentido financeiro trazer cargas de machine learning para o Databricks ([00:40:40](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.s2mrk8tj1cdr)).
  - **Próximos Passos e Dependência Regulatória com o Jurídico**: Paulo Haddad listou os próximos passos, incluindo feedbacks sobre a lista de necessidades, o compartilhamento do desenho da arquitetura futura e o uso de um documento rascunho para tratar do reverso ETL e cortar a conexão com o Redshift ([00:41:29](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.4o1ufbwllnxm)). Aurélio Saraiva ponderou que a decisão sobre a localização das contas de dados não pode ser tomada imediatamente, pois depende de uma reunião com a liderança jurídica (Camila) para esclarecer restrições regulatórias aplicáveis à SCD ([00:43:57](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.ra3wbbav708v)).
  - **Debate sobre Tradução de Formatos e Restrições do Núcleo**: Aurélio Saraiva defendeu que forçar a utilização do núcleo incentiva o aprimoramento da ferramenta principal em vez de buscar soluções isoladas, enquanto Alexandre Keller Albalustro argumentou que a tradução de formatos exigida pelo núcleo (como stateful sets convertidos em deployments) transfere um ônus excessivo para a plataforma de dados ([00:47:35](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.67evp387xqw2)). Paulo Haddad resumiu que a estratégia proposta por Aurélio Saraiva utiliza uma validação por contradição, embora preveja que as restrições do núcleo provavelmente levarão à conclusão pela necessidade de um ambiente vanilla ([00:53:02](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.jgak701vzmwn)).
  - **Relato de Gargalos Práticos no Uso do Núcleo**: Eduardo Lemons Francisco relatou os gargalos práticos enfrentados desde janeiro ao tentar ajustar componentes do Airflow aos moldes do núcleo de fundação, citando dificuldades com stateful sets, ausência de roles específicas e gestão de arquivos YAML gerados com segredos ([00:54:01](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.j1m3jxkmpf7j)). Eduardo Lemons Francisco concordou com a necessidade de alinhar-se à estrutura existente sempre que possível, mas destacou que cada etapa esbarra em limitações que exigem soluções de contorno complexas ([00:57:05](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.ce2mwd7uhddg)).
  - **Atrasos e Desafios Técnicos no Desenvolvimento de Projetos**: Eduardo Lemons Francisco pontuou que os projetos sofrem atrasos desde janeiro porque a adaptação à realidade existente esbarra em problemas de documentação, cenários não previstos, defasagem de conhecimento sobre a infraestrutura e descobertas feitas apenas durante a execução, transformando estimativas de uma semana em um mês. Paulo Haddad acrescentou que os trabalhos começaram com testes no Airflow da AWS, mas diante da constatação de que a ferramenta não atenderia às demandas, a equipe optou por retornar e estruturar a solução no núcleon ([00:58:06](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.z97gvh931aul)).
  - **Encerramento da Reunião e Compartilhamento de Documentos**: Alexandre Keller Albalustro avisou sobre a necessidade de encerrar a reunião devido a outro compromisso, ao que Aurelio Saraiva confirmou que o próximo encontro aconteceria no mesmo local. Por fim, Alexandre Keller Albalustro combinou o envio de documentos para que Cátia compartilhasse o material com os demais participantes ([00:58:06](https://docs.google.com/document/d/1iKRqEigmq672i9KZtL-Ea9-YPPIwGzm2Kl7BZTQscqs/edit?ouid=108913238464406425154#heading=h.z97gvh931aul)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=IxEsznjvDpO52vOw7KCODxISOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 6, 2026

## **Conta AWS de Data - Transcrição**

### **00:00:00**

### **  
****00:01:18**

  

**Alexandre Keller Albalustro:** Bom,

**Aurelio Saraiva:** Vai lá,

**Alexandre Keller Albalustro:** pessoal, obrigado aí quem tá aí no online, eh, pessoal aqui que também chegou. Vamos começar nosso a nossa conversa, tá? O Thiago, ele falou que ia participar às 10 horas, né, das 10 às 11, mas não sei, tá? Agora até mandei mensagem para ele seria participar, mas a gente pode começar aqui. Aí depois ele é só eh eu não sei se a gente vai convergir aqui já para uma decisão ou não, mas de qualquer forma depois o Thiago pediu pra gente fazer um consolidado com ele, né? Então dependendo do que a gente discutir aqui, depois a gente levar para pro Thiago para enfim pegar um direcional com ele sobre sobre os próximos passos. Então, eh, bom, Rafa, quer puxar isso sobre o os pontos aí que você levantou e a gente o Paulo também tem aqui uns os nossos pontos e a gente poder começar o debate. Pô, eh, pô, acho que o primeiro ponto, eh, a gente convive com decisões em relação a Data Lake e Day Oare Housing, que são antecedentes a todo mundo que tá aqui.

  
  

### **00:02:24**

  

**Alexandre Keller Albalustro:** Eh, ao longo do caminho, bom, menos ao longo do caminho a gente essencialmente tentou fazer algumas eh algumas adaptações, algumas mudanças ou se adequar a a direções que a empresa tomou. Então, pô, a camada transacional agora tem setes de contas e uma forma de operar específica. Eu tô falando de críticas pro de núcleo, acredito. Eh, e aí novos workloads que pareciam transacional dentro da camada surgir

**Aurelio Saraiva:** Começar eh com isso

**Alexandre Keller Albalustro:** nesses isso.

**Paulo Haddad:** Sì.

**Alexandre Keller Albalustro:** A gente com o tempo percebeu eh dificuldade eh operacional do time por conta do nível de controle, restrição de acesso e etc, que a gente tem dentro dos ambientes transacionais. E aí a gente começou um novo ambiente eh transacional dedicado pro time de data plataforma, que é sobre de dados. Eh, e aí eu tô falando de SCD data staging e datap e as suas próprias instalações do núcleo. Eh, só que nesse momento a gente tá num estágio eh e aí comecendo o relógio de uma nova ferramenta que é a gente tem a conta bem fácil, a conta de staing, a conta de Prod, a conta de staging da Fintec, a conta de Prod da Fintec, um metabase que tá rodando em SCD Prodo, que é uma sexta região.

  
  

### **00:03:55**

  

**Alexandre Keller Albalustro:** eh numa mesma ponta e eu com certeza tô esquecendo de algum outro setup. Então a quantidade de cross account, de cross environment, de cross que a gente conseguir imaginar é essencialmente, enfim, carga cognitiva demais para qualquer pessoa que tá aqui eh conseguir lidar. Então acho que o o grande ponto de partida para essa conversa eh isso traz desafios operacionais pro time de dados, isso traz desafios operacionais pro time de foundation. E agora que a gente tá começando eh essencialmente uma história nova eh com Leira Brit e a gente pretende e que felizmente ferramentas de dados, escolhas relacionadas a dados têm uma vida longínqua. A gente tá 10, 12 anos com R Shift. Eh, então a gente espera que o Dera Bricks também tenha uma vida longinha. Eh, acho a gente tem uma grande oportunidade de setar a direção de onde a gente gostaria de eh como a gente gostaria de operar, eh, de quais formas e com qual overhead operacional pelos próximos 10, 12 anos. Então, acho que essencialmente esse é o esse é o plano de fundo inicial ou motivo pelo qual a gente eh tinha sugerido essa conversa.

  
  

### **00:05:03**

  

**Alexandre Keller Albalustro:** Perfeito. Ah, e aí acho que trazendo trazendo, eu tinha material para compartilhar, mas aí eu percebi que eu esqueci de deixar noite carregando a noite, agora ele não tá completamente descarregado. É, mas daí acho que essencialmente o Haddade o Lemos tinha tinham comentado, eu não sei se vocês já exploraram isso, eh, que tem muito que não, que eles tinham algumas restrições ou enfim eh eh preferências, insites, etc., para trazer em relação ao setup de contas sugerido pra estrutura do archiv. Então, acho que talvez eh começar pela perspectiva de data plataformas seja um bom tom para Acho que é uma boa deixa, Paulo. É, o Paulo, ele ele, não sei se chegou a ver, Rafa Rafa a proposta ali, na verdade, um conjunto ali de requisitos.

**Aurelio Saraiva:** О. Yeah.

**Alexandre Keller Albalustro:** desejos. Eh, enfim, enfim, acho que talvez seja mais uma lista mesmo que ele passou ali no canal. Não sei se chegou a dar uma olhada, mas a gente pode trazer isso, né, Paulo, pelo menos assim, a qual que seria a a os os o melhor caminho pra gente aqui e acho que trazer para vocês e ver se a gente consegue caminhar nessa nessa nesse nessa nessa direção.

  
  

### **00:06:22**

  

**Paulo Haddad:** Eh, bom dia a todo mundo. Aqui a Via Cátia ali já o Alex também ali no fundo. Bom dia. O Rafa não tô vendo, mas tá tudo bem. Tá tudo bem. E a é bem o que o Rafa falou, ele percebeu. Eh, essa é eu acho que é a principal é o principal ponto, assim, essa dor eu acho que ele também começou a sentir eh carga cognitiva com relação à à arquitetura. a arquitetura tá espalhada, tá desorganizada e a gente queria uma forma de organizar, aproveitando no momento do data bricks, eh, ver o que que a gente faz, se a gente usa alguma coisa que já existe, se a gente cria uma nova. Eh, a lista eu publiquei no canal, eu não sei se vale a pena listar tudo aqui, eu posso falar por cima porque tempo é curto. Eu queria tentar eh avançar o máximo possível no assunto e deixar as coisas rolarem assim que eh se for o caso, no melhor com a melhor maior quantidade de coisas possível para que a gente consiga assim que chegar em alguma coisa, se for o caso.

  
  

### **00:07:32**

  

**Paulo Haddad:** É, e mas o Rafa reduziu bem a lista. É cross account, Cross Region, é IAM, tem muito acesso IAM estranho, esquisito. Você pega a Tamires lá, ela também sofre um pouco dessa carga cognitiva. Tem três, 4, 5, seis, eh, grupos de data engineering. Eu acho que só precisava ter no máximo quatro, se a gente quiser usar assim, máximo quatro. Tô colocando aqui como visão de leigo, eh, usuário normal, usuário staff, sabe? Um super usuário, entre aspas, né? A gente pode discutir o que que é isso. Eh, então eu acho que essa limpeza que a gente pode proporcionar pros próximos anos vai depender de acordo com com que a bolá que a gente pode sair de tipo se vai usar um SD data ou se vai trazer uma nova. Eu acho que independente do que for, a gente tem que bater o martelo e falar: "A gente vai para esse lugar e daí desse lugar a gente fecha todos os outros, os outros eh como a gente tem feito em data platform nesses 2 anos e meio que eu tô aqui. Eh, eventualmente a gente fala: "Vamos parar de fazer tal coisa, a gente vai para esse outro lugar, vamos começar a migrar as coisas para lá".

  
  

### **00:08:47**

  

**Paulo Haddad:** Tem várias coisas que a gente já eh uma uma coisa que o pessoal que tá tá aqui agora não pegou essa primeira metade da conversa entre as 9 e as He. é que a gente a gente não tem não publicou o roadmap. A gente pode falar de roadmap dos próximos dois tr anos. Eu eu chuto que tem trabalho para estudo. Eh, e vai ser justamente de concentrar as coisas em outro lugar, eh, migrando partes da nossa STEC para alguma outra ferramenta ou para alguma lógica diferente ou ou para uma região nova que já é mais bem controlada do que já as legadas. Então, tudo que a gente quer fazer é com base em Terraform, eh com segurança governada por por Infossec, eh o clustster de de núcleo que a gente quer usar. E a nossa expectativa era de até tirar coisas da AWS, jogar no núcleo apartado do da de fintech, que não é o de produção, sabe? Eu falo fintec, eu troco com produção também, eh, que é uma outra confusão. Ah, não, a gente não quer rodar as mesmas coisas onde tá rodando, sei lá, uma aplicação ali.

  
  

### **00:10:06**

  

**Paulo Haddad:** A gente quer, a gente sabe que a gente consome muita carga computacional e precisa ter um lugar apartado. Então, eh, definir essas ter esse monte de probleminhas curtos que a gente, né, curtos, né, eh, a gente consegue reduzir em, sei lá, uma linha, um parágrafo, mas que é um impecílio aqui, por exemplo, eh, o eduk tá aqui, eh, ele tá trabalhando no airflow, no núcleo novo há muito tempo, já vai fazer o quê? 4 meses, 5 meses, é uma coisa assim. E dentro desse núcleo novo que a gente tem apartado, ainda assim a gente sofre com algumas eh algumas travas que não é culpa de ninguém, tá? Eh, por construção, tá assim, de repente vocês pegaram uma coisa, aplicaram do jeito a receita antiga no novo, só que também não serve pra gente. A gente precisa ter um essas outras questões que eu também coloquei no papel, que é essa liberdade extra de poder usar um um Kubernets um pouco mais livre para as nossas necessidades. Eh, e aí eu posso, se precisar entrar nesse detalhe, a gente consegue ir aos poucos.

  
  

### **00:11:19**

  

**Paulo Haddad:** a gente tem o Alex aqui que tá também eh dentro do contexto. Então, tem tem esses dois assuntos que eu acho que eles se tocam em algum momento,

**Alexandre Keller Albalustro:** Eu

**Paulo Haddad:** mas eh um depende do outro, claro, mas eh eu acho que se a gente pudesse tratar desse pacote ia ser uma coisa eh boa pra gente em deita nos próximos três, qu seis os quantidade de anos que a gente vê pela frente aí, que nem o Rafa falou.

**Alexandre Keller Albalustro:** não tô bom, tá, pessoal? Só assim, eu não vou discordar do que você disse. Se Paulo. Eh, mas eu acho que eu queria fazer o highlight de um ponto aqui pra gente pra gente concordar nesse processo, tá? A gente ter um ambiente novo no curto prazo aumenta e piora esses problemas,

**Paulo Haddad:** Concordo.

**Alexandre Keller Albalustro:** tá?

**Paulo Haddad:** E deixa eu só fazer um parênteses que eu não falei. Eh, a lista tem o objetivo de mostrar problemas, eh, não trazer as soluções, tá?

**Alexandre Keller Albalustro:** He.

  
  

### **00:12:21**

  

**Paulo Haddad:** Eu o nosso desejo é tipo, ah, parece que conta nova facilita, mas eu entendo totalmente, sabe? Tipo, fica tranquilo nesse ponto. Se a gente puder pelo menos e consertar o que já existe hoje, se é que vai ser em SD e se é que vai ser em outra outra região, porque SCD, regulação, não sei, eh, a gente pode definir também, mas ah, se a gente conseguir atacar cada um, alguns daqueles problemas lá da lista, vai ser muito bom já.

**Alexandre Keller Albalustro:** Pô,

**Paulo Haddad:** Valeu,

**Alexandre Keller Albalustro:** não é que eu eu queria enfizar esse ponto não para de novo, não para discordar de você, mas porque se a gente for para esse caminho, e eu acho que é o caminho certo, tá? Mas se a gente for para esse caminho, a gente tem que ter um comite. Eh, porque no passado, eh, a gente comprou essa complexidade adicional com essa CD data, eh, mas não fizemos o commit da solução. Então, o estágio que a gente tá agora é estritamente pior, porque a gente tá com mais complexidade, só que não temos a solução arrumada.

  
  

### **00:13:24**

  

**Alexandre Keller Albalustro:** Então, se a gente vai para esse caminho, a gente tem que ter o comite de que, cara, vai ser assim e a gente vai morder os dentes e a gente vai atacar a complexidade de cara agora ao invés de tentar fugir, sabe? e vai comprar essa complexidade adicional no curto prazo para no longo prazo ter mais simplificação. Eh, acho, enfim, de gravidade com essa questão do ter claro aumento de estudo de carga cognitiva no curto prazo. Eh, uma outra uma outra coisa que eu ia comentar, eu acho que eh vai de encontro a a enfim, a ideia de comit em torno de uma nova arquitetura. Eh, essencialmente, um dos critérios que contribuiu com a dificuldade que a gente teve na ela bancar para ser data foi o fato de que a gente tem múltiplas personas atualmente dentro da conta bem fácil com acesso administrador, porque precisa, enfim, eh, em detrimento do do fluxo de trabalho, eh,

**Aurelio Saraiva:** E para além de Так.

**Alexandre Keller Albalustro:** que plataforma acabaram estendendo o ambiente que a gente tem dentro da dentro da da bem fácil.

  
  

### **00:14:37**

  

**Alexandre Keller Albalustro:** Então, a gente tem workload machine learning lá, por exemplo, a gente tem workload science, eh a própria parte da feature store tá dentro da conta bem fácil. Então, eh, acho que, eh, um outro um outro ponto importante, eh, enfim, a gente eh analisar é, a gente tá tá falando de uma migração total de uma estrutura de dados de cinco contas e três regiões diferentes para um set de número finito de contas. Vamos gravar aqui, mas X de número finito de contas. Ou a gente tá falando inclusivamente eh de servidos servidos providos por data plataforma. Acho que se for o segundo caso, eh, eu vejo, eh, e aí, enfim, corroborando com anão, eh, eu vejo daqui dois anos a gente tendo matado parte da carga cognitiva paraa data plataforma, mas ainda tendo conseguido desligar completamente ridhes, metabases e eh afins que a gente tem no momento, porque eles também eh eles também não,

**Aurelio Saraiva:** Eu

**Alexandre Keller Albalustro:** eh, eles fazem parte de outras personas dentro do time de dados que atendem outros times e que Não, não necessariamente participando desse

  
  

### **00:15:56**

  

**Aurelio Saraiva:** acho que a gente tinha que ter um mapa pra gente conseguir

**Alexandre Keller Albalustro:** e uma coisa que a gente tava falando antes, que eu acho que para cá, que é a gente agora depois de, eu vou falar mais de um mês porque eu fé, então imagino que a galera continuou, mas o pessoal passou muito tempo gastando energia e discussão de qual é a nossa nova arquitetura, para onde a gente quer ir. E aí eu acho que um é a gente precisa compartilhar com vocês para receber críticas também, mas para vocês saberem para onde a gente tá indo, que é o povo a gente nessa,

**Aurelio Saraiva:** Não vai focar.

**Alexandre Keller Albalustro:** vou falar aqui o exemplo metabase porque ele vai morrer, então eu não vou, a minha decisão sobre ele é matar ele com datab, vamos dizer assim, eu não migro ele e eu só mato ele, desidrato ele, inscreve. Acho que a gente tinha que ter o mapa de tudo que a gente tá falando e o que que a gente vai focar para conseguir todo mundo acordar assim. Falta um uma zona cinzenta, né?

  
  

### **00:16:58**

  

**Alexandre Keller Albalustro:** Tipo, ah, porque para mim sentido a gente mexer,

**Aurelio Saraiva:** Como

**Alexandre Keller Albalustro:** cá e garantir que eu vou fazer o que o chegou aqui na gente já, que é não vai manter legado. Então, como que a gente vai manter isso e como que a gente prova para vocês que a gente vai conseguir fazer, né? Acho que gente também é vez aqui, gente. Eh, cara, eu acho que não é vocês provarem que vocês vão conseguir fazer. Eu acho que é essencialmente a gente eh conseguir apoiar vocês nessa convergência, porque, pô, acho que tem uma estratégia alinhada ajuda a gente dentro de casa direcionar o time, ajuda a gente de forma mais até a se reservar capace para conseguir. A gente tava falando sobre isso, né, que é isso, trabalho em conjunto, como a gente vai para pros planejamentos de cada quarto e saber o que a gente, como fete tem que entregar, mas também o que é um um compromisso de entrega de outras áreas que dá para ser simplesmente deita sem não ter o nosso compromisso.

  
  

### **00:17:55**

  

**Alexandre Keller Albalustro:** também segurar. OK.

**Felipe Dias:** Oi. Eh, tá com delay aqui. Eh, eu quero comentar sobre o que o Rafa falou. Eh, o que é relacionado a machine learning e data science é o menor dos problemas, tá? Que tá ali na na bank fácil. Eh, inclusive até a própria a fitoplet ela ela consegue operar nas duas contas, né? Eh, ali, por exemplo, o pessoal de Auto utiliza o server que tá na FTEC, por exemplo, tá? Eh, e a dependência que tem ali com no cross account é muito mais por conta do RIP. É onde tá o dado, entendeu? Ficou tirando dado de lá porque tá lá. Eh, eu fiz um ali pro Aurélio também de contas ali exclusivo para Ellete. Eu acho que dá pra gente estender para engenharia de dados como todas pescando a qual aplicação, qual conta que tá, qual região que tá, eh, para todo mundo ter essa visibilidade, tá? Mas eu tentaria segregar só a discussão em relação a número de contas e

**Aurelio Saraiva:** Ja.

  
  

### **00:19:05**

  

**Aurelio Saraiva:** Yeah.

**Felipe Dias:** data bricks, por mais que sejam assuntos relacionados assim, tá? Eh, eu tinha até comentado antes de vocês chegarem eh, que a gente precisa de um, eh, de uma informação ali de L também, do que que a gente tem deatório por essa divisão de contas, porque dependendo do que vier ali a gente obrigado a a ter uma conta ali específico para dados ou não, eu não sei, tá? essa conversa vai ter mais tarde. E e aí outra coisa também, Zelão, que eu comentei ali antes de vocês chegarem, é que pra gente tentar expressão, o que que são essas limitações que a galera tem tido nesse fluxo, por exemplo, do workflow ali, eh, tem muita coisa que não tem tem a ver com a licitação que tá construída ali no Nicitas e não necessariamente com travas que foundation com, entendeu? Então, tipo, é mais pra gente tentar separar essas coisas para te ir numa direção que talvez não seja a melhor.

**Paulo Haddad:** Eh, eu tava olhando aqui vendo se se tinha algum desenho pra a gente mostrar que pudesse ajudar no na compreensão.

  
  

### **00:20:21**

  

**Paulo Haddad:** Aqui a gente tem dois desenhos que o Leandro fez no primeiro semestre, mas eu não sei até que ponto eles vão ajudar na discussão. Eh, resumindo, eu acho que a gente pode colocar que a gente como time de dados em geral, principalmente a gente de plataforma, a gente eh o que a gente vai fazer eh basicamente recomeçar do zero, terra arrasada, como dizem. Ah, tirando a parte do da confluent, que é uma uma parte meio fixa e precisa ser a abordada a parte, todo o restante, todo o fluxo de dados a gente quer abordar nos próximos dois anos. Eh, desde a desde como o dado chega no S3 e como a gente processa o dado a partir dali, eh, disponibilização do dado, eh, a, que hoje é o headshift, eh, vai virar outra coisa. tem a data bricks, que é essa outra coisa, vai ter uma região, tem que ter um, quando eu falo região é um local adequado, né, que a gente não sabe se vai ser a conta, se vai ser onde, mas e aí conforme a gente vai a gente vai construir de trás para frente, né?

  
  

### **00:21:37**

  

**Paulo Haddad:** Eh, a gente vai primeiro fazer o data briaks, vai apagar as coisas relacionadas a ele, redesh, meta, eh, metabase, open metada, eh, o headshift e refazer toda essa estrutura de dados que são a a parte que os consumidores hoje da da Creditas usam e trabalham. Aí a gente vai começar a cascatear para trás. Eh, todas as fases que o dado tem, né, no nos processamentos tem um fluxo de vida, tem uma um conceito ali de que a gente chama de eh vai resumindo, né, camada medalhão, todas as fases que o dado vem desde quando sai do banco de dados e ele é trabalhado

**Alexandre Keller Albalustro:** เ

**Paulo Haddad:** a ponto de refinar pro que o usuário final vai precisar. Eh, isso envolve organização, envolveça, tudo mais, que também a gente já tá começando com data bricks. Então, por isso que o resto tem que acompanhar. É, e aí a gente vai propagar esse esse essa reestruturação para trás até o momento que a gente chegar lá atrás e falar assim: "Beleza, agora a gente vai ter o dado caindo no S3 no local adequado, tendo governança adequada do ponto de vista de usuário, governança adequada do ponto de vista físico legal de armazenamento, quanto tempo precisa para eh reter?

  
  

### **00:22:58**

  

**Alexandre Keller Albalustro:** He.

**Paulo Haddad:** Quanto tempo precisa para armazenar? Onde é que vai armazenar? Tudo certo. Eh, tem todos esses mini detalhes aí nesse caminho. E aí, ou seja, daqui muito tempo, que eu acho que é um um ano a dois, eu coloco, eu jogo dois anos, o Alerry, eu Mas eu acho que é tipo por aí, sabe? Eh, a gente vai ter a oportunidade de revisitar basicamente 90% de tudo que a gente faz em data platform. Então, do do tudo que a gente faz é o dado e a trabalhado data platform, desculpa, data engineering é como um todo. Eh, os outros 10% e que eh eu acho que não vão mudar tanto é um pouco desses conceitos que a gente vai alterar um pouco. Então, é mais abstração do que usar provisionamento de fato, sabe? Então, eh, eu, assim, eu entendo que pode ser difícil enxergar, mas a o impacto, o nível é é nesse nível, sabe, de tipo eh toda a regulação dentro dos times, toda a organização dentro dos times de data engineering, eh, vai ser eh revisitada nos próximos anos.

  
  

### **00:24:19**

  

**Paulo Haddad:** E aí a história é ah, concordo com o Zenon, tá? o pode ser complexo, eh, criar uma conta, a gente pode tentar ver, eu posso tentar trazer desenhos eh do que precisa ser revisto.

**Alexandre Keller Albalustro:** S

**Paulo Haddad:** E a gente se discutir isso de uma forma recorrente, que nem o Jeff falou. Ah, só que eu eu acho que assim para essa conversa nesse dia hoje vai ficar de vai ficar complicado. Eu não sei o que que eu posso trazer para vocês que vocês queiram saber eh de contexto. De repente o Edu comentar alguma coisa que ele tinha levantado a mão e baixou. Eh,

**Alexandre Keller Albalustro:** Tomou aqui.

**Paulo Haddad:** o que que Ah,

**Alexandre Keller Albalustro:** Tá só para usar aqui.

**Paulo Haddad:** desculpa,

**Alexandre Keller Albalustro:** Dois.

**Paulo Haddad:** agora que eu vi. É que eu não tô vendo, tá? Eh,

**Alexandre Keller Albalustro:** Não era

**Paulo Haddad:** deixa eu aumentar a tela de Aumentei a tela de você agora. Agora eu enxergo. Pode falar.

**Alexandre Keller Albalustro:** boa. Não. Eh, eu eu ia na verdade comentar algo que o que o F tinha mencionado antes, mas acho que liga com o seu ponto com reagir a você também, Paulo.

  
  

### **00:25:30**

  

**Alexandre Keller Albalustro:** Eh, pode ser que, por exemplo, os workos de machine learning não sejam um problema, eles têm que continuar quase exatamente como estão hoje. a gente tem que ter isso escrito e essa é uma decisão explícita. Ao invés de por default tudo que a gente não falou fica como está, sabe? Sen não há chance da gente deixar algo num rabicho muito alto. Então eu acho que a gente tem que ter muito claro esses cases diferentes que são providos pelos pela Trib. Eh, e qual que é a visão mundo novo deles, sabe? inclusive coisas aleatórias do tipo API do RIDESH sendo consumida por aplicação transacional. Tudo bem? Eh, o o Paulo já deu uma reagida ali, mas é prático, isso acontece. Então, o que que a gente vai fazer? A gente vai quebrar e falar se vira, eh, a pessoa vai consumir alguma coisa no bricks, vai ter uma outra equivalente, sabe? Acho que isso tem que ter muito claro assim, porque senão a chance de desses rabichos continuarem é muito grande.

  
  

### **00:26:29**

  

**Alexandre Keller Albalustro:** Eh, e até indo nessa linha eh de de arquitetura e tal, como é que eu leio a a forma da gente colaborar aqui, até pegando um pouco o gancho que vocês mencionaram de eventuais problemas com usar o núv e tal, eu não acho, e aí o Rafa pode me bater, mas eu não acho que a gente precisa necessariamente ter um núcleão para de data. mesmo que data use o Cubernetes como fonte de execução, tá? Porque minha leitura é o núcleo não é voltado para aplicação transacional, é para isso que ele é otimizado. E a gente tentar otimizar ele para todos os ecases pode acabar sendo complexo demais ou não valendo a pena. Então, cara, a gente ter um EKS que a gente que é usado para execução em data não me dói tanto se a gente ficar muito claro qual onda chip desse cluster, tá? E não precisa ser o núcleo em si. Mas para isso a gente tem que ter as construintes muito claras, tá? Então falando do do de orelha aqui, tá?

  
  

### **00:27:30**

  

**Alexandre Keller Albalustro:** Sei lá, a gente vai criar uma account nova aqui vai ter o EKS de data. Time de data vai ter, pô, alta liberdade lá dentro, só que a gente seta algumas constraints do tipo, cara, é impossível criar IP público dentro dessa conta. Essa conta não vai ter ping com conta produtiva. Essa conta vai se comunicar com isso, se aquilo e a ingestão funciona assim, assado. Sabe? Tem uma uma coisa mais macro em volta dessa conta que foi acordado e desenhado junto com foundation. E aí a gente determina aqui o ponto de autonomia que é p\*\*\*, aqui dentro time de data corre solto, sabe? Eh, eu acho que talvez tenha sido isso que faltou nas interações anteriores,

**Felipe Dias:** อือ

**Alexandre Keller Albalustro:** que é ou foram eh uma liberdade do tipo, cara, admin, faz o que tu quiser e daqui a pouco pode ter um API gate aí aberto para produção eh na

**Felipe Dias:** อือฮึอือ

**Alexandre Keller Albalustro:** internet. Eh,

**Felipe Dias:** Mm.

**Alexandre Keller Albalustro:** ou então restrição máxima do tipo, putz,

  
  

### **00:28:24**

  

**Felipe Dias:** Sì.

**Alexandre Keller Albalustro:** cara, você precisa da permissão XPTO, rapidinho, só terminar. Eh, eu preciso da permissão XPTO, então preciso pedir para alguém para eu conseguir testar esse projeto novo aqui, enfim, esse essa parada nova da WS. Então eu acho que a gente precisa achar um meiotermo em que talvez a gente consiga acordar no macro e as restrições da arquitetura e e os níveis de autonomia e aí depois não ficar criando essas dependências internas porque também pode acabar estendendo esse projeto mais ainda.

**Paulo Haddad:** Perfeito.

**Felipe Dias:** Bem, claro.

**Paulo Haddad:** Você falou de uma forma muito mais bonita do que eu falei.

**Felipe Dias:** Eh, esse é um consenso mesmo, não. E antes eh inicialmente a gente discutiu exatamente isso daí que você tá comentando com o Mateus, que tipo a gente quer ter essas restrições, até porque, tipo, a gente não tem conhecimento de muita coisa ali do do ponto de vista de segurança, de rede, etc.

**Alexandre Keller Albalustro:** Só era exatamente sobre isso que eu tava falando quando eu disse que a gente precisava eh um pouco melhores com personas.

  
  

### **00:29:22**

  

**Alexandre Keller Albalustro:** dentro de data plataforma, dentro de data engineering, eh, acho que, enfim, 100% alinhados em relação a esse tema, eh, para mim não é um problema a gente não usar o núcleo, tá tudo bem. Eh, enfim, acho que isso até simplifica bastante eh como a gente vai lidar com eh com necessidades específicas, porque ah, pegando um exemplo, eh, persistência dentro do núcleo, eh, de forma transacional, pra gente é um problemaço. Eh, cara, não faz sentido porque tem que se preocupar com backup, etc, etc, etc. Eh, são n grau de responsibilidade a mais. Agora, persistência de forma transitória no cluster de dados, cara, tranquilo, eh, a gente não precisa tratar com o mesmo rigor e etc,

**Aurelio Saraiva:** Yeah.

**Alexandre Keller Albalustro:** que a gente trata o o núcleo e muito menos exigir uso do Crigitas ou não usar o Helm, por exemplo, que é algo que, enfim, eh, é como a maioria dos provedores que a gente usa em dentro da plataforma chipa atualmente. Eh, não vejo isso como um problema. Eh, e enfim, talvez eh trazendo opiniões um pouco mais fortes.

  
  

### **00:30:32**

  

**Alexandre Keller Albalustro:** Eh, acho que eu isso, essa definição de barreira que você comentou, Zaramba, por mais que vá aumentar complexidade no curto prazo, me parece uma excelente definição, propósito para um novo set de contas. Sim. Eh, e aí acho que até para revisitar decisões como p\*\*\* a gente usa a mesma conta na região de Ohio, como região de BAP pro Data Lake. Só que hoje em Fosseg caminho numa numa direção junto com Foundation em que o backup é feito em uma conta separada, eh, e a gente tem regiões primárias e secundárias já definidas. Então, acho que é um excelente momento também pra gente visitar esse tipo de de tema eh periférico, a escolha da ponta, aos orculos que a gente tá operando. Eh, mas daí eu concordo que isso de forma mais ampla, né? E aí, eh, abordando data science e, e time de machine learning, isso passa por, eh, mapear quais são as pades e essencialmente o que que a gente provê ou como a gente provê de serviço dentro de cada uma delas, porque eh enfim, acho que o escopo de o escopo transacional do time de data de data plataforma, não transacional, mas acho que a camada, né, tem transacional também 17 se quiser mas acho que o o a camada eh a principal camada analítica de TR provida pelo time de data plataforma eh é tipo tanto a substituição do do right shift pelo bridgs quanto a substituição do blue, do IMAR, eh,

  
  

### **00:32:12**

  

**Alexandre Keller Albalustro:** e a readequação dos airflows para que a gente converja pr uma arquitetura mais funcional pro time de plataforma. forma, acho que talvez é o que a gente tem de mais eh de maior grau de visibilidade aqui dentro dessa conversa, mas eh putí essencialmente não falar sobre sobre data science impede que a gente decomissione completamente o shift, porque a gente tem serviço transacional servido pelo pelo metabase que conecta em banco transacional e no right shift ao mesmo tempo dentro do mesmo data problem.

**Paulo Haddad:** O Aurélio tá segurando a mão virtual há 15 anos.

**Alexandre Keller Albalustro:** Eh, Eh

**Aurelio Saraiva:** Bom, eh, eu queria ver assim, tentar ir uma linha um pouco mais pragmática aqui, assim como próximos passos, né, do tipo, eh, cara, Por que que por que a gente a gente tá tentando encontrar, por exemplo, várias soluções aí? Cara, a solução para acreditas hoje é acredita fintec, acredita scd e tem o núcleon ali, tá? A restrição inicial é tem que tá lá dentro, tá? E aí partir o caminho inverso, ou seja, o que que tem hoje que me impede de colocar?

  
  

### **00:33:28**

  

**Aurelio Saraiva:** O que que tá me faltando ali? Ah, eu preciso disso, tá? Isso não, isso eu não consigo usar ali nessa conta por causa que eh tem uma restrição XPTO, sabe? Mas a rescrireção é não olhar para uma solução totalmente apartada, mas olhando paraa solução que eu tenho internamente. Cara, o que que tá me faltando hoje para deita tá dentro 100% dentro dessa estrutura, sabe? Eh, por que que o núcleo é uma alimentação?

**Felipe Dias:** Угуm.

**Aurelio Saraiva:** Cara, não vamos fazer por que tem que tá dentro do núcleo, mas o que que eh o que que exatamente tá faltando ali dentro do núcleo que me impede de usar o núcleo? Pode ser que a gente chegue a conclusão de chegar numa conta separada, eh, não usar o núcleo e tudo mais, mas o ponto é que assim, a gente já tá excluindo o núcleo, a gente já tá excluindo núcleitas, né? Já tá, eh, olhando para uma uma ótica de que a gente precisa de uma cessa admin, sabe? Sendo que a gente não tem claro quais são as restrições.

  
  

### **00:34:19**

  

**Felipe Dias:** Угу.

**Aurelio Saraiva:** Seja a restrição é esse é o padrão. Agora, a partir do padrão, a gente tenta expandir para fora o que que eu preciso eh para viabilizar isso, sabe?

**Felipe Dias:** Aha.

**Aurelio Saraiva:** vez a gente chega a conclusão que é uma que é uma outra que é uma outra conta, tá? E assim e e acesso a de mim também me preocupa também.

**Felipe Dias:** S.

**Aurelio Saraiva:** E aí é outra restrição que eu queria colocar aqui,

**Felipe Dias:** M.

**Aurelio Saraiva:** o a manipulação e confederação da conta tem que servir a terraforme. Eu acho que não dá pra gente liberar acesso a à WS via admin, começar a criar um monte de de recurso lá se a gente que a gente não ter rastabilidade via código, né?

**Felipe Dias:** Uhum.

**Aurelio Saraiva:** Então acho que a gente tem que colocar algumas premissas básicas assim e a partir disso aí começar a destrinchar o restante

**Felipe Dias:** Uhum.

**Aurelio Saraiva:** da da das renidades, né?

**Felipe Dias:** A gente falou sobre isso, Orho, aqui na primeira hora também e a gente concorda. A gente até foi exatamente esse o ponto assim, listar o que que tem ali de limitação e tentar expressar, tá?

  
  

### **00:35:14**

  

**Felipe Dias:** Nenhum problema.

**Paulo Haddad:** Ah, corrigindo alguns pontos que o Aurélio falou, a gente não quer a adminar conta, a gente quer eh permissão eh para mexer no no núcleo núcleon,

**Alexandre Keller Albalustro:** Ja.

**Paulo Haddad:** mas eu já entendi que existe uma diferença, aprendi hoje nessa conversa, que existe núcleo e existe cubernetes. São duas coisas, um é o outro, mas o outro não é um. Eh, o,

**Alexandre Keller Albalustro:** Depois de entender o Nuca como uma especialização পন্স

**Paulo Haddad:** e, acabei de entender isso. Então, eh, o que a gente quer é um Cubernets, eh, que a gente possa trabalhar de forma um pouco mais livre do que no núcleo. É, a gente não quer adminar conta, a gente quer que IAM continue, a gente quer que Foundation siga fazendo a parte do trabalho, entre aspas, sujo do Cubernes, porque a gente não tem eh esse conhecimento. Mas por um por um lado, por outro a gente quer que conseguir instalar as ferramentas de data que existem no mercado eh de uma forma mais eh adequada, sem passar por métodos, porque esses métodos são cleditas pro núcleon.

  
  

### **00:36:38**

  

**Paulo Haddad:** Eh, então, eh, o cuber, o uso de cubernetes hoje no mundo de data é mais difundido. E a questão é que no cubernetes que a gente tem hoje, que é o núcleo, não dá muito certo. Então, assim, eu concordo com o que o Aurora falou, tá tudo certo. Eh, a gente tá falando duas duas perspectivas diferentes da mesma coisa, tá? Eh, só queria eh risar esse ponto.

**Alexandre Keller Albalustro:** Ô dan posso só aproveitando aqui que o Aurélio colocou aí que o Paulo trouxe aqui, acho que tem tem uma questão aqui importante, né, que o Aurélio entendeu.

**Aurelio Saraiva:** que quais são as restrições hoje no no lut a gente

**Alexandre Keller Albalustro:** Tem aqui o o que ele vem trabalhando no

**Aurelio Saraiva:** dentro do Então assim o Edu tem essa hoje ele entende ali

**Alexandre Keller Albalustro:** núcleo experiência, alguma parte dessas duas,

**Aurelio Saraiva:** acho

**Alexandre Keller Albalustro:** de repente é importante trazer isso aqui para depois, talvez não aqui agora, mas trazer isso de compartilhar isso com o grupo

**Aurelio Saraiva:** É, quais são essas eh essas vio

**Alexandre Keller Albalustro:** até pra gente poder direcionar depois melhor ali o caminho que a gente quer para onde a gente quer.

  
  

### **00:37:42**

  

**Alexandre Keller Albalustro:** aí, tá? Eh, só um sumo um ponto também, a gente tem a gente vem discutindo já dois meses,

**Aurelio Saraiva:** uns a gente deu O Ru,

**Alexandre Keller Albalustro:** mas com certeza bastante nesse último mês uma proposta de arquitetura de futuro, né,

**Aurelio Saraiva:** eh,

**Alexandre Keller Albalustro:** pensando a gente,

**Aurelio Saraiva:** acredito, os próximos 6 anos e ação pro

**Alexandre Keller Albalustro:** né, fez esse essa pro Ricardo e a gente acho que a gente tem muitas questões técnicas que a gente vem ontem

**Aurelio Saraiva:** grupo fizemos um uma reunião

**Alexandre Keller Albalustro:** mesmo.

**Aurelio Saraiva:** para fechar muitas delas,

**Alexandre Keller Albalustro:** Eu acho que vale a gente compartilhar com vocês pra gente,

**Aurelio Saraiva:** mostrar o que que a gente tá desenhando, o que que a gente tem ali de expectativa do ponto de vista técnico e, né, e, enfim, eu acho que aí Yeah.

**Alexandre Keller Albalustro:** Katia,acho que vale a gente depois trazer, compartilhar isso com o grupo aqui pra gente poder, para eles terem visão e até nos ajudar se o que que mais faz sentido, se se é uma conta na nova conta ou se ainda vale insistir dentro da FITEC ali

  
  

### **00:38:31**

  

**Aurelio Saraiva:** do do

**Alexandre Keller Albalustro:** no do Núple e o que que seria preciso paraa Foundation para permitir que isso solto.

**Aurelio Saraiva:** rodar Aí, mas

**Eduardo Lemons Francisco:** Так.

**Alexandre Keller Albalustro:** Aí a a Dani levantou a mão, tá? Eh,

**Paulo Haddad:** Não, o Aurélio também tá com mão levantada.

**Alexandre Keller Albalustro:** não, mas é só porque na verdade eu vou já passar pro final já, mas vocês podem fazer os fechament pra gente não perder aqui,

**Paulo Haddad:** Eu também.

**Alexandre Keller Albalustro:** porque eu fiquei pensando Так. Ah, próximo passo a com falou, a gente pode trazer porque eu acho que algumas das dúvidas, por exemplo, data science,

**Aurelio Saraiva:** Yeah.

**Alexandre Keller Albalustro:** uma parte do fit store morre, essa fala é boa. É que por vai est ali no no datab uma parte do consumo transacional que que não deveria existir muitas coisas nos ambiente que eu não vou tentar matar que é o consumo redes API ou outras coisas que as pessoas fazem vai pro Lake Bas. Então, eu acho que vale a gente trazer o como que é a arquitetura e onde a gente não tem, tipo assim, onde não encaixa na arquitetura, que é a parte de data science core, que não tá nesse contexto, pra gente realmente tomar decisões.

  
  

### **00:39:47**

  

**Alexandre Keller Albalustro:** Eu acho que fazer esse mapa eh com a arquitetura, vocês entendendo o que que a gente tá pensando da arquitetura, acho que ajudaria. um ponto importante da aqui sobre data science. a gente, né, a gente sempre eh a gente até rodou ali na poca alguns fizemos alguns dessas, né, com data science e só que assim a gente nunca nunca foi muito intencional do

**Aurelio Saraiva:** O que que nós vamos fazer com hoje com a nossa arquitetura que nós temos,

**Alexandre Keller Albalustro:** tipo ali com a parte machine learning preditiva.

**Aurelio Saraiva:** né, У.

**Alexandre Keller Albalustro:** A gente tem todo o workload hoje já funciona super, enfim, é efetivo, só que a gente sabe do potencial que o databaks tem, mas a gente não fez ainda de forma intencional essa eh esse entendimento de fut plataforma.

**Aurelio Saraiva:** né? olhando para ir aí.

**Alexandre Keller Albalustro:** a gente olhou muito pra data platform, mas não com essa visão de platform e o que eventualmente todo esse workload data science, como é que ficaria nessa nova arquitetura. Isso aí tem até algumas discussões que eu já já pux o Thigo tá puxando, em algum momento a gente vai começar a ser mais intencional e colocar.

  
  

### **00:40:40**

  

**Alexandre Keller Albalustro:** Eu acho que vai nossa proposta da arquitetura,

**Aurelio Saraiva:** quando a gente apresentar para vocês a essa a

**Alexandre Keller Albalustro:** né, de direito paron, eh, trazer o que queado,

**Aurelio Saraiva:** gente eventualmente vai discutir ali sobre toda essa parte de data science, como é que ele vai ser afet modelos pet,

**Alexandre Keller Albalustro:** né, porque eventualmente eh toda a parte de modelos online

**Aurelio Saraiva:** enfim, tudo isso a gente consegue Uh.

**Alexandre Keller Albalustro:** eh eh adequar dentro do databs com, enfim, mas acho que tem uma discussão ali que a gente precisa entender até do ponto de vista de financeiro, se faz sentido pegar esse workload hoje que tem, né, rodando and e trazer isso paraa nova estrutura ali do data bricks, né? Tem uma questão de curso que a gente precisa validar, mas enfim, eu acho que vale a gente eh trazer essa essa proposta para vocês pra gente fazer esse fechamento. Paulo quer na sequência? Paul

**Paulo Haddad:** О. Aurélio tava com a mão levantada, não sei.

**Aurelio Saraiva:** Vou baixar a mão pra gente pra gente fechar aqui.

  
  

### **00:41:29**

  

**Paulo Haddad:** Tá.

**Aurelio Saraiva:** M.

**Paulo Haddad:** Eh, o que eu queria sugerir de próximos passos e lembrando com um detalhe primeiro o requisito o requisito maior aqui é da definição da onde como vai ser feita por conta do data bricks que se eu não me engano o Adriano e o Alê eles estão eh tem um prazo. Aí eu não sei, Alê, como é que você quer tratar disso. Eu acho que, eh, O Rafa levantou a mão, eu consegui enxergar. Eh,

**Alexandre Keller Albalustro:** Ja.

**Paulo Haddad:** eh, mas assim, eu não sei se vai ficar para agora ou não. Tá, tá tudo bem. Eh, eu acho que a gente pode, por mim, começar essa conversa, por mais que tenha que entrar em detalhes, eu acho que é produtivo, já que a gente tá falando de 5 se anos paraa frente. Eh, do meu lado, eu anotei assim que tem, eu trouxe, eu anotei aquela, aquela lista de probleminhas, né, de necessidades. Eh, ele tá que nem eu comentei, eu foi, fiz um catadão. Eh, dá pra gente melhorar um pouco.

  
  

### **00:42:35**

  

**Paulo Haddad:** A, eu queria que vocês dessem um feedback, ah, dessem uma lida e falasse assim: "Ah, a gente precisa de um caso escrito, a gente precisa de desenho, a gente não sei, fala o que vocês precisam, eu a gente tenta resolver". Eh, eu vi também que eu anotei três coisas. Eh, essa lista para pessoal fazer eh dar o feedback e ver o que que mais que a gente melhora, porque ele é uma versão muito catada. desenho da arquitetura futura. E uma coisa que alguém falou, ah, para evitar o que o Rides fez de deixar pendurado, não sei, tem uma DR específica para tratar de disponibilização de dados do RDH paraa produção, eh, que a gente vai usar para cortar essa conexão, que é o aí tá chamando de tel reverso. E tem uma DR rascunho também que eu poderia colocar. Tem esses três documentos que a gente pode trazer para uma próxima reunião se precisar. Eh, mas eu a gente coloca lá no canal pelo menos.

**Alexandre Keller Albalustro:** O que eu ia?

**Aurelio Saraiva:** comentar é que acho que eh a gente pode evoluir até para, enfim, eh conseguir otimizar o tempo de forma assíncrona sobre eh a análise de arquitetura e do doc que você mandou ontem à noite, Paulo.

  
  

### **00:43:57**

  

**Aurelio Saraiva:** Eh, mas para além disso, sobre definição de conta e onde vai ficar,

**Alexandre Keller Albalustro:** etc.

**Aurelio Saraiva:** eh, eu acho que a gente não consegue tomar essa decisão nesse momento, porque hoje a gente tem um papo mais tarde com a com a Head legal, eh, para entender restrições regulatórias que se aplicam a CD.

**Paulo Haddad:** Так.

**Aurelio Saraiva:** Eh, essencialmente se a gente pode usar o mesmo ambiente de dator house na Fitec para CD ou se tem que ser coisas apartadas e tal.

**Paulo Haddad:** É p vai usar para decidir, né?

**Aurelio Saraiva:** Oi.

**Paulo Haddad:** Vai usar para decidir, né?

**Alexandre Keller Albalustro:** Esatto.

**Paulo Haddad:** Uhum.

**Aurelio Saraiva:** Acho que o input dessa dessa reunião é,

**Alexandre Keller Albalustro:** Так.

**Aurelio Saraiva:** enfim, essencialmente eh importante para essa para essa segmentação. Hoje a gente já armazena as coisas da SCD dentro do mesmo Data Lake. Então, eh, se ela falar que deveria estar separado, eh, putz, que a gente tem já tá não conforme com isso, mas acho que é um ponto a ser considerado. Eh, mas caso a gente não tenha restrições, acho que talvez entender Eh, qual eh não pulando pro como, antes da gente entender todos os os requisitos, mas eh tô entendendo aqui que a gente tem uma certa predição ou talvez maior eh maior aceitabilidade por ter um ambiente separado como forma de eh barreira clara entre o que a gente tem hoje, entre pro que é novo.

  
  

### **00:45:22**

  

**Aurelio Saraiva:** Então acho que enfim, separar de forma lógica, pô, esse recurso não bem que faça a coisa nova, esse recurso não bem que faça a coisa antiga, cois permissões desse contexto não funciona. Eh, a gente também converge pro fato de que eh o ambiente transacional atual da Fintec tem uma série de travas, no tem uma série de travas que aí acho que, enfim, base no ponto da Aurélio, a gente precisa analisar o os pontos que o que o Paulo e compartilharam para entender melhor, não quais são as travas que a gente deveria afrouxar, mas quais são os pontos que a gente deveria estar levando em consideração no ambiente novo. É, mas o ponto, as contas da Fintec e da SCD de workload transacional não eh não parecem boas escolhas nesse momento. Então acho que o maior input da head de legal nesse momento vai dar direção pra gente de se a gente deveria estar olhando para um set de contas n CD que a gente já tem por questão regulatória, eh, enfim, ambientes separados ou se a gente pode, eh, simplesmente escolher tomar uma decisão do zero.

  
  

### **00:46:32**

  

**Alexandre Keller Albalustro:** Eh, porque a

**Aurelio Saraiva:** não tem eh nenhuma obrigação regulatória nesse sentido ou tem algum tipo de flexibilização, mas eh de forma pragmática a decisão sobre onde vai ficar a gente não consegue tomar agora. A gente precisa falar com a com a R de Legal.

**Paulo Haddad:** Kom.

**Aurelio Saraiva:** Eh,

**Paulo Haddad:** Mm.

**Aurelio Saraiva:** mas a gente já sabe onde não deveria estar, que é na conta bem fácil ou nas contas transacionais sobram dat stage, CD datap, que aí, putz, por uma questão de facilidade de migrar para uma outra conta e de consolidar com que já tá vindo, dá bem fácil. ao invés de, enfim, eh, eh, eventualmente reaproveitar o que tem, é questionável se a gente vai querer continuar usando. Eh, mas daí essa decisão a gente só consegue depois do papo com a gente, eu tô tentando lembrar o nome, Camila, eu tava com Karina na cabeça. Eh, depois desse papo com a Camila,

**Paulo Haddad:** Perfeito.

**Aurelio Saraiva:** eh, eu só queria, eu só queria que a gente não perdesse de vista, que eu acho que assim, eh, eu acho que a premissa a gente deveria, eh, garantir que isso tudo rode no núcleo, tá?

  
  

### **00:47:35**

  

**Aurelio Saraiva:** E aí a partir disso aí entender quais são as limitações do núcleo que impede a gente de usar, sabe? E não partir para uma solução. Eu tenho que criar um cobernante separado livre do da escrava do núcleo. É,

**Paulo Haddad:** Tudo bem?

**Alexandre Keller Albalustro:** Eu

**Aurelio Saraiva:** eu acho que eu eu não eh eu acho que isso isso é ruim, porque eu acho que aí a gente não evolui, o núcle não precisa entender as escravas. Eh, e simplesmente foi para uma solução livre nova, porque a gente não parou para entender quais são exatamente as soluções, sabe? Não. Perfeito. Acho que assim, do que eu tenho de de TCA pode até complementar, mas o que eu aco grande desafio hoje é essencialmente traduzir o que a gente tem

**Alexandre Keller Albalustro:** Такще No.

**Aurelio Saraiva:** de ferramenta eh open source ou de vendor que vem pacotado de uma forma, então, p\*\*\*\*, stageful, montando volume, eh, empacotado com realm, etc., com eh o manifesto do Citas ou com algo que seja gerenciável via Citas. Mas essa tradução essencialmente, cara, virou responsabilidade do time de data plataforma, que é quem quer usar o rolê, eh, que não necessariamente e não deveria por por domínio de conhecimento, eh, saber que, putz, um stateful 7 para ser convertido em um deployment tem esse tipo de pré-requisito, mas talvez eu não consiga converter, não tem stateful.

  
  

### **00:48:52**

  

**Aurelio Saraiva:** O que que é um stateful 7? Eh, p\*\*\*,

**Paulo Haddad:** M.

**Aurelio Saraiva:** acho que essencialmente lidar com isso é um é um uma camada de complexidade a mais que a decisão de se forçar a usar o núcleo que dititas traz e que não tá essencialmente gerando valor ou gerando mais valor do que usar um Cubernet Vanila, como o Zanon comentou, e uma pipeline de Helm, mas daí aplicando via CCD que seja, enfim, coerente e e alinhado. Acho que só para colocar de outra forma, não é só uma questão de sintaxe, que é entender isso, que é uma questão de tradução de um formato para outro. Eh, o núcleo não coloca restrições intencionais,

**Alexandre Keller Albalustro:** Mas, porque o objetivo dele Factor apps. Bom,

**Aurelio Saraiva:** tá? Então, e o objetivo

**Alexandre Keller Albalustro:** objetivo dele é aplicações transacionais com determinadas características de com determinadas caracterí eh workload status

**Aurelio Saraiva:** ínticas de eh cara, S.

**Alexandre Keller Albalustro:** que sobem assim assim assados, são configurados com variável de ambiente, etc, etc, etc. Oculos de data frequentemente não atendem esses mesmos requisitos porque as prioridades são outras.

  
  

### **00:50:03**

  

**Aurelio Saraiva:** M.

**Alexandre Keller Albalustro:** Eh, eu acho que a gente pode sim, concordo, a gente partir do zero, não tem nenhuma premissa e contrastar, mas eu suspeito que a conclusão vai ser a mesma

**Aurelio Saraiva:** Cara, se a gente coloca no núcle e pensa em abrir as restrições, a gente distorce o núcleo. E se a gente tenta pegar esse workload e

**Alexandre Keller Albalustro:** colocar no no formato do núcleo, a gente tem um p\*\*\* trampo e às vezes torna inviável esse trampo. A gente tem que tá

**Aurelio Saraiva:** tá muito um pouco mais claro ali assim o o que o que que tá tá fora, o que que tá dentro dessa nossa estrutura e o que que tá dentro da estrutura tradonal, tá? Porque uma coisa que acontece hoje no ambiente Datacom as aplicações é eu tenho uma parte rodando no núcleo, cara. Eu tenho um monte de rodando no núcleo e eu tenho um monte de coisa rodando fora. Sim. E aí não tem um uma definição clara o que que deveria estar lá, o que que deveria tá aqui. Aí vi uma uma bagunça ou tá tudo lá com uma definição clara do por que tá lá, né?

  
  

### **00:50:58**

  

**Aurelio Saraiva:** M. ou o padrão tá tá no alcar. O que não dá é que a gente fica não dependendo da pessoa sobe no núcleo, dependendo da pessoa sobe no É, não maisal do que por é acaba acaba isso acaba a preferência acaba sendo não é é mais fácil subir aqui no no cubannet livre do que eu entender a documentação às vezes que que resolveria o meu problema, sabe? É, e esse é o ponto de perdão, não, eu só ia pegar o gancho de que acho que assim no passar até o começo do ano, a gente tava muito a decisão,

**Alexandre Keller Albalustro:** muito mais sujeito a eh esse tipo de

**Aurelio Saraiva:** tá, enfim, essencialmente motivada pelo contexto da pessoa que tá tomando a decisão naquele momento. Eh, hoje é essencialmente muito mais difícil você inicializar uma

**Alexandre Keller Albalustro:** nova aplicação do núcleo em produção.

**Aurelio Saraiva:** um processo de production remess review. Eh, então a gente tem um lugar para essencialmente colocar um ambiente disso, não vai subir aqui e tá tudo bem. eh a gente deveria usar um determinado ambiente.

  
  

### **00:51:55**

  

**Aurelio Saraiva:** Eh, hoje a gente já tem um pré-requisito fraco, eh, porque, enfim, ele não é eh eh ele é muito mais abrangente do que deveria, mas, eh, nas instalações do núcleo em SCD Staging, e, SCD Prod, são ISD Staging, você quer dar um cuptl apply da sua máquina, você consegue. Equivalente quase que é o ambiente de stage, mas bem mais flexibilidade. Eh, e no ambiente de Prod não, essencialmente o ambiente de prodipeline, só eh começar com algo equivalente a um production R para um novo setup mesmo, um novo Cubernet vanila de dados, eh, e, e ter muito mais flexibilidade no ambiente de staging, eh, com base na experiência que a gente tá tendo, teve, né, Datae aí talvez até o Edu possa compartilhar depois no assíncrono, eh, ajuda a gente a acelerar descoberta, experimentação. de ferramenta, ao mesmo tempo que ajuda a gente a não a controlar a fragmentação de de promover isso

**Alexandre Keller Albalustro:** de workout.

**Aurelio Saraiva:** paraa produção, porque eu não simplesmente consigo ir lá e roltar aquilo eh puter que eu deveria que eu acho que eu deveria usar.

  
  

### **00:53:02**

  

**Aurelio Saraiva:** Eh, isso se torna nesse momento é uma propriedade do processo de production review. Uhum. Tá beleza. Mas eu entendi.

**Paulo Haddad:** Eh, e eu entendi também o ponto do Aurélio. O Aurélio ele quer formar uma uma decisão por base vai lógica, né? a gente começa daqui porque isso não dá certo, então a gente quer fazer essa outra coisa, tipo como se fosse uma contradição e matemática. Você começa com uma hipótese, ah, por contradição isso aqui vai funcionar. Aí se vai funcionar, mas aí chega aqui o núcleo não deixa. Então por conta disso, a gente vai fazer o vanila. Mais ou menos isso. E eu acho que faz sentido, até porque tem teve algumas decisões no passado que a gente começou separado e na verdade depois tá tendo que juntar. Então eu eu por um lado eu compreendo também o caminho que o Aurélio tá eh vai querer traçar. A questão que eu acho que, tipo, por spoiler, eu acho que a gente vai chegar na na mesma conclusão. Eh,

  
  

### **00:54:01**

  

**Eduardo Lemons Francisco:** Eu

**Paulo Haddad:** então eu não sei que mais eh que se vocês estão aqui com aquela lista de de afazeres nossa, eu posso deixar anotado aqui para fazer nas próximas semanas.

**Eduardo Lemons Francisco:** queria resumir que o o Paulo listou o documento. Eu nem terminei de ler o teu documento ainda, Paulo, porque tem muita coisa ali. Mas é uma coisa que eu já vi, eu e o Alex, a gente tem conversado quase toda semana, tem uma reunião semanal nossa que é bem nesse horário, das 10 às 11 na terça-feira, que junta eu, o Paulo, Alexandree a Ing. Só que o Paulo e a Ing quase nunca tem agenda, quase nunca consegue. Então fica eu e o Alexandre.Então, o que o que a gente já chegou no meio do caminho ali foi o seguinte, eh, existe esse núcleo de Data,ele já está configurado minimamente para funcionar dentro do do dos moldes que PF foundation desenhou. Só que aí quando a gente vai usar, que nem o Rafael falou do stateful, eh eu não consegui descobrir que existia uma forma de desligar o state full set e transformar ele num deployment normal.

  
  

### **00:55:03**

  

**Eduardo Lemons Francisco:** O Alexandrefoi atrás documentação do Airflow e olhou o Helm com calma, olhou eh detalhes de Cubernets que eu não conheço e ele disse: "Ó, muda essa flag aqui na configuração que ele vai deixar de ser statefulet". Aí ele não guarda o no volume o log do sei lá do que que era do detalhe lá que eu não lembro agora do trigger tal, enfim, um componente do airflow. E aí ele funciona tranquilo e tal. E o log do Airflomeso a gente tá aguardando nesse nesse volume aqui. Então a gente tá tentando desde janeiro, basicamente se adequar. Eh, a gente fez um plano assim, ah, vamos montar um airflow novo e jogar cinco airflow fora e juntar tudo num só, porque aí diminui complexidade, as degs conseguem interagir e deixar dependência explícita entre um e outro, enfim. E aí nisso a gente tá beleza. Então a gente quer fazer isso. Ah, mas nesse núcleo não pode. Éí no direito. No direito você consegue.

  
  

### **00:55:57**

  

**Eduardo Lemons Francisco:** Então beleza, a gente migrou para lá, instalamos lá, começamos a trabalhar no repositório e aí é é um CI que eh bloqueia porque não existe uma conta, uma RLE que faz isso. Ou eh o Airflow precisa criar uma role do próprio Cubernets, um service account, alguma coisa interna e aí naquele núcleo não podia, vai pro outro. Então, a gente tá tentando se adequar, só que quanto mais a gente se adequa, mais a gente acha gargalos de de coisas que não estão, digamos,

**Paulo Haddad:** Так.

**Eduardo Lemons Francisco:** sendo fornecidas pelo Credit. Então, por exemplo, eh, tem essa esse novo action de deploy. E aí o o Alexandrejá me me disse, ó, para esse action de deploy funcionar, você tem que versionar o arquivo generated. Ya, meu, só que a gente não queria versionar ele porque neli é secret, não sei quê. Então aí, ah, então beleza, a gente tem que tirar os circos daqui e fazer diferente. Então, toda vez que a gente vai tentar botar uma coisa nova na no projeto, surge um uma limitação e aí normalmente o Alexandrevai atrás, corre, muda o Cleditos, muda uma action, cria uma role e ele faz toda a correria por trás ali para fazer funcionar.

  
  

### **00:57:05**

  

**Eduardo Lemons Francisco:** E a gente tá tentando se adequar, só que daí cada vez que a gente bota uma etapa mais, por exemplo, vamos pôr agora monitoramento no data do Dog, aí vamos usar o Pentor ou status D, não é o modelo novo é o PTEL, tá? Mas como que a gente configura? E a gente fica batendo cabeça e e esbarrando em coisa que ainda não tá pronta. E isso tem um tanto de falta de planejamento nosso, de entender o que ia ser necessário. E aí, por falta de conhecimento, às vezes a gente não sabia que aquilo era necessário até chegar naquela etapa de fazer. Aí quando a gente vai fazer, descobre que alguma coisa não funciona, porque o deploy não foi pensado dessa forma ou coisas do tipo. Então, concordando com Aurélio, a gente tem que fazer o máximo para tentar se encaixar dentro da estrutura que existe, melhorar a estrutura que existe. vendo que é uma um tratamento de excessão muito específico, para aquele cenário muito pequeno, a gente faz o tratamento de exceção, mas não não assim, ah, vamos jogar tudo fora com do zero, vamos ter um eks só nosso, que a gente faz o que que lá dentro também não é bom.

  
  

### **00:58:06**

  

**Eduardo Lemons Francisco:** Então eu acho que é só tentar acelerar o a forma como a gente se adapta à realidade do que já existe, né? Para projeto não ficar tipo, ah, vamos terminar esse trimestre, vamos aí barra em um monte de coisa e ticket para EM, ticket não sei do quê. E aí uma coisa que era, a gente achou que levar uma semana leva um mês e assim vai. Então a gente tá desde janeiro nessa. Esse que é o é o é o problema, digamos resumido assim. A gente quer fazer as coisas, mas não consegue por ou documentação não não pensou no cenário direita, ou a gente não entendeu a documentação, ou a gente não tem o conhecimento suficiente de infraestrutura, de como ela tá construída para saber o que pode, o que não pode. E aí vai descobrindo a medida que faz. Esse que é o que tá atrasando tudo, digamos assim. Okay.

**Paulo Haddad:** O desde janeiro, tá? Sim. É porque a gente começou fazendo teste com airflow da AWS, tá? Eh, e aí a gente percebeu que ele não ia atender. Aí quando a gente viu que não ia atender, a gente a gente voltou para casa e falou: "Vamos fazer no núcleão, então". E aí começou essa parada toda.

**Alexandre Keller Albalustro:** Gente, a gente precisa encerrar porque tem outra reunião que inclusive

**Aurelio Saraiva:** Vai ser aqui. Perfeito.

**Paulo Haddad:** Ah, então então você tá no mesmo melhor lugar.

**Alexandre Keller Albalustro:** certo, eu cheguei adiantado. Eh, obrigado aí, pessoal. Eh, vamos fazer aqui depois o passar os documentos, tá, Cátia? Sim. M. compartilhar com vocês. Valeu, pessoal.

**Paulo Haddad:** Valeu,

**Eduardo Lemons Francisco:** Boa.

**Aurelio Saraiva:** Já tá quentinho. Cheguei uma hora. Vocês chegaram no nosso escritório agora. Yeah.

  
  

### **A transcrição foi encerrada após 00:59:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
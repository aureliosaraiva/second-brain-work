# **ð Observações**  

 out. 20, 2026

## **Reserva para Reunião - Conta AWS Data**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Felipe Dias](mailto:felipe.dias@creditas.com.br) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Paola Oliveira Mota](mailto:paola.mota@creditas.com) [Paulo Haddad](mailto:paulo.filho@creditas.com) [Alexis Cvirkun Urbanskyy](mailto:alexis.urbanskyy@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Daniely Luz Santos~~](mailto:daniely.santos@creditas.com)

Anexos [Reserva para Reunião - Conta AWS Data](https://calendar.google.com/calendar/event?eid=NGg4ZGE2NnJqc3E3ZTIxdDRtNDFoMmJyazggYWxleGFuZHJlLmtlbGxlckBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?usp=drive_web&tab=t.gkoya188pqym) 

  
  

### **Resumo**

Debate arquitetural definiu o Cenário A com infraestrutura dedicada para o projeto.  
  
**Arquitetura e Cenários**  
Avaliação dos cenários de infraestrutura revelou impeditivos de segurança e multitenant no Cenário C.  
  
**Consenso de Infraestrutura**  
Adoção do Cenário A com cluster Núcleon dedicado atendeu às necessidades técnicas e jurídicas.  
  
**Direcionamento Estratégico**  
Equipe de Foundation priorizou a estruturação do ecossistema de dados para o ciclo.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Definição do modelo de contas** A escolha entre migrar as contas existentes da SCD ou criar um novo conjunto de contas foi adiada para um levantamento técnico detalhado da equipe.
  - **Políticas de compartilhamento de dados** A definição sobre os dados necessários na SCD e as políticas de compartilhamento de informações transacionais permaneceu em aberto para alinhamento posterior.

  

## **Alinhada**

  - **Infraestrutura baseada no cenário A com Núcleon** O grupo definiu seguir com o cenário A utilizando um cluster Núcleon gerenciado pelo time de Foundation.
  - **Arquitetura de dados com dois ambientes** Ficou estabelecida a divisão entre um ambiente Fintech principal e um ambiente SCD mínimo e isolado com políticas de compartilhamento.

  
  

### **Próximas etapas**

  - \[Jefferson Schwantes, Rafael Leonardo\] Sincronizar com Zanao: Alinhar com Zanao sobre a decisão tomada para a infraestrutura do projeto Ja.
  - \[Rafael Leonardo\] Investigar dependencias: Realizar mapeamento via Cartography e Neo4j para verificar se existem dependencias ou relacionamentos de confianca que impeçam a migracao de contas entre organizacoes.
  - \[O grupo\] Realizar retrospectiva: Organizar reuniao para analisar falhas passadas na comunicacao e definir uma estrategia de colaboracao eficiente entre os times Foundation e Data Platform.
  - \[Alexandre Keller Albalustro\] Compartilhar apresentacao: Enviar aos envolvidos o link da apresentacao interna sobre o Datam feita pelo Fabricio.
  - \[O grupo\] Nomear responsavel: Definir um proprietario unico para atuar como ponto de contato e gerenciar o backlog de evolucao entre os times de Data Platform e Foundation.
  - \[Rafael Leonardo, Alexis Cvirkun Urbanskyy, Jefferson Schwantes\] Definir infraestrutura de contas: Avaliar se as contas da SCD serao migradas ou se novos conjuntos de contas serao criados na Fintech nucleo. Estimar o tempo necessario para o bloqueio de infraestrutura.
  - \[Rafael Leonardo\] Compartilhar resumo da reuniao: Publicar o resumo das decisoes tomadas na reuniao no canal da equipe para alinhamento.

  
  

### **Detalhes**

**Introdução e Abertura da Reunião**: Alexandre Keller Albalustro iniciou a reunião dando boas-vindas aos participantes, em especial a Alexis Cvirkun Urbanskyy, do time de Foundation liderado por Jefferson Schwantes. Alexandre Keller Albalustro mencionou que haviam aguardado alguns minutos para que outros pudessem entrar, ressaltando que Thiago Goncalves havia confirmado presença e que o objetivo principal do encontro era discutir e tomar uma decisão para dar andamento ao projeto Ja ([00:01:23](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.9twewxskgiyf)). Thiago Goncalves compartilhou que conversou previamente com Aurélio e trouxe alinhamentos da reunião com Camila, sugerindo gravar a conversa e compartilhar as notas com os ausentes, enquanto Alexandre Keller Albalustro confirmou que a gravação já estava ativa e compartilhou o material na tela ([00:06:55](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.tfqqkv4vmkx5)).

-----

**Apresentação dos Cenários de Arquitetura**: Alexandre Keller Albalustro contextualizou os três cenários de arquitetura de infraestrutura e conta AWS estruturados para o projeto: o Cenário A (conta AWS Fintec com EKS Vanilla), o Cenário B (uso das contas de SCD Data com a plataforma Núcleon, aproveitando a migração do novo Airflow tocada por Eduardo e Foundation) e o Cenário C (conta AWS Fintec com a plataforma Núcleon) ([00:09:13](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.c0x7s3r8y6lz)). Alexandre Keller Albalustro ressaltou que a proposta inicial inclinava-se para o Cenário C, em alinhamento com conversas prévias com Aurélio, mas passou a palavra para Rafael Leonardo expor as ressalvas técnicas levantadas no canal do time ([00:10:24](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.2ymz3ioymtsf)).

-----

**Pontos Críticos e Impeditivos do Cenário C**: Rafael Leonardo detalhou que o Cenário C apresenta seis aspectos preocupantes para o time de Foundation, dos quais três são impeditivos operacionais e de segurança por se tratar de um ambiente multitenant ([00:10:24](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.2ymz3ioymtsf)). O primeiro impeditivo é a dinâmica do Airflow, que exige a instalação de Custom Resource Definitions (CRDs) no cluster Kubernetes, afetando-o como um todo e criando dependências que podem impactar a camada transacional. O segundo impeditivo é a necessidade de permissões de escrita no cluster (como \`create pod\` e \`create job\`) durante a operação para disparar jobs do Airflow via Caipiras, o que é indesejável em um cluster multitenant expandido ([00:11:39](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.cqbppfmisvu9)). O terceiro impeditivo é a falta de isolamento rigoroso de recursos, onde workloads intensivos em CPU, memória ou GPU sem limites configurados poderiam exaurir os nós e prejudicar microsserviços transacionais, além de problemas de limites globais da conta, como exaustão de IPs na subnet do Núcleon ([00:13:03](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.wxwv111zs82s)).

-----

**Ressalvas Adicionais do Cenário C e Avaliação dos Cenários A e B**: Como pontos adicionais de complicação no Cenário C, Rafael Leonardo citou a alta complexidade de fazer segregação de custos dentro de um cluster multitenant e o risco de conceder acessos amplos de escrita na nuvem (como \`put\` e \`get\` de objetos no S3) via roles de pessoas em ambientes compartilhados ([00:14:19](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.l8r2lfbindns)). Diante disso, Rafael Leonardo defendeu que os cenários mais adequados seriam a Opção A (um ambiente novo e dedicado na organização da Fintec, substituindo o EKS Vanilla por um novo cluster gerenciado do Núcleon) ou a Opção B (reutilização e renomeação das contas de SCD Data, movendo-as para a organização da Fintec se necessário) ([00:16:57](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.oil3bmvyrrfd)).

-----

**Viabilidade Técnica de Migração de Contas AWS**: Em resposta à dúvida de Jefferson Schwantes sobre a complexidade de mover a conta de SCD Data para a organização Fintec, Rafael Leonardo explicou que, embora seja viável, seria mais simples criar uma conta nova do zero para evitar o levantamento de comunicações \*cross-account\*. Rafael Leonardo mencionou a existência de uma Architecture Decision Record (ADR) que prevê unificar as organizações mantendo contas e faturamentos separados para atender aos requisitos jurídicos de isolamento de workloads ([00:17:59](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.lx3f9vdqm053)). Rafael Leonardo complementou que a migração direta é factível, desde que seja verificado se não existem dependências de atributos da organização em \*trust relationships\* ou acessos diretos de parceiros externos ([00:19:26](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.tnpb2g1yexa3)).

-----

**Preocupações com Dados e Aproveitamento de Aprendizados**: Felipe Dias enfatizou que a principal preocupação do time de dados não reside na movimentação de setup da AWS, mas sim nos aspectos regulatórios dos dados e no reaproveitamento dos aprendizados obtidos no setup do Airflow em SCD Data para evitar retrabalho ([00:20:39](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.vfpkcy6y1mik)). Felipe Dias também expressou que, em um cenário de conta dedicada, o time de dados gostaria de manter as facilidades de gerenciamento providas pelo Núcleon e pelo Clitas, em vez de assumir toda a gestão de uma infraestrutura Vanilla ([00:22:01](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.xoljnf4ghkav)). Fabricio D'Morison Da Silva Marinho e Alexandre Keller Albalustro concordaram que a convergência para um cluster Núcleon dedicado dentro da organização Fintec satisfaz as necessidades técnicas, operacionais e jurídicas, garantindo o suporte do time de Foundation ([00:23:09](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.o2r0gaxe1whu)).

-----

**Autonomia da Equipe de Dados versus Padronização de Infraestrutura**: Fabricio D'Morison Da Silva Marinho ressaltou o receio de o time de dados perder autonomia ao adotar a plataforma padronizada da empresa (Núcleon), citando que as ferramentas do ecossistema de dados exigem requisitos específicos (como \`StatefulSet\` e volumes PVC) que não eram suportados na infraestrutura focada em aplicações de backend ([00:25:54](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.h99angnumd4f)). Fabricio D'Morison Da Silva Marinho questionou a velocidade do atendimento aos requisitos de dados no backlog de Foundation no longo prazo, citando necessidades futuras potenciais como clusters Kafka ou Airbyte no Kubernetes ([00:26:49](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.bzrx9r7mronu)).

-----

**Tradeoffs de Arquitetura e Suporte Operacional**: Rafael Leonardo argumentou que a escolha envolve um \*tradeoff\* entre autonomia e sustentabilidade de longo prazo, ponderando que o uso de serviços gerenciados da nuvem (como o Amazon MSK para Kafka) deve ser avaliado antes de rodar certas soluções dentro do Kubernetes ([00:28:42](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.l50kypfiphza)). Rafael Leonardo alertou que, sem a padronização do Núcleon, o time de Foundation perde a capacidade e o tempo de reação para apoiar o time de dados em incidentes graves ou falhas de nós ([00:29:47](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.t7obyk9i2q3i)). Como exemplo de contorno bem-sucedido, Rafael Leonardo mencionou a colaboração entre Eduardo e Alexis Cvirkun Urbanskyy, que adaptou o \*chart\* do Airflow para rodar como um \*deployment\* comum em vez de \`StatefulSet\`, evitando riscos de perda de dados sem necessitar de customizações inviáveis no Núcleon ([00:31:01](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.adkrcowgdrek)).

-----

**Alinhamento e Comunicação entre Times de Dados e Foundation**: Rafael Leonardo e Fabricio D'Morison Da Silva Marinho discutiram a necessidade de estabelecer um canal formal e rituais contínuos de comunicação para alinhamento de \*feature requests\* e necessidades técnicas da plataforma de dados ([00:33:59](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.q0y3ruya1jel)). Thiago Goncalves pontuou que restringir o uso a uma infraestrutura padronizada gera uma fricção saudável para forçar a evolução contínua do Núcleon, e ressaltou que ambientes isolados dão mais segurança para que o time de dados eventualmente faça contribuições no modelo \*inner source\* ([00:37:32](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.k8sknbfb04n5)).

-----

**Estratégias de Priorização e Papel da PI Planning**: Felipe Dias relembrou que tentativas anteriores de canais de comunicação e papéis dedicados falharam em escalar, sugerindo que as demandas do time de dados para infraestrutura sejam levadas e consolidadas diretamente na PI Planning ([00:38:30](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.1lywkba2mos4)). Thiago Goncalves e Rafael Leonardo defenderam que a PI Planning não deve ser o único fórum de alinhamento, sendo indispensável manter um fluxo orgânico de trabalho com um \*owner\* responsável por conduzir o backlog contínuo ([00:41:29](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.cnxyf58xgo2x)). Paulo Haddad interveio sugerindo a possibilidade de Foundation manter dois perfis/tipos de Núcleon na empresa: um voltado para aplicações transacionais e outro ajustado para ferramentas analíticas e modelos de inteligência artificial ([00:45:17](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.609z03hk6jlg)).

-----

**Comprometimento de Foundation para o Q4 e Ciclos Futuros**: Jefferson Schwantes reforçou que Foundation reconhece o ecossistema de dados (incluindo a estruturação de rede para o Databricks) como prioridade estratégica delegada pela liderança ([00:47:56](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.zf82ghfdqet2)). Jefferson Schwantes assegurou que, para o Q4, Alexis Cvirkun Urbanskyy será o ponto focal de Foundation dedicado a puxar esse backlog e viabilizar as entregas de infraestrutura necessárias para a área de dados ([00:49:05](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.thdpg2q6bkem)). Alexandre Keller Albalustro e Thiago Goncalves apoiaram o direcionamento, ratificando a evolução do relacionamento entre os times ([00:50:05](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.kqqhpw6vb625)).

-----

**Consenso da Solução de Arquitetura**: Alexandre Keller Albalustro e Thiago Goncalves sintetizaram o consenso alcançado: a adoção do \*\*Cenário A utilizando um cluster Núcleon aperfeiçoado/dedicado\*\* dentro da organização/conta da Fintec. Ficou alinhado que Thiago Goncalves, Alexandre Keller Albalustro e os demais participantes levariam essa decisão para validação com Renato Zannon e Aurélio Saraiva ([00:51:05](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.4vapmw3yubc)).

-----

**Direcionamento Jurídico e Regulatório sobre SCD e Fintec**: Thiago Goncalves compartilhou os desdobramentos de sua reunião com Camila (do departamento Jurídico), detalhando que a orientação regulatória é manter na estrutura da SCD apenas o estritamente necessário do ponto de vista legal ([00:52:19](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.rphbjhivbesx)). O restante das operações e o compartilhamento de informações (como a atuação do time de cobrança da Fintec sobre dados de cartões da SCD) serão amarrados por meio de contratos formais intercompany ([00:53:48](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.em3nfisx0m5z)) ([00:56:30](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.324p28iou1zz)).

-----

**Arquitetura de Longo Prazo para SCD e Próximos Passos**: Thiago Goncalves explicou que a visão de longo prazo consiste em ter um ambiente analítico Fintec contendo 99% dos workloads e um ambiente analítico na SCD extremamente reduzido, isolado e com políticas restritas de compartilhamento ou anonimização de dados ([00:55:09](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.sghlstckkyzb)) ([00:57:48](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.w03amkmrqwr1)). Diante da necessidade de manter essa estrutura mínima segregada na SCD, Rafael Leonardo, Jefferson Schwantes e Alexis Cvirkun Urbanskyy confirmaram que o time de Foundation precisará subir um novo conjunto de contas e cluster Núcleon para desbloquear a atuação do time de Data Platform e, subsequentemente, o trabalho de Data Products ([00:59:10](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.kw38m5lzdu6n)).

-----

**Definição de Setup e Isolamento de Contas (Staging e Produção)**: Rafael Leonardo afirmou que o setup de um novo par de contas (uma para staging e outra para produção) tornou-se um pré-requisito e estimou que o processo não levará um trimestre inteiro, mas também demandará mais do que uma semana para ser concluído. Thiago Goncalves argumentou que a SCD será uma parte menor do processo (com 90% a 99% ficando na Fintech) e questionou a viabilidade de mover as contas existentes da SCD antes de reconfigurá-las. Jefferson Schwantes e Rafael Leonardo ressaltaram que mover as contas atuais da SCD ou instalar um novo núcleo na Fintech envolve um esforço significativo ([01:00:42](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.3xodksm4u8fi)). Rafael Leonardo assumiu o compromisso de, juntamente com Alexis, realizar um levantamento de esforço para decidir entre mover as contas atuais ou realizar o \*bootstrap\* de um novo conjunto de contas. Thiago Goncalves enfatizou a necessidade de isolar fisicamente os ambientes (incluindo S3 e ferramentas como o Metabase, que atualmente está fora do padrão na SCD) para evitar a dependência de ambientes despadronizados, além de mencionar dúvidas sobre a divisão dos contratos que atualmente estão unificados ([01:01:40](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.jscx8dn7rnwk)).

-----

**Alinhamento Legal, Transacional e Gestão de Riscos**: Thiago Goncalves ressaltou que a discussão trouxe clareza sobre as necessidades futuras de infraestrutura e do âmbito legal ([01:02:59](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.3kckcytay0g0)). No entanto, apontou que permanecem em aberto as definições sobre o que precisa permanecer na SCD, as políticas de compartilhamento de informações e as restrições transacionais (por exemplo, limitações para oferecer novos produtos a clientes da SCD). Thiago Goncalves observou que restrições legais e de permissões afetam mais o lado transacional do que o analítico de dados. Sobre os elementos que não deveriam estar na SCD mas permanecerão temporariamente, Thiago Goncalves afirmou que o time precisará assumir um determinado nível de risco em alinhamento com o setor Jurídico ([01:04:11](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.2n0svf6g66hv)). Rafael Leonardo e Thiago Goncalves concordaram que a complexidade do lado de dados e analytics é menor em comparação aos desafios transacionais enfrentados pela engenharia ([01:05:08](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.twkckomgu8jw)).

-----

**Próximos Passos e Estimativas de Prazo**: Rafael Leonardo informou que, juntamente com Alexis e Jefferson Schwantes, apresentará no mesmo dia a decisão final entre mover as contas ou criar novas contas dentro do núcleo da Fintech, além de fornecer uma estimativa do tempo de bloqueio necessário ([01:05:08](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.twkckomgu8jw)). Alexandre Keller Albalustro solicitou que essas informações e datas fossem compartilhadas no canal de comunicação da equipe para que pudessem ajustar o \*roadmap\* do projeto. Rafael Leonardo comprometeu-se a publicar o resumo (TLDR) do que foi acordado na reunião e atualizar a equipe sobre a revisão das métricas e prazos ao longo do dia ([01:06:17](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.9zm6zwlrhij2)).

-----

**Investimento com a Databricks e Encerramento**: Thiago Goncalves informou que a equipe possui US$ 200.000 patrocinados pela Databricks para investimento e sugeriu a possibilidade de alocar um perfil de SRE para acelerar o processo na camada de \*foundation\*, a depender dos prazos definidos. Jefferson Schwantes, Alexandre Keller Albalustro, Thiago Goncalves e Alexis Cvirkun Urbanskyy concordaram com o encaminhamento e o alinhamento atingido. Thiago Goncalves elogiou o avanço do grupo, destacando que esperava uma discussão mais difícil sobre a definição das contas e os pontos legais, mas que conseguiram alcançar um direcionamento satisfatório antes de encerrar a reunião ([01:06:17](https://docs.google.com/document/d/1Ly8E03fmn601IJQe7TIpmk40eRHx3M552dKJ8DlYmsM/edit?ouid=108913238464406425154#heading=h.9zm6zwlrhij2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=XF2Ub0a5YFXYOB9GUWzDDxIOOBEQAjIGCIoCIAAYBQg&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 20, 2026

## **Reserva para Reunião - Conta AWS Data - Transcrição**

### **00:01:23**

  

**Fabricio D'Morison Da Silva Marinho:** E aí, Alexandre?

**Alexis Cvirkun Urbanskyy:** Bom dia, pessoal.

**Fabricio D'Morison Da Silva Marinho:** Bom dia,

**Alexis Cvirkun Urbanskyy:** Onde?

**Fabricio D'Morison Da Silva Marinho:** Bom dia. Ja.

**Jefferson Schwantes:** Bom dia.

**Alexandre Keller Albalustro:** É, tá. Não, não, não, não estamos te ouvindo.

**Alexis Cvirkun Urbanskyy:** Ah,

**Alexandre Keller Albalustro:** Bom dia, Jefe.

**Alexis Cvirkun Urbanskyy:** Ah,

**Alexandre Keller Albalustro:** Tudo bem,

**Jefferson Schwantes:** Opa, bom dia. Tudo joia?

**Alexis Cvirkun Urbanskyy:** bom dia. Tudo bem? Graças a Deus. Tava no multo.

**Alexandre Keller Albalustro:** Alex? Você é de Foundation, né?

**Alexis Cvirkun Urbanskyy:** Aham. Sou aqui do time do Jeff.

**Alexandre Keller Albalustro:** Ah, legal. Seja bem-vindo aí,

**Alexis Cvirkun Urbanskyy:** Valeu,

**Alexandre Keller Albalustro:** ô Jef, eu falei aqui com o pessoal que a gente dá uns 5 minutinhos para esperar o pessoal entrar. O Thiago tinha confirmado das 11 ao meio-dia, tá?

**Jefferson Schwantes:** Não,

**Alexandre Keller Albalustro:** Eu até passei essa agenda aqui para vocês porque ele tinha pedido e é o

  
  

### **00:03:25**

  

**Jefferson Schwantes:** tranquilo.

**Alexandre Keller Albalustro:** tempo, né, teria essa disponibilidade na terça-feira e como a gente precisa aí,

**Jefferson Schwantes:** Uhum.

**Alexandre Keller Albalustro:** né, discutir, enfim, tomar uma decisão, eh, eh, enfim, estamos aí correndo para que a gente consiga fechar uma decisão e poder seguir em frente aí com o projeto Ja.

**Jefferson Schwantes:** Não, tranquilo. A gente a gente aguarda uns minutinhos.

**Alexandre Keller Albalustro:** Olá, P. Tudo bem?

**Felipe Dias:** Certo. Envia uma car aqui.

**Alexandre Keller Albalustro:** Aí, né?

**Jefferson Schwantes:** M.

**Felipe Dias:** Já tá com a mamã já. Amen.

**Alexandre Keller Albalustro:** Uhum. Deixa eu clicar aqui com Thago se se vai entrar.

**Rafael Leonardo:** Bom dia, jovens.

**Jefferson Schwantes:** Yeah.

**Fabricio D'Morison Da Silva Marinho:** Bom dia,

**Alexis Cvirkun Urbanskyy:** Ja.

**Alexandre Keller Albalustro:** beleza?

**Fabricio D'Morison Da Silva Marinho:** Ja.

**Alexandre Keller Albalustro:** Tudo bem? Diga,

**Jefferson Schwantes:** Угуm.

**Rafael Leonardo:** Bom demais.

**Alexandre Keller Albalustro:** pessoal, hoje eu mandei aqui mensagem pro Thiago. Vamos ver aqui se a a ideia ou o Thiago participar, tá? Eu não sei se o o Aurélio e o Zanão não confirmaram, tá?

  
  

### **00:05:52**

  

**Alexandre Keller Albalustro:** Mas eu acho que aqui a gente consegue discutir, né, com o Rafa aí, com você, Jeff e Alex,

**Jefferson Schwantes:** Угу.

**Alexandre Keller Albalustro:** pessoal que precisa no final das contas de vocês. Depois a gente leva isso pro para pro Aurel e pro Zan

**Jefferson Schwantes:** Beleza,

**Alexandre Keller Albalustro:** aí, Thaago, gostei do boné, chefe.

**Jefferson Schwantes:** hein?

**Alexandre Keller Albalustro:** Gostei do boné.

**Thiago Goncalves:** Ó, tá sabe quando eu é que eu uso boné,

**Jefferson Schwantes:** Eu

**Thiago Goncalves:** né? Para me inspirar é você. Ali

**Alexandre Keller Albalustro:** Caramba, se o seu boné é mais bonito, chefe.

**Thiago Goncalves:** geralmente eu uso boné, mesmo quando eu acordo atrasado entrar na reunião, não dá tempo de fazer nada.

**Alexandre Keller Albalustro:** É, eu não posso dizer eu mesmo, né, Thiago? Eu eu não tenho cabelo, então eu boto para esconder o a careca mesmo.

**Thiago Goncalves:** Ninguém percebe, né, ninguém percebe.

**Jefferson Schwantes:** não tenho mais problema também.

**Alexandre Keller Albalustro:** É

**Thiago Goncalves:** Essa é uma das grandes vantagens de ser careca.

**Jefferson Schwantes:** Eh,

**Alexandre Keller Albalustro:** verdade.

**Thiago Goncalves:** Muito bom.

  
  

### **00:06:55**

  

**Thiago Goncalves:** Muito bom.

**Alexandre Keller Albalustro:** Ô,

**Jefferson Schwantes:** Ка.

**Alexandre Keller Albalustro:** ô, Thiago, o aqui, ó, eu tava comendo com o pessoal, acho que a gente consegue eh dar dar início à nossa conversa, tá? Eh, o Aanão e o Aério não confirmaram, tá? Então qualquer coisa a gente pode aqui discutir e tomar ali uma decisão e depois levar pros pro conhecimento ali do Aurélio Zanão e, né? Enfim, mas acho que das pessoas aqui também que não vão participar, que não confirmaram ainda, foi o Albarello.

**Thiago Goncalves:** Eh, acho que tudo bem. Acho que podemos falar aqui depois. Aí, Jeff e Rapa, se vocês puderem sincronizar com com os Anon também,

**Jefferson Schwantes:** Угу. Угу.

**Thiago Goncalves:** sem problemas. Ah, eu tenho também um eu eu conversei um pouco com o Aurélio hoje de manhã, um pouco sobre isso, porque eu tava em outra reunião, a gente também já falou, então acho que também posso alinhar um pouco do que a gente discutiu e também já trago até uma visão da conversa ontem com a Camila.

  
  

### **00:08:01**

  

**Thiago Goncalves:** Acho que a gente pode já ter algumas respostas das dúvidas que a gente que a gente tem, que já nos ajuda a tomar algumas decisões aqui. Eh, então acho que dá pra gente aproveitar que acho que vai ser mais, acho acho que já tem mais caminhos aí amarrados do que eu imaginei até. Mas bora lá. Vamos, vamos começar, vamos gravar aqui, tirar as notas e a gente até compartilha com

**Alexandre Keller Albalustro:** Já está gravando, tá, Thiago.

**Thiago Goncalves:** eles. Boa, boa, boa, boa, boa.

**Alexandre Keller Albalustro:** Deixa eu compartilhar aqui. Opa, eu compartilhar aqui só o material. Eh, pessoal, não sei se todo mundo aqui já teve acesso ao material, tá? Eh, disponibilizei isso na sexta-feira passada no canal. Ah, ontem o Fabrício fez uma apresentação interna aqui pro, deixa eu só botar aqui, fez uma apresentação interna pro Team Data Platform e iPatform, né, sobre essa sobre esse tema aqui. Depois eu compartilho o link com vocês, se vocês quiserem, tá? Um material bem bacana ali do da explicação do do Fabrício sobre o datam.

  
  

### **00:09:13**

  

**Alexandre Keller Albalustro:** Então, deixa eu pular lá pros nossos cenários, tá? e a gente poder começar a nossa discussão aqui no final. Cenários, tá? Beleza. Ah, então a gente tinha feito a a discussão na semana eh do inerson, né? Então, ficamos de compartilhar um material, a nossa trazer a nossa proposta de arquitetura, né? E tinha algumas questões que a gente precisa tomar aqui, fazer uma decisão, né? Então, onde que vai ficar a nossa conta ou a nossa infraestrutura, né? É isso que a gente tem discutido. Tinha uma questão ali jurídica que até trouxe ontem no canal. Eu a ideia era tomar uma decisão aqui tentando isolar essa questão jurídica, mas o Thiago falou que tem aqui mais alguns pontos que trouxe aí, né, da conversa com a Camila. Então, basicamente a gente tinha definido aqui três cenários, né? cenário a que era uma conta eh eh fintec, a WS fintec com EKS vanila, um cenário eh B, onde temos a SCD data com núcleo, que já vem trabalhando lá com, né, fazendo a a migração do novo airflow lá e, enfim, trabalho que o o Edu tem tocado aí junto com o time de Foundation.

  
  

### **00:10:24**

  

**Alexandre Keller Albalustro:** E a gente tem um terceiro cenário da da Debess Fintec núcleo, tá? Então são esses três cenários que a gente tinha colocado e a gente colocou ontem, compartilhou no canal que a gente entendia que eh talvez faria muito sentido a gente seguir por um caminho, né, usando a WS Fintec com o núcleo, que é em linha com aquilo que o Aurelo tinha trazido no no naquela reunião do Imperson, tá? Aí o Rafa ontem trouxe alguns pontos. Rafa, se você quer discutir na saída?

**Rafael Leonardo:** Boa. Eh, eu posso comentar essencialmente? Deixa eu abrir minha colinha. Mas gente, quanto canal temporário com vocês, hein?

**Thiago Goncalves:** Rafa, a gente já aqui é somos todos infraestrutura e dados.

**Rafael Leonardo:** É isso, é isso. Eh, a gente, a gente deveria parar de usar canal temporário e começar a usar o canal do time,

**Felipe Dias:** Sim,

**Rafael Leonardo:** porque, enfim,

**Felipe Dias:** sim. M.

**Thiago Goncalves:** É uma boa sugestão.

**Rafael Leonardo:** mas exatamente, exatamente. Mas assim, acho que em linhas gerais, eh,

  
  

### **00:11:39**

  

**Fabricio D'Morison Da Silva Marinho:** Ja.

**Rafael Leonardo:** pra gente tem seis aspectos que são preocupantes no cenário C. Eh, e dois deles são três deles mais do que preocupantes são impeditivos. Eh, putz, primeiro eh o a dinâmica de airflow. E aí o o Edu e o Paulo eh estão mais próximos disso em conjunto com Alexis do lado de Foundation.

**Thiago Goncalves:** Ja.

**Rafael Leonardo:** Eh,

**Thiago Goncalves:** Что?

**Rafael Leonardo:** ela demanda ela não no que a gente tá usando atualmente, mas da forma que a gente pretende utilizar, ela demanda a instalação de CRDs dentro do cluster. Isso é um nome bonitinho para eh estender o cubernetes, estender as APIs do Cub. Isso afeta o cluster como um todo e pode acabar criando dependências pro cluster como um todo. Como o cluster é multitent, eh, a gente tá falando de criar dependências que podem acabar impactando a camada transacional. Putz, pra gente eh isso isso é isso é total não não eh não desejável. Eh, daí o segundo ponto eh, o uso atual do eh não só do aireflow, mas eh dos outros workloads que a gente tá colocando dentro do cluster de SCD data, eh ele essencialmente demanda durante a operação que a gente tenha algumas permissões de escrita no cluster.

  
  

### **00:13:03**

  

**Rafael Leonardo:** Então, putz, que eu possa dar um create pod que eu possa dar um create job, porque é via create job que eu vou disparar a execução de um de um job do airflow via Cai eh, em um cluster multitant expandi, né, multiten porque tem outras se 400, ela vai fumar suas aplicações lá dentro. Pra gente expandir a quantidade de pessoas com acesso de escrita no cluster é essencialmente também não desejável. Eh, daí tem eh um outro aspecto que eh também é eh importante de se levar em consideração, ainda falando exclusivamente de Cubernes, que é isolamento de de recurso. Então, eh, putz, essencialmente a gente não quer que um workload quer CPU intensive, por exemplo, eh, e aí tá sem limite de CPU configurado. É, use toda a CPU disponível dentro de um nó, principalmente agora que a gente tá usando nós maiores na plataforma e aumentou a densidade de conteriner por eh de contêiner por host, que um workload só tem a capacidade de exaurir recurso que tá sendo usado por todos os workloads, como eh em alguns casos eh workloads de dados são memory intensive, em outros casos são CPU intensive.

  
  

### **00:14:19**

  

**Rafael Leonardo:** Eh, em e bom, em alguns momentos talvez até poderiam ser GPU intensive, eh, pra gente, dado que a gente já conhece essa característica de largada, é desejável que a gente separe, mas para além disso, tem outros hard limits, que porque, né, enfim, gerenciamento de recurso, isso implica maior overhead operacional, mas a gente consegue lidar. Eh, mas gerenciamento de exaustão de recurso da conta, tipo, eh, endereço de IP dentro da subnet. a subnet do núcleo hoje tem uma limitação. Eh, endereço de eh endereço não, eh cotas que são níveis globais da conta, tipo criação de novos recursos. Eh, todos esses pontos levam a gente a querer fazer charging de workloads que serão grandes essencialmente, eh, para que eles não afetem outros workloads que são eh, que são menores, que são microsserviços. Um outro ponto que, putz, pra gente seria desafiador, mas esse é mais desejável do que eh um requisito forte como foram os outros três, eh segregação de custo. Tipo, hoje a gente consegue fazer segregação de custo simplesmente a partir da COM, eh usando um cluster multitant. Isso, enfim, é essencialmente eh aumentar bastante a complexidade.

  
  

### **00:15:35**

  

**Rafael Leonardo:** Ah, a gente entende que tem uma questão que você vai trazer os pelo menos updates e tal, que eh tem um tem um parecer jurídico entre compartilhamento de dados entre ACD e fintec para acontecer ou enfim isolamento e tal, mas eh acho que isso pra gente é muito mais isso pra gente não é um eh não é um requisito em relação ao uso ou não uso da conta da Fintec. eh, talvez seja mais um requisito sobre uso ou não uso da conta de SCD dados, eh, e entender se aquela opção deveria ser descartada com base nisso ou não. Eh, mas um outro ponto que pra gente também é eh pra gente também é eh problemático em um ambiente multitant é acesso de escrita cloud. Eh, putz, da put get object direto em S3 a partir de roles de pessoas. Eh, pô, enfim, tem eh algumas permissões que atualmente a gente consegue conceder de forma mais ampla em SCD data e em Bem Fácil, justamente por serem isolados, eh, ambientes isolados, que a gente não consegue fornecer em um cluster que é multitalenent, eh, para, enfim, garantir eh eh que a gente, enfim, não vai causar noise enigor no no eh em um contexto em detrimento de outro.

  
  

### **00:16:57**

  

**Rafael Leonardo:** Então, acho que essencialmente das três opções, eh, pra gente é muito mais interessante seguir com a opção A, que é um ambiente completamente dedicado e novo. E, enfim, a gente do lado de foundation, eh, com a diferença de que no A gente não estaria usando o EKS vanila, mas a gente pode usar um novo cluster do núcleon dentro da organization da Fintec, se usar as contas da CD for um problema. Eh, e aí a gente faz um expedite aqui no board para poder fazer tanto o bootstrap de uma conta quanto de um cluster novo. Eh, ou a opção B, que é reutilizar as contas de SCD. Eh, e aí, putz, se o problema é tá dentro da organization da SCD, a gente move a conta para organization da Fintec e faz um rename, tá tudo bem. Eh, enfim, para mim é o menor dos problemas, mas a opção C de usar um cluster multitalent e uma conta multitalent eh para rodar o workloads, que a gente sabe que são intensivos e e também São de, são cost.

**Thiago Goncalves:** M.

**Rafael Leonardo:** intensive.

  
  

### **00:17:59**

  

**Rafael Leonardo:** Eh, putz, de todas é opção mais desafiadora e menos desejável.

**Thiago Goncalves:** O, alguém quer reagir? Comentário do Rafa aí.

**Felipe Dias:** Não,

**Jefferson Schwantes:** Só só.

**Felipe Dias:** porque já já reagi ali antes, acho que a gente já colocou os pontos. Eu acho que o principal trava aqui é só em relação a SCD.

**Jefferson Schwantes:** Desculpa, Rafa, a gente acabou não falando sobre esse último ponto que tu sugeriu ali. É possível, seria possível mover a conta de SCD data da da organização SCD para organização fintec com baixo esforço?

**Rafael Leonardo:** Eh, vamos lá. Baixo esforço é uma definição eh muito forte,

**Jefferson Schwantes:** muito forte.

**Rafael Leonardo:** certoada. Exatamente. Eh, eu particularmente começaria uma conta nova, assim, acho que o trampo de investigação e etc, etc, etc. eh e acabar ficando elas por elas. Mais fácil começar com eh algo completamente novo do que essencialmente ter que

**Jefferson Schwantes:** Sim.

**Rafael Leonardo:** eh inventariar a comunicação cross account. Mas tem uma ADR em aberto, inclusive, onde a gente prevê eh unificar as duas organizações, mas manter contas separadas eh e manter biling separado, porque, cara, essencialmente o time de legal não entende o que que é uma WS organization.

  
  

### **00:19:26**

  

**Rafael Leonardo:** Tipo, o que eles entendem, o que eles trazem de requisito é workloads precisam estar separados. com contas a gente consegue garantir isso. Então assim, sobre se se sobre qual conta a sobre qual organization a conta tal é um problema, tá tudo bem, a gente move ela de organization e trata ela como uma conta da Fintec, vida que segue. Isso é uma possibilidade, assim, acho que na hora da execução, Jeff, a gente pode eventualmente avaliar, porque o que a gente precisa saber é se alguma das 30 contas que a gente tem, eh, e esse é o número de contas na WS que a gente tem no total, a gente tem, eh, um tr relationship em rows que eh dependa de um atributo que diz qual que é a organization. Honestamente, isso me surpreenderia, cara, num nível tipo astronômico. Eh, e então, falando de contas internas, esse é o levantamento. Eh, acho que, p\*\*\*\*, talvez dá até para usar aquele levantamento que eu tinha feito no cartógraphy para olhar para redes, eh, e estender a pergunta no new for para entender se tem um tress relationship nesse jeito, se não tiver completamente viável migrar de um lado pro outro.

  
  

### **00:20:39**

  

**Rafael Leonardo:** Eh, e aí o que a gente não tem visibilidade e a gente precisaria mapear com vocês é o que que a gente tem de parceiro externo que eh tem acesso direto às contas de ACD dad dados. Pelo que eu lembro, a gente não tem, mas precisaria confirmar, porque se esses parceiros tiverem fazendo referência para organizar ação, eh, no momento de se conectar na conta, essas pessoas também seriam impactadas por uma migração. Se esses pré-requisitos não existirem, eu imagino que eles não existam. Eh, cara, é o mesmo o que a gente fez nos processos de MNA, na acreditas até hoje, tipo, quando comprou a minuto, quando comprou a casas, quando comprou, p\*\*\*\*, sei lá, um monte de empresa que a gente comprou no meio do caminho e a gente trouxe as contas da WS para baixo da nossa cor, é a mesma coisa, brother.

**Felipe Dias:** Só ia comentar que, tipo, a nossa preocupação, na verdade, não é nem com a movimentação em si de de setup, mas em relação ao dado que tá nessas contas, tá? Eh, por conta de regulatório, tá? É, mas essa preocupação ali do que o pessoal tava eh falando de tipo assim, ah, quero reutilizar o que eu tenho ali no contexto DSCD, do que eu tinha levantado, principalmente em relação ao setup do overflow, né, de pegar e replicar o aprendizado que foi feito ali para tentar

  
  

### **00:22:01**

  

**Felipe Dias:** reduzir o retrabalho, tá? É mais essa preocupação do time assim, mas de resto eu acho que a gente tá alinhado em tudo aqui, tá? Eh, a a o único ponto de atenção em relação ao cenário a é que a gente gosta de autonomia, mas a gente tava até discutindo que algumas coisas que o núcleo que o CLIT gerencia seria interessante eh manter eh nessas novas contas, tá? Então, por isso que a gente eh até tava olhando mais ali pro cenário B, que eu acho que a única coisa que muda é só o EKS vanila para sendo gerenciado pelo núcleo. E aí até a provocação da Auréliia de tipo assim, a gente olhar para as limitações que tem ali no núcleo em relação a esse requisitos de dados e ver se a gente consegue ter um backlog para priorizar ou fazer alguma extensão ali para não desrespeitar ali os princípios da do Creditas, tá? Yeah.

**Thiago Goncalves:** Alguém mais quer reagir aí? Fala. Não sei se se tava com um cara que queria falar aquela hora, mas eu não sei se Sério?

  
  

### **00:23:09**

  

**Fabricio D'Morison Da Silva Marinho:** Na na realidade eu acho que acabou arrumando para uma coisa que eu acreditava que ia acontecer, porque eh quando a gente conversou ontem, o que tava pegando mais era a questão das organizações. Aí a gente moveu pro cenário C porque já resolvia em parte a questão da organização, mas eu imaginava que fosse dar treta usar as mesmas contas que já funcionam para pro Stagem hoje. Não que isso seja um absurdo, mas hoje não é viável da forma como foi feito na Creditos. Agora, se tiver na mesma org, resolvendo a questão do jurídico, mas se a gente vai estar no mesmo de um par de contas ou se vai criar outro par de contas, meio que na minha visão tanto faz, né? Eu preferia, nesse caso mais conhecer a visão do Rafa e parece que foi por esse lado mesmo. E para mim faz sentido, né? Tá feita aqui também, como o Felipe trouxe, facilite. a questão ali do time que o que que estão reclamando muito, que poxa, já fizeram todo o trabalho nessa CD, eh, tudo bem fazer um rename para dentro da Fintec, mas que tipo não tivesse tanto retrabalho, né?

  
  

### **00:24:11**

  

**Fabricio D'Morison Da Silva Marinho:** Retrabalho sempre vai ter algum, né? Mas não, tipo, de 8 para 80, já facilita a vida do time também. Então, tipo, converge para um cenário que fica relativamente bom pra data, relativamente bom pra foundation e relativamente bom pro jurídico,

**Alexandre Keller Albalustro:** Eu

**Fabricio D'Morison Da Silva Marinho:** né? 100% perfeito não, mas eh me parece o melhor cenário também.

**Alexandre Keller Albalustro:** só tenho só um ponto, Rafa, só para ver se eu entendi. Eh, independente aqui, né, se vai ser um um vanil, não vai ser um EKS vanila, vai ser um um núcleo, né, de certa maneira customizado, sei lá. Eh, e e esse núcleo a gente ainda conta com o suporte do de foundation, certo, né? a gente não vai precisar manter ou ou ou enfim, sustentar isso, né? Vai ter o suporte em vocês, né?

**Rafael Leonardo:** É, não vai ser esse vanila, será um um window do núcleon.

**Alexandre Keller Albalustro:** Tá boa.

**Rafael Leonardo:** E aí? Sim, a gente vai atualizar, a gente vai.

  
  

### **00:25:02**

  

**Alexandre Keller Albalustro:** Tá legal. Perfeito.

**Thiago Goncalves:** Vai ser a expansão de foundation agora.

**Fabricio D'Morison Da Silva Marinho:** Eh,

**Jefferson Schwantes:** e e e o que o que é bom pros dois, né? Porque assim, se vocês tivessem o EKS vanila,

**Fabricio D'Morison Da Silva Marinho:** อ

**Jefferson Schwantes:** talvez vocês tivessem até mais eh poder para administrar o ambiente, em contrapartida, vocês iam ter um operacional para sustentar. E pra gente era ruim, porque a gente teria que eventualmente em algum momento dar algum suporte para vocês de algo que não é padronizado. Então assim,

**Alexandre Keller Albalustro:** Exato, exato, Jefe.

**Jefferson Schwantes:** eu acho que eh não não é,

**Alexandre Keller Albalustro:** E e a gente desculpa, pode te

**Jefferson Schwantes:** eu acho que manter o núcleum é justamente um um ambiente comum aos dois, em que a gente consegue enquanto time eh dá continuar mantendo o suporte, atualização e tudo mais. E vocês também têm condições de de continuar usando a plataforma. M.

**Alexandre Keller Albalustro:** boa. É que a o cenário a a gente estava meio preocupado com isso, né?

  
  

### **00:25:54**

  

**Alexandre Keller Albalustro:** O o vanila, você tem uma autonomia,

**Fabricio D'Morison Da Silva Marinho:** M.

**Alexandre Keller Albalustro:** mas em contrapartida a gente teria que ter essa, né, manter e tal. Isso cria um certo, uma preocupação no time. A gente não tem esse expertise que vocês têm em, enfim, em gestão ali de desse tipo de de ferramenta. Então, pô, acho que a gente tá indo num caminho bem bem bem bem legal.

**Fabricio D'Morison Da Silva Marinho:** tá? Eh, até nessa conversa sobre autonomia, eh, que não sei se eu vou falar é uma dúvida, mas é algo que eu sempre quis falar, né? Porque realmente, eh, eu me sinto mais confortável com essa ideia da gente poder reutilizar uma coisa que já é padrão paraa empresa, né? É, até por conta do suporte que a gente ganha, realmente todo time daqui de dentro reclama de capacity, né? E eu como como de lei, vou reclamar também que o time de dados eh eh possivelmente ficaria muito eh mais atareessado do que já é com uma responsabilidade a mais, né?

  
  

### **00:26:49**

  

**Fabricio D'Morison Da Silva Marinho:** Então reaproveitar o que é padrão é bom. Porém, contudo, todavia, né? Eu sempre percebi, esquecei de falar que o Creditos ainda não tem um suporte bom para dados, que ele de fato foi feito para aplicações de back end. Tanto que quando eu entrei aqui na Creditas eu li as docs falou: "Olha, stateful 7 é uma péssima prática". Como foi uma péssima prática para dados? Não é? Praticamente toda a aplicação de dados precisa de PVC, a gente tem tipo set, etc e tal. Mas aí eu entendi o cenário. O que me preocupa é nesse cenário que a gente não tem autonomia, mas ganha tudo padronizado. Eh, e talvez esse backlog demore muito a se estender, que eu já tô há dois anos aqui a gente conversando sobre esse backlog estend ele não estende, né? E se amanhã o eh eu precisar de algo além do airflow, porque o airflow, beleza, é o ponto imediato, né?

  
  

### **00:27:35**

  

**Fabricio D'Morison Da Silva Marinho:** Mas e se amanhã a gente desistir da conflant, eu precisar instalar um cluster casca no Cubernx? Se amanhã eu quiser ter um Airbite instalado no Cubernet, que são ferramentas comuns de dados, e isso começar a se estender, né? Eh, o quanto que esse padronizado vai me atrapalhar, porque não foi feito para isso, sabe? Ah, tanto que há algum tempo atrás eu até trouxe ali com o Felipe uma conversa no canal de DevOps sobre Argo CD, fazer o gerenciamento dessas aplicações mais por assim customizadas e que o Credit não tá preparado, né, já que são, né, soluções para lidar com essa vistação de aplicações de Cubernetes, né, e, hã, enfim, Rafa, eh, é isso que eu queria colocar, sabe, Quando a gente falou de cá vanila, aí já vai me bater na cabeça argo CD, mas agora não vai ser cá vanila. Então não sei o quanto de autonomia a gente vai ter para lidar com as eh comoitas não dá suporte e eu não sei até quando ele vai começar a dar, sabe?

  
  

### **00:28:42**

  

**Rafael Leonardo:** Pô,

**Fabricio D'Morison Da Silva Marinho:** Fala aí.

**Rafael Leonardo:** eh, cara, o nome disso é tradeoff. Eh,

**Fabricio D'Morison Da Silva Marinho:** Uhum.

**Rafael Leonardo:** essencialmente o que que a gente eh prioriza olhando pro longo prazo,

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Rafael Leonardo:** tipo, a gente prioriza, por exemplo, eh, putz, poder escolher exatamente quais componentes a gente quer usar intracub, eh, ou eventualmente a gente, eh, topa, se adequar para entender o que que a plataforma oferece. Eh, não consigo te garantir que a gente vai conseguir usar o Argo ou um KFC dentro do Cubernetes, por exemplo. ao mesmo tempo, eh, putz, antes de rodar o CAFCA no Cubernetes, por que não o MSK, por exemplo, que é eh que é um serviço gerenciado de K, fica, gerenciado pela própria AWS,assim como o EKS também é, tipo, a gente não roda o Cubernets com COPES ou sei lá, bate o binário lá no no site da da no site do Cubernetes e sobe o o cube na mão. Então, eh, enfim, essencialmente, eh, essencialmente uma escolha de o que que eventualmente o time entende que no longo prazo vai ser mais sustentável.

  
  

### **00:29:47**

  

**Rafael Leonardo:** Eh,

**Fabricio D'Morison Da Silva Marinho:** Mhm.

**Rafael Leonardo:** por ex e assim linhas gerais, a gente sabe que última instância eh quando a gente tiver um um incidente eh que tá sendo causado, por exemplo, por um problema no Cubernetes, eh, pô, posso estar sendo muito pessimista aqui, mas quando isso acontecer e não é questão de si, é questão de em quanto tempo, eh, obviamente, eh, o, o time de dados por conta o time de data platform conta de especialização, tem menos skill do que o time de foundation para poder apoiar nisso. Mas se não é uma instalação do núcleo, ou seja, a gente não conhece os componentes que estão rodando lá dentro,

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Rafael Leonardo:** eh o nosso tempo de reação, inclusive é comprometido ou até o que a gente tem de medida prévia para evitar uma perda de dados, eh, também é comprometido. Então, tipo, cara, assim, uma escolha. A gente quer ter um SRE, por exemplo, ou um profissional com skills de SRE dentro do time de data platformões ao longo do tempo que vai fazer com que, por exemplo, quando a gente perca um nó, um stateful set que foi montado naquele nó, usando storage do nó, eh, não vai gerar uma perda de dados para acreditas?

  
  

### **00:31:01**

  

**Rafael Leonardo:** Eh, se a resposta é não, eh, essencialmente a gente não consegue apoiar não usando o núcleum, eh, e não sendo opinionated em relação ao tipo de workload que pode rodar ou não dentro do cluster, que isso não vai acontecer. Dando um exemplo, pega no exemplo do próprio airflow, eh,

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Rafael Leonardo:** o airflow as o airflow helm shart golden pep, ele roda usando stage full 7, só que ele roda usando stage full 7, que monta o volume no próprio nó. Eh, se a gente perde o nó e a gente trata nó como gado e não como pet e nas instalações do núcleo, a gente perde aquele volume de dados. Eh, putz, talvez pro airflow que tá só orquestrando eh pipeline de transformações, isso não seja um problema, mas eh num contexto em que eu precise armazenar esses artefatos em disco, usar stateful 7 é um problema assim. E no caso do Airflow, a gente conseguiu contornar em conjunto com o Edu, convertendo ele para um deploiment. Eh, assim, por não ter alguém especializado em sre dentro do time para tomar esse tipo de decisão, eh, e por estar usando uma plataforma que forçava a pensar nesse tipo de escolha, a gente conseguiu encontrar em conjunto uma alternativa, eh, que não necessitava de uma extensão na plataforma, eh, ou seja, suporte a street full set para rodarfow, eh, mas que vai permitir quando a gente tenha um problema no sei lá, no cubernet, perca uma região ão, percumazê ou qualquer coisa do gênero,

  
  

### **00:32:33**

  

**Rafael Leonardo:** que a gente não tenha uma perda de dados ou que a gente consiga reconstruir as coisas sem eh sem eh sem qualquer tipo de prejuízo ou sem qualquer tipo de contexto adicional eh pro time de data platform e sem qualquer tipo de eh de onde essencialmente tá sustentando o fruto de uma escolha que eu não fiz pro time de fan.

**Fabricio D'Morison Da Silva Marinho:** M.

**Rafael Leonardo:** eh continuar usando o núcleon e discutindo sobre o que a gente tem de limitação, como o Edu fez no caso do Airflow, por exemplo, é o que faz a gente melhorar o núcleon eh em linhas gerais, tipo o E e aí você trouxe o ponto do Argo, por exemplo, eh, de forma ampla, usar o Argo no contexto da Creditas, eh, no contexto do núcleo, eh, é conflitante com as responsabilidades do Ciditas atualmente e é conflitante, inclusive com refactor que o O time de data pl devex tá fazendo nesse momento no Citas, que é putz, a dinâmica de deploy hoje assim, agora a gente vai mudar, a dinâmica de deploy vai ser assado. Eh, mas a gente continua assumindo que ela funciona do jeito que ela funciona hoje e consequentemente a gente não usa o Argo, eh, para que a gente consiga oferecer capacidades, inclusive eh, que o Argo traz e inclusive até capacidades que o Argo não traz e para todas as aplicações que fazem parte da plataforma.

  
  

### **00:33:59**

  

**Rafael Leonardo:** Eh, a gente, enfim, talvez precise combinar uma interface eh mais adequada para fazer feature request ou talvez para se aprofundar mais eh nas necessidades que o núcleon e o Citas não conseguem atender atualmente. É, até no caso do do Airflow, pegando o Edu de novo como exemplo, eh ele e o Alexismapearam e uma prática que a gente tinha no deploy do Airflow e tal, eh, que o Edu até tinha comentado que o uso do Argo resolveria, mas que putz, essencialmente não era um problema, eh, não era a falta do Argo que tava causando aquele problema ou não era o Clitas que tava causando aquele problema. Era essencialmente que a gente não tinha entendido exatamente como encaixar aquele pedacinho dentro do Creditas. Aí, putz, quando o Alexis ajudou o Edu com isso, a gente conseguiu configurar uma pipeline que não precisava fazer clitas delite para fazer clitas deploy. Eh, acho que sim, o problema, na verdade aqui em as mais gerais me parece ser o fato de que a gente tá tentando usar uma plataforma que não foi criada pensando em uses de dados e a gente não tem eh um ritual, um canal, eh uma forma eh combinada de discutir features e quests e eventualmente até se aprofundar em problemas que eh que o time tá entendendo que geram atrit eh como parte da escolha AB, é que é um mix da escolha A,

  
  

### **00:35:28**

  

**Rafael Leonardo:** é a escolha A, só que não s vanila, quicks eh versão núcleon. E acho que isso precisa vir eh isso precisa vir acompanhado de uma mecânica de priorização para eh demandas ou enfim eh eh capacidades eh ou necessidades, enfim, do time de dados. Acho que o exemplo, o exemplo do Edu e do Alexisé um excelente exemplo de que com ajuste de comunicação a gente consegue sair do outro lado, consegue entender o que que E eu travei. Vocês estão me ouvindo?

**Fabricio D'Morison Da Silva Marinho:** Tam. Tam.

**Rafael Leonardo:** Eh,

**Jefferson Schwantes:** Sim.

**Rafael Leonardo:** com ajuste de comunicação, com ajuste de processo, a gente consegue sair do outro lado. Se a gente quer entender como escala isso para todo o time de data platform e para todo o time de foundation. Eh,

**Fabricio D'Morison Da Silva Marinho:** M.

**Rafael Leonardo:** mas enfim, acho que essencialmente eh eh cara rodar o KCA dentro do Cubernets, por exemplo, eh se a gente for esbarrar em preciso de um stateful set, eh acho que antes, talvez a gente se pergunte se a gente quer rodar o Kafk no Cubernex, porque assim como a gente não quer rodar o cube, talvez a gente não queira rodar gerenciar eh,

  
  

### **00:36:33**

  

**Fabricio D'Morison Da Silva Marinho:** อ

**Rafael Leonardo:** p\*\*\*\*, como é o nome do bagulho? aquele cinca de de pô, tem eh ninguém que eu conheça que rodaca dentro de casa gosta de rodar cáca dentro de casa. Então, tem algumas escolhas que a gente precisa fazer antes, mas essencialmente eh um bom combinado de processo de de comunicação me parece diminuir parte desse atrito que você descreveu. Yeah.

**Fabricio D'Morison Da Silva Marinho:** Tá? Eh, quando eu falei do casco, era só um exemplo de deploy, tá? Eu quis colocar qualquer aplicação das taques de dados que precisasse, mas tranquilo, eu entendi. Basicamente seria ter uma transformar isso numa iniciativa formal, né? Porque enfim, eu cheguei agora em data plataforma, posso estar errado, mas eu senti que aquela interação do Edu com plataforma, apesar de ter uma uma meeting, parece que um tanto que ã recorrente, não era exatamente uma coisa formal entre os times, sabe? um desenvolvimento, uma iniciativa, algo assim, um projeto.

  
  

### **00:37:32**

  

**Fabricio D'Morison Da Silva Marinho:** Mas tranquilo, entendi,

**Thiago Goncalves:** É,

**Fabricio D'Morison Da Silva Marinho:** Thiago.

**Thiago Goncalves:** eu acho que aqui Só trazendo alguns pontos em relação a isso. Eu acho que primeiro gosto do ponto da gente criar um canal direto aqui, né, de priorização e e evolução. Acho que até ontem no papo que a gente teve eu comentei um pouco sobre isso, né, quando a gente foge. Acho que foi quando a gente tava falando de usar núcleon ou não, né?

**Fabricio D'Morison Da Silva Marinho:** Mhm.

**Thiago Goncalves:** Se a gente foge do núcleo, a gente tem um caminho fácil, uma válvula de escape, tipo, ah, tudo bem, eu tenho uma alternativa a isso, então eu não vou lá ficar enchendo o saco do Jeffersonele priorizar isso para mim. Então, forçar um pouco esse tipo de coisa ajuda a gente a fazer com que dentro foundation evoluam, porque a gente não tem alternativas. Eu acho que é gerar um pouco de fricção no processo para que a gente evolua como um todo como companhia. Acho que esse é um ponto.

  
  

### **00:38:30**

  

**Thiago Goncalves:** E tem um outro ponto também aí, Rafa e Jeff, só para pra gente alinhar também. Eu sei que vocês também estão pensando em maneiras de conseguir fazer com que o ambiente de foundation seja mais propício à inerce de modo geral. Eh, então também acredito que haja um um cenário aqui que vem alinhado, eh, que em determinados momentos o próprio time de dados também possa, eh, e dependendo da urgência fazer algum tipo de inercer, ainda mais se a gente tiver em um ambiente mais isolado aqui, eh, com um núcleo próprio, não correndo o risco de impactar ali toda todo o transacional isso também dá um pouco mais de segurança ali de verdade nesse nesse sentido. Да.

**Felipe Dias:** Ah, então o que eu ia comentar, eh, ti é que a gente já tentou em várias estratégias de priorização, de comunicação e etc foundation que fracassaram assim. Eh, eu tô sendo bem pragmático aqui sobre o histórico. E eu tô pensando que talvez o que faça sentido pra gente é tentar levar mais o nosso backlog ali pra PI Planning e fazer o combinado desde o início de que, tipo assim, olha, essa frente aqui vai ser priorizada junto com foundation porque é estratégica para Credit.

  
  

### **00:40:05**

  

**Felipe Dias:** Okay. entende? Eh, eu acho que talvez seja um fluxo que faça mais sentido assim, porque quando a gente fala assim: "Ah, tem um canal com fundete, já teve, tem uma pessoa dedicada eh de s em dados, já teve eh ter cerimônias, sei lá, eh, no um a um, né, igual o Edu teve ou igual o Edo tá tendo, né, Foundation, eu já tive, outras pessoas já tiveram, tipo, isso não escala. Ah, então eu tava pensando mais de a gente pensar em estratégias mais nível acreditas, mesmo assim, olhando pro para onde acreditas que quer chegar e o quanto que a gente precisa juntar dos times, sabe? M.

**Thiago Goncalves:** Mas não, não sei. Eu entendo queim pode ter tido dinâmicas que não funcionaram para ambos os lados. Acho que tipo não tem aqui um um culpado ou alguma coisa do tipo. Eh, mas eu não é natural que esses temas vão ser discutidos na PR Planning. Eh, o que a gente precisa pensar numa dinâmica e numa forma de trabalhar que que na realidade não chegue na PI Planning e lá que a gente discuta tudo.

  
  

### **00:41:29**

  

**Thiago Goncalves:** Então isso tem que ser um pouco mais orgânico assim, sabe? Eh,

**Rafael Leonardo:** M.

**Thiago Goncalves:** eu vou ser bem honesto, eu não, a o que a gente possa pode fazer é uma retro discutir, pô, porque essas coisas não deram certo no passado. Ah, e colocar o elefante na mesa. Putz, a gente parou de pedir, a gente não se sentiu escutado, a gente tinha alternativas e fomos seguindo nas alternativas e forçando menos. Então, tipo, tem vários cenários. Aí eu acho que o que a gente pode pensar é como a gente faz com que isso funcione, qual é o caminho pra gente fazer com que isso eh funcione bem, né? E eu acho que também eram cenários um pouco diferentes. Na época, sei lá, a gente tinha 10 pessoas em dados e 900 engenheiros. Eh, se eu fosse a pessoa de foundation que tivesse priorizando as coisas, eu nunca viria priorizar nada para dados. eh, muito provavelmente olhando paraa otimização de de time, olhando paraas necessidades e até pro nível de imaturidade, né, do da missão principal que que o time tinha.

  
  

### **00:42:52**

  

**Thiago Goncalves:** Então, eu acho que também é outro momento agora para fazer esse negócio funcionar assim. Eu acho que lembro de várias coisas que a gente já tentou no passado mesmo, de ter pessoas dedicadas, de ter pessoas sem eh, as coisas nunca funcionaram. Mas sendo bem transparente também, eu tenho um pouco de dúvida se, e aí fazendo a meia culpa, se a gente como dados naquele momento tinha maturidade de saber tudo que a gente precisava. Eu acho que a gente tá muito mais maduro nesse sentido agora do que no passado. E as discussões evoluem, vão evoluir com mais naturalidade. Então, acho que eu acho que a gente precisa acreditar no processo ainda, eh, para que ele funcione, assim, sendo bem honesto. E o processo de PI Planning,

**Rafael Leonardo:** M.

**Thiago Goncalves:** sendo bem honesto, dependi aqui do dos processos padrões de produto PPMA. Eu confesso que eu sou mais cético eh do que uma boa organização com o honor único. Aqui eu acho que sim, a gente precisa colocar um nome e um owner específico que vai ficar fazendo essa ponte que vai gerenciar esse tipo de backlog.

  
  

### **00:44:05**

  

**Thiago Goncalves:** Eh, porque se se a gente não tiver uma pessoa que tá perseguindo esse tipo de coisa, na prática, isso não vai andar. É independente se a gente levar para PI Planning ou não, quantas coisas vai para PI Planning e morrem no meio do caminho, né? Acho que não é não é lá que vai resolver o problema. Eh, o caminho que a gente construir para chegar lá bem alinhado e com uma estratégia clara do que é necessário de de evolução e os tradeoffs eh de escolhas para priorização. É isso que vai resolver o problema, na minha visão.

**Rafael Leonardo:** Eh,

**Felipe Dias:** É, o que você propôs da retro? eu, só para reagir, eu acho que o que eu tive propô é uma boa. Mas único ponto é só a gente pegar o que a gente já tem de aprendizado, o que a gente tem como nesse fluxo e tentar fazer alguma coisa que faça mais sentido assim pros dois times.

**Thiago Goncalves:** Sim. Fala aí, Rafa.

**Jefferson Schwantes:** Eh, acho que vamos,

**Rafael Leonardo:** Ah, eu ia dizer que M.

**Jefferson Schwantes:** vamos tentar, eu ia sujeiro, vamos tentar seguir a ordem aqui, porque senão eu quero reagir pelo menos o ponto também aqui.

  
  

### **00:45:17**

  

**Alexandre Keller Albalustro:** Por favor,

**Jefferson Schwantes:** Vai lá,

**Alexandre Keller Albalustro:** Je por favor.

**Jefferson Schwantes:** Paulo. Acho que o Paulo.

**Paulo Haddad:** Oi, pessoal. Bom dia. Eu tava, eu vi que vocês estavam conversando, é que eu tô em outra aqui, tá? Por isso que eu tô meio meio eh desconexo com a conversa. Eu queria reagir a um negócio atrás, lá mais atrás, que quando vocês estavam conversando a respeito do de ser um núcleo também, né? Eh, eh, eu acho que tá consenso que o os núcleons não têm não foram feitos para para as aplicações de data,mas eu tô gostando da conversa porque finalmente alguém vai olhar pra gente um pouquinho e vai conseguir ajustar eh pras nossas C'est E eu acho que eh nada impede, eh o ponto aqui que eu queria colocar eh nada impede de desse ser um segundo tipo de núcleo, onde o primeiro fica voltado à aplicação e o segundo fica voltado a ferramentas que nem a gente instala. Essas são para duas finalidades diferentes, porque eu acho que hoje a gente costuma fazer deploy de algumas algum algumas aplicações que eh bom, do lado de de de IAtem os modelos de machine learning, né?

  
  

### **00:46:37**

  

**Paulo Haddad:** E do nosso lado de engineering pode ter o aireflow, pode, né? Tem tem a gente como dados tem essa coletânia de essa essa fauna, né? Mas teve um núcleo eh voltado para cada finalidade, vamos dizer assim, eh permite com que a gente cubra um um espaço amostral maior de de ferramentas. Então, acho que vai ser mais adequado do que só com o mesmo tipo de núcleo, que é o que é hoje. Então, eh, esse é o meu comentário, assim, a gente ter dois dois núcleos, um cada um voltado para um uma finalidade vai ser melhor pra empresa, pra gente, pros times como um todo que só tem um som. is

**Thiago Goncalves:** Beleza.

**Jefferson Schwantes:** Boa. Eu eu ia eu ia comentar aqui a respeito da da priorização, tá? Eu eu entendo ali quando o Felipe traz a dor do do passado, mas eu também de fato enxergo que a gente tá num outro momento aqui, tá? Eu acho que o simples fato da gente tá aqui as duas áreas, ter desenhado alguns cenários, discutido e procurado cada um flexibilizar um pouco pra gente se encontrar no meio do caminho aqui para fazer algo que faça sentido pros dois, já é um movimento eh que demonstra um pouco disso, né?

  
  

### **00:47:56**

  

**Jefferson Schwantes:** Além disso, o próprio Alexisaqui que chegou há pouco mais de 3 meses aqui, logo que ele chegou, a gente aproximou aqui também do time para poder apoiar e ajudar ali a a evoluir o o airflow, tá? Eh, na semana que a gente teve no Imperson, a gente teve uma reunião lá com o Ricardo falando um pouco de um projeto que a gente tem pro ano que vem, que muito provavelmente de reestruturação na rede, e a gente meio que mostrou o draft daquilo que a gente eh gostaria de fazer ano que vem e inclusive apareceu aqui o tema do databics, né, de como que a gente vai estruturar. Então assim, para nós já tá muito claro que essa é uma das prioridades, tá? Não só pro time de data, mas que também é uma missão dada aqui também. Ricardo para para Foundation. Então, nesse sentido, independente da gente já ter passado eh a planning aqui do Q4, a gente sabe que tem começar um trabalho em conjunto agora, né? pros próximos, quando a gente fazer falar do Q1, do Q2, do ano que vem, super concordo que a planning é o momento da gente, quando tiver uma iniciativa em conjunto que depende de duas áreas, a gente tem que chegar para planing, muito alinhado com aquilo que a gente Why?

  
  

### **00:49:05**

  

**Jefferson Schwantes:** vai puxar em conjunto. Mas falando agora de Q4, acho que o que a gente tá trazendo aqui em termos de proposta em conjunto é já considerando que a gente vai priorizar o Alexisvai ser a pessoa aqui que vai estar por foundation e puxando esse backlog aqui. Obviamente não vai puxar tudo se tiver algo que vai cair para developer experience para mas ele vai trazer os itens para dentro de casa para que a gente possa priorizar assim como os itens que tiver em PE, tá? Então, eh, eu queria deixar bem claro que em termos de priorização, isso não vai ser um problema agora, tá? A gente vai, eh, trabalhar junto aqui para poder fazer essa entrega.

**Alexandre Keller Albalustro:** Boa. Eh, eu ia até comentar aqui um ponto, mas o Thiago já falou tudo, o Jeff já falou tudo. Eu acho que aqui a é é uma questão, uma mudança de de comportamento aqui de ambos os times. Nós estamos decididos aqui, né, eh, de trabalhar junto para resolver isso. Temos o Thiago aqui como nosso nosso representante, nosso líder, tem o o Fabricio,né, que que líder de de Foundation.

  
  

### **00:50:05**

  

**Alexandre Keller Albalustro:** E obviamente existe uma uma convergência aqui da da dos interesses de com data bricks e a gente trazer isso. Então eu super entendo, sei, confio que Foundation tá aqui super eh de prontidão aqui para nos ajudar, tá? Então acho que isso é bacana. A gente tá num momento diferente também. Vejo dessa forma. Para dar continuidade aqui, eu acho que a gente tava discutindo a questão da da nossa solução, né? E eu acho que o Rafa trouxe aqui alguns pontos. Então a gente acho que a gente tá convergindo, então para ter uma uma conta, né, com onde a gente vai ter esse núcleo com essa com esse a evolução do de Foundation vai dar para esse novo núcleo aqui para permitir que a gente consiga ter as capacidades aqui de os workloads, enfim, tudo que a gente tem aqui em data e atendido. E isso é é super importante. E também o Rafa também colocou um ponto importante que eu acho que isso é legal até pra gente quando data plataforma a gente capacitar as pessoas aqui para ter ou pelo menos uma pessoa com essa capacidade ali de entender mais a parte de o tema de s, né?

  
  

### **00:51:05**

  

**Alexandre Keller Albalustro:** a gente já tinha no passado o Denis, que era um cara que sabia, saiu. Acho que a gente precisa investir aqui no capacitar uma pessoa para acho que é isso ajuda. Hoje temos o Edu, talvez seja a pessoa mais pronta aí e eu acho que tô trazer essa eh essa interação entre o Alexise o e o e o Edu aqui vai vai fortalecer isso, mas eu acho que a gente tá convergindo aqui para uma solução que eu acho que seria esse cenário a considerando esse núcleo eh aperfeiçoado aí.

**Thiago Goncalves:** Beleza? Eh, fechou. Depois a gente só alinha no assíncrono se faz sentido a gente puxar um alinhamento do processo e afins, tá? Mas aqui só para pra gente pra gente voltar pro tópico principal. Eh, então a gente tá indo pro cenário A com o núcleon, correto?

**Alexandre Keller Albalustro:** Correto.

**Thiago Goncalves:** tá beleza? que aí aí aí.

**Alexandre Keller Albalustro:** й

**Thiago Goncalves:** Beleza. Então posso, já que a gente chegou aqui no no consenso de onde a gente vai, eu acho que é mais a gente bater ali também com com o Renato Zannon,com com Aurelio Saraiva,a gente pode usar aquela trades.

  
  

### **00:52:19**

  

**Thiago Goncalves:** Eu já vou trazer o contexto de SCD com que eu conversei ontem com a Camila, tá? Eh, na prática a gente não sabe, a vida é triste, sofrida e eles não me ajudaram muito, mas eu consegui entender algumas coisas, tá bom? Eh, a gente, eu tô tentando convergir com uma visão com legal, que é dentro da SCD, eu preciso ter o mínimo de coisas necessárias, tipo, e aí meu ponto ali com, eh, acho que eu caí. Não, não caí não. Meu ponto lá com eles foi, Camila, beleza? Todas essas questões, a gente vai trazer as informações e afens tem muita coisa que a gente acha que não faz sentido, que vocês não vão conseguirem responder, porque a gente deveria partir do princípio que a resposta deveria ser o que eu deveria ter na SCD, tipo vinda de ligo, o que que é o mínimo necessário de est dentro da SCD. E a gente começou a discutir em cima disso, tá? E legal tá com uma visão aqui que eles estão fazendo para mim que é a gente hoje não tem contrato entreco, e que na realidade eles querem eh entender e tão trabalhando para entender qual é o mínimo necessário que eu preciso ter dentro da ECD do ponto de vista regulatório.

  
  

### **00:53:48**

  

**Thiago Goncalves:** É, e como o que não é necessário eu ter ali, eu amarro via um contrato com fintec e com as restrições necessárias em relação a esse acesso à informação, aos dados e afins. Ah, até aproveitando o papo com o Aurélio hoje de manhã e tocando um pouco nesse assunto, ele falou que ele tava até fazendo um mapeamento. Não sei, Rafa, se você ou Jeff tem contexto de tudo que tá na SCD, que não deveria estar na SCD e na realidade deveria ser migrado da SCD. Então, também como estratégia de engenharia, eu entendo que a gente tá em eh minimizar o que existe hoje dentro da SCD, deixando só o que é eh essencial. Dado esse contexto e que haverá uma necessidade de ter eh uma uma parte ainda da infraestrutura da Creditas na SCD. Dados também não é um universo à parte. Então, DAS também vai precisar ter um um ambiente mínimo dedicado à SCD, a conta da da SL, porque o que a gente descobrir ali que vai precisar ficar extremamente isolado, vai ficar extremamente isolado dentro do ambiente da RCD.

  
  

### **00:55:09**

  

**Thiago Goncalves:** E aí o que que vai ser definido via contrato? Vai ser o que que a gente vai precisar, eh, de fato, como que a gente vai compartilhar essa informação com a Fintec. O ponto é, se a estratégia da de engenharia avançar para minimizar o o uso da SCD, mantendo só o que é necessário, a necessidade de ter do lado analítico unificação de informação para tomada de decisão do ponto de vista de negócio e afins, ela vai reduzir drasticamente também. Então, olhando para uma visão de praia lá paraa frente, o que que vai acontecer? É, provavelmente eu vou poder ter um ambiente praticamente scd completamente isolado do ponto de vista de dados, porque muito provavelmente eu não vou precisar das informações de lá, ou se eu precisar eu vou ter mecanismos de como compartilhar isso, seja anonimizado e afins, com FITEC, com um processo padrão. Eh, então, ah, eu acho que assumindo isso como uma verdade, e é o que Legal vai precisar, eh, e é o que legal vai buscar, na prática, a gente vai precisar de um ambiente scd eh, isolado, que depois a gente vai definir como que vai ser o compartilhamento da informação ali.

  
  

### **00:56:30**

  

**Thiago Goncalves:** O que a gente não vai ter num primeiro momento é é esse ambiente completamente isolado. Eu falo assim, só com o que é essencial ali do RCD, porque isso vai precisar ser feito um plano com engenharia de migrar parte do que tá hoje dentro da ED paraa Fintec, que aí eu entendo que é um plano que o Aurélio tá começando a a puxar. Todo o resto vai ser amarrado via contrato. Então, por exemplo, cobrança hoje, eh, SCD precisa compartilhar informação com um time de cobrança, porque a SCD precisa do dado que tá, a fintec precisa cobrança fica na fintec, aí toda parte de cobrança precisa ter as informações que vem da SD dele. Como que isso vai ser amarrado? vai ser amarrado via contrato. Então, a Fintec vai ser responsável por fazer a cobrança da SCD. Eh, então no futuro o que eu vejo aqui muito claro para mim é a gente vai precisar de dois ambientes. A gente vai precisar de uma separação física nesse sentido, só que a ECD tende a ser um ambiente mínimo e bem isolado, que vão ter políticas claras de compartilhamento de informação com eh a Fintec.

  
  

### **00:57:48**

  

**Thiago Goncalves:** Então, na visão de praia que a gente tem que buscar, na minha visão é isso, tá? vai ser um ambiente fintec que vai est 99% de todo o workload que a gente precisar e vai ter um ambiente scd bem restrito, contido com políticas That's áreas de compartilhamento de informação e dados com a a Fintec. O que a gente não sabe ainda é o que que vai precisar estar exclusivamente

**Paulo Haddad:** Yeah.

**Thiago Goncalves:** dentro da SD, mas isso já dá pra gente tomar aqui diversas decisões do ponto de vista de arquitetura. Minha visão, né? Vocês podem falar que eu que eu tô com uma visão equivocada aqui, mas isso para mim traz bastante clareza do que de fato a gente vai precisar. Faz sentido para vocês?

**Alexandre Keller Albalustro:** Para mim faz sentido, Thiago.Acredito que a gente saia daqui já com um caminho já próximo da gente definir, né?

**Thiago Goncalves:** É, do ponto de vista de dados,

**Alexandre Keller Albalustro:** S

**Thiago Goncalves:** vai ser dois ambientes, a SCD com ambiente mínimo, eh, com mecanismos de conseguir compartilhar informação para Fintec, eh, de forma anonimizadas, beleza?

  
  

### **00:59:10**

  

**Thiago Goncalves:** Bel, saímos com solução para todos os pontos na visão de vocês.

**Fabricio D'Morison Da Silva Marinho:** Sim, Thiago,eu acho que agora a gente, eu supone que a conversa camine para planejamento, né, de atividades, né,

**Thiago Goncalves:** M.

**Fabricio D'Morison Da Silva Marinho:** porque a gente agora plataforma tem uma dependência em foundation e data product depende de data plataforma, né, que era o que que a Dani tava preocupada e enfim pensar nas atividades.

**Rafael Leonardo:** Eh, putz, você colocou uma pedra no meu sapato agora no final aqui.

**Thiago Goncalves:** M.

**Rafael Leonardo:** É porque se a gente fosse precisar, se a gente não fosse precisar no SCD, eh, cara, movia as contas de organização que segue, eh, porque daí, enfim, essencialmente a gente reaproveita o setup que o ID fez, mas dado que a gente vai precisar manter alguma coisa na CD, que apesar de ainda ter uma incerteza sobre o quê, eh, eu entendo e aí, putz, acho que vale você, Alexis e Jeff, eh, talvez confirmarem se têm o mesmo entendimento, que do lado de Foundation vai subir um novo set de contas, eh, enfim, ajuste de permissionamento, etc., uma nova instalação do núcleo para a ir desbloquear o trabalho de data platformou para ir desbloquear o trabalho de beira products depois.

  
  

### **01:00:42**

  

**Rafael Leonardo:** Então, eh, o setup de um novo par de contas, e a gente tá falando de duas contas, uma de staging e uma de produção, eh se tornam pré-requisito aqui. Eh, putz, não acho que a gente tá falando de algo que vai levar um trimestre e tal, mas essencialmente a gente não tá falando de algo que vai levar uma semana.

**Thiago Goncalves:** Uhum. Ô, Rafa, uma dúvida aqui,

**Rafael Leonardo:** Ok.

**Thiago Goncalves:** eh, Eh, eu entendo que a SCD vai ser uma parte bem menor do processo. Maior parte 90% vai tá 99% vai est em fintec. Ah, é que aí eu não sei se é c\*\*\*\*\* fazer isso, né? Eu falei: "Pô, isso a gente mve esse CD e depois a gente configura, na verdade a SCD".

**Jefferson Schwantes:** a conta nova na SCD seria antiga,

**Rafael Leonardo:** É,

**Jefferson Schwantes:** né?

**Rafael Leonardo:** essa é uma possibilidade, tá? Eh, é que assim, daí essencialmente é uma é uma é um mexe mexe tão grande em

**Thiago Goncalves:** Sì.

**Rafael Leonardo:** setups de conta que talvez valha mais a pena o Y Shaving de já fazer o Bootstrap de uma conta

  
  

### **01:01:40**

  

**Jefferson Schwantes:** Угуm.

**Rafael Leonardo:** nova. Eh, acho que vale assim, a gente vai precisar de contas na Fintec, sejam elas as contas da SCD sendo movidas, sejam elas contas novas com uma nova instalação do núcleo. Eh, acho que, eh, putz, eu e o Alexis, a gente pode fazer o levantamento em conjunto do que que a gente avalia como maior ou menor esforço, a gente volta com retorno sobre vamos mover as contas ou vamos criar um set de contas novos, porque eh, putz, é viável. Eh, só talvez não seja mais simples do que começar do zero. Então, eh, não, não, confesso, não tinha me preparado para cravar uma possibilidade agora, mas a gente consegue cravar uma possibilidade hoje.

**Thiago Goncalves:** Tudo bem, tudo bem. Acho que é eu acho que é o melhor caminho. Isso daqui, pessoal, também tô falando de S3, tá? Tô falando de tudo, tipo, tem um led que praticamente a gente não usa. Na prática, a gente vai ter que isolar fisicamente o os ambientes. Tem uma questão que eu tenho uma grande dúvida que vai ser em relação ao contrato, porque tá tudo num contrato só e mas aí é é uma segunda derivada dessa discussão.

  
  

### **01:02:59**

  

**Thiago Goncalves:** Eh, mas na prática o que vai acontecer quando a gente conseguir tirar todas as dúvidas vai ser exatamente isso, tá? a gente pode definir que o esforço não vale a pena na SCD de ter toda tudo que a gente vai ter na Fintec do ponto de vista de dados, porque vai ser um ambiente muito menor, mais controlado e e afins, mas a prática, na prática a gente vai ter alguma coisa isolada lá na SD. O que a gente não pode cair é no cenário que a gente tem hoje, né? tipo um metabase lá completamente fora do padrão, né, CD que a galera depende, p\*\*\*. Tem que ser cada vez mais próximo do dos dois ambientes, Alexandre,mas acho que tranquilo. Eu acho que o grande avanço para mim é conseguir ter isso com clareza, porque eu acho que a gente tava na dúvida do que a gente iria precisar ter numa visão de futuro. Acho que aqui a gente conseguiu ter clareza do que a gente precisa ter até no nível de infraestrutura com a discussão anterior e no nível de legal também.

  
  

### **01:04:11**

  

**Thiago Goncalves:** O que que vai ficar em aberto é o que precisa tá na SCD e quais são as políticas de compartilhamento de informação. E eu acho que aqui também vai ser até no transacional, tá, Rafa? E e Jeff, não vai ser só no dado também. O que que a gente pode fazer com aquela informação que vai vir da SCB ou não, por exemplo, na realidade é até mais transacional do que do lado de dados, que o dado às vezes é mais analítico. E aí a Camila falou que isso tem um um nível de permissionamento maior, mas tipo, se eu tiver restrição de oferecer um novo produto pro cara da SCD e afins, lá que dá treta, é no é no transacional, na prática que dá essa treta. Eh, então a gente sai com os direcionamentos e os pontos em abertos. É, o que que eu posso fazer com dado que sai de lá e o que e quais dados precisam estar restritos a SD. E aí tem um terceiro ponto em aberto que é o que eu não preciso estar na SCD, mas estará lá por um tempo, o que que a gente faz?

  
  

### **01:05:08**

  

**Thiago Goncalves:** Eh, e aí a gente vai ter que assumir aqui um certo nível de risco e tá tudo bem, mas a gente vai conseguir discutir isso com legal. Eu

**Rafael Leonardo:** Pô, eu ia pegar o gancho de cara, sei que é o problema maior nessa relação entre Fintec e ACD, que a plataforma de eh que tá rodando toda dentro da fintec com persons, com tipo eh enfim, isso é só uma camada, brother. Eu eu acho que é o menor dos nossos problemas agora.

**Thiago Goncalves:** concordo. Ah, o nosso lado vai ser bem mais simples do que o lado transnacional, na minha visão,

**Rafael Leonardo:** Exatamente.

**Thiago Goncalves:** porque e a gente vai ter menos trabalho aí do que a galera de engenharia para conseguir consertar toda essa bagunça depois. Mas fechamos, fechamos um caminho aí.

**Alexandre Keller Albalustro:** Temos um caminho, temos uma solução aí,

**Rafael Leonardo:** É,

**Alexandre Keller Albalustro:** pessoal.

**Rafael Leonardo:** é, falando de próximos passos, eh, eu, Alexis e o Jeff, a gente deve voltar ainda hoje com a gente move a conta ou a gente cria uma conta nova, mas teremos um set de contas dentro da Fintec núcleo.

  
  

### **01:06:17**

  

**Alexandre Keller Albalustro:** Legal.

**Rafael Leonardo:** E aí, putz, a gente já volta também com uma estimativa de quanto tempo a gente vai precisar, porque daí é essencialmente tempo de bloqueio, né? que eu f comentado,

**Alexandre Keller Albalustro:** Isso, isso.

**Rafael Leonardo:** acho para conseguir melhor,

**Fabricio D'Morison Da Silva Marinho:** M.

**Thiago Goncalves:** M.

**Rafael Leonardo:** mas boa

**Alexandre Keller Albalustro:** Ô, ô, Rafa,

**Fabricio D'Morison Da Silva Marinho:** Eh,

**Alexandre Keller Albalustro:** você pode compartilhar lá no no canal que aí a gente depois saindo a informação, a gente do nosso lado, a gente consegue eh pegar o nosso roadmap e trabalhar em cima dele para com essa com essas datas aí que vocês vão

**Fabricio D'Morison Da Silva Marinho:** M.

**Rafael Leonardo:** Bom,

**Alexandre Keller Albalustro:** passar.

**Rafael Leonardo:** eu vou colocar o TLDR de É isso que a gente combinou na reunião.

**Alexandre Keller Albalustro:** Beleza?

**Rafael Leonardo:** Eh,

**Alexandre Keller Albalustro:** Beleza.

**Rafael Leonardo:** e aí a gente volta ao longo do dia com, putz, a gente revisitou as métricas, é isso que vai dar para fazer. M.

**Thiago Goncalves:** Só um ponto aqui interessante também, tá, pessoal? A gente tem 200.000 1 lá, patrocinados pela Data Bicaks pra 200.000. inclusive patracionado pela Deta Bricks para investimento. E dependendo do tempo aqui, se a gente consegue alinhar que um dos perfis poderia ser um perfil de SRE pra gente acelerar esse esse processo também com foundation, dependendo das pras pode ser um caminho, tá?

**Jefferson Schwantes:** Boa. Combinado.

**Thiago Goncalves:** Combinado,

**Rafael Leonardo:** Estão me deixando boa.

**Jefferson Schwantes:** Só ficou combinado.

**Alexandre Keller Albalustro:** Combinado.

**Thiago Goncalves:** pô, gente,

**Alexis Cvirkun Urbanskyy:** M.

**Thiago Goncalves:** parabéns. É só para acho que achei que essa discussão, sendo bem honesto de contas e afins e ia ser uma difícil, muito difícil da gente chegar num num caminho aqui, principalmente com esses pontos de liga, mas acho que a gente chegou num direcionamento bom aí,

**Alexandre Keller Albalustro:** É bacana.

**Thiago Goncalves:** pô.

**Alexandre Keller Albalustro:** Obrigado aí b para vocês,

**Thiago Goncalves:** Valeu, pessoal. Tchau.

**Jefferson Schwantes:** Valeu,

**Fabricio D'Morison Da Silva Marinho:** M.

**Jefferson Schwantes:** turma.

**Alexandre Keller Albalustro:** hein?

  
  

### **A transcrição foi encerrada após 01:08:13**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 jun. 19, 2026

## Continuação: Arquitetura Referência - Andbank/Creditas/SCD

convidado [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabio Margulies](mailto:fabio.margulies@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) <tarcisio.junior@andbank.com.br> [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Leandro De Carvalho Rasia](mailto:leandro.rasia@creditas.com) [~~Ricardo Forcano Garcia~~](mailto:ricardo.forcano@creditas.com)

Anexos [Continuação: Arquitetura Referência - Andbank/Creditas/SCD](https://calendar.google.com/calendar/event?eid=MGgyb2hqMG4zN2IzNWQyZDNxbWFkcDd1NWcgZmFicmljaWEuZG9yaWFAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?usp=drive_web&tab=t.gbx9n1sdkyuv) 

  
  

### Resumo

A reunião abordou a unificação da arquitetura tecnológica da empresa com melhorias na segurança operacional e automação.  
  
**Unificação da arquitetura tecnológica**  
A migração para uma plataforma centralizada com padrões em Kotlin e Spring Boot visa consolidar produtos diversos e eliminar sistemas legados. A nova estrutura permite maior flexibilidade e multicanalidade.  
  
**Infraestrutura e operações automatizadas**  
O avanço das operações para um modelo conectado por inteligência artificial utiliza observabilidade e automação de processos para escalar entregas. A maturidade da segurança cibernética é meta para 2026.  
  
**Otimização de contratos corporativos**  
A decisão de centralizar a negociação de contratos de serviços como Cloudflare, GitHub e Google Cloud Platform visa reduzir custos operacionais através da escala volumétrica.

  
  

### Próximas etapas

  - \[Ana Lucia\] Criar planilha: Elaborar documento comparativo detalhando as ferramentas utilizadas em cada organização.
  - \[Tarcísio Barbosa\] Enviar lista: Compartilhar a relação completa de todos os fornecedores contratados atualmente.
  - \[Fabricia Doria\] Compartilhar apresentação: Enviar o material da reunião para a equipe com as informações sobre divisões e contatos das áreas.

  
  

### Detalhes

  - **Abertura e Agenda da Reunião**: A reunião iniciou com uma breve conversa informal sobre as condições climáticas nas diferentes localidades dos participantes. Em seguida, foi apresentada a agenda, que incluiria uma visão geral da arquitetura da Creditas, seguida pela estrutura de operações, segurança e o time de foundation ([00:00:17](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.oy5zlmymtd68)).
  - **Visão Geral da Arquitetura de Originação**: Eduardo Maçan apresentou a estrutura de arquitetura de originação, destacando a complexidade gerada pelo histórico de fusões e aquisições da empresa. O foco atual é a unificação de produtos de diversas unidades de negócio (como autos, imóveis e seguros) em uma plataforma centralizada ([00:03:43](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.1vqogbalhg2u)).
  - **Plataforma Unificada e Estrutura de Dados**: Foi discutida a plataforma que centraliza informações como aplicações de empréstimo, dados pessoais, documentos e ativos. Este sistema utiliza microserviços e APIs para padronizar os dados independentemente da origem do lead, movendo-se de sistemas legados para uma estrutura unificada ([00:06:54](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.fy8327ymhd3k)).
  - **Evolução da Stack Tecnológica**: Aurelio Saraiva explicou que a Creditas está migrando de uma base inicial em Ruby para uma padronização em Kotlin com Spring Boot. No entanto, o setor de seguros, herdado de uma aquisição, ainda opera majoritariamente com tecnologia Microsoft (.NET), com planos de migração gradual para a stack padrão da empresa ([00:10:22](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.d1t1063n2cmo)).
  - **Orquestração e Processos de Negócio**: Eduardo Maçan e Tarcísio Barbosa abordaram o uso de ferramentas como Camunda e N8N para a orquestração de processos. Foi mencionado que essas automações, embora úteis para necessidades temporárias, devem ser integradas ao design arquitetural perene da empresa ao longo do tempo ([00:12:45](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.bp6x92io1ojc)).
  - **Arquitetura do Setor de Seguros**: Eduardo Maçan detalhou o funcionamento do sistema de seguros ("Multicálculo"), que unifica catálogos de veículos e ofertas de diferentes seguradoras. O sistema facilita a gestão de apólices e cotações, centralizando os dados antes de transmiti-los de volta às seguradoras parceiras ([00:16:45](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.ha35r7os7w9l)).
  - **Modernização do Ambiente de Dados de Seguros**: Thiago Goncalves descreveu o processo de migração do ambiente de dados de seguros para o Datalake da Creditas. Este projeto visa substituir sistemas legados baseados em procedimentos armazenados por uma infraestrutura analítica moderna e integrada ([00:19:57](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.5smcjw6k5xwa)).
  - **Arquitetura do Crédito Consignado**: Eduardo Maçan explicou que o novo produto de consignado foi desenvolvido integralmente dentro da nova plataforma unificada, reaproveitando componentes de jornada e orquestração padronizados da arquitetura da empresa ([00:22:17](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.hafjtjr6cx1t)).
  - **Originação e Bancarização**: Ana Lucia esclareceu a divisão entre o fluxo de originação (que termina na assinatura do contrato) e a bancarização. A empresa utiliza sua própria Sociedade de Crédito Direto (SCD) para produtos como autofim e consignado, enquanto utiliza parceiros como a Ox para produtos como home equity ([00:25:28](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.x7cugqoesu8y)).
  - **Multicanalidade e Flexibilidade de Jornadas**: Eduardo Maçan ressaltou que a centralização de dados e a separação entre backend e front-end permitem a multicanalidade e a personalização das jornadas dos clientes. Essa flexibilidade facilita o cross-sell entre diferentes produtos da empresa ([00:28:26](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.de0l7ri3vrm6)).
  - **Estrutura Organizacional de Foundation e Operações**: Fabricia Doria apresentou a estrutura das lideranças, detalhando que a área de Foundation é gerenciada por Jefferson e Rafael Leonardo, Operações por Leandro De Carvalho Rasia, e Segurança por Mateus Albarello e Ida, cada qual com escopos focados em desenvolvedores, ferramentas corporativas e proteção ([00:31:50](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.84o2ibkydu7m)).
  - **Infraestrutura e Topologia na AWS**: Rafael Leonardo detalhou o uso da AWS, com a separação entre a Fintech e a SCD para conformidade regulatória. A infraestrutura utiliza múltiplas zonas de disponibilidade e busca a paridade entre ambientes de staging e produção ([00:34:38](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.owyyc66skdsk)).
  - **Observabilidade e Métricas de Engenharia**: Rafael Leonardo informou que o Datadog é utilizado como a única ferramenta de observabilidade. A empresa mantém aproximadamente 600 aplicações, com 95% de adoção da plataforma e um tempo de "Time to First Hello World" (tempo para colocar uma nova aplicação no ar) de cerca de 3 horas ([00:37:54](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.mzuv4zyjw75s)).
  - **Negociação de Fornecedores e Contratos**: Ana Lucia, Tarcísio Barbosa e outros participantes discutiram a possibilidade de negociar contratos de ferramentas como Cloudflare, GitHub e GCP de forma conjunta entre as unidades. O objetivo é otimizar custos, considerando que o consumo de vários desses serviços é baseado em volumetria ([00:40:58](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.21en1drllzim)).
  - **Ciclo de Desenvolvimento e Deployment**: Rafael Leonardo explicou que o ciclo de desenvolvimento envolve codificação local, revisão através do Pull Request Analyzer e uma alta frequência de deploys. A operação sustenta cerca de 4.000 pods distribuídos em 11 clusters Kubernetes ([00:44:25](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.n0pwk0qsnu2m)).
  - **Reestruturação dos Pilares de InfoSec**: Matheus Albarello apresentou a reestruturação da área de segurança, que agora se baseia em quatro pilares: Governança (GRC), Identidade, Segurança de Produto e Segurança Defensiva. O plano é aumentar a maturidade da segurança até 2026 ([00:47:12](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.o971jqmlnuct)).
  - **Automação com Inteligência Artificial**: Matheus Albarello destacou um potencial de 91% de automação nas atividades de segurança através de IA. Foram estabelecidas três camadas operacionais para o trabalho: autônoma (IA opera e humano supervisiona), aumentada (humano decide com auxílio de IA) e humana (apenas humanos) ([00:51:56](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.ayw91dr66jlu)).
  - **Segurança de IA e Custos Operacionais**: Matheus Albarello detalhou a implementação de um portal (MCP Gateway) na Cloudflare para a gestão de ativos. Tarcísio Barbosa questionou sobre os custos operacionais da ferramenta, com os participantes estimando um valor anual de cerca de 2,5 milhões de reais ([00:55:58](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.su7ams964oac)).
  - **Estrutura da equipe de ITOPS**: Leandro De Carvalho Rasia detalhou a divisão da equipe de ITOPS, que é composta por três grupos principais: o Service Desk, responsável pelo atendimento inicial, atendimento presencial e gestão de equipamentos; o time de nível um (N1), focado na resolução de tickets de primeiro nível; e o nível dois (N2) junto ao suporte de ferramentas (Support Tooling), que possui foco em automações e uso de inteligência artificial para potencializar as entregas operacionais ([00:58:23](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.d4w2xabafkl1)).
  - **Missão e evolução de ITOPS para EIOPS**: A missão estabelecida para o time é garantir a continuidade, estabilidade e inovação das operações, com um processo gradual de transformação em curso de ITOPS para EIOPS, o que representa o futuro das operações conectadas com inteligência artificial ([00:59:44](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.vm98mkkyenk)).
  - **Gestão de KTLO e automação com N8N**: O time foca na gestão de "Keep The Lights On" (KTLO), visando manter as operações funcionando e aliviar a demanda sobre as equipes de engenharia ao assumir atividades rotineiras. Leandro De Carvalho Rasia destacou a utilização da ferramenta N8N para automação de processos, mencionando que atualmente 30% dos tickets recebidos nas operações são atendidos e fechados automaticamente ([01:01:02](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.6458zfe5p1dg)).
  - **Atuação da equipe de Corp Tools**: O time de Corp Tools, composto por cinco profissionais, atua no suporte ao backend de negócios, atendendo demandas de áreas como People, Legal, Finance e Supply. Este grupo é responsável por dar suporte e implantar projetos em diversos sistemas, incluindo o ERP Oracle, o ecossistema Zoho (CRM, Expense, Supply), o Sior, além de ferramentas como Jira e Confluence ([01:02:15](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.abxwj9b8m1qn)).
  - **Encerramento e alinhamento de próximas agendas**: Fabricia Doria e Tarcísio Barbosa abordaram a necessidade de realizar um overview sucinto devido à limitação de tempo na agenda. Ficou definido que o grupo buscará novas oportunidades para aprofundar temas de interesse e que a apresentação será compartilhada para facilitar a identificação dos contatos responsáveis por cada área e divisão ([01:03:28](https://docs.google.com/document/d/1vgw0CUUctOa9dHArr5-NE0FGE2yyF2VI_c5x1kLmDLU/edit?ouid=108913238464406425154#heading=h.9atfhjczm9u3)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=SCYrJRx2N9RFfb4L8yC-DxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 19, 2026

## Continuação: Arquitetura Referência - Andbank/Creditas/SCD - Transcrição

### 00:00:17

  

**Fabricia Doria:** Foi, Rafa. Tá muito frio aqui.

**Rafael Leonardo:** Pô, por aqui,

**Fabricia Doria:** Tô por aqui.

**Rafael Leonardo:** eh, tô de câmera fechada porque eu tô comendo, tá?

**Fabricia Doria:** Ah,

**Rafael Leonardo:** Mas por aqui tá um friozinho também.

**Fabricia Doria:** não tem problema.

**Rafael Leonardo:** Eh, para dar uma aliviada, hoje eu me obriguei a fazer um treino,

**Leandro De Carvalho Rasia:** Tarde.

**Rafael Leonardo:** foram 17 para conta, aí aí bateu calor. Mas, p\*\*\*\*, senão eu tava de blusa também. Yeah.

**Fabricia Doria:** Ô Lê, você conseguiu colocar lá? Eu te mandei ali

**Leandro De Carvalho Rasia:** O da apresentação.

**Fabricia Doria:** isso não.

**Leandro De Carvalho Rasia:** Tava olhando ali, tá tudo ali.

**Fabricia Doria:** Ã, operações. Tu conseguiu colocar ali lá no

**Leandro De Carvalho Rasia:** O que tem?

**Fabricia Doria:** final,

**Leandro De Carvalho Rasia:** O que tem aqui de apresentação? H, tá considerando ali os

**Fabricia Doria:** ó. Esse é o arquivo. Eu acho que tu não tá, tu não tá vendo o documento que eu te passei ali.

**Leandro De Carvalho Rasia:** clubes.

**Fabricia Doria:** Te passei um link lá no final desse.

  
  

### 00:01:36

  

**Ana Lucia:** Olá, pessoal, tudo

**Fabricia Doria:** E aí,

**Ana Lucia:** bom?

**Fabricia Doria:** seja muito bem-vinda de volta. Conseguiu descar,

**Ana Lucia:** Tô esperando a alma a tá voltar pro corpo.

**Fabricia Doria:** conseguiu descansar,

**Ana Lucia:** Consegui. Nossa senhora.

**Fabricia Doria:** dormiu por mim.

**Ana Lucia:** Ah, lógico. Tem uma coisa que eu fiz foi dormir. Fica

**Fabricia Doria:** Dormir,

**Ana Lucia:** tranquilo.

**Fabricia Doria:** comer e ter tokens são os novos luxos. Pessoa que fala isso, ela tá ostentando. Tu tá, tu tá aqui, ó. Tu tá aí e tu ainda tá ostentando mais porque tu tá de camisetinha. Você não tá aqui a 2º, entendeu?

**Ana Lucia:** É, deu uma esquentadinha aqui no na hora do almoço,

**Fabricia Doria:** Ai

**Ana Lucia:** sai um sol,

**Fabricia Doria:** ai.

**Ana Lucia:** dá aquela aquele climinha assim que na sombra dá uma esfriadinha, mas no sol esquenta. Então,

**Fabricia Doria:** Ai aqui tá muito frio, gente. Tá bizarro assim, ó. Tá muito frio. Rafa, você compartilha aí?

**Aurelio Saraiva:** Se vocês fizerem calor, gente, vem paraa Espanha.

  
  

### 00:02:43

  

**Aurelio Saraiva:** Vocês vão ver só que o frio que você tá sentindo aí é

**Fabricia Doria:** Não,

**Aurelio Saraiva:** fantástico.

**Fabricia Doria:** vamos trocar um tempo porque não tá dando, não tem condições. Muito frio. Tá muito frio. Isso que eu tô com ar condicionado ligado. Oi, pessoal. Boa tarde. Tudo bem?

**Eduardo Maçan:** Yeah.

**Thiago GORSKI PINTO:** Boa tarde,

**Tarcísio Barbosa:** E aí,

**Jefferson Schwantes:** Ž.

**Tarcísio Barbosa:** todo mundo de blusa de furia, só o o Rafael aí que deve est num lugar privilegiado.

**Fabricia Doria:** Ah, mas a Nalu também não tá com manga comprida e o Aurélio e o Ma também não. Ó, a galera que tá aqui mais pro sul tá tá sofrendo. Bom, galera, vamos lá. Eh, a gente fez aqui um um roteirinho para compartilhar um pouco com vocês aqui de uma visão geral da parte de arquitetura da Creditas. Aí o Maçã, o Aurélio aqui e Aalu vão vão poder conduzir, tá? E aí depois a gente vai falar um pouquinho aqui como é que tá a estrutura de operações, eh,

**Tarcísio Barbosa:** Вот.

**Fabricia Doria:** segurança e foundation, tá?

  
  

### 00:03:43

  

**Fabricia Doria:** Para vocês também terem uma visão geral, tá bom? Não sei se é maçã.

**Eduardo Maçan:** Eh, dá, avança só um slide para ver se Mais um, mais um, mais um. Ah, não. Beleza. Só para saber, só para saber se tinha sido incorporado ali o último que tava um slide errado ali. Bom, eh, depois a gente, eh, eu acho que ficou faltando aqui na apresentação um pouquinho da estrutura da das tribos do SCEDES. A gente complementa isso ao longo aqui da apresentação. Eh, falando da da nossa arquitetura, né? Eu vou me concentrar aqui na um pouco mais na originação, na nossa arquitetura de originação. Eh, a gente tem eh diversas unidades de negócio, autos, imóveis, eh insurance. E a gente também tem uma unidade no no México, mas eu não vou entrar em nesse eh nesse ponto aqui. E essas unidades elas têm produtos eh de financiamento, de de veículos, de refinanciamento de veículos, imóveis, etc. E a gente teve um um histórico bastante longo ali de também de fusões e aquisições. Então a gente acaba tendo uma arquitetura bastante heterogênea.

  
  

### 00:05:17

  

**Eduardo Maçan:** Eh, eu vou falar um pouquinho mais sobre isso, a gente tá mudando esse cenário, mas eh cada BU, apesar de fazer de ter produtos ali muito parecidos em em natureza, a maneira como eles construíram as suas soluções foi ao longo do tempo bastante diferente. Então, pode passar, por favor. Dando um overview aqui, a gente tem uma um squad e uma e uma parte desses componentes da arquitetura que é a a aquisição que é responsável pela pelo topo do funil, né? o o cliente chega através seja da app, seja da web, ou através de um parceiro e ele tem ali, né, acesso ao nosso leador eh na web, ou seja, através da app ou através do portal ali e de B2B, de C, né, ou através de integração diretas de alguns parceiros através desse dessas APIs de B2B. Isso tudo é uniformizado ali, eh, né, pelo o lead é uniformizado, é tem um formato único independente da da origem que é feito por esse serviço de acquisition. E isso é disponibilizado para essas diferentes esteiras, para essas diferentes arquiteturas das beus. Então aqui seria o nosso como um cliente chega dentro da da Creditas, esses componentes aqui. Pode passar. Então, autoecity, né?

  
  

### 00:06:54

  

**Eduardo Maçan:** Muito muito alto nível. Aqui a gente tem uma uma plataforma interna que visa a centralizar as informações. Essa caixinha aqui mais a à esquerda. Será que eu consigo? Ah, não consigo anotar por cima, né? Eu não consigo apontar aqui. Só o o autor, o apresentador consegue. Mas essa caixinha, isso, muito obrigado, né? A gente tem low application, persons, documents e assets. São o núcleo ali da informação que vai sendo composta à medida que a gente vai interagindo com o cliente para ter a a solicitação de empréstimo completa, todas as informações, as integrações com com as nossas análises de risco. Isso vai sendo completado dentro dessa estrutura, dessas estruturas de dados e APIs que compõem esses domínios ali. Ah, aqui eu não vou me deter tanto na arquitetura de auto equity,

**Tarcísio Barbosa:** Eu

**Eduardo Maçan:** que é é bastante. Alguém levantou a mão? Ah, agora conseguiu também. Valeu. Essa skin aqui,

**Tarcísio Barbosa:** ia até perguntar aqui, tá? Tá me ouvindo?

  
  

### 00:08:06

  

**Tarcísio Barbosa:** Tá,

**Eduardo Maçan:** por favor.

**Tarcísio Barbosa:** né? Eh, aqui é como se fosse um, quando você fala que vai carregando os dados do cliente, é como se fosse um onboard. Ele vai preenchendo certos dados e você vai distribuindo a informação, seja documento, eh, não sei, ele faz um upload, como que você é só perguntando, fazendo um pouco do do que a gente tem de onboarding pro cara fazer o cadastro digital na nossa plataforma, por exemplo.

**Eduardo Maçan:** Eh, a gente em a gente atrasa, né, por exemplo,

**Tarcísio Barbosa:** Угуm.

**Eduardo Maçan:** o cadastro dele da a criação da conta dele, depende do momento da jornada, depende do produto onde isso acontece. Mas à medida que ele vai informando, por exemplo, eh, a o CPF e eh ao longo do fluxo a gente vai chamando regras de validação, regras de risco e etc. E conforme isso vai se sofisticando e a gente vai entrando ali no no momento de pedir documentos, de validar documentos, a gente vai eh armazenando essas informações nesses componentes específicos do do nosso sistema. Então aqui é meio que cada caixinha dessas é meio que um domíniozinho ali ou um microsserviço com uma

**Tarcísio Barbosa:** Uhum.

  
  

### 00:09:12

  

**Eduardo Maçan:** API.

**Tarcísio Barbosa:** É legal.

**Eduardo Maçan:** Agora o detalhe aqui, né? Isso daqui é a nossa plataforma unificada que já vem sendo desenvolvida há um bom tempo. E todo esse restante aqui do outro lado aqui é o nosso legado que a gente tá movendo para ela. Então a gente tem assim,

**Tarcísio Barbosa:** Так.

**Eduardo Maçan:** a gente tem assim a algumas aplicações mais antigas que datam até quase que da origem da da Acreditas que ainda tem alguma algumas dessas informações do eh locais, né? E aqui a gente tem um modelo de sincronização por

**Tarcísio Barbosa:** Uhum. E a como que vocês estão fazendo essa reengenharia?

**Eduardo Maçan:** enquanto.

**Tarcísio Barbosa:** Vamos dizer assim, vocês estão rodando o IA para traduzir? Não sei que legado,

**Aurelio Saraiva:** Так.

**Tarcísio Barbosa:** que código que é que vocês construíram isso. estão passando para não sei Dnet que

**Eduardo Maçan:** Não, não, não. Eh, aqui, eh, bom, existe sim alguma, alguma mudança de stack. o esse core de alto aqui que é, né, acho que o o que a gente poderia chamar de monolito, coloquei click sign junto aqui, mas não precisa.

  
  

### 00:10:22

  

**Eduardo Maçan:** Esse cord alto aqui, ele originalmente era em Ruby, mas a gente não tá fazendo tradução, a gente tá eh criando uma nova plataforma unificada para todos os produtos que vai tornar esse core uma boa parte desse legado aqui obsoleto.

**Tarcísio Barbosa:** Tá bom.

**Eduardo Maçan:** E a gente espera desligar eh muito em

**Tarcísio Barbosa:** Tá bom. M.

**Aurelio Saraiva:** Uhum.

**Eduardo Maçan:** breve.

**Aurelio Saraiva:** É, até até complementando assim, eh, Acreditas em si, ela nasceu com uma aplicação Rup, tá? Que é essa aí que o que o Maçan citou, né? Eh, ao longo do tempo, né, a gente foi adotando outras tecnologi, né, e meio que adotamos eh Cotlin como linguagem padrão, tá? Steck padrão dentro da Credit. Então, basicamente hoje todas as nossas aplicações, tá? Eu diria que uns 90% delas aí, talvez, eh, deve estar em Cotlin, né, eh, com Spring Boot, que é o padrão. A gente tem algumas outras aplicações Node também, né, eh, na borda com o cliente como BFF, né, eh também eh algumas aplicações aí pontuais também com Python, tá?

  
  

### 00:11:33

  

**Aurelio Saraiva:** Eh, no entanto, né, eh, a gente deve abordar talvez um pouco mais à frente ali na parte de seguros, né, a seguros quando a gente fez aquisição, ela tinha uma stack 100% Microsoft, ou seja, ela tava 100% com DNET. Essa estrutura de seguros, né, ela também continua com 100% DNET ali, né, algumas coisas em net framework, outras em DNET core, né, eh, mas e aí a gente deve fazer a migração delas com o tempo para Nov, tá? Então a gente deve ter essa essa combinação aí, tá? Mas no geral a a stack padrão de todas as novas aplicações é é acreditas, né?

**Eduardo Maçan:** Exatamente.

**Tarcísio Barbosa:** M.

**Eduardo Maçan:** Gente,

**Tarcísio Barbosa:** Yeah.

**Eduardo Maçan:** e eu não vou entrar muito nessas caixinhas aqui, só eh colocar alguns termos que vocês conversando com com a gente vão vão acabar ouvindo eh bastante e tem outras outras para passar. Mas, por exemplo, a gente fala muito aqui do de MDOS. a gente ou falar, MDO, é o nosso middle office, é a nossa aplicação em que os operadores, os consultores, eh os operadores, a pessoal de customer experience interage com essas informações.

  
  

### 00:12:45

  

**Eduardo Maçan:** Então, e a gente tem dentro uma uma um início ali de orquestração feita originalmente com o camunda, que também tá sendo substituído. Acho que são alguns elementos importantes aqui da nossa arquitetura home. Eh, tem uma, deixa agora, como é que eu apago esse carinha aqui? Eh, home tem uma uma estrutura parecida também de sincronização hoje com essa plataforma que que a gente tá que a gente tá fazendo. E a a orquestração de home também eh é feita através do Camita com Make hoje em dia com N8, né, para muitos processos ali automatizados que a gente foi fazendo. eh por fora da da da arquitetura de orquestração e das regras que existiam aqui, foram feitas automaticamente, aliás, automaticamente não, foram feitas, a automação foi feita através dessas ferramentas. Então, a gente também tem MDOs, a gente tem algumas coisas muito específicas eh da da operação que interagem com esse cord home. E a gente tá integrando aqui com a Diga,

**Tarcísio Barbosa:** Eh,

**Eduardo Maçan:** TC.

**Tarcísio Barbosa:** só para aqui no no banco a gente tem pouquíssimo uso do NTN, é basicamente com com a gestora, com o pessoal que usa e tudo mais,

**Eduardo Maçan:** Угу.

  
  

### 00:14:20

  

**Tarcísio Barbosa:** fazer orquestração do serviço e tudo mais. vocês aí vocês usam com o próprio time de desenvolvimento mesmo e como que vocês conseguiram eh orquestrar a criação desses desses eh desses fluxos? Tem alguém que aprova como para não sair

**Eduardo Maçan:** Na verdade, acho que a a gente tem uma área de business

**Tarcísio Barbosa:** do

**Eduardo Maçan:** process engenharia

**Tarcísio Barbosa:** E.

**Eduardo Maçan:** fornecendo APIs e os controles de acesso para que eles

**Tarcísio Barbosa:** Ah, perfeito.

**Eduardo Maçan:** possam compor o que essa ponte com o negócio e que que a gente precisava.

**Tarcísio Barbosa:** Tá bom.

**Eduardo Maçan:** Porém, né, a gente entende que isso o princípio disso é suprir rapidamente uma necessidade que deveria aquilo que se tornar,

**Tarcísio Barbosa:** Угуm.

**Eduardo Maçan:** né, perene ser incorporado ao nosso design arquitetural e as funcionalidades do do nosso produto. Então, em tese, são coisas que deveriam ser mais temporárias e que a gente deveria ir colocando para dentro da arquitetura ao longo do tempo.

**Tarcísio Barbosa:** Ша.

**Renato Zannon:** Não, e só um complemento rápido, eh, a gente tem alguns usos do N8N um pouco mais nas bordas também do tipo,

**Eduardo Maçan:** Digo,

  
  

### 00:15:35

  

**Renato Zannon:** eh, tarefas de suporte, por exemplo, a gente tem usado N8N, coisas que talvez não justifique a criação de uma interface administrativa ou coisa mais sofisticada, dá para fazer alguma automação rápida usando as próprios apas aplicações ali. E e o time de segurança também tem usado para pequenas automações

**Tarcísio Barbosa:** Não, perfeito. É que a gente tava seguindo um pouco nessa linha também, mais para pras bordas ali ou pra área de de business ou operations, eles usando um pouco mais, né, para estruturação de fluxo. E o que é core fica com o time de engenharia mesmo. É mais legal.

**Eduardo Maçan:** Vou passar aqui um pouquinho por seguros. Eu tô indo rápido porque eu quero falar mais sobre o mundo para onde a gente tá indo agora, tá? que essa é a a arquitetura que a gente que eu considero a oficial da Acreditas daqui para frente. Então aqui um pouquinho mais para dar um eh expor um pouco as diferentes arquiteturas que a gente tem nas diferentes business units e expor alguma terminologia e e ter esse essa troca do tipo como você fez a pergunta do N8N e tal. Então acho que é mais para uma aqui a gente tem em seguras, a gente também tem eh também veio de uma aquisição aqui.

  
  

### 00:16:45

  

**Eduardo Maçan:** Sim, a gente tem uma stack diferente. Ela foi feita originalmente em DNET, ainda tá majoritariamente em DNET. E e a gente ao longo do tempo agora com essa movimento de unificação de arquitetura tende a diminuir eh a importância dessa stack e começar a converter tudo para cotlin, mas não é uma coisa que tem um projeto, é uma coisa que deve acontecer ao longo do tempo. Então a gente tem também, né, uma pessoa chega em na ainda tá com a nomenclatura antiga aqui de minuto, né, porque ela veio da minuto seguros, hoje acredita seguros o o nome da da do produto. Então ela chega através de um lead form e e coloca algumas informações como o tipo do veículo que ela quer ou tipo da da cobertura que ela espera. A gente faz através de um sistema chamado multicálculo. a cotação nas diversas segur seguradoras integradas. A gente uniformiza todos os catálogos de veículos porque um carro numa seguradora tem um nome ligeiramente diferente do outro, um código. Então a gente precisa saber a linguagem de cada seguradora, como é que a gente conversa, como é que a gente interage com os sistemas deles, integrar isso tudo e traduzir para uma versão unificada critas? falar, ó, o seu carro aqui na Porto vai ter essa cobertura, vai ter esse custo na, sei lá, na inventar uma aqui, eu não me lembro agora, na Azul é do grupo Porto também, na Bradesco vai ter essa outra cobertura,

  
  

### 00:18:24

  

**Eduardo Maçan:** esse outro custo, mas a gente acaba tendo que unificar todas essas esses catálogos de veículos, os os eh os planos que as seguradoras oferecem. Isso é uniformizado dentro desse multicálculo aqui, onde aí a gente apresenta, né, eh, pro usuário essa as cotações, apólices. E, hã, aí a gente faz, né, eh, a coleta de todas as informações e a e quando o um consultor precisa interagir, complementar, a gestão é feita nesse sistema aqui de backoffice que a gente chama de OGM. E uma vez que o usuário tá pronto, fez o pagamento, a gente leva isso de volta paraas seguradoras aqui por um processo que a gente chama de de transmissão. A a gente cuida só do do lead eh com pega quem faz a cobrança, quem faz a emissão da pollice que depois volta pra gente, pra gente gerenciar, né? A police emitida aqui dentro do AGM, acaba sendo asseguradora. a gente só eh agrega, encontra a melhor oferta pro cliente, captura alguns dados dele de pagamento, mas, por exemplo, análise de risco, todas essas coisas acabam sendo feitas dentro da das seguradoras com suas próprias políticas, né? a gente acaba sendo só ali mesmo o corretor de seguro online nessa diga.

  
  

### 00:19:57

  

**Tarcísio Barbosa:** Show. E assim,

**Eduardo Maçan:** Ja.

**Tarcísio Barbosa:** essa esteira aí bem complexa, vamos dizer assim, e tem pode ser distribuída a estrutura de base de dados, né? Vocês têm um, não sei, um datalake, alguma coisa, porque imagino que vocês devem rodar eh o tempo inteiro aí para abstrair informação, né, dessa estrutura.

**Eduardo Maçan:** Sim, a gente a gente ainda eh no caso de de seguros, a gente tava fazendo um trabalho grande de levar essas informações pro Betalake da da Acreditas. Eh, tinha muita coisa ainda em bases transacionais lá. Eh, mas eu não sei, Thiago, se você quiser falar um pouquinho sobre o o datale, que é a nossa estrutura aqui em geral, as aplicações.

**Thiago Goncalves:** Posso, posso, eu vou falar isso na minha parte, mas acho que só falando de seguros, eh,

**Eduardo Maçan:** Beleza?

**Thiago Goncalves:** seguros hoje tem um ambiente apartado de dados, né, que a gente tá finalizando a migração agora. a gente construi isso tudo no nosso ambiente, mas basicamente a arquitetura de seguros ali desde quando a gente comprou é uma arquitetura, um estilo baizão bem antigo aí, anos 2000, que são tem um banco de BI,

  
  

### 00:21:03

  

**Eduardo Maçan:** Sim.

**Thiago Goncalves:** um banco, uma réplica e o transacional, né? Basicamente tudo o que tá indo ali passa pro pro transacional do do pro BI e muito baseado em procedures, eh, e afins, né? Ah, e agora a gente tá modernizando isso para para vir pro ambiente com lei, reaproveitando toda a arquitetura que a gente já tem como como creditas, sabe? E tem lá também tem muita muita amarração entre o analítico e o transacional em alguns momentos, né? Coisas que umas procedures antigas lá que a gente não faz a mínima ideia do que que o que que é, né? Estamos descobrindo agora com esse processo de migração. Mas aí eu entro mais em detalhe nessa parte analítica aí na minha na minha vez de falar.

**Tarcísio Barbosa:** Obrigado. Так.

**Eduardo Maçan:** Perfeito. Deixa eu achar vocês de novo que eu saí rapidinho aqui da tela e perdi a a próa. Então, a gente tem seguros. Eu já falei rapidamente sobre home e sobre autos e a gente tem o esse é um novo produto que é o o consignado, a gente já tinha, né, um produto de consignado.

  
  

### 00:22:17

  

**Eduardo Maçan:** E aí teve essa mudança de eh agora o consignado é feito através do do da da carteira de trabalho online, do govbr, etc. a gente refez todo o o projeto e esse daqui já nasceu usando aqueles componentes de plataforma que eu mencionei integralmente, o modelo de orquestração muito parecido com aquele que a gente adotou para para acreditas como um todo. Então o que acontece lá, a gente também tem, né, um um leitad próprio lá do do consignado, né? Existe, uma vez que o usuário entrou, né, eh, e fez a solicitação do consignado, isso entra para um orquestrador que vai cuidar, né, de de fazer a comunicação com a data prév, ver se os dados, depois jogar aqui para dentro das nossas políticas, né, expor por backoffice benefits, usando todas essas essas ferramentas internas aqui que da plataforma única, né? Eh, usando eh a Loan Application, que é um agregador de de das entidades de pessoa com dados pessoais e informações, né, da se a pessoa voltou, a gente mantém essa estrutura, essa informação da pessoa de outros produtos e busca reaproveitar os documentos anexos e validados, assets, né? No caso aqui, quando a gente tá falando de um empréstimo de um veículo com o veículo, um empréstimo com um veículo em garantia, a gente tem, né, estrutura toda de informação e das validações feitas em cima daquele veículo dentro dessa entidade assets da nossa arquitetura.

  
  

### 00:24:03

  

**Eduardo Maçan:** E eu não mencionei aqui, né, mas eh Financial Risk and Trust, né, a gente tem as o orquestrador chama também, né, as políticas internas. E uma vez tudo eh resolvido e a o desembolso é feito e o contrato é levado pro nosso portfólio aqui pro pra estrutura eh de BSP contra do banquinho que a gente carosamente chama. Então isso daqui é quase que uma a única coisa que na nossa arquitetura que eu quero falar um pouquinho rápido na sequência e aí a gente pode se deter um pouquinho mais sobre ela, que não faz parte do da nova arquitetura ainda, é esse modelo do orquestrador que foi feito próprio para essa aplicação, para esse novo produto do novo consignado, mas agora a gente evoluiu o modelo e em algum momento a gente vai transferir também essa essa essa parte, esse orquestrador proprietário desse produto pro nosso novo orquestrador. Diga. Ah, não pode

**Ana Lucia:** É, aproveitando para complementar,

**Eduardo Maçan:** falar.

**Ana Lucia:** acho que tentando também trazer uma visão pro pessoal do bem, que aqui na Creditas a gente tem tá tentando cada vez tirar mais essa segregação, mas a gente basicamente tem o fluxo de originação e portfólio, né? Então quando o MA apresenta esses desenhos aqui,

  
  

### 00:25:28

  

**Eduardo Maçan:** Не.

**Ana Lucia:** a gente tá falando bastante de uma parte do fluxo de originação, que acho que era tua pergunta ali, Tarciso, o que que a gente faz nessas etapas? criação de lead e complemento desse cadastro. Aqui a gente tem as análises de risco de crédito, análise de risco de fraude durante esse processo. Eh, e aí esses desenhos eles vão até o momento da assinatura do contrato do cliente, né? Eh, tudo isso a gente faz dentro de casa, são sistemas internos que, como massa trouxe, quando a gente foi fazer o novo consignado no ano passado, a gente já tentou desruptar o que a gente tinha para criar blocos de sistema que encapsula tanto back quanto front end. Então, a gente vende para as áreas de negócio, que são os nossos widgets, eh, que a gente coloca na jornada para fazer esse cadastro e essa análise desses dados. Então, toda a parte de biometria, documentoscopia, eh, a gente novo consignado já fez dessa forma. E nesse momento tá liderando ali com Aurélio, a parte de Auto Equity, que tá colocando esse modelo em outras etapas do fluxo, então o endereço e tudo que o Mass vai passar aí na nesse desenho do Tubi. Eh, quando a gente tem a parte da assinatura, a gente trabalha com dois bancarizadores na Creditas.

  
  

### 00:26:58

  

**Ana Lucia:** E a gente fala que a originação termina quando o dinheiro vai na conta do cliente. Então a originação depois ainda tem a etapa do da bancarização. A gente tem como bancarizador a nossa própria SCD que bancariza a parte de autofim, autoequity e consignado e antecipação de salário, que é um produto menor que a gente tem aqui dentro. E home equity, a gente não bancariza com a nossa scd. A gente não pode usar nossa SCD para bancarizar. a gente usa uma outra empresa que é a Ox, tá? Então tudo isso aqui que a gente tá vendo é até a etapa de assinatura do contrato. Aí depois nas próximas agendas a gente entra mais no detalhe de toda essa parte da bancarização e do

**Eduardo Maçan:** Exatamente.

**Ana Lucia:** portfólio como um todo, que é a sessão dos contratos, a questão de como a gente funciona como agente de cobrança, aí probank, pros fundos e tudo mais, tá? M.

**Eduardo Maçan:** Sim. E resumindo, acho que isso daqui é uma um resumo antigo, na verdade, da do do que a gente tá eh considerando como a nova arquitetura dessa parte toda de desse da originação, como Anal comentou, que basicamente faz com que todas as os nossos produtos funcionem assim. O nosso cliente interage seja com através do com o lead form.

  
  

### 00:28:26

  

**Eduardo Maçan:** Deixa eu pegar a canetinha de novo aqui. Seja com os lead forms, sejam através de de operadores, né? Isso gera o um lead que é passa por alguma validação específica de cada BU. Uma vez que esse lead ele se torna uma LAN application, o esse modelo de orquestração, ele faz com que eh ele aciona componentes de jornada. Então, a gente tem, por exemplo, aquisição de de dados bancários, eh, você informar qual que é o seu Pix, por exemplo, esse é um componente de jornada, eh, que vai ser o mesmo para todos os produtos. O orquestrador define, poxa, tá no momento de solicitar documentos para essa pessoa. Então, o orquestrador vai invocar os componentes de arquitetura que solicitam o dado do cliente ali na sequência que ele que ele vai que ele tá passando na web. Como esses dados eles vão sendo todos armazenados dentro dessa mesma estrutura aqui de entidades e APIs, eles ficam disponíveis de maneira multicanal. Se a gente acionar esse usuário eh pela eventualmente ele ele saiu, né, da jornada web e a gente acionou ele pela pelo WhatsApp.

**Thiago Goncalves:** Ja.

**Eduardo Maçan:** A gente pode falar: "Olha, você não quer fazer o upload do seu documento por aqui? Isso seria um componente de jornada específico do canal WhatsApp,

  
  

### 00:30:01

  

**Eduardo Maçan:** que também alimentaria isso e também alimentaria alimenta o motor de orquestração para que esse lead continue andando. Então, com essa centralização de dados, com esse modelo de orquestração, separando o backend, a lógica da eh dos passos que precisa passar da experiência dele, a gente tá garantindo a a multicanalidade, que era um desejo antigo aqui da companhia, e a flexibilidade da gente poder alterar a jornada de uma maneira eh quase que eh ilimitada, né, de alterações, respeitando, claro, pré-requisitos de cada etapa da jornada de acordo com a necessidade de cada cliente de em específico. Então, se de repente um cliente for isento de de algum tipo de de verificação ou de solicitação, a gente nem apresenta para ele no fluxo essa esse componente que faz aquela aquela verificação, por exemplo. E então a gente consegue ter uma flexibilidade de jornadas e uma centralização de dados e multicanalidade. E é o primeiro projeto em que a gente tá tombando para essa nova arquitetura é o auto equity, né, os nossos produtos de empréstimo de altos, mas seguros já tá integrado também nesse nesse mesmo modelo de de entidades centrais aqui. Então, a gente começa a ter uma possibilidade muito maior de crossell entre nossos próprios produtos que eram bastante eh segregados entre si da devida as diferentes arquiteturas.

  
  

### 00:31:50

  

**Eduardo Maçan:** Esse é o modelo geral para todos os nossos produtos. daqui em diante. Claro, existem uma existe uma evolução, uma toda uma também o o pro pós-ordinação, pra gestão do portfólio que a gente vai entrar em mais detalhes. Acho que hoje não cabe no no nosso tempo numa próxima sessão. Inc.

**Tarcísio Barbosa:** Muito bom.

**Fabricia Doria:** Bom, aqui a gente vai falar um pouquinho da estrutura que a gente tem hoje dentro do contexto de foundation, Infosc e ITOPS, tá? Para dar uma visão geral aqui. Ã, beleza.

**Thiago Goncalves:** M.

**Fabricia Doria:** Ã, aqui hoje é a estrutura que a gente tem das lideranças, né? Então, em Foundation a gente tem o Jefferson, que tá aqui, que é o manager e o Rafa, que é o nosso principal. dentro de operações e corporate tools, o Leandro Razia é o lead. E dentro de segurança, a gente tem o Mateus, que é o manager, e a ida, que é a Lídia aqui, tá? Dentro da nossa estrutura geral, como é que a gente tá distribuído aqui, né? Eh, a gente tem foundation aqui, que tem esse escopo de atuação que vai desde toda a parte de apoio a aos times de engenharia, né?

  
  

### 00:33:16

  

**Fabricia Doria:** A parte de developer experience, observabilidade,

**Thiago Goncalves:** Ja.

**Fabricia Doria:** a gente tem uma squad que fica focada em cató, né, segurança de plataformas e agora recentemente a gente recebeu aqui o time de DBREs, tá? Em operações, a gente tá organizado ali com um time que olha para service desk, um time que olha para suporte N1 e nível 2, que é um trabalho que a gente tá fazendo ao longo desse ano de handover do do que a gente tem ali das engenharias, né? a gente não tinha essa estrutura de N2, isso tá sendo estruturado agora. E a gente tem uma squad de suport tooling que fica focada em trabalhar automações, construção de agentes aqui para que a gente consiga dentro desse contexto de operações aqui atuar de forma mais autônoma, né? E tem a área de corp tools aqui que tem toda a parte que cuida de todas as ferramentas corporativas aqui, cross creditas, tá? também é uma área que veio pra gente h não faz muito tempo. Olhando aqui um pouco do contexto de segurança, a gente tem quatro pilares, né? O pilar de governança, risco e compliance, um pilar de identity security, que olha aqui a parte de gestão de acessos e uma parte de product security que fica eh distribuída aqui em application security e cloud.

  
  

### 00:34:38

  

**Fabricia Doria:** E a gente tem área de defensiva, onde o nosso né Tarcí, a gente já falou, o nosso hoje é terceirizado, né? A gente não tem ainda dentro de casa uma parte de Cert e CTI e a parte de infrastructure e corporate security, tá? Que isso também agora tá fazendo parte dentro do contexto aqui de segurança, tá? Acho que o Rafa vai comentar um pouquinho aqui sobre o contexto de foundation para dar um pouquinho de de visão geral. Всё.

**Rafael Leonardo:** Boa. Eh, bom, falando de topologia, a gente essencialmente usa a AWS, exposição pública, IPI, CDN, eh, e IPI management, CDN e, eh, assuntos semelhantes, o AF e assuntos semelhantes. A gente usa Cloud FLIR eh, por motivos de negócio e, e regulatório, a gente tem dois ambientes diferentes na Amazon. a gente tem um dedicado para fintec e quase todos os contextos que o demonstrou e um dedicado para para aquilo que é da scd. Eh, então, enfim, aí são, né, aplicações que estão sobem. Eh, a gente essencialmente divide os nossos workloads em duas classificações, eh, produtivos e não produtivos. Então, pô, a gente eh algumas contas ou em espectro ou no outro essencialmente.

  
  

### 00:36:09

  

**Rafael Leonardo:** Eh, e aí para todas as nossas aplicações a gente busca ter paridade de ambiente. Então, eh, essencial, eu vou falar mais sobre isso mais para frente, mas essencialmente as aplicações precisam existir em staging para que elas possam existir em produção. Eh, a gente usa pelo menos duas eh zonas de disponibilidade nas regiões em que a gente está localizado e na maioria delas a gente usa cinco. Eh, sendo que a gente tem workloads em Westan, eh, Virgínia, West West, que é Oregon e eh algumas coisas em sian a por conta do SCD. Ah, bom, essencialmente para computer com EKS com S2, objectiz e na maioria dos nossos workloads transacionais RDS Post. Eh, falando de segurança, eh, essencialmente todo o nosso setup, por conta do requisito de regulatório maior, eh, é delegado para CD, onde a gente tem controles mais restritos que acabam eh sendo aplicados para fintec como um todo. Então, eh essencialmente eh serviços gerenciados pela Amazon, então Security Hub, Guardury, Decap, Cloud Trail e e Afins. HSM, enfim, para quem Ah, e aí, bom, falando de de um panorama mais amplo de como essas comunicações acontecem, hoje a CD ela tem conectividade com algumas redes da Financial Network, acontece via um player que provou essa capacidade pra gente, RTM.

  
  

### 00:37:54

  

**Rafael Leonardo:** Eh, e aí a SCD é responsável por governar esse tráfego de rede, então quem deveria ter acesso a isso? Eh, hoje isso tá 100% eh governado dentro dessa escopa aqui e essencialmente eh algumas rotas das redes financeiras são expostas para aceder em ambientes de stage em produção, sendo que a fintec ela tá completamente isolada nesse sentido e o que ela consome eh da rede financeira, ela consome por intermédio das aplicações que estão dentro do contexto da SCD. Ah, falando de observabilidade, a gente essencialmente usa o Deiradog como stack de monitoramento, tanto para eh sinais relacionados à infraestrutura, quanto pros workloads que a gente opera dentro da CRAS, é a única ferramenta de observabilidade em uso no momento. Ah, e bom, aqui um storytelling eh sobre como a infraestrutura da Creddos evoluiu. Acho que, pô, eu posso pular a maioria do conteúdo aqui e só focar no fato de que a gente tem aproximadamente 600 aplicações nesse momento. Eh, mais ou menos 95% de adoção da plataforma, eh, ou seja, né, 95% do total de aplicações da Creditas rodando na plataforma. Eh, aproximadamente 300 pessoas na engenharia como um todo, eh, sendo atendidas por 14 pessoas dentro do time de engenheiro de plataforma.

  
  

### 00:39:22

  

**Rafael Leonardo:** E o nosso essa sigla difícil aqui quer dizer time to first hello world. O tempo para você colocar uma nova aplicação no ar. É, considerando a curva de aprendizado do touring que a gente disponibiliza, é de aproximadamente 3 horas. Eh, falando do modelo que acreditas, enfim, adota para utilização de infraestrutura, eh, essencialmente as as squads de desenvolvimento elas interagem com núcleon e, eh, via Clitas, que é uma Cai que a gente desenvolve internamente. E aí o time de foundation essencialmente mantém, evolui o núcleo eucliditas e quando é necessário eh oferece suporte para os squads em detrimento de alguma necessidade, alguma dúvida ou etc sobre o produto. Mas os times têm total autonomia para operar sua própria infraestrutura ou enfim criar novos recursos. Eh, entrando um pouco mais no detalhe eh do que que compõe a plataforma, acho que, pô, vou de novo tentando entrar em muitos detalhes aqui, mas a interface de contato dos nossos times de engenharia com infraestrutura na Creditas hoje é o Creditas, né? Então ele é a porta de entrada e aí o Creditas sabe interagir com todos esses componentes aqui. Então, eh com eh gestão de E essa cor da caneta ficou péssima, mas beleza, melhorou. Eh, então com com a parte de certificado, exposição de rota, pipeline, gestão de infraestrutura como código, observabilidade ou a parte de comput e eventualmente oferece capacidades que

  
  

### 00:40:58

  

**Tarcísio Barbosa:** Não,

**Rafael Leonardo:** permitem que os usuários criem eh recursos que consum transacionais.

**Tarcísio Barbosa:** legal. Eh, aqui basicamente a gente usa tem algumas caixinhas aqui similares, né? Um com GitHub,

**Rafael Leonardo:** Pode.

**Tarcísio Barbosa:** o próprio Data Dog. aqui só estrutura que é diferente um pouco de vocês, mas acaba que dá quase na mesma, né, que vocês usam a WS e a gente usa o GCP, né, com com a Google, né, mas é só muda o nome ali da das caixinhas, mas no final é quase a mesma coisa. Bom,

**Ana Lucia:** E aí, uma dúvida que eu tenho que eu realmente não sei ali,

**Rafael Leonardo:** Так.

**Ana Lucia:** talvez ligo ou compras, teria que ajudar dado essas esses fornecedores que a gente compartilha, eh, por est debaixo de um mesmo conglomerado, eh, mesmo sendo contratos apartados e afim, vocês acham que valeria a gente avaliar se de alguma forma a gente poderia negociar em conjunto questão de valores? Faria sentido alguma coisa nesse sentido?

**Tarcísio Barbosa:** Acho que sim, né?

**Ana Lucia:** Ne.

**Tarcísio Barbosa:** Assim, tem, eu não sei, alguns que, por exemplo, tipo tu que vocês têm, eu acho que é muito por pela volumetria, né?

  
  

### 00:42:18

  

**Tarcísio Barbosa:** Mas eu não sei se eles têm muita margem de negociação, mas acho que é uma talvez o range, se tiver uma alta volumetria, pode diminuir, né, a quantidade de chamadas ali para um WhatsApp, alguma coisa do tipo. Eh, GitHub por cadeira também. Eh, o Data Dog, eu não me lembro se ele é por volumetria, mas eh

**Rafael Leonardo:** É por volet.

**Tarcísio Barbosa:** volumetria.

**Jefferson Schwantes:** por volumetria e serviços contratados.

**Tarcísio Barbosa:** E e aí no GCP, talvez esse que é um que eu na época que a gente comentou, né? A gente só fez esse, a gente renovou por um ano só com com a Google e depois a gente vai avaliando aos poucos, né, se como que a gente faz, se compensa, se migra para WS, continua na Google. É, o Fábio, ele tava comentando que vocês queriam trabalhar também em multicloud, então talvez seria até interessante deixar alguma coisa na Google. Então, mas acho que sim, Ana Lô, tem assim, acho que tem tem muito fornecedor ali, inclusive alguns de, não sei se o de birô que você comentou, não sei se era Rocket, alguma coisa do tipo, alguns ali que CAF, né, que que dá pra gente ir discutindo, sim, para negociar.

  
  

### 00:43:26

  

**Tarcísio Barbosa:** Acho que acho que legal.

**Aurelio Saraiva:** Eh,

**Ana Lucia:** Acho que depois a gente pode fazer um uma planilha e compartilhar, né,

**Aurelio Saraiva:** Oh.

**Ana Lucia:** o que que cada empresa usa

**Tarcísio Barbosa:** Não. Tá bom. Depois eu te passo. Não sei se não sei se eu consigo te achar no SL aqui, mas se eu te achar, eu te mando a lista de todos os fornecedores que a gente tem.

**Ana Lucia:** Tá bom.

**Aurelio Saraiva:** Uhum. Só comentando ali o do GitHub ali, né? Apesar de não ter repite, né? Eh, de cara vocês conseguiram usar todos os recursos do Enterprise, né? Que a gente tá na conta Enterprise, né? Então, e é basicamente só mover a ORG e vocês já ganham automaticamente todos os recursos ali com a autonomia que vocês têm hoje, sem misturar as coisas, né? É bem bem interessante,

**Tarcísio Barbosa:** Sim, sim.

**Aurelio Saraiva:** né?

**Tarcísio Barbosa:** Até porque a gente também só pode usar o Enterprise aqui, né, que é regulada.

**Aurelio Saraiva:** Ah.

**Tarcísio Barbosa:** Então não tem nem como fugir o cloud que a gente não sei como, não sei se a gente falou foi com Thago, acho que até do cloud que a gente precisa utilizar, né?

  
  

### 00:44:25

  

**Tarcísio Barbosa:** que é o Enterprise. E aí tem uma uma área do banco, né, que é a gestora. Aí ela utiliza o team e daí o time ele eh você não paga por token, né? Você tem tokens limitados, mas você acho que acessa a cinco cadeias, não tem uma uma estrutura de auditoria tão interessante. Daí de toda forma a gente tem que ficar no Enterprise. O custo da nossa mochila aí sai muito caro, né, desse ambiente mais regulado. Acho que a Lua também sofre um pouco disso, né, na CD.

**Ana Lucia:** Sì.

**Tarcísio Barbosa:** Então,

**Ana Lucia:** Yeah.

**Tarcísio Barbosa:** de boa.

**Rafael Leonardo:** Ah, bom, aqui um pouco mais under the rood, como é o ciclo de desenvolvimento do time de engenharia hoje. Então, essencialmente, eh, a gente usa o cloud, como você comentou, eh, para codificação local. E aí, quando isso tá pronto, eh, as pessoas envolvedoras abrem uma request. Eh, tem pr review, dependendo do nível de criticidade ou se o projeto é regulado ou não, eh tem a necessidade de code review por parte de eh níveis de senoridade específicos, a depender do tipo de mudança, do tipo de projeto crieticidade, enfim.

  
  

### 00:45:37

  

**Rafael Leonardo:** Eh, daí a gente tem um componente, uma app chamada P request Analyer, que essencialmente é responsável por eh fazer gestão de mudanças hoje na Creditas. Então, ele é um dos aprovadores obrigatórios de toda CQUT eh dentro da empresa. Enfim, virtualmente não é possível fazer push direto para def branch. E daí uma vez o PR aprovado a pessoa desenvolvedora com merge deploy desse artefato para produção. Eh, e essencialmente a gente faz deploys pequenos frequentes. Então, então a quantidade de deploys por dia, últimos dias que a gente era algumas centenas. Eh, preciso me atualizar com esse número, inclusive. Eh, e falando um pouco de números, pô, a gente opera mais ou menos 4.000 pods em 11 clusters cubernetes em sete contas diferentes, num contrato total de eh 8 milhões de dólares ano, considerando AWS, Deirador e GitHub, eh, para servir aproximadamente médias de de 120.000 1000 requisições por minuto. Eh,

**Tarcísio Barbosa:** E só uma dúvida, Rafael, eh,

**Rafael Leonardo:** boa.

**Tarcísio Barbosa:** todos os aqui, não sei se legado aí tem a mesma classificação para vocês, mas eh 100% do desenvolvimento hoje vocês mantém em cloud,

**Rafael Leonardo:** Sì.

  
  

### 00:47:12

  

**Eduardo Maçan:** Sì.

**Tarcísio Barbosa:** tudo tudo legado, tá bom? Não. Beleza.

**Rafael Leonardo:** Mateus

**Matheus Albarello:** Opa. Bom, boa tarde pessoal, tudo certo? Vamos falar um pouquinho aqui sobre segurança da informação ou infossec, como a gente carinhososamente chama aqui na Creditas. Eh, deixa eu passar aqui que eu tô com controle. falando um pouquinho do nosso time, de como a gente tá estruturado. Então, as nossas lideranças aqui, acho que a FA comentou bem, eh, a FA com R, o Zanon aqui nos representando como distinguisher na cadeira de manager e as nossas squads, como está a nossa distribuição, né? Então, tem a fotinho aí de cada um, eh, dos nossos tripulantes, né? Começando com GRC, Ident Security, Product Security, Defensive Security. Aqui acho que o próximo slide ilustra bem, é o time do SOC ali, time terceiro, né, SBT, que nos apoia aqui com a parte de operações de segurança, né, a triagem de alertas, enfim. Eh, e falando um pouquinho dos nossos pilares, então, como a gente tá estruturado, passamos por uma reestruturação recente aqui no no ano de 2026, eh, com base no assessment que nós fizemos aqui, né, F no começo desse ano, identificamos aqui um score de maturidade, eh, estabelecido aqui, então, o programa de aumentos de maturidade de Infossec para 2026. a gente definiu um plano de ações para sair então de um momento A, né,

  
  

### 00:49:00

  

**Matheus Albarello:** desse score de maturidade que foi identificado para chegar até o final de 26 aqui num momento B e conseguir uma evolução bem importante aqui no que tange os pilares de segurança da formação, né? tem toda uma programação nossa para atingir aqui essa evolução. Isso é um uma das uma das métricas que tá sendo tratadas a nível de companhia, né? que é super importante aqui, coloca eh Infossec numa posição de de destaque, mas também de responsabilidade, né, para correr em busca dessa dessa meta que a gente estabeleceu para isso. Então a gente eh estabeleceu esses quatro pilares, começando por GRC, a gente tem no pilar aqui de governança de Infossec, né, onde a a Ida, que tá aqui com a gente, a nossa lead, responsável tanto pelo pilar de GRC quanto de Identity Security. Olha aí, GC, né? Parte de risk management, conformidade regulatória, eh, TPRM, olhando aqui para paraa gestão de riscos com terceiros, GCN é um tema que também aqui fica com GC, né? Embora em algumas outras casas continuidade não fique em GRC, aqui é um tema que a gente tem tratado também, dentre outros, né? que não faria aqui extensivamente citar, mas todos os temas de governança e também de tecov de de ITSM, vamos dizer assim, clássico também.

  
  

### 00:50:35

  

**Matheus Albarello:** hoje está na liderança da ida, a Identity Security, né, um pilar que nós criamos para estabelecer aqui as conformidades de identidades, né, toda a parte de JML, famoso joy movers, levers, eh pensando no onboarding, offboarding, os nossos tripulantes, eh parte de governança também, o IGA, né, aqui com Identity Security e um por último um P, pensando uma visão de evolução de de maturidade aqui. Nossa gestão de acessos privilegiados também é um dos dos itens aqui desse pilar de Ident Security. Terceiro pilar aqui de product e o quarto aqui de defensive security. Hoje a gente não conta com um lead, né? Estão diretamente comigo. Eh, mas nós temos staff security engineers aqui em cada um desses pilares que apoiam aqui como lideranças técnicas, né? Então, product security, estabelecemos um pilar para olhar os temas de APSEC, né? application security, toda o ciclo de vida e segurança das nossas aplicações e dos novos produtos, novas features que que a gente lançar aqui enquanto creditas passam pela nosso nosso pilar aqui de product security, né? Deve ser cops, a parte de offensive security mesmo com e tudo mais, fica sobre a tutela de product security.

  
  

### 00:51:56

  

**Matheus Albarello:** Temos eh também desenvolvido o tema aqui de eh segurança ofensível com etical haft e tudo mais. Estamos passando agora por um pain test eh bem forte aqui nas nossas aplicações, vai trazer um resultado bacana aqui para product. E o último pilar eh Defensive Security, onde a gente tem comentou ali também search ficam nessa caixinha. parte de Drat Intel também a gente tá um dos pilares que a gente tá super desenvolvendo aqui em 26, eh, Network security, cloud security, end point security, temas mais mais maduros, eh, ao longo do da trajetória acreditas, mas que também a gente tem ações bem importantes aqui para para desenvolver. Por último, a gente destaca ali uma camada transversal de a, né, pessoal? Eh, falar aqui de de evolução sem comentada essa conexão e essa integração de a com todos os nossos pilares, eh, faz todo sentido pra gente conseguir rampar com mais velocidade aqui o tema de Infossec. Falando da operação atual, então o mapa aqui olhando para cada uma dessa desses pilares que a gente mostrou, né, RCE Product de Offensive, a gente tem eh uma série aqui de 125 atividades que hoje estão mapeadas eh para esses times. Cada uma delas com níveis de maturidade, obviamente, eh em estágios distintos, né, estágios diferentes.

  
  

### 00:53:27

  

**Matheus Albarello:** E aqui com uma provocação muito forte, né, do board e que é algo que a gente vem perseguindo aqui enquanto enquanto infossec, eh, olhar pro potencial de automações com AI, né? Então, a gente, opa, alguém pulou aí, alguém apertou aí. Eh, potencial de automações com EA. Então, que a gente fez todo um trabalho para identificar quais de todas essas atividades que nós conduzimos ou enfim, de todos os estágios aqui das 125 atividades, quais a gente teria maior potencial de automações com com EAI, né? Então, a gente tem aqui o alto, médio, baixo de todas as nossas atividades. Temos aí um potencial de 91% de de automações. Não significa que eh seriam serão as 91% totalmente conduzidas por AI, mas potencial de impacto aqui significativo de aceleração com AI, tá? Ah, para isso, então, a gente estabeleceu três camadas operacionais aqui para esse novo modelo de trabalho que a gente tem começado esse ano. Eh, olhando nesses três, eh, nessas três camadas operacionais, a gente tem o que a gente definiu, né, como autônomous, como augmented e como human.

  
  

### 00:54:41

  

**Matheus Albarello:** a essencialmente atividades que a e a opera e o humano supervisiona. A gente tem uma estimativa aqui de 40 50% de todas essas atividades eh sejam conduzidas de forma autônoma com tomada de decisões por pelos nossos agentes. Então, desde ali, como trouxe alguns exemplos, provisionamento de acessos, né, do JML, detecção de resposta a incidentes, eh, PT de vulnerabilidades críticas, compliance, monitoring, coisas que até no passado vocês podem pensar que a gente automatizaria, né, normalmente. É parte de argumento, né? O humano decide e acelera também aí 40% das nossas atividades e por último ali atividades conduzidas totalmente ou somente por humanos, né? N sem nenhuma automação com é a cerca de 5 a 10%. Essa é um pouco da nossa estratégia aqui, passando rapidamente pra gente conseguir matar a o time o time box, né? A parte de AI driven. Então a gente tem, como comentei, né? Somos fortemente provocados nesse tema e a gente estabeleceu aqui uma uma security stack na acreditas para para o tema de AI. Então, a gente definiu aqui quatro camadas, quatro layers que vão que a gente tá trabalhando, né?

  
  

### 00:55:58

  

**Matheus Albarello:** Vão ser, não, a gente já está trabalhando, já entregamos a a segunda ali que tá destacada em verde, a parte de visibilidade, né? Eh, estabelecemos aqui então um MCP Gateway Cloud Flare, que é a nossa solução hoje para para Tax Surface, para enfim toda nossa superfície de de ativos de assets hoje que são disponibilizados por meio da Cloud Flare, gestionados ali também. E pode falar,

**Tarcísio Barbosa:** Opa,

**Matheus Albarello:** Tarcis.

**Tarcísio Barbosa:** só uma dúvida. Eh, não sei quem que apresentou dos custos de Cláudia, que deu 8 milhões, né, dólar ano. Eh, tava Cloud FLIR, acho que não, né? Essa é a parte, né? Vocês t um custo mal pergunte. Vocês t custo quanto anual?

**Jefferson Schwantes:** Agora

**Tarcísio Barbosa:** Mais ou menos com a cloud flir que hoje a gente não tem. A gente não é

**Matheus Albarello:** eh, em torno de 2.5 milhão contratos

**Tarcísio Barbosa:** reais.

**Matheus Albarello:** reais.

**Tarcísio Barbosa:** Tá. Não, vamos lá.

**Matheus Albarello:** H aqui seguindo então, bom, as outras camadas também que a gente tem aqui previsto, né, para trabalhar com segurança de AI.

  
  

### 00:57:10

  

**Matheus Albarello:** Aqui uma breve exemplo da arquitetura de MCP Gateway foi entregue como que ela funciona em relação aos MCP clients, né, os como os usuários interagem hoje com as nossas camadas aqui, tanto de S services quanto eh de serviços internos que a gente utiliza com EA. Então a gente tá estabelecendo aqui, então estamos no momento de amadurecer, né, o o MCP Gateway junto com os nossos times de data aqui, principalmente o time do Thiago Gonçalves, que tava aqui com a gente e e outros, né, times de engenharia. Então o Sequir Gator ele é fundamental pra

**Fabricia Doria:** Acho que vale complementar aqui, Tarcísio, que e time que a gente buscou trazer uma visão mais do modelo operacional,

**Matheus Albarello:** gente.

**Fabricia Doria:** de como é que a gente tá organizado hoje, até porque a gente vai ter outros fóruns ali para se aprofundar no contexto de segurança, tá? Senão a gente ia tomar boa parte do tempo aqui com essa visão, tá bom?

**Matheus Albarello:** É, é isso, Leandro. Você vai falar de Jops?

**Leandro De Carvalho Rasia:** Sim, vou falar rapidamente aqui. Boa tarde, pessoal. Tudo bem? Eh, deixa eu vou puxar aqui nos no tempo que nós temos, né?

  
  

### 00:58:23

  

**Leandro De Carvalho Rasia:** Então, eh, a minha a minha frente aqui é uma frente relacionada a à Etiops, tá? E nós temos aqui uma uma frente de Só um pouquinho que deu um probleminha aqui, n? Tá. Então, nós temos um

**Fabricia Doria:** Acho que não tá compartilhando.

**Leandro De Carvalho Rasia:** time,

**Fabricia Doria:** Você atualizou lá, Leandro, porque tá compartilhando ainda aqui final de Infosc.

**Leandro De Carvalho Rasia:** é, ele tá aparecendo errado aqui.

**Fabricia Doria:** Tem que compartilhar de novo aqui, atualizar o o link ali.

**Rafael Leonardo:** Deixa eu dar um

**Fabricia Doria:** F5.

**Rafael Leonardo:** F5. Вот.

**Leandro De Carvalho Rasia:** Isso. Isso aí. Beleza. Então, nós temos aqui dentro do meu time, eu tenho três eh pequenas grupos de atuação, né? Service DEK, que é toda a parte de entrada ali de tickets de atendimento, de eh atendimento presencial, atendimento guitaria máquinas, eh formatações, etc. Temos time de N1, que é um primeiro nível de atendimento, eh, onde eles atendem ali as tickets, os tickets que podem ser, eh, realizados e fechados ali no primeiro nível.

  
  

### 00:59:44

  

**Leandro De Carvalho Rasia:** Temos o nível dois, que já já é um time maisor, e suport tooling, que é um time de que tem uma um foco de atuação em automações e uso de a, né, dentro de operações, potencializando todas as entregas que nós temos ali, tá? passar aqui rapidamente porque nosso tempo tá bem curto. Então a missão é garantir a continuidade, estabilidade e evolução das operações. Tanto acredita-se, tá? Buscando sempre a inovação, né? Nós temos ali uma frente, né? Tanto a os três pilares de confiabilidade e agilidade em ser inovador e já estamos ali eh prevendo uma migração de ITOPS para EIOPS, porque esse aí é o futuro de operações, né? Então operações conectadas com inteligência artificial. a gente já tá aos poucos indo nessa direção, num processo gradual de transformação que nós estamos fazendo dentro da Credita, tá? Ah, frente de atuação service DEK, né? né? Então, atendimento inicial, workplace, é gestão de equipamentos, onard, offboarding, né, de envio e busca de equipamentos da das equipes remotas, suporte presencial e a EOPS em si, que nós já estamos com algumas atividades, monitoramento preditivo, diagnósticos, usando a e automação de processos e a busca ali constante de eficiência, né, a gestão de iniciativas de KTLO, né, Rub de processo de KTLO.

  
  

### 01:01:02

  

**Leandro De Carvalho Rasia:** Atelió é um é um conceito creditas que eu não sei se é de conhecimento de todos, mas é uma uma keep the lights on, né? Eu cito na sequência aqui, eh, que é este aqui. Aqui a gestão contínua de operações, tá? Que são as estruturas. Só um pouquinho que tá voltando aqui. Estão contes, né? Resolução de dúvidas técnicas. É, é o que a gente precisa fazer para manter as luzes acesas, né? E isso a gente tá buscando da melhor forma trazer para dentro do time de operações para aliviar os times de engenharia, né? Então isso vai nos permitir ter um uma eficiência em termos de investimento no momento que a gente traz atividades que não precisam mais ser feitas por engenharia. Nós fazemos isso dentro do time de eh ITOPS. Temos ali a EOPS EAI, né? Então diagnósticos por EA, automações com N8N nós estamos utilizando fortemente dentro de operações. Então existem hoje já um um range aí de 30% de tickets que chegam em operações e são atendidos automaticamente por N8N.

  
  

### 01:02:15

  

**Leandro De Carvalho Rasia:** atendidos e fechados pelo MITEN. Eh, trabalhamos com SLA e OKRs, obviamente, né, que é necessário quando a gente fala de operações e atuamos com parceiros estratégicos para dar suporte e cocriar soluções junto com as BUUS, tá? E aqui por último, Corp Tools, que é um time que atua com todas as frentes relacionadas a backend de negócio, né? Só esse aqui é o último slide. eh atua basicamente com suporte projetos para todas essas áreas, né, listadas, people, legal, finance, supply, demais áreas corporativas. E esse time de cinco pessoas atua com todas essas soluções, né, o RP Oracle, Zorro, as três módulos que possui, CRM, expense, Supar, que é o a solução de suprimentos ali no nosso time de compras, o sior e todo o ambiente do ecossistema de people, gira/confence e demais. ecossistemas de back end. Então esses não são os únicos, né? Nós temos outras ferramentas que nós também damos retaguarda e implantamos projetos dentro dessas áreas, tá? Resumidamente, rapidamente é isso, tá pessoal?

  
  

### 01:03:28

  

**Fabricia Doria:** É, a gente buscou ser bem suscinto aqui, porque a gente sabia que a agenda de uma hora ia ser bem apertada para conseguir dar a primeira visão geral, tá, Tarcime? Mas agora a gente vai eh seguir aqui para próximas agendas,

**Tarcísio Barbosa:** Não, perfeito.

**Fabricia Doria:** tá?

**Tarcísio Barbosa:** Aí, obrigado aí pelo tempo de cada um aí, preparação material de gastar um tempinho aí com a gente.

**Fabricia Doria:** Investi, investi em vocês,

**Tarcísio Barbosa:** Muito bom.

**Fabricia Doria:** né? Mas era para realmente dar só um overview aqui. E aí agora com certeza a gente vai também ter outros momentos para se aprofundar um pouco mais, tá? Aí também é importante vocês nos darem os inputs. Eu tô olhando pro lado porque eu tô no meu monitor, desculpa. É importante vocês darem também os inputs daquilo que vocês gostariam ou precisam se aprofundar um pouco mais, tá? Pra gente também ser assertivo aqui nas próximas agendas, tá bom?

**Tarcísio Barbosa:** Não. Tá bom. Aí até para usar as mesmas eh nomenclaturas diáreas, aí eu vou tentar conversar um pouco mais na linha aí que vocês tm, né, para ficar mais fácil quando a gente falar, a gente aqui tem três pessoas do field, pô, mas e aí vocês têm quais divisões, né, onde que entra cada um. Então deixo que fica um pouco mais claro aí para saber com quem falar

**Matheus Albarello:** marca

**Fabricia Doria:** Tá bom,

**Tarcísio Barbosa:** também.

**Fabricia Doria:** tá bom. Depois a gente compartilha aqui também a apresentação para ficar fácil vocês também terem uma visão do time, quem que vocês contatam,

**Tarcísio Barbosa:** B,

**Fabricia Doria:** fica mais fácil também, tá?

**Tarcísio Barbosa:** tá bom.

**Fabricia Doria:** Beleza? Obrigada, tá pessoal?

**Tarcísio Barbosa:** Obrigado, pessoal.

**Idamar Bochnia:** Всё.

**Tarcísio Barbosa:** Valeu,

**Leandro De Carvalho Rasia:** Ай.

**Thiago GORSKI PINTO:** Muito obrigado.

**Leandro De Carvalho Rasia:** Yeah.

**Vinicius Regitano:** Muito obrigado.

**Fabricia Doria:** C

**Gustavo BENUTTO:** Valeu, ciao.

  
  

### A transcrição foi encerrada após 01:05:43

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
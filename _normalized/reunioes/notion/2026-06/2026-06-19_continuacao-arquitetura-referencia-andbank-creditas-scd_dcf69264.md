---
title: "Continuação: Arquitetura Referência - Andbank/Creditas/SCD"
date: 2026-06-19
datetime_madrid: "2026-06-19 18:01"
datetime_brt: "2026-06-19 13:01"
source: notion-meeting-notes
notion_page_id: 384ed3be185b8112a8d8c36adcf69264
notion_url: "https://app.notion.com/p/384ed3be185b8112a8d8c36adcf69264"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 5110
raw: _raw/reunioes/2026-06-19_continuacao-arquitetura-referencia-andbank-creditas-scd/notion-dcf69264.md
raw_id: reu-2026-06-19-continuacao-arquitetura-referencia-andba
---

# Continuação: Arquitetura Referência - Andbank/Creditas/SCD

## Resumo

### Tarefas
- [ ] Compartilhar apresentação com materiais e contatos dos times
- [ ] Agendar sessões futuras de aprofundamento em tópicos específicos
- [ ] Avaliar oportunidades de negociação conjunta de contratos com fornecedores (Twilio, GitHub, Datadog, AWS/GCP)
- [ ] Compartilhar lista completa de fornecedores da Creditas
### Progresso
**Arquitetura Geral**
- Creditas possui múltiplas unidades de negócio: autos, imóveis, insurance
- Arquitetura heterogênea devido a histórico de fusões e aquisições
- Plataforma unificada em desenvolvimento com componentes centrais: loan application, persons, documents, assets
**Stack Tecnológica**
- Migração de Ruby para Kotlin/Spring Boot como padrão (90% das aplicações)
- Algumas aplicações em Node (BFF) e Python
- Insurance: stack Microsoft (.NET Framework e .NET Core) sendo gradualmente migrada
- Orquestração: Camunda, N8n e Make para automações
**Produtos e Fluxos**
- **Seguros**: sistema multicalculo para unificação de catálogos de veículos e cotações, backoffice OGM, integração com seguradoras
- **Consignado**: novo produto já nasceu na plataforma unificada usando componentes de jornada
- **Originação**: fluxo desde lead form até assinatura de contrato, bancarização via SCD (autos) ou Oxy (home equity)
**Nova Arquitetura Unificada**
- Modelo de orquestração com componentes de jornada reutilizáveis
- Centralização de dados para garantir multicanalidade
- Flexibilidade para personalizar jornadas por cliente
- Primeiro projeto: migração de empréstimos de autos
- Objetivo: possibilitar cross-sell entre produtos
**Estrutura Organizacional**
- **Foundation**: Jefferson (manager), Rafa (principal) - developer experience, observabilidade, KTLO
- **Operações**: Leandro (lead) - Service Desk, N1/N2 (estruturação em andamento), Corp Tools
- **Segurança**: Matheus (manager), Aida (lead) - GRC, Identity Security, Product Security, Defensive Security
**Infraestrutura e Plataforma**
- AWS como cloud principal (US East 1, US West 2)
- EKS com EC2 para compute, S3 para storage, RDS Postgres
- Cloudflare para CDN e exposição pública
- Aproximadamente 600 aplicações (95% do total) rodando na plataforma
- 14 pessoas no time de engenharia de plataforma atendendo \~300 pessoas
- Tempo para nova aplicação no ar: \~3 horas
- Custo anual: \~\$8M (AWS, Datadog, GitHub)
- Média de 120 mil requisições por minuto
- DataDog para observabilidade
**Segurança da Informação**
- Reestruturação em 2026 com programa de aumento de maturidade
- SOC terceirizado
- 4 pilares: GRC, Identity Security, Product Security, Defensive Security
- 125 atividades mapeadas com potencial de 91% de automação com IA
- Meta: 40-50% das atividades conduzidas de forma autônoma por agentes
- MCP Gateway via Cloudflare entregue para Attack Surface Management
- Custo anual de segurança: \~\$2.5M
**IT Ops**
- Estrutura: Service Desk, N1, N2, suporte tooling
- Migração de IT Ops para AI Ops em andamento
- 30% dos tickets atendidos automaticamente pelo N8n
- Corp Tools: time de 5 pessoas gerenciando ERP Oracle, Zoho (Desk, CRM, Expense), Jira, Confluence
**Dados**
- Migração de dados de seguros para data lake da Creditas em andamento
- Arquitetura legada de seguros com BI antigo (anos 2000) sendo modernizada
- Forte amarração entre analítico e transacional sendo desfeita
### Bloqueios
**Questões em Aberto**
- Avaliar se negociação conjunta de contratos com fornecedores é viável considerando o conglomerado
- Definir tópicos específicos para aprofundamento nas próximas sessões
- Estratégia de multi-cloud: avaliar manutenção de recursos na Google vs migração completa para AWS

## Transcrição

Demos uma esquentadinha aqui na hora do almoço. Aqui tá muito frio, gente. Tá bizarro.
Rafa, você compartilha aí?
Vamos trocar um tempo porque não tá dando. Oi pessoal, boa tarde, tudo bem? Só o Rafael aí que deve estar em um lugar privilegiado. A galera que está aqui mais pro sul tá sofrendo. A gente fez aqui um roteirinho pra compartilhar um pouco com vocês. Aqui de uma visão geral da parte de arquitetura da Creditas, o Aurélio e a Analu vão poder conduzir. E aí depois a gente vai falar um pouquinho aqui como é que está a estrutura de operações.
Segurança e Foundation, para vocês também terem uma visão geral, tá bom?
Avança só um slide pra ver. Era só para saber se tinha sido incorporado ali o último. Bom, depois a gente, eu acho que ficou faltando aqui na apresentação um pouquinho da estrutura das tribos, dos squads, a gente complementa isso ao longo aqui. Falando da nossa arquitetura, vou me concentrar aqui.
A gente tem diversas unidades de negócio, autos, imóveis, insurance. E a gente também tem uma unidade... E essas unidades têm produtos... de veículos, de refinanciamento de veículos, imóveis, etc. E a gente teve um histórico bastante longo ali de fusões e aquisições.
Então a gente acaba tendo uma arquitetura bastante heterogênea. Mas cada BU, apesar de ter produtos ali muito parecidos em natureza, A maneira como eles construíram as suas soluções foi, ao longo do tempo, bastante diferente. Então pode passar, por favor. Dando um overview aqui, a gente tem uma...
uma parte desses componentes da arquitetura que é aquisição, que é responsável pelo topo do funil. O cliente chega através seja da app, seja da web. através de um parceiro, e ele tem ali acesso ao nosso lead form na web. ou através de integração direta de alguns parceiros através dessas APIs de B2B.
Isso tudo é uniformizado ali? Isso é disponibilizado para essas diferentes arquiteturas das BUs. Como um cliente chega dentro da Creditas?
Então, alto nível aqui. A gente tem uma plataforma interna que visa centralizar as informações. Essa caixinha aqui mais à esquerda, será que eu consigo... Eu não consigo apontar aqui, só o apresentador consegue. A extensão do application, persons, documents e assets são o núcleo ali da informação que vai sendo composta à medida que a gente vai interagindo com o cliente.
Solicitação de empréstimo completa, todas as informações. Isso vai sendo completado dentro dessas estruturas de dados e APIs. Aqui eu não vou me deter tanto na arquitetura de auto equity. Eu ia até perguntar aqui. Quando você fala que vai carregando os dados do cliente, é como se fosse um onboarding?
É só perguntando, fazendo um pouco do que a gente tem de onboarding para o cara fazer o cadastro digital na nossa plataforma, por exemplo. A gente atrasa o cadastro dele, depende do momento da jornada. Ao longo do fluxo a gente vai chamando regras de validação, regras de risco, e conforme isso vai se sofisticando, a gente vai entrando ali no momento de pedir documentos,
de validar documentos, a gente vai armazenando essas informações nesses componentes específicos do nosso sistema. Agora, o detalhe aqui, né? Isso daqui é a nossa plataforma unificada que já vem sendo desenvolvida há um bom tempo. todo esse restante aqui é o nosso legado que a gente está movendo para ela.
aplicações mais antigas que datam até quase da origem da Creditas. E como vocês estão fazendo essa reengenharia? Passando para a .NET? Esse core de alto aqui, Ele originalmente era em Ruby, mas a gente não tá fazendo tradução, a gente tá criando uma nova plataforma unificada para todos os produtos.
Acreditas em si ela nasceu com aplicação Ruby. que o Maçom citou. Ao longo do tempo, Adotamos Kotlin como linguagem padrão dentro da Creditas. Então basicamente hoje todas as nossas aplicações, diria que uns 90% delas talvez. Deve estar em Kotlin, com Spring Boot, que é o padrão. A gente tem algumas outras aplicações de Node também, na borda com um cliente com BFF.
E também algumas aplicações pontuais com Python. No entanto, a gente deve abordar talvez um pouco mais à frente. Seguros, quando a gente fez a aquisição, ela tinha uma stack 100% Microsoft. Algumas coisas em .NET Framework e outras em .NET Core. No geral, a stack padrão de todas as novas aplicações é Kotlin e acreditem?
Eu não vou entrar muito nessas caixinhas aqui, só colocar alguns termos que vocês vão acabar ouvindo bastante. A gente ouve falar... MDOS é o nosso middle office, a nossa aplicação em que os operadores, os consultores... os operadores de customer experience interagem com essas informações.
um início ali de orquestração feita originalmente com o Camunda. Home, tem uma...
Home tem uma estrutura parecida também de sincronização. A orquestração de ROM também é feita através do Camunda e de muita automação feita com o Make e hoje em dia com o N8n. Muitos processos automatizados foram feitos automaticamente. A automação foi feita através dessas ferramentas.
interagem com esse cord home. Aqui no banco a gente tem pouquíssimo uso do ETN, basicamente com a gestora, com o pessoal que usa e tudo mais, fazer a orquestração de serviços. Vocês usam com o próprio time de desenvolvimento mesmo? A gente acaba em engenharia fornecendo APIs e os controles de acesso.
Para que eles possam compor essa ponte com o negócio. O princípio disso é suprir rapidamente uma necessidade que deveria, aquilo que se tornar perene, ser incorporado ao nosso design arquitetural. Então em tese são coisas que deveriam ser mais temporárias.
A gente tem alguns usos do n8n também. para fazer alguma automação rápida usando os nossos APIs ali. E o time de segurança também tenha usado outras pequenas informações do NPM. Eles usando um pouco mais para estruturação de fluxos.
Vou passar aqui um pouquinho por seguros. Eu estou indo rápido porque eu quero falar mais sobre o mundo para onde a gente está indo agora, porque essa é a arquitetura que eu considero a oficial da Creditas daqui para frente. Para expor um pouco as diferentes arquiteturas que a gente tem, nas diferentes Business Units, e ter essa troca.
Aqui em Seguras a gente também veio de uma aquisição. Ainda está majoritariamente em .NET e a gente ao longo do tempo agora com esse movimento de unificação de arquitetura tende a diminuir. É uma coisa que deve acontecer ao longo do tempo. A gente tem também, né?Uma pessoa chega
Ainda tá com a nomenclatura antiga aqui de Minuto, né? Ela chega através de um Lead Form, coloca algumas informações como o tipo do veículo que ela quer, o tipo da cobertura que ela espera. através de um sistema chamado multicalculo. A gente uniformiza todos os catálogos de veículos.
A linguagem de cada seguradora, como é que a gente conversa, como é que a gente interage com os sistemas deles, integrar isso tudo e traduzir para uma versão unificada Acreditas. Olha, seu carro aqui na Porto vai ter essa cobertura, vai ter esse custo.
Na Bradesco vai ter essa outra cobertura e esse outro custo. Mas a gente acaba tendo que unificar todos esses catálogos de veículos, os planos que as seguradoras oferecem, isso é uniformizado dentro desse multicalculo. onde a gente apresenta para o usuário as cotações e aí a gente faz a coleta de todas as informações.
O consultor precisa interagir e complementar a gestão feita nesse sistema de backoffice que a gente chama de OGM. E uma vez que o usuário está pronto, fez o pagamento, a gente leva isso de volta para as seguradoras por um processo que a gente chama de transmissão.
A gente cuida só do lead, quem faz a cobrança, quem faz a emissão da apólice, que depois volta para a gente gerenciar a apólice emitida? Aqui dentro do AGM, acaba sendo a seguradora. A gente só agrega, encontra a melhor oferta para o cliente, captura alguns dados dele de pagamento, mas por exemplo análise de risco e todas essas coisas.
acabam sendo feitas dentro das seguradoras com suas próprias políticas.
Essa esteira aí, bem complexa, vamos dizer assim, pode ser distribuída para a estrutura de base de dados, né? Vocês têm um data lake, alguma coisa? Porque imagino que vocês devem rodar... No caso de seguros, a gente estava fazendo um trabalho grande de levar essas informações para o data lake da Creditas.
Tinha muita coisa ainda em bases transacionais lá, mas eu não sei, Thiago, se você quiser falar um pouquinho sobre o Data Lake, a nossa estrutura aqui em geral. Eu vou falar isso na minha parte, mas acho que só falando de seguros. Mas basicamente a arquitetura de seguros ali, desde quando a gente comprou, é uma arquitetura, um estilo BIzão bem antigo aí, anos 2000. Tem um banco de BI, uma réplica e o transacional, né? Basicamente tudo que tá indo ali passa pro...
para o BI e muito baseado em procedures. E agora a gente tá modernizando isso para vir para o ambiente com Lake e reaproveitando toda a arquitetura que a gente já tem como creditas. E tem muita amarração entre o analítico e o tradicional. Estamos descobrindo agora com esse processo de imigração.
Obrigado, perfeito. Deixa eu achar vocês de novo, porque eu saí rapidinho aqui da tela e perdi a... Então a gente tem esse novo produto, que é o consignado. E teve essa mudança de agora o consignado é feito através da carteira de trabalho online, etc.
E esse daqui já nasceu usando aqueles componentes de plataforma que eu mencionei integralmente, um modelo de orquestração muito parecido com aquele que a gente adotou pra Acreditas como um todo. Então o que acontece lá, a gente também tem o lead form próprio lá do consignado.
Isso entra para um orquestrador que vai cuidar de fazer a comunicação. jogar aqui para dentro das nossas políticas, expor para o backoffice benefits usando todas essas ferramentas internas aqui da plataforma única. usando a Loon Application, que é o agregador das entidades de pessoa com dados pessoais.
Se a pessoa voltou, a gente mantém essa estrutura. Os documentos anexos e validados. A gente tem a estrutura toda de informação e das validações feitas em cima daquele veículo. Eu não mencionei aqui, mas o orquestrador chama também as políticas internas.
Uma vez tudo resolvido, o desembolso é feito. Então isso daqui é quase que a única coisa na nossa arquitetura. A gente pode se deter um pouquinho mais sobre ela, que não faz parte da nova arquitetura ainda, é esse modelo do orquestrador. próprio para esse novo produto consignado, mas agora a gente evoluiu o modelo e em algum momento a gente vai transferir também essa...
essa parte de ser orquestrador proprietário desse produto para o nosso novo orquestrador.
Aproveitando para complementar, Aqui na Creditas a gente tá tentando cada vez tirar mais essa segregação, mas a gente basicamente tem o fluxo de originação e portfólio. Então quando o Massa apresenta esses desenhos aqui, a gente tá falando bastante de uma parte do fluxo de originação.
criação de lead, complemento desse cadastro. Aqui a gente tem as análises de risco de crédito, análise de risco de fraude durante esse processo. E aí esses desenhos vão até o momento da assinatura do contrato do cliente. Tudo isso a gente faz dentro de casa, são sistemas internos.
E como o Márcio trouxe, quando a gente foi fazer o novo consignado no ano passado, a gente já tentou disrupitar o que a gente tinha. Criar blocos de sistema que encapsula tanto o back quanto o front-end. que a gente coloca na jornada para fazer esse cadastro e essa análise desses dados.
Que tá colocando esse modelo em outras etapas do fluxo, então o endereço e tudo que uma ação vai passar nesse desenho do to be. Quando a gente tem a parte da assinatura, a gente trabalha com dois bancarizadores. E a gente fala que a originação termina quando o dinheiro vai na conta do cliente. Então, a originação depois ainda tem a etapa da bancarização. A gente tem como bancarizador a nossa própria CCD.
De home equity a gente não bancariza com a nossa SCD. A gente não pode usar nossa SCD para bancarizar. A gente usa uma outra empresa que é a Oxy. Então tudo isso aqui que a gente tá vendo é até a etapa de assinatura do contrato. A seção dos contratos, a questão de como a gente funciona de cobrança.
Resumindo, acho que isso daqui é um resumo antigo. dessa parte toda da originação, que basicamente faz com que todos os nossos produtos Funciona assim, o nosso cliente interage, seja com os lead forms, Sejam através de operadores, isso gera o lead que passa por alguma validação específica de cada BU.
Uma vez que esse lead se torna uma low application, esse modelo de orquestração aciona componentes de jornada. Então a gente tem, por exemplo, aquisição de dados bancários. Isso é um componente de jornada. que vai ser o mesmo para todos os produtos. O orquestrador define: está no momento de solicitar documentos para essa pessoa.
Como esses dados vão sendo todos armazenados dentro dessa mesma estrutura de entidades e APIs, Eles ficam disponíveis de maneira multicanal. Se a gente acionar esse usuário, eventualmente ele saiu. A gente acionou ele pelo WhatsApp. Isso seria um componente de jornada específico do canal WhatsApp, que também alimenta o motor de orquestração para que esse lead continue andando.
Então, com essa centralização de dados, com esse modelo de orquestração, separando o back-end, a lógica da... Dos passos que ele precisa passar na experiência dele, a gente está garantindo a multicanalidade, que era um desejo antigo aqui da companhia.
e a flexibilidade de a gente poder alterar a jornada de uma maneira quase que ilimitada de alterações respeitando pré-requisitos de cada etapa da jornada, de acordo com a necessidade de cada cliente específico. Então se de repente um cliente for isento de algum tipo de
a gente nem apresenta para ele no fluxo esse componente que faz aquela verificação. E uma centralização de dados e multicanalidade. E o primeiro projeto em que a gente tá tumbando para essa nova arquitetura. nos produtos de empréstimo de autos. Mas seguros já está integrado também nesse mesmo modelo?
Então a gente começa a ter uma possibilidade muito maior de cross sell entre nossos próprios produtos. Segregados entre si devido às diferentes arquiteturas.
Este é o modelo geral para todos os nossos produtos daqui em diante. Também o propósito de geração para gestão do portfólio. Hmm...
God morgen for igjen.
Bom, aqui a gente vai falar um pouquinho da estrutura que a gente tem hoje dentro do contexto de Foundation, InfoSec e ITOps, tá? Para dar uma visão geral aqui.
Um...
Aqui hoje é a estrutura que a gente tem das lideranças, então em Foundation a gente tem o Jefferson, que é o manager, e o Rafa, que é o nosso principal. Dentro de operações e corporate tools, o Leandro Raziel lead, e dentro de segurança a gente tem o Matheus, que é o manager e a Aida, que é a lead aqui, tá?
Dentro da nossa estrutura geral, como é que a gente está distribuído aqui? A gente tem foundation aqui que tem esse escopo de atuação. Desde toda a parte de apoio aos times de engenharia, parte de developer experience, observabilidade, a gente tem uma squad que fica focada em KTLO.
E em operações a gente está organizado com um time que olha pra Service Desk, um time que olha pra suporte N1 e N2, que é um trabalho que a gente está fazendo ao longo desse ano de handover do que a gente tem ali das engenharias, né? A gente não tinha essa estrutura de N2, isso está sendo estruturado agora.
E tem a área de Corp Tools aqui, que cuida de todas as ferramentas corporativas aqui cross-creditas, tá? Também é uma área que veio pra gente não faz muito tempo.
Olhando aqui um pouco do contexto de segurança, a gente tem quatro pilares: o pilar de governança, risco e compliance, um pilar de identity security, que olha aqui a parte de gestão de acessos e IAM. Uma parte de product security que fica distribuída aqui em application security e cloud, e a gente tem a área de defensive onde o nosso SOC, Tarcísio, a gente já falou, nosso SOC hoje é terceirizado, a gente não tem ainda dentro de casa.
uma parte de C-Cert e C-TI e a parte de Infraestrutura e Corporate Security. Acho que o Rafa vai comentar um pouquinho aqui sobre o contexto de Foundation, para dar um pouquinho de visão geral.
Bom, falando de topologia, a gente essencialmente usa AWS e exposição pública. API, CDN e assuntos semelhantes. A gente usa Cloudflare? Por motivos de negócio e regulatório. e dedicado para aquilo que é da SCD. A gente essencialmente divide os nossos workloads em duas classificações, produtivos e não produtivos.
Algumas contas são um espectro. Para todas as nossas aplicações. Sim, falando sobre isso mais pra frente, aquelas possam existir em produção. A gente fez pelo menos duas Zonas de disponibilidade nas regiões em que a gente está localizado e na maioria delas a gente usa cinco. Sendo que a gente tem workloads em US East 1, Virginia, US West 2 que é Oregon.
Essencialmente para compute a gente usa EKS com EC2, Object Storage com S3. Na maioria dos nossos workloads transacionais, RDS Postgres, falando de segurança, essencialmente todo o nosso setup. regulatório maior é delegado para a CBD, onde a gente tem controles mais restritos que acabam sendo aplicados para a fintech como um todo.
Essencialmente serviços gerenciados pela Amazon, então Security Hub, GuardDuty, Backup, CloudTrail e afins.
Falando de um panorama mais amplo de como as comunicações acontecem... Ela tem conectividade com algumas redes da Financial Network. E a ESD é responsável por governar esse tráfego de rede. Algumas rotas das redes financeiras são expostas para CD em ambientes de staging e produção.
da rede financeira ela consome por intermédio das aplicações que estão dentro do contexto da ACD.
Falando de observabilidade, a gente essencialmente usa o DataDog como stack de monitoramento, tanto para sinais relacionados à infraestrutura quanto para os workloads que a gente opera dentro da Kubernetes. Aqui um storytelling sobre como a infraestrutura da Criticas.
só focar no fato de que a gente tem aproximadamente 600 aplicações nesse momento. ou seja, 95% do total de aplicações da Creditas rodando na plataforma. Aproximadamente 300 pessoas na engenharia como um todo. sendo atendidas por 14 pessoas dentro do time de engenharia de plataforma.
O tempo para você colocar uma nova aplicação no ar, considerando a curva de aprendizado do Turing que a gente disponibiliza, é de aproximadamente três horas. Falando do modelo que a Creditas adota para... Essencialmente, as squads de desenvolvimento interagem com o Nukleon via kreditus.
E aí, o time de foundation essencialmente mantém e evolui o núcleo de IGTs. alguma necessidade, alguma dúvida, etc sobre o produto, mas os times têm total autonomia para operar a sua própria infraestrutura ou criar novos recursos. Entrando um pouco mais no detalhe do que compõe a plataforma, a interface de contato dos nossos times de engenharia.
Ele é a porta de entrada e aí o Creditas sabe interagir com todos esses componentes aqui. Então, com a parte de ser certificado, exposição de rota, pipeline, gestão de infraestrutura como código, observabilidade ou a parte de compute? e eventualmente oferece capacidades que permitem que os usuários criem recursos.
Aqui basicamente a gente usa, tem algumas caixinhas aqui similares, o próprio Datadog. Quase na mesma, vocês usam a AWS e a gente usa o GCP. Quase a mesma coisa.
E aí uma dúvida que eu tenho, que eu realmente não sei. Por estar debaixo de um mesmo conglomerado, mesmo sendo contratos apartados e afim? De alguma forma a gente poderia negociar em conjunto? Eu não sei alguns, por exemplo, o Twilio que vocês têm, eu acho que é muito pela volumetria, mas eu não sei se eles têm muita margem de negociação.
Acho que talvez o range, se tiver uma alta volumetria, pode diminuir a quantidade de chamadas ali para o WhatsApp, alguma coisa do tipo. GitHub por cadeira também? O Datadog eu não me lembro se ele é por volumetria. E aí no GCP, a gente renovou por um ano só com a Google.
E depois a gente vai avaliando aos poucos se migra para a AWS, continuar na Google. O Fábio estava comentando que vocês queriam trabalhar também em multi-cloud, então talvez seria até interessante deixar alguma coisa na Google. Mas acho que sim, tem muito fornecedor ali.
E discutir sempre para negociar, acho que é legal. Depois eu te passo. Vai ser o chat mais da lista de todos os fornecedores que a gente tem. De cara vocês conseguiram usar todos os recursos do Enterprise. Então, é basicamente só mover a org e você já ganha automaticamente todos os recursos ali com a autonomia que vocês têm hoje sem misturar as coisas.
É bem interessante. Até porque a gente também só pode usar o Enterprise aqui. Foi o Claudio, não sei se a gente falou, foi com o Thiago, acho? Aí ela utiliza o TIM. Você não paga por token, você tem tokens ilimitados. O custo da nossa mochila sai muito caro nesse ambiente mais regulado.
Sí.
Let's go.
Bom, aqui um pouco mais under the hood, como é o ciclo de desenvolvimento do time de engenharia hoje. Quando isso está pronto, as pessoas desenvolvedoras abrem uma pull request. Tem a necessidade de code review por parte de níveis de senioridade específicos?
A gente tem um componente, uma app chamada Request Analyzer, que essencialmente é responsável por... Hoje ele é um dos aprovadores obrigatórios. Fazer push direto pra TheFourBranch, e essencialmente a gente faz deploys frequentes. Preciso me atualizar com esse número.
pods em 11 clusters kubernetes em 7 contas diferentes, num contrato total de 8 milhões de dólares ano considerando o AWS, Datadog e GitHub. Para servir aproximadamente média de 120 mil requisições por minuto.
E só uma dúvida, Rafael? 100% do desenvolvimento hoje vocês mantêm em cloud?
Tudo legado? Beleza.
Mateus?
Opa, bom, boa tarde pessoal, tudo certo? Vamos falar um pouquinho aqui sobre segurança da informação, ou infosec, como a gente carinhosamente chama aqui na Creditas. Falando um pouquinho do nosso time, de como a gente está estruturado. A nossa cadeira de manager e as nossas squads.
dos nossos tripulantes, começando com GRC, Identity Security, Product Security, Defensive Security. Acho que o próximo slide ilustra bem o time terceiro, SBT, que nos apoia com a parte de operações de segurança, triagem de alertas, enfim. Falando um pouquinho dos nossos pilares, então, como a gente está estruturado. Passamos por uma reestruturação recente aqui no ano de 2026.
Com base no assessment que nós fizemos aqui no começo desse ano, identificamos aqui um score de maturidade. Estabelecido aqui então o programa de aumento de maturidade de infosec para 2026, a gente definiu um plano. para sair então de um momento A né, para chegar até o final de 2006 aqui.
No momento B, conseguiu uma evolução bem importante. Para atingir essa evolução, isso é uma das métricas que estão sendo tratadas a nível de companhia. em uma posição de destaque, mas também de responsabilidade para correr em busca dessa meta que a gente estabeleceu.
Para isso, então, a gente estabeleceu esses quatro pilares, começando por Jair C. A gente tem um pilar aqui de governança, de InfoSec, onde a Aida que está aqui com a gente, nossa lead responsável. Tanto pelo pilar de GRC quanto de Identity Security. Olhando o GRC clássico, parte de Risk Management, conformidade regulatória, TPRM, olhando para gestão de riscos com terceiros.
GCN é um tema que também fica com o GRC. Dentre outros, extensivamente citar, mas temos de governança. A identity security, outro pilar que nós criamos para estabelecer aqui as conformidades de identidades. HTML, o famoso Join, Mover, Leaver, pensando em onboarding e offboarding dos nossos tripulantes.
E por último, pensando na visão de evolução de maturidade aqui, nossa gestão de acessos privilegiados também. Terceiro pilar de Product e o quarto de Defensive Security. mas nós temos staff security engineers aqui em cada um desses pilares, que apoiam aqui como lideranças técnicas. Então product security estabeleceu um pilar para olhar.
Os temas de AppSec, Application Security, todo o ciclo de vida de segurança das nossas aplicações. deve ser a parte offensive security mesmo. sobre a tutela de product security. bem forte aqui nas nossas aplicações. A parte de Intel também é um dos pilares que a gente está super desenvolvendo aqui em 26.
Network security, cloud security, temas mais maduros ao longo da trajetória. Por último, a gente destaca ali uma camada transversal de A. comentar essa conexão e essa integração de A com Togui faz todo sentido para a gente conseguir rampar com mais velocidade aqui o tema de infosec.
Falando da operação atual, então o mapa aqui olhando para cada um desses pilares que a gente mostrou. Uma série de 125 atividades que hoje estão mapeadas para esses times. Cada uma delas com níveis de maturidade, obviamente. E aqui com uma provocação forte do board é olhar para o potencial de automações com AI.
O potencial de automações com AI, então a gente fez todo um trabalho para identificar. quais a gente teria maior potencial de automações com AI? Temos aí um potencial de 91% de automações. Para isso então a gente estabeleceu três camadas operacionais aqui.
A gente tem começado esse ano, olhando nessas três camadas operacionais, o que a gente definiu como autônomos. human-led, essencialmente atividades que a IA opera. 40%, 50% de todas essas atividades sejam conduzidas de forma autônoma, com tomadas de decisões pelos nossos agentes.
Então desde ali, como trouxe alguns exemplos, provisionamento de acessos, detecção de respostas a incidentes, patch de vulnerabilidades críticas, compliance, coisas que até no passado vocês podem pensar que já automatizaria. A partir de argumento, o humano decide e acelera 40% das nossas atividades.
essa é um pouco da nossa estratégia aqui. Então, como comentei, somos provocados nesse tema. A gente já está trabalhando e já entregamos a segunda, que está destacada em verde, a parte de visibilidade. Estabelecemos aqui então um MC Gateway via Cloudflare, que é uma solução hoje para Attack Surface.
ativos de assets hoje que são disponibilizados. A pessoa, uma dúvida, não sei quem apresentou dos custos de Cláudia, que deu 8 milhões valorizando. Estava Claudia Fleury? Vocês têm um custo anual mais ou menos? Em torno de 2.5 milhão.
Aqui seguindo então as outras camadas também que a gente tem aqui previsto, né? Segurança de AI aqui, um breve exemplo da arquitetura de MCP Gateway foi entregue, como ela funciona em relação aos MCP Clients, como os usuários interagem hoje. Com as nossas camadas aqui tanto de SaaS services quanto de serviços internos que a gente utiliza com EA.
Estamos num momento de amadurecer, né? O MCP Gateway junto com os nossos times de data aqui, principalmente, o time do Thiago Gonçalves, que estava aqui com a gente. E outros times de engenharia. Senão a gente ia tomar boa parte do tempo aqui com essa visão, tá bom?
Vou falar rapidamente aqui, boa tarde pessoal, tudo bem? Então, a minha frente é relacionada à Etiopes, né? E nós temos aqui uma frente... Acho que não está compartilhando, você atualizou lá, Leandro? Dá um F5.
Beleza. Então dentro do meu time eu tenho três pequenos grupos de atuação. Toda a parte de entrada ali, de tickets de atendimento. Temos o time de N1, que é o primeiro nível de atendimento, onde eles atendem os tickets que podem ser realizados e fechados ali no primeiro nível. Temos o nível dois, que já é um time mais sênior e suporte tooling.
de automações e uso de A dentro de operações. A missão é garantir a continuidade, estabilidade e evolução das operações. Nós temos ali uma frente, tanto os três pilares de confiabilidade, agilidade e ser inovador e já estamos ali prevendo uma migração de IT ops para AI ops.
Esse aí é o futuro de operações conectadas com inteligência artificial. Os serviços de atuação, Service Desk, atendimento inicial, Workplace, gestão de equipamentos, onboarding, offboarding, envio e busca de equipamentos das equipes remotas. AIOps em si, que nós já estamos com algumas atividades, monitoramento preditivo, diagnósticos usando IA e automação de processos.
O Cathelio é um conceito, não sei se é de conhecimento de todos. Keep the Lights On, né? A gestão contínua de operações.
Resolução de dúvidas técnicas é o que a gente precisa fazer para manter as luzes acesas. Isso a gente está buscando da melhor forma. para aliviar os times de engenharia. Isso vai nos permitir ter uma eficiência em termos de investimento. Temos ali AIOps AI, automações com N2N, nós estamos utilizando fortemente dentro de operações.
Existem hoje um range de 30% de tickets que chegam em operações e são atendidos automaticamente pelo N8N. Trabalhamos com SLI e OKRs, obviamente, que é necessário quando a gente fala de operações. E atuamos com parceiros estratégicos para dar suporte e co-criar soluções junto com as BUs.
E aqui por último, o CorpTools, que é um time que atua com todas as frentes relacionadas a backend de negócio. Atua basicamente com suporte em projetos para todas essas áreas listadas. E esse time de cinco pessoas atua com todas essas soluções. O RP Oracle, Zoho, as três módulos que possuem, Desk, CRM e Expense.
Gira, barra Confluence e demais ecossistemas de backend. Damos retaguarda e implantamos projetos dentro dessas áreas. Resumidamente, rapidamente é isso, pessoal.
A gente buscou ser bem sucinto aqui porque a gente sabia que a agenda de uma hora ia ser bem apertada. Mas agora a gente vai seguir aqui para próximas agendas, tá? Investi em vocês. Com certeza a gente vai também ter outros momentos para se aprofundar um pouco mais.
Aí também é importante vocês nos darem os inputs daquilo que vocês gostariam ou precisam se aprofundar um pouco mais. Tá bom. E até para usar as mesmas nomenclaturas de áreas, eu vou tentar conversar um pouco mais na linha que vocês têm, para ficar mais fácil.
A gente aqui tem três pessoas do field. Tá bom, tá bom. Depois a gente compartilha aqui também a apresentação para ficar fácil vocês também terem uma visão do time, quem que vocês contatam, fica mais fácil também, tá? Beleza. Obrigada, tá pessoal. Muito obrigado. Muito obrigado.

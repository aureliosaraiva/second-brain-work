---
title: Technology Leadership Sync
date: 2026-08-19
datetime_madrid: "2026-08-19 16:02"
datetime_brt: "2026-08-19 11:02"
source: notion-meeting-notes
notion_page_id: 3c1ed3be185b81328d91f83afd0cb59d
notion_url: "https://app.notion.com/p/3c1ed3be185b81328d91f83afd0cb59d"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 7589
raw: _raw/reunioes/2026-08-19_technology-leadership-sync/notion-fd0cb59d.md
raw_id: reu-2026-08-19-technology-leadership-sync
---

# Technology Leadership Sync

## Resumo

### Tarefas
- [ ] Verificar como está funcionando o upload de dados do sem-grafo e covers atualmente
- [ ] Expor a API do Backstage via Kong ou proxy via front para permitir acesso aos MCPs
- [ ] Alinhar com o time de Vini sobre a implementação do MCP do Backstage na Cloudflare
- [ ] Explorar a implementação do CloudFlare Daemon dentro do cluster para acesso a recursos privados
- [ ] Criar instrumentação para Node e parametrizar injeção automática de atributos
- [ ] Explorar o OpenTelemetry Weaver para registro de atributos de Span
- [ ] Realizar follow-up dedicado sobre guidance de observabilidade com o time de observabilidade
- [ ] Ajustar formulário de pós-mortem para incluir classificação de tier das aplicações
- [ ] Revisar e apresentar proposta final de matriz de severidade de incidentes e SLAs para liderança sênior
### Progresso
- **Safe Settings Sync:** Implementada melhoria para filtrar repositórios arquivados, reduzindo o tempo de full sync de 2-3 horas para aproximadamente 2 horas
- **Instrumentação do Plugin:** Nova instrumentação detalhada implementada usando traces ao invés de logs, fornecendo visibilidade de regras, IPs de origem, detalhes de requisição e principal
- **Dashboards e Métricas:** Capacidade de explorar tráfego em tempo real, agrupar por atributos e gerar métricas com base em spans sem custo adicional na cota de APM
- **Autenticação no Plugin:** Atributos de autenticação já implementados no plugin, permitindo busca por atributos tanto no CreditaJWT quanto na Lib de Autenticação
- **MCPs do Backstage:** MCPs criados localmente para análise de aplicações e análise de segurança
- **Análise de Pós-Mortems:** Revisão completa dos últimos 90 dias mostra 162 incidentes, 82 pós-mortems publicados (de 124 elegíveis), apenas 14 itens de ação criados e 6 concluídos
### Bloqueios
- **Acesso ao Backstage:** Necessidade de expor o Backstage para permitir acesso aos MCPs via Cloudflare sem comprometer a segurança
- **Autenticação do Backstage:** O plugin JDAPT não funciona com a autenticação própria do Backstage
- **Cloudflare e Ingress:** Cloudflare não consegue acessar o Ingress diretamente, precisa passar pelo Kong
- **Priorização:** Implementação do CloudFlare Daemon está parada nos roadmaps de Foundation e InfoSec por falta de use case
- **Cultura de Observabilidade:** Times não acompanham métricas de negócio mesmo quando existem, falta ownership e disciplina de acompanhamento
- **SLA de Incidentes:** SLAs de engajamento e resolução só são respeitados dentro do horário comercial, times não fazem plantão
- **Classificação de Incidentes:** Muitos bugs estão sendo classificados como incidentes, poluindo a visão e métricas
- **Adoção de IA:** Aceleração do desenvolvimento com IA está criando gap, times têm menos disciplina para acompanhar deploys no Datadog
### Discussões Principais
**Observabilidade com Traces vs Logs**
A equipe discutiu extensivamente a mudança de logs para traces/spans como forma de melhorar a observabilidade. A abordagem usando traces oferece:
- Retenção automática de casos com erro ou performance fora da média por 15 dias
- Possibilidade de criar métricas customizadas via Spanful Metrics
- Visibilidade do trace completo, não apenas de uma aplicação
- Solução para problemas de cota de logs
**Padronização de Atributos**
Proposta de criar repositório de constantes e convenções semânticas para nomes de atributos canônicos (Person ID, Account ID, Product Types, Operation Types) para permitir troubleshooting cross-application. Também foi mencionado o OpenTelemetry Weaver para manter esquema de registro de atributos.
**Enforcement via Scorecard**
Sugestão de vincular score de observabilidade com autorização para deploy, impedindo deploys se a instrumentação não estiver adequada ou se o score cair mais que X%.
**IA para Instrumentação**
Discussão sobre usar IA agêntica para ajudar na instrumentação de aplicações usando OpenTelemetry, validando a saída durante o desenvolvimento. Importante que times ainda definam o que medir, IA apenas acelera implementação.
**Revisão de Pós-Mortems**
Proposta de mudanças no processo:
- Reclassificação da matriz de severidade alinhada ao Datadog
- Parar de exigir pós-mortem para todos os P2, focar em P2+ (moderado a crítico)
- Adicionar critério para aplicações com volume alto de incidentes recorrentes
- Considerar tier da aplicação na decisão de exigir pós-mortem

## Transcrição

Agora sim que tá zero bala lá no safe. Roda uma vez por dia, o FULL SYNC rola uma vez por dia, porra, como tem 3.000 Rappers dentro da org. Eu não tava te escutando, tava até agora. Beleza. Quase que eu derrubei o café inteiro aqui assim, pegando o fone.
o louco é porra eu tava falando que agora tá rolando lá o sim que do safe settings Ele roda uma vez por dia, um sync full, e ele roda um sync quando ele recebe eventos. E aí ele tá rodando uma vez por dia só, porque são três carrepos no total. E, porra, eu tava levando umas 2, 3 horas pra fazer o sync completo. Eu tô fazendo... eu fiz uma mudança no local, e aí abriu uma... a mesma melhoria no upstream.
que é pra ele esquecer repos que já estão arquivados É... Por isso que eu tava querendo... Enfim, com isso Com isso eu diminuo o tempo de Full Sync pra, sei lá, cada duas horas ou alguma coisa assim
Me dá um minutinho, peraí.
sem sinal boa agora melhorou um pouco desculpa
Estamos escutando, né? Estou te ouvindo. Eu peguei a liga onde você falou que estava filtrando pelos Rappers arquivados. É, por isso que eu estou querendo mover os Rappers arquivados... para uma outra org porque toda vez que eu tenho que fazer algum tipo de análise no GitHub eu sempre...
Está pesado, cada vez mais pesado.
Tá, mas o que eu ia perguntar, você testou se ele tá fazendo assim mesmo, ali assim, tal? Testei, eu fiz umas, dei umas mãozadinhas e... Desculpa aí, vai dar uma cabetilha dela na mão. Na mão, na mão eu entraspo, eu entrei lá no... O Claudinho, né? Eu entro lá no... Cara, eu vou fazer o seguinte, eu vou derrotar ela. Eu falei pra ele... Pra ele... Replicar as cooperações de homicídio, não.
Eu vou deletar a Rule 7 porque isso vai gerar um evento e aí o Full Sync deveria...
Não, se você pegar uma Holy Set nova deveria... deveria apagar né, também. Também, boa, boa, melhor. Certinho! Tá pronto do bagulho. Tá pronto do bagulho.
Bom, diz uma coisa, a gente consegue restringir, liberar acesso, alguma forma de liberar o ingress? é... interno... dentro do GTA V, ou eu tenho que expor no... no... no... no GTA game? Pô, isso é foda, né? É... cara, faz tempo que eu não olho pra esse assunto, não sei.
sei lá, da última vez que eu olhei, a resposta seria precisaria expor, agora não tenho certeza. Tá, não, se você não tem cabeça, promete. É que eu não queria expor o backstage, né? Assim, dá pra fazer uma gambiarra. E aí a gente coloca o CloudFlare-D dentro do cluster e a gente usou o CloudFlare-Tunnels no CI.
Mas o Ricebe, o Ricebe, bem distorcido. Ah não, mas eu acho que é... cara, eu acho que é muita coisa pra... É muita configuração pra pouca coisa, que seria só pra liberar o Backspace, sabe?
Eu precisava acessar o Backstage do GitHub Action, acessar a API para consultar o os dados do sem-grafo, covers e outras coisas também.
Tchau.
Espera ai, a gente ta fazendo upload, ta? Pois é, a gente faz upload, se não me engano, o... O S3 por um atalho de um ou dois treinos ou de uma companhia.
Ah, eu achei que a gente fazia o pulo direto para o backflip, mas a gente fez isso. Quase certeza. Tá, eu vou dar um double check nisso aí, para ver como é que a gente faz hoje.
Eu confirmo agora pra você.
Eu criei uns MCKs aqui, extras do Backstage, né? Roda local só, né? Porque pra acessar a pobre ele via as informações de segurança no port, né?
Aí eu consigo fazer análise de aplicações, fazendo perguntas para o porque também, tipo compra, análise de segurança e tudo mais.
Cara, isso seria bem foda se não né, quando a gente conseguir disponibilizar o MSP para mais pessoas, tem tudo de autenticação de device... que o MCP do Backstage eu suporto em formato alfa, porra, a gente tá fazendo atualização agora do Toolkit Front-End pra poder ativar ela. Ah, então, eu tava falando com...
Vinícius, eu acho, né? Acho que é isso, né? A gente tava falando com ele pra gente adicionar o backstage no MCP da Cloudflare, lá que tem o Redshift também. A ideia era colocar ali, só que o Cloudflare também não tem acesso ao Engrife direto, então eu tenho que colocar no Conque também.
O ponto ali é que o Backstage tem uma autenticação própria e se eu usar o plugin do JDAPT lá não passa. Eu vou ter que expor com o modelo de autenticação padrão do Backstage. Eu não sei o quanto riscado seria, mas... Eu acho que talvez o maior risco... Cara, não precisa. Não precisa. Esse é o ponto. Tem uma gambiarra que a gente quer fazer há muito tempo.
e a gente não faz por falta de use case. Esse é um excelente primeiro. Tem isso aqui ó, que seria reaproveitado no caso do GitHub, mas... Obrigado.
Deixa eu te mostrar uma imagem e ela essencialmente explica bem como o bagulho funciona.
tem um componente da Cloudflare, que é o Daniels Manager.
Essencialmente, a gente queria colocar uma instância do Tânion, do CloudFlareD, rodando dentro do núcleo, para que... a gente conseguisse acessar recursos que são privados através do CloudFlare Access ou de outros serviços da CloudFlare, como o MCP Gateway. Então, a gente consegue expor o backstage.
usando até o endereço... o endereço... o endereço dele é do Ingress e não o endereço... do Axis, e as requests chegam lá direto. O que isso faria de muito louco é que isso desbloqueia todo o use case que eventualmente seja acessível de forma privada. Daria para rotear isso pelo ARP, por exemplo, para que você não precise mais de VPN para poder acessar as paradas que estão no Ingress.
Eu acho que isso inclusive me parece que viabilizaria até a gente liberar mais MCPs no corpo de outros lugares. e aplicação de internet também, né? Pra você passar pelo ponto, né? Pra caralho! Pra caralho! É... É assim... Isso... tá... Sendo muito resto parado no Roadmap de Foundation e no Roadmap de InfoSec, até onde eu sei, por falta de use case. Cara, se isso é uma capacidade que a gente quer ter e que faz sentido para a plataforma como um todo, porra, era a desculpa que eu queria.
É, eu não tenho mais use case não, tá? Eu só tenho o use case do Backstage, que é um use case meu. E só a Aurélio usa, né? Não, não só a Aurélio que usa, mas eu queria liberar no MCP lá do... do Cloudflare, para que todos os devs pudessem utilizar também os MCPs do Backtail, para consumir informação de documentação, informação de aplicação.
e outras coisas também, para a gente conseguir instrumentar isso aí no próprio Harness também, para a informação.
Zanon, eu tava tentando conseguir uma desculpa com o Aurélio pra falar sobre isso aqui. Cara, isso é zero prioridade nos backlogs de Foundation InfoSec. Mas, enfim, dado a dificuldade, não é dificuldade, isso é até fácil, mas dado o risco de expor nossos MCPs para a internet sem o crédito da JWT,
Talvez seja acionável dentro desse contexto.
O que você disse? É... Mas pera, o contexto que o Aurélio tava comentando aqui é um use case de Dev Né? O que que você tava... Que tipo de use case você estava em mente? Eu não tinha use case, eu só tinha a solução. Não, aqui tem use case, mas é... É... Tipo, basicamente eu precisava... Eu não queria ter que expor o backstage no API no conjo.
A API dele, porque a gente está exposto lá, mas vir aquele 3.x, mas a gente teria que expor a API dele para consumir. os MCPs e liberar pra todo mundo, né? Só pra poder funcionar o MCP pras pessoas.
E hoje a Cloudflare não consegue acessar o Windows diretamente, vai precisar passar pelo Congress.
Mas pera, deixa eu só entender, o backstage que eu acesso é o front, só que esse front também precisa acessar a API. Certo. Então a API também está proxiada pela CodeFlare? Não, porque o front intermedia as chamadas para o back-end do Backstage. Ah, o front não é um SPA, né? Não.
Ah, tá, ok, ok. Então eu tenho um container no back-end que faz o Snarecon Proximate É, só que de qualquer forma eu tenho uma camada na frente ali de autenticação do Cloudflare, né? Então, tanto para o front quanto para o API, ele funciona para tudo, então mesmo só acesso ao API, por mais que eu tenha o front que está rendendo ali, aqui eu tenho acesso.
aquela porta, né, creditas.dev.ipi, ainda assim ela só está disponível via o cloudflare com logística acessória. Sim, o que eu estou querendo enxergar é porque a gente não consegue usar a mesma metodologia.
no caso da MCP, que talvez, no caso da MCP, a gente tenha que passar pelo de-gating, para poder ter um nível de autenticação via SSO, só que olhando para a MCP, que você está aqui com o fluxo do off lá. autorizaria o acesso e boa não sei se eu tô perdendo um pacote pode ser eu não conheço tanta dinâmica dentro do flash é isso a ideia seria usar o mesmo modelo do do redshift, sabe o acesso ali, né
Aparece lá MCP da Redshift e MCP do Backtape, ou seja, estaria liberado para todo mundo acessar no ponto. Beleza, foi dessa vez. Não, não tô dizendo que não, não se aplica, acho que é só... É... A minha internet tá bem ruim, acho que eu tô com um delay com vocês. Ah, a minha também.
Mas eu não é que eu acho que não se fica, Rafa, só acho que não é um requisito, mas a gente pode enfiar como desculpa também, não tem problema. Não, não vou fazer isso, cara. Ficou gravado. Tá tudo bem. Boa, boa. Não, beleza. Já que tá transcrivendo, então a gente jamais faria isso.
Então, é o time do Vini que tá olhando por TKT também, então deveria ser por ele lá. Talvez a gente precise expor sim o back-engine no Kong, né, nessa parte. Ou fazer proxy via front, não sei se faz sentido Mas é o mesmo host, tanto pra front quanto pra API
Mas, Ligo, talvez a gente tenha que ajustar a regra do Cong, eu não sei se é possível fazer o próximo, se faz sentido fazer o próximo MCP também via front como a gente faz para PI. Se for, beleza, não precisa mudar essencialmente nada no combo, se não for, aí talvez a gente tenha que colocar uma regrinha de pé, filar uma rota nova, barra MCP, que aí nós chamamos de barra MCP.
que esse... tomei uma agarreada aqui na gata que colocou no colo é... o barra do cp passa a fazer proxy direto pro back-end sabe, ao invés de passar pelo front, seria uma possibilidade. Ah tá. É que o Barre MCP que existe no Backstage, ele já é uma API comum, tá?
como se fosse só um pet, igual. Não tem muita diferença. Entendi. Ah, então, claro. Se eu liberar a API, eu libero o MCP também. Claro, eu podia ter que me revivir por pet, né? Eu vi aqui que está tudo liberado.
Está tudo liberado igual a, não vai precisar ajustar o combo. Ah, show. Então, mais fácil ainda. Então, acho que é mais questão de olhar do ponto de vista de autenticação da MCP. E aí, para esses tipos de skis, a gente delega pro MCPG.
O que é que a gente tava falando antes, Fábio? O que você tava falando? A gente tava falando do Safe Settings, do processo de sync. Eu criei um site aqui e estou esperando ele apagar.
Muito obrigado.
Não, é na ordem, né? Deveria... Não deveria ter que passar na... Ressincronizar todos os repositórios porque eu mudei meu computador por ordem.
Fácil de sincronizar tudo.
Aí é melhor ter um workflow do Niki de Rebeca lá, que é a hora que eu altero e eu use.
Se não tiver outro tópico, eu queria compartilhar uma ideia com vocês, algo que tem a ver com observabilidade. refletindo, em parte por conta do trabalho que eu estava fazendo no plugin desde semana passada mas também um pouco motivado sobre alguns comentários recentes que eu vi sobre retenção de logs de novo
E aí eu tava pensando... Primeiro deixa eu mostrar que já tá implementado, que eu já mostrei um pouco o bafo Uma história que a gente ainda não viu.
Agora a gente tem instrumentação mais detalhada lá do plugin, né, do que a gente tá achando que tá no T, que traz um monte de visão de... não vou chamar de visão de negócio, mas uma visão mais detalhada do ponto de vista do... de semântica do que o plugin está executando, não só de performance, etc. Então, nada disso aqui é baseado com log, é tudo trace.
Mas eu consigo ter uma visão melhor de tudo que o plugin executa, motivos de rejeição e um monte de metadados da requisição Vou pegar um exemplo aleatório aqui.
Beleza!
Aqui a execução do plugin aparece no Trace.
a gente tem uma visão.
da regra que deu match no ventre.
do IP de origem, detalhes tipo agida request, etc, current principal, initial principal, serviço do Cong, etc. se a request foi permitida ou não, detalhes do SQLiteContext, uma parte de informação, detalhes do token que enviou, e a gente consegue montar esses dashboards graças a isso.
Mas a parte mais interessante disso daqui não foi o que eu consegui colocar no dashboard, por mais que eu tenha tentado Que é você... conseguir fazer mix e match dessas atividades com uma forma de explorar o tráfego. Então eu vou mostrar um exemplo aqui.
Vou pegar o tráfego live.
Aí, por exemplo.
Eu vou pegar essa e pausar aqui, senão meu browser vai ficar travando.
Tchau, tchau.
Beleza. Então, por exemplo, digamos que eu quero ver... Ocorre. Obrigado. Ótimo exemplo.
Eu quero saber tudo o que o Kors chama.
o que que eu consigo fazer? que eu consigo pegar esse aliás, fica até mais fácil pelos esquemas que eu coloquei pinado aqui
Eu consigo vir aqui e colocar o UserType, que é Client.
Eu consigo...
Aí eu consigo, sei lá, ver se eu corto ou estou sendo bloqueado em algo, nos últimos 15 minutos, não. Eu consigo ver. os serviços que ele acessou, eu consigo agrupar por test-duplo aqui, consigo... Então, todos os requests se requerem feitos pelas pessoas.
E consigo, sei lá, consigo plotar o tempo que esses spans levam na mente. Sei lá, qualquer coisa assim.
Vê se as requests que o Core faz para a person, quanto tempo ela leva, se ela versos...
Se a gente tem isso aqui instrumentado... a gente tem uma possibilidade muito maior de ter visibilidade do tráfego de um jeito que Logis não dá em parte porque isso aqui... Cara, isso aqui a gente não gastou nada adicional, tá? Porque isso aqui tá 100% na nossa cota de APM Expanse. Isso que eu tô falando do serviço, literalmente o serviço com mais volume do Acreditas, que o Acreditas é para o WP.
Eu consigo gerar métricas com base nisso daqui, se eu fizer o Spanful Metrics. Eu tenho retenção total nos últimos minutos. O Datadog automaticamente salva... todos os casos retém por 15 dias, todos os casos na média, ou que tem erro no PACE e eu tenho a visibilidade muito mais legal disso aqui.
só que o valor disso daqui ele é exponenciado se eu tenho mais serviços usando os mesmos atributos e instrumentado de um jeito e é isso aí Eu tenho um caso de alta visibilidade, mas não é um caso só. O que eu tô bem pensado é como que a gente consegue incentivar a galera...
Para esse tipo de instrumentação, particularmente, eu tenho pensado em um repositório em que a gente faz convenções semânticas de nomes de atributos. contributa, etc. Como que a gente consegue ativar a galera a procurar mais isso? Ficar fazendo serviço, logar 10 linhas por requisição? Ficar batendo em cota?
e ficar gerando o dashboard com coisas que não são de fato informação estruturada como que a gente faz para a galera entender que informação estruturada é a forma certa de a gente... conseguir ter observabilidade.
Eu acho que parte disso aí, cara, isso resolve uma parte do problema que a gente endereçou na época que a gente fez o back-office, né? que é conseguir rastrear de forma fácil tudo o que o usuário, o consultor fez dentro daquele livro. Claro, nem todos os serviços que vão propagar corretamente o usuário.
Mas, isso que eu resolveria é uma boa parte que acho que é obrigado pra auditoria, né? Tipo, ao invés de ter que consultar todo o log, né? o tempo inteiro ali também.
É, eu acho que uma coisa que é importante é que isso passa por sempre, então ele não vai ter 100% do tráfego aqui, então falando especificamente de turismo... É, falando especificamente de auditoria e segurança, acho que não é a melhor solução. Por mais que eu estou com uma ideia aqui no fundo da cabeça, que é talvez a gente pegar isso aqui e fazer um arquivamento, em alguns casos que faça sentido também, mas aí depende de mudanças de infraestrutura, não é tão trivial, e o Datadog não daria pra gente, a gente teria que construir usando OpenTelemetry Collector.
Mas acho que log é a exceção, mas cara, observabilidade do que está acontecendo, se algo mudou, se isso vai release e tá tudo certo Cara, a gente não deveria depender de log para isso, sabe?
E eu tenho, ligando naquele ponto lá que a Nalu comentou e tal, num papo que a gente tava ontem, Rafa, que você anotava, que os times têm tido dificuldade e tal, que a aceleração do tempo de desenvolvimento com base em A, talvez os times não tenham acompanhado 100% a solução na cabeça, às vezes tem dificuldade.
O time já não tinha a disciplina de ficar acompanhando no deitador quando algo muda e agora menos ainda. Cara, eu acho que a gente tinha que pensar em... Talvez em força antes de...
o quão observável tá essa release que você tá levando pra frente, sabe? Como que eu descubro que isso aqui tá funcionando de fato. E isso aqui que eu mostrei foi 100% real. tá implementado. Lógico, muito guidance, estudo pensando nos atributos, o que faz sentido, o que não faz, mas a implementação em si foi trivial, eu não escrevi uma linha de código.
tipo de coisa formulinha, que antes era super caro de fazer, um monte de boilerplate, mas agora é simples Então, cara, eu acho que tem um... Isso porque o plugin ainda é todo esquisito, né? É muito mais complicado que uma aplicação. Então eu acho que é o tipo de coisa que o custo é muito baixo de fazer, o resultado é bom, só que a gente talvez não está conseguindo fazer esse link com as pessoas, acho que a vida de observabilidade é uma das respostas.
mas eu tô pensando se a gente deveria ir para a linha de requisito mesmo, ou sei lá, exemplos que seja, para a galera conseguir enxergar esse caminho alternativo, porque essa coisa de ficar lutando com cota de log tá dando no saco já.
é, eu não sei, talvez ele... você tá me escutando? sim ah tá, caramba, a gente tá uma bosta aqui, a Sofia mexeu no roteator E eu estou só com a rede Wi-Fi 5G, quando na verdade eu deveria estar com a 2.4, que é... infinitamente mais que superior.
Não sei porquê. Você não tá perto do roteador, é a sua única justificativa pra 2.4 ser melhor do que a 5. Cara, não sei porquê, tá? Deveria ser melhor, mas... Eu tô a menos de 10 metros da do roteador, e tá uma bosta. E a outra... Tem parede? Tem. É, então é isso. Pode ser.
Tem parede e tem umidade. Bastante. O que eu ia comentar é que... Ok, acho que a gente tem que criar mais ferramentas de experimentação, talvez com exemplos e tudo mais. Mas eu acho que... Criar um mecanismo que a gente consiga, de certa forma, instrumentar e avise o débil, avise que tem anomalias, sabe? Eu acho que cada vez mesmo a gente vai olhar...
Cada vez menos a gente vai olhar pro Datadog, pra qualquer coisa, pra qualquer depoimento. A gente só vai olhar pro Datadog quando realmente alguma coisa precisar de investigação. Eu acho que a gente tem que olhar menos os acompanhamentos de deploy. Claro, tiramos o deploy um pouco mais físico, mas cada vez menos.
Então, é isso que eu tô com dificuldade de como é que a gente consegue resolver basicamente, porque com a AI a gente só vai acelerar isso.
É, o ponto, só, só, acho que ele reagindo bem rápido, antes do passo a passo, é que o deu problema, às vezes, não é estar dando o erro 500. Porque estar dando mesmo 500 é algo que tem as dores de cabeça de praticamento de alerta, enfim, tem toda uma questão aí que a gente tem que resolver, mas assim...
Eu não acho que os times hoje acham que tá dando zero erro e aí falta só a Foundation avisar se tá dando erro. Eu acho que tem uma questão de cultura de não ter a ownership do projeto como a introdução, primeiro. E tem também a definição do que é dar erro, sabe? A maior parte dos casos de BOP que a gente vê não é porque está estourando o erro 500 É porque tem algo a nível de negócio que não está fazendo sentido
e aí a gente tem que ter uma instrumentação na aplicação explicando isso criando uma instrumentação lá para que a gente possa criar uma métrica e criar um alerta de cima. e acompanhar isso, só que isso tem que ser criado antes do programa dar, né? É tal, eu acho que é nesse ponto que a gente deveria estar focando mais, né? Essas experimentações aí de negócio.
erro é o alerta que consegue pegar, mas erro de negócio, por exemplo, tem coisa que não vai pegar, por exemplo, a situação do contrato ali, do contrato com cláusula errada não ia pegar, mas... Eu deveria saber se eu estou convertendo o lead na esteira ou não, né? Sim. Simplesmente a aplicação foi desligada. Só que quem coleta a médica aqui foi...
que foi convertido para uma aplicação que está de pé mais vezes, se está funcionando bem, só que uma aplicação que quebrou eu vou pegar um exemplo que parece que tem pelo menos uma vez por semana que é política tal está rejeitando mais do que deveria que surge como Bob. Esse é o tipo de coisa. O que poderia estar instrumentando no DataDog e ter uma visibilidade lá, por exemplo?
Essa questão de conversão, a gente tem que investir mais na instrumentação, mas também é possível a gente ter uma visão ponta a ponta de conversão. é como é criar um trechouro específico que você vai falar de madrugada mas cara tem tem alternativas aqui eu acho que a gente discute pouco esse nível de métrica de saúde é
nas aplicações, sabe? Quando a gente fala de instrumentação, a galera vai muito para a questão de taxa de erro. Rapidinho, já passo, já. Eu sei que esse ponto ali de conversão baixa das políticas, né, a gente tá conversando. Cara, isso aí tem médica no datadog de tudo, só que o time de Decision, que a gente possui por isso, eles tem essa médica, mas eles não acompanham.
Quem deveria estar acompanhando aquela política deveria ser o time. Só que também não existe um hangover do tipo criamos a política, agora o time X é responsável por acompanhar as medidas. Teoricamente tem, mas ninguém olha pra isso a não ser que dá problema.
Eu ia falar sobre uma outra parte do problema, se é sobre como é que a gente... que uma vez tendo definições e guidances de que tipo de recurso eu uso para quê, e referências positivas que, enfim... Um dos pontos que o Zanon trouxe foi um repositório de referência ou de padrões especificamente que serviram perfeitamente.
mas uma vez tendo isso, a primeira coisa que eu lembrei foi da conversa que a gente teve sobre scorecardging. E aí, eventualmente, de forma arbitrária, defini parâmetros para que eu te dê uma nota em relação à observabilidade. e vincular o atingimento de um score específico com autorização para subir uma nova aplicação dentro do PRM.
e com e com e com liberação de depoimento se aí tipo você tá eventualmente Seu trecho do scorecard de observabilidade tá caindo mais do que x% nessa pega aqui. Não vai entrar. Enfim, corrige. Você está adicionando um instrumento novo, cara, não está instrumentando com o Span e muito menos com os atributos que eu deveria estar instrumentando, então...
não vai entrar acho que sobre a sua pergunta do beleza no dia 2 depois que esses padrões nascerem como é que eventualmente A gente dá visibilidade, e essa não parece uma alternativa interessante, porque isso também serve de insumo para o Harness CMD, eu acho que isso altera a pipeline de desenvolvimento agêntica.
para que um agente especialista em observabilidade, usando esse dia como insumo, ajude na instrumentação, acho que... Enfim, responde exatamente o ponto, não responde o ponto, né, mas... Certinho, mano! Tá pronto o escolha. Automatiza o esforço que você teve de implementação, que foi baixo.
Vou comentar sobre a conta do instrumentação. Cara, tem uma tarefa que está no meu backlog para fazer uma espécie de análise. usando o OpenTelemetry, eu consigo jogar a saída do OpenTelemetry para o arquivo texto que é um formato fácil que tecnicamente eu conseguiria instrumentar, fazer com TIA
com algumas orientações, consiga instrumentar a aplicação e ver a saída do OpenTelemetry para garantir que todas as regras de negócio estão, de certa forma, em time verde. Claro, não vai garantir que os alertas, os dashboards estejam criados, mas eu consigo fazer com que a IA crie as instrumentações de negócio necessárias na aplicação e consiga validar a saída disso aí.
durante o desenvolvimento ainda, dá pra fazer isso aí, eu fiz uns testes muito mal por cima, né, mas tá aqui pra dar uma explorada ainda de como é que eu... a gente consegue validar a qualidade das comunicações antes de chegar à introdução.
Ah, eu fiz algo parecido local quando eu tava fazendo essa parada do Twimmy, que foi eu subir um nigger via nota, e ele aponta... O próprio agente aponta o OpenTelemetry com o IRIG local e os questions do IRIG. Já fiz os compromissos também e funciona bem. Então, acho que o bom do OpenTelemetry é isso. A gente não depende de todo o Itadori.
Então, acho que o caso do arquivo também tem que ter a dúvida com relações de análise com o texto, só se não poluiria do agente, mas acho que é questão de testar. Tem várias formas de fazer isso e minha experiência com agentes foi boa até agora. na sua orientação, só que o ponto é, não te previne de pensar nas coisas que te fazem sentido. Porque assim, você fala, olha, pensa nos atributos daí, ele...
ele coloca um monte de coisa nada a ver, porque ele está tentando derivar a regra de Nemesis com base no código ele vai olhar pelas coisas que são mais facilmente instrumentáveis, não necessariamente... o que faz sentido para o objetivo daquela aplicação, então eu acho que acelerar a implementação sim, mas fazer com que seja algo que o time não precise pensar, eu acho que não.
Eu acho que o time ainda tem que dar o input do que a gente quer medir, o que é importante para aquela aplicação.
É então, mas eu não digo nem só de 3, eu digo de enviar médica customizada em algum cenário também, tá? que isso esteja mapeado, por exemplo, no refinamento. Então, na etapa anterior, antes de me mandar para a IA, eu tenho requisitos, eu tenho checklists, eu tenho carteira PA-6, e eu tenho também uma, eu posso ter uma sessão ali que é...
que métricas de negócio eu quero acompanhar, eu quero saber se todo mundo converteu nessa pedido, por exemplo, e aí sim, aí eu passo a instrumentação para o agente executar que eu quero aquele tipo de acompanhamento Não que ele vá por si só, né? Ele vai criar a América e adivinhar o que seria melhor pra você, né? Mas eu acho que é realmente que tá na etapa anterior, né? Mas se eu consigo...
Criar essas instrumentações, essa orientação e dar opção para o Agin conseguir inclusive validar a saída, isso já garante que os pernos saiam corretamente.
Bom, eu acho que esse pode ser o caminho sim, a gente só tem que fazer algum jeito disso entrar com uma discussão do time. E outra coisa, pós-incidente, a gente tem que saber como que a gente conseguiria ter medido o acontecimento daquele incidente antes dele acontecer.
Então, poderia ser um item de post-mortem também, porque é no momento que o problema acontece que você percebe algo que você deveria ter medido e você não estava. Sim. Obrigado.
Curioso você ter falado em pós-morte, tem dois links para ver com vocês. A gente tem uma SINC que está rolando entre os times de observabilidade. e o time de operações com a galera que é responsável por gestão de incidentes e daí, putz, a primeira coisa que...
que a galera chegou à conclusão de que a gente tem disparidade, enfim, a gente vai precisar revisitar e tal, é a matriz de severidade de incidentes. Porque hoje, porra, tudo é P2, essencialmente, algumas coisas acabam transbordando para P1, mas é meio pelo feeling do analista que tá...
que tá tratando, priorizando o rolê. São incidentes P2 ou maior que a gente pede... A gente não faz isso, a gente importa em Pós-Mortem pra tudo. O grande ponto é, porra, a gente tem quase tudo que é aberto. Essencialmente eles estão revendo a classificação para que ela fique alinhada ao que está no Datadog
que pra gente é familiar, e putz, o P3 que vai ser o novo P3 e P4 que são por definição os dois baldes padrões. são moderados, eventualmente quem tá vendo o rolê não vai falar não, pera, isso daí é muito crítico, aumenta aí porque, enfim. E, putz, tem uma categoria a mais aqui que, porra, a galera bateu o pé pra colocar, e tudo bem, que é um incidente catastrófico, desculpa.
Todos os datacenters da AWS estão fora do ar ao mesmo tempo, como que eu classifico isso? Tá bom, a gente espera que você nunca classifique, mas beleza. Tem alguns pontos aqui, eles só vão continuar pedindo incidente porque é P2 ou mais, moderado a gente parar de pedir pós-morte porque é P2 ou mais.
é e bom isso é uma proposta né a gente ainda vai levar para faz para vocês e tal mas então são spoiler se fingem surpresa Mas o que eu queria mostrar, na verdade, que é a origem disso tudo foi o seguinte racional. Tipo, a gente teve 162 incidentes resolvidos nos últimos 90 dias.
Desse R\$192,00, a gente viu o lance da distribuição, pouca coisa entrando como P3, a grande maioria como R\$1,00. moderado ou maior, 124, ou seja, eu espero 124 pós-mortens, certo? Boa!
dos 124, a gente teve 82 pós-mortens publicados, dos 124 que eram elegíveis. Então tem um drop considerável. Dos 82 que foram publicados, todos deveriam ter um item de ação como uma simples instrumentação para que a gente detectasse o incidente mais cedo, certo?
a gente teve 14 itens de ação no total. Tem alguns pós-mortens que tem mais de um, e dos 14, dos 126 incidentes no total, a gente teve seis concluídos dentro do período. Cara, isso tá completamente desescolado da realidade de observabilidade, a gente tá tentando juntar as duas coisas aqui com um monte de superbom de durex.
é importante porque a gente tem uma foto bem precisa do que está acontecendo agora e a hipótese é que a hipótese inicial é que estava descolado e que aproximar os times de observabilidade que está mais próximo da engenharia, do time de operações, que é quem controla isso e ajuda a gente a mover o ponteiro. A gente conseguiu ver o ponteiro embaixo, agora é ver ele movendo, e acho que o primeiro passo para isso, que era...
é o lance de rever e refletir sobre o processo atual ele tá quase terminando então é por ter algumas mudanças interessantes para surpreender para nascerem daqui. A primeira delas é não faz sentido a gente pedir pós-mortem para tudo e tem de ação para tudo como a gente está pedindo. No máximo para...
Aplicações que tenham um incidente, um volume alto de incidentes que não demandam a criação de um pós-mortem Esse era um dos critérios, porque, porra, você sempre tem incidente P3, mas você tem um incidente por semana Um incidente... N incidentes por semana, tem alguma coisa que você tem que ver aí, você tem que criar um item de ação. Boa! Mais um abraço!
Mas aí é uma dúvida, a gente tem alguma forma de classificar os pós-mortes, as aplicações que foram envolvidas? pra gente determinar qual que é o tier dela? não tinha tá, não tinha né, mas agora a gente de certa forma a gente consegue no ajuste que os meninos tão segurando no formulário a gente vai colocar
Porque ali uma coisa que dava para fazer é, cara, talvez a aplicação tivesse qualquer postmortem. Qualquer incidente deveria talvez ter um postmortem. São aplicações mais rígidas, né? 2 e 3, talvez a gente flexibilize um pouco mais.
Acho que ponto, eu não tinha correlacionado esses dois pontos, na próxima sim que a gente retoma esse ponto e tal, mas acho que antes de... de seguir com o ajuste no fluxo geral para você e para vocês dois e para o restante do time de liderança senior, vale a pena.
Valencia Double Check, mas anotado, então o spoiler foi bom, e aí, putz, cara, já adiantando algo que talvez seja o ponto mais polêmico do... do reajuste, não é polêmico, a gente essencialmente só está trazendo visibilidade para algo que todo mundo sabe que acontece, mas tem os SLAs definidos, tempo de engajamento inicial e tempo de resolução por tiers diferentes.
Cara, grande observação, o SLA só é apontado dentro do horário comercial desde a semana. E é isso, se a gente tem alguma expectativa diferente disso... Enfim, no máximo, o best effort de lideranças técnicas mais sêniores e tal, porque os times não fazem plantão. Daí o grande problema é só como é que eu roteio a descoberta disso, porque...
Quem controla o borjo de operações hoje é o borjo do WAPT, o time de operações, que não tem nenhuma dinâmica diferente disso. Tá rolando uma track paralela pra voltar com sobrevista. Tá, mas aí vai tempo, então acho que... Não, Fér, acho que assim, o grande ponto, eu não sabia que isso estava acontecendo, mas acho que o grande ponto era dar visibilidade para essa problemática.
e pelo menos deixar a gente comprado com a ideia de que tá tudo bem assim, a gente compra o risco formalmente se tá registrado em algum lugar e tal Enfim, esse material todo que a gente está acompanhando na SINC pode acabar virando material em sumo, na verdade.
para essa discussão, na próxima, na próxima não, já vou, minha gente tá acordando aqui, com o Andy, como, como é que tá a distribuição desses caras em relação ao horário de início, quando estão começando, é... Obrando pra lembrar o comercial. Qual a curiosidade, ô? Colônia de incidentes. Não, perdão. Não, pode falar aí.
Não, eu ia fazer uma pergunta, na verdade, eu vi muito por alto que você compartilhou ali, Rafa, é a questão da classificação, da criticidade, que eu acho que é importante. Mas acho que a gente tem que ter um critério talvez mais claro sobre o que é um cliente. Pra não ser aquela coisa do... Esse é o jeito de conseguir a atenção do time de tecnologia pra um bug que eu gostaria que fosse resolvido.
Porque eu suspeito, sem base nenhuma, só por um chute, de que esses 120 vals aí, eles devem ter algum percentual disso também. Aí talvez a gente tenha que ter uma definição mais linhanareia, do tipo, isso é um incidente de baixa criticidade versus um bug.
Como que a gente separa essas coisas também para não poluir muito essa nossa visão? Existe uma orientação de qualquer problema, por exemplo, quebrou o contrato de dados. vira um bop também e aí entra nessa questão dois times dois times utilizando lá aí virou um bop por causa que quebrou uma tabela de sincronização do...
do Headshake, sabe? Porque o time foi lá, renomeou uma coluna e se quebrou, sabe? Isso, a orientação é, qualquer coisa abre um pop... Então, com certeza deve ter essa situação aí que nem tudo devia ser um pop, né? Assim, tem, tá? Eu lembro de ter visto alguns casos na listagem que eu ia fazer...
Enfim, isso é bug, bug. Acho que o grande problema é o volume. Tipo, me surpreenderia se esses casos representassem mais de 50%. Pô, ainda é um número alto, mas, enfim, ainda assim, 50, 60 incidentes por mês em 90 dias é bastante coisa. Sim, concordo.
Porra, só uma outra curiosidade. A gente, naquela geração do bop, o tipo de segurança, o tipo de segurança que a gente utilizou, a gente não entra na classificação de bop, né? não não e tem um tem classificação tem tem o bop de é que é um outro borde é outro contexto e tal por conta de criptogênio
Sim, sigilo e evitar pânico, que você pode colocar dentro de sigilo também. material arquivado por 100 anos, né, por segredos de estado. Isso, isso, isso. Isso aqui é uma carteira de vacinação, sou extremamente crítico. É... Cara, ele tá com a... Na ponta da língua. Esquece. Fui jogar o que eu ia falar.
Não, de boa, de boa.
Bom, então, System Spoiler, a gente tava falando sobre observabilidade, descambou para incidente, já anotei umas paradinhas aqui para... ajustar antes da versão final 2, fim, esse é o último ponto PPT e aí a gente só não estressou, talvez... Só não teve um fechamento para o...
para a questão de guidance em relação aos times sobre que tipo de sinal eu deveria estar escolhendo e o quão opinionated a gente... Então, de certa forma, o Opinionated a gente vai ser em relação a sinais mandatórios que deveriam estar acontecendo e tal.
Como o próximo papo é daqui a 15 dias, talvez valha um follow-up dedicado para isso, inclusive com o time de observabilidade participando. Eu, eu, eu gosto, cara, é, eu, por um lado, acho que a gente precisa de um guidance, talvez enforcement, para o outro, sei que sempre foi urgente.
mas ainda fácil de você engambelar qualquer coisa só porque estão te exigindo. Então, eu não sei se é melhor não ter... uma métrica ou ter uma métrica que não faz sentido, por exemplo, que seja 100% alucinada. tem que colocar um requivículo lá de, de, é, cê tem que provar que cê pensou, nisso.
Anexa aqui a descrição da reunião em que vocês discutiram essa média, que a gente vai avaliar. Total.
Mas falando de opinião, mais do que um Guidance já fechado, principalmente tendo em vista que no Datadog você consegue gerar métrica com base no Spam, Eu iria para spam muito mais fortemente, porque você consegue dar visibilidade dentro do trace das informações e fazer buscas de traces com base nos attributes.
Isso aí faz uma diferença do caramba. Hoje de autodidicação a gente já colocou no plugin do alto lá, né? Aí meu truta, tá feito. Bom, inclusive eu usei os meus nomes de atributo, então se você procura só pelo atributo, você acha tanto o spam do CreditaJWT quanto da Lib de Autenticação.
Eu vou ver se dá pra criar alguma coisa pra Node também e tentar parametizar isso também pra injetar automaticamente.
Dito do jeito, mesmo as aplicações Node hoje já estão aparecendo ali por conta do plugin, se a aplicação faz o plugin ela já está com 3 anotados por causa disso.
mas ai, mas todos os tracers e todos os spams abaixo dela, como é? se eu acessar direto a aplicação ou não? é não, aparece num spam do plugin ai, se... É, você consegue procurar pelo plugin, só que aí se você abrir esse plugin, você vai procurar o trace inteiro Ah, beleza Dá até meio que diminuir a necessidade
Diminuir um pouco a necessidade disso, mas eu vou dar um exemplo, tá? Quando eu comentei de ter padrões, o que eu tava em mente? Cara, você pode ter um repositório... Pode ter um repositório de constantes, sabe? Ou arquivos JSON. seja, com os nomes de atributos canônicos da Creditas.
Person ID. Sempre que você tiver uma operação de negócio que envolve uma person, você tem que adotar com esse atributo com a ID da person. E aí quero fazer um troubleshooting, o Aurélio tá falando que não com o que, sei lá, deu bug na interface Cara, eu consigo procurar pelo account ID do Aurélio, ver todas as aquisições que surgiram dele E também ver tudo o que aconteceu no background sobre o Aurélio
se eu procurar pelo Personal EG, independente da aplicação que está desenvolvida. Eu acho que isso toca muito no que a galera quer com logs, só que de um jeito de informação estruturada. E aí o legal do spam é que você... Beleza, tem a questão da retenção e tal, né, que por default é...
a gente pega só 1% dos spans são rentíveis por mais de... por até 14 dias só que o Datadog automaticamente retém qualquer span que tenha erro ou qualquer span que o tempo de execução saiu da média e a gente consegue colocar nossos próprios critérios de retenção lá também. Por exemplo, no caso do plugin, eu coloquei um critério de retenção que qualquer request que seja respondida com 401, 403, a gente mantém a retenção também.
Então a gente consegue, sei lá, colocar por exemplo qualquer caso que tenha sido empréstimo aprovado com valor maior que tal, a gente vai manter esse tríceps. dá para fazer isso e aí você não tem visibilidade de uma aplicação só, você tem do Trace inteiro A gente vai fazer logo um parcerio com isso aí para a Constante Canônicas
de negócio no Toolkit, por exemplo, nomenclatura de Product Types, Operation Types e várias outras propriedades a gente está colocando, por exemplo, no Toolkit. para que todas as aplicações usem a mesma nomenclatura, porque a gente acaba tendo a mesma situação, sabe? Um produto chama de... uma nomenclatura, outro chama de ordem...
E quando eu quero cruzar todas as informações em vários serviços, cada um tem um padrão diferente, né? A gente estava numa pegada parecida com isso aí, né? Então não é muito diferente do que... já vem sendo discutido ali, né? É, só não falha dentro do Toolkit porque a ideia é ser multilinguístico, né?
Mas eu tô até pra explorar esse cara aqui, que é uma tool do próprio OpenTelemetry pra manter esse tipo de coisa E aí você consegue ir a nível de... Nível de compatibilidade, do tipo, putz, esse atributo aqui, ele tem status development, ou está status stable, e aí você consegue gerar código, com base nas definições semânticas.
Cara, isso daqui é um esquema registro de atributos de Span. Exatamente isso. Que foda, né? E aí, sendo OpenTelemetry, dá pra usar o mesmo padrão pra log também, né? Pra log, métrica, enfim... Tendo aquele cuidadinho com a cardinalidade sempre.
Mas eu tô pra explorar, eu só vi sobre isso, inclusive li no livro, Rafa, sobre isso Mas eu tô pra explorar isso ainda Cara, eu tô... porra, merda, eu tô com três livros ao mesmo tempo, cara Caiu um pouco o throughput, mas tudo bem. O throughput se mantém, é que é week alto e é complicado. É isso, é isso, é isso.
Boa, eu vou precisar sair, mas a gente tem um follow-up na segunda à noite, à noite não, à tarde, à noite não, pelo amor de Deus gente, aí é foda, final do dia eu vi que vocês podiam resistência da galera também, então já coloquei geral. Se quiserem adicionar mais gente, é isso. Show. Vou tentar me ensinar melhor sobre essa estratégia aqui e ver se eu faço uma pokezinha até lá.
Boa. Cara, aproveita seus Tolkien do final de semana e deixa o Feywold trampando. É isso. Sai sexta e deixa o PC ligado.
Valeu, valeu.

---
title: "1:1 Aurelio / Felipe"
date: 2026-07-23
datetime_madrid: "2026-07-23 12:59"
datetime_brt: "2026-07-23 07:59"
source: notion-meeting-notes
notion_page_id: 3a6ed3be185b81e9b799fba688eda9d7
notion_url: "https://app.notion.com/p/3a6ed3be185b81e9b799fba688eda9d7"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 7389
raw: _raw/reunioes/2026-07-23_1-1-aurelio-felipe/notion-88eda9d7.md
raw_id: reu-2026-07-23-1-1-aurelio-felipe
---

# 1:1 Aurelio / Felipe

## Resumo

### Tarefas
- [ ] Revisar e finalizar a ADR sobre padronização de agentes
- [ ] Coordenar com Valar e Mauval (Factory) sobre atualizações nos repositórios
- [ ] Definir estratégia de retreino automatizado de modelos usando MLflow
- [ ] Explorar solução de isolamento de modelos que permita atualizar bibliotecas sem afetar modelos
- [ ] Finalizar documentação de competências e evidências para discussão com People
### Progresso
**Infraestrutura e Estabilidade**
- Ajustado PR para agente skills para dar vazão nas skills
- Resolvidos problemas críticos de disponibilidade: instância micro do Redis em produção, LangFuse sem probes configurados, queries analíticas desabilitadas no Line Shield
- Analisados todos os repositórios de componentes de IA, identificando que o problema se replica devido a templates não revisados
- Colocadas recomendações para rollout mais ostensivo visando evitar cenários de disponibilidade
**Padronização e Arquitetura**
- Recomendação de usar LangGraph para componentes críticos (migração baseada em tier do projeto/agente)
- LangFlow permanece como opção para prototipação e times com menos conhecimento técnico
- Danilo criou skill para migração de LangFlow para LangGraph
- Discussão sobre definição de personas técnicas vs não-técnicas para direcionar escolha de ferramentas
**Governança e Escalabilidade**
- LangFlow Lab disponível na engenharia para facilitar uso
- Preocupações sobre limites de recursos (120 pods, CPU) e gestão de múltiplos times em um projeto
- Proposta de segregação por contexto (agentes internos vs conversacional para cliente final)
**Carreira e Desenvolvimento**
- Documentação de competências em progresso usando Claude para análise de evidências (GitHub, Slack, Gmail)
- Discussão sobre expectativas de papel: feedback do Zanon indicando que contribuições de código devem continuar (60% codando)
- Há 5 anos no mesmo nível (Greenscroll/Principal), apesar de atuação ampla fora do contexto de dados
**Modelos de ML e Dependências**
- Time de Data Science recebeu bem estratégias de monorepo
- Discussão sobre desafio de atualizar bibliotecas (FastAPI, NumPy, Pandas) sem afetar pipeline de modelos devido a DataDrift
- Fluxo de retreino automatizado existe mas não é utilizado pelos times
### Bloqueios
**Classificação de Criticidade**
- Dificuldade em definir o que é aplicação crítica para escolher entre LangFlow e LangGraph
- Agentes individuais raramente entrariam em T1, questionando quando usar cada abordagem
- LangFuse e LiteLLM são críticos (todo mundo plugado), mas agentes específicos não derrubam a empresa inteira
**Capacidade Técnica dos Times**
- Time de engenharia reportou não ter capacidade técnica para implementar recomendações, querendo direcionar para Factory
- Mesmo com LangFlow, times reclamam da complexidade (atualizar imagem, configurar memória)
- Composição dos times mudou ao longo do tempo: antes mais background em software, hoje perfil mais estatístico
**Isolamento de Modelos**
- Problema crítico: não é possível atualizar bibliotecas das aplicações sem potencialmente quebrar modelos de ML
- Ambiente sempre atrelado ao modelo devido a dependências específicas da curva de treinamento
- Necessidade de repensar arquitetura do zero para resolver (não adaptar o que existe)
**Mudança Cultural e Priorização**
- Muitas questões são relacionadas à mudança cultural, não apenas ferramentas
- Dificuldade em priorizar problemas estratégicos (exemplo: LangFuse Enterprise levou 1 ano para ser considerado, Snowflake e Redis também não priorizados)
- Para fazer as coisas acontecerem, necessário pegar e resolver diretamente ao invés de esperar priorização
- Modernização levou 1 ano e meio estruturando narrativa em vários fóruns para conseguir aprovação
**Definição de Papéis e Expectativas**
- Falta de job design definido em People
- Sobreposição de papéis causa "vagância social" onde ninguém é cobrado
- Expectativas contraditórias: People espera desenvolvimento de time com liberdade, mas times não sabem usar essa liberdade
- Processo de calibração não considera contexto individual (neurodiversidade, TDAH, TEA)
**Retenção e Competitividade**
- Propostas externas muito superiores financeiramente (Uber pagando mais que Principal para Sênior)
- Defasagem salarial dificulta retenção
- Falta de integração formal com academia (oportunidade perdida de colaboração USP/França não assinada pela empresa)
- Comparação com Itaú: ICTI com top de patentes, centro C2D com USP/Poli, pesquisa em computação quântica
**Estilo de Liderança e Decisão**
- Times querem liberdade criativa mas não sabem o que fazer quando recebem
- Discussões recorrentes sobre padrões já definidos (gRPC vs REST, API em português) consomem tempo
- Abordagem de decisão rápida em incidentes nem sempre bem recebida (metáfora do bombeiro)
- Necessidade de tomar decisões e comunicar ao invés de envolver todos democraticamente

## Transcrição

Não, ele tava falando que hoje não dá pra ser café não, porque tá muito quente. É, não é café não.
Agora não vale a pena não Não, não vale Tá louco, tá muito ruim Cara, tem algumas contas, eu não sei se você tem Eu tô abrindo ali o PR pra ajustar o agente skills, pra conseguir dar vazão nas skills comparadas ali. E eu acho que depois a única coisa que precisaríamos de ajuda é da ADR e eu sei que falar mais da motivação. A motivação está documentada lá.
Mas é porque, mano, a galera tá assumindo a gente sem olhar o que precisa sustentar ali, entendeu? Tipo, o que tá por debaixo. Eu peguei um caso de a galera com instância micro do Redis em produção. Lines de comunicação que estourou, entendeu? é... sem ter teleconfigurado e coisas do tipo é... a mesma coisa do... ali do Lanfuser, foram dois problemas
Na instância eu trabalhei como bus, mas isso é mais pra economia de grana mesmo, e aí Teve um agente, que foi o conversacional agent, que fuzilou ali, aí não deu tempo de comer os créditos tudo e derrubou, entendeu? É, aí... Eu mudei a classe ali do banco para uma classe que não fosse versável Configurei os probes do LangFuse que não estava configurado e...
Teve mais algumas coisas. Mas não lembro, mas... Ah, eu desabilitei as queries analíticas, que estão rodando no Line Shield também, porque tem um problema de desempenho na V2 e a gente ainda está contratando ali o Enterprise. E aí eu falei, mano, eu vou puxar a capivara de todo mundo, entendeu? Aí eu analisei todos os repositórios desses componentes de N.I.
E assim, o problema se replicava ali, muito do que a gente tinha conversado é relacionado a template. O pessoal cria e não revisa nada e isso sobe para a produção. E aí eu já coloquei outras recomendações pra gente que vão ter um rollout mais ostensivo assim, sabe? Pra gente não cair nesse cenário de disponibilidade.
Aí é mais essa motivação, abrir os pés ali nos repositórios, aí eu conversei com o Valar, com o Mauval, na verdade, ali da Factory Enquanto isso vai estrelas, ele vai ajudar a usar as atualizações. E aí, outra recomendação que a gente já tinha discutido...
que é de utilizar o Lean Graph quando, de acordo com a tier do projeto ou do agente, sabe? Então, se for um componente com um agente mais crítico, eles vão fazer a migração para o lane ref.
É melhor pra dar manutenção, né? Porque você trabalha ali diretamente no código, então, por exemplo, é mais estável, né? E aí se o fluxo fica mais complexo...
Pode definir como padrão, e isso tá na DR, tipo, como padrão para os componentes que são críticos. Agora, tipo assim, imagina que a DO tá fazendo prototipação. E tem um caso ali em Equilíbrio de Chaparro, pegar desenho. O pessoal não tem muito conhecimento técnico que iria participar com a gente. E aí começaram com o Leng Flow.
E mesmo com o LengFlow, a galera já tava reclamando, porque tipo, ah, mano, eu tenho que atualizar a imagem, eu tenho que configurar a memória, e tudo o que. Aí vieram fazer o comparativo com a Serra, né? Eu falei assim, é... A CR é uma plataforma pra pessoas de visão técnica, praticamente, assim. E aí eu acho que é uma decisão do time, ali, olhando pra composição do time, inclusive.
Qualquer estratégia que eu consiga, que também vai te ser um instrumento técnico, que tu vai conseguir manter tanto o Lean Flow ou o Lean Graphic, ou você vai ter que utilizar essas plataformas... a gente vai ter que abstrair mais coisas, sabe? Então, é por isso que a gente tem mais de uma opção, assim, mas ali na Factory, é uma das Factories
É porque o minha dúvida é o que que a gente vai considerar como aplicação crítica?
Só que, cara, nenhum agente de base entraria no T1, raramente, talvez, algum entra no T2. Assim, eu ia em São Paulo e quase tinha trecho, sabe? Por quê, né? Porque se ele cair, eu não derrubo a empresa, eu derrubo aquele pedaço, mas eu não derrubo a empresa, sabe?
Para mim, só a questão da classificação é que é difícil dizer onde que a gente vai pra um ou pra outro, sabe? Eu tava mais pensando naquela provocação do Sérgio e aí eu não tenho tanta visibilidade E tipo, de uma provocação, se a gente passasse a ser completamente conversacional, a interface com os clientes passasse a ser completamente conversacional.
Se não tivesse app, se não tivesse site, entende? É mais nesse cenário que eu tô pensando, assim.
Se o MOBO cair, cara, MOBO ainda não é um tier 1 ainda, ele não derrubou a empresa porque o uniforme continua funcionando. Tá, o Lidford continua funcionando, o time de Cobras continua fazendo, o time de Arantua originando, né? Se o Lidford não cai, tá?
Se eu de forma e cair, claro, o Mobot funcionando, as outras coisas funcionando, é a mesma coisa como a situação normal, sabe? Eu tenho bot, eu tenho soluções de bot por área específica, elas não são críticas. O Light Fuse sim, o Light LLM sim, eles são aplicações críticas, porque tá todo mundo plugado neles, se ele cair eu derrubo tudo, sabe? Então é só olhar por essa ótica aí né, porque se a gente classificar tudo como...
crítico, no final a gente não tem nada crítico pra monitorar, porque a gente não consegue separar não, tá bom, beleza, vou dar uma revisada ali com o AnandR, mas é mais essa motivação mesmo Eu li a DR, acho que você passou pra comentar, né? Eu tinha lido no celular, mas eu deixei pra comentar porque eu esqueci. Não, tranquilo. E aí sobre padronização e de... Hoje, padronizar por conta disso que eu comentei. Só se a gente for dividir pra, tipo assim, ó, pessoas...
Técnicas e não técnicas, tipo, o Alê já até tinha feito uma definição junto com a Dani de personas, né? E aí, de acordo com a persona, a gente define o primeiro padrão, sabe?
Então, aí que fica com outro lugar, porque tipo assim, ali em Aquivista, ontem foi uma surpresa pra mim, eu tava até trocando com a galera. Tipo, acho que o Sérgio e o Paulicano vão querer me ensalar ali, ou a gente de uniforme. E aí eu falei das recomendações, né?
E o posicionamento do time foi tipo assim, cara, não tem capacidade técnica de fazer isso. E é um time de engenharia. E aí meio que eles estavam querendo direcionar pra Factory. né? Aí eu falei assim, olha, aí já tô num nível que eu não posso decidir, mas ele era sobre o que me decide assim, sabe? Mas pra mim é o que me engenharia.
E os fãs estão usando o LengFo, o LengFo.
Ali tem várias questões de desempenho do time também, que eu sei, e de composição do time, e por isso que no final eu não consigo opinar, mas... Cursos serões que me vivem ali, pra mim, eles deveriam conseguir operar tanto o link flow ali com base nos templates e a gente dando os cortes pelas atualizações
E fazer a migração utilizando o skill, porque o Danilo fez o mesmo skill pra migração do Lain ou pro Lain, eu acho.
São cada um daqueles repositórios? Isso, de acordo com os repositórios. E aí dentro de cada projeto você pode ter mais de um agente, né?
E a galera se vira, porque a galera vai usar o Clojure pra poder codar e aprender sobre tudo isso. Não, beleza, a gente vai... A gente pode... Cara, pode ser em ordem de R, tá? Mas... Tá. Não, beleza. Tenho, por conta dessa dificuldade de uso do LeanFlow, mesmo porque na engenharia a gente tem outro projeto que é o LeanFlow Lab.
É que tá tudo configurado só pra se mexer, entendeu? E aí a gente dá força. E faz a evolução dele. Tá. Mas a gente não partiu... Com essa proposta inicialmente, do ponto de vista de governança, por conta de preocupação de governança e escalabilidade, assim.
Porque ali a gente sabe que tem um limite do nível de expensa do núcleo, né, corpo a corpo. Como assim? De recursos que você pode alocar.
Tem... Ada na Enemy Space, a coisa nova só tem um limite de 120 vingas. Tem um limite de CPU também. É... Será difícil de dar um tempo de gerenciar diferentes times mexendo num mesmo projeto ali, sabe? Ah, tá. Mas...
Não chegou neles ainda, sabe? Eu não precisaria, talvez, ter um único projeto com tudo, tá? Mas eu poderia ter...
alguns separados por contexto, tá? Então a gente tem iniciativas internas que é agente para os internos de consultor pra ver qual é as coisas assim. Ou seja, pega todo esse balaião e coloca num projetor. Ah, eu tenho outro que é assim, cara, é só conversacional pro cliente final. Pega todos e coloca nesse balaião, sabe?
A gente se dividiu por B1, né? Foi... É, só que quando o B1 começa a misturar com o texto, E aí, é... É... Eu não consigo nem determinar quem que é a aula, Eu diria... Não, entendi. Não, beleza. É isso, cara. Sobre... Falando dessas segregações por hoje... Ah, então...
do... eu já tinha escondido do Blanca e do... tem um outro lá. Godzilla, a galera vai passar o... onde é que tá? E eu conversei com a Bíblia, a mídia de data science, sobre as estratégias de E.U.N.U.R.A.P.O. E não receberam muito bem, porque era um modo como eles trabalhavam anteriormente
Mas assim, ali, é o que eu falei, eu já tenho muita coisa encapsulada ali no NeuronCore e no Pituritas, assim. Então, dá pra evoluir, mas os outros a gente conseguiu estressar e também dá pra reduzir a quantidade de corjato.
sobre as vulnerabilidades, né, e ficou assim, ah, mas se eu não posso atualizar o FastAPI, por exemplo, ali num projeto, pra uma versão mais recente, eu falei não, porque tem as outras dependências do FastAPI, então se você atualiza o NumPy ou o Pandas, por consequência...
Você quebra a pipeline do modelo, entende? Então, por isso que tipo... O modelo, quando ele é treinado, ele precisa estar encapsulado Não, não habito em virtuais específicos, né? Sim, mas o...
Se você pegar o Picou sim, né? Um cara já até fez essa pergunta, ele falou assim, ah, eu quero pegar e vou subir Luma Lâmina, ou vou subir direto na língua...
Então, poder pode, só que como que você trata a fitinha de unilêm do modelo? Esse é o problema, porque hoje... o Pipeline do modelo, esse que é o problema, por isso que a gente não sabe direto Porque se as aplicações já mandassem tudo que o modelo precisa exatamente pra só fazer a predição
Dá pra fazer isso. Só que aí, às vezes, você pega uma requisição e vai falar Ah, não tem o dado do bacene. Aí você tem que ir atrás do bacene. Para obter o dado do bacene, você tem essa regra de homotensão para cada uma delas. Então... Beleza, mas aí você tem uma aplicação que ela funciona como um facade para o modelo E ok, chega uma request ali, né?
Tipo, supondo que eu tenho um Neuro, tá? Um Neuro ali em cima. O Neuro não tem o modelo, mas ele tem a comunicação com o modelo da Bedrock. Só que a responsabilidade do serviço Neuro, ele ainda continua existindo, só que ele é um agregador. Chega uma requisição, se ele tiver que bater em 10 IPs para agregar valor, fazer transformação, passear, normalizar valor antes de mandar para o modelo, ele faz esse processo, manda para o modelo, devolve, e ele devolve.
Eu ainda tenho um Neuro aqui. Só que eu tiro a necessidade de rodar um modelo dentro da minha infraestrutura.
Não, tudo bem, mas eu só não entendi porque que isso seria um problema. Como assim, isso?
Rodar o modelo dentro da estrutura, porque o modelo é treinado por data science, não é feito por eles. Não é um modelo de prateleira que você pode pegar lá no bedrock e usar, entendeu?
Sim, o Kiko. O modelo privado. Isso. Sim, pode. Isso, só que aí o modelo vai rodar na AWS e não necessariamente dentro da nossa infraestrutura.
Tá, mas eu só tô tentando entender... É que isso não permitiria atualizar as aplicações da biblioteca sem afetar o modelo Não, não. É esse que é o problema Esse que é o problema, porque tipo, o modelo, independentemente de onde você coloca ele, ele tá atrelado à curva que você treinou, basicamente, entendeu? Então, por exemplo, assim, se você muda a versão de uma biblioteca...
E aí, você altera o valor daquela variável, no caso de que tem nenhum espaço pro modelo, você começa a gerar desvio no modelo, nas colecções, entendeu? E aí tem dois tipos de desvio, né, que é o... DataDrift e o ConceptDrift, o DataDrift, nesse caso, que você comentou, você começaria a gerar a DataDrift, porque você está meio que mudando as variáveis do modelo, entendeu? Mas não intencionalmente, porque é um erro da função que você está chamando durante o pipeline.
Então, por isso que tipo assim, o ambiente ele sempre vai ter que estar atrelado a um modelo, entendeu? Não, beleza. É que pra mim, cara, pra mim não...
É... tá tendo esse problema, cara, que não consegue fazer isso? Como é que o mundo... como é que... Não, não é que não... a galera resolve com retreino, com retreino dos modelos. O pessoal tem pipeline de retreino, tipo assim, ah, vou fazer retreino seminal...
treino diário da modelo. A gente fez um fluxo de retreino automatizado, só que para ele executar você precisa utilizar o MLflow. Ele especifica, tipo, toda a orquestração pra treinar aquele modelo. Só que o pessoal, tipo, não usa. Entendeu. Aí, qual que é a nossa estratégia?
E tipo, o pessoal tá querendo usar Daytona Bricks agora, a Daytona Bricks tem um ML Flow Ou meio que a gente fazer uma venda casada, entendeu? Mas é por isso, a galera retreina os modelos, então tipo assim, teve o caso lá da Geodec, que é o caso lá em...
O mais bizarro de todos é que o pessoal não tinha nem base de dados pra treinar um modelo. Então, tipo assim, treinar um modelo deveria ser simples, porque tua população, teus dados estão mudando todo dia, entendeu?
Eu acho que a gente não tá expressando, cara, ainda, no tipo, como é que eu isolo o modelo com o mínimo de biblioteca possível que eu não tenha que... Porra, se eu precisar atualizar o FastAPI, cara, isso não afeta o mundo, cara. A gente tem que pensar em estratégias, o que eu preciso fazer pra isso funcionar, cara? Não é possível que eu tenha uma aplicação inteira amarrada ali assim e atualizar uma biblioteca do PyTest.
sabe, subir um monte de dump de versão e quebrar o modelo, sabe? É, seria um... tem solução, eu suponho Então, eu acho que tá, eu acho que a gente tem que explorar a solução aí Talvez, é... tem que olhar pra uma ótica assim, cara Se eu tiver que fazer do zero hoje, o que eu preciso fazer para resolver esses problemas e evitar essas coisas, sabe? Não tentar adaptar o que a gente tem, mas assim, olhar o que eu preciso fazer do zero para fazer funcionar. E aí depois a gente vê como que a gente leva as coisas.
Porque se a gente tentar adaptar o que a gente tem hoje para funcionar, a gente sempre vai esbarrar em limitações do como está implementado. Aham, tem. Beleza. E aí... Não, tranquilo, mas... Vamos ver se... É o que eu tava falando, assim, tem muita coisa que eu tava até alertando o Proleplay. Tem muita coisa que é relacionada à mudança cultural, assim. Que não adianta a gente trocar ferramenta e não olhar pra como a gente tá fazendo as coisas, entendeu?
vai continuar lá. E aí, é só pegando a fase de aquisição ali como exemplo, pra fazer um paralelo. Além de editações também, a gente não tem muito bem definido o perfil de competências que o Capra Team tem. isso foi mudando ao longo de contratações. Então, hoje a gente está contratando, antigamente a gente tinha muito mais gente que...
tinha mais background pra meter com o software, né, e hoje o time tá com um perfil diferente assim, mais estatístico, sabe? Então, isso muda a ferramenta que a gente coloca ali. Então, assim, precisa dar uma pensada ali. Outra coisa que eu ia falar consigo, que eu tava querendo falar há um tempo já, é a questão de carreira mesmo, que eu tô tentando...
Estressar ali com o people, que a gente não tinha nem job design, nem coisa do people Aí eu tô tentando fazer um patadão aqui Ainda tá em progresso esse rolê, né?
Não, porque isso daqui foi olhando competências mesmo, tempo de casa, atuação dos projetos. Tem umas coisas que eu preciso trocar aqui, tá? Mas aqui tem uma histórica de contribuir com isso, também de vídeo-código, aqui de vídeo-desempenho... Tem essas competências, tá vendo o que eu já falo? É por conta daquilo que a gente perguntado do job design que não tem definido. Aí o Clark pegou esse daqui como referência que eu tinha ali de próxima fase, tá?
mas, deixa eu ver, aqui tem os projetos que eu já atuei e acho que a parte que eu tô mais dando atenção aqui é em desenvolvimento engenheiro. de pessoas que são mais difíceis, mas eu acho que é, como sempre, entre cem pessoas é o que a gente sempre tá fazendo e às vezes tem que...
recomeçar do zero, e aí eu queria ver assim, olhando mais a nível de capacidade e de competência assim. eu poderia dar mais atenção, né, porque a atuação fora do contexto de dados eu já tenho tido ali em communication, aquisição, VSP Eu já tô em marketing também, aí agora o Thiago tá pra oficializar pra ficar como responsável da engenharia de cuidado.
com o produto. E essa atuação fora do contato de dados já é algo que eu tenho feito já há um tempo pra cá, né? E aí tem outras coisas que tipo, que eu acho que são mais difíceis, assim, que eu acho que eu tava até discutindo com, eu já discuti com você, quando eu não também, tipo, eu falava isso.
É um problema muito difícil que é relacionado às coisas que a gente sabe que vai dar ruim e como que a gente consegue atuar e dar visibilidade pra isso, pras coisas acontecerem. E aí eu peguei, por exemplo, o caso... Teve o caso mais recente do Lenk Music Tipo, a gente já tava falando há um ano, que era ruim ali Que eu precisava...
fazer a contratação da Enterprise, mas tem um ex-antigo deles hoje, que tem dois antigos, que é do Snowflower e do Relash. E, tipo assim, são temas que viram e acho que a gente volta e que, cara, não é priorizado. E aí, o que eu tô fazendo agora... pegando os problemas e, cara, pra resolver, assim, porque você fica tentando priorizar, você discute, faz planejamento, bota, cara, não...
Luan, não sei se você já teve alguma experiência, mas é o que eu tô fazendo, se eu quero que aquele negócio seja resolvido, eu tenho que pegar lá e fazer, sabe?
alguma atração, sabe? E... Cara, nos últimos dois anos a única coisa que eu consegui de auto-priorização de auto-impacto para ser priorizado foi a modernização complexo, cara, ele vai trazer um impacto muito grande, e foca nisso aí, foca em construir narrativas, tá, ao longo de vários tempos, de vários momentos assim, né?
pra conseguir defender essa priorização, assim, tá? Cara, eu me acolhi pra modernização. Modernização, cara, um ano e meio estruturando... estruturando em vários fóruns, prazeres, vários pequenos pedaços, né, e um deles é, beleza, vamos propor a mudança e aí, ok, estava todo mundo meio que alinhado com todos os problemas, com todos os impactos, né, então quando foi apresentado não era uma
uma surpresa para as pessoas, sabe? Então, se compara a uma briga grande, o resto, cara, o resto faz conta própria. Ah, é complicado, é muito complicado, e aí eu estava conversando com o Carlos sobre isso também, até expectativas de papéis, assim. Porque tem... Às vezes a gente comunica, executa o nosso papel, e aí tem outros papéis ali no meio, e que às vezes tem sobreposição. E aí por conta disso, tipo, eu tava até falando com o Thiago que eu estudei algumas disciplinas de psicologia na graduação.
A Lidia e a Joana, a gente tem um fenômeno lá que é, não sei se você conhece, que é de vagiagem social. É tipo, é o mesmo fenômeno que acontece quando uma pessoa é linchada. E por que as pessoas fazem aquilo? Porque ninguém vai saber quem deu o primeiro chute, entendeu? E nesse cenário de vagiagem social, dentro da crítica, tipo...
Os papéis não estão muito bem definidos, então ficou assim, ninguém vai ser cobrado se aquilo não for executado, sabe? Ou às vezes tem sobreposição, né? E isso aí é ruim, né? Porque a gente acaba tendo a sobrecarga de outros papéis pra conseguir fazer o negócio acontecer.
Entendeu? Então... Eu tava até conversando com o pessoal da Google Também acho que teve uma... Uma... um produto que eles iam usar, que ficou só nesse trabalho técnico que você fez. Trabalho político, né? Que você comentou, de um ano dar uma modernização, eles ficaram três anos. Tipo, isso dentro da luta. Só pra falar que é uma galera relevante, entende?
E é difícil, assim. Mas o que eu tô estressando com o clipe é, tipo assim, cara, o que eu preciso mais fazer? Assim, tipo... Olhando do que é esperado pro meu papel, né, e do que é esperado pra eu conseguir ter um próximo passo, assim. Porque tem muitas coisas que eu fui coletando e falei Pô, isso daqui eu já tenho, isso daqui eu já tenho, isso daqui eu já tenho É difícil, sabe?
Sim, cara, é meio complicado assim.
Eu acho que se eu abrir aqui meu link de gênero, acho que tem 4 anos que eu tô com o Greenscroll. Deixa eu dar uma olhada aqui. Eu acho que é isso mais ou menos. Aqui tem... Cadê? São 5 anos! Entendeu? Mano, é isso que eu sei. É igual o Edu Costa também. Coé? É igual o Edu Costa também.
E o Willen na época ele tinha outros planos, ele sempre vinha ali de lado, ele saiu e se perdeu ali. e aí a gente começa a saturar algumas outras posições, porque a gente não vai tendo movimentações. Então, pegar o caso do Danilo, por exemplo, que é uma pessoa que também tem tido muita atuação fora ali do...
do contexto, né, tem sido um impacto relevante, por aquele jeito, tem tempo de casa, tem tudo, cara. É, só não tem cadeira, né? E é isso que eu escrevi.
E uma das coisas que eu dou mais atenção é em comunicação também.
Pô, mas não acontece a diversidade, assim, ali dentro dos grupos de afinidade, e, cara, eu fico estar recido quando eu entro nos grupos de calibração. E, mano, pessoal, não tem contexto de quem lidera, saca? Tipo assim, eu fico... E às vezes é um negócio crítico. Ah, mas essa pessoa aqui não tá desempenhando. Eu falo, aí, então, você sabia que, tipo...
Essa pessoa é TLDH e tá em um processo de diagnóstico pra T.E.A. E ela tá sendo sobrecarregada, e nesse contexto ela não trabalha. Ela não executa mesmo. É esperado. Teve casos já antigos, que a gente conseguiu reter a pessoa, mas era para a pessoa ser desligada por desempenho. Mas era porque era uma pessoa autista que a gente estava mudando com o trabalho dela.
toda semana, entendeu? Você precisa de um contexto estável pra ele se entender, né? E tem isso... O texto estável para ter desempenho eu não acredito, eu diria que está aí, o texto estável eu não acredito, eu diria que não existe.
É, então. Entendeu? Mas assim, não só isso é importante, mas como a gente conseguir fazer a avaliação adequada. Eu caí, tipo, nessa última avaliação, né, que o pessoal colocaram, e... que foi a resposta mais minha, eu coloquei para o college fazer a análise, inclusive dos feedbacks que estavam documentados.
E ele pegou contra a edição, do que a galera tava dando de feedback pro quadrante que eu fui colocar e pra recomendação que ele tinha recebido. Aí eu peguei e falei assim, tá, vamos expressar um pouco mais, considere que eu sou uma pessoa autista. Cara, assim, mudou completamente, entendeu? E é isso que eu tô conversando com o Envio, eu falo, cara, como que a gente avalia? Por quê?
Eu tô vendo assim na calibragem, tipo assim, é irrelevante o contexto que a pessoa tá. Tipo assim, olha o quadrante, fala aí das entregas e, tipo assim, a pessoa em si... Foda-se, entendeu? Eu vou avaliação basicamente em cima do que a gente tem definido a gente competente, sabe? É... vamos aí...
Isso eu tô vendo mais ali no contexto do Equipe Codes Outra coisa que eu estava conversando com o Zanon, olhando para a Ideal Design É que eu fui cobrado muito para reduzir contribuições de código Tem que se focar mais... A gente desencontrava esse código.
É, tipo assim, sair, mas ficar mais num ponto de vista, mais num contexto arquitetural. ali dentro de dados e desenvolvimento das pessoas e pareamento e coisa do tipo do que propriamente estar no dia-a-dia codificando Aí eu falei, tá, aí meio que... isso reflete aquilo nos comitês, né? Eu tentando fazer isso
Então, essa também, esse é o ponto, tipo, eu mesmo tentando sair, eu fiquei nos dois por cento aqui, que é isso que tu tá falando, isso que eu tô tentando me distanciar. Entendo. E aí eu tava conversando com o Zanon e ele falou assim, não, agora é o contrário. É esperado que...
Que isso não aconteça, que a gente continue tendo essas contribuições que a gente sempre teve, entendeu? É, eu sempre separei de um ponto que é, cara, pelo menos 60% do meu tempo eu tô...
E isso tem assim, 100% eu tenho codado, outros 40% eu tô, cara, em reunião, participando de discussões e projetando coisas aí e assim por lá. Cara, também tem uma parte que eu acabo rodando que é voltado à arquitetura também, né? A organização, né? Mas, cara, no geral...
Não sei quando que rolou essa mudança que chegou pra você, cara, porque essa mudança de que deveria estar codando pelo menos 60%, tá? É antiga já, nunca vi mudar, tá? Não, isso aconteceu acho que muito quando... Além de 2021 na casa, quando teve essa piada aqui. Foi quando eu fui pra Greenspun. Porque eu puxava muito as coisas.
Tipo assim, eu vinha lá e a galera falou assim Mas se eu puxar, a galera não vai fazer Mas eu falo assim, ah, tá de olho 15 dias, ninguém fez e não vão fazer, entendeu? Mas foi mais nesse sentido De tipo, dar espaço pra gente fazer e se desenvolver, sabe?
Só que as coisas precisam acontecer, então por isso eu não consegui até hoje. entender essa perspectiva que tem lá atrás, né? E que bom que mudou, né? Que hoje ele não tem mais, é o contrário, né?
O que você usou pra virar isso aí? Eu dei o contexto pra ele Mas ele foi no Github e pegou tudo também? Foi, foi. Caramba.
Não, rápido não, aqui eu tenho um histórico, ele fez até um resumo, tem até uma versão executiva aqui Essa daqui, ó, que ele faz... Eu pedi pra ele girar aí o texto, entendeu? Aí ele tem com todas as evidências. Eu pedi pra ele... E aí, onde é o céu, somente em Rambi?
Foi rapidão pra ele gerar
É, vira e mexe dá problema, mas você vai na parte de... Cadê? De integrações dele.
É porque eu tô com muita coisa aberta.
interface bugada. Aqui é cloud, configurações, tem uma parte de conectores aqui ó.
Ó, tá vendo? Aí ele conecta e eu instalei, ele tava dando problemas também, eu instalei o plugin pro Chrome pra ele conseguir utilizar o contexto do... Ah, eu também. Bom, daqui tá habilitado pra acessar. Mas pelo coworker ele tava dando uns problemas, mas aí o que dá pra fazer também, pelo próprio Cláudio Corrigi ele gera o relatório, dá pra se fazer direto no terminal também.
E aí eu conectei no Slack, teve uma que eu pedi pra ele fazer a análise, eu não sei se eu botei aqui no... no histórico, mas eu tinha pedido para ele fazer análise de Sox News.
Aqui ó, pedi pra ele fazer análise de soft skills com base em todas as evidências que ele encontrasse Tipo, aí eu dei e-mail, dei nota de reunião, dei tudo E aí eu falo, mano, eu quero os bagulho com evidência agora, entendeu? Ó, aí ele fez análise e só pisquei aqui, era aquilo que eu tava comentando.
Aí, aqui ó, comunicação técnica.
E aí tá tudo aqui, a colaboração clássica que eu tinha comentado e aí planos de ação também que ele fez. Então, eu tô usando, porque aí eu pedi pra ele considerar, ó, essa análise foi gerada com base no Slack e Gmail. Mas teve uma limitação ali de tempo, de mensagens, mas eu pedi pra ele considerar tudo, né?
E é isso, eu tô gerando evidência pra people, eu falo, véi, cês quer evidência, tem aqui, entendeu? Porque...
É muito complicado, cara. É muito complicado, tipo... Eu falo pra Tiago, eu falo assim, cara, eu ainda continuo a acreditar, mas às vezes ver umas propostas é muito difícil, cara. muito difícil. Se eu fosse olhar só para o financeiro eu recebi eu acho que uma da Uber lá não era pra... acho que era pra Sênior, cara.
Tava pagando mais que a gente recebia pra Principal lá no Brasil. O pessoal tava batendo, acho que tava batendo 40 e pouco. Isso da Uber do Brasil, né? Da Uber do Brasil. Sim, eles estavam bem agressivos lá. Eu conversei com o Pedro Corrêa que tá lá. Então. O Pedro Corrêa, ele foi pra lá, né? Aham.
Não, é legal. Eles pagam muito bem. Eu só não fui pra lá, pra Uber, porque eu não quero estar no Brasil. E não é só por isso, né? E eu tinha recebido proposta pra Inglaterra também, lá pra grupo de pesquisa da META. Acho que isso tem uns dois anos também, e eu não fui porque é meta, né? É meta de vida? Oi?
É, quase mesmo, tipo... Nem a pau. Mas ainda bem que eu não fui, porque depois que teve a mudança de governo lá nos Estados Unidos, mudou muita coisa, assim, internamente.
pelo menos uns dois anos pra você pegar a cidadania fica mais fácil pra depois você conseguir outras coisas também
É, exatamente. E eu tô esperando também que o dinheiro lá de banco imobiliário vire alguma coisa, né?
Vamos desistir agora. Também estou me perdoando.
Mas, mas assim, vai, a gente vai chegando no limite, assim, tem um lugar que, tipo, a gente, eu chego uma hora que a gente não consegue mais se sustentar e ficar esperando que essas coisas aconteçam. Mas tem essas propostas, tem da própria Google também, mas o pessoal cortou muita coisa de...
A gente apoia a universidade, né, e cortaram isso na Meta e na Google também. É, isso meio que vai ser tendência mundial, né?
É, vamos ver o que vai acontecer, né, em relação ao governo lá dos Estados Unidos. E isso, infelizmente, essa questão de direitos não é algo perene, assim, muda de acordo com o governo. Mas às vezes a gente fica surpreendido com o tamanho do retrocesso e tenta recuperar depois. Mas tem essa galera, tem um lugar que tem bastante problema legal, é o...
O meu problema de pesquisa mesmo é o Juiz do Brasil, só que, sei lá, não curto muita cultura de lá. também é só Brasil assim mas mas é isso sim eu acho que por enquanto eu tô com muito problema para pensar nessas mudanças mas Assim, eu sei que... Eu sei do quanto que a gente tá defasado aqui, né? Não acreditas, assim, sabe? É... Eu usando a outra, a gente tinha perguntado, eu acho que alguma coisa.
Ah, mas eu acho que por que que ele não contratava ou por que que ele não conseguia reter ali no acontecimento que eu falei. Simplesmente porque a galera recebe propostas absurdas.
Entendeu? Tipo, na época o Vini tava, e que já tava aquecido, a gente tava discutindo se faria sentido ter... uma faixa salarial e um Plano de Desenvolvimento específico para a IA, para a gente conseguir reter. E aí outra coisa que eu tô conversando com o Jean também é com a integração com a academia, tipo, a gente teve a oportunidade de fazer uma colaboração formal entre a Acreditas, a USP e a Universidade da França, né, que eu tô?
E a galera perdeu o braço de assinar um documento que eu tinha mandado, entendeu? Nesse nível, assim. Dentro, tipo, envolvendo I.A. e segurança e tipo assim. Coisa que na teoria deveria ser estratégico pra gente. E aí, a gente tem que ficar justificando por que que isso é estratégico. Aham. E... Eu, o que eu fiz foi tipo...
Eu mandei a documentação sem o suporte da Creditas, mas é o que deu, senão eu ia perder ali o edital. Mas aí eu mandei para o Jean também, não sei se você conhece o ICTI do Itaú. Não.
É o Instituto de Ciência e Tecnologia da Informação, lá do Itaú.
A galera é um instituto novo e o pessoal já tá no top de depósito de patentes no Brasil. E eu participei do começo dessa estratégia de... integração com academia. Lá no Itaú eu tinha oito horas, normalmente para me dedicar ao mestrado, e na época eu fui para o centro de advença de analíticas lá do Itaú, que é o ENCE.
E só de quantidade de pessoas é absurdo ali, tipo, era um andar só de síntese de dados e de galera de Machine Learning. E eu fiz prova pra ir lá pro ENCE. E o pessoal também faz prova de conhecimento para ir para a Data Science também. É meio que uma sabatina, sabe, o que o pessoal faz. E é isso que o pessoal passa nessas provas.
É... Tem... Não sei o que você consegue melhorar em geração. A gente precisa pegar mais bônus. É... Tem tudo. E aí eles criaram um centro de dados e a Alana Uspik, que é o C2D, junto com a Poli. E criaram esse CTI para gerenciar essas parcerias. E a galera está pesquisando até a computação quântica lá no Itaú para fazer análise de risco.
Não tem como comparar, entendeu? Tipo... Não tem como comparar. É... Assim, eu já tive essa conversa trocentas vezes com o Thiago, acho que eu já desisti dela. Tipo, o que a gente perde, não precisa focar pra acredita-se inteira, mas tipo assim, cara, pega os bagulho que é estratégico
E que nem umas parcerias, tipo assim, se você pagar bolsa, tipo, mesmo as bolsas do Itaú sendo mais altas, tipo, é muito baixo o valor, tipo assim, não sei se você sabe quanto que é uma bolsa de doutorado. Não, não sei. Mil até, acho que chega a dois e pouquinho. Reais? Reais. Ah, mas isso não é nada.
E a diametrada que a lênza recebe é 1.200.
Eu trabalhava no INPE, que era o... eu trabalhava no Sistema de Dados Ambientais do Brasil. E eu recebi, era uma bolsa maior, que era de incentivo industrial, eu recebia 600 reais.
dentro do INPE, e a Bolsa de Iniciação Científica era R\$ 400,00, e quando eu consegui ganhar mais dinheiro foi quando eu estava nas duas, eu estava no INPE e na IDCEI que eu recebia R\$ 1.000,00. Cara, e tipo assim, acredito que você vai chegar e falar assim, eu vou oferecer uma bolsa de dois e meio, tipo assim, você não paga um júnior, cara.
Pra pegar um problema e tipo assim, ah, trabalhar nesse problema aqui que é importante pra gente, entendeu? E aí dependendo, tem publicação de artigo, tem patins, tem porra, é escrita ela tá fazendo. Obviamente que eles não estão pagando 2,50, estão pagando um pouquinho a mais, ainda assim é inferior.
com suporte de gente super capacitada, com suporte internacional. Quando eu estava no INRIA, lá no Instituto de Pesquisa da Prança, foi o Itaú que pagou. Eles eram... Estavam financiando... uma escola de verão em ciências de dados, internacional. E aí a gente, de tudo que era país, apresentava o que eles estavam fazendo. E era o Itaú junto com a papés.
financiando. E eu vim financiado, eu tava na França com um pesquisador lá e vim financiado pro Brasil, pra apresentar o trabalho e ter ficado na letra. Entendeu? Então, é isso que eu tô tentando puxar, cara. Mas assim, eu não tenho nada concreto. É o que a gente falou, a gente não tem nenhum job de design e isso me preocupa assim, quando eu olho...
Você estava falando do problema que é estratégico, vai ter impacto para a credibilidade e tudo mais. Eu sei que o nosso core não é tecnologia, mas me preocupa como a gente olha para a tecnologia. Sabe, tipo, é o que você falou, você passou um ano e meio, tipo, tentando mostrar que o problema existia, tentando vender o problema, entendeu?
Mas é isso, assim, se você tiver feedback, tipo assim, pra mim, tipo, olha, isso daqui é importante te olhar. Pode me passar, cara, que eu vou atrás, assim, é o que eu falei, eu tô usando o Claudinho pra, tipo, tá, eu recebi um negócio, aí eu pego, eu faço análise, tipo assim, ah, o que que eu tenho de evidência disso daqui, de fato, precisa ou não fazer, sabe?
Não, legal. Cara, uma coisa que muda muito...
Dificilmente eu envolvo as pessoas na decisão, é apenas comunicar, sabe? Então, eu vejo que tem que dar uma olhada, não sei exatamente, como está o seu dia-a-dia assim, tá? Se eu vou tentar... Melhor é, você estrutura, você defina, e você... E executa. É, em alguns casos eu executo, sabe? Ok, sim.
Cara, isso não só para você, até para o time, que é uma coisa que eu não faço, cara, que assim, eu parei com isso já há algum tempo, antes eu ajudava bastante. Ah, vamos dar liberdade para o time, né, ser criativo, o time precisa pensar, o time precisa descobrir, vamos dar oportunidade para as pessoas.
não tem incentivo suficiente da liderança, tá, para fazer isso, e às vezes eles ficam patinando durante semanas, tá, porque a gente não deu liberdade de ir mais para o time tomar decisão e querer tomar decisão em conjunto, fazer uma democracia ali. E o que eu tenho feito, cara, a maioria das vezes em temas que não é coisas pequenas, tipo, ah, tem um botão na tela, né?
Cara, eu tomei uma decisão, é esse caminho GT, segue aqui e ponto. Eu não deixo o time patinando ali nesse ponto. Então isso é outra coisa que talvez você possa, talvez, trabalhar ali junto com a diferença de dados, que é... Cara, não dá liberdade criativa para o time. Cara, o time não tem liberdade criativa.
O time não quer, o time fala que quer, mas da hora que você dá ele não sabe o que faz. Sim. E muitas vezes assim. Quer ver discussão, cara, discussão que assim, a cada seis minutos eu tenho essa discussão, tá? O Dino vem e fala assim, ah, por que que a gente não usa GRPC versus EPREST? Cara, o EPREST não tá ali, o padrão já tá definido.
Não venha com a proposta de mudar o padrão. A outra pessoa vê, o que que a gente não faz de IPA em português? É tudo em português. Cara, tá lá, tem uma ideia já pra isso. Não tem discussão. Que a galera converse, assim, um monte de coisas nesse sentido.
A gente é bem honroso. E antes, o que acontece? A mentalidade, no geral, da liberança, não consegue acabar de princípio? Deixa o time discutir, eles vão chegar a uma conclusão. Não, não deixa o time discutir. Então. É meio contraditório, você sabe, porque tipo, quando você conversa com o people, né, tipo, toda essa parte deliberativa e espaço e tudo mais, mas é esperado para que a galera
se desenvolva e aí quando você tem essa postura normalmente, eu já experimentei as duas, quando você tem essa postura normalmente a galera não gosta E meio que, tipo assim, dependendo do contexto, pode virar até pintura, porque eu não tô tendo espaço pra fazer as coisas, saca? Mas aí, tipo, teve um... o que que eu fiz?
Um tempo atrás eu criei uma agenda de arquitetura, né? Tentando ali fazer o merge campo das duas paredes. Era o que você comentou. E a própria galera não tinha pauta pra discutir. Chegou o momento
Cara, as pessoas querem ser mandadas, cara.
a autonomia sabe uma outra pessoa vai se destacar ali e talvez um pouco de produtividade essa pessoa você se aproxima e começa a dar Sim, e sobre isso que você falou de decisão rápida também, eu estava até conversando com o Zanon que ele estava até comentando às vezes e até muito incidente de tipo assim.
você dá um passo por trás e fazer um negócio mais estruturado, né? Só que, tipo, tem muito contexto, normalmente, quando eu entro em incidente, que o meu pensamento é o contrário. Agir rápido, entendeu? Mesmo que eu não tenha, tipo... Ah, eu não consegui, tipo, ter certeza que aqui é a causa raiz. Entendeu?
Mas aí, por exemplo, eu ataco numa cara de que eu entendo que pode ter correlação ou ser a causa raiz, e mesmo que não resolva o problema, resolve parte do problema. E aí meio que eu vou... atacando na sequência, sabe? E esse é o meu modo de pensar, que normalmente é um pensamento atípico, né?
E teve até um caso, e tipo assim, a galera falou, não, mas era pra pegar, espeturar o problema, que não sei o que. E quando a gente entrou na sala de crise, eu falei, mano, bota recurso. rolê, entendeu? Ah não, aí tipo foi discutir, fez a porra toda, a cerimônia toda, entendeu?
Se for não, de fato, não vai resolver, entendeu? Então, é complicado lidar com isso também, assim, sabe, de tomar essa decisão rápida, porque às vezes, dependendo do contexto, também não é muito bem recebida. Tipo assim, mano, como assim? Você acabou de chegar e você já tá falando pra fazer o negócio. Mas o que eu costumo usar de metáfora é que, tipo assim, às vezes o bombeiro, quando ele vai apagar incêndio, ele ouve um tec...
Ele sai correndo da casa porque ele sabe que vai desabar, entendeu? Ele fez a análise estrutural de que, tipo assim, não, realmente a casa tá perdendo estabilidade e vai desabar. Ele ouviu dois teclas e vai comendo
Não vou dizer pra ele assim, ó, você tem que escrever uma classe desse jeito, sabe?
Eu não entro ali no negócio, olha, você tem que colocar X de CPU dentro desse portinho, cara, deixa o time se virar com isso aí, sabe? Mas eu acabo entrando, cara... organização do projeto, cara. É assim e ponto. Como que você vai se comunicar com outro projeto? É dessa forma, sabe? E eu vou trabalhando assim nessa...

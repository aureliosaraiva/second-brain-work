---
title: Pós-Incidente -  Próximos Passos
date: 2026-06-18
datetime_madrid: "2026-06-18 17:58"
datetime_brt: "2026-06-18 12:58"
source: notion-meeting-notes
notion_page_id: 383ed3be185b81399c87ffbe807f843b
notion_url: "https://app.notion.com/p/383ed3be185b81399c87ffbe807f843b"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2757
raw: _raw/reunioes/2026-06-18_pos-incidente-proximos-passos/notion-807f843b.md
raw_id: reu-2026-06-18-pos-incidente-proximos-passos
---

# Pós-Incidente -  Próximos Passos

## Resumo

### Tarefas
- [ ] Reunir e documentar as alterações de código feitas para resolver problema de IDOR
- [ ] Finalizar relatório de trabalho ofensivo de infosec identificando aplicações com problemas similares
- [ ] Definir metodologia de priorização para correção de vulnerabilidades descobertas
- [ ] Zanon: Revisar proposta de bloqueio de pipeline para vulnerabilidades críticas e altas
- [ ] Will: Compartilhar vulnerabilidades encontradas nos testes de ethical hacking
- [ ] Criar visibilidade de vulnerabilidades por tribe com volumetria de críticas e altas
- [ ] Definir estratégia de comunicação sobre vulnerabilidades (mensal no Technology, trimestral no All Hands)
- [ ] Estabelecer fluxo de atuação para vulnerabilidades de baixo, médio e alto impacto por área
### Progresso
- **Ações de resposta ao incidente**: Boa parte das mais de 50 ações de resposta já foram finalizadas, praticamente todas de resposta imediata
- **Mapeamento de APIs expostas**: Concluída análise extensiva do ambiente com mapeamento completo de APIs expostas, criação de mapa de endpoints e URLs, identificação de shadow APIs
- **Testes de segurança**: Time de Product Security está fazendo testes de ethical hacking em modo Black Box e já encontrou várias vulnerabilidades adicionais
- **Ações de engenharia**: Mais de 10 PRs implementados incluindo Hardening User Types, Reject de Anon Requests e controle de tráfego anônimo legítimo
- **Correção de IDOR**: Na semana passada foram feitas implementações de código para resolver problemas de IDOR
- **Mapa de vulnerabilidades por tribe**: Já existe visão de volumetria de vulnerabilidades críticas e altas por tribe
### Bloqueios
- **Sustentabilidade da priorização**: O modelo atual de parar tudo para corrigir vulnerabilidades não é sustentável a longo prazo
- **Clareza do risco atual**: Não há clareza completa do tamanho do problema e dos riscos mais críticos que precisam ser mitigados primeiro
- **Abordagem bottom-up se esgotando**: Correções têm sido feitas de forma bottom-up (cada um decide e corrige), mas essa abordagem vai se esgotar em breve
- **Complexidade das correções**: Muitos fixes exigem implementação complexa, não apenas ajustes de configuração, dificultando priorização
- **Vulnerabilidades de processo vs. bibliotecas**: As vulnerabilidades mais críticas são falhas de processo (autorização, autenticação, concessão arbitrária de acesso a APIs) e não de bibliotecas desatualizadas, sendo mais difíceis de rastrear
- **Falta de processo estruturado**: Não existe processo estabelecido para lidar com vulnerabilidades encontradas por pentest automatizado, pentest externo ou engajamentos futuros
- **Direcionamento de comunicação**: Preocupação sobre como comunicar vulnerabilidades sem que times foquem em "enxugar gelo" (atualizar bibliotecas) ao invés de problemas críticos de lógica de negócio
### Discussões Principais
**Estratégias de mitigação discutidas:**
- **Guard rails vs. conscientização**: Preferência por criar guard rails (bloqueio de pipeline, reconfiguração) ao invés de depender apenas de conscientização, que é subjetiva
- **Visibilidade e competição saudável**: Abrir score de maturidade de infosec por tribe no Tech All Hands para gerar competitividade saudável e forçar priorização
- **Bloqueio de pipeline como última opção**: Bloqueio de pipeline é visto como "bomba atômica" para situações extremas, não como primeira opção
- **Foco em problemas críticos**: Priorizar vulnerabilidades facilmente exploráveis por não-especialistas (falhas de autorização, autenticação, concessão arbitrária de acesso) sobre vulnerabilidades de bibliotecas

## Transcrição

Sada majbun.
Chegou quem vai resolver? Não, o Janão resolve, e tu resolve também. Então, o trabalho dela foi dez dias, né? A minha parte vai durar três anos. Oi Edu, tudo bem? Tudo bem, olá. Boa, pessoal, desculpa estar com a câmera desligada. Por que a gente tomou todas as ações lá durante o incidente?
conseguiu estruturar um plano, olhando bastante na perspectiva de segurança. de engenharia, tem algumas relacionadas ali a dados, até o Tiago veio conversar comigo sobre isso, né, como é que estava o nosso olhar sobre essa perspectiva também? O que que na prática, né? A gente precisa compreender aqui de vocês.
Quais são as ações, o que vocês já mapearam, ou o que precisamos mapear para complementar esse plano com a perspectiva de engenharia, tendo um plano geral? Não abrindo aqui várias frentes de atuação, porque eu acho que assim a gente consegue atuar de forma mais assertiva do que talvez começar a ter algumas linhas em paralelo.
Então, na prática queria também entender um pouquinho de você com relação a isso.
Eu queria complementar um ponto aqui que tem um trabalho de infosec que ainda está sendo finalizado, que eu acho que vai ser um input importante até para essa priorização. que é a parte de ofensivo, é que vai ajudar a gente a perceber Quais são as principais aplicações facilmente descobríveis ou facilmente enumeráveis em que a gente tem problemas similares?
O trabalho já está acontecendo, já tem algumas coisas que foram identificadas, mas o relatório ainda não está completo. Aproveitar esse espaço para discutir meio que metodologia de priorização. Talvez discutir como que a gente poderia encaixar isso e como que a gente pode apoiar do lado de priorizar isso quando não só esse engajamento agora for finalizado, mas coisas similares aparecerem no futuro.
Tá. Você quer discutir? Toda aplicação que está conectada diretamente com o cliente tem alta prioridade. Elas estão um pouco mais ocultas. BFFs. Estão conectados no Leadform e BFF conectado no mobile. Qualquer pessoa esperta consegue analisar o código-fonte.
decodificar o robo, entender os caminhos e começar a explorar opções.
Quando eu falo prioridade, eu não quero nem dizer priorização do problema. O que eu quis dizer é, dado que a gente descobriu um problema, como que a gente consegue a priorização para corrigi-lo? Porque até agora foi algo que... Vocês pararam tudo para corrigir, mas esse não é um modo que seja sustentável. Então é mais uma discussão de processo aqui que eu queria retomar.
Até pelo seguinte, né, Aurélio? A gente já sabe de muitas coisas que por N motivos não foram priorizadas na correção. E a gente hoje tá com inúmeras prioridades, tem programas e tal. E a gente acaba sempre priorizando o que está no nosso roadmap. Já atuação das camadas de quem vai poder aprovar, acho que é muito mais sobre esse fluxo que os lançamentos estão trazendo.
Não sei responder isso.
Ô Aurélio.
Claro, tem que levar alguma estrutura de priorização. Mas a gente tem um monte de falhas, né? Por exemplo, que tem hoje para ser resolvida, uma coisa talvez é as novas que a gente vai descobrindo. Mas dá visibilidade. A gente tem aqui vários locais com ponto de vetores de vazamento de unidades.
Agora não sei o que acontece depois das outras, né? Boa. Perfeito. Acho que a Fá introduziu super bem ali a ideia, né? A gente tá fazendo diariamente uma... Com todas as ações que nós temos mapeadas. Deixa eu compartilhar a tela aqui com vocês. ajuda a gente direcionar o pensamento aqui e estruturar como que a gente vai conduzir as ações desse plano. Então aqui tem uma série de ações que a gente mapeou, tem mais de cinquenta.
As 50 ações que foram mapeadas aqui por infosec e também com a ajuda de vocês ao longo do incidente mesmo, boa parte das ações de resposta ao incidente já foram finalizadas. praticamente todas de resposta em silêncio já foram. E aqui a gente tem uma coluna com as ações que foram resposta e as ações que são pós.
A gente tem uma série de ações que são pós-incidente. Inclusive, Aurélio, uma delas que a gente quer... Gostaria de aproveitar e eu trago aqui como um ponto que vai ao encontro disso que você falou. futuros que a gente vai encontrar aqui. A gente trouxe ali uma troca com o Zanon sobre bloqueios de pipeline,
Já pensando em vulnerabilidades críticas e altas, a gente apresentou uma proposta de como seria. esse processo de bloqueio de pipeline, que é uma das contramedidas que a gente teria. Quando a gente fala de SAST e SCA, a gente está falando de mato alto.
a gente identificaria talvez com um pentest em si. As primeiras aqui são das frentes em azul, são de infosec. Nós concluímos a análise do ambiente de forma mais extensiva, onde a gente fez um mapeamento das APIs expostas para conhecer toda a cobertura de APIs que a gente tem hoje expostas. Isso como ação já de pós.
Embora tenha acontecido durante o incidente, elas são ações de pós e não para contenção e resposta do incidente. Mapeamento das APIs que estão expostas, criar um mapa de endpoints, de URLs que a gente tem aqui na Creditas, identificar shadow APIs. Visibilidade nossa é monitorar continuamente novos endpoints, principalmente que estão indo para fora, para a internet.
E gerar um score dessa exposição de serviços que a gente tem hoje. A gente tem um Black Box, simular na perspectiva de um atacante. delimitado ali os API docs e uma porção de serviços foram restringidos? Então o time de Product Security está fazendo alguns ethical hacking testes justamente para identificar outras vulnerabilidades. E a gente já encontrou bastante coisa. O Will depois até pode comentar.
A gente já encontrou várias outras coisas interessantes, inclusive nos endpoints. Enfim, a gente pode falar delas aqui. Mas um ponto que eu gostaria que a gente talvez tentasse sair dessa agenda, ou pelo menos que a gente continuasse assim. Essa última frente aqui é a frente cinco, que é das ações entre Infosec mais engenharias.
Tem mais de dez PRs, então talvez listar uma a uma todas aqui não faça tanto sentido. Olhando para Hardening User Types, o Reject de Anon Requests e o último ali de tráfego anônimo legítima. Imagino que tenham outras ações, talvez não no ponto de vista de IPRs em si, mas de ações macro de engenharias.
para dar visibilidade disso, do que foi feito. A gente teve outras de contenção que também pegou aqui. Enfim, posso passar cada uma delas aqui, mas acho que as principais que ficaram foram essas aqui de engenharia. Então no seu nome elas eram de resposta do incidente mesmo.
Acho que tem outras ações que a gente pode estar compartilhando. Por exemplo, na semana passada a gente fez implementação de código para resolver problema de IDOR. Eu posso reunir aqui as alterações que foram feitas e depois compartilhar pra gente deixar no registro que acho que é importante.
Talvez sobre próximos passos. Acho que já tem um plano robusto sobre sugestões do que a gente fazer. A dificuldade é mais de como viabilizar isso. Uma coisa que já ajudou é quando a gente tem visibilidade. a gente teve algo mais recente que foi feito um levantamento sobre sistemas que tinham vulnerabilidades em aberto e aí tinha um acompanhamento a ser feito.
uma visão geral assim, a área X tem 10, a outra área tem 20, a outra área tem 30? Mas eu acho que esse nível de visibilidade é bom, até quando gera de uma certa forma uma competição saudável, ninguém quer estar lá em primeiro. que seja resolvido. Acho que funciona para outros contextos.
A gente vai ter esse primeiro trabalho, depois até algo recorrente, para ter o acompanhamento, acho que isso pode ajudar.
Boa.
Eu ia comentar justamente desse tipo de fix que o Edu tava comentando, o caso do L1 do Luan, que a gente vai ter outros similares. E esse tipo de fix dificilmente é um fix de config só. Ele exige implementação e às vezes implementação complexa. Eu estou prevendo, conforme a poeira baixa, que a gente vai começar a ter algumas dificuldades de priorização desse tipo de coisa.
Então é por isso que eu quis puxar esse lado de priorização, porque muito do que aconteceu até agora foi bottom-up. Eu decidi que isso é importante, então eu vou lá e corrijo. mas eu acho que isso vai se gastar em pouco tempo. Vai nesse padrão de tentar conscientizar mesmo.
Eu acho que conscientizar a gente sempre vai ter que fazer. Mas eu acho que a gente tem que dar visibilidade, isso precisa estar bem claro. Mas eu acho que vai ter aquilo que vai ser recorrente, que a gente vai ter que lidar com elas, e a gente vai ter que ter um fluxo de atuação aí. E aí sim, vai ser por áreas, a área vai receber. A gente tem que entender como que vai funcionar esse fluxo para aquilo que é de baixo impacto, médio, que é crítico, né, enfim.
Eu acho que o ponto aqui é, para além do fluxo que a gente precisa pensar, que vai criar nossa rotina, a gente teve um incidente e a gente sabe que a gente tem mais sorte às vezes do que juízo. Então assim, a gente não tem clareza hoje do tamanho do buraco. Se vocês têm, eu gostaria de saber, mas pelo que eu conversei com alguns, nem todo mundo tem clareza do tamanho aqui do risco que a gente tem hoje. E a gente precisa saber o que tá pegando mais, o que é mais crítico, pra poder atuar.
para pelo menos minimizar o risco que a gente tem. Então a gente tem que aproveitar também o momento do que ocorreu agora, para conseguir levantar isso, dar essa clareza e conseguir atuar naquilo que mais crítico é. Porque o dia a dia a gente vai ter que conviver com ele e vai ter momentos onde vai ter que priorizar a segurança e a gente sabe que isso é do jogo. Ainda mais por questões de evolução de negócio.
Mas então na prática aqui é: sim, a gente tem que ter um mapa claro hoje do cenário, a gente tem que ter clareza de como que vai ser esse fluxo, mas a gente precisa tratar... Entender o que é mais urgente hoje para conseguir mitigar. Eu acho que esse é o ponto que eu queria reforçar.
Boaça.
Vou comentar duas coisas. Pegando o gancho do Edu... sobre transparência e pensar em níveis de profundidade em relação à transparência versus fórum? Cara, uma das prioridades para esse ano é o programa de maturidade de infosec e também o programa de resiliência.
Será que não cabe em todo Project Tech All Hands a gente abrir o score de maturidade por tribo, por exemplo, para dar visibilidade da necessidade de priorização? Dessa temática em um fórum mais amplo, pensando em aproveitar os fóruns que a gente já faz parte. Acho que exatamente qual informação a gente gostaria de levar é discutível, mas só tentando resgatar esse...
competitividade saudável, ou enfim, em algo que a gente já organiza, é mais entender a complexidade, por exemplo, do Matheus para poder... expandir isso a nível de tribe, mas me parece um quick win. Mas entrando no hall, a gente tinha conversado sobre.
A foundation poderia contribuir com o time de infosec em relação ao bloqueio de pipeline para tribo? coisas eventualmente triadas pelo time de ofensiva. Estou dando um exemplo, tá? A gente tem uma API que roda no núcleo e é exposta via API Gateway. Enfim, sem passar pela Cloudflare, sem uma série de controles de segurança que a gente tem no fluxo convencional, Kong e Cloudflare.
Cara, isso é um finding crítico porque a correção disso é relativamente simples. de bloquear uma tribo inteira. Nesse caso talvez não seja o melhor exemplo. e utilizar de mecanismo desse tipo para poder forçar priorização? O problema que a gente está discutindo aqui
Boa, Rafa. Inclusive a gente montou mais um ponto de vista de volumetria de vulnerabilidades, por críticas e altas. A gente montou esse mapa por tribe, então a gente tem hoje essa visão. e fazer um cross do que a gente tem de vulnerabilidades com aplicações mais críticas.
para a gente gerar essa competitividade. redes, diretores, etc. Pessoas vão estar expostas nesse ranking de maiores ofensores. Mas sim, acho que seria bem legal. Até na porta né Mateus, não é crítica. Acabar com a brincadeira dos amiguinhos e aí ferrou. Tem que tomar um cuidado ali mesmo.
Aí seria o mais agressivo.
Eu acho que a gente vai ter que constantemente fazer isso, apesar de que... Particularmente, eu acho que conscientização não resolve o problema, porque é subjetivo e depende da proatividade das pessoas. Eu sou muito mais a favor de a gente criar guardas-rios, claro.
Então, seja bloqueando pipeline, seja reorganizando as configurações. me parece fazer mais sentido. A parte da exposição, eu acho bastante interessante. Não sofrer tantas alterações com frequência, então a gente vai ser repetitivo, talvez a gente possa gerar um relatório mensal que a gente possa enviar talvez no próprio Technology, mesmo começando, e uma vez a cada trimestre talvez levar no All Hands.
para a gente analisar. Mas sobre a lista de vulnerabilidade, Isso me preocupa como é que a gente dá o direcionamento. Bibliotecas atualizadas, ou um regex da vida dentro do código que permitiu uma SQL Injection. E aí, dependendo da forma como a gente comunica o pessoal para resolver, o pessoal vai sair atualizando um monte de biblioteca, que é enxugar gelo muitas vezes.
Você atualiza a biblioteca, mas no dia seguinte já tem uma outra vulnerabilidade. exploráveis por pessoas não tão especialistas em vulnerabilidade, que é o caso que aconteceu aqui. Cara, todas elas foram falha de processo. Ou seja, de posição, autenticação.
Esse tipo de coisa é muito mais difícil de a gente rastrear e acompanhar. tentar priorizar com mais guard rails para moldar a forma como o time desenvolve. E aí a gente tem outros problemas, concessão de acesso a APIs de forma arbitrária. Tá aberto para todo mundo, qualquer pessoa de BP abre um ticket ali e pede um usuário e consegue acessar.
Quando não é isso, o próprio desenvolvedor consegue liberar o Consultant, o usuário que consultou no Kong, por conta própria e a gente não tem processo que restringe isso? Então, acho que a parte mais crítica para mim é esses processos e essas falhas do que falhas de bibliotecas.
Não tem uma fórmula mágica, nenhuma bala de prata. A gente não vai conseguir tomar uma ação que vai resolver tudo. Eu acho que a gente vai ter que ter linhas de trabalho aqui para conseguir cobrir isso. Rafa, só para comentar sobre a tua sugestão, tá? Eu já passei por dois cenários. O cenário onde a gente tinha uma forma de publicar isso mensalmente e compartilhar com as áreas.
Onde funcionou bem, era um incentivo positivo aos times. completa vulnerabilidade, foi positiva e a gente teve efetiva melhora dos indicadores de acompanhamento ao longo de um ano. Só que teve muito do como foi feito isso. Então é por isso que eu acho que é muito mais relacionado ao como e tá alinhado à estratégia que a gente quer seguir.
De alguma forma é importante dar essa visibilidade, mas o como é que a gente tem que combinar bem ali com os meus pares, conversar ali alinhado e a melhor estratégia.
Só sobre esse último comentário, essa aí é uma bomba atômica, a gente segura para situações extremas. Acho que é o tipo de coisa para ter no arsenal, mas não a primeira. Eh...
Eu ia comentar sobre o ponto do Aurélio, que eu concordo. Eu acho que a gente precisa de bloqueio na pipeline, a gente precisa de SAST, a gente precisa de SCA. Mas isso, eu acho que as coisas mais críticas que a gente vem encontrar não são daí. São coisas de lógica de negócio, são coisas de...
relacionadas a autorização de APIs, relacionadas a... Mesmo o AI-Driven Detection do Semgrep tem dificuldade de encontrar. Eu acho que a gente vai encontrar, seja no modelo de pentest automatizado que a gente tá indo agora, seja com pentest externo, seja com engajamento...
Só que hoje a gente não tem um processo. Encontrar um jeito de fazer isso.

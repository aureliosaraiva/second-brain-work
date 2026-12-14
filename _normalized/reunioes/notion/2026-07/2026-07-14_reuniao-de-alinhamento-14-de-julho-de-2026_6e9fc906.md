---
title: Reunião de Alinhamento - 14 de Julho de 2026 ‣
date: 2026-07-14
datetime_madrid: "2026-07-14 14:01"
datetime_brt: "2026-07-14 09:01"
source: notion-meeting-notes
notion_page_id: 39ded3be185b801cb868eebe6e9fc906
notion_url: "https://app.notion.com/p/39ded3be185b801cb868eebe6e9fc906"
series: Alinhamento Semanal
type: Alinhamento
language: PT
topics: [Arquitetura, People & Times, IA & Agentes, MCP]
people: [Thiago]
has_summary: true
has_transcript: true
transcript_words: 4846
raw: _raw/reunioes/2026-07-14_reuniao-de-alinhamento-14-de-julho-de-2026/notion-6e9fc906.md
raw_id: reu-2026-07-14-reuniao-de-alinhamento-14-de-julho-de-20
---

# Reunião de Alinhamento - 14 de Julho de 2026 ‣

## Resumo

### Tarefas
- [ ] Revisitar exercício de visão para incorporar discurso do segundo semestre
- [ ] Fazer spike de tradução do Home Fim de Laravel para Spring para viabilizar movimentação de Eron
- [ ] Resolver adequações dos repositórios de Home Fim (catálogo info, code owners, templates) antes de possíveis incidentes
- [ ] Criar plano de migração para eliminar aplicações PHP (marcar como depreciadas, estratégia de transição)
- [ ] Finalizar movimentação de André para olhar Autos Home e México junto com Toca
- [ ] Thiago voltar a atuar como dev (spec) em contexto de Home
- [ ] Avaliar se Renan consegue absorver escopo adicional de major intruders e coordenação de componentes
- [ ] Encontrar PM e EL para Customer Journey Tools ou consolidar liderança com Tati e Renan
### Progresso
**Modernização de Arquitetura e First Principles**
- Trabalho de catalogação do ecossistema em andamento para ter visibilidade completa de domínios, sistemas e aplicações depreciadas
- Visão atualizada com dois olhares: estrutura para fase de transição da modernização e estrutura pós-modernização
- Mudanças na estrutura: Kido saindo (vai para time da Nalu), Malvar foi para EA Factory
- Justificativa para manter time: necessidade de alocar pelo menos 3 pessoas para olhar para a Home
**Cataleó e Automação (Self-healing)**
- Maior envolvimento nas decisões de Cataleó após conversa com Igor
- Iniciativa de self-healing: automação para N1 e N2, reagir a eventos do Datadog
- Discussão com Igor sobre primeiro passo usando tickets abertos para identificar ações simples (restart de serviços)
- Proposta de maior aplicação de IA no contexto de Cataleó para motivar equipe
**IA e Automação de Código**
- Desenvolvimento de agente 100% autônomo rodando via GitHub Action para abrir múltiplos PRs em paralelo
- Trabalho em aceleração de refactor de aplicações, criação de MCPs em massa
- Pesquisa paralela e autônoma, com apresentação posterior dos resultados
**MCP e Catálogo**
- MCP do Backstage liberado na semana passada - permite consultar catálogo de aplicações
- Discussão sobre necessidade de catálogo organizacional de MCPs da empresa
- Duas vertentes: catálogo organizacional e MCPs disponíveis para uso direto
**Home Fim e PHP**
- Home Fim está em Laravel/PHP com apenas uma pessoa (Eron) atuando
- Pressão para movimentar Eron de Cataleó
- Ideia de tradução de Laravel para Spring usando IA para resolver dependência de stack específica
- Bloqueio de nova aplicação PHP há 1 mês e meio
- Repositórios de Home Fim migraram para org Creditas, ganhando automaticamente integrações e travas de qualidade
**Reestruturação de Times**
- André com pouco escopo após fechamento de Persons & Assets
- Proposta: André para Autos Home e México com Toca como EL
- Thiago voltando a ser dev
- Consolidação de liderança entre Customer Journey Tools e outro contexto (Tati e Renan)
**Decisões Rápidas**
- Nova regra: resolver questões entre times em no máximo 48 horas (24h para dar visibilidade, 24h para decidir)
- Se não houver decisão, implementar solução paliativa até o outro time absorver
- Exemplo: débitos veiculares - chamar direto mesmo com custo maior, depois otimizar
### Bloqueios
**Gargalos de Pessoas e Conhecimento**
- Eron é única pessoa atuando em Home Fim (Laravel/PHP), criando dependência crítica
- Pressão para reduzir Cataleó vs necessidade de manter capacidade para novas iniciativas
**Alinhamento e Comunicação**
- Sentimento de exclusão de decisões maiores de Cataleó
- Igor nem sempre segue regra de envolver ambos os lados (produto e engenharia) em discussões
- Necessidade de melhor coordenação quando Igor está envolvido
**Legado e Dívida Técnica**
- Sistemas legados consumindo esforço desnecessário
- Falta de clareza sobre onde colocar e onde tirar esforço no ecossistema
- Questão do PHP precisa de plano de migração estratégico
**Autosserviço vs Back-office**
- Limite do autosserviço atingido - áreas cinzentas que Creditas nunca automatizou
- Necessidade de trabalhar com back-office organizado e rastreado até conseguir automatizar com IA/agentes
- Consenso recente sobre necessidade de atuar em back-office (mudança cultural importante)

## Transcrição

O que você conta que tem rolado desde o nosso último papo?
Três frentes aí, né? Estou vendo a questão de organização do ecossistema, visibilidade completa do nosso catálogo.
Se eu tô querendo uma DR lá, né, tô com a DR quase pronta ali já, e aí a ideia é fazer o...
catalogar todos o ecossistema, o domínio, o sistema, o que que está depreciado, o que não está depreciado para a gente ter visibilidade do onde que a gente deveria... é visibilidade onde quem deveria colocar esforço e onde a gente deveria tirar esforço isso é importante inclusive o cataleó que eu vejo que a gente hoje tá aqui na
É que nem barata a barata tonta, sabe, em todo canto da crítica, em Catteliot, e vários componentes. E parece que tudo é importante, mas na verdade não é importante. A gente tá lidando com sistemas que deveriam ser legados e talvez eu não deveria estar me esforçando pra fazer alguma coisa.
coisas que estão gerando transtorno no dia-a-dia, né? É, Cateleó, eu acho que... Eu confesso que eu estava mais distante, eu reclamei disso para o Igor até. Falei, pô, Igor, eu estou me sentindo excluído das decisões maiores aqui de... de Catéliópolis, no centro que eu estou participando e tal e estou me envolvendo um pouco mais, especialmente depois da última revisão lá de...
de visão, e até eu ia perguntar para você se você chegou a fazer uma alguma reflexão lá, revisitou o exercício de visão da... recentemente. Podia dar uma passada por ele aqui, estava olhando...
E aí eu até nesse exercício de visão eu coloquei um pouquinho mais, eu explicitei no meu, eu explicitei algumas coisas, eu achei que ele continua válido, o seu continua válido também tá, eu tava olhando aqui.
E acho que sim, tipo, você tá atuando bastante, e... Três frentes, né? Modernização de arquitetura, IA e Cataleó, que é o que você tinha colocado. Então, acho que... ele ainda tá válido em essência, de repente vale dar uma revisitada nele como eu acabei fazendo, eu também achei, o meu tá válido porque os grandes temas são os mesmos
Mas eu dei uma revisitada porque a gente tinha a questão do First Principles que surgiu depois dessa discussão de visão. Aí eu incorporei algumas coisas. Eu falei assim, desenhar uma estrutura... Eu coloquei desenhar duas estruturas. Uma estrutura para essa fase de transição da modernização de arquitetura.
e uma estrutura pós-modernização porque são dois momentos e vão ser duas necessidades diferentes e até para tentar justificar um pouco mais e ter ali um racional Porque a gente não pode sair tirando gente dessa frente de nova arquitetura. Eu já deveria ter tirado pela régua que eles estão...
PPMI, PIPOLO estava seguindo, eu deveria ter tirado três engenheiros da estrutura de modernização. Eu estou tirando um. Porque a performance, a adesão ao novo jeito de trabalhar e a não estava muito boa. É uma pena, porque o Kido, ele estava... Ele é uma pessoa com bastante contexto de creditas e tudo mais, né? Então aí, acho que a Nalu vai levar ele pra lá. Então saiu uma pessoa da estrutura.
Eu ia colocar o Malvar na estrutura de Core Components, mas ele decidiu ir pra EA Factory. Então, assim, essas são as mudanças que eu tenho até agora, e eu queria segurar e a minha maior justificativa vai ser, porque eu quero, o quanto antes... alocar pelo menos um time de três pessoas para olhar para a home então não posso também reduzir demais senão a gente não consegue nem destacar uma ou duas pessoas para começar a olhar para a home
aprofundadamente junto com o produto, então eu tô dentro dessa visão eu mudei na minha, coloquei assim, eu vou fazer o First Principles e com dois olhares, um olhar do do que a gente precisa para chegar até a modernização e aí toda correria que a gente está agora aprontando ali para o segundo semestre de...
autos e tudo mais e outra aposta uma vez que a gente já tá com os sistemas mais com mais racionalizados menos serviços mais automação a gente vai ter outro tipo de atuação e aí é esse que eu quero desenhar. Eu acho que essa vale uma... refrescada ali, para ver se... para incorporar um pouco do discurso desse segundo semestre. Essas foram as minhas, né? Colocar ali mais intencionalidade.
na atuação em KTLEO, principalmente naquela iniciativa, naquela aposta de self-healing, da gente ter inicialmente alguma automação para N1 e N2, fazerem alguns serviços básicos que recaem para... para os engenheiros e, idealmente, a gente ter alguma coisa que reagisse a eventos do Datadog, sei lá, alguma coisa assim que...
Eu vi um pessoal, acho que da Cicobi, não me lembro agora, num evento que eu fui. Os caras estavam fazendo isso, eles estavam pegando amostras do Datadog. e jogando para uma análise de LLM, e aí eles estavam vendo alguns padrões interessantes que eles estavam conseguindo antecipar a coisa, aí é legal, seria um próximo passo bacana para a gente fazer aqui.
Discutindo com o Igor, ele falou que talvez o primeiro passo fosse a gente já usar menos automação direta desse jeito, mas já usar os tickets que são abertos e a gente ter alguma coisa... a partir dos tickets para identificar quando, sei lá, uma ação mais simples, seja um restart de um serviço, alguma coisa assim, para a gente já tentar plugar. É, pode ser um primeiro passo. A gente está discutindo isso.
Eu me propus a estar mais envolvido também na aplicação de IA dentro desse contexto de Catelio. Até para motivar um pouco as pessoas que estão lá, porque acho que se a gente ficar muito na... Nesse negócio de apagar incêndio e ficar olhando pra legado, sai todo mundo de lá, né? Ninguém vai querer ficar. Aí, cara, não tem motivação.
Peraí, só está em 5 horas, peraí.
A campainha tava tocando lá e minha esposa não podia atender, eu tive que fazer uma... A gente tá fazendo uma mini-reforma aqui em casa, tipo... Mexemos em umas coisas que precisávamos fazer na área de serviço e agora a gente tá pintando o apartamento porque vamos cortar um monte de coisa e vai fazer um monte de poeira. Depois a gente pinta, né?
E aí, assim, tipo, o apartamento é pequeno, parecia uma coisa simples, mas, pô, te dava um trabalhão mexer em tudo, tirar os móveis de lugar.
É complicado, né? Então, a gente tá passando por essa, por esse momento aqui, tá quase pronta. O duro é que, assim, aqui em São Paulo a... serviços em geral tão bem complicados a gente para poder fazer o negócio que a gente estava fazendo na área de serviço até achar um pedreiro com disponibilidade para fazer foi assim
sem brincadeira, meses, nunca dava certo com ninguém começar. E aí a gente teve que refazer uma pia, um negócio de mármore, né? Aí assim, até os caras virem retirar o negócio de mármore pra ir o pedreiro, também o pessoal do mármore... assim, deu o cano na gente várias vezes. E aí, a hora que o professor do mármore veio e retirou, né, quebrou, que tinha que quebrar, tirou as medidas para fazer um novo.
aí a gente não conseguia começar com um pedreiro e aí foi e agora que a gente já terminou com o pedreiro, já fazendo a pintura, o pessoal do mármore ainda não voltou pra instalar a pia, então a gente tá, sei lá, um mês sem pia na área de serpentes É uma zona. Vai ter que cortar a parede? Vai ter que fixar uma parede? Não, já... Tá tudo certo. É só porque como o nosso... A nossa área de serviço, ela...
Os caras fizeram um negócio meio esquisito, assim, em vez de fazer um... Tinha uma tomada na parede, e aí pra colocar a pia... numa linha reta, ela ficava na altura da tomada, então os caras fizeram um negócio assim, em cima da máquina de lavar ficou um negócio estranho, um recorte de mármore
E a gente, nessa reforma, a gente falou, vamos mudar, vamos colocar duas tomadas na mesma linha, liberar o espaço ali que ficava esse mármore e colocar uma grande... pedra só, né? Uma amezona. E aí, agora, precisa vir e instalar essa amezona. Enquanto isso, a gente tá sem máquina de lavar, sem máquina de secar.
sem pia na área de serviço, a gente tá indo lavar a roupa num lave-seca 24 horas que tem no posto de gasolina aqui do lado. É, tá uma bagunça.
E, assim, achar fornecedor é sempre um trabalho. É. A Vodafone ainda é mais fácil do que aqui na Espanha. Aqui na Espanha é muito mais... É mesmo? Cara, o serviço aqui é muito ruim.
E assim, e aí assim todo tipo de coisa acontece né, minha esposa tá se trocando, tá usando lá o quarto e a porta do quarto tá fechada, aí o gato fica miando na porta, quer entrar. E, cara, é um caos, assim, tá? Tive que ir buscar o gatinho, não sei se você reparou. É, eu vi ele.
É, mas então é isso, a gente estava falando da visão, acho que vale a gente dar uma revisitada, me parece que a gente está em linha ainda com a visão, que acho que é um dos três pilares principais de a gente reduzir custos de infraestrutura. Esse trabalho que você está fazendo de mapeamento é importante também para o design de First Principles, que você compartilhou comigo, o que você estava fazendo.
Muito bom, eu vou acompanhar e vou linkar aquilo no meu upload lá pra ele também usar aquele trabalho. Aliás, usar principalmente uma referência ali ao que você está fazendo junto da análise que ele já tinha feito do GitHub, que era bem superficial, né? Ele pegou ali e por palavras-chave ele foi atribuindo o que ele achou.
Ou, se tinha alguma referência, ele foi atribuindo aos times, aos domínios, da jeito mais trivial e automático possível, né?
no catálogo, né? E aí, se você quiser, você consegue consultar via MCP, tá? No próprio catálogo. Eu liberei na semana passada, cara, o MCP. do Backstation, né, do Crater Dev, então dá pra consultar no, dá pra consultar no MCP, como MCP, dá pra consultar o catálogo inteiro, né, das aplicações.
como Descrição, Repo, Cripcidade... Isso é uma nova do próprio Backstage ou você implementou alguma coisa na frente ali? Não, eu usei a implementação do próprio Backstage. Coloquei um plugin lá que já existia na comunidade e implementei e está disponível.
Bacana, aí falando em catálogo, né? Eu só não sei como libera ele no Cloud Code, no Quark ainda, né? No Cloud Code funciona, né? No Cloud Quark... Não me aventurei ainda. Pois é, como é que a gente referencia isso e já que está falando de catálogo, a gente em algum momento precisa ter um catálogo dos MCPs existentes na empresa também.
É, vai ter que ser no Backstage também, né? O próprio Backstage... O primeiro MCP você tem que estar em algum lugar, né? Porque, assim, se a descoberta dos MCPs está no próprio Backstage, o MCP do Backstage tem que estar publicado, né?
São duas vertentes de catálogo de MCP, uma é catálogo organizacional, que a gente precisa ter acesso a uma plataforma e ter visibilidade de tudo. de forma fácil de pesquisar. Outra é pesquisar os MCPs disponíveis para uso diretamente no meu Washington. Isso aí está no Like LLM.
Teoricamente, lá, todos os MCPs a gente está cadastrando em Simultlight e no LDM, então deveria ser tudo pesquisado. Só que ali é técnico, ou seja, não é algo que eu consiga gerar um catálogo de MCPs da empresa. Uhum. Tipo...
Tipo, ah, me retorna todos os MCPs da área de Finance. O Light LLM não vai fazer isso.
né? Pois é, é uma coisa, uma coisa é essa listagem, outra coisa é você ter assim, tipo, os MCPs, o acesso aos MCPs mesmos e pra implementação. São as duas coisas que a gente tem que ter.
mas e como é que tá sendo a sua eu vejo você não veja né eu eu sinto pelas você muito envolvido no No... com o coding lá de AI, né? É... Como é que você tá atuando? Você tá participando de... da iniciativa lá com o time junto do André.
Eu vou no lugar do Sony lá. Daniel, é?
é que assim, eu entrei em algumas discussões ali junto com o pessoal, mas no geral eu não estou tão envolvido ali eu estou tocando coisas aqui que são paralelas ali que eu estou usando IA para, por exemplo, acelerar a refactor de aplicação, como é que eu disponibilizo isso, como é que eu queria o agente especializado para criar MCP em massa, não acreditas?
como é que eu crio processos um pouco mais autônomos de IPRs, por exemplo, eu estou tendo um gargalo que eu não consigo entrar em vários repositórios ao mesmo tempo. e ficar abrindo PR lá pra fazer coisa aí agora eu tô trabalhando no modelo onde eu tô...
fazendo os testes com um agente 100% autônomo, rodando via GitHub Action e tudo mais, né? Então, teoricamente, eu conseguiria abrir, fazer um script, né? acessar vários repositórios, criar sei lá, 100 ishos automaticamente e de madrugada rodar tudo em paralelo
e abrir 100 PRs de uma vez só no meio da madrugada, né? Claro, eu ainda tenho que revisar ainda, né? Mas já me corta um caminho gigantesco, então eu tô fazendo alguns testes relacionados a isso. mas que eu consigo automatizar, porque tem vários repositórios pra fazer ação e não dá pra entrar em todos eles, né? Então, o que eu tô usando aqui vai acabar servindo como um base também.
para ir afetando a parte de developer, né, de coach, é como a gente de A mesmo, né? A gente de A ou B. Na verdade, o que você está fazendo, então, é conduzindo a sua pesquisa, a sua própria pesquisa de acordo com o que você está precisando e, eventualmente, você está apresentando lá, não é uma coisa que...
Você tá trabalhando de maneira coordenada com a gente. Não, não, eu tô aqui...
conversa com ele, por exemplo, ah, o que vocês acham disso aqui, pode seguir, tem alguma coisa do lado de vocês que a gente pode juntar? Não, cara. Falei. eu vou seguir do meu lado aqui com autonomia e eu falo para vocês o que eu fiz depois e isso de que você está falando de reescrita de código e etc é uma coisa que estava no meu radar por uma
Por um incômodo que a gente até hoje não atacou aqui na Acreditas, que é o fato de Home Fim estar escrito em laravel lá. E só tem uma pessoa hoje atuando naquele contexto. E aí, nessa pressão de Cataleó, Cataleó, Cataleó, vamos reduzir Cataleó, vamos jogar as pessoas de lá pra cá, de cá pra lá, faz tempo que eu tô sendo pressionado pelo Igor pra me movimentar o Eron.
E o Heron é a única pessoa que atua hoje em Homem-Fim. Eu tava pensando em pegar e falar assim, cara, tem uma... O Laravel é uma coisa, MVC com ARM, aquele padrãozinho que a gente tem. O Spring tem tudo isso, não deve ser impossível a gente fazer uma, destacar a interface do Laravel, fazer uma aplicação...
uma aplicação React, e pegar e tentar fazer uma tradução, entre aspas, do back-end de Laravel para Spring, por exemplo, e aí fazer cópia em Spring. isso e matar aquele, eu estou tentando vender isso como uma, seja como parte do catelio que a gente precisa ter para poder resolver e diminuir
Porque aí, qualquer pessoa poderia atuar em cima dessa esteque, não precisaria ter conhecimento específico. A gente mataria um problema da nossa arquitetura, que é... Frequentemente a gente precisa fazer atualizações lá e precisa subir coisas novas em Laravel, a gente não quer isso.
A aprovação do código-envio nos projetos, não tinha template de pull request, todos os packs não estavam sendo mapeados no pull request online, não teve visibilidade de qualquer outro push do time, olhando nas métricas, visibilidade de IA também, a gente também não tinha, cara, a gente estava 100% cego com relação a tudo que acontecia em Roblox.
Eu não sei, eu... é só Home Fim ou Home em geral? Só Home Fim? Só Home Fim, porque eu optava na... na...
é o que estava na org antiga lá ainda da Gorillaz então a gente não tinha... por conta disso a gente não tinha as integrações todas que a gente já tem na org da Creditas isso foi ganho automaticamente quando a gente migrou? sim, foi automaticamente automaticamente todos os repositórios passaram a estar dentro do reinforcement da credita, ou seja, se eles não adequarem, eles não conseguem mergulhar.
Então, agora vai ser obrigado, eles são obrigados a corrigir os repositórios, né, colocando o catálogo info, colocando o code.al, colocando o template correto, né. para poder conseguir fazer um merge e um patch senão a gente não consegue mais editar nenhum fixe de produção hum, tá, eu não tenho visibilidade dessa... mas bom, eu acho que é... e o objetivo deles tá, assim, eu falei, ó...
Preciso que vocês resolvam os negócios do repositório, cara, antes, né, que, por exemplo, se rolar um incidente dentre vocês aí, vocês não vão conseguir resolver o incidente enquanto não resolver as travas do repositório. Se não vou conseguir, então deixa bem claro aí na reunião com o Igor, que eles precisar vão resolver esses pontos aí, tá? Bom, quando você for fazer uma coisa dessa também, me puxa, principalmente quando o Igor estiver envolvido.
A regra de Rulof Thunberg, assim, quando o Igor estiver envolvido, ele é meu pai, eu deveria estar envolvido também do ponto de vista de engenharia. ia participar, tá? Eu chamei o Tiago e o pessoal e aí o pessoal incluiu o Igor, tá? Aí o Igor apareceu numa reunião junto.
Então, assim, deveria estar o Toca e eu também, o Toca, né, que é o gestor do Thiago. Mas, beleza, apareceu o Igor lá, foi parte da minha reclamação pra ele, que eu tava me sentindo excluído das discussões de... E ele também não segue muito essa regra, de onde eu estou envolvido eu deveria envolver o Maçã também, ou pelo menos nos assuntos que não são exclusivos de produtos. É uma dificuldade que eu tenho desde praticamente sempre que eu tenho trabalhado com ele, mas, enfim, a gente, as informações fluem e a gente chega na...
a gente chega lá. Então, eu vou, eu vou tentar puxar, tentar justificar essa, um spike de tentar fazer a tradução do, do que existe lá pra... para o Thiago, para os outros devs, para o Igor ali, cara, que nenhuma nova aplicação em PHP, a gente ia aprovar a liberação para a produção.
Porque a gente teve uma tentativa de subir uma aplicação faz um mês e meio e eu barrei a aplicação porque era uma nova aplicação para PHP. E assim, não foi pra frente. Eles tiveram que resolver de outra forma, tá? E aí eu fiz uma... porque assim, ah não, mas o acordo que a gente tinha com o Rodrigo Filho na época é que a gente seguiria com o PHP. Eu falei, cara, o acordo que a gente tinha com o Rodrigo Filho foi há muito tempo atrás.
Esse é o novo acordo. O novo acordo agora é Kotlin e... E assim, não vai ter mais nada PHP. O que tem aqui dentro em PHP... vai ser tudo marcado como depreciado, ou seja, é só manutenção basicamente e a gente precisa de um plano de imigração para a cópia.
Eu falei isso na reunião com o Igor, com o Thiago ali, o pessoal, que a gente precisava de um plano de imigração, tá? Eu falei para ele, não é que eu preciso de um plano para ser executado no quarta seguinte, mas eu preciso de uma estratégia de como é que a gente vai matar o legado do PHP aqui dentro.
Eu tava pensando em fazer um plano e um spike de execução e dedicar o E.R.O.M. 100% a isso. É... Isso pode ser.
Porque, fala assim, ah, beleza, quer tirar o Eron da estrutura, quer fazer, quer reduzir o KTLO porque precisa bater número? Então resolve essa questão aqui, vamos resolver essa questão. o quanto antes. Se tem uma aposta que a gente poderia fazer, seria uma restrita com o IAPO. E eu acho que, cara, não é possível que seja algo tão complicado assim...
que não consiga ser quase que traduzido de A para B, com dois frameworks tão conceitualmente parecidos. Então eu acho que vale esse esforço, eu vou puxar isso com eles lá.
E só para você saber uma coisa que a gente está desenhando aqui, mas ainda é uma possibilidade sem uma... Tem uma data de execução ainda por um último detalhe, muito provavelmente, eu até estava sondando se o Renan sentiria que ele conseguiria dar conta de mais um escopo, de botar ele pra olhar pra...
para os major intrusos também, e para a gente ter ali uma coordenação em cima do que a gente precisa implementar dos componentes etc. E o que a gente precisa fazer em que o Superjornal é teu uso para poder habilitar esses componentes e as pessoas a gerenciá-lo, a gerenciá-los, tipo o comercial que eu trabalho aqui.
O que eu estava pensando em fazer para viabilizar isso? O André, ele está com pouco escopo, principalmente depois que a gente fechou o time de Persons & Assets. Eu tô pensando em colocar o André pra olhar pra Autos Home e o México, e aí ele fica lá com o Toca.
E aí a gente precisaria achar um PM, que não tem hoje em Customer Journey Tools, e um EL. A minha ideia seria a gente juntar esses contextos embaixo das mesmas pessoas. Então, de repente, sei lá, o... a Tati e o Renan olharem para isso também de maneira coordenada esses dois assuntos porque eles estão juntos.
e aí e aí a gente juntaria tudo e aí assim a o capacite dessas dois times a gente meio que é Com os mesmos líderes, a gente faria muito com mais facilidade. Falaram, não, agora eu preciso de mais esforço para os meus journey tools. Fulano, fulano, fulano, vocês vão focar nessas coisas aqui.
tem muito mais mobilidade dentro desses contextos se a liderança é a mesma é uma coisa que eu tô pensando em fazer e aí uma das coisas que... Que eu mencionei, né? Que eu tava pensando em colocar o André lá pra olhar pra home e tudo mais Fala pra ele ir o Thiago Com o Thiago a gente tá conversando pra ele voltar a ser dev
é o que você teve o papo lá ele ele já ele continuou atuando como deve em vários contextos ali porque quebrando os galhos não sei o que Ele não achou ruim e provavelmente a gente vai transformar ele em dev de novo, ele vira ali um spec, ali dentro desse espaço ali de home.
E o André seria o EL e a gente faria esses movimentos. Preciso só terminar de combinar com a... com a Gabi aqui, e aí a gente provavelmente teria mais paralelismo entre esses tópicos. E outra coisa que eu tava falando pro Renan ontem, né, ele tava dizendo que tá sentindo falta de decisões rápidas quando as coisas envolvem outros times e a gente cai naquela do...
Ah, não. Semana que vem vamos ter uma reunião pra fazer, tal coisa. Eu falei o seguinte pra ele, coloquei uma outra rule of thumb lá. Vamos resolver essas coisas em, no máximo, 48 horas. Primeiras 24 para a gente dar visibilidade do assunto para as lideranças, então você fala para mim, você comenta com todo mundo, com o Ronaldo. Se você ver que alguma coisa vai ficar patinando entre dois times...
Aí a gente chama as pessoas do outro lado e a gente já tenta tomar uma decisão em até dois dias Tipo, um pra se organizar, o outro pra tomar decisão Se a gente não tiver uma decisão, o caminho vai ser a gente implementar uma solução paliativa até que o outro time consiga absorver. Então eu tô pensando muito nisso por conta de motores ali e coisas como a...
A discussão que a gente estava tendo de débitos veiculares pelo CRIVU ou chamando direto, porque se a gente chamar direto a gente vai ter mais custo, porque vai ter uma chamada de API durante... e depois outra pela política, eu falei, bom, paciência, a gente vai ter, mas a gente implementa, tira isso do caminho, vocês colocam isso no backlog e absorvem o backlog disso conforme vocês forem, mas a gente não para.
Eu estou colocando essa premissa também, começando a combinar com as pessoas para a gente evitar esses cenários de semana que vem, vamos discutir isso.
Ela tem que entrar em modo de fatura, não é? Beleza. Então, é... Vamos nesse humor aí para as decisões técnicas também, principalmente quando envolver... dois times, a gente fala, a gente não pode parar, eu vou fazer de uma maneira que fique fácil para migrar para você depois, mas eu vou fazer. É isso que a gente tem que, para não ficar parado nessas...
Depois de duas semanas a gente tem uma decisão e aí vai mandar o negócio lá pro Transúnio e vai levar mais uma ou duas semanas. Não dá, não rola mais. Porque eu tô alinhando com todo mundo ali. Vou chamar principalmente o André pra ter um... O Valerio Vices. Pra ter um papo sobre isso. Acho que ele apareceu.
Ele pareceu bem aberto no último papo que eu tive com ele.
é como fonte de dados e não como decisão agora sim agora só tem alguma coisa que envolve decisão A gente não deveria escrever do código, a gente deveria estar no crivo e isso, tá? Agora, tem uma vertente que a gente está tentando usar drives diretamente de componente.
só que às vezes eu tenho que envolver a Transúnio para fazer os drives só que a gente não precisava disso aí antes antes a gente coletava os dados e mandava é então é, se eu preciso de drive eu posso mandar os dados e... E ele tomar a decisão e ter o bom resultado, né? Eu não preciso do drive, né? Então, nisso a gente consegue agilizar, sabe?
E aí depois a gente volta e modifica essa política a hora que tiver o drive da política funcionando, né? Boa. É, mas é, a gente tem que achar o caminho de menor resistência, cara, porque, assim... Eu odeio o que eu vou te dizer, mas nem sempre fazer do jeito certo, de cara, é o melhor caminho. Eu concordo.
e eu venho falando assim, cara, a gente precisa de alguma alternativa, né, assim, a alternativa é, a gente falou desde o começo, ah, a gente quer autosserviço em todo, ah, sim, a gente quer autosserviço em todo. Mas a gente chegou no ponto do autosserviço, tudo que a gente conseguiu automatizar, a gente botou para automatizar. Daqui em diante, existe muitas outras cinzentas que a Crista nunca mexeu em termos de automatização.
E significa que tem que ter muita experimentação, tem que ter muita descoberta, às vezes eu não vou conseguir. Então se eu tentar forçar que seja autosserviço, eu não vou sair do lugar. Muita gente só tem que organizar. Como é que eu faço isso ser uma tarefa de back-office de forma organizada, rastreada, que eu consiga otimizar no futuro?
É, pois é. Mas acho que a gente não tem como escapar de... E fico feliz que a gente pelo menos chegou a essa conclusão. Porque até um tempo atrás isso não era um consenso de todo mundo, que a gente precisava trabalhar, principalmente do Sérgio. que a gente precisava trabalhar em back-office.
Agora, tanto em seguros quanto aqui, a gente está, na verdade, agora atuando em back-office para viabilizar a nova arquitetura e depois a gente mata o back-office com automação que a gente ainda não conhece. e agentes e tudo mais. Mas é isso, a gente já estourou o tempo aqui, cara, bom falar contigo, vamos seguir assim, dá uma dá uma refletida só se tem alguma coisa que vale é...
mudar um pouquinho ali a grafia, não, a escrita, a redação ali dos tópicos mas dando uma olhada ali, eu achei que estava bem viva ainda
Sim, sim.
Sim. Sim, estou em casa.
Perfeito, graças.
É, ele não está chamando.
Sim, aí dois portas aí abaixo, uma escaleira 3, uma escaleira 1 e 2.
Bolsa 1, 1, 1, 2 e campainha.
Pessoal da Aquacento são um bem burro.
Já minha cidadezinha chama Santa Mariana.

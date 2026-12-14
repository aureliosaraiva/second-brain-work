---
title: Aurelio / Eduardo
date: 2026-08-18
datetime_madrid: "2026-08-18 14:32"
datetime_brt: "2026-08-18 09:32"
source: notion-meeting-notes
notion_page_id: 3c0ed3be185b81a594ebc1cf29aab478
notion_url: "https://app.notion.com/p/3c0ed3be185b81a594ebc1cf29aab478"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4541
raw: _raw/reunioes/2026-08-18_aurelio-eduardo/notion-29aab478.md
raw_id: reu-2026-08-18-aurelio-eduardo
---

# Aurelio / Eduardo

## Resumo

### Tarefas
- [ ] Enviar direct no Slack confirmando que o entendimento sobre orquestrador está correto
- [ ] Preparar proposta de estrutura de times para 2027, incluindo time de accounts
- [ ] Recuperar material anterior sobre accounts preparado por Nalu (de um ano e meio atrás)
- [ ] Compartilhar rascunho da proposta com Zanon
- [ ] Lançar conversa no grupo de tecnologia sobre migrar do Jira para GitHub Projects para avaliar reação do PPM
- [ ] Formular proposta ideal de accounts team com ajuda de Zanon
- [ ] Dar acesso ao GitHub para Maçuco para aprender sobre agente autônomo
### Progresso
**Nova Arquitetura e Conversão**
- Projeto está batendo metas de dois meses atrás
- Nova plataforma: taxa de conversão de 2% vs 6% da plataforma antiga para perfis comparáveis
- Autosserviço na nova plataforma já é 3x mais eficiente que a plataforma antiga
- Funcionalidade comercial em desenvolvimento para atingir paridade de features com plataforma antiga
- Decker implementou primeira versão de agente tratando leads no topo do funil (escolha de oferta)
**Orquestrador e Segmentação de Clientes**
- Time está analisando taxas de conversão por diferentes canais de parcerias
- Alguns públicos podem não valer a pena levar para autosserviço
- Solução proposta: marcação nos leads para tratamento diferenciado (carterização automática, desligar IA)
- Orquestrador não precisa mudanças significativas - ajustes são no back-office
- Lucas quer direcionar certos grupos para outbound sales ao invés de inbound
**Seguros**
- Atingiu mesmo patamar de autosserviço da plataforma antiga
- Construindo funcionalidades de edição de proposta e cálculo no portal de operações
- Migração de portfólio e documentos em andamento
- Cotando migração com fornecedor externo, mas há discussão sobre usar IA
**Ferramentas e Processos**
- Second brain com Obsidian está funcionando bem, indexando reuniões e tarefas
- Discussão sobre migrar do Jira para GitHub Projects
### Bloqueios
**Recursos de Seguros**
- Time de arquitetura de seguros perdeu uma pessoa
- Pessoal quer levar mais uma pessoa da Compasso para IA Factory
- Time de uma pessoa só é insustentável
- Manter sanidade com "faz tudo com IA" ainda não é viável
**Estrutura de Times**
- Serviços mesclados entre cliente final e cliente interno usando mesmas bases
- Serviço Auth gerencia 5 tipos diferentes de usuários - se cair, derruba 100% da empresa
- Ainda há muita "bola dividida" de responsabilidades sobre usuários
- Necessidade de separar contexto de cliente do contexo de consultor
- Aplicações novas já estão sendo desenvolvidas com segregação, mas legado precisa ser atacado
**Conversão e Cobertura**
- Fluxo atual descarta cliente por qualquer problema (fallback excessivo)
- Alguns edge cases muito específicos podem não valer investimento
- Meta de 40-50% de cobertura já seria grande vitória
- Esperantini precisa mapear quais públicos realmente valem investimento

## Transcrição

Bom dia, é mal mudar de novo aqui, eu tô me voltando para minha rotina de corridas. E tá sendo mais difícil do que eu imaginava, aí eu cheguei um pouquinho mais tarde do que esperava aqui em casa, hein? Tranquilo, pra mim foi bom. Bom. Pra mim foi bom aqui. Com a Sophie aqui, um pouquinho mais tarde aqui com o meu toque no Brasil é melhor.
sim aí eu também vi que a gente tinha um bloco eu e você a gente tinha nosso papo depois um bloco vazio depois outras coisas lá vamos deixar os blocos vazios mais juntos possíveis né vezes tem um monte de fragmentação, aí ajuda todo mundo a mudei-lo. Sei, sei, com certeza. Então, e aí, como é que estão as coisas? Tá lá ainda as voltas com as APIs lá da...
Putz, do... do... do fundo, lá? Do... a canastra? Canastra, isso. Ah, não, nem tô, mas... Tão por dentro de... Me envolvendo tanto nessa parte da canastra aí. Agora eu tô acompanhando só a solução que o time vai desenvolvendo, mas quem tá à frente já é o time de Danalu já. Ah, muito bom. É, o que eu tô agora acompanhando é só a parte de...
Vamos ver a solução final, né? A arquitetura, o que o pessoal vai desenhar.
aí é que sobre é sobre o nosso projeto aqui da nova arquitetura a gente tá fechando o material lá o material vem com uma notícia ruim de que a gente ainda sei lá a gente tá agora batendo as metas de dois meses atrás né que a gente se colocou, mas vem com a notícia boa de que dentro do que a gente já tá...
pegando pra gente, a gente tá atendendo uma parcela considerável e a gente espera agora com a funcionalidade do comercial que a gente está fazendo que a gente comece a ter uma paridade de features com mdo então assim colocando comercial para usar a gente e agora tenha o potencial de igualar essa
A conversão, né, que tá, se não me engano, em 6% pra plataforma antiga e a gente tá em 2%.
para o mesmo tipo de perfil de cliente, né? Não para o mesmo tipo, porque a gente tem alguns perfis que ficam de fora, né? A gente está... Mas assim, mas pela... porque assim, a gente compara o perfil, né, de... que tá disponível aqui, né, com o perfil da outra plataforma, né? É, eu acredito que sim, porque 6%, 8%, 6% me parece uma taxa de conversão baixa, né? É... ou é isso mesmo? É mais ou menos isso mesmo, tá?
não é tão... assim, o funil complexo de conversão é isso mesmo, tá? Não é tão alto assim, não. Então, aí assim, a gente já tá três vezes mais eficiente em autosserviço do que a plataforma antiga. é pelo menos no nosso público né então agora o gap tá mesmo em em fazer com que as pessoas sejam atendidas as que não
conseguem com autosserviço sozinhas, sejam atendidas pelos agentes e pelos humanos. É que eu acho que o que talvez ferra com a conversão nesse momento é que qualquer probleminha a gente faz fallback. É. Sabe, qualquer probleminha a gente pode faltar, só que às vezes é um detalhe simples e poderia ser resolvido, né?
Não necessariamente porque a conversão é tão ruim, a questão é que o nosso fluxo descarta o cliente por qualquer problema. Sim, bom ponto. E aí o Decker colocou, né, a primeira versão ontem do agente pegando e tratando os leads no topo do funil ainda.
Acho que a escolha da oferta, se não me engano. Mas a gente já começou, né? Tipo, agora começamos a fazer a... Acho que agora... A coisa ficou séria, a gente estava fazendo a funcionalidade para o comercial e já começamos a colocar alguns agentes no meio do caminho, agora é o...
Cara, se a gente não chegar a 90%, mas se a gente conseguir chegar a, sei lá, 40, 50%, eu já vou estar muito feliz, porque vai faltar muito pouco para a gente... Eu acho que os saltos tendem a ser grandes e depois pequenos, né? Eu acho que assim, a gente vai saltos pequenos, depois saltos grandes, daí a gente vai ter uma cauda longa.
a gente ainda não tá nos saltos grandes é que a hora que a gente alcançar os saltos maiores né assim a gente deve passar talvez uns 80 90% aí a gente tem um alguns é de cases tá Alguns sidekicks que são muito específicos, e aí entra o trabalho, na minha opinião, do Esperantini, de mapear o quanto esse público realmente vale a pena a gente investir neles.
Se a gente deveria focar em trazer esse público, de fato, ele faz muita diferença para a conversão, ou a gente simplesmente abandona ele. Não significa que a gente abandone completamente, significa que seria suficiente para a gente desligar a plataforma antiga sem eu ter que migrar esses clientes, sabe?
poderia estar adicionando suporte a eles ao longo do ano de 2027 sem que eu precise manter a plataforma antiga ligada. Ou seja, não me compromete no faturamento. É, a gente pode simplesmente desligar e aí assim a gente vai trabalhando naqueles que a gente derruba da nossa esteira, né?
sim, porque tem um monte de... assim, a gente vai chegar num ponto ali, né, que tem vários headcases, que são um negócio tão cabeludo que a operação resolve, que o... O perceptor às vezes é muito baixo de receita que isso traz. Aí o esforço para tentar automatizar, às vezes é automatizar ou até resolver isso né, é uma besteira. É muito alto, não vale a pena.
e aí uma coisa que eles me perguntaram ontem e eu preciso entender direitinho o que que é o caso lá que eles que eles perguntaram eu respondi para eles que em princípio eu não via problemas mas que eu ia dar uma estressada nisso com você e com o Ronaldo que estavam ali tem um mapa mental mais completo ali da... eles estavam vendo as taxas de conversão por diferentes públicos que vinham de diferentes canais de parcerias.
e aí eles estavam percebendo que sei lá que eu tinha um em resumo alguns daqueles públicos nem valeria a pena levar para o autosserviço.
E eles estavam perguntando se a gente teria como ter esse tipo de regra específica no orquestrador. De repente, se é um determinado tipo de público, veio por um determinado tipo de canal, a gente tem um tratamento diferente na orquestração. Eu disse para eles que em princípio não seria problema porque a gente estava falando de ter atributos e ter coisas que são secundárias ali não seria uma coisa catastral do usuário que a gente poderia ter na...
uma marcação naqueles leads e, eventualmente, a gente poderia usar isso para algumas exceções, para algumas coisas. Eu não entendi muito bem o quanto isso mudaria, né, porque eu falei para eles Cara, é... A gente não vai impedir uma pessoa de acessar a Hub e de fazer o autosserviço dela. O autosserviço vai estar disponível para todo mundo. É mais assim, tipo, eles queriam... a diferenciação que o Lucas queria ter era...
Alguns grupos são mais interessantes a gente destinar para outbound sales e não inbound sales. Ah, eu sei, mas é... Isso não muda pra mim o orquestrado ainda, tá? Pra mim continua igual ali, tá? O ponto é que talvez pra esse perfil de cliente... Lá no começo da esteira, eu simplesmente carterizo ele para uma pessoa e ok, tá carterizado. O cliente, se ele quiser, pode seguir no autosserviço ainda, ainda é carterizado.
Mas eu ainda tenho um consultor fazendo tudo pra ele. O consultor pode subir documento, pode editar os dados, pode atualizar os dados do veículo, pode subir comprovante de renda. A única coisa que ele não consegue fazer é... é fazer biometria pelo cliente e assinatura, tirando isso, né? Só que biometria eu vou ter que mandar para a experiência igual como acontece hoje.
sabe, ele tem que fazer a biometria, a assinatura vai ter que ir para, vai ter que ir também para experiência, então eu não vejo necessidade, para mim é... É só carterizar, fazer uma marcação nesse cliente, carterizar automaticamente para um consultor esse perfil e também ignorar o IA também para esse cliente.
Então, eu acho que o meu entendimento estava correto ali, eu falei para eles, eu acho que assim, é uma questão da gente ter, de repente, alguma marcação nesse lead para que ele siga algum caminho preferencial. É porque o orquestrador, né, o orquestrador não sabe que tem um agente de ar, não sabe que tem um consultor. O orquestrador, ele orquestra fluxo de negócio, né.
toda a parte de carterização, ela tá por fora, né? Ela é independente de onde tá sendo atendido, né? Então, simplesmente... eu vou transferir isso para o back-office e o cara vai fazer isso por conta própria, ou seja, o que a gente está fazendo aí para atendimento comercial deveria ser o seguinte, talvez um ajuste no começo do fluxo para fazer
a carterização automática, né, e desligar os fluxos de atendimento de I.A., né? Então, eu acho que o atendimento estava correto, então, não tem nada, não parece ser nada do outro mundo e a gente tá... assim preparado para esse tipo de necessidade eu vou mandar um eu não sei a não ser que eles estão olhando alguma coisa muito específica que a gente não tá vendo do tipo cara
É, tem algum cenário muito caótico que a pessoa não consegue nem validar a biometria por conta própria. Sei lá, aí a gente teria que conversar. Não, beleza, eu vou mandar um direct pra eles no Slack comentando isso que eu conferi com você e que realmente o meu entendimento estava... Porque eu falei pra eles isso também, que era isso, era muito mais no back office do que na... Isso não...
No orquestrador, porque não sei o que... Tá, eu acho que não é problema, vou me certificar E aí eu já volto pra eles com essa...
Então, tem alguma coisa aí, pode vir lá. Tá tranquilo.
Oh, me ajudou. Meu Deus, como está grande, cara. Já está aqui. Apontando demais.
o brasil tem sido uma loucura para ela não vai digitar ela quer ela fica louca ela quer digitar apertar minha tecla do teclado É, põe ela pra fazer uma webcoding aí, com... Ah, rapidinho ela entrega alguma coisa de valor. Ôôô, a gente tá sofrendo lá agora em seguros, né?
Porque seguro a gente tá no mesmo patamar, a gente já atingiu o que a gente tem de autosserviço na plataforma antiga. e agora tá tendo que construir dentro do portal de operações a funcionalidades que o edição de proposta cálculo e que o pessoal que os consultores seguros tinham né só que aí a gente tem umas migrações eu para fazer o contrário do nosso lado aqui de auto equity que
O portfólio fica todo lá com o time da Analu e a gente vai continuar a vida com o que já tem exceto no caso ali das reestruturações, né? Lá em seguros a gente tem todo um portfólio e documentos Documentos parece que já usava, já eram sincronizados com o Documents Mas tem um backlog, eu não lembro se de propostas, o que é que a gente tem que migrar
é e aí estava cotando essa migração com fornecedor externo né aí o mas o que também estava já perguntando ah mas isso aí não dá para gente fazer com iá tal Cara, dá, dá, mas alguém precisa ficar responsável e olhando por isso, né? E a gente já perdeu uma pessoa do time de arquitetura de seguros.
Agora a gente estava tentando ter uma reposição de uma outra pessoa lá da Compasso que estava ajudando a gente com o IA. Aí o pessoal está querendo levar, falaram, vamos levar para a IA Factory e leva mais uma pessoa de seguros para lá. Deixar uma pessoa só em Catelió, cara, não rola, né? Tipo, tudo com IA, beleza, dá pra fazer, mas a gente precisa ter alguém alocado fazendo isso, né? E um time de uma pessoa de Catelió...
eu acho insustentável, essa pessoa daqui a pouco sai também, né? Então, provavelmente, ela teria que ser juntada com o time de arquitetura e o próprio time de arquitetura ia perder foco. Então, assim, a gente tá numa luta ali, porque essa coisa do Ah, faz tudo com o IA, faz tudo com o IA, o time de um Cara, que loucura manter essa...
a sanidade assim dessa ainda eu acho que a gente não chegou lá ainda para ter uma pessoa responsável por um grande bloco a gente tava falando de Vibe Kodak Difícil, a gente tá longe disso ainda. O Maçuco marcou uma conversa à tarde comigo aí.
ele quer aprender como é que eu fiz o agente autônomo Ah, legal! Bom, vamos dar o... Vamos dar o acesso ao GitHub pra ele, ele já tinha pedido no passado, acho que ele tem, na verdade Acho que não, não liberamos Bom, se a gente seguir aquela linha que eu tava comentando com você, da gente fazer todo o produto dentro do GitHub Projects, aí a gente teria que dar... Teria que liberar pra todo mundo.
É a única coisa que eu acho que é mais desvantajoso a gente de repente fazer esse movimento cedo demais de liberar todo mundo do acesso ao GitHub. mas eu acho que se eu matasse o Gira aqui teria que fazer uns ajustes, teria que testar com um time isolado primeiro, mas aí...
Você acha que ainda é uma coisa, de repente eu posso até já lançar essa ideia no nosso grupo lá de tecnologia ali? Pode ser, tá? Gostaria de fazer um teste aí, tá? Lançar a conversa lá. para ver qual vai ser a reação de ppm a e ppm assim que eu sou elegido sim eu acho que eu lançaria a lançaria conversa só a ideia né só para ver qual que vai ser a reação do ppm
Ali é que a gente vai saber o quão difícil vai ser... Lorcar isso. Eu acho que se falar pra tecnologia usar, eu acho que tecnologia tá de boa.
Pois é. Procurando também, acho que talvez está de boa também. Porque assim, no final das contas, para onde vai o artefato, se vai para um ticket no Github Projects ou se vai para um ticket no Gira. para o processo de desenvolvimento é o que importa, ainda mais agora. Ah, os meus projetinhos pessoais lá, né, eu até tentei fazer...
os tickets no Gira, eu criei uma conta gratuita lá, só que deu um mês, eu acho que eu fiquei um tempo sem usar, eles derrubaram minha conta e eu não consigo mais voltar. Aí eu mandei pro inferno e falei, ah, deixa eu fazer o meu processo de desenvolvimento aqui, brincando como se tivesse o Gira, mas fazendo direto no GitHub. E pô, o campanzinho lá, bonitinho, múltiplas views...
por que que a gente tá pagando pelo giro, pelo desenvolvimento ainda? Aí comecei a... Ah, e uma outra coisa, só... Só para concluir aqui, eu estava falando com o Zanon também da gente reoficializar o time de acounts. é ele ele por enquanto tá enterrado no meio de orquestração e implantação lá a gente perdeu ali o pessoas ali
Mas eu acho que para 2027, eu acho que a gente deveria ter um time dedicado, pelo menos 3 ou 4 pessoas A minha proposta seria, a gente ter um time de accounts, como a gente tinha ali, para olhar persons Mas não só os dados da conta, mas olhar a conta e a experiência cross da conta também. Colocar a experiência do usuário no centro e aí essas pessoas ficariam responsáveis também pela experiência do usuário dentro da app.
Cross mesmo, assim, pra gente tentar unificar essa experiência e o back-end dela e aí eu tava conversando com o Zanon, ele gostou da ideia também E ele estava comentando que a gente tem alguns serviços meio mesclados ali entre o nosso cliente final e o nosso cliente interno usando os mesmos serviços, mas com bases diferentes.
Acho que é porque a gente tem IAM se incluindo lá com o Google, então, e isso parece que vai no mesmo serviço que os serviços... É, o Alph... O Alph gerencia... se inicia todos os tipos de usuários, usuários creditas, sincronizados com o SSO, usuários de aplicação, de aplicação a aplicação B, token de sistema.
Token de autenticação de cliente, autenticação de parcerias, e autenticação de integração de parcerias. Então, assim, tem cinco tipos de usuários diferentes no mesmo serviço, né? Aí, se hoje se derruba um serviço... Se derruba esse serviço, derruba 100% da empresa. Pois é. Ou seja, se eu faço uma alteração lá e, ah, eu quero melhorar...
é alguma coisa relacionada só ao usuário interno, né? Dependendo da ficha eu posso derrubar todos os clientes também. Então, eu não sei se seria o caso de separar isso, enfim, isso eu acho que é uma coisa que a gente tem que olhar, porque eu... Na minha concepção inicial, esse time olharia para o nosso cliente final Independente do canal por onde ele chega Se ele chega através de parceria, esse time deveria olhar para isso também
eu não sei como é que isso fica com aquisition com mas eu queria tentar diminuir essas bolas divididas sobre o usuário E aí a minha maior dúvida era essa questão do usuário interno e o usuário externo Porque o usuário interno, eu entendo que é uma coisa que faz muito mais sentido ficar com o IAM
A gente ainda teria essa bola dividida, a gente teria serviços ainda que ficariam sem um dono claro nesse cenário? O serviço de dono, claro. É, tipo, imagina que IAM cuida do usuário interno, porque um funcionário sai, ele tem que perder acesso, tudo aquilo é IAM, usuário interno.
E o nosso cliente final, pra mim, ele é o usuário da app, usuário da web e usuário através dos canais de parceria.
Se a gente tivesse esse grupo aqui, usuários de parceria internos cliente final com o time de acounts e a gente tivesse o escopo dos usuários internos com o time de IAM, a gente teria muita bola dividida ainda de serviços? ou a gente conseguiria fazer um recorte de responsabilidade, claro.
Não, a gente teria bastante coisa dividida ainda, a gente precisa organizar mais coisas para conseguir ter uma separação mais clara. Aí eu tava querendo incluir isso na proposta, sabe? Falei, olha, idealmente a gente deveria ter o usuário, o cliente final sendo tratado com foco através dos canais.
E aí, questões como autenticação, questão como validação de e-mail, validação de telefone, essas coisas todas poderiam estar ali dentro desse domínio desse time. olhando a experiência do cliente final, e o usuário interno ficaria com o IAM que faz sentido. E aí a gente teria que, de repente, ter um guideline, mesmo que a gente não fosse fazer um projeto para separar.
Um guideline, uma visão consolidada de como a gente deveria perseguir para... Eu acho que deveriam ser dois mundos separados, de repente usam o mesmo serviço, mas com... instâncias separadas, cada uma com um dos times? Não, o ideal é separar mesmo, tá? A gente já tem comentado isso várias vezes, que deveria estar separado, né?
Tipo, cara, contexto de cliente não deveria estar misturado com o contexto do consultor, tá? Isso deveria estar bem segregado e a gente tá querendo fazer um enforcement disso, né? Então, basicamente, as aplicações novas já estão saindo com esse enforcemento de não ter essa segregação, tá? De ter essa segregação, né? De não ter essa... Não ter essa mistura, né?
certo beleza o legado que a gente precisa né é atacar o legado que dá mais trabalho eu vou incluir isso na minha proposta de estrutura de times para 2027 a gente vai discutir lá em persona E aí eu vou pedir uma ajuda para você e para o Zanon, para a gente formular o que a gente considera ideal aqui para a gente defender lá na hora que a gente for alocar a estrutura para isso.
Eu acho que é o próximo passo depois da gente diminuir ou acabar com a fragmentação de sistemas entre as B.U.s, entre a originação aqui. Esse pra mim é o... Bom, esse pra mim deveria ser o primeiro de todos, né? A gente começar do usuário pra dentro. Mas beleza, a gente tá fazendo a estrutura de originação primeiro.
Então, o próximo mais prioritário para mim é a gente unificar usuários dentro da empresa e organizar melhor do que unificar.
Beleza, eu vou, assim que eu tiver um rascunho eu já compartilho com você e com os anãos, então vou ver se eu pego o material anterior que já tinha sido feito nesse assunto, lembro que você tinha preparado, a Nalu também apresentou um ano e meio atrás.
ver se eu recupero se você tiver fácil aí manda lá e aí eu tento fazer um novo com a nova interação em cima com essa proposta atualizada tá é eu não tenho muito assim não porque quando o time foi feito ele foi feito com foco em person tá Sim. Tô na frente, eu fabrico pó, pó aqui em perto. O account, ele entrou depois como item adicional, ele é um pedacinho pequenininho dentro de um negócio de...
de dados de pessoa, tá? Então, não foi muito explorado assim, né? Documentado os problemas relacionados a isso, tá? mas é eu acho que não tem assim tá tem quase nada beleza então a gente sai com alguma coisa agora acho que o formato de um pager que a gente fazia lá meio que deu uma
é uma caída né agora é o html é então fazer uma coisa no cloud lá
E eu tenho uma página dinâmica aí, com JavaScript lá, fazendo umas animações, e é isso. script.google Inclusive agora, pouco antes de falar com você, eu pedi para o Claudio me lembrar de tópicos que eu tivesse para falar com você. E ele pegou aqui bonitinho, cara, o meu second brain tá funcionando direitinho lá com a Obsidian Sério? Cara, eu tô fazendo um teste Tá
para criar alguma rotina no cloud ali, para organizar tudo o que eu tenho no Slack, e GitHub, de tarefas, atividades, coisas assim, né? e organizar isso aí, isso em Kanban, né? Fazer uma integração, por exemplo, com o Notion ali, né? Estudo de Kanban do Notion, ou algo assim.
para ele organizar para mim e mover os carros automaticamente ó dá uma olhada aqui eu indexei todas as minhas reuniões eu peguei todas as transcrições desde o desse ano. Tipo, isso aqui foi a reunião da Dani, que ela marcou comigo. Como é que você conseguiu, ou você pegou do Gemini? Eu peguei do Gemini. Ah, você pegou direto do Gemini, né?
Não, direto do Gemini, não. Você pegou direto do Drive que tá compartilhado lá ou você pegou... Eu poderia ter pegado direto do Gemini, mas eu fiz umas coisinhas a mais. Eu peguei e criei no script de Google lá. uma exportação para a DockX, salvando numa pasta do Drive, aí com o Drive for Desktop do Mac tem esses DockX local, então eu consigo fazer até algum processamento local nele se eu quiser.
Eu não tinha conseguido fazer uma integração muito boa com ele ainda, eu acabava tendo que copiar ali e jogar pro Nostrum manualmente. Então, aí eu fiz isso programático pra ter essa... E eu comecei a... eu usei uma integração de um MCP do Obsidian, então assim, o...
O Obsidian é legal é que é um monte de arquivo MD no drive, no disco, só que o aplicativo tem umas indexações, tem umas coisas a mais. Então o Claudio não precisa ler aquele monte de arquivo MD para poder buscar alguma coisa. Pode mandar umas palavras-chave para o MCP do Obsidian e ele devolve um monte de arquivos ali, né?
E aí ele fica muito mais rápido de gastar menos token pra fazer. Agora ele começou a funcionar, tá vendo? E eu tô organizando aqui as minhas tarefas, né? tipo, histórias de pessoas, e aí ele tem aqui uma, tipo, quem são os meus liderados diretos, a última observação, a última conversa que a gente teve com cada um.
Aqui de processos, o framework da Creditas de 1 no 1 que eu estava também automatizando aqui. Os meus projetos... de tarefas, né, que eu tenho aqui para fazer, aí eu pergunto, o que está pendente da minha... Ele vai e me diz, e eu falo, ah, completei tal coisa, ele atualiza aqui...
Tá ficando legalzinho, cara. Legal. É, eu acho que é uma coisa pra fazer aí, uma visão de cambã aí. É o que eu tô tentando fazer, né? E aí tem... E tem o grafo, né? Que ainda tá... Tem um monte de nó não conectado a nada. e são os históricos de reunião mas eu depois vou dar uma melhorada nisso também porque você consegue fazer links né eu tipo pegar aqui o documento de pessoas
Lugiu aqui nós.
Ah, não era para clicar, era só para dar um highlight, mas enfim, de pessoas e todos os outros documentos que tem o tópico de pessoas e tal. O meu filho fez um negócio desse parecido no trabalho dele, só que ele foi um pouquinho além, ele atribuiu uma cor diferente para cada tipo de link, assim.
Acho que ficou visualmente útil esse grafo de inteligência, de o que tá ligado com o que. Você vai num projeto, você vê quem são as pessoas que estão ligadas àquele projeto numa coisinha diferente. Ficou um negócio bacana. Eu ainda não cheguei lá, mas... Buenas! Eu tô atrasado e tô te atrasando. Vamos lá pra...
Depois eu mando para você os bizus. A parte mais difícil disso foi conseguir fazer a porcaria do MCP, do plugin do MCP do Obsidian funcionar. E o único defeito é que você tem que tá com o aplicativo do Obsidian sempre aberto, se ele tiver fechado não vai funcionar Mas acho que tá valendo a pena. Eu não experimentei o Notion
Acho que o Notion deve ter mais ou menos as mesmas características ali É que o legal do Obsidian é que tem um monte de arquivo MD, né? Se quiser fazer um backup, tem um R5 pra outro lugar Enfim, tá tudo em texto. O Notion eu acho que tem que exportar, é um pouquinho mais complicado. É, e esse é um MCP também, de busca também dele. É.
Mas o bom é que tá na nuvem, né? Se você ficar com a conta lá, tá de boa. Esse aqui, se você quiser cloud, ele tem o sync na cloud dele, mas tem um gusto. Eu tô usando... Ah, é melhor usar local, por enquanto. É tudo teste. Valeu, até mais, velho. Tchau, tchau.

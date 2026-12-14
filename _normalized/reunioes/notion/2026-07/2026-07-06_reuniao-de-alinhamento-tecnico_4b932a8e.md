---
title: Reunião de Alinhamento Técnico ‣
date: 2026-07-06
datetime_madrid: "2026-07-06 15:03"
datetime_brt: "2026-07-06 10:03"
source: notion-meeting-notes
notion_page_id: 395ed3be185b80eebd75fe5f4b932a8e
notion_url: "https://app.notion.com/p/395ed3be185b80eebd75fe5f4b932a8e"
series: Avulsa
type: Alinhamento
language: PT
topics: [MCP, GitHub & AppSec, Observabilidade, IA & Agentes]
people: []
has_summary: true
has_transcript: true
transcript_words: 6589
raw: _raw/reunioes/2026-07-06_reuniao-de-alinhamento-tecnico/notion-4b932a8e.md
raw_id: reu-2026-07-06-reuniao-de-alinhamento-tecnico
---

# Reunião de Alinhamento Técnico ‣

## Resumo

### Tarefas
- [ ] Troca de ideias com Ítalo de InfoSec sobre solução da Cloudflare para registro de MCP
- [ ] Woodson, Joseph e Jean acompanharão de perto a instrumentação de monitores e SLOs para apps de teste (ROM Application, Persons, Trusted)
- [ ] Criar monitores obrigatórios de disponibilidade e error rate para aplicações
- [ ] Registrar scripts executados e momento de execução no repositório para ter visibilidade das alterações
- [ ] Usar GitHub Manager para gerenciar processos e dar bypass de forma mais controlada
- [ ] Versionar scripts de alterações massivas em diretório dedicado (estilo migration)
- [ ] Contextualizar a galera no ADN sobre experimento de auto-rollback
- [ ] Criar processo 100% autônomo de IA que gera backlog toda segunda-feira analisando falhas de segurança, refactoring e cobertura de testes
- [ ] Testar aplicações para merge automatizado direto em produção usando CodeRapt para code review
- [ ] Abrir branch separada para testar processo automatizado de merge e validar possibilidade de quebra
- [ ] Criar pipeline que lê código em busca de comentários TODO e gera backlog automaticamente
- [ ] Remover propriedades não reconhecidas do catálogo para deixar mais enxuto
### Progresso
**Automação e Bots**
- Bot de automação testado para responder threads no Slack usando Obsidian como knowledge base
- Bot avalia threads a cada 6 horas e gera draft replies, respondendo cerca de 10% das threads atualmente
**MCP e Developer Hub**
- MCP do Developer Hub configurado com chave compartilhada para testes
- Matheus e Fátima estão avaliando solução da Cloudflare para registro de MCP que reaproveita autenticação do Access
- Cloudflare MDM poderia gerenciar arquivo de configuração para registrar MCPs automaticamente
- Plugin de front-end ainda não foi migrado, impedindo uso do método experimental de registro de device
**GitHub e Repositórios**
- GitHub Manager identificado como ferramenta para gerenciar processos de bypass
- Safe Settings tem overlap com funcionalidades já existentes mas não foi implementado devido a incidente de segurança
- Repositório automatiza três tarefas: adicionar usuários em ProdTechnology, dar permissão em repositórios novos e arquivamento
- Bypass de commit revisado - Jeff teve permissão de bypass removida
**Observabilidade e Rollback**
- Pull Request Analyzer agora identifica automaticamente PRs de revert
- DataDogMonitor, DataDogDashboard e DataDogSLO agora disponíveis no cluster de forma programática
- Monitores obrigatórios definidos: disponibilidade e anomalia de error rate
- Squad de Observabilidade trabalhando em baseline de instrumentação com ADRs
- Creditas Deploy será estendido para monitorar aplicações por 5 minutos após deployment antes de concluir
- CAP tem state lock similar ao Terraform para evitar race conditions em deployments simultâneos
- Datadog CI Visibility custaria \$8 por usuário ativo (cerca de \$2.400/mês para 300 usuários)
**IA e Workflows Autônomos**
- Adoção de IA em PRs: 56% dos PRs foram autônomos na última semana (89% acumulado recentemente)
- Pull Request Analyzer classifica PRs como autônomos quando \>90% da alteração tem trailer identificando Claude
- Processo autônomo planejado para gerar backlog automaticamente analisando segurança, refactoring e cobertura de testes
- Pull Request Analyzer levando aproximadamente meio segundo para análise, sem problemas de performance
**Infraestrutura**
- Perfect Scale consumindo mais CPU no Pull Request Analyzer mas ainda performático
- PR do Fer já foi mergeado
### Bloqueios
**Autenticação MCP**
- Todo desenvolvedor precisa pedir chave individual para acessar MCP, gerando fricção
- Processo de autenticação via ticket é trabalhoso para acesso a MCPs read-only
- Solução da Cloudflare ainda em análise pela InfoSec (Matheus e Fátima)
**GitHub e Bypass**
- Múltiplas pessoas com permissão de bypass criam risco de alterações não rastreadas
- Não faz sentido abrir 900 PRs para pequenas alterações de propriedades
- Safe Settings não atualiza arquivos (CodeOwner, CatalogInfo), apenas configurações de repositório
**Rollback Automatizado**
- Rollback automático baseado em monitores ainda não implementado
- Necessário ter cobertura de monitores antes de implementar validação pós-deployment
- Times precisam ter incentivo para instrumentar aplicações
**CI Visibility**
- Datadog CI Visibility custa \$8/comitter/mês, tornando solução comercial cara
- Necessário verificar se cobrança é por committer ou por pessoa que faz merge
**Propriedades no Catálogo**
- Várias propriedades não reconhecidas foram adicionadas nos projetos sem utilidade clara

## Transcrição

fechei a câmera e tal, mas estava aqui não, não, eu estava aí, cabeça preta no balcão
Que isso, cara? Pô, eu vou te confessar que nesse sentido era até mais feliz quando eu era spec, cara, porque... Porra, é cada bola quadrada que a galera chuta e, porra, você tem que fazer embaixadinho e passar pra frente.
Você não descobre o caos que é para as coisas chegarem até o time para executar. No geral a gente espera que beleza, chegou a implementação ali, vamos pensar na solução e vamos trabalhar nela. Só comigo! Só comigo, mas assim, só que já chegou pronto já praticamente, né? Uma definição, né? Total! Agora não, agora você tá envolvido aí no...
no caos, tem um milhão de coisas rolando no tempo, de priorização no tempo, e que tudo é prioridade, mas nada é prioridade. Total. É, cara, eu tenho, nesse sentido, eu tenho usado aquela regra do Napoleão, não sei se você conhece, mas... Porra, me mandou mensagem, vou ver daqui a três dias, assim, dependendo da coisa, a não ser que a FA venha de anexo ou, enfim, o chefe da FA ou o chefe do chefe da FA, porque, porra, se não, na maioria das vezes as coisas se resolvem sozinhas, cara.
salvo-os para depois, e aí uma vez por semana eu dou uma olhada lá se eu ainda preciso interagir na Thread. Aí quando eu vejo a Thread já tem 40 mensagens. Aí eu pego a Thread e mando no cork, faço um resumo do que está acontecendo, aí eu falo beleza, toma essa decisão aqui e comenta na Thread.
Eu tô testando um botzinho pra brigar por mim, inclusive, porra, tô testando uma, tô testando usar um... uma Knowledge Base no Notion, mas confesso que o formato ainda não tá legal, talvez eu mude a abordagem, mas se eu for... Pô, essencialmente treinando com coisas que eu considero na hora de responder um atrés de um determinado contexto, e aí...
Tempos em tempos, uma vez a cada seis horas, eu peço pra ele gerar draft e recuar na estratégia. Em alguns casos, eu simplesmente vou lá... de postar. Mas sem aquela... porra, isso foi respondido pelo Claudio e tal. Parece que sou eu mesmo que estou respondendo. Ainda não tá redondo, porra, sei lá, deve estar respondendo 10% das minhas trechos, mas...
É... Mas já é alguma coisa. Mas isso não tá usando nós como propósito? Cara, eu tô usando Obsidian, na real. É, me enganei. Eu tô usando Obsidian como... como knowledge base, e aí eu tenho um co-work que tá conectado no Slack e conectado no knowledge base de tempos em tempos ele tem um trigger que avalia as trends que ele ainda não olhou
e cria um Draft Reply com base naquilo que ele sabe sobre mim que tá dentro do Obsidian.
É, eu usei o Obsidian porque na época não tinha... não tinha conector cronômetro que era aprovado. Eu falei, ah, foda-se, o Obsidian é só arquidal, velho. Daí eu tenho um plugin lá do Git que faz commit e push do que tá, então, tipo, eu meio que não vou perder, se a máquina crashar, aí vai e ferrou.
ele fazia praticamente a mesma coisa que o Notion, só que com um monte de modelo público, 100% local só que aí começou a consumir muito da máquina aqui, e não só a máquina, consumiu muito do meu tempo aqui pra... é deixar as coisas redondas, né? Pô, se você que tá com o M5 Pro tá reclamando de consumir muito da máquina, eu não vou nem procurar, velho.
Tem máquina que resolva também, né? Dependendo do que você faz ali, destrói a máquina, né? Total. Eu também tenho que queimar a máquina, né? Bom, e pra voltar a troca é difícil, né? Porque... cara, como é que eu vou despedir esse pai? Cara, total, total. E assim, o Mac queima, cara, queima fácil.
Caralho, eu não sabia disso. Em nove... não. Em seis anos, tá? Em seis anos. Não sei se queimou dessa vez. Sei que meio que, cara, deu um crash e não ligava de jeito nenhum.
Caralho! Eu tive um problema com o M1 que eu tava usando, que brother, fritou, e aí eu fiz um fresh start, tipo, zerei pra config de fábrica Cara, o processador tava um lixo, velho. Você não conseguia... Flash install, você não conseguia abrir o Chrome E aí eu falei pra galera do Cidade Sordaça que vocês vão ter que me ajudar aí, cara Eu não sei o que aconteceu, eu sei que ele não funciona mais
O que desenrolou com ele depois eu não sei, mas esse foi o mais próximo que eu cheguei de crashear uma máquina
O da Espanha e esse daqui, cara, ele tá de boa, não queimei, ou seja, o que prova que talvez seja esse lote realmente aí que tava com problema da...
É o destruidor de máquinas esse Aurélio, né? O terror do time de operações. Não foi a minha culpa que eles deram a máquina a mim.
Leandro, não foi minha culpa que não me deram o Intel PowerEdge pra trampar, né? Pois é, não posso fazer nada, cara. Apesar que eu tenho dois Macs aqui ainda, tá? Não acredito. Não, porque o último... ninguém quer pegar o outro de volta, cara. Eu perguntei pra creditas aqui, pro Guilherme da Espanha...
E aí ele quer devolver, então tá aqui comendo, ele quer receber de volta?
A CPU dela e a bateria de memória é altíssima.
Bota pra rodar o modelo local, cara. É dia do desperdiçado, isso aí, aproveita enquanto eu me unho e dá frita, pô. Tá, eu tava pensando em fazer...
Exatamente, e aí você chama o College Code pelo celular, porque a integração no, eu tava para testar inclusive no CLI para ver se melhorou, porque o Dispatch era uma bosta. Pô, não consegui usar direito, mas eles prometem que agora você vai conseguir usar o Cloud Code pela versão do CLI pelo mobile. Tô curioso pra ver isso aí, cara.
Pô, várias vezes, sei lá, eu vou, tô no banheiro, aquele momento de concentração, você, putz, pra tal coisa eu podia fazer não sei o que lá, droga, não posso esquecer até eu conseguir chegar na máquina. Já, dá um despecto do agentezinho, cara. É, cara, eu sinto falta de vez de não ter conectado as coisas.
já, não tem que marcar um pole. Foda. Pô, falando nisso, a minha... meu desperdício de tokens no final de semana... Foi pegar aqui nesse UPR, abrindo o MCP do Developer Hub E aí eu tava tipo, mano, não dá pra pegar uma chave só Que é a que a gente usou lá no plugin, no back-end Entregar lá hoje todo mundo falando, agora a gente tem MCP Usei essa mesma chave compartilhada E eu cadastrei o Mateus
Ah! Boa! Boa! Tá, eu acho que foi uma vantagem diferente. ...dá pra pedir... na verdade, eu calastei não, tava o Filipe, tá? O Filipe Dias, cadê ele lá? E... aí dá pra pedir pro time de aí, cada um uma chave, né? Eu estava discutindo com o Felipe aqui, cara, não tem uma outra forma de a gente resolver isso aqui? Todo mundo tem que pedir uma chave pra ali, pra coletar o MCP, eu queria alguma coisa, não dá pra deixar o MCP aberto pra todo mundo, tech, sem autenticação aqui, sabe, dentro do privado, alguma coisa assim, não tem uma magia?
Pra eu colocar direto no Harness lá? sabe, e é disponibilizar o MCP automaticamente, tá todo mundo? Cara, troca uma ideia com o Ítalo de InfoSec, a gente, bom, o Matheus em conjunto com a Fátima Estão puxando isso, talvez você já tenha ouvido com outras palavras, mas eles estão vendo um esquema para a gente usar uma solução da Cloudflare de registro de MCP
que essencialmente traria essa capacidade pra gente, então, cara, você registra no ICP na Cloudflare, consegue reaproveitar a autenticação e autorização do access, e aí como todo mundo tá com o ARC instalado... Tipo, não é o ARP que faz isso, mas tem uma solução de MDM da Cloudflare que poderia passar a gerenciar o seu arquivo de...
O settings.json lá, o cloud.json, pra registrar NCPs de forma arbitrária, conforme você tem acesso. Pô, é muito foda! O que eu estava testando, inclusive, nesse final de semana, eu estava pegando aquele seu PR, eu ia pegar o token de registro da NCP, e ia passar para o Workers, para usar o Workers para registrar o MCP via Warp na minha máquina. Então, essencialmente, eu usaria a minha credencial do Google para me autenticar na Cloudflare e aí a Cloudflare erguida com a autenticação desse MCP depois, como ele é read-only...
Meio que não teria o problema de todo mundo compartilhar o mesmo Tolkien lá no backstage Mas para MCPs que são read-write, eventualmente precisam de autenticação e autorização Dá para usar esse mesmo esquema da Cloudflare também
Não dá pra abrir 100 tickets pra IAM e assim, pra... Essa user experience orientada a ticket é puxada, cara.
reclamar porque eu criei alguns processos via tíquete também.
Tem lugares em que alguma fricção não faz parte, mas para ter acesso a um MCP de leitura de documentação de algo que você já tem acesso... Por que a galera já tem acesso ao Developer Hub? Tipo, qual que é a diferença? Eu só tô simplificando, né? Exato, exato. É, eu queria usar dentro do Cloud Co-op, né?
Total, e pô, muito foda, porque eu aprecio, mas a gente não migrou o plug-in de front-end ainda, daí não dá pra usar aquele, porque ele usa um experimento lá de registro de device, que é como a galera normalmente faz pra... para MCP e tal, mas porra, não dá para fazer isso ainda. Em algumas atualizações recentes, eles mudaram o plugin de front-end.
desenvolvimento de front-end, o que a gente está usando foi deprecado, só que ele ainda é suportado. E aí a gente está usando ele, a gente atualizou o developer hub, mas não atualizou o plugin front-end.
e aí por isso que não dá para usar porque aquele mcp que você ativou ele tem o método de autenticação do Barclay Token Compartilhado, mas ele também tem uma feature experimental de registro de device, que é aquele fluxo de tipo, porra, você dá um MCP login, ele abre um rolê no browser,
o ID que ele gerou randomicamente no device, você coloca lá no browser, numa sessão no Developer Hub e ele volta com um pouquinho de registro daquela máquina. Tem, só que pra usar você tem que estar no novo front-end, você tem que estar no novo plugin de autenticação, a gente não atualizou nenhum dos dois ainda, só que é experimental, então talvez quebre e tal, mas enfim...
Não, não, é experimental esse método de registro do MCP, mas aí foda-se, tipo...
Exato, tipo Tier 3 ou Impact, mano, é onde a gente tem que se experimentar o mesmo, velho.
Eu achei que vocês já tinham criado a propriedade lá no catálogo unicló A gente criou as entidades para poder facilitar filtro em essas paradas
coisas, tá? Vixi. Hã? Não, não, é de boa, é de boa. É... Não, eu queria falar com você sobre o ponto dos bypass ali, tá? Porque eu vou precisar fazer muito deles ainda, sabe? Só pra gente alinhar alguma coisa aqui. Não, não, eu não... Só tentando tirar algum desconforto.
Eu não reclamei de você dando bypass de commit na main. Mas assim, a gente tem aquele Centro e Lava e Fumaça repositório, não porque o Aurélio deu bypass, mas porque mais pessoas podem dar bypass. Acho que isso é um ponto. Só que ao mesmo tempo, não faz nenhum sentido eu abrir 900 PR porque eu vou inflar as métricas, eu vou inflar métrica com um negócio muito pequeno, fora que assim, eu vou trigar um monte de Git RPCI automaticamente para alterar uma propriedade.
O que eu tava pensando aí, cara? É a gente usar aquele... o GitHub Manage lá? Sabe, o que eu uso lá pra gerenciar o GitHub lá? Não. Hã? Não manja não. Já tinha compartilhado com você. Beijo.
É, eu claramente perdi o pacote, porque...
Beleza, é escrito em Python, vou conseguir, acho que é aqui, vou conseguir contribuir. Boa.
que na verdade é o meu token tá então porra não tá com não tá com classificação de tier cara olha
não tá? Não, mas tudo bem, mas tudo bem. É, não tá. Dá para usar isso aí, eu acho, o que dá para
os processos aí, tá? E eu acho que faz sentido talvez pelo menos estar registrado os scripts que foram executados e o momento que foi executado, pra gente ter visibilidade do que foi feito, né? por exemplo, pegar esse CSV que eu venho pegando, porque assim, eu leio o catálogo, eu gero um cheat e vou reorganizando tudo via catálogo, que é mais rápido do que de outra forma. Eu pego tudo isso aí e leio todo esse processo e...
e altera o catálogo Info com as informações adicionais. Eu acho que dá para pegar esse CSV e jogar no repositório, com um registro ali, no processo para rodar via GitRBF, para ficar um pouco mais fácil para a gente ter visibilidade dessas coisas que vão rodando ali.
que eu vou ter que rodar um monte ainda mais aí e... cara o próximo dia eu vou achar um convite cara eu acho
Tem coisa aqui, olhando por cima, que tem overlap com o que o Safe Settings faz e era para a gente já ter rolatado e estar usando o Safe Settings se a gente não tivesse tido incidente de segurança. É, nem tudo é perfeito E eu posso falar que foi um incidente de segurança porque você participou Mas ele também vai fazer... ele faz, tipo, meet também?
Não, não, é isso que eu ia falar, tem algum overlap, tipo, gestão de propriedade do Rappl, sei lá, quem que é o time que tá no Rappl, quem que é... se o Rappl tá arquivado ou não... e esse tipo de coisa dá pra enforçar por ele Ah, isso sim Mas o arquivo de configuração...
três coisas, tá? Ele pega todo mundo que foi adicionado na org e adiciona automaticamente em Produtechnology. E aí eu sempre esqueci do processo, sempre rolava o problema de acesso. Então ele faz isso aí diariamente, garantindo que todo mundo, todo o usuário está em Produtech.
O outro ponto é que ele pega diariamente todos os repositórios novos que foram criados e adiciona a Prado Tecnology como permissão de inscrita em todos os repositórios. Garantindo que todo mundo tem acesso a qualquer repositório, porque era o problema, eu ia lá e criava um repositório, mas eu colocava só meu time, aí ninguém mais tinha acesso àquele repositório, até que alguém descobre que, mandando o link, descobri que existia um repositório que precisava de acesso, e o arquivamento, né?
mas aí tem uma coisa que o seu rap faz e o safe settings não vai fazer que é atualização de arquivo mesmo. Então, porra, tem que mexer no CodeAwner, tem que mexer no CatalogInfo, isso não vai ter como. Talvez uma sugestão, porque o lance é usar o GitHub como forma de versionar...
Ele vai trazer visibilidade pra gente até a página 2, porque o GitHub mantém, acho que por 90 dias, os logs de execução do REV. Então, depois disso, a gente meio que perde visibilidade. Cara, talvez valha subir uma pasta aqui, tipo um diretório scripts, e aí inversionando o rolê, meio estilo Migration mesmo, tá ligado? Porra, esse é o script xpto que eu executei no JTAL.
Para que a gente consiga ver, por mais que a gente perca o link do build, a gente consiga ver a íntegra do script que foi executado. Eu vou botar isso no próprio pulseado, então pega o Output e dá o script.
E comito no próprio repositório, automaticamente. Boa, boa, pode ser. Tipo um output ali, sabe? Mas pensando em... em gerar tracking para o restante da galera, mas assim, eu vou dar umas mãozadas nesse rap aqui também, cara tem umas coisas que eu queria mexer e aí, bom, vai parecer que foi o Aurélio que fez então pra mim é melhor ainda, porque daí no Blame It All, exatamente
Só aproveito e abri pro request antes de sair impersonando você Tranquilo, sem problema, manda bala ali
É, mas acho que de novo, o mecanismo de bypass deveria, a gente deveria revisar de forma contínua porque, cara, quanto menos estiver sendo usado e quanto menos pessoas tiverem acesso... Melhor, porra, 100 repositórios, 100 catalogues infos sendo mexidos recentemente. Eu peguei um do Jeff que não fez sentido, do Jeff de foundation.
Tipo, que eu olhei assim e falei, cara, não tem porquê isso daqui tá tendo comitê na main, não ter catálogo de info, e não faz sentido o Jeff ter permissão de dar bypass no... no NARULH lá de exigência do Quick Questionalyzer Ah, eu lembro, cara, eu lembro também do...
o owner do GitHub, né, dando bypass no CI, aí lá no Conga, inclusive. Aí é foda, velho. Aí eu, cara, quando eu olhei aquele negócio ali, cara, na mesma hora... eu tirei ele do Almer, eu nem avisei e aí, me tirei ele de Almer, e aí ele saiu de férias e quando voltou já não tinha mais Almer, aí eu achei quieto, mas... Não soube usar, me dá o brinquedo de volta.
pra fazer rollout de rota que ainda estava expondo coisas que eu tenho cação brother não pô
Esse era o ponto que eu queria alinhar, e aí outra coisa, se você quiser também fazer alguns testes aí. Eu vou precisar daquele PR lá do... que você já aprovou, eu não consegui achar Ah, eu pedi pra galera do time fazer um outro review, mas cara, se... deixa eu ver se a gente já tem... Ah, boa, já temos um da Mari
Ah, já foi a minha geada. Ah, já foi? Eu deixei a alt-média lá. Boa, foi a minha geada. Não, ih, não, não, desculpa, desculpa, desculpa. É... eu tava vendo o PR errado. É... Inti, HUD, Actions...
100% autônomo, que a ideia é que toda segunda-feira, por exemplo, ele gera um backlog de madrugada, por exemplo, olhando três coisas, né? Falhas de segurança, mapeadas que precisam ser resolvidas, já ele vai abrindo um backlog. Refactor numa aplicação de melhorias.
que precisam ser feitas, e o outro eu já esqueci, eu acho que era a cobertura de testes, ele ia analisar a cobertura de testes e ia abrir o backlog automaticamente, nada muito crítico em termos de mudança, a ideia é que ele gere o backlog, né? e processos autônomos durante o dia vai pegando issues, que vai serem criados automaticamente no backlog, e vai criando PRs automaticamente.
Porra, que foda, hein? Criando PRs automaticamente, com um processo... Cara, aí eu quero testar algumas aplicações pra ir direto à produção, né? Aí, muito provavelmente, usando o CodeRapt pra fazer o CodeReview, se ele aprovar, fazer um automerge já pra mandar isso pra próxima, em algum de projetos.
Cara, acho que a gente tem que começar a testar algumas coisas automatizadas aí, porque senão não dá pra ficar abrindo PR no tempo inteiro. Porra, total, total. E review automatizado também, porque não dá pra revisar tudo, cara. Acho que PR de doc, PR de, essencialmente, inclusive de code coverage, tipo, de cache coverage, não...
Enfim, só vai. Vamos confiar que a Yara vai tentar chitar nos testes. Acerte 2 igual a 1 mais 1. É, tipo, não aparecendo coisa assim tá tudo certo, cara Ah não, e aí, assim, eu quero...
diretamente. Por isso eu estou pensando em abrir uma branch a parte e deixar o processo de merge automaticamente para uma branch muito específica. Para testar o quanto o processo automatizado está gerando possibilidade de quebra da aplicação. Só que aí eu vou jogar isso pra um projeto separado, uma brand separada, que aí FireDeploy separado, mas ele tá ali contínuo, né? Analisando continuamente.
É, cara, a gente já passa coisa que a gente não deve explicar como funciona pra frente Acho que ter alguém fazendo isso de forma automatizada é tranquilo, mano É só mais um dev no time. Inclusive o Fer já foi mergeado, tá? Confirmei aqui. Ah, o AWS que é legal, pô.
é isso tipo dá para dar para escredular e transformar isso não organiza ixam workflow tipo é é de boa
Tópico, né, mano?
E aí, outra coisa que eu ia apontar pra ti, cara, aquele ponto do rollback avançou uma coisa, né?
Ponto do rollback? Do rollback do looper automaticamente.
O rollback de deploy em produção, por exemplo, da branch que acabei de mergulhar. mais ou menos é agora a gente consegue identificar automaticamente quando via por request analyzer quando o PR que você tá abrindo um PR de revert a gente só não tá A gente só não está deixando mais soft o processo de aprovação disso. Acho que, enfim, dá para a gente ver se a gente quer fazer.
Principalmente se for um revert e se for um PR emergencial, porque hoje a gente ainda tem alguma fricção de exigência de code review. Esquipar isso completamente é uma perra a mais, só que isso ainda eu tô falando de algo manual.
E a gente tem um certo nível de confiança no núcleo.
de que ele está analisando, por exemplo, se aumentou a taxa de erro da aplicação e ele consegui referter a que ele pode ir automaticamente porque deu problema. Então, sobre esse ponto em específico, não, tipo, a gente não tem algo implementado ainda, mas a gente já avançou em alguns aspectos. Nas últimas semanas, inclusive no Public Question Analyzer, deixa eu até...
Pô, a gente tinha até dez e meia, mas você tem mais oito minutos? Tenho, tenho, tenho. Ah, então fechou. Deixa eu te mostrar uma parada aqui. É... Increditas... Is... Christas Prod, vai.
Eu estou ajudando a galera da Squad de Observabilidade com a definição de alguns baselines. de como a gente observou as paradas, então aquelas ADRs que o Joseph abriu, a gente muito possivelmente vai fazer umas alterações ainda, antes de estarem prontas para review, mas...
Tô me escondendo aqui, pô.
para expirar. É, ela expira depois de 12 horas. Não, 12 horas mais ou menos.
Ah tá, depende da role, essencialmente vai ser 8 ou 12 horas.
O que que a gente tem no Pure Question Analyzer? Tem três tipos de objeto que existem no Cluster que agora existem aqui dentro, que são DataDogMonitor, DataDogDashboard e DataDogSLO. para monitor agora a gente consegue o monitor state de forma programática o que que a galera de
A observabilidade está trampando agora.
Naquela DR que você viu, tem alguns monitores que a gente está definindo como obrigatórios Que o time vai ter que definir em relação à jornada da... Eu preciso ter um monitor que me diga se aquela aplicação está atendendo ao objetivo de negócio dela ou a finalidade dela, no caso do Request Analyzer, esse daqui é um monitor de disponibilidade, esse outro é um de anomalia de Error Rate.
E aí o no data é porque ele não tem erro, então ele está no estado desejado Essencialmente, com esses dois caras, se um deles começar a alarmar, eu sei que eu tenho um problema Ponto. O que a galera de observabilidade está fazendo é, porra, como é que a gente rolauta isso? Como é que a gente começa a ter isso em toda aplicação da Acreditas? Tem algumas mudanças que a gente vai sugerir nas próximas semanas.
Uma delas é monitor de disponibilidade, a gente consegue criar de forma programática, o Nucleon vai lá e cria, tá tranquilo. Monitor que medir se a aplicação está atendendo o objetivo dela, seja um error rate anomal, por exemplo. O que, enfim, não diz muito sobre a aplicação, mas se eu tenho algum problema, os times vão precisar criar e taguear de uma forma...
Tendo essas tags, cara, eu consigo, de alguma forma, quick, ver se a função tá funcionando ou não. O passo a seguir é, tendo observabilidade, alguma cobertura desse monitor dentro da Creditas, o time de developer X vai ajustar o ciclo de deploy do Creditas.
Pra que... Porque hoje, tipo, o que o Clijitas faz? Ele faz um Clijitas Render por baixo dos planos, pega o AppManifest e transforma em 50 mil linhas de YAML. E aí ele usa o CAP pra aplicar essa 50 milhões de EMU e quando o CAP vê que tudo que ele pediu foi alterado ele... ele fala que o deploy foi concluído.
E a gente termina o fluxo de deploy aí hoje. Qual que é o próximo passo? Depois de terminado o deploy do CAP, a gente pretende continuar mantendo o Clipitas rodando. Por uma janela a gente tem que passar a ser definida. Inicialmente a gente está considerando cinco minutos.
para que uma vez os monitores da aplicação não tendo, enfim, começado a alarmar, eu não considero que aquela... a implantação teve alguma mudança de comportamento, então simplesmente concluo o deployment depois de cinco minutos porque não tive mudança de estado.
até que o pep se autobloqueia tem um esquema de manja que eles vão bloquear o que tiver que concluir anualmente Então, na verdade, duas coisas. Para o deployment atual, isso faria com que o Action continuasse rodando. Então, o usuário está vendo que o deployment dele terminou, mas que o deployment dele tem alguma etapa de validação. Ah, tá. Então, essa etapa de validação é...
ela ainda seria visível no vídeo-cam? Exato, é tipo, é o Cliditas que não parou de rodar ainda, essencialmente E aí, pra outro, tipo, o que que eu tenho de risco? Cara, se alguém foi e mergeou um outro PR em cima E aí só que eu tenho uma validação de deployment ocorrendo. O que que acontece? Você vai seguir com o build, tá? Tralalá, tudo normal. Só que o CAP tem um esquema de... Sabe aquele state lock do Terraform?
para evitar o risk condition, CAP tem o mesmo esquema, então eu essencialmente consigo fazer o teu Creditas Deploy falhar porque o CAP já tem um deployment on-goi, e aí você tem que esperar esse tempo.
Então, por exemplo, isso que você aceitou, por exemplo, da Redecodition, a gente conseguiria gerenciar com o próprio Magic Keyword, ou seja, que eu só vou conseguir mergear quando o projeto terminar. Quanto tempo eu posso mergear depois que o projeto terminou?
Olha, depois que o último deploy ocorreu, eu só posso fazer deploy 10 minutos depois. Tem umas regras desse jeito aí, se a gente conseguir padronizar o GitHub, ou seja, se a gente padroniza o CI, que a gente estava falando aí das aplicações. conseguir automatizar as configurações do repositório, usando a ferramenta que vocês tinham citado. A gente consegue estabelecer alguns padrões aqui, que simplifica bastante esse processo aqui também.
Porque aí eu posso ter IAPAS fazendo merge automaticamente e o próprio Merge Queue vai gerenciar esse processo sozinho.
Isso dá para configurar via Safe Settings. Cara, é de boa de fazer isso em todos os repositórios.
Mas, assim, essencialmente, nesse momento a gente tá fazendo esse trampo fundacional, então a gente nem tá estendendo o Criditas pra olhar pra isso ainda, porque... A gente precisa, de alguma forma, conseguir saber se a aplicação teve alguma degradação ou não depois que ela... depois que rolou o merge. A gente tem duas alternativas. Ou essa que a gente está construindo dentro de casa...
Ou a gente paga 8 dólares por comitê nativo para o Datadog e eles entregam isso pronto para a gente. Por enquanto a gente... 8 dólares por comit... por comitter, por comitter, por comitter. Por usuário. São 8 dólares vezes 300 usuários, exatamente. E aí, e roubou também, conta com o usuário.
No contexto do Datadog, sim, tem preço diferente.
É, eu vou cobrar 300 dólares pra cada robô Cara, é mais barato na real, então daria pra fazer com que o único comitê ativo em todos os projetos fosse só o Aurélio, por exemplo Enfim, tem que ver isso aí. Mas a gente consegue pagar pra uma pessoa só?
Eu preciso ler as entrelinhas, cara, não tenho certeza. Porque a gente pode fazer os testes e esse processo funciona, e também se o aponto compensa, né? Se a gente conseguir, por exemplo, para algum... Enquanto a gente está fazendo o topo fundacional, a gente poderia ter aquele agente de IA que eu estou falando ali que faz o processo automaticamente em alguns repositórios e validando com a...
algum cenário com um usuário específico, né? Poderia fazer uma. Não existe o projeto ainda direito, né? É, exato, exato. Mas o lance é, isso faz parte de uma feature maior que é um rolê chamado CI Visibility que essencialmente cria um check no GitHub que você pode tornar obliatório
E aí, esse CI Visibility, você configura regras na console do Datadog. Então, eu quero que, depois que um deployment acontece, eu quero que eu acompanhe um determinado monitor durante X tempo. Enfim, essencialmente é disso que eles estão tratando, mas o serviço é bem massa, só é caro pro caralho. E aí eu não sei como é que eles identificam como interativo, preciso ver se aí...
Eu me pergunto se ele olha para quem fez o merge, seria tão ingênuo para olhar quem fez o merge do deployment, porque daí eu posso ter 50 commiters no... na pull request, mas só uma pessoa fazendo merge. E aí eu vou cobrar por uma só.
É relativamente fácil burlar dessa forma aí.
Bom, mas legal esse negócio aí de... esse ponto... ah, um ponto aí só de... essa janela que você comentou, né, ela poderia ser um parâmetro configurável também, né?
algumas aplicações, né? Algumas aplicações de ter uma janela de motoramento diferente. É, o que a gente pode fazer, inclusive, se você conseguir me listar só uns dois, três projetos, potencialmente esses que estão fazendo parte dessa POP, Cara, a gente coloca o Woodson, o Joseph e o Jean pra acompanharem isso de perto Porque essencialmente o Woodson e o Joseph é quem estão cuidando dessa parte de instrumentação
Então eles já, porra, colam contigo e ajudam você a criar monitors e SLUs para essas apps O que não vai ser trampo perdido e vai ser... E vai ser hora de voo pra gente em relação a teste de campo da DR. E aí o lance de colocar o Gia e o Alan, que são as duas pessoas que têm devolver experience,
é mais para refinar essa essa parte da interface é do como é que o consumo esses dados que que observa habilita colocando no ar e transforma isso em interface faz sentido não acredite É... assim, dá pra já fazer isso agora, cara Dá, legal, eu acho que dá pra pegar aí, cara
se eu causar um incidente ali, é fácil eu resolver o processo, é diferente, por exemplo, de persa eu deixar o processo de bypass ali assim pra fazer com que o bot consiga fazer merge do perna Cara, mas mesmo no caso de person, tipo, beleza, você não quer fazer merge automaticamente, mas bora já começar a olhar pra SLO e monitor, é isso.
Eu acho que eu tenho algumas aplicações para a gente fazer um teste, tá? Que são... Algumas aplicações que são corda, acredito, que são, tá, ROM Application, Persons, né, e Trusted. Nesse caso, como é que você acha que vale a gente fazer esse experimento localizado de auto-rollback?
é você mesmo vai puxar isso ou tem outra pessoa que vai tá olhando porque daí eu sei lá já criaram um canal temporário
Eu não vou delegar nada disso aí para o time, porque a gente não tem nenhum processo. Eu só envolveria as pessoas no momento que a gente quiser escalar algum modelo. Tá bom. Nem que seja escalar por exemplo, ah, eu quero que mais um time agora faça um teste por conta própria e vê se funciona.
Já é. Tá? Vamos... Pode deixar que eu puxo essa... essa... ...trédia coletiva, eu vou contextualizar a galera no ADN, que vai ser daqui a pouquinho. E aí... Putz, a gente... cara... Pra mim tá excelente assim, teste de campo de algo que a gente tá fazendo agora e é o lance de instrumentação, teste de campo de algo que a gente vai começar a fazer depois mas que a gente pode começar a fazer agora também, que é o lance do auto-rollback uma coisa vira um apelo pra outra, porque...
Cara, assim, eu não tenho incentivo para instrumentar aplicações, então, ter adoção aqui é foda. Mas, ao mesmo tempo, se eu tenho incentivo que é 10, você vai ter um rollback automatizado se você quiser. É, porra, não, pera aí, o que que eu preciso fazer? Não, mas, cara, não sou isso, mas é que...
Se a gente consegue criar um fluxo autônomo de IEA, nem que seja resolvendo falhas de segurança, atualizando dependências, fazendo refactoring na aplicação... Não estou nem falando de features, estou falando de coisas que são básicas de manutenção, sabe? Ela está abrindo pegs ali e eu quero que isso seja automatizado cada vez mais. Só que para isso estar funcionando naquele repositório, tem que ter o mínimo de instrumentação nessa aplicação.
Ou seja, vai forçar a gente a ter a instrumentação. Total. E, Kuan, uma dúvida, barra, sei lá, comentário, barra, algo que eu nunca vi a gente falando sobre. Eu sempre fui uma pessoa que odiava comentários de fixe-me em código, principalmente comentário de fixe-me que ia junto com uma thread, com uma isca do Gira.
vincada no texto fixe, mas pensando nesse fluxo de desenvolvimento autônomo, onde eventualmente eu vou ter uma IA puxando uma task e levando algo de ponta a ponta para algo que é... trivial, eu só não quis colocar a mão agora, fico me perguntando o quanto não faria sentido a gente começar a orientar onde a gente gostaria de refactor.
que alguém fizesse o effector pela gente depois usando esse tipo de anotação não sei se você já pretendia olhar para isso, mas... Usando em tudo? Exato! É, eu não tinha pensado nisso aí, tá?
Não tinha pensado, mas assim, dá para a gente colocar um pipeline lá que lê o código em busca de tudo e gera o backlog automaticamente, né?
Mas eu não tinha olhado para esse ponto, tá? Mas... Não, boa. Boa. Parece que tem sentido, tá? Tá. Mas pensando até, enfim, interface para a galera de... Porra, como é que o trigo, como é que eu garanto que algo que eu tô deixando pra trás vai ser achado depois? Porque a Yá pode achar outras coisas, mas não achar o que eu gostaria que ela achasse.
É que eu não tô a fim de refatorar agora, então, enfim, só devolvendo um pouco de backlog que você passou pra mim também.
total. É, não sei se bem, mas a gente usou, a gente usou, com certeza a gente usou. É, só o fato de ter vários bifes aqui que pelo menos vocês pensaram em usar, né?
Exatamente, exatamente. Mas, fechou. Eu tenho que ir para onde ali?
Boa, vou contar a história dos meninos lá dele e a gente já começa a fazer esse experimentozinho e... Porra, tô animado Ah, eu tô animado pra ter um processo autônomo aqui É isso Já não corto mais, eu queria que o negócio não... Que eu não pensasse nem mais em pensar em abrir o backlog também
Pô, inclusive, é... caralho, você falou, tô indo e eu vou perguntar mais uma última coisa, né? Você chegou a ver as medidas de uso autônomo de ar? E... não, não olhei ainda. Tá, porra, eu quase... eu quase interrompi hoje o BPM, então eu falei Ah, foda-se, semana que vem a gente traz, tá tudo bem.
Mas, só não repara a bagunça porque o QuickSight é feio pra um caralho, mas... Pô, a gente tem uma doção até bem interessante, cara, de ir autônoma em alguns times.
de PR com IA. Não, é que aí são duas coisas diferentes, tipo uma coisa é ser um PR com IA, outra coisa é ele ser classificado como autônomo.
Tipo, olhando aqui, deixa eu pegar todos os times, só 2,5% das PRs caem nessa classificação. de autônomos? Só que aí, olhando na última semana, é porque isso entrou recentemente, né? A gente tá com uma função de 89%, na última semana 56% dos TRs foram autônomos.
É, eu acho que vai aumentar bastante, eu acho que no geral, cara...
são raras as vezes que tem comite, comite separado, que não seja de maiar algo que eu percebi que estava distorcendo era a mão de comite eu já estava corrigindo isso no pull request analyzer, mas... Ele tá considerando, por exemplo, o Copalhos também como...
em autônomo, porque o pessoal usa bastante também o Copilot pra concluir, né? Tá, tá considerando o Copilot também. Ele não considerava bem o Clod antes. mas é porque agora para classificar como autônomo hoje a gente olha o bote tipo o bote de sem grepe o bote do copilot essas paradas a gente
usa como forma de deverá calcificar como autônomo ou não mas a gente tá olhando pra JourneyRate que tem o trailer de A então... Se mais de 90% da alteração que está entrando naquele PR tem o trailer que identifica que foi o Clodo que abriu, que fez aquele comite, então eu considero aquela contribuição como autônoma.
Então, é isso. Obrigado.
Cara, tá funcionando, e não tá pesado, porque o que aconteceu foi que o... como é o nome dele? o Perfect Scale só acabou atacando um pouquinho mais de CPU nas últimas semanas que eu fui request analyzer, mas fora isso tá funcionando bem.
processamento, né? Cara, mas o tempo ainda tá baixo, tá baixíssimo assim, ele tá levando ele tá levando papo de meio segundo pra fechar uma análise.
Sim. Nossa, tá bom pra caramba. Tá bem performático, cara. Tô meio preocupado que...
quando ela vê mais coisas ali, né? Isso vai aumentar o tempo de processamento, né? Tipo, vou colocar mais coisas ali também, né? Vai acontecer, mas ainda... Ainda não é um problema.
Eu acho que seria muito bom a gente remover propriedades não reconhecidas pela Creditas e nem pelo Backstage. Eu vi em vários projetos, cara, o pessoal tá querendo um monte de propriedades, tipo... Que a gente não tá usando pra nada, o pessoal simplesmente inventou um negócio ali.
Nem a pessoa que colocou sabe como é que o negócio vai ser usado. Eu acho que a gente tem que fazer uma limpeza ali, de ser mais strict, sabe, do tipo, cara, é só aceitar o que for reconhecido, pra deixar mais enxuto o negócio.
Eu tô, tô... Ah, eu tava anotando isso, é...
Tô colocando os 2DOO pra mim poder trigar o Hardness Plan depois, eu tava pensando em qual pé eu deveria colocar esse 2DOO, mas no final das contas ele tem que ir nos dois, ele tem que ir no...
Beleza, vamos lá para o próximo episódio. Valeu!

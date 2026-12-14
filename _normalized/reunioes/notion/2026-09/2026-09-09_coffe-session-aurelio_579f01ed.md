---
title: Coffe Session - Aurélio
date: 2026-09-09
datetime_madrid: "2026-09-09 14:02"
datetime_brt: "2026-09-09 09:02"
source: notion-meeting-notes
notion_page_id: 3d6ed3be185b819a8b1ce96c579f01ed
notion_url: "https://app.notion.com/p/3d6ed3be185b819a8b1ce96c579f01ed"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2536
raw: _raw/reunioes/2026-09-09_coffe-session-aurelio/notion-579f01ed.md
raw_id: reu-2026-09-09-coffe-session-aurelio
---

# Coffe Session - Aurélio

## Resumo

### Tarefas
- [ ] Tocar uma ideia com Daniel e Ivan sobre integração do plugin de security com o Harness
- [ ] Falar com Evandro sobre como integrar quality gates de security no Harness de forma nativa e obrigatória
- [ ] Alinhar e decidir estratégia conjunta entre engenharia e InfoSec para resolução de vulnerabilidades
- [ ] Definir versões mínimas aceitas para parque tecnológico (imagens Docker, Node, Java, Spring Boot)
### Progresso
- **Automação de correção de vulnerabilidades**: Testes realizados com MCP local e Cloud ADC para abrir PRs automaticamente resolvendo problemas de segurança
- **Agente autônomo**: Criado agente que roda nos repositórios, pega issues do repositório e resolve automaticamente problemas durante a madrugada
- **API Gateway**: Trabalho anterior com API Gateway cobriu parte do problema, mas cerca de 70% das APIs ainda estão expostas e precisam de mapeamento endpoint a endpoint
### Bloqueios
- **Desconexão histórica entre InfoSec e Engenharia**: Times anteriores de InfoSec ficaram isolados, não priorizavam adequadamente e tentavam conduzir backlog na base do medo
- **Falta de estratégia única**: Engenharia e InfoSec seguiam estratégias separadas, resultando em trabalho ineficiente de resolver vulnerabilidades uma a uma sem atacar a causa raiz
- **Priorização invertida**: Foco em vulnerabilidades de bibliotecas em ambientes de dev enquanto problemas mais críticos na camada pública (APIs abertas, permissionamento) não eram adequadamente endereçados
- **Dependências desatualizadas**: Projetos usando versões antigas de frameworks principais (Spring Boot 2, Node 20) geram dezenas de vulnerabilidades que seriam resolvidas automaticamente com atualização do framework base
- **Plugin opcional vs obrigatório**: Plugin de security pode ou não ser chamado dependendo da configuração, quando deveria ser parte nativa e obrigatória do workflow

## Transcrição

Tá tudo ok, Bob?
E aí, bom dia, bom dia!
É, descansar é relativo, né? Porque o alto pro Brasil é o domingo, né?
Então, viajou pra caramba, né? Sim.
Ah, muito bom esse. O cara mandou beijo.
Não, esperando... Ah, deletei não é a palavra forte, né? Eu... Eu desativo eles e espero algum bop... É... Acontecer. Eu olho e... Não, não vai rolar. Se não rolar bop, daqui a uma semana... Vai pra faca.
Ah não, não sei não cara, eu acho que mais é um pouco de mentir à cara. Vou desativar e ver o que acontece, e depois se alguém reclamar peça desculpa, só o que eu vou fazer.
Legal. Cara, as pessoas que vieram antes de você, basicamente ficaram dentro da caverna, é isso que eu diria, tá? Como você mesmo citou aí, que tá nesse segmento, ficaram dentro dessa caverna, né? E a verdade é que nunca demonstraram nenhum interesse de sair dela, ou seja, eu sou de segurança, eu sou aqui, o que eu digo, o que eu falo é lei.
O que eu falo é o mais importante em relação à segurança, porque senão vai causar uma catástrofe irreversível na empresa. É sempre assim, sabe? Ou seja, foi o que aconteceu. Esse que ele injecta o HT-6 é o de menos, mas o ponto é que, cara, sempre foi...
Além do pessoal ficar muito afastado da engenharia, ele sempre foi um time que não conseguia priorizar as coisas. Então a forma como os times usavam era... Vamos anunciar uma catástrofe para ver se as pessoas se dão medo e aí beleza, vamos tentar conduzir o backlog na base do medo.
Então, bem sincero, eu tive muitos atritos, inclusive alguns bate-bocas com liderança de infosec anteriores aí, que não foi legal, porque o pessoal estava bem desconectado da realidade. Então assim, a gente, em engenharia, cara, a gente tem ciência, claro, as pessoas mais certas, elas têm ciência dos riscos de segurança, das falhas, dos problemas, bibliotecas atualizadas, um monte de exploit disponível.
Só que, ao mesmo tempo, a gente também sabe que, enquanto realmente isso, às vezes esses problemas, eles realmente são esportes preterentes, tá? Porque...
tipo, não minimizando o impacto de várias falhas de segurança, mas a gente tem coisas muito mais básicas, né? como falha de segurança, tipo, que são falhas de segurança baseadas em processos e permissoramento, coisas que são básicas, né? Antes de uma falha de um backdoor numa biblioteca XPTO lá, que dá acesso ao cluster e permite fazer um download do banco de dados no RDS da AWS.
Cara, esse é um tipo de... É um tipo de invasão, não minimizando, mas assim, cara, não é tão simples assim, sabe? Ou seja, a gente tem várias barreiras, a gente tem VPN, a gente tem um monte de camadas, né? Até a pessoa chegar lá, aquela aplicação que tá rodando lá no...
no ponto específico. Claro, hoje em dia com a IA, uma vez que ela entra dentro de um cluster, ela vai varrendo tudo, ela consegue explorar muito mais rápido. É só ver o caso da OpenAI recente, Atacante Rugged Face. Então, assim... Só que a gente tem outro problema muito mais crítico, que é a gente tem APIs que estão abertas publicamente e que não tem perfeccionamento claro. Por mais que a gente fez todo o trabalho que a gente fez aí nos últimos tempos, os alunos, o Rafa ali, e a API Gong, cara, essa lei tapou um pedaço do problema.
Eu diria que uns 70% ainda está exposto ainda porque são coisas que tem que mapear endpoint a endpoint e aplicação a aplicação pontualmente. Eu diria que uns 70% ainda está exposto ainda porque são coisas que tem que mapear endpoint a endpoint e aplicação a aplicação pontualmente.
Não é algo que dá pra fazer em massa, de forma tão fácil, né? Então a gente tem muito mais problemas nessas camadas aí, assim, né? Antes de chegar, às vezes, num ponto... Puta, tem a biblioteca dentro de um pod rodando, que só serve pra rodar em ambiente de dev.
Sabe? E aí, o que é que acontecia? Estou dando todos para se contestar. Aconteceu nos times anteriores aqui, né? Não, que temos que atualizar, temos que manter isso atualizado, né? Só que... é a mesma coisa que ficar enxugando gelo, cara, é loucura. Assim, não vai agregar nada mexer numa aplicação que ela só tá rodando em Dev, sendo que eu tenho outro problema na camada pública que ninguém tá olhando, sabe? E aí que tá, esse de camada pública ninguém dispõe.
Ninguém expõe o que precisa ser feito, expõe o número de falhas de segurança, porque é um número absurdo, porque se a gente for analisar toda a biblioteca que a gente tem dentro do nosso repositório, do projeto, cara, é astronômico, aí chegar lá dá, sei lá, 200 mil falhas de segurança.
Quando você olha isso ali, é absurdo. Só que às vezes eu tenho 100 files de seguro nessa camada pública, que não é tão fácil de medir, que ninguém quer atacar isso aqui porque o número é menor, né? Versus o outro ali, assim, olha. Então esse aqui eu consigo trazer um senso de responsabilidade, e esse outro aqui eu não consigo trazer porque tá falando que é 100 só, e eu não sei nem como que eu medir o impacto disso aqui.
Então, trazendo alguns contextos aí de onde que a minha visão tá, posso tá errada assim, mas onde que a área falhou assim nos últimos... nos últimos anos, acredita-se. Abriu espaço pra você falar depois desse.
É, você tinha que organizar a casa, sabe, você tinha que organizar a casa e entender e aterrissar, né, no problema, né, não adianta chegar ali e dizer...
É, você entra jogando, se a empresa tiver uma área de Infosec estruturada, você só segue a estratégia. Mas eu entro tudo em estratégia.
Outro ponto é que em vários momentos a gente consegue alinhar estratégia e engenharia segurando que segue uma estratégia única. Vou dar um exemplo aqui, esse foi um dos maiores bate-bocas que eu tive. na última gestão, tá? Então assim, a gente tinha dezenas de vulnerabilidade em bibliotecas, né, e meio que a gente passou essas dezenas de vulnerabilidade pra distribuir pra todo mundo, resolver, né, e o pessoal tava resolvendo uma a uma, né, como enxugando o gelo, sabe?
Num site local, sabe? E aí o ponto que eu tinha comentado, cara, é assim, não faz sentido, cara, engenharia tem uma estratégia e InfoSec, né, o time do Sequeiros tem outra, tem outra estratégia, cara, não faz sentido atualizar a biblioteca, a maioria desses projetos, tá?
Eles estão com algo muito incomum que está gerando todas essas desatualizações. Cara, é projeto desatualizado na ferramenta principal, tá? Por exemplo, tinha projeto que estava rodando Spring Boot 2. E aí, junto com ele eu tenho uma série de dependências com vulnerabilidades que geram esse problema. Só que assim, não faz sentido eu resolver o problema de vulnerabilidade. O problema não é a vulnerabilidade desses pacotes. O problema é o Spring Boot, que é o firmware principal da aplicação.
que ele que sobe tudo está desatualizado, ele é o principal, ele está desatualizado. Então assim, às vezes a gente tem uma correlação com alguma outra coisa que é em termos de infraestrutura, da aplicação mais básica, que uma vez que eu atualize ela, ela me força a resolver uma dezena de vulnerabilidades ao mesmo tempo, com o único esforço.
Então assim, as vezes eu posso atualizar o Spring Boot 2 por 3, cara, isso automaticamente vai fazer com que atualize todas as bibliotecas, de forma mais clara. E é uma estratégia muito mais fácil do que atualizar a falha a falha. sabe, ou as vezes assim, eu estou com um projeto que está usando o Node20, cara, o Node20 já está desatualizado faz sentido eu ficar atualizando a biblioteca do Axel nessa biblioteca ali só porque está com problema? cara, o problema não é a biblioteca do Axel, o problema é a aplicação ainda está usando o Node20
Então, a gente tem que ver como é que a gente pode casar algumas estratégias de engenharia com infosec, do tipo, cara... Temos que manter o nosso parque tecnológico up-to-date, sabe? É assim, cara, qual que é a imagem docker oficial mínima que a gente vai aceitar pra aplicação de código? Qual que é a imagem docker que a gente vai aceitar pra aplicação node, né? Qual que é o mínimo do framework principal que a gente vai aceitar por causa do Spring Boot, que, cara, por si só, ele já...
ele já resolve uma série de... só manter ele atualizado já resolve uma série de problemas de segurança. Então a gente tem que ver como que a gente casa isso aqui para a gente até fazer comunicações assim que estamos todo mundo numa estratégia única de resolver o problema de segurança e ao mesmo tempo manter o ecossistema atualizado.
Claro, aí vai sobrar coisas, sempre vai sobrar coisas que não adianta mudar para o Node última versão que vai resolver a falha de segurança. Se ela não for extremamente crítica, beleza, ela entra em uma segunda onda depois da atualização do Node. Beleza, agora se ela for muito crítica a ponto de, cara, estamos correndo risco imediato, ok, aí a gente prioriza lá aquela atualização daquela biblioteca pontualmente sem fazer o upgrade do ecosystem inteiro.
Mas eu acho que a gente tem que primeiro focar em garantir que as aplicações elas estão up-to-date em termos do ex-sistema do MagiDocker, né? Porque a MagiDocker, a versão do Node, no caso a versão do Java, ela é mais atualizada, é... a versão do Spring Boot mais atualizado, porque ela é só a base do nosso da NGL. Depois do restante, todas as bibliotecas são obrigadas a subir automaticamente junto com elas.
Claro, aí depois a gente vai ter outros problemas que são falha no código, né? Aí o código a gente tem que resolver... Não tem jeito, tem que ser pulverizado mesmo. Mas eu diria que a maior parte, muitas vezes, são falhas do nosso processo de manter as nossas aplicações atualizadas também.
Cara, eu acho que resolve, sabe? Tipo, a gente conversar, alinhar e decidir uma estratégia de juntas. E aí que tá, eu acho que principalmente quando a gente foca em engenharia, tá? Eu acho que, tirando outras coisas de infraestrutura, mas quando a gente volta à engenharia das aplicações em si...
é importante que não seja uma estratégia de, olha, não é uma estratégia de engenharia e essa é a estratégia de security, não, é a estratégia de, cara, de, sei lá, tecnologia, né, coisas assim, né, em conjunto, né, e elas estão caminhando na mesma, na plataforma, na mesma direção, sabe, tipo, e não ficar um cabo de guerra ali assim, do tipo, olha, a gente está tentando priorizar capacete para resolver alguns problemas, né.
E secreta tá querendo consumir no capacite pra resolver outras coisas que não faz sentido.
Valeu.
É isso aí.
Bom, vamos falar assim, e aí, eu acho que alguns pontos aí, né? Eu fiz o teste, tá? Eu fiz o MCP local aqui para bater o devendo pro hub, e o Cloud ADC eu forcei a partir de um reboot. repositório, pegar todas as páginas de segurança, que ele está apontando lá, e abrir um PR, e o próprio Cláudio investiga os problemas, já traz informações, corrige, e abre um PR, resolvendo praticamente tudo que ele conseguir.
Então assim, com quase nada ali, tá? E eu também fiz outro teste usando o...
o agente autônomo que eu criei, que roda nos repositórios, do tipo, ele pegando as issues do Cprep e resolver automaticamente esses problemas aí, tá? Então esse é um ponto aí de estratégia que muitas vezes, talvez a gente não precisa delegar a maioria dos problemas para os dev resolver, pode delegar para um agente autônomo que está rodando todos os backlogs de madrugada, chega de manhã, alguns projetos que são
3 ele emerge automaticamente, se o projeto tem um tira mais alto, o DEV ele só revisa e aprova e emerge. Então, dá pra gente acelerar bastante esse esquema aí, tá? Então, só pra gente ficar um pouco encerrado aí, tá? Que nem sempre a gente... Talvez a gente precise priorizar a capacidade nos times pra resolver uma série de problemas, tá? Principalmente se eles são muito...
Cara, eles são muito claros, sabe? É uma biblioteca desatualizada, é uma falha no código... É muito claro qual que é a correção, sabe? Muito direto. Claro, eu não vou conseguir pegar, o agente não vai conseguir resolver, não, esse endpoint aqui está aberto para a internet e eu preciso fechar. Ok, o agente vai fechar, mas ele não sabe analisar o impacto em vários outros ecossistemas. Então esse é um caso que tem que delegar para um time, resolver pontualmente porque precisa de análise.
Então só para você pegar algumas palavras, não ficar na sua cabeça e tal.
Sim, sim. E aí, outra coisa, tá? Sobre o pulking, tá? Cara, eu recomendaria muito tocar uma ideia ali com o Daniel e com o Ivan, tá? e afeta o developing. Se ele é um plugin novo que a gente criou, ou seja, um fork que a gente fez para fazer essas atualizações, o ideal é que ele fosse um único plugin do Harness, o mesmo projeto, porque isso serve para todo mundo e a gente coloca as execuções dentro do workflow de desenvolvimento de forma nativa e não de forma inferida, sabe?
Porque assim, eu tenho o Harness e eu tenho o plugin, que ele pode ou não pode ser chamado. Depende de como o Cloud Polish está configurado na máquina da pessoa, o que ele interpreta, agora se eu estou dentro do mesmo Harness, talvez seja o ideal. Eu estou supondo aqui, mas eu acho que vale tocar uma ideia com o Evan.
como que a gente coloca esses quality gate aí de security dentro do hardware, para a gente entregar como ferramenta para a engenharia. E não tem que falar, é, agora você instalou o hardware e também o plugin de security. Você virou opção, não, Sérgio? Virou opção, não.
Podem até ser dois, tá? Mas eu acho que o time de Afecto consegue ajustar de alguma forma, talvez uma aprendizagem, alguma estrutura, que instale os dois automaticamente sempre. O ponto é, como que eu deixo isso não opcional, né?
Isso, mas fala para o Evandro, porque a galera está bem calejada ali no monitoramento do que acontece sempre com o Harleys, tá? Isso, cara, mesmo que assim, no primeiro momento a gente quer seguir talvez separado para poder validar e estruturar um pouquinho mais, mas é importante já manter um canal próximo aí do Evandro para saber, cara, em algum momento eu preciso unificar isso aqui, e não só isso, pegar o que ele já sabe lá de monitoramento em hardware, a galera está
fritada, em como detectar o uso, medir medições, cara, a galera consegue medir até comando lá, tá? Quer digitar, hein?
Fechou então. Valeu.

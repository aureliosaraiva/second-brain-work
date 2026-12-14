---
title: Rentals <> Creditas
date: 2026-07-06
datetime_madrid: "2026-07-06 16:33"
datetime_brt: "2026-07-06 11:33"
source: notion-meeting-notes
notion_page_id: 395ed3be185b815ebc4ceda9a6ddd610
notion_url: "https://app.notion.com/p/395ed3be185b815ebc4ceda9a6ddd610"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2340
raw: _raw/reunioes/2026-07-06_rentals-creditas/notion-a6ddd610.md
raw_id: reu-2026-07-06-rentals-creditas
---

# Rentals <> Creditas

## Resumo

### Tarefas
- [ ] Adequar repositórios de Rentals/Home Fim aos padrões da Creditas (catálogo, code owners, validações de PR) antes que ocorram incidentes
- [ ] Realizar análise de esforço para migração de PHP para Kotlin em Home Fim
- [ ] Alinhar com Moacir e Maçã sobre padronização de stack e migração
- [ ] Avaliar priorização da migração para Q1 ou Q2 do próximo ano
### Progresso
- **Integração de infraestrutura**: Rentals não está mais totalmente apartado da Creditas - agora usa infraestrutura compartilhada e deve seguir os mesmos padrões de tecnologia, pipeline e processos
- **Migração de repositórios**: Repositórios foram movidos da organização antiga (Gorillaz/Venture) para Fintech - deploy antigo em Nuke foi bloqueado
- **Novos padrões obrigatórios**: Aplicações agora precisam seguir checklist de validação incluindo Boy Question Analyzer, arquivo de catálogo, categorização de criticidade, validação de code owner e code review obrigatório
- **Retorno de Tiago**: Tiago voltou de férias, facilitando alinhamentos sobre os próximos passos
### Bloqueios
- **Stack legada em PHP**: Home Fim está em PHP enquanto o padrão da Creditas é Kotlin - isso cria dependência de pessoas específicas e dificulta manutenção cross-team
- **Risco com IA**: Usar IA para manutenção de código PHP gera muitos falsos positivos - time fica "cego" e com alta chance de subir problemas para produção
- **Priorização complexa**: Time de Rentals tem dificuldade de priorização devido à pressão de negócio e recursos limitados (um desenvolvedor em Home Fim)
- **Risco operacional**: Se houver incidente, time precisará resolver problemas de pipeline antes de resolver o incidente em si, gerando fricção e perda de tempo

## Transcrição

E aí? E aí, Lucas, tudo bom? Beleza? E você? Tudo bem, até amanhã.
Alguns modelos de trabalho, algumas mudanças de definições em relação à renda.
o modelo quanto... o modelo que a gente deu muito tempo atrás, né, ver se usa agora, sabe? Garantir, garantir que a gente seja mais alinhado com os parâmetros, acredite que não sei, eu... É que a gente não pode sair do padrão, né?
Boa? Eu... Eu tomei no computador todo o tempo na hora
Não, tranquilo. É que eu saí de Rentals em janeiro, fevereiro. Ah, você saiu... Eu saí.
Então, eu não saí de todos os canais ainda, mas eu já não tô mais com a turma lá, desde fevereiro. Ah, tá. Mas se eu puder ajudar em alguma coisa? Não, tranquilo. Entra no seu lugar.
Não tem produto lá. É o Tiago e tem a Lia, só que a Lia ela não é exatamente de produto, Lia Fantone. Ela é bisdev, ela faz a parte de bisdev lá de negócio, aí ela cobre produtos também, mas não tem uma pessoa que cobre.
Tchau, tchau.
Oi bom dia ou boa tarde para quem tá do outro lado do E aí beleza
é isso o luca sabe de graça por não ter saído de frente é pois é é ali aqui horário mas você pode centralizar em mim depois espalha a palavra
e agora está de férias hein e voltou voltou hoje não sei falei com ele Mas tá ótimo, cara.
Se ele voltou hoje é uma boa notícia, inclusive, para mim, por ter esse tempo de falar com ele.
tempo de vocês, mas era um papo para alinhar alguns acordos que foram feitos no passado. em relação a Hentos, e realinhar também algumas definições aí, porque assim, Hentos ficou sempre ali... Digamos assim, de lado em relação a Creditas, ainda é um produto que não está conectado com o nosso ecossistema, uma série de coisas aí, de invalidação, todo o processo, isso não muda.
Mas eu queria alinhar alguns pontos em relação a parte de, principalmente de engenharia, tá? Eu acho que uma delas ali que foram feitas uma coisa no passado é que... O rento estava totalmente apartado, e eu acho que esse é um ponto que a gente desmultificar, que hoje o rento não está mais 100% apartado.
Ela está usando infraestrutura de acreditas e, automaticamente, ela entra dentro das mesmas regras e padrões relacionados a acreditas, em termos de... Tecnologia em termos de pipeline, em termos de processos, ou seja, basicamente todas as regras acabam envolvendo o Realtors também.
Por que que eu tô comentando isso aí, né? Pra que a gente não entre, por exemplo, em alguns processos, tá, do tipo... O Thiago tá aí, que não deixa mentir, né, mas algumas aplicações que subiram em PHP nova, que estavam tendo que subir, né, aplicações fora de... sendo construídas por fora...
de padrões que a gente já tinha sendo estabelecidos internamente e a ideia é a gente tentar convergir cada vez mais aqui e isso vai acabar gerando uma certa fricção porque vai mudar um pouco a forma de trabalhar direito. Estava seguindo o Aurelio, que isso aí Tiago? Só só um ponto, a gente está falando de homicídios, tá?
Oi? Acho óbvio que você tá falando de Homem-Fim Porque rentas vão ter que estar aqui já daqui a dias e tudo mais É... acho que Homem-Fim que é o que eu tô falando também E a gente se revela o tempo inteiro, até montanhas e tudo mais.
Sim, Rompfim, sim, todo o processo de casa, de casa, de casa, isso. Eu ia comentar algo na linha... Inclusive é um ponto muito bom esse Aurelio, porque eu estava com a Maçana semana passada eu acho, se a Maçana não chegou em você a gente vai chegar já já que você voltou.
Aqui em Catelió, o Lucas tá aqui, ele sabe tanto que eu tô enchendo o saco dele lá nos contextos de plataforma e aqui o Tiago vai começar a pegar no pé da gente pra seguir esse caminho. A gente vai ter que cada vez mais consolidar contextos dentro dos times, porque os times vão ter que ser capazes de atuar em mais contextos, senão a conta não fecha. E uma pedra no nosso sopato é exatamente essa, Aurélio.
é Home Fim, Rentals menos, mas Home Fim tá tão apartado, inclusive, na Stack. Inclusive, é uma coisa que a gente começou a falar com a Maçã, de, pô, como é que a gente quebra esses muros? Um, a gente deveria ter um plano de imigração de stack, anyway, eu acho que a IA agora abre caminho, os cães não existiam. E dois, como é que a gente consegue com que um dovedor...
que tá olhando pra Rentals, por exemplo, ou pra Home Equity, consiga trabalhar em Home Fee, ou Rentals, e acho que isso que você tá falando ajuda nesse sentido. que você está dentro do mesmo padrão, você está dentro da mesma história, que aí é uma questão de contexto de negócio, você vai vendo o contexto de negócio e vai trabalhando. Então, acho que o tema é bem importante essa padronização.
Eu, como o cara de produto, vejo com muito bons olhos esse descaminho em matar o problema do PHP. o quanto antes, para que a gente se incorpore e que as novas coisas não saiam mais nessa época antiga. Então a gente só aprofunda o problema atual. É, mas o desafio é como fazer isso, eu não sei como é que faz, como é que a gente migra, como é que a gente não migra.
dentro desse formato, e até mesmo as aplicações que estão voltando, elas vão entrar, por exemplo, em processos que antes não... estavam dentro do processo de acreditas, por exemplo, casas inteiras, por exemplo, não estavam dentro do Boy Question Analyzer.
Ou seja, os PRs, todos eles estavam fora do padrão, não tinham tagueamento correto, não tinham validações corretas, não estavam dentro do catálogo da Creditas, estavam no lucro. mas com um deploy apartado, né? Tanto é que a gente até bloqueou o deploy de Nuke na nova organização, né? E até o ponto aqui é, a gente moveu todos esses repositórios para dentro da Fintech, né? Ou seja, o repositório que existia antigo lá na Gorillaz...
A Venture lá, ela já não existe mais, né? Então o time vai... Ou seja, automaticamente o time vai ter que adequar esses repositórios ao parão da Creditas aí pra continuar dando manutenção, tá? Isso é um ponto importante, porque se surgir um incidente aí, nesse momento, o time vai ter que resolver o problema de pipeline do workload dos projetos, para a gente conseguir resolver o incidente. Existe um problema de pipeline para deploy hoje?
Analyser, precisa ser uma estrutura organizada, precisa ter o arquivo do catálogo, o info com as informações corretas, categorização, o tipo de criticidade da aplicação. Aí tem outros, por exemplo, validação de code owner, ou seja, quem que é owner dessa aplicação. Então, assim, existe um checklist que é feito hoje, em todos os pairs, para garantir que a gente pode ou não pode mergear esse pair.
Tipo, nenhum PR mais pode ser feito, a gente não pode fazer mais bypass de PR, ou seja, o PR obrigatoriamente precisa de um code review, coisa que, por exemplo, na estrutura que estava ali atualmente, não era um padrão. Ou seja, eu poderia abrir um PR sem nada escrito na descrição e simplesmente fazer a mesma pessoa que abriu o PR, a mesma pessoa que faz o mérito de PR e aprova o PR.
Então, só para explicar alguns cenários aqui, tá? Então, alguns projetos aí estão migrados para lá e eles já estão sob essa nova ótica. Ou seja, se surgir algum incidente, por exemplo, relacionado a... a esse repositório, o time vai ter que organizar antes de resolver o incidente. É importante ver qual são as aplicações que são um pouco mais críticas, né? E garantir que as estruturas estão ok para garantir que o time tenha autonomia no momento em que a gente tiver um incidente, tá?
Então, Thiago, bem-vindo de volta e acho que dá para priorizar isso já antes que aconteça um incidente. Porque se não, puta, se tem um negócio crítico acontecendo ali, a gente acaba dando um tiro no pé, né? É um problema grande, Aurélio? Eu, sinceramente, não.
é assim, é ajuste, só que é algo que o time pode acabar perdendo tempo ou se debatendo muito, por exemplo, no momento que eu estou no incidente, tentando entender o que deveria ajustar agora. Durante o meio do incidente, ele quer um negócio, às vezes, simples para ser resolvido antes. Sim. Então, aqui, no-brainer, acho que a gente já começa a trabalhar nisso já.
Eu já ficava pronto pro desastre, na hora da manutenção, já tá só fazendo, só resolvendo o problema mesmo, sem problema adicional. Legal.
Gente, eu vou ter que sair só um rápido rapidinho, mas eu vou ter que ir daqui a pouco, tá?
Eu acho que a gente vai terminar aqui já, tá? Pessoal, pessoal. Porque a gente tinha definido alguns acordes aí na época com... Falando nisso, você já falou com o Moacir sobre esses pontos? Não, não falei ainda, porque esse que tá na estrutura de foundation, ele tá finalizado lá né, eu nem consegui falar a confirmação ainda. Tá, não, mas a gente leva pra ele também, acho que não tem...
Curioso que a gente estava discutindo sobre essa padronização mesmo agora a pouco. Acho que vai ser super saudável. Ele e o Maçã, acho que não tem nada... Falando por ele, né, mas acho que não tem nada... é muito muito fora do que a gente tá falando não só só aí ajuda útil a horário nessas definições é que o tio sempre ficou mais fora né da escritura então acho que ele vai precisar de um apoio ele para
A gente tem que fazer já no mês que vem, mas eu acho que é importante o time fazer um exercício. Qual o esforço, o que precisa ser feito. Eu acho que o botão tá em box, não é um negócio que precisa ser priorizado, mas é importante o time enxergar e ter talvez uma visibilidade disso, né? Ah, cara, eu vou te dizer que não sei não se não tem que ser priorizado, tá? Porque...
Eu acho que o time pode fazer uma análise agora, que a gente poderia priorizar pra Q1 ou Q2 do ano que vem, mas eu acho que o importante é o time ter uma visibilidade nesse momento, nem que seja respeitando alguma possível migração. Sim, eu não veria, tem que migrar.
O meu feeling de Rentals de quando eu tava lá, tá? Rentals, enfim, tem que apertar a turma de negócio que eles passam, eles são... é complexa a priorização do lado deles ali. Eu acho que é bom já começar a falar que tem que priorizar a D5, tá? É não, e pro Capiru? É que eu não tô mais lá, né? Eu só tô dando essa informação, porque...
Eu sei como é difícil de priorizar lá, principalmente porque tem, acho que é um desenvolvedor que tá em um homicínio só, né? É. Então, assim, eu vou pressionar bastante, pra ser bem sincero, porque... Se eu quero uma estrutura menor de catedral, eu não consigo ter, se eu tiver essa âncora do Mozitec diferente, porque eu vou ter que manter sempre uma pessoa que sabe daquilo para fazer aquilo.
E, puta, não dá. Eu preciso ter uma pessoa que faça cinco coisas. Então, ou a pessoa que vai aprender PHP, pra ser bem transparente, ou ela não vai aprender PHP e vai já trabalhar tudo na linguagem da Creditas, fica mais fácil. E eu acho que não é um processo tão simples, pegar alguém que trabalha com glicótero...
e falar que o que ele tem que aprender é PHP. Não é que PHP é difícil, mas é diferente. Ele tem tanto falso positivo no meio do código que mesmo usando a IA para fazer manutenção, o time vai ficar extremamente refém do que a IA está fazendo. Ou seja, a chance de subir o problema de proteção é altíssima.
Hoje, não é que isso não aconteça também com o time hoje. Mas hoje o time tem Diddy Kotlin e a IA produz Kotlin, logo o time tem o mínimo de discernimento sobre o que a IA está querendo. Então, aí esse é o problema, né. A gente pode botar a pessoa de cóccina pra dar manutenção pra HP Mas eu acho que aí a gente... Mas é isso, a pessoa fica cega, faz bobagem
É mais fácil fazer bobagem.
Se quiser, abre uma thread nossa com ele lá, Aurélio, a gente já vai emendando no papo da Steck, que o Maçã já tá tocando essa história, viu? Começando a postagem.
Mas é a pausa do cinco, né? É, pô, pouquinho, mas vamos. Ah, daqui a pouco, né? Eu ia falar com você alguma coisa. Fala. Pô, saber que a gente tem reembolso pelas sanitas de um monte de coisa. Reembolso de quê? De qualquer coisa. De medicamento, de consulta, de exame, de qualquer coisa.
Aí o que eu estou... Aí a Rafaela tava me explicando que ela fez um monte de exame. No fim, a ETH exerminou a consulta no Brasil e eles pediram reembolso e recebem esse reembolso. Do Brasil? Seguro? Mas será que o nosso plano da direita e da esquerda são iguais? É igual a deles. Ela tirou um print, é igual. A gente tem 150 mil euros em reembolso por ano.
embolso? Não. Ela falou, eu peço tudo. Ele se embolsou 80 dólares sobre o medicamento, desde que tenha receita. Aí eu fui ver e eu falei assim, ah, a gente não perdeu tanto dinheiro porque a gente não compra tanto remédio pra Sofia e eu e o Aurélio não tomamos remédio, então...

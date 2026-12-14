---
title: Ajuda agente produto
date: 2026-10-26
datetime_madrid: "2026-10-26 15:00"
datetime_brt: "2026-10-26 11:00"
source: notion-meeting-notes
notion_page_id: 405ed3be185b81828e7cc4a61e661917
notion_url: "https://app.notion.com/p/405ed3be185b81828e7cc4a61e661917"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: false
transcript_words: 0
raw: _raw/reunioes/2026-10-26_ajuda-agente-produto/notion-1e661917.md
raw_id: reu-2026-10-26-ajuda-agente-produto-3
---

# Ajuda agente produto

## Resumo

<p>
### Tarefas

- [ ] Realizar mais conversas para alinhar o fluxo completo do agente autônomo

### Progresso

- Demonstração do fluxo de um agente autônomo de produto rodando via GitHub Actions
- O fluxo é baseado em <b>issues do GitHub</b> como artefato central de comunicação entre micro-agentes
- Etapas do fluxo apresentadas:
  - <b>Discovery</b>: agente acessa Datadog, gera hipóteses e abre uma issue para cada item encontrado
  - <b>Aprovação por label</b>: issues são marcadas com labels <code>approve</code> ou <code>reject</code> para controlar o avanço
  - <b>Refinamento</b>: um agente de refinamento pega a issue aprovada e a refina
  - <b>Desenvolvimento</b>: outro micro-agente desenvolve com base na issue refinada
  - <b>Code review</b>: um agente chamado "Key" faz revisão de código em repositório separado; se não aprovado, entra um humano
  - <b>Merge</b>: após aprovação, o merge é realizado
- Todos os agentes operam sob um <b>usuário de agente autônomo</b> (não o usuário pessoal), que é responsável por criar issues e abrir PRs
- Foi testado até <b>30 agentes simultâneos</b>; a máquina com 48 GB de RAM chegou ao limite

### Bloqueios

- <b>Gates de aprovação humana no terminal</b>: manter uma sessão ativa no GitHub Actions enquanto aguarda aprovação bloqueia workers, aumenta custo (pago por minuto) e tem timeout de 2 horas — o que pode resultar em perda de sessão
- <b>Necessidade de limite nos loops</b>: o agente não pode tentar corrigir métricas indefinidamente — foi discutido um limite de 3 tentativas para evitar custos altos de LLM acumulados durante a madrugada
- <b>Compatibilidade ao rodar de forma autônoma</b>: o que funciona localmente pode ser incompatível com o ambiente autônomo
- O agente de monitoramento de métricas (a cada meia hora) ainda <b>não existe</b> — foi discutido apenas como funcionaria
</p>

<p>
<p />

<p />
</p>

<p>
<p />

É, não sou aqui. Beleza? Vou do lado de cima aí.

É, aí o Brasil sobreviveu, né? Sei lá, não sei o que vai rolar nos próximos dias, né? Sabe como é que é, né? É sempre uma caixinha de surpresa, né? É, o Brasil tá muito dividido, então...

Consegui votar? Consigo. Fui votar? Não. Porque é longe, né? Eu tenho que ir até Barcelona, né? Pra votar.

Não, cara, vou gastar... Não, não, cara, não faz sentido. Eu vou gastar 200 euros... é... pra ir e voltar.

Não, nem multa. Eu vou lá e justifico. Eu justifico porque eu não preciso... Eu não preciso, é... Então, cara, 200 euros porque é o tempo do metrô. Aí acontece, são duas horas de metrô... Cheguei 2, não, 3 horas de metrô, de metrô não, de trem né, pra ir lá voltar, aí mais 3 horas pra voltar e ainda gasto 100 euros, fora comida que eu tenho que gastar lá também.

Muita vontade.

Tá, você fez isso, você fez isso com o Comprehend, né? Ou você fez isso, você fez uma feature testando tudo isso inteiro?

Antes de a gente pensar em qualquer coisa, de como que a gente coloca uma ali, eu precisava que você mostrasse o fluxo inteiro funcionando na sua máquina, você compartilhando e tudo mais que eu poderia entender, né, mas assim, pode, pode, assim, eu não tenho nada de pois aqui, tá?

Então você... Não tem outra jeita de pôr ele.

Porque eu preciso entender a dinâmica, porque eu preciso saber se você está usando, inclusive, alguma coisa que é incompatível, por exemplo, para rodar autônomo, que às vezes você não percebe por causa... O que funciona, sabe? Funciona no local.

Tô sem.

Sim, sim, to arrumando ela aqui.

Não, não, eu tenho bastante tempo.

Eu cheguei a 30 agentes simultaneamente.

Sim, a minha máquina, ela pediu, por favor, para derrubar essa imagem aí. Não, chegou assim, eu tive que fazer outra coisa com a minha máquina aqui, porque... Parar algumas coisas, pausar, porque começou a não aguentar. Olha que eu tenho 48 GB de RAM.

Se você está com o CTRL-C, pode ver se não terminou.

Isso, aí o Iberê se despeixonou e agora faz de novo pra ver se ele...

É, você pode só botar a setinha pra cima, se você botar a setinha pra cima ele vai pegar o mesmo comando.

Aí é isso.

Você já acessou ali e digitou o código?

Não, o braço não, mas é...

Ah, então...

Então, foi assim.

Dá um... digita... aperta Ctrl C novamente aí, mais duas vezes.

Isso. Escreve só o que eu tenho a dizer.

Copiar e colar? Eu... Não sei, cara. Copiar e colar?

Porque eu sou perrengue sem interface, né?

É, é pra rodar via Github Action, não tem interface.

É isso, não pode ser pela interface.

Não, tranquilo. Aham, tô vendo sim. Tá, aí... Aí esse pronto que você fez, o que é que ele faz?

Uhum.

Tá, obrigado.

Esse comando vai abrir o PR também.

Obrigado.

E aí quando ele para no primeiro gate que você tem que aprovar, ele fica no terminal aqui esperando você aprovar. Ata. Até aí.

Uhum.

Ah, tá. Porque é... enquanto tá rolando aí, né, só pra eu explicar. É que assim, quando é que tá rodando de forma autônoma, né, esses gays aí que são humanos, né, eles não existem, né?

Não porque isso significa que eu tenho que manter uma sessão ativa no GitHub Action até que você aprove. E isso faz com que a gente aumente o custo de rodar, por exemplo, a gente paga por minuto pela máquina do GitHub. E aí, ela vai ficar pendurada durante o limite. Agora, imagine que eu tenho 10 processos, impósitos rodando ao mesmo tempo, e 10 que ficam paradas, ou seja, eu tenho 10 workers bloqueando todos os outros agentes. Eles não conseguem mais avançar. Por quê?

Porque não conseguem escalar tanto dessa forma. Fora o custo que está vindo e vai vindo a fatura depois.

o outro que eu ponto ali, tem o custo, e aí também tem um timeout, ou seja, o próprio GitHub, ele vai matar o processo depois de duas horas se a gente não der uma prova. Ou seja, e aí isso faz com que perca toda a sessão.

E o que acontece é, enquanto eu abro aqui, eu vou compartilhar a minha tela com você também. Quando está rodando aí. Só para...

Eu vou te explicar uma parte do fluxo aqui, você está vendo a minha tela aí, né?

Êêê...

Imagine o seguinte, tá? Você tem a primeira etapa aqui, que é a gente que faz o discomfort, tá? Essa primeira etapa, né, ela se conecta aqui ao...

Só que, como que isso aqui funcionaria para ser um gator autônomo? Então assim, ele primeiro faz o discovery aqui, uma vez que ele faz o discovery, qual que é o artefato? Ele vai gerar um artefato aqui para a gente. Esse artefato aqui, ele vai ser uma isha, isha não é um PR, é apenas uma descrição como se fosse uma gira, uma descrição de tudo o que acontece ali, tá? Como é que a gente geralmente controla isso aqui? A gente controla isso aqui por labels.

Então vai ter lá uma hipótese, no caso, que ele aprovou a lei, e eu vou ter labor. Então assim, você pode marcar uma labor que é do tipo, sei lá, aprove ou rejecte. Uma vez que eu marco a label como aprove, um outro agente vai começar a fazer, sei lá...

o refinamento e aí um outro a gente vai desenvolvendo

E aí funciona assim, tá? Então, assim, todo o processo basicamente são iscos, tá? inclusive, o refinamento aqui, ele não pula de uma jeito para a outra o que ele tem? ele tem uma...

Meu mouse, eu estou com o teclado diferente aqui, e a M aqui, nada mais é do que uma outra issue também. Ou seja, essa issue agora, ela é uma issue que está com uma label refinada, ou pronta para desenvolvimento. Um outro agente vem e pega, ou seja, são vários micro-agentes que estão executando de forma dependente e eles se comunicam via issues.

E outro ponto aqui é, diferente da sua máquina, onde você usa o seu usuário, aqui não tem como usar o seu usuário. Aqui eu tenho um usuário, tá? Que se chama… acredita-se, já…

tá? E esse usuário aqui...

Isso, mas isso aqui também é um usuário, não é só um repositório, ele é um usuário de agente autônomo. Então é ele que vai gerenciar, ou seja, o Discover aqui vai rodar com esse usuário. A Ixo vai ser criada por esse usuário, no refinamento e tudo mais.

Quando for abrir o PR, quem abriu o PR? É esse usuário que abre o PR.

Então, o PR é aberto por esse usuário aqui.

Ou, sei lá, um jungle aqui, sabe? Posso ter um jungle aqui que verifica isso, sabe?

o meu banco eu mando tudo para frente eu não tenho um agente de hoje aqui

Sim, deixa eu botar foco na tela aqui, peraí.

Sim, tudo bem, tudo bem.

Mas peraí, peraí, vou dar a bola aqui, ele trouxe todas essas dali, tá? Isso aí é o que seria daquele ponto que eu comentei sobre o Descobre Aixo, que você aprova o que... O que quer fazer?

Uhum.

Tá, porque isso aqui, como é que funcionaria essa parte inicial, que eu entendo. Talvez a gente possa ter uma etapa a mais ali. A etapa de discovery que eu tenho ali, ela vai ao Datadog, ela pode gerar todas essas hipóteses aqui. E para cada item nesse aqui, o que eu faço?

Eu abro uma lixa. sabe, pra cada item eu abro uma isha, mesmo que você não tenha tratado naquele momento isso ali, mas ele já abriu uma isha pra você investigar, sabe, e aí é. Aí a gente vai lá e começa a traçar uma estratégia um pouco mais avançada. para poder alcançar isso aí. E aí abre isso novamente com os detalhes para refinar. Então sim, dá para trazer algumas ideias nesse ponto.

Bom, e aí quem abre o PR na verdade, o PR que abre é o Creditors e a Agente, ele que fica ali. Aí, a gente tem... é um outro agente, que é o Key, que ele faz code review, esse agente ele tá fora do repositório central Key o outro projeto e ele que faz a revisão aqui dos pads.

Uma vez ele fede na revisão, ou entra um humano aqui.

Eu vou chamar de Deco, né, porque o Mano é meio...

E aí a gente dei um merge aqui do processo, tá?

Aí sim, aí vai pro próximo, tá?

É... mais ou menos, tá?

Mas o que ele faz, por exemplo, beleza, ele tem um loop, o ponto é que assim, quando a gente roda via... aqui, os loops que a gente tem aqui, eles são cromos, eles são agendamentos, então por exemplo, daqui a uma hora eu verifico como é que estão as geométricas, daqui a mais uma hora eu verifico como é que estão as geométricas, ou seja, na verdade eu tenho

Eu tenho agentes que estão, de certa forma, sei lá, posso botar um monitor aqui, que a cada X tempo ele vai lá e verifica se... se algo está dando errado com aquela pull request específica.

Não, aqui eu não estou definindo, não tem esse agente hoje, estou falando como ele funcionaria, tá? Então, assim, eu teria um agente aqui, né, que está a cada meia hora executando e verificando se... como é que estão as métricas, tá? O que ele vai fazer com isso aqui depois, beleza, aí ele tem que ver, porque ele vai ter que chegar no ponto que ele vai ter que desenvolver, né, voltar aqui para desenvolver, abrir o PR e voltar.

Isso, só que aí o ponto aqui é que tem que ter algum tipo de loop, loop não, do tipo ele não pode fazer isso mais do que 3 vezes. Porque se não, imagina só, se não ele for dar de madrugada, imagina só, se der algum problema ali, ele vai fazendo ali e quando chegar de manhã tem mil dólares de LLM.

É, sim. Então só pra... Só pra ver.

Beleza, o que é que a gente tem que fazer aqui, vamos ter mais algumas conversas para a gente falar aqui como funciona o fluxo, antecipando algumas coisas aqui. Pode pausar, fica à vontade, depois a gente... Isso, pode ser. Tchau, galera.

É, eu só não consigo 4,5 mil, então acho que 4,6 a 5 mil.

Sim, sim, posso, posso, porque agora acabou o horário de verão aqui na Espanha. Eu consigo trabalhar até quatro horas da tarde no Brasil.

Tá bom. Tá, fechou então. Fechou, valeu.
</p>

---
title: Alinhamento sobre Débitos e Arquitetura ‣
date: 2026-07-08
datetime_madrid: "2026-07-08 18:54"
datetime_brt: "2026-07-08 13:54"
source: notion-meeting-notes
notion_page_id: 397ed3be185b80c09803ddc25192fb49
notion_url: "https://app.notion.com/p/397ed3be185b80c09803ddc25192fb49"
series: Avulsa
type: Alinhamento
language: PT
topics: [Débitos veiculares, Arquitetura, AutoEquity]
people: []
has_summary: true
has_transcript: true
transcript_words: 1625
raw: _raw/reunioes/2026-07-08_alinhamento-sobre-debitos-e-arquitetura/notion-5192fb49.md
raw_id: reu-2026-07-08-alinhamento-sobre-debitos-e-arquitetura
---

# Alinhamento sobre Débitos e Arquitetura ‣

## Resumo

### Tarefas
- [ ] Direcionar o time de estruturação e reestruturação para fazer a construção necessária, consumir dados e registrar na LAPI
- [ ] Entender melhor com o Edu sobre a consulta direta que já foi feita em Asset
- [ ] Parar o trabalho atual do time de motores - não precisam fazer mais nada do que estão fazendo
- [ ] Voltar para a prancheta e pensar se precisa da solução com driver
- [ ] Puxar alinhamento com o time de formalização para sexta, provavelmente no GT de manhã
- [ ] Abrir uma thread com Gabi e E2 para alinhamento antes de comunicar para todos
- [ ] Realizar testes entre hoje e sexta
- [ ] Levar decisão no GT para o Lucas sobre o fluxo manual
### Progresso
- Conversa com Gabi resultou em proposta de fluxo manual: time de formalização faz processo manual enquanto solução ideal é desenvolvida
- Redefinição da arquitetura: Assets deve consultar débitos diretamente nas APIs da ZAPAY, sem usar política como fonte de dados
- Política deve ser usada apenas para decisão, não para armazenamento ou exibição de dados
- Edu já tinha feito a consulta das APIs diretamente em Asset
- Estratégia atual validada: Assets consulta débitos, registra na LAPI, e informação aparece para o cliente
- Decisão de não precisar da política para a solução atual - pode usar solução que Edu fez consumindo direto das APIs
- Plano de deploy: se time de formalização topar o fluxo manual, sobe topape incluindo débitos na segunda; se não topar, sobe apenas topape sem débitos
### Bloqueios
- **Problema de arquitetura**: uso de política como fonte de dados em vez de apenas para decisões
- **Casos específicos de grey zone**: débitos de clientes do Rio Grande do Norte e Mato Grosso do Sul estão gerando grey zone
- **Necessidade de alinhamento com time de formalização**: ainda não está claro se aceitarão o fluxo manual proposto
- **Dúvida sobre solução ideal**: precisa avaliar se a decisão de pagamento de débitos muda com frequência suficiente para justificar uma política
- **Dependência do time de BSP**: precisam entrar nas APIs para saber débito linha a linha e gerar boletos

## Transcrição

Daí eu ajusto a reunião para as duas. Para as duas, não. Era duas e meia. Para começar as duas e quarenta e cinco. Eu fui falar com a Gabi de todo esse enrosco para o perfil de débitos e aí ela falou, Tati, não sofra, põe para o time de formalização fazer manual e acabou, sabe?
Enquanto a gente faz uma solução ideal ali. E eu já tinha tentado ir por esse caminho de formalização, mas não deu muito certo, né? Mas aí a Gabi falou, não, me coloca no serpente e a gente fala que vai ser assim e acabou. E aí, dado isso, meio ruim, né? Mas, enfim, foi ao extremo que chegamos.
Qual é a proposta pra mim? E aí depois a gente, pelo time de orchestration, que tem conceito de assets, você me ajuda a pensar nessa solução com driver, que eu entendi que é a solução ideal. para a gente endereçar na sequência. A gente vai ter a política de contratos que vai fazer a consulta de débitos na ZAPEI e eles também conseguem fazer a consulta de regras específicas.
Mas tudo dando grey zone, então tipo, o cliente tem débitos, ele é do Rio Grande do Norte ou Mato Grosso do Sul, vai dar grey zone. E aí o output dessa política vai ser sumarizado por aqueles quatro itens de PVA, multa, sei lá o que mais, e vai ter um quinto que é esse regras específicas, não sei se vai chamar esse nome, mas enfim, vai ter um quinto output.
Esses Outputs, Assets vai consumir esses Outputs e registrar na LAPI. Pra quê? Pra gente poder continuar mostrando no banquinho que existem débitos a serem quitados. E aí, se eu quiser, eu crio alguma coisa no portal de operações, mas eu vou até fugir disso. Porque daí, com essa construçãozinha aqui inicial, eu consigo viabilizar para o cliente ver na...
na aba de resumo, no componente de resumo, os débitos e também consigo informar no banquinho esses débitos sumarizados. E aí é o alinhamento que a gente vai fazer com o time de BSP para eles entrarem nas API. para saberem o débito linha a linha, que é coisa que eles já fazem hoje, pelo que eu entendi. E vamos passar a olhar no DETRAN, se tiver aqui alguma particularidade Rio Grande do Norte.
e Mato Grosso do Sul, e vai lá, gera o boleto e paga.
sabe? Isso aí é um efeito de arquitetura gravíssimo pra gente, sabe? Assim, política é decisão, pessoal. Política não é fonte de dados, né? Fonte de dados, quem deveria consultar é a Asset e diretamente nas API, né? O que acontece, né? A Asset poderia executar uma política para tomar uma decisão de o que pagar.
Quem deveria consumir todas as dívidas do cliente é a Asset, a gente não pode simplesmente usar a política para armazenar, para imputar os dados ali, até porque, por exemplo, o cliente visualiza até o sumário exato na tela. Esse crédito aqui, tá, ele tem que ser consumido de assets, tá, não da... Tipo, existe uma política, não é uma política política, a gente não pode usar ela como um mecanismo pra mostrar dados pro cliente. Porque a política, ela foi feita pra tomar uma decisão.
Tá, mas daí assim... Aqui é que a gente tá divergindo bastante, sabe, nesse ponto. Tá. Aí, Aurélia, então assim, eu não preciso da política. para agora, certo? Eu poderia fazer aquela solução que o Edu fez, que a gente consome direto, Assets consome direto das APIs e aí não daria para consumir as regras específicas, mas a gente poderia cadastrar uma regra, se Rio Grande do Norte
O Mato Grosso do Sul, também, downgrade zona.
Então, eu não preciso da política, certo?
o processo aqui tá e aí depois para evoluir da solução ideal de tipo ter uma política para tomar decisão e daí vocês falaram do driver e tal como é que isso se conectaria com a sete
com a transônia para fazer a classificação do que deveria ser pago e o que não deveria ser pago, tá? Vale a gente entender se a decisão de que tem que ser pago ou não ser pago é uma regra que muda com tanta frequência a ponto de eu precisar de uma política, sabe? Talvez eu não precise de uma política pra isso. Talvez a solução que o Edu estava fazendo dentro de Asso já resolva, já, sabe?
Nem tudo significa que eu... Nem tudo eu preciso mais de uma política. A política não precisa tomar decisão de todo, ela toma decisão de risco, né, quer dizer. Tá, mas aí como é que eu coloco aqui, é tipo, é pra consulta? de débitos nas AP, e aí Assets dá essa aqui, só que dá na Output, né?
Isso, na verdade, é isso aí. Assets, consultadores... Assets console... Ah, tudo bom, pode ser direto aqui. Isso. Assets... Consulta débitos NAZAPAY, aí daqui já dá para eu integrar para aparecer lá para o cliente ou tem que ter alguma coisa no meio do caminho?
suficiente. E aí esse aí de baixo... Eu já voltei, né? Não precisa. Mas vai precisar também, tá? De ácete vai formar a lápide também. Ah tá bom aí eu posso aqui e é isso para estar na lá para poder aparecer no banquinho
ponto, tá? Então, eh, cadastrando na LAP, tá? Porque a LAP precisa ter o o que que tem tinha de dívida naquela proposta, tá? Mas assim, lá no porquinho, a gente só tem informação se tem débito ou não, né? Então, mas vai continuar isso? Eu não preciso fazer nada?
Não, porque eu não quero essa dependência com o Boitinho, lembra? Mas daí como é que o pessoal de BSP vai saber que tem débitos a quitar? Não, a gente recebe a informação, mas... a gente recebe uma informação só que tem internet, mas não... Isso, isso vai... Não, tudo bem. Não, tudo bem, mas isso vai continuar existindo ou eu preciso fazer alguma coisa pra... Não, não, isso já foi existindo. Isso já existe. Mas é... Tá, aí só pra eu entender, dá um...
da onde que vem essa informação, lá para o banco. Ah, então tá certo essa estratégia que eu fiz, tá bom. Tô começando a entender a parte técnica, Aurélio, para destravar esse negócio. Vou começar a entender esses negócios. Mas tá bom, então beleza. Não sabia que era, não tinha entendido que era um problema isso que eu desenhei, então pode ser assim, tá ótimo. Eu só vou direcionar o pessoal de estruturação e reestruturação.
para fazer essa construção que não está sendo feita e para consumir daqui também e para registrar na Lapa. Eu sei que eles estão fazendo isso, mas eu não sei se dá consulta direta, enfim, eu vou entender melhor com o Edu e o Edu ajuda.
também, sabe? Tá. O Edu já tinha feito a consulta das AP diretamente em Asset já. A Unipadu. Tá lá já. Ah, aí depois eu só preciso do desenho da solução ideal com driver, deixa eu colocar a solução com driver, e aí isso a gente já faz pela squad de orquestração depois, acho que é melhor.
E a solução ideal é a gente ter que analisar ainda se...
tá bom que é o que você falou precisa de política não precisa
crítica o negócio que é uma decisão binária isso aqui a gente pode falar com mais calma depois tem problema a única dúvida que eu tô para fechar aqui e aí deu tempo da gente se alinhar Eu falo para o time de motores parar o que está fazendo, eu falo para terminar de fazer a política com os outputs sumarizados, porque até então tinha falado isso para o Fernando, falei, Fernando...
determina o que você está fazendo, sumarizado mesmo.
Não, espera, calma.
Tem que parar, eles não precisam fazer mais nada do que estão fazendo. A gente vai voltar para a prancheta e pensar se precisa da solução com o driver e tal. Isso, isso, isso. Tá. No máximo tá.
Acho que antes da gente alinhar com todo mundo, só para não gerar um caos, porque daí a última coisa que faltou falar com você, que daí eu combinei com a Gabi, é fechamos esse escopo aqui, que daí tem que alinhar com o time de formalização e aí eu vou puxar esse alinhamento para sexta, provavelmente.
mais sexta no GT de manhã, o que que eu falei pra ela? Falei, Gabi, topape, a gente tá pronto pra subir. A gente vai fazer um teste entre hoje e sexta, testando tudo certo, topape, eu consigo subir. está com esse problema de débitos. Se o time de formalização topar seguir esse caminho, segundo eu consigo subir topap incluindo débitos também. Se eles não toparem, eu queria alinhar com você da gente subir só topap e depois a gente vê
como que evolui para subir com débitos. Ela falou, então leva. E aí ela falou, leva essa decisão no GT para o Lucas também, para ver. Lucas, estamos alinhando o fluxo manual. dando certo a gente sobe na segunda, não dando certo a gente sobe sem déficit, tudo bem? Então ela sugeriu fazer esse alinhamento, entendeu? Então eu tô... e aí ainda tem esse alinhamento do fluxo manual com o time de formalização.
Então, eu só estou na dúvida, antes de sair falando, você falando qualquer coisa para todo mundo. Eu acho que é bom... Eu vou abrir uma thread, eu, você e a Gabi, pode ser? Só para a gente se alinhar ali e aí a gente... também, tá? Vou por o E2 junto, então. Fechado. Fechou, então. Valeu, falou. Valeu, até a próxima.

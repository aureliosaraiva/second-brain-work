---
title: Checkpoint - Consent API
date: 2026-09-16
datetime_madrid: "2026-09-16 15:04"
datetime_brt: "2026-09-16 10:04"
source: notion-meeting-notes
notion_page_id: 3dded3be185b81ada1d3edf6a8aa1212
notion_url: "https://app.notion.com/p/3dded3be185b81ada1d3edf6a8aa1212"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2218
raw: _raw/reunioes/2026-09-16_checkpoint-consent-api/notion-a8aa1212.md
raw_id: reu-2026-09-16-checkpoint-consent-api
---

# Checkpoint - Consent API

## Resumo

### Tarefas
- [ ] Tom implementar integração da Consent API com [Customer.io](http://Customer.io)
- [ ] Adicionar diagrama na PRR documentando quem alimenta a Consent API e como as informações chegam
- [ ] Criar namespaces da aplicação
- [ ] Abrir ADR para a aplicação
- [ ] Levar questão de conflito entre parcerias e oferta de cartão para Jota, Daniel e Lucas
### Progresso
- **Solução para parceiros implementada**: Base de consentimento criada que bloqueia comunicações promocionais de marketing via Braze para parceiros
- **Integração Braze funcionando**: Tom confirmou que a integração com Braze já está operacional - assim que a Consent API for ao ar, o bloqueio começa a funcionar
- **Solução completa em andamento**: Charley, Tom e Carlos estão trabalhando em uma solução completa que resolverá todos os problemas identificados
- **Zanon envolvido nas discussões**: Zanon está participando das discussões para encontrar o caminho e apresentar para todos os envolvidos
- [**Customer.io**](http://Customer.io)** pendente**: Integração com [Customer.io](http://Customer.io) ainda não está implementada, mas Tom também fará essa parte
### Bloqueios
- **Aprovação para produção**: Há menção de que falta aprovação para subir em produção, mas não há solicitação de revisão pendente
- **Conflito estratégico com parceiros**: A dinâmica de parceiros entra em conflito com a estratégia de ecossistema da Creditas - Sérgio direcionou oferta de cartão para 100% dos clientes, mas isso conflita com acordos de parceria (especialmente Auto)
- **CCB-Mãe e cross-sell**: O novo modelo de contratação CCB-Mãe permite oferecer outros produtos sem refinanciamento, mas há dúvidas sobre aplicabilidade em leads de parceiros vs. clientes já convertidos
- **Questões contratuais não resolvidas**: Necessidade de avaliar contratos de parceiros existentes para entender impacto de multas e perdas se houver descumprimento
- **Liderança ciente mas sem resolução**: Forcano e Maçuc já foram informados sobre o conflito, mas a questão precisa ser escalada para garantir clareza sobre os conflitos de interesse

## Transcrição

Ainda bem que apareci, então, né? A gente queria trazer o status do que a gente fez e tentar entender... como que a gente pode seguir com o trabalho, porque a gente conseguiu chegar numa solução que resolve aquele isqueiro específico de não mandar comunicação promocional de marketing via Braze pra parceiros, a gente chegou no caminho e a gente fez parte da solução pra isso.
A gente tem agora a base que... a base de consentimento que salva e que a comunicação pode consumir para bloquear e a comunicação está fazendo o trabalho para fazer essa trava. A gente precisa atuar ainda, é para o que chega pela customer. Chega pela costume aí hoje, a gente tem um trabalho ali com o município ainda pra fazer esses bilhetes. Aí depende do tom ali, do pessoal, né? Isso. A gente já definiu, redesenhou qual é a solução, mas falta dois anos. Sim.
Então, acho que essa é a coisa que está mais latente de dor, assim, porque já aconteceu dois problemas, na verdade três e a gente não pode ter um quarto. Então, daí o que a gente queria ver com você é te dar clareza que isso não resolve todos os problemas.
Isso é só um pequeno easy case que uma dor que a gente precisa resolver no momento para evitar que tenha um problema maior. Do mesmo jeito que exclusão de conta, a gente vai trabalhar na mesma dinâmica de... Vamos resolver agora, tentar entender. Mesmo que a gente bater trabalho lá na frente, a gente precisa travar isso agora, porque a gente tá muito perto de ter problemas. Então, a NPD pode... trouxeram pra gente, teve o Uber, tomou a primeira multa, então a gente tá...
dá pra ter exclusão de conta? Então a gente tá tentando mapear esses UKs que são mais críticos, mas nenhum dos dois resolve todos os problemas. Para resolver todos os problemas, a gente colocou o Charley, que é o staff de app, para começar a pensar na solução completa que conseguiria resolver todos os problemas de todos aqueles IKs que você trouxe para a gente.
Eu acho que a gente precisa manter a recorrência ainda dessas discussões aqui. O Charley, eu acho que não é a pessoa ideal, o Charley tá lá no Contexto e Épera, a gente tá falando do contexto da crença inteira. Na realidade, ali é um grupo que tá o Charley, tá o Tom e tá o Carlos, tá? Ah, tá. Beleza. E aí eles estão responsáveis por encontrar entre eles ali uma solução e conversando com as pessoas que fazem sentido.
Então, o Zanon já tá participando da discussão também junto com eles, pra eles tentarem encontrar um caminho pra ir apresentando pra todos os envolvidos. Se o Zanon tá tocando essa frente ali junto com eles, eu não preciso nem me envolver tanto aqui. Não precisa nós dois tocando essa frente aqui. Eu puxei, eu tinha envolvido o Zanon, mas acaba no final essa parte toda do escopo dele.
Agora, essa parte específica de eu falando de parceiros, acho que falta só uma aprovação sua pra subir em profissão, não é isso? Ah, acho que você tinha pedido alguns ajustes, mas não fez isso não. Acho que o time já fez, né? É, o Carlos já fez. no... VRM, é.
Ah, é que não tem nenhuma solicitação aqui pra mim de revisão, assim, não chegou nada aqui.
A gente consegue resolver essa dor pior? Pelo menos a dos parceiros, a gente já tem uma tranquilidade maior. E aí... conforme a gente avançar na solução geral, a gente fecha ali com uns a uns, a gente chama para que vocês conheçam a solução, para ter algum ponto que talvez a gente deixe passar.
Essa parte do app é porque é o único local que o cliente hoje tem a capacidade de atualizar o dado dele. Então, assim, telefone, e-mail, hoje, em qualquer outro lugar, não permite. Lá permite o catálogo.
não passou, por isso que estamos envolvendo o app, porque a questão de habilitar ou desabilitar o produto vai ficar tudo lá, onde está na parte de análise. Na área do cliente, né?
que depois que a gente definir a solução, talvez seja necessário fazer o Universal para se desenvolver, porque a gente não sabe qual vai ser o time que vai fazer.
Mais uma dúvida, ok, a gente coloca a aplicação no ar ali, amanhã, e começa a alimentar ela com os dados, tá? Ok, quem vai integrar ela com a Brazy? Para poder se manter sincronizado. Então, essa parte já está... Falando com o cliente do Tom agora, ele falou, não, já funciona. Assim que ele colocar lá, a gente já começa a consultar esses dados da Constante API e a gente já consegue fazer o bloqueio da Breeze.
Em communications. Mas não precisa fazer mais nenhuma alteração. Isso já está funcionando. E isso vai valer também para a Customer.io? Para a Customer ainda não está implementado. Ele precisa implementar para que funcione da mesma forma. Mas quem vai fazer isso?
O Tom também? O Tom também. Só o que falta também na PRR, na hora que abrir a solicitação para criar a improdução, eu acho que vale só um pequeno diagrama de quem vai alimentar ali. Só para ficar documentado ali. Aí é só o documento, aí a gente só finaliza esse detalhe de documentação.
E aí a gente já cria os namespaces dessa aplicação aqui.
Eu acho que vale entender como é que vai funcionar essa integração, ou seja, a gente já sabe que existe a Consent API e que vai ter os dados, mas eu acho que vale trazer na documentação como que as informações chegam na Consent API. Pelo menos essa de parceiro, não precisa entrar em todos os cenários, como que isso alimenta a Breeze e alimenta a Kashima Yone.
O maior risco está na brazing, são comunicações promocionais de marketing, porque a maioria é comunicação transicional, então provavelmente o problema é na palavra. A não ser que tenha alguma régua fora do mapeado, que o time de Saria me disse que eles já conseguiram remover todos. Então provavelmente fazendo isso a gente resolve o grosso.
E aí ele ia padronizar isso e ia dar um tempo para os demais times se adequarem e depois desse tempo o sistema não ia aceitar mais essa falta de padrão, porque sem o padrão não tem como barrar. Aí isso deve ser uma segunda etapa ali já, depois que o já-consciente estiver rodando, tiver todos os dados, aí vem essa segunda fase ali de adequação, prazo... Deve ter sido isso aí. Aí é... Ah, como é que fez? É, eu acho que tem ainda, tem um outro item ainda que a gente precisa avançar, tá?
Eu acho que... que é toda essa dinâmica de parceiros com o Ex-Sistema, tá? Porque isso vai dar problema bastante ainda. Assim, a gente tá falando em comunicação, né? Mas a gente tá vendendo cartão pra todos os clientes da Autoex.
todos, é regra, o Sérgio mandou, liga pra todo mundo, né, e aí tá, se alguém não, alguém tem que assumir a frente desse negócio aí com o jurídico e com a área de negócios, porque a ordem do Sérgio é, liga cartel pra todo mundo, cross-sell pra todo mundo, ou seja, essa questão de parcerias aqui tá entrando em choque com o que a gente tá recebendo de diretriz do Sérgio.
Mas aí é só quando a pessoa já é cliente, não é só do lead. É só quando ela já virou cliente, não quando ela ainda é um lead sem fechar o cartão. Quando é um lead, se a pessoa vem e envia lá, o cartão já é cotado, já é liberado automaticamente. A pessoa tem que fazer exclusivamente o opt-out na jornada para dizer, eu não quero o cartão.
Por padrão, todo mundo nasce com um cartão. Então, é por isso que eu estou dizendo, alguém tem que puxar essa frente aí porque isso a gente não vai barrar, assim, ou seja, tá ligado? E vai costumar ligado, né? Porque isso a gente não pode, eu não posso ir lá e dizer, não, eu vou bloquear isso aqui porque a diretriz que a gente tá recebendo é de que...
Eu já levei esse tema para o Forcano, então o Forcano está por dentro, eu expliquei toda a situação também, tem uma thread lá, o Maçuc também, então se vocês quiserem se aprofundar aí, a gente já levou esse tema aí, porque ele entra em conflito com toda a estratégia de ecossistema da Creditas.
independente, independente, todo mundo nasce com um cartão
Mesmo que não sobre nada, você sai com o cartão. Já chega na casa da pessoa, tudo certinho? Já. Vai liberando o saldo.
Vai aumentando o limite à medida que ele vai quitando. É, e acho que isso deve ter que levar pra ligão mesmo, porque fechou o contrato do parceiro, tem que estar claro lá que cartão de crédito, não é, Júlio? É, tem que ir, e até entender os contratos que já estão assinados, né?
É, então... Tem vários, acho que a gente... É, deixa eu ver. Não sei se tem vários, não, tá? Não tem, não tem. É, porque eu não tenho privilégio de ver o contrato. Ah, entendi, entendi. por isso, né? A gente tava oferecendo seguro de alto, que é alto também. Não é produto de alto. Eles dizem, não, a gente só tem alto. É, só alto. A gente não quer seguro, não. Aí, cartão também é meio que um agregado, né?
É o produto que eles têm, né? O cartão. É diferente, mas eles têm. Esse é o maior problema.
E é ruim. Vale essa coisa mais urgente agora, sair daqui e já levar pro Jota, Daniel, Lucas. Falaram, galera, tem essa questão e a gente precisa de vez guarda. Mas a gente tem um cuidado aqui, que é o Sérgio, Furkan e o Masu. de acordo, então a gente tem, tá resguardado que essa decisão não acredita, agora é entender como que a gente... É, mas é que, tá, eu acho que assim, é uma decisão que não acredita, tá, mas talvez as informações não estão chegando de forma clara, por exemplo, pro Sérgio, os conflitos de interesse com os parceiros, tá?
Talvez ele tenha isso na cabeça dali, mas tá lá perdido, lá, enquanto alguém não puxar essa memória de que existe esse problema...
E o que acontece se a gente fazer isso, recinto de contrato, paga multa, o que acontece? Aí você perde os números do PICPEI, se o PICPEI não tiver um contrato com a gente, qual que é a perda que a gente tem? E ele cobrando multa, qual o valor da multa?
É, porque, assim, hoje na esteira que a gente inova de Outback, em qualquer uma delas, não existe nenhuma trava por parceiro, assim, não é sempre, não existe. A hora que a gente falar, vamos liberar o 100% para todo mundo, isso vai para 100% independente da origem do lead, né?
Cliente novo, porque isso está em volta com a questão do CCB-Mãe, um novo modelo de contratação. Com a CCB-Mãe eu posso oferecer outros produtos sem fazer um novo refinanciamento. Esse que é o ponto, né?
Mas isso é uma dúvida, porque é uma decisão muito ruim se o cliente tá na nossa base. É nos clientes. A gente não pode oferecer outros produtos, fazer cross-sell. Cara, isso é muito ruim. Não é o cliente nosso não, é os que são, vem pela primeira vez pra gente através deles. Mas depois que fechou, não dá pra ter uma regra assim, não posso oferecer outros produtos, se isso for... É, assim, mas eu acho que o problema não foi nem depois que fechou.
A alta liderança foi fazer um teste lá e já recebeu o e-mail. Aí, pô, mano, fechei nada, não contratei nada, já... É, então tem que entender se é cliente, depois que fechou, a gente pode oferecer produtos nossos diretamente... Ou é só se foi o LIDE que chegou e que ainda não contratou e que a gente já tá querendo oferecer outra conta. Tem que separar também. Se eu não me engano, tá? Posso...
não está lembrando corretamente, mas muito provavelmente a nova esteira de top-up, quando a pessoa fizer um top-up, a gente vai quitar o contrato anterior e vai criar uma CCB mãe já com... não tenho certeza se a gente já vai liberar o cartão no processo de top-up junto.
Então, é clientes novos, mas talvez a gente pegue clientes antigos, inclusive, porque à medida que eles vêm fazendo top-up, a gente tem uma volumetria, porque a ideia é converter todos os clientes para receber mãe.
É, acho que não vai dar de vocês, mas o nosso trabalho é manter eles informados, isso é uma questão. Mas beleza, isso é importante, ainda bem que você avisou a gente. Acho que ninguém estava com essa visão aí. É, eu avisei o Fulcano já, meu atleta, então já está ciente, tá? Mas tem tanta coisa que as coisas vão passando perdidas por aí, né?
Tá bom, então. Aí vocês abrem lá o ADR lá pra aplicação e a gente vê.

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/405ed3be185b81fd8f10cf346b2a9c7c as of 2026-10-26T17:07:01.076Z:
<page url="https://app.notion.com/p/405ed3be185b81fd8f10cf346b2a9c7c">
<ancestor-path></ancestor-path>
<properties>
{"title":"Antecipo + Tako"}
</properties>
<content>
<p>
### Tarefas

- [ ] Definir escopo da primeira entrega e os use cases suportados (considerar que nem todos os RHs mandam CPF ou salário) [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8038b69cd659426f9dee][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80caa0f3ea6df672597f]
- [ ] Avaliar dados que a TACO enviará sobre colaboradores (CPF, e-mail, salário, margem disponível) [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8024aa03cb9c71558ce6][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b806f8ebed2a10ff152a4]
- [ ] Analisar as opções de arquitetura discutidas (A/D são equivalentes; B é a única sem dependência do Dexter) [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8030a402c60f450c8f0d][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8070b72ee8c6577efdc8]

### Progresso

- <b>Contexto atual:</b> Toda a stack do Antecipo (portal RH, integrações, contratação) é centralizada no Dexter — não há separação real entre os componentes [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8025ae4ceeec010e7871]
- <b>Proposta discutida:</b> Construir uma nova solução de integração com a TACO, com nova base de dados (empresas + vidas), bifurcando a aplicação para sincronizar tanto com o Dexter quanto com o novo sistema [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b800e8e9dc98dba877e9c][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80648a30ca24389c36e9]
- <b>Estratégia sugerida:</b> Começar pela integração nova com a TACO (sem reescrever a esteira de contratação agora), e em paralelo evoluir o portal de RH na nova base — evitando gerar retrabalho para a TACO [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80a2a9f6ee63a3b61124][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8061adc6ee5c14d77ac7][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80f0a323f261d72fe8a6]
- <b>Analogia com AutoACT:</b> A estratégia é similar à adotada no AutoACT — produto novo construído do zero, com tombamento gradual de clientes [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80fe9b65c06aafea97e1]
- <b>Opção B destacada:</b> É a única opção que não depende do Dexter e não requer o módulo Admin [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8030a402c60f450c8f0d]
- <b>Opções B e C:</b> São variações de "corte de fita" — nenhuma suportará o RH completo da base atual [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b809e872ed9c1a4291b70]
- <b>Portal de desenvolvimento (</b>[<b>developer.creditas.com</b>](http://developer.creditas.com)<b>):</b> Já existe um endereço genérico de integração B2B; foi levantado que não vale investir muito esforço nesse portal dado o baixo uso recorrente [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8001b8e9fe177ca3e132][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8079a3a6c9707c6e741e][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80c0a2cbdb0ea9d0e63c]
- <b>Serviço de partner:</b> Único ponto de intersecção centralizado para cadastro de empresas parceiras (AutoACT, HomeACT, benefícios) [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8088aeb5f8e659603c73]
- <b>Desenvolvimento:</b> Estimativa de que não é um trabalho de um mês — é um desenvolvimento longo [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80cf896ce9246d77743f][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b803d955fdec1de7220e5]

### Bloqueios

- A primeira entrega <b>não suportará todos os RHs</b> da base atual, pois há RHs que não enviam CPF, salário ou outros dados essenciais — fluxos adicionais de identificação serão necessários no futuro [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b8038b69cd659426f9dee][^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80caa0f3ea6df672597f]
- Integrar a TACO diretamente ao Dexter (Opção D) foi descartado pois forçaria uma reintegração em \~6 meses após a nova plataforma ficar pronta [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80ebb06adcfe29105c74]
- <b>OPB/certificação de mercado</b> foi descartado — não há força de mercado para criar uma certificação [^https://app.notion.com/p/405ed3be185b81c7b64accddb2312222#405ed3be185b80609294e13b3b3c8c09]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Põe a máquina.

Ah, o negócio que o Pearson lá, eu tinha comentado nos dados, eu estou atualizando os três serviços ali para poder usar na Pearson V2, aí você não tem que mudar lá também? Não, aí vocês vão ter que reexebitar o inscrito novamente, né? Sim, e aí volta e meia essa questão do cartão, aparece uns problemas ali de atualização de dados, inconsistência, volta e meia tem uns problemas na hora de fazer débitos nesse ponto, né?

Talvez não tenha surgido nenhum aí, mas é recorrente, né? Aí, com isso, o pessoal consegue resolver direto via back-office, né? Não precisa ficar fazendo ajuste manual em banco de dados e em registro também.

E aí, na lua.

G-Link, assim, tá tudo muito amarrado dentro do Dexter, tá, na lua, assim, é tudo uma coisa só, assim, não existe portal DH, antecipo e integração como se fosse coisa separada, tudo no final do dia é o Dexter, tá? Tudo que as integrações chamam, nada mais é do que um proxy para o Dexter, como o Buzz ali, as aplicações que a gente tinha discutido ali na vulnerabilidade, a gente sabe que rola outro PHP. Então, nada mais é do que um proxy para o Dexter. O portório do RH, nada mais é do que o front-end, e tem uma aplicação de BFF que no final do dia bate no Dexter também.

E a contratação é tudo Dexter. O que eu acho que dá para fazer, na minha percepção, eu estava pensando sobre isso aí depois da conversa que eu tive com a Amanda, que a gente desenhou lá, por exemplo, como que o produto de antecípio funciona e todas as etapas, eu tinha até comentado, para a gente pensar no produto novo, acho que a gente precisa pensar no todo, o todo não significa que eu entre no detalhe em cada pontinho, mas pelo menos eu preciso ter uma

desenho macro de solução do Total, mesmo que seja um pouco mais alto nível e depois a gente fatia as entregas. Não sabe muito o que é preciso gastar dias fazendo descobras da melhor descobra possível. E partindo daquela conversa... O que eu enxergo que daria a fazer é a gente construir, começar pelas integrações, uma solução nova de integração com a TACO.

e ela fazendo uma nova estrutura de base de dados que a nossa equipe tem de vida, estrutura de empresas, com um novo caminho de integração, e a gente sincronizar com o Dexia também. Ou seja, a aplicação vai fazer uma bifurcação, tanto para o Dexia quanto para a solução nova.

Isso permite com que a gente continue utilizando a esteira de contratação de antecipo, sem que eu precisa reescrever ela nesse momento. E aí a gente começa a evoluir tanto a parte da integração quanto o portal do RH, ou seja, eu começo por esse pedacinho, porque isso é o que dá mais trabalho para a gente, porque se eu começar pela parte do antecipo e falar depois para o RH, olha, vocês vão ter que se integrar à versão antiga, e depois eu vou ter que falar para vocês, agora vocês têm que sair da versão antiga e ir para a versão nova para usar o novo antecipo, o impacto é muito maior, porque eu vou gerar o dobro do trabalho, eu vou gerar uma percepção

no caso a TACPO, de que talvez seis meses depois eu vou ter que falar olha, eu preciso que você recontrole porque a gente fez uma nova plataforma então seria melhor que eles integrassem em cima de alguma coisa que eles não tivessem que editar no curto espaço de tempo, que a gente resolvesse o nosso problema internamente entre nós e não propagasse esse problema para as integradoras

Não, eu não preciso ligar o portão, eu posso fazer só o integrador, tá, Lalo? O que eu digo é assim, a gente pode fazer o integrador com a TACO novo, ou seja, a gente pode sincronizar, fazer todo o processo ali via o novo sistema. E a jornada de contratação do consignado, do antecipo, continua igual como está hoje, via Dexter, né?

Só que eu tenho esse novo modelo de integrador, né? Utilizando, e eu não vou gerar retrabalho para a TACO, tá? E em paralelo, tá? A gente pode ter uma outra frente trabalhando no Porta.brh usando já a nova base lidar de experiência de empresas e de vidas, tá?

Ou seja, teoricamente, se eu faço isso, eu já consigo falar para alguns RHs, inclusive, que já estão integrados com a gente, que não tem integração com a Totos da Veda, que ele já pode utilizar o novo portal de RH, e ir validando, mesmo com o Antecipa ainda rolando na estrutura do DexTender.

e embaralhe.

Ah não, então a gente não precisa fazer, não, então a gente não precisa fazer. Não, você não, peraí, você não quer vender mais nenhum tecido para o Nodex. Você quer fazer, mas teira inteira.

Tá, tá. Beleza, então tá. A gente faz. Funciona. O que eu tô tentando resolver aqui é o tempo de desenvolvimento, né? Qualquer, tipo, entrega, sabe? Tipo, eu tô pensando em fazer a vinte, porque se for pensar, é um desenvolvimento longo ainda, sabe? Não é um desenvolvimento de um mês, né?

É, sobra, só adece. Não, só adece, eu preciso, eu tenho política, eu tenho regras ali assim, eu tenho que construir uma experiência inteira novamente, por mais que a gente já tenha descobrido tudo pronto, tá? É, assim. Não é o trabalho do mês.

Ok, eu sei.

Não, o mesmo aplicativo, só que, muito provavelmente, um mini-app do mobile diferente.

Ah, eu sou sempre favor da... da... da Big Bang, tá? Nossa, alguém chamou o Diane. Eu sinto que ele chamou a Diane agora. Falou. Nossa, eu fiquei de cabreira.

É, nesse ponto aqui, a estratégia é a mesma que a gente adotou no AutoACT, Osaki. Eu não sei se você pode, se está podendo, sabe? A gente realmente construiu um produto totalmente novo, assim, zero conectividade entre um e outro, e aí a gente foi tombando cliente nesse caso.

Nesse caso aqui, a gente está começando pela TACO. A TACO é um cliente, né? E todos os RH que ela está debaixo dela, tombam junto, né, ou seja, aí depois a gente teria que fazer o tombamento de outros RH, outras empresas, por exemplo, Tótons da Vida ou outras empresas assim, né.

Eu teria uma opção D aí, que é a outra que eu estava comentando, e a gente consegue fazer toda a parte de integração nova. de integração nova, por exemplo, com o ataque, e eu não mexo, por exemplo, na esteira de contratação. Eu continuo usando a esteira de contratação, torto e círculo, do jeito que está hoje.

Esse aí não, eu estou fazendo com que o ataque se integre diretamente ao Dexter, que é o que eu não gostaria. Por quê? Porque depois de 6 meses eu tenho que falar para ele, olha, agora você vai ter que colocar todos os itens na integração.

Um abraço.

É isso.

É, esses OPB aí não vai rolar não. A gente não tem força no mercado pra poder criar uma certificação.

Tchau.

Aqui tem a portada que existe, a gente tem a portada do parceiro, o B2B. Existe um endereço, não é específico de acquisition, tá? Existe um endereço chamado developer.credita.com que, ou seja, tem a IPA de qualquer tipo de integração genérica da Credita.

É que hoje o que eu não tenho é o que existe.

Sim, sim, é o mesmo cadastro que está ali, é o mesmo processo de autodificação, o mesmo processo de acesso aos IPIs, é tudo igual, né? Valeu! Valeu, senhor! Isso. Não, mas é assim. Não, não. A gente continua igual, tá? Nesse mesmo processo, tá? A gente tem segregação pra gerenciar isso aí, tá? Eu acho que talvez o ponto lógico é que eu acho que não vale o esforço de a gente ficar... pensar muito no portal lá de desenvolvimento, tá lá?

Porque a gente... as empresas vão integrar e, assim, depois que integrou, ela só vai precisar daqui a, sei lá, um ano, sei lá, alguma coisa assim. Não é um negócio pra ter um recorrente de ir de volta de integração, né? Mas assim, o custo é baixo. A aplicação vai gerar o OpenAPI e ela vai jogar lá, tá?

Ah, mas eu não estou pensando em fazer essa junção aí não, tá? Assim, a única coisa que vai existir em termos de aplicações é o serviço de pattern. Esse é o único serviço que vai ter intersecção para cadastrar as empresas parceiras, seja ela de produto de autoact, homeact e de benefício. E ali a gente vai ter isso ali. Depois disso ali eu tenho a base de vida que está fora de pátria, porque não é o time que gerencia, não é o time de acquisition que gerencia esse processo.

Esse é o único ponto que a gente vai centralizar, tá?

Não, o Admin só existe na opção que eu ainda dependo do Dexter.

Isso, isso, que aí é o pattern, aí eu vou ter que ter um serviço de vidas também, né? Tem que refazer a esteira, tá? De todas as opções aqui, tá, a B é a única que não usa o Dexter. E não se almeje, tá?

Tá vendo?

Ah, tá. Sim, sim, sim, sim, sim, sim. É isso. Acertou.

Ok.

A gente já sabe que esse ataque vai mandar todos os dados que a gente tem ali, do colaborador? Como é que vai funcionar essa questão? Eu acho que a gente pode ver depois, mas é assim... Obrigado.

Porque um dos complicadores que a gente tem, com relação a vários integradores com RH, é que tem RH que manda CPF, tem RH que manda só e-mail, tem RH que manda salário, tem RH que não manda salário, que manda só a margem disponível, e isso é o que geralmente aumenta a complexidade pra caramba no modelo de contratação.

Agora, se a TAC, por exemplo, mesmo que seja creditas, ou seja, creditas optem em mandar da pessoa, tudo mais, a gente consegue passar. Isso, de certa forma, simplifica radicalmente a complexidade de contratação, porque eu consigo identificar rápido o cliente, né, e consigo já oferecer e fazer os cálculos todos, né.

Tá, legal. Porque aí eu acho que é legal a gente deixar, por exemplo, a primeira entrega vai ter esses use case aqui, vai suportar todas as empresas que a gente tem? Não, não suporta. Porque tem empresas que não vão mandar o salário da pessoa. Tem empresas que não vão mandar o CPF.

Ou seja, aí eu tenho que fazer, coletar o leirismo da pessoa, fazer reconhecimento, blá blá blá, né, uma série de fluxos adicionais, né, que a gente não tem previsto no primeiro entrega, tá? Eu acho que é legal a gente se disciplinizar, então...

Posso ver daqui a pouco, já saí da reunião aqui e já vou dar uma analisada.

Ah, mas isso se repete com a lógica, agora eu tô entendendo, tá? Opção A e opção D é a mesma coisa, então.

Eu não sei qual é a relevância da opção C na minha percepção, porque nem a opção B... É, tá. Porque a opção B e a opção C, na verdade, é corte de fita, né? No final do dia, né? É uma questão de eu fatiar as fitas, né? Nenhuma das duas vai suportar o RH completo, do que a gente tem hoje.

Beijo

Tá bom, agradeço muito, tchau, tchau.

Ah, valeu.

Алло, Женя?
</p>
</content>
</page>
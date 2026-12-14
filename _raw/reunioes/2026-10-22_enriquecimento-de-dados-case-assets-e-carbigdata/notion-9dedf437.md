Here is the result of "fetch" for the Page with URL https://app.notion.com/p/401ed3be185b81dfb14dcfaa9dedf437 as of 2026-10-22T15:08:38.964Z:
<page url="https://app.notion.com/p/401ed3be185b81dfb14dcfaa9dedf437">
<ancestor-path></ancestor-path>
<properties>
{"title":"Enriquecimento de Dados - Case Assets e CarBigData"}
</properties>
<content>
<p>
### Tarefas

- [ ] Definir arquitetura centralizada para acesso a dados externos [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8034a1b9cf0dfca07b1b][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b803a9cf6e5050893072d]
- [ ] Transformar a solução convergente em arquitetura técnica detalhada [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a7ab2af4a71a0677b1][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a8a05afb0b07ae8097]
- [ ] Refletir sobre ownership de aplicações e estrutura de manutenção [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8083ad17ede52c76b5d1][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80ffa1baf03a40af0e0e]

### Progresso

- <b>Convergência para solução centralizada</b>: A equipe chegou a consenso de que deve haver uma abordagem centralizada (Opção A) para acesso a dados externos, com cada domínio responsável pelo seu pedaço, mas mantendo ponto único de acesso [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8034a1b9cf0dfca07b1b][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b803a9cf6e5050893072d][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a8a05afb0b07ae8097]
- <b>Aprendizados do Alexandria</b>: Reconhecimento de que o Alexandria tinha um padrão funcional - aplicações separadas por fornecedor (Alexandria Serasa, Alexandria Zapei, Alexandria Chifeteor) com hub central normalizando dados, mas faltou governança para estabelecer como fonte única da verdade [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b804ea535df40af6f60e6][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b805fa34dcb1a61957352][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80d48339f2e9cc89177c]
- <b>Maturidade organizacional</b>: Equipe mais madura hoje em estabelecer e impor padrões, com conceitos como monorepo mais consolidados do que no passado [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80db89c4c5c3356f8234][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80dc9be6fe2b5304e0cb]

### Bloqueios

- <b>Dados estruturados vs não estruturados</b>: Dúvida sobre como persistir dados - se como payload completo do fornecedor (não estruturado) ou mapeado e estruturado para consumo [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80e18090d2bb8a47a772][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a3a76df8dfe3105768][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80e5b359d9be8166565d]
- <b>Governança de contratos de API</b>: Necessidade de definir camada de API organizada que exponha dados normalizados, evitando que cada consumidor receba payloads desestruturados dos fornecedores [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80e2ae3cf2966d9a2817][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80cf9421f7fa3d5547e8]
- <b>Ownership de aplicações</b>: Preocupação sobre delegar todas as aplicações para time de Catálogo sem contexto adequado, e quem responderá por incidentes e manutenção [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8083ad17ede52c76b5d1][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80138e9bcf1231ece0d1][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80ffa1baf03a40af0e0e]
- <b>Arquitetura vs estrutura de times</b>: Tensão entre definir arquitetura baseada em estrutura de times (que muda frequentemente) versus criar arquitetura independente que funcione independente de mudanças organizacionais [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80fca7f6c6a7f0be0be6][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b809ea8a7eedc2d8d7f2c]
- <b>Rastreabilidade e rateio</b>: Com solução distribuída, perde-se capacidade de rastreabilidade e gestão correta de rateio [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a79464d2f4e7f250bd]
</p>

<p>
### Tarefas

- [ ] Transformar a solução convergida em uma arquitetura definida que seja centralizada com donos claros por domínio [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8034a1b9cf0dfca07b1b][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b803a9cf6e5050893072d][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a7ab2af4a71a0677b1]
- [ ] Refletir sobre ownership das aplicações e quem responderá por manutenção e incidentes [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8083ad17ede52c76b5d1][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80ffa1baf03a40af0e0e]

### Progresso

- <b>Consenso sobre arquitetura centralizada (Opção A)</b>: A equipe convergiu para uma solução centralizada de acesso a dados externos, com governança e organização mais fáceis de gerenciar [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8034a1b9cf0dfca07b1b][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b803a9cf6e5050893072d]
- <b>Aprendizados do Alexandria</b>: Identificado que o Alexandria foi desenvolvido como hub central e tinha um padrão funcional (aplicações separadas por fornecedor - Serasa, Zapei, Chifeteor - mas centralizadas para governança), porém faltou estabelecer e impor o padrão como fonte única de verdade [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b804ea535df40af6f60e6][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b805fa34dcb1a61957352][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80d48339f2e9cc89177c]
- <b>Maturidade organizacional</b>: Reconhecimento de que hoje a organização está mais madura com padrões e governança, incluindo conceitos como monorepo e padrões bem estabelecidos [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80db89c4c5c3356f8234][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80dc9be6fe2b5304e0cb]
- <b>Normalização de contratos de API</b>: Concordância que cada fornecedor deve ter contratos claros e organizados (ex: Serasa, Zapei) para evitar retrabalho e facilitar consumo [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80e2ae3cf2966d9a2817][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80aeb13ef6502edf5fb0]

### Bloqueios

- <b>Dados estruturados vs não estruturados</b>: Dúvida sobre como organizar persistência de dados - se salvar payload completo desestruturado do fornecedor versus mapear e estruturar os dados [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80e18090d2bb8a47a772][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a3a76df8dfe3105768][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80e5b359d9be8166565d]
- <b>Rastreabilidade e rateio</b>: Preocupação de que solução distribuída dificulta rastreabilidade e impossibilita rateio correto [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80a79464d2f4e7f250bd]
- <b>Retrabalho com mudanças de API</b>: Solução distribuída geraria necessidade de atualizar múltiplas aplicações (até 10) quando fornecedor muda API [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8034a1b9cf0dfca07b1b]
- <b>Ownership de aplicações</b>: Indefinição sobre quem será dono das aplicações em 2027, com delegação atual ao time de Catálogo que não tem contexto completo [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b8083ad17ede52c76b5d1][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80138e9bcf1231ece0d1]
- <b>Arquitetura independente de estrutura de times</b>: Necessidade de criar arquitetura que funcione independente da estrutura de times, que muda frequentemente [^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b80fca7f6c6a7f0be0be6][^https://app.notion.com/p/401ed3be185b819ab9c2d8f3f34ee741#401ed3be185b809ea8a7eedc2d8d7f2c]
</p>

<p>
<p />

<p />
</p>

<p>
<p />

A boa notícia é que nunca termina, tá, Zalão?

Assim, sempre surge alguma coisa nova pra fazer.

Ah, isso é só pra quem tem uma casa muito grande, com muitas coisas, que aí você consegue se perder dentro de casa e não achar uma caixa que você esqueceu, né?

Oi, Antônio, me parece que a gente vai acabar chegando de volta na Alexandria, né? E por você que for analisar, o Alexandre Rio em parte já fazia isso, que era, consultava o relacional e armazenava internamente e depois de salir ele usava sempre a base de dados de freio, no caso o cache, dessas informações.

Uma coisa que eu acho que... que eu tô na dúvida é se a gente pretende evoluir para um modelo muito parecido com isso, né? O que que... o que que vai ser diferente do dia da chantilly? E outra é... se a gente pretende salvar, é... ter persistido os datos, né, de certa forma, estruturados...

versus não estruturado, porque pela luxuria ele ia lá, batia na requisição da luxuria, ou seja, era o payload inteiro do fornecedor, a gente salvava no cache, tinha algumas estruturas e estava tudo ok, só que versus o estruturado, que aí eu tenho que mapear os datos corretamente para salvar de forma persistente.

é organizado para ser consumido né aí eu fico na dúvida de como é que a gente organizaria esse esse ponto né porque verso uma grande estrutura de isa né de um monte de dados, né? Verso dados estruturados e... não sei. Qual a sua opinião sobre isso aí?

Eu tendo direito a ir para a opção A, de forma centralizada, em termos de governança e organização, é muito mais fácil para a gente gerenciar. O problema, para mim, da solução B é a gente começar a distribuir isso nos diferentes locais. E aí, toda vez que a gente muda a API, muda alguma coisa, eu tenho que fazer um esforço de mexer, às vezes, em 10 aplicações, porque elas vão quebrar, o fornecedor foi lá e criou uma versão nova da API e eu tenho que traduzir. Para mim, isso gera bastante retrabalho.

E eu perco a questão de rastreadibilidade aí, que é um ponto que a gente busca internamente bastante aqui, que é rateio. Cara, como é que eu gerencio o rateio? Se o negócio é distribuído, eu não consigo fazer o rateio correto, né? Então, assim, eu tenho que ir muito para a opção A aqui, tá? Agora, sobre a dificuldade que eu acho que rolou aqui no Prêmio do passado, é que, não sei se o Alonso vai lembrar aí, mas eu não lembro de a gente ter definido que o Alexandria, por exemplo, olhando para o Alexandria na época, que a gente disse que o Alexandria é...

Ele é a porta de entrada para qualquer acesso a dados externos. Eu lembro que a gente definiu isso como padrão. Ou seja, a gente criou o serviço, comunicamos, mas... Não vejo a gente ter tido o esforço para colocar ele de pé assim como fonte única da verdade. E é um outro problema que eu vejo também, que também falhou na Alexandria.

A gente recebe uma grande estrutura de dados, dados desestruturados dos parceiros, e a gente meio que vazava isso aí para todos os domínios. Eu não acho que a gente precisa persistir no banco de dados uma tabela específica com a estrutura de cada fornecedor, tá? Mas pelo menos a camada de API, né, deveria pelo menos estar para organizada para evitar retrabalho para os consumidores, ou seja, se eu vou consumir as APIs é o mesmo contrato para todo mundo, ou seja, o próprio serviço está me extraindo.

a informação somente daquilo que eu preciso, né, e não um negócio só de... é... é... só um dado desestruturado que chega e a aplicação tem que decodificar um campo novo que apareceu, né? Não sei, eu acho que foi mais problema de governança mesmo aí, de terem padrão, do que técnico.

Eu vou reagir rapidinho, eu tô nas tréplicas aqui, mas eu acho que o time ir lá abrir um PR pra definir um contrato deveria ser um problema, sabe? Eu acho que naquela época a gente não tinha o conceito de NERFS Office tão mais definido como a gente tem hoje em dia na acreditação, ou seja, a gente não tinha padrões tão bem estabelecidos para várias...

para vários processos aqui, né? E aqui eu não estou nem definindo, assim, qual que é o contrato de domínio da ZAPI. Eu estou assim, é mais, cara, é uma lista fixa, às vezes, de estrutura de dados. Olha só, o que eu preciso da ZAPI? Eu preciso dar a placa no carro?

Eu preciso dar a cor ali? Sei lá, o débito veicular? Ou seja, eu vou expor três dados. O time X, PTO, aqui, precisa agora da quantidade de portas que o veículo tem. Estou dando um exemplo. Não sei nem se dados tem lá, tá? Ele vai lá e absorve, mas essa é uma informação que eu quero agora pegar do fornecedor e eu vou expor na EPI. É assim, eu não vejo tanto problema nesse processo, não deveria ser um problema tão grande.

Eu não estou removendo campos, né? Eu estou apenas filtrando, de certa forma, o que eu estou expondo do fornecedor para IPI, de forma um pouco mais simplificada, para não ficar um negócio tão aberto, sabe? O fornecedor foi lá e trocou o nome do campo de A para B. É mais fácil trocar de A para B, mas pelo menos eu tenho um nome da cultura que está traduzindo, sabe?

É fácil de eu ajustar isso no fornecedor, né?

Ah, não, não, é, concordo, concordo, é, eu acho que seria a Serasa, sim, consulta a Serasa, tá aqui os campos da Serasa, tá aqui a consulta da ZAPEI, mesmo que seja igual, sim, concordo com você nesse ponto.

Eu vou te acordar em parte, tá, Nalum, assim, eu acho que o padrão não funcionou por desorganização nossa da engenharia, sabe, de definir o padrão, olha só, esse é o padrão que deveria funcionar, tá. O próprio Alexandria, inclusive, ele foi desenvolvido, tá, de uma forma que, ou seja, eu tenho uma peça central que deveria ser o hub ali do RPA, sabe.

E ele era uma aplicação OCA, ele não tinha integração que nenhum virou, certo? E aí o que acontece? Cada domínio, por exemplo, cada fornecedor era uma aplicação a parte. Ele tinha a aplicação do Alexandria Serasa, Alexandria Zapei, Alexandria Chifeteor.

Ou seja, cada aplicação está sempre no seu domínio. Ou seja, cada uma delas poderia ficar... responsabilidade de um time que é o owner daquela informação, só que tudo passava pela leixaria que normalizava os dados como acesso, de certa forma centralizava toda a governança desse processo aí. Então, assim, de certa forma a gente tinha um padrão já que funcionava bem, sabe?

A questão pra mim foi a desorganização nossa e a gente não estabelecer esse padrão dados externos, sabe? E eu acho que hoje a gente tá muito mais maduro com relação a isso, porque a gente já tá mais calejado, ou seja, a gente sabe que a gente precisa definir os padrões e impor os padrões, porque senão as coisas não andam, né? E a gente tem outros exemplos aqui de estruturação, que hoje em dia, antigamente, há uns anos atrás a gente nem falava de monohap, hoje em dia a gente já fala de monohap com muito mais...

Faz parte do dia-a-dia. Com o IA é muito mais fácil eu ter monorepo do que eu ter um monte de aplicações espalhadas, né? Então eu ter um único projeto com todas as fontes, mesmo que parte deles, cada time é responsabilidade por um pedaço, ainda faz mais sentido do que eu ter tudo distribuído dentro da Creditas, tá?

Como isso vai para o analítico, aí eu acho que é outra história, tá? Eu tô falando só do ponto de vista de acessar os dados e ter uma fonte única. é pra consumir, ponto único na verdade, né?

Eu não olharia a estrutura de pessoas para a gente definir como que o sistema deveria se comportar. Como vai ficar o time em 2027, para mim, é irrelevante para a gente tomar uma decisão de arquitetura. Porque a estrutura de 2027 é uma, ao final do ano é outra estrutura, 2028 eu não faço nem ideia.

baseado em estrutura de time, com toda certeza ela vai ficar defasada, sabe? Então, eu acho que a gente tem que pensar como que eu organizo a estrutura aqui, que ela funcione de forma independente de times, né? E aí a gente precisa trabalhar para que isso funcione dentro dos domínios de arquitetura, porque a estrutura de times, ela muda com frequência.

Eu acho que a gente está convergindo na mesma coisa, tá? Minha visão, tá? Tipo, a gente sabe que tem que estar centralizado e sabe que a gente precisa ter dono claro para o domínio, tá? Porque eu acho que a solução técnica, assim, isso a gente concorda, ou seja, deveria estar centralizado, só que ao mesmo tempo cada domínio ser responsável pelo seu pedaço.

Agora, na minha opinião, acho que a gente só tem que pegar isso aí e transformar isso numa arquitetura que faça sentido e que não fique um negócio describuído, sabe? Eu não sei, me parece que a gente está chegando mesmo à solução, acho que o detalhe é um detalhe técnico.

Por exemplo, eu posso ter uma aplicação no processo, eu posso ter um monorepo, eu posso ter aplicações separadas, cada um com o seu domínio, ou se comunicando de forma padronizada, cada um com o seu escopo, mas ainda assim o ponto de acesso é um ponto único.

Tem várias estratégias, eu acho que a gente pode chegar nessas soluções aí. para resolver isso.

Aí, vou puxar outro problema aí, é o que a gente tava discutindo esses dias aí, sabe? Quem que passeia aula das aplicações em 2007? Tipo, a gente tá delegando todas as aplicações pra um time de Catalhoc e não tem contexto de nada, quase. Ou seja, eu criei 20 integrações aqui. Quem vai ser dono? O time do Cataleon. Ah, por quê? Porque o time de negócio de plataforma está olhando para coisas novas. Então, eu acho que vale essa reflexão aqui, porque essa estrutura que a gente está querendo definir como owner do time do Cataleon das aplicações,

Ela gera uma bagunça em termos de ARM chip e aplicações, tá?

Mas eu acho que é legal para a gente refletir esse ponto, porque as aplicações também não é só a distribuição de projetos, há um liste de aplicações que eu tenho que dar manutenção. Quem responde para o incidente? Quem responde para o manteigamento?
</p>
</content>
</page>
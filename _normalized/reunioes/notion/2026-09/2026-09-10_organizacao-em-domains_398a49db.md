---
title: organização em domains
date: 2026-09-10
datetime_madrid: "2026-09-10 19:05"
datetime_brt: "2026-09-10 14:05"
source: notion-meeting-notes
notion_page_id: 3d7ed3be185b81f7a028e5eb398a49db
notion_url: "https://app.notion.com/p/3d7ed3be185b81f7a028e5eb398a49db"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4250
raw: _raw/reunioes/2026-09-10_organizacao-em-domains/notion-398a49db.md
raw_id: reu-2026-09-10-organizacao-em-domains
---

# organização em domains

## Resumo

### Tarefas
- [ ] Definir todos os domínios antes de começar a classificar as aplicações
- [ ] Revisar e reposicionar as classificações de aplicações de dados no Digital Platform (cerca de 800 aplicações foram classificadas com ajuda de cloud/IA)
- [ ] Equalizar aplicações que estão em mais de um domínio durante o processo de modernização
- [ ] Trocar ideia com Marcelinho e Renan sobre extração de diagramas a partir do orquestrador
- [ ] Discutir em paralelo como funcionaria contrato de dados entre consumidor e produtor, incluindo roll out e provas de conceito
### Progresso
- **Estrutura de domínios e sistemas:** As aplicações estão organizadas em três categorias de domínio: core (diferencial competitivo), suporte (necessário mas não diferencia), e genérico/commodity (poderia ser ferramenta de mercado)
- **Premissa básica:** Uma aplicação nunca deve estar em dois domínios ou dois sistemas
- **Hierarquia de dependências:** Camada core depende de suporte, que depende de genérica, sempre de cima para baixo
- **Classificações transversais:** Além de domínios, há classificação por layers (plataforma vs produto), canais, fundacional, e data
- **Catálogo em YAML:** Todas as aplicações estão documentadas em arquivos YAML no repositório, com metadados gerados automaticamente
- **Catálogo Overview View:** Projeto roda semanalmente, varre aplicações, bancos RDS, SQS, S3, Kafka e gera/atualiza o catálogo automaticamente
- **Backstage:** Visualização de relacionamentos, dependências e impactos de mudanças disponível no Backstage
- **Repositório centralizado:** Recomendação de usar repositório único para documentação de arquitetura de dados, melhor desorganizado e centralizado do que desorganizado e descentralizado
### Bloqueios
- **Organização baseada em negócio é problemática:** Criar domínios com nomes de estrutura organizacional (reestruturação, benefits, CDP, etc.) gera legado e anomalias quando a empresa muda
- **Estrutura organizacional muda com frequência:** Times e squads mudam a cada 6 meses, criar domínios baseados em times gera problemas de manutenção e ownership
- **Evitar estrutura de dados por área/time:** Estrutura de dados não deve ser feita para atender área ou time específico, deve ser baseada em permissões
- **Contrato de dados é iniciativa separada:** Contrato de dados entre consumidor e produtor vai esbarrar em engenharia e débito técnico, não pode caminhar junto com organização de catálogo
- **Complexidade para engenharia:** Algumas propostas podem tornar aplicações muito complexas (ex: timestamp de modificação de dado vs linha)
- **Boas práticas básicas faltando:** Falta mínimo de estrutura como update_at, create_at, chave primária que não seja string aleatória

## Transcrição

Foi pessoal, tudo bom? É, depois eu vou aqui e saio de uma outra caminhada agora.
Não, ela mandou uma mensagem pra mim, falou que queria puxar um papo sobre o Rio, mas não entrou muito detalhe não.
Bom, eu não sei dizer se a estrutura de organização de sistemas é a mesma com a estrutura de dados. Provavelmente, eu acho que é bem diferente.
Mas o ponto ali é que assim, a gente organizou isso ali, por exemplo, é de um design de arquitetura, tá? onde eu tenho basicamente as minhas aplicações, elas são agrupadas em três diferentes categorias, tá? O que que é um core domain, ou seja, é aquilo que é essencial para o negócio, é...
E é o que diferencia a gente, o que é suporte, ou seja, tá ali pra ajudar a gente. coisa, poderia ter sido feito em casa, ou poderia ter sido uma ferramenta contratada. Eu tenho esse sistema genérico que, no final do dia, eu poderia estar simplesmente contratando uma ferramenta de mercado, porque isso não é nenhum diferencial competitivo.
Deixa eu abrir aqui, porque aí fica mais fácil para a gente ver a falada aqui do...
E aí, né, basicamente, ok, eu tenho, isso que eu comentei, né, tipo, o que é o domínio do córner, a camada... de cor, a camada de suporte e a camada genérica em si, o comodity no mercado não deveria gastar muito esforço nisso aqui, inclusive as aplicações todas do Existido de Dados estão incluídas aqui dentro também.
Então, deixa eu pegar aqui, por exemplo, deve ter coisa aqui.
aqui dentro tem o digital platform, e eu tenho algumas estruturas, o que que é as aplicações que envolvem data custom e as aplicações que envolvem envolve IA, o contexto, ingestão de dados, MDM, as classificações podem não estar 100% certas aqui assim porque como eu tinha 800 aplicações, aplicações no repositório, eu tive que usar o cloud para poder ajudar a inferir uma série de contextos aí.
É, uma revisão aí ajuda. Se quiserem revisar e reposicionar, bem-vindo. E aí tem essa organização aqui. Ou seja, eu tenho o domínio e eu tenho os sistemas. Uma aplicação nunca está em dois domínios e nunca está em dois sistemas. Essa é uma premissa básica que a gente deveria ter para qualquer situação.
Se eu tenho alguma coisa que serve a mais de um domínio, a mais de um sistema, é essa aplicação alaterrada. Tem alguma coisa muito errada com ela. Ela precisa ser quebrada, precisa ser melhor organizada. Ou ela não deveria ser, às vezes, uma... ou às vezes eu estou misturando, por exemplo, vamos supor, coisas genéricas.
com coisas de domínios ao mesmo tempo, de aplicação, tá? Eu não vou ter um exemplo muito claro aqui assim, tá? Mas é... no geral, o que acontece, tá? A camada de suporte, tudo que eu tenho é camada de suporte, nunca deveria depender de alguma aplicação que é corda da empresa.
Nunca deveria depender, ou seja, a camada de cor, ela depende da parte de baixo e assim por diante, né? Tem uma cascata aqui, né? Então o lombo deveria ter um nível de dependência de baixo para cima, de cima para baixo.
Isso, na verdade, eu tenho as macros de classificações, e essas classificações, é que assim, tudo isso aqui é do mínimo, tá? Toda essa ficação tem seu domínio. Só que o domínio se divide entre três tipos de domínio. Ou tem um domínio do tipo core, ou um domínio do tipo suporte. Ou seja, o core quer diferenciar o competitivo da gente. O suporte é necessário, mas não diferencia a gente.
A gente usa porque precisa, mas não é algo que... não daria para substituir pelo mercado. E eu tenho ferramentas genéricas aqui que são commodity ou coisas fundacionais. Poderia ser contratado uma ferramenta externa que dá igual. Não vai diferenciar nada da gente. E aí beleza, isso aqui são os domínios.
Aí dentro dos domínios eu tenho sistemas, que são agrupamentos de aplicações um pouco mais modulares. Por exemplo...
Dentro de crédito e originação eu tenho três sistemas, ou seja, eu tenho o sistema de ajornada de contratação do cliente, um domínio que é só de proposta e um domínio que é só de reestruturação. Um domínio não, desculpa, um sistema. E aí, isso agrupa, basicamente, as aplicações que fazem parte desses contextos aqui, tá? Ou seja, só que o que eu estava comentando é, essas aplicações, elas nunca estão em mais de um domínio. Elas não deveriam estar em mais de um domínio. Não é uma regra clara, David acredita, tá?
Tem aplicações que estão burlando essa camada, mas a gente precisa equalizar isso aqui pra resolver. A gente só tem mapeado para a gente, no processo de modernização, a gente está resolvendo alguns pontos aqui.
Aí eu tenho... pode falar!
É, o que eu recomendo, cara, se a gente tentar organizar o domínio baseado no negócio, tá? Pra mim, eu acho que a gente tá um tiro no pé, tá? Então, vamos criar o domínio de restaturação, domínio de final, domínio de autoact, domínio de evalmax, sabe? No final, tudo isso aí, a organização é estrutura organizacional da Creditas, e isso não deveria misturar realmente com os domínios da aplicação.
Por quê? Porque daqui a seis meses, a gente vai mudar o nome do negócio, e isso vai ser uma situação bem diferente. Aí eu tenho um legado de um monte de coisa fora do domínio, que é o que acontece hoje, deus te acredite. Ou seja, muitas aplicações foram modeladas com o nome da estrutura organizacional e isso causou uma série de anomalias. Por exemplo, eu tenho um monte de aplicações chamado Benefits, sabe, Benefits traça alguma coisa.
Insure-se e traça alguma coisa. um squad chamado CDP, é squad, e aí eu vou mudar alguma coisa. Cara, mas é, isso aí era um squad que existia naquela época. Hoje eu não tenho mais um squared talvez disso aí, não faz sentido, então a gente tem que pensar como que coloca os domínios dentro do contexto que faz sentido. Então, é um exercício complexo e é difícil de organizar, tá? E a minha sugestão é, se vocês forem tentar organizar o domínio...
Primeiro, o que eu tenho que fazer é definir todos os domínios e depois pegar o que tem e tentar reclassificar. E ao contrário, vou arrumando os domínios e tentando reclassificar e criar os domínios ao mesmo tempo.
É, porque assim, na prática eu deveria ter um único time por domínio, ou seja, eu deveria ter um único time curando de crédito, decisão e risco equilíbrio. Na prática, hoje na Crítica tivemos isso, que é o time de risco lá e de Price, eles é um time que eu diria que é praticamente dono de um domínio único.
Só que isso não é uma verdade para a parte de, por exemplo, o crédito aqui, a originatura do crédito. O financiamento do crédito tem reestruturação, tem uma proposta, tem uma jornada, e eu não consigo dizer que isso aqui é um único time, acredito, que vai gerenciar.
do mesmo jeito que não é o único time que vai ser dono desse sistema aqui. Então, eu não vou ter um time que é dono em todas as aplicações. Eu não tenho um time por contexto. Eu estou dizendo que as minhas aplicações estão organizadas dessa forma. Não necessariamente quem que dá manutenção nelas.
Aí a manutenção é uma outra etapa que eu vou amarrar as manutenções, mas é outra visão. É uma visão mais transversal do que na visão do domínio. E esse é um ponto importante, você como ator do Database define, por exemplo, que o domínio pertence ao auge e depende do time, né? Só que, assim, se tem 3 parâmetros de dados, baseado em um time que vai dar auge, né? Cara, daqui a 6 meses tá furou já esse negócio.
Porque daqui a 6 meses eu vou pegar esse contexto, vou dividir em dois times, só que aí o time que ficou dono daquele negócio, criou um negócio tão amarrado que não dá pra separar. Aí o que acontece? Aí eu tenho um sistema que dois times da manutenção.
Não é uma responsabilidade, mas é... É que assim, quem que é o owner de cada aplicação disso aqui, né? Qual que é a drive que é o owner, né? Porque assim, isso aqui não é uma representação da drive. Mas é simples, organização do sistema, só que aí essa aplicação pode pertencer a drive A, essa a drive B e essa a drive C, só que cada uma delas aqui tem um square diferente. Então eu preciso reclassificar essas aplicações aqui, olha, quem tem a ordem dessa aplicação é a drive X e o square de X.
que a aula é essa aplicação, porque aí eu consigo agrupar as aplicações para dizer quem que é responsável por aquela aplicação. Aí, o que que eu acho, talvez, importante, assim, é... Então a gente tem que criar essas camadas aqui, essa estrutura de organização de vocês, e pensar nela antes de pensar em classificar as aplicações.
Tem algumas outras classificações um pouco mais transversais aqui, que são layers, né? Tipo, cada aplicação, o que a gente considera a nossa plataforma, o que a gente considera produto, ou seja, atende um único produto e não atende de forma genérica, né?
Ou seja, foi feito exclusivamente para AutoACT. Então, não dá pra usar em HomeACT. Eu tenho algumas classificações aqui, né? Canais, né? Tipo, isso é uma aplicação que atende canais ou é uma aplicação com regras de negócio? Por exemplo, front-end, lead form, um agente autônomo conversando com um cliente, um mobile, isso aí são todas aplicações de canais. Isso não é regra de negócio, isso aí é só regra de representação.
Então eu tenho essa situação, o que é fundacional, ou seja, tipo Kong, Telegráfica, coisas assim, Databricks, por exemplo, seria fundacional, e o que é escrita aqui, ou seja, quais são as aplicações mesmo que ela faça parte de algum outro contexto de domínio
a classificação dela de data, ou seja, ela fornece algum tipo de estrutura para a data. Então tem esse nível de classificação aqui, tá? Então é importante definir essas classificações aí, né? Dizem vocês. E... E cada entidade de dados deveria estar sempre amarrada a uma aplicação. Sempre.
Quem produz dados é a aplicação, então tudo deveria estar amarrado, não necessariamente tudo a aplicação, mas deveria ter uma ordem hierárquica de como é escolhido. Eu poderia ter várias entidades que são responsáveis em fazer um catálogo de todos os processos ou todas as aplicações que fazem cópia da informação RAW para o DataLake. Ou seja, dessa parte eu deveria ter uma amarração muito forte com a aplicação que está sendo gerada.
Aí depois dali eu tenho as tabelas de tratamento. e aí eu digo, ah não, beleza, esse MDM aqui vem desce, desce, desce, desce a outra ponte. Deveria ter algum tipo de amarração, tá? Essas amarrações estão tudo arquivos IEM, tá?
ou comecei no Aquele
É, eu tenho aqui o genérico, né, ou seja, eu tenho faldeixo aqui, né, mas aqui eu tenho outras estruturas, como por exemplo... Eu tenho um monte de coisa aqui também, mas eu tenho o Dev Experience, eu tenho o Confluence do Terraform, eu tenho o Architect Visualization, eu tenho o Creditas, que é uma estrutura fundacional em base.
Não sei, pode ser que alguma aplicação de data entre aqui dentro de alguma dessas categorias.
Hã?
É, ele é fundacional, né? Tipo, ele é... Isso, é direito, né? É assim, é o Neuro, o Neuro corta aqui também, sabe? Fundacional, sabe? Não é... Ele... Ele sozinho não serve pra nada, ele é só fundacional.
Esse é o ponto, eu acho que a gente tem que adaptar, não ver algumas coisas no pé da letra. No pé da letra eu deveria ter o único time para essa organização. Mas a gente sabe que o que pouca gente vê, isso é um benefício de ficar quase 10 anos na empresa.
Porque a empresa vai mudando muito. E aí a gente vê as coisas mudando e vê que assim, o mundo não é um ponto de fada do livro, sabe? Tem empresas que demoram muito pra mudar, por exemplo, pega o Itaú. O Itaú não muda com tanta frequência, mas é uma empresa muito grande, engessada já. Mas pega as empresas hoje em dia, tipo a gente aí, por mais grande que a gente seja, elas mudam com frequência.
Elas são dinâmicas, então o mundo não foi feito pra gente, essa literatura, né? Então a gente tem que pegar ela e tentar adaptar, né?
É, e aí eu evitaria o máximo que a gente tivesse, tipo, estrutura de dados que... É, feito para atender uma área ou um time, sabe, esse que é o ponto, porque isso não funciona, porque no final do dia é perfuncionamento. É só se a pessoa tem permissão ou não tem permissão. Ela pode ser uma área que demandou aquela necessidade, mas o que ela demandou ela tem que encaixar dentro de alguma coisa da estrutura de dados, e depois o que ela tem é só permissão para acessar.
Isso, só que aí cada um desses times toca em vários domínios, né?
Ah não, não todos os domínios, mas eu digo que, por exemplo, eu tenho um time de marketing, ele precisa consumir dados do time de cobrança, para entender como é que as coisas vão. Ou seja, só que o dado que ele consome ele tem só o time de cobrança, só que o time que está olhando para a marca está tendo que conectar de certa forma.
Ele não é responsável por tudo, mas ele precisa tocar em coisas que não é do domínio dele.
Outra coisa aqui para ajudar vocês também é o catálogo, a gente tem todas as aplicações ali dentro do projeto. E todas elas são estruturas de arquivos YAML nos próprios repositórios. Não significa que vocês tenham que mexer em cada repositório. Mas é assim, vocês podem ver o repositório que é o catálogo de dados e esse repositório... deixa eu abrir aqui pra mostrar pra vocês...
Pode até ser usado, se você quiser, pode até usar esse mesmo repositório aqui, tá? Para ter um catálogo. Esse catálogo aqui é uma grande estrutura de arquivos e emo, tá? Com outras coisas que são geradas automaticamente. Inclusive, eu tenho aqui todo o database, tá?
Então aqui eu tenho todas as aplicações, todos os bancos de dados da RDS que existem nas aplicações. Eles estão aqui dentro. Isso aqui é só automaticamente, eu leio isso aqui uma vez por semana, tem hoje o processo, e eu crio e atualizo isso aqui automaticamente.
Então eu digo aqui qual que é a aplicação, qual que é o engine, versão, tem o IG, atualização.
E aí eu digo aqui, olha só, essa aplicação aqui, quem é o autor dessa montagem? Cara, é essa aplicação aqui, tá? Essa aplicação tá em production, tá onde? Tá em database? Então, assim, eu tenho tudo aqui, tá? E aí, tá, o que que acontece? Deixa eu voltar lá pro...
Existe esse projeto aqui, o Catálogo Oversea View, ele é um projeto que roda semanalmente, então ele tem vários processos, ele varre todas as aplicações, pega uma série de metadados, varre todos os pontos de dados, todos os SQS, todos os S3. E é ele que vai e gera aquele arquivo, é ele que mantém o catálogo atualizado.
E aí, inclusive ele acessa o Kafka também, ele lê todos os tópicos do Kafka, lê toda a maquia de experienciamento e eu consigo ouvir tudo isso no Backstage sem precisar de acessar o Dependabot ou perguntar.
É, é que, isso, é que ele lê aqui, tá, também, os Kafkas, é que, por exemplo, no final aqui eu ignoro o Debísseo, né, tudo que tá com o Debísseo.
Isso, então, eu ia usar o Divisor para verificar se tinha ingestão, mas eu não consegui fazer o Match ali, faltou tempo, então eu tirei do Coelho, então só tem aqui os tópicos das aplicações.
Mas beleza, depois vocês podem dar uma olhada. Aí eu tenho aqui externo também, que são providers, coisas que vem rapidamente do computador. Então, Camunda, GridSign, SendGrid. Então eu consigo relacionar, por exemplo, aquelas aplicações que dependem de algum serviço externo que não é pertencer a Grid.
Isso aqui é alimentado na mão, tá? Isso não é automático.
E aí, gente, isso é o que nos falta lá fora.
forma assim, tá? E é isso que eu vou mostrar aqui. Deixa eu pegar...
Esse aqui vem do catálogo revir, tá vendo? Eu tenho informação aqui, olha. A gesta do meu candidato, né, tudo isso bem dentro do celular. Eu tenho esse mapa aqui, tá? Ótimo caramba. Até a próxima.
E aí eu consigo ver tudo que tá relacionado aqui, tá? Aqui tá meio ruim de ver, mas precisarei dar um zoom aqui nesse negócio. Dá pra clicar e ver mais detalhes, dá pra entrar no nível que eu quero ver. de informação, mas ele faz o mapa de todo o relacionamento. Então, por exemplo, se algum deve, se tiver tudo mapeado, se ele está mexendo no ponto da decalificação para fazer uma migration, ele sabe mais ou menos, talvez, tudo que, qual que é o impacto disso aí na credit.
se eu tiver tudo mapeado, ele tem essa visibilidade, não só isso, se eu estou fazendo uma migration, eu tenho esse mapa aqui assim, eu posso consultar o backstage em real time durante o PR ainda e falar para ele, essa alteração aqui tem essa possibilidade de impacto aqui porque eu tenho essa chave.
Quanto mais a gente amarrar as coisas dele, mais fácil a gente consegue automatizar as coisas.
E aí, a equipe voltou a mostrar, tá?
Deixa eu ver aqui dependências, aqui é a RDS, tá, eu tenho dependência da RDS. Tá, tá, tá, tá.
Aqui eu trago um Clon Falsa se ele está habilitado ou em gestão.
E eu consigo também ver informações do Kafka aqui também. Deve ter quebrado alguma coisa. Mas era pra mostrar uma tabela aqui. O pessoal deve ter feito mais um update ali, mas... Tinha que ter mostrado uma tabela aqui com a... com as permissões, tá? quem que é consumidor nesse bloco? tá? consumidor, quem escreve consumidor e produtor, tá? isso deveria estar aqui dentro, tá? eu devo ter feito alguma cagada, alguma coisa aqui
E aí aqui dá pra fazer tudo, dá pra criar outras entidades aqui, tá?
Acho que é isso, gente.
Eu acho que o contrato precisa de estrutura de dados. O Backstage não tem uma ação de contrato de dados. Isso deveria precisar ser construído...
Talvez a gente tenha até que desenhar como que isso funcionaria no dia-a-dia, como é que funciona o contrato de dados a nível de aplicação, e como que eu disponibilizo isso de forma automatizada. É o que me parece... E são dois problemas que eles não podem caminhar na mesma iniciativa, tá? Minha visão. Contrato de dados e organização. Porque assim, o catálogo, a organização de vocês, como vocês vão se estruturar, vocês têm autonomia para fazer esse processo todo aí.
Agora, se vocês estiverem falando de contrato de dados de sempre, consumidor e produtor, vocês vão esbarrar em engenharia. E a gente vai ter muito débito técnico para poder organizar isso aí. Eu acho que vale talvez uma discussão em paralela para a gente pensar em outra coisa.
como funcionaria isso aí, e até entender como fazer o roll out, fazer algumas palquinhas. para a gente ver como é que é possível.
Esse que é o ponto que eu acho que a gente precisa discutir, porque às vezes o que vocês estão propondo, por exemplo, às vezes se torna inviável ou complexo demais para a engenharia, ou seja, eu vou tornar a aplicação muito mais complexa, do tipo, eu vou ter informação de quando que o dado foi modificado, hoje eu tenho informação de quando a linha foi modificada.
Ah não, acho que isso aí a gente pode definir. Boas práticas básicas para mim de estrutura de pancada. O mínimo que deveria ter ali é um update.get, create.get, qualquer coisa assim. Cara, esse é o princípio básico, né? Uma chave primária. Uma chave primária que não seja uma string aleatória. Não faz sentido.
Próximas 10 anos.
Já, já está.
Os domínios estão aqui, aqui é o domínio mais bruto, os sistemas também estão aqui.
E isso aqui, como eu disse, tudo é arquivo e emo, tá? Isso aqui tá num projeto chamado... Deixa eu detectar...
E aí aqui eu tenho, por exemplo, os domínios, tudo mapeado. o sistema está todo cadastrado aqui dentro. Inclusive, se vocês não usam, eu recomendaria fortemente que vocês usarem esse repositório para documentação de arquitetura de dados. Aqui vocês podem botar o que vocês quiserem, podem gravar a partida aqui.
Mas, assim, não tem organização, não tem uma regra, tá? O importante que eu tô falando pro pessoal é pare de criar repositório, porque cada um com a sua documentação espalhada coloque tudo aqui dentro, tá? E assim, crie uma partinha eleitória. É melhor estar desorganizado e centralizado do que desorganizado e descentralizado, tá?
Então, é, o pessoal tem aqui, tá, tem enxura, um paquete benéfico, então o pessoal vai tirar a pastinha deles e dentro dela fez o que é querido, ó, tem até algumas coisas nele também, tá? Se eu não me engano, foi o Felipe que criou, acho, o game, não lembro, tá com o nome aqui, mas por causa da organização que eu fiz, tá?
E aí?
É, a gente aqui no dia-a-dia, a gente acaba usando o planto aqui na maioria das vezes, tá? Então, ter o planto com a estrutura, e aí o repositório, ele cria a versão imagem. daquele automaticamente.
Eu lembro quem cadastrou, eu acho que foi o Felipe, não sei se foi a pessoa.
Mas beleza, usa esse repositório também para documentar também, tá?
É mais fácil depois pegar tudo e pedir pra IA no repositório só e pedir pra ela conectar tudo.
É, tem que usar bastante aí, tá? E o bokeh aí, aqui, é rapidinho, olha.
invés de estar desatualizado aqui, só vai mexer quando precisar de alguma iniciativa. Mas assim, acaba sendo melhor do que nada, né?
É, e assim, eu vou logar onde que eu posso ir lá da... deixa eu olhar aqui como é que funciona o... o que se chama benefício? Mesmo que eu esteja de atualidade, mas pelo menos eu sei onde procurar.
É, tem o... tem o orquestrador, tá? Isso tá em código. Dá pra ele construir o diagrama inteiro, tá? A computação inteira. É... a gente pode trocar uma ideia ali com o... com o Marcelinho, o Renan ali, também. na frente, e eles devem conseguir pegar, porque isso está tudo no orquestrador, tá? O orquestrador tem o passo a passo de tudo.
Ele é um repositório e onde ele configura as regras de negócio mesmo, então é hardcore. Se não está lá codado, não funciona.
Então, assim, aí seu passo a passo é mais fácil de pedir pra IA e construir um diagrama, por exemplo, pra visualizar.
Fechou, gente? Qualquer coisa, chama aí, tá?
Não, beleza.
E é isso.
Sim, isso, eu tenho dois níveis ali, domínio do sistema, muito mais como uma convenção adotada pela comunidade de software, em cima do backstage, então assim, o backstage trabalha dessa forma, ele tem o domínio e... tem que ter um sistema, tá? E aí meio que, ok, faz muito sentido para a gente também, vamos seguir essa estratégia também aqui, em vez de ter que recriar um negócio muito fora do padrão do backstage e ter que rodar a customização lá, tá? Então meio que a gente seguiu e olhamos essa estrutura e eu criei algumas outras customizações por fora, mais menores, né?
para trabalhar com as camadas mais transversais, mas não se prendam a esses detalhes, vocês podem criar outras coisas também aí.
É, não, mas eu vou manter atualizado esse negócio aí tá, eu tô com uma...
aqui atrás do spread, quem é que são os membros da pessoa, qual que é o usuário do GitHub e qual que é o email de acreditas. E aí a ideia é criar as referências do backstage. de own, de team, de tribe, tudo a partir dessa planilha, e não a partir de people, porque a people não conhece o squad, ou às vezes eu preciso movimentar a pessoa de um squad para o outro mais rápido, e people demora muito, então isso fica desatualizado no processo.
E aí a gente vai amarrar essa estrutura internacional ao acesso para fazer merge nos repositórios. Então, assim, quem quer code owner daquele repositório? Isso vai vir da planilha, não vai vir mais do tipo... Aí, teoricamente, a gente quer tirar a capacidade dos times de criar times no GitHub e organizar a sua própria code owner.
Isso virou uma bagunça, né? Isso virou uma bagunça, né? Então...
A gente começa pelo Backstage e depois o Backstage vai replicar pro Backstage, Replicate vai replicar pro GitHub, né? E aí depois o TeamSpawn deixa a replica do Backstage pro Datadog também, né? Aí a gente já barra tudo. A gente só precisa garantir que o backstage esteja para o ponto da verdade.

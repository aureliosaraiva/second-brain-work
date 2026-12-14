---
title: Entendendo o Antecipo
date: 2026-10-21
datetime_madrid: "2026-10-21 19:01"
datetime_brt: "2026-10-21 14:01"
source: notion-meeting-notes
notion_page_id: 400ed3be185b816f89bbcf5e8927679d
notion_url: "https://app.notion.com/p/400ed3be185b816f89bbcf5e8927679d"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: false
transcript_words: 0
raw: _raw/reunioes/2026-10-21_entendendo-o-antecipo/notion-8927679d.md
raw_id: reu-2026-10-21-entendendo-o-antecipo-2
---

# Entendendo o Antecipo

## Resumo

<p>
### Tarefas

- [ ] Conversar com o time do B2B para entender o futuro da infraestrutura de B2B e decidir se seguir por essa via
- [ ] Desenhar a solução completa de migração do Antecipo, incluindo todos os fluxos macro (integração via API, portal, parceiros)
- [ ] Validar se o fluxo de cartão de benefício passa pela API de integração
- [ ] Passar os nomes das pessoas do time de captação de empresas (farm/B2B)
- [ ] Definir estratégia de use cases prioritários (ex: focar primeiro em empresas via Portal RH antes de integrar Totus)

### Progresso

- <b>Mapeamento e limpeza da infraestrutura SCD</b>: Trabalho em andamento para mapear e remover aplicações legadas da SCD
  - Aplicações desligadas: Debit Balance, Embalde Payment, Signatures, ferramentas de Kafka (Kafka UI, Kafka Legacy, Kafka REST)
  - Acompanhamento de remoção de infraestrutura do digital wallet da Fintech em progresso
- <b>Migração de consignado</b>: Migração em andamento do Dexter para Philops
  - Prazo: Em teoria, até duas semanas não deverá haver mais contratos ativos de consignado antigo no sistema
  - Após conclusão, sistema de benefícios terá apenas cartão de benefício e antecipo
- <b>Explicação detalhada do fluxo atual do Antecipo</b>: Apresentado o funcionamento completo do produto
  - Fluxo de cadastro de empresas via Zoho CRM
  - Duas formas de integração: CSV direto ou via brokers (como Totus) que integram via API
  - Variabilidade nos dados recebidos das empresas (CPF, email, salário, margem) com implicações para LGPD
  - Jornada do cliente: identificação, envio de holerite, KYC, biometria, contrato tokenless, aprovação RH (quando necessária), desembolso
  - Modelo financeiro: dinheiro sai da conta SCD (aproximadamente R\$ 2-5 milhões de budget) e contratos são cedidos para fundo da Creditas para rotacionar capital

### Bloqueios

- <b>Complexidade de dados das empresas</b>: Cada empresa envia dados diferentes (algumas só email, outras só CPF, outras nenhum dado por questões de LGPD), criando múltiplos cenários de identificação
- <b>Portal RH precisa ser reconstruído</b>: O portal atual está muito amarrado ao sistema legado (admin) e provavelmente não poderá ser aproveitado na migração
- <b>Necessidade de nova entidade no orquestrador</b>: Atualmente o orquestrador tem três tipos de tarefas (automática, cliente, back-office), mas falta uma quarta entidade para tarefas de RH/empresa
- <b>Contrato com ClickSign vs BSP Contract</b>: Antecipo usa ClickSign para assinatura tokenless, mas deveria migrar para BSP Contract
  - BSP Contract ainda não priorizado para suportar assinatura por token
  - Migração pode representar downgrade na experiência
- <b>Componentes que precisam ser construídos</b>:
  - Serviço de Employee para relacionamento empresa-colaborador
  - Evolução do serviço Patreon para suportar empresas de RH e parâmetros adicionais
  - Camada de API abstrata (OpenBenefits ou similar) para operações de consulta e atualização
- <b>Restrições de enriquecimento de dados</b>: Não é possível usar dados fornecidos pelas empresas para enriquecer automaticamente o cadastro Person por questões de percepção do cliente e LGPD
- <b>Importância estratégica da API</b>: API é habilitador forte pois brokers como Totus têm parceria com milhares de empresas (ex: 20 mil empresas), facilitando escala
</p>

<p>
<p />

<p />
</p>

<p>
<p />

Obrigado. Obrigado. Obrigado.

Beleza.

Sim, sim, cara, é bem mais complexo, né? Eu tô, inclusive, fazendo mapeamento de tudo que tá na SCD, né, e tentando organizar lá. Não só isso, tá? Mas eu tô querendo... Eu quero remover coisa dentro da SCD o máximo possível.

Ai, ai, ai, dá, dá, tá filmando?

Ah, transaction... não, brincadeira, tá? Não, authorization... também não. Não, tinha uma aplicação chamada Debit Balance, eu desliguei ela, tinha uma outra Embalde Payment, eu também desliguei. Uma outra chamada Signatures, também eu desliguei, e desliguei, na verdade umas outras pequenas ali que não tem nada a ver com o BenQ é do Kafka, Kafka UI, Kafka Legacy, Kafka REST, negócios assim que a gente nunca usou essas ferramentas aí, não tem nada a ver com o ClusterHub, é apenas ferramenta pra acessar o Kafka.

Tô esperando lá, vamos ver se enrola algum problema.

Você vai remover o digital wallet da Fintech.

Ah, tá. Entendi. Só tem que remover a infra. Ah, tá. Se quiser eu já coloco no bolo que eu tenho aqui de acompanhamento de remoção de infra. Só me dar um pingo no like ali e vou posto.

Tchau, tchau.

Ele é muito simples, sabe, no final do dia, e assim, dificilmente tem algum tipo de inadimplência nesse tipo de produto. O lead time dele é altíssimo, altíssimo no caso de baixa, né, de... baixíssima, não é altíssima, e assim, ele inclusive é um dos Fuxon, que eu até comentei algumas vezes, inclusive, que ele usa a assinatura com o Tokenis da da

sabe. Tipo, a gente não faz assinatura com poke. O cara só entra no aplicativo, aperta o botão e o dinheiro tá na conta dele e depois é descontado. É muito rápido. Sim, sim. Por isso que até em várias vezes eu defendo que a gente tem respaldo legal pra usar o tocando já. A gente tá usando há quatro anos já.

Eu não tenho desenho de arquitetura aqui pra mostrar pra vocês, porque o sistema, vocês sabem, tá tudo funcionando num modelo ainda legado ali, né?

Só para eu mostrar para vocês como que isso chega...

Precisa, tá? Não tem como fugir desse ponto, tá? Sim, tem que sair de verde o déficit, tá? O ponto é o seguinte, tá? Eu tenho aqui...

É... as empresas, tá? Então aqui eu tenho empresas... Nossa, tá bem...

Olha a gente de companhia.

é o time de farm eu acho, não sei, tem um time lá de... Não sei, não vou saber o nome exato agora, mas eu te passo o nome das pessoas que tem ali, tá?

Isso, isso mesmo, tá? É... deixa eu ver... Empresa, né? Empresa.com, tá? E aqui é o que a gente chama de RH. Essas empresas aqui, elas têm lá uma base de dados de crédito. Como é que a gente chega nessas empresas aqui? Existe um time, não acredita, eu não vou lembrar o nome agora, que eles ficam lá, galera chamava de farm, sei lá.

B2B, né, coisa assim, tá? E eles fazem um processo lá de captação de empresas. Então eles ficam entrando em contato com as empresas, né, oferecendo serviços. Tipo alguém lá com uma pastinha tentando vender, tá? Isso aqui, se eu não me engano, vai para o Zoho, o CRM, tá?

Lá na Zorro-CRM, a gente era num CESFOS e a gente migrou pra Zorro-CRM quando a gente saiu do CESFOS. Então, assim, existe toda uma operação que funciona na Zorro-CRM, a gente tem um Kamban lá, a gente tem todo um processo, a gente tem um processo lá de validação de empresa, se a gente aceita aquela empresa ou não, e quando chega lá na etapa final do funil...

Alguém vai lá no portfolio, pega e cadastra essa empresa, é verdade?

Não, aqui é só para benefícios, tanto é que as duas plataformas não se conversam. São duas plataformas com um patrônio diferente. Não significa que a gente não deveria seguir a estratégia de unificar. Significa que hoje são duas coisas com um patrônio diferente.

Uma pessoa interna da Credita, inclusive. E lá...

ela acessa aqui, ela cadastra essa empresa dentro do admin, ou seja, ele vai lá, entra no formulário assim, olha, empresa XPTOL, CINEPJ é isso aqui, blá, blá, blá, blá, blá, blá, blá, tá? E aí o que acontece? Essas empresas aqui, tá? Existem duas formas de se integrar com o Acreditas, tá?

Eu posso, deixa eu reduzir isso aqui, eu posso ser uma empresa, tá? E eu posso me integrar com, acredito, é direto via IPR. Tá, tem outros... meio que é... opps, tô meio perdido nos meus mouse aqui, tá gente? É... eu posso fazer isso via... CSV, tá? Existe uma pessoa dentro da Credita que fica em contato com as empresas atualizando as bases de dados, né, aqui dentro. E existe o que a gente tem lá que é...

Alguns brokers da vida. Todos. Não lembro se tem outros agora, eu lembro que tem, mas não lembro o nome, tá? tem outras empresas. E essas empresas aqui, o TOTUS, eu posso ter várias empresas colocadas nelas. Ou seja, a integração acontece a TOTUS e a TOTUS integra com a gente via API.

Para que que é essa integração? Essas empresas, elas mandam a base de dados delas para os funcionários, diariamente. Quem foi recidido, quem não foi recidido e tal, eles ficam mandando essas atualizações. Tem empresa que manda o CPF do cliente, tem empresa que só manda o e-mail do cliente.

Tem empresa que não manda dado nenhum do cliente. Isso é um ponto importante para a hora de considerar a solução. Empresa simplesmente não manda nada por causa que ela acha que é uma violação do direito da LGTT, ou a empresa não tem assinado com o cliente, com os funcionários dela, autorização para propagar a informação.

Tem outro que fala que CPF a gente não pode propagar, então tá aqui o e-mail da pessoa, e isso meio que alimenta o admin, e o admin também, além de cadastro das empresas, tem lá...

é base de colaboradores, tá? Então, lá no Admin, eu tenho todas as empresas, eu tenho todos os colaboradores e onde eles estão. Junto com essas informações aqui, a maioria das empresas manda também o salário que a pessoa tem em um mês, tá? Outras não mandam o salário, outras mandam só tudo que está disponível da margem dela do outro mês, tá? Só para vocês considerarem que é uma bagunça essa questão de receber os dados aqui, tá?

E isso aqui eu só estou falando só da parte de cadastro da empresa, tá? Não estou nem falando da parte de pegar o antecipa ainda. Isso é o que acontece, tá? nem chegou no produto, tá? E esse fluxo aqui, ele funciona tanto para a empresa, tá? Tanto para o antecívio quanto para o benefício, o legado que existia, a gente não tem mais. O fluxo de cartão, o benefício, eu não tenho tanta certeza se ele passa por aqui. Eu não tenho tanta certeza se ele passa pela IPA, então eu preciso validar isso.

Falei tudo. Isso, morreu. Morreu, tá.

Ainda tem, estou fazendo a migração nesse momento do Dexter para o Philops, tá? Então assim, em teoria... Em teoria, até daqui a duas semanas, segundo a ANALO, deveria não ter mais nenhum contrato ativo dentro do DEC de consignado antigo, deveria estar tudo no final. E aí o que vai sobrar dentro desse sistema todo de benefício? Somente cartão de benefício e antecipo.

Então, se vocês mexerem em qualquer coisa aqui, o impacto de vocês é somente nesses dois produtos. Não é que seja pouco, mas é somente nesses dois produtos, não precisa se preocupar com sessão de contrato, cobrança, hã?

E aí, beleza, tá? Ok. Esse aqui é só o fluxo de cadastro, tá? Aí quando entra o colaborador, o David Lynch...

Ele tem duas formas, tá? Eu não tenho certeza se ainda tá assim, tá? Ou se a gente precisa validar, tá? Existe... O app acredita que ele pode entrar e solicitar um antecipo. também dá pra fazer chamadas, tá? Então assim, eu não lembro se isso aqui era só especificamente pro consignado, mas eu acho que funciona pro antecipo também, tá?

Existe um aplicativo, ou seja, eles não baixam o aplicativo de acreditas e eles fazem a contratação diretamente via aplicativo da empresa que está servindo de broker para várias empresas aqui, tá? E aí a Toto meio que intermedia o processo, manda documento, faz assinatura, coleta dados, meio que segue o fluxo deles inteiro, tá?

Então tem duas formas, ou o cliente acessa o aplicativo ou acessa a todos. Mas bem que dentro do aplicativo, fala...

Tá, é isso.

Deixa eu botar um pedacinho aqui.

Quando a empresa tem o CSV ali, ela pode usar o portal RH para atualizar a base de dados também. Não só atualizar a base de dados, mas ela olha, por exemplo, quem que pediu antecipo, quem que não pediu, para saber de quem que ela vai descontar na folha, tá? Tudo isso está dentro do Portal 9H.

Então, aqui é uma meia que faz a gestão do processo e o porta-norregá é uma ponte para o admin.

Fáceis aí que é. Sim.

Porque aí a Totsos faz o processo inteiro, porque alimenta a base de dados, atualiza a base de dados, ela lê via quem tem contrato ativo, quem não tem contrato ativo, quem quitou, quem não quitou, eles acessam tudo via IPA. Nossas IPIs hoje dão acesso praticamente total a tudo que existe de benefícios.

Ok, aí aqui dentro da base de dados do cliente, ou seja, o cliente acessa o aplicativo da Creators. Quanto ao Tautos aqui, é um pouco... eu não sei exatamente o fluxo lá dentro, tá? Mas o aplicativo da Griditas, uma vez que a pessoa for fazer o login, ela tem que...

Dependendo dos dados que a empresa forneceu, eu consigo identificar que a pessoa é um antecipo. Dependendo dos dados que a pessoa não forneceu, que a empresa forneceu, eu não consigo identificar. Ou seja, mas se ela mandou o CPF pra gente, ou mandou o e-mail, eu consigo identificar o cliente, tá? Então eu tenho o cliente aqui, sei lá, identificar.

E aí eu tenho um outro caso aqui, que é...

Maldito!

Só que a pessoa sabe que ela tem um antecibo porque ela recebe o comunicado da empresa, ó, você tem parceria que acredita, então você pode fazer o cadastro. Então a pessoa baixa o aplicativo Acredita, cria um acesso comum ali, inclusive com o e-mail pessoal dela, nada impede isso.

Só que quando chega no fluxo de não-identificado, a gente pede o... o... o leite.

porque a pessoa quer um anticípio, mas eu não sei quem é ela e eu também não sei nem que empresa ela trabalha. então ela precisa se identificar. Aí é, ela me mandou o Olerit dela, com base no Olerit eu sei quem é a empresa porque eu consigo fazer OCR e fazer outras análises.

ou a pessoa fornece o CLPJ e eu consigo valentar todo o processo, tá? Só que, independente do caso, o Olelite acaba sendo quase que obrigatório aqui, por quê? Porque tem um fluxo de que vai ser? Que a gente verifique, putz, essa pessoa é realmente a funcionária dessa empresa, tá?

E aí, isso aqui vai lá para o focus de QoIC, que a gente faz uma validação. Depois disso aqui, uma vez aprovado ali, a gente faz...

Fazer a biometria...

E dá-lhe uma carta.

E aí, por último, a gente já tem o contrato.

E logo depois, aqui, tem uma pegadinha, tá?

Aqui a gente tem o portal do Erraguel novamente.

E aí, eu tenho aqui...

Alguém do RH, que basicamente o que ele vai fazer, ele vai aprovar esse antecipador de salário aqui. Algumas empresas têm fluxo automatizado, ou seja, aprova automaticamente, mas essas que aprovam automaticamente geralmente são as que fornecem todos os dados do cliente, ou seja, eu sei que a pessoa é profissional, mas no caso que eu não sei quem a pessoa é profissional, a pessoa assina o contrato inteiro, em todo o processo.

E aí cai lá no portal do RH, vem uma pessoa animalista, assim, a provar ou não, e ela verifica. Pô, tá. A Maria pediu antecipo aqui. A Maria é minha funcionária, fato. Pô, tá, é. Então vou aprovar. Não, a Maria não é minha funcionária, então não vou aprovar.

Uma vez aprovado aqui, é o que a gente faz aqui com o desembolso.

Ali a gente tem o desembolso aqui do processo, tá? Ou seja, o fluxo aqui é extremamente rápido, bem simples.

Então, assim, o pessoal bem identificou, fez o leirismo, fez o que vai ser, roda políticas, fez a biometria, dados bancários. O contrato, que ele não tem que ver isso aí na tela, como eu falei, é tokenless, ele mesmo assina, vê as condições e já aceita. Tem uma etapa de aprovação, que ela existe ou não existe, depende da empresa e da situação. A pessoa aprovou, faz o desembolso e acabou o seu recluse antecipado.

Feito o desembolso e já vai ser descontado o antecipo na próxima parcela, na próxima salária do cliente. Fala, Janice.

Com toda certeza deve ter, eu não vou saber te responder agora, mas assim, a gente tem o streck aqui, é mandar uma série de eventos, no mínimo push notification a pessoa recebe. A gente tem reachabilidade desse ponto aqui. Os detalhes eu não vou saber porque isso está com o TibiaCRM e isso a galera muda o tempo inteiro, como é que eles vão fazer a comunicação.

Mas assim, com toda certeza, se a pessoa entrou até nesta tela, a gente tem reatividade e deve ter uma comunicação pedindo pra ela voltar, tá? Pra concluir o fluxo, tá? sobre a empresa ser notificada, ela não vai ser notificada, ela promete que ela só vai ser notificada nessa etapa aqui, uma vez que eu finalizei o processo, tá? Só que...

E aí aqui eu tenho dois tipos de notificação, eu só notifico que eu já emprestei, é um caso que eu tenho confiança, ou às vezes é um caso da pessoa estar solicitando o antecipo pela segunda vez. Aí quando ela solicita o antecípio pela segunda vez, ela entra no fluxo automático de aprovação já. Nem passa pela aprovação, porque eu já sei quem é ela e não preciso dar RH aprovando. E aí tem os casos que eu não sei, aí eu mando pro RH e o RH tem que aprovar aquele antecipação.

Até porque a pessoa pode estar sendo desligada no mês seguinte e ela não sabe. Tem alguns casos que podem acontecer de sem dúvida.

Não necessariamente é uma aprovação se é meu funcionário ou não é meu funcionário. Existe essa solicitação de antecipação de salário, você aprova ou não aprova o desembolso. Você quer dizer, você aprova ou não aprova a antecipação, independente do desembolso, né? Assim, só que durante essa etapa, o funcionário da RHL vai ter que fazer um double check. Cara, essa pessoa aqui, ela vai ser desligada no mês seguinte, né? Ela tem margem comprometida, sei lá, alguma coisa que não pode ser antecipar o salário.

Ela é realmente funcionária da minha empresa? Às vezes não. Às vezes, por exemplo, eu tenho uma única empresa de RH gerenciando várias empresas. Ou seja, ela tem que ir a um aglomerado ali, assim, eu nem sei qual é a empresa que a pessoa tá alocada, às vezes, né? Às vezes ela tá alocada em outra filial, porque tem uma combinação de CNPJs aí. Tem várias empresas que têm chão de fábrica, né? E geralmente são essas pessoas que geralmente pegam antecipação de salário, assim.

Cara, e essas empresas têm 5, 6 CNPJs diferentes. Infiliar diferente. Então tem essa complexidade aí, né? Então por isso que algumas empresas têm aprovação aí, né?

Isso, ele entra no fluxo automático, tá, mas isso a regra muda de empresa para empresa, tá. Tem empresas que diz assim, eu quero aprovar tudo e tem empresas que fala, olha, depois do segundo antecipo eu quero que seja aprovado automaticamente. É uma regra do RH, geralmente está em contrato com a credita de como é que vai funcionar o fluxo.

Tchau!

Não, não tem, ele tem que falar com algum account manager, consultor que está atendendo a conta dele para fazer essas alterações aí. Aí essas alterações são feitas no admin.

Não tenho certeza como é que tá essa regra hoje, tá? Porque isso é regra de marketing ali, de configuração, tá? Eles podem mostrar pra todo mundo ou eles podem mostrar só pra quem eles estão... tem uma referência que poderia ser um antecípio. Eu não sei te falar hoje, tá?

É, valeu prazer pra todos, mas talvez esteja num ponto que não seriamente seja via banner, mas tá em outro ponto que eu consigo chegar a noticiar, tá? É que talvez a parte do banning seja, vou atacar quem realmente eu tenho certeza. E não vou mostrar o antecípio aleatoriamente pra todo mundo no dashboard.

Mas isso acaba sendo uma estratégia de marketing e é controlado geralmente via feature flags para a utilização do próprio dashboard mesmo, tá?

Tá, é uma combinação de vários serviços aí. Foi?

Oi, voltou?

Minha internet estava meio ruim hoje aqui. Não, o que eu falei é que o IC acaba sendo uma combinação de várias coisas, né? Eu tenho motores lá de política de agrivo, tenho trust, tenho várias coisas aí, tá? Eu simplifiquei aqui, né? Mas tem várias mini políticas aí no processo, tá?

O dinheiro hoje que sai da SCD, só que o contrato hoje de antecipo ele... Ele passa por uma ClickSign, não que ele seja exclusivo, mas porque ele tem um serviço de assinatura de contrato à parte, não usa BSP Contract, como a gente fez ali no consignado. Primeiro porque não existia e acabou fazendo uma solução à parte.

Só que eu entendo que não é possível solução aqui, a gente deveria partir para a BSP Contracts exportar, tá? Aí entra todo o fluxo lá dentro interno, né? E o desembolso ocorre também via... via SCD, tá? Então, o dinheiro sai da conta da SCD, sempre.

O dinheiro da SCD é dinheiro da própria Creditas Bank, ou seja, a gente tem uma conta bancária como qualquer outra, como se fosse um banco, tá? Se eu não me engano, acho que a gente tem 2 ou 5 milhões, eu acho, nessa conta, tá? Esse é normalmente o nosso budget aí que a gente tem, é o dinheiro que a gente tem pra rotacionar, tá?

Ou seja, eu empresto o dinheiro, ele sai da conta, ou seja, eu pago com o dinheiro da SCD. E no caso do antecipo, eu pego o antecipo e eu cedo ele para um fundo. Eu vou ceder ele para um fundo. Quando eu cedo ele para o fundo, o fundo está comprando o contrato, ele pega esse dinheiro, paga para a Creditas e a gente devolve para o Caixa da Creditas.

Ele fica rotacionando, ou seja, fiz um empréstimo ali de R\$ 500 mil, vamos supor, tem um budget lá de R\$ 2 milhões, a minha conta agora só tem R\$ 1,5 milhão, só que se eu fizer quatro empréstimos de R\$ 500 mil, eu fico sem dinheiro. Não tem mais de onde tirar dinheiro, então o que a acredita faz? Ela pega aquele contrato, vende para um fundo, o fundo paga e a gente reabastece o contrato. E acontece isso o dia inteiro dentro da conta da S&D, ou seja, é um vai e volta de dinheiro.

A gente faz o empréstimo, vende e recupera, faz o empréstimo, vende e recupera. Então é assim que funciona.

Isso, do banco funciona um pouco diferente, geralmente ele não vende os contratos, por exemplo, Itaú, Bradesco, Nubank, por exemplo, eles não fazem esse processo que a gente faz aqui. Porque assim, a gente é uma instituição financeira, eles são bancos, ou seja, eles estão em outro nível de regulatória, então assim, eles por padrão, eles têm que manter um caixa altíssimo dentro do disponível, tipo, o nosso é 2 milhões, que é um fluxo bem pequeno, só que um banco, por exemplo, como o Nubank, tem que manter, sei lá, quantos

fazer nada com aquele dinheiro na conta. E assim, tem que deixar uma reserva ainda, sabe? Ou seja, teoricamente, todos os contratos do banco de empréstimo, ele acaba usando dinheiro de todas as contas correntes. Então, toda vez que você deixa dinheiro na conta corrente do Nubank, ele está emprestando para a Duda. E ele está fazendo isso internamente, só que o dinheiro não sai da conta do Nubank, diferente da Creditas.

Ele acredita que o dinheiro sai da conta e, ouvindo o contrato para outra empresa, recupera o valor. O banco fica circulando eternamente, com CDB, com conta bancária, e tem outros mecanismos para isso. O processo é bem complexo, eu sou bem ruim dessa compreensão, mas...

Ache que...

Vende e recupera, vende e recupera o tempo todo.

Sim, só o seguinte, a gente tem um tempo lá, é um fundo de acreditas mesmo, especificamente que a gente faz esse repasse para poder recuperar o valor até chegar o próximo mês e conseguir fazer a cobrança da folha de pagamento do colaborador.

Olha, eu não vou dizer que não tem, mas deve ter alguns salários de dinâmica e influência, mas eu diria que é baixíssimo, tá? Porque mesmo no caso de rescisão, tá? Supondo que... Lembra de dizer de fluxo que eu passei aqui, tá? Passou no fluxo automático, tá?

Só que no mês seguinte eu já desembolsei, eu antecipei, por exemplo, metade do salário dela. E no mês seguinte a pessoa está programada para ser desligada. A gente tem um contrato que acredita que, na rescisão, a gente pega o valor de volta. Então quando é a rescisão no mês que vem, se tiver algum contrato pendente, a gente vai fazer a rescisão e a gente vai recuperar esse dinheiro de volta.

Então, teoricamente, acredita-se, a gente não perde. Eu acho que os casos mais de inadimplência aqui, talvez seja a inadimplência da empresa do que especificamente do colaborador. Tipo, a empresa não paga acreditas. Eu acho que é o cenário mais crítico aqui, tá? Porque o pagamento aqui, quem faz, em todos os cenários do município, é a empresa que paga acreditas. Não é o colaborador que paga acreditas, apesar de sair o salário dele.

Tchau, tchau, tchau!

Isso. Isso. Só que essa parte que ele tem que pagar para acreditar, quem paga é a empresa, ela desconta nas folhas e já transfere o dinheiro pra gente. É que nem acontece com, por exemplo, agora, com o novo consignado trabalhador, né? Acontece da mesma forma, só que em vez do colaborador pagar acreditas, no caso a empresa, ela tá pagando o governo, e o governo paga acreditas.

Boa pergunta. É um produto que não dá lucro, quase. Tá? Mas assim, é... Não dá lucro mais ou menos, a gente não cobra juros desse produto, ou seja, a gente antecipa para o mês seguinte sem nenhum tipo de problema. A gente está cobrando agora, faz algum tempo, uma taxa que é um...

Não sei se agora a gente tá chamando de TAC, se a gente tá chamando de TC, sei lá qual que é a coisa assim. Tem uma taxinha lá que a gente cobra, ou seja, é um valor fixo inclusive, se não me engano, acho que não é percentual, eu não tenho certeza.

R\$30, né? Ou seja, para cada solicitação tem R\$30 que a pessoa paga de taxa por ter antecipado o salário dela, independente do valor, não sei se tem um limite lá de TEP, tá? Teria que olhar as políticas para ver. Então a gente ganha nessa taxa, tá, Duda?

Ela paga o produto? Não, não paga o produto ainda, tá? Toda essa operação. Só que a parte do antecipo era importante para a Creditas pela captação. Ou seja, é um cliente fácil que entra barato. Uma vez que eu entro dentro do aplicativo da Creditas, eu consigo oferecer outros produtos para ela. Eu consigo oferecer mais campanhas de marketing, de auto-wacketing, home-wacketing, seguros e outras coisas assim, tá? Então o Antecipo não está muito na linha de...

Vamos ganhar dinheiro, e sim, vamos usar o Antecipo como canal de entrada de captação de leads barato. Barato, sempre acho, mas ainda assim barato. Porque a pessoa geralmente é uma pessoa recorrente dentro da aplicativa, tá? Se vocês olharem, por exemplo, alguns históricos, cara, tem pessoa que pega antecipo todo santo mês.

E não é pouca, muita gente. Todo mês ela está fazendo. Saca R\$300, no mesmo mês saca mais R\$200, depois saca mais R\$300. Às vezes é R\$305 no mesmo mês.

Não, não necessariamente, a gente está protegido, a empresa é protegida e a gente também. O que acontece, você vai receber a rescisão, a empresa vai descontar tudo que ela tiver que descontar do salário, ela vai descontar. Então sim, se tem auxílio de farmácia, pendência, hora extra e tudo mais, isso vai subtraindo do valor relacionado à rescisão.

as questões legais foram atendidas, sobra o que está descontado em folha, por exemplo, antecipo, consignado, coisas assim. O que sobrou, a gente pega esse valor e aí a empresa repassa para acreditores, tá? Supondo que a empresa fez todo o cenário maluco lá e assim, cara, não sobrou nada, mas ainda assim você tem que pagar o antecipo. Isso vira uma dívida na...

pra você na PJ. Na PJ não, na PF, como pessoa física. Ou seja, acredita que vai te cobrar na pessoa física aquela antecipação do salário. Aí entra no processo de juros. Se não me engano, não tenho certeza agora dos juros aí. Mas a gente cobra ainda, a gente ainda cobra pessoa ainda na PF.

Se na rescisão a gente conseguir quitar, ok, se não conseguir quitar, a gente vai cobrar na APF. Por exemplo, se você está devendo mil reais para créditos e só sobrou quinhentos, quinhentos reais lá disponível para pagar créditos, a gente vai cobrar aqueles quinhentos reais e vai cobrar de você quinhentos na APF.

O que que é um teclado?

Isso, a mesma estratégia, ou seja, é para fortalecer o ecossistema, a rotação aqui, só que seguros diferentes de antecipo, ele se paga, ele dá louco. Então, lada, de certa forma, paga a operação, né? Antecipo, não, né?

Tem, isso está em políticas e isso está estabelecido para cada empresa, é diferente. A empresa determina, existe um limite legal, se não me engano, e cada empresa tem um limite diferente de quanto a empresa diz a ela. No meu funcionário, eu só vou liberar no máximo 20% de antecipação do salário.

Mas que isso pra mim é arriscado demais.

Eu não tenho certeza, eu acho que existe talvez um limite aí, tá? Eu acho que... eu acho que a gente cobra a taxa a partir de tantos reais, por exemplo, se eu saco. Eu não sei se eu cobro a partir de tantos reais ou se a gente tem um... Sendo que não, acho que a gente tem um valor mínimo que eu posso antecipar. Eu não posso antecipar 50 reais.

Mas, assim, isso tá em políticas também, tá? A gente teria que conversar com o time do motor e ver como é que tá essas regras aí, tá? Eu não vou saber de responder porque isso acaba mudando de tempos em tempos, né?

é usar a mesma, os mesmos componentes, eles são adaptados, o que acontece é, tem muitos componentes que são iguais, sabe, ou seja, KYC, KYC são chamadas de motores, o componente é preparado para isso, então é sistema de orquestração, biometria é o mesmo componente que a gente tem hoje ali, dados bancários é o mesmo componente, contrato, o mesmo componente,

com relação a Toklens, só que o time de BSP Contract deveria resolver essa parte de assinatura por Token. Eu sei que está no radar deles resolver isso aí, só que não foi meio priorizado ainda. A parte de contrato aqui a gente teria um downgrade se a gente for migrar para o contrato que a gente tem hoje.

O desembolso, ele vai seguir o discurso por ele que a gente já tem o desembolso da credita normalmente. E aí o contrato ele vai automaticamente para a Finox, uma vez que eu faço o desembolso. no processo, segue o fluxo, ou seja, na parte final você não tem nem nada pra ser feito, tá? O fluxo se encerra quando acaba o desembolso. Só que...

Sim, porque no final é o orquestrador que vai dizer quais são as regras, as etapas, que aí eu vou criar uma etapa lá que é de aprovação, dependendo da regra, que eu vou ter o RH aqui pra seguir o fluxo ou não seguir, porque hoje a gente tem três atores ali no orquestrador, tá?

Eu tenho... Uma tarefa automática, que geralmente são políticas, que vai ser. Eu tenho uma tarefa do cliente, que são biometria, dados bancários e coisas assim. E eu tenho uma tarefa de back-office, que é uma tarefa interna do nosso time da Creditas. O que eu não tenho aqui é a quarta entidade, que é uma tarefa do RH.

Então, a gente deveria ter lá no orquestrador uma representação que existe uma tarefa, uma etapa do fluxo que tem uma dependência externa e essa externa não é um cliente, é uma empresa. Passei.

Existe um serviço chamado Patreon. Que é onde a gente está salvando as empresas que são parceiras da Creditas. A gente não oficializou esse serviço para ser centralizado ainda, porque está tudo espalhado, as empresas CNPJs, mas é um serviço que já existe há algum tempo e ele é utilizado pelas parcerias de B2B, de Auto e Home.

Então a gente meio que cadastra dentro desse serviço aqui. As empresas vão ser cadastradas dentro do serviço, para autorizações também, por exemplo, se aprova na primeira vez, na segunda vez, qualquer coisa do gênero, tudo estaria aqui dentro desse serviço.

Então, só teria que evoluir para salvar as empresas de RH e suportar alguns parâmetros a mais para ser consumido. O que precisaria ser construído lateralmente? um serviço de employee, que é onde vai ter o relacionamento aqui entre empresa e colaborador. Porque lembra que eu recebo a lista de funcionários?

Eu preciso ter uma base de dados que vai ter a lista de empresas, tá? Essa lista de empresas aqui, de certa forma, ela tá conectada com a Epson também, tá?

Em alguns casos, eu vou estar com persas. Em outros casos, eu não vou estar com persas. Se eu tenho CPF, eu consigo já linkar e reaproveitar dados. Se eu não tenho CPF, eu vou ter que coletar o CPF da minha jornada. Em algum momento, eu vou identificar o cliente e, aí sim, eu tenho persa toda a jornada novamente.

E aí eu consigo alimentar essa base para ela se auto-enriquecer conforme a gente vai avançando. Então assim, teria que construir esses componentes extras aqui, e muito provavelmente o portal do RH teria que ser refeito. Dificilmente daria para aproveitar o portal do RH hoje, ele está muito amarrado ao algin.

a forma como ele trabalha.

São empresas também, isso. É que essas empresas acabam entrando como lead, né? Entram na esteira como lead ali.

Como que ele chamou lá? OpenBenefits. Não sei o nome, vamos usar esse nome, tá? Mas é... Terei que ter algum serviço aqui que seria a ponte de IPA. O que eu vou permitir de operação? Consultar contratos, enviar colaborador, alterar dados de empresas, não sei, alterar flags, consultar contratos. Então tem que criar uma camada aqui abstrata para consumir os dados.

Aqui provavelmente a gente deve utilizar uma boa parte da infraestrutura de B2B. Talvez, tá? Eu não tenho certeza ainda. Mas... eu deveria conseguir aproveitar a parte de B2B também lá, né? Mas assim... Fato é esse aqui, tá? Esse é o cenário que não tem hoje, tá?

Eu acho que, na verdade, acho que nem precisa, tá? Eu acho que, conforme vocês forem avançando aqui, eu mesmo vou conversar com o time do B2B, vocês podem estar entrando na conversa também, tá? Muito para entender qual é o futuro do B2B, para saber se a gente segue por lá ou não, sabe?

E aí, dependendo de como é que a gente chegar na conclusão, ou a gente avança, aí sim vocês entram com mais detalhes para ver como é que vão trabalhar, né? Mas até lá eu não tenho certeza se a gente valsa a vitória ainda, tá?

Tudo com o meio da lápis, sim.

Isso, a LAP tem uma operação daquele momento do cliente, ou seja, uma proposta, ou seja, uma LAP para cada solicitação de antecipação que ele pediu. Só que ele não guarda, por exemplo, se a pessoa tem antecipo ou se ela tem cartão. Isso provavelmente estaria aqui dentro da emploria. Aqui dentro da emploria o relacionamento é se eu tenho antecipo ou não tenho antecipo. Se eu tenho cartão de benefício ou não tenho cartão de benefício.

Até porque o serviço do employee vai ter que salvar o salário da pessoa, a margem, tudo que precisa sobre aquele colaborador.

Não, vai ficar em Play.

Porque primeiro que algumas empresas, assim, teoricamente a gente não pode usar os dados da empresa para enriquecer os dados internos das creditas.

É, então, teoricamente a gente não poderia fazer esse ponto aí, tá? E o outro é que, por exemplo, eu tenho lá em praça o e-mail XPTO. e é um e-mail pessoal seu. Aí vem a empresa e manda um outro e-mail. Eu simplesmente substituo o seu e-mail, faço o quê? Adiciono. Simplesmente vai entrar no aplicativo e vai aparecer um e-mail novo, vai aparecer um endereço novo lá que a empresa forneceu, mas eu não forneci, mas você não forneceu para a Creditas?

Ou seja, como é que a Creditas pegou o meu telefone? Será que a empresa está vazando meus dados pessoais da empresa para a Creditas? A Creditas agora tem a minha base inteira? Que tipo de informação tem? Então entra em uma questão de conflito, de percepção do próprio cliente, né? Como que chegou nessa informação se eu nunca forneci pra creditas?

Por isso que a gente não enriquece dados também com o biro, ou seja, a gente consulta dados no biro, o biro, por exemplo, fala qual que é o teu endereço às vezes, só que eu não atualizo o teu cadastro. endereço. Eu só digo, ó, está divergente. Eu não vou lá e corrijo. Ou a Receita Federal fala, ó, o seu nome tem um sobrenome aqui que não está registrado, acredite. Eu não corrijo isso. Eu falo pro cliente, olha, existe inconsistência no nome. Então, por isso que a gente não atualiza a base de person sempre, tá?

Quando que a gente vai atualizar dados de Pearson, tá? Uma vez que eu segui o fluxo inteiro, tá, o cliente tá seguindo, o cliente tá fornecendo dados pra mim, eu tô atualizando o Pearson, tá? O cliente forneceu CPF, criei o Pearson. forneceu o nome o cliente fez biometria, atualizei o PERSA com o cliente do ITB o cliente forneceu dados bancários, atualizei o PERSA com o ITB o cliente forneceu, sei lá, o interesse da pessoa, atualizei o PERSA mas porque ele ele promotivamente está dando esses dados

Entende?

que é a loucura mais sempre que a gente tenta

É, um milhão de regras do governo que ninguém entende.

Eu acho que a gente tem que desenhar a solução toda, tá? A gente desenha a solução toda e depois a gente fatia como a gente vai executar, né?

Porque eu acho que tem muita ponta solta aqui no processo ainda, que vai ser mapeada. Principalmente essa relação aqui, por exemplo, que às vezes eu tenho o salário, às vezes eu tenho só a margem do cliente. Às vezes eu tenho o nome, às vezes eu tenho o CPF, às vezes eu tenho o e-mail, assim, tudo depende dos dados que a empresa vai fornecer pra gente.

pra identificação, né? Então, é... acho que tem vários caminhos aqui que precisa ser mapeado acho que a gente pode desenhar a solução toda, talvez não entra assim na regra, tá? depois a gente fatia como é que a gente vai executar, né?

E até também separar também, desculpa rapidinho, separar os use cases aqui, né, por exemplo, eu posso fazer um antecipo, tá, pra atender só as empresas que estão acessando via porta BH, por enquanto. Eu posso deixar, por exemplo, a Tautos ali de fora, que é um dos mais complexos que tem. Porque aí eu pegaria quase 60% da base de dados, talvez.

Então, tem uma questão aqui de que, dependendo do que a gente escolher, ela simplifica e vai definir o que a gente vai definir de estratégia. Por exemplo, se eu for para quem está no Porto Alegre, eu não preciso fazer API de integração. que a galera tá fazendo tudo no meu portador HR. Ou eu vou VIPar e eu deixo o portador HR por fora, né? Então... muda um pouco, né, o cenário.

É, isso, porque assim, a EPI hoje, tá, ela é o que... é um habilitador muito forte pra gente, tá? Porque a gente faz parceria com a TOTOS e a TOTOS, por exemplo, tem parceria lá com 20 mil empresas. Então é muito fácil a TOTUS vir e habilitar o Antecipo para essas empresas como uma flag dentro do produto deles. Ou seja, como uma única flag eles disponibilizam automaticamente o Antecipo de todas as empresas aqui. Quando a gente não tem a TOTUS, por exemplo, no caminho, ou empresas similares, eu tenho que bater direto na porta do iFood, olha só, eu tenho um produto aqui do Antecipo, você gostaria de fazer uma parceria com o que acreditas?

Sabe, eu tenho que ir empresa a empresa, quando eu tenho a CGGate de integração, eu faço parceria com o Gator e as empresas simplificam o processo de me comunicar. com um mercado inteiro de empresas integradas ali.

Eu passei bem por cima aqui, não consegui entrar no detalhe, mas para conhecer o fluxo macro eu acho que dá uma ajuda a vocês aqui, mas assim, a gente pode fazer mais sessões aqui para a gente, conforme vocês vão avançando nas discussões, eu posso entrar mais no detalhe com vocês para a gente desenhar as soluções.

Quando eu falo em desenhar a solução toda, significa que eu tenho que ter todas as regras. Mas eu acho que eu tenho que pensar pelo menos no fluxo macro completo, que é integração diretamente de VIP. Eu tenho o portal, eu tenho os parceiros, eu tenho como que eu gerencio isso, eu tenho o fluxo em si.

com os caminhos alternativos aqui, mas eu não preciso entrar no detalhe, por exemplo, de recordes de negócios para desenhar a solução inteira, tá? Isso aí a gente meio que vai fragmentando o processo de entrega do que a gente vai fazer.

É isso, valeu, gente.
</p>

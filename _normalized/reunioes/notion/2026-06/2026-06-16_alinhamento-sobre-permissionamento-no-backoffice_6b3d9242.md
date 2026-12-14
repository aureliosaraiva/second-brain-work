---
title: Alinhamento sobre Permissionamento no Backoffice ‣
date: 2026-06-16
datetime_madrid: "2026-06-16 16:42"
datetime_brt: "2026-06-16 11:42"
source: notion-meeting-notes
notion_page_id: 381ed3be185b806ab6fbffdf6b3d9242
notion_url: "https://app.notion.com/p/381ed3be185b806ab6fbffdf6b3d9242"
series: Avulsa
type: Alinhamento
language: PT
topics: [Backoffice, InfoSec, Nova esteira]
people: []
has_summary: true
has_transcript: true
transcript_words: 2946
raw: _raw/reunioes/2026-06-16_alinhamento-sobre-permissionamento-no-backoffice/notion-6b3d9242.md
raw_id: reu-2026-06-16-alinhamento-sobre-permissionamento-no-ba
---

# Alinhamento sobre Permissionamento no Backoffice ‣

## Resumo

### Tarefas
- [ ] Mapear todas as permissões necessárias para o módulo de decisões assistidas (visualizar, aprovar, rejeitar, deletar)
- [ ] Cadastrar constantes de permissões no arquivo de configuração do authorization
- [ ] Editar arquivos Permission e Roles no serviço Authorization para configurar as permissões
- [ ] Criar roles para cada tipo de perfil de usuário (ex: formalização, comercial, seguros, auto)
- [ ] Solicitar ao time de IAM a criação dos grupos de permissão (sec backoffice) com lista de usuários e aprovador definido
- [ ] Coordenar com time de Produto a definição de granularidade de permissões
- [ ] Alinhar com times de Comercial e Formalização sobre necessidades específicas de permissão
- [ ] Consultar time de IAM sobre recomendações de permissionamento se necessário
- [ ] Compartilhar link do Google Office e documentação de mapeamento
### Progresso
- **Componentes de interface disponíveis**: Explicado o uso de Permission Guard e usePermission para controlar visibilidade de elementos na interface
- **Exemplos práticos demonstrados**: Foram mostrados exemplos de implementação de permissões em abas e componentes customizados
- **Estrutura de configuração mapeada**: Detalhada a estrutura de arquivos Permission e Roles no serviço Authorization
- **Processo de criação de grupos definido**: Esclarecido o fluxo de solicitação ao time de IAM para criação de grupos de permissão
- **Boas práticas compartilhadas**: Orientações sobre granularidade de permissões e estruturas legadas a evitar
### Bloqueios
- **Granularidade de permissões indefinida**: Precisa definir o nível de detalhe das permissões com os times envolvidos (por contexto, não por campo)
- **Responsabilidade pela definição de permissões**: Necessário alinhamento entre Produto, Comercial, Formalização e IAM sobre quem pode acessar o quê
- **Coordenação com time de Seguros**: Seguros terá permissões específicas que precisam ser coordenadas
- **Estruturas legadas problemáticas**: Grupos de email de time dando permissão automática ao invés de grupos específicos de sec backoffice
### Orientações Técnicas
- **Segurança**: Permissões de interface não garantem segurança - sempre configurar permissões também no API client/BFF
- **Granularidade recomendada**: Permissionamento baseado em contextos (ex: visualizar dados pessoais, visualizar dados de veículo), não por campo individual
- **Estrutura de roles**: Uma role pode ter vários grupos de email, mas idealmente devem ser grupos sec backoffice gerenciados por IAM
- **Permissões compartilhadas**: Mesma permissão pode estar em múltiplas roles diferentes (ex: pesquisar CPF em seguros e auto)

## Transcrição

Deixa eu aproveitar o tempo aqui.
Então, o que acontece, tá? Dentro do Microsoft, o controle de permissão já existe, então vocês não tem que criar permissão nisso. O que precisa ser feito aqui é mapear permissões do módulo, né? Porque isso é um trabalho ponto amigo. Aquela vez que eu queria um módulo, eu precisava criar rolo, eu precisava criar permissão, né?
Então, isso tem que ser configurável, tá? O que que a gente tem aqui, tá? Dentro de authorization, tá? A gente tem alguns componentes aqui que podem ser utilizados. Para a interface, onde eu só quero, por exemplo, às vezes esconder um elemento ou desativar um elemento de acordo com a permissão do usuário, a gente tem esses...
elementos aqui disponíveis, tá? O autorização de contas já é carregado automaticamente, tá? Então, vocês não precisam se preocupar. Mas... Existe esse componente aqui, Permission Guard, que é basicamente, imagina que vocês têm um botão. E vocês querem envolver esse botão dentro de uma permissão, ou seja, ele só vai mostrar se esse componente, se o usuário tiver a permissão XPT1.
Então, vocês podem usar esse componente a nível de interface e vocês podem utilizar É que eu não autorizei isso aqui, mas deveria estar no arquivo separado, tá? Existe uma função aqui, UsePermission, tá? que vocês conseguem carregar para verificar a permissão para alguma coisa. Vamos supor que aquele componente ali não resolveu. Vocês precisam, por exemplo,
traz uma lista de opções que o usuário vai renderizar. Muito útil para a água, porque base a água é só uma lista. Então você precisa renderizar elas por... é baseado no loop, né, e não no html, né. E aí você pode usar esse usePermission, tá, para carregar as permissões do usuário.
Que aí vocês podem estar utilizando, tá? Esse use... use... Ah, minto, desculpa. Não, aí usa permiso, tá? Esse resta é permiso, tá? Então aqui vocês vão passar a lista de permissões, tá? E ele vai retornar um clue falso aqui, se a pessoa tem permissão ou não, tá? Vou trazer uns exemplos pra vocês desse... daqui. Tá? Vou pegar lá em perto.
Parece só eu aqui embaixo que tenho estruturado aqui.
Se quiserem, podem me interromper, tá gente?
Tranquilo. Eu acho que eu tenho um exemplo...
Um exemplo bom aqui, nessa parte.
Esse aqui é uma estrutura muito similar ao que vocês têm ali de correção de abas, só que aqui é abas de peça. Então eu tenho as abas. E eu tenho qual que é a permissão que a pessoa deveria ter para carregar essa água, tá? O que eu faço aqui para gerenciar isso?
Tá... aqui... Não me lembrava...
Cadê o Moped?
Águas, listas...
A linha 220. 220? Show Tab. Ah, acho que talvez... Não, esse aqui é o que mostra a... Seu Marco... Peraí, talvez sim, peraí. Ahn... não.
Oxe, acho que alguém removeu as permissões desse aqui, tá mostrando pra todo mundo. Opa!
É... Tá, tem um problema aqui. Alguém tá mostrando essa lixa pra todo mundo aqui, não deveria. Alguma alteração rolou aqui, tá? Mas eu teria o hash permission ali, tá? Deixa eu ver...
Aqui tem um exemplo do permissão, tá vendo? Permissão de entrada aqui, né? Então, você passa qualquer lista de permissão. Pode ter mais de uma, tá? Então, se a pessoa tiver qualquer uma das duas permissões, mostra para o usuário, tá? E aí, se a pessoa tiver permissão, renderiza esse componente e se não, não renderiza o componente, tá?
é bem simples aqui, deixa eu ver as permissões, ah aqui, tem um exemplo aí de uma permissão customizada, tá? Então, por exemplo, as pessoas elas podem editar uma permissão, elas podem editar um contato que não serve do tipo account. Então, quando se for do tipo account, o botão de editar fica desativado, né? E aí a gente quer controlar essa permissão de uma outra forma e não com aquele componente de Permission Guard, né?
Então, eu carrego as permissões, né, e outro permission, uso o rest permission aqui, ou seja, se o usuário tiver essa permissão, né, verifica no grupo de permissão que a pessoa carregou ali, tá? Então, aí você pode customizar aqui, né, uma permissão de interface especificamente para aquele cliente. Esse permissions são as permissões do usuário.
Isso, já carrega as permissões do usuário automaticamente, no contexto, tá? Depois eu explico pra vocês como é que caem as suas permissões.
Dúvidas até aqui? Sim. Tranquilo. Tá? Boa. Bom, isso aqui controla a permissão de interface, o que não garante segurança, tá? É apenas para gerenciar visualmente mesmo, tá? O ideal é que você gerencie as permissões aqui no API client, tá? Aqui, né, quando você define a rota, você já define qual que é a permissão que a pessoa carrega. Ou seja, mesmo que a pessoa bater no ediponte do BFF diretamente, ela não tem permissão para fazer aquela operação.
Então, para cada rota lá da Law Application e tudo mais, a gente deveria ter um controle de permissionamento para cada rota desse aqui. E aí atribuir uma permissão para cada pessoa, para cada ação. Aqui não tem um segredo, basicamente é só cadastrar a permissão aqui, que automaticamente o próprio BFF já sabe gerenciar essa permissão e rejeitar.
Não tem que fazer nada a mais além disso, tá?
E aí vocês vão precisar também cadastrar as constantes das permissões aqui, tá? Essas constantes, elas estão aqui dentro de authorization, tem uma config e tem esse índex aqui. Então, aqui vocês tem a lista de todas as permissões, tá vendo? Então, vocês vão cadastrar aqui a permissão para visualizar decisões assistidas, permissão para aprovar decisões assistidas, permissão para rejeitar. Não sei se vai tanto no granular assim, mas vocês têm que descobrir isso com o time. Permissão para deletar permissões assistidas, coisas assim.
Então, vocês vão ter permissões para cada uma dessas aí, e vão atribuir dentro dos locais do back-office que vocês vão precisar. Então aqui vocês precisam cadastrar essas permissões também, tá? Agora, onde que vocês configuram isso, tá? Vocês vão configurar isso no serviço que se chama Autoriza-se.
Tem roupa, aí tem uma página aqui, Backoffice Platform, tá? E basicamente vocês vão editar dois arquivos aqui, tá? Permission e Roles. Permission, tá? É uma lista, tudo que estava naquelas constantes lá, né, eu tenho um deparo aqui. Ou seja, o nome daqui, né, é o mesmo valor da constante lá.
Então, basicamente, aqui está agrupado, o pessoal agrupou permissões de consignado, permissões de alto fim, e assim por diante, e aí vocês vão criar todas as permissões que vocês acharem necessárias aqui. Tá? Então, ok, elas estão todas as permissões. Agora eu preciso associar essas permissões a um grupo de usuários.
como é que isso é feito? Isso aqui é feito aqui em Holmes, deixa eu pegar uma mais simples aqui que essa é tão grande e complexa. Ah, tem um monte aqui. Isso aqui é uma roles, tá? Então vocês vão cadastrar um grupo desse aqui pra cada pra cada tipo de roles de pessoa. Então vamos supor o seguinte eu vou ter um time lá que se chama Sec Back Office Auto Act Comercial
E aí beleza, autoexpo comercial, arroba acreditas. O que o autoexpo comercial pode fazer? Ele pode visualizar a pança, ele pode pesquisar, ele pode visualizar notas, ele pode visualizar dados do veículo e tal. Eu vou ter uma lista aqui de tudo que quem está nesse grupo aqui pode fazer. Então aí vocês vão criar roles para cada tipo de perfil.
Você vai criar, por exemplo, um sec, back-office, autoact e formalização. O que o time de formalização pode fazer? O time de formalização pode pesquisar cliente por CPF, ele pode aprovar ou rejeitar uma tarefa, pode visualizar notas privativas. pode visualizar análises, críticas de políticas, né? Então aí vocês vão especificar aqui tudo o que ele pode fazer. Tá? E aí aqui tá...
O grupo de permissão aqui pode ter várias coisas que não necessariamente é só sobre aquele grupo, tá? Eu posso ter permissão aqui de person, essa pessoa também pode editar person, essa pessoa também pode visualizar person, por exemplo. Quais são as permissões desse tipo de usuário, não só necessariamente as permissões do módulo.
Esse grupo, no caso, a gente vai ter que solicitar a criação dele ou ele já vai chegar para a gente pronto com os usuários já dentro dele? Não, vocês vão ter que pedir para criar, tá? Para o time de IAEI, né? Isso, vão pedir para o time de IAEI, né, o formulário de acesso. E aí vocês vão falar, ah, eu quero criar um grupo de permissão para o back-office.
E eles vão pedir uma sugestão de nome, vocês vão explicar o contexto, né? Olha, quem é que as pessoas que estão nesse grupo... Não precisa só falar quem que tá nesse grupo, tá? Mas... O que que os usuários que estão em seguro poupou de fazer? Ah, os usuários em seguro poupou de editar, visualizar. Eles vão perguntar algumas coisas, né? Quem que é a pessoa que vai aprovar?
inserir novas pessoas nesse grupo. Certo. Então, eu vou perguntar a Nália. Provavelmente não é esse dito. Provavelmente deveria ser um item de formalização que aprove quem? libera acesso para formalização, e não se usa, por exemplo. Então, a gente vai ter que ficar aqui, que é o auder, né, desse grupo. Então, esse grupo, ele vai criar vazio, basicamente, tá? Se vocês tiverem uma lista das pessoas, vocês já podem passar para o time de IME, né, ele já cria...
cria o grupo com várias pessoas já, para evitar que cada uma, às vezes, abra um ticket individualmente e gere o processo. Mas se já tiver um grupo de pessoas, tá? já pode mandar na Criação Geal, eu queria que criassem esse grupo de permissão, né? E eu quero que já insirem essas pessoas aqui, e quem vai aprovar novas pessoas vai ser o fulano lá.
É isso aí, gente.
Roles não é um grupo, né? Uma role pode ter vários grupos de e-mail. Isso, pode ter vários grupos de e-mail aqui, tá? No final deveria ter uma só, mas a gente deixou flexível porque a gente tem alguns casos... Principalmente, cara, quando é... deixa eu pegar um... Por exemplo, aqui, tá? Esse aqui é o meu ambiente de stage. Eu quero equilibrar pra todo mundo que tá em prol da tecnologia.
e eu quero que lhe pede para todo mundo que está aqui, ou seja, qualquer pessoa que está lhe pedindo esse grupo vai ter todas essas permissões. Então eu posso colocar quantos grupos eu quero, tá? No geral, eu só deveria ter aqui grupos de sec e becosse, eu não deveria ter grupo de time.
Aqui tem isso porque é stage, então é mais fácil, então imagina só que cada dev tiver que pedir acesso ao ambiente stage, gera bastante problema, né? Então a gente liberou, tá? Mas no geral, isso aqui não pode, tá? Esse aqui, ó, um time fraude e risco, sabe? Então, todo mundo que está nesse grupo automaticamente tem todas as expressões, formalização e benefício.
sabe? Isso é ruim por quê? Porque isso aqui é um e-mail de time. Então, quando a pessoa entra para o time, automaticamente ganha permissão. Não é porque ela faz parte do time... que ela deveria ter permissão. São duas coisas separadas, uma coisa é fazer parte do time, outra coisa é ter permissão. Então por isso que é sempre bom pedir para a IAE me criar...
os inimigos de setback office, com o nome da área, do grupo em cima, pra eles poderem gerenciar lá, tá? Uhum. Daí... Idealmente, se alguém precisasse dessas permissões, é porque ele deveria estar nesse grupo Sector Coffees e Person Sim, porque ele vai ter que abrir um chip para ir aí e para entrar, tá?
Esse daqui é diferente, eu não preciso passar por IAEM para poder adicionar uma pessoa, a liderança do time pode falar lá para... Gente, insere a Nayanara aqui no grupo aqui pra ela receber os invites automaticamente da nossa reunião de hoje. A Inés que ela recebeu o...
Os invites, ela também ganhou permissão para o back-office para a área restrita que não deveria, tá? Ou um processo automatizado de people. Então, a pessoa acabou de ser contratada e automaticamente tem um processo que insere a pessoa... no grupo do time, tá? Então, é ruim esse processo, tá? Isso aqui são estruturas legadas que não deveriam ser repetidas. Certo.
Eu acho que é isso, gente. O trabalho de vocês vai estar muito mais em mapear as permissões, tá? Qual é o nível de granularidade que vocês vão querer ter? A visualização da LAB, é muito granular, mas talvez é visualizar dados pessoais, visualizar dados de veículo, visualizar análise, ou seja, cada aba daquela eu tenho um conjunto de permissões diferentes.
E aí isso tem que ser coordenado muito bem, por exemplo, com seguros também, que seguros também vão ter que ter algumas permissões, talvez exclusivamente deles ali. Então, o trabalho de vocês está muito centrado nesse aqui, tá? Tá. Pensando, por exemplo, teria um grupo de seguros e um grupo de auto.
Mas daí as permissões, sei lá, visualizar um campo A, eu quero que os dois se visualizem e coloco nos dois. É a mesma permissão que a gente coloca. Isso, a mesma permissão, mas aí aquela permissão está em duas roles diferentes, né? Eu tenho uma role de grupo e uma role de auto-act, né? Tá, que significa dois grupos diferentes e meia, tá. Mas eles podem usar a mesma permissão, tá? Como, por exemplo...
Eu posso ter uma permissão que é pesquisar cliente para o CPF, claro, eu posso botar tanto em seguros quanto em autoex, mas eu não quero que o time de consignado consiga fazer isso. Tá. Foi um bom exemplo, né? Ele pode ser sapato. Sim.
Mas aí, no caso, quem decide esse permissionamento é o time de produto ou são o pessoal que vai utilizar a ferramenta? Como assim? Por exemplo, a nossa equipe que vai decidir quem vai acessar o quê ou é o time de comercial que já sabe quem precisa fazer o quê? Por exemplo, editar uma proposta. Acho que nem todo mundo pode editar uma proposta.
mas a gente aqui talvez enxergue que o todo analista consiga então essa divergência de divisão a gente vai aplicar o que serve para quem vai usar para os analistas Ou, a princípio, o que a nossa equipe achar que é o correto, que talvez não seja? Acho que vai ter que rolar um meio-termo, tá? Quem tem que fazer o papel é o...
produto, tá? Então o produto vai ter que acionar, por exemplo, o time de formalização para verificar qual é o nível de granularidade de condição que eles têm que ter, ele vai falar com o time de comercial para ver qual é o nível de... de permissão de que podem né tipo será que todo mundo comercial deveria ter as mesmas permissões né ou será que deveria ter permissões diferentes por pessoas né então não sei o túnel vai ter que mapear esses pontos aí tá então
os times de comercial de familiarização vão falar uma coisa, o túnel ele vai ter que ter o segmento de saber, não, beleza, mas eu acho, eu não concordo muito com esse ponto aqui, deixa eu consultar o time de AIM, o time de AIM pode ajudar com esse ponto de informação também.
Cara, olha só, eu acho que a gente não deveria liberar dados pessoais, né. é para todo mundo comercial, faz sentido, o time de A&M pode falar, faz sentido, ou seja, a permissão final é do time de A&M. Certo. Beleza. Como acho que é o comercial pode falar alguma coisa, então o comercial ele vai estar propondo ali as estruturas, mas o time de A&M que pode definir a proposta final, tá?
Beleza, entendi. Não precisa consultar o time de A&M, tá? Se o TUD chegar num acordo, por exemplo, com comercial e formalização, gente... Segue aí. A ideia não é gerar muita burocracia, porque senão a gente fica nesse louco por um bom tempo aqui e não sai do lugar. Então a gente pode ir aprimorando com o tempo, tá? O que eu recomendo que não faz sentido. Permissionamento baseado em câmbio.
É importante eu ter o permissionamento baseado em contextos, ou seja, vamos supor, eu tenho todos os dados de uma pessoa, tá? Todo mundo pode ver dados de contato? Então, talvez não seja. Então eu posso criar uma permissão, visualizar dados de contato da pessoa, visualizar endereço e visualizar dados pessoais.
Mas eu nunca voltei assim, a pessoa pode visualizar o CPF? Putz, é granular demais. Então isso a gente não deveria fazer, tá? Isso não deveria fazer e... E nem o time de Aímar estava recomendando muito, porque senão, cara, a gente vai querer uma pilha de permissão por campo, né?
Beleza, então a gente tem que separar bem direitinho o contexto do que está sendo feito para deixar bem segmentado, né? Isso, é para deixar bem segmentado, para não ser aberto demais e também para não ser rescritivo demais com tanto detalhezinho. Imagina se gerenciar campo a campo?
Gente, vai virar uma lista gigante e ninguém vai gerenciar isso. Beleza.
Acho que soltou todas as dúvidas, era isso que eu... Boa, eu vou mandar o spread link aqui pra vocês, né, do Google Office e do... o desmapeamento, eu mando lá na thread pra vocês terem uma referência, tá? Beleza, valeu. Beleza. Fechou. Valeu, gente. Obrigadão, Aurélio. Até mais.

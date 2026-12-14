---
title: Incidente de Segurança - Vazamento de Dados ‣
date: 2026-06-06
datetime_madrid: "2026-06-06 23:01"
datetime_brt: "2026-06-06 18:01"
source: notion-meeting-notes
notion_page_id: 377ed3be185b80d3a2b7e6ddb5849782
notion_url: "https://app.notion.com/p/377ed3be185b80d3a2b7e6ddb5849782"
series: Avulsa
type: Incidente
language: PT
topics: [InfoSec, Consignado, Arquitetura]
people: []
has_summary: true
has_transcript: true
transcript_words: 1679
raw: _raw/reunioes/2026-06-06_incidente-de-seguranca-vazamento-de-dados/notion-b5849782.md
raw_id: reu-2026-06-06-incidente-de-seguranca-vazamento-de-dado-2
---

# Incidente de Segurança - Vazamento de Dados ‣

## Resumo

### Tarefas
- [ ] Avisar Sérgio Rômulo sobre o incidente
- [ ] Participar da reunião com Sérgio (15 minutos após esta conversa)
- [ ] Investigar volume de dados extraídos do endpoint PayrollBFF
- [ ] Fazer força-tarefa para identificar casos similares de vulnerabilidade nas APIs
- [ ] Notificar BACIN sobre o incidente
- [ ] Analisar no Kong quais aplicações aceitam múltiplos tipos de tokens de clientes
- [ ] Revisar completamente as validações do GraphQL
- [ ] Separar endpoints para diferentes tipos de acesso (vai exigir quebra de APIs)
### Progresso
- **Identificação do incidente**: Empresa de inteligência de ameaça (AXUR) identificou post em fórum da Deep Web oferecendo base de dados da Creditas
- **Dados vazados confirmados**: 10 mil contratos como amostra (nome, CPF, valor do contrato, valor devido, data do contrato)
- **Exposição real**: Endpoint paginado mostra mais de 1 milhão de contratos de todos os produtos
- **Origem do vazamento**: Endpoint de `loan-passage-loans` (consignado-legado) que aceita requisições sem filtro e retorna toda a base
- **Período de exploração**: Chamadas começaram em 30 de maio, vulnerabilidade já foi fechada
- **Acessos suspeitos**: Tráfego fora do padrão originado da Suíça
- **Contato com atacante**: AXUR conseguiu contato, atacante quer dinheiro pela base
- **Segunda vulnerabilidade identificada**: Endpoint GraphQL de agendamento de salário (PayrollBFF) autenticado mas aceita qualquer CPF como input e retorna dados de qualquer cliente
### Bloqueios
- **Negociação com atacante**: Não há garantia de que ele não venderá para outros compradores mesmo após pagamento
- **Impacto em cascata**: Correção das vulnerabilidades vai exigir quebra de APIs e separação de endpoints, afetando MOBO BFF, BackOffice e outras aplicações
- **Arquitetura de autorização**: Múltiplos account types permitidos nas APIs criam exposição generalizada - problema reportado há tempo mas nunca priorizado
- **GraphQL abandonado**: Validações do GraphQL estão super abandonadas, não há certeza do que está sendo exposto
- **Escopo do vazamento**: Com os IDs extraídos do loan-passage-loans, atacante pode acessar outros endpoints e coletar muito mais dados
- **MOBO é o mais crítico**: Problema de associar usuário autenticado com requisições relacionadas aos dados, qualquer token acessa qualquer dado do cliente
- **Vulnerabilidades tipo IDOR**: Problema clássico quando endpoints aceitam CPF (que pode ser obtido em qualquer lugar) ao invés de usar apenas o token

## Transcrição

Só pra não fazer barulho, porque senão vai acordar a Sofia. De boa.
Fala alguma coisa? Oi! Ah, tá certo. Você me escuta bem? Sim, escuto. Um pouco abafado, mas dá pra entender. Ah, tá. Beleza. E aí? O que rolou? Então, coisa boa. Resumo da história, a gente recebeu uma empresa que faz inteligência de ameaça para a gente. Eles identificaram um post em um fórum
da Cueb, oferecendo uma base de acreditas. Aí o cara falava que tinha explorado vulnerabilidade, etc, e tinha... um sample com dados supostamente reais. Avisaram a gente, a gente começou a investigar, e aí os dados são reais a princípio, dados de 10 mil contratos.
do tipo nome, cpf, etc, mas também o valor do contrato, quanto que a pessoa está devendo, data do contrato, esse tipo de coisa E aí olhando nas métricas, tentando encontrar por onde que poderia ter sido o vazamento. teve acesso bastante fora do padrão, a partir de empresas da Suíça, para pensilônios.
e para um API também do consignado, mas falo disso depois, consignado-legado, batendo em loan-passage-loans. Aí, olhando melhor, esse Endpoint, que é um Endpoint provavelmente usado só internamente, ele também estava aceitando request de consulta, aliás, de account.
Ele tem filtros opcionais por CPF, mas ele inclusive aceita sem filtro nenhum E ele retorna todos os donos da base Ele não é usado no MOBO? Então, eu estava suspeitando que sim. Mas olhando o tráfego, cara, não é compatível com isso não. Olhando e os erros que batem e tal, é realmente só consultante. Consultante e acesso interno.
E aí enfim, a gente tá tentando entrar em contato com o cara aí, no grupo lá que a Satti colocou, a gente tá... tá com galera da AXUR que conseguiram contato com ele, pra ver o que ele quer porque assim, uma coisa é corrigir a vulnerabilidade, beleza, corrigir é fácil
Mas, a princípio, ele quer dinheiro porque estava vendendo a base. Aí a gente não tem garantia de que ele não vai vender para outros compradores. Aí tem todo um processo de... Resposta ao incidente que precisa começar agora, notificar a BACIN, destículos. Nossa, pior que foda, porque são... Nossa, 10 mil concreto?
Isso é o que ele mandou de prova, mas na verdade o mesmo endpoint, ele inclusive é paginado em moço total no final, que é mais de 1 milhão de contratos de todos os produtos deve ter feito download de muita coisa As chamadas começaram dia 30 de maio, até fechei já, porque óbvio, não vou deixar a vendedoria aberta, mas hoje não teve chamada, porque o cara já extraiu tudo que tinha que extrair.
Sim. Ok. O que é que a gente vai fazer em próximos passos aí? Fábio comentou que vai ter uma reunião daqui a pouco, consegue? Sim, porque a gente falou só com o Farkano até agora, a gente tem que avisar o Sérgio Rômulo, aí o Farkano pediu para te envolver também.
Mas, enfim, fica mais como ouvinte mesmo. Além disso, tem também um caso consignado de... agendamento de salário, que é similar, tá, que recebe, só que lá no caso ele recebe um CPF, um Endpoint GraphQL, que é autenticado, mas ele recebe o CPF como input, e aí você passa qualquer CPF, ele te retorna dados de qualquer cliente.
Isso aí eu pedi pro Copilot corrigir, vou ver se ele consegue, e dá pra ver que teve bastante chamada nesse endpoint também o PayrollBFF. É isso aí, eu não parei para olhar ainda o que que teve de saída de informação lá Só que... porque também não estava incluso no sample que o cara mandou
que o cara mandou de sample era a coisa de Luana. Mas além disso, além desses dois casos, o Farcani pediu para fazer uma força-tarefa, enfim, para olhar outros casos similares que possam ter na nossa película. Cara, tem vários assim. É um negócio que eu estou reportando já faz algum tempo já, sabe. O quanto que a gente tem um monte de exposição nas nossas APIs aí, sabe, pelo account type.
Porque a gente permite uma bagunça lá de vários múltiplos acounts, né? É uma questão de, tipo, não era se vai ou vai ser, era quando. E assim, a gente nunca priorizou atacar isso aí, nem mesmo a Grafitella. A Grafitella tá bom. O MOBO do... O do Bethesda e do Mopo, cara, é um dos piores. Tá lá, exposto. Em qualquer token eu consigo acessar qualquer dado clínico.
Ou seja, o impacto é grande, e aí a gente também tem o BFF do lead form. que é o mesmo do MDO, do BackOffice. Também é a mesma coisa. Usa os mesmos elipóticos via GraphQL. Aí a gente vai bloquear, vai bloquear a B4 também, sabe, é um problema de cascata aí, já que...
Sei lá, força a tarefa aí, vai ser tenso. Vai. É, assim, eu já tenho meio que a resposta, mas eu tava tentando encontrar um jeito de não ter uma quebra. mas eu acho que não vai ter como não ter uma quebra nisso, tipo de exigir os endpoints de serem separados. Porque mesmo no desenho de autorização que eu estava fazendo, de permissionamento,
permitia um tempo, permitia explicar-se, sabe, permitia como lega-se, mas permitia, porque estava partindo da premissa que não ia querer quebrar as APIs, mas eu acho que a gente vai ter que ser mais agressivo depois dessa. Não, vai ter que ser, cara. Não tem como, porque a gente tá misturando ali, né? E aí, o que a gente tem que tomar cuidado é que o pessoal, eles vão querer duplicar a aplicação. Aí vão duplicar igualzinho, tá? Não vai servir de nada.
Mas assim, eu acho que o impacto, a linda forma de roaming é do menos, mas o MOBO é o mais crítico. Se a gente fechar ali...
É que ali não tem como fechar, na verdade. O problema dali é conseguir associar o usuário autenticado com todas as requisições relacionadas ao auge da informação. Mas você disse que ele recebe muito input como cpf, a invés de pegar o token? Cara, eu não lembro se ele recebe input via CPF, mas...
por exemplo, se o cara se envasou, pegou aí, essa base inteira do D-Longs, ele tem acesso ao D-Longs, ele tem ali dentro, provavelmente, o ID de Preston, o ID de Longs e vários outros ID de... Ah, sim. Com esses IDs aí, eles conseguem bater nos outros endpoints que estão correndo para o Moogle BFS e coletar muito mais outros dados. Ah, não precisa nem do Moogle BFS para isso, você consegue bater nas aplicações direto.
Esse person está fechado, né? Tem sim, ok. Ah, sei lá, não sei como é que a gente vai resolver isso aí não, mas vai ter que causar incidente interno. Sim.
É, ser um pouco mais agressivo nisso, né, caso tivesse sido um intermediate desse programa.
Tem como a gente fazer alguma análise no Pong ali do Tico para ver quais são as aplicações que estão aceitando múltiplos tipos de tokens, tokens de clientes.
Pelo menos para identificar elas, para identificar quais são as possibilidades, e aí depois a gente faz um centímetro de uma delas, para ver um a um, para saber o que é crítico, que beleza, essa descarta, essa encolhe, essa não descarta. Ok, a gente começa a fazer talvez uma análise nesse ponto, começar por aí, né?
Sim. Inclusive eu coloquei uma métrica não faz muito tempo no Kong pensando para fazer isso.
Então, a gente consegue, sim, por aplicação, a gente sabe quais tipos de usuários acessam elas na prática, pegando o tráfego.
Mas assim, é que tem dois casos, né, tem o caso da aplicação mista, né, que nesse caso de Luano, que é esse caso mais complexo que a gente tem que olhar no detalhe. E esse outro que você comentou, do Mopro BFF, que é o Sopassum AIG, ele é mais complexo porque possivelmente tem que remodelar a API para resolver, enfim, colocar restrições a mais.
É um caso clássico, chamam de bola o IDOR, essas vulnerabilidades. Quando é com o ID ainda é menos crítico, o problema é o CPF. Porque CPF você pega em qualquer lugar. É, então, o problema é que no Mobile eu não tenho certeza de todos os casos a gente bate com a gente, tá? Mas, assim, com toda certeza deve ter algum ponto que expõe CPF, sabe?
Porque se é GraphQL, dependendo do que está lá, eu faço o que eu quiser. Sim. E as notificações do GraphQL estão super... abandonadas, né. Então, a gente não tem certeza do que tá sendo exposto por ali, não tem que pegar elas e revisar completamente. Isso se não descontinuar mesmo. Não, descontinuar com toda certeza. Eu já avisei a todos os funcionários. Todo o time de funcionários. A gente não vai aprovar em nenhuma aplicação de gráfico QL.
Tanto é que eu uso a grafica do servidor do BFF com as aplicações internas E aí expõe a endpoint, mas você não vai usar a GraphQL diretamente para um cliente. Porque, assim, não que limita, não que vai resolver o problema. O ponto é que o endpoint pelo menos garante que vai expor 3 dados Enquanto o GraphQL eu posso fazer uma... enriquecer os dados
É, mas eu digo, uma coisa é parar de desenvolver, outra coisa é descontinuar o que já existe. e aí é mais complicado.
Beleza, já que eu já ensinei que eu vou por onde começar, veja se tem alguma dúvida aqui...
Eu sabia que era de noite aí, cara, não sabia que o... O Ricardo ia pedir pra te envolver. Que hora que foi? Não, foi de tarde. Três da tarde aqui do Brasil. Já era oito da noite aí. Ah...
Mas boa, daqui 15 minutinhos tá a reunião lá com o Sérgio. Tá, beleza. De qualquer forma, eu vou também pro Brasil. Amanhã eu pego o voo 8 da noite aqui. Beleza. Beleza, então. Vai ser divertido. Valeu. Valeu pessoal!

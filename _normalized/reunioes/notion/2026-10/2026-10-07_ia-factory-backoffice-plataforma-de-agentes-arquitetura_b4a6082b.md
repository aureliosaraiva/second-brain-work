---
title: <IA Factory Backoffice> Plataforma de Agentes - Arquitetura
date: 2026-10-07
datetime_madrid: "2026-10-07 20:34"
datetime_brt: "2026-10-07 15:34"
source: notion-meeting-notes
notion_page_id: 3f2ed3be185b8115b2eed14eb4a6082b
notion_url: "https://app.notion.com/p/3f2ed3be185b8115b2eed14eb4a6082b"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4697
raw: _raw/reunioes/2026-10-07_ia-factory-backoffice-plataforma-de-agentes-arquitetura/notion-b4a6082b.md
raw_id: reu-2026-10-07-ia-factory-backoffice-plataforma-de-agen
---

# <IA Factory Backoffice> Plataforma de Agentes - Arquitetura

## Resumo

### Tarefas
- [ ] Reavaliar o que será construído considerando integração com a solução de Decision Engine que Edu está desenvolvendo
- [ ] Alinhar com Edu na semana de 13 de outubro sobre detalhes do Decision Engine, contratos de entrada e saída
- [ ] Pensar em um novo nome para o projeto que reflita sua natureza de serviço de decisão (não back-office)
- [ ] Reconstruir a aplicação em TypeScript ao invés de Kotlin para melhor suporte ao LangGraph
- [ ] Reaproveitar o agente de comprovante de endereço existente no LangFlow
- [ ] Estruturar a aplicação para suportar LangGraph em futuros agentes
### Progresso
- **Solução atual de AutoFin está funcional**: Atingindo aproximadamente 60% de análise sem intervenção humana
- **Arquitetura proposta para expansão**: Foi apresentada uma nova arquitetura com SQS por produto, workers específicos por BU, e comunicação com LangFlow/LiteLLM
- **Agente de comprovante de residência**: Já desenvolvido e funcional com validações de metadados, índice de confiança, e integração com S3
- **Serviço Back Office Core**: Atua como MCP server e camada entre a aplicação e AutoFin, orquestrado via N8N
### Bloqueios
- **Conceito incorreto**: O serviço não deve ser tratado como "tarefa de back-office" mas sim como um **motor de decisão baseado em IA**
- **Sobreposição com Decision Engine**: A solução proposta está se chocando com o trabalho do Edu no Decision Engine, que é um hub de decisão que substituirá o Crivo
- **Acoplamento com AutoFin**: O serviço atual está muito acoplado ao caso de uso de AutoFin, dificultando expansão para outras BUs como AutoEquity
- **Responsabilidade organizacional**: Este tipo de decisão de risco deveria estar sob responsabilidade do time de risco, não do time de back-office
- **Integração necessária**: Precisa se conectar com Decision Engine usando os mesmos IDs de correlação e eventos, sem criar interfaces paralelas
- **Rastreabilidade**: Todos os resultados de decisão devem estar centralizados no Decision Engine para auditoria
- **Comunicação síncrona problemática**: A comunicação atual com LLM é síncrona, causando problemas de timeout com análises de documentos mais longas

## Transcrição

Podemos, podemos, beleza. Bom, eu posso começar a falar aqui, qualquer coisa, Malvath, se você quiser ir complementando algum ponto. Não tem problema.
Boa. Então Aurélio, tudo já é? Bom, só pra... a gente conversou um pouco, né, no Slack ali. Mas, para te passar um contexto melhor do que a gente está fazendo aqui, eu não sei se você se recorda, mas há uns, acho que uns quase 5 meses atrás, 4 meses, a gente teve um papo inicial também sobre...
a arquitetura do projeto que a gente estava construindo para automatizar o fluxo de autofim. Nessa época, a gente trocou ideia sobre alguns pontos, mas um dos pontos que você citou foi justamente... Como era um projeto inicial, que a gente tinha muita coisa ali a aprender ainda, não focar tanto em arquitetura, focar mais na parte, falando dos agentes ali em si, nas possibilidades que eles poderiam ter.
Um contexto, eu não sei se o pessoal passou um contexto assim do time como um todo pra você, mas a gente já em autofim já tem uma solução, que hoje a gente tá em média de 60% ali de... de análise sem intervenção humana. O fluxo de autofim, que foi o primeiro que a gente atacou, ele passava muito por reanálise, etc., ia e voltava para o consultor.
Hoje a gente faz isso através de A, capturando um lead um momento antes dele ir para o Cazorro. Até na aplicação que você construiu ali do CRM Bridge, a gente lida com os stats da Lua ali. para, enfim, seguir com a nossa decisão. Então, a gente tem essa solução, né, que a gente construiu para a Autofin. Ela tem, basicamente, uma camada nossa, que é esse serviço de Aback Office Core.
que ele, dentre as responsabilidades dele, ele atua como MCP server ali, disponibilizando ferramentas de MCP para os agentes de ar. Ele atua também como uma camada entre a gente e Autofim, então depois que a gente passa pelas decisões ali, a gente toma uma ação, seja aprovar, transbordar, recusar origem, etc.
E ele é orquestrado através de um low-code ali que é o N8n, que é a solução que optaram por seguir no começo do projeto. Então, esse é o que a gente tem hoje, né, certo? O que a gente tem hoje é um serviço que funciona, que é funcional e atende o caso do case de autofim.
Só que agora que a gente quer expandir, passar, olhar para outras BUs, a gente se deparou ali quando começou os refinamentos com um cenário que na opinião da maior parte do time... a gente tem um cenário muito acoplado, esse serviço está muito acoplado com o case de autofim. Então, algumas regras que deveriam estar em autofim estão aqui, algumas coisas que pelo prazo, pelo tempo...
Poderia ter sido feito de uma forma mais desacoplada, com um olhar diferente, foi feito aqui. Então o escopo dele, o domínio de dados dele está tudo muito associado com a estrutura de autofim. Agora que a gente tem que começar a olhar para outras BUs, e a próxima que a gente vai olhar é a AutoEquity, a gente estava discutindo ali uma arquitetura que pudesse atender no caso.
Tanto a BU de Auto Equity, quanto outras BUs também, que a gente no futuro ali pode colocar. E aí, eu fiz uma paginazinha aqui de documentação, claro que ela tá em progresso ainda, porque muita coisa a gente tá discutindo, o Malvar tá me ajudando bastante.
a levantar alguns pontos, que é basicamente um pouco do que a gente pensou na estrutura aqui desse novo serviço. Eu vou colocar um desenho bem simples que eu fiz só para falar um pouco que eu acho que fica mais simples de mostrar por aqui. Bom, a diferença para esse novo serviço em específico que a gente pensou, que até você perguntou se a BackOffice é Agents etc, qual o escopo dele.
O escopo dele a gente pensou basicamente como sendo uma camada ali que vai atuar entre a BU, entre, no caso, a gente administrar toda a lógica de... é tanto comunicação com plataforma para obter as informações ali daquele fluxo, por exemplo, vamos supor o primeiro case, né? É uma coisa que a gente já faz em autofim, que a gente evoluiu bem legal, é, por exemplo, um agente que valida um comprovante de residência.
Esse agente que varia do comprovante de residência, ele faz algumas coisas como ele dá um resultado ali, ele dá um índice de confiança, ele checa metadados dos documentos, enfim. funcionamento interno dele. Hoje, se a gente tentasse plugar a AutoEquipage com a gente que a gente tem em AutoFin, a gente não conseguiria porque a gente fez as coisas meio que amarradas.
Qual era a nossa... a provocação e a ideia aqui, né? A gente tem uma estrutura, que seria esse serviço, aonde a BU pode solicitar ali, através de uma API, uma execução de um fluxo, não necessariamente um agente, mas eu vou chamar aqui de fluxo, aonde eu vou ter um SQS interno para enfilerar isso daqui e um SQS por produto, ou seja, a BU de AutoEquity nesse exemplo ela teria um SQS próprio.
Aonde a gente teria também, dado que a gente tem o SQS por produto, a gente teria configurado um kind worker também para o BU, então a gente teria configurações de infraestrutura específicas para a BU. Então, alto-echoed que tem um volume muito maior, teria uma configuração de infraestrutura muito maior também, com queda para justamente na fila SQS, a partir do lag, poder escalar, enfim, lidar com isso.
Aí, daqui em diante, seria a gente se conectando com os agentes de LLM, de A-Platform, hoje a gente faz as chamadas ali com os nossos agentes através do Langflow, que no final vai lá pelo Lite LLM, etc. A gente tá em papos ali, em paralelos ali pra verificar se teria possibilidade, porque hoje essa comunicação aqui ela é cíncona, né? Um case que a gente notou...
que foi de certa forma um pouco problemático ali em alto fim é que essa comunicação síncrona para o nosso tipo de agente ela geralmente é um pouco problemática. Não sempre porque como nossos agentes lidam com documentos, lêem documentos e eles podem fazer algumas ações que são um pouco mais demoradas.
A gente vai esbarrar em algumas questões de timeout, etc, que são contornáveis, mas a natureza dessa comunicação aqui entre a nossa camada e o LightLLM, eu vejo que idealmente era para ser assíncrona, mas e a plataforma está trabalhando nisso agora. Então isso daqui seria meio que um como seria, um como é, mas não como gostaria de ser no momento, né? Então beleza, a gente tem a nossa camada que vai escalar por produto, como eu disse, vai se comunicar com o Langflow e com plataforma.
E aí, vamos supor, me chamaram, a gente enfileirou, o Worker foi lá e escutou, fez a lógica de chamar o LLM com as regras dos prompts definidas, etc, com esse retorno ele vai postar em um tópico. não um retorno completo, né? Então, um retorno completo, até por quê? Um ponto que o Malvar trouxe que realmente era verdade, né? Se a gente tenta colocar todo o retorno de toda a gente aqui
Isso ia ser bem ruim pra manutenção a nível de esquema, na esquema do Kafka ali, a gente teria que ter algo bem genérico aqui que não seria o ideal pra evolução e etc. Então, a gente posta aqui só informações básicas em relação àquela análise, porque os agentes, no geral, eles vão trabalhar com resultados, né? Então, o resultado vai ser entre...
algo similar ali ao que existe em 10, por exemplo, entre aprovado, negado, rejeitado, gaysoni, enfim, algo desse tipo, e aí ele devolve essa resposta, o laudo que ele tá chamando aqui nesse exemplo. Esse laudo também vai ser consultável através de uma interface RASH aqui disponível para o produto. Então, quando for no começo do fluxo, quando a BU solicitar...
uma execução, a gente vai devolver um edit de correlação e esse edit de correlação ele vai poder ser utilizado posteriormente para consultar ali aquele laudo. tá até agora você tem alguma dúvida alguma coisa não falei bastante já
Eu queria...
que acontece, tá? Essas decisões aqui nada mais é do que uma decisão assistida, sabe? É uma análise dentro de uma application, ou seja, tem uma análise lá. Ou seja, em vez de eu ter uma pessoa fazendo, eu vou ter uma pessoa, um agente, tá? E aí tem alguns conflitos aqui que a gente chama tudo de back office, ou seja...
Isso não é uma tarefa de back-office, tá? Essa questão de analisar o documento de endereço não é uma tarefa de back-office. É uma tarefa de back-office se eu tenho um mano fazendo numa interface. Se ele tá automatizado, não é um back-office, sabe? Ele é apenas um fluxo de, tipo, uma automação de decisão.
Então, essas coisas, é importante a gente estar muito bem alinhado, porque quando a gente chama de pornepo e a back-office agent, você sabe? Para fazer análise de decisão de endereço, análise de decisão de um documento ser válido ou não, nada mais é do que eu estou falando de um hub de decisões aqui.
sabe? Isso influencia o design da arquitetura e influencia como a gente lida com a arquitetura, né? E aí isso também se conecta, por exemplo, com... aí a gente tem que ver como que se conecta isso com a application, né? Com as estruturas, né? que vai e volta aí delegar a responsabilidade tipo o agente não conseguiu resolver eu tenho que falar isso para o mano né e tudo mais né e aí
É mais nesse ponto, antes de a gente sair, às vezes, fazendo alguma coisa, talvez a gente tenha que dar espaço aqui, sabe? E a gente tentar reorganizar o conceito. O que que a gente tá chamando de tarefa de back-off de agente? Porque na minha visão não existe tarefa de back-off de agente. Entendi. Tá. É... Bom, aí eu concordo com você.
Talvez conceitualmente tenha ficado um pouco confuso em relação ao próprio, por exemplo, a natureza do nome do time, né, e a Factory Back-Office. Nasceu assim, no final ele nasceu pra matar a tarefa do Back-Office, né, que é, ou seja, de pessoas, né. Mas se eu for pensar um pouquinho mais pra frente, eu acho que a gente precisa dar um passo atrás e ver se será que eu estou usando as nomenclaturas corretas e os conceitos corretos também sobre o que eu estou fazendo, não estou replicando uma tarefa da operação.
Eu tô automatizando o processo, né? Justo. Assim, eu até brinquei um pouco ali com... até comentei isso com a Lari aqui do time que no case de alto fim, no caso, o que a gente fez foi a nossa aplicação, o Yabekof Secure, é um analista de formalização roubou, porque literalmente a gente mapeou o que o analista de formalização faz e a gente atuou como analista de formalização até chamando as próprias APIs do back-office
que ele chamaria para aprovar uma proposta, negar uma proposta, etc. Aqui a gente já tá indo justamente com essa abordagem diferente, aqui a gente não quer, no caso, a gente quer ter um olhar mais... visando plataforma ali e aí a gente não gostaria de após ali a esteira, a gente gostaria de reagir a esteira durante a análise ali que eu acho que foi um pouco do ponto que você colocou.
Então assim, a visão aqui que eu tenho dessa aplicação como um todo, e aí o ponto que você tocou do nome é válido, mas é basicamente isso, você ser uma camada ali, parte da decisão, certo? Você vai ser uma análise ali. No exemplo de AutoEco, eles vão chamar a gente, a gente vai...
entregar um Output, esse Output eles vão poder escolher se vão seguir ou não com ele, etc. No começo a gente vai colocar numa estrutura de Shadow Mode, etc. Mas é resumidamente isso, a gente vai ter... essa estrutura, que ela vai responder ali, ela vai ter essa lógica de persistir, de lidar com a inteligência dentro dos agentes e isso envolve tudo que o agente poderia escalar para ter, se ele vai ter uma RAG, se ele vai, enfim, como é que ele vai lidar com a memória, etc.
tudo isso vai ficar isolado ali e a gente vai disponibilizar esse retorno ali para a BU que optar por usar, né? saber ou tomar a decisão, sabe? Eu acho que faz parte dessa... desse componente tomar a decisão se é válido ou não válido, né? Ah, sim. Isso, isso sim. A gente vai devolver. Acho que tem que ir um pouco mais ali, sabe?
Essa decisão tem que estar distribuída e não distribuída para a BO, né? Não, perfeito, eu digo assim... Junto com a BO, né? O que que ela considera? Olha, eu tenho... 70% de probabilidade de endereço aqui, eu considero ela fácil não, mas assim, eu já dou o parecer que tá aprovado, né? Isso, eu quis dizer isso também, talvez eu tenha...
está só martelando o resultado.
E aí, tem outros pontos também, sabe? No final, a solução aqui, ela está se chocando com outras coisas que estão sendo feitas também.
Vocês falaram do Decision Engine, mas tem uma outra solução que a gente está olhando para ela ser um hub de decisão. Quem está tocando é o Edu, que é realmente um substituto do Crivo. Ele vai ter tanto regras determinísticas como regras de cunhar. Aí quando eu olho esse ponto aqui, no final do dia, é a mesma coisa, sabe? Eu tenho um input, que é só a informação de endereço.
eu tenho uma tomada de decisão e eu tenho um resultado, e isso passa tudo via...
A Bia vê a Decision Engine, na verdade é ir lá dentro e ele bifurca, por exemplo, se ele vai chamar o CRI você vai chamar o... A gente meio que especifica, sabe? A Engine do Decision Engine A gente tá falando do mesmo serviço
de decisão, que, tecnicamente, esse serviço aqui, se a gente não tivesse o time de back-office hoje de Affect, isso ficaria sobre a responsabilidade do time de risco. Ou seja, no final faz parte toda da plataforma de decision engine, então isso precisa estar muito bem conectado. Então eu acho que...
Isso nada mais é do que uma parte da solução que o Edu está fazendo lá, ele começou a parte de terminística, mas ele ia começar depois a parte de uso de I.A. para tomar decisão e para mim é só uma decisão a mais ali. E eu acho que talvez a gente deveria casar essas frentes aqui e não criar uma solução à parte, tá? E não só isso. O resultado das decisões sempre vão para o DC Giandini.
Também. Assim, sabe? Vocês estão comentando ali, por exemplo, que o serviço ele vai ter um posto para salvar as decisões e tudo mais, sabe? Só que, provavelmente, o resultado dessas decisões deveria estar na decisão dele, que é consultado por todas as políticas.
Usando a mesma chave de identificação, de políticas, para poder amarrar todo o processo. Então, eu acho que a gente precisa amarrar essa ponta aqui antes de a gente fazer um novo serviço. E ver se a gente não está replicando o que o time de decisão lá.
Porque pensa o seguinte, se eu não tivesse o time de afeto de back-office... Cara, esse serviço seria desculpa deles, e esse time não vai durar muito tempo, não querendo desmachar o time, tá, mas assim, é...
O contexto foi criado para a gente acelerar, mas depois ele dissolve e vai para o contexto que é a ONU nesse processo. E o contexto que é a ONU é... Por exemplo, se eu não tiver... Por que que eu tenho uma tarefa de back-office aqui? Porque eu não tenho a política do CRIVO. Se eu tivesse a política do CRIVO, eu não teria a tarefa de back-office manual.
Então, se eu estou automatizando uma tarefa de becos manual com uma regra de inteligência, isso é uma decisão de risco.
Quando a gente não tiver essas flexibilizações, a gente precisa atuar com agentes para fazer esse tipo de trabalho de análise documental, principalmente. Não, não, está certo, sabe, está certo. O Crivo acho que não vai resolver esse ponto para vocês, mas a questão é, eu só estou fazendo isso porque o Crivo não resolve, sabe?
Então, só que quem que é responsável pela decisão de risco de cada análise dessa aí? aquele time, sabe? Então, quem vai decidir se acurar as regras que vocês estão analisando para dizer se um documento é válido ou não, vem da onde? Vem daquele time. Eles que vão dizer para vocês se as regras que vocês estão aplicando são aceitas no time de fraude ou não.
Então, nada mais é do que eu tenho o Crivo, né, e eu tenho uma peça do outro lado aqui que é a LLM tomando uma decisão, já que o Crivo não consegue resolver outras coisas, então eu delego uma parte do fluxo para eles. Então acaba sendo do escopo de risco essa solução, né, e não necessariamente uma tarefa de back-office, né, que eu poderia usar ela para qualquer coisa, né.
Eu poderia botar aqui uma decisão aleatória de qual que é a propensão do cliente pagar a próxima parcela. Poderia ser uma decisão. Podia ser um fordador, sabe? Então, assim, dá pra estender pra mais coisas que além de matéria free back-office, né?
Isso, cara, deixa eu dar uma olhada aqui, quanto que o Edu volta, cara, em outubro? 13, segunda, terça. Era só o Edu que estava tocando essa iniciativa? Ou tem mais alguém que talvez... É, conteste.
Cara, ele seria a pessoa melhor pra toca, pra olhar, pra falar com isso.
sabe? Entendi. Ele volta, ele volta aí na... já na semana que vem já, tá?
E, cara, assim, dá pra puxar o papo com o time de ali, de risco, eu vejo certinho quem que tava mais próximo com ele nessa frente aqui, tá? Mas eu acho que assim, as coisas tem que conectar ali com o Decision Engineering também, tá? Porque, por exemplo, esse ID de identificação da decisão. Isso não é um ID que você vai criar novo. É o ID da decisão do Decision Engineering que vai criar um ID.
Ele é o único, né? Então, quando eu quero consultar uma decisão, eu vou consultar no lugar só. Independente se ela é crivo. ou outro local, porque ali é a fonte de auditoria, então se a gente tirasse o Crivo hoje, por mais que ele gere aquele relatório, a decisão do Crivo está no DCI Gendini.
sabe independente do do crivo
Gabriel Zaguetto.
E eu não sei se tu tem esse contexto também, mas eu não sei se isso estava mais ainda numa etapa de planejamento. Ou será algo que o Edu já estava olhando já em desenvolvimento, até pra às vezes dar uma olhada no repositório pra ver se o que a gente fez nos trade-offs ali em relação a se acoplar com o 10.
da forma como está hoje, não possíveis modificações que já foram feitas.
mas tava funcional tá inclusive a gente vai implementar ele todo em collection agora Entendi.
É esse serviço aí que eu te mandei, tá?
Isto aqui, né?
Como eu disse, ele tinha feito essa aqui, pode ser que seja um serviço paralelo. por decisão ali assim tá mas assim independente eu acho que algumas coisas que a gente precisa fechar aqui tá primeiro é não é um serviço de back office é um serviço de decisão tá e é independente né ou seja a causa do contexto né
que passar por decisão, como se fosse uma solução do CRIVO, ou seja, o laudo, todo relatório está dentro do decisão, com o mesmo tipo de ID, como se fosse uma decisão que o resultado pudesse ser consultado pelo CRIVO e vice-versa também, sabe? A gente pudesse consultar o resultado do CRIVU para enriquecer dados para a LLM e pensar nesse serviço como se fosse, cara...
Eu vou delegar isso aqui para o FimRisco depois, é, cara, é contexto de vocês isso, sabe? Como um motor de decisão baseado em LLM, né? Pode ser só parte, tá? Então, provavelmente, tá? Não tô dizendo que... descartando essa possibilidade aqui, tá? Mas, é... É só que...
Eu queria garantir que a gente estava colocando isso no contexto certo.
Sim, sim. Ficaria ali ainda.
Talvez não ficaria, por exemplo, hoje a gente usa o Crivo como interface para chegar até a Serasa. Pode ser que a gente contrate uma outra ferramenta para ser um hub, porque às vezes não vale a pena ficar se integrando com um monte de fornecedor. Mas ainda assim estaria por ali, porque o resultado do Serasa fica salvo dentro do decision engine. Então eu posso consultar essa informação. Então, independente de onde está sendo consultado, estaria centralizado ali ainda para a gente ter rastreadibilidade de tudo que está sendo consultado.
em tese, é responsável por tomada de decisão e coleta de dados externos. Não só externo, né? O interno também, para tomar decisão, né?
É, na verdade, é uma política LNM, é uma ferramenta de política.
E aí isso sempre fica bom, da hora que a gente tá dizendo isso aqui, porque no final do dia os produtos eles consomem os eventos de decisão para poder saber se foi aprovado ou não aprovado, que é algo natural dentro do processo deles. Nada mais é do que mais alguém consumindo, usando a mesma estrutura. Ou seja, não é mais um evento para o tipo de produto consumir, sabe? Ou seja, está tudo dentro do mesmo pacote. A única diferença é...
Quem tomou aquela decisão? Foi o Crivo ou foi o agente?
Boa, perfeito! É... Só uma do outro ponto, Rodolfo. Aí é... Aí é uma dúvida, a gente considerou ali fazer o uso do lang-graph e não do lang-flow nessa estrutura? Sim. Não, a gente considerou usar sim, é... a gente só não considerou...
usar no primeiro momento, no primeiro agente específico de endereço, só por conta, mas talvez depois conversando ali com o time, a gente conversou com o Shikari, viu que tinha uma skill para migrar, mas era só por conta da complexidade que foi envolvido o primeiro agente ali de endereço.
e que seria mais simples em questão de reutilizar aquela estrutura toda que já tá lá. Porque hoje o agente comprovante de... de endereço ali, ele basicamente, ele faz bastante coisas né, mas ele também enxerga a aderência, se parece com uma referência genuína, ele vai no S3 pra isso
Enfim, tem toda uma lógica já complexa dentro, a gente pensou só em reaproveitar ela, por isso o Langflow nesse primeiro momento, mas eu fiz um comparativo dos trade-offs de... Aí não, eu não sei se foi um pouco divergente da DR, né, porque o LangGraph em si, ele é construído para TypeScript e mais JavaScript, mais Python se não me engano, um ou outro.
E aí tem um fork da comunidade que é o Language 4G para usar na aplicação Kotlin, aí a gente estava só vendo se valia a pena, mas assim, idealmente sim, porque a gente pode até... um controle maior sobre o processo, era mais questão de reúso para esse primeiro agente e o prazo que a gente tinha. Era só isso mesmo. Não, tranquilo. É porque, assim, se a gente pensar em evoluir depois para um...
expandir Language Graph aqui, é melhor que a gente comece a aplicação com Node, TypeScript e não com Kotlin, porque a solução de Language Graph para Kotlin, por mais que tenha outra solução no mercado, elas são muito imaturas ainda, assim, comparado ao universo Python e TypeScript.
Então, Python está... tá fora da stack, só o time de data, né? Então sobrou TypeScript aí como ferramenta, né? Eu consideraria a gente já fazer isso em TypeScript, porque senão depois a gente vai ter que reescrever essa aplicação se a gente quiser fazer algumas coisas em TypeScript. E assim, inicialmente, dá para fazer ela chamando o link flow, no caso do endereço ali, porque já está pronto, tem todo o processo ali.
Mas seria bom a gente já estruturar a aplicação, já para que outro time venha e coloque um outro tipo de decisão baseado em um land graph, né? Acho que vai ser mais fácil para a gente fazer uma transição no futuro do que fazer em Kotlin aqui, tá? As soluções do mercado não estão muito boas para Kotlin.
com a orquestração de LLM, sabe? No Tom Maduro.
É assim, eu concordo, eu não vejo problema nenhum em usar TypeScript também, faz sentido o seu ponto, eu só acho que agora... Tendo tudo falado, a gente tem que só sentar de novo e reavaliar o que a gente vai exatamente construir. O que já está construído aqui, nesse momento aqui, o que a gente pode se plugar para a necessidade do que a gente tenta construir.
como a gente se pluga nessa solução já existente aqui, que o Edu tava trabalhando, né? Aí eu acho que... É só um ponto, tá? É assim, eu falei de usar, mas não necessariamente significa o mesmo serviço aqui, tá? Pode ser que seja um serviço novo, paralelo aqui, tá?
Só que tente conversar com o Decision Engine, é isso. É, sei lá, um Agents Decision, sei lá, qualquer coisa urgente, sabe? Mas o mais importante é que isso aqui, ele se conecta com o Decision Engine, né? e que vocês não criem uma nova interface de ID, de correlação, uma nova, novos eventos para a estrutura, para comunicar os produtos, e que não trate isso como uma ferramenta de back-office, que se trate isso como uma ferramenta de política.
pra tomar alguma decisão, né? Eu acho que esse é o responda, tá? Não, acho que faz todo sentido. Perfeito.
Seria um fork desse daqui, só que ele coloca aqui, ó. Ele já colocou aqui, ó, zero LLM at runtime. É, se ele colocou isso daqui... ...tarefas de backup pra uma decisão baseada em agente. Aham. Esse aqui é completamente agnóstico, né?
Porque isso vai ter que estar meio que chumado, igual hoje no crime, onde tem a política de decisão de autoécoa. Isso não, isso é separado, sabe, não é... Dependendo da situação, dá para até usar a mesma política para cada tipo, mas, no geral, acho que vai ser política diferente para cada produto. Então, pode ter um length flow de Alto e outro length flow de Home.
Apesar de que eu prefiro que, se a gente for fazer o de-home, a gente já vai para o landgraph. Porque é versionado no código, é mais fácil de até pedir para a LLM ajudar a escrever as políticas e o workflow.
Boa, é de volta pra prancheita então, mas boa.
Ficou claro? Ficou claro. Pode falar desculpa, mano. Pode falar desculpa.
Sim, porque ele já meio que idealizou esse filme, então é mais interessante ao invés da gente sentar e já desenhar, a gente talvez já ir pra decisão lá do...
Boa, boa. Se quiser ir adiantando, você pode pensar num nome diferente pro projeto, tá? Reconstruir e ligar em TypeScript, já pensando no LinkFlow, tá? Claro, reaproveitando o caso, o que vocês já fizeram no LinkFlow ali, pra não ter que refazer todo o agente de vocês, mas já deixar o projeto já preparado, já pra suportar outros aí, né?
E aí, enquanto vocês estão desenhando esse ponto aqui, né, aí na semana que vem, você já liga com ele, já, tipo, contrata o Decision End, outros detalhes de funcionamento, o que é que precisa e o que é que não precisa, né? Pra definir os contratos de entrada e saída, né? Uhum. Beleza, perfeito.
Boa!
Fechou, então. Obrigado, Aurélio.

---
title: "[Orchestration] Daily"
date: 2026-08-25
datetime_madrid: "2026-08-25 15:04"
datetime_brt: "2026-08-25 10:04"
source: notion-meeting-notes
notion_page_id: 3c7ed3be185b81fb9fd9fd2ba27c05a6
notion_url: "https://app.notion.com/p/3c7ed3be185b81fb9fd9fd2ba27c05a6"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4980
raw: _raw/reunioes/2026-08-25_orchestration-daily/notion-a27c05a6.md
raw_id: reu-2026-08-25-orchestration-daily
---

# [Orchestration] Daily

## Resumo

### Tarefas
- [ ] Renato: Esclarecer se status de débitos "pending" deve ser filtrado para "approved"
- [ ] Mati: Confirmar se PR de Raul foi aprovado e concluir a task associada
- [ ] Mario: Testar ajuste de sensibilidade
- [ ] Renato: Atualizar planilha de Débitos Técnicos sobre índice de logos criado pela Foundation
- [ ] Incluir débito técnico sobre necessidade de dados adicionais para back-office após 5 meses (retenção do Pricing)
- [ ] Revisar quantas tasks faltam para fase 1 da tela de revisão e gerar estimativa para o negócio
- [ ] Desenvolver modais de débitos e total a receber para fase 1
### Progresso
- **Endpoint da tela de revisão de proposta**: Em code review, incluindo débitos; nova branch criada para integração em tela
- **Campos em Conditions**: PR aberto adicionando IOF, custos adicionais e pagamento total; discussão sobre armazenar valores em porcentagem
- **Pressure Test CI**: Em code review; ativado para rodar em qualquer alteração no Pressure Test
- **Índice de logos**: Foundation criou índice que resolve problema de estouro de logos em produção
- **Tela após revisão de proposta**: Trabalhando na conexão com HUB e telas de contrato do BSP
- **IKA Externo**: Pausado; parte de orquestrador será validada após liberação da tela de revisão; funcionalidades de contato comercial e formalização já testadas
- **Tela de User Asset**: Esqueleto pronto da Hub com título e subtítulo para etapas (task de Raul, possivelmente já mergeada)
### Bloqueios
- **Estratégia de armazenamento de dados**: Decidido buscar dados de Pricing via Proposal (mesma forma que tela de oferta) ao invés de replicar em LAP; mantém consistência e evita cálculos de porcentagem no BFF
- **Retenção de dados do Pricing**: Pricing mantém simulações por apenas 5 meses; para tela de revisão não é problema (cliente tem 30 dias), mas pode impactar back-office no futuro; decisão de tratar isso posteriormente
- **PR de valores brutos**: Mantido PR que adiciona valores brutos (IOF, DETRAN) em Conditions, útil para back-office
- **Limite de tasks**: Board com 8 tasks em desenvolvimento e 6 em code review; limites visuais adicionados para evitar acúmulo
- **Estimativa de entrega**: Sem estimativa clara para conclusão da fase 1 da tela de revisão; teste previsto para quarta-feira com Henrique
- **Documentoscopia para iEffector**: Desafio de identificar documentos sem agrupador de "intenção"
- **Drop na tela de UTP**: Investigando alertas no Slack para atuar

## Transcrição

que eu tava vendo lá pro time de Air Factory, ó. Ah, é, vai mudar bastante. Não tem nem intenção. Nem tanto, né? É só pular a intenção.
Ok. Obrigado.
Falando nisso, eu concluí a test lá, que eu lembro que eu comecei a escrever, não sei se eu confirmei lá que eles podiam fazer o esquema, só que eu preciso da documentoscopia. Não, pode fazer, mas só que assim, a treta que tá rolando agora, é que como é que eu sei quais são os documentos?
Entendeu? É a a quando a gente faz intenção, ela agrupa esses documentos lá dentro. Então, eu só pego a última intenção ao lado. Agora, eu não tenho mais esse agrupador. Aí a IA teria que fazer por conta própria, né? Já que eu tenho uma step adicional que vai puxar, né? Então eu não tenho necessidade do documento. Não, não tem nem problema pra IA. O problema é pra gente, é o TAP-11. Porque um step você faz a coleta, no step seguinte você faz a validação.
Aí nessa de fazer a validação, eu vou ter que... Eu tenho que verificar quais são os IDs em documentos que foram referentes a esse último payload aqui para mandar para o documento secundário. É aquela... Na factory Vamos deixar pro poste Só pra gente manter o que a gente falou Ontem a gente fez uma retro, né? A gente falou que a dele tá demorando muito Antes da hora que a gente tá
trazendo os pontos a se dar lá. Isso é verdade, geralmente eu entro aqui que sempre é bastante formação depois dele. Isso, mas o POSC vai continuar ainda gente, só que vai terminar bem antes do POSC, que é o problema de ontem. Verdade. Boa. Daí, Renan, onde que fica lá aquela opção de stand-up? Ah, boa. Nos três pontinhos, na direita ali, na segunda linha lá, lá na direita, no... Ah, na direita, aqui. Isso.
Começar a reunião rápida. Já tá... Bota um minuto.
Pô, aí tem que selecionar alguém aqui não, né? Tem que eliminar algumas pessoas, talvez, né? Ah, dá pra eliminar, já elimina, então. É, Google tá dando certo. Aí dá play. Cara, não ignora o Raul lá, tá? Porque eu acho que a task que ele pegou é uma task de desenvolvimento que a gente tem que refinar e tal, vale passar por ela. Apesar de ele não estar aqui, a gente dá uma olhada.
Vamos adicionar o Raul. Aí é um minuto para cada? Como é que ficou?
Tá, né? Bora.
Olha, eu primeiro, top. Bom, galera, o Time Code Review, então, o endpoint da tela de revisão de proposta. Falta incluir, eu tô incluindo agora aqui os débitos. E aí, Renato, eu fiquei com uma dúvida na parte dos débitos ali. que tem um status pending, aí eu não sei se vai virar approved e se eu precisaria filtrar pelos approved, tá? Isso pra você. E aí eu tô puxando...
A tarefa é de integrar o endpoint em tela, e aí de acordo com aquela PR que está em CodeView eu criei uma branch nova e já estou atuando ali. pra mostrar em tela, e tem toda a discussão que rolou sobre o endpoint e tal, na parte de condições da LAP lá, e tudo mais.
mas deixa o povinho isso aí e é isso aí galera boa
Renato?
O pessoal de Foundation criou um índice lá de logos, então a gente não vai ter mais estouro por enquanto de logos de produção. Eu vou atualizar a planilha da Marcelinho de Devetos Tecnos para deixar isso mapeado. É isso a curto prazo, mas a gente precisa de fato evoluir na questão de analítica e observabilidade de negócio.
com o time ali de Data Product, mas eu vou deixar isso uma pedra ali na folhinha do Marcelinho. Que é de Débitos Técnicos, não é assim dele. É, agora eu não lembro da outra. Ah, contexto... Cara, eu tinha criado essa ontem, mas acho que não faz sentido.
Deixa eu dar uma revisita. Já pegou o contexto assim, que eram algumas dúvidas que a gente tratou em algumas threads aí. Mas confirma depois se tinha outra dúvida. Beleza.
Boa. Então, eu peguei a task de adicionar os novos campos ali dentro de Conditions. Então, a gente adicionou o campo de IOF, custos adicionais, pagamento total. E, além desse, tem um pricing hoje, retorno-objeto, que são esses mesmos valores, só que em porcentagem. O quanto que eles correspondem em porcentagem é um valor financiado.
Aí eu abri ali na Thread, onde eu botei o PR para Review, se a gente tem que também armazenar esses valores em porcentagem na Law Application, dentro de Conditions. Eu tô evitando ter que armazenar lá, porque eu acho que é informação que pode ser derivada. Nós mesmos podemos fazer o cálculo, não precisaria armazenar, assim como o pricing também não armazena, sabe? Ele só...
Ele só deriva essa informação na hora antes da output. Mas a gente pode alinhar isso no pós dele ou no assim que ele tá.
Bom, esse aí da direita tá em CodeReview, eu preciso só de uma força de vocês aí pra mandar pra frente, mas é uma CI lá porque a gente tem o teste unitário do Pressure Test, né? que gera o relatório e tudo mais, eu ativei lá porque ele não estava na esquerda, tá? Qualquer alteração no Pressure Test ele roda de novo.
na esteira. Aí lá embaixo em development, esses in-hode aí ainda tô parado ali, eu despriorizei por um pouco, por enquanto. Esse de documentoscopia eu estou ajudando o time de iEffector, a gente pode falar no post dele, alguém ali desse ponto, para o time lá de iEffector conseguir fazer a...
a captura. Esse de cima, eu só vou pedir uma ajuda aí pra você, Mário, pra testar isso daí, que eu reduzo a sensibilidade, só pra você ver se faz sentido. E eu tô focado aí nessa estrutura aí do Pressure Test.
Marcelinho, é a Factory de Backoffice? Oi, desculpa? É a Factory... É a Factory de Backoffice? Isso, isso, uhum. Legal, tá bom.
Bom, Diego, a sua vez aí tá... Desculpa, eu falei errado, eu libei qual o sinal de atendimento do cliente.
Tá bom, obrigada. Obrigada.
Boa, vai lá, gol. Um minutinho. Foi. Boa. Tô vendo a parte mais de após o step. de revisão de proposta com o que vai ficar na HUB e também para conectar as telas do IT de contrato, que o pessoal de BSP, inclusive, está fazendo alguns pérfis. Então, eu estou olhando mais nesse trecho, nesse pedaço que é importante para a gente ter ali a fase 1 do...
do Revisão. Pode falar.
Vai lá, depois eu te falo no pós-leite.
Foi, Gu? Foi. Boa.
Bom dia, essa que tá em desenvolvimento eu não avancei muito, que é a questão do drop na tela de UTP Eu tava tentando me localizar e entender a parte dos loggers que... dos alertas, né, que estão vindo no Slack, para eu tentar atuar. Aí, hoje, pela manhã, vamos ver se eu consigo dar mais uma olhada nessa tarefa.
Estou na expectativa de dar isso é uma virada aí de conversão para a gente. Vamos ver se tem alguma coisa.
Beleza, avançando aqui então para o Raul, você quer falar ou não?
Eu nem sei o que é isso, cara. Cliquei pra nós ver. Eu só vi que apareceu a carinha dele. Mas não é task de design. Cara, acho que nem vale a gente falar se ele não tá aqui. depois, né? Mas aqui é uma teste que tá em cara, eu queria entender se tem um PR aberto mesmo, porque ele não avisou a gente ali, tá? Eu acho que é na planilha, não?
Não, eu acho que eu sei o que que é. Naquela parte ali debaixo da Hub, né, que tem a ação Next Action, na parte de baixo tem os steps, né, de as etapas que a gente tem que fazer. E aí em cima dessas etapas ele queria colocar um título e um subtítulo para explicar o que são as etapas do cliente. E eu acho que, se não me engano, ele já criou a PR, tá? Não, eu acho que já tá até mergeado, sendo honesto. Eu provei isso aí. Se foi, foi isso aí mesmo, tá, Erika?
É, por isso que eu queria ver só a data em que ele abriu, porque como ele não participa aqui pra dar o contexto, vai ficar preso essa testem que o Júlio viu e a gente não vai ver Então, se já foi concluído, vale só confirmar. Se puder fazer, Mati, então, já que você aprovou
Confirma se o PR foi aprovado, se realmente está associado com essa tese aqui e daí só conclui pra gente, marca como dono. Depois tem que ver com ele lá, como é que foi funcionar esse processo, né, porque... Principalmente quando tiver teste envolvido ele mesmo naquela situação para poder concluí-lo.
Boa, é só um ponto aí antes que o Renato dá aquela coisa, o minuto tá radical, é um teste tá, o minuto foi para algumas pessoas é tranquilo, tem uma testa ou duas, para o Marcelinho tem cinco testes. talvez pegue um pouco, é até comentar, eu coloquei aquelas marcações nas colunas de limite, ela não trava né, não trava o limite, mas só para ficar claro tá, porque a gente estava, eu olhei esses dias, estava com oito testes em desenvolvimento.
um load, a gente tem seis testes em um load, e estava com um bom tanto em code review também aí eu marquei o limite só para ficar visualmente aquele vermelhinho, só para lembrá-los A gente, quando a gente veio em CodeReview, tentava dar uma olhada um pouco ali pra dar uma focada, pra desovar. Esse álbum tá em onload por muito tempo, tinha uma task do Kido, que eu acho que tava ali, que é aquela que a gente falou lá.
No fim a gente não voltou nela, eu marquei doido ali e tirei do caminho, tá? Se o problema aparecer de novo, a gente revisa, mas só para ter esse cuidado, tá? Não deixar acumular tanta coisa. e não ter tanta coisa em paralelo também, então, mais por isso, beleza? Aí pode falar, tá Fih, marca aqui o que a gente combinou ali de pós-dream.
Eu vi que não falou nada do IKEA Externo, queria saber se tá pronto, se não tá. O IKEA Externo a gente pausou, né Bruno? É, tá pausado. Por quê? Não, é porque... Basicamente, aquilo que a gente alinhou na quinta ou na sexta, tá relativamente pronto. Só falta a parte do orquestrador. Daí, a gente ainda tem que validar a parte do orquestrador pra tela de revisão.
Então não vale juntar as duas coisas porque pode confundir e deixar um pouco mais difícil fazer o roll out. Então a gente combinou, eu tô dando apoio pro pessoal pra gente conseguir liberar isso o quanto antes. Libera a tela de review, eu volto pra última task que é alterar o orquestrador.
E daí a gente pode ligar aí que é externo também, tá? Toda aquela parte de abrir um contato comercial depois da assinatura e uma atividade de liberação, de formalização, já tá feita e testada também. Tá bom, e aí eu mandei lá na thread que o destrato não é um blocker aqui, que a gente pode iniciar sem ter o destrato e a gente trata isso como uma outra iniciativa, pra eu mapear primeiro ali com o Renan, com a Erika e aí depois a gente traz pro time aqui.
Temos previsão de terminar essa edição, para conseguir entrar qualquer.
Pergunta difícil, né? Não tenho uma estimativa não. Tá bom, mas tem coisa para refinar ainda ou está tudo refinado? Esqueci de falar, a gente não tem uma estimativa, a gente pode buscar uma, vamos dar uma olhada em quantas testes faltam, só para confirmar se a gente tem testes para criar ainda.
se tem alguma coisa nova, porque eu vi que a gente discutiu algumas coisas e no fim, ao longo do dia ontem, a gente te matou, né? No campo Emprice, em novo, alguém subiu lá um campo pro kit, entendi que resolve um problema nosso ali que a gente tava...
tendo para talvez usar o propôsito, mas vale dar uma olhada lá, que tem um to-do ainda de tela de revisão. E o teste, tá? O teste até o Henrique pediu pra gente fazer junto na quarta-feira. Eu chutei pra ele ontem, mas eu tive que até quarta-feira a gente teria algo já pra testar.
Mas aí vocês me digam se tem muito mais testes do que eu tô imaginando, porque eu não cheguei ainda no app ali, tá? Ou se não, ou se a gente ainda tem... leva mais alguns dias aí, tá? Pensando mais em definição, porque tem coisas que ainda não estão definidas, que não tá claro, que a gente talvez vai acabar gerando mais testes aí.
A gente pode fazer assim que depois dele, tá?
Eu anotei aqui algumas coisas que a gente combinou de pós-daily, tá? A gente tava falando ali de armazenar dados de condição na LAPD. É, isso que está me incomodando, a gente está replicando, a gente está indo para essa estratégia de replicar dados na LAP, mas aí, hora ou outra, surge algum outro campo que a gente entende se precisa fazer um cálculo no BFF ou se precisa replicar na LAP também.
sendo que tem o responso de simulação ali já sendo usado na etapa de oferta, né? Eu tô ainda um pouco reticente com relação a essa estratégia, sabe? É, dando o mesmo esquema de que é feito ali em tempo de oferta, sabe? Acho que a gente tá meio que perdendo o rumo dessa iniciativa, assim, pra...
colocando essa replicação que acaba gerando alguns overheads aqui, sabe? Boa, eu queria comentar isso antes, pra dar um contexto geral, né? Tipo, a gente entendeu lá que pricing guarda... os dados por 5 meses apenas, então depois de 5 meses, se eu bater no depoimento do Price, quando o Price sair aqui, ele não vai retornar nada, o dado não existe mais.
Olhando para o nosso contexto ali de tela, becossa é um problema maior mesmo, tá? Porque o becossa eu posso olhar daqui seis meses uma ficha e eu deveria ter os dados ali aparecendo. O que vai para a tela de revisão... não é importante que fique gravado eternamente. A gente não tem essa necessidade ali, porque é só durante o máximo de 30 dias que o cliente vai ter disponível. Então, para isso, a gente poderia tranquilamente bater em pricing, tá?
nesse escopo do front ali, porque essa informação sempre vai estar disponível para o cliente nesse cenário. Quando a gente for falar de back-office, que acho que ele não tá necessariamente dentro do escopo dessa entrega, aí é um problema que a gente pode tratar à parte.
Lá no Becoffice eu vou ter informações que eu não tenho. No Becoffice eu preciso do percentual de tudo? Talvez não precise. Talvez eu precise só de uma informação mais básica, se eu quiser um detalhado... Acho que o pessoal comentou na thread que eu consegui essa informação através de uma base de eventos lá. Não vai ter, tipo, via API, mas vai tendo uma base. Então, talvez dá para separar um pouco as coisas nesse sentido, tá? Para a tela do cliente, eu poderia usar tranquilamente para a SMG.
Se a gente tá vendo que eu tenho que usar por percentual de muitas coisas e colocar tudo na NAP, talvez a gente volta para o modelo que a gente pega os dados de Pricing mesmo, sabe? Sem pegar os que estão na NAP registrado. Pega o Price ID, bota no Pricing...
e retorna os dados de price. Então, existe uma opção melhor do que copiar todos os dados para lá. Só que se a gente entender que ter os dados a lá é melhor por outro motivo, aí acho que funciona, copia todos que forem usar. Não dá pra ter metade, né? Tipo, vou mostrar na tela uma parte que eu pego de Price e uma parte que eu pego da Lapis. Isso é ruim. Aí não sei, acho que a Aurélia já vai falar e eu pedir pra ele comentar mesmo. É, assim, eu acho que dá pra pegar...
de preço e tudo, tá? Até estava falando com o Renato, né? O Renato também abriu uma matéria comigo ali, tá? Questionando também esse ponto aí das conditions ali, né? Propriedade, né? E eu até comentei assim, cara... Por que que tem esses campos na LAP? Duplicado se eu tenho um PSED. Esses campos ali, eles estão muito mais para atender a cenários...
que o motor de cálculo não é nosso, tá? Então, assim, a gente... quando o Price... a gente persiste ali, o Price, a gente replica as informações, né, pra criar uma estrutura básica ali, né, de... de informações na LAP, mas a gente tem outras situações onde não é a Price que calcula. É um banco Santander, por exemplo, numa parceria com o CitioCity.
É lá em Rentos, que é outro banco que faz o cálculo, ou seja, eu recebo o valor bruto, eu salvo diretamente na lápia ali a estrutura básica de uma... de uma proposta, e o source ali, tem um campo chamado source ali na condition, que diz que aquela informação não veio de price, ela veio de outra estrutura.
Então, só trazendo esse contexto aqui, por que alguns campos a gente persiste e outros não? Sendo que o Price tem tudo, por que eu não só salvo o IG? Então tá muito mais parecido, tá? Mas assim, dentro dos produtos de Auto-Equity e Home-Equity, tá? Auto-Fin consignado, tudo passa por Price. Então, é...
a gente pode usar o ID de Price para consolar qualquer coisa. Se a gente não quiser usar a LAP, perfeito, não usa a LAP. Isso talvez melhore aí a consistência de onde pegar as informações sempre.
Boa, então agora é que ontem a gente teve essa mesma discussão né, se a gente se devíamos buscar de pricing ou alimentar a lua application com os campos que ainda faltam. para a suficiência para a tela de review. Então, o que nós temos agora? Eu tenho um PR que adiciona esses campos em conditions.
Então, quando a gente passou a conhecer, por exemplo, DETRAN, IOF e acho que, se não me engano, mais dois. E aí a discussão em todo ali girou em torno se a gente também tinha que armazenar esses mesmos valores, só que em porcentagem. que é um campo que, teoricamente, pode ser derivado, né? Dá pra fazer um cálculo rápido ali e ter essa mesma informação sem precisar registrar.
Mas dito isso que o Aurélio falou e confirmando que a gente pode bater em pricing, talvez a gente pode mudar a estratégia. Já que a gente entendeu que não é ideal o BFF fazer esses cálculos de porcentagem... e tem uma fonte mais segura que no caso seria pricing, a gente pode voltar a consultar de pricing e aí acho que eu até daria sequência nesse meu PR porque ele já adiciona esses campos que hoje...
são importantes ali pra alto, né? Mas que ainda não estão na Lua Application.
Esse é o posto que eu ia levantar. Se a história não tem visibilidade disso, pelo que a gente ficou, detectou aqui, descobriu, né? Pricing mantém as simulações por 5 meses. Para a operação, para o uso normal da operação, acho que esse ponto é tranquilo, mas pensando numa visão de back-off, se alguém que possa vir olhar...
depois de cinco meses, essa informação das condições, se a gente não replicar na LAP, ela ficaria vazia, o sistema que a gente tem. perderia a informação lá em trás. A gente viu isso como um ponto de preocupação de alguém abrir uma operação de cinco meses atrás e não ter mais dado lado de quais as ofertas, quais as condições que foram ofertadas naquele período.
Sim, tem essa limitação pela volumetria, mas tinha um ponto que eu tinha trazido um tempo atrás, quando a gente começou a implementar isso, que é... Tudo que estiver conectado a lápis deveria não ser removido pelo 5mm, deveria ser uma persistência. Provavelmente isso não foi desenvolvido ainda, que é criar essa camada de interconexão para saber o que pode ser arquivado ou não. Mas assim, de qualquer forma, nada é perdido aqui, tá, Ronaldo?
Então, mesmo que daqui a cinco meses pare de funcionar, essas informações existem, e tinha uma frente ali que era para consultar essas informações de outra fonte, não tão rápida quanto o aplicativo ali, como a aplicação. mas para disponibilizar isso mais rápido via Endpoint também, tá? Então assim, dá para continuar seguindo mesmo depois de 5 meses no back-office aí, tá?
Bom, eu ia comentar, a Backoffice pega os dados que estão em conditions, talvez o usuário da Backoffice não precisa ter todos os dados que o Pricing tem, talvez o que está em conditions já hoje, que é o que a gente mostra aí, já seja suficiente. pensando em seis meses pra trás, sabe? De uma antiga... Eu nem sei, na verdade, isso é que o pessoal olha, tá? Se eles fazem algum comparativo desse tipo, né? De olhar as condições da proposta antiga, alguma coisa do tipo, assim.
Mas o que eles olhariam, provavelmente, é o que já tem ali em conditions, que é essa estrutura. Então, é como o Gustavo falou ali, a gente pode tratar isso num outro cenário. não depende da nossa, não é escopo dessa entrega de agora. O que é escopo aqui é questão do percentual, tá? Eu acho ruim a gente calcular percentual, por mais que seja só matemático, até pegando exemplo da tela que o o Mate tava mostrando
Se eu resolvo falar, cara, não preciso mostrar o registro do Detran na tela. Aí eu tiro o registro do Detran e vai ficar um percentual quebrado, vai ficar um 100% embaixo e a soma não bate porque tem informações que não estão ali, sabe? e a gente pode se perder nesses cálculos. O legal seria pegar tudo pronto, né? Toda informação que tá aí deveria vir pronta de price, né?
Tanto aqui na tela de oferta, já é feito dessa forma, a Globo propôs a fachada e ele pega tudo de Price, ele não faz, ele não realiza cálculo nenhum. Esse percentual aí, a gente não, a gente pega o que Price empresta também. Esse percentual, inclusive, a única coisa que não pegava aí de pricing era esse juros acroado aí, que agora pricing passou a absorver também.
A dúvida que fica agora, Vini, é se a gente vai requisitar direto o pricing agora nessa tela aqui. É, não sei... São duas formas, tá? É... A gente só tem que decidir, vale a pena armazenar os valores em porcentagem dentro de condições, assim, porque a gente vai inflar condições com muita informação e essa informação que só é relevante...
para a camada de apresentação. Eu acho que Conditions tinha que ter, se concentrar em armazenar a informação bruta ali, né? Tipo, o valor do IOF, o valor da tarifa de cadastro. Porcentagem para dentro de conditions não é tão relevante.
Eu não acho que tem que fazer incondicional, você tem que fazer da mesma forma que a oferta, essa é a... Tá, a outra... você fala about tem price, né? Então, dito isso, é... a gente pode... hoje a tela de oferta... Ela é toda, ela comunica com o Price através de Proposal. A gente pode fazer a mesma coisa para a revisão de contrato, onde a gente vai buscar os dados da proposta pelo Price ID.
via proposal também, para não ter que fazer tudo via GraphQL e aí aumentar muito mais o escopo, sabe? E aí manter a consistência com a tela de oferta. Inclusive, o retorno de uma simulação, que hoje é retornado para o propôsito, é exatamente o retorno de uma consulta por ID. A diferença é que em um retorno há N ofertas, no outro retorno a uma condição só.
Então, a gente já teria praticamente tudo pronto, tá? É, e já dá pra pensar no cenário futuro que é a nossa simulação aqui, né? Que vai ser mais... Simulação vai justamente bater no mesmo endpoint de simulations que a oferta bate. É, já deixa preparar o cenário pra editar aqui e trabalhar com valores.
E aí, ao invés do elemento de arrastar pra mudar o valor, ele vai editar ali dentro do hint que ele pode colocar. Vamos fechar assim então, tela pega de propósito, uma tela de uma certa fase, aí a gente resolve esse problema de ter que colocar coisa no lápis ou não.
Beleza E BFF... BFF não, desculpa Backoffice a gente discute depois ainda A princípio O problema não existe ainda A gente não tem cinco meses de... Quando a gente chegar nos 5 meses, a gente vê ali o que vai acontecer de fato, se aquelas informações são insustentes, tal, daí a gente ajusta.
Beleza, fechamos aqui então? Fechou, só uma pergunta, vocês acham relevante manter esse PR que armazena essas outras informações ou a gente pode descartar isso? dos percentuais? Não, dos valores brutos, EOF, DETRAN, dentro da LAMP. Ah, mantém, já que já tá com o pé reberto, acho que não tem tanto problema, não sei o que você acha, Aurélio.
vai livre ali né, o conditions também pra gente colocar alguma informação adicional esse caso é bruto né? se for bruto sim, mas eu acho que é...
para estar nesse ponto aí né, se essa informação é útil para a sua apresentação, como eu estava comentando né.
Nesse caso, acho que não. Nesse caso é o valor... E ele vai ser útil para o back-office, né? Então esses dados adicionais também vão aparecer no back-office. Isso, vai aparecer lá. Beleza, a gente tinha outros pós, tá? Só que já deu o horário, então a gente tinha um que é o status do débito, que acho que a gente já tinha falado que seria cinco ali, né? Mate e Renato.
Você consegue resolver assim, né? Sim, tranquilo. Beleza. Quer falar primeiro ou não? É, essa parte do back-office a gente precisa cadastrar o débito técnico. Quem que pode fazer isso?
Para avaliar ali se vai precisar de mais dados? Ah, dos 5 meses de pricing? Eu indiretamente é direto técnico, cara, pra mim é negócio. Tipo, eu preciso ter essas informações do Becoster? Não sei se eu preciso, além das que já estão em condições, sabe? A gente precisa revisar isso, não ficou pra depois? Ficou, mas... Então, precisa cadastrar isso lá pra gente não esquecer, né? Mas eu acho que fica lá no... Dá pra cadastrar no Confluence lá, né?
Não como task. Não, na planilha... é isso, na planilha do Marcelinho.
alguém puxa ali? Na planilha, não entendi. Na planilha, no confluência. É um espaço no confluência de débitos. É só incluir lá que esse ponto aí do do cinco meses lá. Acho que um resumo daquela trete ajuda e Deixa que eu incluo aqui, pode deixar. Boa. Dax, você tinha umas dúvidas sobre a tela de revisão ali, era só sobre entrega ou tinha alguma outra coisa?
Tá, acho que ainda fica pra gente fechar aqui tá, vamos conversar ali, dá pra conversar agora no pós mesmo, depois a gente chapa no último, é assim? Pra gente só listar quantas testes faltam pra gente ter uma estimativa ali pra passar pro negócio Tinha um assunto da IA do começo da calva, mas acho que a gente pula também, né Marcelinho? E assim que lá, né?
Qualquer coisa, Aurélio, se quiser ter mais contexto, não sei se ele tá naquela conversa específica no canal, conversa que era, mas ele pode entrar lá. Mas eram umas coisas de como CAIA vai resolver da comida estopia lá, Aurélio. Tá bom, não. Podemos falar assim que eu li, tá? É, só me marca na thread ali, eu já tô na cooperativa.
É... aí fechou, então, para o meu dia. Eu queria só trocar uma ideia sobre Sniper aqui e esse pós do... da revisão ali, só pra gente estimar, tá? Podemos começar com o da revisão? Quem não tem feedback pra outra pode ir pro lado, tá?
É o que tem.
É isso. Espero esclarecer.
Boa, então a gente tá com algum mais andamento aqui, não consigo ordenar aqui por qual foi criada depois, tá? Mas olhando pra cá, acho que eu testei.
A gente tem uma, duas, três, quatro, cinco, seis, sete, oito testes ainda, tá? Não, mas tem fase 1 e fase 2 ainda, né? Ah, tá misturado? Prioridade fase um, né? Ah, agora que eu vi aqui. Então, um, dois, eu tô tentando três testes aqui, cara, fazer um pendente ali nesse desenvolvimento, tá?
É, beleza. Esses dois modais, acho que a Mari, que tinha levantado a mão de que não tinha feito essa parte. Aí o Márcio até colocou esse ponto aí pra... para também a gente desenvolver para a fase 1, o novo Editing eu entendi que já está tá pronto, né? Sim, a tela tudo pronto, só só integrar com o endpoint agora e os modais ali de dúvidas mesmo sobre eh débitos e
Um outro que eu esqueci ali, deixa eu ver. Total é receber, né? É mais um textinho apresentando. Nada de mais. Esse é o valor a quitar, né? O valor da guitarra, acho que não tem valor da guitarra de modal Ah, tem, desculpa, é o débiles, né? Valor equitado, né?

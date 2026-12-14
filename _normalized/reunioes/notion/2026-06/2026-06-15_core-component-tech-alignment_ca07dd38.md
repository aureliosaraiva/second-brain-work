---
title: core-component- tech alignment
date: 2026-06-15
datetime_madrid: "2026-06-15 14:01"
datetime_brt: "2026-06-15 09:01"
source: notion-meeting-notes
notion_page_id: 380ed3be185b81f9820accdeca07dd38
notion_url: "https://app.notion.com/p/380ed3be185b81f9820accdeca07dd38"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 6725
raw: _raw/reunioes/2026-06-15_core-component-tech-alignment/notion-ca07dd38.md
raw_id: reu-2026-06-15-core-component-tech-alignment
---

# core-component- tech alignment

## Resumo

### Tarefas
- [ ] Marcelinho: retomar estudo de refluxo em dois níveis - refluxo simples (primeira entrega) e refluxo complexo através de eventos (ex: troca de asset gera autorefluxo)
- [ ] Criar bateria de testes no orquestrador integrada com LAP para simular cenários de refluxo e alterações (script que executa 100% na LAP, testando modelagem do orquestrador de forma transparente)
- [ ] Vini: finalizar modelagem de vistoria, renda e residência no back-end
- [ ] Implementar intenções para documentos (identidade e residência) seguindo padrão de biometria
- [ ] Adicionar validação de formatter no CI ou implementar Husky/pre-commit para evitar arquivos fora de padrão
- [ ] Enviar PR com ajustes de monitoramento e métricas do Temporal no Datadog
- [ ] Avaliar se pode haver use cases que não funcionam com uma LAP por usuário
### Progresso
**HUB e esteira:**
- HUB quase finalizada, faltando apenas ajustes de CSS e testes de fluxo end-to-end
- HUB funcionará inicialmente sem fallbacks, ajustes serão feitos conforme times disponibilizarem refluxo
- Testes end-to-end já disponíveis para validar partes críticas da esteira
- Decisão: HUB V1 será entregue com layout antigo, V2 terá layout novo e possivelmente novo Design System
**Steps e modelagem:**
- Padrão de modelagem de steps criado, Marcelinho já criou step novo seguindo esse padrão
- Modelagem de análise e steps de refluxo em discussão - step será marcado como "Pendi" quando reabrir, com ligação à entidade análise
- LAP mantém design genérico, não desenha processo automaticamente - isso fica no orquestrador
**Novas habilidades:**
- Vistoria está no finalzinho, componente deve entrar nessa semana
- Documento de residência seguirá modelo de intenções como biometria, com DOI configurado no back-end
- Decisão: separar widgets de documento de identidade e documento de residência no front-end, embora back-end seja a mesma API
- Variações de experiência por produto (ex: auto) serão tratadas dentro do widget, não em widgets separados
**Infraestrutura e tooling:**
- Versionamento no Temporal simplificado usando abordagem de feature flag ao invés de GetVersion complexo
- Dashboard criada no Datadog para monitoramento de widgets com visão geral de erros, long tasks e requests
- Monitores ajustados: DLQ renotificando, métricas do Temporal adicionadas
- Relatório semanal automático de alertas configurado no Datadog para tribe core component
**Outras atualizações técnicas:**
- Serialização do Platform ID corrigida para sempre usar string (antes usava objeto em alguns casos como Temporal)
- Mudança no Microsoft Toolkit: Restructuring Operation Type mudou para Refining
- Gustavo foi ajudar time de User/Assets para acelerar entrega e abrir portas para mais clientes
### Bloqueios
**Refluxo (prioridade máxima):**
- Refluxo é o tema mais crítico e sensível, vai gerar bastante complexidade
- Envolve mudanças em front-end (guarda de rotas), orquestrador e LAP
- Orquestrador precisa reagir a alterações na LAP (mudança de asset, person, garantidor) através de versioning
- Necessário criar ambiente/sandbox de testes isolado para evitar que sistemas reajam durante testes
**Temas em aberto:**
- Muitas coisas abertas, tanto em produto quanto engenharia, sem conclusão
- Precisa fechar temas das novas habilidades: vistoria, renda e endereço
- Foco deve ser fechar o que está aberto ao invés de abrir novos temas
**Regras e integrações:**
- Regra na Pequena filtrando público via política e motores - precisa avisar para abrir regra ao habilitar novos use cases
- Padrão mantido: uma LAP por usuário (pode haver exceções futuras, mas padrão é 1:1 por produto)
**Custos:**
- Ferramentas de AI aumentando custos significativamente: GitHub Copilot custa \$8/mês por comitter, somado a outras ferramentas (Datadog AI, CodeReview) chega a \$200-300/desenvolvedor

## Transcrição

E aí, Renato. E aí, beleza? Beleza. E volta aos bairros dos Piniquins. É, então eu volto. Ainda meio que eu voltei bem antes de começar o caos, né, porque até quinta-feira pelo menos não tinha os brasileiros malucos lá na Times Square.
Pessoal, a sexta-feira. Fugiu antes, conseguiu fugir antes do pessoal. É, mas lá eles estavam fortes no jogo de basquete, né? que tava na final do New York alguma coisa, que eu não sei o nome, mas tá há 50 anos sem ganhar, então teve até o Trump lá assistindo o jogo, foi mó zoeira.
Que merda. Mas o evento foi legal, cara. Pra variar, né? O que você acha que foi o principal tema? Piada, né? Ninguém mais fala nada diferente disso. É isso. Eles estão com o Bits.AI, né, que já é deles, uma solução de inteligência artificial, eles estão expandindo e para cada camada vai ter um agente específico, sabe?
Cara, achei bem interessante algumas coisas assim, estou linkando bastante dados de produto, de analytics dentro da plataforma para identificar erros e já abrir PRs e já corrigir. dentro do Datadog também, eles têm essa solução, né? Então, isso coordenado pela própria ferramenta.
Deve custar uma bala, né, Max? É, então, o foda é que tá saindo um monte de ferramenta, né, aí a solução dele lá conecta só com a solução deles. Você quer mais uma solução de ar para codar internamente. Se não ser através da Datalog, tem que comprar outra. Aí o CodeReview via CodeHabit, cara, é outra solução também. Aí no final, o custo por desenvolver todos sai caro. Sai em torno de 200, 300 dólares a mais, e aquela vez subindo.
pra codar com a gente, né? porque geralmente eles copiam por usuário, né? por comitter, pelo que eu percebi Algumas das coisas ali mais do GitHub, é por comitter, eu preciso entender, até pediu uma ajuda para o pessoal de Foundation, por comitter a gente vai ter um gasto, 8 dólares por mês por comitter.
É um custo significativo, né? Sim, cara, com certeza
Boa! Será que o pessoal vai entrar? Deixa eu ver...
Acho que o Marcelinho não vai conseguir, só vai entrar 9 e 10.
Renan não aceitou o mate.
E o que que rolou ali do...
Teve alguma invasão? Ah, tivemos alguns problemas de segurança envolvendo o local.
E aí, Mati. Fala aí, pessoal. Bom dia. E aí, Mati.
Beleza.
Bom, eu não sei se vocês comentaram semana passada algum tema.
Eu tinha pedido pro Marcelinho puxar e eu não consegui ver se teve alguma pauta pra essa. Mas, se tiver algum ponto pra gente conversar aqui, Math, acho que vale...
Vale puxar. Não sei se você tem alguma coisa pra trazer pra gente trocar uma ideia.
Boa, o Marcelinho, eu acho que tava eu e o Marcelinho só, eu acho E ele tava aguardando vocês, não lembro se ele trouxe alguma coisa Não me recordo mais Mas do meu ponto... Tô pensando aqui
Eu acho que a gente já tá, já tem uns entregáveis né, referente, tipo, a teste no end-to-end ali pra gente validar a esteira né, na parte crítica, se alguém mexer na parte crítica ali né. Tô tentando lembrar de mais coisas aqui, velho.
Mas eu acho que tá tranquilo por hora. Boa. A gente tá puxando a HUB, né, então não sei... que status tá, mas a princípio a hub por enquanto ela vai funcionar com, com, sem os fallbacks né, é, pelo que eu me recordo. E a ideia é a gente ir liberando pra, conforme os times forem disponibilizando ali o refluxo, a gente ir ajustando a rub pra essas informações.
E aí o que que a gente tinha conversado mais alto nível.
É que tava tendo um reflete ali dos steps do orquestrador, né? Eu não sei se a gente conseguiu evoluir esse tema, eu acho que sim, mas eu não sei como que ficou. para a gente contemplar todos os refluxos dentro do orquestrador.
Isso acho que o Marcelinho que estava puxando. E a ideia era a gente ter. Ah você estava na agenda também. A gente chegou até a fazer um padrão de dinâmica altura de steps. Eu acho que avançou sim, o Marcelinho até criou um step novo já com esse padrão.
Boa!
Falando de evoluções, o mais médio e longo prazo, o que vocês entendem que a gente pode começar a puxar algum tema específico, por exemplo, o Able e a Bláia, não sei se vai entrar em algum momento. se a gente já começa a discutir isso ou a gente deixa para uma fase, fase 2, fase 3, não sei, ou alguma outra, algum outro tema Aurélio que você entende que a gente possa começar a puxar mais uns refinamentos técnicos para ver como que
Tecnicamente a gente vai aplicar alguma funcionalidade que a gente ainda não tá conversando.
Cara, é...
Eu diria que agora é mais a gente organizar o que tem aberto e tentar fechar do que abrir mais coisas, né? A inserção tá com muita coisa em aberto, pô, né? E a gente não tá concluindo, né? Isso no geral, tá? Envolve desde produto a engenharia, né? Uhum. Tipo, a gente precisa fechar os temas das novas habilidades testeiras, né? Que é de vistoria...
renda e endereço, né, para conseguir responde público, né. Claro, e aí, claro, tem o tema sensível aqui, que a gente precisa resolver, para mim é refluxo. E isso, sim, para mim é mais crítico. Então, a gente precisa entender como fazer o refluxo. em simulação. A gente teve algumas conversas, ok, vamos usar mesmo os steps da LAP, vamos talvez colocar alguns atributos adicionais no step que te sinalize.
que eu tô querendo mais type de refluxo, né, coisas assim, mas acho que esse tema de refluxo, ele vai gerar bastante dor de cabeça, tá? E aí pra mim, cara, é esse tema que é o mais prioritário na parte do orquestrador aí, né? Não só o orquestrador, tá? Envolve front também...
sim, ele só envolve tudo né verdade cara é uma mudança bem interessante mesmo Aurélio porque no front-end a gente tem um guarda de rota ali né que se usar o side dessa rota a gente volta ele pra onde ele deve ir, né? E com o refluxo e tem mudanças até na na Rambi, por exemplo, também, né? A gente não vai
Tem que ter mais isso, né? O usuário pode ir onde ele quiser.
Boa. É, acho que eu concordo que a gente tem bastante coisa em aberto e se eu não me engano o... O Gustavo que estava aqui no time, ele foi ajudar até o pessoal de Usery Assets, né, para tentar acelerar ali uma entrega. E a partir disso a gente começa a abrir as portas para trazer mais clientes para cá. Aí vamos só recapitular essa parte que a gente tem ainda é uma regra lá na pequena.
que tá filtrando, via política e motores, o público que cai dentro da nossa esteira. Então, se a gente começar a habilitar alguns use cases, a gente precisa avisá-los ali pra abrir a regra. do nosso lado a gente tem a questão de uma lápis só, né? Qual que é a lápis atual do cliente? Eu preciso pensar se isso pode ter algum problema em alguma jornada ou não.
a gente manter nesse fluxo, de sempre uma LAP por usuário. Pode poder, teoricamente a gente tem uma LAP por usuário, né?
no refluxo ele teria mais de uma? não não? a princípio não E aí Marcelo? E aí, bom dia. Fala aí Marcelinho, bom dia, bom dia. Eu não, sinceramente, eu não parei para pensar se pode ter algum use case que... Que pode não funcionar com uma lape para o usuário, sabe? É... Eu acho que não, porque é a gente que está decidindo qual operação que o cliente vai...
Na verdade a gente vai possibilitar todas as operações e o cliente faz ou ajuste de parcela ou vai pedir mais dinheiro, então em teoria para o cliente é transparente. Mas, de alguma forma...
Eu preciso parar pra pensar, eu necessariamente não tenho nenhum ponto pra trazer aqui use case e não se aplicaria uma LAP pro usuário Mas acho que eu vou deixar anotado aqui Ah, eu acho que assim, pode ter use case, mas eu acho que aqui tá fora do radar aqui dessa... Desse ponto, né? Por padrão, né? É...
O padrão aqui na nossa esteira é, claro, é sempre uma lápis para o cliente, né? Uma lápis de algo para o produto, tá? Posso ter lápis de outro produto. Mas, é... Autoacting, né? Sempre é uma lápide, né? Isso tanto pra First Law, quanto pra reestruturação, tá? É essa regra mesmo. Claro, pode ser que a gente encontre algum cenário...
Algumas de case mais para frente, que precise fazer algo diferente, mas eu seguiria com a regra que é um para um, tá? Nesse momento. Boa!
Show. A gente estava conversando, Marcelinho, na semana retrasada, a passada, a gente falou dos steps, né? A gente chegou a fechar um... Uma reformulação dos steps com C-Flux? Não, de refluxo não. Ah, de refluxo. refluxo, não, mas o que que muda de step em refluxo? Acho que é só aquela questão do não step em si, mas o step status, cê fala?
Porque a gente só ia criar um novo lá de penenciar que a gente não combinou ainda qual que seria esse... Na verdade não, né? Desculpa, a gente já fechou, até que eu misturei as coisas. A entidade análise, a gente não fechou o nome que vai ser o penenciar.
Mas o Steppe a gente vai jogar como Pendi mesmo, quando eu reabrir. Ele vai ter tipo uma ligação com a análise e a análise vai ser o que vai dizer o status final, assim. Então, a princípio aí, do ponto de vista do... Na modelagem, a gente não testou ainda isso daí, eu tava puxando aqui já pra olhar essa semana aqui Mas não tem nada automático assim, falando, ó, essa...
Se o TESC derivou pra essa, ficaria a cargo do orquestrador fazer isso, né? Aí qual que é o mecanismo disso, né? Eu acho que a LAP não faz sentido a gente ter essa ligação porque é aquilo que... A gente fala, a lápia ela é genérica, ela não vai desenhar o processo, acho que o processo tem que ser desenhado lá dentro do orquestrador, se a gente fizer algo muito automático na lápia a gente vai acabar injeçando as coisas.
Bom, dos pontos que a gente tem de próximos cases, o Aurélio reforçou que a ideia é a gente tentar fechar o máximo de coisas. Fechar as coisas que estão abertas do que abrir novos temas, né? Vocês sabem dizer, Mati e Marcelinho, como que estão Vistoria, Renda e Residência?
O Vini já tá puxando lá, essa parte do back-end, aqui do nosso lado, né, de modelagem assim. Então, a parte de historia já tá no finalzinho, a gente precisa ver com ele como que tá no coro e não chega a acompanhar. E Vistoria também, o pessoal já está para liberar esse componente lá, então acho que nessa semana já deve entrar. Agora a outra parte lá fica um pouquinho mais extensa.
As de documento, porque a gente vai pelo caminho de seguir que nem biometria, sabe? Criando intenções. Isso, a intenção, né? Exato, então ele vai ter um pouquinho mais de mexida lá em auto-act lá no... para fazer essa intenção também, porque eles estavam indo, o time lá de trânsito estava indo no caminho de fazer tudo automático pelo componente, mas eu estava conversando com eles, como é que você vai mandar para o front-end uma coisa que é de back-end?
política de retentativa e tudo, então não faz sentido, é melhor a gente fazer que nem biometria A gente faz o back-end configurando tudo e depois o front-end só com esse DOI aí, só passa esse DOI e ele já tá configurado
Então foi só essa conversa ali que teve a mais que mudou, tá? Então o Dói hoje vai ser, ele vai ter mais uma capacidade, né? Então ele não é só documento da pessoa, ele pode ser residência, é isso? Na verdade ele já é assim internamente, o time de trust já fez isso direto Eu tava pensando assim, pô, seria legal se tivesse intenção, né? Aí eu conversei lá com aquele e ele falou, não, já existe É que a gente faz automático, é que foi a equipe que pediu pra mudar lá
E falou, pô, pra gente vai ser até mais fácil, né? Porque vocês fornecem só o DOI e a gente consulta Mas é essa a ideia, todo documento tem esse DOI E tipo, é um parâmetro que você passa a mais lá, inclusive eles iam colocar o mesmo componente, né? E aí também tem uma outra thread lá que a gente pediu pra quebrar em dois, pra não ficar confuso.
Porque, do ponto de vista de esteira, uma coisa é documento de identidade e outra de residência. seria melhor a gente ter componente separado, sabe? Eles tavam indo na linha de ter um componente único e depois fazer um lá dentro pra diferenciar qual que era. Achei mais complicado distor do nosso padrão aqui. Foi o que o Martin sugeriu, né? De da gente quebrar em dois.
Aí, como falei com eles lá, eles também vão... Mas só no front-end ou no back-end também? No front-end. No back-end, eu acho que vai ser a mesma coisa. Assim, do ponto de vista de API é a mesma API. Porque só muda o type lá. A intenção de biometria, inclusive, é o mesmo. Aquela, desculpa, de documentoscopia, aquele cadastro do Doyle é o mesmo. Entendi.
É só o do front-end mesmo, a granulidade que fica no widget, né, pra não ficar estranho. Mas esse é um bom ponto também, né, Aurélio? Acho que talvez, pelo fato de ter um back-end só, faça sentido ter um widget só, né? Não, não, eu acho que pode ser separado, eu acho, o... É que a gente não... Porque o principal ainda é o back-end, porque ele está amplificado.
Eu acho que uma coisa é assim, vamos criar, faz sentido criar, fragmentar, do tipo, um componente para documentar, um documento para renda, um documento para endereço, coisas assim. Mas o que não faz sentido é comprovante de renda de alto e comprovante de renda de consignado, sabe? Ah, entendi. Mas nessa linha aqui a gente tem que tomar cuidado. Isso a gente não deveria permitir.
Ah, legal. Perfeito. Ficou claro agora a divisão.
Exato. É, assim, a experiência, se precisar de alguma coisa, por exemplo, lá para alto eu quero uma experiência diferente, a gente vai deixar dentro do e-Direct, tá? É uma outra conversa que a gente teria também essa semana. Se eu tenho uma variação, alguma coisa específica, aqui dentro do vídeo a gente vai ter essa diferenciação e sabendo o que é o Product Type, esse aqui eu vou mostrar diferente a tela.
Boa, a gente fez isso até na Hub também, tá? Acho que você tinha perguntado da Hub, né, Renato? Essa semana inteira, passada, a gente trabalhou na Hub. E já tá nos finalmentes, assim, eu que tô plugando as coisas finais que a Mari e o Vini fizeram E aí, tipo, a tela já tá dinâmica, só faltam os detalhes de CSS mesmo
E testar mesmo o fluxo, sabe? O legal do end-to-end é que é possível agora eu parar em qualquer parte da esteira muito rápido, né? Aí eu consigo ficar criando leads. de teste, né? Muito rápido.
Mas esse não tá usando novelizada em sexta, né? É, ainda não. Eu acho que ainda não tá em prod, tá, Aurélio? Tô validando, vendo com o pessoal lá. Tem uma... vai sair essa semana, eu acho, daí. Tá, porque meu ponto é que, na minha opinião, tá, não vale a pena...
A gente converteu o componente de HUB para o novo Design System, tá? Pra validar, sabe? Eu acho que se for validar, a gente tem que testar no componente novo, né? Como a gente já fez, já fez, né? Tem que refazer, retrabalho enquanto a gente deveria estar focando em outras coisas novas. Ou seja, se surgir outro componente a gente cria.
o Sun Desert Station, mas acho que não vale a pena refazer agora pra validar se o negócio funciona É, beleza É que até o layout mudou depois da gente ter feito refinamentos também e aí a gente falou, então vamos ter uma V1 entregável agora com o layout antigo
E já tem uma V2 com um layout novo, sabe? E talvez... Talvez na V2 já faça sentido aplicar, Aurélio, qualquer coisa. Porque daí é uma mudança de layout mesmo, sabe? É, só tem que tomar cuidado pra não ficar testando ali muita coisa, sabe? É, coisas que já intrigou, né? É, porque...
Se tiver que gastar mais de uma semana pra refazer de um pro outro, né, a gente tá perdendo tempo aqui, né? Eu acho que não é... não que a gente não tenha o que fazer, mas... Tem que tomar cuidado para não entrar no loop de ser tester de algo que está incompleto.
Sim.
Beleza, cara, nas próximas eu vou trazer alguma uma pauta um pouco mais estruturada para a gente ir conversando sobre, acho que... Esses papos a gente vai, a ideia é a gente trazer ainda mais pontos médio e longo prazo para ir antecipando algumas decisões técnicas, então está aberto também se vocês quiserem trazer algum ponto, Math e Marcelinho.
Beleza! Esse é um bom canal, não necessariamente para você esperar aqui, né? Mas como se for algo mais exploratório, acho que vale a pena ir para lá. Acho que vale comentar, né? Aquele ponto que a gente estava conversando, né, Marcelinho, no Ipanso, de a gente criar um...
uma bateria de teste no orquestrador, né? Isso, esse é o ponto que eu tô pra pegar, eu já tava pra pegar na semana passada, só que foi, tiveram algumas mudanças lá também, que o time de restructuring precisou de ajuda na LAP, que era justamente a colocar contratos, informações de contratos na LAP. A gente fez uma discussão ali e eu puxei lá com eles, então eu foquei mais nisso.
Mas depois eu vou retomar aqui esse ponto do refluxo. Eu vou estudar em dois níveis de refluxo, né? Então um nível que é o primeiro que a gente vai entregar agora, que é só refluxo simples. E o outro que é o mais complexo, que é através de algum evento, ele causa um refluxo. Algum evento que não seja Step, relacionado a Step. Mas, por exemplo, na LAP, você trocou um Asset, ele gera um autorefluxo.
automática, né? E aí, esse estudo que a Aurélia falou era pra prover uma funcionalidade pra gente conseguir fazer esse tipo de teste, né? Um laboratório ali, né? Pra gente conseguir ver quais efeitos colaterais a gente vai ter nessa solução que a gente vai fazer.
e já aprender as coisas né é e aí sem aqui tá sem política sem interface né a gente que é só criar as step na é no orquestrador é o flow E, cara, pode ser um script, pode ser um script Python, qualquer aí, sabe, que fica fazendo request pra lápis, escutando, avança, pega, próxima, e vai trabalhando de forma randômica nos processos aqui de... até avançar o aspecto, sabe?
para conseguir testar esse foco, tá? E aí é que sem interface também, sabe? Sem interface em política ele é só step mesmo, né? Na verdade a gente já tem um script, tá? Que faz isso daí, olha ali, tem um teste de end-to-end que vocês chegaram a ver ali
É um simulate local SH e ele parece um DSL, né? Acho que dá pra gente evoluir ou esse daqui evoluir desse jeito que tá, ou... compartilhar aqui. Hoje a gente faz algo mais elaborado, mas aqui já dá pra simular, ó. Que a gente tem o endpoint de manutenção que simula isso. Então, a gente sobe local e já tem um que vai simular a lua application.
Ele só fica lá respondendo, mas ele não grava nada, esse é outro ponto A gente não consegue aferir o que deu depois de status, a gente precisa ficar pegando logs, então a gente pode melhorar isso aí Mas aqui já tem um post que a gente faz, e aí tem esse sign-out aqui, esse sign-out justamente manda o step e o type, então você vem aqui Para o arquestador, né?
para o orquestrador, então sai... Acho que tem que pegar o fluxo completo, sempre a parte da lápide, tá? Sem tocar no orquestrador. O orquestrador tem o flow interno dele e ele está interagindo com a lápide Mas é um script executando 100% a parte da lápide
Eu completo o meu status na LAP, eu escuto os eventos e os steps da LAP e vou tratando as próximas etapas assim, sabe? Onde eu tenho o orquestrador de forma transparente. Ou seja, meus inscritos não conhecem orquestrador, né? Por quê, tá? Porque eu acho que a gente precisa simular outro cenário do tipo. Cara, eu preciso mudar a lápide...
O acid. Cara, não vou reescrever diretamente o orquestrador que mudou o acid, eu preciso aplicar isso via LAP. Ah, eu mudei o person da pessoa. ou coloquei um garantidor, eu preciso fazer isso com a LAP e a LAP precisa notificar o orquestrador para fazer a mudança, então eu acho que...
com... a gente diria que fazer alguns clipes aí com foco na lápis, né? Claro, o orquestrador tá por trás, né? Entendi, mas é um teste em conjunto, então, envolvendo a lápis? É que eu tinha achado que era mais do orquestrador, do ponto de vista da gente testar...
a modelagem no orquestrador sabe e vai ser vai ser vai ser os dois tá vai ser hoje você vai servir para testar a modelagem do orquestrador, mas de forma integrada com a música Entendi. É porque esse aqui ele é focado no teste mesmo da modelagem, né? Então, tipo, ó, eu espero que mandando esse sinal aqui no final esteja concluído, né? Mas entendi, se a gente envolver a LAPI ali pra tratar aquela questão mais complexa, não precisaria mandar um sinal específico de...
simulando os outros eventos da LAP, né? Não, é, no final você vai completar alguma step da LAP, né? Esse que é o ponto, né? É que, assim, qual que é o problema de envolver a LAP? É que os sistemas vão reagir.
Então, mas aí... Mas aí, Marcelo, vale talvez a gente criar um... Um sandbox local, assim? É, não sandbox, sabe? Mas talvez um prototype de stage que é diferente pra testar, sabe? verdade, e aí a gente, isso não tá conectado a nada, nada deveria reagir a isso, sabe? assim, é uma ideia, tá? mas é...
Mas vale a gente estudar ele, tá? Meu ponto é porque o orquestrador vai ter que se comportar em outra... Outras alterações da LAB, que só enviar um sinal para o orquestrador não é o suficiente, né? Entendi.
É, eu acho interessante mesmo, porque aí a gente já testa até, inclusive, se não tem interferência externa de algum produto que não tá olhando o produto que tá aí.
Olha aí, olha aí, seria interessante. Mas, pegando o que você está trazendo, Aurélio, na prática a gente vai ter que ter uma regra... Qualquer alteração na lápide, quando o produto tá em cada orquestrador, o orquestrador vai ter que dizer se precisa executar alguma...
algum step de novo, né? é isso? isso é que assim, a gente tem algumas coisas que podem... cara, pensa que... Os componentes de plataforma, eles são crudes, conectado a lá, sabe, que são... Cara, eu alterei a renda da pessoa, né? Isso tá no impresso. Eu alterei o nome da pessoa e se tem impresso, alterei alguma informação do asset e se tem asset, e aí como que isso é vinculado no application?
Só através do ID. Ou seja, o orquestrador não sabe essas alterações. Como que ele sabe que alterou asset e person através de version? Se o version mudou, significa que talvez eu tenha que recalcular alguma coisa que depende de alguma informação. desses elementos aí, sabe?
Então, é muito nesse sentido aí, sabe? Ou, por exemplo, cara, mudou... É bem raro, mas mudou o proponente, mudou a pessoa, por exemplo, talvez eu tenha que refazer os dados bancários porque os dados bancários não fazem mais sentido. Claro, não é que a gente vai ter, mas eu acho que faz sentido a gente testar os comportamentos que é na alteração desses elementos aqui.
Mas aí isso fica dependente da modelagem do produto ainda, né? Se a pessoa quiser colocar, beleza, a gente recomenda usar dessa forma, mas se não quiser, não faz. Isso, isso. A gente vai ter modelagem, vai depender da modelagem do produto e tudo, né? Eu acho que é assim, mas é testar as fronteiras, cara, até onde vai e até onde não vai, né? Isso, não fechou. Aqui, só para atualizar, eu estava falando para o pessoal aqui do...
mudança lá também do outro assunto, lá no Application, no Timing aqui que eu tava pegando pra destravar o Felipe aqui que eles estavam querendo lá, só vou colocar que foi combinado com ele.
O que que aconteceu aí? Teve... eles mudaram... eles mudaram a assinatura dentro do Microsoft Toolkit. De Restructuring, o Type ele mudou de Restructuring para Refining, o Operation Type Então é mais Refining, Operation Type, mas não tem ninguém lendo isso, então tá de boa
Aí eu vou só mandar lá, o pessoal já aprová-lo. Porque aí o que acontece, quando eu fiz o bump na LAP, ele vai quebrar a LAP, mas ninguém tá usando. Isso, mas também tem aí o... a serialização do platform edi e isso é porque o objetivo aqui era pegar o a serialização do platform edi porque hoje é quando ele
serial, ele desserializa, na verdade é assim, ele, quando ele serializa, ele serializa a versão string. Esse é o correto, quando você versionaliza, ele deveria ter string só, né, lapxpto, né, o IDO, enfim. O problema é que ele tava se realizando num objeto, sabe aquele objeto lá que é... Acho que o Renato tinha falado sobre esse programa. Isso, em débitos?
Eu lembro que é de letra. Né? Então, tá, tava separado em vários lugares. Aí, o que que eu fiz? Lá no e eu fiz esse ajuste pra ele sempre se realizar com string. Mas também, na verdade isso eu já tinha feito, eu acho Mas o que acontece, na hora de você descer a lisa Pode ser que tenha caras antigos que ainda estão naquele formato ali de objeto Então eu coloquei também um...
uma descerilização para ele aceitar esse objeto também, entendeu? Mas, cara, a gente usa a plataforma IG massivamente, acredita-se aí, do TukTik, não é uma novidade, né? Tipo... E quase todos os locais, inclusive, praticamente todos os locais que o Patrofal Medi tá sempre com um string correto, né? Eu só vi esse caso na LAP, desse caso aqui que a gente tava testando, né?
que ele tá serializando um objeto e não uma string, né? Isso, esse prefix identifier, né? Isso é que acontece, na verdade, é porque assim, o que que tava sendo feito? Na mão aqui, tinha inserido isso, só que isso daqui só pega se você tiver usando o JSON...
seasonal mapper, só que quando a gente entra para umas coisas mais customizadas que nem o temporal, aí não funciona, aí a gente teve problema, por exemplo, no temporal. Ah, foi só no Temporal isso? No Temporal, e qualquer um que queira customizar isso Por exemplo, se você pegar isso daqui e mandar pra um SQS ou um Kafka, também vai dar problema Pelo que eu entendi ali na...
Se ele não usa o Jackson mesmo ali, ele dá problema, isso aqui foi exclusivo para o Jackson. Aí dessa forma que eu ajustei lá, agora você consegue registrar esse mesmo cara. Nessas ferramentas aí customizadas, só que eu tive que só fazer um fallback para ele... Vamos supor que já esteja assim, certo? Se ele receber isso, ele também desentende esse formato estranho aqui para...
para poder transformar no Platform AD, tá? Beleza, entendi Só que aqui, a treta que deu aqui é que quando eu fiz esse bump aí ele carregou outras coisas aqui, porque ele estava bem desatualizado E aí quebrou essa versão aí, eu só tava confirmando com eles lá se tinha problema, né? Mas eles falaram que tá de boa. Então, eu vou subir.
E também ninguém tá consumindo ainda de restructuring, então acho que esse é o momento. Senão a lápide vai ficar num formato e depois quando você vai ver, tá em outro.
Mas eu acho que no geral foi isso, tá? Não, valeu!
Boa.
Fechou? E aqui são os novos steps que a gente vai criar, tá?
E como que ficou esse tema de diversão, Marcelinho, a gente ouviu alguma PR, né, de diversionamento do Temporal? Boa! Posso dar uma olhada a SYNC também, mas não sei se... mas é um ótimo ponto teve essa mudança também tá tava muito confuso da forma que tinha definido é aí eu conversei com o vini lá né para
Eu tinha escrito já a história e detalhei com ele e eu acho que ele já até terminou Mas basicamente a gente simplificou a forma como o Tempro usa como se fosse um parzinho, tá? De... E aí tem uma doc aqui que explica, tá? Deixa eu passar o link aqui pra ele pular as fotos.
Ah, ele fez o merge em 7 minutos ali, eu acho. Ah, foi... ah, é... foi recém. Ah, é verdade, ele ia segurar pra segunda. Boa. Tá em... tá em closed ali, né? 138 closed. é que esse aqui ele colocou no crédito, na verdade é o seguinte né, esse aqui ele colocou no crédito caro, mas ó dá pra ver
O que que mudou? Antes era assim ó, era complexo ó, tem que aprender no tempo, ó. Workflow, GetVersion, aí tinha o nome da mudança e a versão 1. Cara, tem que estudar templo pra entender isso aqui. E achei ruim essa abordagem. E aí a gente falou, pô, por que a gente não muda pra uma pegada tipo fit flag?
Não precisa ficar determinando esse valor um aqui, isso daqui é mais avançado do que o tempo mega flexível, né? Então abstrai um pouquinho, então a gente fez um negócio mais simples, ó. É como se fosse uma feature flag. Então, você vem aqui, a única coisa que você tem que registrar é esse cara, isso daqui de registrar é só pra ele gravar no workflow, se tá ou não com aquela versão.
Porque depois a gente consegue ter a facilidade de procurar via interface Se ele ainda tem versões nessa, né? Essa é uma deficiência que a gente tinha antes E ele passa a usar assim só Então, ao invés de fazer if, version, etc, você faz workflow, version, é a nova versão dessa mudança e você aplica, você pode fazer o if e o else. Então, fica mais simples, né? Você só declara aqui...
declara aqui, no register, e depois você faz o if embaixo, automaticamente, ele já infere para você. No próprio isnew version, aqui por baixo dos panos, ele já bate lá... E se ele não tem, ele marca que, olha, não estou nessa versão, entendeu?
É assim que funciona. Tá, e aí se eu tiver uma pessoa que tá na metade do fluxo de uma versão, e aí de repente eu coloquei uma step nova? Se você colocou uma Step nova, tem que abraçar com esse novo aqui, então você chega aqui, cria uma nova constante aqui, descrevendo o que é a tua mudança.
E coloca essa const aqui, e aí você vem aqui e registra essa const aqui, e aqui embaixo você só faz o if onde você precisar. A ideia é que aquele IF, isso já funciona lá no Temporal, aquele IF que faz a marcação, entendeu? Tipo, quando chegou naquele IF, ele vai lá, ele marca, ó, se eu não tô em modo...
replay, eu vou lá e marco que beleza, eu já nasci nessa versão. Se ele tá no modo replay, aí ele não marca, ele só fala assim, olha, eu não tava nessa versão. É através disso que ele consegue chavear, então fica bem mais simples, né? Você acha que esse arquivo não vai ficar muito complexo com o passar do tempo?
Tipo, com muita... com muito if, talvez, no futuro. Se demorar muito, sim. Se demorar muito pra... Pra remover a footer flag. É, entendi. Mas a outra opção que a gente teria é fazer rainbow deploy, que aí eu acho que já tá fora de cogitação Que é tipo, fazer que nem o blue-green, só que blue-green a gente não mata pod conforme vai...
fazendo deploy novo, vai criando mais pode, mais pode. Entendi. Mas aí tem outras complexidades, tipo, o Cliditas não suporta isso, enfim. Acho que a gente não tem muito como fugir por causa dessa questão do temporal, né?
É só pra falar que teve isso também, é verdade. Foi tanta coisa essa semana que... Boa. Fechou. Fechou, né? Pronto. Ó, do lado do front-end, eu criei uma dashboard no Datadog pros widgets, baseado num artigo que eu vi dele, de como gerenciar os micro front-ends lá.
Achei bem legal a dashboard, acho que tem pontos pra melhorar ali, alguns novos widgets pra colocar Mas é legal que dá pra ter uma visão geral de todos, né? E aí é legal, se algum aconteceu um erro, a gente vê no gráfico A long task ali também é uma request que mais demorou para fazer ali também, a gente consegue clicar e ver ela também. Uma curiosidade, Marcos, ali no widget a gente está usando uma única instância do Datadog para todos os widgets?
Isso, é, no Idget a gente não tá usando nenhuma instância, a gente usa um plugin do Vite, cara, do Datadog, que ele injeta uma função auto-executável ali Ele aproveita a mesma key e todos os processos do root, né? Isso, do root, só que aí ele tem uma particularidade que é o quê? Ele manda o service e a version única do widget.
Então foi por isso que eu consegui criar essa dashboard, entendeu? Porque eu disparei eventos, e quando o Widget dispara eventos, é enviando o service dele, que é o nome dele mesmo, né? Então é Customer Journey, Weedgate, Off-Rap, por exemplo E Aversion, né? E aí é legal que a gente consegue filtrar isso
Achei bem legal essa visão mais macro, ficou bem bacana. E sobre tarefas no lado de front pessoal, eu criei algumas e já estou atacando. A ideia é atacar uma hora por dia no meu dia. para ir melhorando algumas coisas que eu vá anotando, tá? Por exemplo, muito back-end pegou o projeto e às vezes ele não tá com o preader ou o srint ali instalado no VSCode dele, né?
E aí eu fui criar o widget da Hub e ele, o script gerador lá, né Aurelio, ele executa um comando de formatter ali, né, também, pra ver se tá tudo certinho. E aí, tipo, deu duzentos e poucos arquivos alterados, né? Ou seja, alguma coisa está fora de padrão ali. E aí, qual é a ideia? Colocar um husky, um pré-commite ali.
pra já formatar isso e aí não precisa instalar nada, sabe? Pelo menos fica alinhado com todos. Mas lá no back-office a gente roda isso aí no CI, isso não passa. Isso não passa, né? É, porque a gente vai iniciar ele. Isso faz parte da bateria de teste, né? Tipo, build, build20, teste e formato. São os 4 comandos que executam.
Ah, entendi. Eu esqueci de colocar isso aí lá no CI, então, a parte de formatter Porque aí mesmo que a pessoa não rode, o CI quebra Eu ouço se tem alguma coisa errada, eu preciso ajustar minha máquina e resolver isso. Entendi, boa. É... Ou... É, boa. Tem essa solução, mas tem a solução do Rusk também, que eu acho bem válida. Porque daí ele já...
Se fez o commit ele já formata ali Eu só não sei se ele vai fazer o commit Ou se ele faz o commit depois de ter os alterados Eu vou testar isso Senão fica uma experiência ruim também É, o Haskell vai fazer o seguinte, você vai fazer um commit, e ele vai rodar o formato, e aí esse formato é que falha em si, né, ele...
Ele vai pedir pra você fazer um segundo comitê. Um segundo comitê, né? É, esse é o problema. Talvez a pessoa não se... não se... sabe? Tipo, a IA não vai... É quase que automático, tá? Mas é... Ai meu deus, boa. Bom, beleza, eu vou testar, mas a princípio é isso, assim, conforme eu vou achando coisas no lado do front-end eu vou cadastrando e atacando, tá, galera?
Tem um link de preview também, mas aparentemente tá tranquilo por hora.
E eu acho que é isso. Não tá um gargalo muito grande, sabe? Tipo, nossa, todo mundo quer usar stage agora. Talvez quando a estruturação entrar, acho que talvez... Queiram usar, né?
Eu fiz também alguns ajustes nos monitores, tá vendo que agora tá pipocando em staging lá Era o monitor de DLQ que tava quebrado, só que a gente não viu porque ele ficou lá atrás aberto e nunca foi resolvido Aí eu coloquei para reanotificar. Esse ajuste aí também, para não passar despercebido para a gente aí. E isso é no CRD, né Marcelino? No CRD, tudo centralizado no CRD agora, a gente não faz nada por fora.
E aí eu também coloquei uns do temporal, tá? Agora a gente tem mais métricas de temporal rolando ali. Mais não, né? A gente não tinha antes. Agora a gente passa a ter. Tá bom, eu vou mandar esse PR e depois tem mais um segundo PR ainda que eu vou mandar
Aquele PDF é muito legal, cara, com os alertes também. Ah, isso Marisa, né? Quando eu agendei lá, isso aí foi manual, tá, Renato? Toda segunda-feira ele coloca um sumário de todos os alertas, aquele modo report, que você faz manualmente, o Leitadog. Aí eu apontei para aquele padrãozinho do Leitadog e só da gente definir nosso...
Nossos alertas que o tribe é core component, ele vai aparecer ali Depois a gente pode refinar isso, tá? Porque o core component é bem abrangente, aí pode ser que pegue muitas coisas Mas a gente pode ir vendo. Por enquanto só nós temos esse tribe core componentes aí como time. Então só os nossos estão aparecendo. Boa. Daqui a pouco a gente vai ficar.
O corcunponente inteiro, né? Os bobeados. É, não, cara. Até fogo eu não uso muito o tiro, tá? Então, já deixa assim, né? É, não se apegue, tá? Porque... As tribes são dinâmicas, floridas. Existe hoje, mas não existe amanhã. É tipo... Como é aquela teoria do gato lá, se você olhar, se você estiver observando, já não é mais.
Caraca, como eu ia falar disso aí? O gato de Schrodinger. Hã? O gato de Schrodinger. Eu acho que é esse a teoria. É, Schrodinger, é isso mesmo. Nossa, que nome bonito, cara. Então, dependendo do... assim, sempre existe. Sempre está daquele jeito, mas se você olhar, já não existe mais. Ela mudou, ela colapsa para algum dos valores. É que eu achei confuso demais a explicação, né? Mas a grosso modo é que a partícula é tão pequena que quando você for medir...
Você vai acabar encostando nela e ela vai colar pro saprão com valor ali. É igual a nossas coisas aqui, se você observar muito ela, ela vai mudar. desse jeito boa valeu galera tchau tchau acho que é isso valeu galera

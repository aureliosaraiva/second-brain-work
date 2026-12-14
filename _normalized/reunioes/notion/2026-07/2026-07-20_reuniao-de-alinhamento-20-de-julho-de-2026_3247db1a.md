---
title: Reunião de Alinhamento - 20 de Julho de 2026 ‣
date: 2026-07-20
datetime_madrid: "2026-07-20 15:05"
datetime_brt: "2026-07-20 10:05"
source: notion-meeting-notes
notion_page_id: 3a3ed3be185b8047be0ef1cf3247db1a
notion_url: "https://app.notion.com/p/3a3ed3be185b8047be0ef1cf3247db1a"
series: Alinhamento Semanal
type: Alinhamento
language: PT
topics: [Nova esteira, AutoEquity, Backoffice]
people: []
has_summary: true
has_transcript: true
transcript_words: 9669
raw: _raw/reunioes/2026-07-20_reuniao-de-alinhamento-20-de-julho-de-2026/notion-3247db1a.md
raw_id: reu-2026-07-20-reuniao-de-alinhamento-20-de-julho-de-20
---

# Reunião de Alinhamento - 20 de Julho de 2026 ‣

## Resumo

### Tarefas
- [ ] Revisar e aprovar PR da lista de motivos de formalização
- [ ] Simplificar proposta de edição de endereço e entregar esta semana
- [ ] Refinar e desenvolver solução para política de contratos Greyzone esta semana
- [ ] Concluir tarefa de atividade profissional
- [ ] Kido revisar PR de Assets relacionado à atualização do Kong v2.0
- [ ] Finalizar documentação para o time de design sobre migração do novo design system
- [ ] Continuar desenvolvimento do widget da HUB com IA para pendências
- [ ] Mari continuar desenvolvimento de front-end do refluxo da HUB
- [ ] Gustavo conversar com Erika sobre layout de edição de endereço
- [ ] Definir se endereço home será priorizado no resumo de proposta
- [ ] Ronaldo fornecer feedback sobre novo dashboard de etapas
- [ ] Renato compartilhar discussão sobre unificação de dados de person
### Progresso
**Workflow e Flags**
- Task em Code Review para não enviar leads antigos para fallback
- Modelagem de reflow no workflow em desenvolvimento - loop até rejeição não retentável
**Developer Hub e Infraestrutura**
- Developer Hub agora renderiza diagramas Mermaid com preview
- Atualização de workflows para apontar para DevExperience ao invés de CI interno
- Ajuste necessário no Kong v2.0 - apenas Assets será impactado se não corrigido
**Dashboard e Monitoramento**
- Dashboard de etapas alterado com visão ampliada usando logs
- Descontinuação da jornada antiga em breve
**Edição de Endereço**
- Estudo completo compartilhado no canal com soluções propostas
- Proposta mínima criada para permitir leads permanecerem na esteira
- Discussão técnica sobre layout e uso de endereço home vs múltiplos endereços
**Dados Adicionais**
- Primeira parte do BFF em Code Review
- Segunda parte em desenvolvimento
**Biometria Mobile**
- Investigação de falha no mobile (carregamento infinito)
- Time de Restructuring analisando o problema
- Problema é intermitente, pode estar relacionado a perda de pacote TCP
- PRs abertos para reproduzir ambiente local
**Redirecionamento de Usuário**
- Desenvolvimento em andamento, quebrou em Stage
- Analisando diferenças entre Stage e ambiente local
### Bloqueios
**Meta de Conversão Q3**
- Time está com menos de 10 contratos no mês, meta era 55 (1% do objetivo)
- Conversão baixa no final do funil - leads sendo descartados por política de contratos, impossibilidade de editar endereço no back-office, e renda instável
- Entrada de novos leads está sendo segurada até resolver descarte no final do funil
**Modo Guerra Esta Semana**
- Semana declarada como "modo guerra" - foco cirúrgico nas entregas críticas
- Reorganização da tribo CJ2 para focar em frentes de maior alavanca
- Mudança de roadmap em Trust para apoiar as entregas
- Janela crítica: entregar esta semana para colher resultados na última semana do mês
**Desafio Técnico - Política de Contratos Greyzone**
- Criar tarefa que não apenas conclui, mas tem mesmo peso que aprovação de política de contratos
- Direcionar casos Greyzone para time de formalização com ação manual
- Definir quais insumos formalização precisa para tomar decisão
**Sincronização de Dados Person**
- Edições em painel de person não refletem no resumo de proposta porque versão da person não está sendo atualizada na LAP
- Volumetria alta de edições de person impede escuta de eventos
- Múltiplos pontos de edição (back-office, front-end, leadform, API) dificultam gerenciamento manual
- Necessidade de abstração para atualizar LAP automaticamente em cada edição
**Definição de Endereço**
- Incerteza sobre qual endereço usar (home vs work) no resumo de proposta
- Atualmente pegando por ordenação, não por type
- Layout proposto copia componente de person, mas precisa simplificação para LAP
**Filtro de Documentos**
- Task antiga de filtrar documentos pode ser cancelada - problema não retornou
- Discussão sobre permissionamento foi despriorizadamente
**Recursos e Alocação**
- Kido será alocado para projeto com time da Nalu após esta semana
- Férias do Kido semana que vem
**Políticas de Isenção**
- Discussão sobre melhorar isenções de vistoria (Car Big Data) ficou travada com time de risco
- 30% dos leads são aprovados antes do Car Big Data
- Responsabilidade de melhorias está com motores, não passa pelo time

## Transcrição

O meu teclado entrega que eu sou gamer, porque o... Nossa, que teclas, 40 reais, hein?
O do teclado da Microsoft, um Comfort 5000, a tecla dele é R\$ 30,00 no MercadoLivre. Eu acho que é o kit inteiro, né, não? Não é, é avulso. Você comprou por letra e eu também achei que era tudo. E o meu entrega que eu sou gamer, né? Porque o ASD já desapareceu.
O W tá sumindo e o E já tá indo de arrasta também.
É, eu tô no modo intuitivo aqui também, não tá funcionando, né? Contra o C, ó. O C já morreu aqui no meu.
O CTRL, o ALT da esquerda já sumiu completamente, os da direita tão, cara, parece novo, hein?
Pois é, né? Usando a direita, eu acho que dá pra clicar, né? É tudo entendendo. Tem o Ctrl e o Alt grande aqui, né? Que é a 2R, que ele tem aqui. Nunca clica, tá inteiro aqui. O meu eu acho que é igual, dá pra trocar, boa ideia, dá pra trocar da direita pra esquerda aí, você ganha no teclado não. O meu não é igual, ele é curvinho. O meu, cada tecla é única.
Porque ela tem tamanho diferente Caramba! Aí lascou! Mas acho que é um pouco da magia dele, né? Porque ele é meio curvo
Ah, mas só se eu comprar outro, comprar um mecânico, tem uns mecânicos tão legal, o meu não é mecânico. Nossa, esse aqui é muito bom.
Mas ai vem 42 teclas né, pra você ter uma referência.
E quanto para um teclado novo aí, que eu comprei do zero? Você comprou do zero? É 300 euros. Mais ou menos a taxa de importação. Você tá comprando aonde? Vem da Ásia. Não, mas... Você paga a taxa. Se você for numa loja, você sai da tua casa, vai numa loja e compra um teclado ali. Trezentão?
Não, não, mas aí... Nem achamos, não achamos. Você acha, mas não é esse. Tá, tá, tá. Não sei se é melhor ou não. É, não é esse, eu tenho esse aqui, ó. É Aurelio e Edíthio Olha que legal O Renan perguntou algo mais genérico É, eu tava Eu tava olhando pro meu Eu perguntei olhando pro meu
10 euros você pode comprar um teclado consegue pagar em euro Aurélia? eu uso esse aqui da Redragon cara, muito bom, mecânico paga pra tudo certo perguntei se o Sérgio te paga em euro, se ele paga em euro tá de boa O anúncio do meu até cancelou, eu acho que o cara deve ter ou desistido ou vendeu tudo. Aí eu não sei. Mas eram uns 30 reais, eram 20 e poucos 30 reais cada tecla. Tá no anúncio, tecla anúncio, você escolhe a tecla.
Caramba, aí tem cotação de teclas, tecla mais cara que a outra. Pô, acho que não tem outro lugar pra comprar. Bom, se vocês quiserem, é desse aí, tá?
Você sabe quando a empresa tem, sei lá, uma startup que trabalha com uma empresa que tem o logo da empresa embaixo? Nesse site vai aparecer a Orega e o Saraiva. É. Chega no cômodo do lado, ali é só as impressoras 3D, torando.
Caraca, que teclado doido, velho. E você acostumou, moleque? Tranquilo? Ah, eu tô aprendendo muita coisa ainda. É estranho, né? De vez em quando eu tenho que reprogramar o teclado. teclado mudando alguma tecla de posição não tá faltando tecla não cara parece que tem menos tecla nesse teclado tem menos? pela foto de repente acho que ele não tem um acima de dois né
É que na verdade tem menos tecla em si, mas...
com 6 camadas de teclas caraca velho eu já senti falta do meu ctrl c, ctrl v, ctrl z não to enxergando o ctrl ali Eu tenho o ctrl e o ctrl c e o ctrl v, né? Mas, tipo, só não tá escrito. Eu sei que a tecla é o ctrl. É assim. Em qual camada é o ctrl, né? Aí também tem que saber. Então, na primeira camada.
Mas tá a hora, ele vem com mouse ou é um mouse a parte aqui, aquele mouse bolinha de girar? É, acho que é a parte, viu? É a parte? É a parte, é. Tá a hora. Eu já pensei em comprar um. Comprar um mouse na China desses aí tem uns que é interessante o preço já O meu teclado não dá o suporte a esse mouse aí, né?
Pô, mas bem louco o teclado, hein? Os vídeos dos usuários que tá todo mundo feliz usando, cara. Todo mundo aprendeu a usar. Não, tem uns reviews de uns caras que são especialistas em teclado, né? Caraca É, eu já tinha visto esses modelos esplitados assim, né? Interessante E aí fica mais confortável mesmo, né?
E é mais fácil você trazer a mão para cá, do que ficar levando a mão para lá. Sim, é mais ergonômico, né? E eles são independentes as duas partes do teclado.
Como diz o Vinny aí, cara, venderam o quebrado, não sei, cara, venderam o quebrado. separado certinho. Mão esquerda, mão direita.
é de dedê, vai teclado é de dedê ai porra, vamos porra, vamos não o chão é o teclado Vamos passar pelo board, que é um teclado bom, aí, ó, vem me enxergando
Você está falando, menino? Você está mutado. Ah, desculpa. Não, zuei que eu vou... Como está todo mundo com teclado legal, eu vou trocar de assunto, abrindo um board aqui, porque eu uso teclado notebook. Inclusive, Renan, talvez eu pedir pra trocar, cara, porque a tecla não tá voltando. Aí eu digito um C e aí vem 20C, ela tem que voltar apagando, aí eu vou ter que...
Aí eu não vou comprar um teclado porque eu não tenho o hábito, então talvez eu tenha que trocar de Macbook. Boa! em que prazo eles conseguem trocar, né? Exato. Fechou. Vamos lá. Então, aqui comigo, em Code Reveal, eu tô com uma test que ele... para não mandar para fallback aqueles leads, aqueles leads mais antigos, né, que ainda estão ativos ali, que ainda estão com a lápide ativa, porque daí, uma vez que a gente descartá-los...
Todos os leads Workflow ativo já fazem parte do rollout aí da Vistoria, Renda e Residência do PecOffice. E com isso a gente já pode desligar as flags do workflow. Então, faz parte de dar uma manutenção no código para não ficar com muita... com muito change.js ativo, né? E essa outra task aqui em desenvolvimento é a task para... apesar que o título aqui está estranho, mas é... é a task para modelar o reflow no workflow.
Então, quando eu receber uma testa de um backoffice reject e tem um resolution type do tipo custom, a gente vai ter que fazer o mesmo processo, né? Então, esperar o cliente submeter, abrir a testa de backoffice... e esperar pelo resultado. E por enquanto, aqui na descrição, a ideia é que isso fique em loop, até que, em algum momento, a test back-off seja rejeitada com um motivo que não é retentável.
Mas por enquanto o Workflow não vai ter limite. Se a gente ficar rejeitando, por um motivo, o Resolution Type Custom, o Workflow vai ficar ali em loop. Fechou? Passar pro Google então.
Beleza, essa que tá o Reddit Prod é a lista de motivos ali, que o pessoal tava, tinha muita formalização, tava ainda com algumas dúvidas ali, entendi que agora eles avançaram um pouco mais. E aí, tendo o ok deles, eu já faço a subida do PR que já tá revisado ali, já com os aprovos. A outra é da parte lá de editar o endereço, né, pra tornar...
os leads ali com a possibilidade de permanecer na esteira e não serem rejeitados ali na tarefa de... de back-office, eu coloquei o estudo ali no canal já, uma visão mais resumida, uma visão mais completa ali do que eu consegui fazer de estudo, com as soluções propostas ali, os caminhos e também já
coloquei uma proposta mínima, com a criação do card ali, da tarefa já para deixar um encaminhamento de solução já meio que... pré-definido e engatilhado ali, aí se vocês puderem dar uma olhada ali tá, a gente vai falando no Async. O, você consegue gerar um PDF rapidão cara, pra mim? Porque eu não tô no mesmo org, aí eu não consigo abrir o artefato cara.
Valeu, queria dar uma olhadinha.
Na sexta-feira eu mandei aquele do Developer Hub lá, então agora tá renderizando o diagrama Mermaid, já tem o preview. Só um ponto de atenção, se vocês colocarem algum repo novo, forem usar o Mermaid, é... tem que colocar no mkdocs lá uma configuração, tá? É só copiar do orquestrador, tá? Porque nós já tem isso.
Então no repositório você precisa pedir para o plugin rodar, tá? Mas teve... tive que fazer esse ajuste lá no Developer Hub porque ele não estava renderizando mesmo com esse pedido ali, né? Bom, aí, na sexta-feira eu saí abrindo o IP aí, pegando coisas antigas, porque meu token tava pra vencer dia 18, quando eu tava de férias, tava com um monte de token acumulado lá.
Então, aí você vai acelerando um monte de tasks, tá? Então, uma task é essa do Kong, que tá ali embaixo. Aí depois eu vou até ver se... Qual que é a ideia dessa do Congue? A gente precisa fazer um ajuste ali porque o Zanon até colocou lá que ele fez uma atualização do Congue
ali, uma versão v2.0 do Kong, e isso afeta PEFs lá que não estão explicitamente falando o acesso para qual usuário dentro do plug-in de JWT, tá? Pelo que eu vi ali, só o Assets que vai quebrar a introdução se a gente não corrigir, tá? E aí tem um PR aberto justamente pra corrigir essa parte aí de Assets, tá? Ele ia pedir até uma ajuda depois do Kido.
para dar uma olhadinha nesse PR ali, para ver se faz sentido, tá? Bom, do JWT é isso, né? A Instame já teve que até mandar uma correção ali também, né, Mati? tava quebrando também até esteja um frontinho de nosso né mas eu acho que em prod não vai ter problema acho que já tá ali bom e precisar revisar ali só esse daí de pródiga
É uma boa, é a dashboard pós-logado na web, né? Ela realmente quebrou lá o graficuel, né? Tem que ter que ver lá um contexto específico lá, né? Era logado
é então você pode dar problema a gente tem que tomar cuidado com esse bom o outro que esse de cima aí é esse aí é um pouco mais a longo prazo tá aquele negócio da documentação da ipi da lua application para tem uma visão um pouco mais além de semântica onde colocar o que a cidade já tinha falado na outra dele e o de cima é uma a falha da biometria a gente tá com uma...
O time lá de restructuring pegou essa falha aí, eu cheguei até a comentar também, né? A gente precisa entrar mais no detalhe ali do que que tá acontecendo, tá? Basicamente no mobile lá não tá funcionando bem, a biometria fica congelada com o esqueleto carregando infinito.
Então a gente tá olhando pra isso aí, tá? Esse comportamento foi visto, Marcelo... Marcelinho, antes do... Da gente trocar pro... Pro MFE novo? Cê sabe? Porque o pessoal acabou de atualizar, porque antes esse caso aqui era aquele a gente adaptava de benefícios Aí o pessoal portou, mas é recente esse porte
para estrutura da MFA. Não sei se pode ter corrigido, tá? Se você conseguir simular ou confirmar se é recente. A gente percebeu dia 16, né? O que é, Renato? Desculpa. É, semana passada, né? Inclusive, na semana passada, a gente já conversou. O Renato comentou de eles terem trocado fornecedor, e eu comentei que eles trocaram, eu sabia que eles trocaram a tela, mas não o fornecedor. Só que a gente pegou alguma gravação, que tava lá o único, na gravação do case final.
Esse tá único já é o fornecedor novo, né Renan? Isso. É? Boa. Então acho que eles fizeram as duas mudanças já, tá? Trocaram... Pode ser a opção de um fornecedor diferente e tem a opção de ser a mudança pro Weed. o projeto do Whindersson. Acho que ambas foram feitas ao longo da semana passada. Esse é um ótimo ponto, tá? O do mobile, pelo que eu entendi, é sempre esse outro aí da único, né?
Tá carregando lá. Quer dizer, a mobile que você fala é aplicativo ou app mobile? App mobile com WebGU dentro. Ah, no app então. Ah, no app. O fluxo de top-up vem de um banner, que aí abre uma webview lá nossa, entendeu? Do nosso fluxo. Tá. Ah, entendi agora. O pessoal de... Reestruturação. Reestruturação ali tava pedindo pra pegar esse programa. Exatamente. Aí escalou legal o programa. Eu escalaria pro time do app também, tá?
Porque o webview pode ter alguma influência ali também. Não. É cabuloso o negócio. É mais como a nossa aplicação comporta mesmo. Mas eles já viram também. O time de Trust já chegou a analisar e falaram que não tem problema no carregamento lá. no caso da webzine eu não tenho problema. Isso, assim, tem alguma promessa silenciosa do nosso lado, é isso que a gente vai entender aqui. É que na minha cabeça é tipo, se eles acessarem pelo app.
E se eles forem com o navegador no mesmo celular e o navegador funciona e o app não funciona, é uma integração do app Se o navegador não funcionar, a gente tem um problema maior, porque qualquer usuário final que está usando o navegador no celular também teria problemas
Então, mas é intermitente o negócio, não é assim, ah, nunca funciona. É, é intermitente, é muito sério. É, então parece ter relação com perda de pacote, mais baixo nível, alguma coisa de TCP. E esse bando é o maior que a gente tem, assim, é muito grande Será que... eu ia escrever um ponto, será que é exclusivo do Mobile? Talvez a gente perceba no Mobile alguma característica, mas...
Bom ponto, não é exclusivo. Eventualmente acontece no web.
Inclusive pode ser algum motivo de drop também, a gente precisa olhar, né, porque o cliente tem uma reconexão no estado e isso tá influenciando também, né. Mas esse é o pacote da análise, tá? Aproveitando esses tokens lá que eu falei, aí eu gerei aqui um ambiente, tem um monte de PR aberto aqui meu, eu vou parar ali e olhar se a gente consegue reproduzir, tá? Teoricamente, um desses PRs aqui, eles conseguem reproduzir local, assim, ele consegue...
perturbar o ambiente e a gente consegue testar local até no browser, tá? Sem depender do mobile, que a gente vai validar.
Bom, acho que é isso.
Eu ainda estou seguindo com o desenvolvimento dessa tarefa para fazer o redirecionamento independente de qual usuário escolher. Na sexta eu testei em Stage e não deu certo, ele quebrou Aí eu tô analisando pra ver qual o problema, qual a diferença entre Stage e o local E em paralelo também eu tô dando umas pausas pra eu conseguir finalizar a documentação pro time de design Pra questão da migração do novo design system, que eu preciso passar pra eles também
E é isto.
Boa pessoal, do meu lado ali o Idget da HUB, a IA que já girou o layout referente a penências pra resolver né Eu acabei girando uma skill também com ela pra ela tentar documentar os processos e as coisas que eu falhar a gente gravar. E aí o que eu tô fazendo aqui agora é basicamente quando tem mais um cenário de refluxo, tem um slider.
E aí eu tenho que informar pra ela que vai ser um slider Aí vamos ver como que ela vai codar isso Cuidado pra ela não baixar os plugins bizarros de slider aí É, quero só ver como ela vai entender que é um slider aqui agora, esse é o desafio E resumo é isso, acho que já tem todo o layout pra pendência, to trabalhando no mocado ali, o Vini falou que também já tá adicionando...
Quer dizer, não falou ainda não, falou e já não lembro mais, caraca. Tá, pô, vai ser a informação ali na Step, né? Isso. E... Não, é isso. O de cima tá aí faz um bom tempo já, pessoal, que é filtrar os docks lá, a gente tem que resolver isso aí, acho que cancela mesmo, né?
A gente ficou, a Tati ia puxar eles ali, e a gente não puxou essa conversa ainda, tá? Aham. Por essa questão aí. Porque a gente tem esse cenário em que um time gostaria de ter acesso aos nossos documentos, tem um cenário que o outro time, tanto faz, então não se interessa.
E a gente, na verdade, tava pensando muito mais em permissão. Quem deveria poder ver determinados documentos e quem não deveria. Legal. Talvez o filtro que eu fiz ajude nisso. Talvez a gente pode escalar, entendeu? para algo que ajude com o filtro linkado a permissionamento, né? É, eu tô menos preocupado porque hoje os que têm acesso é risco e formalização. Em teoria são times ali que normalmente têm acesso a esse tipo de informação já.
Tassos do cliente, análises, enfim Então acho que não estamos no risco agora, sabe? Mas tô na dúvida ainda Eu tô pensando se a gente não cancela isso aí, espera o problema aparecer de novo, sabe? Alguém trazer esse ponto, o que ficar segurando, sabe? É, e o superpermissionamento é sedeitoso, né? É, a gente teria que discutir quem teria permissão ou não pra tela de documentos Mas eu não priorizaria isso, sabe? Se a gente fosse criar essa tese por hoje, eu não criaria hoje, sabe?
Ela vai surgir logo, né? Mas talvez não aqui, não sei. Fechou. Ah, eu volto ela, pra ela, pra backlog daí, né? E deixo histórico, deixo uma branch lá. salva com o que eu fiz. Pode ser, pode ser. Quando retomar a gente já tem pelo menos a branch lá com o que foi feito.
Renato. Boa. Eu alterei o dash ali, né, das etapas. Em breve será descontinuado da jornada antiga, então por favor, feedbacks, quem utiliza bastante aí do Datadog. Eu acho que agora tá com uma visão um pouco maior, porque como é logs, né, a gente, depois de incluir informações no log, que é possível quebrar em categorias.
Então, a gente está rodando, mais ou menos, acho que uma semana, a princípio, agora a gente não tem defasagem de dados das etapas como eram feitas antes e como está sendo feito agora. Então, eu vou deixar esse card aí, aí eu peço uma ajuda até pro Ronaldo que também tá mexendo bastante, alguma sugestão de melhoria, a gente consegue quebrar ali, tá?
E eu tô puxando uma discussion a nível mais macro, com a ajuda do Aurélio, Marcelinho e Edu Costa também. que é a parte de persons. Então, edição de dados, isso pode impactar justamente a forma médio e longo prazo que a gente está prevendo de unificar as informações de pessoa na nova jornada, tá?
A ideia é a gente facilitar isso e não necessariamente ficar manipulando manualmente personal version durante a esteira, acho que o resumo principal é isso. alterou um dado de person, via consultor ou via cliente autenticado, isso se reflete na esteira caso tenha alguma proposta em andamento.
Mas eu vou compartilhando com vocês. Legal.
Bom, essa é aquela de adicionar um canto novo lá em dados adicionais. O que tá em Code Reveal é a primeira parte lá do BFF, e a segunda parte eu já tô tocando, não aparece aí porque tá em subtask, mas acho que até o final do dia já vai. Essa do BFF. Essa subtestes que é de uma dessas testes que estão na tela agora? Isso, eu não sei porque que elas aparecem só quando tá em code review, né? Tem uma que tá em doing...
Porque os status ali, né, o board nosso não pega, por exemplo, o Doin Mas eu vou colocar, ele só tem Doin mesmo É só mapear nos status Ah não, ele tem desenvolvement? Não, development não tem. Eu vou colocar o doing ali também, então, pra aparecer no Word.
Boa. Esse aqui do board é isso, gente. Boa. Tati, quer começar falando das prioridades ali? É, coisa rápida até, porque eu preciso ir para a próxima, mas aí a gente já mandou no canal, eu e o Renan, a gente sempre se reúne de manhã, a gente mandou as prioridades, aí tem uma iniciativa nova ali, que a gente identificou uma oportunidade, o Ronaldo aqui fez o levantamento de alguns dados.
das primeiras entregas e aí a gente viu clientes que não estão chegando até o final que estão caindo por conta da política de contratos. O que que a gente começou a olhar mais agora e aí foi o que a gente discutiu no GT na sexta-feira. A gente começou a olhar que a gente tem o objetivo de chegar em 90% dos leaders até Q4 e a gente tá nem 1% ali, quando a gente fala de assinadas, né?
Então, a gente começou a ficar com uma preocupação maior de começar a ter a conversão desses leads, assinaturas, conversão de fato na nova arquitetura. E aí, o que a gente identificou? A gente está trazendo um pouquinho de cada perfil, mas eles não estão chegando até o final porque ou caiu na política de contrato, ou o back office não consegue editar o endereço.
ou a renda instável não tá elegível, então a gente tá pegando esses casos e a gente tá começando a tratar esses casos de como que eu faço que ele continue nessa esteira nova. Então, assim, a gente tá saindo um pouco daquele fallback de jogar pra esteira atual e começar a ter um fallback deixando ele na esteira nova.
E aí, a gente sempre quer estimular o autosserviço, a automação e deixar o humano como exceção. Mas, para a gente chegar nesses 30%, ainda em Q3, talvez não vai ser. possível seguindo essa estratégia. Então, qual a movimentação que a gente está fazendo agora para focar em atingir os 30% dos vídeos ainda em Q3?
A gente continua trazendo um pouquinho do percentual dos novos perfis, que era o que a gente já estava prevendo lá de ter garantidor, qual que é o outro, EQ, EQ externo, EQ estável. A gente foca, começa a focar bastante também em ter conversão na esteira nova. Então a gente está identificando essas oportunidades e priorizando, então a edição de dados é uma que a gente já está priorizando.
E aí essa da política de contratos que tá dando o Grayzone foi outra que a gente identificou aqui que pode ser um potencial e a gente colocou pra refinar hoje e colocou até como desafio pra gente conseguir refinar e entregar essa semana. Até porque a gente vai ter um reforço aqui do time do CJ nessa iniciativa. Então, até convidei o Cauã e a Nayonara para participar com a gente desse refinamento.
para a gente tentar fazer com que esses itens permaneçam na esteira atual, tá? Então vocês vão começar a ver um pouquinho dessa movimentação de... Posso até mostrar o slide do GT aqui rapidinho para vocês? da gente tentar chegar nesses 30%, tá bem focado agora nessa meta, tá? Então, Tati, abre aí galera. Por que que a gente sugeriu tentar fazer acontecer nessa semana aqui, tá?
A gente deve estar, eu não peguei o número atualizado, a gente fechou mais dois aqui no final de semana, mas a gente não deve ter chegado ainda nos 10 contratos esse mês. E a gente mirava 55, que era o nosso 1%, tá? Então, a ideia é tentar fazer algo ainda essa semana.
para que a gente possa colher os frutos na última semana do mês. Não digo que a gente necessariamente chegue, no mundo ideal é chegar nos 55, mas se a gente não chegar, que a gente comece a caminhar para se aproximar mais disso, tá? Então, se a gente perder essa janela de oportunidade dessa semana, acaba que a gente fica com pouco tempo para colher um resultado e para mostrar que a gente, de fato, está avançando, tá?
Só resumindo o que eu falei para vocês, a gente estava muito no objetivo inicial de só testar a arquitetura, focando no autosserviço e tendo o fallback na esteira atual para não impactar a originação. Mas agora a gente tem esse objetivo de escalar o percentual, a gente continua tentando ir no caminho do autosserviço, mas quando a gente pensar aqui juntos, putz, pra ser nesse caminho de automação, autosserviço, vai demorar três semanas, se eu colocar o humano aqui como fallback, eu passo em uma semana, então tá bom, vamos por essa solução, né?
para a gente conseguir atingir o nosso objetivo de Q3 chegar nos 30%. Mas a gente não vai fugir do nosso objetivo de futuro, de quando tiver esse rollout ali em Q4. a gente ter autosserviço como primeira opção, automação, agente de ar como uma segunda opção e humano nas recessões. Então por isso que tudo que a gente trouxe aqui vamos refinar os dois lados ali.
Mas se for mais rápido ir para o humano, está tudo bem, aqui já está alinhado ali com o time de negócio. E aí aqui, falando da meta, então a gente colocou as iniciativas atreladas a essa meta. Isso aqui eu vou refinar com o time de analíticos, tá? Mas para chegar nesse 5%, a gente colocou as nossas entregas aqui dessa política de contrato do Greyzone, a edição de endereço e a renda instável. A renda mínima vai ser feita lá pelo time de Trust.
e B2B API já está pronta aqui pelo time de parcerias para a gente também trazer esse perfil. Em agosto, a gente foca em trazer os perfis de garantidor e Q externo. Top-up provavelmente já vai ter entrado, mas o resultado reflete depois. E, por último, a gente colocou o Greyzone na política de crédito, para o time de crédito conseguir atuar. Isso aqui pode mudar, tá? Não são as únicas iniciativas que vão mexer nesse ponteiro, então tem coisas de melhoria de experiência, os agentes de ar.
que podem mexer esse ponteiro, mas de bate e pronta a gente fez, linkou essas iniciativas com esses percentuais aqui, tá? Então tem bastante coisa na nossa mão ligada à conversão para a gente chegar nesses 30%. é só jogar uma bomba aqui rapidinho gente então é até fugir porque eu preciso ir lá com o trânsito para dar um recado mais ou menos semelhante também tá
Então, meio que eu tô chamando que a gente vai, meio que essa semana, modo guerra, sabe? É uma semana mais intensa aqui. Então, vocês encontrarem de oportunidades aí pra gente conseguir conectar e alcançar esse objetivo nessa semana. cirúrgico, tá? Então, tem os temas que a gente foca, as batalhas que a gente escolhe aqui, tanto que a gente tá reorganizando a tribo como um todo, como tá, acho que a Tati Renan aceitou ali, a gente vai...
Puxar a CJ2, a gente tá mudando o escopo de CJ2 pra trazer pra essas frentes aqui que a gente viu com maior alavanca E a gente tá mudando também o roadmap lá em Trust para também ajudar a fazer acontecer, tá? Então, tem esse mindset aí do foco, do objetivo que a gente deveria perseguir, o motivo ali durante a semana.
Problemas, sinalizem o mais rápido possível, tratem como se a gente estivesse quase no fim de quarteiro aqui, tá? Seria muito, muito importante para a gente. é conseguir sair com essas entregas, ou a maior parte delas, pelo menos, nessa semana, tá? Se não for viável, aí, putz, vamos... Traz pra gente, a gente repensa o plano aí, de alguma forma.
Bom, eu preciso fugir, gente. Desculpa soltar a bomba, mas eu quero ir lá pra Trash Principalmente porque hoje o Henrique não está lá, tá? Belezão! Valeu, turma! Bom, aí só complementando ali então, a gente vai entrar essa semana no Desenvolvimento da Guerra, focado nesse refeinamento de resolução de política.
Porém, o que está em andamento a gente segue parcialmente ali, tá? A parte de refluxo da HUB é importante, esse a gente pode baixar um pouco, tirar um pouco o pé A gente pode adiantar a parte de front-end, a Mari pode continuar nessa demanda ali normalmente A não ser que a gente entenda que, putz, pra conseguir entregar ali essa entrega do refluxo seja importante também a Mari apoiar lá, mas a princípio ela segue ali no fluxo
O endereço ainda é importante, então o que o Gustavo trouxe ali acho que vale simplificar talvez para a gente estilizar um pouquinho, mas é importante também entregar. E a questão da atividade profissional. Esse dá pra concluir, tá? O utilidade personal não vai dar o ganho agora, porque a gente vai segurar ainda um tempinho até ter o...
entregar essa parte do fluxo do front lá, que vai ser mais importante ali, e essa questão de melhorar esse gargalo que a política de contrato tem hoje. Mas aí é legal concluir pra não ficar nada pendente. O endereço importante pra agora é o mesmo motivo, a gente tá... Mais importante ainda, na verdade, porque ele já tá, hoje, afetando os usuários ainda. Os usuários que a gente passa, a gente tá afetando eles porque o pessoal descarta bastante.
Então esse endereço é importante. Tinha um outro esquema de renda mínima que eu até trouxe para vocês no ano passado, só falei meio por cima. O time de Trust vai puxar isso, então não cai pra gente, tá? que afeta as atividades de crédito ali hoje, atividades de análise de produtos de renda. Então, esse time de crédito vai puxar. E o nosso foco principal vai ser esse inquisônio da crítica contrata ali.
Porque agora de manhã tem que ir pra fechar o que precisa fechar E a tarde a gente faz o fim de negócio ali as duas Pra entender o contexto, a Tati vai trazer o que é política, o que é disputa, o que a gente pretende fazer ali No refim, na sequência, a gente já fala desse tema também, como que a gente consegue destravar Resumindo bem, tá? A gente tem a política de contrato?
Quando ela dá grey zone a gente descarta o Lidia Só que esse grey zone a gente pretende direcionar pro time de formalização Fazer alguma ação manual Resumindo muito é isso, tá? O ponto é quanta informação a gente precisa de formalização, o que eles têm que ter de insumo ali para poder tomar uma decisão, como que a gente faz essa tarefa, a gente tem que...
da política não mais descartar, eu teria que ter uma tarefa que não só conclui uma tarefa, mas concluia o que a política de contrato faz, ela vai ter o mesmo peso. A aprovação da política de contrato tem, tem esse desafio técnico também, tá? Além da tarefa em si, a tarefa acho que é a parte mais simples de criar uma nova tarefa Mas acho que ela vai funcionar de modo diferente
Então esse que é o principal desafio ali, tá? Enfim, mas daí a gente pega mais detalhes com a Tati ali no refinamento das duas, tá? Aí eu tenho mais um recado só. Mas eu vou deixar vocês tirarem dúvida primeiro. Renan, o Ronaldo falou que a gente se encontrou oportunidades para aumentar ali o...
A conversão de leads, o momento é agora. Um tempo atrás a gente estava falando sobre alterar as políticas para passar a isentar mais leads e vistoria. A gente ia trazer um pouco que tem na história antiga para a nova, porque hoje a gente só usa o Car Big Data.
E, falando das métricas aqui, acho que o share de quem é aprovado antes do CARBigData é de 30%, se não me engano. Então é bastante gente, foi despriorizado essa melhoria, o que aconteceu? Não foi despriorizado, ficou meio que enroscado com decisões lá do time de crédito mesmo, formalização, crédito não, de risco.
formalização sobre essa modificação, porque a modificação fica do lado dos motores, não passa por nós, eles têm os insumos que eles precisam lá para poder... melhorar a entrega ali, tá? Só que acho que eles esbarram muito em tipo, o quanto eles podem aliviar mesmo, o quanto faz sentido, o pessoal se apega muito com aquela turbo que tinha no meu passado, então...
Enfim, em teoria é a responsabilidade deles, não passa por nós, mas talvez a gente deveria dar uma pressão para, pelo menos, alinhar essas conversas deles, para a gente conseguir... agilizar. Mas isso é um ponto interessante, tá? A gente está segurando a entrada de novos livres agora, justamente porque a conversão no final do fim do ano está baixa, que é o que o Ronaldo falou ali, tá? Então a gente já conseguiria hoje trazer um volume maior de livres, B2B já está pronto para trazer.
A gente tem a, terminando ali o que o Tiro tá puxando, do Renan estável, a gente já poderia trazer um pouco mais de leads lá, porque a gente tá filtrando o Renan estável ainda. Renan instável, né, a gente não tá trazendo. É, só que a gente tá segurando isso, Topap também vai aumentar um pouco.
A gente tá segurando pra... justamente porque lá no final do funil a gente tá descartando muito Então se eu trouxer um volume grande de liters pra cá, que eventualmente pode chegar até o final Pela média ali, a gente vai acabar descartando mais do que a gente gostaria Então por isso que a gente quer resolver esse final primeiro, pra evitar esse descarte no final Então a gente consegue, em caso de Greyzone, resolver manualmente Uma vez que a gente consiga resolver manualmente, eu posso trazer o volume que eu quiser de leads ali Pra eu não ter esse problema, sabe?
Óbvio, pode ter um outro motivo que eu ainda vou ter que descartar Mas seriam motivos que eu descartaria nessa antiga também, sabe? Então não é tão problemático. Mas é interessante, cara. Vale trazer esse ponto depois também, se a gente não puxar ainda essa questão das isenções lá, tá?
de melhorar, mas eles estavam com essa previsão, de melhorar o de Carbigdeira, que é de historia, de aumentar a exenção, usando aqueles filtros que a gente tinha lá de perfil de lead. E o de residência, eles estavam discutindo bastante também sobre a necessidade de um comprovante de residência Mas acho que esse impacto é enorme, ele já é baixo hoje, a gente já isenta bastante pra residência
Boa. Aí, meu, vou aproveitar que tá todo mundo aqui e o último recado é essa semana, ou semana não, semana passada o pessoal de... Cara, um dos times da Nalu lá, tá? Eu não sei exatamente, deve ser do time de Lazer ali, tá? Eles pediram alguém pra apoiar lá num projeto, tá? Não deve?
aqui de Power Components, e o Kido vai lá pra esse desafio com eles lá, desse time, depois dessa semana, tá? Então o Kido continua com a gente aqui essa semana. A semana que vem ele tá de férias, tinha 27 ali, depois das férias ele já volta no estilo novo, então legal que ele tá com essa semana de desafio com a gente e vai poder aproveitar ainda aí pra...
para ajudar aqui a destravar isso, mas é legal também, se tiver algum contexto muito específico ali de use in analysis que a gente ainda não tem, aproveitar essa semana para... Você tem essas informações com o Kidre, tá? Ele já ficou de puxar umas docs que já existem lá, então... Já tem bastante coisa documentada, e... Enfim, acho que era mais pra dar esse aviso aí pra vocês já saberem.
Não foi muito opção nossa, né? Solicitaram, a gente teve que ceder E acaba que a gente fica sem o que dar pros próximos parques, né?
Tchau.
Beleza, era isso. No refim, à tarde, a gente conversa. Aí, Gustavo, vamos falar lá de endereço? ver se a gente consegue simplificar, sem usar o refinamento de hoje lá, para o refinamento focar no tweaking, a questão de como fica o endereço. Vou aproveitar que a Erika voltou, vou tentar puxar uma agenda com ela à parte, vou ver se ela consegue ver agora.
E a gente já sempre fica ali, tá? Porque acho que primeiro bater o que é áutica, antes de definir o que vai ser feito. de desenvolvimento ali, porque as pessoas precisam querer todas aquelas opções que estavam anotadas lá, tá? Eu queria até procurar algo mais mínimo do que a proposta da Teb, que é utilizar já um link de...
que existe ali no resumo de proposta sabe aí a gente pode conversar sobre isso também que aí ficaria menos teria menos mexidas né porque ter até ali
E aí, dentro do detalhe de proposta, a gente já tem ali naquela tab de resumo, a gente já tem um link dentro dos dados de endereço. Logo acima ali, tem um link justamente para aquela página de editar endereço Então aquilo ali já poderia ser reaproveitado E aí, tipo, seria uma forma de ter menos, menos mexidas ainda do que...
a proposta da Febina.
Mas se a gente for seguir na proposta da TEB para deixar meio que redundante ali, mais fácil para o time de operação também, não tem problema, acho que eu tenho esse caminho meio que contemplado também. É, eu iria com a Teb, mas só o endereço da LAPS, sem mostrar outros endereços lá que eu trabalho. Sim. Então, Teb e o campo de endereço, porque a Teb, a Teb em si é tipo, não é tão complexo fazer uma Teb no LAPS, né?
mas fica separado, e dá pra usar exatamente o componente de person, que é exatamente o que eles colocaram ali, pra fazer a edição de endereço. O único ponto é ele vir preenchido, que aí muda um pouquinho o comportamento lá.
É, a ideia seria primeiro ele pegar os dados de endereço e preencher ali todos os campos e depois a gente poderia ver essa questão de autopreenchimento ali, porque... Quando tem um endereço já cadastrado, ele pode já meio que embutir, imputar esses dados dali para ele editar e salvar. Vamos ver agora, então. Inclusive, galera, a gente já está em pós-dele aqui, que precisa sair à vontade, tá? É, verdade. É uma coisa bem específica da edição de endereço, pessoal.
A não ser que vocês queiram participar também, porque eu vou mostrar o layout que a Erika propôs e porque eu tô meio receoso ali desse layout.
Você tem o link lá, Gustavo, do layout que eu te passei, né? Você não viu a mensagem, será? Passou no... Ah, tá aqui, achei. Quase.
Só um comentário rápido, esqueci de falar ainda dele, eu também tô olhando aquela questão do workflow pra gente apontar os workflows pro DevExperience e não usar interno. específico nosso.
O CI dos nossos ricos, tá? E o back-end.
Os que estavam usando a primeira versão, eu atualizei todos, tá?
Ah, boa. Ficaram, acho que, deixa eu ver... Tinha alguns que estavam utilizando ali, começaram... Passaram a utilizar, né?
Eu acho que ficou realmente só no application, mas é detalhe, eu acho que é só remoção de coisa que não usava mais.
E o Orchestrator e a Acid.
Se quiser passar para mim o repositório, eu tenho...
repositório ele modifica tudo de uma vez só a boa é que cheguei a abrir já o pé como estava aqui aquele estou que ele vai sair atualizando Valeu.
O que é o layout proposto a seguir? A gente tem a aba de endereço, ok, tranquilo pra gente puxar. E essa aba de endereço traz aqui praticamente aquele componente de endereço que tem lá no cursor, tá? É a lista de endereços cadastrados, vou desabdar a lista de cursor aqui.
e o campo aberto para adicionar ou editar, no caso, né, quando clica, porque pra mim tem esse lá, né, quando clica em editar, ele preenche automaticamente os itens aqui. Qual que é o meu receio aqui? A gente tá no estopo da LAP, apesar de essa ser uma tarefa, né, uma tarefa da LAP, o meu receio é essa alteração de endereços, porque a LAP...
ela considera um endereço, que eu vou chutar aqui, que seja o home, tá? Não sei bem como é que a gente lida com esses múltiplos endereços no caso da LAPTA, se na LAPTA marcada lá, qual desses endereços que a gente tá considerando e tal, porque eles podem ser todos diferentes, né?
E inclusive a pessoa, a princípio, pode adicionar um novo aqui pro... não tem muita visão de lá, de como funciona, se eu posso adicionar infinitamente ou uma hora chega um limite baseado em algum enum, tá? A lápide se baseia na versão que estava marcado lá, não é nem tanto por essa questão do type. Inclusive se eu edito o type, parece que não está persistindo lá no...
não tá fazendo o efeito, isso é um outro ponto que eu mapeei também, mas para responder a sua pergunta, é mais a questão de qual é a versão que tá marcado na LAP. Que aí ele vai pegar, por exemplo, independente de você editar aí, se a lápis tiver com uma versão anterior, ele vai mostrar a versão anterior. Não, mas sem problema. Se diz versão da Persona.
Versão da Persol na LAP. Tá, boa. Mas a versão da Persol a gente vai resolver de qualquer forma. Tem que... essa edição aqui tem que fazer essa atualização. O meu ponto é o endereço que a LAP considera. Qual que é o endereço que a proposta considera como endereço do cliente, considerando que eu posso ter vários empresos? Aí, Aurélio, não sei se consegue virar aqui
emissão especial lá no back-office. Delivery eu nem sei se realmente a gente tem, mas a gente tem limite de type aí, eu não posso botar dois home, dois endereços de home e dois endereços de BIM, um ou outro aí, vai dar erro de qualquer jeito na hora de editar.
é o campo do campo aberto para colocar o endereço não faz sentido aí porque já existe o endereço tá ele pode ter completo mas ele vai ele vai existir eu deveria ter uma edição e aí na minha minha percepção aqui tá e aí Talvez, poderia até ter a aba, mas eu deveria trazer o formulário de endereço preenchido só pra editar. Boa, exatamente. Sem a opção de inclusive editar o tipo, tá?
É, não, tipo também não teria, a gente vai ter que deixar opcional para esconder. É porque isso aqui foi basicamente uma cópia de personal, tá? É, foi... Aqui é um filmagem de personal.
ou cadastro de endereços.
Pô, eu vou até pegar um exemplo aqui da... Tem que ter a opção de remover aí, tá? Que não faz nenhum sujeito também.
Então é basicamente uma cópia disso aqui, que tá no layout, aí eu tenho como adicionar, só que tem vários aqui né, eu tenho que adicionar trabalho, mas eu posso adicionar vários desses aqui. Isso, dentro de person sim, tá? Boa, aí o que você falou é que a gente deveria usar o home lá em complexo Provavelmente é o exato Então o que importa pra nós seria o endereço de home só que tá na person
Sim, porque a gente não tá validando direito do trabalho da pessoa quando bate nas políticas.
A gente não tá verificando a área, onde que você trabalha, né?
Quando a gente cria, que o Vini não tá aí, acho que ele que fez lá a hora de criar a Person, mas se vocês tiverem contexto também, quando a gente cria a Person inicialmente, no mídio novo, Imagino que o default seja a home lá, ou a gente marcou como home pra colocar o endereço Não teria problema nisso, e porque ter outro, né?
Na hora da criação não sei se é marcado como home, mas por exemplo, eu fazendo os testes aqui O endereço que tá vindo lá no resumo de proposta não é o endereço que tá marcado como home necessariamente. Não necessariamente. Eu tenho que pegar um exemplo... Não, dá pra pegar esse aqui. Então...
Onde que é o resumo da proposta?
no visualizador de lápis e também no detalhe de atividades, né, tem um painel ali chamado resumo de propósito, lá dentro tem os dados de endereço. Vou ver se eu consigo mostrar aqui, então. Só tem que ver se esse CPF vai ter lápis, que talvez tenha. Eu peguei o 0, 1, 2, 3, olha lá. Pera aí. Isso. Tá vindo lápis.
Mosquito propostas. Opa, fiou um data junto aqui. Porra, pegou? Não, não pegou. Você pega de diferente.
Ah, mas eu faço o contrário aqui, não tem problema. Só que eu criei uma de mais recente. Cês tem uma de fácil aí, que cês lembram a lápide ou o CPF dela? Ah, tem uma mais recente pra não ter... É, tem uma que eu tô testando aqui, né? Pode ser só o cpf que deu o cpf-1 e o cpf-2 para buscar.
Beleza? Que Deus te abençoe.
Então aqui eu tenho dados pessoais, o endereço deve estar aqui no meio, dados de endereço é o A1. Esse endereço é o endereço do typework, ou seja, não é o endereço home
Eu acho que ele tá pegando só a ordenação, ele não tá pegando como um título, pelo que eu tô vendo Ah, entendi Tá, deixa eu ver como é que conta a gente faz lá, que daí a gente vai seguir o que conta que a gente tá usando ele pega esse iphone e diz que ele vai pegar esse iphone e aí tem um outro ponto o jeito de dar para dados de contato, dados de contato de vida é usar o personal, tá?
de trabalho, deveria estar sempre priorizando o dado personal. É, pra esse lead não vai dar pra confirmar porque ele tem o mesmo e-mail pros dois aqui.
É, eu vou pedir só um minuto, um minuto.
Eu contava no canal aberto mesmo.
E tem mais um ponto, por mais que eu edite por aí, o endereço que está aparecendo lá na visão de proposta, se eu não tiver uma atualização da LAP Quanto à versão de Persol, ele não vai refletir lá no resumo de proposta. Não, isso sem problema. Isso aí a gente tem que resolver aqui mesmo. Não falha de forma automática. Entendo que é o escopo dessa tarefa.
Esse épico também, certo? Isso. Toda edição, cara. Toda edição de LAP, ele vai ter que ter esse recurso aí de... Pegar a versão da Persson que tá na LAP, atualizar sobre ela, a atualização que vai ser feita, salvar a versão nova na Persson e pegar essa versão nova da Persson e atualizar na LAP.
Esse fluxo vai ter que ser feito para qualquer edição que a gente fizer a EmberProxy. No futuro, para a edição do cliente também. Isso já acontece, né? A Dados Acionais já faz isso lá. A gente tem o patrimônio. E o Kido tá estudando o campo novo. Lá na fronte é a mesma coisa, o campo tem, ele pega os dados da person que tá na LAP, da versão da person que tá na LAP, atualiza os dados, depois pega a versão nova da person e atualiza na LAP.
É, tem que fazer mais uma coisa e não é fácil Exato, é importante ter essa visão unificada mesmo Porque toda edição aí, nesse painel de person, ele não reflete lá no resumo de imposto, por quê? Porque não está sendo feita essa atualização da versão da LAPA, da versão de person na LAPA.
poucos, tá? Isso tá nesse mapeamento que a gente tá fazendo.
Mas, por exemplo, toda vez que é atualizado a person... Na visão que eu tenho aqui, basta atualizar a versão da Personal App, independente se for um V2. Isso não. Basta atualizar a versão, né? o que a gente tava vendo ali é como é que a gente atualiza a versão, né? porque eu não posso escutar a versão, né? arbitrariamente ali, né? de person e atualizar a LAP, né? porque a volumetria é muito alta de edições de person. Imagina só, pra cada person editado eu tenho que pegar person, bater na multidados num JZombie
verificar se está em persa, ativo, e aí fazer a atualização. Eu derrubaria a LAP só em escutar esse evento.
Mas aí tá com o Renato, vai com uma ideia pra ele ali pra ver como resolver É, porque eu tinha entendido, por exemplo, como o front-end não pintou o kit Eu tinha pensado em o crédito às lab e ter uma abstração justamente para isso, para no momento dessas edições aí, ele já engatilhar uma atualização de lab junto.
É o que eu propus, inclusive, no meu estudo.
Porque o que que tá acontecendo? Não é que não tá atualizando, é que a visão, os painéis ali de resumo da proposta não tá pegando a versão correta. Mas o dato está sendo atualizado, quando o fato... Isso, o dado está sendo atualizado, né?
O ponto que levou a gente a olhar para trocar uma placa.
versão, porque não tem só o back-end, o front-end, a gente tem o back-end e outros pontos que a gente edita a data de preço também. E aí a gente vai ter, a gente vai permitir com que o cliente edite dados pessoais no leadform também. E é isso também que a gente vai atualizar a API, ou seja, tem vários pontos aí, né? É, vários pontos de enrolação, né? É, se eu tiver que gerenciar manualmente cada um desses pontos, né?
a gente sempre vai ter inconsistência, porque a gente vai esquecer de alguma coisa. Então a gente precisa ver alguma outra forma de atualizar os dados. A lábica de forma automática, né?
É, o GET tá certo, então, o GET tá pegando a versão que tá na LAPI E aí tá certo também, quando eu atualizo o endereço na PURSLE, ele não atualiza na LAPI, isso é predício dele O ponto só agora é se eu adicionar aqui, se eu atualizar aqui, sim, tem que atualizar lá na person.
É, isso já acontece também. Inclusive é replicado. Se você faz pela V2, a V1 passa a conhecer também essa versão nova.
E aí, importante também, tudo que é feito no Black Ops é pelo V2, tá? Buscas, operações de update, criação da person, é isso? o personal do endereço, se for tradicional o endereço, tudo é feito pelo B2.
Boa, eu marquei o Gui, o Henrique e o Renato, o Henrique acho que não tá aí hoje, vamos ver se o Gui e o Renato conseguem...
É, se bem que o Gui não vai saber, né? Deve ter marcado um Wizz direto ali, algum dos devs, viu? Então, o Wizz e a Trash, quem que é o dev lá? O Nathan, né? Que encontra aqui. Encontra aqui o seu Nathan e o Maicon. e o Renato de registrar-se.
O Aurélio, mas você levantou um ponto que é interessante também, por exemplo, nessa atualização de endereço, por exemplo, tem que atualizar a versão de personal app, beleza. Porém, a ideia é que, na visão aqui do back-office, ele mantém o rastreio só dessas versões que são atualizadas pelo back-office.
Porque se tiver uma atualização por fora, e eu simplesmente fazer um rastreio... Ah, qual que é a versão nova de Person ali na LAP? Ah, é a versão 15. Tipo, ele, dependendo da lógica no back-office, ele vai pegar essa versão 15, sendo que não necessariamente ele quer pegar, a não ser que eu queira que a LAP realmente rastreie todo e qualquer tipo de atualização da person, né?
no final tem que ir só em alguns pontos específicos, né?
Ah, então tem que ter um controle aí mais fino, é isso? É, isso vai ser complicado, hein?
O Renato já me respondeu lá, falou, Cláudio já te responde, falou, pode vir mais rápido perguntar pra pessoa ainda que é com o Cláudio.
O Renato vai confirmar, lá ele vai mandar, sabendo ali se eles estão usando o home de fato, a gente já segue aqui o escopo, tá? Então pega sempre o endereço de home pra nós, é uma correção já pra fazer aqui, tá Renato? que eu tava entrando no escopo da entrega dele, então. Sempre infiltrar o endereço home pra trazer a equipe pra lá. Uhum. É...
Enfim, outra verificação que a gente tem que fazer é se lá quando a gente pega o lead para criar, lá no início, o lead que vem de acquisition... Se a gente define o home também como endereço. Porque a gente tem que centralizar tudo nesse endereço home. Porque a pessoa, se por acaso ela passar por um lead form e cadastrar um endereço novo...
A gente vai criar uma LAP com endereço novo. Eu não sei bem como funciona, tipo, na hora de criar a LAP, eu tenho dados de acquisition, mas a personal já existe. Eu crio uma versão nova da personal com aqueles dados de acquisition, será?
E sim, tá. Então a gente pode... Todos os dados sejam exatamente iguais, tá. Nesse caso, o person ainda é potente e não vai criar uma nova versão.
É, eu acho que lá no início da nova esteira, ele faz esse create ou, ele aciona esse create or update, que é, ah, se já existe, eu atualizo, se não existe, eu crio. Mas ele só faz isso criando o CPF na LAP, né? Ele só faz a criação... Como que é, Marcelinho? Da Persson, aliás, desculpa, da Persson ele só cria com o CPF.
Ele só cria uma person com CPF, ele não... esse create or update é só do CPF, ele não mexe em nada. Mas em teoria eu acho que quem roda é realmente acquisition, acquisition cria a person. O problema é que ele roda assíncrono, então se ele demorar muito, a gente vai acabar criando a porção do nosso lado, mas eu não sei se eles atualizam depois. É, eu não sei. Eles já que existem, ultimamente.
É, eu lembro que tem os dados de acquisition ali pra alimentar aquela person que a gente cria, que a gente faz o primeiro disparo ali na nomesteira pra atualizar. Então, eu acho que a partir dos dados de acquisition, ele faz ali um disparo... Mas é só CPF, se você olhar lá, você vê que é só CPF, na esteira antiga.
Então a gente cria uma versão do make do limpa, na nova esteira? Isso, é tipo create or update. Se ela não tiver, ela pelo menos cria uma person vazia só com cpf. E o nome, acho que não. Não sei se é um nome obrigatório, não lembro porquê.
Mas é uma versão bem mínima, aí não entra o endereço, pelo que eu lembro. Quem coloca o endereço, acho que é a Acquisition, que vai lá e faz esse update aí, se não me engano. Mas em que momento que ele faz isso? Na criação. O problema é que assim, tem que ser assíncrono, porque ele não podem deixar a galera esperando, né?
Ele chegou aqui, ah, chegou essa requisição, se algum sistema capotar, ele também não pode responder lá que, ah, não dá, tá indisponível, ele tem que conseguir reprocessar mais tarde, e aí por essa característica assíncrona... Ele vai fazer só depois, ele emite o evento de completed e só depois ele vai fazer esse create, entendeu? Só que esse evento de completed, ele também dispara as esteiras.
Então ele deveria ter uma intermediária, né, de profissionais humanos hoje. Mas, peraí, ele vai atualizar então o dado de endereço naquela person limpa que a esteira nova criou? Ele que cria, na verdade. Em teoria, ele que cria a person. É que se ele demorar muito pra fazer esse trampo, se a nossa esteira...
Isso na nossa esteira antiga ainda, né? Se a nossa esteira antiga chegar na frente dele e não tiver essa porção criada ainda, ele vai acabar criando na nossa. Mas eu acho ali, eu não tenho essa métrica, eu acho que na maioria dos casos... é o próprio Acquisition que acaba criando antes, vamos ver.
Mas ele é assíncrono, então a gente não tem, mas só que aí eu não sei o comportamento, tá beleza, se o nosso cria, e aí, o Acquisition faz o que, ele é o Create, Update, não sei, preciso olhar no código Acquisition, mas acho que o ponto-chave é lá dentro.
Olhar como é que ele lida com o porção lá dentro, já que existe, né?
Porque do nosso lado aqui, ele só cadastra o... Inclusive é na esteira antiga, tá? A gente tá se reaproveitando da esteira antiga ainda, porque é bem no início, né?
Não, pera aí. Lá igual a Simulation Auto Refine que faz isso.
A criação, né? Isso, a criação de person, sabe? Isso, exato. Mas eu acho que quando chega lá para o Author of the Loans Uma vez que decidiu para Nova Estrela, ele também faz uma chamada de Acet e Persson lá também, não? Aí eu não tenho certeza. Preciso dar uma olhada no código. Faz sentido, né? Porque lá sempre vai ter, né?
Obrigado. Beleza, beleza.

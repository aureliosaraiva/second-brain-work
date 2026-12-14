Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3feed3be185b81f9b413e7fb99a219fe as of 2026-10-19T14:30:17.479Z:
<page url="https://app.notion.com/p/3feed3be185b81f9b413e7fb99a219fe">
<ancestor-path>
<parent-page url="https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a" title="Alinhamento das fases: AE <> AI Backoffice ‣"/>
</ancestor-path>
<properties>
{"title":"Alinhamento das fases: AE \\<\\> AI Backoffice"}
</properties>
<content>
<empty-block/>
	### Tarefas
	- [ ] Seguir com integração direta ao serviço OIAR e análise engine (AutoActLongs) sem passar pelo Decision System inicialmente, focando no use case de endereço [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8086a4e1c4735d6f93c7][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b803386ccf3df0662836d]
	- [ ] Evoluir o Decision System para suportar serviços assíncronos (trabalho em paralelo com time de RISC/Prototec) [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b807b837cf0e813ae3604][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8038a27fcad59f5d99fa]
	- [ ] Definir nomenclatura final para os 4 status de retorno da IA (sucesso, rejeitado, greyzone, pendenciado) [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80dc9603f5d19cacf9ac]
	- [ ] Criar mecanismo dentro da análise para distinguir tarefas processadas por humano vs IA [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80f790cad0306a64b26e][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b807ab0faca6720a40370]
	- [ ] Antes de iniciar próximo use case (ex: CNH), garantir que integração com Decision System esteja finalizada [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80e6bc2bc971db4291b9][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80a5bc8ec42ffd9252b2]
	### Progresso
	- **Decisão de arquitetura**: Para não bloquear o time, a integração inicial do use case de endereço será feita diretamente com o serviço, sem passar pelo Decision System [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8086a4e1c4735d6f93c7][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b803386ccf3df0662836d]
	- **Use case priorizado**: Endereço foi definido como primeiro use case a ser implementado [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8086a4e1c4735d6f93c7]
	- **Trabalho em paralelo**: Enquanto o time segue com implementação do endereço, haverá evolução do Decision System para suportar modelos assíncronos [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b807b837cf0e813ae3604][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8038a27fcad59f5d99fa]
	- **Status de retorno da IA**: Definidos 4 status que a IA retornará: sucesso, rejeitado, greyzone e pendenciado [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b800095cef8dedd0703d0][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80dc9603f5d19cacf9ac]
	- **Fluxo de tarefas com IA**: Tarefas designadas para agentes de IA ficarão bloqueadas para humanos até que o agente retorne resultado ou ocorra escalation [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8059b348d6220ec388de][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80fd818debe215da36ab][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b800db311dc1ef70e5a82]
	- **Padrão de eventos**: Manter apenas eventos de "update", evitando criar eventos específicos para não fragmentar a comunicação [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80dc99b4cc241ea1c097][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80d684b0c50e7b4a6c7f]
	### Bloqueios
	- **Decision System não suporta modelos assíncronos**: O Decision System atualmente conecta apenas a serviços síncronos, mas os modelos de IA são assíncronos, necessitando evolução da camada [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b800bb9b7e713d3510b58][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b807b837cf0e813ae3604]
	- **Diferenciação entre greyzone e pendenciado**: Ainda não está totalmente claro como diferenciar e tratar os casos de greyzone vs pendenciado, ambos delegando para humano resolver [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80b8941fd4e822ab8140][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80a7afa5ddb6301bf9d3]
	- **Mecanismo de escalation**: Precisa confirmar se o sistema atual permite trocar a designação de tarefas (remover agente e atribuir a humano) [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8071800acbdbdbd74289]
	- **Parametrização**: Discussão sobre como parametrizar regras genéricas sem necessidade de deploy vs parametrização via API [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b80b8965fe93cf02a063a][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b8061a4f0ca81441f6282][^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b805ebecfca898b735c2a]
	- **Resíduo técnico temporário**: A conexão direta ao serviço no AutoActLongs é uma solução temporária que precisará ser corrigida posteriormente [^https://app.notion.com/p/3feed3be185b819e805bc84de2f6786a#3feed3be185b807b837cf0e813ae3604]
<empty-block/>
	<empty-block/>
<empty-block/>
	Obrigado, bom dia.
	Achei que eu ia doer por um grau, peraí.
	Ah tá, acho que deve ter algo a ver com o fixe, tá. Beleza, acertei.
	Esse aí não tá tão claro ainda não, tá? Assim, o fluxo é esse, tá? Mas é... vou pra lá rapidinho, tá? O fluxo é esse, mas... Tem uma evolução ali em Decision que a gente precisa fazer para suportar os modelos, essa nova camada de decisão. O Decision estava se conectando basicamente a serviços que são síncronos e os modelos são assíncronos.
	Então tem uma camada ali que o time vai precisar ajustar ainda para suportar outras coisas, tá? Então, assim, o... O que ele vai fazer aqui para a gente não atrasar vocês mais no processo aí, tá? Você vai seguir com aquele serviço lá do OIAR e a análise...
	engine, a Marcelinho, AutoActLongs, ele vai chamar o serviço diretamente, sem passar por DS, inicialmente, e aí a gente vai integrar com, por exemplo, qual que é o primeiro use case que a gente vai fazer, o endereço, né? O endereço, né? Ok. Aí vocês vão seguir compraticamente com o endereço ali, tá? E isso não trava vocês aí, por exemplo, para vocês seguirem, tá? Ou seja, seguem ali, né? Tudo mais.
	Vai ficar um resíduo aí que a gente vai precisar rever no Auto Act Long, que vai ter que ser conectado diretamente ao serviço, e esse é um negócio que a gente não quer. Em paralelo, eu já estou vendo com o time de RISC ali, de Prototec, pra gente evoluir essa parte do...
	do Decision, para conseguir suportar um serviço que seja assíncrono ali, e aí depois a gente volta e corrige esse ponto aí do endereço. O ponto de atenção aqui é, ok, vamos fazer o roll-off de endereço, mas se a gente for seguir para outro user case, o novo user case precisa estar um DS-80.
	Tá?
	Eu estou tentando encontrar o meio tema aqui para não...
	Não, não, a gente vai priorizar agora, assim, o ponto é que, tipo, ficar pronto isso e depois vocês fazerem uma sequência tipo cascata, sabe, atrasaria muito mais vocês nesse momento, tá? Então, vocês seguem, tá? Primeiro pelo outro, ali, nesse novo serviço, e aí, enquanto vocês estão fazendo isso, a gente já tá tentando, já tá vendo executar esse ponto ali no decision, tá?
	Antes que você partilhe para o próximo use case, vocês têm esse ponto de integração com o DSE antes. Aí é só para a gente alinhar para que não se fiquem com novos use cases até que a gente resolva esse ponto aí.
	Mas no final o transbordo nada mais é que um Greyzone também, o ponto é que eu tenho o escaleixo, eu tenho o Greyzone e o escaleixo.
	Qual que é a diferença da PDG, você sabe?
	É, então, eu acho que aí deveria crescer um mínimo de regras, coisa genérica deveria ser, né, porque senão a cada nova mudança a gente vai ter que mexer no agente, né, isso vai gerar um trabalho... Estranho. Valeu e boa noite.
	Mas é parametrizada na hora que a gente está executando ou batendo parametrizada dentro da funão?
	Tá, a partir da minha organização, se for chamada de API ou coisa assim, né, como parâmetro, ok. Se for desenvolver algum tipo de parametrização online, sabe, sem deploy, aí depois a gente conversa, né. Tchau.
	Eu acho que com o sentido, total sentido, quando a gente olha, por exemplo, por uma analogia para as políticas do Crivo, a gente tem política específica para o BU, então é tudo bem assim. Isso aí a gente pode evoluir depois com o tempo, como é que a gente vai especializar cada um deles. Mas eu acho que na descrição aqui não ficou claro ainda os 4 retornos que a IA vai retornar.
	Malva retornou, né? Tipo, ok, sucesso rejeitado, tá ok, mas o exódio penenciado, né? Eu acho que esse penenciado é o que tá sobrando aqui, em termos de padrão, que a gente não sabe exatamente o que fazer, né? E aí, eu queria entender o que que a gente tá, ok, a gente tem o Grayzone e a gente tem o pendenciado, ok, mas o Grayzone delega para o humano resolver, mas o pendenciado também delega para o humano resolver, é assim, não?
	É que eu acho que a gente pode desenhar um pouquinho melhor, mas me parece que a gente vai ter que reagir à decisão do agente de forma diferente, porque no final do dia, por mais que eu tenha a grey zone e o pendenciamento ali, para o orquestrador nada mais é do que um reject com uma pendência.
	Então, a nível de orquestrador continua igual, né? Agora, quem tá consumindo o evento, Marcelino, então, por exemplo, chegou um evento ali de pendenciado, né? Alguém tem que marcar step na lua application que foi concluída, né? Nesse caso vai ser o AutoX1, ou seja, se chegou alguma coisa pendente...
	ele vai rejeitar a tarefa com a pendência, correto? Assim, você chegou ao Grey Zone, ele vai tomar uma outra decisão.
	Não, eu estou imaginando direto, na verdade, eu estou imaginando o caminho do back-office, tá? Ou seja, na verdade, eu criei uma tarefa de back-office, que ela já foi derivada com uma grey-zone de trust, né? Obrigado.
	Não, não, não, não necessariamente, Marcelino, porque assim, continua abrindo a tarefa de análise igual ali assim, sabe, só que a questão é, a tarefa de análise, né, ela vai estar assinada por um agente, ou seja, se eu assinei ela, designei ela pra um agente resolver, né, ou seja, significa que eu chamei a solução aqui do...
	do time de E-Affect, certo? E aí a tarefa está bloqueada, ou seja, nenhum humano deveria pegar aquela tarefa, porque o agente está resolvendo ela. Aí o agente vai devolver o resultado. Dependendo do resultado, ou ele vai aprovar, ou ele vai rejeitar ali. E dependendo da situação, se eu chegar em Guresoni, aí sim eu vou fazer o processo de escalete. Ou seja, eu vou tirar a designação do agente e vou, talvez, retribuir ela para um humano.
	Ou seja, a própria análise tem o processo de escalation ali. Ela está preparada hoje? Provavelmente... Não sei. Eu não tenho certeza se eu consigo trocar a desigualdização. Ah, eu acho que sim, eu acho que tem que ir aí, para remover a pessoa que está atribuída e inserir outra. Então assim, eu usaria esse mecanismo aí da análise para fazer essa tomada de decisão dessa forma, certo? Aí sim, aí daria para fazer, ou seja, quando chega uma tarefa de coesão...
	eu removo o agente de ar e delego para o mando. Quando chega uma tarefa de pendência, eu injeito a tarefa, o papelinho concluiu, e ficou uma atividade em si. No final é uma tarefa de back-office que eu estou orquestrando, só que, em vez de eu ter um mando, eu estou passando pelo agente e orquestrando o fluxo ali.
	E aí, como a gente vai marcar a tarefa, que ela vai estar delegada para um agente, Essa tarefa não vai ser distribuída, porque a gente tem o processo de cinco lá, ou seja, ela não vai ser distribuída para um humano resolver, porque ela já está atribuída para alguém. Ela só deveria voltar a hora que eu desmarcar essa tarefa novamente.
	Pode ter algum furo nesse fundo, tá? Mas tem que tá... Mas ele é vazio mesmo esse, tá?
	É, o que não é ruim, porque se for analisar o que a gente quer de futuro, toda a tarefa que eu derivei para o Grison, eu deveria delegar para o Maiá primeiro, para depois seguir para o Romano. Então, na prática, toda a tarefa deveria já ser delegada para o agente resolver.
	Depois a gente só tem que organizar internamente como é que a gente faz isso, só para a tarefa de residência, sem afetar as outras, pelo menos durante a transição.
	O CRM Breeder pode fazer essa investigação também, não necessariamente a LAPD precisa ter todos os detalhes.
	Não, não tem.
	Mas eu manteria tudo em update, eu não queriaria evento específico não. Isso tende a gerar, por exemplo, depois de divergência, e não só isso, tenta gerar olha só, agora que alterou o tipo da tarefa, então eu vou mandar um evento do tipo de tarefa também.
	Ou seja, eu começo a fragmentar. E o time que tá dando manutenção no momento, por exemplo, daqui a um ano, não tem nenhuma noção da decisão dessa separação. Então é melhor manter só o updated, né? E aí o CRM perder, ele faz o filtro do que ele deveria mandar ou não, tá?
	Toda a tarefa nasce com o Anasaggi.
	É, poderem ser alguns, tá? Mas eu acho que aqui, Marcelinho, eu acho que a gente pode fazer o seguinte, tá? É... assim, tem que criar algum mecanismo dentro da análise ali, tá? Que diga o seguinte, olha... Essa é uma tarefa que tá sendo feita por um humano ou uma...
	ia, tá? E aí, o que acontece? Por... Definindo essa informação lá dentro, toda a tarefa que nasce agora, a partir de agora, nasce com padrão humano, exceto a tarefa de residência que nasce com padrão IA primeiro para depois escalar isso para o humano.
	Pode soltar aí pra você.
	Esse step tem uma máquina listada.
	Só acho que ele dá para entregar a palavra para o Malvai, eu acho que a gente chegou aqui, talvez o Malvai queira falar isso aí, mas vamos tentar fechar os assuntos aí para destravar o time da Coffs e depois a gente resolve isso internamente. Mas eu vou precisar sair em dois minutos, mas eu acho que a gente tá alinhado ali, tá, com o ponto, cara, segue com a aplicação, tá, daquele ponto ali, segue com os quatro status ali, tá, sucesso, rejeitado, grace only e o pendenciado, tá, e a gente vai, só tem que ver depois o nome, combina depois ali entre vocês, uma nomenclatura que faça sentido, tá,
	E aí, segue direto com a integração, para não estravar vocês. Em paralelo, eu vou seguir com o time de 10 ali, tá? Para que na próxima tarefa, que seja, não sei, se é documento de CNH, coisas assim, a gente já saia com esse padrão aí para não bloquear vocês, tá?
	Eu vou precisar sair, tá gente?
	Obrigado, tchau, tchau.
</content>
</page>
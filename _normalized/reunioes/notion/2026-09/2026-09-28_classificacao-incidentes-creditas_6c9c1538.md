---
title: Classificação Incidentes - Creditas
date: 2026-09-28
datetime_madrid: "2026-09-28 16:05"
datetime_brt: "2026-09-28 11:05"
source: notion-meeting-notes
notion_page_id: 3e9ed3be185b81d686e6d9e56c9c1538
notion_url: "https://app.notion.com/p/3e9ed3be185b81d686e6d9e56c9c1538"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 3454
raw: _raw/reunioes/2026-09-28_classificacao-incidentes-creditas/notion-6c9c1538.md
raw_id: reu-2026-09-28-classificacao-incidentes-creditas
---

# Classificação Incidentes - Creditas

## Resumo

### Tarefas
- [ ] Rafa: Levantar dados sobre o tempo médio de extrapolação dos prazos de SLA
- [ ] Leandro: Continuar trabalho com Nubia na revisão de parceiros e contratos (muitos sem SLA definido)
- [ ] Leandro: Manter fluxo de escalation atualizado
- [ ] ITOPS: Disponibilizar dashboard com informações mensais de indisponibilidade de sistemas
- [ ] Hélio: Montar histórico de indisponibilidades da CISOpen para desconto no projeto
- [ ] Time: Fornecer insumos para definir o que é catastrófico e o que é crítico
- [ ] Definir claramente os critérios e exemplos para cada nível de classificação
- [ ] Trabalhar conscientização e divulgação do novo processo (incluindo canal Me Ajuda Tech)
- [ ] Apresentar dashboard que Engie está modelando com observabilidade
### Progresso
- **Proposta de nova classificação apresentada**: 6 níveis (P0 a P5) com prazos distintos e bem calibrados
	- P0 (catastrófico): 15 min resposta, 2h solução - quando a companhia inteira para
	- P1 (crítico): 30 min resposta, 4h solução - esteira inteira trava
	- P2 (alto): 1h resposta, 8h solução - esteira intermitente
	- P3 (moderado): 2h resposta, 12h solução - processo específico com trabalho extra
	- P4 (baixo): 4h resposta, 24h solução - ninguém bloqueado
	- P5 (muito baixo): 8h resposta, 72h solução - apenas time dono percebe
- **Método de classificação**: Baseado em 3 perguntas (alcance, contorno, agravante) em vez de escolha direta de severidade
	- Alcance: cliente externo, muitos internos, grupo limitado, usuário único
	- Contorno: alternativa simples existe, custosa, ou não existe
	- Agravante: risco financeiro, prazo legal, compliance
- **Fluxos diferenciados por severidade**:
	- P0-P2: canal BOP + postmortem obrigatório
	- P3: canal BOP sem postmortem
	- P4-P5: apenas no ticket (sem canal, sem postmortem)
- **Trabalhos em andamento**:
	- Dashboard de observabilidade sendo modelado por Engie
	- Revisão de contratos e parceiros por Leandro
	- Ferramenta Exitur adquirida para gestão de contratos (ainda não atende todos os pontos)
	- Planilha inicial criada com base de contratos do Drive
### Bloqueios
- **Problemas atuais identificados**:
	- 51% dos \~3.500 incidentes concentrados em P2 (falta critério claro)
	- 44% P1, 49% P2 e 41% P3 estouram prazo de solução
	- SLAs atuais pouco diferenciados (todos com 15 min de resposta, solução em 2-4 horas)
- **Definições precisam ser mais claras**:
	- O que significa "esteira inteira trava" - de um time vs. de um produto?
	- Subjetividade nos critérios (ex: impacto no CRIVO pode variar por negócio)
	- Necessidade de exemplos concretos para os times
- **Classificação conceitual não estabelecida**:
	- Empresa não diferencia claramente incidente, requisição de serviço e bug
	- Muitos incidentes entram como "Me Ajuda Técnico" e não aparecem nas métricas
	- P4 e P5 são requisições de serviço, não incidentes
	- Necessidade de trabalho maior de conscientização em Projetec e áreas
- **Falta de rastreamento de impacto financeiro**:
	- Dificuldade em mapear impacto financeiro dos incidentes
	- Falta cobrança de compensações contratuais com fornecedores
	- Sem aferição mensal de SLAs dos fornecedores
- **Visibilidade limitada**:
	- Canal BOP não mostra incidentes de menor criticidade (decisão consciente para evitar ruído)
	- Lideranças técnicas dependem apenas dos canais BOP para acompanhar o que acontece
	- Falta ferramenta que dê visibilidade do todo sem gerar excesso de notificações
- **Problemas operacionais em War Rooms**:
	- Times abrem múltiplas salas durante incidentes (2-3 salas simultâneas)
	- Pessoas não entram nas salas quando solicitadas
	- Sala do incidente frequentemente não termina com o incidente
	- Falta pessoa dedicada de operações para coordenar do início ao fim
- **Dados atuais incompletos**:
	- Não há informação sobre quanto tempo em média os prazos são extrapolados
	- Curiosamente, P3 é resolvido mais rápido que P2 atualmente

## Transcrição

E o todo tá na lua. E o todo tá na lua.
Então, aqui um histórico rápido, de quase 3.500 incidentes classificados, 51% estão em único nível. que é P2, concentra metade praticamente, e acaba não sendo uma classificação, onde o ticket acaba caindo porque não tem nenhum critério claro de decisão.
de subir ou de descer a criticidade e um a cada dois estouram no prazo de solução 44% no P1, 49% no P2 e 41% no IP3. A meta é descumprida metade das vezes, então acaba deixando de ser uma meta, diga Tiago. Tipo, quais são os SLA's definidos para cada P? Vai trazer aqui. Tem, tem na sequência aqui. E uma outra dúvida rapidinho.
Todos esses tiktks entram naquele canal pop lá? Alguns sim, outros não. Os que tem criticidade IP1, IP2, IP3... sim, os demais não, tá bom? Ah, tá, entendi. Desculpa, basicamente hoje é onde eu acompanho o que tá acontecendo de incidentes, né?
Isso acaba não tendo visibilidade dos menores. É, que a classificação não tá correta, né, pra maioria ali. A prioridade também acaba não estando correta e não é em todos os canais que você tem efetivamente.
E aí, só reagindo a esse ponto do Maçã, putz, o não mandar todos os incidentes pro canal do B.O.P no passado foi uma escolha... Enfim, consciente, fazer sentido prático, a gente pode rever Mas, essencialmente, o objetivo era garantir que a gente não gerasse ruído Tipo, o excesso de ruído para todas as pessoas que estão naquele canal
em detrimento de incidentes de menor criticidade que só, enfim, acrescentam um pouco de latência num fluxo específico ao invés de bloquear de forma mais ampla Não, perfeito. Toda a iniciativa que eu vi de colocar todos os incidentes e aí, na minha encarnação profissional anterior, o canal de bop acabava levando todos os incidentes, inclusive aqueles automáticos do tipo intermitência.
Então, assim, o efeito sempre foi, ninguém olha praquilo. Então, eu acho que a questão que eu tô dizendo é mais, assim, que eu do ponto de vista de liderança técnica... Acabo me baseando só nos canais de bot, para saber o que está acontecendo na empresa, mas eu desconheço ou não uso, enfim, pode ser uma falha minha, uma ferramenta que me deu uma visibilidade, um acompanhamento do todo.
Bom, aquilo aí eu ia sugerir depois da apresentação, se você puder puxar aquele dashboard que o Engie tá modelando junto com os meninos de observabilidade Porque acho que isso endereça exatamente a problemática que o Marcel trouxe, que é ter visibilidade do todo, mas sem o trade-off de um canal espalmando mensagem adoidadamente.
Uhum, perfeito, show, perfeito, Thiago, tem a falar, Thiago? É que tinha, Leon, tinha aberto ali, mas... Não, eu ia comentar que eu imagino que a Belsa ia ser em cima das SLAs, tá? Mas quando você voltar lá, a gente fala mais. Eu ia falar que eu imagino que a galera nem sabe quais são os SCDS padrões. Sim, sim. É, aqui tem, né, como que tá distribuído hoje, né, P1, P2, P3, né.
Então, a gente tem aqui, por exemplo, critério de resposta de 15 minutos, aliás, os três são 15 minutos, esse é o prazo que está hoje, assim que foi definido, e uma solução aqui para P1 em duas horas e os demais em quatro horas. Então, não tem uma diferenciação, né? Então, esse é um perhaps aqui que a gente tem no modelo atual.
Então, colocar pra cima é de graça, a gente tem a mesma resposta e uma meta de solução aqui muito similar. E tecer também não muda muita coisa, então a gente tá falando de algo muito similar aqui no geral.
Então é assim que está hoje. Mas hoje a média foi? Foi. A média de solução? É, tipo assim, esses daqui são os prazos definidos que a gente deveria respeitar, vamos dizer assim. cenário ideal, né? Tá acordado em algum momento do passado. Aí cê comentou que nem metade obedecem esses pratos especificamente, ali a média tá...
Aqui eu não tenho a média de 1 em 2 histórico para a solução, 44 no P1, 49 no P2. tem o MP3, né? Estoura o prazo. Não, tudo bem. Minha dúvida era, tipo assim, a gente estoura o prazo em uma hora, a gente estoura o prazo em cinco dias. Ah, tá. Aí eu não tenho aqui a informação de ponto, né?
Posso levantar ali depois? Eu estou pedindo para o Índico. Eu sentaria que a gente extrapola muito. É, para saber o quão ruim estamos. No total, dedo pra cima, eu acho que a gente tá bem longe dessa decisão de fazer.
Bom, aí tu levanta o Rafa que daí depois a gente já traz aqui. Enquanto o Rafa procura ali, qual que é a proposta? A gente trazer seis níveis, com prazos bem calibrados e dados em uma classificação que a gente vai derivar. com base em algumas perguntas, e eu vou chegar nelas. Então a matriz seis níveis, com prazos bem distintos. Então por exemplo, P0 catastrófico. Fiquei sabendo que houve uma vez onde aconteceu isso.
Rafa, assim que deu uma parada geral, não me lembro se foi a AWS, mas enfim, parou a companhia inteira. Nesses casos, é um prazo de resposta rápido aqui de 15 minutos e uma solução no máximo de duas horas. A gente pode rever também esses prazos, tá? Isso aqui são...
perspectivas que a gente trouxe sugeridas, mas obviamente que a gente pode mexer nisso aqui, tá? É... P1 quando for crítico, uma esteira inteira trava. É uma resposta em 30 minutos, solução em 4 horas. P2 alto, a esteira funciona, mas está intermitente. Aí uma resposta de 1 hora, solução de 8.
moderado, que é um processo específico que dá trabalho extra, duas horas para a resposta e 12 para a solução, e depois aqui P4 e P5, que é baixo, que ninguém está bloqueado. 4 horas para resposta 24 para a solução e P5 muito baixo, que aí só o time dono do sistema está percebendo aqui, 8 horas e 72.
Diga Aurélio. Não, eu ia comentar. É que uma esteira inteira trava, talvez a gente tenha que, aí depois dá para a gente pensar porque é subjetivo, né? Sim. Tipo, uma esteira dentro de um time ou uma esteira dentro de um produto, né? Ou seja, então são coisas diferentes.
Às vezes eu estou impactando apenas uma esteira de um único time ali, mas assim, não estou impactando a originação. E aí o outro pergunta é, o P4 e o P5, se eles são baixos, não tem ninguém bloqueado, só o time dono tem a nota, isso é um incidente? Ele é, só que ele é tratado de uma forma diferente, uma forma bem mais leve, bem mais adequada ao contexto que ela está de criticidade.
É, mas se não tem ninguém bloqueando, isso não deveria ser um tipo de repórter de bug pro time? Aí eu fico na dúvida de mais entender, né? Posso só atravessar aqui? Que isso é uma coisa que me incomodou na Creditas há 5 anos. Chegou o momento de eu falar.
A gente na Creditas não sabe classificar incidente, serviço de request e bug. A gente não sabe, né? Se eu tenho um cliente afetado, eu tenho um incidente de baixa criticidade. Se eu tenho a esteira inteira parada, eu tenho um incidente de alta criticidade.
Por isso que eu falei no começo sobre se a gente também ia rever as questões do Me Ajuda Técnico Porque tem muita coisa que é incidente que não vira bop Tem muito incidente que cai como Me Ajuda Técnico para os times E não entram nas classificações de P1, P0 e etc e tal
Então, eu acho que é legal esse trabalho, mas minha visão é que esse trabalho faz parte de um trabalho maior. Primeiro de conscientização dentro de Projetec e das áreas. Sobre o que é um incidente, o que é uma service request e o que é um bug A gente ainda não tem isso estabelecido E quais são os processos que a gente adota para cada caso, né?
Mas deixa só eu responder a Nalu aqui, Nalu dentro do processo tem que ter um trabalho assim que eu acho que até o Aurélio, logo que eu cheguei, o Aurélio me falou. Não sei os caminhos, não sei o processo atual hoje, né, então assim... Não é só o trabalho da gente revisar a classificação, ajustar isso no Gira. Tem o outro trabalho, que é como a gente vai divulgar, como que a gente vai manter as pessoas ali abastecidas de onde elas buscam isso.
Aí ler até aquilo que a gente falou, até lá no próprio canal, né, Me Ajuda Tech, lá na descrição do canal, ter claro ali onde as pessoas precisam ir, como que elas buscam a informação, mas vai ter sim esse trabalho de conscientização, tá?
Eu tô atravessando a vez do Thiago porque ele atravessou, ele autorizou aqui no chat, eu ia comentar essencialmente que eu tinha mandado, eu fui vlogado por algum motivo e aí por isso eu caí. Mas antes de cair, eu tinha mandado os mpterns atuais, com o Silly Strike aqui do Dead Forge dos meninos. E, curiosamente, a gente resolve o P3 mais rápido do que a gente resolve o P2.
Esses são números atuais, não meta, tá? É... daí o segundo ponto, é... aí, mais direcionado pro ponto que o Chi tinha trazido, aí já ligando com o ponto da Ana Lu no começo... P4 e P5, dentro da proposta do Lê, são essencialmente o que a gente chama de Incidente Me Ajuda Tec hoje. Tem um trabalho importante de...
de cultura e treinamento com os times, uma vez a gente, enfim, conseguindo fechar as... condições macros do modelo de classificação de incidentes, o ponto central, a ideia é que esse tipo de incidente mais localizado dentro do time saia do borde do time e venha para o borde de gestão de incidentes com criticidades mais baixas.
Possivelmente não spawne uma mensagem no canal de gestão de incidentes pelos motivos pelos quais a gente já não spawna hoje Mas que os times consigam atender de forma efetiva dentro do seu próprio contexto
Eu ia pegar aqui um link da Ana Lu com o do Aurélio, então comentário dos dois. Eu acho que a gente só, o que deixou de funcionar, a gente precisa entrar mais num detalhe mesmo nisso. como o Aurélio comentou, por exemplo, a empresa inteira para, isso aqui pode ser super subjetivo, eu vou pensar muito nisso nas plataformas próximas, tipo, sei lá, Crivo ou Deu Pau.
o impacto geral em todas as esteiras de originação, só que, às vezes, uma esteira de um negócio tem uma intensidade tão grande para aquele negócio que a gente deveria considerar como Então, acho que esses critérios precisam estar mais claro do que ele significa, mas também imagino que pode ser onde a gente discuta um pouco mais.
para a gente chegar numa classificação aqui que a gente considera ideal, mas que também vai ser clara para os times, sabe? Então, ter também exemplos ali para a gente levar para o time, porque isso daqui é um instante que deveria ser bascado. precisaram. Até não sei se essa classificação é automática, né, Aurílio, se não me arrependi. Deixa eu reagir aqui, porque acho que dois pontos aqui.
Aqui a gente tá falando de priorização, e aí respondendo a pergunta do Aurélio, não é que eu tenho de P1 a P5 incidentes. Incidente é aquilo que acaba parando o negócio, é aquilo que é crítico, né, que impacta serviços alicríticos. O P4 e o P5 são requisições de serviços, solicitações ali.
Acho que é só para diferenciar que eu não estou tratando só de incidentes, a priorização é para saber o que que eu vou tratar primeiro. E aí, Ti, aqui, e aí talvez eu não tenha deixado claro no início, é para dar visão para vocês do trabalho que está sendo feito e vai ter aqui um apoio que vocês vão ter que nos dar os insumos para a gente definir o que é catastrófico e o que é crítico
porque não dá simplesmente para botar todos numa mesma classificação ali. Então aí a gente tem que entender o que que impacta o negócio, né? E aí dentro do próprio Gira, quando é um P1... A gente também tem uma descrição clara do que caracteriza P1 e os tripulantes podem consultar também essa priorização e o que está classificado dentro de um P1, dentro de um P2, dentro de um P0, tá?
Então, tem um trabalho aqui que ele é bem aprofundado para a gente poder definir isso. Esse é o tipo de coisa que não pode ser muito raso, não.
é só um ponto na minha cabeça requisição do serviço incidente são coisas diferentes a gente o incidente ele pode ser p0 p5 pelo que eu conheço de hoje, e requisição de serviços são atividades recorrentes de baixo esforço, como, por exemplo, a atividade de enviar o contrato do cliente
Isso é uma requisição de serviço, isso não é um incidente, né? É que o que eu acho que o que eu quero falar aqui, Nalu, sim, é aqui a gente tá falando das priorizações e aí vai ter o que é requisição de serviço, o que é incidente, vai ter ali o que que é um problema, o que que é uma mudança.
E aqui tá pessoal então sim aqui obviamente a gente vai explorar isso aqui de forma mais profunda né então assim quando nós tivermos abertura de um chamado Quem abre o chamado não escolhe a severidade, eles vão responder a três perguntas sugeridas que a gente pode ampliar isso e criar regras internas, inclusive para avaliar a crise.
conforme a gente comentou, né? Então, alcance, né? É um cliente externo, muitos internos, um grupo limitado, usuário único, esse muitos, quantos a gente tá falando? O contorno, existe a alternativa simples, ou existe, mas é custosa, ou ela não existe. E o agravante, tem a questão de risco, de dinheiro.
prazo legal, compliance, vencendo em menos de 24 horas, alguns exemplos que a gente vai direcionar para conseguir identificar qual é a severidade. E aí, obviamente, tem que ter esses outros pontos que vocês colocaram. Se eu tiver ali o CRIVO, cara, o CRIVO não é um, ele não é, quando entra numa situação de bloqueio de CRIVO, ele não trava, ele não é um P0, isso a gente vai ter que analisar e a gente tem que analisar juntos.
Aqui entra um ponto que a Nalu bate, eu acho que desde que eu cheguei eu lembro dela falar que a questão da gente às vezes não conseguir mapear o impacto financeiro, né? Às vezes a gente tem um incidente, uma parada, mas a gente não consegue dar essa visão do impacto financeiro aqui, né?
Então é outro ponto também que a gente tem que buscar encontrar um caminho. Perfeito. Que entra aqui no agravante, né?
Acho que até porque muitas vezes quando a gente tem alguma coisa mais para o lado do catastrófico é um fornecedor que caiu e aí a gente também tem essas compensações de contrato, né? Acho que especialmente para os mais críticos é importante a gente ter isso. E que hoje a gente não cobra, né? Hoje, assim...
ninguém afere, de fato, o que a gente tem em contrato com os fornecedores, esse ponto do Massa é importante. Então, por exemplo, nesse momento, eu pedi um projeto para a CISOpen, que é o fornecedor da ferramenta de cobrança do Recuperto. E aí eles me mandaram lá um X do projeto Só que a gente sabe que ao longo do ano Várias vezes a gente teve indisponibilidade, problema do lado deles Que não acarretou em multa dos SLAs acordados no contrato
Aí o Hélio ali tá me ajudando a montar todo esse histórico pra eu pegar isso como desconto nesse projeto. Mas hoje a gente não tem, pelo que eu sei. alguém, alguma coisa que olha e afere isso mensalmente, né? É, Nalu, respondendo aqui a tua pergunta, dois pontos, tá?
O Leandro tá fazendo um trabalho ali, aí olhando numa perspectiva de governança e de tecnologia, tá? Ele tá fazendo um trabalho ali com a Nubia de revisão dos parceiros que a gente tem, dos contratos que a gente tem, porque muitos deles... não tem um SLA definido, tá? Isso é o primeiro ponto. Outra coisa é um fluxo de a gente conseguir manter atualizado até o escalation. A gente teve dois casos no mês passado, aonde a gente foi escalar por um problema no sistema e a pessoa não estava mais nem na empresa.
Então, assim, isso é um outro ponto. E o terceiro ponto é quem é responsável por compartilhar essas informações aqui é a ITOPS. Então, ter um dashboard que vocês consigam consumir a informação do que aconteceu no mês, de quanto tempo ficou indisponível cada sistema, e aí um próximo passo, aí talvez seja realmente a gente conseguir comunicar, entrar em contato com a empresa, ver as cláusulas contratuais ali, mas aí para isso a gente vai ter que...
essa evidência, essa raciabilidade, tá? Mas isso também tá maquiado nessa revisão do processo como um todo aqui que o Leandro tá fazendo. É, inclusive de contratos, né? Porque assim, a gente tá... Nós pegamos toda uma base de drive lá de contratos e rastreamos toda ela para criar uma planilha inicial, para a gente conseguir ter uma visão geral de todos os contratos e qual é o objeto, quem são os fornecedores, quem é o owner dos contratos e tal.
É que é um trabalho agora, porque foi adquirida uma ferramenta, que é o Exitur, né? Então, essa ferramenta, ela vai fazer um trabalho de gestão de contratos, mas ela ainda não atende alguns pontos, então o time ali do Leandro, o time do Sportulim, tá...
trabalhando hoje com essa questão de planilha, mas eles vão fazer uma integração ali para manter, garantir que essa base está sendo alimentada corretamente também. Isso, exatamente. Mas essas aqui são algumas perguntas que vão nos permitir entender qual é a severidade adequada para cada incidente que acontecer.
E cada severidade vai determinar uma forma diferente de fluxo, que vai ser, por exemplo, P0, P1, P2, vai estar nos canais. BOP lá, como já foi dito. Peraí que meu mouse tá meio nervoso aqui, não quer parar, ah, parou. É... P0, P1, P2, canal vai ser colocado nos canais, vai ter postmortem.
Na prática, comunicação no canal e causa-raízes são obrigatórios. P3 vai também estar nos canais, mas não atua-se com pós-mortem. Ganha-se visibilidade, mas encerra-se em uma análise mais formal. P4 e P5 não vai estar em nenhum canal e nem ter postmortem, fica no ticket e resolve inser. Bom bom, eu vou publicar a sofia, tá? Acho que é um ponto aqui só da...
Normalmente quando a gente tá falando de uma tratativa de incidente crítico a gente tem um processo ali que já dispara, uma vez que foi alarmado, que tá com incidente, já dispara no canal, já abre uma sala e todo mundo olha para aquela sala. Uma coisa que aqui por histórico também, e isso é uma coisa que faz parte do processo do aculturamento, é que o pessoal vai lá e abre uma sala e o time vai pra outra, né? E aí alguns times ficam às vezes um pouco dispersos também, então aqui tem aquele trabalho na lua de aculturamento também, né?
Calma, meu. Eu chego ali a tempo. Tá acabando aqui. É, esse é um ponto bom que a sala do incidente nunca termine com o incidente quase. As vezes tem duas salas, Chico. Duas salas, três salas, o pessoal se divide e até pra conseguir efetivamente resolver, sabe? E tem que ter uma pessoa que é a responsável, uma pessoa de operações que vai tratar o incidente do início ao fim.
Então é a pessoa que vai coordenar ali a tratativa do incidente e vai fazer até o final ou a resolução do incidente ou se isso virar um problema. é a pessoa que também vai acompanhar esse problema até o final para dar a devolutiva. E o Zen Agente pessoal tipo nossa estamos abrindo a agenda lá para tratar o War Room.
Precisamos de alguém do seu time, Nalu, e a galera não entra. E manda mensagem aqui, só na gente.
E a Yata, enfim, pegando no gancho desse ponto que a Fá trouxe, a gente vem conversando internamente Muito

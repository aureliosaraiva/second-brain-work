---
title: Semanal CJ Tools <> Business Platform
date: 2026-08-25
datetime_madrid: "2026-08-25 16:32"
datetime_brt: "2026-08-25 11:32"
source: notion-meeting-notes
notion_page_id: 3c7ed3be185b81e1a28afa74369c8e19
notion_url: "https://app.notion.com/p/3c7ed3be185b81e1a28afa74369c8e19"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 4697
raw: _raw/reunioes/2026-08-25_semanal-cj-tools-business-platform/notion-369c8e19.md
raw_id: reu-2026-08-25-semanal-cj-tools-business-platform
---

# Semanal CJ Tools <> Business Platform

## Resumo

### Tarefas
- [ ] Paula validar se a funcionalidade de "próximo contato" do MDO faz sentido para o novo fluxo
- [ ] Adicionar rotas para as abas do visualizador de LAP para permitir links diretos
- [ ] Adicionar opção de "copiar link" nas tarefas de documento
- [ ] Revisar tela de conclusão de tarefas OTP, Vistoria e PIX
- [ ] Implementar checklist completo com lista de tarefas à esquerda e detalhes à direita
### Progresso
**Proposta de Interface Apresentada**
- Erika apresentou proposta de adaptar a estrutura de AutoFim para carteira
- Interface terá filtro de status e coluna de status mostrando a etapa do cliente no funil
- Visualizador de LAP com aba de tarefas mostrando etapas laterais com status (pendente/concluído)
- Consultor pode clicar em cada etapa para ver o que precisa realizar
**Fluxo de Tarefas Definido**
- Escolha de proposta: consultor pode fazer escolha e usar calculadora existente
- OTP, Vistoria e PIX: apenas copiar link para cliente, sem ação do consultor
- Documentos: tabela com opção de adicionar documentos, filtrada por tipo específico
- Assinatura de contrato: apenas link para copiar
**Decisões de Validação PIX**
- Validação de PIX será obrigatória para evitar problemas de fraude interna
- Mantida validação Netrim para evitar travamento no desembolso e processos manuais
- Por enquanto, PIX terá apenas funcionalidade de copiar link, sem validação direta pelo consultor
**Autenticação (OTP)**
- Decisão de manter OTP no formato atual (enviar link para cliente)
- Cliente precisa validar e-mail e telefone para assinatura de contrato
- Possível evolução futura para autoconclusão automática quando claims já estiverem validadas
**Gestão de Documentos**
- Documentos anteriores serão mantidos como histórico em caso de refluxo
- Filtro por tipo de documento mostrará apenas documentos do tipo específico
- Data e hora de envio ajudarão a diferenciar documentos em refluxos múltiplos
**Atualização em Tempo Real**
- Upload de documento pelo consultor atualiza tabela em tempo real
- Upload pelo cliente requer atualização manual da tela (não há gatilho automático)
- Status de tarefas será atualizado via etapa, não em tempo real
### Bloqueios
**Validação PIX**
- Complexidade de mostrar dados do cliente na validação PIX por questões de LGPD
- Preocupações com fraude interna ao permitir consultor inputar informações de transferência
- Decisão de priorizar simplicidade e manter validação pelo cliente
**Dados Adicionais vs Documento de Renda**
- Campo descritivo de renda instável (detalhamento de atividade profissional) está em "dados adicionais" mas é necessário para análise de renda
- Cliente pode subir documento de renda antes de preencher dados adicionais na HUB, gerando problema de informação incompleta
- Possível solução: implementar regra para bloquear upload de documento de renda antes de dados adicionais, ou incluir campo na própria tarefa de renda
**Reabertura de Tarefas**
- Dúvida sobre quais tarefas devem permitir reabertura
- Definido que tarefas de OTP, Vistoria e PIX não terão opção de reabertura manual
- Documento e oferta devem permitir reabertura para ajustes
**Autenticação de Telefone**
- OTP atual valida apenas e-mail, mas telefone também precisa de validação
- Se cliente autenticar apenas por telefone, não há confirmação de e-mail válido
- Possível melhoria futura: mostrar quais contatos foram autenticados para orientação do consultor

## Transcrição

Eu vou aproveitar que você tá nessa agenda aqui, para a gente fazer um pré-refinamento. Tchau, beleza. Oi! Oi, tudo bem? A Aurélia lembrou de nós. Não, eu tô até aproveitando, Tati, a gente tinha um refém às duas. Ao invés de tentar casar a agenda da Aurélia às duas, já que tá aqui... Eu tive aqui, a gente veio pegar a opinião da Aurélia aqui das tarefas lá do comercial.
a gente tava com saudades se fosse no escritório ele se o paralelo a gente empurrar você para dentro de uma sala aqui eu tava com a cabeça não é Eu gosto do escritório porque eu levantava, ia na mesa da pessoa, independente se ela estava em qual ou não, e resolvia o jogo assunto. Exato. Agora ela pode escolher, não tem que responder.
Então tá bom o que a gente ia refinar o checklist nem checklist já proposta completa daí a Erika já fez uma visão total geral ali a gente queria bater se faz sentido E aí a gente poderia adiantar primeiro o checklist, acho que tá aí mais rápido, faz checklist por erro, já tem a tela ali com a lista, depois vai fazendo incremental, né? Tá, fechou. Não passa 5%, ou perdão, pode falar 5%. Não, vai compartilhando aí, eu só ia falar assim, então, pra deixar bem claro o objetivo, né, a gente quer começar a trazer as features pro comercial no portal de operações, e aí tem um bloco que é de documentos.
e um outro bloco que é de edição de dados, tá? Aí a gente vai focar agora na parte de documentos, mas para a gente ter isso a gente precisa de um checklist também. para o consultor se guiar, mas mostra aí então Érica. Boa, eu acho que já comentei ontem mas aproveitar que o Aurélio está aqui também, a gente já falou de aproveitar a estrutura de autofim para carteira.
Então, só pra conceituar como seria, funcionaria o fluxo, a gente teria ali a interface. Calma aí que tem vários estudos aqui, eu não organizei o filme. esse aqui. A gente teria aqui a interface de AutoThink, só que com algumas adaptações para a gente tentar atender melhor o AutoEquity.
E aí as alterações seriam de ter um filtro aqui de status e adicionar uma coluna de status que diria status não, né, qual é a etapa que o cliente tá ali no funil. E tem um ponto em aberto aqui que a gente tem que pensar, se vai precisar mesmo, que é uma funcionalidade que tem hoje no MDO, que é o próximo contato, onde o consultor mesmo usa para...
decidir a sua priorização, se o lixo está quente ou não, ele coloca o próximo contato mais próximo. Mas esse eu tô batendo com a Paula para ver se faz sentido. Aí, clicando na linha da proposta ali, o consultor seria direcionado para o visualizador de LAP.
na aba de tarefas, que aqui ficou com uma cara de um tarefitas, que a gente tem Home Appetite, mas a ideia que a gente tem aqui na lateral as etapas, tudo que o cliente tem que passar e o status dele, se ele está pendente, se... no próximo eu mostro, né, mas está concluído e aí se tiver pendente o consultor vai clicar aqui nessa etapa e aqui na lateral mostraria o que ele tem que realizar.
aqui na escura de proposta seria, a gente mostraria as condições escolhidas e a calculadora que a gente já fez ali no detalhes da proposta, né, detalhes da proposta, a gente traria para cá. E aí ele conseguiria fazer a escura da proposta aqui certinho e concluir a tarefa. Aí, concluindo a tarefa, essa daqui é o que eu falei que eu não terminei cem por cento, tá? Essa aqui eu tenho que rever. Porque OTP e Vistoria e Pix, a ideia é que a gente só colocasse o link para ele copiar e ser redirecionado para o componente, para o cliente fazer a ação, né?
Porque não tem um que... o consultor fazer alguma coisa aqui dentro, mas a ideia dessas etapas aqui é que tenha a possibilidade de copiar o link e concluir a tarefa para indicar que deu tudo certo. E aí o PIX é o concluir é do cliente nesse caso né o PIX o que a gente poderia fazer aqui né O PIX
É, só que a gente não vai ter a validação na Netrim, né? Hoje, no BackOffice, eu acho que não tem. Poderia validar, né? Poderia. Poderia ter. É que o que a gente ficou na dúvida é a questão do que o usuário vê lá, né? Ele recebe um centavo e ele confirma, ó, essa é a minha conta.
Como que o comercial faria isso? Esqueci o seu ponto, o que o comercial faria? A gente mostraria na tela os dados do cliente que veio do Pix pra ele bater seu CTF ou não? A gente pode fazer isso? Por isso que o Pixel é um pouquinho mais complexo. Eu deixaria o Pixel só se realmente precisar muito, tá? Eu não investiria muito nesse ponto aí, tá? Porque...
Cara, PIX é o dinheiro do cliente, é o quanto vai ser depositado, tá? E assim, a gente já teve vários cenários de fraudes internos, tá? Então, eu evitaria que o consultor pudesse imputar qualquer informações de transferência. tá eu assim eu tentaria resolver esse ponto do esse problema de conversão aí né como se fosse quase quase última coisa né e também a conversão disso né
Eu não sei, mas também tem outro ponto que a própria revisão, a gente não mostra todos os dados, né? Depois que a Netrim faz a validação dos dados, a gente propõe o cliente, a gente só dá alguns... algumas partes das informações para o consultor, não sei como seria isso se a LGPD deixaria também, não sei.
É que LXPD é mais difícil porque na prática a gente já tem dados, todos os dados da pessoa disponíveis no MDO, a gente já vê tudo isso mesmo, sabe? O ponto ali seria, para a tela do cliente final, até a gente estava na discussão sobre isso, tá? Quando a gente deveria mostrar dados do cliente e quando não deveria.
Porque a gente esconde os dados do cliente ali, porque é uma tela relativamente pública ali, né? Eu posso colocar qualquer CPF, que em teoria vai na Netrin, Qualquer pessoa vai receber um PIX lá, acho que a gente deve ter validação, né, que você deve estar lá. Mas vamos dizer que o fraudador conseguisse, vai passar e liberar dados do cliente, por isso que a gente esconde, né.
Então não é um dado que o cliente imputou, é um dado que a gente buscou do cliente e expôs em tela Aqui não faria diferença, é um ambiente mais interno, mais restrito, acho que poderia ser dessa forma De qualquer forma é só bater o CPF, né? Se os primeiros dígitos do último são iguais
Ele confirma que é a mesma pessoa, o nome também ele consegue bater porque tem os dados da pessoa Eu só não sei se é o... Então é isso que o Ronaldo falou, questão de fraude, né? Eu posso colocar meu pix aqui e seguir com a proposta pra frente e colocar É que tem a checagem...
A gente checa se é da mesma titularidade, né? Acho que essa regra teria que continuar aqui Isso sim, mas a questão é que assim, cara... Aqui fora do doce é muito rápido e... Escuta uma brecha, né? É assim, é muito fácil criar uma conta com outro CPF rápido aí, né? A galera pensa que...
O TCC, o PCC é tão organizado que muita empresa de tecnologia. Não, boa, mais do que levantou bola na minha cabeça inicialmente fazer sentido, mas eu acho que até por questão de simplicidade... a gente pode continuar delegando para o cliente fazer o experimento. E sem validação, Orelê? Você acha que poderia ser feito? Só coloca o PIX, não faz validação na letrinha. Você acha que funcionaria ou é algo que a gente fica obrigatório? É obrigatório fazer a validação.
Tá. Tá.
A gente tem que verificar, porque aí isso causaria um outro problema, tá? Quando chega lá na hora de fazer o desembolso, a gente não consegue fazer o desembolso. O negócio fica travado lá na SCD e tem que ser resolvido manualmente. Por isso que a Netrinho a gente colocou aqui, né? A gente teve muitos problemas, né? De contas inválidas no depósito. E aí, isso está no contrato, aí gera uma burocracia complicada, porque tem que alterar o contrato, tem que fazer a transferência para uma outra conta que não está registrada.
Então por isso que a gente tem essa validação aqui, né? Beleza, então vamos começar assim o PIX mesmo, só com copiar link, Anikê? Aí é o que eu falei, esses que são copiar link, ele não conclui tarefa, entendeu? O usuário vai concluir por lá, não precisa do botão.
Mas então a gente vai pegar a atualização pela estepe. Pela estepe, isso. Se ele concluir, a gente avançou. Exato. Talvez não vai atualizar em tempo real. Vamos dizer que o cliente, sei lá, está no telefone e o cliente tem que estar fazendo lá. ele concluiu, não vai simplesmente atualizar aqui, não que eu não posso fazer, mas a princípio eu não faria assim, mas depois que atualizar a tela, voltar, vai estar com os dados atualizados. Mas se, por exemplo, se... eu acho que eu acabei não explicando isso, né, mas quando concluiu a tarefa anterior, tem a questão de reabrir aquela tarefa, porque se eu quero voltar ali, né, eu deixo a opção.
Nesses steps aqui de OTP, Vistoria FIX, teria como reabrir?
Boa pergunta, não sei se, assim, ter, tem... Tem, agora, teria um motivador para reabrir? Acho que não, não tem porquê mesmo, abriria automaticamente também, a gente não daria opção para alguém abrir na mão nessas. Na prática, na verdade, acho que só a oferta ali, tá? É um que faz sentido de abrir. Tô pensando aqui. O documento também. O comercial já viu que o documento tá errado?
Já pode pedir, pode querer reabrir e ajustar. É, faz sentido, porque vai ter uma validação... Enfim, vamos esperar chegar o documento default disso, vamos passar. Mas acho que é certo, faz sentido a autenticação de contato, que é o ATP, né? Esse eu estava até na dúvida se precisaria ter uma tarefa aí, acho que precisa ter ela para poder dar visibilidade, né? Mas quando o comercial estiver atendendo, Aurélia, a gente falou isso da Iala, né? Aí, ah, beleza, é no WhatsApp ali que eu estou, já conclui.
Faz sentido o usuário fazer o TP, ainda assim, mesmo conversando com o comercial, tipo, mandar o link, ó, você tem que ir lá fazer o TP pra validar teu e-mail e teu telefone. Ainda assim, eu acho que é isso, né?
Se o cliente for precisar fazer a assinatura do contrato, ele vai ter que ter o e-mail e o telefone tem que estar válido, porque senão ele não vai receber a autenticação. Ele vai ter que estar autenticado, tá? Então, assim, ele só vai precisar fazer o ATP se ele, se ele, se já tá ok pra o e-mail e telefone lá correto, né?
É, mas as causas que ele tem que completar esse app, é por aí que eu sei, que ele teria que fazer. Claro, que o usuário vai ter que fazer, porque o telefone, se fosse só pelo telefone, a gente até pularia, né? Porque normalmente, normalmente não, obrigatoriamente a comunicação do comercial com o cliente é pelo telefone.
seja por ligação, seja por WhatsApp. Então, esse a gente meio que garante que a pessoa tenha acesso ao telefone. O e-mail não tem outro... não tem como saber, né? Então, ele precisaria confirmar no ATP mesmo. É que assim, a gente até poderia, por exemplo, abrir mão da confirmação que o cliente tem posse do e-mail, telefone, né?
na jornada, porque ele tá falando com a pessoa por telefone, quem inputou foi o consultor e eu espero que o consultor escreva corretamente ali, tá? Só que... Por si só, isso não é o suficiente para o cliente abrir mão de autenticar, ele vai ter que autenticar em algum momento. Autenticar, sim. Então, no processo de autenticação, eu já estou fazendo OTP.
Sabe, pra poder eu autenticar, eu tenho que fazer o ATP É que depende, cara, porque a gente tá falando de dois contatos que eu posso autenticar, né? Não, mas aí eu escolho um só, né? Eu vou validar um só e vou seguir, não preciso validar os dois, né? Mas vamos dizer que ele usa o telefone para autenticar, aí não vou saber se o e-mail é válido ou não, porque ele só autenticou pelo telefone, recebeu o código por SMS, então não teria essa confirmação, sabe?
Mas eu acho que vale deixar, por enquanto, para a pessoa fazer o TP e talvez a gente concluir automático, assim, no futuro. Porque eu entendi o que você falou, porque pensando no mestre antigo, o comercial tem o lead de ponta a ponta. Ele leva até o final, obrigatoriamente, não volta mais pra... Não que não volte pra outro serviço, mas o comercial vai estar sempre em contato. Nesse cenário, não precisa de ATP, porque o comercial vai fazer com que o cliente assine, ele vai forçar de alguma forma, vai mandar esse link pro WhatsApp, se não chegar no e-mail, qualquer coisa do tipo.
Então é mais tranquilo. Só que talvez a gente não faça assim, a visão do comercial, né? Talvez seja, tipo, eu faço aqui, a continua, eu faço aqui, o usuário continua. Se o usuário for seguir sozinho, depois de determinada etapa... Eu preciso que ele tenha feito a validação, né? Então, é melhor manter, por enquanto, o ATP desse formato mesmo, de mandar o link, né?
Mas e-mail, e-mail, é só e-mail hoje em dia né, até esqueci disso. É, esse é o problema da tela de ATP, a gente tem que resolver a parte lá depois. Ela tem telefone, mas não vai ser para todos os usuários. Mas quando tiver telefone, seria interessante aqui a gente mostrar também qual que foi autenticado, talvez, né? Teria como fazer isso? Mostrar qual contato está autenticado, está validado?
É, mas por quê? Só pensando aqui. É, se ele só validou o e-mail e largou no meio, o consultor poderia orientar certinho, né? Qual que seria o... É que ele não consegue... Bom, ele consegue, mas se ele largar no meio não conclui a etapa. É, a etapa vai continuar pendente. O consultor sabe que ele ou não fez ou fez pela metade, mas ele não terminou tudo. Isso aí na...
Se o consultor acessar o dado dessa pessoa, tá lá no Backoffice de Pérsico, tá?
Isso mostra lá o que tá validado e o que não tá validado, tá? Isso, daria pra trazer aqui. Aquela visão de person, trazer na tela. É, lá tem a aba de autenticação, tá? E aí ele mostra detalhes ali de todos os claims, né? E o status de cada... de cada cliente
Inclusive, é uma coisa que a gente tem para melhorar lá no ATP também, né? Se as claims estiverem validadas já, talvez eu nem precise pedir um ATP para o cliente no site. Poderia autoconcluir já, né? Tem o que a gente precisar fazer. É, e assim, dá pra gente evoluir essa questão de validar pelo consultor que é, tipo, eu posso mandar um link pro e-mail e clicar.
Ele clica e eu confirmo já. Ah, boa. Confirmação em base de código, você é pro clique dele. É, assim, eu não preciso necessariamente mandar a pessoa para a tela do cliente. Claro, a gente tem que falar com o time de autenticação, é porque esse impacta a plataforma de autenticação.
informação, né? Mas... e é uma feat que tem que desenvolver lá, né? Mas assim, dá para evoluir de outras formas aqui, tá? Que é o... pedir confirmação do e-mail e telefone da pessoa, tá? sem necessariamente pedir para a pessoa fazer a autenticação no site, né, por conta própria. Eu vou afirmar aqui, né, eu só vejo o problema de afirmar aqui, ah, não é problema.
É que daí teria que fazer isso que você falou, teria que ou clicar no link lá, ou... Isso, quem vai confirmar é o cliente ainda, né? O cliente vai concluir, tem que clicar no link e confirmar que existe, né? Não tem e-mail ou telefone, né? Boa, e aí quando for as tarefas de documento, aqui o exemplo é de documento de identidade né, é o mesmo esquema, a mesma estrutura, aqui falamos sobre a tarefa, o botão de concluir e aqui a tabela de documentos com a opção de adicionar o documento ele conseguir mostrar.
ele conseguir adicionar. Aqui o comportamento eu não coloquei, não mostrei, mas seria o mesmo modal na lateral que a gente tem lá no Decisões Assistidas para adicionar. E aí eu gostei da ideia aqui de mostrar o documento e deixar filtrado pelo documento que a gente tá falando aqui.
Então se ele adicionou aqui o documento de identidade, mostraria o documento de identidade. e os outros documentos não mostraria, só para entender que já existe um documento anexado que é de identidade, né? Até ajuda também no caso de refluxo, né? Porque se voltar, a gente já consegue ver também quais são os documentos anteriores que foi pendenciado.
E isso é em tempo real pessoal, então sei lá, o consultor tá em linha com o cliente, ele fez, já aparece aí?
atualizar a tela sim. Depende da atualização de tela, não tem um gatilho para automatizar. Se for o consultor colocar o documento em tempo real, a gente consegue já atualizar a tabela na hora aqui, já para botar o documento novo. mas para o cliente fazer no consultor não tem tempo real aqui, tem que atualizar a tela. Tá bom, devemos dar essa orientação. E tem um problema com esse atualizar a tela também, talvez para revisar...
a primeira aba, né? É, porque as abas não tem rota, né? Não sei se foi feito proposital na época, mas talvez dê para colocar rotas para as abas também, tá? Até para essa questão que era que eu falou, tipo, eu vou sair lá da aplicação, vir aqui direto na aba de tarefas, na prática não vai, porque eu não tenho cubo jogar para a aba de tarefas...
É, então por falta de... Só porque não precisam de zonar. Mas assim, tipo, back-office de person, de consignado, autofin, todos eles tem. Então acho que já é uma tarefa inicial que eu daria pra fazer com esse outro título. É, até porque, assim, a coisa mais comum que tem é link pra lá, link pra cá e rolar planilhas com um milhão de links aí, né?
que a operação usa, né? Então, é importante ter um link que vá direto para a água, né? Exato. Boa. E galera, o que eu ia perguntar, é até um comportamento que eu não sei como que acontece hoje. Quando a gente tem um refluxo, documento de identidade acho que menos, né, mas, por exemplo, o Render Residência. Quando a gente tem um refluxo, a gente abriria uma outra tarefa aqui.
Se a gente filtra por tipo de documento, o documento que a pessoa enviou antes, ele continua sendo listado aqui, certo? Sim. Faz sentido remover? Mantemos como histórico? Acho que mantemos como histórico. Eu acho que é até bom pra ele entender o que deu errado naquele documento, e aí ele já vê o anterior, só que eu acho que como eu melhorei a futura, seria de alguma forma indicar...
Ah, você tem a data dos enviados agora? É, pela data dá pra saber, né? É, é. Até a gente colocou a hora, vale até considerar ir no layout pra ter data e horas de data de criação aí. Porque a hora faz diferença num refluxo que rola várias vezes no gírio Eu fiquei só pensando se isso não pode ser um problema pra gente Num cenário de análise automática
Mas se a gente for evoluir para uma análise automática, a gente provavelmente mandaria todos os documentos daquele tipo. É que a análise automática, ela já roda lá no upload, né? Ela já acontece hoje. A gente roda o... salva o document.id, né? Gera o document.id e manda pra trust, né?
Já manda na hora. Aí ele já valida na hora. É que hoje a gente não tem validação, então ele retorna a grey zone e sempre cai a informação manual de formalização. Mas pensando em comercial, por exemplo, formalização, digamos que eu não levo para o usuário resolver, eu levo para o comercial resolver, aí teria-se o teatro os problemas, ele teria que subir um documento novo aqui, está falando com o cliente, sobe um novo.
Não tem um problema, na verdade, ele vai ver na hora que já tinha um, ele colocou um novo e tem um novo ali, né? Então, talvez não seja de problema. O que talvez seja legal é o que eu sei que eu vi, ó, nem em arquivo, tá? Porque na aba atual de documentos...
Aliás, Mito, na tabela tá certa, né? Acho que na tarefa lá de documento só que tá documento 1, documento 2 e documento 3, que tem o nome do arquivo na tarefa. Ah, é. É, exato. Lá talvez seja legal ajustar pra, não sei se vai dar uma clareza maior do que qualquer tipo de documento límite Na verdade agora eu não lembro, tá nome...
Ah, não, é, eu acho que tá documento... É que tem alguns casos que é tipo, quando eles vão analisar, é documento frente, documento verso, e por isso a gente acabou colocando lá a nomenclatura, mas na tabela tá sempre o nome do arquivo mesmo. Ah, boa, pode ficar certo, dá pra diferenciar pelo arquivo. Boa, aí os outros tipos de documento é a mesma coisa, tá? A estrutura, só que aí filtraria pelo documento em si que a gente tá coletando aqui.
quando aparecesse. Aí, eu falei do link aqui, mas o assinatura de contrato também seria a mesma coisa, ele teria só o link disponível para ele copiar e enviar para o cliente fazer a assinatura, tá? E uma coisa que eu esqueci, que eu até anotei, é de colocar o copiar link aqui também nesses componentes, nessas tarefas, que são de documento, porque ou ele pode adicionar ou ele pode ir lá copiar e enviar para o cliente fazer.
o envio ele mesmo, né? Então, isso tá faltando aqui também, mas eu acho que era isso a visão, gente. Como que ficou dados adicionais ali? Eu não cheguei a ver ele. Não coloquei, eu queria fazer primeiro a visão que eu tinha feito antes e eu não coloquei dados adicionais, mas seria praticamente colocar aqui no lugar do campo da tabela os campos.
É isso mesmo. Obrigado.
E aí é de patrimônio, e o da renda estável é o da profissão lá, e aí teria os dois campos aqui. Não vai ter uma opção em que está, entre astas, fechado, fica a lista inteira ali, né? Sempre que você acessar tarefas, vai ter uma tarefa aberta. Essa é a ideia. Estou perguntando só para a gente... Sempre vai estar numa coluna à esquerda a lista de tarefas, na direita a tarefa em si. Não tem um cenário em que eu não tenha a coluna da direita.
É isso, é. É isso. Tá, porque eu tô pensando pra criar o checklist lá já, como é que a gente faria. Acho que já farei nessa estrutura também, tá? Como primeira entrega. A gente faria a lista completa de todas as tarefas, no menuzinho à esquerda. E na direita seriam todas iguais a de UTP que a gente viu, que é só o qualquer link. É, eu só queria entender se teria como colocar alguma coisa aqui embaixo, alguma informação adicional. Porque eu sei que na historia a gente tem as informações de fornecedor, de...
status alguma coisa já no back-office, se não me engano, acho que não desdão existidas e eu acho que talvez a gente poderia colocar aqui já. De ATP, você diz, ou dos ATPs? De Vistoria. Ah, tá. É, não sei se importa. É que eu tô pensando em fase A, né? A gente primeiro vai fazer uma entrega só com a listagem, sem ação ainda. Uma segunda entrega é ação de proposta, que depois a gente já tem, poderia trazer. Então a gente já tem a estrutura pronta, né?
Mas pra fase A nesse sentido. Boa, sim. Mas dá pra fazer, né?
O que eu ia comentar, galera, é que eu acho que o campo de descritivo ali da renda, que a gente falou de renda instável. Eu acho que não pode ficar em dados adicionais, porque hoje ele não fica no step de renda. É nos dados adicionais realmente? Não, é que eu acho que são dois... Você está falando do renda mínima ou do... Aquele canto adicional para a renda instável é de detalhamento do detalhamento da atividade pessoal.
É, isso é dado adicionais mesmo, no componente de renda a gente, acabei de lembrar que a gente tem aquele dado de renda comprovada, acho que era isso. o pessoal de crédito coloca não decisões insistidas lá no back office, não sei se é isso que a gente queria mostrar. Não, não, era descritivo mesmo, sei lá, o que a pessoa faz e tudo mais. Eu achei que estava associado com a renda. Ele é por causa do conceito lá, Ronaldo, de que o documento de renda é trust.
não é person, e o detalhamento teoricamente é person, estou falando person mas eu não lembro, mas eu acho que é, o detalhamento profissional né, que são dados profissionais, tipo em person então a gente chama de dados adicionais, mas na prática ele está servido como dados de person adicionais
Qualquer atualização de dados de peso da pessoa. Isso, talvez... Talvez não, acho que é isso, porque o cliente nunca... Nenhum dado da LAP, tô pensando aqui, rápido... Nenhum dado da LAP que o cliente informa. Então, basicamente, a tela é dada de person, aí esse campo faz sentido mesmo, tá ligado? É, eu acho que o único ponto é que gera uma certa amarração no processo, né?
Porque se eu recebo um documento de renda, de uma pessoa de renda instável, e eu já abro a tarefa de análise desse documento... Sem ter feito dados adicionais, eu chego no backup com menos informação. Deixa eu entender. Ah, entendi. Isso é um problema que a gente já criou na tela lá, tá? É. Hoje a HUB consegue...
a pessoa consegue escolher, quando ela cai na HUB ela consegue escolher por onde ela vai isso já é um problema, porque ela pode subir o documento antes de preencher os dados adicionais como é um corner case muito específico, a princípio não é um problema, mas faz sentido
Para análise de renda eu preciso dessa informação obrigatoriamente. Então ela não deveria deixar o cliente subir um documento de renda antes dele passar por dados adicionais. Essa é uma regra que talvez a gente tenha que levar para a Rambi no futuro. Ou, como o Ronaldo falou, colocar na tarefa específica. Lá na tarefa de subir o documento de renda, eu já pedi o detalhamento da atividade profissional quando necessário. Só que a gente mistura...
um escopo e um componente, dois escopos e um componente. Os dois entidades ali. Obrigado.
Rapidinho, só pra eu sair, pra mim o Shakirishima é essa tela aí mesmo, só com, sem nenhum... Sim, é o menu do lado esquerdo ali. Ah, tá bom, é que você falou, Renan, da Érika, fazer alguma coisa do Shakirishima, tá bom. Gente, vou precisar sair da minha aqui, tá? Falou, gente! Falou!

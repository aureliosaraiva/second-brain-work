---
title: Aurelio / Thiago - Inner Source em DE
date: 2026-06-23
datetime_madrid: "2026-06-23 18:32"
datetime_brt: "2026-06-23 13:32"
source: notion-meeting-notes
notion_page_id: 388ed3be185b81eba2d5f76096427e8a
notion_url: "https://app.notion.com/p/388ed3be185b81eba2d5f76096427e8a"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 2208
raw: _raw/reunioes/2026-06-23_aurelio-thiago-inner-source-em-de/notion-96427e8a.md
raw_id: reu-2026-06-23-aurelio-thiago-inner-source-em-de
---

# Aurelio / Thiago - Inner Source em DE

## Resumo

### Tarefas
- [ ] Mapear e tornar explcita a lista de dependeancias do dia a dia com Dados (ex.: publicae7e3o de eventos, mudane7as, criae7e3o/liberae7e3o de ingestf5es), para orientar onde criar autonomia via inner source.
- [ ] Analisar as principais dependeancias (incluindo canto orner e CDP) e identificar o primeiro processo a matar: reduzir dependeancia para criar ingeste3o.
- [ ] Apresentar para Zanon um plano de evolue7e3o/autome7e3o para reduzir dependeancias e aumentar autonomia.
- [ ] Organizar com Cleo uma *work session* de Communication para mapear ecossistema, criar documentae7e3o e aumentar visibilidade (incluindo operae7e3o de Twilio).
- [ ] Mapear o ecossistema de Communication (onde este3o Hermes, ActiveCampaign, etc.) e usar o projeto de descontinuar o Hermes como oportunidade para nascer todo documentado e facilitar operae7e3o por engenharia.
- [ ] Para App/Mobile: organizar os pontos de autonomia e fazer uma *work session* para clarificar processo de build, impacto de testes e autonomia por mf3dulo; coletar dores das e1reas mais dependentes e das que ainda ne3o rodam no app.
- [ ] Revisar se o projeto do Lfacio (criae7e3o/manutene7e3o de mf3dulos via ferramenta) este1 realmente simples o suficiente para qualquer pessoa, alinhado ao objetivo de autonomia.
### Progresso
- Objetivo principal reafirmado: reduzir dependeancia entre times e aumentar autonomia, com foco em ter processos mais self-service (ex.: menos dependeancia de tickets/DBRE).
- Identificada oportunidade inicial em Dados: criar ingeste3o ne3o deveria exigir dependeancia; he1 exemplo de trabalho atual via configurae7e3o na AWS e falta clareza/autome7e3o.
- Discusse3o de infraestrutura/dados: Kafka aparece como possedvel alavanca; he1 hipf3tese de separar cluster transacional vs. analedtico.
- MLE: percebido como tendo pouca dependeancia com engenharia e mais com DS; preocupae7e3o de que MCP possa aumentar demanda e gerar muitos tickets se ne3o houver modelo/padre3o.
- Communication: de1 para inner source, mas falta uma vise3o clara do ecossistema por causa da fragmentae7e3o em mfaltiplas aplicae7f5es (antes uma aplicae7e3o orquestrava e-mail, Kafka, WhatsApp).
- Contexto cultural/te9cnico: reconhecimento de uma cultura que refore7a e9 complexo e dificulta mudane7as, gerando pouco investimento em evolue7e3o do codebase e prefereancia por criar apps novos ao inve9s de manter os antigos; foi citado alinhamento de restringir criae7e3o arbitre1ria de novas aplicae7f5es.
### Bloqueios
- Caixa preta em Dados: ne3o este1 claro quais se3o as demandas/processos recorrentes (ex.: eventos, mudane7as, ingestf5es), dificultando inner source e autonomia.
- Falta de automae7e3o e de substituie7e3o por mecanismos de autonomia quando algo vira ticket (perda de autonomia sem contrapartida).
- Dependeancia com DBRE por geste3o de acesso (meta de reduzir/eliminar).
- Gargalo de conhecimento em Communication, incluindo dependeancia de poucas pessoas com contexto (ex.: Twilio) e pouca compreense3o do ecossistema por parte do time.
- App/Mobile: medo de tocar no app e dificuldade de dar manutene7e3o por stack/contexto; falta clareza do processo de build e do impacto de mudane7as/testes por mf3dulo.

## Transcrição

A Sofia tá de férias. Babar é objeto de luxo aqui. É complicado. E morando fora ainda, sem uma rede de apoio grande, mais difícil ainda. Qualquer coisa você divide com a galera que mora aí. Eu puxei esse papo aqui, cara, acho que nem é tão urgente, mas eu tô enchendo muito o saco da galera
porque eu quero ter zero dependência de IDE. A dependência entre os times. E aí o Maçom que comentou lá, mandou uma threadzinha e tal, vocês conversaram. E aí acho que os dois times, se eu não me engano, que você trouxe que eram mais complexos, talvez a gente fazia o inner source.
Communication gap, né? Aquisição me parece que é um pouco mais tranquilo. Eu queria pegar mais a sua visão sobre o que a gente consegue fazer para evoluir isso lá também, o que você acha que de fato são os problemas e tal? Vamos começar por dados, tá?
Eu acho que talvez não tá claro nem pra gente quais são as demandas que tem independência com dados, sabe? publicação de eventos, alguma mudança da vida. O que realmente é feito nesse dia a dia? Isso, por exemplo, hoje é uma caixa preta. Eu não conseguiria fazer inercência.
Cara, como é que eu disponibilizo ela na...
Porque às vezes não precisa de um grande estudo. Cara, como é que eu libero uma ingestão de um banco de dados? Hoje a gente faz isso via configuração na AWS. Eu acho que tem várias coisinhas desse tipo aí. Não tá claro como é que a gente faz para fazer isso.
Falta automação. Só que aí entrou um ponto de atenção. Por exemplo, um dos pontos é que o time tinha autonomia, tá? E foi mais fácil cancelar ele e mover para um ticket e tirar a autonomia do time. Mas não substitui por alguma coisa que desse autonomia.
Eu acho que K3 é impossível fazer uma coisa em dado. Mas eu acho que a gente precisava mapear essas dependências de forma clara. O que ela fez de dados, a gente conseguiria entregar autonomia. Mas modificar o funil já existente deveria ser factível. Fazer o campo calculado direto no security para enviar para o Mixpanel?
A gente pode pensar em alguns mecanismos aí. Mas do meu ponto de vista, por exemplo, eu com o contexto Acreditas, eu não conseguiria fazer imersão em dados. Mas eu concordo com você. Eu acho que de automação... A gente precisa apresentar para você e para o Zanon principalmente.
Tem uma dependência com o DBRE que é o que a gente tá tentando matar agora, que é por causa de gestão de acesso só. E o que eu vejo de potencial? O Kafka é um negócio que a gente estava discutindo um tempo atrás. Ali, claro que também é muito utilizado no time de engenharia.
Ou se a gente deveria até ter dois clusters, um para o transacional e outro para o analítico, por exemplo. Mas o que eu vejo de maior potencial é a ingestão, assim. Para mim não faz muito sentido a gente ter uma dependência para criar uma ingestão. Esse para mim é o primeiro processo que daria para a gente matar.
Fazer parte da entrega do time de engenharia e produto? Eu vou pedir para o time para a gente fazer uma análise das principais dependências. A gente tem dependência? Olhando pro corner, né? Aí eu tinha esquecido de CDP aqui. Porque eu acho que os principais são esses.
Da camada de refinamento, da camada raw para a camada... ali já é muito produto de dados, aí já entra muito numa esfera. Mas é um bom ponto aqui.
A gente ainda pode ter o time de dados atuando, revisando, dando suporte. Muitas vezes, beleza, deixa lá, coisa simples. Cara, vamos pra MLE, tem algum ponto que você acha? A parte da liberação do MCTP está com o IML?
Isso, esse está com o MLA.
Pessoal que estava liderando lá o projeto, para ele mudar a configuração do LLM para GitHub a partir da abertura de PR. Sim, mas eu acho que MLE tem pouca dependência com engenharia, tem mais dependência com DS e afins e lá a galera já atua de maneira end-to-end, por exemplo.
Agora com essa parte do MCP aí, isso deve aumentar a demanda. Se a gente não criar um modelo ali, a gente vai começar a abrir um monte de ticket para LLM. A gente não começou nesse nível ainda de complexidade. Mas esse é um bom ponto, assim. Eu acho que vão ter duas dependências que eu enxergo dentro desse cenário com o MLE, que vai ser a criação dos MCPs.
E quando a gente padronizar também a criação de agentes via full code, que pra mim vai acabar virando o modo padrão da galera de engenharia desenvolver os agentes. É algo que ninguém está fazendo ainda, mas eu imagino que em algum momento isso vai acontecer e vai começar a produzir bastante.
Cara, comunicação eu acho que daria para o pessoal fazer inercência, tá? Mas eu consigo fazer inercência lá, tá? Então não é tão ruim assim. Eu acho que o ponto principal é compreender o ecossistema, Cara, onde que tá o Hermes, onde que tá o ActiveCampaign?
Eu acho que falta uma visão do como o ecossistema de comunicação está organizado. Era uma única aplicação, apesar dela ser Python. Ou seja, ela que dispara e-mail, ela que manda evento Kafka, ela que manda WhatsApp. No final ela orquestrava tudo, então era mais fácil de ter uma visão clara.
Agora com várias aplicações, é um pouco mais difícil de entender. Então ali eu acho que talvez seja mais a gente divulgar. A gente tá com o objetivo de matar o Hermes, né. Pra facilitar. Aí eu acho que dá para a gente aproveitar esse projeto também para ele já nascer todo documentado e a gente trazer para engenharia.
Para vocês conseguirem operar mais. Ali tem uma questão histórica que eu sempre achei a galera bem fechada. que os times desenvolvessem alguma coisa assim, tá? O pessoal não sabe como funciona a plataforma de comunicação. Desde o time original de comunicação que tinha, né?
A Dinan que ficou mais tempo. Cara, a minha percepção é que o time tinha pouca compreensão de como funcionava esse sistema de comunicação. Tinha muito com o Gabriel, na época. Me parece que o pessoal tem pouca compreensão ali, tá? screen.
Mas eu ainda tenho percepção de que eles compreendem pouco. Eu tive algumas conversas com o Tom quando estava fazendo o processo de integração com a nova plataforma de comunicação. Nova plataforma de organização dialética, e eu tive a impressão de que ele compreende muito pouco do restante do que ele diz.
Eu tive uma conversa com ele e ele tinha dificuldade de compreender algumas coisas de PU. Mas eu acho que comunicação ainda dá para resolver. Para a camada 3 tem que ter inercância ali dependendo do recurso. Tá.
Eu concordo também sobre o Tom. A gente tá tentando trabalhar pra ver se ele consegue... A última avaliação dele não foi tão positiva também. Uh
A gente estava ali vendo o que a gente consegue fazer ou não, mas eu acho que ali criou-se uma cultura depois. Acho que é um ambiente hostil a receber alterações. É, tipo, sabe quando você fica falando "isso é tão complexo, isso é tão complexo" e você vai criando isso?
Desde quando eu cheguei lá, eu venho falando pro pessoal: "Galera, mas por que a gente tá fazendo isso? Por que a gente não consegue liberar isso pro time fazer?" Sempre teve um medo, um receio muito grande, tipo, "Não, mas isso aqui é complexo, se deixar para as áreas, isso aqui pode impactar a Creditas inteira."
Tem outro discurso que eu fico indignado. A gente fala isso que o carro de auto vai morrer há seis anos. O Cordial tem oito anos só. A gente não evoluiu a aplicação, não evoluiu o MDO. Aí o pessoal não dá evolução. O time não evolui tecnicamente para compreender o codebase.
Não fazem as melhorias para facilitar o dia a dia de manutenção e isso vai gerando uma bola de neve de dificuldade no dia a dia. Vai morrer, vai morrer, vai morrer.
O fato da gente repetir ser um dia inteiro faz com que a gente não evolua a aplicação. Vamos criar aplicação nova em vez de resolver a antiga. Cara, esse é um ponto...
É uma bosta, mas é real, isso acontece pra caramba. Não vou dar manutenção nisso porque a gente vai matar isso e vou criar uma coisa nova. Parece que resolveu no último offsite que a gente ia restringir a criação de novas aplicações. Porque a pessoa estava criando aplicações de forma arbitrária.
Comunicação acho que a gente resolve com documentação e com contexto. E conversando pra galera, tipo, cara, eu acho que tem uma barreira em comunicação pra mim, que eu acho que eu preciso pensar em como fazer com que... A gente está com uma pessoa só com contexto de Twilio lá mais forte.
um gargalo maior, Alisson. Então acho que dá para a gente matar bastante dependência com as áreas. Para também conseguir operar a Twilio, para fazer ajuste da fila de atendimento. Talvez uma work session de communication? não talvez a crítica inteira, né?
Sei lá, talvez fazer uma apresentação de work session aí Talvez a partir da criação da documentação e dar um pouco mais de visibilidade. Cara, eu curto bastante. Eu vou organizar isso com a Cleo, pedir para ela puxar isso daqui. A gente já coloca como parte do plano.
Isso aqui vai ser um marco. A gente vai mapear tudo. Aproveitar uns minutinhos para falar de app? Eu acho que a gente tem duas barreiras aqui. É como que o código na minha máquina, sabe? que é muito parecido com reaction normal, deveria ser fácil a gente codar na máquina.
O time talvez conseguiria dar mais manutenção. Eu não vou mexer lá porque... As pessoas já ficam com medo quando tocam em um app. Cara, é outra stack que eu não consigo dar manutenção. Pouca gente consegue. Tem outras pessoas fora do contexto técnico.
Tem uma missão para a Lancartel?
Esqueci o nome dela.
A lei de aquisição, né? Não sei se é a Letícia, mas sei lá, tanto faz. Tem uma menina lá que consegue agora fazer isso.
Sim, ela consegue, tá? Isso acho que a gente consegue resolver, tá? Eu acho que isso não tá claro para todo mundo. Ou seja, a gente tem vários modulovinhos. Como que funciona o processo de build? Só quero fazer um teste impacta, por exemplo, o ecossistema inteiro? Não, é só o meu módulo?
Aí talvez a gente possa entrar naquele projeto do Lúcio. Como é que isso funciona? Eu consigo criar módulo a partir do Lucio? Como que é o processo, a gente consiga resolver também um pouco mais de autonomia também.
Sim, e quando tem criação de novos módulos agora, a gente está criando tudo via Lúcium. A manutenção via Lúcia deveria ser muito simples. Se ela não for simples de uma maneira que qualquer pessoa deveria fazer, a gente não está atingindo o objetivo do Lúcio.
O que eu pensei aqui, a gente dá uma organizada nesses pontos e fazer uma work session também. O que a gente vai fazer lá? E talvez pegar algumas áreas específicas que tem mais dependência? com o app de PicCollage, pegar com elas quais são as principais dores.
com outras áreas que ainda não estão rodando no app. Sim. Eu tenho que fazer isso a nível core do mobile e não a nível módulo. Tem algumas coisinhas que são mais complexas. Quando estou falando de tela, formulário, layout, o time deveria ter autonomia.
Eu acho que o ecossistema é um pouco mais... foge um pouquinho do padrão, aplicação, API, database, né? Sim, são Communication e App. Comunication tem as APIs, mas tem todo o processo. E talvez o mais distante, que mescla um pouco de infraestrutura, com um monte de coisa, é um cenário mais distante da engenharia. Mas eu concordo também que tem muita coisa lá que daria pra gente dar bastante autonomia já de uma maneira bem mais simples.
Mas eu acho que talvez falta primeiro a gente trazer clareza do que são os processos. para vocês e talvez colocar como primeiro objetivo a gente criar uma cultura de inner sourcing no processo de ingestão. Mas se a gente conseguir, acho que o time de dados tinha que ter uma mindset de levar as coisas para configurações de repositórios.
Cara, não deveria ser uma barreira fazer as coisas porque em último caso eu tenho o Cloud para entender o que o repositório faz de configuração. Estou falando de um airflow da vida que tem um monte de dag, né? Cara, é fácil, a galera coloca o arquivo ali, o processo roda um deploy, que valida o Avro, tá automatizado o processo, sabe. Configuração, crio o Kong, toda vez que faço deploy ele junta todas as configurações.
Então, se a gente conseguisse levar mais... Simplificar o processo. Fechou, eu vou conversar com eles. Valeu, amigo. Falou.

---
title: Estação IA briefing
date: 2026-10-20
datetime_madrid: "2026-10-20 17:31"
datetime_brt: "2026-10-20 12:31"
source: notion-meeting-notes
notion_page_id: 3ffed3be185b8117a62ae563e1c24da7
notion_url: "https://app.notion.com/p/3ffed3be185b8117a62ae563e1c24da7"
series: null
type: null
language: null
topics: []
people: []
has_summary: true
has_transcript: true
transcript_words: 1217
raw: _raw/reunioes/2026-10-20_estacao-ia-briefing/notion-e1c24da7.md
raw_id: reu-2026-10-20-estacao-ia-briefing-2
---

# Estação IA briefing

## Resumo

### Tarefas
- [ ] Compartilhar apresentação anterior com detalhes técnicos para servir de insumo
- [ ] Revisar o PDF compartilhado
- [ ] Perguntar ao Dan sobre o fluxo de instalação do Harness
- [ ] Recalibrar e criar classificação de agentes (online, offline, uso pessoal vs autônomo)
- [ ] Implementar enforcement no Light Relay para obrigar declaração de agentes
### Progresso
- **Apresentação preparada:** Uma apresentação de 20 minutos está pronta e foi considerada ótima
- **Agente Zelador em desenvolvimento:** O agente chamado "zelador" está sendo construído como um agente de desenvolvimento (dev agent) que começará com manutenção mas evoluirá para features
- **Integração planejada:** O agente deverá abrir isla de execução para o Zelda 2 executar e seguir todo o fluxo
- **Fase de aprendizado:** Por ora, o foco é gerar aprendizado e fazer funcionar no formato atual, antes de pensar em colocar no ar
- **Agentes em produção:** Foram mencionados exemplos de agentes autônomos já funcionando: agentes de back-office (time da Maria), agente de sales, agente de collection
### Bloqueios
- **Limitações técnicas:** Fragment (Mixpanel) tem várias limitações de API e MCP
- **Custo de tokens:** Quando o fluxo roda de forma autônoma, não usa mais conta Cloud gratuita e passa a usar API Price pagando por token, com custo significativamente mais alto
- **Questões sobre Harness:** Há estranhamento sobre o fluxo de funcionamento do Harness, que está amarrado ao Cloud Code
- **Classificação de agentes:** Atualmente há \~80 "agentes" declarados em produção, mas muitos não são verdadeiramente autônomos - rodam em máquinas pessoais e param quando a máquina fecha
- **Necessidade de taxonomia:** Falta clareza sobre o que constitui um agente de fato (autônomo, baseado em triggers) versus ferramentas pessoais ou assistentes que dependem de interação humana

## Transcrição

E agora só o que?
Opa, tô ouvindo. Falei. Sim.
É assim.
Caramba!
Obrigada.
Tchau, tchau.
Ok, tá beleza.
Ele já tá produzindo filho já.
Não, você pode arrastar a tela para o lado ali e ele vai aumentar. Ah, não vai mais? Ah, tá, tá, tudo bem. Eu não consigo ler aqui, então...
Essa aí, eu começaria como, que decisão nunca deveríamos, com uma palavra muito forte, eu acho. Dá você, é isso, cara, dá você nada, assim, hoje a decisão que a gente não delegaria são X, Y e Z, né, eu concordo, faz sentido. É, daqui a uma semana eu não sei, mas, cara, daqui a um ano vai ser outro mundo, e as premissas que a gente usa agora, daqui a um ano, cara, elas vão ser quebradas.
Então, a palavra nunca é forte.
Então vale a apretação.
Eu diria que quais habilidades que eu tenho hoje gerariam problema para as habilidades do futuro. Porque no final a gente tem um monte de habilidades e elas são vieses de restrição do nosso dia-a-dia. Porque a gente está moldado numa linha de raciocínio, e essas habilidades que a gente desenvolveu no passado, elas também geram bloqueios para avançar.
É quase a habilidade que eu deveria perder para as habilidades novas do futuro.
Quanto tempo tem para a apresentação? 20 minutos.
Tá. Eu vou fazer o seguinte também. Eu vou compartilhar contigo... Onde é que tá aqui?
a apresentação que eu tinha feito pra isso, então você pode ir ali, cara, se quiser fazer só uns ajustes ali, se você quiser pegar alguma coisa, mas a sua tá ótima já, tá?
Eu fiz essa apresentação com 130 detalhes técnicos para o público mais aberto e eu acho que ela pode servir de insumo também.
Fechou, então. E aí, cara, eu vou dar mais uma olhada no PDF que você mandou ali, tá? E também, se tiver alguma dúvida, me diz aí.
Tá bom.
Claro que ela manda.
O Fragment é o Mixpanel, mas o Fragment tem um monte de limitação de API e de MCP. Já fazendo. Tá bom?
Ah, tá. Beleza, só para vocês provarem.
Tchau, tchau.
Uhum.
Certo.
Legal. Cara, eu acho que é sensacional isso aí, e eu acho que faz bastante sentido, né, inclusive depois conectar isso com... É que a gente chamou de zelador ali, cara, mas ele é um agente de desenvolvimento, é um dev, certo? a gente já deu o apelido porque o Zelda queria dar o apelido lá pra ele mas no final ele vai começar com manutenção, mas ele vai evoluir pra features e isso aí nada mais é do que features então eu acho que esse agente aí, ele deveria abrir a isla de execução pro Zelda 2 executar e seguir todo o fluxo
Por ora, cara, é irrelevante estar conectado a ele ou não, acho que o acerto é de gerar aprendizado aí, né, e fazer ele funcionar do jeito que tá aí, tá? Até depois pra gente entender como que a gente colocaria isso no ar, né, porque tem mais conectividade, que coisas que, por exemplo, os alunos não têm ali, né.
A gente tem o consumo de tokens, né, que é muito mais alto, por exemplo, pra esse tipo de coisa no Cloud Code. Assim, com a sua conta do Cloud, sai praticamente de graça, né? Quando eu pego todo esse fluxo aqui e coloco ele pra rodar de forma autônoma, eu já não uso mais a sua conta. Eu já uso IPI Price e eu pago por token, ou seja, o custo...
Não sei ainda, mas aí ele consegue montar o post ali do stalking pra ver como é que tá funcionando.
Não, isso, você não chegou aí até o final ainda abrindo o pé. Ah, tá. Então ainda você tá construindo ainda, né? Você tá construindo os hipóteses e só por esse momento, né?
Então, mas ele está rodando até onde?
Então, é isso que eu perguntei, mas ele abriu o pé em como com o Harnik, né?
Então, como que você instalou o Harness aqui?
Uhum.
Eu estou achando estranho esse fluxo, não estou duvidando que funcione ou não, estou achando estranho o fluxo.
Porque o Hines hoje está meio que amarrado a funcionar no Cloud Code, né?
Ah, tá. Vou perguntar pro Dan.
Outra coisa que eu queria ver contigo ali, é que a gente vai precisar recalibrar a O que que a gente tá chamando de agente, tá? Isso o geral não acredita, tá? Porque... é... assim. A gente tem muita coisa que a gente tá chamando de agente, tá? A gente tem, falando ali, 80 agentes que você comentou aí em produção, né?
Na minha visão, pra mim, a gente não tem tudo isso aí de agente, porque eu acho que a gente precisa separar, ou pelo menos classificar, que tipo de agente a gente tá classificando como produção. Por exemplo, se eu tenho um agente que tá rodando só na minha máquina, ele não é um agente, ele é uma ferramenta pessoal.
Pra mim, ele é um agente se ele for autônomo, né? E aí a gente tem alguns fluxos dentro da crise que hoje são agentes de fato, tá? Por exemplo, os agentes de back-office lá que o time da Maria tá trabalhando, ou seja, ele funciona sozinho, baseado em triggers, ou seja, ele não depende de alguém humano e ali apertar um botão.
O agente de sales, que o pessoal tá criando lá, ou seja, ele tá interagindo, o agente de collection, o zelador, só que tudo que roda na máquina das pessoas... Se eu fechar minha máquina e parar de funcionar, ele não deveria ser considerado um agente. Ou a gente considera ele como agente, mas eu acho que ele precisa classificar o que é um agente online, um agente offline, um agente de uso pessoal.
para a gente classificar, para até ter compreensão clara do que a gente está falando de alívio. Parece que a gente está colocando um monte de gente de profissão autônoma, mas na verdade não é 100% autônomo os 80 gente que a gente tem ali. Talvez uma classificação, cara, ajude bastante a gente a ter isso bem mapeado também.
Esse daí que a gente vai começar a rastrear e vai começar a colocar os enforcement, né? Então quem vai usar a Light Relay vai ser obrigado a declarar um agente, né? E aí a gente vai ter visibilidade com mais clareza do que passa por ali, né? Só que aí existe um monte de outras agentes, como por exemplo esse seu aí, que está rodando a sua máquina. Mas ele não é online, se você fechar a sua máquina, ele não funciona mais. E aí eu tenho vários, por exemplo, até o agente do jurídico.
Não sei, eu tenho agente do jurídico lá, que a galera usa, eu tenho agente do, sei lá, contradoria, que a galera tá usando lá, roda na sua máquina, né? Se fechar a máquina, não funciona. Mas como é que o agente eu pego? Declara-se agente, né, e diga, olha, esse aqui é um agente de uso pessoal e esse aqui é um agente de uso autônomo, não acredito, eu não sei, tem que pensar nas classificações.
Fechou então.
Fechou, valeu.

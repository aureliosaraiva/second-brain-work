# **ð Observações**  

 out. 26, 2026

## **Ajuda agente produto**

convidado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Ajuda agente produto](https://calendar.google.com/calendar/event?eid=NThoZjhuMHE1Mjh0NmlyOXMxNWZ1NDZodHIgbWFyY29zLm1hc3VjaGlAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?usp=drive_web&tab=t.5n7j1l6jakxl) 

  
  

### **Resumo**

Desenvolvimento do agente de Inteligência Artificial e arquitetura autônoma discutidos.  
  
**Desenvolvimento e Teste Inicial**  
Desenvolvimento de agente de Inteligência Artificial usando OpenHands aprovado.  
  
**Arquitetura e Custos**  
Proposta de arquitetura alternativa baseada em issues do GitHub apresentada.  
  
**Revisão e Monitoramento**  
Pull Requests validadas por desenvolvedor humano antes do merge para produção.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Arquitetura de portões de aprovação baseada em labels** A substituição de aprovações interativas no terminal por um fluxo baseado em issues, labels e um usuário autônomo dedicado foi debatida pela equipe.
  - **Critério de abertura de issues para descobertas de IA** A proposta de abrir uma issue separada para cada item descoberto pelo agente para triagem humana foi discutida durante a revisão do fluxo.
  - **Limites de execução para loops de monitoramento** A implementação de tetos e limites de iteração nos loops automáticos de autocorreção foi debatida para evitar custos excessivos com LLM.

  
  

### **Próximas etapas**

  - \[Marcos Masuchi\] Demonstrar fluxo: Demonstrar o fluxo de funcionamento do agente em sua máquina para permitir a análise detalhada da dinâmica, compatibilidade e possíveis bloqueios.
  - \[Marcos Masuchi, Aurelio Saraiva\] Agendar reunião: Agendar uma reunião de acompanhamento para continuar a demonstração do fluxo e discutir a arquitetura dos agentes autônomos para as 12:45 (horário do Brasil).

  
  

### **Detalhes**

**Desenvolvimento e Teste Inicial de Agente de Inteligência Artificial**: Marcos Masuchi relatou a construção de um agente de Inteligência Artificial utilizando o OpenHands, integrando dados do Datadog e do Redshift para análise de métricas de negócio ([00:02:03](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.7ar47s918yh8)). O código foi desenvolvido no repositório \`autofim-app\` em alinhamento com Vanderson ([00:03:00](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.1lch3c69ucuq)). O agente sugeriu um teste via Flagsmith, o qual foi aprovado por Vanderson e implementado em produção, alcançando conversão superior à versão de controle após ajustes de tráfego de 10% para 50%, e posteriormente reduzido para 20% ([00:02:03](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.7ar47s918yh8)).

-----

**Demonstração Prática do Fluxo e Diagnóstico de Infraestrutura**: Aurelio Saraiva solicitou uma demonstração ao vivo do fluxo completo na máquina de Marcos Masuchi para compreender a arquitetura e identificar eventuais incompatibilidades operacionais ([00:03:53](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.iyxfjcnneutj)). Durante o processo, Marcos enfrentou falhas de autenticação com a Amazon Web Services e restrições de abertura de navegador no Ubuntu, contando com o suporte de Aurelio para reiniciar os comandos no terminal ([00:04:55](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.cs0xg1rsgm3s)).

-----

**Execução do Protocolo de Teste e Geração de Hipóteses**: Marcos Masuchi demonstrou o protocolo de teste \`prompt.md\` no OpenHands, configurado para ler o Datadog e o Redshift, capturar pontos de fricção na jornada e maximizar a conversão ([00:11:29](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.ni6ph45a271w)). O agente executou o plano e pausou em um ponto de aprovação humana (gate 1) para validação da hipótese gerada por um subagente crítico utilizando o modelo Gemini Flash via LiteLLM ([00:12:45](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.80cuqr698bnt)).

-----

**Arquitetura de Execução Autônoma e Gestão de Custos no GitHub Actions**: Aurelio Saraiva ponderou que aprovações humanas síncronas em sessões ativas do GitHub Actions aumentam os custos por minuto, bloqueiam workers e esbarram no limite de timeout de duas horas ([00:14:58](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.j4jxby60gllh)). Para mitigar esses problemas, Aurelio apresentou uma arquitetura alternativa baseada em issues do GitHub, gerenciamento por labels (\`approve\`/\`reject\`) e um usuário autônomo dedicado (\`credit-agent\`) para conduzir discoveries, refinamentos e aberturas de Pull Requests de maneira assíncrona ([00:16:02](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.z80evacxm3u4)).

-----

**Análise dos Resultados de Descoberta e Mapeamento de Issues**: O agente de Marcos Masuchi concluiu a fase de discovery, gerando cinco hipóteses ranqueadas por pontuação de objetivo, como opções de financiamento e melhorias na página inicial do portal ([00:20:50](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.6aiz6gact4kw)). Marcos apontou a necessidade de refinar o prompt para que o agente selecione automaticamente a melhor opção de conversão, enquanto Aurelio sugeriu a abertura de uma issue individual para cada item para viabilizar execução paralela ou priorização por produto ([00:21:51](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.eagz5b5f14z)).

-----

**Revisão de Código, Ciclos de Monitoramento e Guardrails**: Aurelio Saraiva explicou que as Pull Requests são abertas pelo usuário \`credit-agent\`, revisadas por outro agente externo e validadas por um desenvolvedor humano antes do merge para produção ([00:24:35](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.ibdv8qxsg8r5)). Marcos Masuchi descreveu a rotina de monitoramento contínuo de métricas e guardrails, ao que Aurelio ressaltou a importância de implementar loops baseados em rotinas cron e limites rigorosos de execução (máximo de três tentativas) para evitar custos excessivos de consumo de Large Language Models ([00:25:56](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.3w1qtq2u6oxd)).

-----

**Interrupção da Sessão e Agendamento de Acompanhamento**: Devido a um conflito de agenda com uma reunião de revisão mensal de cartão de crédito, Marcos Masuchi interrompeu a execução do OpenHands ([00:28:35](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.oinzxwq0pr9n)). As partes interessadas combinaram retomar a sessão de alinhamento técnico às 12:45 no horário do Brasil ([00:29:25](https://docs.google.com/document/d/1iLCxhXo4qu-778hO8t0oMvuLkaGZUCHFt8PVI8snA7g/edit?ouid=108913238464406425154#heading=h.n1lcb4najsla)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=54c0g0nWM7ByOXjmsmS4DxIQOBEQAjIGCIoCIAAYAwg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 26, 2026

## **Ajuda agente produto - Transcrição**

### **00:01:11**

  

**Marcos Masuchi:** Leoro,

**Aurelio Saraiva:** E aí, Muk? Beleza,

**Marcos Masuchi:** tudo bem?

**Aurelio Saraiva:** tudo ótimo aí?

**Marcos Masuchi:** Beleza, tudo certo, tudo tranquilo nas terras brasileiras,

**Aurelio Saraiva:** É, aí Brasil sobreviveu, né? Aí, ah, não sei o que que vai rolar nos próximos dias, né? Sabe como é que é, né? É sempre uma caixinha de surpresa, né?

**Marcos Masuchi:** maluquí,

**Aurelio Saraiva:** É,

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** o Brasil tá muito dividido,

**Marcos Masuchi:** Você vota daí,

**Aurelio Saraiva:** então é,

**Marcos Masuchi:** cara. Você consegue, você vota daí?

**Aurelio Saraiva:** é, consegui votar, consigo. Fui votar não,

**Marcos Masuchi:** Não,

**Aurelio Saraiva:** porque é longe, né? Eu ten que ir até Barcelona, né, para voltar.

**Marcos Masuchi:** mas isso que eu ia perguntar, né? Eles devem marcar num ponto,

**Aurelio Saraiva:** Não, cara,

**Marcos Masuchi:** deve ter três pontos no país,

**Aurelio Saraiva:** vou gastar.

**Marcos Masuchi:** né? Madrid,

**Aurelio Saraiva:** Não, não,

**Marcos Masuchi:** Barcelona,

**Aurelio Saraiva:** não, cara. Não faz sentido. Vou gastar 200 € eh para ir voltar.

**Marcos Masuchi:** o versus uma multa na no Banco do Brasil de R$ 5.

  
  

### **00:02:03**

  

**Aurelio Saraiva:** Não, nem muta. Eu vou lá e justifico.

**Marcos Masuchi:** Ah, é verdade. fica pelo pelo GPS,

**Aurelio Saraiva:** Eu eu justifico porque eu não preciso eh eh não preciso.

**Marcos Masuchi:** é, pelo aplicativo.

**Aurelio Saraiva:** É, então, cara, 200 € porque é o tempo do do metrô, né? Aí acontece. São 2 horas de metrô, né? Deixa eu ver. Duas não, 3 horas de metrô. de metrô, não, de de trem, né, para ir lá voltar. Aí mais 3 horas para voltar e ainda gasta 100 €. Fora comida que eu tenho que gastar lá também. É muita vontade.

**Marcos Masuchi:** Aurélio, tô na tô na luta aí, cara. construindo o o agente. E aí assim,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** bem bem interessante. Eu tô eu vou eu vou levar na manfa de de AI os resultados. Ele ele ele fez a implantação, né? E primeiro primeiro ele sugeriu implantar em 10%, depois, na verdade eu coloquei 10%, aí subiu para 50, aí ele puxou as métricas, ele sugeriu reduzir para 20. 20, eu reduzi para 20. E agora as métodas estão bem boas,

  
  

### **00:03:00**

  

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** assim, inclusive a conversão final do da variante tá melhor do que do que a do que do controle.

**Aurelio Saraiva:** Tá. Você fez isso,

**Marcos Masuchi:** Eh,

**Aurelio Saraiva:** você fez isso com operands,

**Marcos Masuchi:** open hands.

**Aurelio Saraiva:** né? Você fez isso e você fez uma fature testando pouco semiro.

**Marcos Masuchi:** É o, eu, eu construí ele no openhends,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** ele lê o via data do Dog. E aí agora eu coloquei umas bases do Red Shift para pegar também métrica de negócio.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí ele só repositório de autofim, ele lêu o código de do repositório. Autofim traço app, tá alinhado lá com o Vanderson. Vanderson também tá acompanhando.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí ele propôs um teste usando flagsmit. Então eu consegui usar o Flagsmith, ele ele abriu a o teste no Flagmit, propôs a por request e o Vanderson aprovou.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí entro em produção e aí eu fico monitorando.

**Aurelio Saraiva:** Tá.

**Marcos Masuchi:** Então agora eu tô dentro do openhend só monitorando.

  
  

### **00:03:53**

  

**Aurelio Saraiva:** Ah, beleza. Eh, antes da gente pensar em qualquer coisa de de como que a gente coloca um ali, eh, eu precisava eh eu precisava que, cara, você me mostrasse o o fluxo inteiro funcionando na sua máquina e você compartilhando e tudo mais para poder

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** entender e tudo mais.

**Marcos Masuchi:** Pode ser.

**Aurelio Saraiva:** Assim pode pode ser assim,

**Marcos Masuchi:** Agora,

**Aurelio Saraiva:** eu não tenho nada depois aqui, tá? Então você não tem outra agenda depois, né?

**Marcos Masuchi:** deixa eu ver aqui, carço. Ah, isso aqui é do início, né?

**Aurelio Saraiva:** Porque eu preciso porque eu preciso entender a a dinâmica que assim,

**Marcos Masuchi:** Deixa eu pensar aqui.

**Aurelio Saraiva:** né? Porque eh eu preciso saber se você tá usando algum inclusive alguma coisa que não é que é incompatível,

**Marcos Masuchi:** Tá, pera aí.

**Aurelio Saraiva:** por exemplo, para rodar autônomo, que às vezes você não não percebe por causa e porque funciona, sabe? Funciona no local.

**Marcos Masuchi:** Deixa eu pensar aqui só uma coisa, ó. Por que que ele não fez aqui?

  
  

### **00:04:55**

  

**Marcos Masuchi:** Deixa eu ver com Cloud aqui. Vamos fazer um teste.

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** É só pegar os comandos do que os comandos que eu que eu rodava aqui. Nie. Deixa eu ver se a VPN tá ligada. Você tá vendo minha tela aí?

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** Por enquanto eu só tô abrindo ali a conexão com o com a WS.

**Aurelio Saraiva:** Sim, sim. Uhum. Tô acompanhando aqui.

**Marcos Masuchi:** Ele pega o ele pega do data do Dog e pega do WR Shift. Aí pro WR shift preciso da WS. U que que ele tá pedindo aqui? A não tá abrindo no browser. Cara, mas você tem quanto tempo aí, Aurélio?

**Aurelio Saraiva:** bastante.

**Marcos Masuchi:** Que eu sou lento, cara.

**Aurelio Saraiva:** Não, não, eu tenho bastante tempo aí.

**Marcos Masuchi:** Quanto tempo você tem ainda? D você tá trabalhando ainda enquanto eu tô trabalhando também.

**Aurelio Saraiva:** É, eu tô olhando meus agentes aqui, né?

**Marcos Masuchi:** Seus agent você tá Pode crer. Eu sou lento,

**Aurelio Saraiva:** Eu eu cheguei eu cheguei a eu cheguei a a 30

  
  

### **00:08:11**

  

**Marcos Masuchi:** cara.

**Aurelio Saraiva:** simultaneamente.

**Marcos Masuchi:** Nossa,

**Aurelio Saraiva:** Sim, a minha máquina ela ela pediu, por favor,

**Marcos Masuchi:** pediu arrego.

**Aurelio Saraiva:** eh, por favor, para, derruba esses agentes aí.

**Marcos Masuchi:** Caramba.

**Aurelio Saraiva:** Não chegou assim, eu tive que tive que fazer outra coisa com a minha máquina aqui porque eh parar algumas coisas, pausar porque começou a não aguentar que assim, olha que eu tenho muita, eu tenho 48 GB de RAM.

**Marcos Masuchi:** Nossa, pera aí que agora eu fiz o negócio aqui. Eu não

**Aurelio Saraiva:** É, se tenta eh tenta dar eh control C aí mais duas.

**Marcos Masuchi:** Aonde?

**Aurelio Saraiva:** vezes no terminal. Isso. Aí beleza. Ele fechou.

**Marcos Masuchi:** Agora eu colo aquele comando,

**Aurelio Saraiva:** Isso. Agora faz de novo para ver se ele

**Marcos Masuchi:** é porque eu tô conectado agora, entendeu? Pera aí, não é isso. Pera aí,

**Aurelio Saraiva:** é. Você pode só botar setinha para cima.

**Marcos Masuchi:** deixa eu pegar o mesmo porque eu tô conectado.

**Aurelio Saraiva:** Se você botar setinha para cima, ele vai pegar o mesmo comando.

  
  

### **00:09:22**

  

**Aurelio Saraiva:** É isso.

**Marcos Masuchi:** Eu tô acostumado com o Claud me falar o que tem que fazer, cara. Não, um ser humano, entendeu? Ó lá, operation not supportered. Que m\*\*\*\*, cara. Que tá acontecendo aqui? Eu já conectei já.

**Aurelio Saraiva:** Você já acessou ali, digitou o código.

**Marcos Masuchi:** Aqui, ó. Eu não sei se você tá vendo se ele tá te mostrando ou não, né? Não tá te mostrando.

**Aurelio Saraiva:** Ah, não, o browser não, mas Eh

**Marcos Masuchi:** Tá aqui, ó. Solicitação aprovada. Aprovei a solicitação de acesso da WS. Não sei o que tá acontecendo. Perguntar pro Clou aqui se tem alguma coisa. Ah, está tudo certo. Aviso do Giô, só quer dizer que o buntu não consegue abrir o navegador. O login continua esperando, mas eu já fiz.

**Aurelio Saraiva:** Ah,

**Marcos Masuchi:** Volte ao terminal,

**Aurelio Saraiva:** então então faz o seguinte,

**Marcos Masuchi:** mostre uma mensagem e o open abre em seguida. O código pode se inspirar.

**Aurelio Saraiva:** dá um digita eh aperta contrtrol c novamente mais duas vezes.

  
  

### **00:10:34**

  

**Aurelio Saraiva:** Isso já escreve só o open hands.

**Marcos Masuchi:** Ah, open hands já é deve abrir open hands direto.

**Aurelio Saraiva:** Isso.

**Marcos Masuchi:** Já vai abrir, ó. Cara, a única coisa que eu não consigo aqui, que eu não gosto, não dá para copiar e colar o comando no penh? Você tem que escrever, né? Ou você sabe alguma manha?

**Aurelio Saraiva:** Eh, copia e colar. Eu não sei,

**Marcos Masuchi:** Ah,

**Aurelio Saraiva:** cara.

**Marcos Masuchi:** é. Não, isso ele só ele só aceita escrevendo.

**Aurelio Saraiva:** Pior que porque eu uso open sem interface,

**Marcos Masuchi:** Até pesquisei o Ah,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** como que você faz isso?

**Aurelio Saraiva:** É, é para rodar via Git Hub action não tem interface,

**Marcos Masuchi:** Ah, tá bom. Ah,

**Aurelio Saraiva:** né?

**Marcos Masuchi:** você não você não você foi direto no GitHub Actions,

**Aurelio Saraiva:** É,

**Marcos Masuchi:** né? Você não usou isso aqui.

**Aurelio Saraiva:** é isso. Eu não passei pela pela interface.

**Marcos Masuchi:** É, sim, sim. Ó, eu tenho um eu tenho um protocolo de teste que é um prompt.

  
  

### **00:11:29**

  

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Opa. Pronto. MD. Ô, Aurélio, eu tenho que sair daqui 11:45, tá? tempo.

**Aurelio Saraiva:** Não,

**Marcos Masuchi:** Tá bom.

**Aurelio Saraiva:** tranquilo.

**Marcos Masuchi:** Você tá vendo aí todo, né?

**Aurelio Saraiva:** Aham. Tô vendo sim.

**Marcos Masuchi:** Ele vai,

**Aurelio Saraiva:** Tá aí.

**Marcos Masuchi:** eu vou depois dar um,

**Aurelio Saraiva:** Aí, esse pronto que você fez, o que que ele faz?

**Marcos Masuchi:** ele leu,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** vou te explicar bem resumido, tá? Ele tem um prompt que diz para ele ler o datadog, ler o shift, capturar eh bug, não bugs, capturar pontos de fricção na jornada e ele vai ter uma função objetivo final que é maximizar a conversão. Então o que vai sair aqui é diferente do teste que eu tô rodando em produção, porque o teste que eu tô rodando em produção, eu tinha só data do Dog,

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** então ele só pegou raid clicks. Agora eu tô pedindo para ele maximizar a conversão, então talvez ele traga coisas mais complexas.

**Aurelio Saraiva:** Tá, entendi.

  
  

### **00:12:45**

  

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** Então eu vou dar auto low mé aqui, ó, para ele aprovar tudo. O que que ele vai fazer aqui, cara? Ele vai, ó, tá, ele tá até mostrando ali o agent plan. Aí ele vai trazer um diagnóstico, ele vai formar alguma hipótese e aí vai ter um gate de aprovação da hipótese.

**Aurelio Saraiva:** Tá aí. Aí esse comando aí ele vai abrir o PR também.

**Marcos Masuchi:** Não, aí agora não. No só depois.

**Aurelio Saraiva:** Ah, tá.

**Marcos Masuchi:** Ó, ele fala aqui, ó, ele faz, tá vendo? Você tá lendo aqui, né? Ele ele ele stop no gate um.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí a gente aprova a hipótese. Aí ele vai montar flag, vai parar no gate 2. Aí no gate 2 eu falo: "Monta PR". Aí ele monta PR e deixa a flag pronta.

**Aurelio Saraiva:** Tá? E aí,

**Marcos Masuchi:** Só que a Flag só entra

**Aurelio Saraiva:** aí quando ele fica, por exemplo, quando ele para no primeiro gate, que você tem que aprovar ali, né?

  
  

### **00:13:59**

  

**Aurelio Saraiva:** Ele fica no terminal aqui com uma esperando você aprovar.

**Marcos Masuchi:** fica,

**Aurelio Saraiva:** Ah, tá,

**Marcos Masuchi:** eu tenho que aprovar porque eu escrevi isso deliberadamente que a que eu quero eu quero ver qual que é

**Aurelio Saraiva:** tá, entendi.

**Marcos Masuchi:** a hipótese.

**Aurelio Saraiva:** Ah,

**Marcos Masuchi:** E aí ele tem um agente crítico aqui,

**Aurelio Saraiva:** entendi.

**Marcos Masuchi:** ó, critical subagent, que ele roda para questionar a hipótese.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** E eu tô usando um modelo que acho que é o Gemini Flash, se eu não me engano, que nem era tão bom, mas tô com ele aí. E via light ll.

**Aurelio Saraiva:** Vi, tá. Ah, tá. Porque eh enquanto tá rodando aí, né, só para explicarem, é que assim, quando a gente tá rodando de forma autônoma, né, esses gatos aí que são humanos, né, eles não existem, né,

**Marcos Masuchi:** Mas eles não podem vir pelo Slack.

**Aurelio Saraiva:** hã porque isso significa que eu tenho que

**Marcos Masuchi:** Eles não podem vir pelo Slack.

**Aurelio Saraiva:** manter manter uma sessão ativa eh no GitHub action, né, até que você aprove, tá?

  
  

### **00:14:58**

  

**Aurelio Saraiva:** Yeah. Eh, e isso faz com que a gente aumente o custo,

**Marcos Masuchi:** M.

**Aurelio Saraiva:** o custo de de rodar, por exemplo, a gente paga por minuto pela máquina, né, do GitHub. E aí é eh ela vai ficar pendurada, né, durante o limite. Agora imagine que eu tenho eh eu tenho 10 eh 10 processos, né, hipóteses rodando ao mesmo tempo, né, eh 10 ficam paradas. Ou seja, eu tenho 10 worker bloqueando todos os outros agentes. Eles não conseguem mais avançar, né? Por quê? Porque não consegue escalar tanto dessa forma. Fora o custo que tá vindo, vai vir na fatura depois, né? Eh, e o outro que eu ponto ali, não, até acho que esse o tem o curso, tá? E aí também tem um time out, ou seja, o próprio GitHub, ele vai matar o processo depois de duas horas se ele não se se a gente não der uma proof, né? Ou seja, né?

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** E aí isso faz com que perca toda a sessão.

  
  

### **00:16:02**

  

**Marcos Masuchi:** aqui eu não vejo problema desde que se a gente colocar aprovação humana na PR, na PR request,

**Aurelio Saraiva:** É, é que não,

**Marcos Masuchi:** Como que funciona o zelador?

**Aurelio Saraiva:** não,

**Marcos Masuchi:** O zelador você tem aprovação humana na P request,

**Aurelio Saraiva:** não será mexendo isso,

**Marcos Masuchi:** né? Você tá abrindo agora pra pra IA, né?

**Aurelio Saraiva:** isso.

**Marcos Masuchi:** Você vai colocar com ele?

**Aurelio Saraiva:** O que o que acontece que enquanto eu abro aqui, eu vou compartilhar minha tela com você também tá rodando aí, só para eu vou te explicar um uma parte do fluxo aqui. Você tá vendo minha tela aí, né? Eh, imagina o seguinte, tá? Você tem primeira a primeira etapa aqui, vamos tirar esse aqui que é o a gente que faz o discovery, tá? Essa primeira etapa, né? Ela se conecta aqui ao datadog, né?

**Marcos Masuchi:** Mhm. Ja. Red shift.

**Aurelio Saraiva:** E o headshift. Shift. OK. Eh, só que como que eh isso aqui funcionaria para ser um um gate, né, para eh autônomo, né?

  
  

### **00:17:26**

  

**Aurelio Saraiva:** Então, assim, ele primeiro faz o discover aqui. Uma vez que ele faz o discover, né? Eh, qual que é o artefato? Ele vai gerar um artefato aqui pra gente, tá? Esse artefato aqui, ele vai ser uma táxo. Ixo não é um PR, tá?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** É apenas um uma a descrição como se fosse gira,

**Marcos Masuchi:** Mais especificação.

**Aurelio Saraiva:** uma descrição de tudo que acontece ali,

**Marcos Masuchi:** No.

**Aurelio Saraiva:** tá? Como é que a gente geralmente controla isso aqui? A gente controla isso aqui por labels, tá? He. Eh,

**Marcos Masuchi:** Угуm.

**Aurelio Saraiva:** então vai ter lá uma eh vai ter uma hipótese, né, no caso que ele aprovou ali, e eu vou ter label, né? Então assim, você pode marcar uma label que é do tipo eh, sei lá, approve, né, ou reject,

**Marcos Masuchi:** Boh

**Aurelio Saraiva:** tá? Eh, uma vez que eu eu marco a label como approve, né, um outro agente, tá, eh, vai começar a fazer, sei lá, o refinamento,

**Marcos Masuchi:** Угуm.

  
  

### **00:18:29**

  

**Aurelio Saraiva:** tá? E aí um outro a gente vai desenvolver, desenvolv e aí funciona assim, tá? Então assim, todo processo basicamente são eixos, tá? Inclusive, né, o refinamento aqui ele ele não pula de um agente para outro, né? Ele o que que ele tem? Ele tem uma eh meu mouse, eu tô com teclado diferente aqui. E aí me aqui eh nada mais é do que uma outra iso também. Ou seja,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** aí essa isa agora ela é uma iso que ela tá com uma label de refinada ou pronta para desenvolvimento. Um outro agente vem e pega. Ou seja, são vários microagentes, né, que estão executando de forma independente e eles se comunicam, né, e via eixos, né, em si, tá? E e outro ponto aqui é eh diferente da sua máquina, né, onde você usa o seu usuário, aqui não tem como usar o seu usuário, tá? Eh, aqui eu tenho um usuário, tá, que se chama credita cá.

**Marcos Masuchi:** Aham. Sim.

**Aurelio Saraiva:** E esse usuário aqui?

  
  

### **00:19:55**

  

**Marcos Masuchi:** Eu tô estudando repositório. A gente estudou esse repositório aí para montar do actions.

**Aurelio Saraiva:** Isso. Mas é, isso aqui também é um usuário, tá? Em si.

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Não é só, não é só o repositório, ele é o usuário de de agente de agente autônomo, tá? Então é ele que vai gerenciar. Ou seja, o discovery aqui ele vai rodar com esse usuário, a ISO, né?

**Marcos Masuchi:** Tem

**Aurelio Saraiva:** Ela vai ser criada por esse usuário no refinamento e tudo mais. Quando for abrir o PR, né? Quem abriu o PR é esse usuário que abre o PR,

**Marcos Masuchi:** legal.

**Aurelio Saraiva:** né? Então o PR é aberto por esse por esse usuário aqui,

**Marcos Masuchi:** Orell,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** quem dá o approval rejecting no label? Como que acontece isso?

**Aurelio Saraiva:** Esse aqui, aqui pode ser humano,

**Marcos Masuchi:** É um

**Aurelio Saraiva:** tá? Pode ser humano. Ou eu posso ter, por exemplo,

**Marcos Masuchi:** agente que julga.

**Aurelio Saraiva:** vou dar o, sei lá, o um aqui, sabe?

  
  

### **00:20:50**

  

**Aurelio Saraiva:** Posso ter um aqui que verifica isso,

**Marcos Masuchi:** É,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** no seu caso,

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** como que é no debugs?

**Aurelio Saraiva:** o do meu bugs, eu mando tudo pra frente. Eu não tenho um agente de de aqui.

**Marcos Masuchi:** Ó, saiu aqui a hipótese. Quer ver?

**Aurelio Saraiva:** Sim, deixa eu vou dar foco na tela aqui. Pera aí.

**Marcos Masuchi:** Tá vendo aí? Dá,

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** dá para falar.

**Aurelio Saraiva:** T vendo vh

**Marcos Masuchi:** Data dog, blá blá blá. Responderam estão operacionais. Visão de negócio e oportunidades. Python headsft não está configurada neste ambiente. Python loopers sucesso. Abaixão segad ranqueadas por object score opção financiamento foiida por teror objetivo score blá blá blá impacto na conversão portal de entrada no Discord R. Ó tem uns raid clicks aqui no no login parece aí.

**Aurelio Saraiva:** M.

**Marcos Masuchi:** Financiamento nova proposta. Aí mesma coisa aqui, ó. Tem uma taxa abandono alta. Ele traz um monte de coisa, ó.

  
  

### **00:21:51**

  

**Marcos Masuchi:** Etapa de seleção de condições de proposta, home do portal, ajuste de clareza, reduz do usuário ou financiamento, impacto na conversão, tela de acompanhamento. Aí eu posso escolher qualquer um desses, ó,

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** que eu quero investigar mais a fundo. Vamos escolher esse último aqui.

**Aurelio Saraiva:** Tá, mas pera aí,

**Marcos Masuchi:** Eu gostei.

**Aurelio Saraiva:** mas pera aí. Vamos pera aí.

**Marcos Masuchi:** Fala.

**Aurelio Saraiva:** V dar uma pausa aqui, tá? Ele trouxe todas essas daí, tá? Isso aí é o que seria daquele ponto que eu comentei sobre o discover aío que você aprova o que o que quer fazer.

**Marcos Masuchi:** Ainda não aqui. Ainda não. Aqui ele ele ele deu uma abertura, ele falou: "Ó, eu estudei aqui e eu vejo que tem que tem cinco cinco linhas de atuação dados que eu peguei. O que você acha que faz mais sentido aqui?

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** E depois eu preciso refinar o prompt, porque no fundo eu já coloquei no prompt que eu que eu quero que ele maximize conversão. Então no fundo ele deveria pegar desses itens aqui o que mais maximiza a conversão e ao invés dele abrir para mim ele deveria me trazer já uma para estudar uma sugestão.

  
  

### **00:22:49**

  

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Ou nem me traz nada. Eu falo assim, ó, ele ele mesmo decide que ele vai estudar o cinco e ele vai para cima.

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Aí esse não é o gate um ainda, entendeu?

**Aurelio Saraiva:** Tá. Porque isso aqui eh o que que funciona, como é que funcionaria essa parte aqui inicial, tá? que eu que eu entendo. Talvez a gente possa ter uma etapa mais ali. A etapa de discover que eu tenho ali, né? Ela vale datadog, ela gera, pode gerar todas essas hipóteses aqui. E para cada item nesse aqui, o que que eu faço? Eu abro uma Ixo,

**Marcos Masuchi:** Boa,

**Aurelio Saraiva:** sabe? Para cada item eu abro uma iso.

**Marcos Masuchi:** boa,

**Aurelio Saraiva:** Mesmo que mesmo que você não não quer tratar naquele momentos ali, mas ele já abriu uma iso para para você investigar,

**Marcos Masuchi:** boa.

**Aurelio Saraiva:** sabe? E aí é isso aí.

**Marcos Masuchi:** Ele abre cinco e aí aí depois ele vai aprofundar cada uma delas.

**Aurelio Saraiva:** Ele abre cinco isso.

  
  

### **00:23:34**

  

**Aurelio Saraiva:** E aí, eh, eu posso disparar cinco agentes, tá? Para cada uma delas, eu quero agora que elabore um plano para resolver, se quiser. Ou a gente coloca um gate humano aqui, que é o alguém de produto vai ali e olha essas daqui. Ah, eu acho que essa aqui de home do portal é prioritária. Vou marcar ela para eh OK. Sabe? Aí o agente vai lá e começa traçar uma estratégia um pouco.

**Marcos Masuchi:** Boa. M.

**Aurelio Saraiva:** pouco mais avançada para poder alcançar isso aí. E aí, abra isso novamente, né, com os detalhes para eh para eh para refinar, sabe? Então, assim,

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** dá para dá para trazer mais alguma algumas ideas aí nesse ponto,

**Marcos Masuchi:** boa.

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** Não, com certeza. Eu vou escolher uma aqui só para ele continuar, tá?

**Aurelio Saraiva:** Uhum.

**Marcos Masuchi:** Assim. Mas continua lá, Aurélio, enquanto ele faz aqui que aí você pinar o teu aí.

**Aurelio Saraiva:** Eh, bom, e aí quem abre o PR, na verdade, tá?

  
  

### **00:24:35**

  

**Aurelio Saraiva:** PR quem abre é o Credit e agit, tá? E ele que fica ali, tá? Aí a gente tem eh um outro agente, tá? Que é o que, tá? Que ele faz code review. Tá? Esse agente ele tá fora do repositório central aqui, outro projeto, tá? E e ele que faz a a ele que faz a revisão aqui do dos pers, tá? Uma vez ele fend a revisão, né? Ou entra o humano aqui, humano, né? Eh, chamar de dev, né? O ano é meio e aí a gente tem o merge aqui

**Marcos Masuchi:** M. É verdade.

**Aurelio Saraiva:** do do processo, tá? Aí sim. Aí vai paraa produção, tá?

**Marcos Masuchi:** Então aí uma dúvida. O, o que que eu faço? Aí ele monitora, tem uma uma rotina de monitoramento, ele vai monitorando as métrica. Ele abriu um flag também, né? Tem tem uma tem uma coisa aqui adicional. Ele abre uma flag, um teste, aí ele tá testando uma coisa com outra, ele fica monitorando as métricas.

  
  

### **00:25:56**

  

**Marcos Masuchi:** Aí eu tenho um protocolo que ele ele coloca guard rails e se, por exemplo, quando se tá quebrando aquela, a gente fez uma alteração que tá quebrando a conversão despencou ou tava taxa de erro muito alta,

**Aurelio Saraiva:** Mhm.

**Marcos Masuchi:** ele vai acompanhando aquilo e ele sugere ou reduzir o teste ou ele sugere fazer alterações. Então ele é um loop, ele vai olhando a métrica e se autoaperfeiçoando. Tranquilo, né? Funciona do mesmo jeito aqui.

**Aurelio Saraiva:** Eh, mais ou menos, tá? Não. Eh, mas o que o o que que ele faz, por exemplo, beleza, ele tem o loop, né? Eh, o ponto é que assim, quando a gente roda via views a gente aqui, né? Eh, o os loops, né, que a gente tem aqui, eles são eles são chrom, tá? Eles são agendamentos, tá?

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** Então, por exemplo, a daqui a 1 hora eu verifico como é que tem as métricas,

**Marcos Masuchi:** Perfeito.

**Aurelio Saraiva:** daqui a mais uma hora eu verifico como é que tem as geétricas. Ou seja, na verdade eu tenho aqui,

  
  

### **00:26:55**

  

**Marcos Masuchi:** Mesma coisa.

**Aurelio Saraiva:** né, eh, É, eu tenho agentes, né, que estão de certa forma, sei lá, posso botar um monitor aqui, né, que a cada x tempo ele vai lá e verifica se eh

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** se algo tá dando errado com aquela com aquela por request específica,

**Marcos Masuchi:** sim,

**Aurelio Saraiva:** tá?

**Marcos Masuchi:** mas no Isso,

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** mas você define onde estão as métricas. No meu caso, eu quero olhar as métricas no data do Dog,

**Aurelio Saraiva:** isso não,

**Marcos Masuchi:** por exemplo.

**Aurelio Saraiva:** aqui não, aqui aqui eu não tô definindo, tá? Eu não não tem esse esse esse agente hoje,

**Marcos Masuchi:** Sim.

**Aurelio Saraiva:** tô falando como que deveria, como ele funcionaria, tá? Então assim, eu teria um agente aqui, né, que tá a cada eh meia hora executando e verificando se como é que estão as métricas, tá? Eh, o que ele vai fazer com isso aqui depois? Eh, beleza, aí ele tem que ver porque ele vai ter que chegar no ponto que ele vai ter que desenvolver, né?

  
  

### **00:27:50**

  

**Aurelio Saraiva:** voltar aqui para desenvolver,

**Marcos Masuchi:** Isso.

**Aurelio Saraiva:** abrir um PR e ir pro

**Marcos Masuchi:** Ele pode abrir uma outra isso. Ele olhou a métrica, ele fala: "p\*\*\*, vou ter que abrir uma outra issu para ajustar o que eu acabei de fazer". Aí ele abre uma outra isso, vai desenvolver, propõe a prova de nova PR e ele vai fazendo isso,

**Aurelio Saraiva:** Sim.

**Marcos Masuchi:** ele vai ser autoperfeo.

**Aurelio Saraiva:** Isso.

**Marcos Masuchi:** Beleza?

**Aurelio Saraiva:** Só que aí o ponto aqui é que é aí, beleza. OK. Aí tem que ter algum tipo de de loop aquele loop não é guard rei do tipo

**Marcos Masuchi:** Sim,

**Aurelio Saraiva:** a ele não pode fazer isso mais do que três vezes sim porque

**Marcos Masuchi:** sim.

**Aurelio Saraiva:** senão imagine só se não rodar de madrugada você imagine só se der algum problema ali,

**Marcos Masuchi:** vai ficar fazendo isso.

**Aurelio Saraiva:** ele vai fazendo ali. Quando chegar de manhã tem 1000 de LLM.

**Marcos Masuchi:** Não, tem que colocar teto aqui. Tem que colocar um teto.

**Aurelio Saraiva:** É só para só para ver.

  
  

### **00:28:35**

  

**Marcos Masuchi:** Ô, Aurélio, eu tenho, eu acabei de ver que eu tenho uma reunião aqui de monthly review de cartão de crédito,

**Aurelio Saraiva:** Угуm.

**Marcos Masuchi:** cara, que eu preciso entrar. Você o que que ele faz aqui, ó, só para você entender. Depois disso, ele vai, ó, ele tá aqui, ó, business sense. Ah, engraçado. Isso aí. Ele vai diagnosticar aí, ele forma hipótese aqui, entendeu? O três,

**Aurelio Saraiva:** Угу.

**Marcos Masuchi:** o qu e o c e o seis, ele vai formar hipótese. Aí ele para no gate um, aí ele prepara a flag, para no gate 2. Aí eu aprovo a PR, eu aprovo, ele vai subir uma PR, aí sobe direto no GitHub pro Vanderson.

**Aurelio Saraiva:** Tá beleza? Ó, o que o que que a gente tem que fazer aqui?

**Marcos Masuchi:** Eu

**Aurelio Saraiva:** Tá eh vamos ter mais algumas conversas pra gente falar aqui como como funciona o fluxo, tá? Eh, de antecipando algumas coisas aqui, tá? Eh,

**Marcos Masuchi:** posso pausar isso aqui e você pega,

**Aurelio Saraiva:** pode pausar, fica à vontade.

  
  

### **00:29:25**

  

**Aurelio Saraiva:** Depois o Rit,

**Marcos Masuchi:** eu dou um es e depois eu volto aqui no mesmo, certo?

**Aurelio Saraiva:** isso pode ser.

**Marcos Masuchi:** Dar um es. Ó lá, pausou. Beleza. Aí eu volto,

**Aurelio Saraiva:** Eh,

**Marcos Masuchi:** a gente marca aqui uma outra. Eu tenho uma. Quer ver, cara?

**Aurelio Saraiva:** outra.

**Marcos Masuchi:** Quer marcar já que horas que você pode aí? Eu posso? Ah, eu vou buscar minha filha agora, cara.

**Aurelio Saraiva:** É,

**Marcos Masuchi:** Eu chego aqui. Que que você, como que você tá,

**Aurelio Saraiva:** eu só não consigo 4:30 eh das 4:30 a

**Marcos Masuchi:** senor? Horário Brasil.

**Aurelio Saraiva:** 5:30

**Marcos Masuchi:** Que que você pode horário Brasil? Você pode 2:45.

**Aurelio Saraiva:** 2:45. Sim, sim. Posso, posso,

**Marcos Masuchi:** Boa. Boa.

**Aurelio Saraiva:** porque agora acabou horário de verão aqui na Espanha,

**Marcos Masuchi:** Então, deixa eu,

**Aurelio Saraiva:** eu consigo trabalhar até 4 horas da tarde no Brasil.

**Marcos Masuchi:** ó, te mandei 12:45 Brasil, tá?

**Aurelio Saraiva:** Tá bom?

**Marcos Masuchi:** Aí eu continuo te mostrando aí,

**Aurelio Saraiva:** Tá. Fechou. Então,

**Marcos Masuchi:** beleza? Valeu,

**Aurelio Saraiva:** fechou.

**Marcos Masuchi:** Aurélio. Abraço,

**Aurelio Saraiva:** Valeu,

**Marcos Masuchi:** cara. Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:30:20**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
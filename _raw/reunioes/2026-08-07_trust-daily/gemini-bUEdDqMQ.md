# **ð Observações**  

 ago. 7, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MDdUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?usp=drive_web&tab=t.cd9b071l26lq) 

  
  

### **Resumo**

Reunião abordou otimização técnica e processos de arquitetura, consolidando a gestão de documentos de decisão técnica.  
  
**Correções técnicas e biometria**  
Foi decidido que registros de decisão de arquitetura devem ser documentados no Confluence para centralizar o controle. A equipe corrigiu falhas críticas na biometria, eliminando bloqueios indevidos que impactavam usuários.  
  
**Desafios de spikes operacionais**  
Discussões destacaram a complexidade dos projetos de análise técnica, focando na simplificação de escopo. Analisou-se a necessidade de reduzir custos com GitHub Actions através de servidores auto-hospedados.

  
  

### **Próximas etapas**

  - \[Thiago Lobo da Silva\] Comentar Spike: Adicionar comentários no documento do spike mencionado.
  - \[Thiago Lobo da Silva\] Agendar Refining: Marcar a reunião de refinamento para segunda-feira.
  - \[Luiz Morais\] Corrigir Branchs: Ajustar os nomes das branchs nos pull requests para remover caracteres especiais.
  - \[Luiz Morais\] Solicitar Testes: Solicitar aos integrantes do canal Benefits All que realizem testes na nova solução de benefícios.
  - \[Luiz Morais\] Revisar Documento: Ler o documento criado por Gabriel sobre erros e correções no componente Trust.
  - \[Luiz Morais\] Documentar Padrões: Criar documentação contendo visões arquiteturais e padrões de componentes para facilitar o onboarding de novos membros.

  
  

### **Detalhes**

  - **Atualizações de Spike e Refinamento**: Gustavo Akira Uekita e Thiago Lobo da Silva alinharam atualizações em um "spike", com Gustavo confirmando a disponibilização de contextos e recomendações. Thiago Lobo da Silva organizou uma sessão de refinamento para segunda-feira, visando revisar o progresso e definir as próximas etapas ([00:01:09](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.jrx9ijpplme4)).
  - **Identificação de Erros na Biometria**: Gustavo Akira Uekita relatou a identificação de dois erros críticos: uma taxa de 37% de rejeições indevidas por "Max Atemps" (máximo de tentativas) e um erro de degradação. As análises foram realizadas através do Mixpanel, Datadog e Rides, sendo que o Rides foi destacado por permitir consultas mais abrangentes sem sobrecarregar o banco de dados de produção ([00:02:06](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.jsn5bj8pc3lz)). Uma sessão à tarde, das 12h às 12h45, foi agendada para explicar o fluxo de eventos no Mixpanel, a qual será gravada ([00:03:29](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.nmw7d7oxj1rh)).
  - **Correção de Nomenclatura em Branchs do Trust**: Gustavo Akira Uekita apontou a presença de caracteres especiais em nomes de "branches" no repositório Trust, o que impossibilita a execução no Docker. Luiz Morais reconheceu a falha, originada pelo uso do comando Harness, e comprometeu-se a realizar os ajustes necessários ([00:05:48](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.vvi2s9cmqt0t)).
  - **Resolução de Carregamento Infinito no Serasa**: Henrique Luiz Sousa trouxe à tona um problema de carregamento infinito no "Serasa SDK" ([00:05:48](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.vvi2s9cmqt0t)). Gustavo Akira Uekita explicou que a causa era um conflito de recursos CSS, pois três SDKs carregavam simultaneamente, resultando em um conflito de Z-index que mantinha a tela de "spinner" ativa indevidamente ([00:06:59](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.aaho8xgqvx6i)). O problema foi solucionado com a separação dos escopos de SCSS no "CJ Widget", uma correção já aprovada e implementada ([00:08:14](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.wvt02sj5byvj)).
  - **Estratégia de Testes para PRs de Benefícios**: Luiz Morais solicitou orientação sobre onde direcionar testes para novas implementações de benefícios ([00:11:00](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.oxh36hgajd2o)). Henrique Luiz Sousa e Gustavo Akira Uekita orientaram utilizar o canal "Benefits All" e marcar a equipe "Benefits Engineering All", sugerindo Rodrigo Antas como um dos desenvolvedores responsáveis para apoiar na validação ([00:12:13](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.j892z6olmchh)).
  - **Atualizações de Cálculos e Pendências**: Luiz Morais informou que enviou uma correção para o cálculo de renda mínima, já em produção e aguardando homologação por parte de Carol. O grupo também discutiu o andamento de revisões de "spikes" e pendências no pipeline de integração contínua ([00:13:06](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.f3arhsnvwdrc)).
  - **Ajuste em Regras de Captura de Biometria**: Gustavo Akira Uekita explicou que 37% das rejeições por "Max Atemps" eram indevidas, pois o sistema bloqueava usuários que ainda possuíam capturas pendentes ([00:14:33](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.s4i5ke69itex)). A lógica foi corrigida para garantir que a verificação de tentativas ocorra corretamente, evitando fricção desnecessária para mais de 200 clientes identificados nos últimos três meses ([00:16:11](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.lqm94ixyemm0)).
  - **Nova Regra de Processamento para Único**: Gustavo Akira Uekita propôs uma mudança na regra de processamento da Único: quando o retorno for score zero e processo finalizado, o sistema deve tratar como rejeitado, em vez de um erro que dispara tentativas infinitas de "polling" ([00:16:11](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.lqm94ixyemm0)). Essa medida visa reduzir o volume de chamadas desnecessárias, já que 22% das "polls" atuais eram causadas por esse comportamento ([00:17:28](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.axrofl8yunwm)).
  - **Agendamento de Refinamento**: Thiago Lobo da Silva confirmou a reunião de refinamento para a próxima segunda-feira, das 14h às 15h, visando desbloquear as implementações necessárias e definir as tarefas a serem executadas ([00:18:46](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.6i52lem13iqi)) ([00:24:16](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.j7iil4qgu752)).
  - **Proposta de Plugin de Conhecimento**: Luiz Morais apresentou uma ideia para um plugin configurável que criaria automaticamente uma base de conhecimento a partir de repositórios selecionados, utilizando "hooks" para identificar aprendizados relevantes ([00:20:04](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.nctryg46hkl4)). A iniciativa visa otimizar o compartilhamento de conhecimento, embora o projeto esteja em fase inicial de desenho ([00:21:01](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.imhz3q44gg4n)).
  - **Incidente de Latência no Serasa**: Gustavo Akira Uekita alertou sobre uma latência observada no Serasa na manhã da reunião, apresentando uma taxa de erro de 25% nos últimos 30 minutos ([00:21:52](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.m2786hw8wujd)).
  - **Melhoria no Relato de Erros**: Luiz Morais e Gustavo Akira Uekita concordaram sobre a necessidade de refinar o orquestrador para capturar mais erros, reduzindo os pontos cegos e melhorando o encapsulamento de ocorrências do front-end ([00:21:52](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.m2786hw8wujd)).
  - **Priorização de Spikes**: Henrique Luiz Sousa enfatizou a importância de priorizar os "spikes" em andamento para evitar que se tornem pendências de longo prazo, o que forçaria o time a retornar ao modelo anterior de múltiplas reuniões de discussão ([00:22:43](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.90rqju47zp8)).
  - **Complexidade dos Spikes OCR e Único**: Gustavo Akira Uekita destacou que os "spikes" atuais, especialmente o de OCR, são mais complexos do que o esperado por envolverem múltiplos sistemas (Document, Trust) e alterações arquiteturais ([00:25:13](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.fmg0ro6wk7dp)) ([00:28:31](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.hn29gwymag0x)). Foi reforçada a necessidade de manter o foco e, idealmente, limitar cada "spike" a um ou dois "cards" para manter a agilidade ([00:27:33](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.hgsliajj2s01)).
  - **Padronização de PRs com Command Plugin**: Gustavo Akira Uekita e Luiz Morais discutiram a adoção do "Command Plugin" (Harness) como padrão para abertura de PRs e commits, visando uniformizar o processo ([00:26:27](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.uepofibeius0)) ([00:37:05](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.23mnb9xijo0f)).
  - **Gestão de ADRs (Architecture Decision Records)**: O grupo debateu a implementação de ADRs. Ficou definido que ADRs gerais devem ser documentadas no Confluence para facilitar o acesso e controle, enquanto ADRs pontuais e específicas de sistemas internos podem ser mantidas nos próprios repositórios, desde que não aumentem excessivamente o consumo de tokens ([00:30:57](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.lkcmz9u0315v)) ([00:35:54](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.sxlly5uq8yo9)).
  - **Custos de GitHub Actions**: Foi levantada uma preocupação com os custos elevados das GitHub Actions ([00:40:15](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.2oznetwpwvrp)). Gustavo Akira Uekita compartilhou o painel de custos da AWS/Trust, indicando o cenário atual ([00:41:24](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.8hm1d09emlfo)). Luiz Morais sugeriu o uso de "runners" auto-hospedados como uma alternativa para reduzir os gastos operacionais ([00:40:15](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.2oznetwpwvrp)) ([00:43:00](https://docs.google.com/document/d/15ozZmsplvgnEWu_xGcvCeX9h35Ht0wReoWBbUEdDqMQ/edit?ouid=108913238464406425154#heading=h.x30xkr3j474m)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QIacyHSc3KGxgvwlJasmDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 7, 2026

## **\[Trust\] Daily - Transcrição**

### **00:01:09**

  

**Thiago Lobo da Silva:** E aí,

**Gustavo Akira Uekita:** Ô,

**Thiago Lobo da Silva:** beleza?

**Gustavo Akira Uekita:** deixa aí uns comentários lá no seu spike.

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** Deixei tudo certinho. Ah, tricadinho que eu ti recomendação. ação, etc. Deixei todo o contexto também que se precisar.

**Thiago Lobo da Silva:** Vou vou deixa

**Gustavo Akira Uekita:** Ah, se precisar de mais coisa, só falar,

**Thiago Lobo da Silva:** eu não fo de bola.

**Gustavo Akira Uekita:** tá? A gente

**Thiago Lobo da Silva:** Acho que tem bastante coisa.

**Gustavo Akira Uekita:** ajuda.

**Thiago Lobo da Silva:** Eu vou dar uma contar tudo isso que o que vocês comentaram aí.

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo da Silva:** Eu vou marcar já o refining para segunda-feira.

**Gustavo Akira Uekita:** Beleza.

**Thiago Lobo da Silva:** Tempo de aqui.

**Luiz Morais:** Bom dia, pessoal. Tudo

**Gustavo Akira Uekita:** Bom dia, dois.

**Thiago Lobo da Silva:** Bom dia, Luiz.

**Luiz Morais:** bom?

**Thiago Lobo da Silva:** Beleza?

**Gustavo Akira Uekita:** Nossa, ontem eu identifiquei dois erros. Eu tava compensando as horas que eu fui no hospital.

  
  

### **00:02:06**

  

**Gustavo Akira Uekita:** Ontem eu identifiquei dois erros no biometri. Eu falei: "Nossa, que gostoso".

**Thiago Lobo da Silva:** SP

**Gustavo Akira Uekita:** Eu olhei assim, caraca,

**Thiago Lobo da Silva:** О.

**Gustavo Akira Uekita:** não era responsável por 37% de todas as nossas recusas por Maxatemps, seja é um número alto, né, para de um tipo específico de rejeição. E o outro era simplesmente um bug de degradação, entre aspas, né?

**Luiz Morais:** Mas tu pegou isso pelo mixpen ou pelo

**Gustavo Akira Uekita:** Eu peguei isso

**Luiz Morais:** data?

**Gustavo Akira Uekita:** pelo eh alguns algum foi pelo Mixban, porque eu percebi que tinha muita gente sendo que eu tinha algumas coisas de evento que tava ficando meio estranho Yeah. E também eu perdi, mas a maioria das vezes que eu pego coisa de back endadooc em si, o dat doc e motivo e o rid também eu rodo algum, eu normalmente faço algumas análises pelo rides periodicamente.

**Luiz Morais:** Ok.

**Gustavo Akira Uekita:** Cada umas duas, três semanas eu tô rodando Rash para eu verificar algumas coisas, mas dados mais gerais de backend, normalmente eu pego o Rash para eu fazer uma segmentação mais firme. O não que o não que o DataD dog não seja bom,

  
  

### **00:03:29**

  

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** tá gente? é que o Rides me permite fazer umas análises um pouco mais abrangentes. Por exemplo, eu no RIDES eu consigo ver se, por exemplo, eu tive uma cap uma biometria rejeitada com uma captura pendente por Max Atemps. Eu consigo fazer uma query de banco de dados sem estar realmente colocando pressão no nosso banco de dados. Então isso é muito bom no Ridesh, que ele permite eu fazer uma análise mais profunda sem tá atrapalhando ou colocando mais truput entre os nossos nossos dados de banco e também porque eu não tenho acesso a banco de produção,

**Thiago Lobo da Silva:** Boa.

**Gustavo Akira Uekita:** né? Não vou ficar lá fazendo um get trust toda hora também, né? Ah, eu convidei vocês dois paraa sessão à tarde,

**Luiz Morais:** Lá, lá, lá, lá no governo.

**Gustavo Akira Uekita:** à tarde do evento de mix penal,

**Luiz Morais:** Lá,

**Gustavo Akira Uekita:** tá? À tarde a gente às 12,

**Luiz Morais:** eu vi lá.

**Gustavo Akira Uekita:** das 2 às 2:45 convidei vocês lá pro pro negócio do mixturo. Se vocês quiserem vir para,

  
  

### **00:04:48**

  

**Thiago Lobo da Silva:** Você

**Gustavo Akira Uekita:** eu vou lá explicar como funciona semente, como vai, como os eventos chegam no Mixpaniel.

**Thiago Lobo da Silva:** vai gravar essa cal?

**Gustavo Akira Uekita:** E a quê?

**Thiago Lobo da Silva:** Vai gravar essa aqui.

**Gustavo Akira Uekita:** Vou gravar sim,

**Thiago Lobo da Silva:** Ah,

**Gustavo Akira Uekita:** eu vou gravar.

**Thiago Lobo da Silva:** beleza.

**Gustavo Akira Uekita:** Eu eu vou gravar. Não vou transcrever, mas eu vou gravar. Eu acho mais eu acho melhor nesses casos

**Thiago Lobo da Silva:** Bom,

**Gustavo Akira Uekita:** gravar.

**Thiago Lobo da Silva:** pera aí, deixa eu ver.

**Gustavo Akira Uekita:** E transcrever é bom, mas gravar às vezes é melhor para esses casos porque é muito visual.

**Thiago Lobo da Silva:** Não tô com

**Gustavo Akira Uekita:** É porque senão eu vou ficar alió. Não, olha aqui, ó. Vai tá lá na transcrição. Observar no sistema.

**Thiago Lobo da Silva:** transcrição também não nunca foi feita, né?

**Gustavo Akira Uekita:** Ia ser muito legal. Ah, eu já ô Luiz, eu percebi que um dos seus pers lá em Trust, mais um deles, né?

  
  

### **00:05:48**

  

**Gustavo Akira Uekita:** Eu acho que fal, eu acho que a gente precisa calibrar a criação de branchs, cara. Ela tá, ele tá colocando no caracter especial que o Docker não permite.

**Luiz Morais:** Trust.

**Gustavo Akira Uekita:** A um dos PRS em Trust tava

**Luiz Morais:** É, acho que foi, acho que fo foi a explicou aquilo em todos que eu fiz com o Harness CMD da

**Gustavo Akira Uekita:** bloqueado.

**Luiz Morais:** Factory. Ele passou, ele criou eh criou todos num dia só. Acho que ficou todos daquele jeito.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Vou ter que ajeitar os outros também.

**Gustavo Akira Uekita:** Mas tava aprovada a tava aprovado. Eu aprovei, o Thiago aprovou, mas não dá para não dá para passar porque caracter especial em nome de Brent é eh como se fala? A gente éante. Ô,

**Henrique Luiz Sousa:** E aí,

**Luiz Morais:** О.

**Henrique Luiz Sousa:** gente, bom dia.

**Gustavo Akira Uekita:** bom dia,

**Thiago Lobo da Silva:** E aí, beleza?

**Henrique Luiz Sousa:** Beleza,

**Gustavo Akira Uekita:** Henrique.

**Henrique Luiz Sousa:** pô. Aquele problema do, não sei se vocês já estão sabendo do problema do do load infinito lá.

  
  

### **00:06:59**

  

**Gustavo Akira Uekita:** É, é,

**Henrique Luiz Sousa:** Então,

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** eu tô porque eu aprovei o P. Eu quer você quer falar ou eu falo?

**Henrique Luiz Sousa:** uma divola aí,

**Gustavo Akira Uekita:** Claro.

**Henrique Luiz Sousa:** fala

**Gustavo Akira Uekita:** Então pessoal,

**Henrique Luiz Sousa:** aí.

**Gustavo Akira Uekita:** tá bem o load infinito lá no DF DK da Cosa.

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** A gente tava com aquele problema por causa de um O que que acontece? O Cerasa apresenta tela de spinner, certo? E a gente tem um CSS interno nosso, né? Nosso CSS interno para cada para cada SD. O que que acontecia? Os três SDKs carregavam de uma vez, ou seja, a gente tem os três SCSS de uma vez carregados dentro da página. Isso acontecia um conflito de recursos, né? Tecnicamente você teria um seletor para a mesma coisa que o outro SDK. Isso ocasionava com que um CSS que não era para ter no CERA EDF tem tivesse no CASDF que era um Z index 200. Ou seja, quando você tinha aquela tela de spinner, a tela de spinner ficava eternamente na frente, porque o Ceraz não tira a tela de spinner, ele joga ela para trás.

  
  

### **00:08:14**

  

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** Aí usei index com important 200 fazia com que a tela do spinner ficasse eternamente na frente. Isso é um erro do Serasa porque não é para ficar um spinner eternamente mesmo em background pro cliente porque isso gasta processamento de de browser, tá? Você tem tecnicamente duas telas redizadas.

**Henrique Luiz Sousa:** Eles falaram que é da Facete aquela tela.

**Gustavo Akira Uekita:** Aí não faz sentido por causa que a L também usa face e a gente não tem esse problema. Aí aí eles estão jogando Miguel, mas tudo bem.

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** Aś,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** a a gente perdua, mas a único também tem isso e a único também usa facec aí é outro problema também. Então é bom a gente e o o que que o Gabriel fez? Ele separou os escopos de SCSS, tanto que ele abriu um PR lá em CJ Widget. Já eu já provei e isso já faz, isso já resolve o problema.

**Henrique Luiz Sousa:** Aham. Será que afeta alguma coisa na experiência da Único? Da Único não, porque eles eles fecham,

  
  

### **00:09:32**

  

**Gustavo Akira Uekita:** H,

**Henrique Luiz Sousa:** né, a tela.

**Gustavo Akira Uekita:** é exato.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** O spinner é fechado e também por causa que o Gabriel separou por escopo.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Então, basicamente, ã, ele carrega o CSS em line, em line, entre aspas dentro do dentro de cada SDC. Então, a não ser que um cliente esteja muito sortudo de, sei lá, o cachê dele do browser intern, forçar com que eles ele tivesse outro fluxo, né? Tipo assim, ele tivesse, ah, comecei a dar único, fui para o Seraso, o que já seria uma manobra nossa, ou seja, seria fisicamente nós que teríamos que fazer isso. O sistema em si, a biometria em si não faz esse tipo de de change dentro da própria biometria. Eu acho difícil ter algum problema nessa abordagem.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Boa,

**Gustavo Akira Uekita:** Bora para S.

**Luiz Morais:** bacana.

**Henrique Luiz Sousa:** É,

**Luiz Morais:** Bora

**Henrique Luiz Sousa:** boa. Bora.

**Luiz Morais:** começar um pouquinho aqui. Eh, pessoal, vou seguir aqui pela ordem do anotações aqui, porque tem bastante coisa na fila para ficar mais organizado, tá?

  
  

### **00:11:00**

  

**Thiago Lobo da Silva:** Beleza.

**Luiz Morais:** Ah, ontem ah, tava com meta de matar alguns PR, já tinha alguns PRs aprovado, mas o GitHub Action tava impedindo lá. Eh, então eu foquei em outras coisas. Eh, esse uma das coisas que fiz para esse BP aqui de benéfits. O código ficou bem legal. Alteração passa suap num arquivo só. Agora jogar para stage, pedir para eles testarem. Queria ver até com vocês, vocês conhecem alguém? Eu tenho umas uns arrobas aqui de squad, mas se vocês tiverem as pessoas certas para chamar,

**Thiago Lobo da Silva:** Over

**Luiz Morais:** vai ser melhor para pedir para eles testarem testando já subindo pra produção, ficando ok, já mata isso. Pode até replicar para outros e paraa biometria. Funcionando. Seria uma solução bem simples e rápida. Ficaria pendente só a questão de resolver a biometria via link.

**Henrique Luiz Sousa:** Ah. Yeah.

**Luiz Morais:** Yeah. teria as soluções de usar o trust como ponte ou já fazer o shell também, já mandaria outro p.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** Eu acho que pode mandar ou mandar no Benefits all ou chamar.

  
  

### **00:12:13**

  

**Luiz Morais:** falar

**Henrique Luiz Sousa:** É, se eu não me engano, é o time da Satia, tá? Que que faz esse essa essa essa que cuida desse fluxo, né? Ah, o Rodrigo Antas é o um dos devs de lá também. Aí acho que tem essas três opções,

**Luiz Morais:** boa. Ó,

**Henrique Luiz Sousa:** tá? Para seguir.

**Luiz Morais:** benefit all, né? Não seria esse benefit engineering all, não. Você falou mais do canal,

**Henrique Luiz Sousa:** H,

**Gustavo Akira Uekita:** É,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** é o,

**Henrique Luiz Sousa:** é,

**Gustavo Akira Uekita:** é o benefit ao que é o público.

**Henrique Luiz Sousa:** é,

**Luiz Morais:** Canal,

**Henrique Luiz Sousa:** o canal Benefits All trata de todos os assuntos de benefícios,

**Luiz Morais:** canal.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Bom,

**Henrique Luiz Sousa:** E tem o benefits engineering também, que que é esse aí que você falou que é o é o,

**Luiz Morais:** de nível é melhor assim de nível,

**Henrique Luiz Sousa:** né, engineering all. É. Ah, tem os devs lá. É,

**Luiz Morais:** ó.

**Henrique Luiz Sousa:** pode ser esse aqui mesmo ainda.

  
  

### **00:13:06**

  

**Henrique Luiz Sousa:** Esse aqui marca osa, marca todo mundo. Pode ser também. Manda,

**Luiz Morais:** Bora.

**Henrique Luiz Sousa:** manda no canal Benefits All e marca essa tag aí para pedir para eles ajudar apoiarem na na

**Luiz Morais:** É aquela autenticação na que a gente tava comendo ficou até uma questão simples.

**Henrique Luiz Sousa:** validação.

**Luiz Morais:** Se não tiver problema stage vai ser uma solução simples que a gente vai passar e matar logo esse antigo, viu? Então,

**Henrique Luiz Sousa:** Вот.

**Luiz Morais:** bom, vamos usar isso aí como teste. Eh, depois, eh, teve uma questão no cálculo de renda mínimos em algumas situações que estava diferente lá do MDO. Eu mandei um PR para usar outro campo lá no CR e total. Eh, já mandei paraa produção. A Carol já falou que tá eh abre a parece que ficou mais adequado. Vamos esperar ela fazer a homologação nos próximos aí. Depois disso, eh, fiz a visão do Spike do Thiago ontem também. Akira colocou nova versão hoje do Spike. Já tô eh revisando ele aqui também, além de PR que eu já revisei. E fora isso agora até matar os PRs. Tô tendo que recriar alguns e a pipe travou engasgou lá, mas aí a coisa.

  
  

### **00:14:33**

  

**Luiz Morais:** Enquanto abatando esses pers, eu vou eh ter essa eh essa questão de bypass de de biometria também aqui e acompanhar o também até a próxima dele. É isso. Sem impedimentos.

**Gustavo Akira Uekita:** Eh, pessoal, eu tô esperando ainda Yeah. a revisão do da questão do mobile core, né, da Spike da Único. Marquei time hoje de novo para fazer essa revisão.

**Thiago Lobo da Silva:** He.

**Gustavo Akira Uekita:** Eh, da parte de Doni, eu passei uma tarefa que eu identifiquei que 37% dos nossos Maxima Tempars, né, que é quando o cliente alcança o máximo de tentativas e ele tenta criar uma nova captura, ele é rejeitado, certo? 37% delas eram indevidas, porque ele ainda tinha um uma captura pendente, só que o que que acontecia? A gente eh esse último aí, a biometria sendo finalizadas com mesmo com capture prendente. O que que acontece? O que que acontecia? ele tinha uma captura pendente, ou seja, a última captura dele é pendente, só que como a nossa verificação se ele tinha uma captura pendente, estava após o verify de de esse verify, né, se ele tava com todas as capturas já fe cinco capturas, né, cinco, cinco, essa verificação pegava antes e rejeitava ele, mesmo ele como uma captura pendente já em trust.

  
  

### **00:16:11**

  

**Gustavo Akira Uekita:** Isso fazia com que clientes fossem rejeitados de maneira indevida, por causa que eles ainda tinham uma chance de captura.

**Thiago Lobo da Silva:** อ

**Gustavo Akira Uekita:** Percebi que nos últimos três meses tinham mais de 200 clientes nessa nesse tipo de situação. É um número pequeno perto da nossa volometria total. Sim, mas ainda são 200 clientes. Isso cria criava fricção de maneira desnecessária. Eh, isso já foi corrigido, eu já repassei todas as verificações certinho e já tá em produção. Também identifiquei ontem outro problema em que a gente tem com a único, que nós estamos considerando que o valor zero de score, ele não é um valor válido. A gente tá considerando ele um erro. E tecnicamente ele não é um erro. Por quê? Porque a único considera finished já o processo, ou seja, tá vindo o processo finalizado na único, inconclusivo, inconclusivo e zero. Nas nossas regras atuais, isso é erro e a gente tenta fazer o polling de novo. Isso fica pollem infinitamente, mesmo ele retornando o resultado válido tecnicamente. Então eu trouxe a proposta de a gente rejeitar esse víde, né, por causa que tecnicamente ele é rejeitado.

  
  

### **00:17:28**

  

**Gustavo Akira Uekita:** Ou a gente pode ver possivelmente futuramente um GR zone,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** mas a gente teria que conversar aí com isso melhor com fraude, mas por enquanto eu vou deixar ele como rejeitado porque ele tá sendo rejeitado atualmente por máxima temporet, tá? Porque toda a execução dele termina nesse nesse mesmo cenário, tá? É, pelo menos nesse sentido, a única indepotente. Então, toda vez que ele tenta, ele tá sendo tirado esse problema, né? M. Isso seria uma mudança nas regras, né? Então, se vier zero e finalizado, eu considero rejeitado. E se vier não finalizado, né, que é perform, eu continuo no pó. Beleza?

**Thiago Lobo da Silva:** Bom, beleza.

**Gustavo Akira Uekita:** Isso se ocasionava em 22% de todos os pólens que a gente tinha na Único. Então isso é um número até que grande na questão dos pólis, mas não é um número grande na questão de da Único no geral, por causa que 95% das vezes a único não precisa ir pro pó. Tá bom?

**Thiago Lobo da Silva:** Show.

**Gustavo Akira Uekita:** Da minha parte é isso e sigo no na espera do review.

  
  

### **00:18:46**

  

**Luiz Morais:** S

**Thiago Lobo da Silva:** Boa pessoal, eu mandei a outra versão, né, da segunda essa semana aí mais refinada com umas perguntas até pro Akira ali. Luiz e revisaram. Muito obrigado. Ah, eu já vou utilizar os pontos que vocês marcaram para chegar numa versão mais próxima do fim ainda e marcar o refinamento pra gente já com as tarefas ali e o entendimento maior do que a gente vai implementar e a e aonde a gente vai implementar no código para segunda-feira. Aí eu encontro o tempo de todos e aí acho que já dá para sair com algumas tarefas ali pra gente começar sem sem impedimentos.

**Luiz Morais:** Boa. Então, valeu, pessoal. Tem aquela cal de hoje que eu marquei para a gente discutir sobre práticas de falar um pouco mais na prática. Só que essa semana foi tão cheia que eu tinha um tava preparando algo aqui para vocês, mas não deu tempo dear, de terminar. Eu vou adiar aqui. Vocês teriam alguma coisa para trazer para preencher ou não? Melhor

**Gustavo Akira Uekita:** Eh, essa semana eu não tenho por causa que eu tenho outra cal que eu marquei com todo mundo das

**Luiz Morais:** adiar.

**Thiago Lobo da Silva:** Fechou.

**Gustavo Akira Uekita:** duas sobre a cal do

  
  

### **00:20:04**

  

**Thiago Lobo da Silva:** Tem

**Henrique Luiz Sousa:** É, Luiz, você acha,

**Thiago Lobo da Silva:** problema.

**Luiz Morais:** Beleza.

**Henrique Luiz Sousa:** você acha que não vale e-mail que no improviso?

**Gustavo Akira Uekita:** Mixpanel.

**Henrique Luiz Sousa:** Quem sabe faz ao

**Luiz Morais:** A gente pode bater papo, né? Vale a gente bater papo sempre é legal.

**Henrique Luiz Sousa:** vivo.

**Luiz Morais:** Eu tenho para compartilhar experiência do rádiory.

**Gustavo Akira Uekita:** Amém.

**Luiz Morais:** Eu comparei com super poers. Resumo bem rápido aqui, tá? Eu acho que vale a pena usar o da Effector, cara. Ele tá em alguns pontos melhor,

**Henrique Luiz Sousa:** M.

**Luiz Morais:** em outros pontos pior. Eu acho que como a gente acredita pra gente até ter massa para contribuir, mas lá a gente discute e eu acho que vale discutir essas coisas, né? Mas eu tava pensando em algo bem massa, cara. criar um plugin eh com Pig Based que você coloca só coloca os repositórios pelos que tá e ele fica criando um monte de coisa mágica aqui naquela base de conhecimento,

**Henrique Luiz Sousa:** B legal, hein?

**Luiz Morais:** entendeu? ele criar a base de conhecimento local. remota, promover conhecimento, tudo automaticamente.

  
  

### **00:21:01**

  

**Luiz Morais:** Você só coloca os repositórios que você quer escutar e ele faz isso automaticamente.

**Thiago Lobo da Silva:** M.

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** Eu já tenho um desenho aqui e uma bem massa, só que não deu tempo terminar. A ideia é isso, é ser config base. Você só diz: "Olha, eu quero escutar essas bases de conhecimento". E ele faz a mágica toda sozinha, eh,

**Gustavo Akira Uekita:** Essa interessante.

**Luiz Morais:** com hooks de de com hooks de de pós, porque toda vez que o o que o a gente manda um promptar,

**Henrique Luiz Sousa:** Так.

**Luiz Morais:** quando faz um monte de coisa, tem uns hooks, né, que a gente pode colocar isso como gatilho para eh criticar se ali teve algum aprendizado, alguma coisa merece promover, é um aprendizado para uma base compartilhada, coisa do tipo. E ainda mais você config base, cara,

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** você não precisa fazer mais nada. Jogar no marketplace, você jogar uma linha, rodar uma linha de fazer tudo, fica bem massa. Mas eu tava fazendo um desenho,

**Henrique Luiz Sousa:** Что?

**Luiz Morais:** só que ele tá um pouco true. Aí é melhor deixar pra

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:21:52**

  

**Henrique Luiz Sousa:** Boa, boa.

**Luiz Morais:** próxima.

**Henrique Luiz Sousa:** Parece bem massa mesmo, cara. Legal.

**Gustavo Akira Uekita:** Pessoal, só não é para assistar ninguém. A gente teve uma leve latência agora no Sera, tá? A gente teve a gente teve uns leves problemas agora de manhã com o Seras,

**Luiz Morais:** É

**Gustavo Akira Uekita:** mas assim,

**Luiz Morais:** isso.

**Gustavo Akira Uekita:** não é total. A gente nos últimos 30 minutos a gente tá com 25% de erro, mas aí não é o fim do

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** mundo,

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** mas assim tivemos problema.

**Luiz Morais:** Ei,

**Henrique Luiz Sousa:** Sexta-feira com

**Luiz Morais:** aproveitando,

**Henrique Luiz Sousa:** emoção.

**Luiz Morais:** depois a gente deveria eh fazer uma forma de pegar mais o orquestrador pegar mais erros,

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** que ainda tem muita coisa no ponto cego. Aqueles mesmos que acontece no fronte a gente consegue encapsular para disputar e aquele reporte de ocorrências,

**Gustavo Akira Uekita:** sim.

**Henrique Luiz Sousa:** Hum.

**Luiz Morais:** algumas coisas não tá indo, né?

**Gustavo Akira Uekita:** Ah, não.

  
  

### **00:22:43**

  

**Gustavo Akira Uekita:** Sim, com certeza.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** A gente pode refinar,

**Gustavo Akira Uekita:** É como a gente falou,

**Henrique Luiz Sousa:** Gente,

**Luiz Morais:** fazer

**Henrique Luiz Sousa:** é,

**Gustavo Akira Uekita:** é uma

**Henrique Luiz Sousa:** gente, rapidinho aqui, eu vou precisar sair da sala,

**Gustavo Akira Uekita:** V2.

**Henrique Luiz Sousa:** mas eu só tinha um um ponto que eu queria passar com vocês, eh, pedir para vocês, eh, darem bastante prioridade pros spikes que estão em andamento. Eh, legal o modelo que a gente tá iniciando a CNC, mas só vai funcionar se a gente tiver um foco aí de desbloqueando. senão a gente, se a gente deixar muito tempo pendente, a gente vai precisar voltar para aquele modelo antigo ali e duas, três agendas para discutir. Então é um modelo que vale a pena, mas precisa da nossa priorização, tá? É isso aí.

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** É,

**Henrique Luiz Sousa:** Eu vou vou precisar aí nessa.

**Luiz Morais:** valeu,

**Henrique Luiz Sousa:** Desculpa. Bom dia para vocês,

**Gustavo Akira Uekita:** Você vai querer participar só?

**Henrique Luiz Sousa:** gente.

**Gustavo Akira Uekita:** Você vai querer participar da agenda de tarde, Henrique das?

  
  

### **00:23:35**

  

**Henrique Luiz Sousa:** Das duas, cara, me põe nela. Eh,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** se eu conseguir, eu entro. Não tenho certeza,

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** mas se eu conseguir, eu vou.

**Gustavo Akira Uekita:** Mas vai tá gravado.

**Henrique Luiz Sousa:** Boa. Ah, beleza. Aí eu vejo na gravação, mas me manda assim.

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Valeu, gente.

**Gustavo Akira Uekita:** Valeu.

**Luiz Morais:** Valeu. Beleza. Já tô aberto aqui,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** viu? Eu já passei o Claudinho aqui para ele. Vou ver o Claudinho viu.

**Gustavo Akira Uekita:** hum.

**Luiz Morais:** Vou dar uma relíida

**Gustavo Akira Uekita:** Boa. Eh, é, mas é isso mesmo, tá, pessoal? Tipo, a, eu gosto muito de fazer o Spike A5,

**Luiz Morais:** aqui.

**Gustavo Akira Uekita:** mas a gente precisa ter um foco bem grande neles, porque senão a gente deixa muito eh demorado, né? Porque, por exemplo, eu tive esse spike, eu entreguei eles há alguns dias e eu tomei parado.

  
  

### **00:24:16**

  

**Gustavo Akira Uekita:** Eu tive que arranjar coisa para fazer, mas assim, não é nenhuma crítica ao time,

**Thiago Lobo da Silva:** Eu

**Gustavo Akira Uekita:** é uma coisa nova, tá gente? Então, realmente é um período de adaptação, a gente só precisa est atento e mais e ter meio que um ritual mais rápido. É que senão a gente fica numa interação muito grande. Daqui a pouquinho a gente vai passar três, quatro dias no spike e vai passar do tempo esperado até.

**Thiago Lobo da Silva:** Não,

**Luiz Morais:** Boa.

**Thiago Lobo da Silva:** total. Eu marquei pra segunda-feira das duas às três. Eh,

**Gustavo Akira Uekita:** Beleza,

**Thiago Lobo da Silva:** aí se quiser tocar algum que você tá pegando aí também, que eu acho que não vai marquei uma hora de agenda, né? Esse não precisa seressó do OCR,

**Gustavo Akira Uekita:** tranquilo.

**Thiago Lobo da Silva:** né? A gente divide a agenda aí, beleza?

**Gustavo Akira Uekita:** Uhum.

**Thiago Lobo da Silva:** Para gente sair,

**Gustavo Akira Uekita:** Tranquilo.

**Thiago Lobo da Silva:** para desbloquear esses caras

**Gustavo Akira Uekita:** É boa.

**Thiago Lobo da Silva:** aí.

**Gustavo Akira Uekita:** Eh, o CR é uma coisa bem extensa até, sendo bem sincero, é uma é uma O pessoal tá falando que era rápido, não é tão rápido assim, não, tá?

  
  

### **00:25:13**

  

**Gustavo Akira Uekita:** Eh, é uma, é uma frente muito grande até. Se vai,

**Thiago Lobo da Silva:** No.

**Gustavo Akira Uekita:** você vou pensar vai impactar esse incrível e a gente. E a gente ainda em dois dois três repositórios diferentes ainda. Então é uma coisa de que grande. Eh,

**Thiago Lobo da Silva:** Sì.

**Gustavo Akira Uekita:** a único na também é uma coisa até que grandezinha, sabe? tem alguns umas coisas e a gente ainda tem essas questões que o Luiz às vezes tá pegando em relação a na nova esteira. Tem o Gabriel que tá fazendo da nova esteira também. Não sei se vocês eh vocês viram o documento que o Gabriel colocou lá no componente trust gigante sobre erros e possíveis correções. Até comentei embaixo e há muita coisa que eu concordo, discordo, etc. De sua opinião lá também quando tiver tempo. Eh, no geral a gente tá num período de adaptação, se for pensar, né? Por exemplo, hoje em dia quem faz o a abertura dos meus PRs é o harness de do AR Factory. Não sei se vocês perceberam, mas mudou o tipo de PR que eu tô abrindo.

  
  

### **00:26:27**

  

**Thiago Lobo da Silva:** Uhum.

**Gustavo Akira Uekita:** Tanto ele é um

**Thiago Lobo da Silva:** Esse har está

**Gustavo Akira Uekita:** plugin.

**Luiz Morais:** É um comand de plugins.

**Gustavo Akira Uekita:** É.

**Luiz Morais:** Pesquisa no confluence por command plugin.

**Thiago Lobo da Silva:** no

**Luiz Morais:** Aí ele vai te mandar para um gitub para você fazer uma instalação.

**Gustavo Akira Uekita:** Sim, mas

**Luiz Morais:** Aí você tem os comandos barra spike/plin/k

**Gustavo Akira Uekita:** aqui barrap

**Luiz Morais:** barpr.

**Thiago Lobo da Silva:** legal.

**Gustavo Akira Uekita:** eh e e ainda eh e Yeah.

**Thiago Lobo da Silva:** Deixa eu pegar aqui.

**Gustavo Akira Uekita:** ia queria falar com vocês sobre a gente manter como padrão abertura de PR e comits com ele por

**Luiz Morais:** Isso. Eh, voltando a falar sobre o sobre o requinamento,

**Gustavo Akira Uekita:** enquanto.

**Luiz Morais:** cara, eu acho muito legal esse modelo e acho realmente bom a gente dar uma prioridade à revisão quando colocam lá versões. Foi muito bom. meu, eu coloquei às 17 horas, às 14 horas do outro dia já tava tudo revisado, aí consegui esse essa cadência para todos ser bom.

**Gustavo Akira Uekita:** Mhm.

**Luiz Morais:** Eh, agora eu acho que eh,

**Gustavo Akira Uekita:** Sim.

  
  

### **00:27:33**

  

**Luiz Morais:** como é que se diz? É bom essa essa prioridade nas revisões nossas, mas não muito a prioridade para matar logo e e aí o Sc, né? O ideal é fechar todos os pontos abertos.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Se a gente tiver que fazer alguma coisa cross a gente fazer para que a gente não leve pro cinco, que é mais denso com muitos pontos. Eh, e precise do cinco abrir mais outro a cinc e escalar para outro cinc de novo. Aí o que acabaria gastando mais tempo.

**Gustavo Akira Uekita:** Eh, eu gostaria de de ter no máximo dois SS por Spike.

**Luiz Morais:** É,

**Gustavo Akira Uekita:** Se possível um, se for possível um,

**Luiz Morais:** é melhor um.

**Gustavo Akira Uekita:** se tiver só um,

**Luiz Morais:** Melhor um.

**Gustavo Akira Uekita:** lindo, mas eu sei que às vezes pode aparecer uma coisa no Sim

**Luiz Morais:** É, depende, depende da complexidade, né? O meu,

**Gustavo Akira Uekita:** que

**Luiz Morais:** por exemplo, foi mais só tela lá, óbvio, do protô não tem muito que a gente fazer um segundo.

**Gustavo Akira Uekita:** no escute.

**Luiz Morais:** Sim, mas o OCR,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** por exemplo, esse do da Único também, o da Único envolve menos coisas, mais coisas no no código e tudo.

  
  

### **00:28:31**

  

**Luiz Morais:** É o FCR que envolve mais coisa cross,

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** a gente entende que ele pode demorar mais que os outros mesmo.

**Thiago Lobo da Silva:** Угу.

**Luiz Morais:** Normal, né?

**Gustavo Akira Uekita:** Sim, na verdade é esperado, tá?

**Luiz Morais:** É

**Gustavo Akira Uekita:** o o mais complexos dos nossos dos nossos spikes até

**Luiz Morais:** esperado.

**Gustavo Akira Uekita:** agora, dos três que a gente tá fazendo agora, né, que o Diz terminou e o meu também tá indo, é o do Thiago. O a CR é o mais complexo,

**Thiago Lobo da Silva:** Угу.

**Gustavo Akira Uekita:** principalmente porque ele vai pegar sistemas cross.

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** Além dos sistemas cross, você ainda vai ter a política que vai ter que mudar e ainda por cima vai ter que ter ainda vai ter que ter algumas mudanças em 10 para disponibilizar isso para pro

**Luiz Morais:** e tem que ter cuidado na questão arquitetural.

**Gustavo Akira Uekita:** crio.

**Luiz Morais:** Aquela questão lá, por exemplo, se a gente não não escolhe essa opção B, pegasse aquela outra acoplada, aí muda a CAF G, acabou, tem que refazer tudo.

**Gustavo Akira Uekita:** Você vai ter que refazer tudo. Além disso, Single Source of Truth fica muito complicado, porque hoje o SS, o nosso single source é o é document para OCR.

  
  

### **00:29:41**

  

**Gustavo Akira Uekita:** Trust executa,

**Thiago Lobo da Silva:** M.

**Gustavo Akira Uekita:** Trust executa OCR, mas quem realmente é dono da informação e e é o ponto de verdade é document.

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Então, tomar cuidado com esses pontos. E assim é muito complexo. Eu tô sendo bem sincero por causa que isso é meio antiintuitivo. Tem um lugar que faz, outro lugar que é responsável por ser o ponto de verdade, mas faz sentido da teoria.

**Luiz Morais:** Mas um é acaba sendo o engine e outra fonte de verdade, né? Pra gente bem organizar acaba ficando

**Gustavo Akira Uekita:** Exato.

**Luiz Morais:** legal.

**Gustavo Akira Uekita:** Mas é só tomar com esses cuidados pra gente podc eh às vezes a descrição dos nossos épicos é bem

**Luiz Morais:** É, a gente entende que esse esse artecto ou spec é normal até mesmo ter umas tinham

**Gustavo Akira Uekita:** simples.

**Luiz Morais:** pensamentos do do Mobel, mas é ideal todo é, todo spike ter um card de documentação e aí a gente colocar um

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** documentar um spike refinado mesmo. é profissional, um estilo mais Enterprise,

**Thiago Lobo da Silva:** Угу.

**Luiz Morais:** sem ser estilo de conversa de dev com é normal.

**Gustavo Akira Uekita:** Exato.

  
  

### **00:30:57**

  

**Luiz Morais:** Tô dizendo todos estão saindo assim praticamente,

**Gustavo Akira Uekita:** Outra coisa que eu queria Aham.

**Luiz Morais:** não compensa a gente refinar demais essa esse pack descartável porque senão é o janeiro,

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** é cosmética.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** Mas é para resolver isso ideal que todo app tenha lá o card de documentação em que esse fique mais enterprise,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** mais formal.

**Gustavo Akira Uekita:** Eh, uma coisa que eu queria discutir com vocês é sobre ADRs em nossos próprios sistemas, tá? Eh,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** que assim, beleza, a gente tem os specs, que é são coisas mais de de desenvolvimento de feature, né, ou algo que a gente tá desenvolvendo no momento, mas a própria DR seria mais por uma coisa de decisão, né, uma decisão arquitetural. Queria saber a opinião de vocês, né? Eu coloquei uma DR em Trust em relação a deploys de PRZ, deploy de de campos obrigatórios em esquinas. Eu queria saber de vocês se se vocês acham uma ideia interessante a gente ter a pasta de ADRs,

**Luiz Morais:** Você

**Gustavo Akira Uekita:** a gente nossas próprias ADRs internas,

  
  

### **00:31:59**

  

**Luiz Morais:** tá falando no código ou na no

**Gustavo Akira Uekita:** porque em truste mesmo

**Luiz Morais:** confuso?

**Gustavo Akira Uekita:** para para ir a ter esse esse ter essa informação fácil, sem que ela tenha que ter no confluência, sem ela ter que ir no confluência, eh, por dois motivos, tá? Primeiro motivo, a gente mantém o AD internos de Trust para Trust, tá? Segundo, é porque a gente tem decisões diferentes em sistemas diferentes e sendo bem sincero, document diferente de trch. Aí depois a gente pensa em fazer um ADR nosso mesmo pra gente decidir algumas coisas e também escrever sobre padrões que a gente espera, porque normalmente a gente tem alguns padrões sim no pronto MD, etc, etc. Mas são padrões mais gerais de arquitetura, coisas mais específicas como eh deploy de esquima, preview, deploys, etc. a gente deixa um pouco mais aberto.

**Luiz Morais:** É, cara, eu acho legal a ideia da DR também. Eh, pensado nisso que a gente precisa documentar. Eh, tava vendo a questão de padrões, colocar dentro de um repositório, eu acho que pode ter alguns problemas quando tiver ADRs que são mais cross, são maisc. Eh, então aí faz sentido a gente ou ter um repositório de ADR de Trust ou então a gente documentar no compless, que é também friendly, porque quando a gente tiver um ADR que envolva pronto,

  
  

### **00:33:37**

  

**Gustavo Akira Uekita:** M.

**Luiz Morais:** aí o ADR ficaria partido, seria um ao meu ver ou um repositório próprio de ADR, que seria fácil da dar da IAPH também, colocar lá no cloud e ela consultaria,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** como seria ou no conflence.

**Gustavo Akira Uekita:** eu acho que no confluência é

**Luiz Morais:** Essas duas formas também ficaria tanto a friendly quanto também pros devs eh consultarem,

**Gustavo Akira Uekita:** interessante.

**Luiz Morais:** navegarem,

**Gustavo Akira Uekita:** Uhum. Eu acho no confluence mais fácil.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Eh, eu acho que a gente pode manter ADRs em sistemas internos,

**Thiago Lobo da Silva:** Ah.

**Gustavo Akira Uekita:** ou seja, a gente pode manter impositórios alguns ADRs específicos daquele sistema para,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** por exemplo, quando perguntarem porque tem outcome dentro de Trust, isso ser rápido e fácil de explicar. E a gente tem

**Luiz Morais:** talvez specs apontando pro ADR, porque a gente se a gente começa a colocar muita coisa dentro dos repositórios, pode ficar muito dentro,

**Gustavo Akira Uekita:** outra

**Luiz Morais:** aumentar o consumo de tokens também. Eh, a gente perdeu o controle de colocar ele bem indexado para fazer a engenharia de contexto ele carregando direitinho, né?

  
  

### **00:34:50**

  

**Luiz Morais:** que o pode não ser tranquilo para assistir dentro do próprio expositório.

**Gustavo Akira Uekita:** a a ideia de ter a minha ideia de ADRs dentro de do próprio repositório é para ser ADRs pontuais. Ou seja, no máximo teríamos dois ou três para ADRs gerais, eu colocaria no confluência, porque não vai ter tanta diferença entre os nossos sistemas, né? Senão a gente estaria fazendo antipaton, sendo bem sincero, se os nossos sistemas forem muito diferentes um do outro, a gente provavelmente ou vai ter um antipáter, né, ou vai ter algum problema, ou a gente herdou uma herdou uma aplicação diferente, que é possível,

**Thiago Lobo da Silva:** Так.

**Gustavo Akira Uekita:** tá? A gente já herdou um monte de aplicação por aí.

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** Eh, análise significar de parceiros, document foi uma uma herança. Então, tipo, realmente pode acontecer, mas eu acho que uma ADRs gerais ficaria no confluência mesmo, porque eh não faz sentido.

**Luiz Morais:** acho que vale a gente começar no confluence mesmo, começar no confluence,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** colocar no cloud cloud.pt vender para considerar lá os tanto os ADRs lá quanto os ADRs institucionais lá daquito, naquele repositório.

  
  

### **00:35:54**

  

**Gustavo Akira Uekita:** Faz sentido.

**Luiz Morais:** E aí, a princípio, pequenas coisas, decisões menores que o impacto aí na arquitetura que a gente nossa arquitetura não muda muito, né? A gente coloca nesse pé mesmo. E aí havendo muito muita necessidade de de ADR mais específico,

**Gustavo Akira Uekita:** No.

**Luiz Morais:** pontual e e mais geral, a gente vê se faz sentido a gente deixar também no repositório, mas a princípio no confus.

**Gustavo Akira Uekita:** ADR mais geral. que a maioria dos nossos ADS, vamos ser sinceros, vai ficar no confluência, porque eu não acho que vale a pena a gente abrir um um repositório no GitHub. Primeiro que hoje em dia é muito complicado, a gente tem que passar pelo develop, vai passar por um crio sobre aquele repositório, então é mais fácil a gente colocar dentro do nosso conflito. A gente tem o dev place playbook, então eu acho que pode ficar lá dentro em uma

**Luiz Morais:** É uma caixa de ADR lá. É,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** e a IRL também. E o bom é que eh consumo menos tokens.

**Thiago Lobo da Silva:** Okay.

**Gustavo Akira Uekita:** sim.

**Luiz Morais:** Uma coisa que eu me preocupo com a gente tá acionando muito esse PCEC é o a prática dos agentes

  
  

### **00:37:05**

  

**Gustavo Akira Uekita:** Eh,

**Luiz Morais:** aí vaiar ler tudo.

**Gustavo Akira Uekita:** tem, cara. Eu eu tava eu tava calculando o número de de tokens que eu utilizo por sessão, né? Nossa, mas também tem aqueles aquela questão de contexto, as tools também gastam bastante, tá? Eu até tava pensando em tirar o super power, já que eu a gente tá colocando o harness da IT, mas isso ainda eu tô estudando se dá para tirar se tudo que tem no superpers tem na factor, porque não faz sentido eu fazer ter duas tudos

**Luiz Morais:** Tem tudo ainda não,

**Gustavo Akira Uekita:** sobreposição.

**Luiz Morais:** mas a gente acho que a gente deveria apoiar, cara,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** o o comando plugin e aí usar é uma das principais formas de apoiar. Dependi da feedback, já deixei até um feedback lá de bentar.

**Gustavo Akira Uekita:** Mas é interessante pra gente também a gente definir um padrão, tá gente? Eh, a gente tá muito conversado padrão, né? É interessante até a gente ficar conversando sobre padrão, mas uma hora a gente vai ter que documentar o padrão também, senão fica muito livre. Liberdade é bom,

**Luiz Morais:** Eh,

  
  

### **00:38:21**

  

**Gustavo Akira Uekita:** mas até um certo ponto, né? Tipo, a gente pode deixar algumas coisas livres, mas eh o o o plugin que a gente abre PR e etc,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** pra gente manter um padrãozinho de de escala de escala é legal.

**Luiz Morais:** eu acho que ainda é momento da liberdade, né? Até ficar mais claro o o que funciona melhor aí pra gente entender o que funciona,

**Gustavo Akira Uekita:** o padrão.

**Luiz Morais:** que funciona mesmo, a gente começar a enrijecer um pouquinho mais as regras.

**Gustavo Akira Uekita:** Ah, sim. Ah, eh, é que eu confio muito no time que a gente vai manter um padrão. É,

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** a grande questão para mim é quando, por exemplo, se entrar mais gente, ficar mais fácil de explicar, etc. Eu tô pensando muito mais em explicar paraos outros times também o padrão, a gente compartilhar um padrão, por exemplo, com components, né, seria interessante, porque fechem nas nossas aplicações, querendo ou não. Então,

**Luiz Morais:** Eh,

**Gustavo Akira Uekita:** seria interessante a gente manter um padrão junto, conjunto com componentes paraa gente não ter, por exemplo, pers muito diferentes um do outro, ter questões

  
  

### **00:39:24**

  

**Luiz Morais:** tava até pensando em documentar esses padrões, cara. e até mesmo mais cria mais eh visões,

**Thiago Lobo da Silva:** Nice. Ah.

**Luiz Morais:** documentações com visão arquitetural ou a gente vai em Costum no Web, Costum no Widget, eh Trust, tem uma parte em Trust Apps e não tá claro em onboard.

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** A pessoa entender tudo isso é muito demorado. Tirar um tempo aí eu vou criar mais algumas documentações com essas visões arquiteturais e documentar padrões

**Gustavo Akira Uekita:** E e isso que a gente não tá nem falando de mobile ainda,

**Luiz Morais:** também. Aí a gente é pessoa

**Gustavo Akira Uekita:** que a gente ainda tem uma parte inteira em mobile.

**Luiz Morais:** entrar para entender tudo isso demora muito.

**Gustavo Akira Uekita:** Cara, eu eu sendo bem sincero, eu falou Thaago e sendo bem sincero,

**Luiz Morais:** Valeu, Thagão.

**Gustavo Akira Uekita:** ainda não passei mobile para vocês. Até hoje eu tô te vendo coisa de mobile

**Luiz Morais:** Fui na raça aqui. Eu já já tô com emulador aqui rodando.

**Gustavo Akira Uekita:** ainda,

**Luiz Morais:** Depois jogando iPhone aqui também para fazer o até o teste.

**Gustavo Akira Uekita:** mas nossa cara,

  
  

### **00:40:15**

  

**Luiz Morais:** O Claudinho aqui pela Tqu descobre tudo.

**Gustavo Akira Uekita:** mas cara é muit Mas é muita coisa se eu vou pensar, né, cara? Tipo, a gente tem mobile, trusth,

**Luiz Morais:** Ah.

**Gustavo Akira Uekita:** ã, cara, até hoje a gente não tirou facial biométric mesmo. Biometria, biometria só passando por biometrica análisis. A gente tá gastando muita questão de GitHubs. Eh, na verdade, GitHubs é um dos nossos maiores gastos. Eh, deixa baixo, tá? GitHub Action realmente é um dos nossos maiores gastos, tá? Eh, gasta muita coisa.

**Luiz Morais:** Agora e pode usar o runner,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** um self hosted run que fica,

**Gustavo Akira Uekita:** pode

**Luiz Morais:** como é que se diz? Bem mais barato. Sabe de algum painel que tenha o o custo do Gitub actions?

**Gustavo Akira Uekita:** tem eu tenho aqui como eh a gente tem

**Luiz Morais:** Да.

**Gustavo Akira Uekita:** a dentro de do serviço de trust, cara, a gente tem nossa, aí o negócio não vai querer abrir para mim, né? Que delícia.

  
  

### **00:41:24**

  

**Gustavo Akira Uekita:** Eh, vou compartilhar a T. Aqui embaixo a gente tem todos os custos de trust, tá? Então, se você quiser olhar aqui por AWS, certo? os custos de AWS, por exemplo. Aí aqui você vai ter todos os nossos custos de AWS pelo mais caro até mais barato, certo? Ou seja, nosso maior custo de de AWS elastic Caixa, certo? M.

**Gustavo Akira Uekita's Presentation:** M.

**Luiz Morais:** Yes. Tava instante, cara.

**Gustavo Akira Uekita:** 60 perto do reto, que no máximo é

**Luiz Morais:** Tá mais do que o m,

**Gustavo Akira Uekita:** mais que o mongo,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** é mais que tudo, na verdade, se vou pensar é uma coisa bem complicadinha, sendo bem sincero. Aí quando você quer ver de custom aqui as actions daqui é o Git Actions. Tá vendo aqui que eu mudei?

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** Esse agora isso aqui vai ser 21.

**Luiz Morais:** V se foi na última hora, cara.

**Gustavo Akira Uekita:** Ah, não. Esse daí é de

**Luiz Morais:** Não, o filtro lá em cima tá em uma hora.

  
  

### **00:43:00**

  

**Gustavo Akira Uekita:** Ah, não. Aqui de baixo é diferente. Aqui é do último mês, se eu não me engano. Ah, não, é da última hora mesmo. Deixa eu ver. Ah,

**Luiz Morais:** por

**Gustavo Akira Uekita:** não.

**Luiz Morais:** hora.

**Gustavo Akira Uekita:** Ó, o custo, o custo total do último mês, por exemplo, foi de $8, tá? Tanto que 6:21 é do último mês, tá? Aqui embaixo é do último mês sempre, tá?

**Luiz Morais:** M.

**Gustavo Akira Uekita:** Que também não vale a gente calcular custo por hora, tipo minuto, segundo, que senão também vai ter uma variação muito grande, né? Pode ser que uma hora a gente gaste mais, uma hora a gente gaste menos. Não faz sentido a gente ver isso tão, como se fala, pequeno, tão em período tão curto, mas em períodos grandes é interessante. Ó, por exemplo, aqui, 6,21 no último mês e comparação com o ú o prevéios fica como 1 men 1,45.

**Luiz Morais:** Achei esse aí de Cloud Cost overv.

**Gustavo Akira Uekita:** Também tem esse que é, eu acho que esse daí é de Esse é esse é de geral,

**Luiz Morais:** Tá pegando total.

**Gustavo Akira Uekita:** se eu não me engano.

**Luiz Morais:** É.

**Gustavo Akira Uekita:** Esses são mais gerais. Nosso, o nosso, nosso é mais específico porque o nosso,

**Luiz Morais:** Eu

**Gustavo Akira Uekita:** esse daí é o nosso, esse daí é o Esse daí é o dashboard de background.

**Luiz Morais:** tenho uma VM aqui.

**Gustavo Akira Uekita:** É

**Luiz Morais:** Eu tenho uma VM minha que eu uso um um run self e não custa zero. M.

**Gustavo Akira Uekita:** interessante.

**Luiz Morais:** Agora tem um custo da

**Gustavo Akira Uekita:** Justo. Mas, cara, toda vez que você quiser dar uma olhada no na questão de

**Luiz Morais:** Info.

**Gustavo Akira Uekita:** custos, etc., é só olhar aqui embaixo que sempre vai ter todas as questões de trust, de custos. Beleza? Valeu, Luiz.

**Luiz Morais:** Valeu aqui, né?

**Gustavo Akira Uekita:** Até mais. Ciao. Ciao.

**Luiz Morais:** Nice.

  
  

### **A transcrição foi encerrada após 00:45:58**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
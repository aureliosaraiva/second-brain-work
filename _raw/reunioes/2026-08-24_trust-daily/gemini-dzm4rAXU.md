# **ð Observações**  

 ago. 24, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA4MjRUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?usp=drive_web&tab=t.gjm3jhqvom6m) 

  
  

### **Resumo**

Revisão de arquitetura, implementação de novos fluxos de segurança e definição de estratégias para lançamento gradual.  
  
**Otimização de PRs e Segurança**  
Divisão de Pull Requests críticos reduziu riscos em produção via método de interface KPAD. Refatoração renova tokens automaticamente para evitar erros de sessão na câmera.  
  
**Gestão de Status e Host**  
Decisão estratégica de delegar o tratamento de estados expirados ao host, permitindo flexibilidade específica por unidade de negócio. Criação de ADR visa padronizar o gerenciamento desses status.  
  
**Estratégia de Rollout e Observabilidade**  
Adoção de monitoramento via logs e lançamento gradual, começando com 5% de tráfego, assegura resiliência. Melhorias na observabilidade permitem identificação automática de falhas e redução de dependências externas.

  
  

### **Decisões**

## **Alinhada**

  - **Responsabilidade de expiração delegada ao Host** A responsabilidade de tratar erros de expiração de sessão foi delegada ao Host (consumidor), removendo a implementação de comportamento rígido de erro dentro do microfrontend.
  - **Padronização de status finais via ADR** Todos os status finais e irrecuperáveis da aplicação serão padronizados e documentados através de um ADR, garantindo consistência na arquitetura e evitando soluções customizadas inconsistentes.

  

**Atualizamos a seção "Decisões"** com base no seu feedback.

Dê sua opinião: [Sim](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=True&entryPoint=decisions&confid=0zjA3RZdkbJ0pFVq0IYxDxIROAIIigIgABgFCA&isGoogler=False) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?isHelpful=False&entryPoint=decisions&confid=0zjA3RZdkbJ0pFVq0IYxDxIROAIIigIgABgFCA&isGoogler=False)

  
  

### **Próximas etapas**

  - \[Gustavo Akira Uekita\] Revisar PRs: Finalizar a revisão dos pull requests pendentes enviados por Luiz Morais.
  - \[Luiz Morais\] Contatar Mateus: Enviar uma mensagem para Mateus para discutir a tratativa da tela de expiração no fluxo de ingestão.
  - \[Gustavo Akira Uekita\] Escrever ADR: Escrever um documento de decisão arquitetural (ADR) sobre os status finais comuns que devem ser tratados dentro da arquitetura de microfrontends.
  - \[Luiz Morais\] Revisar Rollout: Revisar o draft do anúncio de rollout no canal de release para preparar a subida em produção.
  - \[Luiz Morais\] Implementar Parcel Swap: Implementar o in-source do parcel swap para benefit lead.
  - \[Gustavo Akira Uekita\] Enviar PRs Mobile: Enviar os pull requests do mobile para o time verificar após a conclusão da adição das credenciais de produção.

  
  

### **Detalhes**

  - **Revisão de Pull Requests e Segurança**: Luiz Morais informa que, devido à ausência de Thiago, eles revisaram dois Pull Requests (PRs) considerados críticos e arriscados, os quais foram divididos em partes menores para garantir maior segurança nos testes e evitar efeitos colaterais em produção ([00:04:29](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.g2i5d1tf33b1)). Gustavo Akira Uekita corrobora que a fragmentação, utilizando o método de interface KPAD, foi necessária para isolar alterações de código e garantir estabilidade, especialmente em processos de backend ([00:05:59](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.wljms6th7w30)).
  - **Desenvolvimento Mobile e Gestão de Credenciais**: Gustavo Akira Uekita explica que as tarefas mobile foram separadas em três partes (duas nativas e uma de integração entre nativo e JavaScript), seguindo o padrão já adotado anteriormente ([00:05:59](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.wljms6th7w30)). As credenciais de produção da Único para Android e iOS estão sendo integradas e mantidas diretamente no projeto como chaves de SDK, um padrão que, embora Gustavo Akira Uekita reconheça que precise de futuras discussões de segurança, foi mantido para evitar interrupções no fluxo de trabalho atual. Adicionalmente, o time aguarda modificações da equipe da Transunion no driver de documentoscopia ([00:07:03](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.uz38aurnvsv2)).
  - **Refatoração do Token CAF e Experiência do Usuário**: Luiz Morais identifica um problema com o token de sessão da CAF, que expirava em 45 segundos e causava uma experiência negativa ao redirecionar o usuário para uma tela de erro genérica. Para corrigir isso, foi realizada uma refatoração que renova o token automaticamente sempre que a câmera é reaberta, evitando que o usuário encontre problemas ao tentar substituir uma imagem ou reenquadrá-la ([00:08:22](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.al8j6k8qevgu)).
  - **Melhorias de Observabilidade e Planejamento de Rollout**: Luiz Morais implementou a emissão de tokens sob demanda e corrigiu um problema de tela branca no fluxo de ingestão. Além disso, adicionou a identificação de tipos de arquivos na observabilidade, permitindo que logs capturem especificamente a causa de falhas, como expiração ou carregamento. O plano de lançamento envolve um anúncio no canal de release e a abertura gradual em produção, começando com lotes de cinco usuários, seguidos de monitoramento, aumentos percentuais graduais e o insource do parcel swap ([00:09:51](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.ifa1d0r3xzdh)).
  - **Tratamento do Estado de Expiração e Delegação ao Host**: Gustavo Akira Uekita e Luiz Morais discutem a gestão de fluxos expirados, onde Luiz Morais inicialmente espelhou o comportamento do legado ([00:12:47](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.fszj9prfu54n)). Eles concluem que a "tela branca" ou tela de expiração estática não é ideal, e que a melhor estratégia é notificar o host, permitindo que cada unidade de negócio (BU) decida como proceder (refluxo, rejeição ou skip), dado que as necessidades variam entre produtos como "Auto" e "Benefícios" ([00:13:49](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.u9m912pxmgcb)).
  - **Padronização Arquitetural e ADR**: Gustavo Akira Uekita propõe a criação de um Documento de Decisão Arquitetural (ADR) para padronizar como status finais e irrecuperáveis (como expired, approved, reproved) são tratados ([00:19:07](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.z53lllmumj4e)). A proposta visa garantir que esses status sejam geridos de forma consistente em todos os microfrontends, evitando que assistentes de IA ou implementações individuais gerem soluções incoerentes, e garantindo que, caso o host não trate o status, o sistema forneça um tratamento de erro genérico ([00:17:52](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.l4i3p8ogr1r7)).
  - **Estratégia de Rollout e Redução de Dependência de Fornecedores**: O time debate os riscos de falhas em produção, com Gustavo Akira Uekita sugerindo o uso do fluxo de "Benefícios" para testes, devido ao seu alto volume de tráfego (throughput), o que torna uma amostra de 5% estatisticamente significativa ([00:22:07](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.ti54cf7nram1)). Luiz Morais destaca que o uso de logs de ocorrência permite que o sistema identifique falhas automaticamente e realize retentativas, reduzindo a dependência direta de provedores específicos, como o Serada, e tornando a solução mais resiliente ([00:23:01](https://docs.google.com/document/d/1a6ZdqqdWmJc096skrJGkzWWVoVN8E5sl6oZdzm4rAXU/edit?ouid=108913238464406425154#heading=h.jdq3lsp79uu5)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=0zjA3RZdkbJ0pFVq0IYxDxIROAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 24, 2026

## **\[Trust\] Daily - Transcrição**

### **00:04:29**

  

**Luiz Morais:** Opa, bom dia,

**Guilherme Malinski:** E aí, galera, bom dia.

**Gustavo Akira Uekita:** pessoal,

**Luiz Morais:** pessoal.

**Gustavo Akira Uekita:** beleza?

**Guilherme Malinski:** Beleza.

**Gustavo Akira Uekita:** Bom, o Thiago não vem, o Henrique também não. O Henrique tem outra reunião agora.

**Luiz Morais:** Então, bora.

**Guilherme Malinski:** Bora, bora.

**Luiz Morais:** Olha, botou o microfone de YouTube aí.

**Guilherme Malinski:** Oi.

**Luiz Morais:** Botou o microfone de YouTube aí agora era para gravar live, né?

**Guilherme Malinski:** Eu tô com isso aqui faz tempo, rapaz. Acredita?

**Luiz Morais:** Ah, não tava vendo não.

**Guilherme Malinski:** Faz tempo que eu tô usando isso aqui.

**Luiz Morais:** Agora só falta o canal do YouTube

**Guilherme Malinski:** Ô, só falta o canal,

**Luiz Morais:** agora.

**Guilherme Malinski:** hein?

**Luiz Morais:** Bora. Thagão falou que não ia vir, mas ele tá na nessa do R. Tem dois PRs dele. Eh, um tava meio no ponto crítico e um pouco arriscado. Ele quebrou. E aí falta fazer essa revisão. Vi que o Akira já deu um aprove. Eu também vai avisando outro aqui.

  
  

### **00:05:59**

  

**Gustavo Akira Uekita:** Eh, são bem grandes. Então a gente tá, a gente quebrou para ter mais segurança durante os testes também para que não quebrar nada em produção,

**Guilherme Malinski:** Ja.

**Gustavo Akira Uekita:** porque vai que passa alguma coisa também, né? É muito ponto crítico, mesmo a gente avaliando,

**Luiz Morais:** É muit é para subir no caminão

**Gustavo Akira Uekita:** é capaz de ter algum efeito colateral não esperado.

**Luiz Morais:** crítico, como é muito back, né?

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Aí foi melhor quebra para usar aquele método de KPAD interface, né?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** passar os os códigos não que não são usados primeiro e aí deixar os que tocam, os que mudam o comportamento por último.

**Gustavo Akira Uekita:** Exato. É a mesma coisa que eu fiz no questão do mobile. Eu separei dois em três pegs, uma parte, duas da parte nativa e uma da parte que interigam nativo com a parte do JS.

**Guilherme Malinski:** M.

**Gustavo Akira Uekita:** Eu já já vou colocar para review porque a UNICO mandou as credenciais de produção. Eu já estou adicionando as credenciais de produção, né, no Android, no iOS.

  
  

### **00:07:03**

  

**Gustavo Akira Uekita:** A gente tem o costume de colocar os credenciais lá por uma questão de facilidade também. Então, já tá quase pronto os pés. Eu só aí eu vou mandar pro time, pro time de mobile verificar. Vou deixar as evidências no PR. Eu vou deixar um vídeo da funcionamento também, tanto pro pessoal ver, como também a experiência da Único. Eh, na parte de políticas, eh, ainda estamos esperando o time da Transunion fazer as modificações do driver de documentoscopia. E por enquanto é isso da minha parte.

**Luiz Morais:** Desculpa, querido, quando tu falou temos o costume, não sei o quê, eh, aí ficou baixo porque eu não deu para ouvir alguma coisa sobre

**Gustavo Akira Uekita:** Ah, as credênci, as credenciais normalmente ficam no próprio projeto,

**Luiz Morais:** credenciais.

**Gustavo Akira Uekita:** né, a questão de Android e iOS, tá? Então eu tô adicionando as credenciais lá como SDK quis. Então temos o mesmo costume trust de colocar KIS no próprio projeto. Essa é uma coisa de discussão no futuro pra gente verificar algumas questões de segurança, mas como é o padrão no momento, eu preferi manter do que fica abrir uma discussão com o time de agora.

  
  

### **00:08:22**

  

**Luiz Morais:** Boa. É, a CAF ela tem um tem dois para contexto para contexto aqui porque eu vou falar, ela tem dois dois tokens, um que ela pede para poder carregar o o bando, quer fazer o setup e tudo e o outro para poder o token de sessão lá quando ela vai tirar a foto e tudo. E aí esse de sessão ele tava com 45 segundos. Às vezes, pelos testes, eu notei que ele aumenta sozinho. Procurei na documentação como a gente aumentar. Não, não tem, não fala nada. é algo deles mesmo. E no review com Érica, eh, também ia pra tela de erro às vezes, enquanto eu tava conversando com ela, demonstrando e aí esses 45 minutos parava, né? Ia pra tela de erro, que era uma erro, um erro genérico. Ela não tinha no protótipo. Ela achou que isso poderia dar problema também no dia a dia, porque o usuário poderia achar que era porque não enquadrou bem, tentar enquadrar bem, acabar gastando ainda mais tempo e nunca resolver o problema. Então, ela sugeriu fazer uma tela específica explicando o que foi o tempo. Eh, e também pela experiência, eu acabei achando melhor fazer uma refateração para que quando a pessoa tivesse que substituir a imagem, abrir a câmera novamente, ele renovasse o token para que evite ter transtorno, porque nesse cenário de substituição de imagem, provavelmente ele nunca ia, ele sempre iria estourar esse tema.

  
  

### **00:09:51**

  

**Luiz Morais:** Aí eu já fiz essa, esse rectorzinho aqui também, tá? aqui nos cards, que é missão de token sobre demanda. Já aproveitei, resolvi uma tela branca num fluxo de ingestão. Eh, e ainda aproveitei que eu tava fazendo isso, foi algo rápido, já a distinção do do tipo de file aqui na observabilidade para que pegue lá nos logs, nos eventos e tudo, se foi o problema por tempo, se foi o problema por por por essa inspiração, se foi por carregamento. Tem uns quatro cenáriiozinhos, eh, que a gente pode aproveitar e deixar a observabilidade mais específica. Então, já aproveitei que era rápido e já fiz para deixar esse lançamento mais eficiente. Então agora eu estou revisando, para finalizar aqui, revisando o draft já de anúncio do rollout, naquele canal de release, já para avisar que a gente vai subir pra produção e aí fazer essa abertura em produção de cinco em cinco, a gente tinha combinado antes, colocar cinco, revisar, colocar mais cinco, depois um percentual maior, depois um percentual e também já fazer o in source do parcel swap para benefit lead Ó, minha parte é isso. Sem impedimentos.

**Gustavo Akira Uekita:** Só em relação à parte da tela em branco, eu verifiquei que o que você colocou lá na parte da tarefa é em relação a um expired que vai direto pro hosts.

  
  

### **00:11:20**

  

**Gustavo Akira Uekita:** Temos duas questões. a gente tem a questão de que primeiro o host que deveria fazer a parte de lidar com esse cenário, né? Eh, segundo temos a questão de negócio. Não sabemos exatamente o que negócio espera quando dê expirate, né? Nem sabemos se é possível chegar lá primeiro, né? Por exemplo, quando a gente tem uma proposta inspirada, o que deveria acontecer com ela? Porque na minha visão, pelo menos quando a gente tá falando de benefícios, por exemplo, a gente tem a questão de que У. tempo de proposta é o mesmo tempo de inspiração da ingestão. Então, os dois tempos casam, é igual o tempo da biometria. Os dois tempos casam em relação à proposta. Então, na teoria a proposta estaria inspirada também. Não sei se esse cenário é possível, tá? Ser bem

**Luiz Morais:** Eh, agora eu tenho outro ponto que realmente não tava devolvendo feedback pro host.

**Gustavo Akira Uekita:** sincero,

**Luiz Morais:** E aí, eu também já tem outro PR já, acho que viu ainda, tá na fila. Eh, eu nem falei porque foi do dia anterior, eu coloquei por último só para poder dar vazão primeiro esses prioritários e aí eu apliquei para que devolva pro host e aí o host decide.

  
  

### **00:12:47**

  

**Luiz Morais:** Agora esse dex tem uma tela de tipo ingestão expirada no legado. Aí como tinha essa tela,

**Gustavo Akira Uekita:** Só que aquela Uhum.

**Luiz Morais:** eu peguei e espelhei para que tem o mesmo comportamento de lá.

**Gustavo Akira Uekita:** Ah, não, eu entendo,

**Luiz Morais:** Caso a gente decida alguma melhoria nesse novo fluxo,

**Gustavo Akira Uekita:** eu entendo a questão.

**Luiz Morais:** a gente vai faz

**Gustavo Akira Uekita:** E é só uma questão de tá bem alinhado com o time de orquestração,

**Luiz Morais:** outra.

**Gustavo Akira Uekita:** tá? Por causa que o seguinte, sabe porque existe essa tela no delegado?

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** A tela no delegado, na verdade, ela existe por causa de uma questão de de documentoscopia via link, entre aspas. Ela seria a tela em que o cliente veria que a documentoscopia em si estaria inspirado, por como o cliente vai via link, ele tecnicamente não teria uma experiência anterior. Então ele poderia clicar no link já inspirado e diretamente para essa tela. Eu não teria tipo uma experiência que ia fazer meio que um guard em relação à proposta inspirada, etc. Por isso que existe a tela de inspiração.

**Luiz Morais:** Você acha que só deveria chamar o mandar

  
  

### **00:13:49**

  

**Gustavo Akira Uekita:** A grande e exato que a questão

**Luiz Morais:** pro Rush? Deixa ele

**Gustavo Akira Uekita:** é é o seguinte, cada experiência,

**Luiz Morais:** decidir.

**Gustavo Akira Uekita:** cada host ele vai decidir uma maneira diferente. Por exemplo, o benefício pode ter um fluxo diferente do que de auto. Por exemplo, a auto pode só querer fazer uma nova ingestão enquanto proposta tiver ativo. benefícios pode, benefícios só passava, por exemplo, a experiência, ele só dava skip na no step, né?

**Luiz Morais:** É, eu vou vou foi bom você ter comentado. Eu vou eu vou até dar um ping Mateus porque ele tá aí na tela branca. Eu acho que não era comportamento ainda esperado. Aí jogou para é tela de inspiração como tava no legado.

**Gustavo Akira Uekita:** esperado.

**Luiz Morais:** Mas realmente pode fazer sentido mandar o rosto perguntar o que que o rosto quer. Vou dar um ping no Mateus e a gente já fecha essa parte boa. Foi bom falar nisso. Vou até deixar essa esse PR. Acho que tava eh o terceiro. Joga ele por último.

**Gustavo Akira Uekita:** Hum.

**Luiz Morais:** Dá um ping no mata.

**Gustavo Akira Uekita:** Pô, é, é que senão vai ter uma questão muito forte.

  
  

### **00:14:55**

  

**Luiz Morais:** Valeu.

**Gustavo Akira Uekita:** de clientes parados numa tela específica.

**Luiz Morais:** É porque realmente faz sentido porque quando tá inspirado o cliente não consegue resolver, nem nós também.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Então tem que ser o rosto,

**Gustavo Akira Uekita:** É por causa que aí é fluxo do host.

**Luiz Morais:** né?

**Gustavo Akira Uekita:** Aí a gente não sabe exatamente o que o host vai querer fazer. Rost pode fazer um refluxo, host pode esquipar o cliente, Rost pode só rejeitar o cliente também. semana,

**Luiz Morais:** Valeu,

**Guilherme Malinski:** Valeu,

**Gustavo Akira Uekita:** Gui.

**Luiz Morais:** Gui.

**Guilherme Malinski:** galera. Boa semana.

**Luiz Morais:** Boa semana. É,

**Gustavo Akira Uekita:** Mas é exatamente isso,

**Luiz Morais:** realmente, provavelmente inspiração,

**Gustavo Akira Uekita:** porque

**Luiz Morais:** se for por tempo, ah, provavelmente é o refluxo, né? Porque aí não teve uma crítica,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** não criticou não informação,

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** a partir disso aí negou nada.

**Gustavo Akira Uekita:** eh,

**Luiz Morais:** Provavelmente é um refo.

**Gustavo Akira Uekita:** não teve uma tentativa de fraude,

  
  

### **00:15:45**

  

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** é só uma questão de

**Luiz Morais:** É verdade. Não, li fica travado na na jornada.

**Gustavo Akira Uekita:** tempo.

**Luiz Morais:** A jornada fica travado. Uma experiência que não tem eh c action,

**Gustavo Akira Uekita:** Resolve flução, basicamente,

**Luiz Morais:** não tem,

**Gustavo Akira Uekita:** é, não tem CTA,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** então basicamente o cliente ficar parado numa tela de inspiração eterna. Eh, eh, a gente teve,

**Luiz Morais:** Legal.

**Gustavo Akira Uekita:** na verdade, isso é uma das experiências que a gente teve em relação a benefícios. Antigamente, Trush colocava uma tela de inspiração e tem biometria. Eh, o que que aconteceu?

**Luiz Morais:** Essa tela é meio inútil,

**Gustavo Akira Uekita:** Deixou o cliente parado.

**Luiz Morais:** realmente

**Gustavo Akira Uekita:** Muitos clientes ficaram parados na tela, aí ficou ruim. Aí o time de benefício veio conversar com a gente, a gente falou:"Beleza,

**Luiz Morais:** praticamente não sabemos o que fazer com

**Gustavo Akira Uekita:** vocês decidam,

**Luiz Morais:** você.

**Gustavo Akira Uekita:** vocês decidam se a gente vai te dar informação que inspirou, se o que vocês vão fazer com isso é problema de vocês agora". Mas assim,

  
  

### **00:16:44**

  

**Gustavo Akira Uekita:** isso é para deixar maleável, tá? Eh, não é uma questão que você esteja errado ou a questão de a gente deixar eh,

**Luiz Morais:** Ah,

**Gustavo Akira Uekita:** como se fala,

**Luiz Morais:** boa.

**Gustavo Akira Uekita:** é não deixar rígido suficiente para ninguém usar. Essa, esse daí é, é essa a maior questão da plataforma.

**Luiz Morais:** É isso aí. Realmente gera uma perda, pode gerar uma perda de leíd porque ele é um beco sem saída, né? Não,

**Gustavo Akira Uekita:** Sim,

**Luiz Morais:** realmente é melhor ajeitar uma vez porque senão tá melhorando o ponto e outro algo assim. Legal. Boa. Eu vou falar com o Mateus, mas eu acho que a solução realmente é chamar o rosto.

**Gustavo Akira Uekita:** boa.

**Luiz Morais:** Deixa eles decidirem e eu vou pindar porque eles podem não ter tá preparado para isso e simplesmente não fazer nada também ficando lindo.

**Gustavo Akira Uekita:** Sim. é que senão a gente vai ficar muito dependente de um de uma implementação nossa que pode não suprir a necessidade de todas as BUUS. As beas em si t muitos fluxos diferentes, com muitas, muitos tipos de lidar com cenários específicos diferentes, por exemplo, e para eh principalmente em relação a mensagens para clientes.

  
  

### **00:17:52**

  

**Gustavo Akira Uekita:** mensagens para clientes. Cada BU vai ter uma específica. Cada bu vai lidar de um jeito específico com algum tipo de cliente. Por exemplo, refluxos são muito comuns em alto, mas benefícios não tem refluxo, por exemplo.

**Luiz Morais:** Agora para aquele que não tratar,

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** a gente manda pro rosto, ele não trata. Que que a gente faz? Deixa nessa tela.

**Gustavo Akira Uekita:** o o o que que é se

**Luiz Morais:** O R recebe e o cliente também. É uma opção,

**Gustavo Akira Uekita:** o se o cliente não tratar,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a gente coloca um error genérico dentro de trust.

**Luiz Morais:** Угу.

**Gustavo Akira Uekita:** A gente pode eh sabe aquelas aqueles chamados de um error on complete, né? Eu acho que chama, eh, a gente coloca um específico para se eles não tratarem, tá? Mas vamos deixar explícito essas decisões. Eu vou escrever um ADR explícito sobre isso, por causa que isso é um padrão de microfront nosso, tecnicamente de ADR e tecnicamente são status comuns que deveriam existir dentro de todas as nossas experiências, tá bom?

  
  

### **00:19:07**

  

**Luiz Morais:** Uhum. Agora acho que isso aí não é arquitetura ainda, né?

**Gustavo Akira Uekita:** é tecnicamente na arquitetura por causa que você vai é uma regra de negócio muito

**Luiz Morais:** Um RN is uma regra de negócio,

**Gustavo Akira Uekita:** específico, só que a a parte de subir todas as subir

**Luiz Morais:** um requisito funcional.

**Gustavo Akira Uekita:** todas as todos os status finais impossíveis de recuperar por tr é importante. Isso é uma decisão arquitetural que é a parte de subir todos os subir todos os status

**Luiz Morais:** Ah, isso

**Gustavo Akira Uekita:** finais, ou seja,

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** por exemplo, expired complete, que na verdade é o finished, né, no caso de document injection, approved, reproved, rejected. Então isso sim é uma decisão arquitetural que eu ia, eu vou colocar numa DR. É simples, mas isso daí vai ajudando pra gente não ter ah IA também provendo algumas soluções meio estranhas, porque sendo bem sincero às vezes aí a quer fazer tudo dentro do microfrontend. Eu percebi isso esses dias. Ele ele tava tentando fazer com que todas as telas fossem próprias nossas. Eu falei, ó,

**Luiz Morais:** E aí é literalmente um jor,

  
  

### **00:20:16**

  

**Gustavo Akira Uekita:** não vai dar não.

**Luiz Morais:** muitas vezes um estagiário.

**Gustavo Akira Uekita:** É, ela é um estagiário que acha que a gente não não tem cliente. Os clientes vão aceitar que a gente coloque tudo da forma que a gente quer. Não, não é bem assim que a manda toca. Mas legal, cara. Eh, mas é uma boa visibilidade do que você tá fazendo também. É bom, é bom ter essa visão sobre as questões que estão quebrando, mas é bom alin esse essa questão específica de expired é bom alinhar com time de orquestração e o time de alta equity para saber o que eles vão fazer,

**Luiz Morais:** B

**Gustavo Akira Uekita:** porque a gente em nós em específico,

**Luiz Morais:** Угуm.

**Gustavo Akira Uekita:** eh, é bem difícil a gente lidar com esses cenários que não são recuperáveis internamente, tá bom? Yeah.

**Luiz Morais:** Yeah. Valeu.

**Gustavo Akira Uekita:** Eu

**Luiz Morais:** Tô com uns três PRs aí, se puder me ajudar. Os PRzinhos eh meio meio não arriscada que mexe mais em

**Gustavo Akira Uekita:** tô vendo os PRs de poucos em poucos.

**Luiz Morais:** casa,

**Gustavo Akira Uekita:** Eh, eu, eu, eu tô passando de um em um.

  
  

### **00:21:11**

  

**Luiz Morais:** aquele Eu vi

**Gustavo Akira Uekita:** Eu tô eu aprovei um hoje de manhã, se eu não me engano.

**Luiz Morais:** já, já meiei, cara. Eu ia lançar sábado,

**Gustavo Akira Uekita:** Aí eu tô vendo outro.

**Luiz Morais:** tem aquela pressa lá, vamos lançar, vamos qualquer coisa deixo para depois, mas eh eu vi que não ia ser legal. ia ter fricção no lançamento,

**Gustavo Akira Uekita:** Não,

**Luiz Morais:** porque essa na experiência lá testando várias vezes e a tua

**Gustavo Akira Uekita:** principalmente com cliente,

**Luiz Morais:** explicção é melhor esperar um dia

**Gustavo Akira Uekita:** não fluxo que não tem muito cliente,

**Luiz Morais:** mais.

**Gustavo Akira Uekita:** você dá problema é um grande risco. Depois que eu pensei, na verdade em proporção,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** quando você tem um fluxo com menor truput, com um erro específico,

**Luiz Morais:** um erro é 10% de erro.

**Gustavo Akira Uekita:** um erro é 10%. Às vezes mais, na verdade, um erro é 20. Imagina.

**Luiz Morais:** Perdeu um contrato de 40, 50k. Ah,

**Gustavo Akira Uekita:** Não é legal. Não é legal.

  
  

### **00:22:07**

  

**Gustavo Akira Uekita:** Por isso que eu eu tava até pensando, falei:"Nossa, eh, pensando nesse sentido,

**Luiz Morais:** eu.

**Gustavo Akira Uekita:** pô, será que testar em benefícios não é mais legal?" Porque benefícios é o nosso maior tripute, tá? Então, se você pegar 5% do triput de benefícios, já é um teste bem legal. H, principalmente nos horários de pico, que é lá paraas das 1 às 3 da tarde,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** eu

**Luiz Morais:** O benefício ainda ter que fazer o o Window source testar e demorar demorar um pouquinho.

**Gustavo Akira Uekita:** tenho

**Luiz Morais:** Eu acho que subir e ficar acompanhando de um, por exemplo, pegar o lead mesmo, porque tem um painel lá que você vê se ele passou por geometria, pro documentoscopia, se ele passar, se você vê que ele passou e já fez rápido,

**Gustavo Akira Uekita:** metoscopias.

**Luiz Morais:** você coloca. Você v que ele tá demorando já tira flag já para ele voltar para

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** ser recuperar o próprio lead

**Gustavo Akira Uekita:** A grande questão é que eu vou,

**Luiz Morais:** ainda.

**Gustavo Akira Uekita:** eu tô pensando em formas de a gente mudar o

  
  

### **00:23:01**

  

**Luiz Morais:** E o legal cara é o que até desse último PR que eu coloquei,

**Gustavo Akira Uekita:** provider.

**Luiz Morais:** eh, tem muita coisa que tá gerando ocorrências aqui. Então, tipo assim, ele teve problema abrir a câmera, teve estourou os 45 segundos, tudo cai nas ocorrências aqui.

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Então a gente pode ficar escutando, consultando aqui, se ele teve uma, duas ocorrências já vira pro serado,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** aí no retry ele já recupera, já resolve. Ele é bom demais quando a gente fica menor independente do do provedor, né?

**Gustavo Akira Uekita:** Ah, com certeza.

**Luiz Morais:** A observabilidade fica bem melhor,

**Gustavo Akira Uekita:** Elas eu não quero ser dependente do Serada

**Luiz Morais:** cara.

**Gustavo Akira Uekita:** nunca, mas ser dependente de qualquer provedor é um

**Luiz Morais:** É,

**Gustavo Akira Uekita:** problema,

**Luiz Morais:** é.

**Gustavo Akira Uekita:** cara. Mas é isso.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Uma boa semana, cara. Um bom trabalho e é nós.

**Luiz Morais:** Valeu. Boa semana aqui.

**Gustavo Akira Uekita:** Até mais. Ciao.

**Luiz Morais:** Co?

**Gustavo Akira Uekita:** Ciao.

  
  

### **A transcrição foi encerrada após 00:24:04**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
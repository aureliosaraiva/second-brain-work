# **ð Observações**  

 ago. 19, 2026

## **Technology Leadership Sync**

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Eduardo Costa](mailto:jose.costa@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com.br) [~~Eduardo Maçan~~](mailto:eduardo.macan@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Technology Leadership Sync](https://calendar.google.com/calendar/event?eid=NHYyNWNtOTNzZ3VwcXBtcXBpMWRuMTBpamxfMjAyNjA4MTlUMTQwMDAwWiByYWZhZWwubGVvbmFyZG9AY3JlZGl0YXMuY29tLmJy) [Notes - Technology Leadership Sync](https://docs.google.com/document/d/1sJt3_rjYqY1e7Y396TM4A07i_NuQIbkisJ_h8yFr6HU/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?usp=drive_web&tab=t.xcgoknq5l5d3) 

  
  

### **Resumo**

Discussão sobre otimização de sincronização, melhorias na observabilidade e redefinição dos critérios para incidentes e post-mortems.  
  
**Otimização sincronização de repositórios**  
Um filtro para repositórios arquivados reduziu o tempo de sincronização de 2 para 3 horas. O uso de túneis Cloudflare foi avaliado para garantir o acesso privado a recursos internos.  
  
**Melhoria na observabilidade técnica**  
A adoção de instrumentação via traces substitui logs tradicionais para fornecer dados detalhados. A padronização de convenções semânticas auxilia o rastreamento entre serviços.  
  
**Revisão gestão de incidentes**  
O volume elevado de incidentes exigiu uma mudança na estratégia operacional. A decisão principal foi revisar os critérios de criticidade para focar apenas em incidentes graves.

  
  

### **Próximas etapas**

  - \[Aurelio Saraiva\] Verificar Coverage S3: Validar o processo atual de armazenamento de dados de cobertura no S3 para confirmar o fluxo de trabalho utilizado hoje.
  - \[Aurelio Saraiva\] Contatar Vinícius: Abrir um chamado ou discutir com o time do Vinicius sobre a integração do backstage no MCP para resolver a exposição de recursos.
  - \[Rafael Leonardo\] Proposta Incidentes: Apresentar a nova matriz de severidade de incidentes proposta para os membros pertinentes da equipe.
  - \[Aurelio Saraiva\] Categorizar Incidentes: Criar item de ação sobre a categorização de incidentes. Estabelecer critérios claros para distinguir entre bugs e incidentes de baixa criticidade.
  - \[Rafael Leonardo\] Analisar Distribuição Incidentes: Analisar a distribuição de início e duração dos incidentes fora do horário comercial. Discutir os dados com Armando e Andy.
  - \[Renato Zannon\] Criar POC Ferramenta: Desenvolver uma prova de conceito para a ferramenta de registro de atributos do OpenTelemetry. Avaliar a viabilidade da estratégia antes da próxima reunião.

  
  

### **Detalhes**

  - **Otimização da Sincronização do Safe Settings**: Rafael Leonardo relata que o processo de sincronização do Safe Settings estava levando entre duas a três horas para ser concluído, devido ao processamento de todos os repositórios, incluindo os arquivados. Para otimizar essa operação, Rafael Leonardo implementou uma melhoria que filtra repositórios já arquivados, o que reduzirá significativamente o tempo de sincronização completa. Aurelio Saraiva sugere mover os repositórios arquivados para outra organização para tornar as análises mais leves. A alteração foi testada e confirmada como funcional ([00:01:45](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.tqpzs1j4lm6c)).
  - **Acesso ao Backstage e Integração com API**: Aurelio Saraiva discute a necessidade de acessar o Backstage para utilizar o protocolo de contexto de modelo (MCP), sem a necessidade de expor publicamente a API através do gateway Kong ([00:03:08](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.p5iat2n5ib0q)). Rafael Leonardo propõe como alternativa o uso de túneis da Cloudflare dentro do cluster para permitir o acesso privado, evitando a exposição pública. Aurelio Saraiva menciona que a equipe atualmente utiliza o S3 para cobertura de dados, mas que pretende verificar se o acesso pode ser feito diretamente pelo Backstage ([00:04:23](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.iain3453u1y)).
  - **Implementação de MCP com Cloudflare Tunnels**: Para habilitar o MCP no Backstage de forma segura, Rafael Leonardo sugere utilizar instâncias do Cloudflare Tunnels para expor recursos privados através do acesso da Cloudflare ou MCP Gate, contornando a necessidade de exposição pública. Essa solução permitiria acessar serviços internos sem a necessidade de uma VPN ([00:08:08](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.mab4jy3sdg5e)). Embora essa iniciativa não seja uma prioridade alta no roadmap da fundação e de segurança da informação, a equipe concorda que essa capacidade facilitaria a liberação de outros MCPs no futuro ([00:09:39](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.8xxtobciigkg)).
  - **Desafios de Autenticação e Proxy**: Aurelio Saraiva e Renato Zannon debatem os desafios de autenticação para o MCP, dado que o Backstage possui seu próprio mecanismo de autenticação. Renato Zannon sugere que, ao utilizar o MCP Gate, a autenticação via SSO (Single Sign-On) poderia ser preservada ([00:06:58](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.rc9487rib43k)) ([00:12:21](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.bnzbztz48bjr)). Eles concluem que pode ser necessário ajustar as regras no gateway Kong ou realizar o proxy via frontend, similar ao que já é feito para a API, para garantir que o fluxo de autenticação seja mantido ([00:14:38](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.2hszi98syhx0)).
  - **Melhoria no Fluxo de Sincronização**: Em relação ao Safe Settings, Aurelio Saraiva e Renato Zannon concordam que re-sincronizar todos os repositórios a cada alteração de configuração é ineficiente. Eles sugerem a adoção de um fluxo de trabalho baseado em eventos, que acionaria atualizações apenas quando alterações reais ocorressem, em vez de depender de uma sincronização completa ([00:17:03](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.mn0kn855x942)).
  - **Observabilidade através de Tracing**: Renato Zannon apresenta o trabalho recente de instrumentação utilizando traces, em vez de logs tradicionais, para o plugin JWT no Datadog. Essa abordagem fornece metadados detalhados sobre as requisições, motivos de rejeição e interações entre serviços, sem gerar logs excessivos e com melhor custo-benefício ([00:18:59](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.2j5fuprd6htd)). Renato Zannon enfatiza a importância de incentivar as equipes a adotarem padrões de convenções semânticas para atributos, o que tornaria os dados de observabilidade mais estruturados e úteis ([00:23:20](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.829yj4e5cgym)).
  - **Cultura de Observabilidade e Monitoramento**: Os participantes discutem as dificuldades em incentivar as equipes a adotarem práticas melhores de observabilidade. Renato Zannon observa que os times frequentemente dependem apenas de logs e têm dificuldade em monitorar o sistema após um lançamento, muitas vezes ignorando dados importantes no Datadog ([00:25:52](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.856ypn9zqzvv)). Aurelio Saraiva e Renato Zannon concordam que é essencial focar na instrumentação de métricas de negócio antes que problemas ocorram, permitindo uma visão clara da saúde das aplicações além das taxas de erro ([00:29:39](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.90gd26t3gizy)).
  - **Gestão de Incidentes e Post-mortems**: Rafael Leonardo compartilha dados sobre os incidentes dos últimos 90 dias, observando que, embora o volume seja alto (124 incidentes elegíveis), a publicação de post-mortems é baixa ([00:42:52](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.6d5tf6gv15sa)). A equipe concorda que o processo atual de exigir post-mortems para todos os incidentes não tem sido eficaz ([00:44:15](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.nuysf7otqo0x)). Rafael Leonardo propõe revisar os critérios de criticidade e focar os post-mortems apenas em incidentes críticos ou recorrentes, garantindo que as ações de melhoria sejam efetivamente implementadas ([00:45:31](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.14p7b1cq98pp)).
  - **Padronização de Convenções Semânticas**: Renato Zannon e Aurelio Saraiva discutem a importância de padronizar atributos semânticos (como "Person ID" ou "Account ID") em todos os serviços, para facilitar a resolução de problemas e o rastreamento cross-service ([00:56:05](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.o8t0gla02oo)). Aurelio Saraiva informa que a equipe já está trabalhando na padronização de nomenclatura de produtos e operações no "Tool Kit" ([00:57:09](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.cw50rzmxfior)). Renato Zannon sugere o uso de ferramentas do OpenTelemetry para manter essas definições de forma consistente, permitindo uma melhor compatibilidade e estruturação de dados entre diferentes linguagens e plataformas ([00:58:25](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.vb4o5e17x3sz)).
  - **Log Métrica e Cardinalidade**: Renato Zannon discutiu a estratégia de log métrica, enfatizando a necessidade de cuidado com a cardinalidade, tópico sobre o qual Renato Zannon tem pesquisado e lido em um livro. Renato Zannon planeja continuar a exploração deste tema para aprimorar a implementação ([00:59:35](https://docs.google.com/document/d/1UJ8E_KilrHHBILQSKTvHYCNhpJGRy3VYCfgOQjrFtWc/edit?ouid=108913238464406425154#heading=h.qjz5h22zsbrs)).
  - **Performance de Throughput e Input/Output**: Rafael Leonardo mencionou que a carga de leitura de três livros simultâneos causou uma queda no throughput . Renato Zannon observou que o alto Input/Output (I/O) está dificultando a manutenção do throughput, um ponto com o qual Rafael Leonardo e Renato Zannon concordaram durante a discussão .
  - **Agendamento de Reunião de Acompanhamento**: Rafael Leonardo informou que precisaria sair e confirmou que uma reunião de acompanhamento está agendada para a segunda-feira à tarde . Rafael Leonardo enviou o convite para a equipe e abriu a possibilidade para que mais participantes sejam adicionados, se necessário .
  - **Desenvolvimento de Prova de Conceito e Processamento no Final de Semana**: Renato Zannon declarou a intenção de estudar melhor a estratégia discutida e desenvolver uma Prova de Conceito . Rafael Leonardo recomendou que Renato Zannon aproveitasse seus tokens durante o final de semana e deixasse o computador ligado para garantir que o processo continuasse em execução .

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LriV2wzwqMgLXUOeP3IGDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 19, 2026

## **Technology Leadership Sync - Transcrição**

### **00:00:00**

  

**Rafael Leonardo:** Ô louco, eh, p\*\*\*\*, eu tava falando que, eh, agora tá rolando lá o SC do Safe Settings. Eh, ele roda uma vez por dia um sync e ele roda um sync quando ele recebe eventos. Eh,

**Aurelio Saraiva:** Tá. Você você chegou a testar,

**Rafael Leonardo:** e aí ele tá rodando uma vez por dia só porque são três carre no total e p\*\*\*\*

**Aurelio Saraiva:** ver se tá certo.

**Rafael Leonardo:** tava levando umas duas 3 horas para fazer o sync completo. Eh, eu tô fazendo, eu fiz uma mudança no local e aí abriu uma, a mesma melhoria no upstream, que é para ele esquipar repos que já estão arquivados.

**Aurelio Saraiva:** Aham.

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** Ah,

**Rafael Leonardo:** então, enfim, isso,

**Aurelio Saraiva:** por isso que eu tava querendo.

**Rafael Leonardo:** com isso,

**Aurelio Saraiva:** Tá aí.

**Rafael Leonardo:** com isso eu diminuo o tempo de full 5 para o full para, sei lá, cada 2 horas ou alguma coisa assim.

**Aurelio Saraiva:** Tá. Me dá, me dá um minutinho, paraaí.

**Rafael Leonardo:** Ah. Fodeu.

**Aurelio Saraiva:** Esperando ser minha internet melhor aqui.

  
  

### **00:01:45**

  

**Aurelio Saraiva:** A a 109 na outra agora melhora um

**Rafael Leonardo:** p\*\*\*\*,

**Aurelio Saraiva:** pouco. Eh, tá me escutando, né?

**Rafael Leonardo:** tô te tô te ouvindo.

**Aurelio Saraiva:** Ah, tá. Não,

**Rafael Leonardo:** Ja.

**Aurelio Saraiva:** eu peguei ali que você falou que tava filtrando pelos repos arquivados. É por isso que eu tô querendo mover os repos arquivados eh para uma outra org, cara. É porque toda vez que eu tenho que fazer alguma algum tipo de análise no C, eu sempre tá pesado, cada vez mais pesado, tá? Mas o que eu ia perguntar, você testou se ele tá fazendo sync mesmo ali assim?

**Rafael Leonardo:** testei. Eu fiz umas dei umas mãos,

**Aurelio Saraiva:** Então,

**Rafael Leonardo:** umas mãozadinhas e a alteração do roll set que você tinha feito subiu. Tá vendo? Eh,

**Aurelio Saraiva:** porque eh eu criei Ricet na mão lá, tá? Eh, eu tinha criado

**Rafael Leonardo:** entendi.

**Aurelio Saraiva:** Desculpa aí a cabeira dela na mão. Na mão, na mão, entre aspas, né? Eu entrei lá no o Claudinho, né?

  
  

### **00:03:08**

  

**Rafael Leonardo:** Cara, eu vou fazer o seguinte,

**Aurelio Saraiva:** Eu entro lá no inscrito e e falei e falei para ele para

**Rafael Leonardo:** eu vou deletar ela,

**Aurelio Saraiva:** ele replicar as confessões de Ricardo. Aí ele replicou.

**Rafael Leonardo:** tá? Eu vou deletar a Rul 7 porque isso vai gerar um evento e aí o full deveria

**Aurelio Saraiva:** Não, você eh se você criar uma rolet nova deveria deveria pagar, né,

**Rafael Leonardo:** também. Boa,

**Aurelio Saraiva:** também tá

**Rafael Leonardo:** boa. Melhor certinho, mano. Tá pronto do

**Aurelio Saraiva:** pronto o bagulho

**Rafael Leonardo:** bagulho.

**Aurelio Saraiva:** diz uma coisa, a gente consegue restringir eh liberar acesso o alguma forma de liberar o ingresso, dentro do git ou ou eu ter que expor no no

**Rafael Leonardo:** p\*\*\*\*, isso é f\*\*\*, né? Eh, cara, faz tempo que eu não olho para esse assunto.

**Aurelio Saraiva:** cong

**Rafael Leonardo:** Não sei. A, sei lá, da última vez que eu olhei, a resposta seria precisaria expor. Agora eu não tenho certeza.

**Aurelio Saraiva:** tem cabeça, provavelmente você tem que expor não. É que eu precisava expor o, eu não queria expor o backstage, né?

  
  

### **00:04:23**

  

**Rafael Leonardo:** É assim,

**Aurelio Saraiva:** Precisava expor o backstage para usar

**Rafael Leonardo:** dá para fazer uma gambiarra,

**Aurelio Saraiva:** IPI.

**Rafael Leonardo:** que é a gente coloca o cloud flare Z dentro do cluster e aí a gente usa o tunels e o o cloud falar tunnels no CI. Mas p\*\*\*\*, isso é isso é bem distorção, cara.

**Aurelio Saraiva:** Ah, não, mas eu acho que que é, cara, acho que tem muita coisa para eh muita concuração para coisa, que seria só para liberar o backstage, sabe? É, eu queria eh precisava acessar o backstage do do Gitback, né?

**Rafael Leonardo:** Ага.

**Aurelio Saraiva:** GPI para consultar o os dados do Saps e outras coisas também.

**Rafael Leonardo:** Deixa eu

**Aurelio Saraiva:** Mas esa aí, a gente tá fazendo upload, não tá? Mas é, a gente faz upload, se eu não me engano. O, pera,

**Rafael Leonardo:** pro S3.

**Aurelio Saraiva:** deixa dar uma verificada pro a gente faz parte 3 do do coverage. Ah, eu achei que a gente fazia o Pow direto pro backstage,

**Rafael Leonardo:** Quase quase

**Aurelio Saraiva:** isso tá,

**Rafael Leonardo:** certeza.

**Aurelio Saraiva:** eu vou dar um double check nisso aí para ver como é que a gente faz hoje,

  
  

### **00:05:50**

  

**Rafael Leonardo:** Eu confirmo agora para você.

**Aurelio Saraiva:** tá? Eu queria uns MCP.

**Rafael Leonardo:** Ja. La próima.

**Aurelio Saraiva:** aqui extra do backstage, né? Roda local são, né? Só, né? Porque para acessar coverage uma de segurança no corte, né? Aí aí eu consigo fazer análise da da de aplicatórios, né? Fazendo perguntas pro corp também, né? Tipo co análise de segurança e tudo mais.

**Rafael Leonardo:** Pô, isso, cara, isso seria bem f\*\*\*. Se se não, né, quando a gente consegue disponibilizar o MCP paraas pessoas. Temudo de autenticação de devy, eh, que o MCP do backstage suporta em formato alfa. Eh, p\*\*\*\*, a gente tá fazendo atualização agora do plugin de frontend para poder ativar

**Aurelio Saraiva:** É, então eu tava falando com o Vinícius,

**Rafael Leonardo:** ela.

**Aurelio Saraiva:** acho, né, Network, acho que é esse, né? Eh, a gente eh tava falando com ele pra gente adicionar o o backstage na no MCP

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** da Cloud Flir lá, que tem o Rift também. Ah,

  
  

### **00:06:58**

  

**Rafael Leonardo:** Aham.

**Aurelio Saraiva:** a ideia era colocar ali, né? Então, só que o Cloud FL também não tem acesso ao direto, né? Então eu tenho que expor no contin, né? O ponto ali é que o backstage tem uma autenticação própria, né? E se eu usar o plugin do JWP lá, eh, não passa, né? O tema, eu vou ter que expor com o modelo de autenticação padrão do B, né?

**Rafael Leonardo:** Cara,

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** tem uma tem

**Aurelio Saraiva:** eu não sei o quanto que o quão arriscado seria,

**Rafael Leonardo:** Mano,

**Aurelio Saraiva:** né? Mas eh eu acho que talvez o maior risco é que

**Rafael Leonardo:** cara, não precisa,

**Aurelio Saraiva:** esteja, né?

**Rafael Leonardo:** não precisa. Esse é o ponto. Tem uma gambiarra que a gente quer fazer há muito tempo e a gente não faz por falta de usase. Eh,

**Aurelio Saraiva:** Não.

**Rafael Leonardo:** esse é um excelente primeiro. Tem isso aqui, ó, que seria reaproveitado no caso do GitHub, mas ah, deixa eu te mostrar uma imagem e ela essencialmente explicar bem como o bagulho funciona.

  
  

### **00:08:08**

  

**Aurelio Saraiva:** Угуm.

**Rafael Leonardo:** Boa. Tem um componente da Cloudfl que é o Taniels Mangja. Eh, essencialmente a gente queria colocar uma instância do Tânel, do Cloud Flard, rodando dentro do núcleo, eh, para que a gente conseguisse acessar recursos que são privados através do Cloudfare Access ou de outros serviços da Cloudfare, como MCP Gate. Então, p\*\*\*\*,

**Aurelio Saraiva:** Mhm.

**Rafael Leonardo:** a gente consegue expor o backstage, eh, usando até o endereço, o endereço o o endereço dele do Ingress e não o endereço público lá do

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** do Do, do access. Eh, e as requests chegam lá direto. O que isso faria de muito louco é que isso desbloqueia todo o case que eventualmente seja acessível de forma privada. Eh, daria para rotear isso pelo pelo ARP, por exemplo, para que você não precise mais de VPN para poder acessar as paradas que estão no Ingress.

**Aurelio Saraiva:** Tá legal. É porque eu acho que isso inclusive, cara, me parece que viabilizaria a terra de liberar mais MCPs daí no cor de outros lugares e aplicações internas também, né? Sem passar pelo Kong,

**Rafael Leonardo:** p\*\*\*\*,

**Aurelio Saraiva:** né?

  
  

### **00:09:39**

  

**Rafael Leonardo:** para c\*\*\*\*\*\*, para c\*\*\*\*\*\*. Eh, assim, isso tá sendo muito honesto, parado no roadmap de foundation e no roadmap de Infosc, até onde eu sei, por falta de usase. Eh, cara, se isso é uma capacidade que a gente quer ter e que faz sentido pra plataforma como um todo, eh, p\*\*\*\*, era a desculpa que eu queria.

**Aurelio Saraiva:** É, eu eu não tenho mais não, tá? Não dá. Eh, eu só tenho o case do backstage, eh, que é um case meu, só com que,

**Rafael Leonardo:** que só hora ele usa,

**Aurelio Saraiva:** eh, não, não só eu que uso,

**Rafael Leonardo:** né?

**Aurelio Saraiva:** né, mas eu queria liberar, eu queria liberar no no MCP lá do do Calla, né, para que todos os devs pudessem utilizar também os MCP do backstage, né, para consumir informação de documentação, informação de aplicação, catálogo ver e outras coisas. também, né, pra gente conseguir experimentar isso aí no próprio Harness também lá para conseguir informação, né?

**Rafael Leonardo:** Eh, Zanão, eu tava tentando conseguir uma desculpa com Aurélio para falar sobre isso aqui. É, cara, isso é zero prioridade nos backlogs de foundation fosse,

**Aurelio Saraiva:** Ja.

**Rafael Leonardo:** mas enfim.

  
  

### **00:11:00**

  

**Rafael Leonardo:** Eh, dado dado a dificuldade,

**Renato Zannon:** M.

**Rafael Leonardo:** não é dificuldade, né? Isso é até fácil, mas dado o risco de expor nossos MCPs paraa internet sem o Crédita JWT, eh, p\*\*\*\*, talvez talvez seja acionável dentro desse contexto.

**Renato Zannon:** você diz, eh, mas espera, o o contexto que o Auré tava comentando aqui é um case de dev, né? né? O que que você tava em que tipo de case você estava em mente? Não tinha uso tem a

**Rafael Leonardo:** Não, não

**Aurelio Saraiva:** Não, é que tem os, mas é eh tipo basicamente eu precisar eh eu não queria ter

**Renato Zannon:** solução.

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** que pôr o backstage no API no Cong, tá? Eh, a IPI dele, porque a gente tem tá exposto lá, mas via CR. Né? Eh,

**Renato Zannon:** Mhm.

**Aurelio Saraiva:** mas eu não queria já ter que expor a IPI dele para consumir os MCP, eh, e liberar para todo mundo, né? Só para só para poder funcionar o MCP para as pessoas. E hoje eh CL não consegue acertar o ingres, né, diretamente, né, que vai passar pelo pelo Cong, né?

  
  

### **00:12:21**

  

**Renato Zannon:** Mas pera, deixa eu só entender o o backstage que eu acesso. é o front, só que esse front também precisa acessar a API, certo? Então a API também tá proxiada pela cloud flir.

**Rafael Leonardo:** Não, porque o front intermedia as chamadas pro backend do backstage.

**Renato Zannon:** Ah, o front não é um spa, né? Ah, tá. OK. OK. Então eu tenho um contêiner no backend que faz o ster com

**Rafael Leonardo:** Não,

**Aurelio Saraiva:** É, mas mesmo assim eu ten eu tenho é Só que de qualquer forma eu tenho uma camada

**Renato Zannon:** proxim.

**Aurelio Saraiva:** na frente ali de autenticação do lot, né,

**Rafael Leonardo:** pro fronte.

**Aurelio Saraiva:** de ou seja, do SSO, né, e tal,

**Renato Zannon:** Угу.

**Aurelio Saraiva:** tanto front quanto para IPI, tá? Ele funciona para tudo, tá? Então mesma mesmo seu acesso para IPI, né? Eh, por mais que eu tenho front intermediano ali, né, aquela rota, né, que é. Ainda assim ela só tá disponível via o cloud flash com login interessual,

**Renato Zannon:** Sim.

**Aurelio Saraiva:** né?

**Renato Zannon:** o o que eu tô querendo, onde eu tô querendo chegar é porque que a gente não consegue usar o mesmo metodologia pro caso do MCP, talvez no caso do MCP, a gente precisaria passar pelo MCP Gate, né, eh, para poder eh ter o nível do de autenticação viaSo, só que olhando para MCP e você estaria pelo fluxo do off lá, autorizaria o acesso e boa.

  
  

### **00:13:42**

  

**Renato Zannon:** Não sei se eu tô perdendo algum pacote.

**Aurelio Saraiva:** Ah, pode ser. Eu não conheço tanta dinâmica dentro do CL.

**Rafael Leonardo:** Bom, tá bom.

**Aurelio Saraiva:** que a ideia seria usar o mesmo modelo do do Rift, sabe? Lá do pessoal acessa ali, né?

**Renato Zannon:** Isso

**Aurelio Saraiva:** Aparece lá e MCP ship, MCP do

**Rafael Leonardo:** Bom, beleza. Não foi dessa

**Aurelio Saraiva:** backstage

**Renato Zannon:** não, não, não tô dizendo que não, não se aplica. Acho que é só eh,

**Rafael Leonardo:** vez.

**Renato Zannon:** minha internet tá bem ruim. Acho que eu tô tô com delay com vocês. Eh,

**Aurelio Saraiva:** a minha também.

**Renato Zannon:** mas eh eu não é que eu acho que não se aplica, Rafa. Só acho que não é um pré-requisito, mas a gente pode enfiar como desculpa também.

**Rafael Leonardo:** Вот.

**Renato Zannon:** Não tem problema. Eh,

**Rafael Leonardo:** Não, não vou fazer isso, cara. Ficou gravado. Tá tudo

**Renato Zannon:** boa, boa, boa. Não,

**Rafael Leonardo:** bem.

**Renato Zannon:** beleza, já que tá transcrevendo, então a gente já mais faria isso.

  
  

### **00:14:38**

  

**Aurelio Saraiva:** Ah, beleza. Já vou abrir uma com Vinícius e falar que Zannon sabem resolver o problema.

**Rafael Leonardo:** О. Yeah.

**Renato Zannon:** Com ele mesmo. É,

**Aurelio Saraiva:** Então,

**Renato Zannon:** o time do V também, então deveria ser por lá. Eh, talvez a gente precise expor sim o backend no eh no no Cong, né, nesse setup. Eh, ou fazer proxy via front aí, não sei se faz sentido como a gente faz para

**Aurelio Saraiva:** Mas é a mesma, é o mesmo host.

**Renato Zannon:** aí.

**Aurelio Saraiva:** É o mesmo rost tanto para quanto

**Renato Zannon:** Uhum. Mas digo, talvez a gente tenha que ajustar a regra do Cong. Eu não sei se é possível fazer o prox ou se faz sentido fazer o proxy do MCP também via fronte, como a gente faz para PI. Eh, se for, se for, beleza, não precisa mudar essencialmente nada no como. Se não for, aí talvez a gente tem que colocar uma regrinha de PEF lá, uma rota nova, barra MCP, que a gente dev/MCP, que esse tomei a garreada aqui da gata que protocolo, eh, o barcp ele passa a fazer proxy direto pro backend, sabe?

  
  

### **00:15:45**

  

**Renato Zannon:** ao invés de passar pelo fronte, seria uma

**Aurelio Saraiva:** Ah, tá.

**Renato Zannon:** possibilidade.

**Aurelio Saraiva:** É que o o barra MCP que existe do backstage,

**Rafael Leonardo:** Eu

**Aurelio Saraiva:** ele já é ele já é ele é uma IPI comum, tá? É como se fosse só um pé de igual.

**Renato Zannon:** Entendi.

**Aurelio Saraiva:** Não tem muita diferença.

**Renato Zannon:** Ah, então o

**Aurelio Saraiva:** Não tem diferença de para assim,

**Renato Zannon:** cara

**Aurelio Saraiva:** se eu liberar IPI, eu libero o MCP também. Claro, poderia restri por peça, né?

**Rafael Leonardo:** vi aqui, tá tudo liberado.

**Renato Zannon:** Uhum.

**Rafael Leonardo:** Não tá tudo liberado,

**Renato Zannon:** Sucesso.

**Rafael Leonardo:** eh,

**Renato Zannon:** Então,

**Rafael Leonardo:** igual a não vai precisar ajustar o

**Renato Zannon:** ah, show, então,

**Rafael Leonardo:** cong.

**Renato Zannon:** mais fácil ainda. Então, acho que é mais questão de olhar do ponto de vista de autenticação da MCP, né? E aí para esse tipo de a gente delega pro MCPG.

**Aurelio Saraiva:** que a gente tava falando antes,

**Rafael Leonardo:** tava falando do safe settings, eh,

**Aurelio Saraiva:** tá?

**Rafael Leonardo:** e do processo de sync. Eu criei um l aqui, tô esperando ele apagar.

  
  

### **00:17:03**

  

**Renato Zannon:** Eh,

**Aurelio Saraiva:** Ser mais rápido esse processo, né?

**Renato Zannon:** muito repositório.

**Aurelio Saraiva:** Não é, né? deveria, não deveria ter que passar na todos os ressincronizar todos os repositórios, porque eu mudei uma conf.

**Renato Zannon:** É fácil sincronizar

**Rafael Leonardo:** Essencialmente

**Aurelio Saraiva:** É,

**Renato Zannon:** tudo.

**Aurelio Saraiva:** aí é melhor ter um é melhor ter um workflow do notícia lá que a hora que eu altero, eu desculpe.

**Renato Zannon:** É, se não tiver outro tópico, eu queria compartilhar uma ideia com vocês, algo que tem a ver com observabilidade que eu tava refletindo

**Rafael Leonardo:** Kom.

**Renato Zannon:** eh em parte por conta do trabalho que eu tava fazendo no plugin desde semana passada,

**Rafael Leonardo:** Já é.

**Renato Zannon:** mas também um pouco motivado sobre sempre o coal

**Rafael Leonardo:** Qual próxima? Yeah.

**Renato Zannon:** eh, mas também um pouco motivado sobre alguns comentários recentes que eu vi sobre retenção de logs de novo esse assunto e tal. Eh, e aí eu tava pensando primeiro, deixa eu mostrar que eu tô que eu tô que já tá implementado, que eu acho que vai ajudar. Já mostrei um pouco, o Rafa, mas eu acho que for ele ainda não viu. Eh, agora a gente tem instrumentação mais detalhada lá do plugin, né, do Credita JWT, eh, que traz um monte de visão de, não vou chamar de visão de negócio, mas uma visão mais detalhada do ponto de vista do de semântica do que o plugin tá

  
  

### **00:18:59**

  

**Renato Zannon:** executando, não só de performance. etc. Então, nada disso aqui é baseado com log, é tudo trace,

**Aurelio Saraiva:** Так.

**Renato Zannon:** tá? Eh, mas eu consigo ter uma visão aqui melhor eh de tudo que o plugin executa, motivos de rejeição e e um monte de metadados da requisição, tá? Então, vou pegar um exemplo aleatório aqui. Beleza. Tô com aqui a execução do plugin aparece no trace agora. Eh, a gente tem uma visão eh da regra que deu mat no dentro. do IP de origem, eh, enfim, detalhes, tipo request, etc. current principal, initial principle, eh serviço do Cong, se a request foi permitida ou não, detalhe do secu context, enfim, uma parte de informação, tá detalhe do do token que enviou e a gente consegue montar esses dashboards graças a isso. Eh, mas a maior, a parte mais interessante disso daqui não foi algo que eu consegui colocar no dashboard, por mais que eu tenha tentado, que é você conseguir fazer mix e match dessas eh desses atributos como uma forma de explorar o tráfego. Então, vou mostrar um exemplo aqui, pegar o tráfego live. Aí, por exemplo, eu vou pegar essa de pausar aqui, senão meu bra vai ficar travando.

  
  

### **00:21:02**

  

**Renato Zannon:** sai. Beleza. Eh, então, por exemplo, digamos que eu quero ver, vou pegar os serviços aqui, o core aqui. Um ótimo exemplo. Eu quero saber tudo que o core chama, tá? Que que eu consigo fazer? Que eu consigo pegar esse, aliás, fica até mais fácil pelos esqueminas que eu coloquei pinado aqui. Eu consigo vir aqui colocar com user type client. Eu consigo colocar que aqui tem que ser por, aí eu consigo, sei lá, ver se o cor tá sendo bloqueado em aula nos últimos 15 minutos não. Eu consigo ver os serviços que ele acessou, eu consigo agrupar por PS Grup aqui. Consigo, sei lá, todas as requests de core feitos para persons e consigo, sei lá, consigo pilotar o tempo que esses spansãs levam na mente, sei lá, qualquer qualquer coisa assim. Ver se asquests que o core faz para persona, versus alim API, per, sei lá, qualquer coisa. Onde que eu tô querendo chegar? Eh, se a gente tem isso aqui instrumentado, a gente tem uma possibilidade muito maior de ter visibilidade do tráfego de um jeito que logs não dá, certo? Em parte, porque isso aqui, cara, isso aqui a gente não gastou nada adicional, tá?

  
  

### **00:23:20**

  

**Renato Zannon:** Eh, porque isso aqui tá 100% no na nossa cota de APM Spans. Isso que eu tô falando do serviço, literalmente o serviço com mais volume da Creditas, que é o Acredit JWT. Eh, eu consigo gerar métricas com base nisso daqui. Se é o spons matrics. Eh, eu tenho retenção total nos últimos minutos. Eh, eu o Data Dog automaticamente salva todos os casos, retém por 15 dias todos os casos que saem da média ou que tem erro no três, qualquer erro no três. É, e eu tenho uma visibilidade muito mais legal de exploração aqui, só que o valor disso daqui ele exponenciado se eu tenho mais serviços usando os mesmos atributos e instrumentado do mesmo jeito. Eh, isso aqui foi um caso só. Tudo bem? Um caso de alta visibilidade, mas um caso só. Eh, que eu tô bem pensado é como que a gente consegue incentivar a galera a procurar esse tipo de instrumentação, particularmente numa instrumentação mais padronizada. E aí eu tenho pensado um um repositório em que a gente salve convenções semânticas de nome de atributo, semântica do atributo, etc. Como que a gente consegue incentivar a galera a procurar mais isso do que ficar fazendo o serviço logar 10 linhas por requisição, ficar batendo em cota e ficar gerando dashboard com coisas que não são de fato informação estruturada.

  
  

### **00:24:46**

  

**Renato Zannon:** Como que a gente faz paraa galera entender que informação estruturada é a forma certa da gente conseguir eh ter observabilidade?

**Aurelio Saraiva:** Ô, eh, eu acho que parte disso aí, né, cara, isso resolve uma parte do problema que a gente endereçou na época que a gente fez o o backox, né, que é conseguir rastrear de forma fácil, né, também, né, eh, tudo que o usuário construtor desde dentro do acredito, né, todos os servos, claro, nem todos os serviços aqui vão propagar corretamente o usuário, né, mas isso que eu resolveria uma boa parte aí debilidade para auditoria, né? Em vez de ter que consultar todo loja, né? O clip inteiro ali também,

**Renato Zannon:** É,

**Aurelio Saraiva:** né?

**Renato Zannon:** eu acho que uma importante é que isso aqui passa por sempre. Eh, então ele não vai ter 100% do tráfego aqui.

**Aurelio Saraiva:** Não.

**Renato Zannon:** Então,

**Aurelio Saraiva:** Ah,

**Renato Zannon:** falando especificamente de auditoris,

**Aurelio Saraiva:** tá.

**Renato Zannon:** é,

**Aurelio Saraiva:** Não vai ter.

**Renato Zannon:** falando especificamente de auditoria e segurança, acho que não é a melhor solução. Por mais que eu tô com uma ideia aqui no fundo da cabeça,

  
  

### **00:25:52**

  

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** que é talvez a gente pegar esse aqui e fazer um arquivamento em alguns casos que faça sentido também, mas aí depende de mudança de infraestrutura, tá? Não é tão trivial. e o Data Dog não daria pra gente, a gente teria que construir usando Open Element Collector.

**Aurelio Saraiva:** Да.

**Renato Zannon:** Eh, mas acho que log é a exceção, mas cara, observabilidade do que está acontecendo, se algo mudou, fiz uma release e e tá tudo certo, cara, a gente não deveria depender de log para isso,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** sabe?

**Aurelio Saraiva:** Ah, concordo.

**Renato Zannon:** E eu tenho tentando, ligando naquele ponto lá da que a Nalu comentou e tal,

**Aurelio Saraiva:** M.

**Renato Zannon:** num papo que a gente tava ontem, Rafa. Eh, você não tava que os times têm tido dificuldade e tal, que que aceleração do tempo de desenvolvimento com base em a tem talvez os times não tenham acompanhado 100% a solução na cabeça,

**Aurelio Saraiva:** Ah.

**Renato Zannon:** às vezes tem dificuldade. O time já não tinha eh a disciplina de ficar acompanhando no Data Dog quando algo muda e agora menos ainda. Cara, eu acho que a gente tinha que pensar tá em talvez em fortes de o quão observável tá essa release que você tá levando pra frente, sabe?

  
  

### **00:27:07**

  

**Renato Zannon:** Como que eu descobro que isso aqui tá funcionando de fato. E isso daqui que eu mostrei foi 100% real, tá? Implementado. Eh, lógico, muito guidance, tudo pensando nos atributos, que que faz sentido, o que que não faz, mas a implementação em si foi trivial. Eu não escrevi uma linha de código. Eh, é o tipo de coisa formulinha. que antes era super caro de fazer porque era um monte de boiler plate, mas agora é é simples. Então, cara, acho que tem isso porque o plugin ainda é todo esquisito, né? É muito mais complicado do que uma aplicação. Eh, então eu acho que é o tipo de coisa que o custo é muito baixo de fazer, o resultado é bom, só que a gente talvez não tá conseguindo fazer esse link com as pessoas. Acho que o a guilda de observabilidade é uma das respostas, mas eu tô pensando se a gente deveria ir pro linha de requisito mesmo ou sei lá, exemplos que seja pra galera conseguir enxergar esse caminho alternativo, porque essa coisa de ficar lotando com cota de log tá dando saco já.

**Aurelio Saraiva:** Eh, o, é, eu não sei. Eh, talvez você tá me escutando?

  
  

### **00:28:26**

  

**Aurelio Saraiva:** Ah, tá, cara.

**Renato Zannon:** Sì.

**Aurelio Saraiva:** Internet tá uma bosta aqui. Sofia mexeu no roteador e eu tô só com a rede Wi-Fi 5G, quando na verdade eu deveria tá com 2.4, que é infinitamente mais superior, não sei porquê.

**Rafael Leonardo:** Tá, possivelmente você não tá perto do roteador.

**Aurelio Saraiva:** Eh,

**Rafael Leonardo:** Essa é a única justificativa para 2.4

**Aurelio Saraiva:** cara, não sei por tá eh deveria ser melhor, mas eh eu tô a menos de 10 m, tá? Do roteador. Ele tá uma bosta.

**Renato Zannon:** Ja.

**Aurelio Saraiva:** Aí a outra melhor.

**Rafael Leonardo:** Tem par.

**Renato Zannon:** É,

**Aurelio Saraiva:** Tem tem parede e tem umidade,

**Renato Zannon:** então é isso. Pode ser.

**Aurelio Saraiva:** né? Eh, o que eu ia comentar é que eh OK, né? A gente eu acho que a gente tem que criar mais eh ferramentas de implementação, né? E NC, talvez com exemplo e tudo mais, né? Mas eu acho que eh criar um mecanismo que a gente consiga de certa forma instumentar e avise o deve ou avise que tem anomalia, sabe?

  
  

### **00:29:39**

  

**Aurelio Saraiva:** Eh, eu acho que cada vez menos a gente vai olhar, cada vez menos a gente vai olhar pro datado doc para qualquer coisa, para qualquer deploy, sabe? A gente só vai olhar pro datadock quando realmente alguma coisa precisar de investigação, né? Eh, eu acho que a gente tende a olhar mesmo os acompanhamentos deploy, claro, querendo os deploy um pouco mais crítico, mas cada vez menos, né? Então é isso que eu tô com dificuldade, porque não é que a gente consegue resolver faticamente, né? Porque com a gente só vai acelerar isso,

**Renato Zannon:** Sim.

**Aurelio Saraiva:** né?

**Renato Zannon:** É, o ponto, só acho que reagindo bem rápido antes de passar a palavra, eh, é que o deu problema às vezes não é tá dando erro 500, porque se tá dando erro 500 é algo que tem as dores de cabeça de rateamento de alerta,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** enfim, tem toda uma questão aí que a gente tem que resolver. Eh, mas assim, eu não acho que os times hoje acham que tá dando zero erro e aí falta só Foundation avisar para eles tá dando erro, sabe? Eu acho que tem uma questão de cultura de não se ter do projeto como tá em produção primeiro.

  
  

### **00:30:47**

  

**Aurelio Saraiva:** Угу.

**Renato Zannon:** Eh, e tem também o o definição do que é dar erro, sabe? a maior parte dos casos de BOPE que a gente vê não é porque tá estourando R500, é porque tem algo a nível de negócio que não tá fazendo sentido. E aí a gente tem que ter uma instrumentação na aplicação, explicando isso, criando um eh uma instrumentação lá para que a gente possa criar uma métrica e criar um alerta de cima e acompanhar isso. Só que isso tem que ser criado antes do problema d'Á, né?

**Aurelio Saraiva:** Então eu acho que é nesse ponto que a gente deveria est eh focando mais, né, essas duas instrumentações aí de de negócio, né? Porque erro a gente eh o alerta consegue pegar, né? Mas erro de negócio, como por exemplo, é, tem coisa que não vai pegar, por exemplo, que a situação do contrato ali do contrato com cláusula errada, eu não ia pegar, mas eh eu deveria saber se eu tô convertendo link na esteira ou não, né? Eh, porque simplesmente a aplicação foi desligada, só que quem coleta médica que foi eh que foi convertido foi uma aplicação que tá de perto, às vezes tá funcionando bem, só uma aplicação quebrou.

  
  

### **00:32:02**

  

**Renato Zannon:** É, eu vou pegar um exemplo que parece que tem pelo menos uma vez por semana, que é política tal tá rejeitando mais do que deveria, que surge como BOP. Eh, esse é o tipo de coisa. Por que que poderia estar instrumentando no no data Dog e ter uma visibilidade lá, por exemplo? Eh, ou sei lá, essa essa questão de conversão, às vezes a gente à vezes, como envolve muitos sistemas, a gente tem que investir mais em instrumentação, mas também é possível a gente ter uma visão ponta a ponta de conversão. É, é complexo criar um trech de específico porque, sei lá, você vai falar de madrugada, enfim. Mas cara, tem alternativas aqui. Eu eu acho que a gente discute pouco esse nível de métrica de saúde eh nas aplicações, sabe? Quando a gente fala de instrumentação, a galera vai muito para uma questão de taxa de

**Aurelio Saraiva:** Uhum.

**Renato Zannon:** erro.

**Aurelio Saraiva:** Eh, rapidinho, já rápido, já passo já. Eh, você que esse ponto ali de conversão baixa das políticas, né? tá conversando, cara. Isso aí tem médica que é no datadog de de tudo, tá? Só que eh o time de decision eh que é responsável por isso, eles têm as mé, mas eles não acompanham, né?

  
  

### **00:33:09**

  

**Aurelio Saraiva:** Deveria estar acompanhando a aquela política, né? Eh, deveria ser o time, né? Só que também não existe um handover do tipo queramos a política, eh, agora o time X é responsável em acompanhar as mestres, né? Coisas assim. Teoricamente tem, mas ninguém olha para isso, a não ser que dá problema. Á,

**Rafael Leonardo:** Eh, putz, eu ia falar sobre uma outra parte do programa, eh, que é sobre como é que a gente, eh, uma vez tendo tendo definições e guidances de que tipo de recurso eu uso para quê e referências positivas, que, enfim, acho que é um dos pontos que eu já não trouxe que um repositório de referência ou de padrões especificamente servira perfeitamente. Mas uma vez tendo isso, eh, putz, eu tava eu tava, eh, a primeira coisa que eu lembrei, Zanon, foi da conversa que a gente teve sobre scorecarding, eh, e aí eventualmente de forma arbitrária, eh, definir parâmetros para que eu te dê uma nota em relação à observabilidade, eh, e vincular, eh, eh o atingimento de um score específico e com autorização para subir uma nova aplicação dentro do PRR e com e com e com liberação de deploy no Cai, tipo, putz, você tá eventual seu seu trold de scorecard do scorecard de observabilidade tá caindo mais do que X%.

  
  

### **00:34:55**

  

**Rafael Leonardo:** É, deu zica no bagulho. Tá caindo mais do que x% nessa per aqui. Não vai entrar. eh, enfim, corrige. Tipo, você tá adicionando end point novo, cara, não tá instrumentando com com spam e muito menos com os atributos que você deveria estar instrumentando. Então, eh, não dá entrar. Eh, acho que sobre a sua pergunta do beleza, no dia dois, depois que esses padrões nascerem, como é que eventualmente a gente dá visibilidade? E essa me parece uma alternativa interessante, porque isso também serve de insumo pro harness CMD. Acho que putz, alterar pipeline de desenvolvimento agêntica para que eh um agente especialista em observabilidade usando esse guia como insumo ajude na instrumentação. Acho que enfim responde exatamente o ponto. Não responde o ponto, né? Ah, certinho, mano. Tá pronto do bagulho. automatiza o esforço que você teve de implementação que foi baixo.

**Aurelio Saraiva:** Eh, comentar sobre ponto do instrumentação, né? Cara, tem uma tarefa que eu tô tá numa backlog aqui para fazer uma um test de análise, tá? E é, cara, usando o openem, tá? Eh, eu consigo jogar a saída do Open Telemeter para um arquivo texto, tá?

  
  

### **00:36:26**

  

**Aurelio Saraiva:** que é um formato padronizado ali, né, de de Méter, né, eh, que tecnicamente eu conseguiria experimentar, fazer com que a IA, com alguns guaji, algumas obrigações consiga instrumentar a aplicação e ver a saída de do Open Telemetry para garantir que todas as regras de negócio estão de certa forma evento. Claro, não vai garantir que os os alertas os das bord esteja criado, né? Mas eh eu consigo fazer com que a crie as instrumentações de negócio necessitário na aplicação e consiga validar a saída disso aí, né? Eh, durante o desenvolvimento ainda, né? Dá para fazer isso aí. Eu fiz uns testes muito m eh, por cima, né? Mas tá aqui para dar uma explorada ainda de como é que a gente consegue validar a qualidade das chegar em produção.

**Renato Zannon:** Pô, é, eu fiz algo parecido local quando eu tava fazendo essa parada do plugin,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** que foi eu subi um jaer via DOP, eh, e ele aponta, o próprio agente aponta o openem pro Jaeger local e faz queres em cima do Jaeger. Já fiz os comprometers também e funciona bem. Então acho que o o bom do openetro é isso, né?

  
  

### **00:37:45**

  

**Renato Zannon:** Você não depende do dator. Eh, então, eh, acho que o caso do arquivo pode funcionar bem também, é, tem que ter a dúvida com relação à gen de contextos, só se não poliria do agente,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** mas acho que é a questão de testar. Eh, tem várias formas de fazer isso, tá? E minha experiência com a gente foi boa até agora na implementação. Só que o ponto é, não te previne de pensar nas coisas que fazem sentido. Porque assim, você fala: "Olha, pensa nos atributos, daí". Ele coloca um monte de coisa,

**Aurelio Saraiva:** Угу.

**Renato Zannon:** nada a ver. Eh, porque ele tá tentando derivar a regra de negócio com base no código, eh, que assim, ele vai olhar paraas coisas que são mais facilmente instrumentáveis, não necessariamente o que faz sentido pro objetivo daquela aplicação. Então, eh, eu acho que acelerar a implementação, sim, mas fazer com que seja algo que o time não precise pensar, eu acho que não. E eu acho que o time ainda tem que dar o input do que que a gente quer medir, o que que é importante para aquela aplicação. M.

**Aurelio Saraiva:** É, então, mas eh eu não digo nem só de de de 13, tá?

  
  

### **00:38:57**

  

**Aurelio Saraiva:** C em diamétricas customizadas em alguns cenários também, tá? E que isso esteja mapeado, por exemplo, na no retinamento. Então, na etapa anterior, se não mandar para ir ah, né, eu tenho os requisitos, né, eu tenho checklist, cérios de ar e eu tenho também uma eu posso ter uma sessão ali que é que médicas de negócio eu quero acompanhar, eu quero saber se todo mundo converteu nessa pista, por exemplo, né? E aí sim, aí eu eu passo a a instrumentação pro pro agente executar que eu quero aquele tipo de acompanhamento, não que ele vai, por si só, né, ele vai eh ele vai criar médica e adivinhar o que que seria melhor para você, né? Mas eu acho que é realmente tem que estar numa etapa anterior, né? Mas se eu consigo criar essas instrumentações, essa orientação e dar opção pro agente conseguir inclusive validar a saída, né? Eh, isso já garante que os PR já saiam corretamente.

**Renato Zannon:** Eu Eu eu acho que esse pode ser o caminho, sim. Eh,

**Aurelio Saraiva:** Угуm.

**Renato Zannon:** a gente só tem que fazer algum jeito disso entrar com uma com uma discussão do time, sabe?

  
  

### **00:40:02**

  

**Renato Zannon:** Eh, e outra coisa é pós incidente, a gente tem que saber como que a gente conseguiria ter medido a incidência da a o acontecimento daquele incidente antes dele acontecer, né? Eh, então é eh poderia ter sido um poderia ser um item de postmem também, né? Tipo, porque é ali que você vá, eh, é no, no momento que você problema acontece que você percebe algo que você deveria ter medido e você não

**Aurelio Saraiva:** Sì.

**Renato Zannon:** tava.

**Aurelio Saraiva:** K.

**Rafael Leonardo:** Curioso você ter falado em pósmem. Eh, tem um link para dois links para ver com vocês. Eh, a gente tem uma sync que tá rolando entre os times de observabilidade e o time de operações com a galera que é responsável por gestão de incidentes. E daí, putz, a primeira coisa que que eh que a galera chegou à conclusão de que a gente tem disparidade, enfim, a gente vai precisar revisitar e tal, eh, a matriz de severidade de incidentes, porque hoje, p\*\*\*\*, tudo é P2 essencialmente. Eh, algumas coisas acabam transbordando para P1, mas eh, putz, é meio pelo feeling do analista que tá que tá tratando, priorizando o rolê. São incidentes P2 e ou maior, eh, que a gente pede em pósming, a gente não pede portem pósmingem para tudo.

  
  

### **00:41:35**

  

**Rafael Leonardo:** Eh, o grande ponto é, p\*\*\*\*, a tudo que é aberto,

**Aurelio Saraiva:** Ja.

**Rafael Leonardo:** brother. Eh, eles essencialmente tão tão material depois tá acessível para todo mundo que acredita, mas essencialmente eles estão vendo, revendo a classificação para que ela fique alinhada ao que tá no datadog, que pra gente é familiar. E putz, um P3. TR, que vai ser o novo P3 e P4, que são, por definição, os dois baldes padrões, eh, são moderado. Eh, então, eventualmente quem tá vendo o rolê não vai falar: "Não, pera, isso daí é muito crítico, aumenta aí porque, enfim, x e putz, tem um tem uma categoria a mais aqui que, pô, a galera bateu o pé para colocar e tudo bem. eh, que é um incidente catastrófico, tipo, todos os data center da WS estão fora do ar ao mesmo tempo, assim, como é que eu classifico isso? Tá bom, a gente espera que você nunca classifique, mas beleza. Eh, tem alguns pontos aqui, eles só vão continuar pedindo incidente porque é P2 ou mais eh moderado, a gente incidente parar de pedir pósm porque é P2 ou mais. Eh, e bom, isso é uma proposta, né?

  
  

### **00:42:52**

  

**Rafael Leonardo:** A gente ainda vai levar para para Fá, enfim, para vocês e tal. Mas então, isso é um spoiler, vocês surpresa. Mas o que eu queria mostrar, na verdade, que eh é a origem disso tudo, foi o seguinte racional, tipo, a gente teve 162 incidentes resolvidos nos últimos 90 dias. desse 192. Eh, pô, a gente vê o lance da Não, aqui é aqui não é distribuição, aqui é outra coisa. Eh, aqui é distribuição. A gente vê o lance da distribuição, pouca coisa entrando como P3, a grande maioria como como moderado ou maior, 124, ou seja, eu espero 124 pósmtins, certo? Boa. Eh, do a gente teve 82 pósmortens publicados do 124 que eram elegíveis. Eh, então tem um drop considerável. Dos 82 que foram publicados, todos deveriam ter um item de ação eh como eh uma simples instrumentação para que a gente detectasse um incidente mais cedo, certo? Eh, a gente teve 14 itens de ação no total. Eh, tem alguns pós-mortens que tem mais de um e dos 14, dos 126 incidentes no total, a gente teve seis concluídos dentro do período.

  
  

### **00:44:15**

  

**Rafael Leonardo:** Eh, cara, isso tá completamente descolado da realidade de observabilidade. A gente tá tentando juntar as duas coisas aqui com um monte de super bond de durax.

**Renato Zannon:** Так.

**Rafael Leonardo:** Eu

**Aurelio Saraiva:** Nem sei o que dizer. Tá bem ruim

**Rafael Leonardo:** acho não,

**Aurelio Saraiva:** aí.

**Rafael Leonardo:** enfim, importante porque a gente tem uma foto bem precisa do que tá acontecendo agora e a hipótese é que tá a a hipótese inicial é que tava descolado e que aproximar os times de observabilidade eh que tá mais próximo da engenharia, eh, do time de operações, que é quem controla isso, e ajuda a gente a mover o ponteiro. É, p\*\*\*\*, a gente conseguiu ver o ponteiro embaixo. agora é ver ele movendo. E acho que o primeiro passo para isso, que era eh o lance de rever e refletir sobre o processo atual,

**Renato Zannon:** Угуm.

**Rafael Leonardo:** ele tá quase terminando. Então, eh, p\*\*\*\*, tem algumas mudanças interessantes para para nascerem daqui. A primeira delas é, não faz sentido a gente pedir pósmingem para tudo e item de ação para tudo como a gente tá pedindo. Eh, p\*\*\*\*, no máximo para eh aplicações que tenham incidente, um volume alto de incidentes que não demandam a criação de um pósmorting.

  
  

### **00:45:31**

  

**Rafael Leonardo:** Esse era um dos critérios, porque, p\*\*\*\*, você sempre tem incidente P3, eh, mas você tem um incidente por semana, um incidente e n incidentes por semana. Tem alguma coisa que você tem que ver aí. Vamos. Eh, você tem que criar um item de ação. Boa.

**Aurelio Saraiva:** Mais uma, mas daí é uma dúvida.

**Rafael Leonardo:** Eh,

**Aurelio Saraiva:** Ó, eh, a gente tem alguma forma de classificar aí os pósmos, né? Eh, as aplicações que foram resolvidas pra gente determinar,

**Rafael Leonardo:** não tinha,

**Aurelio Saraiva:** por exemplo, qual que é o tier dela,

**Rafael Leonardo:** não tinha.

**Aurelio Saraiva:** tá? Não tinha, né? Mas agora a gente,

**Rafael Leonardo:** Alô.

**Aurelio Saraiva:** de certa forma a gente consegue,

**Rafael Leonardo:** No ajuste que os meninos estão segurando no formulário, a gente vai

**Aurelio Saraiva:** tá? Porque aí uma coisa que dá para fazer é cara,

**Rafael Leonardo:** colocar

**Aurelio Saraiva:** talvez a aplicação que exer qualquer qualquer incidente deveria talvez ter um pósmica mais crítico, né? T23 talvez a gente flexibilize um pouco mais, né?

**Rafael Leonardo:** total. É, acho que ponto, eu não tinha eu não tinha correlacionado esses dois pontos.

  
  

### **00:46:38**

  

**Rafael Leonardo:** na próxima assim que a gente retoma esse ponto e tal,

**Aurelio Saraiva:** Угу.

**Rafael Leonardo:** mas acho que antes de eh da de seguir com o ajuste no fluxo geral para você e pro para vocês dois e enfim pro restante do time de liderança senior, vale vale esse double check. Mas anotado, então o spoiler foi bom. Eh, e aí, putz, cara, já adiantando algo que eh talvez seja o ponto mais polêmico do do reajuste, eh, bom, não é polêmico. A gente essencialmente só tá trazendo visibilidade para algo que todo mundo sabe o que acontece, mas tem uns tempos de tem uns SL definidos de tempo de engajamento inicial e tempo de resolução por tier de criticidade. Eh, cara, grande observação. o SLA só é contado dentro do horário comercial dias de semana. E é isso, se a gente tem alguma expectativa diferente disso, eh, enfim, no máximo best effort de lideranças técnicas mais seniors e tal, porque os times não fazem plantão. Daí o grande problema é só como é que roteia a descoberta disso, porque quem controla o bor de operações hoje é o bor do é o time de operações que não tem nenhuma dinâmica diferente disso. Yeah.

**Renato Zannon:** Tá rolando uma track paralela para voltar com sobreaviso, tá? Mas vai tempo, então acho que a gente

  
  

### **00:48:04**

  

**Rafael Leonardo:** Não, F. Eu acho que assim, o o grande ponto, não sabia que isso tava acontecendo, mas acho que o grande ponto era dar visibilidade para essa problemática. eh, e pelo menos deixar a gente comprado com a ideia de que, cara, tá tudo bem, assim, a gente compra o risco formalmente, eh, tá registrado em algum lugar e tal,

**Renato Zannon:** Mhm.

**Rafael Leonardo:** mas acho que, enfim, esse material todo que a gente tá acompanhando na CINC, eh, pode acabar virando material em sumo, na verdade, para para essa discussão. A próxima, na próxima não, já vou me adiantar com Armando aqui, com Andy. Eh, como como é que tá a distribuição desses caras em relação ao horário de início, quanto estão começando eh ou durando para além do horário comercial?

**Renato Zannon:** com esse volume de incidentes.

**Aurelio Saraiva:** Да,

**Renato Zannon:** ou perdão,

**Aurelio Saraiva:** Não pode falar

**Renato Zannon:** não,

**Aurelio Saraiva:** aí.

**Renato Zannon:** eu ia ia só fazer uma pergunta. Na verdade, eu eu vi muito por alto que você compartilhou ali, Rafa. é a questão da classificação, né, do da criticidade, que acho que é é importante, mas acho que a gente tem também ter um critério talvez mais claro sobre o que que é um incidente para não ser aquela coisa do esse é o jeito de conseguir a atenção do time de tecnologia para um bug que eu gostaria que fosse resolvido.

  
  

### **00:49:28**

  

**Renato Zannon:** Eh, porque eu eu suspeito sem base nenhuma,

**Aurelio Saraiva:** M.

**Renato Zannon:** só por o chute, de que esses 120 b aí eles devem ter algum percentual disso também. Aí talvez a gente tenha que ter uma definição mais linha na areia do tipo isso é um incidente, não sei se tô procurando pelo aqui, mas sei lá, um incidente de baixa criticidade versus um bug, sabe? que que como que a gente separa essas coisas também para não poluir muito essa nossa visão.

**Aurelio Saraiva:** É o, eu não sei se a gente tem aí Eh, também algumas categorias, mas eu também existe uma orientação, tá? E de qualquer problema de, por exemplo, quebrou o contrato de Dados, diz um BOP também, tá? E aí entra nessa questão, p\*\*\*, eh, tá dois times só, dois times utilizando lá. Aí virou um BOP por causa que quebrou uma tabela de provizção do do do RIP, tá? Porque o time foi lá renomeou uma uma coluna e se quebrou, sabe? Isso a orientação é qualquer coisa abre um golpear. Então com certeza deve ter esse tipo de situação aí que nem tudo deveria ser o BOP,

**Rafael Leonardo:** É assim, tem, tá?

  
  

### **00:50:47**

  

**Aurelio Saraiva:** né?

**Rafael Leonardo:** Eu eu lembro de ter visto alguns casos na listagem que eu lhe falei, enfim, isso é bug, bug. Acho que o grande lance é o volume, tipo,

**Aurelio Saraiva:** M.

**Rafael Leonardo:** me surpreenderia.

**Renato Zannon:** M.

**Rafael Leonardo:** Se eh se se esses casos representassem mais de 50%. Eh, p\*\*\*\*, ainda é um número alto, mas enfim, ainda assim 50 60 incidentes por mês é em 90 dias é bastante

**Renato Zannon:** Sim,

**Rafael Leonardo:** coisa.

**Renato Zannon:** concordo.

**Aurelio Saraiva:** Ô Rafa, uma uma outra oportidade eh a gente tá cadando com golpe a de segurança também, tipo não entra na classificação. de de BOP, né?

**Renato Zannon:** Não.

**Rafael Leonardo:** Não tem um tem uma classificação,

**Aurelio Saraiva:** Ah, tá.

**Rafael Leonardo:** tem tem o BOP de eh que é um outro board,

**Aurelio Saraiva:** Não,

**Rafael Leonardo:** é um outro contexto e tal por conta de de sigilo. Bom,

**Renato Zannon:** É,

**Rafael Leonardo:** essencialmente sigilo,

**Renato Zannon:** quando a gente fala de BOP,

**Rafael Leonardo:** né?

**Renato Zannon:** a gente tá falando de eh é similo e eh evitar pânico, né, que você pode colocar dentro de sigilo também, dependendo no caso.

  
  

### **00:52:02**

  

**Aurelio Saraiva:** Eh,

**Renato Zannon:** Eh,

**Aurelio Saraiva:** como que é? Eh, material ativado por 100 anos, né? Segredo de estado.

**Renato Zannon:** isso, isso, isso, isso. Isso, tipo, carteiras de vacinação que são extremamente críticas. Eh, cara, eu tava com na ponta da língua. Esquece. Felipe agora o que eu ia falar.

**Rafael Leonardo:** Foi mal. Foi

**Renato Zannon:** Não, tranquilo.

**Rafael Leonardo:** mal.

**Renato Zannon:** Ва

**Rafael Leonardo:** Eh, bom, então vocês têm um spoiler. A gente tava falando sobre sobre observabilidade cambe. Eh, já anotei umas paradinhas aqui para ajustar antes do da versão final dois, eh, fim. Esse é o último. PPT. Eh, e aí a gente só não estressou, talvez, enfim, a gente só não teve um fechamento pro pro pra questão de guidance em relação aos times sobre que tipo de sinal eu deveria estar escolhendo e eh o quão opinionated a gente, bom, de certa forma opinionated a gente vai eh em relação a sinais mandatórios que deveriam estar que deveriam estar acontecendo e tal.

**Renato Zannon:** Eu

**Rafael Leonardo:** Eh, como o próximo papo é daqui a 15 dias, talvez valha um follow-up dedicado para isso.

  
  

### **00:53:34**

  

**Rafael Leonardo:** inclusive com o time de observabilidade

**Renato Zannon:** eu eu gosto, cara. Eh,

**Rafael Leonardo:** participando.

**Renato Zannon:** eu por um lado acho que a gente precisa de um guidance, talvez enforcement. pro outro. Sei que sempre foi hoje em dia mais ainda fácil de você eh engambelar qualquer coisa só porque tão te exigindo. Então,

**Rafael Leonardo:** Так.

**Renato Zannon:** eu eu não sei se é melhor não ter uma métrica ou ter uma métrica que não faz sentido, por exemplo, que seja 100% alucinada. Eh, tem que colocar um requisito lá de de eh você tem que provar que você pensou nisso. Eh, anexa aqui a transcrição da reunião em que vocês discutiram essa métrica, que a gente vai avaliar.

**Rafael Leonardo:** Tá. Não, não.

**Renato Zannon:** Mas falando de de opinião, mais do que guidance já fechado, eh, principalmente tendo em vista que no data Dog você consegue gerar métrica com base no spam, eh, eu iria para spam muito mais fortemente, porque você consegue dar visibilidade dentro do trace das informações e fazer buscas de traces com base na nos atributos. Isso aí faz uma diferença do caramba.

**Aurelio Saraiva:** Hoje de autenticação a gente já colocou no plugin do alvo lá, né? Então ele já tá interindo

  
  

### **00:55:04**

  

**Rafael Leonardo:** Aí, meu truta, tá feito.

**Renato Zannon:** Boa. Inclusive eu usei os mesmos nombres de de atributo.

**Aurelio Saraiva:** automaticamente.

**Renato Zannon:** Então, se você procura só pelo atributo, você acha tanto o spam do credita JWT quanto da

**Aurelio Saraiva:** Uhum. Tá legal.

**Renato Zannon:** libação.

**Aurelio Saraiva:** Eh, eu acho que dá para devolver a gente criar alguma coisa também para para node também e tentar paramizar is também para injetar automaticamente.

**Renato Zannon:** Boa.

**Aurelio Saraiva:** Cara,

**Renato Zannon:** De todo jeito, mesmo as aplicações node hoje já estão aparecendo ali por conta do plugin,

**Aurelio Saraiva:** nunca.

**Renato Zannon:** tá? Eh, se se a aplicação faz o do plugin, ela já tá com com trace anotado por causa disso.

**Aurelio Saraiva:** Mas daí, mas todo três e todas estão abaixo dela também. Só fazer aplicação.

**Renato Zannon:** É,

**Aurelio Saraiva:** Não.

**Renato Zannon:** não aparece num spam do plugin.

**Aurelio Saraiva:** Ah,

**Renato Zannon:** Aí se é você consegue procurar pelo plugin,

**Aurelio Saraiva:** tá.

**Renato Zannon:** só que aí se você abre o spam do plugin, você vê o trace inteiro.

**Aurelio Saraiva:** Tá. Beleza.

  
  

### **00:56:05**

  

**Renato Zannon:** Então, até meio que diminuir a necessidade.

**Aurelio Saraiva:** Um pouquinho mais trabalho.

**Renato Zannon:** É, diminuir um pouco a necessidade disso, mas eu vou dar um exemplo, tá? Do quando eu comentei de ter padrões, que que eu tava em mente, cara? Se ela tem um repositório em que a gente pode ser um repositório de constantes, só o arquivos Jason que seja, eh, com os nomes de atributos canônicos da Acredita. E aí vou dar um exemplo. Person ID, sempre que você tiver uma operação de negócio que envolve uma person, você tem que adotar com esse atributo com ID da person. E aí quero fazer um trouble shooting. O Aurel tá falando que não com que sei lá, deu bug na interface. Cara, eu consigo procurar pelo account ID do Aurélio,

**Aurelio Saraiva:** M.

**Renato Zannon:** ver todas as requisições que surgiram dele e também ver tudo que aconteceu no background sobre o Aurélio, se eu procurar pelo person, independente da aplicação que tá envolvida.

**Aurelio Saraiva:** Угу.

**Renato Zannon:** Tak. Eu acho que isso toca muito no que a galera quer com logs, só que de um jeito de informação estruturada. E aí o legal do spam é que você, beleza, tem a eh tem a questão da retenção e tal, né, que por por default é a gente pega só 1% dos spans são rendidos por mais de por

  
  

### **00:57:09**

  

**Aurelio Saraiva:** Угуm.

**Renato Zannon:** até 14 dias. Só que o datadog automaticamente retém qualquer spam que tenha erro ou qualquer spam que a o tempo de execução saiu da média e a gente consegue colocar nossos próprios critérios de retenção lá também. Por exemplo, no caso do plugin, eu coloquei um critério de retenção que qualquer request que seja respondida com 401, 403, a gente mantém a retenção também. Então a gente consegue, sei lá, colocar, por exemplo, qualquer caso que tenha sido eh empréstimo aprovado com valor maior que tal, a gente vai manter estce, sabe? Eh, dá para fazer isso e aí você não tem visibilidade de uma aplicação só,

**Aurelio Saraiva:** Legal.

**Renato Zannon:** você tem do trace inteiro.

**Aurelio Saraiva:** Tá. O,

**Renato Zannon:** M.

**Aurelio Saraiva:** a gente tá fazendo alguma, um parecer com isso aí. eh para constante canônica, né, eh de negócio, tá, no toqu kit, tá? Eh, por exemplo, nomenclatura de producte, operation type, eh, e várias outras propriedades, a gente tá colocando, por exemplo, no tok kit, né, para que todas as aplicações usam mesma nomenclatura porque a gente acaba tendo a mesma situação, sabe?

  
  

### **00:58:25**

  

**Aurelio Saraiva:** um produto chama de uma nomenclatura, outro chama Jler. E quando eu quero cruzar todas as informações em vários serviços, cada um tem um padrão diferente, né? A gente tava numa pegada parecida com isso aí, né? É assim, então não é muito diferente do que eh já vem sendo discutido ali, né?

**Renato Zannon:** É, e se o o única, eu só não faria dentro do tool kit, porque a ideia é ser multilinguagem,

**Aurelio Saraiva:** Isso.

**Renato Zannon:** né?

**Aurelio Saraiva:** Sim.

**Renato Zannon:** Eh, mas eu tá até eu tô até para explorar esse cara aqui, ó, que é uma uma tool do próprio openemeter para manter esse tipo de coisa. E aí você,

**Rafael Leonardo:** Caraca,

**Renato Zannon:** cara, você consegue ir, cara,

**Rafael Leonardo:** f\*\*\*.

**Renato Zannon:** nível de nível de compatibilidade do tipo, p\*\*\*, esse atributo aqui ele tem status development ou tá? Status stable. E aí você consegue gerar código eh com base nas definições

**Rafael Leonardo:** c\*\*\*\*\*\*, cara.

**Renato Zannon:** semânticas.

**Rafael Leonardo:** Isso daqui é um, isso daqui é um esquema registre de atributo de spam.

**Renato Zannon:** Exatamente isso.

**Rafael Leonardo:** Que f\*\*\*, né?

**Renato Zannon:** E aí sendo openet dá para usar o mesmo padrão para para log também, né?

  
  

### **00:59:35**

  

**Renato Zannon:** Para log métrica, enfim, tendo tendo aquela aquele cuidadinho com a cardinalidade sempre. Mas eu tô para explorar. Eu só vi sobre isso, inclusive li na no livro Rafa sobre isso. É, mas eu tô eu tô para explorar isso ainda.

**Rafael Leonardo:** Boa, cara. Eu tô, p\*\*\*\*, uma m\*\*\*\*. Eu tô com três livros ao mesmo tempo, cara. Eh, caiu um pouco o trop, mas tudo Tudo bem?

**Renato Zannon:** O o o truput de se mantémia é que é o wi alto aí é complicado,

**Rafael Leonardo:** É isso, é isso, é isso,

**Renato Zannon:** tá?

**Rafael Leonardo:** é isso.

**Aurelio Saraiva:** Что?

**Rafael Leonardo:** Boa. Eu vou precisar sair, mas a gente tem um followup na segunda à noite. À noite não, à tarde. À noite não, pelo amor de Deus, gente. Aí é f\*\*\*. Eh, final do dia eu vi que vocês podiam, o restante da galera também, então já coloquei geral. Se quiserem adicionar mais gente,

**Renato Zannon:** Demorou.

**Rafael Leonardo:** é isso.

**Renato Zannon:** Show. Vou tentar meirar melhor sobre essa estratégia aqui e ver se eu faço uma poquezinha até

**Rafael Leonardo:** Vai boa.

**Renato Zannon:** lá.

**Rafael Leonardo:** Eh, cara, aproveita seus token do final de semana e deixa deixa o Feb trampando.

**Renato Zannon:** É

**Rafael Leonardo:** Sai sexta e deixa o PC

**Renato Zannon:** isso.

**Rafael Leonardo:** ligado. Valeu,

**Aurelio Saraiva:** Alô, gente.

**Renato Zannon:** Valeu,

**Aurelio Saraiva:** M.

  
  

### **A transcrição foi encerrada após 01:00:57**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 mai. 11, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MTFUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?usp=drive_web&tab=t.qsx7eqta8f0d) 

  
  

### Resumo

Revisão de incidentes críticos, melhoria da observabilidade, e priorização estratégica da migração para monorrepo.  
  
**Diagnóstico de incidentes operacionais**  
A equipe identificou falhas de monitoramento e lentidão na resposta a incidentes críticos, decidindo revisar alarmes para reduzir falsos positivos.  
  
**Otimização técnica e observabilidade**  
Decidiram priorizar melhorias na observabilidade do sistema document e implementar automação nas coleções do Postman para garantir integridade.  
  
**Planejamento de migração futura**  
Definiram a estratégia de migração do micro front end para o monorrepo, estimando 2 semanas e meia para a entrega inicial da biometria.

  
  

### Próximas etapas

  - \[O grupo\] Revisar Document: Dar maior atenção e rever escalabilidade, resiliência do Document.
  - \[Gustavo Akira Uekita\] Teste Back-end: Conversar com Gui para verificar back test próprio da base de teste de renda.
  - \[Thiago Lobo Da Silva\] Tarefa UNICO: Incluir tarefa UNICO na lista para completar processo stage.
  - \[Thiago Lobo Da Silva\] Conferir Arimo: Conferir Arimo e abrir thread com grupo sobre UNICO, se necessário.
  - \[O grupo\] Revisar Monitores: Revisar monitores Trust para melhorar tempo de resposta. Remover alertas de falso positivo.
  - \[Henrique Luiz Sousa\] Ping Ronaldo: Contatar Ronaldo para verificar redução prazo da TransUnion.
  - \[Henrique Luiz Sousa\] Concluir Leitura: Concluir leitura pendente de mensagens no Slack.

  
  

### Detalhes

  - **Discussão de Problemas Recorrentes e Observabilidade**: A equipe discutiu problemas recorrentes, notavelmente se o problema de sexta-feira estava relacionado ao SDK, embora Gustavo Akira Uekita tenha indicado que poderiam ser "n problemas" ([00:00:00](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.65nlpag50hg2)). Eles concordaram que as correções em andamento visam melhorar a observabilidade, diferenciando erros de internet de erros de servidor e enriquecendo os logs. A maioria dos erros está provavelmente concentrada no \*front end\*, já que os logs do servidor não mostram relação com os incidentes, exceto por raras indisponibilidades de \*document\* ([00:02:06](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.1ti774wdzmc)).
  - **\*\*Atenção à Escalabilidade e Resiliência do \*Document\*\*\***: Foi levantada a necessidade de maior atenção ao sistema \*document\*, que tem sido negligenciado devido a outros projetos. A escalabilidade do \*document\* não foi ajustada desde que a equipe assumiu a responsabilidade em outubro ou setembro, e questões de resiliência e escalabilidade precisam ser revistas ([00:03:14](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.rm9p32akilvn)). Embora a maioria dos problemas com \*document\* não seja crítica, a equipe de \*Business Units\* (BUs) já se acostumou a criar \*workarounds\*, o que é visto como um problema ([00:04:27](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.2so991edgyxd)).
  - **\*\*Questões de Integridade de Dados no \*Document\*\*\***: Foi notado que existe um problema onde o sistema \*document\* às vezes indica que um documento foi criado, mas isso não ocorreu. Além disso, Gustavo Akira Uekita mencionou que a equipe precisa garantir que um documento seja criado para a pessoa correta ou em um contexto específico. Thiago Lobo Da Silva comentou sobre o volume de trabalho do Aurélio em DC ([00:05:48](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.icf5lc68fc3g)).
  - **Atualizações de Luiz Morais sobre Tarefas Concluídas e em Andamento**: Luiz Morais concluiu várias tarefas, incluindo ajustes no \*endpoint\* de limpeza de \*cache\* de \*token\* de autenticação (2741) e configuração de \*code owners\* para \*widgets\* no monorrepo (2705). Eles também implementaram o \*management console plugin\* (MCP) do Data Dog (2742) e do Slack ([00:07:06](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.3pvi8dcro1ke)). Além disso, Luiz Morais finalizou a migração de variáveis de ambiente (2707) e a colocou em \*code review\*, e está trabalhando na configuração do roteamento do \*widget\* de biometria no modo \*application mono\* (2709) ([00:08:36](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.v8t1c2yifobb)).
  - **Desafios com Consumo de Tokens no Data Dog e Sugestão de Melhoria**: Luiz Morais relatou ter atingido o limite de \*tokens\* no Data Dog pela segunda vez ao usar o MCP, apesar da eficiência da estratégia de engenharia de contexto ([00:07:06](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.3pvi8dcro1ke)). Foi necessário encontrar abordagens para o Data Dog retornar consultas agrupadas, o que consome menos \*tokens\* ([00:08:36](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.v8t1c2yifobb)).
  - **\*\*Progresso de Gustavo Akira Uekita e o Refinamento de \*Spike\*\*\***: Gustavo Akira Uekita está aguardando a aprovação da equipe para finalizar o \*spike\* e planeja agendar um refinamento que deve durar no máximo 30 a 40 minutos ([00:09:49](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.tugba8t41bbg)). Para os testes de \*backtest\* de renda e residência, eles notaram que os documentos não têm CPF embutido e planejam conversar com o Gui para verificar se é possível realizar o \*backtest\* de forma independente, utilizando a API do fornecedor. A tarefa de filtrar a base \*layout\* do \*widget\* está em \*draft\*, aguardando verificações finais ([00:11:05](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.41zd4ruxy53j)).
  - **\*\*Atualizações de Thiago Lobo Da Silva e Proposta de Automação de \*Collections\*\*\***: Thiago Lobo Da Silva concluiu o orquestrador, que utiliza o trabalho prévio de biometria de Luiz Morais. Eles também estão trabalhando em tarefas relacionadas ao Postman para atualizar as \*collections\* de \*Trust\* e subir a documentação (MD) ([00:12:22](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.70u2izyoqmgh)). Luiz Morais sugeriu que, após a conclusão desta \*skill\*, a equipe crie uma rotina automatizada que compare as mudanças no contrato de \*Trust\* com as \*collections\* existentes e as atualize automaticamente ([00:13:26](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.pqwulpf2bkky)).
  - **Discussão sobre o Problema de Estágio da Único e Priorização**: Thiago Lobo Da Silva relatou um problema contínuo com a UNICO no ambiente de \*stage\*, onde o processo falha no final. Eles planejam verificar o \*Arimo\* e abrir uma \*thread\* com a equipe da UNICO, priorizando o \*spike\* de refinamento e as tarefas relacionadas à UNICO ([00:14:21](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.3pmpuzozk0l3)).
  - **Incidentes na Semana Passada e Preocupações com Monitoramento**: Gustavo Akira Uekita alertou sobre dois incidentes relacionados ao \*Trust\* na semana passada, um deles muito preocupante que deixou os serviços do Serasa (entre aspas) fora do ar por 2 horas e 20 minutos ([00:15:37](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.i4l41ub4ghhn)) ([00:17:58](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.gj9wtvoahb2q)). Eles enfatizaram a necessidade de prestar mais atenção aos monitores, já que nem sempre o time de \*Component\* está monitorando. Foi sugerido que a equipe inclua o time de \*Component\* na discussão sobre as evoluções de MCP e IA, já que eles usam o mesmo repositório ([00:15:37](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.i4l41ub4ghhn)) ([00:20:52](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.9e2700upgocz)).
  - **Causa e Consequências do Primeiro Incidente do Serasa**: O primeiro incidente ocorreu porque alguém da área de AM (Acesso e Gerenciamento) deletou o \*logon\* do Serasa em produção, que está diretamente ligado às credenciais da equipe, invalidando-as. Isso resultou em erros 403 do Serasa e na indisponibilidade de documentoscopia, biometria e todas as biometrias ([00:17:58](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.gj9wtvoahb2q)) ([00:19:58](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.osm37ggrkk3g)). A resiliência do \*Redis\* ajudou a salvar muitas biometrias inicialmente, mas o incidente foi de "escala total" ([00:18:51](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.r8v55wbt624l)).
  - **Discussão sobre o Tempo de Resposta e Monitores**: Luiz Morais e Gustavo Akira Uekita concordaram que o tempo de resposta ao incidente foi lento. Embora os monitores tenham alertado rapidamente (em cerca de 4 minutos de \*outage\*), o processo de comunicação e escalonamento para o pessoal de \*Components\* e o Serasa atrasou a resolução ([00:20:52](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.9e2700upgocz)). Henrique Luiz Sousa mencionou que o volume de falsos positivos nos monitores dificulta a atenção devida aos alarmes ([00:21:50](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.uor6i447ic74)). Foi sugerido que se melhore o tempo de resposta e se revise e remova alguns monitores ([00:22:47](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.kwj0wnqfaw0x)).
  - **\*\*Segundo Incidente e a Migração para \*IRIS\*\*\***: O segundo incidente envolveu problemas com biometria \*Vialink\* relacionados à entrega de mensagens via WhatsApp. Eles tiveram problemas com o Hermes fora do ar e falhas em eventos via Kafka ([00:22:47](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.kwj0wnqfaw0x)). Além disso, houve problemas de categorização, onde a equipe foi categorizada como \*marketing\* novamente, e o envio excessivo de mensagens sem resposta do cliente, o que pode levar ao bloqueio pela Meta. Por recomendação do time de \*Communication\*, a equipe precisa planejar a migração para \*IRIS\* no futuro, pois é considerado melhor e com menos problemas ([00:23:53](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.ss4h4mhq3w3c)).
  - **\*\*Problemas no \*Front End\* e o Caso Único/TransUnion\*\***: Um problema com requisições de \*capture\* em documentoscopia no \*front end\* foi identificado e deixado a cargo de Gabriel ([00:26:17](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.kwe7do622sab)). Quanto ao caso da UNICO, ele está bloqueado com a \*Decisioning/TransUnion\*. Foi descoberto que a \*TransUnion\* não estava capturando algumas chamadas, e o combinado é que eles resolvam em cerca de 10 dias ([00:27:23](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.gj5n17ymr1zh)).
  - **Estratégia de Migração de MFE para Monorrepo**: A equipe realizou o refinamento para a migração do \*MFE\* para o monorrepo, que será dividida em duas partes: biometria primeiro, depois documentoscopia ([00:28:27](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.q6cjif7s3e6n)). A estimativa é de duas semanas e meia para subir a biometria para produção ([00:29:22](https://docs.google.com/document/d/1ilayDRptw68b-zru2SGzOjx1mR0aZkJHTaNgaQ50b0k/edit?ouid=108913238464406425154#heading=h.ra14feleq3hy)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=oqjQT_8XFdiEWx1T8cw4DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 11 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Luiz Morais:** Bom dia, Thagão. Beleza?  
**Thiago Lobo Da Silva:** Bom dia, Luiz. Tudo bem?  
**Luiz Morais:** Tudo bem? Conseguindo me ouvir bem?  
**Thiago Lobo Da Silva:** Tô conseguindo ali normal, de  
**Luiz Morais:** Ah,  
**Thiago Lobo Da Silva:** boa.  
**Luiz Morais:** boa.  
**Thiago Lobo Da Silva:** Bom dia, Kira.  
**Gustavo Akira Uekita:** Beleza.  
**Thiago Lobo Da Silva:** Beleza,  
**Gustavo Akira Uekita:** Você está bom  
**Thiago Lobo Da Silva:** tudo bom? Você estão me ouvindo bem aí também?  
**Luiz Morais:** Tudo bem. Tava baixo aqui,  
**Gustavo Akira Uekita:** tudo  
**Luiz Morais:** mas ajustei.  
**Gustavo Akira Uekita:** que essa semana não seja melhor que a semana passada.  
**Luiz Morais:** Amém.  
**Thiago Lobo Da Silva:** Cara,  
**Gustavo Akira Uekita:** Bem.  
**Thiago Lobo Da Silva:** sexta-feira era era o SDK mesmo aquele  
**Luiz Morais:** Amém.  
**Gustavo Akira Uekita:** Ah,  
**Thiago Lobo Da Silva:** problema.  
**Gustavo Akira Uekita:** cara, pode ser n problemas. Na verdade, tem que fazer as correções pra gente ver qual é o real problema. Como não dá para eh simular em staging problema por diferenças,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** né, tanto de bundle quanto de ambiente, tem que checar qual caminho o Gabriel vai decidir seguir, né?  
   
 

### 00:02:06

   
**Gustavo Akira Uekita:** Mas a, mas o que o Luiz falou, o que eu falei já deve cobrir 90% das possibilidades.  
**Luiz Morais:** vai pelo menos melhorar o a observabilidade, né?  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Só em diferenciar erro de internet com erro do servidor e também eh talvez enriquecer os logs ali pra gente pegar mal alguns detalhes.  
**Gustavo Akira Uekita:** Sim, mas o bom é que, tipo, maioria dos erros de servidor a gente tem a visibilidade, então muito provável que aquilo esteja mais concentrado com erro de front end mesmo, tá pessoal?  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Então os logs de servidor que eu analisei, pelo menos, não tem nenhuma relação. Tem algumas coisas sim em relação ao a indisponibilidade de document às vezes,  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** mas é bem raro, acontece uma ou duas vezes na semana, mas mesmo assim é uma coisa pra gente verificar sobre a escalabilidade e também a resiliência de Dop, que é uma coisa que a gente negligencia um pouquinho.  
**Luiz Morais:** dogment, mas pode não ser time out,  
**Gustavo Akira Uekita:** Isso,  
**Luiz Morais:** pode ser simplesmente uma latência maior e aumentou o tempo de espera combinando com a internet  
**Gustavo Akira Uekita:** isso,  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** fraca.  
   
 

### 00:03:14

   
**Gustavo Akira Uekita:** isso pode, exatamente que pode ser uma questão de você não pode não ser que documento esteja tão lento assim, mas você somando a cadeia você tem um problema.  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Mas numa geral a gente tem que dar uma uma atenção maior para document mesmo, que realmente a gente tá deixando pouco para para de lado por causa que a gente tem outros projetos no momento, mas quando a gente tiver um tempinho para parar,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** respirar um pouco, é bom a gente rever principalmente a questão de escalabilidade e resiliência, porque a escalabilidade de document a gente não mexeu até agora, então eh tá no mesmo setting que veio de alto E na questão de resiliência, é, auto era responsável por docum, era auto equit, se eu não me engano, eles eram responsáveis.  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** Aí passou pra gente em outubro, outubro ou setembro. Aí o é um pouquinho antes,  
**Luiz Morais:** É próximo dia eu vou entrar.  
**Gustavo Akira Uekita:** mas não era tanto tempo não. A gente é responsável, mas só que eh como a gente não teve tempo de fazer uma melhoria muito grande, né? A gente fez algumas melhorias no processo flow por causa que era o fluxo principal que a gente utiliza,  
   
 

### 00:04:27

   
**Thiago Lobo Da Silva:** Eh  
**Gustavo Akira Uekita:** mas a gente não deu uma parada pra gente ver, por exemplo, potes, ah, padronização de imagem. Monte de coisa a gente ainda não deu uma olhada. Tem alguns pontas, mas fiquem tranquilos, na maioria do tempo não vai ter tanto problema com document. E os problemas de document realmente as B já estão acostumadas, então elas já fizeram residencia em cima.  
**Thiago Lobo Da Silva:** M.  
**Gustavo Akira Uekita:** Apesar de isso ser ruim.  
**Luiz Morais:** É, é um workout around, workout around se prod  
**Gustavo Akira Uekita:** Isso work around.  
**Luiz Morais:** workout. E aí acaba que eles podem,  
**Gustavo Akira Uekita:** Corretíssimo.  
**Luiz Morais:** se eles ficarem construindo muito work around, eles podem acabar dizendo que o documento não tá resolvendo muito problema, né?  
**Gustavo Akira Uekita:** Na verdade é que document como padrão ele resolve problemas de localização, por exemplo,  
**Luiz Morais:** Certo.  
**Gustavo Akira Uekita:** né? você teria eh documentos espalhados por muito sistema. Tanto que tirando core, eu não conheço mais nenhum sistema que tenha documentos realmente que tenha replicação com document. H, pode ser que home tenha, mas aí é uma coisa muito específica de home.  
   
 

### 00:05:48

   
**Gustavo Akira Uekita:** Ã, outras coisas de document que a gente tem que dar uma olhada é relação a dar certeza que um documento foi criado pro pra ou alguma coisa nesse sentido, porque às vezes fala que criou e não criou, aí meio complicado,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** mas no geral tá tudo bem e a gente segue segue vendo  
**Thiago Lobo Da Silva:** Odeo.  
**Gustavo Akira Uekita:** e os e o Aurélio tá fazendo muita coisa em DC.  
**Thiago Lobo Da Silva:** É verdade.  
**Gustavo Akira Uekita:** Muita coisa, mano. Угуm.  
**Thiago Lobo Da Silva:** 10:05 já. Ah. A gente começa a esperar mais um  
**Luiz Morais:** Henrique não falou nada,  
**Thiago Lobo Da Silva:** pouco.  
**Luiz Morais:** né? Dá um ping nele aqui para ver. Ah, ele tá off.  
**Thiago Lobo Da Silva:** Tá off. É verdade.  
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** Vamos começar aqui então. Qualquer coisa a gente o não vai  
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** poder chegar. Então beleza. Começar aqui com o Luiz. colocar o centro dele.  
**Luiz Morais:** Ah, deixa só aumentar aqui.  
   
 

### 00:07:06

   
**Luiz Morais:** É, eu tiro as recências que faz três dias. Sexta, eu fiz uns ajustes nessa 2741, que era no endp de limpeza de cash de token de autenticação. Ela tava até em review, mas a o Copilot sugeriu aí uma mudança de abordagem para ficar menos bloqueante a questão do de da leitura das chaves. E aí fiz esse ajuste e subi ela para don também. zerei. Depois eu puxei essa do eh, na verdade ela já tava em review também tava faltando uns ajustes também que era de 2705 era de configurar codeers para windits no monorref. E aí a última alteração dela sexta-feira também já zerei. Ahã. Mais tarde eu puxei eh fiz essa configuração do MCP do data do Dog para utilizar aqui. Tava precisando fazer uns trobochutzots e manualmente tava dando um trabalho. Eu fiz uma pesquisa, achei na documentação Data Dog, seria rápido. Implementi essa aí a 2742. É muito legal, cara. Ele consegue realmente ler, fazer, ele consegue eh orientar para ele fazer as músicas lá. Tem que ter cuidado porque ele consome muito token. Foi a segunda vez que eu bati o limite de tokens.  
   
 

### 00:08:36

   
**Luiz Morais:** Não costumo bater. Estratégia de engenharia de contexto,  
**Thiago Lobo Da Silva:** Caraca\!  
**Luiz Morais:** tudo é muito eficiente, mas se batir rapidinho. Tem que ver até umas abordagens para ele buscar mesmo,  
**Thiago Lobo Da Silva:** Caraca\!  
**Luiz Morais:** porque às vezes faz uma consulta lá vem milhares de linhas. E aí ontem eu aprendi é que tem uma forma de agrupar. Ele traz a consulta, aí faz um, traz, por exemplo, três grupos de logs, aí traz primeiro grupo de log tem 100 ou 1000. E aí ele consome menos tokens porque o dat dog já devolveu agrupado. Eh, depois, eh, tava precisando migrar com slap também aqui no meu contrtrol C, conttrol V. Acabei fazendo uma pesquisa rápida e vi que era fácil também. Já subi a configuração do NCP do Slack. Vocês que usam o Open Code já consegue usar esses dois MCPs. Aí a primeira vez ele vai pedir para fazer uma autenticação no browser. Aí depois eu puxei essa do 2707 que está em code review e é de migrar variáveis e ambientes. Ã, eu subi ela para code review.  
**Thiago Lobo Da Silva:** Bom dia, Henrique.  
   
 

### 00:09:49

   
**Henrique Luiz Sousa:** Bom dia.  
**Thiago Lobo Da Silva:** Tudo bem?  
**Henrique Luiz Sousa:** E aí, gente, tudo bem?  
**Luiz Morais:** Tá bem.  
**Gustavo Akira Uekita:** Bom dia,  
**Henrique Luiz Sousa:** Bom dia,  
**Gustavo Akira Uekita:** Henrique.  
**Luiz Morais:** consegui finalizar ela também, coloquei em code review. Ah,  
**Henrique Luiz Sousa:** Yeah.  
**Luiz Morais:** e agora puxei essa ã 2709, que é de configurar o roteamento do edit de biometria no modo application mon. Puxei essa daí faz pouco tempo, vou terminar ela até a próxima.  
**Thiago Lobo Da Silva:** Beleza, show de bola. Passar aqui pro  
**Gustavo Akira Uekita:** Boa, boa. É,  
**Thiago Lobo Da Silva:** Kira.  
**Gustavo Akira Uekita:** em relação ao spike, eu só tô esperando o OK de vocês para tá com coisa como finalizado. Eu vou também marcar um um refining pra gente. Eu não sei se fica melhor do Thiago depois do meu,  
**Thiago Lobo Da Silva:** É, a gente marca.  
**Gustavo Akira Uekita:** mas  
**Thiago Lobo Da Silva:** Acho que tem, não sei se é muito longo, mas o meu, desculpa de interromper, mas a gente pode marcar junto, né, para não ter duas agendas na semana. Marca uma só,  
   
 

### 00:11:05

   
**Gustavo Akira Uekita:** pode ser.  
**Thiago Lobo Da Silva:** que você acha?  
**Gustavo Akira Uekita:** a gente não são reps muito grandes, então pode,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** o meu máximo é umas 30, 40 minutos no máximo,  
**Henrique Luiz Sousa:** He.  
**Gustavo Akira Uekita:** mas eh eu fiz as modificações que o Luiz pediu, fiz as filas, etc. E em relação ao base de teste de renda e residência, eh, eu percebi que os documentos que a gente tem document em relação à renda e residência não tem CPF embutido. Então, eu vou conversar com o Gui para verificar se a gente se a gente pode fazer o back test por conta própria, em vez de depender do fornecedor para fazer esse back test. utilizando a API do fornecedor diretamente, isso já daria uma noção maior pra gente também. E em relação a essa tarefa de filtrar base layout do widget, eu peguei ela sexta de tarde a gente, mas aí eu tive, eu fiquei conversando também com o Gabriel sobre alguns problemas, eu, o Luiz e o Thiago, sobre alguns problemas que tá tendo lá no frontend. E mas já tô terminando ela, já tá em draft. Só tô esperando passar algumas coisas para verificar se tá tudo certinho.  
   
 

### 00:12:22

   
**Gustavo Akira Uekita:** Se tiver tudo certinho, eu já abro, já mando para pro record.  
**Thiago Lobo Da Silva:** de  
**Luiz Morais:** Nossa,  
**Gustavo Akira Uekita:** B.  
**Thiago Lobo Da Silva:** bola.  
**Luiz Morais:** eu já fiz outra revisão nessa aí do controle de cota de biometria.  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** Ah, tá. OK. Achou. Acho coloquei lá no lá no não foi na tes que foi lá no próprio que a gente tinha feito uns comentários lá dentro do próprio slide.  
**Gustavo Akira Uekita:** Uhum. He boa. Vou dar uma olhada.  
**Thiago Lobo Da Silva:** Bom, alguém aqui finalizou essa tarefa. Ã, OK. Ah, o orquestrador, eh, eu passei para Doni, né? qualquer revisão que a gente possa fazer, por favor, comentem lá. Aí a gente marca um, mas usei muito a biometria, né, que o Luiz tinha feito, inclusive a gente marcou uma reunião que ele ajudou muito. Segue o mesmo padrão, até ficou poucas tarefas. E aí sexta eu peguei esse esses dois de relacionados ao Postman que é atualizar, né, as collections de trust.  
   
 

### 00:13:26

   
**Thiago Lobo Da Silva:** E também já, como já usei também bastante do cloud aqui, já peguei essa skill pra gente subir ali o o MD  
**Luiz Morais:** No.  
**Thiago Lobo Da Silva:** desse cara.  
**Henrique Luiz Sousa:** Так.  
**Thiago Lobo Da Silva:** Aí eu já abro esse PR aí dos dois  
**Luiz Morais:** M. Aí,  
**Thiago Lobo Da Silva:** juntos.  
**Luiz Morais:** Thagão, fazendo essa skill aí, Thagão, a gente poderia depois pensar, não, agora em criar uma rotina para que  
**Thiago Lobo Da Silva:** Uhum. É uma pregosidade, né? É.  
**Luiz Morais:** isso para que automaticamente, né, a cada tempo lá confrontasse as mudanças de contrato de Trust com a nossas collections e aí já atualizasse automaticamente. Aí já seria um case de cento automatizado aqui na nossa  
**Thiago Lobo Da Silva:** Poxa, é, é, entrou um end point novo, um controller novo,  
**Luiz Morais:** eh pode ele pode  
**Thiago Lobo Da Silva:** ele já atualiza. Seria incrível mesmo. Beleza.  
**Luiz Morais:** ficar analisando PRS, a gente criar um hook para ele.  
**Thiago Lobo Da Silva:** Isso é no PR mesmo.  
**Luiz Morais:** Olha o PR,  
**Thiago Lobo Da Silva:** É.  
**Luiz Morais:** se mudança de contrato no PR,  
   
 

### 00:14:21

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** aí confronta com a com a collection. Se tiver, ele já ele já gera o commit, já abre um przinho de ajuste na collection. Mic microsoft to kit pode ser assim também.  
**Thiago Lobo Da Silva:** Não, show de bola. É, vai fazer, ficaria muito bom. Vamos analisar junto esses caras aí.  
**Luiz Morais:** Vou contar uma parada que eu fiz no meu Luiz Lab, vocês vão ver. Ah.  
**Thiago Lobo Da Silva:** Beleza. Ah, eu vou incluir uma tarefa aqui que eu esqueci de de incluir na semana passada, mas eu vou incluir aquela da UNICO, que é em relação ao stage, né? Eh, a gente passou analise lá, mas no final das contas eh precisa ir até o final e no final eles dão dá erro, né? Eu vou, eu não verifiquei completamente o Arimo, né, que eu aqui já tinha sugerido, mas eu vou conferir. Qualquer coisa eu já abro uma trad lá no grupo com eles, tá? Mas eh vou priorizar o o spike do refinamento essa semana e esses dois caras da incluo aqui na lista pra gente poder ter essa processo completo também stage com a único.  
**Gustavo Akira Uekita:** Uhum.  
   
 

### 00:15:37

   
**Luiz Morais:** Yes.  
**Thiago Lobo Da Silva:** Mais alguns pontos extras.  
**Gustavo Akira Uekita:** Eh, eu tenho um pós dele, pessoal. Eh, em relação à semana passada, né, nós tivemos dois golpes relacionados à Trust. Eh, um realmente muito preocupante que seria a do, eu não lembro qual dia foi, eu acho que se foi quinta-feira que tivemos um um com o ser asas entre aspas, fora do ar e quinta-feira.  
**Luiz Morais:** foi quinta  
**Gustavo Akira Uekita:** Eu eu peço pra gente ficar atento aos nossos monitores mesmo, tá, pessoal? A gente percebeu que nem sempre o time de compondar olhando  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** e isso que aconteceu, tomara que não aconteça de novo, mas se acontecer a gente já sabe os padrões de erros que podem ser feitos, né? Eh, e também em relação a à parte do de MCP e de AI, né? Eu tô gostando muito das nossas evoluções, só que a gente tá, a gente podia incluir mais o time de compon também pra gente ver o que que eles acham, né? Por causa que tecnicamente são repositórios de irmãos. Eh, na verdade são times irmãos que usam o mesmo repositório.  
   
 

### 00:16:56

   
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** Eu falei errado.  
**Luiz Morais:** uma talvez fosse bom uma coisa prática, a gente compartilhar as nossas práticas que já estamos aqui,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** fazer algum tipo de cál em conjunto pra gente compartilhar o que a gente tá praticando aqui, compartilhar o que estão lá. Quem sexta mes a gente subiu, a gente criou MCP do data Dog e aí dá para fazer consulta direto. Por exemplo, eu pedi para ele olhar a tradu data do Dog, só que ele consumiu muito toque, estourou fazer umas melhores práticas, mas facilita demais.  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** Eu já fui aprendendo assim a a fazer consulta agrupada que fica mais rápido pra gente poder trocar ideia.  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** Legal, legal. Eh, a gente tem aquela agenda que que abriu para para essa troca, né? Então, acho que vale a gente pensar em algum tema para levar para lá  
**Luiz Morais:** Nossa.  
**Henrique Luiz Sousa:** também.  
**Gustavo Akira Uekita:** Eh, Henrique, só para deixar a o seguinte, né? Semana passada a gente teve os dois BOPs,  
**Henrique Luiz Sousa:** Eu vi no  
**Gustavo Akira Uekita:** né? Não sei se já te falaram o primeiro  
**Henrique Luiz Sousa:** WhatsApp alguma coisa ali da galera chamando a o pessoal do Serasa,  
   
 

### 00:17:58

   
**Gustavo Akira Uekita:** bom.  
**Henrique Luiz Sousa:** mas eu não ainda não cheguei nessas trads  
**Gustavo Akira Uekita:** Ah, a gente ficou sem documentoscopia,  
**Henrique Luiz Sousa:** aí.  
**Gustavo Akira Uekita:** biometria e todas as biometrias durante 3 horas,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** eu acho. Não, 2:20 que era foi das 3:30 até às 5:50.  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** Vai falando de Henrique,  
**Gustavo Akira Uekita:** Eh,  
**Thiago Lobo Da Silva:** M.  
**Luiz Morais:** pelo amor de Deus vai falando devagar  
**Henrique Luiz Sousa:** Oi.  
**Gustavo Akira Uekita:** eh.  
**Henrique Luiz Sousa:** Não, pode seguir, pode seguir que é eh eu tava só esperando terminar dele que eu ia pedir para vocês mesmo um  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** resumo do do que rolou, mas pode  
**Gustavo Akira Uekita:** o que o que que aconteceu?  
**Henrique Luiz Sousa:** falar.  
**Gustavo Akira Uekita:** Eh, as alguém, não vou citar nomes, eh,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** deletou o nosso logom de Sero em produção.  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** O logom é diretamente ligado às nossas credenciais. Se o logon é deletado, nossas cresciais ficam inválidas.  
   
 

### 00:18:51

   
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** Então, a gente começou a tomar 43 do Cerasa. E como a gente tinha a resiliência do Reds, primeiro só ficou um end point dando erro que tinha atualizado o token. Depois o outro foi Sim.  
**Luiz Morais:** ajudou bastante a salvar um monte de biometria  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Aí depois por último foi o a última biometria.  
**Luiz Morais:** dele  
**Gustavo Akira Uekita:** A última biometria foi a biometria cadastral que começou a dar problema. Documentoscopia é a mesma coisa. Então, bem que aerência salvou por muito tempo,  
**Luiz Morais:** te vendo aí.  
**Henrique Luiz Sousa:** Aham.  
**Gustavo Akira Uekita:** mas eh como o incidente foi de escala total, né, que tipo foi disponibilidade total, a gente perdeu muita coisa também,  
**Henrique Luiz Sousa:** Mhm.  
**Thiago Lobo Da Silva:** Essa essa essas credenciais que foram acessadas,  
**Gustavo Akira Uekita:** infelizmente.  
**Henrique Luiz Sousa:** Так.  
**Thiago Lobo Da Silva:** elas estavam em que ambiente? Em que plataforma mesmo?  
**Gustavo Akira Uekita:** Eles eh o Seras tem um uma plataforma própria deles para gerenciar esses logons.  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** tem uma que eu acho que a gente nem tem acesso, tá pessoal?  
   
 

### 00:19:58

   
**Gustavo Akira Uekita:** A gente deve mesmo.  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** Isso é mais com time de Proud Risk e AM. é que eles eles fazem o gerenciamento dos logons, de quem de quem é relacionado a que o que logon é relacionado que CPF e tanto que eu tinha esquecido e por muito tempo também Trust  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** esqueceu que tava no nome da Paul,  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** o antigo o antigo logon.  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** Então a gente acredita que a pessoa detetou por causa que tava no nome de uma pessoa que não trabalha mais na  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Credita, já faz mais de um ano.  
**Henrique Luiz Sousa:** Ah, quem que deletou?  
**Gustavo Akira Uekita:** Eh, um para pessoa de AM.  
**Henrique Luiz Sousa:** Dia M. Ah, meu Deus do céu.  
**Gustavo Akira Uekita:** Aham. E tipo assim,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** não foi nem fraude. Fraud tá tudo bem. Não foi fraude,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** não foi company, não foi trust, foi alguém de AM que deletou.  
   
 

### 00:20:52

   
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** A gente sabe quem é a  
**Henrique Luiz Sousa:** E mais por curiosidade também, né? É, eh,  
**Gustavo Akira Uekita:** pessoa.  
**Henrique Luiz Sousa:** não é não é importante a gente fazer caças bruxas, né? Mas é importante a gente pensar em métodos para evitar que isso  
**Luiz Morais:** É, falando nisso,  
**Gustavo Akira Uekita:** Sig.  
**Luiz Morais:** eu acho que o nosso tempo de resposta foi foi ler foi foi eh lento.  
**Henrique Luiz Sousa:** aconteça.  
**Gustavo Akira Uekita:** Eh, o nosso tempo de resposta foi lento porque, eh, os monitores apitaram, certo? Os monitores alertaram pra gente que tava fora do ar.  
**Thiago Lobo Da Silva:** Угу.  
**Henrique Luiz Sousa:** Mm.  
**Gustavo Akira Uekita:** H, só que pelo processo, o que que aconteceu? Eu vi os monitores, eu adertei o pessoal de components. Aí até o pessoal de componentes v para mandar e-mail pro Serado para abrir o BOP, demorou um pouco. Então, por exemplo, eu já demorei um pouco para ver o o monitor. Eu demorei uns 3 minutos, 4 minutos até o pessoal, eu chamei o Gabriel. Gabriel demorou mais um tempo para ver a minha mensagem, né, que eu coloquei lá no monitor.  
   
 

### 00:21:50

   
**Gustavo Akira Uekita:** Eu chamei o Gabriel no monitor lá, marquei o Gabriel, marquei o tipo de components, mas só que o tipo de components não tá nos em todos os monitores. Aí depois até o Gabriel vê o a mensagem,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** ele teve um tempo. Desse tempo até ele mandar um e-mail pro Seras demorou mais um tempo. até e depois de mais um tempo foi pro BROP  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** e com isso você foi você foi escalonando o tempo.  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** Por isso que demorou o nosso tempo de resposta foi demorado, mas os nossos monitores apitaram até aqui cedo. Tipo, tinha dado uns 4 minutos de outage, já tava apitando  
**Henrique Luiz Sousa:** Uhum. Boa.  
**Gustavo Akira Uekita:** quase.  
**Henrique Luiz Sousa:** É, aí cai num ponto até do volume de falso positivo que a gente tem nos monitors, né? Que isso dificulta a a gente dar a devida atenção para quando alarma,  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** né? Mas beleza. Eh, tá, isso aí tá resolvido. Já tem alguma pendência?  
   
 

### 00:22:47

   
**Henrique Luiz Sousa:** Tá agora? Tá tudo  
**Gustavo Akira Uekita:** Tá tudo certo.  
**Henrique Luiz Sousa:** certo.  
**Gustavo Akira Uekita:** Eh, o time de fraud e component está escrevendo o pósm, né?  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** E nesse sentido tá tudo certo aí.  
**Henrique Luiz Sousa:** Boa. E hum,  
**Thiago Lobo Da Silva:** Угуm.  
**Henrique Luiz Sousa:** pode falar.  
**Gustavo Akira Uekita:** E tivemos o segundo que é de biometria vialink, mas aí a gente pode, mas se tiverem mais algum ponto desse,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** desse primeiro  
**Luiz Morais:** No primeiro é só isso, vai melhorar nosso tempo de resposta mesmo, talvez fazer uma faz uma revisada no uma revisão nos monitores.  
**Gustavo Akira Uekita:** sim, remover alguns também. H, biometria vialink. A gente teve um problema semana passada em relação a entregas de de mensagens via WhatsApp. Eh, teto via porque o Hermes, teve uma vez que o Hermes estava fora do ar, né, que teve um problema. Eu tive que abrir uma um chamado com eles por causa que um dos eventos deles via Cáfrica tavam tava falhando. O segunda coisa foi em questão de que o Gabriel tava vendo BOP  
   
 

### 00:23:53

   
**Thiago Lobo Da Silva:** Так.  
**Gustavo Akira Uekita:** semana passada em relação a categorização,  
**Thiago Lobo Da Silva:** Categorização.  
**Gustavo Akira Uekita:** tanto a categorização que foi a gente tá categorizado como marketing de novo. E também em relação à parte de auto tá mandando muitas mensagens, etc, sem resposta do cliente. Aí a meta pode bloquear,  
**Henrique Luiz Sousa:** Угу.  
**Gustavo Akira Uekita:** mas aí o cliente pode não ver, não ter visto ou não ter chegado realmente pro cliente. Aí mais uma coisa que o time de compon tá conversando com o time de communication para entender, mas o Gabriel falou para mim que basicamente a gente tem que migrar para eles uma hora, porque de acordo com o time de communications, aes é bem melhor.  
**Thiago Lobo Da Silva:** Угу.  
**Gustavo Akira Uekita:** tem tem menos problemas em relação a isso. Os templates são diferentes para cada para cada BU, é BU que tem mais liberdade, entre outros quesitos.  
**Henrique Luiz Sousa:** Uhum. Tá  
**Gustavo Akira Uekita:** Então,  
**Henrique Luiz Sousa:** bom.  
**Gustavo Akira Uekita:** então realmente a gente precisa ter um plano pra gente migrar para eles no futuro. Não que seja obrigatório, mas o já tá dando indícios que vai dar problema.  
   
 

### 00:25:03

   
**Thiago Lobo Da Silva:** Então eu acho que até em autofim isso é relativamente comum a pessoa nem responder, sabe? E daí se você manda 80 mensagens,  
**Gustavo Akira Uekita:** Hum.  
**Thiago Lobo Da Silva:** né, no dia sem resposta,  
**Gustavo Akira Uekita:** A a meta  
**Thiago Lobo Da Silva:** uma hora vai a meta corta. E inclusive, tipo, se às vezes virou automático,  
**Gustavo Akira Uekita:** corta.  
**Thiago Lobo Da Silva:** né? Primeiro é SMS, só que a pessoa manda também no WhatsApp, aí a pessoa às vezes nem a senha abre conversa, sabe? Tipo, vai pelo SMS mesmo.  
**Gustavo Akira Uekita:** Sim. Eh,  
**Thiago Lobo Da Silva:** Bom,  
**Gustavo Akira Uekita:** em relação a isso, é mais uma coisa pra gente discutir com as beuas, para ver alguma forma de a gente melhorar esse ponto, mas a gente realmente não tem muito o que fazer nesse sentido,  
**Thiago Lobo Da Silva:** Uhum.  
**Gustavo Akira Uekita:** né? A gente não pode bloquear a BU de mandar mais um link pro cliente caso tenha dado errado, né? Eh, e também a gente não tem como garantir que chegou a mensagem pelo cliente, pelo menos via ARPS. Não sei se na íris tem alguma coisa nesse sentido, mas assim dos problemas que a gente teve semana passada, até que a gente respondeu rápido alguns, tivemos outros problemas de comunicação components, outras a gente resolveu aqui dentro de casa mesmo, que a gente decidiu de resolver dentro de casa.  
   
 

### 00:26:17

   
**Gustavo Akira Uekita:** E também temos a questão que a gente deixou com o Gabriel,  
**Thiago Lobo Da Silva:** Всё.  
**Gustavo Akira Uekita:** que a parte do frontend tá bem estranho, algumas algumas requisições do capture em documoscopia.  
**Henrique Luiz Sousa:** Ja.  
**Gustavo Akira Uekita:** Aquele lá a gente tem que dar uma a gente tem que verificar tantas resiliências depois como tempo de resposta. Mas  
**Luiz Morais:** E tem outro gop aberto para isso também, né?  
**Gustavo Akira Uekita:** eh o de o último de sexta o último  
**Luiz Morais:** O último de sexta.  
**Gustavo Akira Uekita:** BOP de sexta, eu acho que era de alto fim, mas eu não sei se era via link ou se era sobre esse  
**Luiz Morais:** Ó, documentoscopia com erro  
**Gustavo Akira Uekita:** problema.  
**Luiz Morais:** inesperado.  
**Gustavo Akira Uekita:** Ah, sim.  
**Luiz Morais:** Acho esse problema.  
**Henrique Luiz Sousa:** Ah.  
**Gustavo Akira Uekita:** Ah, sim, sim, sim, sim, sim. É assim não.  
**Luiz Morais:** É isso.  
**Gustavo Akira Uekita:** Hum. Mas isso realmente vai,  
**Henrique Luiz Sousa:** Угуm.  
**Gustavo Akira Uekita:** eu acho que vai ficar para o time de compon  
**Thiago Lobo Da Silva:** É, mas isso não é isso não é alto, né? Eh,  
**Gustavo Akira Uekita:** não isso não é alta, isso é isso é é quant  
   
 

### 00:27:23

   
**Thiago Lobo Da Silva:** nada.  
**Gustavo Akira Uekita:** que é do time de benefício.  
**Henrique Luiz Sousa:** Beleza.  
**Thiago Lobo Da Silva:** Sì.  
**Henrique Luiz Sousa:** Eh, só para eu pegar um pouquinho agora de contexto de outras coisas. A único. Como que  
**Luiz Morais:** o  
**Henrique Luiz Sousa:** ficou?  
**Luiz Morais:** único  
**Gustavo Akira Uekita:** Tá com tá com time decisioning barra  
**Luiz Morais:** transumos. Isso a gente teve uma  
**Gustavo Akira Uekita:** transunion.  
**Henrique Luiz Sousa:** Tá, ainda tá ainda tá bloqueado com aquela questão da da atualização da política e  
**Luiz Morais:** cal, ó, eh,  
**Henrique Luiz Sousa:** driver.  
**Luiz Morais:** eles passaram como que a transúion tinha resolvido, tava OK. E aí a gente fez novos testes, o Lorian Bill, eh,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** nesses novos testes continuou sem chegar lá. E aí ficou a Decision dizendo que tava mandando certo, Transúion dizendo que tava respondendo certo.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** Lurian provocou uma cal. Eh, eu entrei, depois puxei o Akira também porque tinha um hora que o pessoal tava explicando o fluxo lá pelo primeiro contexto. E resumindo, foi descoberto que a transúion não estava pegando alguns cantos.  
   
 

### 00:28:27

   
**Luiz Morais:** Ah,  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** o Len combinou com elas,  
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** com a transúion. A transúion falou lá sobre 10 dias. Não sei se eles eh combinaram novamente,  
**Henrique Luiz Sousa:** Meu Deus\!  
**Luiz Morais:** porque o Ronaldo eh tava conversando com eles também. Pode ser que o Ronaldo tenha conseguido uma redução de de  
**Henrique Luiz Sousa:** Beleza, vou ver, vou vou dar um ping no Ronaldo,  
**Luiz Morais:** prazo  
**Henrique Luiz Sousa:** tá bom? Aí os outros estão em andamento, né? a migração pro do pro monorrepo lá do do MFE,  
**Luiz Morais:** Nós fizemos o refin.  
**Henrique Luiz Sousa:** tá?  
**Gustavo Akira Uekita:** Sì.  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** Foi bem rápido o refine com uma tal só fez o refine,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** depois fizemos tudo,  
**Henrique Luiz Sousa:** Tá.  
**Luiz Morais:** iniciamos sempre para errar.  
**Henrique Luiz Sousa:** E a expectativa é de concluir quando?  
**Luiz Morais:** Deixa eu pegar aqui.  
**Gustavo Akira Uekita:** Ah, mas só para pro ficar cent a gente tá fazendo de biometria primeiro.  
**Luiz Morais:** Isso,  
**Henrique Luiz Sousa:** Tá. Vai migar.  
   
 

### 00:29:22

   
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** gente.  
**Henrique Luiz Sousa:** beleza.  
**Gustavo Akira Uekita:** A gente vai fazer em duas partes. Biometria primeiro, documentoscopia depois.  
**Luiz Morais:** Isso. As duas tinham,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** tínhamos estimados as duas em quatro semanas e aí o B achou melhor a gente quebrar no meio e ficamos para duas semanas e meias subir biometria prado. Fora as documentações eh dashboards e documentações ficou para  
**Henrique Luiz Sousa:** Tá, tá bom.  
**Luiz Morais:** depois.  
**Henrique Luiz Sousa:** Uhum. Então, a gente tá atacando biometria primeiro, depois a documentoscopia.  
**Gustavo Akira Uekita:** Isso.  
**Henrique Luiz Sousa:** Boa. Beleza, gente.  
**Gustavo Akira Uekita:** Eu  
**Henrique Luiz Sousa:** Tem mais alguma coisa que eu preciso saber?  
**Luiz Morais:** É só isso,  
**Henrique Luiz Sousa:** É,  
**Gustavo Akira Uekita:** acho que é só isso.  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** De resto,  
**Henrique Luiz Sousa:** tá bom.  
**Gustavo Akira Uekita:** são coisas que aconteceram durante  
**Henrique Luiz Sousa:** Não, tranquilo. Eu vou vou dar uma lida agora no dar uma lida,  
**Gustavo Akira Uekita:** semana.  
**Henrique Luiz Sousa:** não, eu vou concluir a minha leitura do Slack, que tinha muita coisa pendente e aí qualquer coisa eu vou chamando vocês. Então, vou dando um ping aí, tirando alguma dúvida a mais.  
**Gustavo Akira Uekita:** Вот.  
**Henrique Luiz Sousa:** Valeu,  
**Thiago Lobo Da Silva:** Fe fechou.  
**Henrique Luiz Sousa:** galera.  
**Thiago Lobo Da Silva:** Valeu,  
**Gustavo Akira Uekita:** Valeu, pessoal.  
**Thiago Lobo Da Silva:** pessoal.  
**Luiz Morais:** pessoal.  
**Henrique Luiz Sousa:** Valeu, gente. Boa semana para todos.  
**Thiago Lobo Da Silva:** Bora que bora.  
   
 

### A transcrição foi encerrada após 00:30:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
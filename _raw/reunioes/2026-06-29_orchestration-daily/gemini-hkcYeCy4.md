# **ð Observações**  

 jun. 29, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [Thiago Lobo Da Silva](mailto:thiago.lobo@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [~~Gustavo Akira Uekita~~](mailto:gustavo.uekita@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA2MjlUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?usp=drive_web&tab=t.a2ul5h4gi0am) 

  
  

### **Resumo**

Reunião de alinhamento técnico definiu prioridades de entrega para dia 6 e escopo da nova arquitetura.  
  
**Alinhamento de cronograma entrega**  
As equipes alinharam fluxos para evitar duplicação e estabeleceram foco total na conclusão dos componentes de vistoria, renda e residência até o dia 6.  
  
**Decisão de funcionalidades críticas**  
O grupo decidiu manter o botão pendenciar com lista fixa para facilitar a entrega imediata, priorizando essa funcionalidade em vez da estrutura complexa de banco de dados.  
  
**Definição de escopo funcional**  
A atualização automática de dados foi excluída do escopo inicial, focando na expansão da arquitetura de orquestração planejada para o 3 trimestre.

  
  

### **Próximas etapas**

  - \[Ronaldo Dias\] Apresentar Plano: Rascunhar apresentação do plano de testes de orquestração. Validar datas e sugestões antes da apresentação oficial ao Forcano.
  - \[Renan Santos\] Agendar Testes Quarta: Enviar convite para o time realizar o teste integrado na quarta-feira.
  - \[Tatiana Nogueira\] Agendar Testes Quinta: Enviar convite para o teste integrado na quinta-feira envolvendo as áreas de CRM, mídia e dados.
  - \[Renan Santos\] Cobrar Autovista: Enviar novo e-mail de cobrança para a Autovista sobre a pendência do iframe.
  - \[Luiz Morais\] Atualizar Motivos: Adicionar informações sobre a estrutura de motivos no quadro de gestão.
  - \[Mateus Alcova\] Enviar PRs: Subir as solicitações de alteração de código referentes ao backoffice de comprovante de residência.
  - \[Gustavo Bertolino\] Implementar Anexos: Criar aba de documentos e implementar funcionalidade de anexo na tela de decisão assistida.
  - \[Vinicius Rodrigues\] Planejar Tarefas: Criar tarefas relacionadas à integração com Documentoscopy Manager e política de renda no sistema.
  - \[Luiz Morais\] Replicar Renda: Realizar a replicação da renda utilizando a estrutura já existente em residência e o pull request que está aguardando.
  - \[O grupo\] Discutir Componentes: Reunir para alinhar a exibição de anexos e o comportamento de componentes.
  - \[Vinicius Rodrigues\] Atualizar Orquestrador: Ajustar o orquestrador para acomodar a nova lógica de análise de renda e residência garantindo a criação correta no backoffice.
  - \[Ronaldo Dias\] Coletar Feedback: Realizar uma reunião de 30 minutos com a equipe para coletar feedback sobre a priorização das tarefas.
  - \[Ronaldo Dias, Vinicius Rodrigues\] Realinhar Projeto Dame: Conduzir um novo alinhamento técnico e de prazos sobre o funcionamento do projeto Dame.

  
  

### **Detalhes**

  - **Alinhamento entre times**: Ronaldo Dias identificou um potencial \*overlap\* entre as equipes de Trust e Orchestration no que diz respeito a "decisões assistidas" e propôs a realização de reuniões conjuntas para garantir que a informação circule adequadamente e evitar que ambos os times resolvam o mesmo problema.
  - **Cronograma e testes integrados**: Tatiana Nogueira definiu o foco da semana para a conclusão dos novos componentes até a próxima segunda-feira, dia 6. Estão previstos testes integrados para quarta-feira, com o time interno, e para quinta-feira, envolvendo áreas de CRM, mídia e dados para validação completa ([00:02:25](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.lw2xwyo6k220)).
  - **Comunicados internos**: Ronaldo Dias informou que o time terá 2 horas liberadas durante os jogos da Copa e sugeriu que os integrantes que tiveram uma carga de trabalho intensa no último final de semana — resolvendo problemas no sistema \*datapr\* — tirem um tempo para descanso ([00:03:44](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.c55slcd5h3v5)).
  - **Preparação da apresentação "Dame"**: Ronaldo Dias precisará criar uma apresentação sobre o plano de testes "Dame", a ser exibida pelo Maçã para o Forcano. O objetivo é validar as datas e o conteúdo com o restante da equipe antes da finalização ([00:03:44](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.c55slcd5h3v5)).
  - **Desenvolvimento e mapeamento de tarefas**: Vinicius Rodrigues e Gustavo Bertolino estão trabalhando na quebra de tarefas para as integrações de renda e residência. Gustavo Bertolino está mapeando a lista de motivos e a estrutura de \*backoffice\* para a decisão assistida, realizando estes ajustes em paralelo devido aos prazos curtos ([00:04:59](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.sji9wncjxtss)).
  - **Atualizações individuais de tarefas**: Mateus Alcova finalizou o \*backoffice\* de comprovante de residência e desenvolveu um componente de cartão de download reutilizável utilizando o padrão \*composition\*. Mariana Munari Sampaio concluiu o redirecionamento para o \*hub\* e iniciou a migração de componentes para o novo \*design system\* ([00:10:52](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.sjmgzap25uak)).
  - **Bloqueios e orquestrador**: A equipe discutiu o andamento do orquestrador, notando que algumas tarefas estão bloqueadas aguardando a entrega de \*APIs\*. Thiago Kido mencionou que ainda aguardam um retorno da Autovista sobre a questão do \*iframe\* de vistoria, e o grupo discutiu a necessidade de cobrar esse retorno ([00:14:36](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.fm8r26sge9su)) ([00:17:36](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.bqyismsv88li)).
  - **Priorização da entrega do dia 6**: Renan Santos esclareceu que o foco para a entrega do dia 6 são os novos componentes (vistoria, renda e residência) e não o fluxo de \*refluxo\* ou a lista de motivos completa. O orquestrador deve ser capaz de rejeitar ou aprovar a tarefa, tratando tudo que não seja uma aprovação como um descarte ou \*fallback\* ([00:18:43](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.lpry5ohy8kz7)).
  - **Interface de pendências**: Após discussão, o time decidiu manter o botão de "pendenciar" disponível, mesmo que a lista de motivos não esteja totalmente funcional para esta entrega. Eles utilizarão uma lista fixa com a opção "outros" para permitir que o consultor registre observações, em vez de implementar uma estrutura complexa de banco de dados neste momento ([00:23:06](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.8u7en0flmr35)) ([00:27:49](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.7rhl58231nxh)).
  - **Gestão de anexos**: Para atender ao prazo do dia 6, a equipe decidiu reaproveitar a aba de documentos existente para a gestão de anexos de vistoria. A ideia é implementar um envio simples via navegador e deixar para estruturar o \*layout\* e funcionalidades mais avançadas em uma fase posterior ([00:29:59](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.pduoa7mrfk18)).
  - **Escopo de atualização de dados**: Renato Filippelli e o time confirmaram que a atualização automática de dados pessoais (renda e endereço) na proposta não está no escopo para o dia 6. O consultor não terá, por hora, a funcionalidade de editar os dados diretamente, mantendo a jornada atual até que uma nova fase seja desenvolvida ([00:33:57](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.woessnipvuow)).
  - **Complexidade do orquestrador**: Vinicius Rodrigues explicou que, ao contrário da vistoria, os fluxos de renda e residência envolvem análise automática. O orquestrador precisará ser ajustado para acomodar esses passos, o que demandará foco total para que as implementações sejam concluídas até o final do dia seguinte ([00:39:28](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.ohp5mk6siys2)).
  - **Planejamento de Q3 e encerramento**: Tatiana Nogueira apresentou brevemente o planejamento para o terceiro trimestre, focando na expansão da nova arquitetura. Foi reiterado que o fluxo de \*fallback\* atual é paliativo e que o objetivo principal é evoluir os fluxos de forma mais robusta em breve ([00:42:59](https://docs.google.com/document/d/1ZINDeqM4I1wCe6aEpCdTXjQ2o_Npd1mzSR8hkcYeCy4/edit?ouid=108913238464406425154#heading=h.exyse5vekcib)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=qWShpQ7q-xfSwIP0RF8hDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 29, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** M.

**Ronaldo Dias:** Na quinta eu participei de um papo com o pessoal de Trust e vi que a gente tava mexendo em um ponto muito parecido com o que a gente vinha discutindo aqui também com

**Tatiana Nogueira:** Угу.

**Ronaldo Dias:** com o Orquestration, eh, sobre decisões assistidas, porque os dois squads estão mexendo com decisões assistidas. E aí eu fiquei preocupado de um overlap,

**Tatiana Nogueira:** Угу.

**Ronaldo Dias:** tipo, de dos dois times resolverem a mesma coisa, sabe? e e alguma coisa capaz escapando. E aí eu sugeri pro pessoal a gente nesse período fazer a de em conjunto. Pessoal de TR achou interessante ou dei uma pingada no Renan, o Renan também fez sentido. Foi mal aí, Orquestration, não avisei vocês. E na sexta a gente teve o GT bem no horário da daily, então eu jotei vocês todos aqui juntos e não apareci para explicar, tá?

**Tatiana Nogueira:** A gente começa por por pós dele,

**Ronaldo Dias:** Mas é isso,

**Tatiana Nogueira:** depois faz dele, né?

**Ronaldo Dias:** é, acho que dá para, não dá para seguir a daily normal, o trouxe talvez tá mais aqui de ouvinte. É mais para ver se tem algum ponto de eh overlap, alguma coisa do tipo. Se não tiver fazendo sentido, gente, a gente separa depois, tá?

  
  

### **00:01:02**

  

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** Eh, foi só para me chegar algum risco, como tá todo mundo mexendo no mesmo canto,

**Luiz Morais:** Eu

**Ronaldo Dias:** muita coisa sendo definida de alguma coisa ser fechada e a gente não tá, a informação não tá circulando na velocidade necessária, tá? Foi mais para isso. Você pode falar,

**Luiz Morais:** acho,

**Ronaldo Dias:** Luí.

**Luiz Morais:** eu acho que tá fazendo bastante sentido. Teve até um PR que eu mandei, o Marcelinho falou: "Já estamos fazendo isso, como você falou". Hoje mesmo nós temos um ponto aqui que acho que vale comentar com ele que que trouxe do lá do protótipo de renda.

**Gustavo Bertolino:** Bom dia,

**Tatiana Nogueira:** Desculpa,

**Gustavo Bertolino:** pessoal.

**Tatiana Nogueira:** pode repetir, Luis. Yeah.

**Luiz Morais:** Eh, hoje mesmo temos um ponto aqui para ver com o pessoal de orquestration que o trouxe do da testão de renda. Então, acho que faz bastante sentido até mesmo para evitar eh alguns gaps.

**Tatiana Nogueira:** Tá, deixa eu até aproveitar. Eu combinei com o Renan agora cedo, ele não sei se ele vai, ele vai paraa fisioterapia, mas eh essa semana a gente tá, a ideia é a gente focar em concluir eh os novos componentes para dia se subir em produção. Eu quanto Gui deixo alinhado com vocês também, tá?

  
  

### **00:02:25**

  

**Tatiana Nogueira:** Eh, então essa semana assim, quem não terminou de desenvolver é para dar o gás ali para terminar desenvolvimento e juntar com os testes, porque dia 6 é segunda-feira que vem. Eh, e aí eu vou puxar, a gente vai puxar um teste na quarta-feira. O Rena vai puxar esse invite primeiro nós aqui para testar um teste integrado para ver se eles vão funcionar ali com o orquestrador e paraa quinta eu vou puxar um teste integrado envolvendo mais pessoas ali já o pessoal de CRM, mídia, data e aí a gente acende as velas para tudo tá funcionando certinho, mas se não tiver a gente vai ter ali a quinta e a sexta para ajeitar o que for necessário. Beleza? Então vou puxar essas duas agendas. M.

**Ronaldo Dias:** Boa. Eu vou só aproveitar também o fórum aqui, gente. Imagino que todo mundo recebeu o comunicado da Copa ali, né? A gente vai ter 2 horas do liberadas, tá? Então, é mais ou menos o período do jogo ali, provavelmente, tá? Mas quem quiser eh almoçar um pouco mais tarde, aí já fica pro jogo e volta depois. Ou quem quiser folgar direto à tarde, compensa depois, tá? E aí fica aqui, principalmente acho que pro Henrique, pro Renato.

  
  

### **00:03:44**

  

**Ronaldo Dias:** Se vocês quiserem dar uma descansada hoje aí, porque o final de semana foi mais intenso, ou se quiserem guardar uma folguinha pra emenda do feriado lá no dia 9, fica a sugestão aí também, tá? Para quem não tá par aí a gente teve, não foi um bop, foram vários bops na verdade, volta de freezing aí na na do datapr na sexta e no sábado e aí o pessoal de Contrax precisou atuar, tá? E o Renato e o Henrique fizeram a boa aí, representaram a gente junto com o Natã e com o Gabriel e resolveram aí as as buchas aí sem maiores percalços, tá? Mas então fica já a sugestão aí. Se vocês quiserem descansar, tem opções. Ou se vocês quiserem usar outro dia também para dar uma descansada, fica a critério de vocês, tá? Só para reforçar aí o convite do descanso. Belê? E valeu pela força aí pros dois aí, galera. Mar agradeceu também, tá? Eu tô aproveitando o meu e o dele aqui somado e repassando, tá? E outro recadinho, eu vou precisar apresentar, montar uma apresentação hoje. Então, talvez eu dou uma batida com vocês de orquestração eh do plano do teste Dub que vai o Maçã vai apresentar amanhã pro Forcano,

  
  

### **00:04:59**

  

**Gustavo Bertolino:** Что?

**Ronaldo Dias:** tá? Então eu vou rasconhar alguma coisa aqui e aí depois eu volto com vocês só para pegar um pitaco opinião, belê? Principalmente talvez datas, tá? Acho que aí provavelmente ele queira ter uma ideia disso aí. Acho que eu vou chutar algo do meu coração aqui, a gente alinha depois. É, só obviamente antes de passar paraa frente, tá? Faz minimamente sentido ali essas datas, tá bom?

**Tatiana Nogueira:** Eu quero ver isso aí também, tá?

**Ronaldo Dias:** Boa. Então, bora dele, gente. Alguém tem mais algum off topic antes do da dele? Boa. Então, vamos para dele que o dia mais curto que hoje tem Brasil, hein? E tão deixando a gente sonhar.

**Vinicius Rodrigues:** Boa. Eh, começar por mim. Eu tô trabalhando aqui nessa spike só para fazer a quebra de tesques que relacionados ali à aquela nova integração que a gente tem que fazer com documentoscopia manager e a política, né, ali para renda e residência. Eh, já tenho boa parte das tescas ali planejadas e logo mais já crio elas aqui no bo tá não são não são muitas tescas porque a estrutura básica ali que são que é o tópico e as casas SKS a gente já usa hoje para pro fluxo de identidade, tá?

  
  

### **00:06:59**

  

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** Go\!

**Gustavo Bertolino:** Ah, essa que tá com em code review, eu mandei já o PR para Prod, só para preparar ali a parte do front, pois não temos a lista de motivos ainda implementada no backend. E aí eu puxei esse mapeamento aí do backoffice para justamente mapear ali as tarefas de de backoffice a serem criadas no decisão assistida para mapear pelo a partir do nome que vai ser criado ali pelo pelo step de backoffice. Então, já tô vendo esse ajuste e tô vendo, já tô puxei ali a toda a parte de listagem de motivos para criar isso na LAP, tanto ali parte de banco de dados como também a estrutura inicial ali da listagem de motivos e a amarração que ela vai ter com o outro subrecurso ali de análises. É, como a gente tem um tempo mais apertado, eu já tô puxando isso meio que em paralelo.

**Vinicius Rodrigues:** Boa. Eh, Marcelinho, você pode falar, Luiz.

**Luiz Morais:** Eu acho que até para não estender o assunto outro momento, eh, acho que vale comentar que nesse ponto aí, eh, Vertolinho, o Gu trouxe hoje o protótipo e vai precisar dividir os motivos em renda fixa e em renda variável. Esse aqui já tá mapeado aí, eh, talvez tenha que incluir mais algum tipo de campo de propriedade para poder legar que tipo de renda ele é.

  
  

### **00:08:30**

  

**Luiz Morais:** Vai discutindo mais em direct.

**Renato Filippelli:** A Érica acho que já colocou essas informações também desses de renda nos motivos.

**Gustavo Bertolino:** É, mas mas já tá já tá com a estrutura ali, eu acho, ô Luiz. Então, tipo, seria um cadastro a mais ali dentro da estrutura que a gente já tem, né?

**Luiz Morais:** Isso ou um atributo a mais no cadastro de motivos. Vai dizer que o motivo, óbvio que isso aí vai trazer uma linguagem um micro pode contaminar. A gente vai em direto que conversa melhor aí, mas é naquela listagem de motivos que você falou que ia ter o post de cadastrar, de consultar, o cadutar,

**Gustavo Bertolino:** Tá,

**Luiz Morais:** tá?

**Gustavo Bertolino:** a gente pode ver no Assinc ali, mas se você puder colocar lá na na trad para ficar mais claro, aí a gente já vê o que que se se precisa fazer ou se não precisa.

**Renato Filippelli:** É,

**Luiz Morais:** Vou colocar

**Renato Filippelli:** acho, acho que em resumo a tá preparado para ter n operações assistidas, tá preparada para ter n possibilidades. a gente tava fazendo ali eh vistoria, se eu não me engano, mas os motivos ele já tá preparado por categoria, então já seria possível cadastrar renda e outros ali

**Luiz Morais:** e renda fixa,

**Renato Filippelli:** também.

  
  

### **00:09:41**

  

**Luiz Morais:** além de renda, além de renda e residência, eh, submotivo de renda, no caso aí, renda fixa e renda variada. É,

**Renato Filippelli:** Aí tem que ver aí.

**Luiz Morais:** eu vou colocar na É isso aí.

**Renato Filippelli:** A Érica fez o levantamento. Acho que vale a pena dar uma olhada no documento que ela fez ali, mas se eu não me engano tinha essa segregação.

**Luiz Morais:** Pronto.

**Erika Miwa Takahama:** Tem sim, tem de fixa e variável.

**Luiz Morais:** Eu vou colocar na massa. Vou colocar ela na tra porque a gente acabou de sair da cal aqui.

**Vinicius Rodrigues:** Boa. Então, sobre essa tesca aqui do Marcelinho, como ele saiu de férias, ele me pediu para dar continuidade aqui. Continuidade não, só eh fechar o PR ali quando tiver os approves. E e é isso, tá? que relacionado ali ao teste da que o Ronaldo comentou aí anteriormente. Eita, voltei.

**Renato Filippelli:** Não saiu não. Tá,

**Vinicius Rodrigues:** Olha só.

**Renato Filippelli:** você tá com

**Vinicius Rodrigues:** Deu, deu, deu, deu um pique de energia aqui.

**Renato Filippelli:** nós.

**Vinicius Rodrigues:** Boa. Vai lá, Mari.

  
  

### **00:10:52**

  

**Renato Filippelli:** Acho que a sua tela travou, talvez.

**Mariana Munari Sampaio:** Ja.

**Vinicius Rodrigues:** Ah, boa. Então deixa

**Renato Filippelli:** Tem alguma coisa acontecendo.

**Vinicius Rodrigues:** eu

**Renato Filippelli:** Oi,

**Mariana Munari Sampaio:** Na sexta eu finalizei aquela tarefa do redirecionamento para hub. Eu aproveitei e já subi também, já tava em produção. Aí eu aproveitei para dar uma revisão, uma revisada na no na tarefa do refinamento da hub V2. E aí hoje mais cedo eu mandei para vocês o PDF com resumo lá no canal. E aí eu também aproveitei e já poei já puxei a da migração dos componentes para pro novo design system. Aí eu tô vendo as documentações técnicas que tem os tutoriais e aí eu já inicio o desenvolvimento de fato.

**Vinicius Rodrigues:** p\*\*\*\*, mat.

**Mateus Alcova:** Boa. Acho que no meu lado aí não vai ter nada de tarefa no board, mas basicamente deu certo aqui a o backoffice de comprovante de residência. Eh, acabei ele agora e vou subir as PRs aqui. Tô pensando em separar em PRs menores. Ficou bem grande aqui as alterações.

  
  

### **00:12:27**

  

**Mateus Alcova:** E aí, Hugo, eh, eu criei, sabe aquele aquele componente do card de download? Eh, eu criei ele de uma forma que eh de uma forma reutilizável, sabe? E a gente chama de um pattern chamado composition, que você vai compondo ali o que você quer, sabe? E aí eu vou colocar no shared e aí é possível usar também se você quiser ali na hora,

**Gustavo Bertolino:** Você fala para pros anexos

**Mateus Alcova:** tá? no eh e não pros anexos no na

**Gustavo Bertolino:** ali,

**Mateus Alcova:** renderização dos do caso você vistoria, né? Como que chama o arquivo de vistoria? O PDF de vistoria,

**Gustavo Bertolino:** é o laudo,

**Mateus Alcova:** o laudo.

**Gustavo Bertolino:** mas eu não vou eu não vou apresentar ele no detalhe ali.

**Mateus Alcova:** Isso

**Gustavo Bertolino:** Eu vou o que a ideia é que se que ele fosse apresentado numa tab de documentos, não t de vistoria.

**Mateus Alcova:** não, tranquilo. Eh, aquela renderização do laudo, sabe? para você clicar e ser externo, né?

**Gustavo Bertolino:** Uhum.

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** É, aquilo vai ser genérico.

**Mateus Alcova:** mas é aquilo lá.

  
  

### **00:13:29**

  

**Gustavo Bertolino:** É,

**Mateus Alcova:** Isso, aquilo lá.

**Gustavo Bertolino:** aquilo vai ser genérico.

**Mateus Alcova:** Isso. Isso mesmo.

**Gustavo Bertolino:** Boa. Legal, cara.

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Aí dá pra gente pegar em qualquer outro outra tab ali que a gente queira renirizar, eh, mostrar o mesmo componente,

**Mateus Alcova:** isso.

**Gustavo Bertolino:** né?

**Mateus Alcova:** Eh, e é isso, pessoal, basicamente. E aí já vou iniciar o o refim aqui o de renda, basicamente para começar.

**Vinicius Rodrigues:** Renato.

**Renato Filippelli:** Não tô com nenhuma

**Vinicius Rodrigues:** Boa.

**Renato Filippelli:** tosca.

**Vinicius Rodrigues:** Por fim, o Kid.

**Tatiana Nogueira:** Mas espera aí, você vai puxar alguma coisa, Renato? Que que Ah,

**Renato Filippelli:** Não, eu tô mais em contra

**Tatiana Nogueira:** é verdade. Você falou, foi mal.

**Renato Filippelli:** agora.

**Thiago Kido:** É bom, essa tá code viw, ela já subiu, esqueci só ela de movimentar para dano, tá? E essa que tá em development é a integração lá do do BFP com documents para fazer o upload de documento, tá? Voltou nessas.

  
  

### **00:14:36**

  

**Vinicius Rodrigues:** Boa. Beleza. Mais algum ponto sobre o board, gente? Beleza.

**Ronaldo Dias:** Deixa eu só aproveitar então uma visão geral aqui, galera. Eh, referente ao componente vistoria, vocês estão confiantes da gente finalizar até amanhã e já começar a testar ou vocês acham que vai mais paraa frente ainda na

**Gustavo Bertolino:** É, eu não tô confiante, cara,

**Ronaldo Dias:** semana?

**Gustavo Bertolino:** até levantar um ponto assim de maneira geral sobre o que temos de tarefas ainda, né? Porque a gente tem um componente vistoria, tem os outros componentes ali das outras tarefas de decisão assistida. Ah, eu já tô puxando a estrutura ali de razão e motivos, mas tem toda a parte de orquestrador que, tipo, a gente precisa puxar aqui de alguma maneira. Aí, tanto é que eu nem focaria nessa parte de dame do do que o Marcelinho deixou, cara, porque senão não vai dar tempo assim de quarta-feira fazer esse primeiro teste aí.

**Luiz Morais:** E eu também tô com duas tesques aqui, esperando subir as coisas da lápis para poder liberar, ou seja, nós estamos com alguns bloqueios esperando.

**Vinicius Rodrigues:** Ô Gu, quando você fala orquestrador,

**Thiago Kido:** E a gente tá esperando aí,

**Vinicius Rodrigues:** ô, desculpa, pode falar, Kid, pode falar.

  
  

### **00:15:42**

  

**Gustavo Bertolino:** Quando eu falo orquestrador,

**Vinicius Rodrigues:** lá.

**Thiago Kido:** é que a gente tá esperando uma resposta da autovista também ainda sobre a questão lá do iframe, eles ficaram de, não sei se eles responderam, tá? Não tô em cópia do e-mail, mas também se vocês quiserem me colocar para eu cobrar lá, eu posso posso cobrar aqui.

**Ronaldo Dias:** Tá, eu não tô no contato também, mas posso até tentar ajudar est bloqueio aí. Eh, bom, acho que eu vou deixar o Renan falar, mas acho que era a parte do orquestrador, era a parte que você tava vendo, né, Vini?

**Vinicius Rodrigues:** Isso é quando o Go comentou restaurador, eu queria saber exatamente o que seria

**Gustavo Bertolino:** toda a quebra que de tarefas que o Marcelinho fez, né,

**Vinicius Rodrigues:** Yeah.

**Gustavo Bertolino:** para para aquela parte ali de o a partir da tarefa o orquestrador saber eh avançar ali aquela tarefa que foi atualizada, né, aquela tarefa do do backoffice.

**Vinicius Rodrigues:** Então, hoje já tá, já tá feito isso, tá? Eh, é porque esse, o, o fluxo de backofice ele é mais simples, né? Porque basicamente tem a tesque de coleta que quando completada dá dá início a tesque de backoffice, correto? Em síntese, é isso.

  
  

### **00:16:47**

  

**Vinicius Rodrigues:** Hoje o orquestrador ele já ele já faz isso,

**Gustavo Bertolino:** Uhum.

**Vinicius Rodrigues:** tá?

**Renato Filippelli:** Tem, mas tem outro Tem ajuste sim.

**Vinicius Rodrigues:** Go

**Renato Filippelli:** Ô, ô, Vini, a gente chegou a refinar semana

**Gustavo Bertolino:** É porque assim vai ter toda a estrutura de listagem de motivos que vai ser o novo subrecurso ali de de motivos.

**Renato Filippelli:** passada.

**Vinicius Rodrigues:** certo.

**Gustavo Bertolino:** Isso eh vai ser persistido na AP e o orquestrador precisa escutar,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** tipo, não só o step, mas também o motivo que tá vindo nele, né? Referenciado ali por ID.

**Vinicius Rodrigues:** ah, boa. Que aquele lance se descarta ou não? né?

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Ah,

**Gustavo Bertolino:** exatamente isso aí não foi nem iniciado.

**Vinicius Rodrigues:** perfeito. Tá.

**Gustavo Bertolino:** E tem e tem acho que umas oito tesques ali que o Marcelinho quebrou. Então assim, eu eu acho que a gente tem que priorizar isso do que pegar essa parte de dame ou apresentá-lo pro pessoal. Eu falaria: "Ó, pessoal, não vai dar para apresentar agora, tipo, a gente tá focado aqui nessas tarefas. Parte de crédito,

  
  

### **00:17:36**

  

**Gustavo Bertolino:** por exemplo, aquela aquela flag lá e acompanhamento." Aí o Renato até falou na sexta, ó, isso aí vai ficar com cartões e a gente nem vai olhar, mas acho, acho que a gente tem que eh dentro aqui do nossos das do nossas eh macrotarefas, essa parte orquestrador eu acho que a gente tem que eh pegar para pelo menos iniciar alguma coisa já, sabe?

**Renan Santos:** Boa. Eh, primeira dúvida do do Kido. Vocês estão me ouvindo bem?

**Ronaldo Dias:** Sim.

**Renan Santos:** Beleza.

**Ronaldo Dias:** M.

**Gustavo Bertolino:** Sim.

**Renan Santos:** Não responderam ainda, tá? Eh, a princípio é para ficar aquele i ponto. Vale testar com eles ali se colocar e ponto já tá funcionando, tá? Mas depois eu posso reforçar no e-mail lá. Eu acho que você não tava, não sei se já tava antes, Pido, mas eu não mudei a galera que tava no e-mail lá. Deveria ter chegado para você, mas a Tati tá lá também. Acho que a Érica também tá. Mas qualquer coisa eu cobro ele depois ali. Pode deixar que eu eu mando mais um porque eu já cobrei na semana passada, eles não responderam também, tá?

  
  

### **00:18:43**

  

**Renan Santos:** Então eu cobro mais uma vez ali. Sobre sobre a questão da lista de motivos, pessoal. Então dia 6, a gente tem uma entrega no dia 6. Essa lista de motivos, ela é obrigatória pro refluxo. Refluxo ainda não faz parte dessa entrega do dia se, então a gente não precisa se preocupar com os motivos, tá? Com marcar o motivo certo ali. O Mas o que que precisa ter? Ô, velho, pera aí, quase que eu apelei uma pessoa aqui só um pouquinho. Aí o o que que precisa dos motivos ali?

**Renato Filippelli:** Encosta aí. Ou encosta ou ou não fala.

**Renan Santos:** Oi?

**Renato Filippelli:** M.

**Renan Santos:** É que a mulher a mulher não tava atravessando. Na hora que eu cheguei perto, ela atravessou. Quase passei para mas enfim. Tá vivo, tá bem. Eh, prim mal. O o que precisa ter é a questão ali de se eu marcar pendência ou marcar rejeição da tarefa, o orquestrador saber que tem que rejeitar e quando aprovar a tarefa do backof o orquestrador seguir, tá? Isso precisa ter, que acho que é o que o Vini falou que já tá funcionando, tá?

  
  

### **00:19:41**

  

**Renan Santos:** Aí não sei o que que precisa de ajuste ali,

**Renato Filippelli:** É nós,

**Renan Santos:** mas não. A questão do refluxo ainda não precisa fazer agora, tá? Não é prioridade.

**Renato Filippelli:** Renan, mas para Mas para disponibilizar pro usuário preencher de novo, precisa ter a lista de motivos. Aí você tá falando que não é para ter tarefas pós rejeição de befice, é isso? Não vamos ter

**Renan Santos:** É, é tipo o que você diz que é fazer o usuário preencher de novo é o refluxo.

**Renato Filippelli:** agora.

**Renan Santos:** Isso não é para agora, tá? Não é não é prioridade pro dia 6 ali agora. Então a gente pode deixar para paraa sequência, tá? No dia 6 a gente vai entregar os três componentes novos, tá?

**Ronaldo Dias:** K

**Renan Santos:** vistoria, renda e residência. A gente ainda não tá entregando refluxo, que é alguém marcar ali que tem uma pendência e o usuário refazer por conta própria, tá?

**Renato Filippelli:** A rejeição vai

**Renan Santos:** Isso a gente ainda não tá não tá.

**Ronaldo Dias:** Eh,

**Renan Santos:** A rejeição vai descartar e a pendência também.

**Ronaldo Dias:** qualquer coisa que não for aprovação,

  
  

### **00:20:27**

  

**Renato Filippelli:** descartar.

**Ronaldo Dias:** qualquer coisa que não for aprovação,

**Renan Santos:** Isso é isso.

**Ronaldo Dias:** vai pro fall.

**Gustavo Bertolino:** Era

**Renan Santos:** Então,

**Renato Filippelli:** OK.

**Renan Santos:** só para ajudar na priorização, tá? Então acho que mais importante é ter outro componente funcionando, orquestrador saber não responder. Lista de motivos, estrutura de motivos ali, a gente vai fazendo a sequência agora, mas não é prioridade pro dia 6. E o refluxo mesmo, que é o que é o core lá do que o o épico que o Marcelinho trouxe pra gente ali de que ele refinou, esse também não é pro dia três, porque dele é o de fato o refluxo, tá?

**Gustavo Bertolino:** Então eu posso pegar uma lista mocada dentro lá do backf.

**Renato Filippelli:** Não vai ter ali.

**Gustavo Bertolino:** A

**Renan Santos:** É, não precisa nem colocar a lista, você pode deixar sem o modal,

**Gustavo Bertolino:** não.

**Renan Santos:** por exemplo, no primeiro entrega, a gente revisa ali como cocado e tá

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** Não, não vai existir,

**Luiz Morais:** Mas G trouxe hoje.

**Mateus Alcova:** não vai existir a pendência da IG.

**Gustavo Bertolino:** Não.

**Mateus Alcova:** Eu acho que é isso.

**Gustavo Bertolino:** E o reprovar também tem a tem o modal,

  
  

### **00:21:18**

  

**Luiz Morais:** É,

**Mateus Alcova:** Tem o modal. É.

**Gustavo Bertolino:** então não vai nem o É.

**Luiz Morais:** é esse reprovar o Gui trouxe hoje com requisito.

**Gustavo Bertolino:** Então aí a gente tem

**Ronaldo Dias:** É, eu acho que acho que a gente precisa do modal para pessoa poder descrever alguma

**Gustavo Bertolino:** que

**Ronaldo Dias:** coisa,

**Gustavo Bertolino:** é exato,

**Ronaldo Dias:** mas talvez o que não precise é esse select ou esse select pode vir com valor fixo de de

**Gustavo Bertolino:** porque assim e é isso

**Ronaldo Dias:** cara,

**Gustavo Bertolino:** que eu tô falando, tipo,

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** vai vir mocado fixo. Então assim,

**Ronaldo Dias:** É.

**Gustavo Bertolino:** isso a gente conseguiria fazer. E aí o orquestrador ele vai pegar o que já ele vai usar a estrutura que ele já tem, tipo, ó, vai escutar o o atualizar da tarefa, ele vai fazer alguma coisa ali do tipo, ah, eu vou eu vou pegar, atualizou a tarefa, atualizou o step também, o orquestrador escuta e a princípio ele não faz nada com isso. Tipo, o orquestrador vai simplesmente pegar o olhar o step e se ele precisa fazer hoje,

**Luiz Morais:** P sist, né?

**Gustavo Bertolino:** enviar pro fallar, ele vai fazer, eu acho, ele vai fazer apenas isso.

  
  

### **00:22:11**

  

**Gustavo Bertolino:** Pelo que eu entendi, o escopo pro dia se é isso. Então, a gente não mexe,

**Renato Filippelli:** Ó,

**Gustavo Bertolino:** a gente não mexeria nem na lista de motivos e nem na estrutura nova ali do orquestrador para refluxo.

**Renato Filippelli:** é aí responder no Vini e já tá pronto.

**Gustavo Bertolino:** Para que que o o orquestrador faz atualmente?

**Renato Filippelli:** Não teria o que pegar mesmo.

**Gustavo Bertolino:** Ele pega o step, olha e se precisa descartar ou se precisa fall. É isso, né?

**Vinicius Rodrigues:** E segue a mesma estrutura das outras das outras tes tor se o status da step de backofice for diferente de appro ele vai rejeitar no com a mesma estrutura que a gente tem paraas

**Gustavo Bertolino:** Tá,

**Vinicius Rodrigues:** outras steps. Yeah.

**Gustavo Bertolino:** tá. Agora é, agora eu fico mais tranquilo,

**Renan Santos:** você

**Gustavo Bertolino:** tá?

**Luiz Morais:** Então, só para você entender, pessoal, eh os próximos steps vão considerar apenas aprovado, reprovado e penciado. Não vamosão considerar os motivos. Nós vamos até exibir o motivo, deixar o usuário escolher o motivo até salvar o que ele escolheu, mas os próximos steps não vão utilizar isso por enquanto,

**Gustavo Bertolino:** Exato.

  
  

### **00:23:06**

  

**Luiz Morais:** né?

**Gustavo Bertolino:** O usuário que você fala o o analista do backoffice, certo?

**Luiz Morais:** É o consultor,

**Renato Filippelli:** Não teria nem a lista de motivos nesse

**Gustavo Bertolino:** É,

**Ronaldo Dias:** Isso.

**Gustavo Bertolino:** não teria tipo no no backend,

**Luiz Morais:** mas alguém trouxe o

**Renato Filippelli:** momento.

**Gustavo Bertolino:** mas teria uma coisa,

**Luiz Morais:** protó.

**Gustavo Bertolino:** alguma coisa mocada, alguma coisa fixa no front. Entendi. Eu entendo isso. Para,

**Luiz Morais:** Eu também.

**Gustavo Bertolino:** para apresentar esse modal aqui, a gente precisa de uma lista de motivos.

**Renato Filippelli:** Ela não vai funcionar na prática. Ela só vai depois do dia 6 que a gente vai priorizar toda a estrutura.

**Gustavo Bertolino:** Isso. Beleza.

**Renato Filippelli:** Mas por enquanto ela não vai ser nada,

**Gustavo Bertolino:** Tudo bem?

**Renato Filippelli:** ela vai ser uma informação solta.

**Gustavo Bertolino:** Tudo bem. Beleza.

**Luiz Morais:** até persistir para poder fazer consulta,

**Gustavo Bertolino:** É exato.

**Luiz Morais:** mas não vai interferir no fluxo refluxoir.

**Renato Filippelli:** Não vai persistir não.

**Gustavo Bertolino:** Vai persistir em análise.

  
  

### **00:23:44**

  

**Renato Filippelli:** Não tem nada, gente, de motivo.

**Gustavo Bertolino:** Não, tudo bem,

**Renato Filippelli:** Não teria nada para essa primeira entrega porque vai ter o rejeitado e o aprovado.

**Gustavo Bertolino:** Renato. Mas vai pers

**Renato Filippelli:** É só isso que a gente vai seguir o fluxo. Aí quando a gente for falar de fallback, a gente liga essas

**Ronaldo Dias:** É,

**Gustavo Bertolino:** É que assim,

**Ronaldo Dias:** mas ele vai ele vai salvar o observation.

**Gustavo Bertolino:** a gente tá persistindo na estrutura.

**Renato Filippelli:** pontinhas.

**Ronaldo Dias:** Acho que esse é o ponto.

**Gustavo Bertolino:** Isso,

**Ronaldo Dias:** Servix ele

**Gustavo Bertolino:** isso vai persistir em observations e no notes também,

**Ronaldo Dias:** salva

**Gustavo Bertolino:** tá?

**Renato Filippelli:** Boa.

**Gustavo Bertolino:** que é a estrutura que a gente isso o o subcurso,

**Ronaldo Dias:** isso.

**Gustavo Bertolino:** o novo subrecurso lá de motivos.

**Renato Filippelli:** Não.

**Gustavo Bertolino:** Não, isso aí perfeito. Aí quando você falou, Renato, não vai salvar, não vai salvar nesse nesse novo recurso, mas vai salvar em outros sobrecursos aqui já existentes.

**Renato Filippelli:** Não precisaria porque vai mudar, não vejo necessidade,

**Gustavo Bertolino:** É tipo,

**Renato Filippelli:** tá? Quanto menos é mais,

  
  

### **00:24:25**

  

**Gustavo Bertolino:** é que o notes a gente é isso.

**Renato Filippelli:** tá? Mas notes é outra coisa, eu tô falando de motivo só.

**Luiz Morais:** Agora o protótipo não tá aqui não. Ele trouxe com requisito de aparecer de e aí se a gente mudasse isso teria que mudar a

**Gustavo Bertolino:** Beleza.

**Luiz Morais:** questão da interface toda. Inclusive essa parte já fez já em residência.

**Ronaldo Dias:** Ah, mas a gente pode colocar na lista ali o selecione o motivo, coloca outros sempre,

**Erika Miwa Takahama:** Mas

**Luiz Morais:** É, já tá

**Ronaldo Dias:** sei lá, uma informação fixa. Aí a gente pensa qualquer coisa aqui que é transitório,

**Gustavo Bertolino:** É o que eu tenho mocado aqui no fronte é isso aqui,

**Ronaldo Dias:** né?

**Gustavo Bertolino:** ó.

**Erika Miwa Takahama:** não tem como a gente colocar algum tipo, não sei se vai ser descarte ou fallback, mas só colocar descarte do lead ou fallback para ser antiga, alguma coisa assim. Deixa só esse esse disponível,

**Tatiana Nogueira:** Não sei se eu colocaria porque o que é temporário,

**Erika Miwa Takahama:** não é?

**Tatiana Nogueira:** entendeu?

**Ronaldo Dias:** Ah, mas é essa aqui é temporário também.

**Erika Miwa Takahama:** fazer é quando chegar a lista vai tá tudo

**Tatiana Nogueira:** Ah, então tá bom.

  
  

### **00:25:14**

  

**Tatiana Nogueira:** de causar confusão lá pro time de formalização.

**Erika Miwa Takahama:** certo.

**Ronaldo Dias:** Eu eu colocaria o outro

**Renato Filippelli:** Pessoal, eu eu deixaria só o botão rejeitar,

**Erika Miwa Takahama:** Outro tirar o

**Ronaldo Dias:** menos ou esconde o campo.

**Renato Filippelli:** reprovar ali,

**Gustavo Bertolino:** M.

**Renato Filippelli:** fica claro.

**Erika Miwa Takahama:** campo

**Renato Filippelli:** Pendenciar deixa oculto por enquanto, mas só funciona aprovar e reprovar,

**Ronaldo Dias:** Так.

**Erika Miwa Takahama:** pode ser.

**Renato Filippelli:** porque é de fato o que tá acontecendo agora,

**Erika Miwa Takahama:** Mas aí eu acho que eh o campo de selecionar motivo também acho que eu sugeria de

**Renato Filippelli:** né?

**Erika Miwa Takahama:** esconder por enquanto. Então tá,

**Renato Filippelli:** concordo porque motivo não tá sendo levado em

**Erika Miwa Takahama:** pode ser.

**Renato Filippelli:** consideração.

**Erika Miwa Takahama:** Yeah.

**Ronaldo Dias:** Eu, nesse caso, eu deixaria o pendenciar também, esconderia o campo de motivo. O efeito é o mesmo.

**Renato Filippelli:** Acho que vai gerar mais dúvida, pelo menos nesse

**Ronaldo Dias:** Será?

**Renato Filippelli:** momento, porque na prática é o que ele tá fazendo, né? Ele vai conseguir rejeitar o problema.

  
  

### **00:26:02**

  

**Tatiana Nogueira:** O bom é que a gente já vaiando dados aí, né?

**Ronaldo Dias:** Não entendi,

**Renato Filippelli:** Desculpa,

**Ronaldo Dias:** Tati.

**Renato Filippelli:** Tati,

**Gustavo Bertolino:** Não,

**Renato Filippelli:** não

**Gustavo Bertolino:** não entendi.

**Ronaldo Dias:** M.

**Erika Miwa Takahama:** Eh, eu acho que eu entendi o ponto da Tati.

**Gustavo Bertolino:** Ja.

**Erika Miwa Takahama:** Talvez seja interessante mesmo,

**Renato Filippelli:** entendi.

**Erika Miwa Takahama:** porque pelo menos quando chegar, como essa esse primeiro campo de notas para operação creditas vai ficar salvo no notas, quando chegar, sei lá, se tiver fallback ou descarte, a gente vai ter o histórico do que aconteceu com esse lead, pelo menos.

**Renato Filippelli:** Mas eu não entendi qual a informação que a gente tá falando.

**Gustavo Bertolino:** Алиста

**Tatiana Nogueira:** Temar.

**Erika Miwa Takahama:** é de não de manter o botão penciar e

**Tatiana Nogueira:** M.

**Renato Filippelli:** Ainda não

**Erika Miwa Takahama:** reprovar eh disponível ali embaixo sem o motivo selecionado,

**Renato Filippelli:** entendi.

**Erika Miwa Takahama:** tipo sem esse campo de motivo, mas só com esses dois campos de baixo, porque aí a operação consegue vir aqui e falar porque que foi recusado, qual porque foi repnenciado pra gente ter como histórico.

**Gustavo Bertolino:** Mhm.

  
  

### **00:26:52**

  

**Renato Filippelli:** É que esse histórico não vai ser na prática, né? Porque a gente não vai penciar. Esse é o ponto. Mas tudo bem, vocês decidem. Para mim não faz sentido, mas tudo bem.

**Tatiana Nogueira:** Não, eu sei, mas quando chegar no fallor que pegar, ele vai saber: "Ah, ele não seguiu porque pendou tal coisa". Então, quando ele falar com o cliente, ele já sabe como direcionar se para evitar e uma nova pendência na esteira nova, entendeu? Na esteira atual.

**Renato Filippelli:** Não é tendência para mim. Fallback é rejeição, mas tudo

**Tatiana Nogueira:** Não,

**Renato Filippelli:** bem.

**Tatiana Nogueira:** mas assim, hoje tendência vira um fallback, porque eu não tenho como tratar na esteira atual, na caramba, na esteira nova. A pendência deveria ser tratada continuar na esfera nova, que é o que a gente vai construir lá, o refluxo,

**Renato Filippelli:** Exato.

**Tatiana Nogueira:** corrigir.

**Renato Filippelli:** Eu liberaria só quando a gente tivesse isso. Por enquanto é uma rejeição.

**Tatiana Nogueira:** a gente cair na esteira atual,

**Ronaldo Dias:** que

**Tatiana Nogueira:** eh, o consultor vai saber o que aconteceu.

  
  

### **00:27:49**

  

**Ronaldo Dias:** é que eu acho que, Renato, talvez o que pode gerar confusão é que talvez o consultor não queira reprovar a tarefa, o analista não queira reprovar a tarefa, porque esse são estranho reprovar, deveria ser uma pendência. Então, talvez é melhor ter o pendência, ainda que não tenha um motivo e que não funcione do que não ter. Mas aqui é a gente tá especulando o comportamento do usuário, tá? Que é um usuário interno que a gente pode treinar e pode explicar qualquer coisa aqui que tem uma tendência de funcionar. É diferente de um usuário externo. Então eu acho que é melhor ir pelo menor esforço, tá? E aí a gente explica. Acho que é isso.

**Tatiana Nogueira:** Boa.

**Ronaldo Dias:** garante que a informação de como funciona tá fluindo.

**Tatiana Nogueira:** É um argumento que o Ronaldo tem usado, que eu gosto bastante. Agora tem que ser funcional, gente. Tipo, a gente tá com prazo curto, né? Tem que ser funcional e enfim. Eu gostaria de manter o penciar, mas a depender do esforço a gente pode discutir.

**Luiz Morais:** sobre esforço, por exemplo, resência já tá até pronto. Eu vou replicar bem fácil pra renda, então seria mais. Posso retirar agora para mim do que do que deixar tirar o Penciar ele é mais exposo já que já tá pronto aqui.

  
  

### **00:29:00**

  

**Gustavo Bertolino:** Exato.

**Tatiana Nogueira:** Então vamos manter.

**Ronaldo Dias:** Boa,

**Tatiana Nogueira:** Boa.

**Ronaldo Dias:** gente.

**Tatiana Nogueira:** Aí pessoal, só compartilhando que essa semana aí, Érica, até para não esquecer, a gente vai puxar um treinamento com um time de formalização ali. É, não sei se você já puxou, Érica, senão não esquece de agendar para mostrar ali o portal de operações, como ele vai funcionar e tal, para eles já se prepararem.

**Erika Miwa Takahama:** Eles puxaram para quarta-feira às 11 horas.

**Tatiana Nogueira:** Ah, é verdade. Então vamos com o botão de prendenciar,

**Gustavo Bertolino:** Eu

**Tatiana Nogueira:** Érica.

**Ronaldo Dias:** botão de pendiciar e a gente vamos lá,

**Tatiana Nogueira:** Ah.

**Ronaldo Dias:** só pra gente bater o martelo aqui, a gente esconde o select ou a gente coloca um motivo fixo outros ou qualquer coisa parecida,

**Gustavo Bertolino:** prefiro deixar um motivo fixo porque aí a gente não mexe também nessa nesse esconderdeiro aqui,

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** Então vamos manter um outro motivo,

**Luiz Morais:** também.

**Ronaldo Dias:** qualquer coisa genérica por enquanto. Se tiver um nome melhor, Érica, vai aceitamos sugestões também,

**Tatiana Nogueira:** Não, vamos vamos fechar.

**Ronaldo Dias:** tá?

  
  

### **00:29:59**

  

**Tatiana Nogueira:** Isso aí já tinha que tá fechado, pode ser outros.

**Erika Miwa Takahama:** Pode ser. Yeah.

**Tatiana Nogueira:** Fechou.

**Ronaldo Dias:** Então fechou.

**Tatiana Nogueira:** Yeah.

**Ronaldo Dias:** Boa, gente.

**Gustavo Bertolino:** Ah, eh,

**Ronaldo Dias:** Eh,

**Gustavo Bertolino:** a parte de anexo vai entrar pro dia 6 já.

**Ronaldo Dias:** subiu um anexo. Ela é necessária para contornar algum caso,

**Tatiana Nogueira:** lembrar.

**Gustavo Bertolino:** Isso.

**Tatiana Nogueira:** É,

**Ronaldo Dias:** né?

**Tatiana Nogueira:** é

**Renan Santos:** O anexo é necessário para todo praticamente ali,

**Tatiana Nogueira:** de

**Renan Santos:** tá? Eh, mas acho que é mais pro Vitoria, porque Vitoria vai ser anexado manualmente, né? Agora então precisa ter o laudo adensado lá, tá?

**Tatiana Nogueira:** não dá na aba de vistoria, não dá para anexar lá, né?

**Gustavo Bertolino:** É, a gente decidiu que vai ter uma aba à parte aqui de documentos para reaproveitar um componente que já existe para fazer esses anexos e listar também os arquivos ali para serem acessados.

**Ronaldo Dias:** Ja.

**Tatiana Nogueira:** É, mas futuramente quando for automatizado vai subir na aba de vistoria Laudo não

**Ronaldo Dias:** Não,

**Tatiana Nogueira:** vai sempre no

**Gustavo Bertolino:** Podemos subir,

  
  

### **00:31:01**

  

**Ronaldo Dias:** acho que aqui poderia

**Gustavo Bertolino:** podemos subir, mas a ideia é que fique centralizado nessa aba de documentos.

**Tatiana Nogueira:** documento. Então tá bom. É,

**Ronaldo Dias:** é

**Tatiana Nogueira:** então precisa porque senão não vai conseguir concluir a tarefa de vistoria. M.

**Ronaldo Dias:** o que dá pra gente fazer aqui, talvez eu sei que tem um protótipo tá mais bem definido ali. É, o que a gente pode fazer é talvez o mais simples do simples pra gente poder ligar no dia 6 e depois a gente volta e estrutura o layout. Tipo, bota um botão simples, abre o o de arquivo do navegador mesmo, sobe e a gente depois coloca a estrutura bonitinha ali com layout, como deveria ser, só pra gente não perder o time do dia 6,

**Gustavo Bertolino:** É, eu não eu não eu não queria desvirtuar do que a gente já alinhou lá,

**Ronaldo Dias:** não sei o que vocês acham.

**Gustavo Bertolino:** tipo, na semana passada, que foi um vai e volta do caramba. E aí a gente decidiu, vai usar essa essa tab de documentos para ser mostrada aqui também na nas na tela de decisão assistida aqui como um todo. E aí a gente vai ter um botãozinho ali de anexar e também vai ter uma listagem dos documentos anexos.

  
  

### **00:32:05**

  

**Ronaldo Dias:** Ah, a listagem já existe,

**Gustavo Bertolino:** Eu só não queria isso justamente por isso,

**Ronaldo Dias:** né? A listagem já existe, né? Tá,

**Gustavo Bertolino:** porque a gente reaproveita esse componente já implementado,

**Ronaldo Dias:** tá.

**Gustavo Bertolino:** tá?

**Ronaldo Dias:** é que visualmente o upload do documento ele tá ele ele tá mais bem estruturado. Acho que ele mostra progresso do envio, ele tá ele tá mais bacana, não tá? Eu lembro de ter visto a interface.

**Gustavo Bertolino:** Eh, eu

**Erika Miwa Takahama:** Ele tá usando um componente de upload.

**Ronaldo Dias:** É,

**Erika Miwa Takahama:** Sim.

**Ronaldo Dias:** então tipo, talvez eu acho que dá pra gente ir no meio do caminho aqui, tá? Acho que ter a aba sim, um botão para envio simples que abre só o upload do navegador, fica meio sem feedback mesmo, meio rudimentar. E aí a gente já na sequência estrutura isso, tá? Só pra gente não perder o timing, tá? Mas se der para fazer, perfeito. É que eu tô tentando encurtar aqui, tá?

**Gustavo Bertolino:** Ô, ô, ô, ma. Aí você tá puxando essa parte, né, do

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** anexo,

**Mateus Alcova:** eu tô correndo para entregar o de residência e e renda o quanto antes.

  
  

### **00:33:05**

  

**Mateus Alcova:** Aí eu tô tentando ter uma sobra para pegar isso,

**Gustavo Bertolino:** tá?

**Mateus Alcova:** sabe?

**Gustavo Bertolino:** Então vamos tentar se dividir melhor aqui. Eh,

**Mateus Alcova:** Aham.

**Gustavo Bertolino:** eu posso pegar essa de listagem de motivo de essa parte do do da tab do anexo, porque dado que a gente não tem a listagem, a gente não não vai precisar da listagem ali no backend por enquanto, eu posso pegar essa parte do da tab ali de anexos, porque o Kiddo tá tocando ali o upload em paralelo, né, do a parte do back end ali. poderia pegar essa tab de de documentos para anexar enquanto você toca a parte de de residência aí,

**Mateus Alcova:** Tá. Eh, residência já vai para code review. Eu vou mais renda mesmo da Igor.

**Gustavo Bertolino:** tá? Mas de qualquer forma você vai est focado nessas tarefas de backoffice,

**Mateus Alcova:** Beleza.

**Gustavo Bertolino:** né? Não no componente de anexo, certo?

**Mateus Alcova:** Isso é,

**Gustavo Bertolino:** É,

**Mateus Alcova:** eu tenho que finalizar os dois antes,

**Gustavo Bertolino:** então tá,

**Mateus Alcova:** o antes. Isso

**Gustavo Bertolino:** tá, é, então alguém precisa pegar essa parte anexo, eu poderia pegar

  
  

### **00:33:57**

  

**Mateus Alcova:** mesmo.

**Gustavo Bertolino:** Ja.

**Ronaldo Dias:** Boa, Renato. Co?

**Renato Filippelli:** Eh, só um ponto, a gente tá muito focado aqui em vistoria e os outros componentes. Tem alguma coisa diferente que a gente precisa alinhar? Por exemplo,

**Mateus Alcova:** Eh,

**Tatiana Nogueira:** res.

**Mateus Alcova:** tem

**Renato Filippelli:** deixa eu deixa terminar, desculpa. Por exemplo, eh, a gente vai atualizar os dados da pessoa nesse momento, quando tem um comprometido de endereço diferente do que foi preenchido na proposta ou a renda. É, é entrega isso também para para o dia 6, só levantando esse ponto pra gente ficar

**Tatiana Nogueira:** Eu acho que isso entra como refluxo,

**Renato Filippelli:** lendo.

**Tatiana Nogueira:** porque hoje quem faz esse vai fazer esse papel inicialmente é o analista e aí ele não vai ter a opção de edição ainda.

**Renato Filippelli:** Então ele cai na jornada antiga por hora.

**Tatiana Nogueira:** É. M.

**Renato Filippelli:** Boa. Não faz sentido. E aí a gente consegue de fato aqui a gente vai ser cara crachar, né? Nesse momento não vai ter nenhuma ação e não vai possibilitar fazer nada. Acho que em resumo isso aí, pessoal.

  
  

### **00:35:07**

  

**Renato Filippelli:** Eh, desculpa, Mate ia falar, o Luiz também sobre isso.

**Luiz Morais:** A sua pergunta conecta mais no que o Mat tá fazendo.

**Renato Filippelli:** Faz sentido?

**Gustavo Bertolino:** Угуm.

**Luiz Morais:** Se você quiser passar aí depois você falando

**Mateus Alcova:** Não fala aí, Luiz. É, eu acho que eu falei, depois eu trago pro meu ponto.

**Luiz Morais:** eh não é só para trazer que deixando para depois essa questão dos motivos do o motivo envolve mais outras coisas. internos aí. Aquela questão de de razão, acho que também cai, né,

**Gustavo Bertolino:** É, tipo,

**Luiz Morais:** Gustavo?

**Gustavo Bertolino:** toda aquela estrutura que a gente tava prevendo de conversar com a com o backend, a gente tipo não vai precisar pro dia se. Então, é basicamente o modal ali pegando uma lista fixa, que é no caso só outros motivos. E se o cara colocar algum comentário ali no comentário externo, vai pro vai para notas ali, pro painel de notas que vai que por sua vez persiste lá em notes. É, tão somente isso.

**Luiz Morais:** Boa. Só para vocês entender, pessoal, internamente naqueles motivos tem mais outras duas coisas, então vai cair também até aquelas tescas que eu falei que tinha duas tesques bloqueadas esperando a entrega do orquestrador.

  
  

### **00:36:15**

  

**Luiz Morais:** Então que bom que vai vai cair também, vai ficar pra segunda fase e eu vou ficar liberado mais cedo, então vou vou direto para replicar a renda, para ficar mais fácil replicar a renda com o que já tem em residência, já tá o PR lá, só não abrir porque tava aguardando o outro PR e eu vou ficar liberado mais cedo.

**Renato Filippelli:** M.

**Luiz Morais:** Qualquer coisa tiver, eu posso dar

**Renato Filippelli:** aqui.

**Gustavo Bertolino:** Ó, por exemplo, a parte de anexo,

**Luiz Morais:** uma

**Gustavo Bertolino:** vocês estão prevendo alguma coisa diferente pro comportamento padrão, que é tipo bater em documents e persistir lá essa parte de anexo?

**Luiz Morais:** Eu acho que era a mesma coisa. A gente discutido, né, Mateus? E a gente tava muito focado nos componentes, na exibição, mas eu acho que vai ficar a mesma coisa. Que que você acha?

**Mateus Alcova:** Sim. Eh, eu acho que vai ficar a mesma coisa assim. Eh, eu tô pensando aqui, Luí, no que você trouxe agora e você fica no livre agora, que daria para fazer, mas depois a gente pode se reunir e trocar uma ideia

**Tatiana Nogueira:** Era isso que eu ia sugerir,

**Mateus Alcova:** melhor.

**Tatiana Nogueira:** ma ver com ele, porque de repente você repassa de volta para ele, você ajuda o Gustavo.

  
  

### **00:37:19**

  

**Mateus Alcova:** Exatamente. Eh, isso que eu pensei agora. você faria o que eu fiz ali em residência e enquanto a gente vai para parte de anexos aí e documentos que ficou.

**Luiz Morais:** É só ponto. Eu vou ficar livre mais ou menos à tarde pro meio pro final da tarde porque agora só vou ter mais uma tesqu mais ou menos, mas vai ser lá pro meio da tarde.

**Gustavo Bertolino:** Beleza. De qualquer forma, eh, dá para fazer o que o MAT, eh, sugeriu, tá?

**Mateus Alcova:** Eh,

**Vinicius Rodrigues:** p\*\*\*\*.

**Mateus Alcova:** eu tenho um ponto eh rapidinho. O de renda ele tem uma diferença que vai ter todos os os as comprovações de renda do cliente. O consultor vai abrir cada uma ali e vai atualizar a renda dele também, né, Luiz? Se quiser trazer um ponto sobre isso aí, que aí eu acho que vai, a gente vai ter que atualizar em person.

**Renato Filippelli:** Agora não vai atualizar,

**Mateus Alcova:** Isso,

**Renato Filippelli:** Mat. É o que a gente tava falando.

**Mateus Alcova:** entendi.

**Renato Filippelli:** É só numa próxima fase.

**Mateus Alcova:** Ah, tá, tá. Então, até isso também

**Renato Filippelli:** É assim, aí se a gente conseguir antecipar é diferente,

  
  

### **00:38:24**

  

**Mateus Alcova:** sai.

**Renato Filippelli:** tá? Acho que o ponto principal é a gente conseguir entregar o que a gente tá propondo no dia 6. Tendo entregue as coisas, já dá para antecipar algumas outras coisas. Mas nessa visão,

**Mateus Alcova:** Sim.

**Renato Filippelli:** tá? M.

**Mateus Alcova:** O problema é que essa antecipação ela também é um puxadinho, né, essa renda, porque seria no futuro também é ideal já ter uma TEB com alterações que ele pode fazer, né? É isso.

**Tatiana Nogueira:** É, eu vou na reunião que a gente tá atrasada aqui, eu quero apresentar para vocês o planejamento de Q3. Tá tudo para Q3,

**Mateus Alcova:** Entendi.

**Tatiana Nogueira:** pessoal, que é agora que é o julho.

**Gustavo Bertolino:** Так.

**Luiz Morais:** rapidinho, antes de você entrar nesse outro assunto, só fazer mais uma pergunta sobre renda. Então pessoal, não vai atualizar porque a estão falando que atualizar em personá. Eh, mas também não vai exibir nada no front. A gente vai simplesmente tirar esse componente novo que não tá nesse protó, porque era em campinho onde a pessoa colocava lá a renda, o valor mesmo da renda. Vai simplesmente sair, né, também ainda do fronte e tudo.

  
  

### **00:39:28**

  

**Mateus Alcova:** Isso,

**Luiz Morais:** Infel.

**Mateus Alcova:** isso, Luiz.

**Luiz Morais:** Muito bem.

**Mateus Alcova:** É isso aí.

**Luiz Morais:** Valeu, obrigado,

**Mateus Alcova:** Sairia

**Vinicius Rodrigues:** Boa. Eh,

**Mateus Alcova:** também.

**Vinicius Rodrigues:** só para ficar alinhado também na parte de back, tá? Eh, haverá mudanças também no orquestrador para acomodar as mudanças ali de renda e de renda e residência, porque agora mudou um pouco a como é de vistoria, né? Vistoria tem coleta e backoffice. Renda e residência tem coleta, análise automática e backoffice. Então a gente precisa fazer essa alteração no orquestrador para acomodar essa tese aqui de de de análise, onde o backoffice ele ele só é criado como pending se a se a análise automática da GR zone. Então a gente tem que fazer essa parte ali no orquestrador. Do lado do Auto Lance, a gente é o que a minha Spike tá fazendo justamente isso, que é acomodar a a análise de deoscopia managing mais a política. Essa parte é tranquila, só o orquestrador que como ele é um pouco mais complexo que vai exigir ali um pouco mais de tempo para ser feito, tá? Então, pensando em prazo, assim, se tudo der certo, talvez a gente consiga finalizar as implementações até o fim do dia de amanhã para conseguir testar o fluxo completo, tá?

  
  

### **00:40:49**

  

**Vinicius Rodrigues:** Mas eh isso pensando que eu vou est focada 100% aqui nesse assunto, tá? Aí que mais tarde a gente vai ter uma conversa ali sobre o projeto Dame e toda essa questão. Então, principalmente, Ronaldo, que você tá mais à frente ali, aí tem que saber que se meu foco tiver total nesse nesse assunto aqui da da do back end, vai dar certo. A gente talvez consiga cumprir o prazo, mas aí que talvez com dame já fica um pouco mais apertado, tá?

**Tatiana Nogueira:** É para

**Ronaldo Dias:** Tá.

**Vinicius Rodrigues:** Eh,

**Tatiana Nogueira:** postergar

**Ronaldo Dias:** Eh, eu não sei o quanto temos margem ali com o Forcano para para postergar. O time tá ruim dele ter pedido isso para amanhã,

**Tatiana Nogueira:** apresentação. Ok.

**Ronaldo Dias:** tá? E chegou pra gente na sexta, tá, galera? Então assim, tá tá em cima mesmo, tá? Eh, o que eu posso tentar fazer é eu tento focar aqui e só pego um OK com vocês se faz minimamente sentido. Tipo, eu paro vocês meia horinha só para pegar um feedback, tá? Mas se a gente conseguir manobrar, vou vou dar uma provocada com maçã, tá?

**Vinicius Rodrigues:** Sim,

**Ronaldo Dias:** Mas não sei o quanto tem de margem,

  
  

### **00:41:48**

  

**Vinicius Rodrigues:** sim, sim. É,

**Ronaldo Dias:** não.

**Vinicius Rodrigues:** acho que o alinhamento que temos é aquele que o Marcelinho passou ali no fim da sexta, né? Eh,

**Ronaldo Dias:** É.

**Vinicius Rodrigues:** acho que depois daquela cal a gente, eu tive uma outra com o Marcelinho, talvez ali ele ele tem ele tenha passado mais detalhes de como funciona aquela implementação, de como o Dame eh vai funcionar ali na prática. Então, a gente pode fazer um novo realinhamento até para você ter uma visão melhor de prazo, né, de como que a gente poderia eh dar continuidade nessa implementação. No.

**Ronaldo Dias:** Boa. É, eu vou tentar mais pensar numa explicar o que a gente tá fazendo mais no detalhe e numa quebra possível de valor, tá? E aí depois eu bato com vocês aí o talvez esse papo de meia hora pode ser só pra gente bater um um chute de mais ou menos quando a gente estaria vendo esses pontos, quanto tempo a gente levaria, tá? Meio que um roadmapzinho, alguma coisa assim, tá?

**Tatiana Nogueira:** Boa.

**Ronaldo Dias:** M.

**Tatiana Nogueira:** Aí, só para fechar aqui, ter 10 minutos lá para apresentar para vocês o planejamento, eh, só para vocês entenderem o que tá por trás de tudo isso, tá gente? A gente quer trazer novos perfis paraa nova paraa arquitetura nova.

  
  

### **00:42:59**

  

**Tatiana Nogueira:** Eh, e agora em a partir de julho é uma pegada de expansão. Então, tipo, perfil ouro, a gente quer expandir dos que a gente vai trazer agora, vistoria, renda, residência, a gente vai colocar um pouquinho, mas estando tudo certo, a gente também já pensa expandir eles. E aí assim, eh, o fluxo de fallback ele é um paliativo, então não é pra gente implantar uma coisa para todo mundo cair em callback.

**Gustavo Bertolino:** O sea,

**Tatiana Nogueira:** Então, por isso que a parte de refluxo se torna importante logo na sequência pra gente parar de ficar jogando para fall, né? Porque nós o fall é do que eu jogar para esteira atual, né? Então a gente tem esse desafio de expandir, de começar a trazer agora em massa mais clientes na nova esteira e então os componentes são muito importantes e na sequência o refluxo, tá? Mas fechou, gente. Acho que a gente tá no bom caminho aqui. Teve essa intermitência aí da gente ter que ajustar, adaptar o fluxo, né? Mas eh, enfim, paraas próximas a gente tenta deixar mais redondo para ficar evitando esses vai e vens, mas acho que a gente não teve muito como fugir desse vai e vem dessa vez, porque foi imprevisto que apareceu no meio do caminho, a gente teve que eh adaptar aqui a experiência, mas agora não vamos mudar. Beleza, papai. Eu quero andar. Obrigada, gente. Boa semana e bom jogo para quem for assistir. Falou.

**Erika Miwa Takahama:** Valeu,

**Gustavo Bertolino:** Valeu,

**Erika Miwa Takahama:** pessoal.

**Henrique Luiz Sousa:** Valeu,

**Vinicius Rodrigues:** Até mais.

**Mateus Alcova:** Valeu,

**Luiz Morais:** Valeu,

**Mateus Alcova:** galera.

**Luiz Morais:** pessoal. M.

**Vinicius Rodrigues:** Так.

**Mateus Alcova:** Prosimo.

  
  

### **A transcrição foi encerrada após 00:44:33**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
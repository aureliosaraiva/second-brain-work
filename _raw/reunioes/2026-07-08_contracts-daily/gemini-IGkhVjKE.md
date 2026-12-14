# **ð Observações**  

 jul. 8, 2026

## **\[Contracts\] Daily**

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://calendar.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjA3MDhUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?usp=drive_web&tab=t.fl00ia75r0k7) 

  
  

### **Resumo**

Discussão sobre resolução de incidentes técnicos, definição de escopo para nova release e estratégias de migração.  
  
**Resolução de incidentes técnicos**  
Falhas no processamento de 100 contratos foram mitigadas com ajustes em índices e filas de mensagens. Equipes optaram por resolver incidentes internamente sem formalizar abertura de processo oficial.  
  
**Definição do escopo release**  
Ficou decidido que a release da versão 3 será focada exclusivamente na experiência de assinatura em tela. Esta decisão visa otimizar a entrega finalizada no ambiente de testes.  
  
**Estratégias de migração técnica**  
O planejamento incluiu a transição para nova estrutura de contratos e a virada dos fluxos para a versão 3 do Webhook. Monitoramento contínuo foi recomendado para validar a estabilidade.

  
  

### **Próximas etapas**

  - \[Samuel\] Tratar Contratos: Executar o reprocessamento de itens represados durante o período da tarde. Analisar dados para verificar se existem problemas reais.
  - \[Renata Dias Batista\] Criar Guia Migração: Adicionar passo a passo para novos pontos de contato e gravar vídeo de demonstração local. Produzir materiais de apoio para a experiência de assinatura na tela.
  - \[Guilherme Malinski\] Atualizar Detalhes: Registrar informações sobre a nova estrutura de auto equity no épico e compartilhar a planilha. Organizar as próximas atividades conforme alinhado.
  - \[Renato Filippelli\] Comunicar Virada: Informar os detalhes sobre a versão 3 do webhook no canal apropriado. Compartilhar o plano de ação com a equipe.

  
  

### **Detalhes**

  - **Problemas de processamento e investigações em curso**: Natan Rodrigues De Oliveira relatou a resolução de problemas no processo de assinatura, mencionando cerca de 100 contratos represados na fila de DLQ e dificuldades no fluxo de cartões ([00:04:24](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.p6xmlqf5k3fr)). Para mitigar a lentidão no processamento, que apresentava consultas de banco de dados levando quase um minuto, foram implementadas correções de índices e ajustes no envio de mensagens via SQS. Samuel assumiu a responsabilidade pelo reprocessamento dos contratos acumulados na DLQ durante a tarde, enquanto Natan Rodrigues De Oliveira segue com as otimizações de busca ([00:05:34](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.eem5ogeaq1pu)).
  - **Discussão sobre abertura de BOP para incidentes**: Renato Filippelli questionou se a unidade de negócios (BU) sofreu impacto devido aos contratos acumulados e sugeriu a abertura de um BOP para garantir visibilidade e métricas sobre o processo ([00:06:48](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.diveqcy6isoc)) ([00:08:35](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.4ozad7bxkbkv)). Henrique Luiz Sousa e Natan Rodrigues De Oliveira argumentaram que o problema foi antecipado e tratado internamente para evitar que se tornasse um incidente oficial, considerando que não houve impacto externo crítico até o momento ([00:07:52](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.hw46h4blcoim)). A equipe concluiu que, embora a abertura de um BOP seja válida para casos críticos, continuará avaliando internamente a necessidade de formalização com base no impacto real para outras áreas ([00:08:35](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.4ozad7bxkbkv)).
  - **Release do epic da Click Sign V3**: Natan Rodrigues De Oliveira consultou a equipe sobre a necessidade de uma release completa para a atualização da Click Sign V3. Ficou definido em conjunto com Guilherme Malinski e Renata Dias Batista que a release deve focar apenas na experiência de assinatura em tela, que já está finalizada em ambiente de staging ([00:11:02](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.a4s3rfyjzrgy)).
  - **Planejamento de migração e documentação**: Guilherme Malinski detalhou o roteiro de trabalho, incluindo a migração da orquestração para a nova estrutura de contratos, a adaptação do fluxo de consignado e a descoberta de funcionalidades para o ambiente "home". Natan Rodrigues De Oliveira sugeriu a criação de um guia de migração para os novos endpoints de contratos e o uso de um vídeo demonstrativo para promover a nova funcionalidade de assinatura em tela ([00:13:17](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.z6692vvrdvym)).
  - **Progresso no backoffice e assinatura automática**: Maicon Barbosa Fiuza relatou estar retestando a funcionalidade de assinatura automática após ajustes baseados em inputs recebidos de Igor, pendente de validação em staging antes da subida oficial. Natan Rodrigues De Oliveira organizou o fechamento de épicos relacionados à Click Sign V3 e revisou o status de tarefas pendentes no board com a equipe ([00:15:36](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.o8ymrt3wfact)).
  - **Migração para o Webhook V3**: Renato Filippelli propôs a virada de todos os fluxos para a versão V3 do Webhook no período da tarde, destacando que os testes realizados em staging com as áreas de estruturação e benefícios foram bem-sucedidos. Guilherme Malinski validou a estratégia, e Henrique Luiz Sousa recomendou realizar a mudança no início da tarde para permitir monitoramento contínuo antes do feriado ([00:17:32](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.juqozlxiqdm5)). Natan Rodrigues De Oliveira levantou preocupações sobre a entrega de SMS, mas Renata Dias Batista esclareceu que o comportamento observado pode estar relacionado a uma flag no banco de dados que evita o envio redundante de notificações ([00:18:50](https://docs.google.com/document/d/1ycIoPoi_1lNFPuB9M4Q06TlOPFzNDQOyb4sIGkhVjKE/edit?ouid=108913238464406425154#heading=h.12rg4e3te58y)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=KxzI9iVUbK431BvDq9DFDxISOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 8, 2026

## **\[Contracts\] Daily - Transcrição**

### **00:00:08**

  

**Renato Filippelli:** Haz

**Natan Rodrigues De Oliveira:** E aí, Renato? Bom demais.

**Renato Filippelli:** อ

**Henrique Luiz Sousa:** Senhores, muito bom dia.

**Renato Filippelli:** Ho.

**Henrique Luiz Sousa:** Ja.

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** E bom

**Natan Rodrigues De Oliveira:** Bom

**Maicon Barbosa Fiuza:** dia.

**Natan Rodrigues De Oliveira:** dia.

**Renata Dias Batista:** Bom dia,

**Henrique Luiz Sousa:** Bom dia,

**Maicon Barbosa Fiuza:** Bom

**Natan Rodrigues De Oliveira:** Bom dia.

**Maicon Barbosa Fiuza:** dia,

**Natan Rodrigues De Oliveira:** Abriu. M.

**Renato Filippelli:** Так.

**Henrique Luiz Sousa:** E aí, Natã? Só na contagem regressiva

**Natan Rodrigues De Oliveira:** Cara, tem um reloginho aqui do lado contando as horas,

**Henrique Luiz Sousa:** aí.

**Natan Rodrigues De Oliveira:** tá? Não vou mentir não. Descansar um pouquinho importante,

**Henrique Luiz Sousa:** E ah,

**Natan Rodrigues De Oliveira:** né?

**Henrique Luiz Sousa:** é bom demais. Pô, vamos começar dele, pessoal.

**Natan Rodrigues De Oliveira:** Bora.

**Henrique Luiz Sousa:** Quem puxa?

**Natan Rodrigues De Oliveira:** Posso puxar aqui?

**Henrique Luiz Sousa:** О.

**Natan Rodrigues De Oliveira:** Cadê vocês?

  
  

### **00:04:24**

  

**Natan Rodrigues De Oliveira:** Aqui. Vocês estão vendo minha tela, né? Bora lá, gente. Eh,

**Henrique Luiz Sousa:** Bora aqui.

**Natan Rodrigues De Oliveira:** eu abri esse card de bug aqui, né, para eu para eu fazer algumas alterações. Eu notei ontem, eh, que a gente tava a gente tava com problema no processo de assinatura ainda, tá? Eh, eu coloquei a fila pra gente fazer o processamento e não mais depender do da Ma eventa, tinha quase 100 contratos ali represados na DLQ. E eu notei também que em produção, em produção, eu eu notei não, perdão, o pais comentou, né, que alguma pessoa assinou no fluxo de de cartões, tal, e aí não foi processado. O pais que foi atrás ali para entender o que era. Depois ele me repassou e eu falei para ele que a gente já tava atento a esses problemas, né? Então, aparentemente, ainda tá acontecendo.

**Henrique Luiz Sousa:** Что?

**Natan Rodrigues De Oliveira:** Eh, eu fiz uma investigação, eu tava com um tempinho a mais ali, né? Eu tô só acompanhando os testes ali com o pessoal de estruturação, reestruturação e cartões.

  
  

### **00:05:34**

  

**Natan Rodrigues De Oliveira:** Então, eu fiz uma investigação ali rapidinho ontem à noite. Eh, hoje de manhã eu me juntei com o Samuel de Components pra gente conversar sobre os problemas, tal, para ver se ele também tinha o mesmo entendimento. E aí agora eu tô subindo uns fixs assim bem rapidinho, só pra gente reduzir o tempo de processamento com índices de banco de dados.

**Henrique Luiz Sousa:** Так.

**Natan Rodrigues De Oliveira:** Foi uma coisa que a gente conversou semana passada com o Gabriel também, então não tô mais adiantando esse lado aqui pra gente tentar estancar sangria, tá? Eh, tudo foi compartilhado com Samuel, mas aí eu decidi puxar aqui porque tô com pouca coisa para fazer e também o Samuel tá sozinho. Eh, o Gabriel saiu de férias, então eu já fiz o a subida, eu tô fazendo agora dos índices para melhorar a busca. Tinha busca em banco de dados que demorava aí quase um minuto, para vocês terem ideia. Eh, e aí eu vou fazer uma segunda subida agora, já abri o PR, vou mandar para vocês para fazer uns ajustes finos no envio de mensagens ali no SQS. Beleza?

**Renato Filippelli:** Eu

**Natan Rodrigues De Oliveira:** Os contratos que estão reprisados na DLQ, o Samuel ficou de dar uma olhada hoje à tarde, ele vai ter mais tempo, ele vai fazer o reprocessamento hoje à tarde, tá certo?

  
  

### **00:06:48**

  

**Natan Rodrigues De Oliveira:** Alguma pergunta sobre? Beleza,

**Renato Filippelli:** tenho,

**Natan Rodrigues De Oliveira:** então.

**Renato Filippelli:** desculpa, eu demorei um pouquinho para desmontar,

**Natan Rodrigues De Oliveira:** Manda aí,

**Renato Filippelli:** mas tava desmutado.

**Natan Rodrigues De Oliveira:** manda

**Renato Filippelli:** Eh,

**Natan Rodrigues De Oliveira:** aí.

**Renato Filippelli:** a gente não abriu BOP ou ABU sentiu impacto desses

**Natan Rodrigues De Oliveira:** Não. Então, eh,

**Renato Filippelli:** contratos?

**Natan Rodrigues De Oliveira:** pelo menos os contratos que eu que eu consegui ver ali pela DLQ, eu não vi todos, tá? Ô, ô, Renato, mas os poucos que eu peguei, eles já estavam com eh com pagamento processado, tá? Alguns estavam assinados, outros estavam com pagamento processado,

**Henrique Luiz Sousa:** Sì.

**Natan Rodrigues De Oliveira:** mas o os que eu vi com pagamento processado era a maioria. Então, eu assumi a BU não sentiu justamente porque a gente tá conseguindo processar, mas os estão tão acumulando,

**Renato Filippelli:** Entendi.

**Natan Rodrigues De Oliveira:** né?

**Renato Filippelli:** É, eu acho que é importante sempre que a gente tiver um problema, a gente entender se é um incidente e criar,

**Natan Rodrigues De Oliveira:** Uhum.

  
  

### **00:07:52**

  

**Renato Filippelli:** mas aí é mais pra gente ter visão do que que tá acontecendo em métricas também.

**Natan Rodrigues De Oliveira:** Boa.

**Henrique Luiz Sousa:** Bem,

**Natan Rodrigues De Oliveira:** Então assim, ah,

**Henrique Luiz Sousa:** mas aí eu eu entendi que a gente antecipou,

**Natan Rodrigues De Oliveira:** mand.

**Henrique Luiz Sousa:** né, essa esse tratamento, is essas as coisas que nós fizemos foi para não ser, né, não virar um incidente,

**Natan Rodrigues De Oliveira:** É, eu tô puxando justamente para isso,

**Henrique Luiz Sousa:** né?

**Natan Rodrigues De Oliveira:** para tentar estancar a sangria.

**Renato Filippelli:** Eu entendo que ainda tem contratos em DLQ, algum processo não tá funcionando, né?

**Henrique Luiz Sousa:** Sim, mas aí nesse caso a gente não precisa abrir um bop para nós mesmos, né? a gente trata

**Renato Filippelli:** Não vejo o problema abrir bop para nós mesmo.

**Henrique Luiz Sousa:** internamente.

**Renato Filippelli:** Acho que é mais identificar se é um problema crítico pra gente tratar como um

**Natan Rodrigues De Oliveira:** Так.

**Renato Filippelli:** incidente.

**Henrique Luiz Sousa:** Eu não, eu não vejo ganho nesse cenário ainda.

**Renato Filippelli:** É,

**Henrique Luiz Sousa:** A, a gente pode pensar um pouquinho melhor nesse fluxo, mas não sei o o ganho da gente ter um BOP parar uma pessoa de N1 para

  
  

### **00:08:35**

  

**Renato Filippelli:** são

**Henrique Luiz Sousa:** acompanhar e ficar cobrando a gente mesmo sobre um problema interno ali, um problema dentro do nosso contexto, né?

**Renato Filippelli:** mesmo que for nosso contexto, a questão do BOP é a gente ter planos de ação e métricas de do processo, não é somente acionáveis assim, sabe? por trás, todo o problema que envolve algum processo e se for crítico, a gente tem que entender de acordo com os critérios do BOP se vale a pena abrir ou não.

**Henrique Luiz Sousa:** Boa.

**Renato Filippelli:** Independente se não é para o BOP não é para juntar o pessoal, né? Mas a gente informar que estamos com problemas e estamos tratando. M.

**Henrique Luiz Sousa:** Tá. Acho que vale a gente entender sempre o impacto, né? Se se tiver um impacto para para outras squads, para mim faz faria sentido agora. Se não tiver impacto ainda, acho que a gente consegue tratar internamente e executar os mesmos procedimentos, né, de causa raiz, de análise e de endereçamento ali da solução. Mas boa, é um bom ponto pra

**Renato Filippelli:** É, por exemplo, formalização, eu acho que eles têm o paz veio através,

**Henrique Luiz Sousa:** gente,

**Renato Filippelli:** né, comentou desse problema, talvez parou em algum processo ali, entendeu?

  
  

### **00:09:55**

  

**Renato Filippelli:** Eu não sei se de aprovação manual ou não ou se eles contornaram de uma outra forma, sabe?

**Henrique Luiz Sousa:** entendi.

**Natan Rodrigues De Oliveira:** Eles devem ter contornado de outra forma, pelo que eu entendi, porque eles eh conseguiram levar o contrato paraa frente.

**Renato Filippelli:** É, é mais a gente se questionar sobre isso. Acho que não tem um um ou zero,

**Henrique Luiz Sousa:** M.

**Renato Filippelli:** né, pra gente seguir, mas, cara, se tem algum problema e a gente tem eh uma investigação em andamento, eu acho válido a gente abrir um BOPE. Mas vamos resgatar o tema de BOP a nível qual que é o propósito, né? E a gente entende ali e compartilha com todos para ver se faz sentido nos cenários aí.

**Natan Rodrigues De Oliveira:** Boa. Só um só um ponto para acrescentar também, eh, como a maioria dos contratos que eu vi que tavam na DLQ já tavam com com pagamento processado, a gente ainda não sabe se é um problema de fato ou não, né? Aí por isso que eu comentei que o Samuel vai fazer uma análise melhor hoje à tarde pra gente ter uma real noção do do se tá tendo um problema ou não. Beleza?

  
  

### **00:11:02**

  

**Natan Rodrigues De Oliveira:** Acho que ele vai conseguir trazer mais insumos pra gente. Então, continuando aqui, gente. Eh, esse esse épico eu posso fechar? Ô, Renata, tá com techof.

**Renata Dias Batista:** Acredito que sim. Uhum.

**Natan Rodrigues De Oliveira:** Beleza. Um a menos aqui. Eh, esse aqui é da da V3, da Click Sign, né? Vocês acham que vale a pena a gente fazer uma release disso ou não? Porque é uma coisa transparente e a gente só faz release da experiência de assinatura em tela?

**Guilherme Malinski:** Eu acho que pode ser só da experiência ali. Não ter,

**Natan Rodrigues De Oliveira:** Beleza,

**Guilherme Malinski:** eu acho.

**Natan Rodrigues De Oliveira:** fechou. Experiência de assinatura em tela. Renata quer comentar.

**Renata Dias Batista:** É isso aí. Eu subi prestage ontem. Eh, ontem não, hoje manhã, então tô finalizado também. Então, eu fiz os ajustes ali que a Érica pediu, eh, mostrei ali pro Gui, para ela e já finalizei. poder arrastar também, colocar

  
  

### **00:12:12**

  

**Natan Rodrigues De Oliveira:** Isso aqui já foi, então. Eita,

**Guilherme Malinski:** M.

**Natan Rodrigues De Oliveira:** Dania.

**Renato Filippelli:** Pessoal, desculpa, eu eh precisei desfocar um pouco aqui, mas esse do Frame, nossa, eu ia falar, o que que é? É alguma coisa de Nossa.

**Natan Rodrigues De Oliveira:** É o negócio da Iada, acreditas. Mas existe,

**Henrique Luiz Sousa:** do starter kit,

**Natan Rodrigues De Oliveira:** existe.

**Henrique Luiz Sousa:** né?

**Renato Filippelli:** Tá. Eh,

**Henrique Luiz Sousa:** É.

**Renato Filippelli:** perdão de focar de novo,

**Natan Rodrigues De Oliveira:** É.

**Renato Filippelli:** mas o iframe a gente na prática vai conseguir disponibilizar paraas BU se eles utilizarem o widget eh mais a versão V3 da Click Sign. É isso.

**Renata Dias Batista:** Isso. Assinatura em tela, né? Uhum.

**Renato Filippelli:** A gente só precisa talvez mapear essas essas pontinhos para quando a gente for de fato conseguir trazer algum produto, quais são os critérios para ele conseguir utilizar o frame, sabe? Mas acho que a gente pode fazer em próximos passos,

**Guilherme Malinski:** Boa.

**Renato Filippelli:** não tem problema.

**Guilherme Malinski:** É,

  
  

### **00:13:17**

  

**Renato Filippelli:** Talvez

**Guilherme Malinski:** eu acho que eu acho que as duas tarefas que que tem mapeada ali no worldmap, uma é da de migrar ou orquestração aqui para dentro de contrax,

**Renato Filippelli:** uma

**Guilherme Malinski:** ela já prevê esse ajuste, tá? Eu tô detalhando aqui no app, eu vou passar na plan mais tarde e depois ali pro produto de consignado vai ser a mesma coisa, tá? Eles estão prevendo um innerce nosso para poder adaptar esse fluxo lá também. E aí para home eu tô fazendo aquele discovery lá também para ver como que vai funcionar, tá? Mas é isso,

**Renato Filippelli:** boa.

**Guilherme Malinski:** acho que contempla isso, né,

**Renato Filippelli:** Ah.

**Guilherme Malinski:** que você comentou para os us certinho, o que que vai precisar adaptar e é a gente que vai ter que fazer, né, para poder migrar essa galera para cá.

**Natan Rodrigues De Oliveira:** Beleza. É, uma coisa que eu ia sugerir é a gente acrescentar aquela documentação que eu fiz de migração pros novos end points de contracts, a gente acrescentar também uma um guia um guia de migração para quem quiser usar esse nosso widget aqui de experiência de assinatura em tela. E também se a gente puder fazer um videozinho eh rodando o local mesmo assim, só para fazer um release legal disso.

  
  

### **00:14:22**

  

**Natan Rodrigues De Oliveira:** Acho que é uma entrega super bacana, a gente consegue pelo menos a visibilidade.

**Guilherme Malinski:** О.

**Natan Rodrigues De Oliveira:** Beleza? Então o eu não vou fechar aqui, tá? Mas por conta desse release aí, dessa documentação, se você conseguir pegar depois,

**Renata Dias Batista:** Uhum.

**Natan Rodrigues De Oliveira:** por favor. Fechou? Indo para outros segmentos. Eh, aqui a gente só tem testes, tá, pessoal? Eu tô acompanhando os testes com André e com o time de IR também, tá? Eu já comentei com todo mundo ali para tirarem o foco de mim, colocarem fóruns abertos e marcar squad para que todo mundo também possa acompanhar eh durante a minha ausência. E é isso. Para esse card aqui de débitos veiculares para mandar separado lá pro banquinho, eu acrescentei uma um contexto aqui melhor, tá? Para vocês poderem dar uma lida e terem contexto do que mais ou menos a gente precisa olhar dentro desse dessas alterações. Tudo bem? Mas eu acho que o Gu ainda tá conversando com a Tati para ver como é que vai ser essa questão da implementação lá do lado do banquinho, mas aqui do nosso lado segue esse card aqui com a com a descrição, tá?

  
  

### **00:15:36**

  

**Natan Rodrigues De Oliveira:** Beleza. Indo aqui. Backofice pula. Assinatura automática. Manda

**Maicon Barbosa Fiuza:** Boa, boa.

**Natan Rodrigues De Oliveira:** aí.

**Maicon Barbosa Fiuza:** Esse que tá flegado ali, o Gui tá me dando um help. E ontem eu mandei para ele ali o termo, né? Parece que tem que passar pro legal paraa pessoa poder assinar. E eu tô eu fechei ali o do dash e eu tô retestando ali agora o do da assinatura em staging. Ali o Igor me passou mais alguma masses ali, né? Aí eu vou testar novamente antes de subir esse carro.

**Natan Rodrigues De Oliveira:** Fechou. Tem um épico da Click V3. Esse aqui eu posso fechar também. Renato,

**Renato Filippelli:** Cara,

**Natan Rodrigues De Oliveira:** Renata.

**Renato Filippelli:** não, eu criei algumas histórias, acho que não apareceram aí, mas eh referente a potência, ele deve estar num estado que não aparece no

**Natan Rodrigues De Oliveira:** Tá,

**Renato Filippelli:** board.

**Natan Rodrigues De Oliveira:** tá. Back lock.

  
  

### **00:16:35**

  

**Natan Rodrigues De Oliveira:** Posso puxar para Tiu,

**Renato Filippelli:** Pode. E são as três últimas na real, mas esses aí também.

**Natan Rodrigues De Oliveira:** tá tudo. Ah, tá. Esse aqui não aparece mesmo não. Esse aqui você tá fazendo,

**Renato Filippelli:** Não tá pronto pra gente refinar em

**Natan Rodrigues De Oliveira:** tá? Vou puxar. Ah, tá. Não, beleza.

**Renato Filippelli:** teoria.

**Natan Rodrigues De Oliveira:** Pode deixar aqui mesmo. Fechou, gente. De board. É isso. Algum comentário?

**Guilherme Malinski:** Acho que nenhum. Só eu marquei a planin, tá? Antes do do seu repasse ali, Natã e 1:30 ali, se vocês puderem entrar também, eu marquei para poder repassar aqui a próxima atividade, já que liberou bastante ali do Burge, tá? E aí seria essa de migrar o o orquestra, não é orquestração, né, mas migrar o novo, a nova estrutura de de autoequity pro contract novo aqui, tá? Para ter essa assinatura em tela.

  
  

### **00:17:32**

  

**Guilherme Malinski:** Aí eu tô detalhando isso tudo no épico lá pra gente ver como que começa endereçar esse tema aqui, tá? Fala aí, Renato.

**Henrique Luiz Sousa:** está no mudo,

**Guilherme Malinski:** Não tô ouvindo.

**Renato Filippelli:** Opa.

**Henrique Luiz Sousa:** Renato. M.

**Renato Filippelli:** Eh, boa. Desculpa. Fazendo os testes em staging. Eh, a princípio a gente tá apto a virar todo mundo para V3 do Webhook, né? no caso somente do Abhook. Eh, então, qual que é a minha ideia? Eh, a gente conseguiria habilitar eh o direcionamento da Click Sign Hook nosso V3. Eh, e todos os fluxos que a gente validou em stage junto com o pessoal de low and restructuring, que foi o Bio que me ajudou, benefícios, autoepit, novo fluxo e o Neri tinha feito uns testes também no fluxo antigo. Eh, vocês vê algum problema de a gente virar no período da tarde? Algum impacto que eu não tô enxergando?

**Guilherme Malinski:** Nenhum. Eu acho. Acho que o o que você testou ali de stage já é o que o que a galera utiliza mesmo.

  
  

### **00:18:50**

  

**Guilherme Malinski:** Eu acho que não vai ter mais nada não para impactar lá. Tanto que é é uma coisa muito transparente ali também, né, da PI de uma paraa outra. Deve mudar muita coisa não.

**Natan Rodrigues De Oliveira:** Só,

**Henrique Luiz Sousa:** É,

**Natan Rodrigues De Oliveira:** só tem um ponto.

**Henrique Luiz Sousa:** eu só eh não,

**Natan Rodrigues De Oliveira:** Manda aí,

**Henrique Luiz Sousa:** eu só eu só diria pra gente virar já bem no começo da tarde para dar tempo de monitorar,

**Natan Rodrigues De Oliveira:** Henrique.

**Henrique Luiz Sousa:** acompanhar para evitar algum incidente aí na no feriado.

**Natan Rodrigues De Oliveira:** Eu só ia comentar que eh algumas vezes eu observei,

**Renato Filippelli:** Boa.

**Natan Rodrigues De Oliveira:** por exemplo, usando a V3 instaging, que o SMS não tava chegando para mim. Aí, só pra gente acompanhar também se realmente os clientes estão sendo notificados ali, né? Se a gente não tem nenhum impacto com relação a isso, tá?

**Renato Filippelli:** Cara, eu testei hoje na V3,

**Natan Rodrigues De Oliveira:** Uhum.

**Renato Filippelli:** na V1, recebi tudo no celular aqui.

**Natan Rodrigues De Oliveira:** Subu tudo.

**Renato Filippelli:** Deve ser você não pagou a conta.

**Natan Rodrigues De Oliveira:** Beleza.

  
  

### **00:19:38**

  

**Renata Dias Batista:** Eu eu coloquei um flag lá que se se for Natã não passar

**Renato Filippelli:** Tri.

**Renata Dias Batista:** passar vez sim,

**Natan Rodrigues De Oliveira:** Ah,

**Renata Dias Batista:** vez não.

**Natan Rodrigues De Oliveira:** é por isso. Tá

**Renata Dias Batista:** Mas eh eu eu analisei alguns algumas questões lá do Nathan que ele tinha mostrado e não achei problema

**Natan Rodrigues De Oliveira:** vendo?

**Renata Dias Batista:** assim eh a gente tava sem log e aí também tem umas vocês que não consegui ver.

**Natan Rodrigues De Oliveira:** É.

**Renata Dias Batista:** Mas uma das coisas que eu desconfio que seja é porque a gente tem uma flag lá para poder uma flag, não, uma uma um campo no no banco para poder falar que se a pessoa já já recebeu, não enviar de novo. Então, por a gente fazer muitos testes, tudo mais, pode ser que pegou a gente como, né, usuário ali e acabou não enviando de novo. E aí quando você faz testados, tudo mais, acaba passando. É o que eu achei ali que poderia ter ter acontecido ali com Natan essas vezes.

**Natan Rodrigues De Oliveira:** Tranquilo, tranquilo.

**Renato Filippelli:** Boa.

**Natan Rodrigues De Oliveira:** Fechou, gente.

**Renato Filippelli:** Tudo bem, Gui? Eh, a gente chegou essa estratégia. Eu vou coloco num canal,

**Guilherme Malinski:** Tudo bem?

**Renato Filippelli:** algum canal que tá Corpet.

**Guilherme Malinski:** Sim. Tá bom,

**Renato Filippelli:** Bon,

**Guilherme Malinski:** belezinha. Fechou, galera. Valeu. Bom moço aí.

**Natan Rodrigues De Oliveira:** Valeu,

**Guilherme Malinski:** Até mais tarde.

**Natan Rodrigues De Oliveira:** gente. Bom almoço.

**Henrique Luiz Sousa:** Valeu, gente.

**Natan Rodrigues De Oliveira:** Falou.

**Henrique Luiz Sousa:** Č.

**Natan Rodrigues De Oliveira:** Yeah.

**Renata Dias Batista:** Valeu, Amin.

  
  

### **A transcrição foi encerrada após 00:22:28**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
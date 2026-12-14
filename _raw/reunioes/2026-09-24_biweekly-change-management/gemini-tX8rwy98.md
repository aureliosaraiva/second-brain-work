# **ð Observações**  

 set. 24, 2026

## **BiWeekly - \[Change Management\]**

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [Daniel Gonçalves](mailto:daniel.goncalves@creditas.com) [Manoel Jose De Freitas Neto](mailto:manoel.neto@creditas.com) [Jonas Araujo Ribeiro](mailto:jonas.ribeiro@creditas.com) [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Fabricia Doria~~](mailto:fabricia.doria@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [BiWeekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=cHFpM2E5NDlhMDhkOTM5bWppdmlhcHJicmJfMjAyNjA5MjRUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PvY0XT_vTRNH_AJbQjGEkx6LVPEd1PcGVO4tX8rwy98/edit?usp=drive_web&tab=t.mww1yuwey19) 

  
  

### **Resumo**

Configuração do Jira com testes de automação e validação de fluxos de emergência via GitHub.  
  
**Configuração do Formulário Jira**  
Formulário de delegação concluído com testes pendentes de chave secreta no GitHub.  
  
**Teste de PR de Emergência**  
Avaliação de fallback do analiser apontou falha na rastreabilidade de incidentes.  
  
**Atualizações da Fábrica**  
Criação de estrutura monorepo para plugins e otimização de performance no Harness.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Revisão do fallback para PRs de emergência** Deliberada a necessidade de reavaliar com a equipe técnica a remoção do fallback automático que reclassifica PRs emergenciais sem link de BOP, visando preservar a rastreabilidade.
  - **Validação da estrutura de escopo e aprovadores** Pendente a confirmação com o suporte técnico sobre a compatibilidade entre a inclusão de repositórios via PR e o mapeamento dos grupos de aprovadores da tribo.

  

## **Alinhada**

  - **Aprovação dos campos para o formulário V1** Estabelecido que os campos referentes ao responsável atual, substituto e aprovação do superior são suficientes para a versão 1 do formulário de delegação.

  
  

### **Próximas etapas**

  - \[Julia Campos Torres Lage\] Acessar Secret Key: Acessar a chave secreta do GitHub para possibilitar a integração do Jira com o GitHub por meio do N8N.
  - \[Julia Campos Torres Lage\] Reunir com Bruno: Reunir-se com Bruno para alinhar os requisitos funcionais das automações de delegação de acesso.
  - \[Julia Campos Torres Lage\] Validar Fallback: Validar com o Rafa a justificativa técnica para o fallback que reclassifica PRs emergenciais sem link de BOP.
  - \[Julia Campos Torres Lage\] Atualizar Apresentação: Atualizar a apresentação do fluxo de aprovação com as novas considerações e papéis de responsabilidade.
  - \[Julia Campos Torres Lage\] Comunicar Status: Enviar um resumo das atualizações e o status dos testes no canal da equipe.
  - \[Julia Campos Torres Lage\] Avaliar Piloto: Avaliar o piloto de delegação com uma nova squad antes da próxima reunião quinzenal.

  
  

### **Detalhes**

  - **Configuração do Formulário Jira e Integração com GitHub**: Julia Campos Torres Lage relatou que o formulário do Gira para solicitações de delegação está pronto e funcional, restando obter o token do GitHub e acessar a Secret Key para conectar os sistemas via N8N. Rodrigo Silva De Carvalho e Julia Campos Torres Lage discutiram os campos do formulário, como aprovador titular, aprovador designado e a URL do sistema, avaliando que alguns atributos podem ser removidos após os testes práticos da automação. Julia Campos Torres Lage estipulou o prazo de quarta-feira no máximo para conseguir testar a chave e identificar eventuais limitações na delegação de acessos.
  - **Piloto de PRs de Emergência e Reclassificação pelo Analyser**: Jonas Araujo Ribeiro compartilhou os resultados de um teste de pull request (PR) de emergência sem um link de BOP válido, apontando que o analiser substituiu automaticamente a referência para não planejada e encaminhou a aprovação para a matriz padrão. Rodrigo Silva De Carvalho e Julia Campos Torres Lage questionaram se esse comportamento de fallback era esperado ou se deveria bloquear o fluxo para evitar a perda do vínculo da mudança com incidentes em produção. Jonas Araujo Ribeiro explicou o impacto na visão de desenvolvimento, e o grupo concordou em verificar com Rafa o comportamento correto para garantir a rastreabilidade.
  - **Atualizações da Fábrica e Estrutura de Monorepo**: Daniel Gonçalves apresentou atualizações da factory, destacando a escassez de equipe devido a ausências e férias, além de Alef cuidar de evoluções do Harness relacionadas a performance e tokens. Daniel Gonçalves explicou que foi criada uma estrutura de monorepo para condensar todos os plugins de implementação da Creditas, permitindo invocar módulos como Gemmudes e instrumentação de observabilidade com Datadog após a aprovação do PR. Rodrigo Silva De Carvalho e Daniel Gonçalves discutiram que a InfoSec e a liderança podem contribuir para definir os requisitos dessa estrutura monorepo.
  - **Alinhamento sobre Projetos e Grupos de Aprovadores no GitHub**: Julia Campos Torres Lage explicou uma orientação recebida de Rafa sobre a estruturação de projetos para transição para a fintech, esclarecendo que a referência aos projetos dispensa a criação de estruturas complexas dentro da organização do GitHub. Rodrigo Silva De Carvalho ponderou sobre potenciais conflitos com os grupos de aprovadores existentes na tribo, visto que diferentes líderes gerenciam contextos distintos na mesma tribo. Julia Campos Torres Lage se comprometeu a revisar os fluxos e validações com Rafa para evitar sobreposições e garantir que a configuração dos aprovadores reflita corretamente os repositórios.
  - **Teste Prático de PR de Emergência e Análise de Rastreabilidade**: Jonas Araujo Ribeiro realizou um teste ao vivo criando um PR com um BOP em aberto para verificar a reclassificação de label, observando que o sistema manteve a label de emergência em vez de removê-la automaticamente. Rodrigo Silva De Carvalho e Julia Campos Torres Lage avaliaram que a manutenção do comportamento de fallback prejudica a auditoria e a rastreabilidade entre a mudança emergencial e o incidente em produção. Ficou alinhado que o fallback não deveria existir para fluxos emergenciais, pois dificulta vincular o PR ao incidente sem depender de busca manual por timestamps.
  - **Próximos Passos e Cronograma de Atualizações**: Julia Campos Torres Lage informou que atualizará a apresentação e enviará um resumo no canal do Slack no dia seguinte, aguardando a resposta sobre a Secret Key para definir uma data prevista para os testes de automação de delegação. Rodrigo Silva De Carvalho solicitou que Julia Campos Torres Lage avalie realizar um piloto com uma nova squad antes da próxima reunião quinzenal para coletar feedbacks antecipados. Julia Campos Torres Lage confirmou que analisará o pedido na segunda-feira para dar andamento às validações dos grupos de aprovadores.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=LNEB3yJx6zkyEzel4-vQDxIYOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 24, 2026

## **BiWeekly - \[Change Management\] - Transcrição**

### **00:02:46**

  

**Rodrigo Silva De Carvalho:** Olá, tudo bem?

**Julia Campos Torres Lage:** Ei, Rodrigo, tudo bem com você?

**Rodrigo Silva De Carvalho:** Bom, tava lobo solitária, hein?

**Julia Campos Torres Lage:** Nossa, eu tô tava respondendo uma mensagem que eu perdi que eu tava na reunião. Fique Ei,

**Jonas Araujo Ribeiro:** Boa tarde.

**Julia Campos Torres Lage:** Jonas. Ô Rodrigo, eu adicione aí o o Jonas e o pessoal aqui do time de benefícios, tá?

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** Só para eles acompanharem também.

**Rodrigo Silva De Carvalho:** Boa. É alguma novidade lá do fluxo

**Julia Campos Torres Lage:** Sim. Eh, o formulário tá pronto. Vou até te mandar que aí depois você dá uma olhada só se você sente falta de algum campo que eu não tenha pensado, mas o formulário do gira para essa solicitação tá pronto. Eh, calma aí, formulário. Tá pronto. Eh, já validei, tá funcional. Só que agora eu consegui o token do GitHub para poder conectar junto do N8N.

  
  

### **00:04:10**

  

**Julia Campos Torres Lage:** Eh, só que eu tô precisando conseguir acessar a Secret K lá. Aí eu tava conversando aqui com o pessoal de AM e eu abri um ticket para eu conseguir acessar. Aí sim eu vou conseguir testar para integrar os dois. E eu tenho uma reunião com o Bruno do time do Léo na segunda-feira, porque aí, bom, eu tenho uns patos aqui que eu chamo pia que eu preciso, mas aí eu preciso ver com eles se é só isso mesmo, se eles têm que fazer alguma coisa lá para funcionar 100%. A minha única trava agora é eu conseguir o acesso ao token do GitHub para conseguir integrar o Gira com o GitHub.

**Rodrigo Silva De Carvalho:** Tá. Aprovador titular, aprovador designado. Esse camada de aprovação aqui é o quê? É o cargo.

**Julia Campos Torres Lage:** É porque é, hum, não pensei no cargo não, talvez tenha que mudar o nome. É no sentido de qual grupo ou qual tipo de aprovação ele vai substituir, porque se eu for líder, por exemplo, eu vou para um grupo de líder e não de manager, entendeu?

  
  

### **00:05:21**

  

**Julia Campos Torres Lage:** lá embaixo ele pergunta, se eu não me engano, o grupo ou não é, pergunta o grupo do GitHub, mas aqui é mais a ideia de entender qual nível hierárquico que você tá substituindo lá dentro.

**Rodrigo Silva De Carvalho:** Entendi. Talvez eu sugere um pouco de sujeira, que é um campo livre, mas deixa eu pensar só.

**Julia Campos Torres Lage:** Então, a minha ideia é ver o que que de fato a automação vai precisar ler. Eu peguei tudo com base no fluxo,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** mas depois que eu conseguir test a chave, tô que testar, eu vou ver o que que ele de fato consome, porque eu vou ter que colocar os atributos lá dentro. Se ele não consumiu, se for ou se ele consumir, mas for me, eu posso remover

**Rodrigo Silva De Carvalho:** Tá bom. O RL do sistema tá como obrigatório aqui. Espera-se que coloque o quê?

**Julia Campos Torres Lage:** o do GitHub, por quê? Eh, eu eu coloquei para testar também, porque como a gente não tem como eh colocar o sistema paraa pessoa selecionar, porque eu teria que imputar a lista inteira de sistemas que tem, por exemplo, no formulário de gestão de acesso.

  
  

### **00:06:31**

  

**Julia Campos Torres Lage:** Aí eu coloquei só pra pessoa saber, né, por mais esteja escrito, pra pessoa entender que é só dentro do GitHub a delegação, entendeu? Mas não sei se vai permanecer também.

**Rodrigo Silva De Carvalho:** É, entendi. Porque se ela, vamos supor que a pessoa coloque só a URL de um repositório, que que acontece?

**Julia Campos Torres Lage:** Hum, entendi.

**Rodrigo Silva De Carvalho:** Porque o aprovador atual, ele é provador de um pool de repositórios. Aí a designação a gente tinha falado que seria a mesma, pelo menos na primeira versão, a mesma daquele aprovador,

**Julia Campos Torres Lage:** Sim. Isso. Tá, entendi o seu ponto.

**Rodrigo Silva De Carvalho:** porque no futuro,

**Julia Campos Torres Lage:** É.

**Rodrigo Silva De Carvalho:** lembra que a gente falou, eu, por exemplo, minha gerência tem várias áreas, quem me substituiria muito provavelmente seria mais de uma pessoa. Cada EL, por exemplo, se eu saísse de férias e eles ficassem com aprovação, eles fariam aprovações nos seus respectivos contextos e não um el

**Julia Campos Torres Lage:** Certo?

  
  

### **00:07:37**

  

**Rodrigo Silva De Carvalho:** faria a aprovação de todo o toda a minha gerência, por exemplo. Isso não ia funcionar, mas aí a gente combinou que isso seria uma fase dois.

**Julia Campos Torres Lage:** Isso. Essa segregação, né? Sim. Eh, eu aí eu entendi o seu ponto. De fato, a automação tem que olhar assim,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** eu vou substituir o Rodrigo em tudo que eu quero espelhar o acesso do Rodrigo, tipo assim, né?

**Rodrigo Silva De Carvalho:** Yes.

**Julia Campos Torres Lage:** Só que nesse momento eu não sei se de fato a a integração entre os sistemas consegue ler dessa forma. O que eu consegui levantar é que eu precisaria desses campos, mas eu acredito que alguns vão sumir. Por exemplo, esse do o link do URL do sistema e até o grupo de aprovador pode ser que suma, porque ele, se ele conseguir ler dessa forma, ele vai só substituir você, entendeu? Mas eu ainda não consigo te dar essa resposta porque eu não consegui testar ainda integração.

  
  

### **00:08:30**

  

**Rodrigo Silva De Carvalho:** Entendi. Tá bom.

**Julia Campos Torres Lage:** Aí a ideia é eu já ter isso, tipo, até quarta-feira, no máximo já ter que ter conseguido testar. Eu já pedi o acesso aqui ao sec ao secret deles. E aí eu testando, eu vou saber quais vão ser as limitações que a gente vai ter ou não para caso a gente precise pensar em um pouco diferente do de como fazer a delegação, tá?

**Rodrigo Silva De Carvalho:** Bom, para V1, como que a gente tinha combinado, acho que os campos são suficientes assim.

**Daniel Gonçalves:** M.

**Rodrigo Silva De Carvalho:** Yeah. data,

**Julia Campos Torres Lage:** Tá

**Rodrigo Silva De Carvalho:** quem é o atual, para quem vai, eh, e aprovação do superior, né, para confirmar que aquele pedido é legítimo,

**Julia Campos Torres Lage:** isso, isso.

**Rodrigo Silva De Carvalho:** tá bom?

**Julia Campos Torres Lage:** Beleza. E tem mais, deixa eu ver se tem mais algum comigo que eu já aproveito e atualizo. O formulário giro. Ah, o piloto com tinha os benefícios até trouxe o Jonas.

  
  

### **00:09:31**

  

**Julia Campos Torres Lage:** Deu tudo certo. O único ponto é que eles acharam eh no teste deles de uma PR de emergência, quando não tem o link do BOP válido, o Jonas conseguiu, o Jonas reparou, né, no teste dele, o que que aconteceu? O analiser, ele substituiu automaticamente a referência do PR. de ser o o nome lá como emergencial, ele substituiu para não planejada. Aí o que eu mandei pro Rafa agora, que eu não consegui mandar ontem, mas eu mandei pro Rafa aqui perguntando se dentro do analizou como esperado, porque a gente não tinha achado isso nos seus testes, ou se de fato é um erro, porque assim, eu o analizer olhou, falou assim: "Ah, você não tem o o link do BOP válido, então você não tá falando do emergencial, reclassificou". Aí a aprovação foi paraa matriz de uma não planejada. E no nosso entendimento não deveria, deveria travar e daí ele não conseguir seguir com emergencial. Mas eu perguntei o Rafa aqui.

  
  

### **00:10:40**

  

**Rodrigo Silva De Carvalho:** É, tá com cara de que foi o fallback para não perder o

**Julia Campos Torres Lage:** É.

**Rodrigo Silva De Carvalho:** PR, entendeu?

**Julia Campos Torres Lage:** Uhum. Eu é o que eu conversei mesmo com o Jonas, eu pensei nisso, mas aí eu preciso entender com o Rafa assim se é um comportamento que ele já tava esperando e por, né, assim, se deveria manter,

**Rodrigo Silva De Carvalho:** É,

**Julia Campos Torres Lage:** qual é justificativa

**Rodrigo Silva De Carvalho:** se ele vai trocar a classificação e ele vai pedir agora a árvore de aprovações com base no tipo, não vejo o problema.

**Julia Campos Torres Lage:** foi, ele alterou, aí ele mandou mandou paraa aprovação do Diuman uma não corrigiu a aprovação também.

**Rodrigo Silva De Carvalho:** vai pedir pelo menos um par do LED.

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** É.

**Julia Campos Torres Lage:** só que aí o ponto que a gente tava até discutindo ontem é que aí o Jonas pode até complementar aqui, mas é que assim a gente perderia se se fosse um caso,

**Rodrigo Silva De Carvalho:** Ah.

**Julia Campos Torres Lage:** se você quiser explicar, João, você até mencionou um exemplo ontem, né?

  
  

### **00:11:39**

  

**Jonas Araujo Ribeiro:** Sim,

**Julia Campos Torres Lage:** A ideia fazer

**Jonas Araujo Ribeiro:** sim, sim, sim. É porque assim, eh, que que eu peguei da da ideia, né, como todo, poxa, eh, tô atuando num bop, subi o bop, entrei para atuar e, pô, foi necessário de fato um PR, porque nem todo BOP a gente F. alteração, obviamente. Então, pô, beleza, subiu o BOP, só que poxa, preciso subir e tal. E aí teve essa mudança aí para não planejada, cara. Assim, na boa, eu como deve, eu quero subir para resolver o problema. Se vai estar no emergencial, se vai estar no planejado, tô seguindo. Se não tiver nda automático para me blocar, eu vou embora. E bom, esse é um cenário que do jeito que tá hoje, né? iria dessa forma. E aí, pensando eh na trava, né, mesmo que seguisse com essa reclassificação de label, eh, eu teria que, sei lá, lá no final, quando fosse fechar o BOP pósmem, que eu ainda bem que faz muito tempo que eu não tenho que fechar, então eu não lembro exatamente qual que é o caminho, mas assim, eu teria que de alguma forma, cara, amarrar aquela PR no golpe, nem que fosse posteriormente.

  
  

### **00:12:59**

  

**Jonas Araujo Ribeiro:** Sabe? Então, se tiver essa essa reclassificação,

**Rodrigo Silva De Carvalho:** É,

**Jonas Araujo Ribeiro:** a gente vai ter que amarrar de alguma forma. Afinal, não faria sentido na minha visão.

**Rodrigo Silva De Carvalho:** eu eu concordo. Eu acho que a sugestão do fall que ele colocou, eu acho, né, a gente não tem certeza, precisa confirmar, foi para não perder o PR. De qualquer maneira,

**Jonas Araujo Ribeiro:** Aham.

**Rodrigo Silva De Carvalho:** perde-se o vínculo daquela mudança a um incidente em produção. Eh, gera um gargalo porque a aprovação de emergencial é diferenciada, um número muito menor de aprovações, né, justamente olhando pela urgência do tema.

**Jonas Araujo Ribeiro:** Uhum. Sim.

**Rodrigo Silva De Carvalho:** Então, é,

**Jonas Araujo Ribeiro:** Да.

**Rodrigo Silva De Carvalho:** eu acho que dá pra gente pensar aqui em não ter o fallback e pilotar para ver o impacto que isso vai gerar, que isso deveria ser o caminho correto. Depois, uma dúvida, quando gera, quando muda o label para normal ou planejada, você consegue mudar de novo para emergencial?

  
  

### **00:14:00**

  

**Rodrigo Silva De Carvalho:** e entrar no novo fluxo de aprovação.

**Jonas Araujo Ribeiro:** Cara, eh, eu acho que eu eu posso até refazer, mas se eu não me engano eu tinha tentado, eu voltei em manual e eu acho que ele rodou de novo e me e me reclassificou novamente.

**Rodrigo Silva De Carvalho:** Não, mas aí,

**Jonas Araujo Ribeiro:** Mas eu vou tentar novamente sem BOP.

**Rodrigo Silva De Carvalho:** mas continuava sem bop, eu digo com bop,

**Jonas Araujo Ribeiro:** Sem BOP.

**Rodrigo Silva De Carvalho:** entendeu?

**Jonas Araujo Ribeiro:** Ah, ah, tá com BOP. Hum.

**Rodrigo Silva De Carvalho:** Isso com BOP.

**Jonas Araujo Ribeiro:** Deixa eu ver aqui. Pera aí. Não tinha feito esse stress não. Pegar aqui.

**Julia Campos Torres Lage:** É, eu tô entendendo porque se ele conseguir reclassificar manualmente com o número do BOP, a gente resolveria problema, poderia manter o fallo.

**Rodrigo Silva De Carvalho:** Aí, aí segue o fluxo normal.

**Jonas Araujo Ribeiro:** Entendi. Entendi. Entendi.

**Rodrigo Silva De Carvalho:** Segue o fluxo normal.

**Jonas Araujo Ribeiro:** Hum. Interessante.

**Julia Campos Torres Lage:** Hum.

  
  

### **00:14:46**

  

**Jonas Araujo Ribeiro:** Deixa eu ver aqui. Foi o cenário seis.

**Julia Campos Torres Lage:** Угу.

**Daniel Gonçalves:** M.

**Julia Campos Torres Lage:** Eh, pode ir testando aí, J. A gente retoma,

**Jonas Araujo Ribeiro:** Aham. Sim,

**Julia Campos Torres Lage:** não tem problema.

**Jonas Araujo Ribeiro:** sim.

**Julia Campos Torres Lage:** Eh, mas acho que tava comigo era isso. E aí é mais com você, Daniel. Acho que você entrou aí para dar um um update para nós.

**Daniel Gonçalves:** É, então eu gostaria de ter muito mais updates, mas é porque a nossa factory aqui,

**Rodrigo Silva De Carvalho:** E

**Daniel Gonçalves:** né, a gente tá com pouquinhas pessoas, eh,

**Julia Campos Torres Lage:** Hum.

**Daniel Gonçalves:** um deles é o Manu que tá dividido com as também e tá de férias. Ah,

**Rodrigo Silva De Carvalho:** e saiu de férias sem avisar,

**Daniel Gonçalves:** e o é,

**Rodrigo Silva De Carvalho:** né? Ainda tem iso.

**Daniel Gonçalves:** e o outro é o Alef, que ele tá tocando pra gente ali algumas evoluções do Harness, que agora que ele é obrigatório, tá vindo alguns inputs pra gente ali da questões de performance, token,

  
  

### **00:15:43**

  

**Jonas Araujo Ribeiro:** M.

**Daniel Gonçalves:** afins, mas a gente teve alguns avanços que assim, o que a gente tá pensando de estrutura ali para considerar gemmudes, eh, talvez não fluxo do plugin de implementação mesmo, que é o tem os comandos de implementação em fins, mas ele ser tipo como se fosse um módulo para ser invocado quando a a PR já tá aprovada, alguma coisa assim. que eu acho que antes disso não faz sentido talvez ter um plano de mudança, sendo que o PR ele pode mudar até o fim da dos apontamentos e afins. Só que nisso a gente já criou uma estrutura de monorrapo em que a gente vai condensar todos os plugins de implementação da Creditas.

**Rodrigo Silva De Carvalho:** Угу.

**Daniel Gonçalves:** Então o Harners ele vai ele tem um caminho dele que é a pipeline dele de implementação, mas conforme ele vai precisando de outras coisas, tipo a Gemmude é uma delas, eh instrumentação de observabilidade com data Dog e outra delas e afins. Aí tipo a gente vai começar a invocar esses essas estruturas para complementar o código ali, né? Então nisso eu acho que até facilita alguns pontos.

  
  

### **00:17:01**

  

**Daniel Gonçalves:** Eu acho que pode vir iniciativa da factory, mas talvez Infosc consiga até contribuir mais do que que é obrigatório ali para esse artefato, sabe? Eh, nessa estrutura de mono talvez eu imagino que vocês consigam contribuir ali também para o que que de fato precisa ter, o que que aquela implementação vai precisar olhar e afins. Eu acho que eh vocês também podem ser contribuidores, né, do daquela estrutura.

**Rodrigo Silva De Carvalho:** Quando você fala ser contribuidores, é de fato abrir PR ou a gente tá falando numa camada mais gerencial aqui de discutir o que que precisaria? Quem na dúvida?

**Daniel Gonçalves:** Pode ser de discutir o que eu precisaria, que abre PR hoje em dia tá mais fácil também,

**Rodrigo Silva De Carvalho:** Tá,

**Daniel Gonçalves:** mas eh a gente pode ser mais nessa camada inicial mesmo.

**Rodrigo Silva De Carvalho:** tá bom. E aí, então, com a Volta do Manuel aqui a gente consegue voltar a falar desse tema, né?

**Daniel Gonçalves:** Sì.

**Rodrigo Silva De Carvalho:** Tá bom, beleza. O cinto tá apertado para todo mundo.

  
  

### **00:18:11**

  

**Julia Campos Torres Lage:** Sim. Ah, o outro ponto que eu ia falar para você, Rodrigo, que eu conversei com o Rafa, nem pensa, mas eu confesso que eu não parei para te falar, é que eu perguntei para ele sobre incluir, tipo, fazer a virada para pro que a FTEC tá com você por por questão dele ter que criar a estrutura dentro da org. Só que ele me explicou é que não, nesse momento, pelo menos, não precisa, porque ele separou para esse primeiro momento,

**Rodrigo Silva De Carvalho:** Угу.

**Julia Campos Torres Lage:** tá separado por projeto. Então, se você referenciar ali dentro do que tá, eh, não entrei no detalhe, tá? De onde exatamente, mas ele falou assim: "Não, Rodrigo, pode referenciar pro projeto e aí fica fácil, porque quando ele fez a estrutura do Gitan Light, ele já pensou nisso". E aí onde tem que apontar lá pr para SCD ou para fintec, ele só ajusta. Mas ele falou para mim que é super simples de fazer,

**Rodrigo Silva De Carvalho:** Ah,

  
  

### **00:19:04**

  

**Julia Campos Torres Lage:** que você poderia abrir o PR e

**Rodrigo Silva De Carvalho:** então então se eu colocar o scope nesse rle e submeter o PR lá para fazer parte do regulatório, que é aquela label,

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** aquele repositório vai passar a entrar no fluxo de aprovação.

**Julia Campos Torres Lage:** É, não, eu eu também tava pensando diferente. Eu achei que só se ele tivesse dentro da org que ele paria a regra,

**Rodrigo Silva De Carvalho:** Hum.

**Julia Campos Torres Lage:** mas o que o Raapa me explicou não.

**Rodrigo Silva De Carvalho:** E deixa eu pensar aqui, o GitHub, o grupo que foi criado de aprovadores, dá para reutilizar?

**Julia Campos Torres Lage:** Tá, mas eh os grupos estão por tribo, né? Então nós estamos falando de tribo diferente teoricamente.

**Rodrigo Silva De Carvalho:** Não é que tribo, tribo é uma só. É laça.

**Julia Campos Torres Lage:** Ah, beleza. Tá, dá para reutilizar porque tá a nível de tripo as aprovações. Então,

**Rodrigo Silva De Carvalho:** Hum. Vai, vai dar ruim.

  
  

### **00:19:59**

  

**Julia Campos Torres Lage:** se vocês por quê?

**Rodrigo Silva De Carvalho:** Dentro da minha tribo eu tenho três Ls.

**Julia Campos Torres Lage:** Ah, tá. Eh,

**Rodrigo Silva De Carvalho:** São contextos diferentes, mas da mesma tribo.

**Julia Campos Torres Lage:** eh, você tem você tem três, é eles aí hoje você tem um, é ele respondendo dentro do grupo que tá lá, né, como aprovador.

**Rodrigo Silva De Carvalho:** Isso. que ele da SCD tem um L que aprova. Aí eu queria dar um passo lateral e colocar para um outro time. Esse outro time é outra L e é outra STF,

**Julia Campos Torres Lage:** É, tem que criar grupos diferentes,

**Rodrigo Silva De Carvalho:** tá?

**Julia Campos Torres Lage:** tá? Mas aqui é é até um ponto. Nesse primeiro momento eu tô abrindo os tickets para criaradores. Não tem problema. a gente tá falando de um contexto bem eh, eu fiz um fluxograma desenhado de como tá funcionando novo fluxo e vou atualizar a apresentação.

  
  

### **00:21:05**

  

**Julia Campos Torres Lage:** Só não parei para fazer isso.

**Rodrigo Silva De Carvalho:** M.

**Julia Campos Torres Lage:** Se eu vou atualizar a apresentação vai lá também porque as pessoas têm, né, que a medida que for crescendo aí vai se tornar uma responsabilidade da própria gestão, abrir os tickets, incluir as pessoas, movimentar e afins. Mas no seu caso ainda eu ainda abro aqui e a gente tem que não abrir para todo mundo

**Rodrigo Silva De Carvalho:** Lá na abertura do ticket você coloca a lista de repositórios.

**Julia Campos Torres Lage:** bom, como a gente começou com você abrindo pelo PR, não, não. Nenhum dos tickets eu coloquei o repositório em si, eu só criei o grupo para, eu só criei o ticket para criar o aprovador. Aí você com o PR inclui o repositório. Aí no meu ticket agora eu vou ter que referenciar que aquele grupo é para aquela lista de repositórios, né?

**Rodrigo Silva De Carvalho:** Eh, sim, porque o que você falou é que para aquele grupo que tá criado e que você colocou aquelas pessoas, todos os repositórios que estiverem com a label scope regulatório vão ser aprovados pela mesma pessoa,

  
  

### **00:22:14**

  

**Julia Campos Torres Lage:** É isso.

**Rodrigo Silva De Carvalho:** né? Aí é onde a gente cai eh o gradiente maior,

**Julia Campos Torres Lage:** Onde vai dar problema?

**Rodrigo Silva De Carvalho:** assim, são grupos de repositórios que aquele grupo de aprovadores vão aprovar. Acho que é assim que a gente precisa pensar,

**Julia Campos Torres Lage:** Tá, tá. Eu vou, você me, eu, eu te mando no slack e aí você me manda,

**Rodrigo Silva De Carvalho:** tá bom?

**Julia Campos Torres Lage:** eu abro, só pra gente que aí fica mais fácil de visualizar. Mas é isso mesmo. E aí eu preciso atualizar a apresentação finalmente com todas as considerações assim pr as pessoas saberem quem é responsável pelo que quem abre, quem aprova e tal. Mas esse momento eu faço aqui. E assim, isso foi uma resposta do Rafa. Talvez caso ele tenha me respondido de forma de bate pronto sem considerar a real situação, a gente vai descobrir depois que você incluir, tá?

  
  

### **00:23:05**

  

**Julia Campos Torres Lage:** Mas segundo ele não,

**Rodrigo Silva De Carvalho:** Eh Eh,

**Julia Campos Torres Lage:** eu ainda aí eu reforço, eu falei: "Raf, você tem certeza? Não precisa ser criar dentro da ORG lá da FINTEC." Ele falou que não, que quando ele criou o o a estrutura da analise, ele pensou sobre isso.

**Rodrigo Silva De Carvalho:** talvez o repositório para fazer parte de um fluxo de aprovação funcione só com o PR, incluindo a label nova. A separação de grupo de aprovadores é que precisa validar com ele também. Eu acho que isso vai conflitar.

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** Elas são elas não são excludentes,

**Julia Campos Torres Lage:** vai confetar. Tá,

**Rodrigo Silva De Carvalho:** eu acho.

**Julia Campos Torres Lage:** tá. Não, eh, eu vou eu vou Ele vai me responder em algum momento aqui sobre a questão que eu mandei do FBEC.

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** Aí eu já mando mais o que eu precisar alinhar sobre o analise.

**Rodrigo Silva De Carvalho:** Tá bom.

  
  

### **00:23:56**

  

**Julia Campos Torres Lage:** Eu acho que

**Rodrigo Silva De Carvalho:** Beleza.

**Daniel Gonçalves:** Yeah.

**Julia Campos Torres Lage:** é isso. Você tá testando aí?

**Jonas Araujo Ribeiro:** Eh, só voltando aqui, perdi minha aba aqui. Eh, eu tava com dois cenários abertos aqui que eu tinha esquecido a memória de de peixe. Eh, o APR sem a sem o BOP. Você quer que eu coloque o BOP e faça a mudança da label? Certo. Boa.

**Rodrigo Silva De Carvalho:** Yes.

**Jonas Araujo Ribeiro:** Tá. Tô com copiar ele aqui.

**Rodrigo Silva De Carvalho:** que ele vai rodar aí,

**Jonas Araujo Ribeiro:** Eh,

**Rodrigo Silva De Carvalho:** ele vai rodar o robô, né? O bem fácil lá de novo.

**Jonas Araujo Ribeiro:** aham. Boa.

**Rodrigo Silva De Carvalho:** Vai ver que tem visto o escopo.

**Jonas Araujo Ribeiro:** Sabe me dizer se ele vê o status do BOP?

**Rodrigo Silva De Carvalho:** Hum. Se tiver fechado, ele não vai deixar passar o bop. Tem que ser um bop.

  
  

### **00:24:46**

  

**Jonas Araujo Ribeiro:** É porque eu é porque eu tinha aberto um de teste,

**Rodrigo Silva De Carvalho:** Tem que ser um bop aberto.

**Jonas Araujo Ribeiro:** óbvio que eu já cancelei. Preciso ver se tem algum aberto por aqui pra gente testar, né? Será que teve alguma coisa por hoje?

**Rodrigo Silva De Carvalho:** Não, se quiser testar no A5 aí, mandar pra gente depois, não tem problema.

**Jonas Araujo Ribeiro:** Ah, tá. Não.

**Julia Campos Torres Lage:** É,

**Jonas Araujo Ribeiro:** Beleza.

**Julia Campos Torres Lage:** pode ser.

**Jonas Araujo Ribeiro:** Beleza.

**Julia Campos Torres Lage:** Bom, é isso. Fica

**Rodrigo Silva De Carvalho:** Mas e e tá rolando lá? Tá girou algum cotovelo sobre as aprovações, sobre o processo?

**Julia Campos Torres Lage:** tá rolando. Eh, só que só tá o repositório do digital wallet, né? Assim que foi o que eles fizeram peloto. A movimentação é pouca, então até então tudo bem. Mas a ideia é, confirmando isso e aí vamos só fechar esse ponto que ficou de dúvida, é migrar o resto dos depositores.

  
  

### **00:25:45**

  

**Rodrigo Silva De Carvalho:** Boa.

**Jonas Araujo Ribeiro:** Ó, eu vi eu eu vi que tem um aberto aqui.

**Julia Campos Torres Lage:** Mas assim,

**Jonas Araujo Ribeiro:** Se tiver um minutinho, eu consigo fazer o teste.

**Julia Campos Torres Lage:** tá,

**Jonas Araujo Ribeiro:** Achei um de hoje aqui,

**Julia Campos Torres Lage:** mas tá tá OK.

**Jonas Araujo Ribeiro:** ó. Ele tá em aberto. Eu vou pegar ele e vou jogar aqui no pé e a gente vai ver a mágica acontecer. Beleza, atualizando descrição. Eu vou, vamos ver o que aconteceu aqui. Tá, deixa eu fazer normalmente. E aqui ó, adicionei, ele não removeu. No.

**Rodrigo Silva De Carvalho:** Não

**Jonas Araujo Ribeiro:** Ele não removeu, manteve a label de emergência.

**Julia Campos Torres Lage:** Hum.

**Rodrigo Silva De Carvalho:** é isso.

**Julia Campos Torres Lage:** Então você consegue editar. É,

**Jonas Araujo Ribeiro:** Sim,

**Julia Campos Torres Lage:** não é um problema,

**Jonas Araujo Ribeiro:** sim.

**Julia Campos Torres Lage:** tá? É,

**Jonas Araujo Ribeiro:** É.

  
  

### **00:27:19**

  

**Julia Campos Torres Lage:** mas eu acho que é uma coisa que eu precise colocar como observação, apresentação, na pessoa. Tipo, quando você não tiver um bopper, como é que a pessoa vai saber que ela consegue editar?

**Rodrigo Silva De Carvalho:** É porque ela deveria colocar o link do BOP,

**Julia Campos Torres Lage:** Se ela reclassificar.

**Jonas Araujo Ribeiro:** Mas ainda é,

**Rodrigo Silva De Carvalho:** né?

**Jonas Araujo Ribeiro:** né? Mas ainda assim não vai travar,

**Julia Campos Torres Lage:** Ah, é verdade.

**Jonas Araujo Ribeiro:** né? Mas ainda assim não vai travar.

**Julia Campos Torres Lage:** Não vai travar se o fallando, ele tá reclassificando.

**Rodrigo Silva De Carvalho:** É,

**Jonas Araujo Ribeiro:** Aham.

**Julia Campos Torres Lage:** Então,

**Jonas Araujo Ribeiro:** Tá.

**Julia Campos Torres Lage:** é, então é porque eu pensei errado, mas acontece você já estaria abrindo uma emergencial. Eu deveria ter um bum.

**Rodrigo Silva De Carvalho:** sim. O que vai acontecer no máximo é tá lá o PR aberto, reclassificado, pedindo outras aprovações num cenário de que não tem o par para aprovar ou qualquer outra

  
  

### **00:28:03**

  

**Julia Campos Torres Lage:** Yeah.

**Rodrigo Silva De Carvalho:** coisa. Mas eu só tô pensando na rastreabilidade, porque se for num dia normal, por exemplo, em que tem aqui os pares e tudo mais para aprovar, o vínculo entre o bope aberto e a mudança que foi executada, a gente perde. Isso a gente vai perder porque não tem como rastrear. Então, talvez faça sentido a gente não ter o rollback, o fallback, porque senão a gente perde a rastraabilidade da mudança emergencial com o incidente que foi aberto. Porque pra gente vincular sem depender do engenheiro, é isso. A gente consegue varrer o guit com os perr abertos que tem o vínculo do BOP, mergiar e ter um grande dash aqui para auditoria se for preciso. Num cenário de que o Jonas foi olhar abrir uma mudança qualquer, se ele não colocar qualquer referência do incidente, como é que a gente vincula? Aí tem que chegar em datas que foram no mesmo dia, pode ter tido três, quatro per no mesmo horário,

  
  

### **00:29:04**

  

**Jonas Araujo Ribeiro:** M.

**Rodrigo Silva De Carvalho:** enfim, aí dá um pouco mais de trabalho e e o tracking é perdido mesmo. Então, talvez o FBEC nesse cenário da emergencial não deveria existir.

**Julia Campos Torres Lage:** É, eu Concordo, porque não teria como chegar nessa informação depois saber qual que foi

**Rodrigo Silva De Carvalho:** É muito trabalhoso.

**Julia Campos Torres Lage:** o Eh,

**Rodrigo Silva De Carvalho:** Muito trabalhoso, sim.

**Julia Campos Torres Lage:** tá,

**Jonas Araujo Ribeiro:** Ups.

**Julia Campos Torres Lage:** eu vou esperar o Rafa me responder, mas eu acredito fortemente que é de fato um fall, não acho que foi um comportamento de erros, simplesmente não.

**Rodrigo Silva De Carvalho:** É, mas acho que vale a pena explicar para ele essa questão que a gente falou e

**Julia Campos Torres Lage:** Eum e ajustar lá para ele não rodar quando não tem bobing.

**Rodrigo Silva De Carvalho:** é vai acontecer o mesmo cenário das outras, assim,

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** não vai conseguir dar sequência com PR.

**Julia Campos Torres Lage:** É. E aí,

**Rodrigo Silva De Carvalho:** Угу.

**Julia Campos Torres Lage:** se ele tiver alguma consideração,

  
  

### **00:29:58**

  

**Daniel Gonçalves:** Yeah.

**Julia Campos Torres Lage:** muito muito relevante do porque a gente tem que ter o fob a gente analisa. Beleza? Eh, fechou. Eu eh eu vou mandar uma atualização lá no canal, mas eu vou mandar amanhã que eu tô esperando para ver se o pessoal consegue me responder sobre o que o Secret K aqui. Eu já dar um status, pelo menos uma data prevista pra gente ter o teste da automação da delegação. Eh, e aí na próxima reunião, né, daqui 15 dias, eu acredito que eu já vou ter os testes e a gente vai ter as considerações, que eu com certeza acredito que algum algum problema eu vou achar no meio da minha automação, ou vai sobrepor ou não vai conseguir fazer a mesma réplica do acesso. Eu tô supondo que isso vai acontecer e aí eu posso precisar de ajuda do pessoal lá do Léo.

**Rodrigo Silva De Carvalho:** Tá bom? E e aí sobre os grupos de aprovadores,

**Julia Campos Torres Lage:** Brando para ver se de fato

**Rodrigo Silva De Carvalho:** se você conseguir avaliar pra gente fazer um piloto com uma nova squad antes da nossa quinzenal, seria bom para trazer o feedback aqui?

**Julia Campos Torres Lage:** tá tá tá beleza. Vou não vou te prometer que eu vou conseguir fazer isso até amanhã, pelo menos para eu fechar algumas coisas aqui,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** mas na segunda eu já olho para isso e a gente

**Rodrigo Silva De Carvalho:** Show. Beleza. Puder mandar só depois um resumo pra gente lá no canal, combinadão.

**Julia Campos Torres Lage:** vou mandar.

**Rodrigo Silva De Carvalho:** Beleza.

**Julia Campos Torres Lage:** Fechou.

**Rodrigo Silva De Carvalho:** Obrigado,

**Julia Campos Torres Lage:** Então,

**Rodrigo Silva De Carvalho:** pessoal.

**Julia Campos Torres Lage:** valeu,

**Rodrigo Silva De Carvalho:** Valeu.

**Julia Campos Torres Lage:** pessoal.

**Rodrigo Silva De Carvalho:** Até mais.

**Jonas Araujo Ribeiro:** Alô. Ciao.

**Rodrigo Silva De Carvalho:** M.

**Jonas Araujo Ribeiro:** Ciao.

**Julia Campos Torres Lage:** Ciao.

  
  

### **A transcrição foi encerrada após 00:31:35**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr